## Chapter 7 Synthesis: Crash Safety: Write-Ahead Logging and Recovery

This chapter protects one promise: **once you say "OK", a crash you claim to handle must not take the data back.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["write() leaves data in the volatile page cache"] -->|"power loss before writeback"| B["Acknowledged but lost write"]
    B -->|"prevented by"| C["Durability path: fsync the file and its directory"]
    C --> D["Write-ahead rule: log durable, then apply, then reply"]
    D -->|"log must be readable after a crash"| E["Record frame: length, CRC, LSN"]
    E -->|"lets startup judge each record"| F["Recovery: truncate a torn tail or refuse, then replay"]
    D -->|"one fsync per record is slow"| G["Group commit: seal, sync, release"]
    G -->|"changes what an unfinished tail can look like"| F
    D -->|"log grows without limit"| H["Snapshot and compaction"]
    H -->|"recovery starts from the snapshot"| F
    F --> I["Crash injection: kill points, loss models, planted bugs"]
    G --> I
    H --> I
    I --> J["Unaided build: crash-safe key-value store"]
```

### Side-by-Side Discrimination Table

| A vs B | A | B | Failure if you confuse them |
| --- | --- | --- | --- |
| **Process crash** vs **power loss** | Page cache survives | Page cache is erased | A `kill -9` test is taken as proof of power safety |
| **`fflush`** vs **`fsync`** | Moves data from your process to the kernel | Asks for data to reach stable storage | You reply "OK" while data is still in RAM |
| **File `fsync`** vs **directory `fsync`** | Protects the file's contents | Protects names created, renamed or removed | The data is saved, but its name is missing |
| **Durable** vs **visible** | Survives the failures you handle | Can be read by someone | A reader sees a value that later vanishes |
| **Appended LSN** vs **durable LSN** | Highest record written | Highest record known to be synced | A reply is released too early |
| **CRC** vs **LSN** | Tests whether the bytes are damaged | Tests whether the record is in the right position | An intact but stale or out-of-order record is accepted |
| **Torn tail** vs **mid-log damage** | Explainable by an unfinished append: truncate and sync | Not explainable that way: refuse and preserve | Good records are erased, or junk is skipped |
| **Torn tail** vs **read error** | The bytes show an incomplete write | You could not read the bytes at all | A temporary I/O fault causes permanent truncation |
| **Group commit** vs **delayed sync** | Replies wait for the covering sync | Replies go out before the sync | Acknowledged writes are lost in the delay window |
| **Snapshot** vs **compaction** | Saves state through LSN $S$ | Removes log records up to $S$ | Records are deleted before their replacement is durable |

### Interleaved Practice Set

Try each one before opening the answer. Say which **failure** you are defending against before you pick a fix.

> [!question] 1. The eager counter  
> One dedicated sync thread runs this loop. Other threads append records under lock `m`, then wait until `durable_lsn` reaches their LSN.
>
> 
>
```
fsync(log_fd)            # error handling: abort on failure
lock(m)
durable_lsn = last_appended_lsn
wake_waiters(durable_lsn)
unlock(m)
```
>
> The team's `kill -9` test passes every time. Give a timeline that loses an acknowledged write, fix the loop, and explain why the test missed it.

> [!check]- Answer & Why  
> **Timeline:**
>
> 1. LSN 7 is appended.
> 2. `fsync` starts.
> 3. LSN 8 is appended while the sync is running.
> 4. `fsync` returns, and the loop sets `durable_lsn = 8`.
> 5. The client for LSN 8 receives "OK".
> 6. Power fails. LSN 8 may be gone, because nothing guaranteed that this sync covered it.
>
> **Fix:** capture the target **before** the sync.
>
> 
>
```
lock(m); target = last_appended_lsn; unlock(m)
fsync(log_fd)            # abort on failure
lock(m); durable_lsn = target; wake_waiters(durable_lsn); unlock(m)
```
>
> **Why the test missed it:** `kill -9` leaves the page cache intact, so LSN 8 still reaches the file. You need a test that discards unsynced bytes and also forces an append *during* the flush.

> [!question] 2. Same bytes, two writers  
> Recovery reads this log: LSN 40 good, LSN 41 good, LSN 42 **bad CRC**, LSN 43 intact, end of file. Assume the record boundaries are correct.
>
> What should recovery do if the writer:
>
> - (a) writes and syncs one record before writing the next?
> - (b) uses group commit, writing many separately framed records before one sync?

> [!check]- Answer & Why  
> **(a) Refuse to start and preserve the file.** LSN 43 could only be written after the sync for 42 succeeded. So 42 was once durable and may have been acknowledged. This is damage, not an unfinished append.
>
> **(b) The file alone cannot settle it.** There are two possible histories:
>
> - 42 and 43 were in the same unsynced batch, and power loss preserved 43 but not all of 42. Neither was acknowledged.
> - 42 was synced and acknowledged, then damaged later.
>
> Without more information, refuse and preserve. Truncating risks erasing acknowledged data.
>
> **A design fix:** frame each whole batch as one record with one length and one CRC, and finish syncing it before writing the next. An interrupted batch is then a single bad frame at the tail. The length bound and the recovery rule must use the maximum **batch** size.
>
> **Lesson:** a change to the writer can invalidate a rule in the reader.

> [!question] 3. The tidy compactor  
> A snapshot covers $S = 500$. While it was being written, records 501–507 were appended and acknowledged.
>
> 
>
```
write snapshot.tmp
fsync snapshot.tmp
rename snapshot.tmp -> snapshot
truncate log to length 0
fsync directory
```
>
> Find two ways this loses data. Then say what LSN the next record should get after a correct compaction and restart, even if no records remain above $S$.

> [!check]- Answer & Why  
> **Loss 1:** truncating the whole log removes records 501–507, which the snapshot does not cover. This happens even without a crash, once the server restarts.
>
> **Loss 2:** the log is destroyed before the rename is known to be durable. After a power cut you could find the **old** snapshot together with an empty log.
>
> **Safe order:**
>
> 1. Write the temp snapshot and sync it.
> 2. Rename it into place and sync the directory.
> 3. Build a new log holding every record above 500, and sync it.
> 4. Rename it over the old log and sync the directory.
> 5. Switch appends to the new file descriptor.
>
> Appends must not slip into the old log during steps 3–5. Holding the append lock for the swap is the simplest approach.
>
> **Next LSN:** if 507 is the last record, the next is 508. If nothing remains above $S$, it is **501**. The snapshot must therefore store $S$, because an empty log cannot tell you where to continue.

> [!question] 4. Faster, but at what price?  
> One `fsync` takes 5 ms. The server syncs once per record.
>
> - (a) What is the approximate throughput ceiling?
> - (b) With group commit, 50 clients each send one request and wait for the reply before sending another. What changes? What if there is only 1 client?
> - (c) A teammate suggests replying immediately and syncing every 100 ms. Is this the same optimization?

> [!check]- Answer & Why  
> **(a)** About $1 / 0.005 = 200$ writes per second.
>
> **(b)** Many records can now share one sync. If all 50 joined every batch and nothing else cost time, the ceiling would be $50 / 0.005 = 10{,}000$ writes per second. Real batches may be smaller. If the clients split into two alternating groups of 25, the figure is about 5,000.
>
> With 1 client there is nothing to share, so the ceiling stays near 200. Each reply still waits at least one sync.
>
> **(c)** No. It changes the promise. Acknowledged writes from roughly the last 100 ms, plus the time the sync takes, can be lost at power failure. Group commit shares the wait; it does not skip it. If delayed sync is acceptable for a product, "OK" must be documented as "accepted", not "durable".

### Novel Transfer Challenge

> [!question] The photo vault  
> A photo service stores image files in a directory and keeps an index log. Re-uploading a photo ID replaces the old image. The handler does this:
>
> 
>
```
write image bytes over photos/<id>.jpg
append "PUT <id>" to index.log
fsync index.log
reply "201 Created"
```
>
> 1. Describe what a client could lose.
> 2. The images are too large to put in the log. Design a safe order of operations.
> 3. What should recovery do with a file that no record mentions? With a record whose file is missing?
> 4. How would you show that your test can catch a mistake?

> [!check]- Answer & Why  
> **1. What can be lost.** The log is durable, but the image was never synced. After a power cut the index can point to a missing, partial or empty image. During a re-upload, overwriting in place can also destroy the **old** acknowledged photo before the new one is safe.
>
> **2. Safe order.** Never overwrite. Give each version a new file name.
>
> 1. Write the image to a new, unique file.
> 2. `fsync` the file.
> 3. `fsync` the `photos` directory.
> 4. Append a record mapping the ID to that file name, with its size and checksum.
> 5. `fsync` the log.
> 6. Update the in-memory index so readers can see the new version.
> 7. Reply "201".
> 8. Delete the old version once no reader still needs it.
>
> The durable log record is the **commit point**: before it, the old photo is current; after it, the new one is. A temp file and rename may help organize unfinished uploads, but with a unique name the log record already controls visibility. If you rename, sync the directory afterwards.
>
> **3. Recovery.**
>
> - **Unreferenced file:** usually an interrupted upload or a replaced version. Delete it only after the log has been recovered successfully and synced, and before new uploads begin. If recovery refuses the log, delete nothing.
> - **Referenced file missing:** first replay all records, since a later one may have replaced that version. If the *current* version is missing or fails its checksum, the invariant is broken. Refuse or quarantine and raise an alarm. Do not silently skip it.
>
> **4. Testing the test.** Place kill points between all the steps, including old-file deletion. Use a loss model that discards unsynced file data **and** unsynced names. Check that every acknowledged upload is intact, and that an unacknowledged re-upload leaves either the complete old version or the complete new one. Then remove step 2 or step 3 on purpose. The harness must fail; if it still passes, it has not tested that guarantee.
>
> **The transferable idea:** when two pieces of state cannot live in one file, make the large one durable first, then commit a durable reference to it.
