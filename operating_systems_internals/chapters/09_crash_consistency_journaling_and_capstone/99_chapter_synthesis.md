## Chapter 9 Synthesis: Crash Consistency, Journaling, and Capstone

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["One operation updates several blocks"] --> C{"Crash or power loss mid-update"}
    B["Volatile write cache may reorder writes"] --> C
    C --> D["Any subset of unflushed writes may have landed"]
    D --> E["Records disagree: leak or double ownership"]
    D --> F["Records agree but contents are junk or stale"]
    E --> G["fsck: repairs structure, not contents"]
    F --> H["Invisible to fsck"]
    D -->|"prevented for journaled blocks by"| J["Journal, flush, commit, flush, checkpoint"]
    J --> K["Recovery: replay committed, discard uncommitted"]
    J --> L{"What protects file data?"}
    L -->|"data mode"| M["Data is journaled and written twice"]
    L -->|"ordered mode"| N["Data reaches home before commit"]
    L -->|"writeback mode"| O["No data ordering"]
    O --> F
    M --> P["Application still needs its own commit point"]
    N --> P
    O --> P
    P --> Q["temp file, fsync file, rename, fsync directory"]
    Q --> R["Diagnosis: find the missing ordering point"]
    R --> S["Capstone: trace the causal chain across subsystems"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or meaning of A | Use or meaning of B | Failure if confused |
| --- | --- | --- | --- |
| **Consistent** vs **correct** | Filesystem records agree with each other | Contents are what the application intended | A clean `fsck` is reported as "no data lost" |
| **fsck** vs **journal replay** | Scans records for disagreement and repairs them | Reapplies committed transactions from the log | You expect either one to recover bytes that never became durable |
| **Atomic** vs **durable** | You see the old state or the new one | The new state survives power loss | A `rename` is acknowledged, then the old file reappears |
| **Ordered** vs **writeback** mode | Data is written before the metadata commit | Metadata may commit before the data | Writeback can expose stale bytes after an append |
| **Ordered** vs **data** mode | Cheaper, but an in-place overwrite can be torn or mixed | Journals the contents too, at the cost of writing them twice | You assume ordered mode makes overwrites atomic |
| **`fsync(file)`** vs **`fsync(directory)`** | Makes the file's contents and needed metadata durable | Makes the name change (create, rename) durable | Durable bytes sit under a name that did not survive |
| **Mutex** vs **commit record** | Excludes concurrent threads while running | Tells recovery whether an update completed | A lock disappears in the crash and protects nothing on disk |
| **Process kill** vs **power loss** | Process memory is lost, but the kernel's page cache survives | Unflushed data in RAM and device caches can be lost | Passing a `kill -9` test is taken as proof of durability |

### Interleaved Practice Set

> [!question] Problem 1: One append, three outcomes  
> An append writes a new data block `D`, the inode, and the block bitmap. The application has **not** called `fsync`. State what you can find after recovery, and whether `fsck` would complain, for each case:
>
> - (a) Ordered mode: crash after `D` reaches home, before the commit record is durable.
> - (b) Ordered mode: crash after the commit is durable, before checkpoint.
> - (c) Writeback mode: commit is durable, but `D` never reached home.

> [!check]- Answer & Why
>
> - **(a)** The transaction is discarded. The file has its old size and the bitmap still marks the block free. `fsck` is satisfied. The appended bytes are on the platter or flash but belong to no file, so the append is lost.
> - **(b)** The transaction is replayed. The inode and bitmap take their new values, and `D` was already home. The append survives.
> - **(c)** The transaction is replayed, so the file has its new size and points to an allocated block. That block holds whatever was there before. `fsck` is satisfied, but the contents are wrong.
>
> **Why:** Journaling keeps the inode and bitmap in agreement in all three cases. The mode decides whether that agreed metadata can point at unwritten data. Losing un-`fsync`ed work in (a) is allowed behavior.

> [!question] Problem 2: The saved setting  
> A program writes `config.tmp`, closes it, renames it over `config`, and replies "saved".
>
> - (a) After a power cut, `config` is empty and `fsck` is clean. Explain.
> - (b) A developer adds `fsync` on the temp file before `rename`. What can still go wrong?

> [!check]- Answer & Why
>
> - **(a)** Nothing forced the data to storage before the name change. The metadata could commit first, leaving a valid name over missing data. `close` is not an ordering point. The records agree with each other, so `fsck` has nothing to flag. (ext4's default heuristics narrow this window for replace-by-rename, but your program should not depend on them.)
> - **(b)** The rename itself may not be durable when "saved" is sent. After a power cut, the **old** `config` can come back, possibly with a leftover temp file. Add `fsync` on the directory before replying.
>
> **Why:** The first `fsync` protects the *contents*. The second protects the *name*. The acknowledgement must come after both.

> [!question] Problem 3: Two safe files, one unsafe pair  
> A program replaces `orders.dat` using the full safe sequence, then replaces `index.dat` the same way. The two must match.
>
> - (a) Which (orders, index) version pairs can a crash leave?
> - (b) Why does neither journaling nor `fsck` fix the bad pair?
> - (c) Give one fix.

> [!check]- Answer & Why
>
> - **(a)** (old, old), (new, old), and (new, new). The pair (old, new) is excluded because the first directory `fsync` finishes before the second update starts. **(new, old)** is the bad one.
> - **(b)** Each replacement is a separate, complete operation. The filesystem has no record that the two belong together, and nothing in its own structures disagrees.
> - **(c)** Create a safe shared commit point. For example, write both files under new versioned names and make them and their names durable. Then atomically replace one small manifest that names the pair, using the same safe sequence.
>
> **Why:** Ordering points remove some crash states but do not group two updates into one. A single commit point does.

> [!question] Problem 4: Run the recovery  
> The journal has not been freed and contains, in order:
>
| Transaction | Logged new contents | Valid commit? |
| --- | --- | --- |
| T1 | block 5 = A | Yes (partly checkpointed) |
| T2 | block 5 = B, block 9 = C | Yes |
| T3 | block 9 = D | No |
>
> What are blocks 5 and 9 after recovery? What if power fails again halfway through recovery?

> [!check]- Answer & Why  
> **Block 5 = B and block 9 = C.** Replay T1, then T2, and discard T3.
>
> If recovery is interrupted, run it again from the start. Block 5 may briefly return to A before T2 sets it to B again, but the final result is the same.
>
> **Why:** The log records new *contents*, so applying it repeatedly is harmless. T1 being partly checkpointed does not matter. An entry such as "add 1" would not be safe to repeat this way.

### Novel Transfer Challenge

> [!question] The parcel locker  
> A parcel-locker controller handles each drop-off like this:
>
> 1. Appends a line to `events.log`.
> 2. Truncates `lockers.dat` and rewrites the whole table.
> 3. Texts the pickup code to the recipient.
>
> It never calls `fsync`. After power outages, some recipients hold codes for lockers the table shows as empty, and once `lockers.dat` was zero bytes. `fsck` is clean. The vendor's test runs `kill -9` *after* each drop-off finishes and has passed 1,000 times.
>
> - (a) Explain the two symptoms.
> - (b) Why did the test miss them?
> - (c) Redesign the update and the recovery.
> - (d) How would you show that your fix works?

> [!check]- Answer & Why  
> **(a) Symptoms**
>
> - The text left the machine while the table update was still only in volatile memory. Power loss erased the update but could not recall the message.
> - Truncating destroyed the only complete table before a durable replacement existed.
>
> **(b) The test**  
> A process kill leaves the kernel's page cache intact, so completed writes still reach disk. Killing only after completion also never tests the partial states.
>
> **(c) Redesign**
>
> 1. Treat the log as the source of truth. Append a record with an ID, absolute values ("locker 7: occupied, code 4412"), its length, and a checksum.
> 2. `fsync` the log. If the log was just created, `fsync` its directory too.
> 3. Only then send the text.
> 4. Periodically checkpoint the table: temp file, `fsync`, `rename`, `fsync` directory. Trim the log only after that, and trim it crash-safely.
> 5. On restart, load the table, replay valid records in order, and discard a torn final record.
>
> A crash between steps 2 and 3 leaves a recorded drop-off with no confirmed text. Resending is reasonable because a duplicate with the same code is mostly harmless. The log alone cannot guarantee that a text is sent exactly once. Physical actions such as opening a door should not be blindly repeated on replay; check the locker's state first.
>
> **(d) Evidence**  
> Cut power at many points, including mid-update, and check application rules: every sent code has a recoverable occupied record, and the table always loads. Reproduce the failure first, apply the fix, then remove one `fsync` and see whether the failure can return. A forced VM power-off is useful for losing guest memory, but it does not prove how a physical drive's cache behaves. Passing runs raise confidence without proving every crash state is safe.
>
> **Why:** This is write-ahead journaling rebuilt at the application level. The log is made durable before any effect that depends on it, and recovery is safe to repeat.
