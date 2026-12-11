# Defences, and how much they are worth

## What actually helps

**Constant-time implementation.** Make the observable behaviour independent of the secret: no secret-dependent branches, no secret-dependent memory indexing, no secret-dependent variable-time instructions, and constant-time comparison of secret values. Verify the compiled output, not just the source — compilers reintroduce branches.

**Blinding.** For public-key operations, randomise the computation so that timing and power measurements do not correlate with the secret. It was available as an option in a major crypto library for years before a widely deployed server actually used it. Check that the option is on.

**Masking.** Introduce random offsets into each round and recompute the S-boxes to compensate, so the implementation differs on every invocation. This also mitigates fault attacks, which is why it is recommended for public-key algorithms as well as symmetric ones.

**Randomised clocking.** Makes trace alignment harder, which raises the cost of differential power analysis.

**Session keys derived per transaction.** A protocol-level defence: if the key used to compute a MAC is a session key derived from an on-card master key by encrypting a counter, then no two ciphertexts visible outside the device are ever generated under the same key. This removes the attacker's ability to collect many traces under one key, without changing the cipher.

**Dedicated crypto engines.** The more expensive smartcards have hardware engines for modular multiplication and for AES, implemented in constant time. As these become ubiquitous, timing attacks on those primitives stop being a concern — and new problems appear, because a crypto processor is a new component with its own attack surface.

**Noise.** Covert channel capacity can be limited by introducing noise; some machines have had randomised system clocks for exactly this purpose. Some capacity almost always remains.

**Physical distance and shielding.** The classical answer to emanations. Usually impractical for a software system, and irrelevant if the attacker is on the same machine.

**Reducing what is shared.** Fixed resource slices, per-tenant isolation, no shared caches or locks where the threat model requires it. This is where covert channels are actually addressed, and it is expensive.

## The limits of each defence

- Constant-time code does not stop cache attacks. A cache miss activates a lot of circuitry to read nonvolatile memory, so power and electromagnetic traces still reveal it. Timing equalisation is not enough.
- Blinding and masking are implementation properties that can be broken by a compiler, a microcode update, or a new side channel. They need testing, not assumption.
- Testing a device for differential power analysis resistance is not straightforward. It needs a laboratory, and a determination to look.
- Session keys do not help if the master key is extracted.
- Dedicated hardware moves the problem rather than removing it: hardware crypto engines have been broken through their APIs, their key type systems and their microcode.

## How to judge proportionality

Two failure modes, in opposite directions.

**Overstating the threat.** A study of 88,000 apps from a major app store found over 12,000 had the means to exploit side channels to observe other apps or system data, or to communicate in ways they should not — but only 61 actually did. Most side channels stay academic.

**Understating it.** The techniques get cheaper. Software radios make classical emanation attacks available to hobbyists. Machine learning improves attacks from emanations through power analysis to social channels. Software gets passed around, and attacks get honed. As devices multiply, so do channels. It is a good bet that some channel will scale up into a billion-dollar issue.

## The questions that decide it

1. **What is the secret worth?** A one-bit-per-second channel is tolerable for large files leaking between clearance levels and lethal for a 256-bit key. This asymmetry is why keys get special-purpose hardware and documents do not.
2. **How close can the adversary get?** Network timing, same-machine code execution, physical handling, and in-room observation are four very different threat levels.
3. **Is the leak repeatable?** An attack needing a million decryptions against a live server is a different proposition from one needing a few hundred encryptions on a card the attacker holds. Session-key derivation exists to make the first case look like the second.
4. **Is exploitation automated or manual?** An attack that needs a skilled operator with a scope and a laser is not the same risk as one an app can run.
5. **Does the defence survive the platform?** A microcode-updatable enclave, a compiler you do not control, or a library whose constant-time path you have not verified can each undo a defence you believed you had.

## What to report

Name the channel, the adversary position it needs, the secret that leaks, whether the leak is one-shot or repeatable, and whether exploitation is practical now or only in a laboratory. Then name the specific defence — blinding, masking, session keys, constant-time comparison, isolation — rather than recommending caution in general. If the honest answer is that the channel is real but not currently exploitable at this adversary position, say exactly that, and say what would change it.
