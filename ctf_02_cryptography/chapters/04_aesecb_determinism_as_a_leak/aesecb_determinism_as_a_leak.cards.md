---
deck: Learning::ctf_02_cryptography
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / PKCS#7 Padding] Why must an input that is already a multiple of 16 bytes still receive a full 16-byte padding block?  
A: Because the pad length must always be 1 to 16, so the unpadder always has a tail to strip.  
Extra: Without the extra block, an input that happens to end in `\x01` or `\x02\x02` would be ambiguous: real data or padding?

---

Q: [Ch04 / PKCS#7 Padding] What goes wrong when you compute the pad length as `(-len(data)) % 16`?  
A: It returns 0 for aligned input, so no padding is added, and unpadding then misreads real data or fails.  
Extra: The correct form is `16 - (len(data) % 16)`, which gives 16 when aligned, never 0.

---

Q: [Ch04 / Strict Unpadding] Why is `data[:-data[-1]]` an unsafe unpadder?  
A: It trusts only the last byte, so it never checks the range or that the whole tail repeats that value.  
Extra: Strict order: check length is a multiple of 16, check 1 ≤ n ≤ 16, then check the last n bytes all equal n. A last byte of 0 would also turn the slice into an empty string.

---

Q: [Ch04 / Padding vs Stream Modes] A teammate proposes adding PKCS#7 padding to fix a CTR-mode length problem. Why is that the wrong tool?  
A: CTR XORs a keystream byte by byte, so it handles any length and needs no padding.  
Extra: Padding exists because a block permutation only accepts whole 16-byte blocks. CTR never uses the cipher on the plaintext directly.

---

Q: [Ch04 / Why ECB Leaks] Why does one key plus one permutation per block mean repeated plaintext blocks produce repeated ciphertext blocks?  
A: The block cipher is a deterministic one-to-one map under a fixed key, and ECB mixes in no position, counter or previous block.  
Extra: One-to-one also works backwards: equal ciphertext blocks imply equal plaintext blocks.

---

Q: [Ch04 / Detecting ECB] You split a ciphertext into 16-byte blocks and find a duplicate. Why is that conclusive, while finding none is not?  
A: Chance collisions happen with probability around $2^{-128}$ per pair, so a repeat is proof. No repeats only says your plaintext had none.  
Extra: ECB hides nothing about equal blocks, but it can't show a repeat that the plaintext never contained.

---

Q: [Ch04 / Detecting ECB] Why does a ciphertext length that is a multiple of 16 not identify ECB?  
A: Any padded block or stream-mode output can also land on a multiple of 16, so it is only a necessary check.  
Extra: Use `len % 16 == 0` to rule modes out. It can never confirm one.

---

Q: [Ch04 / Detecting ECB] Same input giving the same output on two calls: does that identify ECB?  
A: No. A static or deterministic control, like `ctl-static`, does the same thing without block-wise determinism.  
Extra: The distinguishing test is repeats *inside* one ciphertext from chosen repeated blocks, not repeats across calls.

---

Q: [Ch04 / Detection Probe] Why does a probe of 48 identical bytes reveal ECB at any starting offset in the plaintext?  
A: Any 48 consecutive bytes contain at least two full, aligned 16-byte blocks, and with identical bytes those blocks are equal.  
Extra: Shorter runs can straddle block boundaries so that no two complete blocks match, which is why 48 is the safe minimum.

---

Q: [Ch04 / Detection triage] You have a static ciphertext file and no oracle. Which test applies, `repeat_count` or the 48-byte probe?  
A: `repeat_count`, because the probe needs an oracle that encrypts your input.  
Extra: Passive artifact → count duplicate blocks. Oracle available → send the probe. Byte-value distribution is not used because it cannot see block structure.

---

Q: [Ch04 / Byte-at-a-Time] What precondition on the oracle makes byte-at-a-time suffix recovery applicable?  
A: ECB is confirmed, and the oracle encrypts attacker input followed by a fixed unknown secret.  
Extra: If the secret comes before your input, you cannot slide it across a block boundary, so this exact procedure does not transfer.

---

Q: [Ch04 / Byte-at-a-Time] What invariant must hold at every step for the dictionary comparison to mean anything?  
A: Exactly one byte of the target block is unknown. The rest is your filler or already-recovered bytes.  
Extra: If two bytes are unknown, a 256-entry dictionary has no matching ciphertext block to find.

---

Q: [Ch04 / Byte-at-a-Time] Why is the attack's cost at most 256 oracle calls per byte rather than $256^{16}$ per block?  
A: Each byte is guessed on its own against a block with only that byte unknown, so guesses add up instead of multiplying.  
Extra: The key is never used anywhere in the recovery, so key length is irrelevant too.

---

Q: [Ch04 / Byte-at-a-Time] Your recovery loop returns garbage but doesn't crash. What is the most likely bug?  
A: `pad_len` was not recomputed each iteration, so the secret byte is no longer aligned at the end of the target block.  
Extra: Related trap: a `None` return usually means a wrong `block_size` or `base_len` assumption, not that the attack failed.

---

Q: [Ch04 / Byte-at-a-Time] Near the end of recovery you get one extra byte like `\x01`. Is it part of the secret?  
A: No. It is the first byte of the oracle's own PKCS#7 padding, so you have recovered the whole secret.  
Extra: The padding byte changes as the secret's alignment shifts, which is how you recognise it.

---

Q: [Ch04 / Cut-and-Paste Forgery] Why can you splice ciphertext blocks from different requests and still get a valid decryption?  
A: In ECB, `ciphertext_block[i]` depends only on `plaintext_block[i]` and the key, never on position or neighbours.  
Extra: Under CBC or CTR, a block's decryption depends on context, so a spliced block would decrypt to garbage.

---

Q: [Ch04 / Cut-and-Paste Forgery] A server strips `&` and `=` from user input. Why does cut-and-paste still forge `role=admin`?  
A: The attack reuses whole ciphertext blocks the server produced itself. No forbidden character ever appears in your submitted plaintext.  
Extra: Sanitizing stops injection of new structure as plaintext, but it does nothing against recombining existing ciphertext.

---

Q: [Ch04 / Cut-and-Paste Forgery] When you build a block containing `admin` plus padding for the forgery, what pad byte value must follow it?  
A: `0x0b`, repeated 11 times, because `admin` is 5 bytes and the block needs 11 more.  
Extra: A mismatched pad value makes the final decrypt throw a bad-padding error instead of parsing.

---

Q: [Ch04 / Cut-and-Paste Forgery] What are the two halves of the cut-and-paste move?  
A: First request: place your target content plus valid padding as its own ciphertext block. Second request: align the layout so a disposable final block sits where you will paste it.  
Extra: The first half supplies the block you want. The second supplies the frame it goes into.

---

Q: [Ch04 / Attack Selection] Given an ECB oracle, which attack fits each situation? (a) attacker input comes before a hidden fixed suffix; (b) a server accepts edited ciphertext and parses a template.  
A: (a) byte-at-a-time suffix recovery. (b) cut-and-paste block forgery.  
Extra: Suffix recovery reads a hidden plaintext with no key. Forgery constructs a chosen ciphertext. Both depend on the same block-wise determinism.

---

Q: [Ch04 / Attack Selection] You are handed only a static ciphertext file. Which ECB attacks apply?  
A: None. You can identify ECB with `repeat_count`, but both attacks need an oracle.  
Extra: Passive artifact → identification only. Chosen plaintext is the ingredient the attacks add.

---

Q: [Ch04 / Spiral: CTR vs ECB] CTR lets you flip individual plaintext bits through ciphertext bytes. Why is ECB forgery a different kind of edit?  
A: CTR XORs a keystream, so a ciphertext byte edit flips one plaintext byte. ECB edits are whole-block swaps, with no bit-level control.  
Extra: ECB gives block-granular control but only over blocks the server already produced. CTR gives byte control but only by editing in place.

---

Q: [Ch04 / Triage] You send 48 identical bytes to an unknown oracle and see no repeated blocks. What should you do?  
A: Re-triage: check that the probe went in intact, then suspect a non-ECB mode or an input transformation.  
Extra: The 60-minute timebox applies. Don't keep running ECB attacks against an oracle that failed the chosen-block test.

---

Q: [Ch04 / Triage] A normal-looking token has no repeated blocks. Why does that not rule out ECB?  
A: A natural token rarely contains aligned equal blocks, so a zero count reflects the plaintext, not the cipher.  
Extra: The challenge 13 token had no repeats, yet it was ECB. Chosen input is what exposes the leak.
