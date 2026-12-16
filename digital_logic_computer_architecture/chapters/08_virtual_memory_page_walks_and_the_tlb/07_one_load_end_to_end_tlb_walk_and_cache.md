## One Load End to End: TLB, Walk, and Cache

### Advance Organizer

**Where this sits.** Chapter 8 has shown how a virtual address becomes a physical one (page table, page walk, TLB). Chapter 7 showed how a physical address finds its data in a cache. This unit puts them in one pipeline. You follow a single load instruction through every structure it touches and add up every main-memory read and every cycle.

**Two refreshers.**

- *The TLB (ch08.it05)* is a small, fast cache of recent page-to-frame translations. It lets the hardware skip the multi-read page walk.
- *Average access time (ch07.it08)* is hit time plus miss rate times miss penalty, applied once per level of memory.

**The problem this unit solves.** A load can hit or miss in the TLB, and hit or miss in the cache, giving four combinations with very different costs. Two beliefs make those combinations hard to reason about: "a TLB hit means the data is cached" and "a cache hit means no translation happened". Both are false.

**Three new ideas** (each is defined where it first appears):

1. **Translate-then-compare ordering.** The cache's tag comparison cannot finish until translation has produced a physical frame number.
2. **Virtually indexed, physically tagged (VIPT) lookup.** The cache starts reading while the TLB is still working, and only the final compare waits.
3. **Access time including translation.** Average time is a translation term plus a data term.

**The machine used throughout.** All numbers are teaching numbers, not measurements of a real chip.

| Part | Setting |
| --- | --- |
| Virtual address | 32 bits = 10-bit level-1 index, 10-bit level-2 index, 12-bit page offset |
| Page | 4 KiB, so 12 offset bits; a physical frame number is 20 bits |
| Page table | Two levels, 4-byte entries, entries live in main memory (not cached) |
| TLB | 1 cycle to look up |
| Cache | 16 KiB, 4 ways, 64-byte blocks, physical tags, 2 cycles for a hit (1 to read the set, 1 to compare tags) |
| Main memory | 100 cycles per read (a page-table entry or a cache block) |
| Scope | The page is present, so no page fault. After a walk, the TLB is refilled at no extra cycles. |

> [!question] Entry Prediction  
> The load reads the 4-byte word at virtual address `0x00403A84`. Earlier, other pages pushed this page's entry out of the small TLB. The 64-byte block holding this word is still in the cache. The page table has two levels, so a walk reads main memory twice.
>
> Commit to one answer:
>
> - **A.** 0 main-memory reads, cache hit (a cache hit means no translation was needed)
> - **B.** 2 main-memory reads, cache hit
> - **C.** 2 main-memory reads, cache miss
> - **D.** 3 main-memory reads, cache miss

> [!check]- Answer & Why  
> **B.** The TLB lost the translation, so the hardware walks the page table: one read for the level-1 entry and one for the level-2 entry. That is 2 reads. The cache stores physical tags, so it must be given the physical frame number before it can say "match". It cannot answer without translation, which rules out A. But the cache's contents were never touched by the TLB eviction, and the page still maps to the same frame. So the stored tag matches once the walk delivers the frame number. There is a cache hit and no data fetch. C and D wrongly assume that forgetting a translation also forgets the data.

### Concrete-to-Abstract Model

#### Concrete case: one address, split two ways

Take the load at `0x00403A84`. Treat it first as a virtual address.

| Field | Bits | Value |
| --- | --- | --- |
| Level-1 index | top 10 | 1 |
| Level-2 index | next 10 | 3 |
| Page offset | low 12 | `0xA84` (2692) |

The pair (level-1 index 1, level-2 index 3) is the page number `0x00403`. Suppose its page-table entry says frame `0x1B2`. The physical address is then the frame number followed by the unchanged offset: `0x001B2A84`.

Now treat that physical address as a cache address (this is the *Blocks and Address Fields* split from ch07.it02). Blocks are 64 bytes, so the offset takes 6 bits. There are $16384 / (64 \times 4) = 64$ sets, so the index takes 6 bits. The tag is everything above those 12 bits.

| Field | How | Value |
| --- | --- | --- |
| Block offset | low 6 bits of `0xA84` | 4 |
| Set index | next 6 bits: $2692 \div 64 = 42$ remainder 4 | 42 |
| Tag | the remaining 20 bits | `0x001B2` (the frame number) |

Page offset `0xA84` is 12 bits, and index plus block offset is also 12 bits. They cover exactly the same bits. Those bits are identical in the virtual and physical address, because translation replaces only the page number. So the cache's set index (42) and block offset (4) can be computed from the virtual address before translation is known. The tag cannot, because it equals the frame number.

#### Structural diagram

```mermaid
flowchart TD
  VA["Virtual address 0x00403A84"] --> VPN["Page number 0x00403 (top 20 bits)"]
  VA --> OFF["Page offset 0xA84 (low 12 bits)"]
  VPN --> TLB["TLB lookup (1 cycle)"]
  TLB -->|hit| FR["Frame number 0x1B2"]
  TLB -->|miss| WALK["Page walk: 2 memory reads, 100 cycles each"]
  WALK --> FR
  OFF --> IDX["Set index 42 and block offset 4 (same in virtual and physical address)"]
  IDX --> ARR["Read the 4 stored tags of set 42"]
  FR --> CMP["Compare frame number with the 4 stored tags"]
  ARR --> CMP
  CMP -->|match| HIT["Cache hit: return the word"]
  CMP -->|no match| MISS["Cache miss: fetch block from memory, 100 cycles"]
```

Read the diagram as two independent branches that must both finish before the compare. The left branch is translation (TLB, then maybe a walk). The right branch is the set read, which needs only the page offset.

#### The invariant

**Translate-then-compare ordering.** In every design with physical tags, the tag compare happens after translation. What is optional is whether the *set read* waits for translation too.

- **Serial machine.** Translate fully, then read the set, then compare. Cost on a double hit: $1 + 2 = 3$ cycles.
- **VIPT machine.** *Virtually indexed* means the set index comes from virtual-address bits. *Physically tagged* means the stored and compared tags are physical. The TLB lookup and the set read run in cycle 1, and the compare happens in cycle 2. Cost on a double hit: 2 cycles.

| Cycle | Serial | VIPT |
| --- | --- | --- |
| 1 | TLB lookup | TLB lookup **and** read set 42 |
| 2 | Read set 42 | Compare tags |
| 3 | Compare tags | (done) |

**Boundary condition.** This overlap is safe only when index bits plus block-offset bits fit inside the page offset. Here that is $6 + 6 = 12 \le 12$. Equivalently, one way (sets × block size) must be no larger than a page: $16\ \text{KiB} / 4 = 4\ \text{KiB}$. If a 32 KiB, 4-way cache is used instead, there are 128 sets, so 7 index bits and $7 + 6 = 13 > 12$. Index bit 12 would then come from the page number, which translation changes. Two virtual pages mapped to the same frame could then place the same physical block in different sets. Those are two copies of one block, and a write to one copy leaves the other stale. Making it 8-way restores 64 sets and the safe case.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one address under all four combinations

The address is `0x00403A84` with frame `0x1B2`. The page-table root register holds `0x00100000`. The level-1 entry for index 1 points to a level-2 table at `0x00200000`. Entries are 4 bytes, so each entry address is base + index × 4 (the address formula from the array chapters).

**Step 1: walk addresses, used only when the TLB misses.**

- Level-1 entry: $\texttt{0x00100000} + 1 \times 4 = \texttt{0x00100004}$.
- Level-2 entry: $\texttt{0x00200000} + 3 \times 4 = \texttt{0x0020000C}$. It holds frame `0x1B2`.
- The walk therefore costs $2 \times 100 = 200$ cycles. It cannot be shortened by reading the two entries in parallel, because the second address depends on the first entry's contents.

**Step 2: block-fetch address, used only when the cache misses.** The cache fetches the whole 64-byte block. Clearing the low 6 bits of `0x001B2A84` gives `0x001B2A80`, which costs 100 cycles.

**Step 3: add costs per case.** A miss costs the lookup that discovered it plus the penalty. A TLB miss costs 1 plus 200. A cache miss costs 2 plus 100 in the serial machine.

| Case | TLB | Cache | Main-memory reads | Serial cycles | VIPT cycles |
| --- | --- | --- | --- | --- | --- |
| A | hit | hit | none | $1 + 2 = 3$ | 2 |
| B | hit | miss | block `0x001B2A80` | $1 + 2 + 100 = 103$ | 102 |
| C | miss | hit | `0x00100004`, `0x0020000C` | $1 + 200 + 2 = 203$ | 202 |
| D | miss | miss | `0x00100004`, `0x0020000C`, `0x001B2A80` | $1 + 200 + 2 + 100 = 303$ | 302 |

**Why VIPT is exactly one cycle faster in every row.** Cycle 1 overlaps the TLB lookup and the set read. Everything after is unchanged, because a TLB miss still holds up the compare until the walk finishes. Overlap hides the translation's fast path. It does not hide the walk.

#### Average access time including translation

The spiral link to ch07.it08: apply "hit time + miss rate × penalty" twice, once per structure.

$$
T_{\text{access}} = \big(t_{\text{TLB}} + m_{\text{TLB}} \cdot P_{\text{walk}}\big) + \big(t_{\text{cache}} + m_{\text{cache}} \cdot P_{\text{mem}}\big)
$$

Take $m_{\text{TLB}} = 0.02$ and $m_{\text{cache}} = 0.05$. We assume the two kinds of miss are independent, which is a simplification. The serial machine gives $(1 + 0.02 \times 200) + (2 + 0.05 \times 100) = 5 + 7 = 12$ cycles. Out of 100 loads, 2 pay the walk and 5 pay the block fetch. The VIPT machine saves one cycle on every load, so it averages 11.

#### Misconception repair

**"A TLB hit guarantees a cache hit."** Case B refutes it. The TLB remembers one translation per 4 KiB page. The cache remembers individual 64-byte blocks, and a page contains $4096 / 64 = 64$ blocks. A TLB hit says "this page is mapped to frame `0x1B2`". It says nothing about which of its 64 blocks the cache currently holds.

**"A cache hit means no translation was needed."** Cases A and C refute it. In case A the translation happened (a TLB hit is still a translation). In case C it happened the slow way, via a walk, and then the cache hit. The hit verdict is the result of comparing a physical tag, so a physical frame number had to exist first. The TLB and the cache forget independently: dropping a TLB entry does not remove cached data, and the reverse holds too.

*Boundary:* this reasoning applies to caches with physical tags. A cache that stored virtual tags could hit before translating, but it is a different design and is not used in this unit.

#### Faded practice 1: fields

A second load reads `0x00802C40`. The page table maps its page to frame `0x0A7`.

> [!question] Fill the blanks  
> (a) Level-1 index = ___, level-2 index = ___, page offset = ___.  
> (b) Physical address = ___.  
> (c) Cache set index = ___, block offset = ___, tag = ___.  
> Hint: the page number is `0x00802`. Split its 20 bits into 10 + 10. For the set index, divide the offset's decimal value by 64.

> [!check]- Answer & Why  
> (a) `0x00802` is `0000000010 0000000010` in binary, so level-1 index 2, level-2 index 2. Page offset `0xC40`.  
> (b) Frame, then offset: `0x000A7C40`.  
> (c) $\texttt{0xC40} = 3136$ and $3136 \div 64 = 49$ remainder 0, so set index 49, block offset 0. The tag is the frame number `0x000A7`, because index plus offset equal the page offset width. The block starts exactly at the load's address, so it is block-aligned.

#### Faded practice 2: all references and cycles

Same load. The root register is `0x00100000`, and the level-1 entry for index 2 points to a level-2 table at `0x00300000`. This time the TLB **misses** and the cache **misses**.

> [!question] Complete the trace  
> Read 1 (level-1 entry): `0x00100000 + 2 × 4 =` `0x00100008`, 100 cycles.  
> Read 2 (level-2 entry): address ___, ___ cycles.  
> Read 3 (cache block): address ___, ___ cycles.  
> Total in the serial machine = ___ cycles. Total in the VIPT machine = ___ cycles.

> [!check]- Answer & Why  
> Read 2: $\texttt{0x00300000} + 2 \times 4 = \texttt{0x00300008}$, 100 cycles. It cannot start until read 1 returns, because its base address came from read 1's contents.  
> Read 3: the block start `0x000A7C40` (offset 0, so no change), 100 cycles. It starts only after the tag compare reports a miss.  
> Serial total: $1 + 200 + 2 + 100 = 303$. VIPT total: $1 + 200 + 1 + 100 = 302$. As in case D, the 1-cycle overlap is the only difference. Three memory reads is the maximum for a load in this machine.

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> A cache's set index can be computed from the *virtual* address, but its tag compare must wait for the TLB. Explain why the first is possible and the second is not, in terms of which address bits translation changes.

> [!check]- Answer & Why  
> Translation replaces the page number and leaves the page offset unchanged. When index plus block offset fit inside the page offset (here $6 + 6 = 12$), those bits are the same in the virtual and physical address, so the set can be chosen before translation finishes. The tag is made of the bits above that, which are the physical frame number and exist only after translation. So the compare must come after it.

> [!question] B. Boundary application  
> A designer proposes a 64 KiB, 8-way cache with 64-byte blocks on this machine's 4 KiB pages and wants simple VIPT overlap. (1) How many index bits does it have? (2) Is simple overlap safe? (3) Give one change that would make it safe.

> [!check]- Answer & Why  
> (1) Sets = $65536 / (64 \times 8) = 128$, so 7 index bits. (2) No. $7 + 6 = 13 > 12$, so one index bit comes from the page number, which translation changes. One physical block could end up in different sets depending on which virtual page was used. (3) Raise associativity to 16 ways: $65536 / (64 \times 16) = 64$ sets, so 6 index bits and $6 + 6 = 12$. This works because each way is then 4 KiB, which equals the page size. Shrinking the cache to 32 KiB at 8 ways also works.

> [!question] C. Transfer: trace and average  
> A different machine has main memory at 80 cycles per read, a 2-level page table, TLB lookup 1 cycle, cache 2 cycles (serial). A load misses the TLB but hits the cache. (1) How many main-memory reads, and how many cycles, in the serial machine? (2) With miss rates $m_{\text{TLB}} = 0.01$ and $m_{\text{cache}} = 0.04$, what is the serial average access time?

> [!check]- Answer & Why  
> (1) Two reads, the level-1 and level-2 entries, so the walk is $2 \times 80 = 160$ cycles. The total is $1 + 160 + 2 = 163$ cycles. There is no data fetch because the cache hit. (2) Translation term: $1 + 0.01 \times 160 = 2.6$. Data term: $2 + 0.04 \times 80 = 5.2$. Total: $2.6 + 5.2 = 7.8$ cycles. The walk penalty uses the *walk* cost (160), not the block-fetch cost (80). Mixing them up is the usual error.

### Retention Anchors

**Core primitives**

- Translation changes the page number and leaves the page offset alone.
- A TLB entry covers one page, and a cache block covers 64 bytes. They remember different things.
- Walk reads are dependent, one after another. A 2-level walk costs 2 reads.
- Cost per load: TLB part (1 cycle, or 1 + walk on a miss) plus cache part (2 cycles, or 2 + block fetch on a miss).

**Causal edges**

- Physical tags mean the tag compare needs the frame number, so translation always comes first.
- Index bits lying inside the page offset mean the set read can overlap the TLB (VIPT), saving the TLB cycle on every load.
- The TLB and the cache forget independently, so all four combinations occur: 3, 103, 203 and 303 cycles serial (2, 102, 202 and 302 with VIPT overlap).

**Boundary conditions**

- Simple VIPT overlap is safe only when index bits + block-offset bits ≤ page-offset bits (equivalently, way size ≤ page size).
- Beyond that limit, bits taken from the page number can put one physical block in two sets.
- The numbers here assume no page fault, uncached page-table entries, no extra TLB refill cost, and independent miss rates.
- The next unit gives you a longer memory-access trace to work through using everything here.
