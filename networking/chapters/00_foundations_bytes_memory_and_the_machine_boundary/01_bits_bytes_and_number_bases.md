## Bits, bytes, and number bases

### Advance Organizer

**Where you are.** This is the first unit of a networking course. Everything sent over a network is, underneath, a long run of two-way choices, each written as `0` or `1`. Tools that show network traffic usually display those choices in a compact notation called **hexadecimal** ("hex").

**Problem solved.** By the end, you can read `B2`, `10110010` and `178` as the same number, convert between these forms by hand, and say how many different values a given number of `0`/`1` positions can hold.

**Prerequisite refresher.** An exponent counts repeated multiplication: $2^3 = 2 \times 2 \times 2 = 8$. By definition, $2^0 = 1$.

> [!question] Entry Prediction  
> One tool shows a stored item as `11111111`. Another shows the same item as `FF`. Commit to answers before reading on:
>
> 1. Has the stored data changed between the two tools?
> 2. How many different patterns can 8 positions of `0`/`1` form: 8, 16, 255 or 256?

> [!check]- Answer & Why
>
> 1. **No.** Both are ways of writing the same eight two-way choices. Only the notation on screen differs.
> 2. **256.** Each added position doubles the number of patterns, giving $2^8 = 256$. The tempting answer 255 is the *largest number* those patterns represent when counting starts at 0.

---

### Concrete-to-Abstract Model

#### Concrete case: a row of switches

A **bit** is one two-way choice, `0` or `1`. Picture it as a switch that is off (`0`) or on (`1`).

| Switches | All possible patterns | Count |
| --- | --- | --- |
| 1 | `0` `1` | 2 |
| 2 | `00` `01` `10` `11` | 4 |
| 3 | `000` `001` `010` `011` `100` `101` `110` `111` | 8 |

Why does the count double? To add a switch, take every old pattern once with the new switch off, then once again with it on. So $n$ bits form $2^n$ patterns.

If the patterns stand for whole numbers starting at 0, the largest is $2^n - 1$, because 0 uses up one of the patterns.

A **byte** is a group of 8 bits.

| Bits | Bytes | Distinct values | Range |
| --- | --- | --- | --- |
| 8 | 1 | $2^8 = 256$ | 0 to 255 |
| 16 | 2 | $2^{16} = 65{,}536$ | 0 to 65,535 |
| 32 | 4 | $2^{32} = 4{,}294{,}967{,}296$ | 0 to 4,294,967,295 |

#### Representation: place value

In the ordinary **decimal** system (base ten), $352 = 3 \times 100 + 5 \times 10 + 2 \times 1$. Each place is worth ten times the place to its right.

In **binary** (base two), each place is worth *twice* the place to its right:

| Place worth | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 |

Add the places that hold a 1: $128 + 32 + 16 + 2 = 178$.

#### Hexadecimal: base sixteen

**Hex** needs sixteen digit symbols: `0` to `9`, then `A` to `F` for the values ten to fifteen. Four bits form exactly $2^4 = 16$ patterns, so there is one hex digit for each.

| Hex | Binary | Decimal | Hex | Binary | Decimal |
| --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 0 | 8 | 1000 | 8 |
| 1 | 0001 | 1 | 9 | 1001 | 9 |
| 2 | 0010 | 2 | A | 1010 | 10 |
| 3 | 0011 | 3 | B | 1011 | 11 |
| 4 | 0100 | 4 | C | 1100 | 12 |
| 5 | 0101 | 5 | D | 1101 | 13 |
| 6 | 0110 | 6 | E | 1110 | 14 |
| 7 | 0111 | 7 | F | 1111 | 15 |

To avoid confusion, a leading `0b` means "binary follows" and a leading `0x` means "hex follows". So `10` is ten, `0b10` is two, and `0x10` is sixteen.

#### Structure: one byte, two hex digits

```mermaid
flowchart TD
    B["One byte: 1011 0010"]
    B --> L["Left four bits: 1011 = eleven"]
    B --> R["Right four bits: 0010 = two"]
    L --> HL["Hex digit B, worth 11 x 16 = 176"]
    R --> HR["Hex digit 2, worth 2 x 1 = 2"]
    HL --> S["0xB2 = 176 + 2 = 178"]
    HR --> S
```

Why can the byte be split so cleanly? The left four places are worth 128, 64, 32 and 16. These are exactly 16 times the right four places: 8, 4, 2 and 1. So the left group is a single hex digit in the "sixteens" place.

> **Invariant:** changing the notation never changes the value. One hex digit always stands for exactly four bits, and one byte is always exactly two hex digits (including any leading zero).

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: decimal → binary → hex

**Convert 202.** Go through the places from largest to smallest. Write 1 if the place fits into what remains, and subtract it.

| Place | Fits? | Bit | Remaining |
| --- | --- | --- | --- |
| 128 | yes | 1 | $202 - 128 = 74$ |
| 64 | yes | 1 | $74 - 64 = 10$ |
| 32 | no | 0 | 10 |
| 16 | no | 0 | 10 |
| 8 | yes | 1 | $10 - 8 = 2$ |
| 4 | no | 0 | 2 |
| 2 | yes | 1 | 0 |
| 1 | no | 0 | 0 |

- **Binary:** `0b11001010`. The zeros matter because they hold the other digits in their places.
- **Hex:** split into fours: `1100 1010`, giving `C` and `A`, so `0xCA`.
- **Check:** $12 \times 16 + 10 = 202$.

If a binary number's length is not a multiple of four, add zeros on the **left**, which leaves the value unchanged: `101101` → `0010 1101` → `0x2D`.

> [!question] Faded step: finish converting 93  
> 128 does not fit, so the first bit is `0`. 64 fits, leaving 29. Complete the other six bits, then write the hex form.

> [!check]- Answer & Why  
> From 29: 32 no (`0`), 16 yes (`1`, leaves 13), 8 yes (`1`, leaves 5), 4 yes (`1`, leaves 1), 2 no (`0`), 1 yes (`1`, leaves 0).
>
> Result: `0b01011101` = `0x5D`. Check: $5 \times 16 + 13 = 93$. The leading `0` keeps the full byte visible, so it splits into two groups of four.

#### Worked example 2: larger numbers

Hex places are each worth 16 times the place to their right:

| $16^7$ | $16^6$ | $16^5$ | $16^4$ | $16^3$ | $16^2$ | $16^1$ | $16^0$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 268,435,456 | 16,777,216 | 1,048,576 | 65,536 | 4,096 | 256 | 16 | 1 |

**Hex → decimal (`0x3A7F`).** Multiply each digit by its place, then add:

$$
3 \times 4096 + 10 \times 256 + 7 \times 16 + 15 \times 1 = 14{,}975
$$

**Hex → binary.** Replace each digit with its four bits: `0011 1010 0111 1111`.

**Decimal → hex (14,975).** Divide by 16 repeatedly. Each remainder is what is left after removing all whole sixteens, so it is the next digit, working from the right.

| Division | Quotient | Remainder (hex digit) |
| --- | --- | --- |
| $14975 \div 16$ | 935 | 15 → `F` |
| $935 \div 16$ | 58 | 7 → `7` |
| $58 \div 16$ | 3 | 10 → `A` |
| $3 \div 16$ | 0 | 3 → `3` |

Read the digits from bottom to top: `0x3A7F`. For binary, expand each digit as above. This route is much shorter than testing every binary place for a large number.

> [!question] Faded step: a 32-bit value  
> Take `0x80000001`. The first digit expands to `1000`. Write all 32 bits, then find the decimal value using the place table.

> [!check]- Answer & Why  
> Binary: `1000 0000 0000 0000 0000 0000 0000 0001`. Eight hex digits give $8 \times 4 = 32$ bits.
>
> Decimal: $8 \times 268{,}435{,}456 + 1 = 2{,}147{,}483{,}649$. Only two bits are 1: the leftmost, worth $2^{31}$, and the rightmost, worth 1.

#### Misconception repair 1: "Hex is a different kind of data"

It is **another notation for the same bits**, just as "twelve" and "12" name the same number. You can see this in a terminal (in a shell such as `bash`):

```bash
printf '%d %X\n' 0xB2 178
```

Output:

```text
178 B2
```

Here `%d` asks for decimal display and `%X` asks for hex display. The command chooses how to *show* a number. Hex is popular because it is four times shorter than binary and still lets you read the bits directly.

#### Misconception repair 2: "Bits and bytes are interchangeable in link speeds"

They differ by a factor of 8. A **link** is a connection that carries data, and its advertised speed is usually counted in **bits** each second. File sizes are usually counted in **bytes**.

A link advertised at 80 million **bits** each second carries at most

$$
80{,}000{,}000 \div 8 = 10{,}000{,}000 \text{ bytes each second.}
$$

Reading that figure as 80 million bytes overstates the link eightfold. Whenever you see a speed, first ask whether it counts bits or bytes. The short written unit symbols are left for a later unit.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does one hex digit match exactly four bits, while one decimal digit does not match any whole number of bits?

> [!check]- Answer & Why  
> Four bits form $2^4 = 16$ patterns, exactly the number of hex digits. Because 16 is a power of two, each group of four bits lines up with one hex place and can be converted on its own.
>
> Ten is not a power of two. Three bits give only 8 patterns, which is too few, and four give 16, which leaves 6 unused by a single decimal digit. So decimal digit boundaries do not line up with fixed groups of bits.

> [!question] 2. Apply it: numbering devices  
> You must give 100,000 devices different numbers, starting at 0.
>
> - What is the smallest number of bits that works?
> - How many whole bytes is that?
> - Write the largest number used in hex and binary.

> [!check]- Answer & Why
>
> - **17 bits.** $2^{16} = 65{,}536$ is too few, while $2^{17} = 131{,}072$ is enough.
> - **3 bytes.** Two bytes hold only 16 bits. Three hold 24.
> - The largest number is **99,999**, because counting starts at 0. Dividing by 16 gives remainders 15, 9, 6, 8, 1. Read in reverse, that is `0x1869F`, or `0b1 1000 0110 1001 1111` (17 bits).

> [!question] 3. Apply it: is the link broken?  
> A link is advertised at 240 million bits each second. A program reports receiving 30 million bytes in one second. A colleague says the link delivered only one eighth of its speed. Are they right?

> [!check]- Answer & Why  
> **No.** $30{,}000{,}000 \times 8 = 240{,}000{,}000$ bits, the full advertised figure. The colleague compared a byte count directly with a bit count. Convert both to the same unit before comparing.

---

### Retention Anchors

**Core primitives**

- **Bit:** one `0` or `1`. **Byte:** 8 bits.
- **Binary:** places double. **Hex:** places multiply by 16, using digits `0`–`9` and `A`–`F`.
- **Powers to know:** $2^8 = 256$, $2^{16} = 65{,}536$, $2^{32} = 4{,}294{,}967{,}296$.

**Causal edges**

- Each extra bit → twice as many patterns → $2^n$ patterns for $n$ bits.
- $16 = 2^4$ → one hex digit is four bits → one byte is two hex digits.
- 8 bits per byte → bytes = bits ÷ 8.

**Boundary conditions**

- $2^n$ is the **count** of values. $2^n - 1$ is the **largest** value when counting from 0.
- Zeros added on the left do not change a number's value, but they do show how many bits are set aside for it.
- This unit reads bit patterns as whole numbers from 0 upward. A pattern by itself does not say what it means.

**Next:** working with individual bits inside these patterns.
