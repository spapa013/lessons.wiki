# Cluster DNS and egress

**Tags:** [[kubernetes|tag-kubernetes]], [[networking|tag-networking]], [[dns|tag-dns]], [[coredns|tag-coredns]], [[egress|tag-egress]], [[inventory|tag-inventory]]

This lesson covers the two remaining directions of cluster networking: how
names resolve *inside* the cluster (CoreDNS, and its bridge to real DNS via
external-dns), and how traffic *leaves* it — NAT, firewalls, proxies, and
what the cluster exposes to the outside. It builds on
[[Pod Networking and the CNI]] and complements
[[Getting Traffic Into the Cluster]].

## CoreDNS: the cluster's internal phonebook

Applications don't connect to service IPs by number; they use names. Every
cluster runs a DNS server — **CoreDNS**, deployed in `kube-system` — and
every pod is configured (via its `/etc/resolv.conf`) to send *all* DNS
queries there.

CoreDNS answers cluster names itself, following a fixed naming scheme:

```
<service>.<namespace>.svc.cluster.local
```

so `postgres.db.svc.cluster.local` is the `postgres` Service in the `db`
namespace — and within the same namespace, plain `postgres` works, because
resolv.conf search domains expand it. Anything *not* a cluster name is
forwarded to an **upstream** resolver — by default whatever the node uses,
configurable in the CoreDNS Corefile (a ConfigMap).

Inventory facts: CoreDNS version and replica count (it's a single point of
failure for *everything* — two replicas is the sane floor), the cluster
domain (`cluster.local` almost always), upstream resolvers, and any custom
Corefile blocks (static entries, rewrites, per-domain forwarding to an
internal DNS server — the kind of config that explains "why does this name
resolve differently inside the cluster").

Worth knowing operationally: DNS is the classic first casualty of a
default-deny network policy ([[Network Policy]]), and "add a DNS-egress
allowance" is the standing fix.

## external-dns: publishing names to the real world

CoreDNS serves names *inside*. For the outside world to find
`grafana.example.com`, a record must exist in real DNS — and **external-dns**
automates that: it watches Ingress and Service objects and writes matching
records into a provider (Cloudflare, Route53, a home router's DNS…) using
API credentials you give it.

It's optional — many clusters manage external records by hand. The
inventory question is binary but consequential: are external DNS records
hand-managed (record where), or automated (record the provider, the
credential's location, and which domains it may touch — that credential can
rewrite your zone).

## Egress: how traffic leaves

Outbound is the direction nobody designs and everybody depends on — image
pulls, package installs, webhooks, license checks all ride it.

The default mechanics: a pod's traffic to the internet is **SNAT'd** to its
node's IP — from the LAN and firewall's point of view, pod traffic *is* node
traffic. That single fact drives most egress inventory:

- **Firewalling** — whatever rules apply to the nodes apply to all pods
  collectively, with no per-workload distinction (unless the CNI adds
  egress gateways or the cluster uses NetworkPolicy egress rules).
- **Proxies** — if the site requires an HTTP proxy, *both* layers need it
  configured: the node level (containerd pulling images) and workloads
  (env vars) — a classic half-configured failure.
- **What egress is assumed** — registries (Docker Hub and its rate limits,
  ghcr.io, quay.io), OS/package mirrors, Let's Encrypt, NTP, any SaaS the
  workloads call. Writing this list down is what turns "the internet is
  down" into "our one upstream dependency is down."

## The exposure map

The last networking fact is the sum of the others: **what does this cluster
expose beyond its LAN?** Port-forwards on the router, a VPN (WireGuard,
Tailscale) as the intended admin path, tunnels that bypass NAT entirely
(Cloudflare Tunnel, tailscale funnel), or nothing. Cross-check it against
the entry-point map from [[Getting Traffic Into the Cluster]]: every
externally reachable endpoint should trace to a deliberate decision, and
the admin plane (API server, SSH, BMCs) should be reachable only via the
intended path. This one section is half of a security review by itself.

## What to record

CoreDNS: version, replicas, cluster domain, upstreams, custom Corefile
config. External DNS: manual vs external-dns, provider, credential
location, domains. Egress: NAT behavior, firewall rules applying to nodes,
proxy requirements, the assumed-reachable list. Exposure: every path from
outside the LAN to anything cluster-related — port-forwards, VPNs, tunnels
— each with an owner and a reason.

## Key takeaways

- Every pod's DNS goes through CoreDNS: cluster names answered locally
  (`svc.cluster.local` scheme), everything else forwarded upstream — and
  its Corefile customizations explain many "works outside, not inside"
  mysteries.
- external-dns, if present, holds credentials to rewrite real DNS zones —
  inventory it like the secret it carries.
- Pod egress is SNAT'd to node IPs: node firewall rules are collective pod
  policy, and proxies must be configured at two layers.
- Write down the assumed-reachable list (registries, mirrors, SaaS) — it's
  the cluster's external dependency surface.
- The exposure map — every route in from beyond the LAN — is the section
  to keep most current.
