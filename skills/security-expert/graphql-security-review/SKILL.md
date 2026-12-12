---
name: graphql-security-review
description: Review a GraphQL API — introspection and IDE exposure, schema as the authorization model, per-field and per-resolver checks, query depth, aliasing and batching amplification, errors returned inside 200 responses. Use for GraphQL endpoints, resolver authorization, "is introspection on", "can this query read fields it should not".
---

# GraphQL Security Review

GraphQL collapses the API into one endpoint that answers `POST` with a query the caller writes. Every access-control instinct built around URLs and methods stops applying: there is no path to protect, only fields inside a query. Authorization has to move into the resolvers.

Two properties make GraphQL different in practice: the schema is the specification and is often readable through introspection, and responses usually return HTTP 200 with errors in the body, so anything keying on status codes sees a clean request.

## 1. Find the endpoint and the IDE

- Where is the endpoint — `/graphql`, `/v1/graphql`, a path per service?
- Is a GraphQL IDE exposed — GraphiQL, GraphQL Playground, Altair, or an equivalent? In production this is a finding on its own: an IDE ships a query builder, documentation browser and, usually, an introspection query.
- Can the IDE be reached by tampering with a cookie, header or query parameter? A disabled IDE that one request re-enables is still exposed.
- Does the same endpoint serve the IDE and the API?

## 2. Check introspection

Introspection returns the entire schema — every type, field, argument, query and mutation. That is the specification, handed to the caller.

- Is introspection enabled in production?
- If it is disabled, is it disabled by a flag the request can influence?
- Does an error message, a validation error or a stack trace still reveal type and field names?

With introspection on, an attacker does not need to reverse engineer anything. Without it, the schema is still recoverable from client traffic, documentation and error messages — just more slowly.

## 3. Read the schema as the authorization model

List the queries and mutations, then for each one ask who may call it. The schema is where a GraphQL authorization gap becomes visible:

- Mutations that change state — are they gated by role, or only by authentication?
- Fields that expose other users' data — are they on a type a low-privileged caller can reach?
- Arguments that accept identifiers — does the resolver check ownership, or just fetch?
- Subscriptions — who receives the events?

## 4. Check authorization per field, not per endpoint

The failure mode specific to GraphQL: the endpoint is protected, the query is allowed, and a field inside it returns data the caller should not see.

- Does each resolver re-check the caller's permission, or do they trust the parent resolver?
- Can a caller select a field the UI never shows?
- Do nested resolvers fetch related records without an ownership check?
- Is authorization implemented in a middleware that only sees the operation name, or in the resolver that touches the data?

A query can read and write in a single request. Check that a read-only caller cannot reach a mutation through the same entry point.

## 5. Check amplification

One request can do a great deal of work:

- **Aliasing** — the same field requested many times under different names in one query.
- **Batching** — many operations in a single request, which a rate limiter counting requests will not notice.
- **Nesting depth** — deeply nested queries that multiply resolver work.
- **Cost** — a small query that triggers expensive joins or large result sets.

Check for a depth limit, a complexity or cost limit, and a limit on operations per request. Rate limiting must count operations or cost, not requests.

## 6. Check error handling

- Do errors return inside a 200 response? Then monitoring, alerting and rate limiting keyed on status codes will not see them.
- Do error messages reveal schema details, resolver names, stack traces or database errors?
- Is there a difference between "field does not exist" and "not authorised" that allows schema enumeration?

## 7. Check injection through GraphQL

The query string and every argument are attacker-controlled input:

- Do arguments reach a database, a shell, a file path or a template?
- Are file-upload scalars validated and stored safely?
- Is the query parsed by a maintained library, or by something custom?

## 8. What the fix looks like

- Introspection and IDEs disabled in production, enforced by configuration rather than by a request flag.
- Authorization in every resolver that touches data, with a shared helper so it cannot be forgotten.
- Depth, complexity and cost limits, plus a cap on operations per request.
- Rate limiting that counts operations or cost.
- Persisted queries or an allowlist where the client set is known.
- Uniform error handling that does not distinguish "unknown field" from "not authorised".

## Output

For each finding: the query or mutation, the field or argument involved, the caller who can reach it, what they obtain or change, severity, and the minimal fix.

State whether you had the schema, whether introspection was reachable, and which resolvers you read. A resolver you did not read is not a clean result.
