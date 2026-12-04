# Epistemic Curriculum Audit: CTF 02 — Cryptography

> [!warning] Verdict: `WARN` (confidence: 0.99)
> Author: `claude` | Critic: `chatgpt` | Checked: `2026-12-04T11:07:27.228338+00:00`

## Executive Summary

The reviewed material is generally technically sound, carefully scaffolded, and appropriately calibrated for novice learners. However, it contains one incorrect explanation of XOR bit positions and an incomplete boundary condition in the hand-written hexadecimal decoder. The supplied curriculum ends partway through the Byte Loops unit, so the remaining chapters and their technical correctness cannot yet be independently audited.

## Findings

### 1. [MEDIUM] `technical_error` @ Byte Loops From a Blank File — Worked Example, Step 3
- **Claim / Passage:** In binary, `00011100` and `01101000` differ in the first, second, fourth and fifth bit positions that are set in one but not both, giving `01110100`.
- **Critique:** The resulting XOR value, `01110100` (0x74), is correct, but the explanation identifies the wrong bit positions. Numbering from left to right starting at 1, the differing positions are 2, 3, 4 and 6. The explanation therefore teaches an incorrect manual method despite arriving at the correct answer.
- **Suggested Fix:** Replace the explanation with: `00011100 XOR 01101000 = 01110100`. The differing positions, counted from left to right starting at 1, are 2, 3, 4 and 6. At each position, XOR produces 1 when the two bits differ and 0 when they match. Verify that 01110100 equals hexadecimal 0x74.

### 2. [MEDIUM] `boundary_gap` @ Byte Loops From a Blank File — hex_decode
- **Claim / Passage:** `DIGITS = "0123456789abcdef"` followed by `hi = DIGITS.index(h[i])` and `lo = DIGITS.index(h[i + 1])`.
- **Critique:** The decoder only accepts lowercase hexadecimal characters. Uppercase hexadecimal characters A–F are also valid hexadecimal input, but this implementation raises ValueError when encountering them. The unit establishes the function as a general hex decoder without documenting this restriction.
- **Suggested Fix:** Normalize the input using `h = h.lower()` before processing, or support both uppercase and lowercase digits. Add a test demonstrating that `hex_decode("1C") == bytes([28])` and that lowercase and uppercase representations produce identical results. Retain the existing even-length assertion and consider explicitly testing invalid characters.

### 3. [LOW] `prerequisite_leap` @ Byte Loops From a Blank File — Advance Organizer
- **Claim / Passage:** `CTF01 byte-level manipulation: a byte is a whole number from 0 to 255, and hex shows it as two characters.`
- **Critique:** The unit relies on prior knowledge of byte representation and XOR, but provides no explicit check that a novice actually understands the relationship between hexadecimal digits, binary bits, and byte values. The subsequent manual XOR trace assumes this understanding. The entry prediction tests Python types rather than the underlying number representation.
- **Suggested Fix:** Add a brief prerequisite diagnostic before the worked example: convert one hexadecimal byte such as 0x1c into decimal (28) and binary (00011100), then explain that each hexadecimal digit represents four bits. Include one short binary XOR exercise with its answer before introducing the byte-string loop.

### 4. [LOW] `boundary_gap` @ A Pinned Lab and the Predict-Then-Run Rule — Dockerfile and Reproducibility
- **Claim / Passage:** `Pinning the base image fixes the first, and recording dpkg-query output documents all three.`
- **Critique:** The wording risks conflating recording installed package versions with fully reproducible builds. A pinned Debian base-image digest does not pin the versions subsequently installed from Debian repositories. The same Dockerfile can therefore produce different installed packages when repository contents change.
- **Suggested Fix:** Clarify that the procedure provides a pinned base image and an installed-package record, not necessarily a fully reproducible build. For stronger reproducibility, use a Debian snapshot repository with a fixed timestamp or otherwise pin package versions. Explain that recording versions documents what was installed but does not guarantee that a future rebuild will install identical versions.
