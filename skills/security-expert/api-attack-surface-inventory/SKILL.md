---
name: api-attack-surface-inventory
description: Enumerate an API's real attack surface — routes from source, published documentation and specifications, discoverable hosts and versions, retired and pre-production endpoints, exposed secrets. Use for shadow API discovery, version and asset management, "what do we actually expose", "are old endpoints still live".
---

# API Attack Surface Inventory

You cannot review what you have not enumerated, and the gap between what a team believes it exposes and what it actually exposes is where breaches start. The deliverable of this skill is a list, not a verdict.

Work from source when you have it — that is the reliable path. Use discovery techniques when you are auditing a deployed system you are authorised to test, or when you need to know what an outsider can learn about your own API.

## 1. Enumerate from source

- Every route the framework registers, including ones added by middleware, plugins or auto-generated controllers.
- The middleware chain per route — which routes have no authentication, no authorisation, no rate limit.
- Version prefixes and aliases — `/v1` beside `/v3`, and any route that maps several versions to one handler.
- Development, debug, internal, health, metrics and admin routes.
- Routes registered by one service but reachable through another.
- What the client bundles and mobile apps actually call — the client is evidence of endpoints the server still serves.

## 2. Compare the implementation against the specification

Drift runs both ways, and both directions are findings:

- **Implemented but undocumented** — an endpoint nobody knows to review, often added for one consumer and never removed.
- **Documented but unimplemented** — usually harmless, but it tells you the documentation is stale, which means the documented security model is stale too.
- **Documented differently from the implementation** — different parameters, different auth requirement, different response shape.

Treat the specification as a claim to be checked, not as the inventory.

## 3. Enumerate what is discoverable without touching the API

For your own API, ask what an outsider can learn:

- Published documentation, changelogs and version histories
- Public API directories and developer portals
- Search engines indexing documentation, keys, directory listings and user endpoints
- Public repositories, SDKs, sample code and issue trackers
- Mobile applications and their bundled configuration
- DNS records and hostnames that suggest environments — `api`, `api-dev`, `staging`, `internal`, `partner`

A changelog that explains why a version was retired also explains what to look for in the version that is still running.

## 4. Enumerate by interacting

Only against a system you are authorised to test. The process narrows as it goes:

- Detect hosts, ports and services to find where HTTP is served.
- Use the application as intended from three perspectives — guest, authenticated user, administrator — and note what each can reach.
- Discover endpoints from documentation, specifications, the browser's network panel, crawling, and API-aware URI brute forcing.
- Reverse engineer requests from captured client traffic when there is no specification.

Read `references/recon-phases-and-tools.md` for the phases and the tooling.

## 5. Check asset management

- Retired versions still answering — old versions are unpatched by definition.
- Pre-production paths still routed — `/alpha`, `/beta`, `/test`, `/uat`, `/demo`, `/dev`.
- Endpoints the documentation says were removed but the router still serves.
- APIs owned by another team, a subsidiary or a partner, reachable on the same domain and outside your review.
- Environments that share a database, a queue or a secret with production.

## 6. Check for exposed secrets

- Keys, tokens and credentials in repositories, including history.
- Client bundles and mobile binaries.
- Configuration files, CI logs and container images.
- Documentation examples containing real identifiers.

A publicly exposed API key on a stateless API is the equivalent of a username and password.

## 7. Build the inventory

One row per endpoint group:

| Host | Base path | Version | Auth required | Methods | Owner | Status | Notes |
|---|---|---|---|---|---|---|---|

Status is live, retired, pre-production or undocumented. Anything not marked live with a known owner is a finding on its own.

## 8. What the fix looks like

- Decommission retired versions and pre-production paths rather than leaving them routed.
- Generate the inventory from the router in CI, and fail when a route has no owner or no auth decision.
- Keep the specification generated from, or verified against, the implementation.
- Secret scanning in the pipeline and in history.
- Separate environments with separate credentials and separate data.

## Output

Deliver the inventory, then the findings: what is exposed that should not be, what is undocumented, what is unpatched or unowned, and what an outsider can discover.

State how the inventory was built — source, specification, discovery, or a combination — and what it cannot see.
