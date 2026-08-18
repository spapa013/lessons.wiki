# The external dependency surface

**Tags:** [[kubernetes|tag-kubernetes]], [[dependencies|tag-dependencies]], [[dns|tag-dns]], [[networking|tag-networking]], [[inventory|tag-inventory]]

This lesson closes the inventory series by looking *outward*: everything
the cluster needs that it doesn't itself provide. Individual dependencies
have surfaced throughout the other lessons; here they're gathered into one
discipline, because the failure mode this section prevents is specific —
the outage caused by something nobody thought of as part of the cluster at
all.

## The test that defines the list

A dependency belongs on this list if the cluster degrades when it's
unreachable, wrong, or revoked — even though no `kubectl` command will
ever show it. Three probing questions generate the list better than any
template: *What breaks if the internet goes away? What breaks if this
credential expires? What breaks if the building loses power and comes
back?*

## The physical and network substrate

The cluster sits on infrastructure that predates and outlives it:

- **The LAN itself** — the router/firewall, switches, VLANs, and who
  administers them. The cluster's node network, the BMC management network
  ([[Out-of-Band Management and Firmware]]), and any storage VLAN
  ([[Cluster Storage Systems]]) are all *someone's* configuration on *some*
  device — name the device and the someone.
- **DHCP and IP allocation** — node IPs, the MetalLB pool
  ([[Getting Traffic Into the Cluster]]), and BMC addresses must not
  collide; the reservation scheme lives in the router, not the cluster.
- **Power and internet service** — the UPS story (already inventoried) and
  the uplink: one ISP or two, and what actually still works during an
  outage (is the cluster usable LAN-only?).

## Identity, names, and time

Three quiet services that everything else assumes:

- **The identity provider** — if OIDC is in play
  ([[Cluster Authentication and RBAC]], [[Namespaces and OIDC Login]]),
  the IdP (Google, Keycloak, Authentik…) is a login dependency for humans
  — and if the IdP itself runs *on the cluster*, that's a circular
  dependency with a break-glass implication: keep one non-OIDC admin path
  that works when the cluster (and thus the IdP) is down.
- **DNS domains** — the registrar, the DNS host, credentials for both
  (plus external-dns's write credential — [[Cluster DNS and Egress]]),
  and domain expiry dates: a lapsed domain takes down every certificate
  and hostname at once. ACME certificates add Let's Encrypt (and the
  DNS-challenge API credential) to the chain
  ([[Public Edge TLS vs Internal CA]]).
- **Time** — the NTP upstreams every node syncs to
  ([[Node Configuration Essentials]]); wrong time breaks TLS and auth
  cluster-wide.

## Upstream internet services

The assumed-reachable list from [[Cluster DNS and Egress]], now with an
owner column. The recurring entries: container registries and their rate
limits ([[Supply Chain and Runtime Security]]), OS and package mirrors,
Helm/OCI chart sources ([[Helm and Kustomize]]), the git host — a special
case, since under GitOps it holds the cluster's desired state and its
outage freezes deploys ([[GitOps Fundamentals]]) — plus cloud services in
supporting roles: off-site backup buckets
([[Snapshots, Backups, and Object Storage|Snapshots-Backups-and-Object-Storage]]), external monitoring
([[Dashboards, Alerting, and Uptime|Dashboards-Alerting-and-Uptime]]), notification services (Slack,
SMTP). For each: what depends on it, what credential connects to it, where
that credential is stored, and what its absence breaks.

## Credentials and money

Two cross-cutting columns finish the table:

- **The external credential ledger** — every entry above is reached by a
  credential (registrar login, cloud API key, registry token, IdP admin,
  ISP account). These are exactly the credentials that must survive the
  cluster's death ([[CI/CD and Cluster Rebuild|CI-CD-and-Cluster-Rebuild]]'s outside-the-cluster
  stash), so their storage location — password manager, sealed envelope —
  and their *holders* are the inventory.
- **Renewal dates and billing** — domains, certificates beyond ACME,
  cloud subscriptions, support contracts. Expiry-by-forgetting is the
  most preventable outage class there is; the fix is a dated list and a
  calendar.

## What to record

One table, four columns per row: the dependency, what breaks without it,
the credential and where it lives, the renewal/expiry date if any. Rows
grouped as above — substrate, identity/names/time, upstream services —
plus the two audits: the circular-dependency check (anything the cluster
needs that runs *on* the cluster), and the dead-cluster check (can every
credential needed for rebuild be reached with the cluster off?).

## Key takeaways

- The external surface is defined by a test — what breaks when it's gone —
  not by what kubectl can see.
- The LAN, DHCP reservations, power, and uplink are cluster configuration
  living in other people's devices; name the device and the owner.
- Identity, DNS, and time are the three quiet universals; an on-cluster
  IdP needs a break-glass path around itself.
- Every external dependency implies a credential and often a renewal
  date — the ledger of both is the section's real deliverable.
- Run the two audits: circular dependencies, and rebuild-with-the-cluster-
  dead reachability.
