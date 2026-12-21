## Readers, Writers, and Starvation Again

### Advance Organizer

**Where you are.** Chapter 6 is about making threads coordinate with condition variables and semaphores. Two earlier ideas are needed here:

- **Starvation diagnosis (ch02.it07):** a thread is *starved* when it is ready to run but never gets the CPU, and *blocked* when it is waiting for something. You tell them apart from evidence such as run-queue latency and wake-up events.
- **Semaphores (ch06.it03):** a counter with wait and post operations that can stand in for a lock, an event, or a count of free resources.

**The problem.** Many programs have data that is read constantly and changed rarely, such as a routing table, a configuration, or a cache of directory entries. A mutex lets one thread in at a time, even when eight threads only want to *look*. If we let lookers in together, we save time. But that creates a new way for one thread to wait forever.

**New terms, each defined where it first appears:** *shared and exclusive access*, *admission policy*, and *writer starvation*.

> [!question] Entry Prediction  
> Imagine a lock that lets any number of reader threads inside together, and lets a writer in only when nobody is inside. Six reader threads keep arriving, and their visits overlap so that at every instant at least one reader is inside. One writer arrives and asks to enter. Predict: does the writer ever get in? Is the CPU scheduler to blame?

> [!check]- Answer & Why  
> The writer never gets in, and the scheduler is not to blame. The writer's entry condition is "nobody is inside", and the overlapping readers keep that condition false forever. The writer is *blocked* by the lock's rule, not *starved of CPU*: it is not on a run queue waiting for a core. You will trace this step by step below.

### Concrete-to-Abstract Model

#### Concrete: why a reader can be hurt, and why two readers cannot

Take a shared record with an invariant (a fact that must hold whenever no thread is in the middle of updating):

```c
struct range { int lo; int hi; };   /* invariant: lo <= hi */
```

A writer changes the range from (1, 5) to (10, 20) with two separate stores:

1. `r.lo = 10;` The record is now (10, 5), which breaks the invariant.
2. `r.hi = 20;` The record is now (10, 20), and the invariant holds again.

A reader that runs `r.hi - r.lo` between steps 1 and 2 computes $5 - 10 = -5$, a width that should be impossible. Two readers at once cannot do this to each other, because neither changes anything. That gives two kinds of access:

- **Shared access:** any number of threads hold the lock together. This is allowed only for threads that do not change the data.
- **Exclusive access:** exactly one thread holds the lock and no other thread is inside. Writers need this.

| Already inside → / Arriving ↓ | nobody | readers | one writer |
| --- | --- | --- | --- |
| **reader arrives** | enter | *compatible, but is it wise?* | wait |
| **writer arrives** | enter | wait | wait |

Only one cell is a real decision. A reader meeting other readers *may* enter, since nothing breaks. Whether it *should* is what an **admission policy** decides. An admission policy is the rule that decides whether an arriving thread enters now or waits, beyond the bare minimum needed for correctness.

#### Representational: the lock as three states

```mermaid
stateDiagram-v2
    [*] --> Free
    Free --> Shared: reader enters (readers = 1)
    Shared --> Shared: another reader enters, IF policy admits (readers + 1)
    Shared --> Shared: a reader leaves, readers still above 0
    Shared --> Free: last reader leaves (readers = 0)
    Free --> Exclusive: writer enters
    Exclusive --> Free: writer leaves
```

The self-loop on `Shared` is the policy cell from the table. The state `Shared` can last forever if the policy keeps feeding it, because `Shared` only becomes `Free` when the count reaches 0.

#### Abstract: the invariant and a first implementation

**Invariant:** `writer_active == 1` implies `readers == 0`, and `writer_active` is never above 1. Every implementation must preserve this.

The straightforward implementation uses one mutex, one condition variable, and two counters. Its admission policy is "readers enter unless a writer is *actively* inside".

```c
typedef struct {
    pthread_mutex_t m;
    pthread_cond_t  cv;
    int readers;        /* threads inside with shared access */
    int writer_active;  /* 0 or 1 */
} rw_t;

void read_lock(rw_t *l) {
    pthread_mutex_lock(&l->m);
    while (l->writer_active)                       /* policy */
        pthread_cond_wait(&l->cv, &l->m);
    l->readers++;
    pthread_mutex_unlock(&l->m);
}
void read_unlock(rw_t *l) {
    pthread_mutex_lock(&l->m);
    l->readers--;
    if (l->readers == 0) pthread_cond_broadcast(&l->cv);
    pthread_mutex_unlock(&l->m);
}
void write_lock(rw_t *l) {
    pthread_mutex_lock(&l->m);
    while (l->writer_active || l->readers > 0)
        pthread_cond_wait(&l->cv, &l->m);
    l->writer_active = 1;
    pthread_mutex_unlock(&l->m);
}
void write_unlock(rw_t *l) {
    pthread_mutex_lock(&l->m);
    l->writer_active = 0;
    pthread_cond_broadcast(&l->cv);
    pthread_mutex_unlock(&l->m);
}
```

Each `while` loop re-checks its predicate after waking. `broadcast` is used because readers and writers sleep on the same condition variable with *different* predicates, so waking only one thread could wake the wrong kind.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: building a reader stream that starves a writer

Assume each reader holds the lock for 10 ms. A new reader arrives every 5 ms starting at t = 0. One writer arrives at t = 2 ms and needs 4 ms.

| t (ms) | Event | `writer_active` | `readers` after | Why |
| --- | --- | --- | --- | --- |
| 0 | R1 arrives | 0 | 1 | Policy checks only `writer_active`, which is 0, so R1 enters. |
| 2 | W arrives | 0 | 1 | W needs `readers == 0`, but `readers` is 1, so W sleeps. |
| 5 | R2 arrives | 0 | 2 | The policy looks only at `writer_active`. It does not see that W is waiting, so R2 enters. |
| 10 | R1 leaves, R3 arrives | 0 | 1, then 2 | The count never reached 0, so there is no `broadcast` and W is not even woken. |
| 15 | R2 leaves, R4 arrives | 0 | 1, then 2 | Same pattern. |
| 20, 25, … | continues | 0 | 1 ↔ 2 | `readers` alternates between 1 and 2 and never hits 0. |

**Causal chain.** The policy ignores *waiting* writers, because it only asks whether a writer is *inside*. A new reader therefore arrives before the previous ones leave, so `readers` never reaches 0. Since `readers` never reaches 0, the writer's condition stays false. This is **writer starvation**: a writer that waits without bound because the admission policy keeps letting later-arriving readers go first.

**Evidence signature (ch02.it07 skills).** The writer thread is *blocked*, not runnable, so its run-queue latency is not growing. In an event log you would also see no wake-up events for it, because the `broadcast` is gated on `readers == 0`. The cause is the lock's rule, not the CPU scheduler.

**Spiral link (ch02.it03).** This has the same shape as MLFQ starvation. There, a high-priority queue that never empties starves the queues below it, and the periodic priority boost forced a turn for the low queue. Here the readers are the queue that never empties. The cure is again to change *who is allowed to go next*, not to hand out more CPU.

#### Worked example 2: repairing the admission policy

New rule: **a reader may not enter while a writer is waiting.** This needs one more counter, `writers_waiting`.

```c
/* added field: int writers_waiting; */
void read_lock(rw_t *l) {
    pthread_mutex_lock(&l->m);
    while (l->writer_active || l->writers_waiting > 0)   /* new policy */
        pthread_cond_wait(&l->cv, &l->m);
    l->readers++;
    pthread_mutex_unlock(&l->m);
}
void write_lock(rw_t *l) {
    pthread_mutex_lock(&l->m);
    l->writers_waiting++;                                /* announce */
    while (l->writer_active || l->readers > 0)
        pthread_cond_wait(&l->cv, &l->m);
    l->writers_waiting--;
    l->writer_active = 1;
    pthread_mutex_unlock(&l->m);
}
```

The same workload (hold 10 ms, a reader every 5 ms, W arrives at t = 2 and needs 4 ms) now plays out as follows.

| t (ms) | Event | `writers_waiting` | `readers` | Why |
| --- | --- | --- | --- | --- |
| 0 | R1 enters | 0 | 1 | No writer waiting. |
| 2 | W arrives | 1 | 1 | W sleeps, since a reader is inside. |
| 5 | R2 arrives | 1 | 1 | The new check blocks R2, so R2 sleeps. |
| 10 | R1 leaves | 1 | 0 | The count hits 0, so there is a `broadcast`. R2 and R3 (arriving now) wake and re-check, find `writers_waiting` is still 1, and sleep again. W wakes, finds `readers == 0`, and enters. |
| 10–14 | W writes | 0 | 0 | Exclusive access. |
| 14 | W leaves | 0 | 0 | `broadcast`. R2 and R3 now pass the check and enter together, so `readers` is 2. |

W waited 8 ms (from t = 2 to t = 10), a bounded wait. The invariant is preserved, because W enters only when `readers == 0`.

#### Faded practice

> [!question]  
> Use the repaired lock. Readers hold for 6 ms and arrive every 3 ms starting at t = 0. A writer arrives at t = 1 ms and needs 2 ms. (a) At what time does the writer enter, and how long does it wait? (b) Fill the blank in this line from the repaired code: `while (l->writer_active || ______ )` in `read_lock`.

> [!check]- Answer & Why  
> (a) R1 enters at 0 and leaves at 6. R2 arrives at 3 while W is waiting, so R2 sleeps. At t = 6, R1 leaves and `readers` hits 0, so W enters at t = 6 and waits $6 - 1 = 5$ ms. R3 also arrives at t = 6 but finds a writer waiting, so it sleeps. W finishes at t = 8, and then R2 and R3 enter. (b) The blank is `l->writers_waiting > 0`, because a reader must defer to any writer that has announced itself.

#### Misconception repair

**Misconception 1: "A reader-writer lock is always faster than a mutex."** It lets readers overlap, but it is not free. In the code above, even *reading* requires writing to the lock's own counter under its internal mutex. The following numbers are invented for illustration and are not measurements:

- A plain mutex costs 20 ns per lock/unlock pair, and the critical section runs inside it, serialized.
- The reader-writer lock's bookkeeping costs 60 ns per read, serialized. The critical section then runs in parallel on 8 cores.

| Critical section | Mutex limit | Reader-writer limit (8 cores) | Winner |
| --- | --- | --- | --- |
| 20 ns | $1/40\text{ ns} \approx 25$ M ops/s | bookkeeping cap: $1/60\text{ ns} \approx 16.7$ M ops/s | **mutex** |
| 5000 ns | $1/5020\text{ ns} \approx 0.2$ M ops/s | $8/5060\text{ ns} \approx 1.58$ M ops/s | **reader-writer** (~8×) |

Under these made-up costs the crossover is near 40 ns. Real implementations are leaner, but readers must still update shared lock state, so the *shape* holds. **Boundary:** a reader-writer lock pays off when the critical section is long compared with the lock's own bookkeeping, and when reads dominate.

**Misconception 2: "A starved writer isn't getting CPU time."** It is blocked on the lock's rule. Giving it a higher scheduling priority or a bigger time slice would not help, because it is asleep and no scheduler decision can make `readers` reach 0.

### Exit Check (Production & Transfer)

> [!question]  
> **1. Diagnose from evidence.** A service uses the first lock (`while (l->writer_active)`). Six reader threads are staggered so that at least one is always inside. The updater thread has been in the blocked state for 40 s. Its trace shows no wake-up events and no run-queue latency, and readers run at 70% CPU. Name the mechanism that causes the wait, say why the scheduler is not responsible, and give the one-line change that bounds the wait.

> [!check]- Answer & Why  
> The mechanism is writer starvation from the admission policy. Overlapping readers keep `readers > 0`, and readers are admitted because the policy ignores waiting writers. The writer is blocked, not runnable, so there is no run-queue latency to find. The absence of wake-ups follows from `read_unlock` broadcasting only when `readers == 0`, and that never happens. The fix is to add `writers_waiting` and make readers wait while `writers_waiting > 0`, so the count drains to 0 and the writer enters.

> [!question]  
> **2. Transfer to the new policy.** The repaired policy ("no reader enters while a writer waits") has a mirror-image problem. Describe a stream of arrivals that starves *readers*, explain why, and describe, in words, an admission change that bounds both waits.

> [!check]- Answer & Why  
> A back-to-back stream of writers starves readers. Whenever one writer leaves, another is already waiting, so `writers_waiting > 0` stays true and every waiting reader re-sleeps. A fix is to let readers who are already waiting go first when a writer leaves, then let the next writer in. Alternatively, admit in arrival order, so nobody is overtaken by a later arrival. No policy removes the trade-off: you choose whose wait to bound and what throughput you give up.

> [!question]  
> **3. Boundary.** A lookup table is read by 8 threads, each taking the lock for about 20 ns per lookup, and it is updated once an hour. A second table has lookups of about 5 ms and the same update rate. Which lock would you choose for each, and why?

> [!check]- Answer & Why  
> For the 20 ns table, use a mutex. The reader-writer lock's bookkeeping costs more than the work it lets threads overlap, so it is slower, and a short section on a mutex is rarely a bottleneck anyway. For the 5 ms table, use a reader-writer lock, since the bookkeeping is negligible next to 5 ms and 8 overlapping readers give close to 8 times the throughput. The rare writer still needs a policy that bounds its wait.

### Retention Anchors

- **Core primitives:**
  - *Shared access:* many threads at once, for threads that change nothing.
  - *Exclusive access:* one thread, for writers.
  - *Admission policy:* the rule deciding whether an arriving thread enters or waits.
- **Causal edges:**
  - Policy ignores waiting writers → readers keep arriving → `readers` never reaches 0 → writer starves.
  - Announcing waiting writers (`writers_waiting`) → new readers wait → count drains to 0 → writer enters.
  - Fixing one side's wait can create the other side's starvation.
- **Diagnosis signature:** blocked thread, no wake-ups, no run-queue latency. Look at the lock's rule, not the scheduler.
- **Boundary conditions:**
  - A reader-writer lock beats a mutex only when critical sections are long relative to its bookkeeping and reads dominate.
  - Every admission policy favors someone, and the design decision is whose wait to bound.
- **Looking ahead:** ch06.it05 asks you to design a synchronization scheme unaided, so practice stating the invariant first and the admission policy second.
