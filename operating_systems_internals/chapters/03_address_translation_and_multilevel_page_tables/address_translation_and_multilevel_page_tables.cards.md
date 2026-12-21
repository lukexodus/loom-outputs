---
deck: Learning::operating_systems_internals
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Virtual Address Spaces] Processes A and B both print the pointer `0x5000`. Why doesn't this show that they share data?
A: A virtual address is interpreted through a process's own translation map, so the two maps can lead to different bytes.
Extra: Sharing depends on where the mappings lead, not on whether the pointer values match.

---

Q: [Ch3 / Virtual Address Spaces] For the same pointer value, how do two threads of one process differ from two separate processes?
A: The threads use one shared map, so the pointer reaches the same byte. Separate processes have separate maps, so it may not.
Extra: Separate processes can still reach the same byte through deliberately shared memory.

---

Q: [Ch3 / Isolation] Why does isolation need both kernel control of the maps and hardware enforcement?
A: Kernel control stops a process from granting itself access, and hardware enforcement applies the map to its ordinary memory accesses.
Extra: If user code could rewrite its own map, hardware would faithfully enforce whatever access it had granted itself.

---

Q: [Ch3 / Paging by Hand] Pages are 256 bytes and `table[0x3A] = 0x05`. What is the physical address for virtual address `0x3A7F`?
A: `0x057F`
Extra: 256 = 2^8, so the low 8 bits (`0x7F`) are carried over and only `0x3A` is translated.

---

Q: [Ch3 / Paging by Hand] With 4 KiB pages and `table[0x2] = 0x4`, where does virtual address `0x2007` map?
A: `0x4007`
Extra: The offset is all 12 bits (`0x007`), so dropping its zeros would give the wrong address.

---

Q: [Ch3 / Page Boundaries] With 4 KiB pages, why may a 4-byte read at `0x1FFE` need two translations?
A: Its first two bytes are in virtual page 1 and its last two are in virtual page 2.
Extra: Adjacent virtual pages need not map to adjacent frames, so each page is looked up separately.

---

Q: [Ch3 / Permissions] How do the PTE's `W` and `D` bits differ?
A: `W` controls whether writing is permitted. `D` records that the page has been written.
Extra: `D = 0` does not forbid a write, just as `A = 0` does not forbid access.

---

Q: [Ch3 / Page Faults] Why doesn't a not-present page fault necessarily mean the program made an illegal access?
A: The kernel's region record may allow the access, in which case it repairs the mapping and reruns the same instruction.
Extra: The hardware check reports that translation failed, while the kernel decides whether the access is legitimate.

---

Q: [Ch3 / Fault Decoding] A Linux x86 segfault line says `error 7`. What kind of access was refused?
A: A user-mode write to a present page.
Extra: Hex `7 = 1 (present) + 2 (write) + 4 (user)`, so look for a permission violation such as writing to a read-only page.

---

Q: [Ch3 / Fault Decoding] On Linux x86, what does the difference between `error 14` and `error 15` tell you?
A: Both are user instruction fetches. With `14` the page was not present, and with `15` it was present but the fetch was refused.
Extra: The code is hexadecimal (`0x10` fetch, `0x4` user, `0x1` present), and `15` typically points to an NX page.

---

Q: [Ch3 / Multi-Level Walk] In a two-level 10/10/12 layout, how does `0x00403004` split into top index, second index and offset?
A: Top index `1`, second index `3`, offset `0x004`.
Extra: Split all the bits first, then use one index per level and carry the offset unchanged.

---

Q: [Ch3 / Table Geometry] Why does x86-64 with 4 KiB pages use 9 index bits per level?
A: Each table fills one 4 KiB page with 8-byte entries, giving 512 = 2^9 entries.
Extra: Entries per table are page size ÷ entry size, so a different geometry gives a different index width.

---

<!-- Review: the unit anchor says a level-k table covers 512× what one entry one level below covers. It is 512× one of its own entries, or 512² × an entry one level below. The card below uses the corrected relation. -->

Q: [Ch3 / Coverage] In x86-64 with 4 KiB pages, why does one entry in the table just above the leaf level cover 2 MiB?
A: It points to one leaf table, whose 512 entries each cover 4 KiB.
Extra: A whole table at that higher level has 512 such entries and so covers 1 GiB.

---

Q: [Ch3 / Memory Cost] In 4-level x86-64 paging, two mapped 4 KiB pages have different root indices. How much memory do their page tables use?
A: 28 KiB: one shared root plus three lower tables for each page, for 7 tables.
Extra: If both pages shared one leaf table, the total would be only 4 tables, or 16 KiB.

---

Q: [Ch3 / Flat vs Multi-Level] When can a multi-level page table use more memory than a flat one?
A: When the whole address space is mapped.
Extra: Every leaf table is then needed, and the upper-level tables are extra overhead; the savings come from omitting unused subtrees.

---

Q: [Ch3 / Walk Failure] In a two-level walk with no TLB hit, how does a not-present top-level entry differ from a not-present leaf entry in reads before the fault?
A: The top-level failure faults after 1 table read, and the leaf failure after 2.
Extra: A not-present upper entry gives the walk no next table to follow.

---

Q: [Ch3 / TLB Cost] In a two-level system, why does one data access take 1 memory read on a TLB hit but 3 on a miss?
A: A miss reads two page-table entries before reading the data, while a hit already has the translation.
Extra: This simplified count ignores data caches and any caching of page-table entries.

---

Q: [Ch3 / TLB Miss vs Page Fault] What separates a TLB miss from a page fault?
A: A miss means the translation is not cached, so hardware walks the table. A fault means the translation or permission check failed and the kernel must handle it.
Extra: A miss whose walk succeeds with permitted access never becomes a fault.

---

Q: [Ch3 / TLB Locality] A loop cycles through one element in each of 1,000 pages, using a 64-entry TLB with LRU replacement. Why does every access miss?
A: Each page's entry is evicted before the loop returns to that page.
Extra: This is the column-walk trap: the pages reused in one cycle far exceed TLB capacity.

---

Q: [Ch3 / TLB Shootdown] After revoking write permission in a page table, why must the kernel also act on other CPUs?
A: Their TLBs may hold the old writable entry, so the kernel must invalidate it there and wait for acknowledgements.
Extra: Each TLB holds a private copy that does not update just because the page-table entry changed.

---

Q: [Ch3 / TLB Tags] What problem do address-space tags solve, and what problem remains?
A: They avoid a flush on every process switch, but mapping changes still require invalidation.
Extra: A tag says which address space an entry belongs to, not whether the entry is still current.
