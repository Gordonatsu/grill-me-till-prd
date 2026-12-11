# Algorithm Speed

There is another kind of estimating that Pragmatic Programmers use almost daily: estimating the resources that algorithms use — time, processor, memory and so on.

This kind of estimating is often crucial. Given a choice between two ways of doing something, which do you pick? You know how long your program runs with 1,000 records, but how will it scale to 1,000,000? What parts of the code need optimizing?

It turns out that these questions can often be answered using common sense, some analysis, and a way of writing approximations called the "big O" notation.

## What do we mean by estimating algorithms?

Most nontrivial algorithms handle some kind of variable input — sorting n strings, inverting an m × n matrix, or decrypting a message with an n-bit key. Normally, the size of this input will affect the algorithm: the larger the input, the longer the running time or the more memory used.

If the relationship were always linear, this section wouldn't be important. However, most significant algorithms are not linear. The good news is that many are sublinear — a binary search doesn't need to look at every candidate. The bad news is that other algorithms are considerably worse than linear; runtimes or memory requirements increase far faster than n. **An algorithm that takes a minute to process ten items may take a lifetime to process 100.**

We subconsciously check runtime and memory requirements whenever we write anything containing loops or recursive calls. This is rarely a formal process — just a quick confirmation that what we're doing is sensible in the circumstances. Sometimes, though, a more detailed analysis is needed. That is when the O() notation comes in useful.

## The O() notation

The O() notation is a mathematical way of dealing with approximations. When we write that a particular sort routine sorts n records in O(n²) time, we are simply saying that the worst-case time taken will vary as the square of n. Double the number of records, and the time will increase roughly fourfold. **Think of the O as meaning "on the order of."**

The O() notation puts an **upper bound** on the value of the thing we're measuring (time, memory, and so on). If we say a function takes O(n²) time, then we know that the upper bound of the time it takes will not grow faster than n².

Sometimes we come up with fairly complex O() functions, but because the highest-order term will dominate the value as n increases, the convention is to remove all low-order terms and not to bother showing any constant multiplying factors. O(n²/2 + 3n) is the same as O(n²/2), which is equivalent to O(n²).

**This is actually a weakness of the O() notation** — one O(n²) algorithm may be 1,000 times faster than another O(n²) algorithm, but you won't know it from the notation.

### Worked scaling: 1 s for 100 records, how long for 1,000?

| Order | Time for 1,000 records |
|---|---|
| O(1) | still 1 s |
| O(lg n) | about 3 s |
| O(n) | linear increase to 10 s |
| O(n lg n) | some 33 s |
| O(n²) | 100 s |
| O(2ⁿ) | about 10²⁶³ years |

Things quickly start getting out of hand once we get over O(n²).

The O() notation doesn't apply just to time; you can use it to represent any other resources used by an algorithm — it is often useful to be able to model memory consumption.

## Common-sense estimation

You can estimate the order of many basic algorithms using common sense.

- **Simple loops.** If a simple loop runs from 1 to n, then the algorithm is likely to be O(n) — time increases linearly with n. Examples: exhaustive searches, finding the maximum value in an array, generating checksums.
- **Nested loops.** If you nest a loop inside another, your algorithm becomes O(m × n), where m and n are the two loops' limits. This commonly occurs in simple sorting algorithms such as bubble sort, where the outer loop scans each element in turn and the inner loop works out where to place that element in the sorted result. Such sorting algorithms tend to be O(n²).
- **Binary chop.** If your algorithm halves the set of things it considers each time around the loop, it is likely logarithmic, O(lg n). A binary search of a sorted list, traversing a binary tree, and finding the first set bit in a machine word can all be O(lg n).
- **Divide and conquer.** Algorithms that partition their input, work on the two halves independently, then combine the result can be O(n lg(n)). Quicksort is the classic example. Although technically O(n²), because its behaviour degrades when fed sorted input, its average runtime is O(n lg(n)).
- **Combinatoric.** Whenever algorithms start looking at the permutations of things, their running times may get out of hand, because permutations involve factorials — there are 5! = 120 permutations of the digits from 1 to 5. Time a combinatoric algorithm for five elements: it will take six times longer to run it for six, and 42 times longer for seven. Examples: travelling salesman, optimally packing things into a container, partitioning a set of numbers so each set has the same total. Heuristics are often used to reduce running times in these problem domains.

## Algorithm speed in practice

It's unlikely that you'll spend much time during your career writing sort routines. The ones in the libraries available to you will probably outperform anything you may write without substantial effort. However, the basic kinds of algorithms described above pop up time and time again.

**Whenever you find yourself writing a simple loop, you know that you have an O(n) algorithm. If that loop contains an inner loop, then you're looking at O(m × n). You should be asking yourself how large these values can get.** If the numbers are bounded, then you'll know how long the code will take to run. If the numbers depend on external factors — the number of records in an overnight batch run, the number of names in a list of people — then stop and consider the effect that large values may have on your running time or memory consumption.

**Estimate the Order of Your Algorithms** (Tip 45).

### Approaches to potential problems

- If you have an algorithm that is O(n²), try to find a divide and conquer approach that will take you down to O(n lg(n)).
- If you're not sure how long your code will take, or how much memory it will use, **run it**, varying the input record count or whatever is likely to impact the runtime. Then plot the results. You should soon get a good idea of the shape of the curve. Is it curving upward, a straight line, or flattening off as the input size increases? Three or four points should give you an idea.
- Consider just what you're doing in the code itself. A simple O(n²) loop may well perform better than a complex O(n lg(n)) one for smaller values of n, particularly if the O(n lg(n)) algorithm has an expensive inner loop.
- Don't forget practical considerations. Runtime may look like it increases linearly for small input sets. But feed the code millions of records and suddenly the time degrades as the system starts to thrash. If you test a sort routine with random input keys, you may be surprised the first time it encounters ordered input.

Pragmatic Programmers try to cover both the theoretical and practical bases. **After all this estimating, the only timing that counts is the speed of your code, running in the production environment, with real data.**

**Test Your Estimates** (Tip 46). If it's tricky getting accurate timings, use code profilers to count the number of times the different steps in your algorithm get executed, and plot these figures against the size of the input.

## Best isn't always best

You also need to be pragmatic about choosing appropriate algorithms — the fastest one is not always the best for the job.

- Given a small input set, a straightforward insertion sort will perform just as well as a quicksort, and will take you less time to write and debug.
- Be careful if the algorithm you choose has a high setup cost. For small input sets, this setup may dwarf the running time and make the algorithm inappropriate.
- **Be wary of premature optimization.** It's always a good idea to make sure an algorithm really is a bottleneck before investing your precious time trying to improve it.

## Source

- Algorithm Speed — Ch6 §Algorithm Speed; Tip 45
- What Do We Mean by Estimating Algorithms? — Ch6 §Algorithm Speed
- The O() Notation — Ch6 §Algorithm Speed
- Common Sense Estimation — Ch6 §Algorithm Speed; Tip 45
- Algorithm Speed in Practice; Estimate the Order of Your Algorithms — Ch6 §Algorithm Speed; Tip 45
- Test Your Estimates — Ch6 §Algorithm Speed; Tip 46
- Best Isn't Always Best — Ch6 §Algorithm Speed; Tip 46
