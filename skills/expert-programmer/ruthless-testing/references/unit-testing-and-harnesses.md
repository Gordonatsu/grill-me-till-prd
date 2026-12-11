# Unit Testing, Harnesses and the Test Window

## Build testability in from the beginning

The Software IC metaphor — components combined like integrated circuit chips — only works if the components you are using are known to be reliable.

Chips are designed to be tested: not just at the factory, not just when installed, but also in the field when deployed. Complex chips may have a full **Built-in Self Test (BIST)** feature that runs base-level diagnostics internally, or a **Test Access Mechanism (TAM)** that provides a test harness allowing the external environment to supply stimuli and collect responses.

Do the same in software. Build testability in from the very beginning, and test each piece thoroughly before wiring pieces together.

## Unit testing

Chip-level testing for hardware is roughly equivalent to unit testing in software: testing done on each module, in isolation, to verify its behaviour. You get a better feeling for how a module will react in the big wide world once you have tested it thoroughly under controlled, even contrived, conditions.

A software unit test is code that exercises a module. Typically it establishes some kind of artificial environment, then invokes routines in the module being tested. It then checks the results returned, either against known values or against the results from previous runs of the same test (regression testing).

Later, when the "software ICs" are assembled into a complete system, you have confidence the individual parts work as expected, and you can reuse the same unit test facilities to test the system as a whole.

**The failure mode to avoid:** programmers typically throw a few random bits of data at the code and call it tested. Do better — use the ideas behind design by contract.

## Testing against contract

Unit testing is testing against contract. Writing test cases that ensure a given unit honours its contract tells you two things:

1. Whether the code meets the contract.
2. Whether the contract means what you think it means.

Test that the module delivers the functionality it promises, over a wide range of test cases and boundary conditions.

**Worked example — a square root routine.** Contract:

```
require:
   argument >= 0;
ensure:
   ((result * result) - argument).abs <= epsilon*argument;
```

The contract tells you what to test:

- Pass in a negative argument and ensure that it is rejected.
- Pass in an argument of zero to ensure that it is accepted (the boundary value).
- Pass in values between zero and the maximum expressible argument and verify that the difference between the square of the result and the original argument is less than some small fraction of the argument.

Assuming the routine does its own pre- and postcondition checking, a basic test driver follows directly:

```python
def test_value(num, expected, my_sqrt, epsilon=1e-9):
    try:
        result = my_sqrt(num)
    except PreconditionError:
        assert num < 0.0, f"unexpected rejection of {num}"
        return
    assert abs(expected - result) < epsilon * expected

test_value(-4.0, 0.0, my_sqrt)
test_value( 0.0, 0.0, my_sqrt)
test_value( 2.0, 1.4142135624, my_sqrt)
test_value(64.0, 8.0, my_sqrt)
test_value(1.0e7, 3162.2776602, my_sqrt)
```

## Test subcomponents first

Suppose module A uses a `LinkedList` and a `Sort`. In order, test:

1. `LinkedList`'s contract, in full.
2. `Sort`'s contract, in full.
3. A's contract — which relies on the other contracts but does not directly expose them.

This style requires you to test subcomponents of a module first; once verified, the module itself can be tested.

**The payoff.** If `LinkedList` and `Sort` pass but A fails, you can be pretty sure the problem is in A, or in A's use of one of those subcomponents. This is a great way to reduce debugging effort: you concentrate quickly on the likely source within module A and do not waste time re-examining its subcomponents.

**Why go to all this trouble?** Above all, to avoid creating a "time bomb" — something that sits around unnoticed and blows up at an awkward moment later in the project. Emphasising testing against contract avoids as many of those downstream disasters as possible.

## Design to Test (Tip 48)

When you design a module, or even a single routine, design both its contract and the code to test that contract.

- By designing code to pass a test and fulfil its contract, you will consider boundary conditions and other issues that would not occur to you otherwise.
- There is no better way to fix errors than by avoiding them in the first place.
- By building the tests before you implement the code, you get to try out the interface before you commit to it.

## Writing unit tests

Unit tests for a module should not be shoved in some far-away corner of the source tree. They need to be conveniently located.

- **Small projects:** embed the unit test for a module in the module itself.
- **Larger projects:** move each test into a subdirectory.

Either way: **if it isn't easy to find, it won't be used.**

Readily accessible test code gives developers who may use your code two invaluable resources:

1. Examples of how to use all the functionality of your module.
2. A means to build regression tests to validate any future changes to the code.

**Shipping the tests.** It is convenient, but not always practical, for each class or module to contain its own unit test. Where it is, the code you ship still contains the tests, which can be used to diagnose problems in the field. In compiled languages, gate the test entry point behind a build flag so it is ignored when the application itself runs.

**The unit test must be runnable from outside.** A unit test that only runs a fixed set of cases is half a harness. Let it accept data from the command line or a fixture file so a script can drive a much more complete set of tests.

**Handling tests whose correct response is to exit or abort.** If the correct behaviour under test is to terminate the process, you need to be able to select which test to run — for example by specifying an argument on the command line — and to pass in parameters for different starting conditions.

Providing unit tests is not enough. You must run them, and run them often.

## Using test harnesses

Because you write a lot of test code and do a lot of testing, develop a **standard testing harness** for the project. A trivial per-module entry point is not enough; you need more functionality.

A test harness handles common operations such as logging status, analysing output for expected results, and selecting and running the tests. Harnesses may be GUI driven, written in the same target language as the rest of the project, or a combination of build files and scripts.

**Capabilities every harness must include:**

- A standard way to specify setup and cleanup
- A method for selecting individual tests or all available tests
- A means of analysing output for expected (or unexpected) results
- A standardised form of failure reporting

**Composability.** Tests should be composable: a test can be composed of subtests of subcomponents to any depth. That lets you test selected parts of the system or the entire system just as easily, using the same tools.

**In object-oriented languages,** create a base class providing these common operations and have individual tests subclass it. You can use a standard naming convention plus reflection to build the list of tests dynamically — a nice way of honouring DRY, since you do not have to maintain a list of available tests.

**Before writing your own,** investigate the xUnit family. The hard work is already done.

## Ad hoc testing

During debugging you will create particular tests on the fly — as simple as a print statement, or a piece of code entered interactively in a debugger or IDE.

**At the end of the debugging session, formalise the ad hoc test.** If the code broke once, it is likely to break again. Do not just throw away the test you created; add it to the existing unit test.

## Build a test window

Even the best sets of tests are unlikely to find all the bugs. There is something about the damp, warm conditions of a production environment that brings them out of the woodwork.

You will often need to test a piece of software once it has been deployed, with real-world data flowing through its veins. Unlike a circuit board or chip, software has no test pins — but you can provide views into the internal state of a module without using a debugger, which may be inconvenient or impossible in a production application.

**Log files containing trace messages.** One such mechanism. Log messages should be in a regular, consistent format; you may want to parse them automatically to deduce processing time or logic paths the program took. Poorly or inconsistently formatted diagnostics are just so much "spew" — difficult to read and impractical to parse.

**A hot-key sequence.** When a particular combination of keys is pressed, a diagnostic control window pops up with status messages and so on. Not something you would normally reveal to end users, but very handy for the help desk.

**A built-in Web server.** For larger, more complex server code, a nifty technique for providing a view into its operation is to include an embedded HTTP server. Anyone can point a browser at the application's HTTP port — usually on a nonstandard number — and see internal status, log entries, and possibly even a debug control panel. This is not difficult to implement; freely available embeddable HTTP servers exist for most modern languages.

The modern equivalents are the same idea with better packaging: a health and metrics endpoint, a feature-flagged admin diagnostics route, an `/actuator`-style introspection surface. The principle is unchanged — production must be observable without a debugger attached.

## Source

- Code That's Easy to Test, Unit Testing, Testing Against Contract — Ch6 §Code That's Easy to Test; Tip 48
- Design to Test — Ch6 §Code That's Easy to Test; Tip 48
- Writing Unit Tests — Ch6 §Code That's Easy to Test
- Using Test Harnesses — Ch6 §Code That's Easy to Test
- Ad Hoc Testing — Ch6 §Code That's Easy to Test
- Build a Test Window — Ch6 §Code That's Easy to Test
- A Culture of Testing — Ch6 §Code That's Easy to Test; Tip 49
