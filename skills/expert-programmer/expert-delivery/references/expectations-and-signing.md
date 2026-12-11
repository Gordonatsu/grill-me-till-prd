# Great Expectations and Pride and Prejudice

## Great Expectations

The section's opening evidence that expectations, not specifications, decide
success:

- A company announces record profits, and its share price drops 20%. The
  financial news explains that the company failed to meet analysts'
  expectations.
- A child opens an expensive Christmas present and bursts into tears — it
  wasn't the cheap doll the child was hoping for.
- A project team works miracles to implement a phenomenally complex
  application, only to have it shunned by its users because it doesn't have a
  help system.

**In an abstract sense, an application is successful if it correctly
implements its specifications. Unfortunately, this pays only abstract bills.**

**In reality, the success of a project is measured by how well it meets the
expectations of its users.** A project that falls below their expectations is
deemed a failure, no matter how good the deliverable is in absolute terms.
However, like the parent of the child expecting the cheap doll, go too far and
you'll be a failure, too.

### Tip 69 — Gently Exceed Your Users' Expectations

> However, the execution of this tip requires some work.

Source: `Great Expectations — Ch8 §Great Expectations; Tip 69`

## Communicating Expectations

Users initially come to you with some vision of what they want. It may be
incomplete, inconsistent, or technically impossible, but it is theirs, and
like the child at Christmas, they have some emotion invested in it. **You
cannot just ignore it.**

**Procedure.**

1. As your understanding of their needs develops, find the areas where their
   expectations cannot be met, or where their expectations are perhaps too
   conservative.
2. Communicate this. Work with your users so that their understanding of what
   you'll be delivering is accurate.
3. Do this **throughout the development process**, not once.
4. Never lose sight of the business problems your application is intended to
   solve.

**On "managing expectations".** Some consultants call this process "managing
expectations" — actively controlling what users should hope to get from their
systems. The authors think this is a somewhat elitist position.

> Our role is not to control the hopes of our users. Instead, we need to work
> with them to come to a common understanding of the development process and
> the final deliverable, along with those expectations they have not yet
> verbalized.

If the team is communicating fluently with the outside world, this process is
almost automatic; everyone should understand what's expected and how it will
be built.

**Facilitating techniques.** Of all the techniques that can facilitate this
process, **Tracer Bullets** and **Prototypes and Post-it Notes** are the most
important.

- Both let the team construct something that the user can see.
- Both are ideal ways of communicating your understanding of their
  requirements.
- Both let you and your users practise communicating with each other.

Source: `Communicating Expectations — Ch8 §Great Expectations`

## The Extra Mile

If you work closely with your users, sharing their expectations and
communicating what you're doing, then there will be few surprises when the
project gets delivered.

**This is a BAD THING.**

> Try to surprise your users. Not scare them, mind you, but delight them.

Give them that little bit more than they were expecting. The extra bit of
effort it requires to add some user-oriented feature to the system will pay
for itself time and time again in goodwill.

**Listen to your users as the project progresses** for clues about what
features would really delight them. Some things you can add relatively easily
that look good to the average user:

- Balloon or tooltip help
- Keyboard shortcuts
- A quick reference guide as a supplement to the user's manual
- Colorization
- Log file analyzers
- Automated installation
- Tools for checking the integrity of the system
- The ability to run multiple versions of the system for training
- A splash screen customized for their organization

All of these things are relatively superficial, and don't really overburden
the system with feature bloat. However, each tells your users that the
development team cared about producing a great system, one that was intended
for real use.

**The constraint.** Just remember not to break the system adding these new
features.

**Test.** List the last three things your users praised. If none of them was a
feature nobody asked for, the team has been delivering to specification rather
than to delight.

Source: `The Extra Mile — Ch8 §Great Expectations; Tip 69`

## Pride and Prejudice

Pragmatic Programmers don't shirk from responsibility. Instead, we rejoice in
accepting challenges and in making our expertise well known. If we are
responsible for a design, or a piece of code, we do a job we can be proud of.

### Tip 70 — Sign Your Work

> Craftsmen of an earlier age were proud to sign their work. You should be,
> too.

Source: `Pride and Prejudice — Ch8 §Pride and Prejudice; Tip 70`

## The ownership problem — and its rules

Project teams are still made up of people, and this rule can cause trouble.

**The failure mode.** On some projects, the idea of code ownership can cause
cooperation problems:

- People may become territorial, or unwilling to work on common foundation
  elements.
- The project may end up like a bunch of insular little fiefdoms.
- You become prejudiced in favour of your code and against your coworkers.

**That's not what we want.**

- You shouldn't jealously defend your code against interlopers.
- By the same token, you should treat other people's code with respect.
- **The Golden Rule** — "Do unto others as you would have them do unto you" —
  and a foundation of mutual respect among the developers is critical to make
  this tip work.

**The opposite failure mode: anonymity.** Anonymity, especially on large
projects, can provide a breeding ground for sloppiness, mistakes, sloth, and
bad code. It becomes too easy to see yourself as just a cog in the wheel,
producing lame excuses in endless status reports instead of good code.

**Communal ownership.** While code must be owned, it doesn't have to be owned
by an individual. Kent Beck's eXtreme Programming method recommends communal
ownership of code — but this also requires additional practices, such as pair
programming, to guard against the dangers of anonymity.

## The standard a signature sets

> We want to see pride of ownership. "I wrote this, and I stand behind my
> work."

Your signature should come to be recognized as an indicator of quality. People
should see your name on a piece of code and expect it to be:

- solid
- well written
- tested
- documented

A really professional job. Written by a real professional.

**Test.** Would you be comfortable if every commit, review comment and
document you produced this week were displayed with your name beside it? If
not, that is the work to fix — not the attribution.

Source: `Pride and Prejudice — Ch8 §Pride and Prejudice; Tip 70`

## Challenges the sections pose

- Sometimes the toughest critics of a project are the people who worked on
  it. Have you ever experienced disappointment that your own expectations
  weren't met by something you produced? How could that be? Maybe there's
  more than logic at work here.
- What do your users comment on when you deliver software? Is their attention
  to the various areas of the application proportional to the effort you
  invested in each? What delights them?

Source: `Great Expectations — Ch8 §Great Expectations`

## Cross-references the section gives

Great Expectations → Good-Enough Software; Tracer Bullets; Prototypes and
Post-it Notes; The Requirements Pit.
