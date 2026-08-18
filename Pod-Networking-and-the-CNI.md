# Pod networking and the CNI

**Tags:** [[kubernetes|tag-kubernetes]], [[networking|tag-networking]], [[cni|tag-cni]], [[cilium|tag-cilium]], [[kube-proxy|tag-kube-proxy]], [[inventory|tag-inventory]]

This lesson explains how pods get network connectivity — the Kubernetes
network model, the CNI plugin that implements it, the address ranges
involved, and kube-proxy's role — and which of those facts belong in an
inventory. It assumes you know what pods and nodes are.

## The model: every pod is a first-class network citizen

Kubernetes imposes a simple, strict network model: every pod gets its own IP
address, every pod can reach every other pod on that IP *without NAT*,
regardless of which nodes they're on. No port juggling, no "container 3 on
port 8081" — each pod behaves like a small host on a big flat network.

Kubernetes itself doesn't implement any of this. It delegates to a **CNI
plugin** (*Container Network Interface* — the standard for "here's a new
pod, wire it up"), and the plugin decides how packets actually move between
nodes: encapsulated in a **VXLAN** tunnel (packets wrapped inside UDP —
works on any underlying network), routed natively (faster, needs the
underlying network to cooperate), or via eBPF programs in the kernel.

The common choices: **Cilium** (eBPF-based, feature-rich), **Calico**
(routing-oriented, mature policy support), and **flannel** (minimal —
connectivity only, notably *no* NetworkPolicy enforcement — and the bundled
default in k3s). Which plugin, which version, and which packet mode
(encapsulated vs routed) are the top inventory facts, because everything
else in cluster networking sits on this layer.

## Three address spaces

A cluster juggles three IP ranges, fixed at install time, and the inventory
should record all three:

- **Node network** — the real LAN the machines sit on, e.g.
  `192.168.1.0/24`.
- **Pod CIDR** — the range pods draw from, e.g. `10.42.0.0/16`, typically
  carved into a per-node slice.
- **Service CIDR** — the range for Service virtual IPs, e.g.
  `10.43.0.0/16`.

The pod and service ranges are *internal* — invisible outside the cluster —
but they must not overlap each other or any real network the cluster needs
to reach (the classic mistake: pod CIDR collides with the office VPN range,
and pods mysteriously can't reach anything behind the VPN). Sizing is fixed
up front: pods-per-node and nodes-per-cluster ceilings both derive from how
these ranges were carved.

## Services and kube-proxy

A pod IP is ephemeral — pods are replaced constantly, each new one with a
new address. A **Service** is the stable front: a fixed virtual IP (from the
service CIDR) that load-balances to whatever pods currently match its
selector.

That virtual IP doesn't "exist" anywhere — no interface holds it. Something
on every node must intercept traffic to it and rewrite the destination
to a real pod IP. Classically that's **kube-proxy**, running per node in one
of two modes:

- **iptables** mode — appends packet-rewriting rules to the kernel firewall;
  simple, ubiquitous, degrades at very large service counts.
- **IPVS** mode — uses the kernel's dedicated load-balancing subsystem;
  better at scale.

Increasingly, though, the answer is **neither**: eBPF-based CNIs like Cilium
can replace kube-proxy entirely, handling service translation in eBPF. So
the inventory question is not just "which kube-proxy mode" but "is
kube-proxy even present, or has the CNI absorbed its job" —
`kubectl get ds -n kube-system` (a kube-proxy DaemonSet, or its absence)
answers it.

## Reading it off a cluster

- CNI: look for the plugin's DaemonSet/operator
  (`kubectl get pods -n kube-system`) and its version from the image tag;
  its config lives in `/etc/cni/net.d/` on each node.
- CIDRs: `kubectl cluster-info dump | grep -m1 cluster-cidr` (pod range) and
  `grep service-cluster-ip-range` in the API server flags; on k3s both are
  in the server config.
- Mode: the CNI's own config states encapsulation vs native routing
  (`cilium status` spells it out on Cilium clusters).

## What to record

CNI plugin, version, and packet mode; the three CIDRs and the per-node pod
slice size; kube-proxy present/absent and its mode; anything unusual about
the node network (VLANs, jumbo frames/MTU — encapsulation shaves bytes off
the MTU, and MTU mismatches produce maddening "some connections hang"
symptoms). Whether the CNI *enforces NetworkPolicy* is deliberately deferred
— it's the subject of [[Network Policy]].

## Key takeaways

- The model is flat: every pod gets a routable-within-the-cluster IP, no
  NAT between pods. The CNI plugin implements it; Kubernetes only defines it.
- Three address spaces — node, pod, service — fixed at install; overlaps
  with real networks cause the classic unreachable-VPN bug.
- Services are virtual IPs rewritten on every node — by kube-proxy
  (iptables or IPVS) or by an eBPF CNI that replaced it. Find out which.
- Record CNI, version, packet mode, CIDRs, and MTU quirks — the whole
  networking stack above depends on them.
