---
name: build-review-ship
description: Run a code change through build, independent review, and ship, with scored findings and approval gates. Use when starting work that will be pushed, when a diff needs review before landing, or when work is ready to ship; also for "build review ship", "review this before I push", "ship it", or resuming a run from project memory.
---

# build-review-ship

Three phases: **build → review → ship**. The current session builds. Independent reviewers score findings. Nothing leaves the workspace without explicit approval.

Start anywhere. Unbuilt work starts at phase 1; built but unreviewed work starts at phase 2; reviewed and approved work starts at phase 3.

## State

Keep run state in **project memory** (`UpdateMemory`, project scope, category `others`, title `build-review-ship run: <task>`): task, risk call and why, baseline measurement if any, findings with the user's rulings, ship state, and the deployed URL used for the smoke check.

Never write a token, key or password into memory, a file, or a commit.

## Triage

Classify before building. State the call in one line; ask only when it is genuinely ambiguous.

**Bug?** Reproduce it end-to-end like a real user *before* writing any fix. UI: drive the running app in a browser (gstack `/browse`, the in-app browser, or Playwright) and capture the failure. CLI or API: run the real command and capture its output. If it cannot be reproduced, stop and say so — do not guess at a fix.

**Risky?** Anything that could break production, lose data, or be hard to reverse. Blast radius only; size does not matter. Risky changes run the full `grill-me-till-prd` PRD grill, then the `risky-changes` sub-skill, before any code is written.

**Otherwise** build.

## Phase 1 · build

The current session writes the code. The Agent tool cannot pin a model, so the session model builds.

Then the **build gate**, in order:

1. Detect the project's real commands from `package.json`, `pyproject.toml`, `Makefile` or the CI config, and run tests, typecheck and lint.
2. If a command does not exist, say which one is missing and ask whether to add it or waive it. Never silently skip.
3. Run the app and take a screenshot of the real thing. If it cannot run here, say so and ask.
4. **Simplify pass** — dispatch the plain `code-simplifier` agent (the user-level one in `~/.qoder/agents`, `model: inherit`). Never dispatch `code-simplifier:code-simplifier`: the plugin copy ships `model: opus`, which Qoder does not have, so it fails immediately with "Model 'opus' is unavailable". If the simplifier fails on a model or quota error, run the pass on a `general-purpose` subagent instead, with this brief: "Simplify the code changed in this diff for clarity and consistency. Do not change behaviour. Follow the conventions already in the project. Touch nothing outside the diff. Report what you changed and why." Then apply the `karpathy-guidelines` check.

A failing gate is fixed before review, not reported and moved past.

## Phase 2 · review

**Size gate:** the same rule as risk. Blast radius → huge. Everything else → normal.

| | Local | Cloud |
|---|---|---|
| normal | `coderabbit:code-reviewer` | Kimi-K3.1-Pro |
| huge | CodeRabbit + 3 fresh lens subagents: security & trust boundaries, data & migrations, tests & edge cases | Kimi + GLM-5.4 + DeepSeek-V4-Pro + Qwen4-Max |

Reviewers never edit. Dispatch them in parallel. Ask before dispatching cloud reviewers (see *Gates*). Transport, agent IDs and polling: `references/cloud-review.md`. Briefs and the finding format: `references/reviewer-briefs.md`.

**Score every finding:** `score = round(frequency × severity / 2.5)`, each axis 1–5.

- **8+** → must-fix
- **5–7** → bring it to the user with both axis scores
- **≤4** → discard as overthinking

**Dedupe:** the same location and the same root cause merge into one finding; keep the highest score and record the disagreement.

**Contested finding** — unsure, or reviewers disagree: send it to a cloud seat that did not review the change, using the second-opinion brief. It argues the opposite side; then rule.

**Approval:** show the must-fix list, get approval once (the user may deselect items), then fix in this session.

**Re-review:** scoped to the fix diff plus the original findings. Escalate to the full review when the fix itself has blast radius or is large.

## Phase 3 · ship

1. **Detect the path.** Protected main, or other people push to it → branch and open a PR (`gh`, or gstack `/ship`). Your own repo with a writable main → `git pull --rebase`, then push to main.
2. **Security.** Run the L3 deep review on the diff (`security-scan` skill). It blocks the push. If L3 is switched off in Qoder Security settings, say so plainly and ask whether to push without it.
3. **Approve the push.** Stop immediately before it and ask. Refuse to run with uncommitted changes.
4. **Watch CI** to completion (`gh run watch`, in the background). Green → continue. Red → show the failing job and its logs, stop, and let the user choose fix-forward or revert. Give up after about 20 minutes and hand back with the current status.
5. **After landing.** Audit what actually arrived on main against the approved set: unexpected files, stray debug code or logs, lockfile and dependency changes, config, env and migration changes, anything that looks like a secret. Then hit the live app and re-run the golden path with a screenshot. Ask for the deployed URL once per repo and keep it in project memory.
6. **Risky changes only.** Offer the L4 cloud scan after landing (see *Gates*). It is asynchronous: it returns a report link and results are picked up later.
7. **If the post-land check finds a bug**, show the evidence and ask whether to fix it here or hand it to a fresh thread. Both routes start again at phase 1 with that bug as the task.

## Gates — always stop and ask

Use `AskUserQuestion` with concrete options.

1. The 5–7 rating band, with both axis scores.
2. Approval of the must-fix list.
3. **Before every review:** show the roster and the size of the change, then ask whether to run the cloud reviewers (spends Credits), run local-only, or skip the review.
4. The push itself.
5. The L4 cloud scan after landing on risky changes — state that it uploads code to the cloud and spends Credits, then ask whether to run it and on what scope.
6. Red CI: fix-forward or revert.
7. Post-land bug: fix here or new thread.

## When something is unavailable

Say what did not run. Never imply a check passed.

- Cloud reviewer unreachable or past about 15 minutes → continue with local reviewers only, and say so.
- Non-GitHub remote → no cloud seat; local reviewers only, and say so.
- No git repo or no remote → skip phase 3 and say so.
- `coderabbit:code-reviewer` errors (for example an unavailable model) → rerun that review with a `general-purpose` subagent and say so.
- A subagent dies on a quota or billing error (a 403, for example) → do not retry it; say that pass did not run and continue with the remaining checks.

## Resources

- `references/cloud-review.md` — cloud reviewer agents, session creation, token handling, polling.
- `references/reviewer-briefs.md` — briefs for the local lenses, the cloud reviewers and the second opinion, plus the finding format.
