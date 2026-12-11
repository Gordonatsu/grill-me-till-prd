# Time, Views and Blackboards

The four decoupling axes that are not about module boundaries: decoupling in
**time**, decoupling between **state and its interpretation**, and decoupling
**completely** through a shared medium.

## Temporal coupling

Time is an often ignored aspect of software architecture. The only time that
preoccupies us is schedule time — the time left until we ship — but this is
about **time as a design element of the software itself**. Two aspects matter:
**concurrency** (things happening at the same time) and **ordering** (the
relative positions of things in time).

We don't usually approach programming with either in mind. When people first
design an architecture or write a program, things tend to be linear — do this
and then always do that. But thinking this way leads to temporal coupling:
method A must always be called before method B; only one report can be run at
a time; you must wait for the screen to redraw before the button click is
received. Tick must happen before tock. This approach is not very flexible, and
not very realistic.

### Workflow and activity diagrams

On many projects you model and analyse users' workflows as part of requirements
analysis, to find out what can happen at the same time and what must happen in
strict order. UML activity diagrams are one notation for this.

An activity diagram is a set of actions drawn as rounded boxes. The arrow
leaving an action leads either to another action (which can start once the first
completes) or to a thick line called a **synchronisation bar**. Once all actions
leading into a synchronisation bar are complete, you can proceed along any arrow
leaving it. An action with no arrows leading into it can start at any time. Use
activity diagrams to maximise parallelism by identifying activities that could
be performed in parallel but aren't.

**Worked example — the piña colada.** Users of the blender project describe
their current workflow serially:

1. Open blender
2. Open piña colada mix
3. Put mix in blender
4. Measure 1/2 cup white rum
5. Pour in rum
6. Add 2 cups of ice
7. Close blender
8. Liquefy for 2 minutes
9. Open blender
10. Get glasses
11. Get pink umbrellas
12. Serve

Even though they describe and may even perform these serially, many can be
parallel: the top-level tasks (1, 2, 4, 10 and 11) can all happen concurrently
up front, and tasks 3, 5 and 6 can happen in parallel later. **It can be
eye-opening to see where the dependencies really exist.**

**Analyze Workflow to Improve Concurrency** (Tip 39).

### Architecture: the OLTP example

The authors wrote an On-Line Transaction Processing system whose job was simply
to read a request and process the transaction against a database — but they
built a three-tier, multiprocessing distributed application in which each
component was an independent entity running concurrently with all others. It
sounds like more work; it wasn't. Taking advantage of temporal decoupling made
it easier to write.

The design addressed four constraints:

- Database operations take a relatively long time to complete.
- For each transaction, communication services must not be blocked while a
  database transaction is processed.
- Database performance suffers with too many concurrent sessions.
- Multiple transactions are in progress concurrently on each data line.

The solution: **each box is a separate process, and processes communicate via
work queues.** Each input process monitors one incoming communication line and
makes requests to the application server. All requests are asynchronous — as
soon as an input process makes its current request, it goes back to monitoring
the line. The application server in turn makes requests of the database process
and is notified when each transaction completes.

Instead of components, you have really created **services** — independent,
concurrent objects behind well-defined, consistent interfaces.

**Design Using Services** (Tip 40).

### The hungry consumer model

A quick-and-dirty way to load-balance among multiple consumer processes: replace
the central scheduler with a number of independent consumer tasks and a
centralised work queue. Each consumer grabs a piece from the queue and processes
it; when it finishes, it goes back for more. If any particular task gets bogged
down, the others pick up the slack, and each component proceeds at its own pace.
Each component is temporally decoupled from the others.

### Design for concurrency

Programming with threads imposes design constraints — and that is a good thing.
Those constraints are so helpful that the authors want to abide by them whenever
they program, because they help decouple code and fight programming by
coincidence.

With linear code it is easy to make assumptions that lead to sloppy programming.
Concurrency forces you to think things through more carefully — you are not
alone at the party any more, and because things can happen at the "same time",
time-based dependencies suddenly become visible.

- **Any global or static variable must be protected from concurrent access.**
  Now is a good time to ask why you need a global variable in the first place.
- **You must present consistent state information regardless of the order of
  calls.** When is it valid to query the state of your object? If your object is
  in an invalid state between certain calls, you are relying on the coincidence
  that nobody can call it at that moment.

A windowing subsystem where widgets are created and then shown in two separate
steps, with no state allowed until the widget is shown, is relying on exactly
that coincidence. In a concurrent system objects must always be in a valid state
when called, and they can be called at the most awkward times. This problem
commonly shows up with classes that define separate constructor and
initialisation routines, where the constructor does not leave the object
initialised. **Class invariants help you avoid this trap.**

### Cleaner interfaces: strtok

Thinking about concurrency and time-ordered dependencies leads to cleaner
interfaces. Consider `strtok`, which breaks a string into tokens. It is not
thread safe — it uses static data to maintain the current position, and it
clobbers the first argument you pass in — but the worst part is the time
dependency: you make the first call with the buffer you want to parse and all
successive calls with `NULL`. Pass a non-NULL value and it restarts the parse on
that buffer. Even without threads, you cannot parse two strings at the same
time:

```c
char buf1[BUFSIZ];
char buf2[BUFSIZ];
char *p, *q;

strcpy(buf1, "this is a test");
strcpy(buf2, "this ain't gonna work");

p = strtok(buf1, " ");
q = strtok(buf2, " ");
while (p && q) {
    printf("%s %s\n", p, q);
    p = strtok(NULL, " ");
    q = strtok(NULL, " ");
}
```

There is implicit state retained between calls, so you have to use `strtok` on
one buffer at a time. A Java string parser must be designed differently — thread
safe, presenting consistent state:

```java
StringTokenizer st1 = new StringTokenizer("this is a test");
StringTokenizer st2 = new StringTokenizer("this test will work");

while (st1.hasMoreTokens() && st2.hasMoreTokens()) {
    System.out.println(st1.nextToken());
    System.out.println(st2.nextToken());
}
```

`StringTokenizer` is a much cleaner, more maintainable interface: no surprises,
no mysterious future bugs.

**Always Design for Concurrency** (Tip 41).

### Deployment

Once the architecture has an element of concurrency, handling many concurrent
services becomes easier — the model becomes pervasive. You can be flexible about
deployment: standalone, client-server, or n-tier, and the configuration can be
dynamic. By planning for concurrency and decoupling operations in time, you keep
all the options — including the stand-alone option, where you choose not to be
concurrent.

Going the other way — adding concurrency to a nonconcurrent application — is much
harder. Design to allow for concurrency and you can more easily meet scalability
or performance requirements when the time comes; if the time never comes, you
still have the benefit of a cleaner design.

## It's just a view

> Still, a man hears / What he wants to hear / And disregards the rest
> — Simon and Garfunkel, "The Boxer"

Early on we are taught to divide and conquer — separate a program into modules,
each with a single, well-defined responsibility. That creates a new problem: at
runtime, how do the objects talk to each other? How do you synchronise changes
in state across them, cleanly and flexibly, without them knowing too much about
each other?

**Events.** An event is a special message saying "something interesting just
happened" — interesting, of course, lies in the eye of the beholder. Events
signal changes in one object that another may care about, and they minimise
coupling: the sender needs no explicit knowledge of the receiver, and there may
be multiple receivers, each pursuing its own agenda.

But events need care. In an early version of Java, one routine received all the
events destined for an application — not exactly the road to easy maintenance.
That routine has to have intimate knowledge of the interactions among many
objects, which violates encapsulation and increases coupling; since the objects
themselves need knowledge of those events too, you probably also violate DRY and
orthogonality. The code is usually dominated by a huge `case` statement or
multiway `if-then`.

### Publish/subscribe

Objects should register to receive only the events they need, and should never be
sent events they do not need. Don't spam your objects.

With publish/subscribe, if you are interested in certain events generated by a
Publisher, you register yourself. The Publisher keeps track of all interested
Subscriber objects; when it generates an event of interest, it calls each
Subscriber in turn. (A UML sequence diagram shows this flow: objects in columns,
each message a labelled arrow from sender to receiver, an asterisk meaning more
than one message of that type can be sent.)

Variations mirror other communication styles: peer-to-peer publish/subscribe; a
"software bus" where a centralised object maintains the database of listeners and
dispatches messages; or broadcasting critical events to all listeners, registered
or not.

**The CORBA Event Service.** Participating objects send and receive event
notifications via a common bus, the event channel, which arbitrates event
handling and decouples producers from consumers. In **push** mode, suppliers
inform the channel that an event occurred and the channel distributes it to all
registered clients. In **pull** mode, clients periodically poll the channel,
which polls the supplier. It can implement any of the event models here, and it
is also something more: communication among objects written in different
languages, running on geographically dispersed machines with different
architectures — a decoupled way of interacting with applications around the
world, written by people you have never met.

### Model-View-Controller

Suppose you have a spreadsheet application with a bar chart of the numbers and a
running-total dialog. You do not want three copies of the data, so you create **a
model** — the data itself, with common operations to manipulate it — and separate
**views** that display it differently, each possibly with its own **controller**.
The graph view's controller might allow zooming and panning; none of that affects
the data itself, only that view.

This is the key concept behind MVC: separating the model from both the GUI that
represents it and the controls that manage the view. (The view and controller are
tightly coupled, and in some implementations are a single component.)

By loosening the coupling between model and view/controller you buy a lot of
flexibility at low cost. It is one of the most important ways of maintaining
reversibility. You can support multiple views of the same data model, use common
viewers on many different data models, and even support multiple controllers for
nontraditional input mechanisms.

**Separate Views from Models** (Tip 42).

**Java tree view.** The tree widget is a set of classes organised in an MVC
pattern. To get a fully functional tree widget you provide a data source
conforming to the `TreeModel` interface — your code becomes the model. The view
is created by `TreeCellRenderer` and `TreeCellEditor`, which you can inherit from
and customise for colours, fonts and icons. `JTree` acts as the controller.

Because model and view are decoupled, you no longer program a tree widget — you
provide a data source. When the vice president wants an application to navigate
the company org chart held in a legacy mainframe database, write a wrapper that
presents the mainframe data as a `TreeModel`. When new corporate standards
dictate a Skull and Crossbones icon for certain employees, change
`TreeCellRenderer` and touch nothing else.

### Beyond GUIs

MVC is usually taught in the context of GUI development, but it is a
general-purpose technique. The view is an interpretation of the model, perhaps a
subset — it need not be graphical. The controller is a coordination mechanism and
need not relate to any input device.

- **Model.** The abstract data model representing the target object. It has no
  direct knowledge of any views or controllers.
- **View.** A way to interpret the model. It subscribes to changes in the model
  and logical events from the controller.
- **Controller.** A way to control the view and provide the model with new data.
  It publishes events to both the model and the view.

**Worked example — baseball broadcasting.** The book's nongraphical example is
software supporting baseball announcers. The facts of the game in progress —
teams, conditions, batter, score — are the models, updated as new information
arrives. View objects use them: one watches for runs to update the score, another
receives notifications of new batters and retrieves year-to-date statistics, a
third checks for new world records, and a trivia viewer produces the weird facts
that thrill the viewing public.

Rather than flooding the announcer with all those views, each view generates
notifications of "interesting" events and a higher-level object schedules what
gets shown. **Those viewers have themselves become models for the higher-level
object**, which may in turn be a model for formatting viewers — a teleprompter
script, video captions on the satellite uplink, updates to the network's or
team's web pages.

This kind of model-viewer network is a common and valuable design technique. Each
link decouples raw data from the events that created it — each new viewer is an
abstraction — and because the relationships form a network rather than a linear
chain, each model may have many viewers and one viewer may work with multiple
models. In advanced systems it can be handy to add **debugging views** —
specialised views showing in-depth details of the model — and a facility to trace
individual events.

### Still coupled (after all these years)

Despite the decrease in coupling, listeners and event generators still have some
knowledge of each other: in Java, they must agree on common interface definitions
and calling conventions. The next section reduces coupling further, with a form
of publish and subscribe where none of the participants need to know about each
other or call each other directly.

## Blackboards

> The writing is on the wall…

Consider how detectives might use a blackboard to coordinate a murder
investigation. The chief inspector sets up a large blackboard in the conference
room and writes a single question:

> **H. DUMPTY (MALE, EGG): ACCIDENT OR MURDER?**

Each detective contributes facts, witness statements, forensic evidence. As data
accumulates, someone notices a connection and posts that observation or
speculation. The process continues across shifts, with many different people and
agents, until the case is closed.

Key features of the blackboard approach:

- **No detective needs to know of the existence of any other.** They watch the
  board for new information and add their findings.
- **They may be trained in different disciplines**, have different levels of
  expertise, and not even work in the same precinct. They share a desire to solve
  the case, and that is all.
- **Different detectives come and go** during the process, and work different
  shifts.
- **There are no restrictions on what may be placed on the board** — pictures,
  sentences, physical evidence.

A blackboard system lets you decouple objects from each other completely,
providing a forum where knowledge consumers and producers exchange data
**anonymously and asynchronously**. It also cuts down on the amount of code you
have to write.

### Implementations

Computer-based blackboard systems were originally invented for AI applications
where the problems were large and complex — speech recognition, knowledge-based
reasoning. Modern distributed blackboard-like systems such as JavaSpaces and
T Spaces are based on a model of key/value pairs first popularised in Linda,
where the concept was known as **tuple space**.

With these systems you can store active Java objects — not just data — on the
blackboard, and retrieve them by partial matching of fields (via templates and
wildcards) or by subtypes. With an `Author` subtype of `Person`, searching a
blackboard of `Person` objects with an `Author` template whose `lastName` is
"Shakespeare" returns Bill Shakespeare the author, but not Fred Shakespeare the
gardener.

| JavaSpaces operation | Function |
|---|---|
| `read` | Search for and retrieve data from the space |
| `write` | Put an item into the space |
| `take` | Similar to `read`, but removes the item from the space as well |
| `notify` | Set up a notification to occur whenever an object is written that matches the template |

T Spaces supports a similar set with different names and slightly different
semantics. Both are built like a database product, providing atomic operations
and distributed transactions to ensure data integrity.

Because you can store objects, you can design algorithms based on a flow of
objects, not just data — as if the detectives could pin witnesses themselves to
the board. Anyone can question a witness, post the transcript, and move that
witness to another area of the blackboard where he might respond differently.

**The big advantage is a single, consistent interface to the blackboard.** A
conventional distributed application can spend a great deal of time crafting
unique API calls for every distributed transaction and interaction; with the
combinatorial explosion of interfaces and interactions, the project quickly
becomes a nightmare. The blackboard style removes the need for so many
interfaces, making for a more elegant and consistent system.

**Organising your blackboard.** On large cases the board becomes cluttered and
data becomes hard to locate. The solution is to partition the blackboard and
organise the data somehow. Different systems do this differently — some use
fairly flat zones or interest groups, others a more hierarchical tree-like
structure.

### Application example — mortgage applications

Suppose you are writing a program to accept and process mortgage or loan
applications. The laws are odiously complex, with federal, state and local
governments all having their say: the lender must prove certain disclosures were
made, must ask for certain information, and must not ask certain other questions.

Beyond the miasma of law:

- **There is no guarantee on the order in which data arrives.** A credit check
  or title search may take substantial time, while name and address are available
  immediately.
- **Data gathering may be done by different people**, distributed across offices
  and time zones.
- **Some gathering is automatic**, performed by other systems, arriving
  asynchronously.
- **Some data depends on other data** — you may not be able to start a title
  search for a car until you have proof of ownership or insurance.
- **New data may raise new questions and policies.** A less than glowing credit
  report may mean five extra forms and perhaps a blood sample.

A workflow system can handle every combination, but such systems are complex and
programmer-intensive, and as regulations change the workflow must be reorganised
— procedures change and hard-wired code is rewritten.

**A blackboard, combined with a rules engine that encapsulates the legal
requirements, is the elegant solution.** Order of arrival is irrelevant: when a
fact is posted it can trigger the appropriate rules. Feedback is easy too — the
output of any set of rules can post to the blackboard and trigger yet more
applicable rules.

Use the blackboard to coordinate disparate facts and agents while maintaining
independence, even isolation, among participants. You can accomplish the same
results with more brute-force methods, but you will have a more brittle system —
and when it breaks, all the king's horses and all the king's men might not get
your program working again.

**Use Blackboards to Coordinate Workflow** (Tip 43).

## Cross-references the chapter gives

Decoupling and the Law of Demeter → Orthogonality; Reversibility; Design by
Contract; How to Balance Resources; It's Just a View; Pragmatic Teams; Ruthless
Testing.

## Source

- Temporal Coupling, Workflow, activity diagrams, piña colada — Ch5 §Temporal
  Coupling; Tip 39
- Architecture, OLTP constraints, work queues, hungry consumer, services —
  Ch5 §Temporal Coupling §Architecture; Tip 40
- Design for concurrency, global state, consistent state, widget and constructor
  traps, class invariants — Ch5 §Temporal Coupling §Design for concurrency
- Cleaner interfaces, `strtok` vs `StringTokenizer` — Ch5 §Temporal Coupling
  §Cleaner interfaces
- Always Design for Concurrency, deployment flexibility — Ch5 §Temporal Coupling
  §Deployment; Tip 41
- It's Just a View, events, early Java single-event routine — Ch5 §It's Just a
  View
- Publish/subscribe, spam, software bus, CORBA Event Service push and pull —
  Ch5 §It's Just a View §Publish/subscribe
- Model-View-Controller, spreadsheet example, Java tree view, reversibility —
  Ch5 §It's Just a View §Model-View-Controller; Tip 42
- Beyond GUIs, model/view/controller definitions, baseball broadcasting,
  debugging views — Ch5 §It's Just a View §Beyond GUIs
- Still coupled after all these years — Ch5 §It's Just a View §Still coupled
- Blackboards, detective metaphor, key features — Ch5 §Blackboards
- Blackboard implementations, tuple space, JavaSpaces and T Spaces operations,
  organising your blackboard — Ch5 §Blackboards §Blackboard implementations
- Application example, mortgage applications, rules engine — Ch5 §Blackboards
  §Application example; Tip 43
