# Refactoring Practice

## Gardening, not construction

The most common metaphor for software development is building construction. Using construction as the guiding metaphor implies these steps:

1. An architect draws up blueprints.
2. Contractors dig the foundation, build the superstructure, wire and plumb, and apply finishing touches.
3. The tenants move in and live happily ever after, calling building maintenance to fix any problems.

Software doesn't quite work that way. It is more like **gardening** — more organic than concrete.

You plant many things in a garden according to an initial plan and conditions. Some thrive, others are destined to end up as compost. You may move plantings relative to each other to take advantage of the interplay of light and shadow, wind and rain. Overgrown plants get split or pruned, and colours that clash may get moved to more aesthetically pleasing locations. You pull weeds, and you fertilise plantings that are in need of some extra help. You constantly monitor the health of the garden, and make adjustments — to the soil, the plants, the layout — as needed.

Business people are comfortable with the construction metaphor: it is more scientific than gardening, repeatable, with a rigid reporting hierarchy for management. But we aren't building skyscrapers — we aren't as constrained by the boundaries of physics and the real world.

Perhaps a certain routine has grown too large, or is trying to accomplish too much — it needs to be split into two. Things that don't work out as planned need to be weeded or pruned.

**Rewriting, reworking, and re-architecting code is collectively known as refactoring.**

## When should you refactor?

**Trigger:** you come across a stumbling block because the code doesn't quite fit any more, or you notice two things that should really be merged, or anything else at all strikes you as being "wrong."

Don't hesitate to change it. There's no time like the present.

Any number of things may cause code to qualify for refactoring:

### Duplication

You have discovered a violation of the DRY principle (The Evils of Duplication).

**Test:** does the same knowledge — a business rule, a validation, a magic constant, a format — appear in more than one place? Then one change will require N changes, and one of them will be missed.

### Nonorthogonal design

You have discovered some code or design that could be made more orthogonal (Orthogonality).

**Test:** does a change to one thing force a change to an unrelated thing? Then the design is not orthogonal.

### Outdated knowledge

Things change, requirements drift, and your knowledge of the problem increases. Code needs to keep up.

**Test:** is the code expressing a model of the domain you no longer believe? Then it is a lie the next reader will believe.

### Performance

You need to move functionality from one area of the system to another to improve performance.

## Refactoring as pain management

Refactoring your code — moving functionality around and updating earlier decisions — is really an exercise in **pain management**.

Changing source code around can be pretty painful: it was almost working, and now it's really torn up. Many developers are reluctant to start ripping up code just because it isn't quite right.

**The rule that resolves it:** manage the pain. If it hurts now, but is going to hurt even more later, you might as well get it over with.

**Scope rule:** next time you see a piece of code that isn't quite as it should be, fix both it and everything that depends on it.

## Refactor Early, Refactor Often (Tip 47)

Keep track of the things that need to be refactored.

- If you can't refactor something immediately, make sure that it gets placed on the schedule.
- Make sure that users of the affected code know that it is scheduled to be refactored and how this might affect them.

## Real-world complications

You go to your boss or client and say, "This code works, but I need another week to refactor it."

Time pressure is often used as an excuse for not refactoring. But this excuse just doesn't hold up:

- Fail to refactor now, and there'll be a far greater time investment to fix the problem down the road — when there are more dependencies to reckon with.
- **Will there be more time available then? Not in our experience.**

**The medical analogy.** Think of the code that needs refactoring as a "growth." Removing it requires invasive surgery. You can go in now and take it out while it is still small. Or you could wait while it grows and spreads — but removing it then will be both more expensive and more dangerous. Wait even longer, and you may lose the patient entirely.

## How do you refactor?

At its heart, refactoring is **redesign**. Anything that you or others on your team designed can be redesigned in light of new facts, deeper understandings, changing requirements, and so on.

But if you proceed to rip up vast quantities of code with wild abandon, you may find yourself in a worse position than when you started. Refactoring is an activity that needs to be undertaken **slowly, deliberately, and carefully**.

Martin Fowler's three rules for refactoring without doing more harm than good:

1. **Don't try to refactor and add functionality at the same time.**
2. **Make sure you have good tests before you begin refactoring.** Run the tests as often as possible. That way you will know quickly if your changes have broken anything.
3. **Take short, deliberate steps:** move a field from one class to another, fuse two similar methods into a superclass. Refactoring often involves making many localised changes that result in a larger-scale change. If you keep your steps small, and test after each step, you will avoid prolonged debugging.

Maintaining good regression tests is the key to refactoring with confidence.

**Let drastic changes break the build.** It can also be helpful to make sure that drastic changes to a module — such as altering its interface or its functionality in an incompatible manner — break the build. That is, old clients of this code should fail to compile. You can then quickly find the old clients and make the necessary changes to bring them up to date.

The modern form of this: change the signature, let the type checker or compiler enumerate every call site, fix them all in one pass. Never leave a deprecated shim in place "just in case" unless you have a migration deadline attached to it.

## Automatic refactoring

A refactoring browser can semi-automatically perform common refactoring operations for you: splitting up a long routine into smaller ones, automatically propagating changes to method and variable names, drag and drop to assist you in moving code, and so on.

**Use the tool, not your fingers.** Every mainstream IDE now ships one. Reach for it whenever the change is mechanical:

| Refactoring | Use when |
|---|---|
| Rename symbol | A name no longer says what the thing is. Propagates to every reference. |
| Extract function / method | A routine has grown too large or is trying to accomplish too much. |
| Move member | A field or method belongs in another class. |
| Change signature | An interface must change incompatibly — then let the build find the clients. |
| Extract superclass / interface | Two similar methods should be fused into a shared parent. |
| Inline | An indirection has stopped earning its keep. |

**Test:** if you are about to make the same textual edit in more than two places by hand, stop — that is what the refactoring browser is for.

## Source

- Refactoring — Ch6 §Refactoring
- When Should You Refactor? — Ch6 §Refactoring
- Real-World Complications — Ch6 §Refactoring; Tip 47
- How Do You Refactor? — Ch6 §Refactoring; Tip 47
- Automatic Refactoring — Ch6 §Refactoring
