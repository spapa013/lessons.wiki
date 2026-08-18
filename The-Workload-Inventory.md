# The workload inventory

**Tags:** [[kubernetes|tag-kubernetes]], [[workloads|tag-workloads]], [[namespaces|tag-namespaces]], [[quotas|tag-quotas]], [[scheduling|tag-scheduling]], [[inventory|tag-inventory]]

This lesson covers taking stock of what a cluster actually *runs*:
namespaces as the unit of accounting, the workload kinds and how to
enumerate them, resource requests/limits and quotas, and the priority and
placement machinery that decides what survives contention. It's the
capstone the other inventory lessons feed into.

## Namespaces: the rows of the inventory

A **namespace** is Kubernetes's unit of grouping — names, RBAC
([[Cluster Authentication and RBAC]]), NetworkPolicy ([[Network Policy]]),
Pod Security labels ([[Pod Security and Policy Engines]]), and quotas all
attach at namespace grain. So the workload inventory is naturally a table
with one row per namespace, and the first pass is attribution:
`kubectl get ns` and, for each — *what is this, who owns it, why does it
exist?* Clusters accumulate namespaces like drawers accumulate cables;
the unattributable ones are the finding. (A namespace that's empty is
cheap; delete-or-document is still worth deciding, since its RBAC and
quotas linger.)

## The workload kinds

Inside each namespace, everything running reduces to a few kinds, each
implying its shape:

- **Deployment** — interchangeable replicas, the stateless default.
- **StatefulSet** — stable identities and per-pod storage
  ([[Stateful Services on Kubernetes]]).
- **DaemonSet** — one per node: the infrastructure signature (CNI, log
  agents, node-exporter). A DaemonSet you can't attribute is either
  infrastructure you forgot or a problem.
- **Job / CronJob** — run-to-completion and its schedule. CronJobs are
  where forgotten automation hides: `kubectl get cronjobs -A`, then ask
  which ones anyone still wants, and which have been failing silently
  (`kubectl get jobs -A` shows the wreckage).
- Bare pods — unmanaged by anything; on a healthy cluster, rare and
  explainable (debug leftovers usually).

`kubectl get all -A` is the quick sweep (despite its name it omits some
kinds; add `cronjobs`, `ingresses`, `pvc`). Attribution — what installed
each thing — comes from labels (`helm.sh/chart`,
`app.kubernetes.io/managed-by`, Argo/Flux ownership labels), tying every
workload back to its Helm release or GitOps app
([[Helm and Kustomize]], [[GitOps Fundamentals]]).

## Requests, limits, and what the numbers mean

Every container can declare **requests** (what the scheduler reserves —
the number placement math uses) and **limits** (the ceiling enforcement —
CPU throttles at its limit; memory *kills* at its limit, the OOMKill).
Four postures, all common:

- Neither set — the pod schedules anywhere, promises nothing, and is first
  against the wall under memory pressure (**BestEffort**).
- Requests only — scheduled honestly, can burst (**Burstable**).
- Requests = limits — fully predictable (**Guaranteed**), highest
  eviction protection.
- Limits without thought — the classic self-inflicted OOMKill loop.

The inventory interest is aggregate honesty: total *requests* vs node
capacity says whether the cluster is over-committed on paper; actual
*usage* vs requests (from [[Metrics with Prometheus]]) says whether the
paper is fiction. Unset-requests workloads are invisible to that math —
flag them.

## Quotas and priorities: rationing and triage

Two mechanisms turn a shared cluster from first-come-first-served into
policy:

- **ResourceQuota** — per-namespace caps: total CPU/memory requests, PVC
  storage, object counts, even GPUs (`requests.nvidia.com/gpu` — the
  static sibling of Kueue's dynamic quotas,
  [[GPU Scheduling and Sharing]]). Usually paired with **LimitRange**,
  which defaults requests/limits per container so the quota math can't be
  dodged by omission.
- **PriorityClass** — a rank per workload. When resources run out, higher
  priority *preempts* lower: the scheduler evicts lesser pods to place
  greater ones. System components ship with the highest ranks
  (`system-node-critical`…); a cluster's own classes (or their absence —
  everything priority 0, contention resolved by chance) encode what it
  values under pressure.

Both are enumerable in one line each (`kubectl get resourcequota -A`,
`kubectl get priorityclasses`), and their *absence* is as much a fact as
their content.

## Placement: why things run where they do

The last decoder ring for "why is this pod on that node": **nodeSelector**
and **affinity** (attraction to labeled nodes), **tolerations** (permission
to ignore taints — [[Node Roles and Cluster Topology]]), and **topology
spread / anti-affinity** (don't co-locate my replicas — the spread check
from the stateful lesson). Inventorying placement rules for the important
workloads answers the availability question hardware alone can't: *is
anything that matters pinned to one node?*

## What to record

Per namespace: owner, purpose, PSA/quota/policy posture, workload census
with attribution. Cluster-wide: the CronJob audit, unset-requests
offenders, requests-vs-capacity and usage-vs-requests totals,
PriorityClass scheme, and the pinned-to-one-node list. Every row should
trace to a manager (GitOps app, Helm release, operator) — the untraceable
rows are the real inventory yield.

## Key takeaways

- Inventory by namespace: attribute every one, then census its workloads
  by kind — kinds imply shape (DaemonSet = infrastructure, CronJob =
  possibly-forgotten automation).
- Requests are scheduling truth, limits are enforcement; aggregate
  requests-vs-capacity and usage-vs-requests are the two honesty numbers.
- Quotas + LimitRanges ration namespaces; PriorityClasses decide what
  survives pressure — absence of both is also a policy, just an
  accidental one.
- Placement rules (selectors, tolerations, spread) explain the pod map
  and expose single-node pinning.
- The goal is attribution: every workload traceable to an owner and a
  manager. What can't be traced is the finding.
