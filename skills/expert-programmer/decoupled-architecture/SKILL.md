---
name: decoupled-architecture
description: Make code bend rather than break — minimise coupling between modules with the Law of Demeter, push details out of code into metadata, decouple in time by designing for concurrency and services, separate views from models, and coordinate workflow with blackboards. Reach for it when modules know too much about each other, when a change to a detail forces a recompile, when call order is baked into the design, or when a workflow has to be re-hardwired every time a rule changes.
disable-model-invocation: true
---

# Decoupled Architecture

Life doesn't stand still. Neither can the code you write. To keep up with today's near-frantic pace of change, write code that is as loose — as flexible — as possible. Otherwise you may find your code quickly becoming outdated, or too brittle to fix.

Five techniques, in the order you should apply them:

1. **Decouple modules** — minimise coupling; apply the Law of Demeter.
2. **Decouple details from code** — configure, don't integrate; put abstractions in code, details in metadata.
3. **Decouple in time** — analyse workflow to improve concurrency; design using services; always design for concurrency.
4. **Decouple views from models** — publish/subscribe and Model-View-Controller, well beyond GUIs.
5. **Decouple completely** — use blackboards to coordinate workflow.

## 1. Minimise coupling between modules

**Minimize Coupling Between Modules** (Tip 36).

"Shy" works two ways: don't reveal yourself to others, and don't interact with too many people. Organise your code into cells (modules) and limit the interaction between them. If one module gets compromised and has to be replaced, the other modules should be able to carry on.

**The general contractor model.** When you ask an object for a particular service, you want the service performed on your behalf. You do not want the object to give you a third-party object that you have to deal with to get the required service.

**The smell — train-wreck navigation:**

```java
public void plotDate(Date aDate, Selection aSelection) {
    TimeZone tz = aSelection.getRecorder().getLocation().getTimeZone();
    // ...
}
```

The plotting routine is now unnecessarily coupled to three classes — `Selection`, `Recorder` and `Location`. If someone changes `Location` so it no longer directly contains a `TimeZone`, you have to change your code as well.

**The fix — ask for what you need directly:**

```java
public void plotDate(Date aDate, TimeZone aTz) {
    // ...
}

plotDate(someDate, someSelection.getTimeZone());
```

`Selection` gets a method that returns the time zone on your behalf. The plotting routine doesn't care whether the time zone comes from the `Recorder` directly, from some contained object within `Recorder`, or whether `Selection` makes up a different time zone entirely. The selection routine, in turn, should probably just ask the recorder for its time zone, leaving it up to the recorder to get it from its contained `Location`.

### The Law of Demeter for functions

The Law of Demeter for functions attempts to minimise coupling between modules. **It tries to prevent you from reaching into an object to gain access to a third object's methods.** Write "shy" code that honours it as much as possible.

**Test:** a method should call methods only on itself, on its parameters, on objects it creates, and on objects held directly in its own instance variables — never on something it obtained by navigating through another object.

### Does it really make a difference?

Studies have shown that classes with larger **response sets** are more prone to error than classes with smaller response sets. A response set is the number of functions directly invoked by methods of the class. Following the Law of Demeter reduces the size of the response set in the calling class, so classes designed this way tend to have fewer errors.

**The cost.** As a "general contractor," your module must delegate and manage all subcontractors directly, without involving clients of your module. In practice that means writing a large number of wrapper methods that simply forward the request to a delegate. These impose both a runtime cost and a space overhead, which may be significant — even prohibitive — in some applications.

Balance the pros and cons for your application. In database schema design it is common practice to denormalise for performance. **A similar trade-off can be made here: by reversing the Law of Demeter and tightly coupling several modules, you may realise an important performance gain. As long as it is well known and acceptable for those modules to be coupled, your design is fine.**

### Symptoms of a combinatorial explosion of dependencies

If n objects all know about each other, then a change to just one object can result in the other n−1 objects needing changes. Watch for:

1. Large projects where the command to link a unit test is longer than the test program itself.
2. "Simple" changes to one module that propagate through unrelated modules in the system.
3. Developers who are afraid to change code because they aren't sure what might be affected.

Systems with many unnecessary dependencies are very hard and expensive to maintain, and tend to be highly unstable.

**Physical decoupling matters too.** Logical and physical design must proceed in tandem. Large projects that ignore the relationships among files, directories and libraries wind up with build cycles measured in days, and unit tests that drag in the entire system as support code. Undoing the damage done by cyclic dependencies is extremely difficult.

## 2. Configure, don't integrate

**Configure, Don't Integrate** (Tip 37).

Details mess up pristine code — especially if they change frequently. Every time you go in and change code to accommodate a change in business logic, or in the law, or in management's tastes of the day, you run the risk of breaking the system.

Make your systems highly configurable. Not just screen colours and prompt text, but deeply ingrained items such as the choice of algorithms, database products, middleware technology and user-interface style. **These items should be implemented as configuration options, not through integration or engineering.**

Use metadata to describe configuration options for an application: tuning parameters, user preferences, the installation directory, and so on.

**What metadata is.** Strictly, data about data — the most common example is a database schema or data dictionary, which describes fields in terms of names, storage lengths and other attributes, and which you should be able to access and manipulate just like any other data. In the broadest sense, metadata is any data that describes the application — how it should run, what resources it should use. **Typically metadata is accessed and used at runtime, not at compile time.**

**Put Abstractions in Code Details in Metadata** (Tip 38).

Adopt the general rule: **program for the general case, and put the specifics somewhere else — outside the compiled code base.** Think declaratively — specifying what is to be done, not how.

Benefits:

- It forces you to decouple your design, which results in a more flexible and adaptable program.
- It forces you to create a more robust, abstract design by deferring details — deferring them all the way out of the program.
- You can customise the application without recompiling it. You can also use this level of customisation to provide easy work-arounds for critical bugs in live production systems.
- Metadata can be expressed in a manner much closer to the problem domain than a general-purpose programming language might be.
- You may even be able to implement several different projects using the same application engine, but with different metadata.

**Defer definition of most details until the last moment, and leave the details as soft — as easy to change — as you can.**

### Business logic

Because business policy and rules are more likely to change than any other aspect of the project, maintain them in a very flexible format.

- Your purchasing application pays small suppliers in 45 days and large ones in 90. Make the definitions of the supplier types, as well as the time periods themselves, configurable. **Take the opportunity to generalise.**
- A system with horrendous workflow requirements — actions start and stop according to complex and changing business rules — should encode them in some kind of rule-based system embedded within the application. You configure it by writing rules, not cutting code.
- Less complex logic can be expressed using a mini-language, removing the need to recompile and redeploy when the environment changes.

### When to configure

Represent configuration metadata in plain text. But when should a program read it?

Many programs scan configuration only at startup, which is unfortunate — changing the configuration forces a restart. A more flexible approach is to write programs that can reload their configuration while they are running. This flexibility comes at a cost: it is more complex to implement.

**Decide by usage:** if it is a long-running server process, provide a way to reread and apply metadata while the program is running. For a small client GUI application that restarts quickly, you may not need to.

### Don't write dodo-code

Without metadata, your code is not as adaptable or flexible as it could be. Out in the real world, species that don't adapt die. The dodo didn't adapt to the presence of humans on Mauritius and quickly became extinct. **Don't let your project — or your career — go the way of the dodo.**

**Challenge:** for your current project, consider how much of the application might be moved out of the program itself to metadata. What would the resultant "engine" look like? Would you be able to reuse that engine in a different application?

## 3. Analyse workflow to improve concurrency

**Analyze Workflow to Improve Concurrency** (Tip 39).

Time is an often ignored aspect of software architectures. Two aspects matter: **concurrency** (things happening at the same time) and **ordering** (the relative positions of things in time).

We don't usually approach programming with either in mind. When people first design an architecture, things tend to be linear — do this and then always do that. But thinking this way leads to **temporal coupling**: method A must always be called before method B; only one report can be run at a time; you must wait for the screen to redraw before the button click is received. Tick must happen before tock.

This approach is not very flexible, and not very realistic.

**Procedure.** Model the users' workflow with an activity diagram: actions as rounded boxes; the arrow leaving an action leads either to another action (which can start once the first completes) or to a thick **synchronization bar**. Once all the actions leading into a synchronization bar are complete, you can proceed along any arrows leaving the bar. An action with no arrows leading into it can be started at any time.

Use activity diagrams to **maximise parallelism by identifying activities that could be performed in parallel, but aren't.**

Worked example — users describe making a piña colada as a serial list: open blender; open mix; put mix in blender; measure rum; pour in rum; add ice; close blender; liquefy for 2 minutes; open blender; get glasses; get umbrellas; serve. Drawn as an activity diagram, the top-level tasks — open blender, open mix, measure rum, get glasses, get umbrellas — can all happen concurrently up front; adding mix, rum and ice can happen in parallel later. **It can be eye-opening to see where the dependencies really exist.**

## 4. Design using services

**Design Using Services** (Tip 40).

Architect as independent, concurrent entities behind well-defined, consistent interfaces, communicating through work queues.

**Worked example — an OLTP system.** The simplest version reads a request and processes the transaction against the database. Instead, build a three-tier, multiprocessing distributed application where each component is an independent entity running concurrently with all the others. While this sounds like more work, it wasn't: taking advantage of temporal decoupling made it easier to write.

Constraints it addressed:

- Database operations take a relatively long time to complete.
- For each transaction, communication services must not block while a database transaction is being processed.
- Database performance suffers with too many concurrent sessions.
- Multiple transactions are in progress concurrently on each data line.

**The solution.** Each box is a separate process; processes communicate via work queues. Each input process monitors one incoming communication line and makes requests to the application server. All requests are **asynchronous**: as soon as the input process makes its current request, it goes back to monitoring the line for more traffic. The application server makes requests of the database process and is notified when the individual transaction is complete.

**The hungry consumer model** gives quick and dirty load balancing among multiple consumer processes. Replace the central scheduler with a number of independent consumer tasks and a centralised work queue. Each consumer task grabs a piece from the work queue and processes it. As each task finishes its work, it goes back to the queue for more. If any particular task gets bogged down, the others pick up the slack, and each individual component proceeds at its own pace. **Each component is temporally decoupled from the others.**

## 5. Always design for concurrency

**Always Design for Concurrency** (Tip 41).

Programming with threads imposes design constraints — and that is a good thing. Those constraints are so helpful that you should abide by them whenever you program. They help decouple code and fight programming by coincidence.

With linear code it is easy to make assumptions that lead to sloppy programming. Concurrency forces you to think things through more carefully — you're not alone at the party anymore.

- **Any global or static variables must be protected from concurrent access.** Now may be a good time to ask yourself why you need a global variable in the first place.
- **You need to present consistent state information, regardless of the order of calls.** When is it valid to query the state of your object? If your object is in an invalid state between certain calls, you may be relying on a coincidence that no one can call your object at that point in time.
- **Objects must always be in a valid state when called, and they can be called at the most awkward times.** If a windowing subsystem creates widgets and then shows them in two separate steps, and you are not allowed to set state until the widget is shown, you are relying on the fact that no other object can use the created widget until you have shown it. That may not be true in a concurrent system.
- This problem often shows up with **classes that define separate constructor and initialisation routines**, where the constructor doesn't leave the object in an initialised state. Use class invariants to avoid this trap.

### Cleaner interfaces

Thinking about concurrency and time-ordered dependencies leads to cleaner interfaces. The classic C routine `strtok` is not thread safe, but that isn't the worst part — look at the time dependency. You must make the first call with the variable you want to parse and all successive calls with `NULL`. Passing a non-NULL value restarts the parse on that buffer. Implicit state is retained between calls, so you can only use it on one buffer at a time.

The object form is much cleaner and more maintainable:

```java
StringTokenizer st1 = new StringTokenizer("this is a test");
StringTokenizer st2 = new StringTokenizer("this test will work");

while (st1.hasMoreTokens() && st2.hasMoreTokens()) {
    System.out.println(st1.nextToken());
    System.out.println(st2.nextToken());
}
```

It contains no surprises, and won't cause mysterious bugs in the future. **Prefer the interface that carries its own state over the one that remembers it for you.**

### Deployment

Once you have designed an architecture with an element of concurrency, the model becomes pervasive, and you can be flexible as to how the application is deployed: standalone, client-server or n-tier. By architecting your system as independent services, you can make the configuration dynamic as well. By planning for concurrency and decoupling operations in time, you have all these options — **including the stand-alone option, where you can choose not to be concurrent.**

Going the other way — trying to add concurrency to a nonconcurrent application — is much harder. If you design to allow for concurrency, you can more easily meet scalability or performance requirements when the time comes. And if the time never comes, you still have the benefit of a cleaner design.

## 6. Separate views from models

**Separate Views from Models** (Tip 42).

Once you separate a program into modules based on responsibility, you have a new problem: at runtime, how do the objects talk to each other? How do you synchronise changes in state across them? It needs to be done in a clean, flexible manner — we don't want them to know too much about each other.

**Events.** An event is simply a special message that says "something interesting just happened." Use events to signal changes in one object that some other object may be interested in. This minimises coupling: **the sender of the event doesn't need to have any explicit knowledge of the receiver.** There could be multiple receivers, each focused on its own agenda, of which the sender is blissfully unaware.

### Publish/subscribe

**Do not push all events through a single routine.** It violates object encapsulation — that one routine now has to have intimate knowledge of the interactions among many objects. It increases the coupling. Because the objects themselves have to have knowledge of these events as well, you will probably violate DRY, orthogonality, and perhaps even sections of the Geneva Convention. You may have seen this kind of code: it is usually dominated by a huge case statement or multiway if-then.

**Objects should be able to register to receive only the events they need, and should never be sent events they don't need. We don't want to spam our objects.**

If you are interested in certain events generated by a Publisher, all you have to do is register yourself. The Publisher keeps track of all interested Subscriber objects; when it generates an event of interest, it will call each Subscriber in turn and notify them that the event has occurred.

Variations: publish/subscribe on a peer-to-peer basis; a **software bus** where a centralised object maintains the database of listeners and dispatches messages appropriately; or a scheme where critical events get broadcast to all listeners, registered or not. In a distributed environment the channel arbitrates event handling and decouples producers from consumers, in two modes: **push** (suppliers inform the channel, which distributes the event to all registered clients) and **pull** (clients periodically poll the channel, which polls the supplier).

### Model-View-Controller

Suppose you have a spreadsheet application with a bar-chart graph and a running-total dialog. You do not want three separate copies of the data. So you create a **model** — the data itself, with common operations to manipulate it — and separate **views** that display the data in different ways. Each view may have its own **controller**; the graph view's controller may let you zoom or pan. None of this affects the data itself, just that view.

This is the key concept behind MVC: separating the model from both the GUI that represents it and the controls that manage the view.

By doing so you can support multiple views of the same data model, use common viewers on many different data models, and even support multiple controllers to provide nontraditional input mechanisms.

**By loosening the coupling between the model and the view/controller, you buy yourself a lot of flexibility at low cost. This technique is one of the most important ways of maintaining reversibility.**

### Beyond GUIs

MVC is typically taught in the context of GUI development, but it is really a general-purpose programming technique. The view is an interpretation of the model — perhaps a subset — and doesn't need to be graphical. The controller is more of a coordination mechanism and doesn't have to be related to any input device.

- **Model.** The abstract data model representing the target object. The model has no direct knowledge of any views or controllers.
- **View.** A way to interpret the model. It subscribes to changes in the model and logical events from the controller.
- **Controller.** A way to control the view and provide the model with new data. It publishes events to both the model and the view.

**Worked example — baseball broadcasting.** The game in progress — teams, conditions, player at bat, score — forms the models, updated as new information arrives. A number of view objects use these models: one looks for runs to update the score, another receives notifications of new batters and retrieves year-to-date statistics, a third checks for new world records, and a trivia viewer comes up with the weird facts.

But we don't want to flood the announcer with all these views directly. Instead each view generates notifications of "interesting" events, and a higher-level object schedules what gets shown. **These viewer objects have suddenly become models for the higher-level object**, which itself might then be a model for different formatting viewers — a teleprompter script, video captions on the satellite uplink, the team's web page.

This model-viewer network is a common and valuable design technique. Each link decouples raw data from the events that created it; each new viewer is an abstraction. Because the relationships are a network, not a linear chain, you have a lot of flexibility: each model may have many viewers, and one viewer may work with multiple models.

**Add debugging views** in advanced systems like this — specialised views that show in-depth details of the model. A facility to trace individual events can be a great time saver.

**Still coupled, after all these years.** Subscribers and publishers still have some knowledge of each other: they must agree on common interface definitions and calling conventions. The blackboard removes even that.

## 7. Use blackboards to coordinate workflow

**Use Blackboards to Coordinate Workflow** (Tip 43).

A blackboard system lets you decouple objects from each other completely, providing a forum where knowledge consumers and producers can exchange data **anonymously and asynchronously**. It also cuts down on the amount of code you have to write.

The metaphor: the chief inspector sets up a large blackboard and writes a single question — *H. DUMPTY (MALE, EGG): ACCIDENT OR MURDER?* Each detective contributes facts, witness statements, forensic evidence. As data accumulates, a detective may notice a connection and post that observation too. The process continues across shifts, with many different people, until the case is closed.

Key features:

- None of the detectives needs to know of the existence of any other detective — they watch the board for new information and add their findings.
- The detectives may be trained in different disciplines, have different levels of expertise, and may not even work in the same precinct. They share a desire to solve the case, and that is all.
- Different detectives may come and go during the process, and may work different shifts.
- There are no restrictions on what may be placed on the blackboard — pictures, sentences, physical evidence.

### Implementations

Computer-based blackboard systems were originally invented for AI applications where the problems were large and complex — speech recognition, knowledge-based reasoning.

Modern distributed blackboard-like systems are based on a model of key/value pairs first popularised as **tuple space**. You can store active objects — not just data — on the blackboard, and retrieve them by partial matching of fields via templates and wildcards, or by subtypes. Given an `Author` subtype of `Person`, you can search a blackboard of `Person` objects with an `Author` template matching `lastName = "Shakespeare"`, and get Bill Shakespeare the author but not Fred Shakespeare the gardener.

The four core operations:

| Operation | Function |
|---|---|
| `read` | Search for and retrieve data from the space. |
| `write` | Put an item into the space. |
| `take` | Similar to `read`, but removes the item from the space as well. |
| `notify` | Set up a notification to occur whenever an object is written that matches the template. |

Such systems are built like a database product: they provide atomic operations and distributed transactions to ensure data integrity.

Because you can store objects, you can design algorithms based on a **flow of objects, not just data** — as if the detectives could pin witnesses to the blackboard, not just their statements. Anyone can ask a witness questions, post the transcript, and move that witness to another area of the blackboard where he might respond differently.

**The big advantage: a single, consistent interface to the blackboard.** When building a conventional distributed application you can spend a great deal of time crafting unique API calls for every distributed transaction and interaction. With the combinatorial explosion of interfaces and interactions, the project can quickly become a nightmare. The blackboard style removes the need for so many interfaces, making for a more elegant and consistent system.

**Organising your blackboard.** When the detectives work on large cases the blackboard becomes cluttered and it becomes difficult to locate data. The solution is to partition the blackboard and organise the data somehow. Some systems use fairly flat zones or interest groups; others adopt a more hierarchical tree-like structure.

### Application example — mortgage applications

The laws governing this area are odiously complex, with federal, state and local governments all having their say. The lender must prove they have disclosed certain things, must ask for certain information, and must not ask certain other questions.

Beyond the law:

- There is no guarantee on the order in which data arrives. A credit check or title search may take a substantial amount of time, while name and address may be available immediately.
- Data gathering may be done by different people, distributed across different offices, in different time zones.
- Some data gathering may be done automatically by other systems, arriving asynchronously.
- Certain data may still be dependent on other data — you may not be able to start the title search for a car until you get proof of ownership or insurance.
- Arrival of new data may raise new questions and policies. A less than glowing credit report may mean five extra forms and perhaps a blood sample.

You can try to handle every possible combination with a workflow system. Many such systems exist, but they can be complex and programmer intensive. As regulations change, the workflow must be reorganised: people change their procedures and hard-wired code must be rewritten.

**A blackboard, in combination with a rules engine that encapsulates the legal requirements, is an elegant solution.** Order of data arrival is irrelevant: when a fact is posted it can trigger the appropriate rules. Feedback is easily handled: the output of any set of rules can post to the blackboard and cause the triggering of yet more applicable rules.

**Use the blackboard to coordinate disparate facts and agents, while still maintaining independence and even isolation among participants.** You can accomplish the same results with more brute-force methods, but you will have a more brittle system. When it breaks, all the king's horses and all the king's men might not get your program working again.

## Architecture review checklist

- [ ] No method reaches through one object to call a third object's methods.
- [ ] No module depends on another module's implementation, only on its interface.
- [ ] Response sets are small; wrapper methods that forward a request are deliberate, not accidental.
- [ ] Any deliberate coupling for performance is documented and known to be acceptable.
- [ ] No cyclic dependencies between files, directories or libraries; a unit test does not drag in the whole system.
- [ ] Algorithm choice, database product, middleware and UI style are configuration options, not code.
- [ ] Business rules and policies live in a flexible format outside the compiled code base.
- [ ] The application can reread and apply metadata while running, if it is a long-running process.
- [ ] Call ordering is not baked in: no method assumes another was called first.
- [ ] Objects are in a valid state whenever they could possibly be called — no separate constructor and initialisation step.
- [ ] Global and static state is protected, or removed and passed explicitly.
- [ ] Long-running work is asynchronous through work queues; consumers pull independently.
- [ ] The model has no direct knowledge of any view or controller.
- [ ] Objects register for the events they need and are never sent events they don't.
- [ ] Interfaces carry their own state rather than remembering it between calls.
- [ ] Deployment — standalone, client-server, n-tier — is a configuration choice.
- [ ] Where participants must not know about each other at all, a blackboard with a single consistent interface replaces bespoke APIs.

## References

- `references/decoupling-and-metadata.md` — minimising coupling, the Law of Demeter and its costs, physical decoupling, dynamic configuration, metadata-driven applications, business logic, when to configure, and dodo-code, with source citations.
- `references/time-views-and-blackboards.md` — temporal coupling, workflow analysis, services and the hungry consumer model, designing for concurrency, publish/subscribe and MVC, and blackboards, with source citations.
