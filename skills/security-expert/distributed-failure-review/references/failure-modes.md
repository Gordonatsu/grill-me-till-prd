# Concurrency and failure modes

## Time-of-check to time-of-use

Two classic shapes, both still live:

- **Two-phase privileged operation.** Unix `mkdir` allocated storage and then transferred ownership. A user could start it in the background, suspend it after the first step, replace the new directory with a link to the password file, and let the original process resume and hand them ownership of the password file.
- **Check then re-read.** An early multiuser system opened a file by reading it and checking permissions, then read it again if the user was authorised. The user could arrange for the file to change in between.

Systematic methods exist for finding these in file systems, but they still appear at lower levels — system calls under virtualisation — and at higher levels, in business logic. Prevention is not always economical, because propagating changes in security state is expensive. That is a trade to make deliberately, not to accept by default.

## Stale security state and tiered stand-in processing

Card networks cannot keep a complete hot-card list in every merchant terminal: it would mean broadcasting every loss report instantly to tens of millions of devices, and cards would be unusable offline — in remote villages, on aircraft — with unacceptable cost and delay elsewhere. So there are tiers:

- Below a floor limit, the terminal processes offline against a local list.
- Above it, online verification with the merchant's bank, which knows local hot cards and actively abused foreign ones.
- Above a further limit, referral to a network with a reasonably current international list.
- The largest transactions go to the issuing bank.

In effect only local or large transactions are checked immediately before use.

A more centralised service can work better for bad terminals: about half the world's ATM transactions use a service that alerts subscribing banks when someone tries a stolen card or guesses a PIN wrong. Criminals take a handful of stolen cards to one machine and try them one by one; the service keeps a list of the 40 ATMs most recently used for attempted fraud, and subscribing banks decline all transactions there for maybe half an hour. Most thieves do not understand this and throw the cards away.

**Review question:** what is each tier's exposure window, and what does an attacker get by staying under each threshold?

## Publish-register-notify

A robust authorisation pattern for distributed systems. A hotel takes a pre-authorisation on a credit card — "I will want to debit up to $500 soon" — implemented by separating authorisation from settlement. If the card is cancelled the next day, the bank calls the hotel. Failure modes are tricky, and the model does not generalise: the issuer may not want to run a callback service, and the customer may object to the issuer learning everywhere they transact. Passports are the opposite case — governments will not guarantee them, and citizens would object to a record of every presentation.

The general distinction is between credentials whose use creates an obligation on the issuer, and those whose use changes no important state beyond a log entry.

## Order of updates

Deciding the order in which transactions are applied has no clean solution. A credit of $500,000 and a debit of $400,000 arriving at a government account may not care about order; the same two arriving at a personal account very much do.

The traditional bank algorithm batched overnight and applied all credits before all debits, with device input first journalled and then reconciled. Bounced payments then have to be reversed — and where cash has already gone from an ATM, customers end up borrowing without authorisation. Real-time gross settlement books transactions in arrival order, with subtle downsides: the real-time retail system is often an overlay on a platform that still works by overnight updates, and outcomes come to depend on human, system and network vagaries, which matters when very large payments move between institutions.

Blockchains were proposed as a solution to inconsistent update. Energy costs rule out proof-of-work for most applications, and in practice the cryptocurrency community relies heavily on off-chain mechanisms that look like checking accounts: disconnected applications propose tentative updates, later reconciled onto the main chain. There is no magic solution in the general case.

Where order does not matter — passports care about creation and expiry, not the order of visa stamps — say so and simplify.

## Deadlock

Two systems each waiting for the other to move first. It gets complex with multiple hierarchies of locks distributed across systems, some of which fail, and where failure means the locks themselves are unreliable.

Deadlock is not only technical. Manual processes leave room for a fudge; when everything becomes software, that room disappears. The battle of the forms is the business version: one company orders on its own terms, another accepts on its own, and trading proceeds. As trading became electronic, the winner became whoever could compel the other to trade through their website and so accept their terms. Firms increasingly try to make things fail in their favour, and the resulting liability games have negative outcomes for both security and safety.

## ACID, convergence, and entropy

ACID — atomic, consistent, isolated, durable — is the motherhood-and-apple-pie of state-updating protocols. These properties can be too much, or not enough, or both. Each can fail or be attacked in obscure ways, and often it is sufficient to design for **convergence**: if transaction volume tailed off, state would eventually be consistent throughout. Convergence usually relies on semantic tricks such as timestamps and version numbers, and is often enough where transactions are appended rather than overwritten.

Real systems also need to survive the unrecoverable. Apparent deficits and surpluses turn up constantly; payment gateways guess fields that national systems disagree about; people exploit vulnerabilities nobody understood until later, if ever. In the end things get fudged with a correction factor and a target for keeping it below an annual threshold. Decide whether that is acceptable here, and what the threshold is.

## Durability versus recoverability

Phishing and keylogging mean that at any time a small but nonzero proportion of accounts are under criminal control, and money moves both from them and through them. When a compromise is detected the bank freezes the account and may reverse recent payments; attackers route funds through institutions and jurisdictions that do not reverse, or do so slowly and grudgingly.

This sets up a genuine tension between the recoverability and resilience of the payment system, and transaction durability and finality. Neither answer is free. State which one this system chose and whether the choice is visible to the people relying on it.

## Secure time

Authentication protocols can be attacked by inducing clock error, so trusting a random external time source is not enough.

- **Cinderella attacks.** A security-critical program with a time-locked licence — a firewall, say — can be disabled by winding the clock forward. With safety-critical IoT devices using time in poorly understood ways, large-scale service denial becomes a concern.
- **Time is harder than it looks.** Leap seconds cannot be predicted but must be broadcast; some minutes have 61 or 62 seconds; much of the world does not use the Gregorian calendar.
- **Sources have their own failure modes.** GPS can be jammed. Radio clocks cost money. Abandoning absolute time for Lamport time — caring only whether A happened before B — is often sufficient. Google does not use time in its internal certificates, using ranges of serial numbers coupled to a revocation mechanism instead.
- **NTP needs care.** It has clock voting and server authentication, and is dependable enough for many purposes, but hardcoding a specific public NTP server into a consumer product has swamped university servers twice, and since 2016 NTP servers have been used as denial-of-service force multipliers. If you deploy many devices outside your network that rely on NTP, think hard about which servers to trust.

## Byzantine failure

If a component fails — or can be induced to fail — by giving a *wrong* answer rather than no answer, it is much harder to build a resilient system around. Fail-stop components, or ones that can be quickly identified and blacklisted, are far more useful.

With three generals and one traitor, the traitor can tell one colleague "attack" and the other "retreat", and the honest colleagues cannot tell which of them is lying. The problem has a solution only above a threshold of honest participants. If the generals can sign their messages, no general dares say different things to two different colleagues — which illustrates the power of digital signatures and of end-to-end security mechanisms generally.

**Review question:** if a replica is compromised and returns plausible wrong answers rather than failing, does the system notice, and how quickly?
