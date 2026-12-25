---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Threat Model] An internal service receives a payment request that someone on the path altered in transit. Which property must it check to catch this?
A: Integrity: whether the message was changed.
Extra: An internal network still needs a threat model, and encryption alone does not promise integrity.

---

Q: [Ch01 / Threat Model] Integrity vs authenticity: what different question does each one answer?
A: Integrity asks whether the data was changed. Authenticity asks who created it.
Extra: An attacker who can forge needs no original message to alter, so you need an answer to "who made this?"

---

Q: [Ch01 / Threat Model] An attacker records a valid "release funds" request and sends it again, byte for byte. What rule is missing?
A: An act-only-once rule.
Extra: The replayed bytes are unchanged and came from a real sender, so hiding them or checking them for changes does not stop a second execution.

---

Q: [Ch01 / Threat Model] HTTPS ends at a reverse proxy, which forwards requests over plain HTTP. What protection does HTTPS give on that second hop?
A: None. The protection ends where the pipe ends.
Extra: HTTPS also does not, by itself, tell your application who wrote a request.

---

Q: [Ch01 / Repeating-Key XOR] A repeating-key XOR cipher has a known key length of 6. An attacker knows the file starts with the 5 bytes `%PDF-`. What can be decrypted?
A: Every position where $i \bmod 6$ is 0 through 4, about five sixths of the file.
Extra: Each recovered key slot is reused every 6 bytes, so a small known header spreads across the whole file.

---

Q: [Ch01 / Repeating-Key XOR] A plaintext byte is `0x48`, and its ciphertext byte is `0x25`. What key byte was used?
A: `0x6D`, since $k = c \oplus p$.
Extra: XOR undoes itself, so one known plaintext byte and its ciphertext byte expose that key slot.

---

Q: [Ch01 / Repeating-Key XOR] Why should a cipher stay secure even when the attacker has its source code?
A: Secrecy should rest on the key, so assume the method is already known.
Extra: A key can be replaced after exposure far more easily than a design that depends on being hidden.

---

Q: [Ch01 / Key Generation] A 32-byte key comes from a generator seeded with the startup time in seconds. The attacker knows the day. About how strong is the key?
A: About 16.4 bits, since there are only 86,400 possible seeds.
Extra: Strength depends on the number of seeds the attacker cannot rule out, not on the output length.

---

Q: [Ch01 / Key Generation] Two servers run the same key-generation code with the same seed. What goes wrong?
A: Both produce the same key.
Extra: Compromising that key on one server exposes what it protects on both.

---

Q: [Ch01 / Key Generation] In Python, why use `secrets.token_bytes(32)` instead of `random.randbytes(32)` for a key?
A: `secrets` uses a cryptographically secure source. `random` is a predictable generator meant for non-security use.
Extra: A secure generator needs an unguessable state, and its output must not reveal other output.

---

Q: [Ch01 / Key Generation] You replaced a weak seeded generator with a secure one. Why is the incident not yet closed?
A: Keys made by the old generator are still guessable and must be replaced.
Extra: Also remove any fallback that could silently return to the weak source.

---

Q: [Ch01 / AES] What does switching from AES-128 to AES-256 do to the block size?
A: Nothing. The block stays 16 bytes.
Extra: A longer key does not add message-length handling or tamper detection.

---

Q: [Ch01 / AES] You decrypt one AES block with the wrong key. Why can't AES itself report the mistake?
A: Every block decrypts to some 16-byte value.
Extra: Detecting wrong keys or changes needs a separate integrity check.

---

Q: [Ch01 / ECB] An encrypted salary column uses ECB under one key. An attacker knows their own salary. What can read access alone reveal?
A: Which other rows hold the same salary, if their 16-byte blocks are identical.
Extra: Known records become a codebook because equal blocks give equal ciphertext.

---

Q: [Ch01 / ECB] Read vs write: what extra attack does write access to ECB ciphertext allow?
A: Splicing: copying or rearranging whole blocks to forge records without the key.
Extra: Audit by asking what would stop the system from accepting a copied block somewhere else.

---

Q: [Ch01 / CBC] Under CBC, two messages with identical first plaintext blocks use the same key and IV. What does an observer see?
A: Identical first ciphertext blocks.
Extra: The match continues through every leading block the two plaintexts share.

---

Q: [Ch01 / CBC] Secret vs unpredictable: which must a CBC IV be?
A: Unpredictable and fresh for each message. It need not be secret.
Extra: A counter can be unique yet predictable, which is not enough for CBC.

---

Q: [Ch01 / CBC] An attacker flips one bit in a CBC message's IV. What happens to the decrypted text?
A: The same bit flips in the first plaintext block.
Extra: $P_1 = D_K(C_1) \oplus IV$, and CBC chaining does not authenticate the IV.

---

Q: [Ch01 / CBC Padding] How long is the CBC ciphertext for a 32-byte plaintext with PKCS#7 padding, excluding the IV?
A: 48 bytes.
Extra: A full extra block of padding is added so that removal is never ambiguous.

---

Q: [Ch01 / CBC Padding] Why is valid padding not evidence that a message is genuine?
A: Padding only marks where the message ends.
Extra: Altered or forged ciphertext can still decrypt to validly formed padding.

---

Q: [Ch01 / CTR] Why does CTR need no padding, unlike CBC?
A: It XORs the data with a keystream that can be trimmed to the exact length.
Extra: The nonce travels beside the ciphertext, and the ciphertext itself matches the plaintext length.

---

Q: [Ch01 / CTR] Two CTR messages used the same key and counter blocks. An attacker has both ciphertexts and knows $P_1$. How do they get $P_2$?
A: $P_2 = C_1 \oplus C_2 \oplus P_1$, over the overlapping length.
Extra: The shared keystream cancels, so AES-256 does not help.

---

Q: [Ch01 / CTR] A record is re-encrypted after an edit, using its database ID as the CTR nonce under the same key. Why is this unsafe even though IDs are unique?
A: The same record ID repeats the keystream across versions.
Extra: The requirement is one encryption per counter block, not one nonce per database row.

---

Q: [Ch01 / CTR] An attacker knows a CTR-encrypted digit is `1` (`0x31`) and wants it to decrypt as `9` (`0x39`). What do they do?
A: XOR that ciphertext byte with `0x08`, which is $0x31 \oplus 0x39$.
Extra: CTR has no integrity check, so the change is accepted without needing the key.

---

Q: [Ch01 / IND-CPA] Why does deterministic encryption always lose the IND-CPA game?
A: The attacker requests an encryption of one candidate message and compares it with the challenge.
Extra: A match identifies that message, and a mismatch identifies the other.

---

Q: [Ch01 / IND-CPA] CBC: an old record has IV $V$ and first block $C_1$, and the next IV $V'$ is predictable. What first block should an attacker submit to test guess $G$?
A: $G \oplus V \oplus V'$. If the returned first block equals $C_1$, the guess is right.
Extra: CBC cancels $V'$, leaving AES to encrypt $G \oplus V$.

---

Q: [Ch01 / IND-CPA] A scheme appends fresh random bytes to an unchanged ECB ciphertext. Outputs always differ. Why is it still not IND-CPA secure?
A: The attacker ignores the random suffix and compares the ECB part.
Extra: Differing ciphertexts are not enough if a predictable relationship remains.

---

Q: [Ch01 / Length Leakage] An IND-CPA secure scheme encrypts `YES` or `NO` without padding, preserving length. Why can an observer still tell which was sent?
A: The ciphertext lengths differ: 3 bytes vs 2 bytes, plus any fixed overhead.
Extra: The game requires equal-length messages, so it promises nothing about hiding length.

---

Q: [Ch01 / IND-CPA] Secrecy vs tamper resistance: does passing IND-CPA show that modified ciphertexts will be rejected?
A: No. The game never tests whether attacker-supplied ciphertexts are accepted.
Extra: IND-CPA is a secrecy property only.
