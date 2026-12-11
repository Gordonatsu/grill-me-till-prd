# Orthogonality and Reversibility

## What is orthogonality?

"Orthogonality" is a term borrowed from geometry. Two lines are orthogonal if they meet at right angles, such as the axes on a graph. In vector terms, the two lines are independent: move along one of the lines, and your position projected onto the other doesn't change.

In computing, the term signifies a kind of independence or decoupling. **Two or more things are orthogonal if changes in one do not affect any of the others.**

In a well-designed system, the database code will be orthogonal to the user interface: you can change the interface without affecting the database, and swap databases without changing the interface.

Orthogonality is a critical concept if you want to produce systems that are easy to design, build, test and extend. It is rarely taught directly — often it is an implicit feature of other methods and techniques. That is a mistake. Once you learn to apply the principle directly, you will notice an immediate improvement in the quality of systems you produce.

## A nonorthogonal system

You are on a helicopter tour of the Grand Canyon when the pilot faints, leaving you hovering 100 feet above the ground. You rationalise that the collective pitch lever controls overall lift, so lowering it slightly will start a gentle descent. But the nose drops and you start to spiral down to the left.

You are flying a system where **every control input has secondary effects.** Lower the left-hand lever and you need to add compensating backward movement to the right-hand stick and push the right pedal. But then each of these changes affects all of the other controls again. Suddenly you are juggling an unbelievably complex system, where every change impacts all the other inputs, and your workload is phenomenal.

Helicopter controls are decidedly not orthogonal.

## Eliminate Effects Between Unrelated Things (Tip 13)

Nonorthogonal systems are inherently more complex to change and control. **When components of any system are highly interdependent, there is no such thing as a local fix.**

Design components that are self-contained: independent, and with a single, well-defined purpose — cohesion. When components are isolated from one another, you know you can change one without having to worry about the rest. As long as you don't change that component's external interfaces, you can be comfortable that you won't cause problems that ripple through the entire system.

## Benefits of orthogonality

Two major benefits: **increased productivity** and **reduced risk**.

### Gain productivity

- **Changes are localised**, so development time and testing time are reduced. It is easier to write relatively small, self-contained components than a single large block of code. Simple components can be designed, coded, unit tested and then forgotten — there is no need to keep changing existing code as you add new code.
- **An orthogonal approach promotes reuse.** If components have specific, well-defined responsibilities, they can be combined with new components in ways that were not envisioned by their original implementors. The more loosely coupled your systems, the easier they are to reconfigure and reengineer.
- **Combining orthogonal components multiplies functionality.** Assume one component does M distinct things and another does N. If they are orthogonal and you combine them, the result does M × N things. If they are not orthogonal, there will be overlap, and the result will do less. You get more functionality per unit effort by combining orthogonal components.

### Reduce risk

- **Diseased sections of code are isolated.** If a module is sick, it is less likely to spread the symptoms around the rest of the system. It is also easier to slice it out and transplant in something new and healthy.
- **The resulting system is less fragile.** Make small changes and fixes to a particular area, and any problems you generate will be restricted to that area.
- **An orthogonal system will probably be better tested**, because it will be easier to design and run tests on its components.
- **You will not be as tightly tied to a particular vendor, product or platform**, because the interfaces to these third-party components will be isolated to smaller parts of the overall development.

## Applying orthogonality

### Project teams

Some project teams are efficient, with everyone knowing what to do and contributing fully; the members of other teams are constantly bickering and don't seem able to get out of each other's way.

Often this is an orthogonality issue. When teams are organised with lots of overlap, members are confused about responsibilities. **Every change needs a meeting of the entire team, because any one of them might be affected.**

There is no simple answer to organising teams into groups with well-defined responsibilities and minimal overlap. It depends partly on the project and your analysis of the areas of potential change, and partly on the people you have available.

**Starting point:** separate infrastructure from application. Each major infrastructure component — database, communications interface, middleware layer and so on — gets its own subteam. Each obvious division of application functionality is similarly divided. Then look at the people you have or plan to have, and adjust the groupings accordingly.

**The informal measure of a team's orthogonality:** see how many people need to be involved in discussing each change that is requested. **The larger the number, the less orthogonal the group.** An orthogonal team is more efficient — though subteams should still communicate constantly with each other.

### Design

Most developers are familiar with the need to design orthogonal systems, although they may use words such as *modular*, *component-based* and *layered*.

Systems should be composed of a set of cooperating modules, each of which implements functionality independent of the others. Sometimes these components are organised into **layers**, each providing a level of abstraction. This layered approach is a powerful way to design orthogonal systems:

- Because each layer uses only the abstractions provided by the layers below it, you have great flexibility in changing underlying implementations without affecting code.
- Layering reduces the risk of runaway dependencies between modules.

**The orthogonal design test.** Once you have your components mapped out, ask yourself: *If I dramatically change the requirements behind a particular function, how many modules are affected?* In an orthogonal system, the answer should be **one**.

- Moving a button on a GUI panel should not require a change in the database schema.
- Adding context-sensitive help should not change the billing subsystem.

In reality this is naive: most real-world requirements changes will affect multiple functions. But if you analyse the change in terms of functions, each functional change should still ideally affect just one module.

**Worked example.** A complex system for monitoring and controlling a heating plant originally called for a graphical user interface; the requirements then changed to add a voice response system with touch-tone telephone control of the plant. In an orthogonally designed system, you would need to change only those modules associated with the user interface — the underlying logic of controlling the plant would remain unchanged. If you structure the system carefully, you should be able to support both interfaces with the same underlying code base. Model-View-Controller works well in this situation.

**The real-world decoupling test.** Ask how decoupled your design is from changes in the real world. Are you using a telephone number as a customer identifier? What happens when the phone company reassigns area codes? **Don't rely on the properties of things you can't control.**

### Toolkits and libraries

Be careful to preserve the orthogonality of your system as you introduce third-party toolkits and libraries. Choose your technologies wisely.

**The test:** when you bring in a toolkit, or even a library from other members of your team, ask yourself whether it imposes changes on your code that shouldn't be there.

- If an object persistence scheme is transparent, then it's orthogonal.
- If it requires you to create or access objects in a special way, then it's not.

Keeping such details isolated from your code has the added benefit of making it easier to change vendors in the future.

**Worked example.** A project required a body of code to run both locally on a server machine and remotely on a client machine. One distribution mechanism required that every call to a remote method could potentially throw an exception, so a naive implementation would have to handle that exception wherever the remote classes were used. That is clearly not orthogonal: **code calling your remote classes should not have to be aware of their locations.** The alternative mechanism did not impose that restriction, so the same code could be written unaware of the classes' locations.

**Declarative metadata keeps application code orthogonal.** In most transaction-oriented systems, the application code has to delineate the start and end of each transaction. When that information is instead expressed declaratively as metadata, outside any code, the same application code can run in different transaction environments with no change.

**Aspect-oriented programming** is another twist: it lets you express in one place behaviour that would otherwise be distributed throughout your source. Logging is normally generated by sprinkling explicit calls to some log function throughout your source. With aspects, you implement logging orthogonally to the things being logged — weave the aspect in and trace messages are generated; leave it out and you see none. Either way your original source is unchanged.

### Coding

Every time you write code you run the risk of reducing the orthogonality of your application. Unless you constantly monitor not just what you are doing but also the larger context of the application, you might unintentionally duplicate functionality in some other module, or express existing knowledge twice.

Techniques for maintaining orthogonality:

- **Keep your code decoupled.** Write shy code — modules that don't reveal anything unnecessary to other modules and that don't rely on other modules' implementations. Try the Law of Demeter. **If you need to change an object's state, get the object to do it for you.** This way your code remains isolated from the other code's implementation and increases the chances that you'll remain orthogonal.
- **Avoid global data.** Every time your code references global data, it ties itself into the other components that share that data. Even globals you intend only to read can lead to trouble — for example if you suddenly need to change your code to be multithreaded. In general your code is easier to understand and maintain if you explicitly pass any required context into your modules. In object-oriented applications, context is often passed as parameters to objects' constructors. In other code, create structures containing the context and pass around references to them. **Be careful with singletons** — many people use them as a kind of global variable, and they can lead to unnecessary linkage.
- **Avoid similar functions.** Often you will come across a set of functions that all look similar — maybe they share common code at the start and end, but each has a different central algorithm. Duplicate code is a symptom of structural problems. Look at the Strategy pattern for a better implementation.

Get into the habit of being constantly critical of your code. Look for any opportunities to reorganise it to improve its structure and orthogonality. This process is called refactoring.

### Testing

An orthogonally designed and implemented system is easier to test. Because the interactions between the system's components are formalised and limited, more of the system testing can be performed at the individual module level. That is good news, because module-level (unit) testing is considerably easier to specify and perform than integration testing. Every module should have its own unit test built into its code, and these tests should be performed automatically as part of the regular build process.

**Building unit tests is itself an interesting test of orthogonality.** What does it take to build and link a unit test? Do you have to drag in a large percentage of the rest of the system just to get a test to compile or link? **If so, you've found a module that is not well decoupled from the rest of the system.**

**Bug fixing is also a good time to assess orthogonality.** When you come across a problem, assess how localised the fix is. Do you change just one module, or are the changes scattered throughout the entire system? When you make a change, does it fix everything, or do other problems mysteriously arise? Tag bug fixes when you check the code back in after testing, then run monthly reports analysing trends in the number of source files affected by each bug fix.

### Documentation

Orthogonality also applies to documentation. The axes are **content** and **presentation**. With truly orthogonal documentation, you should be able to change the appearance dramatically without changing the content. Modern word processors provide style sheets and macros that help.

## Living with orthogonality

Orthogonality is closely related to the DRY principle. With DRY you are looking to minimise duplication within a system; with orthogonality you reduce the interdependency among the system's components. Use the two together and the systems you develop will be more flexible, more understandable, and easier to debug, test and maintain.

**If you're brought into a project where people are desperately struggling to make changes, and where every change seems to cause four other things to go wrong, remember the nightmare with the helicopter. The project probably is not orthogonally designed and coded. It's time to refactor.**

### Challenges

- Consider the difference between large GUI-oriented tools typically found on desktop systems and small but combinable command line utilities used at shell prompts. Which set is more orthogonal, and why? Which is easier to use for exactly the purpose for which it was intended? Which set is easier to combine with other tools to meet new challenges?
- What impact does multiple inheritance, or implementing multiple interfaces, have on orthogonality? Is there a difference in impact between using multiple inheritance and multiple interfaces? Is there a difference between using delegation and using inheritance?
- Which is the more orthogonal design for a line-splitting class: one that takes an input stream and advances itself, or one that is constructed from a single string? Why?
- Which will lead to a more orthogonal design: modeless or modal dialog boxes?
- Procedural languages versus object technology — which results in a more orthogonal system?

## Reversibility

Nothing is more dangerous than an idea if it's the only one you have. — Emil-Auguste Chartier, 1938

Engineers prefer simple, single solutions to problems. Management tends to agree: single, easy answers fit nicely on spreadsheets and project plans.

If only the real world would cooperate. While x is 2 today, it may need to be 5 tomorrow, and 3 next week. **Nothing is forever — and if you rely heavily on some fact, you can almost guarantee that it will change.**

There is always more than one way to implement something, and there is usually more than one vendor available to provide a third-party product. If you go into a project hampered by the myopic notion that there is only one way to do it, you may be in for an unpleasant surprise.

> "But you said we'd use database XYZ! We are 85% done coding the project, we can't change now!" the programmer protested. "Sorry, but our company decided to standardize on database PDQ instead — for all projects. It's out of my hands. We'll just have to recode. All of you will be working weekends until further notice."

Changes don't have to be that Draconian, or even that immediate. But as time goes by and your project progresses, you may find yourself stuck in an untenable position.

**With every critical decision, the project team commits to a smaller target — a narrower version of reality that has fewer options.** By the time many critical decisions have been made, the target becomes so small that if it moves, or the wind changes direction, or a butterfly in Tokyo flaps its wings, you miss. And you may miss by a huge amount.

**The problem is that critical decisions aren't easily reversible.** Once you decide to use this vendor's database, or that architectural pattern, or a certain deployment model, you are committed to a course of action that cannot be undone, except at great expense.

### There Are No Final Decisions (Tip 14)

Many of the topics in this book are geared to producing flexible, adaptable software. By sticking to their recommendations — especially the DRY principle, decoupling, and use of metadata — we don't have to make as many critical, irreversible decisions.

This is a good thing, because **we don't always make the best decisions the first time around**:

- We commit to a certain technology only to discover we can't hire enough people with the necessary skills.
- We lock in a certain third-party vendor just before they get bought out by their competitor.
- Requirements, users and hardware change faster than we can get the software developed.

**Worked example — vendor swap.** Suppose you decide early in the project to use a relational database from vendor A. Much later, during performance testing, you discover the database is simply too slow, but that the object database from vendor B is faster. With most conventional projects, you'd be out of luck: calls to third-party products are entangled throughout the code. But if you really abstracted the idea of a database out — to the point where it simply provides persistence as a service — then you have the flexibility to change horses in midstream.

**Worked example — deployment swap.** Suppose the project begins as a client-server model, but late in the game marketing decides servers are too expensive for some clients and they want a stand-alone version. How hard would that be? Since it's just a deployment issue, it shouldn't take more than a few days. **If it would take longer, then you haven't thought about reversibility.** The other direction is even more interesting: what if the stand-alone product needs to be deployed in a client-server or n-tier fashion? That shouldn't be hard either.

### Flexible architecture

While many people try to keep their code flexible, you also need to think about maintaining flexibility in the areas of **architecture, deployment and vendor integration**.

- **Insulate portions of a project from changes in development language or platform.** Is the performance of the language on that platform not up to expectations? Recode the client and nothing else needs to change. Is the rules engine not flexible enough? Switch to another implementation. With such an architecture you take a hit only for the component you are replacing; the other components shouldn't be affected.
- **Portability.** Are you developing for a particular version of an operating system? How hard will it be to support other versions? If you keep decisions soft and pliable, it won't be hard at all. **If you have poor encapsulation, high coupling, and hard-coded logic or parameters in the code, it might be impossible.**
- **Deployment.** Not sure how marketing wants to deploy the system? Think about it up front and you can support a stand-alone, client-server or n-tier model just by changing a configuration file.

**Hiding third-party products.** Normally you can simply hide a third-party product behind a well-defined, abstract interface. In fact, it has always been possible on every project. But suppose you couldn't isolate it that cleanly — what if you had to sprinkle certain statements liberally throughout the code? **Put that requirement in metadata, and use some automatic mechanism, such as aspects, to insert the necessary statements into the code itself. Whatever mechanism you use, make it reversible. If something is added automatically, it can be taken out automatically as well.**

No one knows what the future may hold, especially not us. So enable your code to rock-n-roll: to "rock on" when it can, to roll with the punches when it must.

### Challenge — Schrödinger's cats

Think of code evolution as a box full of Schrödinger's cats: every decision results in a different version of the future. **How many possible futures can your code support? Which ones are more likely? How hard will it be to support them when the time comes?**

## Source

- Orthogonality, What Is Orthogonality?, A Nonorthogonal System — Ch2 §Orthogonality; Tip 13
- Benefits of Orthogonality: Gain Productivity, Reduce Risk — Ch2 §Orthogonality; Tip 13
- Project Teams, Design, Toolkits and Libraries, Coding, Testing, Documentation — Ch2 §Orthogonality
- Living with Orthogonality — Ch2 §Orthogonality; Tip 13
- Reversibility — Ch2 §Reversibility; Tip 14
- Flexible Architecture — Ch2 §Reversibility; Tip 14
