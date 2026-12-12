---
name: api-injection-review
description: Review API endpoints for injection — SQL, NoSQL operator, OS command, path traversal, XSS and cross-API scripting, SSRF through server-side fetches, unsafe deserialisation and XXE, with attention to JSON type confusion in parsed bodies. Use for query construction, shell calls, URL fetchers and webhook targets, upload handling, self-describing payload formats, API-fed frontends, "is this parameter sanitised", "can this endpoint run commands", "can this endpoint fetch a URL".
---

# API Injection Review

Injection is what happens when request data reaches an interpreter and is treated as code. The API is only the delivery mechanism — the database, the shell, the file system or the browser downstream is what executes it.

An API makes injection easier to find than a web form does, because every input is a parameter you can set directly, and JSON lets a caller send a value of a different *type* than the endpoint expects.

## 1. Enumerate the injection points

Every place a request can carry data:

- Query-string parameters
- Body fields in POST, PUT and PATCH — including nested objects and arrays
- Headers, including custom ones and the ones that look infrastructural
- Path segments and file names
- API keys and tokens, which are attacker-controlled when the caller is the attacker
- Anything uploaded: file contents, file names, MIME types, metadata

From source, trace each input to its sink. A sink is any place the value is concatenated into a query, a command, a path, a template or an interpreter call.

## 2. Look for the specific construction mistakes

- **SQL** — string concatenation or interpolation into a query, including `ORDER BY` and `LIMIT`, which parameterisation often misses. ORMs are not automatically safe: raw query fragments and `whereRaw` are still concatenation.
- **NoSQL** — a query built from a parsed JSON body. If a field documented as a string accepts `{"$ne": ""}`, the operator is passed to the database and an authentication check becomes a tautology. The same applies to `$gt`, `$nin`, `$where` and `$regex`.
- **OS command** — a request value reaching a shell, directly or through a helper that shells out. Command separators (`|`, `||`, `&`, `&&`, `;`, quotes) chain a second command onto the first.
- **Path traversal** — a path or file name built from input without normalisation, letting `../` escape the intended directory.
- **XSS through an API** — the API stores or returns a value that a frontend renders without encoding. The API never executes anything; the browser does.
- **Cross-API scripting** — the API's output is ingested by a third-party application, and the payload executes there. The target is not your frontend, which is why it is missed.
- **Deserialisation, template engines and XML entities** — a body parsed into an object type the endpoint never intended, a value rendered into a template, or a DTD that reads a file.
- **Server-side request forgery** — the endpoint fetches a URL the caller supplies, so the caller reaches internal hosts and the cloud metadata service.

## 3. Check type validation, not just value validation

The API-specific failure: a field declared as a string receives an object or an array.

- Does the schema layer enforce types, or only presence and length?
- Is validation applied to headers and path segments, or only to the body?
- Does an unexpected type reach the database layer, the shell or the file system before validation runs?
- Does a validation failure return a clean 400, or a stack trace from the parser?

Read `references/payload-families.md` for the payload classes and what a successful injection looks like in a response.

## 4. Check what the server fetches on the caller's behalf

An endpoint that takes a URL makes the request from inside your network, with the server's own identity. Import-from-URL, webhook registration, thumbnail and PDF rendering, link unfurling, health checks, proxies.

- Does validation run on the string while the connection happens later, after a lookup the caller can influence?
- Are redirects followed after the check, so an allowlisted host can bounce to an internal one?
- Which schemes are accepted, and is the metadata endpoint reachable?
- Does the fetched body return to the caller, or is only the timing different? Blind still enumerates internal ports.

Read `references/ssrf-and-deserialisation.md` for the forms worth testing and the fixes.

## 5. Check what the parser builds

A body that names its own type is code the server runs before validation sees it. Native serialisation formats, YAML tags, JSON type wrappers and XML with DTDs enabled all qualify.

- Which deserialisers consume request, queue, cache, upload, session or partner-webhook data?
- Is there an allowlist of concrete types, and does it cover subclasses?
- What is on the classpath that a chain could reach, and what does the process run as?

The fix is the same in every case: refuse to parse untrusted data in a self-describing format.

## 6. Check what the interpreter is allowed to do

Even a correctly parameterised query can be damaging if the account behind it is over-privileged:

- Does the application connect as a database user that can read every table, write to it, or run administrative commands?
- Does the process run as root, or as a service account with write access to the file system?
- Are secrets, keys and other tenants' data reachable from the same connection?

Least privilege turns a severe injection into an inconvenient one.

## 7. Check the sibling endpoints

A weakness found on one endpoint is usually a pattern. If file upload is unsafe on `/file/upload`, check `/image/upload` and `/account/upload`. If a query parameter is concatenated in one handler, check every handler that builds a query the same way.

This is the cheapest part of the review and the most often skipped.

## 8. What the fix looks like

- Parameterised queries everywhere, including sort and pagination clauses.
- Typed schema validation at the boundary that rejects objects and arrays where scalars are declared.
- No shell: use the platform's process API with an argument array, never a concatenated string.
- Normalise and confine paths; resolve them against an allowlisted base directory.
- Encode at the sink — HTML for a browser, URL for a URL, JSON for a JSON consumer — not at the input.
- Resolve outbound targets against a scheme and host allowlist after DNS, then connect to the resolved address, and require a hardened metadata service on the instance.
- Data-only formats for untrusted input; no type tags, and DTDs disabled on every XML parser instance.
- Least-privilege database and OS accounts.

## Output

For each finding: the injection point, the sink it reaches, the concrete payload that would execute, what the attacker gains, whether siblings share the flaw, severity, and the minimal fix.

State which sinks you traced and which you could not. An endpoint you did not read is not a clean result.
