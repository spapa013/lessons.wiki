# Public edge TLS vs. a private internal CA for a clustered service

**Tags:** [[openbao|tag-openbao]], [[kubernetes|tag-kubernetes]], [[tls|tag-tls]], [[pki|tag-pki]], [[cert-manager|tag-cert-manager]], [[security|tag-security]]

This lesson explains why a clustered service like OpenBao needs *two different
kinds* of TLS certificate, how a private certificate authority (CA) is built with
cert-manager, and why a single shared CA beats giving every node its own
self-signed certificate. It assumes only a rough idea of what TLS is (encrypted
connections backed by certificates) and runs on Kubernetes with
[cert-manager](https://cert-manager.io/) — the standard tool for issuing and
renewing certificates in a cluster.

## Two TLS surfaces with opposite trust needs

A clustered service usually has traffic on two very different surfaces:

- **External (north–south):** clients reaching the service from outside the
  cluster, at a public hostname. These clients (browsers, CLIs) need a
  certificate signed by a **publicly trusted** CA so they accept it with no extra
  configuration. [Let's Encrypt](https://letsencrypt.org/) is the usual free
  public CA.
- **Internal (east–west):** traffic that never leaves the cluster — workloads
  calling the service, and, for a clustered store, the **peer-to-peer** traffic
  between nodes (replication and consensus) secured with *mutual* TLS, where each
  side verifies the other.

A public CA can't serve the internal side. Let's Encrypt issues certificates for
*public* DNS names through a challenge process (ACME) and will not sign for
in-cluster names like `service-0.service-internal.namespace.svc`. So internal
traffic needs a **private** CA — one you run yourself, trusted only inside the
cluster. cert-manager makes standing one up cheap.

## cert-manager's two building blocks

- An **Issuer** (namespace-scoped) or **ClusterIssuer** (cluster-wide) is
  something that can *sign* certificates. It comes in flavors: `ACME` (Let's
  Encrypt), `CA` (signs from a CA key pair you provide), and `selfSigned` (signs
  a certificate with its own key).
- A **Certificate** is a *request*. cert-manager fulfills it from the referenced
  issuer and writes the resulting certificate + private key into a Kubernetes
  **Secret**, which workloads then mount.

## Bootstrapping a private CA (the chicken-and-egg)

To run a `CA` Issuer you need a CA certificate and key. But to get a CA
certificate *signed*, you'd need… a CA. The way out is the `selfSigned` issuer:

1. A **selfSigned Issuer** signs a self-signed **CA Certificate** (`isCA: true`)
   — a certificate that vouches for itself and becomes your private root.
   cert-manager stores its cert + key in a Secret.
2. A **CA Issuer** points at that Secret and signs **leaf certificates** from it.
3. Each leaf Certificate names the DNS names it must be valid for (the in-cluster
   service name and the per-pod peer names), and lands in a Secret the pod mounts.

![Private CA chain and where the certs are used](artifacts/internal-ca-tls.svg)

## Why a *shared* CA matters: hub vs. mesh

Here's the decision that pays off at scale. You can either issue every node's
certificate from one shared CA, or give each node its own self-signed
certificate. They look identical with a single node — and diverge sharply the
moment you add a second.

![Shared CA hub versus self-signed mesh](artifacts/shared-ca-vs-selfsigned.svg)

With a **shared CA**, there is one trust anchor. Every node's leaf chains up to
the same CA, and every node is configured to trust just that CA. When node 0
connects to node 1, node 1's certificate chains to the CA node 0 already trusts —
mutual TLS just works. Adding a node is additive: issue it one more leaf from the
same CA and the existing nodes trust it automatically.

With **per-node self-signed** certificates there is no common parent. The only
way node 0 can trust node 1 is to be handed node 1's exact certificate and told
to trust it directly — and likewise for every other pair. That's a mesh: the
number of cert exchanges grows roughly with the square of the node count, and
every new node forces you to update the trust list on all the existing ones.

The trap is that with a single node both approaches appear to work, because there
are no peers to trust yet. Per-node self-signed would seem fine on day one and
then force a rebuild the instant you scale out. A shared CA costs two extra
objects up front (a selfSigned Issuer and a CA certificate) and removes that
future rework entirely.

## The re-encrypt seam

When a public ingress fronts a service that serves its own internal TLS, there
are *two* certificates on the path. The ingress (e.g. nginx) terminates the
public Let's Encrypt certificate at the edge, then opens a *second* TLS
connection to the backend, which presents its internal certificate. This is
called **re-encryption** (nginx: `backend-protocol: "HTTPS"`). The ingress
doesn't trust the private CA by default, so you either give it the CA bundle or
disable verification for that in-cluster hop. The payoff: there's no plaintext
anywhere on the wire — "TLS everywhere" holds — even though the public and
internal certificates are distinct.

## A note on chart-generated TLS

Some Helm charts can auto-generate their own TLS certificates via a one-off job.
It works, but it puts certificate lifecycle (issuance, renewal, the trust bundle)
inside a chart job instead of cert-manager, where the rest of the cluster's
certificates live. Choosing cert-manager is usually about *consistency* — one
system managing all certs — rather than a missing capability.

## Key takeaways

- A clustered service needs two cert types: a publicly trusted one for external
  clients, and a private-CA one for internal and peer-to-peer traffic.
- A public CA (Let's Encrypt) can't sign for in-cluster names, so you run a
  private CA — cheaply, with cert-manager.
- Bootstrap a private CA with a `selfSigned` Issuer → self-signed CA Certificate
  → `CA` Issuer → leaf Certificates (each stored in a Secret).
- Prefer **one shared CA** over per-node self-signed certs: shared-CA trust is a
  hub (adding a node is additive), per-node is a mesh (adding a node touches
  every other node).
- A public ingress in front of an internally-TLS service re-encrypts: two
  certificates, no plaintext on the wire.
