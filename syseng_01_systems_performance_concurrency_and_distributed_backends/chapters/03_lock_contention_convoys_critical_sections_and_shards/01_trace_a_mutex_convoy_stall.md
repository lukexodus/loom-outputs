## Trace a Mutex Convoy Stall

### Advance Organizer

A session service normally answers quickly. One log write stalls for 10 ms and then recovers, yet requests arriving after the recovery are still slow. This unit explains that leftover slowness.

It opens the chapter on **lock contention**, which means threads wanting a lock that another thread already has. You will trace it one event at a time.

Three ideas you already have do the work here:

- **Mutex:** `pthread_mutex_lock` lets one thread own the mutex until that thread calls `pthread_mutex_unlock`.
- **Thread states** (from *Threads on Cores*): a thread is Running on a core, Runnable and waiting for a core, or Blocked and waiting for an event.
- **Off-CPU time** (from *Off-CPU Time*): time a thread spends not running is invisible to a CPU profile.

> [!question] Entry Prediction  
> Each request takes one mutex, normally holds it for 1 ms, and requests arrive every 4 ms. The first holder, T0, takes the mutex at t=0 and, because of a stall, does not unlock until t=11. A sleeping thread that is woken needs 1 ms to get back onto a core. Waiters are served in arrival order.
>
> A request arrives at **t=12**, 1 ms after the slow holder unlocked. How long does it wait for the mutex: 0 ms, 1 ms, or more? Write down a number before reading on.

> [!check]- Answer & Why  
> **4 ms.** Two earlier requests (arrived at t=4 and t=8) are still ahead of it. Each needs 1 ms to wake and 1 ms to do its work, so the newcomer gets in at t=16. The slow holder is gone, but its backlog is not.

### Intuition to Formalism (Concreteness Fading)

#### The concrete bug

```c
pthread_mutex_lock(&sessions_mu);
update_session(id);          /* normally the whole hold: 1 ms */
write(log_fd, line, len);    /* normally near-instant; once, stalls 10 ms */
pthread_mutex_unlock(&sessions_mu);
```

The code between lock and unlock is the **critical section**. For any one mutex, at most one thread can be inside at a time. The thread inside is the **holder**.

The holder does not have to be using a CPU. If `write` stalls, T0 is Blocked and still owns the mutex.

The times here are scaled up to milliseconds to keep the arithmetic easy. Real holds and wake-ups are often measured in microseconds, and the same reasoning applies.

#### A picture to hold on to

Think of a one-lane bridge. A truck stalls on it, and each car that arrives stops and switches off its engine. When the truck leaves, each car must restart before it can cross, and the next car does not begin restarting until the one ahead is off the bridge.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
> [!info]- Visual Pending (`ch03.it01.v1` — failed)
> *Removing the truck does not remove the line: each car still restarts and crosses one at a time.*
> Run `loom weave visuals syseng_01_systems_performance_concurrency_and_distributed_backends` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch03.it01.v1 -->

**How the picture maps:** the bridge deck is the critical section, the truck is the slow holder, a switched-off car is a Blocked thread, and the engine restart is the **wake-up delay**.

**Where it breaks:** cars on one lane cannot overtake. A standard Linux pthread mutex makes no promise of arrival order, so a thread that is already running can take the lock before the woken waiter gets there. The trace below assumes strict arrival order, with the mutex reserved for the woken thread.

#### Worked example: the trace

**Lock wait time** is the time from calling `pthread_mutex_lock` until that call returns with the mutex.

```mermaid
sequenceDiagram
    participant T0 as T0 (slow holder)
    participant M as Mutex
    participant T1
    participant T2
    participant T3
    T0->>M: t=0 lock, acquired
    Note over T0: write() stalls while holding the mutex
    T1->>M: t=4 lock, T1 becomes Blocked
    T2->>M: t=8 lock, T2 becomes Blocked
    T0->>M: t=11 unlock
    M-->>T1: t=11 wake T1 (now Runnable)
    T3->>M: t=12 lock, T3 becomes Blocked
    Note over T1: t=12 to 13 in critical section
    T1->>M: t=13 unlock
    M-->>T2: t=13 wake T2
    Note over T2: t=14 to 15 in critical section
    T2->>M: t=15 unlock
    M-->>T3: t=15 wake T3
    Note over T3: t=16 to 17 in critical section
```

| Thread | Calls lock | Enters | Unlocks | Lock wait |
| --- | --- | --- | --- | --- |
| T0 | 0 | 0 | 11 | 0 |
| T1 | 4 | 12 | 13 | **8** |
| T2 | 8 | 14 | 15 | **6** |
| T3 | 12 | 16 | 17 | **4** |
| T4 | 16 | 18 | 19 | **2** |
| T5 | 20 | 20 | 21 | 0 |

All times are in ms. Read the causes step by step:

1. **t=0 to 11:** T0 holds the mutex for 1 ms of normal work plus a 10 ms stall. T1 and T2 cannot enter, so they sleep.
2. **t=11:** unlocking makes T1 Runnable. It is not Running yet.
3. **t=11 to 12:** the mutex is reserved for T1, but nobody is executing the critical section. This gap is the price of waking a sleeper.
4. **t=12 to 17:** T3 arrives after the stall ended and still has to queue. Each turn costs 2 ms: 1 ms waking plus 1 ms working.
5. **t=19:** the queue is finally empty, 8 ms after the slow holder unlocked. T5 finds the mutex free and pays nothing.

This is **convoy formation**: one slow hold collects a line of waiters, and the threads then pass through the mutex one wake-up at a time, so the line lasts beyond its cause.

#### Faded example: your turn

Same rules (1 ms hold, 1 ms wake-up), but requests now arrive every 5 ms and T0 unlocks at t=13. T1 is done for you: it calls lock at t=5, enters at t=14, and waits 9 ms.

> [!question] Fill in the rest  
> Find the lock wait for T2 (arrives t=10), T3 (t=15), and T4 (t=20). When does the last queued thread unlock?

> [!check]- Answer & Why
>
> - **T2:** T1 unlocks at 15, T2 wakes and enters at 16. Wait = **6 ms**.
> - **T3:** it arrives at 15, behind T2. T2 unlocks at 17, so T3 enters at 18. Wait = **3 ms**.
> - **T4:** T3 unlocked at 19, so the mutex is free at t=20. Wait = **0 ms**.
>
> The last queued thread unlocks at **t=19**, 6 ms after the slow holder did. Each wait shrinks by 3 ms because arrivals are 5 ms apart while a turn takes only 2 ms.

#### The abstract rule

Let $h$ be the normal hold time, $w$ the wake-up delay, $g$ the gap between arrivals, and $R$ the moment the slow holder unlocks. The $k$-th thread already in line enters at:

$$
R + k\,w + (k-1)\,h
$$

Its lock wait is that entry time minus its arrival time. While there is a line, one thread gets through every $h + w$.

| Arrival gap | Before any stall | After a stall builds a line |
| --- | --- | --- |
| $g > h + w$ | No line | Line drains |
| $h < g < h + w$ | No line | **Line keeps growing** |
| $g < h$ | Line grows anyway | Line grows |

(At exactly $g = h + w$ the line neither grows nor shrinks.)

### First-Principles Mechanism & Misconceptions

#### Why the convoy sustains itself

Before the stall, arriving threads find the mutex free, stay on their cores, and never pay $w$. After the stall, arriving threads find it taken, go to sleep, and must be woken. Each turn now occupies the mutex for $h + w$ instead of $h$.

So the stall changes which path the threads take. It is the **trigger**. The repeated wake-ups are what **keep the line alive**.

#### Misconception 1: "Waiting threads still make progress in parallel"

**Predict:** eight threads run on an eight-core machine, and all want `sessions_mu`. How many can execute the critical section at once?

**Refute:** one. While it runs, the other seven are Blocked in the lock call and execute none of their request. Free cores do not let them in.

**Repair:** threads that need the same mutex take turns, however many cores exist. Threads that do not need it can still run in parallel.

This is why CPU use can look low while latency is high. An off-CPU profile shows wide blocked stacks under the mutex lock call (the exact internal function names depend on the C library). Those stacks show the **victims**. To find the root cause, you still need to learn what the holder was doing, here the stalled `write`.

#### Misconception 2: "The convoy vanishes when the slow holder unlocks"

**Predict:** in the worked trace, how many threads are waiting just after T0 unlocks at t=11?

**Refute:** two, and a third joins at t=12. Unlock hands the mutex to **one** waiter. It does not serve the whole line.

**Repair:** unlock ends the slow event. The backlog ends only when turns have outpaced arrivals for long enough.

#### Boundary conditions

- **No wake-up delay ($w = 0$):** the worked trace would still have a backlog, but T1, T2 and T3 would wait 7, 4 and 1 ms, and the line would clear at t=14 instead of t=19.
- **Busy cores:** a woken thread may sit Runnable for longer, which raises $w$.
- **Real mutexes:** because arrival order is not guaranteed, actual waits will differ from the table. A convoy may be milder, while an unlucky waiter may wait much longer. Measure it and do not assume the model's exact numbers.

### Contrasting Cases

#### Case A and Case B: same stall, different arrival gap

Both use $h = 1$, $w = 1$, and $R = 11$.

|  | Case A: $g = 4$ ms | Case B: $g = 1.5$ ms |
| --- | --- | --- |
| Waiting at t=11 | 2 | 7 |
| Turns vs. arrivals | Turns are faster | Arrivals are faster |
| Waiting at t=71 | 0 | 17 |
| Outcome | Clears by t=19 | Never clears at this load |

In Case B, a request arriving at t=60 is 40th in line counting from the unlock. It enters at $11 + 40 + 39 = 90$ and waits **30 ms**, three times the length of the original stall.

Case B assumes each request has its own thread and arrivals do not slow down (open-loop load). A closed-loop load generator would send less while the service was stuck, which could hide the problem.

#### Case C: a convoy with no slow line of code

The operating system can **preempt** a holder, meaning it takes the core away while the thread still wants to run. The holder is then Runnable, not Blocked, but it still owns the mutex. A line forms in the same way.

#### Non-example: many slow requests, no convoy

Seven threads each wait in `read` for a slow database reply on their own connection, with no shared mutex.

|  | Convoy | Independent slow reads |
| --- | --- | --- |
| What each thread waits for | The same mutex | Its own reply |
| Do the waits overlap freely? | Waiting overlaps, but entry is one at a time | Yes, and so can completion |
| When the slow event ends | Line drains turn by turn | Threads with replies can all proceed, given free cores |

Both show large off-CPU time. The blocked stack and what happens during recovery tell them apart.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> The slow holder has unlocked and now runs at normal speed. Why can the line persist, or even grow?

> [!check]- Answer & Why  
> Waiters are asleep, so every handoff adds a wake-up delay. Each turn takes $h + w$. If new threads arrive more often than once per $h + w$, the line grows. If they arrive less often, it drains, but only gradually.

> [!question] 2. Discrimination  
> **Service X:** 16 threads are blocked in the mutex lock call. The one slow `write` by the holder has returned, but latency stays high for another 40 ms.  
> **Service Y:** 16 threads are blocked in `read` on separate database connections. All finish within 1 ms of the database recovering.  
> Which is a convoy, and what gives it away?

> [!check]- Answer & Why  
> **X.** Its threads queue for one shared mutex, and the delay continues after the trigger is gone. Y's threads were slow at the same time but were not waiting on each other.

> [!question] 3. Novel transfer  
> A metadata service has $h = 20$ µs, $w = 30$ µs, and one request every 40 µs, each on its own thread. A holder takes the mutex at t=0, is preempted for 4 ms, and unlocks at t=4020 µs. Waiters are served in order.  
> (a) How many threads are waiting at the unlock? (b) How long does the last of them wait in total? (c) Will the line clear?

> [!check]- Answer & Why  
> **(a) 100.** Arrivals at 40, 80, …, 4000 µs all come before the unlock.
>
> **(b) 5000 µs, or 5 ms.** It enters at $4020 + 100(30) + 99(20) = 9000$ µs and arrived at 4000 µs. It spent almost none of the preemption in line, yet waits longer than the 4 ms preemption itself.
>
> **(c) No.** A turn takes 50 µs and arrivals come every 40 µs. Before the preemption there was no line, because $h = 20$ µs is well under the 40 µs gap. This is the middle row of the rule table.

> [!question] 4. Spiral link: thread states and diagnosis  
> In the worked trace, give the states of T1, T2 and T3 at **t=13.5**. Then explain why a CPU profile alone could not show this stall well.

> [!check]- Answer & Why
>
> - **T1:** it unlocked at t=13 and is no longer part of the line. It may be Running other code, but the trace does not say.
> - **T2:** **Runnable.** It was woken at 13 and gets a core at 14.
> - **T3:** **Blocked.** It is still waiting for its turn.
>
> A CPU profile samples threads while they run. Blocked and Runnable time goes missing from it. Use off-CPU evidence for the blocked waits, account for time spent waiting for a core, and then trace the waits back to what the holder was doing.

### Retention Anchors

**Primitives**

- **Critical section:** code run while holding a mutex, by one thread at a time.
- **Lock wait time:** from calling lock until you own the mutex, including wake-up delay.
- **Convoy formation:** a line of waiters that passes through one wake-up at a time and outlives its trigger.

**Causal edges**

- Slow or preempted holder → arrivals sleep → each handoff costs $h + w$ → backlog persists.
- $g > h + w$ → line drains. $g < h + w$ → line grows.
- Wide lock-wait stacks → find what the **holder** was doing.

**Refuted**

- Threads waiting for one mutex do **not** progress through its critical section in parallel.
- Unlocking by the slow holder does **not** dissolve the line.
