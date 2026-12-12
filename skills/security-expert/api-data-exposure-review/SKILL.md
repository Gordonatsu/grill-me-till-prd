---
name: api-data-exposure-review
description: Review API responses for excessive data exposure and information disclosure — over-broad serializers, nested objects that pull in other people, verbose errors, leaky headers, status-code and timing oracles. Use for response shape, serializer or DTO audits, error handling, "why is this endpoint returning so much", "does this leak other users".
---

# API Data Exposure Review

An API that returns more than the caller needs hands the caller everything the security controls were protecting. No bypass is involved: the data leaves through the front door, because the provider assumed the consumer would filter it.

Review two things separately — what the response *contains* and what the response *reveals* about things it does not contain.

## 1. Inventory what each endpoint returns

For every response the API produces, write down the fields and where each comes from:

- The serialised entity itself — is it the whole record, or a projected subset?
- Related objects — does a user response include the account that created it, the administrator, the sales representative, the parent organisation?
- Security-relevant fields — privilege level, MFA state, internal identifiers, balances, timestamps of last login, password-hash-adjacent metadata.
- Fields that exist only for the backend — soft-delete flags, internal notes, audit columns.

From source this is the serializer, the DTO, the GraphQL resolver or the ORM projection. `select *` and eager-loading a whole object graph are the usual causes.

## 2. Apply the usefulness test

Not every extra byte is a finding. Ask what an attacker gains from each excess field:

- A username plus a last-login timestamp is excess and nearly useless.
- A username plus full name, email and date of birth is a finding.
- An administrator's email, username and whether they have MFA enabled is a serious finding — it selects a target.

Excess data on one endpoint and method usually means the same mistake exists on others. Check the siblings before reporting one instance.

## 3. Check for data about other people

The sharpest version of the bug: a request for one record returns other records' data, or a field belonging to someone else.

- List endpoints that filter client-side rather than server-side.
- Search endpoints that return the full record when only an identifier was needed.
- Nested objects that carry another principal's details into a response the caller is entitled to see.
- Aggregates and counts that reveal the existence of records the caller cannot read.

## 4. Read the errors as carefully as the successes

Error responses are part of the attack surface:

- **User enumeration** — does "no such user" differ from "wrong password", in message, status code, length or timing? Any difference is an oracle.
- **Verbose failures** — stack traces, SQL syntax errors, framework and version banners, file paths, internal hostnames.
- **Existence oracles** — a 404 for a nonexistent resource and a 401 or 405 for an existing one lets an attacker enumerate accounts, IDs and phone numbers by status code alone.
- **Timing and length** — a response that takes twenty times as long, or is a few bytes larger, reveals that a record exists. A middleware response-time header makes this trivial.

## 5. Check the headers

- `X-Powered-By`, `Server` and similar banners advertising the backend and its version.
- Security headers that are present but disabled, such as `X-XSS-Protection: 0`.
- Debug, tracing or metrics headers that expose internals.
- Anything that varies with the caller's identity in a way that reveals state.

## 6. Check what the documentation gives away

API documentation is self-service by design, which makes it a disclosure channel:

- Administrative endpoints, their parameters and the method for obtaining them.
- Version history and changelogs explaining why an old version was retired — and therefore what was wrong with it.
- Examples containing real identifiers, keys or internal hostnames.
- Statements about what a consumer "should not" do, which map directly onto what an attacker will try.

## 7. What the fix looks like

- Explicit response allowlists per endpoint and role, not "return the object and let the client filter".
- Separate response shapes for privileged and unprivileged callers.
- Uniform error bodies and status codes for "does not exist" and "not yours", with constant-ish timing.
- Strip identifying headers; keep debug output out of anything reachable.
- Pagination and result-size limits on every list endpoint.
- Documentation reviewed for admin surface and real identifiers before publication.

## Output

For each finding: the endpoint, the field or signal that leaks, who can obtain it and what they learn, the follow-on attack it enables, severity, and the minimal fix.

State which endpoints you examined and which you could not. A response shape you did not read is not a clean result.
