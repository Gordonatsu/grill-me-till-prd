---
name: api-rate-limit-review
description: Review API rate limiting and its bypasses — where limits are enforced, what identifies a caller, lax limits, path and header bypasses, and which endpoints are protected. Use for throttling, quota and abuse controls, login and reset protection, "can this be brute-forced", "does the rate limit actually work".
---

# API Rate Limit Review

Rate limiting protects three things at once: availability, cost and the brute-force surface. An API without it can be exhausted, billed into a corner, or used to guess passwords at whatever speed the attacker chooses.

The control only works if requests can be attributed to a caller. That single dependency is where most implementations fail.

## 1. Find the limit and where it is enforced

- Is a limit documented — requests per window, per tier, per endpoint?
- Which layer enforces it: the web server, an API gateway, a CDN or WAF, or application code?
- Is enforcement applied before or after authentication? A limit that runs after the expensive work has already been done is not protecting the cost.
- Do limits fail open when the counter store is unavailable?

Read the enforcement point in source. A limit in a gateway that the application can be reached without is not a limit.

## 2. Check what identifies the caller

Attribution is the load-bearing part:

- IP address, authorisation token, API key, session, tenant, or a combination?
- Is the key normalised? An IP taken from a client-supplied forwarding header is not an IP.
- Does the counter key include the path in a way that lets variants of the same path start fresh counters?
- Is the limit per identity, per route, or global? A global limit means one noisy tenant degrades everyone.

A limit keyed on a single dimension is usually bypassable. An unauthenticated endpoint keyed only on IP is bypassable by anyone with more addresses.

## 3. Check the signals a caller receives

- Are `x-rate-limit`, `x-rate-limit-remaining` and `Retry-After` returned?
- Does exceeding the limit produce a 429, or a generic error?
- Is anything enforced at all? A limit that records counts and never acts is a metric, not a control.

## 4. Check whether the limit is meaningful

A limit of 15,000 requests per minute does not stop a 150,000-candidate brute force; it only sets the pace. Work out the real protection:

- How many attempts does the limit allow over the attack's useful window?
- Which endpoints have no limit at all — login, password reset, MFA verification, search, export, anything expensive?
- Does the limit apply per account as well as per client, so spraying one password across many accounts is caught?
- Is there a consequence for persistent abuse, or does the counter simply reset?

## 5. Check the bypasses

The common bypasses are cheap to test and cheap to fix:

- Path variation — case changes, trailing characters, encoded characters, meaningless query parameters that restart the counter
- Client-supplied origin headers — `X-Forwarded-For` and its relatives
- Rotating User-Agent values
- Rotating tokens or accounts when the limit is keyed on identity
- Rotating source addresses when the limit is keyed on IP

Read `references/bypass-catalogue.md` for the catalogue and for what a successful bypass looks like.

## 6. Check fairness, not just abuse

- Does one tenant's traffic consume everyone else's quota?
- Are expensive operations — large exports, report generation, unbounded searches — limited by cost rather than by request count?
- Do list endpoints cap page size, or can a caller request everything in one response?

## 7. What the fix looks like

- Key limits on the authenticated principal where one exists, and on a trusted client address otherwise — never on a header the client sets.
- Normalise the path before counting, so variants share a bucket.
- Per-endpoint limits on authentication, reset and MFA endpoints, tighter than the general limit.
- Cost-based limits for expensive operations, and hard caps on page size and result count.
- Fail closed when the counter store is unavailable, with a documented degraded mode.
- Return 429 with `Retry-After`, and log repeated violations so abuse is visible.

## Output

For each finding: the endpoint, the limit that applies and where it is enforced, the attribution key, the concrete bypass or volume that defeats it, what the attacker achieves, severity, and the minimal fix.

State which endpoints you checked for limits and which you did not. An endpoint you did not examine is not a clean result.
