## Memory as addressed bytes: buffers, offsets, and header layouts

### Advance Organizer

Chapter 0 builds the machine-side vocabulary that every later chapter relies on. You have bytes (it01), bitwise tools for picking bits apart (it02), and the fact that a number wider than one byte is stored as consecutive bytes, with network byte order (big-endian) putting the most significant byte first (it03). This unit puts those pieces to work on the first practical question of networking: **a packet is sitting in memory as a pile of bytes, so how does a program find "the length" or "the id" inside it?**

The answer is by position, and the rest of the course reuses it. Every header you meet later is read this way.

The header in this unit is a **toy** layout invented for teaching, not a real one.

Three ideas are new here:

1. **Address and offset:** how a single byte in memory is named, and how a position inside a buffer is named.
2. **Fixed header:** named fields at fixed offsets and widths.
3. **Variable-length payload:** data that follows the header, whose size is not fixed.

### Entry Prediction

> [!question] Entry Prediction  
> Here is a packet's 13 bytes, in hex: `02 41 00 05 00 00 01 F4 10 20 30 40 50`.
>
> A friend says: "The 3rd and 4th bytes hold a 16-bit length in network byte order. It counts the bytes that come after the first eight."
>
> Commit to two answers before reading on. (1) What number is the length? (2) Is the friend's description consistent with this buffer?
>
> > [!check]- Answer & Why  
> > (1) The 3rd and 4th bytes are `00 05`. In big-endian the first byte is the more significant one, so the value is $0 \times 256 + 5 = 5$.
> >
> > (2) Yes. After the first eight bytes, $13 - 8 = 5$ bytes remain, which matches the length.
> >
> > The slippery word is "3rd". Counting from 1, the 3rd byte is the one numbered 2 when you count from 0. The model below makes that counting precise, because the table you will use always counts from 0.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a hallway of numbered lockers

Picture a long hallway of lockers numbered 0, 1, 2, and so on. Each locker holds exactly one byte. Computer memory works the same way: a long row of byte-sized slots, each with a number called its **address**. Addresses are usually written in hex.

A **buffer** is a run of neighboring slots set aside to hold some data. For us, one buffer holds one packet.

To point at a byte inside the buffer, we use its **offset**: how many steps it sits from the buffer's first slot. The first byte is 0 steps away, so it has offset 0.

Suppose the buffer starts at address `0x1000`. The byte at offset 3 lives at `0x1000 + 3 = 0x1003`. If the buffer lands somewhere else, say `0x5A20`, offset 3 is now at `0x5A23`, but "offset 3" still names the same byte of the packet.

$$
\text{address of a byte} = \text{buffer start address} + \text{offset}
$$

This is why layouts are written in offsets and never in addresses.

#### Representational: the buffer with its field table

```
(svg_diagram)
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 186" width="100%" role="img" aria-labelledby="t13">  
<title id="t13">(svg_diagram) A 13-byte buffer with offsets 0 to 12. Offsets 0 to 7 are the fixed header: type, version and flags sharing one byte, length, and id. Offsets 8 to 12 are the payload.</title>  
<g font-family="monospace" fill="currentColor" text-anchor="middle">  
<text x="40" y="14" font-size="11" text-anchor="start">offset = steps from the first byte of the buffer</text>  
<text x="60" y="34" font-size="12">0</text><text x="100" y="34" font-size="12">1</text><text x="140" y="34" font-size="12">2</text><text x="180" y="34" font-size="12">3</text><text x="220" y="34" font-size="12">4</text><text x="260" y="34" font-size="12">5</text><text x="300" y="34" font-size="12">6</text><text x="340" y="34" font-size="12">7</text><text x="380" y="34" font-size="12">8</text><text x="420" y="34" font-size="12">9</text><text x="460" y="34" font-size="12">10</text><text x="500" y="34" font-size="12">11</text><text x="540" y="34" font-size="12">12</text>  
<g fill="none" stroke="currentColor" stroke-opacity="0.7">  
<rect x="40" y="42" width="40" height="34" /><rect x="80" y="42" width="40" height="34" /><rect x="120" y="42" width="40" height="34" /><rect x="160" y="42" width="40" height="34" /><rect x="200" y="42" width="40" height="34" /><rect x="240" y="42" width="40" height="34" /><rect x="280" y="42" width="40" height="34" /><rect x="320" y="42" width="40" height="34" /><rect x="360" y="42" width="40" height="34" /><rect x="400" y="42" width="40" height="34" /><rect x="440" y="42" width="40" height="34" /><rect x="480" y="42" width="40" height="34" /><rect x="520" y="42" width="40" height="34" />  
<line x1="100" y1="42" x2="100" y2="76" stroke-dasharray="3 3" />  
</g>  
<text x="60" y="64" font-size="14">02</text><text x="100" y="64" font-size="14">41</text><text x="140" y="64" font-size="14">00</text><text x="180" y="64" font-size="14">05</text><text x="220" y="64" font-size="14">00</text><text x="260" y="64" font-size="14">00</text><text x="300" y="64" font-size="14">01</text><text x="340" y="64" font-size="14">F4</text><text x="380" y="64" font-size="14">10</text><text x="420" y="64" font-size="14">20</text><text x="460" y="64" font-size="14">30</text><text x="500" y="64" font-size="14">40</text><text x="540" y="64" font-size="14">50</text>  
<rect x="40" y="84" width="40" height="12" fill="`#3b82f6`" fill-opacity="0.3" stroke="`#3b82f6`" />  
<rect x="80" y="84" width="20" height="12" fill="`#8b5cf6`" fill-opacity="0.35" stroke="`#8b5cf6`" />  
<rect x="100" y="84" width="20" height="12" fill="`#8b5cf6`" fill-opacity="0.2" stroke="`#8b5cf6`" />  
<rect x="120" y="84" width="80" height="12" fill="`#3b82f6`" fill-opacity="0.3" stroke="`#3b82f6`" />  
<rect x="200" y="84" width="160" height="12" fill="`#3b82f6`" fill-opacity="0.3" stroke="`#3b82f6`" />  
<rect x="360" y="84" width="200" height="12" fill="`#f59e0b`" fill-opacity="0.3" stroke="`#f59e0b`" />  
<text x="60" y="112" font-size="11">type</text>  
<text x="90" y="112" font-size="10">ver</text><text x="110" y="124" font-size="10">flg</text>  
<text x="160" y="112" font-size="11">length</text>  
<text x="280" y="112" font-size="11">id</text>  
<text x="460" y="112" font-size="11">payload</text>  
<path d="M40 136 V144 H358 V136" fill="none" stroke="currentColor" />  
<path d="M362 136 V144 H560 V136" fill="none" stroke="currentColor" />  
<text x="199" y="162" font-size="11">header: offsets 0-7</text>  
<text x="199" y="176" font-size="11">8 bytes, always</text>  
<text x="461" y="162" font-size="11">payload: offsets 8-12</text>  
<text x="461" y="176" font-size="11">5 bytes = the value in length</text>  
</g>  
</svg>

Blue marks whole-byte fields. Purple marks two fields sharing offset 1, split by the dashed line. Amber marks the payload. The same layout as a table:

| Offset | Width (bytes) | Name | How to extract |
| --- | --- | --- | --- |
| 0 | 1 | `type` | the byte itself |
| 1 | 1 | `ver` (high 4 bits), `flags` (low 4 bits) | shift and mask |
| 2 | 2 | `length` | big-endian unsigned integer |
| 4 | 4 | `id` | big-endian unsigned integer |
| 8 | `length` | payload | the next `length` bytes |

#### Abstract: the invariant rules

1. A field is a triple (offset, width, name). It occupies offsets $\text{offset}$ through $\text{offset} + \text{width} - 1$.
2. In a header with no gaps, each field starts where the previous one ended: $\text{offset}_{k+1} = \text{offset}_k + \text{width}_k$.
3. Header size is the sum of the widths. It is also the offset of the first payload byte.
4. The payload occupies offsets $\text{header size}$ through $\text{header size} + \text{length} - 1$. The first byte after it is at $\text{header size} + \text{length}$.
5. A multi-byte field is read in the byte order the layout names. Here that is big-endian.

#### Worked example: decode the dump by hand

Buffer: `02 41 00 05 00 00 01 F4 10 20 30 40 50`, offsets 0 to 12.

1. **Label each byte with its offset, counting from 0.** The table speaks only in offsets, so this is the only way to connect table rows to bytes.
2. **`type` (offset 0, width 1).** The field is the single byte `02`, so `type = 2`. Byte order does not matter for a one-byte field. It only matters when a value spans several bytes.
3. **Offset 1 holds two fields.** `0x41` is `0100 0001`. For `ver`, shifting right by 4 moves the high four bits into the low place, giving `0000 0100`, so `ver = 4`. For `flags`, the mask `0x0F` (`0000 1111`) zeroes the high four bits and keeps the low four, so `flags = 1`.
4. **`length` (offset 2, width 2).** The bytes are `00 05`. Big-endian puts the first byte in the more significant place, which is worth $2^8 = 256$ per unit. So $0 \times 256 + 5 = 5$.
5. **`id` (offset 4, width 4).** The bytes are `00 00 01 F4`. This is $1 \times 256 + 244 = 500$, because `0xF4` is $15 \times 16 + 4 = 244$.
6. **Find the payload.** The header size is $1 + 1 + 2 + 4 = 8$, so the payload starts at offset 8. With `length = 5` it covers offsets 8 to 12, and the first byte past it is offset 13. The payload bytes are `10 20 30 40 50`.
7. **Sanity check.** The buffer holds 13 bytes, and $8 + 5 = 13$.

The same steps as code. In Python, `buf[i]` is the byte at offset `i`, as a number from 0 to 255:

```python
def parse(buf):
    ptype   = buf[0]
    version = buf[1] >> 4
    flags   = buf[1] & 0x0F
    length  = (buf[2] << 8) | buf[3]
    # ident and payload: you complete these in Faded Example 3
```

For `length`, `buf[2] << 8` multiplies by $2^8$. The `|` then fills the empty low eight bits with `buf[3]`.

#### Faded Example 1: partly done for you

> [!question] Faded Example 1  
> Same table. Buffer: `03 21 00 02 00 00 00 2A 7F 80`. Already done: `type = 3` and `length = 2`. Find `ver`, `flags`, `id`, and the offsets and bytes of the payload. Does the buffer size agree?
>
> > [!check]- Answer & Why  
> > `0x21` is `0010 0001`, so `ver = 2` (the high nibble) and `flags = 1` (the low nibble). Bytes 4 to 7 are `00 00 00 2A`, so `id = 0x2A = 42`. The header is 8 bytes, so the payload starts at offset 8 and covers offsets 8 to 9: `7F 80`. The buffer has 10 bytes, and $8 + 2 = 10$, so it agrees.

#### Faded Example 2: only the table given

> [!question] Faded Example 2  
> Same table. Decode every field of `05 A2 00 04 00 00 02 01 11 22 33 44` and check the size.
>
> > [!check]- Answer & Why  
> > `type = 5`. `0xA2` is `1010 0010`, so `ver = 0xA = 10` and `flags = 2`. Note that a 4-bit field can hold up to 15, and one hex digit is exactly four bits, so the split is visible in the hex. `length = 4`. `id = 0x00000201 = 2 \times 256 + 1 = 513`. The payload is offsets 8 to 11: `11 22 33 44`. The buffer has 12 bytes, and $8 + 4 = 12$.

#### Faded Example 3: finish the code

> [!question] Faded Example 3  
> Fill the blanks in the remaining lines of `parse`. In Python, `buf[a : b]` gives the bytes from offset `a` up to but not including offset `b`.
>
> 
>
```python
    ident   = (buf[4] << ___) | (buf[5] << ___) | (buf[6] << ___) | buf[7]
    payload = buf[___ : ___ + length]
```
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> >     ident   = (buf[4] << 24) | (buf[5] << 16) | (buf[6] << 8) | buf[7]
> >     payload = buf[8 : 8 + length]
> > ```
> >
> > In big-endian the byte at offset 4 is the most significant of four. It sits three bytes above the least significant one, so it shifts by $3 \times 8 = 24$ bits, and the next two shift by 16 and 8. The payload starts at the header size, 8. The slice end $8 + \text{length}$ is exclusive, so the slice has exactly `length` bytes.

#### Run it in a terminal

Save your finished function in `parse_toy.py`, then add these lines at the bottom (note that `payload.hex(" ")` prints each byte as two hex digits):

```python
buf = bytes([0x02,0x41,0x00,0x05,0x00,0x00,0x01,0xF4,0x10,0x20,0x30,0x40,0x50])
ptype, version, flags, length, ident, payload = parse(buf)
print(ptype, version, flags, length, ident, payload.hex(" "))
```

Add `return ptype, version, flags, length, ident, payload` as the last line of `parse`, then run `python3 parse_toy.py`.

> [!question] Predict the output  
> What single line should the script print?
>
> > [!check]- Answer & Why  
> > `2 4 1 5 500 10 20 30 40 50`. These are exactly the values you derived by hand: `type 2`, `ver 4`, `flags 1`, `length 5`, `id 500`, then the five payload bytes. If your output differs, compare each field against steps 2 to 6 of the worked example to find which line is wrong.

### First-Principles Mechanism & Misconceptions

#### Why fixed offsets work

Because every header field has a fixed width, field $k$'s offset is the sum of the widths before it. That sum is computed once, in advance, and never depends on the data. A parser can jump straight to any field without reading the fields before it.

The variable-length part goes last for the same reason. If it sat in the middle, the offsets of everything after it would depend on a value found in the data, and you would have to read the length before you could locate later fields. Putting it last means nothing needs a position after it. The header also carries the one number, `length`, that sizes the payload.

#### Boundary conditions

| Situation | What happens | Check |
| --- | --- | --- |
| Buffer shorter than 8 bytes | Reading `buf[7]` fails with an error | `len(buf) >= 8` |
| Buffer shorter than $8 + \text{length}$ | The slice silently returns fewer bytes, with no error | `len(buf) >= 8 + length` |
| `length` is 0 | A valid, empty payload | none needed |
| `length` read in the wrong byte order | `00 05` becomes `0x0500 = 1280`, and $8 + 1280 = 1288$ is far beyond 13 bytes | compare against `len(buf)` |

The second row is the dangerous one. A missing check there does not crash, it just produces a wrong answer.

#### Misconception 1: "A packet is a structured object on the wire"

> [!question] Predict  
> Two programmers hold the same 13 bytes. Programmer A uses the table above. Programmer B uses this table instead: offset 0, width 4, `a`, big-endian; offset 4, width 4, `b`, big-endian; then 5 trailing bytes. Is there any byte in the dump that says which table is correct?
>
> > [!check]- Answer & Why  
> > No. Under Table B, `a = 0x02410005 = 37,814,277` and `b = 0x000001F4 = 500`. Both readings are valid arithmetic. The buffer contains only numbers from 0 to 255. It carries no field names, no field boundaries, and no marker saying which table applies.

**Repair.** A packet in memory is a plain buffer of bytes. Its meaning comes from a field table that the sender and receiver both hold, written in a specification and built into each side's parser. The structure is in the table and the parsing code, never in the bytes.

#### Misconception 2: "Fields always fall on whole-byte boundaries"

> [!question] Predict  
> In the table, offset 1 holds `0x41`. Is that one field or two? How could you tell from the hex alone?
>
> > [!check]- Answer & Why  
> > It is two fields, `ver` and `flags`, four bits each. In hex, one digit is exactly four bits, so `4` and `1` are separate values. Reading the whole byte as one number (`0x41 = 65`) would produce something no field is defined to mean.

**Repair.** The table's width is in whole bytes, but a byte can be split into smaller fields by bit position. Extract them with the tools from it02: a shift to move the field down to bit 0, then a mask to cut off anything above it. For the high nibble, `b >> 4` is enough. For the low nibble, `b & 0x0F`. Real headers do this too. For example, the first byte of an IPv4 header commonly shows as `45` in hex: version 4 in the high nibble, and a second small number, 5, in the low nibble. What that second number counts is a later unit's business.

### Contrasting Cases

|  | Case A: TOY8 header | Case B: same bytes, Table B | Case C: header with a sub-byte pair | Non-example: variable field in the middle |
| --- | --- | --- | --- | --- |
| Layout | `type`, `ver`/`flags`, `length`, `id`, payload | two 32-bit numbers, then a tail | a 1-bit field and a 7-bit field share offset 4 (used in the Exit Check) | offset 0 `n` (1 byte), then `blob` of `n` bytes, then a 2-byte `id` |
| Every field's offset known before seeing data? | Yes | Yes | Yes | **No.** `id` is at offset $1 + n$, which depends on the data |
| Parser can jump straight to a field? | Yes | Yes | Yes | No. It must read `n` first |
| Reads of the same buffer agree? | Only with the same table | Different values from the same bytes | Only with the same table | The offset itself depends on the data |
| Verdict | fixed header | fixed header | fixed header with sub-byte fields | **not** a fixed header |

The first three are valid fixed headers. The fourth is the non-example, because it has fields whose offsets are not fixed.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> A header table lists fields by (offset, width), ending with a `length` field that sizes the payload. Explain how to compute (a) the offset of the first payload byte, (b) the offset just past the last payload byte, and (c) the minimum buffer size a valid packet needs.
>
> > [!check]- Answer & Why  
> > (a) The header size: the sum of all widths, which is the last field's offset plus its width. (b) $\text{header size} + \text{length}$. (c) The same value as (b), because the buffer must reach the end of the payload. This works because each field starts exactly where the previous one ended, so the payload starts exactly where the header ends.

> [!question] Discrimination  
> Reader A decodes bytes `00 05` at offset 2 as a length and gets 5. Reader B decodes the same bytes as little-endian and gets 1280. The buffer has 13 bytes. Which reading is consistent with a 13-byte buffer, and what does that tell you to do in a parser?
>
> > [!check]- Answer & Why  
> > Reader A. With 5, the packet needs $8 + 5 = 13$ bytes, which matches. With 1280 the packet would need 1288 bytes. Always compare the declared size to `len(buf)`. A wrong byte order or a corrupt length does not crash a slice, it silently truncates, so the explicit check is what catches it.

> [!question] Novel transfer  
> From a blank file, write a parser for this new 8-byte header, then decode `00 0A 00 14 83 07 00 03 AA BB CC` with it.
>
| Offset | Width | Name | Notes |
| --- | --- | --- | --- |
| 0 | 2 | `src` | big-endian |
| 2 | 2 | `dst` | big-endian |
| 4 | 1 | `urgent` (top bit), `count` (low 7 bits) |  |
| 5 | 1 | `kind` |  |
| 6 | 2 | `size` | big-endian, payload length |
>
> The payload follows the header.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```python
> > def parse(buf):
> >     src     = (buf[0] << 8) | buf[1]
> >     dst     = (buf[2] << 8) | buf[3]
> >     urgent  = buf[4] >> 7
> >     count   = buf[4] & 0x7F
> >     kind    = buf[5]
> >     size    = (buf[6] << 8) | buf[7]
> >     payload = buf[8 : 8 + size]
> >     return src, dst, urgent, count, kind, size, payload
> > ```
> >
> > Widths sum to $2+2+1+1+2 = 8$, so the payload starts at offset 8. Decoding gives `src = 10`, `dst = 20`, `kind = 7`, `size = 3`. Byte 4 is `0x83 = 1000 0011`, so `urgent = 1` (shift right by 7) and `count = 3` (mask `0x7F` keeps the low 7 bits). The payload is offsets 8 to 10: `AA BB CC`. The buffer has 11 bytes, and $8 + 3 = 11$.

> [!question] Spiral link to ch00.it02 (bitwise operations and masks)  
> For a byte `b`, which expression extracts bits 6 to 4 (a 3-bit field), and what does it give for `b = 0x83`?
>
> > [!check]- Answer & Why  
> > `(b >> 4) & 0x07`. The shift moves bit 4 down to bit 0, and the mask `0x07` (`0000 0111`) keeps only the low three bits. For `0x83 = 1000 0011`, shifting right by 4 gives `0000 1000`, and masking gives `0000 0000`, so the answer is 0. The top bit is dropped by the mask, which is why this field's value is 0 even though the byte looks large.

### Retention Anchors

**Lean primitives**

- Memory is a row of numbered byte slots. A byte's number is its **address**.
- A buffer is a run of neighboring slots. A position inside it is an **offset**, counted from 0.
- $\text{address} = \text{buffer start} + \text{offset}$.
- A field is (offset, width, name). A header is a list of fields. A payload follows it.

**Causal edges**

- Fixed widths mean every field's offset is a sum computed in advance, so a parser can jump straight to any field.
- The variable-length payload goes last so no later field's position depends on the data.
- The header's `length` tells the parser where the payload ends: $\text{header size} + \text{length}$.
- Sub-byte fields use shift and mask from it02. One hex digit is one nibble.

**Refuted misconceptions**

- A packet is not a structured object on the wire. It is a buffer of bytes interpreted under a field table that both ends hold.
- Fields do not always fall on whole bytes. A byte can hold several fields split by bit position.
- "The 3rd byte" is offset 2. Count from 0.
