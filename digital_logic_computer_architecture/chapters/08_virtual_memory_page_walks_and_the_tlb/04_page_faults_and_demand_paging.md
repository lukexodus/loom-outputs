## Page Faults and Demand Paging

### Advance Organizer

**Where this fits.** In *Page Tables and Protection* you saw that every load or store carries a virtual address. Hardware splits it into a page number and an offset, looks up the page number in a page table, and checks the entry's **present bit** (1 means the page is in a physical frame) and its **permission bits**. In *Datapath II* you saw that a load computes an effective address (base + offset), reads data memory in the MEM stage, and writes a register in WB. This unit covers what happens when the present bit is **0**.

**The problem.** Physical memory is finite, and programs routinely ask for more memory than they use right away. Two jobs follow:

1. Something must notice that a page is missing and get it into a frame.
2. Something must decide whether the access was legal in the first place.

**Three terms to pre-train:**

- **Operating system (OS):** the always-present program that manages memory, storage, and other programs.
- **Exception:** an unplanned, hardware-triggered jump to a fixed OS routine, like a function call the program never wrote.
- **Storage:** the large, slow, permanent memory (SSD or disk), far slower than main memory.

**New ideas in this unit (three):**

- **Page-fault exception and restart.** The hardware stops an instruction whose page is missing, hands control to the OS, and later re-executes that instruction.
- **Demand paging.** A page gets a frame only when a fault shows it is actually needed.
- **Page eviction to storage.** When no frame is free, the OS pushes a page out to storage to make room.

> [!question] Entry Prediction  
> A C program allocates a 16 KiB array, and the allocation call returns. The program then reads `a[0]` for the first time. Commit to answers before reading on:  
> (a) Right after the allocation call returns, how many physical frames hold this array's data?  
> (b) What does the hardware do on the first read of `a[0]`: finish it, stop, or crash the program?  
> (c) After the OS gets involved, does the load continue from where it stopped, skip ahead, or start over?

> [!check]- Answer & Why  
> (a) **Zero.** Allocation only records "this address range is allowed". No frame is assigned yet (demand paging).  
> (b) The hardware **stops** the load, because the page-table entry has present = 0. It does not crash the program. It raises a page-fault exception so the OS can decide what to do.  
> (c) The load **starts over**. After the OS installs a frame, the same load instruction re-executes, and its translation now succeeds. Skipping it would leave the destination register without the data.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Use 4 KiB pages, so the offset is 12 bits. The program has a 16 KiB array of 4-byte integers (4096 elements) starting at virtual address `0x40000`. Its loop is `total = total + a[i]` for `i = 0 … 4095`.

The array covers four virtual pages:

| Virtual page number (VPN) | Addresses | Elements |
| --- | --- | --- |
| `0x40` | `0x40000`–`0x40FFF` | `a[0]`–`a[1023]` |
| `0x41` | `0x41000`–`0x41FFF` | `a[1024]`–`a[2047]` |
| `0x42` | `0x42000`–`0x42FFF` | `a[2048]`–`a[3071]` |
| `0x43` | `0x43000`–`0x43FFF` | `a[3072]`–`a[4095]` |

Check the boundary: `a[1023]` is at $\texttt{0x40000} + 1023 \times 4 = \texttt{0x40FFC}$, still in page `0x40`. `a[1024]` is at `0x41000`, the first byte of page `0x41`.

#### Stage 2: Representational trace of the first touch

When the loop runs `a[0]`, this sequence happens:

1. Translation looks up VPN `0x40` and finds **present = 0**.
2. **Hardware** stops the load before it changes any state (no register write). It saves the load's own address (its PC) and the faulting virtual address `0x40000`, then jumps to the OS fault routine (the **handler**).
3. **OS** checks that `0x40000` lies inside a region the program allocated and that reading is permitted. It does, so the fault is *recoverable*.
4. **OS** picks a free frame, say frame `0x2A7`, and fills all 4096 bytes with zeros. No storage read is needed, because nothing existed before.
5. **OS** sets the entry for VPN `0x40` to present = 1, frame = `0x2A7`.
6. **OS** returns from the exception to the saved PC, so the *same* load runs again.
7. **Hardware** translates again: frame `0x2A7` with offset `0x000` gives physical address `0x2A7000`. The read returns 0.

| What is tracked | After allocation returns | After the fault on VPN `0x40` is handled |
| --- | --- | --- |
| OS record of allowed ranges | `0x40000`–`0x43FFF` read/write | unchanged |
| Entry for VPN `0x40` | present = 0 | present = 1, frame `0x2A7` |
| Entries for VPNs `0x41`–`0x43` | present = 0 | present = 0 |
| Frames used by the array | 0 | 1 |

```mermaid
flowchart TD
  A["Load: translate virtual address"] --> B{"Present bit = 1?"}
  B -- "yes" --> C["Frame + offset gives physical address; read proceeds"]
  B -- "no" --> D["HARDWARE: stop instruction, save PC and faulting address, jump to OS handler"]
  D --> E{"OS: address inside an allocated region and permission OK?"}
  E -- "no" --> F["Illegal access: OS terminates the program"]
  E -- "yes" --> G{"Free frame available?"}
  G -- "no" --> H["OS evicts a victim page: write to storage only if dirty; mark its entry not present"]
  H --> I["OS fills frame: zeros for a first touch, or read from storage"]
  G -- "yes" --> I
  I --> J["OS sets entry: present = 1, frame number"]
  J --> K["Return from exception: re-execute the SAME load"]
  K --> A
```

#### Stage 3: Abstract rules

- **Rule 1 (fault = request, not verdict).** A page fault means "translation could not finish". The OS then decides whether it is *recoverable* (legal address, page just not loaded) or *illegal* (outside any allocated range, or a forbidden kind of access).
- **Rule 2 (demand paging).** Allocation creates a promise (an allowed range) and no frames. A frame is bound to a page at its first fault.
- **Rule 3 (restart).** The faulting instruction must leave no partial effects, and the OS resumes at that instruction's own address, so the program cannot tell a fault occurred except by elapsed time.

### First-Principles Mechanism & Misconceptions

#### Why the work is split between hardware and OS

| Duty | Who | Why this owner |
| --- | --- | --- |
| Notice present = 0 or a permission violation | Hardware | Only translation hardware sees every access, at full speed |
| Stop the instruction cleanly, save PC and faulting address | Hardware | Only hardware knows the pipeline state |
| Decide legal vs illegal | OS | It holds the record of what the program was allowed to allocate |
| Find or free a frame; zero-fill or read storage | OS | Needs policy (which page to evict) and storage drivers, too complex for fixed logic |
| Update the page-table entry | OS | The table lives in memory and the OS owns it |
| Re-execute the instruction | Hardware, after the OS returns | The PC is simply set back to the faulting instruction |

**Pipeline detail (spiral to Datapath II).** A load discovers its fault in the MEM stage. Older instructions ahead of it finish normally. The load never reaches WB's register write, and younger instructions behind it are flushed, exactly like wrong-path instructions after a mispredicted branch. A fetch can fault too, in IF, if the code's own page is missing.

**Why restart at the load, not PC + 4.** The load never delivered its value. Resuming after it would leave the destination register holding an old value, silently corrupting the program.

#### Eviction to storage

Physical memory can run out of frames. The OS then chooses a **victim** page, using a rule such as the LRU idea from the cache units, and frees its frame:

- If the victim was **modified** since it was loaded (the OS tracks this with a per-page **dirty bit**, the same idea as the dirty line in write-back caches), its contents must be written to a reserved area of storage first.
- If it is **clean**, with an identical copy already in storage, the OS can simply drop it.

In both cases the victim's entry is set to present = 0. If the program touches that page later, it faults again, and this time the OS *reads the page back from storage*.

#### Misconception 1: "Every page fault means the program crashed"

> [!question] Predict  
> Our loop takes 4 page faults while reading 4096 integers. Is the program crashing four times? What would make a fault fatal?

> [!check]- Answer & Why  
> **Refute:** Three of the four faults would be fatal only if faults meant failure, yet the program finishes correctly. The faults are handled invisibly, and the loop gets the right total.  
> **Repair:** A fault is the hardware asking the OS for help. Only an *illegal* access ends the program, such as touching an address in no allocated range or writing a read-only page. The OS makes that call in step 3 of the trace. Programs take large numbers of recoverable faults, especially at startup. A program that does not terminate at an ordinary page fault is behaving correctly.

#### Misconception 2: "Allocation immediately reserves physical frames for all requested memory"

> [!question] Predict  
> A program allocates 16 GiB on a machine with 8 GiB of RAM, then touches only the first 100 MiB. Does the allocation need 16 GiB of frames?

> [!check]- Answer & Why  
> **Refute:** If allocation grabbed frames, 16 GiB could never be granted on 8 GiB of RAM, yet many systems grant such requests.  
> **Repair:** Allocation only adds an allowed range to the OS's record, and all entries start with present = 0. Frames are consumed one page at a time as pages are first touched, here about 100 MiB worth. **Boundary:** Whether huge requests are accepted is an OS policy that varies. Some systems let a program ask for pages to be filled in advance, which moves the fault cost to allocation time. If the program later touched more than memory could hold, the OS would have to evict, or fail the program.

#### Cost: why a fault is not "just a cache miss"

A cache miss is handled entirely by hardware: the instruction waits while a block is fetched from memory. A page fault runs OS software. These are illustrative round numbers, not measurements, and real systems vary:

| Event | Typical cost | Ratio to a ~100 ns memory access |
| --- | --- | --- |
| Cache miss served by main memory | ~100 ns | 1× |
| Fault on a first-touch (zero-filled) page, no storage read | ~2 µs = 2,000 ns | ~20× |
| Fault served from an SSD | ~100 µs = 100,000 ns | ~1,000× |
| Fault served from a spinning disk | ~10 ms = 10,000,000 ns | ~100,000× |

The key boundary is this. **A zero-fill fault costs software time but no storage read, and a fault served from storage costs far more.** Because of that gap, a program that keeps evicting and reloading pages (thrashing) slows down catastrophically.

#### Worked example: cost of our loop

Assume each non-faulting access costs 1 ns (a cache hit), and a zero-fill fault adds 2,000 ns of handler time before the load re-executes for another 1 ns.

1. **Accesses without faults:** $4096 - 4 = 4092$ accesses at 1 ns = 4,092 ns. The four faulting accesses are counted separately below.
2. **Faulting accesses:** each costs $2000 + 1 = 2001$ ns, so $4 \times 2001 = 8004$ ns.
3. **Total:** $4092 + 8004 = 12{,}096$ ns.
4. **Share of time spent on faults:** $8000 / 12096 \approx 66\%$.

Only 4 of 4096 accesses (about 0.1%) fault, yet faults take about two-thirds of the run time. The program's reading is cheap, and the first touches dominate.

> [!question] Faded Example  
> The same loop reads an **8 KiB** array (2048 integers) with the same costs. Fill in the blanks:  
> (1) Number of faults = ___  
> (2) Non-faulting accesses = ___ at 1 ns = ___ ns  
> (3) Faulting accesses = ___ × 2001 ns = ___ ns  
> (4) Total = ___ ns, and the share spent in handler time is ___ %

> [!check]- Answer & Why  
> (1) 8192 bytes / 4096 = **2 faults**, one per page.  
> (2) $2048 - 2 = 2046$ accesses × 1 ns = **2,046 ns**.  
> (3) $2 \times 2001 =$ **4,002 ns**.  
> (4) Total = $2046 + 4002 =$ **6,048 ns**. Handler time is $2 \times 2000 = 4000$, and $4000 / 6048 \approx$ **66%**.  
> The share stays near 66% because both faults and accesses scale together: every extra page adds 1,024 cheap accesses and one expensive fault.

### Contrasting Cases

| Case | What the program does | Present bit | OS verdict | Storage read? | Outcome |
| --- | --- | --- | --- | --- | --- |
| **A.** First touch of newly allocated array | Reads `a[0]` | 0 | Legal | **No** (zero-fill) | Frame filled with zeros, load re-executes (~2 µs) |
| **B.** Re-touch of an evicted page that was modified | Reads a page the OS earlier pushed out | 0 | Legal | **Yes** | Page read from storage into a frame, load re-executes (SSD ~100 µs); eviction earlier cost a storage write |
| **C.** Write to an address outside any allocated range | Stores through a stray pointer | 0 | **Illegal** | No | OS terminates the program |
| **Non-example:** Cache miss | Reads data absent from the cache but present in memory | 1 (page is resident) | n/a, OS not involved | No | Hardware fetches the block, no exception (~100 ns) |

**Sorting by two questions:**

- *Did the OS get involved?* A, B, C yes; the cache miss no. Translation succeeded in the cache-miss case, so no exception fired.
- *Was it recoverable?* A and B yes; C no.
- Between A and B, the difference is whether the data already existed in storage. A creates a zero page. B must retrieve real data.

### Exit Check (Unassisted Production)

> [!question] Q1: Mechanism recall  
> From memory, list the steps from "present bit = 0" to "load completes", and say for each step whether hardware or the OS does it.

> [!check]- Answer & Why  
> (1) Hardware detects present = 0 and stops the load before it changes state. (2) Hardware saves the load's PC and the faulting address and jumps to the handler. (3) OS checks whether the access is legal. (4) OS gets a frame, evicting a victim if none is free (writing it to storage only if dirty). (5) OS fills the frame with zeros or reads the page from storage. (6) OS sets present = 1 and the frame number in the entry. (7) OS returns, and the hardware re-executes the same load, whose translation now succeeds.  
> The split follows who has the information: hardware sees the access and the pipeline, and the OS knows what the program may use and manages frames and storage.

> [!question] Q2: Discrimination  
> Classify each as recoverable fault, illegal access, or not a page fault at all, and say whether a storage read occurs:  
> (a) A program reads a page of its own array that the OS evicted to an SSD earlier.  
> (b) A program writes to address `0x0` when no allocated range includes it.  
> (c) A load's data is absent from the cache but its page is present in memory.  
> (d) A program's first store to a page of a freshly allocated array.

> [!check]- Answer & Why  
> (a) **Recoverable fault, storage read yes.** The page is legal but not resident, and its contents exist only in storage.  
> (b) **Illegal access.** No allocated range covers it, so the OS ends the program, and no storage read happens.  
> (c) **Not a page fault.** Translation succeeded; this is an ordinary cache miss handled by hardware.  
> (d) **Recoverable fault, no storage read.** It is a first touch, so the OS zero-fills a frame and re-executes the store.

> [!question] Q3: Novel transfer  
> A program may use only **2 frames**. It *writes* `a[i] = i` over a 12 KiB array (3 pages: P0, P1, P2) in order, then *reads* the whole array in order once. Use LRU eviction, a dirty page needs a storage write when evicted, and a page read back from storage and only read is clean. Count: total faults, storage reads, storage writes.

> [!check]- Answer & Why  
> **Pass 1 (writes):**
>
| Page | Fault? | Action |
| --- | --- | --- |
| P0 | Yes | Zero-fill, free frame used, becomes dirty |
| P1 | Yes | Zero-fill, last free frame used, dirty |
| P2 | Yes | No free frame: evict LRU P0 (dirty), 1 storage write, then zero-fill P2 |
>
> **Pass 2 (reads), resident P1, P2:**
>
| Page | Fault? | Action |
| --- | --- | --- |
| P0 | Yes | Storage read; evict LRU P1 (dirty), 1 storage write |
| P1 | Yes | Storage read; evict LRU P2 (dirty), 1 storage write |
| P2 | Yes | Storage read; evict LRU P0 (clean, only read), dropped with no write |
>
> **Totals: 6 faults, 3 storage reads, 3 storage writes.** The three pass-1 faults cost no reads (zero-fill). In pass 2 every page is evicted just before it is needed again, which is thrashing in miniature: the sequential sweep is the worst case for LRU with too few frames.

> [!question] Q4: Spiral link to the ISA contract (ch04.it01)  
> The ISA contract says each instruction appears to execute completely, in program order. How does fault handling preserve that, and what breaks if the OS resumed at PC + 4?

> [!check]- Answer & Why  
> The hardware stops the faulting load before any register or memory update, so it appears to execute *not at all* until restart. After the OS fixes the page, the load re-executes whole, and nothing earlier or later is disturbed. Older instructions finish, and younger ones are flushed and refetched.  
> Resuming at PC + 4 would skip the load, so its destination register would keep a stale value. The program would still be running, but with a wrong value, which is the worst kind of failure because nothing signals it.

> [!question] Q5: Spiral link to write-back and dirty lines (ch07.it06)  
> Compare a dirty cache line in a write-back cache with a dirty page. What is the same, and what differs in size and cost?

> [!check]- Answer & Why  
> **Same idea:** a dirty bit records "modified since loaded". On eviction, dirty data must be written to the next level down, and clean data can be dropped because a good copy exists below.  
> **Different scale:** a cache line holds tens of bytes and writes back to main memory in about 100 ns. A page holds 4096 bytes and writes back to storage, taking microseconds to milliseconds. The same bookkeeping is therefore far more costly here, so the OS tries hard to avoid needless eviction.

### Retention Anchors

**Lean primitives**

- Page fault = translation cannot finish (present = 0, or a forbidden access), so an exception hands control to the OS.
- Recoverable fault = legal address, page not loaded. Illegal access = no allocated range, or a forbidden kind of access, and the program is terminated.
- Demand paging = frames are bound to pages at first touch, not at allocation.
- Eviction = reclaim a frame; write the victim to storage only if dirty; mark its entry not present.

**Causal edges**

- Allocation → only records an allowed range → entries stay present = 0 → first touch faults.
- Fault → hardware stops the instruction cleanly → OS fixes the table → the *same* instruction re-executes → program sees only elapsed time.
- No free frame → OS evicts a victim → victim touched again later → storage-read fault.
- Zero-fill fault (~20× a memory access) ≪ storage-served fault (~1,000× to 100,000×), which is why thrashing is catastrophic.

**Refuted misconceptions**

- "Every page fault is a crash": no, most are routine and invisible to the program.
- "Allocation reserves frames": no, it only reserves the *right* to use an address range, and frames arrive at first touch.

**Boundary:** the costs above are illustrative orders of magnitude. The model assumes an OS that supports demand paging. Some systems fill pages up front, or forbid overcommitting.
