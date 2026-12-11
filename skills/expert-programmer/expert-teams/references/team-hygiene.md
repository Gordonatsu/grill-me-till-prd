# Team Hygiene

The individual techniques, recast for a group. Each item below is a practice
the whole team owns, not a role one person holds.

## No Broken Windows

**Framework.** Quality is a team issue. The most diligent developer placed on
a team that just doesn't care will find it difficult to maintain the
enthusiasm needed to fix niggling problems. The problem is further
exacerbated if the team actively discourages the developer from spending time
on these fixes.

**Rule.** Teams as a whole should not tolerate broken windows — those small
imperfections that no one fixes. The team must take responsibility for the
quality of the product, supporting developers who understand the no-broken-
windows philosophy described in Software Entropy, and encouraging those who
haven't yet discovered it.

**Anti-pattern: the quality officer.** Some team methodologies have a quality
officer — someone to whom the team delegates the responsibility for the
quality of the deliverable. This is clearly ridiculous: quality can come only
from the individual contributions of all team members.

**Test.** The last time someone raised a small defect in review or standup,
what happened? If the answer is silence, the team has a broken window that
nobody owns.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams`

## Boiled Frogs

**Framework.** The frog in the pan doesn't notice the gradual change in its
environment, and ends up cooked. The same can happen to individuals who
aren't vigilant — it can be difficult to keep an eye on your overall
environment in the heat of project development.

**It is even easier for teams as a whole to get boiled.** People assume that
someone else is handling an issue, or that the team leader must have OK'd a
change that your user is requesting. Even the best-intentioned teams can be
oblivious to significant changes in their projects.

**Procedure.**

1. Fight this. Make sure everyone actively monitors the environment for
   changes.
2. Maybe appoint a **chief water tester**. Have this person check constantly
   for:
   - increased scope
   - decreased time scales
   - additional features
   - new environments
   - anything that wasn't in the original agreement
3. Keep metrics on new requirements.
4. The team needn't reject changes out of hand — you simply need to be aware
   that they're happening. Otherwise, it'll be you in the hot water.

**Test.** Compare today's scope, schedule and environment against the original
agreement. If you cannot produce the original agreement, you are already in
the pan and cannot measure the temperature.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams`

## Communicate

**Framework.** It is obvious that developers in a team must talk to each
other — the suggestions in Communicate! apply. But it is easy to forget that
the team itself has a presence within the organization. The team as an entity
needs to communicate clearly with the rest of the world.

**To outsiders, the worst project teams are those that appear sullen and
reticent:**

- They hold meetings with no structure, where no one wants to talk.
- Their documents are a mess: no two look the same, and each uses different
  terminology.

**Great project teams have a distinct personality:**

- People look forward to meetings with them, because they know they'll see a
  well-prepared performance that makes everyone feel good.
- The documentation they produce is crisp, accurate and consistent.
- The team speaks with one voice.
- They may even have a sense of humor.

**One voice externally, debate internally.** The team speaks with one voice
externally. Internally, strongly encourage lively, robust debate — good
developers tend to be passionate about their work.

### Branding the project

A simple marketing trick that helps teams communicate as one: generate a
brand.

1. When you start a project, come up with a name for it, ideally something
   off-the-wall. (The authors named projects after killer parrots that prey on
   sheep, optical illusions, and mythical cities.)
2. Spend 30 minutes coming up with a zany logo, and use it on your memos and
   reports.
3. Use your team's name liberally when talking with people.

It sounds silly, but it gives your team an identity to build on, and the world
something memorable to associate with your work.

**Test.** If a stakeholder outside the team was asked what your project is
called and what it does, would they answer the same thing the team would?
Inconsistent external answers mean the team has no voice yet.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams`

## Don't Repeat Yourself

**Framework.** Duplicated work between members of a team leads to wasted
effort, and can result in a maintenance nightmare. Good communication helps
here, but sometimes something extra is needed.

**Procedure.**

- **Appoint a project librarian.** Some teams appoint a member responsible for
  coordinating documentation and code repositories. Other team members can
  use this person as the first port of call when they're looking for
  something. A good librarian will also be able to spot impending duplication
  by reading the material they're handling.
- **Or appoint focal points.** When the project is too big for one librarian
  (or when no one wants to play the role), appoint people as focal points for
  various functional aspects of the work. If people want to talk over date
  handling, they should know to talk with Mary. If there's a database schema
  issue, see Fred.
- **Use shared, searchable archives** for communicating and archiving
  questions and answers, so that the answer survives the conversation.

**Test.** Ask three people on the team "who owns X?" for any X that is not a
single module. If the answers differ, or are "I don't know", duplication is
already happening somewhere.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams`

## Automation

**Framework.** A great way to ensure both consistency and accuracy is to
automate everything the team does. Why lay code out manually when your editor
can do it automatically as you type? Why complete test forms when the
overnight build can run tests automatically?

**Procedure.** Automation is an essential component of every project team. To
ensure that things get automated, appoint one or more team members as **tool
builders** to construct and deploy the tools that automate the project
drudgery. Have them produce build scripts, shell scripts, editor templates,
utility programs and the like.

**Test.** Is there a task the team performs at least twice a week that a
person does by hand, step by step? That task is the tool builder's backlog.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams` — see Ubiquitous Automation,
Ch8 §Ubiquitous Automation; Tip 61.

## Know When to Stop Adding Paint

**Framework.** Remember that teams are made up of individuals.

**Procedure.**

1. Give each member the ability to shine in his or her own way.
2. Give them just enough structure to support them and to ensure that the
   project delivers against its requirements.
3. Then, like the painter in Good-Enough Software, resist the temptation to
   add more paint.

**Anti-pattern.** Adding process, ceremony, roles or tooling to a team that
was already delivering. Structure is there to support and to guarantee
delivery against requirements — nothing more.

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams`

## Challenges the section poses

- Look around for successful teams outside the area of software development.
  What makes them successful? Do they use any of the processes discussed in
  this section?
- Next time you start a project, try convincing people to brand it. Give your
  organization time to become used to the idea, then do a quick audit to see
  what difference it made, both within the team and externally.
- **Team Algebra.** In school: "If it takes 4 workers 6 hours to dig a ditch,
  how long would it take 8 workers?" In real life, what factors affect the
  answer to "If it takes 4 programmers 6 months to develop an application,
  how long would it take 8 programmers?" In how many scenarios is the time
  actually reduced?

Source: `Pragmatic Teams — Ch8 §Pragmatic Teams`

## Cross-references the section gives

Software Entropy; Stone Soup and Boiled Frogs; Good-Enough Software;
Communicate!; The Evils of Duplication; Orthogonality; Design by Contract;
Decoupling and the Law of Demeter; Ubiquitous Automation.
