## Multi-Level Tables and the Hardware Page Walk

### Advance Organizer

**Goal.** By the end you can take a virtual address, split it into per-level index fields, and list every physical memory read the hardware performs to reach the data. You will also be able to explain why a split table uses far less memory than one flat table.

**Refresher (ch08.it02).** A page table is an array indexed by virtual page number. Each entry holds a frame number plus present and permission bits, and the address offset passes through unchanged.

**Refresher (ch00.it03).** A bit field is a slice of an address, and slicing off the low $k$ bits leaves a number you can use as an index.

**Three new terms**, each defined here before use:

| Term | Meaning |
| --- | --- |
| **Per-level index field** | One slice of the virtual page number. Each slice picks one entry in one table. |
| **Page-table root register** | A CPU register that holds the location of the top table. It is the starting point of every lookup. On x86-64 it is called CR3. |
| **Page-walk memory read** | One ordinary memory read performed by the hardware, not by your program, to fetch one table entry. The full sequence is a *page walk*. |

**When this procedure applies.** Use it whenever a processor translates a virtual address using a table split into levels. This unit stops at "the walk finds a mapping" or "the walk finds none." What the machine then does about a missing mapping is the next unit's subject.

---

> [!question] Entry Prediction  
> A machine has a two-level page table. Your program executes one load of one byte, and that load's virtual address has a valid mapping.
>
> **(a)** How many physical memory reads happen in total, counting the reads that fetch table entries and the final read of your byte?
>
> **(b)** A 64-bit machine uses 48-bit virtual addresses and 4 KiB pages. Naive plan: keep one flat table with one 8-byte entry per page. How large is it, per program?
>
> Write both guesses before opening the answer.

> [!check]- Answer & Why  
> **(a)** The answer is 3. The top table is read once, the second-level table is read once, and the data is read once. A common guess is 1, because the load "is one instruction." The page-table reads are extra reads the hardware adds before the load can proceed.
>
> **(b)** The page number has $48 - 12 = 36$ bits, so there are $2^{36}$ pages. The flat table needs $2^{36} \times 8 = 2^{39}$ bytes, which is **512 GiB per program**, and most of those entries would describe address space the program never touches. The naive "one table, one lookup" plan fails on size, and splitting the table is the fix.

---

### Conceptual Why + Worked Example

#### Why split the table?

A flat table needs an entry for every possible page, even pages nobody uses. A **multi-level** table is a tree. The top table's entries point to *second-level tables* instead of to data. If a whole region of the address space is unused, the top-table entry for it is marked not present, and the second-level table for that region **is never created**. You pay table memory only for regions that are in use.

Two facts make the hardware walk work:

1. **Table entries hold physical frame numbers.** If an entry held a virtual address, reading it would itself need translating, and the walk could never start. Every walk read goes straight to physical memory.
2. **Each read's address depends on the previous read's result.** The second-level table's location is unknown until the top-table entry is read, so the reads happen one after another and cannot overlap.

#### The toy machine

The toy mirrors the real x86-64 layout at small scale.

- **Virtual address:** 12 bits, split as `[L1 index: 3 bits | L2 index: 3 bits | offset: 6 bits]`.
- **Page size:** $2^6 = 64$ bytes.
- **Table size:** each entry is 8 bytes and each table has $2^3 = 8$ entries, so a table is exactly $8 \times 8 = 64$ bytes and fills one frame.
- **Physical address of byte $b$ in frame $F$:** $F \times 64 + b$.
- **Root register:** holds frame **5**.

Contents of physical memory (all entries not listed are not present):

| Table | Frame | Base address | Present entries |
| --- | --- | --- | --- |
| Top table | 5 | $5 \times 64 = 320$ | entry 0 → frame 9, entry 3 → frame 12 |
| Second-level A | 9 | $9 \times 64 = 576$ | entry 0 → frame 20, entry 1 → frame 21 |
| Second-level B | 12 | $12 \times 64 = 768$ | entry 2 → frame 30 |

Frames 20, 21, and 30 hold program data.

#### Worked example: load from virtual address `0x057`

**Step 1: Split the bits.** `0x057` $= 0000\,0101\,0111_2$. Taking 3 + 3 + 6 bits gives `000 | 001 | 010111`.

- L1 index $= 0$, L2 index $= 1$, offset $= 010111_2 = 23$.
- *Why first:* every later step needs these three numbers, and nothing else about the address matters.

**Step 2: Walk read 1 (top table).** Entry address $=$ base $+$ index $\times$ size $= 320 + 0 \times 8 = 320$.

- The root register told us the top table is in frame 5, so its base is 320.
- Memory at 320 holds "frame 9," so the second-level table is in frame 9.

**Step 3: Walk read 2 (second-level table).** Entry address $= 576 + 1 \times 8 = 584$.

- The base 576 comes from read 1's answer, which is why this read could not start earlier.
- Memory at 584 holds "frame 21," so the data frame is 21.

**Step 4: Form the physical address.** $21 \times 64 + 23 = 1344 + 23 = 1367$.

- The offset skips translation and is simply added to the frame's start.

**Step 5: Read the data** at physical address 1367. This is read 3.

```mermaid
flowchart LR
  ROOT["Root register: frame 5<br/>(base 320)"]
  T1["Top table, frame 5<br/>entry 0 holds frame 9"]
  T2["Second-level table, frame 9<br/>entry 1 holds frame 21"]
  DATA["Data frame 21<br/>byte 23 = physical 1367"]
  VA["Virtual address 0x057<br/>L1 = 0 | L2 = 1 | offset = 23"]
  ROOT -->|"start here"| T1
  T1 -->|"walk read 1 at 320"| T2
  T2 -->|"walk read 2 at 584"| DATA
  DATA -->|"read 3 at 1367 = the data itself"| OUT["Value returned to program"]
  VA -.->|"L1 field picks entry"| T1
  VA -.->|"L2 field picks entry"| T2
  VA -.->|"offset added to frame start"| DATA
```

The solid arrows are the dependent chain of reads. The dashed arrows show which slice of the virtual address steers each step.

#### Table memory: toy numbers

Only 3 pages are mapped (frames 20, 21, 30). The split table uses 3 tables $\times$ 64 B $= 192$ B. A flat table would need $2^6 = 64$ entries $\times$ 8 B $= 512$ B. The split table saves $(512 - 192)/512 = 62.5\%$, because the top-table entries for regions 1, 2, and 4–7 never got second-level tables.

#### Scaling to x86-64

Real x86-64 uses the same pattern with `9-9-9-9-12`: four 9-bit index fields, then a 12-bit offset.

- $4 \times 9 + 12 = 48$ address bits.
- A table has $2^9 = 512$ entries $\times$ 8 B $= 4096$ B, exactly one 4 KiB frame, just as the toy table exactly filled a 64-byte frame.
- The root register (CR3) names the top table.

A four-level walk costs **4 walk reads + 1 data read = 5 reads**. In general, $\text{reads} = L + 1$ for $L$ levels. If one memory read took 80 ns with no caching, the access would take $5 \times 80 = 400$ ns instead of 80 ns.

A program that has mapped a single page needs only one table per level, so $4 \times 4$ KiB $= 16$ KiB. The flat table was 512 GiB, which is $2^{39}/2^{14} = 2^{25}$, about 33 million times larger. The pattern is the same as in the toy, just at a much larger scale.

---

### Faded Example

Use the same toy machine and tables. Load from virtual address **`0x684`**. The first steps are done for you.

1. **Split.** `0x684` $= 0110\,1000\,0100_2$ → `011 | 010 | 000100`. L1 $= 3$, L2 $= 2$, offset $= 4$.
2. **Read 1.** Address $= 320 + 3 \times 8 = 344$. The entry holds frame 12.
3. **Read 2.** Address $=$ ______. The entry holds frame ______.
4. **Physical address of the data** $=$ ______.
5. **Total physical reads** $=$ ______.

> [!question] Fill in steps 3–5  
> Use the tables above. Write your numbers before opening the answer.

> [!check]- Answer & Why  
> **3.** Read 1 said the second-level table is in frame 12, whose base is $12 \times 64 = 768$. Read 2's address is $768 + 2 \times 8 = 784$. Second-level table B has entry 2 → **frame 30**.
>
> **4.** $30 \times 64 + 4 = 1920 + 4 = \mathbf{1924}$.
>
> **5.** 2 walk reads + 1 data read $= \mathbf{3}$ reads.
>
> *Why:* the index for the second read comes from the L2 field, but the *base* comes from read 1. Mixing these up, for example by using base 576 from the earlier example, would read the wrong table.

---

### Boundary Conditions & Failure Modes

**Misconception 1: "A four-level walk costs one memory read."** It costs four walk reads plus the data read, and they cannot overlap because each address depends on the previous result. Real hardware can often find recently used table entries in its caches, which makes a walk cheaper. The reads are still dependent, so a four-level walk is slower than a one-level one. Later units add hardware that avoids repeating walks.

**Misconception 2: "Every lower-level table must exist for the whole address space."** Only tables on a path to a mapped page exist. A not-present top-table entry means its subtree was never built. The walk stops there, after one read in the toy, with no translation.

**Where the model bends or breaks:**

| Situation | What changes |
| --- | --- |
| Entry marked not present | The walk ends early with no frame. What the machine does next is the next unit's subject. |
| Pages scattered across *many* top-table regions | Each region needs its own second-level table. A fully populated toy needs $1 + 8 = 9$ tables $= 576$ B, which is more than the 512 B flat table. Splitting wins only when the space is sparse. |
| Different level counts | Each added level adds exactly one walk read. Some newer x86-64 processors offer a fifth level (57-bit addresses) [Established], which would make a walk $5 + 1 = 6$ reads. |
| Who performs the walk | x86 hardware walks the tables itself. Some architectures instead make software do the walk; classic MIPS is an example [Established]. The tree structure is the same, but the reads are performed by instructions. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem and transfer  
> **Part 1 (toy machine, same tables as above).** Give the physical address and the total number of physical reads for a load from virtual address `0x02A`. Show the three fields and each read's address.
>
> **Part 2 (toy machine).** Repeat for virtual address `0x205`. What is the outcome, and how many walk reads occur?
>
> **Part 3 (transfer).** A different machine has 39-bit virtual addresses, 4 KiB pages, and 8-byte table entries; each table fills one frame. (i) How many index bits does each level use, and how many levels are needed? (ii) How many physical reads does one successful one-byte load take? (iii) How big would a flat table be? (iv) How much table memory does a program need if it has mapped only one page?

> [!check]- Answer & Why  
> **Part 1.** `0x02A` $= 0000\,0010\,1010_2$ → `000 | 000 | 101010`, so L1 $= 0$, L2 $= 0$, offset $= 42$.
>
> - Read 1 at $320 + 0 = 320$ → frame 9.
> - Read 2 at $576 + 0 = 576$ → frame 20.
> - Physical address $= 20 \times 64 + 42 = 1322$.
> - Total: 2 walk reads + 1 data read $= \mathbf{3}$ reads.
>
> **Part 2.** `0x205` $= 0010\,0000\,0101_2$ → `001 | 000 | 000101`, so L1 $= 1$.
>
> - Read 1 at $320 + 1 \times 8 = 328$. That entry is **not present**, so the walk stops after **1 walk read**.
> - There is no frame, no second-level table to read, and no data read.
> - This is the sparse-table payoff: the whole region has no second-level table at all. What the machine does after the failed translation belongs to the next unit.
>
> **Part 3.**
>
> - **(i)** The page number has $39 - 12 = 27$ bits. A table of 8-byte entries filling a 4 KiB frame holds $4096/8 = 512 = 2^9$ entries, so each level uses 9 bits. $27/9 = 3$ levels.
> - **(ii)** $3 + 1 = \mathbf{4}$ reads.
> - **(iii)** $2^{27}$ entries $\times$ 8 B $= 2^{30}$ B $= \mathbf{1}$ **GiB**.
> - **(iv)** One table per level, so $3 \times 4$ KiB $= \mathbf{12}$ **KiB**.
>
> The index width is not a free choice. It is fixed by "one table fills one frame," which is why the toy had 3 bits for 8-entry tables and x86-64 has 9 bits for 512-entry tables. This 39-bit layout is the one RISC-V's Sv39 scheme uses [Established].

---

### Retention Anchors

**Decision triggers**

- Given a virtual address and level layout, first **split the bits** into index fields and an offset.
- Start every walk at the **root register**, then repeat "base + index × 8 → read entry → next base."
- Count reads as $L + 1$ for a successful access.
- If an entry is **not present**, stop. Count the reads done so far and report that no translation was found.

**Invariants**

- Every walk read targets **physical** memory, and entries hold **frame numbers**.
- Each read's address depends on the previous read, so the reads are **serial**.
- Index bits per level $= \log_2(\text{entries per table})$, and a table normally fills exactly one frame.
- Offset bits pass through untranslated.

**Error traps**

| Trap | Correction |
| --- | --- |
| Answering "1 read" for a multi-level walk | Reads $= L + 1$, and the walk reads happen before the data read. |
| Using the first table's base for the second read | The second base comes from read 1's entry. |
| Assuming all tables exist | A not-present upper entry means its subtree was never built. |
| Assuming splitting always saves memory | It saves only when the address space is sparse. A fully populated space needs the extra top table. |
| Forgetting frame × page size | Physical address $=$ frame $\times$ page size $+$ offset. |

**Spiral link.** The index fields are the same bit-slicing as in ch00.it03, applied to the page-number half of the address you already split in ch08.it02. The next unit, ch08.it04, asks what the machine does when a walk ends at a not-present entry.
