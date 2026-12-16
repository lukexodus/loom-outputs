## Chapter 7 Synthesis: Caches: Locality, Placement, and Misses

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GAP["Processor is much faster than main memory"] --> HIER["Memory hierarchy: add a small, fast cache"]
    HIER --> LOC["Cache pays off only if the program has locality"]
    LOC --> TEMP["Temporal: same location again soon"]
    LOC --> SPAT["Spatial: nearby location soon"]

    TEMP --> KEEP["Keep recently used blocks"]
    SPAT --> BLOCK["Copy a whole block on a miss"]

    BLOCK --> FIELDS["Split the address: Tag, Index, Offset"]
    WAYS["Associativity: number of ways per set"] --> FIELDS
    FIELDS --> LOOKUP["Indexed set: any way valid with a matching tag?"]
    KEEP --> LOOKUP

    LOOP["Loop order, stride, working set"] --> LOOKUP

    LOOKUP -->|yes| HIT["Hit: update LRU order"]
    LOOKUP -->|no| MISS["Miss: fill, evicting the LRU way if the set is full"]

    MISS --> COMP["Compulsory: first touch of the block"]
    MISS --> CAP["Capacity: too many blocks for the total size"]
    MISS --> CONF["Conflict: too many blocks for one set"]

    STORE["Store instruction"] --> POLICY["Write-through or write-back, allocate or not"]
    POLICY --> LOOKUP
    POLICY --> TRAFFIC["Memory write traffic and stale memory"]
    MISS -->|dirty victim| TRAFFIC

    HIT --> AMAT["AMAT = hit time + miss rate x miss penalty"]
    MISS --> AMAT
    L2["L2 cache"] -->|lowers L1 miss penalty| AMAT
    AMAT --> PERF["CPI x clock period decides real speed"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when | Think of B when | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **A:** Temporal locality **B:** Spatial locality | The *same* address comes back soon | A *neighbor* comes back soon | Expecting bigger blocks to help reuse of one isolated byte |
| **A:** Index **B:** Tag | You are choosing *which set* to look in | You are checking *which block* is in that set | Calling it a hit because the index matches |
| **A:** More ways **B:** More capacity | Blocks crowd one set while other sets have room | The blocks in use do not fit in the whole cache | Adding ways to fix a working set that is simply too big |
| **A:** Compulsory miss **B:** Capacity or conflict miss | The block has never been referenced | The block was referenced before but is missing now | Adding total blocks to remove first-touch misses |
| **A:** Capacity miss **B:** Conflict miss | A same-size fully associative LRU cache also misses | That cache would have hit | Saying "it fits, so it hits" without checking the sets |
| **A:** Write-through **B:** Write-back | Memory must stay current | Many stores hit the same block and you want to merge them | Assuming memory is up to date under write-back |
| **A:** Write-allocate **B:** No-write-allocate | You will use the block again soon | You store once and move on | Forgetting that allocating costs a block read |
| **A:** Local miss rate **B:** Global miss rate | Dividing by accesses that *reach* this level | Dividing by *all* processor accesses | Plugging the wrong rate into the two-level AMAT formula |
| **A:** LRU **B:** Oldest arrival first | Evict by **last use** | Evict by fill time (not LRU) | Forgetting that a hit refreshes a block's place |

### Interleaved Practice Set

> [!question] 1. Two blocks, one line  
> A cache holds 64 bytes in 16-byte blocks. Addresses are 12 bits. Starting empty, the processor loads `0x010`, `0x050`, `0x014`, `0x054`.
>
> (a) Trace it as direct-mapped and classify each miss.  
> (b) Trace it again as 2-way set associative with LRU.

> [!check]- Answer & Why  
> **(a) Direct-mapped:** 4 lines, so offset = 4 bits, index = 2 bits, tag = 6 bits.
>
| Address | Index | Tag | Result | Type |
| --- | --- | --- | --- | --- |
| `0x010` | 1 | 0 | miss | compulsory |
| `0x050` | 1 | 1 | miss, evicts tag 0 | compulsory |
| `0x014` | 1 | 0 | miss, evicts tag 1 | conflict |
| `0x054` | 1 | 1 | miss, evicts tag 0 | conflict |
>
> The last two are conflict misses because a 4-block fully associative cache would have kept both blocks.
>
> **(b) 2-way:** sets = 64 ÷ 16 ÷ 2 = 2, so offset = 4, index = **1**, tag = **7**. Both blocks still land in set 1 (tags 0 and 2), but the set now has two ways. Result: **miss, miss, hit, hit**.
>
> **Why:** Associativity removed the conflict misses. It could not remove the two first touches. Note that the tag *values* changed because the field widths changed.

> [!question] 2. Which policy moves less?  
> A direct-mapped cache has 64 bytes and 16-byte blocks. Starting empty, a program does 4-byte stores to `0x020`, `0x024`, `0x028`, `0x02C`, then a load from `0x060`.
>
> Compare **write-back + write-allocate** with **write-through + no-write-allocate**. Count the hits, the memory operations and the bytes moved.

> [!check]- Answer & Why  
> `0x020` and `0x060` both have index 2, with tags 0 and 1.
>
|  | Write-back + allocate | Write-through + no-allocate |
| --- | --- | --- |
| Stores | 1 miss, then 3 hits | 4 misses |
| Load `0x060` | miss, evicts a dirty line | miss, fills an empty line |
| Memory reads | 2 blocks (32 B) | 1 block (16 B) |
| Memory writes | 1 block (16 B) | 4 words (16 B) |
| Total operations | **3** | **5** |
| Total bytes | **48** | **32** |
>
> **Why:** Write-back wins on operation count, but loses on bytes here. Its extra cost is the block it read on the first store miss, even though the program then overwrote all 16 bytes. "Which policy is better?" depends on what you count and on what the program does next.

> [!question] 3. It fits, so why does it miss?  
> `int A[32][32]` starts at address 0, with 4-byte ints stored row-major. L1 is 1 KiB, direct-mapped, with 16-byte blocks. Hit time is 1 cycle and the memory miss penalty is 40 cycles. A loop reads every element once.
>
> (a) Find the miss rate and AMAT for row order and for column order.  
> (b) Classify the column-order misses.  
> (c) Add an L2 that takes 8 cycles and misses only on the first touch of each block. Memory still costs 40 cycles beyond that. Find both AMATs again.

> [!check]- Answer & Why  
> **(a)** L1 has 64 lines.
>
> - **Row order:** stride is 4 B, so there is 1 miss per 4 ints. Miss rate is 25% and AMAT = 1 + 0.25 × 40 = **11 cycles**.
> - **Column order:** stride is 128 B, or 8 blocks. One column touches 32 blocks, but they map to only 8 different lines, 4 blocks per line. Each is evicted before the next column needs it. Miss rate is 100% and AMAT = 1 + 1.0 × 40 = **41 cycles**.
>
> **(b)** Of 1024 misses, **256 are compulsory** (one per block) and **768 are conflict**. There are no capacity misses: only 31 other blocks come between reuses, so a 64-block fully associative cache would hit.
>
> **(c)**
>
| Order | L2 local miss rate | L2 global miss rate | L1 miss penalty | AMAT |
| --- | --- | --- | --- | --- |
| Row | 256 ÷ 256 = 100% | 25% | 8 + 1.0 × 40 = 48 | 1 + 0.25 × 48 = **13** |
| Column | 256 ÷ 1024 = 25% | 25% | 8 + 0.25 × 40 = 18 | 1 + 1.0 × 18 = **19** |
>
> **Why:** L2 rescues the bad loop by making L1 misses cheaper. It slightly *hurts* the good loop on this single pass, because every L2 lookup there is a first touch. Fixing the loop order still beats adding hardware.

> [!question] 3½ is not a thing, so here is 4. Is more flexible always better?  
> A cache holds just 2 blocks. The program references blocks numbered `0, 1, 2, 0, 1, 2`. Compare direct-mapped with fully associative LRU. Then compute the number of "conflict" misses for the direct-mapped cache.

> [!check]- Answer & Why
>
| Block | Direct-mapped (line = block mod 2) | Fully associative LRU |
| --- | --- | --- |
| 0 | miss | miss |
| 1 | miss | miss |
| 2 | miss, evicts 0 | miss, evicts 0 |
| 0 | miss, evicts 2 | miss, evicts 1 |
| 1 | **hit** | miss, evicts 2 |
| 2 | miss | miss |
>
> Direct-mapped has 5 misses and fully associative has 6. Compulsory = 3. Capacity = 6 − 3 = 3. Conflict = 5 − 3 − 3 = **−1**.
>
> **Why:** LRU does badly on a cycle slightly larger than the cache, since it always evicts the block needed next. Direct mapping accidentally protected block 1. The fully associative cache is a yardstick, not the best possible cache.

### Novel Transfer Challenge

> [!question] The game server  
> A server stores 1024 players. Each player record is 64 bytes, and only the 4-byte field `x` changes every frame. Each frame runs `x = x + 1` for every player (one load and one store each).
>
> The cache is 16 KiB, 4-way, with 64-byte blocks, LRU, write-back and write-allocate. Hit time is 1 cycle and miss penalty is 100 cycles. Ignore any extra stall for write-backs.
>
> - **Layout P:** one array of 1024 full records.
> - **Layout Q:** all the `x` values packed into their own array, with other fields stored elsewhere.
>
> (a) After the first frame, what are the miss rate, AMAT and miss type for each layout?  
> (b) How many blocks are written back per frame?  
> (c) A network card reads `x` values **directly from main memory** after each frame. Which layout exposes a bug, and why?

> [!check]- Answer & Why  
> The cache has 16 KiB ÷ 64 ÷ 4 = **64 sets**, or 256 blocks in total.
>
> **(a)**
>
> - **Layout P:** each player has its own block, so the loop uses 1024 blocks. That is 16 blocks per 4-way set. Every load misses and every store hits. Miss rate is **50%** and AMAT is **51 cycles**. These are **capacity** misses, since even a fully associative 256-block cache would miss.
> - **Layout Q:** the values fill 4 KiB, or 64 blocks, with 16 values per block. They spread one per set and all stay cached. Miss rate is **0%** and AMAT is **1 cycle**. On the first frame it had only 64 compulsory misses in 2048 accesses (about 3.1%, AMAT about 4.1).
>
> **(b)** Layout P writes back **1024 blocks** (64 KiB) per frame to save 4 KiB of real changes. Layout Q writes back **none**, because nothing gets evicted, assuming no other data competes for the cache.
>
> **(c)** **Layout Q** exposes it most clearly. Its new values sit in dirty lines while memory still holds old ones, so the card reads stale data. Layout P is not safe either: the last 256 players updated are still dirty in the cache at the end of a frame.
>
> **Fix:** have software write the dirty lines back to memory (a cache clean or flush) before the card reads, or use write-through for that region. Some hardware instead keeps devices coherent with the cache automatically.
>
> **Why:** Layout decides spatial locality, which decides the working set, which decides the misses and the AMAT. Write policy then decides *where the newest value lives*. A change that makes the CPU much faster can make a hidden memory-visibility bug obvious.
