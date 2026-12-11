---
name: distributed-failure-review
description: Review a distributed or async design for stale security state, mis-ordered updates, deadlock, non-convergence, time as an attack surface, recovery vs finality. Use for queues, event-driven and multi-region systems, "how do we revoke this".
---

# Distributed Failure Review

Many secure distributed systems have incurred large costs, or developed serious vulnerabilities, because their designers ignored the basics of how to build — and how not to build — distributed systems. Most of those basics have been in textbooks for a generation.

Two facts frame the review. Many security breaches are concurrency failures of one kind or another: systems use old data, make updates inconsistently or in the wrong order, or assume data is consistent when it is not and cannot be. And fault tolerance and failure recovery are often the core of the security engineer's job — far more is spent on availability and recovery than on integrity mechanisms, and more still than on encryption. Failure recovery is often the most important aspect of security engineering, and one of the most neglected.

## 1. State the failure model before anything else

You cannot choose a resilience mechanism without knowing what you are surviving.

- Which components can fail, and how — crash, hang, return a wrong answer, or be induced to do any of those by an attacker?
- Which parties are mutually suspicious? A server facing untrustworthy clients and a client facing servers that may be incompetent, unavailable or malicious will both want to control message flow.
- Is the failure normal or malicious? Model malicious failure as Byzantine: components that conspire rather than failing randomly. Note the practical consequence — a component that gives a *wrong* answer is far harder to build around than one that stops. Fail-stop behaviour, or fast identification and blacklisting, is worth designing for.
- What does "recovered" mean, and who decides?

## 2. Walk the concurrency catalogue

Read `references/failure-modes.md`. For each, record a verdict.

- **Old data.** Does a decision use security state that may be stale? Time-of-check-to-time-of-use exists at every level, from system calls in virtualised environments up to business logic.
- **Inconsistent updates.** Two writers, no lock, no callback, no convergence rule.
- **Order of updates.** Does the outcome depend on arrival order, and can an attacker influence that order?
- **Deadlock.** Especially multiple hierarchies of locks across systems, some of which fail — and where failure means the locks are not reliable.
- **Non-convergent state.** If transaction volume tailed off, would state eventually agree? ACID may be too much, too little, or both.
- **Secure time.** Where does time come from, who can move it, and what breaks if it is wrong?

## 3. Price the propagation of security state

Revoking compromised credentials quickly and at global scale is expensive. That cost shapes architecture, and it is usually an explicit trade rather than an oversight.

- What is the propagation delay from a revocation decision to every enforcement point?
- Is there a tiered stand-in arrangement — small transactions checked against a local, stale list; large ones verified centrally? If so, what is each tier's exposure, and who chose the thresholds?
- Does anything depend on a callback from the issuer? The issuer may not want to run one, and the subject may object on privacy grounds to the issuer learning where they transact.
- Does centralisation cut cost but create a single point whose compromise is disruptive? A compromised certification authority took down Dutch public services for days while ministries scrambled for replacement certificates.

## 4. Ask what the resilience is for, and at what level

Redundancy has costs that are easy to miss:

- A more complex software stack and toolchain. Banks eventually abandoned a famous fault-tolerant machine because it was less reliable overall than a traditional mainframe — less hardware downtime did not compensate for extra software failure in an unfamiliar development environment.
- Confidentiality fails if *any* replica is compromised. Data you have a duty to destroy becomes hard to purge across multiple backups.
- Redundancy is not an antidote to poor design. Two sensors with software that reads only one is not redundancy. Three instruments in a cockpit do not help a pilot under stress who relies on the broken one.

Ask where the redundancy sits — component, machine, rack, data centre, organisation — and whether it crosses a trust boundary. Replication inside one administrative domain is a different proposition from replication across organisations that do not fully trust each other.

## 5. Check recovery against finality

Recovery from a security failure and transaction finality pull in opposite directions. When an account compromise is detected, the bank freezes it and may reverse recent payments; attackers route funds through institutions and jurisdictions that do not reverse, or do so slowly. That tension is a design decision, not an accident — make it explicit.

Also check that the system can survive things that are not completely recoverable. Apparent deficits and surpluses turn up constantly and sometimes cannot be explained. Payment gateways guess missing fields because national systems disagree about which are mandatory, and sometimes guess wrong. Decide in advance how unexplained discrepancies are handled, and what threshold is acceptable.

## 6. Review the naming scheme

Read `references/naming-principles.md`. Many problems arise from making a name do too much, or from assumptions about a name that do not hold outside one system, culture or jurisdiction.

The most important practical rule: it should be possible to revoke a user's access by cancelling their user name without getting sued because other functions were revoked along with it. The simplest solution is often to assign each principal a unique identifier used for no other purpose. Problems arise when merging two systems with incompatible naming schemes — and this can happen by accident.

## 7. Check that the system degrades and recovers

The open research question in this area is how to design systems that are resilient in the face of malice, degrade gracefully, and whose security can be recovered simply once the attack is past. Ask it as a review question:

- Under attack, what degrades first, and is that the right thing to lose?
- Can security state be repaired without a full rebuild?
- Is there a path from "corrupt security state" back to "known good", and has it been tested?

## Output

For each finding: the failure mode, the concrete interleaving or failure sequence, what the attacker or the accident gains, severity, and the minimal fix.

State which failure modes you checked and found not to apply, and which you could not assess. Do not report a design as safe because it works when everything is healthy.
