# Security lifecycle and assurance

Judgment material for the two places a change touches process rather than code: the
review gate (is this reviewed well enough to trust) and the ship gate (does this create
an obligation we cannot meet). Read it when a diff has security-sensitive paths, when a
vendor or a colleague offers a certification or a process as evidence of safety, or when
a finding asks how a flaw was ever allowed to reach here.

## 1. Two methodologies, and what each does to security

**Top-down (waterfall)** elaborates requirements → specification → components →
integration → rollout. Unit tests check the build against the specification; system
tests check it against the requirements. Validation ("right system") happens in the
first two steps, verification ("built right") in the last two. It suits systems where
the spec can actually be frozen.

**Iterative (spiral → agile)** builds the smallest viable system, ships it to real
users, and adds in increments: solve your worst problem, repeat. Every generation must
be viable, which makes **regression testing the load-bearing technology**. It finds
functionality a change broke; it was a genuine step change, since before it roughly one
bug fix in seven introduced a new bug or revived an old one.

For security, iterative alone is not enough — which is why the firm that pushed agile
hardest reverted to a waterfall for its security patches. Security properties are
**emergent and diverse**; they don't decompose into per-component tests. Many flaws
cross levels of abstraction — a specification error meeting a user-interface feature —
which is precisely the shape automated tests cannot express. And security engineers are
few relative to developers, with weaker tooling behind them.

**Conclusion for a review workflow:** regression testing is necessary, not sufficient.
A green suite is evidence about functionality, never about a protection property. Where
security is in scope, a human tracing entry point to sink is the only thing that finds
the cross-level flaw.

## 2. The lifecycle stages a change should clear

Training first: everyone who writes code in the area gets the basic course for what they
build — operating systems, web services, devices. Then five stages.

| Stage | What must exist before the next one |
|---|---|
| Requirements | A risk assessment, and a **bug bar**: a named quality gate that stops code reaching the next stage when it carries certain flaw classes. Requirements get re-reviewed on a fixed interval, not "when we get to it". |
| Design | A threat model and a stated **attack surface** that the detailed design actually consumes. |
| Implementation | Approved tools, unsafe functions avoided or deprecated, static analysis run to prove both. |
| Verification | Dynamic analysis, fuzzing, and a review of the attack surface — not just of the diff. |
| Release | An incident response plan and a final security review. |

Two organisational conditions hold the stages together. A **subject-matter expert from
outside the team**, and a **champion inside it** who makes sure the work actually gets
done. A team with neither has the process on paper and not in the build. Maturity is a
property of the team rather than of the individual engineers: competence, and the ability
to predict one's own effort, come from keeping a team intact.

## 3. Gated development

At intervals a candidate build is pushed through extra tests and reviews and prepared for
release — peripherals and interop suites for a desktop OS, recertification for a
regulated product. This is where security work reattaches to an iterative process.

The rule that separates real patching from ticket-closing: **fix the class, not the
instance.** Whoever wrote this bug probably wrote a dozen like it elsewhere in the
codebase, and once a patch is published, attackers read it and learn where the rest are.
So a security fix updates the *toolchain* — a new static-analysis rule, a fuzzing
harness, a lint check — so the same shape of bug is eliminated across the product. When
you rule on a security finding, ask what detects it next time. If the answer is "the
reviewer noticed", the fix is incomplete.

Requirements also drift upward underneath you. Upgrading a static-analysis tool can
surface hundreds of "new" bugs in unchanged code, all of which need triage. Security
obligations are maintained, not met once.

## 4. The vulnerability cycle and dependency debt

Researcher finds a flaw in vendor code → discloses to a vendor, a CERT, a market, or the
world → patch ships → the patch is reverse-engineered into exploit code → unpatched
deployments get swept at scale. Zero day means exploited-in-the-wild before a fix.

Stakeholder interests diverge, and the divergence predicts the behaviour:
vendors want bugs unfound (patching is expensive, and in device industries they may
indemnify the customer's cost); average customers want bugs unfound (patching is a
hassle); researchers want reward; agencies want fast knowledge; security-vendor products
benefit from unpatched state because signatures sell. Patching cycles are therefore an
incentive problem before they are an engineering problem, which is why the settled answer
is **coordinated disclosure**: a bounded private window, then publication, so the threat
of disclosure is what gets the fix shipped.

Practical consequences for a change:

- The CVE system numbers published vulnerabilities; CVSS scores them; the NVD aggregates
  them. Automation is unavoidable at this volume, so a dependency manifest is a security
  surface and a lockfile diff is a reviewable security change.
- **Zero open CVEs is not a goal.** A score that treats every listed CVE as equally
  load-bearing produces triage theatre, and as many as seven in ten apps carry a
  fixable known flaw in an open-source dependency. Ask whether the reachable ones are
  closed.
- Large bug bounties introduced a supply-chain failure mode that used to be a nation-state
  specialty: flaws introduced deliberately so that a later disclosure pays. Reviewer
  provenance on a dependency change is not paranoia.

## 5. Incident response — four components the release stage checks

1. **Monitoring** — you learn of the flaw no later than the attackers or the press.
   Threat intelligence, honeypots where you ship devices, and a low-friction way for
   customers to report bugs.
2. **Repair** — an orchestrated response, not a pager. Identification of the owning team,
   notification upstream to suppliers and downstream to customers.
3. **Distribution** — the ability to actually deploy. Self-hosted is easy; millions of
   devices needs planning. Pioneers who patch fast discover breakage, slow testers stay
   exposed; in an emergency you run your normal process as fast as possible, because an
   untested emergency process can do more damage than the flaw.
4. **Reassurance** — leadership briefed in advance, and press drafts prepared by
   severity so the response ships when the first journalist calls. Breach-notification
   duties in the US and the EU make this a legal obligation as well as a reputational one.

If a change opens a new remote attack surface and there is no named owner for steps 2 and
3, say so in the review. It is a release blocker of the same kind as a failing test.

## 6. Assurance, and why certificates under-deliver

**Hostile review is the only review that works.** Friendly review by people who want the
system to pass is close to useless against contributions from people trying to break it.
Motivate it with money or honour: paid code-trawlers with a per-bug bonus; two internal
teams set to break each other's designs; an external team that publishes competitor
vulnerabilities on a fixed clock and gets a very high fix rate as a result. This is the
justification for the independent reviewer step in this skill — a same-session self-review
is the friendly review.

**Vendor-paid evaluation is structurally broken.** Under the certification game the
sponsor picks the certifier, the certifier studies the offering, and users then rely on
the mark. Competition between certifiers produces a race to the bottom rather than better
standards — the **Principle of Maximum Complacency**: owners seek endorsement from a
single certifier and resist improvements to the product. Competition improves quality
only where the certifier cares more about the user's outcome than the sponsor does, or
where the certified party cannot choose its evaluator. The evaluator's real function is
often a **liability shield** — "we met industry standards" — not a technical authority.
Adverse selection makes it worse: where certification is cheap and voluntary, the weak
buy it and the strong decline, so the mark becomes a *negative* signal.

So when assurance is claimed — a standard, an audit, a badge, "we're compliant" — ask
three things: who paid, who chose the evaluator, and whether the evaluator's license
depends on the sponsor being satisfied. Ask also what fraction of the review was hostile.

**Openness.** Publishing design and implementation extends hostile review to everyone,
and openness helps defence and attack about equally under standard reliability-growth
assumptions, so it is neither necessary nor sufficient. It pays off where the product is
built on common engineering knowledge, failure is sensitive, peer review is needed for
verification, users are business-critical enough to cooperate, and network effects exist.
Security meets all of those. Two limits: volunteers hunt the interesting code and miss
the boring drivers, and major flaws have sat in open code for years. The first-order
questions are how much capable effort actually examined the thing, and whether those
people report everything they find.

**Process assurance.** Emphasis has moved from product testing to who built it and how.
Documented process standards are usually decorative — boxes ticked, chaos replaced by
bureaucratic chaos — and trusted-supplier schemes drift toward cartels or the bottom.
Quality is hard to measure, and the people who can judge it are few, so the honest
substitute for a certificate is a named reviewer who is competent and has no stake.

**Milk or wine.** Products improve, then plateau, then decay as the code becomes hard to
maintain — or they hold equilibrium when the rate of new bugs from features equals the
rate of removal. Both directions are observable; the models only get you so far. Track
the finding rate of your own hostile reviews across releases, and let that number, not the
certificate, say whether this codebase is ageing well.

## 7. What to apply during a review

- A protection property is never evidenced by a passing test suite. Name what would have
  detected the flaw, and require it to be added.
- Fix the class, not the instance; a rule in the toolchain beats a remembered lesson.
- Ask whether the change adds remote attack surface with no owner for the incident path.
- Treat manifest and lockfile diffs as security changes, and score reachable CVEs rather
  than counting them.
- Discount any assurance claim where the reviewed party chose and paid the reviewer.
- Keep the independent reviewer in the loop even when the diff looks small; the hostile
  pass is what the friendly pass cannot produce.
