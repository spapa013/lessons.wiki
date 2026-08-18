# Getting traffic into the cluster

**Tags:** [[kubernetes|tag-kubernetes]], [[networking|tag-networking]], [[ingress|tag-ingress]], [[load-balancer|tag-load-balancer]], [[metallb|tag-metallb]], [[gateway-api|tag-gateway-api]], [[inventory|tag-inventory]]

This lesson explains the layers that carry outside traffic to pods —
NodePort and LoadBalancer services, what "load balancer" means on bare
metal, ingress controllers, and the Gateway API — and how to inventory a
cluster's actual entry points. It builds on
[[Pod Networking and the CNI]] (Services and their virtual IPs).

## The problem in one sentence

Pod and service IPs are internal — nothing outside the cluster can route to
them — so every path in needs something with a *real* address forwarding
inward, and Kubernetes stacks several mechanisms to provide it.

## NodePort and LoadBalancer

The primitive is **NodePort**: a Service exposed on a fixed high port
(30000–32767) on *every* node's real IP. Reachable, but crude — odd port
numbers, and clients must know a node IP and cope when that node is down.

**LoadBalancer** is the polished tier: the Service asks for a dedicated
external IP. In a cloud, the provider provisions one from its
load-balancer fleet. On bare metal, *nobody implements it* out of the box —
the Service sits `<pending>` forever — unless something in the cluster
answers the request:

- **MetalLB** — the standard bare-metal answer. You hand it a pool of spare
  IPs from the node LAN; it assigns one per LoadBalancer Service and
  announces it, usually via **ARP** (L2 mode: one node answers "that IP is
  me", with failover) or via BGP where the router participates.
- **kube-vip** — similar trick, often used for the control-plane VIP
  ([[Node Roles and Cluster Topology]]'s API endpoint) as well as Services.
- **klipper-lb** — the k3s bundled default: no IP pool at all, just exposes
  the Service on the nodes' own IPs via host ports. Fine for one node,
  surprising later.

Inventory: which implementation, the IP pool it owns (these are real LAN
IPs that must be excluded from DHCP — a collision here takes down whatever
shares the address), and the announcement mode.

## Ingress: one entry point, many services

Giving every HTTP service its own IP wastes addresses and multiplies TLS
setup. An **ingress controller** consolidates: one proxy (NGINX
Ingress, Traefik — the k3s default, HAProxy) receives *all* HTTP/S on one
LoadBalancer IP, terminates TLS, and routes by hostname and path according
to **Ingress** objects — `grafana.example.com → the grafana Service`.

So the typical bare-metal stack is: MetalLB gives the ingress controller
one external IP; the controller fans out to services; plain `Ingress`
objects declare the routes; and TLS certificates are attached per-host,
usually provisioned by cert-manager ([[Public Edge TLS vs Internal CA]]).

Two inventory subtleties: a cluster can run *multiple* ingress controllers
(each Ingress object names its class — `kubectl get ingressclass`), and
non-HTTP traffic (databases, game servers, MQTT) can't ride hostname-based
routing — those need their own LoadBalancer IPs or TCP passthrough
configuration, which is why the LoadBalancer inventory above stays separate.

## Gateway API: the successor

The Ingress object is deliberately minimal, and years of vendor annotations
grew around its gaps. **Gateway API** is the standard replacing it: the same
job, but split into roles — a `GatewayClass` (the implementation), a
`Gateway` (a listening entry point: ports, TLS), and `HTTPRoute`s (routing
rules, attachable by application teams in their own namespaces). It's GA and
implementations are converging on it (some, like Traefik and Cilium, support
it today alongside Ingress). Inventory-wise: note whether Gateway API CRDs
are installed and whether anything actually uses them yet — many clusters
are mid-transition, running both object styles.

## A note on service meshes

A **service mesh** (Istio, Linkerd) sits on *east-west* traffic — pod to
pod — adding mutual TLS, retries, and per-request telemetry, typically via
sidecar proxies. It's a significant, optional layer: most small clusters
don't run one, but if present it touches every pod's traffic and belongs
prominently in the inventory (mesh, version, and which namespaces are
enrolled). Mentioned here because its edge component often doubles as the
ingress gateway.

## What to record

The full chain, per entry point: external IP → provided by (MetalLB pool /
kube-vip / klipper) → ingress controller and class → routed hostnames →
TLS source. Plus: LoadBalancer Services *bypassing* ingress (databases and
other TCP), NodePorts in use, Gateway API adoption state, and service mesh
presence. `kubectl get svc -A | grep -v ClusterIP` and
`kubectl get ingress -A` produce the raw list; the inventory's value is
attributing each entry to an owner and a reason.

## Key takeaways

- Everything inbound needs a real IP: NodePort exposes node ports,
  LoadBalancer needs an implementation — on bare metal that's MetalLB/
  kube-vip/klipper, and its IP pool must be fenced off from DHCP.
- An ingress controller consolidates HTTP/S behind one IP, routing by
  hostname; non-HTTP traffic needs its own LoadBalancer IPs.
- Gateway API is the standard successor to Ingress; inventory which style
  (or both) the cluster runs.
- A service mesh, if present, is a cluster-wide layer on pod-to-pod
  traffic — record it and its enrolled namespaces.
- The deliverable is a map: every externally reachable IP/port, what
  answers it, and why it exists.
