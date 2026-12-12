---
name: api-authentication-review
description: Review API authentication and token handling — token entropy and predictability, JWT none / algorithm-switch / secret-crack attacks, password spraying, reset-code and MFA brute force. Use for API login, token issuance, JWT verification, password reset or MFA endpoints, "is this token forgeable", "can this login be brute-forced".
---

# API Authentication Review

REST APIs are stateless, so the token *is* the identity. Every request carries it, and anything that can mint, steal or forge one becomes the user. Review the whole lifecycle — issuance, the token itself, verification, and the endpoints that hand tokens out — not just the login handler.

Most of this can be done from source: token generation, verification configuration and reset flows are all readable. Entropy and brute-force behaviour need either a live target or a test harness; say which you had.

## 1. Write down the token lifecycle

State it before reviewing it:

- How is identity proven — password, API key, OAuth grant, HMAC signature, or nothing?
- What token comes back — opaque string, JWT, signed cookie, long-lived API key?
- Where does it travel — header, cookie, query string, body?
- What verifies it, and what does verification actually check?
- How does it expire, refresh and get revoked?

A token in a URL is a finding on its own: query strings end up in access logs, referrer headers and browser history.

## 2. Check the token's entropy before anything else

A token that can be predicted can be forged. Collect a sample — a hundred or more — and look at it position by position:

- Which character positions never change? A static prefix or suffix collapses the search space.
- Which positions use a small character set — only lowercase, only digits, only `a`–`d`?
- Does the token encode anything readable — a user ID, a timestamp, a sequence?
- Is the generator seeded from something guessable, or is it a counter?

Predictable IDs are not a vulnerability on their own; the vulnerability is that the API accepts them as proof of identity.

Read `references/token-and-jwt-attacks.md` for the analysis procedure and the token attack catalogue.

## 3. If it is a JWT, review verification, not the payload

Decoding a JWT tells you nothing about whether the server checks it. For every JWT verifier, answer:

- Is there an explicit algorithm allowlist, or does the library accept whatever `alg` says?
- Is `none` rejected — including the variants (`None`, `nOnE`, empty signature with the trailing period kept)?
- If the design is asymmetric (RS256/ES256), can the algorithm be switched to a symmetric one and the public key used as the HMAC secret?
- Is the signature verified at all, or is the payload merely decoded and trusted?
- Is the signing secret strong, or a word from a dictionary? A weak secret is cracked offline, with no requests to the target.
- Are `exp`, `nbf` and `iat` present and enforced, with a sane clock-skew allowance?
- Are header fields that select key material (`kid`, `jku`, `x5u`) attacker-controlled?
- Do authorization decisions come from claims the client could influence, or are they re-read server-side?

An API that accepts any well-formed JWT is a common and total failure: registration is all an attacker needs.

## 4. Check every endpoint that mints a token

Registration, login, password reset, MFA verification, refresh and API-key issuance are all token factories. For each:

- **Reset and MFA codes** — how many characters, what alphabet, how long they live, how many attempts are allowed, are they single-use? A six-digit code with no attempt limit is one million requests; a four-digit code is ten thousand.
- **Password guessing** — is there a per-account limit, a per-IP or per-token limit, or nothing? Spraying one password across many accounts slips past per-account lockouts.
- **Lockout versus throttling** — hard lockout is a denial-of-service surface against your own users; throttling with protective monitoring is usually the better default.
- **Base64 basic auth** — a base64-encoded `user:password` header is still a password, and it belongs in the same brute-force analysis.
- **Refresh** — does refreshing rotate the token, and does the old one die?

## 5. Check what the token is allowed to do

- Are roles, scopes or tenant IDs carried in the token, or resolved server-side per request?
- Can one token be used against a different application or audience? Reuse is what makes cross-protocol confusion work.
- How long does a token live, and does an admin token live longer than it should?
- Is there a revocation path that actually invalidates issued tokens, and does it cover API keys as well as session tokens?

## 6. Check transport and storage

- TLS on every endpoint that accepts or returns a token, including internal and partner APIs.
- Tokens never in URLs, never in error bodies, never logged at debug level.
- No hardcoded keys or admin tokens in source, config, client bundles or mobile binaries.
- Client-side storage that any script on the page can read is a weaker choice than an HttpOnly cookie — weigh it against CSRF exposure rather than assuming one is always right.

## 7. Check the failure responses

- Does "no such user" differ from "wrong password"? Any difference is a user-enumeration oracle.
- Do failures return a different status code, length or timing for existing versus nonexistent accounts?
- Do error bodies leak stack traces, framework versions or the token itself?

## Output

For each finding: the token type and the lifecycle stage, the concrete request sequence that exploits it, the assumption it breaks, severity, and the minimal fix.

State which checks you ran against a live target and which you inferred from source, and name the evidence that would settle the rest. Do not report "authentication is sound" on the basis of reading the happy path.
