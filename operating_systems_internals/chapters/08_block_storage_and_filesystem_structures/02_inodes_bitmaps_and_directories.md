## Inodes, Bitmaps, and Directories

### Advance Organizer

**Where you are.** The last unit showed you a disk as a long row of numbered blocks. A block can be read or written by its number, and a flush is needed to order writes that may still sit in the device's volatile cache.

**The problem.** The device knows nothing about files or names. A **filesystem** is the set of on-disk structures, plus the kernel code that reads them, that turns "block 15" into "part of `/home/ana/todo.txt`".

**Prerequisite refreshers.**

- *Ordered Trees and Graph Cycles (ch00.it08):* a tree is a directed graph in which each node below the root has one parent, so there is one route to it.
- *Block Devices and Write Ordering (ch08.it01):* storage is read and written in whole blocks, addressed by number.

**Three tools you will gain:**

| Structure | Question it answers |
| --- | --- |
| Superblock and allocation bitmaps | How is this disk laid out, and what is free? |
| Inode and block pointers | Where are this file's contents? |
| Directory entry | Which file does this name refer to? |

> [!question] Entry Prediction  
> A disk can only hand you numbered blocks. You want to read `/home/ana/todo.txt`. Write down two guesses:
>
> 1. Where is the text `todo.txt` stored: in a record describing the file, inside the file's contents, or somewhere else?
> 2. Roughly how many blocks must be read before you see the first byte: 1, 2, or more?

> [!check]- Answer & Why
>
> 1. **Somewhere else:** in the contents of the directory `ana`. This lets the name change, or a second name exist, without touching the file itself.
> 2. **More.** Each part of the path must be looked up in turn, because only the directory above knows which file a name refers to. You will count the reads exactly below.

---

### Concrete-to-Abstract Model

#### A toy disk

The disk has **64 blocks of 4 KiB** (4096 bytes) each.

| Block(s) | Contents |
| --- | --- |
| 0 | Superblock |
| 1 | Inode bitmap |
| 2 | Data bitmap |
| 3–6 | Inode table |
| 7–63 | Data blocks (file and directory contents) |

#### Superblock: the map of the map

The **superblock** is a record at a known location that describes the whole filesystem. Ours holds:

```text
magic number      (a fixed value meaning "this disk uses our format")
block size        4096
total blocks      64
inode size        256 bytes
inode count       64
inode bitmap      block 1
data bitmap       block 2
inode table       starts at block 3
data region       starts at block 7
root inode        2
```

The kernel reads it when it **mounts** the filesystem (attaches it so programs can use it) and keeps a copy in memory. Without it, the other blocks are only unlabeled bytes.

#### Inode: one record per file

An **inode** is a fixed-size record describing one file or directory. Each has an **inode number**, which is its position in the inode table. This is your C `struct` from ch00.it06, stored on disk:

```c
struct inode {              /* 256 bytes on disk; key fields shown */
    uint16_t type;          /* file or directory                   */
    uint16_t links;         /* how many names point here           */
    uint32_t size;          /* length in bytes                     */
    uint32_t direct[4];     /* block numbers of the contents       */
    uint32_t indirect;      /* block holding MORE block numbers    */
};
```

(`uint16_t` and `uint32_t` are unsigned integers of 2 and 4 bytes. A pointer value of 0 means "none" here.)

These **block pointers** are disk block numbers, not memory addresses like the `next` pointer in your linked list. Notice also what is missing: **there is no name field.**

Since $4096 / 256 = 16$ inodes fit in one block, inode $n$ is found by division with remainder:

$$
\text{block} = 3 + \lfloor n/16 \rfloor, \qquad \text{byte offset in block} = (n \bmod 16) \times 256
$$

For inode 19: $19 = 1 \times 16 + 3$, so it is in block 4 at byte 768. The disk delivers all of block 4, and the kernel picks out those 256 bytes.

#### Directory entry: name to number

A **directory** is a file whose contents are a list of **directory entries**. Each entry pairs a name with an inode number.

```c
struct dirent_toy {         /* 32 bytes, so 128 per block        */
    uint32_t inum;          /* inode number; 0 = unused slot     */
    char     name[28];
};
```

Every directory has two special entries: `.` (itself) and `..` (its parent).

#### The disk's actual contents

**Directory blocks**

| Block 7 (root `/`) | Block 8 (`home`) | Block 12 (`ana`) | Block 9 (`srv`) |
| --- | --- | --- | --- |
| `.` → 2 | `.` → 5 | `.` → 11 | `.` → 9 |
| `..` → 2 | `..` → 2 | `..` → 5 | `..` → 2 |
| `home` → 5 | `ana` → 11 | `todo.txt` → 19 | `plan` → 19 |
| `srv` → 9 |  | `log.bin` → 35 |  |

**Inodes in use**

| Inode | Type | Links | Size | direct[0..3] | indirect |
| --- | --- | --- | --- | --- | --- |
| 2 | dir | 4 | 4096 | 7, 0, 0, 0 | 0 |
| 5 | dir | 3 | 4096 | 8, 0, 0, 0 | 0 |
| 9 | dir | 2 | 4096 | 9, 0, 0, 0 | 0 |
| 11 | dir | 2 | 4096 | 12, 0, 0, 0 | 0 |
| 19 | file | 2 | 6000 | 20, 15, 0, 0 | 0 |
| 35 | file | 1 | 60000 | 16, 17, 18, 19 | 21 |

Block 21 is an **indirect block**. It contains no file text, only more block numbers: `22, 23, 24, 30, 31, 32, 33, 34, 35, 36, 37`.

#### The structure

```mermaid
flowchart TD
    SB["Superblock: root inode is 2"] --> DI["Directory inode"]
    DI -->|"block pointer"| DB["Directory block: list of name and inode number"]
    DB -->|"name matches a subdirectory"| DI
    DB -->|"name matches the file"| FI["File inode: type, links, size, pointers"]
    FI -->|"direct pointers"| D["Data blocks"]
    FI -->|"indirect pointer"| IB["Indirect block: more block numbers"]
    IB --> D
```

**The rule that holds at every step of a lookup:** you hold exactly one inode number. You read that inode, follow its pointers to its contents, and if it is a directory, search those contents for the next name to get the next inode number.

> **Names live in directory entries. Everything else about the file is reached through its inode. The inode number links the two.**

#### Bitmaps: what is free?

An **allocation bitmap** stores one bit per item: 1 means in use, 0 means free. One bitmap covers inodes and another covers blocks. In this toy, bit $i$ describes inode $i$ or block $i$, counting from the least significant bit of byte 0.

```c
int in_use(const uint8_t *map, unsigned i) {
    return (map[i / 8] >> (i % 8)) & 1;   /* pick byte, shift, mask */
}
```

The first five bytes of each (all later bytes shown here are zero):

| Bitmap | byte 0 | byte 1 | byte 2 | byte 3 | byte 4 |
| --- | --- | --- | --- | --- | --- |
| Inode | `0x27` | `0x0A` | `0x08` | `0x00` | `0x08` |
| Data | `0xFF` | `0x93` | `0xFF` | `0xC1` | `0x3F` |

Inodes 0 and 1 are reserved, and blocks 0–6 hold the filesystem's own structures, so all of these are permanently marked used.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: read byte 5000 of `/home/ana/todo.txt`

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Consult the superblock copy | root is inode 2 | A path starting with `/` needs a fixed starting point. |
| 2 | Read block 3, take inode 2 | directory, contents in block 7 | The root's inode says where its entries are. |
| 3 | Read block 7, search for `home` | inode 5 | Only the parent directory maps this name to a number. |
| 4 | Read block 3, take inode 5 | directory, block 8 | A number must become an inode before we can see contents. |
| 5 | Read block 8, search for `ana` | inode 11 | Same pattern, one level down. |
| 6 | Read block 3, take inode 11 | directory, block 12 | Same pattern. |
| 7 | Read block 12, search for `todo.txt` | inode 19 | The last name gives the file's number. |
| 8 | Read block 4, take inode 19 | size 6000, direct 20, 15 | $3 + \lfloor 19/16 \rfloor = 4$. |
| 9 | Check $5000 < 6000$ | inside the file | Size, not block count, marks the end. |
| 10 | $5000 = 1 \times 4096 + 904$ | logical block 1, byte 904 | Quotient picks the pointer, remainder picks the byte. |
| 11 | `direct[1]` = 15; read block 15 | **byte 904 of block 15** | The pointer array gives the order of the pieces. |

**Count the cost.** There are 8 block requests: 3, 7, 3, 8, 3, 12, 4, 15. With the page cache keeping blocks in memory, block 3 is fetched from the device once, leaving 6 device reads if nothing was cached beforehand.

Two things to notice:

- The file's second piece (block 15) sits *before* its first piece (block 20) on disk. A file need not be contiguous.
- **Neither bitmap was read.** Following existing pointers does not require knowing what is free.

When a process opens a file, this walk happens then. The resulting file descriptor refers to the file that was found, so later reads do not search for the name again.

#### Faded example 1: read byte 30,000 of `/home/ana/log.bin`

Steps 1–6 are identical and end at block 12. Fill in the rest.

> [!question] Complete the trace  
> 7. Block 12 maps `log.bin` to inode ___.  
> 8. That inode is in block ___ at byte offset ___.  
> 9. $30000 =$ ___ $\times 4096 +$ ___.  
> 10. That logical block is beyond the 4 direct pointers, so use entry number ___ (counting from 0) of the indirect block.  
> 11. The answer is byte ___ of block ___.

> [!check]- Answer & Why  
> 7. Inode **35**.  
> 8. $35 = 2 \times 16 + 3$, so block **5**, offset $3 \times 256 = $ **768**.  
> 9. $30000 = 7 \times 4096 + 1328$.  
> 10. Entry $7 - 4 = $ **3**. The direct pointers already cover logical blocks 0–3, so the indirect list starts at logical block 4.  
> 11. Block 21 lists 22, 23, 24, **30**, …, so byte **1328** of block **30**.
>
> The indirect route costs one extra block read (block 21) before the data.

#### Faded example 2: find free space

> [!question] Use the bitmaps  
> A new file needs one inode and one data block. Using "lowest free number first", which of each would be chosen? Data byte 0 is `0xFF` (blocks 0–7 all used). Start from inode byte 0 = `0x27` and data byte 1 = `0x93`.

> [!check]- Answer & Why
>
> - `0x27` = `0010 0111`. Bits 0, 1, 2 and 5 are set, so the lowest clear bit is 3: **inode 3**.
> - `0x93` = `1001 0011`. Bits 0, 1, 4 and 7 are set, so the lowest clear bit is 2. This byte starts at block 8, giving **block 10**.
>
> The bitmap answers this without examining any inode's pointers. That shortcut is why it exists.

#### Spiral link: page tables (ch03.it04)

|  | Multi-level page table | Inode pointers |
| --- | --- | --- |
| Translates | virtual page number → frame | logical block number → disk block |
| Extra level allocated | only for regions in use | only when the file outgrows direct pointers |
| Shape | same depth for every page | shallow for early blocks, deeper for later ones |
| Walked by | hardware, on many processors | filesystem code in the kernel |

The lopsided shape favors small files, which need no indirect block at all. With 4-byte block numbers, one indirect block holds $4096/4 = 1024$ pointers, so this format can describe files up to $(4 + 1024) \times 4096$ bytes, about 4 MiB. (Our tiny disk would fill up long before that.)

#### Misconception repair 1: "A file's name is stored in its inode"

Look at the directory blocks again. `/home/ana/todo.txt` and `/srv/plan` **both** map to inode 19.

- If the inode stored the name, which of the two would it store?
- Both paths reach the same size, the same pointers and the same bytes. Writing through one is visible through the other.
- Neither is the "real" one and neither is a copy. Each is a **hard link**: a directory entry naming an inode. The `links` field is 2.
- Removing the entry `todo.txt` would leave `plan` working. The inode and its blocks can be freed only when no names remain **and** no process still has the file open.

#### Misconception repair 2: "The bitmap tells you which blocks belong to a file"

Bit 15 of the data bitmap says only that block 15 is **used**. It does not say by whom. Ownership and order come from inode pointers (directly or through an indirect block).

#### Boundaries of this model

- It fits **Unix-style inode filesystems**. FAT, for comparison, has no separate inodes: its directory entry holds the name together with the file's size and starting location.
- **ext4** splits the disk into **block groups**, each region having its own bitmaps and share of the inode table, to keep related data close together.
- ext4 files normally use **extents** ("start at block X, run for N blocks") in place of one pointer per block. This is compact for long contiguous runs.
- Real directory formats use variable-length entries, and large directories can be indexed so that lookup does not scan every name.

---

### Exit Check (Production & Transfer)

Work both on paper before opening the answers.

> [!question] 1. Explain the cause  
> A teammate says: "Renaming a 4 GiB file from `a.iso` to `b.iso` in the same directory must be slow, because the name is part of the file." Explain why this is wrong. State what changes and what stays the same.

> [!check]- Answer & Why  
> The name is stored in a **directory entry**, not in the file's inode or contents. A rename within one directory changes which name is paired with the inode number. The inode number, the block pointers and the 4 GiB of data stay where they are, so no data is copied and the cost does not grow with the file's size.
>
> A complete answer names the location of the name **and** says why the data need not move.

> [!question] 2. New disk, unaided  
> A different toy disk has **1 KiB blocks**, **128-byte inodes**, an inode table starting at **block 5**, **2 direct pointers** plus 1 indirect pointer, 4-byte block numbers, and root inode 2.
>
| Inode | Type | Size | direct | indirect |
| --- | --- | --- | --- | --- |
| 2 | dir | 1024 | 30, 0 | 0 |
| 13 | dir | 1024 | 41, 0 | 0 |
| 17 | file | 800 | 52, 0 | 0 |
| 22 | file | 5000 | 50, 33 | 60 |
>
> - Block 30: `.`→2, `..`→2, `var`→13, `db`→17
> - Block 41: `.`→13, `..`→2, `db`→22, `db.old`→17
> - Block 60: 34, 72, 45
>
> (a) Find the block and byte holding byte 3500 of `/var/db`.  
> (b) List every block read, in order, with no caching and the superblock already in memory.  
> (c) Which two paths name the same file?  
> (d) The data bitmap marks block 72 as used. Does that alone tell you it belongs to `/var/db`?

> [!check]- Answer & Why  
> **Layout first:** $1024/128 = 8$ inodes per block, so inode $n$ is in block $5 + \lfloor n/8 \rfloor$ at offset $(n \bmod 8) \times 128$.
>
> **(a)**
>
> - Inode 2: block 5, offset 256. Its block 30 gives `var` → 13.
> - Inode 13: block 6, offset 640. Its block 41 gives `db` → 22.
> - Inode 22: block 7, offset 768. Size is 5000, so byte 3500 is inside.
> - $3500 = 3 \times 1024 + 428$. Logical block 3 is past the 2 direct pointers: indirect entry $3 - 2 = 1$, which is **72**.
> - Answer: **byte 428 of block 72**.
>
> **(b)** 5, 30, 6, 41, 7, 60, 72: **seven reads**. The sequence alternates inode and contents, plus one indirect block.
>
> **(c)** `/db` and `/var/db.old` both name inode 17. `/var/db` is a **different** file (inode 22), even though it shares the last name `db` with `/db`. A name has meaning only inside its directory.
>
> **(d)** No. The bitmap records used or free only. You need the pointer chain: inode 22 → block 60 → entry 1 → 72.
>
> **If you missed it:** a wrong inode block means you reused 16 per block from the first disk. Landing on block 45 means you skipped subtracting the direct pointers or counted entries from 1.

---

### Retention Anchors

**Core primitives**

- **Superblock:** describes the layout and identifies the root.
- **Bitmaps:** one bit per inode or block, used or free.
- **Inode:** a file's type, size, link count and block pointers. No name.
- **Directory entry:** name → inode number.

**Causal edges**

- Path → root inode → directory block → next inode → … → file inode → data block.
- Names kept apart from inodes → one file can have several names, and renaming does not move data.
- Indirect block → larger files without enlarging every inode, at the cost of an extra read.
- Bitmaps → free space found without searching every inode's pointers.

**Calculations**

- Inode location: divide the inode number by inodes per block.
- File offset: divide by block size; the quotient picks the pointer and the remainder picks the byte.

**Boundaries**

- This is a simplified Unix-style design. ext4 adds block groups and extents.
- Not every filesystem has inodes in this form.

**Next, ch08.it03:** you have *read* these structures. Next you will see what one file operation *writes* into them.
