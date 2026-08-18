# Snapshots, backups, and object storage

**Tags:** [[kubernetes|tag-kubernetes]], [[storage|tag-storage]], [[backup|tag-backup]], [[snapshots|tag-snapshots]], [[s3|tag-s3]], [[minio|tag-minio]], [[inventory|tag-inventory]]

This lesson covers how data in a cluster is protected — volume snapshots,
actual backups, and the S3-compatible object storage that usually receives
them — and how to inventory whether the protection is real. It builds on
[[The Persistent Storage Model]] and [[Cluster Storage Systems]].

## Snapshots: fast, close, and not enough

A **snapshot** is a point-in-time image of a volume, taken by the storage
system itself — typically copy-on-write, so it's near-instant and cheap.
Kubernetes standardizes this through the **VolumeSnapshot** API: a
**snapshot controller** plus a `VolumeSnapshotClass` per capable CSI driver
let you snapshot a PVC, and later restore it — *as a new volume* — from the
snapshot object. (Restore creates; it doesn't rewind in place.)

Presence is easy to check: does the cluster have the snapshot CRDs
(`kubectl get volumesnapshotclasses`), and does the CSI driver support them?

The limits are structural: a snapshot normally lives *in the same storage
system* as its volume — often on the same disks. It protects against "we
deleted the wrong table an hour ago" (operator error), not against the
storage system, node, or site failing. Snapshots are the undo button, not
the insurance policy.

## Backups: what actually counts

A **backup** is a copy that survives the failure domains the original
lives in — off the storage system, off the node, ideally off the site. On
clusters, the pieces are:

- **Volume backups** — the storage system exporting snapshots to external
  storage. Longhorn has this built in ("backup targets", pointed at an S3
  endpoint or NFS share, on a schedule); Ceph and others have equivalents.
- **Application-aware backups** — a dump the application itself produces
  (`pg_dump`, database export). A volume backup of a *running* database is
  crash-consistent — restoring it is like recovering from a power cut,
  usually fine, occasionally not — while an application dump is guaranteed
  consistent and portable to boot. Serious database setups run both.
- **Cluster-object backups** — the definitions (deployments, PVC specs,
  secrets) as opposed to the data. **Velero** is the standard tool here:
  it backs up API objects (filterable by namespace) to an S3 bucket, and
  can coordinate volume snapshots alongside. It complements — not replaces
  — the etcd snapshot ([[Etcd Fundamentals]]): etcd snapshots restore a
  whole control plane; Velero restores selected applications, including
  into a *different* cluster.

Every backup line in the inventory needs the same four fields: what,
schedule, destination, and **last tested restore**. An untested backup is
a rumor.

## Object storage: the universal backup target

Everything above wants to write to **object storage** — the S3 model:
flat buckets of named objects over HTTP, no filesystem, no mounting,
practically unlimited. Its API (Amazon S3's, long since a de-facto
standard) is what Longhorn backup targets, Velero, k3s etcd-snapshot
shipping, and most database backup tools all speak.

The on-prem question is where the S3 endpoint lives:

- **MinIO** — the ubiquitous self-hosted S3 server. Often a single small
  deployment on a NAS or utility box; sometimes distributed across nodes.
- **Rook-Ceph's RGW** — Ceph's built-in S3 gateway, if Ceph is already
  running.
- **Cloud buckets** (AWS S3, Backblaze B2, Cloudflare R2) — costs money,
  but is the one copy that survives the building.

The placement rule that makes backups meaningful: the endpoint receiving
backups must not share fate with what it protects. MinIO running *on the
cluster*, storing to a Longhorn volume, receiving Longhorn's backups is a
circle — one failure eats original and backup together. On-cluster MinIO
is fine for app assets; backup targets belong on separate hardware, and
the crown jewels ideally get an off-site copy too (the old **3-2-1 rule**:
three copies, two media, one off-site).

Object storage is also application storage in its own right (ML artifacts,
logs, media) — those buckets belong in the storage inventory like any
volume, with the extra field of *credentials*: S3 access keys are secrets,
and who holds which key to which bucket is part of the picture.

## What to record

Snapshot capability: controller present, which classes support it, any
scheduled snapshots. Backups: the table of what/schedule/destination/last
tested restore, covering volumes, application dumps, cluster objects
(Velero), and etcd. Object storage: each endpoint (MinIO/RGW/cloud), where
it physically lives, what depends on it, its own redundancy and backup,
and credential holders. Then the fate-sharing check: does any backup
destination share hardware, storage system, or site with what it backs up?

## Key takeaways

- Snapshots are in-system undo — instant, close, and gone with the storage
  system. Backups must leave the failure domain.
- Three backup layers: volume exports, application-aware dumps, and
  cluster-object backups (Velero) — plus etcd snapshots for the control
  plane. They answer different disasters.
- Everything backs up to S3-compatible object storage; inventory each
  endpoint and apply the fate-sharing test to backup paths.
- Crash-consistent vs application-consistent matters for databases — run
  dumps as well as volume backups.
- Every backup row needs a "last tested restore" date, or it's a hope.
