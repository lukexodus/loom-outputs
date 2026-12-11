## The XMM Register File, Lane Views, and Float Bit Patterns

### Advance Organizer

**Where this fits.** Chapters 0–6 used the general-purpose registers (GPRs: `EAX`, `RAX`, and so on), which hold integers and addresses. Chapter 7 opens a second, separate register bank, the **XMM registers**, which hold floating-point numbers (numbers with a fractional part, like 0.5) and several small values packed side by side.

**The problem this unit solves.** Before any XMM instruction makes sense, you need two skills:

1. Draw an XMM register in several ways (as bytes, dwords, or floats) and know which piece is "first".
2. Turn a simple float like `1.0` into its hex bit pattern and back.

This unit contains no arithmetic and no data-movement instructions; those start next unit. Here you *build* register contents with GDB and *read* them back.

**Quick refreshers.**

- *(ch00.it06)* Memory is a numbered array of bytes, and little-endian layout puts the least-significant byte at the lowest address.
- *(ch01.it02)* GPRs such as `EAX` and `RAX` are overlapping windows onto one storage location.

**Spiral links.** Binary and hexadecimal notation (ch00.it01) is the tool for reading bit patterns throughout.

---

### Entry Prediction

> [!question] Entry Prediction  
> Commit to answers before reading on.  
> (a) The integer `1` as a 32-bit value is `0x00000001`. Predict the 32-bit pattern, in hex, of the floating-point number `1.0`. Is it the same?  
> (b) A 128-bit register is copied into 16 bytes of memory. Which end of the register (its leftmost hex digits or its rightmost hex digits) lands at the **lowest** address?

> [!check]- Answer & Why  
> (a) It is **not** the same. Float `1.0` is `0x3F800000`. A float stores a *recipe* (sign, exponent, fraction), not a binary count.  
> (b) The **rightmost** (least-significant) end lands at the lowest address. This is little-endian again: the register behaves like a 128-bit little-endian integer, and "lane 0" is the low end. Both points are developed below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: four floats sitting in memory

Assemble this file and look at the bytes the assembler produced. `dd` reserves 4 bytes per value and `dq` reserves 8. NASM converts a literal like `1.0` into IEEE-754 bits for you.

```nasm
; lanes.asm  (x86-64 build; the x86-32 build is given further down)
section .data
f_one:   dd 1.0
f_half:  dd 0.5
f_neg2:  dd -2.0
f_zero:  dd 0.0
d_one:   dq 1.0
d_half:  dq 0.5
d_neg2:  dq -2.0
d_zero:  dq 0.0

section .text
global _start
_start:
    nop
    mov eax, 60        ; exit
    xor edi, edi       ; status 0
    syscall
```

```bash
nasm -f elf64 lanes.asm -o lanes.o
ld lanes.o -o lanes
objdump -s -j .data lanes
```

**Hand prediction of the bytes** (low address first; compare against your `objdump` output and trust the tool if they differ):

| Label | Value | Bytes at increasing addresses |
| --- | --- | --- |
| `f_one` | 1.0 (float) | `00 00 80 3f` |
| `f_half` | 0.5 (float) | `00 00 00 3f` |
| `f_neg2` | -2.0 (float) | `00 00 00 c0` |
| `f_zero` | 0.0 (float) | `00 00 00 00` |
| `d_one` | 1.0 (double) | `00 00 00 00 00 00 f0 3f` |
| `d_half` | 0.5 (double) | `00 00 00 00 00 00 e0 3f` |
| `d_neg2` | -2.0 (double) | `00 00 00 00 00 00 00 c0` |
| `d_zero` | 0.0 (double) | `00 00 00 00 00 00 00 00` |

The first 16 bytes (the four `dd` values) are exactly the 16-byte image that an XMM register holds when its lanes are `[1.0, 0.5, -2.0, 0.0]`.

#### Representational: one register, several lane views

A **lane** is one equal-width slot inside a wide register. The register is always the same 128 bits; a *view* is just a choice of slot width. Lane 0 is the **lowest** slot.

```plaintext
 bit 127                                                           bit 0
+----------------+----------------+----------------+----------------+
| dword 3        | dword 2        | dword 1        | dword 0        |
| bits 127:96    | bits 95:64     | bits 63:32     | bits 31:0      |
| mem +12..+15   | mem +8..+11    | mem +4..+7     | mem +0..+3     |
+----------------+----------------+----------------+----------------+
+---------------------------------+---------------------------------+
| qword 1                         | qword 0                         |
| bits 127:64                     | bits 63:0                       |
+---------------------------------+---------------------------------+
```

| View | Lanes | Lane width | Lane $i$ occupies bits |
| --- | --- | --- | --- |
| bytes | 16 | 8 | $8i+7 : 8i$ |
| words | 8 | 16 | $16i+15 : 16i$ |
| dwords **or** 4 × float | 4 | 32 | $32i+31 : 32i$ |
| qwords **or** 2 × double | 2 | 64 | $64i+63 : 64i$ |

#### Abstract: the two invariants

1. **Lane rule.** Lane $i$ of width $w$ bits starts at bit $w \cdot i$ and, in a memory image, at byte offset $w \cdot i / 8$. Lane 0 is always the least-significant, lowest-address slot.
2. **Float rule.** A float is three bit fields:

| Format | Sign | Exponent (bias) | Fraction |
| --- | --- | --- | --- |
| binary32 (float) | 1 bit | 8 bits (127) | 23 bits |
| binary64 (double) | 1 bit | 11 bits (1023) | 52 bits |

For a normal number:

$$
(-1)^{s} \times \left(1 + \frac{f}{2^{23}}\right) \times 2^{\,e-127} \qquad \text{(binary32; use } 2^{52}\text{ and }1023\text{ for binary64)}
$$

Here $s$ is the sign bit, $e$ the exponent field read as an unsigned integer, and $f$ the fraction field read as an unsigned integer. The "bias" (127 or 1023) is a constant subtracted so the exponent can be negative.

---

### Worked Example: from `0.5` to hex, then into a register image

**Goal:** encode float `0.5`, then lay out `[1.0, 0.5, -2.0, 0.0]` as an XMM register.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Write the value as ±1.fraction × 2^k: $0.5 = +1.0 \times 2^{-1}$ | The format stores a leading `1.` implicitly, so only the fraction and power are stored. |
| 2 | Sign bit: positive, so $s = 0$ | Sign is its own bit (not two's complement). |
| 3 | Exponent field: $e = -1 + 127 = 126 = \texttt{0111\_1110}_2$ | The bias is added so the field is an unsigned number. |
| 4 | Fraction field: the `1.0` has nothing after the point, so 23 zero bits | Fraction holds only the part after `1.`. |
| 5 | Concatenate: `0 01111110 00000000000000000000000` | Field order is sign, exponent, fraction. |
| 6 | Regroup into nibbles from the left: `0011 1111 0000 0000 …` | Hex needs groups of 4 bits, and the grouping ignores field boundaries. |
| 7 | Read hex: `0x3F000000` | Matches the bytes `00 00 00 3f` in the table above. |

The same method gives `1.0` = `0x3F800000` (exponent 127 = `0111_1111`). It also gives double `1.0` = `0x3FF0000000000000` (exponent 1023 = `011_1111_1111`) and double `0.5` = `0x3FE0000000000000` (exponent 1022).

**Now the register image** for lanes `[1.0, 0.5, -2.0, 0.0]` (lane 0 first):

| View | Lane 0 | Lane 1 | Lane 2 | Lane 3 |
| --- | --- | --- | --- | --- |
| float | 1.0 | 0.5 | -2.0 | 0.0 |
| dword | `0x3F800000` | `0x3F000000` | `0xC0000000` | `0x00000000` |

| View | Lane 0 | Lane 1 |
| --- | --- | --- |
| qword | `0x3F0000003F800000` | `0x00000000C0000000` |

Each qword lane is formed by placing the higher dword in front of the lower one (dword 1 then dword 0).

- **Bytes b0…b15 (memory order):** `00 00 80 3F | 00 00 00 3F | 00 00 00 C0 | 00 00 00 00`
- **Words w0…w7:** `0000 3F80 0000 3F00 0000 C000 0000 0000`
- **As one 128-bit hex number** (lane 3 printed leftmost): `0x00000000_C0000000_3F000000_3F800000`

**Same bits, read as 2 doubles.** The pattern is unchanged but the meaning is not. Lane 0 becomes the double `0x3F0000003F800000`, a tiny positive number near $2^{-15}$. Lane 1 becomes `0x00000000C0000000`, a subnormal (an extremely small positive number, not zero). Neither resembles the floats you started with.

---

### Faded Examples

> [!question] Faded Example 1: encode `-2.0` (float)  
> Fill in the blanks. $-2.0 = -1 \times 1.0 \times 2^{\_\_}$. Sign bit = `__`. Exponent field = `__ + 127 = __` = `________` in binary. Fraction = 23 `__` bits. Hex = `0x________`.

> [!check]- Answer & Why  
> $-2.0 = -1 \times 1.0 \times 2^{1}$. Sign bit = `1`. Exponent field = $1 + 127 = 128$ = `1000_0000`. Fraction = 23 zeros. Bits: `1 10000000 000…0` regroup as `1100 0000 0000 …` = `0xC0000000`. The sign bit alone does the negation; there is no invert-and-add-one step, unlike two's complement.

> [!question] Faded Example 2: decode `0x40400000` (float)  
> Split it into sign, exponent, and fraction, then compute the value. Start from the binary `0100 0000 0100 0000 0000 0000 0000 0000`.

> [!check]- Answer & Why  
> Sign = `0`. Exponent bits (bits 30–23) = `1000_0000` = 128, so the power is $128 - 127 = 1$. Fraction bits (22–0) = `100 0000 …`, which is $0.5$, so the significand is $1.5$. Value = $1.5 \times 2^{1} = 3.0$. Decoding means reversing each step of the encoding.

---

### First-Principles Mechanism & Misconceptions

#### Why lane 0 is the *low* end

Memory is byte-addressed and little-endian (ch00.it06). When an XMM register is written to memory, its least-significant byte goes to the lowest address, and each lane keeps its own bytes together. Numbering lanes from the low end makes "lane $i$" and "memory slot $i$" the same thing. The register therefore behaves like one 128-bit little-endian integer. Writing it as a hex number puts the *highest* lane on the left, which is how debuggers print it.

#### Views are windows, not separate registers

Like `AL`, `AX`, and `EAX`, lane views overlap on one storage location. Writing `v4_int32[0]` also changes bytes b0–b3, word lanes w0–w1, and the low half of qword lane 0. The difference is that GPR aliases are different register *names*, while XMM lane views are just different ways of slicing the one name `xmm0`.

#### Misconception 1: "A float's bits are its integer value in binary"

> [!question] Predict  
> A program stores integer `3` in a dword lane and float `3.0` in another. Do the two dwords hold the same bits?

> [!check]- Refute & Repair  
> **Refute:** Integer `3` is `0x00000003`; float `3.0` is `0x40400000` (you decoded this above). Read as an integer, `0x40400000` is $1077936128$, not 3. The two readings are unrelated numbers.  
> **Repair:** An integer pattern is a *place-value sum*; a float pattern is a *recipe* with three fields. The same 32 bits give different numbers under different readings, just as one pattern gives different values when read as signed or unsigned.

#### Misconception 2: "Lane 0 is the most significant part of the register"

> [!question] Predict  
> In GDB, `p/x $xmm0.uint128` prints the register as one hex number. Which lane do you expect to see on the far **left**?

> [!check]- Refute & Repair  
> **Refute:** Lane 3 (dword view) or qword lane 1 is on the left, and lane 0 is on the **right**. Lane 0 is the low-order, lowest-address piece.  
> **Repair:** Printed numbers put high-order digits on the left, but memory diagrams usually put low addresses on the left. These reading directions disagree, so always ask "number view or memory view?" before reading lane order from a dump.

#### Boundary conditions

- The exponent field all zeros is reserved for zero and for very small "subnormal" numbers. All ones is reserved for infinity and NaN ("not a number"). Normal numbers use everything in between. This unit uses only normal values and `0.0`.
- `0.0` is all-zero bits. `-0.0` is `0x80000000`, which as an *integer* would be the most negative value, a reminder that the reading decides the meaning.

---

### Contrasting Cases

| Case | Pattern in the dword lane (lane 0) | Reading |
| --- | --- | --- |
| **A.** Integer `1` | `0x00000001` | The count 1 |
| **B.** Float `1.0` | `0x3F800000` | $+1.0 \times 2^{0}$ |
| **C.** Double `1.0`, viewed as two dword lanes | lane 0 = `0x00000000`, lane 1 = `0x3FF00000` | Low half is all zeros, and the interesting bits are in the **higher** dword lane |
| **Non-example** | Putting integer `1` in a lane and calling the register "float `1.0`" | Wrong: nothing converts a pattern's meaning. The reading is chosen by the instruction that uses it (next units) or by your view. |

**One pattern, three readings.** Take `0x3FF00000`: as an integer it is $1072693248$; as a float it is $1.875$ (exponent 127, fraction `111…` = 0.875); and as the high dword of a double it is part of `1.0`.

#### x86-32 vs x86-64, AT&T, and Windows

| Topic | x86-32 | x86-64 |
| --- | --- | --- |
| XMM registers | `XMM0`–`XMM7` | `XMM0`–`XMM15` |
| Lane layouts | identical | identical |
| Register width | 128 bits | 128 bits |
| Assemble / link | `nasm -f elf32`; `ld -m elf_i386` | `nasm -f elf64`; `ld` |
| Exit sequence | `mov eax,1` / `xor ebx,ebx` / `int 0x80` | `mov eax,60` / `xor edi,edi` / `syscall` |

- **x86-32 caveat.** `XMM8`–`XMM15` do not exist in 32-bit mode. [Inference] A 32-bit `nasm -f elf32` build will therefore reject any operand naming them, and a 32-bit process in GDB will not show `$xmm8`.
- **AT&T (GAS) lens.** The registers are spelled `%xmm0`. Lane views and bit patterns do not change. Only the data directives differ: NASM `dd 1.0` / `dq 1.0` correspond to GAS `.float 1.0` / `.double 1.0`.
- **Windows x64 contrast.** The XMM register file and lane layout are identical. Where Windows differs (which XMM registers a function must preserve) is an ABI matter covered in a later unit; nothing in this unit depends on it.

---

### Hands-On: Predict, Run, Compare

Build `lanes` as above. Then fill lanes with GDB, since this unit has no instruction for it. Rebuild the x86-32 version with `nasm -f elf32 lanes32.asm -o lanes32.o && ld -m elf_i386 lanes32.o -o lanes32`, changing only the exit sequence.

```bash
gdb -q ./lanes
```

```text
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) set var $xmm0.v4_int32[0] = 0x3f800000
(gdb) set var $xmm0.v4_int32[1] = 0x3f000000
(gdb) set var $xmm0.v4_int32[2] = 0xc0000000
(gdb) set var $xmm0.v4_int32[3] = 0
(gdb) p $xmm0
(gdb) p $xmm0.v4_float
(gdb) p/x $xmm0.v16_int8
(gdb) p/x $xmm0.v2_int64
(gdb) p/x $xmm0.uint128
(gdb) x/4xw &f_one
(gdb) x/4fw &f_one
(gdb) x/2fg &d_one
```

**Predict first:**

- What `v4_float` should show: `[1, 0.5, -2, 0]`.
- Which byte positions of `v16_int8` hold `0x80`, `0x3f`, and `0xc0`: indices 2, 3, 7, 11 (`0x3f` at 3 and 7, `0xc0` at 11, `0x80` at 2).
- That the `uint128` ends in `…3f800000` on the right.

Member names such as `v4_float`, `v2_double`, `v16_int8`, `v8_int16`, `v4_int32`, `v2_int64`, and `uint128` are what GDB's `$xmm0` union normally exposes. [Inference] Assigning to a member works as shown in current GDB; if your build rejects it, run `p $xmm0` to list the member names available. For raw bits, use the integer members, since formatting a float member with `/x` may convert its *value* rather than show its bits [Unverified].

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the lane rule: for lane width $w$ and lane index $i$, where do the bits sit, and which lane is the low end? How many lanes does each view of one XMM register have?

> [!check]- Answer & Why  
> Lane $i$ covers bits $w i + (w-1)$ down to $w i$, at byte offset $w i / 8$ in a memory image. Lane 0 is the least-significant, lowest-address lane. The views have 16 bytes, 8 words, 4 dwords (or floats), and 2 qwords (or doubles). Every view covers the same 128 bits, so only the slicing changes.

> [!question] 2. Discrimination  
> Memory holds the 8 bytes `00 00 00 00 00 00 f0 3f` (lowest address first). Give (a) the double value, (b) the two dword lanes, (c) the float meaning of dword lane 1.

> [!check]- Answer & Why  
> (a) Little-endian reversal gives `0x3FF0000000000000`, which is the double `1.0` (exponent $1023$, fraction 0).  
> (b) Lane 0 = `0x00000000`, lane 1 = `0x3FF00000`. The high dword sits in the higher lane.  
> (c) `0x3FF00000` as a float has exponent 127 and fraction `111…` = 0.875, so the value is $1.875$. The same bits have three different meanings depending on the view.

> [!question] 3. Novel transfer  
> You want an XMM register to hold floats `[2.0, 4.0, -1.0, 0.25]` (lane 0 first). Derive the dword-lane hex values. Then give the 128-bit hex number (lane 3 leftmost), the two qword lanes, and the 16 bytes in memory order. Finally, write the GDB command that sets lane 0.

> [!check]- Answer & Why  
> Encoding: $2.0 = 2^1$ gives exponent 128, so `0x40000000`. $4.0 = 2^2$ gives exponent 129, so `0x40800000`. $-1.0$ is exponent 127 with the sign bit set, so `0xBF800000`. $0.25 = 2^{-2}$ gives exponent 125, so `0x3E800000`.  
> Dword lanes (0..3): `0x40000000`, `0x40800000`, `0xBF800000`, `0x3E800000`.  
> 128-bit number: `0x3E800000_BF800000_40800000_40000000`.  
> Qword lanes: q0 = `0x4080000040000000`, q1 = `0x3E800000BF800000`.  
> Bytes b0–b15: `00 00 00 40 | 00 00 80 40 | 00 00 80 BF | 00 00 80 3E`.  
> GDB: `set var $xmm0.v4_int32[0] = 0x40000000`.

> [!question] 4. Spiral link (ch00.it06 and ch00.it01)  
> `dd 0x3F800000` assembles to the bytes `00 00 80 3f`. Using little-endian layout, explain why. Then decode double `0xBFE0000000000000`.

> [!check]- Answer & Why  
> Little-endian stores the least-significant byte first, so the dword's bytes appear in reverse of how the hex is written: `00 00 80 3f`. This is the same reason lane 0 is at the lowest address.  
> For `0xBFE0000000000000`: sign = 1, exponent field = `0x3FE` = 1022 so the power is $1022 - 1023 = -1$, fraction = 0. The value is $-1 \times 2^{-1} = -0.5$.

---

### Retention Anchors

- **Registers:** XMM0–XMM7 in x86-32; XMM0–XMM15 in x86-64. Each is 128 bits, a separate bank from the GPRs.
- **Lane views:** 16 bytes, 8 words, 4 dwords or floats, 2 qwords or doubles. One register, one set of bits, many slicings.
- **Lane order:** lane 0 is the lowest bits and the lowest memory address. A hex dump of the whole register prints lane 0 on the **right**.
- **Float fields:** binary32 is 1 + 8 (bias 127) + 23. binary64 is 1 + 11 (bias 1023) + 52. Negation flips only the sign bit.
- **Anchor values:** float 1.0 = `3F800000`, 0.5 = `3F000000`, -2.0 = `C0000000`, 0 = `00000000`. Double 1.0 = `3FF0…`, 0.5 = `3FE0…`, -2.0 = `C000…`.
- **Causal edges:** little-endian memory implies lane 0 sits at the lowest address, which implies the low end is the right end of a printed number. One bit pattern gives different numbers under different readings.
- **Refuted:** "a float's bits are its integer value in binary" (3 is `0x00000003`, 3.0 is `0x40400000`) and "lane 0 is the most significant part" (it is the least significant).
- **Next:** ch07.it02 covers SSE2 data movement, which is how real programs get these patterns into XMM registers.
