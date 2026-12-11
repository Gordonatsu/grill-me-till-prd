# Prototypes and Post-it Notes

Many different industries use prototypes to try out specific ideas; prototyping is much cheaper than full-scale production. Car makers build many different prototypes of a new car design, each to test a specific aspect — aerodynamics, styling, structural characteristics. A clay model for wind tunnel testing; balsa wood and duct tape for the art department.

We build software prototypes in the same fashion, and for the same reasons — **to analyse and expose risk, and to offer chances for correction at a greatly reduced cost.**

## Prototypes are not always code

We tend to think of prototypes as code-based, but they don't have to be.

- **Post-it notes** are great for prototyping dynamic things such as workflow and application logic.
- A user interface can be prototyped as a drawing on a whiteboard, as a nonfunctional mock-up drawn with a design tool, or with an interface builder.

Prototypes are designed to answer just a few questions, so they are much cheaper and faster to develop than applications that go into production. The code can ignore unimportant details — unimportant to you at the moment, but probably very important to the user later on. If you are prototyping a GUI, you can get away with incorrect results or data. If you are investigating computational or performance aspects, you can get away with a pretty poor GUI, or no GUI at all.

**But** if you find yourself in an environment where you cannot give up the details, ask yourself if you are really building a prototype at all. Perhaps a tracer bullet style of development would be more appropriate.

**Prototype to Learn** (Tip 16). Prototyping is a learning experience. Its value lies not in the code produced, but in the lessons learned. That's really the point of prototyping.

## Things to prototype

Anything that carries risk. Anything that hasn't been tried before, or that is absolutely critical to the final system. Anything unproven, experimental, or doubtful. Anything you aren't comfortable with.

- Architecture
- New functionality in an existing system
- Structure or contents of external data
- Third-party tools or components
- Performance issues
- User interface design

## How to use prototypes — what details can you ignore?

- **Correctness.** You may be able to use dummy data where appropriate.
- **Completeness.** The prototype may function only in a very limited sense, perhaps with only one preselected piece of input data and one menu item.
- **Robustness.** Error checking is likely to be incomplete or missing entirely. If you stray from the predefined path, the prototype may crash and burn in a glorious display of pyrotechnics. That's okay.
- **Style.** Prototype code probably doesn't have much in the way of comments or documentation. You may produce reams of documentation as a result of your experience with the prototype, but comparatively very little on the prototype system itself.

Since a prototype should gloss over details and focus on specific aspects of the system, you may want to implement it in a very high-level language — higher than the rest of the project. A high-level scripting language lets you defer many details, including specifying data types, and still produce a functional, albeit incomplete or slow, piece of code.

**Exception:** if you are investigating absolute (rather than relative) performance, you will need to stick to a language that is close in performance to the target language.

Scripting languages also work well as "glue" to combine low-level pieces into new combinations — binding together low-level libraries by hand or automatically with a binding generator, so you can rapidly assemble existing components into new configurations to see how things work.

## Prototyping architecture

Many prototypes are constructed to model the entire system under consideration. As opposed to tracer bullets, none of the individual modules in the prototype system need to be particularly functional. In fact, you may not even need to code in order to prototype architecture — you can prototype on a whiteboard, with Post-it notes or index cards.

What you are looking for is how the system hangs together as a whole, deferring details. Specific areas to look for:

- Are the responsibilities of the major components well defined and appropriate?
- Are the collaborations between major components well defined?
- Is coupling minimized?
- Can you identify potential sources of duplication?
- Are interface definitions and constraints acceptable?
- Does every module have an access path to the data it needs during execution? Does it have that access when it needs it?

**This last item tends to generate the most surprises and the most valuable results from the prototyping experience.**

## How not to use prototypes

Before you embark on any code-based prototyping, make sure that everyone understands that you are writing disposable code.

- Prototypes can be deceptively attractive to people who don't know that they are just prototypes. You must make it very clear that this code is **disposable, incomplete, and unable to be completed**.
- It is easy to become misled by the apparent completeness of a demonstrated prototype, and project sponsors or management may insist on deploying the prototype (or its progeny) if you don't set the right expectations. Remind them that you can build a great prototype of a new car out of balsa wood and duct tape, but you wouldn't try to drive it in rush-hour traffic.
- If you feel there is a strong possibility in your environment or culture that the purpose of prototype code may be misinterpreted, you may be better off with the tracer bullet approach. You'll end up with a solid framework on which to base future development.

When used properly, a prototype can save you huge amounts of time, money, pain and suffering by identifying and correcting potential problem spots early in the development cycle — the time when fixing mistakes is both cheap and easy.

## Procedure

1. **Write down the questions.** A prototype is designed to answer just a few. If you cannot list them, you are not prototyping; you are building.
2. **Choose the cheapest material that can answer them** — whiteboard, Post-it notes, index cards, a mock-up, a script, or a spike in a high-level language.
3. **Announce, in writing, that it is disposable** — before you write a line of code, and again when you demo it.
4. **Ignore correctness, completeness, robustness and style** in proportion to how little they bear on the questions.
5. **Record the lessons**, not the code. The lessons are the deliverable.
6. **Delete it.** If it must live on, it is a tracer bullet and must be rewritten to production standard.

## Source

- Prototypes and Post-it Notes; Prototype to Learn — Ch2 §Prototypes and Post-it Notes; Tip 16
- Things to Prototype — Ch2 §Prototypes and Post-it Notes; Tip 16
- How to Use Prototypes — Ch2 §Prototypes and Post-it Notes
- Prototyping Architecture — Ch2 §Prototypes and Post-it Notes
- How Not to Use Prototypes — Ch2 §Prototypes and Post-it Notes
- Tracer Code versus Prototyping — Ch2 §Tracer Bullets; Tip 16
