# skills

Agent skills that sit in front of an irreversible step. Each one forces a decision
to be made and recorded *before* the thing that makes it expensive to change your
mind: writing the spec, writing the code, merging, shipping.

Built on the [Agent Skills](https://agentskills.io) open standard, so they work in
Claude Code, Qoder, and any agent that reads a `SKILL.md` folder.

## Index

| Skill | Stops you from |
| --- | --- |
| [grill-me-till-prd](skills/productivity/grill-me-till-prd) | Building from a one-line prompt. Interrogates the idea one question at a time, then writes the decisions to a PRD. |
| [risky-changes](skills/engineering/risky-changes) | Landing a change with real blast radius without a checked assumption list, a measured baseline, a rollback path and a go/no-go. |
| [build-review-ship](skills/engineering/build-review-ship) | Shipping on your own review. Builds, then routes the diff through independent reviewers with scored findings and approval gates. |

## Install

A skill is just a folder. Copy it where your agent looks:

```bash
git clone --depth 1 https://github.com/Gordonatsu/skills.git
cp -r skills/skills/productivity/grill-me-till-prd ~/.qoder/skills/
```

Claude Code reads the same folders from `~/.claude/skills/`. On Windows the Qoder
path is `C:\Users\<you>\.qoder\skills\`. Restart the session or run `/skills reload`
after copying.

## Layout

```
skills/
├── productivity/
│   └── grill-me-till-prd/
└── engineering/
    ├── build-review-ship/
    └── risky-changes/
```

One directory per skill, named after the skill. `SKILL.md` is the entry point; a
skill may also carry `references/`, `scripts/` or `assets/` beside it.

## Lineage

`grill-me-till-prd` extends Matt Pocock's [`grill-me`](https://github.com/mattpocock/skills)
with a PRD output convention, a fifteen-section document anatomy and an explicit rule
for handling "I don't know" answers.
