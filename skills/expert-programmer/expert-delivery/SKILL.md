---
name: expert-delivery
description: Treat documentation and release communication as engineering. Use when writing or reviewing comments, standing up project docs, defining "done", or preparing a handover or release note.
disable-model-invocation: true
---

# Documentation, Expectations and Pride

## 1. English is just another programming language

**Tip 67.** Two kinds of documentation: **internal** (source comments, design and test
documents) and **external** (anything shipped or published). Whatever the audience, docs are a
mirror of the code, and where they disagree **the code is what matters** — for better or worse.
Apply every pragmatic principle to docs that you apply to code: DRY, orthogonality, model-view,
automation.

## 2. Build documentation in, don't bolt it on

**Tip 68.** Docs and code are different *views* of one underlying model; the view is all that
should differ. Never let documentation become a second-class citizen banished from the main
workflow.

### Comments

- Comments belong, but **too many is as bad as too few**.
- Say **why** — purpose and goal. The code already shows *how*; restating it is redundant and a
  DRY violation.
- Use them for what cannot live elsewhere: **engineering trade-offs, why the decision was made,
  which alternatives were discarded**.
- Target shape: a module-level header, comments on significant data and type declarations, and a
  brief per-class/per-method note on usage and anything non-obvious. Document parameters only
  when genuinely necessary.
- **Names carry meaning to the brain**, so misleading names are worse than meaningless ones —
  `getData` that writes to disk is the Stroop Effect in your codebase. `foo`, `doit`, `manager`
  and `stuff` say nothing; Hungarian notation is wrong in OO. Spell `connectionPool`, not `cp`:
  you read it hundreds of times and write it a few.
- **Put the author's name in the file** — the owner, not the last editor. Accountability attached
  to source keeps people honest. Let the editor insert copyright and legal boilerplate.

**Never hand-comment what a machine can derive** — it is guaranteed to rot: the list of functions
a file exports (use an analyser), revision history (that is what source control is for), the list
of files this one uses (tools do it more accurately), and the file's own name — if it must appear,
generate it, or a rename silently leaves a lie in the header.

### One model, many views

The canonical DRY violation: a specification lists table columns, separate SQL creates the table,
a record structure holds a row. Same fact three times; change one and two go stale.

1. Choose the **authoritative source** — the spec, a schema tool, or a third thing. That is the model.
2. **Export** it as each view: schema, record structure, forms.
3. Store the document as **plain text with markup** so tooling can extract and reformat.
4. Now the only way to change the schema is to change the document, so spec, schema and code
   cannot disagree, and the work per change is one edit.

If the document is not plain text: write macros that export the tagged sections (or export to
plain text and convert), or make the document subordinate and generate it from another
representation — but then that content must be imported **every time the document prints**, not
once when it is authored.

Technical writers are not a wall to throw material over. Programmers do not get to forsake
pragmatic principles just because someone else types the document; writers should use DRY,
orthogonality, model-view and scripting too.

### Print it or weave it

Any documentation is a snapshot, and paper goes stale the moment it is printed. Publish online
with hyperlinks rather than hunting down paper copies to burn and reprint; **date stamp or version
every page** so readers can tell what is current; never produce multiple formats by cut-and-paste,
because that manufactures independent documents — **presentation must be independent of content**,
so one `<H1>Chapter Title</H1>` becomes a report chapter and a slide title. On large projects use
rich markup identifying every component, keep the source **under source control, and build it with
the nightly build**.

## 3. Gently exceed your users' expectations

**Tip 69.** Implementing the spec exactly is success in an abstract sense, and abstract bills
cannot be spent. Real success is measured against **users' expectations**: below them you failed
no matter how good the deliverable; too far above them you also failed.

Users arrive with a vision that may be incomplete, inconsistent or impossible — and it is theirs,
emotionally invested like the child at Christmas. You cannot ignore it. Find the places where
expectations cannot be met or are too conservative and **say so**; keep their model of what you will
deliver accurate **throughout**; never lose sight of the business problem. "Managing expectations" —
controlling what users are allowed to hope for — is elitist; your role is a common understanding of
the process, the deliverable, and the expectations they have not yet verbalised. Tracer bullets and
prototypes are the two techniques that do this, because both give the user something to see and let
both sides practise talking.

Few surprises at delivery is a bad thing. **Delight them, don't scare them.** The extra mile is
cheap if you listen for clues while the project runs, and superficial enough not to be feature
bloat: tooltip help, keyboard shortcuts, a quick-reference guide, colourisation, a log-file
analyzer, automated installation, integrity-checking tools, multiple parallel versions for
training, a splash screen branded for their organisation. Each says the team cared enough to build
something for real use — **just do not break the system adding it.**

## 4. Sign your work

**Tip 70.** Craftsmen signed their work; so should you — *"I wrote this, and I stand behind it."*
Your name should come to mean solid, tested, documented code. The pitfall is territoriality:
ownership can produce insular fiefdoms, refusal to touch shared foundations, and prejudice in favour
of your own code. Defuse it with the Golden Rule — do not jealously defend your code against
interlopers, and respect other people's. The opposite failure is worse: **anonymity breeds
sloppiness, sloth and bad code**, because being a cog lets you produce excuses in status reports
instead of code. Code must be owned, but not necessarily by one person; communal ownership works
only with additional practices (pair programming) guarding against exactly that anonymity.

## Checklist

- [ ] Docs are generated in the build, not maintained beside it.
- [ ] No comment restates code, lists exports, or carries a revision history.
- [ ] Every name is truthful; `getData` does not write.
- [ ] One authoritative source per fact, with views exported from it.
- [ ] Every doc page carries a date or version stamp.
- [ ] Users could not be surprised by anything in the deliverable — except the delight items.
- [ ] Each shipped file names an owner, and shared foundations have one too.

## Output

For docs review: name each duplicated fact and its authoritative home, each comment that restates
code, each hand-maintained list, and each doc that is not generated by the build — with file and
line. For a release: list what the user expects, what they will get, where the two diverge, and the
one delight item that is cheap and does not risk the system. Verdict per artefact: **mirror**,
**drifting** or **forked**. Read `references/comments-in-code.md` for the full comment and naming
rules with the worked Javadoc example, `references/executable-documents.md` when standing up the
generate-from-one-source pipeline or choosing a markup language, and
`references/expectations-and-signing.md` when the expectation conversation with a sponsor needs
scripting.

## References

- `references/comments-in-code.md` — Tips 67–68: internal vs external docs, the comment rules, naming and the Stroop Effect, the never-comment list, ownership and boilerplate.
- `references/executable-documents.md` — the authoritative-source procedure, word-processor options, technical writers, print-it-or-weave-it, markup languages.
- `references/expectations-and-signing.md` — Tip 69 (communicating expectations, the delight list) and Tip 70 (ownership, territoriality, anonymity, communal ownership).
