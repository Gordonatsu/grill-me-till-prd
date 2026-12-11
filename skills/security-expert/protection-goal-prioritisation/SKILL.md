---
name: protection-goal-prioritisation
description: Work out what is worth protecting and what to spend — risk registers and their politics, ALE guesswork, correlated risk, error budgets, the zero-open-CVE fallacy. Use for security roadmaps and budgets, "what should we protect first".
---

# Protection Goal Prioritisation

At the heart of both safety and security engineering lie decisions about priorities: how much to spend on protection against what. This is done badly more often than it is done well, and the failure modes are mostly organisational rather than arithmetic.

## 1. Ask what you are actually protecting

Before any numbers, name the assets and the outcomes. Then check whether the proposed spend maps to them. Much security spending protects something other than what the team believes.

For a business system, the analysis hinges on the trade-off between risk and reward, and security people usually focus too much on the former.

A firm with $10m turnover, $1m gross profit and $150,000 of theft losses can make a loss-reduction pitch: "increase profits by 15% by stopping theft". But if it could double turnover to $20m even while tripling losses to $450,000, profit would be $1.55m — up 85% rather than 15%. Shareholders prefer that.

This is borne out by fraud engines. The firms that got the best results were those where the fraud team reported to sales rather than finance. A typical retailer might decline 4% of offered baskets because the fraud engine alerts; improving it to reject only 3% is 1% more sales. If the fraud team reports to the chief financial officer, they are seen as a cost rather than an opportunity.

**Ask who the control reports to, and what that person is measured on.**

## 2. Distrust the risk register's arithmetic

A common method scores each risk 1–5 for seriousness and 1–5 for probability, multiplies them, writes down mitigations, and argues in a committee about how well each risk is mitigated. Each risk gets a named senior owner. That structure is fine. The numbers are the problem.

Annual loss expectancy — expected loss multiplied by incidents per average year — is the standard quantitative version. It works where you have real data on common losses. A bank's teller-cash loss is measurable. The incidence of a large money-transfer fraud is largely guesswork, though insurance quotes sometimes give a rough sanity check.

What tends to happen with low-probability threats is iterative guesswork. Consultants list every threat they can think of, attach notional probabilities, compute the ALEs, add them up, and find the total exceeds the client's income. They then tweak the total down to whatever justifies the largest budget the CISO says is politically possible.

**So when you see an ALE table, ask which rows are data, which are guesswork and which are office politics. Do not accept the total as a finding.**

## 3. Watch for capture and overshoot

Risk registers get captured by whoever controls them. A national security council dominated by intelligence agencies prioritised terrorism over pandemic influenza, which sat at the top of the risk register and killed tens of thousands. A parallel failure is policy overshoot: after a shock, the agencies that gained budget talk up a scarier threat to justify more.

In business, both political and organisational behaviour obstruct rational risk management. Note also that a great deal of corporate security spending protects executives rather than shareholders — the risks being managed are often legal, regulatory and PR risks dressed as operational ones. Directors demand liability insurance; negligence is assessed against the current standards of the profession, which gives a strong incentive to follow the herd.

That herd behaviour drives the fashion cycle in security spending: hackers in the mid-1980s, viruses in the late 1980s, firewalls in the mid-1990s, PKI in the late 1990s, blockchains by 2017. Keep a level head and work out what the real threats are.

## 4. Price insurance honestly

Insurance helps with large, unlikely losses, but it is not scientific. Premiums used to signal risk; since about 2017 a host of new cybercrime insurers have squeezed margins, and customers no longer accept intrusive questionnaires or site visits, so insurers' ability to assess risk is now limited. Insurers are also wary of correlated risks that produce many claims at once, because that forces higher reserves — so correlated cyber risks are either excluded or expensive.

Ask whether a risk is correlated across your portfolio. If one event hits everything at once, insurance is the wrong instrument.

## 5. Set the reliability target deliberately, not maximally

Site reliability engineers learned not to make a system too reliable. If local internet availability is 99%, a service that is up 99.9% is fine; there is no point spending millions more for 99.99% when no user will notice. Better to set an error budget of 0.1% and use it productively — including causing occasional deliberate failures to exercise resilience mechanisms.

The same logic applies to vulnerabilities. The tick-box answer is "of course there must be no open CVEs in any software we rely on". That may impose a high compliance cost. A firm that wrote all its own infrastructure might aim at that; most cannot and must prioritise.

**Do not trust people who can only talk about tightening security.** Often it is already too tight, and what is needed is to focus it slightly differently.

## 6. Recognise when looseness is the right answer

Security that gets in the way of usability gets routed around, and a forgiving control tuned up gradually beats an aggressive one nobody will follow.

Self-service checkout is the worked example. Some supermarkets obsessed about losses and challenged customers aggressively about product weight. A store that started forgiving and tuned up in the light of experience got an advantage. Many modern business models were once considered too risky — mail order with "satisfaction guaranteed or your money back" was thought certain to fail.

In business, profit is the reward for risk. But entrepreneurs who succeed may have to improve security quickly: a videoconferencing platform that grew from 20 million to 200 million users in a month changed from an enterprise product into something like a public utility, and was forced into a major security engineering effort.

## 7. Be honest that safety trade-offs are irrational, and say so

The value of a human life, as revealed by safety behaviour, varies by orders of magnitude — from about $50,000 for road-junction improvements to over $500m for train protection systems, with health policy varying even more. Smoke alarms cost a few hundred dollars per life saved; the "war on terror" costs billions.

The reasons are understood — psychology and policy — and safety preferences change sharply with the threat of hostile action. People shrug off a 1-in-10,000 risk of being killed by a badly designed medical device until there is a possibility the device might be hacked, at which point even a 1-in-10,000,000 risk becomes scary.

**Do not present a safety or security trade-off as if it were a calculation.** Present the options, the numbers where they exist, and the fact that the weighting is a judgement someone has to own.

## Output

Produce, in this order:

1. **The assets and outcomes** being protected, in plain words.
2. **The ranking**, with the evidence type for each item marked as data, estimate or judgement.
3. **The trade-off being made** — what is being accepted in exchange, including the revenue or usability cost of the control.
4. **The reporting line and incentives** of whoever will own the control.
5. **The recommendation**, and what would change it.

State explicitly what you are recommending *not* to protect, and why that is acceptable. A prioritisation that protects everything has not prioritised.
