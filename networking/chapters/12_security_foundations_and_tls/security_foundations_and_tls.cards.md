---
deck: Learning::networking
tags: [weave, ch12]
status: draft
---

Q: [Ch12 / Threat model] What can an active attacker do to traffic that a passive one cannot?
A: Change, insert, drop, or redirect it. A passive attacker only reads copies.
Extra: Sitting between two endpoints, an active attacker is a man-in-the-middle and threatens confidentiality, integrity, and authenticity together.

---

Q: [Ch12 / Threat model] A router alters a payload, then recomputes the checksums. Why does the receiver accept it?
A: The checksum recipes are public and use no secret, so a recomputed value is indistinguishable from an original one.
Extra: "Valid" means consistent now, not unchanged since the sender.

---

Q: [Ch12 / AEAD] Two messages are encrypted with the same key and nonce. What does an observer learn from $C_1 \oplus C_2$?
A: $P_1 \oplus P_2$, because the identical keystream cancels out.
Extra: The nonce may be public, but it must be unique for each key.

---

Q: [Ch12 / AEAD] With XOR encryption and no tag, what happens if an attacker XORs $\Delta$ into the ciphertext?
A: The decrypted plaintext changes by exactly $\Delta$, with no error.
Extra: The attacker can make predictable edits without knowing the key, so encryption alone gives no integrity.

---

Q: [Ch12 / AEAD] A header must stay readable but must not be altered. Where does it go in an AEAD call?
A: In the associated data, which is not encrypted but is covered by the tag.
Extra: Fields that routers legitimately rewrite cannot go there, or verification would fail.

---

Q: [Ch12 / Hash vs MAC] Why can a bare hash sent alongside a message not stop an active attacker, while an HMAC tag can?
A: Anyone can recompute a bare hash for an altered message. A correct HMAC tag requires the secret key.
Extra: A MAC shows that some key holder made the message, not which one.

---

Q: [Ch12 / MAC] An attacker resends an old "transfer" message with its valid tag. What must the protocol include to reject it?
A: A freshness value, such as a counter, covered by the tag and checked by the receiver.
Extra: A valid MAC says nothing about when the message was made.

---

Q: [Ch12 / Key derivation] Why derive a separate key for each direction of a connection?
A: To avoid both sides reusing a (key, nonce) pair, and to stop a message being reflected back to its sender.
Extra: A secret plus different public labels yields independent keys.

---

Q: [Ch12 / Key derivation] You run a 4-digit PIN through a key derivation function and get 256 bits. Is the key now hard to guess?
A: No. There are still only 10,000 candidate inputs.
Extra: Key derivation reshapes and separates secrets but does not create entropy.

---

Q: [Ch12 / Key exchange] In Diffie-Hellman, why can a passive observer who sees $g^a$ and $g^b$ not obtain the shared secret?
A: Computing it requires a private exponent, and recovering one from its public value is computationally infeasible at real sizes.
Extra: A sufficiently large quantum computer running Shor's algorithm would break this assumption.

---

Q: [Ch12 / Key exchange] How does an active attacker defeat unauthenticated Diffie-Hellman?
A: By running one exchange with each side and relaying traffic between them.
Extra: Each leg has a valid shared secret, only with the wrong party.

---

Q: [Ch12 / Forward secrecy] A server's long-term private key is stolen. Why do previously recorded forward-secret sessions stay unreadable?
A: Their keys came from fresh private values that were erased after use, not from the long-term key.
Extra: The thief may still impersonate the server until clients stop accepting that key.

---

Q: [Ch12 / Signatures] What is the difference between what a signature provides and what encryption provides?
A: A signature provides integrity and proof of the private-key holder. Encryption provides secrecy.
Extra: A signed message can travel entirely in the clear.

---

Q: [Ch12 / Signatures] You receive a message, a valid signature, and an unfamiliar public key. What is still unknown?
A: Whose key it is.
Extra: Closing this identity gap takes a name-to-key binding signed by someone whose key you already trust.

---

Q: [Ch12 / Certificates] A server sends only its leaf certificate. Why might a browser succeed while a command-line client fails?
A: The browser may have cached or fetched the missing intermediate. The other client cannot build a path to a trusted root.
Extra: The fix is for the server to send the leaf plus intermediates.

---

Q: [Ch12 / Certificates] Why does a client trust a root certificate?
A: Because it already holds that root in its trust store.
Extra: The root's self-signature proves nothing about who should be trusted.

---

Q: [Ch12 / Certificates] A certificate has CN `a.example` but its SAN list contains only `b.example`. Which name is valid?
A: Only `b.example`.
Extra: When a SAN list is present, the CN is ignored for name checking.

---

Q: [Ch12 / Certificates] A phishing site presents a valid certificate for its look-alike domain. What has actually been verified?
A: That the key is bound to a controlled domain name, not that the operator is honest.
Extra: The client must also verify that the server holds the matching private key.

---

Q: [Ch12 / Revocation] Why do shorter certificate lifetimes matter when revocation already exists?
A: Revocation checking is best-effort and often soft-fail, so expiry is the dependable limit on damage.
Extra: Short lifetimes make automated renewal, such as ACME, a practical necessity.

---

Q: [Ch12 / Handshake] An attacker copies a server's public certificate and presents it. Which handshake message can they not produce?
A: A valid CertificateVerify.
Extra: It requires signing this connection's transcript with the matching private key.

---

Q: [Ch12 / Handshake] An active attacker edits the cipher suite list in a ClientHello. Why does the TLS 1.3 handshake fail?
A: The two sides now have different transcripts, so transcript-bound checks do not verify.
Extra: The ClientHello is plaintext, but tampering with it is still detected.

---

Q: [Ch12 / Handshake] Why can a full TLS 1.3 handshake finish in one round trip?
A: The client guesses the key-exchange group and sends its key share in the ClientHello.
Extra: A wrong guess makes the server ask for another share, costing an extra round trip.

---

Q: [Ch12 / Handshake privacy] In ordinary TLS 1.3, what can a passive observer see of the server's identity: the SNI, the certificate, or both?
A: The SNI only. The certificate is encrypted.
Extra: Hiding the SNI takes an additional mechanism, Encrypted Client Hello.

---

Q: [Ch12 / Record layer] One TLS record arrives split across three TCP segments. When may the application receive its plaintext?
A: Only after the whole record has arrived and its tag has verified.
Extra: TCP has no message boundaries, so TLS finds them with its own length field.

---

Q: [Ch12 / Record layer] Why is a bad record tag fatal instead of something TLS skips past?
A: TLS treats it as evidence of corruption or tampering and does not try to resynchronize the stream.
Extra: A silent skip would let an attacker remove data from the middle.

---

Q: [Ch12 / Record layer] A download ends with a TCP FIN but no close_notify. What can the receiver conclude?
A: The data may be truncated.
Extra: A FIN is unauthenticated, while close_notify proves the sender ended on purpose.

---

Q: [Ch12 / Resumption] A resumed connection sends no certificate. What authenticates the server?
A: Its proof of possession of the PSK from the earlier authenticated handshake.
Extra: Authentication is inherited, not skipped.

---

Q: [Ch12 / 0-RTT] Why is "send one payment" unsafe as early data, even though it is encrypted?
A: An attacker can record and replay it, and the server may execute it again.
Extra: Use early data only for requests that are harmless to repeat.

---

Q: [Ch12 / Latency] With a 100 ms RTT, how long until the first reply arrives on a new TCP connection with a full TLS 1.3 handshake?
A: About 300 ms: one RTT each for TCP, TLS, and request/response.
Extra: This excludes DNS lookup and processing time. TLS 1.2 would take about 400 ms.

---

Q: [Ch12 / Resumption vs 0-RTT] Does TLS 1.3 resumption without early data save a round trip over a full 1.3 handshake?
A: No. It still takes one TLS round trip.
Extra: It saves certificate bytes and CPU work, and only 0-RTT removes the wait.

---

Q: [Ch12 / Diagnosis] Alert 70 (protocol_version) appears right after the ClientHello. What should you compare?
A: The TLS versions the client offered with those the server accepts.
Extra: This is a negotiation failure, so certificate dates and chains are not the first suspects.

---

Q: [Ch12 / Diagnosis] A connection ends with a bare RST and no TLS alert. What is the next step?
A: Capture traffic at both ends to find where the reset originates.
Extra: Without an alert, TLS has given no verdict on the cause.

---

Q: [Ch12 / Diagnosis] One laptop suddenly gets certificate errors on many unrelated sites. Where do you look first?
A: At the laptop or its path: clock, trust store, or TLS interception.
Extra: Validity dates are judged by the verifier's clock.

---

Q: [Ch12 / Diagnosis] `s_client` reports `Verify return code: 0`. Why might the certificate still be for the wrong host?
A: Hostname checking is not performed unless you request it with `-verify_hostname`.
Extra: Also pass `-servername` so a multi-site server selects the intended certificate.

---

Q: [Ch12 / Diagnosis] A request succeeds with `curl -k` after failing without it. Why is this not a fix?
A: `-k` turns off certificate verification, so the server is no longer authenticated.
Extra: An active attacker could now present any certificate and be accepted.
