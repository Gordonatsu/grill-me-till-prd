---
name: api-breach-case-studies
description: Real API breaches and bug bounties with the flaw class and the lesson — Peloton, USPS Informed Visibility, T-Mobile, an exposed HR API key, a private API with a leaked bearer token, the Starbucks proxy traversal, an Instagram GraphQL object-level flaw. Use as evidence when arguing for an API fix, or to recognise a pattern in your own surface.
disable-model-invocation: true
---

# API Breach Case Studies

Reference material, not a procedure. Each entry names what the API did, what was
wrong, and the check that would have caught it.

## Peloton — unauthenticated data exposure (2021)

More than three million subscribers; user IDs, locations, ages, genders, weights and
workout data. Disclosed by security researcher Jan Masters.

Three separate routes into the same data, all reachable without authentication:

- `POST /stats/workouts/details` with an array of user IDs in the body returned age,
  gender, username, workout ID and Peloton ID. A privacy option existed and did not
  work — the endpoint returned data regardless of it.
- `GET /api/user/search/:username` returned the profile picture URL, location, ID,
  privacy status and social counts.
- Unauthenticated GraphQL requests returned a user's ID, username and location, with
  the user ID as a brute-forceable parameter.

**Class:** excessive data exposure, broken authentication, broken object-level
authorization, and a GraphQL endpoint outside the authentication boundary.

**Check:** does a privacy or visibility flag actually change the response? Are GraphQL
endpoints covered by the same authentication as REST endpoints? Does any endpoint
accept a list of identifiers and return them all?

## USPS Informed Visibility — any user could query any account (2018)

Around 60 million users; email, username, real-time package updates, mailing address
and phone number. Reported by KrebsOnSecurity.

The API was available to authenticated users, and any authenticated user could query
any other user's details. It accepted wildcard queries — `/api/v1/find?email=*@gmail.com`
— and returned every record associated with an address, including current and past
occupants.

An inspector-general assessment a month earlier concluded that encryption and
authentication were secure. The scanners it relied on produced false negatives: the
web application was fine and the API was not.

**Class:** broken object-level authorization, business logic flaw (wildcards),
excessive data exposure.

**Check:** does authentication ever stand in for authorization? Are query parameters
allowed to be wildcards? Does a scanner's clean result cover the API, or only the web
application in front of it?

## T-Mobile — one token, any phone number (2018)

2.3 million customers; name, phone number, email, date of birth, account number and
billing ZIP. T-Mobile did not publish the mechanism. A year earlier, a disclosed flaw
in the same company's Web Services Gateway API allowed a caller with a single
authorisation token to add any user's phone number to the URL and receive that
customer's account and line details.

**Class:** broken object-level authorization, with an identifier — a phone number —
that is both predictable and public.

**Check:** for every endpoint that takes an identifier, ask whether the identifier is
guessable by someone who is not the owner, and whether the response differs when it
is.

## The price of good API keys — exposed HR credentials (bounty, $2,000)

A base64-encoded API key for an HR platform sat in a JavaScript source file, alongside
the endpoint it was used with. Decoding it produced a username and password, which
gave access to the employee directory.

**Class:** broken authentication — a hardcoded credential in a client bundle.

**Check:** grep client bundles, mobile binaries and repositories for keys and for
base64 blobs; decode anything that looks like a credential.

## Private API authorization issues — documentation plus a leaked token (bounty, $440)

Directory enumeration found an API and its documentation at `academy.target.com/api/docs`.
A `/ping` endpoint answered without any authorisation. A bearer token used by the site
was exposed in ordinary requests. With the documentation and the token, an
unauthenticated researcher could edit user accounts and perform administrative
functions.

**Class:** broken authentication (exposed token), information disclosure (public
documentation of admin endpoints), broken function-level authorization.

**Check:** is internal API documentation reachable from the internet? Are tokens
visible in client requests to anyone who looks? Does a token grant more than the
caller's role should?

## Starbucks — proxy traversal into an internal Graph API (bounty, $4,000)

The gift-card flow used a backend-for-frontend proxy, `/bff/proxy`, that passed
requests to an internal API. One path accepted user input beyond the proxy. Appending
traversal sequences produced a 400 among a sea of 404s — a difference worth following.
Brute-forcing the directory structure from there reached a Microsoft Graph instance at
`/search/v1/accounts`, and a `$count=true` parameter reported 99,356,059 records.

**Class:** information disclosure (the differing error), security misconfiguration
(the proxy), broken function-level authorization (administrative queries).

**Check:** what sits behind a proxy, and does the proxy validate paths? Do error codes
differ in ways that map internal structure? Is an internal API reachable through an
external one?

## Instagram — GraphQL object-level authorization (bounty, $30,000)

A `POST` to `/api/v1/ads/graphql/` with a document ID and a media ID — and a null
access token — returned other users' private posts, stories and reels. No
authorisation check existed on the media identifier.

**Class:** broken object-level authorization on a GraphQL endpoint.

**Check:** does every GraphQL resolver that accepts an identifier verify ownership?
Does a null or empty token get treated as "no check needed" rather than "unauthorised"?

## What the set has in common

- Authentication present, authorization absent — the single most repeated pattern.
- A feature that was supposed to protect data and did not.
- Internal or partner APIs reachable from outside.
- Small response differences that revealed the way in.
- Testing that covered the web application and not the API behind it.
