# Namespaces, auth mounts, and one OIDC login across them

**Tags:** [[openbao|tag-openbao]], [[identity|tag-identity]], [[oidc|tag-oidc]], [[namespaces|tag-namespaces]], [[multi-tenancy|tag-multi-tenancy]], [[auth|tag-auth]]

This lesson explains OpenBao **namespaces** — the mechanism that partitions one
server into isolated tenants — how **auth methods** attach to them, and, in
depth, how the **OIDC** auth method plus the identity store let a person log in
*once* and reach both their team's namespace and a personal one. It assumes you
know OpenBao stores secrets at paths and that access is granted by policies;
everything else is introduced as it appears.

## Namespaces: folders that are also walls

A namespace is a slice of an OpenBao server that behaves like a miniature
OpenBao of its own. Each namespace holds its **own** secret engines, auth
methods, policies, and identity data. They nest like directories:

```
(root)
└── teams/
    ├── payments/        ← one team's world
    └── search/          ← another's
└── users/
    └── ana/             ← one person's world
```

The wall property is what makes them more than folders: a token issued in a
namespace can address that namespace and its *descendants* — never siblings,
never ancestors. From `teams/`, the path `payments/secret/app` reaches down
into `teams/payments`. But a token living in `teams/payments` cannot even
*express* a path in `teams/search`; there is no traversal to block because the
path can't be written. Isolation is structural, not a deny rule someone must
maintain — a mis-typed policy in one tenant can't leak another tenant's
secrets.

That's also why namespaces suit administration boundaries: an admin identity
confined to `teams/` can manage everything beneath it while root-level
operations (seals, root tokens) remain unreachable by construction.

## Auth methods are mounted per namespace

An **auth method** is a plugin that turns some external credential into an
OpenBao token. Enabling one creates a **mount** — an instance at a path, in one
specific namespace — and each mount gets a unique **accessor** (an ID other
objects use to refer to it). Common methods:

- `userpass` — usernames and passwords stored in OpenBao itself; no external
  identity.
- `kubernetes` — pods authenticate with their service-account tokens; the
  workload method.
- `token` — raw bearer tokens; mostly for bootstrap and break-glass.
- `oidc` / `jwt` — browser single sign-on against an external identity
  provider; the human method this lesson focuses on.

The same method can be mounted many times in many namespaces, and each mount is
independent — its own configuration, its own users or roles. A token always
belongs to the namespace whose mount issued it.

## OIDC in depth

OpenID Connect (OIDC) is the standard that lets an application delegate login
to an **identity provider** (IdP) — a company SSO, a university login page. The
IdP is only the login front-end; behind it sits the organization's
**directory** — its database of users and groups (LDAP, Google Workspace, a
university's group manager). At login the IdP authenticates the person, reads
their memberships from the directory, and hands the application a signed
**id_token** (a JWT — a JSON document the IdP signs) containing **claims**:
statements like `email`, `sub` (a stable user ID), and often `groups` (the
directory groups the user belongs to). The application never sees a password.

Enabling and configuring the mount takes three objects. First the mount and its
connection to the IdP:

```bash
bao auth enable oidc

bao write auth/oidc/config \
    oidc_discovery_url="https://login.example.edu" \
    oidc_client_id="openbao" \
    oidc_client_secret="$CLIENT_SECRET" \
    default_role="member"
```

The `oidc_discovery_url` is the IdP's well-known address — OpenBao fetches the
IdP's signing keys and endpoints from it automatically. The client ID and
secret come from registering OpenBao as an application *at the IdP*; the secret
is supplied out-of-band, never committed to version control.

Second, a **role** — the login profile that says what to request and what an
incoming token must look like:

```bash
bao write auth/oidc/role/member \
    user_claim="sub" \
    groups_claim="groups" \
    oidc_scopes="openid,email,groups" \
    allowed_redirect_uris="https://bao.example.edu/ui/vault/auth/oidc/oidc/callback" \
    token_policies="default"
```

`user_claim` names the claim that identifies the person; `groups_claim` names
the one carrying group memberships (we'll use it shortly). The
`allowed_redirect_uris` list must match what was registered at the IdP — it's
where the browser is sent back after login.

Third, the flow at login time: the user picks *OIDC* on the login screen → a
popup opens on the IdP → they authenticate there (existing SSO session usually
makes this instant) → the IdP redirects the popup to the callback URI with a
signed id_token → OpenBao verifies the signature against the IdP's published
keys, checks the role's constraints, and issues a token. Same GUI before and
after; the IdP page is a brief detour.

## The identity store: entities, aliases, and groups

Every namespace has an **identity store** — a built-in subsystem (at the
`identity/` path) holding three record types:

- An **entity** is the canonical person. Created automatically on first login.
- An **alias** links a login on a specific auth mount to an entity: "the OIDC
  mount's user `sub=ana` is entity X." The alias references the mount by its
  accessor.
- A **group** holds entities and carries attached policies. An **internal
  group**'s membership is edited by hand inside OpenBao. An **external
  group**'s membership is *computed at login*: each value in the id_token's
  `groups_claim` is matched against **group aliases**, and the user is a member
  of exactly the matching groups, recomputed every login.

External groups are the bridge to the directory. Suppose the directory has a
group named `payments-eng`, which the IdP reports in the claim:

```bash
# One-time: an external group, and an alias tying it to the claim value
bao write identity/group name="payments-eng" type="external"
bao write identity/group-alias \
    name="payments-eng" \
    canonical_id=<group_id> \
    mount_accessor=<oidc_mount_accessor>
```

From now on, membership is owned by whoever administers `payments-eng` in the
directory — adding a person there grants them on their next login; removing
them revokes. No per-user administration happens in OpenBao at all, and there
is no API by which users can join a group themselves.

## One login, many namespaces

Here is where the pieces compose. Three facts, all established above: a token
can address its namespace's descendants; groups apply their policies in *the
namespace where the group lives*; and a group may include members from another
namespace.

So: mount OIDC **once, in the parent**. The person logs in at `teams/` and
their entity, alias, and external-group memberships live there — the external
group is anchored to the parent because its alias must reference the OIDC
mount's accessor, and aliases can only reference a mount in their own
namespace. Each child namespace then grants access with a small **internal
group of its own**, whose member is the parent's external group (or entity),
and whose policies are the child's *local* policies:

```
teams/                          ← OIDC mount, entity "ana",
  external group: payments-eng     external groups from claims
└── teams/payments
      policy: editor            ← defined here, can only express local paths
      internal group: editors   ← member: payments-eng (from teams/)
                                   policies: editor
users/… or teams/ana
      policy: owner
      internal group: ana-own   ← member: ana's entity (or her personal
                                   directory group); policies: owner
```

Note the internal group is not a gate — namespaces have no allow-list of who
may enter. What it does is *confer its attached policies on its members* when
they operate in its namespace; access is always granted by the policy. The
chain at request time: Ana's token — issued in `teams/` — addresses
`teams/payments/secret/app` → the identity engine asks which groups in
`teams/payments` she belongs to, directly or through member-groups → it finds
`editors` (via `payments-eng`) → the `editor` policy joins the evaluation →
that policy is what permits the path. When the same token addresses her
personal namespace, the group there contributes `owner` instead. One login;
per-namespace grants; and every policy stays inside the namespace it governs,
so the walls hold even against policy typos.

The user experience: log in once, then switch namespaces in the GUI's namespace
picker — team secrets and personal secrets under a single session.

## Key takeaways

- A namespace is a self-contained slice — its own mounts, policies, identity
  store — and a token can reach only its own namespace and descendants:
  isolation is structural.
- Auth methods (`userpass`, `kubernetes`, `token`, `oidc`…) are mounted per
  namespace; each mount independently maps an external credential to a token in
  that namespace.
- OIDC delegates login to an identity provider, the login front-end for the
  organization's directory of users and groups; OpenBao verifies the signed
  id_token and reads identity and group claims from it — configuration is a
  mount config plus a role.
- External groups mirror directory groups: membership is computed from the
  `groups` claim at every login, owned by the directory, and not editable (or
  joinable) inside OpenBao.
- One login spans many namespaces by mounting OIDC in the parent and having
  each child grant through a local internal group whose member comes from the
  parent — the group confers its namespace-local policies, and the policy is
  what grants access.
