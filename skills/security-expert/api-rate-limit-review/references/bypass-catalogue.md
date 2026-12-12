# Rate limit bypass catalogue

The catalogue behind `api-rate-limit-review`. Every entry assumes an authorised target —
a harness, a lab, or an engagement with written scope.

## What a successful bypass looks like

- The `x-rate-limit-remaining` counter resets when it should not.
- Requests succeed after the caller has already been blocked.
- A 429 becomes a 200 without the caller changing identity in any way the provider
  could have intended.

## Path variation

The simplest bypass: make the same logical request look like a different one.

```
POST /api/myprofile
POST /api/myprofile%00
POST /api/myprofile%20
POST /api/myProfile
POST /api/MyProfile
POST /api/my-profile
POST /api/myprofile/
POST /api/myprofile?test=1
```

Each variant may be routed to the same handler while landing in a different counter
bucket. A meaningless parameter that is ignored by the handler but counted by the
limiter is the clearest case — vary its value on every request and the counter never
fills.

**Fix:** normalise the path (decode, lowercase where the router is case-insensitive,
strip trailing characters and empty segments) before computing the counter key, and
ignore unknown query parameters for counting purposes.

## Origin header spoofing

Some limiters trust headers that the client sets:

```
X-Forwarded-For
X-Forwarded-Host
X-Host
X-Originating-IP
X-Remote-IP
X-Client-IP
X-Remote-Addr
```

Values worth trying: private addresses, `127.0.0.1`, and addresses belonging to the
target's own infrastructure. Sending every header at once often returns 431 Request
Header Fields Too Large; send fewer per request instead.

**Fix:** accept forwarding headers only from a trusted proxy, and take the client
address from the connection otherwise. This is the single most common rate-limit bug.

## User-Agent rotation

When the limiter includes the User-Agent in its key, cycling values from a wordlist
produces a fresh bucket each time.

**Fix:** never key a limit on a header the client controls.

## Identity rotation

When the limit is keyed on a token or account, an attacker with a registration flow
can mint new identities. Tokens that are not invalidated when a new one is issued make
this trivial — one registration yields many identities.

**Fix:** key on the account and the client address together, and require a cost for
creating identities if abuse is the concern.

## Address rotation

When the limit is keyed only on IP, distributed sources or a proxy pool defeat it.
This is the standard case for unauthenticated endpoints.

**Fix:** combine address-based limits with something that costs the attacker more —
authentication, a challenge, or a quota tied to an account.

## Lax limits

Not a bypass but the same outcome. If the limit allows 15,000 requests a minute and
the attack needs 150,000, the attacker simply slows down. Throttling the client's own
request rate is trivial.

**Fix:** judge a limit by the number of attempts it allows over the attack's useful
window, not by whether one exists.

## Detecting the control in front of the API

WAFs and CDNs usually announce themselves, which tells you where the limit is enforced
and what it keys on:

```
X-CDN: Imperva
X-CDN: akamai
X-CDN: fastly
X-Kong-Proxy-Latency: 123
Server: Zenedge
X-Original-URI
```

A 302 that forwards the caller to a CDN is another tell. Tools such as Wafw00f and
Nmap's `http-waf-detect` script identify them automatically.

Knowing the enforcement point matters for the finding: a limit enforced at the CDN
that the application can also be reached behind is not a limit at all.
