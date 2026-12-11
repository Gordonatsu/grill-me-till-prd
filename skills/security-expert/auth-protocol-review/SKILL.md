---
name: auth-protocol-review
description: Review an auth protocol against replay, reflection, middleperson, message-manipulation and chosen-protocol attacks, plus freshness and identity binding. Use for hand-rolled token, session, webhook, SSO or device-pairing schemes, "how would someone break this handshake".
---

# Auth Protocol Review

Protocols specify the steps principals use to establish trust: authenticating a claim to identity, proving ownership of a credential, establishing a claim on a resource. They are surprisingly hard to get right, and attacks are still found regularly on protocols that have been in use for years — sometimes on protocols with a security proof.

The first rule: **do not design your own protocol.** Get a specialist, and publish the design for peer review. Even specialists get the first version wrong. It is far cheaper to fix before deployment, in cash and in reputation.

Use this review on anything that already exists, and on any design you are about to build.

## 1. Write the protocol down

Vagueness is where the bugs live. Before attacking it, state it explicitly.

- Who are the principals? Name each one, including any trusted third party.
- What is each message, in order, with every field?
- Which fields are secret, which public, which attacker-controlled?
- What does each party believe after each message? That belief is the actual security property.
- What is the trust assumption? State it out loud — most protocol failures are assumption failures.

If you cannot write the protocol down, you cannot review it. Say so and stop.

## 2. Walk the attack catalogue

For each attack, state whether it applies and show the concrete message sequence that would exploit it. Read `references/attack-catalogue.md` for how each works and what stops it.

| Attack | The question |
|---|---|
| Eavesdropping | Does anything secret cross the wire in the clear, or under a key the attacker can obtain? |
| Replay | Can a recorded message be resent and accepted? Where does freshness come from? |
| Reflection | Can a party be tricked into answering its own challenge? |
| Middleperson | Can an attacker sit between the parties and relay, with neither noticing? |
| Message manipulation | Can fields be altered, reordered or spliced without detection? |
| Environment change | Which assumption about the deployment no longer holds? |
| Chosen protocol | Can the same token or key be reused in another application to make this protocol sign something it never intended? |

## 3. Check freshness explicitly

Freshness is the commonest defect. For every message that must not be replayable, identify the mechanism.

- **Counter** — needs a resynchronisation path, and must not wrap or reset on failure.
- **Timestamp** — needs a clock, and clocks drift and can be desynchronised deliberately. Kerberos traded a revocation problem for a clock-skew problem exactly this way.
- **Random challenge** — needs enough entropy, and must be bound to the session it was issued in.

A message carrying no freshness at all is replayable. That is a finding.

## 4. Check that identities are inside the messages

A response proves that *someone* holds the key. It does not prove who. Unless the principals' names are inside the signed or encrypted material, a response can be reflected or relayed from another session.

Ask: if I take this response and present it in a different context, does it still verify? If yes, the identity is not bound.

## 5. Check the key management

Read `references/key-management.md`. At minimum:

- How many keys exist, how are they generated, how long do they live, how are they destroyed?
- Is there a revocation path, and does it work for every party holding a derived key?
- Does anything use trust-on-first-use? What happens on a hostile first boot?
- Are keys or tokens reused across applications? Reuse is what makes chosen-protocol attacks work.
- Is there a recovery path from compromise that does not itself become the vulnerability?

## 6. Check the environment assumptions

The most pernicious failures come from the environment creeping away from what the protocol was designed for. List every assumption the design makes about where it runs, who operates it, and what the attacker can reach.

For each, ask whether it has changed or could. A protocol designed for a trusted terminal in a bank branch is a different protocol once the terminal sits in a shop and the card carries security data in the clear.

## 7. Check the assurance

- Has anyone hostile reviewed this? Formal verification helps but does not close the matter — bugs are routinely found in verified protocols, just not in the verified part.
- Is the design published? Unpublished protocols do not get the review that finds the bug.
- What was added after the review? TLS was verified in 1998 and has had roughly one security bug a year since, mostly in features added later.

## Output

For each finding: the attack class, the concrete message sequence that exploits it, the assumption it breaks, severity, and the minimal fix.

State explicitly which attacks you checked and found **not** to apply, with the reason. An unexamined attack class is not a clean result — say that it was not examined.

If the protocol is hand-rolled and has never had hostile review, say plainly that the recommendation is to replace it with a reviewed standard rather than to patch it.
