# Secrets management on Kubernetes

**Tags:** [[kubernetes|tag-kubernetes]], [[security|tag-security]], [[secrets|tag-secrets]], [[openbao|tag-openbao]], [[gitops|tag-gitops]], [[inventory|tag-inventory]]

This lesson explains where secrets actually live on a cluster — what a
Kubernetes Secret does and doesn't protect, why GitOps makes secrets hard,
and the tool families that answer it: sealed-secrets, SOPS, and
external-secrets backed by a manager like OpenBao/Vault. For OpenBao's own
internals, see [[Static Auto-Unseal on Kubernetes]] and its siblings.

## What a Kubernetes Secret actually is

The built-in `Secret` object is how pods receive credentials — mounted as
files or environment variables. Two clarifications that set up everything
else:

- **base64 is not encryption.** A Secret's data is base64-*encoded* —
  trivially reversible. `kubectl get secret ... -o yaml` is full disclosure
  to anyone RBAC lets read it.
- **At rest, it's an etcd question.** Secrets are stored in etcd like every
  object; by default *unencrypted* on etcd's disk. Kubernetes supports
  **encryption at rest** (an API-server config encrypting Secret values
  before they hit etcd; distributions vary on whether it's on by default —
  k3s has a flag). Whether it's enabled — and where *that* key lives — is a
  real inventory item. Either way, remember etcd's own rule: direct access
  to etcd or its backups reads every Secret ([[Etcd Fundamentals]]) — so
  etcd snapshots are themselves secret material.

So in-cluster Secrets are: fine as the *delivery* mechanism, protected
mainly by RBAC, and never something to put in git. Which is exactly the
problem.

## The GitOps problem

A GitOps cluster wants *everything* declared in a repository — but a Secret
manifest in git is a leaked credential with version history. Every secrets
architecture is an answer to one question: **how does a value get into the
cluster without existing, readable, in the repo?** Three families of
answer:

### Encrypt into the repo

- **Sealed Secrets** — a controller in the cluster holds a keypair; you
  encrypt each secret against its public key (`kubeseal`) and commit the
  resulting `SealedSecret`, which only that cluster's controller can
  decrypt into a real Secret. Simple; the sealing keypair becomes precious
  (lose it and every sealed secret is unrecoverable; it must be backed up —
  itself a secret).
- **SOPS** (usually with **age** keys) — encrypts values *in* YAML files,
  decrypted at apply time by the GitOps tool (Flux natively; Argo CD via
  plugin). Editor-friendly diffs; the decryption key must live with the
  deploy machinery, and key holders can decrypt offline.

### Reference an external source of truth

- **External Secrets Operator (ESO)** — secrets live in a dedicated manager
  (OpenBao/Vault, cloud secret stores, even Bitwarden); git commits only an
  `ExternalSecret` — a *pointer* ("fetch `db/prod` password into this
  Secret"). The operator syncs values in, refreshes on change, and the repo
  never contains ciphertext at all. This buys central rotation, audit, and
  one source of truth — at the cost of running the manager itself, which
  becomes availability-critical infrastructure with its own lessons
  (sealing, unsealing, backup: see the OpenBao lesson series).
- **CSI / injection variants** — the same idea delivered differently:
  secrets mounted straight into pods from the manager (secrets-store CSI,
  Vault agent injection), skipping the intermediate Secret object.

Most real clusters mix families — e.g. ESO for application credentials,
plus one sealed secret or manual Secret to bootstrap ESO's own access.
The bootstrap secret — the credential that unlocks the secret system
itself — is always the most interesting line in the inventory: it can't
come from the system, so where *does* it come from?

## What to record

Encryption at rest: on or off, and key location. The mechanism map: which
family (or mix) is in use — controller versions, and per mechanism its
critical key material (sealed-secrets keypair backup, SOPS/age key holders,
ESO's manager address and auth method). The manager itself, if any:
what, where it runs, its seal/unseal and backup story. The bootstrap
chain: the manually-placed secrets that start everything, and who can
recreate them. And the hygiene check: any real credentials committed in
git history (they stay leaked until rotated), and Secrets in namespaces
with wide RBAC read access.

## Key takeaways

- Kubernetes Secrets are base64-encoded delivery objects guarded by RBAC —
  not encrypted, and in etcd (and its backups) in whatever state
  encryption-at-rest config leaves them.
- The core problem is git: sealed-secrets and SOPS encrypt *into* the
  repo; external-secrets points the repo at a manager holding the truth.
- Each mechanism concentrates risk in one key or credential — the sealing
  keypair, the age key, ESO's manager token. Inventory those, and their
  backups, above all.
- Find the bootstrap secret: every secrets system is started by a
  credential it didn't manage.
- A credential ever committed to git is leaked until rotated — history
  doesn't forget.
