# Opponent profiles

Classify by motive first, then by capability, opportunity and how the attack scales. You cannot defend against everything and still do useful work at a reasonable cost, so the classification decides what you build.

## The four classes

### Spies — states, acting for reasons of state

Ranges from cyber-intelligence to cyber-conflict operations. The most capable opponent you will face, and the one whose capabilities are hardest to verify.

- **Methods:** a mix of traffic-data analysis and content sampling when hunting at scale; targeted collection against a specific target. Collection runs from legal coercion through deception to malware.
- **Infrastructure:** botnets, established the same way crooks establish them.
- **What it means:** if a state wants your data, mechanism alone will not stop it. Design for what happens after the mechanism fails — detection, containment, recovery, and the blast radius of one compromised credential.

### Crooks — motive is money

Online crime is now roughly half of all crime by volume and value. The ecosystem is specialised: one gang writes malware, another harvests credentials, others cash out. Specialisation is what let it scale and globalise.

- **Mass attacks:** opportunistic collection. Nobody picked you; you were simply reachable.
- **Targeted attacks:** spear-phishing is the weapon of choice.
- **Sector ecosystems:** crime attaches to specific business models and evolves wherever it can scale. If your product has a monetisable loophole, someone will find it and industrialise it.
- **Insiders:** a typical firm has to worry about dishonest insiders as well as external fraudsters. The person who steals from you is usually someone you know.

### Geeks — researchers, hobbyists, hacktivists

Not all of them are attackers. Academics look for new attacks out of curiosity and are rewarded with acclaim; security-company researchers look for newsworthy exploits; hobby hackers do it for the challenge; hacktivists do it to annoy companies they consider wicked.

- **Reward:** fame, publication, customers, bounty money. Some researchers have earned over $1m from bounties.
- **Disclosure:** responsible disclosure — report to the maintainer months ahead of publication — is the norm in software, and bug bounties make it a career. Some sectors still sue researchers instead of fixing things; that is a choice with a reputational cost.
- **Market:** governments stockpile vulnerabilities, and some firms buy them from researchers to weaponise and sell. Once used, they spread, get reverse-engineered and get patched.
- **What it means:** expect to be found. Have a disclosure route before you need one, or the first report arrives on a public mailing list.

### The swamp — abuse, offences against the person

Cyber-bullying, harassment, stalking, doxxing, brigading, hate campaigns. The weapon is the angry mob, wielded by states, activist groups and individual orators.

- **Scale:** abuse scales in ways crime does not. A flash mob forms when an incident goes viral.
- **What it means:** design for abusability, not just usability. Work out how abuse *of* your product, or abuse *using* your product, could scale. Consider the person targeted, not only the account.

## Cross-cutting facts

- **Your systems can be used to attack others.** If you have not thought about this in advance you can end up in serious legal or political trouble. Ask what your product lets a malicious user do to a third party.
- **Opportunistic versus targeted is the first split.** Opportunistic means you were reachable; targeted means someone chose you. The defences differ — reachability and hygiene for the first, detection and response for the second.
- **Telling them apart needs logs.** When a machine is infected you need to know whether it is a zombie on a botnet or part of a targeted attack. Patching and antivirus cannot tell you; network watching and good-enough logs can.
- **Agencies have fancier tools and the same basic methods.** Do not design as if a state attacker plays a completely different game.
- **Personal abuse usually is not a stranger.** The research community has historically underweighted this.

## Using the classification

1. Name which classes plausibly apply. Most firms face crooks and geeks; only some face spies; everyone with users faces the swamp.
2. For each, state capability, opportunity, and whether the attack scales.
3. State how confident you are, and how the answer could change over the system's lifetime.
4. Write down what you are *not* defending against, and why that is acceptable.
