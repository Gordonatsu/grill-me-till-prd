---
name: usable-security-review
description: Audit a security-sensitive flow for the ways it fails through users rather than cryptography — password entry, storage and recovery, retry handling, trusted path, phishing exposure, hazardous defaults. Use for login, recovery and payment flows, "is this login safe".
---

# Usable Security Review

Most real attacks nowadays target the user. Various kinds of phishing are the main national-security threat, the principal means of building and maintaining cybercrime infrastructure, and one of the principal threats to online banking. Security usability was neglected for decades because it was less glamorous than cryptography or operating systems; that was a serious error.

Since the mid-2010s the same realisation applies to programmers. Many of the security bugs that have broken real systems came from tools that were too hard to use — cryptographic APIs with unsafe defaults, the C programming language, access-control mechanisms that are baffling on first contact.

Usability is a security property. Treat it as one.

## 1. Map the flow and what it asks of the user

Before judging anything, write down the sequence the user performs and what each step demands of them.

- What must the user remember, carry, recognise or decide?
- What happens if they get it wrong — a retry, a lockout, a support call, a lost account?
- Is the security work the user does *for their own benefit*, or for someone else's? Most passwords people are asked to set are not for their benefit. When the security is extracted from the user for the operator's convenience, expect them to route around it.
- Is the operation urgent? If entering a secret badly has safety or financial consequences, entry reliability matters more than entropy.

## 2. Treat authentication as five systems, not one

A password system is not a login box. It is at minimum: the logon page and strength check; recovery mechanisms; the protocol for checking the password; synchronisation across devices; intrusion detection; and single sign-on. A weakness in any one is a weakness in the whole.

Read `references/password-systems.md` and check each component, including the parts users never see.

## 3. Interrogate recovery first

Recovery is often the hardest aspect of authentication, and the most common way in. A system is only as strong as its weakest fallback — a recovery email loop through a provider you do not control, a phone code vulnerable to SIM swap or mobile malware, or a human open to social engineering.

- Are there security questions? Near-public information is often easier to guess than the password itself, and everyone asks the same questions. One large study found a 19.7% success rate against "favourite food" in English, 16% of answers were public, and 40% of users could not recall their own answers when needed.
- Does recovery depend on an email account whose compromise cascades to every dependent account?
- For important accounts, is there a second factor — and is it an app or hardware token rather than SMS?
- Is there a notification path that tells the user a recovery happened?

For celebrities, abuse victims and people in abusive relationships there may be no usable secrets at all. Design for that case rather than assuming it away.

## 4. Check entry, storage and retry handling

- **Entry.** Can the secret be entered reliably on the devices users actually have? Rules like "one upper, one lower, one digit, one symbol" are fiddly on a phone. Is there a trusted path — a way to be sure you are typing into a genuine prompt rather than a fake one?
- **Storage.** Salted, slow, one-way hash, with the salt stored alongside. Check that failed-login logs are not accumulating real passwords from users who got the username and password out of phase.
- **Retry.** Lockout, throttling or protective monitoring — and does the choice create a denial-of-service surface? Penalise guesses at weak passwords, be more aggressive for users who chose weak ones, and do not punish a client that repeatedly submits the same wrong password.

## 5. Check the deception surface

Read `references/deception-and-bias.md`. The question is not "can we train users to spot this" but "what does this flow make easy to fake, and what does the user have to notice to avoid it".

- What does a user see that convinces them the page or message is genuine?
- Does the flow ever ask the user to authorise something whose meaning they cannot check?
- Does anything in the flow teach users that an unusual request is normal?

Teaching users to parse URLs is of limited value: if the emotional system takes over when the rational one runs out, a war of technical instruction and counter-instruction against phishers is unsound, because they will be better at it. Safe defaults beat user training.

## 6. Check defaults and choice architecture

The set of choices, their order, and what happens if the user does nothing, is the choice architecture. Most people take the easiest path and assume the standard configuration is good enough.

- Is the default the safe option, or the one the operator prefers?
- Do users have to opt out repeatedly as the architecture changes?
- Does providing granular controls create an illusion of control that causes people to share more? Privacy control settings can give people more rope to hang themselves.
- Does a control make people feel safer and therefore take more risk elsewhere? Testing a safety intervention needs ecological validity — measure it in a realistic setting or you will measure the wrong thing.

## 7. Check abusability and vulnerable users

- Can one user's knowledge of their own credentials compromise another user's account? In global systems where anyone can get an account, assume attackers are already legitimate users.
- Can the flow be used to harass, stalk or lock someone out? Passwords and recovery answers are often easy for a partner to guess.
- Does the design consider people who cannot see, cannot read the language, or cannot use the device the designer had in mind?

## 8. Check that developers can use the mechanism correctly

If the API, the permission model or the configuration surface is easy to get wrong, it will be got wrong, and the finding belongs to the mechanism as much as to the call site. Ask what the library does when the caller passes nothing, and whether the safe path is also the shortest one.

## Output

For each finding: the flow step, what the user must do or notice, the attack or failure it enables, who is harmed, severity, and the minimal fix — preferring changes to the default or the mechanism over changes to user behaviour.

State what you could not assess. Do not report a flow as safe because the happy path works.
