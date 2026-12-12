# SSRF and unsafe deserialisation

The catalogue behind `api-injection-review` for the two sinks the payload families miss:
the request the server makes on the caller's behalf, and the object a parser builds from
a body before any validation runs. Active testing needs an authorised target — a test
harness, a local lab, or an engagement with written scope.

## Server-side request forgery

The endpoint takes a URL, host or path from the request and fetches it. The caller then
reaches whatever the server can reach, from inside the network, with the server's
identity.

| Feature that needs it | What the caller sends |
|---|---|
| Import from URL, file fetch | an internal host |
| Webhook or callback registration | an internal host, then your own listener to confirm |
| Thumbnail, preview, PDF render | `file:///etc/passwd` |
| Link unfurling, site verification | an allowlisted host that redirects |
| Health checks, proxies, integrations | arbitrary scheme, host and port |
| XML or SOAP payloads | an external entity pointing at a file or internal host |

### What to check from source

- Every request field that reaches an HTTP client, and whether the caller picks the host.
- Whether validation runs on the *string* while the connection happens later, after a DNS
  lookup the caller influences. A name that resolves to a public address at check time and
  to `127.0.0.1` at fetch time defeats the check (rebinding), and a short TTL makes it
  routine.
- Whether redirects are followed after validation. An allowlisted domain that issues a
  `302` to an internal one is the most common bypass in production code.
- Which schemes are accepted: `file://`, `gopher://`, `dict://`, `ftp://`, and credentials
  embedded as `http://user:pass@host`.
- Whether the two sides parse the URL differently. Front-end and back-end URL libraries
  disagree about where the host ends — the escaped `@`, the backslash, the newline, the
  fragment. That disagreement is the bypass.
- Whether the fetched body comes back to the caller (a read primitive) or only changes the
  timing and status (blind). Blind is still a finding: internal ports and services become
  enumerable by response difference.
- Where the service actually sits — a VPC instance, a pod, a serverless function in a
  subnet — because that decides what is reachable.

### The metadata endpoint

The reason SSRF is rated above most injection classes: the link-local metadata service
hands out temporary cloud credentials to anything on the host.

| Environment | Endpoint | Behaviour that matters |
|---|---|---|
| AWS EC2 | `169.254.169.254/latest/meta-data/` | IMDSv2 requires a `PUT` to `/latest/api/token` first; a hop limit of 1 blocks containers and is itself a control |
| AWS ECS tasks | `169.254.170.2` plus a relative path from the task | returns task role credentials |
| GCP | `metadata.google.internal` / `169.254.169.254/computeMetadata/v1/` | needs a `Metadata-Flavor: Google` header |
| Azure | `169.254.169.254/metadata/instance` | needs `Metadata: true` and an api-version |
| Alibaba Cloud | `100.100.100.200/latest/meta-data/` | same role as the instance |

Confirm the exact endpoint, header and enforcement option against the provider's current
documentation before reporting a finding; these interfaces change and the mitigation is
provider-specific.

### Forms worth testing

```
http://127.0.0.1:PORT/
http://0.0.0.0/
http://[::1]/
http://[::ffff:7f00:1]/
http://2130706433/          decimal
http://0177.0.0.1/          octal
http://localhost.localdomain/
http://169.254.169.254/latest/meta-data/
file:///etc/passwd
http://allowed.com\@evil.com
http://allowed.com@evil.com
```

With no output coming back, confirm by timing, by status-code difference, or by an
out-of-band record: a DNS lookup you control, or a listener you own.

### The fix

- Allowlist scheme, host and port. Resolve the name once, then connect to the resolved
  address rather than resolving again.
- Reject loopback, private, link-local and multicast ranges *after* resolution.
- Revalidate every hop, or refuse redirects.
- Route egress through a proxy that only permits named destinations.
- Do not return fetched bodies to the caller and do not write them to logs.
- Scope the instance role so the metadata service yields nothing useful even when reached,
  and require IMDSv2 with a hop limit.

## Unsafe deserialisation

A self-describing format carries the *type* as well as the value. The parser builds an
object graph the endpoint never intended, and constructors, setters, destructors,
`__wakeup` hooks and template rendering run before validation sees anything.

| Format | The lever the caller gets |
|---|---|
| Java native serialisation | class chosen from the stream; the chain is built from whatever is on the classpath |
| Python `pickle` | arbitrary code is the documented behaviour |
| PHP `unserialize` | class chosen; magic methods chained; `phar://` as the entry |
| .NET `BinaryFormatter`, typed JSON/XML | assembly-qualified type name in the payload |
| YAML with tags | a tag naming a callable reaches a constructor |
| JSON with default typing enabled | a field such as `@class`, `$type` or `__type__` selects the class |
| XML with DTDs enabled | external entity reads a file or makes an internal request |

### What to check from source

- Every deserialiser fed from a request body, a queue, a cache entry, an upload, a session
  store, a partner webhook or a config file.
- Whether the JSON or YAML layer permits type information at all, and whether an allowlist
  of concrete types covers subclasses and interfaces.
- What lives on the classpath or import path. A deserialisation bug only becomes code
  execution through gadgets already present, so the dependency inventory is part of the
  severity.
- Whether the object is used before it is validated, and whether any field of it reaches a
  template, a shell, a query or a file path.
- What the process runs as — the same least-privilege question as every other sink.

### Signals

- A failure whose stack trace names a class the caller never sent.
- A response that differs when only the type field changes.
- An out-of-band callback from a chain expected to be inert.
- A parser that accepts a payload far larger than the declared schema.

### The fix

- Do not parse untrusted data in a self-describing format. Use data-only formats against a
  fixed schema and reject types.
- Where types must travel, allowlist exact concrete classes, reject everything else, and
  parse in a low-privilege, short-lived process with no egress.
- Sign or envelope the payload and verify before parsing; treat an unsigned object graph
  from a queue as attacker-controlled.
- For XML: disable DTDs and external entities on every parser instance, not just once at
  library level — defaults differ per parser and per version.

## Why these belong with injection

Both put caller-controlled text in front of something that executes it. Both are found in
the same place: a handler that trusts a field because the client "would never" send it.
The review question is identical — trace the input to the sink, then ask what the sink is
allowed to do.
