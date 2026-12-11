## Two's Complement and Signed Interpretation

### Advance Organizer

**Where you are:** Chapter 0 builds the number sense you need before touching any processor. This is unit 3. Unit 1 gave you binary and hexadecimal notation, and unit 2 gave you fixed-width unsigned integers that wrap around modulo $2^n$ when they run past the top.

**The problem this unit solves:** Hardware stores only patterns of bits, and there is no minus sign in a byte. You still need a single, consistent rule for turning a pattern like `0xF6` into "-10" when a program means it that way. The rule must also keep the wraparound arithmetic you already know working unchanged.

**What you will own by the end:**

1. **Two's-complement encoding.** The top bit has weight $-2^{n-1}$, and you negate by flipping every bit and adding 1.
2. **One pattern, two readings.** The same bits have an unsigned value and a signed value, and the width decides both ranges.
3. **Widening.** You must choose between sign extension and zero extension, and the choice changes the answer.

> [!question] Entry Prediction  
> At width 8, you know $0\text{x}00 - 1$ wraps around to $0\text{x}FF$. Suppose a number system wants a pattern $X$ that behaves like $-1$, meaning $X + 1$ gives $0\text{x}00$ after wraparound. Predict $X$. Then predict the pattern for $-2$.

> [!check]- Answer & Why  
> $X = 0\text{x}FF$, and $-2$ is $0\text{x}FE$. Wraparound means results are kept modulo $256$ at 8 bits. "$X + 1 \equiv 0 \pmod{256}$" gives $X = 255 = 0\text{x}FF$. Likewise $0\text{x}FE + 2 \equiv 0$. You did not need a new mechanism for negatives. The wraparound ring you already have contains them, and the only choice is how to *label* its patterns.

### Concrete-to-Abstract Model

**Concrete case: a 4-bit ring.** Four bits give only 16 patterns, so every one fits in a table. Read the two right-hand columns as two different labelings of the same ring.

| Bits | Hex | Unsigned | Signed |
| --- | --- | --- | --- |
| 0000 | 0 | 0 | 0 |
| 0001 | 1 | 1 | 1 |
| 0010 | 2 | 2 | 2 |
| 0011 | 3 | 3 | 3 |
| 0100 | 4 | 4 | 4 |
| 0101 | 5 | 5 | 5 |
| 0110 | 6 | 6 | 6 |
| 0111 | 7 | 7 | 7 |
| 1000 | 8 | 8 | **-8** |
| 1001 | 9 | 9 | -7 |
| 1010 | A | 10 | -6 |
| 1011 | B | 11 | -5 |
| 1100 | C | 12 | -4 |
| 1101 | D | 13 | -3 |
| 1110 | E | 14 | -2 |
| 1111 | F | 15 | **-1** |

Counting up from `1111` wraps to `0000`, and in the signed column that is the step from $-1$ to $0$. The signed labeling just cuts the ring at a different place. Patterns `0`–`7` keep their unsigned value, and patterns `8`–`F` are read as $16$ less than their unsigned value.

**Representational model.** In unsigned binary, bit $i$ carries weight $+2^i$. In two's complement, only the most significant bit (MSB, the leftmost) changes its weight, from $+2^{n-1}$ to $-2^{n-1}$:

| Bit position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Unsigned weight | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Signed weight | **-128** | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

```mermaid
flowchart TD
    P["Bit pattern at width n<br/>(for example 0xF6 at 8 bits)"] --> U["Unsigned reading<br/>all weights positive<br/>range 0 .. 2^n - 1"]
    P --> S["Signed reading<br/>MSB weight is -2^(n-1)<br/>range -2^(n-1) .. 2^(n-1) - 1"]
    U --> R["Relationship: if MSB = 1,<br/>signed = unsigned - 2^n<br/>otherwise they are equal"]
    S --> R
```

**Invariant:** the pattern never changes, only the reading does. Hardware stores bits, and your program decides which reading applies.

**Ranges by width** (leading hex digit `8`–`F` means the MSB is set, so the signed reading is negative):

| Width | Bits | Signed minimum | Signed maximum |
| --- | --- | --- | --- |
| byte | 8 | -128 (`0x80`) | 127 (`0x7F`) |
| word | 16 | -32768 (`0x8000`) | 32767 (`0x7FFF`) |
| dword | 32 | -2147483648 (`0x80000000`) | 2147483647 (`0x7FFFFFFF`) |
| qword | 64 | -9223372036854775808 | 9223372036854775807 |

The rule is the same in x86-32 and x86-64. The only difference is which widths are native. The 64-bit width is available only in x86-64.

### Worked → Faded Practice + Misconception Repair

**Worked example 1: read `0xF6` at 8 bits.**

1. Expand hex to bits: `F` = `1111` and `6` = `0110`, so the pattern is `1111 0110`.
2. Attach the signed weights from the table above: $-128 + 64 + 32 + 16 + 0 + 4 + 2 + 0$.
3. Add the positive part first: $64+32+16+4+2 = 118$, so the signed value is $-128 + 118 = -10$.
4. Unsigned reading: $128 + 118 = 246$.
5. Cross-check with the relationship: $246 - 256 = -10$ ✓.

**Worked example 2: negate `0x0A` (that is, $+10$) at 8 bits.**

1. Bits: `0000 1010`.
2. Flip every bit: `1111 0101` = `0xF5`.
3. Add 1: `0xF5 + 1 = 0xF6`.
4. Result `0xF6` is $-10$ from example 1 ✓.

**Why flip-and-add-1 works.** A pattern and its flipped copy have exactly one 1 in every bit position, so together they add to all ones. That sum is $2^n - 1$. Therefore $x + \text{flip}(x) = 2^n - 1$, which gives $\text{flip}(x) + 1 = 2^n - x \equiv -x \pmod{2^n}$. Wraparound turns "$2^n - x$" into "$-x$", so negation is built from your modular arithmetic.

**Two boundary cases.**

- Negating `0x00` gives flip `0xFF`, plus 1 is `0x100`. The ninth bit is discarded by wraparound, leaving `0x00`. Zero is its own negative ✓.
- Negating `0x80` ($-128$) gives flip `0x7F`, plus 1 is `0x80`. It maps to itself because $+128$ is not in the 8-bit signed range.

> [!question] Faded Step A: read and negate  
> At 8 bits, take `0x9C`. Give (a) its unsigned value, (b) its signed value, and (c) the pattern of its negation, then read that negation's signed value.

> [!check]- Answer & Why  
> (a) `0x9C` = `1001 1100`, and $128 + 16 + 8 + 4 = 156$.  
> (b) $-128 + 16 + 8 + 4 = -100$. As a cross-check, $156 - 256 = -100$ ✓.  
> (c) Flip `1001 1100` to `0110 0011` (`0x63`), then add 1 to get `0x64`, which is $100$. The negation of $-100$ is $+100$, as it should be. Every step reuses the rule from the worked examples: signed weights for reading, flip then +1 for negating.

**Widening: sign extension vs zero extension.** Widening means putting the same number into a wider field, for example 8 bits into 16. The new upper bits must be filled, and there are two ways to do it:

```mermaid
flowchart TD
    A["Widen a pattern from n bits to m bits (m > n)"] --> B{"Which reading must stay the same?"}
    B -->|"Unsigned value"| C["Zero extension:<br/>fill new upper bits with 0"]
    B -->|"Signed value"| D["Sign extension:<br/>copy the old MSB into every new upper bit"]
    C --> E["0xFF at 8 bits becomes 0x00FF = 255"]
    D --> F["0xFF at 8 bits becomes 0xFFFF = -1"]
```

Why sign extension preserves the signed value: the old MSB had weight $-128$ and now sits at bit 7 with weight $+128$, a gain of $+256$. The eight copies of 1 in bits 15–8 contribute $-2^{15} + (2^{14} + \dots + 2^8) = -256$. The two changes cancel exactly.

**Misconception repair.**

> [!question] Faded Step B: two beliefs to test  
> **Belief 1:** "A negative number is a sign bit plus a magnitude, so $-1$ at 8 bits is `0x81`." What signed value does `0x81` actually have? **Belief 2:** "Widening `0xFF` (which is $-1$) from 8 to 16 bits gives `0x00FF`, still $-1$." What do `0x00FF` and `0xFFFF` mean at 16 bits?

> [!check]- Answer & Why  
> **Belief 1 is false.** `0x81` = `1000 0001` = $-128 + 1 = -127$. A "sign bit plus magnitude" scheme exists on paper, but it is not what the hardware uses, because it would break the wraparound rule: $-1 + 1$ must land on $0$ through ordinary modular addition, and only `0xFF` does that.  
> **Belief 2 is false.** `0x00FF` at 16 bits has MSB 0, so it is $+255$. Zero-padding changed the meaning. `0xFFFF` is $-32768 + 32767 = -1$, so sign extension is what preserves $-1$. The rule: zero extension keeps the *unsigned* value, and sign extension keeps the *signed* value.

**Optional local check (Linux VM terminal).** This uses C only as a calculator, not as assembly. Predict every result by hand before running anything. The `(int8_t)` conversion of an out-of-range value is implementation-defined in C, and GCC documents it as wrapping modulo $2^8$, which is what this check relies on.

```bash
cat > twos.c <<'EOF'
#include <stdio.h>
#include <stdint.h>
int main(void) {
    uint8_t b = 0xF6;
    printf("unsigned=%u signed=%d\n", (unsigned)b, (int)(int8_t)b);
    printf("zero-ext=%04X sign-ext=%04X\n",
           (unsigned)(uint16_t)b, (unsigned)(uint16_t)(int8_t)b);
    return 0;
}
EOF
gcc -Wall -o twos twos.c && ./twos
```

Edit `0xF6` to `0x9C` and compare against your answers to Faded Step A and the sign-extended value you can now derive.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain why "flip every bit, then add 1" produces the negative of a number, using the idea of results being kept modulo $2^n$. Then say why this rule fails to produce a *positive* partner for `0x80` at 8 bits.

> [!check]- Answer & Why  
> A pattern plus its flipped copy always sums to all ones, which is $2^n - 1$. Adding 1 to the flipped copy therefore gives a value that, added to the original, totals $2^n$. Under wraparound, $2^n$ is the same as $0$, so the flipped-plus-1 value is exactly the number that cancels the original, which is its negative. For `0x80`, the signed range at 8 bits is $-128$ to $+127$, so the true partner $+128$ has no pattern. The rule still produces a pattern, `0x80` again, but it is not the mathematical negative. The range's asymmetry is built into the encoding.

> [!question] Novel application  
> At 32 bits, take the pattern `0xFFFFFFF0`. (a) Give its signed and unsigned values. (b) Widen it to 64 bits twice, once by sign extension and once by zero extension, and give each as a 64-bit hex pattern and as a decimal value.

> [!check]- Answer & Why  
> (a) The MSB is set, so the signed value is negative. Negate: flip `0xFFFFFFF0` to `0x0000000F`, add 1 to get `0x00000010` = 16, so the signed value is $-16$. The unsigned value is $2^{32} - 16 = 4294967280$.  
> (b) Sign extension copies the MSB into the 32 new bits, giving `0xFFFFFFFFFFFFFFF0`, which is $-16$ as a 64-bit signed value. Zero extension gives `0x00000000FFFFFFF0`, which is $4294967280$. The same 32-bit pattern becomes two different 64-bit numbers. Which one is right depends on whether the original was meant as signed or unsigned.

### Retention Anchors

**Core primitives**

- Signed weights: the MSB is $-2^{n-1}$ and every other bit keeps $+2^i$.
- Signed range at width $n$: $-2^{n-1}$ to $2^{n-1}-1$. Unsigned range: $0$ to $2^n - 1$.
- Negate = flip every bit, then add 1.
- Widen = sign extension (copy the MSB) or zero extension (fill with 0).

**Causal edges**

- Modular wraparound makes $x + (\text{flip}(x)+1) \equiv 0$, which is why flip-and-add-1 yields the negative.
- The bit pattern never changes between readings. If MSB = 1, then signed = unsigned $- 2^n$.
- Sign extension works because the old MSB's weight changes sign while the new upper ones add exactly $-2^n$ to cancel it. Zero extension works because adding zeros adds no weight.

**Boundary conditions**

- `0x80...0` (the signed minimum) negates to itself. Zero negates to zero.
- A hex leading digit of `8`–`F` means MSB = 1 at nibble-aligned widths.
- Padding `0xFF` with zeros turns $-1$ into $+255$. Choosing the wrong extension silently changes the value.
- Next unit (ch00.it04) uses these two readings of one pattern to derive, by hand, when a result has fallen outside the unsigned range versus the signed range.
