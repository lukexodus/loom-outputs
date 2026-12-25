---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Malleability] Why can an attacker make a predictable change to CTR-encrypted data without knowing the key?

A: Decryption XORs the same keystream back, so a delta applied to the ciphertext appears unchanged in the plaintext: $C' = C \oplus \Delta \Rightarrow P' = P \oplus \Delta$.

Extra: This holds under the same key and nonce, and neither a longer key nor a fresh nonce adds a change check.

---

Q: [Ch02 / Targeted Edit] A CTR ciphertext byte is `0x9C` and you know it decrypts to ASCII `1`. What byte makes it decrypt to `9`?

A: `0x94`, because $\Delta = \texttt{0x31} \oplus \texttt{0x39} = \texttt{0x08}$ and $\texttt{0x9C} \oplus \texttt{0x08} = \texttt{0x94}$.

Extra: Adding 8 gives `0xA4`, which decrypts to a tab (`0x09`), since XOR has no carries.

---

Q: [Ch02 / Token Offsets] A decoded CTR token has a 16-byte header before the ciphertext. Which token index controls plaintext offset 7?

A: Index 23.

Extra: Token index = header length + plaintext offset, counted on decoded bytes rather than Base64 or hex characters.

---

Q: [Ch02 / CBC Edit Effects] In CBC, how does editing an IV byte differ in collateral damage from editing a byte in ciphertext block $C_i$?

A: An IV edit changes only the matching byte of $P_1$, while a $C_i$ edit also scrambles all of $P_i$.

Extra: $C_i$ passes through the block cipher to produce $P_i$, but the IV is only XORed into $P_1$.

---

Q: [Ch02 / CBC Targeting] A token is `IV ‖ C1 ‖ C2` with 16-byte blocks. You want to control plaintext byte 21. Which token byte do you edit?

A: Token byte 21, which is byte 5 of $C_1$.

Extra: It flips byte 5 of $P_2$ and scrambles $P_1$, so the attack depends on whether the application checks $P_1$.

---

Q: [Ch02 / CBC Error Propagation] Why does a single edit to a middle CBC ciphertext block leave blocks after the next one intact?

A: Each $P_i$ depends only on $C_i$ and $C_{i-1}$.

Extra: The damage is limited to the edited block's plaintext and the following block, so it does not spread through the message.

---

Q: [Ch02 / Padding Oracle Cause] What minimum behavior turns a CBC decryption endpoint into a padding oracle?

A: It lets the sender of modified ciphertext distinguish valid padding from invalid padding.

Extra: The signal can be a message, status code, code branch or timing difference, so generic error text alone is not enough.

---

Q: [Ch02 / Padding Oracle Intermediate] In a padding oracle attack, why can a fake previous block $F$ reveal the real plaintext?

A: $F$ recovers the intermediate $I = D_K(C)$, which does not depend on the previous block.

Extra: Real plaintext is $I \oplus C'$ using the real previous block, while $I \oplus F$ is only the fake plaintext.

---

Q: [Ch02 / Padding Oracle Calculation] The oracle accepts a confirmed `01` padding with $F[15] = \texttt{0x5A}$, and the real $C'[15]$ is `0x58`. What is the real $P[15]$?

A: `0x03`, since $I[15] = \texttt{0x5A} \oplus \texttt{0x01} = \texttt{0x5B}$ and $\texttt{0x5B} \oplus \texttt{0x58} = \texttt{0x03}$.

Extra: To move on to padding value 2, set $F[15] = I[15] \oplus \texttt{0x02} = \texttt{0x59}$.

---

Q: [Ch02 / Padding Oracle False Positive] Why change byte 14 after the oracle first accepts a guess for byte 15?

A: To confirm the padding is `01` and not a longer valid ending such as `02 02`.

Extra: A true `01` ending stays valid whatever byte 14 contains.

---

Q: [Ch02 / Hash Integrity] A webhook sends a body with its SHA-256 digest in a header. Why does a matching digest not stop tampering?

A: Anyone who edits the body can compute a new matching digest.

Extra: A hash detects tampering only if the expected digest arrives by a route the attacker cannot change.

---

Q: [Ch02 / Collision vs Second Preimage] How does the attacker's freedom differ between a collision and a second preimage?

A: A collision allows any two matching inputs, while a second preimage must match one input already given.

Extra: That freedom lowers generic work from about $2^n$ to about $2^{n/2}$.

---

Q: [Ch02 / Predictable Inputs] Why does storing SHA-256 of a 6-digit code fail to keep the code secret?

A: An attacker can hash all $10^6$ possible codes and find the match.

Extra: Preimage resistance does not help when the input space is small enough to guess.

---

Q: [Ch02 / Length Extension] Why does `SHA-256(key ‖ message)` allow tag forgery without the key?

A: The digest is the hash's running state, so an attacker can resume hashing and append data.

Extra: The forged message contains the original padding, and the attacker needs only to know or guess the key length.

---

Q: [Ch02 / HMAC Structure] What property of HMAC prevents the extension attack that breaks `SHA-256(key ‖ message)`?

A: An outer keyed hash conceals the inner hash's resumable state.

Extra: Use standard HMAC instead of relying on a homemade construction with an extension-resistant hash.

---

Q: [Ch02 / Webhook Verification] A handler parses JSON, re-serializes it, then computes HMAC. What should it authenticate instead?

A: The exact raw bytes received, before parsing.

Extra: Re-serialization can change spacing, escaping or key order, producing different MAC input from what the sender tagged.

---

Q: [Ch02 / MAC Replay] A captured payment webhook with a valid HMAC is sent again unchanged. Why does it verify?

A: A MAC checks the bytes and key, not whether they were used before.

Extra: Replay protection needs separate state or freshness checks, such as a recorded unique event ID.

---

Q: [Ch02 / Field Framing] Why can a valid MAC over `field1 ‖ field2` protect the bytes but not their meaning?

A: Different field splits can produce the same MAC input, such as `ab` + `c` and `a` + `bc`.

Extra: Encode boundaries unambiguously before tagging.

---

Q: [Ch02 / Timing Leak] How does an early-exit tag comparison change forgery from a whole-tag guess into a feasible search?

A: Timing reveals the matching prefix, letting the attacker solve a 32-byte tag one byte at a time.

Extra: The search falls from $2^{256}$ to at most $32 \times 256$ candidates, each possibly needing many timing samples.

---

Q: [Ch02 / Random Delay] Why is adding random delay a weak fix for a leaky tag comparison?

A: The secret-dependent time difference remains in the average.

Extra: Repeated measurements can filter noise, so use a vetted comparison such as `hmac.compare_digest`.

---

Q: [Ch02 / Encrypt-then-MAC Order] Why must an Encrypt-then-MAC receiver verify the tag before decrypting?

A: So forged ciphertext never reaches decryption, padding removal or parsing.

Extra: Processing unauthenticated data first can expose an oracle even when a tag is checked later.

---

Q: [Ch02 / MAC Coverage] An Encrypt-then-MAC CBC design tags only the ciphertext. What can an attacker still change?

A: Chosen bits of the first plaintext block, by editing the IV.

Extra: The tag must cover `header ‖ IV ‖ ciphertext`.

---

Q: [Ch02 / Plaintext MAC Leak] What can an observer learn when a deterministic MAC of the plaintext is sent beside randomized ciphertext?

A: Whether two messages under the same MAC key had the same plaintext.

Extra: A randomized IV changes the ciphertext but not the plaintext's deterministic tag.

---

Q: [Ch02 / Key Separation] In a composed cipher and MAC design, why use independent $K_{enc}$ and $K_{mac}$?

A: To prevent harmful interactions between the two uses of key material.

Extra: Generate them independently or derive them from a strong master key with a KDF and distinct labels.

---

Q: [Ch02 / Version Downgrade] A version byte selects between authenticated decryption and a legacy unauthenticated path. How is the check bypassed?

A: The attacker changes the version so the input takes the legacy path.

Extra: An unverified field must not be able to select weaker security, including a fallback kept for old rows.

---

Q: [Ch02 / AEAD Release] Why is it unsafe to act on streamed AEAD plaintext before final tag verification succeeds?

A: The plaintext may be forged, and the resulting action may be irreversible.

Extra: Treat all output as unusable until the authentication check has passed.

---

Q: [Ch02 / AAD vs Plaintext] A record's routing ID must stay readable but must not be altered. Where does it belong in an AEAD call?

A: In the associated data.

Extra: AAD is authenticated but not encrypted, so it must not contain anything that needs secrecy.

---

Q: [Ch02 / Nonce Reuse] Why does a valid AEAD design still fail if a nonce repeats under one key in AES-GCM or ChaCha20-Poly1305?

A: Reuse repeats the keystream and can also enable forgeries.

Extra: Nonce uniqueness per key is a condition of both the secrecy and integrity guarantees.

---

Q: [Ch02 / Shared-Key Attribution] Why can a valid HMAC or AEAD tag not prove to a third party which of two key holders created a message?

A: Both holders are able to create the same valid tag.

Extra: A shared-key tag shows key possession, not an individual identity.

---

Q: [Ch02 / Context Swapping] Tenant A's encrypted field is copied into tenant B's row and opens under a shared key. What was missing?

A: Binding the intended tenant and location in the AAD.

Extra: Include tenant, record, field and format label, because a valid tag alone does not say where the value belongs.

---

Q: [Ch02 / AAD Source] Why is it unsafe to rebuild AAD from identifiers stored beside the ciphertext being checked?

A: An attacker can move the identifiers together with the ciphertext, so the copied context still verifies.

Extra: Build expected AAD from the caller's authorized intent and trusted constants.

---

Q: [Ch02 / AAD Encoding] All required values are in the AAD but simply concatenated. What ambiguity remains?

A: Different sets of values can encode to the same bytes.

Extra: Frame every part and use one encoding function for both `seal` and `open`.

---

Q: [Ch02 / AAD Freshness] An attacker restores an older sealed value to the same record. Why can correct location binding still accept it?

A: Its tenant, record and field context are still valid.

Extra: Freshness requires an expected version from a source the attacker cannot roll back.

---

Q: [Ch02 / Integrity Review] A browser returns an AES-256 encrypted role value that controls access. What is the first integrity question for review?

A: What verifies that the returned bytes were not changed before the role is used?

Extra: Encryption, key length, a random IV and HTTPS do not by themselves authenticate a value the client can edit and resubmit.
