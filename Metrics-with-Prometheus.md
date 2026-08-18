# Metrics with Prometheus

**Tags:** [[kubernetes|tag-kubernetes]], [[observability|tag-observability]], [[prometheus|tag-prometheus]], [[metrics|tag-metrics]], [[grafana|tag-grafana]], [[inventory|tag-inventory]]

This lesson explains how metrics work on a Kubernetes cluster — Prometheus's
pull model, the exporters that feed it, the standard packaged stack, and the
storage/retention questions an inventory must answer. Dashboards and alerting
built *on* these metrics are covered in
[[Dashboards, Alerting, and Uptime|Dashboards-Alerting-and-Uptime]].

## The pull model

**Prometheus** inverts the intuitive design: nothing sends it metrics.
Instead, everything that wants to be measured exposes an HTTP endpoint
(conventionally `/metrics`) printing current values in a plain-text format,
and Prometheus **scrapes** — fetches — every registered endpoint on an
interval (typically 15–60s), storing each value as a timestamped series.

Series are identified by a name plus **labels** —
`container_memory_usage_bytes{namespace="db", pod="postgres-0"}` — and the
label sets are what make the data queryable by any dimension. The query
language, **PromQL**, aggregates across them
(`sum by (namespace) (rate(container_cpu_usage_seconds_total[5m]))`).

Two structural consequences of pulling: Prometheus must *discover* its
targets — on Kubernetes it does so from the API (annotations or, in the
standard stack, `ServiceMonitor`/`PodMonitor` CRDs) — and a down target is
itself a signal (the `up` metric), which is half of alerting for free.

## The exporters: who publishes what

Most software doesn't expose Prometheus metrics natively; **exporters** are
the adapters, and the standard cluster runs a recognizable roster:

- **node-exporter** — per node (a DaemonSet): CPU, memory, disk, network of
  the *machine* ([[Anatomy of a Cluster Node]] in numbers).
- **kube-state-metrics** — the cluster's *object* state as metrics:
  deployment replica counts, pod phases, PVC status. Not resource usage —
  object bookkeeping.
- **cAdvisor** (built into the kubelet) — per-*container* CPU/memory/IO:
  the source of workload usage data.
- **DCGM exporter** — per-GPU utilization, VRAM, temperature on GPU nodes
  ([[GPU Node Software Setup]] usually deploys it via the GPU Operator).
- **Application and infrastructure exporters** — Postgres exporter, CoreDNS
  and etcd metrics (built in), Longhorn/Ceph metrics, ingress-controller
  request rates. The inventory list of exporters *is* the list of what can
  be seen.

Worth distinguishing: **metrics-server**, which feeds `kubectl top` and
autoscaling, is a separate lightweight component, *not* part of Prometheus —
clusters routinely run both, and their numbers can differ slightly.

## The standard stack

Few clusters assemble this by hand. The **kube-prometheus-stack** Helm
chart bundles the whole thing: the **Prometheus Operator** (which turns
`Prometheus`, `ServiceMonitor`, `PrometheusRule` CRDs into running config),
Prometheus itself, **Alertmanager**, **Grafana**, node-exporter,
kube-state-metrics, and a large set of pre-built dashboards and alert
rules. It's the single most common answer to "what's our monitoring" — and
its chart values ([[Helm and Kustomize]]) encode the whole local setup.

## Storage, retention, and cardinality

Prometheus stores series in its own on-disk TSDB — which makes it a
stateful workload on cluster storage
([[The Persistent Storage Model]]) with three sizing questions:

- **Retention** — how far back (`--storage.tsdb.retention.time`, commonly
  15–30 days). Prometheus is deliberately not a long-term archive; if
  longer history matters, a remote-write target (Thanos, Mimir, VictoriaMetrics)
  provides it — presence or absence of one is an inventory fact.
- **Cardinality** — memory and disk scale with *active series count*, and
  labels multiply: one metric × 500 pods × 20 labels can be enormous. The
  classic incident is a workload emitting unbounded label values (user
  IDs…) and OOMing Prometheus. Current series count is a health metric to
  record.
- **The volume itself** — size, storage class, and what happens at
  retention × ingest rate versus that size.

## What to record

Stack: how installed (kube-prometheus-stack chart version, or bespoke),
Prometheus version, replica/HA setup. Targets: the exporter roster, plus
notable *gaps* — components running unscraped. Storage: retention, volume
size and class, current series count, long-term store if any. Access: how
humans reach Prometheus/Grafana (ingress? port-forward?) — it's an
information-rich attack surface ([[Getting Traffic Into the Cluster]]).
And scrape health on inventory day: `up == 0` targets, and why.

## Key takeaways

- Prometheus pulls: everything measurable exposes `/metrics`, discovery
  finds it, and a failed scrape is itself signal.
- The exporter roster defines visibility — node-exporter (machines),
  kube-state-metrics (objects), cAdvisor (containers), DCGM (GPUs), plus
  per-app exporters.
- kube-prometheus-stack is the standard bundle; its values file is the
  monitoring inventory in one place.
- Retention is short by design; long-term history needs a remote-write
  store. Cardinality is the resource that actually runs out.
- metrics-server ≠ Prometheus: one feeds `kubectl top` and autoscalers,
  the other feeds everything else.
