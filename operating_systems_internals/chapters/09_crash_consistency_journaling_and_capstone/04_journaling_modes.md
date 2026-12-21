## Journaling Modes

**Refresher:** In write-ahead journaling, the filesystem records an intended change in a reserved log, marks it complete with a commit record, and only then updates the normal disk locations, so that recovery can replay completed changes.

### Advance Organizer

You have seen how journaling keeps the filesystem's structures consistent after a crash. This unit asks a different question: **what bytes will be inside your file?**

The answer depends on the **journaling mode**, the rule for what goes into the journal and when file contents must reach the disk. By the end you should be able to take one crash and predict the result under all three modes. The next unit covers what applications must do on top of these guarantees.

| Term | Plain meaning |
| --- | --- |
| **Data** | The bytes inside your file |
| **Metadata** | The bookkeeping about the file: inode (size, block pointers), allocation bitmap, directory entries |
| **Home location** | The normal disk block where something lives, outside the journal |
| **Durable** | Stored so that it survives power loss |
| **Flush** | A command that makes the disk move completed writes from its volatile cache to durable storage |
| **Commit record** | The journal block that says "this transaction is complete" |
| **Replay** | Recovery copying committed journal contents to their home locations |
| **Checkpoint** | The normal, no-crash copying of committed changes to their home locations |
| **Stale bytes** | Leftover contents of a block from its previous use |

> [!question] Entry Prediction  
> A file holds one 4 KiB block of `A`s. A program appends one 4 KiB block of `B`s. The filesystem journals the new inode and bitmap. The commit record becomes durable, then power fails. Recovery replays the journal successfully.
>
> What is in the second 4 KiB of the file?
>
> 1. `B`s
> 2. Nothing, because the file is still 4 KiB
> 3. Whatever that disk block held before
> 4. It cannot be decided from this description
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **4.** The description says the *metadata* was journaled. It never says whether the `B`s reached their disk block before the commit. Replay will make the file 8 KiB long and point it at the new block. It cannot put `B`s there, because the journal holds no copy of them.
>
> If you chose 1, you assumed an ordering that nobody stated. The rest of this unit is about who promises that ordering.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one append, three rules

Think of a library catalogue card that says "the report is on shelf 57". Updating the card carefully does not put the report on the shelf.

Here is the disk before the append:

| Location | Contents before | Contents wanted after |
| --- | --- | --- |
| Inode of `notes.log` | size 4096, pointer to block 56 | size 8192, pointers to blocks 56 and 57 |
| Allocation bitmap | 56 used, 57 free | 56 used, 57 used |
| Block 56 | `AAAA` | `AAAA` |
| Block 57 | `SSSS` (left over from a deleted password file) | `BBBB` |

`AAAA` stands for a whole 4 KiB block of `A` bytes, and similarly for the others. Three blocks must change: inode, bitmap, and data block 57.

#### Worked Example: follow each mode

**Data journaling** (`data=journal`)

1. Write copies of the inode, bitmap, **and `BBBB`** into the journal, then flush. *Why:* recovery must have everything it needs before anything claims to be complete.
2. Write the commit record, then flush. *Why:* this is the single point where the append switches from "never happened" to "will happen".
3. Write all three blocks to their home locations. *Why:* this is the checkpoint. If power fails here, replay repeats it.

**Ordered metadata journaling** (`data=ordered`)

1. Write `BBBB` straight to block 57. Write inode and bitmap copies to the journal. Flush and wait for **both**. *Why:* the data is not journaled, so it must already be safe at home before any committed pointer leads to it.
2. Write the commit record, then flush.
3. Checkpoint the inode and bitmap. The data is already home.

**Writeback metadata journaling** (`data=writeback`)

1. Write inode and bitmap copies to the journal, then flush.
2. Write the commit record, then flush.
3. Checkpoint the inode and bitmap.

`BBBB` goes to block 57 **whenever ordinary delayed writeback gets to it**: before step 1, between steps, or long after step 3. *Why it is allowed:* this mode promises consistent metadata and makes no ordering promise about data.

(Here "writeback metadata journaling" is the name of a mode. It is related to, but not the same as, "delayed writeback", the general habit of writing cached data to disk later.)

#### Representational: the ordering edges (causal diagram)

An arrow means "must be durable before". A box with no arrow has no ordering promise.

```mermaid
flowchart LR
    subgraph DJ["data=journal"]
        J1["journal: data + metadata"] --> J2["commit record"] --> J3["home: data + metadata"]
    end
    subgraph OR["data=ordered"]
        O1["home: data"] --> O3["commit record"]
        O2["journal: metadata"] --> O3
        O3 --> O4["home: metadata"]
    end
    subgraph WB["data=writeback"]
        W2["journal: metadata"] --> W3["commit record"] --> W4["home: metadata"]
        W1["home: data, any time"]
    end
```

#### The same crashes under each mode

- **Crash 1:** power fails before the commit record is durable.
- **Crash 2:** power fails just after the commit record is durable. Nothing has been checkpointed, and every write the mode *allows* to be late is late.

| Mode | File after Crash 1 | File after Crash 2 and replay | Where the `B`s came from in Crash 2 |
| --- | --- | --- | --- |
| `data=journal` | `AAAA` | `AAAA BBBB` | Replayed from the journal |
| `data=ordered` | `AAAA` | `AAAA BBBB` | Already in block 57 |
| `data=writeback` | `AAAA` | `AAAA SSSS` | They never reached disk |

In Crash 1, block 57 might already contain `BBBB` under ordered or writeback mode. That is harmless here: the old inode does not point to it and the old bitmap calls it free.

In the writeback Crash 2, your log file now shows part of a deleted password file. The filesystem structure is perfectly consistent, and the contents are wrong.

#### Faded Example: you finish it

> [!question] Complete steps 2 and 3  
> A file holds `AAAA`. A program appends two blocks, `PPPP` and `QQQQ`, into free blocks 90 and 91, which currently hold `XXXX` and `YYYY`. Power fails just after the commit record is durable. At that moment `PPPP` has reached block 90, but `QQQQ` has not reached block 91.
>
> 1. **Given:** under writeback mode, the committed inode says size 12288 and points to the file's original block, then 90, then 91.
> 2. **You:** under writeback mode, what are the three blocks of the file after replay?
> 3. **You:** can this exact crash happen under ordered mode? Why?

> [!check]- Answer & Why  
> **Step 2:** `AAAA PPPP YYYY`. Replay restores the metadata, which covers both new blocks. Each block then reads as whatever physically reached it. A result can be partly new and partly stale.
>
> **Step 3:** No. Ordered mode requires **all** the data belonging to this transaction to be durable before the commit record. A durable commit with `QQQQ` still missing breaks that rule. If `QQQQ` had not arrived, the commit could not yet have been written, and you would get `AAAA`.

#### Abstract: the invariant rule

Let $X \prec Y$ mean "X is durable before Y is written".

| Mode | Guaranteed ordering | What a durable commit record vouches for |
| --- | --- | --- |
| Data journaling | journal copies of data and metadata $\prec$ commit | New data **and** metadata are recoverable |
| Ordered | home data and journal metadata $\prec$ commit | Metadata is recoverable, and the data it covers is already home |
| Writeback | journal metadata $\prec$ commit | Metadata is recoverable; **nothing about data** |

To predict a crash, ask in order:

1. **Was the commit record durable?** If so, replay installs the new metadata. If not, the old metadata stands.
2. **Where are the new data bytes guaranteed to be?** In the journal, at home, or nowhere in particular.
3. **Is this an overwrite of an existing block?** If so, under ordered or writeback mode the old bytes may be destroyed even without a commit.

### First-Principles Mechanism & Misconceptions

#### Why the differences exist

Replay can only copy **what the journal contains**. For data that is not in the journal, the only protection is to control *when* it is written relative to the commit.

Ordering protects against one specific danger: a committed pointer leading to a block whose new contents never arrived. It cannot bring back bytes that have been overwritten.

Data journaling buys the stronger protection by writing data twice. Assume one begin block, $N$ data blocks, one inode block, one bitmap block, and one commit block.

| Mode | Journal writes | Home writes | Total |
| --- | --- | --- | --- |
| Data journaling | $N+4$ | $N+2$ | $2N+6$ |
| Ordered or writeback | $4$ | $N+2$ | $N+6$ |

For a 1 MiB append with 4 KiB blocks, $N=256$. That gives 518 block writes against 262, or almost double.

#### Misconception 1: "Metadata journaling protects my file contents"

> [!question] Predict  
> A colleague says: "The filesystem is journaled, it replayed cleanly, so the file contents are safe." The mode is writeback. Name an outcome that disproves this.

> [!check]- Answer & Why  
> **Refute:** Crash 2 above gives `AAAA SSSS`. Replay succeeded and every consistency rule holds, yet half the file is another file's old bytes.
>
> **Repair:** "Metadata journaling protects the *structures that locate* file contents. Whether the located bytes are right depends on data ordering, and writeback mode promises none."

#### Misconception 2: "Ordered mode makes each write all-old or all-new"

A 4 KiB block here is made of eight 512-byte sectors. Assume each single sector is written entirely or not at all.

> [!question] Predict  
> A file holds `AAAA`. A program **overwrites** it with `NNNN` in ordered mode. Power fails when three of the eight sectors have reached the home block, before the commit. What does the file contain?

> [!check]- Answer & Why  
> **Three sectors of `N` and five of `A`.** This half-updated block is called a **torn** write. The overwrite goes directly to the block the old inode already points to, so there is no separate old copy to fall back on. The missing commit does not undo anything.
>
> **Repair:** "Ordered means data *before* commit. It does not mean data is inside the transaction."
>
> Under data journaling the same crash leaves `AAAA`, because the home block is not touched until after the commit.

#### Boundary conditions

- **Default and how to check.** The kernel documentation marks `data=ordered` as the default for ext4. A **mount option** is a setting applied when a filesystem is attached to a directory, so check the system you are studying. `cat /proc/fs/ext4/<device>/options` lists the settings in effect. A missing `data=` entry in `/proc/mounts` does not settle it. An individual file can also be marked for data journaling with `chattr +j`. [kernel](https://kernel.org/doc/html/v7.3/admin-guide/ext4.html)
- **Recent writes can still vanish.** The mode does not promise that your latest write survives. The ext4 commit interval defaults to 5 seconds. [kernel](https://www.kernel.org/doc/html/v4.20/_sources/admin-guide/ext4.rst.txt)
- **Late block choice.** ext4 by default uses **delayed allocation**, which means it defers choosing disk blocks until just before writing them out. Until then, an append may not be part of any transaction, so you may find the old, shorter file. Enabling data journaling disables delayed allocation. [kernel](https://www.kernel.org/doc/html/v4.20/_sources/admin-guide/ext4.rst.txt)
- **Permitted is not guaranteed.** The documentation warns that writeback mode can potentially leave stale data exposed after an unclean shutdown. [Inference] Other ext4 safeguards may give zeros or a shorter file instead, so one crash test that shows no stale bytes proves no ordering promise. [kernel](https://kernel.org/doc/html/v7.3-rc5/admin-guide/ext4.html)
- **Transaction scope.** Data journaling gives all-or-nothing behaviour only for changes inside one transaction. It does not know which of your writes belong together, and a large write may be split.
- **Hardware.** Every rule assumes that the disk honours flushes.

### Contrasting Cases

| Situation | `data=journal` | `data=ordered` | `data=writeback` |
| --- | --- | --- | --- |
| **Append**, commit durable, data delayed where allowed | New bytes | New bytes | Stale bytes possible |
| **Overwrite**, crash before commit, partly written | Old bytes | Mix possible | Mix possible |
| **Overwrite**, commit durable, data delayed where allowed | New bytes after replay | New bytes | Old or mixed bytes possible |
| **Non-example:** only the program dies; the kernel keeps running | Mode irrelevant | Mode irrelevant | Mode irrelevant |

The last row is not a crash state of the disk. Once `write` has returned, the new bytes sit in the page cache, which the surviving kernel still holds. Other programs read them, and normal writeback continues. Journaling modes matter when that memory is lost, as in a power cut or kernel crash.

Notice also the first and third rows. Writeback's append can expose **another file's** bytes, while its overwrite exposes at worst this block's **own** old and new bytes.

### Exit Check (Unassisted Production)

Answer each before opening its explanation.

> [!question] 1. Mechanism recall  
> From memory: for each mode, what must be durable before the commit record? Which mode can destroy old bytes during an overwrite that never commits?

> [!check]- Answer & Why
>
> - **Data journaling:** journal copies of both data and metadata.
> - **Ordered:** the data at its home location and the metadata copies in the journal.
> - **Writeback:** the metadata copies in the journal.
>
> **Ordered and writeback** can both destroy old bytes, because both write data directly over the home block. Data journaling leaves the home block alone until the commit is durable.

> [!question] 2. Discrimination from a block-layer trace  
> This simplified trace (not literal tool output) shows an append into block 57. The journaled inode points to block 57. Each write listed has completed.
>
> 
>
```
10.001  write  journal: begin, inode, bitmap
10.002  flush
10.003  write  journal: commit
10.004  flush
10.005  -- power lost --
```
>
> (a) Which mode is this? (b) What does the new part of the file contain? (c) If a different run showed a write to block 57 at time 10.000, would that prove ordered mode?

> [!check]- Answer & Why  
> **(a) Writeback.** The journal has no data block, so it is not data journaling. A commit points to block 57 with no earlier write there, which ordered mode forbids.
>
> **(b)** Whatever block 57 held before. The model permits stale bytes.
>
> **(c) No.** Writeback allows data to arrive early by chance. One well-ordered trace cannot show that the order was *required*. A bad order can rule ordered mode out; a good order cannot rule it in.

> [!question] 3. Novel transfer  
> A program overwrites a four-block record in place on an ordered-mode filesystem. After a power cut, blocks 1 and 3 are new while blocks 2 and 4 are old. A teammate reports a filesystem bug. Evaluate the claim. Would switching to data journaling guarantee the record is all-old or all-new?

> [!check]- Answer & Why  
> **Not evidence of a bug.** The four data writes go directly to their home blocks, and the disk layer may reorder them. A crash before all of them finish can leave any subset new. Ordered mode only holds back the *commit* until the data is durable.
>
> **No guarantee from switching.** Data journaling makes one transaction all-or-nothing. Nothing here tells the filesystem that the four blocks form one record that must share a transaction, especially if the program uses several `write` calls.

> [!question] 4. Spiral link: fsck and replay  
> After the writeback Crash 2, you run fsck, and it finds nothing to repair. Why? Then explain why a second power cut halfway through data-journal replay is harmless.

> [!check]- Answer & Why  
> **fsck** checks relationships among structures. The inode points to block 57, the bitmap marks it used, and the size matches, so the filesystem is **consistent**. No on-disk invariant says block 57 should contain `B`s, so fsck cannot know the file is not **correct**.
>
> **Replay** is idempotent: copying the same complete block images to the same home locations again gives the same result. Recovery can simply start over, provided the journal entry is kept until the home writes are durable.

### Retention Anchors

**Primitives**

- **Data journaling:** data and metadata both go through the journal.
- **Ordered:** only metadata is journaled; data reaches home first.
- **Writeback:** only metadata is journaled; data has no ordering promise.

**Causal edges**

- Data is in the journal → replay can restore it → data is written twice.
- Data is home before commit → a recovered pointer does not lead to unwritten contents.
- No data ordering → a committed pointer can expose stale bytes.
- Overwrite in place → old bytes can be lost before any commit.

**Refuted**

- "Journaled means my contents are safe." Metadata consistency says nothing by itself about contents.
- "Ordered means atomic." It orders data before commit and can still leave torn or mixed overwrites.

**One question to carry:** *When the commit became durable, where were my new bytes guaranteed to be?*
