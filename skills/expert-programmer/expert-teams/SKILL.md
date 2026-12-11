---
name: expert-teams
description: Organise a team so pragmatic techniques survive other people. Use when forming or reshaping a team, when a team has gone quiet or careless, or when sub-teams duplicate work.
disable-model-invocation: true
---

# Pragmatic Teams

A pragmatic individual on a non-pragmatic team loses. Recast the individual techniques for the group
and the advantages multiply.

## 1. Organise around functionality, not job functions

**Tip 60.** Divide people into small teams, each responsible for one functional aspect of the system,
and let each team self-organise around individual strengths. Functionality does **not** mean end-user
use cases only: the database access layer counts, and so does the help subsystem. Use the same criteria
as modularising code — cohesive, largely self-contained.

The payoff is the same as decoupling code: contracts, decoupling and orthogonality applied to people
isolate the team from change. A sudden database-vendor switch should hit only the database team; an
off-the-shelf calendar tool should hit only the calendar group. Fewer interactions between individuals'
work means reduced time scales, higher quality, fewer defects — and each team, knowing it alone owns a
function, feels more ownership of the output.

- **Warning sign the organisation is wrong:** two sub-teams working on the same module or class.
- **What it demands:** responsible developers plus strong project management. A pool of autonomous teams
  loosed without leadership is a recipe for disaster. The project needs at least **two heads** — one
  technical, one administrative; see `references/organising-around-functionality.md` for what each owns.
- **Anti-pattern — the waterfall hierarchy:** analysts, architects, designers, programmers, testers,
  documenters, with seniority ranked by proximity to the user. Analysis, design, coding and testing cannot
  happen in isolation; they are different views of one problem. Programmers three levels from the users
  cannot make informed decisions.

## 2. No broken windows, as a team

Quality is a team issue. The most diligent developer on a team that does not care will struggle to keep
fixing niggling problems — and fails outright if the team discourages the time. The team as a whole
refuses broken windows, supports the members who get it, and draws in those who do not. **Anti-pattern:
the quality officer** — delegating deliverable quality to one person is ridiculous, since quality comes
only from every individual contribution.

## 3. Do not be the boiled frog

It happens to teams more easily: everyone assumes someone else handles the issue, or that the leader must
have approved the change the user just requested. Even good teams go oblivious to significant drift. So:

1. Everyone actively monitors the environment for change.
2. Appoint a **chief water tester** to watch constantly for increased scope, shrinking schedules, added
   features, new environments — anything outside the original agreement.
3. Keep metrics on new requirements.
4. Do not reject changes out of hand — just be aware they are happening, or you will be the one in hot water.

## 4. The team has a presence too

Developers must talk to each other, but the team also exists as an entity inside the organisation.

| Worst teams | Great teams |
|---|---|
| Sullen, reticent | Have a distinct personality |
| Structureless meetings nobody wants to attend | Meetings people look forward to: a well-prepared performance that makes everyone feel good |
| Documents a mess, no two alike, different terminology each | Documentation crisp, accurate, consistent |
| Many competing voices | **One voice** externally — and possibly a sense of humour |

Externally one voice; internally encourage lively, robust debate, because good developers are passionate.

**Brand the project**, cheaply: name it (off-the-wall is fine — the authors used killer parrots that eat
sheep, optical illusions and mythical cities), spend 30 minutes on a zany logo, put it on memos and
reports, and use the name liberally when talking to anyone. It sounds silly; it gives the team an identity
and the organisation something memorable to attach to your work.

## 5. Don't repeat yourself — across people

Duplicated work between members wastes effort and produces a maintenance nightmare. Communication helps;
sometimes you need structure on top:

- **Project librarian** — owns coordination of documentation and code repositories, is the first port of
  call when someone is looking for something, and spots impending duplication by reading what passes
  through their hands.
- **Focal points** — when the project outgrows one librarian, or nobody wants the job, name people per
  functional area: date handling goes to Mary, schema questions to Fred.
- **Shared, searchable archives** — groupware for questions and answers, so the answer outlives the
  conversation.

## 6. Automate everything the team does

Automation buys consistency and accuracy: do not lay out code by hand when the editor can do it while you
type, and do not complete test forms when the overnight build can run them. **Appoint one or more tool
builders** for the drudgery — build scripts, shell scripts, editor templates, utilities. Things only get
automated if someone owns them.

## 7. Know when to stop adding paint

Teams are people. Give each member the ability to shine their own way, give them just enough structure to
support them and deliver against requirements — then resist the painter's temptation to add more paint.

## Team algebra

The school version: if 4 workers dig a ditch in 6 hours, how long do 8 take? The real question: **if 4
programmers take 6 months, how long do 8 take** — and in how many scenarios does the time actually drop?
If you cannot answer that for your project, the team you are forming is a hope, not a plan.

## Checklist

- [ ] No module or class has two owners; every functional area has exactly one team.
- [ ] Both heads exist — technical and administrative — and their remit is written down.
- [ ] Quality is undistributed: no single quality officer.
- [ ] A named chief water tester is watching scope, schedule and environment.
- [ ] One external voice; documents share terminology and format.
- [ ] A librarian or focal-point map exists and people know it.
- [ ] Build, test and layout are automated, with a named tool builder.
- [ ] Staffing math is answered, not assumed.

## Output

Diagnose by symptom: **duplication** (two sub-teams on one module → split by function, not by layer),
**silence** (no internal debate, one voice externally too → meetings and terminology), **drift** (scope
growing unnoticed → water tester plus requirement metrics), **rot** (broken windows tolerated → remove the
quality officer), **guesswork** (staffing claims you cannot defend → run team algebra). State which
mechanism you are adding and which existing role it lands on — never add a role without naming the person
it displaces. Read `references/organising-around-functionality.md` for team shape, extra roles on large
projects and the chief-programmer lineage, and `references/team-hygiene.md` for the communication, branding,
librarian and automation detail.

## References

- `references/organising-around-functionality.md` — Tip 60 in depth: what counts as functionality, warning signs, the two heads, extra roles, the chief-programmer lineage.
- `references/team-hygiene.md` — broken windows, the chief water tester, team presence and branding, librarian and focal points, automation ownership, knowing when to stop.
