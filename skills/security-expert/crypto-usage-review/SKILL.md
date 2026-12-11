---
name: crypto-usage-review
description: Review how code actually uses crypto — primitive and mode choice, unsafe library defaults, integrity coverage, key lifetimes, and whether an HSM, enclave or full-disk encryption delivers what it claims. Use for "is this encryption done right".
---

# Crypto Usage Review

Cryptographic systems are not magic. They have bugs and have to be patched like anything else. The failures are almost never in the mathematics — they are in the mode of operation, the default the library chose, the missing integrity check, the key that lives too long, or the assumption that the platform underneath is trustworthy.

## 1. Establish what the crypto is for

Before reading a single call site, state the property being bought.

- Confidentiality, integrity, authenticity, or a combination? Most real systems need all three and implement one.
- Who is the attacker, and what can they reach — the network, the disk, memory, the host operator, the cloud provider?
- What is the failure mode if the crypto is bypassed entirely?

If the answer is "compliance", say so, and check whether the control achieves anything beyond a tick-box. Encrypting a storage bucket whose real failure mode is negligent access control is compliance, not security.

## 2. Identify the primitive and the mode

A block cipher on its own encrypts one block. Everything else is a mode of operation, and the mode is where applications break. Read `references/modes-and-primitives.md` before judging a call site.

- Is a block cipher in ECB mode on anything longer than one block? ECB leaks plaintext structure and permits cut-and-splice along block boundaries.
- Does encryption come with integrity? CBC and counter mode do not protect message integrity on their own. If a payment message can be modified in flight, the encryption is not doing the job the designer thinks.
- Is the authentication tag verified before any decryption result is used or any error is returned?
- Does an error path distinguish "bad padding" from "bad tag", by message or by timing? That distinction is a padding oracle.
- Is the IV or nonce unique per encryption under the same key? Reused keystream is catastrophic for additive stream ciphers.

## 3. Check the library defaults

Cryptographic APIs are a recurring source of real breaches because they induce unsafe defaults — encrypting long messages in ECB, making the authenticated mode opt-in, accepting a null IV. Developer-facing usability of crypto APIs is a security property in its own right.

For every call site, check what the library does when the caller passes nothing, and whether the code relies on that. Do not accept "the library handles it" without naming the mode and the tag length.

## 4. Check key sizes, lifetimes and storage

- **Size.** 128-bit symmetric keys are the modern default and are not the weak point. Anything near 80 bits is within reach of a well-resourced attacker.
- **Lifetime.** How long does each key live, what forces rotation, and what is the blast radius of one compromised key?
- **Storage.** Where does the key sit at rest, in memory, in logs, in backups, in crash dumps?
- **Derivation.** A key derived from a password must be slow and salted. A disk key derived from a user password can be attacked offline at whatever rate the attacker can afford.
- **Destruction.** Deleting a row does not destroy a key that survives in backups or audit trails.

## 5. Check the platform, if there is one

Read `references/case-studies.md` for what has actually gone wrong with full-disk encryption, HSMs, enclaves and blockchains.

The recurring lesson: a trusted component talking to a less trusted one will be probed with unexpected combinations of commands. The HSM attack that extracted PIN derivation keys was not a cryptographic break — it was a chain of ordinary transactions ending in combining a key with itself to produce an all-zero key that the type system still accepted as a valid non-exportable working key.

Ask what the platform actually protects, from whom, and what configuration and patching burden it adds. Featuritis is the root cause of most security-module breaks: APIs grow until they break.

## 6. Check for the false sense of security

- Does the system treat "encrypted" as "safe"? Full-disk encryption does not help if the password was seen or guessed, or the machine was left awake.
- Does the design assume an attacker cannot run code on the same machine? For enclaves, a capable motivated opponent who can run code alongside you is close to unbeatable.
- Is anyone relying on a blockchain for a property it does not provide? Immutability does not fix a broken link between the tally and the chain.

## 7. Check abusability

Encryption that protects you also protects the attacker. Widely available full-disk encryption plus cryptocurrency is what made the modern ransomware wave possible: the gang encrypts your backups, then sells you the key. Ask what your crypto lets a malicious actor do to someone else, and what happens when a user believes the crypto is magic and therefore does not report an incident.

## Output

For each finding: the call site or design element, the property that fails, the concrete attack, severity, and the minimal fix — naming the mode, tag and key handling explicitly rather than "use stronger crypto".

List what you checked and found sound, and what you could not assess. If the code uses a bespoke construction, say plainly that the recommendation is to replace it with a standard one rather than to tune it.
