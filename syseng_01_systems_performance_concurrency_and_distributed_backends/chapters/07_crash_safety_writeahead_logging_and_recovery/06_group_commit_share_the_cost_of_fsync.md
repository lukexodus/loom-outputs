## Group Commit: Share the Cost of fsync

### Advance Organizer

**Goal.** Predict a log's throughput from its sync time and batch size. Then build a log writer that releases each acknowledgment only after a shared sync has covered that record.

**What you already have**

- **Write-ahead rule (ch07.it03):** append the redo record and make it durable *before* you acknowledge.
- **Bounded blocking queue (ch05.it04):** a mutex, condition variables and predicate re-check loops let threads sleep safely until something changes.
- **Little's Law (ch05.it02):** $L = \lambda \times W$, so items in the system equal arrival rate times time in the system.
- **Offload pools (ch06.it07):** a blocking call runs off the event loop, and a completion wakes the loop.

**Use this procedure when** many requests are in flight, each needs a durable log record, and profiling shows that time goes to waiting on `fdatasync`.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Batched fsync** (group commit) | One sync call makes many records durable together. |
| **Commit waiters** | Requests whose records are appended but not yet covered by a finished sync. |
| **Durability latency vs throughput** | How long *one* request waits to become durable, versus how many become durable *per second*. |

Assumed setting: Linux, C, one log file opened for appending.

---

### The Slow Server

This server is **safe but slow**:

```c
pthread_mutex_lock(&log_mu);
write_all(log_fd, rec, len);
if (fdatasync(log_fd) != 0) die("fdatasync");
pthread_mutex_unlock(&log_mu);
reply_ok(client);
```

An illustrative syscall trace (the `<…>` value is time spent inside the call):

```text
[tid 4101] write(5, ..., 128) = 128   <0.000011>
[tid 4101] fdatasync(5)       = 0     <0.005004>
[tid 4107] write(5, ..., 128) = 128   <0.000012>
[tid 4107] fdatasync(5)       = 0     <0.004991>
```

> [!question] Entry Prediction  
> One thread completes about 200 requests per second. You raise the server to 64 threads, each handling one request at a time, with a new request always waiting. Predict the throughput and the average time per request. What will an off-CPU profile show?

> [!check]- Answer & Why  
> **Throughput stays at or below about 200/s.** The mutex is held across a 5 ms sync, so only one record can be made durable every 5 ms. This is the lock-bound ceiling from ch03.it02: $1 / 0.005 = 200$ per second.
>
> **Average time rises to about 320 ms.** By Little's Law, $W = L / \lambda = 64 / 200 = 0.32$ s.
>
> **The profile shows a convoy:** about 63 threads blocked in `pthread_mutex_lock` and one blocked in `fdatasync`, with the CPU mostly idle. Extra threads only lengthen the line.

---

### Conceptual Why + Worked Example

#### Why sharing a sync works

For small records, most of the cost of a sync is **per call**, not per byte: the program waits for the storage device to confirm that the data is stable. Syncing 50 small records therefore takes about as long as syncing one. This is the batching idea from ch02.it06: pay a fixed cost once and spread it over many items.

The procedure has three steps, repeated by **one log writer thread**:

1. **Seal:** take everything appended so far and note the highest LSN (log sequence number) taken.
2. **Sync:** write that batch and call `fdatasync`, *without holding the lock*.
3. **Release:** record that everything up to the noted LSN is durable, then wake the waiters.

Records that arrive during step 2 form the next batch. No timer is needed.

===MERMAID_DIAGRAM=== below shows three requests sharing two syncs.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant B as Thread B
    participant C as Thread C
    participant W as Log writer
    participant D as Disk
    A->>W: append LSN 1, then sleep
    W->>D: seal up to 1, write and sync
    B->>W: append LSN 2, then sleep
    C->>W: append LSN 3, then sleep
    D-->>W: sync returned
    W-->>A: durable up to 1, reply OK
    W->>D: seal up to 3, write and sync
    D-->>W: sync returned
    W-->>B: durable up to 3, reply OK
    W-->>C: durable up to 3, reply OK
```

#### Worked example, part 1: shared state and the commit waiter

`durable_lsn` is a **high-water mark**: one number meaning "every record up to here is on stable storage."

```c
#define CAP (64 * 1024)   /* limit on bytes waiting for the next sync */
#define HDR 16            /* record header: length, CRC, LSN */

static pthread_mutex_t mu      = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  work    = PTHREAD_COND_INITIALIZER; /* writer sleeps     */
static pthread_cond_t  space   = PTHREAD_COND_INITIALIZER; /* buffer was full   */
static pthread_cond_t  durable = PTHREAD_COND_INITIALIZER; /* commit waiters    */
static char     buf_a[CAP], buf_b[CAP];
static char    *active = buf_a, *spare = buf_b;
static size_t   used;
static uint64_t last_lsn, durable_lsn;
static int      log_fd;

/* Your record encoder: writes HDR + n bytes at dst, including the CRC. */
void rec_encode(char *dst, uint64_t lsn, const void *data, uint32_t n);

uint64_t log_commit(const void *data, uint32_t n) {
    if (n > CAP - HDR) return 0;          /* could never fit: reject */
    pthread_mutex_lock(&mu);
    while (used + HDR + n > CAP)          /* bounded: producers block */
        pthread_cond_wait(&space, &mu);
    uint64_t lsn = ++last_lsn;            /* LSN and position are chosen */
    rec_encode(active + used, lsn, data, n);  /* under the same lock     */
    used += HDR + n;
    pthread_cond_signal(&work);
    while (durable_lsn < lsn)             /* this thread is a commit waiter */
        pthread_cond_wait(&durable, &mu);
    pthread_mutex_unlock(&mu);
    return lsn;                           /* only now may you reply OK */
}
```

**Key rationale:** because the LSN and the buffer position are assigned under one lock, file order equals LSN order. That is why a single number can describe what is durable.

#### Worked example, part 2: the log writer

```c
static void die(const char *what) { perror(what); abort(); }

static void write_all(int fd, const char *p, size_t n) {
    while (n > 0) {
        ssize_t w = write(fd, p, n);
        if (w < 0) { if (errno == EINTR) continue; die("write"); }
        p += w; n -= (size_t)w;           /* partial write: keep going */
    }
}

static void *writer(void *arg) {
    (void)arg;
    pthread_mutex_lock(&mu);
    for (;;) {
        while (used == 0)
            pthread_cond_wait(&work, &mu);

        /* 1. Seal: fix exactly what this sync will cover. */
        char    *batch = active;
        size_t   len   = used;
        uint64_t upto  = last_lsn;
        active = spare;  spare = batch;  used = 0;
        pthread_cond_broadcast(&space);
        pthread_mutex_unlock(&mu);

        /* 2. Slow I/O with the lock released. */
        write_all(log_fd, batch, len);
        if (fdatasync(log_fd) != 0) die("fdatasync");

        /* 3. Release. */
        pthread_mutex_lock(&mu);
        durable_lsn = upto;
        pthread_cond_broadcast(&durable);
    }
    return NULL;
}

void log_start(int fd, uint64_t last_recovered) {
    log_fd = fd;
    last_lsn = durable_lsn = last_recovered;
    if (fdatasync(fd) != 0) die("fdatasync"); /* recovered data may be cached only */
    pthread_t t;
    if (pthread_create(&t, NULL, writer, NULL) != 0) die("pthread_create");
}
```

Call `log_start` after recovery has truncated any invalid tail. When first creating the file, sync its directory too.

#### Why each line is where it is

| Choice | Reason |
| --- | --- |
| `upto` is read at **seal** time | Records appended during the sync are still in memory. This sync does not cover them. |
| Two buffers, swapped | Producers keep appending while the writer reads the sealed batch. |
| Lock released during I/O | Holding it would stop new records from gathering, and batching would vanish. |
| `broadcast`, not `signal` | `broadcast` wakes **all** sleepers. `signal` promises only at least one, and one sync releases many. |
| `while` around each wait | A woken waiter whose LSN is in a later batch must go back to sleep. |
| `die` on sync failure | No waiter is released, and a failed sync is not retried. |

---

### Does Batching Weaken Durability?

**No, provided acknowledgments wait for the batch.** The promise for each record is unchanged: *if the client was told OK, a successful sync already covered that record.*

| Crash happens… | State of the batch | Were clients told OK? |
| --- | --- | --- |
| Before `write` | Lost | No |
| After `write`, before sync returns | Process crash: written bytes survive in the page cache. Power loss: any part may be lost or torn. | No |
| After sync returns, before reply | Durable, and recovery replays it | No |
| After reply | Durable | Yes |

No row contains "told OK, but lost." A torn batch is handled as before: recovery stops at the first invalid record and truncates from there. None of that batch was acknowledged.

What **would** weaken durability is replying after `write` and syncing later. That changes *when you promise*, not merely *how many records share a sync*.

---

### Predicting Throughput

Let $S$ be the sync time, $b$ the records per batch and $w$ the per-record work that cannot be shared (copying, checksumming). Throughput is approximately

$$
X \approx \frac{b}{S + b\,w}
$$

With $S = 5$ ms and $w = 2$ µs:

| Batch size $b$ | Predicted records per second |
| --- | --- |
| 1 | about 200 |
| 10 | about 1,990 |
| 50 | about 9,800 |
| 500 | about 83,000 |

Gains flatten as $b$ grows, and $X$ can never exceed $1/w$.

#### Where does $b$ come from?

You usually do not choose it. The load does.

- **Open-loop arrivals at rate $\lambda$:** records arriving during one sync form the next batch, so $b \approx \lambda S$ (when $\lambda w$ is small). A busy log makes a record wait for the current sync and then its own: between $S$ and $2S$, about $1.5S$ on average if arrivals are evenly spread.
- **Closed loop, $N \ge 2$ threads with no pause between requests:** one group is being synced while the rest collect, and the groups alternate. So the average $b = N/2$, latency is about $2S$, and $X \approx N/(2S)$.
- **One thread alone:** $b = 1$, latency $S$, throughput $1/S$. There is nobody to share with.

For 64 threads and $S = 5$ ms (ignoring $w$):

| Design | Throughput | Time per request |
| --- | --- | --- |
| One sync per record | 200/s | 320 ms |
| Group commit | 6,400/s | 10 ms |

In one test run of the code above, with an artificial 5 ms delay added to each sync, 64 threads averaged a batch of 32.0 and reached about 5,800/s. One thread reached about 183/s. Real overhead puts results a little under the model.

**Latency versus throughput:** here, more threads *do* raise throughput, because they fill each sync with more records, not because syncs run in parallel. No request finishes faster than one sync, and a busy log typically costs more than that.

---

### Faded Example: Group Commit in an Event Loop

An event loop must not sleep in `log_commit`. A commit waiter therefore becomes a **queued reply** instead of a sleeping thread. `log_append` is `log_commit` without the durable wait, and it returns 0 immediately if the buffer is full.

Fill in blanks 1 to 3.

```c
/* Loop thread */
void on_request(struct conn *c, const void *data, uint32_t n) {
    if (waitq_full()) { reply_busy(c); return; }  /* check BEFORE appending */
    uint64_t lsn = log_append(data, n);
    if (lsn == 0)     { reply_busy(c); return; }
    waitq_push( /* (1) */ );              /* FIFO of replies held back */
}

/* Writer thread: replaces step 3 */
pthread_mutex_lock(&mu);
durable_lsn = /* (2) */;
pthread_mutex_unlock(&mu);
wake_loop();                              /* e.g. one byte into a pipe */

/* Loop thread: runs when the wake-up pipe is readable */
void on_durable(void) {
    drain_wake_pipe();
    pthread_mutex_lock(&mu);
    uint64_t d = durable_lsn;
    pthread_mutex_unlock(&mu);
    while (!waitq_empty() && /* (3) */)
        queue_reply_ok(waitq_pop().conn); /* bounded output buffer */
}
```

> [!question] Fill the Blanks  
> Complete (1), (2) and (3). Then explain (4): why is nothing lost if two batches finish before the loop handles even one wake-up?

> [!check]- Answer & Why
>
> 1. `(struct pending){ .lsn = lsn, .conn = c }`. The reply must remember which record it depends on. Only the loop thread appends, so the queue is already in LSN order.
> 2. `upto`, the value captured at seal time. `last_lsn` would include records not yet synced.
> 3. `waitq_front().lsn <= d`. Release only what the high-water mark covers. Because the queue is ordered, you can stop at the first uncovered entry.
> 4. The wake-up only says "look again." The truth is in `durable_lsn`, and the `while` loop releases every reply it covers, however many batches advanced it.
>
> The sync still takes $S$. Moving it to the writer thread keeps the loop responsive but does not make durability faster.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | Response |
| --- | --- | --- |
| One sequential caller | Every batch has one record | Expect no gain. |
| Very large records | Sync time grows with bytes written | Measure $S$ at realistic batch sizes. |
| Buffer holds at most $b_{max}$ records | Ceiling is about $b_{max}/S$, and producers block or are rejected | Size the bound deliberately. It is your backpressure. |
| State is made visible before the sync | A reader can see a value that a crash then erases | Apply the change after its LSN is durable. |
| Connection closes while its reply is queued | The queue may point to a freed connection | Mark or reference-count it. The record still stays in the log. |
| Sync is already very fast | Little cost to share | Profile first. Other work may dominate. |
| Threads call `fdatasync` without your mutex | Some file systems already merge concurrent flushes | Compare measurements before and after. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> **Part A.** A sync takes 4 ms. There are 96 closed-loop threads, and per-record work is negligible. Predict throughput and latency for (i) one sync per record under a mutex and (ii) group commit.
>
> **Part B.** A colleague rewrote one iteration of the writer. Find every defect and say what each one causes.
>
> 
>
```c
pthread_mutex_lock(&mu);
char *batch = active;  size_t len = used;
active = spare;  spare = batch;  used = 0;
pthread_mutex_unlock(&mu);
write_all(log_fd, batch, len);
if (fdatasync(log_fd) != 0) die("fdatasync");
pthread_mutex_lock(&mu);
durable_lsn = last_lsn;
pthread_cond_signal(&durable);
pthread_mutex_unlock(&mu);
```

> [!check]- Answer & Why  
> **Part A.**  
> (i) $1/0.004 = 250$ per second, and $96/250 = 384$ ms.  
> (ii) The average batch is 48, so $48/0.004 = 12{,}000$ per second, with latency about 8 ms. Check with Little's Law: $12{,}000 \times 0.008 = 96$.
>
> **Part B** has three defects.
>
> 1. **False acknowledgment.** `last_lsn` is read after the sync. A record appended during the sync sits only in `active`, yet its waiter is released. A crash now loses an acknowledged write. Capture `upto` while sealing.
> 2. **Stranded commit waiters.** `signal` may wake only one of many. The others can stay asleep, and if all producers are waiting, no new work arrives to trigger another wake-up. Use `broadcast`.
> 3. **Stranded producers.** Nothing signals `space` after the swap, so threads blocked on a full buffer never wake. Broadcast `space` after sealing.

> [!question] Transfer: a Telemetry Collector  
> Events arrive open-loop at 30,000 per second. A sync takes 2 ms. The batch buffer holds 40 events.
>
> 1. What happens under this load, and what would you change?
> 2. A teammate proposes: "Reply right after `write`, and sync on a 10 ms timer. It batches even more, with lower latency." Evaluate this.

> [!check]- Answer & Why  
> **1.** Keeping up needs $b \approx \lambda S = 30{,}000 \times 0.002 = 60$ events per sync. The limit of 40 caps throughput at $40/0.002 = 20{,}000$ per second. The excess, 10,000 per second, backs up until producers block or are rejected. Because arrivals are open-loop, that backlog or rejection rate persists while the load does.
>
> Raise the capacity above 60 with headroom, for example 128, after checking that $S$ stays near 2 ms. Latency then averages about 3 ms, with about 4 ms at worst in this model. About $30{,}000 \times 0.003 = 90$ events are in the log system at once.
>
> **2.** This is **not** group commit, because replies no longer wait for the sync. A process crash alone would keep the written bytes in the page cache, but power loss can erase them. The exposed window is up to about 10 ms of timer wait plus 2 ms of sync, or roughly $30{,}000 \times 0.012 = 360$ acknowledged events. The lower latency comes from promising before the data is safe.

---

### Retention Anchors

**Decision triggers**

- Throughput stuck near $1/S$, idle CPU and threads lined up behind a log mutex: use group commit.
- Event loop plus durable writes: queue replies by LSN and let a writer thread sync.

**Invariants**

- Reply OK for LSN $x$ only when `durable_lsn >= x`.
- `durable_lsn` advances only to a value captured **before** the sync that covers it.
- LSN order equals file order.
- Everything waiting is bounded: buffer bytes and queued replies.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Batching fsync is less durable." | Not if every reply waits for its covering sync. |
| "More threads will fix a slow sync." | Under a lock held across the sync, they only queue. |
| "Group commit makes each write faster." | It raises throughput. One sync remains the latency floor. |
| "Async means the sync is free." | It only moves the wait off the event loop. |

**Three-word recall:** **seal, sync, release.**
