# Lessons

Standalone explainers, each understandable on its own. Read whichever one you
need; order doesn't matter. Lessons are grouped by topic below, and each carries
a `Tags:` line at the top for cross-cutting themes.

## Sealing & Auto-Unseal

- [[Static Auto-Unseal on Kubernetes]] — what "sealing" means, and how a plain
  32-byte key keeps OpenBao available across restarts without manual key entry.
- [[Transit Auto-Unseal]] — the stronger alternative: delegating root-key
  decryption to a separate OpenBao whose key never leaves it, and how the
  consumer is bootstrapped.
- [[Root Token Ceremonies and Shamir Shares]] — minting a superuser token
  from split key shares: the authenticated ceremony, the OTP blinding, and
  the two-key trust model between operator and share holders.

## TLS & PKI

- [[Public Edge TLS vs Internal CA]] — why a clustered service needs two kinds
  of certificate, building a private CA with cert-manager, and why one shared CA
  beats per-node self-signed certs.

## Identity & Multi-Tenancy

- [[Namespaces and OIDC Login]] — how namespaces partition one server into
  isolated tenants, how auth methods mount per namespace, and how one OIDC login
  reaches many namespaces.
- [[OIDC Login to Authorization]] — the identity chain inside one namespace:
  roles as login gates, entities and aliases, group-mapped policies, and
  templated per-person grants.

## Cluster Hardware

- [[Anatomy of a Cluster Node]] — the hardware inside one machine — CPU,
  memory, drives, NICs — what each fact means, and the shell commands that
  read them.
- [[Node Roles and Cluster Topology]] — control plane vs workers, why etcd
  wants odd numbers, and how labels and taints encode specialized roles.
- [[GPU Hardware Fundamentals]] — what identifies a GPU (model, VRAM, compute
  capability, class), PCIe vs NVLink, and the driver/CUDA stack.
- [[Out-of-Band Management and Firmware]] — BMCs (IPMI/Redfish), the firmware
  below the OS, and the power and recovery facts worth writing down.

## Host OS & Runtime

- [[The Node Software Stack]] — the layers that make a machine a node: OS and
  kernel, container runtime (containerd/CRI-O), and kubelet, with the version
  facts that matter.
- [[GPU Node Software Setup]] — the driver → container toolkit → device
  plugin chain that lets pods use GPUs, and manual install vs the GPU
  Operator.
- [[Node Configuration Essentials]] — cgroup v2, swap, the sysctls that bite,
  time sync, and the SSH/access model.

## Kubernetes Core

- [[Kubernetes Distributions]] — kubeadm, k3s, RKE2, Talos, and managed: what
  a distribution decides for you, version/skew rules, and upgrade practice.
- [[Etcd Fundamentals]] — the database the cluster *is*: deployment forms,
  why it's picky about disks, and what a real backup strategy looks like.
- [[The API Server Request Path]] — authentication → authorization →
  admission; built-in controllers, mutating/validating webhooks, and feature
  gates.
- [[Kubernetes Internal PKI]] — the cluster CA, one-year component certs, the
  first-birthday outage, and why this PKI is not your application TLS.

## Networking

- [[Pod Networking and the CNI]] — the flat pod network model, CNI plugins
  and packet modes, the three CIDRs, and kube-proxy (or its eBPF
  replacement).
- [[Network Policy]] — default-allow everywhere, the silent enforcement trap,
  policy semantics, and the default-deny posture.
- [[Getting Traffic Into the Cluster]] — NodePort → LoadBalancer (MetalLB on
  bare metal) → ingress controllers → Gateway API, plus service meshes.
- [[Cluster DNS and Egress]] — CoreDNS and external-dns, how traffic leaves
  (NAT, proxies, dependencies), and the exposure map.

## Storage

- [[The Persistent Storage Model]] — PVs, PVCs, StorageClasses, access
  modes, and CSI: the vocabulary, and how to read capacity from the objects.
- [[Cluster Storage Systems]] — local vs replicated (Longhorn, Rook-Ceph) vs
  shared (NFS): what each trade costs, and matching workloads to tiers.
- [[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]] — snapshots vs real backups,
  Velero, S3 endpoints (MinIO), and the fate-sharing test.

## Cluster Security

- [[Secrets Management on Kubernetes]] — what a Secret really is, the GitOps
  problem, and the three answers: sealed-secrets, SOPS, external-secrets +
  a manager.
- [[Cluster Authentication and RBAC]] — certificates vs OIDC for humans,
  ServiceAccounts for workloads, and reading the RBAC power map.
- [[Pod Security and Policy Engines]] — the dangerous pod-spec fields, Pod
  Security Admission per namespace, and Kyverno/Gatekeeper for the rest.
- [[Supply Chain and Runtime Security]] — registries and digests, image
  scanning as a loop, signing, Falco, and the API audit log.

## Deployment & GitOps

- [[GitOps Fundamentals]] — declared state in git plus a reconciling
  controller: Argo CD vs Flux, sync postures, repo layouts, and finding the
  islands.
- [[Helm and Kustomize]] — templating vs patching, charts and releases,
  bases and overlays, and why the repo is the release list under GitOps.
- [[CI/CD and Cluster Rebuild|CI-CD-and-Cluster-Rebuild]] — push vs pull pipelines and their
  credentials, and the rebuild-from-scratch runbook as the honesty test.

## Observability

- [[Metrics with Prometheus]] — the pull model, the exporter roster,
  kube-prometheus-stack, and retention/cardinality as the real limits.
- [[Logs and Traces]] — stdout → agent → Loki/ELK with a retention
  decision, and OpenTelemetry → Tempo/Jaeger where tracing earns its keep.
- [[Dashboards, Alerting, and Uptime|Dashboards-Alerting-and-Uptime]] — Grafana as the single pane, the
  rules → Alertmanager → receiver path, and outside-in checks for the 3am
  question.

## Platform & Workloads

- [[Operators and CRDs]] — how Kubernetes learns new kinds, the reconcile
  pattern, and the CRD census as the cluster's table of contents.
- [[Stateful Services on Kubernetes]] — databases via operators
  (CloudNativePG), the Redis loss-contract question, and HA arithmetic for
  data.
- [[GPU Scheduling and Sharing]] — whole-GPU default, time-slicing vs MIG,
  Kueue and gang scheduling, and the allocated-vs-used truth.
- [[The Workload Inventory]] — namespaces as rows, workload kinds,
  requests/limits honesty, quotas and priorities, and placement.

## External Dependencies

- [[The External Dependency Surface]] — everything the cluster needs but
  doesn't provide: LAN and power, identity/DNS/time, upstream services, and
  the credential ledger.
