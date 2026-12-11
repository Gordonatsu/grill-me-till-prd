---
name: ruthless-testing
description: Build testability in and catch defects before users do. Use when starting a module, hardening a test suite, or after a bug escapes to production.
disable-model-invocation: true
---

# Ruthless Testing

Most developers test gently, subconsciously avoiding the code they know will break. The
counter impulse is the whole point: find your bugs now rather than endure the shame of others
finding them later. Testing is like fishing with a net — fine small nets (unit tests) catch
minnows, big coarse nets (integration tests) catch killer sharks, and fish escape, so patch every
hole you find.

## 1. Design to test (Tip 48)

When you design a module or routine, design its contract *and* the code that tests that contract.
Building tests before the implementation makes you consider boundary conditions that would not
otherwise occur to you, lets you try the interface before committing to it, and is the cheapest fix
there is — there is no better way to repair an error than never creating it.

- Write the test first, or at the same time. Never after.
- Build testability in from the start, as hardware engineers do with Built-in Self Test and Test
  Access Mechanisms: chips get tested in the field, not only at the factory.
- Decouple application logic from the GUI so the logic is testable with no UI present.

## 2. Unit test against contract, bottom up

Unit testing is testing against contract, and it tells you two things: whether the code meets the
contract, and whether the contract means what you think it means.

| Contract clause | Test |
|---|---|
| `require` | Feed a violating value; assert rejection. |
| Boundary of a `require` | Feed the exact boundary; assert acceptance. |
| `ensure` | Sweep the valid range; assert the postcondition. |

Test subcomponents first, then the module using them: module A over a `LinkedList` and a `Sort`
means `LinkedList` in full, `Sort` in full, then A — whose contract relies on them without exposing
them. If the parts pass and A fails, the fault is A or A's *use* of a part. That is how you defuse
the time bomb that sits unnoticed until an awkward moment late in the project.

**Keep tests where they can be found** — if it isn't easy, it won't be used. Embed in the module for
small projects, move to a subdirectory for large ones. Accessible tests give the next developer both
a usage example for every feature and the raw material for regression tests.

## 3. Use a harness, not hand-rolled scaffolding

A harness supplies: standard setup and cleanup, selection of individual or all tests, analysis of
output for expected or unexpected results, and a standardised failure report. Tests must be
**composable** to any depth, so the same tooling covers one subcomponent or the whole system. Use an
existing xUnit-family framework before writing your own, and make it honour DRY — discover tests by
convention rather than maintaining a list. At the end of a debugging session, promote the throwaway
test into the suite: if the code broke once, it will break again.

## 4. The six things to test

| Kind | Question it answers | Trap |
|---|---|---|
| **Unit** | Does each module honour its contract in isolation? | Proceeding before every module passes its own |
| **Integration** | Do the major subsystems play well together? | Weak contracts turn this into the largest single source of bugs |
| **Validation / verification** | Does it meet the functional requirements? | A bug-free system answering the wrong question |
| **Resource exhaustion and recovery** | Memory, disk, CPU, wall-clock, bandwidth, palette, resolution | Failing in the user's face instead of saving state |
| **Performance** | Expected users, connections, transactions — and scalability | Never checking the limits you assume you will not hit |
| **Usability** | Real users, real environment, real misunderstandings | Treating it as cosmetic; failure to meet usability criteria is as much a bug as dividing by zero |

Not every failure is recoverable — with memory exhausted your options are few. For larger projects
bring in human factors specialists, and run usability tests as early as corrections are still possible.

## 5. Test how, not just what

- **Regression** — compare against previous or known values so today's fix does not unfix yesterday.
  Run every kind of test as a regression: performance, contracts, validity.
- **Data** — use both real-world and synthetic; their different natures expose different bugs. Real
  data reveals defects and misunderstandings in the requirements, and the surprise is discovering what
  "typical" actually means. Synthetic when you need volume, boundary stress, or specific statistical
  properties.
- **GUI** — capture/playback or scripted drivers, but beware tools that couple the test to the layout:
  move a dialog and the test falls. Nondeterministic output may still need a human.
- **Design metrics** — McCabe cyclomatic complexity, inheritance fan-in/fan-out, response set, class
  coupling. Some give a pass mark; others only mean something relative to the codebase. A module whose
  metrics differ markedly from its brethren needs an excuse.

## 6. Test your tests (Tip 64)

Treat the suite as a security system and try to break in. After writing a test for a specific bug,
**cause that bug deliberately and confirm the test complains**. Appoint a project saboteur: separate
copy of the tree, bugs introduced on purpose, verify the alarms sound.

## 7. State coverage, not code coverage (Tip 65)

You will never know how thorough is thorough enough. Coverage tools tell you which lines ran and give
a general feel — do not expect 100%. States are not lines: a three-line function over two integers in
0–999 has 1,000,000 logical states, 999,999 of which work, and running the line tells you nothing about
the one that does not. The data you choose matters, and the **order** you traverse code can matter most.

## 8. Early, often, automatic (Tips 62–63)

Start as soon as you have code; minnows become sharks fast, and sharks are harder to catch. Tests
running with every build beat a test plan on a shelf — code a little, test a little. "Automatically"
means the **results** are interpreted automatically too. Run as often as possible and always before
check-in; tests that cannot run frequently (stress rigs needing setup) still go on a scheduled basis
with resources allocated. And **coding ain't done 'til all the tests run** (Tip 63): finishing the
hacking does not entitle you to tell the boss it is done, because code is never really done and cannot
be claimed usable until it passes every available test.

## 9. Tighten the net (Tips 49, 66)

**Find bugs once** (Tip 66): once a human finds a bug it should be the last time a human finds it. Add
a test — every time, no exceptions, no matter how trivial, no matter how loudly someone insists it
could never recur, because it will. **Test your software, or your users will** (Tip 49): all software
gets tested; the only question is by whom, and at what cost. Culture matters more than language here,
and culture can be instilled in any project.

## Checklist

- [ ] Contracts exist, with tests derived from `require`, its boundaries, and `ensure`.
- [ ] Subcomponents tested before the modules that use them; tests live where they can be found.
- [ ] Harness handles setup, selection, analysis and reporting — not per-test scaffolding.
- [ ] All six kinds of testing considered, each with an owner or a written reason it does not apply.
- [ ] Both real and synthetic data used; boundary conditions stressed; logic tested with no GUI.
- [ ] Every new test verified by deliberately reintroducing the bug it targets.
- [ ] Full suite runs on every build with results interpreted automatically.
- [ ] Every human-found bug is now trapped by an automated test.

## Output

Report: **contract gaps** (which clause has no test), **order violations** (module tested before its
parts), **harness gaps** (anything requiring a human to read output), **unowned test kinds**, and
**escaped bugs with no new test**. For each, name the file and the missing test. Verdict is one of
**trapping**, **partial** or **decorative** — a suite that passes while a known bug is live is
decorative. Name the riskiest untested path rather than recommending more coverage generically. Read
`references/unit-testing-and-harnesses.md` when building the harness or a test window, and
`references/project-wide-testing.md` for the full six kinds, metric definitions, and the saboteur
programme.

## References

- `references/unit-testing-and-harnesses.md` — Tips 48–49: design to test, contract-driven unit tests, writing them, harnesses, ad hoc promotion, test windows.
- `references/project-wide-testing.md` — Tips 62–66: what to test, how (data, GUI, metrics), when, state coverage, saboteurs, tightening the net.
