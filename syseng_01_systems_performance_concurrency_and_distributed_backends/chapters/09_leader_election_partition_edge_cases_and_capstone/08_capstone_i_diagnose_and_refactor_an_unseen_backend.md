## Capstone I: Diagnose and Refactor an Unseen Backend

### Advance Organizer

**Goal.** You receive a backend you have never seen, with several faults active at once. You find each one with evidence, rank them, and repair them one at a time.

**When this procedure applies.** Use it when one service shows more than one bad symptom, such as low throughput, growing memory, latency spikes, or lost or stale data.

**What you bring** (one sentence each):

| Earlier unit | Refresher |
| --- | --- |
| ch01.it08, slow endpoint triage | Apply open-loop load, form a layer hypothesis, then run an experiment that could prove it wrong. |
| ch02.it08, bloat and I/O stalls | Attribute memory to allocation sites and waiting time to blocking stacks or system calls. |
| ch03.it07, convoy refactor | A lock that must be held for $h$ seconds per request caps throughput at about $1/h$. |
| ch05.it09, 3× spike | Bound every queue, reject early, and count goodput (useful completed work). |
| ch06.it08, reactor p99 | Any long handler on the event loop delays every request behind it. |

**Two new ideas:**

- **Multi-fault triage** means splitting a pile of symptoms into separate faults, each with its own evidence, confirming experiment, and kind of harm.
- **Impact-ordered fixes** means repairing those faults one at a time, worst harm first, and measuring again after each repair.

All figures in this unit are invented for teaching. They are not benchmarks.

---

> [!question] Entry Prediction  
> `ledgerd` receives 20,000 writes/s. It has 8 worker threads, one global lock held 80 µs per write, and an **unbounded** request queue (4 KiB per item). It uses 200 MiB at rest and is killed at 2 GiB. It never calls `fdatasync`, which takes 2 ms on this disk.
>
> A teammate proposes one release with three changes: raise workers to 64, call `fdatasync` after each log write **inside the lock**, and double the memory limit to 4 GiB.
>
> Predict the completed rate and the time until the process is killed.

> [!check]- Answer & Why
>
> - **Completed rate:** the hold time becomes about $80\,\mu s + 2\,ms = 2.08\,ms$, so the ceiling is about **480 writes/s**. The 64 workers change nothing, because only one can hold the lock.
> - **Memory:** the backlog grows by about $19{,}500$ items/s, which is about 76 MiB/s. The process dies after $(4096-200)/76 \approx 51$ s.
> - **Today, for comparison:** the ceiling is 12,500/s, growth is about 29 MiB/s at that ceiling, and death takes about a minute. Doubling the limit does not even buy back the time lost.
>
> The release fixes a real safety bug, adds threads that cannot help, and raises a limit that hides nothing for long. If the results were measured only as a bundle, you could not say which change did what.

---

### Conceptual Why + Worked Example

#### Why one change at a time

Faults in one service interact. One may **cause** another, **hide** another, or **cancel** another's fix.

Suppose you ship a faster lock design together with a durability fix that adds disk waiting. Throughput stays flat. You might conclude that the lock work was useless and revert it, or blame the durability fix and revert that. Both conclusions are unsupported.

"One change" means **one hypothesis with one written prediction**. It can touch many lines of code.

#### The ordering rule

| Rank | Harm | Why it goes here |
| --- | --- | --- |
| 1 | Acknowledged data is lost, wrong, or stale | It cannot be undone later. |
| 2 | Memory grows without bound or the process dies | Everything stops, and measurements become unreliable. |
| 3 | Completed rate is below the required rate | Users are turned away or wait ever longer. |
| 4 | Tail latency (such as p99) misses its target | The service works, but slowly for some requests. |

Check one thing before accepting the order: **would this fix make another fault worse?** If so, contain that other fault first.

#### Meet the service

`ledgerd` is a key-value store in C. One event-loop thread reads requests and hands them to 8 workers on an 8-core machine. A monitoring tool sends a `STATS` request every 500 ms. The target is 20,000 writes/s with p99 at or below 10 ms.

```c
/* event loop */
void on_request(conn_t *c, req_t *r) {
    if (r->op == OP_STATS) {
        reply_percentiles(c);        /* copies and sorts all latency samples */
        return;
    }
    queue_push(&q, r);               /* linked list, never refuses */
}

/* worker */
for (;;) {
    req_t *r = queue_pop(&q);
    pthread_mutex_lock(&big);
    table_put(r->key, r->val);                 /* ~2 µs  */
    audit_hex(audit_fp, r);                    /* ~45 µs, debug trace */
    size_t n = rec_encode(rec, ++next_lsn, r); /* ~25 µs, bit-by-bit CRC */
    write_all(log_fd, rec, n);                 /* ~8 µs  */
    pthread_mutex_unlock(&big);
    post_reply(r, "OK");             /* hands the reply to the event loop */
}
```

The log record is `[length][payload][LSN][CRC]`, and the CRC covers the first three fields in that order. LSN means log sequence number.

#### Step 1: Collect evidence from several instruments

Each instrument is blind to something, so use more than one.

| Instrument | Command or method | It can miss |
| --- | --- | --- |
| On-CPU flame graph | `perf record -F 99 -g -p <pid> -- sleep 30`, built with frame pointers | Waiting, and work that never happens |
| Off-CPU profile | `offcputime-bpfcc -f -p <pid> 30` (kernel tracing tool, needs root) | Delay caused by a busy, running loop |
| System call summary | `perf trace -s -p <pid> -- sleep 10` | Pure user-space computation |
| Memory | Resident memory over time, plus allocation sites | Anything that does not allocate |
| Loop timing | Timestamp around each handler and log the slow ones | Problems off the loop |

**On-CPU folded stacks** (percent of samples; only about 1.1 of 8 cores are busy):

```
worker;audit_hex;vfprintf              49
worker;rec_encode;crc32_bitwise        28
worker;write_all;write                  9
loop;on_request;reply_percentiles;qsort 7
loop;on_request;queue_push              5
worker;table_put                        2
```

**Other findings:**

- Off-CPU: workers spend about 88% of their time blocked in `pthread_mutex_lock`.
- System calls: many `write` calls, and **zero** `fdatasync` calls.
- Memory: live bytes allocated for queued requests rise by about 32 MiB/s.
- Loop timing: the `STATS` handler takes 40 ms.
- Load: 20,000/s offered, 11,800/s completed.

#### Step 2: Separate the faults

A useful trick is to **lower the load below the ceiling**, here to 5,000/s. Faults that vanish depend on load. Faults that remain do not.

At 5,000/s the memory stays flat. The 40 ms spikes remain, and `fdatasync` is still absent.

A **thread-count sweep** tests the "add more workers" idea:

| Workers | 4 | 8 | 32 | 64 |
| --- | --- | --- | --- | --- |
| Completed/s | 12,100 | 11,800 | 10,400 | 9,600 |

More threads give *less* throughput. The lock admits one at a time, and extra waiters add contention overhead.

| Fault | Evidence | Confirming experiment | Rank |
| --- | --- | --- | --- |
| **A.** Reply before durable | No `fdatasync` | Discard unsynced bytes, restart, look for acknowledged keys | 1 |
| **B.** Unbounded queue | Live bytes at queue allocation | At 5,000/s, growth stops | 2 |
| **C.** Long critical section | 88% lock wait, about 1 core busy | Thread sweep stays flat or falls | 3 |
| **D.** Sort on the loop | 40 ms handler | Stop `STATS`, and the spikes vanish | 4 |

```mermaid
flowchart TD
    C["C: lock held 80 µs"] -->|"caps completions at 11,800/s"| K["backlog grows"]
    B["B: queue has no bound"] -->|"lets backlog live in memory"| K
    K --> O["process killed after about 1 min"]
    D["D: 40 ms sort on loop"] --> T["p99 spikes every 500 ms"]
    A["A: no fdatasync before reply"] --> L["acknowledged writes lost on power cut"]
```

Notice that B and C combine to produce the crash, while A produces no load symptom at all.

#### Step 3, fix A: reply only after the data is durable

Putting `fdatasync` inside the lock destroys throughput. Instead, one **sync thread** performs batched syncs while workers keep going.

```c
/* worker: the critical section, with fix A */
pthread_mutex_lock(&big);
while (waiters_full())                      /* bounded */
    pthread_cond_wait(&waiter_space, &big);
/* ...table_put, audit, encode as before... */
if (!write_all(log_fd, rec, n)) abort();
entry->last_lsn = appended_lsn = next_lsn;
waiters_push(r, next_lsn);                  /* no reply yet */
pthread_cond_signal(&has_work);
pthread_mutex_unlock(&big);

/* sync thread */
for (;;) {
    pthread_mutex_lock(&big);
    while (waiters_empty()) pthread_cond_wait(&has_work, &big);
    uint64_t target = appended_lsn;         /* capture BEFORE syncing */
    pthread_mutex_unlock(&big);
    if (fdatasync(log_fd) != 0) abort();    /* never acknowledge after failure */
    pthread_mutex_lock(&big);
    durable_lsn = target;
    release_waiters_up_to(target);          /* post the replies */
    pthread_cond_broadcast(&waiter_space);
    pthread_mutex_unlock(&big);
}
```

- **Why capture `target` first?** Records written while the sync is running may not be covered by it.
- **What about reads?** A `GET` must not reveal a value that could still vanish. If `entry->last_lsn > durable_lsn`, its reply joins the waiters too.
- **New log file?** Also `fsync` its directory when you create it.

**Prediction:** acknowledged writes survive the discard test. Completed rate stays near 11,800/s. Latency gains 2 to 4 ms.

**Check the prediction:** confirm the lock hold time did not rise. On some file systems a `write` may be delayed while the same file is being synced `[Inference]`.

**Test trap:** `kill -9` passes even on the old code, because the page cache survives a process crash. You must simulate loss of unsynced writes.

#### Step 4, fix B: bound the queue

```c
if (!queue_try_push(&q, r))      /* capacity 64 */
    post_reply(r, "BUSY");       /* never block the event loop */
```

**Why 64?** Allow about 5 ms of queueing at the current drain rate. By $L = \lambda W$, that is $11{,}800 \times 0.005 \approx 59$ items. Round to 64, which holds only 256 KiB of requests.

Making the loop wait for space would turn a full queue into a frozen loop. Also check that per-connection output buffers are bounded.

**Why an explicit `BUSY`?** TCP accepting bytes does not mean the application processed them. Only an application reply tells the client what happened.

**Prediction:** memory goes flat. Goodput stays near 11,800/s. About 8,200/s (41%) receive `BUSY`. Those rejections are the capacity shortfall made visible.

#### Step 5, fix C: compute the ceiling before coding

Apply the Amdahl habit from ch01.it07: find the best possible result of each candidate first.

| Candidate | Hold time left | Ceiling | Decision |
| --- | --- | --- | --- |
| Make the table lock-free (cost to zero) | 78 µs | 12,800/s | Misses target |
| Move only `write` out of the lock | 72 µs | 13,900/s | Misses target |
| Shard the table lock | Log order is still serialized | Depends on the log section | More complexity than needed |
| **Do audit formatting and CRC outside the lock** | **10 µs** | **100,000/s** | Choose |

This is the ch04.it07 choice: the evidence favors a shorter lock over sharding or lock-free code.

A CRC can be computed in pieces. Process length and payload outside the lock, then add the 8-byte LSN inside it. The disk format stays the same.

```c
char line[AUDIT_MAX];
audit_format(line, r);                         /* outside */
uint32_t crc = crc_update(0, &len, sizeof len);
crc = crc_update(crc, payload, len);           /* outside */

pthread_mutex_lock(&big);
/* wait for waiter space as before */
uint64_t lsn = ++next_lsn;
crc = crc_update(crc, &lsn, sizeof lsn);       /* tiny */
/* assemble, write_all, table_put, push waiter */
pthread_mutex_unlock(&big);
fputs(line, audit_fp);                         /* debug order may differ */
```

**Prediction:** completed rate rises to about **19,300/s**, not 20,000. Fault D still stalls the loop for 40 ms, during which 800 requests pile up. The loop then dispatches them in about 4 ms (5 µs each). Workers drain about 400 in that time and the queue holds 64, so roughly 340 are rejected per stall.

**Expect this too:** on-CPU flame graph *shares* barely change, because the same computation still happens. The **off-CPU** lock wait is what shrinks.

#### Step 6, fix D: remove the long handler

The stall alone explains the p99. A fraction $(40 - x)/500$ of requests wait more than $x$ ms. Setting that to 1% gives $x = 35$ ms.

Declaring the handler `async` in a language with `async`/`await` would not help. Computation that never yields still occupies the loop.

Replace "store every sample, then sort" with fixed buckets:

```c
static _Atomic uint64_t lat_bucket[64];               /* power-of-two µs ranges */
atomic_fetch_add(&lat_bucket[bucket_of(us)], 1);      /* on each completion */
/* STATS sums 64 counters: microseconds, safe to stay on the loop */
```

The trade-off is precision: you now know a percentile only to within its bucket.

**Prediction:** `BUSY` falls to near zero, completed rate reaches 20,000/s, and p99 falls to a few sync cycles, about 5 ms.

#### The evidence trail

| After | Completed/s | p99 of accepted | Memory | Loss on power cut |
| --- | --- | --- | --- | --- |
| Baseline | 11,800 | keeps growing | growing | yes |
| A | 11,800 | keeps growing | growing | no |
| B | 11,800 | about 40 ms | flat | no |
| C | 19,300 | about 40 ms | flat | no |
| D | 20,000 | about 5 ms | flat | no |

Some rows "show no speedup". They are still successes because each matched its prediction.

---

### Faded Example

A three-node replicated session store shows these findings. Writes are offered at 2,000/s, and each log entry is 16 KiB.

1. During a network partition, a client wrote `x=2` successfully, then read `x=1` from node A.
2. When node C was powered off, the leader's memory grew steadily. It keeps a private, unbounded queue of entry copies for each follower.
3. The leader calls `fdatasync` (2 ms) on its event loop for every write.

```mermaid
sequenceDiagram
    participant Cl as Client
    participant A as Node A (believes it leads, term 7)
    participant B as Node B
    participant N as Node C
    Note over A,N: partition isolates A
    B->>N: request vote, term 8
    N-->>B: vote granted
    Cl->>B: PUT x=2
    B->>N: append x=2
    N-->>B: stored
    B-->>Cl: OK
    Cl->>A: GET x
    A-->>Cl: 1 (stale)
```

**Worked for you:** finding 1 is rank 1, because a client received wrong data.

> [!question] Missing step 1: order findings 2 and 3  
> Which do you fix first? Support your answer with memory growth rates before and after fixing finding 3.

> [!check]- Answer & Why  
> Fix **finding 2 first**.
>
> - Today the loop allows at most $1/0.002 = 500$ writes/s. With C down, its queue grows by $500 \times 16$ KiB $\approx 7.8$ MiB/s.
> - If you fix the sync first, the leader accepts all 2,000 writes/s. Growth becomes about 31 MiB/s, four times faster.
>
> A speed fix would have made the survival fault worse.

> [!question] Missing step 2: repair the stale read  
> Write the checks node A must pass before it answers a `GET`.

> [!check]- Answer & Why
>
> 1. Confirm it believes it is leader and has committed its current-term no-op entry.
> 2. Record the current commit index as the read's target.
> 3. After the read arrives, send a heartbeat round and collect replies in the same term from a majority, counting itself.
> 4. Wait until the apply pointer reaches the target, then read.
> 5. On seeing a higher term, step down and redirect. Without a majority before the deadline, return a retryable error.
>
> **Why:** A's own belief that it leads can be out of date. A majority confirmation must overlap any majority that elected a newer leader.

> [!question] Missing step 3: bound replication memory  
> What should the leader keep per follower instead of a queue of copies?

> [!check]- Answer & Why  
> Keep the follower's next index, its match index, and **at most one bounded batch in flight**. With 64 entries per batch, that is about 1 MiB per follower.
>
> **Why:** the log on disk already holds the backlog. A returning follower catches up from its next index. Log truncation must therefore not discard entries that follower still needs.

> [!question] Missing step 4: move the sync off the loop  
> State the design and two rules about who may count an entry as stored.

> [!check]- Answer & Why  
> Use a sync thread with batched `fdatasync` that wakes the loop on completion.
>
> - The **leader** counts itself toward the majority only up to its own durable index.
> - A **follower** sends success only after the entry is durable.
>
> **Why:** commit means a majority has durably stored the entry. Counting page-cache copies breaks that promise. Removing the stall also lets heartbeats leave on time, which reduces needless elections.

---

### Boundary Conditions & Failure Modes

| Situation | Why the simple procedure fails | What to do |
| --- | --- | --- |
| Two ceilings are close together | Fixing one barely moves throughput. | Check whether the targeted wait disappeared. Keep a correct fix and find the next ceiling. |
| Live incident, process dying repeatedly | A long safety repair cannot ship or be measured yet. | Add a small containment step first, such as a queue bound. Measure it alone and record that rank 1 is still open. |
| Faults visible only in failures | Load tests never cut power or partition nodes. | Use simulated loss of unsynced writes, a simulated lossy network with a random seed, and a safety invariant checker. |
| Measurement changes behavior | Heavy tracing slows the calls and shifts timing. | Trace briefly, then confirm results with tracing off. |
| Noisy results | One run cannot show a small gain. | Repeat runs with the same open-loop load and compare the spread. |

**Retries after rejection or timeout.** `BUSY` can trigger a retry storm, so clients need jittered backoff and a retry budget.

A timeout is worse: the outcome is ambiguous. The write may already be durable even though no reply arrived. Safe retries need a request identifier and a durable deduplication table. TCP alone cannot supply either.

**Ranks 3 and 4 can swap.** If the product is latency-critical and capacity already meets demand, fix the tail first. Rank 1 does not move for speed.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A job-submission service receives 6,000 requests/s and completes 3,900/s with 16 workers on 16 cores.
>
> - Off-CPU: workers mostly wait on one lock.
> - The lock is held 250 µs: 200 µs validating the request, 10 µs inserting the job, 40 µs writing the log.
> - The request queue is unbounded, with 2 KiB per item.
> - `fdatasync` is correctly batched, and replies wait for it.
> - The request-ID deduplication table exists only in memory. After restarts, some retried jobs are accepted twice.
> - Every 10 s the event loop calls a hostname lookup that blocks for 300 ms.
>
> Produce the ranked fault list, one change per fault, and a numeric prediction for each performance change.

> [!check]- Answer & Why  
> **1. Duplicates after restart (safety).** Store the request ID in the same log record as its command. Rebuild the deduplication table during replay, and include it in any snapshot.  
> *Test:* kill after the reply is durable, restart, retry the same ID. Exactly one job must exist. One record matters because two separate records could be torn apart by a crash.
>
> **2. Unbounded queue (survival).** Today it grows by $2{,}100 \times 2$ KiB $\approx 4.1$ MiB/s. Bound it and reply `BUSY`. For 20 ms of queueing, capacity is about $3{,}900 \times 0.02 \approx 80$.  
> *Prediction:* flat memory, 3,900/s completed, about 2,100/s (35%) rejected.
>
> **3. Lock ceiling (capacity).** $1/250\,\mu s = 4{,}000$/s matches the measurement. Validate outside the lock, leaving 50 µs and a ceiling of 20,000/s.  
> *Prediction:* lock wait falls and completed rate approaches 6,000/s, with rejection bursts after each lookup stall.
>
> **4. Lookup on the loop (tail).** Move it to a bounded offload pool with completion wake-up, and keep using the last good address meanwhile.  
> *Prediction:* from $(300-x)/10{,}000 = 0.01$, the stall alone gives p99 $= 200$ ms. After the fix, that term and the bursts disappear.
>
> Sixteen workers were never the answer: only about one could make progress inside the lock.

> [!question] Transfer: "the fix did not work"  
> A metrics collector built with `async`/`await` completes 11,800/s. You predict that shortening a lock will raise its ceiling to 100,000/s, with 20,000/s offered. After the change it completes only 13,000/s. Lock wait is nearly gone. One thread, which compresses batches before writing them, is now 100% busy on CPU. A teammate wants to revert the lock change and add `async` to the compression function. What do you do?

> [!check]- Answer & Why  
> **Keep the lock change.** Its mechanism was confirmed: lock wait disappeared. Your *overall* prediction was wrong because a second ceiling sat just above the first, at about 13,000/s.
>
> Record a new fault with its own hypothesis: the compression thread is the bottleneck resource. Confirm it with an on-CPU profile.
>
> Adding `async` alone does not reduce or relocate computation. Consider a bounded pool of compression workers, then check that output order and durability rules still hold. Predict the new ceiling before building it.

---

### Retention Anchors

**Decision triggers**

| When you see | Reach for |
| --- | --- |
| Few cores busy and throughput flat | Off-CPU profile and a thread-count sweep |
| Steadily rising memory | Allocation sites, then compare arrival and service rates |
| Periodic latency spikes | Loop handler timing |
| A durability or freshness promise | System call order, unsynced-loss test, partition test |

**Invariants**

- No success reply before the record is durable on every node that the promise counts.
- No read reveals state that a crash or a newer leader could contradict.
- Every queue, buffer, and waiter list has a bound and a defined action when full.
- Every change has one hypothesis and a prediction written before measurement.

**Error traps**

- Changing several things at once is not faster, because you lose the ability to attribute results.
- A wide flame graph frame shows sample share, not effect on p99.
- `kill -9` is not a power-loss test.
- TCP delivery is not application processing.
- A fix can be correct and still expose the next ceiling.

**One-line procedure:** gather evidence, separate faults, rank by harm, predict, change one thing, measure, and repeat.

Next, in Capstone II, you build the replicated state machine itself without help.
