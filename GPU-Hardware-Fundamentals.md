# GPU hardware fundamentals

**Tags:** [[hardware|tag-hardware]], [[gpu|tag-gpu]], [[nvidia|tag-nvidia]], [[cuda|tag-cuda]], [[inventory|tag-inventory]]

This lesson covers what to know about the GPUs in a cluster as *hardware*:
what distinguishes one GPU from another, what VRAM and interconnects are, and
what facts belong in an inventory. How GPUs are scheduled and shared inside
Kubernetes (device plugins, MIG partitioning, time-slicing) is a separate,
software-side topic; here we stay at the level of the silicon and the driver.

## What identifies a GPU

Four facts, together, tell you what a GPU can and can't do:

- **Model** — e.g. RTX 4090, A100, H100. The model implies the architecture
  generation (Ampere, Ada, Hopper…), which determines the feature set and
  which software versions support it.
- **VRAM** — the GPU's own onboard memory, separate from system RAM. This is
  usually the binding constraint for ML work: a model's weights and working
  data must fit in VRAM (or be painfully paged in and out). 24 GB vs 80 GB is
  often the difference between "runs" and "doesn't run", regardless of how
  fast the chip is.
- **Compute capability** — NVIDIA's version number for the hardware feature
  set (e.g. 8.0 for A100, 8.9 for RTX 4090). Software kits require minimums;
  an older GPU can fall off the support list of a new framework release.
- **Datacenter vs consumer class** — datacenter GPUs (A100, H100, L40S) offer
  ECC VRAM, passive cooling for server chassis, licensed virtualization
  features, and MIG (below). Consumer GeForce cards deliver excellent raw
  throughput per dollar and are common in home and lab clusters, but lack
  those server features and hold less VRAM.

One capability worth flagging per model: **MIG** (*Multi-Instance GPU*,
A100/H100-class only) lets one physical GPU be carved into several smaller,
hardware-isolated GPUs. Whether a card supports MIG changes what sharing
strategies are even possible later, so record it even before using it.

## How the GPU attaches: PCIe and NVLink

A GPU is a peripheral: data must travel between system RAM and VRAM over an
interconnect, and that path can bottleneck a workload that streams a lot of
data.

- **PCIe** is the standard slot every GPU uses. Its throughput is the product
  of generation and lane count: PCIe 4.0 x16 moves ~32 GB/s. A GPU seated in
  an x8 slot, or behind a x4 link on a consumer motherboard with two cards,
  gets proportionally less — a real and common inventory finding.
- **NVLink** is NVIDIA's direct GPU-to-GPU link on datacenter parts (hundreds
  of GB/s), letting GPUs exchange data without a round-trip through system
  RAM. It matters when a single job spans multiple GPUs; without it,
  GPU-to-GPU traffic rides PCIe.

For a multi-GPU node, record the topology: `nvidia-smi topo -m` prints a
matrix of which GPUs connect via NVLink versus PCIe hops.

## The driver stack

A GPU is only usable through its software stack, and version mismatches here
are the classic failure mode:

```
application / framework  (needs a CUDA version)
        ▼
CUDA toolkit / runtime   (needs a minimum driver version)
        ▼
kernel driver            (must support the GPU's architecture)
        ▼
GPU hardware
```

The **kernel driver** version is a per-node fact (`nvidia-smi` shows it,
along with the *maximum* CUDA version that driver supports). Applications
typically bring their own CUDA libraries inside containers, so the working
rule on a cluster is: the *node* provides the driver, the *container* brings
CUDA, and the driver must be new enough for the CUDA the container brings.
Record the driver version per node and keep it consistent across GPU nodes —
mixed driver versions make identical pods behave differently on different
nodes.

## Reading it all off a node

`nvidia-smi` is the one command to know — it lists each GPU's model, VRAM
(total and used), driver version, CUDA version, temperature, and power draw.
For inventory detail, `nvidia-smi -q` dumps everything (serial numbers, PCIe
generation/width in use, ECC state), and `nvidia-smi topo -m` shows the
interconnect. On any Linux box, `lspci | grep -i nvidia` confirms what's
physically present even before a driver is installed.

A per-GPU inventory row:

| Field | Example |
|---|---|
| Node | `node-03` |
| Model / class | RTX 4090 (consumer, Ada) |
| VRAM | 24 GB (no ECC) |
| Compute capability | 8.9 |
| Attach | PCIe 4.0 x16 |
| NVLink / MIG | no / no |
| Driver | 550.54 |

The rest of the machine around the GPU — CPU, RAM, disks, NICs — is covered
in [[Anatomy of a Cluster Node]].

## Key takeaways

- A GPU is identified by model, VRAM, compute capability, and
  datacenter-vs-consumer class; VRAM is usually the binding constraint for
  ML workloads.
- Interconnect matters: check the PCIe generation and lane width each card
  actually gets, and whether NVLink exists for GPU-to-GPU traffic.
- The node provides the kernel driver, containers bring their own CUDA, and
  the driver version caps which CUDA versions can run — record it per node.
- MIG (datacenter cards only) enables hardware-level GPU partitioning;
  record whether cards support it even if unused.
- `nvidia-smi` (plus `-q` and `topo -m`) reads every fact above off a
  running node.
