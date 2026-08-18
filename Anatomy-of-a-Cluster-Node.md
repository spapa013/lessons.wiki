# Anatomy of a cluster node

**Tags:** [[hardware|tag-hardware]], [[cpu|tag-cpu]], [[memory|tag-memory]], [[storage|tag-storage]], [[networking|tag-networking]], [[inventory|tag-inventory]]

This lesson walks through the hardware that makes up a single machine in a
cluster — CPU, memory, disks, and network interfaces — and what about each is
worth recording in an inventory. It assumes no prior hardware knowledge, and
every fact discussed here can be read off a running Linux machine with a
one-line command.

## The machine as the unit of inventory

A cluster is, physically, just a set of machines (**nodes**) connected by a
network. Everything the cluster can do — how many pods it can run, whether it
can train a model, how much data it can store — is ultimately bounded by the
hardware in those machines. So a hardware inventory starts by enumerating the
machines themselves: hostname, vendor and model, form factor (rack server,
desktop, mini-PC, VM), and physical location. On a real server,
`dmidecode -t system` prints the vendor, product name, and serial number
straight from the firmware.

## CPU

The CPU determines how much *compute* a node contributes. The facts that
matter:

- **Architecture** — `x86_64` (Intel/AMD) or `arm64` (Ampere, Apple, Graviton).
  Container images are built per-architecture, so a mixed-arch cluster must
  ensure every image it runs is published for both.
- **Model** — e.g. "AMD EPYC 7443P". The model implies the generation, clock
  speeds, and feature set (AVX-512, virtualization extensions).
- **Sockets, cores, and threads** — a machine may have multiple physical CPUs
  (*sockets*), each with many *cores*, each core often running two hardware
  *threads* (SMT/Hyper-Threading). What Kubernetes advertises as "CPU" is the
  thread count: a 1-socket, 24-core, 48-thread machine shows 48 allocatable
  CPUs.

`lscpu` reports all of the above. In Kubernetes, `kubectl describe node`
shows the same capacity from the scheduler's point of view.

## Memory

Memory is usually the first resource a busy cluster runs out of. Record:

- **Total capacity** per node (`free -h`), and how it's populated — how many
  DIMM slots are filled and at what size/speed (`dmidecode -t memory`). Empty
  slots are your cheapest upgrade path.
- **ECC or not** — server memory is usually ECC (*error-correcting code*),
  which detects and fixes single-bit corruption. Consumer machines usually
  aren't; on those, a rare cosmic-ray bit flip silently corrupts data instead
  of being corrected.

Note that a node's full memory is not available to workloads: the OS, kubelet,
and system daemons take a cut, and Kubernetes subtracts *system reserved*
amounts from what it advertises — the difference between `Capacity` and
`Allocatable` in `kubectl describe node`.

## Storage devices

Each node carries one or more drives, and their *type* matters as much as
their size:

- **NVMe** — flash storage attached directly over PCIe. Fastest by a wide
  margin; what you want under databases and etcd.
- **SATA SSD** — flash behind the older SATA interface. Fine for general use.
- **HDD** — spinning disk. High capacity per dollar, but slow random I/O;
  suitable for bulk/archive data only.

`lsblk` lists every block device with its size and type. For the inventory,
record each physical drive (type, capacity, what it's used for — OS, container
images, cluster storage) and any RAID or LVM arrangement layered on top. Note
that a drive's raw capacity is not what workloads get: filesystem overhead and
replication (if a distributed storage system copies data across nodes) reduce
usable space substantially.

Also worth recording is drive *health*: NVMe and SATA drives report wear and
error counters via SMART (`smartctl -a /dev/nvme0`), and flash drives have a
finite write endurance.

## Network interfaces

The NICs (*network interface cards*) bound how fast nodes talk to each other —
which matters acutely for distributed storage and multi-node training, where
the network is often the bottleneck. Record per node:

- **Interface count and link speed** — 1, 10, 25, or 100 GbE. `ip link` lists
  interfaces; `ethtool <iface>` shows the negotiated speed. A gigabit link
  moves at most ~120 MB/s — slower than a single HDD — so replicated storage
  over 1 GbE is painful.
- **Bonding/teaming** — multiple physical links combined for redundancy or
  throughput.
- **Which network each interface sits on** — many servers have separate
  interfaces for the main network and for out-of-band management (see
  [[Out-of-Band Management and Firmware]]).

## What to record: the node record

A useful per-node inventory row ends up looking like:

| Field | Example | Source |
|---|---|---|
| Hostname | `node-01` | — |
| Vendor / model | Supermicro AS-1114S | `dmidecode -t system` |
| CPU | EPYC 7443P, 24c/48t, x86_64 | `lscpu` |
| Memory | 256 GiB ECC (8×32 GiB) | `free -h`, `dmidecode -t memory` |
| Drives | 2× 1.92 TB NVMe, 1× 8 TB HDD | `lsblk`, `smartctl` |
| NICs | 2× 10 GbE (bonded), 1× 1 GbE mgmt | `ip link`, `ethtool` |

GPUs get their own treatment in [[GPU Hardware Fundamentals]], and what *role*
each machine plays in the cluster is covered in
[[Node Roles and Cluster Topology]].

## Key takeaways

- Inventory the machines first: vendor, model, form factor, location — then
  the four resource axes: CPU, memory, storage, network.
- CPU capacity in Kubernetes terms is hardware threads, not cores; record
  architecture, since images are arch-specific.
- Memory is capacity plus ECC-or-not; allocatable is less than physical.
- For drives, the type (NVMe / SATA SSD / HDD) matters as much as the size,
  and usable capacity shrinks after filesystems and replication.
- NIC speed bounds distributed storage and multi-node workloads; note bonded
  links and management interfaces.
- Everything here is readable from a shell: `dmidecode`, `lscpu`, `free`,
  `lsblk`, `smartctl`, `ip link`, `ethtool`.
