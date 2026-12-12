# The payment implementation check

The catalogue behind `ledger-integrity-design` for the point where money actually moves.
The design invariants in the main file do not survive contact with a checkout flow on
their own: the common losses are a price taken from the request, a retried charge that
became two charges, and a webhook credited to the ledger without its signature verified.

Walk each section against every endpoint or job that creates, authorises, captures,
refunds, disputes or settles value.

## 1. Compute money on the server

- The request carries identifiers only: line item id, quantity, coupon code, plan id. Price,
  currency, discount, tax, shipping and total are computed, never accepted.
- Recompute at the moment of charge, not at the moment the cart was rendered. A stale catalog
  read is an arbitrage window.
- Coupons and promos: eligibility, expiry, minimum spend, usage limits per account and in
  total, stacking rules, and whether the discount is in the same currency as the charge.
- Two code paths that both total an order — one for display, one for charging — is one bypass.
  Diff them, or delete one.
- Bounds: negative quantity, negative price, zero, absurd values, integer overflow, totals
  below the processor's minimum, and totals above the account's allowed maximum.
- Subscriptions: proration across period boundaries, mid-cycle plan changes, seat counts,
  grace and dunning periods, and what a failed renewal does to entitlement.
- Refunds: cannot exceed the captured amount, cumulative across partial refunds, back to the
  original instrument, and above some limit they need a second approver — that boundary
  belongs to `dual-control-design`.

## 2. Represent money correctly

- Integer minor units or an exact decimal type. Never a float; a binary float cannot hold
  0.10 and will not agree with itself across a sum.
- Every amount travels with its currency. An amount without a currency is a latent bug that
  only surfaces when the second market opens.
- Fix the rounding policy and apply it identically on both sides of a split: round per line
  then sum, or sum then round — pick one, and make the parts total the original by assigning
  the remainder deterministically.
- Zero-decimal and three-decimal currencies exist. A 100x error in one market is the classic
  outcome of assuming two.
- Conversion: which rate, from whom, timestamped when, who bears the spread, and whether the
  customer's bank does dynamic conversion instead of you.
- Write amounts as immutable rows in a journal. A mutable balance column is the failure the
  invariant in section 1 of the main file exists to prevent.

## 3. Idempotency

- Every POST that creates value accepts a caller-supplied idempotency key.
- The first request stores key → response with a TTL. A replay returns the stored original —
  same status, same body — and does not re-execute.
- Concurrent requests with the same key must block or fail loudly. Two threads both finding
  no record and both proceeding is the double charge.
- Scope the key to the account or tenant, so one caller cannot pre-occupy or poison another's
  key.
- Ask what happens when the processor succeeded and your response was lost. The retry must not
  create a second payment, and the orphan must be findable — see section 6.
- Webhook delivery is at-least-once. Deduplicate on the event id, not on a hash of the payload.
- Batch jobs, cron payouts and manual retries need the same property at the destination, not
  just locally: re-running the job must be a no-op, or the batch carries a settlement id the
  processor recognises.

## 4. Webhooks from the processor

- Verify the signature over the **raw request bytes**, before parsing and re-serialising the
  body. Re-encoding changes key order, whitespace and unicode escapes, and a verification
  that passes only because you normalised the same way the library did proves nothing.
- Constant-time comparison, and a timestamp in the signed content with a tolerance window, so
  a captured valid event cannot be replayed next week.
- Treat the payload as a notification, not a fact: re-fetch the object by id from the
  processor's API before moving money.
- Make every transition idempotent and order-tolerant. Events arrive late, duplicated and out
  of sequence; a capture event before its authorisation event must not corrupt state.
- Respond with the status that stops or keeps the retry deliberately, and know the backoff.
- Never credit an amount that arrived in the payload.
- The test worth running: capture one valid event, resend it an hour later against the local
  harness, and confirm nothing changes in the ledger.

## 5. The state machine

- Enumerate the states — created, authorised, captured, partially captured, settled, refunded,
  partially refunded, disputed, charged back, expired — and the legal transitions between them.
- Test the illegal ones deliberately: capture after expiry, second capture of a single-use
  authorisation, capture beyond the authorised amount, void after capture, refund after a
  dispute was won, chargeback against an uncaptured auth.
- Where authentication outcomes (3DS/SCA) can be ignored by a caller-controlled flag, or where
  a failed challenge still lets the charge through.
- Transitions must be conditional updates in the data layer — `where status = 'authorised'` —
  not read-modify-write in application code. The race is the same failure class
  `distributed-failure-review` covers.

## 6. Reconciliation

- Match the settlement file against your ledger by processor transaction id, every day.
- Three outcome buckets, each with a named owner and a queue depth: matched, processor-only
  (money you never recorded), you-only (recorded but never settled).
- Orphan charges, uncaptured authorisations, fees and their accounting treatment, dispute and
  refund fees, currency differences between authorisation and settlement.
- A reconciliation that only runs when someone remembers will not run. Ask what alerts on a
  non-empty bucket.

## 7. Card data and compliance scope

- The primary account number should never touch your servers, your logs, your analytics or
  your error trackers. Fields, redirect or client SDK to the processor; keep only the token
  and the last four.
- Verification codes are never stored, even encrypted.
- Storing card numbers moves you into a different compliance regime and a different assessment
  — that is an accountant-and-assessor conversation, not a code change.
- Third-party scripts on a checkout page can exfiltrate card data from the DOM. Script
  inventory, a content security policy and subresource integrity are payment controls, not
  merely browser hygiene.
- Webhook payloads, receipts and confirmation emails carry PII into every system that copies
  them. `privacy-and-data-protection` covers the retention consequence.

## 8. Money-shaped abuse

These are business-logic findings with a financial tail: promo and referral farming across
accounts, gift-card and credit issuance loops, minimum-charge and threshold dodging by
splitting a purchase, currency arbitrage against your rounding, price scraping followed by
orders on a stale catalog, chargeback farming against a weak evidence pipeline.

Each needs a rule in the server, a bound on the amount, and a rate limit — see
`api-business-logic-review` and `api-rate-limit-review` for the request-level procedure.

## 9. Verdicts to record

Per flow, one line each:

| Check | Verdict to record |
|---|---|
| Amount source | server-computed, or which field arrives from the client |
| Money representation | minor units / exact decimal, currency carried, rounding policy |
| Idempotency | key accepted, scoped, stored with response, concurrent case handled |
| Webhook | signature over raw bytes, timestamp tolerance, re-fetch before crediting |
| State machine | transitions enumerated, conditional update in the data layer |
| Reconciliation | runs automatically, three buckets, named owner, alerting |
| Card scope | PAN path, storage, logs, third-party scripts on the payment page |
| Refund limits | cumulative cap, original instrument, approval boundary |

"Checked and sound" requires an observation, not the presence of a library. A payment SDK
that handles retries does not make your ledger idempotent.
