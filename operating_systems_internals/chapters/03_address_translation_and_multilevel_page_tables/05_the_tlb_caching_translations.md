## The TLB: Caching Translations

### Advance Organizer

**Where this fits.** So far in Chapter 3 you have built address translation. The hardware splits a virtual address into a *virtual page number* (VPN) and an *offset*. It uses the VPN to walk a tree of page tables, and the walk ends at a *frame number*. The frame number plus the offset is the physical address.

**Two refreshers you need:**

- **Context switch (ch01.it04):** the kernel saves one thread's registers and loads another's, so the CPU resumes a different thread.
- **Multi-level page table (ch03.it04):** the VPN is cut into index fields, and each field picks an entry in one level of a tree stored in ordinary memory.

**The problem.** Every level of the tree is a memory read. With a two-level table, one `load` instruction costs 2 reads to translate, then 1 read for the data itself: **3 reads instead of 1**. Instruction fetches, loads, and stores all need translating. If every one paid this price, the whole machine would slow down badly.

**The fix.** The CPU keeps a tiny, very fast table of translations it figured out recently. It is called the **TLB** (*translation lookaside buffer*; the name is historical, so think "translation cache"). A **cache** is a small, fast copy of an answer that is slow to compute. A sticky note with a friend's number is a cache, and the phone book is the slow original.

This unit introduces three ideas: **hit and miss**, **locality of reference**, and **invalidation** (what must happen when the original changes and the copies don't).

**Assumptions used throughout** (stated defaults, not facts about any particular CPU):

- 32-bit virtual addresses and 4 KiB pages, so the offset is 12 bits and the VPN is 20 bits.
- A two-level page table, so a table walk costs 2 reads.
- An `int` is 4 bytes, so 1024 ints fit in one page.
- The TLB holds 64 entries. When it is full, the oldest-inserted entry is replaced.
- Cost is counted in memory reads, and only array accesses are counted. Code and stack need entries too, which we ignore when counting.

> [!question] Entry Prediction  
> A loop adds up an array of 3000 `int`s in order. The array starts at a page boundary and the TLB is empty at the start. The hardware keeps a "notepad" of the last 64 page-to-frame translations it worked out. Roughly how many of the 3000 accesses need a full table walk: about 3000, about 1500, about 3, or 0?

> [!check]- Answer & Why  
> About **3**. The array is 12,000 bytes, which spans 3 pages. Once the hardware has walked the table for a page, it writes the result on the notepad. The next 1023 accesses to that page find it there. Only the first touch of each page needs a walk. If you guessed a large number, you were treating each access as independent. In fact consecutive accesses share a page.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): Worked Example, summing `int a[3000]`

The array starts at virtual address `0x00400000`.

1. **Count the pages.** 3000 × 4 = 12,000 bytes. 12,000 ÷ 4096 = 2 remainder 3808, so the array needs **3 pages**.
2. **Find each page's VPN.** The VPN is the address shifted right by 12 bits.
   - `a[0]` to `a[1023]` are in VPN `0x400`.
   - `a[1024]` to `a[2047]` are in VPN `0x401`.
   - `a[2048]` to `a[2999]` are in VPN `0x402`. The last element, `a[2999]`, sits at `0x00402EDC`.
3. **Trace the loop.** The "TLB before" column shows which VPNs are cached.

| Access | Address | VPN | TLB before | Result | Reads |
| --- | --- | --- | --- | --- | --- |
| `a[0]` | `0x00400000` | `0x400` | empty | **miss** | 2 walk + 1 data = 3 |
| `a[1]` | `0x00400004` | `0x400` | {400} | **hit** | 1 |
| … `a[1023]` | `0x00400FFC` | `0x400` | {400} | **hit** | 1 |
| `a[1024]` | `0x00401000` | `0x401` | {400} | **miss** | 3 |
| `a[1025]` | `0x00401004` | `0x401` | {400, 401} | **hit** | 1 |
| `a[2048]` | `0x00402000` | `0x402` | {400, 401} | **miss** | 3 |
| … `a[2999]` | `0x00402EDC` | `0x402` | {400, 401, 402} | **hit** | 1 |

4. **Total it.** There are 3 misses and 2997 hits. Reads = 3×3 + 2997×1 = **3006**. With no TLB it would be 3000×3 = 9000.

**Why it worked:** all 1024 ints in a page share one VPN, so one entry serves them all.

#### Step 2 (Representational): the lookup path

```mermaid
flowchart TD
  A["CPU issues a virtual address"] --> B["Split into VPN and offset"]
  B --> C{"VPN in the TLB?"}
  C -->|"hit"| D["Take frame number from the entry"]
  C -->|"miss"| E["Walk the page-table tree in memory"]
  E --> F{"Present bit set and access permitted?"}
  F -->|"yes"| G["Insert new entry into the TLB"]
  G --> D
  F -->|"no"| H["Page fault: trap to the kernel"]
  D --> I["Frame number plus offset gives the physical address"]
```

A **miss** only means the TLB lacked the answer, so the hardware does the slow walk. A **page fault** means the walk itself failed, and only then does the kernel run.

#### Step 3 (Abstract): the rules

- A TLB entry is a **copy** of a finished walk result, labeled by the VPN it answers.
- A **hit** means a matching entry exists. A **miss** means it doesn't.
- With hit rate $h$, the average cost in our setup is $h\cdot 1 + (1-h)\cdot 3$ reads. For the array sum, $h = 2997/3000 = 0.999$, so the average is $1.002$ reads.
- **Locality of reference** is the tendency of programs to reuse what they just touched. *Spatial* locality means touching nearby addresses, and one entry covers a whole 4 KiB page. *Temporal* locality means touching the same address again soon.
- **Correctness condition:** a copy is right only while the original page-table entry is unchanged.

---

### First-Principles Mechanism & Misconceptions

#### Why locality decides everything

The TLB must be fast and sits inside the CPU, so it must be small. Ours holds 64 entries, covering 64 × 4 KiB = 256 KiB of memory at once. Translation is needed on every access, but the TLB can hold only a few pages at a time. It therefore pays off only if programs keep returning to a small set of pages.

> [!note] Spiral link (ch00.it07, How a CPU Runs a Function)  
> Even a trivial loop uses several pages at once. The instruction fetch uses a code page. Pushing a return address and reading locals uses a stack page. The array access uses a data page. This is why the TLB needs more than one entry. Function calls also reuse the same stack page again and again, which is temporal locality.

Many real CPUs have a small first-level TLB backed by a larger second-level one. Sizes vary by model, so treat 64 as a teaching value. The pattern that transfers is this: when consecutive accesses jump by at least a page, each entry is used about once.

#### Misconception 1 (the main one): "Editing a page table takes effect at once on every CPU"

**Setup.** A process has two threads sharing one address space, one running on CPU 0 and one on CPU 1. Each CPU's TLB holds a copy of VPN `0x400` → frame `0x77`, marked *writable*. Kernel code on CPU 0 now changes that page-table entry to *read-only*.

> [!question] Predict  
> Right after CPU 0 finishes writing the new entry into the page table in memory, can the thread on CPU 1 still write to that page?

> [!check]- Answer & Why  
> **Yes.** The page table lives in memory, but CPU 1's TLB holds a private copy made earlier. The common CPU architectures (x86-64, ARM64, RISC-V) do not automatically update or discard other cores' copies when a page-table entry is edited. Software must do it. CPU 1 keeps using the *stale* (out-of-date) writable entry until it drops it.

**Repair: the rule.** After changing a mapping, the kernel must (1) invalidate the entry on its own CPU, (2) send an interrupt to every other CPU that may cache it, asking each to drop it, and (3) **wait for each CPU to acknowledge** before depending on the change. The send-and-wait procedure is often called a *TLB shootdown*.

```mermaid
sequenceDiagram
  participant C0 as CPU 0 kernel edits the table
  participant C1 as CPU 1 other thread
  C0->>C0: write new page-table entry in memory
  C0->>C0: invalidate own TLB entry
  C0->>C1: interrupt: drop the entry for this page
  C1->>C1: invalidate that entry
  C1-->>C0: acknowledge
  C0->>C0: now safe to rely on the new mapping
```

**Why wait?** Suppose the kernel removes the mapping and gives frame `0x77` to another process. If CPU 1 still holds the stale entry, its thread could read or write the other process's data. That breaks *isolation*. Only CPUs that have run this address space need the interrupt, and kernels commonly batch several invalidations to save interrupts.

#### Misconception 2: "A TLB miss is a page fault"

> [!question] Predict  
> In the array-sum trace, the first access to `a[1024]` is a miss. Does the kernel run?

> [!check]- Answer & Why  
> **No.** On x86-64 and ARM64, hardware walks the table itself. The walk succeeds (present bit set, permission fine), so the entry is cached and the program continues. The kernel runs only if the walk fails. *Boundary:* some older architectures, such as MIPS, trap to the OS on every miss and let software fill the TLB. The miss-versus-fault distinction is the same either way.

#### Boundary: context switches and address-space tags

When the kernel switches to a thread in a *different* process, it loads that process's page-table base register (a register holding the location of the top-level table). Process A's VPN `0x400` may map to frame `0x20`, while process B's VPN `0x400` maps to frame `0x91`. If A's entry survived the switch, B's first access to `0x400` would hit it and read **A's memory**.

- **No tags:** the whole TLB is flushed on the switch. B starts cold and takes misses.
- **With address-space tags** (ASIDs on ARM and RISC-V, PCIDs on x86-64): each entry carries the ID of its address space, and a hit needs a match on both the ID and the VPN. No flush is needed on the switch.
- **Same process:** switching between two threads of the same process keeps the same page table, so nothing needs flushing.

Tags solve the *context-switch* problem only. A mapping *edit* still requires invalidation, as above.

---

### Contrasting Cases

#### Hit and miss patterns (same model, 64 entries, oldest replaced)

| Case | Access pattern | Distinct pages in a cycle | Misses | Why |
| --- | --- | --- | --- | --- |
| 1. Row-order sum of a 1024×1024 `int` matrix (4 MiB, page-aligned, each row is exactly one page) | Walks along a row, then the next row | 1 at a time | **1024** of 1,048,576 | Spatial locality: 1024 consecutive accesses per page |
| 2. Column-order sum of the same matrix | Consecutive accesses are 4096 bytes apart | 1024 | **1,048,576** (every access) | A column pass touches 1024 pages, but only 64 entries exist. By the time the next pass returns to page 0, its entry has been replaced |
| 3. Loop re-reading a 10-page buffer 1000 times | Same 10 pages over and over | 10 | **10** | Temporal locality: 10 ≤ 64, so all fit |
| 4. One `int` from each of 5000 pages, in random order (non-example of locality) | No reuse soon enough | 5000 | [Inference] nearly all | About 64 of 5000 pages are cached at any moment, so a hit is expected only about 1% of the time |

Cases 1 and 2 read the same data and compute the same sum. Only the order differs, and the miss count differs by a factor of 1024.

#### Does a change need invalidation?

| Event | Invalidate? | Where |
| --- | --- | --- |
| Kernel makes a page read-only (example) | Yes | Every CPU that may cache it |
| Kernel unmaps a page and reuses its frame (example) | Yes, and wait for acknowledgements before reuse | Every CPU that may cache it |
| Context switch to another process, with address-space tags (non-example) | No flush needed | The mapping didn't change; the tags keep the processes apart |
| Kernel only *reads* a page-table entry (non-example) | No | The copy is still correct |

---

### Faded Examples

> [!question] Faded Example A  
> `int b[2000]` starts at `0x00800000`. Step 1 is done for you: 2000 × 4 = 8000 bytes. Complete the rest.  
> 2. 8000 ÷ 4096 = 1 remainder ___, so the array needs ___ pages.  
> 3. Which VPNs does it use?  
> 4. How many misses and hits? How many total memory reads, and how many without a TLB?

> [!check]- Answer & Why  
> 2. 8000 ÷ 4096 = 1 remainder **3904**, so the array needs **2 pages**. The remainder is a partial second page, and it still needs a full entry.  
> 3. VPNs `0x800` and `0x801`. Each is the address shifted right by 12 bits.  
> 4. **2 misses**, one per page, and 1998 hits. Reads = 2×3 + 1998×1 = **2004**. Without a TLB it would be 2000×3 = **6000**.

> [!question] Faded Example B  
> `int c[2000]` starts at `0x00800F00`, which is *not* page-aligned. Work out the VPNs touched, the misses, and the total reads. Hint: `0xF00` is 3840 bytes into its page.

> [!check]- Answer & Why  
> Space left in the first page: 4096 − 3840 = 256 bytes, which is 64 ints (VPN `0x800`). The remaining 1936 ints fill VPN `0x801` completely (1024 ints) and 912 ints of VPN `0x802`. Check: 64 + 1024 + 912 = 2000. That is **3 pages, so 3 misses** and 1997 hits. Reads = 3×3 + 1997 = **2006**. An array of the same size cost one extra miss because it straddles a page boundary. The last element, `c[1999]`, is at `0x00802E3C`, which confirms VPN `0x802`.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) A load uses a VPN that is not in the TLB, and its page-table entry is present and permits loads. Describe the steps in order and the number of memory reads in our two-level setup. (b) Explain why the kernel must wait for acknowledgements before reusing a frame whose mapping it removed.

> [!check]- Answer & Why  
> (a) Split the address into VPN and offset. The TLB lookup misses. The hardware walks the table (2 reads) and finds a present, permitted entry. It inserts the entry into the TLB, forms frame number plus offset, and reads the data (1 read). Total: **3 reads**. If the present bit were 0, no entry would be inserted and the CPU would trap with a page fault.  
> (b) Another CPU may still hold a stale entry for that frame. Until it acknowledges dropping it, that CPU's thread could access a frame that now belongs to someone else, which breaks isolation.

> [!question] 2. Discrimination  
> For each case, say whether TLB entries must be invalidated, and on which CPUs.  
> (a) The kernel remaps a page to a different frame. The process's threads run on CPUs 0, 1, and 3, and CPU 2 has never run it.  
> (b) The kernel reads a page-table entry without changing it.  
> (c) CPU 2 switches from a thread in process A to a thread in process B, and the TLB has no address-space tags.  
> (d) The same switch, but with tags.

> [!check]- Answer & Why  
> (a) Yes: CPUs 0, 1, and 3, with acknowledgements. CPU 2 holds no copies, so it needs no interrupt.  
> (b) No. Nothing changed, so every copy is still correct.  
> (c) Yes: CPU 2 must flush its TLB (or the hardware does so when the base register changes). Otherwise A's entries would answer B's addresses.  
> (d) No flush. Entries are labeled by address-space ID, so A's entries can't match B's lookups.

> [!question] 3. Novel transfer  
> A page-aligned 512×512 `int` matrix is stored row by row (each row is 2048 bytes, half a page). Using the 64-entry, oldest-replaced TLB, compute the misses and hit rate for (i) summing in row order and (ii) summing in column order.

> [!check]- Answer & Why  
> The matrix is 262,144 ints, which is 1 MiB, or 256 pages.  
> (i) **Row order:** each page is used for 2 consecutive rows, then never again, so there are **256 misses** and a hit rate of $1 - 256/262144 \approx 99.9\%$.  
> (ii) **Column order:** consecutive accesses are 2048 bytes apart, so two consecutive accesses share a page (miss, then hit). A column pass cycles through 256 pages, but only 64 fit, so each pass re-misses every page. That gives 256 misses per pass × 512 passes = **131,072 misses** and 131,072 hits, a **50% hit rate**. The stride is half a page, so each entry is used twice and then lost.

> [!question] 4. Spiral link (ch01.it04 and ch00.it07)  
> (a) In the register-by-register context switch, which extra piece of state must change when the next thread belongs to a *different process*, and what does that imply for the TLB? (b) During one call to a function, name three kinds of pages whose translations the CPU needs.

> [!check]- Answer & Why  
> (a) The page-table base register. Without address-space tags, the old process's cached entries would give wrong answers, so the TLB must be flushed and the new process starts cold. With tags, no flush is needed. Same-process switches need no change.  
> (b) A **code** page (instruction fetch), a **stack** page (return address, locals), and a **data** page (the array or heap object being accessed). A TLB of one entry would miss constantly.

---

### Retention Anchors

**Lean primitives**

- TLB: a small CPU-internal cache of VPN-to-frame results, with permissions.
- Hit: a matching entry exists, so the cost is 1 read. Miss: walk the table, which costs 2 extra reads here, then insert the entry.
- Locality of reference: spatial locality means one entry covers a whole page. Temporal locality means recently used pages are reused.
- Invalidation: dropping entries whose page-table originals changed.

**Causal edges**

- Translation is needed on every access, so a walk on every access is too slow. A cache fixes this, but only if the program reuses a few pages.
- The TLB is small, so a pattern that touches more pages per cycle than there are entries misses every time, as in the column walk.
- A TLB entry is a private copy inside each CPU, so editing the page table doesn't update copies. The kernel must invalidate on every CPU that may hold one, and wait for acknowledgements.
- Entries describe one address space, so without tags a process switch needs a flush. With tags it doesn't, but mapping edits still need invalidation.

**Refuted misconceptions**

- ~~"Editing a page table takes effect at once on all CPUs."~~ Stale copies persist until software invalidates them.
- ~~"A TLB miss is a page fault."~~ A miss triggers a hardware walk. A fault happens only when the walk fails.
