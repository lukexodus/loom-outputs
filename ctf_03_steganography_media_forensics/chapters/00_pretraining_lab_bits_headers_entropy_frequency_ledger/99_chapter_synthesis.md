## Chapter 0 Synthesis: Pretraining: Lab, Bits, Headers, Entropy, Frequency, Ledger

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LAB["01 Lab: hash original sha256 → pin image digest → pin pkg versions → WHY line"]
    BITS["02 Bits: bit k = (x>>k)&1; LSB weight 1, MSB weight 128; bit planes"]
    HDR["03 Headers: signatures, offsets, endianness, length excludes header/CRC"]
    ENT["04 Entropy: 256-bin histogram → H = -Σ p log2 p → threshold on ≥4 KiB"]
    FREQ["05 Frequency: sine = wiggle; FFT bins; sr in header @24 LE; ceiling sr/2; spectrogram"]
    LEDGER["06 Ledger: claim + reason + confirm + falsify + timebox, written BEFORE run"]

    LAB -->|"evidence :ro, hash rechecked"| BITS
    BITS -->|"byte order & packing bugs must be tested"| HDR
    HDR -->|"where do data bytes begin?"| ENT
    HDR -->|"where does the sample stream start?"| FREQ
    BITS -->|"LSB carrier → bit planes"| ENT
    BITS -->|"low bits hidden in samples"| FREQ
    ENT -->|"high H ≠ encrypted (only not-compressible)"| LEDGER
    FREQ -->|"carrier decides lens: tones→spectrogram, low bits→planes"| LEDGER
    LAB -->|"thresholds from baseline, not result"| LEDGER
    LEDGER -->|"row run → artifact → sharpen or falsify → next row"| LAB
```

**Reading the map:** the lab (01) is the spine — nothing else happens without a hash-first, `:ro` frame. Bits (02) and headers (03) are the two "where is the data" tools: 02 gives you the arithmetic to pull a bit out of a byte; 03 tells you which bytes are data. Entropy (04) and frequency (05) are the two "what does it look like" instruments — one statistical, one spectral. The ledger (06) is the control loop that makes all five falsifiable.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Shared failure mode |
| --- | --- | --- | --- |
| **Bit plane (02)** vs **Spectrogram (05)** | Carrier is pixel/sample low bits; you can name `(x>>k)&1`. | Carrier is tones/shapes in audible band; sr and bin width matter. | Neither *proves* a payload exists just because you can extract a pattern. |
| **Entropy (04)** vs **Compression check** | You need "structured vs flat" on a slice ≥4 KiB. | You need to *name* the codec (magic bytes, header fields). | High H can't distinguish compressed from encrypted; small samples sag. |
| **Header offset (03)** vs **Bit plane offset (02)** | You're locating *fields* (length, sr, data start) with explicit `>`/`<`. | You're locating *bits within a byte* with shifts/masks. | Counting from the wrong origin (left vs right; header-inclusive length). |
| **`sha256` match (01)** vs **Correct analysis (06)** | You're proving the evidence is unchanged. | You're proving the claim is *supported* by a confirm artifact. | Treating integrity hash as proof of correctness. |
| **WAV length field (03)** vs **WAV byte rate (03)** | You need chunk size (excludes header, pad if odd). | You need a sanity check (byte rate = sr × block align). | Reading numbers as printed instead of little-endian. |
| **Threshold from baseline (06)** vs **Threshold from result (anti-pattern)** | You fixed the threshold *before* running (e.g., 0.383 for random). | You are rationalizing after seeing output. | Rounding an unresolved number to feel decisive. |
| **One failed parse (06)** vs **Payload absent (06)** | You have one falsifier that fired. | You have *multiple* rows, at least one confirm artifact. | Concluding absence from a single negative. |

### Interleaved Practice Set

> [!question] **Q1 — Cross-unit: entropy + header + lab.**  
> You receive `sample.bin`. `sha256` matches the case note. First 8 bytes are `89 50 4E 47 0D 0A 1A 0A` (PNG signature). You compute byte entropy over the whole file and get 7.94. A partner says: "7.94 is high, so the file is encrypted — we need to find the key." Using only Chapter 0 tools, what is wrong with that claim, and what is the correct next row in your ledger?
>
> [!check]- Answer & Why  
> Two errors. (1) **Entropy cannot separate compressed from encrypted** (Unit 04 boundary condition). 7.94 is consistent with a PNG that is anywhere from ~7.3 to ~8 — the whole-file number is meaningless because entropy belongs to *the slice measured*. (2) The claim "we need the key" is a conclusion with no falsifier. Correct next row: **claim** "the PNG's IDAT-compressed data region is flat (H ≥ 7.9 on ≥4 KiB)"; **reason** "Unit 04: compressed payload looks random-like"; **confirm** "extract IDAT bytes via chunk walker (Unit 03, big-endian length excludes header/CRC) and recompute H on that slice"; **falsify** "IDAT H ≤ 7.5 → not compressed-like, re-triage"; **timebox** 5 min. Also recheck `sha256` after (Unit 01 invariant).

> [!question] **Q2 — Cross-unit: bits + header + frequency.**  
> A WAV parses cleanly. `sr` at offset 24 (little-endian) reads 44100. You suspect a tone at 30 kHz carrying data. Where do you look first, and what do you *predict* before running anything? Then, separately, you suspect LSB steganography in the sample values. Which lens do you switch to, and why?
>
> [!check]- Answer & Why  
> Write the prediction *before* the run (Unit 03 + 06). **Prediction:** 30 kHz exceeds the ceiling sr/2 = 22.05 kHz, so it will alias to |30000 − 44100·round(30000/44100)| = |30000 − 44100| = **14,100 Hz**. If you see a confirmed line at ~14.1 kHz, that is the aliased 30 kHz tone (Unit 05 causal edge). **Row:** claim "a tone near 30 kHz is present, aliased to ~14.1 kHz"; confirm "spectrogram peak at ~14.1 kHz with bin width sr/N"; falsify "peak ≤ 2× away or absent → re-triage axis units". For LSB suspicion, **switch lens to bit planes (Unit 02)** — the carrier decides the lens: chosen tones → spectrogram; low bits → bit planes. Compute `(x>>0)&1` over the sample stream, pack bits both orders, compare against a known answer before trusting (Unit 02 invariant).

> [!question] **Q3 — Cross-unit: entropy + ledger + timebox.**  
> Row H2 (LSB plane, MSB-first packing) failed; row H3 (LSB plane, LSB-first packing) failed; row H4 (bit 1 plane, LSB-first) produced bytes with entropy 0.383 — matching your pre-run baseline for random bytes. Your timebox on H4 is 5 minutes and you are at minute 4. What do you do?
>
> [!check]- Answer & Why  
> **Do not** conclude "payload absent" from H2/H3 (Unit 06 error trap: one failed parse ≠ proof of absence — H4 succeeded on the same file). **Do not** round 0.383 toward "probably text". The correct move: since H4 produced output whose entropy *matches the pre-run baseline* (0.383 for random bytes, Unit 06 invariant: thresholds from baseline, never from result), write the **next sharper row** — not a rounder number: claim "bit-1 plane carries a byte stream with H ≈ 0.383"; reason "matches pre-run random baseline"; confirm "dump first 64 bytes as hex + check for known signature"; falsify "H differs by >0.1 from 0.383 on a fresh slice → re-triage". Recheck `sha256` (Unit 01). Two rows without falsifiers, or a spent timebox → **stop and re-triage** (Unit 06 decision trigger).

> [!question] **Q4 — Cross-unit: header + bits + lab.**  
> You are about to run a chunk walker on a PNG. Before the run, you must (a) state the WHY line, (b) write the field-layout prediction, and (c) name one arithmetic sanity check. Give all three, and name the endianness you will use.
>
> [!check]- Answer & Why  
> (a) **WHY:** "Locate the IDAT region so I can measure entropy on the compressed slice rather than the whole file (Unit 04)." (b) **Field layout from format:** 8-byte signature, then repeating [4-byte length (data only, excludes length/type/CRC)][4-byte type][length bytes data][4-byte CRC]. (c) **Sanity check:** walk to `IEND` and confirm the final offset equals file size; or re-derive first-chunk length from the on-screen bytes. **Endianness: big-endian (`>`)** — Unit 03 invariant. Write this *before* running (Unit 03 error trap: running the walker before writing the prediction removes your only feedback signal). Evidence `:ro`, hash rechecked after (Unit 01). If predicted offset is wrong once → recheck byte order; wrong twice → stop and re-triage.

### Novel Transfer Challenge

> [!question] **Novel scenario — unseen format, all six units.**  
> A colleague hands you `mystery.dat` and a case note claiming "audio file with a hidden image in the spectrogram." You have: the file, a `sha256`, and nothing else. You are on a 30-minute clock. Design your *entire* first-pass plan as a ledger — at least three rows — naming for each row the claim, the confirm artifact, the falsify artifact, the timebox, and which Unit's primitive or invariant it rests on. You must also state one thing you will **refuse** to conclude, and why.
>
> [!check]- Answer & Why  
> **Row 0 (pre-run, Unit 01):** Hash the original on the host; mount `:ro`; record image digest + package versions. *Confirm:* pre/post sha256 identical. *Falsify:* hash mismatch → stop, do not analyze. *Timebox:* 5 min. Invariant: evidence and output in separate folders.
>
> **Row 1 (Unit 03):** Claim "signature identifies the container and its endianness." *Confirm:* first 8–12 bytes match a known magic (e.g., `52 49 46 46 ... 57 41 56 45` → WAV, little-endian; `89 50 4E 47` → PNG, big-endian). *Falsify:* no known magic → re-triage as "unknown container", do not guess endianness. *Timebox:* 5 min. Invariant: read integers with explicit `>` or `<`; sanity-check with arithmetic from the header's own fields (e.g., byte rate = sr × block align).
>
> **Row 2 (Unit 04):** Claim "the whole-file entropy is uninformative; a ≥4 KiB slice is flat (H ≥ 7.9) or structured (≤ 6)." *Confirm:* 256-bin histogram on a named slice (e.g., data chunk), H computed with p_v = c_v/n. *Falsify:* H in the 6–7.9 no-call band → do not call compressed/encrypted; write a sharper slice. *Timebox:* 5 min. Boundary: high H ≠ encrypted.
>
> **Row 3 (Unit 05):** Claim "the header's sr (at offset 24 for WAV, LE) sets ceiling sr/2; a hidden image would appear as a structured pattern of tones, not a file-stored image." *Confirm:* spectrogram peak/line positions within 2× of prediction; `identical pixels: False` when you regenerate the spectrogram (proves the picture is computed, not stored). *Falsify:* predicted line positions off by >2× → recheck axis units first, stop and re-triage. *Timebox:* 10 min. Refuted misconception: a spectrogram is not an image stored in the file.
>
> **Refuse to conclude:** that the file is "encrypted" from high entropy alone (Unit 04 boundary), and that the payload is "absent" from one failed parse (Unit 06 error trap — H2/H3 failed, H4 succeeded on the same plane). Also refuse to treat a matching sha256 as proof the analysis is right (Unit 01 error trap). After each run: recheck sha256; if two rows lack falsifiers or a timebox is spent → stop and re-triage.
