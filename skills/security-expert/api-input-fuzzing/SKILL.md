---
name: api-input-fuzzing
description: Review API input handling by fuzzing — choosing payloads, baselining normal responses, detecting anomalies, and deciding between wide and deep coverage. Use for robustness and contract testing, unvalidated parameters, "what happens with bad input", "how do I test this endpoint properly".
---

# API Input Fuzzing Review

Fuzzing is sending input the endpoint did not expect, in order to make it do something it did not intend. The value is not the payloads — it is the comparison. A response only means something against a baseline of what the endpoint normally returns.

This skill is a review instrument. Run it against a test harness, a local instance or an authorised target; from source alone, use it to find the places where input handling is missing.

## 1. Choose the targets

Fuzz the inputs a consumer uses to interact with the application:

- Authentication and registration fields
- File uploads — name, type, size, contents
- Content, profile and account editing
- User management and invitation
- Search, filter and sort parameters
- Anything that reaches a database, a shell, a file path or a template

An endpoint with no input is not a fuzzing target. An endpoint with a hundred parameters is a deep-fuzzing target, not a wide one.

## 2. Build the baseline before sending anything hostile

Use the API as intended first, and record what normal looks like:

- Status code, response size and body shape for a valid request
- The same for a request expected to fail (wrong type, missing field, unknown ID)
- Approximate response time

Without a baseline, every response is equally interesting and nothing stands out. The baseline is the whole trick.

## 3. Choose payloads: generic first, targeted second

Generic payloads provoke errors anywhere: oversized numbers, strings where numbers are expected, null bytes, symbols, unexpected scripts and emoji, encoded characters, traversal strings.

Targeted payloads aim at a specific technology: SQL or NoSQL operators, OS commands, XSS, directory names, file extensions, HTTP methods, JSON and XML structures.

Start generic. When a response reveals the stack — a database error, a framework banner, an OS hint — switch to targeted payloads for that stack. Sending SQL payloads at a NoSQL backend wastes the pass.

Read `references/payloads-and-anomaly-detection.md` for the payload sets and the anomaly-detection procedure.

## 4. Decide between wide and deep

- **Wide** — one payload across every unique request. Finds method coverage gaps, version and asset leftovers, token-handling issues and disclosure that repeats across the surface. One request per endpoint, so it is cheap.
- **Deep** — many payloads into a single request, replacing headers, parameters, query strings, path segments and body fields in turn. This is where most real vulnerabilities come from.

A large API needs both, in that order: wide to find the interesting requests, deep on the ones that matter.

## 5. Change one thing at a time

When the target is defended or fragile, vary a single value per request. Sending a huge payload into every field at once tells you something broke, not what broke it — and it is the fastest way to get blocked or to take the service down.

Never fuzz destructive methods. A `DELETE` sweep across a thousand identifiers deletes a thousand records if the authorization check is missing, which is exactly the bug you were looking for.

## 6. Detect the anomaly, not the error

A well-handled input returns a clean, tailored response — a 400 with a specific message. That is a good result, not a finding.

Findings are the outliers:

- A status code that differs from the baseline for one payload
- A response a few bytes larger than the rest
- A body containing a database, OS or framework message
- A response that takes far longer than the others
- A success where a failure was expected

With hundreds of responses, filter to the outliers first, then compare them side by side. Small differences in large responses are easy to miss by eye.

## 7. From source, ask the same questions statically

- Where is validation applied, and which routes bypass it?
- What happens on a type mismatch — a rejected request, a coerced value, or a crash?
- Is the error handler global, and does it ever leak internals?
- Are limits applied to sizes, lengths, array counts and nesting depth?
- Do unvalidated values reach a sink?

## Output

For each finding: the endpoint and parameter, the payload that provoked it, the baseline it differs from and how, what the response reveals or breaks, severity, and the minimal fix.

State the coverage you achieved — which endpoints, wide or deep, how many parameters — and what you did not cover. A fuzzing pass over three endpoints is not a clean bill of health for the API.
