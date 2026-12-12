---
name: api-business-logic-review
description: Review an API for business logic flaws — trust assumptions, documentation that tells an attacker what to try, client-supplied flags the server believes, limits and state machines that can be abused. Use for checkout, pricing, quotas, approvals, uploads, partner integrations, "the client would never do that", "can this flow be skipped".
---

# API Business Logic Review

A business logic flaw is a feature used the way it was never meant to be used. Nothing is injected, nothing is bypassed, and no control fails — the application does exactly what it was built to do, for someone it did not expect.

These flaws come from one assumption: that the consumer will follow the rules. Review the rules, then ask what happens when they are not followed.

## 1. Find the trust statements

Documentation, code comments and error messages that say what a consumer should not do are a list of test cases:

- "Only use feature X to perform function Y."
- "Do not do X with endpoint Y."
- "Only admins should perform request X."
- "This endpoint is for internal use only."
- "The client is responsible for validating Z."

Each one is a claim that a technical control exists somewhere. Find the control, or record that the only control is a sentence.

## 2. Check the flags the server takes from the client

Any value the client sends and the server believes is a candidate:

- `MFA=false`, `skipVerification`, `trusted`, `verified`, `approved`
- Price, discount, quantity, currency, tax, shipping
- Role, permission, tenant, organisation
- Status values and state transitions — `status=approved` on an item the caller owns
- Counts, limits and quotas the caller can raise

The question for each: is this value derived on the server, or accepted from the request? A price sent by the client and used as charged is a finding regardless of how the UI behaves.

## 3. Check the feature's own limits

- File size, file count, file type — and whether an unvalidated size becomes a denial-of-service primitive
- Quantity, negative amounts, zero amounts, rounding and currency conversion
- Repeat actions — can a one-time action be performed twice? Is anything idempotent that should be?
- Rate and volume — can a legitimate operation be repeated until it becomes an attack?

## 4. Check the state machine

- Can a step be skipped? Does the endpoint check the current state, or only the request?
- Can steps be reordered — pay before the cart exists, approve before review?
- Can an action be replayed to reach a state twice?
- Can a user act on their own request where a second party is required?

## 5. Check the browser-only assumptions

Anything enforced solely in the frontend is not enforced:

- Validation that exists only in client code
- Buttons that are hidden rather than blocked
- Requests the UI never sends but the API happily accepts
- Flows that assume the caller arrived through a particular page

## 6. Check partner and integration trust

The most expensive version of this flaw: an API trusted to a partner who exposes it to their own users.

- Does a partner-facing API assume the partner will not surface it? The partner's users then call it directly.
- Does a webhook consumer verify the sender, or trust the payload?
- Does the API trust a third party's authentication assertion without checking the audience or issuer?
- Does an integration carry the partner's privilege into the end user's request?

## 7. From source, look for the shape of the bug

- Values read from the request that should be derived server-side — amounts, roles, statuses, ownership
- Comments recording an assumption ("the client validates this", "only called by admin UI")
- Validation present in the frontend and absent in the handler
- Endpoints that check authentication but never check who owns the record — the sibling of authorization review
- Business rules encoded in a UI layer, a config flag or a cron job rather than in the request path

## 8. What the fix looks like

- Derive every privileged or monetary value on the server.
- Enforce each documented restriction in code, or remove the claim from the documentation.
- Explicit state machines with server-side transition checks.
- Limits enforced at the API, not at the UI.
- Integration contracts backed by technical controls — scoped credentials, signed webhooks, audience checks — rather than by trust.

## Output

For each finding: the feature and the rule it breaks, the sequence of requests that abuses it, what the attacker gains, why no existing control stops it, severity, and the minimal fix.

State which flows you traced end to end and which you only read. A flow you did not exercise is not a clean result.
