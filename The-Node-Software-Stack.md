# The node software stack

**Tags:** [[kubernetes|tag-kubernetes]], [[linux|tag-linux]], [[containerd|tag-containerd]], [[kubelet|tag-kubelet]], [[inventory|tag-inventory]]

This lesson explains the software layers that turn a bare machine into a
Kubernetes node — operating system, kernel, container runtime, and kubelet —
what each layer does, and which version facts belong in an inventory. It
assumes you know what a node is (see [[Anatomy of a Cluster Node]] for the
hardware beneath).

## The layers

Every worker node runs the same stack, each layer driving the one below:

```
Kubernetes control plane
        ▼  (API)
kubelet                  — the node agent
        ▼  (CRI)
container runtime        — containerd or CRI-O
        ▼
Linux kernel             — namespaces, cgroups, networking
        ▼
hardware
```

A container is not a kernel object — it's a process the kernel isolates using
**namespaces** (private views of the network, filesystem, process table) and
**cgroups** (resource accounting and limits). The container runtime assembles
those primitives; the kubelet tells it what to run.

## The operating system

The distro is the base fact: what it is, which release, and how it's kept
patched. Two philosophies show up in clusters:

- **General-purpose distros** (Ubuntu, Debian, Rocky) — familiar, SSH-able,
  package-managed. You (or automation) own patching and configuration drift.
- **Minimal / immutable node OSes** (Talos, Flatcar, Bottlerocket) — stripped
  to just what Kubernetes needs, configured declaratively, upgraded by
  replacing the whole image rather than patching in place. Often no SSH and
  no package manager at all.

The **kernel version** deserves its own line in the inventory, separate from
the distro. Modern cluster networking (eBPF-based CNIs like Cilium) and
cgroup v2 both set kernel version floors, so "Ubuntu 22.04" is less useful
than "kernel 6.8".

## The container runtime

The **container runtime** is the daemon that actually pulls images and starts
containers. Kubernetes talks to it over a standard interface, the **CRI**
(*Container Runtime Interface*), and the two mainstream implementations are
**containerd** and **CRI-O**. (Docker as a node runtime is history — its CRI
shim was removed in Kubernetes 1.24; `docker` on a node today is at most a
developer convenience, not what runs pods.)

Beneath either sits **runc**, the low-level tool that makes the actual kernel
calls — worth knowing the name because GPU support hooks in at this level
(see [[GPU Node Software Setup]]).

Runtime facts for the inventory: which runtime, its version, and any
non-default configuration — private registry mirrors, registry credentials,
and extra runtime handlers (the `nvidia` handler being the common one).
`crictl` is the runtime-agnostic CLI for poking at it directly.

## The kubelet

The **kubelet** is the agent that registers the machine as a node, watches
the API server for pods assigned to it, drives the runtime to make them real,
and reports status back. Its version is effectively "the node's Kubernetes
version" and is the version fact people mean when they say a node is on 1.31.

Versions may legitimately differ across the cluster mid-upgrade, and
Kubernetes defines how far apart they may drift — the **version skew
policy**: a kubelet may be *older* than the API server (up to three minor
versions on recent releases) but never *newer*. An inventory that records
kubelet version per node makes skew visible at a glance.

## Reading it all at once

Kubernetes reports every layer of this stack per node, which makes this the
easiest inventory section to fill:

```
kubectl get nodes -o wide
```

shows, per node: kubelet version, OS image, kernel version, and container
runtime with its version. The same data lives in `kubectl describe node`
under *System Info*. A per-node inventory row:

| Field | Example |
|---|---|
| OS image | Ubuntu 24.04.2 LTS |
| Kernel | 6.8.0-45 |
| Runtime | containerd 1.7.20 |
| kubelet | v1.31.4 |

Consistency is the thing to check: identical roles should run identical
stacks, and any node that differs should differ for a reason you can name.

How the node is *tuned* — cgroup version, swap, sysctls, time sync — is the
subject of [[Node Configuration Essentials]].

## Key takeaways

- The stack is kernel → container runtime (containerd/CRI-O, via CRI) →
  kubelet → control plane; containers are kernel namespaces + cgroups, not a
  separate machine.
- Record distro *and* kernel version separately — CNIs and cgroup v2 care
  about the kernel, not the distro name.
- The kubelet version is the node's Kubernetes version; skew policy allows
  older-than-API-server, never newer.
- `kubectl get nodes -o wide` fills this whole inventory section in one
  command; the real work is checking consistency across nodes.
