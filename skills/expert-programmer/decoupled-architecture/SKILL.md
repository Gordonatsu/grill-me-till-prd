---
name: decoupled-architecture
description: Cut coupling so code bends rather than breaks. Use when modules know too much about each other, a detail change forces a recompile, or a workflow gets re-hardwired whenever a rule changes.
disable-model-invocation: true
---

# Decoupled Architecture

Coupling has five axes, and a review that checks only module boundaries misses
four of them. Apply in this order:

| # | Axis | Decouples you from |
|---|---|---|
| 1 | Module boundaries | Other modules' internals |
| 2 | Metadata and configuration | Details that change: policy, law, management taste |
| 3 | Time | Call ordering and serial workflow |
| 4 | Views from models | The interpretation layer |
| 5 | Blackboards | Participants knowing each other exists |

## 1. Minimise coupling between modules

**Tip 36.** A method may call only: itself, its parameters, objects it creates,
objects held directly in its instance variables. **Never an object reached by
navigating through another.** That is the whole Law of Demeter test —
`aSelection.getRecorder().getLocation().getTimeZone()` couples you to three
classes instead of one. Ask the object for the service instead:
`someSelection.getTimeZone()`, and the caller stops caring where it comes from.

**Cost.** Being the "general contractor" means writing forwarding wrapper
methods: real runtime and space overhead. Smaller response sets measurably reduce
errors, but **deliberately reversing the law for performance is fine as long as
the coupling is known and accepted** — the same way you denormalise a schema.

**Combinatorial-explosion symptoms:** a link command longer than the test
program; "simple" changes propagating through unrelated modules; developers
afraid to edit code.

**Physical decoupling counts too.** Cyclic dependencies between files,
directories and libraries give build cycles measured in days and unit tests that
drag in the whole system. Undoing them later is extremely hard.

Read `references/decoupling-and-metadata.md` §Decoupling and the Law of Demeter
when judging a specific call chain, or when you want the book's Demeter exercises.

## 2. Configure, don't integrate

**Tip 37.** Choices of algorithm, database product, middleware technology and
UI style belong in **configuration options, not in code**. Metadata is any data
describing how the app should run and what resources it uses; it is read at
**runtime, not compile time**.

**Tip 38.** Program for the general case; put the specifics outside the compiled
code base. Think declaratively — *what*, not *how*. You get forced abstraction,
customisation without recompiling, work-arounds for live production bugs,
metadata in problem-domain terms, and possibly one engine reused across projects.

Move to metadata, in priority order — **business rules first**, because policy
changes more than any other aspect of the project:

- Supplier-type definitions and payment periods — generalise both, don't hard-code them.
- Complex, changing workflow — an embedded rules engine, so you configure by writing rules, not cutting code.
- Less complex logic — a mini-language, avoiding recompile and redeploy.

**When to read config.** Plain text. A long-running server should reread metadata
without restarting; a small GUI app that restarts fast may not need to — decide by
usage, since hot reload costs implementation complexity.

**Defer detail definition to the last moment and leave it soft.**

## 3. Decouple in time

**Tip 39.** Temporal coupling looks like: method A must always precede method B;
only one report at a time; waiting for redraw before accepting a click. Model the
workflow as an activity diagram — rounded boxes, thick **synchronisation bars**
where branches rejoin, and an action with no incoming arrow can start any time.
Its only job is to show activities that *could* run in parallel but don't.

**Tip 40.** Architect independent, concurrent **services** behind consistent
interfaces, communicating through **work queues**, all requests asynchronous. The
**hungry consumer** pattern gives load balancing for free: no central scheduler,
consumers pull from the queue and grab more when done, so a bogged-down task
doesn't stall the rest.

**Tip 41.** Thread constraints are worth obeying even single-threaded:

- Global or static state must be protected — or ask why it exists at all.
- Present consistent state **regardless of call order**. An object invalid between
  calls means you rely on nobody calling it then.
- Objects must be valid whenever they *could* be called. Split
  constructor/initialise APIs are the classic trap; use class invariants.

**Prefer an interface that carries its own state over one that remembers it for
you** — `strtok`'s `NULL`-on-successive-calls contract breaks two buffers even
without threads. Concurrency-first design also keeps standalone, client-server
and n-tier deployment open as a configuration choice; retrofitting later is far
harder.

Read `references/time-views-and-blackboards.md` §Temporal coupling for the OLTP
and activity-diagram worked examples, and the `strtok` comparison in full.

## 4. Separate views from models

**Tip 42.** An event says "something interesting just happened"; the sender
needs **no knowledge of the receiver**, and there may be several.

- **Do not push all events through one routine.** That routine needs intimate
  knowledge of interactions among many objects — it breaks encapsulation, raises
  coupling, and ends up as one enormous `case`.
- **Register for only the events you need; never spam objects with events they
  don't want.**

**MVC.** Model = data plus common operations, with no direct knowledge of any view
or controller. View = an interpretation of the model, subscribing to model changes
and controller events. Controller = steers the view and feeds the model,
publishing to both.

MVC is **not a GUI technique** — a view need not be graphical and a controller
need not touch an input device. Stacking is the powerful part: viewers become
models for a higher-level scheduler, which becomes a model for yet another set of
formatters. Add **debugging views** and per-event tracing in systems like this.
Cheapest significant win for reversibility you can get.

## 5. Blackboards

**Tip 43.** Pub/sub still requires agreement on interfaces and calling
conventions. A blackboard removes even that: participants exchange data
**anonymously and asynchronously**, need not know each other exist, can arrive and
leave mid-process, and face no restriction on what gets posted.

**Reach for it when the win is a single consistent interface.** A conventional
distributed app burns weeks inventing a bespoke API per interaction; the
blackboard collapses that. Pair it with a rules engine when facts arrive in
unpredictable order and new facts spawn new obligations — arrival order becomes
irrelevant, and rule output can post back to trigger more rules.

Partition the board (zones, interest groups, or a hierarchy) before it turns into
clutter you cannot search. Implementations, the tuple-space lineage and the four
operations are in `references/time-views-and-blackboards.md` §Blackboards.

## Review checklist

**Modules**
- [ ] No method navigates through an object to reach a third object's methods.
- [ ] Dependencies are on interfaces, not implementations.
- [ ] Wrapper methods that forward are deliberate, and the coupling trade-off is documented.
- [ ] No cyclic dependencies between files, directories or libraries; a unit test does not drag in the system.

**Details**
- [ ] Algorithm, database, middleware and UI style are configuration, not code.
- [ ] Business rules and policy live outside the compiled code base.
- [ ] Long-running processes can reread metadata without restarting.

**Time**
- [ ] No method assumes another was called first.
- [ ] Objects are valid whenever they could possibly be called — no split constructor/initialise.
- [ ] Global and static state is protected or passed explicitly.
- [ ] Long work is asynchronous through work queues.
- [ ] Interfaces carry their own state.

**Views and coordination**
- [ ] The model knows nothing of any view or controller.
- [ ] Objects receive only the events they registered for.
- [ ] Deployment shape is a configuration choice.
- [ ] Where participants must not know each other at all, a blackboard replaces bespoke APIs.

## Output

Per axis, mark **clear**, **weak** or **unverified**. For each weak finding name
the coupling itself, not the abstraction:

- **Which** two things are coupled, **through what path**, and **what change** forces a recompile or redeploy.
- **Which axis** the fix belongs on — module boundary, metadata, work queue, view split, or blackboard.
- **What the fix costs.** Coupling is often load-bearing for performance; say when leaving it coupled is better.

Name the single weakest axis. Do not propose a service, message bus or plugin
architecture until you have said which axis it decouples — the mechanism is not the goal.

## References

- `references/decoupling-and-metadata.md` — module coupling and metadata in depth, with the book's exercises and challenges.
- `references/time-views-and-blackboards.md` — temporal coupling, services, event mechanisms, MVC and blackboards, including every worked example.
