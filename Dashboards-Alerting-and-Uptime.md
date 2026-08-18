# Dashboards, alerting, and uptime

**Tags:** [[kubernetes|tag-kubernetes]], [[observability|tag-observability]], [[grafana|tag-grafana]], [[alertmanager|tag-alertmanager]], [[alerting|tag-alerting]], [[inventory|tag-inventory]]

This lesson covers the human-facing end of observability: Grafana as the
single pane, the Prometheus → Alertmanager → notification path, alert
hygiene, and the outside-in checks (uptime/synthetic monitoring) that catch
what internal monitoring can't. It builds on [[Metrics with Prometheus]]
and [[Logs and Traces]].

## Grafana: one pane, many sources

**Grafana** is the standard visualization layer, and its power is
*correlation*: **datasources** plug in Prometheus, Loki, Tempo, databases —
so one dashboard walks from a latency graph to the matching logs to the
slow trace. The inventory angles:

- **Datasource list** — effectively a map of the whole observability
  estate; anything missing here is invisible to humans.
- **Dashboard provenance** — imported community dashboards, the
  kube-prometheus-stack bundle, and hand-built ones. The GitOps question
  applies ([[GitOps Fundamentals]]): are dashboards *provisioned* from the
  repo (ConfigMaps/CRDs) or hand-edited in the UI — hand-edits being drift
  that dies with the Grafana volume unless it's backed up.
- **Access** — Grafana has its own users/roles, often OIDC-integrated
  ([[Cluster Authentication and RBAC]]); anonymous read access is a
  common, sometimes deliberate, exposure. And it renders everything the
  datasources know, so its exposure surface is theirs.

## Alerting: the Prometheus → Alertmanager path

The standard pipeline splits *deciding* from *delivering*:

- **Alert rules** live in Prometheus (`PrometheusRule` CRDs in the
  standard stack): PromQL conditions evaluated continuously —
  `node_filesystem_avail_bytes / node_filesystem_size_bytes < 0.1 for 15m`
  — firing labeled alerts. The `for:` duration is the flap-damper: true
  the whole window, or no alert.
- **Alertmanager** receives fired alerts and handles delivery:
  **grouping** (one notification for twenty related alerts), **routing**
  (by label, to Slack/email/PagerDuty/webhooks — ntfy and Telegram in
  homelabs), **silences** (muting during maintenance), and **inhibition**
  (suppressing downstream alerts when an upstream cause already fired —
  "node down" inhibits its pods' alerts).

The inventory follows the path end to end: which rules exist (bundled +
custom), how they route, and *where they land* — the classic failure being
a perfectly configured Alertmanager delivering to a channel nobody reads.
Two hygiene probes tell most of the story: what's firing *right now*
(long-lived firing alerts = normalized noise), and any standing silences
(a silence with no expiry is an alert someone turned off and forgot).
Grafana has its own alerting engine too — if both are in use, record which
owns what, or the answer to "would we know?" is "which system?".

## Uptime and synthetic checks: testing from outside

Everything above watches from *inside* — and shares fate with what it
watches: if the cluster's ingress dies, the monitoring behind it may be
unreachable exactly when it matters; if the whole site loses power,
Alertmanager is as dead as the workloads. Two complements:

- **Blackbox probing** — the **Blackbox exporter** probes URLs/TCP/ICMP
  *as a client would* (HTTP status, latency, **certificate expiry** — the
  probe that catches cert-manager failures before users do —
  [[Public Edge TLS vs Internal CA]]), feeding results back into
  Prometheus alerting. Still inside the failure domain, but it tests the
  *user path*, not component health.
- **External uptime monitoring** — something physically elsewhere: a SaaS
  (UptimeRobot, Healthchecks.io) or a self-hosted **Uptime Kuma** on a
  different network. The one monitor that survives the cluster. A
  variant worth knowing: **dead-man's-switch** alerting — a rule that
  fires *constantly*, and an external service that alerts when the
  heartbeat *stops* — turning "monitoring is down" from silence into a
  page. (Healthchecks.io is built around exactly this.)

The inventory question is blunt: **if the cluster silently went dark at
3am, what — if anything — would tell you, and whom?**

## What to record

Grafana: version, datasources, provisioned-vs-hand-built dashboards,
access model and exposure. Alerting: rule inventory (bundled/custom),
Alertmanager routes and receivers, current firing set, standing silences,
which engine owns alerting. Outside-in: blackbox targets (and cert-expiry
coverage), external monitor and its location, dead-man's-switch or not.
And the human column: for each receiver, who actually sees it — a channel,
a phone, or a void.

## Key takeaways

- Grafana's datasource list maps the observability estate; provision
  dashboards from git or accept that they're mortal.
- Rules decide (in Prometheus, with `for:` damping); Alertmanager delivers
  (grouping, routing, silences, inhibition). Audit the landing zones, not
  just the config.
- Standing silences and permanently-firing alerts are the two smells of
  normalized noise.
- Inside monitoring shares fate with the cluster: blackbox probes test the
  user path, an external monitor survives the site, and a dead-man's
  switch makes silence itself alert.
- The final test is concrete: cluster dark at 3am — what tells whom?
