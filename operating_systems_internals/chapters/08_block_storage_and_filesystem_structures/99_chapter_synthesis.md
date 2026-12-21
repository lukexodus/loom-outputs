## Chapter 8 Synthesis: Block Storage and Filesystem Structures

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Program makes a system call: file, offset, byte count"] --> B["Filesystem resolves the path: root inode, directory blocks, file inode"]
    S["Superblock: describes the layout, identifies the root"] --> B
    B --> C["Inode pointers map the file offset to a disk block"]
    C --> D["Operation changes blocks: data, inode, bitmap, directory"]
    D --> E["Page cache holds dirty blocks: call can return here"]
    E -->|"later writeback"| F["Block requests: Q, possible merge, D"]
    F -->|"disk block x 8, plus partition start"| G["Device volatile write cache"]
    G --> H["C: completed, but not necessarily safe"]
    H -->|"flush sent after completion"| I["Stable media"]
    E -->|"power cut"| X["Unwritten changes are lost"]
    H -->|"power cut"| Y["All flushed writes, plus any subset of the rest"]
    Y --> Z["Structures may disagree unless ordered: wait, flush, wait, next write"]
```

**The chapter in one sentence:** one file operation changes several blocks, those blocks leave memory later and in no promised order, and only waiting plus flushing controls what survives a power cut.

### Side-by-Side Discrimination Table

| Confusable pair | A is about… | B is about… | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Sector vs **B:** Block | The device's read/write unit; use it when reading a block trace | A group of consecutive sectors; use it when reading inode pointers | You look at the wrong disk address (off by a factor of 8 with 4 KiB blocks and 512-byte sectors) |
| **A:** Inode vs **B:** Directory entry | A file's type, size, link count and block pointers | A name and the inode number it refers to | You expect renaming to move data, or look for the name inside the inode |
| **A:** Inode bitmap vs **B:** Block bitmap | Whether an inode is used; changes when an inode is allocated or freed | Whether a block is used; changes when a block is allocated or freed | You miscount the blocks an operation writes |
| **A:** Data block vs **B:** Metadata block | The file's contents | Inodes, bitmaps, directory blocks and other bookkeeping | You save the contents but lose the way to find them |
| **A:** Page cache vs **B:** Device write cache | Kernel memory; data may not have been sent to the device | Device memory; data was received but may not be saved | You think emptying one has also emptied the other |
| **A:** Completion vs **B:** Flush | One request is finished from the device's point of view | Previously completed writes are made safe | You treat "done" as "survives power loss" |
| **A:** System-call trace vs **B:** Block trace | What the program asked for | What was transferred to or from the device | You expect one `write()` to produce exactly one request |

### Interleaved Practice Set

Try each one before opening the answer. Use 4 KiB blocks and 512-byte sectors throughout.

> [!question] Problem 1: Where did my 100 bytes go?  
> A program overwrites 100 bytes at offset 10,000 of an existing 20,000-byte file, using a normal buffered write. The file's inode has these direct pointers, counting from index 0: `[510, 511, 530, 531, 540]`. The partition starts at sector 2048, and the block trace reports whole-disk sectors.
>
> 1. Which starting sector and sector count should you look for?
> 2. Why doesn't the trace show a 100-byte write?
> 3. Does the block bitmap need to change?

> [!check]- Answer & Why
>
> 1. $10{,}000 = 2 \times 4096 + 1808$. Use pointer index 2, which is disk block 530. The sector is $530 \times 8 + 2048 = 6288$, and the count is **8 sectors**.
> 2. The kernel changes 100 bytes inside a cached 4 KiB block, then writes back the block. If the block was not already cached, you may first see a **read** of those same 8 sectors, so the other bytes can be preserved.
> 3. **No.** The file already owns block 530. The inode may still change, for example to record a new modification time.

> [!question] Problem 2: "But I read it back"  
> A program overwrites one existing block. The device has a volatile write cache.
>
| Time (s) | Event |
| --- | --- |
| 0.000 | `write()` returns 4096 |
| 0.001 | `read()` of the same range returns the new bytes |
| 5.000 | `Q` and `D` for a write at `8000 + 8` |
| 5.010 | `C` for that write |
>
> No flush appears. Can the new data be lost if power fails at 2 s? At 6 s?

> [!check]- Answer & Why  
> **At 2 s: yes, it is lost.** The new bytes exist only in the page cache. The successful read came from that same memory, so it proved nothing about the disk.
>
> **At 6 s: it can still be lost.** `C` says the request completed, but the data may still be in the device's volatile cache. It might survive, but nothing promises it.
>
> To claim the data is safe, you need a flush that starts after the `C` at 5.010 and completes successfully.

> [!question] Problem 3: Count the blocks, then find them  
> A file is 4,000 bytes long and its only data block is disk block 900. A program appends 6,000 bytes. The allocator chooses blocks 901 and 902.
>
> - The file is inode 70. Inodes are numbered from 0, with 32 per block.
> - The inode table starts at block 10.
> - The block bitmap is block 2.
> - There is no partition offset. Assume the simplified filesystem from this chapter, with direct pointers only.
>
> Which distinct blocks become dirty? What write requests might a block trace show?

> [!check]- Answer & Why  
> The new size is 10,000 bytes, so the file needs three data blocks.
>
| Block | Why it changes |
| --- | --- |
| 900 | Its last 96 bytes are filled |
| 901, 902 | They receive the remaining 5,904 bytes |
| 12 | Holds inode 70 ($70 = 2 \times 32 + 6$, so block $10 + 2$, slot 6) |
| 2 | Marks blocks 901 and 902 as used |
>
> That is **5 distinct blocks**. The inode bitmap and directory block do not change, because no file or name was created.
>
> Possible requests, as start sector + count:
>
> - `7200 + 24` for blocks 900–902, if merged
> - `96 + 8` for block 12
> - `16 + 8` for block 2
>
> Merging is possible, not guaranteed. The order of requests is not guaranteed either.

> [!question] Problem 4: One flush to save them all?  
> To create a file, a filesystem must write the inode bitmap, the new inode's block and the directory block. A designer proposes: write all three, wait for all three to complete, then flush.
>
> The requirement is that **after any power cut, a name never points to an inode that isn't ready**. Does the design meet it? If not, fix it.

> [!check]- Answer & Why  
> **No.** Before the flush completes, any subset of the three writes may survive. One allowed result is the directory block alone, which leaves a name pointing to an inode that is not ready.
>
> Fixed order:
>
> 1. Write the inode bitmap and the inode block.
> 2. Wait for both to complete.
> 3. Flush, and wait for the flush.
> 4. Only then change and write the directory block.
> 5. Wait, then flush again if the new name must be durable now.
>
> A cut before step 3 finishes can at worst leave an inode marked used, or filled in, with no name. That wastes space or leaves unused contents, but meets the requirement.
>
> Step 4 says "change **and** write" for a reason: a dirty directory block could be written back at any time after it changes.

### Novel Transfer Challenge

> [!question] The forgetful thermostat  
> A smart thermostat saves its schedule like this, and every call succeeds:
>
> 
>
```text
open("schedule.tmp", O_WRONLY|O_CREAT|O_TRUNC) = 3
write(3, new_schedule, 4096)                   = 4096
close(3)                                       = 0
rename("schedule.tmp", "schedule.conf")        = 0
```
>
> The developer says: "The old file is replaced only after the new one is written, so this is safe." Yet after some power cuts, `schedule.conf` is empty or contains nonsense.
>
> Assume:
>
> - The filesystem is a simplified one that adds no ordering of its own.
> - Both names are in one directory block, and a single block write survives completely or not at all.
> - The old file's inode and blocks are not freed until the directory change is safe.
>
> A new tool for you is `fsync`. It writes out what is needed to retrieve a file or directory, flushes the device, and then returns.
>
> 1. How can each symptom happen?
> 2. Fix the sequence.
> 3. What can `schedule.conf` contain if power fails at each stage of your fix?

> [!check]- Answer & Why  
> **1. The flaw.** The calls happen in order, but the resulting blocks need not reach stable media in that order. `close()` does not make anything durable. The renamed directory entry can survive while parts of the new file do not:
>
| What survived besides the new directory entry | What you may see |
| --- | --- |
| The inode as first created, with size 0 | An empty file |
| The updated inode, but not the data block | Whatever bytes were previously in that block |
| Not even the new inode | An invalid or unrelated inode |
>
> **2. The fix.**
>
> 1. Create and write `schedule.tmp`.
> 2. `fsync` the temporary file, and check that it succeeds.
> 3. `rename` it to `schedule.conf`.
> 4. Open the containing directory and `fsync` it.
>
> Step 2 ensures the new file is ready **before** any name can lead to it. Step 4 makes the name change durable.
>
> **3. Outcomes.**
>
| Power fails… | `schedule.conf` contains |
| --- | --- |
| Before the rename | The complete old schedule |
| After the rename, before the directory `fsync` returns | The complete old **or** complete new schedule |
| After the directory `fsync` returns | The complete new schedule |
>
> A single `fsync` of the directory after the rename is not enough. It does not promise that the new file's data was saved, and it comes too late to stop the directory block being written first.
>
> **The chapter link:** the path leads through a directory entry to an inode and then to data. Before you make a new link in that chain durable, make sure everything it points to is already safe.
