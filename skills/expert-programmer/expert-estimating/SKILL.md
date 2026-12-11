---
name: expert-estimating
description: Produce defensible estimates of time, size and speed — build a model, break it into components, value the parameters, calculate, then check your estimates against reality and iterate the schedule with the code. Reach for it when asked "how long", "how big", or "will this scale".
disable-model-invocation: true
---

# Pragmatic Estimating

**Estimate to Avoid Surprises** (Tip 18). By learning to estimate, and developing the skill to the point where you have an intuitive feel for the magnitudes of things, you will be able to show an apparent magical ability to determine their feasibility. When someone says "we'll send the backup over a slow link to the central site," you will know intuitively whether this is practical. When you are coding, you will know which subsystems need optimizing and which can be left alone.

## First: what accuracy is needed?

All answers are estimates; some are just more accurate than others. The first question when someone asks for an estimate is **the context in which your answer will be taken**. Do they need high accuracy, or a ballpark figure?

- If your grandmother asks when you will arrive, she is probably wondering whether to make you lunch or dinner.
- A diver trapped underwater and running out of air is interested in an answer down to the second.
- If you are wondering how much edging to buy for a circular flower bed, "3" is probably good enough. At school, maybe "22/7". At a space agency, maybe 12 decimal places.

**The units you use change the interpretation of the result.** If you say something will take about 130 working days, people expect it to come in pretty close. If you say "Oh, about six months," they know to look for it any time between five and seven months from now. Both numbers represent the same duration, but "130 days" implies a higher degree of accuracy than you feel.

| Duration | Quote the estimate in |
|---|---|
| 1–15 days | days |
| 3–8 weeks | weeks |
| 8–30 weeks | months |
| 30+ weeks | think hard before giving an estimate |

So if you decide a project will take 125 working days (25 weeks), you might want to deliver an estimate of "about six months."

The same concepts apply to estimates of any quantity: **choose the units of your answer to reflect the accuracy you intend to convey.**

## Where estimates come from

All estimates are based on models of the problem. But before you get too deeply into building models, use the basic estimating trick that always gives good answers: **ask someone who's already done it.** Before you get too committed to model building, cast around for someone who's been in a similar situation in the past. See how their problem got solved. It is unlikely you'll ever find an exact match, but you'd be surprised how many times you can successfully draw on others' experiences.

## The five-step estimating model

**1. Understand what's being asked.** Build an understanding of what is being asked. As well as the accuracy issues above, grasp the scope of the domain. Often this is implicit in the question, but make it a habit to think about scope before you start to guess. The scope you choose will form part of the answer you give: "Assuming there are no traffic accidents and there's gas in the car, I should be there in 20 minutes."

**2. Build a model of the system.** From your understanding of the question, build a rough and ready bare-bones mental model. For response times, your model may involve a server and some kind of arriving traffic. For a project, the model may be the steps your organization uses during development, plus a very rough picture of how the system might be implemented.

Model building is creative and useful in the long term: the process often leads to discoveries of underlying patterns and processes that weren't apparent on the surface. You may even want to reexamine the original question: "You asked for an estimate to do X. However, it looks like Y, a variant of X, could be done in about half the time, and you lose only one feature."

Building the model introduces inaccuracies. This is inevitable, and also beneficial — you are trading off model simplicity for accuracy. Doubling the effort on the model may give you only a slight increase in accuracy. Your experience will tell you when to stop refining.

**3. Break the model into components.** Discover the mathematical rules that describe how these components interact. Some components contribute a single value that is added into the result; some supply multiplying factors; others are more complicated, such as those that simulate the arrival of traffic at a node. Each component typically has parameters that affect how it contributes — at this stage, simply identify each parameter.

**4. Give each parameter a value.** You expect to introduce some errors here. The trick is to work out which parameters have the most impact on the result, and concentrate on getting them about right. **Typically, parameters whose values are added into a result are less significant than those that are multiplied or divided.** Doubling a line speed may double the amount of data received in an hour, while adding a 5 ms transit delay will have no noticeable effect.

You should have a justifiable way of calculating these critical parameters: measure the actual transaction arrival rate of the existing system, or find a similar system to measure. Often you will find yourself basing an estimate on other sub-estimates. **This is where your largest errors will creep in.**

**5. Calculate the answers.** Only in the simplest cases will an estimate have a single answer. As systems get more complex, hedge your answers: run multiple calculations, varying the values of the critical parameters, until you work out which ones really drive the model. A spreadsheet can be a big help. Then couch your answer in terms of these parameters: "The response time is roughly three quarters of a second if the system has a fast disk and 64MB memory, and one second with 48MB memory." (Notice how "three quarters of a second" conveys a different feeling of accuracy than 750 ms.)

During the calculation phase you may start getting answers that seem strange. **Don't be too quick to dismiss them.** If your arithmetic is correct, your understanding of the problem or your model is probably wrong. This is valuable information.

## Keep track of your estimating prowess

Record your estimates so you can see how close you were. If an overall estimate involved calculating sub-estimates, keep track of these as well. Often you'll find your estimates are pretty good — after a while, you'll come to expect this.

**When an estimate turns out wrong, don't just shrug and walk away.** Find out why it differed from your guess. Maybe you chose parameters that didn't match the reality of the problem. Maybe your model was wrong. Whatever the reason, take some time to uncover what happened. If you do, your next estimate will be better.

## Estimating project schedules

The normal rules of estimating break down in the face of the complexities and vagaries of a sizable application development. Often the only way to determine the timetable for a project is by gaining experience on that same project. This needn't be a paradox if you practice incremental development, repeating:

- Check requirements
- Analyze risk
- Design, implement, integrate
- Validate with the users

Initially you may have only a vague idea of how many iterations will be required, or how long they may be. Some methods require you to nail this down as part of the initial plan, but for all but the most trivial projects this is a mistake. Unless you are doing an application similar to a previous one, with the same team and the same technology, you'd just be guessing.

So complete the coding and testing of the initial functionality and mark this as the end of the first increment. Based on that experience, refine your initial guess on the number of iterations and what can be included in each. The refinement gets better each time, and confidence in the schedule grows along with it.

**Iterate the Schedule with the Code** (Tip 19). This may not be popular with management, who typically want a single, hard-and-fast number before the project even starts. Help them understand that the team, their productivity, and the environment will determine the schedule. By formalizing this, and refining the schedule as part of each iteration, you'll be giving them the most accurate scheduling estimates you can.

## What to say when asked for an estimate

**"I'll get back to you."**

You almost always get better results if you slow the process down and spend some time going through the steps above. Estimates given at the coffee machine will — like the coffee — come back to haunt you.

## Estimating algorithm speed

**Estimate the Order of Your Algorithms** (Tip 45). **Test Your Estimates** (Tip 46).

### The O() notation

The O() notation is a mathematical way of dealing with approximations. Writing that a sort routine sorts n records in O(n²) time means the worst-case time taken will vary as the square of n: double the number of records and the time increases roughly fourfold. **Think of the O as meaning "on the order of."** It puts an upper bound on the value of the thing being measured — time, memory, and so on.

Drop low-order terms and constant factors: O(n²/2 + 3n) is the same as O(n²). This is also a weakness — one O(n²) algorithm may be 1,000 times faster than another, and the notation won't tell you.

A routine that takes 1 s to process 100 records:

| Order | Time for 1,000 records |
|---|---|
| O(1) | 1 s |
| O(lg n) | about 3 s |
| O(n) | 10 s |
| O(n lg n) | about 33 s |
| O(n²) | 100 s |
| O(2ⁿ) | about 10²⁶³ years |

The notation applies to any resource, not just time — use it to model memory consumption too.

### Common-sense estimation

- **Simple loops.** A loop from 1 to n is likely O(n). Examples: exhaustive searches, finding the maximum value in an array, generating checksums.
- **Nested loops.** Nesting one loop inside another gives O(m × n). This commonly occurs in simple sorting algorithms such as bubble sort, which tend to be O(n²).
- **Binary chop.** If your algorithm halves the set of things it considers each time around the loop, it is likely logarithmic, O(lg n). Binary search of a sorted list, traversing a binary tree, finding the first set bit in a machine word.
- **Divide and conquer.** Algorithms that partition their input, work on the two halves independently, then combine the result can be O(n lg(n)). Quicksort is the classic example — technically O(n²), because its behaviour degrades when fed sorted input, but average O(n lg(n)).
- **Combinatoric.** Whenever algorithms start looking at the permutations of things, running times may get out of hand, because permutations involve factorials. Time a combinatoric algorithm for five elements: it will take six times longer for six, and 42 times longer for seven. Examples: travelling salesman, optimal container packing, partitioning a set of numbers so each set has the same total. Heuristics are often used to reduce these running times.

### Algorithm speed in practice

You are unlikely to spend much of your career writing sort routines; the library versions will probably outperform anything you write without substantial effort. But the basic kinds of algorithms pop up time and time again. **Whenever you find yourself writing a simple loop, you know you have an O(n) algorithm. If that loop contains an inner loop, you're looking at O(m × n). Ask yourself how large these values can get.** If the numbers are bounded, you will know how long the code will take to run. If they depend on external factors — the number of records in an overnight batch run, the number of names in a list of people — stop and consider the effect large values may have on running time or memory consumption.

Approaches to potential problems:

- If you have an O(n²) algorithm, try to find a divide-and-conquer approach that takes you down to O(n lg(n)).
- If you're not sure how long your code will take or how much memory it will use, **run it**, varying the input record count or whatever is likely to impact the runtime. Then plot the results. Three or four points should give you the shape of the curve: curving upward, a straight line, or flattening off.
- Consider what you're doing in the code itself. A simple O(n²) loop may perform better than a complex O(n lg(n)) one for smaller values of n, particularly if the O(n lg(n)) algorithm has an expensive inner loop.
- Don't forget practical considerations. Runtime may look linear for small input sets, but feed the code millions of records and the time degrades as the system starts to thrash. If you test a sort routine with random keys, you may be surprised the first time it encounters ordered input.

**The only timing that counts is the speed of your code, running in the production environment, with real data.** If it's tricky getting accurate timings, use a profiler to count the number of times the different steps in your algorithm get executed, and plot these figures against the size of the input.

### Best isn't always best

The fastest algorithm is not always the best for the job. Given a small input set, a straightforward insertion sort will perform just as well as a quicksort, and will take you less time to write and debug. Be careful if the algorithm you choose has a high setup cost — for small input sets this may dwarf the running time.

**Be wary of premature optimization.** Make sure an algorithm really is a bottleneck before investing your precious time trying to improve it.

## References

- `references/estimating.md` — the five-step model, accuracy and units, project schedules, and keeping track of your prowess.
- `references/algorithm-speed.md` — O() notation, common-sense estimation, testing estimates, and the "best isn't always best" trade-off.
