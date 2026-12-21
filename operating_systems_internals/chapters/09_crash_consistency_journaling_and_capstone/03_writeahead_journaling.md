## Write-Ahead Journaling

### Advance Organizer

**Where you are.** This is Chapter 9 (Crash Consistency), Unit 57. You can already list what a disk might contain after a power cut. Now you will learn a protocol that makes recovery from that cut predictable.

**Prerequisite refresher (ch09.it01, Enumerating Crash States).** For an update that writes several blocks, each write still waiting in the device's volatile cache may or may not survive a crash, in any combination, and only a completed **flush** guarantees that the writes finished before it are on stable storage.

**The problem.** Creating a file changes several blocks, but the disk cannot change them all in one indivisible step. A post-crash check can scan the whole filesystem and repair its structure, but the scan is slow and may not know what you intended.

**The idea.** Before changing anything in place, first write down, in a reserved area of the disk, exactly what you are about to change. That is what "write-ahead" means.

Four terms used throughout:

| Term | Plain meaning |
| --- | --- |
| **Durable** | On stable storage, so it survives power loss |
| **Home location** | The block where a piece of the filesystem normally lives |
| **Journal** | A reserved run of disk blocks used as a notebook of pending changes |
| **Recovery** | The code that reads the journal at the first mount after a crash |

> [!question] Entry Prediction  
> Creating `notes.txt` must change three blocks. Complete copies of all three new versions, plus a note saying "this set is complete", are durable in the journal. The system has updated only **one** of the three home blocks when power fails.
>
> After recovery, will the filesystem show (a) no `notes.txt`, (b) a half-created `notes.txt`, or (c) a fully created `notes.txt`? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(c), fully created.** The journal holds every new block in full, so recovery can copy all three to their home locations. It does not need to work out which one was already updated, because writing that one again stores the same bytes. If you chose (a), note that nothing needs to be undone: the information needed to *finish* is all there.

### Concrete-to-Abstract Model

#### The concrete case

You create an empty file, `notes.txt`. We simplify by ignoring timestamps and free-space counters, leaving three blocks to change.

| Home block | Role | Old contents | New contents |
| --- | --- | --- | --- |
| 2 | Inode bitmap (one bit per inode) | `0b00000111` | `0b00001111` (bit 3 set) |
| 5 | Inode table block | slot 3 unused | slot 3: empty file, 1 link |
| 40 | Root directory block | `a.txt → 2` | `a.txt → 2`, `notes.txt → 3` |

The **on-disk consistency invariant** here is that these three agree: inode 3 is marked used, is initialized, and is named by a directory entry, or none of these is true.

The journal occupies blocks 100 to 109. The filesystem writes this there:

| Journal block | Contents |
| --- | --- |
| 100 | **Descriptor**: "transaction 7; the copies that follow belong in blocks 2, 5, 40" |
| 101, 102, 103 | Full new copies of blocks 2, 5, 40 |
| 104 | **Commit record**: "transaction 7 is complete" |

A **transaction** is a group of block changes that must take effect all together or not at all. The **commit record** is the small block that declares the group complete. It carries the same transaction number as the descriptor, so a leftover record from an older transaction is not mistaken for it. We assume that writing the one sector holding this record is all-or-nothing.

#### The protocol

```mermaid
flowchart TD
  subgraph D["Crash in this zone: recovery DISCARDS, old version remains"]
    J["1. Write descriptor and 3 copies to journal blocks 100-103"] --> F1["2. FLUSH"]
    F1 --> C["3. Write commit record to block 104"]
  end
  subgraph P["Crash in this zone: recovery REPLAYS, new version appears"]
    F2["4. FLUSH completes"] --> K["5. Checkpoint: write home blocks 2, 5, 40"]
    K --> F3["6. FLUSH"]
  end
  C -->|"commit point: record becomes durable"| F2
  F3 --> R["7. Mark journal space free"]
```

Step 5 is the **checkpoint**: copying committed changes to their home locations. Only after the checkpoint is durable (step 6) may the journal space be freed (step 7). The record that the space is free must itself be durable before the space is reused.

The **commit point** is the instant the commit record reaches stable storage. The device may do that before flush 4 finishes. Flush 4 is how the operating system *knows* it has happened.

#### What recovery does

```c
for (each unfreed transaction t, oldest first) {
    if (!commit_is_valid(t))
        break;                       /* discard t and anything after it */
    for (each copy c in t)
        write_block(c.home, c.data); /* replay */
}
flush();                             /* home blocks durable first...    */
free_journal_space();                /* ...then forget the journal      */
```

**Replay** means copying a committed journal copy to its home location. Replay is **idempotent**: doing it once or many times gives the same final result, because each step stores a fixed block of bytes at a fixed address.

$$
\text{replay}(\text{replay}(\text{disk})) = \text{replay}(\text{disk})
$$

So if power fails *during recovery*, you simply run recovery again from the start.

#### Boundary: when can a commit record be believed?

Suppose step 2 is skipped. The device is now free to make the commit record durable *before* the copy in block 102. After a crash:

- Block 104 says "transaction 7 is complete".
- Block 102 still holds leftover bytes from some earlier use.
- Recovery copies those leftovers over inode table block 5, destroying inodes.

A commit record must be accepted **only if the journal contents it vouches for are intact**. There are two ways to ensure this:

1. **Ordering:** flush between the copies and the commit record (step 2).
2. **Checksum:** a checksum is a small number computed from a run of bytes, which almost always changes if the bytes change. The commit record stores the checksum of the descriptor and copies, and recovery recomputes it.

A toy checksum (add the bytes, keep the remainder after dividing by 256) shows the idea. If the intended bytes are 10, 20, 30, the stored value is 60. If the middle block never landed and holds a stale 7, recovery computes 47, sees a mismatch, and discards. Real filesystems use much stronger functions, such as a CRC (cyclic redundancy check).

A checksum can replace flush 2. It **cannot** replace flush 4, which keeps home writes from starting before the commit is durable.

#### The abstract invariant

| Ordering rule | What breaks without it |
| --- | --- |
| Trust a commit only if its journal contents are intact | Garbage is replayed into home blocks |
| No home write until the commit is durable | Home blocks are half-changed, and recovery discards the fix |
| No freeing until the home writes are durable | Home blocks are half-changed, and the fix is gone |

Together they give one guarantee: **at every instant, either the home blocks are untouched, or the journal holds a complete committed copy until the home blocks durably hold it.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: every crash point for transaction 7

Use the same three questions each time:

1. What could be durable in the journal?
2. Is there a valid commit record?
3. If yes, replay everything. If no, discard, and check that the home blocks are untouched.

| Crash moment | Valid commit? | Recovery | Result | Causal reason |
| --- | --- | --- | --- | --- |
| During step 1 | No | Discard | No file | The commit was never issued. All $2^4 = 16$ subsets of blocks 100–103 are handled alike. |
| After step 2, before 3 | No | Discard | No file | The copies are complete, but nothing declares them so. |
| During steps 3–4 | Maybe | Depends on block 104 | No file **or** file | Flush 2 guarantees intact copies, so either answer is consistent. |
| After step 4, before 5 | Yes | Replay | File | Home blocks are old, and the journal supplies all the new ones. |
| During step 5 | Yes | Replay | File | All $2^3 = 8$ mixes of old and new home blocks are overwritten with new. |
| After step 6, before 7 | Yes | Replay | File | The replay is redundant and harmless. |
| After step 7 is durable | Nothing pending | Nothing | File | Home blocks were already durable. |

Notice that recovery never inspects the home blocks to decide. **The journal alone decides.** It also reads only the journal and the blocks it replays, so it avoids a whole-filesystem scan.

The price is extra writing: each of the three blocks is written twice (journal, then home), plus the descriptor, commit record and free mark.

#### Faded practice: deleting `a.txt`

Transaction 7 is finished and freed. Transaction 8 deletes the empty file `a.txt` (inode 2). It changes block 2 (bitmap becomes `0b00001011`), block 5 (slot 2 cleared) and block 40 (entry removed). All flushes are in place.

> [!question] Fill in decisions B and C
>
| Case | Durable at reboot | Decision | Final state |
| --- | --- | --- | --- |
| A (done for you) | Descriptor and copies of 2 and 5. No commit. Home blocks old. | Discard: no commit record | `a.txt` still exists |
| B | Descriptor, all copies, commit. Of the home blocks, only 40 is new. | ? | ? |
| C | Same as B. Recovery then wrote blocks 2 and 5, and power failed **again**. | ? | ? |

> [!check]- Answer & Why  
> **B: Replay all three; `a.txt` is gone.** The commit is valid. At reboot, the directory no longer names `a.txt` while inode 2 is still marked used, which violates the invariant. Replay writes blocks 2 and 5 to match, and rewrites block 40 with the bytes it already has.
>
> **C: Run recovery again and replay all three; `a.txt` is gone.** The journal space was not freed, because freeing comes only after replay and a flush. So the commit record is still there. Recovery needs no memory of how far it got last time.

#### Misconception 1: "Journaling means no data can be lost"

Filesystems usually hold changes in memory for a while (**delayed writeback**) and commit them later.

| Time | Event |
| --- | --- |
| 10:00:00.000 | Your program's create call returns success |
| 10:00:00.500 | Power fails; transaction 7 has not committed |
| Reboot | Recovery finds no commit record |
| Result | A consistent filesystem with **no** `notes.txt` |

Journaling promises that a transaction is **all or nothing** after a crash. It does not promise "all". A successful return from the create call does not by itself mean the change has committed. It also does not promise **correct** contents: if buggy code journals a wrong value, replay faithfully installs the wrong value.

#### Misconception 2: "Replaying a committed transaction twice must corrupt the disk"

This fear fits one kind of log, but not this one. Suppose a free-inode counter is 100 and should become 99.

| What the log stores | Apply once | Apply twice |
| --- | --- | --- |
| New value: "the counter is 99" | 99 | 99 ✅ |
| Operation: "subtract 1" | 99 | 98 ❌ |

Our journal stores **new block contents**, like the first row, so repetition is safe.

**Boundary:** this does not make it safe to replay *any* old record at *any* time. Replaying an old, already freed transaction on top of newer changes could roll them back. That is why recovery starts at the oldest unfreed transaction and proceeds in order. A block may briefly show an older version during replay, but later committed transactions bring it forward again.

### Exit Check (Production & Transfer)

Answer all three in writing before opening any key.

> [!question] 1. Causal explanation  
> A filesystem stores checksums in its commit records. A colleague says, "Checksums detect incomplete transactions, so we can remove flush 4 as well as flush 2." Explain, using a specific crash state, why this is wrong.

> [!check]- Answer & Why  
> Without flush 4, a home write can become durable while the commit record or a journal copy does not. For example, only home block 40 lands. Recovery finds no valid transaction and discards it, leaving a directory entry that names an uninitialized inode.
>
> A checksum answers "can I trust this journal entry?" It cannot undo a home write that already happened. Flush 2 can be replaced because a rejected transaction is harmless *as long as no home block has been touched*, and flush 4 is what ensures that.

> [!question] 2. Diagnose a block-layer trace  
> This filesystem uses no checksums. Transaction 12 changes home blocks 8 and 9, which must agree with each other. The device has a volatile write cache, so "complete" does not mean durable.
>
> 
>
```text
time(ms)  event
0.00      issue    write 200 (descriptor T12: homes 8, 9), 201, 202 (copies)
0.90      complete 200, 201, 202
0.91      issue    flush
2.10      complete flush
2.11      issue    write 203 (commit T12)
2.12      issue    write 8, write 9 (home)
3.00      complete 203, 8, 9
3.01      issue    flush
4.20      complete flush
4.21      issue    write journal header (T12 free)
```
>
> (a) Find the bug. (b) For a crash at 3.00, how many of the possible crash states are inconsistent after recovery, and which? (c) Give the corrected order.

> [!check]- Answer & Why  
> **(a)** Home writes 8 and 9 are issued without waiting for the commit record to become durable. There is no flush between writing 203 and writing 8 and 9.
>
> **(b)** Writes 203, 8 and 9 are each durable or not, giving $2^3 = 8$ states. **Two** are inconsistent:
>
> - only 8 durable (no 203, no 9);
> - only 9 durable (no 203, no 8).
>
> In both, recovery discards T12 and leaves one home block new and one old. If 203 is durable, replay fixes everything. If 203 is absent and *neither* or *both* home blocks landed, they still agree.
>
> **(c)** Write 200–202 → flush → write 203 → **wait for completion, flush, wait** → write 8 and 9 → wait for completion → flush → mark T12 free.
>
> **Why testing can miss this:** it needs a power failure in a narrow window *and* an unlucky order of persistence in the device cache.

> [!question] 3. Transfer to a new system  
> A small record store controls its own writes and flushes. It must move 5 units from counter A (value 40) to counter B (value 10). After any crash, including crashes during recovery, the total must remain 50. Specify what goes in the log, the order of writes and flushes, and the recovery rule.

> [!check]- Answer & Why
>
> 1. Write to the log: transaction number, "A = 35", "B = 15".
> 2. Flush.
> 3. Write the commit record.
> 4. Flush.
> 5. Write 35 to A and 15 to B in their home locations.
> 6. Flush.
> 7. Free the log space, and make that durable before reuse.
>
> **Recovery:** if the commit record is valid, set A = 35 and B = 15, flush, then free. Otherwise discard.
>
> **Why new values:** logging "A minus 5, B plus 5" breaks under repetition. If A was already 35 at the crash, replay would make it 30. Absolute values give 35 however many times they are applied. The total is 50 in both the old state (40 + 10) and the new one (35 + 15), and the protocol permits no other outcome after recovery.

### Retention Anchors

**Core primitives**

- **Transaction:** block changes that take effect all together or not at all.
- **Commit record:** the declaration that the journaled set is complete.
- **Checkpoint:** writing committed changes to their home locations.
- **Idempotent replay:** repeating recovery gives the same final result.

**Causal chain**

Journal copies → *(flush or checksum)* → commit record → *(flush)* → checkpoint → *(flush)* → free the space

**Crash decision**

- No valid commit record: **discard**, and the old version remains.
- Valid commit, not yet freed: **replay**, and the new version appears.
- Freed: nothing to do.

**Boundary conditions**

- The model assumes the device honors flushes and that the commit sector is written all-or-nothing.
- Checksums detect damaged journal contents with high probability, not certainty.
- Safe repetition relies on logging new contents, not operations such as "add 1".
- Journaling gives consistency after a crash. It does not preserve uncommitted work, fix wrong values, or repair home blocks that the media later damages.

**Next:** every journaled block here was written twice. Unit ch09.it04 asks which blocks are worth that cost, and what each choice gives up.
