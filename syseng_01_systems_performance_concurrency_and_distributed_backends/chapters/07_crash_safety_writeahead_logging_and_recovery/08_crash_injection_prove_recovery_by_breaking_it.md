## Crash Injection: Prove Recovery by Breaking It

### Advance Organizer

**Goal.** Build a **harness** (a program that runs your code under controlled conditions and judges the result) that stops a store at chosen points, destroys what a crash would destroy, and checks that every acknowledged write survives.

**What you need from before:**

- **Recovery (ch07.it05):** recovery replays the log in order and cuts it at the first invalid record.
- **Snapshots (ch07.it07):** a snapshot saves the state and its covered index through a temp file and atomic rename, after which the log can be truncated.

**When to use this.** Use it whenever code replies "OK" and claims the data will still be there later.

In ch07.it01 you diagnosed a missing `fsync` *after* it had corrupted data. Here you build the test that fails *before* release.

> [!question] Entry Prediction  
> A store calls `write()` and then replies OK. It never calls `fsync`. A test sends it `kill -9` (a signal that ends a process instantly and cannot be caught) 10,000 times at random moments. How many acknowledged writes go missing? What about a power cut?

> [!check]- Answer & Why  
> **`kill -9`: none.** Once `write()` returns, the bytes are in the kernel's page cache. Killing your process leaves the kernel running, so the next process reads those bytes back.
>
> **Power cut: any write not yet flushed to storage can vanish.** The page cache is volatile memory. The test passes 10,000 times and says nothing about this case.

### Conceptual Why + Worked Example

#### Why `kill -9` is only half a test

```mermaid
flowchart LR
    A["Process memory<br/>your buffers"] -->|"write()"| B["Kernel page cache<br/>volatile"]
    B -->|"fsync()"| C["Stable storage"]
    K["Process crash<br/>kill -9"] -.->|erases| A
    P["Power loss"] -.->|erases| A
    P -.->|erases| B
```

`kill -9` does catch some bugs, such as data still sitting in your own user-space buffer. It cannot catch data stranded in the page cache.

#### Three ideas

1. A **kill point** is a named or numbered place in the code where the harness can stop the process. Put one on each side of every step that changes the disk or tells the client something.
2. **Simulated loss of unsynced writes** means that after stopping the process, the harness deletes or damages whatever was never covered by a successful `fsync`. This imitates power loss without cutting power.
3. A **durability invariant check** is a rule, tested after recovery, about what must be true of the data:

| State of a write at the crash | Allowed after recovery |
| --- | --- |
| Acknowledged | Present, with the exact value |
| Started, not acknowledged | Absent, or the exact value |
| Never started | Absent |

#### The plan

```mermaid
flowchart TD
    N["Pick loss mode and kill point n"] --> F["Start a child process running the store"]
    F --> D["Child stops at kill point n"]
    D --> L["Parent destroys unsynced data"]
    L --> R["Recover and check invariant"]
    R --> S["Write again, lose again, recover, check again"]
    S --> N
```

The five code blocks below form one file, `harness.c`, when pasted in order.

#### Step 1: Instrument the store

```c
#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>
#include <sys/wait.h>
#include <unistd.h>

#define CHECK(x) do { if (!(x)) { perror(#x); _exit(2); } } while (0)
#define WAL   "test.wal"
#define NKEYS 16

static int  report_fd = -1;     /* channel to the parent; -1 = none */
static long hits, crash_at;     /* stop at the Nth kill point reached */
typedef struct { char type; long n; } Event;  /* B=begun A=acked S=synced */

static void report(char type, long n) {
    Event e = { type, n };
    if (report_fd < 0) return;
    CHECK(write(report_fd, &e, sizeof e) == sizeof e);
}
static void kill_point(void) {
    if (++hits == crash_at) _exit(99);
}
static long size_of_wal(void) {
    struct stat st;
    CHECK(stat(WAL, &st) == 0);
    return st.st_size;
}
static void sim_fsync(int fd) {
    struct stat st;
    CHECK(fstat(fd, &st) == 0);    /* record size BEFORE the call */
    CHECK(fsync(fd) == 0);         /* failure is fatal */
    report('S', st.st_size);
}
```

**Why `_exit`?** It ends the process on the spot, with no cleanup and no flushing of C library buffers. The page cache is left as `kill -9` would leave it.

**Why report to a parent?** The child's memory disappears when it stops. The parent is the outside observer that remembers what was acknowledged.

**Why record the size before `fsync`?** Only bytes written before the call are sure to be covered by it. Reading the size afterwards could credit bytes that arrived during the flush.

#### Step 2: The store under test

```c
typedef struct { uint32_t lsn, key, val, crc; } Record;
static int wal_fd;
static uint32_t table[NKEYS], next_lsn;      /* value 0 = absent */

static uint32_t crc32(const void *p, size_t len) {
    const unsigned char *b = p;
    uint32_t c = 0xFFFFFFFFu;
    while (len--) {
        c ^= *b++;
        for (int i = 0; i < 8; i++) c = (c >> 1) ^ (0xEDB88320u & -(c & 1u));
    }
    return ~c;
}
static void write_all(int fd, const char *p, size_t n) {
    while (n > 0) {
        ssize_t w = write(fd, p, n);
        CHECK(w > 0);
        p += w; n -= (size_t)w;
    }
}
static size_t read_at(int fd, char *p, size_t n, off_t off) {
    size_t got = 0;
    while (got < n) {                        /* pread: read at an offset */
        ssize_t r = pread(fd, p + got, n - got, off + (off_t)got);
        CHECK(r >= 0);
        if (r == 0) break;
        got += (size_t)r;
    }
    return got;
}
static void store_open(void) {               /* open and recover */
    wal_fd = open(WAL, O_RDWR | O_CREAT, 0644);
    CHECK(wal_fd >= 0);
    int dir = open(".", O_RDONLY);
    CHECK(dir >= 0 && fsync(dir) == 0);      /* make the file's name durable */
    close(dir);
    Record r;
    off_t good = 0;
    next_lsn = 1;
    for (int k = 0; k < NKEYS; k++) table[k] = 0;
    while (read_at(wal_fd, (char *)&r, sizeof r, good) == sizeof r &&
           r.crc == crc32(&r, 12) && r.lsn == next_lsn && r.key < NKEYS) {
        table[r.key] = r.val;
        good += sizeof r;
        next_lsn++;
    }
    kill_point();                            /* crash during recovery */
#ifndef BUG_NO_TRUNCATE
    CHECK(ftruncate(wal_fd, good) == 0);     /* cut the invalid tail */
    CHECK(lseek(wal_fd, good, SEEK_SET) == good);
#else
    CHECK(lseek(wal_fd, 0, SEEK_END) >= 0);  /* planted bug */
#endif
    kill_point();
    sim_fsync(wal_fd);
}
static void store_put(uint32_t key, uint32_t val) {
    Record r = { next_lsn++, key, val, 0 };
    r.crc = crc32(&r, 12);
    const char *b = (const char *)&r;
    kill_point();                  /* nothing written */
    write_all(wal_fd, b, 8);
    kill_point();                  /* half a record */
    write_all(wal_fd, b + 8, 8);
    kill_point();                  /* written, not synced */
#ifndef BUG_NO_FSYNC
    sim_fsync(wal_fd);
#endif
    kill_point();                  /* synced, not acked */
    table[key] = val;
    report('A', key);              /* the acknowledgment */
    kill_point();                  /* acked */
}
```

The record is written in two halves so that a kill point can land *inside* it. The two `BUG_` switches plant known bugs. A harness that has never failed has not shown that it can.

#### Step 3: Run one process lifetime

`fork` creates a child copy of the running process. A `pipe` is a one-way byte channel, and data already sent through it survives the child's death. `waitpid` collects the child's exit code.

```c
typedef struct { char begun[NKEYS], acked[NKEYS]; long synced; } Seen;

/* Returns 1 if the child stopped at a kill point, 0 if it finished. */
static int run_life(int first, int last, long n, Seen *s) {
    int p[2], status;
    CHECK(pipe(p) == 0);
    pid_t pid = fork();
    CHECK(pid >= 0);
    if (pid == 0) {                          /* child: the store */
        close(p[0]);
        report_fd = p[1]; hits = 0; crash_at = n;
        store_open();
        for (int k = first; k <= last; k++) {
            report('B', k);
            store_put(k, 1000 + k);
        }
        _exit(0);
    }
    close(p[1]);                             /* parent: the observer */
    Event e;
    while (read(p[0], &e, sizeof e) == sizeof e) {
        if (e.type == 'B') s->begun[e.n] = 1;
        if (e.type == 'A') s->acked[e.n] = 1;
        if (e.type == 'S') s->synced = e.n;
    }
    close(p[0]);
    CHECK(waitpid(pid, &status, 0) == pid);
    CHECK(WIFEXITED(status));
    int code = WEXITSTATUS(status);
    CHECK(code == 0 || code == 99);
    return code == 99;
}
```

#### Step 4: Destroy, then judge

`truncate` sets a file's length. Cutting removes bytes, and growing a file fills the new space with zeros.

```c
enum { KILL9, DROP, TORN, ZEROS, NMODES };
static const char *mode_name[] = { "kill-9", "drop", "torn", "zeros" };

static void lose(int mode, long synced) {
    long size = size_of_wal();
    if (mode == KILL9 || size <= synced) return;   /* keep page cache */
    long keep = synced;                            /* DROP: all unsynced gone */
    if (mode == TORN) keep += (size - synced + 1) / 2;
    CHECK(truncate(WAL, keep) == 0);
    if (mode == ZEROS) CHECK(truncate(WAL, size) == 0); /* length, no data */
}

static int violates(Seen *s) {
    int bad = 0;
    store_open();                            /* run real recovery */
    for (int k = 1; k < NKEYS; k++) {
        uint32_t want = 1000 + k, got = table[k];
        int ok = s->acked[k] ? got == want
               : s->begun[k] ? got == want || got == 0
               : got == 0;
        if (!ok) bad = 1;
        if (got == want) s->acked[k] = 1;    /* once visible, must stay */
    }
    close(wal_fd);
    return bad;
}
```

The parent can call `store_open` safely because its `crash_at` is 0 and its `report_fd` is -1.

#### Step 5: Sweep every kill point in every mode

```c
int main(void) {
    int total = 0;
    for (int mode = 0; mode < NMODES; mode++) {
        int failed = 0, trials = 0;
        long first_bad = 0;
        for (long n = 1; ; n++) {
            Seen s = {0};
            unlink(WAL);
            if (!run_life(1, 3, n, &s)) break;   /* past the last point */
            trials++;
            lose(mode, s.synced);
            int bad = violates(&s);
            s.synced = size_of_wal();            /* recovery just synced */
            run_life(8, 8, 0, &s);               /* second life */
            lose(mode, s.synced);
            bad |= violates(&s);
            if (bad) { failed++; if (!first_bad) first_bad = n; }
        }
        printf("%-7s %2d/%d trials failed", mode_name[mode], failed, trials);
        if (failed) printf(" (first at kill point %ld)", first_bad);
        printf("\n");
        total += failed;
    }
    return total != 0;
}
```

**Why a second life?** A recovered store must still be able to keep new promises. If it appends after leftover garbage, the *next* recovery stops at the garbage and loses the new write.

#### Read the results

Compile with `gcc -Wall -Wextra -O2 harness.c -o h`, adding `-DBUG_NO_FSYNC` or `-DBUG_NO_TRUNCATE` to plant a bug. Failed trials out of 17, on Linux:

| Loss mode | Correct store | No `fsync` | No truncation |
| --- | --- | --- | --- |
| `kill-9` | 0 | **0** | 3 |
| `drop` | 0 | 17 | **0** |
| `torn` | 0 | 17 | 6 |
| `zeros` | 0 | 17 | 6 |

- **`kill-9` passes the store with no `fsync`.** A process-crash test does not cover power loss.
- **`drop` misses the truncation bug**, because it removes the very garbage that triggers it. Run every mode, since each one explores a different leftover disk state.
- **No `fsync` fails even at kill point 1.** The first life acknowledged nothing, but the second life acknowledged key 8 and then lost it.

### Faded Example

Now extend the harness to snapshots. Assume recovery loads `snap`, skips log records at or below its covered index, and replays the rest.

Renaming changes the *directory*, which needs its own `fsync`. So `sim_rename` keeps the old snapshot reachable in case the harness must undo the rename. `link` gives an existing file a second name.

```c
static void sim_rename(void) {
    unlink("snap.old");
    int had_old = link("snap", "snap.old") == 0;
    CHECK(rename("snap.tmp", "snap") == 0);
    report('R', had_old);                 /* rename not yet durable */
}

static void snapshot(void) {
    /* open snap.tmp as fd; write state, covered index and CRC */
    kill_point();
    /* BLANK 1 */                                   kill_point();
    sim_rename();                                   kill_point();
    /* BLANK 2 */                                   kill_point();
    CHECK(ftruncate(wal_fd, 0) == 0);               kill_point();
    CHECK(lseek(wal_fd, 0, SEEK_SET) == 0);
    sim_fsync(wal_fd);                              kill_point();
}
```

The harness must now track a synced length **per file**, so each `S` event needs a file tag.

> [!question] Fill the gaps
>
> 1. What goes in Blank 1?
> 2. What goes in Blank 2?
> 3. At simulated power loss, a rename is still not durable. What should `lose()` do to the rename, and what to the log truncation?
> 4. If you omit Blank 2, which kill point first fails in `drop` mode? Why does `kill-9` mode never fail there?

> [!check]- Answer & Why
>
> 1. **A tracked `fsync` of `snap.tmp`.** Without it, the name `snap` can survive a power cut while its contents do not.
> 2. **A tracked `fsync` of the directory**, which reports that the rename is now durable. The new snapshot's name must be safe before you destroy the log that could rebuild it.
> 3. **Undo the rename but keep the truncation.** Restore `snap.old` over `snap`, or remove `snap` if there was no old one. The two operations are not guaranteed to reach storage in program order, so the harness picks the worst allowed combination.
> 4. **The kill point right after `ftruncate`.** The log is empty and the old snapshot is back, so acknowledged writes are gone. Before the truncation, the intact log still covers them. In `kill-9` mode the kernel survives and still shows the new name, so nothing is lost.

### Boundary Conditions & Failure Modes

| Limit | What slips through | What to do |
| --- | --- | --- |
| A file call bypasses the `sim_` functions | The harness has a wrong picture of what is durable | Route every durability-related call through the layer |
| The loss model takes too little | Deleting the directory `fsync` in `store_open` changes no result, because the harness never removes a new file's name | Model each kind of loss you claim to survive |
| Only four leftover disk states | A later unsynced block survives while an earlier one is lost | Add a mode that punches holes |
| Kill points only where you put them | Untested gaps between steps | Surround every disk change and every reply |
| Multiple threads | "The 7th hit" is a different place on each run | Crash at a *named* point and force the thread order |
| `fsync` never fails in the test | The error path is never run | Make `sim_fsync` inject a failure and check that the store stops acknowledging |
| Hardware or filesystem ignores a flush | No harness at this level can see it | Test the real stack separately |

With overwrites, the three-row invariant table is not enough. For one client writing sequentially, let $a$ be the number of writes acknowledged and $s$ the number started. The recovered state must equal the result of the first $m$ writes, for some $m$ with:

$$
a \le m \le s
$$

For testing below your own wrappers, Linux offers `dm-log-writes`, which records writes to a block device so they can be replayed up to a chosen point.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the group commit that passes the sweep  
> After a convoy-dissolving refactor like the one in ch03.it07, `fsync` now runs outside the lock. Writers append under `mu`, then wait until `durable_lsn` reaches their record's number. This is the syncer thread:
>
> 
>
```c
pthread_mutex_lock(&mu);
for (;;) {
    while (written_lsn == durable_lsn)
        pthread_cond_wait(&have_work, &mu);
    pthread_mutex_unlock(&mu);
    sim_fsync(wal_fd);
    pthread_mutex_lock(&mu);
    durable_lsn = written_lsn;
    pthread_cond_broadcast(&durable_cv);
}
```
>
> A sweep with one writer reports zero failures in all modes.
>
> 1. What is the bug?
> 2. Why did the sweep miss it?
> 3. Design a test that fails reliably.
> 4. Fix it.

> [!check]- Answer & Why
>
> 1. `written_lsn` is read **after** the flush. A record appended during the `fsync` is marked durable although the call may not have covered it.
> 2. With one writer, nothing is appended while that writer waits, so the value before and after the flush is the same.
> 3. Start writer A. Add a one-time gate inside `sim_fsync`, after `fstat` and before `fsync`, that waits until writer B has appended. Let B receive its acknowledgment, stop at a named kill point right after it, and use `drop` mode. B's record lies beyond the recorded synced length, so it disappears and the check fails. The gate must fire only once, or the fixed code will hang waiting for a third writer.
> 4. Capture `target = written_lsn` while holding `mu`, before unlocking. After the flush, set `durable_lsn = target`. B then waits for the next `fsync`.

> [!question] Transfer: the upload service  
> An image service handles each upload in this order: write the bytes to a new file in `blobs/`, append `{file name, length, CRC}` to the log, `fsync` the log, reply OK. It has passed 5,000 `kill -9` trials. State the invariant, find what is missing, and say what your loss simulator must newly track.

> [!check]- Answer & Why  
> **Invariant:** every acknowledged upload exists with matching length and CRC. Every log record that survives recovery points to a complete file.
>
> **Missing:** `fsync` of the blob file (its contents), then `fsync` of `blobs/` (its name). Both must finish **before** the log record is appended. Otherwise a durable record can point to a missing or empty file.
>
> **Simulator:** a synced length for every blob, plus the set of files created since the last `fsync` of `blobs/`. At power loss, cut unsynced contents and remove names that are not yet durable.
>
> **Why `kill -9` passed:** the page cache held both the contents and the names throughout.

### Retention Anchors

**Decision triggers**

- Code says "OK" about stored data: write the invariant, then place kill points.
- You add or move a `write`, `fsync`, `rename` or `truncate`: rerun the sweep.
- You move `fsync` outside a lock: force an append during the flush.

**Invariants**

- Acknowledged means it survives every crash type you claim to handle.
- Credit a flush only with what was written before the call began.
- Recovered state must stay correct through the *next* crash too.

**Error traps**

- "It survived `kill -9`" shows nothing about power loss.
- A passing harness is evidence only if a planted bug makes it fail.
- A passing sweep covers only the kill points, loss modes and thread orders it actually ran.
