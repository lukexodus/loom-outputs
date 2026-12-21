## Chapter 6 Synthesis: Condition Variables, Semaphores, and Synchronization Design

This chapter asks one question in several forms: **when should a thread sleep, and who is responsible for waking it?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A thread cannot proceed yet"] --> B["Write the predicate: what must be true?"]
    B --> C{"Where is that fact remembered?"}
    C -->|"In your own variables"| D["Mutex protects the state"]
    C -->|"In a single count"| E["Semaphore stores posts in its value"]
    D --> F["Condition variable: release mutex, sleep, retake it"]
    F --> G["Wake up and recheck in a while loop"]
    D -.->|"Gap between check and sleep"| X["Lost wakeup"]
    E -.->|"sem_wait while holding a needed lock"| Y["Permanent hang"]
    G --> H["Bounded buffer: wait for space or items"]
    E --> H
    H --> I["Closing changes predicates: broadcast or pass the unit on"]
    G --> J["Readers and writers: admission policy"]
    J -.->|"Arrivals keep jumping ahead"| Z["Starvation"]
    I --> K["Design check: safety, liveness, assumptions, attack"]
    J --> K
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if confused |
| --- | --- | --- | --- |
| **Mutex** vs **condition variable** | You need only one thread at a time to touch data | A thread must sleep until the data changes | A mutex alone leads to busy checking; a condition variable alone has no protected state |
| **Condition variable** vs **semaphore** | The condition involves several facts checked together | The condition is "is there a unit left?" | A condition variable forgets an early signal; a semaphore remembers it |
| **Mutex** vs **semaphore starting at 1** | You want a lock owned by the thread that took it | One thread may need to release what another took | A stray extra `sem_post` lets two threads into the critical section |
| **`while`** vs **`if`** around `wait` | Always, for a condition wait | Not a safe substitute | With `if`, a woken thread may act when the predicate is false |
| **`signal`** vs **`broadcast`** | Any one waiter can use the change | Several waiters may now proceed, or you cannot tell which one can | The wrong thread wakes, sleeps again, and the right one is never woken |
| **Mutex** vs **reader-writer lock** | Critical sections are short or writes are common | Reads are long and dominate | Extra bookkeeping costs more than the sharing saves |
| **Reader preference** vs **writer preference** | Read delay matters most and writers have natural gaps | Updates must not wait behind new readers | Either side can starve under a steady stream of the other |
| **Deadlock** vs **starvation** | Threads wait on each other and none can ever move | Others keep moving while one is passed over | You hunt for a lock cycle when the real fault is the admission rule |

### Interleaved Practice Set

> [!question] Problem 1: The start signal  
> Four workers must not begin until `main` says go. Two students write it differently. Assume no spurious wakeups (waking without being signalled).
>
> 
>
```c
// Version A: each worker
pthread_mutex_lock(&m);
pthread_cond_wait(&go_cv, &m);
pthread_mutex_unlock(&m);
// Version A: main
pthread_cond_signal(&go_cv);

// Version B: each worker (go_sem starts at 0)
sem_wait(&go_sem);
// Version B: main
sem_post(&go_sem);
```
>
> How many workers can start in each version? Does it matter if `main` runs first? Fix Version A.

> [!check]- Answer & Why  
> **Version A:** If `main` signals before anyone is waiting, the signal is lost and **no** worker starts. If workers are already waiting, `signal` promises to wake at least one, and typically wakes just one.
>
> **Version B:** Exactly **one** worker starts, whether `main` runs first or last, because the post is stored in the value. The other three need three more posts.
>
> **Fix for A:** remember the event and wake everyone.
>
> 
>
```c
// worker
pthread_mutex_lock(&m);
while (!started)
    pthread_cond_wait(&go_cv, &m);
pthread_mutex_unlock(&m);

// main
pthread_mutex_lock(&m);
started = true;
pthread_cond_broadcast(&go_cv);
pthread_mutex_unlock(&m);
```
>
> A late worker sees `started` and never sleeps. An early worker is woken by the broadcast.

> [!question] Problem 2: The update that never lands  
> A settings service uses this reader-writer lock. Reads arrive constantly and overlap. An update has been stuck for an hour, and the writer thread is blocked, not waiting for a CPU.
>
> 
>
```c
// read_lock, inside mutex m
while (writer_active)
    pthread_cond_wait(&can_read, &m);
readers++;

// read_unlock, inside mutex m
readers--;
if (readers == 0)
    pthread_cond_signal(&can_write);

// write_lock, inside mutex m
while (writer_active || readers > 0)
    pthread_cond_wait(&can_write, &m);
writer_active = true;
```
>
> Teammates suggest (a) raising the writer's priority or (b) using `broadcast` in `read_unlock`. Will either work? What would?

> [!check]- Answer & Why  
> **Neither works.**
>
> - (a) Priority affects which *runnable* thread gets a CPU. The writer is blocked, so it is not competing.
> - (b) The signal line is never reached while `readers` stays above 0. Even a woken writer would recheck and sleep again.
>
> The cause is the admission rule: new readers ignore the waiting writer. Announce the writer and make new readers wait.
>
> 
>
```c
// read_lock
while (writer_active || writers_waiting > 0)
    pthread_cond_wait(&can_read, &m);
readers++;

// write_lock
writers_waiting++;
while (writer_active || readers > 0)
    pthread_cond_wait(&can_write, &m);
writers_waiting--;
writer_active = true;

// write_unlock
writer_active = false;
if (writers_waiting > 0)
    pthread_cond_signal(&can_write);
else
    pthread_cond_broadcast(&can_read);
```
>
> **Trade-off:** a steady stream of writers can now starve readers. You have chosen whose wait to protect.

> [!question] Problem 3: The sleeping queue  
> `items` is a semaphore starting at 0. The queue has no size limit.
>
> 
>
```c
// consumer
pthread_mutex_lock(&lock);
sem_wait(&items);
job = dequeue();
pthread_mutex_unlock(&lock);

// producer
pthread_mutex_lock(&lock);
enqueue(job);
sem_post(&items);
pthread_mutex_unlock(&lock);
```
>
> 1. What happens if a consumer runs first?
> 2. After fixing that, add `close_queue()`: three consumers must finish all queued jobs and then exit. No jobs are added after closing.

> [!check]- Answer & Why  
> **1.** The consumer sleeps in `sem_wait` while holding `lock`. The producer blocks on `lock` and can never post. This is a deadlock. Wait for the count **first**, then take the lock.
>
> **2.** Post one extra unit on close, and have each exiting consumer pass it on. Return-value checks are omitted.
>
> 
>
```c
void close_queue(void) {
    pthread_mutex_lock(&lock);
    closed = true;
    pthread_mutex_unlock(&lock);
    sem_post(&items);
}

// each consumer
for (;;) {
    sem_wait(&items);
    pthread_mutex_lock(&lock);
    if (queue_empty() && closed) {
        pthread_mutex_unlock(&lock);
        sem_post(&items);        // pass it on
        break;
    }
    job = dequeue();
    pthread_mutex_unlock(&lock);
    run(job);
}
```
>
> **Why it drains:** a consumer exits only when the queue is empty *and* closed. Each job has its own unit, so the extra unit is left over only after the jobs are claimed.

> [!question] Problem 4: Borrowing three at once  
> A pool has 4 database connections, tracked by a semaphore starting at 4. Threads P and Q each need 3 and call `sem_wait` three times. Can this hang? Design a replacement.

> [!check]- Answer & Why  
> **Yes.** P takes 2 and Q takes 2. The value is 0, both need one more, and neither will release. Each `sem_wait` takes one unit, so the group of three is not taken all at once.
>
> Check and take the whole amount under one mutex hold:
>
> 
>
```c
// acquire(n), with n no larger than 4
pthread_mutex_lock(&m);
while (available < n)
    pthread_cond_wait(&freed, &m);
available -= n;
pthread_mutex_unlock(&m);

// release(n)
pthread_mutex_lock(&m);
available += n;
pthread_cond_broadcast(&freed);
pthread_mutex_unlock(&m);
```
>
> `broadcast` is needed because waiters may want different amounts. **Remaining risk:** many small requests can keep a large one waiting forever. Preventing that needs an admission policy, such as serving requests in arrival order.

### Novel Transfer Challenge

> [!question] The batching logger  
> **Specification:**
>
> - `log_record(r)` adds a record to an 8-slot buffer, blocking while it is full. It returns `false` after closing.
> - One flusher thread writes full batches of 8 to a slow disk.
> - On close, the flusher writes any partial batch and exits.
> - Threads must be able to fill the next batch while the disk is writing.
>
> **A teammate's draft:**
>
> 
>
```c
bool log_record(Record r) {
    pthread_mutex_lock(&m);
    while (count == CAP)
        pthread_cond_wait(&cv, &m);
    if (closed) { pthread_mutex_unlock(&m); return false; }
    buf[count++] = r;
    if (count == CAP)
        pthread_cond_signal(&cv);
    pthread_mutex_unlock(&m);
    return true;
}

void *flusher(void *arg) {
    pthread_mutex_lock(&m);
    while (!closed) {
        while (count < CAP)
            pthread_cond_wait(&cv, &m);
        write_to_disk(buf, count);
        count = 0;
        pthread_cond_signal(&cv);
    }
    pthread_mutex_unlock(&m);
    return NULL;
}

void close_logger(void) {
    pthread_mutex_lock(&m);
    closed = true;
    pthread_cond_signal(&cv);
    pthread_mutex_unlock(&m);
}
```
>
> Find the flaws, rewrite it, and argue safety and liveness.

> [!check]- Answer & Why  
> **Flaws**
>
> 1. **Close is ignored.** The flusher waits on `count < CAP` alone, so a partial batch is never written. If `closed` is set before the flusher starts, the outer loop also skips draining.
> 2. **Slow work under the lock.** No thread can add records during the disk write.
> 3. **One condition variable for two kinds of waiter.** After a flush, only one blocked logger is signalled. Others stay asleep, and a later signal meant for the flusher may wake one of them instead. It sees a full buffer and sleeps again, leaving everyone asleep.
>
> **Repair**
>
> 
>
```c
bool log_record(Record r) {
    pthread_mutex_lock(&m);
    while (count == CAP && !closed)
        pthread_cond_wait(&not_full, &m);
    if (closed) { pthread_mutex_unlock(&m); return false; }
    buf[count++] = r;
    if (count == CAP)
        pthread_cond_signal(&batch_ready);
    pthread_mutex_unlock(&m);
    return true;
}

void *flusher(void *arg) {
    Record batch[CAP];
    for (;;) {
        pthread_mutex_lock(&m);
        while (count < CAP && !closed)
            pthread_cond_wait(&batch_ready, &m);
        int n = count;
        bool done = closed;
        memcpy(batch, buf, n * sizeof(Record));
        count = 0;
        pthread_cond_broadcast(&not_full);
        pthread_mutex_unlock(&m);

        write_to_disk(batch, n);   // lock is free; n may be 0
        if (done)
            return NULL;
    }
}

void close_logger(void) {
    pthread_mutex_lock(&m);
    closed = true;
    pthread_cond_broadcast(&not_full);
    pthread_cond_signal(&batch_ready);
    pthread_mutex_unlock(&m);
}
```
>
> **Safety:** `count` stays between 0 and 8. Copying and resetting happen in one mutex hold, so no record is lost or duplicated in the handoff. One flusher writes batches in order.
>
> **Liveness:** every change that can make a predicate true has a waker. A full buffer wakes the flusher, emptying wakes all loggers, and closing wakes both.
>
> **Assumptions:** disk writes eventually return, woken threads eventually run, and the program joins the flusher before exiting.
>
> **Attack:** can one logger repeatedly lose the race for a free slot? Yes, in principle. This design does not guarantee fairness among loggers.
