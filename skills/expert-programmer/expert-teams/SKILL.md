---
name: expert-teams
description: Organise and run a software team so the pragmatic techniques survive contact with other people — split by functionality rather than job function, refuse broken windows collectively, appoint a water tester so the team is not boiled, speak to the outside with one branded voice, kill duplication with a librarian and focal points, automate the drudgery, and stop adding paint. Reach for it when you are forming or reshaping a team, when a team has gone quiet or careless, or when work is being duplicated across sub-teams.
disable-model-invocation: true
---

# Pragmatic Teams

The advantages of being a pragmatic individual are multiplied manyfold if the
individual is working on a pragmatic team. Recast the individual techniques
for the group.

## 1. Organise around functionality, not job functions

**Organize Around Functionality, Not Job Functions** (Tip 60).

Divide your people into small teams, each responsible for a particular
functional aspect of the final system. Let the teams organise themselves
internally, building on individual strengths as they can. Each team has
responsibilities to others in the project, as defined by their agreed-upon
commitments.

- Functionality here does **not** necessarily mean end-user use cases. The
  database access layer counts, as does the help subsystem.
- Apply the same criteria you use to modularise code: cohesive, largely
  self-contained teams.
- **Warning sign that the organisation is wrong:** two sub-teams working on
  the same program module or class.

**Why it helps.** Organise resources the way you organise code — contracts,
decoupling, orthogonality — and you isolate the team as a whole from the
effects of change. If the user suddenly decides to change database vendors,
only the database team should be affected. If marketing decides to use an
off-the-shelf tool for the calendar function, the calendar group takes a hit.
Properly executed, this dramatically reduces the number of interactions
between individuals' work: reducing time scales, increasing quality, cutting
the number of defects. Each team knows that they alone are responsible for a
particular function, so they feel more ownership of their output.

**What it demands.** Responsible developers and strong project management.
Creating a pool of autonomous teams and letting them loose without
leadership is a recipe for disaster. The project needs at least **two
heads** — one technical, the other administrative. See
`references/organising-around-functionality.md` for what each head owns.

**Anti-pattern: the waterfall hierarchy.** Business analysts, architects,
designers, programmers, testers, documenters — with an implicit hierarchy in
which the closer to the user you are allowed, the more senior you are. It is
a mistake to think that analysis, design, coding and testing can happen in
isolation. They can't: they are different views of the same problem.
Programmers two or three levels removed from the actual users of their code
are unlikely to be aware of the context in which their work is used, and
cannot make informed decisions.

## 2. No broken windows — as a team

Quality is a team issue. The most diligent developer placed on a team that
just doesn't care will find it difficult to maintain the enthusiasm needed to
fix niggling problems — and worse if the team actively discourages spending
time on these fixes.

Teams as a whole should not tolerate broken windows: those small
imperfections that no one fixes. The team must take responsibility for the
quality of the product, supporting developers who understand the no-broken-
windows philosophy and encouraging those who haven't yet discovered it.

**Anti-pattern: the quality officer.** Some team methodologies appoint
someone to whom the team delegates responsibility for the quality of the
deliverable. This is clearly ridiculous. Quality can come only from the
individual contributions of all team members.

## 3. Do not be the boiled frog

The same thing happens to teams, and more easily. People assume that someone
else is handling an issue, or that the team leader must have OK'd a change
that your user is requesting. Even the best-intentioned teams can be oblivious
to significant changes in their projects.

**Fight this.**

1. Make sure everyone actively monitors the environment for changes.
2. Appoint a **chief water tester**. Have this person check constantly for
   increased scope, decreased time scales, additional features, new
   environments — anything that wasn't in the original agreement.
3. Keep metrics on new requirements.
4. The team needn't reject changes out of hand. You simply need to be aware
   that they're happening. Otherwise, it'll be you in the hot water.

## 4. Communicate — the team has a presence too

Developers in a team must talk to each other, but it is easy to forget that
the team itself has a presence within the organization. The team as an entity
needs to communicate clearly with the rest of the world.

| Worst teams | Great teams |
|---|---|
| Appear sullen and reticent | Have a distinct personality |
| Meetings with no structure, where no one wants to talk | People look forward to meetings: a well-prepared performance that makes everyone feel good |
| Documents are a mess — no two look the same, each uses different terminology | Documentation is crisp, accurate and consistent |
| — | The team speaks with one voice. They may even have a sense of humor. |

**The team speaks with one voice externally.** Internally, encourage lively,
robust debate — good developers tend to be passionate about their work.

**Brand your project.** A simple marketing trick that helps teams communicate
as one:

1. When you start a project, come up with a name for it — ideally something
   off-the-wall. (The authors named projects after killer parrots that prey
   on sheep, optical illusions, and mythical cities.)
2. Spend 30 minutes coming up with a zany logo, and use it on your memos and
   reports.
3. Use your team's name liberally when talking with people.

It sounds silly, but it gives your team an identity to build on, and the world
something memorable to associate with your work.

## 5. Don't repeat yourself — across people

Duplicated work between team members leads to wasted effort and can result in
a maintenance nightmare. Good communication helps, but sometimes something
extra is needed.

- **Project librarian.** Appoint a member responsible for coordinating
  documentation and code repositories. Other team members use this person as
  the first port of call when looking for something. A good librarian will
  also spot impending duplication by reading the material they're handling.
- **Focal points.** When the project is too big for one librarian (or no one
  wants the role), appoint people as focal points for various functional
  aspects. If people want to talk over date handling, they should know to
  talk with Mary. If there's a database schema issue, see Fred.
- Use groupware and searchable archives for communicating and storing
  questions and answers — the point is that the answer stays findable after
  the conversation.

## 6. Automate everything the team does

A great way to ensure both consistency and accuracy is to automate everything
the team does. Why lay code out manually when your editor can do it
automatically as you type? Why complete test forms when the overnight build
can run tests automatically?

**Appoint one or more tool builders** to construct and deploy the tools that
automate the project drudgery — build scripts, shell scripts, editor
templates, utility programs. To ensure that things get automated, someone has
to own it.

## 7. Know when to stop adding paint

Teams are made up of individuals.

1. Give each member the ability to shine in his or her own way.
2. Give them just enough structure to support them and to ensure that the
   project delivers against its requirements.
3. Then, like the painter, resist the temptation to add more paint.

## Team Algebra — sanity-check your staffing assumptions

In school: "If it takes 4 workers 6 hours to dig a ditch, how long would it
take 8 workers?" In real life, ask: **if it takes 4 programmers 6 months to
develop an application, how long would it take 8 programmers?** In how many
scenarios is the time actually reduced?

If you cannot answer that for your project, you do not yet know whether the
team you are forming is a plan or a hope.

## References

- `references/organising-around-functionality.md` — Tip 60 in depth: what
  counts as functionality, the warning signs, the two heads, the extra roles
  larger projects need, and the chief-programmer lineage.
- `references/team-hygiene.md` — broken windows, the chief water tester,
  team communication and branding, the librarian and focal points,
  automation ownership, and knowing when to stop adding paint, with source
  citations.
