## Bits, Hex, and Two's Complement

### Advance Organizer

**Where you are.** This is the first unit of Chapter 0. Everything later (assembly, C integers, pointers, bugs that corrupt data) depends on one skill: reading a pattern of on/off switches as a number, and predicting what happens when arithmetic runs out of room.

**What you need.** Only basic arithmetic and rearranging one equation. For example, from $x - 256 = r$ you get $x = r + 256$. We use that move once, later in this unit.

**The problem.** A computer stores everything as switches that are either off (0) or on (1). Each switch is a **bit**. Eight bits in a row are a **byte**. The machine needs three things from this:

1. A way to turn bit patterns into ordinary numbers.
2. A way to represent negative numbers with no minus sign.
3. A rule for what happens when a result is too big for the available switches.

You will work on paper only. No tools are needed yet.

> [!question] Entry Prediction  
> A row of 8 switches is all ON: `11111111`. Commit to answers before reading on:  
> (a) What number is this? Is there only one possible answer?  
> (b) The row has exactly 8 switches. You add 1 to it. What do you expect to see in the row afterward?
>
> > [!check]- Answer & Why  
> > (a) There are two correct answers, 255 and −1, depending on how you choose to *read* the pattern. The switches do not carry the reading. (b) You get `00000000`. The sum needs a 9th column and there is no 9th switch, so the extra column is lost. The rest of this unit builds both facts from scratch.

### Concrete-to-Abstract Model

#### Step 1: Place value (the decimal case you already know)

In decimal, $305 = 3\cdot10^2 + 0\cdot10^1 + 5\cdot10^0$. Each column's weight is a power of 10, and the digit says how many of that weight to count.

A car odometer with 4 wheels is **fixed-width**: it holds 0000 to 9999. Adding 1 to 9999 gives 0000, because the 5th digit has nowhere to go. Keep this picture, because binary behaves the same way.

#### Step 2: Binary uses powers of 2

Each column has only two choices, 0 or 1, and the weights are powers of 2:

| column | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| weight | $2^7=128$ | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| bit | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |

Count the weights where the bit is 1: $128+32+16+4+1 = 181$. So `10110101` read as a plain non-negative number is 181.

With $n$ bits there are $2^n$ distinct patterns. For $n=8$ that is 256 patterns. For $n=32$ it is $2^{32}=4{,}294{,}967{,}296$.

#### Step 3: Hexadecimal is shorthand for groups of 4 bits

Long bit strings are hard to read, so we group them in fours (a group of 4 bits is a **nibble**). One **hex** (base-16) digit names one nibble. The digits are 0–9, then A=10, B=11, C=12, D=13, E=14, F=15. The prefix `0x` only marks "this is hex."

| hex | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bits | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 |

| hex | 8 | 9 | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bits | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |

Example: `10110101` splits as `1011 | 0101` = B | 5 = `0xB5`. Check as a number: $11\cdot16+5=181$ ✓. Hex is not a different quantity. It is the same bits written compactly.

#### Step 4: Fixed width means wraparound

An 8-bit row can hold only patterns 0 to 255 when read as plain non-negative numbers. If a sum is 256 or more, the 9th column is dropped. That is exactly the odometer rolling over:

$$
\text{stored result} = \text{true sum} - 256 \quad (\text{when true sum} \ge 256)
$$

Rearranged (the equation move from the prerequisite), $\text{true sum} = \text{stored result} + 256$.

#### Step 5: Two's complement gives negatives without a minus sign

Keep the same 8 columns, but change one weight. The top column counts as $-128$ instead of $+128$:

$$
\text{value} = -128\,b_7 + 64\,b_6 + 32\,b_5 + 16\,b_4 + 8\,b_3 + 4\,b_2 + 2\,b_1 + 1\,b_0
$$

This is **two's complement**. Consequences:

- Top bit 0: the value is the same as the plain reading, from 0 to 127.
- Top bit 1: the value is the plain reading minus 256, from −128 to −1. The top column contributes $-128$ instead of $+128$, which is exactly 256 less.
- Range: −128 to 127. There are 256 patterns in total, so the count is unchanged.

Why this design? The addition circuit is identical for both readings. Adding patterns and dropping the 9th column gives the right answer under either interpretation. The hardware needs no separate "negative" logic.

**Negation shortcut:** flip every bit, then add 1. Flipping turns each plain value $u$ into $255-u$. Adding 1 gives $256-u$, which is the same as $-u$ after dropping multiples of 256.

```mermaid
flowchart TD
  P["Bit pattern: 11111111 = 0xFF"] --> U["Unsigned reading: weights 128..1, all positive. Value = 255"]
  P --> S["Signed reading: top weight is -128. Value = -128 + 127 = -1"]
  U --> A["Same 8-bit addition: 11111111 + 00000001 = 1 00000000"]
  S --> A
  A --> D["Only 8 columns exist. Ninth column dropped. Stored: 00000000"]
  D --> R["Unsigned view: 255 + 1 wrapped to 0. Signed view: -1 + 1 = 0, correct"]
```

**Invariant to keep:** a bit pattern is just switches. The *width* (how many switches) and the *reading* (all-positive or two's complement) turn it into a number. Arithmetic on the switches is the same either way.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: `0xFF` in two readings

1. Hex to bits: F = 1111, F = 1111, so `11111111`.
2. All-positive reading: $128+64+32+16+8+4+2+1 = 255$.
3. Two's complement reading: top column is $-128$, the rest sum to $127$, so $-128+127 = -1$.
4. Cross-check with the rule "top bit set means plain value minus 256": $255-256=-1$ ✓.

#### Worked Example 2: `127 + 1` in 8 bits

1. $127$ is `01111111`. $1$ is `00000001`.
2. Add column by column from the right. Column 0: $1+1=10_2$, so write 0 and carry 1. Each of columns 1–6 sees $1+0+\text{carry }1 = 10_2$, so it writes 0 and carries 1. Column 7: $0+0+\text{carry }1 = 1$.
3. Result: `10000000` = `0x80`.
4. All-positive reading: 128, which is correct and fits.
5. Two's complement reading: top column is $-128$, the rest are 0, so $-128$.

The true answer, 128, is outside the signed range (−128 to 127). The stored pattern is $128 - 256 = -128$. Wraparound turned a large positive result into a large negative one.

#### Faded Example A: decode a pattern

> [!question]  
> Decode `0x9C` as 8 bits.  
> Step 1 (given): 9 = 1001, C = 1100, so `10011100`.  
> Step 2: What is the all-positive value?  
> Step 3: What is the two's complement value?
>
> > [!check]- Answer & Why  
> > Step 2: $128+16+8+4 = 156$. Step 3: top bit is 1, so $-128+16+8+4 = -100$. Cross-check: $156-256=-100$ ✓. The pattern did not change. Only the weight of the top column in the reading changed.

#### Faded Example B: encode a negative

> [!question]  
> Write $-20$ as an 8-bit two's complement pattern, in binary and hex.  
> Step 1 (given): $20$ is `00010100`.  
> Step 2: Flip every bit.  
> Step 3: Add 1.  
> Step 4: Verify by decoding.
>
> > [!check]- Answer & Why  
> > Step 2: `11101011`. Step 3: `11101100`, which is `0xEC`. Step 4: $-128+64+32+8+4 = -20$ ✓. Flipping gives $255-20=235$ and adding 1 gives $236 = 256-20$, which is the pattern for $-20$.

#### Faded Example C: wraparound

> [!question]  
> In 8 bits, add `200` and `100`, keeping only 8 columns. Give the stored pattern in hex and its all-positive value. Then read all three patterns as two's complement and say what the equation looks like.
>
> > [!check]- Answer & Why  
> > True sum is 300, which needs 9 columns, so the stored value is $300-256=44$, or `0x2C` (`00101100`). The 200 pattern `0xC8` reads as $-56$ in two's complement, and $-56+100=44$. The same switches give 44 either way. The hardware did one addition. The two readings only describe it differently.

#### Misconception 1: "A byte pattern has one inherent numeric value."

**Refutation.** `0xFF` is 255 or −1 depending on the reading. Width matters too. In a 32-bit row the pattern `0x000000FF` is 255 under both readings, because the top bit is 0. The pattern `0xFFFFFFFF` is $2^{32}-1=4{,}294{,}967{,}295$ all-positive and $-1$ in two's complement. The value −1 takes a different pattern at each width: `0xFF` at 8 bits, `0xFFFFFFFF` at 32.

| width | all-positive range | two's complement range |
| --- | --- | --- |
| 8 bits | 0 to 255 | −128 to 127 |
| 32 bits | 0 to 4,294,967,295 | −2,147,483,648 to 2,147,483,647 |

#### Misconception 2: "Overflow is an error the hardware reports."

**Refutation.** In Worked Example 2 the final pattern `10000000` is a perfectly legal result. Nothing in the 8 switches records that a column was dropped. Wraparound is quiet by default, so a program that cares about range must check for itself.

**Boundary conditions.** Hardware fixed-width arithmetic always wraps in the way shown here. The C language has its own, different rules for signed overflow, and you must not assume C will wrap for you. That is the subject of ch02.it02. Until then, treat wraparound as a property of the switches, not of any language.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In your own words: (1) why does `0x80` mean 128 in the all-positive reading but −128 in two's complement, and (2) why can one addition circuit serve both readings?
>
> > [!check]- Answer & Why  
> > (1) `0x80` is `10000000`. The only 1 is in column 7. That column weighs +128 in the all-positive reading and −128 in two's complement, so the value differs by 256. (2) Dropping the 9th column subtracts 256 from the true sum. Shifting a value by 256 is exactly the difference between the two readings, so the same stored pattern is correct under both. The addition of patterns never needs to know which reading you intend.

> [!question]  
> **Novel application, unaided, on paper.**  
> (a) Convert `0xF6` (8 bits) to binary, then give its all-positive value and its two's complement value.  
> (b) In 8 bits, compute `0xF6 + 0x0A`. Give the stored pattern and explain what each reading says happened.  
> (c) In 32 bits, `0x7FFFFFFF + 1`. Give the stored pattern in hex and both readings.
>
> > [!check]- Answer & Why  
> > (a) F=1111, 6=0110, so `11110110`. All-positive: $128+64+32+16+4+2=246$. Two's complement: $246-256=-10$. (b) $246+10=256$ needs a 9th column, so the stored pattern is `0x00`. All-positive reading: wrapped from 256 to 0. Two's complement reading: $-10+10=0$, no wrap needed. (c) `0x7FFFFFFF` is the largest positive 32-bit two's complement value, 2,147,483,647. Adding 1 gives `0x80000000`. All-positive reading: 2,147,483,648, which is correct. Two's complement reading: $-2{,}147{,}483{,}648$, because $2{,}147{,}483{,}648-2^{32}=-2{,}147{,}483{,}648$. This is the same pattern as 8-bit `127+1`, scaled up.

### Retention Anchors

**Core primitives**

- A bit pattern has no value until you choose a width and a reading.
- Positional notation: each column's weight is a power of the base. Binary uses 2, hex uses 16.
- Hex is shorthand: one hex digit is exactly one nibble (4 bits).
- Two's complement: the top column's weight is negative ($-2^{n-1}$). Negation is flip every bit, then add 1.

**Causal edges**

- Fixed number of columns, so the column past the top is dropped, so results wrap modulo $2^n$.
- Dropping a column shifts the value by exactly $2^n$, which is the gap between the two readings, so one adder serves both.
- No switch records that a column was dropped, so wraparound is silent.

**Boundary conditions**

- Ranges: 8-bit all-positive is 0–255, 8-bit two's complement is −128–127. 32-bit all-positive is 0–4,294,967,295, 32-bit two's complement is −2,147,483,648–2,147,483,647.
- Hardware wraps. C's signed-overflow rules do not promise that (ch02.it02).
- Next unit (ch00.it02): how a computer holds many 8-switch groups in a row and finds each one by number.
