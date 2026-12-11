# Power Editing and Source Code Control

## Power Editing

We've talked before about tools being an extension of your hand. This applies
to editors more than to any other software tool. You need to be able to
manipulate text as effortlessly as possible, because text is the basic raw
material of programming.

### One editor

It is better to know one editor very well, and use it for all editing tasks:
code, documentation, memos, system administration, and so on.

Without a single editor, you face a potential modern day Babel of confusion.
You may have to use the built-in editor in each language's IDE for coding, an
all-in-one office product for documentation, and maybe a different built-in
editor for sending e-mail. Even the keystrokes you use to edit command lines
in the shell may be different. It is difficult to be proficient in any of
these environments if you have a different set of editing conventions and
commands in each.

**You need to be proficient.** Simply typing linearly and using a mouse to cut
and paste is not enough. You just can't be as effective that way as you can
with a powerful editor under your fingers. Typing a key ten times to move the
cursor left to the beginning of a line isn't as efficient as typing a single
key.

Ideally, the shell you use should have keybindings that match the ones used by
your editor.

### Tip 22 — Use a Single Editor Well

> Choose an editor, know it thoroughly, and use it for all editing tasks. If
> you use a single editor (or set of keybindings) across all text editing
> activities, you don't have to stop and think to accomplish text
> manipulation: the necessary keystrokes will be a reflex. The editor will be
> an extension of your hand; the keys will sing as they slice their way
> through text and thought. That's our goal.

Make sure that the editor you choose is available on all platforms you use.
Many editors are available across multiple platforms, often in both GUI and
non-GUI (text screen) versions.

Source: `Power Editing — Ch3 §Power Editing; Tip 22`

### Editor features

Beyond whatever features you find particularly useful and comfortable, here
are some basic abilities that we think every decent editor should have. If
your editor falls short in any of these areas, then this may be the time to
consider moving on to a more advanced one.

| Ability | Requirement |
|---|---|
| **Configurable** | All aspects of the editor should be configurable to your preferences, including fonts, colors, window sizes, and keystroke bindings (which keys perform what commands). Using only keystrokes for common editing operations is more efficient than mouse or menu-driven commands, because your hands never leave the keyboard. |
| **Extensible** | An editor shouldn't be obsolete just because a new programming language comes out. It should be able to integrate with whatever compiler environment you are using. You should be able to "teach" it the nuances of any new language or text format. |
| **Programmable** | You should be able to program the editor to perform complex, multistep tasks. This can be done with macros or with a built-in scripting language. |

In addition, many editors support features specific to a particular
programming language:

- Syntax highlighting
- Auto-completion
- Auto-indentation
- Initial code or document boilerplate
- Tie-in to help systems
- IDE-like features (compile, debug, and so on)

**Syntax highlighting is not a frivolous extra.** In reality it can be very
useful and enhance your productivity. Once you get used to seeing keywords
appear in a different color or font, a mistyped keyword that doesn't appear
that way jumps out at you long before you fire up the compiler.

Having the ability to compile and navigate directly to errors within the editor
environment is very handy on big projects.

### Productivity

A surprising number of people use a bare-bones text editor to edit their
source code. This is like using a teaspoon as a shovel — simply typing and
using basic mouse-based cut and paste is not enough.

**Cursor movement.** Single keystrokes that move you in units of words,
lines, blocks, or functions are far more efficient than repeatedly typing a
keystroke that moves you character by character or line by line.

**Sorting within the editor.** Suppose you are writing code and like to keep
your import statements in alphabetical order, and someone else has checked in a
few files that don't adhere to this standard. On a large project this can save
you a lot of time scanning through a long list of import statements. You'd
like to go quickly through a few files and sort a small section of them. In
powerful editors you can do this easily. Try that in a minimal editor.

**Templates on new file.** Some editors help streamline common operations.
When you create a new file in a particular language, the editor can supply a
template that might include:

- Name of the class or module filled in (derived from the filename)
- Your name and/or copyright statements
- Skeletons for constructs in that language (constructor and destructor
  declarations, for example)

**Auto-indenting.** Rather than having to indent manually, the editor
automatically indents at the appropriate time — after typing an open brace,
for example. The nice part is that you can use the editor to provide a
consistent indentation style for your project. (The Linux kernel is developed
this way: geographically dispersed developers, many working on the same pieces
of code, with a published list of settings describing the required indentation
style.)

### Where to go from here

Find yourself in the left-hand column, and look at the right-hand column to
see what to do.

| If this sounds like you | Then think about |
|---|---|
| I use only basic features of many different editors. | Pick a powerful editor and learn it well. |
| I have a favorite editor, but I don't use all of its features. | Learn them. Cut down the number of keystrokes you need to type. |
| I have a favorite editor and use it where possible. | Try to expand and use it for more tasks than you do already. |
| I think you are nuts. A minimal editor is the best editor ever made. | As long as you are happy and productive, go for it! But if you find yourself subject to "editor envy," you may need to reevaluate your position. |

### Challenges the section poses

- Some editors use full-blown languages for customization and scripting. As
  one of the new languages you are going to learn this year, learn the
  language your editor uses. For anything you find yourself doing repeatedly,
  develop a set of macros (or equivalent) to handle it.
- Do you know everything your editor is capable of doing? Try to stump your
  colleagues who use the same editor. Try to accomplish any given editing task
  in as few keystrokes as possible.

Source: `Power Editing — Ch3 §Power Editing; Tip 22`

## Source Code Control

> Progress, far from consisting in change, depends on retentiveness. Those who
> cannot remember the past are condemned to repeat it.
> — George Santayana, *Life of Reason*

One of the important things we look for in a user interface is the undo key —
a single button that forgives us our mistakes. It's even better if the
environment supports multiple levels of undo and redo, so you can go back and
recover from something that happened a couple of minutes ago. But what if the
mistake happened last week, and you've turned your computer on and off ten
times since then?

That is one of the many benefits of using a source code control system: **it's
a giant undo key — a project-wide time machine** that can return you to those
halcyon days of last week, when the code actually compiled and ran.

Source code control systems, or the more widely scoped configuration
management systems, keep track of every change you make in your source code
and documentation. The better ones can keep track of compiler and OS versions
as well. With a properly configured system, you can always go back to a
previous version of your software.

### What a good system answers

But a source code control system does far more than undo mistakes. A good one
will let you track changes, answering questions such as:

- Who made changes in this line of code?
- What's the difference between the current version and last week's?
- How many lines of code did we change in this release?
- Which files get changed most often?

This kind of information is invaluable for bug-tracking, audit, performance
and quality purposes.

### Releases and branches

A system will also let you identify releases of your software. Once
identified, you will always be able to go back and regenerate the release,
independent of changes that may have occurred later.

We often use a system to manage branches in the development tree. Once you
have released some software, you'll normally want to continue developing for
the next release. At the same time, you'll need to deal with bugs in the
current release, shipping fixed versions to clients. You'll want these bug
fixes rolled into the next release (if appropriate), but you don't want to
ship code under development to clients.

**Procedure.** Generate a branch in the development tree each time you
generate a release. Apply bug fixes to code in the branch, and continue
developing on the main trunk. Since the bug fixes may be relevant to the main
trunk as well, some systems allow you to merge selected changes from the
branch back into the main trunk automatically.

**Archiving.** Source code control systems may keep the files they maintain
in a central repository — a great candidate for archiving.

**Concurrency.** Some products may allow two or more users to be working
concurrently on the same set of files, even making concurrent changes in the
same file. The system then manages the merging of these changes when the files
are sent back to the repository. Although seemingly risky, such systems work
well in practice on projects of all sizes.

### Tip 23 — Always Use Source Code Control

> Always. Even if you are a single-person team on a one-week project. Even if
> it's a "throw-away" prototype. Even if the stuff you're working on isn't
> source code. Make sure that everything is under source code control —
> documentation, phone number lists, memos to vendors, makefiles, build and
> release procedures, that little shell script that burns the CD master —
> everything. We routinely use source code control on just about everything we
> type (including the text of this book). Even if we're not working on a
> project, our day-to-day work is secured in a repository.

Source: `Source Code Control — Ch3 §Source Code Control; Tip 23`

### Source code control and builds

There is a tremendous hidden benefit in having an entire project under the
umbrella of a source code control system: **you can have product builds that
are automatic and repeatable.**

- The project build mechanism can pull the latest source out of the repository
  automatically.
- It can run in the middle of the night after everyone's (hopefully) gone
  home.
- You can run automatic regression tests to ensure that the day's coding
  didn't break anything.
- The automation of the build ensures consistency — there are no manual
  procedures, and you won't need developers remembering to copy code into some
  special build area.
- The build is repeatable because you can always rebuild the source as it
  existed on a given date.

### But my team isn't using source code control

Shame on them! Sounds like an opportunity to do some evangelizing. However,
while you wait for them to see the light, perhaps you should **implement your
own private source control**. Use one of the freely available tools, and make
a point of keeping your personal work safely tucked into a repository (as well
as doing whatever your project requires).

Although this may seem to be duplication of effort, we can pretty much
guarantee it will save you grief (and save your project money) the first time
you need to answer questions such as "What did you do to the xyz module?" and
"What broke the build?" This approach may also help convince your management
that source code control really works.

Don't forget that a source code control system is equally applicable to the
things you do outside of work.

### Challenges the section poses

- Even if you are not able to use a source code control system at work,
  install one on a personal system. Use it to manage your pet projects,
  documents you write, and (possibly) configuration changes applied to the
  computer system itself.
- Take a look at some of the Open Source projects for which publicly
  accessible archives are available. How do you get updates of the source?
  How do you make changes — does the project regulate access or arbitrate the
  inclusion of changes?

Source: `Source Code Control — Ch3 §Source Code Control; Tip 23`

## Cross-references the sections give

Source Code Control → Orthogonality; The Power of Plain Text; It's All
Writing.

Power Editing → (Appendix A lists available editors.)
