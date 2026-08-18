# Pod security and policy engines

**Tags:** [[kubernetes|tag-kubernetes]], [[security|tag-security]], [[pod-security|tag-pod-security]], [[kyverno|tag-kyverno]], [[admission|tag-admission]], [[inventory|tag-inventory]]

This lesson explains what makes a pod spec dangerous, the built-in guardrail
(Pod Security Standards, enforced per namespace), and the policy engines —
Kyverno, OPA Gatekeeper — that enforce everything the built-in doesn't. It
builds on the admission-control machinery from
[[The API Server Request Path]].

## A pod spec is a request for privileges

Containers isolate; pod specs can *un*-isolate. A handful of fields turn a
workload into (or near to) root on the node, and reading them is a core
audit skill:

- `privileged: true` — disables containment entirely; the container is
  effectively root on the host.
- `hostPath` volumes — mount any node path; `/var/lib/kubelet` or the
  container runtime's socket is node takeover by another name.
- `hostNetwork` / `hostPID` — share the node's network stack or process
  table; snooping and signaling across every workload on the node.
- `capabilities` — à-la-carte root powers (e.g. `SYS_ADMIN` ≈ most of
  root); `runAsUser: 0` — plain root in the container, one kernel bug from
  more.

None of these are *wrong* — CNI agents, storage daemons, and monitoring
collectors legitimately need several ([[Cluster Storage Systems]],
[[Pod Networking and the CNI]]) — which is precisely why the security model
is "deny by default, exempt the infrastructure," not "never."

## The built-in guardrail: Pod Security Standards

Kubernetes defines three canned profiles — the **Pod Security Standards**:

- **privileged** — anything goes (for infrastructure namespaces);
- **baseline** — blocks the known-dangerous fields above;
- **restricted** — hardened: also demands non-root, dropped capabilities,
  seccomp.

**Pod Security Admission** (built into the API server since v1.25) enforces
them **per namespace, via labels** — no objects to install:

```
kubectl label ns myapp pod-security.kubernetes.io/enforce=baseline
```

Each namespace can also set `warn` and `audit` modes (complain, don't
block) — the standard migration path before enforcing. The inventory read
is one line per namespace: which profile, which mode — and *unlabeled
namespaces enforce nothing*, so the gaps are the finding:

```
kubectl get ns -o custom-columns='NAME:.metadata.name,ENFORCE:.metadata.labels.pod-security\.kubernetes\.io/enforce'
```

## Policy engines: everything else

PSA checks exactly one thing — pod specs against the three profiles. Every
other rule a cluster wants ("images only from our registry," "every
workload needs resource limits," "no `latest` tags," "Ingress hosts must
be unique") needs a **policy engine**, installed as admission webhooks:

- **Kyverno** — Kubernetes-native: policies are YAML CRDs matching and
  validating (or mutating, or *generating*) resources; no new language.
  The usual choice when the policies are about Kubernetes objects.
- **OPA Gatekeeper** — policies in **Rego**, a general-purpose policy
  language: steeper, more expressive, favored where one policy codebase
  spans more than Kubernetes.

Both can run per-policy in **audit** or **enforce** mode, and both publish
violation reports — which makes the *real* posture queryable rather than
aspirational: a cluster with fifty policies in audit mode has a dashboard,
not a defense. (Native **ValidatingAdmissionPolicy** — CEL rules evaluated
in the API server — now covers simple validations without a webhook; see
the API server lesson.)

## Reading a cluster's posture

The full picture is three layers, each visible:

1. **PSA labels** per namespace — the guardrail map, gaps included.
2. **Engine + policies** — is Kyverno/Gatekeeper installed; each policy's
   subject and its audit-vs-enforce mode
   (`kubectl get clusterpolicies` / `kubectl get constraints`).
3. **The exemptions** — which namespaces are `privileged`, which workloads
   carry the dangerous fields, and *why*. The honest inventory isn't "no
   privileged pods" — it's the short, justified list of them
   (`kubectl get pods -A -o json` filtered for the fields above).

## What to record

Per namespace: PSA enforce/warn/audit labels (or their absence). Engine:
which, version, policy list with modes, violation counts from its reports.
Exemptions: every privileged/hostPath/hostNetwork workload with its
justification. And the direction of travel: what's in audit mode today
that's supposed to be enforced eventually — with a date, or it's
permanent.

## Key takeaways

- A handful of pod-spec fields (privileged, hostPath, host namespaces,
  capabilities) equal node-level power; infrastructure needs them,
  applications don't.
- Pod Security Admission enforces the three canned profiles per namespace
  via labels — unlabeled namespaces enforce nothing, so inventory the
  gaps.
- Policy engines (Kyverno = YAML-native, Gatekeeper = Rego) cover every
  rule beyond pod specs, as admission webhooks with audit/enforce modes.
- Audit mode is visibility, not protection — record which policies
  actually enforce.
- The deliverable is the justified-exemptions list, not a claim of zero
  privileged pods.
