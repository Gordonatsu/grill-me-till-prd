---
name: tracer-bullets-and-prototypes
description: Decide between building an end-to-end skeleton you keep and a throwaway experiment you learn from, then write the parts that must change often in the vocabulary of the problem domain. Reach for it at the start of a new build, when requirements are vague, or when a risky unknown needs settling before you commit.
disable-model-invocation: true
---

# Tracer Bullets, Prototypes and Domain Languages

Three tools for reducing the cost of being wrong. They are not the same thing; pick deliberately.

| | Tracer bullet | Prototype |
|---|---|---|
| Goal | Find the target — prove the whole system hangs together | Learn — answer a few specific questions |
| Code you produce | Lean but complete; **not disposable** | **Disposable** |
| What happens next | You flesh it out; the skeleton stays | You throw it away and recode properly |
| Contains | All the error checking, structuring, documentation and self-checking any production code has | Wrong results, missing error handling, no docs |
| Best when | You need to know how the application as a whole hangs together | A specific aspect carries risk or is unproven |

Think of prototyping as the reconnaissance and intelligence gathering that takes place before a single tracer bullet is fired.

## Tracer bullets

**Use Tracer Bullets to Find the Target** (Tip 15).

There are two ways to fire a machine gun in the dark. You can calculate range, elevation and azimuth, model the environment, consult the tables, and hope. Or you can use tracer bullets — ammunition that leaves a visible pyrotechnic trail, so you see immediately whether you are hitting the target, and adjust.

Use tracer code when you are not 100% certain of where you are going: requirements are vague, the algorithms, techniques, languages or libraries are unfamiliar, and the environment will change before you finish.

**Procedure**

1. Build the framework end to end: the front end, the libraries that represent the domain objects, and the structure for converting between them.
2. Wire every component together with trivial but real implementations — a query that lists all rows in a table, a first-come-first-served packing algorithm, a simple working UI.
3. Verify the whole path works: UI talks to libraries, libraries serialise and unserialise, the server generates the target query.
4. Show it. Then add functionality by augmenting each component of the tracer code in parallel — when the UI adds a new query type, the library grows and the query generation gets more sophisticated.

**Tracer code is not disposable.** You write it for keeps. It contains all the error checking, structuring, documentation and self-checking that any piece of production code has. It simply is not fully functional.

### The five advantages

- **Users get to see something working early.** If you have communicated what you are doing, they know they are seeing something immature. They will not be disappointed by a lack of functionality; they will be ecstatic to see visible progress, and they will tell you how close to the target each iteration is.
- **Developers build a structure to work in.** The most daunting piece of paper is the one with nothing written on it. Once the end-to-end interactions are embodied in code, your team does not need to pull as much out of thin air.
- **You have an integration platform.** The system is connected end to end, so you have an environment to add new unit-tested pieces to. Instead of a big-bang integration, you integrate every day, often many times a day. The impact of each change is more apparent and the interactions more limited, so debugging and testing are faster and more accurate.
- **You have something to demonstrate.** Project sponsors want demos at the most inconvenient times. With tracer code you always have something to show.
- **You have a better feel for progress.** Developers tackle use cases one by one. It is far easier to measure performance and demonstrate progress, and you avoid monolithic blocks of code reported as 95% complete week after week.

### Tracer bullets don't always hit their target

Tracer bullets show what you are hitting. This may not always be the target. You then adjust your aim until they are on target. That is the point.

Do not be surprised if your first couple of attempts miss: the user says "that's not what I meant," data you need isn't available when you need it, or performance problems seem likely. Work out how to change what you have to bring it nearer the target. A small body of code has low inertia — it is easy and quick to change.

## Prototypes

**Prototype to Learn** (Tip 16). Prototyping is a learning experience. Its value lies not in the code produced, but in the lessons learned.

Build prototypes to analyse and expose risk, and to offer chances for correction at a greatly reduced cost. Target a prototype at one or more specific aspects of a project.

Prototypes need not be code. Post-it notes are great for prototyping dynamic things such as workflow and application logic. A user interface can be prototyped as a drawing on a whiteboard, a nonfunctional mock-up in a design tool, or an interface builder.

### What to prototype

Anything that carries risk. Anything that hasn't been tried before, or that is absolutely critical to the final system. Anything unproven, experimental, or doubtful. Anything you aren't comfortable with:

- Architecture
- New functionality in an existing system
- Structure or contents of external data
- Third-party tools or components
- Performance issues
- User interface design

### What details you may ignore

- **Correctness.** You may be able to use dummy data where appropriate.
- **Completeness.** The prototype may function only in a very limited sense — perhaps one preselected piece of input data and one menu item.
- **Robustness.** Error checking is likely to be incomplete or missing entirely. If you stray from the predefined path, the prototype may crash and burn in a glorious display of pyrotechnics. That's okay.
- **Style.** Prototype code probably doesn't have much in the way of comments or documentation. You may produce reams of documentation as a result of your experience with the prototype, but comparatively very little on the prototype system itself.

Because a prototype should gloss over details and focus on specific aspects, implement it in a very high-level language — higher than the rest of the project. A high-level scripting language lets you defer many details (including specifying data types) and still produce a functional, if incomplete or slow, piece of code. If you are investigating absolute — not relative — performance, you will need to stick to a language close in performance to the target language. Scripting languages also work well as glue to combine low-level pieces into new configurations.

### Prototyping architecture

Unlike tracer bullets, none of the individual modules in an architectural prototype need to be particularly functional. You may not even need to code — prototype on a whiteboard, with Post-it notes or index cards. Look for how the system hangs together as a whole, deferring details:

- Are the responsibilities of the major components well defined and appropriate?
- Are the collaborations between major components well defined?
- Is coupling minimized?
- Can you identify potential sources of duplication?
- Are interface definitions and constraints acceptable?
- Does every module have an access path to the data it needs during execution? Does it have that access when it needs it?

This last item tends to generate the most surprises and the most valuable results from the prototyping experience.

### How not to use prototypes

Before you embark on any code-based prototyping, make sure that everyone understands that you are writing disposable code.

- Prototypes can be deceptively attractive to people who don't know that they are just prototypes. You must make it very clear that this code is disposable, incomplete, and unable to be completed.
- It is easy to become misled by the apparent completeness of a demonstrated prototype, and project sponsors or management may insist on deploying the prototype — or its progeny — if you don't set the right expectations. Remind them that you can build a great prototype of a new car out of balsa wood and duct tape, but you wouldn't try to drive it in rush-hour traffic.
- If you feel there is a strong possibility in your environment or culture that the purpose of prototype code may be misinterpreted, you may be better off with the tracer bullet approach. You will end up with a solid framework on which to base future development.
- If you find yourself in an environment where you cannot give up the details, ask yourself if you are really building a prototype at all. Perhaps a tracer bullet style of development would be more appropriate.

## Domain languages

**Program Close to the Problem domain** (Tip 17).

Computer languages influence how you think about a problem. Conversely — and more importantly — the language of the problem domain may also suggest a programming solution.

Write code using the vocabulary of the application domain. In some cases, go to the next level and actually program using the vocabulary, syntax and semantics — the language — of the domain.

When you listen to users of a proposed system, they might be able to tell you exactly how it should work:

> Listen for transactions defined by ABC Regulation 12.3 on a set of X.25 lines, translate them to XYZ Company's format 43B, retransmit them on the satellite uplink, and store for future analysis.

If your users have a number of such well-bounded statements, invent a mini-language tailored to the application domain that expresses exactly what they want:

```
From X25LINE1 (Format=ABC123) {
    Put TELSTAR1 (Format=XYZ43B);
    Store DB;
}
```

This language need not be executable. Initially it could be simply a way of capturing the user's requirements — a specification. Then consider taking it a step further and actually implementing the language. Your specification has become executable code.

When a new requirement arrives — transactions with negative balances shouldn't be stored and should be sent back in the original format — it is a small edit, not a recompile.

We are not suggesting that your end users actually program in these languages. You are giving yourself a tool that lets you work closer to their domain.

**Remember there are many users of an application.** There is the end user, who understands the business rules and the required outputs. There are also secondary users: operations staff, configuration and test managers, support and maintenance programmers, and future generations of developers. Each has their own problem domain, and you can generate mini-environments and languages for all of them.

### Domain-specific errors

If you are writing in the problem domain, you can also perform domain-specific validation, reporting problems in terms your users can understand. If the user misspells the format name, a general-purpose language gives you `Syntax error: undeclared identifier`. A mini-language lets you say:

```
"AB123" is not a format. Known formats are ABC123, XYZ43B, PDQB, and 42.
```

### Implementing a mini-language

- **Line-oriented, easily parsed format.** At its simplest, and in practice the form used most: parse with `switch` statements, or regular expressions in a scripting language. Design it so adding a new command is simple.
- **A more complex language with a formal syntax.** Define the syntax first using a notation such as BNF. Once you have the grammar specified, it is normally trivial to convert it into the input syntax for a parser generator.
- **Extend an existing language.** Integrate application-level functionality with an embedded scripting language so you can write in the domain's vocabulary.

### Data languages and imperative languages

**Data languages** produce some form of data structure used by an application — often configuration information. A sendmail config file is a data language; so is a resource file describing menus, widgets and dialogs. Both are compiled or read to generate a data structure.

**Imperative languages** go a step further: the language is actually executed, and so can contain statements, control constructs and the like. Use your own imperative language to ease program maintenance — for example, scripting a legacy screen-scraping interaction so that when the mainframe application changes and fields move, the maintainer updates a high-level description rather than grovelling around in low-level code.

### Stand-alone and embedded languages

A mini-language doesn't have to be used directly by the application to be useful. Many times you use a specification language to create artifacts — including metadata — that are compiled, read in, or otherwise used by the program itself. Invent one common language to express a database schema, then generate all the forms you need from it: SQL, application types, web pages, and others. The application never uses the specification directly; it relies on the output produced from it.

It is also common to embed high-level imperative languages directly into your application so that they execute when your code runs. You can change your application's behaviour by changing the scripts it reads, all without compiling.

### Easy development or easy maintenance?

Since it takes extra effort to implement, why choose a more complex grammar? The trade-off is **extendibility and maintenance**. Code for parsing a "real" language may be harder to write, but it will be much easier for people to understand and to extend in the future. Languages that are too simple may be easy to parse but can be cryptic.

Given that most applications exceed their expected lifetimes, you are probably better off biting the bullet and adopting the more complex and readable language up front. The initial effort will be repaid many times in reduced support and maintenance costs.

## References

- `references/tracer-bullets.md` — tracer code: when, how, what it must contain, and what to do when it misses.
- `references/prototypes.md` — prototyping: what to prototype, what to ignore, architecture prototypes, and how not to use them.
- `references/domain-languages.md` — mini-languages: implementing them, data vs imperative, stand-alone vs embedded, and the maintainability trade-off.
