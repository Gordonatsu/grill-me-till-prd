---
name: design-by-contract
description: Define and enforce the rights and responsibilities of every module — preconditions, postconditions and invariants — then crash early when a contract is broken and balance every resource you allocate. Reach for it when designing an interface, hardening a module against bad input, deciding whether to raise an exception, or chasing a leak.
disable-model-invocation: true
---

# Design by Contract

**You Can't Write Perfect Software** (Tip 30). Accept it as an axiom of life. Perfect software does not exist; no one has ever written a piece of it, and it is unlikely you will be the first. Unless you accept this, you will waste time and energy chasing an impossible dream.

So code defensively — against other people's mistakes *and your own*.

## The contract

A contract defines your rights and responsibilities, as well as those of the other party, with agreed repercussions if either party fails to abide by it. A correct program does no more and no less than it claims to do. Documenting and verifying that claim is the heart of Design by Contract (DBC).

**Design with Contracts** (Tip 31).

| Element | What it says | Whose responsibility |
|---|---|---|
| **Precondition** | What must be true in order for the routine to be called; the routine's requirements | The caller's. A routine should never be called when its preconditions would be violated. |
| **Postcondition** | What the routine is guaranteed to do; the state of the world when the routine is done | The routine's. The fact that a routine has a postcondition implies it will conclude — infinite loops are not allowed. |
| **Class invariant** | A condition that is always true from the perspective of a caller | The class's. It may not hold during internal processing, but by the time the routine exits and control returns to the caller, it must be true. |

The whole contract reads:

> If all the routine's preconditions are met by the caller, the routine shall guarantee that all postconditions and invariants will be true when it completes.

If either party fails to live up to the terms, a remedy agreed in advance is invoked — an exception is raised, or the program terminates. **Failure to live up to the contract is a bug.** It is not something that should ever happen, which is why preconditions should not be used to perform things such as user-input validation.

### Be strict in what you accept, promise as little as possible in return

Write "lazy" code. If your contract indicates that you will accept anything and promise the world in return, then you have a lot of code to write.

### Who checks the precondition?

Neither party, when the language does it for you: the check happens before the routine itself is entered, so the routine never sees a parameter that violates its precondition. Any explicit checking of parameters must be performed by the caller.

**Worked example.** A program reads a number from the console, calls `sqrt`, and prints the result. `sqrt` has a precondition: its argument must not be negative. If the user enters a negative number, it is up to the calling code to ensure it never gets passed to `sqrt` — it could terminate, warn and re-read, or make the number positive and append an "i". Whatever its choice, **this is definitely not `sqrt`'s problem.** Expressing the domain in the precondition shifts the burden of correctness to the caller, where it belongs.

### Contracts and inheritance

Adhere to the Liskov Substitution Principle:

> Subclasses must be usable through the base class interface without the need for the user to know the difference.

Specify a contract once, in the base class, and it applies to every future subclass automatically. A subclass may accept a wider range of input, or make stronger guarantees — but it must accept at least as much, and guarantee as much, as its parent.

Without a contract, all the compiler can do is ensure a subclass conforms to a particular method signature. With a base-class contract, no future subclass can alter the meaning of your methods.

### Implementing DBC without language support

DBC is a design technique. Even without automatic checking, put the contract in the code as comments — you still get a real benefit, and at minimum the commented contracts give you a place to start looking when trouble strikes.

What plain assertions cannot do:

- **No propagation down an inheritance hierarchy.** If you override a base-class method that has a contract, the assertions implementing it will not be called correctly unless you duplicate them manually. You must call the class invariant (and all base-class invariants) manually before exiting every method.
- **No concept of "old" values** — values as they existed on entry. You must save them yourself in the precondition to use them in the postcondition.
- **The runtime system and libraries are not designed to support contracts**, so those calls are not checked. This is a big loss: problems are most often detected at the boundary between your code and the libraries it uses.

In languages without a built-in facility, use a contract-checking library or preprocessor that turns contract comments into verifying code, and run it in CI.

## Other invariants

- **Loop invariants.** A statement of the eventual goal of a loop, generalised so that it is also valid before the loop executes and on each iteration. A miniature contract. The invariant must be true before the loop runs, the body must keep it true, so it holds when the loop terminates and the result is valid. Use them against the banana problem, fencepost errors and off-by-one errors.
- **Semantic invariants.** Express inviolate requirements — a "philosophical contract". Do not confuse requirements that are fixed, inviolate laws with policies that might change with a new management regime. A semantic invariant must be central to the very meaning of a thing, not subject to the whims of policy. State it clearly and unambiguously and make it a well-known part of your documentation. Example: `ERR IN FAVOR OF THE CONSUMER` — no matter what failure mode happens, never process a duplicate transaction.

## Crash early

**Crash Early** (Tip 32). Crash, don't trash.

All errors give you information. You could convince yourself the error can't happen and ignore it. Instead, tell yourself that if there is an error, something very, very bad has happened.

When your code discovers that something that was supposed to be impossible just happened, **your program is no longer viable**. Anything it does from this point forward becomes suspect, so terminate it as soon as possible. A dead program normally does a lot less damage than a crippled one. The alternative may be to continue, writing corrupted data to a vital database.

Give every `case`/`switch` a `default` clause — you want to know when the "impossible" has happened.

## Assertive programming

**If It Can't Happen, Use Assertions to Ensure That It Won't** (Tip 33).

Whenever you find yourself thinking "but of course that could never happen," add code to check it.

- The condition passed to an assertion **must not have a side effect** — that is how you create a Heisenbug, where debugging changes the behaviour of the system being debugged.
- Assertions may be turned off at compile time — never put code that must be executed into an assert.
- Do not use assertions in place of real error handling. Assertions check for things that should never happen; do not assert that user input is `'Y'` or `'N'`.
- An assertion failure need not call `exit`. If you need to free resources, have the failure generate an exception, jump to an exit point, or call an error handler — but make sure the code you run in those dying milliseconds does not rely on the information that triggered the failure.

### Leave assertions turned on

Turning off assertions when you deliver to production is like crossing a high wire without a net because you once made it across in practice. Two assumptions are patently wrong:

1. That testing finds all the bugs. For any complex program you are unlikely to test even a minuscule percentage of the permutations your code will be put through.
2. That the production world is safe. During testing, nothing gnaws through a communications cable, no one exhausts memory, log files do not fill the disk. In production, they might. Your first line of defence is checking for any possible error; your second is using assertions to detect those you missed.

If you do have performance issues, **turn off only those assertions that really hit you** — make that particular check optional and leave the rest in.

## Exceptions

**Use Exceptions for Exceptional Problems** (Tip 34).

Exceptions should rarely be used as part of a program's normal flow; reserve them for unexpected events. An exception is an immediate, non-local transfer of control — a kind of cascading goto. Programs that use exceptions as part of normal processing suffer the readability and maintainability problems of classic spaghetti code, and break encapsulation: routines and their callers become more tightly coupled via exception handling.

**The test:** assume that an uncaught exception will terminate your program, and ask yourself: *"Will this code still run if I remove all the exception handlers?"* If the answer is "no," then maybe exceptions are being used in non-exceptional circumstances.

**The decision rule:** if the thing should have been there, an exception is warranted — something unexpected happened. If you have no idea whether it should exist, then not finding it is not exceptional, and an error return is appropriate.

**Error handlers are an alternative.** A routine registered to be called when a category of error is detected. Useful when exception handling becomes tedious and makes it hard to write code that works both locally and remotely — for example, wrap a remote object in a class that is not remote, and let clients register a handler.

## Balancing resources

**Finish What You Start** (Tip 35). The routine or object that allocates a resource should be responsible for deallocating it.

1. **Balance in one place.** Open and close in the same routine, so it is apparent that for every open there will be a corresponding close. Never let a hidden global or a second routine own half the lifecycle.
2. **Nest allocations.** Deallocate in the opposite order to that in which you allocated, so you do not orphan resources when one resource contains references to another.
3. **Allocate in a consistent order.** When allocating the same set of resources in different places, always allocate them in the same order. This reduces the possibility of deadlock.
4. **Encapsulate resources in classes** where the language allows — the constructor acquires, the destructor releases. In languages with `finally`/`defer`/`with`, use the language construct rather than duplicating the release in both the normal path and the handler; freeing a resource in two places is a DRY violation and a maintenance problem waiting to happen.
5. **When you cannot balance**, establish a **semantic invariant** for memory allocation: decide who is responsible for data in an aggregate structure, make it explicit, and implement it consistently. Three options: the top-level structure recursively frees its substructures; the top-level structure is deallocated and unreferenced substructures are orphaned; the top-level structure refuses to deallocate itself if it contains any substructures.
6. **Check the balance.** Build wrappers that track allocations and deallocations, and assert the expected state at points where program logic dictates it — for example, at the top of a long-running request loop, check that resource usage has not increased since the last iteration. Use leak-detection tooling in CI.

## References

- `references/contracts.md` — DBC in depth: the contract elements, inheritance, language support, loop and semantic invariants.
- `references/crash-and-assert.md` — dead programs tell no lies, assertive programming, and when to use exceptions.
- `references/balancing-resources.md` — finish what you start, nested allocation, exceptions, and checking the balance.
