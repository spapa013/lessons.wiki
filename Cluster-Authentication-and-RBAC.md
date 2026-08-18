# Cluster authentication and RBAC

**Tags:** [[kubernetes|tag-kubernetes]], [[security|tag-security]], [[rbac|tag-rbac]], [[oidc|tag-oidc]], [[auth|tag-auth]], [[inventory|tag-inventory]]

This lesson explains who can do what on a cluster: how the API server
authenticates people and workloads, and how RBAC authorizes them. It's the
authn/authz detail deferred from [[The API Server Request Path]], and the
OIDC concepts echo those in [[Namespaces and OIDC Login]].

## Authentication: two populations

Kubernetes has no user database. There is no "create user" API — identity
is always established by *something else* the API server is configured to
trust, and the two populations differ completely:

### Humans

- **Client certificates** — the default admin credential on most
  distributions: a kubeconfig embedding a certificate signed by the cluster
  CA ([[Kubernetes Internal PKI]]). It works, but scales badly for teams:
  certificates encode a name and groups, can't be revoked short of CA
  rotation, and shared-kubeconfig sprawl is unauditable. The typical small
  cluster runs exactly this — one shared `cluster-admin` kubeconfig — and
  the inventory's job is to say so out loud.
- **OIDC tokens** — the grown-up model: the API server trusts an external
  identity provider (Google, Keycloak, Dex, Authentik), users log in there,
  and short-lived tokens carry their username and *groups*. Revocation,
  MFA, and offboarding happen at the provider — one identity for the
  cluster and everything else.

### Workloads

Every pod runs as a **ServiceAccount** — a namespaced, first-class identity
whose short-lived tokens Kubernetes mints and mounts into the pod
automatically. Two hygiene facts: each namespace has a `default`
ServiceAccount that pods get when nothing is specified (unremarkable — until
someone binds it privileges, which then flow to *every* pod in the
namespace), and pods that never call the API can opt out of the token
mount entirely.

## Authorization: RBAC in four objects

Once identified, a request hits **RBAC** (*role-based access control*),
built from just four kinds:

- **Role** — a named list of permissions (verbs on resources: *get pods*,
  *delete deployments*) within one namespace.
- **ClusterRole** — the same, cluster-wide (or for reuse across
  namespaces).
- **RoleBinding / ClusterRoleBinding** — attaches a Role/ClusterRole to
  subjects: users, groups, or ServiceAccounts.

Permissions are purely **additive** — no deny rules; a subject's power is
the union of everything bound to it. Well-known ClusterRoles ship built in
(`cluster-admin`, `admin`, `edit`, `view`), and the interesting question
about any cluster is short: *what does `cluster-admin` bind to?*

```
kubectl get clusterrolebindings -o wide      # the power map
kubectl auth can-i --list --as=<subject>     # one subject's effective view
kubectl auth can-i delete pods --as=system:serviceaccount:ci:deployer
```

`kubectl auth can-i` answers "could X do Y" without trying it — the
inventory tool for spot-checking claims.

## The patterns worth recognizing

Most cluster access schemes are one of three, and naming which is half the
audit:

1. **Single admin credential** — one kubeconfig, `cluster-admin`, shared
   as needed. Honest for a homelab; a finding for a team.
2. **Groups → namespaces** — OIDC groups bound to `admin`/`edit`/`view`
   within team namespaces; `cluster-admin` reserved for a platform group.
   The standard multi-tenant shape.
3. **Automation accounts** — CI/CD and controllers as ServiceAccounts with
   scoped bindings. The anti-pattern to hunt: a pipeline or controller
   granted `cluster-admin` because scoping it was fiddly — now everything
   it touches (and everyone who can push to its repo) is root on the
   cluster. GitOps controllers legitimately hold near-total power
   (they deploy everything); that concentration is a fact to record, not
   hide.

## What to record

Authentication: how each human authenticates (cert kubeconfigs — who holds
them; OIDC — provider, group mapping, whether cert kubeconfigs *also* still
work as a backdoor). Authorization: every ClusterRoleBinding subject-to-role
(the power map), notable namespace-level grants, ServiceAccounts with
powers beyond their namespace, and anything bound to `default`
ServiceAccounts. Automation: each pipeline/controller identity and its
blast radius. Then the review habit: RBAC only ever accretes — the
inventory snapshot is what makes the accretion visible next time.

## Key takeaways

- Kubernetes stores no users: humans arrive via certificates or (better)
  OIDC; workloads are ServiceAccounts with auto-mounted tokens.
- Certificate kubeconfigs can't be revoked and are usually over-shared —
  record who holds them even (especially) after OIDC arrives.
- RBAC is four additive objects; the power map is
  `kubectl get clusterrolebindings`, and `kubectl auth can-i` spot-checks
  it.
- Watch the classics: privileges on `default` ServiceAccounts, and
  automation identities holding `cluster-admin`.
- Access schemes fit three patterns — single admin, groups→namespaces,
  automation accounts — say which one the cluster actually is.
