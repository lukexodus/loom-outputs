---
status: draft
deck: Learning::CTF-03-Steganography-Media-Forensics  
tags: [weave, ch03]
---

# CTF 03 — Image Pixel Domain: LSB in Lossless Carriers (Chapter 3)

## Card 1 — Why write the extractor first

**Context:** [Ch03 / LSB embedding mechanics — triage decision]

Q: A truecolour PNG arrives with clean metadata and an LSB hint in the challenge text. Why write your own extractor before reaching for stego tools?

A: Because with clean metadata and an LSB hint you already have the parameter space (channel, scan, bit order, framing) — writing the extractor makes each parameter explicit and testable, whereas a tool hides those choices and can silently be the wrong one.

**Extra:** The extractor encodes your hypothesis; a tool you can't interrogate is tool roulette, and a failed run tells you nothing about which parameter was wrong.

---

## Card 2 — The ±1 invariant and what it constrains

**Context:** [Ch03 / LSB mechanics — invariant]

Q: LSB embedding changes each channel value by at most 1. What extraction constraint follows directly from that fact?

A: The embedded bit is the low bit of the stored value itself, so extraction is `(value >> k) & 1` per channel — no averaging or reconstruction is needed, and any candidate pixel whose value differs by more than 1 from a baseline cannot be a pure-LSB write.

**Extra:** The ±1 bound is also why LSB replacement is statistically detectable: it can only swap a value within its `(2k, 2k+1)` pair, never move it elsewhere.

---

## Card 3 — Outer pixel loop vs inner channel loop

**Context:** [Ch03 / LSB mechanics — scan agreement]

Q: Embedder scans pixels in an outer loop and channels (R,G,B) in an inner loop. Extractor scans channels in the outer loop and pixels in the inner loop. What is the observable outcome?

A: The extractor reads the right bits in the wrong order, so the output is scrambled even though every embedded bit is present — declared length and magic bytes fail.

**Extra:** Embedder and extractor must agree on channel, scan, bit order and framing; a correct set of bits in the wrong order is a failed extraction, not a near miss.

---

## Card 4 — The silent alpha drop

**Context:** [Ch03 / LSB mechanics — error trap]

Q: Your extractor calls `Image.convert("RGB")` on an RGBA PNG and returns garbage. What happened, and what is the fix?

A: `convert("RGB")` silently drops the alpha channel, so if the payload used the A channel (or the byte offsets shift), you extract from the wrong stream. Fix: read all channels including A and select the channel the evidence points to.

**Extra:** Silent lossy conversion is the mirror image of a scan-order bug — the data is still there, you just stopped reading part of the carrier.

---

## Card 5 — One correct byte is not a pass

**Context:** [Ch03 / LSB mechanics — error trap]

Q: Your extractor returns a plausible magic byte followed by junk. Should you accept the run?

A: No — a single correct byte is consistent with a wrong parameter that happens to align on the first byte (e.g. off by half a byte, or wrong bit order). Require a full-output check: magic bytes at the head, acceptable printable ratio, and flag shape.

**Extra:** The plausibility oracle applies to the whole output; near-misses usually mean one parameter is slightly off, and a partial match is evidence of a bug, not of success.

---

## Card 6 — Why hash comparison is the wrong oracle across machines

**Context:** [Ch03 / LSB mechanics — error trap]

Q: You and a teammate extract from the same PNG and get different SHA-256 of the output. What should you compare instead, and why?

A: Compare the extracted bytes (or their hash) rather than the carrier PNG hash — but if the *carrier* PNG differs between machines it may have been re-encoded. Since LSB data lives in exact byte values, any re-encode destroys it; compare extracted payload bytes, not file hashes.

**Extra:** PNG hashes are not stable across encoders/pillow versions; the payload bytes are the invariant that matters.

---

## Card 7 — Choosing to render bitplanes vs extracting directly

**Context:** [Ch03 / Bitplane inspection — triage decision]

Q: Lossless image, cheap probes (strings, metadata, `file`) are done, no obvious hit. What is the next probe before writing a parameterised extractor?

A: Render bitplanes 0–7 for R, G, B (and A) and compare head vs tail vs vertical strips — the *position* of structure in a plane tells you the payload's extent, channel and scan order, which then constrains the extractor.

**Extra:** The plane's position of noise carries the evidence; rendering planes is cheap and buys parameter hypotheses before you spend extractor cells.

---

## Card 8 — Position of noise vs existence of noise

**Context:** [Ch03 / Bitplane inspection — invariant vs trap]

Q: A plane-0 render looks uniformly noisy across the whole image. `hopper.png` (clean) shows head 0.50 / tail 0.49 noise. What does that comparison teach?

A: The *existence* of noise in plane 0 is not evidence of a payload — clean images routinely have noisy LSB planes. The *position* of noise (e.g. noise only in a leading stretch) is what carries the signal.

**Extra:** This is the trap that kills "noisy LSB plane means payload"; you must compare structure across head/tail/vertical regions, not just look.

---

## Card 9 — Sequential vs tiled payload signatures

**Context:** [Ch03 / Bitplane inspection — decision triggers]

Q: Plane 0 is noise-like in the leading 10% only, then clean; versus plane 0 noise-like along a row but rows repeat. What do these two signatures imply for extraction?

A: Leading-stretch-only noise → sequential payload: extract from that stretch, in that channel. Row-periodic noise → tiled payload: read one row (the tile) rather than the whole image.

**Extra:** The spatial periodicity of the anomaly is the parameter — it tells you *where* and *how far* to extract, not just which plane.

---

## Card 10 — Two-bit payload detection

**Context:** [Ch03 / Bitplane inspection — decision trigger]

Q: Plane 0 shows a head/tail contrast, and plane 1 shows the *same* head pattern. What does that imply?

A: The payload uses two low bits (2 bits per channel). Widen the extraction to read both plane 0 and plane 1, interleaved per the agreed bit order.

**Extra:** The two-bit demo is derived, not retired — but the invariant holds: matching structure in a second plane means the payload width exceeds one bit.

---

## Card 11 — A plane as a one-bit picture

**Context:** [Ch03 / Bitplane inspection — invariant]

Q: How is a bitplane computed, and why does each channel and each plane count as its own probe?

A: A plane is `(value >> k) & 1` per pixel — a one-bit image. Each channel and each plane is an independent binary image, so you get 4×8 = up to 32 cheap probes from one file.

**Extra:** Cheap probes before expensive extraction: if no plane shows positional structure across channels, your extractor grid has no justification yet.

---

## Card 12 — Value pairs and the ±1 bound

**Context:** [Ch03 / Statistical detection — primitive]

Q: Why are `(2k, 2k+1)` called "value pairs" in LSB-replacement statistics?

A: LSB replacement can only move a pixel's value within its own `(2k, 2k+1)` pair — it toggles the low bit, changing the value by ±1 max, so the pair is the natural unit over which replacement pulls counts to equality.

**Extra:** This is the statistical fingerprint of LSB replacement: natural images have unequal pair counts; replacement pulls every pair's two counts toward their mean.

---

## Card 13 — Chi-square ratio: expected count and per-pair contribution

**Context:** [Ch03 / Statistical detection — core formula]

Q: Under full LSB replacement, what is the expected count for each member of a pair with observed counts `a` and `b`, and what does each pair contribute to χ²?

A: Expected count is `(a+b)/2` for both; per-pair contribution is `(a−b)²/(a+b)`. Ratio = χ² ÷ number of pairs scored; baseline ≈ 1 for random LSBs.

**Extra:** The ratio being near 1 means the low bits look random (replacement or naturally random); far above 1 means unequal pairs (natural photo); the direction of evidence is asymmetric.

---

## Card 14 — Interpreting the ratio thresholds

**Context:** [Ch03 / Statistical detection — thresholds]

Q: You compute ratio = 1.2 on the full image, 1.4 on the first 10%, and 1.3 on the last 10%. What do you conclude?

A: Inconclusive — all three sit between the working thresholds (≤ 1.5 flag, ≥ 5 unequal, between = inconclusive). Do not widen the grid at random; re-triage.

**Extra:** The ratio is a screening tool, not proof: a low score never proves a clean file and a high score never proves a payload, so ambiguous cells force a hypothesis-ledger update, not a parameter sweep.

---

## Card 15 — Why a short payload evades the statistic

**Context:** [Ch03 / Statistical detection — boundary condition]

Q: A 256-byte payload was embedded in an otherwise clean image; the full-image χ² ratio looks the same as the clean baseline. Why, and what does that mean for your conclusion?

A: 256 bytes touches far too few pairs relative to the image, so the replaced pairs' contribution is swamped — the score is indistinguishable from clean. The correct conclusion is "not distinguishable at this sample size", not "no payload".

**Extra:** The statistic has a detection floor set by payload size; a null result covers only what the sample could resolve.

---

## Card 16 — Why the prefix must be scored separately

**Context:** [Ch03 / Statistical detection — causal edge]

Q: A sequential payload in the first 10% of the image yields full-image ratios of 184 / 152 / 121. Why is that a problem, and what must you do?

A: The full-image score stays large despite the payload being confined to the prefix, because the replaced region dominates. You must score the first 10% region separately to localise it — otherwise the full-image number misleads about extent.

**Extra:** Always report first 10%, last 10% and full image; the contrast localises the payload, the full score alone does not.

---

## Card 17 — Natural photo vs smoothed image score

**Context:** [Ch03 / Statistical detection — contrast/boundary]

Q: A clean astronaut photo scores 119–184 full image; a gravel-prefix image scores 0.88 prefix / 1.46 full. Why do smooth/dithered images score low *without* a payload?

A: Smoothing, resizing, grain or dither produce smooth histograms with near-equal pair counts, so the ratio drops toward 1 even with nothing embedded — the statistic conflates "random-looking LSBs" with "smoothed content".

**Extra:** This is why a low score never proves a clean file: it can be the image's own statistics, not evidence of absence.

---

## Card 18 — Lossless only: don't run χ² on JPEG

**Context:** [Ch03 / Statistical detection — boundary]

Q: Why must the χ² pair statistic not be applied to a JPEG carrier?

A: JPEG is lossy DCT-based compression — pixel values are reconstructed from quantised coefficients, so the `(2k, 2k+1)` LSB structure is destroyed and the statistic's assumptions fail. It applies to lossless carriers only (PNG/BMP etc.).

**Extra:** This is a ch03 boundary: JPEG steganography is a different chapter with different primitives, and running the wrong test is tool roulette.

---

## Card 19 — Timeboxing the statistical probe

**Context:** [Ch03 / Statistical detection — time rule]

Q: You've spent 15 minutes and both the first-10% region and full image come back inconclusive. What next?

A: Stop — update the hypothesis ledger and coverage ledger, then re-triage. Do not continue grinding the same statistic; inconclusive at the sample size means the probe cannot resolve the question.

**Extra:** The 15-minute box converts "keep trying" into a recorded coverage gap, which is a deliverable; an inconclusive probe is a result, not a failure.

---

## Card 20 — Writing the parameter list before extracting

**Context:** [Ch03 / Bounded parameter search — decision trigger]

Q: Before running any extractor, what must you write down, and why?

A: The full parameter list (channel, scan order, bit order, bit width, framing, offset) and N (number of cells). This bounds the search and makes every null result reportable as "k of N cells tried".

**Extra:** Without a pre-written grid you cannot tell a genuine negative from an untried cell, and you drift into widening the grid at random.

---

## Card 21 — When to abandon a tool for your own extractor

**Context:** [Ch03 / Bounded parameter search — decision trigger]

Q: A stego tool rejects the file, or its reported header disagrees with the file length. What is the correct move?

A: Switch to your own byte-level extractor — a tool that rejects the file or contradicts its own header cannot be trusted to have searched the right space, and your extractor gives you explicit parameter control.

**Extra:** The header/length disagreement is a causal signal that the tool is misparsing the carrier; continuing with it is tool roulette.

---

## Card 22 — Zero-length output is not "no payload"

**Context:** [Ch03 / Bounded parameter search — error trap]

Q: Your extractor returns a zero-length result and you log "no payload". Why is that wrong?

A: A zero byte can be the *first* byte of a zero-filled stream — e.g. a length field of 0, or an off-by-half-byte framing that produces an empty read. Zero length is consistent with several wrong parameters, not with a clean file.

**Extra:** Treat zero-length as a failed parameter hypothesis, not a negative; report it as a cell tried with its output length.

---

## Card 23 — 50% printable is a near miss, not a hit

**Context:** [Ch03 / Bounded parameter search — error trap]

Q: An extraction yields a 50% printable ratio. Hit or miss?

A: Near miss — 50% usually means one parameter is slightly off (here by half a byte), producing alternating good/bad characters. It is evidence the parameters are close, not that the payload is found.

**Extra:** The plausibility oracle needs stated thresholds (magic bytes, high printable ratio, flag shape); a borderline ratio is a prompt to refine the parameter, not to declare victory.

---

## Card 24 — Reporting nulls as k of N

**Context:** [Ch03 / Bounded parameter search — invariant]

Q: Why must every null result be reported as "k of N cells tried" rather than "no payload found"?

A: "No payload" claims the file is clean; "k of N" claims only that the searched cells failed, preserving the unsearched space as a coverage gap. The second is the only honest statement given a bounded grid.

**Extra:** This pairs with the triage rule: when every cell has run with no pass, re-triage rather than widening the grid at random.

---

## Card 25 — Colour type decides the carrier class

**Context:** [Ch03 / Palette & alpha carriers — causal edge]

Q: IHDR byte 25 is the colour type. How does its value (2 / 3 / 6) steer which extractors are worth running?

A: Type 2 (RGB) → per-channel pixel LSBs, no alpha. Type 6 (RGBA) → pixel LSBs including an alpha channel that viewers hide. Type 3 (indexed) → the stored pixel is a palette index, so the carrier is the index stream, not the rendered colour.

**Extra:** Colour type determines which carrier classes exist, which determines which extractors are justified — mismatched extractors are roulette.

---

## Card 26 — Alpha 0 hides the pixel, not the bytes

**Context:** [Ch03 / Palette & alpha carriers — invariant]

Q: A region has alpha = 0 but non-constant RGB underneath. Can it hold a payload, and how would you extract it?

A: Yes — alpha 0 hides the pixel from view but does not zero its RGB bytes, so extract in scan order from the RGB channels under the transparent region and check printable ratio.

**Extra:** Non-constant RGB under alpha 0 is exactly the "region the viewer never shows but the file stores"; constant alpha with no duplicate palette entries means stop and re-triage within the 20-minute box.

---

## Card 27 — Indexed PNGs: why the rendered colour hides the payload

**Context:** [Ch03 / Palette & alpha carriers — causal edge]

Q: Two palette entries map to the same visible colour. Where does the steganographic difference live, and why can't you see it?

A: It lives in the index stream — the stored pixel is an index, and rendering collapses duplicate palette colours so the LSB difference of the indices (or palette entries) vanishes visually. Extract the index bytes, not the rendered RGB.

**Extra:** In indexed files the index is the carrier; the palette maps index → colour, so duplicate colours are a place to hide index-level differences the eye never sees.

---

## Card 28 — Lossless LSB vs lossy JPEG (chapter boundary)

**Context:** [Ch03 / Chapter boundary — contrast]

Q: Why does pixel LSB embedding survive a PNG round-trip but not a JPEG re-encode?

A: PNG is lossless — exact byte values are stored and returned, so the low bit is preserved. JPEG quantises DCT coefficients, reconstructing approximate pixel values, so the low bit is destroyed by compression noise.

**Extra:** This is the ch03 → ch04 boundary: pixel-domain LSB assumes a lossless carrier, and "why pixel LSB does not survive JPEG" is the next unit.

---

## Card 29 — Retrieval: the triage ladder for a lossless image

**Context:** [Ch03 / Transfer — full triage order]

Q: Given a lossless image with an LSB hint, state the order of probes from cheapest to most expensive and the decision at each step.

A: (1) `file`/metadata/strings; (2) bitplane renders 0–7 across R,G,B,A with head/tail/vertical comparison; (3) χ² pair statistic on first 10%, last 10%, full with stated thresholds; (4) write the parameter list and N, then run the bounded extractor grid; (5) every output judged by the same plausibility oracle.

**Extra:** Each step constrains the next — plane structure gives scan/channel hypotheses, the χ² localises extent, and the parameter list bounds the extraction so nulls are reportable as k of N.

---

## Card 30 — Transfer: diagnosing a partial extraction

**Context:** [Ch03 / Transfer — debug a near-miss]

Q: Your extractor returns the correct magic bytes, then alternating readable and junk characters, then a plausible flag fragment. What is the most likely single fault, and what do you check first?

A: A one-parameter misalignment — most likely bit order or half-byte framing — producing periodic corruption. Check the framing/bit-order parameter against the anchor's agreed convention before widening the grid.

**Extra:** A periodic corruption pattern is the signature of a single mismatched parameter; the whole-output oracle (magic + printable ratio + flag shape) tells you it's a near miss, not a pass.
