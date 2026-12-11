# Software Entropy, Good-Enough Software and Knowing When to Stop

The counterweight to refactoring. Refactoring discipline is not "always refactor"; it is "never let rot start, and never polish past the point of value."

## Software entropy

While software development is immune from almost all physical laws, entropy hits us hard. Entropy is a term from physics referring to the amount of "disorder" in a system. The laws of thermodynamics guarantee that the entropy in the universe tends toward a maximum. When disorder increases in software, programmers call it **software rot**.

Many factors contribute to software rot. The most important one seems to be the **psychology, or culture, at work on a project**. Even as a team of one, your project's psychology can be a very delicate thing. Despite the best laid plans and the best people, a project can still experience ruin and decay during its lifetime. Yet other projects, despite enormous difficulties and constant setbacks, successfully fight nature's tendency toward disorder and come out pretty well.

What makes the difference? A broken window.

### The Broken Window Theory

In inner cities, some buildings are beautiful and clean, while others are rotting hulks. Researchers in the field of crime and urban decay discovered a fascinating trigger mechanism, one that very quickly turns a clean, intact, inhabited building into a smashed and abandoned derelict.

One broken window, left unrepaired for any substantial length of time, instils in the inhabitants of the building a sense of abandonment — a sense that the powers that be don't care about the building. So another window gets broken. People start littering. Graffiti appears. Serious structural damage begins. In a relatively short space of time, the building becomes damaged beyond the owner's desire to fix it, and the sense of abandonment becomes reality.

The theory has inspired police departments to crack down on the small stuff in order to keep out the big stuff. It works: keeping on top of broken windows, graffiti and other small infractions has reduced the serious crime level.

### Don't Live with Broken Windows (Tip 4)

Don't leave "broken windows" — bad designs, wrong decisions, or poor code — unrepaired. **Fix each one as soon as it is discovered.**

**If there is insufficient time to fix it properly, then board it up.** Perhaps you can:

- Comment out the offending code
- Display a "Not Implemented" message
- Substitute dummy data instead

Take some action to prevent further damage and to show that you're on top of the situation.

Clean, functional systems deteriorate pretty quickly once windows start breaking. There are other factors that contribute to software rot, but **neglect accelerates the rot faster than any other factor.**

**The trap.** You may be thinking that no one has the time to go around cleaning up all the broken glass of a project. If you continue to think like that, then you'd better plan on getting a dumpster, or moving to another neighbourhood. Don't let entropy win.

### Putting out fires

An obscenely rich acquaintance of Andy's had a house that was immaculate — beautiful, loaded with priceless antiques and objets d'art. One day a tapestry hanging a little too close to the living room fireplace caught fire. The fire department rushed in to save the day — and his house. But before they dragged their big, dirty hoses into the house, they stopped — with the fire raging — to roll out a mat between the front door and the source of the fire. They didn't want to mess up the carpet.

A pretty extreme case, but that is the way it must be with software.

- **One broken window is all it takes to start the decline** — a badly designed piece of code, a poor management decision the team must live with for the duration of the project.
- If you find yourself working on a project with quite a few broken windows, it is all too easy to slip into the mindset of "All the rest of this code is crap, I'll just follow suit." It doesn't matter if the project has been fine up to this point.
- In the original experiment behind the theory, an abandoned car sat for a week untouched. Once a single window was broken, the car was stripped and turned upside down within hours.
- **The reverse holds:** on a team and project where the code is pristinely beautiful — cleanly written, well designed, elegant — you will likely take extra special care not to mess it up, just like the firefighters. Even if there's a fire raging (deadline, release date, trade show demo), you don't want to be the first one to make a mess.

**Test for your own project:** can you tell when a window first gets broken? What is your reaction? If it was the result of someone else's decision, or a management edict, what can you do about it?

## Good-enough software

Striving to better, oft we mar what's well. — King Lear 1.4

The real world won't let us produce much that is truly perfect, particularly not bug-free software. Time, technology and temperament all conspire against us.

However, this doesn't have to be frustrating. You can discipline yourself to write software that's **good enough** — good enough for your users, for future maintainers, for your own peace of mind. You will find that you are more productive and your users are happier. And you may well find that your programs are actually better for their shorter incubation.

**The qualification.** "Good enough" does not imply sloppy or poorly produced code. All systems must meet their users' requirements to be successful. We are simply advocating that users be given an opportunity to participate in the process of deciding when what you've produced is good enough.

### Involve your users in the trade-off

Normally you are writing software for other people. Often you'll remember to get requirements from them. **But how often do you ask them how good they want their software to be?**

- Sometimes there will be no choice. If you're working on pacemakers, the space shuttle, or a low-level library that will be widely disseminated, the requirements will be more stringent and your options more limited.
- If you're working on a brand new product, you'll have different constraints. Marketing has promises to keep, end users may have made plans based on a delivery schedule, and your company will certainly have cash-flow constraints.
- **It would be unprofessional to ignore these users' requirements simply to add new features to the program, or to polish up the code just one more time.**
- **We are not advocating panic.** It is equally unprofessional to promise impossible time scales and to cut basic engineering corners to meet a deadline.

### Make Quality a Requirements Issue (Tip 7)

**The scope and quality of the system you produce should be specified as part of that system's requirements.**

Often you'll be in situations where trade-offs are involved:

- Surprisingly, many users would rather use software with some rough edges today than wait a year for the multimedia version. Many IT departments with tight budgets would agree.
- **Great software today is often preferable to perfect software tomorrow.**
- If you give your users something to play with early, their feedback will often lead you to a better eventual solution (see Tracer Bullets).

**Procedure:** at requirements time, ask explicitly — what defect rate is acceptable, what performance is required, what is explicitly out of scope. Record the answer as a requirement, not as an aspiration.

### Know when to stop

In some ways, programming is like painting. You start with a blank canvas and certain basic raw materials. You use a combination of science, art and craft to determine what to do with them. You sketch out an overall shape, paint the underlying environment, then fill in the details. You constantly step back with a critical eye to view what you've done. Every now and then you'll throw a canvas away and start again.

But artists will tell you that all the hard work is ruined if you don't know when to stop. If you add layer upon layer, detail over detail, the painting becomes lost in the paint.

**Don't spoil a perfectly good program by overembellishment and over-refinement. Move on, and let your code stand in its own right for a while.** It may not be perfect. Don't worry: it could never be perfect.

**Test:** are you still changing code that already meets its agreed requirements? Then you are no longer engineering — you are painting over the painting. Either raise the quality bar as a requirement with the users, or stop.

### Challenge

Look at the manufacturers of the software tools and operating systems you use. Can you find any evidence that these companies are comfortable shipping software they know is not perfect? As a user, would you rather (1) wait for them to get all the bugs out, (2) have complex software and accept some bugs, or (3) opt for simpler software with fewer defects?

## Source

- Software Entropy, The Broken Window Theory, Putting Out Fires — Ch1 §Software Entropy; Tip 4
- Good-Enough Software, Involve Your Users in the Trade-Off — Ch1 §Good-Enough Software; Tip 7
- Know When to Stop — Ch1 §Good-Enough Software; Tip 7
