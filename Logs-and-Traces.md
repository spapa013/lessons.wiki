# Logs and traces

**Tags:** [[kubernetes|tag-kubernetes]], [[observability|tag-observability]], [[logging|tag-logging]], [[loki|tag-loki]], [[tracing|tag-tracing]], [[opentelemetry|tag-opentelemetry]], [[inventory|tag-inventory]]

This lesson covers the other two telemetry types beside metrics
([[Metrics with Prometheus]]): **logs** — what happened, in words — and
**traces** — where a request spent its time. It explains the standard
pipelines for each on Kubernetes and what an inventory should capture.

## Logging: from stdout to searchable

The container convention is simple: applications log to **stdout/stderr**,
nothing else. The runtime captures each container's stream to a file on its
node (`/var/log/pods/...`), and `kubectl logs` reads exactly those files —
which defines their limits: gone when pods are deleted or rotated away,
scattered across nodes, and searchable only one pod at a time.

A **logging pipeline** fixes that with three stages:

1. **Collect** — an agent on every node (DaemonSet) tails the pod log
   files, attaches Kubernetes metadata (namespace, pod, labels), and ships.
   The usual agents: **Promtail**/**Alloy** (the Loki family), **Fluent
   Bit**, **Vector**.
2. **Store & index** — the central store, where the design choice lives:
   - **Loki** — the default answer next to a Prometheus/Grafana stack. It
     indexes only *labels* (namespace, pod...), storing log text
     unindexed — cheap to run, queried through Grafana with **LogQL**
     (label-select, then grep/parse).
   - **Elasticsearch/OpenSearch (ELK)** — full-text indexes everything:
     the strongest ad-hoc search, at several times the operational and
     resource cost. Common where it predates the cluster.
3. **Query** — Grafana (Loki) or Kibana (ELK), correlating with metrics.

The pipeline's own facts are the inventory: which agent (and whether it
runs on *every* node — tolerations decide), which store, *where its data
lives* — a Loki storing to on-cluster volumes is subject to the
fate-sharing rule from [[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]]; S3 is
the usual answer — and **retention**: logs grow without limit, so the
"30 days then delete" (or archive) policy is a decision someone must have
made, or the disk makes it for them. Add a coverage note for logs *outside*
pods: node system logs (journald), audit logs
([[Supply Chain and Runtime Security]]), and ingress access logs — each
either collected or consciously not.

## Tracing: the request's-eye view

Metrics say the API is slow; logs say each service was fine; **traces** say
where the request actually spent its 3 seconds. A **trace** follows one
request across services: each hop records a **span** (operation, start,
duration, parent), and the assembled tree shows the waterfall — 40ms in
the gateway, 2.9s waiting on one database call.

The moving parts:

- **Instrumentation** — applications must *emit* spans and propagate trace
  context on outgoing calls. **OpenTelemetry (OTel)** is the universal
  standard: SDKs per language, auto-instrumentation for common frameworks,
  and the **OTLP** wire protocol everything now speaks. (A service mesh —
  [[Getting Traffic Into the Cluster]] — can generate network-level spans
  without touching code; useful, but application-level detail needs
  application-level instrumentation.)
- **Collector** — the **OTel Collector** commonly sits between apps and
  storage: receiving, batching, *sampling* (keeping 1-in-N — full tracing
  of high traffic is expensive and rarely needed), and routing.
- **Backend** — **Tempo** (Grafana's Loki-analogue: cheap, object-storage
  backed, queried in Grafana) or **Jaeger** (the older CNCF standard with
  its own UI).

Honest context for a small cluster: tracing pays off in proportion to how
*distributed* the workloads are. Many single-service clusters legitimately
run none — in which case the inventory line is one word, "none," and the
lesson's value is knowing what the word is declining.

## What to record

Logging: agent + version + node coverage, store + version, storage backend
and its location, retention policy, non-pod log coverage (journald, audit,
ingress), and who can query. Tracing: instrumented or not; if so — OTel
usage, collector config and sampling rate, backend and its storage and
retention. For both: the same access-surface note as every observability
tool — logs and traces leak secrets by accident (tokens in URLs, SQL in
spans), so *who can read them* is a security fact, not a convenience fact.

## Key takeaways

- Containers log to stdout; the runtime keeps per-node files; `kubectl
  logs` ends there. Central logging = DaemonSet agent → store → Grafana/
  Kibana.
- Loki indexes labels and greps text (cheap, Grafana-native); ELK indexes
  everything (powerful, heavy). Retention is a decision — record it.
- Traces need instrumented applications: OpenTelemetry SDKs → collector
  (sampling) → Tempo/Jaeger. Meshes add network-level spans only.
- "No tracing" is a valid inventory answer for non-distributed workloads —
  record it as a choice.
- Logs and traces are data with access control implications: inventory who
  can query them, and where the bytes physically live.
