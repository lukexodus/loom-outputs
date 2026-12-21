## Multi-Level Page Tables

### Advance Organizer

**Goal.** Given a virtual address and a table layout, you will be able to:

1. Split the address into per-level index fields.
2. Walk the tree of tables one level at a time, stopping where an entry is not present.
3. Count how much memory the tables occupy.

**Prerequisites (one-line refreshers).**

- *ch00.it08, Ordered Trees and Graph Cycles:* a tree is nodes joined by child links, and you reach a node by following links from the root.
- *ch03.it02, Paging by Hand:* a virtual address is a virtual page number (VPN) plus an offset, and a single-level table maps each VPN to a frame.
- *ch03.it03, Permissions and Faults:* each entry has a present bit and permission bits, and a bad access triggers a page fault.
- *Spiral link, ch00.it04:* splitting a number into fields with shifts and masks is the only arithmetic here, applied more than once.

**Use this procedure when** a trace or design question asks "what does this address translate to?", "where does the walk fail?", or "how much memory do the tables cost?"

**New ideas this unit (three):**

- **Page-table tree:** tables that point to other tables.
- **Per-level index fields:** each level of the tree consumes its own slice of the address bits.
- **Sparse allocation of tables:** tables for empty regions are never built.

---

> [!question] Entry Prediction  
> A 32-bit process uses 4 KiB pages and 4-byte table entries. A single-level table has $2^{20}$ entries, so it costs $2^{20} \times 4\text{ B} = 4\text{ MiB}$ for every process.
>
> This process touches only **3 pages**, in three far-apart places (code near the bottom, heap in the middle, stack near the top). Suppose you could redesign the table so empty regions cost nothing. Roughly how much table memory would it need?
>
> (a) 4 MiB (b) about 2 MiB (c) tens of KiB (d) a few bytes
>
> Also say why the obvious fix, "cut the one big array into two halves", would not save anything.

> [!check]- Answer & Why  
> **(c).** The design below needs about **16 KiB**: one 4 KiB top table plus three 4 KiB bottom tables.
>
> Cutting one array into two halves keeps every entry, so it saves nothing. A flat array cannot have holes, because the VPN is used as a position in it, so unused positions must still exist. The saving comes from making holes *possible*: a top-level entry that says "nothing here" replaces a whole block of entries that would all be not-present.

---

### Conceptual Why + Worked Example

#### Why the flat table wastes memory

With a 12-bit offset, a 32-bit address leaves a 20-bit VPN. The flat table needs $2^{20}$ entries because any VPN might be used. Real processes use a few clusters of pages with huge gaps between them, and the gaps still cost full entries.

**The fix.** Split the 20-bit VPN into two 10-bit **index fields**:

- The top 10 bits pick an entry in a **root table**.
- That entry says where a **leaf table** is. A leaf table is a table whose entries hold data-page frames.
- The next 10 bits pick an entry in that leaf table.

Following root entry → leaf table → data frame is called a **page-table walk**. The set of tables joined this way is the **page-table tree**.

**Why 10 bits.** A table of $2^{10}$ entries at 4 bytes each is $2^{12} = 4096$ B, exactly one page. Every table therefore fits in one frame and can sit anywhere in physical memory.

**The saving.** One leaf table covers $2^{10}$ pages × 4 KiB = 4 MiB of address space. If none of those pages is mapped, the kernel does not build that leaf table. It marks the root entry *not present*. This is **sparse allocation of tables**.

#### A toy machine you can trace by hand

| Property | Value |
| --- | --- |
| Virtual address | 12 bits = 3 hex digits |
| Page size | 16 bytes, so offset = 4 bits = last hex digit |
| VPN | 8 bits, split into 4 + 4 |
| Top index | first hex digit |
| Leaf index | second hex digit |
| Entry size | 1 byte, so a 16-entry table = 16 bytes = one frame |
| Physical address | frame number in hex, then the offset digit |

Each field is exactly one hex digit, which keeps the bit-splitting easy to read.

```mermaid
flowchart TD
  BASE["Page-table base register<br/>holds frame 0x20"] --> ROOT
  ROOT["Root table (frame 0x20)<br/>[0x0] = frame 0x21<br/>[0xA] = frame 0x22<br/>[0xF] = frame 0x23<br/>13 other entries: not present"]
  ROOT -->|"index 0x0"| LA["Leaf table A (frame 0x21)"]
  ROOT -->|"index 0xA"| LB["Leaf table B (frame 0x22)"]
  ROOT -->|"index 0xF"| LC["Leaf table C (frame 0x23)"]
  LA -->|"index 0x0"| P1["Data frame 0x11"]
  LB -->|"index 0x3"| P2["Data frame 0x5C"]
  LB -->|"index 0x4"| P3["Data frame 0x5D"]
  LC -->|"index 0xF"| P4["Data frame 0x7F"]
```

Entries not drawn are not present.

#### Worked example: translate `0xA3C`

**Step 0, find the root.** The page-table base register holds 0x20. The hardware needs a fixed starting point, and each process has its own root. Switching processes means loading a different value here, which swaps the whole tree at once.

**Step 1, split the address** with the same mask-and-shift you used in ch00.it04:

- top = `(0xA3C >> 8) & 0xF` = **0xA**
- leaf = `(0xA3C >> 4) & 0xF` = **0x3**
- offset = `0xA3C & 0xF` = **0xC**

**Step 2, read root entry 0xA** (memory read #1). It is present and holds 0x22. An upper-level entry's job is to say which frame holds the next table, so leaf table B is in frame 0x22.

**Step 3, read entry 0x3 of frame 0x22** (read #2). It is present and holds data frame **0x5C**.

**Step 4, form the physical address.** The frame is 0x5C and the offset is carried over unchanged: **PA = 0x5CC**. The offset is a position inside the page, so it is the same in virtual and physical space. The program then makes its data access (read #3).

#### Where the walk stops

| Virtual address | Top | Leaf | Outcome |
| --- | --- | --- | --- |
| `0xA7C` | A | 7 | Root entry is present, but leaf entry 7 of table B is **not present**. Page fault after 2 reads. |
| `0x53C` | 5 | (never used) | Root entry 5 is **not present**. Page fault after 1 read. No leaf table exists for it, and none is needed. |

This is the same fault mechanism as ch03.it03, but it can now fire at either level. The CPU reports the original virtual address in both cases.

**Memory count.** The tree has 1 root + 3 leaves = 4 tables × 16 entries = **64 entries**. The flat table needs **256**.

---

#### The same idea at x86-64 scale

x86-64 uses 4 KiB pages and **8-byte** entries. An entry holds a frame number plus flag bits (present, writable, accessed, dirty, and others). One table is 4096 B / 8 B = 512 entries = $2^9$, so each index field is **9 bits**. That gives four index fields and a 12-bit offset: 9 + 9 + 9 + 9 + 12 = 48 bits.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 140" role="img" aria-label="Four-level split of a 48-bit virtual address (svg_diagram)">  
<title>48-bit x86-64 virtual address split into four 9-bit indexes and a 12-bit offset (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="40" width="100" height="36" />  
<rect x="110" y="40" width="110" height="36" />  
<rect x="220" y="40" width="110" height="36" />  
<rect x="330" y="40" width="110" height="36" />  
<rect x="440" y="40" width="110" height="36" />  
<rect x="550" y="40" width="130" height="36" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="60" y="30">bits 63–48</text>  
<text x="165" y="30">bits 47–39</text>  
<text x="275" y="30">bits 38–30</text>  
<text x="385" y="30">bits 29–21</text>  
<text x="495" y="30">bits 20–12</text>  
<text x="615" y="30">bits 11–0</text>  
<text x="60" y="63">copy of bit 47</text>  
<text x="165" y="63">9 bits</text>  
<text x="275" y="63">9 bits</text>  
<text x="385" y="63">9 bits</text>  
<text x="495" y="63">9 bits</text>  
<text x="615" y="63">12 bits</text>  
<text x="165" y="96">level-4 index</text>  
<text x="165" y="112">(root table)</text>  
<text x="275" y="96">level-3 index</text>  
<text x="385" y="96">level-2 index</text>  
<text x="495" y="96">level-1 index</text>  
<text x="495" y="112">(leaf table)</text>  
<text x="615" y="96">offset in page</text>  
</g>  
</svg>

Each entry at a level covers 512× more address space than an entry one level below:

| Level | One entry covers | One whole table covers |
| --- | --- | --- |
| 1 (leaf) | 4 KiB | 2 MiB |
| 2 | 2 MiB | 1 GiB |
| 3 | 1 GiB | 512 GiB |
| 4 (root) | 512 GiB | 256 TiB ($2^{48}$) |

Hardware manuals and Linux name these levels differently (PML4/PDPT/PD/PT, or PGD/PUD/PMD/PTE). The numbering above is enough for counting.

#### Worked example: count table memory for two pages

A process maps a code page at `0x400000` and a stack page at `0x7FFFFFFFE000`.

**Why a flat table is impossible.** The VPN is 36 bits, so a flat table has $2^{36}$ entries × 8 B = $2^{39}$ B = **512 GiB** per process.

**Split `0x400000`** (bit 22 is the only 1 bit, so it is bit 1 of the level-2 field):

| Field | Computation | Value |
| --- | --- | --- |
| level 4 | `(VA >> 39) & 0x1FF` | 0 |
| level 3 | `(VA >> 30) & 0x1FF` | 0 |
| level 2 | `(VA >> 21) & 0x1FF` | 2 |
| level 1 | `(VA >> 12) & 0x1FF` | 0 |
| offset | `VA & 0xFFF` | 0 |

**Split `0x7FFFFFFFE000`:** level 4 = 255, level 3 = 511, level 2 = 511, level 1 = 510, offset = 0.

**Count tables.**

- The root: 1.
- The code path: root[0] leads to a new level-3 table, [0] to a new level-2 table, [2] to a new level-1 table. That is 3 tables.
- The stack path: root[255] differs from root[0], so it leads to its own level-3, level-2 and level-1 tables. That is 3 tables.
- Total: 1 + 3 + 3 = **7 tables × 4 KiB = 28 KiB**, against 512 GiB flat.

**Extension.** Mapping 100 more pages right after `0x400000` costs **zero** extra table memory. They fall in the same 2 MiB region, so they only fill more entries of the existing level-1 table. Savings depend on mappings being clustered.

---

### Faded Example

Use the toy machine and the diagram above.

> [!question] Fill in the blanks  
> **Part 1: translate `0xA4E`.**
>
> 1. Split: top = ___, leaf = ___, offset = ___.
> 2. Root[top] is ___ (present or not), pointing to leaf table in frame ___.
> 3. That leaf table's entry at the leaf index gives data frame ___.
> 4. PA = ___.
>
> **Part 2.** The kernel now maps a new page at `0x620`. Does it need a new leaf table? How many entries do the tables hold in total afterward? What if it had mapped `0xA50` instead?

> [!check]- Answer & Why  
> **Part 1.**
>
> 1. top = 0xA, leaf = 0x4, offset = 0xE.
> 2. Root[0xA] is present and points to frame 0x22 (leaf table B).
> 3. Entry 4 of table B is frame **0x5D**.
> 4. PA = **0x5DE**, the frame digits followed by the unchanged offset.
>
> **Part 2.** The top index of `0x620` is 6, and root[6] is not present, so there is no leaf table covering that region. The kernel must build a new leaf table (a fresh frame), point root[6] at it, and fill its entry 2. The tree then has 5 tables × 16 = **80 entries**.
>
> For `0xA50`, root[0xA] already leads to table B, so the kernel only fills entry 5 of the existing table. No new table is needed and the total stays at **64 entries**. A new table is needed only when a mapping lands under a not-present upper entry.

---

### Boundary Conditions & Failure Modes

> [!warning] Misconception: "multi-level tables always save memory"  
> They save memory only where address space is *empty*. Suppose a 32-bit process (10-10-12 split, 4-byte entries) maps **every** page. It needs 1 root + 1024 leaf tables = 1025 tables × 4 KiB = **4 MiB + 4 KiB**, slightly *more* than the flat 4 MiB. The extra 4 KiB is the root, and it buys nothing when no region is empty.

| Situation | What breaks or changes |
| --- | --- |
| Mappings scattered one per region | Each isolated page can force its own level-1 *and* level-2 table, so 8 KiB of tables protect 4 KiB of data. |
| Cost per translation | Each level is one extra memory read: 4 table reads plus the data access on x86-64. The next unit (ch03.it05) is about caching translations to avoid paying this every time. |
| **Huge pages** | A level-2 entry can map a 2 MiB page directly (a level-3 entry, 1 GiB). The walk ends early and the remaining index bits become part of the offset. |
| **More levels** | [Unverified, confirm against your CPU and kernel docs] Some x86-64 systems can use five levels (57-bit addresses, 9-9-9-9-9-12). The procedure is identical with one more field. |
| Address validity | On x86-64 the top 16 bits must copy bit 47, or the CPU rejects the address outright. They are never used as an index. |
| Permissions | The toy checks only the leaf. On x86-64, upper-level entries also carry permission bits and the hardware combines them, so a restriction at any level restricts the page. |
| Table placement | Tables need not be next to each other. Each is one frame, found through the entry above it. |

**Common slips when applying the procedure:**

- Using the wrong field widths (the width follows from *page size ÷ entry size*).
- Forgetting the present check at the upper level.
- Counting a shared upper table once per page instead of once.
- Forgetting the root table itself.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: a second toy machine  
> Virtual addresses are 16 bits (4 hex digits). Pages are 256 bytes (8-bit offset = last two hex digits). The VPN is split 4 + 4, so the top index is the first hex digit and the leaf index is the second. Tables have 16 entries. Frame numbers are 2 hex digits, and PA = frame digits followed by the offset digits.
>
> - Root: entry 0x2 → leaf table P; entry 0xE → leaf table Q. All other entries are not present.
> - P: entry 0x0 → frame 0x1A (**read-only**); entry 0x1 → frame 0x1B (read-write).
> - Q: entry 0xF → frame 0x6C (read-write).
>
> (a) Translate a **read** of `0x2150`. (b) Describe a **write** to `0x2073`. (c) Translate a read of `0xEFFF`. (d) Describe a read of `0x5000`. (e) How many entries do the tables hold, versus a flat table? How many would they hold if all 256 pages were mapped?

> [!check]- Answer & Why  
> **(a)** top = 2, leaf = 1, offset = 0x50. Root[2] leads to P, P[1] gives frame 0x1B, so **PA = 0x1B50**.
>
> **(b)** top = 2, leaf = 0, offset = 0x73. P[0] is present (frame 0x1A) but read-only, so a write gives a **protection fault**. The page is present and the permission check fails, which is a different cause from not-present (ch03.it03).
>
> **(c)** top = E, leaf = F, offset = 0xFF. Root[E] leads to Q, Q[F] gives frame 0x6C, so **PA = 0x6CFF**.
>
> **(d)** top = 5. Root[5] is not present, so there is a **page fault after one table read**. No leaf table exists, and none was consulted.
>
> **(e)** The tree has 3 tables × 16 = **48 entries**, against a flat $2^8 = 256$. Fully mapped, the tree needs 1 + 16 leaf tables = 17 × 16 = **272 entries**, more than the flat 256. That is the misconception, refuted again: the saving exists only because most of the space is empty.

> [!question] Transfer: a different shape  
> A hypothetical 39-bit machine has 4 KiB pages, 8-byte entries and **three** levels (the same table shape as RISC-V's Sv39; we ignore that machine's extra rules about the top address bits).
>
> 1. Why is each index field 9 bits?
> 2. A process maps 1000 contiguous pages starting at `0x200000`, plus one stack page at `0x7FFFFFF000`. How much table memory does it need?
> 3. What would a flat table cost?
> 4. Instead, the process maps 100 pages, **each in a different 1 GiB region**. How much table memory now?

> [!check]- Answer & Why  
> **1.** A table is one page: 4096 B / 8 B = 512 = $2^9$ entries, so 9 index bits per level. Check: 3 × 9 + 12 = 39.
>
> **2.** Each level-1 (leaf) table covers 512 pages (2 MiB), and each level-2 entry covers 2 MiB.
>
> - The 1000 pages span `0x200000`–`0x5E7FFF`, so level-2 indexes 1 and 2. That means **2 leaf tables**, both under one level-2 table, which hangs off root[0].
> - The stack page has root index 511, level-2 index 511, and its own leaf. That means **1 new level-2 table and 1 new leaf**.
> - Total: root 1 + level-2 tables 2 + leaves 3 = **6 tables = 24 KiB**.
>
> **3.** The flat table has $2^{27}$ entries × 8 B = $2^{30}$ B = **1 GiB**.
>
> **4.** Each 1 GiB region has its own root entry, so each page needs its own level-2 table *and* its own leaf: 1 + 100 + 100 = 201 tables = **804 KiB**. Compare 12 KiB (3 tables) for 100 contiguous pages. Savings depend on clustering, not on how many pages are mapped.

---

### Retention Anchors

**Decision triggers**

- A question gives a layout and an address: split the bits first, then walk one level at a time.
- A question asks for memory cost: count *tables* (each is one page), not pages.
- A walk fails: ask at which level the present bit was 0, and how many reads happened before the fault.

**Invariants**

- Table size = one page, so entries per table = page size ÷ entry size, and index bits = $\log_2$ of that.
- The offset is never translated, only carried across.
- Root-table count is always 1 per process. Every other table exists only if something is mapped beneath it.
- A table at level $k$ covers 512× (x86-64) what one entry one level below covers.

**Error traps**

- "Multi-level always saves memory": false when the space is fully mapped, where it costs slightly more.
- Counting shared upper tables once per page: count each table once.
- Treating all faults as leaf faults: an upper-level not-present entry faults earlier.
- Assuming tables are contiguous in physical memory: each is its own frame, reached through the entry above.
