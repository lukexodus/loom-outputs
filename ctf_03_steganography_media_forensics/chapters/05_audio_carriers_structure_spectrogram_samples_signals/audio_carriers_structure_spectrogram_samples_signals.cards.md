---
deck: Learning::ctf_03_steganography_media_forensics
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / WAV Structure] How do you compute where the logical end of a WAV file is from its RIFF header?
A: $8 + \text{riff\_len}$.
Extra: The 8 covers the `RIFF` tag and the length field, which `riff_len` does not count.

---

Q: [Ch5 / WAV Structure] Why does a metadata chunk placed before `data` break a script that hardcodes a 44-byte header?
A: The sample start moves, so the script reads metadata bytes as audio.
Extra: 44 bytes is only correct when `fmt` is 16 bytes and `data` is the next chunk, so walk the chunks instead.

---

Q: [Ch5 / WAV Structure] A chunk walk lands on a garbage chunk id with a huge length. What is the most likely walking error?
A: A pad byte after an odd-length chunk was skipped.
Extra: The pad byte is not counted in `len`, so ignoring it leaves the walk one byte off the next boundary.

---

Q: [Ch5 / WAV Structure] What is the exact rule for walking from one chunk to the next?
A: Advance by 8 (id + len) plus `len`, plus 1 pad byte if `len` is odd.
Extra: Odd-length chunks are padded to an even boundary, but the pad is outside `len`.

---

Q: [Ch5 / WAV Structure] How do you compute a WAV file's duration from header fields?
A: $\text{data\_len} / \text{byte\_rate}$.
Extra: `byte_rate` already folds in channels, rate, and bit depth, so no separate multiplication is needed.

---

Q: [Ch5 / WAV Structure] Why is a near-match between computed and expected duration a poor way to confirm your chunk layout?
A: Duration is insensitive: a misparsed layout shifted by a few bytes still gives almost the same number.
Extra: Confirm layout by walking to a clean end-of-file, not by eyeballing a duration.

---

Q: [Ch5 / WAV Structure] `riff_len + 8` is smaller than the file size. What does that tell you and what do you do next?
A: There are bytes outside the container, so carve them out and test them.
Extra: Players stop at the logical end, so trailing data is invisible to playback but present on disk.

---

Q: [Ch5 / WAV Structure] Contrast: why must you walk `fmt` by its `len` instead of assuming 16 bytes?
A: `fmt` can be 18 bytes, or 40 with the extensible tag `0xFFFE`.
Extra: Assuming 16 puts the next chunk start inside `fmt` and corrupts every later offset.

---

Q: [Ch5 / WAV Structure] The first four bytes are not `RIFF`. What should you do?
A: Stop and re-identify the format, since it may be `RF64` (very large files) or `RIFX` (big-endian).
Extra: A little-endian walk of a `RIFX` file produces nonsense lengths rather than an obvious error.

---

Q: [Ch5 / WAV Structure] A chunk's length field overruns the end of the file. How should you treat it?
A: Log it as a finding, not as truth.
Extra: Size fields can lie, through tampering or placeholder values, so the file bytes are the ground truth.

---

Q: [Ch5 / WAV Structure] What does a clean chunk walk with nothing left over actually let you conclude about hidden data?
A: Only that none was found by the probes you ran.
Extra: A clean walk rules out structural hiding, not hiding inside the sample data.

---

Q: [Ch5 / Sample Encoding] In interleaved 16-bit PCM, what is the byte order and layout of one frame?
A: One sample per channel, each stored low byte first (little-endian).
Extra: A stereo frame is 4 bytes: L-low, L-high, R-low, R-high.

---

Q: [Ch5 / Sample Encoding] Transfer: what is the byte offset of channel $c$ in frame $n$ for 16-bit PCM with $C$ channels?
A: $n \cdot 2C + 2c$ from the start of `data`.
Extra: Each frame is $2C$ bytes and each sample is 2 bytes.

---

Q: [Ch5 / Spectrogram] Why can't you make a spectrogram sharp in both time and frequency?
A: $\Delta t \cdot \Delta f = 1$, so a longer window sharpens frequency and blurs time, and a shorter window does the reverse.
Extra: If a feature looks smeared, change the window length rather than concluding the data is noise.

---

Q: [Ch5 / Spectrogram] Is a spectrogram image stored in the WAV file as pixels?
A: No. It is computed from the samples.
Extra: Changing window or range reveals different views of the same data, which is why re-rendering is a legitimate probe.

---

Q: [Ch5 / Spectrogram] A clean RIFF walk shows ordinary audio. What is the next decision, and what must accompany it?
A: Try a spectrogram, with a stated reason for doing so.
Extra: Stating the reason keeps the probe a hypothesis test rather than roulette.

---

Q: [Ch5 / Spectrogram] The spectrogram shows only music. What is the right next step?
A: Change one parameter (window or frequency range) and say why.
Extra: One change at a time keeps the result attributable; a single default render doesn't justify "nothing here".

---

Q: [Ch5 / Spectrogram] You see a hard-edged rectangle or glyph-like shape in the spectrogram. What do you do?
A: Zoom in with a longer window on that time slice.
Extra: A longer window sharpens frequency detail, which is what a glyph's strokes depend on.

---

Q: [Ch5 / Spectrogram] The spectrogram shows structure but it is unreadable. What question should you ask?
A: Whether a clean reference of the same audio exists to compare against.
Extra: Differences from a reference separate injected structure from the original recording.

---

Q: [Ch5 / Spectrogram] Why is a flat line at 15.5 kHz not by itself a payload?
A: A steady tone is just a feature and needs a hypothesis, since it may be a recording artifact or carrier.
Extra: Treat it as a lead to test, not a conclusion.

---

Q: [Ch5 / Spectrogram] A step in the spectrogram looks like about 3 dB. What should you do before relying on it?
A: Measure it.
Extra: Eyeballed intensity on a color map is unreliable, and small steps can be display artifacts.

---

Q: [Ch5 / Spectrogram] Why is running `binwalk` right after a clean chunk walk a trap?
A: With no hypothesis pointing to embedded files, it is roulette rather than a reasoned probe.
Extra: The chunk walk already covered container structure, so the remaining question is about sample content or trailing data.

---

Q: [Ch5 / Sample LSB] When do you run the Probe 1 grid (unit × channel) on a WAV file?
A: When the file is lossless 16-bit PCM and there is a bit-level hint.
Extra: Lossy compression would destroy LSBs, so the probe only makes sense on lossless carriers.

---

Q: [Ch5 / Sample LSB] Why must the Probe 1 grid include "byte" as a unit and not only "sample"?
A: Data may be hidden one bit per byte (both low and high bytes), not only one bit per sample.
Extra: Sampling only per-sample positions misses byte-level layouts.

---

Q: [Ch5 / Sample LSB] Transfer: your image-LSB extractor outputs garbage on a stereo WAV. What did you most likely forget to change?
A: Byte order and channel interleave.
Extra: Audio samples are little-endian and interleaved by channel, so the image extractor's pixel ordering doesn't apply.

---

Q: [Ch5 / Channel Difference] What does $L - R$ cancel, and what does $L + R$ cancel?
A: $L - R$ cancels content shared by both channels; $L + R$ cancels content that is opposite in the two channels.
Extra: Hidden content that is anti-phase or only in one channel survives the matching operation.

---

Q: [Ch5 / Channel Difference] When do you run Probe 2 (channel difference)?
A: On a stereo file when Probe 1 was null, or the carrier is lossy, and there is a channel hint.
Extra: Channel-level hiding does not depend on LSB survival, so it works where Probe 1 cannot.

---

Q: [Ch5 / Channel Difference] The difference signal's ratio to the original is under 5%. What should you do?
A: Amplify it and inspect it; do not declare "empty".
Extra: A quiet difference can still hold a payload, and it only looks like silence at the original scale.

---

Q: [Ch5 / Channel Difference] You see no pass in the probes, and the difference signal is loud. What now?
A: Stop and re-triage.
Extra: A loud difference means the channels genuinely differ, so the hypothesis, not the amplification, is wrong.

---

Q: [Ch5 / Playback Transforms] Audio is speech-like but unintelligible. In what order do you try transforms?
A: Reverse the frames first, then try a rate change.
Extra: Reversal is a cheap, deterministic check; a rate change reinterprets the same samples at a different speed.

---

Q: [Ch5 / Playback Transforms] Contrast: how do reversal and a rate change differ in what they do to the sample bytes?
A: A rate change leaves the sample bytes identical (only the header or playback speed changes); reversal reorders the frames.
Extra: A rate change is a metadata or playback interpretation, not an edit of the data.

---

Q: [Ch5 / Playback Transforms] Why must you reverse frames and not individual bytes?
A: Reversing bytes swaps each sample's low and high byte and interleaves channels wrongly, so the audio becomes noise.
Extra: The frame is the smallest unit that preserves sample values and channel alignment.

---

Q: [Ch5 / Sample LSB] Why is a hidden payload not required to be audible?
A: LSB and channel-difference payloads sit below the audible level, so a payload can exist with no audible trace.
Extra: Judge by extraction results, not by listening.

---

Q: [Ch5 / Sample LSB] A probe yields a short printable string. Why should you not accept it as a hit?
A: Short strings arise from noise; in this unit 5 bytes of noise scored 80% printable.
Extra: Demand length, structure (a flag shape or a valid header), or a second consistent probe.

---

Q: [Ch5 / Signals] What defines one DTMF symbol, and which pair encodes `5`?
A: One row frequency plus one column frequency; `5` is 770 Hz + 1336 Hz.
Extra: Rows are 697/770/852/941 Hz and columns are 1209/1336/1477/1633 Hz.

---

Q: [Ch5 / Signals] Transfer: a tone pair of 941 Hz + 1477 Hz appears. Which key is it?
A: `#`.
Extra: Row 941 is the bottom row (`*`, `0`, `#`) and column 1477 is the third column.

---

Q: [Ch5 / Signals] How is Morse represented in an audio signal?
A: As on/off tone durations in a 1:3 ratio (dot to dash).
Extra: Timing, not pitch, carries the information, so you measure durations.

---

Q: [Ch5 / Signals] How does SSTV encode an image in audio?
A: A 1200 Hz sync pulse marks each line, and brightness maps to a frequency between 1500 and 2300 Hz.
Extra: The sync tone is how a decoder lines up each row.

---

Q: [Ch5 / Signals] What is the workflow for choosing a decoder for a signal in the spectrogram?
A: Spectrogram shape → recognize a signature → apply the one matching decoder.
Extra: A shape-based hypothesis avoids running every decoder blindly.

---

Q: [Ch5 / Signals] After a decoder produces output, what is the next step?
A: Run a plausibility check (hex pairs, printable ratio, flag shape) and either accept or kill the hypothesis.
Extra: Decoders emit something from almost any input, so output alone proves nothing.

---

Q: [Ch5 / Signals] A DTMF decode is missing every `A`–`D`. Is it the signal or the tool?
A: Check the decoder's alphabet first; some decoders drop the 1633 Hz column, so it is a probe limit.
Extra: The signal may well contain the 1633 Hz column; the missing symbols are a property of the tool.

---

Q: [Ch5 / Signals] Why state your `#`→`F` mapping explicitly in a DTMF write-up?
A: It was this challenge's convention, not a standard, so a reader (or you) can't assume it.
Extra: Verify the mapping against the oracle (the flag format or a checker), not by intuition.

---

Q: [Ch5 / Signals] Your environment lacks the usual decoder tool. What is the fallback?
A: Use a file-based substitute that works on the WAV file directly.
Extra: Environment-limited tools shouldn't block the probe; the signal lives in the file.

---

Q: [Ch5 / Signals] What is the provenance limit on the Morse and SSTV worked examples in this chapter?
A: The audio was generated for the unit to verify syntax only; only the DTMF example is a real retired challenge.
Extra: A worked example on a retired Morse or SSTV challenge is left for a follow-up unit.

---

Q: [Ch5 / Signals] What timebox applies to signal triage, and what do you do if no signature matches?
A: 20 minutes overall; re-triage if no signature matches.
Extra: A timebox forces you to revisit the hypothesis instead of grinding on a decoder.
