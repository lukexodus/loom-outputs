## Set Associativity and Replacement

### Advance Organizer

**Goal.** Given a cache's size, block size and arrangement, you will split each address into its fields and trace hits, misses and evictions by hand.

**Refresher (ch07.it03).** In a direct-mapped cache, the index picks exactly one place for a block, the valid bit and tag decide hit or miss, and a miss replaces whatever was there.

**When this applies.** Use this procedure when a block is allowed to sit in more than one place, so the hardware must *search* a few places and sometimes *choose* which block to throw out.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| **slot** | One place that holds one block, plus its valid bit and tag (often called a *line*) |
| **set** | A group of slots. The index picks one set |
| **way** | One slot position within a set: way 0, way 1, and so on |
| **associativity** | The number of ways in each set. "2-way" means 2 slots per set |
| **comparator** | A circuit that outputs 1 when two groups of bits are equal |
| **hit time** | The time the cache needs to deliver data on a hit |

**Running example.** The cache holds **64 bytes** of data in **16-byte blocks**, so it has 4 slots. Addresses are 8 bits, written in hex.

> [!question] Entry Prediction  
> The cache is direct-mapped. A program reads `0x00`, `0x40`, `0x00`, `0x40`.
>
> 1. How many hits occur?
> 2. Suppose you keep the same 4 slots but let each of these blocks live in either of **two** slots. How many hits now?
> 3. Does the number of index bits stay the same?

> [!check]- Answer & Why
>
> 1. **Zero hits.** Block number = address ÷ 16, so these are blocks 0 and 4. Both have remainder 0 when divided by 4, so both need slot 0. Each read evicts the block the next read wants, even though three slots sit empty.
> 2. **Two hits** (the third and fourth reads). The two blocks can now stay in the cache together.
> 3. **No.** Four slots grouped in pairs make only 2 groups. Naming 1 of 2 groups takes 1 bit, not 2.

---

### Conceptual Why + Worked Example

#### Concrete picture: the same four slots, regrouped

| Arrangement | Set 0 | Set 1 | Set 2 | Set 3 |
| --- | --- | --- | --- | --- |
| Direct-mapped (1 way) | 1 slot | 1 slot | 1 slot | 1 slot |
| 2-way | 2 slots | 2 slots |  |  |
| **Fully associative** (4 ways) | all 4 slots |  |  |  |

**Fully associative** is the extreme case: there is only one set, so a block may go in *any* slot. Nothing needs choosing by index, so there are **no index bits**.

Every row has 4 slots × 16 bytes = 64 bytes of data. Regrouping changes *where a block may go*, not *how much data fits*.

#### The field recipe

1. slots = capacity ÷ block size
2. sets = slots ÷ ways
3. offset bits = bits needed to name a byte in a block
4. index bits = bits needed to name a set
5. tag bits = address bits − index bits − offset bits

Apply it to address `0x40` = `0100 0000`:

| Arrangement | Sets | Tag | Index | Offset |
| --- | --- | --- | --- | --- |
| Direct-mapped | 4 | `01` | `00` | `0000` |
| 2-way | 2 | `010` | `0` | `0000` |
| Fully associative | 1 | `0100` | none | `0000` |

**Why the tag grows.** A bit that leaves the index no longer helps choose the set. Blocks that differ only in that bit can now land in the same set, so the tag must record it to tell them apart.

**Two traps to refute**

- *"Adding ways leaves the index width alone."* False at fixed capacity. Each doubling of ways halves the number of sets, removing **one index bit** and adding **one tag bit**.
- *"A 2-way 64-byte cache holds 128 bytes."* False. The stated size already counts every way: 2 sets × 2 ways × 16 bytes = 64 bytes.

#### How the hardware searches a set

Here is the 2-way lookup. The decoder (ch02.it01) uses the index to pick one set. Both ways are compared **at the same time**, and a multiplexer passes through the data from the way that matched.

```mermaid
flowchart LR
  A["Address: tag, index, offset"]
  A -->|index| D["Decoder picks one set"]
  D --> W0["Way 0 of set: valid, tag, data"]
  D --> W1["Way 1 of set: valid, tag, data"]
  A -->|tag| C0["Comparator 0, gated by valid"]
  A -->|tag| C1["Comparator 1, gated by valid"]
  W0 -->|stored tag| C0
  W1 -->|stored tag| C1
  C0 -->|match0| H["OR gives hit"]
  C1 -->|match1| H
  W0 -->|data| M["2-to-1 multiplexer"]
  W1 -->|data| M
  C1 -->|match1 is select| M
  M --> B["Byte selector"]
  A -->|offset| B
```

If `match1` is 1, the multiplexer passes way 1; otherwise it passes way 0. On a miss, `hit` is 0 and that output is ignored.

#### Which block leaves? Least-recently-used

When a set is full and a new block arrives, one block must go. **Least-recently-used (LRU)** replacement evicts the block *in that set* whose last use is furthest in the past.

The reason is temporal locality: a block used recently is a good bet to be used again soon. It is a bet, not a guarantee.

For each access:

1. Use the index to find the set.
2. Compare the tag with **every valid way** in that set.
3. **Hit:** mark that way as most recently used.
4. **Miss:** fill an empty way if there is one (lowest number first, our convention). Otherwise evict the LRU way. Mark the new block most recently used.

With 2 ways, one bit per set is enough to remember which way is LRU.

#### Worked Example: 2-way, 64 bytes, 16-byte blocks

Layout: **3 tag bits · 1 index bit · 4 offset bits**. Set contents are written as tags, `[way0, way1]`.

| # | Address | tag · index · offset | Set before | Result | Set after | LRU next |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x04` | `000·0·0100` | set 0: [–, –] | miss | [000, –] | way 1 empty |
| 2 | `0x40` | `010·0·0000` | set 0: [000, –] | miss | [000, 010] | way 0 |
| 3 | `0x0C` | `000·0·1100` | set 0: [000, 010] | **hit** | [000, 010] | way 1 |
| 4 | `0x80` | `100·0·0000` | set 0: [000, 010] | miss | [000, 100] | way 0 |
| 5 | `0x08` | `000·0·1000` | set 0: [000, 100] | **hit** | [000, 100] | way 1 |
| 6 | `0x40` | `010·0·0000` | set 0: [000, 100] | miss | [000, 010] | way 0 |
| 7 | `0x10` | `000·1·0000` | set 1: [–, –] | miss | [000, –] | way 1 empty |
| 8 | `0x00` | `000·0·0000` | set 0: [000, 010] | **hit** | [000, 010] | way 1 |

**Why each step goes that way**

- **Steps 1–2:** These are the colliding pair from the prediction. They now share set 0 and sit side by side.
- **Step 3:** `0x0C` is in the same block as `0x04`, only at a different offset. The hit makes way 1 the LRU.
- **Step 4:** The set is full, so tag `010` leaves. Tag `000` *arrived* first but was *used* more recently. LRU goes by use, not arrival.
- **Steps 5–6:** Using `000` again protects it, so `100` is evicted when `010` returns.
- **Step 7:** Tag `000` with index 1 is a different block from tag `000` with index 0. Each set keeps its own LRU record.
- **Step 8:** Set 0 still holds tag `000`, so this hits.

**Result: 3 hits out of 8.** A direct-mapped cache of the same size gets **0 hits**: blocks 0, 4 and 8 keep replacing one another in slot 0, and step 7 uses slot 1 for the first time.

---

### Faded Example

Make the same 64-byte cache **fully associative**. Track the tags in a list ordered from **least** recently used (left) to **most** recently used (right).

First fill in: offset bits = ___, index bits = ___, tag bits = ___. Then complete rows 6–8.

| # | Address | Tag (hex) | Result | Order after (LRU → newest) |
| --- | --- | --- | --- | --- |
| 1 | `0x00` | 0 | miss | 0 |
| 2 | `0x40` | 4 | miss | 0, 4 |
| 3 | `0x80` | 8 | miss | 0, 4, 8 |
| 4 | `0xC0` | C | miss | 0, 4, 8, C |
| 5 | `0x04` | 0 | hit | 4, 8, C, 0 |
| 6 | `0x10` | ___ | ___ | ___ |
| 7 | `0x48` | ___ | ___ | ___ |
| 8 | `0x0C` | ___ | ___ | ___ |

> [!question] Complete the blanks  
> Give the three field widths and rows 6–8. For each miss, name the evicted tag.

> [!check]- Answer & Why  
> **Fields:** offset 4, index 0, tag 4. There is one set, so there is nothing for an index to choose.
>
| # | Tag | Result | Order after | Why |
| --- | --- | --- | --- | --- |
| 6 | 1 | miss, evict 4 | 8, C, 0, 1 | All slots are full and 4 is leftmost |
| 7 | 4 | miss, evict 8 | C, 0, 1, 4 | 4 was just evicted, so it must be fetched again |
| 8 | 0 | hit | C, 1, 4, 0 | 0 moves to the newest end |
>
> Total: 2 hits out of 8. If you evicted tag 0 at step 6, you went by arrival order and forgot that the hit at step 5 refreshed it.

---

### Boundary Conditions & Failure Modes

#### More ways cost hardware and time

An N-way cache needs **N comparators** per lookup, plus wider logic to select the matching way's data. That selection sits on the path to the data, so it can lengthen the critical path and increase hit time.

At a more realistic size (32 KiB, 64-byte blocks, 32-bit addresses):

| Ways | Sets | Tag / index / offset | Comparators used per lookup |
| --- | --- | --- | --- |
| 1 | 512 | 17 / 9 / 6 | 1 |
| 4 | 128 | 19 / 7 / 6 | 4 |
| 8 | 64 | 20 / 6 / 6 | 8 |
| 512 (fully associative) | 1 | 26 / 0 / 6 | 512 |

Tracking exact LRU order also takes more bits and logic as ways increase, so real designs often only approximate it. An LRU trace may then differ from what such hardware does.

#### LRU can lose every time

Cycle through **one more block than a set holds**. Read blocks starting at `0x00`, `0x20`, `0x40`, then repeat, using our 64-byte cache. Call them blocks 0, 2 and 4.

| Access | 0 | 2 | 4 | 0 | 2 | 4 |
| --- | --- | --- | --- | --- | --- | --- |
| Direct-mapped | miss | miss | miss | miss | **hit** | miss |
| 2-way LRU | miss | miss | miss | miss | miss | miss |

In the 2-way cache all three blocks map to set 0. LRU always evicts exactly the block that will be needed next. The direct-mapped cache puts block 2 alone in slot 2, where it survives.

So **more ways do not guarantee more hits** for every trace.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either key.

> [!question] Exit Problem  
> A cache holds **128 bytes**, uses **16-byte blocks**, is **2-way** with LRU, and takes **8-bit addresses**.
>
> a. Give the number of sets and the tag, index and offset widths.  
> b. Trace: `0x00`, `0x40`, `0x00`, `0x80`, `0x50`, `0x00`, `0x40`, `0x88`. Mark each hit or miss and name any evicted block.  
> c. Repeat for a direct-mapped cache of the same size. Compare the results.

> [!check]- Answer & Why  
> **a.** 128 ÷ 16 = 8 slots, and 8 ÷ 2 = **4 sets**. Offset 4, index 2, tag 2.
>
> **b.** 2-way:
>
| Address | Set | Tag | Result | Set's tags after (LRU → newest) |
| --- | --- | --- | --- | --- |
| `0x00` | 0 | 00 | miss | 00 |
| `0x40` | 0 | 01 | miss | 00, 01 |
| `0x00` | 0 | 00 | hit | 01, 00 |
| `0x80` | 0 | 10 | miss, evict `0x40` block | 00, 10 |
| `0x50` | 1 | 01 | miss | 01 |
| `0x00` | 0 | 00 | hit | 10, 00 |
| `0x40` | 0 | 01 | miss, evict `0x80` block | 00, 01 |
| `0x88` | 0 | 10 | miss, evict `0x00` block | 01, 10 |
>
> **2 hits** (third and sixth accesses).
>
> **c.** Direct-mapped has 8 sets: offset 4, index 3, tag 1. `0x00` and `0x80` use slot 0, `0x40` uses slot 4, and `0x50` uses slot 5.
>
> In order: miss, miss, **hit**, miss (evicts `0x00`), miss, miss (evicts `0x80`), **hit**, miss (evicts `0x00`).
>
> Also **2 hits**, but different ones (third and seventh). With 8 slots, `0x00` and `0x40` never collided in the direct-mapped cache. Associativity helps only when it relieves competition that the trace actually creates.

> [!question] Transfer: From a Loop to a Design Choice  
> Arrays `A`, `B` and `C` each hold four 4-byte integers. They start at `0x00`, `0x40` and `0x80`.
>
> 
>
```python
for i in range(4):
    total += A[i] + B[i] + C[i]   # reads A[i], then B[i], then C[i]
```
>
> Count only the array reads. The cache starts empty, holds 64 bytes, uses 16-byte blocks and is 2-way with LRU.
>
> a. How many of the 12 reads hit?  
> b. Which helps: doubling capacity to 128 bytes while staying 2-way, or keeping 64 bytes and going 4-way?

> [!check]- Answer & Why  
> **a. Zero hits.** Each array is 16 bytes, so it fits in one block. The three blocks all map to set 0, which has only 2 ways. The reads cycle A, B, C, so LRU evicts the next one needed every time.
>
> **b. Going 4-way helps.** With 64 bytes and 4 ways there is one set holding all three blocks. The first 3 reads miss and the other **9 hit**.
>
> Doubling capacity while staying 2-way gives 4 sets and index bits 5–4. All three starting addresses have `00` in those bits, so they still share one 2-way set: **0 hits**. The problem was the number of places these particular blocks could go, not the total space.

---

### Retention Anchors

**Decision triggers**

- "Capacity" plus "N-way": compute **sets = capacity ÷ block size ÷ N** before splitting any address.
- Several busy blocks with the same index: check whether the set has enough ways for all of them.
- A full set on a miss: look at **last use**, within **that set only**.

**Invariants**

- capacity = sets × ways × block size
- address bits = tag + index + offset
- At fixed capacity and block size, doubling the ways means one less index bit, one more tag bit and the same offset.
- Direct-mapped is 1-way. Fully associative is one set with no index.

**Error traps**

- Keeping the old index width after changing associativity.
- Multiplying the stated capacity by the number of ways.
- Forgetting that a **hit** updates the LRU order.
- Evicting the oldest arrival instead of the least recently used.
- Assuming more ways must always give more hits.

**Connections.** ch07.it03 is the 1-way case of this procedure. The decoder and multiplexer from ch02.it01 are the parts that pick the set and the matching way. Next, you will sort misses by *why* they happened.
