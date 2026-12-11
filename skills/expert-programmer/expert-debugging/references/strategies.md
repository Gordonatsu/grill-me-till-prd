# Debugging Strategies

Once you think you know what is going on, it is time to find out what the program thinks is going on.

## Bug reproduction

**Trigger:** you have a defect you can only reach by walking through a sequence of steps.

**Procedure**

1. Reproduce the failure at all. If you cannot reproduce it, you will never know whether it is fixed.
2. Compress the reproduction until it is a **single command**. A bug you have to reach in 15 steps is far harder to fix than one you can reach in one.
3. Isolating the circumstances that display the bug frequently produces the insight that fixes it.
4. Turn the reproduction into a permanent automated test before you move on.

**Modern equivalent of "one command":** a failing unit test, a fixture file plus a runner, a one-line `curl` against a local server, a seeded property test. If the reproduction needs a human clicking, it is not yet a reproduction.

## Visualise your data

**Trigger:** you do not know what the code is operating on, or the shape of the data is the thing you cannot picture.

**Procedure**

1. Start with the plain `variable name = data value` approach — printed text, or fields in a GUI dialog or list.
2. If that is not enough, use a debugger that visualises your data *and all of the interrelationships that exist*. As you single-step, a structural diagram is often worth much more than a thousand words: the bug you have been hunting suddenly jumps out at you.
3. If your debugger has limited visualisation support, do it yourself — on paper, or with an external plotting program.

**Test:** can you draw the data structure the code is walking, including the pointers between nodes? If not, you do not yet understand the failure.

## Tracing

**Trigger:** state matters over time, not just now. Debuggers focus on the state of the program *now*; a stack trace tells you how you got here directly, not what you were doing before this call chain — especially in event-based systems.

Tracing is invaluable wherever time itself is a factor: concurrent processes, real-time systems, event-based applications.

**Procedure**

1. Emit diagnostic messages — "got here", "value of x = 2" — to the screen or a file.
2. Use tracing statements to **drill down**: add traces as you descend the call tree.
3. Keep trace messages in a **regular, consistent format** so you can parse them automatically. Poorly or inconsistently formatted diagnostics are just spew.
4. For a resource leak such as unbalanced open/close, trace each open and each close into a log, then process the log to find the open with no matching close.

**Why it beats a debugger here:** it captures the history, not the present. A profiler's call counts or a structured log can be replayed and analysed; a breakpoint cannot.

## Corrupt variables? Check their neighbourhood

**Trigger:** a variable holds something you did not expect — you expected a small integer and got `0x6e69614d`.

**Procedure**

1. Do not start serious debugging yet. Dump the memory around the corrupted variable first.
2. Read the surrounding bytes as characters.
3. Often the neighbourhood is text that names the writer.

```
20333231 6e69614d 2c745320 746f4f0a
  1 2 3 M a i n S t , \n N o t

2c6e776f 2058580a 31323433 00000a33
  o w n , \n X X 3 4 2 1 3\n\0\0
```

Someone sprayed a street address over the counter. Now you know where to look.

## Rubber ducking

**Trigger:** you are stuck; you have looked at the same code repeatedly and nothing moves.

**Procedure**

1. Explain the problem, step by step, to someone else — or to a rubber duck on your desk. The listener looks over your shoulder at the screen and nods constantly. They do not need to say a word.
2. As you explain, state explicitly the things you take for granted when reading the code yourself.
3. The act of verbalising those assumptions is what makes the problem leap off the screen and announce itself.

**Test:** did you have to say "…and obviously X" at any point? Every "obviously" is an unexamined assumption. Go prove or disprove it.

## Process of elimination

**Trigger:** the bug could be anywhere — application code, third-party products, or the platform.

**Rule:** it is possible that a bug exists in the OS, the compiler or a third-party product, but this should not be your first thought. It is much more likely that the bug exists in the application code under development. It is generally more profitable to assume that the application code is incorrectly calling into a library than to assume the library itself is broken. Even if the problem does lie with a third party, you still have to eliminate your code before submitting the bug report.

**"select" Isn't Broken** (Tip 26). If you see hoof prints, think horses — not zebras. The OS is probably not broken. And the database is probably just fine.

**The "changed only one thing" rule.** If you changed only one thing and the system stopped working, that one thing was likely responsible, directly or indirectly, no matter how far-fetched it seems.

**Watch for changes outside your control.** New versions of the OS, compiler, database or other third-party software can wreak havoc with previously correct code. New bugs may show up; bugs you had a work-around for get fixed, breaking the work-around; APIs and functionality change. Retest the system under the new conditions. Keep a close eye on the schedule when considering an upgrade — you may want to wait until after the next release.

## Binary search

**Trigger:** you have no obvious place to start looking.

**Procedure**

1. Pick two far-apart spots in the code.
2. Check whether the symptoms are present at each.
3. Look in the middle. If the problem is present there, the bug lies between the start and the middle point; otherwise it lies between the middle point and the end.
4. Repeat until you have narrowed the spot sufficiently to identify the problem.

This applies to any ordered space, not just source lines: bisect a version history to find the breaking commit, bisect an input file to find the record that triggers it, bisect a request log to find the first failing call.

## Source

- Debugging — Ch3 §Debugging; Tips 24–27
- Bug Reproduction, Visualize Your Data, Tracing, Corrupt Variables? Check Their Neighborhood, Rubber Ducking, Process of Elimination — Ch3 §Debugging; Tips 24–27
- The Element of Surprise — Ch3 §Debugging; Tip 27
