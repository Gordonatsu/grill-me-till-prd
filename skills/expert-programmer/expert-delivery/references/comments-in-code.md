# Comments in Code

## Tip 67 — Treat English as Just Another Programming Language

> There are basically two kinds of documentation produced for a project:
> internal and external. Internal documentation includes source code
> comments, design and test documents, and so on. External documentation is
> anything shipped or published to the outside world, such as user manuals.
> But regardless of the intended audience, or the role of the writer
> (developer or technical writer), all documentation is a mirror of the code.
> If there's a discrepancy, the code is what matters — for better or worse.

Source: `It's All Writing — Ch8 §It's All Writing; Tip 67`

## Tip 68 — Build Documentation In, Don't Bolt It On

> Documentation and code are different views of the same underlying model,
> but the view is all that should be different. Don't let documentation become
> a second-class citizen, banished from the main project workflow. Treat
> documentation with the same care you treat code, and the users (and
> maintainers who follow) will sing your praises.

Source: `It's All Writing — Ch8 §It's All Writing; Tip 68`

## The context

Typically, developers don't give much thought to documentation. At best it is
an unfortunate necessity; at worst it is treated as a low-priority task in
the hope that management will forget about it at the end of the project.

Pragmatic Programmers embrace documentation as an integral part of the
overall development process. Writing documentation can be made easier by not
duplicating effort or wasting time, and by keeping documentation close at
hand — in the code itself, if possible.

The idea of wedding code and documentation appears in Donald Knuth's work on
**literate programming**. The authors want to downplay the dichotomy between
code and documentation and instead treat them as **two views of the same
model** — and to apply all the pragmatic principles to documentation as well
as to code.

Source: `It's All Writing — Ch8 §It's All Writing`

## Comments in Code

Producing formatted documents from the comments and declarations in source
code is fairly straightforward — but first you have to ensure that you
actually have comments in the code.

**The balance.** Code should have comments, but too many comments can be just
as bad as too few.

### The rule

> In general, comments should discuss **why** something is done, its purpose
> and its goal. The code already shows how it is done, so commenting on this
> is redundant — and is a violation of the DRY principle.

### What comments are uniquely good for

Commenting source code gives you the perfect opportunity to document those
elusive bits of a project that can't be documented anywhere else:

- engineering trade-offs
- why decisions were made
- what other alternatives were discarded

### What the authors want to see

- A simple **module-level header comment**.
- Comments for **significant data and type declarations**.
- A brief **per-class and per-method header**, describing how the function is
  used and anything that it does that is not obvious.

### Naming

Variable names, of course, should be well chosen and meaningful.

- `foo` is meaningless, as is `doit` or `manager` or `stuff`.
- Hungarian notation — encoding the variable's type information in the name
  itself — is utterly inappropriate in object-oriented systems.
- Remember that you (and others after you) will be reading the code many
  hundreds of times, but only writing it a few times. Take the time to spell
  out `connectionPool` instead of `cp`.

### Misleading names and the Stroop Effect

Even worse than meaningless names are misleading names. Have you ever had
someone explain inconsistencies in legacy code such as, "The routine called
`getData` really writes data to disk"?

The human brain will repeatedly foul this up — it is called the **Stroop
Effect**.

**Try the experiment.** Get some colored pens and use them to write down the
names of colors — but never write a color name using that color pen. Write
"blue" in green, "brown" in red, and so on. Then try to say aloud the color
with which each word is drawn, as fast as you can. At some point you'll trip
up and start reading the names of the colors, not the colors themselves.

Names are deeply meaningful to your brain, and misleading names add chaos to
your code.

**Test.** Does any name in the code promise a behaviour the implementation
does not deliver — `get` that writes, `isValid` that throws, `save` that
mutates a cache? Each one is a latent defect, not a style issue.

### Documenting parameters

You can document parameters, but ask yourself if it is really necessary in
all cases. The level of comment suggested by the Javadoc tool seems
appropriate:

```
/**
 * Find the peak (highest) value within a specified date
 * range of samples.
 *
 * @param aRange Range of dates to search for data.
 * @param aThreshold Minimum value to consider.
 * @return the value, or <code>null</code> if no value found
 *         greater than or equal to the threshold.
 */
public Sample findPeak(DateRange aRange, double aThreshold);
```

Source: `Comments in Code — Ch8 §It's All Writing`

## Things that should NOT appear in source comments

Each of these is derivable by a tool, so hand-maintaining it guarantees it
will go stale.

| Do not write | Why |
|---|---|
| A list of the functions exported by code in the file | There are programs that analyze source for you. Use them, and the list is guaranteed to be up to date. |
| Revision history | This is what source code control systems are for. (It can be useful to include the date of last change and the person who made it — but that is what a version-control keyword tag provides automatically.) |
| A list of other files this file uses | This can be determined more accurately using automatic tools. |
| The name of the file | If it must appear in the file, don't maintain it by hand. Version-control systems keep this up to date automatically. If you move or rename the file, you don't want to have to remember to edit the header. |

## Ownership and boilerplate

**One of the most important pieces of information that should appear in the
source file is the author's name** — not necessarily who edited the file
last, but the owner. Attaching responsibility and accountability to source
code does wonders in keeping people honest.

The project may also require certain copyright notices or other legal
boilerplate to appear in each source file. **Get your editor to insert these
for you automatically.**

Source: `Comments in Code — Ch8 §It's All Writing`

## The challenge the section poses

> Did you write an explanatory comment for the source code you just wrote?
> Why not? Pressed for time? Not sure if the code will really work — are you
> just trying out an idea as a prototype? You'll throw the code away
> afterwards, right? It won't make it into the project uncommented and
> experimental, will it?

> Sometimes it is uncomfortable to document the design of source code because
> the design isn't clear in your mind; it's still evolving. You don't feel
> that you should waste effort describing what something does until it
> actually does it. Does this sound like programming by coincidence?

**Test.** If you cannot state in one sentence why a block exists, you do not
yet know why it exists — and neither will the next reader.

Source: `It's All Writing — Ch8 §It's All Writing`

## Cross-references the section gives

The Evils of Duplication; Orthogonality; The Power of Plain Text; Source Code
Control; It's Just a View; Programming by Coincidence; The Requirements Pit;
Ubiquitous Automation.
