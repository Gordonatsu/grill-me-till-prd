# The Clark-Wilson integrity model

The formal model of bookkeeping's security policy, introduced in 1987 by Dave Clark and Dave Wilson — a computer scientist and an accountant. Some data items are constrained so they can only be acted on by a certain set of transformation procedures.

## The vocabulary

- **UDI — unconstrained data item.** Raw input, not yet trusted. A payment instruction arriving from a terminal is a UDI.
- **CDI — constrained data item.** Data whose integrity must be maintained. Account balances, the ledgers, the audit trail.
- **IVP — integrity verification procedure.** Checks the validity of any CDI. In banking, "the books balance".
- **TP — transformation procedure.** The only thing allowed to change a CDI. In banking, a transaction that preserves balance. In the general case, any operation that maintains the integrity of CDIs.
- **Access triple — (subject, TP, CDI).** Structured so that a multi-party authorisation policy is enforced.

## The nine rules

1. The system will have an IVP for validating the integrity of any CDI.
2. The application of a TP to any CDI must maintain its integrity.
3. A CDI can only be changed by a TP.
4. Subjects can only initiate certain TPs on certain CDIs.
5. Triples must enforce an appropriate separation-of-duty policy on subjects.
6. Certain special TPs on UDIs can produce CDIs as output.
7. Each application of a TP must cause enough information to reconstruct it to be written to a special append-only CDI.
8. The system must authenticate subjects attempting to initiate a TP.
9. The system must let only special subjects — security officers — make changes to authorisation-related lists.

## Three things the model does not do

**It involves maintaining state.** Unlike Bell-LaPadula, Clark-Wilson is stateful. Beyond the audit trail, state is usually necessary for dual control, because you have to track which transactions have been partially approved — approved by one manager and waiting for a second. That intermediate state is itself sensitive.

**It does not make transactions correct.** The model captures the idea that state transitions should preserve an invariant such as balance. It does not stop you paying cash into the wrong bank account.

**It does not tell you what separation of duty means.** Rule 5 requires "an appropriate separation-of-duty policy" and says nothing about what that is. There is no systematic discussion in the accounting literature of how to design internal controls.

In practice the large accountancy firms push a list of controls to their audit clients — a typical company may have a checklist of about 300 internal controls depending on sector. These lists grow in response to incidents, fears and regulation. Many controls are formal compliance rather than real risk reduction, and some are actively harmful: the big four auditors seized on 1990s NIST advice to make people change passwords monthly, and were still pushing it years after NIST retracted it and GCHQ advised against password ageing.

A principled approach to internal control is possible, and desirable.

## Why the traditional bank architecture works

A core banking system has an account master file with current balances and recent transactions, a number of ledgers tracking cash and other assets, journals of transactions received from cash machines, teller stations and merchant terminals but not yet posted, and an audit trail recording who did what and when.

Posting was traditionally an overnight batch process, increasingly real-time — so things can go wrong more quickly. The fact that all ledgers should always sum to zero is the important check: if the bank or a branch is out of balance, an alarm goes off, processing stops, and inspectors start looking.

The separation is organisational as well as technical. Different development teams own different subsystems. All code is scrutinised by internal audit and tested by a separate test department. Approved code runs on a production machine with no development environment — only approved object code and data. The principle that a different team runs production systems than the developers who wrote them is now under strain in a DevOps world.

## Review questions

- Is there an IVP, and does it actually run and raise an alarm?
- Can any code path other than a TP change a CDI?
- Are the access triples enforcing separation of duty, or just recording it?
- Is the audit trail append-only, and is that enforced rather than assumed?
- Does each TP write enough to reconstruct itself?
- Is partial-approval state tracked, and is that state protected?
- Who can change the authorisation lists, and is that change reviewed?
