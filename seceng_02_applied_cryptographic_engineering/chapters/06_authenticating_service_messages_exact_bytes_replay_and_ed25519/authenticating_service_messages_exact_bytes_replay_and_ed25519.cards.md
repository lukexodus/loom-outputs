---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Exact Bytes] Why can parsing a JSON body and re-serializing it before MAC verification reject a genuine message?
A: Re-serialization can produce different bytes from the ones the sender tagged, even when the meaning is the same.
Extra: Spacing, number spelling and character escapes can all change the bytes, so verify the raw bytes as received.

---

Q: [Ch06 / Exact Bytes] A handler verifies a tag over a re-serialized copy of the body, then forwards the raw body downstream. What is the security risk?
A: The downstream reader may interpret the raw bytes differently from what was verified.
Extra: Duplicate keys are one example: two parsers can select different values from the same input.

---

Q: [Ch06 / Coverage] A webhook MAC covers only `amount`. Why can an attacker still redirect a genuine payment instruction?
A: An uncovered value that steers behavior, such as the destination account, can be changed without invalidating the tag.
Extra: Method, path, action and headers also need coverage if the receiver acts on them.

---

Q: [Ch06 / Framing] Why is `MAC(key, account + amount)` unsafe when both fields have variable length?
A: Different field pairs can concatenate to the same bytes and therefore share a tag.
Extra: `"12" + "345"` and `"123" + "45"` collide before the MAC is even computed, so frame each field unambiguously.

---

Q: [Ch06 / Framing] Unambiguous field lengths vs a message-type label in a MAC input: what does each prevent?
A: Lengths prevent confusion about where fields end; the label prevents a tag for one message type being accepted as another.
Extra: The label helps only if each verifier requires the one expected for its context.

---

Q: [Ch06 / Replay] Why does a valid MAC fail to show that a message is new?
A: An exact copy has the same bytes and tag, so it verifies too.
Extra: HTTPS does not stop a captured request from being submitted again over a new connection.

---

Q: [Ch06 / Replay] A receiver accepts messages timestamped within five minutes. What replay remains possible?
A: A copy submitted while the original is still inside the window.
Extra: The timestamp limits age; an ID claim prevents repeated action.

---

Q: [Ch06 / Replay] Why can "look up the ID, then record it if absent" execute a payment twice?
A: Concurrent requests can both see the ID as absent before either records it.
Extra: Use one atomic claim, such as an insert protected by a uniqueness constraint.

---

Q: [Ch06 / Replay] A receiver commits the ID claim, then crashes before applying the database effect. What goes wrong on retry?
A: The retry is treated as already processed, so the effect is lost.
Extra: Commit the claim and its effect in the same transaction.

---

Q: [Ch06 / Replay] Why must an unauthenticated request never claim a message ID?
A: A forger could reserve a genuine message's ID and cause the real message to be rejected.
Extra: Unverified data may cause rejection, but never acceptance, writes or actions.

---

Q: [Ch06 / Replay] A sender retries for 24 hours, but the receiver deletes used IDs after five minutes. If retries remain acceptable, what fails?
A: A retry after five minutes can execute the effect again.
Extra: Deduplication records must last as long as the message can still be accepted.

---

Q: [Ch06 / MAC vs Signature] Which difference lets a signature verifier check messages without being able to create them?
A: It holds only the public key, while signing requires the private key.
Extra: A MAC verifier holds the same secret that creates valid tags.

---

Q: [Ch06 / Key Compromise] Ten services verify messages with one shared MAC key. What can an attacker do after compromising one service?
A: Forge messages that all services trusting that key will accept.
Extra: Making the shared key longer does not remove a key holder's forging power.

---

Q: [Ch06 / MAC Attribution] Why can a shared-key tag not identify which key holder created a message?
A: Every holder can produce the same valid tag.
Extra: Authenticity to a key-holding group is different from attribution to one member.

---

Q: [Ch06 / Ed25519] How should application code interpret `public_key.verify(signature, message)` returning without an exception in Python's `cryptography` library?
A: The signature is valid for those exact bytes under that public key.
Extra: Failure raises `InvalidSignature`; swallowing it and continuing accepts forgeries.

---

Q: [Ch06 / Ed25519] Why does signing the same message twice with the same Ed25519 key produce the same signature?
A: Its per-signature nonce is derived deterministically from secret key material and the message.
Extra: The application does not supply per-signature randomness, although secure key generation still needs it.

---

Q: [Ch06 / Ed25519] Why should replay records use an authenticated message ID instead of the signature bytes?
A: A signer can produce more than one valid signature for a message by not following the standard deterministic procedure.
Extra: A verifier cannot tell how the signer chose the nonce.

---

Q: [Ch06 / Signed Tokens] Why should verification of `header.body.signature` use the received `header.body` characters?
A: The signature covers those exact characters, not a reconstructed version of their decoded values.
Extra: Decoding and re-encoding can change the signing input.

---

Q: [Ch06 / Algorithm Pinning] How can letting a token header choose between RSA signatures and HMAC enable forgery?
A: A vulnerable verifier may use the RSA public key as the HMAC secret, which an attacker also knows.
Extra: The verifier must fix both the algorithm and the key type.

---

Q: [Ch06 / Key Pinning] A token includes its own verification key and passes verification with it. What has been established?
A: Only that the signer had the private key matching the supplied public key.
Extra: Trust requires a public key obtained through a trusted path.

---

Q: [Ch06 / Token Binding] A genuine token for service A is presented to service B, which trusts the same issuer. Which check should reject it?
A: B must require its own identity in `aud`.
Extra: A valid signature does not restrict use unless the verifier enforces the signed restrictions.

---

Q: [Ch06 / Token Binding] `purpose` vs `aud`: what distinct question does each answer?
A: `purpose` says what the token is for; `aud` says who is meant to accept it.
Extra: Matching the audience alone does not authorize every operation at that service.

---

Q: [Ch06 / Confidentiality] Can a signed token safely carry a secret that its holder must not read?
A: No. Signing does not encrypt the claims.
Extra: A signature protects integrity and authenticity, not confidentiality.

---

Q: [Ch06 / Key IDs] What authority should an incoming `kid` value have?
A: It may select an entry from the verifier's trusted key table, but it cannot establish trust itself.
Extra: Unknown and revoked IDs must be rejected.

---

Q: [Ch06 / Sender Binding] A signature verifies with Alice's registered key, but the signed body says `sender=Bob`. What must the receiver do?
A: Reject it because the claimed sender does not match the verifying key's owner.
Extra: A valid signer is not automatically allowed to speak for every identity.

---

Q: [Ch06 / Planned Rotation] Why must verifiers receive the new public key before the signer starts using it?
A: Otherwise verifiers without the new key will reject genuine messages.
Extra: Account for cached key lists and instances that update at different times.

---

Q: [Ch06 / Planned Rotation] When should the waiting period for removing an old verification key begin?
A: When the last signature is made with the old private key.
Extra: An instance may keep using the old key after the signing switch has started.

---

Q: [Ch06 / Emergency Revocation] A signing key is stolen. Why is a normal overlap period unsafe?
A: The attacker can keep creating accepted messages while the old public key remains trusted.
Extra: Block the key first; resending legitimate traffic handles the resulting disruption.

---

Q: [Ch06 / Emergency Revocation] Why can a signed timestamp not prove that a message predates a key theft?
A: A thief with the signing key can sign a false, older timestamp.
Extra: Review needs evidence that the stolen key could not have produced.

---

Q: [Ch06 / Revocation] A verifier caches public keys for up to one hour. What does this mean for revocation through that cache?
A: It may continue trusting a revoked key for up to one hour after fetching it.
Extra: Forced refresh or a separate block mechanism is needed for faster revocation.

---

Q: [Ch06 / Comparison] Why use `hmac.compare_digest` instead of `==` to compare MAC tags?
A: It reduces timing leakage about how much of a supplied tag matches.
Extra: Constant-time comparison does not repair incorrect coverage or framing.

---

Q: [Ch06 / Verification Testing] A test changes both the signature and the audience, and the receiver rejects it. Why does this not prove the audience check works?
A: The invalid signature alone could have caused the rejection.
Extra: Sign the wrong audience correctly, keep everything else valid, and pair it with an accepted control.
