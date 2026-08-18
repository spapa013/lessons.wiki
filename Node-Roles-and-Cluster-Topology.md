# Node roles and cluster topology

**Tags:** [[kubernetes|tag-kubernetes]], [[topology|tag-topology]], [[high-availability|tag-high-availability]], [[etcd|tag-etcd]], [[inventory|tag-inventory]]

This lesson explains the *roles* machines play in a Kubernetes cluster — what
a control-plane node actually does, why control planes come in odd numbers,
and how roles are expressed so the scheduler respects them. It assumes you
know a cluster is a set of machines, and not much else.

## Two kinds of node

Every Kubernetes cluster divides its machines into two logical roles:

- **Control-plane nodes** run the components that *decide* what the cluster
  does: the **API server** (the front door every `kubectl` command and every
  controller talks to), the **scheduler** (which picks a node for each new
  pod), the **controller managers** (loops that drive actual state toward
  declared state), and usually **etcd** (the database holding every object in
  the cluster).
- **Worker nodes** run the actual workloads. Each runs a **kubelet** (the
  agent that starts and watches containers) and a container runtime.

The split is logical, not physical: one machine can hold both roles. Small
clusters often run workloads on control-plane nodes; larger ones dedicate
control-plane machines so a runaway workload can't starve the components
managing the cluster.

Clusters often add informal specialized roles on top — e.g. **storage nodes**
(machines with the big drives, running the distributed-storage daemons) or
**GPU nodes**. These aren't Kubernetes concepts; they're conventions expressed
through labels and taints (below).

## Why control planes come in odd numbers

etcd, the cluster database, replicates across the control-plane nodes and
requires a **quorum** — a strict majority — to accept writes. That arithmetic
drives cluster topology:

| Members | Quorum | Survives |
|---|---|---|
| 1 | 1 | 0 failures |
| 2 | 2 | 0 failures |
| 3 | 2 | 1 failure |
| 5 | 3 | 2 failures |

Two members are *worse* than one (either failing halts writes), and even
numbers in general add risk without adding tolerance — hence 1, 3, or 5.
A single control-plane node is a fine, common choice for small or home
clusters; the trade is that when it's down, you can't change anything —
though already-running workloads keep running, because kubelets don't need
the API server to keep existing containers alive.

For the inventory: record how many control-plane nodes exist, whether etcd
runs on them or externally, and whether workloads are allowed on them.

## How roles are expressed: labels and taints

Kubernetes encodes roles with two mechanisms, both visible in the inventory:

- **Labels** are key/value tags on a node, e.g.
  `node-role.kubernetes.io/control-plane=` or `gpu=true`. Workloads *opt in*
  to nodes via label selectors ("schedule me on a node labeled `gpu=true`").
- **Taints** are the inverse: a taint on a node *repels* all pods that don't
  carry a matching **toleration**. Control-plane nodes are typically tainted
  so ordinary workloads stay off; a dedicated GPU node might be tainted so
  only GPU jobs land on it and its expensive hardware isn't wasted on
  routine pods.

Rule of thumb: labels attract, taints repel. `kubectl get nodes --show-labels`
and `kubectl describe node <name>` (Taints section) show both. Any
label/taint scheme in use is part of the cluster's topology and belongs in
the inventory — it's the difference between "8 identical workers" and "6
general workers, 2 GPU-reserved".

## Topology beyond roles

Two more topology facts round out the picture:

- **Failure domains** — which nodes share a rack, a power circuit, a switch,
  or a hypervisor. Kubernetes can spread replicas across zones it knows about
  (via topology labels), but only if someone recorded which node is where.
  In a small cluster this may be as simple as "all nodes share one power
  strip" — worth writing down precisely because it's the whole cluster's
  single point of failure.
- **The API endpoint** — clients need one address for the API server. With
  multiple control-plane nodes, that's a virtual IP or load balancer in front
  of them; with one, it's just that node's address, and that address's
  availability is the cluster's availability.

## What to record

For the inventory, per node: its role(s), the labels and taints that encode
them, and its failure-domain facts (rack, power, host machine if virtual).
For the cluster: control-plane count, etcd placement, the API endpoint and
what stands behind it, and whether control-plane nodes accept workloads.

The hardware inside each machine is covered in
[[Anatomy of a Cluster Node]].

## Key takeaways

- Control-plane nodes decide (API server, scheduler, controllers, etcd);
  workers run the workloads. The roles can share a machine.
- etcd needs a majority to accept writes, so control planes come in odd
  numbers; 3 is the smallest fault-tolerant count, and 1 is fine when the
  trade-off is understood.
- When the control plane is down, existing workloads keep running — you just
  can't change anything.
- Labels attract workloads to nodes; taints repel workloads that don't
  tolerate them. Specialized roles (storage, GPU) are conventions built from
  these two primitives.
- Topology includes failure domains and the API endpoint — record what
  shares power, network, or hardware, because that's where correlated
  failures come from.
