---
name: expert-craft
description: Own the outcome, not the excuse. Use when delivering bad news, a codebase is sliding, you want another week of polish, your skills feel stale, or a proposal has to land.
disable-model-invocation: true
---

# Craft, Responsibility and Communication

The premise for this layer: you are responsible for your career, your project and your day; a
project decays unless you actively fight it; and everything you produce must be received by somebody.

## 1. Care, and turn off auto-pilot

**Tip 1 — care about your craft.** There is no point developing software unless you care about doing
it well. **Tip 2 — think about your work**: not a one-time audit of practice but an ongoing critical
appraisal of every decision, every day, on every development. It costs time you do not have, and buys
active involvement in a job you love, mastery over a widening range of subjects, and pleasure in
continuous improvement. **Kaizen** applies to individuals as much as projects: every day refine the
skills you have and add a tool.

## 2. Own the outcome

Responsibility is something you actively agree to. You commit to ensuring something is done right;
you do not necessarily control every aspect of it.

1. Do your personal best **and** analyse the situation for risks beyond your control.
2. You have the right to refuse an impossible situation, or one whose risks are too great. That call
   is yours to make on your own ethics and judgment.
3. Once you accept responsibility for an outcome, expect to be held accountable for it.
4. When you err, admit it honestly and try to offer options.
5. Do not blame a vendor, a language, management or coworkers. They may all have played a part — it is
   still on you to provide solutions rather than excuses.

**The test:** if there was a risk the vendor would not deliver, you should have had a contingency. If
the disk dies with your source and there is no backup, that is your fault.

**Tip 3 — provide options, don't make lame excuses.** Before you walk in with bad news: listen to
yourself — does the excuse sound reasonable or stupid? Run the conversation mentally and answer
"have you tried this?" now. Try whatever remains, since you already know they will ask. Then never say
it cannot be done; say what *can* be done to salvage it — education on the value of refactoring instead
of throwing code out, time to prototype the way forward, better testing or automation to prevent
recurrence, or additional resources. Admitting you need help is a professional act.

## 3. Fight entropy

**Tip 4 — don't live with broken windows.** Bad designs, wrong decisions and poor code are broken
windows; fix each as soon as it is discovered, and if there is no time to fix it properly, **board it
up** — comment the code out, show "Not Implemented", substitute dummy data. Any action beats inaction:
it prevents further damage and shows you are on top of the situation. Neglect accelerates rot faster
than anything else, and the anti-pattern is "all the rest of this code is crap, I'll follow suit". If
you believe nobody has time to clean up the glass, plan on a dumpster or a new neighbourhood. The
reverse also holds: on pristinely beautiful code you take special care not to be the first to make a
mess, like firefighters who rolled out a mat before dragging hoses across the carpet. For the refactor
procedure itself, use the refactoring-discipline skill.

## 4. Be a catalyst, and watch the water

**Tip 5 — be a catalyst for change.** When you know what needs doing and asking permission would buy
delays, committees, budgets and blank stares ("start-up fatigue"), bring out the stones: work out what
you can reasonably ask for, develop it well, show people and let them marvel, then say "of course, it
would be better if we added…" — pretended not to care — and wait to be asked to add what you wanted
all along. People find it easier to join an ongoing success.

**Tip 6 — remember the big picture.** The same story, read from the villagers' side, is gentle gradual
deception. Most software disasters start too small to notice and most overruns happen a day at a time;
the frog does not feel the slow rise. Constantly review what is happening *around* you, not only what
you are doing. Keep the two failure modes distinct: the broken window makes people lose the will to
fight because they think nobody cares; the frog simply does not notice. **Test:** are you making stone
soup (catalysing change that helps everyone) or frog soup (gradually deceiving people into harm)? Is the
decision subjective or objective?

## 5. Make quality a requirement, then stop

**Tip 7.** Scope and quality belong *in* the requirements. Ask users how good the software must be, not
only what it must do — you gather requirements from them constantly and almost never ask that. Recognise
where there is no choice: pacemakers, the space shuttle, a widely disseminated low-level library. On a
new product, weigh marketing promises, users' plans built on the delivery date, and cash flow: ignoring
them to polish once more is unprofessional, and so is promising an impossible date then cutting basic
engineering corners to hit it. Many users prefer rough edges today over a multimedia version in a year,
and early feedback usually improves the eventual answer.

"Good enough" never means sloppy — it means meeting the users' requirements, with them participating in
the decision. **Know when to stop.** Programming is painting: sketch, block in the environment, fill
details, step back critically. Add layer upon layer and the painting is lost in the paint. Move on and
let the code stand; it may not be perfect and could never have been.

## 6. Keep the portfolio solvent

**Tip 8 — invest regularly in your knowledge portfolio.** Knowledge and experience are your most
valuable professional assets and they are *expiring* assets. Apply the five rules of portfolio
management: invest as a habit, diversify, balance conservative against high-risk/high-reward, buy low
and sell high, review and rebalance periodically. **Tip 9 — critically analyze what you read and hear**,
so the portfolio is not steered by vendor or media hype. Beware zealots insisting their dogma is the only
answer; never underestimate commercialism — a top search listing is paid for, and a front-table book is
not necessarily a good one.

Read `references/knowledge-portfolio.md` for the concrete learning targets, the "opportunities for
learning" rule and the guru protocol.

## 7. Communicate so the message lands

**Tip 10 — it's both what you say and the way you say it.** Best ideas, finest code, most pragmatic
thinking: all sterile unless you can communicate. A good idea is an orphan without effective delivery.
Run the checklist before any memo, proposal, presentation or difficult conversation:

- Know what you want to say.
- Know your audience.
- Choose your moment.
- Choose a style.
- Make it look good.
- Involve your audience.
- Be a listener.
- Get back to people.

`references/communicate.md` has each item's procedure, the WISDOM audience acrostic and the e-mail rules.

## Output

Name the specific gap rather than the virtue: which of Tips 1–10 is being violated, and what it is
costing this project in concrete terms — the excuse that will not land, the boarded window nobody
boarded, the frog-boil in progress, the polished week nobody asked for, the stale skill, the proposal
that will fail on delivery rather than on merit. For bad news, output **options**, never a reason: each
option with what it buys, what it costs, and who must decide. Judge proposals against the user-agreed
quality bar, not taste. Read `references/craft-and-responsibility.md` when the responsibility or
excuses conversation needs scripting, and `references/communicate.md` when the message itself is the risk.

## References

- `references/craft-and-responsibility.md` — the five Pragmatic characteristics, taking responsibility, options-not-excuses, broken windows, stone soup, the boiled frog, good-enough software.
- `references/knowledge-portfolio.md` — portfolio rules, concrete learning goals, learning opportunities, critical thinking, the guru protocol.
- `references/communicate.md` — the eight-point communication procedure, the WISDOM acrostic worked example, the e-mail checklist.
