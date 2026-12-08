---
deck: Learning::ctf_02_cryptography
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Brute Forcing a Time Seed] You find `seed(time(NULL))` in source and have one or two program outputs. What's the move?
A: Bound the seeding window around the observed timestamps and brute-force every candidate seed in that range.
Extra: A clock seed collapses an astronomically large keyspace down to a small, enumerable window — that's the whole exploit.

---

Q: [Ch6 / Brute Forcing a Time Seed] Why can you narrow the brute-force window instead of searching all of `time_t`?
A: Because the seed must equal the clock value at the moment of seeding, which is bounded by when the program plausibly ran relative to when you observed it.
Extra: $t_{seed} = t_{now} - wait$, so the window is only as wide as your uncertainty about elapsed time, not the full 32-bit space.

---

Q: [Ch6 / Brute Forcing a Time Seed] In the seed-window formula, does the maximum plausible wait time go at the high end or low end of the candidate range?
A: The low end.
Extra: A longer wait means the seed was set further in the past, i.e. a *smaller* timestamp — reversing this is a classic off-by-one-style error trap.

---

Q: [Ch6 / Brute Forcing a Time Seed] How do you compute the number of seeds to test given a min and max timestamp bound?
A: `max - min + 1`.
Extra: Dropping the `+ 1` silently excludes one valid candidate — the off-by-one error trap called out explicitly in this unit.

---

Q: [Ch6 / Brute Forcing a Time Seed] You brute-force a seed and get exactly one match against the victim's output. Is that proof you found the real seed?
A: Not necessarily — trust depends on the output range; a small range gives a meaningful false-match probability (~candidates/range size).
Extra: Trusting a single hit without checking the output range size is listed as its own error trap.

---

Q: [Ch6 / Brute Forcing a Time Seed] Contrast: brute-forcing a 961-candidate seed window vs. brute-forcing the full 32-bit timestamp space — what's the practical cost difference?
A: ~961 candidates finishes in about 6 ms; the full 2^32 space takes roughly 8 hours.
Extra: This is why bounding the window (not searching blindly) is the entire point of the technique — the difference is ms vs. hours.

---

Q: [Ch6 / Brute Forcing a Time Seed] You suspect a time-seeded PRNG, but there's no clock seed, or the window is unbounded. What should you do?
A: Stop and re-triage — this technique doesn't apply.
Extra: The attack's value depends entirely on the window being small; an unbounded or non-clock seed removes that leverage.

---

Q: [Ch6 / Writing MT19937] Seeing the constants `624`, `397`, `0x9908b0df`, `0x9d2c5680`, `0xefc60000` in a challenge artifact signals what?
A: You're dealing with MT19937 (Mersenne Twister).
Extra: These are the canonical tempering/twist constants — recognizing them instantly tells you which generator (and which attacks) apply.

---

Q: [Ch6 / Writing MT19937] Contrast: `random.Random(seed)` vs. `init_genrand(seed)` — why does conflating them break a port?
A: They are different seeding algorithms that produce different internal states from the same input seed, even though both "seed MT19937."
Extra: Mixing them up is called out as an error trap because the resulting streams diverge even with identical seed values.

---

Q: [Ch6 / Writing MT19937] Right after seeding an MT19937 instance, what should `index` equal, and what happens on the first `genrand` call?
A: `index` equals 624, and the first call triggers a full twist of the state before producing output.
Extra: This invariant is why a clone that skips the twist (setting position to 0 instead of 624) predicts the wrong stream.

---

Q: [Ch6 / Writing MT19937] You're porting MT19937 from C to Python. What should you specifically check?
A: Every spot where the C code relied on implicit 32-bit integer overflow/wraparound.
Extra: Python integers don't overflow, so any place C "got masking for free" needs an explicit `& 0xFFFFFFFF` in the port.

---

Q: [Ch6 / Writing MT19937] Your ported generator's outputs mismatch the reference. What's the correct first response?
A: Run the debug ladder (systematic step-by-step state comparison) before changing any code.
Extra: Guessing-and-patching without isolating where state first diverges wastes time and can mask the real bug.

---

Q: [Ch6 / Writing MT19937] Why must the twist update state indices in place and in order, rather than computing from a snapshot copy?
A: Each new state word's formula depends on words already updated earlier in the same twist pass; using a stale snapshot produces incorrect values.
Extra: "Using a snapshot copy in the twist" is an explicit error trap — correctness requires in-place, order-dependent updates.

---

Q: [Ch6 / Untempering and Cloning] What two conditions must hold before you attempt to untemper and clone an MT19937 instance?
A: You need raw 32-bit integer outputs, and at least 624 consecutive outputs.
Extra: 624 is exactly the internal state size — fewer outputs means the state can't be fully reconstructed, so fall back to the seed-window approach instead.

---

Q: [Ch6 / Untempering and Cloning] Contrast: untempering works on raw MT19937 integers. Does it work on truncated, reduced, or float-converted outputs?
A: No — re-triage; untempering requires the exact untouched 32-bit tempered output.
Extra: Any transformation after tempering (truncation, modulo reduction, float conversion) destroys the invertibility the attack depends on.

---

Q: [Ch6 / Untempering and Cloning] What is the correct order of operations to undo MT19937's tempering?
A: Reverse of the forward temper: undo `>>18`, then `\<\<15`, then `<<7`, then `\>\>11` (right-shifts/left-shifts inverted in reverse application order).
Extra: Tempering is a fixed sequence of shift-XOR-mask steps; untempering must invert each step in reverse sequence, not just reapply them.

---

Q: [Ch6 / Untempering and Cloning] Why does naively applying a tempering shift-XOR step a second time fail to act as its own inverse?
A: Because a shift-XOR is not self-inverse in general — applying it twice reproduces the correct bit pattern in only a tiny fraction of cases (fails ~99.9% of the time).
Extra: You must solve for the inverse bit-by-bit (propagating known bits), not just rerun the forward operation.

---

Q: [Ch6 / Untempering and Cloning] For an untempering shift of size `s`, how many passes are needed to recover all 32 bits, and in which direction does the information propagate?
A: $\lceil 32/s \rceil$ passes; a right-shift step's fix propagates downward (toward lower bits) and a left-shift step's fix propagates upward (toward higher bits).
Extra: Each pass only recovers the bits reachable from already-known bits, so the direction of propagation must match the shift direction.

---

Q: [Ch6 / Untempering and Cloning] After untempering, you forget to mask the result of a left-shift reconstruction step. What breaks?
A: The recovered value can exceed 32 bits, corrupting the reconstructed state word.
Extra: Forgetting `& 0xFFFFFFFF` after a left shift is an explicit error trap — MT19937 state words must always stay below 2^32.

---

Q: [Ch6 / Untempering and Cloning] You clone a victim's MT19937 state from untempered outputs but set the clone's position to 0 instead of 624. What goes wrong?
A: The clone immediately re-twists on the next call instead of reusing the state you reconstructed, so it predicts the wrong output stream.
Extra: Position 624 signals "state is ready to twist fresh"; position 0 means "state already has fresh twisted values to emit," which isn't true for a freshly cloned state.

---

Q: [Ch6 / Untempering and Cloning] This chapter claims MT19937 tempering is "reversible," contradicting the intuition that bit operations like XOR are one-way. Why is that intuition wrong here?
A: With enough known context (the full output and knowledge of the fixed shift/mask constants), every XOR'd operand can be solved for — the same reason XOR-based ciphers break under known-plaintext conditions.
Extra: "One-way" really means "one-way without enough context" — this is the same principle that breaks XOR stream ciphers in ch00.it05.

---

Q: [Ch6 / A Weak Generator as a Stream Cipher] What three signals together suggest a generator-based stream cipher is attackable by seed search?
A: Ciphertext length equals plaintext length, a named (identifiable) generator is visible in the code, and the seed range is small.
Extra: Equal lengths confirm XOR-keystream structure; a small seed space is what makes brute force tractable.

---

Q: [Ch6 / A Weak Generator as a Stream Cipher] If you have known plaintext for part of the ciphertext, how do you recover keystream bytes?
A: XOR the known plaintext against the corresponding ciphertext bytes.
Extra: Since `ciphertext = plaintext XOR keystream`, XOR-ing plaintext back in cancels it out and isolates the keystream.

---

Q: [Ch6 / A Weak Generator as a Stream Cipher] In a generator-based stream cipher, what is "the key," and why does that matter for strength?
A: The key is the seed; so the effective key space is bounded by the seed space, not by the generator's internal state size.
Extra: A 32-bit (or smaller) seed means at most that many effective keys, however large the internal state is.

---

Q: [Ch6 / A Weak Generator as a Stream Cipher] After matching 1 known keystream byte, about 256 seed candidates survive; after 2 bytes, about 1 survives. What's this pattern used for?
A: As a built-in correctness check — survivor counts should shrink roughly by a factor of 256 per matched byte, confirming your matching logic is sound.
Extra: If survivors don't collapse this way, you're likely extracting or comparing keystream incorrectly, not facing a real ambiguity.

---

Q: [Ch6 / A Weak Generator as a Stream Cipher] You match the first keystream byte against a seed candidate and declare victory. What's wrong?
A: Matching one byte and stopping is an error trap — roughly 256 seeds will match just 1 byte by chance, so you need at least 2 matches to narrow to a unique candidate.
Extra: One-byte matches are statistically near-meaningless; always extend to a second confirming byte.

---

Q: [Ch6 / A Weak Generator as a Stream Cipher] Known plaintext sits at the tail of the message, not the start. What error does this risk, and how do you avoid it?
A: Using the wrong offset — you must align the keystream-extraction index to where the known plaintext actually sits, not assume it starts at byte 0.
Extra: Keystream bytes are positional; misaligning the offset recovers the wrong keystream segment entirely.

---

Q: [Ch6 / Weak Randomness Detection Signature] What's the causal relationship between a generator's seed space and its effective cryptographic strength?
A: Effective strength is $\min(\text{key bits}, \text{seed bits})$ — key space can never exceed seed space, no matter how long the declared key is.
Extra: This is the refuted misconception "a long key is a strong key," disproven by a 256-bit generator reduced to 32,768 distinct effective keys.

---

Q: [Ch6 / Weak Randomness Detection Signature] What are the two independent "tells" that flag weak randomness in a system, and are they the same thing?
A: No — (1) a non-cryptographic generator design that leaks internal state, and (2) a narrow seed space that's enumerable; either alone is sufficient to flag weakness.
Extra: A system could use a strong generator with a weak seed (or vice versa) — check both independently rather than assuming one implies the other.

---

Q: [Ch6 / Weak Randomness Detection Signature] CVE-2008-0166 is cited as a field case for this signature. What made it exploitable?
A: The seed was reduced to a process ID, giving only ~15 bits of entropy behind otherwise long cryptographic keys.
Extra: This is the canonical real-world instance of "key space ≤ seed space" — long keys, but a tiny seed collapsed their real strength.

---

Q: [Ch6 / Weak Randomness Detection Signature] A novice is working the 60-minute timebox for weak-randomness detection. How should that time be allocated?
A: ~10 min reading source/grepping for generator signatures, 20 min sizing the seed window, 20 min enumerating and matching, 10 min slack.
Extra: Most of the budget goes to sizing the window and the actual enumeration — the two steps most likely to go wrong or run long.

---

Q: [Ch6 / Weak Randomness Detection Signature] You identify a generator as `os.urandom`, `/dev/urandom`, `getrandom`, or `secrets`. What should you do?
A: Stop and re-triage — this signature doesn't apply to OS-level secure randomness sources.
Extra: These draw from the kernel's CSPRNG with no small, enumerable seed to exploit; continuing down this path wastes the timebox.

---

Q: [Ch6 Transfer] You're given a CTF service: it seeds MT19937 with `time(NULL)`, and later a different part of the same service uses that same PRNG as a stream cipher with known plaintext. Which two chapter techniques chain together, and in what order?
A: First bound-and-brute-force the time seed (it01) to recover the seed; then use that recovered generator state directly to derive the keystream (it04) rather than re-deriving it from scratch.
Extra: This is the intended chaining noted in the anchors — it02/it03 (writing/untempering MT19937) are the tools that make both steps possible if raw outputs are also available.
