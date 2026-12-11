# Protocol attack catalogue

Each entry: what the attack is, how it works in practice, and what stops it. Work through every one and record a verdict — applies, does not apply (with reason), or not examined.

## Eavesdropping

Anything secret that crosses the wire in the clear, or under a key the attacker can obtain, is gone.

The classic case is the password sent in the clear. Challenge-response exists to avoid it: the server sends a nonce, the client returns a function of the nonce and the password, and the password itself never travels. HTTP Digest works this way and is much better than cleartext — but like every challenge-response scheme it still loses to a middleperson.

*Check:* every field, on every leg, under which key. "The channel is TLS" is an answer only if you also know where TLS terminates.

## Replay

A recorded message resent and accepted. The fix is freshness, and freshness has to be bound to the session, not just present.

Satellite control systems carry explicit anti-replay so an attacker cannot re-order the same manoeuvre until the satellite runs out of fuel. Prepayment meters that remember only the last ticket can be recharged without limit by copying codes from two tickets in sequence.

*Check:* counters, timestamps, nonces — and whether the receiving side actually rejects stale ones.

## Reflection

Two principals must identify each other. If a party will answer any challenge it receives, an attacker can bounce a challenge back and use the victim's own equipment to produce a valid response.

The fix is to put the names of both parties in the exchange, so a reflected response no longer verifies. This is the standard illustration of how subtle the trust assumptions under authentication are: a response proves that someone with the key is within range — it does not prove who, and it does not prove the response was not computed by your own hardware.

*Check:* is each principal's identity inside the material that gets signed or encrypted?

## Middleperson and real-time relay

The attacker sits between the parties and relays messages in real time. Neither side notices, because each sees a well-formed exchange.

This is what killed the two-factor password generator as a phishing defence: once banks adopted one-time codes at scale, the phishers simply rewrote their scripts to relay in real time. The "MIG-in-the-middle" story is the canonical version — a real-time relay against a challenge-response system, where the victim authenticates a transaction they never intended.

Crypto alone does not stop a relay. Passive keyless entry in cars is the modern case: challenge-response was sound, but once the key no longer had to be pressed, thieves used amplifiers and relays to extend the signal from the key on your hall table to the car in the driveway. UK vehicle theft rose 56% in 2017 after years of decline. The real fix is distance measurement — ultrawideband with intrinsic ranging — not better crypto.

*Check:* does anything in the protocol measure *where* the other party is, or only that they hold a key?

## Spurious challenge

If the challenge is transmitted actively and the response passively, the challenge itself is louder than the traffic it protects. Wartime IFF interrogators were audible at twice the range of the radar return, so the enemy could plot bombers by interrogating them. Modern systems authenticate the challenge as well as the response.

The general lesson: a protocol that protects against one attack while increasing exposure to a likelier one may not help at all.

*Check:* does authenticating this exchange make the principals more visible to someone who was not part of it?

## Message manipulation

The attacker does not impersonate anyone; they alter content. Fields get changed, reordered, spliced between sessions, or injected at the boundary between two components.

Examples: a pirate device inserting extra pulses into the cable between a taximeter and its gearbox sensor so the cab appears to have travelled further; a truck driver discarding pulses so the tachograph records a slower journey; control traffic replayed to a satellite.

*Check:* is every field covered by the integrity mechanism, and is the boundary between components authenticated? A sensor-to-meter cable that carries no integrity check is an invitation.

## Environment change

The design assumptions stop holding, gradually enough that nobody notices.

Bank card standards from the early 1980s assumed two things: the magnetic stripe was not secret, the PIN was; and card equipment would only ever be operated in trustworthy environments — a robust ATM, or a bank clerk's terminal. So only the PIN was encrypted, and the stripe data travelled in the clear from the reader.

By 1993 both assumptions had died. Card forgery drove banks to put authentication codes on the stripe, and commercial success pushed card terminals into every shop. The result was a card with clear security data going into an untrusted machine. The design error persisted for over a decade through a major technology change, because the changes came gradually.

*Check:* list each assumption about the operating environment, then ask what would have to change for it to break — and whether that change is already underway.

## Chosen protocol

Given a target protocol, the attacker designs a *different* protocol that breaks it, if users can be induced to reuse the same token or key in both.

The Mafia-in-the-middle version: a site asks a visitor to authenticate a random challenge as proof of age. The site then orders something resellable from a dealer, playing the customer. When the dealer sends transaction data for authentication, the site relays it to the waiting visitor, who approves it. The goods go to the attacker.

This class of vulnerability reached international standards in the 1990s: digital signature and authentication standards could be run back-to-back this way. Many protocols are secure alone and broken once their keys are reused elsewhere.

The practical rule: using crypto keys or authentication mechanisms in more than one application is dangerous; letting other people bootstrap their application security off yours is foolish. The same shape appears when a bank relies on SMS codes for two-factor authentication — the attacker does not break the protocol, they SIM-swap the phone.

*Check:* which other applications accept this key, token or credential? What does this protocol sign, and could a different application ask it to sign that?
