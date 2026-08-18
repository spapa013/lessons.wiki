# Operators and CRDs

**Tags:** [[kubernetes|tag-kubernetes]], [[operators|tag-operators]], [[crds|tag-crds]], [[inventory|tag-inventory]]

This lesson explains the operator pattern — how Kubernetes gets taught new
tricks — because by this point in the lesson series nearly every component
mentioned has been one: cert-manager, the GitOps controllers, Longhorn, the
Prometheus Operator. Understanding the pattern turns a pile of mystery
components into a readable list, which is exactly what a cluster inventory
needs.

## Extending the API: CRDs

Kubernetes ships knowing about ~50 built-in kinds (Pod, Service,
Deployment…). A **CustomResourceDefinition (CRD)** registers a *new* kind —
`Certificate`, `HelmRelease`, `PrometheusRule`, `CiliumNetworkPolicy` —
after which the API server stores and serves objects of that kind exactly
like built-ins: `kubectl get certificates` just works, RBAC applies, and
the objects live in etcd with everything else.

A CRD alone is inert — a schema, storage, nothing more. Creating a
`Certificate` object does nothing until something *acts* on it.

## The pattern: CRD + controller = operator

That something is a **controller**: a process (an ordinary Deployment in
the cluster) running a **reconcile loop** — watch objects of a kind,
compare declared state with reality, act to converge, repeat. This is the
same loop that runs built-in Kubernetes ([[The API Server Request Path]]'s
controllers); the pattern just lets anyone add more of it.

An **operator** is the packaged combination — CRDs plus their controller —
usually encoding *operational* knowledge about one piece of software: the
Prometheus Operator knows how to configure Prometheus; CloudNativePG knows
how to fail over Postgres. The name is apt: it automates what a human
operator of that software would do.

The consequences for reading a cluster:

- **Objects are the config.** With an operator installed, you operate the
  software by editing *its objects*, not its config files — everything is
  `kubectl`-visible and GitOps-manageable ([[GitOps Fundamentals]]).
- **Deleting objects is operating too.** Deleting a `Cluster` object
  deletes the database it described — operator-managed objects deserve the
  same respect as the things they represent.
- **The operator is a power concentration.** A controller that manages
  namespaces cluster-wide holds broad RBAC
  ([[Cluster Authentication and RBAC]]) — each one is an automation
  identity to inventory.

## Reading a cluster's operator estate

Two commands open the whole picture:

```
kubectl get crds                  # every extension the API has learned
kubectl api-resources             # the full vocabulary, built-in + custom
```

The CRD list is the cluster's true table of contents — every third-party
system announces itself there by its API group (`cert-manager.io`,
`longhorn.io`, `postgresql.cnpg.io`, `monitoring.coreos.com`). The
inventory motion is attribution: for each API group, name the operator
that owns it, its version, and whether it's still *wanted*. Then the
instances: for the interesting kinds, list the objects
(`kubectl get <kind> -A`) — those are the actual databases, certificates,
and monitors the cluster runs.

**Operator sprawl** is the finding this section exists to catch: CRDs
from software uninstalled long ago (charts often leave CRDs behind
deliberately, since deleting a CRD deletes *all its objects* — a safety
default with archaeological side effects), abandoned operators still
holding RBAC, and two operators fighting over one kind. A cluster that's
lived a few years accumulates these like sediment.

## What to record

The CRD census: every API group → owning operator → version → status
(active / unused / orphaned). Per active operator: what installed it
(which Helm release or GitOps app), its RBAC footprint, and the instance
list of its main kinds. Plus the upgrade note peculiar to operators: CRD
*schemas* version too, and operator upgrades sometimes require CRD
migration steps that plain `helm upgrade` doesn't perform — the release
notes debt worth recording per operator.

## Key takeaways

- CRDs teach the API new kinds; controllers make them do things; an
  operator is the pair, packaging operational knowledge as software.
- `kubectl get crds` is the cluster's table of contents — attribute every
  API group to an owner or flag it as sediment.
- Operator-managed objects *are* the system: editing them operates the
  software, deleting them deletes the real thing beneath.
- Deleting a CRD deletes every object of that kind — which is why
  uninstalls leave them behind, and why the census finds orphans.
- Each operator is also an RBAC-holding automation identity — inventory
  it like one.
