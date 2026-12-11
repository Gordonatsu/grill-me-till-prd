# Text Manipulation and Code Generators

## Text Manipulation

Pragmatic Programmers manipulate text the same way woodworkers shape wood.
Shells, editors and debuggers are similar to a woodworker's chisels, saws and
planes — tools specialised to do one or two jobs well. However, every now and
then we need to perform some transformation not readily handled by the basic
tool set. **We need a general-purpose text manipulation tool.**

### The router analogy

Text manipulation languages are to programming what routers are to
woodworking. They are noisy, messy, and somewhat brute force. Make mistakes
with them, and entire pieces can be ruined. Some people swear they have no
place in the toolbox. But in the right hands, both routers and text
manipulation languages can be incredibly powerful and versatile. You can
quickly trim something into shape, make joints, and carve. Used properly,
these tools have surprising finesse and subtlety. **But they take time to
master.**

### The languages available

There is a growing number of good text manipulation languages:

- Unix developers often like the power of their command shells, augmented
  with tools such as `awk` and `sed`.
- People who prefer a more structured tool like the object-oriented nature of
  Python.
- Some people use Tcl as their tool of choice.
- The authors happen to prefer Perl for hacking out short scripts.

**Modern set.** The list is longer now — Python, Ruby, JavaScript/Node, jq for
JSON, yq for YAML — but the requirement is the same: a language where
string transformation is a first-class operation and a throwaway script takes
minutes, not hours.

### Why they matter

These languages are important enabling technologies. Using them, you can
quickly hack up utilities and prototype ideas — jobs that might take five or
ten times as long using conventional languages.

And that multiplying factor is crucially important to the kind of
experimenting that we do:

> Spending 30 minutes trying out a crazy idea is a whole lot better than
> spending five hours. Spending a day automating important components of a
> project is acceptable; spending a week might not be.

In *The Practice of Programming*, Kernighan and Pike built the same program in
five different languages. The Perl version was the shortest — 17 lines,
compared with C's 150.

### Tip 28 — Learn a Text Manipulation Language

> With a text manipulation language you can manipulate text, interact with
> programs, talk over networks, drive Web pages, perform arbitrary precision
> arithmetic, and write programs that look like Snoopy swearing.

Source: `Text Manipulation — Ch3 §Text Manipulation; Tip 28`

### Sample applications

To show the wide-ranging applicability of text manipulation languages, here
is a sample of applications the authors developed over a few years.

**Database schema maintenance.** A set of scripts took a plain text file
containing a database schema definition and from it generated:

- The SQL statements to create the database
- Flat data files to populate a data dictionary
- C code libraries to access the database
- Scripts to check database integrity
- Web pages containing schema descriptions and diagrams
- An XML version of the schema

**Property access generation.** It is good object-oriented programming style
to restrict access to an object's properties, forcing external classes to get
and set them via methods. In the common case where a property is represented
inside the class by a simple member variable, creating a get and set method
for each variable is tedious and mechanical. A script modifies the source
files and inserts the correct method definitions for all appropriately flagged
variables.

**Test data generation.** Tens of thousands of records of test data, spread
over several different files and formats, needed to be knitted together and
converted into a form suitable for loading into a relational database. The
script did it in a couple of hours — and in the process found a couple of
consistency errors in the original data.

**Book writing.** The authors think it is important that any code presented in
a book should have been tested first. But using the DRY principle they didn't
want to copy and paste lines of code from the tested programs into the book —
that would have meant the code was duplicated, virtually guaranteeing that
they'd forget to update an example when the corresponding program changed.
For some examples they also didn't want to bore the reader with all the
framework code needed to make the example compile and run. A relatively
simple script is invoked when the book is formatted: it extracts a named
segment of a source file, does syntax highlighting, and converts the result
into the typesetting language used.

**Cross-language interface generation.** A client had a team writing Object
Pascal on PCs, whose code needed to interface to a body of code written in C.
A short script parsed the C header files, extracting the definitions of all
exported functions and the data structures they used, then generated Object
Pascal units with records for all the C structures and imported procedure
definitions for all the C functions. **This generation process became part of
the build**, so that whenever the C header changed, a new Object Pascal unit
would be constructed automatically.

**Generating web documentation.** Many project teams publish documentation to
internal web sites. Scripts analyse database schemas, source files, build
files and other project sources to produce the required HTML documentation,
wrap the documents with standard headers and footers, and transfer them to
the web site.

> We use text manipulation languages almost every day. Many of the ideas in
> this book can be implemented more simply in them than in any other language
> of which we're aware. These languages make it easy to write code generators.

### Exercises the section poses

1. **Enum-to-string generator.** Your program uses an enumerated type to
   represent one of 100 states. You'd like to be able to print out the state
   as a string (as opposed to a number) for debugging purposes. Write a script
   that reads from standard input a file containing a name and a list of
   states, and produces a header declaring an extern array of names and the
   enum type, plus a source file defining the names array.

2. **Bulk source edit.** Write a script that goes through the source files in
   a directory and adds a strictness directive at the end of the initial
   comment block to all files that don't already have one. **Remember to keep
   a backup of all files you change.**

Source: `Text Manipulation — Ch3 §Text Manipulation; Tip 28`

## Code Generators

When woodworkers are faced with the task of producing the same thing over and
over, they cheat. They build themselves a jig or a template. If they get the
jig right once, they can reproduce a piece of work time after time. The jig
takes away complexity and reduces the chances of making mistakes, leaving the
craftsman free to concentrate on quality.

As programmers, we often find ourselves in a similar position. We need to
achieve the same functionality, but in different contexts. We need to repeat
information in different places. Sometimes we just need to protect ourselves
from repetitive strain by cutting down on repetitive typing.

In the same way a woodworker invests the time in a jig, a programmer can
build a code generator. Once built, it can be used throughout the life of the
project at virtually no cost.

### Tip 29 — Write Code That Writes Code

> There are two main types of code generators.

Source: `Code Generators — Ch3 §Code Generators; Tip 29`

### Passive code generators

Passive code generators are run once to produce a result. From that point
forward, the result becomes freestanding — it is divorced from the code
generator. Wizards, along with some CASE tools, are examples of passive code
generators.

**They save typing.** They are basically parameterized templates, generating a
given output from a set of inputs. Once the result is produced, it becomes a
full-fledged source file in the project; it will be edited, compiled, and
placed under source control just like any other file. Its origins will be
forgotten.

**Uses.**

- **Creating new source files.** A passive code generator can produce
  templates, source code control directives, copyright notices, and standard
  comment blocks for each new file in a project. The editors can be set up to
  do this whenever a new file is created: edit a new program, and the new
  editor buffer will automatically contain a comment block, package directive
  and the outline class declaration, already filled in.
- **Performing one-off conversions among programming languages or formats.**
  This is an interesting feature of passive code generators: **they don't have
  to be totally accurate.** You get to choose how much effort you put into the
  generator, compared with the energy you spend fixing up its output.
- **Producing lookup tables and other resources that are expensive to compute
  at runtime.** Instead of calculating trigonometric functions, many early
  graphics systems used precomputed tables of sine and cosine values.
  Typically these tables were produced by a passive code generator and then
  copied into the source.

### Active code generators

Active code generators are used each time their results are required. The
result is a throw-away — it can always be reproduced by the code generator.
Often, active code generators read some form of script or control file to
produce their results.

> While passive code generators are simply a convenience, their active cousins
> are a necessity if you want to follow the DRY principle.

With an active code generator, you can take a single representation of some
piece of knowledge and convert it into all the forms your application needs.
**This is not duplication, because the derived forms are disposable, and are
generated as needed by the code generator.**

**The trigger rule.** Whenever you find yourself trying to get two disparate
environments to work together, you should consider using active code
generators.

#### Case 1: database and programming language

You're developing a database application, dealing with two environments — the
database and the programming language you use to access it. You have a
schema, and you need to define low-level structures mirroring the layout of
certain database tables.

**The hand-coded failure mode.** You could just code these directly, but this
violates the DRY principle: knowledge of the schema would then be expressed in
two places. When the schema changes, you need to remember to change the
corresponding code. **If a column is removed from a table, but the code base
is not changed, you might not even get a compilation error.** The first
you'll know about it is when your tests start failing — or when the user
calls.

**The generated alternative.** Take the schema and use it to generate the
source code for the structures. Now, whenever the schema changes, the code
used to access it also changes, automatically. If a column is removed, then
its corresponding field in the structure will disappear, and any higher-level
code that uses that column will fail to compile. **You've caught the error at
compile time, not in production.**

**The condition.** Of course, this scheme works only if you make the code
generation part of the build process itself.

**Where the schema comes from.** If the schema is held in a flat file — for
example, as `create table` statements — then a relatively simple script can
parse it and generate the source. Alternatively, if you use a tool to create
the schema directly in the database, then you should be able to extract the
information you need directly from the database's data dictionary.

#### Case 2: two programming languages in one application

When different programming languages are used in the same application, each
code base will need some information in common — data structures, message
formats, and field names, for example.

**Rather than duplicate this information, use a code generator.** Sometimes
you can parse the information out of the source files of one language and use
it to generate code in a second language. Often, though, it is simpler to
express it in a simpler, language-neutral representation and generate the
code for both languages.

**The neutral-representation format.** In the input file, lines starting with
`M` flag the start of a message definition, `F` lines define fields, and `E`
is the end of the message. Separate the parsing of the flat file
representation from the code generation, so that adding a new output language
means adding an output stage, not a new parser.

### Code generators needn't be complex

All this talk of active this and passive that may leave you with the
impression that code generators are complex beasts. They needn't be.

**Normally the most complex part is the parser, which analyses the input
file. Keep the input format simple, and the code generator becomes simple.**
The actual code generation is basically print statements.

### Code generators needn't generate code

Although many of the examples show code generators that produce program
source, this needn't always be the case. You can use code generators to write
just about any output: HTML, XML, plain text — any text that might be an input
somewhere else in your project.

**Test.** For each generator in your project, is it wired into the build? An
active generator invoked by hand is a passive generator that people have
forgotten about — and its output will drift.

### Exercise the section poses

Write a code generator that takes the message-definition input file described
above, and generates output in two languages of your choice. Try to make it
easy to add new languages.

Source: `Code Generators — Ch3 §Code Generators; Tip 29`

## Cross-references the sections give

Text Manipulation → The Evils of Duplication.

Code Generators → The Evils of Duplication; The Power of Plain Text; Evil
Wizards; Ubiquitous Automation.
