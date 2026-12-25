---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / GCM nonce reuse: secrecy] Two AES-GCM messages share a key and nonce. Why does XORing their ciphertexts expose a relationship between the plaintexts?

A: Both used the same keystream, so it cancels and leaves $P_1 \oplus P_2$.

Extra: The attacker needs no key, and a longer key changes nothing.

---

Q: [Ch3 / GCM nonce reuse: transfer] Two same-nonce blobs, each `ciphertext ‖ 16-byte tag`, are 96 and 66 bytes long. You know the first 64 bytes of $P_1$. How many bytes of $P_2$ can you recover directly?

A: 50 bytes.

Extra: Strip the tags to get 80 and 50 bytes, then stop at the shortest of 80, 50 and 64.

---

Q: [Ch3 / Nonce vs secrecy] A reviewer says, "The nonce is public anyway, so repeating it is harmless." Which property has the reviewer confused with secrecy?

A: Uniqueness. A GCM nonce may be public, but it must not repeat under one key for different seal inputs.

Extra: Public visibility does not create a second keystream; repetition does.

---

Q: [Ch3 / AAD boundary] Two seals use the same key, nonce and plaintext but different AAD. What becomes exposed beyond the equality of the ciphertexts?

A: Information about the authentication subkey $H$, through two tags that share a mask but authenticate different inputs.

Extra: AAD affects the tag, not the keystream.

---

Q: [Ch3 / GCM forgery: cause] Why does combining two tags made under the same nonce help an attacker solve for $H$?

A: XOR cancels the shared tag mask, leaving a polynomial equation in $H$ built from known AAD and ciphertext.

Extra: The equation may have several candidate roots, which further observations can narrow.

---

Q: [Ch3 / GCM forgery: boundary] An attacker has recovered $H$. What else is needed to forge a tag under a particular 96-bit nonce?

A: That nonce's tag mask, obtainable from one observed valid tag and its AAD and ciphertext.

Extra: Knowing $H$ does not reveal the AES key or the masks of unseen nonces.

---

Q: [Ch3 / Incident response] A GCM nonce bug has been patched, but the key may already have repeated a nonce. Why is the patch insufficient?

A: $H$ may already be exposed and stays the same for that key. Replace the key and stop accepting the old one.

Extra: Rotation cannot restore secrecy to ciphertexts an attacker has already captured.

---

Q: [Ch3 / Counter restart] A constructor sets `counter = 0` and loads a long-lived key. Why is an increasing counter still unsafe?

A: It increases only within one run. A restart repeats earlier nonces under the same key.

Extra: Nonce state must live as long as the key does.

---

Q: [Ch3 / Persistence order] Why must a service durably record a counter reservation before encrypting, instead of saving the counter afterward?

A: A crash between encrypting and saving would leave the number looking unused, so it could be used again.

Extra: Recording first may waste numbers, which is safe.

---

Q: [Ch3 / Block reservation] A service has durably reserved all counters below 5000. It crashes after visibly using 4207. Where may it safely resume, assuming the stored limit was not rolled back?

A: At 5000, after first durably reserving a new limit above it.

Extra: Numbers from 4208 to 4999 may have been used without your knowledge, so skip them.

---

Q: [Ch3 / Missing state] Code catches `FileNotFoundError` on its counter file and starts at 0 with the existing key. What should it do instead?

A: Refuse to encrypt until a fresh key is installed or unused counter space can be proven.

Extra: Missing state is lost certainty, not evidence that no nonce was ever used.

---

Q: [Ch3 / Crash vs rollback] Why can a disk-backed counter survive an ordinary restart yet fail after a VM snapshot restore?

A: The restore rewinds the stored counter while ciphertexts made after the snapshot still exist.

Extra: Durability against crashes is different from protection against rollback.

---

Q: [Ch3 / Many writers] Several replicas share one key, and each correctly persists its own counter. Why can nonces still collide?

A: Separate counters can produce the same number unless each writer has a distinct fixed field.

Extra: Anything with its own counter counts as a writer.

---

Q: [Ch3 / Writer identity] A service uses the process ID as the writer ID in its counter nonce. What property is missing?

A: Guaranteed uniqueness across all hosts and restarts for that key.

Extra: Writer IDs should come from one durable allocator that never reissues them.

---

Q: [Ch3 / Field exhaustion] A writer's counter field reaches its maximum while unused writer IDs remain. How can it continue under the same key?

A: Obtain a new, never-used writer ID. Never wrap the counter.

Extra: If writer IDs are also exhausted, a new key is required.

---

Q: [Ch3 / Random nonce budget] Under one key with random 96-bit nonces, you increase the number of seals tenfold. Roughly how much does collision risk grow while it remains small?

A: About one hundredfold.

Extra: $p \approx q^2/2^{97}$ because the number of possible pairs grows quadratically.

---

Q: [Ch3 / Shared budget] Forty servers each make 1,000 seals per second with one key and random 96-bit nonces. What is the longest rotation period within a $2^{32}$-seal budget?

A: About 29.8 hours ($2^{32} / 40{,}000$ seconds). Choose a shorter period.

Extra: The budget belongs to the key, so add traffic from every holder.

---

Q: [Ch3 / What to count] A table holds only 10,000 records, but each is re-encrypted many times under one key. What quantity determines the random-nonce budget?

A: The total number of seal calls under the key, including updates and re-seals.

Extra: Overwriting a stored record does not erase copies of its earlier ciphertext.

---

Q: [Ch3 / Random bytes] A nonce is `os.urandom(4) + bytes(8)`. Why is its 12-byte length misleading?

A: Only 32 bits vary, so collisions arrive far sooner than with a random 96-bit nonce.

Extra: The chance of at least one collision reaches about 50% near 77,000 seals.

---

Q: [Ch3 / Identifier as nonce] A record ID is unique and is used as its GCM nonce. Which ordinary operation breaks the invariant?

A: Updating the record and sealing it again with the same key.

Extra: Uniqueness per record is not uniqueness per seal.

---

Q: [Ch3 / Hash as nonce] A design derives each GCM nonce from a hash of the plaintext only. What input can change while the nonce stays the same?

A: The AAD, giving different authenticated inputs under one nonce and endangering $H$.

Extra: Improvising a synthetic-nonce scheme does not give you AES-GCM-SIV.

---

Q: [Ch3 / XChaCha vs GCM] What does XChaCha20-Poly1305's 24-byte nonce improve over a random 96-bit GCM nonce?

A: It makes accidental collisions far less likely.

Extra: A full 24-byte repeat under one key still breaks secrecy and forgery protection for the affected messages.

---

Q: [Ch3 / AES-GCM vs AES-GCM-SIV] The same key and nonce seal two different plaintexts. Why does AES-GCM-SIV avoid GCM's keystream reuse here?

A: Its starting counter comes from a tag that depends on the message, so different inputs normally get different keystreams.

Extra: Nonce-misuse resistance reduces the damage but does not remove the need for nonces.

---

Q: [Ch3 / SIV residual leakage] With AES-GCM-SIV and a fixed nonce, what can an observer still learn when two outputs under one key are identical?

A: That the AAD and plaintext were the same both times.

Extra: Deterministic output necessarily reveals repeated inputs.

---

Q: [Ch3 / IND-CPA vs IND-CCA] What additional attacker power distinguishes the IND-CCA game from IND-CPA?

A: A decryption oracle that answers any query except the exact challenge.

Extra: This models systems that reveal something about how they process attacker-supplied ciphertexts.

---

Q: [Ch3 / Malleability] Why does a scheme that permits predictable ciphertext bit flips fail IND-CCA?

A: The attacker modifies the challenge, decrypts the now-different ciphertext, and reverses the flip to recover the challenge plaintext.

Extra: CPA secrecy combined with ciphertext integrity yields CCA secrecy.

---

Q: [Ch3 / Unverified plaintext] Why is it unsafe to process bytes returned by GCM `update` before `finalize` succeeds?

A: The tag has not been verified, so those bytes may be attacker-modified.

Extra: A later tag error cannot undo actions already taken on the data.

---

Q: [Ch3 / Failure handling] Why can detailed decryption errors weaken a system even when the underlying AEAD is sound?

A: Different responses can leak information about rejected ciphertexts, creating an oracle the security proof did not model.

Extra: Return one generic failure and release no plaintext; watch timing differences too.

---

Q: [Ch3 / AEAD scope] An attacker resends an unchanged, valid AEAD message and it is accepted twice. Has ciphertext integrity failed?

A: No. This is replay, which the protocol must detect separately.

Extra: Authenticating a sequence number helps only if the receiver also checks it.

---

Q: [Ch3 / Retry boundary] After a network timeout, why is resending stored sealed bytes safer than sealing an edited message with the original nonce?

A: Resending adds no encryption, while sealing changed input reuses the nonce.

Extra: The receiver may still need replay handling for the duplicate.
