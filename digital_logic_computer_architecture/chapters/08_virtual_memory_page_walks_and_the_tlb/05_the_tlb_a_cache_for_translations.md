## The TLB: A Cache for Translations

### Advance Organizer

**Goal.** Given a list of virtual addresses, a TLB size, a page size, and a page-table depth, you will trace the TLB by hand and count three things: hits, misses, and page-walk reads. You will also compute the TLB's reach and judge whether it covers a program's working set.

**Two refreshers (one sentence each).**

- *ch08.it03:* A page walk is the hardware's chain of table reads, one per level of the page table, ending at the last-level entry that holds the frame number plus the present and permission bits.
- *ch07.it04:* Least-recently-used (LRU) replacement means that when a full cache must make room, it evicts the entry that has gone unused the longest.

**Three new ideas.** *TLB entry*, *TLB miss and refill*, and *TLB reach*. "TLB" is short for *translation lookaside buffer*. The name is historical. Treat it as "a small cache of translations."

**The problem it solves.** With a 2-level page table and no shortcut, every memory access costs 2 table reads for the walk plus 1 read for the data you wanted, so 3 reads to get 1 useful value. A program that touches the same pages over and over repeats identical walks. This is the speed gap from ch07.it01, and the cure is the same: keep recent results close.

**Use this procedure when** you are handed an address trace plus TLB capacity, page size, and number of table levels, and must count events or judge whether the TLB is "big enough."

> [!question] Entry Prediction  
> A program loops over six different pages, one access per page, round after round. The TLB holds 4 translations and uses LRU. Four of the six pages always fit, so what fraction of accesses will hit once the loop is running? Make a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > **Zero hits.** The tempting guess is about two-thirds (4 of 6). It fails because LRU evicts the page that has gone unused the longest. In a repeating scan of six pages, that page is exactly the one the loop will ask for next. Each access evicts the entry that is about to be needed, so every access misses. You will trace this below. It is the same thrashing you met with caches in ch07.

### Conceptual Why + Worked Example

#### What a TLB entry holds

A **TLB entry** is one saved translation. Its key is a virtual page number. Its value is the frame number plus the permission bits copied from the page-table entry.

| Field | Example | Role |
| --- | --- | --- |
| Valid bit | 1 | Slot is in use |
| Virtual page number (VPN) | 0x40 | The "tag" compared against the page number of each access |
| Frame number | 0x1A2 | Where that page lives in physical memory |
| Permission bits | read/write | Checked on each use |

> **Misconception refuted: "the TLB caches program data."** It does not. An entry maps *page number to frame number* and nothing else. Suppose a program reads the array element at 0x40004. A TLB hit on VPN 0x40 only tells the hardware the physical address is $0x1A2 \times 4096 + 4 = $ `0x1A2004`. The value stored at that address still comes from memory (or the data cache). The TLB answers "where?", never "what?"

#### Hit, miss, refill

- **Hit:** the access's page number matches a valid entry. The frame comes straight from the entry, with **0 walk reads**.
- **Miss and refill:** no entry matches. The hardware page walk runs, costing one read per table level. It finds the frame, and the **refill** stores a new entry for that page, evicting the LRU entry if every slot is full. The new entry becomes the most recently used.

```mermaid
flowchart TD
  A["Virtual address: page number + offset"] --> B{"Page number in TLB?"}
  B -- "hit" --> C["Frame number taken from TLB entry"]
  B -- "miss" --> D["Hardware page walk: one table read per level"]
  D --> E{"Present bit = 1 and access permitted?"}
  E -- "yes" --> F["Refill: store new entry, evict LRU if full"]
  F --> C
  E -- "no" --> G["Exception raised, e.g. page fault when present bit = 0"]
  C --> H["Physical address = frame + offset"]
```

This diagram shows the whole procedure. The miss path leads to either a refill or an exception, and those are different outcomes.

#### The procedure

1. **Split the address.** With 4 KiB pages ($2^{12}$ bytes), the offset is 12 bits. That is 3 hex digits, since each hex digit is 4 bits. The VPN is the address with its last 3 hex digits removed.
2. **Look up the VPN** in the TLB. If it is there, record a hit and mark that entry most recently used.
3. **On a miss,** add one walk read per table level to your tally.
4. **Refill.** Use a free slot if one exists, otherwise evict the LRU entry. The new entry becomes the most recently used.
5. **Tally:** hits, misses, and walk reads $= \text{misses} \times \text{levels}$.

#### Worked example: the anchor

**Setup.** A 6-row matrix `M` starts at virtual address 0x40000. Each row is exactly 4096 bytes (0x1000), so each row is one page. Elements are 4 bytes. The TLB has 4 entries, is fully associative with LRU, and starts empty. The page table has 2 levels, and every page is present and permitted. The loop reads down columns:

```
for col in 0..1:
    for row in 0..5:
        total = total + M[row][col]
```

The address is $\text{base} + \text{row} \times 4096 + \text{col} \times 4$. Dropping the last three hex digits gives the VPN, so the loop touches pages 0x40 through 0x45. The state column lists the TLB's contents from least recent to most recent.

| # | Address | VPN | Result | TLB after (LRU → MRU) | Walk reads |
| --- | --- | --- | --- | --- | --- |
| 1 | 0x40000 | 40 | miss | 40 | 2 |
| 2 | 0x41000 | 41 | miss | 40 41 | 2 |
| 3 | 0x42000 | 42 | miss | 40 41 42 | 2 |
| 4 | 0x43000 | 43 | miss | 40 41 42 43 | 2 |
| 5 | 0x44000 | 44 | miss, evict 40 | 41 42 43 44 | 2 |
| 6 | 0x45000 | 45 | miss, evict 41 | 42 43 44 45 | 2 |
| 7 | 0x40004 | 40 | miss, evict 42 | 43 44 45 40 | 2 |
| 8 | 0x41004 | 41 | miss, evict 43 | 44 45 40 41 | 2 |
| 9 | 0x42004 | 42 | miss, evict 44 | 45 40 41 42 | 2 |
| 10 | 0x43004 | 43 | miss, evict 45 | 40 41 42 43 | 2 |
| 11 | 0x44004 | 44 | miss, evict 40 | 41 42 43 44 | 2 |
| 12 | 0x45004 | 45 | miss, evict 41 | 42 43 44 45 | 2 |

**Why the key rows behave this way.**

- **Rows 1–4:** empty slots exist, so refills evict nothing.
- **Row 5:** the TLB is full. The LRU entry is 40, so it is evicted.
- **Row 7:** the loop returns to page 0x40, which row 5 just evicted. Every later row repeats this pattern. The page being requested is always the one evicted six accesses ago.

**Totals:** 0 hits, 12 misses, $12 \times 2 = 24$ walk reads. In ch07 vocabulary, the first six misses are compulsory (first touches) and the rest are capacity misses. A fully associative TLB has no conflict misses.

#### TLB reach

**TLB reach** is how much memory the TLB can cover at once:

$$
\text{reach} = \text{entries} \times \text{page size} = 4 \times 4\text{ KiB} = 16\text{ KiB}
$$

The loop's working set is $6 \times 4\text{ KiB} = 24\text{ KiB}$, which is more than the reach, and that is why it thrashes.

**Contrast: the same matrix, read along rows.** Consecutive elements share a page (spatial locality from ch07.it01):

| # | Address | VPN | Result | Walk reads |
| --- | --- | --- | --- | --- |
| 1 | 0x40000 | 40 | miss (refill: VPN 0x40 → frame 0x1A2) | 2 |
| 2 | 0x40004 | 40 | hit | 0 |
| 3 | 0x40008 | 40 | hit | 0 |
| 4 | 0x4000C | 40 | hit | 0 |

A page holds $4096 / 4 = 1024$ elements. That is 1 miss followed by 1023 hits, and only 2 walk reads for the whole page.

### Faded Example

**Setup.** The TLB has 4 entries with LRU and starts empty. Pages are 4 KiB, and the page table has **3 levels**, so each miss costs 3 reads. A loop scans five pages, VPNs 0x10 through 0x14, twice. Rows 1–5 are done. Complete rows 6–10, then answer (a) and (b).

> [!question] Complete the trace
>
| # | VPN | Result | TLB after (LRU → MRU) | Walk reads |
| --- | --- | --- | --- | --- |
| 1 | 10 | miss | 10 | 3 |
| 2 | 11 | miss | 10 11 | 3 |
| 3 | 12 | miss | 10 11 12 | 3 |
| 4 | 13 | miss | 10 11 12 13 | 3 |
| 5 | 14 | miss, evict 10 | 11 12 13 14 | 3 |
| 6 | 10 | ? | ? | ? |
| 7 | 11 | ? | ? | ? |
| 8 | 12 | ? | ? | ? |
| 9 | 13 | ? | ? | ? |
| 10 | 14 | ? | ? | ? |
>
> (a) Total hits, misses, and walk reads? (b) Reach versus the five-page working set?
>
> > [!check]- Answer & Why
> >
> > | # | VPN | Result | TLB after (LRU → MRU) | Walk reads |
> > | --- | --- | --- | --- | --- |
> > | 6 | 10 | miss, evict 11 | 12 13 14 10 | 3 |
> > | 7 | 11 | miss, evict 12 | 13 14 10 11 | 3 |
> > | 8 | 12 | miss, evict 13 | 14 10 11 12 | 3 |
> > | 9 | 13 | miss, evict 14 | 10 11 12 13 | 3 |
> > | 10 | 14 | miss, evict 10 | 11 12 13 14 | 3 |
> >
> > **(a)** 0 hits, 10 misses, $10 \times 3 = 30$ walk reads. In each row, the VPN requested is the one evicted by the row before it. Walk reads scale with the number of levels (3 here, not 2), and hits cost none.
> >
> > **(b)** Reach is $4 \times 4 = 16$ KiB and the working set is $5 \times 4 = 20$ KiB. A working set that exceeds the reach by even one page is enough to thrash a cyclic scan under LRU.

### Boundary Conditions & Failure Modes

> **Misconception refuted: "a TLB miss and a page fault are the same event."** They are different.
>
> - A **TLB miss** means the translation is not cached. The hardware walks the table. If the page is present and permitted, the walk succeeds, the TLB refills, and the program never notices.
> - A **page fault** happens only when the walk finds present bit = 0. It raises an exception, the OS gets involved, and the instruction restarts (ch08.it03).
> - Almost all TLB misses are not page faults. In this unit, every miss you traced was a successful refill.

**Where the procedure breaks or needs care:**

- **Not-present page.** The walk ends in an exception, not a refill. There is no frame to record, so no entry is created. The restarted access misses again and walks again. A permission violation also raises an exception, never a silent refill.
- **Reach is a comparison, not a guarantee.** A working set smaller than the reach still pays one miss per page on first touch. A working set larger than the reach only thrashes if the access pattern cycles through it. Access patterns that stay inside a few pages at a time still hit often. Compare reach to the pages the loop actively revisits, not to all of memory.
- **Uniform page size assumed.** The formula assumes every entry covers one page of the same size. Some systems offer larger pages, which raise reach. That is outside this unit.
- **Model simplifications.** Real TLBs are not always fully associative with perfect LRU. [Inference] Many use set-associative layouts or approximate LRU, and details vary by processor. The 4-entry size here is chosen for hand tracing, not as a real-world figure.
- **Hardware refill assumed.** Some processor designs let software perform the walk and refill. This unit assumes hardware does it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A TLB has **3 entries**, is fully associative with LRU, and starts empty. Pages are 4 KiB, the page table has 2 levels, and every page is present and permitted. The access trace is:
>
> `0x7000, 0x7FF8, 0x8000, 0x7004, 0x9000, 0xA000, 0x8008, 0x7010, 0x9004, 0xA008`
>
> **(a)** Build the trace table. Give total hits, misses, and walk reads. **(b)** What is the TLB's reach, and how does it compare with the 4 distinct pages touched? **(c)** Suppose that on access 6 (0xA000) the walk found present bit = 0 in the *last-level* table entry. Is that a TLB miss, a page fault, or both? How many walk reads does that access cost in total, and what does the TLB hold afterward?
>
> > [!check]- Answer & Why  
> > **(a)**
> >
> > | # | Address | VPN | Result | TLB after (LRU → MRU) | Walk reads |
> > | --- | --- | --- | --- | --- | --- |
> > | 1 | 0x7000 | 7 | miss | 7 | 2 |
> > | 2 | 0x7FF8 | 7 | hit | 7 | 0 |
> > | 3 | 0x8000 | 8 | miss | 7 8 | 2 |
> > | 4 | 0x7004 | 7 | hit | 8 7 | 0 |
> > | 5 | 0x9000 | 9 | miss | 8 7 9 | 2 |
> > | 6 | 0xA000 | A | miss, evict 8 | 7 9 A | 2 |
> > | 7 | 0x8008 | 8 | miss, evict 7 | 9 A 8 | 2 |
> > | 8 | 0x7010 | 7 | miss, evict 9 | A 8 7 | 2 |
> > | 9 | 0x9004 | 9 | miss, evict A | 8 7 9 | 2 |
> > | 10 | 0xA008 | A | miss, evict 8 | 7 9 A | 2 |
> >
> > Total: **2 hits, 8 misses, 16 walk reads.** Access 2 hits because 0x7FF8 is still inside page 7 (0x7000–0x7FFF). Access 4 hits and refreshes page 7, which makes 8 the LRU entry. That decides which page is evicted at access 6.
> >
> > **(b)** Reach $= 3 \times 4 = 12$ KiB. The four pages 7, 8, 9, and A span 16 KiB, which exceeds the reach, so evictions are inevitable.
> >
> > **(c)** It is **both**, in sequence. The TLB missed first, which triggered the walk. The walk then found the page not present, which is a page fault. The failed walk reads both levels (2 reads) before discovering present bit = 0. After the OS brings the page in, the restarted access misses the TLB again and walks again (2 more reads), then refills. That access costs **4 walk reads** in total. After the failed walk the TLB is unchanged, because no entry could be created without a frame. The entry for page A is added only after the restart succeeds.

> [!question] Transfer (novel case)  
> Return to the anchor: the 4-entry TLB and the column-order scan of the six 4 KiB rows starting at 0x40000, now with **8 KiB pages** and the same 2-level table. (This is a thought experiment, so assume the page-table structure otherwise works as before.) Find the new reach, the VPNs touched, and the totals for the same 12 accesses.
>
> > [!check]- Answer & Why  
> > With 8 KiB pages the offset is 13 bits, so the VPN is $\text{address} \gg 13$. The new reach is $4 \times 8 = 32$ KiB, which is at least the 24 KiB working set. Row addresses 0x40000 and 0x41000 both lie in 0x40000–0x41FFF, so rows 0–1 share VPN 0x20. Rows 2–3 share VPN 0x21 and rows 4–5 share VPN 0x22, so only **3 pages** are touched. The base 0x40000 is a multiple of 8 KiB, so this grouping is exact.
> >
> > Column 0 gives miss, hit, miss, hit, miss, hit. Column 1 touches the same three pages, which are all still in the TLB, so all 6 accesses hit. Totals: **3 misses, 9 hits, 6 walk reads**, compared with 12 misses and 24 walk reads at 4 KiB. Doubling the page size doubled the reach and shrank the working set (counted in pages) from 6 to 3. Both changes moved the loop from thrashing to almost entirely hits.

### Retention Anchors

| Trigger | Action |
| --- | --- |
| Address arrives | Drop the offset digits to get the VPN, then look it up |
| Hit | 0 walk reads, and the entry becomes most recently used |
| Miss | Walk reads $=$ levels, then refill, evicting LRU if full |
| "Is it big enough?" | Reach $=$ entries $\times$ page size, compared with the pages the loop keeps revisiting |

**Invariants.**

- A TLB entry stores a translation (VPN → frame plus permissions), never data.
- Walk reads $=$ misses $\times$ levels.
- A TLB miss on a present, permitted page is not a page fault.

**Common error traps.**

- Counting walk reads on hits.
- Forgetting a hit makes that entry most recently used, which changes who gets evicted next.
- Treating addresses inside the same page as different VPNs (0x7000 and 0x7FF8 are one page).
- Assuming that "most pages fit" means most accesses hit. A cyclic scan larger than capacity under LRU can miss every time.
