---
name: expert-toolchain
description: Build and use the toolchain that multiplies everything else — keep knowledge in plain text, drive work from a command shell, master one editor, put everything under source control, learn a text manipulation language, write code that writes code, and never run a manual procedure twice. Reach for it when setting up an environment, when a task is repetitive, when knowledge is duplicated across formats, or when a build, release or admin process still depends on someone remembering steps.
disable-model-invocation: true
---

# The Toolchain

Our base material isn't wood or iron, it's **knowledge**. We gather
requirements as knowledge, then express it in designs, implementations, tests
and documents. The best format for storing knowledge persistently is plain
text — it gives us the ability to manipulate knowledge, manually and
programmatically, using virtually every tool at our disposal.

## 1. Keep knowledge in plain text

**Keep Knowledge in Plain Text** (Tip 20).

Plain text is made up of printable characters in a form that can be read and
understood directly by people. It does **not** mean unstructured: XML, SGML
and HTML are plain text with a well-defined structure. You can do everything
with plain text that you could do with a binary format, including versioning.

**The test.** `Fieldl9=467abe` is printable characters and still meaningless.
`DrawingType=UMLActivityDrawing` is plain text. Prefer `myprop.uses_menus=FALSE`
over `0010010101110101`: plain text tends to sit at a higher level than a
straight binary encoding derived directly from the implementation.

**Why binary hurts.** The context necessary to understand binary data is
separate from the data itself — you are artificially divorcing the data from
its meaning. It may as well be encrypted. Plain text gives you a
self-describing data stream independent of the application that created it.

**The two drawbacks, stated honestly.** It may take more space than a
compressed binary format, and it may be computationally more expensive to
interpret and process. For satellite telemetry or a relational database's
internal format, either may be unacceptable — but even then it may be
acceptable to store **metadata about the raw data in plain text**.

**On security.** Worrying that plain-text metadata exposes it to users is
misplaced. Binary data may be more obscure than plain text, but it is no more
secure. If you worry about users seeing passwords, encrypt them. If you don't
want them changing configuration parameters, include a secure hash of all the
parameter values in the file as a checksum.

**The three benefits:** insurance against obsolescence, leverage, easier
testing. Human-readable, self-describing data will outlive all other forms of
data and the applications that created them. Period. Details and the worked
examples: `references/plain-text-and-shell.md`.

## 2. Use the power of command shells

**Use the Power of Command Shells** (Tip 21).

For a programmer manipulating files of text, the workbench is the command
shell. From the prompt you invoke your full repertoire of tools, **using pipes
to combine them in ways never dreamt of by their original developers**.

**The GUI argument, settled.** GUI interfaces are wonderful, and faster and
more convenient for some simple operations — moving files, reading encoded
mail, typing letters. But if you do all your work using GUIs, you are missing
out on the full capabilities of your environment. You won't be able to
automate common tasks, or combine tools into customized macro tools. A
benefit of GUIs is WYSIWYG — what you see is what you get. **The disadvantage
is WYSIAYG — what you see is all you get.**

GUI environments are normally limited to the capabilities their designers
intended. If you need to go beyond that model, you are usually out of luck —
and more often than not, you do need to.

**Ad hoc operations the shell does in one line:**

```
find . -name '*.c' -newer Makefile -print
tar cvf archive.tar *.h *.c
find . -name '*.java' -mtime +7 -print | xargs grep 'java.awt'
```

And the classic pipeline — list every unique package explicitly imported by
your Java code:

```
grep '^import ' *.java |
   sed -e's/.*import *//' -e's/;.*$//' |
   sort -u >list
```

Shell commands may be obscure or terse, but they are powerful and concise.
Because they combine into script files, you can automate the things you do
often. Invest some energy in becoming familiar with your shell and things
will soon start falling into place.

## 3. Use a single editor well

**Use a Single Editor Well** (Tip 22).

It is better to know one editor very well and use it for **all** editing tasks:
code, documentation, memos, system administration. Without a single editor
you face a potential modern-day Babel of confusion — the IDE's built-in
editor for code, an office product for documentation, another for e-mail, and
different keystrokes again on the shell command line.

You need to be proficient. Simply typing linearly and using a mouse to cut and
paste is not enough. Typing a key ten times to move the cursor to the start of
a line isn't as efficient as typing a single key.

> If you use a single editor (or set of keybindings) across all text editing
> activities, you don't have to stop and think to accomplish text
> manipulation: the necessary keystrokes will be a reflex. The editor will be
> an extension of your hand.

**The three baseline abilities every decent editor should have:**

| Ability | What it means |
|---|---|
| **Configurable** | All aspects configurable to your preferences — fonts, colors, window sizes, keystroke bindings. Using only keystrokes for common operations is more efficient than mouse or menu commands, because your hands never leave the keyboard. |
| **Extensible** | An editor shouldn't be obsolete just because a new language comes out. It should integrate with whatever compiler environment you use, and you should be able to "teach" it the nuances of any new language or text format. |
| **Programmable** | You should be able to program the editor to perform complex, multistep tasks — via macros or a built-in scripting language. |

**Language-specific features worth having:** syntax highlighting,
auto-completion, auto-indentation, initial code or document boilerplate,
tie-in to help systems, IDE-like features (compile, debug).

Syntax highlighting may sound like a frivolous extra, but once you are used to
seeing keywords in a different color, a mistyped keyword jumps out at you
long before you fire up the compiler.

**Where to go next — find yourself in this table:**

| If this sounds like you | Then think about |
|---|---|
| I use only basic features of many different editors | Pick a powerful editor and learn it well |
| I have a favourite editor but don't use all its features | Learn them. Cut down the number of keystrokes you need to type |
| I have a favourite editor and use it where possible | Try to expand and use it for more tasks than you do already |
| I think you are nuts. Notepad is the best editor ever made | As long as you are happy and productive, go for it — but if you find yourself subject to "editor envy," reevaluate |

## 4. Always use source code control

**Always Use Source Code Control** (Tip 23).

Always. Even if you are a single-person team on a one-week project. Even if
it's a "throw-away" prototype. Even if the stuff you're working on isn't source
code. Make sure **everything** is under source code control — documentation,
phone number lists, memos to vendors, build files, build and release
procedures, that little shell script that burns the release master.

It is a giant undo key — a project-wide time machine that can return you to
those halcyon days of last week, when the code actually compiled and ran.

**What a good system answers:** Who made changes in this line of code? What's
the difference between the current version and last week's? How many lines of
code did we change in this release? Which files get changed most often? This
information is invaluable for bug-tracking, audit, performance and quality
purposes. It also lets you identify releases, so you can always regenerate a
release independent of later changes, and manage branches so fixes ship to
clients without shipping code under development.

**The hidden benefit: automatic, repeatable builds.** With the whole project
under source control, the build mechanism can pull the latest source out of the
repository automatically, run unattended in the middle of the night, and run
regression tests to ensure the day's coding didn't break anything. There are
no manual procedures, and no developers remembering to copy code into a
special build area. The build is repeatable because you can always rebuild the
source as it existed on a given date.

**If your team isn't using it:** shame on them — that is an opportunity to
evangelise. Meanwhile, implement your own private source control and keep
your personal work safely tucked into a repository. It will save you grief the
first time you need to answer "What did you do to the xyz module?" and "What
broke the build?" It may also convince your management that source code
control really works. An SCCS is equally applicable to the things you do
outside of work.

## 5. Learn a text manipulation language

**Learn a Text Manipulation Language** (Tip 28).

Pragmatic Programmers manipulate text the way woodworkers shape wood. Shells,
editors and debuggers are chisels, saws and planes — specialised to do one or
two jobs well. Every now and then you need a transformation the basic tool set
doesn't handle. You need a general-purpose text manipulation tool.

Text manipulation languages are to programming what routers are to
woodworking: noisy, messy, somewhat brute force. Make mistakes and entire
pieces can be ruined. But in the right hands they are incredibly powerful and
versatile. They take time to master.

**Why they matter:** these languages are important enabling technologies.
Using them, you can quickly hack up utilities and prototype ideas — jobs that
might take five or ten times as long in conventional languages. That
multiplying factor is crucial to the kind of experimenting you should be
doing. **Spending 30 minutes trying out a crazy idea is a whole lot better
than spending five hours. Spending a day automating important components of
a project is acceptable; spending a week might not be.**

Applications the authors built with one: database schema maintenance (SQL,
flat data files, access libraries, integrity scripts, web pages, an XML
version — all from one plain-text schema); property accessor generation;
test data knitting; extracting tested code into a book; generating a
cross-language interface from headers as part of the build; generating web
documentation from schemas, sources and build files.

## 6. Write code that writes code

**Write Code That Writes Code** (Tip 29).

When woodworkers produce the same thing over and over, they cheat: they build
a jig. If they get the jig right once, they can reproduce the work time after
time. The jig takes away complexity and reduces the chance of mistakes,
leaving the craftsman free to concentrate on quality.

**Passive code generators** are run once to produce a result; from that point
the result is freestanding, divorced from the generator. They save typing —
basically parameterized templates. The result becomes a full-fledged source
file, edited, compiled and placed under source control like any other. Its
origins will be forgotten.

Passive generators are good for: creating new source files (templates, source
control directives, copyright notices, standard comment blocks); one-off
conversions between languages or formats; producing lookup tables and other
resources expensive to compute at runtime. **They don't have to be totally
accurate** — you choose how much effort to put into the generator versus
fixing up its output.

**Active code generators** are used each time their results are required; the
result is a throw-away that can always be reproduced. Often they read some
script or control file. **While passive generators are a convenience, active
ones are a necessity if you want to follow DRY:** you take a single
representation of some piece of knowledge and convert it into all the forms
your application needs. This is not duplication, because the derived forms are
disposable and generated as needed.

**Whenever you find yourself trying to get two disparate environments to work
together, consider an active code generator.** The database case: if you code
the low-level structures mirroring table layouts by hand, knowledge of the
schema lives in two places. Remove a column and you may not even get a
compilation error — the first you'll know is when tests fail, or the user
calls. Generate the structures from the schema and a removed column makes its
field disappear, so higher-level code fails to compile. **You have caught the
error at compile time, not in production.** This works only if code generation
is part of the build process itself.

The cross-language case: two code bases need information in common — data
structures, message formats, field names. Rather than duplicate it, parse it
out of one language's sources and generate the other, or express it in a
simpler language-neutral representation and generate both.

**Code generators needn't be complex.** Normally the most complex part is the
parser that analyses the input file. Keep the input format simple and the
generator becomes simple — the actual code generation is basically print
statements.

**Code generators needn't generate code.** You can use them to write just
about any output: HTML, XML, plain text — any text that might be an input
somewhere else in your project.

## 7. Don't use manual procedures

**Don't Use Manual Procedures** (Tip 61).

At the dawn of the automobile age, the instructions for starting a Model-T
Ford ran more than two pages. With modern cars you just turn the key. Although
computing is still an industry at the Model-T stage, we can't afford to go
through two pages of instructions again and again. Whether it is the build and
release procedure, code review paperwork, or any other recurring task, **it
has to be automatic**.

> People just aren't as repeatable as computers are. Nor should we expect them
> to be. A script will execute the same instructions, in the same order, time
> after time. It can be put under source control, so you can examine changes
> to the procedure over time as well ("but it used to work…").

**The cautionary tale.** At one client site, all developers used the same IDE,
and the system administrator handed each of them a many-page set of
instructions for installing add-on packages — click here, scroll there, drag
this, double-click that, do it again. Every developer's machine ended up
loaded slightly differently. Subtle differences in behaviour appeared when
different developers ran the same code. Bugs appeared on one machine but not
on others. Tracking down version differences usually revealed a surprise.

**The automatic, unattended, content-driven workflow.** Don't rely on memory
to run the script. Run scripts automatically, based on the content of source
code and documents. Schedule unattended work — backups, the nightly build,
site maintenance — with a scheduler.

**A build** takes an empty directory and a known compilation environment and
produces the deliverable from scratch: check out the source; build from
scratch, marked with a release or version number or date stamp; create a
distributable image in exactly the format required to ship; run the specified
tests. **We want to check out, build, test and ship with a single command.**

**Final builds** differ from nightly builds: the repository may need to be
locked or tagged, optimisation and debug flags set differently. Use a separate
target that sets all of these at once. **If the product is compiled differently
from earlier versions, you must test against this version all over again.**

**Automatic administrivia.** E-mail to answer, paperwork to fill out,
documents to post. Web content should be generated automatically from
information in the repository and published without human intervention —
another application of DRY, where the browser view is simply a view you should
not maintain by hand. Anything the nightly build generates should be reachable
on the development site: build results as a one-page summary with compiler
warnings and errors, regression tests, performance statistics, coding metrics,
static analysis. Approval workflows can be automated the same way — a status
marker in each source file, a script that finds the files needing review, a
posted list, automatic notification, and a form where reviewers register
approval and the status flips.

**The cobbler's children.** Often, people who develop software use the poorest
tools to do the job. We have all the raw materials we need: a scheduler, a
build tool, high-level scripting languages for custom tools, page generators,
code generators and test harnesses. Let the computer do the repetitious, the
mundane — it will do a better job of it than we would. We've got more
important and more difficult things to do.

## References

- `references/plain-text-and-shell.md` — Tip 20 (what plain text is, the
  drawbacks, insurance against obsolescence, leverage, easier testing, lowest
  common denominator) and Tip 21 (shell versus GUI, worked pipelines,
  portability notes).
- `references/editor-and-version-control.md` — Tip 22 (one editor, the three
  abilities, productivity, the where-to-go-next table) and Tip 23 (what a
  source control system answers, branching, builds, the private-repository
  fallback).
- `references/text-manipulation-and-generators.md` — Tip 28 (the router
  analogy, the multiplication factor, the six worked applications) and Tip 29
  (passive versus active generators, the database and cross-language cases,
  why generators stay simple).
- `references/ubiquitous-automation.md` — Tip 61 in depth: scheduling,
  compiling the project, generating code in the build, regression tests,
  recursive build caveats, the four build steps, final builds, web site
  generation, approval procedures and the cobbler's children.
