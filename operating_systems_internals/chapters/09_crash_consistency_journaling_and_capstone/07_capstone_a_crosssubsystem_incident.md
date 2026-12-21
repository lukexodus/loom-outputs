## Capstone: A Cross-Subsystem Incident

### Advance Organizer

**Where you are.** This is the last unit. You have diagnosed scheduling, memory, locking and storage failures one at a time. Real incidents rarely stay inside one of them.

**Prerequisite refreshers**

- **Starvation diagnosis (ch02.it07):** a *starved* thread is runnable but not getting a CPU, while a *blocked* thread is asleep waiting for an event.
- **Memory diagnosis (ch04.it05):** when the pages in active use exceed available RAM, the system *thrashes*, spending its time moving pages to and from disk.
- **Concurrency diagnosis (ch07.it07):** a deadlock needs a cycle in the wait-for graph, so a long wait alone does not show one.
- **Crash-consistency diagnosis (ch09.it06):** a multi-step file update must leave a usable state no matter where it is interrupted.

**The problem this unit solves.** One failure can leave evidence in all four subsystems. You need to tell which observations are causes and which are only effects.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| **Cross-subsystem causal chain** | A sequence of "this made that happen" links that crosses subsystems, each with a mechanism |
| **Competing-hypothesis elimination** | List several explanations, say what each one predicts, and discard those the evidence contradicts |
| **Verification by reproduction** | Make the failure happen on purpose, then remove one suspected cause and see whether it stops |

**Terms used below**

- A **heartbeat** is a "still alive" mark. A **watchdog** is a separate program that kills a service when the marks stop.
- **Swap** is disk space that holds pages evicted from RAM.
- A **cgroup** is a named group of processes with shared resource limits. `memory.max` is its RAM ceiling.

> [!question] Entry Prediction  
> An order service fails at night. In time order, you see:
>
> 1. A filesystem journal commit takes 900 ms instead of 8 ms.
> 2. All 16 request threads go to sleep on one lock.
> 3. A watchdog kills the service.
> 4. On restart, its state file is incomplete.
>
> Which is the root cause: (A) a slow disk, (B) a deadlock, (C) CPU starvation, or (D) something not listed? Write down your choice and **one observation that would prove you wrong**.

> [!check]- Answer & Why  
> **D**, although you cannot know that from these four lines. Line 1 is only the first anomaly that was *logged*. Something earlier and unlisted could have slowed the disk.
>
> Useful disproving observations are these. For A, commits were slow *because of* other traffic. For B, the wait-for graph has no cycle. For C, the sleeping threads were never runnable and the CPUs were mostly idle.
>
> If you could not name a disproving observation, your choice was a guess and not yet a hypothesis.

---

### Concrete-to-Abstract Model

#### The system

The service `orderd` keeps a 64 MiB image of all orders in memory, in the same layout as the file `state.db`. Sixteen workers update records. One saver thread writes the image to disk every 60 s.

```c
void handle(struct order *o) {            /* worker threads */
    pthread_mutex_lock(&state_lock);
    memcpy(img + o->slot * REC, o->bytes, REC);
    pthread_mutex_unlock(&state_lock);
    reply(o);                              /* also records a heartbeat */
}

void save_old(void) {                      /* saver thread */
    pthread_mutex_lock(&state_lock);
    int fd = open("state.db", O_WRONLY | O_CREAT | O_TRUNC, 0600);
    write(fd, img, IMG_LEN);               /* result ignored */
    close(fd);
    pthread_mutex_unlock(&state_lock);
}
```

#### The trace bundle

These traces are constructed and simplified for teaching.

**A. Job log and journal**

```text
02:00:00.000  cron: start report job (pid 5200), same cgroup as orderd
02:00:00.000  cron: start logrotate  (pid 5300)
02:00:03.100  jbd2_start_commit  transaction 88121
02:00:04.000  jbd2_end_commit    transaction 88121   (900 ms; usual 8 ms)
02:00:02 to 02:00:36  block trace: most requests are swap traffic, same disk
```

**B. Memory and CPU samples, taken every 20 s** (cgroup `memory.max` = 4 GiB)

| Time | Major faults/s | Swap-outs/s | Memory pressure, `full` | CPU busy | Throttle count |
| --- | --- | --- | --- | --- | --- |
| 01:59:50 | 0 | 0 | 0% | 55% | 12 |
| 02:00:10 | 1,900 | 2,400 | 61% | 9% | 12 |
| 02:00:30 | 2,100 | 2,600 | 68% | 8% | 12 |

Measured working sets: `orderd` about 2.5 GiB, report job about 2.0 GiB. The longest run-queue latency for any worker was 2 ms.

**C. System calls**

```text
[4101] 02:00:06.200 openat(..., "state.db", O_WRONLY|O_CREAT|O_TRUNC, 0600) = 9
[4101] 02:00:06.200 write(9, 0x7f2a10000000, 67108864 <unfinished ...>
[4102] 02:00:06.201 futex(0x5581c0, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
        ... threads 4103 to 4117 make the same futex call ...
02:00:36.200 watchdog: no request finished for 30 s, sending SIGKILL
02:00:37.000 orderd: state.db should be 67108864 bytes, found 29736960
```

**D. Snapshot at 02:00:20** (kernel stacks, innermost function first)

```text
4101  state D:  folio_wait_bit_common < do_swap_page < handle_mm_fault
                < exc_page_fault < fault_in_readable < generic_perform_write < ksys_write
4102  state S:  futex_wait_queue < do_futex          (4103-4117 identical)

debugger: state_lock.__data.__owner = 4101
thread 4101 major faults since write began: 1,210 at 02:00:11.2; 3,630 at 02:00:21.2
```

State `D` is a sleep that ordinary signals cannot interrupt. This particular page wait can still be ended by a fatal signal such as SIGKILL.

#### The shape of a causal chain

```mermaid
flowchart LR
    T["Trigger: a condition that starts it"] -->|mechanism| A["Amplifier: a defect that spreads or lengthens it"]
    A -->|mechanism| V["Vulnerable step: a defect that lets damage persist"]
    V -->|mechanism| D["Damage"]
    T -.->|side effect| S1["Symptom"]
    A -.->|side effect| S2["Symptom"]
```

A **symptom** is a real effect that the damage does not depend on, or that only passes the problem along. An incident can have several causes worth fixing. "Root cause" means the start of the chain, not the only thing that is wrong.

#### The invariant

> An arrow "X caused Y" is established only when:
>
> 1. a **mechanism** can carry X to Y,
> 2. the trace shows the **intermediate steps**, and
> 3. an **intervention** agrees: remove X and Y disappears, restore X and Y returns.

Matching timestamps satisfy none of these by themselves.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: diagnosing `orderd`

**Step 1: Start from the damage and work backwards.** The damage is an incomplete `state.db` plus a dead service.

*Why:* starting from the first anomaly invites you to explain whatever happened to be logged first.

**Step 2: Write competing hypotheses and their predictions.**

| Hypothesis | If true, we must see | We see | Verdict |
| --- | --- | --- | --- |
| H1: CPU starvation | Runnable workers waiting; busy CPUs or rising throttle count | Workers in `S`, CPU 9%, count flat, latency ≤ 2 ms | Rejected |
| H2: Deadlock | A wait-for cycle and a holder making no progress | No cycle; holder's fault count rises | Rejected |
| H3: Disk is slow on its own | Slow I/O without memory pressure | 8 ms commits normally; swap traffic dominates now | Weakened |
| H4: `logrotate` | Failure needs `logrotate` | Trace cannot tell: it started with the report job | Open |
| H5: Lock holder is paging | Holder stuck in swap-in; pressure after a memory demand | Both present | Leading |

*Why:* "what must we see?" gives the evidence a chance to reject your favorite answer.

**Step 3: Follow the wait from the victim.**

- Workers wait on the futex. The lock word value 2 means "locked, with waiters".
- The owner is thread 4101. It took the lock without contention, so that acquisition made **no system call** and is absent from strace.
- Thread 4101 is waiting for a page to come back from swap, *inside* `write()`. The kernel must read `img` in order to copy it to the page cache.
- Why was `img` in swap? Demand is $2.5 + 2.0 = 4.5$ GiB against a 4 GiB limit. Rarely updated records make cold pages, which the LRU approximation evicts first.

The chain of waits ends at a disk read, not at another lock. That is why this is not a deadlock.

**Step 4: Check that the numbers close.** Assume one major fault per 4 KiB page and a steady rate.

- The image has $64\text{ MiB} / 4\text{ KiB} = 16{,}384$ pages.
- The fault rate is $(3630 - 1210)/10 = 242$ per second.
- A full write would need $16{,}384 / 242 \approx 68$ s. The watchdog allows 30 s.
- In 30 s the write copies $242 \times 30 = 7{,}260$ pages, which is $29{,}736{,}960$ bytes.

That equals the size found at restart. *Why this matters:* a correct mechanism should predict a number you did not use to build it.

**Step 5: Draw the chain and assign roles.**

```mermaid
flowchart TD
    T["TRIGGER: report job pushes demand past 4 GiB"] --> P["Cold pages of img go to swap"]
    P --> F["Saver takes major faults inside write"]
    F --> A["AMPLIFIER: lock is held for the whole write"]
    A --> W["16 workers sleep on futex, heartbeats stop"]
    W --> K["Watchdog sends SIGKILL after 30 s"]
    K --> D["DAMAGE: partial state.db"]
    V["VULNERABLE STEP: O_TRUNC destroys the old copy first"] --> D
    P -.-> J["SYMPTOM: swap traffic slows journal commit"]
```

**Step 6: Verify by reproduction.** Run the old code in a test copy of the system. The results below belong to this constructed case.

| Run | Report job | `logrotate` | Result |
| --- | --- | --- | --- |
| 1 | on | on | Watchdog kill, partial file |
| 2 | on | off | Watchdog kill, partial file |
| 3 | off | on | Passes |
| 4 | off, but `img` forced to swap | off | Workers stall for a few hundred ms, no kill |

Runs 2 and 3 remove H4. Run 4 uses `madvise(img, IMG_LEN, MADV_PAGEOUT)`, a system call that asks the kernel to evict those pages now. It shows that the stall mechanism exists without the report job, and that memory contention makes it long enough to be fatal.

**Step 7: Design one fix per link.**

*Trigger:* run the report job in its own cgroup with its own `memory.max`, on a host with enough RAM for both limits.

*Amplifier and vulnerable step:* change the code.

```c
/* Startup: keep both buffers in RAM. mlock forbids swapping these pages.
   The process needs a locked-memory limit of at least 128 MiB. */
if (mlock(img, IMG_LEN) || mlock(snap, IMG_LEN)) { perror("mlock"); exit(1); }

static int write_all(int fd, const char *p, size_t n) {
    while (n > 0) {
        ssize_t w = write(fd, p, n);
        if (w < 0) { if (errno == EINTR) continue; return -1; }
        p += w;
        n -= (size_t)w;
    }
    return 0;
}

/* Only the saver thread uses snap and state.tmp. */
int save_new(int dirfd) {                  /* dirfd: the open data directory */
    pthread_mutex_lock(&state_lock);
    memcpy(snap, img, IMG_LEN);            /* RAM to RAM */
    pthread_mutex_unlock(&state_lock);

    int fd = openat(dirfd, "state.tmp", O_WRONLY | O_CREAT | O_TRUNC, 0600);
    if (fd < 0) return -1;
    if (write_all(fd, snap, IMG_LEN) < 0 || fsync(fd) < 0) { close(fd); return -1; }
    if (close(fd) < 0) return -1;
    if (renameat(dirfd, "state.tmp", dirfd, "state.db") < 0) return -1;
    return fsync(dirfd);                   /* make the new name durable */
}
```

The `openat` and `renameat` calls are `open` and `rename` with names looked up inside `dirfd`.

*Why `mlock`:* moving only `write()` outside the lock is not enough. The `memcpy` under the lock would still touch swapped pages, and so would a worker updating a cold record.

*Why the copy stays locked:* without the lock, a worker could change a record halfway through the copy. That is a data race that produces a mixed record.

**Step 8: Test each fix while the others cannot hide its failure.**

- **Stall test:** apply only the code fix and keep the report job in the shared group. Run the load 20 times. Require no watchdog kill, request latency within your target, and no major faults by the saver during `memcpy`.
- **Kill test:** inject SIGKILL after `openat`, mid-write, before `fsync`, before `renameat` and after it. `state.db` must always load as a complete old or new image.
- **Power-loss test:** use a test block device such as Linux `dm-log-writes`, which records writes and flushes so you can rebuild the disk as of chosen crash points.
- **Trigger test:** restore the old code but separate the cgroups. The report job should no longer push `orderd` pages to swap.

**Boundary:** this design protects the *snapshot*. Orders accepted since the last successful save can still be lost, because `reply()` does not wait for durability.

#### Faded Example: "Why not just `fork`?"

A teammate proposes a different save. The saver locks, calls `fork()`, and unlocks in the parent. The child writes its copy-on-write view of `img` using the same temporary-file sequence, then calls `_exit`.

> [!question] Complete the analysis  
> Assume `orderd` uses 2.5 GiB, the report job (still in the same 4 GiB group) uses 2.0 GiB, and the parent modifies 20% of its pages while the child is alive.
>
> 1. **Given:** the lock is held across `fork()` so no worker is mid-update in the child's copy. Only the calling thread exists in the child, so the child must not wait for other threads.
> 2. Extra memory created by copy-on-write: ______
> 3. Total demand, compared with the limit: ______
> 4. Can the child's page faults keep workers waiting on `state_lock`? Why? ______
> 5. Verdict on the proposal: ______

> [!check]- Answer & Why  
> 2. $20\% \times 2.5 = 0.5$ GiB, which is 131,072 copied 4 KiB pages. The first write to each shared page gives the writer a private frame.  
> 3. $2.5 + 0.5 + 2.0 = 5.0$ GiB, which exceeds 4 GiB.  
> 4. **No.** The parent releases the lock right after `fork()`, and the child's faults happen while it holds nothing the workers need.  
> 5. It shortens one critical section but **makes the trigger worse**. Expect heavier thrashing and possibly an OOM kill. Workers can also still take major faults on swapped `img` pages while *they* hold the lock. With the report job moved out, demand is 3.0 GiB and the design becomes reasonable.

#### Misconception Repair

**Misconception 1: "The first anomaly in the trace is the root cause."**

The slow commit at 02:00:03 came first in the log, yet it was a side effect of swap traffic. Log order misleads here for two reasons:

- The memory samples arrive every 20 s, so pressure that began earlier first *appears* at 02:00:10.
- `logrotate` and the report job share a timestamp, but runs 2 and 3 show that only one matters.

A true cause cannot come after its effect, so order can rule a cause *out*. Order cannot rule one *in*.

**Misconception 2: "No power failure means no crash-consistency problem."**

SIGKILL alone left a partial file. The kernel and page cache survived, but the application's update was cut in the middle. Power loss adds a second danger: written data that has not yet reached durable storage.

**When this method weakens**

- If you cannot reproduce a failure, report a *leading hypothesis*, the missing evidence and the trace you will collect next time.
- A passing run does not prove absence, especially for timing bugs. Force the dangerous timing and repeat.
- Removing one cause may hide others. Test each defense with its trigger still present.

---

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] A new incident: the ticket service  
> A ticket service runs in a cgroup with `cpu.max = 200000 100000`, meaning 200 ms of CPU time per 100 ms period. The host has 8 CPUs. A new feature adds 8 CPU-bound thumbnail threads to the same process.
>
> - Request latency now spikes to about 75 ms.
> - Workers show 70 ms waits in `futex(FUTEX_WAIT_PRIVATE, ...)` on `db_lock`.
> - The lock owner is in state **R** but is not running for long stretches.
> - The cgroup's throttle count rises by 10 per second.
>
> During one spike the host loses power. After reboot, `batch-42` exists with **0 bytes**, although the client was told "saved". The code writes `batch-42.tmp`, renames it to `batch-42`, then replies. It never calls `fsync`.
>
> Produce:
>
> 1. The causal chain for the latency, including what the futex waits are.
> 2. One rejected hypothesis and the evidence against it.
> 3. Whether throttling caused the empty file.
> 4. A fix for each failure.
> 5. A reproduction test for each fix.

> [!check]- Answer & Why  
> **1. Latency chain.** Eight threads on 8 CPUs can use 200 ms of quota in $200/8 = 25$ ms. The whole group is then throttled for the remaining 75 ms of the period. (This ignores other threads and scheduler bookkeeping.) The futex waits are a **symptom**. The holder is runnable but forbidden to run, and the waiters in the same group could not run even without the lock.
>
> **2. Rejected hypotheses.** Deadlock is rejected: the owner is in `R`, no wait-for cycle is shown, and spikes end on their own. "The lock itself is the root cause" is also unsupported: the throttle count rises once per 100 ms period, matching a quota mechanism. An intervention should confirm it.
>
> **3. No.** The overlap in time does not link them. Throttling delays threads but does not remove the need for `fsync`. The empty file follows from a **missing ordering point**: the rename's metadata could become durable before the file's data. A spike only made the two events look related.
>
> **4. Fixes.**
>
> - *Latency:* move thumbnail work to a separate process in its own cgroup with its own CPU quota. It must never take `db_lock`, or a throttled thumbnail holder could block request threads.
> - *Durability:* write all bytes, `fsync` the temporary file, `rename`, `fsync` the directory, and only then reply "saved". Treat any error as not saved.
>
> **5. Tests.**
>
> - *Latency:* apply the same request load with thumbnail work on. Before the fix, expect spikes and a rising throttle count. After it, require latency within target and no throttling of the request group, *while thumbnails still run*.
> - *Durability:* record writes and flushes with `dm-log-writes` and rebuild the disk at crash points. Every batch acknowledged before a crash point must exist at full length with the right contents. A SIGKILL test is not enough, because the page cache survives it.

**Pass standard:** you separated the two chains, named a mechanism for each arrow, rejected a hypothesis using evidence, and gave tests that fail before the fix and pass after it.

---

### Retention Anchors

**Core primitives**

- **Causal chain:** trigger → amplifier → vulnerable step → damage, with symptoms branching off.
- **Elimination:** for each hypothesis, ask "if this were true, what must I see?"
- **Reproduction:** make it fail, remove one cause, watch the result, then restore it.

**Causal edges worth remembering**

- Memory overcommit → eviction → major faults wherever evicted pages are touched.
- A major fault or CPU throttling while holding a lock → the lock is held far longer → waiters sleep.
- Truncating before rewriting → interruption leaves no complete copy.
- Rename without `fsync` of the data → power loss can leave a name without its contents.

**Diagnostic habits**

- Start at the damage and follow each wait to what it is waiting for.
- Separate `R` but not running (CPU supply) from `S` or `D` (waiting for an event).
- Check that your mechanism's numbers match an independent observation.

**Boundary conditions**

- Matching timestamps alone do not establish causation.
- An incident can have more than one root and more than one necessary defect.
- Without reproduction, state your conclusion as a hypothesis.
- A file that survives a process kill has not thereby been shown to survive power loss.
