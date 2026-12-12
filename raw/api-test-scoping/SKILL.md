---
name: api-test-scoping
description: Scope an API security test before anything is sent — written authorisation, threat model and test approach, which API features to cover, authenticated and mobile testing, WAF handling, rate limit versus denial-of-service testing, exclusions, cloud provider rules, reporting and retest. Use before any active testing, or when a request to test an API arrives without a scope.
disable-model-invocation: true
---

# API Test Scoping

Everything that has to be settled before a request is sent. This is the gate, not the
test.

## 1. Authorisation first

Active testing without written authorisation is not a test, it is an attack. Before
anything else:

- A signed statement of work or equivalent that lists approved targets and grants
  authorisation within a stated time frame.
- Confirmation that the signer can authorise testing of those assets — including the
  hosting, which may belong to a third party.
- Agreement on which aspects of the API are tested, what is excluded, and when.
- For bug bounty work, two contracts matter: the platform's terms and the program's
  scope. Targets, exclusions, disclosure terms, testing restrictions and applicable law
  are all in there.

Cloud-hosted targets have their own rules, and they change:

| Provider | Position (as commonly stated) |
|---|---|
| AWS | Permits most testing; excludes DNS zone walking, denial-of-service and simulated denial-of-service, port, protocol and request flooding. Exceptions require a request. |
| Google Cloud | No permission or notification needed, provided the acceptable use policy and terms are respected and scope is honoured. |
| Azure | No notification required; a published rules-of-engagement page defines what is permitted. |

Check the current terms rather than relying on this table.

## 2. Threat model the test

The test approach should follow from the adversary you are modelling, not from what is
convenient.

- **Black box** — models an opportunistic attacker who stumbled on the target. You get
  almost nothing and start with reconnaissance. Most of the effort goes into discovery.
- **Gray box** — models a better-informed attacker: approved targets, documentation,
  perhaps a basic account, and permission to bypass some perimeter controls. Time moves
  from reconnaissance to testing.
- **White box** — models an insider: source code, design documents, SDKs, environment
  access. The most thorough, and the most expensive.

Choose by profiling the organisation: exposure, economic significance, political
involvement, supply-chain role, essential services, and motive. Modelling a nation-state
against a small business wastes the engagement; modelling an opportunistic attacker
against a payments provider understates it.

The three perspectives that matter in hands-on testing are guest, authenticated user
and administrator — the same split the recon process uses.

## 3. Size the work

Find out how much there is to test:

- Unique endpoints, methods and versions
- Features and business functions
- Authentication and authorisation mechanisms
- Privilege levels and roles
- Documentation, specifications and existing request collections

That is what determines the hours. An API with 40 endpoints and two roles is a
different engagement from one with 400 endpoints and six roles.

## 4. Settle the testing conditions

- **Authenticated testing** — which accounts and roles are provided, and whether the
  authentication process itself is in scope.
- **WAFs** — which WAF or CDN is in front, whether the testing address may bypass it,
  and whether you are testing the API or the control in front of it. Testing the WAF
  instead of the API is a common waste of an engagement.
- **Mobile applications** — manual code review, automated source analysis and dynamic
  analysis of the client and the API traffic it produces.
- **Documentation audit** — whether reviewing the documentation for inaccuracies,
  outdated content and disclosure is in scope.
- **Rate limit testing** — in scope by default when the API is monetised or
  resource-constrained. This is not denial-of-service testing: it tests whether
  restrictions can be bypassed, not whether the infrastructure survives load.
- **Denial-of-service testing** — opt-in, spelled out in writing, and rare. Assume it is
  out of scope unless it is explicitly in.
- **Social engineering** — out of scope unless explicitly authorised; no bug bounty
  program accepts it by default.
- **Known issues and accepted risks** — what the client already knows and does not want
  tested, such as a username-enumeration message they have decided to accept.
- **Third-party scope** — shared endpoints, partner APIs and third-party authentication
  that the client cannot authorise you to test.

## 5. Reporting and retest

Agree before testing:

- What the report contains and who receives it.
- Whether remediation testing is included — a targeted retest of the findings, or a
  full retest that may surface new ones.

The report is the deliverable. Findings without a remediation path are complaints.

## Recording the scope

One page: targets, exclusions, approach, accounts, dates, restrictions, reporting, and
retest. Anything not on the page is not authorised.
