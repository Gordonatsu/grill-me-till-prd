---
name: dry-orthogonality-review
description: Audit duplicated knowledge and broken orthogonality. Use when a change keeps rippling, the same rule lives in two places, or an irreversible decision is being locked in.
disable-model-invocation: true
---

# DRY and Orthogonality Review

Two axes, one review. **DRY** minimises duplication *within* a system;
**orthogonality** reduces interdependency *among* components. Run it against a module,
a diff or a codebase, in order, reporting findings with file and line.

## 1. Name the knowledge, then count its representations

**Tip 11.** *Every piece of knowledge must have a single, unambiguous, authoritative
representation within a system.*

**Knowledge, not text.** Two identical lines may be two different facts (fine); two
differently-shaped lines may be one fact (not fine). The test: **if this fact changes,
how many places must I edit?** The question is never whether you'll remember to change
them all — it's when you'll forget.

## 2. Classify every duplication; the kind determines the fix

| Kind | How it arises | Fix |
|---|---|---|
| **Imposed** | The environment seems to require it | Generate one representation from the other, **actively, every build** — a one-time conversion just restarts the duplication |
| **Inadvertent** | Nobody noticed | Normalise against the underlying business model |
| **Impatient** | Copying looked easier | Discipline: pay the time up front |
| **Interdeveloper** | Parallel teams, undetected for years | Communication, clear ownership, a project librarian |

**Imposed** covers the mechanical cases: the same structure in two languages, classes
mirroring a DB schema (generate from the online schema or its metadata), docs plus code
(keep low-level knowledge *in* the code so comments stay high-level — untrustworthy
comments are worse than none; or generate tests/docs from the authoritative source), and
interface/implementation split by the language itself. That last one has no clean fix;
its consolation is that a disagreeing header fails to compile. Never duplicate a
function's header comment across both files.

**Inadvertent** has two shapes. *Same attribute on two objects* — a truck has a driver,
a route has a driver, Sally calls in sick, which record changes? Normalise: is there a
third object knitting driver, truck and route together? *Mutually dependent fields* — a
`Line` with `start`, `end` and `length`; length is derived, so make it calculated.

**The one sanctioned violation is performance** (caching an expensive computation), and it
comes with a rule: **localise the impact** so the violation is invisible outside the
class. That is why attributes should be read and written through accessors — it leaves
room to add caching later.

**Impatient** tells you to catch it in the moment: about to copy a routine and tweak it,
about to inline a literal because the header change rebuilds everything, about to fork a
library class. You are saving seconds to lose hours.

**Interdeveloper** is the hardest and the most expensive — one audit found over 10,000
programs each carrying its own Social Security validation. High level: clear design, a
strong technical lead, understood division of responsibility. Module level: anything that
falls between ownership areas gets built repeatedly. So hold forums that keep a written
history, appoint a **project librarian**, keep a central home for utilities and scripts
in the tree, and read each other's code — informally or in review. You are not snooping,
you are learning, and the access is reciprocal.

## 3. Make it easy to reuse

**Tip 12.** Foster an environment where finding and reusing is easier than writing.
**If it isn't easy, people won't.** One command to find it, one place to put it, one
owner. If "where would a date-parsing helper live?" gets the answer "I don't know", you
are about to get a second one.

## 4. Test for orthogonality

**Tip 13.** Two things are orthogonal if changing one does not affect the other. Make
components **self-contained**: independent, single-purpose, cohesive. Then ask —

> *If I dramatically change the requirements behind one function, how many modules are
> affected?* In an orthogonal system the answer is **one.**

Moving a button must not require a schema change; adding help must not touch billing.
Then apply the real-world test: **don't rely on properties you can't control** — using a
telephone number as a customer ID breaks the day area codes get reassigned.

You get localised change (write, test, then forget a component), reuse of components your
authors never imagined, and an arithmetic bonus: orthogonal components combining M and N
behaviours give M × N; overlapping ones give less. You also get reduced risk — a sick
module is contained and easy to excise, and third-party and platform coupling stays
isolated to a small part of the build.

| Area | What to check |
|---|---|
| **Teams** | Separate infrastructure from application, divide by function, then adjust to your people. **Measure: how many people must attend a discussion of each requested change?** More means less orthogonal. |
| **Design** | Layers, each using only abstractions from layers below — implementations change without touching callers, and runaway dependencies are contained. |
| **Toolkits** | Does it impose changes on your code that shouldn't be there? Transparent persistence is orthogonal; requiring special object creation is not. Cross-cutting concerns declared as metadata keep app code clean. |
| **Coding** | Step 5. |
| **Testing** | **Building a unit test is itself an orthogonality test** — if compiling one drags in a large share of the system, that module is not decoupled. Fix locality is another: does one change fix everything, or do mysteries appear? Tag fixes on check-in and report files-affected-per-fix monthly. |
| **Documentation** | Content and presentation are the axes; style sheets and macros let you restyle dramatically without touching content. |

## 5. Hold orthogonality while you code

Every line you write can reduce it. Keep monitoring the larger context or you will
re-express existing knowledge somewhere else.

- **Write shy code.** Reveal nothing unnecessary, depend on no other module's
  implementation, try the Law of Demeter — and if you need an object's state changed,
  ask the object to do it.
- **Avoid global data.** Each reference ties you to every other sharer, even read-only
  globals, which bite the day you go multithreaded. Pass context explicitly: constructor
  parameters in OO, a context structure elsewhere. **Be careful with singletons** — used
  as global variables they create unnecessary linkage.
- **Avoid similar functions.** A family sharing entry and exit code around a different
  central algorithm is a structural symptom — the duplicate code is the symptom, not the
  disease. Look at Strategy.

Being constantly critical this way *is* refactoring.

## 6. Check reversibility

**Tip 14 — there are no final decisions.** Every critical decision narrows the target
reality; stack enough of them and the target is so small that when it moves, you miss by
a lot. **Write decisions in sand, not stone.** If you lean hard on a fact you can almost
guarantee it will change — the vendor gets bought out, you cannot hire for the technology,
requirements and hardware outrun the build.

Run four swap tests:

- **Vendor** — if the database is abstracted as "persistence as a service", you can change
  horses midstream. If its calls are entangled everywhere, you cannot.
- **Deployment** — client-server to stand-alone is a deployment issue and should take days.
  Longer means you did not design for reversibility. Both directions count.
- **Platform** — a particular OS version: hard to support others, or trivial? Poor
  encapsulation, high coupling and hard-coded parameters make it impossible.
- **Configuration** — support stand-alone, client-server and n-tier by editing a config
  file, if you think about it up front.

Normally a third-party product hides behind a well-defined abstract interface — it has
always been possible. When it genuinely cannot, put the requirement in metadata and let an
automatic mechanism insert the statements. **Whatever you use, make it reversible: what is
added automatically can be removed automatically.**

## Output

For each finding:

- **Location** — file and line, or module boundary.
- **Axis** — duplication (which of the four kinds), orthogonality (which area), or reversibility.
- **The knowledge or coupling**, in one sentence.
- **Fix** — the specific technique above, or "board it up" if not now.
- **Ripple** — how many other places must change today if this one does.

**Whole-system verdict:** if every change seems to break four unrelated things, the design
and the code are not orthogonal. It is time to refactor.

Read `references/duplication.md` when classifying an awkward duplication or setting up the
reuse infrastructure, and `references/orthogonality-and-reversibility.md` when arguing the
benefits to a team or working a reversibility test through a specific architecture.

## References

- `references/duplication.md` — DRY in depth, the four kinds and their techniques, making reuse easy, with source citations.
- `references/orthogonality-and-reversibility.md` — orthogonality's productivity and risk cases, application across teams/design/toolkits/coding/testing/docs, and reversibility, with source citations.
