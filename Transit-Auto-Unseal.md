# Transit auto-unseal, and how the consumer is bootstrapped

**Tags:** [[openbao|tag-openbao]], [[kubernetes|tag-kubernetes]], [[security|tag-security]], [[auto-unseal|tag-auto-unseal]], [[transit|tag-transit]]

This lesson explains Transit auto-unseal — a stronger alternative to the static
key covered in [[Static Auto-Unseal on Kubernetes]] for unsealing OpenBao (or
Vault) — why it is more secure, and how it answers the obvious objection: "if
another OpenBao holds the key, doesn't *that* one need unsealing too?" It assumes
only the basics of sealing: OpenBao keeps its stored data encrypted, a root key
is needed to decrypt it, and that root key is itself encrypted by a seal
mechanism. Recovering the plaintext root key is the seal mechanism's job;
"unsealing" is the server then *using* that root key to unlock its data and begin
serving — two related but distinct steps, as the flow below shows.

## What Transit is

The **Transit engine** is OpenBao's "encryption as a service": it holds
encryption keys and will encrypt or decrypt data you send it, but it **never
hands the key back**. You give it ciphertext, it returns plaintext (or vice
versa); the key stays inside.

Transit auto-unseal uses a *second*, separate OpenBao instance — call it the
**Transit instance** — whose only job is to hold one such key. The main cluster
(the **consumer**) is configured with a `seal "transit"` stanza pointing at it.

## The unseal flow

On startup the consumer is sealed: all it has is its own *encrypted* root key. To
unseal:

1. The consumer sends its encrypted root key to the Transit instance's decrypt
   endpoint.
2. Transit decrypts it with the key that never leaves, and returns the plaintext
   root key.
3. The consumer uses the plaintext root key to decrypt its internal keyring and
   open the barrier — it is now unsealed and can serve. (Getting the root key in
   step 2 and unsealing here are distinct: the root key is the means, decrypting
   the keyring is the act.)

The unwrapping key never crosses the wire and never lands in the consumer's
config, environment, or storage. The consumer only ever holds its encrypted root
key plus a *credential to call Transit* — never the key itself.

## Why it is more secure than a static key

With a static seal, the actual key sits at rest in the consumer's storage
(e.g. a Kubernetes Secret in etcd): read that Secret and you can decrypt
everything. Transit changes the shape of the problem:

- **The key is never at rest where the consumer can leak it.** Compromising the
  consumer's storage no longer yields the master key — only a revocable token.
- **Unsealing is mediated and revocable.** Every unseal is an API call Transit
  can log, rate-limit, scope by policy, and revoke. A leaked static key can't be
  revoked without re-keying everything; a compromised consumer's token you simply
  delete.
- **Trust domains separate.** The Transit instance is small and single-purpose,
  can be network-isolated to only its consumers, and operated by a tighter set of
  hands.
- **Defense in depth.** An attacker now needs the consumer's encrypted storage
  *and* a valid Transit credential *and* a network path *and* to defeat Transit's
  policy and audit — versus "read one Secret."

The other big win is fan-out: instead of N consumers each holding the real key in
N places, you have **one** hardened instance holding the key and N consumers
holding only revocable credentials. You shrink the number of places the key lives
from N to 1, and concentrate all your hardening there.

## What Transit protects — at rest, not live memory

A natural objection: the decrypt step *returns the plaintext root key* to the
consumer — and that key is all you need to decrypt OpenBao's data. So isn't
Transit bypassed the moment that key is returned?

The key realization is that **a running server must hold the plaintext root key
in its memory no matter which seal you use** — static, Shamir, cloud KMS, or
Transit all end with the plaintext key in RAM, because that is what decrypts the
data being served. Transit never claimed to keep the plaintext key out of the
live process; that is impossible for a functioning server. So "the plaintext key
ends up in the consumer" is equally true of a static key — it is not something
Transit makes worse.

What Transit removes is the **at-rest unwrapping key**, and that is the whole
point. Compare the two at the realistic attack — *someone steals your storage*
(an etcd snapshot, a volume backup, read access to the Secret):

- **Static seal:** the unwrapping key sits at rest in storage, right beside the
  encrypted root key. Steal the storage and you have both — decrypt it offline,
  with no running server, no network, no trace, forever. Total compromise from a
  single read.
- **Transit:** your storage holds *only ciphertext* — the encrypted root key.
  There is no unwrapping key on the consumer to steal. Turning that ciphertext
  into the plaintext key requires a live, authenticated, policy-checked,
  **audited**, **revocable** call to the separate Transit instance. The stolen
  snapshot is a blob you cannot open.

That is the upgrade: Transit converts "storage compromise = instant, silent,
permanent total loss" into "storage compromise = useless ciphertext." Two
supporting points: the returned plaintext key crosses the consumer↔Transit link
inside TLS (ideally mutual TLS), so it is not exposed in cleartext on the wire;
and it exists only transiently in RAM rather than persisted on disk.

Where Transit genuinely does *not* help: an attacker with privileged live access
to the running consumer — root on the node, able to read process memory — can
scrape the plaintext root key regardless of seal type. No seal mechanism defends
that, but it is a far higher bar than reading a Secret, it is transient (rotate
the key and a past capture goes stale), and the unseal call is audited so the
access is at least visible. The line Transit defends is storage-at-rest
compromise — the common, low-bar, offline, silent attack — not live-memory
compromise, which nothing can fully prevent.

## "Doesn't the Transit instance need unsealing too?"

Yes — and that is the point, for two reasons.

**The regress terminates somewhere you can afford the strong answer.** Every
auto-unseal scheme bottoms out somewhere (cloud KMS in the provider's hardware,
an HSM in silicon). Transit bottoms out in the Transit instance's *own* seal —
and because it is one small, rarely-restarted instance, you can use the
strong-but-inconvenient options you couldn't use across a whole fleet:

- **Manual (Shamir) unseal** — humans enter key shares on the rare restart.
  Unacceptable for a busy main cluster that reschedules constantly with no human
  present; perfectly fine for one instance that restarts rarely.
- **A TPM/HSM hardware root** — a single instance can be pinned to a node that
  has the hardware, even when the main fleet can't be (its pods move around).

So the deferral relocates the unavoidable "who unseals the unsealer?" question
from *every node, can't pin, can't babysit* to *one node, can pin to hardware or
accept a human ceremony* — the one place the good answer is affordable.

**Even ignoring the terminator, deferral concentrates risk.** One hardened,
isolated key-holder plus N consumers with revocable credentials is strictly
better than N copies of the master key at rest.

## Bootstrapping: where does the consumer's credential come from?

This is the same question one layer down: to call Transit, the consumer needs a
*credential*, and if that credential were a long-lived secret you stored, you'd
have just moved the problem. Two approaches:

- **Static token (simple, weaker).** Create a token on the Transit instance with
  a tight policy (decrypt only, on the one seal key) and inject it into the
  consumer. This *is* a stored secret — but a **scoped, revocable, renewable**
  one, not the master key. Better than static-key-everywhere, but it still leaves
  a credential at rest.

- **Kubernetes auth (strong, recommended on K8s).** The consumer authenticates to
  the Transit instance using its **ServiceAccount token** — the JWT the kubelet
  automatically mints and rotates for every pod. The Transit instance's
  Kubernetes auth method validates that token (a token-review call against the
  cluster API), confirms the pod's identity, and maps it to the decrypt-only
  policy, handing back a short-lived Transit token. The consumer uses that to
  decrypt its root key and unseal.

  The elegant part: the *bottom* credential is the ServiceAccount token, which is
  **issued and rotated by the orchestrator, not stored by you**. There is no
  long-lived secret you place anywhere. So the credential's regress terminates at
  the platform's own identity system — just as the key's regress terminates at
  Transit's hardware-or-human seal.

  (In practice the seal stanza reads a token from a file or env; on Kubernetes a
  small agent performs the ServiceAccount login and refreshes that token, so the
  server only ever sees a short-lived, auto-renewed credential.)

![Transit auto-unseal and bootstrapping](artifacts/transit-auto-unseal.svg)

## Key takeaways

- Transit auto-unseal delegates decryption of the root key to a separate OpenBao
  whose key never leaves it; the consumer holds a revocable credential, never the
  key.
- It beats a static key on every axis that matters: no key at rest on the
  consumer, revocable and audited unsealing, isolated trust domain, and one
  key-holder instead of N.
- The "turtles all the way down" objection is real but bounded: the regress ends
  at the Transit instance's own seal (manual Shamir or a TPM/HSM), which is
  affordable precisely because it's one small, pinnable instance.
- Bootstrapping the consumer's credential is the same question one level down;
  Kubernetes auth answers it best, because the root credential (the ServiceAccount
  token) is minted and rotated by the platform rather than stored by you.
