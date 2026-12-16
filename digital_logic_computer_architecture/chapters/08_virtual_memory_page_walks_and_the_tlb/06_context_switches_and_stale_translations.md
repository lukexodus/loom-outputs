## Context Switches and Stale Translations

### Advance Organizer

**Where this fits.** In the previous unit you met the TLB: a small, fast hardware table that remembers recent virtual-page-to-frame translations, so a hit skips the page walk (the memory reads needed to follow the page table). This unit asks a question the TLB design raises: **what if a remembered translation is no longer correct?**

**Terms used below.**

- A **process** is a running program with its own private page table. Each process behaves as if it owns the whole virtual address space.
- A **context switch** is when the operating system (OS) stops one process and starts another. Part of the switch is loading the new process's page-table address into the page-table root register.

**The problem.** The TLB is a copy of translations, and a copy can go out of date or belong to someone else. This unit introduces three tools for handling that:

- **TLB flush:** clear every entry.
- **Address-space identifier (ASID):** a label on each entry saying which process it belongs to.
- **Entry invalidation:** clear one specific entry.

> [!question] Entry Prediction  
> Process A runs and touches virtual page `0x00402`, so the TLB now holds "page `0x00402` → frame `0x0150`". The OS performs a context switch to process B. B's own page table maps its virtual page `0x00402` to frame `0x0390`. The TLB entries have only three fields: valid, virtual page number, frame. B now reads address `0x00402A10`. Which frame does the access use, and does the TLB hardware notice anything wrong?

> [!check]- Answer & Why  
> The access **hits** and uses frame `0x0150`, which is A's memory. The hardware notices nothing. It compares only the virtual page number, and `0x00402` equals `0x00402`. The switch changed the page-table root register, but nothing connects that register to the stored entries. A TLB that holds only valid, page number, and frame cannot tell whose translation it is looking at.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two programs, one page number

Pages are 4 KiB, so the offset is $\log_2 4096 = 12$ bits, which is three hex digits. In a 32-bit address the top 20 bits (five hex digits) are the virtual page number (VPN). For `0x00402A10`:

- VPN = `0x00402`
- offset = `0xA10`

Both processes use this address, but their page tables send it to different frames:

| Process | VPN `0x00402` maps to | Physical address of `0x00402A10` |
| --- | --- | --- |
| A | frame `0x0150` | `0x00150A10` |
| B | frame `0x0390` | `0x00390A10` |

The offset passes through unchanged. Only the page number is replaced. If B hits A's leftover entry, it reads `0x00150A10` instead of `0x00390A10`. That is wrong data, and it also breaks the isolation between processes.

#### Fix 1: flush

On every switch to a different process, the OS clears the valid bit of every entry. This is a **TLB flush**. Afterward B finds nothing for `0x00402`, so it misses, walks B's page table, and fills the correct entry. This is correct, but it throws away entries that were fine.

#### Fix 2: label the entries

Each entry gets an extra **ASID** field. The hardware also has a "current ASID" register that the OS sets on each context switch. A hit now needs **valid, VPN equal, and entry ASID equal to the current ASID**. A's entry stays in the TLB but is invisible to B, and it becomes visible again when A returns.

#### Representational: the trace

Assumptions, stated as defaults: the TLB has 8 entries, a page walk is 2 memory reads (a 2-level table), and one memory read takes 100 ns. A and B each run two time slices, alternating A, B, A, B. In each slice the process touches VPNs `0x00402, 0x00403, 0x00404` and then touches all three again (6 accesses).

| Slice | Running | Walks, flush design | Walks, ASID design | Why (ASID design) |
| --- | --- | --- | --- | --- |
| 1 | A | 3 | 3 | empty TLB, 3 first touches |
| 2 | B | 3 | 3 | A's entries have the wrong ASID |
| 3 | A | 3 | 0 | A's entries survived, still tagged A |
| 4 | B | 3 | 0 | B's entries survived |
| **Total** |  | **12** | **6** |  |

Over the 24 accesses:

- The flush design has 12 hits, a 50% hit rate, and 12 × 2 = 24 walk reads.
- The ASID design has 18 hits, a 75% hit rate, and 6 × 2 = 12 walk reads.
- The ASID design saves 12 reads, which is 1,200 ns.

#### Abstract: two questions

A cached translation is usable only if both answers are yes:

1. **Identity:** was this entry copied for the process running now?
2. **Freshness:** is the page-table entry it was copied from still unchanged?

Flushing and ASIDs both answer the identity question. Flushing does it by brute force, and ASIDs do it by labeling. Neither one answers the freshness question. Freshness is the job of entry invalidation, covered below.

#### Faded example

Schedule: A, A, B, A. The same 3 pages are touched in each slice, and the TLB has 8 entries. In the flush design the OS flushes only when the running process **changes**, and the TLB is empty at the start.

> [!question] Step 1 (partly done for you)  
> Slice 1 (A) costs 3 walks. How many walks does slice 2 (A again) cost in the flush design?

> [!check]- Answer & Why  
> **0 walks.** The process did not change, so no flush occurs. A's three entries are still valid, and both the VPN and the identity are right.

> [!question] Step 2  
> Finish both designs. What are the total walks for the flush design and for the ASID design?

> [!check]- Answer & Why  
> **Flush: 3 + 0 + 3 + 3 = 9 walks.** Slice 3 (B) flushes A's entries and needs 3 walks. Slice 4 (A) flushes B's entries and needs 3 walks again.  
> **ASID: 3 + 0 + 3 + 0 = 6 walks.** Slice 4 reuses A's surviving entries. Six entries in total fit in 8 slots, so nothing was evicted.

### First-Principles Mechanism & Misconceptions

#### How the hardware decides

```mermaid
flowchart TD
  VA["Virtual address = VPN + offset"] --> CMP{"Entry valid AND VPN equal AND entry ASID equals current-ASID register?"}
  CMP -->|yes| HIT["Use frame stored in entry"]
  CMP -->|no| WALK["Page walk from root register"]
  WALK --> REFILL["Write new entry: VPN, ASID, frame"]
  REFILL --> HIT
  SW["OS: context switch"] -.->|"flush: clear all valid bits, or set current-ASID register"| CMP
  ED["OS: edit a page-table entry"] -.->|"invalidate the matching entry"| CMP
```

*(Diagram: the hit test, and the two places where OS actions reach into the TLB. Without ASIDs, drop the ASID comparison and rely on flushing.)*

The mechanism is simple. The TLB is only a table of stored copies, and **hardware reads the page table only on a miss**. The only way to change what a hit returns is for the OS to change the stored entries, or the identity label, on purpose.

#### Misconception: "Editing a page-table entry in memory updates the TLB"

> [!question] Predict  
> Process A has an entry "VPN `0x00403` → frame `0x0151`" cached in the TLB. Memory is short, so the OS evicts that page to storage, clears the present bit in A's page-table entry, and gives frame `0x0151` to process B for new data. It does **not** touch the TLB. A then loads from `0x00403C00`. What happens?

> [!check]- Answer & Why  
> A **hits** the stale entry and reads physical address `0x00151C00`. That address is now B's data. There is **no page fault**, because the present bit lives in the page table, and the page table is never consulted on a hit. A reads another process's data, or writes over it, and nothing signals an error.

**Refute.** The OS's edit is an ordinary store into memory. The TLB sits on the translation path, and no circuit watches stores to page-table memory. So the in-memory table and the TLB copy can disagree indefinitely.

**Repair.** After changing a page-table entry, the OS must **invalidate** the matching TLB entry. Entry invalidation clears the valid bit of the one entry whose VPN (and ASID) match. Processors provide an instruction for this, and its exact form varies by family. The order is edit first, then invalidate. If it were reversed, any access to that page in between would refill the old translation. After the repair, A's next access misses and walks. The walk finds present = 0 and raises a page fault, which is the behavior you wanted.

#### Boundary conditions

- **ASIDs are finite.** With an $n$-bit ASID there are $2^n$ labels. When the OS needs one more process than the labels allow, it must reuse a label. Before reuse, it must invalidate every entry carrying that label, or flush everything. Otherwise the new process would hit the old owner's entries.
- **ASIDs share capacity.** They save refills only if the combined working set still fits. Otherwise entries get evicted anyway (see exit check 3).
- **ASIDs do not give freshness.** After A's mapping changes, the stale entry still carries A's correct ASID, so the ASID test passes.
- **Multicore.** Each core has its own TLB. If the OS on core 0 edits a page-table entry and invalidates core 0's entry, core 1 may still hold the stale copy. The OS must also ask the other cores to invalidate it. This inter-core request is commonly called a *TLB shootdown*.

### Contrasting Cases

| Case | Trigger | Which question fails? | Action | Cost |
| --- | --- | --- | --- | --- |
| 1. Switch A→B, no ASIDs | different process now runs | Identity | Flush all entries | Every page B touches misses once |
| 2. Switch A→B, with ASIDs | different process now runs | Identity | Write B's ASID to the register; remove nothing | B's first touches miss; A's entries survive |
| 3. Evict or remap one page of A | page-table entry edited | Freshness | Invalidate that entry (VPN + ASID match) | One later miss, for that page |
| **Non-example a.** A runs, is rescheduled, A runs again | same process | Neither | Nothing | Flushing here is pure waste |
| **Non-example b.** Use the ASID mechanism to fix a stale mapping | edit in A's own table | Freshness, which ASIDs do not test | ASIDs cannot help; invalidate instead | The stale entry still passes the ASID test |

Cases 1 and 2 are the same problem solved at different cost. Case 3 is a different problem. Non-example b is the common mistake of treating identity and freshness as one question.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the full hit condition in a TLB with ASIDs. Then explain why a stale entry left behind after an OS edit still hits.

> [!check]- Answer & Why  
> A hit needs valid, VPN equal, and entry ASID equal to the current ASID. A stale entry for the *same* process still satisfies all three tests. The tests check who the entry belongs to, not whether the page-table entry it was copied from has changed. Only invalidation removes it.

> [!question] 2. Discrimination  
> For each event, choose one action: flush all, set the ASID register only, invalidate one entry, or nothing. The TLB has ASIDs except in (i).  
> (i) A switch to B on a TLB without ASIDs. (ii) A switch to B. (iii) The OS makes one page of A read-only, and A's cached entry allowed writes. (iv) A's time slice ends and A is immediately rescheduled.

> [!check]- Answer & Why  
> (i) Flush all, since there is no label to separate owners. (ii) Set the ASID register only; entries stay, and B can't see A's. (iii) Invalidate that one entry. Otherwise A could keep writing through the stale permission, and the ASID is unchanged so it can't help. (iv) Nothing, since the same process continues and its entries are still correct.

> [!question] 3. Novel transfer  
> Three processes A, B, C each use 2 pages (6 different translations in all). The schedule is A, B, C, A, B, C, and each slice touches its 2 pages once. Compare walks for (a) a flush design, (b) an ASID design with an 8-entry TLB, and (c) an ASID design with a 4-entry TLB and least-recently-used replacement.

> [!check]- Answer & Why  
> (a) Flush: 6 slices × 2 = **12 walks**. (b) ASID with 8 entries: the first round needs 6 walks, and the second round hits everything, so **6 walks**. (c) ASID with 4 entries: slice A fills 2, slice B fills 2 (TLB full), slice C evicts A's two (the least recently used), slice A then evicts B's two, and so on. **Every slice misses twice, giving 12 walks**, the same as flushing. The combined working set (6 entries) exceeds the capacity (4), so the labels cannot help. This is the thrashing pattern you saw in caches.

> [!question] 4. Spiral link: miss classification (ch07.it05)  
> In the flush design of the worked trace, slice 3 (A) misses on pages A already used in slice 1, even though the TLB has 8 slots and only 3 are needed. Can compulsory, capacity, or conflict explain these misses?

> [!check]- Answer & Why  
> No. Compulsory means first-ever touch, but A touched these pages in slice 1. Capacity needs the working set to exceed the size, but 3 pages fit easily in 8 slots. Conflict needs two items competing for one slot, and there is none. The three categories assume entries leave only because of replacement. Here the **OS emptied the table**, so the misses come from the flush itself.

> [!question] 5. Spiral link: addresses and frames (ch08.it01)  
> A's table maps VPN `0x00402` to frame `0x0150`, and B's maps it to frame `0x0390`. Give the physical address for virtual `0x00402A10` for each process. Then say which address B would wrongly use after a stale hit on A's entry.

> [!check]- Answer & Why  
> A: `0x00150A10`. B: `0x00390A10`. Translation replaces only the 20-bit page number with the frame number, and the 12-bit offset `0xA10` is copied unchanged. After a stale hit on A's entry, B would wrongly use `0x00150A10`, A's frame with B's offset.

> [!question] 6. Boundary: other cores  
> On a two-core machine, a process has threads running on both cores. The OS on core 0 changes one of the process's page-table entries and invalidates the entry in core 0's TLB. Is the system now safe? Why or why not?

> [!check]- Answer & Why  
> Not yet. Core 1 has its own TLB and may hold a stale copy, since an invalidation affects only the TLB it runs on. The OS must also get core 1 to invalidate that entry (a shootdown) before the old translation can be considered gone.

### Retention Anchors

- **Primitives.** A TLB entry is a *copy*. A flush clears all entries. An ASID is a per-entry label compared against the current-ASID register. Entry invalidation clears one entry.
- **Causal edges.**
  - A context switch changes the root register, but the TLB does not watch it, so without a flush or ASIDs, stale entries from the old process hit.
  - A hit skips the page table, so a page-table edit cannot take effect until the entry is invalidated or evicted.
  - ASIDs fix identity, not freshness.
  - More labels do not add capacity; if the combined working set is too big, misses return.
- **Two-question test:** *whose* entry is it, and is it *still true*?
- **Refuted misconception:** editing a page-table entry in memory does **not** update the TLB. The OS must invalidate.
- **Boundaries:** ASID bit-width limits (reuse requires invalidation); multicore needs invalidation on every core that may hold the entry.
