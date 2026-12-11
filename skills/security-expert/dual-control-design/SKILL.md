---
name: dual-control-design
description: Design a control needing more than one person — threshold and shared-control schemes, secret sharing, two-person admin rules, key ceremonies, multisig. Use when one compromised account must not act alone, or for "who can release this".
---

# Dual Control Design

Use this when the requirement is that no single person — however senior, however compromised — can complete an action alone.

## 1. State the rule, not the mechanism

Write the rule as who must agree, under what conditions, and what happens if they cannot be reached.

- Any two of five? All three of three? Two of one group and one of another?
- Does the rule need to survive the loss of a holder? Nuclear systems used two-out-of-n control with n large enough that at least two keyholders survive combat losses.
- Is there an emergency path, and who authorises it? An emergency path that bypasses dual control is the whole security of the system.

## 2. Choose between splitting, adding and threshold

Three ways to require two people, with different properties:

- **Split the secret.** Give half the key to each of two people. Doubles the key length needed, because the original security parameter must hold even if one holder is suborned.
- **Split into additive shares.** Give each a number that sums to the key. This is how ATM keys are managed. Same doubling problem.
- **Threshold secret sharing.** Each holder gets a share; any authorised subset reconstructs, any smaller subset learns nothing. The general construction embeds the secret as a point in a geometric object — a line for a two-of-n rule, a plane for three-of-n — and gives each holder a random point on it. Any two points on a line recover it; any three points on a plane recover that.

Threshold schemes generalise to "any two cabinet ministers, or any three generals, or a minister and two generals", and inspired threshold signature schemes. That is what lets a product enforce a rule like "any two vice-presidents may activate a cold wallet".

**Pick threshold sharing when the rule is more complex than two-of-two, when you need the secret to survive holder loss, or when shares must not reveal anything alone.**

## 3. Get the delegation rules right

This is where dual control usually breaks.

- The death or departure of a holder must not hand their deputy both halves. Design the succession rule explicitly.
- Delegation must not let both keys fall into one pair of hands. If Alice can delegate to Bob and Bob can delegate to Carol, check whether Alice and Carol can be the same person through two hops.
- In banking, it may take two officers to release a large payment — and the delegation rules must not collapse that to one.

## 4. Consider collusion and compulsion

- **Collusion.** Insiders may conspire. The classic case is pay-TV, where a pirate buys several dozen subscriber cards and reverse-engineers them, so the operator wants robustness against many compromised subscribers — the traitor-tracing problem.
- **Compulsion.** A threshold scheme does not help if an attacker can compel the holders. Dual control raises the cost of coercion; it does not eliminate it. Say so rather than claiming the control is absolute.

## 5. If the action is an authentication, consider unconditionally secure codes

One-time authentication codes apply a keyed transformation to a message to produce a short tag. Because the key is used once, the protection is independent of the attacker's computational resources — the authentication equivalent of the one-time pad.

The design subtlety is that impersonation and substitution have different success probabilities. If an instruction is encoded as a three-digit number, one command as even numbers and the other as odd, with authenticity vouched for by a remainder modulo 337, an attacker who has taken the channel has a 1-in-337 chance of impersonating the commander — but once they see a valid message, adding 337 converts it to the other command, so the substitution probability is 1. Size the tag against both, not just the first.

Authentication codes may or may not provide secrecy, and may or may not use an arbitrator — and you might want several arbitrators so none is individually trusted.

## 6. Check the maintenance and recovery path

Dual control on the *use* of a key raises a second question: how do you maintain the device holding it?

- Can a maintenance engineer service the device without learning the unlock code? Introduce one-wayness: derive this device's code from the universal unlock, not the reverse. Public-key cryptography or a one-way function both work.
- Is there a re-keying path if a crisis authorised something that was then stood down?
- Is the state of partial approval tracked? Dual control requires keeping track of which transactions have been approved by one party and are waiting for a second — which means the system holds intermediate state, and that state is itself sensitive.

## 7. Check the surrounding incentives

Dual control is a separation-of-duty policy, and separation of duty is a policy, not a mechanism. Who decides what "appropriate" separation means? If the answer is a checklist from an audit firm, check whether the controls are real risk reduction or formal compliance — and whether any of them are actively harmful.

## Output

State the rule, the mechanism, the delegation and succession rules, the emergency path, and the partial-approval state handling. Name the single point at which the control collapses to one person, and say whether that is acceptable.
