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
| [build-review-ship](skills/engineering/build-review-ship) | Shipping on your own review. Builds, then routes the diff through independent reviewers with scored findings and approval gates. Security-sensitive paths auto-route to a hostile auditor. |

## The Pragmatic Programmer set

Twelve skills extracted from Andrew Hunt and David Thomas, *The Pragmatic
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
| [expert-toolchain](skills/expert-programmer/expert-toolchain) | Plain text, the shell, one editor well, always source control, text-manipulation languages, code generators, ubiquitous automation. |
| [expert-teams](skills/expert-programmer/expert-teams) | Organise around functionality rather than job functions, no broken windows, boiled frogs, and knowing when to stop adding paint. |
| [expert-delivery](skills/expert-programmer/expert-delivery) | Build documentation in rather than bolting it on, treat English as just another programming language, gently exceed expectations, sign your work. |
| [expert-craft](skills/expert-programmer/expert-craft) | Care about your craft, take responsibility, be a catalyst for change, keep a knowledge portfolio, and communicate with intent. |

## The Security Engineering set

Fourteen skills extracted from Ross Anderson, *Security Engineering* (Wiley, 3rd
edition, 2020). Unlike the two sets above these are review instruments: each one
walks a design or a codebase against the failure modes that have actually broken
systems, and names the assumption each failure breaks.

They carry no `disable-model-invocation`, so the main agent and a reviewing agent
can both reach them. Nine carry a `references/` folder for the attack catalogues
and case studies; the other five are single files. None cite the book — they are
written as operational procedures, not as annotated extracts.

They are meant to be routed to rather than loaded wholesale. A separate
*Security Auditor* agent — instructions in a coding agent's custom-agent definition,
not a skill in this repo — keeps a domain table that names which of these to open for
which kind of review, and loads only what the scope justifies. Chapters 27.5 and 28.2–28.3
did not become skills: that material is process rather than instrument, so it lives as
`skills/engineering/build-review-ship/references/security-lifecycle.md`.

| Skill | What it gives you |
| --- | --- |
| [security-design-frame](skills/security-expert/security-design-frame) | The four-pillar frame — policy, mechanism, assurance, incentive — plus the opponent taxonomy, for judging whether a control is real or theatre. |
| [protection-goal-prioritisation](skills/security-expert/protection-goal-prioritisation) | What to protect and how much: risk registers and their politics, ALE guesswork, insurance and correlated risk, error budgets, the zero-CVE fallacy. |
| [usable-security-review](skills/security-expert/usable-security-review) | Audits auth flows for the ways they fail through their users: recovery, entry, storage, retry handling, phishing exposure, hazardous defaults, confirmation fatigue. |
| [auth-protocol-review](skills/security-expert/auth-protocol-review) | Replay, reflection, middleperson, message manipulation, chosen-protocol and environment-change attacks, plus freshness, identity binding and key management. |
| [crypto-usage-review](skills/security-expert/crypto-usage-review) | Mode and primitive selection, unsafe library defaults, integrity coverage, key sizes and lifetimes, and what FDE, HSMs, enclaves and blockchains actually deliver. |
| [access-control-review](skills/security-expert/access-control-review) | Policy models, mechanism classes, reference-monitor properties, and the failure catalogue from memory safety to confused deputy to environmental creep. |
| [distributed-failure-review](skills/security-expert/distributed-failure-review) | Stale security state, mis-ordered updates, deadlock, non-convergence, time as an attack surface, recovery versus finality, and the ten naming principles. |
| [inference-control-review](skills/security-expert/inference-control-review) | Whether "anonymised" data really is: re-identification, database reconstruction, active attacks, and when differential privacy is and is not the answer. |
| [ledger-integrity-design](skills/security-expert/ledger-integrity-design) | Double-entry invariants, the Clark-Wilson model, dual control versus functional separation, prevent-detect-recover, and insider fraud patterns. |
| [dual-control-design](skills/security-expert/dual-control-design) | Shared-control and threshold schemes, delegation and succession rules, collusion, compulsion, and maintenance paths that do not leak the unlock code. |
| [biometric-system-review](skills/security-expert/biometric-system-review) | Verification versus identification statistics, error-rate trade-offs, recordings and freshness, population variation, collusion, compulsion, and the template-privacy claim. |
| [side-channel-review](skills/security-expert/side-channel-review) | Timing, power, cache, glitching, microarchitectural, acoustic, optical, sensor and social channels — with the defences and how much each is worth. |
| [privacy-and-data-protection](skills/security-expert/privacy-and-data-protection) | Purpose and legal basis, sensitive categories, retention and deletion, context boundaries, inference beyond what was collected, and the forensic consequences of logging. |
| [dependability-metrics](skills/security-expert/dependability-metrics) | What testing can and cannot buy, the attacker-defender asymmetry, process assurance, the milk-or-wine question, and support lifetime as a security property. |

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
├── expert-programmer/
│   ├── expert-debugging/
│   ├── expert-estimating/
│   ├── expert-craft/
│   ├── expert-teams/
│   ├── expert-delivery/
│   ├── expert-toolchain/
│   ├── design-by-contract/
│   ├── tracer-bullets-and-prototypes/
│   ├── ruthless-testing/
│   ├── refactoring-discipline/
│   ├── dry-orthogonality-review/
│   └── decoupled-architecture/
└── security-expert/
    ├── security-design-frame/
    ├── protection-goal-prioritisation/
    ├── usable-security-review/
    ├── auth-protocol-review/
    ├── crypto-usage-review/
    ├── access-control-review/
    ├── distributed-failure-review/
    ├── inference-control-review/
    ├── ledger-integrity-design/
    ├── dual-control-design/
    ├── biometric-system-review/
    ├── side-channel-review/
    ├── privacy-and-data-protection/
    └── dependability-metrics/
```

One directory per skill, named after the skill. `SKILL.md` is the entry point; a
skill may also carry `references/`, `scripts/` or `assets/` beside it.

## Lineage

`grill-me-till-prd` extends Matt Pocock's [`grill-me`](https://github.com/mattpocock/skills)
with a PRD output convention, a fifteen-section document anatomy and an explicit rule
for handling "I don't know" answers.

The twelve skills under `skills/expert-programmer/` are extracted from Andrew Hunt and
David Thomas, *The Pragmatic Programmer* (Addison Wesley, 1999, first edition).
Framework names, tests and Tip wording are the authors' own; the examples are
modernised, because the book's are 1999-era (CORBA, EJB, Perl, Java 1.x). Each
reference file cites the section and Tip number it came from, so anything can be
traced back to the book.

The fourteen skills under `skills/security-expert/` are extracted from Ross
Anderson, *Security Engineering* (Wiley, 3rd edition, 2020). Framework names —
the four-pillar frame, Clark-Wilson, the lattice model, the naming principles —
are the author's own, as are the attack and failure names. They carry no source
citations by design: each skill is written as an operational procedure the agent
runs, not as an annotated extract, so the book stays the reference rather than the
skill.
