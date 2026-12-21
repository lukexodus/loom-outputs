## Chapter 4 Synthesis: Page Faults, Copy-on-Write, and Thrashing

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["mmap creates a VMA<br/>(permission, no frames yet)"] --> B["Access faults"]
    F["fork: shared frames,<br/>private writable pages made read-only"] --> W["Write to a read-only entry"]
    W --> B
    B --> C{"Does a VMA permit this access?"}
    C -->|No| S["SIGSEGV"]
    C -->|Yes| D{"What repair is needed?"}
    D -->|"Untouched page"| E["Supply a page"]
    D -->|"Copy-on-write, count above 1"| G["Copy into a new frame"]
    D -->|"Copy-on-write, count of 1"| H["Reuse frame, restore write"]
    D -->|"Contents only on storage"| I["Major fault: read and wait"]
    E --> J["Demand for frames rises"]
    G --> J
    I --> J
    J --> K["Frames run short: reclaim"]
    K --> L{"Was the evicted page needed soon?"}
    L -->|No| M["Little harm"]
    L -->|Yes| N["Refault"]
    N --> I
    N --> O["Tasks stall, CPU may sit idle"]
    O -->|"Mistake: add more work"| J
    K -->|"Cannot free enough"| P["OOM killer"]
```

Read it as two questions. **Is this access allowed, and how is it repaired?** Then, **can memory hold what is actively being used?**

### Side-by-Side Discrimination Table

| Confusable pair | First is true when | Second is true when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Minor vs major fault** | Repair needs no storage read | Repair waits for a storage read | Expecting every fault to cost a disk access |
| **Demand-zero vs copy-on-write fault** | First write to an untouched anonymous page | Write to a write-protected private page | Counting a copy where there was nothing to copy |
| **Copy-on-write vs `SIGSEGV`** | The VMA allows the write, although the entry is read-only | The VMA forbids the write | Treating the page table entry as the whole permission story |
| **Virtual size vs RSS** | You ask how much address space is mapped | You ask how much is resident in frames now | Reading a large `mmap` as large memory use |
| **`MAP_PRIVATE` vs `MAP_SHARED`** | Writes must stay private | Writes must be visible to other mappers | Expecting a child's private write to reach the parent |
| **LRU vs clock** | You know the full order of recent touches | You know only one referenced bit per page and the hand position | Choosing a clock victim by "oldest touch" |
| **Reclaim vs thrashing** | Cold pages leave and work continues | Active pages leave, return, and stall work | Calling any swap use an emergency |
| **Thrashing vs OOM** | Memory is being recycled, very slowly | Reclaim cannot satisfy a request | Waiting for an OOM kill to prove there is a problem |

### Interleaved Practice Set

Assume 4 KiB pages, no huge pages, and no prefaulting unless stated.

> [!question] 1. Two tables, one region  
> A parent maps 16 private anonymous pages, numbered 0–15, and writes to pages 0–9. It then calls `fork`. The child writes pages 0–3, reads pages 4–7, writes pages 10–11, and exits. The parent waits, then writes pages 0–9. No reclaim occurs. Count only faults and frames for this region.
>
> 1. How many faults and page copies happen in each phase?
> 2. What is the largest number of frames in use?
> 3. What changes if the parent instead writes pages 0–9 after the child's writes but **before** the child exits?

> [!check]- Answer & Why
>
| Phase | Faults | Copies | Frames afterward |
| --- | --- | --- | --- |
| Parent writes 0–9 | 10 | 0 | 10 |
| `fork` | 0 | 0 | 10 |
| Child writes 0–3 | 4 | 4 | 14 |
| Child reads 4–7 | 0 | 0 | 14 |
| Child writes 10–11 | 2 | 0 | 16 |
| Child exits | 0 | 0 | 10 |
| Parent writes 0–9 | 10 | 0 | 10 |
>
> The peak is **16 frames**. The parent's last 10 writes still fault because its entries remain read-only. Each frame's count is 1, so the kernel reuses it.
>
> If the child is still alive, pages 0–3 are reused (count 1), but pages 4–9 are copied (count 2). The parent takes 10 faults, makes 6 copies, and the peak becomes **22 frames**.

> [!question] 2. Allowed, shared, or neither?
>
> 
>
```c
int *p = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
              MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
int *s = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
              MAP_SHARED | MAP_ANONYMOUS, -1, 0);
p[0] = 1;
s[0] = 1;
if (fork() == 0) {
    p[0] = 2;
    s[0] = 2;
    _exit(0);
}
wait(NULL);
printf("%d %d\n", p[0], s[0]);
```
>
> Assume all calls succeed.
>
> 1. What is printed?
> 2. Which of the child's writes uses copy-on-write?
> 3. If `p` had been mapped with only `PROT_READ`, what would happen at `p[0] = 1`?

> [!check]- Answer & Why
>
> 1. It prints `1 2`.
> 2. Only `p[0] = 2`. The child gets its own copy of the private page. The write to `s` goes to a page that both processes share.
> 3. The process receives `SIGSEGV` before reaching `fork`. The VMA does not permit writing, so there is nothing for the kernel to repair.

> [!question] 3. One frame short  
> A program loops over four clean file-backed pages in the order A, B, C, D, three times. It starts with none of them in memory. Each storage read takes 5 ms, and reads happen one at a time.
>
> 1. With 3 frames and LRU, how many faults occur, and how much time is spent reading?
> 2. What if there are 4 frames?
> 3. A teammate says, "These pages are clean and swap is off, so this cannot be thrashing." Are they right?

> [!check]- Answer & Why
>
> 1. **12 faults, 60 ms.** After A, B, C fill the frames, D evicts A. The next access is A, which evicts B, the very page needed after that. Every access misses.
> 2. **4 faults, 20 ms.** All four pages fit after the first pass.
> 3. **No.** Clean pages need no write when evicted, but they must still be **read** again. The working set is four pages and only three frames exist. In a long-running loop, this sustained reloading is thrashing.

> [!question] 4. Two quiet CPUs  
> Both hosts show 8% CPU use and slow requests.
>
| Evidence | Host X | Host Y |
| --- | --- | --- |
| Swap | 3 GB used | None configured |
| Change in `pswpin` / `pswpout` over 10 s | Almost zero | Zero |
| Change in `pgmajfault` and `workingset_refault_file` | Almost zero | Large and continuing |
| Memory PSI | Near zero | High `some` and `full` |
>
> Which host is likely thrashing? What would you do next on each?

> [!check]- Answer & Why  
> **Host Y** is likely thrashing. File pages are being refaulted while tasks lose time to memory stalls. With no swap, `pswpin` and `pswpout` stay at zero and cannot reveal this. Reduce active demand (less concurrency or a smaller working set) or add RAM, then check that refaults and PSI fall.
>
> **Host X** shows no evidence of a current memory problem. Its occupied swap may hold cold pages. Find out what requests are waiting for, such as a lock, network reply, or ordinary file I/O. Adding work on either host just because the CPU is idle is not justified.

### Novel Transfer Challenge

> [!question] The cleanup that wrote everywhere  
> A photo-labeling service starts a parent process that loads 400 MiB of private anonymous data. It then forks 8 workers. The service has 1 GiB of RAM for these processes, plus swap. Each worker normally writes to about 20 MiB of the inherited pages.
>
> An update adds a cleanup pass in each worker. It sets a "visited" flag inside every object, and the objects are spread across all 400 MiB. All workers run the pass at once. The parent stays idle. Soon CPU use drops and requests stall. An engineer says, "Each worker's RSS did not grow, so memory is not the cause. The CPU is idle, so fork 8 more."
>
> 1. Estimate frame demand before and after the update. Ignore other memory use.
> 2. Why can RSS mislead here?
> 3. What evidence would test your explanation?
> 4. Propose a fix that keeps all 8 workers.

> [!check]- Answer & Why  
> **1. Demand**
>
> - Before: 400 + (8 × 20) = **560 MiB**, which fits.
> - After: 400 original + (8 × 400 copied) = **3600 MiB**, about 3.5 times the RAM available.
>
> The parent never writes, so the original frames remain in addition to the eight sets of copies.
>
> **2. RSS.** A worker's RSS already counts resident shared pages. Replacing a shared page with a private copy changes which frame is mapped, not how many pages that worker maps. Once reclaim begins, RSS can even fall.
>
> **The chain:** flag write → copy-on-write fault → more frames needed → reclaim → needed pages go to swap → major faults → stalled workers → idle CPU. Forking more workers would add demand.
>
> **3. Evidence**
>
> - `smaps_rollup`: Private memory rises while Shared memory falls.
> - `/proc/vmstat`, read twice: `pswpin`, `pswpout`, and `pgmajfault` keep climbing.
> - Memory PSI: `some` and `full` rise when the pass starts.
>
> **4. Fix.** Keep the visited flags in a separate compact table in each worker. The pass can then **read** the shared objects and **write** only its own table. If each table took 4 MiB, demand would be about 400 + 8 × (20 + 4) = **592 MiB**.
>
> Running fewer cleanup passes at once helps the overlap, but one full pass still needs about 400 MiB of copies. Disabling or staggering the pass can be a temporary measure while the table is built.
