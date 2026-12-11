---
name: expert-estimating
description: Produce defensible estimates of time, size and speed. Use when asked "how long", "how big", or "will this scale".
disable-model-invocation: true
---

# Pragmatic Estimating

**Tip 18 — estimate to avoid surprises.** Pushed to an intuitive feel for
magnitudes, you can judge "we'll send the backup over a slow link" or know which
subsystems need optimising and which to leave alone.

## Ask what accuracy is wanted, before you model

All answers are estimates; some are just more accurate. The first question is
**the context your answer will be taken in**. Grandmother wants to know whether to
make lunch or dinner; a diver running out of air wants seconds.

**Units carry the accuracy claim, and the two must agree.** "130 working days"
promises precision you do not feel; "about six months" invites a five-to-seven
month window. Same duration, different contract — so choose units that reflect the
accuracy you intend to convey, for any quantity, not just time.

| Duration | Quote in |
|---|---|
| 1–15 days | days |
| 3–8 weeks | weeks |
| 8–30 weeks | months |
| 30+ weeks | think hard before estimating at all |

## Before modelling, ask someone who has already done it

Every estimate rests on a model, but the trick that reliably gives good answers is
finding someone who has been in a similar situation and seeing how it resolved. An
exact match is unlikely; useful analogies are more common than you expect. Do this
*before* you commit to building a model.

## The five-step model

1. **Understand what's asked.** Scope belongs *in* the answer: "assuming no
   accidents and gas in the car, 20 minutes."
2. **Build a rough model.** Server plus arriving traffic; or your organisation's
   development steps plus a vague implementation shape. Modelling pays off beyond
   the estimate — it surfaces structure, and sometimes a cheaper variant of the
   question itself ("Y is half the time and you lose one feature"). Extra effort
   buys diminishing accuracy; experience tells you when to stop refining.
3. **Break it into components** and find how they combine — additive values,
   multiplying factors, or something structural like a traffic arrival process.
   Identify every parameter.
4. **Value the parameters.** Concentrate on the ones with most impact:
   **parameters that multiply or divide dominate those that merely add.** Doubling
   line speed doubles data received in an hour; adding 5 ms transit delay changes
   nothing. Justify critical values by measuring the real system. Deriving an
   estimate from sub-estimates is **where your largest errors creep in.**
5. **Calculate, then hedge.** Complex systems get multiple runs varying the critical
   parameters until you see which actually drive the model — a spreadsheet helps.
   Then state the answer *in terms of those parameters*: "roughly three quarters of
   a second on a fast disk with 64MB, one second with 48MB." Strange results are a
   signal, not noise: if the arithmetic is right, your model or your understanding
   is wrong, and that is worth more than the number.

**Track the estimates and the sub-estimates.** When one is wrong, do not shrug — find
out why. Wrong parameters, or a wrong model? The next estimate is better for it.

## Schedules

**Tip 19 — iterate the schedule with the code.** Normal estimating rules break down on
a sizable project, and the only way to know the timetable is experience *from that
project*. Not a paradox if you work in increments: check requirements, analyse risk,
design/implement/integrate, validate with users. Pinning iteration count and content
up front is a mistake for anything but a trivial project — unless it repeats a prior
project with the same team and technology, you are guessing. Finish and test the
initial functionality, mark it increment one, then refine. Management wants one hard
number before the start; formalising the refinement each iteration is how you give
them the most accurate number available.

**When asked for an estimate: "I'll get back to you."** Slowing down to run the steps
always beats the coffee-machine answer, which will come back to haunt you.

## Algorithm speed

**Tip 45 — estimate the order. Tip 46 — test the estimate.** O() means "on the order
of" and bounds how a quantity scales: O(n²) doubles the records and takes roughly
four times as long. Drop low-order terms and constants — O(n²/2 + 3n) is O(n²) —
which is also the weakness: one O(n²) can be 1,000× faster than another. Applies to
memory and any other resource, not only time.

A routine taking 1 s for 100 records:

| Order | 1,000 records | Pattern to recognise |
|---|---|---|
| O(1) | 1 s | fixed work per call |
| O(lg n) | ~3 s | **binary chop** — set halves each pass: binary search, tree walk, first set bit |
| O(n) | 10 s | **simple loop** — exhaustive scan, array max, checksum |
| O(n lg n) | ~33 s | **divide and conquer** — partition, solve halves, combine: quicksort (O(n²) on sorted input) |
| O(n²) | 100 s | **nested loop** — bubble sort and friends |
| O(2ⁿ) | ~10²⁶³ years | **combinatoric** — permutations: salesman, bin packing, equal-sum partition. 5 elements timed → 6× longer at 6, 42× at 7. Use heuristics |

The moment you write a loop you have an O(n); an inner loop makes it O(m × n).
**Ask how big those values can get.** Bounded, and you know the cost. Dependent on
an overnight batch or a name list, and you must consider the tail.

- O(n²) — look for a divide-and-conquer reformulation at O(n lg n).
- Unsure of time or memory — **run it**, vary the input size, plot it. Three or four
  points show the shape: curving up, straight, or flattening.
- A simple O(n²) can beat a complex O(n lg n) at small n, especially if the fast one
  has an expensive inner loop or high setup cost. Insertion sort matches quicksort on
  a small set and takes less time to write and debug.
- Random test keys hide the ordered-input case; small inputs hide thrash at millions.
- **The only timing that counts is your code, in production, on real data.** If
  accurate timing is hard, profile how often each step executes and plot that against
  input size.

**Beware premature optimisation** — confirm the algorithm is actually the bottleneck
before spending on it.

## Output

Give, in this order:

1. **The accuracy claim and the units** you chose to carry it.
2. **Scope assumptions** — stated as part of the answer, not hidden.
3. **The number, hedged** by the parameters that drive it, never as false precision.
4. **Which parameters you are least sure of**, and what measuring them would cost.

Name an analogue if you found one, and say what it was. For scale questions, name the
order, the input size that makes it hurt, and whether you have measured it or are
extrapolating. Do not commit to a schedule length you have not earned from a
completed increment.

## References

- `references/estimating.md` — the five-step model in full, accuracy and units worked examples, project-schedule iteration, and the record-keeping practice. Read when building a model, or when a past estimate was badly wrong and you need to find which step failed.
- `references/algorithm-speed.md` — O() notation, the common-sense patterns, testing estimates, and the best-isn't-always-best trade-off. Read when choosing an algorithm or defending a scaling claim.
