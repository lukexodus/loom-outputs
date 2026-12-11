## Byte-Addressed Memory and Little-Endian Layout

### Advance Organizer

So far you have studied bit patterns **on paper**: how wide they are, and what numbers they can mean. This unit answers the next question: **where do those bits sit inside a computer, and in what order?**

You need this to read raw program data. A tool shows you a row of bytes, and you must work out which numbers and which text they represent.

Two refreshers:

- **Hex notation:** one hex digit stands for 4 bits, so one byte (8 bits) is always exactly two hex digits.
- **Fixed widths:** a byte, word, dword and qword are 8, 16, 32 and 64 bits, which is 1, 2, 4 and 8 bytes.

> [!question] Entry Prediction  
> An x86 computer stores the 32-bit value `0x12345678` in four neighbouring byte slots, numbered `0x1000` to `0x1003`.
>
> Which byte is in slot `0x1000`: `12`, `78`, `87` or `21`? Commit to one before reading on.

> [!check]- Answer & Why  
> **`78`.** x86 puts the *least significant* byte (the one worth the least) in the lowest-numbered slot.
>
> - `12` follows the order in which we write numbers, which is not the order x86 stores them.
> - `87` and `21` swap hex digits inside a byte. Bytes move as whole units.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a wall of numbered lockers

Picture a very long row of lockers numbered 0, 1, 2, 3 and so on. Each locker holds **exactly one byte**.

**Memory** works the same way: it is a numbered array of bytes. A locker's number is called its **address**. One address names one byte, never a single bit and never a whole dword.

A dword needs 4 bytes, so it occupies 4 neighbouring addresses. We refer to it by the **lowest** of them, its *starting address*.

That leaves one decision: which of the 4 bytes goes first?

- The **least significant byte** holds bits 7..0. In `0x12345678` it is `78`.
- The **most significant byte** holds the top 8 bits. Here it is `12`.
- **Little-endian** puts the least significant byte at the lowest address. x86-32 and x86-64 do this.
- **Big-endian** puts the most significant byte at the lowest address.

**Endianness** is the name for this choice of byte order.

#### Representational: the same value, two layouts

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="Little-endian and big-endian layout of 0x12345678 (svg_diagram)">  
<title>Little-endian and big-endian layout of 0x12345678 (svg_diagram)</title>  
<rect width="640" height="330" fill="`#ffffff`" />  
<g font-family="monospace" font-size="13" fill="`#111111`">  
<text x="20" y="22" font-weight="bold">0x12345678 stored at 0x1000 (svg_diagram)</text>  
<text x="245" y="48" text-anchor="middle" font-size="11">most significant</text>  
<text x="545" y="48" text-anchor="middle" font-size="11">least significant</text>  
<text x="20" y="80">value as written</text>  
<g fill="`#eeeeee`" stroke="`#333333`">  
<rect x="200" y="55" width="90" height="40" /><rect x="300" y="55" width="90" height="40" /><rect x="400" y="55" width="90" height="40" /><rect x="500" y="55" width="90" height="40" />  
</g>  
<g text-anchor="middle" font-size="16"><text x="245" y="81">12</text><text x="345" y="81">34</text><text x="445" y="81">56</text><text x="545" y="81">78</text></g>  
<g stroke="`#777777`" stroke-width="1.5"><line x1="245" y1="95" x2="545" y2="165" /><line x1="345" y1="95" x2="445" y2="165" /><line x1="445" y1="95" x2="345" y2="165" /></g>  
<line x1="545" y1="95" x2="245" y2="165" stroke="`#c0392b`" stroke-width="3" />  
<text x="20" y="190">little-endian (x86)</text>  
<g fill="`#dbeafe`" stroke="`#333333`">  
<rect x="200" y="165" width="90" height="40" /><rect x="300" y="165" width="90" height="40" /><rect x="400" y="165" width="90" height="40" /><rect x="500" y="165" width="90" height="40" />  
</g>  
<g text-anchor="middle" font-size="16"><text x="245" y="191">78</text><text x="345" y="191">56</text><text x="445" y="191">34</text><text x="545" y="191">12</text></g>  
<g text-anchor="middle" font-size="11"><text x="245" y="220">0x1000</text><text x="345" y="220">0x1001</text><text x="445" y="220">0x1002</text><text x="545" y="220">0x1003</text></g>  
<text x="20" y="262">big-endian</text>  
<g fill="`#fef3c7`" stroke="`#333333`">  
<rect x="200" y="237" width="90" height="40" /><rect x="300" y="237" width="90" height="40" /><rect x="400" y="237" width="90" height="40" /><rect x="500" y="237" width="90" height="40" />  
</g>  
<g text-anchor="middle" font-size="16"><text x="245" y="263">12</text><text x="345" y="263">34</text><text x="445" y="263">56</text><text x="545" y="263">78</text></g>  
<g text-anchor="middle" font-size="11"><text x="245" y="292">0x1000</text><text x="345" y="292">0x1001</text><text x="445" y="292">0x1002</text><text x="545" y="292">0x1003</text></g>  
<text x="395" y="318" text-anchor="middle">addresses increase →</text>  
</g>  
</svg>

#### Abstract: the invariant rule

The **offset** $i$ is the distance of a byte from the starting address $A$. For an $n$-byte value $V$ in little-endian order, the byte at address $A+i$ is:

$$
b_i = (V \gg 8i) \;\text{AND}\; \texttt{0xFF}, \qquad i = 0, 1, \dots, n-1
$$

In words: shift right by $i$ whole bytes, then keep the low 8 bits. To rebuild the value, give each byte the weight $256^i$:

$$
V = b_0 + b_1 \cdot 256 + b_2 \cdot 256^2 + \dots + b_{n-1} \cdot 256^{n-1}
$$

#### Worked Example 1: lay out decimal 1000 as a dword at `0x2000`

| Step | Action | Why |
| --- | --- | --- |
| 1 | Convert: 1000 = `0x3E8` | Hex makes the byte boundaries visible. |
| 2 | Pad to 8 digits: `0x000003E8` | A dword is 4 bytes. Leading zeros occupy real memory. |
| 3 | Split into pairs: `00 00 03 E8` | Two hex digits are one byte. |
| 4 | Place from the right-hand pair: `E8 03 00 00` | The least significant byte goes to the lowest address. |
| 5 | Check: 232 + 3 × 256 = 1000 | Rebuilding catches ordering mistakes. |

| Address | `0x2000` | `0x2001` | `0x2002` | `0x2003` |
| --- | --- | --- | --- | --- |
| Byte | `E8` | `03` | `00` | `00` |

**Run it in your VM** (bash). `printf` emits the exact bytes you name with `\x`, and `od` prints the bytes it receives.

```bash
printf '\xe8\x03\x00\x00' | od -A x -t x1    # one byte at a time, in address order
printf '\xe8\x03\x00\x00' | od -A n -t u4    # same 4 bytes read as one unsigned dword
```

Here `-A x` shows offsets in hex, `-A n` hides them, `x1` means 1-byte hex items, and `u4` means 4-byte unsigned decimal. The second command should give 1000.

#### Faded Example 1

> [!question] Complete the qword  
> Store the 64-bit value `0x00000000DEADBEEF` in little-endian order.
>
| Offset | +0 | +1 | +2 | +3 | +4 | +5 | +6 | +7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Byte | `EF` | `BE` | ? | ? | ? | ? | ? | ? |

> [!check]- Answer & Why  
> `EF BE AD DE 00 00 00 00`
>
> Offsets +2 and +3 continue toward more significant bytes. Offsets +4 to +7 hold the upper 32 bits, which are all zero. A qword always occupies 8 addresses, however small its value is.

#### Reading a hex dump: bytes, ASCII and strings

A **hex dump** is a printout of memory or file contents. It usually has three columns:

1. The offset of the first byte on the line.
2. The bytes as hex pairs, lowest address on the **left**.
3. The same bytes shown as text, with `.` for anything unprintable.

**ASCII** is a standard table that gives a number to each basic English character.

| Bytes | Characters |
| --- | --- |
| `30` to `39` | digits `0` to `9` |
| `41` to `5A` | `A` to `Z` |
| `61` to `7A` | `a` to `z` |
| `20` | space |
| `0A` | newline (end of line) |
| `00` | **NUL**, the all-zero byte |

A **string** is a run of character bytes in reading order. A **NUL-terminated string** marks its end with a `00` byte. So `Hi` is stored as `48 69 00`: length 2, but 3 bytes of storage.

#### Worked Example 2: decode a dump

This dump was written for the lesson. The layout description is: a NUL-terminated string at offset 0, a dword at offset 8, and another dword at offset 12.

```text
offset    bytes (address increases →)                       text
00000000  4c 6f 67 3a 20 37 00 00 2c 01 00 00 fe ff ff ff   Log: 7..,.......
```

| Step | Bytes | Result | Why |
| --- | --- | --- | --- |
| 1 | `4c 6f 67 3a 20 37 00` | `"Log: 7"` | Read left to right and stop at the first `00`. |
| 2 | `00` at offset 7 | unused filler | The description assigns it no meaning. |
| 3 | `2c 01 00 00` | `0x0000012C` = 300 | A number, so the rightmost byte is most significant. |
| 4 | `fe ff ff ff` | `0xFFFFFFFE` | Same reordering. |
| 5 | `0xFFFFFFFE` | unsigned 4294967294, signed −2 | The bytes do not say which reading is intended. |

```bash
printf 'Log: 7\x00\x00\x2c\x01\x00\x00\xfe\xff\xff\xff' | od -A x -t x1z
```

The added `z` asks `od` for the text column.

#### Faded Example 2

> [!question] Finish the decoding  
> The bytes are `c8 00 9c ff 41 00`. They hold a word at offset 0, a **signed** word at offset 2, and a NUL-terminated string at offset 4.
>
> Offset 0 is done for you: `c8 00` → `0x00C8` → 200. Decode the other two fields.

> [!check]- Answer & Why
>
> - Offset 2: `9c ff` → `0xFF9C`. The top bit is 1, so as signed it is 65436 − 65536 = **−100**.
> - Offset 4: `41 00` → the string **`"A"`**.
>
> The word is reordered *before* you apply two's complement, because the sign bit lives in the most significant byte, at offset +1. The string is not reordered.

### First-Principles Mechanism & Misconceptions

#### Why an order convention must exist

Addresses name single bytes. A 4-byte value therefore covers 4 addresses, and the hardware needs a fixed rule linking each address to a significance. The writer and the reader of the data must use the same rule.

Little-endian's rule is neat: **offset $i$ carries weight $256^i$**. The least significant byte of a value is at the starting address, whatever the width.

So if you read fewer bytes from the same starting address, you get the low part of the value. For $k$ bytes you get $V \bmod 2^{8k}$, the same truncation you met with wraparound.

Boundary conditions:

- A single byte has no endianness.
- A string is a series of separate 1-byte items, so it stays in reading order.
- In a list of numbers, bytes are reordered **inside** each number. The numbers keep their order. Words `0x0102`, `0x0304` become `02 01 04 03`.
- Bytes carry no type labels. You need a layout description, or evidence from how a program uses them.

#### Misconception 1: "The first byte is the most significant"

> [!question] Predict  
> What unsigned dword do the little-endian bytes `01 00 00 00` represent?

> [!check]- Answer & Why  
> **Refute:** the answer is 1. An answer of 16777216 (`0x01000000`) treats the first byte as most significant, which is the big-endian reading.
>
> 
>
```bash
printf '\x01\x00\x00\x00' | od -A n -t u4               # this machine's order: 1
printf '\x01\x00\x00\x00' | od -A n --endian=big -t u4  # forced big-endian: 16777216
```
>
> **Repair:** attach weights by offset before reading: +0 is ×1, +1 is ×256, +2 is ×65536, +3 is ×16777216.

#### Misconception 2: "Little-endian reverses the bits"

> [!question] Predict  
> A classmate stores `0x12345678` as `1E 6A 2C 48`, with every bit in reverse order. What is wrong?

> [!check]- Answer & Why  
> **Refute:** the correct bytes are `78 56 34 12`. Byte `78` stays `0111 1000`. It does not become `0001 1110` (`1E`).
>
> **Why:** the byte is the smallest unit with an address. Endianness only decides which address each **whole byte** gets. It never rearranges the 8 bits or the 2 hex digits inside one.
>
> **Repair:** cut the hex number into pairs, then reorder the pairs as unbroken tiles.

### Contrasting Cases

#### Case A: four identical bytes, four readings

The bytes are `41 42 43 00`.

| Read as | Result |
| --- | --- |
| NUL-terminated string | `"ABC"` |
| One little-endian dword | `0x00434241` = 4407873 |
| One big-endian dword | `0x41424300` = 1094861568 |
| Two little-endian words | `0x4241` = 16961, then `0x0043` = 67 |

Big-endian is not just theoretical. Multi-byte fields in Internet protocol headers use it, which is why it is also called **network byte order**.

#### Case B: text `"1234"` versus number 1234

| What is stored | Bytes |
| --- | --- |
| NUL-terminated string `"1234"` | `31 32 33 34 00` |
| Word holding the number 1234 (`0x04D2`) | `d2 04` |

The string stores one code per printed digit. The number stores its binary value.

#### Case C (non-example): a dump grouped into words

```bash
printf 'Hi' | od -A n -t x1   # bytes in address order: 48 69
printf 'Hi' | od -A n -t x2   # one 16-bit NUMBER: 6948
```

The second command has not changed any data. It read two bytes as a little-endian word and printed that number with its most significant digits first. Before decoding any dump, check whether it shows **bytes or grouped numbers**.

#### Case D: x86-32 versus x86-64

An address is itself a number, so it can be stored in memory. A stored address is called a **pointer**.

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Byte order | little-endian | little-endian |
| Pointer size | 4 bytes | 8 bytes |
| Example address | `0x0804A010` | `0x0000000000402010` |
| Bytes in memory | `10 a0 04 08` | `10 20 40 00 00 00 00 00` |

The ordering rule is the same; the width of an address differs. Windows on x86 is little-endian too, because byte order here comes from the processor, not the operating system.

### Exit Check (Unassisted Production)

Answer each one on paper before opening it.

> [!question] 1. Mechanism recall  
> A little-endian dword $V$ starts at address $A$. Why does reading only the byte at $A$ give $V \bmod 256$?

> [!check]- Answer & Why  
> The byte at offset 0 has weight $256^0 = 1$ and holds bits 7..0. Every other byte has a weight that is a multiple of 256, so those bytes make up exactly the part that $\bmod\ 256$ discards.

> [!question] 2. Discrimination  
> Which byte sequence is `0x00C0FFEE` stored as a little-endian dword?
>
> - (a) `00 c0 ff ee`
> - (b) `ee ff c0 00`
> - (c) `ee ff 0c 00`
> - (d) `77 ff 03 00`

> [!check]- Answer & Why  
> **(b).** Option (a) is big-endian. Option (c) swaps the two hex digits inside one byte. Option (d) reverses the bits inside each byte. Only (b) moves whole, unchanged bytes.

> [!question] 3. Novel transfer: decode a lab record  
> This is a made-up record format.
>
| Offset | Field |
| --- | --- |
| `0x00` | NUL-terminated tag |
| `0x04` | count: unsigned word, **big-endian** |
| `0x06` | flags: word, little-endian |
| `0x08` | total: unsigned qword, little-endian |
| `0x10` | NUL-terminated name |
>
> 
>
```text
00000000  50 4b 54 00 01 02 05 80 00 e4 0b 54 02 00 00 00
00000010  6c 61 62 2d 31 00
```
>
> Give all five values. For flags, also list which bits are 1.

> [!check]- Answer & Why
>
> - Tag: **`"PKT"`**. It ends at the `00` at offset 3.
> - Count: `01 02` → `0x0102` = **258**. The field is big-endian, so the first byte is most significant.
> - Flags: `05 80` → **`0x8005`**, with bits **15, 2 and 0** set.
> - Total: `00 e4 0b 54 02 00 00 00` → `0x00000002540BE400` = **10000000000**. This is too large for a dword.
> - Name: `6c 61 62 2d 31 00` → **`"lab-1"`** (`2d` is the hyphen).
>
> The trap is applying one byte order to everything. The layout description decides each field.

> [!question] 4. Authoring  
> Write a `printf` command that emits the signed word −300 in little-endian order, followed by the NUL-terminated string `ok`. Then write an `od` command that shows the bytes with a text column.

> [!check]- Answer & Why
>
> 
>
```bash
printf '\xd4\xfe\x6f\x6b\x00' | od -A x -t x1z
```
>
> 65536 − 300 = 65236 = `0xFED4`, stored as `d4 fe`. The letters are `6f 6b`, in reading order, followed by `00`.
>
> To check the number alone:
>
> 
>
```bash
printf '\xd4\xfe\x6f\x6b\x00' | od -A n -N 2 -t d2
```
>
> `-N 2` reads only two bytes, and `d2` reads them as a signed word.

> [!question] 5. Spiral link: hex, binary and masks  
> The bytes are `68 49 00`. Write the first two in binary, XOR each with `0x20`, and give the resulting string.

> [!check]- Answer & Why
>
> - `68` = `0110 1000` → XOR `0010 0000` → `0100 1000` = `48` = `H`
> - `49` = `0100 1001` → XOR `0010 0000` → `0110 1001` = `69` = `i`
>
> The result is **`"Hi"`**. Upper-case and lower-case ASCII letters differ only in bit 5, so toggling that bit switches case. Apply this to letters only, and leave the NUL unchanged.

### Retention Anchors

**Primitives**

- Memory is a numbered array of bytes: one address, one byte.
- A multi-byte value is named by its lowest address.
- Little-endian: low byte at the low address. Big-endian: high byte at the low address.
- A NUL-terminated string of length $L$ occupies $L+1$ bytes.

**Causal edges**

- Addresses name bytes → multi-byte values need a byte-order rule.
- Little-endian offset $i$ → weight $256^i$.
- Same starting address, fewer bytes → the low part of the value.
- Same bytes, different layout description → different meaning.

**Refuted misconceptions**

- ✗ "The lowest address holds the most significant byte." On x86 it holds the least significant byte.
- ✗ "Little-endian reverses bits or hex digits." It orders whole bytes.
- ✗ "Strings are stored backwards." Their characters stay in reading order.
