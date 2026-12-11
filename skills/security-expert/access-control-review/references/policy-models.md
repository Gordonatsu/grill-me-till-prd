# Security policy models

Use this when a system classifies, labels, compartments or otherwise separates data by sensitivity — or when someone is about to build one.

## Three different documents

- **Security policy model** — a succinct statement of the protection properties the system must have, writable in a page or less. Agreed with a community or with a customer's top management. May be the basis of formal analysis.
- **Security target** — a detailed description of the protection mechanisms a specific implementation provides, and how they relate to a list of control objectives. The basis for testing and evaluating a product.
- **Protection profile** — like a security target but implementation-independent, so evaluations are comparable across products and versions.

When someone hands you a "security policy" that is a page of organisational approval and exhortation, it is none of these.

## What a real policy model has to answer

A usable policy model states, precisely enough to test:

- Which subjects may access which objects, under what conditions.
- Who decides that, and by what process.
- What the system does when a request is refused — and whether the refusal itself leaks information.
- Who detects a breach, and whose duty it is to report it.
- Whether the rules are enforced by the system or are on the user's honour.

## Multilevel security

Classifications are labels running upward — Unclassified, Confidential, Secret, Top Secret. The **Bell-LaPadula** model has two rules: no read up (a subject cannot read an object at a higher level) and no write down (a subject cannot write to an object at a lower level). It protects confidentiality and says nothing about integrity.

The **Biba** model is the integrity mirror: no read down, no write up.

## Compartmentation and the lattice model

Classifications plus codewords form a **lattice**: any two labels are either in a dominance relation or incomparable. Someone cleared to Top Secret can read Top Secret and Secret files, but has no access to "Secret Crypto" without a crypto clearance. Incomparable labels should have no information flow between them at all. The lattice and Bell-LaPadula models are essentially equivalent and were developed in parallel.

The motivating history is insider threat. Aldrich Ames accumulated access to a large number of compartments through long service, seniority and a counterintelligence posting, and betrayed almost the entire US agent network in Russia. The Walker spy case is the counterexample that proves the point: attempts to keep naval vessels in compartments failed because a ship can be sent anywhere without notice, so all 800 ships ended up with the same cipher keys, which the Walker family sold.

**Where compartmentation stops helping.** Mandatory access control is good at keeping compartments apart — give them incompatible labels. But the operating system then becomes an isolation mechanism rather than a sharing mechanism, and the real problems become combining data across compartments and downgrading it after sanitisation. Lattice models offer little help there. The US intelligence community concluded after 9/11 that millions of compartments were obstructing information sharing, and moved towards collecting everything and making it searchable.

The failure mode that followed is instructive. At the CIA, most sensitive cyberweapons were not compartmented, users shared sysadmin passwords, there was no user activity monitoring, and historical data was available indefinitely. Nobody noticed the loss until the tools appeared on Wikileaks a year later. The Top Secret network did not even use two-factor authentication.

**Practical takeaway for a commercial system.** Compartmentation helps when the threat is a trusted insider accumulating access over years. It does not help with the problems that actually dominate: shared administrative credentials, no activity monitoring, indefinite retention, and administrators who can bypass the discretionary controls. Fix those first.

## What goes wrong with information-flow systems

Billions of dollars went into building systems to follow a simple policy with high assurance. The second- and third-order consequences are well documented.

- **Composition.** Two components that are provably secure in isolation can compose into an insecure system. The classic example is a device that one-time-pad encrypts a high input and outputs the ciphertext as low — safe alone, but if feedback is permitted, the high input appears at the low output. Simple information flow does not compose; neither does noninterference or nondeducibility. Most low-level problems appear when feedback is introduced, and in real systems feedback is pervasive. Higher-level incompatibilities make it worse: components designed against different policies, or inconsistent requirements, or one system producing data at a rate that denies service to another.
- **The cascade problem.** Span-limit rules say a system evaluated at a given level may not process both Unclassified and Top Secret simultaneously. Two systems, each individually compliant, can be connected so that the Secret level of one talks to the other, defeating the span limit.
- **Covert channels.** A mechanism not designed for communication that can still be abused to pass information from high to low. A high process can modulate a shared resource — CPU core frequency, say — to signal bits. The best developers have managed consistently in regular operating systems is limiting such a channel to about one bit per second, which is tolerable for large files leaking between clearance levels and lethal for high-value cryptographic keys. This is one reason for the doctrine of doing crypto in special-purpose hardware.
- **Malware.** A virus written in eight hours penetrated a system previously believed to be multilevel secure. If the reference monitor can be corrupted, malware delivers the whole system. Even if it cannot, malware can copy itself upward — which Bell-LaPadula does not prevent — and signal down through a covert channel.
- **Polyinstantiation.** If a high user creates a file called `agents` and a low user tries the same, refusing leaks the existence of the high file; allowing it produces two files with the same name. Naming conventions solve it for file systems. It remains hard for databases: a low user may think a ship is empty and try to allocate it another cargo or change its destination.

## Review questions

1. Is there a policy model, or only a page of exhortation?
2. Does the model protect confidentiality, integrity, or both — and is that the right choice?
3. Are labels comparable or incomparable, and is information flow between incomparable labels actually blocked?
4. What happens on refusal, and does the refusal itself leak?
5. Are two components each trusted in isolation composed into something that is not?
6. Is there an administrative path that bypasses the model entirely, and is it monitored?
7. Is retention indefinite? If so, the compartment is theatre.
