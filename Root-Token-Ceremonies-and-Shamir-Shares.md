# Root Token Ceremonies and Shamir Shares

**Tags:** [[openbao|tag-openbao]], [[security|tag-security]], [[kubernetes|tag-kubernetes]]

OpenBao's most powerful credential is the **root token**: it bypasses every
policy check and can do anything the server can do. A hardened deployment
keeps none in existence — the token minted at initialization is revoked once
bootstrap ends, and if root powers are ever needed again, a fresh token is
*minted in a ceremony and revoked after use*. This lesson explains how that
ceremony works, why modern OpenBao requires it to be authenticated, and the
two-key trust model that falls out.

## Shamir shares: the outcome half

At initialization, OpenBao splits its master key material using **Shamir's
secret sharing**: the secret is divided into *n* shares such that any *k* of
them reconstruct it and any fewer reveal nothing at all (a common choice is
n=3, k=2). The shares go to different people, held out-of-band — never in
git, never in the cluster. They serve two purposes: unsealing the server
after a restart, and authorizing a root-token ceremony. The property that
matters: **no single person can do either alone.**

## The ceremony, step by step

The ceremony runs against the `sys/generate-root-token` endpoints and has
four moves:

1. **OTP.** The operator generates a random one-time password *client-side*
   (`bao operator generate-root -generate-otp`). The server never stores it.
2. **Init.** The operator starts an attempt with that OTP
   (`... -init -otp=<otp>`). The server returns a **nonce** — an attempt
   identifier, not a secret — and begins counting shares. Only one attempt
   can be open at a time.
3. **Share entries.** Each share holder presents their share against the
   nonce (`... -nonce=<nonce>`, share typed at a hidden prompt), one call per
   holder, until the threshold is met. The final response contains an
   **encoded token**: the new root token XORed with the OTP.
4. **Decode.** The operator decodes it (`... -decode=<encoded> -otp=<otp>`),
   recovering the root token. Decoding is pure arithmetic; the matching
   `sys/decode-token` endpoint is the one unauthenticated piece, because it
   touches no server state.

The XOR step is quiet but clever: the last share holder *sees* the final
response, yet learns nothing — without the OTP the encoded token is noise. So
the token materializes only in the hands of whoever holds the OTP, who in
turn never saw a share.

## Why the ceremony became authenticated

Every path OpenBao serves falls into one of three ACL classes:

- **Unauthenticated** — no token needed; things that must work on a sealed
  server (`sys/health`, `sys/init`, `sys/unseal`).
- **Sudo-protected** — a token whose policy grants the special `sudo`
  capability on the path (`sys/raw`, rotation, audit config).
- **Plain authenticated** — any token whose policy grants ordinary
  capabilities on the path.

Historically the ceremony was *unauthenticated*, on the logic that you need
root exactly when nothing else works. The flaw: anyone who could reach the
API — no credential at all — could start attempts, or worse, **cancel a
legitimate ceremony in progress**, a denial-of-service against your own
break-glass. OpenBao 2.5.3 disabled those legacy endpoints by default, and
2.6 shipped the replacement on the authenticated surface: plain authenticated,
deliberately *not* sudo — requiring a privileged token to mint a privileged
token would be circular.

This creates a trap for tight deployments. If every standing identity is
confined to a tenant namespace and the root namespace is empty, then after
the initial root token is revoked, *nothing can call the ceremony endpoints*.
The shares sit in three people's custody, useless — presenting a share is
itself an authenticated API call now. The fix is a **ceremony identity**: a
scoped identity in the root namespace whose policy grants exactly the
ceremony paths:

```hcl
path "sys/generate-root-token/attempt" {
  capabilities = ["create", "read", "update", "delete"]
}
path "sys/generate-root-token/update" {
  capabilities = ["create", "update"]
}
```

A token carrying only this policy can start, feed, inspect, and cancel
attempts — and nothing else. It cannot read a secret, touch the seal, or
reach raw storage. On Kubernetes, a natural shape is a Kubernetes-auth role
bound to a dedicated service account (no stored credential — tokens are
minted on demand via the TokenReview flow by cluster administrators), with a
userpass user as a backup that depends on nothing outside OpenBao.

## The two-key model

The authenticated ceremony splits power into two disjoint halves:

- The **ceremony identity** controls the *process* — start, feed, inspect,
  cancel — but holds no shares, so it can never influence the *outcome*.
  Worst-case abuse of a leaked ceremony token is disrupting an attempt.
- The **share holders** control the outcome but not the process — their
  share-presenting calls are authenticated, so without a ceremony token their
  shares are inert.

Minting a root token requires both halves cooperating, plus a threshold of
holders. That is strictly stronger than the legacy model (where the process
half was open to anonymous callers) and no weaker on the outcome (the shares
gate it exactly as before).

## A concrete walkthrough

Cast: **O**, an operator who can obtain a ceremony token; **H1** and **H2**,
share holders with no cluster rights, on their own workstations.

1. O logs in as the ceremony identity, generates the OTP, inits the attempt,
   and records the nonce. Server: attempt open, progress 0/2.
2. H1 must reach `sys/generate-root-token/update`. Two mechanics:
   - **Handoff:** H1 takes the keyboard at O's terminal; O's command carries
     the ceremony token; H1 types their share at the hidden prompt. O never
     sees the share (hidden input, no history).
   - **Remote:** O sends H1 the nonce and a fresh short-lived ceremony token.
     H1 posts their share directly to the API (`curl` with the token, key and
     nonce in the body). Handing out a ceremony token is acceptable *because*
     the identity is so weak — it delegates only "permission to knock."
3. H2 does the same. At threshold, H2's response carries the encoded token —
   XOR-blinded, useless to H2.
4. O decodes with the OTP. O now holds the root token, having never seen a
   share; H1 and H2 saw only their own shares.

The server authenticated every call via O's ceremony tokens; it never
authenticated H1 or H2 *as people*. Their power is purely cryptographic (they
know things); O's is purely bureaucratic (the server takes O's calls). The
final ledger: O has OTP + token, each holder has one share, nobody has
someone else's artifact.

## Takeaways

- Keep no standing root token; mint via ceremony, revoke after use.
- The modern ceremony is authenticated end to end (except decoding), so a
  deployment with a bare root namespace must deliberately provision a scoped
  ceremony identity *before* revoking its last root token — or the
  break-glass path becomes unreachable.
- Scope the ceremony policy to the attempt/update paths alone: the identity
  should control the process, never the outcome.
- The OTP/XOR blinding means the operator and the holders can be mutually
  distrustful and the ceremony still leaks nothing across roles.
