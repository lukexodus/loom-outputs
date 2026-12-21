## What One File Operation Writes

### Advance Organizer

**Goal.** Given a file operation, you will list every disk block it changes, label each one, and say when it may be written to the device.

**Prerequisite refreshers**

- **Reclaim and page replacement:** when memory runs short, the kernel takes frames back, and a modified ("dirty") page must be written out before its frame can be reused.
- **Inodes, bitmaps and directories:** an inode describes one file and points to its data blocks, bitmaps record which inodes and blocks are in use, and a directory's blocks map names to inode numbers.
- **Write ordering:** a device may hold a write in its volatile cache, which loses its contents on power failure, until it saves the block on its own or is told to flush.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Multi-block update** | One operation that changes several separate blocks |
| **Data vs. metadata** | *Data* is the bytes inside your file. *Metadata* is what the filesystem keeps to find and describe those bytes: inodes, bitmaps, directory blocks |
| **Delayed writeback** | The kernel changes a copy in memory now and writes it to the device later |

One more word: a change is **durable** when it will still be there after a power cut.

**When to use this procedure:** whenever you must explain what a `create` or an append has really done, and what has only happened in memory.

### Entry Prediction

> [!question] Predict before reading on  
> A program creates `notes/log.txt`, calls `write()` with 5000 bytes, gets back `5000`, and closes the file. Blocks are 4096 bytes. Three seconds later the power fails.
>
> 1. How many blocks did the program change: two, four, or more?
> 2. Are the 5000 bytes guaranteed to be on the device?

> [!check]- Answer & Why
>
> 1. **More than four.** In the layout used below it is seven. The bytes need two blocks, and the filesystem must also record the name, the inode, and which inode and blocks are now in use.
> 2. **No.** A successful `write()` means the kernel accepted the bytes into memory. It does not mean they reached the device.
>
> A natural first guess is "one file, so one or two writes, done when the call returns." Both parts of that guess fail.

### Conceptual Why + Worked Example

#### Why one operation touches many blocks

Each fact about a file is stored in a particular place. When a fact changes, the block holding it must change.

| Fact that changed | Block that stores it | Kind |
| --- | --- | --- |
| This inode number is now taken | Inode bitmap | Metadata |
| What this file is (size, block pointers, modification time) | The inode table block holding its inode | Metadata |
| This name refers to that inode | The directory's data block | Metadata |
| The directory was modified | The inode table block holding the directory's inode | Metadata |
| This data block is now taken | Data bitmap | Metadata |
| The file's contents | The file's data block | **Data** |

A directory block sits in the data region of the disk, but it counts as **metadata** because the filesystem uses it to find files.

#### The five-step procedure

1. **State what changed** in plain words ("a name exists", "the file is longer").
2. **Map each fact to its block** using the table above.
3. **Label** each block data or metadata.
4. **Merge duplicates.** Two changes inside one block make one dirty block.
5. **Say when** each block may be written.

#### The model disk

This is a deliberately simple filesystem. It keeps no extra crash-protection records and no free-space counters.

| Block number | Contents |
| --- | --- |
| 0 | Superblock |
| 1 | Inode bitmap |
| 2 | Data bitmap |
| 3 to 6 | Inode table (16 inodes of 256 bytes per block) |
| 7 to 63 | Data region |

Inodes are numbered from 0, so inode $i$ lives in block $3 + \lfloor i/16 \rfloor$. The symbols $\lfloor\ \rfloor$ mean "drop the remainder."

The directory `notes` is inode 2, and its entries are in block 10, which has spare room.

#### The program

Error checks are omitted to keep the three calls visible.

```c
int fd = open("notes/log.txt", O_WRONLY | O_CREAT | O_EXCL, 0644);
ssize_t n = write(fd, buf, 5000);   /* returns 5000 */
close(fd);
```

#### Part 1: create

The filesystem picks free inode 20, which lives in block $3 + \lfloor 20/16 \rfloor = 4$.

| Change | Block | Why |
| --- | --- | --- |
| Mark inode 20 used | 1 | Stops another file from taking it |
| Fill in inode 20 (size 0) | 4 | Describes the new file |
| Add entry `log.txt → 20` | 10 | Makes the name findable |
| Update the modification time of `notes` | 3 | Inode 2 lives in block $3 + \lfloor 2/16 \rfloor = 3$ |

The create dirties **blocks 1, 3, 4 and 10**. The data bitmap is untouched because an empty file owns no data block.

#### Part 2: append 5000 bytes

Since $5000 = 1 \times 4096 + 904$, the file needs two blocks. The filesystem picks blocks 11 and 12.

| Change | Block | Why |
| --- | --- | --- |
| Mark blocks 11 and 12 used | 2 | Both bits are in the one data bitmap block |
| Store bytes 0 to 4095 | 11 | File contents (data) |
| Store bytes 4096 to 4999 | 12 | File contents (data) |
| Set size 5000, pointers 11 and 12, new modification time | 4 | Without these the bytes cannot be found |

Block 4 is **already dirty** from the create. It now carries both sets of changes.

```mermaid
flowchart LR
  C["create notes/log.txt"] --> B1["1: inode bitmap"]
  C --> B3["3: inode of notes"]
  C --> B10["10: entries of notes"]
  C --> B4["4: inode of log.txt"]
  A["append 5000 bytes"] --> B4
  A --> B2["2: data bitmap"]
  A --> B11["11: data, first 4096 bytes"]
  A --> B12["12: data, last 904 bytes"]
```

**Result:** seven distinct blocks. Blocks 11 and 12 are data. Blocks 1, 2, 3, 4 and 10 are metadata.

#### Step 5: when are they written?

The **page cache** is memory holding copies of disk blocks. In Linux it holds metadata blocks as well as file data. The kernel changes the cached copy, marks it dirty, and returns. Background kernel threads do the **writeback** later.

```mermaid
stateDiagram-v2
  state "Dirty in page cache" as D
  state "Sent, in device volatile cache" as V
  state "Durable on the device" as S
  [*] --> D: kernel changes the cached block
  D --> D: changed again, still one pending write
  D --> V: writeback
  V --> S: flush, or device saves it itself
```

What can start writeback of a dirty block:

| Trigger | Typical Linux default |
| --- | --- |
| The block has been dirty too long | About 30 s old, checked every 5 s |
| Too much memory is dirty | Background writeback starts around 10% of available memory |
| Reclaim wants the frame | Whenever memory runs short |

These settings are tunable. So a dirty block **may** be written at any moment after it changes. The timers describe usual behaviour and are no promise of durability. In this model, the seven blocks also have no guaranteed order: the inode may reach the device before the data it points to.

**Why delay at all?** Writing once can absorb many changes. If writeback runs after both calls, the seven blocks cost seven writes. If it runs between the create and the append, block 4 is written twice, for eight writes in total.

#### Misconception: "`write()` succeeded, so my data is saved"

| Time | Event | What it proves about the device |
| --- | --- | --- |
| 0.000 s | `open` creates the file | Nothing |
| 0.001 s | `write` returns 5000 | Nothing: blocks are dirty in memory |
| 0.002 s | `close` returns | Nothing: on a typical local Linux filesystem, `close` does not force writeback |
| 0.003 s | `cat` shows all 5000 bytes | Nothing: the read is served from the page cache |
| 3 s | Power fails | None of the seven changes is guaranteed to survive |

Reading your data back shows that the **kernel** has it. Durability needs each required block to leave the page cache *and* leave the device's volatile cache. A program that needs this must ask for it explicitly, which later units cover.

### Faded Example

Start again from the original disk. The program creates `notes/todo.txt`, which gets inode 9. It then appends 1000 bytes (data block 13), and later appends 2000 more.

> [!question] Fill in (a) to (f)
>
| Call | Blocks dirtied |
| --- | --- |
| create | 1 (inode bitmap), block **(a)** (inode 9), 10 (new entry), 3 (inode of `notes`). Distinct blocks: **(b)** |
| append 1000 bytes | block **(c)** (bitmap), 13 (data), 3 (inode 9) |
| append 2000 bytes | **(d)** |
>
> **(e)** How many distinct blocks do all three calls dirty?  
> **(f)** If writeback cleans every dirty block once after the second call and once after the third, how many block writes occur?

> [!check]- Answer & Why
>
> - **(a) 3.** $3 + \lfloor 9/16 \rfloor = 3$.
> - **(b) Three** (1, 3, 10). There are four changes, but inodes 2 and 9 share block 3.
> - **(c) 2**, the data bitmap.
> - **(d) Blocks 13 and 3 only.** The new size is $1000 + 2000 = 3000 \le 4096$, so the bytes fit in block 13. No block is allocated and the bitmap does not change. Size and modification time still change in inode 9.
> - **(e) Five:** 1, 2, 3, 10, 13.
> - **(f) Seven.** The first writeback writes five blocks. The third call dirties 13 and 3 again, adding two writes.

### Boundary Conditions & Failure Modes

**Direct I/O.** Opening with the `O_DIRECT` flag moves file data between your buffer and the device without keeping it in the page cache. It usually requires an aligned buffer, offset and length. It does **not** remove the metadata updates, which can still be delayed. It also does not empty the device's volatile cache. Durability steps are still needed.

The simple block count also changes in these cases:

| Situation | What changes |
| --- | --- |
| Overwriting existing bytes in place | Data block and inode (modification time). No bitmap change |
| The directory block is full | Also the data bitmap and a new directory block; the directory inode gains a pointer and grows |
| The file outgrows the pointers held in the inode | Also an *indirect block*, a metadata block full of further pointers |
| Delayed allocation (ext4 default) | The data block number is chosen at writeback, so the bitmap and pointer change then, not during `write()` |
| Real filesystems | They may also update free-space counters and keep extra crash-protection records, with a different writeback schedule |

**Where delayed writeback surprises programs**

- If too much memory is dirty, `write()` itself can be made to wait. A slow `write()` still does not promise durability.
- If writeback later fails, the `write()` that already returned success cannot report it.

### Exit Check (Unassisted Problem & Transfer)

Use the model disk. Work without looking back if you can.

> [!question] Problem: a different append  
> A file with inode 37 is 8000 bytes long. Its last data block is block 21, and block 22 is free. A program appends 500 bytes. List every dirtied block, label each, and give the new size.

> [!check]- Answer & Why
>
> - The inode is in block $3 + \lfloor 37/16 \rfloor = 5$.
> - $8000 = 4096 + 3904$, so block 21 has $4096 - 3904 = 192$ free bytes.
> - 192 bytes go into block 21 and $500 - 192 = 308$ go into block 22.
>
| Block | Kind | Reason |
| --- | --- | --- |
| 21 | Data | Tail of the existing block filled |
| 22 | Data | Holds the remaining 308 bytes |
| 2 | Metadata | Block 22 marked used |
| 5 | Metadata | Size 8500, new pointer, modification time |
>
> The directory is unchanged because no name changed. Each of the four blocks may be written any time after it is dirtied, and `write()` returning guarantees none of them.

> [!question] Transfer 1: delete a file  
> Take `notes/log.txt` from the worked example (inode 20, data blocks 11 and 12), already durable. No process has it open. The program removes it, and the model filesystem clears the inode. Which blocks become dirty? Are blocks 11 and 12 rewritten?

> [!check]- Answer & Why
>
| Block | Change |
| --- | --- |
| 10 | Entry `log.txt` removed |
| 3 | Modification time of `notes` |
| 4 | Inode 20 cleared |
| 1 | Inode 20 marked free |
| 2 | Blocks 11 and 12 marked free |
>
> All five are metadata. Blocks 11 and 12 are **not** rewritten: freeing a block changes its bitmap bit, not its contents. The removal is also delayed, so its success does not mean it is durable.

> [!question] Transfer 2: judge a claim  
> A colleague says: "I switched to `O_DIRECT`. When `write()` returns for my append, the record is safe from power loss." Name two separate gaps in this claim.

> [!check]- Answer & Why
>
> 1. **Device cache.** The data skipped the page cache but may still sit in the device's volatile cache.
> 2. **Metadata.** The new size, block pointer and bitmap bit may still be dirty in memory. Without them, the filesystem may have no way to find the appended bytes even if they were saved.
>
> Direct I/O changes the **route** the data takes. It does not make the whole multi-block update durable.

### Retention Anchors

**Decision triggers**

- "The call returned" → ask which blocks are still only in memory.
- "The file grew" → check the data block, the inode, and whether a new block was allocated.
- "A name appeared or vanished" → check the directory block and the directory's inode.

**Invariants**

- One file operation can be a multi-block update.
- Count **distinct blocks**, not individual changes.
- A dirty block may be written at any time after it changes.
- Durable means out of the page cache **and** out of the device's volatile cache.

**Error traps**

| Trap | Correction |
| --- | --- |
| "`write()` succeeded, so it is on disk" | It was accepted into kernel memory |
| "I read it back, so it is saved" | Reads can come from the page cache |
| "Directory blocks are data" | They are metadata |
| "Every append changes the bitmap" | Only when a new block is allocated |
| "Direct I/O means durable" | Metadata and the device cache remain |
