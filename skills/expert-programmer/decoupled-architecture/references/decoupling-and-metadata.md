# Decoupling and Metadata

## Decoupling and the Law of Demeter

Good fences make good neighbors. — Robert Frost, "Mending Wall"

"Shy" works two ways: don't reveal yourself to others, and don't interact with too many people.

Spies, dissidents and revolutionaries are often organised into small groups called cells. Although individuals in each cell may know each other, they have no knowledge of those in other cells. If one cell is discovered, no amount of truth serum will reveal the names of others outside the cell. Eliminating interactions between cells protects everyone.

Apply the same principle to coding: organise your code into cells (modules) and limit the interaction between them. If one module gets compromised and has to be replaced, the other modules should be able to carry on.

### Minimise coupling

What's wrong with having modules that know about each other? Nothing in principle — we don't need to be as paranoid as spies. However, you do need to be careful about how many other modules you interact with and, more importantly, **how you came to interact with them**.

**The general contractor model.** Suppose you are remodelling your house. A typical arrangement involves a general contractor. You hire the contractor to get the work done, but the contractor may or may not do the construction personally; the work may be offered to various subcontractors. As the client, you are not involved in dealing with the subcontractors directly — the general contractor assumes that set of headaches on your behalf.

Follow the same model in software. When you ask an object for a particular service, you want the service performed on your behalf. **You do not want the object to give you a third-party object that you have to deal with to get the required service.**

**Worked example — plotting recorder data.** You are writing a class that generates a graph of scientific recorder data. Data recorders are spread around the world; each recorder object contains a location object giving its position and time zone. You want users to select a recorder and plot its data, labelled with the correct time zone.

```java
public void plotDate(Date aDate, Selection aSelection) {
    TimeZone tz = aSelection.getRecorder().getLocation().getTimeZone();
    // ...
}
```

The plotting routine is now unnecessarily coupled to three classes — `Selection`, `Recorder` and `Location`. This style dramatically increases the number of classes on which your class depends. **Why is that bad? It increases the risk that an unrelated change somewhere else in the system will affect your code.** If Fred makes a change to `Location` such that it no longer directly contains a `TimeZone`, you have to change your code as well.

Rather than digging through a hierarchy yourself, just ask for what you need directly:

```java
public void plotDate(Date aDate, TimeZone aTz) {
    // ...
}

plotDate(someDate, someSelection.getTimeZone());
```

Add a method to `Selection` to get the time zone on your behalf. The plotting routine doesn't care whether the time zone comes from the `Recorder` directly, from some contained object within `Recorder`, or whether `Selection` makes up a different time zone entirely. The selection routine, in turn, should probably just ask the recorder for its time zone, leaving it up to the recorder to get it from its contained `Location` object.

### Symptoms of a combinatorial explosion

Traversing relationships between objects directly can quickly lead to a combinatorial explosion of dependency relationships. If n objects all know about each other, then a change to just one object can result in the other n−1 objects needing changes.

You can see symptoms in a number of ways:

1. Large projects where the command to link a unit test is longer than the test program itself.
2. "Simple" changes to one module that propagate through unrelated modules in the system.
3. Developers who are afraid to change code because they aren't sure what might be affected.

Systems with many unnecessary dependencies are very hard and expensive to maintain, and tend to be highly unstable.

### The Law of Demeter for functions

The Law of Demeter for functions attempts to minimise coupling between modules in any given program. **It tries to prevent you from reaching into an object to gain access to a third object's methods.**

By writing "shy" code that honours the Law of Demeter as much as possible, we achieve our objective.

**Minimize Coupling Between Modules** (Tip 36).

**Practice — judge each call against the law.** A method may call methods on:

- itself
- its parameters
- objects it creates itself
- objects held directly in its own instance variables

It may not call methods on objects it reached by navigating through one of the above.

**Exercises from the book.** Determine whether each of these calls is allowed under the Law of Demeter:

```java
public void showBalance(BankAccount acct) {
    Money amt = acct.getBalance();
    printToScreen(amt.printFormat());
}
```

```java
public class Colada {
    private Blender myBlender;
    private Vector  myStuff;
    public Colada() {
        myBlender = new Blender();
        myStuff   = new Vector();
    }
    private void doSomething() {
        myBlender.addIngredients(myStuff.elements());
    }
}
```

```cpp
void processTransaction(BankAccount acct, int) {
    Person *who;
    Money amt;

    amt.setValue(123.45);
    acct.setBalance(amt);
    who = acct.getOwner();
    markWorkflow(who->name(), SET_BALANCE);
}
```

### Does it really make a difference?

Studies have shown that classes with larger **response sets** are more prone to error than classes with smaller response sets. A response set is defined to be the number of functions directly invoked by methods of the class.

Because following the Law of Demeter reduces the size of the response set in the calling class, classes designed in this way will tend to have fewer errors.

**The cost.** Using the Law of Demeter will make your code more adaptable and robust, but at a cost: as a "general contractor," your module must delegate and manage any and all subcontractors directly, without involving clients of your module. In practice this means writing a large number of wrapper methods that simply forward the request on to a delegate. These wrapper methods impose both a runtime cost and a space overhead, which may be significant — even prohibitive — in some applications.

**Balancing the trade-off.** As with any technique, balance the pros and cons for your particular application. In database schema design it is common practice to denormalise the schema for a performance improvement: to violate the rules of normalisation in exchange for speed. A similar trade-off can be made here. By reversing the Law of Demeter and tightly coupling several modules, you may realise an important performance gain. **As long as it is well known and acceptable for those modules to be coupled, your design is fine.**

**Challenge.** Writing all the methods needed to forward calls to delegated classes is boring and error prone. What are the advantages and disadvantages of writing a preprocessor that generates these calls automatically? Should this preprocessor be run only once, or should it be used as part of the build?

### Physical decoupling

This section is concerned largely with designing to keep things logically decoupled within systems. However, there is another kind of interdependence that becomes highly significant as systems grow larger: the relationships among the files, directories and libraries that make up a system.

Large projects that ignore these physical design problems wind up with build cycles measured in days, and unit tests that may drag in the entire system as support code, among other problems.

**Logical and physical design must proceed in tandem.** Undoing the damage done to a large body of code by cyclic dependencies is extremely difficult.

Otherwise, you may find yourself on the road to a brittle, inflexible future. Or no future at all.

**Exercise.** Which header is more tightly coupled to the rest of the system — one that `#include`s the date header and holds a `Date` by value, or one that forward-declares `class Date;` and holds a `Date *`? The answer is about how much of the rest of the system must be compiled and recompiled when the date type changes.

## Metaprogramming

No amount of genius can overcome a preoccupation with detail. — Levy's Eighth Law

Details mess up our pristine code — especially if they change frequently. Every time we have to go in and change the code to accommodate some change in business logic, or in the law, or in management's personal tastes of the day, we run the risk of breaking the system — of introducing a new bug.

**So: out with the details. Get them out of the code.** While we're at it, we can make our code highly configurable and "soft" — easily adaptable to changes.

### Dynamic configuration

First, make your systems highly configurable. Not just things such as screen colours and prompt text, but deeply ingrained items such as the choice of algorithms, database products, middleware technology and user-interface style.

**These items should be implemented as configuration options, not through integration or engineering.**

**Configure, Don't Integrate** (Tip 37).

Use metadata to describe configuration options for an application: tuning parameters, user preferences, the installation directory, and so on.

**What exactly is metadata?** Strictly speaking, metadata is data about data. The most common example is probably a database schema or data dictionary. A schema contains data that describes fields in terms of names, storage lengths and other attributes. You should be able to access and manipulate this information just as you would any other data in the database.

We use the term in its broadest sense. **Metadata is any data that describes the application — how it should run, what resources it should use, and so on. Typically, metadata is accessed and used at runtime, not at compile time.**

You use metadata all the time — at least your programs do. Click the option to hide the toolbar on your browser, and the browser stores that preference, as metadata, in some sort of internal database. That database might be in a proprietary format, or might use a standard mechanism: an initialisation file, entries in a system registry, application default files, property files. In all of these environments, you specify a key to retrieve a value. More powerful and flexible implementations of metadata use an embedded scripting language.

Metadata formats can evolve in sophistication — simple key/value pairs at one stage, a small scripting syntax at another:

```
SHOW_TOOLBAR: False
```

```
user_pref("custtoolbar.Browser.Navigation_Toolbar.open", false);
```

### Metadata-driven applications

Go beyond using metadata for simple preferences. Configure and drive the application via metadata as much as possible. The goal is to **think declaratively** — specifying what is to be done, not how — and create highly dynamic and adaptable programs.

Adopt the general rule: **program for the general case, and put the specifics somewhere else — outside the compiled code base.**

**Put Abstractions in Code Details in Metadata** (Tip 38).

Benefits:

- It forces you to decouple your design, which results in a more flexible and adaptable program.
- It forces you to create a more robust, abstract design by deferring details — deferring them all the way out of the program.
- You can customise the application without recompiling it. You can also use this level of customisation to provide easy work-arounds for critical bugs in live production systems.
- Metadata can be expressed in a manner that's much closer to the problem domain than a general-purpose programming language might be.
- You may even be able to implement several different projects using the same application engine, but with different metadata.

**We want to defer definition of most details until the last moment, and leave the details as soft — as easy to change — as we can.** By crafting a solution that allows us to make changes quickly, we stand a better chance of coping with the flood of directional shifts that swamp many projects.

### Business logic

So you have made the choice of database engine a configuration option, and provided metadata to determine the user-interface style. Can we do more? Definitely.

**Because business policy and rules are more likely to change than any other aspect of the project, it makes sense to maintain them in a very flexible format.**

- Your purchasing application may include various corporate policies — maybe you pay small suppliers in 45 days and large ones in 90 days. **Make the definitions of the supplier types, as well as the time periods themselves, configurable. Take the opportunity to generalise.**
- If you are writing a system with horrendous workflow requirements, where actions start and stop according to complex and changing business rules, **consider encoding them in some kind of rule-based (or expert) system embedded within your application.** That way you configure it by writing rules, not cutting code.
- Less complex logic can be expressed using a mini-language, removing the need to recompile and redeploy when the environment changes.

### When to configure

Represent configuration metadata in plain text — it makes life that much easier.

But when should a program read this configuration? Many programs scan such things only at startup, which is unfortunate: if you need to change the configuration, this forces you to restart the application. **A more flexible approach is to write programs that can reload their configuration while they're running.** This flexibility comes at a cost: it is more complex to implement.

So consider how your application will be used:

- **Long-running server process** — provide some way to reread and apply metadata while the program is running.
- **Small client GUI application that restarts quickly** — you may not need to.

This phenomenon is not limited to application code. We have all been annoyed at operating systems that force us to reboot when we install some simple application or change an innocuous parameter.

### Cooperative configuration

We have talked about users and developers configuring dynamic applications. But what happens if you let applications configure each other — software that adapts itself to its environment? **Unplanned, spur-of-the-moment configuration of existing software is a powerful concept.**

Operating systems already configure themselves to hardware as they boot, and browsers update themselves with new components automatically.

Your larger applications probably already have issues with handling different versions of data and different releases of libraries and operating systems. Perhaps a more dynamic approach will help.

### Don't write dodo-code

Without metadata, your code is not as adaptable or flexible as it could be. Is this a bad thing? Out here in the real world, species that don't adapt die.

The dodo didn't adapt to the presence of humans and their livestock on the island of Mauritius, and quickly became extinct — the first documented extinction of a species at the hand of man.

**Don't let your project, or your career, go the way of the dodo.**

**Challenge.** For your current project, consider how much of the application might be moved out of the program itself to metadata. What would the resultant "engine" look like? Would you be able to reuse that engine in the context of a different application?

**Exercise.** Which of these would be better represented as code within a program, and which externally as metadata?

1. Communication port assignments
2. An editor's support for highlighting the syntax of various languages
3. An editor's support for different graphic devices
4. A state machine for a parser or scanner
5. Sample values and results for use in unit testing

## Source

- Decoupling and the Law of Demeter, Minimize Coupling, The Law of Demeter for Functions — Ch5 §Decoupling and the Law of Demeter; Tip 36
- Does It Really Make a Difference? — Ch5 §Decoupling and the Law of Demeter; Tip 36
- Physical Decoupling — Ch5 §Decoupling and the Law of Demeter
- Metaprogramming, Dynamic Configuration — Ch5 §Metaprogramming; Tip 37
- Metadata-Driven Applications — Ch5 §Metaprogramming; Tip 38
- Business Logic — Ch5 §Metaprogramming
- When to Configure — Ch5 §Metaprogramming
- Cooperative Configuration — Ch5 §Metaprogramming
- Don't Write Dodo-Code — Ch5 §Metaprogramming
