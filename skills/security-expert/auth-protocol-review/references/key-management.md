# Key management

Key management is a complex and difficult business, and it is often got wrong because it is left as an afterthought. Work through this before reviewing the protocol mechanics — most protocol failures are key-management failures wearing a protocol costume.

## The lifecycle questions

- **How many keys are needed?** Count them: per user, per device, per session, per application.
- **How are they generated?** What is the entropy source, and who can observe it?
- **How long do they stay in service?** Is there a lifetime, and what forces rotation?
- **How are they destroyed?** Deleting a row is not destroying a key if it is in backups, logs or HSM audit trails.
- **Is there headroom for next year's functionality?** Applications evolve, and things go wrong when the key hierarchy was sized for last year's design.
- **Is there a recovery path from security failure?** There are no standard ways of doing either headroom or recovery, so they have to be designed deliberately.

## Revocation is the hard part

The Needham-Schroeder protocol is the ancestor of most key-distribution protocols. Alice gets a session key from Sam, along with a certificate to convey it to Bob. Bob does a challenge-response to check Alice is present.

The subtle problem: Bob has to assume the key he receives is fresh, and it is not necessarily so. Alice could have waited a year between steps. If an opponent ever obtains Alice's key, he can set up session keys with many other principals. And if Alice is fired, Sam must tell *everyone* he ever issued a key for communicating with her to stop believing it — which means keeping complete logs forever, unless principals' names expire at some fixed future time.

Nearly forty years later this is still argued about. The generous reading is that it is a failure brought on by shifting assumptions: in 1978 the enemy was outside the system, and the paper assumed all principals behaved themselves. Under that assumption the protocol is sound. Today we expect the enemy to be among the users.

*Ask:* what is the revocation path, and does it reach every holder of a derived key?

## Timestamps trade one problem for another

Kerberos fixed the Needham-Schroeder revocation problem by using timestamps rather than random nonces. The cost is a new vulnerability: client and server clocks can drift, and can be desynchronised deliberately as part of a larger attack.

Kerberos is also a trusted-third-party protocol. If the key distribution centre is compelled, the keys can be handed over and the traffic read. Protocols that place less trust in a third party generally use public-key cryptography instead.

*Ask:* where does the freshness come from, and what breaks if it is wrong or manipulated?

## Trust on first use

In the Internet of Things, keys are sometimes managed physically, by local setup and a policy of trust-on-first-use. A digital tachograph trusts the first crypto key it receives after a factory reset. A Homeplug device in "just-works" mode trusts the first key it sees — and if your new extender pairs with the neighbour's network, you press reset and try again.

This is the **resurrecting duckling** model: a hatchling imprints on the first thing that moves and quacks, even the farmer. A device that imprints on a hostile first contact is compromised permanently, and the reset path becomes the security boundary.

*Ask:* what happens on a hostile first boot? Who can trigger a reset, and what does the device trust afterwards?

## Delegation is not authentication

OAuth is a mechanism for secure delegation: log into one service using another, and grant it scoped access. It was not designed for user authentication, and access tokens are not strongly bound to clients. It is a complex framework with short-term and long-term tokens, and the details are tied up with cookies and redirects, optimised to make servers stateless.

Because of that complexity, OpenID Connect exists as a *profile* of OAuth that ties down the details for the case where the only service required is authentication. Use OpenID Connect when you want to log someone in; use OAuth when you want to delegate access to a resource.

*Ask:* is this flow authenticating a user or delegating a permission? Are the tokens bound to the client that received them? Can the grant be revoked, and how fast?

## Hardware does not remove the problem

In banking the usual answer is a dedicated cryptographic processor — a hardware security module. Public-key cryptography simplifies key management slightly. Both introduce further complexity and more subtle ways of getting things wrong.

*Ask:* what does the HSM actually protect, who holds the administrative keys, and what happens when the module fails or is replaced?
