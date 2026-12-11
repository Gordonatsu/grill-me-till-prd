# Password systems

Passwords are hard to think of a worse authentication mechanism for, given what we know about human memory: people cannot remember infrequently used or frequently changed items, cannot forget on demand, find recall harder than recognition, and find non-meaningful words harder still. Review them as a system, not a field.

## The components

1. **The logon page** — registration, strength checking, subsequent logons.
2. **Recovery** — security questions, email, SMS, app, hardware key, or a human.
3. **The checking protocol** — encrypting in transit, local comparison, or remote checking.
4. **Synchronisation across devices** — and blacklisting a stolen phone without resetting every service it could reach.
5. **Intrusion detection** — raising an alarm when a password is used somewhere it probably should not be.
6. **Single sign-on** — one logon for many sites.

Outsourcing identity management can make business sense: support costs for recovery are real, and intrusion detection works best at scale. A large provider knows you are in Scotland when your password is used in Peru; a small site cannot. The main source of attempted password abuse is one firm being hacked and its email/password pairs being tried elsewhere — big firms spot that quickly, small ones do not.

## Recovery

Security questions are the classic failure. Near-public information is often easier to guess than the password, and the problem compounds because everyone asks the same questions.

A thorough analysis of security questions found: a 19.7% attacker success rate against "favourite food" in English; 37% of people gave wrong answers, sometimes to make them stronger and sometimes not; 16% of answers were public; and 40% of English-speaking US users could not recall their own answers when needed, while twice as many could recover accounts using an SMS reset code.

Email recovery is adequate where compromise is of little consequence. For important accounts — banking, and email itself — standard practice is a second factor. SMS stops all bulk password guessing by bots, 96% of bulk phishing and 76% of targeted attacks; an app improves the last two to 99% and 90%. But SMS depends on phone companies being careful about who gets a replacement SIM, and many are not. SIM-swap fraud began in South Africa in 2007, became the main form of bank fraud in Nigeria, then spread to the US — first for valuable social accounts, then cryptocurrency exchanges, then banking generally. Attackers have also exploited SS7 to wiretap phones remotely and steal codes.

**The rule:** a system is only as strong as its weakest fallback. Check the whole chain, including the human at the end of it.

## Entry

If a secret is too long or complex, users have difficulty entering it correctly, and if the operation is urgent that has safety implications. Product activation codes that are hard to enter generate expensive support calls.

The move from laptops to phones made composition rules genuinely annoying, pushing people towards longer, simpler secrets such as three- or four-word passphrases — which then have their own entry-error problem. One prepayment meter system solved entry errors by printing twenty digits in two rows, three groups of four then two. Nuclear firing codes are only twelve digits, because experiments suggested that was the maximum conveyable reliably by operators under extreme stress over improvised channels.

**Interface design** matters more than it sounds. Some cash machines have a vertical keyboard at head height, sized for the men who designed them, exposing shorter users to shoulder-surfing. UK banks found 20% of users never shield their PIN — and then used that to blame customers rather than designing better entry devices. Many people are uncomfortable shielding a PIN because it signals distrust.

**Trusted path.** A trusted path is a means of being sure you are logging into a genuine machine through a channel not open to eavesdropping. False-terminal attacks go back to the dawn of time-sharing: a program that looks exactly like the logon screen saves your password, says "sorry, wrong password", and vanishes into the genuine program. You assume you mistyped and try again. Windows had a secure attention sequence for this, and removed it in Windows 10 because almost nobody understood it.

**Timing.** The TENEX operating system checked passwords one character at a time and stopped at the first mismatch, so rejection latency revealed how many characters were right — reducing an exponential search to a linear one. The same class of mistake recurs in embedded systems: a remote car lock lit an error LED as soon as a wrong byte arrived, and some smartcards leaked the PIN through a power surge when the retry counter was written to EEPROM, detectable in time to reset the card before the write completed.

## Storage

The right way: generate a random salt, combine the password with it using a slow cryptographically strong one-way function, and store both salt and hash.

Failures seen in the wild: a bank that issued every customer the same PIN by mistake, undiscovered until thousands of cards shipped, because the procedures meant nobody at the bank ever saw anyone else's PIN; a biometric access-control vendor leaving a database with over a million IDs, plaintext passwords, fingerprints and facial data unprotected online, where researchers who found it could add themselves as users.

**Audit logs are a hazard.** Failed-login logs accumulate real passwords, because users get the username and password out of phase. Someone who sees a failed login for a non-existent user called `e5gv*8yp` has a password to try against every valid account.

**Credential stuffing** remains live: breached credentials are tried elsewhere to catch reuse. Countermeasures include deception at every layer — honeypot systems that alarm if anyone logs on, honeypot accounts, and password canaries (bogus encrypted passwords attached to genuine accounts).

## Retry handling

Three options, and the choice has consequences:

- **Lockout.** A bank freezes a card after three wrong PINs. Freezing an online account after three wrong passwords opens a denial-of-service surface, and service can also fail by accident when stale credentials repeat.
- **Throttling.** What most commercial sites use.
- **Protective monitoring.** Preferred in military systems, where even throttling could let an enemy who reaches the network jam it with false logons — with a plan to abandon rate limiting in a crisis.

Doing it properly means: penalise guesses at weak passwords, or an attacker gains by guessing them first; be more aggressive when protecting users who chose weak passwords; and do not punish IPs or clients that repeatedly submit the *same* wrong password.

## The attack taxonomy

Guessability depends on password entropy and the number of allowed guesses, within a specific threat model:

1. **Targeted attack on one account** — a rival guessing a colleague's logon.
2. **Any account belonging to a specific target** — a foothold anywhere you have an account.
3. **Any account on a target system** — the classic phisherman laundering money through any account at a target bank.
4. **Any account on any system** — spam relays, or a beachhead on any machine in a target company's domain.
5. **Breach one system to penetrate a related one** — moving inland from a beachhead.
6. **Service denial** — blocking one user or the whole system.

This taxonomy changes the answer. An army with a million possible passwords and a million users, with an alarm after three bad attempts on any account, is defeated by trying one password against every account. Rate control has to apply across all accounts, not just per account.

With a commercial site, 100 guesses a second may mean one compromised account per second because of poor password choices. That may be tolerable at 100 million accounts — but identifying the source of industrial-scale guessing is still worth it, and blocking by IP is harder than it looks.

## Server-to-server passwords

Do not stop at end users. Subsystem mutual authentication has few mechanisms enforcing password quality, well-known defaults persist (the Java trusted keystore password is `changeit`), and development teams share passwords that end up in live systems. Server passwords appear in scripts and plaintext files that end up in shared drives or log aggregators. Named keys routed through a hardware security module fix this and cost real money; components hosted at different providers make adoption a coordination problem. Think about password practice beyond the login box.

## Password managers and going passwordless

Where a user must hold many credentials, a manager changes the trade-off from memorability to a single well-protected secret — and that secret's recovery path becomes the whole security of the account. Review that path with the same rigour as the primary one.
