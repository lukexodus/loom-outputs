---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch08]
status: draft
---

# [Inference] Applies to the whole set: these cards, their new scenarios and Extra lines are synthesized from your anchors and general cryptography knowledge. They were not checked against the full chapter text or external sources.


Q: [Ch8 / Key Agreement] Neither side ever sends its private DH value. How can an active attacker still read the traffic?
A: By replacing the public values and setting up a separate shared secret with each side.
Extra: Keeping private values secret does not tell either side whose public value it received.

---

Q: [Ch8 / Key Agreement] Your code receives a well-formed public key and derives a shared secret without errors. What has this proved about who sent it?
A: Nothing. A signature or another trusted check must bind the key to an identity.
Extra: Anyone can generate a valid key pair.

---

Q: [Ch8 / Forward Secrecy] Clients use fresh DH keys, but the server reuses one long-term DH key. Someone records traffic and later steals that server key. Are the recordings safe?
A: [Inference] No. The stolen key plus each recorded client public value recreates the shared secret.
Extra: Freshness on one side does not help if a surviving long-term key on the other side completes the computation.

---

Q: [Ch8 / Forward Secrecy] Theft of past recordings plus a later certificate key, versus an attacker running code inside the server: which does ephemeral key exchange defend against?
A: The first. An attacker inside can see plaintext or live session secrets.
Extra: The protection for past sessions also depends on their ephemeral and session secrets being gone.

---

Q: [Ch8 / TLS 1.3 Handshake] Why does copying a server's certificate not let an attacker impersonate that server?
A: Without the matching private key, the attacker cannot produce a valid CertificateVerify for this handshake.
Extra: Certificates are public, so the protection exists only if the client verifies the proof of possession.

---

Q: [Ch8 / TLS 1.3 Handshake] CertificateVerify vs Finished: which one ties the handshake to the certificate's private key?
A: CertificateVerify, a signature over the transcript. Finished is an HMAC confirming a shared secret and history.
Extra: A man in the middle can compute Finished for its own exchange, so Finished alone identifies nobody.

---

Q: [Ch8 / Transcript Binding] An attacker runs its own key exchange with each side and relays the real server's Certificate and CertificateVerify. Why does the client reject them?
A: The server signed a transcript with different key shares from the one the client saw.
Extra: Signing the transcript ties identity to one particular exchange.

---

Q: [Ch8 / Client Verification] A client checks the certificate chain and CertificateVerify but skips the name check. Who can now pose as the intended server?
A: [Inference] A network attacker holding the key for any certificate the client's trust store accepts, even one for the attacker's own domain.
Extra: The chain check shows a CA vouched for some name, while the name check shows it is the one you wanted.

---

Q: [Ch8 / Session Resumption] A resumed TLS 1.3 session has no Certificate message. Why is this not necessarily a loss of server authentication?
A: A pre-shared key established in an earlier session can authenticate the server.
Extra: That assurance depends on the earlier handshake having been properly verified and the key kept secret.

---

Q: [Ch8 / Traffic Keys] Client and server both start record sequence numbers at 0. Why is that not nonce reuse?
A: Each direction has its own key and IV, so the (key, nonce) pairs differ.
Extra: The record nonce is the IV XOR the sequence number, and reuse is judged per key.

---

Q: [Ch8 / Nonce State] Your own protocol keeps an AES-GCM key on disk but its nonce counter only in memory, starting at 0. What fails after a restart?
A: [Inference] Nonces repeat under the same key, which can expose plaintext relationships and allow forgery.
Extra: TLS avoids this on an ordinary restart because the key and counter end together.

---

Q: [Ch8 / Records] A genuine record is resent later on the same TLS connection. Why does its tag now fail?
A: The receiver has advanced its own sequence number, so it checks with a different nonce.
Extra: This protection is scoped to the connection, not to the business operation inside it.

---

Q: [Ch8 / Early Data] Why can early data be replayed when ordinary post-handshake data cannot simply be copied into a new connection?
A: Early keys come from the PSK and ClientHello, with no fresh server input.
Extra: A valid tag shows the data was protected with the right key, not that the request is new.

---

Q: [Ch8 / Early Data] "Set account status to active" is idempotent. Why can it still be unsafe to send as early data?
A: [Inference] A replay after the account has been suspended would reactivate it.
Extra: Idempotence covers repeating an operation, not repeating it after other state changes.

---

Q: [Ch8 / mTLS Authorization] A reporting service with a valid internal certificate calls the refund endpoint, and the handshake succeeds. What must still be true before the refund runs?
A: Policy must explicitly allow that identity to perform that operation; unlisted means denied.
Extra: The CA vouches for a name, while the receiving service decides what the name may do.

---

Q: [Ch8 / mTLS Enforcement] A Python server uses `CERT_OPTIONAL`. What happens when a client sends no certificate?
A: The handshake succeeds and the caller is anonymous.
Extra: Use `CERT_REQUIRED` when every connection needs an identity; requesting is not requiring.

---

Q: [Ch8 / mTLS Trust Store] Why should a server trust only the CAs meant to identify its callers, not the system's public CA set?
A: A broad set lets certificates from unrelated issuers pass client authentication.
Extra: Narrow trust limits who can name a caller, but each operation still needs authorization.

---

Q: [Ch8 / Identity Matching] A service allows callers whose identity contains `billing`. What is the flaw?
A: [Inference] A different identity such as `billing-test` also matches. Read one defined field and compare it exactly.
Extra: Loose matching silently widens the policy.

---

Q: [Ch8 / TLS Termination] A proxy verifies a client certificate and forwards the caller's name in a header. What happens to the caller's cryptographic proof?
A: It stops at the proxy; the backend receives only the proxy's report.
Extra: Even over an authenticated proxy connection, a compromised proxy can lie.

---

Q: [Ch8 / Header Spoofing] The proxy correctly replaces identity headers, but the backend accepts connections from anyone. What is the attack?
A: Bypass the proxy, connect to the backend and write the identity header yourself.
Extra: The backend must verify that the connection comes from the trusted proxy.

---

Q: [Ch8 / Header Spoofing] The backend accepts only the proxy, but the proxy appends its identity header without deleting the caller's copy. What can go wrong?
A: [Inference] The backend may read the attacker's value instead of the proxy's.
Extra: Verifying the sender does not help if that sender forwards untrusted input.

---

Q: [Ch8 / Proxy Boundaries] TLS passthrough vs TLS termination: which load balancer can add an HTTP identity header?
A: The terminating one. Passthrough carries encrypted bytes it cannot read or edit as HTTP.
Extra: Termination is what creates the plaintext point in the middle.

---

Q: [Ch8 / End-to-End Authenticity] Every hop to and from a message broker uses mTLS. Why can the consumer still not prove which service authored an order?
A: mTLS authenticates each connection, so the consumer's proof covers only the broker.
Extra: Message protection is needed to carry authorship through intermediaries that store or open messages.

---

Q: [Ch8 / Ed25519 vs HMAC] Five consumers must verify a producer's messages but must not be able to create them. Which fits, and why?
A: Ed25519, because the public verification key cannot sign.
Extra: Anyone able to verify an HMAC holds the key needed to forge one.

---

Q: [Ch8 / Audience Binding] A genuine signed delete command for staging is accepted by production. What did the signature check fail to enforce?
A: [Inference] The intended audience. Production must verify signed bytes built with its own expected audience.
Extra: Taking expected context from the message lets the message choose how it is judged.

---

Q: [Ch8 / Replay] A signed message is genuine and unexpired. Why must the consumer also check whether its unique ID was already used?
A: A copy still passes signature and expiry checks during the validity window.
Extra: Authenticity and freshness are separate properties.

---

Q: [Ch8 / Replay State] Why should recording a message ID and applying its effect happen in one transaction?
A: [Inference] It stops concurrent copies both passing the check, and keeps the ID record consistent with the effect.
Extra: This holds directly for effects in the same database; external side effects need their own duplicate protection.

---

Q: [Ch8 / Queued Verification] Signed messages can wait three days in a queue. During planned rotation, how long must the old public key stay available after its last signature?
A: [Inference] At least three days, assuming that is the maximum wait and messages are accepted throughout it.
Extra: A stolen key is different, since keeping it trusted also accepts the thief's signatures.

---

Q: [Ch8 / Design Method] Why name the attacker before choosing cryptographic primitives?
A: A guarantee only means something against stated attacker capabilities and conditions.
Extra: Threats the design does not close belong explicitly under Limits.

---

Q: [Ch8 / Cryptographic Limits] Every command is signed. Can the system promise that no command is silently dropped?
A: No. A signature detects alteration but cannot force delivery.
Extra: Detecting or recovering from loss needs a separate protocol or operational mechanism.

---

Q: [Ch8 / Context Binding] Two tenants' rows use one AEAD key with no AAD. Why can tenant A's ciphertext and nonce be moved into tenant B's row?
A: [Inference] The tag does not bind the ciphertext to a tenant or record.
Extra: Bind both as AAD, using values the receiver expects from its own context.

---

Q: [Ch8 / Envelope Encryption] A DEK has been exposed. Why is re-wrapping it under a new KEK not enough?
A: Re-wrapping keeps the same DEK. The data must be re-encrypted under a new one.
Extra: Re-encryption cannot recall ciphertext the attacker already copied.

---

Q: [Ch8 / Planned Rotation] Why publish a new verification key before signing anything with its private key?
A: So verifiers can obtain it before the first new signature reaches them.
Extra: Allow for verifier caches to refresh before switching signers.

---

Q: [Ch8 / Stolen Key] Why does a stolen signing key get no courtesy overlap?
A: While verifiers trust it, the thief can keep creating accepted messages.
Extra: Rejecting some legitimate outstanding messages is the cost of stopping forgery.

---

Q: [Ch8 / Key Misuse] A KMS key cannot be exported, but an attacker controls a service allowed to use it for decryption. What can they still do?
A: Ask the KMS to decrypt for them.
Extra: Non-exportability protects the key material, not every use of it.

---

Q: [Ch8 / Crypto-Shredding] A tenant's KEK is destroyed, but a plaintext support export remains. Is that data shredded?
A: No. The export can be read without any key.
Extra: Crypto-shredding only affects copies that depend on the destroyed key.

---

Q: [Ch8 / Audit: Tag Comparison] Why is `==` a problem when checking a received MAC tag?
A: Its timing may reveal how much of a guessed tag matched.
Extra: In Python, use `hmac.compare_digest`.

---

Q: [Ch8 / Audit: Unauthenticated Mode] An attacker flips one bit in the IV of an unauthenticated CBC message. What changes on decryption?
A: The same bit flips in the first plaintext block.
Extra: Encryption alone does not detect tampering.

---

Q: [Ch8 / Audit: Existing Damage] You have fixed a nonce-reuse bug. Why is the finding not yet closed?
A: Data already encrypted with repeated nonces may still be exposed or forged.
Extra: The repair needs a response for old data and affected keys as well as new code.

---

Q: [Ch8 / Audit: Assumptions] A design is safe only if the backend is unreachable except through its proxy, and you have not checked this. Can you mark it as passing?
A: No. Record it as an open, unverified condition.
Extra: A security conclusion is no stronger than the assumption it depends on.
