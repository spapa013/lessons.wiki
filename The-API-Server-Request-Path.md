# The API server request path

**Tags:** [[kubernetes|tag-kubernetes]], [[api-server|tag-api-server]], [[admission|tag-admission]], [[webhooks|tag-webhooks]], [[feature-gates|tag-feature-gates]], [[inventory|tag-inventory]]

This lesson follows a request through the Kubernetes API server — from
`kubectl apply` to a row in etcd — and uses that path to explain admission
controllers, admission webhooks, and feature gates: the configurable
machinery an inventory needs to capture. It assumes you know the API server
is the control plane's front door ([[Node Roles and Cluster Topology]]).

## One front door, three checkpoints

Every interaction with a cluster — `kubectl`, controllers, the kubelet,
CI pipelines — is an HTTP request to the **API server**, and every write
passes three checkpoints before it's stored:

```
request ─▶ authentication ─▶ authorization ─▶ admission ─▶ etcd
              (who?)           (allowed?)      (accept/modify?)
```

- **Authentication** answers *who is this* — a user certificate, a service
  account token, an OIDC token.
- **Authorization** answers *may they do this* — almost always RBAC rules.
- **Admission** is the interesting one for inventory: with the request
  authenticated and authorized, admission logic gets to *mutate* or *reject*
  it based on what it contains.

Authentication and authorization get their own treatment in a security
lesson; here we focus on admission and the API server's own configuration.

## Built-in admission controllers

The API server ships with a set of compiled-in **admission controllers**,
each a small policy: `NamespaceLifecycle` blocks creating objects in a
namespace being deleted, `ResourceQuota` enforces per-namespace limits,
`DefaultStorageClass` fills in an unspecified storage class, and so on.
A default set is enabled out of the box; flags on the API server
(`--enable-admission-plugins`, `--disable-admission-plugins`) adjust the
list. Deviations from the default set are exactly the kind of quiet,
consequential configuration an inventory exists to record.

## Admission webhooks: the extension point

Two special admission controllers, `MutatingAdmissionWebhook` and
`ValidatingAdmissionWebhook`, don't decide anything themselves — they call
*out* to HTTP services registered in the cluster and let those decide. This
is the hook through which much of the ecosystem operates:

- a policy engine (Kyverno, Gatekeeper) rejecting privileged pods is a
  **validating** webhook;
- a service mesh or secrets injector adding a sidecar container to your pod
  before it's stored is a **mutating** webhook;
- cert-manager defaulting and checking its certificate objects — both kinds.

Mutating webhooks run first (they change the object), validating webhooks
last (they see the final form). The cluster's full list is queryable, and
belongs verbatim in the inventory:

```
kubectl get mutatingwebhookconfigurations
kubectl get validatingwebhookconfigurations
```

Webhooks are also an availability liability worth understanding: each one
inserts a network call into every matching API write. A webhook whose
backing service is down either blocks those writes (`failurePolicy: Fail`)
or silently skips its checks (`failurePolicy: Ignore`) — and "can't create
any pods because one webhook pod is down" is a classic cluster-wide outage.
Recent Kubernetes adds **ValidatingAdmissionPolicy** — validation rules in
CEL, a small expression language, evaluated inside the API server — covering
simple cases without the extra service.

## Feature gates

**Feature gates** are named on/off switches for Kubernetes features as they
mature from alpha (off by default) through beta to GA. They're set per
component (`--feature-gates=NodeSwap=true`), most commonly on the API server
and kubelet. A cluster running non-default gates is running behavior that
won't survive an upgrade unexamined — alpha features change or vanish — so
the inventory item is simple: any gate explicitly set anywhere, or "none."

## Where the API server's own config lives

The API server's flags — admission plugin lists, feature gates, OIDC
settings, audit policy — live wherever the distribution puts them: a static
pod manifest at `/etc/kubernetes/manifests/kube-apiserver.yaml` (kubeadm),
or the server config file (k3s/RKE2: `config.yaml`). The inventory should
name the file and capture flags that deviate from the distribution's
defaults, because these settings are otherwise invisible from inside the
cluster.

## What to record

Admission plugin list if non-default; every mutating and validating webhook
(name, what installed it, failure policy); any ValidatingAdmissionPolicy
objects; feature gates set on any component; and the file where API server
flags live. Each webhook should be attributable — "installed by cert-manager"
— because an unattributable webhook intercepting all pod writes is a finding,
not an inventory row.

## Key takeaways

- Every write passes authentication → authorization → admission before
  reaching etcd; admission can mutate or reject based on content.
- Built-in admission controllers are compiled-in policies toggled by API
  server flags; record deviations from the default set.
- Webhooks are how external software (policy engines, injectors,
  cert-manager) participates in admission — enumerable with two kubectl
  commands, and each is a potential cluster-wide point of failure.
- Feature gates enable pre-GA behavior per component; inventory any
  explicitly set.
- The API server's own flags live in a file on the control-plane node —
  name it in the inventory.
