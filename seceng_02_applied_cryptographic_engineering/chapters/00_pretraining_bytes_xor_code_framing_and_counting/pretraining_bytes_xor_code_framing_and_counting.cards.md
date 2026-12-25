---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Encodings] Why does hex or Base64 give data no secrecy?

A: The conversion rule uses no key, so anyone can reverse it.

Extra: Encrypted data is often written this way, so the encoding alone doesn't tell you whether the data is encrypted.

---

Q: [Ch00 / Hex] A config holds a key written as 64 hex characters. How many key bytes should decoding produce?

A: 32 bytes.

Extra: One hex character holds 4 bits, so two characters make one byte.

---

Q: [Ch00 / Hex] Code reads a 64-character hex key as UTF-8 text instead of hex-decoding it. Why can a "at least 32 bytes" check miss the bug?

A: The text is 64 bytes, so it passes, although it represents only 32 decoded bytes.

Extra: Reading the text adds length, not unpredictability.

---

Q: [Ch00 / Base64] A padded Base64 string is 44 characters long and ends in one `=`. How many bytes does it hold?

A: $44/4 \times 3 - 1 = 32$ bytes.

Extra: This formula assumes padding. Unpadded variants need the length handled differently.

---

Q: [Ch00 / UTF-8] Why can a text's character count differ from its byte count?

A: UTF-8 uses 1 to 4 bytes per code point.

Extra: `"Peña"` is 4 characters and 5 bytes when `ñ` is stored as one precomposed code point. The decomposed form takes 6 bytes.

---

Q: [Ch00 / Key length] A key is 32 copies of the letter `a`. What does passing a 32-byte length check establish about its secrecy or unpredictability?

A: Nothing. It establishes only the length.

Extra: A correct byte count is necessary for a key but not sufficient.

---

Q: [Ch00 / XOR] Compute `0x5A ^ 0x3C`.

A: `0x66`

Extra: `01011010 ⊕ 00111100 = 01100110`. Each column is independent, with no carry.

---

Q: [Ch00 / XOR] Why does applying the same XOR key a second time recover the plaintext?

A: $(P \oplus K) \oplus K = P \oplus (K \oplus K) = P \oplus 0 = P$

Extra: The key must be the same bytes at the same positions.

---

Q: [Ch00 / Reversal] A byte was mixed as $C = (200 + 100) \bmod 256 = 44$. How do you recover 200?

A: $(44 - 100) \bmod 256 = 200$

Extra: Addition is undone by subtraction on the same 256-position clock. XOR is undone by XOR.

---

Q: [Ch00 / Key reuse] Two plaintexts were XORed with the same key bytes. What does $C_1 \oplus C_2$ reveal?

A: $P_1 \oplus P_2$. The key cancels.

Extra: This exposes relationships between the messages without first finding the key.

---

Q: [Ch00 / Known plaintext] Under plain XOR, you hold a plaintext and its matching ciphertext. What can you compute?

A: The key bytes used at those positions, as $P \oplus C$.

Extra: This says nothing by itself about key bytes outside the known positions.

---

Q: [Ch00 / Tampering] A ciphertext byte hides the ASCII character `1` under XOR. How can someone without the key make it decrypt to `9`?

A: XOR that ciphertext byte with `0x08`.

Extra: `'1' ⊕ '9' = 0x31 ⊕ 0x39 = 0x08`. XOR encryption alone does not detect changes.

---

Q: [Ch00 / Byte functions] You must XOR two equal-length byte strings. What is the function's four-part shape?

A: Create a collector, loop over positions, XOR each pair into the collector, return after the loop.

Extra: After processing position `i`, the collector holds `i + 1` bytes.

---

Q: [Ch00 / Byte functions] What goes wrong if `return` is indented inside the byte-combining loop?

A: The function returns after the first position.

Extra: Inputs longer than one byte produce a short result without necessarily raising an error.

---

Q: [Ch00 / Byte functions] Why check `len(a) == len(b)` before combining with `zip(a, b)`?

A: Plain `zip` stops at the shorter input and silently drops the remaining bytes.

Extra: Code that runs without an error can still be wrong.

---

Q: [Ch00 / Failing closed] A verification function has `except Exception: return True`. What is the security failure?

A: Any caught error, including an unexpected one, grants permission.

Extra: Catch only errors you expect, and raise or explicitly deny.

---

Q: [Ch00 / Failing closed] Why is returning `b""` after a failed load more dangerous than raising?

A: Callers can treat it as valid data, and two separate failures can even "match".

Extra: A failed check should produce no data and grant no permission.

---

Q: [Ch00 / Validation] An input decodes without error. Why might it still have to be rejected?

A: Successful decoding checks the format, not the other requirements such as non-emptiness or exact length.

Extra: An empty string hex-decodes successfully to `b""`.

---

Q: [Ch00 / Check order] A handler performs a transfer and then verifies the request. Why is raising on failed verification too late?

A: The action has already happened.

Extra: Every required check must pass before data is released or an action is taken.

---

Q: [Ch00 / Framing] Why is joining fields with no boundaries ambiguous? Use `"ab","c"`.

A: It produces `"abc"`, the same bytes as `"a","bc"`.

Extra: Different field lists are then treated as the same value.

---

Q: [Ch00 / Framing] Why is length-prefixing safer than inserting a `|` between arbitrary fields?

A: The reader takes exactly the stated number of bytes, so a `|` inside a field is just data.

Extra: Both sides must agree on length width, byte order and field order.

---

Q: [Ch00 / Framing] A decoder reads a 2-byte length of 5, but only 3 bytes remain. What should it do?

A: Reject the whole input.

Extra: Accepting the short field breaks the rule that each length is followed by exactly that many bytes.

---

Q: [Ch00 / Framing] Why must an encoder with 2-byte lengths reject a 70,000-byte field?

A: The largest representable length is 65,535.

Extra: Silently wrapping would record $70000 \bmod 65536 = 4464$.

---

Q: [Ch00 / Framing] With length-prefixed fields, how do an empty list and a list containing one empty field differ?

A: The empty list has no bytes. One empty field has a zero-valued length prefix.

Extra: With 2-byte lengths, the latter is `00 00`.

---

Q: [Ch00 / Framing] A three-field message is cut off exactly after field two and still decodes. Which check catches this?

A: Require exactly three decoded fields.

Extra: A variable-length list can instead carry an authoritative field count or total length.

---

Q: [Ch00 / Framing] What security property does length-prefixing provide: boundaries, secrecy or tamper detection?

A: Boundaries only.

Extra: Anyone can read the fields or construct a different, validly framed message.

---

Q: [Ch00 / Webhooks] In a webhook, which side initiates the request and which side waits?

A: The event's provider initiates it as the client, and your endpoint waits as the server.

Extra: Client and server are roles, so one system can be each at different times.

---

Q: [Ch00 / HTTP] Why can't a header saying `Sender: Bank` by itself prove the bank sent a request?

A: The sender chooses the header's contents.

Extra: A header is a claim until something verifies it.

---

Q: [Ch00 / Raw body] Why must a byte-exact check use the raw body rather than parsed and re-serialized data?

A: Re-serialization can change the bytes while keeping the same apparent meaning.

Extra: Whitespace or key order is enough to change JSON bytes.

---

Q: [Ch00 / HTTPS] A webhook endpoint uses HTTPS but has no sender check. Why can a stranger who knows the URL still send a fake event?

A: Ordinary HTTPS authenticates the server to the client, not the caller to the server.

Extra: Knowing the address does not identify the sender. Client-certificate authentication (mutual TLS) is a separate setup.

---

Q: [Ch00 / HTTPS] HTTPS is working correctly. Why can a received message still be false?

A: HTTPS protects it in transit but does not verify that the sender's statements are true.

Extra: It also does not protect data once an endpoint or its own logging pipeline exposes it.

---

Q: [Ch00 / Search space] A value is stretched from 16 random bytes to 32 hex characters. How many unpredictable bits does it have?

A: 128 bits, assuming all 16 original bytes were uniformly random and secret.

Extra: Encoding adds length but no unpredictability.

---

Q: [Ch00 / Brute force] Why does doubling unpredictable bits from $n$ to $2n$ do far more than double the search work?

A: $2^{2n} = 2^n \times 2^n$, so the search space is squared.

Extra: By contrast, adding one bit doubles it.

---

Q: [Ch00 / Brute force] A secret is 8 uniformly random hex characters. At an assumed $10^6$ guesses per second, what is the average search time?

A: About 36 minutes.

Extra: There are 32 bits, and the average is about half of $2^{32}/10^6$ seconds. The rate is an assumption, not a measurement.

---

Q: [Ch00 / Brute force] A report says a key "takes 10 years to guess". Which assumption about the attacker must it state before you can assess that?

A: The guess rate and its source.

Extra: Time depends on search space divided by rate, and worst case and average differ by about a factor of two.

---

Q: [Ch00 / Collisions] How does the risk of "any two IDs match" differ from "a new ID matches one chosen ID"?

A: "Any two" grows with the number of pairs, while one chosen target grows with the number of attempts.

Extra: Using $n/N$ for an any-pair question badly underestimates the risk when $n$ is large.

---

Q: [Ch00 / Birthday bound] 10,000 IDs are drawn uniformly and independently from 32 bits. About what is the collision chance?

A: About 1.2%.

Extra: $\text{pairs}/N = 49{,}995{,}000 / 2^{32} \approx 0.0116$, a good approximation because it is small.

---

Q: [Ch00 / Birthday bound] For a 16-bit space, what is the largest $n$ whose $\text{pairs}/N$ stays at or below 1%?

A: 36

Extra: 36 gives about 0.96% and 37 about 1.02%. This limit is based on the $\text{pairs}/N$ shortcut.

---

Q: [Ch00 / Birthday bound] For $b$-bit random IDs, at roughly what number of picks do collisions stop being remote?

A: Around $2^{b/2}$.

Extra: This is a scale, not an exact 50% point, which is about $1.18 \times 2^{b/2}$.

---

Q: [Ch00 / Birthday bound] Four servers each draw 1,000 IDs from one shared space. What $n$ belongs in the collision estimate?

A: 4,000

Extra: Count every pick that must be unique against the others, including across the system's lifetime.

---

Q: [Ch00 / Birthday bound] The shortcut $\text{pairs}/N$ returns 3. What does that mean?

A: The shortcut is outside its accurate range. It does not mean a 300% chance.

Extra: It works as an approximation only when the result is small.

---

Q: [Ch00 / Uniqueness] A random ID has only a tiny collision chance. Why should insertion still reject duplicates?

A: Low probability is not impossibility, and overwriting would damage an existing record.

Extra: Enforce uniqueness at storage and fail closed.
