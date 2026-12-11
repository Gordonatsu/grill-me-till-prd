---
name: side-channel-review
description: Review code and platforms for leakage through channels nobody designed — timing, power, cache and microarchitectural state, fault injection, EM/RF, acoustic, sensor. Use for secrets in shared or hostile environments, "is this constant time".
---

# Side Channel Review

Side-channel attacks subvert security through emanations rather than through the algorithm. The channels range from unintentional radio-frequency and conducted electromagnetic signals, through leakage via shared computational state, to the sensors in modern phones, to social context.

Which channels pose a real threat depends on the application, and most will remain of academic interest most of the time. But occasionally they bite, and when they do they tend to bite hard: the security engineer needs to be aware of the risks rather than able to enumerate every paper.

Read `references/channel-taxonomy.md` for the channels and `references/defences-and-tradeoffs.md` for what actually helps.

## 1. Establish the adversary's position

The channel available depends entirely on where the attacker can get to. Ask, in order:

- Can they observe network timing to this service?
- Can they run code on the same machine, in the same container, or on the same CPU?
- Can they measure power, electromagnetic emissions, or sound from the device?
- Can they hold or handle the device — a card, a token, a phone?
- Can they see the device's screen, its indicator lights, or the room it is in?
- Can they install an app on the same device?
- Can they observe the surrounding business process — deliveries, schedules, who calls whom?

Every answer you can give "no" to removes a whole family. Every answer you cannot give "no" to is a channel to review.

## 2. Check the secrets, not just the crypto

Side channels leak whatever the computation does, not just keys. Review:

- **Keys and passwords** — including comparison code, which is where timing leaks most often
- **PINs and retry counters** — a decrement that triggers an EEPROM write produces a detectable current surge
- **Error paths** — distinguishing failure modes by message or latency
- **Padding and parsing** — protocol and implementation features leak, not only the cipher
- **Branch structure** — any conditional that depends on a secret
- **Memory access patterns** — cache misses are visible in both time and power
- **Business facts** — whether an operation happened at all

## 3. Check constant-time claims properly

Constant-time means the observable behaviour does not depend on the secret.

- Does the code avoid secret-dependent branches and secret-dependent memory indexing?
- Does it avoid secret-dependent variable-time instructions — division, shifts by secret amounts?
- Is the comparison of secrets done with a constant-time routine, or with a short-circuiting `==`?
- Is the *compiler* able to reintroduce a branch? Constant-time source is not constant-time machine code; check the build.
- Does the platform's crypto library provide a vetted constant-time path, and is it actually being used?

Remember that making encryption take the same number of clock cycles does not stop cache attacks, because a cache miss activates a lot of circuitry regardless of the timer.

## 4. Check shared state

Covert channels arise when a process can signal by affecting a shared resource — filling a disk, consuming CPU, sequential process IDs, shared file locks, last-access times, and many others. Reimplementing all of these in a multilevel-secure way is an enormous task.

- What is shared between tenants, processes, containers or apps on this platform?
- Can one party's load be observed by another?
- Can a shared interrupt, lock or cache be modulated?
- Is there noise, or is the channel clean? Some covert-channel capacity almost always remains; the question is how much, and whether it is enough for the secret in question.

The historical benchmark is one bit per second — enough to make leaking large files hard, and trivially enough to leak a 256-bit key. That asymmetry is why keys get special-purpose hardware.

## 5. Check the sensors and the surroundings

Modern devices carry microphones, accelerometers, gyroscopes, cameras and radios. An app that can read them can infer a great deal about what another app is doing — including keystrokes, PINs and unlock patterns.

Ask what the platform grants to ordinary apps, what the app actually requests, and whether the sensitive operation runs in an environment that isolates it from sensor access. Note that an execution environment protecting the keystroke path does not help if another app can infer the same keystrokes acoustically.

## 6. Check the social and contextual channels

Application-layer side channels are often overlooked and often high-impact. Information from one context ending up in another is where most real privacy harm comes from.

- What does the system reveal through its side effects — notifications, emails, delivery records, timing, third-party callbacks?
- Does a sensitive fact leak through an innocent channel? One insurer's failure to recall a patient for a screening test leaked that the test had already been done at a clinic whose visits are specially protected.
- Does any "de-identified" data crossing a boundary carry more inference power than assumed?

## 7. Judge the threat proportionally

Two opposite errors are common.

**Overstating.** A large study of 88,000 apps found over 12,000 had the means to exploit side channels to observe other apps or system data, but only 61 actually did. Most side channels remain academic.

**Understating.** The techniques get cheaper, not dearer. Software radios make classical emanation attacks available to hobbyists; machine learning improves attacks from emanations through power analysis to social channels; and as devices multiply, so do channels. Some channel will scale up into a billion-dollar issue — it is a good bet that one will.

**Judge on:** what the secret is worth, how close the adversary can get, whether the leak is one-shot or repeatable, and whether exploitation is automated or requires a skilled operator with hardware.

## Output

For each finding: the channel, the adversary position it requires, the secret or fact that leaks, the signal's repeatability and bandwidth, whether exploitation is practical today, severity, and the minimal fix — naming the specific defence rather than "be careful".

State which channels you ruled out and on what basis. If you cannot establish the adversary's position, say so and stop rather than producing a generic list.
