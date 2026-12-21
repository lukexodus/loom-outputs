## fsck and Its Limits

### Advance Organizer

In ch08.it02 you saw how inodes, bitmaps and directories describe what is on a disk. In ch09.it01 (Enumerating Crash States), you listed every subset of a multi-block update that could be on storage after a power failure, and tested each against the consistency invariants.

This unit asks what can be done **after** such a crash, using only what is left on the disk.

| Term | Plain meaning |
| --- | --- |
| **Post-crash consistency check** | Reading the filesystem's bookkeeping after a crash to find records that contradict each other |
| **fsck** ("filesystem check") | The family of programs that performs this check; `e2fsck` handles Linux ext2/3/4 |
| **Structural repair** | Changing bookkeeping until the records agree |
| **Consistent** | No checked rule is broken |
| **Correct** | The files hold what the programs meant them to hold |
| **Image** | An ordinary file containing a byte-for-byte filesystem, safe to experiment on |

> [!question] Entry Prediction  
> You are adding a second page to `notes.txt`. Power fails. On reboot, `fsck` runs, repairs what it finds and reports the filesystem clean. Which of these is now guaranteed?
>
> (a) Page two is there.  
> (b) The file is exactly as it was before you started.  
> (c) Either (a) or (b).  
> (d) None of the above.
>
> Commit to one and write down your reason.

> [!check]- Answer & Why  
> **(d).** A clean result means the bookkeeping records agree with one another. The checker has no record of what you were trying to save, so it cannot promise the new version, the old version, or either one. You will build a case where the file ends up holding someone else's deleted data and still passes the check.

---

### Intuition to Formalism (Concreteness Fading)

#### A concrete toy image

The toy filesystem has 8 data blocks (numbered 0–7, each 4096 bytes) and 4 inodes (numbered 1–4). Its healthy state is:

| Structure | Contents |
| --- | --- |
| Inode bitmap (inodes 1→4) | `1 1 0 0` |
| Data bitmap (blocks 0→7) | `1 0 0 0 1 0 0 0` |
| Inode 1 (root directory) | size 4096, pointers `[0]` |
| Inode 2 (file) | size 4096, pointers `[4]` |
| Root directory (in block 0) | `notes.txt → 2` |
| Block 4 | `NOTES: page one` |
| Block 5 (free) | `OLD SECRET`, left over from a deleted file |

Freeing a block in this model only clears its bitmap bit. The old bytes stay until something overwrites them.

#### The picture: some facts are recorded twice

```mermaid
flowchart LR
    DIR["Directory entry<br/>notes.txt → 2"] -->|names| INO["Inode 2<br/>size 4096, pointers [4]"]
    INO -->|points to| BLK["Block 4 contents<br/>nothing to compare against"]
    IBM["Inode bitmap<br/>bit 2 = 1"] <-.->|must agree| INO
    DBM["Data bitmap<br/>bit 4 = 1"] <-.->|must agree| INO
```

The bitmap says "block 4 is in use." The inode says "I use block 4." If one says yes and the other says no, a program can notice.

The **contents** of block 4 have no such partner. No other record says what those bytes ought to be.

#### The abstract rules

| Rule | Invariant (must always hold on disk) |
| --- | --- |
| R1 | Every block pointer is within 0–7 |
| R2 | Every pointed-to block is marked used |
| R3 | Every block marked used is pointed to |
| R4 | No block is pointed to twice |
| R5 | An inode's bitmap bit is 1 exactly when its slot holds a filled-in inode |
| R6 | Every directory entry names a filled-in, in-use inode |
| R7 | Every in-use inode except the root has a name |
| R8 | With $n$ pointers ($n \ge 1$), $(n-1)\times4096 < \text{size} \le n\times4096$ |

R8 is a toy simplification. Real filesystems allow "holes", which are ranges of a file with no block behind them.

#### How the checker works

```mermaid
flowchart TD
    A["Read inodes, directories, bitmaps"] --> B["Work out what the records should say"]
    B --> C{"Any rule broken?"}
    C -->|yes| D["Apply a repair for that rule"]
    D --> B
    C -->|no| E["Report clean"]
```

Each broken rule has a standard repair:

| Finding | Structural repair | What stays unknown or lost |
| --- | --- | --- |
| Pointed to, but marked free | Mark used | Whether the block's bytes are the intended ones |
| Marked used, no pointer (**leak**) | Mark free | What, if anything, was meant to point there |
| Two inodes claim one block | Give one a private copy | Whose data it really is |
| Name points to an unused inode | Remove the name | What the file was meant to contain |
| In-use inode with no name (**orphan**) | Name it by number in `lost+found`, a holding directory | Its original name and location |
| Pointer out of range | Clear the pointer | Where the data was |

---

### First-Principles Mechanism & Misconceptions

#### Why a checker can work at all

A crash leaves a **partial update**: some block writes landed and others did not. If the landed and missing writes hold two halves of the same fact, the halves now disagree. The checker detects **disagreement**. It does not detect **absence of your intent**, because intent was never stored.

#### Worked example: all eight crash states of one append

Appending page two needs three block writes:

- **D**: write `page two` into block 5
- **I**: update inode 2 to pointers `[4,5]`, size 8192
- **B**: set data bitmap bit 5

Assume each single block write is all-or-nothing, and no flush forces an order between the three. Any subset may survive, giving $2^3 = 8$ states.

**Step 1: compare only the bookkeeping (I and B).** *Why:* the rules never read the contents of a file's data block.

- Neither I nor B landed: they agree (block 5 unused).
- Both landed: they agree (block 5 used).
- Only I landed: R2 is broken.
- Only B landed: R3 is broken.

**Step 2: apply the repair.** *Why this direction for "only I":* marking block 5 used keeps the file's pointer and stops the block being handed to a second file, which would break R4.

**Step 3: only now look at block 5.** *Why:* this is what the user cares about and the checker cannot judge.

| Landed | Checker sees | Repair | File afterwards | Verdict |
| --- | --- | --- | --- | --- |
| nothing | clean | none | page one | consistent, update lost |
| D | clean | none | page one | consistent, update lost |
| I | R2 broken | mark 5 used | page one + `OLD SECRET` | consistent, **wrong** |
| B | R3 broken | free 5 | page one | consistent, update lost |
| D, I | R2 broken | mark 5 used | page one + page two | consistent, correct |
| D, B | R3 broken | free 5 | page one | consistent, update lost |
| I, B | **clean** | none | page one + `OLD SECRET` | consistent, **wrong** |
| D, I, B | clean | none | page one + page two | consistent, correct |

**Step 4: find the twins.** States `I` and `D,I` have **identical bookkeeping**. So the checker must treat them identically, yet one gives garbage and the other gives your page. The same is true of `I,B` and `D,I,B`.

That is the core limit. It is not a missing feature in one program: a checker that reads only these records has nothing to tell the twins apart.

#### Faded example: creating an empty file

Start again from the healthy toy image. Creating `todo.txt` needs three writes:

- **E**: add the entry `todo.txt → 3` to the directory
- **N**: fill in inode slot 3 (empty file, size 0, no pointers)
- **M**: set inode bitmap bit 3

**Step shown for you, with E and M landed (N missing).** Bit 3 is set but the slot is empty, so R5 is broken. The name points to an empty slot, so R6 is broken. Repair: remove the name and clear the bit. The file never came into existence.

> [!question] Faded step 1: only E and N landed  
> Which rule breaks, what is the repair, and is the result what the program wanted?

> [!check]- Answer & Why  
> **R5** breaks: the slot is filled in but its bit is 0. Repair by setting bit 3. The result is exactly the intended file, because every piece of information about the new file (name and inode) reached storage. Only a redundant record was missing, and it can be rebuilt from the others.

> [!question] Faded step 2: only N and M landed  
> Which rule breaks, what can the checker save, and what can it not save?

> [!check]- Answer & Why  
> **R7** breaks: inode 3 is in use but has no name, so it is an orphan. The checker names it `#3` inside `lost+found`. It saves the inode and whatever it points to. It cannot restore the name `todo.txt`, because the only copy of that name was in write E, which never landed.

#### Misconception 1: "fsck gets my lost data back"

> [!question] Predict  
> You force an image into state `I,B`: `notes.txt` points to a block still holding a deleted file's bytes, and page two was never written anywhere. What will `e2fsck` do to the file?

> [!check]- Answer & Why  
> It will leave the file alone. The inode and bitmap agree, so no file rule is broken. It cannot fetch page two, which is not on the image, and it has no reason to suspect the old bytes.

**Refute it yourself.** This needs the `e2fsprogs` tools. It works on a scratch file and needs no administrator rights. `debugfs` is a tool that edits filesystem records directly, which lets you plant damage.

```bash
export PATH="$PATH:/sbin:/usr/sbin"
truncate -s 1M toy.img
mke2fs -q -F -t ext2 -b 4096 toy.img
printf 'NOTES: page one\n'  > notes.txt
printf 'OLD SECRET: 4921\n' > secret.txt
debugfs -w -R "write notes.txt notes.txt"   toy.img
debugfs -w -R "write secret.txt secret.txt" toy.img
debugfs -R "blocks notes.txt"  toy.img    # 18 in my run
debugfs -R "blocks secret.txt" toy.img    # 19 in my run
cp toy.img base.img                       # keep a healthy copy
```

**Experiment A (damage the checker can see).** Mark the notes block free while the inode still points to it. Use your own block number if it differs.

```bash
debugfs -w -R "freeb 18" toy.img
e2fsck -fn toy.img    # -f: check anyway, -n: change nothing
e2fsck -fy toy.img    # -y: accept every repair
debugfs -R "cat notes.txt" toy.img
```

With e2fsck 1.47.0, the key line was:

```plaintext
Block bitmap differences:  +18
```

The `+18` means "block 18 should be marked used." The check-only run also reported wrong free-block counts and returned exit status 4 (errors left unfixed). The repair run returned 1 (errors fixed), and `cat` showed page one.

**Experiment B (the misconception).** Delete the secret file, then make `notes.txt` claim its old block.

```bash
cp base.img toy.img
debugfs -w -R "rm secret.txt" toy.img
debugfs -w -R "setb 19" toy.img
debugfs -w -R "sif notes.txt block[1] 19" toy.img   # second pointer
debugfs -w -R "sif notes.txt size 8192"   toy.img
debugfs -w -R "sif notes.txt blocks 16"   toy.img   # space used, in 512-byte units
e2fsck -fy toy.img
e2fsck -fn toy.img
debugfs -R "cat notes.txt" toy.img | tr -d '\000'   # hide zero padding
```

The first check fixes only a free-block counter, which `setb` left out of date. The second check reports no errors, with exit status 0. The file then reads:

```plaintext
NOTES: page one
OLD SECRET: 4921
```

**Repair your model:** fsck restores **agreement among records**. It can reconnect bytes that did reach storage (an orphan). It cannot create bytes that never did. Here a "clean" filesystem also exposes deleted data, which in a multi-user system could be another user's.

#### Misconception 2: "Repair rolls the disk back to before the crash"

State `I` disproves this. After repair, the file is 8192 bytes long with old secret bytes in its second half. That matches neither the file before the append nor the intended file after it. A repair picks **a** consistent state, with no promise about **which** one.

#### Boundary conditions

- **Run it on an unmounted filesystem.** Mounted means attached and in use. A checker changing records while the kernel is also changing them can cause new damage.
- **It only enforces rules it knows.** A plausible but wrong value that breaks no rule passes.
- **It needs enough surviving records.** ext filesystems keep backup superblocks, but badly destroyed bookkeeping may leave little to rebuild from.
- **Its work grows with filesystem size.** A large volume can take a long time to check, even if the crash damaged one bit.
- **Checksums change detection, not creation.** A checksum is a short value computed from data to catch mismatches. Filesystems that store them for data can notice wrong bytes, but still need a good second copy to restore them.

---

### Contrasting Cases

| Case | Detectable? | Structurally repairable? | Original content guaranteed? |
| --- | --- | --- | --- |
| **Leaked block** | Yes (R3) | Yes, free it | No. The leak may be all that remains of a lost update |
| **Doubly claimed block** | Yes (R4) | Yes, copy the block | No. Both files get the same bytes, and at least one may be wrong |
| **Orphaned inode** | Yes (R7) | Yes, move to `lost+found` | Bytes that landed survive, but the name is lost |
| **Non-example: stale bytes, records agree** | No | Nothing to repair | No |
| **Non-example: copying a file from backup** | Not a consistency check | Not structural repair | Returns the backup's version, from a separate stored copy |

The backup row shows what recovering content requires: **another copy of the content**. fsck works from redundant bookkeeping, which is not the same thing.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> A checker has no record of what any program intended. How can it still detect that something went wrong? What kind of error can it never detect this way?

> [!check]- Answer & Why  
> Some facts are stored in more than one place (pointers and bitmaps, directory entries and inodes), so a partial update can leave them contradicting each other. It cannot detect errors that leave all records agreeing, such as wrong bytes inside a data block, because there is nothing to compare them with.

> [!question] 2. Discrimination  
> After an append, a user says: "fsck said clean without fixing anything, so my save succeeded." Name every crash state from the eight that would make this statement false.

> [!check]- Answer & Why  
> The clean-without-repair states are *nothing*, `D`, `I,B` and `D,I,B`. The claim is false for three: **nothing** (old file), **D** (old file, with page two stranded in a free block) and **I,B** (new length, stale bytes). Only `D,I,B` is a successful save. "Clean" tests the records, not the save.

> [!question] 3. Novel transfer  
> List every broken rule in this image, give a repair for each, and state two things the checker cannot know.
>
| Structure | Contents |
| --- | --- |
| Inode bitmap (1→4) | `1 1 1 0` |
| Data bitmap (0→7) | `1 0 1 0 0 0 0 1` |
| Inode 1 (root) | size 4096, `[0]` |
| Inode 2 | size 4096, `[2]` |
| Inode 3 | size 8192, `[2,6]` |
| Inode slot 4 | empty |
| Root directory | `a.txt → 2`, `c.txt → 4` |

> [!check]- Answer & Why
>
| Broken rule | Repair |
| --- | --- |
| R2: block 6 is pointed to but marked free | Set bit 6 |
| R3: block 7 is marked used with no pointer | Clear bit 7 |
| R4: inodes 2 and 3 both claim block 2 | Copy block 2 into a free block such as 1, repoint inode 3, set bit 1 |
| R6: `c.txt` names empty slot 4 | Remove the entry |
| R7: inode 3 has no name | Add it to `lost+found` as `#3` |
>
> The final data bitmap is `1 1 1 0 0 0 1 0`.
>
> The checker cannot know which file block 2's bytes belong to, what inode 3 was called, or what `c.txt` should have held. It must not assume inode 3 is `c.txt`: the entry says 4, and nothing on disk links that name to inode 3.

> [!question] 4. Spiral link to ch08.it02  
> Using what an inode stores and what a directory entry stores, explain why fsck can often save an orphan's **contents** but not its **name**.

> [!check]- Answer & Why  
> The inode holds the size and block pointers, so it still leads to the contents. The name is held in a directory entry, which pairs it with an inode number. The inode does not store that name. If the entry is gone, the checker can only invent a label from the inode number.

---

### Retention Anchors

**Primitives**

- **Post-crash consistency check:** compare on-disk records against the invariants.
- **Structural repair:** edit records until they agree.
- **Consistent ≠ correct:** agreement among records says nothing about intended contents.

**Causal edges**

- Partial update → records disagree → detectable → repairable.
- Partial update → records still agree → invisible, even if the contents are wrong.
- Data block has no second copy to compare → a checker cannot judge or rebuild it.
- Bytes landed but lost their name → may be reconnected. Bytes never landed → cannot be recovered.

**Refuted**

- "fsck restores lost file contents." It repairs bookkeeping.
- "Clean means my save worked." Clean means no checked rule is broken.
- "Repair returns the pre-crash state." It may produce a state that is neither old nor new.
