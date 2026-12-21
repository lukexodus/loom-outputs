## Unaided Crash-Consistency Diagnosis

### Advance Organizer

**Where you are:** Chapter 9, the last stretch before the capstone. Three earlier skills combine here:

- **Tracing I/O (ch08.it04):** `strace` shows what the application asked for, and the block-layer trace shows what actually reached the device.
- **fsck (ch09.it02):** it repairs *structure* (inodes, bitmaps, directories). It cannot tell whether your *data* is right.
- **Crash-safe updates (ch09.it05):** the recipe is write a temp file, `fsync` it, `rename` it over the old name, then `fsync` the directory.

**Problem solved:** After a crash, a file is wrong but the system boots cleanly. You have excerpts from several layers, and your job is to find which "A must be durable before B" promise nothing enforced.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **jbd2** | The journaling layer used by ext4 (it stands for "journaling block device, version 2"). It groups metadata changes into numbered **transactions** and writes each to a log area on disk. |
| **Ordering point** | A moment when the system forces everything issued earlier to be durable before anything later begins. `fsync` and a journal commit with a cache flush are ordering points. |
| **Missing ordering point** | Two writes whose order correctness depends on, with nothing between them that forces that order. |

A third piece, **recovery log evidence**, is introduced after the first trace.

> [!question] Entry Prediction  
> A program writes a new `app.cfg.tmp`, calls `close`, calls `rename("app.cfg.tmp", "app.cfg")`, and exits normally. One second later the power fails. On reboot the kernel prints "recovery complete" and `fsck` reports the filesystem clean. Predict what `app.cfg` contains. Is "clean" enough to tell you?

> [!check]- Answer & Why  
> "Clean" is not enough. The possible outcomes are the old contents, the new contents, or an *empty or wrong-content file under the new name*. Journal recovery guarantees that the *metadata* (names, sizes, block pointers) is consistent. It does not guarantee that the *data blocks* were written before the rename became durable. The program never asked for that ordering, so the third outcome is possible. The rest of this unit teaches you to tell which outcome you are in from the traces.

---

### Concrete-to-Abstract Model

**Evidence conventions.** The excerpts below are *constructed teaching examples*, not captures from a real machine. The tracepoint names (`jbd2_start_commit`, `jbd2_commit_logging`, `jbd2_end_commit`) are real kernel tracepoints. Their exact field layout varies by kernel version, so [Unverified] for your kernel; list yours under `/sys/kernel/tracing/events/jbd2/`. Block lines are simplified.

**Grounded case: the config saver.** The mount is `data=writeback`. In this mode the journal records metadata only, and it does *not* tie data writes to the commit.

```text
# strace (application)
t=0.000100 openat(AT_FDCWD, "app.cfg.tmp", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
t=0.000180 write(3, "mode=fast\nretries=5\n...", 4096) = 4096
t=0.000210 close(3)                                  = 0
t=0.000260 rename("app.cfg.tmp", "app.cfg")          = 0
t=0.000300 exit_group(0)

# journal + block trace (kernel), ms after t=0
+0.4   jbd2_start_commit    transaction 812
+0.6   jbd2_commit_logging  transaction 812
+0.9   block_rq_issue  W  journal area  (log blocks + commit record)
+1.4   block_rq_complete    journal area  then cache flush
+1.6   jbd2_end_commit      transaction 812
...    (no block_rq_issue to the data sector of app.cfg.tmp appears)
+3200  trace ends (power lost; collector was on another machine)
```

Look at the strace lines first. No `fsync` appears anywhere. In the kernel trace, `jbd2_end_commit` for transaction 812 happens, but no write to the file's data block ever precedes it. The data is still sitting in the page cache.

**Recovery log evidence** is what the machine says at the next mount. It tells you which transactions the log held in complete form, and what recovery did with them:

```text
EXT4-fs (sda1): recovery complete
EXT4-fs (sda1): mounted filesystem with writeback data mode
fsck: /dev/sda1: clean
$ stat app.cfg    →  Size: 0
```

Transaction 812 has a durable commit record, so recovery *replays* it. Replay makes the rename real, so `app.cfg` is now the name of an inode whose data was never written.

---

### Structural Diagram

```mermaid
sequenceDiagram
  participant App as Application
  participant J as jbd2 journal
  participant D as Device (volatile write cache)
  App->>App: 1 write() puts data in page cache only
  App->>J: 2 rename() joins running transaction 812
  J->>D: 3 log blocks + commit record
  D-->>J: 4 flush completes (jbd2_end_commit)
  Note over App,D: Nothing forces step 1 to reach the device before step 4
  Note over D: Crash after 4: rename survives, data does not
```

**Crash states for this case** (this is the ch09.it01 enumeration, applied to one trace):

| Crash lands... | On disk after recovery | Verdict |
| --- | --- | --- |
| Before 812's commit record is durable | Old `app.cfg`, old data | Safe (old version) |
| After 812 is durable, before the data write | `app.cfg` names an inode with no data | **Broken** |
| After the data write | New name, new data | Safe (new version) |

The trace places us in row 2. Row 2 is only possible because nothing orders the data before the commit, which is the missing ordering point.

**Invariant (the thing to hunt for):** If the application's correctness needs "data durable, *then* name durable," some ordering point must separate them. For the device, that point is a flush (ch08.it01). For the application, it is `fsync` on the data file before the rename.

**Boundary:** The recovery log and the post-reboot state show *after* recovery. They no longer show the crash state itself. To reconstruct what happened before the crash you need the pre-crash traces, and those must have survived. Here they did only because a separate machine collected them.

---

### Worked → Faded Practice + Misconception Repair

**Worked example: a four-step diagnosis procedure**

1. **State the invariant the application needs.** Here, `app.cfg` is always entirely old or entirely new.
2. **Find the pair of writes that must be ordered.** Here, the data of `app.cfg.tmp`, then the rename that publishes the name.
3. **Check the ordering evidence.** In the strace, look for `fsync` between `write` and `rename`. In the kernel trace, look for a data-sector `block_rq_issue` that completes *before* the relevant `jbd2_end_commit`. Neither exists, so the ordering point is missing.
4. **Check what recovery tells you, and what it cannot.** The log shows 812 was replayed, which is consistent with the broken row. The log does not show the program's intent.

**Fix:** insert the ordering point.

```c
write(fd, buf, 4096);
fsync(fd);                       // data durable BEFORE the name changes
close(fd);
rename("app.cfg.tmp", "app.cfg");
int dfd = open(".", O_RDONLY);
fsync(dfd);                      // the rename itself durable
```

Some filesystems add their own heuristics for rename-replacement. Do not rely on them, because POSIX promises no durable ordering here without `fsync`.

**Misconception repair: "A clean remount means the application's data is intact."**

The clean remount is true and still tells you nothing about the data. Journal recovery guarantees a *consistent* filesystem (ch09.it02's "consistent versus correct"). Here the filesystem was perfectly consistent: a valid name pointing to a valid, empty file. It was not *correct* for the application. The exact symptom depends on the filesystem's allocation behavior. It may be size 0, or full size with stale bytes, but the cause class is the same.

**Faded example:** the fix is half applied.

```text
# strace
t=0.000180 write(3, "...", 4096)            = 4096
t=0.000250 fsync(3)                         = 0
t=0.000290 close(3)                         = 0
t=0.000300 rename("app.cfg.tmp","app.cfg")  = 0
t=0.000320 write(1, "saved\n", 6)           = 6      # acknowledgement to the client

# kernel trace, ms
+0.5     jbd2_start_commit  transaction 900
+1.2     jbd2_end_commit    transaction 900     # forced by fsync
+5000.4  jbd2_start_commit  transaction 901
+5000.9  trace ends (power lost)

# recovery log (constructed)
transactions 899, 900: commit record valid, replayed
transaction 901: no commit record, discarded
$ ls → app.cfg  app.cfg.tmp        # app.cfg has OLD contents
```

Steps 1 and 2 are done for you. The invariant is "after the client sees `saved`, the new config survives a crash." The pair to order is the rename and the acknowledgement.

> [!question] Faded Step (steps 3 and 4)  
> (3) Which transaction holds the rename, and why was it not forced durable by the `fsync(3)`? (4) What does the recovery log let you conclude, and what is the missing ordering point?

> [!check]- Answer & Why  
> (3) The rename ran at t=0.000300, *after* `fsync(3)` had already returned and transaction 900 had committed. So the rename joined the *next* running transaction, 901. `fsync` on the file only forces what was pending when it was called. (4) The recovery log shows 901 had no commit record and was discarded, so the rename never became durable. That explains why `app.cfg` is old and `app.cfg.tmp` is left over. The missing ordering point is `fsync` on the *directory* after the rename and *before* the `saved` acknowledgement. The client was told "saved" while the rename was still undurable.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A different program appends records to `events.log` and then updates a small `commit.ptr` file, which holds the offset up to which `events.log` is valid. The mount is `data=writeback`. After a crash, recovery is clean, but the reader trusts `commit.ptr` and reads garbage from the end of `events.log`.
>
> 
>
```text
# strace
t=1.000100 write(4, "<record 77, 200 bytes>", 200)  = 200    # events.log
t=1.000150 pwrite64(5, "\x00\x00...\xc8", 8, 0)       = 8      # commit.ptr = 200
t=1.000190 fsync(5)                                   = 0
t=1.000230 write(1, "ack 77\n", 7)                    = 7

# kernel trace, ms
+1.3  jbd2_start_commit    transaction 40
+2.1  block_rq_issue  W  commit.ptr data sector   (completes +2.4)
+2.9  jbd2_end_commit      transaction 40
(no write to the events.log data sector before the trace ends at +50)

# recovery log
transaction 40: commit record valid, replayed
$ stat events.log → Size: 0     $ cat commit.ptr → 200
```
>
> (a) Name the two writes that needed ordering. (b) Cite the exact evidence of the missing ordering point. (c) State the minimal fix. (d) What can the recovery log *not* tell you here?

> [!check]- Answer & Why  
> **(a)** The `events.log` data (the record) had to be durable *before* `commit.ptr` was durable. The pointer promises "bytes up to 200 are valid."
>
> **(b)** `fsync(5)` is the only `fsync` in the strace, and it is on the pointer file. The kernel trace shows `commit.ptr`'s data sector written and transaction 40 ended, but no write to `events.log`'s data sector. In `data=writeback` mode the journal does not drag the log's data along with the commit. After recovery the pointer says 200 while the log has size 0, so the pointer outran the data it vouches for.
>
> **(c)** Call `fsync(4)` on `events.log` *before* writing the pointer, then write and `fsync` the pointer, and only then send the acknowledgement. Relying on `data=ordered` instead would mean depending on a mount option, not on an ordering the application can state or check.
>
> **(d)** The recovery log shows that transaction 40 was replayed. It does not show the application's intent, and it does not show the pre-crash timing of events. It is also silent about data that was never journaled. Only the pre-crash traces, correlated with the invariant, expose the missing ordering point.

---

### Retention Anchors

**Core primitives**

- **Ordering point:** a forced "earlier is durable before later" boundary. `fsync` and a journal commit with a flush are the two you can see in traces.
- **jbd2 events:** `jbd2_start_commit` (N begins), `jbd2_commit_logging` (log and commit record being written), `jbd2_end_commit` (N is durable if the device honors flushes).
- **Recovery log evidence:** which transactions had valid commit records and were replayed, and which were discarded.

**Causal edges**

- No `fsync` between data and publish step → the journal can commit the publishing metadata first → crash leaves a valid name over missing data.
- `fsync(file)` forces what is pending *now*, so a later rename lands in a later transaction. This is why the directory needs its own `fsync` before any acknowledgement.
- Clean `fsck` → structurally consistent. It does *not* imply application-correct.

**Boundary conditions**

- Post-recovery evidence may no longer show the crash state. Pre-crash traces must have been collected somewhere that survives the crash.
- The exact symptom (size 0 versus wrong contents) depends on the filesystem and mount mode. The diagnosis method does not.
- Tracepoint field layouts and recovery-message wording vary by kernel version [Unverified for your kernel].
