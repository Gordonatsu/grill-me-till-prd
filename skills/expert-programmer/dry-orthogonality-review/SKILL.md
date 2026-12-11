---
name: dry-orthogonality-review
description: Review code, designs and documentation for duplicated knowledge and interdependency — classify every duplication by its kind, test for orthogonality across teams, design, toolkits, code, tests and docs, and check that irreversible decisions have been kept reversible. Reach for it when auditing a module or a whole codebase, when a change keeps rippling, when the same rule appears in more than one place, or when a vendor, platform or deployment decision is being locked in.
disable-model-invocation: true
---

# DRY and Orthogonality Review

Two axes, one review. **DRY** minimises duplication *within* a system. **Orthogonality** reduces the interdependency *among* a system's components. Used together, they produce systems that are more flexible, more understandable, and easier to debug, test and maintain.

Run this review against a module, a package, a diff, or a whole codebase. Work the steps in order; report findings with file and line.

## 1. Name the knowledge, then count its representations

**DRY — Don't Repeat Yourself** (Tip 11).

> Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

Note the word **knowledge**, not text. Two identical lines of code can be two different pieces of knowledge (fine). Two different-looking lines can be one piece of knowledge (not fine). The test is: *if this fact changes, how many places must I edit?*

It isn't a question of whether you'll remember to change all of them. It's a question of when you'll forget.

## 2. Classify every duplication you find

Most duplication falls into one of four kinds. The kind determines the fix.

| Kind | How it arises | Fix |
|---|---|---|
| **Imposed** | Developers feel they have no choice — the environment seems to require duplication. | Generate one representation from the other. Make the process *active*, not a one-time conversion. |
| **Inadvertent** | Developers don't realise they are duplicating information. | Normalise against the underlying business model. |
| **Impatient** | Developers get lazy and duplicate because it seems easier. | Discipline: spend the time up front. Shortcuts make for long delays. |
| **Interdeveloper** | Multiple people on a team, or on different teams, duplicate a piece of information. | Communication, a clear design, a strong technical project leader, a well-understood division of responsibilities. |

### Imposed duplication — the techniques

- **Multiple representations of information.** You need the same structure in two languages, or a class whose attributes mirror a database schema, or excerpts of programs that are also compiled and tested. Write a simple filter or code generator. Build structures in multiple languages from a common metadata representation each time the software is built. Generate class definitions from the online schema, or from the metadata used to build the schema. **The trick is to make the process active: this cannot be a one-time conversion, or you're back to duplicating data.**
- **Documentation in code.** Keep the low-level knowledge in the code, where it belongs, and reserve comments for other, high-level explanations. Otherwise every change means changing both the code and the comments, and the comments will inevitably become out of date — and untrustworthy comments are worse than no comments at all.
- **Documentation and code.** Both contain representations of the same knowledge. Generate the tests, or the docs, from the authoritative source. One team generated their acceptance tests programmatically from the client's test specification; when the client amended the specification, the test suite changed automatically, and generating acceptance tests took seconds.
- **Language issues.** Languages that separate interface from implementation impose duplication. There is no easy technique — you are generally stuck with what you're given. The consolation: a header that disagrees with the implementation produces a compilation or linkage error, so you are told early. Do not duplicate a function or class header comment between the two files. Use the header to document interface issues and the implementation to document the details users don't need to know.

### Inadvertent duplication — normalise

Two shapes to look for:

- **The same attribute on two objects.** A truck has a driver; a delivery route has a driver. Sally calls in sick — which one do you change? Normalise according to the underlying business model: does a truck really have a driver as part of its attribute set? Does a route? Or is there a third object that knits together a driver, a truck and a route?
- **Mutually dependent data elements.** A `Line` with `start`, `end` and `length`. The length is defined by the start and end: change a point and the length changes. Make it a calculated field.

**The escape hatch, and its rule.** You may violate DRY for performance — caching an expensive computation. The trick is to **localise the impact**: the violation must not be exposed to the outside world, so only the methods within the class have to keep things straight. This is why, where possible, you should always use accessor functions to read and write object attributes: it makes it easier to add functionality such as caching later.

### Impatient duplication — the tell

You are about to copy a routine and make a few changes. You are about to use a literal number here, and here, and here, because changing the header rebuilds the whole project. You are about to copy a class from the runtime library and modify it.

Remember: **shortcuts make for long delays.** You may save seconds now at the potential loss of hours later. Impatient duplication is easy to detect and handle; it takes discipline and a willingness to spend time up front to save pain later.

### Interdeveloper duplication — the hardest

Entire sets of functionality may be inadvertently duplicated, and that duplication can go undetected for years. One audit found more than 10,000 programs, each containing its own version of Social Security number validation.

- At a high level: a clear design, a strong technical project leader, a well-understood division of responsibilities.
- At the module level: commonly needed functionality or data that doesn't fall into an obvious area of responsibility gets implemented many times over. Encourage active and frequent communication. Set up forums to discuss common problems, retaining a permanent history. Appoint a team member as **project librarian** whose job is to facilitate the exchange of knowledge. Have a central place in the source tree where utility routines and scripts can be deposited. Read other people's source code and documentation, informally or in code reviews — you're not snooping, you're learning from them. The access is reciprocal.

## 3. Make it easy to reuse

**Make It Easy to Reuse** (Tip 12). Foster an environment where it's easier to find and reuse existing stuff than to write it yourself. **If it isn't easy, people won't do it. And if you fail to reuse, you risk duplicating knowledge.**

- One command to find it. One place to put it. One owner.
- If your project's answer to "where would a date-parsing helper live?" is "I don't know", you will get a second one.

## 4. Test for orthogonality

**Eliminate Effects Between Unrelated Things** (Tip 13). Two or more things are orthogonal if changes in one do not affect any of the others. In a well-designed system the database code is orthogonal to the user interface: you can change the interface without affecting the database, and swap databases without changing the interface.

Design components that are **self-contained**: independent, with a single, well-defined purpose (cohesion). When components are isolated from one another, you know you can change one without worrying about the rest. As long as you don't change a component's external interfaces, you won't cause problems that ripple through the entire system.

**The orthogonal design test.** Once you have your components mapped out, ask: *If I dramatically change the requirements behind a particular function, how many modules are affected?* In an orthogonal system, the answer should be **one**. Moving a button on a GUI panel should not require a change in the database schema. Adding context-sensitive help should not change the billing subsystem.

**The real-world decoupling test.** Ask how decoupled your design is from changes in the real world. Are you using a telephone number as a customer identifier? What happens when the phone company reassigns area codes? **Don't rely on the properties of things you can't control.**

### What orthogonality buys you

**Productivity.** Changes are localised, so development and testing time are reduced; small self-contained components are easier to write than one large block, and can be designed, coded, unit tested and then forgotten — no need to keep changing existing code as you add new code. It promotes reuse: components with specific, well-defined responsibilities combine in ways their original implementors never envisioned. And there is a subtle gain: if one component does M distinct things and another does N, and they are orthogonal, the combination does M × N things. If they are not orthogonal there is overlap, and the result does less.

**Reduced risk.** Diseased sections of code are isolated — a sick module is less likely to spread symptoms, and is easier to slice out and replace. The system is less fragile: small changes and fixes generate problems restricted to that area. It will probably be better tested, because testing components is easier. And you will not be as tightly tied to a particular vendor, product or platform, because the interfaces to those third-party components are isolated to smaller parts of the development.

### Where to apply it

| Area | Apply |
|---|---|
| **Project teams** | Organise into groups with well-defined responsibilities and minimal overlap. Start by separating infrastructure from application: each major infrastructure component gets its own subteam, and each obvious division of application functionality is similarly divided, then adjust to the people you have. **Measure:** how many people need to be involved in discussing each requested change? The larger the number, the less orthogonal the group. |
| **Design** | Compose the system of cooperating modules, each implementing functionality independent of the others. Organise them into layers, each providing a level of abstraction. Because each layer uses only the abstractions provided by the layers below it, you can change underlying implementations without affecting code, and layering reduces the risk of runaway dependencies between modules. |
| **Toolkits and libraries** | When you bring in a toolkit or a library from other team members, ask whether it imposes changes on your code that shouldn't be there. If an object persistence scheme is transparent, it's orthogonal. If it requires you to create or access objects in a special way, it isn't. Keeping such details isolated makes it easier to change vendors later. Expressing cross-cutting concerns declaratively as metadata, outside any code, keeps the application code orthogonal. |
| **Coding** | See step 5. |
| **Testing** | An orthogonal system is easier to test: interactions are formalised and limited, so more testing happens at module level, which is far easier to specify and perform than integration testing. **Building unit tests is itself a test of orthogonality** — what does it take to build and link a unit test? Do you have to drag in a large percentage of the rest of the system just to get a test to compile or link? If so, you have found a module that is not well decoupled. **Bug fixing is another assessment:** how localised is the fix? One module, or scattered throughout the system? When you make a change, does it fix everything, or do other problems mysteriously arise? Tag bug fixes on check-in and run monthly reports on the number of source files affected per fix. |
| **Documentation** | The axes are content and presentation. With truly orthogonal documentation you can change the appearance dramatically without changing the content. Use style sheets and macros. |

## 5. Hold orthogonality while you code

Every time you write code you run the risk of reducing the orthogonality of your application. Unless you constantly monitor not just what you are doing but also the larger context of the application, you might unintentionally duplicate functionality in some other module, or express existing knowledge twice.

- **Keep your code decoupled.** Write shy code — modules that don't reveal anything unnecessary to other modules and that don't rely on other modules' implementations. Try the Law of Demeter. If you need to change an object's state, get the object to do it for you. That keeps your code isolated from the other code's implementation.
- **Avoid global data.** Every time your code references global data, it ties itself into the other components that share that data. Even globals you intend only to read can lead to trouble — for example if you suddenly need to make the code multithreaded. Explicitly pass any required context into your modules: as constructor parameters in object-oriented applications, or as a context structure you pass references to elsewhere. **Be careful with singletons** — many people use them as a kind of global variable, and they can lead to unnecessary linkage.
- **Avoid similar functions.** A set of functions that all look alike — sharing common code at the start and end but with a different central algorithm — is a symptom of structural problems. Duplicate code is a symptom, not the disease. Look at the Strategy pattern for a better implementation.

Get into the habit of being constantly critical of your code. Look for opportunities to reorganise it to improve its structure and orthogonality. That process is refactoring.

## 6. Check reversibility

**There Are No Final Decisions** (Tip 14).

Nothing is forever — and if you rely heavily on some fact, you can almost guarantee that it will change. With every critical decision, the project team commits to a smaller target — a narrower version of reality that has fewer options. By the time many critical decisions have been made, the target becomes so small that if it moves, you miss. And you may miss by a huge amount.

**The mistake lies in assuming that any decision is cast in stone — and in not preparing for the contingencies that might arise. Instead of carving decisions in stone, think of them more as being written in the sand at the beach. A big wave can come along and wipe them out at any time.**

Keeping to DRY, decoupling and metadata means you don't have to make as many critical, irreversible decisions. We don't always make the best decisions the first time around: we commit to a technology only to discover we can't hire enough people with the necessary skills; we lock in a vendor just before they get bought out; requirements, users and hardware change faster than we can get the software developed.

**The reversibility tests:**

- **Vendor swap.** If you really abstracted the idea of a database out — to the point where it simply provides persistence as a service — you have the flexibility to change horses in midstream. If calls to the third-party product are entangled throughout the code, you are out of luck.
- **Deployment swap.** Suppose the project begins as client-server, then marketing decides servers are too expensive and they want a stand-alone version. Since it's just a deployment issue, it shouldn't take more than a few days. If it would take longer, you haven't thought about reversibility. The other direction matters too: a stand-alone product that needs to be deployed client-server or n-tier should not be hard either.
- **Platform swap.** Are you developing for a particular version of an OS? How hard will it be to support others? If you keep decisions soft and pliable it won't be hard at all. If you have poor encapsulation, high coupling, and hard-coded logic or parameters in the code, it might be impossible.
- **Configuration, not recompilation.** Not sure how marketing wants to deploy the system? Think about it up front and you can support stand-alone, client-server or n-tier just by changing a configuration file.

**Normally you can hide a third-party product behind a well-defined, abstract interface** — in fact, it has always been possible on every project. But suppose you couldn't isolate it that cleanly. If you had to sprinkle certain statements liberally throughout the code, put that requirement in metadata and use some automatic mechanism to insert the statements into the code itself. **Whatever mechanism you use, make it reversible. If something is added automatically, it can be taken out automatically as well.**

No one knows what the future may hold, especially not us. So enable your code to rock-n-roll: to "rock on" when it can, to roll with the punches when it must.

## Review output

For each finding, report:

- Location — file and line, or module boundary.
- Axis — duplication (which of the four kinds) or orthogonality (which area) or reversibility.
- The knowledge or the coupling — stated in one sentence.
- Fix — the specific technique above, or "board it up" if it cannot be fixed now.
- Ripple — how many other places must change today if this one does.

**Verdict signals for the whole system:** if people are desperately struggling to make changes, and every change seems to cause four other things to go wrong, the project is probably not orthogonally designed and coded. Remember the helicopter. It's time to refactor.

## References

- `references/duplication.md` — DRY in depth, the four kinds of duplication and their techniques, and making reuse easy, with source citations.
- `references/orthogonality-and-reversibility.md` — what orthogonality is, its productivity and risk benefits, its application to teams, design, toolkits, coding, testing and documentation, and reversibility, with source citations.
