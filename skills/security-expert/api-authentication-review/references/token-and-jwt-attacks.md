# Token and JWT attacks

The attack catalogue behind `api-authentication-review`. Each entry names what the
attacker does, what it needs, and what the fix is.

## Token entropy analysis

Applies to any opaque token, API key or reset code.

1. Collect a sample. A hundred tokens gives a usable picture; thousands is better for
   character-level conclusions.
2. Align the sample. Tokens of differing length usually share a fixed structure —
   split on the separators and compare part by part.
3. Mark static positions. Anything identical across the whole sample is not random.
4. Mark narrow positions. A position that only ever holds `a`–`d`, or only digits,
   costs a fraction of the search space.
5. Look for encoded content. Base64, hex, timestamps and sequential IDs are all
   readable with a decoder.
6. Estimate the real search space from what is left. If it is small enough to send,
   the token is forgeable.

Tooling, when a live target or harness is available: Burp Suite Sequencer does
bit-level and character-level analysis on a manual load or a live capture, and
reports effective entropy; Wfuzz or Intruder then brute-forces only the variable
positions.

## Predictable token brute force

Once the variable positions are known:

- Minimise the variables. Brute-force three characters, not thirty.
- Use a cluster-bomb attack when each position has its own character set.
- Watch for a token that is not invalidated when a new one is issued — an API that
  never retires tokens gives an attacker a growing set of valid identities.

**Fix:** generate tokens from a cryptographically secure random source with at
least 128 bits of entropy, never from a counter, timestamp or user ID.

## JWT structure

Three base64url parts separated by periods: header, payload, signature. Header and
payload normally start with `ey`. The header names the algorithm (`alg`) and type;
the payload carries claims such as `sub`, `iat`, `exp`, `nbf` and whatever the
provider put there; the signature is the algorithm applied to the encoded header and
payload with a secret or private key.

Decode before judging. Useful claims to read: identity, privilege level, issuer,
audience, issued-at and expiry. A payload carrying a password or an admin flag is a
finding in itself.

## The none attack

A JWT whose header says `"alg": "none"` is unsigned. If the verifier honours that,
the payload can be edited freely — change the username to `admin`, drop the
signature entirely, keep the trailing period — and the token is accepted.

Variants worth testing: `none`, `None`, `nOnE`, and an empty signature with the
final period left in place.

**Fix:** an explicit server-side allowlist of accepted algorithms. Never read the
algorithm from the token.

## The algorithm switch (key confusion)

The realistic version of the none attack. The provider signs with RS256, an
asymmetric scheme where signing needs the private key and verification needs the
public one. If the verifier does not pin the algorithm, the attacker switches the
header to HS256 — symmetric — and signs the token with the *public* key, which is
often published. The verifier then uses that same public key as the HMAC secret and
the signature checks out.

The same shape of bug appears wherever key material is selected from attacker-
controlled input: `kid` pointing at a path, `jku` or `x5u` pointing at a URL the
attacker hosts.

**Fix:** pin the algorithm per key, resolve key material from server-side
configuration only, and never accept a key location supplied by the token.

## The crack attack

A symmetric secret (HS256/HS512) that is a word, a short string or a default is
recovered offline: hash candidate secrets and compare against the signature. No
requests reach the target, so rate limits do not help. Dictionary attacks against
common password lists finish in seconds; a dedicated cracker handles larger spaces.

**Fix:** a randomly generated secret of at least 256 bits, stored outside the code,
rotated on a schedule, and never shared between environments.

## Claim abuse

Even a correctly signed token can be misused:

- **`exp` ignored** — a token issued years ago still works.
- **`aud` / `iss` ignored** — a token minted for one service is accepted by another.
- **Privilege in the payload** — a role claim the client can influence through some
  other endpoint, or one that is never re-checked against the database.
- **Long-lived tokens with no revocation** — a stolen token stays valid until it
  expires, and expiry may be months away.

**Fix:** validate `exp`, `nbf`, `iss` and `aud` on every request; keep privilege
decisions server-side; keep access tokens short-lived and pair them with a revocable
refresh token.

## Password and code guessing

| Attack | What it needs | What stops it |
|---|---|---|
| Brute force | No per-account limit | Attempt limits, throttling, strong passwords |
| Credential stuffing | Reused passwords, no rate limit | Rate limits, MFA, breach-list checks |
| Password spraying | Per-account lockout but no per-IP or global limit | Limits keyed on IP and token as well as account |
| Reset-code guessing | Short code, no attempt limit, long expiry | High-entropy codes, short expiry, single use, attempt limits |
| MFA code guessing | Six digits, unlimited attempts | Same as reset codes, plus binding the code to the session |

Throttling beats hard lockout in most cases: lockout lets an attacker deny service to
a known user by guessing wrong on purpose. Penalise repeated guesses, and do not
punish a client for resubmitting the same wrong password.

## Where tokens leak

- Query strings and URL paths (logs, referrers, history).
- Verbose error responses and debug pages.
- Client bundles, mobile binaries, public repositories and CI logs.
- Tokens that are never invalidated after a new one is issued.
- Shared caches and CDNs caching an authenticated response.
