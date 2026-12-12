---
name: api-security-misconfiguration
description: Review the supporting configuration an API runs on — response headers, transport encryption, default accounts, accepted HTTP methods, debug and development leftovers, upload handling, cross-origin policy. Use for deployment hardening, environment parity, "is this API configured safely", "what is exposed besides the endpoints".
---

# API Security Misconfiguration Review

Misconfiguration is the set of mistakes made around the API rather than in it: the headers it sends, the transport it accepts, the accounts it ships with, the methods it answers, the debug mode left on. Each one is individually small and collectively the most common way an API is compromised.

Review the environment the API actually runs in. A configuration that is correct in staging and wrong in production is a production finding.

## 1. Inventory where the API is served from

Before judging any setting, list what exists:

- Hosts, base paths and versions that respond
- Environments reachable from outside — production, staging, UAT, demo, developer sandboxes
- Gateways, proxies, CDNs and WAFs in front of the API
- Administrative consoles, documentation sites and status pages that sit beside it

An environment you did not know existed is usually the finding.

## 2. Check the response headers

- Identifying banners — `Server`, `X-Powered-By`, framework and version headers that advertise exactly what to look up an exploit for.
- Security headers that are present but disabled, such as `X-XSS-Protection: 0`.
- Debug, tracing and metrics headers that expose internals or act as a side channel.
- Headers that vary with caller state in a way that reveals whether a resource exists.

Read `references/misconfiguration-catalogue.md` for the catalogue.

## 3. Check the transport

- TLS on every endpoint that carries anything sensitive, including internal and partner APIs. "It is only internal" is not a control.
- Can a caller reach the API over plain HTTP at all? Does HTTP redirect, or does it serve?
- Are tokens, keys or personal data ever sent in cleartext, in a URL, or to a consumer that then makes its own unencrypted call?
- Are certificates valid, and is anything pinned or terminated in a way that changes the trust boundary?

## 4. Check defaults

- Default accounts and credentials on the API, its gateway, its database and its admin console.
- Framework default pages, sample applications and example endpoints that ship enabled.
- Default error pages that identify the stack.

Default credentials are a known-value attack: no discovery is needed.

## 5. Check which methods each route accepts

- Does each route answer only the methods it should? An endpoint that accepts `PUT` or `DELETE` it never intended is an authorization and data-integrity problem waiting to happen.
- Are methods used as an access-control mechanism anywhere? If a route is protected for `POST` but not for `PUT`, the protection is decoration.
- Does `OPTIONS` reveal the full method set?

## 6. Check for debug and development leftovers

- Debug mode enabled, with stack traces, settings dumps or interactive consoles reachable.
- Development and pre-release paths still routed — `/alpha`, `/beta`, `/test`, `/uat`, `/demo`, `/dev`, `/internal`.
- Old versions still answering — `/v1` next to `/v3` — especially when the changelog says why the old one was retired.
- Test fixtures, seed endpoints, mock services and health endpoints that return more than a status.

Pre-production APIs are less secure by nature, and they usually share a database.

## 7. Check upload handling

- Is the file type validated by content, or by the extension or the client-supplied MIME type?
- Are size and count limits enforced?
- Where does the file land — inside a directory the web server serves, or outside it?
- Can an uploaded file be executed, directly or after processing?
- Is the file name sanitised, or does it reach a path or a shell?

## 8. Check the cross-origin policy

- Is `Access-Control-Allow-Origin` a wildcard, or does it reflect whatever origin the caller sends?
- Are credentials allowed alongside a permissive origin?
- Are internal or partner origins trusted that no longer need to be?

## 9. What the fix looks like

- Strip identifying headers; set the security headers the API actually needs.
- TLS everywhere, HTTP redirected, no exceptions for "internal" traffic.
- No default accounts; a deployment check that fails when one exists.
- An explicit method allowlist per route.
- Debug off outside development; pre-production paths and retired versions removed, not hidden.
- Uploads validated by content, stored outside the served directory, never executed.
- A specific origin allowlist, with credentials only where they are needed.

## Output

For each finding: the component and setting, what it exposes or enables, the concrete consequence, whether it is environment-specific, severity, and the minimal fix.

State which environments and components you examined. A configuration you checked in staging says nothing about production.
