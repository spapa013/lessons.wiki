# Supply chain and runtime security

**Tags:** [[kubernetes|tag-kubernetes]], [[security|tag-security]], [[images|tag-images]], [[scanning|tag-scanning]], [[falco|tag-falco]], [[audit|tag-audit]], [[inventory|tag-inventory]]

This lesson covers the two ends of workload security that admission-time
policy ([[Pod Security and Policy Engines]]) doesn't reach: *before* — where
container images come from and what's inside them (the supply chain) — and
*after* — watching what's actually happening on a running cluster (runtime
security and audit logs).

## The supply chain: what are we actually running?

Every workload is an image pulled from somewhere, built by someone, atop
layers built by someone else. Supply-chain security is making each link in
that sentence checkable.

### Provenance: where images come from

The inventory starts with the registry list: which registries is this
cluster *actually* pulling from (`kubectl get pods -A -o jsonpath=...` over
image fields, or the policy engine's reports)? Typical reality: Docker Hub,
ghcr.io, quay.io, a cloud registry, plus — in mature setups — one
*internal* registry (Harbor, or a cloud/private registry) through which
everything is supposed to flow. Two hygiene items travel with this:

- **Tags are mutable** — `myapp:latest`, and even `myapp:1.2`, can point at
  different bytes tomorrow. Deploying by **digest**
  (`myapp@sha256:...`) — or resolving tags to digests at deploy time — is
  what makes "what are we running" answerable at all.
- **Pull credentials** — registry secrets (`imagePullSecrets`) are
  credentials like any other ([[Secrets Management on Kubernetes]]), and
  Docker Hub's anonymous rate limits are a standing availability
  dependency ([[Cluster DNS and Egress]]).

### Scanning: what's inside them

A **vulnerability scanner** unpacks an image and matches its packages
against CVE databases. **Trivy** is the ubiquitous open-source choice;
Harbor embeds scanning into the registry; the **Trivy Operator** runs scans
*in-cluster* against what's actually deployed — closing the gap between
"we scan at build" and "that image has been running, unrebuilt, for a
year." Scanning only matters as a *loop*: scan → triage (base-image CVEs
mostly wash out as noise; the fixable criticals don't) → rebuild. The
inventory question is whether the loop exists and where it runs (CI,
registry, cluster), not whether a scanner is nominally installed.

### Signing: proving who built them

**Signing** (cosign/Sigstore) attaches a verifiable signature to an image
digest; a policy engine or admission controller can then *require* valid
signatures — turning "images only from our CI" from convention into
enforcement. Adoption is real but uneven; most small clusters run without
it, which is simply a fact for the inventory.

## Runtime security: watching the live cluster

Everything so far inspects things *before* they run. **Runtime security**
watches behavior — because a perfectly scanned, policy-compliant workload
can still be exploited at runtime, and the first sign is behavioral: a
shell spawning in a container that never spawns shells, a crypto-miner's
network pattern, an unexpected read of `/etc/shadow`.

**Falco** is the standard open-source tool: it taps kernel-level events
(syscalls, via eBPF) on every node, matches them against rules — dozens
ship built-in — and emits alerts. The operational truths: it's a detector,
not a preventer (something must *receive* and act on alerts — a Slack
channel nobody reads is not a control), and its value tracks the tuning
effort — untuned, it cries wolf; tuned, it's the earliest tripwire you
have. Small clusters often reasonably skip it; the inventory just says so.

## Audit logging: the API server's flight recorder

The other "after" control is the **audit log**: the API server can record
every request — who, what, when, from where — per a configurable **audit
policy** (what to log at what detail). It's the forensic record for "who
deleted that namespace" and "what did that leaked token touch," and it's
**off by default** on most distributions. If on: where do the logs go, how
long are they kept, and does anything watch them
(they'll meet the logging pipeline in the observability lessons)? If off:
a one-line inventory fact that surprises people later.

## What to record

Registries in actual use, the internal-registry story (or its absence),
digest-vs-tag practice, pull-credential locations. Scanning: tool, where
in the pipeline it runs, whether the rebuild loop closes. Signing:
enforced, present, or absent. Falco (or kin): present, alert destination,
tuning state. Audit logging: policy, destination, retention — or "off."
None of these are pass/fail; the inventory's job is an honest map of which
controls exist and which are conscious gaps.

## Key takeaways

- Supply chain = provenance (registries, digests over mutable tags),
  contents (scanning as a rebuild *loop*, not a checkbox), and identity
  (signing, where adopted).
- The in-cluster scan matters as much as the CI scan — images age in
  production.
- Runtime security (Falco) detects behavior post-deploy; it's only as good
  as whoever receives the alerts.
- API audit logging is the cluster's flight recorder and is usually off by
  default — know which, where it goes, and for how long.
- Record conscious gaps as gaps: "no signing, accepted" is inventory;
  silence is not.
