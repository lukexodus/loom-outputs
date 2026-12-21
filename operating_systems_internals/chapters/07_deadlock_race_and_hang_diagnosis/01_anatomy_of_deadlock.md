## Anatomy of Deadlock

### Advance Organizer

You have built tools that make threads **wait on purpose**. This chapter is about waiting that goes wrong. This unit answers one diagnostic question:

> Given a record of who took what, and who is waiting for what, can these threads ever move again?

A **deadlock** is a set of threads in which each one is waiting for something that only another thread in the same set can provide. None of them ever proceeds.

| You already know | What this unit adds | Coming next |
| --- | --- | --- |
| Mutexes, semaphores, blocked threads | How to prove that waiting is permanent | How to design so it cannot happen |

Three refreshers:

- **Graphs and cycles:** a directed graph is a set of nodes joined by one-way arrows, and a cycle is a path along the arrows that returns to where it started.
- **Mutexes:** a mutex lets one thread at a time into a critical section, and a second thread calling lock blocks until the mutex is unlocked.
- **Semaphores:** a semaphore is a counter where *wait* takes one unit (blocking if none is left) and *post* returns one.

> [!question] Entry Prediction  
> Each call below locks both accounts before touching them.
>
> 
>
```c
void transfer(struct account *from, struct account *to, long amt) {
    pthread_mutex_lock(&from->lock);
    pthread_mutex_lock(&to->lock);
    from->balance -= amt;
    to->balance   += amt;
    pthread_mutex_unlock(&to->lock);
    pthread_mutex_unlock(&from->lock);
}
```
>
> Thread T1 runs `transfer(&a, &b, 10)` while T2 runs `transfer(&b, &a, 5)`. The program has passed 10,000 test runs. Can it still stop forever? Write down the exact order of events, or your reason why it cannot.

> [!check]- Answer & Why  
> **Yes, it can.** T1 locks `a`. T2 locks `b`. T1 asks for `b` and blocks. T2 asks for `a` and blocks.
>
> Each thread would release its lock only *after* getting the other one. There is no crash and no error message. The 10,000 passing runs only show that this interleaving did not happen in those runs.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Make it happen

This program forces the bad interleaving. `A` and `B` stand for the two account locks.

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static pthread_mutex_t A = PTHREAD_MUTEX_INITIALIZER;
static pthread_mutex_t B = PTHREAD_MUTEX_INITIALIZER;

struct job { const char *who, *n1, *n2; pthread_mutex_t *m1, *m2; };

static void *run(void *arg) {
    struct job *j = arg;
    pthread_mutex_lock(j->m1);
    fprintf(stderr, "%s got %s\n", j->who, j->n1);
    usleep(100000);   /* 100 ms: time for the other thread to take its first lock */
    fprintf(stderr, "%s wants %s\n", j->who, j->n2);
    pthread_mutex_lock(j->m2);
    fprintf(stderr, "%s got %s\n", j->who, j->n2);
    pthread_mutex_unlock(j->m2);
    pthread_mutex_unlock(j->m1);
    return NULL;
}

int main(void) {
    struct job j1 = {"T1", "A", "B", &A, &B};
    struct job j2 = {"T2", "B", "A", &B, &A};
    pthread_t t1, t2;
    pthread_create(&t1, NULL, run, &j1);
    pthread_create(&t2, NULL, run, &j2);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    fprintf(stderr, "done\n");
    return 0;
}
```

Compile and run it. The `timeout 3` command kills the program if it is still running after 3 seconds, and reports that with exit status 124.

```text
$ gcc -Wall -Wextra -pthread deadlock.c -o deadlock
$ timeout 3 ./deadlock; echo "exit=$?"
T1 got A
T2 got B
T1 wants B
T2 wants A
exit=124
```

The T1 and T2 lines may appear in a different order. `done` does not appear. The sleep does not create the bug. It only makes a rare timing very likely.

#### Step 2: Draw it

An **allocation graph** has two kinds of node, threads and resources. A *resource* is anything a thread can hold and others must wait for.

- Thread → resource means "wants it and is blocked".
- Resource → thread means "is held by".

```mermaid
flowchart LR
    T1((T1)) -- wants --> B[mutex B]
    B -- held by --> T2((T2))
    T2 -- wants --> A[mutex A]
    A -- held by --> T1
```

A **wait-for graph** removes the resource nodes. It keeps only threads, with an arrow from each **waiter** to the thread **holding** what it wants.

```mermaid
flowchart LR
    T1((T1)) -- "waits for (B)" --> T2((T2))
    T2 -- "waits for (A)" --> T1
```

#### Step 3: Worked example, from lock events to verdict

Four threads wrote this timestamped log.

```text
t(ms)  thread  event
0.10   T1      lock(A)   acquired
0.12   T3      lock(C)   acquired
0.15   T2      lock(B)   acquired
0.18   T3      unlock(C)
0.20   T1      lock(C)   acquired
0.25   T4      lock(A)   blocks
0.30   T1      lock(B)   blocks
0.35   T2      lock(C)   blocks
0.40   T3      lock(B)   blocks
```

**Replay the log in order.** Keep two lists: what is held, and who is waiting. A graph built from leftover, outdated facts is wrong.

| After t | Holder of A | Holder of B | Holder of C | Waiting | Why the lists changed |
| --- | --- | --- | --- | --- | --- |
| 0.15 | T1 | T2 | T3 | none | Three successful locks |
| 0.18 | T1 | T2 | free | none | Unlock **erases** T3's hold |
| 0.20 | T1 | T2 | T1 | none | T1 takes the freed C |
| 0.25 | T1 | T2 | T1 | T4 on A | A blocked call adds a wait, not a hold |
| 0.40 | T1 | T2 | T1 | T4 on A, T1 on B, T2 on C, T3 on B | Every later call blocks |

**Turn each wait into an arrow** by looking up the current holder.

```mermaid
flowchart LR
    T4((T4)) -- A --> T1((T1))
    T1 -- B --> T2((T2))
    T2 -- C --> T1
    T3((T3)) -- B --> T2
```

**Follow the arrows.** A thread blocked on a mutex waits for exactly one mutex, so it has at most one outgoing arrow. Starting anywhere, you either reach a thread with no outgoing arrow or revisit a thread. Here T4 → T1 → T2 → T1 revisits T1.

**Report the evidence:**

- **Snapshot:** t = 0.40 ms.
- **Cycle:** T1 → T2 (mutex B, lines 0.15 and 0.30) and T2 → T1 (mutex C, lines 0.20 and 0.35).
- **Also stuck:** T4 and T3. They are not on the cycle, but their chains lead into it.
- **Verdict:** deadlock. The cycle is the cause, and T4 and T3 are its victims.

#### Step 4: Faded example

> [!question] Finish the replay
>
> 
>
```text
t(ms)  thread  event
1.0    P       lock(X)   acquired
1.1    Q       lock(Y)   acquired
1.2    R       lock(Z)   acquired
1.3    P       lock(Y)   blocks
1.4    Q       lock(Z)   blocks
1.5    R       unlock(Z)
1.6    Q       lock(Z)   acquired
1.7    R       lock(X)   blocks
```
>
> Done for you, up to t = 1.3: P holds X, Q holds Y, R holds Z, and there is one arrow, P → Q.
>
> Your turn: apply lines 1.4 to 1.7, list the holders and arrows at t = 1.7, and give a verdict.

> [!check]- Answer & Why  
> **Holders:** X is held by P, Y by Q, and Z by Q.
>
> **Arrows:** P → Q (wants Y) and R → P (wants X). Q has no arrow because its wait ended at 1.6.
>
> **Verdict:** no deadlock at t = 1.7. The chain R → P → Q ends at Q, which is not waiting.
>
> **The trap:** combining Q → R (true at 1.4) with R → P (true at 1.7) and P → Q produces a cycle that never existed. All arrows in a cycle must be true **at the same instant**.

#### Step 5: The general rule

Deadlock requires all four of these conditions (often called the Coffman conditions).

| Condition | Plain meaning | In the transfer program |
| --- | --- | --- |
| **Mutual exclusion** | A resource can be held by only a limited number of threads at once | One holder per account lock |
| **Hold and wait** | A thread keeps what it has while blocked asking for more | T1 keeps A while asking for B |
| **No preemption** | A held resource is not forcibly taken away; its holder must give it back | Nothing takes A from T1 |
| **Circular wait** | The waiting forms a closed loop | T1 → T2 → T1 |

"No preemption" here is about **resources**, not the CPU. The timer can still take the CPU from a thread, but that thread keeps its mutexes.

A **necessary** condition is one that must be true for the outcome to happen. A **sufficient** condition guarantees it. Each of the four is necessary. The transfer code permits the first three on every run, yet most runs finish, because the loop forms only under some interleavings.

### First-Principles Mechanism & Misconceptions

#### Why a cycle of mutex waits never resolves

Take a cycle $T_1 \to T_2 \to \dots \to T_n \to T_1$. For $T_1$ to move, $T_2$ must unlock. $T_2$ can reach its unlock only after its own lock call returns, which needs $T_3$ to unlock, and so on back to $T_1$. Each thread would have to move before it can move, so **there is no possible first mover**.

The kernel does not rescue them in this program. A contended pthread mutex puts the caller to sleep with a futex wait. The thread leaves the run queue and sits on a wait queue until woken. The wake would come from the holder's unlock, and the holder never reaches it. Time slices and fairness only choose among **runnable** threads.

This is what makes a **cycle evidence**. With one holder per resource, open-ended waits (no time limit), and release only by the holder, a cycle in one snapshot proves permanent blocking.

#### Why each condition is necessary

| Suppose this were false | Why the stall breaks |
| --- | --- |
| Mutual exclusion | T1 could hold B alongside T2, so T1 would not wait |
| Hold and wait | A waiting thread would hold nothing, so no arrow could point to it and no loop could pass through it |
| No preemption | B could be taken from T2 and given to T1 |
| Circular wait | Every chain would end at a thread that is not waiting, and that thread can act |

#### Misconception 1: "A long wait is a deadlock"

> [!question] Predict  
> T2 has been blocked on mutex M for 30 seconds. T1 holds M and is in uninterruptible sleep, waiting for a very slow disk read. Is this a deadlock?

> [!check]- Answer & Why  
> **Refute:** no. The graph is T2 → T1, and T1 waits for no thread in the set. When the read completes, T1 continues and unlocks M.
>
> The same holds if T1 is runnable but getting no CPU, for example because its cgroup quota is throttling it. T1 is delayed, but no loop exists.
>
> **Repair:** do not ask "how long has it waited?" Ask "**who has to act, and what is that thread waiting for?**" A cycle that formed 1 µs ago is already a deadlock. A 30-second chain with no cycle is not. If the disk never answered, the program would hang, but the cause would be the device, not circular waiting.

#### Misconception 2: "A deadlock needs exactly two threads"

> [!question] Predict  
> In the faded example, delete line 1.5 (the unlock) and line 1.6. Q stays blocked on Z. Check each **pair** of threads: does any pair wait for each other? Is there a deadlock?

> [!check]- Answer & Why  
> **Refute:** no pair waits for each other, yet all three are stuck: P → Q → R → P.
>
> A cycle can have any length. It can even have length **one**: a thread that locks a normal pthread mutex (`PTHREAD_MUTEX_NORMAL`) it already holds blocks waiting for itself.
>
> **Repair:** trace whole chains. Checking pairs is not enough.

#### Boundary 1: several units of a resource

A semaphore can represent several interchangeable **units**, such as two identical buffers. Now a waiter can be satisfied by *any* holder returning a unit.

Here a semaphore `buffers` starts at 2, and M is a mutex.

```mermaid
flowchart LR
    T1((T1)) -- wants --> BUF["buffers: 2 units, 0 free"]
    BUF -- "1 unit held by" --> T2((T2))
    BUF -- "1 unit held by" --> T3((T3))
    T2 -- wants --> M[mutex M]
    M -- held by --> T1
```

There is a cycle: T1 → buffers → T2 → M → T1. But T3 is not waiting. It can post its buffer, which lets T1 continue and later unlock M, which lets T2 continue. **A cycle, but no deadlock.**

With multiple units, use the **cross-off test**:

1. Find a thread that is not waiting, or whose request can be met by the free units.
2. Assume it finishes, add everything it holds to the free units, and cross it off.
3. Repeat. Any threads you cannot cross off are deadlocked.

Here you cross off T3 (1 buffer free), then T1 (M and the buffer free), then T2. Everyone is crossed off.

The test is optimistic: it assumes a crossed-off thread asks for nothing more. So success means "not deadlocked **in this snapshot**", not "can never deadlock".

A semaphore stores only a number, not who took the units. You must get that from the code or the log. The test also assumes that only those holders will post units back.

#### Boundary 2: what the graph cannot see

An arrow needs a **known thread that must act**. A thread waiting on a condition variable or an event semaphore may have no such thread, or you may not know which it is. After a lost wakeup, a thread can sleep forever with no cycle anywhere. So **"no cycle" does not prove that the program will progress**.

Also, a missing log line can create a false arrow or hide a real one. And if the locks are spinlocks, deadlocked threads keep running or stay runnable instead of sleeping. The loop of waiting is the same.

### Contrasting Cases

**Case 2 code.** `pool` starts at 2, and two threads run this:

```c
sem_wait(&pool);   /* first unit  */
sem_wait(&pool);   /* second unit */
use_both();
sem_post(&pool);
sem_post(&pool);
```

|  | Case 1: two mutexes | Case 2: one semaphore pool | Case 3 (non-example): buffers | Case 4 (non-example): queue |
| --- | --- | --- | --- | --- |
| Situation | T1 holds A, wants B; T2 holds B, wants A | T1 and T2 each hold 1 unit, want 1 more | T3 holds a buffer and can run | T2, T3, T4 want M; T1 holds M and is writing a file |
| Cycle? | Yes | Yes | **Yes** | No |
| Who can move? | Nobody | Nobody | T3 | T1 |
| Deadlock? | **Yes** | **Yes** | No | No |

Case 2 shows that one kind of resource is enough. Cases 2 and 3 both involve several units. The difference is whether any holder outside the stuck waiting can still return one.

### Exit Check (Unassisted Production)

Answer each before opening its key. Do not look back.

> [!question] 1. Mechanism recall  
> Name the four necessary conditions. Then explain, in your own words, why threads in a cycle of mutex waits never wake.

> [!check]- Answer & Why  
> **Conditions:** mutual exclusion, hold and wait, no preemption (of resources), circular wait.
>
> **Why:** each thread's lock call returns only after the next thread unlocks. The next thread cannot reach its unlock while it is blocked. Around the loop there is no first mover. Sleeping waiters return to the run queue only when woken, and the code that would wake them never runs.

> [!question] 2. Discrimination  
> Which of these is a deadlock? Give the evidence for each.
>
> - **A:** T7 has waited 90 s for mutex M. M's holder, T3, is runnable but rarely scheduled.
> - **B:** T1 holds A and blocked on B 20 µs ago. T2 holds B and blocked on A 5 µs ago. These are plain mutexes.
> - **C:** A consumer has slept in `pthread_cond_wait` for 10 minutes. The only producer has exited.

> [!check]- Answer & Why
>
> - **A: not a deadlock.** T7 → T3, and T3 waits for no one. It is a delay caused by T3 not getting CPU time.
> - **B: deadlock.** T1 → T2 → T1 holds in one snapshot. Its young age is irrelevant.
> - **C: a permanent hang, but not a deadlock.** The consumer released the mutex when it went to sleep, and there is no circular wait. No thread is left to signal it.

> [!question] 3. Diagnose from a log (links to graph cycles)
>
> 
>
```text
t(ms)  thread  event
5.00   T1      lock(A)   acquired
5.01   T2      lock(B)   acquired
5.02   T3      lock(C)   acquired
5.03   T4      lock(D)   acquired
5.04   T5      lock(E)   acquired
5.05   T1      lock(B)   blocks
5.06   T2      lock(C)   blocks
5.07   T4      unlock(D)
5.08   T5      lock(D)   acquired
5.09   T3      lock(D)   blocks
5.10   T4      lock(A)   blocks
5.11   T5      lock(B)   blocks
```
>
> Draw the wait-for graph. Name the cycle and the victims. Would the deadlock vanish if T4 had never asked for A?

> [!check]- Answer & Why  
> **Arrows:** T1 → T2 (B), T2 → T3 (C), T3 → T5 (D), T4 → T1 (A), T5 → T2 (B).
>
> **Cycle:** T2 → T3 → T5 → T2.
>
> **Victims:** T1 and T4, through the chain T4 → T1 → T2.
>
> **Removing T4's request changes nothing** about the cycle, because T4 is not on it.
>
> If your cycle was T3 → T4 → T1 → T2 → T3, you missed the unlock at 5.07: D is held by T5, not T4.

> [!question] 4. Novel transfer
>
> 
>
```c
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

static void *worker(void *arg) {
    pthread_mutex_lock(&m);
    /* update statistics */
    pthread_mutex_unlock(&m);
    return NULL;
}

static void stop_worker(pthread_t w) {   /* called by main */
    pthread_mutex_lock(&m);
    pthread_join(w, NULL);
    pthread_mutex_unlock(&m);
}
```
>
> `main` creates the worker and then calls `stop_worker`. Can this deadlock? Does it on every run? Show the graph.

> [!check]- Answer & Why  
> **It can.** If `main` locks `m` before the worker does, the worker waits for `main` to unlock, and `main` waits for the worker to finish: main → worker → main.
>
> **Not on every run.** If the worker locks `m` first, or has already finished with it, it can unlock and exit. `main` then gets `m`, and the join returns.
>
> **Conditions:** `m` has one holder; `main` holds it while waiting; nothing takes it from `main`; the waits form a loop. A cycle needs only **one mutex**, because waiting for a thread to finish is also a wait.

> [!question] 5. Spiral link: semaphores  
> Semaphore `conn` starts at 3 and semaphore `buf` starts at 2.
>
> - W1 holds 2 `conn` and waits for 1 `buf`.
> - W2 holds 1 `buf` and waits for 1 `conn`.
> - W3 holds 1 `conn` and 1 `buf`, and is running.
>
> (a) Is this a deadlock? (b) What if W3 now asks for another `conn` before posting anything?

> [!check]- Answer & Why  
> **(a) No.** Both counts are 0, and W1 and W2 form a cycle through the resources. But W3 can finish and return 1 `conn` and 1 `buf`. That satisfies W1 and W2.
>
> **(b) Yes.** All three are waiting, neither semaphore has a free unit, and no other holder exists. The cross-off test cannot remove any thread. The change that matters is that the one thread able to return units is now waiting too.

### Retention Anchors

**Primitives**

- **Deadlock:** threads waiting on each other so that none can ever proceed.
- **Wait-for arrow:** waiter → current holder.
- **Cycle and victim:** the loop is the cause; chains leading into it are also stuck.
- **Four necessary conditions:** mutual exclusion, hold and wait, no preemption, circular wait.

**Causal edges**

- Lock events, replayed in order → holders and waiters at one instant → wait-for graph.
- Cycle + one holder per resource + open-ended waits → no first mover → deadlock.
- Cycle + several units → run the cross-off test, because an outside holder may free a waiter.
- No cycle → no deadlock among the waits you drew, but waits you could not draw may still hang.

**Refuted misconceptions**

- ~~A long wait is a deadlock.~~ The structure of the waiting decides, not its duration.
- ~~Deadlock needs exactly two threads.~~ A cycle can involve one, two, or many.
- ~~Any cycle in an allocation graph means deadlock.~~ That inference holds for single-unit resources, not in general for several units.
