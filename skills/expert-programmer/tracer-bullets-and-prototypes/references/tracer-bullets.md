# Tracer Bullets

## The analogy

There are two ways to fire a machine gun in the dark.

**Dead reckoning.** Find out exactly where your target is (range, elevation, azimuth). Determine the environmental conditions — temperature, humidity, air pressure, wind. Determine the precise specifications of the cartridges and bullets and their interactions with the actual gun. Use tables or a firing computer to calculate the exact bearing and elevation of the barrel. If everything works exactly as specified, your tables are correct, and the environment doesn't change, your bullets should land close to their target.

**Tracer bullets.** Tracer bullets are loaded at intervals on the ammo belt alongside regular ammunition. When they're fired, their phosphorus ignites and leaves a pyrotechnic trail from the gun to whatever they hit. If the tracers are hitting the target, then so are the regular bullets.

Tracer bullets are preferred to the labour of calculation. The feedback is immediate, and because they operate in the same environment as the real ammunition, external effects are minimized.

## When to use tracer code

The analogy applies to new projects, particularly when you are building something that hasn't been built before. Like the gunners, you are trying to hit a target in the dark:

- Your users have never seen a system like this before, so their requirements may be vague.
- You may be using algorithms, techniques, languages or libraries you aren't familiar with, so you face a large number of unknowns.
- Projects take time to complete, so you can pretty much guarantee the environment you are working in will change before you are done.

The classic response is to specify the system to death: produce reams of paper itemizing every requirement, tying down every unknown, constraining the environment. Fire the gun using dead reckoning. One big calculation up front, then shoot and hope.

Pragmatic Programmers prefer tracer bullets.

**Use Tracer Bullets to Find the Target** (Tip 15).

## Code that glows in the dark

Tracer bullets work because they operate in the same environment and under the same constraints as the real bullets. They get to the target fast, so the gunner gets immediate feedback. And from a practical standpoint they are a relatively cheap solution.

To get the same effect in code, look for something that gets you from a requirement to some aspect of the final system **quickly, visibly, and repeatably**.

## A worked example

A complex client-server database marketing project. Part of the requirement was the ability to specify and execute temporal queries. The servers were a range of relational and specialised databases. The client GUI used a set of C libraries to provide an interface to the servers. The user's query was stored on the server in a Lisp-like notation before being converted to optimized SQL just prior to execution. There were many unknowns and many different environments, and no one was too sure how the GUI should behave.

This was a great opportunity to use tracer code:

1. Develop the framework for the front end.
2. Develop libraries for representing the queries.
3. Develop a structure for converting a stored query into a database-specific query.
4. Put it all together and check that it works.

For that initial build, all the application could do was submit a query that listed all the rows in a table — but it proved that the UI could talk to the libraries, the libraries could serialise and unserialise a query, and the server could generate SQL from the result.

Over the following months the basic structure was gradually fleshed out, adding new functionality by augmenting each component of the tracer code in parallel. When the UI added a new query type, the library grew and the SQL generation was made more sophisticated.

**Tracer code is not disposable: you write it for keeps.** It contains all the error checking, structuring, documentation, and self-checking that any piece of production code has. It simply is not fully functional. However, once you have achieved an end-to-end connection among the components of your system, you can check how close to the target you are, adjusting if necessary. Once you're on target, adding functionality is easy.

Tracer development is consistent with the idea that a project is never finished: there will always be changes required and functions to add. It is an incremental approach.

## The conventional alternative

A heavy engineering approach: code is divided into modules, which are coded in a vacuum. Modules are combined into subassemblies, which are then further combined, until one day you have a complete application. Only then can the application as a whole be presented to the user and tested.

## The advantages

**Users get to see something working early.** If you have successfully communicated what you are doing, your users will know they are seeing something immature. They won't be disappointed by a lack of functionality; they'll be ecstatic to see some visible progress toward their system. They also get to contribute as the project progresses, increasing their buy-in. These same users will likely be the people who'll tell you how close to the target each iteration is.

**Developers build a structure to work in.** The most daunting piece of paper is the one with nothing written on it. If you have worked out all the end-to-end interactions of your application, and have embodied them in code, then your team won't need to pull as much out of thin air. This makes everyone more productive, and encourages consistency.

**You have an integration platform.** As the system is connected end-to-end, you have an environment to which you can add new pieces of code once they have been unit-tested. Rather than attempting a big-bang integration, you'll be integrating every day — often many times a day. The impact of each new change is more apparent, and the interactions are more limited, so debugging and testing are faster and more accurate.

**You have something to demonstrate.** Project sponsors and top brass have a tendency to want to see demos at the most inconvenient times. With tracer code, you'll always have something to show them.

**You have a better feel for progress.** Developers tackle use cases one by one. When one is done, they move to the next. It is far easier to measure performance and to demonstrate progress to your user. Because each individual development is smaller, you avoid creating those monolithic blocks of code that are reported as 95% complete week after week.

## Tracer bullets don't always hit their target

Tracer bullets show what you're hitting. This may not always be the target. You then adjust your aim until they're on target. That's the point.

It is the same with tracer code. You use the technique in situations where you're not 100% certain of where you're going. You shouldn't be surprised if your first couple of attempts miss: the user says "that's not what I meant," or data you need isn't available when you need it, or performance problems seem likely. Work out how to change what you've got to bring it nearer the target, and be thankful that you've used a lean development methodology.

A small body of code has low inertia — it is easy and quick to change. You'll be able to gather feedback on your application and generate a new, more accurate version faster and at less cost than with any other method. And because every major application component is represented in your tracer code, your users can be confident that what they're seeing is based on reality, not just a paper specification.

## Tracer code versus prototyping

You might think that this tracer code concept is nothing more than prototyping under an aggressive name. There is a difference.

With a prototype, you're aiming to explore specific aspects of the final system. With a true prototype, you will throw away whatever you lashed together when trying out the concept, and recode it properly using the lessons you've learned.

**Worked comparison — packing odd-sized boxes into containers.** Among other problems, the user interface needs to be intuitive and the packing algorithms are very complex.

- *Prototyping route:* prototype a user interface in a GUI tool, coding only enough to make the interface responsive to user actions; once the layout is agreed, throw it away and recode it in the target language with the business logic behind it. Separately, prototype several packing algorithms — functional tests in a high-level, forgiving language, low-level performance tests in something closer to the machine — then start again and code the algorithms in their final environment.
- *Tracer route:* build a tracer consisting of a trivial implementation of the packing algorithm (first-come, first-served) and a simple but working user interface. Once all the components are plumbed together, you have a framework to show your users and your developers. Over time you add functionality, completing stubbed routines. But the framework stays intact, and you know the system will continue to behave the way it did when your first tracer code was completed.

**The distinction, worth repeating:** prototyping generates disposable code. Tracer code is lean but complete, and forms part of the skeleton of the final system. Think of prototyping as the reconnaissance and intelligence gathering that takes place before a single tracer bullet is fired.

## Test: is this a tracer or a prototype?

- Would you be comfortable shipping this skeleton, and would you be comfortable if someone else built the rest of the system on top of it? If yes, it is a tracer.
- Are there details you deliberately left wrong — dummy data, missing error handling, no comments? Then it is a prototype, and it must be thrown away.
- Does the thing still run end to end after you delete a module? A tracer has every component represented, even if stubbed.

## Source

- Tracer Bullets; Use Tracer Bullets to Find the Target — Ch2 §Tracer Bullets; Tip 15
- Code That Glows in the Dark — Ch2 §Tracer Bullets; Tip 15
- Tracer Bullets Don't Always Hit Their Target — Ch2 §Tracer Bullets; Tip 15
- Tracer Code versus Prototyping — Ch2 §Tracer Bullets; Tip 16
