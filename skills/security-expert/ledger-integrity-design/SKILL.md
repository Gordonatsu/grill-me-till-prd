---
name: ledger-integrity-design
description: Design or review a system that moves value — double-entry invariants, Clark-Wilson integrity, dual control vs separation of duties, append-only audit trails, insider fraud, and the implementation checks on a payment path: server-side pricing, idempotency keys, processor webhook signatures, rounding and settlement. Use for ledgers, wallets and payouts, checkout, refunds and disputes, "how do we stop money being created", "can this charge be replayed", "is this webhook authenticated".
---

# Ledger Integrity Design

Bookkeeping is the mature example of a system oriented towards authenticity and accountability rather than confidentiality. It evolved over centuries, and the threat model emphasises insiders.

Most thefts from the average company are due to insiders, and automation seems to be making the incidents both rarer and larger. So the design question is not "can an outsider break in" but "what does a person with legitimate access need to do to steal, and what stops them".

## 1. Establish the invariant

Before anything else, state what must always be true. In double-entry bookkeeping the invariant is that the books balance: every transaction is posted twice, as a credit in one book and a debit in another, so the ledgers sum to zero and assets equal liabilities.

The principle taught in accountancy school is "debit the receiver, credit the giver". When a firm sells $100 of goods on credit it credits Sales and debits Receivables; when the customer pays it credits Receivables and debits Cash.

**The invariant is the whole design.** If the books always sum to zero, a programmer who wants to increase their own balance has to take the money from some other account rather than creating it out of thin air by editing a balance field. Everything else follows from that.

## 2. Map the system onto Clark-Wilson

Read `references/clark-wilson.md`. The model names the parts precisely:

- **UDI** — unconstrained data item, raw input not yet trusted
- **CDI** — constrained data item, data that must maintain its integrity
- **IVP** — integrity verification procedure, which checks that CDIs are valid
- **TP** — transformation procedure, the only thing allowed to change a CDI
- **Access triples** — (subject, TP, CDI), structured to enforce multi-party authorisation
- **An append-only CDI** — the audit trail, written so transactions can be reconstructed

Work through the nine rules against the system. Two are commonly missing: no IVP that actually validates the books, and no append-only audit trail sufficient to reconstruct a transaction.

## 3. Check that the controls are not skin-deep

This is the most common finding. Systems claim to implement variations on double-entry, but the separation-of-duty features may be only a skin in the user interface while the underlying data is open to manipulation by technical staff.

Concretely: if all the ledgers are views of one database, someone with physical access and a database editing tool can bypass the controls. Ask:

- Can a person with database access create value by editing a row?
- Does the balance field exist as mutable state, or is it derived from an immutable journal?
- Are the separation-of-duty rules enforced in the data layer, or only in the application?
- Who can alter the authorisation lists, and is that alteration logged and reviewed?

## 4. Choose between dual control and functional separation

Read `references/insider-and-controls.md`. They solve different problems.

- **Dual control** — two or more principals act together to authorise one transaction. Two officers turning keys in consoles too far apart for either to reach both locks. Use it where detection is delayed and recovery is difficult.
- **Functional separation** — several people act on one transaction in complementary ways. The line manager decides, purchasing raises the order, the store records arrival, accounts matches the invoice to order and receipt, the manager signs the cheque. Each step is checkable by the next.

Functional separation is often more important than shared control, because it separates know-how as well as access. But it has to be engineered into the application, which makes it proprietary, obscure and less well tested than operating-system mechanisms. And there are limits to how much know-how can be separated: someone has to understand it all.

## 5. Balance prevent, detect and recover

The three legs carry different weight depending on the application.

- Where detection is delayed and recovery is therefore hard — a corrupt bank guarantee, where one bank supervises the account while another bank's money is at risk — put extra effort into **prevention**, typically dual control.
- Where prevention is hard — a cashier can always take cash — make **detection fast** and **recovery vigorous** enough to deter. Count the money every day before they go home.

State which leg each control belongs to. A control that is neither preventing, detecting nor enabling recovery is decoration.

## 6. Check the audit trail can reconstruct a transaction

- Is the audit trail append-only, and is append-only actually enforced?
- Does each entry record enough to reconstruct the transaction — who, what, when, against which authorisation?
- Can the trail be edited or truncated by an administrator? If so, it is not an audit trail.
- Is it read by anyone? An audit trail nobody reviews is a log, not a control.

## 7. Look for the loopholes staff will find

Staff notice loopholes and exploit them. One bank did not audit address changes until a cashier discovered he could change a customer's address, issue an extra card, and change it back again.

Check the unglamorous paths: address and contact changes, statement and notification addresses, password and recovery changes, limits and thresholds, fee waivers, manual journal entries, corrections and reversals, and anything with a "backdate" option.

## 8. Check the money path at implementation level

An invariant stated in a design document does not survive a checkout flow. The losses that
actually happen are a price taken from the request, a retried charge that created two
payments, a webhook credited without its signature verified over the raw bytes, and a
rounding rule that differs on the two sides of a split.

Read `references/payment-implementation.md` and walk it against every endpoint or job that
creates, authorises, captures, refunds, disputes or settles value. Record the verdict per
flow, not per system: a ledger with one sound path and one unsound path is unsound.

## 9. Check the compliance budget

Staff have only so much compliance budget — they will only spend so much time on security rituals that get in the way. Controls that become rituals get practised for years after their purpose has been forgotten.

Controls work best where the roles are complementary parts of the existing business process, and they exist in a cultural context. Match the controls to the culture and motivate people to use them. The better-run banks sell management controls to staff as protection against blackmail and kidnapping.

Then check the human factors: systems end up vulnerable when helpful subordinates or authoritarian managers circumvent a control to get their work done.

## Output

State the invariant and whether it is enforced in the data layer, the Clark-Wilson mapping with any missing rules named, which controls are prevention versus detection versus recovery, the dual-control and functional-separation boundaries, the audit trail's reconstructability, the loophole paths checked, and the residual insider exposure — including the list of people who must be trusted, how many there are, and how they are watched.

Where value moves, add the per-flow verdicts from `references/payment-implementation.md`: amount source, money representation, idempotency, webhook verification, state transitions, reconciliation, card scope, refund limits.
