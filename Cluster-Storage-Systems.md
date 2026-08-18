# Cluster storage systems

**Tags:** [[kubernetes|tag-kubernetes]], [[storage|tag-storage]], [[longhorn|tag-longhorn]], [[ceph|tag-ceph]], [[nfs|tag-nfs]], [[inventory|tag-inventory]]

This lesson surveys the storage systems that actually hold the data behind
the PV/PVC abstraction ([[The Persistent Storage Model]]) — node-local
paths, replicated block stores like Longhorn and Ceph, and shared
filesystems — and the trade each makes. The goal is to be able to look at a
cluster's StorageClasses and understand what physically happens to a byte
written through each.

## The spectrum: local, replicated, shared

Every cluster storage choice sits somewhere on a line from "a directory on
one node" to "a distributed system spanning them all," trading simplicity
and speed against survivability and flexibility.

### Node-local storage

The simplest provisioner writes each volume to a directory or partition on
whatever node the pod runs on — k3s's bundled **local-path** provisioner is
the canonical example; the **Local PV** and **hostPath** mechanisms are
the underlying primitives.

- **The good:** native disk speed (it *is* the disk — no network hop), zero
  moving parts.
- **The costs:** the volume *pins the pod to that node* — reschedule
  elsewhere and the data doesn't follow — and node loss is data loss unless
  something above (the application, or backups) compensates.
- **The right uses:** anything that replicates *itself* (databases with
  their own replication, distributed systems), caches, scratch space — and,
  notably, the fast disks under etcd and under a distributed storage
  system's own daemons.

### Replicated block storage

Distributed systems pool the nodes' disks and synchronously copy each
volume's writes to several nodes, so any single node can die without data
loss and pods can restart elsewhere with their volume intact.

- **Longhorn** — built for Kubernetes clusters of modest size; each volume
  is replicated (typically 3×) across nodes; comes with a UI, snapshots,
  and S3 backup built in. Operationally light; the common choice at
  homelab-to-small-company scale.
- **Rook-Ceph** — **Ceph** is a heavyweight, battle-tested distributed
  storage system; **Rook** is the operator that runs it inside Kubernetes.
  Offers block (RBD), shared filesystem (CephFS), *and* S3-compatible
  object storage from one platform. Powerful, and correspondingly hungry:
  wants dedicated disks, real memory, and operational attention — usually
  overkill below ~5 nodes.

The physics both obey: every write crosses the network to replicas before
it's acknowledged, so write latency ≈ network latency, and NIC speed
([[Anatomy of a Cluster Node]]) becomes the storage performance ceiling.
Replication also multiplies consumption — a 3-replica 10 GiB volume costs
30 GiB of raw disk.

One distinction to keep sharp: **replication is not backup.** Replication
survives *hardware* failure; a bad deploy that corrupts the data corrupts
every replica in the same millisecond. Backups are the separate concern of
[[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]].

### Shared filesystems

RWX claims — many pods on many nodes writing one filesystem — need an
actual shared filesystem: **NFS** (often an export from a NAS outside the
cluster, wired in via the nfs-csi driver) or **CephFS** where Rook-Ceph
already runs. NFS is everyone's pragmatic answer, with its own fine print:
the NAS is a single point of failure *outside* the cluster's view, its
capacity and backups are managed elsewhere, and file-locking semantics
differ enough to surprise some applications.

## Matching workloads to tiers

The design skill is pairing each workload's own guarantees with the right
tier — the recurring example: a Postgres that replicates itself belongs on
*local* storage (it handles redundancy; give it speed), while a
single-replica Postgres belongs on *replicated* storage. Double-replication
(replicating app on replicated storage) is the subtle anti-pattern: paying
write latency and 9× raw disk for redundancy squared.

## What to record

Per storage system: what it is and its version, which nodes and *which
disks* it uses (dedicated or shared with the OS), replica factor, physical
capacity and utilization (from its own dashboard — Kubernetes can't see
this), and its network dependency (which NIC/VLAN carries replication).
For anything external (NAS/NFS): the machine, its capacity, who backs it
up. Then the mapping: each StorageClass → system → tier meaning, and any
workload visibly on the wrong tier.

## Key takeaways

- Three tiers: local (fast, pinned, dies with the node), replicated
  (survives node loss, pays network latency and raw-capacity multiples),
  shared (RWX, usually NFS, often an external dependency).
- Longhorn is the lightweight Kubernetes-native replicated choice;
  Rook-Ceph the heavyweight block+file+object platform that earns its keep
  only at some scale.
- Write latency of replicated storage is network latency — the NIC is the
  ceiling.
- Replication is not backup: it copies corruption as faithfully as data.
- Match workload self-replication to storage tier; inventory each system's
  disks, replica factor, and real utilization from its own tooling.
