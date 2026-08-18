# Helm and Kustomize

**Tags:** [[kubernetes|tag-kubernetes]], [[helm|tag-helm]], [[kustomize|tag-kustomize]], [[gitops|tag-gitops]], [[inventory|tag-inventory]]

This lesson explains the two standard ways Kubernetes manifests are
packaged and varied — Helm's templating and Kustomize's patching — how they
differ, how they combine, and what to inventory about each. They're the
layer between raw YAML and the GitOps machinery of
[[GitOps Fundamentals]].

## The problem both solve

Nobody maintains raw manifests at scale: the same application needs
different replica counts, hostnames, and resources per environment, and
third-party software would otherwise mean hand-copying hundreds of lines of
someone else's YAML. Helm and Kustomize are two philosophies for generating
variations of manifests:

- **Helm**: manifests are **templates** with holes; a values file fills
  the holes.
- **Kustomize**: manifests are complete, valid YAML; **patches** layered on
  top change what differs.

## Helm: packages and releases

A **chart** is a directory of Go-templated manifests plus a `values.yaml`
declaring every knob and its default. Installing a chart with your own
values produces a **release** — a named, versioned instance in a namespace.
Releases support `upgrade`, and `rollback`; `helm list -A` enumerates them,
which makes it an inventory primitive:

```
helm list -A        # every release, its chart, chart version, namespace
helm get values <release>   # what was overridden from defaults
```

Helm's biggest role in practice is **distribution**: nearly all third-party
infrastructure — ingress controllers, cert-manager, monitoring stacks,
Longhorn — ships as a chart in some **repository** (increasingly as OCI
artifacts in container registries). For each installed chart the inventory
wants four things: chart, chart version, *app* version it deploys, and the
values overridden — the overrides file is precisely "everything
non-default about our install," the highest-density inventory artifact
there is.

Two cautions. Chart version ≠ app version (charts version independently of
the software inside — record both). And a chart is arbitrary code
generating manifests: reviewing `helm template` output (or letting the
GitOps tool render and diff it) is the only way to know what a chart
actually creates.

## Kustomize: bases and overlays

Kustomize (built into kubectl: `kubectl apply -k`) starts from a **base** —
plain, complete manifests — and applies **overlays**: directories with a
`kustomization.yaml` naming the base plus patches, image-tag overrides,
common labels, name prefixes, and generated ConfigMaps/Secrets.

```
base/                 # the app, complete and valid
overlays/
  staging/            # patch: 1 replica, staging hostname
  prod/               # patch: 3 replicas, prod hostname, more memory
```

The philosophy trade: no template language and every layer is readable
YAML — but no packaging or versioning either; Kustomize varies *your*
manifests rather than distributing anyone else's. Hence the standard
pairing rather than rivalry: **third-party software via Helm, your own
apps and environment variation via Kustomize** — and the two compose
(Kustomize can post-process rendered charts; Flux's `HelmRelease` +
`Kustomization` split, or Argo apps of either type, formalize the same
pairing).

## Under GitOps

With a GitOps controller in charge, neither tool is *run* by humans:
`helm install` from a laptop and `kubectl apply -k` from a terminal are
exactly the "islands" the GitOps lesson warns about. Instead the repo
holds `HelmRelease` objects / Argo Applications (chart, version, values —
the controller renders and applies) and Kustomize trees the controller
builds. One practical consequence worth recording: releases managed this
way may not appear in `helm list` (Flux's do; Argo's don't — it templates
rather than installs), so the *repo*, not the helm CLI, is the
authoritative release list on a GitOps cluster.

## What to record

Every Helm release: chart, repo/OCI source, chart version, app version,
values overrides, and *what manages it* (Flux/Argo/hand-run). Kustomize:
the base/overlay tree map and what each overlay is for. The renovation
question: how chart-version bumps happen (Renovate bot, manual, never).
And version pinning discipline: floating chart versions (`>=1.0`) or
un-pinned images in overlays are drift waiting to happen — flag them.

## Key takeaways

- Helm templates and packages (charts → releases, the third-party
  distribution standard); Kustomize patches complete YAML (bases →
  overlays, the vary-your-own standard). Most clusters rightly use both.
- Chart version and app version differ — inventory both, plus the values
  overrides, which encode every non-default decision.
- A chart is code: what it creates is only knowable from its rendered
  output.
- On a GitOps cluster the repo is the release list — `helm list` may lie
  by omission (Argo-managed releases don't appear).
- Hand-run helm/kubectl are GitOps islands; the inventory's job is to
  attribute every release to its manager.
