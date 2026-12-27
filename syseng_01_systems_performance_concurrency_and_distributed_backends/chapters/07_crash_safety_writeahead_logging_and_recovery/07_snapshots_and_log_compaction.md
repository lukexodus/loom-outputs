## Snapshots and Log Compaction

> **[Inference] This label covers the whole unit, because parts of it are reasoned rather than directly tested.** File-system rules are cited from Linux manual pages. The C code was compiled and run on Linux, but not against real power loss. Crash outcomes are reasoned from those rules, and the traces and workload numbers are made up for teaching.

### Advance Organizer

**Goal.** Shrink a write-ahead log safely, so that a crash at any step recovers the same state.

**Two refreshers you need:**

- **The durability path (ch07.it02):** syncing a file protects its contents, while creating or renaming its *name* also requires syncing the directory.
- **Recovery (ch07.it05):** read log records in order, check each CRC, cut off the invalid tail, and replay the rest.

**The problem.** A log only grows. In ch02.it01 you read a memory trace that climbed until the process was OOM-killed. A log has the same shape, but it fills the disk and makes every restart slower.

Assume 20,000 records per second, 32 bytes each, and replay at 2,000,000 records per second:

| Log age | Records | Log size | Replay time |
| --- | --- | --- | --- |
| 10 minutes | 12 million | 384 MB | 6 s |
| 1 day | 1,728 million | about 55 GB | 864 s (about 14 min) |

**The idea.** Save the current state to a file (a **snapshot**), then delete the log records that the file already includes (**log compaction**).

**When to use this.** Use it when a service rebuilds its state from a log, and the log is much larger than the state or restarts take too long.

**Our path:**

1. **Covered index:** we need it first, because without it you cannot know which records a snapshot includes.
2. **Safe publishing:** next, the snapshot must survive a crash.
3. **Safe truncation:** only then may you delete anything.

> [!question] Entry Prediction  
> The disk holds a snapshot with balance 50 (made from records 1 to 5). The log holds records 6 and 7, each adding 10. This code takes a new snapshot:
>
> 
>
```c
int fd = open("snapshot", O_WRONLY | O_TRUNC);  /* empties the old file */
write_all(fd, &snap, sizeof snap);
fsync(fd);
ftruncate(logfd, 0);
```
>
> The machine loses power just after `open`. What can recovery find? Would faster code fix it?

> [!check]- Answer & Why  
> The snapshot can be empty or partial. The log holds only records 6 and 7. The balance built from records 1 to 5 now exists nowhere on disk.
>
> Faster code makes the dangerous interval **shorter**, but the interval still exists. The flaw is the order: the only good copy is destroyed before its replacement is safe.

---

### Conceptual Why + Worked Example

#### Concept 1: the snapshot covered index

Recall that every record has a **log sequence number** (LSN): 1, 2, 3, and so on.

The **covered index** $S$ is the LSN of the last record whose effect is inside the snapshot. It is stored **inside the snapshot file**.

Each record below means "add 10 to account 0":

```text
snapshot:  covered S=5, balance=50
log:       1  2  3  4  5  6  7
           └── skip ──┘  └apply┘
result:    50 + 10 + 10 = 70
```

The recovery rule is: load the snapshot, skip records with `lsn <= S`, and apply the rest.

Without $S$, replaying all seven records on top of 50 gives 120. The correct answer is 70.

> [!question] Checkpoint 1  
> A snapshot has $S = 900$. The log holds records 850 to 910. Which records are applied, and how many?

> [!check]- Answer & Why  
> Records 901 to 910 are applied, which is 10 records. Records 850 to 900 are already inside the snapshot, so applying them again would count them twice.

#### Concept 2: temp file, then atomic rename

Never write over the good snapshot. Write a **temporary (temp) file** beside it, then rename the temp file to the real name.

Think of a file name as a label stuck on a box. You fill a new box while the label stays on the old one. Then you move the label.

**Atomic** means there is no visible halfway state. On Linux, when a rename replaces an existing file, other processes never find the target name missing. [manpages.debian.org](https://manpages.debian.org/testing/manpages-dev/renameat2.2.en.html)

**Where the analogy breaks:** moving a real label is permanent. A rename may still exist only in memory.

That statement about rename describes what running processes see. It does not promise that the data reached disk. Two separate syncs are needed:

| What must survive | Call | If you skip it |
| --- | --- | --- |
| New file's **contents** | `fsync(tmp_fd)` before rename | The real name may point to an incomplete file |
| Name **change** | `fsync(dir_fd)` after rename | The old file may reappear under that name |

The manual says that syncing a file does not necessarily persist its directory entry, so the directory needs its own `fsync`. [man.archlinux.org](https://man.archlinux.org/man/fsync.2.en.txt)

[Unverified] I cannot verify that rename is all-or-nothing across power loss on every file system. This procedure assumes it, so confirm it for the file system you deploy on.

> [!question] Checkpoint 2  
> A teammate says: "`rename` is atomic, so the new snapshot is durable once it returns." Name the two things still missing.

> [!check]- Answer & Why
>
> 1. The temp file's contents must be synced **before** the rename.
> 2. The directory must be synced **after** the rename.
>
> "Atomic" answers "can anyone see half a swap?" "Durable" answers "will it still be there after power loss?" These are different questions.

#### Concept 3: safe log truncation

**Truncation** here means removing records from the log. The rule is:

> Delete a record only if its `lsn <= S`, where $S$ belongs to a snapshot that is **already durably published**.

"Durably published" means both syncs from Concept 2 have succeeded.

We start with the simplest version: **appends are paused** for the whole compaction. Every log record is then covered, so the whole log can be emptied.

```mermaid
flowchart TD
    A["Start: snapshot S=5, log 6 to 7"] --> B["1. Write snapshot.tmp"]
    B --> C["2. fsync snapshot.tmp"]
    C --> D["3. Rename over snapshot"]
    D --> E["4. fsync directory"]
    E --> F["5. Truncate log"]
    F --> G["6. fsync log"]
    B -. "crash here" .-> R1["Old snapshot + full log = 70"]
    C -. "crash here" .-> R1
    D -. "crash here" .-> R2["Old or new snapshot + full log = 70"]
    E -. "crash here" .-> R3["New snapshot = 70"]
    F -. "crash here" .-> R3
    G -. "crash here" .-> R3
```

#### Complete worked example

The state is four account balances. These helpers come from skills you already have:

- `write_all` finishes partial writes and returns -1 on error.
- `pread_full` finishes partial reads and exits on a read error.
- `crc32_of` computes the checksum, and `die` prints the error and exits.
- `append` writes a record with `last_lsn + 1`, calls `fdatasync`, then applies it.

```c
#define NACC 4
#define MAGIC 0x31504e53u   /* marks "this is a snapshot file" */

struct rec  { uint64_t lsn; int64_t delta; uint32_t acct; uint32_t crc; };
struct snap { uint64_t magic; uint64_t covered; int64_t bal[NACC]; uint64_t crc; };
struct db   { int dirfd, logfd; uint64_t last_lsn; int64_t bal[NACC]; };

static int publish_snapshot(struct db *db, uint64_t covered, const int64_t *bal) {
    /* S and the balances go under ONE checksum */
    struct snap s = { .magic = MAGIC, .covered = covered };
    memcpy(s.bal, bal, sizeof s.bal);
    s.crc = crc32_of(&s, offsetof(struct snap, crc));

    /* same directory as the target; the old snapshot is untouched */
    int fd = openat(db->dirfd, "snapshot.tmp",
                    O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) return -1;
    if (write_all(fd, &s, sizeof s) < 0) {          /* e.g. disk full: give up */
        close(fd);
        unlinkat(db->dirfd, "snapshot.tmp", 0);
        return -1;
    }
    if (fsync(fd) < 0) die("fsync snapshot.tmp");   /* contents first */
    close(fd);
    if (renameat(db->dirfd, "snapshot.tmp",
                 db->dirfd, "snapshot") < 0) return -1;   /* swap the name */
    if (fsync(db->dirfd) < 0) die("fsync dir");     /* make the swap durable */
    return 0;
}

/* Caller holds the append lock for the whole call. */
static int compact(struct db *db) {
    if (publish_snapshot(db, db->last_lsn, db->bal) < 0)
        return -1;                        /* not published: keep the log */
    if (ftruncate(db->logfd, 0) < 0) return -1;
    if (fsync(db->logfd) < 0) die("fsync log");  /* settle before new appends */
    return 0;
}

static void recover(struct db *db, const char *dir) {
    memset(db, 0, sizeof *db);
    db->dirfd = open(dir, O_RDONLY | O_DIRECTORY);
    if (db->dirfd < 0) die("open dir");
    unlinkat(db->dirfd, "snapshot.tmp", 0);   /* leftovers are never trusted */
    unlinkat(db->dirfd, "log.tmp", 0);        /* used in the faded example */

    int fd = openat(db->dirfd, "snapshot", O_RDONLY);
    if (fd >= 0) {
        struct snap s;
        if (pread_full(fd, &s, sizeof s, 0) != sizeof s || s.magic != MAGIC ||
            s.crc != crc32_of(&s, offsetof(struct snap, crc))) {
            fprintf(stderr, "bad snapshot: refusing to start\n");
            exit(2);                /* never silently start from zero */
        }
        close(fd);
        db->last_lsn = s.covered;   /* numbering continues after S */
        memcpy(db->bal, s.bal, sizeof db->bal);
    } else if (errno != ENOENT) die("open snapshot");

    uint64_t covered = db->last_lsn;
    db->logfd = openat(db->dirfd, "log", O_RDWR | O_CREAT | O_APPEND, 0644);
    if (db->logfd < 0) die("open log");
    if (fsync(db->dirfd) < 0) die("fsync dir");  /* settle names we just saw */

    off_t good = 0;
    struct rec r;
    while (pread_full(db->logfd, &r, sizeof r, good) == sizeof r) {
        if (r.crc != crc32_of(&r, offsetof(struct rec, crc)) || r.acct >= NACC)
            break;                              /* invalid tail */
        if (r.lsn > covered) {                  /* skip covered records */
            if (r.lsn != db->last_lsn + 1) {
                fprintf(stderr, "gap in log\n");
                exit(2);
            }
            db->bal[r.acct] += r.delta;
            db->last_lsn = r.lsn;
        }
        good += sizeof r;
    }
    if (ftruncate(db->logfd, good) < 0 || fsync(db->logfd) < 0) die("trim tail");
}
```

#### Why every crash position is safe

[Inference] Starting from snapshot $S=5$ plus records 6 and 7, each position should recover balance 70:

| Crash happens after | `snapshot` can be | Log can hold | Why the result is 70 |
| --- | --- | --- | --- |
| Writing temp | old | 6, 7 | Temp is ignored |
| Syncing temp | old | 6, 7 | Temp is ignored |
| Rename | old or new | 6, 7 | Old: replay both. New: skip both |
| Directory sync | new | 6, 7 | Both are skipped |
| Log truncate | new | nothing, or leftovers | Leftovers are covered |
| Log sync | new | nothing | Snapshot has everything |

The pattern is that **at every moment, disk holds a complete recipe for the state**: an old snapshot plus enough log, or a new snapshot.

---

### Faded Example: appends keep arriving

Pausing appends during two or more syncs stalls every writer. You already know the fix pattern: copy under the lock, then do slow work outside it.

But now this can happen:

| Time | Compaction thread | Writer thread | Log |
| --- | --- | --- | --- |
| t1 | Locks, copies balance 70 and $S=7$, unlocks |  | 6, 7 |
| t2 | Writes the snapshot | Appends record 8, acknowledges it | 6, 7, 8 |
| t3 | Empties the whole log |  | nothing |

Record 8 is acknowledged but lost. You must keep the **suffix**, meaning the records with `lsn > S`. Apply the same safe-publish pattern to the log itself.

> [!question] Fill the four blanks
>
> 
>
```c
/* Caller holds the append lock.
   The snapshot covering S is already durably published. */
static void trim_log(struct db *db, uint64_t S) {
    int nfd = openat(db->dirfd, "log.tmp",
                     O_RDWR | O_CREAT | O_TRUNC | O_APPEND, 0644);
    if (nfd < 0) die("open log.tmp");
    struct rec r;
    for (off_t off = 0;
         pread_full(db->logfd, &r, sizeof r, off) == sizeof r;
         off += sizeof r)
        if (____(1)____ && write_all(nfd, &r, sizeof r) < 0) die("write");
    ____(2)____;    /* protect the new contents */
    if (renameat(db->dirfd, "log.tmp", db->dirfd, "log") < 0) die("rename");
    ____(3)____;    /* protect the name change */
    ____(4)____;    /* where must future appends go? */
}
```

> [!check]- Answer & Why
>
> 1. `r.lsn > S`. These records exist only in the log, so they must be kept.
> 2. `if (fsync(nfd) < 0) die("fsync log.tmp")`. Otherwise the name `log` could point to incomplete contents.
> 3. `if (fsync(db->dirfd) < 0) die("fsync dir")`. Otherwise a later append could go into a file whose new name is not yet durable.
> 4. `close(db->logfd); db->logfd = nfd;`. The old descriptor still refers to the **old, replaced file**. Appends there would disappear from the log that recovery opens.
>
> The calling code is:
>
> 
>
```c
lock();   S = db->last_lsn; memcpy(copy, db->bal, sizeof copy);  unlock();
if (publish_snapshot(db, S, copy) == 0) {    /* slow part, no lock */
    lock();  trim_log(db, S);  unlock();     /* appends wait here */
}
```
>
> The balances and $S$ must be copied in the **same critical section**. Otherwise $S$ can disagree with the data.

---

### Boundary Conditions & Failure Modes

| Trap | What breaks | Defense |
| --- | --- | --- |
| Restarting LSNs at 1 after truncation | New records have `lsn <= S` and are skipped | Continue from $S$ when the log is empty |
| `ftruncate` on a log opened without `O_APPEND` | The file position stays put, leaving a zero-filled gap that recovery treats as invalid | Open the log with `O_APPEND` |
| Temp file on another mounted file system | Rename does not work across mount points | Create it in the same directory |
| Disk full while writing | The snapshot is incomplete | Abort and keep the old snapshot and log |
| `fsync` fails | You cannot trust what reached disk | Treat it as fatal |
| Two compactions at once | Both write the same temp file | Allow only one at a time |
| Published snapshot later becomes corrupt | The deleted records cannot rebuild it | Keep older snapshots **and** the log since them [manpages.debian.org](https://manpages.debian.org/unstable/manpages-dev/renameat.2.en.html) |

#### The memory trap (back to ch02.it01)

Copying a large state for the snapshot costs memory. Suppose the state is 4 GB and the process limit is 6 GB:

```text
time   resident memory   event
0 s    4.1 GB            steady
1 s    4.1 GB            malloc of 4 GB copy (virtual memory jumps)
2 s    5.2 GB            memcpy touches new pages
3 s    6.0 GB            OOM kill
```

This is not a leak, but it still kills the process. After restart, the old snapshot and log remain usable. If every compaction attempt dies this way, though, the log keeps growing.

Budget memory for the copy, or pause writers and write directly from live state. The second choice saves memory but adds a stall.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: find every fault  
> Appends are paused. The log was opened **without** `O_APPEND`.
>
> 
>
```c
int fd = openat(dirfd, "snapshot.tmp", O_WRONLY|O_CREAT|O_TRUNC, 0644);
write_all(fd, &s, sizeof s);
close(fd);
renameat(dirfd, "snapshot.tmp", dirfd, "snapshot");
ftruncate(logfd, 0);
```
>
> For each fault, say what goes wrong. Then write the correct order.

> [!check]- Answer & Why
>
> 1. **Temp contents are not synced.** After power loss, `snapshot` may name an incomplete file.
> 2. **The directory is not synced before truncation.** The old snapshot may reappear beside an empty log, losing the records between them.
> 3. **Errors are ignored.** A disk-full write could publish a partial file and then delete the log.
> 4. **No `O_APPEND`.** The next write lands at the old position. Recovery sees zeros first, rejects them, and cuts off the later records.
>
> Correct order, checking every call: write temp → sync temp → rename → sync directory → truncate log → sync log. Also open the log with `O_APPEND`.

> [!question] Transfer: a search indexer  
> An indexer reads an event log. It saves two files: `index` (the search data) and `position` (the last event included). It adds word counts, so applying an event twice gives wrong results. It replaces each file safely with its own rename.
>
> Is this crash-safe? How would you fix it? When may old events be deleted?

> [!check]- Answer & Why  
> **No.** Each rename is atomic on its own, but the pair is not.
>
> - If `index` is published first and a crash follows, the old position makes some events count twice.
> - If `position` is published first, some events are skipped and lost from the index.
>
> **Fix:** store the position inside the `index` file and publish both with **one** rename. The position is the covered index under another name.
>
> Delete events only up to the position in a durably published index, and only if no other reader still needs them.

---

### Retention Anchors

**Decision triggers**

- A log is filling the disk or slowing restarts: take a snapshot and compact.
- A file must be replaced safely: use a temp file and rename.
- Data and "how far I got" must agree: put them in one file.

**Invariant**

> Disk always holds a durable snapshot covering $S$, plus every acknowledged record after $S$. Before the first snapshot, $S = 0$.

**Order to remember**

> **Write → sync file → rename → sync directory → delete covered log.**

**Common error traps**

- "I overwrite it very quickly." A short unsafe interval is still unsafe.
- "Rename makes it durable." Sync the contents before it and the directory after it.
- "The snapshot exists, so empty the log." Keep every record above $S$.
- "I replaced the log file." Switch to the new file descriptor too.

**Next:** *Crash Injection: Prove Recovery by Breaking It* puts this ordering to the test.
