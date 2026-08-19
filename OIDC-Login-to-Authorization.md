# OIDC login to authorization: roles, entities, groups, and policies

**Tags:** [[openbao|tag-openbao]], [[identity|tag-identity]], [[oidc|tag-oidc]], [[auth|tag-auth]], [[policies|tag-policies]]

This lesson traces what happens inside OpenBao between an OIDC browser login
and a permitted (or denied) request: the objects involved — the auth mount's
**role**, the **entity** and its **alias**, **groups**, **policies**, and the
**token** that ties them together — and the exact moment each one acts. It uses
a generic OIDC identity provider; nothing is provider-specific. Namespaces and
mounting OIDC across tenants are covered separately in
[[Namespaces and OIDC Login]] — here a single namespace is assumed.

## The cast

Six players, each a distinct object with its own job:

- **Auth mount** — an instance of the OIDC auth method, enabled at a path. Each
  mount has an **accessor** (a stable ID like `auth_oidc_123`) that other
  objects use to refer to it.
- **Role** — a login profile on the mount. Every login is processed through
  one; it decides *who may log in at all* and shapes the raw token that comes
  out.
- **Entity** — the identity store's durable record of a person. It outlives any
  single login or token.
- **Alias** — the link "on *this* mount, *this* entity is known by *this*
  name." An entity can hold aliases on several mounts (the same person via OIDC
  and via a username/password method, say).
- **Group** — a set of entities carrying attached policies. An **internal**
  group's membership is edited inside OpenBao; an **external** group's
  membership is computed at login from the identity provider's claims.
- **Policy** — the only thing that ever grants access: named path rules,
  attached to tokens directly or through groups.

![The OIDC identity chain: the identity provider asserts claims, the mount's role gates the login and names the alias, the identity store holds the entity, alias, and external groups, the token carries the union of role and group policies, and templates resolve against the entity per request.](artifacts/2026-08-19-oidc-identity-chain.svg)

## Login time: five links

**1. The identity provider asserts who you are.** The browser is redirected to
the IdP, the person authenticates *there*, and the IdP returns a signed
`id_token` containing **claims** — statements like `username = "ana"` and
`groups = ["eng"]`. OpenBao verifies the signature against keys fetched from
the IdP's discovery URL and never sees a password. Everything downstream is
built from the claims.

**2. The role gates entry.** The role can set **bound claims** — conditions an
incoming token must satisfy, e.g. "the `groups` claim must contain `eng`" — and
a login that fails them is rejected outright: no token is issued, nothing is
created. The role also declares `user_claim`: which claim becomes the person's
identifier. A well-kept role grants little or nothing itself (its
`token_policies` stay minimal), for reasons below.

**3. An entity and alias materialize.** On first login through the mount, the
identity store auto-creates an **entity** for the person and an **alias** on
that mount whose *name* is the `user_claim` value — `ana`. Subsequent logins
reattach to the same entity through the alias. Alias names are unique per
mount: no two entities can be `ana` on `auth_oidc_123`.

**4. Groups map claims to policies.** Each **external group** has a **group
alias** naming the claim value it matches. At login, OpenBao walks the asserted
`groups` claim, matches values against group aliases on this mount, and the
entity belongs to exactly the matching groups *for that session* — recomputed
every login, owned by whoever administers the directory behind the IdP. Each
matched group contributes its attached policies.

**5. The token carries the union.** The issued token's effective policy set is:

```
token_policies      what the role attaches — every login, unconditionally
identity_policies   what the entity's groups attach — this login's memberships
default             boilerplate self-service (renew self, look self up)
```

`bao token lookup` shows the first two as separate fields, which makes the
layering inspectable at a glance.

## Why the role should stay a bare gate

Both the role and groups can attach policies, so the design question is where
capability should live. Attaching through **groups** keeps a clean separation:

- The **role answers "may this person enter?"** — a yes/no asserted at login.
- **Groups answer "what is entry worth?"** — derived from directory
  membership, and therefore granted and revoked *in the directory*, not by
  editing OpenBao configuration.

A policy on the role lands on every entrant no matter which claim admitted
them; a policy on a group lands only on members. Keeping the role's
`token_policies` empty means every capability is explainable by a group
membership — and removing a person from a directory group strips the matching
capability at their next login with no OpenBao-side change at all.

## Request time: policies and templates

Authorization happens per request: the path is matched against every stanza in
the token's effective policies, and anything not explicitly granted is denied —
OpenBao is default-deny, so isolation is usually the *absence* of a grant
rather than a deny rule.

Policies may contain **templates** — placeholders resolved against the
requesting token's identity at evaluation time, not when the policy is written:

```hcl
path "secret/data/{{identity.entity.aliases.auth_oidc_123.name}}/*" {
  capabilities = ["create", "read", "update", "delete"]
}
```

For Ana's token this evaluates as `secret/data/ana/*`; for another user, their
own name. One policy text yields a per-person effective path — which is how a
single policy can give every user a private area with no per-user
configuration.

The template keys on the **alias name for a specific mount accessor**, and that
choice is load-bearing. The alias name is exactly what the IdP asserted via
`user_claim`, and it is unique on the mount — so the resolved path is bound to
the externally-vouched identity. Templating on the *entity name* instead would
key on a free-form, renamable OpenBao object: weaker anchoring, and an
invitation to collisions. The cost of accessor-keying is operational: the
accessor is baked into the policy text, so remounting the auth method (which
issues a new accessor) silently breaks the template until the policy is
rewritten.

## Where administration actually lives

The net effect of the chain is that per-user administration disappears from
OpenBao:

- **Admission** — being able to log in — is directory group membership,
  checked by the role's bound claims.
- **Capability** — what a login can do — is directory group membership,
  mapped by external groups to policies.
- **Revocation** — both of the above — is removal from directory groups (or
  account disablement) at the IdP; it takes effect at the next login, since
  group membership and claims are evaluated when tokens are issued, not
  continuously.

OpenBao-side objects (the mount, role, groups, policies) are configured once
and change only when the *rules* change, never per person.

## Key takeaways

- One login touches five objects in order: IdP claims → role (gate) →
  entity + alias (durable identity) → external groups (claim-to-policy
  mapping) → token (the union).
- A token's power is `token_policies` (from the role) plus `identity_policies`
  (from groups) plus `default` — and keeping the role bare makes every
  capability traceable to a group membership.
- Policies are the only grant mechanism, evaluated default-deny per request;
  isolation is typically an absent grant, not a deny rule.
- Templated policies resolve `{{identity.entity.aliases.<accessor>.name}}`
  against the requesting token's entity at request time — one policy, a
  per-person path — and keying on the alias name binds the grant to the
  IdP-asserted identity.
- Group membership and claims are read at login, so directory changes (grants
  and revocations alike) land on the *next* login, not mid-session.
