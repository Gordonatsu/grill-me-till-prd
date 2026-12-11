---
name: tracer-bullets-and-prototypes
description: Choose between a skeleton you keep and a throwaway you learn from. Use at the start of a build, when requirements are vague, or when a risky unknown needs settling before you commit.
disable-model-invocation: true
---

# Tracer Bullets, Prototypes and Domain Languages

Three ways to make being wrong cheap. They are not interchangeable — the code you expect to
keep differs, so choose deliberately. Prototyping is the reconnaissance that happens before
a single tracer bullet is fired.

| | Tracer bullet (Tip 15) | Prototype (Tip 16) | Domain language (Tip 17) |
|---|---|---|---|
| Goal | Prove the system hangs together end to end | Answer a few specific questions | Make the code speak how the problem is spoken |
| Code | Lean but complete — **you keep it** | **Disposable** | You keep the language; the parser is yours |
| Contains | All the error checking, structure, docs and self-checking of production code | Wrong results, no error handling, no docs | Domain vocabulary, syntax, validation |
| Use when | You need to know how the whole application fits together | One aspect carries risk or is unproven | Users state rules in crisp, bounded sentences |

## 1. Fire tracer bullets to find the target

**Tip 15.** Two ways to shoot a machine gun in the dark: calculate range, elevation and
azimuth, model the environment, and hope — or use ammunition that leaves a visible trail so
you see the miss and adjust. Use tracer code when you are not certain of the target: vague
requirements, unfamiliar algorithms or libraries, an environment that will change before you
finish.

1. Build the framework end to end — front end, the libraries representing the domain
   objects, the structure that converts between them.
2. Wire every component with trivial but *real* implementations: a query that lists all rows
   in a table, first-come-first-served packing, a simple working UI.
3. Verify the whole path: UI talks to libraries, libraries serialise and unserialise, the
   server actually generates the target query.
4. Show it. Then add functionality by growing each component **in parallel** — a new query
   type in the UI means the library grows and query generation gets more sophisticated.

**Tracer code is not disposable.** You write it for keeps; it simply is not fully
functional. Payoffs: users see something working early and tell you how close each iteration
lands; developers get a structure instead of a blank page; you have an integration platform,
so you integrate daily instead of in one big bang; a sponsor demo always exists; progress is
measurable instead of "95% complete" every week.

Expect the first shots to miss — "that's not what I meant", data unavailable where you need
it, performance problems looming. A small body of code has low inertia: adjust aim rather
than defending the first answer.

## 2. Prototype to learn

**Tip 16.** The value is the lessons, not the code. Prototypes need not be code at all:
Post-it notes for workflow and application logic, a whiteboard drawing or nonfunctional
mock-up for a UI.

Build one for anything carrying risk, anything untried or critical to the final system,
anything you are not comfortable with: **architecture, new functionality in an existing
system, structure or contents of external data, third-party tools or components, performance,
user interface design.**

| You may ignore | Meaning |
|---|---|
| **Correctness** | Dummy data where appropriate |
| **Completeness** | One preselected input, one menu item |
| **Robustness** | Stray off the path and it crashes — that's fine |
| **Style** | Little or no commenting and documentation |

Implement in a language *higher-level* than the rest of the project so you can defer details,
including data types, and script low-level pieces into new configurations. Exception:
investigating **absolute** rather than relative performance forces you close to the target
language.

An architecture prototype needs no particularly functional modules — a whiteboard, index cards
or Post-its may suffice. Look for how the system hangs together: are the responsibilities of
major components defined and appropriate; are their collaborations defined; is coupling
minimised; can you spot potential duplication; are interface definitions and constraints
acceptable; **does every module have an access path to the data it needs during execution,
and have it when it needs it?** The last question generates the most surprises and the most
valuable results.

**Say the code is disposable before you start.** Prototypes mislead by looking complete, and
sponsors will deploy the balsa-wood car into rush-hour traffic. If your culture would misread
the purpose, use a tracer bullet instead and you keep a solid framework. If you find yourself
unable to give up details, ask whether you are prototyping at all.

## 3. Program close to the problem domain

**Tip 17.** Languages shape how you think about a problem, and the domain's language suggests
a solution back. Write code in the vocabulary of the application; sometimes go further and
program in its syntax and semantics. When users say things like *"listen for transactions
defined by ABC Regulation 12.3 on a set of X.25 lines, translate them to format 43B,
retransmit on the satellite uplink, store for analysis"*, invent a mini-language that
expresses exactly that:

```
From X25LINE1 (Format=ABC123) {
    Put TELSTAR1 (Format=XYZ43B);
    Store DB;
}
```

It need not be executable at first — a specification is enough; implementing it makes the
specification executable. A new requirement ("negative balances aren't stored, echo them in
the original format") becomes a small edit, not a recompile. End users are not expected to
program in it; you are working closer to their domain.

**The application has many users** — the end user, plus operations staff, configuration and
test managers, support and maintenance programmers, and future developers. Each has a problem
domain you can build a language for.

Writing in the domain also lets you report domain-specific errors: not
`Syntax error: undeclared identifier` but
`"AB123" is not a format. Known formats are ABC123, XYZ43B, PDQB, and 42.`

Three implementation routes, in rising effort:

- **Line-oriented, easily parsed** — the common case: `switch` statements or regexes in a
  scripting language, designed so adding a command stays simple.
- **Formal syntax** — define it in BNF first; converting the grammar into parser-generator
  input is then trivial.
- **Extend an existing language** — embed a scripting language and write in domain terms.

Two axes to place a language on. **Data languages** emit a structure the application consumes
(mail-transport config, a resource file describing menus and widgets); **imperative
languages** execute, carrying statements and control flow — script a legacy screen-scraping
interaction so a moved field changes a high-level description instead of low-level code.
**Stand-alone** languages generate artifacts, including metadata, and the program never sees
the source: invent one schema language and emit SQL, application types and web pages from it.
**Embedded** languages execute inside the running app, so behaviour changes without compiling.

A richer grammar costs implementation time and buys **extendibility and maintenance**. Parsing
a "real" language is harder to write but far easier to read and extend, and languages too
simple to parse tend to be cryptic. Applications outlive their expected lifetimes, so adopt
the readable language up front — the effort returns many times over in support cost.

## Checklist

- [ ] The choice is deliberate: keep-the-skeleton (tracer) or throw-away-to-learn (prototype).
- [ ] Everyone who will see the code knows a prototype is disposable and cannot be completed.
- [ ] The tracer bullet runs end to end on real, trivial implementations before any feature deepens.
- [ ] Every module's access path to the data it needs is checked, not assumed.
- [ ] A user sentence that repeats verbatim is a candidate for a mini-language.
- [ ] If the language generates artifacts rather than being read by the app, generation runs in the build.

## Output

State which of the three you recommend, in one line, and what it settles: the integration
path, the named risk, or the vocabulary. For a prototype, list **the questions it must answer**
and everything that gets thrown away. For a tracer bullet, name the end-to-end path the first
shot traverses. For a domain language, give three lines of sample syntax and one requirement
that becomes an edit rather than a recompile. If the answer is "none of these", say what
uncertainty you would settle instead.

Read `references/prototypes.md` when the prototype's scope or audience is contested, and
`references/domain-languages.md` when you are choosing a grammar or deciding whether the
language is read by the app or generates it.

## References

- `references/tracer-bullets.md` — Tip 15 in depth: the machine-gun analogy, the procedure, the five advantages, what to do when the shots miss.
- `references/prototypes.md` — Tip 16: targets, ignorable details, architectural prototypes, the expectations you must set.
- `references/domain-languages.md` — Tip 17: worked mini-language, implementation routes, data vs imperative, stand-alone vs embedded, the maintenance trade-off.
