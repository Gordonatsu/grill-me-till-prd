# Executable Documents and Publishing

## The problem: one fact, three copies

Suppose we have a specification that lists the columns in a database table.
We then have a separate set of SQL commands to create the actual table in
the database, and probably some kind of programming language record
structure to hold the contents of a row in the table.

**The same information is repeated three times.** Change any one of these
three sources, and the other two are immediately out of date. This is a clear
violation of the DRY principle.

## The procedure

1. **Choose the authoritative source of information.** This may be the
   specification, it may be a database schema tool, or it may be some third
   source altogether. It is now your model for this process.
2. **Find a way to export the information it contains as different views** — a
   database schema and a high-level language record, for example.
3. **Store the document as plain text with markup commands.** Then you can
   use text-manipulation tools to extract the schema and reformat it
   automatically.

Your document is now an integral part of the project development. **The only
way to change the schema is to change the document.** You are guaranteeing
that the specification, schema and code all agree. You minimize the amount of
work you have to do for each change, and you can update the views of the
change automatically.

**The general form.** We can generate API-level documentation from source
code in a similar fashion. The model is the source code: one view of the model
can be compiled; other views are meant to be printed out or viewed on the
Web. Our goal is always to work on the model — whether the model is the code
itself or some other document — and have all views updated automatically.

Suddenly, documentation isn't so bad.

**Test.** For each fact that appears in your project — a field name, a
default, an error string, a version number — can you name the one place it
lives? If it lives in two places, you do not have a model, you have two
models and a future bug.

Source: `Executable Documents — Ch8 §It's All Writing`

## What if my document isn't plain text?

More and more project documents are written using word processors that store
the file on disk in some proprietary format. That severely restricts your
options to process the document automatically. However, you still have a
couple of options.

### Option 1 — write macros

Most sophisticated word processors have a macro language. With some effort
you can program them to export tagged sections of your documents into the
alternative forms you need. If programming at this level is too painful, you
could always export the appropriate section into a standard-format plain text
file, and then use a text-manipulation tool to convert this into the final
forms.

### Option 2 — make the document subordinate

Rather than have the document as the definitive source, use another
representation. In the database example, you might want to use the schema as
the authoritative information. Then write a tool that exports this information
into a form that the document can import.

**Be careful, however.** You need to ensure that this information is imported
**every time the document is printed**, rather than just once when the
document is created.

**Test.** Delete the generated artefact and rebuild. If the fact does not come
back, the view is not derived — it is a copy, and it will drift.

Source: `What if My Document Isn't Plain Text? — Ch8 §It's All Writing (box)`

## Technical Writers

Up to this point the section has talked only about internal documentation —
written by the programmers themselves. What happens when you have
professional technical writers involved in the project?

All too often, programmers just throw material "over the wall" to technical
writers and let them fend for themselves to produce user manuals, promotional
pieces and so on.

**This is a mistake.** Just because programmers aren't writing these documents
doesn't mean that we can forsake pragmatic principles. We want the writers to
embrace the same basic principles that a Pragmatic Programmer does —
especially:

- honoring the DRY principle
- orthogonality
- the model-view concept
- the use of automation and scripting

Source: `Technical Writers — Ch8 §It's All Writing`

## Print It or Weave It

**The problem.** One problem inherent with published, paper documentation is
that it can become out of date as soon as it's printed. Documentation of any
form is just a snapshot.

### Publish online, with hyperlinks

So we try to produce all documentation in a form that can be published
online, on the Web, complete with hyperlinks.

- It's easier to keep this view of the documentation up to date than to track
  down every existing paper copy, burn it, and reprint and redistribute new
  copies.
- It's also a better way to address the needs of a wide audience.
- **Put a date stamp or version number on each Web page.** This way the reader
  can get a good idea of what's up to date, what's changed recently, and what
  hasn't.

### One source, many formats

Many times you need to present the same documentation in different formats: a
printed document, Web pages, online help, or perhaps a slide show. The typical
solution relies heavily on cut-and-paste, creating a number of new independent
documents from the original.

**This is a bad idea: a document's presentation should be independent of its
content.**

If you are using a markup system, you have the flexibility to implement as
many different output formats as you need. You can choose to have

```
<H1>Chapter Title</H1>
```

generate a new chapter in the report version of the document and title a new
slide in the slide show. Technologies such as XSL and CSS — two technologies
designed to help separate presentation from content — can be used to generate
multiple output formats from this one markup.

If you are using a word processor, you'll probably have similar capabilities.
If you remembered to use styles to identify different document elements, then
by applying different style sheets you can drastically alter the look of the
final output. Most word processors now allow you to convert your document to
formats such as HTML for Web publishing.

**Test.** Does your documentation repository contain more than one file that
says the same thing in a different font? Then presentation is not independent
of content, and you are maintaining the same fact twice.

Source: `Print It or Weave It — Ch8 §It's All Writing`

## Markup Languages

For large-scale documentation projects, look at the more modern schemes for
marking up documentation.

Many technical authors use **DocBook** to define their documents — an
SGML-based markup standard that carefully identifies every component in a
document. The document can be passed through a processing pipeline to render
it into any number of different formats. The Linux documentation project uses
DocBook to publish information in several formats from one source.

**The principle, independent of the tool.** As long as your original markup is
rich enough to express all the concepts you need (including hyperlinks),
translation to any other publishable form can be both easy and automatic. You
can produce online help, published manuals, product highlights for the Web
site, and even a tip-a-day calendar, all from the same source — which of
course is under source control and is built along with the nightly build.

**Modern equivalents.** DocBook's role is now played by Markdown with
front-matter, AsciiDoc, reStructuredText, MDX, and structured docs-as-code
toolchains. The selection criteria are unchanged: plain text, under version
control, semantically tagged, built by the same pipeline that builds the
code.

Source: `Markup Languages — Ch8 §It's All Writing`

## The closing rule

> Documentation and code are different views of the same underlying model,
> but the view is all that should be different. Don't let documentation become
> a second-class citizen, banished from the main project workflow. Treat
> documentation with the same care you treat code, and the users (and
> maintainers who follow) will sing your praises.

Source: `It's All Writing — Ch8 §It's All Writing; Tip 68`

## Cross-references the section gives

The Evils of Duplication; Orthogonality; The Power of Plain Text; Source Code
Control; It's Just a View; Programming by Coincidence; The Requirements Pit;
Ubiquitous Automation.
