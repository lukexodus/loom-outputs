---
deck: Learning::ctf_02_cryptography
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / CBC by Hand] Why does flipping one bit in ciphertext block $C_i$ affect exactly two plaintext blocks under CBC decryption?  
A: $C_i$ is read twice: as input to $D_k$ for $P_i$, and as the XOR operand for $P_{i+1}$.  
Extra: $P_i$ is scrambled (avalanche through $D_k$); $P_{i+1}$ gets the same single bit flipped (XOR is linear).

---

Q: [Ch05 / CBC by Hand] Why can decryption undo the mixing with $C_{i-1}$ at all?  
A: XOR is solvable for any operand: given the result and one operand, the other is recoverable.  
Extra: This gives $P_i = D_k(C_i) \oplus C_{i-1}$, with $X_i = D_k(C_i)$ as the intermediate state.

---

Q: [Ch05 / CBC by Hand] Contrast: when does a zero repeated-block count in the ciphertext actually reject ECB?  
A: Only when the plaintext itself contains repeated blocks.  
Extra: With non-repeating plaintext, ECB also yields zero repeats, so the test carries no information.

---

Q: [Ch05 / CBC by Hand] Why does a successful encrypt-then-decrypt round trip against your own code not validate the implementation?  
A: It proves only self-consistency: a symmetric bug in both directions still round-trips.  
Extra: Cross-check against an independent implementation or known answer.

---

Q: [Ch05 / CBC by Hand] Boundary: why is the all-zero IV's "no-op" on block 1 not a general CBC property?  
A: It is a property of this challenge's parameter choice; XOR with zero is the identity, so block 1 behaves like ECB.  
Extra: A proper IV makes block 1's input differ per message.

---

Q: [Ch05 / CBC Bit Flipping] To change plaintext block $P_i$ with ciphertext only, which ciphertext block do you edit, and why?  
A: $C_{i-1}$, because it is the XOR operand in $P_i = D_K(C_i) \oplus C_{i-1}$, so each flipped bit lands directly in $P_i$.  
Extra: Editing $C_i$ itself passes through $D_K$ and avalanches into garbage.

---

Q: [Ch05 / CBC Bit Flipping] Given known plaintext byte $P^{known}$ and desired $P^{desired}$, what exact edit do you apply to the preceding ciphertext block?  
A: $C_{prev}' = C_{prev} \oplus (P^{known} \oplus P^{desired})$.  
Extra: $D_K(C_i)$ is unchanged, so the new XOR yields $P^{desired}$.

---

Q: [Ch05 / CBC Bit Flipping] What is the unavoidable cost of a bit-flipping edit, and when does it break the attack?  
A: The block you edit ($C_{prev}$) decrypts to scrambled garbage, so the attack fails if that block's plaintext content was still needed.  
Extra: Attacker-chosen layouts (padding fields, filler) are used to make that block expendable.

---

Q: [Ch05 / CBC Bit Flipping] Why is bit flipping classed as a *forgery* rather than a *recovery* attack?  
A: You choose the resulting plaintext (output control) but learn nothing about any unknown secret plaintext.  
Extra: Padding-oracle recovery is the opposite: it reveals unknown plaintext.

---

Q: [Ch05 / CBC Bit Flipping] What detection signature makes you try bit flipping?  
A: CBC, attacker-positioned control over ciphertext, and no MAC or integrity check on decrypt.  
Extra: A per-block validity leak is a different signature and points to a padding oracle.

---

Q: [Ch05 / One Byte From a Validity Bit] Why does a "valid padding" response pin down $D_k(C_2)[i]$ exactly?  
A: The forged byte $f$ you set in the preceding block is known, and valid padding means $f \oplus D_k(C_2)[i]$ equals the required pad value, so $D_k(C_2)[i] = f \oplus \text{pad}$.  
Extra: A boolean oracle becomes a byte of intermediate state without the key.

---

Q: [Ch05 / One Byte From a Validity Bit] After the intermediate byte is known, how is the true plaintext byte recovered?  
A: XOR the intermediate byte with the *true, unforged* preceding-block byte at that position.  
Extra: Using the forged byte instead would just return the pad value you targeted.

---

Q: [Ch05 / One Byte From a Validity Bit] Boundary: when must you disambiguate a "valid" hit before trusting it?  
A: When a run yields two or more hits, one query must distinguish the real candidate from a false one.  
Extra: A lone hit is self-certifying; multiple hits mean accidental valid padding such as an earlier byte forming a different valid pad.

---

Q: [Ch05 / One Byte From a Validity Bit] The attack assumes what about the oracle's leak?  
A: That it leaks solely padding validity (accept vs reject on padding), nothing richer or noisier.  
Extra: A leak of decrypted bytes enables stronger attacks such as the IV-as-key extraction.

---

Q: [Ch05 / Full Padding Oracle Decryption] After solving byte $k$ and moving to byte $k-1$, what must you do before guessing, and why?  
A: Re-target every solved suffix byte so it decrypts to the new pad value, by setting each forged byte to intermediate $\oplus$ new pad.  
Extra: Otherwise the suffix breaks the padding and the oracle's answer is meaningless.

---

Q: [Ch05 / Full Padding Oracle Decryption] Every guess at a position returns "valid." What does this indicate and what do you do?  
A: The suffix was not re-targeted or the block wiring is wrong, so the response carries zero information; stop guessing and fix the setup.  
Extra: Constant "true" looks like success but means the oracle is not discriminating.

---

Q: [Ch05 / Full Padding Oracle Decryption] Which previous block do you XOR with the intermediate state to get the final plaintext byte?  
A: The real previous ciphertext block (or the real IV for block 1), never the disposable crafted block.  
Extra: The crafted block only steers the oracle; plaintext is $X_i \oplus C_{i-1}^{real}$.

---

Q: [Ch05 / Full Padding Oracle Decryption] At which pad value do you run the false-positive disambiguation check, and why only there?  
A: At pad_val = 1, because the preceding bytes are uncontrolled and may happen to form a longer valid pad such as `02 02`.  
Extra: At higher pad values the re-targeted suffix already fixes the longer pad, so no ambiguity remains.

---

Q: [Ch05 / Full Padding Oracle Decryption] Transfer: you hold a CBC ciphertext and a decryptor that answers differently for bad vs good PKCS#7. Key search, forgery, or oracle recovery?  
A: Padding-oracle recovery.  
Extra: Any two distinguishable responses suffice, including timing; the same intermediate state would also let you forge valid ciphertext.

---

Q: [Ch05 / IV Misuse] What are the requirements for an IV, and what does "IV = key" violate?  
A: It must be unpredictable as the mode demands, never attacker-chosen, and never derivable from the key, whether or not it is public.  
Extra: Setting IV = key makes a public-looking parameter secret-equivalent.

---

Q: [Ch05 / IV Misuse] Why does replaying a known block at two chaining positions (with a sacrificial block between) leak the key when IV = key?  
A: Both decryptions share $D_K(C_1)$, so XORing the two leaked plaintext blocks cancels it, leaving $\text{IV} \oplus \text{(crafted chaining value)}$, which is the key.  
Extra: The relation is algebraic, so one oracle query suffices; no statistics are needed.

---

Q: [Ch05 / IV Misuse] Contrast: what oracle strength does IV=key extraction need versus the padding oracle?  
A: IV=key extraction needs leaked decrypted bytes on a crafted ciphertext; the padding oracle needs only a 1-bit accept/reject.  
Extra: A flat accept/reject bit is not enough to read the XOR of two plaintext blocks.

---

Q: [Ch05 / IV Misuse] Why is IV=key extraction a stronger outcome than CBC bit flipping?  
A: It recovers the key itself, which permits arbitrary decryption and encryption, whereas bit flipping only forges one block's content at the cost of another.  
Extra: The detection signature (bad IV handling) generalizes; the exploitation arithmetic does not extend to non-CBC modes.

---

Q: [Ch05 / IV Misuse] Transfer: what earlier "replay + XOR to cancel a shared unknown" move does the crafted-block attack resemble?  
A: The fixed-nonce keystream-reuse attack of ch03.it02, where XORing two ciphertexts cancels the shared keystream.  
Extra: Here the cancelled unknown is $D_K(C_1)$ rather than a keystream.

---

Q: [Ch05 / CBC Detection Signature] Why does an oracle that examines fewer padding bytes have a *lower* hit rate?  
A: Fewer bytes checked means fewer ways to satisfy the check by chance, so random false-positive valid hits fall.  
Extra: SSLv3's lax check gives roughly 1-in-256 per forged guess, a bounded and predictable rate.

---

Q: [Ch05 / CBC Detection Signature] Refute: "The data is encrypted with CBC, so tampering would be detected."  
A: Confidentiality does not imply integrity; plain CBC (and SSLv3's pre-MAC padding step) silently accepts modified ciphertext.  
Extra: Integrity needs a MAC, ideally encrypt-then-MAC or an AEAD mode.

---

Q: [Ch05 / CBC Detection Signature] Decision procedure: you find a CBC endpoint with no distinguishable responses but you can write ciphertext. Which attack class applies?  
A: Malleability (bit flipping), because no oracle means no recovery channel but writes still steer plaintext.  
Extra: If nothing observable changes and nothing is writable, the target is out of scope.

---

Q: [Ch05 / CBC Detection Signature] What counts as an "oracle" for padding-oracle detection?  
A: Any distinguishable behavior on invalid versus valid padding: error text, status code, response length, or timing.  
Extra: The oracle is a queryable function; it does not need an explicit error message.
