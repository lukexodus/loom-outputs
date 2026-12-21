---
deck: Learning::operating_systems_internals
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Block Devices and Write Ordering] A device reports a write as complete. Why can that write still be lost in a power cut?
A: The data may sit only in the device's volatile write cache, which loses its contents without power.
Extra: "Done" means the device accepted the write, not that it reached stable media.

---

Q: [Ch08 / Block Devices and Write Ordering] You issue write A, then write B. Why might B be persisted without A?
A: The device chooses when to save cached writes, so issue order need not equal persistence order.
Extra: "Issued first" never implies "saved first."

---

Q: [Ch08 / Block Devices and Write Ordering] What does a flush make safe?
A: Writes that had already completed before the flush.
Extra: A write must be waited on until it completes before a flush can cover it.

---

Q: [Ch08 / Block Devices and Write Ordering] Block B must never persist unless block A did. What sequence of steps guarantees this?
A: Write A, wait for completion, flush, wait for the flush to finish, then issue B.
Extra: A is already safe before B exists as a request, so no allowed outcome contains B without A.

---

Q: [Ch08 / Block Devices and Write Ordering] Why does "write A, write B, then one flush" fail to order A before B?
A: Until that flush finishes, the device may persist B without A, and a power cut in that window keeps B alone.
Extra: Ordering comes only from a flush that completes *between* the two writes.

---

Q: [Ch08 / Block Devices and Write Ordering] After a power cut, which writes can be on the media?
A: Every write a flush had made safe, plus any subset of the rest.
Extra: "Any subset" includes later writes surviving while earlier ones vanish.

---

Q: [Ch08 / Block Devices and Write Ordering] How do you test whether a write-ordering design survives power loss?
A: Cut the power between every pair of steps and check whether any allowed result breaks the requirement.
Extra: Check every allowed subset, not just the in-order outcome.

---

Q: [Ch08 / Block Devices and Write Ordering] A trace shows writes A and B completing in that order. Can you conclude A persisted before B?
A: No. Completion order is not persistence order.
Extra: The device decides when to save cached data, and only a flush between the writes would order them.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] Which structure holds a file's name, and which holds its size and block pointers?
A: The directory entry holds name → inode number. The inode holds type, size, link count and block pointers, and no name.
Extra: Names and file metadata live in different structures.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] Why does keeping names out of inodes matter?
A: One file can have several names, and renaming does not move the data.
Extra: Several directory entries can point at the same inode number.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] In what order are structures read to get from the path `/a/b` to the data block of file `b`?
A: Root inode → root's directory block (finds `a`) → `a`'s inode → `a`'s directory block (finds `b`) → `b`'s inode → data block.
Extra: The superblock identifies the root, so the chain has a starting point.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] Why keep bitmaps with one bit per inode or block?
A: Free space can be found without searching every inode's pointers.
Extra: A bit says used or free, so the question is answered from the bitmap alone.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] What does an indirect block buy, and what does it cost?
A: It allows larger files without enlarging every inode, at the cost of an extra read.
Extra: Small files avoid the extra read.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] With 4096-byte blocks, how do you locate byte offset 10000 of a file?
A: 10000 ÷ 4096 gives quotient 2 and remainder 1808. Quotient 2 picks the pointer, and byte 1808 within that block is the one you want.
Extra: The quotient selects the block pointer and the remainder selects the byte inside it.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] How do you find the block that holds a given inode?
A: Divide the inode number by the number of inodes per block.
Extra: It's the same divide-to-locate pattern as file offsets, with inodes per block in place of block size.

---

Q: [Ch08 / Inodes, Bitmaps, and Directories] Which parts of this inode-and-bitmap design are simplified, rather than universal?
A: It is a simplified Unix-style design. ext4 adds block groups and extents, and not every filesystem has inodes in this form.
Extra: Treat these structures as a teaching model, not a description of all filesystems.

---

Q: [Ch08 / What One File Operation Writes] `write()` returns success. Where is the data at that moment?
A: It has been accepted into kernel memory, not necessarily written to disk.
Extra: A dirty block may be written at any time after it changes, but return does not wait for that.

---

Q: [Ch08 / What One File Operation Writes] A program writes a file, reads it back, and sees the new contents. Why is that not proof the data is saved?
A: Reads can be served from the page cache.
Extra: Read-back cannot distinguish cached data from persisted data.

---

Q: [Ch08 / What One File Operation Writes] A file grows by an append. Besides the data block, which structure is always updated?
A: The file's inode, because its size changes.
Extra: The bitmap is a separate question: see the next card.

---

Q: [Ch08 / What One File Operation Writes] When does an append also change a bitmap?
A: Only when it allocates a new block.
Extra: Bitmaps track used and free blocks, so the trigger is a change in block usage.

---

Q: [Ch08 / What One File Operation Writes] A name appears in, or vanishes from, a directory. Which two blocks should you check?
A: The directory block holding the entry, and the directory's inode.
Extra: Directory blocks are metadata, not file data, but they are still blocks that get written.

---

Q: [Ch08 / What One File Operation Writes] Why count distinct blocks, not individual changes, when sizing a file operation?
A: Each changed block is one unit to write, so many edits inside one block still count once.
Extra: This matches the later trace behavior that only the latest contents of a block are sent.

---

Q: [Ch08 / What One File Operation Writes] What must happen for data to count as durable?
A: It must leave the page cache and also leave the device's volatile cache.
Extra: Skipping either step leaves a window where power loss can erase it.

---

Q: [Ch08 / What One File Operation Writes] Why does `O_DIRECT` not guarantee a write is durable?
A: Metadata updates and the device's volatile cache remain in play.
Extra: Bypassing the page cache addresses only one of the conditions for durability.

---

Q: [Ch08 / What One File Operation Writes] An append updates a data block, an inode and sometimes a bitmap. Why can a power cut leave only some of these on media?
A: They are separate dirty blocks, each writable at any time, so unless flushes enforce an order, a cut can keep any subset of them.
Extra: One call does not mean one block, so a multi-block file operation has no all-or-nothing guarantee by itself.

---

Q: [Ch08 / Tracing I/O from System Call to Device] What does a system-call trace show, and what does a block trace show?
A: The system-call trace shows what the program asked for (file, offset, byte count, result). The block trace shows what was transferred (event types, start sector and count).
Extra: The same operation can look very different in the two traces.

---

Q: [Ch08 / Tracing I/O from System Call to Device] Why does a `write()` appear in the system-call trace at a different time than its block I/O?
A: `write()` only dirties a page and returns. The blocks go out later at writeback, as `Q` → `D` → `C`.
Extra: Return time and device time are separated by the page-cache delay.

---

Q: [Ch08 / Tracing I/O from System Call to Device] A filesystem with 4 KiB blocks writes disk block 100. What start sector appears in the block trace?
A: Sector 800, plus any partition start offset.
Extra: The factor of 8 holds for 4 KiB blocks, and the partition start is added on top.

---

Q: [Ch08 / Tracing I/O from System Call to Device] Why might several writes show up in the block trace as a single request?
A: Writes to neighboring sectors can be merged.
Extra: So the number of calls need not equal the number of requests.

---

Q: [Ch08 / Tracing I/O from System Call to Device] Why might one `write()` produce several block requests?
A: Its blocks may be scattered, or the transfer may hit a size limit.
Extra: This is the opposite of merging, and both break a 1:1 call-to-request match.

---

Q: [Ch08 / Tracing I/O from System Call to Device] A program rewrites the same block three times before writeback. What reaches the device?
A: Only the latest contents.
Extra: The earlier versions never appear in the block trace.

---

Q: [Ch08 / Tracing I/O from System Call to Device] How should you match system calls to block-trace entries, and why not by counting calls?
A: Match by sectors and time order. Merging, splitting and rewrite-collapsing break any one-to-one count.
Extra: Sector numbers and ordering survive these transformations, while call counts do not.

---

Q: [Ch08 / Tracing I/O from System Call to Device] Does the "dirty page → later writeback" timeline apply to `O_DIRECT` writes?
A: No. It applies to normal page-cache writes only.
Extra: Don't read `O_DIRECT` traces with the delayed-writeback expectation.

---

Q: [Ch08 / Tracing I/O from System Call to Device] A block trace shows `C` (completion) for a write. Does that prove the data survives a power loss?
A: No. Completion is not proof of survival, because the data may still be in the device's volatile cache.
Extra: Only a flush after completion makes it safe.
