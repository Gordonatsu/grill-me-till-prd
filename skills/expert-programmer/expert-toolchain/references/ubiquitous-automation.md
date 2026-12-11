# Ubiquitous Automation

> Civilization advances by extending the number of important operations we can
> perform without thinking.
> — Alfred North Whitehead

## Why manual procedures fail

At the dawn of the automobile age, starting a Model-T Ford took more than two
pages of instructions. With modern cars you turn the key. A person following a
list of instructions might flood the engine; the automatic starter will not.

Computing is still at the Model-T stage, but we cannot afford to go through two
pages of instructions again and again for a common operation. Whether it is the
build and release procedure, code review paperwork, or any other recurring task,
**it has to be automatic.** We may have to build the starter and fuel injector
from scratch, but once it is done we can just turn the key.

**Don't Use Manual Procedures** (Tip 61).

Manual procedures leave consistency up to chance and do not guarantee
repeatability, especially where the procedure is open to interpretation by
different people.

People just are not as repeatable as computers are, nor should we expect them to
be. A shell script or batch file executes the same instructions, in the same
order, time after time — and it can be put under source control, so you can
examine changes to the procedure over time ("but it used to work…").

## The cautionary tale

At one client site all the developers used the same IDE, and the system
administrator gave each a multi-page set of instructions for installing add-on
packages — click here, scroll there, drag this, double-click that, and do it
again. Not surprisingly, every machine was loaded slightly differently. Subtle
differences in behaviour appeared when different developers ran the same code.
Bugs showed up on one machine but not others, and tracking down version
differences of any one component usually revealed a surprise.

## Scheduling

Another favourite tool is `cron` (or `at` on Windows NT), which schedules
unattended tasks — usually in the middle of the night:

```
# MIN HOUR DAY MONTH DAYOFWEEK COMMAND
# ---------------------------------------------------------------
5 0     *  *   *   /projects/Manhattan/bin/nightly
15 3    *  *   1-5 /usr/local/bin/backup
0 0     1  *   *   /home/accounting/expense_reports
```

## Compiling the project

Compiling should be reliable and repeatable. Use makefiles even when using an
IDE: a makefile is a scripted, automatic procedure, and you can add hooks to
generate code and run regression tests automatically. **We want to check out,
build, test, and ship with a single command.**

## Generating code inside the build

Make's dependency analysis makes code generation easy. Add rules to a makefile
to generate a file from another source automatically:

```
.SUFFIXES: .java .class .xml
.xml.java:
        perl convert.pl $< > $@
.java.class:
        $(JAVAC) $(JAVAC_FLAGS) $<
```

Type `make test.class` and make looks for `test.xml`, builds a `.java` file by
running a Perl script, and compiles that to `test.class`. The same kind of rule
can generate source code, header files or documentation.

## Regression tests

Use the makefile to run regression tests for an individual module or an entire
subsystem — the whole project with one command at the top of the source tree, or
a single module with the same command in one directory.

**Recursive make.** Many projects set up recursive, hierarchical make for builds
and testing. Be aware of the problems. Make calculates dependencies between
targets, but can analyse only the dependencies that exist within a single make
invocation; a recursive make has no knowledge of dependencies other invocations
may have. If you are careful and precise you can get proper results, but it is
easy to cause extra work unnecessarily — or miss a dependency and not recompile
when needed. Build dependencies may also differ from test dependencies, and you
may need separate hierarchies.

## Build automation: the four steps

A **build** takes an empty directory and a known compilation environment and
builds the project from scratch, producing the final deliverable — a CD-ROM
master image or a self-extracting archive, for instance. Typically:

1. Check out the source code from the repository.
2. Build the project from scratch, typically from a top-level makefile, marked
   with a release or version number, or perhaps a date stamp.
3. Create a distributable image — fixing file ownership and permissions, and
   producing all examples, documentation, README files and anything else that
   ships, in the exact format required at shipment. If you are producing a
   CD-ROM in ISO9660 format, run the program that produces a bit-for-bit image of
   the file system. Why wait until the night before you ship to find out whether
   it works?
4. Run specified tests (`make test`).

For most projects this runs automatically every night, with more complete tests
than an individual would run while building one portion. **The important point is
to have the full build run all available tests**, so you know whether a regression
test failed because of one of today's changes. Identifying the problem close to
the source gives you a better chance of finding and fixing it. Without regular
tests, you may discover the application broke because of a change made three
months ago. Good luck finding that one.

## Final builds

Final builds you intend to ship may differ from nightly builds: the repository may
need to be locked or tagged with the release number, and optimisation and debug
flags set differently. Use a separate make target (such as `make final`) that sets
all of these at once. **If the product is compiled differently from earlier
versions, you must test against this version all over again.**

## Automatic administrivia

Programmers cannot devote all their time to programming — e-mail, paperwork,
documents to post. You may write a shell script for the dirty work, but you still
have to remember to run it. Since memory is the second thing you lose as you age
*(what's the first? I forget)*, run scripts automatically based on the content of
source code and documents. **The goal is an automatic, unattended,
content-driven workflow.**

**Web site generation.** Many teams use an internal web site for project
communication. But do not spend too much time maintaining it, and do not let it go
stale — **misleading information is worse than no information at all.**
Documentation extracted from code, requirements analyses, design documents,
drawings, charts and graphs should be published to the web automatically, as part
of the nightly build or as a hook into the check-in procedure. This is DRY:
information exists in one form as checked-in code and documents; the browser view
is just a view, and you should not maintain it by hand.

Everything the nightly build generates should be accessible on the development web
site: build results (compiler warnings, errors, current status), regression tests,
performance statistics, coding metrics, static analysis.

**Approval procedures.** Some projects have administrative workflows — reviews to
schedule, approvals to grant. Put a marker in each source file:

```c
/* Status: needs_review */
```

A simple script scans the source for files marked `needs_review`, posts the list
as a web page, e-mails the appropriate people, or even schedules a meeting with
calendar software. A form on a web page lets reviewers register approval or
disapproval, after which the status is automatically changed to `reviewed`.
Whether you hold a walk-through with all participants is up to you; the paperwork
can still be automatic. Research summarised by Robert Glass in the April 1999 CACM
indicates that while code inspection is effective, conducting reviews in meetings
is not.

## The cobbler's children

The cobbler's children have no shoes: people who develop software often use the
poorest tools to do the job. But we have the raw materials — `cron`, `make` on
both Windows and Unix, Perl and other high-level scripting languages for custom
tools, web page generators, code generators, test harnesses. **Let the computer do
the repetitious, the mundane — it will do a better job of it than we would.** We
have more important and more difficult things to do.

## Source

- Ubiquitous Automation, Model-T, whitehead epigraph — Ch8 §Ubiquitous Automation
- All on automatic, the cautionary tale, repeatability, source-controlling the
  procedure — Ch8 §Ubiquitous Automation §All on automatic; Tip 61
- Scheduling with cron and at — Ch8 §Ubiquitous Automation §All on automatic
- Compiling the project, single-command checkout/build/test/ship — Ch8
  §Ubiquitous Automation §Compiling the project
- Generating code, make suffix rules — Ch8 §Ubiquitous Automation §Generating code
- Regression tests, recursive make caveats — Ch8 §Ubiquitous Automation
  §Regression tests
- Build automation, the four steps, nightly full build, ISO9660 image — Ch8
  §Ubiquitous Automation §Build automation
- Final builds, locked or tagged repository, retest obligation — Ch8
  §Ubiquitous Automation §Final builds
- Automatic administrivia, web site generation, approval procedures, Glass on
  inspection vs meetings — Ch8 §Ubiquitous Automation §Automatic administrivia
- The cobbler's children — Ch8 §Ubiquitous Automation §The cobbler's children
