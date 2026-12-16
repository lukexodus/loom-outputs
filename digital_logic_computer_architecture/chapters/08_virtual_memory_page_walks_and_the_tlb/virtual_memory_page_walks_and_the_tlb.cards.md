---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Virtual Addresses] Why is the page offset copied unchanged from virtual to physical address?
A: A page and a frame are the same size and move whole, so a byte's position inside its page equals its position inside the frame.
Extra: Only the page number is replaced by a frame number.

---

Q: [Ch08 / Virtual Addresses] A 4 KiB page, virtual address 0x00402ABC, maps to frame 0x9. What is the physical address?
A: 0x9ABC.
Extra: Offset = low 12 bits = 0xABC (3 hex digits). PA = frame × 0x1000 + offset = 0x9000 + 0xABC.

---

Q: [Ch08 / Virtual Addresses] Why can one virtual address name different physical bytes in two programs?
A: Each program has its own page-to-frame assignments, so the same page number can map to different frames.
Extra: A printed pointer is virtual. It is not a RAM location.

---

Q: [Ch08 / Virtual Addresses] Virtual pages 5 and 6 are neighbors. Must their frames be neighbors? What about bytes inside one page?
A: No for pages, yes for bytes inside one page.
Extra: Frames can be anywhere, but a page moves whole, so bytes within it stay adjacent.

---

Q: [Ch08 / Virtual Addresses] Boundary: how many offset bits does a 64 KiB page need, versus a 4 KiB page?
A: 16 bits versus 12 bits.
Extra: Page size = 2^(offset bits), so a larger page moves the page-number/offset split upward.

---

Q: [Ch08 / Page Tables] A page-table entry has P = 0 and a nonzero frame field. Why must you not form a physical address from it?
A: P = 0 means the entry is not present, so the access faults and no physical address is produced.
Extra: The frame field of a not-present entry is not a valid translation, and the faulting access changes no data.

---

Q: [Ch08 / Page Tables] An entry has P = 1 and frame number 0. Is the page unmapped?
A: No. Frame 0 is a valid frame, and presence is decided by the P bit alone.
Extra: Treating PFN 0 as "empty" is a named error trap.

---

Q: [Ch08 / Page Tables] A 4-byte load starts 2 bytes before a page boundary. What must the hardware check?
A: The entries of both pages, each with the correct permission for the access type.
Extra: Checking only the first page can miss a fault on the second.

---

Q: [Ch08 / Page Tables] How big is a flat page table for a 32-bit virtual space, 4 KiB pages, 8-byte entries?
A: 8 MiB.
Extra: Pages = 2^32 / 2^12 = 2^20, and the table counts all virtual pages × 8 B, whether used or not.

---

Q: [Ch08 / Multi-Level Walk] A successful access uses an L-level table. How many memory reads does it take without a TLB, and why in that order?
A: L + 1 reads: L walk reads first, then the data read.
Extra: The data's physical address is unknown until the last walk entry is read.

---

Q: [Ch08 / Multi-Level Walk] Why can the walk reads not be issued in parallel?
A: Each read's address is base + index × 8, and the next base comes from the previous read's entry, so the reads are serial.
Extra: Using the first table's base for read 2 is an error trap.

---

Q: [Ch08 / Multi-Level Walk] Each table fills one 4 KiB frame with 8-byte entries, and the offset is 12 bits. How many index bits per level, and how wide is the virtual address with 4 levels?
A: 9 bits per level, so 4 × 9 + 12 = 48 bits.
Extra: Entries per table = 4096 / 8 = 512 = 2^9.

---

Q: [Ch08 / Multi-Level Walk] In a 3-level walk, the level-2 entry has P = 0. How many reads occurred, and what is the outcome?
A: 2 reads, and no translation is found (not-present fault).
Extra: The level-3 table was never built, so there is nothing further to read.

---

Q: [Ch08 / Multi-Level Walk] When does splitting the page table into levels save memory, and when does it not?
A: It saves memory only when the address space is sparse, because absent subtrees need no tables.
Extra: A fully populated space needs all lower tables plus the extra top table.

---

Q: [Ch08 / Page Faults] Contrast a recoverable page fault with an illegal access.
A: Recoverable: a legal address whose page is not loaded, which the OS fixes. Illegal: an address outside any allocated range or a forbidden access kind, so the program is terminated.
Extra: "Every page fault is a crash" is a refuted misconception, because most faults are routine.

---

Q: [Ch08 / Demand Paging] Why does allocating memory not immediately consume frames?
A: Allocation only records an allowed address range. Entries stay P = 0, and a frame is bound at the first touch.
Extra: It reserves the right to use addresses, not the frames themselves.

---

Q: [Ch08 / Page Faults] Why can the program be unaware that a fault occurred?
A: The hardware stops the instruction cleanly, the OS fixes the table, and the same instruction re-executes, so the program sees only elapsed time.
Extra: Re-execution is why the fault must leave no partial effect.

---

Q: [Ch08 / Demand Paging] No free frame is available when a page fault occurs. What does the OS do with the victim?
A: It writes the victim to storage only if it is dirty, marks its entry not present, then reuses the frame.
Extra: If the victim is touched again later, that fault must read it back from storage.

---

Q: [Ch08 / Demand Paging] Why is thrashing catastrophic, using the chapter's illustrative costs?
A: A zero-fill fault costs about 20 memory accesses, while a storage-served fault costs about 1,000 to 100,000, so constant evict-and-reload dominates run time.
Extra: These costs are illustrative orders of magnitude, not measurements of a specific system.

---

Q: [Ch08 / TLB] An address arrives and the TLB has its entry. How many walk reads occur, and what happens to LRU order?
A: 0 walk reads, and that entry becomes most recently used.
Extra: A hit still changes who is evicted next.

---

Q: [Ch08 / TLB] A program makes 10 accesses, 3 of which miss in the TLB, with a 2-level table. How many walk reads occurred?
A: 6.
Extra: Walk reads = misses × levels = 3 × 2, and hits add none.

---

Q: [Ch08 / TLB] Contrast a TLB miss with a page fault.
A: A TLB miss on a present, permitted page is handled by the walk and refill and is not a fault. A page fault occurs when the walk finds P = 0 or a forbidden access.
Extra: A miss means the translation is not cached. A fault means the translation cannot be completed.

---

Q: [Ch08 / TLB] Are 0x7000 and 0x7FF8 different TLB entries with 4 KiB pages?
A: No. Both have VPN 0x7, so one entry covers both.
Extra: Drop the low 3 hex digits (the offset) before lookup.

---

Q: [Ch08 / TLB] A loop cycles through more pages than the TLB has entries, under LRU. Can it miss on every page access even if "most pages fit"?
A: Yes. Each page is evicted just before it is reused.
Extra: TLB reach = entries × page size, and it must cover the pages the loop keeps revisiting.

---

Q: [Ch08 / Context Switches] Why can a context switch without a flush or ASIDs cause wrong translations?
A: The root register changes, but the TLB does not watch it, so the old process's entries still hit.
Extra: Hits skip the page table, so the new process's table is never consulted for those pages.

---

Q: [Ch08 / Context Switches] Apply the two-question test to a TLB hit: what are the two questions?
A: Whose entry is it (identity), and is it still true (freshness)?
Extra: ASIDs answer only the first.

---

Q: [Ch08 / Context Switches] The OS edits a page-table entry in memory. When does the change reach the TLB?
A: Only after the OS invalidates the entry or the entry is evicted.
Extra: With several cores, every core that may hold the entry needs the invalidation.

---

Q: [Ch08 / Context Switches] Does adding ASIDs increase TLB capacity?
A: No. Labels separate processes but add no entries, so a large combined working set still causes misses.
Extra: ASID bit-width is finite, and reusing an ASID requires invalidation.

---

Q: [Ch08 / End-to-End Load] Why must a physically tagged cache wait for translation?
A: The tag compare needs the frame number, which comes from translation.
Extra: A TLB entry covers one page and a cache block covers 64 bytes, so they remember different things and forget independently.

---

Q: [Ch08 / End-to-End Load] A 32 KiB, 8-way cache has 64 B blocks and 4 KiB pages. Can the set read overlap the TLB lookup (VIPT)?
A: Yes. Sets = 32768 / (8 × 64) = 64, so index = 6 bits, and 6 + 6 block-offset bits = 12 ≤ 12 page-offset bits.
Extra: With overlap, a hit/hit load drops from 3 to 2 cycles under the unit's numbers.

---

Q: [Ch08 / End-to-End Load] The same design with 64 KiB and 8 ways: is simple VIPT overlap safe?
A: No. Sets = 128, so index = 7 bits, and 7 + 6 = 13 > 12 page-offset bits.
Extra: A bit taken from the page number can put one physical block in two sets. The safe condition is way size ≤ page size.

---

Q: [Ch08 / Capstone] A column walk with a power-of-two stride shows heavy misses although the total data fits in cache. What is the likely cause, and what test confirms it?
A: Conflict misses, because the stride maps accesses to few distinct index values. Confirm by checking whether a fully associative cache of the same capacity removes the extra misses.
Extra: Padding can fix conflict misses but cannot fix capacity misses.

---

Q: [Ch08 / Capstone] You pad the array and cache misses drop. Does this show the TLB problem is fixed?
A: No. Cache indexing and TLB capacity are independent mechanisms.
Extra: If a pass touches more pages than TLB entries, it still misses on every page entry.

---

Q: [Ch08 / Capstone] Does traversal order change the number of page faults?
A: No. Page faults depend on which pages are touched, not on the order.
Extra: Order does change cache and TLB hit patterns.

---

Q: [Ch08 / Capstone] Why write predicted miss, fault, and cycle counts before running anything?
A: A mismatch with the measurement shows which assumption (size, penalty, or replacement policy) was wrong.
Extra: The paper model is a hypothesis to test, not a result.

---

Q: [Ch08 / Capstone] How would you check the paper model on real hardware?
A: [Inference] Use performance counters such as `perf stat` on Linux. This is based on the chapter's anchor, and exact L1 and TLB event names vary by CPU.
Extra: [Unverified] I cannot verify the event names for any specific CPU.

---

Q: [Ch08 / Capstone] Why might a flat 100-cycle L1 miss penalty overstate real cost?
A: [Inference] Real machines have an L2/L3 behind L1, so many L1 misses are served faster than a full memory access.
Extra: [Unverified] Hardware prefetchers may also hide part of a strided column walk's cost, depending on the CPU. I cannot verify this for any specific machine.
