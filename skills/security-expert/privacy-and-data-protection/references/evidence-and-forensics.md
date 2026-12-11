# Evidence, forensics and what your logs would prove

Logs are not neutral. They can convict, they can exonerate, and they can be wrong. Review them with that in mind.

## What makes digital material usable as evidence

Two things, and both are engineering properties.

**Lawful collection.** Material has to be collected under a warrant or equivalent power. Cloud material often requires paperwork and substantial delay, which is why cloud forensics — using a seized device's own access tokens to pull data from accounts — is so tempting to investigators and so contested.

**Chain of custody.** The forensic officer must satisfy a court that the evidence was not tampered with. That means trustworthy tools to make evidential copies, documentation of everything done, and a way to handle private material found along the way — privileged lawyer-client correspondence, an employer's trade secrets.

If your system may be the source of evidence, ask whether its records could survive that scrutiny. A log written by a process anyone can reconfigure, with no integrity protection and no record of who changed what, is not evidence.

## Admissibility

Courts were first confronted with computer evidence in the 1960s and worried about two separate things: whether the data was accurate, and whether computer-generated material was hearsay. Legislatures resolved it differently. In the US, the Federal Rules of Evidence allow computer data as records made at or near the time by a person with knowledge, kept in the course of a regularly conducted business activity — unless the source of the information, or the method or circumstances of preparation, indicate a lack of trustworthiness. The UK is similar, and the common-law countries have comparable rules.

**The engineering consequence:** the business-records exception rewards systems whose records are regular, contemporaneous and documented. It penalises ones where the method of preparation is ad hoc.

The definition of "writing" and "signature" also varies. Courts have taken the view that an email is writing just as a letter is, and that the essence of a signature is the signer's intent. In the US, legislation gives legal force to any "sound, symbol, or process" by which a consumer assents — pressing a keypad, clicking a hyperlink, clicking "continue" on an installer. Click-wrap licences are valid. In Europe, an advanced electronic signature carries special force, and accepting such a device can make you liable to anyone in the world for any signature that appears to have been made by it, whether or not you made it. That liability, plus the absence of a trusted user interface on smartcards and the ease of subverting the PCs people would use as the interface, made them unattractive in practice.

## Cloud forensics

Since about 2017, a third option has joined seizure and legal request: a seized phone is put through a forensic kiosk, which extracts access tokens and uses them to download email, photos and social media from cloud services.

Some forces treat the downloaded data as "data at rest", as if it had been found on the phone, and keep it indefinitely. Others hold that it can only be obtained by consent or a further warrant. The incentives to grab cloud data are strong; the mechanism — hacking a phone and then impersonating the user — is one most citizens would find unfair.

More devices acquire an attached cloud service and an app every year. The policy question is live: will traffic offences be investigated by seizing a driver's phone and using it to download the car's logs from the manufacturer's server?

**For a system designer:** expect that a seized device may give up access to everything it can reach. Ask what a device holds that reaches your servers, and what an investigator could pull with it.

## What goes wrong

**Relying on one party's systems without scepticism.** A man was falsely accused and wrongly convicted of attempted fraud after complaining of unauthorised withdrawals. On appeal, his defence team got an order that the bank open its systems to the defence expert as it had to the prosecution. The bank refused, so the statements were ruled inadmissible and the case collapsed. The same has happened repeatedly since, including in terror cases involving curfew tags.

**Mistaking volume for evidence.** The worst failure of computer evidence on record began with a raid on a porn site that yielded hundreds of thousands of credit card numbers thought to have been used to buy child abuse images. Thousands of homes were raided before police realised most cardholders were probably fraud victims. Unskilled staff did the initial analysis; they were fixated on getting convictions, lacked forensic capacity, did not understand card fraud, and had political backing. Several thousand men had their lives disrupted for months or years; over thirty killed themselves. The organisers of the abuse were not seriously pursued. A different country handled the same data far more carefully — using it for intelligence rather than evidence, quietly investigating people of concern, and securing over a hundred convictions for actual abuse.

**Judicial and practitioner limits.** Few judges understand probability theory, and at least one Court of Appeal has refused to accept evidence analysis based on Bayes' theorem. Apart from the injustice of a court system that denies mathematics, there is a practical problem: a defendant facing computer evidence that is the result of bugs, or simply misrepresented, may have no practical way to prove their innocence.

**Resource limits drive bad practice.** The biggest problem in computer forensics has always been lack of money. A county drugs squad often cannot afford basic forensics except in occasional big cases. Forensic kiosks made masses of data available at low marginal cost — which created huge pressure to use them before robust legal procedures existed, and put forensic tools in the hands of officers with no specialist training.

## Systems designed not to produce evidence

Some organisations deliberately design so that they cannot provide evidence. One large technology firm, after embarrassing emails surfaced during antitrust proceedings, adopted a policy that all email is discarded after a fixed period unless someone takes positive action to save it; many firms followed. Others moved to end-to-end encryption so they do not hold customer message traffic and do not have to employ hundreds of lawyers to respond to requests for it.

That is a legitimate design choice with real privacy benefits. It also has consequences: it can protect bad actors, it removes your ability to investigate your own incidents, and it may conflict with obligations in some jurisdictions. Make the choice deliberately and state it.

## Review questions

1. What would your logs prove about a user, and can you defend their accuracy?
2. Is there integrity protection on records that might be relied on?
3. Is there a documented process for producing records under a lawful request, and who decides?
4. What does a seized device hold that reaches your servers?
5. Do you retain data only so it will be available for investigations? Who decided that, and against whose interest?
6. Are retention and deletion decisions consistent with both your privacy obligations and your incident-investigation needs?
7. Could a subject of your records challenge them — and what would you be able to show?
