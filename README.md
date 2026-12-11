# skills

Agent skills that sit in front of an irreversible step. Each one forces a decision
to be made and recorded *before* the thing that makes it expensive to change your
mind: writing the spec, writing the code, merging, shipping.

Built on the [Agent Skills](https://agentskills.io) open standard, so they work in
any coding agent that reads a `SKILL.md` folder.

## Index

| Skill | Stops you from |
| --- | --- |
| [grill-me-till-prd](skills/productivity/grill-me-till-prd) | Building from a one-line prompt. Interrogates the idea one question at a time, then writes the decisions to a PRD. |
| [risky-changes](skills/engineering/risky-changes) | Landing a change with real blast radius without a checked assumption list, a measured baseline, a rollback path and a go/no-go. |
| [build-review-ship](skills/engineering/build-review-ship) | Shipping on your own review. Builds, then routes the diff through independent reviewers with scored findings and approval gates. |

## The Pragmatic Programmer set

Fourteen skills extracted from Andrew Hunt and David Thomas, *The Pragmatic
Programmer* (Addison Wesley, 1999). Unlike the three above, these do not sit in
front of an irreversible step — they are working toolkits: named frameworks, the
test that detects a violation, and the remedy that follows. Every one carries
`disable-model-invocation: true`, so it runs only when you ask for it.

| Skill | What it gives you |
| --- | --- |
| [expert-debugging](skills/expert-programmer/expert-debugging) | The book's full debugging procedure and checklist: mindset, reproduction, visualising and tracing the data, rubber ducking, process of elimination, and proving the cause rather than assuming it. |
| [design-by-contract](skills/expert-programmer/design-by-contract) | Preconditions, postconditions and invariants; crash early; assertive programming; when an exception is genuinely exceptional; balancing resources. |
| [tracer-bullets-and-prototypes](skills/expert-programmer/tracer-bullets-and-prototypes) | Tracer code versus prototyping, what to prototype and how not to, and when a domain language is warranted. |
| [expert-estimating](skills/expert-programmer/expert-estimating) | The five-step estimating model, what to say when asked for an estimate, iterating the schedule with the code, plus O() notation and testing your estimates. |
| [ruthless-testing](skills/expert-programmer/ruthless-testing) | Design to test, the six things to test, regression and test data, testing the tests with saboteurs, state coverage over code coverage, and finding bugs once. |
| [refactoring-discipline](skills/expert-programmer/refactoring-discipline) | When to refactor, how to take it in small verified steps, and the good-enough stopping rule that keeps refactor-early from running forever. |
| [dry-orthogonality-review](skills/expert-programmer/dry-orthogonality-review) | The four kinds of duplication and how each arises, the orthogonality test, and reversibility — there are no final decisions. |
| [decoupled-architecture](skills/expert-programmer/decoupled-architecture) | The Law of Demeter, configure don't integrate, abstractions in code and details in metadata, temporal coupling and design for concurrency, views versus models, blackboards. |
| [requirements-digging](skills/expert-programmer/requirements-digging) | Dig for requirements rather than gather them, keep a project glossary, find the box rather than thinking outside it, and stay sceptical of formal methods. |
| [expert-toolchain](skills/expert-programmer/expert-toolchain) | Plain text, the shell, one editor well, always source control, text-manipulation languages, code generators, ubiquitous automation. |
| [expert-teams](skills/expert-programmer/expert-teams) | Organise around functionality rather than job functions, no broken windows, boiled frogs, and knowing when to stop adding paint. |
| [expert-delivery](skills/expert-programmer/expert-delivery) | Build documentation in rather than bolting it on, treat English as just another programming language, gently exceed expectations, sign your work. |
| [expert-craft](skills/expert-programmer/expert-craft) | Care about your craft, take responsibility, be a catalyst for change, keep a knowledge portfolio, and communicate with intent. |
| [expert-programmer](skills/expert-programmer/expert-programmer) | The whole book as a browsable library: eight chapter files, all seventy Tips, a glossary, patterns and a one-page cheatsheet. |

## Install

A skill is just a folder. Copy it where your agent looks:

```bash
git clone --depth 1 https://github.com/Gordonatsu/skills.git
cp -r skills/skills/productivity/grill-me-till-prd ~/.qoder/skills/
cp -r skills/skills/expert-programmer/expert-debugging ~/.qoder/skills/
```

Claude Code reads the same folders from `~/.claude/skills/`. On Windows the Qoder
path is `C:\Users\<you>\.qoder\skills\`. Restart the session or run `/skills reload`
after copying.

## Layout

```
skills/
├── productivity/
│   └── grill-me-till-prd/
├── engineering/
│   ├── build-review-ship/
│   └── risky-changes/
└── expert-programmer/
    ├── expert-debugging/
    ├── expert-estimating/
    ├── expert-craft/
    ├── expert-teams/
    ├── expert-delivery/
    ├── expert-toolchain/
    ├── expert-programmer/
    ├── design-by-contract/
    ├── tracer-bullets-and-prototypes/
    ├── ruthless-testing/
    ├── refactoring-discipline/
    ├── dry-orthogonality-review/
    ├── decoupled-architecture/
    └── requirements-digging/
```

One directory per skill, named after the skill. `SKILL.md` is the entry point; a
skill may also carry `references/`, `scripts/` or `assets/` beside it.

## Lineage

`grill-me-till-prd` extends Matt Pocock's [`grill-me`](https://github.com/mattpocock/skills)
with a PRD output convention, a fifteen-section document anatomy and an explicit rule
for handling "I don't know" answers.

The fourteen skills under `skills/expert-programmer/` are extracted from Andrew Hunt and
David Thomas, *The Pragmatic Programmer* (Addison Wesley, 1999, first edition).
Framework names, tests and Tip wording are the authors' own; the examples are
modernised, because the book's are 1999-era (CORBA, EJB, Perl, Java 1.x). Each
reference file cites the section and Tip number it came from, so anything can be
traced back to the book.
