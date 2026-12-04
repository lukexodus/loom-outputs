# Epistemic Curriculum Audit: CTF 03 — Steganography & Media Forensics

> [!danger] Verdict: `FAIL` (confidence: 0.99)
> Author: `claude` | Critic: `chatgpt` | Checked: `2026-12-04T12:46:50.416308+00:00`

## Executive Summary

The curriculum has a strong forensic mindset, useful evidence-preservation practices, and generally appropriate novice-oriented instructional structure. However, it contains a demonstrable technical error in the PNG header interpretation, incomplete and potentially misleading reproducibility guidance, and prerequisite and boundary-condition gaps. More importantly, the supplied curriculum is incomplete: several major units are placeholders or absent, so their technical correctness and learning progression cannot be independently audited.

## Findings

### 1. [HIGH] `technical_error` @ Evidence-Safe Forensic Lab — Worked Example, Step 3
- **Claim / Passage:** 'docker run --rm debian@sha256:<yours> sh -c 'apt-get update -qq && apt-cache policy file xxd''
- **Critique:** The example assumes that `xxd` is independently installable as an APT package. On Debian-family distributions, `xxd` is commonly provided by the `xxd` package in newer releases or through the vim-common package in other configurations. Package availability and naming must be verified rather than assumed. Additionally, the package index obtained through `apt-get update` is not necessarily reproducible merely because the base image is pinned.
- **Suggested Fix:** Explicitly inspect package ownership and availability using `apt-cache policy xxd vim-common file`. Select the actual available package and pin it. For reproducible builds, use a dated Debian snapshot repository or otherwise pin the repository state, not just the base image and package version.

### 2. [HIGH] `technical_error` @ Evidence-Safe Forensic Lab — Worked Example, Step 4
- **Claim / Passage:** `apt-get install -y --no-install-recommends file=<version-from-step-3> xxd=<version-from-step-3>`
- **Critique:** The installation command assumes the package names and version syntax discovered in Step 3 will work unchanged in the Dockerfile. However, package dependencies can change as repository metadata changes, and pinning only the explicitly requested packages does not pin their transitive dependencies. Consequently, the resulting image is not necessarily reproducible even when the base image digest is fixed.
- **Suggested Fix:** Explain the distinction between a pinned base image, pinned direct packages, and a fully reproducible dependency environment. Use a dated snapshot repository and record the complete installed package manifest with `dpkg-query -W`.

### 3. [HIGH] `boundary_gap` @ Evidence-Safe Forensic Lab — Conceptual Why + Worked Example
- **Claim / Passage:** "The kernel refuses every write to the mounted folder."
- **Critique:** This overstates the protection provided by a read-only bind mount. It prevents writes through that mount, but does not guarantee that the underlying host file cannot be modified through another writable path, another process, or another mount. It also does not protect against malicious kernel-level behavior or all container-escape scenarios.
- **Suggested Fix:** Qualify the claim: `:ro` prevents ordinary writes through that particular mount. Preserve a separate trusted original, restrict other writable access, and compare hashes against a separately protected baseline. Explain that container isolation is risk reduction, not a complete security boundary.

### 4. [MEDIUM] `misconception` @ Evidence-Safe Forensic Lab — Conceptual Why + Worked Example
- **Claim / Passage:** "Change one byte and the whole fingerprint changes."
- **Critique:** This describes expected SHA-256 behavior but sounds deterministic. Cryptographic hashes can theoretically collide, meaning different byte sequences can produce the same digest. A matching digest provides extremely strong practical evidence of byte identity, not a mathematical proof of identity.
- **Suggested Fix:** Replace with: `Changing file contents will overwhelmingly likely produce a different SHA-256 digest. A matching digest is strong practical evidence that the bytes are identical, assuming the trusted baseline and hash implementation are sound.`

### 5. [MEDIUM] `boundary_gap` @ Evidence-Safe Forensic Lab — Faded Example
- **Claim / Passage:** "On FAILED, treat the working copy as contaminated: Restore evidence/clip.wav from the original download."
- **Critique:** The instructions do not adequately distinguish the original evidence, the analysis copy, and the trusted baseline. If the original download itself was modified, restoring from that same modified location does not restore trustworthy evidence. The response also does not address documenting the discrepancy before restoration.
- **Suggested Fix:** Introduce three explicit concepts: immutable original, working copy, and independently recorded baseline hash. On mismatch, stop analysis, preserve the affected copy for investigation, document the discrepancy, and obtain a fresh verified copy from the original source.

### 6. [MEDIUM] `prerequisite_leap` @ Evidence-Safe Forensic Lab — Advance Organizer
- **Claim / Passage:** "A pinned base image with versioned package installs"
- **Critique:** The curriculum assumes learners understand image digests, package repositories, package versions, Docker bind mounts, and shell quoting. The short refresher defines containers and exit codes but does not explain the difference between a mutable image tag and an immutable digest, or how Docker volume syntax is interpreted.
- **Suggested Fix:** Add a short prerequisite exercise showing `docker image inspect`, explaining `repository:tag` versus `repository@sha256:digest`, and visually distinguishing host paths from container paths in a bind mount.

### 7. [MEDIUM] `technical_error` @ Evidence-Safe Forensic Lab — Wrong Hypothesis
- **Claim / Passage:** "I simulated an 'auto-repair' by appending one byte" followed by `sha256sum tampered.bin`.
- **Critique:** The subsequent displayed failure says `sample2.bin: FAILED`, but the preceding commands create and hash `tampered.bin`. No command shown generates or checks `sample2.bin`. This breaks the claimed reproducibility of the example and confuses novice learners about which file is being validated.
- **Suggested Fix:** Use consistent filenames throughout. For example, run `cp sample.bin tampered.bin`, append the byte, then compare `tampered.bin` against the original recorded digest using an explicitly shown checksum-check command.

### 8. [HIGH] `technical_error` @ Reading a Binary Header by Offset — Entry Prediction
- **Claim / Passage:** "The next four bytes are `00 00 00 0d`. Is that four-byte number 13 or 218,103,808?"
- **Critique:** The curriculum correctly identifies the PNG value as 13 using big-endian interpretation. However, the introductory discussion risks teaching that endianness is inferred from plausibility rather than specified by the file format. The answer partially corrects this, but the conceptual framing should explicitly establish that byte order is a format-defined property.
- **Suggested Fix:** State before the exercise that PNG multi-byte integers are big-endian because the PNG specification defines them that way. Explain that the same four bytes can represent different values under different byte-order conventions, and that format documentation determines which interpretation applies.

### 9. [MEDIUM] `prerequisite_leap` @ Reading a Binary Header by Offset — Struct Format Strings
- **Claim / Passage:** "Python's `struct.unpack(fmt, bytes)` converts raw bytes to integers."
- **Critique:** The explanation introduces Python's struct format language without first demonstrating tuple return values, exact input-length requirements, or the distinction between signed and unsigned integers. A novice may incorrectly assume that `unpack` accepts arbitrary-length buffers or returns a single integer.
- **Suggested Fix:** Add a minimal runnable example: `struct.unpack('>I', bytes.fromhex('0000000d'))` returns `(13,)`. Explain that the buffer must contain exactly the number of bytes required by the format and that `I` means unsigned 32-bit integer.

### 10. [HIGH] `boundary_gap` @ Reading a Binary Header by Offset — Struct Format Strings
- **Claim / Passage:** "Without it, Python uses the machine's own byte order and may insert padding bytes, so the same code can give different answers on different machines."
- **Critique:** This explanation conflates native byte order and native alignment. Python's default struct mode uses native byte order, native size, and native alignment. However, the `I` format generally remains a four-byte unsigned integer on conventional Python platforms. The explanation does not clarify that the padding issue arises between fields in native mode rather than simply because the prefix is omitted.
- **Suggested Fix:** Explain the three native-mode properties separately: byte order, C-compatible sizes, and alignment padding. Demonstrate `@` versus `>` or `<`, and recommend explicit standard-endian prefixes for file parsing.

### 11. [HIGH] `boundary_gap` @ Reading a Binary Header by Offset — Worked Example 1: PNG
- **Claim / Passage:** "The CRC (checksum), not checked here"
- **Critique:** The example correctly identifies the CRC field but does not explain that a valid PNG chunk CRC covers both the four-byte chunk type and the chunk data, excluding the length field. This is particularly important because later curriculum units explicitly cover CRC repair and tampered PNG headers. A novice may assume that the CRC covers the entire record.
- **Suggested Fix:** Add the CRC coverage rule: `CRC = CRC-32(chunk_type || chunk_data)`. Explain that the stored CRC is four-byte big-endian and that CRC validation detects accidental or deliberate modification but is not cryptographic authentication.

### 12. [MEDIUM] `boundary_gap` @ Reading a Binary Header by Offset — Worked Example 1: PNG
- **Claim / Passage:** "The signature `89 50 4E 47` triggers the PNG layout."
- **Critique:** A matching PNG signature is useful identification evidence but is not sufficient to establish that a file is a valid PNG. The example does not explicitly distinguish format identification from structural validation. Truncated files, malformed chunk lengths, invalid CRCs, and deliberately crafted polyglots can begin with the correct signature.
- **Suggested Fix:** Add a boundary note distinguishing signature recognition from complete format validation. Require checking the signature, chunk boundaries, valid chunk ordering, CRCs, and terminal IEND chunk before classifying a file as structurally valid PNG.

### 13. [MEDIUM] `prerequisite_leap` @ Reading a Binary Header by Offset — Conceptual Why + Worked Example
- **Claim / Passage:** "A record is one self-contained block of bytes inside a file."
- **Critique:** The definition implies that records are always independently self-contained. Many formats have interdependent records, required ordering, shared state, or nested structures. PNG chunks, for example, have ordering and semantic dependencies.
- **Suggested Fix:** Define a record or chunk as a bounded unit of bytes with a recognizable structure. Explain that its interpretation can depend on other records and on format-specific ordering rules.

### 14. [MEDIUM] `boundary_gap` @ Reading a Binary Header by Offset — Conceptual Why + Worked Example
- **Claim / Passage:** "The length tells you where the next header begins, so you never need to understand the data in between."
- **Critique:** This is valid only when the format defines a reliable length field and the field has been validated against the available file size and format limits. Malicious or corrupted lengths can cause integer overflow, out-of-bounds reads, incorrect offsets, or denial-of-service behavior in parsers.
- **Suggested Fix:** Add a safe offset-walking invariant: before advancing, verify that the declared length is within the remaining file size, that arithmetic cannot overflow, and that the complete header and trailer are present. Reject or flag impossible lengths rather than blindly seeking.

### 15. [HIGH] `boundary_gap` @ Reading a Binary Header by Offset — Worked Example 1: PNG
- **Claim / Passage:** "The next record would start at 8 + 4 + 4 + 13 + 4 = 33."
- **Critique:** The arithmetic is correct for a complete PNG chunk beginning at offset 8 with a 13-byte data field. However, the curriculum does not explain that a PNG chunk must be fully available before the computed offset is trusted. The later offset-walking method needs to account for truncated chunks and invalid lengths.
- **Suggested Fix:** Retain the equation and add a bounds check: `next_offset = current_offset + 12 + length`; require `next_offset <= file_size` before reading the next chunk. Explain that this calculation assumes the length field has been decoded correctly and the chunk is complete.

### 16. [MEDIUM] `boundary_gap` @ Reading a Binary Header by Offset — Worked Example 1: PNG
- **Claim / Passage:** "The four 1-byte"
- **Critique:** The provided curriculum ends abruptly during the PNG field explanation. The subsequent code, parsing procedure, validation, output, and exercises are unavailable. Consequently, the claimed progression from manual offset reading to an actual parser cannot be evaluated.
- **Suggested Fix:** Provide the complete remainder of the unit, including the actual parsing code, bounds checks, CRC handling, expected output, and a malformed/truncated PNG exercise.

### 17. [HIGH] `boundary_gap` @ Bit Masks, Shifts, and Bit Planes (Produced, Not Read)
- **Claim / Passage:** "[Content pending]"
- **Critique:** This is a core prerequisite for LSB steganography, bit-plane inspection, and self-written extractors. The unit is entirely absent, preventing verification that learners can correctly perform bitwise operations before encountering those applications.
- **Suggested Fix:** Complete the unit with binary representation, AND/OR/XOR, left and right shifts, masking, bit indexing, MSB/LSB distinction, and worked byte-level examples. Include a self-written extraction exercise before introducing image steganography.

### 18. [HIGH] `prerequisite_leap` @ Syllabus — The Fixed Sweep: Ordering by Information Gain per Second
- **Claim / Passage:** "Ordering by Information Gain per Second"
- **Critique:** Information gain is introduced as an optimization principle without defining what information gain means, how candidate hypotheses are represented, or how time cost is estimated. Novices may interpret the phrase as a mathematical scoring formula when the intended approach may be qualitative prioritization.
- **Suggested Fix:** Define information gain informally as how much an observation reduces uncertainty between competing explanations. Provide a simple example comparing metadata inspection, string extraction, and expensive brute-force extraction, with an explicit qualitative cost/yield ranking.

### 19. [HIGH] `boundary_gap` @ Syllabus — Container Anatomy: Data Hidden in File Structure
- **Claim / Passage:** "Tampered Headers: IHDR Dimensions and CRC Repair"
- **Critique:** The syllabus proposes CRC repair without distinguishing restoring a deliberately modified field from changing a file to make an invalid structure pass validation. Repairing a CRC can make a modified PNG chunk structurally consistent without establishing that the reconstructed file represents the original evidence.
- **Suggested Fix:** Require preservation of the original bytes, creation of a separately named working copy, and explicit documentation of every modification. Explain that recomputing a CRC validates consistency with the modified data; it does not authenticate the file or prove the modification was legitimate.

### 20. [HIGH] `boundary_gap` @ Syllabus — JPEG and the Lossy Domain
- **Claim / Passage:** "Coefficient-Domain Embedding Families and Their Signals"
- **Critique:** The syllabus does not indicate how it will distinguish coefficient-domain steganography from ordinary JPEG compression artifacts. A novice could incorrectly treat unusual DCT coefficient distributions as proof of hidden data.
- **Suggested Fix:** Include baseline JPEG coefficient quantization, the role of the discrete cosine transform, quantization tables, and statistical uncertainty. Emphasize that suspicious coefficient patterns are indicators requiring corroboration, not proof of steganography.

### 21. [MEDIUM] `misconception` @ Syllabus — JPEG and the Lossy Domain
- **Claim / Passage:** "Why Pixel LSB Does Not Survive JPEG"
- **Critique:** This wording is too absolute. JPEG recompression usually destroys or changes spatial-domain LSB modifications, but it does not guarantee that every embedded bit is destroyed. Some information may survive depending on the embedding method, compression settings, and image content.
- **Suggested Fix:** Change the heading to `Why Spatial-Domain LSB Is Usually Unreliable After JPEG Recompression`. Explain the distinction between spatial pixel LSB and frequency/coefficient-domain embedding.

### 22. [MEDIUM] `boundary_gap` @ Syllabus — Audio Carriers: Structure, Spectrogram, Samples, Signals
- **Claim / Passage:** "Sample-LSB, Channel Difference, and Playback Transforms"
- **Critique:** The syllabus does not explicitly identify the conditions under which sample-level LSB extraction is valid. WAV files can contain different sample widths, channel counts, sample rates, signedness conventions, and endianness. Assuming 16-bit little-endian PCM would produce incorrect extraction results on other encodings.
- **Suggested Fix:** Require inspection of RIFF chunks, audio format code, channel count, sample rate, bit depth, block alignment, and data size before sample extraction. Include examples of PCM versus floating-point WAV and compressed audio.

### 23. [MEDIUM] `boundary_gap` @ Syllabus — Documents: PDF, OOXML, and Text-Level Hiding
- **Claim / Passage:** "PDF Object Model and Incremental Updates"
- **Critique:** The syllabus does not explicitly cover the difference between logical document content and physical byte layout. PDF object streams, cross-reference tables and streams, compressed objects, incremental revisions, and encrypted objects can make naive string searches misleading.
- **Suggested Fix:** Add an introductory PDF object-model exercise that distinguishes objects, references, streams, cross-reference structures, and revisions. Explain that a text extraction result does not necessarily expose all document content or prior revisions.

### 24. [MEDIUM] `prerequisite_leap` @ Syllabus — Documents: PDF, OOXML, and Text-Level Hiding
- **Claim / Passage:** "OOXML Documents as ZIP of Parts"
- **Critique:** The description introduces OOXML as a ZIP archive without defining the distinction between the ZIP container and the XML document model. A novice may assume every OOXML file contains only straightforward readable XML or that extracting the ZIP reveals every meaningful document property.
- **Suggested Fix:** Explain ZIP entries, relationships, content types, XML namespaces, and the distinction between document parts and their relationships. Include an exercise identifying hidden content in comments, tracked changes, embedded objects, and document metadata.

### 25. [MEDIUM] `boundary_gap` @ Syllabus — Documents: PDF, OOXML, and Text-Level Hiding
- **Claim / Passage:** "Whitespace and Zero-Width Unicode Channels"
- **Critique:** The syllabus does not specify Unicode normalization, encoding, bidirectional control characters, or the distinction between invisible Unicode characters and ordinary whitespace. Extraction through text editors or copy-and-paste operations may normalize, strip, or alter the characters.
- **Suggested Fix:** Introduce UTF-8 byte representation, Unicode code points, normalization forms, zero-width characters, and bidirectional controls. Require byte-preserving inspection and comparison of original text against normalized or rendered versions.

### 26. [HIGH] `boundary_gap` @ Syllabus — Integrated Sweep: Dispatch, Recursion, and Unaided Production
- **Claim / Passage:** "Timed Unassisted Sweep on Retired Material"
- **Critique:** The curriculum does not specify how success is measured or distinguish successful flag discovery from a defensible forensic conclusion. Timed performance alone may reward guessing, overclaiming, or treating false positives as findings.
- **Suggested Fix:** Define a scoring rubric covering correct format identification, evidence preservation, reproducible commands, validated extraction, false-positive rejection, hypothesis tracking, and an explicit inconclusive outcome when evidence is insufficient.

### 27. [HIGH] `boundary_gap` @ Curriculum Completeness — Syllabus and Unit Coverage
- **Claim / Passage:** "The Fixed Sweep: Ordering by Information Gain per Second" through "Integrated Sweep: Dispatch, Recursion, and Unaided Production"
- **Critique:** Only the evidence-safe lab and a partial binary-header unit are provided as complete instructional content. The remaining syllabus sections contain headings without their lessons, worked examples, code, exercises, or answer keys. Therefore, their technical correctness, novice calibration, and boundary-condition coverage cannot be verified.
- **Suggested Fix:** Supply the complete lesson content for every listed unit before approving the curriculum. Prioritize the fixed sweep, PNG/JPEG structure, LSB extraction, statistical detection, audio sample interpretation, and PDF/OOXML analysis because these are central skills that depend on the missing prerequisite units.
