## Unaided Build: A Crash-Safe Key-Value Store

### Advance Organizer

**Goal.** Start from a blank file and build a key-value store (`SET`, `GET`, `DEL` over TCP) that keeps its promises when it is killed or loses power. Then prove it with a test that tries to break it.

**What you bring.**

- **Reactor (ch06.it04):** one thread waits for ready sockets and keeps a small state machine for each connection.
- **Group commit (ch07.it06):** one `fdatasync` (the call that forces a file's data to stable storage) covers many waiting writes.
- **Crash injection (ch07.it08):** you kill the program on purpose at chosen points and check what recovery rebuilds.

**When this procedure applies.** Use it when a server says "OK, saved" and someone will rely on that answer. A cache that may forget everything on restart does not need it.

**Assumed setup.** Linux, C, one machine, one disk, and a data set that fits in memory.

**The route:** state the promise → make the log recoverable → order the write path → check capacity → attack it.

---

> [!question] Entry Prediction  
> This handler appends to a log, and restart code reads the log back.
>
> 
>
```c
void handle_set(struct conn *c, struct req *q) {
    write(log_fd, q->raw, q->len);    /* append to log */
    table_put(q->key, q->val);
    reply(c, "OK");
}
```
>
> Which of these tests does it pass?
>
> 1. `SET a 1`, shut down cleanly, restart, `GET a`.
> 2. `kill -9` during 10,000 writes, restart, check every write that got `OK`.
> 3. Cut the power during the same load.

> [!check]- Answer & Why  
> **Test 1 passes. Test 2 will usually pass. Test 3 can fail.**
>
> `write()` copies bytes into the **page cache**, the kernel's in-memory copy of file data. A killed process does not take the kernel's memory with it, so tests 1 and 2 read the bytes back. Power loss erases that memory, including writes already answered `OK`.
>
> The handler also ignores partial writes and errors, has no checksum to detect a half-written record, and does disk work on the event loop.
>
> **A clean restart, or even `kill -9`, does not show that a store is crash-safe.**

---

### Conceptual Why + Worked Example

#### Step 1: Write the promise before the code

A **durability contract** is a short written statement of what the store guarantees to a client, which failures the guarantee covers, and what it does not guarantee. Without one, "crash-safe" cannot be tested, because nothing says which outcome is wrong.

Put this at the top of your file:

| Clause | Promise |
| --- | --- |
| **C1 Kept** | After `OK`, recovery shows that write, or a later write to the same key. |
| **C2 Stable reads** | `GET` never returns a value that a covered crash can erase. |
| **C3 Whole** | Recovery never shows a partial or invented value. |
| **C4 Unanswered** | A write with no `OK` yet may be present or absent, but only as a whole. |
| **Covered** | Process crash, operating system crash, power loss. |
| **Assumed** | The disk really persists data when a flush succeeds, and synced data does not rot. |

**Why C2 matters.** Suppose Ana writes `x=5`, Ben reads `5`, and then the power fails before the flush. If `x` returns to `4`, Ben has seen a value that never survived. C2 forces one design rule: **update the in-memory table only after the record is durable.**

This is the write-ahead rule from ch07.it03, stated as something a client can observe.

#### Step 2: Make records that recovery can judge

Each log record looks like this on disk:

```text
| len: 4 | crc: 4 | lsn: 8 | op: 1 | klen: 2 | vlen: 4 | key | value |
          covers → └──────────────── body (len bytes) ──────────────┘
```

The **LSN** (log sequence number) counts records: 1, 2, 3. The **CRC** is a checksum that detects damaged bytes. Integers are written in the machine's own byte order, so the files are not portable between unlike machines.

```c
#define MAX_KEY   256
#define MAX_VAL   4096
#define MAX_CONNS 1024
#define BODY_HDR  15                      /* lsn + op + klen + vlen */
#define MAX_BODY  (BODY_HDR + MAX_KEY + MAX_VAL)
#define MAX_REC   (8 + MAX_BODY)
#define BATCH_CAP (MAX_CONNS * MAX_REC)   /* about 4.5 MB */

struct rec {
    uint64_t lsn; uint8_t op; uint16_t klen; uint32_t vlen;
    uint8_t key[MAX_KEY], val[MAX_VAL];
};

/* 1 = got all n bytes, 0 = file ended first. An I/O error is fatal. */
static int pread_full(int fd, void *p, size_t n, off_t off) {
    while (n > 0) {
        ssize_t got = pread(fd, p, n, off);
        if (got < 0 && errno == EINTR) continue;
        if (got < 0) die("pread");        /* an error is NOT a torn tail */
        if (got == 0) return 0;
        p = (char *)p + got; n -= got; off += got;
    }
    return 1;
}

/* 1 = valid record, 0 = incomplete or damaged bytes */
static int read_record(int fd, off_t off, struct rec *r) {
    uint32_t h[2];                        /* len, crc */
    uint8_t b[MAX_BODY];
    if (!pread_full(fd, h, 8, off)) return 0;
    if (h[0] < BODY_HDR || h[0] > MAX_BODY) return 0;  /* rejects zeros */
    if (!pread_full(fd, b, h[0], off + 8)) return 0;
    if ((uint32_t)crc32(0, b, h[0]) != h[1]) return 0; /* zlib */
    memcpy(&r->lsn, b, 8);       r->op = b[8];
    memcpy(&r->klen, b + 9, 2);  memcpy(&r->vlen, b + 11, 4);
    if (r->klen > MAX_KEY || r->vlen > MAX_VAL ||
        BODY_HDR + r->klen + r->vlen != h[0]) return 0;
    memcpy(r->key, b + BODY_HDR, r->klen);
    memcpy(r->val, b + BODY_HDR + r->klen, r->vlen);
    return 1;
}
```

**Why the lower bound on `len`?** A crash can leave a tail full of zeros. The CRC of zero bytes is zero, so `len=0, crc=0` would pass the checksum.

#### Step 3: Recover, then make what you recovered durable

```c
static void log_sync(int fd) {
    if (fdatasync(fd) < 0) die("fdatasync");   /* never retry and carry on */
    note_synced_size(fd);   /* test builds: save file size to synced.len */
}

static void recover(void) {
    uint64_t covered = snapshot_load();   /* 0 for now; see Faded Example */
    uint64_t last = 0;
    off_t off = 0;
    struct rec r;
    while (read_record(log_fd, off, &r)) {
        if (last && r.lsn != last + 1) die("LSN gap");
        if (!last && r.lsn > covered + 1) die("records missing");
        if (r.lsn > covered) table_apply(&r);
        last = r.lsn;
        off += 8 + BODY_HDR + r.klen + r.vlen;
    }
    kill_point("recover_before_truncate");
    if (ftruncate(log_fd, off) < 0) die("ftruncate");
    log_sync(log_fd);                     /* see explanation below */
    next_lsn = (last > covered ? last : covered) + 1;
}
```

| Line | Reason |
| --- | --- |
| Stop at the first invalid record | A crash during an append leaves a **torn tail**, a half-written end. |
| `ftruncate` | New records must not land after garbage, where the next replay would never reach them. |
| `log_sync` after replay | After a process crash, replayed bytes may exist **only in the page cache**. Serving them and then losing power would break C2. |
| `die` on an LSN gap | A valid record with the wrong number signals a bug or lost data, so guessing is unsafe. |

Startup order: open the log with `O_RDWR | O_CREAT | O_APPEND`, `fsync` the directory (so the file's name is durable), call `recover()`, start the log thread, and **only then** listen for clients.

#### Step 4: Order the live write path

`fdatasync` blocks. On the event loop it would stall every connection, including pure reads, so it runs on a separate **log thread**.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Event loop
    participant T as Log thread
    participant D as Disk
    C->>L: SET k v
    L->>T: add record with lsn n to batch
    Note over L: pause this connection, serve others
    T->>D: write batch, then fdatasync
    D-->>T: success
    T->>L: durable_lsn = n, write to wake pipe
    Note over L: apply to table
    L-->>C: OK
```

The loop fills one batch buffer while the log thread flushes the other.

```c
struct batch { uint8_t bytes[BATCH_CAP]; size_t used; uint64_t last_lsn; };
static struct batch bufs[2], *pend = &bufs[0], *spare = &bufs[1];
static pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  cv = PTHREAD_COND_INITIALIZER;
static _Atomic uint64_t durable_lsn;      /* start at next_lsn - 1 */

static void log_append(const struct rec *r) {       /* loop thread */
    pthread_mutex_lock(&mu);      /* short: at most one small record */
    uint8_t *out = pend->bytes + pend->used, *b = out + 8;
    uint32_t len = BODY_HDR + r->klen + r->vlen;
    assert(pend->used + 8 + len <= BATCH_CAP);
    memcpy(b, &r->lsn, 8);      b[8] = r->op;
    memcpy(b + 9, &r->klen, 2); memcpy(b + 11, &r->vlen, 4);
    memcpy(b + BODY_HDR, r->key, r->klen);
    memcpy(b + BODY_HDR + r->klen, r->val, r->vlen);
    uint32_t crc = crc32(0, b, len);
    memcpy(out, &len, 4);       memcpy(out + 4, &crc, 4);
    pend->used += 8 + len;
    pend->last_lsn = r->lsn;
    pthread_cond_signal(&cv);
    pthread_mutex_unlock(&mu);
}

static void *log_thread(void *arg) {
    for (;;) {
        pthread_mutex_lock(&mu);
        while (pend->used == 0) pthread_cond_wait(&cv, &mu);
        struct batch *b = pend; pend = spare; spare = b;
        pthread_mutex_unlock(&mu);          /* slow work is outside */

        write_all(log_fd, b->bytes, b->used);   /* loops; dies on error */
        kill_point("before_sync");
        log_sync(log_fd);
        kill_point("after_sync");
        atomic_store_explicit(&durable_lsn, b->last_lsn,
                              memory_order_release);
        b->used = 0;
        (void)!write(wake_wr, "x", 1);  /* nonblocking; full pipe is fine */
    }
}
```

#### Step 5: Connect it to the reactor

A connection with a pending write is **suspended**: it parses nothing more until that write is durable. This keeps its replies in order, so a later `GET` on the same connection sees its own `SET`.

It also bounds the backlog. At most `MAX_CONNS` writes can be pending, so the batch buffer cannot overflow. Extra connections are rejected at `accept`, and a fast sender is slowed by TCP flow control while its connection is paused.

```c
/* Each struct conn holds: struct rec pend; int slot, waiting, dead. */
static int waitq[MAX_CONNS];              /* slots in LSN order */
static unsigned head, tail;

static void parse_buffered(struct conn *c) {
    struct req q;
    while (!c->waiting && !c->dead && next_frame(c, &q)) on_frame(c, &q);
}

static void on_frame(struct conn *c, const struct req *q) {
    if (q->klen > MAX_KEY || q->vlen > MAX_VAL) { reply_err(c); return; }
    if (q->op == OP_GET) { reply_value(c, table_get(q)); return; }
    fill_rec(&c->pend, q, next_lsn++);    /* copy op, key, value */
    log_append(&c->pend);
    waitq[tail++ % MAX_CONNS] = c->slot;
    c->waiting = 1;                       /* no reply yet */
    pause_reads(c);
}

static void on_wake(void) {
    drain_pipe(wake_rd);                  /* drain BEFORE loading */
    uint64_t d = atomic_load_explicit(&durable_lsn, memory_order_acquire);
    while (head != tail) {
        struct conn *c = &conns[waitq[head % MAX_CONNS]];
        if (c->pend.lsn > d) break;
        head++;
        table_apply(&c->pend);            /* readers see it only now */
        c->waiting = 0;
        if (c->dead) { free_slot(c); continue; }
        reply_ok(c);
        kill_point("after_reply");
        resume_reads(c);                  /* no-op if reply closed it */
        parse_buffered(c);                /* frames may already be waiting */
    }
}
```

Three traps are handled here:

- **Drain, then load.** In the reverse order, you can consume a wake-up for progress you have not seen, and waiters hang.
- **A client disconnects while waiting.** Close the socket and set `dead`, but keep the slot until the write is durable. Freeing it early breaks the `MAX_CONNS` bound and could send `OK` to a newcomer.
- **Buffered requests.** The socket may never signal "readable" for bytes you already read, so parse them yourself.

#### Step 6: Check capacity with L = λ × W

Assume, for illustration, that each flush takes 2 ms. One flush per write caps you near **500 writes/s**.

With group commit and 200 connections writing back to back, a write typically waits for the flush in progress and then its own, so W ≈ 4 ms. With L = 200 writes in the system:

$$
\lambda = \frac{L}{W} = \frac{200}{0.004\ \text{s}} = 50{,}000\ \text{writes/s}
$$

This is an estimate that ignores CPU and network time. Measure it under load. The gain comes from sharing flushes, not from adding log threads.

#### Step 7: Attack it

A **recovery acceptance test** is an automated pass/fail test that loads the store, crashes it, restarts it, and checks every clause of the contract. It passes only with zero violations.

**The ledger.** The test program, which is never killed, gives each client its own 100 keys and writes rising sequence numbers. For each key it records:

- `s`: highest number **sent**
- `a`: highest number answered **OK**
- `r`: highest number any `GET` **returned**

After restart, the recovered number `v` must satisfy:

$$
\max(a, r) \le v \le s
$$

A key may be absent only if `a` and `r` are both empty. Fill each value with a pattern derived from its number, so a mixed or cut value is detectable.

**Two crash modes.**

1. **Process crash:** `SIGKILL` only.
2. **Simulated power loss:** `SIGKILL`, then cut the log back toward `synced.len` (never extend it). Keep a random part of the unsynced bytes to create torn tails.

```c
static void kill_point(const char *name) {      /* test builds only */
    static int hits;
    const char *at = getenv("KILL_AT"), *n = getenv("KILL_NTH");
    if (at && !strcmp(at, name) && ++hits == (n ? atoi(n) : 1))
        raise(SIGKILL);
}
```

**Negative controls: prove the test can fail.** Break the store on purpose, one change at a time.

| Deliberate bug | Round that must report a violation |
| --- | --- |
| Send `OK` right after `log_append` | Power loss at `before_sync` |
| Apply to the table before the flush | Power loss with readers running and a test-only 20 ms delay before the sync |
| Delete `log_sync` in `recover()` | Kill at `before_sync`, restart, read, then power loss before any new write |

If a broken build passes, the test has a hole. A test that has never failed has not yet shown that it can detect anything.

---

### Faded Example: Shrink the Log with a Snapshot

The log grows without limit. At startup, after `recover()` and before listening, compact it if it exceeds `COMPACT_BYTES` (set this tiny in tests). A **snapshot** is a saved copy of the whole table, labelled with the last LSN it includes.

> [!question] Fill blanks 1 to 5
>
> 
>
```c
static void compact(void) {
    int fd = open("snapshot.tmp", O_WRONLY | O_CREAT | O_TRUNC, 0600);
    uint64_t covered = /* (1) */;
    write_table(fd, covered);          /* entries plus a CRC */
    /* (2) */
    close(fd);
    kill_point("snap_before_rename");
    if (rename("snapshot.tmp", "snapshot") < 0) die("rename");
    kill_point("snap_before_dirsync");
    /* (3) */
    kill_point("snap_before_trunc");
    /* (4) */
}
```
>
> (5) In `recover()`, which condition on `r.lsn` decides whether to apply a record, and why does it matter after a crash at `snap_before_trunc`?
>
> Also decide: what should startup do with a leftover `snapshot.tmp`, and with a `snapshot` whose CRC is wrong?

> [!check]- Answer & Why
>
> 1. `next_lsn - 1`. No writes are pending at startup, so the table holds exactly the records up to that number.
> 2. `if (fsync(fd) < 0) die("fsync");` The contents must be durable **before** the new name points to them.
> 3. `if (fsync(dir_fd) < 0) die("fsync dir");` The rename is a directory change, and it needs its own flush.
> 4. `if (ftruncate(log_fd, 0) < 0) die("ftruncate"); log_sync(log_fd);` Delete the old history only after its replacement is durable.
> 5. `r.lsn > covered`. After that crash, the new snapshot and the old log both exist. The condition skips records that the snapshot already includes.
>
> **Leftover `.tmp`:** ignore it and let the next compaction overwrite it. It was never published.
>
> **Bad snapshot CRC:** refuse to start. Unlike a torn log tail, this file was synced before it was published, so damage means a broken assumption. Starting empty would silently break C1.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| `write` or `fdatasync` fails, including a full disk | Durability of the batch is unknown | Exit without sending `OK`. |
| Restart after a failed flush on Linux | The page cache can show data that never reached disk, and a later flush may report success | Investigate the storage before trusting the files. A restart alone is not a repair. |
| Damage in the middle of old, synced records | Replay truncates there and drops answered writes | Outside this contract. A CRC detects damage but cannot repair it. |
| Disk ignores flush requests | C1 fails despite correct code | Verify the hardware's guarantees. |
| Simulated power loss | It does not model lost renames or directory entries, or every reordering of disk blocks | Review each directory `fsync` by hand. |
| One connection sends many writes | Its rate is capped near 1/W | Use more connections, or design ordered in-flight writes with a new memory bound. |
| Log grows between restarts | Disk use and recovery time rise | Online compaction needs its own design and kill points. |
| Disk is destroyed | The only copy is gone | No single-disk design covers this. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unaided build  
> Close this unit. From an empty file, plus your own ch06.it04 reactor, deliver:
>
> - the written durability contract;
> - `SET`, `GET` and `DEL` with group commit;
> - recovery and compaction;
> - the recovery acceptance test.
>
> Then run a 3x overload spike (the ch05.it09 drill) while injecting crashes. State your pass criteria **before** you run it.

> [!check]- Answer & Why  
> Your build passes only if all of these hold:
>
| Criterion | Why it matters |
| --- | --- |
| Zero ledger violations at every kill point, in both crash modes, over many rounds with varied `KILL_NTH` | One lucky run covers one timing. |
| Random-time kills also pass | Named points cover only the gaps you thought of. |
| Repeated crashes on the same data directory pass | Recovery itself can be interrupted. |
| Deleted keys stay deleted after `OK`, across compaction | A `SET`-only ledger never tests `DEL`, so add a separate check. |
| Every negative control fails | This shows the test can detect the bug. |
| Under 3x load, memory stays flat and extra connections are rejected | Bounds must hold when arrivals exceed flush capacity. |
| `GET` latency does not rise by a full flush time whenever writes run | Such a rise suggests the loop is blocking on the disk. Confirm with off-CPU profiling. |
>
> After a round, the checker sets `a = v` as the new baseline and keeps counting from `s + 1`.

> [!question] 2. Transfer: add `INCR key`  
> A teammate implements `INCR` as follows: read the number from the table, add 1, log the result as a `SET`, and reply after the flush. The loop is single-threaded, so they say no race is possible. Two connections send `INCR k` when `k=5`. What happens, and how do you fix it?

> [!check]- Answer & Why  
> **Both can log `k=6`, so one increment is lost even though both clients get `OK`.**
>
> The table changes only after durability. The first `INCR` is suspended, and the second still reads `5`. This is a read-modify-write split by a suspension point. One thread prevents simultaneous instructions, but not this interleaving.
>
> **Fix:** keep a second view of each key's **newest logged value**. Writes calculate from that view and update it at once. `GET` still reads only the durable table. Log the result (`6`, then `7`), so replaying a record twice gives the same value. Rebuild the view during recovery, and have `SET` and `DEL` update it too. It needs extra entries only for pending writes, which are bounded.
>
> **Reply detail:** store each result with its pending record so that each client receives its own number.
>
> **Alternative:** log "add 1" and calculate when applying, in LSN order. That can be correct, but it depends on every record being applied exactly once relative to the snapshot, so it is more fragile.
>
> **Test change:** have many clients increment one shared key. The recovered value must be at least the number of `OK` replies and at most the number of requests sent, starting from zero.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "OK" sent to a client | Which failure could still erase this? |
| An in-memory update | Could a reader see it before it is durable? |
| A file created or renamed | Where is the directory `fsync`? |
| Old data about to be deleted | Is its replacement already durable? |
| A wait in the middle of an operation | What can change before it resumes? |
| A crash test that passes | Which broken build does it catch? |

**Invariants**

- Log durable → apply → reply.
- Every answered write is in a durable snapshot or a durable log.
- Delete old state only after new state is durable.
- Pending work has a fixed bound.

**Common traps**

- Treating `write()` as saved.
- Treating a clean restart or `kill -9` as a power-loss test.
- Treating a read error as a torn tail.
- Serving replayed data before it is durable.
- Running `fdatasync` on the event loop.

**In one sentence:** write the promise, make each line of code serve a clause of it, and then try hard to prove the promise false.
