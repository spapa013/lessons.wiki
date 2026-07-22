# Static auto-unseal on Kubernetes

**Tags:** [[openbao|tag-openbao]], [[kubernetes|tag-kubernetes]], [[security|tag-security]], [[auto-unseal|tag-auto-unseal]], [[gitops|tag-gitops]]

This lesson explains how OpenBao (and its parent, HashiCorp Vault) protects its
data, what "sealing" means, and how the *static* auto-unseal mechanism keeps the
service available across restarts without a human pasting in keys. It assumes no
prior knowledge of OpenBao internals.

## The barrier, the root key, and the seal

OpenBao encrypts everything it writes to storage. That encrypted store is called
the **barrier** — from the outside it's just ciphertext. The data inside the
barrier is encrypted by an **encryption keyring**, and the keyring is in turn
locked by a single **root key** (sometimes called the master key). The root key
is not stored in the clear either; it is itself encrypted by an **unseal
mechanism**.

So there are several layers, each wrapping the next:

```
unseal mechanism ──encrypts──▶ root key ──encrypts──▶ encryption keyring ──encrypts──▶ your data
```

When the process starts, all it can see in storage is the encrypted root key and
the ciphertext barrier. It has no way to read its own data yet. In this state
OpenBao is **sealed**: it's running, but it refuses every request except the few
needed to unseal it. **Unsealing** is the transition from locked to serving: the
unseal mechanism yields the plaintext root key, the server uses that to decrypt
the encryption keyring, and with the keyring in memory it can read the barrier
and serve. Recovering the root key and unsealing are distinct — the root key is
the means; decrypting the keyring is the act.

A useful mental image: nested locks. Your data sits in a safe whose key is the
**encryption keyring**; the keyring is locked in a box opened by the **root
key**; and the root key is itself locked away by the **unseal mechanism**.
Unsealing works inward — the unseal mechanism releases the root key, the root key
frees the keyring, and the keyring opens the safe.

## Why auto-unseal exists

Classically, the unseal mechanism is **Shamir's Secret Sharing**: the unseal key
is split into several shares, and a threshold of them (say 3 of 5) must be
entered by humans every time the process restarts. That's secure, but it means a
person has to be present after every crash, node drain, or pod reschedule —
otherwise the service stays sealed and unavailable.

**Auto-unseal** removes the human from the restart path by delegating the
"decrypt the root key" job to an external mechanism that the process can reach on
its own at boot. Common mechanisms include a cloud KMS, a hardware security
module (HSM), a Transit engine on another OpenBao instance, or — the simplest —
a **static key**.

## The static seal mechanism

Static auto-unseal is the most basic option: you supply a single **32-byte
AES-256 key**, and OpenBao uses it to wrap and unwrap the root key. There's no
external service to call — the key is just a value the process is handed at
startup.

It is also the *weakest* auto-unseal, because the key sits in plain reach (in a
Kubernetes Secret, for example) rather than inside a KMS or HSM. It's a common
choice for bringing a cluster up quickly, with a plan to migrate to a stronger
mechanism — see [[Transit Auto-Unseal]] — later.

The configuration is a small stanza. Note that it only *names* where the key is
— it doesn't contain the key itself:

```hcl
seal "static" {
  current_key_id = "20260101-1"            # a stable label for this key
  current_key    = "file:///openbao/seal/key"   # or "env://BAO_SEAL_KEY"
}
```

The `current_key` value carries a prefix telling OpenBao where to read the actual
bytes from: `file://` (a mounted file) or `env://` (an environment variable). The
`current_key_id` is a permanent label — it must stay attached to that key for its
whole life, because key rotation works by moving the old key to
`previous_key`/`previous_key_id` and introducing a new `current_key`.

## Two independent inputs the process needs

This is the part worth internalizing. A running OpenBao server needs two separate
things that come from two separate worlds:

1. **Configuration** — fully declarative, safe to keep in version control. This
   is the HCL above plus the listener and storage stanzas. In a GitOps setup it
   lives in git and is applied automatically. The config only *references* the
   key by path; it never contains it.

2. **Key material** — a secret that must *never* be in version control. An
   operator generates 32 random bytes out of band and stores them in a
   Kubernetes Secret. That Secret is then surfaced into the container, either as
   a mounted file (`file://`) or an environment variable (`env://`).

The diagram below traces both paths into the pod, and then shows what the key
does once it's there.

![Static auto-unseal key lifecycle](artifacts/static-auto-unseal.svg)

## What happens at boot

Every time the pod starts (first launch, crash, reschedule, node reboot):

1. OpenBao loads the static key from the Secret into memory.
2. It reads the encrypted root key out of its Raft storage.
3. It uses the static key to decrypt the root key in memory.
4. With the root key it decrypts the keyring, the barrier opens, and OpenBao
   starts serving — with no human involved.

## Initialization is a one-time, separate step

The very first time OpenBao runs against empty storage, there is no root key yet.
Running `operator init` generates the root key, encrypts it with the static key,
writes it to storage, and hands back **recovery keys** and a **root token**.
Because this only makes sense once and produces secret material that a human must
capture, it's an imperative step (usually written up in a runbook), not something
declared in config.

A subtlety that trips people up: under auto-unseal, `init` returns *recovery*
keys, **not** *unseal* keys. They don't unseal anything — the seal mechanism does
that automatically. Recovery keys instead authorize sensitive operations like
regenerating a lost root token or migrating to a different seal later.

## Key takeaways

- OpenBao encrypts its data behind an encryption keyring; the keyring is locked
  by a root key, which is itself encrypted by the seal mechanism. "Sealed" means
  the root key isn't yet recovered to open the keyring.
- Auto-unseal lets the process decrypt the root key on its own at startup, so it
  stays available across restarts without manual key entry.
- Static auto-unseal uses a plain 32-byte key — simple, and the weakest
  auto-unseal, typically an interim posture before migrating to KMS/Transit.
- Config (declarative, in git) and key material (secret, out of band) are always
  separate; the config only points at the key.
- `init` is a one-time imperative step; with auto-unseal it yields recovery keys
  and a root token, not unseal keys.
