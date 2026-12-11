# The Evils of Duplication

Giving a computer two contradictory pieces of knowledge was Captain James T. Kirk's preferred way of disabling a marauding artificial intelligence. Unfortunately, the same principle can be effective in bringing down your code.

As programmers, we collect, organise, maintain and harness knowledge. We document knowledge in specifications, we make it come alive in running code, and we use it to provide the checks needed during testing.

**Knowledge isn't stable. It changes — often rapidly.** Your understanding of a requirement may change following a meeting with the client. The government changes a regulation and some business logic gets outdated. Tests may show that the chosen algorithm won't work. All this instability means we spend a large part of our time in maintenance mode, reorganising and re-expressing the knowledge in our systems.

**Programmers are constantly in maintenance mode.** Most people assume maintenance begins when an application is released — that it means fixing bugs and enhancing features. They are wrong. Our understanding changes day by day. New requirements arrive as we are designing or coding. Perhaps the environment changes. Maintenance is not a discrete activity, but a routine part of the entire development process.

When we perform maintenance, we have to find and change the representations of things — those capsules of knowledge embedded in the application. The problem is that it is easy to duplicate knowledge in the specifications, processes and programs that we develop, and when we do so, we invite a maintenance nightmare — one that starts well before the application ships.

## The DRY principle

> **Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.**

**DRY — Don't Repeat Yourself** (Tip 11).

The alternative is to have the same thing expressed in two or more places. If you change one, you have to remember to change the others, or, like the alien computers, your program will be brought to its knees by a contradiction.

**It isn't a question of whether you'll remember: it's a question of when you'll forget.**

## How does duplication arise?

Most duplication falls into one of four categories — the four i's:

- **Imposed duplication.** Developers feel they have no choice — the environment seems to require duplication.
- **Inadvertent duplication.** Developers don't realise that they are duplicating information.
- **Impatient duplication.** Developers get lazy and duplicate because it seems easier.
- **Interdeveloper duplication.** Multiple people on a team (or on different teams) duplicate a piece of information.

## Imposed duplication

Sometimes duplication seems to be forced on us. Project standards may require documents that contain duplicated information, or documents that duplicate information in the code. Multiple target platforms each require their own programming languages, libraries and development environments, which makes us duplicate shared definitions and procedures. Programming languages themselves require certain structures that duplicate information.

And yet often there are ways of keeping each piece of knowledge in one place, honouring DRY and making our lives easier at the same time.

### Multiple representations of information

At the coding level, we often need the same information represented in different forms. Maybe we are writing a client-server application using different languages on the client and server, and need to represent some shared structure on both. Perhaps we need a class whose attributes mirror the schema of a database table. Maybe we are writing a book and want to include excerpts of programs that will also be compiled and tested.

With a bit of ingenuity you can normally remove the need for duplication. Often the answer is to write a simple filter or code generator.

- Structures in multiple languages can be built from a common metadata representation using a simple code generator each time the software is built.
- Class definitions can be generated automatically from the online database schema, or from the metadata used to build the schema in the first place.
- Code excerpts can be inserted by a preprocessor each time the text is formatted.

**The trick is to make the process active: this cannot be a one-time conversion, or we're back in a position of duplicating data.**

### Documentation in code

Programmers are taught to comment their code: good code has lots of comments. Unfortunately, they are never taught *why* code needs comments: bad code requires lots of comments.

DRY tells us to keep the low-level knowledge in the code, where it belongs, and reserve the comments for other, high-level explanations. Otherwise we are duplicating knowledge, and every change means changing both the code and the comments. The comments will inevitably become out of date, and **untrustworthy comments are worse than no comments at all.**

### Documentation and code

You write documentation, then you write code. Something changes, and you amend the documentation and update the code. The documentation and code both contain representations of the same knowledge. And we all know that in the heat of the moment, with deadlines looming and important clients clamouring, we tend to defer the updating of documentation.

**Worked example.** A team working on an international telex switch had a client who demanded an exhaustive test specification and required that the software pass all tests on each delivery. To ensure the tests accurately reflected the specification, the team **generated them programmatically from the document itself**. When the client amended their specification, the test suite changed automatically. Once the team convinced the client the procedure was sound, generating acceptance tests typically took only a few seconds.

**Procedure:** find the authoritative source, and derive the other representation from it on every build.

### Language issues

Many languages impose considerable duplication in the source, often when the language separates a module's interface from its implementation: header files that duplicate the names and type information of exported variables, functions and classes; interface specifications for remote calls that duplicate the code implementing them.

There is no easy technique for overcoming the requirements of a language. While some development environments hide the need for header files by generating them automatically, you are generally stuck with what you are given.

The consolation: with most language-based issues, **a header that disagrees with the implementation will generate some form of compilation or linkage error.** You can still get things wrong, but at least you will be told about it fairly early on.

**Do not duplicate a function or class header comment between the two files.** Use header files to document interface issues, and implementation files to document the nitty-gritty details that users of your code don't need to know.

## Inadvertent duplication

Sometimes duplication comes about as the result of mistakes in the design.

### The same attribute on two objects

From the distribution industry. Analysis reveals that, among other attributes, a truck has a type, a licence number and a driver. Similarly, a delivery route is a combination of a route, a truck and a driver. We code up classes based on this understanding.

But what happens when Sally calls in sick and we have to change drivers? Both `Truck` and `DeliveryRoute` contain a driver. Which one do we change? Clearly this duplication is bad.

**Normalise it according to the underlying business model.** Does a truck really have a driver as part of its underlying attribute set? Does a route? Or maybe there needs to be a third object that knits together a driver, a truck and a route. Whatever the eventual solution, avoid this kind of unnormalised data.

### Mutually dependent data elements

A slightly less obvious kind of unnormalised data occurs when multiple data elements are mutually dependent.

```java
class Line {
    public Point start;
    public Point end;
    public double length;   // duplication: defined by start and end
}
```

At first sight this looks reasonable. A line clearly has a start and an end, and will always have a length, even if it is zero. But the length is defined by the start and end points: change one of the points and the length changes. Make the length a calculated field:

```java
class Line {
    public Point start;
    public Point end;
    public double length() { return start.distanceTo(end); }
}
```

**Test:** for each field, ask whether it can be derived from the others. If it can, it is not knowledge — it is a cache with no invalidation rule.

### Violating DRY for performance — and localising the impact

Later in development you may choose to violate DRY for performance reasons. This frequently happens when you need to cache data to avoid repeating expensive operations.

**The trick is to localise the impact.** The violation must not be exposed to the outside world: only the methods within the class have to worry about keeping things straight.

```java
class Line {
    private boolean changed;
    private double  length;
    private Point   start;
    private Point   end;

    public void setStart(Point p) { start = p; changed = true; }
    public void setEnd(Point p)   { end   = p; changed = true; }

    public Point getStart() { return start; }
    public Point getEnd()   { return end; }

    public double getLength() {
        if (changed) {
            length  = start.distanceTo(end);
            changed = false;
        }
        return length;
    }
}
```

**Where possible, always use accessor functions to read and write the attributes of objects.** It makes it easier to add functionality such as caching in the future. This ties in with the Uniform Access principle: all services offered by a module should be available through a uniform notation, which does not betray whether they are implemented through storage or through computation.

## Impatient duplication

Every project has time pressures — forces that can drive the best of us to take shortcuts.

- Need a routine similar to one you have written? You will be tempted to copy the original and make a few changes.
- Need a value to represent the maximum number of points? If you change the header file the whole project gets rebuilt — so maybe just use a literal number here, and here, and here.
- Need a class like one in the runtime library? The source is available, so why not copy it and make the changes you need?

**If you feel this temptation, remember the aphorism "shortcuts make for long delays."** You may well save some seconds now, but at the potential loss of hours later.

The Y2K fiasco was caused in large part by the laziness of developers not parameterising the size of date fields or implementing centralised libraries of date services.

Impatient duplication is an easy form to detect and handle, but it takes discipline and a willingness to spend time up front to save pain later.

## Interdeveloper duplication

Perhaps the hardest type of duplication to detect and handle occurs between different developers on a project. Entire sets of functionality may be inadvertently duplicated, and that duplication could go undetected for years, leading to maintenance problems.

A U.S. state surveyed its governmental computer systems for Y2K compliance. The audit turned up more than 10,000 programs, **each containing its own version of Social Security number validation.**

**At a high level:** deal with it by having a clear design, a strong technical project leader, and a well-understood division of responsibilities within the design.

**At the module level:** the problem is more insidious. Commonly needed functionality or data that doesn't fall into an obvious area of responsibility can get implemented many times over.

- Encourage **active and frequent communication** between developers.
- Set up **forums to discuss common problems** — nonintrusive, works across sites, and retains a permanent history of everything said.
- Appoint a team member as **project librarian**, whose job is to facilitate the exchange of knowledge.
- Have a **central place in the source tree** where utility routines and scripts can be deposited.
- **Read other people's source code and documentation**, informally or during code reviews. You're not snooping — you're learning from them. And remember the access is reciprocal: don't get twisted about other people poring through your code either.

## Make It Easy to Reuse (Tip 12)

What you're trying to do is foster an environment where it's easier to find and reuse existing stuff than to write it yourself. **If it isn't easy, people won't do it. And if you fail to reuse, you risk duplicating knowledge.**

**Test:** can a developer who needs a helper find the existing one in under a minute, with a single search, without asking anyone? If not, expect a second implementation.

## Source

- The Evils of Duplication — Ch2 §The Evils of Duplication; Tip 11
- How Does Duplication Arise? — Ch2 §The Evils of Duplication; Tip 11
- Imposed Duplication, Inadvertent Duplication, Impatient Duplication, Interdeveloper Duplication — Ch2 §The Evils of Duplication
- Make It Easy to Reuse — Ch2 §The Evils of Duplication; Tip 12
