# Organising Around Functionality

## Tip 60 — Organize Around Functionality, Not Job Functions

> We favor splitting teams functionally. Divide your people into small teams,
> each responsible for a particular functional aspect of the final system.
> Let the teams organize themselves internally, building on individual
> strengths as they can. Each team has responsibilities to others in the
> project, as defined by their agreed-upon commitments. The exact set of
> commitments changes with each project, as does the allocation of people into
> teams.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams; Tip 60`

## What counts as "functionality"

Functionality here does not necessarily mean end-user use cases.

- The database access layer counts.
- The help subsystem counts.

The test is the same one you should use when modularising code: **cohesive,
largely self-contained teams of people.**

**Warning signs that the team organisation is wrong:**

- A classic example: two sub-teams working on the same program module or
  class.
- Two teams that must change in lockstep to deliver anything.
- A team whose work cannot be described without naming another team's
  internals.

## Why the functional style helps

Organize your resources using the same techniques you use to organize code —
contracts (Design by Contract), decoupling (Decoupling and the Law of
Demeter), and orthogonality (Orthogonality) — and you help isolate the team
as a whole from the effects of change.

| If this changes | Only this should be affected |
|---|---|
| The user suddenly decides to change database vendors | The database team |
| Marketing decides to use an off-the-shelf tool for the calendar function | The calendar group |

Properly executed, this kind of group approach can dramatically reduce the
number of interactions between individuals' work — reducing time scales,
increasing quality, and cutting down on the number of defects. It can also
lead to a more committed set of developers: each team knows that they alone
are responsible for a particular function, so they feel more ownership of
their output.

**Modern reading.** "Feature team", "stream-aligned team", "product team" —
the names have changed since 1999, the criterion has not. A team owns a
cohesive slice of behaviour end to end, and the boundaries between teams are
the same boundaries you would draw between modules.

## What it demands: two heads

This approach works only with responsible developers and strong project
management. **Creating a pool of autonomous teams and letting them loose
without leadership is a recipe for disaster.**

The project needs at least two heads — one technical, the other
administrative.

### The technical head

- Sets the development philosophy and style.
- Assigns responsibilities to teams.
- Arbitrates the inevitable "discussions" between people.
- Looks constantly at the big picture, trying to find any unnecessary
  commonality between teams that could reduce the orthogonality of the overall
  effort.

### The administrative head (project manager)

- Schedules the resources that the teams need.
- Monitors and reports on progress.
- Helps decide priorities in terms of business needs.
- Might also act as the team's ambassador when communicating with the outside
  world.

**Test.** Name the two heads for your project right now. If both jobs are
being done by nobody, the teams are not autonomous — they are unattended.

## Additional roles for larger projects

Teams on larger projects need additional resources:

- **A librarian** who indexes and stores code and documentation.
- **A tool builder** who provides common tools and environments.
- **Operational support.**

## Lineage

This type of team organization is similar in spirit to the old **chief
programmer team** concept, first documented in 1972.

## The anti-pattern: organisation by job function

Traditional team organisation is based on the old-fashioned waterfall method
of software construction. Individuals are assigned roles based on their job
function: business analysts, architects, designers, programmers, testers,
documenters and the like. There is an implicit hierarchy here — the closer to
the user you're allowed, the more senior you are. (One published process
identifies 27 separate roles within a project team.)

Taken to the extreme, some development cultures dictate strict divisions of
responsibility: coders aren't allowed to talk to testers, who in turn aren't
allowed to talk to the chief architect, and so on. Some organizations then
compound the problem by having different sub-teams report through separate
management chains.

**Why it fails.** It is a mistake to think that the activities of a project —
analysis, design, coding, and testing — can happen in isolation. They can't.
These are different views of the same problem, and artificially separating
them can cause a boatload of trouble.

Programmers who are two or three levels removed from the actual users of
their code are unlikely to be aware of the context in which their work is
used. They will not be able to make informed decisions.

**Test.** Can every person who writes code describe, unprompted, a real user
and a real situation in which that code will be used? If not, the structure is
hiding the context from them.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams; Tip 60`

## Cross-references the section gives

Software Entropy; Stone Soup and Boiled Frogs; Good-Enough Software;
Communicate!; The Evils of Duplication; Orthogonality; Design by Contract;
Decoupling and the Law of Demeter; Ubiquitous Automation.
