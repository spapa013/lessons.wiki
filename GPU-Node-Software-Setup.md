# GPU node software setup

**Tags:** [[gpu|tag-gpu]], [[nvidia|tag-nvidia]], [[cuda|tag-cuda]], [[kubernetes|tag-kubernetes]], [[containerd|tag-containerd]], [[inventory|tag-inventory]]

This lesson explains the software chain that lets a container use a GPU on a
Kubernetes node — kernel driver, container toolkit, and device plugin — and
the two ways clusters typically install and manage that chain. The hardware
side (models, VRAM, interconnects) is covered in
[[GPU Hardware Fundamentals]]; here we cover everything that must be true on
the node for `nvidia-smi` to work *inside a pod*.

## The chain, end to end

Three pieces must cooperate before a pod can touch a GPU:

```
pod requests nvidia.com/gpu: 1
        ▼
device plugin        — advertises GPUs to Kubernetes, picks which one
        ▼
container toolkit    — injects the GPU into the container at start
        ▼
kernel driver        — makes the GPU exist as a device at all
```

Each layer fails differently, which is why knowing the chain matters: no
driver and the node itself can't see the GPU; no toolkit and containers
can't; no device plugin and *Kubernetes* can't — pods requesting a GPU stay
Pending even though `nvidia-smi` works fine on the host.

## Layer 1: the kernel driver

The NVIDIA **kernel driver** is host software that makes the GPU a usable
device (`/dev/nvidia0`, …). Two facts from the hardware lesson bear
repeating because they're the top inventory items here: the driver version
caps which CUDA versions can run, and containers bring their own CUDA — the
node provides *only* the driver. `nvidia-smi` on the host shows both the
driver version and the maximum CUDA it supports.

## Layer 2: the NVIDIA container toolkit

Containers are isolated from the host by design, so a plain container can't
see `/dev/nvidia0` or the driver's libraries. The **NVIDIA container
toolkit** bridges that: it hooks into the container runtime (as a runtime
handler, usually named `nvidia`, wrapping runc) and, for GPU-flagged
containers, mounts the device nodes and the driver's user-space libraries
into the container at start.

That injection is *why* a CUDA container works on any node regardless of
driver version: the container brings CUDA, and the toolkit slips the
matching host driver libraries in beneath it at runtime.

Inventory facts: toolkit version, and how the runtime is wired — whether
`nvidia` is a named handler selected via a Kubernetes **RuntimeClass**, or
set as the node's default runtime (a common shortcut on all-GPU nodes; worth
recording because it means *every* container passes through the hook).

## Layer 3: the device plugin

Kubernetes doesn't know what a GPU is. The **device plugin** is a small
NVIDIA-provided agent (a DaemonSet) that discovers the node's GPUs and
advertises them to the kubelet as a countable resource: `nvidia.com/gpu`.
Pods then request GPUs exactly like CPU or memory:

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

The scheduler places the pod on a node with a free GPU, and the plugin tells
the kubelet which device the container gets. Two properties worth knowing:
GPUs are allocated *whole* by default (sharing schemes like time-slicing or
MIG are separate, later configuration), and a GPU request is exclusive — two
pods can't be granted the same device.

`kubectl describe node <gpu-node>` shows `nvidia.com/gpu` under Capacity if
the whole chain is healthy — a one-line health check for all three layers.

## Two ways to run the chain: manual vs GPU Operator

Everything above can be installed by hand — driver from distro packages,
toolkit from NVIDIA's repo, device plugin as a DaemonSet manifest. The
alternative is the **NVIDIA GPU Operator**, which runs on the cluster and
manages the whole chain itself: it can install the driver *as a container*,
configure the toolkit, run the device plugin, and add extras like the DCGM
metrics exporter — keeping all versions consistent from one place.

The trade: manual installs are simple and transparent but drift per node;
the operator centralizes versioning and scales to many nodes, at the cost of
more moving parts. Which approach a cluster uses is a top-line inventory
fact, because it determines where every other fact in this lesson is
configured — and mixing the two (host-installed driver *plus* operator
expecting to manage drivers) is a classic source of breakage.

## What to record

Per GPU node: driver version and how installed (host packages vs operator),
toolkit version, runtime wiring (RuntimeClass vs default). Per cluster:
device plugin or GPU Operator version, whether DCGM metrics are exported,
and any sharing configuration (or "whole GPUs only"). Then the one-line
check: does `nvidia.com/gpu` appear in node capacity, and does its count
match the physical cards.

## Key takeaways

- The chain is driver → container toolkit → device plugin; each layer's
  failure looks different, and `nvidia.com/gpu` in node capacity proves all
  three are healthy.
- The node provides the driver; containers bring CUDA; the toolkit injects
  the host driver libraries into containers at start.
- The device plugin makes GPUs a schedulable resource; default allocation is
  whole, exclusive GPUs.
- Manual install vs GPU Operator is the structural fact to record first —
  it decides where everything else is managed. Don't mix them.
