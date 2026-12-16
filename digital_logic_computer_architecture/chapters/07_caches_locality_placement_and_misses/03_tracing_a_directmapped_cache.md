## Tracing a Direct-Mapped Cache

### Advance Organizer

**Goal.** Given a list of memory addresses in order (a **trace**), you will decide for each one whether the cache already has the byte, and keep a table of what the cache holds. You will also build the circuit that makes that decision.

**What you already have:**

- **Blocks and address fields:** memory is copied into the cache one block at a time, and an address splits into **tag** (high bits), **index** (middle bits) and **offset** (low bits).
- **Multiplexers and decoders:** a multiplexer passes one of several inputs through, and a decoder turns on exactly one of several outputs, each chosen by select bits.
- **Registers and register files:** registers store bits, a read port picks one register by number, and a write enable controls which register loads new bits.

**Four words for this unit:**

| Word | Meaning |
| --- | --- |
| **Line** | One storage slot in the cache that can hold one block |
| **Hit** | The requested byte is already in the cache |
| **Miss** | It is not, so its block must be copied from memory |
| **Fill** | Copying that block into a line |

**When this procedure applies.** The cache is **direct-mapped**, meaning each memory block is allowed in exactly one line, the one named by its index. All accesses here are one-byte reads.

**Our example cache** has 8-bit addresses, 4 lines and 4 bytes per block. So the offset is 2 bits, the index is 2 bits, and the tag is the remaining 4 bits.

| Address | Tag (bits 7–4) | Index (bits 3–2) | Offset (bits 1–0) |
| --- | --- | --- | --- |
| `0x24` | `0010` = 2 | `01` = line 1 | `00` = byte 0 |

Shortcut for this cache only: the first hex digit is the tag.

> [!question] Entry Prediction  
> The cache starts empty. It reads `0x14`, then `0x54`, then `0x14` again. There are four lines and only two different blocks. How many of the three reads are hits?

> [!check]- Answer & Why  
> **Zero hits.** Both addresses have index `01`, so both blocks must use line 1. `0x14` has tag 1 and `0x54` has tag 5.
>
> The second read replaces the first block, so the third read misses. Lines 0, 2 and 3 stay empty the whole time, because neither block is allowed to use them.
>
> If you predicted one hit, you probably assumed a new block can go in any free line. It cannot.

---

### Conceptual Why + Worked Example

#### Why each line stores more than data

Many blocks share each line. The blocks starting at `0x04`, `0x14`, `0x24`, and so on all have index `01`. So a line must record **which** of them it currently holds. Each line therefore stores three things:

| Field | Question it answers |
| --- | --- |
| **Valid bit** | Has this line been filled with real data? (1 = yes) |
| **Stored tag** | Which of the competing blocks is here? |
| **Data block** | What are its 4 bytes? |

The index is not stored, because the line's position already tells you it.

The valid bit is needed because storage always holds *some* bit pattern, even before anything useful has been put there. Reset clears every valid bit to 0, which marks all lines as empty.

#### The procedure

1. **Split** the address into tag, index and offset.
2. **Go** to the line named by the index. Look at no other line.
3. **Test:** it is a hit only if the valid bit is 1 **and** the stored tag equals the address tag.
4. **On a miss, fill** that line: copy in the block, store the new tag, set valid to 1. If the line was already valid, its old block is thrown out. That is an **eviction**.

#### Worked trace

In the line columns, a number is the stored tag of a valid line, and `–` means the valid bit is 0. Each row shows the cache **after** the access.

| # | Address | Tag, index, offset | Test | Result | L0 | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x24` | 2, 1, 0 | L1 not valid | miss | – | **2** | – | – |
| 2 | `0x26` | 2, 1, 2 | valid, 2 = 2 | **hit** | – | 2 | – | – |
| 3 | `0x30` | 3, 0, 0 | L0 not valid | miss | **3** | 2 | – | – |
| 4 | `0x64` | 6, 1, 0 | valid, 2 ≠ 6 | miss, evict | 3 | **6** | – | – |
| 5 | `0x25` | 2, 1, 1 | valid, 6 ≠ 2 | miss, evict | 3 | **2** | – | – |
| 6 | `0x33` | 3, 0, 3 | valid, 3 = 3 | **hit** | 3 | 2 | – | – |

**Why each step goes this way:**

1. Line 1 is empty, so this must miss. The fill brings in all of `0x24`–`0x27`, not just the one byte.
2. `0x26` was never requested, but it arrived with that block. This is spatial locality paying off.
3. A different index means a different line, so line 1 is left alone.
4. Line 1 is valid but holds tag 2. The index matches and the tag does not, so it is a miss. Block `0x24`–`0x27` is evicted.
5. `0x25` was in the cache after step 1, but step 4 removed it. Fetching it again evicts `0x64`–`0x67`.
6. Line 0 was not disturbed by the fight over line 1.

**Total:** 2 hits, 4 misses, 2 evictions. Steps 4 and 5 show **two blocks fighting over one line** while lines 2 and 3 sit empty.

To name an evicted block, rebuild its first address from the **old** tag, the line number, and offset `00`. At step 4 that is `0010 01 00` = `0x24`.

#### From the table to a circuit

Each part of the procedure is hardware you have already met.

```mermaid
flowchart TD
    A["8-bit address"] --> T["Tag: bits 7 to 4"]
    A --> I["Index: bits 3 to 2"]
    A --> O["Offset: bits 1 to 0"]
    I --> D["2-to-4 decoder"]
    D -->|"selects one line"| S["4 lines, each with valid bit, tag, 4 data bytes"]
    S -->|"stored tag"| X["4 XOR gates"]
    T -->|"address tag"| X
    X -->|"difference bits"| N["4-input NOR: 1 if tags are equal"]
    N --> H["AND gate: output is HIT"]
    S -->|"valid bit"| H
    S -->|"4 data bytes"| M["4-to-1 byte multiplexer"]
    O --> M
    M --> B["Selected byte, usable only if HIT is 1"]
    H --> B
```

**Decoder.** The index turns on one of four select signals. Each line's stored bits are ANDed with its select signal, and the four results are ORed together. Only the chosen line gets through, just like a register-file read port.

**Comparator.** XOR outputs 1 where two bits differ. NOR outputs 1 only when all its inputs are 0, meaning no bit differs.

| Stored tag | Address tag | XOR result | NOR (equal?) |
| --- | --- | --- | --- |
| `0010` | `0010` | `0000` | 1 |
| `0010` | `0110` | `0100` | 0 |

The second row is step 4 of the trace.

**Byte multiplexer.** The offset picks one of the 4 bytes. The offset plays no part in deciding hit or miss.

**Fill.** When a missed block arrives from memory, the same decoder output serves as that line's write enable, so only one line loads.

---

### Faded Example

Use the same cache, starting empty again. Rows 1 and 2 are done. Finish rows 3 to 7.

> [!question] Fill in the missing entries
>
| # | Address | Tag, index, offset | Result | Evicted block | L0 | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x48` | 4, 2, 0 | miss | none | – | – | 4 | – |
| 2 | `0x4A` | 4, 2, 2 | hit | none | – | – | 4 | – |
| 3 | `0x5C` | 5, 3, 0 | ? | ? | ? | ? | ? | ? |
| 4 | `0x88` | 8, 2, 0 | ? | ? | ? | ? | ? | ? |
| 5 | `0x49` | ? | ? | ? | ? | ? | ? | ? |
| 6 | `0x5F` | ? | ? | ? | ? | ? | ? | ? |
| 7 | `0x44` | ? | ? | ? | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| # | Address | Tag, index, offset | Result | Evicted block | L0 | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | `0x5C` | 5, 3, 0 | miss | none | – | – | 4 | 5 |
| 4 | `0x88` | 8, 2, 0 | miss | `0x48`–`0x4B` | – | – | 8 | 5 |
| 5 | `0x49` | 4, 2, 1 | miss | `0x88`–`0x8B` | – | – | 4 | 5 |
| 6 | `0x5F` | 5, 3, 3 | hit | none | – | – | 4 | 5 |
| 7 | `0x44` | 4, 1, 0 | miss | none | – | 4 | 4 | 5 |
>
> - **Row 3:** line 3 was empty. Filling an empty line evicts nothing.
> - **Row 4:** line 2 is valid with tag 4, not 8, so the old block leaves.
> - **Row 5:** the block evicted in row 4 is needed again.
> - **Row 6:** same block as `0x5C`, different offset.
> - **Row 7:** line 2 stores tag 4, but `0x44` must check line **1**, which is empty. A matching tag in another line counts for nothing.
>
> **Total:** 2 hits, 5 misses, 2 evictions.

---

### Boundary Conditions & Failure Modes

#### Two wrong rules to discard

**"A new block can go into any empty line."** In a direct-mapped cache the index fixes the line. Empty lines elsewhere cannot absorb a collision, as rows 4 and 5 of the worked trace showed.

**"The index matches, so it is a hit."** A matching index only tells you **where to look**. Every block that competes for that line has the same index. The valid bit and the tag decide the result.

#### Collisions depend on the cache's shape

Two addresses collide when they need the same line but belong to different blocks. You can find the line with division:

1. Block number = address ÷ block size, discarding the remainder.
2. Line number = the remainder after dividing the block number by the number of lines.

| Address | Block number | Line with 4 lines | Line with 8 lines |
| --- | --- | --- | --- |
| `0x24` (36) | 9 | 1 | 1 |
| `0x34` (52) | 13 | 1 | 5 |

These two collide with 4 lines but not with 8. If the number of lines or the block size changes, split every address again.

#### Where the one-lookup rule stops

A multi-byte read that crosses a block boundary needs two blocks. A 4-byte read starting at `0x26` covers `0x26`–`0x29`, so it needs a lookup for each of blocks `0x24` and `0x28`. An aligned 4-byte read in this cache stays inside one block.

This unit also leaves out what happens when a program **changes** data. The traces here are reads only.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening any answer.

> [!question] Problem 1: a new cache shape  
> A cache has **8 lines** and 4 bytes per block, with 8-bit addresses. It starts empty.
>
> (a) Trace `0x24`, `0x34`, `0x26`, `0x44`, `0x24`, `0x37`. Mark each hit, miss and eviction, and give the final valid lines.
>
> (b) State the decoder size, the number of XOR gates in the comparator, and the byte multiplexer size.

> [!check]- Answer & Why  
> Three index bits are needed to name 8 lines, so the split is 3 tag bits, 3 index bits and 2 offset bits. The hex-digit shortcut no longer works.
>
| Address | Bits (tag, index, offset) | Result |
| --- | --- | --- |
| `0x24` | `001 001 00` | miss, fill line 1 |
| `0x34` | `001 101 00` | miss, fill line 5 |
| `0x26` | `001 001 10` | hit |
| `0x44` | `010 001 00` | miss, evict `0x24`–`0x27` |
| `0x24` | `001 001 00` | miss, evict `0x44`–`0x47` |
| `0x37` | `001 101 11` | hit |
>
> **(a)** 2 hits, 4 misses, 2 evictions. At the end, line 1 holds tag 1 and line 5 holds tag 1. Equal tags in different lines are different blocks.
>
> **(b)** A 3-to-8 decoder, 3 XOR gates (followed by a 3-input NOR and an AND with the valid bit), and a 4-to-1 byte multiplexer. The multiplexer is unchanged because the block size is unchanged.

> [!question] Problem 2: transfer to a loop  
> Use the original 4-line cache, starting empty. Each array element is 1 byte. Array `A` starts at `0x40` and array `B` starts at `0x80`. The variables `i`, `x` and `y` stay in registers.
>
> 
>
```python
for i in range(4):
    x = A[i]
    y = B[i]
```
>
> (a) How many hits occur?
>
> (b) `B` is moved to start at `0x84`. How many hits occur now, and why?

> [!check]- Answer & Why  
> The trace alternates: `A[0]`, `B[0]`, `A[1]`, `B[1]`, and so on.
>
> **(a) Zero hits.** Every `A[i]` has tag 4, index 0. Every `B[i]` has tag 8, index 0. Each access evicts the block the next access to the other array will need. That gives 8 misses and 7 evictions (the first fill uses an empty line). The loop has spatial locality, but the cache never gets to use it.
>
> **(b) 6 hits out of 8, or 75%.** `B` now has index 1. `A[0]` and `B[0]` miss and fill two different lines. The other six accesses hit, with no evictions. The amount of data and the cache size did not change. Only the placement did.
>
> Using 8 lines would not fix case (a): block numbers 16 and 32 both leave remainder 0 when divided by 8.

> [!question] Problem 3: a broken design  
> A designer removes the valid bit from the original cache. Reset sets every stored tag and data byte to 0. The first access reads `0x09`, and memory holds the value 57 there. What does the cache return?

> [!check]- Answer & Why  
> **It returns 0, which is wrong.** `0x09` is `0000 10 01`, so its tag is 0 and its index is 2. Line 2 holds tag `0000` after reset, so the comparator reports equal and the circuit calls it a hit. Memory is never consulted.
>
> A tag of 0 is a legitimate tag, so it cannot also mean "empty". A separate valid bit, cleared at reset and ANDed with the comparator output, prevents this false hit.

---

### Retention Anchors

**Decision rule for every access:**

| What you find in the indexed line | Result | Action |
| --- | --- | --- |
| Valid = 0 | miss | fill, nothing evicted |
| Valid = 1, tags differ | miss | evict old block, fill |
| Valid = 1, tags equal | hit | pick the byte with the offset |

**Invariants (always true here):**

- A block can be in only one line.
- A line holds only one block at a time.
- HIT = valid AND (stored tag equals address tag).

**Error traps:**

- Putting a block in a free line that its index does not name.
- Calling it a hit because the index matches.
- Searching other lines for a matching tag.
- Reusing the old field widths after the cache's shape changes.
- Forgetting that a fill brings in the whole block, including neighbors you have not asked for yet.

**Picture to keep:** two addresses fighting over one line while the line next to it stays empty. The next unit changes the placement rule to deal with this.
