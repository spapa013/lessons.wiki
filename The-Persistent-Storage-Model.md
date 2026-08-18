# The persistent storage model

**Tags:** [[kubernetes|tag-kubernetes]], [[storage|tag-storage]], [[csi|tag-csi]], [[persistent-volumes|tag-persistent-volumes]], [[inventory|tag-inventory]]

This lesson explains how Kubernetes abstracts storage — PersistentVolumes,
PersistentVolumeClaims, StorageClasses, and the CSI drivers beneath them —
and how to read a cluster's storage inventory from those objects. Which
actual storage *systems* to run is the next lesson
([[Cluster Storage Systems]]); this one is the vocabulary everything else
uses.

## Why an abstraction at all

Pods are disposable; their filesystems vanish on every restart. Real data —
databases, uploads, models — must live somewhere that survives the pod, and
Kubernetes wants workloads portable across nodes and clusters without
hard-coding *where* that somewhere is. So it splits storage into a
supply/demand pair:

- A **PersistentVolume (PV)** is the supply side: a record representing an
  actual piece of storage — a local disk path, a replicated block device, an
  NFS export — with a size and capabilities.
- A **PersistentVolumeClaim (PVC)** is the demand side: a namespaced request
  — "10 GiB, writable by one node at a time" — that a pod references by
  name.

Kubernetes **binds** a claim to a volume that satisfies it, one-to-one, and
the pod mounts through the claim, never naming the storage directly. The
application says what it needs; the cluster decides what provides it.

## StorageClasses and dynamic provisioning

Hand-creating PVs for every claim wouldn't scale, so nearly all real
clusters use **dynamic provisioning**: a **StorageClass** names a
*provisioner* (the software that can create volumes on demand) plus
parameters — and a PVC that references the class gets a fresh PV created
for it automatically.

StorageClasses are the cluster's storage *menu*, and the menu is a primary
inventory artifact (`kubectl get storageclass`):

- Each class = a tier: `local-fast` (node-local NVMe), `replicated`
  (survives node loss), `nfs-shared` (many writers). Names and parameters
  encode the cluster's storage design.
- One class is usually marked **default** — claims that don't specify a
  class get it. What the default *is* (fast? replicated? merely whatever
  the distribution bundled?) silently shapes every application that didn't
  think about storage.
- Each class carries a **reclaimPolicy** telling what happens to the volume
  when its claim is deleted: `Delete` (data goes with it) or `Retain` (PV
  survives, orphaned, awaiting manual action). Knowing which classes delete
  data on PVC removal is an inventory fact with teeth.

Two more class-level behaviors worth recording: `volumeBindingMode:
WaitForFirstConsumer` (volume placement waits until a pod schedules —
essential for node-local storage) and `allowVolumeExpansion` (can PVCs be
grown in place).

## Access modes: who can mount what

Every claim declares an access mode, and mismatches here are a top source
of "my pod won't start":

- **RWO (ReadWriteOnce)** — mountable read-write by *one node* at a time.
  What block storage gives you; right for databases.
- **RWX (ReadWriteMany)** — many nodes simultaneously. Requires a shared
  filesystem (NFS, CephFS) — most block-storage provisioners simply can't,
  and a RWX claim on an RWO-only class sits Pending forever.
- **ROX (ReadOnlyMany)** — many readers; occasionally useful for shared
  reference data.

The subtlety: RWO is per-*node*, not per-pod, and two pods scheduled to
different nodes fighting over one RWO volume is the classic multi-replica
deployment mistake.

## CSI: the driver layer

All provisioners today speak **CSI** (*Container Storage Interface*) — the
plugin standard through which Kubernetes creates, attaches, mounts,
snapshots, and expands volumes. Each storage system installs its **CSI
driver** (visible via `kubectl get csidrivers`, running as pods); the
driver's capabilities determine what the classes above can offer, including
snapshot support ([[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]]).

## Reading the capacity story

The object model doubles as the accounting system:

```
kubectl get storageclass                 # the menu
kubectl get pv                           # all provisioned storage + status
kubectl get pvc -A                       # every claim, by namespace
```

`kubectl get pv` totals what's been *provisioned* — but note that thinly
provisioned systems promise more than they physically hold, so physical
utilization comes from the storage system's own dashboard, not from
Kubernetes. Objects to flag while reading: PVs in `Released` (orphaned
Retain volumes holding space), claims stuck `Pending` (no class can satisfy
them), and claims nothing mounts anymore (paying for forgotten data).

## What to record

Every StorageClass — provisioner, tier meaning, default flag, reclaim
policy, expansion, binding mode; installed CSI drivers and versions;
PV/PVC counts and provisioned totals per class; physical capacity and
utilization from the underlying system; and the anomaly list (Released PVs,
Pending or unmounted claims).

## Key takeaways

- PV = supply, PVC = demand, bound one-to-one; pods mount claims, never
  storage directly. StorageClasses make it dynamic.
- The StorageClass list is the cluster's storage menu — default class and
  reclaim policies are the facts that bite.
- Access modes are per-node: RWO for block/databases, RWX needs a shared
  filesystem and can't be conjured from a block-only provisioner.
- CSI drivers are the capability floor — what they support bounds what any
  class offers.
- Kubernetes shows provisioned; only the storage system shows physical.
  Inventory both, plus the orphans.
