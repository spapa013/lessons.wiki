# CI/CD and cluster rebuild

**Tags:** [[kubernetes|tag-kubernetes]], [[ci-cd|tag-ci-cd]], [[gitops|tag-gitops]], [[disaster-recovery|tag-disaster-recovery]], [[inventory|tag-inventory]]

This lesson covers the pipelines that touch a cluster from outside — image
builds and deployment automation — and the ultimate test of how well
everything is declared: could you rebuild the cluster from scratch? It
closes the loop opened by [[GitOps Fundamentals]] and
[[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]].

## Two pipelines, often conflated

"CI/CD" on a Kubernetes setup is really two distinct machines:

- **CI: source → image.** Tests run, an image is built and pushed to a
  registry ([[Supply Chain and Runtime Security]]). This pipeline needs
  registry *write* credentials — but nothing about the cluster.
- **CD: image → running workload.** Something updates the cluster to run
  the new image. *How* is the architectural fork:

  - **Push model** — the pipeline itself runs `kubectl`/`helm` against the
    cluster. Simple and direct, but the CI system now holds cluster
    credentials — an external system with (often broad) API access, which
    is exactly the automation-identity risk flagged in
    [[Cluster Authentication and RBAC]].
  - **Pull model (GitOps)** — the pipeline's last step is a *git commit*
    (bump the image tag in the repo); the in-cluster controller does the
    rest. CI's cluster credential disappears; its power reduces to "can
    push to the deploy repo." The remaining automation is the tag-bump
    itself — done by the pipeline, a bot (Renovate), or image-watching
    automation (Flux's image controllers, Argo CD Image Updater).

Most real setups are hybrids — GitOps for infrastructure, plus one old
push-mode pipeline nobody migrated. The inventory question is per
pipeline: what triggers it, what credentials it holds (registry write?
repo write? cluster access?!), and where those credentials are stored (CI
secret stores are a favorite audit blind spot).

## Rebuild-from-scratch: the honesty test

Everything this lesson series has inventoried — manifests in git, secrets
in a manager, data in backups — makes a claim: *the cluster is
reproducible*. The rebuild question audits that claim concretely: **if the
control plane were lost tonight, what exactly would restore it?** There
are two roads:

- **Restore** — stand the control plane back up from an etcd snapshot
  ([[Etcd Fundamentals]]): same cluster, same state, minus changes since
  the snapshot.
- **Rebuild** — a fresh cluster, reconverged from declarations: reinstall
  the distribution, bootstrap GitOps, let it pull the world back, restore
  application data from backups. Slower, but works even when snapshots
  don't (corruption, new hardware, "what is this cluster even running"
  archaeology), and it's the path that *proves* the declarations are
  complete.

The rebuild path exposes the **imperative residue** — the steps no repo
performs, which is precisely what a runbook must capture, in order:

1. OS install and node prep (or the declarative equivalent — PXE, Talos
   configs, Ansible).
2. Distribution install with its config files
   ([[Kubernetes Distributions]]).
3. **The bootstrap chain**: install the GitOps controller by hand, give it
   its repo credential, seed the bootstrap secrets
   ([[Secrets Management on Kubernetes]]) — the few imperative keystrokes
   on which all the declarative machinery hangs.
4. Reconverge, then restore data: volumes and databases from backups —
   which requires backup credentials that must be reachable *without* the
   cluster (an S3 credential stored only in the dead cluster's secret
   manager is the circular dependency that turns an outage into a loss).
5. Re-point the world: DNS, and whatever else names the cluster.

Each step has an inventory column: documented where, last exercised when,
depends on what. "Last exercised: never" is the honest answer on most
clusters — and even a tabletop walkthrough (talk the runbook through,
touch nothing) finds the missing credential or undocumented step at a
fraction of the cost of a real drill.

## What to record

Per pipeline: trigger, credentials held and their storage, push or pull
mode. The tag-bump mechanism and any auto-update bots. The runbook:
location, the five rebuild steps with their dependencies, the
outside-the-cluster credential stash (backup S3 keys, GitOps deploy key,
BMC passwords — see [[Out-of-Band Management and Firmware]]), and the date
anything was last rehearsed. Plus the recovery-time expectation: even a
rough "a weekend" vs "an hour" aligns effort with reality.

## Key takeaways

- CI builds images; CD changes the cluster — and push vs pull decides
  whether external systems hold cluster credentials.
- Under GitOps, CI's cluster power reduces to repo-write; inventory every
  pipeline's actual credentials anyway, especially the legacy push ones.
- Restore (etcd snapshot) and rebuild (reconverge from declarations) are
  different roads; the rebuild road proves the GitOps claim.
- The bootstrap chain and the outside-the-cluster credential stash are
  the whole game — a backup key locked inside the dead cluster is a loss.
- A runbook never exercised is a draft: tabletop it, and record the date.
