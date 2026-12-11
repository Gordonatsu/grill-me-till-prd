---
name: refactoring-discipline
description: Refactor in small tested steps and know when to stop. Use when code no longer fits, you spot duplication or a nonorthogonal design, or you are tempted to over-polish.
disable-model-invocation: true
---

# Refactoring Discipline

At its heart refactoring is **redesign** — anything you or your team designed can be
redesigned given new facts and changing requirements. Software is not construction, it
is gardening: you plant to a plan, some things thrive and some become compost,
overgrown plants get split, and you keep monitoring and adjusting. The discipline is
knowing which change earns its cost and when to put the trowel down.

## 1. Don't live with broken windows

**Tip 4.** Fix bad designs, wrong decisions and poor code as soon as you find them.
**No time to fix it properly? Board it up** — comment the code out, show "Not
Implemented", substitute a fixture. Do something that stops further damage and shows
you are on top of it.

One broken window starts the decline: enough glass on the floor and "all the rest of
this code is crap, I'll follow suit" becomes acceptable. Neglect accelerates rot faster
than anything else. The reverse also holds — in pristinely clean code you take extra
care not to be the first to make a mess, even under a deadline.

## 2. Know when code qualifies

**Tip 47 — refactor early, refactor often.** When code stops fitting, when two things
clearly want merging, when anything strikes you as "wrong" — change it. There is no
time like the present. Four triggers qualify:

| Trigger | Meaning |
|---|---|
| **Duplication** | A DRY violation |
| **Nonorthogonal design** | Coupling that could be loosened |
| **Outdated knowledge** | Requirements drifted; code has to keep up |
| **Performance** | Functionality must move to another part of the system |

Anything that cannot go now goes **on the schedule**, and the users of that code are
told it is coming and how it affects them.

## 3. Manage the pain, take small steps

Refactoring is pain management. Ripping up code that almost works hurts, and most
developers avoid it. **If it hurts now but will hurt more later, get it over with** —
fix the piece and everything depending on it. Fail to refactor now and the eventual
bill is larger, with more dependencies in the way; there is not more time later.

The analogy to use with a boss: the code is a growth, removing it is invasive surgery.
Cut it out while small, or pay more and risk more later — wait long enough and you lose
the patient.

Undertake it **slowly, deliberately, carefully** — vast rip-ups can leave you worse off:

1. **Never refactor and add functionality in the same pass.** One or the other.
2. **Good tests before you start**, run as often as possible, so breakage surfaces fast.
3. **Short, deliberate steps** — move one field, fuse two methods into a superclass.
   Localised changes plus a test after each avoids prolonged debugging.

**Make drastic changes break the build.** An incompatible interface or behaviour change
should fail to compile for old clients, so you find and update every one of them
immediately instead of discovering them in production.

**Use automatic refactoring.** IDE rename, extract-method, move and change-signature
beat hand editing: a mechanical rename done by hand is a rename with a typo in it.
Refactoring browsers also split long routines and propagate names for you.

## 4. Know when to stop

**Tip 7 — make quality a requirements issue.** Scope and quality belong *in* the
requirements, and users get the vote: ask how good, not just what it does. "Good
enough" never means sloppy — it means meeting users' requirements, and many would
rather have rough edges today than a multimedia version in a year. Giving users
something to play with early usually improves the eventual answer.

Both failures are unprofessional: ignoring requirements to polish one more time, and
promising impossible dates then cutting engineering corners. Some domains leave no
choice — pacemakers, the space shuttle, a widely disseminated low-level library.

Programming is like painting: sketch, block in, detail, stepping back critically, and
occasionally throwing a canvas away. **Add layer upon layer and the painting is lost in
the paint.** Move on and let the code stand; it may not be perfect, and it never could
be.

Read `references/entropy-and-quality.md` when the "is this worth fixing" argument needs
teeth, or `references/refactoring-practice.md` for procedure and real-world
complications when a specific refactor is overdue and contested.

## Checklist

**Before**
- [ ] The trigger is one of the four: duplication, nonorthogonal design, outdated knowledge, performance.
- [ ] Tests exist for what you are about to change; if not, write them first.
- [ ] Refactoring is separate from any functional change.
- [ ] You are not refactoring because the code offends you — the quality bar was agreed with users.

**During**
- [ ] Steps are small and localised; tests run after each.
- [ ] Incompatible interface changes are allowed to break the build.
- [ ] Rename, move and extract go through the IDE, not hand edits.

**After**
- [ ] Full regression suite passes.
- [ ] Every dependent caller is updated.
- [ ] Deferred refactors are scheduled and their users informed.

**If you could not refactor**
- [ ] The window is at least boarded up, so the rot does not spread.

## Output

State the **trigger** (one of the four) and the **scope** of the pass in one sentence
before touching anything — a refactor with no named trigger is polish. Then report:

- **Steps taken**, each paired with the test run that covered it.
- **What the build broke**, and whether every old client surfaced.
- **What you deferred**, on the schedule, with who was told.
- **Whether you are done**, judged against the agreed quality bar rather than your own taste.

## References

- `references/refactoring-practice.md` — when code qualifies, procedure, automatic refactoring, real-world complications, with source citations.
- `references/entropy-and-quality.md` — software entropy, broken windows, good-enough software, knowing when to stop, with source citations.
