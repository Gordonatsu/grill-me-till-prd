---
name: expert-debugging
description: Find the root cause and close the gap that let it through. Use when you have a failing test, a bug report, or a "that can't happen" moment.
disable-model-invocation: true
---

# Pragmatic Debugging

Debugging is problem solving: attack it as a puzzle, not a threat to your ego. **Tip 24 — fix the
problem, not the blame.** Whose fault it is does not matter; it is still your problem.

## 1. Set the mindset before you look

- **Tip 25 — don't panic.** Step back and actually think about what could cause the symptoms. A
  deadline, a nervous boss or a client at your shoulder makes it harder; do it anyway.
- Kill the "but that can't happen" thought. It plainly can, and did. Spend no neuron on it.
- **Beware myopia.** Fixing only the visible symptom is the default failure: the real fault is usually
  several steps removed and involves several related things. Always chase the root cause.
- Debug code that **compiled cleanly with warnings enabled as high as possible** — it makes no sense to
  hunt something the compiler would hand you.
- Be accurate in your observations. Coincidences mislead, and you cannot afford to debug one.

## 2. Get the data straight

Interview the reporter and **watch them reproduce it** — accuracy decays through a third party, so get
the user in front of you and let them drive. Then distrust your own artificial test: one happy-path run
proves nothing. Brutally test boundary conditions *and* realistic end-user usage patterns, systematically.

## 3. Reproduce it with a single command

Unreproducible bugs cannot be confirmed fixed. Do not settle for "reproducible in 15 steps" — drive it
down to **one command**: a failing test, a script, a fixture. Forcing the isolation is often the fix.

## 4. Find out what the program thinks is happening

| Symptom | Technique |
|---|---|
| You don't know what the code is operating on | **Visualise your data** — print `name = value`, or use a debugger that draws the structure and its interrelationships. Draw it by hand or in a plotting tool if the debugger can't. |
| State matters over *time* — concurrency, real-time, event-driven, or a call chain that started long ago | **Tracing** — emit diagnostics in a regular, parseable format; add traces as you descend the call tree. For a resource leak, trace every open and every close, then process the log. |
| A variable holds nonsense — you expected a small int, got `0x6e69614d` | **Check its neighbourhood** — dump surrounding memory as characters first. It usually names the culprit. |
| You are stuck and blind | **Rubber ducking** — explain it step by step to someone who only nods. Verbalising the assumptions you take for granted is what surfaces the bug. |
| No obvious place to start | **Binary search** — test for the symptom at two far-apart points, then the middle; present means between start and middle, absent means after. Repeat until the region is small. |

## 5. Eliminate before you accuse

The code in front of you mixes your own, your team's, third-party products (database, connectivity,
graphics, communications, algorithms) and the platform (OS, system libraries, compiler). Any of them
*can* be broken — that is not your first thought. **Tip 26 — "select" isn't broken:** see hoof prints,
think horses, not zebras. Assume the application calls the library incorrectly; even when the fault
really is third-party, you must eliminate your own code before filing the report.

If you "changed only one thing" and it broke, **that thing is responsible**, directly or indirectly,
however far-fetched. Sometimes the change is not yours: a new OS, compiler, database or library version
wreaks havoc on previously correct code, or a bug you worked around gets fixed and breaks the workaround.
Retest under the new conditions and watch the schedule before any upgrade.

## 6. When you are surprised, prove it

**Tip 27 — don't assume it, prove it.** Your surprise is proportional to your trust in the code running,
so a surprising failure means an assumption of yours is wrong. Do not gloss over a routine because you
"know" it works — prove it *in this context, with this data, at these boundaries*. Re-evaluate the truths
you hold dear: that bulletproof linked-list routine, did you test all its boundaries? That library you
have trusted for years, could it still have a bug?

Read `references/mindset-and-surprise.md` when the bug is resisting every hypothesis and the psychology,
not the technique, is the blocker.

## 7. Close the loop

Fixing the bug is half the job; determine why it was not caught earlier.

- Amend the unit or other tests so they would have caught it — then amend them.
- If bad data travelled a couple of levels before exploding, add parameter checking there so it isolates earlier.
- Find every other place susceptible to the same bug and fix them now.
- Ensure you will *know* if it happens again.
- If it took a long time, ask why: better testing hooks, or a log-file analyser.
- If it came from someone's wrong assumption, discuss it with the whole team — if one person
  misunderstands, many probably do.

## Checklist

Before declaring it fixed: is the reported problem the bug or a symptom? Is it really the compiler, the
OS, or your code? Could you explain it to a coworker in one paragraph? If the suspect code passes its
unit tests, are the tests complete — what happens running them with *this* data? Do the triggering
conditions exist anywhere else in the system?

## Output

State the **root cause** as a mechanism, not a location — "the length was recomputed after the buffer
was truncated", not "line 88 was wrong". Then: the **one-command reproduction**, the **assumption that
was wrong** (Tip 27), the **escape route** (which test should have caught it and what you changed so the
next one does), and the **blast radius** (other sites with the same conditions). If you cannot name the
mechanism, you have a workaround, not a fix — say so explicitly rather than reporting closure.

## References

- `references/strategies.md` — the debugging strategies in depth: triggers, procedure, and what each costs.
- `references/mindset-and-surprise.md` — psychology of debugging, where to start, the element of surprise, post-mortem questions.
