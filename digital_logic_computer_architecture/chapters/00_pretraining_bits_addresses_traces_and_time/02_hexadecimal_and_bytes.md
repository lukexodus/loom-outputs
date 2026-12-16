## Hexadecimal and Bytes

### Advance Organizer

Try reading this aloud, or copying it without a mistake:

`00000000010000000000000000001001`

The same 32 bits can be written as `0x00400009`. By the end of this unit you can switch between those two forms by eye, and name any single bit inside them.

**Goal.** You will be able to:

- translate between binary and hex four bits at a time, without working out the decimal value first
- say what a **byte** is
- name bit positions, including the **most** and **least significant bit**

**What you already have** (from *Counting with Switches*): each bit position, counting from the right, is worth 1, 2, 4, 8 and so on, a number's value is the sum of the positions holding a 1, and $n$ bits give $2^n$ different patterns.

**When to use this procedure.** Use it whenever a string of bits is too long to read comfortably, or when a tool shows you a value starting with `0x` and you need to know which bits are 1.

> [!question] Entry Prediction  
> **Hexadecimal** ("hex") is a way of writing numbers with sixteen digit symbols: `0` to `9`, then `A` to `F`. The label `0x` in front means "what follows is written in hex."
>
> Guess before reading on:
>
> 1. What amount is `0x10`?
> 2. One program is given `0xBC` and another is given binary `10111100`. Do the computers end up holding different things?
> 3. To write `10111100` in hex, must you first work out its decimal value?

> [!check]- Answer & Why
>
> 1. **Sixteen**, not ten. In hex, the second place from the right is worth 16, so `0x10` is one sixteen and zero ones.
> 2. **No.** Both describe the same amount, held as the same bits. Hex is a way for people to write them.
> 3. **No.** You can cut the bits into groups of four and replace each group with one symbol. The rest of this unit shows why that works.

### Conceptual Why + Worked Example

#### Why groups of exactly four?

Four bits give $2^4 = 16$ patterns. Hex has exactly 16 digit symbols. So every 4-bit pattern gets its own symbol, with none missing and none left over.

**A hex digit is a name for a group of 4 bits.**

| Hex | 4 bits | Amount | Hex | 4 bits | Amount |
| --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 0 | 8 | 1000 | 8 |
| 1 | 0001 | 1 | 9 | 1001 | 9 |
| 2 | 0010 | 2 | A | 1010 | 10 |
| 3 | 0011 | 3 | B | 1011 | 11 |
| 4 | 0100 | 4 | C | 1100 | 12 |
| 5 | 0101 | 5 | D | 1101 | 13 |
| 6 | 0110 | 6 | E | 1110 | 14 |
| 7 | 0111 | 7 | F | 1111 | 15 |

You can rebuild any row by adding the weights **8, 4, 2, 1**. For example, `1101` is 8 + 4 + 1 = 13, which is written `D`.

Counting in hex therefore goes `8, 9, A, B, C, D, E, F`, and only then `10` (sixteen).

#### The byte

A **byte** is a group of **8 bits**. It has $2^8 = 256$ patterns, which as plain counting numbers run from 0 to 255.

Eight bits are two groups of four, so **one byte is always exactly two hex digits**, from `0x00` to `0xFF`.

#### Worked Example 1: binary to hex

Convert the byte `10111100`.

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Cut into groups of 4, starting at the right | `1011` `1100` | Each group will become one hex digit |
| 2 | Add the 8, 4, 2, 1 weights in each group | 8+2+1 = 11 and 8+4 = 12 | This finds the row in the table |
| 3 | Replace each group with its symbol | `B` and `C` | 11 is written `B`, 12 is written `C` |
| 4 | Keep the order and add the label | `0xBC` | The left group stays on the left |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="One byte split into two hex digits (svg_diagram)" width="100%" font-family="sans-serif" text-anchor="middle">  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="320" y="20" font-size="15" font-weight="bold" fill="`#111111`">One byte = two hex digits (svg_diagram)</text>  
<text x="158" y="42" font-size="12" font-weight="bold" fill="`#b00020`">MSB</text>  
<text x="574" y="42" font-size="12" font-weight="bold" fill="`#b00020`">LSB</text>  
<text x="62" y="60" font-size="12" fill="`#111111`">bit position</text>  
<text x="62" y="98" font-size="12" fill="`#111111`">bit</text>  
<text x="62" y="136" font-size="12" fill="`#111111`">weight in group</text>  
<g font-size="13" fill="`#111111`"><text x="158" y="60">7</text><text x="214" y="60">6</text><text x="270" y="60">5</text><text x="326" y="60">4</text><text x="406" y="60">3</text><text x="462" y="60">2</text><text x="518" y="60">1</text><text x="574" y="60">0</text></g>  
<g fill="`#e8f0fe`" stroke="`#1a56b0`"><rect x="130" y="70" width="56" height="44" /><rect x="186" y="70" width="56" height="44" /><rect x="242" y="70" width="56" height="44" /><rect x="298" y="70" width="56" height="44" /></g>  
<g fill="`#fff1e0`" stroke="`#a65300`"><rect x="378" y="70" width="56" height="44" /><rect x="434" y="70" width="56" height="44" /><rect x="490" y="70" width="56" height="44" /><rect x="546" y="70" width="56" height="44" /></g>  
<g font-size="22" fill="`#111111`"><text x="158" y="100">1</text><text x="214" y="100">0</text><text x="270" y="100">1</text><text x="326" y="100">1</text><text x="406" y="100">1</text><text x="462" y="100">1</text><text x="518" y="100">0</text><text x="574" y="100">0</text></g>  
<g font-size="13" fill="`#111111`"><text x="158" y="136">8</text><text x="214" y="136">4</text><text x="270" y="136">2</text><text x="326" y="136">1</text><text x="406" y="136">8</text><text x="462" y="136">4</text><text x="518" y="136">2</text><text x="574" y="136">1</text></g>  
<g fill="none" stroke="`#111111`"><path d="M130 146 V156 H354 V146" /><path d="M378 146 V156 H602 V146" /><path d="M242 156 V184" /><path d="M490 156 V184" /></g>  
<g fill="`#111111`"><path d="M236 182 L248 182 L242 192 Z" /><path d="M484 182 L496 182 L490 192 Z" /></g>  
<rect x="214" y="194" width="56" height="44" fill="`#e8f0fe`" stroke="`#1a56b0`" />  
<rect x="462" y="194" width="56" height="44" fill="`#fff1e0`" stroke="`#a65300`" />  
<g font-size="24" font-weight="bold" fill="`#111111`"><text x="242" y="224">B</text><text x="490" y="224">C</text></g>  
<g font-size="12" fill="`#111111`"><text x="242" y="256">8 + 2 + 1 = 11</text><text x="490" y="256">8 + 4 = 12</text></g>  
<text x="366" y="286" font-size="20" font-weight="bold" fill="`#111111`">0xBC</text>  
</svg>

#### Why cutting the byte in two is allowed

Look at the weights of the left four positions: 128, 64, 32, 16. They are just 8, 4, 2, 1, each multiplied by 16. So the left group counts **how many sixteens** you have, and the right group counts the leftover ones:

$$
\texttt{10111100} = (11 \times 16) + 12 = 188
$$

Adding all eight original weights gives the same result: $128 + 32 + 16 + 8 + 4 = 188$. The 188 is only a check here. The conversion itself never needed it.

#### Going back: hex to binary

Replace each hex digit with **exactly four bits**, keeping any leading zeros:

`0x3F` → `3` is `0011`, `F` is `1111` → `00111111`

#### Worked Example 2: naming bit positions

Number the positions from the **right, starting at 0**. Position $n$ is worth $2^n$.

- The **least significant bit (LSB)** is bit 0, the rightmost one. It counts for the least (1).
- The **most significant bit (MSB)** is the leftmost position of the value's size. It counts for the most. In a byte it is bit 7, and in a 32-bit value it is bit 31.

For `0xBC` (`10111100`), the MSB (bit 7) is **1** and the LSB (bit 0) is **0**.

#### Worked Example 3: finding one bit in a 32-bit value

A 32-bit value is 4 bytes, so it has 8 hex digits. Number the hex digits from the right, starting at 0. Here is `0x00400009`:

| Hex digit number | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Digit | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 9 |
| Bit positions covered | 31–28 | 27–24 | 23–20 | 19–16 | 15–12 | 11–8 | 7–4 | 3–0 |

**Question: is bit 22 a 1 or a 0?**

1. **Divide the position by 4:** $22 \div 4 = 5$ remainder $2$. This works because every hex digit covers 4 positions.
2. **The quotient picks the hex digit:** digit number 5 is `4`.
3. **Write that digit as four bits:** `0100`.
4. **The remainder picks the bit, counting from the right from 0:** in `0100`, place 0 is `0`, place 1 is `0`, place 2 is `1`.

So **bit 22 is 1**. You expanded one digit instead of all eight.

### Faded Example

Fill in each blank on paper before opening the key.

> [!question] Faded 1: binary to hex  
> Convert `01101110`.
>
> 1. Cut from the right: `0110` `1110`
> 2. Add the weights: 4 + 2 = 6 and ______
> 3. Replace with symbols: `6` and ______
> 4. Result: ______

> [!check]- Answer & Why
>
> - Step 2: 8 + 4 + 2 = **14**, because the 1s in `1110` sit in the 8, 4 and 2 places.
> - Step 3: **E**, since a single hex digit must stand for 14.
> - Step 4: **`0x6E`**. The left group stays on the left because it counts sixteens.

> [!question] Faded 2: find a bit  
> Is bit 13 of `0x00002C00` a 1 or a 0?
>
> 1. $13 \div 4 = 3$ remainder $1$
> 2. Hex digit number 3, counting from the right from 0, is ______
> 3. As four bits it is ______
> 4. The bit at place 1 in that group is ______

> [!check]- Answer & Why
>
> - Step 2: **`2`**. From the right, the digits are `0` (number 0), `0` (number 1), `C` (number 2), `2` (number 3).
> - Step 3: **`0010`**. All four bits are written so that every place exists.
> - Step 4: **1**. Place 0 is the rightmost bit, so place 1 is the second from the right. Bit 13 is **1**.

### Boundary Conditions & Failure Modes

#### Failure 1: grouping from the left

Take the 6 bits `101101`.

| Method | Groups | Result |
| --- | --- | --- |
| Correct: start at the right, then add zeros on the left to fill the last group | `0010` `1101` | `0x2D` (45) |
| Wrong: start at the left | `1011` `01` | `0xB1` (177) |

Zeros added on the **left** do not change a value, just as 045 is still 45. Grouping must start at the right because that is where position 0 is.

#### Failure 2: dropping zeros inside a number

`0x53` is `0101 0011`. If you write `5` as `101` and `3` as `11`, you get `10111`, which is 23 instead of 83. Every hex digit holds four places.

#### Misconception 1: "`0x10` means ten"

It means sixteen: `0001 0000`. Ten is `0x0A`, or `0000 1010`. When you see `0x`, read the digits as hex. You can say "hex one-zero" to avoid saying "ten."

#### Misconception 2: "Hex data is stored differently from binary data"

The computer stores bits. Hex exists only in how people write or display them. You can test this in Python, where `0b` means "binary follows" and `==` asks "are these equal?":

```python
print(188, 0xBC, 0b10111100)        # shows: 188 188 188
print(0xBC == 0b10111100)           # shows: True
print(hex(188), bin(188))           # shows: 0xbc 0b10111100
```

All three spellings produce the same number. `print` shows it in decimal unless you ask for another form, and lowercase `bc` means the same as `BC`.

#### Where these rules stop

- **Decimal does not split this way.** The digits of 188 do not each match their own group of bits. The shortcut works for hex because 16 is $2^4$.
- **The MSB depends on the size.** In the byte `00000101`, the MSB is bit 7, which holds 0. It is not the leftmost 1.
- **Numbering can differ between documents.** This course uses bit 0 for the LSB. Some technical documents, including IBM Power processor manuals and many internet protocol diagrams, number bit 0 at the MSB end. Check before reading a diagram.
- **Amounts here are plain counting numbers.** Bits can also be interpreted in other ways. Grouping them into hex still works, but "`0xFF` means 255" assumes the counting-number reading.

### Exit Check (Unassisted Problem & Transfer)

Do these without looking back at the table. Rebuild digits with 8, 4, 2, 1.

> [!question] Exit 1: convert and name  
> a. Write the 10 bits `1110010110` in hex.  
> b. Write the byte `0x5D` in binary. Give its MSB, its LSB, and every position that holds a 1.

> [!check]- Answer & Why  
> **a. `0x396`.** Group from the right: `11` `1001` `0110`. Fill the left group with zeros: `0011` `1001` `0110`, giving `3`, `9`, `6`.
>
> **b. `01011101`.** The MSB (bit 7) is **0** and the LSB (bit 0) is **1**. The 1s are at positions **6, 4, 3, 2, 0**. As a check, 64 + 16 + 8 + 4 + 1 = 93, and $5 \times 16 + 13 = 93$.

> [!question] Exit 2: a new setting  
> Web pages often write a color as `#FF8000`. The `#` introduces six hex digits: one byte each for red, green and blue, in that order.
>
> a. How many bits is the whole color?  
> b. Write all of them.  
> c. Numbering the whole value from bit 0 at the right, which positions hold a 1?  
> d. What is the MSB of the green byte, and what is its position in the whole value?

> [!check]- Answer & Why  
> **a. 24 bits**, since 6 hex digits × 4 bits each = 24 (or 3 bytes × 8 bits).
>
> **b. `11111111 10000000 00000000`**, expanding each digit to four bits.
>
> **c. Positions 23 down to 15.** Red fills positions 23–16 with 1s, and the first bit of green is at position 15.
>
> **d. It is 1, at position 15 of the whole value.** The green byte is `0x80`, or `10000000`. Its MSB is bit 7 within the byte, and the blue byte occupies the 8 positions to its right: 7 + 8 = 15.

> [!question] Exit 3: correct a classmate  
> "I turned `10111100` into `0xBC`, so the computer now needs less room. Also, `0x20` is twenty." Fix both claims and explain why.

> [!check]- Answer & Why  
> **Room:** `0xBC` is shorter *on paper* only. It names the same 8 bits, so the computer holds the same byte.
>
> **Value:** `0x20` is **thirty-two**, because the `2` sits in the sixteens place: $2 \times 16 + 0 = 32$. Its bits are `0010 0000`.

### Retention Anchors

**When you see this, do that**

| Trigger | Action |
| --- | --- |
| Long string of bits | Group by 4 **from the right**, then name each group |
| `0x` value and you need the bits | Expand each digit to **exactly 4** bits |
| "What is bit $n$?" | Divide $n$ by 4: quotient picks the digit, remainder picks the bit inside it |

**Always true**

- 1 hex digit = 4 bits
- 1 byte = 8 bits = 2 hex digits
- A 32-bit value = 4 bytes = 8 hex digits
- LSB = bit 0. MSB = bit 7 in a byte, bit 31 in a 32-bit value.

**Common traps**

- Reading `0x10` as ten
- Grouping from the left
- Losing zeros inside a number
- Thinking hex changes what is stored
