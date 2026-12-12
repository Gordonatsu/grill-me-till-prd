---
name: api-anatomy-reference
description: Lookup for how web APIs are put together — HTTP request and response structure, methods and status codes, REST and GraphQL models, data interchange formats, authentication mechanisms, specifications, rate-limit headers. Use when a term, header or mechanism needs checking during an API review.
disable-model-invocation: true
---

# API Anatomy Reference

A lookup, not a procedure. Everything here is standard background for reading an API.

## The request

```
POST /api/v1/accounts/2222?expand=owner HTTP/1.1
Host: api.example.com
Authorization: Bearer <token>
Content-Type: application/json

{"name": "example"}
```

- **Method** — `GET` read, `POST` create or act, `PUT` replace, `PATCH` modify, `DELETE`
  remove, `OPTIONS` capabilities, `HEAD` headers only.
- **Path** — the endpoint, often versioned (`/v1`, `/v2`) and carrying identifiers.
- **Query string** — filters, pagination, and sometimes identifiers. Never credentials:
  query strings are logged and cached.
- **Headers** — authentication, content type, client identification, and anything the
  provider invents.
- **Body** — usually JSON, sometimes XML or form-encoded.

## The response

- **Status code** — 2xx success, 3xx redirect, 4xx client error, 5xx server error.
  The ones that matter in review: 400 bad input, 401 unauthenticated, 403 forbidden,
  404 not found, 405 method not allowed, 413 payload too large, 429 too many requests,
  431 headers too large, 500 server error.
- **Headers** — content type, caching, rate-limit state, and identifying banners.
- **Body** — the data, and often an error object.

A 401 and a 403 answer different questions; an API that returns 404 for records the
caller may not see is deliberately hiding existence.

## State

Stateful HTTP keeps session state on the server. Stateless HTTP — the REST
constraint — puts everything needed to understand the request inside the request
itself, which is why tokens appear on every call and why token handling is the centre
of API authentication.

## API styles

- **REST** — resources addressed by URL, manipulated with HTTP methods, stateless,
  with a uniform interface. The dominant style for web APIs.
- **GraphQL** — one endpoint, `POST`, with a query language: `query` to read,
  `mutation` to write, `subscription` for live updates. The schema defines types and
  fields; introspection can expose the whole schema; responses often return 200 with
  errors in the body.
- **SOAP** — action-oriented XML envelopes, described by a WSDL, with built-in
  extension standards. Common in older enterprise systems.

## Data formats

- **JSON** — objects, arrays, strings, numbers, booleans, null. Type confusion lives
  here: a field documented as a string can receive an object.
- **XML** — verbose, attribute- and element-based, with its own parsing hazards.
- **YAML** — used in specifications and configuration rather than in API payloads.

## Authentication mechanisms

| Mechanism | How it works | What to watch |
|---|---|---|
| Basic | Base64 of `user:password` in a header | Still a password; brute-forceable; needs TLS |
| API key | A long-lived secret issued to a consumer | Scope, rotation, storage, exposure in bundles |
| JWT | Signed header, payload and signature | Algorithm pinning, `none`, key confusion, weak secrets, claim validation |
| HMAC | Request signed with a shared secret | Canonicalisation, replay, clock skew |
| OAuth 2.0 | Delegated authorisation with grants and tokens | Redirect URI validation, state, token lifetime, scope |
| None | Open API | Intentional only for public data |

## Specifications

- **OpenAPI / Swagger** — describes endpoints, parameters, schemas and security
  requirements. Importable into a request collection.
- **WSDL** — the SOAP equivalent.
- **GraphQL schema** — the specification itself, obtainable by introspection when it
  is enabled.

A specification is a claim about the implementation, not the implementation. Drift in
either direction is a finding.

## Rate-limit signals

`x-rate-limit`, `x-rate-limit-remaining`, `Retry-After`, and a 429 when the limit is
exceeded. Their absence does not mean there is no limit — only that it is not
advertised.

## Where secrets end up

Headers (correct), query strings (wrong), cookies, client bundles, mobile binaries,
repositories, logs, error bodies, and documentation examples.
