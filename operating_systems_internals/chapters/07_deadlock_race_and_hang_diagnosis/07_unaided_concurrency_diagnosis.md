## Unaided Concurrency Diagnosis

### Advance Organizer

**Where you are.** Chapter 7, unit 50 of 61. You can read thread stacks, futex waits, scheduler evidence and race-detector reports. This unit combines them: given an unfamiliar failure, you name its class, prove it and fix it.

**Prerequisite refreshers**

- **Synchronization design (ch06.it05):** name the shared state, the predicate (the true-or-false condition a thread waits for), and who wakes the waiter.
- **Deadlock prevention (ch07.it02):** a single global lock order makes a wait-for cycle among those locks impossible.
- **Priority inversion (ch07.it03):** a high-priority thread can be delayed because a low-priority lock owner is not getting CPU time.
- **Hang evidence (ch07.it05):** thread stacks and futex waits show *where* each thread is waiting.
- **Finding races (ch07.it06):** ThreadSanitizer and KCSAN report data races on the paths that actually execute.

**The problem.** A bug report says "it hangs". That sentence fits at least four different mechanisms, and each needs a different fix.

> [!question] Entry Prediction  
> A service stops completing requests. In build 1, the process uses **0% CPU**. In build 2, it uses **200% CPU** (two full cores).
>
> Which build could be a **deadlock**: only 1, only 2, both, or neither? Write down your answer and one reason.

> [!check]- Answer & Why  
> **Both could be.** A deadlock is a closed cycle of waiting, and it says nothing about *how* the threads wait.
>
> - If two threads take two sleeping mutexes in opposite orders, both sleep, giving 0% CPU.
> - If they take two spinlocks in opposite orders, both spin, giving 200% CPU.
>
> Build 2 could also be something else entirely. CPU usage narrows the search but does not name the class.

---

### Concrete-to-Abstract Model

#### Two hangs that look alike from outside

Two threads each need locks `A` and `B`. The counter `done` records completed jobs. We call such a counter a **progress counter**: it rises only when useful work finishes.

```c
/* Version A: thread 1 (thread 2 takes B first, then A) */
for (;;) {
    pthread_mutex_lock(&A);
    pthread_mutex_lock(&B);
    done++;
    pthread_mutex_unlock(&B);
    pthread_mutex_unlock(&A);
}

/* Version B: thread 1 (thread 2 is the mirror image) */
for (;;) {
    pthread_mutex_lock(&A);
    if (pthread_mutex_trylock(&B) == 0) {   /* never sleeps */
        done++;
        pthread_mutex_unlock(&B);
    }
    pthread_mutex_unlock(&A);
}
```

In both versions, `done` stops rising.

#### Taking the measurements

Linux publishes facts about each thread as text files under `/proc` (files the kernel generates when you read them). `TID` means thread ID. Run this twice, 10 seconds apart, and subtract:

```sh
for t in /proc/5100/task/*; do          # 5100 = the process ID
  echo "TID ${t##*/}"
  grep -E '^State|ctxt_switches' "$t/status"
done
top -H -b -n 1 -p 5100                  # -H: one row per thread, with CPU time
```

The change between two samples is written $\Delta$. The period between them is the **window**.

| Version | TID | State | CPU time Δ | Voluntary Δ | Involuntary Δ | `done` Δ |
| --- | --- | --- | --- | --- | --- | --- |
| A | 5101 | S (sleeping) | 0 s | 0 | 0 | 0 |
| A | 5102 | S | 0 s | 0 | 0 | 0 |
| B | 5101 | R (runnable or running) | 9.9 s | 0 | 14 | 0 |
| B | 5102 | R | 9.9 s | 0 | 11 | 0 |

Next, `strace -f -p 5100` shows the system calls:

- **Version A:** thread 5101 sits in `futex(B, FUTEX_WAIT_PRIVATE, 2, ...)` and 5102 in the same call on `A`. The value 2 means "locked, with waiters". The mutex records show that 5102 owns `B` and 5101 owns `A`.
- **Version B:** nothing appears. Taking a free mutex and a failed try-lock both finish in user mode.

So A is a **deadlock**: 5101 → 5102 → 5101. B is a **livelock**: both threads keep acting, each undoes its attempt and retries, and neither finishes. No thread stays waiting on another, so there is no stable wait-for edge.

A real retry livelock often escapes by timing luck. It may therefore show as *almost* no progress for long stretches.

#### CPU and context-switch signatures

A **signature** is the pattern of state, CPU time and switch counts over a window. Recall that a voluntary switch means the thread gave up the CPU to wait. An involuntary switch means the kernel took the CPU away while the thread could still run.

| State | CPU time Δ | Voluntary Δ | Involuntary Δ | Plain reading |
| --- | --- | --- | --- | --- |
| S | about 0 | 0 | 0 | Asleep and never woken |
| S or R | small | large | small | Wakes, does a little, sleeps again |
| R | close to the window | about 0 | any (depends on competition) | Executing continuously |
| R | far below the window | about 0 | usually small | Wants the CPU and rarely gets it |
| D (uninterruptible) | about 0 | 0 | 0 | Stuck waiting inside the kernel; read its kernel stack |

A signature tells you what a thread is **doing**. It does not yet tell you **why**.

#### Failure-class discrimination

**Failure-class discrimination** means choosing one class by finding evidence that supports it *and* excludes its rivals.

| Class | What goes wrong | Decisive evidence | Typical fix |
| --- | --- | --- | --- |
| Deadlock | Each member waits for another in a cycle | Closed wait-for cycle | Global lock order |
| Livelock | Threads stay active but undo each other | Activity rises, completions do not, attempts repeat | Order the locks, or break the symmetry |
| Starvation | One thread is passed over while others progress | Repeated preference for others, long waits | Change the scheduling or admission policy |
| Lost wakeup | A thread sleeps although its event already happened | Predicate true, waiter asleep, no future waker | Check and sleep under one mutex, in a `while` |
| Race condition | Some interleaving breaks an invariant | Wrong result plus the interleaving that causes it | Protect the whole invariant-changing step |

A lost wakeup is technically a kind of race condition. Use the more specific name.

```mermaid
flowchart TD
    S["Work is stalled or results are wrong"] --> P{"Is useful work completing?"}
    P -->|"Yes, but results are wrong"| R["Race condition"]
    P -->|"Yes, but one thread gets little or none"| V["Starvation"]
    P -->|"No"| X{"Do CPU time or switch counts keep rising?"}
    X -->|"Yes"| C1{"Stable wait-for cycle?"}
    C1 -->|"Yes: spinning on each other"| D["Deadlock"]
    C1 -->|"No: attempt, undo, retry"| L["Livelock"]
    X -->|"No"| W{"Thread state?"}
    W -->|"R: wants CPU"| V
    W -->|"S or D: asleep"| C2{"Wait-for cycle?"}
    C2 -->|"Yes"| D
    C2 -->|"No"| Q{"Is the awaited predicate true?"}
    Q -->|"Yes"| LW["Lost wakeup"]
    Q -->|"No"| E["Undecided: find who should make it true"]
```

The diagram is a guide for the first pass, and the decisive evidence in the table still has to be shown.

**The invariant of a good diagnosis:** it states what is not progressing, what those threads do meanwhile, and why that will not reliably fix itself.

---

### Worked → Faded Practice + Misconception Repair

#### The root-cause-and-fix report

This extends your evidence-to-mechanism report with a fix and a test. A **root cause** is the specific code or policy decision that permits the failure.

1. **Measurements** over a stated window
2. **Class** and its decisive evidence
3. **Rivals ruled out**, each with a reason
4. **Mechanism:** the ordered steps that produce the failure
5. **Fix**, and why it removes the mechanism
6. **Verification:** a test that would expose a wrong diagnosis

#### Worked example: the job that never starts

```c
int ready = 0;   /* meant to be protected by m */

void *worker(void *x) {
    if (!ready) {                      /* L1: read without m */
        pthread_mutex_lock(&m);        /* L2 */
        pthread_cond_wait(&c, &m);     /* L3 */
        pthread_mutex_unlock(&m);
    }
    run_job();
    return NULL;
}

void *loader(void *x) {
    load_config();
    pthread_mutex_lock(&m);
    ready = 1;
    pthread_cond_signal(&c);
    pthread_mutex_unlock(&m);
    return NULL;
}
```

`main` starts both threads and joins them. Occasionally the program never finishes.

**Step 1: Measure.** Over 10 s, `main` (4100) and `worker` (4101) are in state S, with zero CPU time and zero new switches. `loader` has exited.  
*Why first:* this rules out anything that needs a thread to be executing.

**Step 2: Find where they wait.** The stacks show `main` in `pthread_join` for 4101, and `worker` in `pthread_cond_wait` called from L3.  
*Why:* this gives the wait-for edges.

**Step 3: Test for a cycle.** `main` → `worker` → no thread. Mutex `m` has no owner, because `pthread_cond_wait` released it.  
*Why:* no cycle means the deadlock explanation has no support.

**Step 4: Test the predicate.** A debugger such as `gdb` can attach to the process and print variables. `print ready` shows `1`.  
*Why:* this is the decisive measurement. The worker is asleep waiting for something that has already happened.

**Step 5: Reconstruct the interleaving.**

| Order | worker | loader |
| --- | --- | --- |
| 1 | reads `ready == 0` at L1 |  |
| 2 |  | locks `m`, sets `ready = 1` |
| 3 |  | signals `c`; no one is waiting, so nothing records the signal |
| 4 |  | unlocks `m`, exits |
| 5 | locks `m`, sleeps at L3 |  |

**Report**

- **Class:** lost wakeup.
- **Ruled out:** deadlock (no cycle), livelock (no activity), starvation (the worker is asleep, not runnable).
- **Root cause:** the predicate check and the sleep are not protected as one step. The unlocked read of `ready` is also a data race.
- **Fix:**

```c
pthread_mutex_lock(&m);
while (!ready)
    pthread_cond_wait(&c, &m);
pthread_mutex_unlock(&m);
```

- **Why it works:** the loader cannot set `ready` between the check and the sleep, because `pthread_cond_wait` unlocks and sleeps atomically. Either the worker sees `ready == 1`, or it is already waiting when the signal arrives. With several workers, use `pthread_cond_broadcast`.
- **Verification:** add a one-second sleep after L1 in the old code to force the bad order; it should hang. Then add the sleep inside the fixed loop, before the wait; it should finish.

#### Faded example: the upload that crawls

Two threads are pinned to CPU 2. `sampler` uses the real-time class `SCHED_FIFO` and runs `for (;;) sample();`. `uploader` is an ordinary thread. They share no locks.

| Thread | State | CPU time in 10 s | Voluntary Δ | Involuntary Δ | Items completed Δ |
| --- | --- | --- | --- | --- | --- |
| sampler | R | 9.5 s | 0 | 10 | millions |
| uploader | R | 0.5 s | 0 | 10 | 3 (normally 60) |

With default settings, Linux keeps about 5% of a CPU available to ordinary threads even when a real-time thread never sleeps.

Steps 1 (measurements) and 2 (progress) are given above.

> [!question] Complete the report  
> Supply the class, the rivals ruled out, the mechanism, the fix and the verification. Assume one sample per millisecond is enough.

> [!check]- Answer & Why  
> **Class:** starvation. `uploader` is runnable, gets about 5% of the CPU, and `sampler` progresses at its expense.
>
> **Ruled out:**
>
> - Deadlock and lost wakeup need a waiting thread, but `uploader` is in state R.
> - Livelock needs no useful progress, but `sampler` completes work and `uploader` creeps forward.
>
> **Mechanism:** a `SCHED_FIFO` thread that never blocks is preferred over ordinary threads on its CPU. Pinning prevents `uploader` from moving to an idle core. Its run-queue latency can approach 950 ms.
>
> **Fix:** make `sampler` sleep until its next period. `clock_nanosleep` with `TIMER_ABSTIME` sleeps until a stated clock time.
>
> 
>
```c
struct timespec next;
clock_gettime(CLOCK_MONOTONIC, &next);
for (;;) {
    sample();                              /* must take well under 1 ms */
    next.tv_nsec += 1000000;               /* +1 ms */
    if (next.tv_nsec >= 1000000000) {
        next.tv_nsec -= 1000000000;
        next.tv_sec++;
    }
    clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next, NULL);
}
```
>
> Removing the pinning is a useful extra safeguard, but it leaves a thread that wastes a whole core.
>
> **Verification:** `sampler` should now show many voluntary switches and much less CPU time. `uploader` should return to about 60 items per window.

#### Misconception repair

**Misconception 1: "A hang is a hang. Zero CPU and full CPU have the same cause."**

At **zero CPU**, nothing is executing. Ask what wake-up is missing and why nobody will deliver it. At **full CPU**, code is executing. Ask what loop cannot exit and why.

One root cause, such as inconsistent lock order, *can* produce either signature depending on the lock type. You must establish that from evidence.

**Misconception 2: "Zero CPU means deadlock, and full CPU means livelock."**

Both shortcuts fail. A lost wakeup sleeps without any cycle. A spinlock deadlock burns CPU with a cycle. A livelock that sleeps between retries uses very little CPU.

#### When this model breaks

| Situation | Why the first reading misleads | Extra measurement |
| --- | --- | --- |
| Server with no requests | Sleeping threads and no completions can be normal | Show that work is pending |
| Spinning thread | `strace` is silent because no system call occurs | Sample stacks several times with `gdb` |
| Timed wait | Periodic timeouts raise switch counts in an otherwise stuck thread | Check what each wake-up does |
| User-space futex deadlock | The kernel's hung-task detector watches D state, while these waiters are normally in S | Inspect user stacks and owners |
| `/proc/PID/status` only | Its switch counts describe the main thread alone | Read every `task/TID/status` |
| Several bugs at once | One explanation may cover only some threads | Account for every stuck thread |

---

### Exit Check (Production & Transfer)

Work without looking back. Write each answer before opening its key.

> [!question] 1. Causal explanation  
> A colleague says: "CPU is 0%, so this is a deadlock. Find the cycle." Explain the error. Name two other explanations for 0% CPU and the measurement that identifies each.

> [!check]- Answer & Why  
> 0% CPU shows only that threads are not executing. A deadlock additionally requires a closed wait-for cycle.
>
> - **Lost wakeup:** the waiter is asleep, there is no cycle, and its predicate is already true.
> - **Severe starvation:** the thread is in state R, not S, and waits on a run queue while others are preferred. Under default Linux settings it usually gets a little CPU, so measure over a long enough window.
>
> An idle program waiting for input also qualifies. Check whether work is actually pending.

> [!question] 2. Unseen trace: write the full report  
> Thread 1 calls `transfer(x, y, 5)` while thread 2 calls `transfer(y, x, 7)`.
>
> 
>
```c
void transfer(struct account *from, struct account *to, long amt) {
    for (;;) {
        pthread_mutex_lock(&from->m);
        if (pthread_mutex_trylock(&to->m) == 0) break;
        pthread_mutex_unlock(&from->m);
        usleep(10000);                     /* sleep 10 ms */
    }
    from->balance -= amt;
    to->balance += amt;
    pthread_mutex_unlock(&to->m);
    pthread_mutex_unlock(&from->m);
}
```
>
> Over 10 s, each thread uses 0.05 s of CPU, adds about 990 voluntary switches and no involuntary ones. No transfer completes. `strace` shows repeated 10 ms sleeps.

> [!check]- Answer & Why  
> **Measurements:** low CPU, about 990 voluntary switches per thread, zero completions in 10 s.
>
> **Class:** livelock. The threads keep waking and retrying, and every attempt is undone. About 10 s ÷ 10 ms = 1000 attempts matches the switch count.
>
> **Ruled out:** deadlock (each thread releases its lock, so no stable cycle), lost wakeup (the sleeps end on their own), starvation (neither thread is favored while the other progresses).
>
> **Mechanism:** each locks its first account, fails on the other, releases, sleeps the same 10 ms and repeats in step.
>
> **Fix:** give each account a unique `id` and always lock the lower one first.
>
> 
>
```c
struct account *lo = from->id < to->id ? from : to;
struct account *hi = lo == from ? to : from;
pthread_mutex_lock(&lo->m);
pthread_mutex_lock(&hi->m);
/* move the money, then unlock both */
```
>
> This assumes `from != to`; reject that case first. Both threads now contend for the same first lock, so no cycle or retry is possible. Random back-off would only make repeated collisions less likely.
>
> **Verification:** run the two opposing calls in a long loop and confirm that the completion counter keeps rising.

> [!question] 3. Unseen failure: clean tool report  
> An account balance sometimes becomes negative. CPU use is normal, and ThreadSanitizer reports nothing. Classify, give an interleaving and fix it.
>
> 
>
```c
int withdraw(long amt) {
    pthread_mutex_lock(&m);
    long seen = balance;
    pthread_mutex_unlock(&m);
    if (seen < amt) return 0;
    pthread_mutex_lock(&m);
    balance -= amt;
    pthread_mutex_unlock(&m);
    return 1;
}
```

> [!check]- Answer & Why  
> **Class:** race condition without a data race. Every access to `balance` is locked, so ThreadSanitizer has no unordered access to report. The decision and the update are still separable.
>
> **Interleaving:** balance is 100. Two threads each request 80. Both read 100 and pass the check. They subtract in turn, leaving −60.
>
> **Fix:** hold one lock across both the check and the update.
>
> 
>
```c
pthread_mutex_lock(&m);
int ok = balance >= amt;
if (ok) balance -= amt;
pthread_mutex_unlock(&m);
return ok;
```
>
> This preserves the invariant `balance >= 0` for every interleaving, given non-negative starting balance and amounts.

> [!question] 4. Not enough evidence  
> You have **one** snapshot: two threads in `futex(..., FUTEX_WAIT_PRIVATE, ...)` and 0% CPU. What can you conclude, and what do you measure next?

> [!check]- Answer & Why  
> You can conclude only that both are blocked at that instant. Healthy programs do this often.
>
| Next measurement | Result and meaning |
| --- | --- |
| Second sample plus progress counter and pending work | Completions rising means no overall hang |
| Owner of each awaited lock | A closed cycle means deadlock |
| Stacks and predicate values, if there is no cycle | True predicate with a sleeping waiter and no future waker means lost wakeup |
| If the predicate is false | Find the thread responsible for making it true, and see why it has not |
>
> A futex address alone does not tell you whether it belongs to a mutex, a condition variable, a semaphore or a thread join. The stack supplies that.

---

### Retention Anchors

**Core primitives**

- **Progress:** is useful work completing, and for whom?
- **Signature:** state, CPU time and both switch counts, compared across a window.
- **Reason:** cycle, retry pattern, scheduling or admission preference, missed event, or harmful interleaving.

**Causal edges**

- Closed wait-for cycle → deadlock, whether the threads sleep or spin.
- Attempt → undo → retry in step → livelock.
- Others repeatedly preferred → starvation.
- Event occurs between check and sleep → lost wakeup.
- Invariant-changing step split apart → race condition.

**Boundary conditions**

- CPU usage alone never names the class.
- One snapshot cannot show lack of progress.
- A clean race-detector run does not prove the program correct.
- When the evidence fits two classes, name the measurement that would separate them.
