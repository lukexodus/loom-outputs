## Splitting a Number into Fields

### Advance Organizer

**Goal.** By the end, you can read and change a small number packed inside a bigger one, on paper and in C functions you write yourself.

**Why it matters.** The **kernel** (the core program of an operating system) often packs several small values into one number. To diagnose what a kernel is doing, you need to take such numbers apart.

**Refreshers.**

- *ch00.it01:* one hex digit stands for exactly 4 bits, and `0x` marks a number written in hex.
- *ch00.it03:* a C function receives copies of its arguments and can hand a result back with `return`.

**Terms used here.**

| Term | Meaning |
| --- | --- |
| **Word** | A fixed number of bits treated as one value |
| **Bit position** | Bits are numbered from the right, starting at 0. Bit $n$ is worth $2^n$ |
| **Field** | A run of neighboring bits that holds its own small number |
| **`uint32_t`** | A C type: a 32-bit **unsigned** (never negative) integer, from `<stdint.h>` |
| **`0x0Fu`** | The trailing `u` makes the constant unsigned |

**When to use this procedure.** Use it when you are told that "bits $a$ through $b$ of this number mean something". You need the field's **position** (its lowest bit) and its **width** (how many bits it has).

Our running example is a made-up 16-bit "task tag" holding three fields:

| Bits | 15 to 12 | 11 to 6 | 5 to 0 |
| --- | --- | --- | --- |
| Field | kind | level | id |
| Width | 4 | 6 | 6 |

---

> [!question] Entry Prediction  
> The tag is `0x2B5D`, which is `0010 1011 0101 1101` in binary. You want **level**, bits 11 to 6.
>
> The number `0x0FC0` has 1s exactly at bits 11 to 6. Suppose you keep only the bits of the tag where `0x0FC0` has a 1, and turn all other bits into 0. Is the result the level? Write down a number before opening the answer.

> [!check]- Answer & Why  
> **No.** The result is `0000 1011 0100 0000`, which is `0x0B40`, or **2880**.
>
> The level bits are `101101`, which is **45**. They are still sitting 6 places from the right, so they count as $45 \times 2^6 = 2880$. Selecting the bits is only half the job. You also have to **move them down** to position 0.

---

### Conceptual Why + Worked Example

#### Tool 1: AND, OR and NOT work bit by bit

These C operators line two numbers up and treat **each bit column separately**.

| Operator | Name | Result bit is 1 when |
| --- | --- | --- |
| `a & b` | bitwise AND | both bits are 1 |
| `a | b` | bitwise OR | at least one bit is 1 |
| `~a` | bitwise NOT | the bit in `a` is 0 (every bit flips) |

A **mask** is a number you build to choose which bit positions to act on.

```text
      1011 0110            1011 0110
  AND 0000 1111         OR 0000 1111
      ---------            ---------
      0000 0110            1011 1111
   (kept low 4)        (forced low 4 to 1)
```

Why this works, for any single bit `x`:

| Expression | Result | Use |
| --- | --- | --- |
| `x & 1` | `x` | keep the bit |
| `x & 0` | `0` | erase the bit |
| `x | 0` | `x` | leave the bit alone |
| `x | 1` | `1` | set the bit |

So **AND keeps or erases**, and **OR writes 1s in**. `~mask` swaps which positions get kept and which get erased.

#### Tool 2: Shifts slide the bits

`a >> n` slides every bit of `a` right by `n` places, and `a << n` slides left. For unsigned values, the empty places fill with 0, and bits pushed off the end are lost.

```text
  0010 1101  >> 3   gives   0000 0101     (45 becomes 5)
  0000 0101  << 3   gives   0010 1000     (5 becomes 40)
```

- `a >> n` is the **quotient** of $a \div 2^n$. Above, $45 \div 8$ is 5 remainder 5.
- `a << n` is $a \times 2^n$, as long as no 1 bit falls off the top.

#### Building a mask of any width

You need a number with exactly `width` 1s at the bottom. Start with a single 1, shift it left by `width`, then subtract 1.

```text
  1u << 6         =  0100 0000    (64)
  (1u << 6) - 1u  =  0011 1111    (63 = 0x3F, six 1s)
```

Subtracting 1 turns the lone 1 into 0 and every 0 below it into 1. To place the mask over a field, shift it: `0x3F << 6` is `0x0FC0`.

#### Worked trace A: extract level from `0x2B5D`

**Rule: shift down, then mask.**

| Step | Operation | Bits | Why |
| --- | --- | --- | --- |
| 1 | start | `0010 1011 0101 1101` | the whole tag |
| 2 | `>> 6` | `0000 0000 1010 1101` | level now starts at bit 0 |
| 3 | `& 0x3F` | `0000 0000 0010 1101` | erases kind, which came down too |

The result is `0x2D`, which is **45**.

Step 2 throws away the field *below* (id). Step 3 throws away the fields *above* (kind). In arithmetic terms, you take a quotient and then a remainder:

$$
\text{field} = \left\lfloor \frac{\text{word}}{2^{\text{pos}}} \right\rfloor \bmod 2^{\text{width}}
$$

Here $\lfloor \cdot \rfloor$ means "drop the fraction", and $\bmod$ means "take the remainder".

#### Worked trace B: set level to 10

**Rule: clear the slot, move the new value into place, OR them together.**

| Step | Operation | Hex | Why |
| --- | --- | --- | --- |
| 1 | `mask = 0x3F << 6` | `0x0FC0` | marks the slot |
| 2 | `tag & ~mask` | `0x201D` | empties the slot and keeps the neighbors |
| 3 | `(10 << 6) & mask` | `0x0280` | moves the value up and trims any excess |
| 4 | OR steps 2 and 3 | `0x229D` | drops the value into the empty slot |

Why clear first? OR can only turn bits **on**. Without step 2, old 1s would survive and mix with the new value.

```mermaid
flowchart TD
    W["word = 0x2B5D"] --> C["word AND NOT mask<br/>empties the slot: 0x201D"]
    M["mask = 0x0FC0"] --> C
    V["value = 10"] --> P["value shifted left 6, AND mask<br/>moves and trims: 0x0280"]
    M --> P
    C --> O["OR the two pieces<br/>result: 0x229D"]
    P --> O
```

#### The same procedure in C

Save this as `fields.c`:

```c
#include <stdint.h>
#include <stdio.h>

/* A word with the lowest `width` bits set to 1. Needs width < 32. */
uint32_t low_mask(uint32_t width)
{
    return (1u << width) - 1u;
}

/* Needs width < 32 and pos + width <= 32. */
uint32_t get_field(uint32_t word, uint32_t pos, uint32_t width)
{
    return (word >> pos) & low_mask(width);
}

uint32_t set_field(uint32_t word, uint32_t pos, uint32_t width, uint32_t value)
{
    uint32_t mask = low_mask(width) << pos;
    return (word & ~mask) | ((value << pos) & mask);
}

int main(void)
{
    uint32_t tag = 0x2B5Du;

    printf("level = %u\n", get_field(tag, 6, 6));

    tag = set_field(tag, 6, 6, 10);   /* store the new word */
    printf("tag   = 0x%04X\n", tag);  /* at least 4 hex digits */
    printf("level = %u\n", get_field(tag, 6, 6));
    return 0;
}
```

Compile and run it as in ch00.it02:

```bash
gcc -std=c11 -Wall -Wextra fields.c -o fields && ./fields
```

Output:

```text
level = 45
tag   = 0x229D
level = 10
```

#### Misconception 1: "`&` and `&&` are about the same"

They are not. `&&` is **logical** AND. It treats each whole number as true (nonzero) or false (zero), and answers only 1 or 0.

| Expression | Bitwise or logical | Result |
| --- | --- | --- |
| `0x0C & 0x03` | column by column: `1100` with `0011` | **0** |
| `0x0C && 0x03` | "both nonzero?" | **1** |
| `0xB5 & 0x0F` | keeps the low 4 bits | **5** |
| `0xB5 && 0x0F` | "both nonzero?" | **1** |

#### Misconception 2: "Applying a mask changes the variable"

```c
uint32_t x = 0xB5u;
x & 0x0Fu;          /* computes 5, then throws it away. x is still 0xB5 */
x = x & 0x0Fu;      /* now x is 5 */
```

`&` produces a **new value**, just as `x + 1` does. Only an assignment stores it. The short form `x &= 0x0Fu;` also assigns, and `|=` works the same way for OR.

The same applies to `set_field`. It works on a copy of your word (pass-by-value), so you must write `tag = set_field(tag, ...)`.

---

### Faded Example

The word is `0x5A3C`, which is `0101 1010 0011 1100`. A field starts at **position 4** and is **7 bits** wide. Read it, then set it to **9**.

> [!question] Fill in the blanks  
> **Extract**
>
> 1. Low mask: `(1u << 7) - 1u` = ____
> 2. `0x5A3C >> 4` = ____
> 3. AND steps 1 and 2: ____ (in decimal: ____)
>
> **Set to 9**
>
> 4. `mask` (low mask moved into place) = ____
> 5. `0x5A3C & ~mask` = ____
> 6. `(9 << 4) & mask` = ____
> 7. Final word = ____
>
> **Code.** Finish this line so it clears the field whose mask is `mask`:  
> `word = ____________;`

> [!check]- Answer & Why
>
> 1. `0x7F`: seven 1s.
> 2. `0x05A3`: shifting by 4 bits removes exactly one hex digit.
> 3. `0x23`, which is **35**. The AND removes the bits above the 7-bit field.
> 4. `0x07F0`: `0x7F << 4`, covering bits 10 to 4.
> 5. `0x580C`: bits 10 to 4 become 0 and all others stay.
> 6. `0x0090`: 9 moved up 4 places. It fits, so the mask trims nothing.
> 7. `0x589C`: `0x580C | 0x0090`.
>
> **Code:** `word = word & ~mask;` or `word &= ~mask;`. The `~` makes a mask that keeps everything *except* the field, and the assignment stores the result.

---

### Boundary Conditions & Failure Modes

**Undefined behavior** means the C standard makes no promise at all about what the program does. A test that happens to print the right answer proves nothing.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Shift count of 32 or more on a `uint32_t` | Undefined behavior. It does **not** reliably give 0 | Keep every shift count from 0 to 31 |
| `width == 32` | `low_mask` would shift by 32 | Handle it separately: the mask is `0xFFFFFFFFu` |
| `pos + width > 32` | The field does not fit in the word | Reject the request |
| Signed types such as `int` | Some shifts are undefined, or depend on the compiler | Use `uint32_t` and constants ending in `u` |
| Value too big for the field | It is cut down to its low bits | Check the range first if cutting would be a bug |

**Why `& mask` matters in `set_field`.** Try to store 70 in the 6-bit level field, whose maximum is 63.

- With the trim, the result is `0x219D`. Level becomes 6 (the wrong value), but the neighbors are safe.
- Without the trim, the result is `0x319D`. The **kind** field changes from 2 to 3 as well.

**Operator order traps.** C does not group these the way they may look.

| You write | C reads | You meant |
| --- | --- | --- |
| `1u << width - 1u` | `1u << (width - 1u)` | `(1u << width) - 1u` |
| `flags & 0x04u == 0x04u` | `flags & (0x04u == 0x04u)` | `(flags & 0x04u) == 0x04u` |

When mixing `&`, `|`, `<<`, `>>` with other operators, **add parentheses**.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back at the code above.

> [!question] Problem 1: write it from a blank file  
> A 32-bit status word stores a **temperature** in bits 10 to 17.
>
> 1. What are the position and width?
> 2. Write `get_temp(word)` and `set_temp(word, temp)`.
> 3. For `word = 0x000D6C2A`, work out on paper the temperature, then the new word after setting it to 200.
>
> Then compile with warnings on and compare your program's output with your paper answers.

> [!check]- Answer & Why  
> **Position 10, width 8.** Both ends are included, so the width is $17 - 10 + 1 = 8$.
>
> 
>
```c
uint32_t get_temp(uint32_t word)
{
    return (word >> 10) & 0xFFu;
}

uint32_t set_temp(uint32_t word, uint32_t temp)
{
    uint32_t mask = 0xFFu << 10;
    return (word & ~mask) | ((temp << 10) & mask);
}
```
>
> **Temperature: 91.** Shifting down by 10 and keeping 8 bits gives `0x5B`.
>
> **New word: `0x000F202A`.**
>
> - The mask is `0x0003FC00`.
> - Clearing the slot gives `0x000C002A`.
> - `200 << 10` is `0x00032000`.
> - OR-ing them gives `0x000F202A`.
>
> A check you can always run: `get_temp(set_temp(w, 200))` must return 200, and every bit outside 10 to 17 must be unchanged.

> [!question] Problem 2: find the bugs  
> This code is meant to replace a field. `mask` is already in the right place. Find every bug.
>
> 
>
```c
word && ~mask;
word = word | (value << pos);
```

> [!check]- Answer & Why
>
> 1. `&&` should be `&`. Logical AND only answers true or false.
> 2. There is no assignment on line 1, so `word` never changes. The old field is not cleared, and the OR on line 2 mixes old bits with new ones.
> 3. The value is not trimmed, so a large value spills into the neighbors above.
>
> Fixed:
>
> 
>
```c
word = word & ~mask;
word = word | ((value << pos) & mask);
```

> [!question] Problem 3: a new setting  
> A long run of data is cut into blocks of 1 KiB (1024 bytes). You are at byte number **5000**, counting from 0.
>
> Using only shifts and masks:
>
> 1. Which block number is this, counting from 0?
> 2. How far into that block are you?
> 3. At which byte number does that block start?
>
> Then say whether the same method works for blocks of 1000 bytes, and why.

> [!check]- Answer & Why  
> Since $1024 = 2^{10}$, the low 10 bits are the position inside a block and the bits above are the block number.
>
> 1. `5000 >> 10` = **4**
> 2. `5000 & 0x3FF` = **904**
> 3. `5000 & ~0x3FF` = **4096** (clearing the low bits rounds down to the block's start)
>
> Check: $4 \times 1024 + 904 = 5000$.
>
> **It does not work for 1000.** A shift divides only by powers of two, and 1000 is not one. Use `n / 1000` and `n % 1000` instead (`%` gives the remainder).

**You are ready to move on** if you solved Problems 1 to 3 without looking anything up. If not, redo traces A and B by hand with a new value, then try again.

---

### Retention Anchors

**Decision triggers**

| When you need to | Do this |
| --- | --- |
| Read a field | shift down, then mask: `(w >> pos) & low` |
| Write a field | clear, place, combine: `(w & ~mask) | ((v << pos) & mask)` |
| Test one bit | `(w & (1u << n)) != 0` |
| Turn one bit on | `w |= 1u << n;` |
| Turn one bit off | `w &= ~(1u << n);` |

**Invariants** (things that must stay true)

- Setting a field never changes bits outside its mask.
- Reading a field gives a value from 0 to $2^{\text{width}} - 1$.
- Every shift count is smaller than the width of the type.

**Error traps**

- `&&` answers yes or no, while `&` works on every bit column.
- An expression without an assignment changes nothing.
- Forgetting to shift down gives the field multiplied by $2^{\text{pos}}$.
- Forgetting to clear first leaves old 1s mixed into the new value.

**Next, ch00.it05: Memory and Pointers**, which covers where values such as these words are kept and how C refers to those places.
