---
name: privacy-and-data-protection
description: Review what personal data a system holds and what it leaks — purpose and legal basis, sensitive categories, retention, context boundaries, inference beyond collection, forensic cost of logging. Use for PII handling, GDPR, "is this personal data".
---

# Privacy and Data Protection Review

Privacy and data protection are where a concentrated interest — a business wanting to use personal information — meets a diffuse one — individuals wanting to keep control of theirs. The concentrated interest usually prevails, and it will try to neuter or capture any regulator set up to balance it. Treat the legal floor as a floor, not a target.

Most real privacy harm comes from information from one context ending up in another: from the clinic to the insurer, from the search engine to the employer, from the private message to the newspaper.

## 1. Inventory the data and the purpose

Before judging anything, write down what is collected, from whom, and for what.

- What personal data exists, including data derived or inferred rather than collected?
- What is each item for? State the purpose precisely.
- Is the purpose documented **in advance**, with the legal basis for each use? The practical effect of modern data protection law on ordinary businesses is exactly this: you cannot work it out once challenged.
- Does any use exist only because the data happens to be available? That is the one to question first.

"Personal data" generally means any data kept on an identifiable human being — bank details, purchasing patterns, location traces, device identifiers. Data that identifies someone indirectly counts.

## 2. Classify sensitivity before designing anything

Some categories are specially sensitive and attract stringent controls: health, religion, race, political affiliation, sexuality. In many jurisdictions, information derived from a visit to a particular kind of clinic is specially protected and cannot be shared with a family doctor without consent.

Check whether the system holds any of these, or holds data from which they can be inferred. Then check whether the sensitivity is respected by the *whole* pipeline, not just the field labelled sensitive.

## 3. Check retention and deletion

- Is there a retention period for each category, and is it enforced by the system or by a hope?
- Does deletion actually delete — from the primary store, backups, logs, analytics warehouses, caches, replicas?
- Is there data you have a duty to destroy? Purging it from multiple backups is a real engineering problem, not a formality.
- Is retention indefinite "in case it is useful"? Indefinite retention turns a privacy question into a breach question, and it removes the ability to answer a deletion request.

## 4. Check the context boundaries

This is where most harm happens. For each data flow, ask which context the data was given in, and which context it arrives in.

- Does data given for one purpose get used for another?
- Do third parties receive data they can combine with their own?
- Does the product reveal facts about a person to another person — through notifications, shared views, activity indicators, presence, or recommendation?
- Does a sensitive fact leak through an innocent channel? An insurer declining to recall a patient for a screening test revealed that the test had already been done at a clinic whose visits are specially protected.

## 5. Check what the data reveals beyond what was collected

- What can be inferred from the fields you hold, alone or combined?
- Is the dataset linkable to something already public?
- Are quasi-identifiers present — dates, postcodes, ages, rare categories, device identifiers?
- Does any field have a long tail? Rare values identify.
- Does the system infer sensitive attributes it never asked for?

If the answer includes "we removed the names, so it is anonymous", stop and review that claim properly. Lightly de-identified data is frequently still personal data, and regulators have taken the position that a controller cannot escape the definition merely by not possessing the auxiliary data needed to re-identify.

## 6. Check consent, control and the defaults

- Is consent coerced, bundled, or presumed? Consent that cannot be refused without losing something essential is not consent.
- Is the default the privacy-preserving option, or the one the operator prefers?
- Do users have to re-assert the private option after every product change?
- Do granular controls create an illusion of control that causes people to share more?
- Can a user see what is held, correct it, and have it removed — and does that work end to end?

## 7. Check the forensic consequences of what you log

Read `references/evidence-and-forensics.md`. Logs are not neutral.

- What would your logs prove about a user, in a court or in a dispute?
- Are logs accurate enough to be evidence, and can you defend their accuracy? A log that cannot be shown to be trustworthy is worse than no log when someone relies on it.
- Is there a chain of custody for anything that might be evidence?
- Would a law-enforcement request for your data be answerable, and have you decided how you will respond before the request arrives?
- Does the system retain data solely to have it available for investigations — and if so, who decided that, and against whose interest?

## 8. Check the jurisdiction split

Read `references/data-protection-law.md`. The USA and Europe have taken separate paths, and the gap has real engineering consequences: localisation requirements, transfer restrictions, conflicting obligations, and different expectations about what a regulator will do.

State which jurisdictions apply, where the data physically sits, who can compel access to it, and whether any transfer mechanism is being relied on. Do not assume that a contract solves a transfer problem.

## Output

For each finding: the data or inference involved, the purpose it serves, the context boundary it crosses, who is harmed and how, whether it is a legal issue or a harm issue (they are not the same), severity, and the minimal fix.

State what you could not assess — particularly the legal position, which depends on jurisdiction and facts you may not have. Say plainly what needs a lawyer rather than guessing at compliance.
