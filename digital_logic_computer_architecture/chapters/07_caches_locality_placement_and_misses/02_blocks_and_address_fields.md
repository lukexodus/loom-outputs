## Blocks and Address Fields

### Advance Organizer

**Goal.** Given a direct-mapped cache's geometry (address width, total cache size, block size), compute how many bits go to the *offset*, *index* and *tag*. Then split any address into those three fields. A direct-mapped cache gives each block of memory exactly one place to live. Every number here is a power of two.

**Refreshers (one line each).**

- *ch07.it01:* A cache is a small, fast memory near the processor. It pays off because programs reuse bytes they just touched (temporal locality) and touch the neighbors of bytes they just used (spatial locality).
- *ch00.it03:* $n$ bits name $2^n$ things, so naming $N$ things takes $\log_2 N$ bits. A binary number can be cut into a high field and a low field.
- *ch00.it04:* Memory is a row of numbered bytes, and an address is just a byte's number.

**New vocabulary (all defined below).** *Block*, *offset*, *line*, *index*, *tag*.

**When this applies.** Whenever you are asked "which part of this address does what?" for a direct-mapped cache. It assumes power-of-two sizes and treats an address as a plain number.

> [!question] Entry Prediction  
> A processor uses 8-bit addresses. Its cache holds 64 bytes, arranged as 4 slots of 16 bytes each. The program reads the byte at address `0x37`, and the cache doesn't yet contain it (this situation is called a *miss*).
>
> **(a)** How many bytes does the memory system bring into the cache, and which ones?
>
> **(b)** Later, a loop reads `0x00`, `0x10`, `0x20` and `0x30`. A designer proposes choosing the slot number from the **top 2 bits** of the address. Which slots do these four reads use? What goes wrong?

> [!check]- Answer & Why  
> **(a)** 16 bytes, `0x30` through `0x3F`, not just `0x37`. Reaching main memory is the slow part, and by spatial locality the neighbors are likely to be wanted next. So the hardware moves a whole aligned chunk per trip. Fetching one byte would waste the trip.
>
> **(b)** The top 2 bits of `0x00`, `0x10`, `0x20` and `0x30` are all `00`, so all four reads would pile onto slot 0 while slots 1–3 sit empty. Slots should be chosen by the 2 bits just *above* the position-within-block bits. Those bits are `00`, `01`, `10`, `11` for these four addresses, so they spread across all four slots. Both naive guesses fail for the same reason: they ignore how the address splits by role.

### Conceptual Why + Worked Example

#### Concrete picture: memory cut into blocks

Cut the 256-byte memory into aligned chunks of 16 bytes. Each chunk is a **block**. Block 0 is bytes `0x00`–`0x0F`, block 1 is `0x10`–`0x1F`, and so on, giving $256 / 16 = 16$ blocks. The cache has room for $64 / 16 = 4$ blocks. Each of its 4 slots is called a **line**.

In a direct-mapped cache each block is assigned to one fixed line. The rule is "block number mod 4", so blocks go round-robin:

| Line | Blocks that map to it | Their first addresses | Position among the 4 (the *tag*) |
| --- | --- | --- | --- |
| 0 | 0, 4, 8, 12 | `0x00`, `0x40`, `0x80`, `0xC0` | 0, 1, 2, 3 |
| 1 | 1, 5, 9, 13 | `0x10`, `0x50`, `0x90`, `0xD0` | 0, 1, 2, 3 |
| 2 | 2, 6, 10, 14 | `0x20`, `0x60`, `0xA0`, `0xE0` | 0, 1, 2, 3 |
| 3 | 3, 7, 11, 15 | `0x30`, `0x70`, `0xB0`, `0xF0` | 0, 1, 2, 3 |

Two facts fall out of the table:

- Consecutive blocks land on consecutive lines. A sequential walk through memory therefore uses all four lines, which is the answer to part (b) above.
- Each line is shared by 4 blocks. Something must say *which* of the 4 a given address belongs to.

#### Why the address splits in this order

An 8-bit address must answer three questions, and each question gets one field of bits:

1. **Offset (lowest bits):** which byte *inside* the block? 16 positions need $\log_2 16 = 4$ bits.
2. **Index (the next bits up):** which *line* does this block go to? 4 lines need $\log_2 4 = 2$ bits.
3. **Tag (all remaining top bits):** which of the blocks sharing that line is this? $8 - 2 - 4 = 2$ bits, matching the 4 blocks per line. What the cache does with the tag is the next unit's job.

The index sits *just above* the offset, not at the top. Dividing by 16 is the same as dropping the 4 offset bits. That leaves the block number, and "block number mod 4" is simply the block number's low 2 bits. The tag is what's left over: block number divided by 4.

```svg_diagram
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 170" role="img" aria-label="(svg_diagram) Address 0xB7 split into tag, index and offset fields">
  <title>(svg_diagram) 8-bit address 0xB7 = 1011 0111 split into tag (bits 7-6), index (bits 5-4), offset (bits 3-0)</title>
  <rect width="520" height="170" fill="#ffffff" />
  <g font-family="sans-serif" font-size="13" fill="#222" text-anchor="middle">
    <text x="64" y="22">7</text><text x="120" y="22">6</text><text x="176" y="22">5</text><text x="232" y="22">4</text>
    <text x="288" y="22">3</text><text x="344" y="22">2</text><text x="400" y="22">1</text><text x="456" y="22">0</text>
    <rect x="36" y="30" width="112" height="40" fill="#e8e3f5" stroke="#555" />
    <rect x="148" y="30" width="112" height="40" fill="#dcecf7" stroke="#555" />
    <rect x="260" y="30" width="224" height="40" fill="#e5f2e0" stroke="#555" />
    <line x1="92" y1="30" x2="92" y2="70" stroke="#999" />
    <line x1="204" y1="30" x2="204" y2="70" stroke="#999" />
    <line x1="316" y1="30" x2="316" y2="70" stroke="#999" />
    <line x1="372" y1="30" x2="372" y2="70" stroke="#999" />
    <line x1="428" y1="30" x2="428" y2="70" stroke="#999" />
    <text x="64" y="57" font-size="16">1</text><text x="120" y="57" font-size="16">0</text>
    <text x="176" y="57" font-size="16">1</text><text x="232" y="57" font-size="16">1</text>
    <text x="288" y="57" font-size="16">0</text><text x="344" y="57" font-size="16">1</text>
    <text x="400" y="57" font-size="16">1</text><text x="456" y="57" font-size="16">1</text>
    <line x1="40" y1="78" x2="144" y2="78" stroke="#555" />
    <line x1="152" y1="78" x2="256" y2="78" stroke="#555" />
    <line x1="264" y1="78" x2="480" y2="78" stroke="#555" />
    <text x="92" y="97">Tag = 10 = 2</text>
    <text x="204" y="97">Index = 11 = 3</text>
    <text x="372" y="97">Offset = 0111 = 7</text>
    <text x="92" y="114" font-size="11">which of 4 blocks</text>
    <text x="204" y="114" font-size="11">which line</text>
    <text x="372" y="114" font-size="11">which byte inside block</text>
    <line x1="36" y1="128" x2="260" y2="128" stroke="#555" />
    <text x="148" y="146">Block number = 1011 = 11</text>
    <text x="148" y="162" font-size="11">(everything left of the offset)</text>
  </g>
</svg>
```

#### Worked example: split `0xB7`

Geometry: 8-bit addresses, 64-byte cache, 16-byte blocks.

1. **Offset width.** The block size is 16 bytes, and $16 = 2^4$, so the offset is **4 bits**. This uses the "bits needed to name $N$ items" idea from ch00.it03. *The offset depends only on block size.*
2. **Number of lines.** $64 / 16 = 4$ lines, so the index is $\log_2 4 =$ **2 bits**. *Here the total cache size enters, because it decides how many blocks fit.*
3. **Tag width.** $8 - 2 - 4 =$ **2 bits**. *The tag is whatever bits remain, so the three widths always add up to the address width.*
4. **Binary.** `0xB7` is `B` = `1011` and `7` = `0111`, giving `1011 0111`.
5. **Slice from the right.** Offset = low 4 bits = `0111` = 7. Index = next 2 bits = `11` = 3. Tag = remaining 2 bits = `10` = 2. *We slice from the right because the offset and index widths are fixed by the hardware, and the tag takes what is left.*
6. **Verify with arithmetic.** $183 = 11 \times 16 + 7$, so the block number is 11 and the offset is 7. Then $11 = 2 \times 4 + 3$, so the tag is 2 and the line is 3. ✓
7. **What moves.** Block 11 is `0xB0`–`0xBF`, so all 16 bytes arrive. The requested byte is the one at position 7 within them. *The fetch is the whole block, as in the Entry Prediction.*

Sanity check: $2^2$ tags $\times\ 2^2$ lines $\times\ 2^4$ bytes $= 256 = 2^8$. Every address has exactly one (tag, index, offset) label.

#### The general procedure

| Step | Rule |
| --- | --- |
| 1 | $\text{offset bits} = \log_2(\text{block size})$ |
| 2 | $\text{index bits} = \log_2(\text{cache size} / \text{block size})$ |
| 3 | $\text{tag bits} = \text{address bits} - \text{index bits} - \text{offset bits}$ |
| 4 | Write the address in binary, padded to the full width |
| 5 | Slice right to left: offset, then index, then tag |
| 6 | Verify: block number $= \lfloor \text{address} / \text{block size} \rfloor$, and index $=$ block number mod number of lines |

### Faded Example

> [!question] Faded Example A: same geometry, you slice  
> Same cache as above (8-bit addresses, 64-byte cache, 16-byte blocks), so the widths are tag 2, index 2, offset 4. Split address `0x6D`.
>
> 1. Binary: `0110 1101`
> 2. Offset = ____ (decimal)
> 3. Index = ____ (decimal)
> 4. Tag = ____ (decimal)
> 5. The block it belongs to covers addresses `0x__` through `0x__`.
> 6. Verify with division: $109 = __ \times 16 + __$.

> [!check]- Answer & Why
>
> - Offset: low 4 bits `1101` = **13**.
> - Index: next 2 bits `10` = **2**.
> - Tag: top 2 bits `01` = **1**.
> - Block: `0x60` through `0x6F` (the 16 bytes sharing everything but the offset).
> - Verify: $109 = 6 \times 16 + 13$. The block number is 6, and $6 = 1 \times 4 + 2$, so tag 1 and line 2. ✓
>
> This is the same slicing as the worked example. The only new work is doing it on your own bits.

> [!question] Faded Example B: new geometry, you derive the widths  
> 8-bit addresses, a **32-byte** cache, **8-byte** blocks. Split `0xD9`.
>
> 1. Offset bits: $8 = 2^3$, so **3 bits** (given).
> 2. Number of lines $= 32 / 8 =$ ____, so index bits = ____.
> 3. Tag bits $=$ ____.
> 4. `0xD9` in binary: ____
> 5. Offset = ____, index = ____, tag = ____.
> 6. The block covers `0x__` through `0x__`.

> [!check]- Answer & Why
>
> - Lines: $32 / 8 = 4$, so index = **2 bits**.
> - Tag: $8 - 2 - 3 =$ **3 bits**.
> - Binary: `1101 1001`.
> - Offset = low 3 bits `001` = **1**. Index = next 2 bits `11` = **3**. Tag = top 3 bits `110` = **6**.
> - Block: $217 = 27 \times 8 + 1$, so block 27 starts at $27 \times 8 = 216 =$ `0xD8` and ends at `0xDF`. Check: $27 = 6 \times 4 + 3$, so tag 6 and line 3. ✓
>
> Notice that the 3-bit offset cuts through the middle of the hex digit `9` (`1001`): its low 3 bits are offset and its top bit is index. Fields only line up with hex digits when the block size is 16 bytes, so convert to binary before slicing.

### Boundary Conditions & Failure Modes

| Situation | What happens | Response |
| --- | --- | --- |
| **Sizes not powers of two** (48-byte cache, 16-byte blocks → 3 lines) | 2 index bits can name 4 lines, not 3. "Take the low bits" no longer equals "mod 3", so bit slicing breaks. | This unit assumes powers of two. Real designs keep them so that slicing is free wiring. |
| **Block size of 1 byte** | Offset is 0 bits and each fetch brings one byte. | The procedure still works, but the cache gets no spatial-locality benefit. |
| **Cache as big as memory** (256 B cache, 16 B blocks) | 16 lines, so index = 4 bits and tag = $8 - 4 - 4 = 0$ bits. | A tag of 0 bits is legal. No two blocks share a line. |
| **Multi-byte word** | An aligned 4-byte word at `0xB4` lies entirely inside block `0xB0`–`0xBF`. A block size that is a multiple of the word size means alignment keeps a word from straddling blocks. | Unaligned accesses that cross a block boundary are outside this model. |
| **Fields vs. hex digits** | Fields line up with hex digits only by luck (16-byte blocks, 4-bit offset). | Always convert to binary. |
| **Address kinds** | Later in the course you will learn that the address a program uses and the address the memory system sees can differ. | Here they are the same plain number. |
| **Out of scope** | This unit only splits addresses. It does not say what the cache does when a line is already occupied, or how it knows whether it holds your byte. | That is the next unit, *Tracing a Direct-Mapped Cache*. |

Common slicing errors:

- Counting from the left instead of the right.
- Deriving offset bits from the cache size instead of the block size.
- Deriving index bits from the number of blocks in *memory* instead of lines in the *cache*.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (unassisted)  
> 8-bit addresses, a **64-byte** cache, **8-byte** blocks.
>
> **(a)** Give the offset, index and tag widths.
>
> **(b)** Split `0x9E` into offset, index and tag (decimal values), and give the first and last address of the block that gets loaded.
>
> **(c)** Split `0x5E` too. Compare it with `0x9E`. What do the two have in common, and what differs?

> [!check]- Answer & Why  
> **(a)** Offset: $8 = 2^3$ → **3 bits**. Lines: $64 / 8 = 8$ → index **3 bits**. Tag: $8 - 3 - 3 =$ **2 bits**.
>
> **(b)** `0x9E` = `1001 1110`. Offset = `110` = **6**. Index = `011` = **3**. Tag = `10` = **2**. Check: $158 = 19 \times 8 + 6$, and $19 = 2 \times 8 + 3$. ✓ The block is `0x98` ($19 \times 8 = 152$) through `0x9F`.
>
> **(c)** `0x5E` = `0101 1110`. Offset = `110` = 6, index = `011` = 3, tag = `01` = 1. (Check: $94 = 11 \times 8 + 6$ and $11 = 1 \times 8 + 3$. ✓) The two addresses have the same offset and the same index, so they map to the same line. Their tags differ (2 vs 1), so they belong to different blocks that share that line (`0x98`–`0x9F` and `0x58`–`0x5F`). This is the job of the tag: telling blocks apart when they share a line.

> [!question] Transfer (new address width)  
> A tiny machine has **10-bit** addresses, a **256-byte** direct-mapped cache and **32-byte** blocks.
>
> **(a)** Give the three field widths.
>
> **(b)** Split `0x2C5` (in binary, `10 1100 0101`).
>
> **(c)** A teammate says, "Reading `0x2C5` pulls just that one byte into the cache." Using your split, say how many bytes actually move and which ones.

> [!check]- Answer & Why  
> **(a)** Offset: $32 = 2^5$ → **5 bits**. Lines: $256 / 32 = 8$ → index **3 bits**. Tag: $10 - 3 - 5 =$ **2 bits**.
>
> **(b)** Bits `1 0 1 1 0 0 0 1 0 1`. Offset = low 5 bits `00101` = **5**. Index = next 3 bits `110` = **6**. Tag = top 2 bits `10` = **2**. Check: $709 = 22 \times 32 + 5$, and $22 = 2 \times 8 + 6$. ✓
>
> **(c)** The teammate is wrong. All **32 bytes** of block 22 move: `0x2C0` ($22 \times 32 = 704$) through `0x2DF`. The requested byte is just the one at offset 5 within the block. The unit's method applies unchanged to a new address width, because only the three width formulas change.

### Retention Anchors

**Decision triggers**

- You are asked what an address field means → compute the three widths from the geometry first (offset from block size, index from lines, tag by subtraction), *then* slice.
- You are about to read bits off a hex digit → stop and convert to binary first.

**Invariants**

- Top to bottom the order is **Tag | Index | Offset**.
- $\text{offset bits} + \text{index bits} + \text{tag bits} = \text{address bits}$.
- Block size $= 2^{\text{offset bits}}$ and number of lines $= 2^{\text{index bits}}$.
- Cache size enters *only* through the number of lines.
- A block is the aligned chunk that shares every bit except the offset.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The miss fetches only my byte." | The whole block moves, which pays off through spatial locality. |
| "The index comes from the top bits." | The index sits just above the offset. The top bits are the tag. |
| "Offset bits come from the cache size." | Offset bits come from the block size. |
| "Fields follow hex digits." | Only when the offset is 4 bits wide. Use binary. |

*Spiral link (ch00.it03):* This whole unit is the high-field/low-field idea from Powers of Two and Bit Fields, applied three times in a row.
