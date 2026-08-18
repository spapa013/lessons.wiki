# Node configuration essentials

**Tags:** [[linux|tag-linux]], [[kubernetes|tag-kubernetes]], [[cgroups|tag-cgroups]], [[sysctl|tag-sysctl]], [[time-sync|tag-time-sync]], [[ssh|tag-ssh]], [[inventory|tag-inventory]]

This lesson covers the host-level settings that Kubernetes depends on but
doesn't manage: cgroup version, swap, kernel tunables, clock sync, and how
humans reach the nodes. Each is small, invisible when right, and disruptive
when wrong — which is exactly the profile of a thing worth inventorying.
The software layers these settings sit beneath are covered in
[[The Node Software Stack]].

## cgroups: v1 vs v2

**cgroups** (*control groups*) are the kernel mechanism for metering and
limiting what processes consume — CPU shares, memory ceilings, I/O. They are
the machinery behind every Kubernetes resource request and limit.

The kernel has two implementations. **v1** scattered controls across
per-resource hierarchies; **v2** unifies them in one tree with saner memory
accounting. The ecosystem has moved: systemd, recent distros, and Kubernetes
all treat v2 as the default, and Kubernetes has deprecated v1 support.
Which one a node runs is a boot-level fact of the OS:

```
stat -fc %T /sys/fs/cgroup    # "cgroup2fs" means v2
```

For the inventory, record the version per node and flag any v1 stragglers —
a mixed cluster can produce subtly different out-of-memory behavior on
identical pods.

## Swap

**Swap** is disk space the kernel uses as overflow when RAM fills.
Kubernetes historically required swap *off* (`swapoff`): the scheduler
reasons in real RAM, and a swapping node degrades unpredictably instead of
failing crisply. Newer Kubernetes (1.28+) supports letting workloads use
swap on cgroup-v2 nodes (`NodeSwap`), but it's opt-in and deliberate.

The inventory fact is simple: is swap enabled on each node (`swapon --show`
— empty output means off), and if on, was that a decision or a leftover.

## Kernel tunables: sysctl

**sysctl** parameters are runtime kernel knobs, set in `/etc/sysctl.d/` and
read with `sysctl <name>`. A handful matter on cluster nodes:

- `net.ipv4.ip_forward=1` — lets the node route packets between interfaces.
  Pod networking requires it; most installers set it, but it's the first
  thing to check when pod traffic mysteriously doesn't flow.
- `fs.inotify.max_user_watches` / `max_user_instances` — inotify lets
  processes watch files for changes; the defaults are low, and nodes running
  many pods hit them, producing "too many open files" errors from healthy
  applications.
- `vm.max_map_count` — memory-map limit; search/database engines
  (Elasticsearch et al.) demand it raised and refuse to start otherwise.

The inventory should capture any sysctl a node sets beyond distro defaults —
that's the tuning that has to be reproduced when a node is rebuilt, which is
the real reason to write it down.

## Time synchronization

Distributed systems quietly assume the nodes agree what time it is. TLS
certificate validation, etcd, token expiry, and cross-node log correlation
all degrade or break when clocks drift apart.

Every node should run a time-sync daemon — **chrony** or
**systemd-timesyncd** are the usual two (`timedatectl` shows sync status
either way). The inventory facts: which daemon, which upstream servers (the
default pool, or an internal source), and confirmation that all nodes agree.
Clock trouble presents as baffling intermittent TLS and auth errors long
before anyone suspects the time.

## SSH and the access model

The last item is about people: how do humans reach these machines, and who
can?

- **Mechanism** — SSH with keys only (password login disabled in
  `sshd_config`) is the baseline. Immutable node OSes (Talos and kin) may
  have no SSH at all, replacing it with a management API — in that case
  *that* API and its credentials are the access model.
- **Who and from where** — which people or automation hold access, as which
  users, from which networks; direct root login or not; any jump host in
  the path.
- **The break-glass path** — when SSH itself is broken, the fallback is the
  BMC console (see [[Out-of-Band Management and Firmware]]), which is why
  its credentials belong in the same inventory.

This is the section of the inventory most useful to the *next* operator: it
answers "how do I even get in?"

## What to record

Per node: cgroup version, swap state, non-default sysctls, time-sync daemon
and source. Per cluster: the access model — mechanism, key holders, network
path, break-glass. All of it is one short table, and all of it is exactly
what a rebuilt node needs re-applied.

## Key takeaways

- cgroups implement Kubernetes resource limits; v2 is the modern default —
  record the version per node and flag stragglers.
- Swap is off by default in Kubernetes clusters; if it's on, it should be a
  documented decision, not a leftover.
- A few sysctls (ip_forward, inotify limits, max_map_count) cause outsized
  confusion; inventory whatever deviates from distro defaults.
- Clock drift breaks TLS and auth in confusing ways — verify every node
  syncs time and note the source.
- Document the access model: how humans get in, who holds keys, and the
  break-glass path when SSH is down.
