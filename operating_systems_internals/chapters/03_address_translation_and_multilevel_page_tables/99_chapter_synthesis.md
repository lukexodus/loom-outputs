## Chapter 3 Synthesis: Address Translation and Multi-Level Page Tables

*Source labels: **[Anchor]** means the point comes from a unit's Retention Anchors. **[Extension]** means I reasoned it from the anchors, and you should treat it as unverified until you check it against your course text. All problem numbers below are my own worked examples, not taken from the units.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Virtual Address Spaces: each process has its own translation map"] --> B["Paging by Hand: split VA into page number and offset"]
  B --> T{"TLB has an entry for this page number?"}
  T -->|"Hit: 1 read"| E["PA = frame number joined with unchanged offset"]
  T -->|"Miss"| C["Multi-Level Tables: walk one level at a time"]
  C --> D{"Entry usable at every level?"}
  D -->|"Yes"| E
  E --> INS["Insert entry into TLB"]
  D -->|"No: not present or forbidden"| F["Permissions and Faults: page fault"]
  F --> G{"Region record allows this access?"}
  G -->|"Yes"| H["Kernel repairs the entry, instruction runs again"]
  H --> B
  G -->|"No"| I["SIGSEGV, signal 11, then log line if unhandled"]
  K["Kernel edits a page table"] --> L["Invalidate TLB copies on every CPU, wait for acknowledgements"]
  L -.->|"stale copies would bypass the new table"| T
  A -.->|"untagged TLB: flush on process switch"| T
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or read A when... | Use or read B when... | Failure mode when confused |
| --- | --- | --- | --- |
| Virtual address vs physical address [Virtual Address Spaces] | A: you hold a program's pointer. It only means something inside one address space. | B: you hold the final result of a translation. It names a location in the machine's physical memory. | Treating a printed pointer as a RAM location, or assuming equal pointers in two processes mean shared data. |
| Page number vs offset [Paging by Hand] | A: the page number (`va >> k`) is the part the table replaces with a frame number. | B: the offset (`va & (page_size - 1)`) is carried across unchanged. | Changing the offset, or dropping leading zeros of the offset (3 hex digits for 4 KiB pages). |
| Single-level vs multi-level table [Multi-Level Page Tables] | A: one flat table. Its size is fixed by the whole address range. | B: a tree where tables exist only if something is mapped beneath them. The root always exists. | Believing multi-level always saves memory. It costs slightly more when the space is fully mapped. |
| Leaf fault vs upper-level fault [Multi-Level Page Tables] | A: the walk reached the last level and that entry was not usable. | B: an upper entry had present = 0, so the walk stopped earlier with fewer reads done. | Assuming every fault happens at the leaf, which gives the wrong read count. |
| Not-present fault vs forbidden access [Permissions and Faults] | A: the entry is unusable, but the kernel's region record may allow the access. It repairs the entry and reruns the instruction. | B: the region record forbids it. The kernel sends SIGSEGV. | Reading "not present" as "illegal". Present or not does not decide legality. |
| Permission bits (P, W, U, NX) vs record bits (A, D) [Permissions and Faults] | A: P, W, U, NX decide whether an access may proceed. | B: A and D only record that the page was used or written. | Treating A or D as if they grant or deny access. |
| TLB miss vs page fault [The TLB] | A: a miss means no cached entry, so hardware walks the table. It is a normal, slower path. | B: a fault happens only when that walk fails. | Calling every miss a fault. |
| Process-switch flush vs mapping-edit invalidation [The TLB] | A: an untagged TLB needs a flush when the address space changes. | B: any TLB, tagged or not, needs invalidation when the page-table original changes. | Thinking tags remove the need to invalidate after edits. |
| Processes vs threads on the same pointer [Virtual Address Spaces] | A: separate maps, so the same pointer can reach different bytes. | B: one shared map, so the same pointer reaches the same byte. | Assuming isolation between threads, or sharing between processes, without checking the maps. |

### Interleaved Practice Set

> [!question] **Problem 1: Same pointer, two processes, one bad write**  
> The page size is 4 KiB. Processes P and Q both print the pointer `0x5A3C`. In P's table, entry 5 is present, user-accessible, **not writable**, and holds frame `0x2C`. In Q's table, entry 5 holds frame `0x91`.  
> (a) What physical address does P reach? (b) What does Q reach? (c) Does the matching pointer mean P and Q share data? (d) P then does a user-mode **write** to `0x5A3C`. What is the hex error code, and what happens next if P's region record says the region is read-only?

> [!check]- Answer & Why  
> **(a)** 4 KiB means k = 12, so the page number is `0x5A3C >> 12 = 5` and the offset is `0xA3C`. The physical address is `(0x2C << 12) | 0xA3C = 0x2CA3C`. [Paging by Hand]  
> **(b)** `(0x91 << 12) | 0xA3C = 0x91A3C`. The offset is the same and only the frame differs. [Paging by Hand]  
> **(c)** No. The pointer is a virtual address, and the two tables lead to different frames, so these are different bytes (`0x2CA3C` vs `0x91A3C`). [Virtual Address Spaces]  
> **(d)** The page is present (`1`), the access is a write (`2`) and it comes from user mode (`4`), so the code is `1 + 2 + 4 = 0x7`. The W check fails, so the CPU raises a page fault and the kernel consults the region record. The record forbids writes, so the kernel sends SIGSEGV (signal 11). [Permissions and Faults]

> [!question] **Problem 2: Counting tables, then counting reads**  
> A 32-bit machine has 4 KiB pages, 4-byte entries, and a two-level table, where each table is exactly one page. (a) How many index bits does each level use? (b) A process fully uses one contiguous 8 MiB region that starts on a 4 MiB boundary. How many tables does it need, and how many bytes do they take? (c) How big would a flat one-level table be? (d) The process reads the 8 MiB region in order, 4-byte integers at a time. Assume the TLB can hold the current page's entry, a hit costs 1 read, and a miss costs 2 extra table reads. How many reads does one 4 KiB page take? (e) If the process mapped all 4 GiB instead, which design uses more memory?

> [!check]- Answer & Why  
> **(a)** Entries per table = 4096 ÷ 4 = 1024 = 2^10, so each level uses 10 index bits. 10 + 10 + 12 offset bits = 32. [Multi-Level Page Tables]  
> **(b)** One leaf table covers 1024 × 4 KiB = 4 MiB, so 8 MiB needs 2 leaf tables. Add the root, which always exists, for 3 tables. 3 × 4 KiB = 12 KiB. Count tables, not pages. [Multi-Level Page Tables]  
> **(c)** A flat table has 2^20 entries × 4 B = 4 MiB.  
> **(d)** One 4 KiB page holds 1024 four-byte integers. The first access misses and costs 1 + 2 = 3 reads. The other 1023 hit and cost 1 each. The total is 3 + 1023 = **1026 reads**, about one extra read per 512 accesses. This works because of spatial locality: one entry covers the whole page. [The TLB] *[Extension: I assumed the miss penalty of 2 extra reads carries over to this two-level layout.]*  
> **(e)** Fully mapped, the multi-level design needs 1 root + 1024 leaf tables = 1025 tables = 4100 KiB. That is slightly more than the flat 4096 KiB. [Multi-Level Page Tables]

> [!question] **Problem 3: Reading a log line**  
> A program dies and the kernel log shows `segfault at 7f3a2000 ip 0000000000401136 error 6`. (a) Split the `at` address with 4 KiB pages. (b) Decode `error`. (c) A different run touches a page the region record **allows** but that is not yet present, and the program continues with no log line. Why is this run different? (d) In a two-level walk for the logged access, the root entry was present and the leaf entry had P = 0. How many table reads happened before the fault? (e) What if the root entry itself had P = 0?

> [!check]- Answer & Why  
> **(a)** Page number `0x7F3A2`, offset `0x000`. [Paging by Hand]  
> **(b)** `6 = 2 + 4`: a write (`2`) from user mode (`4`). The present bit (`1`) is clear, so the page was not present. [Permissions and Faults]  
> **(c)** In the other run, the kernel checked the region record, found the access allowed, repaired the entry, and reran the instruction. No signal means no log line. A log line only appears after the access was judged forbidden, so the first run was refused even though "not present" alone would not have been fatal. [Permissions and Faults]  
> **(d)** Two reads: the root, then the leaf where the walk failed. [Multi-Level Page Tables]  
> **(e)** One read. An upper-level not-present entry faults earlier. [Multi-Level Page Tables]

> [!question] **Problem 4: Stale entries**  
> A CPU runs process A and caches "page 5 → frame `0x2C`" in an untagged TLB. The kernel then switches this CPU to process B, whose own table maps page 5 to frame `0x91`. (a) If nothing is flushed, what does B's read of `0x5010` reach, and why is that a problem? (b) Separately, two threads of A run on CPU 0 and CPU 1. The thread on CPU 1 unmaps page 9 by editing A's page table. What must the kernel still do, and why?

> [!check]- Answer & Why  
> **(a)** B hits the stale entry and reads frame `0x2C` (A's data) instead of `0x91`. B's table is correct, but the TLB entry describes A's address space, so isolation breaks. The untagged TLB needs a flush on the switch. Tagged entries would avoid the flush. [The TLB, Virtual Address Spaces]  
> **(b)** The two threads share one map. The edit does not update copies already inside each CPU's TLB, so CPU 0 might keep using the old translation. The kernel must invalidate on every CPU that may hold the entry and wait for acknowledgements. [The TLB]

### Novel Transfer Challenge

> [!question] **A hypothetical 47-bit machine**  
> A made-up CPU uses 16 KiB pages and 8-byte table entries, with each table exactly one page and **three** levels. The kernel maps exactly **one** page for a new process: the virtual address `0x10_0400_C123` belongs to it, and the last-level entry holds frame `0x77`.  
> (a) How many offset bits and how many index bits per level? (b) Split `0x10_0400_C123` into its three indices and offset. (c) What physical address does it reach? (d) How much memory do the tables for this one mapped page take? (e) On a TLB miss, how many reads happen in total, and how many on a hit? (f) Later the kernel unmaps the page. Besides editing the table, what else must it do, and what goes wrong if it skips that step?

> [!check]- Answer & Why  
> **(a)** 16 KiB = 2^14, so 14 offset bits. Entries per table = 16 KiB ÷ 8 B = 2048 = 2^11, so each level uses 11 index bits. Total: 11 × 3 + 14 = 47 bits. [Multi-Level Page Tables, Paging by Hand]  
> **(b)** The address is 2^36 + 2^26 + 3·2^14 + `0x123`. The offset is `0x123` (below 2^14). The last-level index is 3, the middle index is 2, and the top index is 1. [Paging by Hand]  
> **(c)** `(0x77 << 14) | 0x123 = 0x1DC000 | 0x123 = 0x1DC123`. The offset is unchanged. [Paging by Hand]  
> **(d)** The root table always exists, and every other table exists only if something is mapped beneath it. This mapping needs the root, one middle table and one last-level table: 3 tables × 16 KiB = **48 KiB**, even though only one page is mapped. [Multi-Level Page Tables]  
> **(e)** On a hit, 1 read. On a miss: 3 table reads (one per level) + 1 data read = 4. This extends the TLB unit's "miss costs extra reads" rule by one extra level. *[Extension: the units give 2 extra reads for a two-level walk; I assumed one extra read per level.]* [The TLB]  
> **(f)** The kernel must invalidate any TLB copy of the old translation on every CPU that may hold one, and wait for acknowledgements. Otherwise a CPU could keep using the stale entry, because editing the table does not update cached copies. [The TLB]
