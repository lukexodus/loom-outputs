## LSM Reads: Newest Wins, Filters Skip

### Advance Organizer

**Goal.** Given a key, trace where an LSM storage engine looks for it, what it answers, and how many disk block reads it spends. You will also build a tiny Bloom filter by hand and explain why that filter cannot help a range read.

**Applies when.** The data lives in one memtable plus several SSTables, and the request is either a *point read* (one exact key, `get(47)`) or a *range read* (all keys from 40 to 70).

**Prerequisites, one line each.**

- *ch05.it07:* Writes go to the write log and the memtable. A full memtable is flushed into a new immutable sorted file (an SSTable), and a delete is stored as a tombstone marker.
- *ch00.it06:* Binary search halves a sorted list to find a key, merging combines sorted lists in one pass, and a hash function turns a key into a bucket number.

**Three new ideas.**

1. **Newest-to-oldest lookup:** the order in which places are searched, and the rule for stopping.
2. **Bloom filter:** a tiny in-RAM summary per file that can say "definitely not here" without touching disk.
3. **Sparse block index:** a small in-RAM table that points to the one block of a file worth reading.

**One new word.** An entry is *stale* when a newer entry for the same key has replaced it.

**Cost rule.** We count only *block reads* from disk, each one a random fixed-size transfer. The memtable, the filters and the sparse indexes live in RAM, so we treat them as free.

#### Running example (newest to oldest)

| Rank | Place | Entries (key → value, sorted) |
| --- | --- | --- |
| 1 (newest) | Memtable (RAM) | 31 → 7, 58 → ✗ (tombstone) |
| 2 | SSTable S3 | 14 → 3, 31 → 9, 47 → 2 |
| 3 | SSTable S2 | 23 → 4, 47 → 8, 85 → 1 |
| 4 (oldest) | SSTable S1 | 12 → 6, 58 → 5, 69 → 0 |

This state came from a history: 58 was written as 5 (S1) and later deleted. 47 was written as 8 (S2) and later updated to 2 (S3). 31 was written as 9 (S3) and later updated to 7 (memtable).

---

> [!question] Entry Prediction  
> Using the running example, decide your answers before opening the key.
>
> 1. `get(47)`: what value does the engine return?
> 2. `get(58)`: what does it return?
> 3. `get(90)`: key 90 was never written. With no shortcuts, how many of the four places must be searched before the engine can say "not found", and how many block reads is that?

> [!check]- Answer & Why
>
> 1. **2, not 8.** Both S3 and S2 contain 47, but S3 was flushed later, so its entry is the newer write. The entry in S2 is stale.
> 2. **Deleted (not found), not 5.** S1 still holds 58 → 5, but the memtable holds a tombstone written after it. A file containing the key does not mean the file holds the current answer.
> 3. **All four places, which costs 3 block reads** (one per SSTable; the memtable is RAM). The only proof that a key is absent is having looked everywhere it could be. A missing key is the most expensive lookup, and the Bloom filter below exists to fix that.

---

### Conceptual Why + Worked Example

#### Why 1: files are never edited, so one key can live in several places

An SSTable is immutable. To change 47 from 8 to 2, the engine cannot reopen the old file and fix the entry. It writes a new entry `47 → 2` into the memtable, which is later flushed to a *newer* file. The old `47 → 8` stays where it was. A delete works the same way: a tombstone is a new entry placed on top, and the old value stays underneath.

So the rule is **newest-to-oldest lookup**:

1. Check the memtable first.
2. Then check SSTables from most recently flushed to oldest.
3. **The first entry you meet, whether a value or a tombstone, is the current truth. Stop there.**

Stopping is safe because everything further down was written earlier, so it can only be older than what you hold. Finding the key somewhere is not enough, because the entry may be stale. Recency decides, not whether a file happens to contain the key.

#### Why 2: a missing key is expensive, so add a Bloom filter

A **Bloom filter** is a row of bits (switches that are 0 or 1), kept in RAM, one row per SSTable. It is built once, when the file is written.

Our toy uses **10 bits** (positions 0–9) and **two hash functions** for two-digit keys:

- $h_1(k)$ = the units digit of $k$
- $h_2(k)$ = the tens digit of $k$

**Build:** start with all zeros. For every key in the file, set bit $h_1(k)$ and bit $h_2(k)$ to 1.

**Ask about key $k$:** compute its two positions.

- If **any** of those bits is 0, the answer is **"no"**: definitely not in this file.
- If **both** are 1, the answer is **"maybe"**.

**Why "no" is never wrong.** Every key stored in the file set its own bits to 1 during the build, and the file never changes, so those bits never go back to 0. A stored key therefore always finds all its bits at 1. Seeing a 0 proves the key was never added.

**Why "maybe" can be wrong.** Different keys can set bits that together cover a probe key's positions. A "maybe" for an absent key is a *false positive*. Compare this with the hash bucket from ch00.it06. A bucket stores the actual keys, so a collision can be sorted out by comparing them. A filter stores only bits, so it cannot tell, which is the price of being tiny.

(The toy hash functions are deliberately weak. Keys 18 and 81 always set the same two bits. Real filters mix every bit of the key.)

#### Why 3: a "maybe" still has to find the right block

A file is stored as fixed-size blocks, say 4 KiB, with keys in sorted order. A **sparse block index** holds one entry per block: the *first key in that block* and the block's byte offset. It is "sparse" because it has one entry per block, not one per key.

Lookup rule: binary search the index for the **largest first-key that is $\le$ the target**. Read that one block and binary search inside it. Sorted order guarantees that if the key is in the file at all, it is in that block.

#### Representational view: the read path

```mermaid
flowchart TD
    A["get(key)"] --> B{"Entry in memtable?"}
    B -- yes --> R["Answer: value, or deleted if tombstone. STOP"]
    B -- no --> C["Take next SSTable, newest first"]
    C --> D{"Filter bits all 1?"}
    D -- "no: skip file, 0 disk reads" --> E{"Older files left?"}
    D -- maybe --> F["Sparse index picks one block"]
    F --> G["Read block (1 disk read), binary search"]
    G --> H{"Key in block?"}
    H -- yes --> R
    H -- "no: false alarm" --> E
    E -- yes --> C
    E -- no --> N["Answer: not found. STOP"]
```

#### Worked Example A: build S3's filter by hand

S3 holds keys 14, 31, 47. Each row sets two bits, and a bit that is already 1 stays 1.

| Step | Key | $h_1$ (units) | $h_2$ (tens) | Array after |
| --- | --- | --- | --- | --- |
| start | – | – | – | `0000000000` |
| 1 | 14 | 4 | 1 | `0100100000` |
| 2 | 31 | 1 (already 1) | 3 | `0101100000` |
| 3 | 47 | 7 | 4 (already 1) | `0101100100` |

The same procedure gives all three filters (position ruler on top):

```
position:  0123456789
S3 filter: 0101100100    keys 14, 31, 47  -> bits {1,3,4,7}
S2 filter: 0011110110    keys 23, 47, 85  -> bits {2,3,4,5,7,8}
S1 filter: 0110011011    keys 12, 58, 69  -> bits {1,2,5,6,8,9}
```

#### Worked Example B: four traces

**`get(47)`**

1. Memtable has only 31 and 58, so there is no entry. (RAM, free.)
2. S3 filter: $h_1=7$, $h_2=4$. Bits 7 and 4 of `0101100100` are both 1, so "maybe". We cannot skip, so we must look.
3. Sparse index leads to the one block, which we read (**1 read**). Binary search finds `47 → 2`.
4. First entry found, so **answer 2, stop**. S2's stale `47 → 8` is never touched.

**`get(58)`**

1. Memtable holds a tombstone for 58, so the **answer is "deleted"**, and we stop with **0 reads**. S1's `58 → 5` is stale and never read.

**`get(69)`**

1. Memtable: no entry.
2. S3: $h_1=9$. Bit 9 of `0101100100` is 0, so "no". Skip.
3. S2: bit 9 of `0011110110` is 0, so "no". Skip.
4. S1: bits 9 and 6 of `0110011011` are both 1, so "maybe". Read the block (**1 read**) and find `69 → 0`.

Without filters this lookup costs 3 reads. With them it costs 1.

**`get(87)`** (never written)

1. Memtable: no entry.
2. S3: $h_1=7$, $h_2=8$. Bit 7 is 1 but bit 8 is 0, so "no". Skip.
3. S2: bit 7 is 1 and bit 8 is 1, so "maybe". The 7 came from key 47 and the 8 from key 85. Read the block (**1 read**). Binary search finds no 87, a *false alarm*, so move on.
4. S1: bit 7 is 0, so "no". Skip.
5. **Not found**, at the price of 1 wasted read. The answer is still correct.

Bonus: `get(90)` has $h_1=0$. Bit 0 is 0 in all three filters, so all three files are skipped. That is 0 reads for the lookup that cost 3 in the Entry Prediction.

#### Worked Example C: zoom into one file's sparse index

Take a larger file of 4 blocks of 4 KiB each. Its sparse index is:

| First key in block | Byte offset |
| --- | --- |
| 10 | 0 |
| 34 | 4096 |
| 58 | 8192 |
| 81 | 12288 |

- **Lookup 63.** The largest first-key $\le 63$ is 58, so read the 4096 bytes at offset 8192. Keys 58 up to just under 81 live there, so 63 is in this block or nowhere in the file. Binary search inside the block finishes the job.
- **Lookup 5.** It is smaller than the first key, 10, so the file cannot hold it. **0 reads.**

**Sizing.** With ~100-byte entries, a 4 KiB block holds about 40 entries. A 100 MiB file has $100 \times 1024 / 4 = 25{,}600$ blocks, so the index needs 25,600 entries instead of about a million. Binary search over them takes about 15 halvings, since $2^{14} = 16{,}384 < 25{,}600 \le 2^{15}$. All of that is RAM work. After that comes one random block read, so any key in a 100 MiB file costs **one** disk read.

---

### Faded Example

> [!question] Faded 1: build a filter and probe it  
> A new file S5 holds keys 26 and 63. Same 10 bits, same $h_1$ (units digit) and $h_2$ (tens digit).
>
> - Key 26: $h_1=6$, $h_2=2$. Array after: `0010001000` *(given)*
> - Key 63: $h_1=$ ___, $h_2=$ ___. Final array: ___
> - Probe 36: bits ___ and ___ → verdict ___. Is 36 in S5?
> - Probe 41: bits ___ and ___ → verdict ___.

> [!check]- Answer & Why
>
> - Key 63: $h_1=3$, $h_2=6$. Bit 6 is already 1 and bit 3 becomes 1, so the final array is **`0011001000`** (bits {2,3,6}).
> - Probe 36: $h_1=6$, $h_2=3$. Both bits are 1, so **"maybe"**, but 36 is **not** in S5. It is a false positive, because 36 is 63 with its digits swapped and so lands on the same two positions.
> - Probe 41: $h_1=1$, $h_2=4$. Bit 1 is 0, so **"no"**, which is definitive.
>
> The lesson is that "maybe" only means the bits are covered, and it says nothing about whether the key is present.

> [!question] Faded 2: trace `get(12)` on the running example
>
> - Memtable: no entry. *(given)*
> - S3: $h_1=2$, $h_2=1$. Bit 2 of `0101100100` is 0, so "no", skip. *(given)*
> - S2: bits ___ and ___ of `0011110110` → verdict ___.
> - S1: bits ___ and ___ of `0110011011` → verdict ___. If "maybe", what does the block read find?
> - Total block reads: ___

> [!check]- Answer & Why
>
> - S2: bit 2 is 1 and bit 1 is 0 → **"no"**, skip. One 0 is enough to rule the file out.
> - S1: bits 2 and 1 are both 1 → **"maybe"**. The block read finds `12 → 6`, so the answer is **6**.
> - Total: **1 block read.** Key 12 exists only in the oldest file, which is the case where newest-first searching alone would pay 3 reads.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | Consequence |
| --- | --- | --- |
| Filter says "no" | Never wrong | Skip the file safely |
| Filter says "maybe" | May be a false positive | A wasted read at worst; the answer stays correct |
| Filter mostly 1s (S2 has 6 of 10 set) | More false "maybes" | Cost rises, correctness doesn't. Real filters use about 10 bits per key with ~7 hash functions, giving roughly a 1% false-positive rate |
| Filter or sparse index not held in RAM | Each check becomes its own disk read | The savings disappear |
| Tombstone met first | It is an entry like any other | Stop and answer "deleted" |
| Many files | More filter checks and more chances for a false alarm | The next unit covers keeping the pile short |

**Why filters are never "edited".** If deleting 58 cleared its bits in S1's filter, those bits might also be the only evidence for another key, producing a wrong "no", the one error a filter must never make. So S1's filter keeps saying "maybe" for 58. That is harmless, because the memtable tombstone stops the search before S1 is consulted.

#### Range reads: the filter cannot help

A filter answers "is this exact key here?". Hashing scatters neighbors: in our toy, 40 sets bits {0,4} and 41 sets {1,4}, so nothing about the filter reflects "something between 40 and 41". To ask about a range you would have to probe every possible key in it. Variants that help with prefixes or ranges exist, but they are different structures from the ordinary filter here.

A range read opens every source whose key span overlaps the range, finds the start in each with its sparse index, reads forward sequentially, and **merges the sorted streams** (the merge from ch00.it06). When equal keys appear, the newest source wins, and a tombstone hides everything older.

**Trace: keys 40 to 70.** All three files overlap the range.

| Stream | Entries in range |
| --- | --- |
| Memtable | 58 ✗ |
| S3 | 47 → 2 |
| S2 | 47 → 8 |
| S1 | 58 → 5, 69 → 0 |

Merged in key order:

- **47:** S3 (2) is newer than S2 (8), so 47 → 2.
- **58:** the memtable tombstone beats S1's 5, so nothing is emitted.
- **69:** only S1 has it, so 69 → 0.

Result: `47 → 2, 69 → 0`.

---

### Exit Check (Unassisted Problem & Transfer)

New engine, same 10-bit filters with $h_1$ = units digit and $h_2$ = tens digit.

| Rank | Place | Entries |
| --- | --- | --- |
| 1 (newest) | Memtable | 40 → ✗ (tombstone), 63 → 2 |
| 2 | F2 | 18 → 4, 40 → 9, 63 → 7 |
| 3 (oldest) | F1 | 25 → 1, 40 → 6, 81 → 3 |

> [!question] Problem 1 (unassisted)  
> (a) Build the filter arrays for F2 and F1.  
> (b) Trace `get(25)`, `get(81)`, `get(40)` and `get(99)`. For each, give the verdict at every place you consult, the final answer, and the block reads spent.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```
position:  0123456789
F2 filter: 1101101010    keys 18, 40, 63 -> bits {8,1,0,4,3,6}
F1 filter: 1110110010    keys 25, 40, 81 -> bits {5,2,0,4,1,8}
```
>
> **(b)**
>
> - `get(25)`: memtable has no entry. F2: bits 5 and 2 → bit 5 is 0, so "no". F1: bits 5 and 2 are both 1, so "maybe", and the block read finds 25 → 1. **Answer 1, 1 read.**
> - `get(81)`: memtable has no entry. F2: bits 1 and 8 are both 1, so "maybe" (18 has the same digits swapped). The read finds no 81, so it is a false alarm. F1: bits 1 and 8 are 1, so "maybe", and the read finds 81 → 3. **Answer 3, 2 reads (1 wasted).**
> - `get(40)`: the memtable tombstone is the newest entry. **Deleted, 0 reads.** F2's 9 and F1's 6 are stale.
> - `get(99)`: bit 9 is 0 in both filters, so both files are skipped. **Not found, 0 reads.**
>
> Total with filters is 3 reads. Without filters it would be 6 (2 + 2 + 0 + 2).

> [!question] Problem 2 (transfer)  
> (a) Run a range read for keys 20 to 50 on the same engine. What is the result, which sources are opened, and are the filters used?  
> (b) A teammate says: "F2's filter said 'maybe' for 81, so 81's current value is in F2." Name two mistakes.  
> (c) A file's sparse index is (10 → 0), (34 → 4096), (58 → 8192), (81 → 12288). Which byte offset is read for keys 34, 95 and 9?

> [!check]- Answer & Why  
> **(a)** In range: the memtable has 40 ✗, F2 has 40 → 9, and F1 has 25 → 1 and 40 → 6. Both files' spans overlap the range, so both are opened. The merge gives 25 → 1 (no newer entry exists), and 40 is hidden by the memtable tombstone. **Result: `25 → 1`.** The filters are not used, because they answer only exact-key questions. The sparse indexes locate each file's starting block.  
> **(b)** First, "maybe" does not mean present: F2 does not hold 81, which is a false positive. Second, even a file that does hold a key may be stale. Recency order decides, and here the real entry is in the older F1.  
> **(c)**
>
> - **34 → offset 4096.** The rule is "largest first-key $\le$ target", and 34 equals a first-key.
> - **95 → offset 12288.** It is past every first-key, so it can only be in the last block. The block must be read to find out, and the key may not be in it.
> - **9 → no read.** It is smaller than the first key, 10, so the file cannot hold it.

---

### Retention Anchors

**Decision triggers**

- **Point read:** memtable, then files newest to oldest. At each file go filter → sparse index → one block.
- **"No" means skip. "Maybe" means look. A value or tombstone found means stop.**
- **Range read:** ignore the filters, open every overlapping source, merge, newest wins, tombstone hides.

**Invariants**

- A Bloom "no" is never wrong. A "maybe" can be.
- Age of the entry decides the answer. Which files contain the key does not.
- A file costs at most one block read per point lookup, and only when its filter says "maybe".

**Error traps**

- Treating "maybe" as "present" (`get(87)`, probe 36).
- Returning the first file that contains the key without checking newer places (`get(47)`, `get(58)`).
- Searching oldest-first, or reading past a tombstone into older files.
- Off-by-one in the sparse index: the rule is "largest first-key $\le$ target", not "$<$".
- Expecting a filter to speed up a range read, or clearing bits to "delete" a key.

**Spiral links (ch00.it06):** binary search runs twice per file (over the sparse index, then inside the block). The range read is the merge of sorted lists. The filter is a hash table that has given up storing keys in return for tiny size.

**Next.** Flushes keep adding files, and each extra file means more filter checks and more chances for a false alarm. The next unit (ch05.it09) looks at how engines keep that pile under control.
