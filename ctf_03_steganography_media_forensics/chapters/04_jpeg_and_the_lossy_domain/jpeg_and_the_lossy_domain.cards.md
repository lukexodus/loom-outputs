---
status: draft
deck: Learning::CTF-03-Steganography-Media-Forensics  
tags: [weave, ch04]
---

Why does a ±1 pixel LSB edit fail to survive a JPEG round-trip? `[Ch04 / Lossy pixel survival]`  
A: The DCT-quantise-round step discards the edit, and the decoder rebuilds each pixel from 64 coefficients spread ~4–5 levels away, so extracted bits come out roughly coin-flip (~47% flipped).
Extra: The loss is causal at the rounding stage of the encode, not at the decode; repeat compression then re-quantises to the same integers, so nothing "wears back in."

---

A payload written into pixels after the last lossy step is recoverable, but a payload written before it is not. What single question decides which extractor to run? `[Ch04 / Ordering relative to lossy step]`  
A: Ask where the payload was written relative to the last lossy step; only post-step pixel writes are candidates, and true JPEGs get cheap container probes before any pixel extractor.
Extra: This is a decision rule, not a tool fact — it selects the tool family before you spend a probe.

---

Contrast: what did the lab observe for PNG→JPEG→PNG versus a plain identical PNG, and what does each outcome rule out? `[Ch04 / Refuted claims]`  
A: PNG→JPEG→PNG produced garbage with ≈47% flipped bits; a plain PNG stayed byte-identical, while JPEG showed ~4.1–4.9 mean pixel change. So "PNG→JPEG→PNG preserves LSB" and "JPEG is just a smaller PNG" are both refuted.
Extra: The ~47% figure is the direct signature of rounding destroying ±1 edits, not of a broken extractor.

---

JSteg-style embedding skips 0 and 1 and overwrites LSBs. What histogram signature does that produce, and why? `[Ch04 / Coefficient-domain families]`  
A: Pair equalisation over $(2k, 2k+1)$ pairs plus one-sided bin movement, which breaks the mirror test ($|z_1|$ or $|z_2| > 4$ flags it).
Extra: The rule forces paired counts toward equality, so the symmetric $\pm1$, $\pm2$ bins stop mirroring the clean image's shape.

---

Contrast JSteg vs F5 histogram signatures: what does each family move, and what stays conserved? `[Ch04 / Family discrimination]`  
A: JSteg equalises adjacent pairs and moves bins one-sidedly; F5's magnitude−1 rule makes the zero bin gain exactly the shrinkage count while the nonzero total falls by the same number. Steghide (value swaps) and OutGuess (repair step) conserve first-order counts and show no flag.
Extra: The discriminator is *which* count moves — pair statistics for JSteg, the zero-bin/nonzero-total ledger for F5.

---

Why do pixel-domain chi-square detectors score a genuine coefficient-domain stego image the same as a clean one? `[Ch04 / Pixel vs coefficient domain]`  
A: Decoded pixels are rounded blends of 64 coefficients, so no pixel-pair pattern survives to the pixel level; the chi-square test sees nothing.
Extra: The detector is measuring the wrong domain — the hiding lives in the integers, and the pixel layer is a lossy projection of them.

---

Boundary: a 166-byte payload gave $|z| \le 2.27$ and no flag on the mirror test. What does that actually bound? `[Ch04 / Probe sensitivity]`  
A: It bounds the probe, not the file — a short payload is diluted across the whole image, and in a real challenge you cannot test only the touched prefix the way the lab did.
Extra: Position and payload length set the detection floor, so "no flag" at small payload size says nothing about whether data exists.

---

What does a clean AC-luma histogram prove about a file that later turns out to carry a steghide payload? `[Ch04 / No-flag boundaries]`  
A: Nothing — the steghide payload sat under a clean histogram. "No flag" bounds the probe you ran, not the file's contents.
Extra: This is the general failure mode of negative results: they are statements about the detector, not the artifact.

---

Application: after 20 minutes, or a double "no flag" on the histogram probes, what is the correct next move? `[Ch04 / Re-triage trigger]`  
A: Stop and re-triage — fall through to the passphrase-gated probe rather than concluding the file is clean or extending the same probe.
Extra: The timebox and the double-no-flag rule exist to convert a null result into a redirect, not a verdict.

---

Decision trigger: what two conditions must both hold before starting the passphrase-gated extraction procedure? `[Ch04 / Passphrase-gated entry]`  
A: Magic bytes confirm JPEG/BMP/WAV/AU **and** `steghide --info` (or `stegseek --seed`) confirms embedded data with a passphrase prompt.
Extra: Both the container type and the tool's own embedding report are required; either alone is insufficient evidence to spend the timebox.

---

Invariant: what is the fixed order of passphrase attempts, and why can it never be reversed? `[Ch04 / Passphrase search order]`  
A: Empty → context-derived → bounded wordlist. Running the big wordlist first is roulette with a bigger list, not a shortcut.
Extra: Cheap, high-prior guesses come first; reversing the order spends the timebox before the likely answer is tried.

---

Error trap: `steghide` prints "corrupted" / "can not uncompress" on decode. What is that proof of, and what is the stored counterexample? `[Ch04 / Decode failure semantics]`  
A: It is proof of a wrong passphrase only, never proof of no payload — the Brooklyn Nine Nine case is the counterexample where the payload existed under a clean-looking failure.
Extra: The message is generated by the decryption path, so it reports key mismatch, not absence of data.

---

Invariant: how do you validate a successful steghide extraction, and why is the tool's own success line insufficient? `[Ch04 / Extraction validation]`  
A: Run `file` on the output path and validate by header. A tool's "wrote extracted data" / "Found passphrase" line is not proof.
Extra: The success message reflects the tool's internal state; the output bytes are the only ground truth about what was actually recovered.

---

Timebox: what is the wordlist wall-clock limit per file, and what happens on expiry or exhaustion? `[Ch04 / Wordlist timebox]`  
A: 15 minutes of wordlist wall-clock time per file; expiry or exhaustion is the re-triage trigger, not a reason to extend the same list.
Extra: The timebox bounds effort, not the hypothesis — the redirect goes to a different probe, not a longer run of the same one.

---

Primitive: what is ELA measuring, mechanically? `[Ch04 / ELA primitive]`  
A: Recompression error $e(x,y)$ = decoded pixels minus pixels after one resave at quality $q$ (displayed ×20).
Extra: The quantity is a difference of two decodes, so it only exists where the file has been through a lossy encoder at least once.

---

Contrast: ELA is evidence of what, and explicitly not evidence of what? `[Ch04 / ELA scope]`  
A: ELA is **edit** evidence about differing compression history; it is never payload evidence, so it cannot substitute for any probe in the payload sweep.
Extra: The causal chain needs differing history between regions — payload bytes appended after the scan share the image's history and produce no ELA signal.

---

Causal edge: when does ELA flag a region, and what two properties must the signal have? `[Ch04 / ELA flag rule]`  
A: Differing compression history between regions → differing movement on resave → ratio ≥ 2.0 **and** compact (lab threshold, [Inference]).
Extra: Both conditions are required; a bright but diffuse region fails the compactness test, which is why the flag is a conjunction.

---

Refuted: "bright ELA means hidden data." What killed it? `[Ch04 / ELA refuted — payload]`  
A: `payload.jpg` was identical to `orig.jpg` under ELA — appended/COM bytes are skipped by the decoder, so recompression error is unchanged.
Extra: The decoder never reads those bytes, so they cannot enter $e(x,y)$; use Tier 0 and the EOI check for appended data instead.

---

Refuted: "uniform ELA means unedited." What killed it? `[Ch04 / ELA refuted — splice]`  
A: `splice_quiet.jpg` scored 0.94 / 0.92 / 0.81 — a spliced image with a quiet ELA. Uniformity is not evidence of a single compression history.
Extra: A well-matched splice can share the surrounding history closely enough that the resave movement ratio stays under the flag threshold.

---

Habit: what must precede every tool invocation in this unit, and what bounds the ELA run? `[Ch04 / Probe discipline]`  
A: State the reason before every tool; resave quality is a bounded parameter (q90, q75); the timebox is 10 minutes, and a null result is bounded by the probes you ran.
Extra: Naming the reason first prevents tool roulette and makes the null result interpretable as a statement about a specific probe.

---

Transfer: a file's magic bytes say JPEG, `steghide --info` prompts for a passphrase, and ELA shows a bright compact region. What is the correct division of labour? `[Ch04 / Cross-unit transfer]`  
A: ELA tells you *where an edit happened*; it says nothing about the payload. Run the passphrase-gated procedure for the payload, and treat the ELA region as edit evidence only.
Extra: The two findings are independent claims about different things — compression history vs embedded data — and neither substitutes for the other.

---

Transfer: why is `steghide --info`'s passphrase prompt a stronger reason to spend the timebox than a broken histogram mirror? `[Ch04 / Evidence hierarchy]`  
A: The prompt is a direct report of an embedded payload by the tool that would extract it; a broken mirror is an indirect statistical signal that a short payload can fail to produce at all.
Extra: Direct tool confirmation narrows the hypothesis space far more than a threshold crossing on a diluted statistic.

---

Boundary: what are the stated limits on the coefficient-domain probe results, and why do they matter for a real challenge? `[Ch04 / Generalisation limits]`  
A: AC-luma only, one cover image, one threshold, simulated JSteg and F5, observed on Ubuntu 24.04.5 rather than the pinned Debian/Kali image.
Extra: Each limit is a dimension along which the threshold could shift, so a flag or no-flag on your target is a fresh observation, not a replay.
