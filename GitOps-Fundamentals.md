# GitOps fundamentals

**Tags:** [[kubernetes|tag-kubernetes]], [[gitops|tag-gitops]], [[argocd|tag-argocd]], [[flux|tag-flux]], [[inventory|tag-inventory]]

This lesson explains the GitOps model — a repository as the declared state
of the cluster, and a controller that continuously makes reality match it —
plus the two standard tools (Argo CD and Flux), common repo layouts, and
what an inventory should capture about a GitOps setup.

## The model: declared state + reconciliation

Kubernetes is already declarative — you *declare* objects and controllers
drive reality toward them. GitOps extends the same loop one level up: the
declarations themselves live in a **git repository**, and a controller *in
the cluster* continuously pulls the repo, compares it with what's running,
and converges the two. `git push` becomes the deploy action; `git log`
becomes the deploy history; `git revert` becomes the rollback.

Three properties follow, and they're why the model won:

- **The repo is legible** — what *should* be running is readable, reviewable
  (PRs as change control), and diffable, without touching the cluster.
- **Drift is visible** — anything changed by hand (`kubectl edit`) now
  *disagrees* with the repo. The controller flags it — or reverts it,
  depending on configuration.
- **Pull, not push** — the cluster fetches from git; no CI system outside
  needs admin credentials to it (a contrast that returns in
  [[CI/CD and Cluster Rebuild|CI-CD-and-Cluster-Rebuild]]).

## The two tools

- **Argo CD** — the UI-forward choice: a web interface showing every app,
  its sync state, and its diffs; strong multi-cluster story. Its unit is
  the **Application** CRD — "this repo path, into that namespace" — with
  **ApplicationSets** generating Applications in bulk. Per-app **sync
  policy** is the setting that changes the model: *manual* (a human clicks
  sync) vs *automated*, and within automated, **prune** (delete cluster
  objects removed from git) and **self-heal** (revert hand-edits). An
  "automated + prune + self-heal" app is fully git-governed; a manual one
  is git-*described* but human-deployed. The inventory should say which
  apps are which.
- **Flux** — the toolkit-style choice: no bundled UI, composable
  controllers, configured entirely through CRDs — `GitRepository` /
  `HelmRepository` (sources), `Kustomization` / `HelmRelease` (what to
  apply). Same reconciliation semantics, expressed as intervals and flags
  (`prune`, `suspend`).

Functionally they've converged; which one a cluster runs is a fact, not a
judgment. What matters more is *coverage*: is the GitOps tool managing
everything, or do islands exist — releases someone `helm install`ed by
hand, manifests applied from a laptop — that no repo describes? The islands
are what an inventory exists to find.

## Repo layout

There's no single standard, but real layouts are variations on a few
patterns worth recognizing: **monorepo** (one repo, directories per app —
`apps/`, `infrastructure/`, `clusters/`) vs **repo-per-team/app** (Argo
Applications or Flux sources pointing at many repos); and **environment
handling** — directories (`overlays/prod`, `overlays/staging`) vs branches
(generally discouraged) vs separate repos. The layout determines where a
given manifest lives, so the inventory should sketch the map: which repos,
which paths, feeding which namespaces/clusters.

One structural pattern deserves its name: **app-of-apps** (Argo) or a root
Kustomization (Flux) — a single top-level object whose job is to create all
the *other* GitOps objects. It means the entire cluster contents hang off
one entry point — which is both the elegance and the blast radius: the
root object is the cluster's table of contents, and the first thing to
locate in any GitOps inventory.

## Secrets, credentials, and the tool's own power

Three loose ends every GitOps inventory must tie:

- **Secrets** can't sit plainly in the repo — the mechanisms (sealed
  secrets, SOPS, external-secrets) are covered in
  [[Secrets Management on Kubernetes]]; the inventory notes which one this
  repo assumes.
- **Repo access** — the controller authenticates to git (deploy key,
  token, app credential): a live credential to record, scoped read-only
  ideally.
- **The controller's power** — the GitOps controller applies arbitrary
  manifests cluster-wide; it is structurally `cluster-admin`-ish
  ([[Cluster Authentication and RBAC]]). Whoever merges to the repo
  deploys to the cluster — so the repo's branch protection *is* cluster
  change control, and belongs in the inventory alongside RBAC.

## What to record

Tool and version; the repo map (repos, paths, environments) and the root
app-of-apps entry point; per-app sync posture (manual vs automated,
prune/self-heal) — and the islands outside GitOps entirely; the
controller's git credential and its scope; branch protection on the
repo(s); how the GitOps tool itself was installed (the bootstrap — it
can't deploy itself first). Drift status on the day of inventory is a
nice snapshot: what's OutOfSync, and why.

## Key takeaways

- GitOps = declared state in git + an in-cluster controller reconciling
  toward it; push deploys, log audits, revert rolls back.
- Argo CD and Flux are equivalent in kind; the real variables are sync
  posture (automated? prune? self-heal?) and *coverage* — find the
  islands.
- Locate the root app-of-apps: it's the cluster's table of contents.
- The repo's merge rights are cluster admin rights — branch protection is
  part of the security inventory.
- Record the bootstrap: how the GitOps tool itself gets installed on an
  empty cluster.
