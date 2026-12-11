## Chapter 0 Synthesis: Pre-training: Bits, Hex, Two's Complement & Byte Order

This chapter rests on one idea: **a stored value is a fixed number of bits, and you decide how to read them.** Everything else in the chapter is a reading rule applied to that pattern:

- **Hex** is a compact way to spell it.
- **Width** decides how much of it survives.
- **Unsigned and signed** are two ways to read the same bits.
- **Carry and overflow** check whether each reading is still correct.
- **Masks and shifts** reach into the pattern.
- **Endianness** decides which byte goes at which address.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Bit: 0 or 1<br/>place value v = Σ d·2^i"] --> B["Nibble = 4 bits<br/>16 = 2^4"]
    B --> C["Hex digit = 1 nibble<br/>2 hex digits = 1 byte"]
    C --> C2["Literal spellings<br/>0x1F · 1Fh · 0b1011 · $ in AT&T<br/>leading 0 = octal in C/GDB, not NASM"]
    A --> D["Fixed width n<br/>byte/word/dword/qword = 8/16/32/64"]
    D --> E["Wraparound<br/>stored = exact mod 2^n<br/>keep last n/4 hex digits"]
    D --> F["Unsigned reading<br/>0 … 2^n − 1"]
    D --> G["Signed reading: two's complement<br/>MSB weight = −2^(n−1)"]
    E --> G
    G --> H["Negate = flip all bits + 1<br/>0x80…0 negates to itself"]
    F --> I["CARRY / BORROW<br/>left the unsigned range"]
    G --> J["OVERFLOW<br/>left the signed range"]
    E --> I
    E --> J
    D --> K["Widening"]
    F --> K1["Zero extension<br/>fill with 0"]
    G --> K2["Sign extension<br/>copy the MSB"]
    K --> K1
    K --> K2
    D --> L["Bitwise ops: column by column<br/>AND clears · OR sets · XOR flips"]
    L --> M["Masks: ((1<<w)−1)<<p<br/>read · set · clear · replace field"]
    F --> N1["Logical right shift<br/>insert 0s"]
    G --> N2["Arithmetic right shift<br/>insert copies of MSB"]
    L --> N1
    L --> N2
    C --> O["Byte-addressed memory<br/>one address = one byte"]
    D --> O
    O --> P["Little-endian (x86)<br/>offset i has weight 256^i<br/>low byte at low address"]
    M --> Q["Reassemble or split values<br/>b0 | b1<<8 | b2<<16 …"]
    P --> Q
    Q --> K2
```

**How to read the map.** Width (`D`) is the hub. Without a width there is no wraparound, no signed reading, and no carry or overflow verdict. Memory layout (`P`) feeds back into the arithmetic: once you pull bytes out of memory, you rebuild the value with shifts and OR, and then you must choose an extension.

### Side-by-Side Discrimination Table

| Confusable pair | Use / choose **A** when… | Use / choose **B** when… | Failure mode if swapped | Quick tell |
| --- | --- | --- | --- | --- |
| **Hex `0x10`** vs **decimal `10`** vs **leading-zero `010`** | A: the prefix or suffix (`0x`, `h`) says base 16 | B: a bare number means decimal in NASM, so `010` = 10 there | Reading GDB, bash, or C `010` as ten (it is octal 8 there) | Look at the prefix/suffix and the **tool** before reading the digits |
| **Unsigned** vs **signed** reading | A: addresses, sizes, counts, raw bytes, bitfields | B: data the program treats as possibly negative (offsets, deltas, samples) | Treating `0xFFFFFFF0` as 4,294,967,280 when it means −16, or the reverse | Same bits either way. If MSB = 1, signed = unsigned − 2ⁿ |
| **Carry/borrow** vs **overflow** | A: checks the unsigned result | B: checks the signed result | Calling a correct signed result "wrong" because carry = 1 | Add: carry = bit n of the exact sum. Overflow = same-sign operands give an opposite-sign result |
| **Zero extension** vs **sign extension** | A: widening an unsigned value or a raw field | B: widening a signed value | `0xFF` (−1) zero-extended becomes +255 | Ask "was the narrow value signed?" before widening |
| **Logical** vs **arithmetic** right shift | A: unsigned numbers, extracting fields | B: dividing a signed number by 2ᵏ (rounds toward −∞) | Logical shift on a negative number turns it into a large positive | Look at the bits entering on the left: zeros or MSB copies? |
| **AND** vs **OR** vs **XOR** with a mask | AND: keep or clear bits (`& ~mask` clears) | OR: force 1s. XOR: toggle | OR-ing a new field in without clearing it first mixes old and new bits | Work it out column by column in binary, never as true/false |
| **Wraparound** vs **fault** vs **saturation** | Wrap: add, sub, mul, and shifts (silent) | Fault: only division. Saturate: special SIMD instructions only | Expecting a CPU error that never happens | Plain integer arithmetic never complains. Detecting a wrap is your job |
| **Little-endian** vs **big-endian** | A: x86 memory, register↔memory loads and stores | B: network protocols, many file formats | Reading `F0 FF FF FF` as 0xF0FFFFFF instead of 0xFFFFFFF0 | The lowest address holds the least significant byte on x86 |
| **Byte order** vs **bit/digit order** | A: endianness reorders whole bytes | B: bits and hex digits *inside* a byte never move | "Reversing" `0x12` into `0x21` | Swap 2-hex-digit pairs, never single digits |
| **Value width** vs **storage span** | A: an n-bit value occupies n/8 bytes | B: a NUL-terminated string of length L occupies L+1 bytes | Off-by-one on string buffers | Count the terminator |

### Interleaved Practice Set

> [!question] Problem 1 — Reading a memory dump three ways  
> A debugger shows these bytes starting at address `0x1000`:
>
> 
>
```plaintext
0x1000: F0 FF FF FF 20 00 00 00
```
>
> (a) Give the **dword** at `0x1000` in hex, as unsigned decimal, and as signed decimal.  
> (b) Give the **word** at `0x1000` as signed decimal. Then widen it to a dword by zero extension and by sign extension, and show both results.  
> (c) The program adds the dword at `0x1004` to the dword at `0x1000` and stores the sum back at `0x1000`. Give the four bytes now at `0x1000…0x1003` in memory order, along with the carry and overflow verdicts.

> [!check]- Answer & Why  
> **(a)** Little-endian: offset 0 is the least significant byte, so the dword is `FF FF FF F0` read from high to low = **`0xFFFFFFF0`**.
>
> - Unsigned: 2³² − 16 = **4,294,967,280**.
> - Signed: MSB = 1 (leading hex digit `F`), so signed = unsigned − 2³² = **−16**.
>
> **(b)** Same start address, fewer bytes, so you get the low part of the value: bytes `F0 FF` → **`0xFFF0`**. Signed (16-bit): 65,520 − 65,536 = **−16**.
>
> - Zero extension → `0x0000FFF0` = **65,520**. The value is wrong if the data was signed.
> - Sign extension → `0xFFFFFFF0` = **−16**. The value is preserved.
>
> **(c)** The dword at `0x1004` is `0x00000020` (+32).  
> `0xFFFFFFF0 + 0x00000020` = exact `0x1_00000010`. Keep the last 8 hex digits → stored **`0x00000010`**.
>
> - Bytes in memory order: **`10 00 00 00`**. The low byte goes at the low address.
> - **Carry = 1**: the exact sum needed a 33rd bit, so the unsigned reading 4,294,967,280 + 32 does not fit.
> - **Overflow = 0**: the operands have different signs (−16 and +32), and different-sign addition can never overflow. The signed result 16 is correct.
>
> *Why this matters:* carry = 1 alone does **not** mean the answer is wrong. It means the *unsigned* reading is wrong. Here the data is signed (−16 + 32), so the result is fine.

> [!question] Problem 2 — Editing a status byte  
> A device status byte holds `0xB6`. Bits 4–6 (3 bits wide) hold a "mode" field.  
> (a) Extract the mode field's value.  
> (b) Set the mode to 5 without disturbing any other bit, and give the new byte.  
> (c) Shift the original `0xB6` right by 1, first as a logical shift and then as an arithmetic shift. Give each result in hex and explain what each one means numerically.

> [!check]- Answer & Why  
> `0xB6` = `1011 0110`.
>
> **(a)** Mask = ((1≪3)−1)≪4 = `0b111` ≪ 4 = **`0x70`** (`0111 0000`).  
> `0xB6 & 0x70` = `0011 0000` = `0x30`. Shift right 4 (logical) → **3**.  
> Mask first, then shift. Shifting first would pull bit 7 into the field's position.
>
> **(b)** Clear, then insert:
>
> - `~0x70` *at byte width* = `0x8F`. Writing `~mask` without fixing the width is a classic trap.
> - `0xB6 & 0x8F` = `1000 0110` = `0x86`.
> - `5 ≪ 4` = `0x50`. Then `0x86 | 0x50` = `1101 0110` = **`0xD6`**.
>
> Check: `(0xD6 & 0x70) >> 4` = `0x50 >> 4` = 5 ✓. Bits outside 4–6 are unchanged (`1·…·0110`) ✓.
>
> **(c)**
>
> - **Logical:** insert a 0 → `0101 1011` = **`0x5B`** = 91. That is ⌊182 / 2⌋, the unsigned reading.
> - **Arithmetic:** insert a copy of the MSB (1) → `1101 1011` = **`0xDB`**. Signed: 219 − 256 = −37. Since `0xB6` as signed is 182 − 256 = −74, this is −74 / 2 ✓.
>
> *Why this matters:* the same shift amount on the same bits gives different bytes. The correct choice depends on whether the data is a field or unsigned value (logical) or a signed number (arithmetic).

> [!question] Problem 3 — The verdict depends on the width  
> (a) In 8 bits, compute `0x50 − 0xB0`. Give the stored result, the borrow verdict, and the overflow verdict.  
> (b) Both operands are now sign-extended to 16 bits and the subtraction is repeated. Give the new stored result and both verdicts.  
> (c) In one sentence, explain why the overflow verdict changed while the borrow verdict did not.

> [!check]- Answer & Why  
> **(a)** Unsigned: 80 − 176 = −96 → stored −96 + 256 = 160 = **`0xA0`**.
>
> - **Borrow = 1**, because 80 < 176 unsigned.
> - Signed reading: `0x50` = +80 and `0xB0` = 176 − 256 = −80, so the exact answer is +160, which exceeds the 8-bit maximum of 127.
> - Rule check: the operands have **different signs**, and the result `0xA0` has MSB 1 (negative), which is ≠ the sign of *a* (positive). So **Overflow = 1**.
> - Both flags are set, a valid combination.
>
> **(b)** Sign-extend: `0x0050` and `0xFFB0` (still +80 and −80).  
> `0x0050 − 0xFFB0` → unsigned 80 − 65,456 = −65,376 → +65,536 = 160 = **`0x00A0`**.
>
> - **Borrow = 1**, because 80 < 65,456 unsigned.
> - Signed: +80 − (−80) = +160, which fits in −32,768…32,767. The result's MSB is 0, matching *a*'s sign. So **Overflow = 0**.
>
> **(c)** +160 is outside the 8-bit signed range but inside the 16-bit signed range. The unsigned comparison "a < b" stays true at both widths because sign extension made *b* a large unsigned number again.
>
> *Trap avoided:* "Overflow" is never a property of the numbers alone. It is a property of **the numbers at width n**.

> [!question] Problem 4 — One NASM line, two tools, four readings  
> A NASM source file contains, at address `0x2000`:
>
> 
>
```nasm
db 0FFh, 010, 0b1010, 1Fh
```
>
> (a) List the four bytes in memory order, in hex.  
> (b) Read the dword at `0x2000`. Is it positive or negative as signed?  
> (c) A teammate types `p 010` in GDB and expects to see the second byte's value. What does GDB print, and why?  
> (d) Compute `~` of the byte at `0x2001` at byte width, and confirm it with the identity relating `~x` to `−x`.  
> (e) Negate the byte at `0x2000` (two's complement), and give the result in hex and signed decimal.

> [!check]- Answer & Why  
> **(a)**
>
> - `0FFh` = 255 = `FF`. The leading `0` is required for the `h` suffix; `FFh` would be read as a label.
> - `010` in **NASM** = decimal ten = `0A`.
> - `0b1010` = ten = `0A`.
> - `1Fh` = 31 = `1F`.
>
> Memory: **`FF 0A 0A 1F`**.
>
> **(b)** Little-endian: the highest address holds the most significant byte → **`0x1F0A0AFF`**. The leading hex digit `1` (0–7) means MSB = 0, so the value is **positive** (signed = unsigned = 520,751,871).
>
> **(c)** GDB prints **8**. In GDB, as in C and bash, a leading `0` means **octal**. NASM and GDB disagree about the same spelling, so the teammate should type `p 10` or `p 0xa`.
>
> **(d)** `0x0A` = `0000 1010` → flip all bits → `1111 0101` = **`0xF5`**. Signed: 245 − 256 = **−11**. Identity: ~x = −x − 1 = −10 − 1 = −11 ✓.
>
> **(e)** `0xFF` is −1 signed. Flip all bits → `0x00`, add 1 → **`0x01`** = **+1** ✓. Contrast this with `0x80`, which would negate to itself.

### Novel Transfer Challenge

> [!question] The click in the audio file  
> You are writing an x86 routine that reads **24-bit signed PCM audio**. A WAV file stores each sample in **3 bytes, little-endian**. Registers have no 24-bit size, so each sample must go into a 32-bit register before mixing.
>
> One sample's bytes in the file are:
>
> 
>
```plaintext
offset: +0 +1 +2
bytes:  00 80 FF
```
>
> A first draft of the loader does `x = b0 | (b1 << 8) | (b2 << 16)` and mixes `x` directly. Users report a loud click whenever the waveform goes negative.
>
> (a) What 24-bit pattern does this sample hold, and what is its signed value?  
> (b) What 32-bit value does the draft loader produce, and why does it cause a click?  
> (c) Fix the loader using only shifts, and show the bit-level result. Then give a second fix that uses XOR and subtraction.  
> (d) A teammate argues the file must be big-endian, because "`00 80 FF` reads naturally as `0x0080FF`." What value would that reading give, and why is it wrong here?  
> (e) After the fix, two copies of this sample are mixed with a 32-bit add. Give the stored result, carry, and overflow, and say which flag the mixer should check.

> [!check]- Answer & Why  
> **(a)** Little-endian: offset *i* has weight 256ⁱ, so the pattern is **`0xFF8000`** (24 bits = 6 hex digits, so it is nibble-aligned). The leading digit `F` means MSB (bit 23) = 1, so the value is negative. Signed = unsigned − 2²⁴ = 16,744,448 − 16,777,216 = **−32,768**.
>
> **(b)** OR-ing the bytes into place fills bits 24–31 with zeros. That is **zero extension**, whether or not anyone intended it. The result is `0x00FF8000` = **+16,744,448**, a huge positive value where a moderate negative one belongs. Every negative sample jumps to near full-scale positive, which is the click. This is the "padding `0xFF` with zeros turns −1 into +255" trap at a 24-bit width.
>
> **(c) Shift fix (sign-extend from bit 23):**
>
> - `x << 8` → `0xFF800000`. This moves the 24-bit sign bit into bit 31, the register's MSB.
> - **Arithmetic** `>> 8` → copies of the MSB (1s) fill from the left → **`0xFFFF8000`** = −32,768 as a 32-bit signed value ✓.
> - A **logical** `>> 8` would put back `0x00FF8000`, the same bug.
>
> **XOR fix:** `(x ^ 0x800000) − 0x800000`.
>
> - `0xFF8000 ^ 0x800000` = `0x7F8000`.
> - `0x7F8000 − 0x800000` = −`0x8000` → stored `0xFFFF8000` ✓.
> - Why it works: XOR flips bit 23's weight from −2²³ to +2²³. Subtracting 2²³ restores the correct offset, and wraparound produces the right upper bits for free.
>
> **(d)** `0x0080FF` = **33,023**, a positive value with a completely different magnitude. Endianness is a property of the **format specification**, not of how the bytes "look." WAV stores samples little-endian, and on x86 the lowest address holds the least significant byte. Note that the reading swaps whole bytes (`00`, `80`, `FF`), never single hex digits.
>
> **(e)** `0xFFFF8000 + 0xFFFF8000` = exact `0x1_FFFF0000` → stored **`0xFFFF0000`** = **−65,536**.
>
> - **Carry = 1**: the unsigned reading wrapped.
> - **Overflow = 0**: two negatives gave a negative, and −65,536 fits in 32-bit signed.
> - Samples are signed, so the mixer should check **overflow**, not carry.
> - There is a width subtlety: −65,536 is valid in 32 bits but **outside the 24-bit range** (−8,388,608…8,388,607 holds it, so 24-bit output is fine here). For 16-bit output, though, −65,536 is below −32,768. The verdict always depends on the width you store back to, and a real mixer clamps (saturates) at the output width because plain add only wraps.
>
> **Synthesis checklist used:** endian reassembly → place value → reading the MSB at a non-register width → zero vs sign extension → arithmetic vs logical shift → XOR as a weight flip → carry vs overflow at the destination width.
