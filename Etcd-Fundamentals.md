# etcd fundamentals

**Tags:** [[kubernetes|tag-kubernetes]], [[etcd|tag-etcd]], [[backup|tag-backup]], [[high-availability|tag-high-availability]], [[inventory|tag-inventory]]

This lesson explains etcd — the database holding everything a Kubernetes
cluster *is* — how it's deployed, why it's picky about disks, and what a real
backup strategy for it looks like. Quorum math and control-plane counts are
covered in [[Node Roles and Cluster Topology]]; this lesson goes one level
deeper into the store itself.

## The cluster's single source of truth

**etcd** is a small, strongly consistent key-value database. Kubernetes
stores *every* object in it — deployments, secrets, node registrations, the
lot. Nothing else in the control plane holds durable state: the API server,
scheduler, and controllers are all stateless processes that can be restarted
freely, because everything they know lives in etcd.

Two consequences follow. First, only the API server talks to etcd — every
other component goes through the API server, so etcd's clients are few and
its access is highly privileged (anyone who can read etcd directly can read
every Secret in the cluster, bypassing RBAC). Second, losing etcd *is*
losing the cluster: the workloads keep running, but the record of what
should exist is gone. That asymmetry — stateless everything, one precious
database — is why this lesson exists.

## How it's deployed

etcd replicates via the **Raft** consensus protocol across its members, and
a majority (quorum) must agree on every write. Deployment takes a few forms:

- **Stacked** (most common) — etcd runs on each control-plane node,
  typically as a static pod (kubeadm) or inside the server process (k3s/RKE2
  with embedded etcd). Control-plane count = member count.
- **External** — a separate etcd cluster on its own machines; rarer, for
  large clusters.
- **Replaced** — single-node k3s defaults to **SQLite** through a
  translation layer called *kine* (which can also back Kubernetes with
  Postgres or MySQL). Simpler for one node, but no replication — and it
  means "check the etcd backups" is the wrong question for that cluster;
  the question is "check the SQLite/database backups."

Which form a cluster uses, the member count, and the etcd (or kine/SQLite)
version are the inventory basics. `etcdctl member list` — or for k3s,
looking at what the server was started with — answers all three.

## Why etcd is picky about disks

etcd calls `fsync` on every write — it will not acknowledge until the data
is durably on disk — so its latency floor is the disk's sync latency. On a
slow disk (HDD, cheap SD card, network volume), etcd slows down, misses
heartbeats, triggers leader elections, and the whole API becomes flaky in
ways that look like network trouble. This is why control-plane nodes want
NVMe or good SSD ([[Anatomy of a Cluster Node]]) and why etcd disk latency
is a standard monitoring target.

Size is bounded too: etcd has a storage quota (2 GiB by default,
configurable to ~8 GiB). When exceeded it goes read-only — a failure mode
usually caused by something writing objects in a loop. Routine *compaction*
and *defragmentation* keep the space reclaimed; distributions differ on how
automatic these are.

## Backups: snapshots, and what restore actually means

An etcd **snapshot** is a point-in-time copy of the whole database — one
file, taken live:

```
etcdctl snapshot save /backup/etcd-2026-07-30.db
```

(k3s/RKE2 build this in: scheduled snapshots with retention, written to a
local dir and optionally shipped to S3-compatible storage.)

The facts that make snapshots a *strategy* rather than a gesture:

- **Schedule and retention** — how often, how many kept.
- **Off-machine** — a snapshot stored only on the node it protects vanishes
  with that node. It must land on separate storage.
- **Restore is a rebuild** — restoring means standing the control plane back
  up from the snapshot file, not clicking undo. It rolls the *declared*
  state back to snapshot time while workloads kept running, so recent
  changes are lost and controllers reconcile the difference.
- **Tested** — a restore that has never been rehearsed is a hope, not a
  plan. The rehearsal also documents the procedure, which differs by
  distribution.

Note what snapshots don't cover: application data in persistent volumes.
etcd holds the cluster's *definitions*; volume data needs its own backup
story entirely.

## What to record

Backend form (stacked etcd / external / kine+SQLite) and version; member
count and placement; disk type under the data dir
(`/var/lib/etcd`, or `/var/lib/rancher/k3s/server/db` for k3s); quota and
whether compaction/defrag are automatic; snapshot schedule, retention,
destination, and the date a restore was last tested.

## Key takeaways

- etcd holds every cluster object; everything else in the control plane is
  stateless. Direct etcd access bypasses RBAC — treat it as root.
- Deployment form matters: stacked etcd is the norm, but single-node k3s
  uses SQLite via kine — which changes the whole backup question.
- etcd fsyncs every write: slow disks cause flaky-API symptoms and leader
  elections. Fast local storage isn't optional.
- A backup strategy = scheduled snapshots + off-machine storage + a
  rehearsed restore. Restore rolls declared state back; volume data is a
  separate problem.
