# Network policy

**Tags:** [[kubernetes|tag-kubernetes]], [[networking|tag-networking]], [[security|tag-security]], [[network-policy|tag-network-policy]], [[cilium|tag-cilium]], [[inventory|tag-inventory]]

This lesson explains Kubernetes NetworkPolicy — the firewall rules of the
pod network — including the fact that quietly undermines it on many
clusters: policies only work if the CNI enforces them. It builds on
[[Pod Networking and the CNI]].

## Default: everything talks to everything

The flat pod network model means exactly what it says: by default, *every
pod can reach every other pod* — across namespaces, across teams, across
trust levels. The database pod accepts connections from a compromised
web-scraper pod in another namespace just as readily as from its own
application. Kubernetes ships with no internal segmentation at all.

**NetworkPolicy** is the built-in answer: namespaced objects that select
pods and declare what traffic they may send and receive.

## The enforcement trap

Here is the single most important fact in this lesson: **NetworkPolicy
objects do nothing by themselves.** The API server happily stores them;
enforcement is entirely the CNI plugin's job, and not every CNI does it.
Notably, **flannel — the k3s default — does not enforce NetworkPolicy** (k3s
compensates with a separate small controller, with limits worth knowing
about). Cilium and Calico enforce fully.

The failure mode is silent: you write a policy locking down the database,
`kubectl` accepts it, nothing changes, and no error ever appears. So the
first inventory question is not "what policies exist" but "**does anything
enforce them** — and has that been *tested*?" The test is two minutes: apply
a deny-all policy to a scratch namespace, exec into a pod, and check that
traffic actually stops.

## How a policy reads

A NetworkPolicy has three parts: which pods it applies to (a selector),
which directions it governs (`Ingress`, `Egress`, or both), and rules
listing allowed peers (by pod selector, namespace selector, or IP block)
and ports.

```yaml
kind: NetworkPolicy
spec:
  podSelector:
    matchLabels: { app: database }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: backend }
      ports:
        - port: 5432
```

Two semantics to internalize:

- **Selection flips the default.** An unselected pod allows everything; the
  moment *any* policy selects a pod for a direction, that direction becomes
  deny-by-default, with the policy's rules as the only exceptions. The
  policy above doesn't "block non-backends" — it makes the database
  deny-all-ingress *except* backends on 5432.
- **Policies are purely additive.** There is no deny rule and no priority
  ordering; multiple policies selecting the same pod simply union their
  allowances. This keeps reasoning simple: to know what's allowed, collect
  every policy selecting the pod and add them up.

## The standard posture: default-deny per namespace

The canonical pattern is a policy in each namespace selecting *all* pods
(`podSelector: {}`) and allowing nothing — flipping the namespace to
deny-by-default — after which each workload gets a small policy allowing
its actual flows. Two flows always need explicit re-allowing and are the
classic "why is everything broken" after a default-deny: **DNS** (egress to
CoreDNS on port 53 — nothing works without it) and any **ingress
controller** → backend traffic.

Whether a cluster has adopted this posture — everywhere, in some
namespaces, or not at all — is the inventory's segmentation headline.

## Beyond the built-in

CNIs layer extensions on the standard object, and clusters use them without
always realizing they've left portability behind: Cilium and Calico each
have their own richer policy kinds (cluster-wide scope, DNS-name-based
egress rules like "allow *.github.com", L7/HTTP-aware rules). These live as
separate CRDs (`CiliumNetworkPolicy`, `GlobalNetworkPolicy`), so an
inventory that only lists `networkpolicies` misses them — query the
CNI-specific kinds too.

## What to record

Enforcement: which engine, and the date a deny test was last actually run.
Posture: default-deny adopted where? Objects: count of NetworkPolicies per
namespace, plus any CNI-specific policy CRDs in use. And the gaps: which
namespaces have no policies at all (on an enforcing CNI, those are the
open-by-default zones).

## Key takeaways

- The pod network is default-allow everywhere; NetworkPolicy is the only
  built-in segmentation.
- Policies are stored regardless, but *enforced only by a capable CNI* —
  flannel doesn't. Test enforcement with a deny-all in a scratch namespace;
  the failure mode is silent.
- Selection flips a pod to deny-by-default for that direction; policies are
  additive allowances with no deny rules or priorities.
- The standard posture is default-deny per namespace plus per-workload
  allows — and don't forget DNS egress.
- Inventory CNI-specific policy CRDs too, or the segmentation picture will
  be incomplete.
