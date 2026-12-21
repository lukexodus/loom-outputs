---
deck: Learning::operating_systems_internals
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Demand Paging] Why does `mmap`ing 1 GiB of anonymous memory raise a process's virtual size but leave its resident size almost unchanged?
A: `mmap` only creates a VMA that records the range as legal. No frames are assigned until a page is first touched.
Extra: Allocation is lazy: the kernel binds frames at first use, not at address reservation.

---

Q: [Ch4 / Demand Paging] What does the kernel check first when a not-present page faults, and what are the two possible outcomes?
A: It looks for a VMA that permits the access. If one exists, it gets a frame, installs the PTE, and retries the instruction. If none does, the process gets `SIGSEGV`.
Extra: The VMA is the kernel's record of legal addresses, so a fault is a legality check before it is a repair.

---

Q: [Ch4 / Demand Paging] Minor fault vs major fault: what single property separates them?
A: A major fault must read storage before it can be repaired, so the thread blocks. A minor fault is repaired without reading storage.
Extra: Example: zero-filling a fresh anonymous page is minor, while faulting in a file page that is not cached is major.

---

Q: [Ch4 / Demand Paging] A program `mmap`s 400 MiB of fresh anonymous memory and writes one byte into every 4 KiB page. About how many page faults should it take, assuming no prefaulting?
A: About 102,400, one per distinct untouched page (400 MiB / 4 KiB).
Extra: Count distinct untouched pages, not bytes written or accesses made.

---

Q: [Ch4 / Demand Paging] The same 400 MiB mapping is now written byte by byte, every byte, instead of one byte per page. How does the fault count change?
A: It doesn't. It is still about 102,400.
Extra: Only the first touch of each page faults. Later accesses to a resident page hit the PTE.

---

Q: [Ch4 / Demand Paging] A program frees a 100 MiB buffer to its allocator and then allocates 100 MiB again. Why might it see far fewer faults the second time?
A: The allocator may reuse the same already-resident pages, so no new first-touch faults happen.
Extra: A fresh `mmap` makes the pages untouched again and brings the faults back.

---

Q: [Ch4 / Demand Paging] When does "one page written, one fault" fail?
A: It fails when pages are huge, when the write isn't the first touch, when the range was prefaulted, or when a file backs the page and may need a read.
Extra: The rule assumes small pages, a first write, no prefaulting, and new memory with no file behind it.

---

Q: [Ch4 / fork and COW] Why does `fork` mark private writable pages read-only in both parent and child?
A: Both page tables now point at the same frames, and the read-only bit makes the first write from either side fault. That fault is the kernel's chance to copy before the other side sees the change.
Extra: Without the write-protect, a store would silently modify the other process's memory.

---

Q: [Ch4 / fork and COW] On a write fault to a COW page, how does the kernel decide between copying and reusing the frame?
A: It checks the frame's reference count. A count above 1 means copy into a new frame. A count of 1 means reuse the frame and just make the entry writable.
Extra: The count says whether anyone else still depends on the old contents.

---

Q: [Ch4 / fork and COW] After `fork`, page P is private and shared, with frame count 2. The child writes to P, then the parent writes to P. How many copies are made?
A: One. The child's write copies the page and drops the old frame's count to 1. The parent's write then faults, because its entry is still read-only, but it reuses the frame.
Extra: Fault count and copy count differ. The last user's entry stays read-only until it faults.

---

Q: [Ch4 / fork and COW] Why does the kernel invalidate the TLB entry before retrying a COW store?
A: The TLB may still cache the old read-only translation, so the retried store would fault again or use the stale mapping.
Extra: Order is: fix the PTE, invalidate the stale entry, then retry the store.

---

Q: [Ch4 / fork and COW] Why does the kernel check the VMA before treating a write fault on a read-only PTE as COW?
A: A read-only PTE doesn't say whether the write is legal. If the VMA forbids writing, the fault is a genuine violation and the process gets `SIGSEGV`.
Extra: COW applies only when the VMA allows the write and the PTE is read-only because of sharing.

---

Q: [Ch4 / fork and COW] After `fork`, a writer stores to a `MAP_SHARED` page and the other process reads it. Contrast what happens here with a `MAP_PRIVATE` page.
A: With `MAP_SHARED`, the writer's store is visible to the other process and nothing is copied. With `MAP_PRIVATE`, the write faults and the writer gets its own copy.
Extra: `MAP_SHARED` means the frame is meant to be shared, so there is no COW.

---

Q: [Ch4 / fork and COW] A parent has an explicit 2 MiB huge page shared with its child after `fork`. The child writes one byte. How much memory is copied?
A: The whole 2 MiB huge page.
Extra: Copy granularity equals the mapping's page size, so a one-byte write costs a huge page.

---

Q: [Ch4 / fork and COW] Right after `fork`, the parent and child only read their data. How much extra physical memory does the child use, and why?
A: Almost none beyond its own page tables. Reads work through the shared frames and nothing needs copying.
Extra: Copy cost appears only on write.

---

Q: [Ch4 / fork and COW] Why can a COW write make system memory use grow while the writing process's RSS stays flat?
A: RSS already counted the shared pages as resident. The write swaps a shared frame for a private copy, so the page count stays the same while total physical frames go up.
Extra: `smaps_rollup` shows it as Shared shrinking and Private growing.

---

Q: [Ch4 / Reclaim] To price evicting a page, what question comes first and why?
A: Is there a file behind the page? That decides whether the page can be dropped or written back to its file, or must go to swap.
Extra: Next: is a file page dirty, or does an anonymous page have a valid swap copy or free swap space? Then: will it be touched again?

---

Q: [Ch4 / Reclaim] Why does evicting a clean file page cost no write?
A: The file already holds identical contents, so the frame can be dropped and re-read later if needed.
Extra: A dirty file page must be written back first. An anonymous page has no file, so it goes to swap.

---

Q: [Ch4 / Reclaim] A `MAP_PRIVATE` file page was written and is now chosen for eviction. Where does it go, and why not back to its file?
A: It goes to swap. A private write must not change the file, so the page is now anonymous.
Extra: Only `MAP_SHARED` dirty pages are written back to the file.

---

Q: [Ch4 / Reclaim] A machine has no swap and is under memory pressure. Does reclaim still cause storage traffic?
A: Yes. Clean file pages (including code) are dropped and later re-read, and dirty file pages are written back. Only anonymous pages are pinned.
Extra: "No swap" does not mean "no reclaim I/O".

---

Q: [Ch4 / Reclaim] Why is raw fault count a poor proxy for the I/O cost of replacement?
A: Faults differ in cost. A minor fault needs no storage read, while a major fault needs a read, and evicting a dirty page also costs a write.
Extra: Price each fault by whether it reads and whether its victim must be written.

---

Q: [Ch4 / Reclaim] On a page hit, does FIFO reorder its queue? Explain.
A: No. FIFO orders by load time, so a hit changes nothing.
Extra: Reordering on a hit turns FIFO into something LRU-like.

---

Q: [Ch4 / Reclaim] In clock replacement, the hand reaches a page with R = 1. What happens?
A: The kernel clears R and moves the hand on. The page is evicted only if the hand finds it with R = 0 on a later pass.
Extra: R = 1 means the page was touched since the hand last passed, so it gets a second chance.

---

Q: [Ch4 / Reclaim] Compare what LRU and FIFO guarantee when you add a frame.
A: LRU never gets more faults with more frames. FIFO and clock carry no such guarantee, and FIFO can show Belady's anomaly.
Extra: LRU's resident set with n frames is a subset of its set with n+1 frames. FIFO's isn't.

---

Q: [Ch4 / Working Sets & Thrashing] Why does thrashing sustain itself once active demand exceeds available frames?
A: Loading one needed page evicts another needed page. The evicted page faults again, which evicts something else, so the cause keeps feeding itself.
Extra: This is a reinforcing loop. Faults also block tasks, which leaves the CPU idle.

---

Q: [Ch4 / Working Sets & Thrashing] The CPU is mostly idle and a scheduler admits more processes. Why can that make things worse?
A: Each new process adds to the active demand for frames, which causes more evictions and refaults and keeps the CPU even more idle.
Extra: The idle CPU came from tasks blocked on faults, not from a lack of work.

---

Q: [Ch4 / Working Sets & Thrashing] Why is the working set defined as distinct pages in a recent window rather than the count of accesses?
A: Frames are needed per distinct page. A page touched a million times needs one frame, and one touched once needs one frame too.
Extra: Thrashing happens when the sum of working sets exceeds available frames.

---

Q: [Ch4 / Working Sets & Thrashing] Swap is 90% full. Is the system thrashing? What evidence settles it?
A: Not necessarily. Occupied swap only means cold pages were evicted. Thrashing shows up as ongoing reloads of active pages that stall work.
Extra: Look for sustained refaults plus stall time, not swap occupancy.

---

Q: [Ch4 / Working Sets & Thrashing] Active demand is 6 GiB on a 4 GiB machine and the system is thrashing. Which change breaks the loop, and which doesn't?
A: Reduce demand (suspend or kill tasks, shrink working sets) or add frames. Admitting more work does not help.
Extra: Both repairs close the gap between demand and frames.

---

Q: [Ch4 / Diagnosis] You have one `MemAvailable` reading and one `/proc/vmstat` snapshot. Why can't you say whether the machine is thrashing now?
A: A snapshot gives a level or a cumulative count, never a rate. You need two readings over an interval to see how fast events are happening.
Extra: Pair the rate with PSI to see whether that rate costs stall time.

---

Q: [Ch4 / Diagnosis] What does PSI `some` vs `full` tell you?
A: `some` is time when at least one task was stalled on memory. `full` is time when all non-idle tasks were stalled at once.
Extra: A high `full` means the system is losing most of its useful work.

---

Q: [Ch4 / Diagnosis] A host shows heavy swap traffic but PSI is low. Is it thrashing?
A: Probably not. The kernel may be pushing cold pages out without stalling anything.
Extra: Thrashing needs both reloads of needed pages and lost time.

---

Q: [Ch4 / Diagnosis] A host has zero swap traffic and high memory PSI. Is thrashing ruled out?
A: No. Needed file pages, such as code and cache, can be dropped and re-read with no swap involved.
Extra: Swap traffic is one view of reclaim, not all of it.

---

Q: [Ch4 / Diagnosis] A leaking process calls `malloc` repeatedly but never touches the memory. What grows, and what doesn't?
A: Virtual size grows, but RSS and swap stay flat, because no pages were touched and no frames were assigned.
Extra: Anonymous growth, swap filling, and OOM kills need the allocations to be touched.

---

Q: [Ch4 / Diagnosis] Process A triggers an OOM kill. Is A the cause, and is A the victim?
A: Neither is guaranteed. A only made the allocation that failed. The killer picks a victim from what is being held.
Extra: Read the OOM report for who requested, who held what, and who was killed.

---

Q: [Ch4 / Diagnosis] Which evidence tells you that forked children are copying shared pages, and what do you expect to see?
A: `smaps_rollup`: Shared falls and Private (dirty) rises in the writer as COW faults accumulate.
Extra: RSS alone won't show it, because COW swaps a shared page for a private one without changing the count.
