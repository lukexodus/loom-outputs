## Bitwise Operators, Masks, and Shifts

### Advance Organizer

**Goal.** By the end you can compute any AND, OR, XOR, NOT, or shift on a hex value by hand. You can also pick the mask or shift that extracts, sets, clears, or toggles a named group of bits.

**What you already own.**

- Hex digits are 4-bit groups.
- A fixed width such as 8, 16, 32, or 64 bits keeps results mod $2^n$.
- Two's complement gives the most significant bit (MSB) the weight $-2^{n-1}$.

**New vocabulary, introduced as needed.**

- An *operator* is a rule that turns inputs into one result.
- A *bitwise* operator works on each bit position separately.
- A *mask* is a constant bit pattern chosen so that a bitwise operator affects only the bits you care about.
- A *field* is a group of adjacent bits that together mean something.
- *Bit position* counts from the right, starting at 0, so position $p$ has weight $2^p$. The rightmost bit is the least significant bit (LSB).

**When this applies.** Whenever a number is really several small values packed together. Binary-file formats, protocol headers, permission flags, and later the CPU's own flag bits all work this way.

**Scope note.** The tables and results here hold on every platform and at every width. Only the width changes the answer, and that is why every example names its width. Named instructions and registers come in later units, so this unit uses only the symbols `&`, `|`, `^`, `~`, `<<`, `>>`.

> [!question] Entry Prediction  
> Take 8-bit patterns throughout.
>
> 1. A learner reads `0x0C & 0x03` as "is 12 true AND is 3 true?" and expects a non-zero result because both numbers are non-zero. What do you predict the real result is?
> 2. Another learner says "shifting right always pushes zeros in at the left." Take the 8-bit pattern `0xF0`, which as a signed number is −16, and shift it right by 2 with zeros pushed in. Does the result equal −16 divided by 4?
>
> > [!check]- Answer & Why
> >
> > 1. `0x0C` is `0000 1100` and `0x03` is `0000 0011`. Position by position, no column has a 1 in both numbers, so the result is `0x00`. `&` never asks about the whole number. It asks 8 separate questions, one per column. Misconception #1 comes from treating each number as a single true/false value.
> > 2. Zeros in gives `0011 1100` = `0x3C` = +60, not −4. The sign was destroyed because a zero replaced the sign bit. Fixing this requires a second kind of right shift, covered below. Misconception #2 comes from only ever shifting positive values.

---

### Conceptual Why + Worked Example

#### Step 1: the four truth tables

Each operator looks at one column at a time. Columns never interact. That is why hex works so well: one hex digit is exactly four columns.

| a | b | a & b (AND) | a | b (OR) | a ^ b (XOR) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

NOT (`~`) takes one input and flips it: `~0 = 1` and `~1 = 0`.

Read each column as a rule about the *other* operand:

- **AND** with 0 forces 0. AND with 1 passes the bit through.
- **OR** with 1 forces 1. OR with 0 passes the bit through.
- **XOR** with 1 flips the bit. XOR with 0 passes it through.

Those three sentences explain every mask idiom below.

#### Step 2: see the field

Our running value is the 8-bit `0xB6`. The field of interest is bits 5 down to 2, which is 4 bits wide.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 185" role="img" aria-label="(svg_diagram) Bit positions of 0xB6 with mask 0x3C highlighting bits 5 to 2">  
<title>(svg_diagram) 0xB6 and mask 0x3C: the highlighted columns are bits 5..2</title>  
<rect x="0" y="0" width="440" height="185" fill="`#ffffff`" />  
<g font-family="monospace" font-size="15" fill="`#111111`" text-anchor="middle">  
<text x="30" y="30" text-anchor="middle" font-size="12">bit #</text>  
<text x="82" y="30">7</text><text x="127" y="30">6</text><text x="172" y="30">5</text><text x="217" y="30">4</text><text x="262" y="30">3</text><text x="307" y="30">2</text><text x="352" y="30">1</text><text x="397" y="30">0</text>  
<text x="30" y="72" font-size="12">0xB6</text>  
<text x="30" y="122" font-size="12">0x3C</text>  
</g>  
<g stroke="`#111111`" stroke-width="1.5">  
<rect x="60" y="50" width="45" height="34" fill="`#ffffff`" /><rect x="105" y="50" width="45" height="34" fill="`#ffffff`" />  
<rect x="150" y="50" width="45" height="34" fill="`#bfe0ff`" /><rect x="195" y="50" width="45" height="34" fill="`#bfe0ff`" /><rect x="240" y="50" width="45" height="34" fill="`#bfe0ff`" /><rect x="285" y="50" width="45" height="34" fill="`#bfe0ff`" />  
<rect x="330" y="50" width="45" height="34" fill="`#ffffff`" /><rect x="375" y="50" width="45" height="34" fill="`#ffffff`" />  
<rect x="60" y="100" width="45" height="34" fill="`#ffffff`" /><rect x="105" y="100" width="45" height="34" fill="`#ffffff`" />  
<rect x="150" y="100" width="45" height="34" fill="`#bfe0ff`" /><rect x="195" y="100" width="45" height="34" fill="`#bfe0ff`" /><rect x="240" y="100" width="45" height="34" fill="`#bfe0ff`" /><rect x="285" y="100" width="45" height="34" fill="`#bfe0ff`" />  
<rect x="330" y="100" width="45" height="34" fill="`#ffffff`" /><rect x="375" y="100" width="45" height="34" fill="`#ffffff`" />  
</g>  
<g font-family="monospace" font-size="17" fill="`#111111`" text-anchor="middle">  
<text x="82" y="73">1</text><text x="127" y="73">0</text><text x="172" y="73">1</text><text x="217" y="73">1</text><text x="262" y="73">0</text><text x="307" y="73">1</text><text x="352" y="73">1</text><text x="397" y="73">0</text>  
<text x="82" y="123">0</text><text x="127" y="123">0</text><text x="172" y="123">1</text><text x="217" y="123">1</text><text x="262" y="123">1</text><text x="307" y="123">1</text><text x="352" y="123">0</text><text x="397" y="123">0</text>  
</g>  
<line x1="150" y1="148" x2="330" y2="148" stroke="`#111111`" stroke-width="2" />  
<line x1="150" y1="142" x2="150" y2="148" stroke="`#111111`" stroke-width="2" />  
<line x1="330" y1="142" x2="330" y2="148" stroke="`#111111`" stroke-width="2" />  
<text x="240" y="168" font-family="monospace" font-size="12" fill="`#111111`" text-anchor="middle">field = bits 5..2 (width 4, low bit at position 2)</text>  
</svg>

The mask has 1s exactly over the field and 0s elsewhere. A general recipe for a field of width $w$ whose lowest bit is at position $p$:

$$
\text{mask} = \big((1 \ll w) - 1\big) \ll p
$$

Here $w=4,\ p=2$: $(1 \ll 4) - 1 = 15 = \texttt{0xF}$, and $\texttt{0xF} \ll 2 = \texttt{0x3C}$. ✓

#### Step 3: the four idioms on `0xB6` with mask `0x3C`

Each operation uses one truth-table rule from Step 1:

| Goal | Expression | Column rule used | Work (8-bit) | Result |
| --- | --- | --- | --- | --- |
| **Isolate** the field | `x & mask` | AND with 0 zeroes outside, AND with 1 keeps inside | `1011 0110 & 0011 1100 = 0011 0100` | `0x34` |
| **Set** the field to all 1s | `x | mask` | OR with 1 forces 1 | `1011 0110 | 0011 1100 = 1011 1110` | `0xBE` |
| **Clear** the field to all 0s | `x & ~mask` | `~mask` has 0s over the field, so AND forces 0 there | `~0x3C = 1100 0011`; `1011 0110 & 1100 0011 = 1000 0010` | `0x82` |
| **Toggle** the field | `x ^ mask` | XOR with 1 flips | `1011 0110 ^ 0011 1100 = 1000 1010` | `0x8A` |

**Reading the field's value.** The isolated result `0x34` still sits at positions 5..2, so it is worth $2^2 = 4$ times the field's true value. Shift right by $p = 2$ to bring the field to the bottom: `0011 0100` becomes `0000 1101` = `0x0D`.

Cross-check by reading bits 5, 4, 3, 2 of `1011 0110` directly. They are 1, 1, 0, 1 = `1101` = `0xD`. ✓

Notice `~` changed with width. At 8 bits `~0x3C = 0xC3`. At 32 bits it is `0xFFFFFFC3`, and at 64 bits `0xFFFFFFFFFFFFFFC3`. The same rule gives a different-looking constant at each width, so always say the width first.

```mermaid
flowchart TD
    A["What do I want to do to the field?"] --> B["Read its value"]
    A --> C["Force all bits to 1"]
    A --> D["Force all bits to 0"]
    A --> E["Flip all bits"]
    A --> F["Replace with a new value v"]
    B --> B1["x AND mask, then shift right by p"]
    C --> C1["x OR mask"]
    D --> D1["x AND (NOT mask)"]
    E --> E1["x XOR mask"]
    F --> F1["clear first: x AND (NOT mask), then OR in (v shifted left by p)"]
```

#### Step 4: shifts

A **shift** slides every bit a fixed number of places ($k$) along the width. Bits pushed past one end are discarded. Always keep $0 \le k < \text{width}$ in this unit.

**Left shift by $k$ (`<<`).** Zeros enter at the right. Every bit's weight is multiplied by $2^k$, so the value is multiplied by $2^k$, then kept mod $2^n$ (the wraparound you already know):

- `0x15 << 2` at 8 bits: `0001 0101` becomes `0101 0100` = `0x54`. And $21 \times 4 = 84 = \texttt{0x54}$. ✓
- `0x65 << 2`: `0110 0101` becomes `1001 0100` = `0x94` = 148. True product $101 \times 4 = 404$, and $404 \bmod 256 = 148$. ✓ The two discarded top bits were `01`, a 1 fell off, and that is unsigned wraparound.

**Right shift by $k$ has two flavours**, because the vacated left-hand bits must be filled with something:

| Flavour | Fills with | Meaning | Use when the pattern is |
| --- | --- | --- | --- |
| **Logical** ($\gg_L$) | 0s | $\lfloor x / 2^k \rfloor$, unsigned | unsigned, or just a bit field |
| **Arithmetic** ($\gg_A$) | copies of the old sign bit (MSB) | $\lfloor x / 2^k \rfloor$, signed | signed (two's complement) |

On `0xF0` at 8 bits (unsigned 240, signed −16), shifting by 2:

- $\gg_L$: `0011 1100` = `0x3C` = 60. And $240/4 = 60$. ✓
- $\gg_A$: `1111 1100` = `0xFC` = −4. And $-16/4 = -4$. ✓

Same bits in, different bits out, and the difference is only which reading (unsigned versus signed) you intend. This is the "one bit pattern, two readings" idea from two's complement, now applied to shifting.

---

### Faded Example

Now you do most of the work. Value: 8-bit `0xD9` = `1101 1001`. Field: bits 6..3 ($w=4$, $p=3$).

**Given.** `mask = ((1<<4)-1) << 3 = 0xF << 3 = 0x78` = `0111 1000`.

> [!question] Faded Step A: Isolate and read  
> Compute `0xD9 & 0x78`, then shift right by 3 to get the field's value. What is it?
>
> > [!check]- Answer & Why  
> > `1101 1001 & 0111 1000 = 0101 1000` = `0x58`. Then $\gg 3$ (logical, since this is a bit field, not a signed number) gives `0000 1011` = `0x0B`. Check by reading bits 6, 5, 4, 3 of `1101 1001`: they are 1, 0, 1, 1 = `1011`. ✓ AND with the mask zeroed bits 7, 2, 1, 0 and kept the field, and the shift removed the $2^3$ weighting.

> [!question] Faded Step B: Clear the field  
> Compute `~0x78` at 8 bits, then `0xD9 & ~0x78`.
>
> > [!check]- Answer & Why  
> > `~0x78 = 1000 0111` = `0x87` (flip all 8 bits). `1101 1001 & 1000 0111 = 1000 0001` = `0x81`. The 0s of `~mask` sit over the field and force it to zero. The 1s elsewhere leave bits 7, 2, 1, 0 untouched.

> [!question] Faded Step C: Store a new value  
> Put the value `0x2` into the field, starting from your answer to Step B. Show the shifted value and the final byte.
>
> > [!check]- Answer & Why  
> > Shift the new value up to the field's position: `0x2 << 3 = 0010 << 3 = 0001 0000` = `0x10`. Then OR it into the cleared byte: `1000 0001 | 0001 0000 = 1001 0001` = `0x91`. Clear first, then OR, because ORing alone cannot remove old 1s. Verify: bits 6..3 of `1001 0001` are 0, 0, 1, 0 = `0010`. ✓

**Try it in the terminal.** Predict each result by hand first, then compare. Bash's `$(( ))` evaluates these operators at 64-bit width, so `& 0xFF` is added below to imitate an 8-bit result:

```bash
printf '0x%02X\n' $(( (0xD9 & 0x78) >> 3 ))
printf '0x%02X\n' $(( 0xD9 & ~0x78 & 0xFF ))
printf '0x%02X\n' $(( (0xD9 & ~0x78 & 0xFF) | (0x2 << 3) ))
```

Your hand answers were `0x0B`, `0x81`, and `0x91`.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Mask written for the wrong width | `~0x3C` is `0xC3` at 8 bits but `0xFFFFFFC3` at 32 bits. Mixing widths silently changes which high bits are cleared. | State the width first, then write the mask. |
| Logical shift on a negative signed value | `0xF0` ($-16$) becomes $+60$, a sign flip. | Use $\gg_A$ whenever the pattern is a signed number. |
| Arithmetic shift on a bit field or unsigned value | A field with its top bit set drags 1s into the field when the shift is arithmetic, producing garbage. | Use $\gg_L$ for fields and unsigned values. |
| Rounding of negatives | $\gg_A$ rounds toward $-\infty$: $-3 \gg_A 1$ is $-2$, because `1111 1101` becomes `1111 1110`. Chopping the fraction of $-1.5$ would give $-1$. | Remember $\lfloor\ \rfloor$, not "drop the fraction". |
| Left shift overflow | `0x40 << 1` at 8 bits is `0x80`. Unsigned 128 is fine, but as signed it is $-128$ because the true result 128 is out of signed range. Dropping a 1 off the top is the unsigned wrap seen earlier. | Check dropped bits (unsigned) or a sign change (signed). |
| Shift count $\ge$ width | The result is a hardware-specific matter handled in a later unit. | Keep $0 \le k < \text{width}$ for now. |
| Forgetting to clear before inserting | `x | (v << p)` leaves old 1s in the field. | Clear with `& ~mask`, then OR. |
| Operator precedence in tools | In many tools `==` binds tighter than `&`, so a test like `x & 4 == 4` doesn't mean what it looks like. | Parenthesise: `(x & 4) == 4`. |

**Spiral link to two's complement.** Since negate = invert, then add 1, we get $\sim x = -x - 1$. Check at 8 bits: $\sim\texttt{0x3C} = \texttt{0xC3}$, and $\texttt{0xC3}$ read as signed is $-61 = -60 - 1$. ✓ Left shift by 1 doubles signed values too, as long as no signed overflow occurs. For example `1111 1110` ($-2$) becomes `1111 1100` ($-4$).

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> All values are 16-bit. Let `x = 0xA5C3` = `1010 0101 1100 0011`. The field of interest is bits 11..8 (width 4, low position 8). With no help, compute each of the following.  
> (a) The mask for the field.  
> (b) The field's value (isolate, then shift).  
> (c) `x` with bits 1 and 2 forced to 1.  
> (d) `x` with only bit 11 flipped.  
> (e) `x` with the field replaced by `0xE`.  
> (f) `x >>L 4` and `x >>A 4`, where `x` is read as a signed 16-bit number.
>
> > [!check]- Answer & Why  
> > (a) $((1\ll4)-1)\ll8 = \texttt{0xF}\ll8 = \texttt{0x0F00}$.  
> > (b) `0xA5C3 & 0x0F00 = 0x0500`, and `>> 8` gives **`0x5`**. This matches the second hex digit from the left, because one hex digit is exactly one 4-bit group aligned to a multiple of 4.  
> > (c) OR with `0x0006` (bits 1 and 2): `C3 = 1100 0011` becomes `1100 0111 = C7`, so **`0xA5C7`**. OR with 1 forces 1.  
> > (d) XOR with `0x0800`: digit `5 = 0101` becomes `0101 ^ 1000 = 1101 = D`, so **`0xADC3`**. XOR with 1 flips.  
> > (e) Clear with `x & ~0x0F00 = x & 0xF0FF = 0xA0C3`. Then `0xE << 8 = 0x0E00`, and `0xA0C3 | 0x0E00 =`  **`0xAEC3`**.  
> > (f) $\gg_L$: `0001010 0101 1100` regrouped as `0000 1010 0101 1100` = **`0x0A5C`**. $\gg_A$: the sign bit is 1, so 1s fill: `1111 1010 0101 1100` = **`0xFA5C`**. Same shift count, different fill, and the difference is whether the pattern is read as unsigned or signed.

Verify in the terminal after you have committed to answers:

```bash
printf '0x%04X\n' $(( 0xA5C3 & 0x0F00 ))
printf '0x%04X\n' $(( 0xA5C3 | 0x0006 ))
printf '0x%04X\n' $(( 0xA5C3 ^ 0x0800 ))
printf '0x%04X\n' $(( (0xA5C3 & 0xF0FF) | (0xE << 8) ))
```

> [!question] Transfer Case: a different width  
> A 32-bit pattern is `0xFFFFFF80` (signed value $-128$).
>
> 1. Compute `>>L 4` and `>>A 4` at 32 bits.
> 2. Now suppose the same 32 bits are *widened to 64 bits* first, by **zero extension**. Compute `>>A 4` at 64 bits.
> 3. Repeat step 2 using **sign extension** for the widening.
>
> What does this show about the order of widening and shifting?
>
> > [!check]- Answer & Why
> >
> > 1. $\gg_L$: **`0x0FFFFFF8`**. $\gg_A$: **`0xFFFFFFF8`** = $-8$, and indeed $-128/16 = -8$. ✓
> > 2. Zero extension gives `0x00000000FFFFFF80`, whose top bit (bit 63) is 0, so the arithmetic shift fills with 0s: **`0x000000000FFFFFF8`**. This is the *logical* answer, which is no longer $-8$ because zero extension turned the value into $+4294967168$.
> > 3. Sign extension gives `0xFFFFFFFFFFFFFF80`. Now $\gg_A 4$ fills with 1s: **`0xFFFFFFFFFFFFFFF8`**, still $-8$.
> >
> > An arithmetic shift is only as signed as the pattern you feed it. If you widen with the wrong rule, the shift's sign behaviour is lost. Widening rule and width are part of the specification, exactly as in the earlier sign-versus-zero-extension work. The same bit-level rules apply at 32 and 64 bits, and only the width (and the filler digits `F` and `0`) changes.

---

### Retention Anchors

**Decision triggers**

- Want to *read* a field: `(x & mask) >> p` (logical).
- Want to *force 1s*: OR. *Force 0s*: AND with the inverted mask. *Flip*: XOR.
- Want to *replace* a field: clear with `& ~mask`, then OR the shifted new value.
- Right shift of a signed number: arithmetic. Right shift of a field or unsigned number: logical.

**Invariants**

- Every bitwise operator works column by column. No column affects another.
- `x ^ mask ^ mask = x`, and `~~x = x`.
- Left shift by $k$ multiplies by $2^k$ mod $2^n$. Right shift by $k$ floors the division by $2^k$, per the unsigned or signed reading.
- Mask for width $w$ at position $p$: $((1\ll w)-1)\ll p$.
- $\sim x = -x - 1$ in two's complement, at the width in use.

**Common error traps**

- Treating `&` and `|` as whole-number true/false tests. Check by writing both numbers in binary.
- Assuming right shift always inserts zeros.
- Forgetting the width when writing `~mask`.
- Inserting a field without clearing it first.
- Shifting before masking, then reading bits from the wrong positions.

**Bridge to the next unit.** So far every value has been a lone pattern with a stated width. Next, ch00.it06 asks how a pattern wider than 8 bits is laid out as bytes in storage, and the answer will depend on this unit's byte-sized masks and shifts.
