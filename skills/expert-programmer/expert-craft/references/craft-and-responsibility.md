# Craft, Responsibility and Entropy

## What makes a Pragmatic Programmer

Five characteristics, stated by the authors as the shared profile. Use them
as a self-assessment, not a personality test.

| Characteristic | What it looks like in practice |
|---|---|
| **Early adopter / fast adapter** | An instinct for technologies and techniques, and a love of trying things out. Given something new, you grasp it quickly and integrate it with the rest of your knowledge. Your confidence is born of experience. |
| **Inquisitive** | You ask questions. *That's neat — how did you do that? Did you have problems with that library? How are symbolic links implemented?* You are a pack rat for little facts, each of which may affect some decision years from now. |
| **Critical thinker** | You rarely take things as given without first getting the facts. When colleagues say "because that's the way it's done," or a vendor promises the solution to all your problems, you smell a challenge. |
| **Realistic** | You try to understand the underlying nature of each problem. That realism gives you a feel for how difficult things are and how long they will take — and the stamina to keep at it. |
| **Jack of all trades** | Familiar with a broad range of technologies and environments, keeping abreast of new developments. Your current job may require you to be a specialist, but you can always move on to new areas and new challenges. |

Source: `What Makes a Pragmatic Programmer? — Ch1 front matter`

## Tip 1 — Care About Your Craft

> We feel that there is no point in developing software unless you care about
> doing it well.

Source: `It's a Continuous Process — Ch1 §It's a Continuous Process; Tip 1`

## Tip 2 — Think! About Your Work

> In order to be a Pragmatic Programmer, we're challenging you to think about
> what you're doing while you're doing it. This isn't a one-time audit of
> current practices — it's an ongoing critical appraisal of every decision you
> make, every day, and on every development. Never run on auto-pilot.

The old IBM corporate motto, THINK!, is the Pragmatic Programmer's mantra.

**Kaizen** — continuously making many small improvements — applies to
individuals as well as to projects: every day, refine the skills you have and
add new tools.

**The cost is real.** This takes up valuable time that is probably already
under tremendous pressure. The reward is a more active involvement with a job
you love, a feeling of mastery over an increasing range of subjects, and
pleasure in a feeling of continuous improvement. Over the long term the time
investment is repaid as you and your team become more efficient and write code
that is easier to maintain.

Source: `It's a Continuous Process — Ch1 §It's a Continuous Process; Tip 2`

## Take Responsibility

**Framework.** Responsibility is something you actively agree to. You make a
commitment to ensure that something is done right, but you don't necessarily
have direct control over every aspect of it.

**Procedure.**

1. In addition to doing your own personal best, analyse the situation for
   risks that are beyond your control.
2. You have the right *not* to take on responsibility for an impossible
   situation, or one in which the risks are too great. Make the call based on
   your own ethics and judgment.
3. When you do accept responsibility for an outcome, expect to be held
   accountable for it.
4. When you make a mistake (as we all do) or an error in judgment, admit it
   honestly and try to offer options.
5. Don't blame someone or something else, and don't make up an excuse. Don't
   blame a vendor, a programming language, management, or your coworkers. Any
   and all of these may play a role, but it is up to you to provide
   solutions, not excuses.

**Test.** If there was a risk that the vendor wouldn't come through for you,
then you should have had a contingency plan. If the disk crashes — taking all
of your source code with it — and you don't have a backup, it's your fault.

**Modern equivalent.** A backup you have never restored is not a backup. A
vendor dependency you have never had fail is not a dependency you have
planned for. Name the risk, then name the plan.

Source: `The Cat Ate My Source Code — Ch1 §The Cat Ate My Source Code`

## Tip 3 — Provide Options, Don't Make Lame Excuses

> Before you approach anyone to tell them why something can't be done, is
> late, or is broken, stop and listen to yourself. Talk to the rubber duck on
> your monitor, or the cat. Does your excuse sound reasonable, or stupid?

**Procedure.**

1. Run through the conversation in your mind. What is the other person likely
   to say? Will they ask "Have you tried this…" or "Didn't you consider
   that?" How will you respond?
2. Before you go and tell them the bad news, is there anything else you can
   try? Sometimes you just know what they are going to say — save them the
   trouble.
3. Instead of excuses, provide options. Don't say it can't be done; explain
   what can be done to salvage the situation:
   - Does code have to be thrown out? Educate them on the value of
     refactoring.
   - Do you need to spend time prototyping to determine the best way to
     proceed?
   - Do you need to introduce better testing or automation to prevent it from
     happening again?
   - Perhaps you need additional resources. Don't be afraid to ask, or to
     admit that you need help.
4. Flush out the lame excuses before voicing them aloud. If you must, tell
   your cat first.

**Anti-pattern.** The bank teller, the auto mechanic, the clerk who hands you
a reason instead of a remedy. Note what you think of them and their company as
a result — that is what your own excuses do to you.

Source: `The Cat Ate My Source Code — Ch1 §The Cat Ate My Source Code; Tip 3`

## The Broken Window Theory

**Framework.** One broken window, left unrepaired for any substantial length
of time, instills in the inhabitants of the building a sense of abandonment —
a sense that the powers that be don't care. So another window gets broken.
People start littering. Graffiti appears. Serious structural damage begins. In
a relatively short space of time the building becomes damaged beyond the
owner's desire to fix it, and the sense of abandonment becomes reality.

Police departments in New York and other major cities used this to crack
down on the small stuff in order to keep out the big stuff. It works.

**Applied to software.** When disorder increases in software, programmers
call it *software rot*. The most important contributing factor is the
psychology, or culture, at work on a project — even on a team of one. Neglect
accelerates the rot faster than any other factor.

### Tip 4 — Don't Live with Broken Windows

> Don't leave "broken windows" (bad designs, wrong decisions, or poor code)
> unrepaired. Fix each one as soon as it is discovered. If there is
> insufficient time to fix it properly, then board it up.

**Procedure.**

1. Fix each broken window as soon as it is discovered.
2. If there is insufficient time to fix it properly, **board it up**: comment
   out the offending code, display a "Not Implemented" message, substitute
   dummy data instead. Take some action to prevent further damage and to show
   that you're on top of the situation.
3. One broken window — a badly designed piece of code, a poor management
   decision the team must live with for the duration of the project — is all
   it takes to start the decline.
4. If you find yourself on a project with quite a few broken windows, it is
   all too easy to slip into the mindset of "All the rest of this code is
   crap, I'll just follow suit." It doesn't matter if the project has been
   fine up to this point. In the original experiment leading to the Broken
   Window Theory, an abandoned car sat for a week untouched. Once a single
   window was broken, the car was stripped and turned upside down within
   hours.
5. By the same token, on a team where the code is pristinely beautiful —
   cleanly written, well designed, elegant — you will likely take extra
   special care not to mess it up, just like the firefighters. Even if there
   is a fire raging (deadline, release date, trade show demo), you don't want
   to be the first one to make a mess.

**Anti-pattern.** "No one has the time to go around cleaning up all the
broken glass of a project." Continue to think like that and you had better
plan on getting a dumpster, or moving to another neighbourhood. Don't let
entropy win.

**Modern boarding-up options.** A `TODO` tied to a tracked issue, a failing
test marked with the reason it is expected to fail, a feature flag that
defaults off, a lint rule that forbids the pattern from spreading. "Boarding
up" means the decay is visibly owned, not silently accepted.

Source: `Software Entropy — Ch1 §Software Entropy; Tip 4`

## Stone Soup

**Framework: be a catalyst.** The soldiers knew exactly what was needed, but
asking permission to tackle the whole thing would have produced delays and
blank stares — committees, budgets needing approval, everyone guarding their
own resources. Sometimes this is called *start-up fatigue*.

It is time to bring out the stones.

### Tip 5 — Be a Catalyst for Change

**Procedure.**

1. Work out what you can reasonably ask for.
2. Develop it well.
3. Once you've got it, show people, and let them marvel.
4. Then say "of course, it would be better if we added…." Pretend it's not
   important. Sit back and wait for them to start asking you to add the
   functionality you originally wanted.

People find it easier to join an ongoing success. Show them a glimpse of the
future and you'll get them to rally around. Rear Admiral Dr. Grace Hopper:
"It's easier to ask forgiveness than it is to get permission."

Source: `Stone Soup and Boiled Frogs — Ch1 §Stone Soup and Boiled Frogs; Tip 5`

## The Boiled Frog

**Framework: gradual deception through narrow focus.** Read the same story
from the villagers' side and it is about focusing too tightly. The villagers
think about the stones and forget about the rest of the world. We all fall for
it, every day. Things just creep up on us.

The symptoms are familiar: projects slowly and inexorably get totally out of
hand. Most software disasters start out too small to notice, and most project
overruns happen a day at a time. Systems drift from their specifications
feature by feature, while patch after patch gets added to a piece of code
until there's nothing of the original left. It is often the accumulation of
small things that breaks morale and teams.

### Tip 6 — Remember the Big Picture

> Keep an eye on the big picture. Constantly review what's happening around
> you, not just what you personally are doing.

**Distinction to keep straight.** The frog's problem is *different* from the
broken windows issue. In the Broken Window Theory, people lose the will to
fight entropy because they perceive that no one else cares. The frog just
doesn't notice the change.

**Test for your own catalysis** (raised by John Lakos while reviewing the
manuscript). The soldiers progressively deceive the villagers, but the change
they catalyze does them all good. By progressively deceiving the frog, you do
it harm. Can you determine whether you're making stone soup or frog soup when
you try to catalyze change? Is the decision subjective or objective?

**Practical tripwires for the frog.** A standing calendar review of scope
against the original specification; a written "why we are doing this" that
you re-read on a cadence; a metric you committed to and now describe
differently. Drift becomes visible when you re-anchor to a record you made
before the drift started.

Source: `Stone Soup and Boiled Frogs — Ch1 §Stone Soup and Boiled Frogs; Tip 6`

## Good-Enough Software

**Framework.** You can discipline yourself to write software that's good
enough — good enough for your users, for future maintainers, for your own
peace of mind. You will be more productive, your users will be happier, and
your programs may well be better for their shorter incubation.

The qualification matters: "good enough" does **not** imply sloppy or poorly
produced code. All systems must meet their users' requirements to be
successful. You are simply advocating that users be given an opportunity to
participate in the process of deciding when what you've produced is good
enough.

### Tip 7 — Make Quality a Requirements Issue

> The scope and quality of the system you produce should be specified as part
> of that system's requirements.

**Procedure.**

1. Normally you're writing software for other people, and you'll remember to
   get requirements from them. But how often do you ask them how good they
   want their software to be?
2. Recognise when there is no choice. Pacemakers, the space shuttle, a
   low-level library that will be widely disseminated: the requirements will
   be more stringent and your options more limited.
3. On a brand new product, weigh the marketing people's promises, end-user
   plans based on a delivery schedule, and your company's cash-flow
   constraints. It would be unprofessional to ignore these users'
   requirements simply to add new features, or to polish up the code just one
   more time.
4. Do not panic. It is equally unprofessional to promise impossible time
   scales and to cut basic engineering corners to meet a deadline.
5. Many users would rather use software with some rough edges today than wait
   a year for the multimedia version. Many IT departments with tight budgets
   would agree. Great software today is often preferable to perfect software
   tomorrow. Give your users something to play with early; their feedback will
   often lead you to a better eventual solution.

**What this looks like as an artefact.** A quality section in the
requirements: which defects are acceptable, which are not, what response time
counts as a failure, what happens when a dependency is unavailable, what the
user is expected to tolerate. If quality is not written down, someone else
decides it — usually at the worst moment.

Source: `Good-Enough Software — Ch1 §Good-Enough Software; Tip 7`

## Know When to Stop

**Framework.** In some ways, programming is like painting. You start with a
blank canvas and certain basic raw materials, and use a combination of
science, art and craft to decide what to do with them. You sketch out an
overall shape, paint the underlying environment, then fill in the details. You
constantly step back with a critical eye to view what you've done. Every now
and then you'll throw a canvas away and start again.

But artists will tell you that all the hard work is ruined if you don't know
when to stop. Add layer upon layer, detail over detail, and the painting
becomes lost in the paint.

**Rule.** Don't spoil a perfectly good program by overembellishment and
over-refinement. Move on, and let your code stand in its own right for a
while. It may not be perfect. Don't worry: it could never be perfect.

**Test.** Has the change you are about to make been requested by a user, or
by a defect you can name? If neither, you are adding paint, not solving a
problem.

Source: `Good-Enough Software — Ch1 §Good-Enough Software`

## Cross-references the chapter gives

- The Cat Ate My Source Code → Prototypes and Post-it Notes, Refactoring,
  Code That's Easy to Test, Ubiquitous Automation, Ruthless Testing.
- Software Entropy → Stone Soup and Boiled Frogs, Refactoring, Pragmatic
  Teams.
- Stone Soup and Boiled Frogs → Software Entropy, Programming by
  Coincidence, Refactoring, The Requirements Pit, Pragmatic Teams.
- Good-Enough Software → Tracer Bullets, The Requirements Pit, Pragmatic
  Teams, Great Expectations.
