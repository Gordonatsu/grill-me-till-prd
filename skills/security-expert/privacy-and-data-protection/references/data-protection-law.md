# Data protection law and its engineering consequences

This file is a map of the terrain, not legal advice. Jurisdiction, sector and facts decide the answer; anything concrete needs a lawyer in the relevant jurisdiction.

## Why the US and Europe diverge

A concentrated interest — business wanting to use personal information — usually prevails over a diffuse one — individuals wanting to keep control of theirs. Lawmakers set up regulators, and the concentrated interest then tries to neuter or capture them.

Europe regulates more than America does, for historical reasons. Fear of technology undermining privacy goes back to 1890. When banks, tax collectors and welfare agencies started using computers in the early 1960s, people worried about what would happen if all their transactions could be collated and analysed. In Europe this became a human-rights issue, with living memory of the Gestapo in most countries and of communist secret police in the East.

## The European model

A patchwork of national laws appeared from 1969. The successful ones were technology-neutral. Their common theme was a regulator to whom users of personal data had to report, and who could instruct them to cease and desist from inappropriate processing.

- A **Council of Europe convention** in 1981 required minimum safeguards: data subjects have the right to inspect personal data held on them, have records changed if inaccurate, understand how they are processed, and in many cases prevent them being passed on without consent. Almost all commercial data is covered. National-security exemptions exist but are not as complete as intelligence agencies would like.
- A **1995 Directive** set higher minimum standards, with particularly stringent controls on sensitive data — health, religion, race, political affiliation — and tried to prevent personal information being shipped to jurisdictions without comparable controls.
- **GDPR**, in force from May 2018, took direct effect in all member states, removing the room for individual countries to introduce loopholes — though lobbyists got carve-outs into the Regulation itself, particularly for "research", whether scientific or marketing.

The practical effect of GDPR on an ordinary business is to force it to document all its uses of personal information and write down, in advance, the legal basis for each. It is not enough to work it out once challenged. Consent can no longer be coerced or presumed.

Enforcement quality varies enormously. A regulator that is simultaneously the public sector's privacy adviser and its privacy enforcer is conflicted — the enforcement arm is reluctant to act against systems its advisory colleagues blessed. A regulator that is underfunded, understaffed, geographically remote and barred from publicising its findings is not a constraint.

**The right to be forgotten** came from a 2014 European Court of Justice case: a Spanish lawyer complained that searches for his name returned ancient press reports of an auction of his repossessed house. The court found in his favour, and the principle was later codified. Service providers must offer a mechanism for people to complain about results that are "inadequate, irrelevant or no longer relevant, or excessive in relation to the purposes for which they were processed". The mechanism remains contentious, particularly over whether removal should be global.

## The American model

The USA regulates in a more sectoral and fragmented way, with a strong First Amendment framing and a general resistance to a comprehensive federal privacy regulator. The practical consequence for engineering is that obligations depend heavily on sector — health, finance, children's data, state-level laws — and on the risk of private litigation.

A 2014 US report on big data, written by a council including executives from major technology firms, argued that privacy controls could not be imposed on sensors because they would be too numerous, should not be imposed on central aggregators, and must therefore fall on how information is *used*. Two weeks later the European Court of Justice took a different view. That gap is the design context you are working in.

## What this means for a system

**Transfers.** Moving personal data across jurisdictions is where the two models collide. A contractual mechanism is not a guarantee; the underlying question is whether comparable protection exists and is enforceable where the data lands, and who can compel access to it there.

**Localisation.** Some jurisdictions require data on their residents to stay within their borders, sometimes under local control. Data residency is an architectural constraint, not a configuration flag — it affects replication, backups, failover and support access.

**Regulatory capture risk.** If your compliance strategy depends on a regulator acting, check whether that regulator is funded, staffed, independent and willing to publish. If it is not, the legal risk is lower than the harm risk, and the two should be assessed separately.

**Documentation.** The single most useful engineering artefact is a register of every use of personal data, with the purpose, the legal basis, the retention period, the recipients and the transfer mechanism, written before the processing starts. This is what a regulator asks for, and it is also the document that surfaces uses nobody remembered.

**Sensitive categories.** Health, religion, race, political affiliation, sexuality and data from specially protected services attract stricter rules. Treat any field from which these can be inferred as sensitive.

## Questions for review

1. Which jurisdictions apply, and where does the data physically sit?
2. Is every use documented in advance with a legal basis?
3. What sensitive categories are held, and are they protected end to end?
4. Are retention periods defined and enforced, including in backups and logs?
5. Does any transfer rely on a mechanism that could be challenged?
6. Is consent refusable without losing something essential?
7. Can a data subject inspect, correct and delete — end to end, including derived data?
8. What would a regulator in each relevant jurisdiction ask for first, and can you produce it?
