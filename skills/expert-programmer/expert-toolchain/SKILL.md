---
name: expert-toolchain
description: Build a toolchain that multiplies everything else. Use when setting up an environment, a task is repetitive, knowledge is duplicated across formats, or a process depends on someone remembering steps.
disable-model-invocation: true
---

# The Toolchain

Your base material is **knowledge** — requirements, designs, tests, documents. A
toolchain that multiplies it rests on seven habits, in dependency order: plain
text makes knowledge machine-readable, the shell makes it composable, one editor
makes it fast to change, source control makes it safe to change, a text language
and code generators make it cheap to reproduce, and automation makes all of that
run without you remembering.

## 1. Keep knowledge in plain text

**Tip 20.** Printable characters a person can read directly — not unstructured:
XML, SGML and HTML are plain text. Prefer `DrawingType=UMLActivityDrawing` and
`myprop.uses_menus=FALSE` over `0010010101110101` or `Fieldl9=467abe`; plain text
sits a level above a binary encoding derived from the implementation.

**Why binary hurts:** the context needed to read the data lives somewhere else, so
you have artificially divorced data from meaning. It may as well be encrypted.
Plain text is self-describing and independent of the application that wrote it.

**The two drawbacks, honestly:** more space, and more CPU to interpret. For
satellite telemetry or a database's internal store that may be unacceptable — but
even then, keep **metadata about the raw data** in plain text.

**Security objections are misplaced.** Binary is more obscure, never more secure.
If users must not see passwords, encrypt them; if they must not edit parameters,
put a secure hash of the values in the file as a checksum.

Three benefits: insurance against obsolescence, leverage, easier testing.

## 2. Use the power of command shells

**Tip 21.** Pipes let you combine tools in ways their authors never intended. GUIs
win on WYSIWYG and lose on **WYSIAYG — what you see is all you get**: they are
boxed in by their designers, and you routinely need to go further.

Reach for the shell for ad hoc questions — files newer than the makefile, sources
referencing a package, every unique import:

```
find . -name '*.c' -newer Makefile -print
find . -name '*.java' -mtime +7 -print | xargs grep 'java.awt'
grep '^import ' *.java | sed -e's/.*import *//' -e's/;.*$//' | sort -u >list
```

Terse, but because commands compose into scripts, the recurring ones become
automatable — which is the whole point of §7.

## 3. Use a single editor well

**Tip 22.** One editor for **all** text: code, docs, memos, sysadmin. Otherwise you
get a modern Babel — IDE editor for code, office suite for docs, another for mail,
different keys again at the prompt. Typing a key ten times to reach line start
isn't proficiency; the keystrokes should be a reflex, the editor an extension of
your hand.

Three baseline abilities:

| Ability | Meaning |
|---|---|
| **Configurable** | Fonts, colours, window sizes, keybindings. Keystrokes beat mouse and menus because hands never leave the keyboard. |
| **Extensible** | Not obsolete when a new language ships; integrates with your compiler environment and can be taught new formats. |
| **Programmable** | Macros or a scripting language for multistep tasks. |

Worth having: syntax highlighting, auto-completion, auto-indent, boilerplate,
help-system tie-in, compile and debug hooks. Highlighting is not cosmetic — a
mistyped keyword jumps out long before the compiler says so.

## 4. Always use source code control

**Tip 23.** Always. Single-person team, one-week project, throwaway prototype, and
**not even source code**: documentation, vendor memos, build files, the shell
script that burns the release master. It is a project-wide undo key.

A good system answers: who changed this line, what differs from last week, how many
lines changed this release, which files churn most — invaluable for bug tracking,
audit, and quality. It also gives you reproducible releases and branches, so fixes
ship to clients without shipping code under development.

**The underrated payoff is automatic, repeatable builds:** the build pulls source
itself, runs unattended overnight, runs regression tests, and nobody remembers to
copy anything into a build area. If the team refuses, keep a private repository
anyway — it answers "what did you do to the xyz module?" and "what broke the
build?", and it is the strongest argument for getting management to adopt one.

## 5. Learn a text manipulation language

**Tip 28.** Shells, editors and debuggers are chisels and planes — one or two jobs
each. When a transformation is outside them you need a general-purpose text tool.
Text languages are the router table of the trade: noisy, brute-force, unforgiving,
and extraordinarily powerful in practiced hands.

The reason to invest is the **multiplication factor**: utilities and prototypes
that would take five to ten times as long in a conventional language. That is what
makes experimentation affordable — **30 minutes on a crazy idea beats five hours.**
A day automating a core part of the project is a good trade; a week is not.

## 6. Write code that writes code

**Tip 29.** Woodworkers build a jig. Two kinds, and the distinction matters:

- **Passive** — run once, output is freestanding and thereafter edited, compiled and
  committed like any source. Good for new-file templates, copyright and comment
  boilerplate, one-off format conversions, precomputed lookup tables. Saves typing;
  accuracy is optional, because you choose the split between generator effort and
  cleanup effort.
- **Active** — run every time the output is needed, usually from a control file or
  schema. The output is disposable. **Active generation is a necessity for DRY**,
  not a convenience: one representation of a fact, expanded into every form the
  application needs.

Whenever two environments must share information, prefer an active generator: hand-
mirrored schema structures put the same knowledge in two places, and dropping a
column may produce no compile error at all. Generate from the schema and the field
simply stops existing, so higher code fails to compile — **you catch it at compile
time instead of in production.** Only works if generation is part of the build (§7).

Generators stay simple because the parser is the hard part: keep the input format
plain, and emitting is print statements. They also needn't emit code — HTML, XML,
config, any text consumed elsewhere.

## 7. Don't use manual procedures

**Tip 61.** A Model-T needed two pages to start; a modern car needs a key. A person
following instructions can flood the engine, an automatic starter cannot. Computing
is still at the Model-T stage, and manual procedures leave consistency to chance —
worse, they are open to interpretation, so the same procedure runs differently on
every machine.

**A script runs the same instructions in the same order every time, and it can go
under source control**, so you can diff the procedure itself when someone says "but
it used to work."

The goal is an **automatic, unattended, content-driven workflow** — not a script you
remember to run. Use `cron`/`at` for nightly builds, backups and maintenance. Use
makefiles even inside an IDE, because they give you hooks to generate code and run
regression tests. **Check out, build, test and ship with a single command.**

Full build means the full build runs *all* available tests, so a failure points at
today's change rather than a change from three months ago. A final/shipping build
differs — lock or tag the repository, flip optimisation and debug flags via a
separate target — and **if it compiles differently, you must retest against it from
scratch.**

Generate internal web content automatically from checked-in code and docs; a stale
site is worse than none, and the browser view is just a *view*. Automate approval
paperwork with a status marker per file and a script that finds what needs review.

**The cobbler's children have no shoes.** Tool developers routinely use the worst
tools. You already hold the raw materials — scheduler, make, a scripting language,
page and code generators, test harnesses.

## Automation audit

- [ ] Every recurring procedure exists as a script, not a wiki page.
- [ ] Those scripts are under source control.
- [ ] One command checks out, builds, tests and packages.
- [ ] Code generation runs as part of the build, not on request.
- [ ] The nightly build runs the entire test set, not a subset.
- [ ] A final build target exists and retests from scratch.
- [ ] Internal site content is generated, never hand-edited.
- [ ] Nothing depends on a person remembering to run it.

## Output

State, per habit 1–7: **adopted**, **partial** or **missing**, and name the concrete
cost you are paying — the duplicated fact, the manual step, the stale artefact.

Then rank the gaps by **multiplication factor**: how many future tasks each fix
removes, not how much the task costs today. Prefer the change that makes a class of
work automatic over the one that speeds up a single task. Do not recommend a new
tool until you have said which existing habit it deepens — a fifth editor or a
second shell is almost always a regression on §3.

## References

- `references/plain-text-and-shell.md` — Tips 20–21 in depth, including the drawbacks, the lowest-common-denominator argument and worked pipelines.
- `references/editor-and-version-control.md` — Tips 22–23: the three abilities, productivity notes, what an SCCS answers, branching, and the private-repository fallback.
- `references/text-manipulation-and-generators.md` — Tips 28–29: the router analogy, six worked applications, passive vs active generators, database and cross-language cases.
- `references/ubiquitous-automation.md` — Tip 61: cron scheduling, makefile code generation, regression tests, recursive-make caveats, the four build steps, final builds, web generation, approval markers, the cobbler's children.
