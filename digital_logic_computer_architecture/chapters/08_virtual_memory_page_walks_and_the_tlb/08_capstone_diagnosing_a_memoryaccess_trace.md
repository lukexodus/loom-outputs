## Capstone: Diagnosing a Memory-Access Trace

### Advance Organizer

**Where you are.** This is the last unit of the curriculum. You can now build every layer of a load's journey: gates, a pipelined datapath, a cache, a TLB, and a page table. Until now you studied each layer separately. Here you use all of them on one program.

**The problem this unit solves.** A program is slow, and a profiler says "lots of misses." That is a symptom, not a diagnosis. A fix that helps one cause can do nothing for another. You will learn to read code and machine parameters, predict where the time goes, name the cause at each layer, and choose a fix *before* touching hardware.

**Five quick refreshers (one sentence each):**

- **Page faults (ch08.it04):** touching a page whose present bit is 0 raises an exception; the OS makes the page available and the instruction restarts.
- **Stale translations (ch08.it06):** cached translations can outlive the address space they belong to unless flushed or tagged with an address-space identifier (ASID). This unit uses one process, so that cost is absent.
- **One load end to end (ch08.it07):** translate the virtual address (TLB, then a page walk on a miss), then compare the *physical* tag in the cache.
- **Strides and thrashing (ch07.it07):** a fixed stride can funnel many addresses into a few cache sets.
- **Integrated trace (ch06.it05):** each stall source adds cycles on top of the ideal one-cycle-per-instruction rate.

**Two new ideas (the whole budget):**

1. **Cause-by-cause miss diagnosis.** Name the *reason* for each miss class, not just the count.
2. **Predict-then-verify fix.** Write down the predicted effect of a fix on every layer, then check it.

> [!question] Entry Prediction  
> A program sums a $256 \times 256$ matrix of 4-byte integers *column by column*. One column holds only 256 numbers, which is 256 cache blocks or 16 KiB. The cache holds 32 KiB. Predict: after the first column, will later columns mostly hit in the cache? Commit to an answer and a reason before opening the key.

> [!check]- Answer & Why  
> **No. Nearly every access misses.** Data *volume* is not the problem. Data *placement* is. Consecutive column elements are 1 KiB apart, and that stride sends all 256 blocks into just 4 of the 64 sets. Each set has only 8 ways, so each set must hold 64 blocks and thrashes. The cache has room for the column in total, but the addresses cannot use the room. The rest of the unit makes this precise.

### Concrete-to-Abstract Model

**Machine parameters (the packet we diagnose against):**

| Component | Value |
| --- | --- |
| Matrix `A` | $256 \times 256$ `int` (4 B), row-major, base address aligned to 4 KiB |
| Cache | 32 KiB, 64-byte blocks, 8-way, LRU, so 512 blocks in 64 sets |
| Page | 4 KiB |
| TLB | 32 entries, fully associative, LRU, so reach $= 32 \times 4\ \text{KiB} = 128$ KiB |
| Penalties | Cache miss 100 cycles. TLB miss 40 cycles (two page-walk reads at 20 each, assuming page-table entries sit in a nearby cache). First-touch page fault 10,000 cycles |

**Code (reading only):**

```c
for (j = 0; j < 256; j++)        // column
    for (i = 0; i < 256; i++)    // row
        sum += A[i][j];
```

The inner loop compiles to four instructions: `lw`, `addi p, p, 1024`, `add`, `bne`. The `addi` sits between the load and its consumer, so there is no load-use stall (ch05.it05). The loop therefore costs 4 cycles per iteration, which is 262,144 cycles for 65,536 iterations. This is the *base*. Every miss or fault adds to it.

**Step 1: build the trace.** Element `A[i][j]` is at $\text{base} + 1024i + 4j$. Fix $j$ and step $i$: the address jumps by $1024 = 2^{10}$ each access.

**Step 2: split the address into fields.** Offset is bits 0–5, index is bits 6–11, tag is bits 12 and up.

- The $4j$ term is below 1024, so it only touches bits 2–9. It selects the block within a row (bits 6–9) and the byte within a block.
- The $1024i$ term starts at bit 10. It changes index bits 10 and 11 (four values) and the tag.
- So **one column maps to exactly 4 sets**, namely $s + 16k$ for $k = 0..3$ where $s = \lfloor j/16 \rfloor$.

Because index bits 6–11 all lie inside the 12-bit page offset, virtual and physical addresses agree on them. Where the OS places the frames cannot change this picture. [Confirmed]

```mermaid
flowchart TD
  A["Code + machine parameters"] --> B["Step 1: address trace of one inner pass"]
  B --> C["Cache check: blocks per pass vs sets x ways"]
  B --> D["TLB check: pages per pass vs entries"]
  B --> E["Fault check: distinct pages first-touched"]
  C --> F["Fully-associative test: fits in total capacity?"]
  F -->|"fits, yet misses"| G["Conflict misses"]
  F -->|"does not fit"| H["Capacity misses"]
  C --> I["First touch of block: compulsory"]
  D --> J["TLB misses x walk cost"]
  E --> K["Faults x fault cost"]
  G --> L["Tally stall cycles"]
  H --> L
  I --> L
  J --> L
  K --> L
  L --> M["Propose fix, predict every layer, then verify"]
```

**Invariant (the diagnosis ladder).** For each layer, compare what one pass *needs* with what the layer can *hold*:

- **Fully-associative test.** Imagine the same cache with no set restriction. Any miss it would *still* suffer is compulsory (first touch) or capacity. Any *extra* miss in the real cache is a **conflict** miss.
- **TLB test.** Pages touched per pass versus TLB entries (reach).
- **Fault test.** Pages touched for the first time.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: full diagnosis of column-wise traversal

| Step | Reasoning | Result |
| --- | --- | --- |
| 1. Accesses | $256 \times 256$ | 65,536 |
| 2. Compulsory misses | Matrix is $256 \times 256 \times 4 = 256$ KiB, so $256\ \text{KiB} / 64\ \text{B}$ blocks | 4,096 |
| 3. Fully-associative test | One column needs 256 blocks, which is at most 512 capacity. A fully associative cache holds a column, and the next 15 columns reuse the same blocks. | Only the 4,096 compulsory misses |
| 4. Real cache | Each of the column's 4 sets receives $256/4 = 64$ distinct blocks, which is more than 8 ways. LRU evicts each block before its reuse, so every access misses. | 65,536 misses |
| 5. Classify | Capacity $= 0$. Conflict $= 65{,}536 - 4{,}096$ | **61,440 conflict** |
| 6. TLB | A column spans $256 \times 1\ \text{KiB} = 256$ KiB, or 64 pages. That is more than the 128 KiB reach, so each column revisits all 64 pages and misses each time. The 4 rows sharing a page hit after the first. | $64 \times 256 = $ **16,384** |
| 7. Faults | Every page is touched first in column 0; no more faults later | **64** |

**Stall cycles:**

- Cache: $65{,}536 \times 100 = 6{,}553{,}600$
- TLB: $16{,}384 \times 40 = 655{,}360$
- Faults: $64 \times 10{,}000 = 640{,}000$
- Total stalls $= 7{,}848{,}960$

**Total** $= 262{,}144 + 7{,}848{,}960 = \mathbf{8{,}111{,}104}$ cycles. Memory stalls are about 97% of the time.

**Design decisions made, stated rather than left silent:**

- *Should page-walk reads cost 100 cycles (memory) or 20 (cached)?* **Default taken: 20.** Page-table entries are reused heavily, so they often sit in a nearby cache. [Inference]
- *Should the 64 faulting walks also be charged 40 cycles?* **Default taken: yes.** The overlap is under 0.4% of the TLB-miss cycles and changes no conclusion.

#### Faded example: predict the fix

Fix: **swap the loops** so `i` is outer and `j` inner. The inner pass now walks one row at stride 4 bytes. Predict all three counts first.

> [!question] Faded Step  
> Fill in the blanks. (a) Cache misses are given: each 64-byte block serves 16 consecutive ints. How many is that? You are given **4,096**. (b) TLB misses: how many pages does the matrix occupy, and how often is each page entered? (c) Page faults? (d) Total cycles and speedup versus 8,111,104. Show the base, the three stall terms, and the sum.

> [!check]- Answer & Why
>
> - **(b)** 64 pages, each entered once, because the walk is sequential. So **64 TLB misses**, which is $64 \times 40 = 2{,}560$ cycles.
> - **(c)** **64 faults**, the same as before. Every page is still touched once, so the fault count depends on *which pages are used*, not on traversal order. Cost: 640,000.
> - **(a)** cache stalls $= 4{,}096 \times 100 = 409{,}600$.
> - **(d)** $262{,}144 + 409{,}600 + 2{,}560 + 640{,}000 = 1{,}314{,}304$ cycles. Speedup $= 8{,}111{,}104 / 1{,}314{,}304 \approx 6.17\times$.
>
> Faults did not shrink, so they are now 49% of the total. Fixing the larger causes exposes the next one.

#### Misconception repair 1: "One miss-rate number identifies the cause"

Same program, different size. Both rows have a 100% cache miss rate:

|  | $N = 256$ (above) | $N = 1024$ |
| --- | --- | --- |
| Column blocks needed | 256 | 1,024 |
| Fully associative (512 blocks) | Fits, so only compulsory misses | Does **not** fit |
| Dominant cause | Conflict | **Capacity** |
| Fix that works | Padding rows, or loop interchange | Loop interchange or tiling (padding is useless) |

Padding spreads blocks over more sets, but the column still needs 1,024 blocks and the cache has 512 in total. The miss rate cannot tell these two apart. Only the fully-associative test can.

#### Misconception repair 2: "Any change that cuts cache misses also cuts TLB misses"

Try *padding*: add 64 bytes to each row, so a row occupies 1,088 bytes. This is 17 blocks, and 17 is odd, so it shares no factor with 64 sets. Row $i$ lands in set $(17i + c) \bmod 64$, which spreads 256 rows over all 64 sets at 4 blocks per set. That is under 8 ways, so the column now fits.

- **Cache misses:** 4,096 (down 16×).
- **TLB:** the matrix now spans $256 \times 1088 = 278{,}528$ B, which is 68 pages. A column still touches all 68 pages, more than 32 entries, so $68 \times 256 = \mathbf{17{,}408}$ misses, **slightly worse** than before.
- **Faults:** 68.
- **Total** $= 262{,}144 + 409{,}600 + 696{,}320 + 680{,}000 = 2{,}048{,}064$, a speedup of about $3.96\times$. That is real but well short of interchange's $6.17\times$.

Padding repaired the cache's *indexing*. The TLB's problem is a *page-count* problem: the pass touches more pages than the TLB holds. The two layers have different capacity rules, so they need different repairs.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In two or three sentences, explain: (1) why the fully-associative test separates conflict from capacity misses, and (2) what quantity decides whether a loop change helps the TLB, as opposed to the cache.

> [!check]- Answer & Why  
> (1) The fully-associative cache has the same capacity but no placement restriction. A miss it still suffers cannot be blamed on placement, so it is compulsory or capacity. Any *additional* misses in the real cache exist only because of set mapping, which is the definition of conflict. (2) For the TLB, what matters is the number of distinct *pages* touched in one pass compared with the TLB's entry count (its reach). A change helps only if it reduces pages per pass or makes accesses within a page consecutive. A change that spreads blocks across cache sets does neither.

> [!question] Novel Application  
> New machine: 64 KiB cache, 64-byte blocks, **16-way**, LRU, so 1,024 blocks in 64 sets. Same 32-entry TLB, 4 KiB pages, same penalties (100 / 40 / 10,000) and 4-cycle loop. The matrix is $512 \times 512$ `int`, page-aligned, summed **column by column**.
>
> 1. Which sets does one column use, and does the column fit in a fully-associative cache of this size?
> 2. Give compulsory, conflict, and capacity misses, plus TLB misses and page faults.
> 3. Compute total cycles. Then predict the result of (a) padding each row by one block and (b) loop interchange, on all three counts.

> [!check]- Answer & Why  
> **1.** A row is 2 KiB. Stride $2048 = 2^{11}$ changes only index bit 11 (the $4j$ term touches bits 2–10). So a column uses **2 sets** with $256$ blocks each, far more than 16 ways. The column needs 512 blocks, which is at most 1,024, so a fully-associative cache would hold it.
>
> **2.** Accesses $= 262{,}144$. Compulsory $= 1\ \text{MiB}/64\ \text{B} = 16{,}384$. All accesses miss, so conflict $= 245{,}760$ and capacity $= 0$. Pages: 2 rows per page gives 256 pages per column, above 32 entries, so $256 \times 512 = 131{,}072$ TLB misses. Faults $= 256$ pages.
>
> **3.** Stalls: $26{,}214{,}400 + 5{,}242{,}880 + 2{,}560{,}000 = 34{,}017{,}280$. Base $= 262{,}144 \times 4 = 1{,}048{,}576$. **Total $= 35{,}065{,}856$.**
>
> **(a) Padding:** row $= 33$ blocks (odd), so a column spreads over all 64 sets at $512/64 = 8$ blocks per set, under 16 ways. Cache misses fall to 16,384. The matrix spans $512 \times 2112 = 1{,}081{,}344$ B, which is 264 pages, so TLB misses are **135,168** (worse) and faults are 264. Total $= 1{,}638{,}400 + 5{,}406{,}720 + 2{,}640{,}000 + 1{,}048{,}576 = 10{,}733{,}696$, a speedup of about $3.27\times$.
>
> **(b) Interchange:** cache misses 16,384, TLB misses 256, faults 256. Total $= 1{,}638{,}400 + 10{,}240 + 2{,}560{,}000 + 1{,}048{,}576 = 5{,}257{,}216$, a speedup of about $6.67\times$. Cache and TLB both improve, because the pass now stays inside one page at a time.
>
> The wrong instinct is "fewer cache misses means a faster program overall." The TLB column shows it can fail.

### Retention Anchors

**Core primitives**

- A diagnosis needs three counts: blocks and sets touched per pass, pages touched per pass, and first-touched pages.
- **Fully-associative test:** same capacity, no placement rule. Extra misses are conflict.
- **TLB reach** $=$ entries $\times$ page size. A pass that touches more pages than entries misses on every page entry.

**Causal edges**

- Power-of-two stride $\to$ few distinct index values $\to$ conflict misses even when total data fits.
- Working set larger than capacity $\to$ capacity misses; padding cannot fix this.
- Cache indexing and TLB capacity are independent mechanisms. A fix at one layer is not evidence of a fix at the other.
- Page faults depend on which pages are touched, not on traversal order.

**Predict-then-verify**

- Write predicted counts for cache misses, TLB misses, and faults, *plus* total cycles, before running anything. A mismatch tells you which assumption (size, penalty, replacement policy) was wrong.

**Boundary conditions**

- This paper model is a **hypothesis**. Confirm it with hardware performance counters, for example `perf stat` on Linux. Exact event names for L1 and TLB misses vary by CPU. [Inference]
- Real machines add an L2/L3 behind L1, so a flat 100-cycle L1 miss penalty likely overstates cost. [Inference]
- Hardware prefetchers exist. Their effect on a strided column walk depends on the CPU and may hide part of the cost. [Unverified for any specific machine]
- If cache index bits extend above the page offset (bit 11 and up), physical frame placement affects set mapping, and the exact set-by-set analysis above no longer holds. [Confirmed]
- This unit assumes a single process with no context switches. Flushes or ASID effects (ch08.it06) would add TLB misses. [Confirmed]
