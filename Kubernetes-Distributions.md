# Kubernetes distributions

**Tags:** [[kubernetes|tag-kubernetes]], [[distributions|tag-distributions]], [[k3s|tag-k3s]], [[upgrades|tag-upgrades]], [[inventory|tag-inventory]]

This lesson explains what a Kubernetes *distribution* is, how the common ones
differ, and which version and upgrade facts belong in an inventory. It
assumes you know the control-plane/worker split
([[Node Roles and Cluster Topology]]) and the per-node software stack
([[The Node Software Stack]]).

## Same Kubernetes, different packaging

Kubernetes itself is a set of open-source components — API server, scheduler,
controller manager, kubelet. A **distribution** is a particular way of
packaging, installing, and operating those components. The API you interact
with is the same everywhere; what differs is everything around it: how the
cluster is bootstrapped, what's bundled by default, and who is responsible
for keeping it healthy.

The common families:

- **kubeadm** — the upstream bootstrapper: closest to "plain Kubernetes."
  You bring the OS, runtime, CNI, and everything else; it wires up the
  control plane (as static pods) and hands you a bare cluster. Maximum
  transparency, maximum assembly required.
- **k3s** — a single-binary distribution built for small clusters and edge
  use. One process runs all control-plane components; sensible defaults are
  bundled (CNI, ingress, local storage, embedded database), each replaceable.
- **RKE2** — k3s's security-hardened sibling: same single-binary ergonomics,
  tuned toward compliance-oriented defaults.
- **Talos** — an immutable OS *and* distribution in one: the machine boots
  straight into Kubernetes, there's no shell, and all configuration is
  declarative through an API.
- **Managed services** (EKS, GKE, AKS) — the cloud runs the control plane;
  you never see those machines. Relevant here mostly as contrast: on-prem
  clusters own every layer the cloud would otherwise hide.

Which distribution a cluster runs is its most structural fact: it determines
where configuration lives, how upgrades work, and what's bundled versus
hand-installed.

## Reading the version

Kubernetes versions are `major.minor.patch` (e.g. `v1.31.4`). Three minor
releases ship per year, and upstream supports roughly the three most recent
minors (about 14 months each) — older than that means no security patches.

`kubectl version` shows the client and API-server versions, and node version
strings often reveal the distribution in their suffix: `v1.31.4+k3s1`,
`v1.31.4+rke2r1`. A plain `v1.31.4` suggests kubeadm or vanilla builds.

Two version rules shape upgrade planning:

- **One minor at a time** — control planes upgrade 1.30 → 1.31 → 1.32, never
  skipping.
- **Skew policy** — components may lag the API server within defined limits
  (kubelets up to three minors older, never newer; see
  [[The Node Software Stack]]).

## Upgrade cadence as an inventory fact

An inventory records not just the current version but the *practice* around
it:

- How far behind upstream is the cluster, and is the running minor still in
  its support window?
- What performs upgrades — `kubeadm upgrade`, replacing the k3s binary, a
  system-upgrade controller, image replacement (Talos)?
- What's the cadence — every minor, security-only, or "whenever someone
  remembers"? An honest answer here predicts more outages than any hardware
  fact.

## What the distribution decided for you

Distributions bundle opinions, and the inventory should separate "chosen"
from "shipped by default." A k3s cluster, for example, arrives with a CNI
(flannel), an ingress controller (Traefik), a service load balancer
(klipper-lb), local-path storage, and an embedded database instead of etcd —
any of which may have been replaced. For each bundled default, the inventory
answer is one of three: *in use as shipped*, *replaced with X*, or
*disabled*. That triage is quick and surfaces surprises — components running
that nobody remembers choosing.

## What to record

Distribution and exact version (with suffix); install method and where its
configuration lives (e.g. `/etc/rancher/k3s/config.yaml`,
`/etc/kubernetes/`); the bundled-defaults triage; upgrade mechanism and
cadence; and whether the running minor is still supported upstream. The
storage the control plane state lives in gets its own lesson —
[[Etcd Fundamentals]].

## Key takeaways

- A distribution is packaging and opinions around the same core components;
  it's the fact that determines where everything else is configured.
- Versions are three-per-year minors with a ~14-month support window;
  upgrades go one minor at a time within the skew policy.
- Version suffixes (`+k3s1`, `+rke2r1`) identify the distribution from
  `kubectl get nodes` alone.
- Inventory the bundled defaults explicitly: in use, replaced, or disabled.
- Record the upgrade *practice*, not just the version — cadence and
  mechanism matter more than the number.
