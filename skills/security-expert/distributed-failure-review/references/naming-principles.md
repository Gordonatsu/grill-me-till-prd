# Naming principles

Names are how principals find each other in a distributed system, and naming gets complex quickly. These ten principles are the standard checklist. Apply them to identifiers, account numbers, keys, service names, and anything else a system binds to a principal.

## 1. The function of names is to facilitate sharing

Names are needed when the data to be shared is changeable. A bank account number exists so the teller can see what you deposited last week. If you only ever withdrew exactly what you deposited, a bearer certificate would do. Conversely, names need not be linked where data will not be shared — there is no need to link your bank account number to your telephone number unless you pay your phone bill from that account.

**Review question:** which names are linked, and does each link earn its keep?

## 2. Naming information may not all be in one place

Resolving a name brings all the general problems of a distributed system. A link between a bank account and a phone number assumes both remain stable, so each system relies on the other, and an attack on one affects the other.

Two-channel authorisation shows this sharply: order a payment online, get a code by SMS, enter it in the browser. The standard attack is to report your phone lost and obtain a replacement SIM. The phone company could stop it but has little incentive — it stands to lose only airtime, whose marginal cost is zero.

## 3. Do not assume only so many names will be needed

The IPv4 address shortage is well known. Less well known is that the most expensive upgrade the credit card industry ever made was from thirteen-digit to sixteen-digit card numbers. Issuers assumed thirteen would do; the system ended up with tens of thousands of banks, many with dozens of products, needing a six-digit bank identification number, a nine-digit account number for issuers with millions of customers, and a check digit.

**Review question:** what is the exhaustion plan, and what breaks when the space runs out?

## 4. Global names buy you less than you think

A 128-bit address could in theory give every object in the universe a unique name. But to do business, a local name at my end must resolve into the global name and back into a local name at your end. The global name in the middle may buy nothing, and may get in the way if the naming service takes time, costs money, or occasionally fails. The naming service will itself be a distributed system of the same scale and security level as the system you are trying to protect.

Adding a name, or adopting a more complicated one, adds cost and failure modes.

## 5. Names imply commitments — keep the scheme flexible

The UK government's secure email system derived principals' private keys from their email addresses, so every reorganisation forced the security infrastructure to be rebuilt, plus secondary work on how people access old material.

**Review question:** what happens to keys, permissions and history when a principal is renamed, moved or merged?

## 6. Names may double as access tickets

Do not assume today's name will not be tomorrow's password or capability. Norway treated the citizen ID number as public until it was used as a password in so many applications that they had to make it private. The same happened to the US Social Security Number. The Department of Defense created a surrogate number intended to be non-sensitive, and people promptly used it as an authenticator rather than an identifier.

Sometimes the roles are genuinely ambiguous. At a car park barrier you speak your surname and badge number into a microphone: "Anderson, 123". Which is the password? It is the surname, because anyone can walk through the car park and read valid badge numbers off the windscreens.

**Review question:** is any identifier in this system being used, or usable, as an authenticator?

## 7. Things are much simpler if an incorrect name is obvious

This lets you cache liberally. Credit card numbers used to be accepted offline so long as the number was structurally valid — the last digit a proper check digit of the first fifteen — and not on the hot card list. Chip cards do the same thing at higher quality.

Getting this wrong is embarrassing: the Irish police created over 50 dockets for "Mr Prawo Jazdy", wanted for failing to pay over fifty traffic tickets, before realising this is Polish for "driving licence".

## 8. Consistency is hard, and is often fudged

If directories are replicated you may be unable to read, or to write, depending on whether too many or too few are available. Bar codes are the notorious business case: a unique numerical code per product in theory, but manufacturers, distributors and retailers attach quite different descriptions, so a search for "Kellogg's" returns different results depending on the apostrophe.

There are also convergence problems — data may not be consistent across the system even in theory — and timeliness problems, such as whether a product has been recalled.

## 9. Don't get too smart

Phone numbers are more robust than computer addresses. Early secure messaging systems linked keys to email addresses, which change when people's jobs do; modern ones use phone numbers. Early attempts to replace bank account and card numbers with public-key certificates in protocols like SET failed, though in some mobile payment systems account numbers have been replaced by phone numbers.

**Review question:** is the name bound to something that will outlive the principal's current role?

## 10. Avoid binding early

A prudent programmer avoids hardcoding absolute addresses or filenames, because that makes machines hard to upgrade or replace; leave it to configuration or DNS. But secure systems often want stable, accountable names, because any third-party service used for last-minute resolution is a point of attack.

So pay attention to where naming information goes, how devices get personalised with it, and how they get upgraded — including the names of services the security depends on, such as the time service.

## The revocation test

It should be possible to revoke a user's access to a system by cancelling their user name without getting sued on account of other functions being revoked. The simplest solution is often to assign each principal a unique identifier used for no other purpose — a bank account number, a system logon name.

Problems arise when merging two systems with incompatible naming schemes. Sometimes this even happens by accident.
