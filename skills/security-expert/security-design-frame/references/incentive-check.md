# Incentive check

The fourth pillar. Run it against the guard, not the attacker — the guard is the one you control.

The test: **who pays when it fails?** If the people guarding the system are not the people who bear the cost of failure, expect the guarding to be weak, and expect the failure to be explained away rather than fixed.

## Recurring patterns

### The guard does not want to know

A bank is obliged to spot money laundering, but no banker wants to discover that a customer is a Mafioso. So the industry lobbies for risk reduction to be formalised as due diligence — detailed rules about which ID to collect and which transactions to flag — rather than actually looking.

*Ask:* is the control designed to find the problem, or to demonstrate that a procedure was followed?

### Detection costs the detector revenue

Spotting a rare fraud pattern means the payment provider now carries the loss instead of telling the customer she is mistaken. So providers wait to learn about new fraud types from industry or academia rather than researching it themselves.

Click fraud is the same shape: with a dominant market position, the harder you work at fighting inorganic clicks, the less you earn.

*Ask:* does finding the problem reduce the finder's income? Then the finding will be slow, partial, or outsourced.

### Finding bugs in your own code costs you time

You have to fix the obvious bugs that stop it working. Subtle exploitable ones are different: every one you find is one you now have to fix, and buying static analysis surfaces thousands more and slips the ship date. So firms do it only when customers demand it — and it is only cheap if done from the start.

*Ask:* what does it cost this team to find a problem now, versus to be breached later? If the first cost lands on the team and the second lands on someone else, the incentive is perverse.

### The truth is politically unacceptable

Boards preferred to believe the best about their own company, so security managers made chilling presentations about "evil hackers" to get budget for internal controls. The policy space then gets captured by audit firms whose consensus on internal controls is tied to their thought leadership on governance — optimised, a cynic would say, for the CEO rather than the shareholders.

Executive fraud is rarely spotted unless it brings the company down. The effort goes into the annoying and irrelevant instead: monthly password changes, insisting on original paper receipts.

*Ask:* which findings does this organisation not want to hear? Who would be embarrassed, and what do they control?

### Risk is dumped on whoever cannot refuse

Security mechanisms are often used to dump risk onto others, and if you are one of those others you would be better off with an insecure system. Security is frequently a power relationship: whoever controls what "security" means in a system uses it to advance their position.

*Ask:* who cannot say no here? Does the control protect the relying party or the sponsor?

### Visible beats effective

Governments and companies alike prioritise visible measures over effective ones, because the incentives on decision-makers favour the visible. The result is security theatre: measures designed to produce a feeling of security rather than the reality.

*Ask:* if this control were invisible, would anyone fund it? If the honest answer is no, it is theatre — say so.

## What to do with a bad incentive

You cannot fix it inside the mechanism. Options, in order of preference:

1. **Move the cost.** Make the party that guards the system bear the loss, or make the party that bears the loss able to observe the guarding.
2. **Make finding cheap and fixing routine.** Automated detection, a standing fix budget, no blame.
3. **Make it visible to someone who pays.** Reporting to the person who bears the loss beats reporting to the person who owns the budget.
4. **Say it plainly.** If none of the above is available, state that the control is not expected to work and why, and let the decision-maker own that.

Never describe a control as effective when the incentive analysis says it will not be. That is the failure mode this pillar exists to catch.
