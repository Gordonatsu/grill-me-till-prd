# Digging and documenting requirements

## Why "gathering" is the wrong word

Many books treat requirements gathering as an early project phase. The word
implies a tribe of happy analysts foraging for nuggets of wisdom lying on the
ground while the Pastoral Symphony plays in the background — the requirements
are already there, you find them, put them in your basket, and go.

It does not work that way. Requirements rarely lie on the surface. They are
normally buried deep beneath layers of assumptions, misconceptions and politics.

## Recognising a true requirement

A requirement is a statement of something that needs to be accomplished. Clear
examples:

- An employee record may be viewed only by a nominated group of people.
- The cylinder-head temperature must not exceed the critical value, which varies
  by engine.
- The editor will highlight keywords, which will be selected depending on the
  type of file being edited.

Very few real requirements are that clear-cut, which is what makes the analysis
complex.

### Requirement, policy, implementation

Take the first example. Users may state it as "Only an employee's supervisors
and the personnel department may view that employee's records." Is that truly a
requirement? Perhaps today — but it embeds business policy in an absolute
statement, and policies change regularly, so you do not want them hardwired into
requirements.

**Recommendation:** document the policies separately from the requirement, and
hyperlink the two. Make the requirement the general statement, and give the
developers the policy as an example of the kind of thing the implementation
will need to support. Eventually the policy may end up as metadata in the
application.

The distinction has profound implications for the developers. Against "only
personnel can view an employee record", the developer codes an explicit test at
every point the application touches those files. Against "only authorized users
may access an employee record", the developer designs an access-control system,
and when policy changes only its metadata needs updating. Gathering requirements
this way naturally leads to a system well factored to support metadata.

### The interface blurs the line further

"The system must let you choose a loan term" is a requirement. "We need a list
box to select the loan term" may or may not be. If the users absolutely must
have a list box, it is a requirement; if they are describing the ability to
choose and using the list box as an example, it is not.

### Find the reason, not the current method

It is important to discover the underlying reason why users do a particular
thing, rather than just the way they currently do it. Your development has to
solve their business problem, not merely meet their stated requirements.
Documenting the reasons behind requirements gives the team invaluable
information for daily implementation decisions.

### Sometimes the interface *is* the system

Brian Eno described an ultimate mixing board in *Wired* (January 1999, p. 176).
It could do anything to sound that can be done — and instead of letting
musicians make better music or record faster and cheaper, it got in the way and
disrupted the creative process.

The reason is how recording engineers work. They balance sounds intuitively,
developing an innate feedback loop between their fingertips — sliding faders,
rotating knobs. The new mixer's interface did not leverage those abilities; it
forced typing and clicking. The functions were comprehensive but packaged in
unfamiliar and exotic ways, sometimes hidden behind obscure names or reachable
only through nonintuitive combinations of basic facilities.

That environment has a requirement to **leverage existing skill sets**. Slavish
duplication of what exists does not allow progress, but you must be able to
provide a transition to the future. The engineers might have been better served
by a touchscreen — still tactile, still mounted like a mixing board, yet able to
go beyond fixed knobs and switches. Providing a comfortable transition through
familiar metaphors is one way to help get buy-in. Successful tools adapt to the
hands that use them; the tools you build for others must be adaptable.

## Becoming a user

A simple technique for getting inside your users' requirements is not used often
enough: **become a user**.

- Writing a system for the help desk? Spend a couple of days monitoring the
  phones with an experienced support person.
- Automating a manual stock control system? Work in the warehouse for a week.

Beyond the insight into real usage, the request "May I sit in for a week while
you do your job?" builds trust and establishes a basis for communication with
your users. Remember not to get in the way.

A week is not long, particularly where management and workers occupy different
worlds. Management will give you one view of how things operate; on the floor
you will find a very different reality, and it takes time to assimilate.

The requirements mining process is also when you start building rapport with
your user base and learning their expectations and hopes for the system.

## Documenting requirements

You have pried genuine requirements out of the users. Now you want to publish a
document everyone can use as a basis for discussion — developers, end users and
project sponsors. That is a wide audience.

### Use cases

Ivar Jacobson proposed use cases to capture requirements: they describe a
particular use of the system, not in terms of user interface but more
abstractly. His book was vague on details, so there are now many opinions on
what a use case should be — formal or informal, simple prose or a structured
document, and what level of detail suits a wide audience.

Alistair Cockburn's papers describe a goal-driven approach with templates that
can be used strictly or as a starting place.

**What the template buys you.** Used as an aide-mémoire, it ensures a use case
includes everything needed: performance characteristics, other involved
parties, priority, frequency, and the errors and exceptions that can crop up
(the nonfunctional requirements). It is also the right place to record user
comments such as "oh, except if we get a xxx condition, then we have to do yyy
instead", and it serves as a ready-made agenda for meetings with users.

**Structure.** This organisation supports hierarchical structuring — nesting
more detailed use cases inside higher-level ones. *Post debit* and *post credit*
both elaborate *post transaction*.

**Notation.** Workflow can be captured with UML activity diagrams, and
conceptual-level class diagrams are sometimes useful for modelling the business.
But true use cases are textual descriptions with a hierarchy and cross-links;
they can contain hyperlinks to other use cases and nest within each other.
Anyone who would document information this dense using only simplistic stick
people has not thought about the audience. Don't be a slave to any notation —
use whatever method best communicates the requirements with your audience.

### Overspecifying

The big danger in producing a requirements document is being too specific. Good
requirements documents remain abstract. Where requirements are concerned, the
simplest statement that accurately reflects the business need is best. This does
not mean you can be vague: capture the underlying semantic invariants as
requirements, and document the specific or current work practices as policy.

Requirements are not architecture. Requirements are not design, nor are they the
user interface. **Requirements are need.**

## Seeing further

The Year 2000 problem is often blamed on short-sighted programmers desperate to
save a few bytes when mainframes had less memory than a modern TV remote. It
was not the programmers' doing, and it was not really a memory issue. If
anything it was the system analysts' and designers' fault. Y2K came from two
main causes: a failure to see beyond current business practice, and a violation
of the DRY principle.

Businesses used the two-digit shortcut long before computers. The earliest data
processing applications merely automated existing business processes and
repeated the mistake. Even if the architecture required two-digit years for
input, reporting and storage, there should have been an abstraction of a DATE
that "knew" the two digits were an abbreviated form of the real date.

**Does seeing further require predicting the future? No.** It means generating
statements such as:

> The system makes active use of an abstraction of DATEs. The system will
> implement DATE services, such as formatting, storage, and math operations,
> consistently and universally.

The requirements specify only that dates are used, may hint that some math will
be done on dates, and may say dates will be stored on various forms of secondary
storage. Those are genuine requirements for a DATE module or class.

## Requirements creep

Many project failures are blamed on an increase in scope — feature bloat,
creeping featurism, requirements creep. This is an aspect of the boiled-frog
syndrome.

The literature describes many metrics: bugs reported and fixed, defect density,
cohesion, coupling, function points, lines of code, tracked by hand or by tool.
Not many projects track requirements actively, which means they have no way to
report on changes of scope — who requested a feature, who approved it, the
total number of requests approved.

**The key to managing growth of requirements is to point out each new feature's
impact on the schedule to the project sponsors.** When a project is a year late
from initial estimates and accusations start flying, an accurate, complete
picture of how and when requirements growth occurred is what helps. It is easy
to be sucked into the "just one more feature" maelstrom; tracking requirements
makes it clear that "just one more feature" is really the fifteenth new feature
added this month.

## Maintain a glossary

As soon as you start discussing requirements, users and domain experts use
terms with specific meaning to them — they may differentiate a "client" from a
"customer". It would then be inappropriate to use either word casually in the
system.

Create and maintain a project glossary: one place defining all the specific
terms and vocabulary used in a project. All participants, from end users to
support staff, should use it to ensure consistency — which means it needs to be
widely accessible, a good argument for web-based documentation.

It is very hard to succeed on a project where users and developers refer to the
same thing by different names or, even worse, refer to different things by the
same name.

## Get the word out

Publishing project documents to internal web sites is particularly useful for
requirements documents.

Presenting requirements as a hypertext document addresses a diverse audience by
giving each reader what they want. Project sponsors cruise at a high level of
abstraction to ensure business objectives are met. Programmers use hyperlinks
to drill down to increasing levels of detail, even referencing appropriate
definitions or engineering specifications.

Web-based distribution also avoids the typical two-inch-thick binder entitled
*Requirements Analysis* that no one ever reads and that becomes outdated the
instant ink hits paper. If it's on the web, the programmers may even read it.

## Cross-references the section gives

Stone Soup and Boiled Frogs; Good-Enough Software; Circles and Arrows; It's All
Writing; Great Expectations.

## Source

- The Requirements Pit — Ch7 §The Requirements Pit; Tip 51
- Digging for Requirements — Ch7 §The Requirements Pit; Tip 51
- Sometimes the Interface Is the System — Ch7 §The Requirements Pit; Tip 51
- Work with a User to Think Like a User — Ch7 §The Requirements Pit; Tip 52
- Documenting Requirements; Use Case Diagrams — Ch7 §The Requirements Pit; Tip 52
- Overspecifying — Ch7 §The Requirements Pit; Tip 52
- Seeing Further — Ch7 §The Requirements Pit; Tip 53
- Just One More Wafer-Thin Mint… — Ch7 §The Requirements Pit; Tip 53
- Maintain a Glossary — Ch7 §The Requirements Pit; Tip 54
- Get the Word Out — Ch7 §The Requirements Pit; Tip 54
