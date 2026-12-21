## Bits, Bytes, and Hexadecimal

### Advance Organizer

**Goal.** By the end you can convert a value among decimal, binary and hexadecimal by hand, and say how many bits it takes to number every byte in a region of a given size. A **region** here means a chunk of storage of a stated size, such as the contents of a 4096-byte file.

**Why it matters.** This course later reads **traces** (logs of what a system did) from the **kernel** (the core program of an operating system, which manages the hardware). Many numbers in those logs are written in hexadecimal.

**Prerequisite refresher.** Division with remainder tells you how many whole groups fit and what is left over: $214 \div 16$ is $13$ remainder $6$, because $214 = 13 \times 16 + 6$.

**When this procedure applies.** Use it for whole numbers that are zero or positive, called **unsigned** values. Negative numbers are outside this unit.

> [!question] Entry Prediction  
> Commit to an answer before reading on.
>
> 1. One log shows `0x10`, a second shows `00010000` (in binary), and a third shows `16`. How many different values is that?
> 2. You number every byte in a 4096-byte region, starting at 0. How many binary digits do you need: 4096, 13 or 12?

> [!check]- Answer & Why
>
> 1. **One value.** All three are spellings of sixteen. A naive reading treats `0x10` as "ten" and misses that the `0x` mark changes what each position is worth.
> 2. **12.** Twelve binary digits make 4096 different patterns, standing for 0 through 4095. You do not need one digit per byte, and you do not need to write the number 4096, because counting started at 0.

### Conceptual Why + Worked Example

#### Start with place value

In everyday **decimal** writing, a digit's position decides what it is worth:

$$
253 = 2 \times 100 + 5 \times 10 + 3 \times 1
$$

There are ten digit symbols (0 to 9), and each step to the left is worth ten times more.

**Binary** follows the same idea with only two symbols, 0 and 1. One binary digit is called a **bit**. Each step to the left is worth two times more.

Picture eight light switches, each with a price tag. The value is the total of the tags on the switches that are on (1).

| Tag (place value) | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Switch | 0 | 0 | 1 | 0 | 1 | 1 | 1 | 1 |

$$
32 + 8 + 4 + 2 + 1 = 47
$$

The tags are **powers of two**. The shorthand $2^n$ means $n$ twos multiplied together, so $2^3 = 2 \times 2 \times 2 = 8$. By convention $2^0 = 1$.

#### Bytes

A **byte** is a group of 8 bits. File sizes are counted in bytes. A plain text file holding only the letters `Hi` is 2 bytes. (Many editors add an invisible end-of-line character, which makes it 3.)

How many different patterns fit in a byte? Each added bit doubles the count, because you can copy every old pattern twice: once with a 0 in front and once with a 1.

| Bits | Patterns | Count |
| --- | --- | --- |
| 1 | 0, 1 | 2 |
| 2 | 00, 01, 10, 11 | 4 |
| 3 | 000 through 111 | 8 |
| 8 | 00000000 through 11111111 | 256 |

So $n$ bits give $2^n$ patterns, standing for the values $0$ through $2^n - 1$. One byte holds $0$ through $255$.

#### Hexadecimal: a shorter spelling

Long strings of bits are easy to miscopy. **Hexadecimal** ("hex") counts in sixteens. It needs sixteen digit symbols, so after 9 it uses letters: A = 10, B = 11, C = 12, D = 13, E = 14, F = 15.

Four bits have exactly $2^4 = 16$ patterns, so **one hex digit matches exactly four bits**.

| Dec | Bin | Hex | Dec | Bin | Hex |
| --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 0 | 8 | 1000 | 8 |
| 1 | 0001 | 1 | 9 | 1001 | 9 |
| 2 | 0010 | 2 | 10 | 1010 | A |
| 3 | 0011 | 3 | 11 | 1011 | B |
| 4 | 0100 | 4 | 12 | 1100 | C |
| 5 | 0101 | 5 | 13 | 1101 | D |
| 6 | 0110 | 6 | 14 | 1110 | E |
| 7 | 0111 | 7 | 15 | 1111 | F |

To show which spelling is in use, write `0x` before hex and `0b` before binary. A number with no mark is decimal in this unit.

#### Same value, different spelling

A common mistake is to think `0x2F` and `0b00101111` are different numbers. They are the same quantity written two ways, like "12" and "a dozen".

```mermaid
flowchart TD
    B["One byte: 0010 1111"] --> L["Left four bits: 0010"]
    B --> R["Right four bits: 1111"]
    L --> H["Hex digit 2, worth 2 x 16 = 32"]
    R --> F["Hex digit F, worth 15 x 1 = 15"]
    H --> V["0x2F, value 32 + 15 = 47"]
    F --> V
```

Why can each group be converted on its own? The four left tags are all multiples of 16:

$$
128a + 64b + 32c + 16d = 16 \times (8a + 4b + 2c + d)
$$

Here $a, b, c, d$ are the left four bits. The part in brackets is an ordinary four-bit value from 0 to 15, which is one hex digit. The factor of 16 is that digit's place value.

**Optional experiment.** If you have a Linux or macOS terminal (a window where you type commands) running `bash` or `zsh`, type this. In it, `2#` means "read in base 2" and `16#` means "read in base 16".

```bash
echo $((2#00101111)) $((16#2F)) $((47))
```

It prints `47 47 47`: three spellings, one value.

#### Worked Example 1: decimal 214 to binary and hex

Work from the largest tag down, taking each tag that still fits.

| Tag | Fits in what is left? | Bit | Left over |
| --- | --- | --- | --- |
| 128 | yes | 1 | $214 - 128 = 86$ |
| 64 | yes | 1 | $86 - 64 = 22$ |
| 32 | no | 0 | 22 |
| 16 | yes | 1 | $22 - 16 = 6$ |
| 8 | no | 0 | 6 |
| 4 | yes | 1 | $6 - 4 = 2$ |
| 2 | yes | 1 | $2 - 2 = 0$ |
| 1 | no | 0 | 0 |

**Why take a tag whenever it fits?** Each tag is bigger than all smaller tags added together ($64 > 32+16+8+4+2+1 = 63$). If you skipped a tag that fits, the smaller ones could never make up the difference.

Result: `0b11010110`. Split into fours, `1101 0110`, then look each group up: D and 6, giving `0xD6`.

**Check by a different route:** $13 \times 16 + 6 = 214$.

#### Worked Example 2: decimal 1000 to hex by division

For larger numbers, divide by 16 repeatedly. Each remainder is the part that does not make a whole sixteen, so it is the next digit **from the right**. Stop when the quotient is 0.

| Divide | Quotient | Remainder | Hex digit |
| --- | --- | --- | --- |
| $1000 \div 16$ | 62 | 8 | 8 (rightmost) |
| $62 \div 16$ | 3 | 14 | E |
| $3 \div 16$ | 0 | 3 | 3 (leftmost) |

Read the digits bottom to top: `0x3E8`. Expand each digit to four bits: `0011 1110 1000`. Dropping the two leading zeros leaves 10 bits.

**Check:** $3 \times 256 + 14 \times 16 + 8 = 1000$. The hex place values are 1, 16, 256, and so on, each sixteen times the last.

#### Big sizes: KiB, MiB, GiB

| Unit | Power of two | Bytes |
| --- | --- | --- |
| 1 KiB (kibibyte) | $2^{10}$ | 1,024 |
| 1 MiB (mebibyte) | $2^{20}$ | 1,048,576 |
| 1 GiB (gibibyte) | $2^{30}$ | 1,073,741,824 |

Multiplying powers of two adds the small raised numbers (**exponents**): $a$ twos followed by $b$ more twos is $a+b$ twos.

**The bit-counting rule:** to number $N$ bytes from 0, find the smallest $n$ with $2^n \ge N$. The symbol $\ge$ means "is at least".

#### Worked Example 3: two regions

**Region of 64 MiB.**

1. Split the size: $64\ \text{MiB} = 64 \times 1\ \text{MiB}$.
2. Write both parts as powers of two, so they can be combined: $2^6 \times 2^{20} = 2^{26}$.
3. So **26 bits** are needed.
4. The largest byte number is $2^{26} - 1$, which is 26 ones. Grouped from the right, that is two ones and then six groups of `1111`: `0x3FFFFFF`.

**Region of 5000 bytes** (not a power of two).

1. 12 bits give $4096$ patterns. That is too few.
2. 13 bits give $8192$ patterns. That is enough.
3. So **13 bits** are needed. Some patterns go unused, because you cannot have part of a bit.

### Faded Example

> [!question] Fill in the blanks  
> **Part A: convert 173.**
>
> - 128 fits: bit 1, left over 45.
> - 64 does not fit: bit 0, left over 45.
> - 32 fits: bit 1, left over ____.
> - Tags 16, 8, 4, 2, 1: bits ____, left over 0.
> - Full byte: `0b____`
> - Groups of four: ____ and ____, so hex is `0x____`
>
> **Part B: number every byte in 16 KiB.**
>
> - $16 = 2^{\_\_}$ and $1\ \text{KiB} = 2^{\_\_}$
> - Bits needed: ____
> - Largest byte number in hex: `0x____`
>
> For each part, say why your last step is correct.

> [!check]- Answer & Why  
> **Part A.** 32 leaves $45 - 32 = 13$. Tag 16 does not fit (0), 8 fits (1, leaving 5), 4 fits (1, leaving 1), 2 does not fit (0), 1 fits (1, leaving 0). The five bits are `01101`, so the byte is `0b10101101`. The groups `1010` and `1101` are A and D, giving `0xAD`.  
> **Why:** each group of four bits is one hex digit. Check: $10 \times 16 + 13 = 173$.
>
> **Part B.** $2^4 \times 2^{10} = 2^{14}$, so **14 bits**. The largest number is $2^{14} - 1 = 16383$, which is 14 ones: `11 1111 1111 1111`, or `0x3FFF`.  
> **Why:** numbering starts at 0, so the last of 16,384 bytes is number 16,383. The leftmost group has only two ones, worth 3.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Negative numbers | These place values describe only zero and positive values | Stop. A different reading rule is needed, not covered here |
| Value too big for the width | 256 does not fit in one byte; it needs 9 bits | Compare against $2^n - 1$ first |
| Grouping bits from the left | `101111` split as `1011 11` gives a wrong `0xB3` | Group from the right and pad with leading zeros: `0010 1111` is `0x2F` |
| Missing prefix | `10` could be ten, sixteen (hex) or two (binary) | Find out which base the source uses before converting |
| KB versus KiB | 1 KB is strictly 1,000 bytes and 1 KiB is 1,024, but some software writes "KB" for 1,024 | Check which meaning is in use |
| Value versus meaning | `0x41` is the value 65, but a program may treat it as the letter `A` | Conversion gives the value only; the context gives the meaning |

**A second trap:** doubling a region does **not** double the bits needed. For power-of-two sizes it adds exactly one bit. 4 KiB needs 12 bits and 8 KiB needs 13.

**Leading zeros** never change a value: `0x2F` and `0x002F` are both 47. They are often written to show how wide a number's slot is.

### Exit Check (Unassisted Problem & Transfer)

Work on paper without the tables above, and write your reasoning.

> [!question] Unassisted Problem
>
> 1. Convert `0b10011110` to hex and to decimal.
> 2. Convert 500 to hex and to binary.
> 3. How many bits are needed to number every byte in a 2 GiB region?

> [!check]- Answer & Why
>
> 1. Groups `1001` and `1110` are 9 and E, so `0x9E`. The value is $9 \times 16 + 14 = 158$. Grouping works because each group of four is one base-16 digit.
> 2. $500 \div 16 = 31$ remainder 4. $31 \div 16 = 1$ remainder 15 (F). $1 \div 16 = 0$ remainder 1. Reading from last to first gives `0x1F4`, which is `0b111110100`. The first remainder is the rightmost digit. Check: $256 + 240 + 4 = 500$.
> 3. $2^1 \times 2^{30} = 2^{31}$, so **31 bits**. They stand for 0 through $2^{31} - 1$, one number for each byte.

> [!question] Transfer: a new situation  
> A tool reports a region's size as `0x30000` bytes. A classmate says: "That is 30,000 bytes. Also, hex sizes are a different kind of number, so you cannot compare them with KiB."
>
> 1. What is the size in KiB?
> 2. How many bits are needed to number every byte in it?
> 3. What is wrong with the classmate's claim?

> [!check]- Answer & Why
>
> 1. In `0x30000` the digit 3 sits in the fifth place from the right, worth $16^4 = 65{,}536$. So the size is $3 \times 65{,}536 = 196{,}608$ bytes, and $196{,}608 \div 1024 = 192$ KiB.
> 2. $2^{17} = 131{,}072$ is too few and $2^{18} = 262{,}144$ is enough, so **18 bits**. The size is not a power of two, so you round up to the next one.
> 3. `0x30000` is not 30,000, because its places are powers of 16, not of 10. It is also not a different kind of number. It is the same quantity as 196,608 or 192 KiB, so it can be compared with any of them.

If you missed a conversion, redo Worked Examples 1 and 2 from a blank page. If you missed a bit count, redo Worked Example 3.

### Retention Anchors

**Decision triggers**

- See `0x`: each digit is four bits, and each place is worth 16 times the one to its right.
- Binary to or from hex: group in fours **from the right**.
- "How many bits to number $N$ bytes?": find the smallest $n$ with $2^n \ge N$.
- KiB, MiB, GiB: exponents 10, 20, 30. Add the exponent of the number in front.

**Invariants (always true for unsigned values)**

- Changing the spelling never changes the value.
- One hex digit is 4 bits; one byte is 8 bits, or 2 hex digits.
- $n$ bits give $2^n$ patterns, and the largest value is $2^n - 1$.

**Common error traps**

- Reading `0x10` as ten.
- Grouping bits from the left.
- Confusing the count of bytes ($N$) with the last byte's number ($N - 1$).
- Assuming twice the size needs twice the bits.
