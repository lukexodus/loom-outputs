## Bitwise operations and masks

### Advance Organizer

**Goal.** By the end you can predict the result of AND, OR, XOR, NOT and shifts on a byte by hand. You can also write, unaided, an expression that pulls out one named group of bits, such as the high four bits of a byte.

**Refresher from the previous unit.** A byte is 8 bits, and each hexadecimal digit stands for exactly 4 bits (so `0xF0` is `1111 0000`).

**When this applies.** Use this whenever you must read or change *some* bits of a value without disturbing the others. Examples are checking one on/off switch packed into a byte, or splitting a byte into two halves.

**Conventions used throughout** (stated as defaults so nothing is ambiguous):

- Every value is an unsigned 8-bit byte.
- Bits are numbered from **0 at the right** (the least significant bit) up to **7 at the left**.
- `0b` marks a binary number and `0x` marks a hexadecimal number. Spaces inside binary are only for readability.

> [!question] Entry Prediction  
> Take the byte `0b1011 0110` (hex `0xB6`, decimal 182). You want only its **left four bits** as an ordinary number. A colleague proposes computing `0xB6 AND 0xF0` (where AND keeps a bit only if both inputs have a 1 there). Without any other step, will the result be the number you want? Predict the binary result and its decimal value.

> [!check]- Answer & Why  
> The result is `0b1011 0000`, which is `0xB0`, or 176 in decimal. That is **not** the 11 (`0b1011`) you wanted. The `0xF0` pattern zeroes the right four bits, so the left four survive. But they still sit in the *upper* positions, where each is worth sixteen times more than it should be. Isolating a group of bits is only half the job. You also have to slide the group down to position 0, which is what a shift does. The next section shows both halves together.

### Conceptual Why + Worked Example

#### What "bitwise" means

A **bitwise** operation takes two values (called **operands**) and combines them **one bit position at a time**. Position 3 of the answer depends only on position 3 of each operand. There are no carries between positions, unlike ordinary addition. [Confirmed]

| a | b | a AND b | a OR b | a XOR b |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | **1** | **1** | **0** |

- **AND** gives 1 only if *both* bits are 1.
- **OR** gives 1 if *at least one* bit is 1.
- **XOR** (exclusive or) gives 1 if the bits *differ*. The bottom row is the one to watch: `1 XOR 1 = 0`, whereas `1 OR 1 = 1`. XOR is not OR with a different name.
- **NOT** flips every bit of a *single* operand. Within 8 bits, NOT `0b0000 1111` is `0b1111 0000`. NOT needs a stated width, because "every bit" depends on how many bits there are.

#### Masks: a 1 means "I care about this position"

A **mask** is a bit pattern whose 1s mark the exact positions you care about. What the 1s do depends on the operation:

| Operation with mask bit | Where mask bit is 1 | Where mask bit is 0 |
| --- | --- | --- |
| `x AND mask` | keeps the bit of `x` | forces the bit to 0 |
| `x OR mask` | forces the bit to 1 | leaves the bit of `x` alone |
| `x XOR mask` | flips the bit of `x` | leaves the bit of `x` alone |

The mask `0b0010 1000` selects **bit 5 and bit 3 only**. It does *not* select "the values between 8 and 40" or any numeric range. A mask names *positions*, and the positions need not be next to each other.

#### Shifts

`x >> n` slides every bit `n` places right. Bits that fall off the right edge are discarded, and zeros enter on the left. `x << n` slides left in the same way. Because each place is a power of two, `x >> n` equals $\lfloor x / 2^n \rfloor$ (divide by $2^n$, dropping any remainder). [Confirmed]

#### Worked example: extract the high nibble of `0xB6`

A **nibble** is 4 bits, half a byte. The *high* nibble is the left half (bits 7–4).

1. **Write the byte in binary.** `0xB6` is `1011 0110`. Rationale: bit operations are easiest to check when each position is visible.
2. **Build the mask.** We care about bits 7–4, so the mask is `1111 0000`, which is `0xF0`. Rationale: AND with 1 keeps a bit and AND with 0 clears it.
3. **Apply AND.** `1011 0110 AND 1111 0000 = 1011 0000`. Rationale: the right half is now guaranteed to be zero, so nothing from the low nibble can leak into the answer.
4. **Shift right by 4.** `1011 0000 >> 4 = 0000 1011`, which is 11. Rationale: the field started at bit 4, so moving it right by 4 places puts its lowest bit at position 0.

The general recipe is `(value AND mask) >> position_of_lowest_field_bit`. The code form is:

```python
high_nibble = (b & 0xF0) >> 4   # b is the byte; & is AND, >> is shift right
```

```mermaid
flowchart LR
    A["byte<br/>1011 0110"] --> B["AND mask 1111 0000<br/>keep bits 7-4, clear the rest"]
    B --> C["1011 0000<br/>(176: field still too high)"]
    C --> D["shift right 4<br/>move field down to bit 0"]
    D --> E["0000 1011<br/>(11: the field's value)"]
```

You can verify it in a terminal. The shell evaluates `$(( ... ))` as integer arithmetic:

```bash
printf '%d\n' $(( (0xB6 & 0xF0) >> 4 ))   # prints 11
```

#### The other two moves: set and toggle

To **set** bit 3 to 1 without touching anything else, use OR with a mask that has only bit 3: `0b1011 0110 OR 0b0000 1000 = 0b1011 1110`.

To **toggle** (flip) the low nibble, use XOR with `0x0F`:

```
  1011 0110   (0xB6)
^ 0000 1111   (0x0F)
= 1011 1001   (0xB9)
^ 0000 1111   (0x0F)
= 1011 0110   (0xB6)   <- original restored
```

This works because XOR with a 1 flips a bit and XOR with a 0 leaves it alone. Applying the same mask twice flips each selected bit twice, which returns it to where it started. In symbols, $a \oplus k \oplus k = a$. [Confirmed] It holds for any `a` and any `k`, because it holds at each bit position separately. Try it:

```bash
printf '%02X\n' $(( 0xB6 ^ 0x0F ))             # B9
printf '%02X\n' $(( (0xB6 ^ 0x0F) ^ 0x0F ))    # B6
```

### Faded Example

Extract the **three-bit field in bits 5, 4, 3** of the byte `0b1101 1010`.

1. Label the bits (7 down to 0): `1 1 0 1 1 0 1 0`. Bits 5, 4, 3 read `0 1 1`.
2. Mask: positions 5, 4, 3 are 1, all others 0 → `0b____ ____` = `0x__`.
3. `1101 1010 AND (mask)` = `____ ____`.
4. The lowest bit of the field is bit 3, so shift right by `__`.
5. Result: `____` in binary, which is `__` in decimal.

> [!question] Fill in the blanks  
> Complete steps 2–5 before opening the answer.

> [!check]- Answer & Why  
> 2. Mask = `0b0011 1000` = `0x38`. Bits 5, 4, 3 hold the 1s, and everything else is 0.  
> 3. `1101 1010 AND 0011 1000 = 0001 1000`. Of the three selected positions, only bits 4 and 3 were 1 in the input, so bit 5 stays 0.  
> 4. Shift right by **3**, because the field's lowest bit is at position 3.  
> 5. `0001 1000 >> 3 = 0000 0011`, which is **3**. The expression is `(b & 0x38) >> 3`.
>
> Why it works: the mask discards everything outside the field, and the shift amount always equals the position of the field's *lowest* bit. A mask of 3 consecutive 1s gives a 3-bit field, so the result can only range from 0 to 7.

### Boundary Conditions & Failure Modes

- **Forgetting the shift.** `b & 0xF0` gives 176 for `0xB6`, not 11. The bits are correct but their place values are wrong.
- **Miscounting positions.** Bits start at 0 on the right, so "the fourth bit" is position 3. Write out all eight positions before building a mask.
- **Treating a mask as a range.** `0b0010 1000` selects exactly two positions. It says nothing about the numbers between them.
- **Reading XOR as OR.** If both inputs have a 1, OR gives 1 but XOR gives 0. That difference is what makes XOR reversible and OR not. Once OR forces a bit to 1, the original value is gone.
- **Shifting loses information.** `0b1011 0110 >> 4` throws away `0110` permanently, and no later shift brings it back. Mask first if you still need those bits.
- **NOT without a width.** `NOT 0b0000 1111` is `0b1111 0000` in 8 bits, but a wider variable would also produce extra leading 1s. State the width before you use it.
- **Precedence in code.** In C-like languages and Python, `b & 0xF0 >> 4` does not mean `(b & 0xF0) >> 4`. The shift binds tighter, so it computes `b & 0x0F`. Likewise `x & m == 0` compares first. Always add parentheses. [Confirmed]
- **Out of scope here.** Right-shifting *negative signed* numbers behaves differently across languages. This unit stays with unsigned bytes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> Let `b = 0b0110 1101`.
>
> 1. Write a mask-and-shift expression that extracts the **high nibble** and give its value.
> 2. Compute `b AND 0x3C`, `b OR 0x3C` and `b XOR 0x3C`, each in binary and hex. (Hint: `0x3C = 0011 1100`.)

> [!check]- Answer & Why
>
> 1. `(b & 0xF0) >> 4`. The masked value is `0110 0000`, and after shifting right 4 it is `0000 0110` = **6**.
> 2. Align the bits (b over mask):
>    - AND: `0010 1100` = `0x2C`. A 1 survives only where both have a 1.
>    - OR: `0111 1101` = `0x7D`. A 1 appears wherever either has a 1.
>    - XOR: `0101 0001` = `0x51`. A 1 appears only where they differ. Positions 5, 4 and 3 are 1 in both, so XOR gives 0 there, whereas OR gives 1 there.
>
> If your XOR answer matched the OR answer, recheck every position where both bits are 1.

> [!question] Transfer  
> A byte `x = 0b1010 0110` stores eight independent on/off switches, one per bit. Write an expression for each task and give the result:  
> (a) Test whether switch 5 is on.  
> (b) Turn switch 7 off, leaving the others unchanged.  
> (c) Toggle switch 0 twice. What value do you end with?

> [!check]- Answer & Why  
> (a) `x & 0b0010 0000` gives `0010 0000`, which is nonzero, so switch 5 **is on**. AND with a one-bit mask reduces the whole byte to that single bit.  
> (b) Clearing needs AND with a mask that has 0 at the target and 1 elsewhere: `x & 0b0111 1111 = 0010 0110` (`0x26`). That mask is NOT of `0b1000 0000` within 8 bits.  
> (c) `x ^ 1` gives `1010 0111`, and `^ 1` again gives `1010 0110`, the original. This is the $a \oplus k \oplus k = a$ identity.
>
> The pattern in every case: choose the operation by what you want done to the selected positions (keep, clear, set, flip), and choose the mask by which positions you mean.

### Retention Anchors

| If you need to… | Use | Mask 1s mean |
| --- | --- | --- |
| Keep some bits, discard the rest | `AND` | "keep this position" |
| Force some bits on | `OR` | "make this position 1" |
| Flip some bits (and be able to undo it) | `XOR` | "flip this position" |
| Read a field as a number | `(x AND mask) >> lowest_bit` | "this position is in the field" |

**Invariants to hold onto:**

- Bitwise operations work one position at a time, with no carries.
- A mask names *positions*, never a numeric range.
- XOR twice with the same mask restores the original: $a \oplus k \oplus k = a$.
- The shift amount equals the position of the field's lowest bit.

**Error traps to check before trusting a result:**

- `1 XOR 1` is 0, not 1.
- Bit numbering starts at 0 on the right.
- A missing shift leaves the right bits in the wrong place values.
- Parenthesize `&` against shifts and comparisons.
