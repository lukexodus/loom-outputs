## Chapter 4 Synthesis: JPEG and the Lossy Domain

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Challenge file arrives<br/>magic bytes = JPEG?"] --> B{"Tier 0 container probes<br/>file / strings / EOI tail"}
    B -->|"appended bytes or COM"| B1["Carrier is container-level<br/>ELA blind to this — use byte forensics"]
    B -->|"clean true JPEG"| C["Where was payload written<br/>relative to last lossy step?"]

    C -->|"before last save<br/>pixel LSB write"| D["ch04.it01: rounding erases ±1<br/>decoder spreads ~4–5 levels<br/>extracted bits ≈ coin flip (47%)"]
    C -->|"after / inside scan<br/>coefficient write"| E["ch04.it02: read stored DCT<br/>coefficients directly"]

    D -.->|"refuted path"| D1["PNG→JPEG→PNG<br/>does NOT preserve LSB"]

    E --> F{"Coefficient histogram<br/>AC-luma bins -4..+4"}
    F -->|"pair equalisation<br/>one-sided bin move<br/>|z1| or |z2| > 4"| F1["JSteg-style family<br/>structural signal"]
    F -->|"zero bin gains = shrinkage<br/>nonzero total falls"| F2["F5-style family<br/>structural signal"]
    F -->|"first-order counts conserved<br/>no flag"| F3["steghide / OutGuess<br/>swap or repair hides counts"]

    F3 --> G{"steghide --info /<br/>stegseek --seed<br/>passphrase prompt?"}
    G -->|"yes"| H["ch04.it03: ordered extraction<br/>empty → context-derived → wordlist<br/>VALIDATE by file header, not exit msg<br/>15-min timebox per file"]
    G -->|"no"| I["Stop at 20 min / double no-flag<br/>re-triage, do not declare clean"]

    H --> H1["Wrong-passphrase decode error<br/>≠ no payload (BN99 counterexample)"]

    A --> J["ch04.it04: ELA — EDIT detector only"]
    J -->|"differing compression history<br/>ratio ≥ 2.0, compact"| J1["evidence of splice/edit"]
    J -->|"uniform ELA"| J2["NOT proof unedited<br/>splice_quiet 0.94/0.92/0.81"]
    J -->|"payload.jpg == orig.jpg"| J3["refuted: bright ≠ hidden data"]

    J1 --> K["State reason before every tool<br/>resave q90/q75 bounded param<br/>10-min ELA timebox"]
    I --> K
    H1 --> K
    K --> L["Next: ch05.it01 audio sweep"]
```

The map encodes the chapter's spine: **the lossy step is a one-way gate for pixel-domain edits but a stable floor for coefficient-domain edits.** Everything in it01 (rounding erases LSBs) sets up why it02 works (integers survive). it02's histogram families split into "structural signal" (JSteg, F5) and "counts conserved" (steghide, OutGuess), and the conserved families are exactly what it03's passphrase gate exists to catch. it04 sits off to the side deliberately — ELA is an *edit* lens, wired into the same reason-before-tool / bounded-parameter / timebox habit but never into the payload path.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | A's failure mode | B's failure mode |
| --- | --- | --- | --- | --- |
| **Pixel-LSB extract (it01) vs. coefficient read (it02)** | File is PNG/BMP (never lossy) | File is a true JPEG and payload must post-date last save | On JPEG: ~47% bit flip, garbage output | On PNG: no DCT coefficients to read; wrong domain |
| **JSteg-family signal vs. F5-family signal (it02)** | Mirror test flags: one-sided bin movement, `|z1|`/`|z2|` > 4 | Zero bin gains exactly the shrinkage count and nonzero total drops by same | Short payload diluted → `|z|` ≤ 2.27, no flag (false clean) | Same dilution problem; needs magnitude histogram, not just mirror |
| **Histogram "no flag" vs. file is clean (it02/it03)** | Probe ran on full image, threshold stated, payload longer than dilution floor | `steghide --info` returns no embedded data | "No flag" only bounds the probe, not the file (steghide sat under clean hist) | `--info` can miss non-steghide payloads |
| **steghide decode error = wrong pass vs. no payload (it03)** | Tool says "corrupted"/"can not uncompress" | `file` on output shows no valid header AND `--info` was negative | Treating error as "no payload" (BN99 counterexample) | Declaring clean without a header check |
| **ELA bright = payload vs. edit (it04)** | Never — this inference is refuted | Region shows ratio ≥ 2.0 and compact → *edit* evidence | `payload.jpg` identical to `orig.jpg`; pure false positive | — |
| **ELA uniform = unedited vs. no signal (it04)** | Never — refuted | splice_quiet 0.94/0.92/0.81 shows uniform-but-edited | Missing a quiet splice entirely | — |
| **ELA vs. Tier 0 for appended/COM bytes (it04 vs. it01 container)** | Appended bytes or COM segment suspected | Edit/splice history in question | ELA identical on appended payload (decoder skips it) | Tier 0 blind to recompression-history edits |

**Rule of thumb:** ask *what domain the payload lives in* (pixels / coefficients / container bytes / edit history), then pick the lens. Never run a pixel extractor on a true JPEG, and never run ELA hoping to find a payload.

### Interleaved Practice Set

> [!question]  
> **Q1 — Mixed triage.** A challenge hands you `mystery.jpg`. `file` confirms JPEG, `strings` shows a clean EOI with 400 trailing bytes after it. A teammate runs an LSB pixel extractor and gets ~48% ones. They conclude "no payload, LSB failed." Using at least two units, explain what is wrong with their reasoning and what you do next.

> [!check]- Answer & Why  
> **Wrong on two counts.** (1) *it01:* a pixel-LSB extractor on a true JPEG is expected to return ~coin-flip bits (≈47% flipped in the lab) because DCT rounding erases ±1 pixel edits and the decoder spreads them ~4–5 levels — the garbage output is *predicted*, not evidence of absence. (2) *it04/it01 container:* the 400 bytes after EOI are the real lead — appended data is skipped by the decoder, so ELA would be identical and pixel extraction irrelevant. **Next:** carve the 400 trailing bytes (`dd`/`binwalk`), `file` them, and check for a payload container. State the reason before each tool; if the tail is a second file, you never needed the pixel domain at all.

> [!question]  
> **Q2 — Histogram reading.** You decode the AC-luma coefficient histogram of `maybe.jpg` over bins −4…+4. The zero bin is normal, but the ±1 and ±2 bins show one-sided movement and your mirror test gives `|z1| = 5.8`. Nonzero total is unchanged. Which embedding family does this fit, which does it *not* fit, and what single check separates the two?

> [!check]- Answer & Why  
> **Fits JSteg-style** (skips 0/1, overwrites LSBs → pair equalisation → one-sided bin movement → broken mirror, `|z1| > 4`). **Does not fit F5-style** — F5 would show the zero bin *gaining* exactly the shrinkage count with nonzero total *falling* by the same number; here nonzero total is unchanged. **Separating check:** compare zero-bin count and nonzero total against the clean baseline — F5's magnitude−1 shrinkage has a signature (zero up, nonzero down) that JSteg's LSB overwrite does not produce. Also confirm the flag isn't a short-payload dilution artifact (166-byte payload only reached `|z| ≤ 2.27` in the lab) by checking whether the whole image or only a prefix was measured.

> [!question]  
> **Q3 — Passphrase gate under time pressure.** `steghide --info cover.jpg` prompts for a passphrase. You try empty (fails), then a context-derived guess from the challenge title (fails). You have a 10M-word list. A teammate says "just run the big list, it's only 10 minutes." What does the chapter's procedure say, and what is the *validation* step you must not skip?

> [!check]- Answer & Why  
> **Order is invariant:** empty → context-derived → *bounded* wordlist. The big list is roulette with a bigger list, not a shortcut; running it before exhausting context-derived candidates inverts the order. The 15-minute wall-clock timebox per file applies; expiry or exhaustion is a **re-triage trigger**, not a reason to extend the same list. **Validation:** never trust the tool's "wrote extracted data"/"Found passphrase" line — run `file` on the output path and confirm a valid header. Also: a "corrupted"/"can not uncompress" decode error is proof of a *wrong passphrase only*, not of no payload (Brooklyn Nine Nine counterexample). If the timebox expires, stop and re-triage rather than conclude clean.

> [!question]  
> **Q4 — ELA interpretation.** You run ELA at q90 on `suspect.jpg`. The top-left region shows a ratio of 2.4 and is compact; the rest is uniform. A teammate says "the bright region is where the payload is hidden." Correct them, and say what the bright region *actually* licenses you to conclude — and what it does not.

> [!check]- Answer & Why  
> **Refuted inference.** "Bright ELA = hidden data" is killed by `payload.jpg` being identical to `orig.jpg` under ELA — a payload does not change recompression error. ELA is **edit evidence about differing compression history, never payload evidence.** The bright, compact region at ratio ≥ 2.0 (lab threshold, [Inference]) licenses: *that region has a different compression history — likely spliced/edited.* It does **not** license: "no payload elsewhere" (uniform ELA ≠ unedited — splice_quiet 0.94/0.92/0.81) and it does **not** find appended/COM bytes (decoder skips them → ELA identical). **Habit:** state reason before the tool, resave quality q90 is a bounded parameter, 10-minute timebox; a null result is bounded by the probes you ran.

### Novel Transfer Challenge

> [!question]  
> **Transfer.** A CTF gives you `final.jpg` (magic bytes JPEG, clean EOI, no trailing bytes). Tier 0 is clean. You run ELA at q75: one corner block is bright and compact (ratio 2.1), everything else uniform — you conclude the corner was spliced in and move on to pixel-LSB extraction on the corner, which returns noise. Re-triage the whole file using all four units: what did you do wrong, what two payload domains are still unexamined, and what is your ordered next-step plan with timeboxes and validation rules?

> [!check]- Answer & Why  
> **What went wrong:** (1) *it04* — ELA bright = *edit* evidence, not payload evidence; concluding "splice → payload is here" conflates two lenses. (2) *it01* — pixel-LSB on a true JPEG returns noise *by design* (~47% flip); the corner's noise is predicted, not exculpatory or incriminating. The splice conclusion itself may be sound (ratio 2.1, compact, [Inference]) but it is orthogonal to payload location. **Two unexamined domains:** *coefficient domain (it02)* and *passphrase-gated coefficient payloads (it03)* — both sit inside the scan and are invisible to ELA and to pixel extractors. **Ordered plan:** (a) decode AC-luma coefficient histogram, run mirror test and zero-bin/nonzero-total check — flag JSteg/F5 families or note "no flag bounds the probe, not the file"; (b) if steghide/OutGuess suspected (counts conserved), run `steghide --info` / `stegseek --seed`; (c) if passphrase prompt, ordered extraction empty → context-derived → bounded wordlist, 15-min timebox, **validate each output with `file`**, treat decode errors as wrong-pass only. Re-triage triggers: 20-minute mark or double "no flag" → fall through to passphrase-gated probe, do not declare clean. ELA's 10-minute timebox already spent; do not re-run it.
