---
name: design-by-contract
description: Contract every module with preconditions, postconditions and invariants. Use when designing an interface, hardening against bad input, deciding whether to raise, or chasing a leak.
disable-model-invocation: true
---

# Design by Contract

**Tip 30 — you can't write perfect software.** Treat it as an axiom of life: nobody has
ever written a piece of it, and refusing to accept the premise wastes energy on an
impossible dream. So code defensively — against other people's mistakes *and your own*.

## 1. Write the contract (Tip 31)

A contract defines your rights and responsibilities and the other party's, with an agreed
repercussion if either side fails. A correct program does no more and no less than it claims;
documenting and verifying that claim is Design by Contract.

| Element | What it says | Whose responsibility |
|---|---|---|
| **Precondition** | What must be true for the routine to be called | The **caller's** — never call it when the precondition would be violated |
| **Postcondition** | The state of the world when the routine is done | The **routine's** — having a postcondition implies it terminates; infinite loops are not allowed |
| **Class invariant** | A condition always true *from the caller's perspective* | The **class's** — may be broken during internal work, must hold on return |

> If the caller meets every precondition, the routine guarantees every postcondition and
> invariant holds when it completes.

A failure by either party triggers the agreed remedy — raise, or terminate. **Failing the
contract is a bug**, which is why preconditions are not a place to validate user input.

**Be strict in what you accept, promise as little as possible in return.** Accept anything and
promise the world and you have a lot of code to write.

**Who checks the precondition?** Neither party, where the language does it: the check runs
before entry, so the routine never sees a violating parameter. Explicit checking is therefore
the caller's job. `sqrt` requires a non-negative argument; if the user enters `-4`, the caller
terminates, warns and re-reads, or makes it positive and appends `i` — **none of it is
`sqrt`'s problem.** Putting the domain in the precondition moves correctness to where it
belongs.

**Inheritance** follows Liskov Substitution: subclasses must be usable through the base
interface with no user-visible difference. Specify the contract once in the base class and it
applies to every future subclass. A subclass may accept *wider* input or guarantee *more*, but
never less than its parent. Without a contract the compiler only checks signatures.

**DBC is a design technique, not a language feature.** Without automatic checking, still write
the contracts as comments — a place to start looking when trouble strikes. What plain
assertions cannot do: propagate down an inheritance hierarchy (overridden methods need the
base invariants called manually); refer to **old** values as they were on entry (you must save
them); and check calls into the runtime and libraries, which is exactly the boundary where
problems surface. Where the language lacks support, use a contract library or preprocessor
that turns contract comments into verifying code, and run it in CI.

## 2. Invariants beyond the routine

- **Loop invariant** — the loop's eventual goal, generalised so it also holds before entry and
  each iteration. A miniature contract: true before the loop, preserved by the body, therefore
  true at termination. Use it against the banana problem, fencepost and off-by-one errors.
- **Semantic invariant** — an inviolate requirement, a "philosophical contract". Do not confuse
  a fixed law with a policy that changes with the next management regime; it must be central to
  the thing's meaning. State it unambiguously in the documentation. Example:
  `ERR IN FAVOR OF THE CONSUMER` — under any failure mode, never process a duplicate transaction.

## 3. Crash early (Tip 32)

Crash, don't trash. When something declared impossible has just happened, **the program is no
longer viable**; anything it does from then on is suspect, so terminate it. A dead program does
far less damage than a crippled one writing corrupted rows into a vital database. Give every
`case`/`switch` a `default` clause so you learn when the impossible happened.

## 4. Assert what cannot happen (Tip 33)

Every time you think "but of course that could never happen," add code to check it.

- The asserted condition **must not have a side effect** — that is how you build a Heisenbug.
- Assertions can be compiled out, so never put required code inside one.
- Not a substitute for error handling: assertions check the impossible, so don't assert that
  user input is `'Y'` or `'N'`.
- Failure need not `exit`. If resources must be freed, throw, jump to an exit point, or call a
  handler — but the code in those dying milliseconds must not rely on the data that failed.

**Leave assertions on in production.** Stripping them is crossing a high wire without a net
because you once made the walk in practice. Both premises are wrong: testing does not find all
bugs — you will exercise a minuscule fraction of the permutations — and the production world is
not safe. Nothing gnaws a cable or fills a log disk during testing. Checking every error is the
first line of defence; assertions are the second, catching what you missed. If a specific check
hurts performance, make *that* one optional and leave the rest.

## 5. Exceptions for exceptional problems (Tip 34)

An exception is an immediate, non-local transfer of control — a cascading `goto`. Using
exceptions in normal flow gives you spaghetti readability and breaks encapsulation, because
routines and callers become coupled through the handling.

- **The test:** assume an uncaught exception terminates the program and ask *will this code
  still run if I remove all the exception handlers?* If no, you are handling the ordinary.
- **The decision rule:** if the thing *should* have been there, raise — something unexpected
  happened. If you have no idea whether it should exist, not finding it is unexceptional; return an error.
- **Error handlers are the alternative** when exceptions get tedious or fail across the
  local/remote boundary: wrap the remote object in a non-remote class and let clients register
  a handler per error category.

## 6. Finish what you start (Tip 35)

The routine or object that allocates a resource owns deallocating it — transactions, memory,
files, threads and windows all follow the same pattern.

1. **Balance in one place.** Open and close in the same routine so the pairing is visible; never
   let a hidden global or a second routine own half the lifecycle.
2. **Deallocate in reverse allocation order**, or a resource holding references to another orphans it.
3. **Allocate the same set in the same order everywhere** — the standard deadlock avoidance.
4. **Encapsulate in a class** where the language allows: constructor acquires, destructor
   releases. With `finally`/`defer`/`with`, use the construct; releasing in both the normal path
   and the handler is a DRY violation waiting to bite.
5. **When you cannot balance, make a semantic invariant**: decide who owns the data in an
   aggregate and implement it consistently — recursively free substructures, deliberately orphan
   them, or refuse to deallocate while they are referenced.
6. **Check the balance.** Wrappers that count allocations plus assertions at logic-dictated points
   — at the top of a long-running request loop, assert usage did not grow since the last
   iteration — and leak detection in CI.

## Checklist

- [ ] Every public routine states precondition, postcondition; every class states its invariant.
- [ ] No user-input validation hiding inside a precondition.
- [ ] As strict as possible accepting, as modest as possible promising.
- [ ] Subclass contracts only widen acceptance or strengthen guarantees.
- [ ] Assertions side-effect free and still enabled in production.
- [ ] Every `switch` has a `default`; every impossible case is asserted.
- [ ] Exceptions fail the "remove all handlers" test — i.e. they are genuinely exceptional.
- [ ] Each allocation has a visible matching release, or a documented ownership invariant.

## Output

Per interface reviewed: the **precondition**, the **postcondition**, the **invariant**, and
which of the three is missing or misplaced — with the caller/culprit named, not the symptom.
Flag contract-as-input-validation, side-effecting asserts, handler-only-for-flow, and split
resource lifecycles by file and line. Then one verdict: is this module's failure mode *a bug
someone will find* or *corruption nobody will find*. Read
`references/contracts.md` when a contract meets inheritance or the language has no DBC support,
`references/crash-and-assert.md` when deciding raise-vs-return, and
`references/balancing-resources.md` when a leak or deadlock is the actual complaint.

## References

- `references/contracts.md` — Tip 31 in depth: the contract elements, worked `sqrt` example, Liskov, language support, loop and semantic invariants.
- `references/crash-and-assert.md` — Tips 32–34: dead programs tell no lies, assertive programming, leaving assertions on, exceptions and error handlers.
- `references/balancing-resources.md` — Tip 35: balance in one place, nesting and ordering, objects and exceptions, checking the balance.
