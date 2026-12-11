# Design by Contract — the contracts themselves

## DBC

Design by Contract (Bertrand Meyer, developed for Eiffel) is a simple yet powerful technique that focuses on documenting — and agreeing to — the rights and responsibilities of software modules to ensure program correctness.

What is a correct program? One that does no more and no less than it claims to do. Documenting and verifying that claim is the heart of DBC.

## The three contract elements

**Preconditions.** What must be true in order for the routine to be called; the routine's requirements. A routine should never get called when its preconditions would be violated. It is the caller's responsibility to pass good data.

**Postconditions.** What the routine is guaranteed to do; the state of the world when the routine is done. The fact that the routine has a postcondition implies that it will conclude: infinite loops aren't allowed.

**Class invariants.** A class ensures that this condition is always true from the perspective of a caller. During internal processing of a routine, the invariant may not hold, but by the time the routine exits and control returns to the caller, the invariant must be true. A class cannot give unrestricted write access to any data member that participates in the invariant.

## A worked contract

A routine that inserts a data value into a unique, ordered list. Written in the target language, possibly with extensions:

```
/**
 * @invariant forall Node n in elements() |
 *            n.prev() != null
 *              implies
 *            n.value().compareTo(n.prev().value()) > 0
 */
public class dbc_list {
    /**
     * @pre  contains(aNode) == false
     * @post contains(aNode) == true
     */
    public void insertNode(final Node aNode) {
        // ...
    }
}
```

Nodes in this list must always be in increasing order. When you insert a new node, it can't exist already, and the routine guarantees the node will be found after insertion.

Your assertions can query the state of any object the method can access, but be sure the query is free of side effects.

## DBC and constant parameters

A postcondition will often use parameters passed into a method to verify correct behaviour. If the routine is allowed to change the parameter, you might be able to circumvent the contract. Mark such parameters as immutable in your language (`final`, `readonly`, `val`, `const`) to indicate the intention. This is not foolproof — subclasses may redeclare the parameter as non-final — so where your contract tool supports it, use the "old value" form (`variable@pre`, or an `old` expression) to reference the value as it existed on entry.

## The contract, stated once

> If all the routine's preconditions are met by the caller, the routine shall guarantee that all postconditions and invariants will be true when it completes.

If either party fails to live up to the terms of the contract, then a remedy — previously agreed to — is invoked: an exception is raised, or the program terminates. Whatever happens, make no mistake that failure to live up to the contract is a bug. It is not something that should ever happen, which is why preconditions should not be used to perform things such as user-input validation.

## Be strict in what you accept, promise little

In *Orthogonality* the recommendation is to write "shy" code. Here the emphasis is on "lazy" code: be strict in what you will accept before you begin, and promise as little as possible in return. Remember, if your contract indicates that you'll accept anything and promise the world in return, then you've got a lot of code to write.

## Who's responsible?

Who is responsible for checking the precondition, the caller or the routine being called? When implemented as part of the language, the answer is neither: the check happens before the routine itself is entered. Thus if there is any explicit checking of parameters to be done, it must be performed by the caller, because the routine itself will never see parameters that violate its precondition. (For languages without built-in support, bracket the called routine with a preamble and/or postamble that checks these assertions.)

**Square root example.** `sqrt` has a precondition restricting its domain to positive numbers:

```
sqrt: DOUBLE is
    -- Square root routine
  require
    sqrt_arg_must_be_positive: Current >= 0;
  --- ... calculate square root here ...
  ensure
    ((Result*Result) - Current).abs <= epsilon*Current.abs;
    -- Result should be within error tolerance
end;
```

A program reads a number from the console, calls `sqrt`, and prints the result. If the user enters a negative number, it is up to the calling code to ensure it never gets passed to `sqrt`. The calling code has many options: terminate, warn and read another number, or make the number positive and append an "i" to the result. Whatever its choice, **this is definitely not `sqrt`'s problem.**

By expressing the domain of the square root function in the precondition, you shift the burden of correctness to the caller — where it belongs. You can then design the `sqrt` routine secure in the knowledge its input will be in range.

If the algorithm fails or is not within the specified error tolerance, you get an error message and a stack trace to show you the call chain. That is better than the alternative in languages where passing a negative number to `sqrt` returns `NaN`, and it may be some time later in the program that you attempt to do some math on `NaN`, with surprising results. **It is much easier to find and diagnose the problem by crashing early, at the site of the problem.**

## Inheritance and polymorphism

Inheritance and polymorphism are the cornerstones of object-oriented languages and an area where contracts can really shine. When using inheritance to create an "is-a-kind-of" relationship, adhere to the Liskov Substitution Principle:

> Subclasses must be usable through the base class interface without the need for the user to know the difference.

You want to make sure the new subtype really "is-a-kind-of" the base type — that it supports the same methods, and that the methods have the same meaning. Do this with contracts: specify a contract only once, in the base class, to have it applied to every future subclass automatically. A subclass may, optionally, accept a wider range of input, or make stronger guarantees. But it must accept at least as much, and guarantee as much, as its parent.

**Example: "the font you set is the font you get".**

```
/**
 * @pre  f != null
 * @post getFont() == f
 */
public void setFont(final Font f) {
    // ...
}
```

Without a contract, nothing prevents you from creating a subtype that provides correctly named methods that do the wrong thing — a `paint` method that doesn't paint, a `setFont` method that doesn't set the font. The compiler only checks the signature. With a base-class contract in place, no future subclass can alter the meaning of your methods.

## Implementing DBC

The greatest benefit of using DBC may be that it forces the issue of requirements and guarantees to the forefront. Simply enumerating at design time what the input domain range is, what the boundary conditions are, and what the routine promises to deliver — or, more importantly, what it doesn't promise to deliver — is a huge leap forward in writing better software. By not stating these things, you are back to programming by coincidence.

In languages that do not support DBC in the code, putting the contract in as comments may be as far as you can go — and that is not too bad. DBC is, after all, a design technique.

### Why assertions only partially emulate DBC

- **No propagation down an inheritance hierarchy.** If you override a base class method that has a contract, the assertions that implement that contract will not be called correctly unless you duplicate them manually. You must remember to call the class invariant (and all base class invariants) manually before you exit every method. The basic problem is that the contract is not automatically enforced.
- **No built-in concept of "old" values.** If you're using assertions to enforce contracts, you must add code to the precondition to save any information you'll want to use in the postcondition.
- **The runtime system and libraries are not designed to support contracts**, so those calls are not checked. This is a big loss, because it is often at the boundary between your code and the libraries it uses that the most problems are detected.

### Language support

Languages with built-in DBC support check pre- and postconditions automatically in the compiler and runtime system; you get the greatest benefit because the whole code base — libraries included — must honour its contracts.

For languages without it, use a contract library or preprocessor that expands contract annotations into verifying code. Preprocessors aren't as good as a built-in facility: they can be messy to integrate, and other libraries you use won't have contracts. But when a problem is discovered this way — especially one you would never have found — it is almost like magic.

## Other uses of invariants

### Loop invariants

Getting the boundary conditions right on a nontrivial loop can be problematic. Loops are subject to the banana problem (I know how to spell "banana," but I don't know when to stop), fencepost errors (not knowing whether to count the fenceposts or the spaces between them), and the ubiquitous "off by one" error.

A loop invariant is a statement of the eventual goal of a loop, generalised so that it is also valid before the loop executes and on each iteration through the loop. Think of it as a kind of miniature contract.

```
int m = arr[0];   // example assumes arr.length > 0
int i = 1;

// Loop invariant: m = max(arr[0:i-1])
while (i < arr.length) {
    m = Math.max(m, arr[i]);
    i = i + 1;
}
```

The invariant must be true before the loop runs, and the body of the loop must ensure that it remains true as the loop executes. In this way we know that the invariant also holds when the loop terminates, and therefore that our result is valid. Loop invariants can be coded explicitly as assertions, but they are also useful as design and documentation tools.

### Semantic invariants

Use semantic invariants to express inviolate requirements — a kind of "philosophical contract".

A debit card transaction switch had a major requirement: the user of a debit card should never have the same transaction applied to their account twice. In other words, no matter what sort of failure mode might happen, the error should be on the side of not processing a transaction rather than processing a duplicate transaction.

This simple law, driven directly from the requirements, proved very helpful in sorting out complex error recovery scenarios, and guided the detailed design and implementation in many areas.

Be sure not to confuse requirements that are fixed, inviolate laws with those that are merely policies that might change with a new management regime. That is why we use the term *semantic* invariants — it must be central to the very meaning of a thing, and not subject to the whims of policy (which is what more dynamic business rules are for).

When you find a requirement that qualifies, make sure it becomes a well-known part of whatever documentation you are producing — whether it is a bulleted list in the requirements document or just a big note on the common whiteboard that everyone sees. State it clearly and unambiguously. For the debit card example: `ERR IN FAVOR OF THE CONSUMER.` It is our contract with all users of the system, our guarantee of behaviour.

## Dynamic contracts and agents

Contracts need not be fixed, immutable specifications. Autonomous agents are free to reject requests they do not want to honour, and to renegotiate the contract: "I can't provide that, but if you give me this, then I might provide something else." Any system that relies on agent technology has a critical dependence on contractual arrangements — even if they are dynamically generated.

But if we can't use contracts by hand, we won't be able to use them automatically. So next time you design a piece of software, design its contract as well.

## Source

- Design by Contract (DBC, preconditions, postconditions, class invariants) — Ch4 §Design by Contract; Tip 31
- DBC and Constant Parameters — Ch4 §Design by Contract
- Who's responsible? — Ch4 §Design by Contract
- Inheritance, polymorphism and the Liskov Substitution Principle — Ch4 §Design by Contract; Tip 31
- Implementing DBC; Assertions; Language Support — Ch4 §Design by Contract
- DBC and Crashing Early — Ch4 §Design by Contract; Tip 32
- Loop Invariants; Semantic Invariants — Ch4 §Design by Contract
- Dynamic Contracts and Agents — Ch4 §Design by Contract
- You Can't Write Perfect Software — Ch4 §Pragmatic Paranoia; Tip 30
