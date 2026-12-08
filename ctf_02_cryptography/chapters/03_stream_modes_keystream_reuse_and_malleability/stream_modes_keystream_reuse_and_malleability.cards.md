---
deck: Learning::ctf_02_cryptography
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / CTR Construction] Why does every 16-byte chunk of a CTR keystream get fresh bytes even though the key never changes?
A: The counter changes the cipher input for each chunk, and a permutation maps different inputs to different outputs.
Extra: Freshness comes from the input varying, not from the key varying.

---

Q: [Ch03 / CTR Construction] Which chunk and in-chunk position supply keystream byte $j$, and why?
A: Chunk $\lfloor j/16 \rfloor$, position $j \bmod 16$, because keystream chunks are 16-byte outputs joined end to end.
Extra: This indexing is what lets you map a single ciphertext offset back to one specific counter value.

---

Q: [Ch03 / CTR Construction] Your CTR decryption gives readable chunk 0 but garbage from chunk 1 onward. What should you suspect first?
A: Counter byte order or the increment rule (endianness, or how the counter advances).
Extra: Chunk 0 uses counter 0, which is the same in either byte order, so it can survive a wrong layout that breaks every later chunk.

---

Q: [Ch03 / CTR Construction] A challenge doesn't state the nonce/counter byte layout. Why can't you just read it from the artifacts, and what do you do?
A: The artifacts don't determine the layout, so you test candidate layouts against the known output.
Extra: The layout used in this unit came from the challenge statement, not from the ciphertext.

---

Q: [Ch03 / Column Attack] Why does fixed-nonce CTR reduce many messages to independent single-byte-XOR problems, one per column?
A: With a fixed nonce, $C_{i,j} = P_{i,j} \oplus K_j$, so the keystream byte depends only on column $j$, not on message $i$.
Extra: Each column holds many ciphertext bytes under one unknown key byte, which is solvable by scoring plaintext candidates.

---

Q: [Ch03 / Column Attack] What do you actually recover in a column attack on fixed-nonce CTR: the AES key or something else?
A: Keystream bytes, equal to AES(key, nonce‖counter), not the AES key.
Extra: Reuse makes the cipher's strength irrelevant for these messages, because the keystream is exposed without touching the key.

---

Q: [Ch03 / Column Attack] Which trigger combination tells you to try the column attack?
A: Many independent messages, a CTR-style stream mode, and the same nonce each time.
Extra: All three are needed: without a shared keystream, the columns would not share a key byte.

---

Q: [Ch03 / Column Attack] Columns 0 and 5 score flat with no clear winner. What is the right action?
A: Stop scoring and re-triage the challenge assumptions.
Extra: A flat score means the shared-keystream hypothesis isn't being confirmed, and more scoring just burns the timebox.

---

Q: [Ch03 / Column Attack] Why is the column key size equal to the common message length $L$, and why is it not searched for?
A: Each column index maps to one keystream byte, so you choose $L$ by truncating all ciphertexts to the same length.
Extra: Unlike repeating-key XOR, no key-length search is needed because the "key" has no repetition within $L$.

---

Q: [Ch03 / Column Attack] Why does gluing ciphertexts together without truncating to $L$ ruin the attack?
A: The columns no longer line up with a single keystream position, so each column mixes different key bytes.
Extra: In one run this gave 46.5% printable output, close to noise.

---

Q: [Ch03 / Column Attack] Why shouldn't you trust the top-scoring key byte in a column when only two or three rows are available?
A: Too few samples let wrong bytes outscore the right one, so tail columns can be confidently wrong.
Extra: In one run, columns 101 to 117 with 1 or 2 rows gave 12 wrong bytes; check them by reading the plaintext in context.

---

Q: [Ch03 / Column Attack] Statistical scoring in column 0 picked a winner by a large margin, but two rows decrypt to NUL bytes. What should you do?
A: Re-score with a different scorer such as a capital-letter or crib-based score before accepting the byte.
Extra: Column 0 typically holds capitals, which a lowercase-weighted score handles poorly, so a big margin can still be wrong.

---

Q: [Ch03 / Column Attack vs Crib Dragging] When do you switch from the statistical column attack to crib dragging?
A: When tail columns have too few rows for statistics, you can't get more ciphertexts, and the readable left context supplies known text.
Extra: Statistics need many samples per column, while a crib needs only plausible text.

---

Q: [Ch03 / Crib Dragging] If you guess plaintext $G$ at position $c$ of message $i$, what key byte do you derive, and what error does it put in every other message?
A: $K[c] = C_i[c] \oplus G$, and every other message decrypts off by $E = P_i[c] \oplus G$.
Extra: If $G$ is right, $E = 0$ and all other messages decrypt cleanly there.

---

Q: [Ch03 / Crib Dragging] Why can the host message never count as evidence for a crib guess?
A: The guess is used to derive the key byte from the host, so the host decrypts to your guess by construction.
Extra: Only other messages can contradict the guess.

---

Q: [Ch03 / Crib Dragging] When is a crib guess accepted?
A: When other messages, decrypted with the derived key byte, complete real words in context.
Extra: Cells checked of 0 means unconfirmed, and below 3 means weak.

---

Q: [Ch03 / Crib Dragging] Why is a message that shares the true plaintext byte with the host useless as a check?
A: Its error $E$ is the same as the host's, so it mirrors your guess instead of testing it.
Extra: It reads well whenever the host does, which makes the check vacuous.

---

Q: [Ch03 / Crib Dragging] Why is a printable-character filter an unreliable check on lowercase-heavy text?
A: Many wrong key bytes still turn lowercase letters into other printable characters, so the filter passes bad guesses.
Extra: Prefer checks that complete real words in context.

---

Q: [Ch03 / Crib Dragging] The same column is garbled in every row. Where should you look first?
A: At the key byte for that column, not at the plaintexts.
Extra: A wrong key byte corrupts all rows at one position, while wrong plaintext guesses would not.

---

Q: [Ch03 / Crib Dragging] Why must you not splice a guess into the recovered key after a check that examined 0 cells?
A: A vacuous check confirms nothing, so a wrong byte would silently enter the key and corrupt later decryptions.
Extra: Keep unconfirmed bytes marked as such rather than merged.

---

Q: [Ch03 / Bit Flips] Why does feeding a CTR ciphertext back into a re-encrypting oracle recover the plaintext?
A: The oracle XORs your input with the same keystream, so encrypting $C$ gives $C \oplus K = P$.
Extra: It requires the same key, nonce, and byte offset, so the keystream bytes line up.

---

Q: [Ch03 / Bit Flips] What invariant makes a chosen-difference edit possible without a re-encryption oracle?
A: $C_j \oplus P_j = K_j$ stays constant at each position while key, nonce, and counter are unchanged.
Extra: XOR the ciphertext byte with $P_j \oplus P'_j$ and it decrypts to $P'_j$ without knowing $K_j$.

---

Q: [Ch03 / Bit Flips] You know the plaintext is `role=user` and want it to decrypt as `role=root`. How do you forge it?
A: XOR the ciphertext bytes at those positions with the XOR of the old and new plaintext bytes, `user` ⊕ `root`.
Extra: The stand-in must have the same length, because flipping bits changes bytes in place and cannot insert or delete.

---

Q: [Ch03 / Bit Flips] A correct-looking edit attack silently fails. What is the most common cause?
A: A length mismatch between what you send and what you want decrypted.
Extra: Misaligned lengths shift positions, so the delta lands on the wrong keystream bytes.

---

Q: [Ch03 / Bit Flips] Why can an attacker forge a CTR ciphertext that decrypts to chosen bytes, even though the cipher is secure?
A: CTR gives confidentiality only and has no authentication, so nothing detects modified ciphertext.
Extra: Fixing this needs a MAC or an AEAD mode.

---

Q: [Ch03 / Routing] Many ciphertexts and no oracle, versus one ciphertext and an oracle: which technique does each call for?
A: Many messages with no oracle call for reuse analysis with crib dragging, and one message with an oracle calls for a forgery or chosen-difference edit.
Extra: The attack depends on what you can query, not on the cipher name.

---

Q: [Ch03 / Detection] A ciphertext's length isn't a multiple of 16. Does that rule out AES?
A: No, it only rules out padded block modes such as CBC with padding.
Extra: AES-CTR gave outputs of 6, 14, and 87 bytes for inputs of those lengths.

---

Q: [Ch03 / Detection] What does $\text{len}(C)=\text{len}(P)$ with no block alignment tell you, and what does it not tell you?
A: It points to a stream-style keystream XOR with no padding, but it doesn't name the specific cipher.
Extra: Several different constructions produce length-preserving output.

---

Q: [Ch03 / Detection] A shared ciphertext prefix across many samples suggests what, and why is coincidence a weak alternative?
A: The same keystream is reused, since identical plaintext prefixes under one keystream give identical ciphertext prefixes.
Extra: The chance of matching prefixes beyond a few bytes by luck is negligible.

---

Q: [Ch03 / Detection] What does a pairwise XOR of ciphertexts reveal under keystream reuse, and what result stops the path?
A: The keystream cancels, leaving $P_a \oplus P_b$, which has structure such as a low rate of high-bit-set bytes; a flat result with no structure means re-triage.
Extra: Take the first 10 minutes of the 60-minute timebox for this structure test.

---

Q: [Ch03 / Transfer] A challenge gives you 40 ciphertexts of equal length, all from AES-CTR with one fixed nonce. What is your plan?
A: Use a column attack: truncate to the common length, score each column as a single-byte XOR, then fix the thin tail columns with crib dragging.
Extra: No AES key search is needed because the weakness is nonce reuse.

---

Q: [Ch03 / Spiral] Why does the rearrangement $C = P \oplus K$ solved for any operand underlie both the column attack and bit flips?
A: Knowing any two of $C$, $P$, $K$ gives you the third, so recovered keystream decrypts, and known plaintext exposes keystream.
Extra: Reuse leaks $K$ statistically, edits use $P \oplus P'$, and both rest on the same identity.
