## Reclaim and Page Replacement

### Advance Organizer

**Goal.** Given a few frames and a list of page touches, you will simulate three rules for choosing which page to remove (FIFO, LRU, clock) and state what each removal costs.

**Two refreshers:**

- **Permissions and Faults:** each page-table entry has present and permission bits, and an access they do not allow raises a page fault, which the kernel either repairs or turns into `SIGSEGV`.
- **Demand Paging:** the kernel supplies a frame on first touch. A *minor* fault needs no storage read, while a *major* fault does.

**When this applies.** Physical memory has a limited number of frames. When the kernel needs one and too few are free, it must take one back. This job is called **reclaim**. Removing one particular page from its frame is **eviction**, and the page chosen is the **victim**.

> [!question] Entry Prediction  
> The kernel must free a frame. There are two candidates:
>
> - Frame A holds a page of your program's code, loaded from the executable file and never modified.
> - Frame B holds a heap page that your program filled with numbers.
>
> For each one, what must be written to storage (SSD or disk) before the frame can be reused?

> [!check]- Answer & Why  
> **A: nothing.** An identical copy is already in the executable file, so the kernel can drop the page and read it again later.
>
> **B: its contents must be saved**, because RAM holds the only copy. The kernel writes it to **swap**, an area of storage set aside for this purpose. With no swap, B cannot be evicted.
>
> So "every evicted page is written to swap" is false. What happens depends on where else a copy exists.

### Conceptual Why + Worked Example

#### Step 1: Ask whether a file is behind the page

| Kind of page | Plain meaning | Examples | To evict it |
| --- | --- | --- | --- |
| **Page cache**, clean | A frame holding file contents that match the file | Program code, a file you only read | Drop it. No write. |
| **Page cache**, dirty | File contents changed in RAM but not yet in the file | Data changed by `write()` or through a `MAP_SHARED` mapping | Write it to **its file**, then drop it. |
| **Anonymous** | A page with no file to return it to | Heap, stack, a private copy made by copy-on-write | Write it to **swap**, then drop it. |

Copying a modified page out to storage is called **writeback**. The page-table dirty bit tells the kernel about writes through a mapping, and the kernel marks the page itself when data arrives by `write()`.

Two details change the cost:

- The kernel also writes dirty file pages back in the background, so a page may already be clean when it is chosen.
- An anonymous page that was read back from swap, and has not changed since, may still have a valid copy there. It can then be dropped without another write.

> [!question] Run it on Linux: predict first  
> Run this in a disk-backed directory (`/tmp` is held in RAM on some systems). `dd` here creates a 200 MiB file, and `sync` asks the kernel to write out all dirty data now.
>
> 
>
```bash
dd if=/dev/zero of=big.bin bs=1M count=200
grep -E '^(Cached|Dirty):' /proc/meminfo   # Cached = page cache size
sync
grep -E '^(Cached|Dirty):' /proc/meminfo
rm big.bin
```
>
> What should `sync` do to each number?

> [!check]- Answer & Why  
> `Dirty` should fall sharply, while `Cached` stays about the same. Writeback makes pages **clean** but does not evict them. They remain cached and can now be dropped with no further write. If `Dirty` was already low before `sync`, background writeback got there first. Other programs also move these numbers, so expect approximate values.

#### Step 2: Evict safely

```mermaid
flowchart TD
    V["Victim chosen"] --> U["Clear present bit in every page table mapping it, invalidate TLB entries"]
    U --> K{"File behind the page?"}
    K -->|"yes (page cache)"| D{"Dirty?"}
    K -->|"no (anonymous)"| S{"Valid copy already in swap?"}
    D -->|no| F["Reuse the frame"]
    D -->|yes| WF["Write to its file"] --> F
    S -->|yes| F
    S -->|no| SP{"Swap space free?"}
    SP -->|yes| WS["Write to swap, record where"] --> F
    SP -->|no| X["Cannot evict: restore mapping, pick another"]
```

The mapping is removed **first** so the program cannot change the page after it has been saved. A frame shared after `fork` must be unmapped from every process that maps it.

This connects to Permissions and Faults. The next touch finds present = 0 and faults. The kernel then checks its records. A legal address whose page was evicted gets the page brought back (for swap, the non-present entry records where it is). An illegal access still gets `SIGSEGV`.

#### Step 3: Choose the victim

A **reference string** is the ordered list of pages a program touches. A **hit** means the page is already in a frame.

| Policy | Victim | Information it needs |
| --- | --- | --- |
| **FIFO** | The page loaded longest ago | A queue in load order. Hits change nothing. |
| **LRU** (least recently used) | The page *touched* longest ago | The order of every touch |
| **Clock** | The first page found, going round a circle, that has not been touched lately | One accessed bit per page |

LRU relies on locality of reference: a page used recently is likely to be used again soon. Exact LRU is too expensive, because the hardware does not report the order of every memory access to the kernel. It only sets the **accessed bit**. Clock approximates LRU with that bit, called R below.

**Clock rules:**

1. **Hit:** the hardware sets R = 1. The hand does not move.
2. **Fault with a free slot:** load the page with R = 1. Slots fill in order and the hand stays at the first.
3. **Fault with no free slot:** look at the page under the hand. If R = 1, set R = 0 and move on (a "second chance"). If R = 0, evict it, load the new page there with R = 1, and move the hand one step.

#### Worked trace: 3 frames

Reference string: `1 2 3 4 2 5 2 1 3 2`. In the table, **F** is a fault, ▸ marks the clock hand, and `*` means R = 1.

| t | Touch | FIFO (oldest → newest) | LRU (stalest → freshest) | Clock slots S0 S1 S2 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 **F** | 1 **F** | ▸1* – – **F** |
| 2 | 2 | 1 2 **F** | 1 2 **F** | ▸1* 2* – **F** |
| 3 | 3 | 1 2 3 **F** | 1 2 3 **F** | ▸1* 2* 3* **F** |
| 4 | 4 | 2 3 4 **F**, out 1 | 2 3 4 **F**, out 1 | 4* ▸2 3 **F**, out 1 |
| 5 | 2 | 2 3 4 hit | 3 4 2 hit | 4* ▸2* 3 hit |
| 6 | 5 | 3 4 5 **F**, out 2 | 4 2 5 **F**, out 3 | ▸4* 2 5* **F**, out 3 |
| 7 | 2 | 4 5 2 **F**, out 3 | 4 5 2 hit | ▸4* 2* 5* hit |
| 8 | 1 | 5 2 1 **F**, out 4 | 5 2 1 **F**, out 4 | 1* ▸2 5 **F**, out 4 |
| 9 | 3 | 2 1 3 **F**, out 5 | 2 1 3 **F**, out 5 | 1* 3* ▸5 **F**, out 2 |
| 10 | 2 | 2 1 3 hit | 1 3 2 hit | ▸1* 3* 2* **F**, out 5 |
| **Faults** |  | **8** | **7** | **8** |

The clock just after t = 5, about to handle the touch of page 5:

```mermaid
flowchart LR
    H(["hand"]) --> S1["S1: page 2, R=1"]
    S1 --> S2["S2: page 3, R=0"]
    S2 --> S0["S0: page 4, R=1"]
    S0 --> S1
```

**Why the key steps go this way:**

- **t = 4:** all three clock pages have R = 1. The hand clears all three, returns to page 1, and evicts it. When every bit is set, clock behaves like FIFO.
- **t = 5:** the hit on page 2 changes nothing in FIFO. It makes page 2 freshest in LRU and sets its R bit in clock.
- **t = 6:** FIFO evicts page 2 although it was just used. LRU evicts page 3. Clock sees page 2 with R = 1, spares it, and evicts page 3.
- **t = 7:** FIFO pays for its choice with a fault. The other two hit.
- **t = 9:** clock evicts page 2, although LRU keeps it. The sweep at t = 8 had cleared its bit, so clock no longer knows that page 2 was used more recently than page 5.
- **t = 10:** that difference costs clock one extra fault.

#### Price the evictions

An eviction can cost two transfers between RAM and storage:

$$
\text{transfers} = \underbrace{\text{write now}}_{0 \text{ or } 1} + \underbrace{\text{read later, if touched again}}_{0 \text{ or } 1}
$$

Assume that swap exists, that no background writeback happens during the trace, and that pages 2, 3 and 5 are written on every touch.

| Page | What it is | Write when evicted | First touch |
| --- | --- | --- | --- |
| 1 | Program code | none | read from file |
| 2 | Heap (anonymous) | to swap | zero-filled, no read |
| 3 | `MAP_SHARED` log file | to the file | read from file |
| 4 | Read-only data file | none | read from file |
| 5 | Stack (anonymous) | to swap | zero-filled, no read |

Every fault after an eviction needs one read.

| Policy | Victims in order (W = written) | Writes | Reads (major faults) | Minor faults | Total transfers |
| --- | --- | --- | --- | --- | --- |
| FIFO | 1, 2(W), 3(W), 4, 5(W) | 3 | 6 | 2 | **9** |
| LRU | 1, 3(W), 4, 5(W) | 2 | 5 | 2 | **7** |
| Clock | 1, 3(W), 4, 2(W), 5(W) | 3 | 6 | 2 | **9** |

These count transfers, not waiting time. A program does not necessarily wait for every write.

### Faded Example

There are 3 frames and swap exists. **H** is a heap page and **L** is a `MAP_SHARED` log, both written on every touch. **C** is code and **D** is a data file that is only read. The string is `H C L D C H L`.

> [!question] Fill in every `?`, then give faults, writes and reads for each policy
>
| t | Touch | FIFO | LRU | Clock |
| --- | --- | --- | --- | --- |
| 1 | H | H F | H F | ▸H* – – F |
| 2 | C | H C F | H C F | ▸H* C* – F |
| 3 | L | H C L F | H C L F | ▸H* C* L* F |
| 4 | D | C L D F, out H | C L D F, out H | D* ▸C L F, out H |
| 5 | C | C L D hit | ? | ? |
| 6 | H | L D H F, out C | ? | ? |
| 7 | L | ? | ? | ? |

> [!check]- Answer & Why
>
| t | Touch | FIFO | LRU | Clock |
| --- | --- | --- | --- | --- |
| 5 | C | C L D hit | L D C hit | D* ▸C* L hit |
| 6 | H | L D H F, out C | D C H F, out L | ▸D* C H* F, out L |
| 7 | L | L D H hit | C H L F, out D | D L* ▸H* F, out C |
>
> At t = 6 clock finds C with R = 1, clears it, and evicts L, whose bit is 0. At t = 7 it clears D and then evicts C.
>
| Policy | Faults | Writes | Reads |
| --- | --- | --- | --- |
| FIFO | 5 | 1 (H to swap) | 4 (C, L, D, H) |
| LRU | 6 | 2 (H to swap, L to file) | 5 (C, L, D, H, L) |
| Clock | 6 | 2 (H to swap, L to file) | 5 (C, L, D, H, L) |
>
> FIFO wins on this string. LRU guesses the future from the past, and a guess can be wrong.

### Boundary Conditions & Failure Modes

#### More frames do not always mean fewer faults

> [!question] Predict  
> FIFO runs `1 2 3 4 1 2 5 1 2 3 4 5` and takes 9 faults with 3 frames. With 4 frames, must it take 9 or fewer?

> [!check]- Answer & Why  
> No. It takes **10**. The faulting touches are:
>
| Frames | Faulting touches, in order | Count |
| --- | --- | --- |
| 3 | 1 2 3 4 1 2 5 3 4 | 9 |
| 4 | 1 2 3 4 5 1 2 3 4 5 | 10 |
>
> An extra frame changes *when* pages are loaded, which changes FIFO's eviction order, and here the new order is worse. This is called **Belady's anomaly**.

LRU cannot do this. With $n$ frames it holds the $n$ most recently used pages. With $n+1$ frames it holds those same pages plus one more, so every hit stays a hit. On the string above, LRU goes from 10 faults to 8. FIFO lacks this guarantee, and so does clock.

#### Linux uses neither exact LRU nor the toy clock

- The classic design keeps pairs of "active" and "inactive" lists, roughly "seems in use" and "seems unused", and looks for victims on the inactive side. [lwn](https://lwn.net/Articles/1060967/)
- An alternative, multi-generational LRU, was merged in kernel 6.1, and it sorts pages into several age groups. [lwn](https://lwn.net/Articles/1060967/)
- Which one is on by default depends on the distribution's build options. Check `/sys/kernel/mm/lru_gen/enabled`, where a non-zero hex value indicates the multi-generational one. [pbxscience](https://pbxscience.com/multi-gen-lru-four-years-on-what-it-does-how-to-enable-it-and-why-its-future-is-being-debated/)[fosslinux](https://www.fosslinux.com/162660/linux-memory-pressure-explained.htm)

Both are approximations, so do not expect your hand trace to predict Linux's exact victims.

#### Where the simple model breaks

- **No swap, or swap full:** anonymous pages that need saving cannot be evicted.
- **Files that live only in RAM:** shared memory and files in a RAM-backed `/tmp` are counted in the page cache, but they need swap to be evicted.
- **Private file mappings:** once written, the page is a private anonymous copy. It goes to swap and never back to the file.
- **Locked pages:** a program can ask for pages to be locked in RAM, and those are not evicted.
- **Timing:** the kernel usually starts reclaiming before the last free frame is gone.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: trace and price  
> There are 3 frames and swap exists. No background writeback occurs.
>
> - **K:** program code.
> - **M:** `MAP_PRIVATE` file mapping, written on every touch.
> - **N:** `MAP_SHARED` file mapping, written on every touch.
> - **J:** heap, written on every touch.
>
> String: `N K M J K N K M J`
>
> For FIFO, LRU and clock, give the victims in order, the faults, the writes (and where each goes), and the reads. Count the first touch of M as one read and ignore any leftover cached copy of the original.

> [!check]- Answer & Why
>
| t | Touch | FIFO | LRU | Clock |
| --- | --- | --- | --- | --- |
| 3 | M | N K M F | N K M F | ▸N* K* M* F |
| 4 | J | K M J F, out N | K M J F, out N | J* ▸K M F, out N |
| 5 | K | K M J hit | M J K hit | J* ▸K* M hit |
| 6 | N | M J N F, out K | J K N F, out M | ▸J* K N* F, out M |
| 7 | K | J N K F, out M | J N K hit | ▸J* K* N* hit |
| 8 | M | N K M F, out J | N K M F, out J | M* ▸K N F, out J |
| 9 | J | K M J F, out N | K M J F, out N | M* J* ▸N F, out K |
>
| Policy | Victims | Faults | Writes | Reads | Transfers |
| --- | --- | --- | --- | --- | --- |
| FIFO | N, K, M, J, N | 8 | 4 (N twice to file; M, J to swap) | 7 | 11 |
| LRU | N, M, J, N | 7 | 4 (N twice to file; M, J to swap) | 6 | 10 |
| Clock | N, M, J, K | 7 | 3 (N to file; M, J to swap) | 6 | 9 |
>
> LRU and clock tie on faults but not on cost. Clock's last victim is clean code, while LRU's is a dirty file page. M goes to swap because writing it created a private anonymous copy.

> [!question] Problem 2: transfer to a live system  
> A server reports the following. `AnonPages` is the total size of anonymous pages in use.
>
> 
>
```text
MemTotal:     8192000 kB
MemFree:        90000 kB
AnonPages:    7600000 kB
Cached:        250000 kB
Dirty:            400 kB
SwapTotal:          0 kB
```
>
> Its program now shows frequent major faults when running its own code. A colleague says, "There is no swap, so memory shortage cannot be causing storage traffic." Explain what is happening and judge the claim.

> [!check]- Answer & Why  
> The claim is wrong. With `SwapTotal` at 0, the 7,600,000 kB of anonymous pages cannot be evicted. Reclaim has to take its frames mainly from the page cache, at most about 250,000 kB, and that includes the program's own code.
>
> Code pages are clean, so evicting them costs **no write**. The next time the program runs that code, it must **read** the page back, which is a major fault. A small pool of file pages being dropped and reread fits this evidence. To confirm it, you would want to see that the faulting addresses fall in code regions and that they recur. Dirty file pages, though few here, would also cause writes.

### Retention Anchors

**Decision triggers.** To price an eviction, ask in order:

1. Is there a file behind the page?
2. If there is, is it dirty? If there is not, is there a valid swap copy or free swap space?
3. Will the page be touched again?

**Invariants.**

- A clean file page is evicted with no write.
- A dirty file page goes to its file, and an anonymous page goes to swap.
- FIFO remembers load order, LRU remembers touch order, and clock remembers one bit per page.
- Adding a frame never increases LRU faults. FIFO and clock carry no such promise.

**Error traps.**

- Reordering the FIFO queue on a hit.
- Evicting a clock page with R = 1 instead of clearing the bit and moving on.
- Treating the fault count as the I/O cost.
- Sending a written `MAP_PRIVATE` page back to its file.
- Assuming that no swap means no storage traffic from reclaim.
