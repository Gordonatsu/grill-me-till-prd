---
name: risky-changes
description: Produce a risk brief with checked assumptions, a measured baseline, a rollback path and a go/no-go before building a change with blast radius, then re-measure after it lands. Use when a change could break production, lose data, be hard to reverse, or quietly fail to do what it was meant to do; also for "is this risky", "risk brief", "what do we measure", or "rollback plan".
---

# risky-changes

Runs before any code is written on a change with blast radius, and again after it lands.

Tests check that the code is correct. Research and live measurement check that the change is useful. A filter can pass every test and still disable the feature on real data.

## Applies when

- Public API fields, filters, or response shaping
- Dropping, transforming, or reordering upstream data
- Billing, pricing, caps, or quotas
- Defaults, thresholds, or provider request parameters
- A design that rests on an unverified assumption about external data or user behaviour

## Before the build

Produce five things:

1. **Assumptions** — what the change depends on being true, each marked *evidenced* or *unverified*. The unverified ones decide what you research and what you measure.
2. **Research** — look up each unverified assumption separately, before designing: how leading products handle it, what real-world data looks like (frequencies, shapes, edge cases), and what users or agents actually need. If the evidence contradicts the assumption, change the design, not the code. If research is unavailable or inconclusive, say so and leave the assumption unverified.
3. **Measurement** — the one metric that would show the change working or failing, run over 10–20+ realistic cases rather than a single call. Capture the **baseline now**, with the real command and the real numbers. Read-only production analysis counts as measurement. For subjective quality, judge blind against written criteria. If no measurement is possible, say so and ask; never invent a baseline.
4. **Rollback** — the exact steps to undo the change and how long they take. If there is no rollback, say that in plain words.
5. **Go / no-go** — a recommendation with its reason, and what would change it. Anything that changes what customers see or pay is presented with its research and numbers and approved explicitly; earlier approval counts only if it covers the behaviour actually being shipped. A material assumption still unverified is a no-go.

Ask the user to confirm the measurement and the rollback before building.

Record the cases, the command, and the before/after numbers in the repo — `docs/evals/YYYY-MM-DD-<area>-<focus>.md`, creating the folder if needed. Without that record the change is not verified.

## After landing

Within a day, re-run the same measurement, compare it with the baseline, and report both numbers side by side. A change that moved the metric the wrong way, or did not move it at all, is a finding: report it and ask what to do. Report anything that differs from the expectation immediately.

## Rules

- Never state a baseline that was not measured.
- Never describe a rollback that was not checked.
- Never treat a passing test as evidence that the change works on real data.
- Keep the numbers: command, before, after.
