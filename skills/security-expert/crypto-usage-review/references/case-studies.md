# Platform case studies

What has actually gone wrong with the platforms people reach for when ordinary crypto is not enough. The pattern across all of them: complexity grows until it breaks, and the trusted component gets defeated through its own interface rather than through its mathematics.

## Full-disk encryption

The idea is simple — encrypt on write, decrypt on read, with the key derived from an initial authentication step and forgotten when the machine sleeps or powers off. In practice quality varies widely.

- **Cold boot attacks.** Freeze the DRAM holding the transient key, reboot into a lightweight OS, image memory, read the key. Defeated the principal products of the day and still presents a problem for many machines.
- **Factory reset.** On most Android phones of the mid-2010s the reset function was so badly engineered that credentials, including FDE keys, were recoverable from second-hand devices. Most phones stop being patched once they leave sale.
- **Third-party products.** Three products holding 60% of the market were found insecure; open-source software encryption would have been better. BitLocker used to turn itself off when one of them appeared to be present.
- **Where it does nothing.** Sensitive data increasingly sits in cloud storage buckets rather than on disks. Auditors demand the buckets be encrypted, but the failure mode is not a burglar in a data centre — it is negligent access control. Bucket encryption can be pure tick-box compliance.
- **Abusability.** Widely available FDE code is one of the two ingredients of the modern ransomware wave (the other is cryptocurrency): penetrate, encrypt the backups, sell the key. And people who believe FDE is magic insurance stop reporting lost laptops even when the password may have been seen or guessed.

Even the simplest encryption product is entangled with compliance, more complex under the hood than it looks, usually carries a performance penalty, and can be vulnerable to a capable opponent years after the attacks were published.

## Hardware security modules

HSMs enforce separation of duty — no single person should be able to obtain a customer's card details and PIN — and protect TLS keys and cryptocurrency signing keys. Tamper resistance is not enough on its own: when a computation is split between a more trusted and a less trusted component, the attacker exploits the split.

**The xor-to-null-key attack.** HSMs hold master keys in tamper-responding memory and store working keys outside, encrypted under them, with a type system classifying keys by function. One transaction combined two encrypted key components: decrypt both, exclusive-or them, return the result marked as a non-exportable working key. The attack was to combine a key *with itself*, yielding the all-zero key — still marked as a valid non-exportable working key. A further transaction would encrypt any non-exportable working key under any other, so the PIN derivation key could be extracted by encrypting it under the all-zero key.

The attack went undiscovered for years. The documentation never spelled out what the key types were supposed to do; a non-exportable working key was just described as "a key supplied encrypted under master keys 14 and 15". The devices had evolved from simpler designs as ATM networking arrived and banks asked for more features.

**Other HSM breaks.** Attacks using backwards compatibility and time-memory tradeoffs; differential protocol attacks across versions; an EMV attack. In 2019 a Gemalto HSM supporting PKCS#11 — a standard notoriously obscure and difficult to implement — was broken by fuzzing an emulator from the SDK until authentication could be patched, logging in as admin and reading out the keys. Sophisticated cryptography fatally undermined by careless software engineering.

**The root cause is featuritis.** APIs grow until they break. At some point someone has found an attack on at least one version of every security module on the market. Tamper-responding enclosures do not protect the keys on their own: configuration management has to be tight and vendor patches applied promptly, like any other system — and most organisations that need HSMs are less likely to have serious HSM expertise than software-security expertise.

Moving to a cloud HSM or an enclave does not change this. If the application has intrinsic API vulnerabilities, they are independent of where it runs.

## Enclaves

Enclaves aim to run computation securely on a machine operated by someone you do not fully trust.

- **TrustZone** is implemented in the system-on-chip, but its trust boundary is typically the whole motherboard — enclave data may be clear on the bus and in DRAM. Until 2015 it was closed: code had to be signed by the OEM, so a banking app needed separate signing for each vendor's silicon, and the code differed per SoC. Security claims about closed platforms are hard to assess.
- **SGX** sets the security perimeter at the chip boundary, encrypting code and data as they leave it, isolating enclaves from the OS and hypervisor. The mechanism is software attestation. The details of initialisation, address translation, page eviction and exception handling are extremely complicated.

SGX's problems are instructive:

- With the exception of memory encryption, SGX is implemented in microcode, which can be updated. The whole system is therefore changeable.
- There are multiple side-channel attacks, particularly in the transient-execution family. Some were patched; Intel has said it will not fix one as a matter of policy.
- Each chip's master derivation key is generated from fuses. Compromise of one chip's key breaks attestation for every CPU in the same group. This happened to AMD's equivalent in 2019 through a microcode bug, and Intel is vulnerable the same way. A break would require blacklisting every CPU in the affected group — and nobody outside knows how large those groups are, because attestation is opaque.

The blunt version: if a capable, motivated opponent can run their code on the same machine as you, you are basically toast.

## Blockchains

Blockchains have developed the most complex ecosystem of all, and they acquire features until the features break them.

- Smart contracts are restricted in size and scope compared with ordinary software, which does not stop them being exploited.
- The basic assumption that rational miners are not motivated to rewrite history starts to fail when applications create the incentives to do so.
- Wallets, exchanges and off-chain payment mechanisms are where most of the money actually leaves.

## Crypto dreams that failed

Blockchain-based electronic voting is the clearest case. Proposals rest on immutability and on being able to build functionality with cryptography. In 2018 a Moscow system for three wards used an Ethereum chain for tallying, but the link between tallying and the chain was broken when two crypto vulnerabilities were fixed just before the election — and the chain vanished afterwards. The same year West Virginia allowed some voters to cast ballots by mobile app; MIT researchers reverse-engineered it and found vulnerabilities that would let an attacker expose or alter votes, despite the app's use of a blockchain, which was irrelevant to the attacks. An attacker could create a tainted paper trail, making a reliable audit impossible.

You cannot fix elections with this technology because it does not tackle how elections are stolen: parties in power change the rules and subvert the technology at every level of the stack, from voter registration through campaign funding and advertising rules to media censorship and voter intimidation.

## The economic and policy points

- **Advanced crypto mechanisms all cost real money.** HSMs cost more than servers. SGX has memory limits and a context-switching performance overhead. Bitcoin miners emit as much CO2 as New Zealand. There is a fine calculation about whether the cost is worth it, and it becomes more adverse over time as maintenance costs mount and technical debt accumulates.
- **They all get tangled up with liability.** HSMs are mandatory in card payments because of scheme rules rooted in banks' desire not to be liable for fraud. SGX is sold as a way to assure cloud customers that their assets are protected against rogue sysadmins and intelligence agencies. Cryptocurrencies have become a mechanism for circumventing securities law, payment law and anti-money-laundering regulation. Real systems get built for strategic reasons, and that tends to entrench power for their creators.
