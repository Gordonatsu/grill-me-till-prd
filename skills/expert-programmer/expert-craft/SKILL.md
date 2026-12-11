---
name: expert-craft
description: Run the professional-practice layer of software work — own the outcome instead of explaining it away, stop entropy before it spreads, decide what "good enough" means with your users, keep your knowledge portfolio solvent, and pitch every idea so the audience actually receives it. Reach for it when you are about to deliver bad news, when a codebase is sliding, when you are tempted to keep polishing, when your skills feel stale, or when a memo or proposal has to land.
disable-model-invocation: true
---

# Craft, Responsibility and Communication

The book's premise for this layer: you are responsible for your own career,
your project and your day-to-day work; a project decays unless you actively
fight it; and everything you produce has to be received by somebody.

## 1. Turn off auto-pilot

**Think! About Your Work** (Tip 2). Not a one-time audit of current practices
— an ongoing critical appraisal of every decision you make, every day, on
every development. Never run on auto-pilot.

This costs time you do not have. The reward is a more active involvement
with a job you love, a feeling of mastery over an increasing range of
subjects, and pleasure in continuous improvement.

**Kaizen** — continuously making many small improvements — applies to
individuals as well as projects. Every day, refine the skills you have and
add new tools.

**Care About Your Craft** (Tip 1): there is no point in developing software
unless you care about doing it well.

## 2. Own the outcome

Responsibility is something you actively agree to. You commit to ensuring
something is done right, but you do not necessarily control every aspect of
it.

1. Do your own personal best, **and** analyse the situation for risks beyond
   your control.
2. You have the right *not* to take on an impossible situation, or one where
   the risks are too great. Make the call on your own ethics and judgment.
3. Once you accept responsibility for an outcome, expect to be held
   accountable for it.
4. When you make a mistake or an error in judgment, admit it honestly and
   try to offer options.
5. Do not blame a vendor, a language, management or your coworkers. Any of
   these may play a role, but it is up to you to provide solutions, not
   excuses.

**Test.** If there was a risk the vendor would not come through, you should
have had a contingency plan. If the disk crashes — taking all your source
code with it — and you have no backup, it is your fault.

### Before you deliver bad news

**Provide Options, Don't Make Lame Excuses** (Tip 3).

1. Stop and listen to yourself. Talk to the rubber duck on your monitor, or
   the cat. Does your excuse sound reasonable, or stupid?
2. Run the conversation in your mind. They will ask "Have you tried this…?"
   or "Didn't you consider that?" — answer now, before you walk in.
3. Is there anything else you can try? If you already know what they will
   say, save them the trouble.
4. Do not say it cannot be done. Explain what *can* be done to salvage the
   situation:
   - Does code have to be thrown out? Educate them on the value of
     refactoring.
   - Do you need time prototyping to find the best way forward?
   - Do you need better testing or automation to prevent a recurrence?
   - Do you need additional resources? Ask. Admit you need help.

## 3. Fight entropy

**Don't Live with Broken Windows** (Tip 4). Bad designs, wrong decisions and
poor code are broken windows. Fix each as soon as it is discovered.

If there is insufficient time to fix it properly, **board it up**: comment out
the offending code, display a "Not Implemented" message, substitute dummy
data. Take some action to prevent further damage and to show that you are
on top of the situation.

- Neglect accelerates software rot faster than any other factor.
- If you think nobody has time to clean up all the broken glass, plan on
  getting a dumpster, or moving to another neighbourhood. Don't let entropy
  win.
- The reverse holds too: on pristinely beautiful code you will take extra
  special care not to be the first one to make a mess — the firefighters who
  stopped, mid-blaze, to roll out a mat before dragging hoses across the
  carpet.
- Anti-pattern: "All the rest of this code is crap, I'll just follow suit."

## 4. Be a catalyst — but watch the water temperature

**Be a Catalyst for Change** (Tip 5). When you know exactly what needs doing
and asking permission would bring delays, committees, budgets and blank
stares — "start-up fatigue" — bring out the stones.

1. Work out what you can reasonably ask for.
2. Develop it well.
3. Show people, and let them marvel.
4. Then say "of course, it would be better if we added…." Pretend it is not
   important. Sit back and wait for them to ask you to add the functionality
   you originally wanted.

People find it easier to join an ongoing success.

**Remember the Big Picture** (Tip 6). The same story read from the villagers'
side is gentle, gradual deception. Projects slowly and inexorably get totally
out of hand. Most software disasters start out too small to notice, and most
project overruns happen a day at a time.

- The frog does not notice the slow rise in temperature. Constantly review
  what is happening around you, not just what you personally are doing.
- Keep the two failure modes distinct. In the Broken Window Theory people
  lose the will to fight entropy because they perceive that no one else
  cares. The frog just does not notice the change.
- **Test:** are you making stone soup (catalysing change that does everyone
  good) or frog soup (progressively deceiving people into harm)? Is the
  decision subjective or objective?

## 5. Make quality a requirement, then stop

**Make Quality a Requirements Issue** (Tip 7). The scope and quality of the
system you produce should be specified as part of that system's requirements.

1. Ask users how good they want their software to be — not just what it must
   do. You already gather requirements from them; how often do you ask this?
2. Recognise when there is no choice. Pacemakers, the space shuttle, a
   widely disseminated low-level library: requirements are more stringent
   and your options more limited.
3. On a brand-new product, weigh marketing promises, end-user plans based on
   a delivery schedule, and cash-flow constraints. It is unprofessional to
   ignore these to add features or polish the code one more time.
4. It is equally unprofessional to promise impossible time scales and cut
   basic engineering corners to meet a deadline.
5. Many users would rather use software with some rough edges today than
   wait a year for the multimedia version. Give them something to play with
   early; their feedback often leads to a better eventual solution.

"Good enough" does **not** imply sloppy or poorly produced code. All systems
must meet their users' requirements to be successful; you are simply
advocating that users get to participate in deciding when what you produced
is good enough.

**Know when to stop.** Programming is like painting: sketch the overall
shape, paint the underlying environment, fill in details, step back with a
critical eye. All the hard work is ruined if you do not know when to stop —
layer upon layer, detail over detail, and the painting is lost in the paint.
Do not spoil a perfectly good program by overembellishment and
over-refinement. Move on and let your code stand in its own right for a
while. It may not be perfect. It could never be perfect.

## 6. Keep the portfolio solvent

**Invest Regularly in Your Knowledge Portfolio** (Tip 8). Your knowledge and
experience are your most important professional assets — and they are
*expiring assets*. Manage them with the five rules of financial portfolio
management: invest regularly as a habit; diversify; balance conservative
against high-risk/high-reward; buy low and sell high; review and rebalance
periodically.

The concrete targets, the "opportunities for learning" rule and the guru
protocol are in `references/knowledge-portfolio.md`.

**Critically Analyze What You Read and Hear** (Tip 9). Ensure the knowledge
in your portfolio is accurate and unswayed by either vendor or media hype.

- Beware the zealots who insist their dogma provides the only answer — it
  may or may not be applicable to you and your project.
- Never underestimate the power of commercialism. A search engine listing a
  hit first does not mean it is the best match; the content provider can pay
  for top billing. A bookstore featuring a book prominently does not mean it
  is a good book, or even popular.

## 7. Communicate so the message lands

**It's Both What You Say and the Way You Say It** (Tip 10). Having the best
ideas, the finest code, or the most pragmatic thinking is ultimately sterile
unless you can communicate with other people. A good idea is an orphan
without effective communication.

The book's own summary is the checklist — run it before any memo, proposal,
presentation or difficult conversation:

- Know what you want to say.
- Know your audience.
- Choose your moment.
- Choose a style.
- Make it look good.
- Involve your audience.
- Be a listener.
- Get back to people.

Each item with its procedure, the WISDOM audience acrostic, and the e-mail
rules are in `references/communicate.md`.

## References

- `references/craft-and-responsibility.md` — the five Pragmatic Programmer
  characteristics, taking responsibility, the options-not-excuses procedure,
  the Broken Window Theory, stone soup, the boiled frog and good-enough
  software, with source citations.
- `references/knowledge-portfolio.md` — portfolio rules, concrete learning
  goals, learning opportunities, critical thinking and the care and
  cultivation of gurus.
- `references/communicate.md` — the eight-point communication procedure, the
  WISDOM acrostic worked example, and the e-mail checklist.
