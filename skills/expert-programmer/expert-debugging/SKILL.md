---
name: expert-debugging
description: Find the root cause of a defect and harden the system against it — reproduce it, visualise and trace the data, eliminate suspects, prove your assumptions, then close the gap that let it through. Reach for it when you have a failing test, a bug report, or a "that can't happen" moment.
disable-model-invocation: true
---

# Pragmatic Debugging

Debugging is problem solving. Attack it as a puzzle to be solved, not as a threat to your ego.

**Fix the problem, not the blame.** (Tip 24) It does not matter whether the bug is your fault or someone else's. It is still your problem.

## 1. Set the mindset before you look

- **Don't panic.** (Tip 25) Step back a pace and actually think about what could cause the symptoms you believe indicate a bug. A deadline, a nervous boss or a client breathing down your neck all make this harder — do it anyway.
- **Kill the "but that can't happen" train of thought.** It plainly can happen, and has. Do not spend a single neuron on it.
- **Beware myopia.** Resist the urge to fix just the symptom you can see. The actual fault is usually several steps removed from what you are observing and involves a number of related things. Always try to discover the root cause.
- **Work on code that compiled cleanly, without warnings.** Set warning levels as high as possible. It does not make sense to hunt a problem the compiler could find for you.
- **Be accurate in your observations.** Bug reporting is not an exact science; it is easy to be misled by coincidences, and you cannot afford to debug a coincidence.

## 2. Get the data straight

- **Interview the reporter and watch them reproduce it.** Accuracy drops when a report comes through a third party. Get the user in front of you and let them drive.
- **Do not trust your own artificial test.** Your single happy-path run proves nothing. You must brutally test both boundary conditions and realistic end-user usage patterns, and do it systematically.

## 3. Reproduce it with a single command

The best way to start fixing a bug is to make it reproducible — if you cannot reproduce it, you will never know whether it is fixed.

Do not settle for "reproducible by following 15 steps". Drive the bug down to **one command**: a failing test, a script, a fixture. Forcing yourself to isolate the circumstances often hands you the fix.

## 4. Find out what the program thinks is going on

| Symptom | Technique |
|---|---|
| You do not know what the code is operating on | **Visualise your data** — print `name = value`, or use a debugger that draws the structure and its interrelationships. Draw it by hand or with an external plotting tool if the debugger cannot. |
| State matters over *time*, not just now — concurrency, real-time, event-driven systems, or a call chain that started long ago | **Tracing** — emit diagnostic messages in a regular, consistent format you can parse automatically. Add traces as you descend the call tree to drill down. To find a resource leak, trace every open and every close, then process the log. |
| A variable holds nonsense — you expected a small integer and got `0x6e69614d` | **Check its neighbourhood.** Dump the surrounding memory as characters before you roll up your sleeves. It usually names the culprit. |
| You are stuck and cannot see it | **Rubber ducking** — explain the problem step by step to someone (or something) who looks over your shoulder and nods. They need not say a word. Verbalising the assumptions you take for granted is what surfaces the bug. |
| You have no obvious place to start | **Binary search** — check whether the symptoms are present at two far-apart spots in the code, then look in the middle. Present means the bug lies between the start and the middle; absent means it lies after. Repeat until the spot is small enough. |

## 5. Eliminate before you accuse

The code you are debugging is a mixture of your own, your team's, third-party products (database, connectivity, graphics libraries, communications, algorithms) and the platform (OS, system libraries, compiler).

The OS, compiler or a third-party product *can* be broken — but that is not your first thought. Assume the application code is calling the library incorrectly rather than assuming the library itself is broken. Even when the fault really is third-party, you still have to eliminate your own code before submitting the bug report.

**"select" Isn't Broken.** (Tip 26) If you see hoof prints, think horses — not zebras. The OS is probably not broken. And the database is probably just fine.

**If you "changed only one thing" and the system stopped working, that one thing is responsible** — directly or indirectly, however far-fetched it seems. Sometimes the change is outside your control: a new OS, compiler, database or library version can wreak havoc with previously correct code, and a bug you had worked around may get fixed, breaking the workaround. Retest under the new conditions, and keep a close eye on the schedule when considering an upgrade.

## 6. When you are surprised, prove it

**Don't Assume It — Prove It.** (Tip 27)

The amount of surprise you feel when something goes wrong is directly proportional to the amount of trust and faith you have in the code being run. When faced with a "surprising" failure, one or more of your assumptions is wrong.

- Do not gloss over a routine involved in the bug because you "know" it works. **Prove it — in this context, with this data, with these boundary conditions.**
- Re-evaluate truths you hold dear. That linked-list routine you knew was bulletproof — did you test all the boundary conditions? That library you have used for years — could it still have a bug?

## 7. Close the loop — why was this not caught earlier?

Beyond fixing the bug, determine why this failure was not caught earlier:

- Consider whether you need to amend the unit or other tests so they would have caught it. Amend them.
- If bad data propagated through a couple of levels before causing the explosion, would better parameter checking in those routines have isolated it earlier? Add it.
- Are there other places in the code susceptible to this same bug? Find and fix them now.
- Make sure that whatever happened, you will know if it happens again.
- If it took a long time to fix, ask yourself why. Build in better testing hooks, or write a log-file analyser.
- If the bug is the result of someone's wrong assumption, discuss the problem with the whole team. If one person misunderstands, it is possible many do.

## Debugging checklist

Run this before you declare the bug fixed:

- Is the problem being reported a direct result of the underlying bug, or merely a symptom?
- Is the bug really in the compiler? Is it in the OS? Or is it in your code?
- If you explained this problem in detail to a coworker, what would you say?
- If the suspect code passes its unit tests, are the tests complete enough? What happens if you run the unit test with this data?
- Do the conditions that caused this bug exist anywhere else in the system?

## References

- `references/strategies.md` — the debugging strategies in depth: triggers, procedure, and what each one costs.
- `references/mindset-and-surprise.md` — psychology of debugging, where to start, the element of surprise, and the post-mortem questions, with source citations.
