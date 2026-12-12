# Misconfiguration catalogue

The catalogue behind `api-security-misconfiguration`. Each entry names what to look
for and what it costs.

## Response headers

| Header | Problem |
|---|---|
| `Server` | Advertises the web server and often its version |
| `X-Powered-By` | Advertises the framework and version |
| `X-AspNet-Version`, `X-Runtime`, framework equivalents | Same, more specific |
| `X-XSS-Protection: 0` | A protection present but disabled |
| `X-Response-Time`, timing middleware | Can act as an existence oracle |
| `X-Original-URI`, `X-Forwarded-*` echoed back | Reveals routing and proxy topology |
| Debug or tracing headers | Internal state in a response |

Removing a banner is not a fix for an unpatched component — it only removes the
advertisement. Patch the component.

## Transport

- Plain HTTP reachable, with or without a redirect.
- Tokens or keys in a URL path or query string — visible to logs, referrers and
  history even over TLS.
- An internal service calling an external API over HTTP.
- A consumer that fetches from the API over HTTPS and then calls a third party in
  cleartext.
- Certificate expiry, hostname mismatch, or a trust chain the client is told to skip.

## Default accounts and pages

- Framework and gateway default credentials.
- Database accounts with default passwords reachable from the application host.
- Sample applications, example endpoints and default landing pages.
- Admin consoles reachable from the internet with a default login.

## HTTP methods

For every route, the questions are:

- Which methods does the framework register?
- Which methods does the handler actually implement?
- Does an unimplemented method return 405, or fall through to a default handler?
- Is authorization checked per method, or once per route?
- Does `OPTIONS` disclose the full set?

A route that answers a method it never intended is an invitation to try it with
another user's token.

## Debug and development leftovers

- Debug mode with stack traces, settings dumps or an interactive console.
- Paths: `/alpha`, `/beta`, `/test`, `/uat`, `/demo`, `/dev`, `/internal`, `/debug`,
  `/metrics`, `/actuator`, `/swagger`, `/graphql`, `/graphiql`.
- Retired versions still routed: `/v1` beside `/v3`.
- Health and status endpoints returning versions, hostnames or dependency detail.
- Seed, fixture and mock endpoints.

Check whether the pre-production environment shares a database, a queue or a secret
with production. If it does, its weaknesses are production weaknesses.

## Uploads

| Check | What goes wrong |
|---|---|
| Type validated by content | Extension or client MIME type is trivially forged |
| Size and count limits | Storage exhaustion, or a denial-of-service primitive |
| Stored outside the served directory | An uploaded script becomes a shell |
| Never executed | A processed file is still a risk if it is parsed by a vulnerable handler |
| File name sanitised | Traversal, overwrite, or a name that reaches a shell |
| Processed in a sandbox | Parser bugs in image, document and archive handling |

## Cross-origin policy

- `Access-Control-Allow-Origin: *` on anything that returns non-public data.
- An origin reflected from the request without validation.
- `Access-Control-Allow-Credentials: true` combined with either of the above.
- A stale allowlist still containing retired partner or staging origins.
- `Access-Control-Allow-Headers` wide enough to carry authentication headers from
  anywhere.

## Environment parity

- Production settings applied from a template that also runs in development.
- Secrets shared between environments.
- Debug flags controlled by an environment variable that defaults to on.
- A staging API reachable from the internet with production data.
