---
name: expert-delivery
description: Treat documentation, comments and release communication as engineering rather than chores — write English like code, build documentation in instead of bolting it on, generate every view from one authoritative model, publish rather than print, gently exceed what your users expected, and sign what you ship. Reach for it when you are writing or reviewing comments, standing up project documentation, deciding what a deliverable is "done" to, or preparing a handover and a release note.
disable-model-invocation: true
---

# Documentation, Expectations and Pride

## 1. English is just another programming language

**Treat English as Just Another Programming Language** (Tip 67).

There are two kinds of documentation: **internal** (source code comments,
design and test documents) and **external** (anything shipped or published —
user manuals). Regardless of audience or writer, all documentation is a
mirror of the code. If there's a discrepancy, **the code is what matters** —
for better or worse.

Apply every pragmatic principle to documentation that you apply to code: DRY,
orthogonality, model-view, automation.

## 2. Build documentation in, don't bolt it on

**Build Documentation In, Don't Bolt It On** (Tip 68). Documentation and code
are different views of the same underlying model, but the view is all that
should be different. Don't let documentation become a second-class citizen,
banished from the main project workflow.

### Comments: the rules that survive review

- Code should have comments, but **too many comments can be just as bad as
  too few**.
- In general, comments should discuss **why** something is done, its purpose
  and its goal. The code already shows *how* it is done, so commenting on
  that is redundant — and a violation of DRY.
- Use comments to document the elusive bits that can't be documented
  anywhere else: **engineering trade-offs, why decisions were made, what
  other alternatives were discarded**.
- What the authors want to see: a simple module-level header comment,
  comments for significant data and type declarations, and a brief per-class
  and per-method header describing how the function is used and anything it
  does that is not obvious.
- Name variables meaningfully. `foo` is meaningless, as is `doit`, `manager`
  or `stuff`. Hungarian notation is utterly inappropriate in object-oriented
  systems. Spell out `connectionPool`, not `cp` — you will read the code
  hundreds of times and write it a few times.
- Misleading names are worse than meaningless ones. "The routine called
  `getData` really writes data to disk" is the **Stroop Effect** in your
  codebase: names are deeply meaningful to your brain, and misleading names
  add chaos.
- Document parameters only where it is really necessary.
- **Put the author's name in the file** — not who edited it last, the
  *owner*. Attaching responsibility and accountability to source code does
  wonders in keeping people honest.
- Get your editor to insert copyright notices and legal boilerplate
  automatically.

**What must never appear in source comments** — each is machine-derivable and
therefore guaranteed to rot:

- A list of the functions exported by the file. Use a source analyser.
- Revision history. That is what source code control is for.
- A list of other files this file uses. Automatic tools determine it more
  accurately.
- The name of the file. If it must appear, don't maintain it by hand — if you
  move or rename the file, you don't want to have to remember to edit the
  header.

Full detail and the worked Javadoc example: `references/comments-in-code.md`.

### Executable documents: one model, many views

The canonical case: a specification lists the columns of a database table; a
separate set of SQL commands creates the table; a language record structure
holds a row. The same information is repeated three times, and change any one
and the other two are immediately out of date. A clear DRY violation.

**Procedure.**

1. Choose the **authoritative source of information** — the specification, a
   schema tool, or a third source altogether. That is your model.
2. Find a way to **export** the information it contains as different views: a
   database schema, a high-level language record.
3. Store the document as **plain text with markup commands**, so tooling can
   extract and reformat automatically.
4. The only way to change the schema is now to change the document. You are
   guaranteeing that specification, schema and code all agree, minimising the
   work per change, and updating the views automatically.

**If the document is not plain text**, you have two options: write macros in
the word processor to export tagged sections into the alternative forms you
need (or export the section to plain text and convert from there); or make
the document subordinate — use another representation as authoritative and
write a tool that exports it into a form the document imports. Be careful:
that information must be imported **every time the document is printed**,
not just once when the document is created.

### Technical writers are not a wall to throw material over

Programmers throwing material over the wall to technical writers and letting
them fend for themselves is a mistake. Just because programmers aren't
writing these documents doesn't mean you can forsake pragmatic principles.
Writers should embrace the same basic principles — especially DRY,
orthogonality, the model-view concept, and the use of automation and
scripting.

### Print it or weave it

Published paper documentation becomes out of date as soon as it is printed.
Documentation of any form is just a snapshot.

- Produce all documentation in a form that can be **published online, with
  hyperlinks**. It is easier to keep that view up to date than to track down
  every paper copy, burn it, and reprint and redistribute.
- Put a **date stamp or version number on each page**, so the reader can tell
  what is up to date, what changed recently, and what hasn't.
- Presenting the same documentation in several formats by cut-and-paste
  creates a number of new independent documents from the original. **A
  document's presentation should be independent of its content.** Use markup
  and style sheets: one `<H1>Chapter Title</H1>` can generate a new chapter
  in the report version and title a new slide in the slide show.
- For large-scale projects, use a rich markup scheme that carefully
  identifies every component of a document, so translation to any other
  publishable form is easy and automatic. Keep that source **under source
  control and built along with the nightly build**.

Full detail: `references/executable-documents.md`.

## 3. Gently exceed your users' expectations

**Gently Exceed Your Users' Expectations** (Tip 69).

In an abstract sense, an application is successful if it correctly implements
its specifications. Unfortunately, this pays only abstract bills. In reality,
the success of a project is measured by how well it meets the **expectations
of its users**. A project that falls below their expectations is deemed a
failure, no matter how good the deliverable is in absolute terms. Go too far,
though, and you'll be a failure too.

### Communicate expectations continuously

Users arrive with a vision that may be incomplete, inconsistent or technically
impossible — but it is theirs, and like the child at Christmas they have
emotion invested in it. You cannot just ignore it.

- As your understanding develops, find the areas where their expectations
  cannot be met, or where they are too conservative. **Communicate this.**
- Work with your users so their understanding of what you'll deliver is
  accurate, and do it **throughout** the development process.
- Never lose sight of the business problems your application is intended to
  solve.
- Some consultants call this "managing expectations" — actively controlling
  what users should hope to get. That is a somewhat elitist position. Your
  role is not to control the hopes of your users; it is to work with them to
  a common understanding of the development process and the final deliverable,
  along with those expectations they have not yet verbalised.
- **Tracer Bullets** and **Prototypes and Post-it Notes** are the most
  important facilitating techniques. Both let the team construct something the
  user can see; both communicate your understanding of their requirements;
  both let you and your users practise communicating with each other.

### The extra mile — surprise them, don't scare them

If you work closely with your users, there will be few surprises at delivery.
**This is a bad thing.** Try to surprise your users. Not scare them — delight
them.

Give them that little bit more than they were expecting. The extra effort to
add some user-oriented feature pays for itself time and time again in
goodwill.

Listen to your users as the project progresses for clues about what would
really delight them. Things you can add relatively easily that look good to
the average user:

- Balloon or tooltip help
- Keyboard shortcuts
- A quick reference guide supplementing the user's manual
- Colorization
- Log file analyzers
- Automated installation
- Tools for checking the integrity of the system
- The ability to run multiple versions of the system for training
- A splash screen customized for their organization

All are relatively superficial and don't overburden the system with feature
bloat. But each tells your users that the development team cared about
producing a great system, one intended for real use. **Just remember not to
break the system adding these new features.**

## 4. Sign your work

**Sign Your Work** (Tip 70). Craftsmen of an earlier age were proud to sign
their work. You should be, too.

> "I wrote this, and I stand behind my work."

Your signature should come to be recognized as an indicator of quality. People
should see your name on a piece of code and expect it to be solid, well
written, tested, and documented. A really professional job.

**The pitfalls, and the rules that defuse them:**

- Code ownership can cause cooperation problems. People may become
  territorial, or unwilling to work on common foundation elements. The
  project ends up as a bunch of insular little fiefdoms, and you become
  prejudiced in favour of your code and against your coworkers.
- Don't jealously defend your code against interlopers; treat other people's
  code with respect. **The Golden Rule and a foundation of mutual respect
  among developers are critical to make this tip work.**
- **Anonymity, especially on large projects, is a breeding ground for
  sloppiness, mistakes, sloth and bad code.** It becomes too easy to see
  yourself as just a cog in the wheel, producing lame excuses in endless
  status reports instead of good code.
- Code must be owned, but it doesn't have to be owned by an individual.
  **Communal ownership** of code is viable — but it requires additional
  practices, such as pair programming, to guard against the dangers of
  anonymity.

## References

- `references/comments-in-code.md` — Tips 67 and 68: internal vs external
  documentation, the comment rules, naming and the Stroop Effect, the
  never-comment-this list, ownership and boilerplate, with source citations.
- `references/executable-documents.md` — the authoritative-source procedure,
  the word-processor options, technical writers, print-it-or-weave-it and
  markup languages.
- `references/expectations-and-signing.md` — Tip 69 in depth (communicating
  expectations, the delight list) and Tip 70 (ownership, territoriality,
  anonymity, communal ownership).
