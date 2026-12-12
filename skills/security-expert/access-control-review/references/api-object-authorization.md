# Object- and function-level authorization on APIs

The request-level procedure behind `access-control-review`. The design review above
catches a policy with no mechanism; this catches the mechanism that authenticates the
caller and then forgets to check what they are allowed to touch.

Two distinct failures:

- **Object-level (BOLA)** — the caller reaches a *resource* they do not own: another
  user's account, receipt, message, document, vehicle, order.
- **Function-level (BFLA)** — the caller performs an *action* outside their role:
  deleting someone else's record, running an admin search, moving money.

BOLA is unauthorised access; BFLA is unauthorised action. An endpoint can have one
without the other.

## Predictable identifiers are not the vulnerability

Sequential IDs, emails, phone numbers and readable slugs make testing easy. They are
not the finding. The finding is that the API returns another principal's resource when
asked. Replacing sequential IDs with UUIDs raises the cost of enumeration and fixes
nothing.

## Where the identifier lives

Look in every position a request can carry:

- Path segments — `/api/v1/account/2222`
- Query parameters — `/user/account/find?user_id=15`
- Body fields, including nested objects and arrays
- Headers and cookies
- Tokens and encoded payloads used to fetch a resource

Requests often need more than one identifier to succeed, which is why a plain ID sweep
misses them.

## The test patterns

Each row is a valid request and the request that tests it. The token stays the same;
only the identifier changes.

| Type | Valid request | Test |
|---|---|---|
| Predictable ID | `GET /api/v1/account/2222` | `GET /api/v1/account/3333` |
| ID combo | `GET /api/v1/UserA/data/2222` | `GET /api/v1/UserB/data/3333` |
| Integer as ID | `POST /api/v1/account/ {"Account": 2222}` | `POST /api/v1/account/ {"Account": [3333]}` |
| Email as identifier | `POST /api/v1/user/account {"email": "UserA@email.com"}` | `{"email": "UserB@email.com"}` |
| Group ID | `GET /api/v1/group/CompanyA` | `GET /api/v1/group/CompanyB` |
| Group and user combo | `POST /api/v1/group/CompanyA {"email": "userA@CompanyA.com"}` | `POST /api/v1/group/CompanyB {"email": "userB@CompanyB.com"}` |
| Nested object | `POST /api/v1/user/checking {"Account": {"Account": 2222}}` | `{"Account": {"Account": 3333}}` |
| Multiple objects | `POST /api/v1/user/checking {"Account": 2222}` | `{"Account": 2222, "Account": 3333, "Account": 5555}` |
| Predictable token | `POST /api/v1/user/account {"data": "DflK1df7jSdfa1acaa"}` | `{"data": "DflK1df7jSdfa2dfaa"}` |

Nested objects deserve attention: a control applied to the outer key often does not
apply to a key nested inside it, and the application still processes the inner value.

## A-B testing for object-level authorization

1. Create resources as User A. Note how each resource is identified and which request
   retrieves it.
2. Obtain a second identity — User B — through the ordinary registration flow.
3. With B's token, request A's resources. Focus on private data: names, emails, phone
   numbers, identifiers, financial and transaction records.
4. Try every method, not only `GET`. A read that is blocked often leaves a write open.

A three-account variant makes identifier patterns visible: create resources in each
account, compare how they are identified, then cross-request between them.

Scale matters less than coverage here. If one user's resource is reachable, every
resource of that privilege level is reachable.

## Side-channel object-level authorization

A resource can be confirmed without being read:

- **Status codes** — 404 for a nonexistent resource and 401 or 405 for one that exists
  but is not yours turns any identifier into an enumeration oracle.
- **Response length** — a body that is a few bytes larger for existing records.
- **Timing** — a response-time header, or simply a slower response, for records that
  exist. Middleware that reports elapsed time makes this trivial.
- **Error text** — a different message for "not found" and "not yours".

Establish a baseline first: send requests for values you know do not exist, then
compare. One sample proves nothing; a consistent difference across a range does.

## A-B-A testing for function-level authorization

1. As User A, create, read, update and delete resources. Note how they are identified.
2. Switch to User B.
3. With B's token, send `GET`, `PUT`, `POST` and `DELETE` against A's resources, and
   try to change object properties.
4. Return to A and verify whether anything changed.

Repeat across privilege levels: an administrator A and a basic user B turns a lateral
move into a privilege escalation.

Two practical rules:

- Do not test `DELETE` while sweeping identifiers. If the check is missing, you have
  destroyed real data. Start small and use accounts you created.
- Test privileged actions in phases — unauthenticated, then low-privileged, then
  administrative — and try the same action with a different HTTP method. An API that
  protects `PUT` and forgets `POST` is common.

Administrative documentation is the fastest route to a function-level test: it lists
the endpoints, parameters and methods an admin uses, and a low-privileged caller can
simply send them.

## What this looks like in source

- A handler that loads a record by identifier from the request and never compares
  ownership against the authenticated principal.
- Authorization enforced in middleware at the route level, with no record-level check.
- A check present on one method and absent on another in the same handler.
- A check on the outer object and none on a nested one.
- A data-access layer that takes a caller-supplied tenant or owner ID rather than the
  session's.
- Endpoints added later that bypass the shared authorization helper.

## What the fix looks like

- Ownership checked in the data-access layer, using the authenticated principal — not
  an identifier from the request.
- Deny by default: a record that cannot be shown to this caller does not exist for
  them.
- Per-method checks, not per-route.
- Uniform responses for "not found" and "not authorised", with timing that does not
  distinguish them.
- Authorization tests that cross users and roles, run in CI.

## Recording the verdict

For each endpoint that takes an identifier or performs a privileged action, record:
ownership checked, not checked, or not examined — with the request that demonstrates
it. An endpoint you did not exercise is not a clean result.
