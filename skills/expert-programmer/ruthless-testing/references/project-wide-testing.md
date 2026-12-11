# Project-Wide Testing: What, How, When

Most developers hate testing. They tend to test gently, subconsciously knowing where the code will break and avoiding the weak spots. Pragmatic Programmers are different. We are driven to find our bugs now, so we don't have to endure the shame of others finding our bugs later.

Finding bugs is somewhat like fishing with a net. Fine, small nets (unit tests) catch the minnows; big, coarse nets (integration tests) catch the killer sharks. Sometimes the fish manage to escape, so patch any holes you find, in hopes of catching more and more slippery defects swimming about in your project pool.

Three aspects of project-wide testing: **what to test**, **how to test**, and **when to test**.

## Test Early. Test Often. Test Automatically. (Tip 62)

Start testing as soon as you have code. Those tiny minnows have a nasty habit of becoming giant, man-eating sharks pretty fast, and catching a shark is quite a bit harder. But you do not want to have to do all that testing by hand.

- Many teams develop elaborate test plans. Sometimes they even use them. But teams that use **automated tests** have a much better chance of success.
- **Tests that run with every build are much more effective than test plans that sit on a shelf.**
- The earlier a bug is found, the cheaper it is to remedy. "Code a little, test a little" is the mantra: write test code at the same time as — or even before — the production code.
- A good project may well have **more test code than production code**. The time it takes to produce it is worth the effort; it ends up much cheaper in the long run, and you actually stand a chance of producing a product with close to zero defects.
- Knowing you have passed the test gives you a high degree of confidence that a piece of code is "done."

## Coding Ain't Done 'Til All the Tests Run (Tip 63)

Just because you have finished hacking out a piece of code doesn't mean you can go tell your boss or your client that it's done. It isn't. First of all, code is never really done. More importantly, you can't claim that it is usable by anyone until it passes all of the available tests.

## What to Test

The major types of software testing you need to perform:

1. Unit testing
2. Integration testing
3. Validation and verification
4. Resource exhaustion, errors, and recovery
5. Performance testing
6. Usability testing

This list is by no means complete, and specialised projects will require other types as well. But it is a good starting point.

### Unit testing

A unit test is code that exercises a module. Unit testing is the **foundation of all the other forms of testing**. If the parts don't work by themselves, they probably won't work well together. All of the modules you are using must pass their own unit tests before you can proceed.

Once all pertinent modules have passed their individual tests, you are ready for the next stage: testing how all the modules use and interact with each other throughout the system.

### Integration testing

Integration testing shows that the major subsystems that make up the project work and play well with each other.

With good contracts in place and well tested, any integration issues can be detected easily. Otherwise, integration becomes a fertile breeding ground for bugs. **It is often the single largest source of bugs in the system.**

Integration testing is really just an extension of unit testing — only now you are testing how entire subsystems honour their contracts.

### Validation and verification

As soon as you have an executable user interface or prototype, answer an all-important question: the users told you what they wanted, but **is it what they need?**

- Does it meet the functional requirements of the system? This, too, needs to be tested.
- **A bug-free system that answers the wrong question isn't very useful.**
- Be conscious of end-user access patterns and how they differ from developer test data.

### Resource exhaustion, errors, and recovery

Now that you have a pretty good idea the system behaves correctly under ideal conditions, discover how it behaves under real-world conditions. In the real world, your programs don't have limitless resources; **they run out of things.**

Limits your code may encounter:

- Memory
- Disk space
- CPU bandwidth
- Wall-clock time
- Disk bandwidth
- Network bandwidth
- Colour palette
- Video resolution

You might actually check for disk space or memory allocation failures — but how often do you test for the others? Will your application fit on a small screen with few colours? Will it run on a very large screen with deep colour without looking like a postage stamp? Will the batch job finish before the archive starts?

You can detect environmental limitations such as video specifications and adapt as appropriate. **Not all failures are recoverable.** If your code detects that memory has been exhausted, your options are limited: you may not have enough resources left to do anything except fail.

**When the system does fail, will it fail gracefully?** Will it try, as best it can, to save its state and prevent loss of work? Or will it crash in the user's face?

### Performance testing

Performance testing, stress testing, or testing under load may be an important aspect of the project.

- Does the software meet the performance requirements under real-world conditions — with the expected number of users, connections, or transactions per second?
- Is it scalable?
- For some applications you may need specialised testing hardware or software to simulate the load realistically.

### Usability testing

Usability testing is different from the types discussed so far. **It is performed with real users, under real environmental conditions.**

- Look at usability in terms of human factors. Were there any misunderstandings during requirements analysis that need to be addressed?
- Does the software fit the user like an extension of the hand? Not only do we want our own tools to fit our hands, we want the tools we create for users to fit their hands as well.
- As with validation and verification, perform usability testing **as early as you can**, while there is still time to make corrections.
- For larger projects, you may want to bring in human factors specialists.

**Failure to meet usability criteria is just as big a bug as dividing by zero.**

## How to Test

Including: regression testing, test data, exercising GUI systems, testing the tests, testing thoroughly.

### Design/methodology testing

Can you test the design of the code itself and the methodology used to build the software? After a fashion, yes — by analysing **metrics**, measurements of various aspects of the code. The simplest metric (and often the least interesting) is lines of code.

Other metrics:

- **McCabe Cyclomatic Complexity Metric** — measures complexity of decision structures
- **Inheritance fan-in** (number of base classes) and **fan-out** (number of derived modules using this one as a parent)
- **Response set** (see Decoupling and the Law of Demeter)
- **Class coupling ratios**

Some metrics are designed to give you a "passing grade"; others are useful only by comparison. Calculate these metrics for every module in the system and see how a particular module relates to its brethren; standard statistical techniques such as mean and standard deviation are usually used here.

**Test:** if a module's metrics are markedly different from all the rest, ask yourself whether that is appropriate. For some modules it may be okay to "blow the curve." For those without a good excuse, it can indicate problems.

### Regression testing

A regression test compares the output of the current test with previous (or known) values. It ensures that bugs you fixed today didn't break things that were working yesterday. This is an important safety net, and it cuts down on unpleasant surprises.

**All of the tests mentioned so far can be run as regression tests**, ensuring you have not lost any ground as you develop new code. Run regressions to verify performance, contracts, validity, and so on.

### Test data

Where do you get the data to run all these tests? There are only two kinds: **real-world data** and **synthetic data**. You need to use both, because their different natures expose different bugs.

**Real-world data** comes from some actual source — an existing system, a competitor's system, or a prototype of some sort. It represents typical user data. The big surprises come as you discover what *typical* means. This is most likely to reveal defects and misunderstandings in requirements analysis.

**Synthetic data** is artificially generated, perhaps under certain statistical constraints. You may need it for any of the following reasons:

- **You need a lot of data**, possibly more than any real-world sample could provide. You might use real-world data as a seed to generate a larger sample set, and tweak certain fields that need to be unique.
- **You need data to stress the boundary conditions.** This data may be completely synthetic: date fields containing a leap day, huge record sizes, or addresses with foreign postal codes.
- **You need data that exhibits certain statistical properties.** Want to see what happens if every third transaction fails? Remember the sort algorithm that slows to a crawl when handed presorted data? Present data in random or sorted order to expose this kind of weakness.

### Exercising GUI systems

Testing GUI-intensive systems often requires specialised testing tools. These may be based on a simple event capture/playback model, or may require specially written scripts to drive the GUI. Some systems combine elements of both.

Less sophisticated tools enforce a high degree of coupling between the version of software being tested and the test script itself: if you move a dialog box or make a button smaller, the test may not be able to find it, and may fail. Most modern GUI testing tools use a number of techniques to get around this and adjust to minor layout differences.

**You can't automate everything.** Some systems produce nondeterministic output by design — a graphics system simulating natural phenomena cannot be verified by grabbing a bitmap and comparing it with a previous run, because it is designed to be different every time. For such situations you may have no choice but to rely on manual interpretation of test results.

**Decoupled code enables modular testing.** One of the many advantages of writing decoupled code is more modular testing. For data-processing applications with a GUI front end, the design should be decoupled enough that you can test the application logic without having a GUI present. This is similar to testing subcomponents first. Once the application logic has been validated, it becomes easier to locate bugs that show up with the user interface in place — it is likely those bugs were created by the user-interface code.

### Testing the tests

Because we can't write perfect software, it follows that we can't write perfect test software either. **We need to test the tests.**

Think of your set of test suites as an elaborate security system, designed to sound the alarm when a bug shows up. How better to test a security system than to try to break in?

**Procedure:** after you have written a test to detect a particular bug, **cause the bug deliberately and make sure the test complains.** This ensures the test will catch the bug if it happens for real.

**Use Saboteurs to Test Your Testing (Tip 64).** If you are really serious about testing, appoint a project saboteur. The saboteur's role is to take a separate copy of the source tree, introduce bugs on purpose, and verify that the tests will catch them.

When writing tests, make sure that alarms sound when they should.

### Testing thoroughly

Once you are confident your tests are correct and are finding bugs you create, how do you know you have tested the code base thoroughly enough?

The short answer is "you don't," and you never will. Coverage analysis tools watch your code during testing and track which lines have been executed and which haven't. They give a general feel for how comprehensive your testing is, but **don't expect to see 100% coverage**.

**Even if you do hit every line of code, that's not the whole picture.** What is important is the number of **states** your program may have. States are not equivalent to lines of code:

```c
int test(int a, int b) {
   return a / (a + b);
}
```

In theory this three-line function has 1,000,000 logical states — two integers each 0–999 — of which 999,999 work correctly and one does not (when `a + b` equals zero). Simply knowing that you executed this line of code doesn't tell you that. You would need to identify all possible states of the program, which in general is a really hard problem.

**Test State Coverage, Not Code Coverage (Tip 65).**

Even with good code coverage, the data you use for testing still has a huge impact — and, more importantly, **the order in which you traverse code may have the largest impact of all.**

## When to Test

Many projects leave testing to the last minute — right where it will be cut against the sharp edge of a deadline. Start much sooner. **As soon as any production code exists, it needs to be tested.**

- Most testing should be done automatically. By "automatically" we mean that **the test results are interpreted automatically** as well.
- Test as frequently as you can, and **always before you check code into the source repository**.
- It usually isn't a problem to run regressions on all individual unit tests and integration tests as often as needed.
- Some tests may not be easy to run that frequently. Stress tests, for instance, may require special setup or equipment and some hand-holding. Run these less often — weekly or monthly, perhaps — but **on a regular, scheduled basis**. If it can't be done automatically, make sure it appears on the schedule, with all the necessary resources allocated to the task.

## Tightening the Net

The single most important concept in testing. It is an obvious one, and virtually every textbook says to do it this way. But for some reason, most projects still do not.

**If a bug slips through the net of existing tests, you need to add a new test to trap it next time.**

**Find Bugs Once (Tip 66).** Once a human tester finds a bug, it should be the last time a human tester finds that bug. The automated tests should be modified to check for that particular bug from then on, every time, with no exceptions, no matter how trivial, and no matter how much the developer complains and says, "Oh, that will never happen again."

Because it will happen again. And we just don't have the time to go chasing after bugs that the automated tests could have found for us. We have to spend our time writing new code — and new bugs.

## Challenges to run against your own project

- Can you automatically test your project? Many teams are forced to answer "no." Why? Is it too hard to define the acceptable results? Won't this make it hard to prove to the sponsors that the project is "done"?
- Is it too hard to test the application logic independent of the GUI? What does this say about the GUI? About coupling?

## Source

- Ruthless Testing — Ch8 §Ruthless Testing; Tip 62
- What to Test: Unit Testing, Integration Testing, Validation and Verification, Resource Exhaustion/Errors/Recovery, Performance Testing, Usability Testing — Ch8 §Ruthless Testing
- How to Test: Design/Methodology Testing, Regression Testing, Test Data, Exercising GUI Systems, Testing the Tests, Testing Thoroughly — Ch8 §Ruthless Testing; Tips 64, 65
- When to Test — Ch8 §Ruthless Testing
- Tightening the Net — Ch8 §Ruthless Testing; Tip 66
- Coding Ain't Done 'Til All the Tests Run — Ch8 §Ruthless Testing; Tip 63
