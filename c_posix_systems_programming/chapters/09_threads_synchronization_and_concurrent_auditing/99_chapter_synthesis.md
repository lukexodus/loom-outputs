## Chapter 9 Synthesis: Threads, Synchronization, and Concurrent Auditing

[Inference] Labeling note: the connections, scenarios, and answers below are my deductions from the five units' retention anchors. Where a statement is a diagnosis from symptoms, I tag it. I cannot verify the code snippets by compiling or running them. They are teaching sketches.

**How to use this sheet:** First try each problem from memory, without looking at the anchors. Then open the answer. If you miss one, name the prerequisite you were missing (for example, "I forgot that `counter++` has a gap") and revisit that unit before moving on.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Thread: own stack and registers, shares globals, heap, fds"] --> B["create and join order the accesses around them"]
  A --> C["Several threads write one shared variable"]
  C --> D["counter++ is load, add, store with a gap"]
  D --> E["Data race: conflicting accesses with no ordering"]
  E --> F["Lost updates and undefined behavior"]
  F --> G["Mutex and critical section add the missing ordering"]
  G --> H["Invariant true at lock, restored before unlock"]
  H --> I["Waiting for a state change: condvar plus predicate in a while loop"]
  I --> J["Bounded queue: count, closed flag, broadcast at close"]
  G --> K["Misuse: early return, unlocked access, I/O under lock"]
  K --> L["Permanent block or serialized threads"]
  G --> M["Two locks taken in inconsistent order"]
  M --> N["Deadlock: circular wait"]
  N --> O["One global lock order breaks the cycle"]
  I --> P["Missing broadcast or if instead of while"]
  P --> Q["Hang: all threads in cond_wait, no mutex owner"]
  F --> R["Audit with TSan or Helgrind: races and lock-order reports"]
  N --> S["GDB hang triage: threads, backtraces, lock owners"]
  Q --> S
  J --> T["Capstone: compose all pieces, audit after each milestone"]
  O --> T
  R --> T
  S --> T
```

**Reading the map:** The chapter is one story. Threads share memory (top). Sharing writes without ordering causes races (left side). Mutexes add ordering, and condition variables add waiting on top of mutexes. Each tool can be misused in its own way, and the audit tools and GDB catch those misuses.

### Side-by-Side Discrimination Table

**Table A: Three symptoms that look alike from the outside**

|  | Data race | Deadlock | Lost wakeup |
| --- | --- | --- | --- |
| What you see | Wrong totals, odd values, or "works on my machine" | Program hangs | Program hangs |
| Cause | Conflicting accesses with no ordering between them | Circular wait among locks (all four conditions hold) | A waiter sleeps and nobody changes or signals its predicate again |
| GDB view (from the anchors) | Usually not a hang at all | Threads blocked on mutexes, and `__owner` fields form a loop | Every thread in `pthread_cond_wait`, no mutex owner |
| Best first tool | TSan or Helgrind | `thread apply all bt`, then follow `__owner` | `thread apply all bt`, then check who should have broadcast |
| Fix | Make every access go through a lock (or other ordering) | One global lock order, ids not pointer `<` | `while` loop, signal the right condvar, `broadcast` at close or shutdown |
| What a clean run proves | Nothing | Nothing | Nothing |

**Table B: Confusable pairs**

| Choose A | when | Choose B | when | Failure if confused |
| --- | --- | --- | --- | --- |
| `pthread_join` | You need to wait for a thread and collect its return pointer | Returning from `main` | Never as a substitute for join | `main` returning ends the process and all threads, so work is cut off |
| Mutex alone | You need exclusive access to data | Mutex + condvar + predicate | A thread must sleep until data changes | Busy-waiting, or a thread that sleeps with no way to be woken |
| `pthread_cond_signal` | One waiter can make progress on *that predicate* | `pthread_cond_broadcast` | Many waiters may proceed (shutdown, start gate, close) | `signal` at shutdown wakes one waiter, so `pthread_join` hangs |
| `while (!predicate)` | Always around `pthread_cond_wait` | `if (!predicate)` | Never | Another thread takes the item first, or a spurious wakeup occurs, and you proceed on a false predicate |
| Lock as late and release as early as possible | Keeps others waiting less | Releasing before the invariant is restored | Never | Other threads see half-updated data |
| Short critical section | Only memory work inside | Lock held across slow I/O | Avoid | Other threads serialize (about 4x slower in the unit's experiment) |
| One heap block per thread, one owner who frees | Passing per-thread arguments | `&i` of a loop variable | Never | The loop mutates the slot, or its frame is gone, before the thread reads it |
| TSan build | Hunting races and lock-order conflicts | ASan or Valgrind build | Memory errors and leaks | They cannot be combined, so use separate builds and runs |

### Interleaved Practice Set

> [!question] **Problem 1: The "simple" sum**  
> This program should print `0 + 1 + 2 + 3 = 6`. Find every concurrency bug and say which kind it is. Then describe a fix without changing the goal.
>
> 
>
```c
int total = 0;

void *work(void *p) {
    int id = *(int *)p;
    total += id;
    return NULL;
}

int main(void) {
    pthread_t t[4];
    for (int i = 0; i < 4; i++)
        pthread_create(&t[i], NULL, work, &i);
    for (int i = 0; i < 4; i++)
        pthread_join(t[i], NULL);
    printf("%d\n", total);
}
```

> [!check]- Answer & Why  
> **Bug 1: `&i` as the argument.** `i` is one slot that the loop keeps changing. `pthread_create` returns before the new thread reads its argument, so a thread may read a later value of `i`, or the loop may have ended. Fix: give each thread its own heap block (or an element of a heap array) holding its id. One owner, here `main`, frees after the joins.
>
> **Bug 2: `total += id` from four threads.** This is a read-modify-write (load, add, store) on one shared variable with no ordering, so it is a data race and therefore undefined behavior. Fix: bundle a mutex with `total`, and update it inside lock/unlock with the shared state restored before the unlock.
>
> **What is already correct:** The `printf` after the joins is not a race, because `pthread_join` orders the workers' writes before it. The program also does not return from `main` early, because it joins first.
>
> **Why this matters:** Two bugs from two different units can hide each other. A run that prints `6` proves nothing, because races are timing-dependent.

> [!question] **Problem 2: The shutdown that never finishes**  
> A bounded queue has one producer and three consumers. Each consumer loops: lock, `while (count == 0) pthread_cond_wait(...)`, take an item, unlock. When the producer finishes, it sets `closed = 1` and calls `pthread_cond_signal(&not_empty)` once. The program prints all items, but `main` hangs in `pthread_join`. In GDB, every consumer is in `pthread_cond_wait` and the queue mutex has no owner.
>
> (a) Is this a deadlock? (b) What are the two defects? (c) What would the fixed wait loop and close routine look like?

> [!check]- Answer & Why  
> **(a)** [Inference] It is not a lock-cycle deadlock. The anchors say a hang with every thread in `pthread_cond_wait` and no mutex owner is a lost wakeup, and that matches the symptoms here. No thread holds a mutex that another needs, so there is no cycle.
>
> **(b)** Defect 1: the predicate does not include `closed`, so a consumer that wakes with an empty queue and `closed == 1` goes back to sleep. Defect 2: `signal` wakes only one waiter, but the close event frees *all* of them.
>
> **(c)** The wait loop becomes `while (count == 0 && !closed) pthread_cond_wait(...)`. After the loop, a consumer that finds `count == 0 && closed` unlocks and exits. Closing sets `closed` while holding the mutex and then calls `pthread_cond_broadcast(&not_empty)`. Also, destroy the queue only *after* joining all threads, because destroying earlier is undefined behavior.
>
> **Why:** A condvar remembers nothing. The shared variables (`count`, `closed`) are the memory, and every predicate must be read and written only with the mutex held.

> [!question] **Problem 3: The log that eventually freezes**  
> Four threads call `log_add`, and another thread calls `log_count` for a status display. After the log fills up, every thread that calls `log_add` hangs. TSan also prints a warning naming `log_count`.
>
> 
>
```c
void log_add(Log *L, int v) {
    pthread_mutex_lock(&L->m);
    if (L->n >= LOG_CAP) return;
    L->a[L->n++] = v;
    pthread_mutex_unlock(&L->m);
}

int log_count(Log *L) { return L->n; }
```
>
> Explain both symptoms and give the repaired code.

> [!check]- Answer & Why  
> **Hang:** The early `return` leaves the mutex locked, and the first thread to reach it never releases it. Every later `log_add` blocks on `pthread_mutex_lock` forever.
>
> **TSan warning:** `log_count` reads `L->n` without the lock while `log_add` writes it under the lock. A lock protects data only if *every* access takes it, including reads, so this is a data race and therefore undefined behavior.
>
> **Repair (single unlock path, all accesses locked):**
>
> 
>
```c
void log_add(Log *L, int v) {
    pthread_mutex_lock(&L->m);
    if (L->n < LOG_CAP)          /* check and write in ONE critical section */
        L->a[L->n++] = v;
    pthread_mutex_unlock(&L->m);
}

int log_count(Log *L) {
    pthread_mutex_lock(&L->m);
    int n = L->n;
    pthread_mutex_unlock(&L->m);
    return n;
}
```
>
> **Why:** The check (`n >= LOG_CAP`) and the action (write) must sit in one critical section, otherwise the check can go stale. The capstone's "single exit" habit prevents leaks of both memory and locks.

> [!question] **Problem 4: Two accounts, one clean report**  
> `transfer(a, b)` locks `a->m`, then `b->m`, moves money, and unlocks both. Your teammate runs the program under TSan, sees no warnings, and says "ship it." Later the program occasionally hangs under load.
>
> (a) Why can the hang happen? (b) Why does the clean report not contradict it? (c) How do you fix it, and how do you make the audit meaningful?

> [!check]- Answer & Why  
> **(a)** One thread runs `transfer(x, y)` while another runs `transfer(y, x)`. Each can take its first lock and then wait for the other's, which is a circular wait. The other three conditions (mutual exclusion, hold-and-wait, no preemption) are already present, so the cycle closes the loop. It depends on timing, so it appears only occasionally.
>
> **(b)** Dynamic tools judge only the executions they observe. A clean report means "none found on these workloads," not "none exist." [Inference] The test workload may never have run opposite-direction transfers at the same time.
>
> **(c)** Give each account an integer id and always lock the lower id first (not `<` on unrelated pointers). Handle the `a == b` case separately, because locking the same default mutex twice in one thread is undefined in POSIX and hangs on glibc. For the audit, include opposite-direction transfers in the workload and also try Helgrind or TSan's lock-order reporting, then confirm that GDB triage shows no owner cycle if a hang still occurs.
>
> **Why:** One global order removes the cycle, so deadlock cannot occur even though the other three conditions still hold. Also keep slow work such as I/O out of the critical section, which the capstone calls I4.

### Novel Transfer Challenge

> [!question] **The countdown latch**  
> You have not seen this tool before. A **latch** lets one thread wait until N other threads each report "done." Build it from this chapter's pieces only.
>
> Interface: `latch_init(l, n)`, `latch_done(l)` (called once by each worker), `latch_wait(l)` (called by `main`, and possibly by several threads).
>
> (a) Name the shared state and the predicate. (b) Write `latch_done` and `latch_wait`. (c) Should `latch_done` use `signal` or `broadcast`, and why? (d) State the invariant. (e) When is it safe to destroy the latch?

> [!check]- Answer & Why  
> **(a)** Shared state: an integer `remaining`, a mutex, and a condvar, bundled in one struct. Predicate: `remaining == 0`. Waiters sleep while `remaining > 0`.
>
> **(b)** A sketch (I have not compiled it):
>
> 
>
```c
typedef struct {
    pthread_mutex_t m;
    pthread_cond_t  cv;
    int remaining;
} Latch;

void latch_done(Latch *l) {
    pthread_mutex_lock(&l->m);
    l->remaining--;
    if (l->remaining == 0)
        pthread_cond_broadcast(&l->cv);
    pthread_mutex_unlock(&l->m);
}

void latch_wait(Latch *l) {
    pthread_mutex_lock(&l->m);
    while (l->remaining > 0)
        pthread_cond_wait(&l->cv, &l->m);
    pthread_mutex_unlock(&l->m);
}
```
>
> **(c)** Use `broadcast`. The single event "count reached zero" can free many waiters at once, just like shutdown and the start gate in the chapter's decision table. With `signal`, only one waiter would wake and the others would hang.
>
> **(d)** At every unlock, `0 <= remaining <= n`. The `while` loop rechecks the predicate, which also covers spurious wakeups. If a waiter arrives after the count already hit zero, it finds the predicate true and never sleeps, which is why the state lives in `remaining` rather than in the signal.
>
> **(e)** Destroy it only after every thread that touches it has been joined (or is otherwise known to be finished). Destroying a mutex or condvar earlier is undefined behavior, as in the bounded queue. Pass the latch to workers as a pointer to something that outlives them, such as a heap block or a variable in `main` that is not left before the joins, and never a pointer to a short-lived stack slot.
>
> **Why this transfers:** It is the bounded queue with the data stripped away. It is the same mutex, condvar, predicate-in-shared-variable, and `while` loop, with `broadcast` because one change frees many. To audit it, run it under TSan with several waiters, since the tools see only the paths you execute.
