# GPU scheduling and sharing

**Tags:** [[kubernetes|tag-kubernetes]], [[gpu|tag-gpu]], [[nvidia|tag-nvidia]], [[scheduling|tag-scheduling]], [[batch|tag-batch]], [[inventory|tag-inventory]]

This lesson covers how GPUs are divided among workloads — whole-GPU
allocation, time-slicing, MIG, and MPS — and the batch/ML layer (Kueue,
Ray, JupyterHub) that decides *whose* job runs when the GPUs are scarce.
It completes the GPU arc begun by [[GPU Hardware Fundamentals]] (the
silicon) and [[GPU Node Software Setup]] (the plumbing).

## The default: whole, exclusive, unenforced-ly yours

Out of the box ([[GPU Node Software Setup]]), `nvidia.com/gpu: 1` grants a
pod one *entire* GPU, exclusively — no other pod is scheduled onto it. Two
frictions follow. First, GPUs can't be *over*-requested the way CPU can:
there's no `requests` vs `limits` split, no sharing by default — a
notebook pod holding a GPU while its human sleeps wastes the whole card.
Second, utilization data (DCGM, [[Metrics with Prometheus]]) routinely
shows exactly that: allocated ≠ used is *the* GPU cluster finding.

Sharing mechanisms exist to close that gap, each with a different
honesty about isolation:

## Time-slicing: cheap and honest about nothing

**Time-slicing** is device-plugin configuration that advertises one
physical GPU as N schedulable ones (`nvidia.com/gpu: 4` from one card).
The processes simply take turns on the hardware; there is **no isolation
of memory or compute** — one tenant can OOM the card for everyone, and
performance interference is unbounded. It's the right tool for the
classic homelab/dev case — many bursty, small consumers (notebooks, light
inference) on one card — and the wrong tool for anything needing
guarantees. Inventory-wise it's invisible from the hardware: only the
device-plugin ConfigMap reveals that "4 GPUs" is one card wearing masks.

## MIG: real partitions, datacenter cards only

**MIG** (*Multi-Instance GPU* — A100/H100-class,
[[GPU Hardware Fundamentals]]) carves one GPU into up to seven
hardware-isolated instances, each with its own memory slice and compute
units — real walls, not turn-taking. Instances appear as distinct
schedulable resources (e.g. `nvidia.com/mig-3g.20gb`). The trades: fixed
partition geometries (not arbitrary splits), reconfiguration is
disruptive, and consumer cards need not apply. **MPS** rounds out the
menu — cooperative sharing with better concurrency than time-slicing and
weaker isolation than MIG; niche in practice.

The inventory question for every shared GPU is the same: *which mechanism,
configured where, and do consumers know they're sharing?*

## Queueing: who waits, and in what order

Sharing divides a card; **queueing** divides *time on the cluster*. The
default scheduler has no notion of "run when resources free up, in fair
order" — a too-big pod just sits Pending forever. The batch layer fixes
this:

- **Kueue** — the Kubernetes-native job queue: jobs wait in namespace
  queues; **quotas per team** decide admission; borrowing lets idle quota
  flow between teams; preemption reclaims it. This is the fairness
  machinery for shared-GPU clusters.
- **Volcano** — the elder alternative, strong on **gang scheduling**
  (all-or-nothing placement for multi-pod jobs — essential for distributed
  training, where 7 of 8 workers running means 8 workers' worth of GPUs
  burning while nothing progresses).

## The ML platform layer

Above scheduling sits whatever users actually touch — and for the
inventory, each is a GPU *consumer* with its own idle-holding behavior:

- **JupyterHub** — per-user notebook pods, each potentially pinning a GPU
  for a session's (or a week's) duration; culling idle notebooks is the
  single highest-yield utilization setting.
- **Ray** — a distributed-compute framework (with KubeRay operator);
  clusters of worker pods that scale with load, holding GPUs while up.
- **Kubeflow / training operators** — Job-style training runs; the
  well-behaved consumers, releasing on completion.

## What to record

Per GPU: allocation mode (whole / time-sliced ×N / MIG geometry / MPS) and
where that's configured (device-plugin or GPU Operator ConfigMap). Cluster:
queueing system and its quota/preemption config per team; gang scheduling
available or not. Platform: the consumer list (JupyterHub culling config,
Ray autoscaling bounds, training operators). And the utilization truth:
allocated-vs-used from DCGM over a representative week — the number that
justifies (or indicts) the whole setup.

## Key takeaways

- Default GPU allocation is whole and exclusive; the waste it causes is
  measurable (DCGM) and is the finding that motivates sharing.
- Time-slicing multiplies capacity with zero isolation; MIG partitions
  with hardware walls on datacenter cards; the config lives in the device
  plugin, not the hardware.
- Pending-forever is the default scheduler's only queue; Kueue (quotas,
  borrowing, preemption) and Volcano (gang scheduling) are the batch
  answers.
- Platform layers (JupyterHub, Ray) are the idle-GPU holders — inventory
  their culling and scaling settings, not just their presence.
- The one metric that grades it all: allocated vs actually-used GPU time.
