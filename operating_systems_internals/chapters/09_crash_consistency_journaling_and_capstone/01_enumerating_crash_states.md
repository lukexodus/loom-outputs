## Enumerating Crash States

### Advance Organizer

**Goal:** Given an operation that updates several disk blocks, list every disk state a crash could leave behind and name the damage in each, unaided.

**Prerequisites (refreshers):**

- *Block Devices and Write Ordering (ch08.it01):* a disk's write cache is volatile, so a write the device has acknowledged can still be lost on power failure. Unless you force a flush, the device may make writes durable in a different order than you issued them.
- *What One File Operation Writes (ch08.it03):* appending to a file changes three on-disk things: the **inode** (new size and a pointer to the new block), the **data bitmap** (marks the new block as used), and the **data block** (the new bytes).

**New terms you will learn:**

- **Partial failure:** an operation made of several steps where some steps take effect and others do not.
- **Crash state:** the exact set of writes that reached stable storage when power failed. It is the disk image you find after reboot.
- **On-disk consistency invariant:** a rule about how disk structures must relate to each other (for example, "every block an inode points to is marked used in the bitmap").

**When this applies:** any operation that must write more than one block. Defaults for this unit: one append of one 4 KiB block, no single block write is ever torn (each block lands entirely or not at all), and the on-disk layout is the simple one from ch08.

> [!question] Entry Prediction  
> A program calls `write()` to append one block to a file, and the machine loses power while the kernel is flushing. Before reading on, predict: how many *different* disk images could you find after reboot, and are they all either "old file" or "new file"?
>
> > [!check]- Answer & Why  
> > Eight different images are possible, and only two of them (nothing landed, everything landed) are "old file" or "new file". The append is three separate block writes, and each one either reached the disk or did not, so there are $2^3 = 8$ combinations. The other six are half-finished states. Most people guess "two" because they picture the operation as one atomic step. The disk has no such concept: it only knows about individual block writes.

---

### Conceptual Why + Worked Example

**Source note:** the three-write append is the standard example in OSTEP chapter 42. The block numbers and file names below are invented for this unit.

**Why enumeration works.** A crash state is fully described by *which writes landed*. With $n$ writes there are $2^n$ states. We list them all, check each against the invariants, and see what breaks. This is the same move as ch05.it01 (shared memory and interleavings), where you listed every interleaving of two threads and found the ones that broke the program. The mapping is close:

| Shared memory (ch05) | Disk (this unit) |
| --- | --- |
| A schedule of two threads | A subset of writes that landed |
| Invariant true outside the critical section | Invariant true *between* operations |
| A thread preempted mid-critical-section | Power lost mid-operation |
| A mutex prevents bad interleavings | **No lock helps**: the crash kills the lock holder and the lock itself |

The difference is that after a crash, RAM is gone but the broken disk state **persists** across reboot.

**Why all eight, not just "stop partway through the list"?** If the kernel issued the writes in the order inode, bitmap, data and the device kept that order, a crash could only leave a *prefix* (4 states). But the volatile write cache (ch08.it01) lets the device persist writes in any order, so every subset is reachable.

```mermaid
graph TD
  S0["{} old file intact"] --> S1["{D}"]
  S0 --> S2["{B}"]
  S0 --> S3["{I}"]
  S1 --> S4["{B,D}"]
  S1 --> S5["{I,D}"]
  S2 --> S4
  S2 --> S6["{I,B}"]
  S3 --> S5
  S3 --> S6
  S4 --> S7["{I,B,D} append complete"]
  S5 --> S7
  S6 --> S7
```

Each arrow is one more write landing. Any node is a possible crash state.

#### Setup (concrete before abstract)

Data blocks are $D0$ to $D7$. File `a.txt` owns $D4$, and `b.txt` owns $D1$. The data bitmap has one bit per block:

| Block | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit **before** | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| Bit **after** | 0 | 1 | 0 | 0 | 1 | **1** | 0 | 0 |

`write(fd, buf, 4096)` appends to `a.txt`. The kernel will pick $D5$ for the new data. $D5$ still holds stale bytes from a deleted file ("OLD-SECRET"). The three writes are:

- **I:** inode of `a.txt` becomes size 8192, pointers $[D4, D5]$ (before: size 4096, $[D4]$)
- **B:** bitmap bit for $D5$ becomes 1
- **D:** $D5$ receives the new 4096 bytes

**Invariants** (these are the rules we check):

- **R1:** every block an inode points to is marked used in the bitmap.
- **R2:** every block marked used is pointed to by exactly one inode. A used block with no owner is a **leak**.

#### The procedure, applied

1. **List the writes:** I, B, D.
2. **List the invariants:** R1, R2. Also ask whether the file's *content* is meaningful.
3. **Enumerate** all $2^3$ subsets.
4. **Apply** each subset to the *before* image, then check R1, R2, and content.

| # | Landed | What the disk looks like after reboot | Check | Damage |
| --- | --- | --- | --- | --- |
| 1 | none | `a.txt` unchanged | R1 ✓ R2 ✓ | None. The append is lost. |
| 2 | D | $D5$ has new bytes, bit is 0, nobody points to it | R1 ✓ R2 ✓ | None. The append is lost; $D5$ is just free space. |
| 3 | B | bit 5 = 1, no inode points to $D5$ | R2 ✗ | **Leaked block.** Space is lost until something reclaims it. |
| 4 | I | inode points to $D5$, bit 5 = 0, $D5$ holds "OLD-SECRET" | R1 ✗ | **Dangling pointer.** The allocator may hand $D5$ to another file: two owners. Reading `a.txt` returns junk. |
| 5 | I, B | inode points to $D5$, bit 5 = 1, $D5$ holds "OLD-SECRET" | R1 ✓ R2 ✓ | **Invariants hold, content is junk.** `a.txt` now ends with a deleted file's bytes. |
| 6 | I, D | pointer and good data, but bit 5 = 0 | R1 ✗ | Data is right, but $D5$ can be double-allocated later. |
| 7 | B, D | bit 5 = 1, good data, no inode points to it | R2 ✗ | Leak, and the new bytes are unreachable. |
| 8 | I, B, D | everything agrees | R1 ✓ R2 ✓ | None. Success. |

**Result:** 2 states look like "not started" (rows 1, 2), 1 is complete (row 8), and **5 are partial** (rows 3 to 7). Four of those five break an invariant. Row 5 breaks *none*, which is why checking invariants alone does not prove the disk is right. We return to that gap in later units.

> [!question] Misconception check  
> "A crash leaves the operation either fully done or not started." Which rows refute this, and what does row 5 teach beyond the others?
>
> > [!check]- Answer & Why  
> > Rows 3 to 7 refute it. Row 5 teaches that a state can pass every structural rule and still hold wrong *content*, because invariants describe relationships between blocks, not what the bytes mean. It also shows a privacy hazard: stale bytes from a deleted file can become part of the new file.

---

### Faded Example

**Operation:** truncate `a.txt` from two blocks back to one. This is the reverse of the append. Starting state is the "after" image (inode $[D4, D5]$, bit 5 = 1). There are two writes:

- **I′:** inode becomes size 4096, pointers $[D4]$
- **B′:** bit 5 becomes 0

Same invariants R1 and R2. Here are the 4 subsets, two done and two for you:

| Landed | Disk after reboot | Check | Damage |
| --- | --- | --- | --- |
| none | still two blocks | ✓ ✓ | None. The truncate is lost. |
| I′, B′ | one block, bit 5 free | ✓ ✓ | None. Success. |
| I′ only | ? | ? | ? |
| B′ only | ? | ? | ? |

> [!question] Fill the two blank rows  
> For each, state the disk image, which invariant (if any) breaks, and the damage.
>
> > [!check]- Answer & Why
> >
> > - **I′ only:** inode points to $[D4]$, but bit 5 is still 1. Nobody owns $D5$, so **R2 breaks: leaked block**. Space is wasted, but no data is endangered.
> > - **B′ only:** bit 5 is 0, but the inode still points to $D5$. **R1 breaks: dangling pointer.** The allocator can give $D5$ to another file while `a.txt` still claims it, so two files could overwrite each other's data.
> >
> > Notice the pattern. Clearing the bit first risks double ownership; fixing the inode first risks only a leak. Choosing a write order changes *which* damage you can get, but with only two writes it cannot remove the window entirely.

---

### Boundary Conditions & Failure Modes

- **Torn block writes.** This unit assumes each block lands entirely or not at all. If a single 4 KiB write could be half-new, half-old, the state space is larger and the table is wrong. [Unverified] how often real devices tear writes depends on the device. We do not rely on it either way.
- **More writes than three.** A real append may also update timestamps or other metadata. Which blocks exactly depends on the filesystem, so check its documentation before listing writes for a specific one. The procedure is unchanged but the table grows to $2^n$ rows: 4 writes give 16 states, 10 writes give 1024. Hand enumeration is for building intuition, not for large operations.
- **Forced ordering shrinks the table, it does not empty it.** If a flush (ch08.it01) separates the writes and we write D, then B, then I, only four prefix states remain: none, {D}, {D,B}, {D,B,I}. The only damaged one is {D,B}, a leak. If we choose I, then B, then D instead, the prefixes include {I} (dangling pointer) and {I,B} (junk content). So write order changes the damage, and no order makes a multi-write operation atomic.
- **Concurrent operations.** We analysed one operation alone. Two operations in flight multiply the possibilities, and we do not treat that here.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: create an empty file  
> A program creates `new.txt` in a directory. Three writes are needed:
>
> - **IB:** the inode bitmap marks inode 9 as used (before: 0)
> - **IN:** inode 9 is initialized (type = file, size 0, link count 1). Before, slot 9 holds stale leftover bytes.
> - **DE:** the directory block gains an entry `new.txt → 9`
>
> Invariants:
>
> - **R1:** every directory entry names an inode marked used in the inode bitmap.
> - **R2:** every directory entry names an inode that has been initialized.
> - **R3:** every inode marked used is named by some directory entry (otherwise it leaks).
>
> Enumerate all 8 crash states. For each, give the violated invariants (if any) and the damage. Which states are the most dangerous?
>
> > [!check]- Answer & Why
> >
> > | Landed | Violated | Damage |
> > | --- | --- | --- |
> > | none | none | Create lost. |
> > | IN | none | Create lost. Inode 9 is initialized but free and unnamed, so it is harmless. |
> > | IB | R3 | Leaked inode. |
> > | IB, IN | R3 | Leaked, initialized inode. |
> > | DE | R1, R2 | Name points to an unallocated inode holding stale bytes. Worst case. |
> > | IB, DE | R2 | Name points to an allocated but uninitialized inode, so stale metadata (possibly old block pointers) is treated as real. Dangerous. |
> > | IN, DE | R1 | Name and inode are fine, but the bitmap says free, so inode 9 can be given to another file: two names, one inode. |
> > | IB, IN, DE | none | Success. |
> >
> > Two states with entry present but incomplete inode information (DE alone, IB+DE) are the most dangerous, because a name leads to meaningless metadata. Only 3 of 8 states are invariant-clean, and note that IN alone is clean *and* harmless, unlike the append's row 5.

> [!question] Transfer: how many states, and what changes with a flush?  
> (a) An operation does 5 block writes with no ordering control. How many crash states must you check? (b) If the kernel flushes between every pair of writes, so only prefixes of the issue order are reachable, how many remain? (c) Does the flush make the operation atomic?
>
> > [!check]- Answer & Why  
> > (a) $2^5 = 32$, since each write landed or did not, in any combination. (b) Prefixes of a 5-step sequence: none, first 1, first 2, first 3, first 4, all 5, so **6** states. (c) No. Five of the six states are still partial (all but "none" and "all 5" if "none" counts as untouched, that leaves 4 partial states). The flush only restricts *which* partial states can occur. A crash can still fall between any two writes.

---

### Retention Anchors

**Decision triggers**

- See an operation that writes more than one block → ask "which subset landed?" and list $2^n$ states.
- See a volatile write cache and no flush between writes → assume *every* subset is reachable, not only prefixes.
- See an invariant check pass → still ask whether the *content* is meaningful (append row 5).

**Invariants to carry forward**

- R1: pointers must target blocks marked used. Violation risks double ownership.
- R2: used blocks must have an owner. Violation causes a leak.
- A crash freezes the disk mid-operation, and the broken state outlives the reboot.

**Common error traps**

- "Fully done or not started" is false: most crash states are partial.
- Counting only prefixes of program order ignores write-cache reordering.
- Treating "no invariant broken" as "file is correct" misses junk or stale content.
- Reaching for a mutex: locks live in RAM and die with the crash, so they cannot make a disk update atomic.

**Next:** with damaged states in hand, ch09.it02 examines what a tool that inspects the disk after a crash can and cannot recover.
