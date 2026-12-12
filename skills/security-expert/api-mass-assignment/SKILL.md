---
name: api-mass-assignment
description: Review create and update endpoints for mass assignment — request bodies bound straight to internal objects, privilege and tenant fields settable by the client, variables found in docs or by fuzzing. Use for registration, profile or account update, user management, "can I set isAdmin", "why does this endpoint accept extra fields".
---

# API Mass Assignment Review

Mass assignment happens when a request carries more parameters than the endpoint intended and the application writes them into an internal object. The client asks to change a username and quietly also changes a role, a tenant, a balance or an MFA flag.

It is an input-handling bug that looks like an authorization bug, which is why it survives review: the endpoint is authenticated, the user is editing "their own" record, and nothing looks wrong.

## 1. Find the endpoints that write

Anything that accepts client input and persists it is a candidate:

- Account registration
- Profile, account, group and company updates
- Password reset and credential change
- User management and invitation flows
- Any create or update endpoint whose handler takes a whole request body

Read the handler, not the documentation. The documentation says which fields are *meant* to be sent; the binding code decides which fields are *accepted*.

## 2. Find the binding, and judge it

For each writing endpoint, answer:

- Does the framework bind the request body to a model or entity directly — `create(**request.data)`, `Object.assign(user, req.body)`, `update(params[:user])`, a form-backing object populated from the request?
- Is there an explicit allowlist of accepted fields, and does it cover every path into the object?
- Are unknown fields rejected, or silently dropped after being parsed?
- Do privileged fields — role, privilege, admin flag, tenant or organisation ID, balance, credit, quota, MFA state, email — live on the same object as the fields the endpoint legitimately edits?

An allowlist that lives in a request schema but is bypassed by a second code path is the usual finding. Check every path, including admin endpoints, bulk imports and background jobs that reuse the same binder.

## 3. Find the variable names an attacker would try

The names differ between APIs, so the review has to discover them:

- **Documentation** — compare how a low-privileged account is created with how an admin account is created. The difference in parameters is the attack surface.
- **Intercepted traffic** — bonus headers and parameters in ordinary requests (`uam`, `mfa`, `account`) often map to internal fields.
- **Other endpoints** — a parameter used on one endpoint frequently works on another.
- **The object itself** — a GET that returns the full record tells you every field name the server knows.
- **Guessing and fuzzing** — `admin`, `isAdmin`, `is_admin`, `role`, `privilege`, `user_priv`, `org`, `tenant`, `group`, `balance`, `verified`, `mfa`.

When an endpoint rejects oversized bodies (400, 413), the same variables can be cycled one per request instead of all at once. Rate limiting does not help if the limit is generous.

## 4. Follow the chain, not just the field

The impact is rarely the single field:

- Setting a role flag turns a user into an administrator.
- Setting an organisation or tenant ID grants that tenant's resources.
- Setting an email address plus disabling MFA lets an attacker take the account through the normal password-reset flow — no password needed.
- A function-level authorization gap that only allowed editing a profile becomes an account-takeover primitive once mass assignment is added to it.

Write the chain out in the finding. A reviewer who sees "can set `mfa` to false" will under-rate it; a reviewer who sees "take over any account" will not.

## 5. Check the guards that are supposed to catch it

- Is there a schema validation layer, and does it run on every route or only some?
- Does validation happen before binding, or after the object has already been mutated?
- Do the tests assert that a privileged field sent by a client is ignored? A test that only checks the happy path proves nothing here.
- Do admin endpoints reuse the same binder with a wider allowlist, reachable by a low-privileged token?

## 6. What the fix looks like

- Explicit per-endpoint input objects (DTOs) listing the fields that may be written.
- Privileged attributes derived server-side — role from the authenticated principal, tenant from the session, balance from the ledger — never from the request.
- Separate endpoints for privileged changes, behind their own authorization check.
- Reject unknown fields rather than ignoring them, so a probe is visible in logs.
- A regression test per privileged field: send it as a normal user, assert the stored value did not change.

## Output

For each finding: the endpoint and the field, the request that sets it, what the attacker gains, the chain it completes, severity, and the minimal fix.

State which writing endpoints you examined and which you did not. An endpoint you did not read is not a clean result.
