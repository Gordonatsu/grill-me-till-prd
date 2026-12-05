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
4. **Deliver the PRD.** Summarize decisions, rationale, scope, and anything still open.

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