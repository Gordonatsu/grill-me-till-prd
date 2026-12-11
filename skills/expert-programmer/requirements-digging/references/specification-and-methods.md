# Specification and formal methods

## What a specification is for

Program specification takes a requirement and reduces it down to the point where
a programmer's skill can take over. It is an act of communication — explaining
and clarifying the world so that major ambiguities are removed.

It serves three audiences at once:

- the developer doing the initial implementation;
- future generations of programmers who will maintain and enhance the code;
- the user, as an agreement — a codification of their needs and an implicit
  contract that the final system will be in line with that requirement.

Writing a specification is quite a responsibility. The problem is that many
designers find it difficult to stop. They feel that unless every little detail
is pinned down in excruciating detail, they have not earned their daily dollar.
This is a mistake, for three reasons.

## Why over-specifying fails

### 1. No specification captures everything

It is naive to assume a specification will ever capture every detail and nuance
of a system or its requirement. In restricted problem domains formal methods can
describe a system, but they still require the designer to explain the meaning of
the notation to the end users — there is still a human interpretation in the
loop to mess things up.

Even setting interpretation aside, it is very unlikely the average user knows
going into a project exactly what they need. They may say they understand the
requirement, and they may sign off on the 200-page document you produce — but
you can guarantee that once they see the running system you will be inundated
with change requests.

### 2. Language cannot carry it

There is a problem with the expressive power of language itself. All the
diagramming techniques and formal methods still rely on natural-language
expressions of the operations to be performed. And natural language is really
not up to the job. Look at the wording of any contract: in an attempt to be
precise, lawyers bend the language in the most unnatural ways.

The book's challenge: write a short description telling someone how to tie bows
in their shoelaces. Most people give up somewhere around "now roll your thumb
and forefinger so that the free end passes under and inside the left lace…". It
is phenomenally difficult — and yet most of us tie our shoes without conscious
thought.

(There are formal techniques that attempt to express operations algebraically,
but they are rarely used in practice, and still require the analysts to explain
the meaning to the end users.)

### 3. The straightjacket effect

A design that leaves the coder no room for interpretation robs the programming
effort of any skill and art. Some would say that is for the best; they are
wrong. Often it is only during coding that certain options become apparent:

> "Look at that. Because of the particular way I coded this routine, I could
> add this additional functionality with almost no effort."

or

> "The specification says to do this, but I could achieve an almost identical
> result by doing it a different way, and I could do it in half the time."

Clearly you should not just hack in the changes — but you would not even have
spotted the opportunity if you were constrained by an overly prescriptive
design.

## When detailed specification is right

This is not an argument against generating specifications. Detailed
specifications are sometimes demanded — for contractual reasons, because of the
environment you work in, or because of the nature of the product.

- **Life-critical systems:** detailed specifications are clearly appropriate.
- **Interfaces and libraries used by others:** they should be produced. When
  your entire output is seen as a set of routine calls, those calls had better
  be well specified.

Just be aware that you reach a point of diminishing, or even negative, returns
as specifications get more and more detailed. And be careful about building
specifications layered on top of specifications with no supporting
implementation or prototyping — it is all too easy to specify something that
cannot be built.

## The specification spiral

The longer you allow specifications to be security blankets, protecting
developers from the scary world of writing code, the harder it will be to move
on to hacking out code. Don't fall into this spiral: at some point, you need to
start coding. If you find your team all wrapped up in warm, comfy
specifications, break them out. Look at prototyping, or consider a tracer
bullet development.

## A seamless process

As a Pragmatic Programmer, view requirements gathering, design and
implementation as different facets of the same process — the delivery of a
quality system.

**Distrust environments where requirements are gathered, specifications are
written, and then coding starts, all in isolation.** Instead adopt a seamless
approach: specification and implementation are simply different aspects of the
same attempt to capture and codify a requirement. Each should flow directly into
the next, with no artificial boundaries. A healthy development process
encourages feedback from implementation and testing into the specification
process.

## Circles and arrows

From structured programming, through chief programmer teams, CASE tools,
waterfall development, the spiral model, Jackson, ER diagrams, Booch clouds,
OMT, Objectory and Coad/Yourdon, to UML, computing has never been short of
methods intended to make programming more like engineering. Each gathers its
disciples, each enjoys a period of popularity, and each is replaced by the next.
Of all of them, perhaps only structured programming has enjoyed a long life.

Yet some developers, adrift in a sea of sinking projects, keep clinging to the
latest fad as shipwreck victims latch onto passing driftwood. As each new piece
floats by they swim over, hoping it will be better. At the end of the day, it
does not matter how good the flotsam is — the developers are still aimlessly
adrift.

Blindly adopting any technique without putting it into the context of your
development practices and capabilities is a recipe for disappointment.

### Shortcoming 1 — no real check by the user

Most formal methods capture requirements with a combination of diagrams and
supporting words. Those pictures represent the designers' understanding of the
requirements. In many cases the diagrams are meaningless to the end users, so
the designers have to interpret them. There is therefore no real formal
checking of the requirements by the actual user of the system — everything
rests on the designers' explanations, just as with old-fashioned written
requirements. Capturing requirements this way has some benefit, but where
possible, **show the user a prototype and let them play with it.**

### Shortcoming 2 — specialisation

Formal methods seem to encourage specialisation: one group works on the data
model, another on the architecture, while requirements gatherers collect use
cases. This leads to poor communication and wasted effort, and tends to fall
back into the us-versus-them mentality of designers against coders.

Prefer to understand the whole of the system you are working on. It may not be
possible to have an in-depth grasp of every aspect, but you should know how the
components interact, where the data lives, and what the requirements are.

### Shortcoming 3 — no dynamism

The book favours adaptable, dynamic systems using metadata to change the
character of applications at runtime. Most formal methods combine a static
object or data model with some kind of event- or activity-charting mechanism,
and none encountered could illustrate that kind of dynamism. In fact most formal
methods will lead you astray, encouraging you to set up static relationships
between objects that really should be knitted together dynamically.

## Do methods pay off?

Robert Glass's 1999 CACM article reviews research into productivity and quality
gains from seven software development technologies: 4GLs, structured
techniques, CASE tools, formal methods, clean room methodology, process models
and object orientation.

His finding: the initial hype around all of these was overblown. Although there
is an indication that some methods have benefits, those benefits start to
manifest only **after a significant productivity and quality drop** while the
technique is adopted and its users train themselves.

Never underestimate the cost of adopting new tools and methods. Be prepared to
treat the first projects using these techniques as a learning experience.

## Should we use formal methods?

**Absolutely.** But always remember that formal development methods are just
one more tool in the toolbox. If, after careful analysis, you feel you need a
formal method, embrace it — but remember who is in charge.

Never become a slave to a methodology: circles and arrows make poor masters.
Pragmatic Programmers look at methodologies critically, then extract the best
from each and meld them into a set of working practices that gets better each
month. Work constantly to refine and improve your processes. Never accept the
rigid confines of a methodology as the limits of your world.

**Don't give in to the false authority of a method.** People may walk into
meetings with an acre of class diagrams and 150 use cases, but all that paper is
still just their fallible interpretation of requirements and design. Try not to
think about how much a tool cost when you look at its output.

If you come across a project where the philosophy is "the class diagram is the
application, the rest is mechanical coding", you know you are looking at a
waterlogged project team and a long paddle home.

## Cross-references the section gives

The Specification Trap → Tracer Bullets. Circles and Arrows → The Requirements
Pit.

## Source

- The Specification Trap — Ch7 §The Specification Trap; Tip 57
- Circles and Arrows — Ch7 §Circles and Arrows; Tip 58
- Do Methods Pay Off?; Should We Use Formal Methods? — Ch7 §Circles and Arrows; Tip 59
