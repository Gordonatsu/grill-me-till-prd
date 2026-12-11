---
name: ruthless-testing
description: Build testability into code from the start and run a project-wide test net that catches defects before users do — design to test, test against contract, cover the six kinds of testing, test your tests, and tighten the net on every escaped bug. Reach for it when starting a module, when writing or hardening a test suite, or when a bug has just escaped into production.
disable-model-invocation: true
---

# Ruthless Testing

Most developers hate testing. They tend to test gently, subconsciously knowing where the code will break and avoiding the weak spots. Pragmatic Programmers are different. We are driven to find our bugs now, so we don't have to endure the shame of others finding our bugs later.

Finding bugs is like fishing with a net. Fine, small nets (unit tests) catch the minnows; big, coarse nets (integration tests) catch the killer sharks. Fish sometimes escape, so patch every hole you find.

## 1. Design to test

**Design to Test** (Tip 48). When you design a module, or even a single routine, design both its contract and the code to test that contract. By designing code to pass a test and fulfil its contract, you will consider boundary conditions and other issues that would not occur to you otherwise. There is no better way to fix errors than by avoiding them in the first place. By building the tests before you implement the code, you get to try out the interface before you commit to it.

- Write the test first, or at the same time as the code. Not after.
- Build testability in from the very beginning, as hardware engineers do with Built-in Self Test (BIST) and Test Access Mechanisms (TAM). Chips are tested in the field, not just at the factory.
- Decouple application logic from the GUI so the logic can be tested without a UI present.

## 2. Test against contract, bottom up

Unit testing is testing against contract. It tells you two things: whether the code meets the contract, and whether the contract means what you think it means.

Derive test cases directly from the contract:

| Contract clause | Test |
|---|---|
| `require` | Feed a value that violates it and assert it is rejected. |
| Boundary of a `require` | Feed the exact boundary value and assert it is accepted. |
| `ensure` | Feed values across the valid range and assert the postcondition holds. |

Test subcomponents first, then the module that uses them. If module A uses a `LinkedList` and a `Sort`, test in order: `LinkedList`'s contract in full, `Sort`'s contract in full, then A's contract — which relies on the others but does not directly expose them. If the subcomponents pass and A fails, the fault is in A or in A's use of a subcomponent. That is how you avoid the time bomb: something that sits around unnoticed and blows up at an awkward moment later in the project.

**Keep unit tests where they can be found.** If it isn't easy to find, it won't be used. Embed the test in the module for small projects; move it into a subdirectory for larger ones. Accessible test code gives future developers two resources: examples of how to use all the functionality of your module, and a means to build regression tests to validate future changes.

## 3. Use a test harness

Do not hand-roll per-test scaffolding. A harness should provide:

- A standard way to specify setup and cleanup
- A method for selecting individual tests or all available tests
- A means of analysing output for expected (or unexpected) results
- A standardised form of failure reporting

Tests must be **composable** — a test can be composed of subtests of subcomponents to any depth, so you can test a selected part of the system or the whole system with the same tools. Use an existing xUnit-family framework before writing your own; the harness should also honour DRY (discover tests by convention rather than maintaining a list).

**Formalise ad hoc tests.** At the end of a debugging session, take the throwaway test you wrote and add it to the suite. If the code broke once, it is likely to break again.

## 4. Cover the six things to test

1. **Unit testing** — each module in isolation, against its contract. The foundation of everything else; all modules must pass their own unit tests before you proceed.
2. **Integration testing** — that the major subsystems work and play well with each other. Really just unit testing extended to how entire subsystems honour their contracts. Without good contracts and good tests, integration becomes a fertile breeding ground for bugs — often the single largest source of bugs in the system.
3. **Validation and verification** — does it meet the functional requirements? A bug-free system that answers the wrong question isn't very useful. Be conscious of end-user access patterns and how they differ from developer test data.
4. **Resource exhaustion, errors, and recovery** — memory, disk space, CPU bandwidth, wall-clock time, disk bandwidth, network bandwidth, colour palette, video resolution. Test the limits you do not normally check. Not all failures are recoverable; when memory is exhausted your options are limited. Ask: when the system fails, will it fail gracefully, save state, and prevent loss of work — or crash in the user's face?
5. **Performance testing** — stress testing, load testing. Does it meet the performance requirements under real-world conditions: expected users, connections, transactions per second? Is it scalable? Some applications need specialised hardware or software to simulate load realistically.
6. **Usability testing** — performed with real users, under real environmental conditions. Look at usability in terms of human factors; were there misunderstandings during requirements analysis? Does the software fit the user like an extension of the hand? Do it as early as you can, while there is still time to make corrections. For larger projects, bring in human factors specialists. **Failure to meet usability criteria is just as big a bug as dividing by zero.**

## 5. Test how, not just what

- **Regression testing** — compare current output with previous or known values, so bugs fixed today did not break what worked yesterday. Run every kind of test as a regression: performance, contracts, validity.
- **Test data** — use *both* real-world and synthetic data; their different natures expose different bugs. Real-world data reveals defects and misunderstandings in requirements analysis; the surprises come from discovering what "typical" really means. Use synthetic data when you need a lot of it, when you need to stress boundary conditions, or when you need specific statistical properties.
- **Exercising GUI systems** — capture/playback or scripted drivers. Beware tools that couple the test to the layout: move a dialog and the test falls. You cannot automate everything; nondeterministic output may require manual interpretation.
- **Testing the tests** — see step 6.
- **Design/methodology testing** — analyse metrics: McCabe cyclomatic complexity, inheritance fan-in and fan-out, response set, class coupling ratios. Some metrics give a passing grade; others are only useful by comparison against the rest of the codebase. A module whose metrics are markedly different from its brethren needs an excuse.

## 6. Test your tests

**Use Saboteurs to Test Your Testing** (Tip 64). Think of your test suites as an elaborate security system designed to sound the alarm when a bug shows up. How better to test a security system than to try to break in?

- After writing a test to detect a particular bug, **cause the bug deliberately and make sure the test complains**.
- Appoint a project saboteur: take a separate copy of the source tree, introduce bugs on purpose, verify the tests catch them.
- Make sure that alarms sound when they should.

## 7. Know how thorough is thorough enough

You don't, and you never will. Coverage analysis tools track which lines were executed and give a general feel for comprehensiveness — do not expect 100%.

**Test State Coverage, Not Code Coverage** (Tip 65). States are not equivalent to lines of code. A three-line function taking two integers in 0–999 has 1,000,000 logical states, 999,999 of which work and one that does not (when `a + b` equals zero). Executing the line tells you nothing about that. Beyond coverage, the data you use has a huge impact — and the *order* in which you traverse code may have the largest impact of all.

## 8. Test early, often, automatically

**Test Early. Test Often. Test Automatically.** (Tip 62). Start testing as soon as you have code. Those tiny minnows become giant, man-eating sharks pretty fast, and catching a shark is quite a bit harder. Tests that run with every build are much more effective than test plans that sit on a shelf. "Code a little, test a little."

**Coding Ain't Done 'Til All the Tests Run** (Tip 63). Finishing the hacking does not mean you can tell your boss or client it is done. It isn't. Code is never really done, and you cannot claim it is usable by anyone until it passes all of the available tests.

- "Automatically" means the **results are interpreted automatically** too.
- Run tests as frequently as you can, and always before checking code into the repository.
- Tests that cannot run frequently — stress tests needing special setup or equipment — still go on a regular, scheduled basis, with resources allocated.

## 9. Tighten the net

The single most important concept in testing, obvious and in virtually every textbook, and still not done by most projects:

**If a bug slips through the net of existing tests, add a new test to trap it next time.**

**Find Bugs Once** (Tip 66). Once a human tester finds a bug, it should be the last time a human tester finds that bug. The automated tests should be modified to check for that particular bug from then on, every time, with no exceptions, no matter how trivial, and no matter how much the developer complains that it will never happen again. Because it will happen again.

**Test Your Software, or Your Users Will** (Tip 49). All software you write will be tested — if not by you and your team, then by the eventual users. Testing is more cultural than technical; you can instil a testing culture in a project regardless of the language.

## Pre-ship checklist

- [ ] Every module has a contract, and tests derived from that contract.
- [ ] Subcomponents are tested before the modules that use them.
- [ ] Tests live where they can be found, and run from a single command.
- [ ] Setup, selection, result analysis and failure reporting are handled by a harness, not per test.
- [ ] All six kinds of testing have been considered, and each has an owner or a written reason it does not apply.
- [ ] Both real-world and synthetic data have been used; boundary conditions were stressed.
- [ ] The application logic has been tested with no GUI present.
- [ ] Every new test has been verified by deliberately introducing the bug it targets.
- [ ] The full suite runs automatically, results interpreted automatically, on every build.
- [ ] Every bug found by a human is now trapped by an automated test.
- [ ] Coverage is judged by states exercised and data used, not by lines hit.

## References

- `references/unit-testing-and-harnesses.md` — design to test, testing against contract, writing unit tests, harnesses, ad hoc tests, and building a test window, with source citations.
- `references/project-wide-testing.md` — what to test, how to test, when to test, and tightening the net, with source citations.
