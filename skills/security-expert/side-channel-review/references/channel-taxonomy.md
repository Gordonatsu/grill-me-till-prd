# Channel taxonomy

## Emission security

Unintentional radio-frequency and conducted electromagnetic signals. The historical name is Tempest. The practical point for a modern system: the attack is no longer confined to well-funded agencies. Radios that digitise a signal at the intermediate frequency and do the processing in software are now ubiquitous in cellular base stations, GPS receivers, IoT devices and hobbyist bedrooms, so the equipment needed to receive and decode emanations has become cheap.

## Passive attacks on the device

**Leakage through power and signal cables.** Conducted signals travel along cables that leave the device.

**Leakage through RF signals.** Radiated emissions from buses, clocks and memory.

Both are attacks on the physical device and require proximity.

## Timing analysis

Public-key implementations commonly step through the secret exponent one bit at a time, multiplying when the next bit is one. An attacker guesses the exponent one bit at a time, works out the consequences of the guess for the timing measurements, and checks whether the guess reduces their variance.

This is not theoretical: a remote timing attack against Apache using OpenSSL extracted the private key by timing about a million decryptions. Some implementations offer blinding to prevent it; OpenSSL did, and Apache did not use it. TLS was proved secure in the late 1990s and has had roughly one implementation attack a year since, mostly side channels.

Symmetric ciphers are vulnerable too. AES is susceptible to timing attacks based on cache misses: the attacker predicts whether a guessed value would cause a cache miss on an S-box lookup and verifies against observation. A naive AES implementation can be broken by observing a few hundred encryptions.

**And it is not only the algorithms.** Padding, error handling and other protocol and implementation features leak secrets as well.

## Power analysis

Different instructions have different power profiles, and consumption depends on the data being processed. The main data-dependent contribution often comes from the bus driver transistors, which are large — current may vary by several hundred microamps over several hundred nanoseconds for each bus bit whose state changes. So the Hamming weight of the transition between consecutive bytes is visible, and in some devices the Hamming weight of each byte is too. EEPROM reads and writes give even stronger signals.

A PIN retry counter is a classic target: a wrong guess decrements the counter, causing a sharp current increase as a charge pump prepares to write memory — at which point an attacker may reset the card and try again.

**Differential power analysis** adapts the timing signal-processing idea into an efficient way to extract block-cipher key bits from a collection of power traces, without knowing implementation details. The attacker collects traces for transactions where the plaintext or ciphertext is known, guesses internal state, sorts traces into two sets by the guess, averages each, and compares. A correct guess produces a differential trace with a noticeable peak; wrong guesses look like noise. Repeating per S-box recovers the round keys.

It is non-invasive, so a modified terminal can attack a bank card carried by an unsuspecting customer. Once an attacker has designed a Trojan terminal, many cards can be compromised at little marginal cost.

**Variants.** Electromagnetic analysis moves a tiny pickup coil over the chip surface to pick up local signals. Optically-enhanced position-locked power analysis uses a laser to illuminate a single target transistor for half the runs, giving access to a single bit rather than a Hamming weight. Template attacks build a multivariate model of the device's current draw for the instructions of interest.

A striking demonstration: a worm that took over connected lightbulbs, after an improved power-analysis attack retrieved the AES key used to authenticate firmware updates. The vendor had also relied on a single key present in millions of low-cost devices, used the same key for both encryption and MAC, and had two bugs in the link protocol. Because updates propagated over a mesh radio, malware could spread in a chain reaction from lamp to lamp — self-sustaining in a dense city.

## Glitching and differential fault analysis

Inserting transients — glitches — into power or clock lines can make a device skip a check, misread a comparison, or produce a wrong result that reveals the key when compared with a correct one. Fault attacks are the reason masking is recommended for public-key algorithms as well as symmetric ones.

## Microarchitectural and memory attacks

**Rowhammer, CLKscrew, Plundervolt.** Disturbing memory rows or manipulating clock and voltage to induce faults from software.

**Meltdown and Spectre.** CPU pipelines are long enough that they speculate ahead, executing instructions the current process would not be allowed to execute. The path not taken still loads information into a cache, and the resulting delays leak it. With cunning, one process reads another's memory.

These limit what containers, virtual machines and enclaves can promise, and may stop careful firms from entrusting high-value keys to enclaves at all — prolonging the service life of old-fashioned hardware cryptography.

## Covert channels between processes

Where a machine is shared between high and low, and resources are not allocated in fixed slices, a high process can signal by filling the disk or consuming CPU — storage and timing channels, convertible into each other in practice. Others include sequential process IDs, shared file locks and last-access times.

In distributed systems the problem is harder, because software can initiate network communications. DNS supports covert channels that are hard to block because of the service's legitimate use, and malware has used them to exfiltrate credit card numbers. Such channels easily have enough bandwidth to smuggle out keys.

## Environmental channels

**Acoustic.** Keystroke timing in interactive SSH leaks: each keystroke goes in its own packet, and even a simple hidden Markov model gives about a bit of information per keystroke pair — roughly a factor of 50 advantage in guessing an observed password. Keyboard keys make distinguishable sounds; a neural network trained on a target keyboard recognised them with a few percent error, and with inter-keypress timing plus English statistics, text can be decoded from a recording of a keyboard never physically accessed. PC keys also leak via acoustic emanations from motherboard capacitors above 10kHz. On a phone, one app can recover passwords and PINs typed into another app by listening to screen taps through two microphones — time-difference-of-arrival processing, once the domain of electronic-warfare kit, now in your pocket. Talking over a video call while typing leaks too.

**Optical.** Shoulder surfing and cameras above PIN pads are the obvious cases. More subtle: the diffuse reflected glow from a monitor contains much of the screen information encoded in the time domain, because the phosphors decay over microseconds — a telescope, a photomultiplier tube and image processing can read a banker's screen from the light scattered off their face. Status LEDs driven directly off serial data lines transmit that data optically: 11 of 12 modems tested, 2 of 7 routers, one storage device. A hanging lightbulb vibrates with speech in the room and can be read from across the street with a telescope and photodiode — entirely passive.

**Thermal.** A machine's clock skew, measurable remotely, shows diurnal variation driven by ambient temperature. Anyone who can extract accurate timestamps can measure CPU load, and may be able to locate a hidden machine — longitude from time zone, latitude more slowly from the seasons. Hiding behind an anonymity service may not be as easy as it looks.

**Smudge.** Oily fingerprint residue on touchscreens is an effective way to break pattern locks and guess PINs.

**Motion sensors.** A phone's accelerometer reveals keystrokes from the rocking motion of typing — in uncontrolled settings with users walking, a model classified 20% of PINs and 40% of unlock patterns within five attempts. The gyroscope is better still, allowing a four-digit PIN to be guessed about 80 times better than chance. Camera plus microphone is as good as the gyro, because the phone tilts when you tap. Smartwatches extend this to reconstructing text typed at a normal keyboard — more accurately for the letters typed by the wrist the watch is worn on.

## Social and contextual channels

Application-layer channels are often overlooked and often high-impact. An increase in pizza deliveries to the Pentagon once leaked a forthcoming operation. A patient's visit to a clinic whose records are specially protected leaked when an insurer declined to recall her for a screening test the clinic had already done.

Most real privacy harm comes from information from one context ending up in another — what one philosopher named privacy as "contextual integrity". De-identification of sensitive data does not make it non-sensitive, however long policymakers and the industry have pretended otherwise.

## What to do with this list

Do not enumerate it at the user. Use it to answer one question: **given where the adversary can get to, which of these channels reach the secret, and is the leak repeatable?** Most of the time the answer is one or two channels, not twenty.
