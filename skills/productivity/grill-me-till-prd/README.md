# Grill Me Till PRD

A coding-agent skill that interrogates you about an idea, plan, or design — one question at a time — until nothing is left undecided, then writes the decisions into a PRD.

It turns "add offline mode" into an implementable spec by forcing every implicit assumption into an explicit, recorded choice. No more generating a feature from a one-line prompt and discovering the constraints halfway through.

Built on the [Agent Skills](https://agentskills.io) open standard, so it works in Claude Code and any other agent that reads `SKILL.md` folders.

## The problem

Vague requests are where agent output goes wrong. When the spec is thin, the agent fills the gaps with guesses — silently picking a sync strategy, a data model, an error path — and you find out after the code exists. This skill makes the agent surface those decisions *before* it builds, in a form you can answer in one click.

## What it does

- **Asks structured questions only.** Every question goes through the agent's structured-question tool with 2–4 real options, so you pick a path instead of writing a paragraph. Plain-text questions are not allowed.
- **One question per turn.** It waits, restates in 1–2 sentences what your answer settled, then immediately asks the next question.
- **Does its own homework.** Anything readable in the repo — code, docs, prior specs — is investigated before you're asked about it. It never asks you what it could have looked up.
- **Resolves branches, not topics.** A branch counts as settled only when you picked a concrete option, not when it was merely discussed.
- **Handles "I don't know."** A doubtful answer triggers evidence-gathering (what the repo does today, how the problem is normally solved, cited by file path or URL) and a smaller, informed re-ask — never the same question again.
- **Never deadlocks.** If you still can't decide, it proposes a default and labels it an assumption.
- **Delivers a PRD.** Decisions, rationale, scope, and everything still open.

## Flow

1. **Acknowledge and continue** — restate what the answer settled, ask the next question.
2. **Investigate before asking** — read the repo first.
3. **Loop until nothing is undecided** — concrete picks only.
4. **Write the PRD into `prd/`** — save it as `prd/<YYYY-MM-DD>-<feature-slug>.md`, one versioned file per feature, then report the path.

## Example

**You:** "Add offline mode to the notes app."

The agent reads the repo, then asks:

> **How should conflicts resolve when a device reconnects?**
> - Last-write-wins — simple, can silently drop edits
> - Per-field merge — keeps most work, more code
> - Manual review prompt — safest, interrupts the user

You pick. It confirms what that settled, then moves to the next open branch: storage, sync triggers, cache eviction, migration, UI states. When the decision tree closes, you get the PRD.

## Output

Each PRD is written to `prd/<YYYY-MM-DD>-<feature-slug>.md` — one versioned file per feature, named after the feature rather than the session. The document is structured so a new engineer or designer can build and test from it without asking the author anything.

| Section | Content |
| --- | --- |
| Location | `prd/<YYYY-MM-DD>-<feature-slug>.md`, one file per feature, revised in place |
| Document control | PRD ID, version, status, owner, contributors, dates, links to design and tickets |
| Summary | One paragraph: what, for whom, why now, expected outcome |
| Problem & context | The problem with cited evidence — research, tickets, analytics, current code — and why now |
| Goals & metrics | Goals, success metrics with baseline → target, guardrails, explicit non-goals |
| Users & use cases | Segments, jobs-to-be-done, prioritized user stories traced to goals |
| Scope | In scope with the MVP cut line, and explicit out of scope |
| Functional requirements | Numbered, atomic `FR-n` requirements with acceptance criteria and unhappy paths |
| Non-functional requirements | Measurable performance, security, accessibility, i18n, and observability targets |
| UX & design | Screen-by-screen flow and states, key copy, links to designs |
| Technical constraints | Patterns to follow, data/API changes, migrations, flags — not full implementation |
| Analytics | Events, properties, dashboards, and privacy rules |
| Risks | Risk, likelihood, impact, mitigation, owner |
| Dependencies & assumptions | External dependencies in flight, and assumptions the grill surfaced |
| Rollout & launch | Release stages, flag rollout, migration, rollback, launch checklist |
| Open questions | Every unresolved branch with owner and due date |
| Appendix | Decision log for each grill branch, rejected alternatives, glossary |

## Install

Pick the path for how you want to use it:

| Scope | Path | Loads in |
| --- | --- | --- |
| Personal | `~/.claude/skills/grill-me-till-prd/SKILL.md` | Every project on this machine |
| Project | `.claude/skills/grill-me-till-prd/SKILL.md` | Sessions in that repo — commit it so your team gets it |
| Plugin | `<plugin>/skills/grill-me-till-prd/SKILL.md` | Wherever the plugin is enabled |

Other agents use the same layout under their own skills directory.

```bash
# Personal install
mkdir -p ~/.claude/skills/grill-me-till-prd
curl -fsSL "https://raw.githubusercontent.com/Gordonatsu/skills/main/skills/productivity/grill-me-till-prd/SKILL.md" \
  -o ~/.claude/skills/grill-me-till-prd/SKILL.md
```

Or copy it out of the collection:

```bash
git clone --depth 1 https://github.com/Gordonatsu/skills.git /tmp/gordonatsu-skills
cp -r /tmp/gordonatsu-skills/skills/productivity/grill-me-till-prd ~/.claude/skills/
```

### Naming

- The folder name becomes the slash command, so name the folder exactly what you want to type.
- Keep the file named `SKILL.md`. Uppercase variants load on Windows and macOS but break on case-sensitive Linux filesystems.
- The frontmatter uses only `name` and `description`, both part of the Agent Skills spec, so it also passes `package_skill.py` validation and claude.ai skill upload.

## Usage

```
/grill-me-till-prd
```

Or just describe the situation — *"grill me on this before I build it"*, *"stress-test this plan"*, *"turn this into a PRD"* — and the agent loads it from the description.

Point it at whatever you have: a sentence, a rough plan, a design doc, an issue thread.

## Requirements

The skill mandates a structured-question tool for every turn. That is `AskUserQuestion` in Claude Code and Qoder. On an agent without one, either relax that line in `SKILL.md` or accept that questions arrive as plain numbered options — the loop still works, you just type answers instead of clicking.

## Related

A lighter variant that stops at shared understanding without producing a document is a reasonable fork if you only want the interrogation.
