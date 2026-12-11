---
name: biometric-system-review
description: Review a biometric design for FAR/FRR trade-offs, verification vs identification statistics, spoof recordings, population variation, collusion and template privacy. Use before building or buying fingerprint, face, iris or voice auth.
---

# Biometric System Review

Biometrics have gone mainstream, and they carry non-trivial problems that are mostly not about the algorithms. Work through these before accepting a design.

## 1. Verification or identification?

This is the first question and it changes everything.

- **Verification** — the subject claims an identity and the system checks one template. One comparison.
- **Identification** — the system searches a database for a match. Many comparisons.

The birthday theorem makes identification much harder. With 10,000 biometrics in a database there are about 50 million pairs. Even with a false-accept rate of one in a million, the likelihood of at least one false match rises above one-half once somewhat over a thousand people are enrolled.

**A system designed for authentication may fail when relied on for evidence.** If the design blurs the two, that is the finding.

## 2. Check the error-rate trade-off, and be sceptical of combinations

- What are the false-accept and false-reject rates, measured on what population, under what conditions?
- Does the design assume combining two biometrics lowers the error rate? A combination usually improves one of the two rates while making the other worse. Two burglar alarms reduce the chance both are defeated and increase the number of false alarms.
- Where is the threshold, who sets it, and what is the business cost of each error type?

## 3. Check freshness and the recording attack

Most biometric systems can in theory be attacked with suitable recordings: moulds of fingerprints, photos on a contact lens for iris scanners, recorded voice.

- Is the device attended or unattended? Unattended operation is tricky. Where fingerprints pay pensions, there are persistent tales of a grandmother's finger in a pickle jar being the most valuable thing she bequeathed.
- Is there a liveness or challenge mechanism? Voice systems can demand an unpredictable phrase; one residence-permit app recorded video of the face while colours changed on the screen.
- Note the asymmetry: making a mould from a good fingerprint is easy, but the casual prints people leave on doorknobs and glasses are often too smudged to pass an identification system. Attacks are possible and do happen — do not dismiss them, and do not overstate them.

For forensic use, freshness is a different problem. The age of a fingerprint cannot be determined directly, and prints on publicly accessible surfaces say little — a print on a bank door says much less than a print in a robbed vault. If a suspect's prints are on a bank counter and they claim a visit three days earlier, they may be convicted by the fact that the counter is polished every evening. Cleaning procedures end up inside the trusted computing base.

## 4. Check the environmental assumptions

Noise, dirt, vibration and unreliable lighting all take their toll. Speaker recognition is vulnerable to alcohol and stress.

Ask what has changed since the design was specified:

- Closed system → open system
- Small population → large population
- Attended → stand-alone
- Cooperative subjects → recalcitrant subjects
- Verification → identification

Each of these transitions has broken systems.

## 5. Check who the system fails

Most biometrics are not equally accurate for all people, and some people cannot be enrolled reliably at all.

- Elderly people and manual workers often have damaged or abraded fingerprints; some people deliberately damage theirs.
- Dark eyes and large pupils give poorer iris codes.
- Disabled people with no fingers or no eyes risk exclusion — one reason a national ID system uses both irises and fingerprints.
- Illiterate people who make a mark are more exposed to signature forgery.

Engineers sometimes dismiss such subjects as "goats". A system that puts the disabled, the poor, the old or ethnic minorities at greater risk of impersonation is socially regressive, may be defeated by legal challenge, may be defeated by villains pretending to be disabled, and may be unlawful. One national passport app was deployed despite its developers knowing it did not work properly for black people.

Test on substantial and diverse populations before deployment. Look for the "lambs" who are easy to impersonate and the "wolves" who are good at impersonating others, not just the average case.

## 6. Check collusion and compulsion

- **Collusion.** Alice opens an account, her accomplice Betty withdraws from it, and Alice complains of theft with a watertight alibi. Alice can also degrade her own enrolment deliberately — several childish sample signatures to force a lower threshold, weeks of bricklaying to wear her fingerprints flat, registering for voice recognition while drunk.
- **Compulsion.** In some jurisdictions police will hold a finger to a phone to unlock it, or pin a head and point a phone at a face. A biometric cannot be changed, and it can be taken. If the threat model includes coercion, a biometric alone is the wrong control.

## 7. Check the privacy claim about templates

Vendors often claim their product protects privacy because it stores a template rather than an image — "somewhat like a one-way hash, from which you cannot be identified" — and therefore that biometric data is not personal data and can be passed around freely.

That claim does not survive a hill-climbing attack. Given a recogniser that outputs how close an input is to a target template, an attacker successively alters an input image to increase the match; on tested systems this converged rapidly on a recognisable image of the target, and a printout of it was accepted as the target's face. The technique generalises to other biometrics, including fingerprint systems.

**Treat biometric templates as sensitive personal data. Do not accept "it's a hash" as a privacy argument.**

## 8. Check what happens when human and machine disagree

Iris data cannot be matched by unaided humans at all — most of the iris code is phase information the eye is not sensitive to. So what happens when a guard and a program disagree about whether a face matches a file photo?

Systems should support and empower human cognition and work within social norms. Engineers tend to treat users as a nuisance that must adapt. A fingerprint database that presents its single most likely match to an examiner biases them in its favour; showing the three best matches plus two poor ones tests alertness, at the cost of annoyance. Decide which trade the design makes, deliberately.

## 9. Check the boring failures too

The usual crop of bugs, blunders and complacency applies. A vendor of biometric building-entry systems left a database with over a million IDs, plaintext passwords, fingerprints and facial data unprotected online; researchers who found it could add themselves as users. A ride-hailing firm lost its London licence partly because a photo-checking bug let banned drivers re-register.

Any system believed to be infallible makes its operators careless enough to break it.

## Output

State whether the design is verification or identification, the measured error rates and the population they were measured on, the freshness and liveness story, which environmental assumptions are load-bearing, which populations are disadvantaged, the coercion and collusion exposure, and whether the template privacy claim holds. If a biometric is the wrong control for this threat model, say so.
