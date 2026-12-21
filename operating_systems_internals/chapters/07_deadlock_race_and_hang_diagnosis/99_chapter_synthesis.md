## Chapter 7 Synthesis: Deadlock, Race, and Hang Diagnosis

Concurrent programs fail in two broad ways. They produce a **wrong result**, or they stop making **timely progress**. Fixing the first often means adding locks, and locks can cause the second.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Threads share data and resources"] --> B{"What goes wrong?"}
    B -->|"wrong result"| C["Correctness failure"]
    B -->|"no timely progress"| D["Progress failure"]

    C --> E["Data race: no happens-before"]
    C --> F["Race condition: invariant broken by interleaving"]
    E --> G["Add synchronization"]
    F --> G
    G --> H["Threads now wait on each other"]
    H --> D

    D --> I["Deadlock: closed wait-for cycle"]
    D --> J["Livelock: retry in step"]
    D --> K["Starvation: others repeatedly preferred"]
    D --> L["Lost wakeup: event between check and sleep"]
    D --> M["Priority inversion: M runs, lock owner L cannot"]
    F -->|"check-then-sleep split"| L

    H --> N["Kernel context rules"]
    N --> O["Handler spins on lock held by interrupted code"]
    O --> I
    N --> P["Sleep in atomic context"]
    P --> D

    I --> Q["Prevent: lock ordering or try-lock and release"]
    Q -.->|"retries stay in step"| J
    M --> R["Priority inheritance bounds the wait"]
    O --> S["spin_lock_irqsave"]

    D --> T["Evidence: state, CPU time, switch counts, stacks, owners"]
    T --> U["Name the reason, then fix it"]
    E --> V["Detectors: TSan, KCSAN"]
    V -.->|"see only what ran"| U
```

### Side-by-Side Discrimination Table

**Failure classes**

| Confusable pair | Test that separates them | How they differ | If you confuse them |
| --- | --- | --- | --- |
| Deadlock vs. long wait | Is there anyone outside the waiting set who can still release what is needed? | A long wait can end. A deadlock cannot. | You kill healthy slow work, or wait forever on a dead one. |
| Deadlock vs. livelock | Are threads repeatedly attempting and undoing? | Deadlocked threads never get past the wait. Livelocked threads keep acting with nothing finishing. | You search for a sleeping cycle and miss the retry loop. |
| Livelock vs. starvation | Is *anyone* completing useful work? | Livelock: the retrying group completes nothing. Starvation: others complete while one is passed over. | You add backoff when the real problem is a preference policy. |
| Deadlock vs. priority inversion | Does the lock owner wait, directly or indirectly, on its own waiter? | Inversion has no cycle. The stall ends once the owner gets to run and finish. | You reorder locks, which does not help. |
| Deadlock vs. lost wakeup | Is the thread expected to signal still going to signal? | A lost wakeup waits for an event that already happened. | You look for a lock owner that does not exist. |
| Data race vs. race condition | Data race: is happens-before missing? Race condition: can an invariant break? | Either can occur without the other. | You lock every access and leave check-then-act broken. |

**Fixes and tools**

| Choice | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| Lock ordering (A) vs. try-lock with backoff (B) | You can rank every lock on every path. | No order can be followed. | A: one path that breaks the order. B: livelock. |
| Lock ordering (A) vs. priority inheritance (B) | The problem is a possible cycle. | A high-priority thread waits on a preempted owner. | Inheritance does not remove cycles. Ordering does not bound inversion. |
| `spin_lock` (A) vs. `spin_lock_irqsave` (B) | No interrupt handler takes this lock. | A handler on this CPU may take it. | Using A where B is needed gives a self-deadlock. |
| Spinlock (A) vs. mutex (B) | Atomic context, or a very short section that never sleeps. | Sleepable context, and the section may sleep. | Sleeping under A, or calling `mutex_lock` in a handler. |
| lockdep warning (A) vs. hung-task report (B) | You want to know about a *possible* bad ordering. | A task *has been* blocked in `D` state past the threshold. | A does not prove a hang happened. B does not prove a deadlock. |

### Interleaved Practice Set

Work each problem before opening its answer.

> [!question] Problem 1: The frozen bank server  
> A server stops answering. All threads are asleep in futex waits. Backtraces and mutex owner fields show:
>
> 
>
```text
TID 4101  main:            pthread_join(4102)
TID 4102  transfer(A, B):  wants B.lock, owner = 4103
TID 4103  transfer(B, A):  wants A.lock, owner = 4102
TID 4104  audit():         wants A.lock, owner = 4102
```
>
> `transfer(from, to, amt)` locks `from->lock`, then `to->lock`. `audit()` locks A, then B. Both use default (non-recursive) mutexes, and each account has a unique `id`.
>
> 1. Which threads form the deadlock, and which are only stuck behind it?
> 2. Rewrite `transfer` so it cannot deadlock.
> 3. `audit()` only reads. Can it be ignored in the fix?

> [!check]- Answer & Why  
> **1. Cycle and bystanders.** The arrows run waiter → holder:
>
> - 4102 → 4103
> - 4103 → 4102
> - 4104 → 4102
> - 4101 → 4102 (a join waits on that thread)
>
> The cycle is {4102, 4103}. Threads 4104 and 4101 are stuck, but they only lead into the cycle. Taking them out of the picture would leave the cycle intact.
>
> **2. Order by a fixed key, and handle the same object.**
>
> 
>
```c
void transfer(struct account *from, struct account *to, long amt) {
    if (from == to)
        return;                    /* avoids locking one mutex twice */
    struct account *first  = from->id < to->id ? from : to;
    struct account *second = from->id < to->id ? to : from;

    pthread_mutex_lock(&first->lock);
    pthread_mutex_lock(&second->lock);
    from->balance -= amt;
    to->balance   += amt;
    pthread_mutex_unlock(&second->lock);
    pthread_mutex_unlock(&first->lock);
}
```
>
> Every thread now requests only upward in rank, so circular wait cannot form.
>
> **3. No.** `audit()` takes both locks, so it can complete a cycle. It must lock the lower `id` first as well. A is not necessarily the lower one unless the `id` values say so.

> [!question] Problem 2: The driver that passed every test  
> `count` must never exceed `MAX`. The interrupt handler takes `d->lock` to remove items. Many process-context threads call this function:
>
> 
>
```c
int add_item(struct dev *d, int val) {
    spin_lock(&d->lock);
    if (d->count >= MAX) {
        spin_unlock(&d->lock);
        return -ENOSPC;
    }
    spin_unlock(&d->lock);

    spin_lock(&d->lock);
    struct item *it = kmalloc(sizeof(*it), GFP_KERNEL);
    it->val = val;
    list_add(&it->node, &d->items);
    d->count++;
    spin_unlock(&d->lock);
    return 0;
}
```
>
> Find three concurrency defects. Which one could KCSAN be expected to miss even when it runs, and why?

> [!check]- Answer & Why
>
> 1. **Check-then-act race.** Two callers can both see `count == MAX - 1`, both pass the check, and both add. The limit is broken.
> 2. **Sleeping in atomic context.** `kmalloc` with `GFP_KERNEL` may sleep, and a spinlock is held.
> 3. **Self-deadlock.** The interrupt can arrive on the CPU that holds `d->lock`. The handler spins, and the holder cannot resume to unlock.
>
> (The missing `NULL` check is also a bug, though not a concurrency one.)
>
> **KCSAN and defect 1:** every access to `count` is locked, so there is no data race to report. The defect is a broken invariant, and the detector does not know that invariant unless you write it as a check.
>
> 
>
```c
int add_item(struct dev *d, int val) {
    unsigned long flags;
    struct item *it = kmalloc(sizeof(*it), GFP_KERNEL);  /* no lock held */

    if (!it)
        return -ENOMEM;
    it->val = val;

    spin_lock_irqsave(&d->lock, flags);
    if (d->count >= MAX) {                 /* check and act together */
        spin_unlock_irqrestore(&d->lock, flags);
        kfree(it);
        return -ENOSPC;
    }
    list_add(&it->node, &d->items);
    d->count++;
    spin_unlock_irqrestore(&d->lock, flags);
    return 0;
}
```

> [!question] Problem 3: The watchdog reset  
> On one CPU there are three threads: H (high priority), M (medium), and L (low). L locks a mutex shared with H. H then blocks on it, and M becomes runnable. L's remaining critical section is $r = 2$ ms, and M's burst is $c = 30$ ms. A watchdog fires if H waits more than 10 ms.
>
> 1. How long does H wait without priority inheritance, and with it?
> 2. A new version has L do a 50 ms blocking disk write inside the same critical section. Does inheritance still protect H? What should change?

> [!check]- Answer & Why  
> **1.** Without inheritance, $W = r + c = 2 + 30 = 32$ ms, so the watchdog fires. With inheritance, L outranks M until it unlocks, so $W = r = 2$ ms, which meets the limit.
>
> **2. No.** While L sleeps on the disk it is not runnable, and a higher priority cannot make it run. H waits at least as long as the write, which is already over 10 ms.
>
> Move the slow work out of the lock: copy the data into a private buffer while locked, unlock, then write. This is the same "detach and process after unlocking" move used in kernel code. Check that the data invariant still holds once the write happens outside the lock, for example if write order matters.

> [!question] Problem 4: Three silent programs  
> Each program has stopped producing output. You compare two snapshots taken 10 seconds apart.
>
| Program | State | CPU time | Voluntary switches | Stacks |
| --- | --- | --- | --- | --- |
| X | both `S` | unchanged | unchanged | consumer in `pthread_cond_wait`; producer idle, waiting for new input; queue length is 1 |
| Y | mostly `S` | rising slowly | rising fast | two threads alternate between try-lock, unlock, and a fixed 1 ms sleep |
| Z | both `R` | rising at full speed | unchanged | T1 in `update_cache`, spinning on `stats_lock`; T2 in `flush_stats`, spinning on `cache_lock` |
>
> `update_cache` takes `cache_lock` then `stats_lock`. `flush_stats` takes them in the reverse order. No completion counter moved in any program. Classify each and give a fix.

> [!check]- Answer & Why  
> **X: lost wakeup.** Work is queued, yet the consumer sleeps and the producer has no reason to signal again. The likely cause is a predicate checked outside the mutex before waiting. Check it while holding the mutex, in a loop:
>
> 
>
```c
pthread_mutex_lock(&m);
while (queue_empty())
    pthread_cond_wait(&cv, &m);
```
>
> The producer must change the queue under the same mutex. [Inference] Reading the consumer's source would confirm where the check happens.
>
> **Y: livelock.** Threads act and undo in step, and nothing completes. Randomize the backoff, or replace the retry scheme with a fixed lock order.
>
> **Z: deadlock.** Each thread holds one spinlock and wants the other's. Spinning instead of sleeping does not change the cycle. Make both functions take the locks in one order.
>
> **Lesson:** Z uses the most CPU and X uses none, and both are permanently stuck. CPU usage alone never names the class.

### Novel Transfer Challenge

> [!question] The connection pool that froze  
> A web service has a pool of **4** database connections. `pool_acquire` sleeps on a condition variable until one is free. Each request takes one connection, updates a record, and then, *while still holding it*, takes a **second** connection to write an audit entry. The audit entry must survive even if the update is rolled back. A reporting job takes **one** connection for a slow query and never asks for another.
>
> During two incidents, thread dumps show the same thing: request threads asleep inside `pool_acquire`.
>
> - **Incident 1:** requests R1, R2, and R3 each hold one connection and want one more. The report job holds the fourth.
> - **Incident 2:** requests R1, R2, R3, and R4 each hold one connection and want one more.
>
> 1. Which incident is a deadlock? Show why.
> 2. Why would a mutex-ordering detector or priority inheritance be of little help?
> 3. Design a fix, and state what it guarantees.
> 4. A teammate proposes: "Time out after 30 s and retry immediately." Evaluate it.

> [!check]- Answer & Why  
> **1. Run the cross-off test**, because the pool has several units. Free units are 0 in both incidents.
>
> - **Incident 1:** the report job needs nothing more, so cross it off. It returns one connection. One request can now finish and return two, and the others follow. **Not a deadlock**, though the wait may be long.
> - **Incident 2:** every holder needs one more, and none is free. Nobody can be crossed off. **Deadlock.**
>
> Both dumps look alike, and both allocation graphs contain a cycle. Only the holdings and requests separate them.
>
> **2. No single owner to follow.** The waited-for thing is a pool of interchangeable units, and the condition variable has no owner. There is no pair of mutexes in opposite order to report, and no one thread to boost. You have to build the wait-for picture from application knowledge: which request holds which connection.
>
> **3. Limit admission.** Allow at most **3** requests into the two-connection section, using a permit taken *before* the first connection and released after both are returned. With 3 requests each holding one, at least one of the 4 connections is held by none of them. It is either free or with the report job, which will return it. So some request can always finish.
>
> In general, if each of $k$ requests needs at most $m$ units, $N \ge k(m-1) + 1$ rules out this deadlock. Here $4 \ge 3(1) + 1$. This assumes any other holder never waits while holding.
>
> An alternative is to acquire both connections atomically, which breaks hold-and-wait. It may **starve** requests if single-connection users keep taking units as they appear.
>
> Releasing the first connection before auditing also breaks hold-and-wait. However, a crash between the two steps could lose the audit entry, so use it only if the requirements allow that.
>
> **4. Weak on its own.** A timeout helps only if the request *releases its first connection and rolls back* before retrying. If it keeps holding while it retries, nothing changes. If all four release and retry at once, they can collide again, which is livelock. If you use timeouts as a safety net, release everything, add randomized backoff, and still record the audit entry correctly. The 30 s delay can also make a deadlock look like mere slowness.
