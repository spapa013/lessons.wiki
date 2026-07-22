# Lessons

Standalone explainers, each understandable on its own. Read whichever one you
need; order doesn't matter. Lessons are grouped by topic below, and each carries
a `Tags:` line at the top for cross-cutting themes.

## Sealing & Auto-Unseal

- [[Static Auto-Unseal on Kubernetes]] — what "sealing" means, and how a plain
  32-byte key keeps OpenBao available across restarts without manual key entry.
- [[Transit Auto-Unseal]] — the stronger alternative: delegating root-key
  decryption to a separate OpenBao whose key never leaves it, and how the
  consumer is bootstrapped.

## TLS & PKI

- [[Public Edge TLS vs Internal CA]] — why a clustered service needs two kinds
  of certificate, building a private CA with cert-manager, and why one shared CA
  beats per-node self-signed certs.

## Identity & Multi-Tenancy

- [[Namespaces and OIDC Login]] — how namespaces partition one server into
  isolated tenants, how auth methods mount per namespace, and how one OIDC login
  reaches many namespaces.
