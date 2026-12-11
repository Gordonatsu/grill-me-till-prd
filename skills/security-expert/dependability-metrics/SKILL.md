---
name: dependability-metrics
description: Judge whether dependability is really improving and what the numbers cannot tell you — reliability-growth limits, attacker-defender asymmetry, testing as a poor predictor. Use for security KPIs, "are we getting better", vendor and certification calls.
---

# Dependability Metrics

The old question in a security engineering project was how you know when you are done. All sorts of evaluation and assurance methodologies were devised to help. Now the world is different: we are never done, and nobody who says they are done should be trusted.

This skill is about what measurement can establish, and where it stops.

## 1. Understand what testing can buy

For a single dominant bug, reliability growth is roughly exponential: the probability it survives statistically random tests decays geometrically with the number of tests. That model is wrong for large complex systems.

Empirically, in large systems the likelihood that the *n*th test fails is proportional not to the remaining bug count but to a power of *n*. Reliability therefore grows very much more slowly — linearly with testing time. The safety-critical community states it as: **if you want a mean time between failure of a million hours, you have to test for at least a million hours.**

Under the assumption that bugs are statistically independent, this is the best possible, up to a constant that depends on the initial quality of the code and the scope of the testing. It is a version of Murphy's law: the number of defects surviving a selection process is maximised.

Three consequences that change how you plan:

- **Reusable components have a ceiling.** Well-tested libraries mean overall failure rates become dominated by *new* code.
- **Test results are a poor performance indicator.** Measured failure time depends only on the initial quality of the program, the scope of the testing and the number of tests. It tells you almost nothing about likely performance in another environment.
- **Each bug's contribution to the failure rate is independent of how often its code runs** — code executed rarely is also tested rarely. And different testers should work **in parallel, not in series**.

So complex systems become reliable only through prolonged testing by diverse testers. That is the real argument for tried-and-tested designs: you gain statistical knowledge of how they fail.

## 2. Price the adversarial asymmetry

Random failure and adversarial attack are different problems. The attacker does not have to find all the bugs; the defender has to find the ones the attacker will use.

Take a product with a million bugs, each with an MTBF of a billion hours. An attacker with six people gets 10,000 hours of testing a year. A defender with source code, dozens of PhDs, oversight of evaluation labs, an inside track on CERT, information-sharing with allies, and a programme sending consultants into critical industries gets the equivalent of 100,000,000 hours.

After a year the attacker has found 10 bugs and the defender 100,000. But the probability the defender has found any *one* of the attacker's bugs is only 10%, and the probability of finding them all is negligible. Meanwhile the defender's bug reports have become a firehose, and the vendor finds an excuse to stop fixing them. The attacker has thermodynamics on their side.

Real vulnerabilities are correlated rather than independent. If 90% of yours are stack overflows and you introduce stack canaries and ASLR, then for modelling purposes there was perhaps one vulnerability. But that one takes years to sort-of-not-quite fix, and new ones arrive constantly. **You cannot rely on a commercial product you bought a few years ago.** The way out of the statistical trap is simplicity.

## 3. Be sceptical of process assurance

Some programmers produce code with an order of magnitude fewer bugs than others, and some organisations produce much better code than others. Talent is part of it; work culture is more of it. Leadership matters — an IT department's morale can collapse when a CIO is replaced by a bureaucrat.

Engineer quality also decays over time, through glamour (bright graduates preferring startups or racy fintechs to boring banks), demographics (a firm full of young engineers working long hours becomes a firm of people with families working office hours), and stalled promotion once growth stops. Forced ranking systems that require firing the least productive 10% each year do dreadful damage: people spend their time sucking up rather than writing code.

Documented-process standards are largely decorative. They can provide a framework for incremental improvement, but very often they replace chaos with more bureaucratic chaos. Certification of trusted suppliers does not fare better: government certifiers cannot be seen to discriminate, so programmes degenerate into box-ticking; private schemes reinforce cartels or race to the bottom. In both cases the consultancies industrialise the process to maximise fee income.

**Practical consequence:** you usually have to be an expert yourself to recognise who the quality providers are. Small firms doing high-quality work do better selling to the few big customers discriminating enough to value it.

## 4. Ask the milk-or-wine question, then measure

Will a product improve with age, or go off? There is no general answer — you have to measure. Empirically, the reliability of new systems often improves for a while as the energetic bugs are found, plateaus for some years, and then deteriorates as the code becomes complex and hard to maintain — software engineers sometimes call this senescence. A system can sit in equilibrium where new bugs arrive at the same rate old ones are fixed.

If the maintaining firm still makes money from the code and is incentivised to care about quality, it can fix senescence by rewriting the parts that have become too messy. That is refactoring, and it is an assurance activity, not a cosmetic one.

Measurement has its own obstacles. Platform companies collect masses of failure data and release only selected parts, creating a market for third-party evaluators. Other firms say little, creating a market for rating firms. The healthcare sector is notoriously cagey about evidence of harm, and lawyers may work for years to build a negligence case.

## 5. Assume the evaluation regime is shifting to monitoring

Safety and security evaluation ecosystems grew up separately — military evaluation criteria on one side, sector-specific safety certification on the other. Now that everything acquires connectivity, you cannot have safety without security, and the ecosystems are merging.

The emphasis is moving from pre-market testing to **monitoring and response over a service lifetime**, including updating devices already in the field and the services that support them. That goes beyond lifecycle standards towards a learning system that can recover quickly even from novel hazards and attacks.

Vendors game these systems constantly, and work to capture the regulators where possible. Design for the regime that is coming: continuous evidence, patch cadence, and a stated support lifetime — not a one-time certificate.

## 6. Treat support lifetime as a security property

Products are becoming much less static, and the hardest long-term problem is the moving target. Most two-year-old phones do not get patched because the manufacturer and the network operator cannot coordinate. The harder question is how to patch a 25-year-old vehicle that spent a decade in one country and was then exported to another.

There is a real tension here, not just a vendor failure. The embedded carbon cost of a new car — the CO2 emitted in manufacture — is roughly equal to its lifetime fuel burn. The average age of a car at scrappage is about 15 years; cutting that to six would be environmentally unacceptable, and moving to electric vehicles does not help if they do not last at least as long as the existing fleet. Yet a car whose software is not up to date will eventually not be allowed on the road.

Consumer law has started to encode this. European rules now require firms selling goods "with digital elements" to maintain those elements for a reasonable service life — covering software in the goods, the online services they connect to, and the apps that talk to them — for a minimum of two years after sale, and longer where that is the customer's reasonable expectation. The preamble notes that expectations may extend beyond the seller's liability period, "as might be the case particularly with regard to security updates". Existing rules require spare parts for durables for at least ten years, and roadworthiness testing is likely to check that software is patched.

Two things follow for design:

- **A support lifetime is a commitment, and it should be stated.** A smart fridge that becomes a brick when the vendor stops maintaining the server is a security failure and a consumer-rights failure.
- **Security mechanisms used to prevent repair are a finding.** Using "security" to make repair illegal is an abuse of the mechanism.

## Output

State what is being measured, what the measurement can and cannot establish, the testing regime and whether it is parallel and diverse, the adversarial exposure the numbers ignore, the support lifetime and who owns it, and the trend with its cause. Where the honest answer is that nobody knows, say so — an unmeasured claim of improvement is the failure mode this skill exists to catch.
