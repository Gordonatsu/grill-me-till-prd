# Plain Text and Command Shells

## The Power of Plain Text

As Pragmatic Programmers, our base material isn't wood or iron, it's
knowledge. We gather requirements as knowledge, and then express that
knowledge in our designs, implementations, tests, and documents. And we
believe that the best format for storing knowledge persistently is plain text.
With plain text, we give ourselves the ability to manipulate knowledge, both
manually and programmatically, using virtually every tool at our disposal.

### What is plain text?

Plain text is made up of printable characters in a form that can be read and
understood directly by people.

**The test in one example.** Although the following snippet is made up of
printable characters, it is meaningless:

```
Fieldl9=467abe
```

The reader has no idea what the significance of `467abe` may be. A better
choice would be to make it understandable to humans:

```
DrawingType=UMLActivityDrawing
```

**Plain text does not mean unstructured.** XML, SGML and HTML are great
examples of plain text that has a well-defined structure. You can do
everything with plain text that you could do with some binary format,
including versioning.

**Plain text sits at a higher level than binary.** A straight binary encoding
is usually derived directly from the implementation. Suppose you wanted to
store a property called `uses_menus` that can be either TRUE or FALSE. Using
text, you might write this as

```
myprop.uses_menus=FALSE
```

Contrast this with `0010010101110101`.

**Why binary fails.** The problem with most binary formats is that the context
necessary to understand the data is separate from the data itself. You are
artificially divorcing the data from its meaning. The data may as well be
encrypted; it is absolutely meaningless without the application logic to parse
it. With plain text, however, you can achieve a self-describing data stream
that is independent of the application that created it.

### Tip 20 — Keep Knowledge in Plain Text

Source: `The Power of Plain Text — Ch3 §The Power of Plain Text; Tip 20`

### Drawbacks

There are two major drawbacks to using plain text:

1. It may take more space to store than a compressed binary format.
2. It may be computationally more expensive to interpret and process a plain
   text file.

Depending on your application, either or both may be unacceptable — for
example, when storing satellite telemetry data, or as the internal format of a
relational database.

But even in these situations, it may be acceptable to store **metadata about
the raw data in plain text**.

**On the security objection.** Some developers worry that by putting metadata
in plain text, they're exposing it to the system's users. This fear is
misplaced. Binary data may be more obscure than plain text, but it is no more
secure.

- If you worry about users seeing passwords, encrypt them.
- If you don't want them changing configuration parameters, include a secure
  hash of all the parameter values in the file as a checksum.

### The benefits

Since larger and slower aren't the most frequently requested features from
users, why bother with plain text?

1. **Insurance against obsolescence**
2. **Leverage**
3. **Easier testing**

#### Insurance against obsolescence

Human-readable forms of data, and self-describing data, will outlive all other
forms of data and the applications that created them. Period.

As long as the data survives, you will have a chance to be able to use it —
potentially long after the original application that wrote it is defunct. You
can parse such a file with only partial knowledge of its format; with most
binary files, you must know all the details of the entire format in order to
parse it successfully.

**Worked example.** Consider a data file from some legacy system (all software
becomes legacy as soon as it's written). You know little about the original
application; all that's important is that it maintained a list of clients'
Social Security numbers, which you need to find and extract. Among the data,
you see:

```
<FIELD10>123-45-6789</FIELD10>
...
<FIELD10>567-89-0123</FIELD10>
...
<FIELD10>901-23-4567</FIELD10>
```

Recognizing the format of a Social Security number, you can quickly write a
small program to extract that data — even with no information on anything else
in the file.

But imagine if the file had been formatted this way instead:

```
AC27123456789B11P
...
XY43567890123QTYL
...
6T2190123456788AM
```

You may not have recognized the significance of the numbers quite as easily.
**This is the difference between human readable and human understandable.**

While we're at it, `FIELD10` doesn't help much either. Something like

```
<SSNO>123-45-6789</SSNO>
```

makes the exercise a no-brainer — and ensures that the data will outlive any
project that created it.

#### Leverage

Virtually every tool in the computing universe, from source code management
systems to compiler environments to editors and stand-alone filters, can
operate on plain text.

**The Unix philosophy.** Unix is famous for being designed around the
philosophy of small, sharp tools, each intended to do one thing well. This
philosophy is enabled by using a common underlying format — the
line-oriented, plain text file. Databases used for system administration
(users and passwords, networking configuration) are all kept as plain text
files; some systems also maintain binary forms of certain databases as a
performance optimization, but the plain text version is kept as an interface
to the binary version.

When a system crashes, you may be faced with only a minimal environment to
restore it — you may not be able to access graphics drivers, for instance.
Situations such as this can really make you appreciate the simplicity of plain
text.

Suppose you have a production deployment of a large application with a complex
site-specific configuration file. If this file is in plain text, you could
place it under a source code control system, so that you automatically keep a
history of all changes. File comparison tools allow you to see at a glance
what changes have been made, while a checksum utility lets you monitor the
file for accidental (or malicious) modification.

#### Easier testing

If you use plain text to create synthetic data to drive system tests, then it
is a simple matter to add, update, or modify the test data without having to
create any special tools to do so. Similarly, plain text output from regression
tests can be trivially analyzed (with a diff, for instance) or subjected to
more thorough scrutiny with a scripting tool.

#### Lowest common denominator

In heterogeneous environments the advantages of plain text can outweigh all of
the drawbacks. You need to ensure that all parties can communicate using a
common standard. **Plain text is that standard.**

### Challenge the section poses

Design a small address book database (name, phone number, and so on) using a
straightforward binary representation in your language of choice. Do this
before reading the rest of the challenge.

1. Translate that format into a plain text format using XML.
2. For each version, add a new, variable-length field called `directions` in
   which you might enter directions to each person's house.

What issues come up regarding versioning and extensibility? Which form was
easier to modify? What about converting existing data?

Source: `The Power of Plain Text — Ch3 §The Power of Plain Text; Tip 20`

## Shell Games

Every woodworker needs a good, solid, reliable workbench. For a programmer
manipulating files of text, that workbench is the command shell.

From the shell prompt, you can invoke your full repertoire of tools, using
pipes to combine them in ways never dreamt of by their original developers.
From the shell, you can launch applications, debuggers, browsers, editors and
utilities. You can search for files, query the status of the system, and filter
output. And by programming the shell, you can build complex macro commands for
activities you perform often.

### The GUI argument

For programmers raised on GUI interfaces and IDEs, this might seem an extreme
position. After all, can't you do everything equally well by pointing and
clicking? **The simple answer is "no."**

GUI interfaces are wonderful, and they can be faster and more convenient for
some simple operations — moving files, reading encoded e-mail, typing letters.

But if you do all your work using GUIs, you are missing out on the full
capabilities of your environment:

- You won't be able to automate common tasks.
- You won't be able to use the full power of the tools available to you.
- You won't be able to combine your tools to create customized macro tools.

**A benefit of GUIs is WYSIWYG — what you see is what you get. The
disadvantage is WYSIAYG — what you see is all you get.**

GUI environments are normally limited to the capabilities that their designers
intended. If you need to go beyond the model the designer provided, you are
usually out of luck — and more often than not, you do need to go beyond the
model. Pragmatic Programmers don't just cut code, or develop object models, or
write documentation, or automate the build process — we do all of these things.
The scope of any one tool is usually limited to the tasks that the tool is
expected to perform.

**Concrete example.** Suppose you need to integrate a code preprocessor — to
implement design-by-contract, or multi-processing pragmas, or some such — into
your IDE. Unless the designer of the IDE explicitly provided hooks for this
capability, you can't do it.

### Ad hoc operations: shell versus GUI

**Find all `.c` files modified more recently than your makefile.**

```
find . -name '*.c' -newer Makefile -print
```

GUI: open the file manager, navigate to the correct directory, click on the
makefile and note the modification time. Then bring up Find, enter `*.c` for
the file specification, select the date tab, enter the date you noted in the
first date field, hit OK.

**Construct an archive of my source.**

```
zip archive.zip *.h *.c
tar cvf archive.tar *.h *.c
```

GUI: bring up an archive utility, select "Create New Archive," enter its name,
select the source directory in the add dialog, set the filter to `*.c`, click
"Add," set the filter to `*.h`, click "Add," then close the archive.

**Which Java files have not been changed in the last week?**

```
find . -name '*.java' -mtime +7 -print
```

**Of those files, which use the AWT libraries?**

```
find . -name '*.java' -mtime +7 -print | xargs grep 'java.awt'
```

GUI: load each file in the list from the previous example into an editor and
search for the string. Write down the name of each file containing a match.

The shell commands may be obscure or terse, but they are powerful and concise.
And, because shell commands can be combined into script files, you can build
sequences of commands to automate things you do often.

### Tip 21 — Use the Power of Command Shells

> Gain familiarity with the shell, and you'll find your productivity soaring.

Need to create a list of all the unique package names explicitly imported by
your Java code? The following stores it in a file called `list`:

```
grep '^import ' *.java |
   sed -e's/.*import *//' -e's/;.*$//' |
   sort -u >list
```

If you haven't spent much time exploring the capabilities of the command shell
on the systems you use, this might appear daunting. However, invest some
energy in becoming familiar with your shell and things will soon start falling
into place. Play around with your command shell, and you'll be surprised at
how much more productive it makes you.

### Portability and integration caveats

Where the host operating system provides only a weak shell, a Unix
compatibility layer brings the full tool set — a shell plus more than a
hundred Unix utilities, all usable on the host. Be aware that there are
integration issues:

- Unlike their native counterparts, these utilities are **sensitive to the
  case of filenames**, so a lowercase glob will not find an uppercase file.
- **Filenames containing spaces** cause problems.
- **Path separators differ** between the two conventions.
- Programs that expect native-style arguments will be **misinterpreted** under
  the Unix shell — for example, a language runtime that uses a colon as its
  classpath separator on Unix but a semicolon on the host. As a result, a
  script that runs identically on both will still pass a command line that the
  target program interprets incorrectly.

**Modern equivalents.** The compatibility layer is now built in on most
platforms — WSL, a native package manager, or a container. The caveat is
unchanged: a script is portable only if the arguments it passes are.

### Challenges the section poses

- Are there things that you're currently doing manually in a GUI? Do you ever
  pass instructions to colleagues that involve a number of individual "click
  this button," "select this item" steps? Could these be automated?
- Whenever you move to a new environment, make a point of finding out what
  shells are available. See if you can bring your current shell with you.
- Investigate alternatives to your current shell. If you come across a problem
  your shell can't address, see if an alternative shell would cope better.

Source: `Shell Games — Ch3 §Shell Games; Tip 21`

## Cross-references the sections give

The Power of Plain Text → Source Code Control; Code Generators;
Metaprogramming; Blackboards; Ubiquitous Automation; It's All Writing.

Shell Games → Ubiquitous Automation.
