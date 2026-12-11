# Modes, primitives and what each one actually buys

A block cipher with a fixed block size — 8 bytes for DES, 16 for AES — encrypts exactly one block. A **mode of operation** is how you extend it to messages of arbitrary length. Choosing the wrong mode is the single commonest cryptographic implementation error, and some common tools provide a weak one by default.

## Electronic code book (ECB) — how not to use a block cipher

Each block of plaintext is encrypted independently. Adequate for single-block protocols such as challenge-response and some key-management tasks, and used for PIN blocks in cash machines.

Beyond one block it is a mistake twice over:

- **Structure leaks.** Identical plaintext blocks produce identical ciphertext blocks, so patterns in redundant data show through. The canonical demonstration is an image encrypted in ECB remaining recognisable.
- **Cut and splice.** Blocks can be reordered, swapped and spliced along block boundaries without detection. A payment message reading "pay account A the sum X, reference Y" can be manipulated so digits of X are replaced by digits of Y.

A fielded corporate email system used DES in ECB with the key derived from an eight-character password. One ciphertext block was far more common than the others — the one corresponding to a plaintext of nulls. The attack was to encrypt a null block under every password in a dictionary and sort the results, breaking any ciphertext whose password was in the dictionary at sight.

## Cipher block chaining (CBC)

Each block of plaintext is exclusive-ored with the previous ciphertext block before encryption. This disguises plaintext patterns, and the initialisation vector stops stereotyped message headers encrypting to identical ciphertexts.

What it does not give you:

- **No integrity.** An opponent who knows some plaintext may cut and splice. A deliberately inserted ciphertext error corrupts exactly two plaintext blocks on decryption, so an attacker can insert two-block garbles at locations of their choice. CBC encryption normally has to be paired with a separate authentication code.
- **Padding oracle.** Plaintext must be padded to a multiple of the block size. If a server that decrypts and finds bad padding signals that fact — by an "invalid padding" message, or simply by taking longer to respond — the attacker tweaks ciphertext one byte at a time, watches the errors, and eventually decrypts whole messages. Variants were used against SSL, IPsec and TLS as late as 2016.

## Counter mode

The block cipher is used to generate a keystream by encrypting a counter starting from an IV; the keystream is combined with the message by exclusive-or. It parallelises well, which is why feedback modes have fallen from favour for high-speed links.

Additive stream ciphers have two systemic vulnerabilities:

- **Attack in depth.** If the same keystream is used twice, the exclusive-or of the two ciphertexts is the exclusive-or of the two plaintexts, from which plaintext can often be deduced.
- **No integrity.** Structured messages are trivially manipulable. If bytes 37–42 of a fund-transfer message contain the amount, an attacker who knows the plaintext for those bytes can recover the keystream for them and construct a modified message instructing the receiving bank to pay a different sum entirely.

The usual fix is to add an authentication code, and the most common standard does both at once with Galois counter mode.

## Legacy feedback modes

Output feedback (OFB) repeatedly encrypts an initial value to produce a keystream. A 64-bit block cipher in OFB mode has a cycle length of about 2^32 blocks before the birthday theorem loops it back to the IV, so on a high-speed link with triple-DES you get a cycle-length problem. CBC has a similar birthday bound. Counter mode has a guaranteed cycle length instead, and parallelises — but OFB persisted because counter mode only became a NIST standard in 2002.

Cipher feedback (CFB) is self-synchronising, designed for radio systems that must resist jamming: after a burst error, it recovers within one block length. It costs one block-cipher operation per bit and has very bad error amplification. Modern systems use dedicated link-layer protocols for synchronisation and error correction rather than combining them with cryptography.

## Message authentication codes

A MAC protects integrity and authenticity rather than confidentiality. The classic block-cipher construction encrypts in CBC mode and keeps only the last output block, discarding the intermediates to prevent splicing attacks. It is secure for fixed-length messages.

For variable-length messages, a MAC computed on one string must not be usable as the IV for computing a MAC on a different string, or an attacker can obtain a valid MAC on the composition of the two. CMAC fixes this by exclusive-oring a key variant in before the last encryption. HMAC is the common hash-based alternative.

Legacy systems sometimes keep only half the last output block as the MAC, or use the other half elsewhere. Treat that as a finding.

## Hash functions and the models behind them

Security models formalise what "good" means for a cipher:

- **Perfect secrecy** — given any ciphertext, all plaintexts of that length are equally likely.
- **Concrete security** — how much actual work an adversary must do. At the time of writing, the most powerful adversary in existence — the bitcoin mining community — solves a 68-bit puzzle in about ten minutes. An 80-bit key takes them roughly a month; 128 bits is out of reach by many orders of magnitude.
- **The standard model** — indistinguishability. Because most ciphers do not hide message length, the property is stated as: the adversary cannot distinguish the encryptions of two messages *of the same length*. Semantic security is the stronger form: no efficient distinguisher regardless of side information, even if the analyst knows all but one bit of the plaintext and can obtain decryptions of any other ciphertext.
- **The random oracle model** — treats a primitive as indistinguishable from a random function of that type. Less general than the standard model, but often yields more efficient constructions.

## Practical rules

1. Never use ECB for anything longer than one block.
2. Never use encryption without authentication unless you can explain exactly why integrity is not needed.
3. Verify the tag before using any decrypted plaintext, and return one indistinguishable error for every failure.
4. Never reuse an IV or nonce under the same key.
5. Use an authenticated mode by default rather than assembling encryption and a MAC by hand.
