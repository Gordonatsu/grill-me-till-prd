---
name: refactoring-discipline
description: Decide when code qualifies for refactoring, execute it in small tested steps without doing more harm than good, defend the time it takes, and know where to stop — the discipline that keeps software entropy from winning. Reach for it when code no longer fits, when you spot duplication or a nonorthogonal design, when you are about to say "this works but I need another week", or when you are tempted to over-polish.
disable-model-invocation: true
---

# Refactoring Discipline

Change and decay in all around I see. As a program evolves it becomes necessary to rethink earlier decisions and rework portions of the code. This process is perfectly natural. Code needs to evolve; it is not a static thing.

Rewriting, reworking and re-architecting code is collectively known as **refactoring**. At its heart, refactoring is redesign — anything you or your team designed can be redesigned in light of new facts, deeper understandings and changing requirements.

Software is not construction, it is **gardening**: more organic than concrete. You plant according to an initial plan; some things thrive, others end up as compost. You move plantings to take advantage of light and shadow. Overgrown plants get split or pruned. You pull weeds, you fertilise, you constantly monitor the health of the garden and adjust as needed.

## 1. Don't live with broken windows

**Don't Live with Broken Windows** (Tip 4). Don't leave "broken windows" — bad designs, wrong decisions, or poor code — unrepaired. Fix each one as soon as it is discovered.

**If there is insufficient time to fix it properly, then board it up.** Perhaps you can comment out the offending code, or display a "Not Implemented" message, or substitute dummy data instead. Take some action to prevent further damage and to show that you're on top of the situation.

- One broken window is all it takes to start the decline. If you find yourself on a project with quite a few broken windows, it is all too easy to slip into "All the rest of this code is crap, I'll just follow suit."
- Neglect accelerates software rot faster than any other factor.
- The reverse holds too: on a project where the code is pristinely beautiful — cleanly written, well designed, elegant — you will take extra special care not to mess it up, even with a deadline raging. You do not want to be the first one to make a mess.
- "No one has time to clean up all the broken glass" is the road to the dumpster. Don't let entropy win.

## 2. Know when code qualifies

When you come across a stumbling block because the code doesn't quite fit any more, or you notice two things that should really be merged, or anything else at all strikes you as being "wrong" — don't hesitate to change it. There's no time like the present.

Four things that qualify code for refactoring:

| Trigger | What it means |
|---|---|
| **Duplication** | You have discovered a violation of the DRY principle. |
| **Nonorthogonal design** | You have discovered code or design that could be made more orthogonal. |
| **Outdated knowledge** | Things change, requirements drift, and your knowledge of the problem increases. Code needs to keep up. |
| **Performance** | You need to move functionality from one area of the system to another to improve performance. |

## 3. Refactor early, refactor often

**Refactor Early, Refactor Often** (Tip 47). Keep track of the things that need to be refactored. If you can't refactor something immediately, make sure that it gets placed on the schedule. Make sure that users of the affected code know that it is scheduled to be refactored and how this might affect them.

Refactoring — moving functionality around and updating earlier decisions — is really an exercise in **pain management**. Changing source code around is painful: it was almost working, and now it's really torn up. Many developers are reluctant to start ripping up code just because it isn't quite right.

**Manage the pain: if it hurts now, but is going to hurt even more later, you might as well get it over with.** Fix both the piece of code that isn't quite as it should be and everything that depends on it.

## 4. How to refactor without doing more harm than good

Refactoring is an activity that needs to be undertaken **slowly, deliberately, and carefully**. If you proceed to rip up vast quantities of code with wild abandon, you may find yourself in a worse position than when you started.

1. **Don't try to refactor and add functionality at the same time.**
2. **Make sure you have good tests before you begin refactoring.** Run the tests as often as possible. That way you will know quickly if your changes have broken anything.
3. **Take short, deliberate steps:** move a field from one class to another, fuse two similar methods into a superclass. Refactoring often involves making many localised changes that result in a larger-scale change. If you keep your steps small, and test after each step, you will avoid prolonged debugging.

**Make drastic changes break the build.** It can be helpful to ensure that drastic changes to a module — altering its interface or its functionality in an incompatible manner — break the build. Old clients of the code should fail to compile. You can then quickly find the old clients and make the necessary changes to bring them up to date.

**Use automatic refactoring.** A refactoring browser can semi-automatically perform common operations: splitting up a long routine into smaller ones, automatically propagating changes to method and variable names, drag and drop to assist in moving code. Use your IDE's rename, extract-method, move and change-signature refactorings rather than hand-editing — a mechanical rename done by hand is a rename with a typo in it.

## 5. Defend the time

You go to your boss or client and say, "This code works, but I need another week to refactor it."

**Time pressure is often used as an excuse for not refactoring. But this excuse just doesn't hold up: fail to refactor now, and there'll be a far greater time investment to fix the problem down the road — when there are more dependencies to reckon with. Will there be more time available then? Not in our experience.**

**The medical analogy to explain it.** Think of the code that needs refactoring as a "growth." Removing it requires invasive surgery. You can go in now and take it out while it is still small. Or you could wait while it grows and spreads — but removing it then will be both more expensive and more dangerous. Wait even longer, and you may lose the patient entirely.

## 6. Know when to stop

The counterweight. Refactoring is not a licence to polish forever.

**Make Quality a Requirements Issue** (Tip 7). The scope and quality of the system you produce should be specified as part of that system's requirements. Involve your users in the trade-off — ask them how good they want their software to be, not just what it should do.

- "Good enough" does not imply sloppy or poorly produced code. All systems must meet their users' requirements to be successful. Users get a say in deciding when what you have produced is good enough.
- Many users would rather use software with some rough edges today than wait a year for the multimedia version. Great software today is often preferable to perfect software tomorrow. Give users something to play with early; their feedback often leads to a better eventual solution.
- It is unprofessional to ignore users' requirements simply to add new features or polish the code just one more time. It is equally unprofessional to promise impossible time scales and cut basic engineering corners to meet a deadline.
- Some domains leave no choice: pacemakers, the space shuttle, a low-level library that will be widely disseminated. Requirements are more stringent and options more limited.

**Know when to stop.** Programming is like painting. You sketch an overall shape, paint the underlying environment, then fill in details, constantly stepping back with a critical eye. Every now and then you throw a canvas away and start again. But artists will tell you that all the hard work is ruined if you don't know when to stop. If you add layer upon layer, detail over detail, the painting becomes lost in the paint.

**Don't spoil a perfectly good program by overembellishment and over-refinement.** Move on, and let your code stand in its own right for a while. It may not be perfect. Don't worry: it could never be perfect.

## Refactoring checklist

Before you start:

- [ ] The trigger is one of the four: duplication, nonorthogonal design, outdated knowledge, or performance.
- [ ] Good tests exist for the code you are about to change. If not, write them first.
- [ ] The refactoring is separate from any functional change. One or the other, not both.
- [ ] You are not refactoring only because the code offends you; the scope and quality bar were agreed with the users.

During:

- [ ] Steps are small and localised; tests run after each one.
- [ ] Incompatible interface changes are allowed to break the build, so old clients surface immediately.
- [ ] Mechanical changes (rename, move, extract) go through the IDE, not hand edits.

After:

- [ ] The full regression suite passes.
- [ ] Everything that depended on the changed code has been updated.
- [ ] Anything you could not refactor now is on the schedule, and its users know.

If you could not refactor:

- [ ] The window is at least boarded up — a comment, a "Not Implemented" message, a fixture — so the rot does not spread.

## References

- `references/refactoring-practice.md` — when code qualifies, the refactoring procedure, automatic refactoring, and the real-world complications, with source citations.
- `references/entropy-and-quality.md` — software entropy, broken windows, good-enough software, and knowing when to stop, with source citations.
