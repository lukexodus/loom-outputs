---
deck: Learning::ctf_12_misc_jails_esoteric
tags: [weave, ch02]
status: draft
---

Q: [CTF 12 Ch02 / Encoding chains] Why does "letters and digits, so it's Base64" fail as an identification rule?
A: Many encodings (hex, Base32, custom alphabets) share letters and digits, so the charset alone does not pin down the scheme.
Extra: List the distinct characters, then check length divisibility and padding, which are the tests that actually separate candidates.

---

Q: [CTF 12 Ch02 / Encoding chains] A blob looks random. Why check signatures before concluding "encrypted"?
A: Compressed and packed data also has high entropy, and a magic-byte signature (e.g. gzip header) reveals it is a wrapper with a keyless inverse.
Extra: High randomness is evidence of compression or encryption, so only a failed signature check supports the crypto hypothesis.

---

Q: [CTF 12 Ch02 / Encoding chains] Contrast: what does `file` output tell you versus reading the first bytes yourself?
A: `file` gives one best-match label from the header, while reading the bytes shows the evidence and lets you spot partial or wrong matches.
Extra: Treat `file` as a hypothesis generator, and it says nothing about data hidden at later offsets.

---

Q: [CTF 12 Ch02 / Encoding chains] A file is much larger than its apparent type needs. What is your first move and why?
A: Search for signatures at later offsets, because extra size often means appended or embedded content.
Extra: `file` inspects the start, so a second payload after the first format's end is invisible to it.

---

Q: [CTF 12 Ch02 / Encoding chains] You have peeled the same kind of layer three times. What do you do, and what safeguards do you add?
A: Script the peeling in a loop with a loop cap and an output size limit.
Extra: The cap and size limit stop runaway loops and decompression bombs when the chain turns out to be deeper or hostile.

---

Q: [CTF 12 Ch02 / Encoding chains] Why must you re-observe the data after every decoded layer instead of assuming the same scheme repeats?
A: The next layer need not match the last, so the output of each step is a new artifact needing fresh triage.
Extra: Chains mix schemes (e.g. Base64 → gzip → hex), so assuming repetition makes you apply the wrong decoder.

---

Q: [CTF 12 Ch02 / Encoding chains] Transfer: a blob is a long run of `%XX` tokens. What is the first move and what check confirms the framing?
A: Decode by that token (percent-decoding) and check that lengths divide evenly.
Extra: A repeated fixed-width token is the structural fingerprint, and uneven lengths indicate a wrong token boundary or a mixed encoding.

---

Q: [CTF 12 Ch02 / Encoding chains] "The charset fits, so my ordering must be right" — why is this wrong?
A: A matching charset says nothing about symbol order, bit order or alphabet permutation, which can all be altered.
Extra: A decode that yields no new structure after a charset match points to a custom ordering, not a wrong scheme family.

---

Q: [CTF 12 Ch02 / Esoteric languages] Why does a 7-symbol, line-structured file rule out Base64 and crypto hypotheses?
A: A 7-symbol alphabet is far too small for Base64's 64 symbols, and its entropy (about 2.35 bits/char) is far below ciphertext or Base64 (about 6.00).
Extra: A small alphabet kills encoding and crypto together, leaving a restricted-alphabet program as the live hypothesis.

---

Q: [CTF 12 Ch02 / Esoteric languages] Contrast the fingerprint of a restricted-alphabet esolang with the density cue of a golfing language.
A: Restricted-alphabet esolangs show a tiny symbol set with long files, while golfing languages show short files with a large alphabet.
Extra: The golfing cue has no solved CTF example in this unit, so treat it as unverified in practice.

---

Q: [CTF 12 Ch02 / Esoteric languages] Why is substituting an interpreter better than tracing an unknown esolang by hand?
A: Hand tracing makes each opcode a guess you cannot check, while identifying the language supplies the whole spec at once.
Extra: Order of effort is identify and run, then identify and write a minimal interpreter, then infer from statistics.

---

Q: [CTF 12 Ch02 / Esoteric languages] A mainstream parser rejects your file. What does that actually eliminate?
A: It eliminates the mainstream-language hypothesis only for that parser, not other readings of the file.
Extra: A parser that passes suggests obfuscation instead of an esolang, so parse results sort the hypotheses in both directions.

---

Q: [CTF 12 Ch02 / Esoteric languages] An interpreter run on a Brainfuck-style file prints output. What do you do next?
A: Re-run triage on the output as a new artifact.
Extra: In Mind Boggle the output chain ran Brainfuck, then hex, then Base64, so the esolang was just one layer.

---

Q: [CTF 12 Ch02 / Esoteric languages] Why does Turing-completeness not guarantee your interpreter reproduces the intended output?
A: Turing-completeness only says the language can compute things, while cell width, tape edges and input handling differ between interpreters.
Extra: Verify behavior by running it, and suspect interpreter semantics when the output is almost right.

---

Q: [CTF 12 Ch02 / Esoteric languages] Transfer: you must run an unknown program or JSFuck-style payload to decode it. How do you do it safely?
A: Use a disposable container with no network access.
Extra: Evaluating attacker-supplied code can execute anything, so isolation matters more than the decoding goal.

---

Q: [CTF 12 Ch02 / Custom formats] You have an unknown file (`file` says `data`) and can feed the converter. What is the highest-leverage first move?
A: Build the smallest baseline input and compare against variants.
Extra: A minimal known-good sample isolates structure from content, so each later change maps to a specific field.

---

Q: [CTF 12 Ch02 / Custom formats] Why change only one property per comparison in differential analysis?
A: Changing one property makes any output difference attributable to that property alone.
Extra: Changing two at once leaves the field mapping ambiguous and wastes the experiment.

---

Q: [CTF 12 Ch02 / Custom formats] Identical output across an experiment. What do you do before concluding the property is irrelevant?
A: Increase the contrast of the change.
Extra: Lossy converters can hide small changes, so a weak perturbation proves nothing.

---

Q: [CTF 12 Ch02 / Custom formats] Output lengths differ between baseline and variant. Why look for an insertion before reading the `cmp` list?
A: A length change shifts every later byte, so `cmp` reports a flood of differences that all trace back to one insertion.
Extra: Align at the insertion point first, then compare the remainder.

---

Q: [CTF 12 Ch02 / Custom formats] Why can `cmp -l` offsets and `od -A d` offsets mislead you when cross-referencing?
A: `cmp -l` counts from 1 and prints octal, while `od -A d` counts from 0 in decimal.
Extra: Mixing them produces off-by-one field boundaries, so normalize both before recording a field offset.

---

Q: [CTF 12 Ch02 / Custom formats] Why must you test the extreme case where every flag bit is set?
A: A flag value can change a record's length, and only the extreme case exposes the variable-length behavior.
Extra: A parser built on fixed-length records will drift or hit impossible values when this case appears in the real file.

---

Q: [CTF 12 Ch02 / Custom formats] Why do identical colours in two image regions break a record-order hypothesis?
A: Identical content produces identical records, so you cannot tell which record is which.
Extra: Use distinct values per region so record order becomes visible in the output.

---

Q: [CTF 12 Ch02 / Custom formats] Your parser drifts or hits an impossible value mid-file. What do you do?
A: Build a baseline that forces the unexplained case.
Extra: Drift means a field behaves differently from your model, so provoke it deliberately instead of guessing.

---

Q: [CTF 12 Ch02 / Custom formats] What does it mean that "a confirmed field is usable even while others are open"?
A: You can parse and rely on a field with confirmed evidence without waiting to resolve the rest of the format.
Extra: Each field in your notes carries evidence and a status (confirmed, inferred or open), which keeps partial progress honest.

---

Q: [CTF 12 Ch02 / Custom formats] What is the success criterion for the final decoder?
A: It must consume the real file exactly.
Extra: Leftover or short bytes mean a field is wrong or missing, even if the output looks plausible.

---

Q: [CTF 12 Ch02 / Encoding vs crypto] What is the causal test for encoding versus crypto?
A: If all parameters are visible, it is encoding, and if one parameter is missing, it is crypto.
Extra: Encoding has a fixed alphabet and a keyless inverse, while crypto needs a secret you do not have.

---

Q: [CTF 12 Ch02 / Encoding vs crypto] Why is "printable output means the right key" wrong?
A: Wrong keys or wrong transforms can still produce printable bytes, so printability is weak evidence.
Extra: Accept a result only when it shows new structure such as words, a valid header or a checksum match.

---

Q: [CTF 12 Ch02 / Encoding vs crypto] Why is "encoding ruled out, so stop checking" a mistake?
A: Ruling out one encoding does not rule out others, and chained or custom layers can still hide the answer.
Extra: Keep checking for a missing parameter you could recover before committing to a crypto approach.

---

Q: [CTF 12 Ch02 / Encoding vs crypto] Transfer: you are 10 minutes in with no readable output, or your inverse needs a number you cannot name. What do you do?
A: Stop and re-triage rather than pushing on.
Extra: The procedure card caps the attempt at 15 minutes with a dead-end budget of two, because an unnamed parameter signals you may be on a crypto path.
