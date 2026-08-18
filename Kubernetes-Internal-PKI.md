# Kubernetes internal PKI

**Tags:** [[kubernetes|tag-kubernetes]], [[tls|tag-tls]], [[pki|tag-pki]], [[certificates|tag-certificates]], [[inventory|tag-inventory]]

This lesson explains the certificates Kubernetes itself runs on — the
cluster's internal CA, the component certificates it signs, and the expiry
and rotation facts that belong in an inventory. This is a different PKI from
the one your *applications* use for TLS; that one is covered in
[[Public Edge TLS vs Internal CA]].

## Every arrow is TLS

The control plane is a set of processes talking over the network, and every
one of those connections is mutually authenticated with TLS: `kubectl` to
API server, API server to kubelets, API server to etcd, etcd members to each
other, scheduler and controller manager to API server. At install time the
distribution creates a **cluster CA** (usually a couple of CAs — one for
Kubernetes proper, separate ones for etcd) and signs a certificate for every
component from it.

So a running cluster carries a small, complete PKI whether anyone thinks
about it or not: root CAs, a dozen-plus leaf certificates, and two special
keys — the **service account signing keypair**, which signs the tokens pods
use to call the API (not a certificate, but it lives in the same directory
and matters as much).

On kubeadm-style clusters all of it sits in `/etc/kubernetes/pki/`;
k3s keeps it under `/var/lib/rancher/k3s/server/tls/`. Kubeconfig files —
including the admin credentials — embed client certificates from the same
CA, which is worth remembering: an admin kubeconfig is a bearer of a
long-lived certificate, not just a config file.

## The expiry problem

These certificates expire, and the defaults follow a common pattern:

- **CA certificates** — 10 years.
- **Leaf certificates** (components, kubeconfigs) — **1 year** on kubeadm.

That one-year leaf expiry is the source of a classic outage: the cluster
that dies on its first birthday. Nothing crashes — processes keep running —
but every new TLS handshake fails, `kubectl` reports certificate errors, and
nodes go NotReady as their connections recycle. It looks like a mysterious
total failure and is completely predictable from a date.

Rotation practice differs by distribution, and *knowing which applies* is
the inventory's job:

- **kubeadm** renews all leaf certs as a side effect of `kubeadm upgrade` —
  so a cluster upgraded at least yearly never notices. A cluster *not*
  upgraded yearly needs a manual `kubeadm certs renew all`.
- **k3s/RKE2** check on restart and auto-renew certs within ~90 days of
  expiry — so a periodically restarted k3s stays current, and a
  never-restarted one can still lapse.
- **kubelets** rotate their own certificates continuously
  (`RotateKubeletServerCertificate` and client rotation are long-standing
  defaults) — usually the one part that takes care of itself.

The check commands: `kubeadm certs check-expiration` on kubeadm, or
generically, openssl against any cert file:

```
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate
```

## The CA horizon

The 10-year CA expiry feels distant until it isn't; rotating a *CA* — unlike
renewing leaves — is a genuinely involved procedure (every component and
every kubeconfig must come to trust the new root). No action is needed for
years at a time, which is precisely why the date should be written down: it's
the kind of deadline institutions forget. The inventory needs one line: CA
not-after date, and the year someone must care.

## Two PKIs, kept distinct

Confusion between the cluster's PKI and the application-facing one causes
real mistakes, so the boundary is worth stating. The **internal PKI**
(this lesson) authenticates Kubernetes to itself; nothing outside the
cluster should ever be asked to trust its CA. **Workload TLS** — ingress
certificates, service-to-service certs from cert-manager, public certs from
Let's Encrypt — is provisioned by different machinery against different CAs
([[Public Edge TLS vs Internal CA]]). The inventory should hold them as
separate sections; "our certs are handled by cert-manager" is a true
statement that says nothing about the cluster PKI expiring.

## What to record

Where the PKI lives; CA expiry dates (Kubernetes and etcd CAs); leaf
certificate expiry horizon and the rotation mechanism that applies
(upgrade-driven, restart-driven, manual); kubelet rotation confirmed on;
which kubeconfigs exist with embedded long-lived credentials and who holds
them; service account signing key location. One date-checking command in a
scheduled job — or at minimum a calendar entry — turns the whole section
from risk into routine.

## Key takeaways

- Kubernetes runs its own PKI: cluster CAs sign certificates for every
  control-plane connection, created invisibly at install.
- Leaf certs commonly live 1 year; the "cluster dies at exactly one year"
  outage is the canonical failure. Know your distribution's rotation
  trigger — upgrade, restart, or manual.
- CAs default to 10 years, and CA rotation is a project, not a renewal —
  write the date down.
- Admin kubeconfigs embed long-lived credentials from this PKI; track who
  holds them.
- Keep internal PKI and workload TLS as separate inventory sections — they
  share nothing but the acronym.
