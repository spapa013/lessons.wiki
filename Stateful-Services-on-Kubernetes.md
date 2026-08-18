# Stateful services on Kubernetes

**Tags:** [[kubernetes|tag-kubernetes]], [[databases|tag-databases]], [[postgres|tag-postgres]], [[redis|tag-redis]], [[kafka|tag-kafka]], [[operators|tag-operators]], [[inventory|tag-inventory]]

This lesson covers running databases, caches, and message queues on a
cluster — the workloads where a mistake isn't a restart but a data loss.
It builds directly on [[Operators and CRDs]] (these services are the
operator pattern's flagship use), [[Cluster Storage Systems]], and
[[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]].

## Why stateful is different

Stateless workloads made Kubernetes's reputation: kill a pod, an identical
one replaces it, nobody notices. Stateful services break every part of
that sentence — replicas aren't interchangeable (a Postgres primary and
its replicas differ), startup order matters, and the data must outlive any
pod. Kubernetes's primitive for this is the **StatefulSet** (stable pod
names, one PVC per pod), but a StatefulSet only keeps *pods and volumes*
straight — it knows nothing about replication, failover, or backups of the
software inside. That gap is what database operators fill.

## Databases: the operator is the DBA

Running Postgres "by hand" on Kubernetes (a StatefulSet + a chart) works
until the first failover. The mature answer is a dedicated operator —
**CloudNativePG** being the standard-bearer for Postgres (Zalando's
operator its elder; Percona and MOCO covering MySQL) — which automates
what a DBA would do:

- **Provisioning** — a `Cluster` object declares version, replicas,
  storage class, resources; the operator builds it.
- **Replication & failover** — streaming replication configured
  automatically; primary failure promotes a replica and repoints the
  service pods connect to.
- **Backups** — declarative, to object storage, typically as base backups
  + WAL archiving — which buys **point-in-time recovery** (restore to any
  moment, not just to snapshot times). This is the application-aware
  backup layer from [[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]], automated.
- **Upgrades** — minor versions rolling; majors as guided migrations.

The storage pairing rule from [[Cluster Storage Systems]] applies in full:
a replicated database belongs on fast local storage, not doubly-replicated
storage.

## Caches and queues: know what's disposable

The middleware tier spans a spectrum of data-loss tolerance, and the
inventory's job is to record *which contract each instance is under*:

- **Redis** — the ambiguous one, and the classic incident source: deployed
  as a pure cache (loss = cold start, fine) but quietly accumulating real
  data (sessions, queues) that its persistence settings (RDB/AOF — off?)
  and single replica were never meant to protect. Each Redis needs one
  recorded sentence: *what breaks if this vanishes right now?*
- **RabbitMQ** — a message broker whose queues often hold in-flight work
  that *is* data; quorum queues + its operator make it properly HA, or
  it's a single pod holding your orders.
- **Kafka** — a replicated log that is often the *system of record*;
  effectively operator territory (**Strimzi**), with real disk appetites
  and its own retention semantics.

## HA arithmetic, one more time

Stateful services replay the etcd math ([[Etcd Fundamentals]]): quorum
systems (Kafka controllers, RabbitMQ quorum queues, Postgres with
synchronous replication choices) want odd member counts and survive
minorities; and *where replicas land* matters — three database replicas on
one node is one failure domain wearing three costumes. The scheduling
tools that spread them (anti-affinity, topology spread) belong to the next
lesson ([[The Workload Inventory]]); here it's enough to *check* the
spread: `kubectl get pods -l <app> -o wide`.

## What to record

Per stateful service: what and version; managed by (operator + version /
chart / hand); replicas and their *node spread*; storage class and size
per replica; persistence settings (the Redis question); backup mechanism,
destination, schedule, PITR window if any, and last tested restore; how
clients connect (which Service, credentials from where —
[[Secrets Management on Kubernetes]]); and the one-sentence loss contract.
The list itself comes cheap: `kubectl get statefulsets -A` plus the
operator censuses (`kubectl get clusters.postgresql.cnpg.io -A`, etc.).

## Key takeaways

- StatefulSets keep pods and volumes straight; operators keep the
  *software* straight — replication, failover, backups, upgrades. For
  databases, use one.
- CloudNativePG-style operators give declarative backups with
  point-in-time recovery — the application-aware layer volume snapshots
  can't provide.
- Every cache/queue instance needs its loss contract written down; Redis
  "caches" holding real data are the canonical surprise.
- Quorum math and failure-domain spread apply to your data services
  exactly as to etcd — check where the replicas actually landed.
- The stateful inventory row is longer than any other workload's: storage,
  backups, credentials, contract. That's proportionate.
