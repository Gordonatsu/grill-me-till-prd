---
name: api-security-checklist
description: Run a full API security pass in the order the book uses — approach, recon, endpoint analysis, authentication, fuzzing, authorization, mass assignment, injection, rate limits, evasion — and route each stage to the skill that owns it. Use when starting an API review from nothing, or to check that a review covered every stage.
disable-model-invocation: true
---

# API Security Checklist

The end-to-end pass. Work the stages in order; each one feeds the next. Skip a stage
only if you can say why it does not apply.

## 1. Testing approach

Decide black box, gray box or white box, and say which threat model that models.
Record what you were given: documentation, accounts, source, environment access.

## 2. Passive reconnaissance

- Attack surface discovery from public sources
- Exposed secrets in repositories, documentation and bundles

## 3. Active reconnaissance

- Scan for open ports and services
- Use the application as intended
- Inspect it with the browser's developer tools
- Search for API-related directories
- Discover API endpoints

## 4. Endpoint analysis

- Find and review the API documentation
- Reverse engineer the API where it is undocumented
- Use the API as intended and record the baseline
- Analyse responses for information disclosure, excessive data exposure and business
  logic flaws

## 5. Authentication testing

- Basic authentication testing
- Attack and manipulate API tokens

## 6. Fuzzing

- Fuzz every input the consumer controls

## 7. Authorization testing

- Discover how resources are identified
- Test for object-level authorization failures
- Test for function-level authorization failures

## 8. Mass assignment testing

- Discover the standard parameters used in requests
- Test whether extra parameters are written to internal objects

## 9. Injection testing

- Discover requests that accept user input
- Test for cross-site and cross-API scripting
- Perform database-specific attacks
- Perform operating-system injection

## 10. Rate limit testing

- Test whether limits exist
- Test methods for avoiding them
- Test methods for bypassing them

## 11. Evasive techniques

- Add string terminators to attacks
- Add case switching
- Encode payloads
- Combine techniques, then repeat across earlier stages

## Where each stage is covered

| Stage | Skill |
|---|---|
| Approach, scope, exclusions | `api-test-scoping` |
| 2–3 | `api-attack-surface-inventory` |
| 4 | `api-data-exposure-review`, `api-business-logic-review`, `api-security-misconfiguration` |
| 5 | `api-authentication-review` |
| 6 | `api-input-fuzzing` |
| 7 | `access-control-review` → `references/api-object-authorization.md` |
| 8 | `api-mass-assignment` |
| 9 | `api-injection-review` |
| 10–11 | `api-rate-limit-review` |
| GraphQL variants of any stage | `graphql-security-review` |

## Recording the result

For each stage: covered, not applicable with reason, or not covered. A pass that
skips a stage without saying why is not a pass.
