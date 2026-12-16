## Chapter 8 Synthesis: Virtual Memory, Page Walks, and the TLB

This sheet ties the chapter's seven units into one picture. The mental model map shows how the ideas cause each other. The discrimination table separates the pairs that are easiest to confuse. The practice set mixes units on purpose, so you have to decide *which* idea applies before you can use it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    VA["Virtual address<br/>(page number + offset)"]
    SPLIT["Split: offset = low 12 bits<br/>(4 KiB pages)"]
    TLB{"TLB lookup<br/>on VPN"}
    HIT["Hit: frame number<br/>0 walk reads"]
    WALK["Page walk from root register<br/>L serial reads of physical memory"]
    PRES{"Entry present<br/>and permitted?"}
    FAULT["Page fault: exception to OS"]
    LEGAL{"Legal address<br/>(allocated range)?"}
    OS["OS loads or zero-fills page,<br/>evicts victim if no free frame,<br/>sets entry present"]
    KILL["Illegal access:<br/>program terminated"]
    REFILL["Refill TLB<br/>(evict LRU if full)"]
    PA["Physical address =<br/>frame x page size + offset"]
    CACHE{"Cache lookup<br/>(physical tag)"}
    DATA["Data returned"]
    CTX["Context switch or page-table edit"]
    STALE["Stale TLB entries<br/>(wrong owner or out of date)"]
    FIX["Flush, ASID label,<br/>or invalidate entry"]

    VA --> SPLIT --> TLB
    TLB -->|hit| HIT --> PA
    TLB -->|miss| WALK --> PRES
    PRES -->|yes| REFILL --> PA
    PRES -->|no| FAULT --> LEGAL
    LEGAL -->|yes| OS -->|retry same instruction| TLB
    LEGAL -->|no| KILL
    PA --> CACHE --> DATA
    CTX --> STALE -->|prevented by| FIX
    STALE -.->|a hit would skip the table| HIT
```

Read the map from top to bottom. The **offset** passes through untouched, and only the page number is translated. A **TLB hit** skips the walk. A **miss** pays for the serial walk and then refills the TLB. A **not-present** entry turns into a page fault. The **OS** either repairs it and the *same instruction retries*, or terminates the program. The dotted edge at the bottom is the danger: a hit skips the page table, so a stale entry is trusted without anyone checking it.

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Failure mode if confused |
| --- | --- | --- | --- |
| **Virtual vs physical address** | A program computes, prints, or compares a pointer: **virtual**. | The address reaches RAM or a physical-tag cache compare: **physical**. | Treating a printed pointer as a RAM location, or assuming equal virtual addresses in two programs mean the same bytes. |
| **Page vs frame** | You mean the chunk in the *virtual* space. | You mean the chunk in *physical* RAM. | Both are 4 KiB, so they get mixed up. Only the page number is replaced by a frame number. The offset is copied. |
| **TLB miss vs page fault** | The page is present and permitted but the translation is not cached: **TLB miss**. It costs walk reads and is invisible to the OS. | The walk finds `P = 0` or a forbidden access: **page fault**. The OS gets control. | Calling every miss a fault. A miss on a present, permitted page never reaches the OS. |
| **Recoverable fault vs illegal access** | The address is in an allocated range and the page just isn't loaded (first touch, or evicted). | The address is outside any range, or the access kind is forbidden (for example a write to read-only). | Assuming every fault is a crash, or that a legal address can never fault. |
| **TLB vs data cache** | You are caching *translations* (VPN → frame plus permissions). One entry covers one page. | You are caching *data*. One block covers 64 bytes. | Expecting a TLB entry to hold data, or a cache block to hold a translation. They forget independently, so all four hit/miss combinations occur. |
| **Flush vs ASID vs invalidate** | **Flush** clears all entries at a context switch. It is simple but throws away useful work. | **ASID** labels each entry with its owner, so it answers *whose* entry. **Invalidate** clears one entry and answers *is it still true*. | Thinking ASIDs make entries fresh. They fix identity, not freshness. A page-table edit still needs an invalidate. |
| **Conflict vs capacity miss** | The data would fit in an equally big fully-associative cache but a power-of-two stride piles it into a few sets: **conflict**. Padding can fix it. | The working set is bigger than the cache even with perfect placement: **capacity**. Padding cannot fix it. | Applying a layout fix to a capacity problem, or buying more cache for a stride problem. |
| **Cache reach vs TLB reach** | Cache coverage is its capacity in bytes, and it depends on set indexing. | TLB reach = entries × page size, and it depends only on how many *pages* the loop revisits. | Assuming that fixing cache misses also fixed TLB misses. They are independent mechanisms. |

### Interleaved Practice Set

Assume 4 KiB pages and 8-byte page-table entries unless a problem says otherwise.

> [!question] **Problem 1: The pointer that two programs share**  
> Programs A and B both print the pointer `0x00402A18`. A's page table maps virtual page `0x00402` to frame `0x1F3`. B's maps the same virtual page to frame `0x0A7`.  
> (a) What physical address does each program's load reach?  
> (b) The OS switches from A to B and the TLB is not flushed and has no ASIDs. B loads from `0x00402A18`. What happens, and what does B read?  
> (c) Name the one hardware feature or OS action that prevents this, and say which of the two questions ("whose?" or "still true?") it answers.

> [!check]- Answer & Why  
> **(a)** The offset is the low 12 bits, `A18`, and it is copied unchanged. For A, the physical address is `0x1F3A18`. For B, it is `0x0A7A18`. Same virtual address, different physical bytes, because frame assignments are per program.
>
> **(b)** The TLB still holds A's entry for VPN `0x00402` → frame `0x1F3`. The TLB does not watch the root register, so B's lookup **hits**, skips B's page table, and reads physical `0x1F3A18`, which is A's data. B reads another process's memory. This is a stale, wrong-owner entry.
>
> **(c)** Either flush the TLB on the context switch, or tag entries with ASIDs. ASIDs answer **"whose entry is it?"**. A hit then requires the entry's ASID to match the current-ASID register. (Freshness, "is it still true?", would need an invalidate.)

> [!question] **Problem 2: The first write to freshly allocated memory**  
> A program allocates a large array and writes to element 0 for the first time. The allocator only recorded an allowed address range. The system uses a 2-level walk. The TLB is empty, and the top-level entry for this region is present, but the second-level entry has `P = 0`.  
> (a) How many walk reads happen before the fault is raised?  
> (b) After the OS handles the fault and the instruction retries, how many memory reads does the retried write need, counting the walk and the final data access? Assume the TLB was not refilled by the failed walk.  
> (c) The program never sees an error. Why not? And is this fault recoverable or illegal?

> [!check]- Answer & Why  
> **(a)** The walk reads the root's top-level entry (read 1, present), then the second-level entry (read 2, `P = 0`). It stops there, so **2 reads** are done and no translation is found.
>
> **(b)** The retried instruction does a full walk of **2 reads** and then the **1 data access**, so **3 reads** in total ($L + 1$ with $L = 2$).
>
> **(c)** The fault is **recoverable**: the address is inside an allocated range and the page just hasn't been bound to a frame (demand paging, a zero-fill fault). The hardware stops the instruction cleanly, the OS installs a frame and sets the entry present, and the *same* instruction re-executes. The program only experiences elapsed time. Allocation reserved the right to use the range, not frames.

> [!question] **Problem 3: Why is this loop slow?**  
> A loop cycles through 6 distinct pages, one access per page, over and over (`1,2,3,4,5,6,1,2,...`). The TLB holds 4 entries and uses LRU. The page table has 2 levels. All pages are present and permitted.  
> (a) In steady state, what is the TLB hit rate?  
> (b) How many walk reads does one full pass of 6 accesses cost?  
> (c) A teammate says "4 of the 6 pages fit, so about two thirds of accesses should hit." Show why that reasoning fails.  
> (d) Does any of this involve page faults?

> [!check]- Answer & Why  
> **(a)** The hit rate is **0%**. With LRU and a cyclic scan over more pages than entries, the page you need next is always the one just evicted.
>
> **(b)** Every access misses, so $6 \text{ misses} \times 2 \text{ levels} = $ **12 walk reads** per pass.
>
> **(c)** "Most pages fit" does not mean most accesses hit. Walk through it: when page 5 arrives, the LRU entry is page 1, so page 1 is evicted. Page 6 evicts page 2, and then page 1 misses again, evicting page 3, and so on. Each page is evicted just before it is needed again. The TLB reach (4 × 4 KiB = 16 KiB) is smaller than the 6 pages the loop keeps revisiting (24 KiB), so the cyclic pattern defeats LRU completely.
>
> **(d)** No. These are **TLB misses on present, permitted pages**, so the hardware walk handles them and the OS never gets control. Page faults depend on which pages are present, not on traversal order.

> [!question] **Problem 4: Reading a whole timing table**  
> A load costs: TLB part = 1 cycle on a hit, or $1 + \text{walk}$ on a miss. Cache part = 2 cycles on a hit, or $2 + 100$ on a miss. The walk is 2 reads at 50 cycles each, and the translation is serial (no VIPT overlap).  
> (a) Compute the four hit/miss combinations.  
> (b) A column walk through a 2-D array uses a power-of-two row stride. It touches 8 cache blocks per pass, but they all map to 2 sets of a 2-way cache. It touches only 3 pages per pass, with a 4-entry TLB. Which layer is misbehaving, and would padding the rows help the TLB too?

> [!check]- Answer & Why  
> **(a)** Walk = $2 \times 50 = 100$ cycles.
>
> - TLB hit, cache hit: $1 + 2 = $ **3**
> - TLB hit, cache miss: $1 + 102 = $ **103**
> - TLB miss, cache hit: $101 + 2 = $ **103**... check: $(1 + 100) + 2 = $ **103**. The other mixed case, TLB miss with cache miss, is $(1 + 100) + (2 + 100) = $ **203**.
>
> Taking the four combinations carefully with a 100-cycle walk: hit/hit = **3**, hit/miss = **102 + 1 = 103**, miss/hit = **101 + 2 = 103**, miss/miss = **101 + 102 = 203**. (The chapter's 3, 103, 203, 303 set uses a 200-cycle walk, which separates the two mixed cases: with a 200-cycle walk, miss/hit is $201 + 2 = 203$ and miss/miss is $201 + 102 = 303$.) With *your* numbers here, the two mixed cases happen to tie at 103.
>
> **(b)** The **cache** is misbehaving. 8 blocks piling into 2 sets of 2 ways (4 slots) is a **conflict miss** pattern: a power-of-two stride gives few distinct index values. The TLB is fine: 3 pages ≤ 4 entries, so no TLB capacity problem. Padding the rows spreads blocks across more sets and fixes the cache. It is *not* evidence about the TLB, because cache indexing and TLB capacity are independent mechanisms.

### Novel Transfer Challenge

> [!question] **A "huge page" proposal**  
> A server runs a database that scans a 64 MiB table in a loop, touching one byte per 4 KiB page, so each pass touches 16,384 pages. The CPU has a 64-entry TLB with LRU and a 3-level page walk (3 reads per miss). An engineer proposes switching the table to **2 MiB pages** (so the page offset becomes 21 bits, and the table fits in 32 pages).  
> (a) With 4 KiB pages, what is the TLB hit rate in steady state, and how many walk reads does one pass cost?  
> (b) With 2 MiB pages, what changes? Assume the walk for a huge page is still 3 reads, and the data is always present.  
> (c) Name two things the huge-page change does **not** fix or may make worse, using ideas from this chapter.  
> (d) The engineer also says: "Once I remap the table to huge pages and edit the page table, I'm done." What step is missing?

> [!check]- Answer & Why  
> **(a)** TLB reach is $64 \times 4\text{ KiB} = 256\text{ KiB}$, far below the 64 MiB the loop revisits. The loop is a cyclic scan over 16,384 pages with a 64-entry LRU TLB, so every access misses: **0% hit rate**. One pass costs $16{,}384 \times 3 = $ **49,152 walk reads**.
>
> **(b)** The table now spans $64 \text{ MiB} / 2 \text{ MiB} = 32$ pages, which is fewer than 64 entries. After the first pass fills the TLB, **every later access hits**: reach is now $64 \times 2\text{ MiB} = 128\text{ MiB}$, which covers the table. Steady-state walk reads drop to **0 per pass**, and only 32 compulsory misses ($32 \times 3 = 96$ reads) occur at the start. The same bit-slicing applies, with a 21-bit offset (the low 21 bits pass through unchanged) and a smaller page number.
>
> **(c)** Two things it does not fix:
>
> - **Cache behavior is independent.** The data cache still sees 64-byte blocks. A power-of-two stride (4 KiB steps map to few sets) can still cause **conflict misses**, and a working set bigger than the cache still causes **capacity misses**. Fixing the TLB is no evidence of fixing the cache.
> - **Page faults depend on which pages are touched**, not on traversal order or TLB reach. First touches of the 32 huge pages are still demand-paging faults, and each one is now more expensive (a whole 2 MiB must be filled), and zero-fill or storage-served faults remain far costlier than any TLB miss. Eviction would also move 2 MiB at a time.
>
> **(d)** Editing a page-table entry in memory does **not** update the TLB. Stale 4 KiB translations for that region may still be cached, and a hit skips the page table. The OS must **invalidate** the old entries (on every core that may hold them), or the loop may keep using out-of-date translations. ASIDs would not help here: they fix whose entry it is, not whether it is still true.
