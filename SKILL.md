---
name: grill-me-till-prd
description: Grill the user on an idea, plan, or design until shared understanding is reached, and produce a PRD from the answers. Use for "grill me", "stress-test this plan", or "turn this into a PRD".
---

Produce a vetted PRD by grilling the user one question at a time until assumptions, scope, and trade-offs are explicit. Use when an idea is too vague to implement or a plan needs challenging before build. Also, use for "grill me", "stress-test this plan", or "turn this into a PRD".

## How to ask questions

- Use **AskUserQuestion** for every question. Plain-text questions are not allowed.
- One question per turn; wait for the answer before continuing.
- Offer 2–4 meaningful options — the paths the user would actually take, not placeholders. Reserve binary options for binary questions. The user can always write a custom answer.

## Flow

1. **Acknowledge briefly, then continue.** Restate what the answer settled (1–2 sentences max) and immediately ask the next question.
2. **Investigate before asking.** Anything readable in the repo is your job, not the user's.
3. **Loop until nothing is undecided.** A branch counts as resolved when the user picked a concrete option, not when it was merely discussed.
4. **Write the PRD into `prd/`.** Compose the document from the anatomy below, save it to the path defined in "Where the PRD goes", and reply with that path plus a short summary of what it covers.

## When an answer is uncertain

A typed answer that expresses doubt is a signal the options lacked context or the user is stuck. Before continuing:
- **The options lacked context.** 
  - Find the closest current source: project docs, the code as it exists today, or any spec they already wrote.
  - Quote or summarize the specific line that bears on the choice, with its file path.
  - Reframe the question around that evidence: "The repo does X today — keep it, or change it?"

- **The user genuinely doesn't know.** Don't re-ask. Gather evidence and hand back a smaller, informed choice
  - Read the closest current source — project docs, code as it exists today, prior specs.
  - Search how this is solved now (current library/API docs, established practice) and turn the findings into options.
  - Cite what you found by file path or URL.
  - Reframe: "The repo does X today; the common approach is Y. Which one?"

If they still can't decide, propose a default, label it an assumption, and move on.

## Where the PRD goes

- Create a `prd/` directory at the project root if one does not exist yet. In a monorepo, use the root of the app or package the feature actually touches.
- Name the file `prd/<YYYY-MM-DD>-<feature-slug>.md`:
  - `<feature-slug>` is lowercase kebab-case, at most six words, derived from the feature itself — `offline-conflict-resolution`, not `my-idea` or `prd-draft`.
  - The date is the day the PRD is first written, not the day it is revised.
  - Example: `prd/2026-12-06-offline-conflict-resolution.md`.
- **One file per feature.** Revising a feature updates its existing file and bumps `Version` in the document header. Do not create `...-v2.md` or a parallel draft. A genuinely different feature gets a new, separately named file.
- **Look before writing.** If `prd/` already exists, find the feature's file and check for any PRD template or naming convention already in the repo. Follow the existing convention over this default.
- **Never overwrite another feature's PRD** or reuse a file for unrelated content.
- Write the file with the agent's file tools. A PRD that exists only in the chat reply is not delivered.

## What a professional PRD contains

Write every section below. When a section genuinely does not apply, say so in a single line (`None.`) rather than deleting it — an explicit "none" is a decision; silence is a gap. Never invent facts: anything the grill did not settle and the repo does not show becomes a labeled **assumption** or an **open question**, never filler.

### Document control

- Title, PRD ID (e.g. `PRD-007`), version, status (`Draft` → `In review` → `Approved`), owner, contributors, created and last-updated dates.
- Target release or milestone, and links: design file, tracking ticket/epic, and the repo paths the change touches.

### 1. Summary

One paragraph a busy reviewer can read on its own: what we are building, for whom, why now, and the outcome expected. Nothing later in the document should contradict it.

### 2. Problem & context

- The problem in the user's terms, with evidence: research quotes, support tickets, analytics, and current behavior in the product or codebase. Cite file paths, URLs, or dashboard names.
- Why now, and what happens if we do nothing.
- Industry or competitive context only where it changes a decision.

### 3. Goals, success metrics & non-goals

- Goals stated as observable outcomes.
- Each success metric with a baseline, a target, and a measurement window (e.g. "sync error rate: 4.2% → <0.5% within 30 days of GA").
- Guardrail metrics that must not regress (latency, crash rate, conversion).
- Explicit non-goals — the tempting adjacent work this PRD fences out.

### 4. Users & use cases

- Primary and secondary user segments, in the product's own vocabulary.
- Jobs-to-be-done or concrete scenarios.
- Key user stories as `As a <role>, I want <capability>, so that <outcome>`, each priority-tagged (Must / Should / Could) and traced to a goal.

### 5. Scope

- In scope, including the MVP cut line.
- Out of scope, stated explicitly — this is as important as in-scope.
- Phasing, if later releases are anticipated.

### 6. Functional requirements

- Numbered, atomic, testable requirements (`FR-1`, `FR-2`, …). One behavior each; split anything containing an "and".
- For each: trigger and preconditions, the behavior, inputs and validation, error and empty/loading states, permissions and roles, and acceptance criteria in Given/When/Then form.
- Cover unhappy paths deliberately: cancel, back, failure, retry, timeout, offline, concurrent edits, permission denial, first-run/empty state.
- Define the terms used. Vague adjectives ("fast", "intuitive", "robust") are banned unless quantified.

### 7. Non-functional requirements

- Measurable targets for the qualities this feature must hold: performance (e.g. p95 latency, time-to-interactive), scale and volume, availability, reliability, security and authorization, privacy and data retention, accessibility (name the standard, e.g. WCAG 2.2 AA), internationalization/localization, supported platforms and browsers, and observability.
- Only list NFRs that actually constrain this feature; do not paste a generic checklist.

### 8. UX & design

- Screen-by-screen flow and states (default, loading, empty, error, success, partial), key copy, and responsive/mobile behavior.
- Link to the design source of truth. The PRD records intent and states; the design file holds pixels.

### 9. Technical constraints & dependencies

- Constraints the implementation must respect: architecture patterns to follow (cite repo paths), data model or API changes, migrations and backfills, third-party services, feature-flag strategy, backwards compatibility.
- Stay at the constraint level. Detailed implementation belongs in a separate tech spec; link to it.

### 10. Analytics & instrumentation

- Events and properties to emit, with a naming convention, and which success or guardrail metric each feeds.
- Dashboards and alerts to create, plus the privacy rules applied to the data.

### 11. Risks & mitigations

A table of risk, likelihood, impact, mitigation, and owner. Include technical, product, dependency, and adoption risks.

### 12. Dependencies, assumptions & constraints

- External teams, services, or approvals the launch requires, with current status.
- The assumptions the grill surfaced — each labeled as an assumption, with what would verify it.

### 13. Rollout, launch & support

- Release stages (internal → beta → GA), flag strategy and rollout percentages, migration plan, and rollback plan.
- Launch checklist: docs, support/runbook, training, comms.
- Post-launch: what is monitored, and the date of the success review.

### 14. Open questions

Every unresolved branch: the question, who owns it, and the date it must be answered. An empty section means the loop genuinely closed.

### 15. Appendix

- **Decision log** — one row per grill branch: question, options offered, chosen option, rationale, date. This is the audit trail for the interrogation.
- Alternatives considered and rejected, with the reason.
- References and glossary.

## Quality bar

A PRD is done when a new engineer or designer could build and test from it without asking the author anything. Before saving, check:

- Every requirement is atomic, unambiguous, and testable, and has acceptance criteria.
- Every goal has a metric; every metric has a baseline and a target; every requirement traces to a goal or a stated constraint.
- Every fact is cited (file path, URL, dashboard) or labeled as an assumption.
- Unhappy paths and edge states are specified, not implied.
- Terms are defined; no undefined acronyms.
- The document links to sources of truth (designs, tickets, tech spec) instead of duplicating them.
- It contains nothing that only makes sense in the chat that produced it — no "as we discussed", no dangling references to Slack threads.