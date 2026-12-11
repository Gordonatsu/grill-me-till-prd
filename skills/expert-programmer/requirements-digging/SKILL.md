---
name: requirements-digging
description: Dig requirements out from under assumptions, policy and politics instead of gathering them; separate need from policy, design and user interface; keep a project glossary; find the real constraints rather than thinking outside the box; know when to start and when to stop specifying; and stay sceptical of formal methods and expensive tools. Reach for it before a project starts, when a requirement keeps changing, when a problem looks impossible, or when a method is being sold as the answer.
disable-model-invocation: true
---

# Requirements, Constraints and Method

The work that happens before the first line of code decides most of what the
code will cost. This skill covers the four things that go wrong there:
requirements that are really policy, puzzles that are really misread
constraints, specification that has turned into a security blanket, and
methods that have been adopted without judgment.

## 1. Dig, don't gather

**Don't Gather Requirements—Dig for Them** (Tip 51).

"Gathering" implies the requirements are lying on the ground waiting to be
picked up. They are not. They are buried under layers of assumptions,
misconceptions and politics.

**A requirement is a statement of something that needs to be accomplished.**
Everything else you are handed is a candidate for one of three other buckets:
policy, design, or interface.

| What you were told | What it actually is | What to write instead |
|---|---|---|
| "Only an employee's supervisors and the personnel department may view that employee's records" | Business policy wearing the costume of a requirement | "Only authorized users may access an employee record" — and document the policy separately, hyperlinked to it |
| "We need a list box to select the loan term" | Possibly an example, possibly a requirement | Ask. If the users must have a list box, it is a requirement; if they are describing the ability to choose, it is not |
| "The system must let you choose a loan term" | A requirement | Keep it as is |

The distinction is not pedantry. Code written against "only personnel may view
an employee record" hardwires an explicit test at every access point; code
written against "only authorized users may access an employee record" produces
an access-control system, and when policy changes — it will — only metadata
moves. **Digging for requirements this way naturally leads to a system that is
well factored to support metadata.**

**Find the reason, not just the current practice.** It matters more why users
do a thing than how they do it today. Your development has to solve their
business problem, not merely satisfy their stated requirement. Document the
reasons behind requirements — that record is what your team will use to make
daily implementation decisions.

## 2. Become a user

**Work with a User to Think Like a User** (Tip 52).

The cheapest requirements technique is also the least used. Writing a system
for the help desk? Spend a couple of days monitoring the phones beside an
experienced support person. Automating manual stock control? Work in the
warehouse for a week.

Management and workers occupy different worlds: management will describe one
process, and the floor runs a different one. That gap takes time to assimilate,
which is why a week is not long. The ask also buys something no interview
does — it builds trust and establishes a basis for communication with your
users. Just don't get in the way.

Requirements mining is also when you start building rapport and learning what
your users hope for from the system. Their expectations are a requirement
whether or not anyone wrote them down.

## 3. Write for a wide audience

The audience for a requirements document is developers, end users *and*
project sponsors. One document has to serve all three.

**Use cases** (Ivar Jacobson) describe a particular use of the system — not in
terms of user interface, but abstractly. Jacobson's book was vague on detail,
so treat the format as unsettled rather than settled: formal or informal, prose
or structured, and what level of detail is right for this audience.

**Use a template as an aide-mémoire, not as law.** Alistair Cockburn's
goal-driven templates make sure you capture what a use case needs: performance
characteristics, other involved parties, priority, frequency, and the errors
and exceptions that can crop up (the "nonfunctional requirements"). It is also
where user asides get recorded — "oh, except if we get a xxx condition, then
we have to do yyy instead." The template doubles as a ready-made agenda for
meetings with your users.

**Structure them hierarchically.** More detailed use cases nest inside
higher-level ones: *post debit* and *post credit* both elaborate *post
transaction*. True use cases are textual descriptions with a hierarchy and
cross-links; they can hyperlink to each other and nest inside each other.

**Don't be a slave to notation.** Use whatever communicates best with your
audience. UML activity diagrams can capture workflow, and conceptual-level
class diagrams are sometimes useful for modelling the business — but a stick
figure diagram cannot carry information this dense. If the picture is the whole
specification, the users are not reading the specification.

## 4. Overspecifying is the failure mode

**Requirements are not architecture. Requirements are not design, nor are they
the user interface. Requirements are need.**

Good requirements documents stay abstract: the simplest statement that
accurately reflects the business need. That is not permission to be vague.
Capture the underlying **semantic invariants** as requirements, and document
the specific or current work practices as **policy**.

## 5. Abstractions live longer than details

**Abstractions Live Longer than Details** (Tip 53).

The Year 2000 problem is blamed on programmers saving bytes. It was not their
doing, and it was not really a memory issue. It came from two causes: a failure
to see beyond current business practice, and a violation of DRY. Businesses
used two-digit years long before computers; the earliest applications simply
automated the existing practice and repeated the mistake. Even with two-digit
input, reporting and storage, there should have been an abstraction of a DATE
that *knew* the two digits were an abbreviation.

"Seeing further" does not mean predicting the future. It means being able to
write this kind of statement:

> The system makes active use of an abstraction of DATEs. The system will
> implement DATE services, such as formatting, storage, and math operations,
> consistently and universally.

The requirements need only say that dates are used, hint that math may be done
on them, and say they will be stored. Those are genuine requirements for a DATE
module or class.

## 6. Track requirements growth

Feature bloat, creeping featurism, requirements creep — this is the boiled-frog
syndrome, and the literature has metrics for almost everything except the thing
that matters here. Bugs reported and fixed, defect density, cohesion, coupling,
function points, lines of code: all tracked. Very few projects track
requirements actively, so they cannot report on changes of scope — who
requested a feature, who approved it, how many requests were approved in total.

**The key to managing requirements growth is to point out each new feature's
impact on the schedule to the project sponsors.** When a project is a year late
and accusations start flying, an accurate record of how and when scope grew is
the only defence that works. Without it, "just one more feature" sounds like one
feature; with it, it is the fifteenth new feature added this month.

## 7. Keep a project glossary

**Use a Project Glossary** (Tip 54).

As soon as requirements discussion starts, users and domain experts will use
terms with specific meanings — they may distinguish a "client" from a
"customer". Neither word can then be used casually in the system.

Create and maintain one place that defines all the project's specific terms and
vocabulary. Every participant, from end users to support staff, uses it. That
means it has to be widely accessible, which is an argument for web-based
documentation.

It is very hard to succeed on a project where users and developers refer to the
same thing by different names — or, worse, refer to different things by the
same name.

## 8. Get the word out

Publish requirements as a hypertext document rather than a binder. A diverse
audience can each take what they need: sponsors cruise at a high level of
abstraction to check that business objectives are met, programmers follow
hyperlinks down to increasing levels of detail, even to definitions and
engineering specifications.

This also avoids the two-inch-thick binder entitled *Requirements Analysis* that
no one ever reads and that is out of date the instant ink hits paper. If it's
on the web, the programmers may even read it.

## 9. Find the box

**Don't Think Outside the Box—Find the Box** (Tip 55).

"Thinking outside the box" is the wrong instruction. If the box is the boundary
of constraints and conditions, the trick is to *find* the box — which may be
considerably larger than you think.

When a problem looks impossible, separate the real constraints from the
imagined ones. Absolute constraints must be honoured, however distasteful or
stupid they look. Some apparent constraints are not constraints at all: the bar
trick is to drink beer out of a sealed champagne bottle by turning it upside
down and pouring into the hollow in the base. Many software problems are just as
sneaky.

**The procedure:**

1. Enumerate every avenue available to you. Dismiss nothing, however unusable or
   stupid it sounds.
2. For each one, state why it cannot be taken. Then ask: are you sure? Can you
   prove it?
3. Categorise and prioritise the constraints, most restrictive first — a
   woodworker cuts the longest pieces first and fits the rest into what
   remains.

The Trojan horse was a novel solution to an intractable problem; "through the
front door" was dismissed as suicide.

## 10. Ask whether there is an easier way

When a problem feels much harder than it should, step back and ask:

- Is there an easier way?
- Are you trying to solve the right problem, or have you been distracted by a
  peripheral technicality?
- Why is this thing a problem?
- What is it that's making it so hard to solve?
- Does it have to be done this way?
- Does it have to be done at all?

Often a reinterpretation of the requirements makes a whole set of problems
disappear, like cutting the Gordian knot. All you need are the real
constraints, the misleading constraints, and the wisdom to know the difference.

## 11. Listen to nagging doubts

**Listen to Nagging Doubts—Start When You're Ready** (Tip 56).

If you sit down to type and there is a nagging doubt in your mind, heed it. You
have spent your whole career trying things and seeing what worked; that
feedback trained something. You may not be able to name what is wrong — give it
time and the doubt usually crystallises into something addressable. Software
development is still not a science; let your instincts contribute.

**How to tell doubt from procrastination:** start a prototype of the area you
think will be difficult.

| What happens | What it means | What to do |
|---|---|---|
| You quickly feel you are wasting your time; the work is boring | The reluctance was just the fear of committing to start | Abandon the prototype and hack into the real development |
| A basic premise turns out to be wrong, and you see how to put it right | Your instincts were right | Abandon the prototype and launch into the project proper — you have just saved the team weeks |

Remember *why* you started the prototype. The failure mode is finding yourself
several weeks into serious development before recalling that this began as a
prototype.

## 12. The specification trap

**Some Things Are Better Done than Described** (Tip 57).

Specification takes a requirement and reduces it to the point where a
programmer's skill can take over. It is an act of communication, a record for
the programmers who will maintain the code later, and an agreement with the
user — an implicit contract that the final system will match the requirement.
That is a real responsibility, and it is why designers find it hard to stop.

**Three reasons stopping is right:**

1. **No specification captures everything.** The average user does not know
   exactly what they need going in. They may sign off on your 200-page
   document, and you can guarantee that once they see the running system you
   will be inundated with change requests. Even formal methods need a human to
   explain the notation to the end users, so the interpretation is still there.
2. **Natural language is not up to the job.** Every diagramming technique and
   formal method still relies on natural-language expressions of the operations
   to be performed — which is why contracts bend language into unnatural shapes.
   Try writing a short description of how to tie a bow in a shoelace; you will
   give up around "now roll your thumb and forefinger so that the free end
   passes under and inside the left lace…". Most of us tie our shoes without
   conscious thought.
3. **The straightjacket effect.** A design that leaves the coder no room for
   interpretation robs the effort of skill and art. Options often become
   apparent only *during* coding — "because of the way I coded this routine, I
   could add this functionality almost for free", or "the spec says do it this
   way, but I could get an almost identical result in half the time another
   way." You should not just hack the change in, but you would never have
   spotted the opportunity under an overly prescriptive design.

**This is not an argument against specifications.** Detailed specs are
sometimes demanded — contractual reasons, the environment, the nature of the
product. They are clearly appropriate for life-critical systems, and they should
be produced for interfaces and libraries used by others: when your entire
output is a set of routine calls, those calls had better be well specified. Just
know that returns turn diminishing, then negative, as detail increases — and
that specs layered on specs with no implementation or prototyping underneath
make it easy to specify something that cannot be built.

**Don't fall into the specification spiral.** The longer specifications act as
security blankets protecting developers from the scary world of writing code,
the harder it becomes to start. If your team is wrapped up in warm, comfy
specifications, break them out — prototype, or consider a tracer bullet.

**Treat requirements, design and implementation as facets of one process**, not
as stages handed over a wall. Distrust environments where requirements are
gathered, specifications written, and coding starts, all in isolation. A
healthy process feeds feedback from implementation and testing back into the
specification.

## 13. Circles and arrows

**Don't Be a Slave to Formal Methods** (Tip 58).

Computing has never been short of methods — structured programming, chief
programmer teams, CASE, waterfall, spiral, Jackson, ER diagrams, Booch clouds,
OMT, Objectory, Coad/Yourdon, UML. Each gathers disciples, enjoys a period of
popularity, and is replaced. Perhaps only structured programming has had a long
life. Adopting any technique blindly, without putting it in the context of your
own practices and capabilities, is a recipe for disappointment.

**Three specific shortcomings:**

- **No real checking by the user.** Formal methods capture requirements as
  diagrams plus supporting words. Those pictures are the designers'
  understanding, and they are often meaningless to end users — so the
  designers interpret, and the "formal" check is no better than an
  old-fashioned written requirement. Where possible, show the user a prototype
  and let them play with it.
- **They encourage specialisation.** One group owns the data model, another
  the architecture, a third collects use cases. That produces poor
  communication, wasted effort, and the us-versus-them split between designers
  and coders. Prefer understanding the whole system: how the components
  interact, where the data lives, what the requirements are.
- **They cannot express dynamism.** Most combine a static object or data model
  with some event- or activity-charting mechanism. None we know of illustrates
  the kind of runtime adaptability that metadata-driven systems should have —
  and most will lead you astray, encouraging static relationships between
  objects that really should be knitted together dynamically.

**What the research says.** Robert Glass's 1999 CACM review of seven
technologies (4GLs, structured techniques, CASE tools, formal methods, clean
room, process models, object orientation) found the initial hype overblown.
Benefits appear only *after* a significant drop in productivity and quality
while the technique is adopted and its users train. Never underestimate the cost
of adopting a new tool or method; treat the first projects using it as a
learning experience.

**Should you use formal methods? Absolutely** — as one more tool in the box.
If careful analysis says you need one, embrace it, but remember who is in
charge. Extract the best from each and meld them into a set of working practices
that gets better each month. Never accept the rigid confines of a methodology
as the limits of your world.

**Don't give in to the false authority of a method.** An acre of class diagrams
and 150 use cases is still someone's fallible interpretation of requirements and
design. Try not to think about how much a tool cost when you look at its output.

**Expensive Too Do Not Produce Better Designs** (Tip 59 — reproduced as printed).
If you find a project where the philosophy is "the class diagram is the
application, the rest is mechanical coding", you are looking at a waterlogged
team and a long paddle home.

## Is it a genuine requirement?

The book's own exercise (Ch7, Exercise 42) asks which of these are probably
genuine requirements, and to restate the ones that are not. Apply the test from
sections 1 and 4 — need, policy, design, interface — rather than guessing:

| Stated | Verdict |
|---|---|
| The response time must be less than 500 ms | A genuine nonfunctional requirement |
| Dialog boxes will have a gray background | Not a requirement — user-interface detail |
| The application will be organized as front-end processes and a back-end server | Not a requirement — that is architecture |
| If a user enters non-numeric characters in a numeric field, the system will beep and not accept them | Not a requirement as stated — restate as the need (invalid numeric input is rejected), leave the beep and the mechanism to design |
| The application code and data must fit within 256kB | A constraint, not a business need — genuine only if the environment makes it absolute, in which case record it as a constraint, not as a requirement |

## References

- `references/digging-and-documenting.md` — the requirements pit in depth:
  requirement vs policy vs design, becoming a user, use cases and templates,
  overspecification, the DATE abstraction, tracking scope growth, the glossary,
  and publishing requirements as hypertext.
- `references/constraints-and-readiness.md` — real versus imagined constraints,
  the degrees-of-freedom procedure, the six easier-way questions, and telling
  nagging doubt from procrastination.
- `references/specification-and-methods.md` — what a specification is for, the
  three costs of overspecifying, where detailed specs are still right, the
  seamless process, and the case against slavery to formal methods.
