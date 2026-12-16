## Writes: Write-Through, Write-Back, and Dirty Lines

### Advance Organizer

**Where we are.** Chapter 7 asks how a small, fast cache can stand in for a large, slow main memory. So far every trace has been about *loads*: finding a block, missing, and choosing a victim. Last unit (Set Associativity and Replacement) showed that a set can hold several ways, and that a rule such as LRU picks the **victim**, the line that gets thrown out to make room.

**The problem this unit solves.** A program also *stores*. A store changes data that exists in two places at once: the copy in the cache and the original in main memory. If the two copies disagree, which one is right, and when must the other catch up? The answer changes how much traffic reaches the slow memory.

**What you will be able to do.** Take a trace of mixed loads and stores, apply a write policy, and count how many writes reach main memory, including the ones hidden inside evictions.

**Connection to earlier work.**

- A cache line is the same kind of storage you met in the register file (ch03.it03). It holds a value, and it changes only when a write signal fires. This unit adds one more bit of state to each line, and that bit behaves like a tiny register: set on a store, cleared on a fill, otherwise holding its value.
- The traces use the direct-mapped cache from ch07.it03. Everything here applies unchanged to set-associative caches. The replacement rule picks the victim, and the policies below decide whether the victim must be saved.

> [!question] Entry Prediction  
> A cache already holds the block containing address `0x24`. A program stores a new value to `0x24` **ten times in a row** and touches nothing else. Predict how many times main memory receives a write during those ten stores under each rule:  
> (a) "every store is sent to memory immediately", and  
> (b) "a store changes only the cache, and memory is updated later".  
> Under rule (b), when does memory eventually learn the final value?

> [!check]- Answer & Why  
> (a) Ten writes, one per store. (b) Zero during the ten stores. Memory is updated only when the cached block is eventually evicted, with **one** write of the whole block carrying the final value. Rule (b) merges many stores into a single trip to memory, which is why it exists. The price is that memory is out of date until that eviction.

### Concrete-to-Abstract Model

**Two vocabulary items first.**

- **Stale** means out of date: a copy that no longer matches the newest value.
- **Main memory** is the big, slow memory behind the cache. One "memory write" in this unit is one trip that sends data to it.

**Two answers to "when does memory find out?"**

| Policy | What a store hit does | Is memory always up to date? |
| --- | --- | --- |
| **Write-through** | Updates the cache word **and** sends the write to memory right away | Yes |
| **Write-back** | Updates the cache word only, then marks the line **dirty** | No, memory is stale until the line is evicted |

A **dirty bit** is a new 1-bit field in each line. Dirty = 1 means "this line was changed after it came in, so memory's copy is stale." Dirty = 0 (a **clean** line) means "memory has the same data." A line now holds four fields:

| valid | dirty | tag | data (the block) |
| --- | --- | --- | --- |

Write-through does not need a dirty bit, because its lines are never ahead of memory.

**A second, separate choice: what does a store *miss* do?** Here **write-allocate** means "allocate (reserve) a cache line for this block." On a store miss it brings the block into the cache first and then performs the store as a hit. The alternative, **no-write-allocate**, skips the cache and writes the word straight to memory, leaving the cache untouched. The common pairings are write-back with write-allocate, and write-through with no-write-allocate. Other pairings are legal.

```mermaid
flowchart TD
  S["Store arrives"] --> H{"Valid and tag matches?"}
  H -->|"hit"| P{"Write policy"}
  P -->|"write-through"| T1["Update cache word AND write word to memory"]
  P -->|"write-back"| B1["Update cache word, set dirty = 1, memory untouched"]
  H -->|"miss"| A{"Write-allocate?"}
  A -->|"yes"| F["Pick victim. If victim dirty, write its block to memory. Read new block. Then redo as a hit"]
  A -->|"no"| M["Write word to memory only. Cache unchanged"]
```

**The invariant to remember:** *a dirty line holds the only up-to-date copy of its block.* Everything else follows from that:

- Evicting a dirty line without saving it would destroy the newest data, so it **must** be written to memory.
- Evicting a clean line destroys nothing, since memory already has the same data, so it is simply dropped.

### Worked → Faded Practice + Misconception Repair

**Setup (assumed for every trace here).** Addresses are 8 bits. Blocks are 16 bytes (4-bit offset). The cache is direct-mapped with 4 lines (2-bit index). A word is 4 bytes. Decode each address with the division-with-remainder you already know. The block number is $\lfloor \text{addr}/16 \rfloor$, the index is block mod 4, and the tag is $\lfloor \text{block}/4 \rfloor$.

| Address | Block | Index | Tag |
| --- | --- | --- | --- |
| `0x10`, `0x14`, `0x18` | 1 | 1 | 0 |
| `0x50` | 5 | 1 | 1 |
| `0x80` | 8 | 0 | 2 |
| `0xC0` | 12 | 0 | 3 |

**Worked example: write-back + write-allocate, all lines start invalid.** Dirty is written D.

| # | Access | Result | What happens and why | Line state after | Block writes to memory so far |
| --- | --- | --- | --- | --- | --- |
| 1 | Load `0x10` | miss (empty) | Read block 1 in. A fill brings in data identical to memory, so D = 0. | idx1: tag 0, D=0 | 0 |
| 2 | Store `0x14` | hit | Change the cache word only and set D = 1. Memory is deliberately not touched. | idx1: tag 0, D=1 | 0 |
| 3 | Store `0x18` | hit | Same line. D is already 1 and stays 1. | idx1: tag 0, D=1 | 0 |
| 4 | Store `0x14` | hit | The same word is overwritten again, still with no memory traffic. | idx1: tag 0, D=1 | 0 |
| 5 | Load `0x50` | miss (tag 0 ≠ 1) | The victim, block 1, has D = 1, so its newest data exists nowhere else. **Write the 16-byte block to memory**, then read block 5. | idx1: tag 1, D=0 | 1 |
| 6 | Load `0x10` | miss | The victim, block 5, has D = 0, so memory already matches. **Drop it silently**, then read block 1. | idx1: tag 0, D=0 | 1 |
| 7 | Store `0x80` | miss (empty) | Write-allocate: read block 8 first, then store into it, so D = 1. No victim, and no memory write yet. | idx0: tag 2, D=1 | 1 |
| 8 | Load `0xC0` | miss (tag 2 ≠ 3) | The victim, block 8, has D = 1, so **write it back**, then read block 12. | idx0: tag 3, D=0 | 2 |

**Result: 2 block writes and 5 block reads.** Steps 2 to 4 were three stores that became one block write at step 5.

**Same trace under write-through + no-write-allocate** (here a store hit is a memory write, and lines are never dirty):

- Stores 2, 3 and 4 hit, so that is 3 word writes.
- Store 7 misses, so the word goes straight to memory. That is a 4th word write, and block 8 is never loaded.
- Evictions at steps 5, 6 and 8 cost nothing. At step 8, index 0 is still empty.
- Result: **4 word writes and 4 block reads.**

|  | Write operations | Bytes written | Block reads |
| --- | --- | --- | --- |
| Write-back + allocate | 2 | 2 × 16 = 32 | 5 |
| Write-through + no-allocate | 4 | 4 × 4 = 16 | 4 |

Fewer write *operations* is not always fewer *bytes*. Here each dirty line held only one or two changed words, yet the whole block was sent. Write-back wins when the same block is stored to many times before eviction, as in the entry prediction: ten stores cost 40 bytes through, versus one 16-byte write back. Write-allocate also adds a read on a store miss, as step 7 shows.

**Faded practice.** Same cache, write-back + write-allocate, all lines start invalid. Rows 1–4 are done for you:

| # | Access | Block / idx / tag | Outcome | Block writes so far |
| --- | --- | --- | --- | --- |
| 1 | Store `0x20` | 2 / 2 / 0 | miss, empty: read block 2, store, D=1 | 0 |
| 2 | Store `0x2C` | 2 / 2 / 0 | hit, D stays 1 | 0 |
| 3 | Load `0x60` | 6 / 2 / 1 | miss: victim block 2 dirty, write it, read block 6, D=0 | 1 |
| 4 | Store `0x60` | 6 / 2 / 1 | hit, D=1 | 1 |
| 5 | Load `0xA0` | 10 / 2 / 2 | ? | ? |
| 6 | Load `0x20` | 2 / 2 / 0 | ? | ? |

> [!question]  
> Complete rows 5 and 6 (is the victim dirty, and was a memory write needed?). Then give the totals of block writes and block reads for this trace.

> [!check]- Answer & Why  
> Row 5: the victim is block 6, which was dirtied by the store in row 4 (D = 1), so it is written back. Block writes = 2. Block 10 is read in with D = 0. Row 6: the victim is block 10, which was only loaded (D = 0), so it is dropped with no write. Block writes stay at 2. **Totals: 2 block writes, 4 block reads** (rows 1, 3, 5, 6). The dirty bit alone decides whether an eviction costs a write.

> [!question]  
> Now run the same six accesses under write-through + no-write-allocate. How many word writes and block reads?

> [!check]- Answer & Why  
> Row 1: store miss, so write the word to memory (1) and leave the cache alone. Row 2: block 2 is *still not cached*, so it misses again and writes again (2). Row 3: load miss into empty index 2, a read. Row 4: store hit, write through (3). Rows 5 and 6: load misses whose victims are clean, so reads only. **Totals: 3 word writes, 3 block reads.** No-write-allocate means a store miss never fills the cache, so a later store to the same block misses again.

**Misconception 1: "A write hit in a write-back cache updates main memory immediately."**  
It does not. After step 4 of the worked trace, the cache holds the newest value of `0x14` and memory still holds the value it had before step 1. The dirty bit exists to record that this gap is open. The *CPU* never sees the stale value, because it checks the cache first and a hit returns the cache's word. Only something that reads memory *without* going through this cache can see it.

**Misconception 2: "Every evicted line must be written to memory."**  
Only dirty lines must be. In step 6 the clean victim was dropped with no write. In a write-through cache no line is ever dirty, so evictions never write.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In one or two sentences, explain why a write-back cache may evict a clean line with no memory write, but must write back a dirty line. Use the words *stale* and *only up-to-date copy*.

> [!check]- Answer & Why  
> A clean line's data equals memory's data, so discarding it loses nothing. A dirty line is the only up-to-date copy, and memory's version is stale. Discarding it would permanently lose the program's stores, so it has to be saved to memory first.

> [!question]  
> **Novel application.** Array `a` has 4 words starting at `0x40`, and the cache is empty. The loop is `for i in range(4): a[i] = a[i] + 1`. It loads each element and then stores it back. After the loop, the program loads `0x80` and then loads `0xC0`. Using the same cache geometry and write-back + write-allocate, count the memory writes (a) during the loop, (b) at the load of `0x80`, and (c) at the load of `0xC0`. Then give the memory write count during the loop under write-through.

> [!check]- Answer & Why  
> `0x40`–`0x4C` is block 4 (index 0, tag 1), so all four elements share one line. The first load misses and fills it. The other seven accesses hit, and each store sets D = 1. (a) **0** writes during the loop. (b) `0x80` is block 8 (index 0, tag 2), so it evicts the dirty block 4: **1** block write. (c) `0xC0` is block 12 (index 0, tag 3), so it evicts block 8, which was only loaded and is clean: **0** writes. Under write-through the four store hits each send a word: **4** word writes during the loop, and the later evictions cost nothing.

> [!question]  
> **Boundary case.** In the worked trace, after step 4 a network card (a device that reads main memory directly, bypassing the CPU's cache) reads address `0x14`. What value does it get under write-through, and under write-back? Name one other kind of hardware that has the same problem.

> [!check]- Answer & Why  
> Under write-through it gets the newest value, because memory is always current. Under write-back it gets the **old** value, because the new one exists only in the dirty cache line, and memory is stale until the line is evicted. The same problem affects a second CPU core with its own cache and its own view of memory. Making these cases agree takes extra mechanisms that are outside this unit.

### Retention Anchors

**Core primitives**

- Write-through: every store hit updates the cache and memory. Memory is always current.
- Write-back: a store hit updates only the cache and sets the line's dirty bit. Memory is stale until eviction.
- Dirty bit: a 1-bit field per line. It is set by a store hit, cleared by a fill, and held otherwise. Dirty = 1 means this line is the only up-to-date copy.
- Write-allocate: a store miss fills the line first, then stores. No-write-allocate: a store miss writes memory only and leaves the cache alone.

**Causal edges**

- Repeated stores to one block become one block write, because the dirty bit merges them until eviction.
- Eviction writes to memory only if dirty = 1, because only dirty data would otherwise be lost.
- Write-allocate turns a store miss into a block read, so it spends memory reads to make later stores hit.
- No-write-allocate lets repeated store misses to one block each write memory.

**Boundary conditions**

- Memory writes counted as operations and as bytes can rank the policies differently: write-back sends whole blocks even when one word changed.
- The CPU never reads stale data from its own cache. Devices and other cores that read memory directly can.
- The policies apply the same way in set-associative caches. The replacement rule picks the victim, and the dirty bit decides whether it is saved.
