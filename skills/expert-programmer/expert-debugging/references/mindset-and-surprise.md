# Psychology, Mindset and the Element of Surprise

## Psychology of debugging

Debugging itself is a sensitive, emotional subject for many developers. Instead of attacking it as a puzzle to be solved, you may encounter denial, finger pointing, lame excuses, or just plain apathy.

Embrace the fact that debugging is just problem solving, and attack it as such.

Having found someone else's bug, you can spend time and energy laying blame on the filthy culprit who created it. In some workplaces this is part of the culture, and may be cathartic. However, in the technical arena, you want to concentrate on fixing the problem, not the blame.

**Fix the Problem, Not the Blame** (Tip 24). It does not really matter whether the bug is your fault or someone else's. It is still your problem.

## A debugging mindset

Before you start debugging, it is important to adopt the right mindset. You need to turn off many of the defences you use each day to protect your ego, tune out any project pressures you may be under, and get yourself comfortable. Above all, remember the first rule of debugging:

**Don't Panic** (Tip 25).

It is easy to get into a panic, especially if you are facing a deadline, or have a nervous boss or client breathing down your neck while you are trying to find the cause of the bug. But it is very important to step back a pace, and actually think about what could be causing the symptoms that you believe indicate a bug.

If your first reaction on witnessing a bug or seeing a bug report is "that's impossible," you are plainly wrong. Don't waste a single neuron on the train of thought that begins "but that can't happen" because quite clearly it can, and has.

**Beware of myopia when debugging.** Resist the urge to fix just the symptoms you see: it is more likely that the actual fault may be several steps removed from what you are observing, and may involve a number of other related things. Always try to discover the root cause of a problem, not just this particular appearance of it.

## Where to start

1. **Make sure you are working on code that compiled cleanly — without warnings.** Set compiler warning levels as high as possible. It does not make sense to waste time trying to find a problem that the compiler could find for you.
2. **Gather all the relevant data.** Bug reporting is not an exact science. It is easy to be misled by coincidences, and you cannot afford to waste time debugging coincidences. You first need to be accurate in your observations.
3. **Watch the reporter.** Accuracy in bug reports is further diminished when they come through a third party — you may actually need to watch the user who reported the bug in action to get a sufficient level of detail.

The classic failure: testers report the application crashes every time they paint a stroke with a particular brush; the programmer argues there is nothing wrong because painting with it worked fine for him. Days of back-and-forth follow. Put in the same room, the tester paints a stroke from the upper right corner to the lower left corner and the application explodes. The programmer had only ever made test strokes from the lower left to the upper right.

Two lessons:

- You may need to interview the user who reported the bug in order to gather more data than you were initially given.
- Artificial tests (such as a single brush stroke from bottom to top) don't exercise enough of an application. You must brutally test both boundary conditions and realistic end-user usage patterns, and do it systematically.

## The element of surprise

When you find yourself surprised by a bug — perhaps even muttering "that's impossible" under your breath — you must re-evaluate truths you hold dear.

In that linked list routine, the one you knew was bulletproof and couldn't possibly be the cause of this bug: did you test all the boundary conditions? That other piece of code you have been using for years — it couldn't possibly still have a bug in it. Could it?

Of course it can.

The amount of surprise you feel when something goes wrong is directly proportional to the amount of trust and faith you have in the code being run. That is why, when faced with a "surprising" failure, you must realise that one or more of your assumptions is wrong. Don't gloss over a routine or piece of code involved in the bug because you "know" it works. Prove it. Prove it in this context, with this data, with these boundary conditions.

**Don't Assume It — Prove It** (Tip 27).

## The post-mortem questions

When you come across a surprise bug, beyond merely fixing it, you need to determine why this failure wasn't caught earlier.

- Consider whether you need to amend the unit or other tests so that they would have caught it.
- If the bug is the result of bad data that was propagated through a couple of levels before causing the explosion, see if better parameter checking in those routines would have isolated it earlier.
- While you are at it, are there any other places in the code that may be susceptible to this same bug? Now is the time to find and fix them.
- Make sure that whatever happened, you will know if it happens again.
- If it took a long time to fix this bug, ask yourself why. Is there anything you can do to make fixing this bug easier the next time around? Perhaps you could build in better testing hooks, or write a log file analyzer.
- Finally, if the bug is the result of someone's wrong assumption, discuss the problem with the whole team: if one person misunderstands, then it's possible many people do.

Do all this, and hopefully you won't be surprised next time.

## The debugging checklist

- Is the problem being reported a direct result of the underlying bug, or merely a symptom?
- Is the bug really in the compiler? Is it in the OS? Or is it in your code?
- If you explained this problem in detail to a coworker, what would you say?
- If the suspect code passes its unit tests, are the tests complete enough? What happens if you run the unit test with this data?
- Do the conditions that caused this bug exist anywhere else in the system?

## Source

- Psychology of Debugging — Ch3 §Debugging; Tip 24
- A Debugging Mindset — Ch3 §Debugging; Tip 25
- Where to Start — Ch3 §Debugging
- The Element of Surprise — Ch3 §Debugging; Tip 27
- Debugging Checklist — Ch3 §Debugging
- "select" Isn't Broken — Ch3 §Debugging; Tip 26
