## Preventing Deadlock by Design

### Advance Organizer

**Goal.** By the end you can repair a two-lock deadlock, explain why the repair works, and show why "give up and retry" can fail without anyone ever going to sleep for good.

**Refresher (Anatomy of Deadlock).** Deadlock needs four conditions at once (mutual exclusion, hold-and-wait, no preemption, circular wait), and a cycle in the wait-for graph of mutexes is the evidence that it has happened.

**When this procedure applies.** A thread needs **two or more locks at the same time**, and different threads might ask for them in different orders.

**Running example.** Each bank account has its own mutex. A transfer changes two balances, so it locks both. The invariant from your mutex work still applies: a transfer must never create or destroy money, so no other transfer may touch either balance halfway through.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| **Code path** | Any route through the program, including rarely run ones such as error handling or reports |
| **Rank** | A number given to each lock that says where it comes in line |
| **Progress** | Some operation actually finishes, as opposed to threads merely executing instructions |

> [!question] Entry Prediction
>
> 
>
```c
void transfer(struct account *from, struct account *to, long amount) {
    pthread_mutex_lock(&from->lock);
    pthread_mutex_lock(&to->lock);
    from->balance -= amount;
    to->balance   += amount;
    pthread_mutex_unlock(&to->lock);
    pthread_mutex_unlock(&from->lock);
}
```
>
> Thread T1 runs `transfer(&A, &B, 10)`. Thread T2 runs `transfer(&B, &A, 20)`.
>
> 1. Write an order of steps that hangs both threads.
> 2. A teammate says: "If the second lock is busy, release the first and start over. Then somebody must eventually succeed." Do you agree?

> [!check]- Answer & Why
>
> 1. T1 locks A. T2 locks B. T1 asks for B and blocks. T2 asks for A and blocks. Each holds what the other needs, and neither can reach its `unlock`.
> 2. No. Releasing removes the permanent sleep, but both threads can take their first lock, fail on the second, release, and repeat in exactly the same rhythm. Nothing forces one of them to get ahead. You will trace this below.

---

### Conceptual Why + Worked Example

#### Step 1: See the failure (concrete)

Save this as `transfer.c`. The 1 ms sleep does not create the bug. It widens the moment in which the bug can strike, so you can see it on demand.

```c
#include <pthread.h>
#include <stdbool.h>
#include <stdio.h>
#include <time.h>

struct account { int id; long balance; pthread_mutex_t lock; };

static struct account a = { 1, 100, PTHREAD_MUTEX_INITIALIZER };
static struct account b = { 2, 100, PTHREAD_MUTEX_INITIALIZER };

static void sleep_us(long us) {          /* sleep for us microseconds */
    struct timespec t = { us / 1000000, (us % 1000000) * 1000 };
    nanosleep(&t, NULL);
}

static bool transfer(struct account *from, struct account *to, long amount) {
    pthread_mutex_lock(&from->lock);
    sleep_us(1000);                      /* widen the dangerous window */
    pthread_mutex_lock(&to->lock);
    bool ok = from->balance >= amount;
    if (ok) { from->balance -= amount; to->balance += amount; }
    pthread_mutex_unlock(&to->lock);
    pthread_mutex_unlock(&from->lock);
    return ok;
}

static void *a_to_b(void *unused) {
    (void)unused;
    for (int i = 0; i < 1000; i++) transfer(&a, &b, 1);
    return NULL;
}
static void *b_to_a(void *unused) {
    (void)unused;
    for (int i = 0; i < 1000; i++) transfer(&b, &a, 1);
    return NULL;
}

int main(void) {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, a_to_b, NULL);
    pthread_create(&t2, NULL, b_to_a, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    printf("total = %ld\n", a.balance + b.balance);
    return 0;
}
```

```sh
gcc -std=gnu11 -Wall -Wextra -pthread transfer.c -o transfer
timeout 10 ./transfer; echo "exit status $?"
```

`timeout 10` kills the program if it is still running after 10 seconds, and reports exit status 124. Expect 124 and no `total` line.

#### Step 2: Draw it (representational)

```mermaid
flowchart LR
    T1["T1: transfer A to B<br/>holds lock A"] -->|"waits for lock B"| T2["T2: transfer B to A<br/>holds lock B"]
    T2 -->|"waits for lock A"| T1
```

The arrows form a cycle. To prevent this by design, make at least one of the four conditions impossible:

| Condition | Could we remove it here? |
| --- | --- |
| Mutual exclusion | Not with this design: two threads changing one balance freely breaks the invariant |
| Hold-and-wait | Possible, but needs a different locking scheme |
| No preemption | A thread can voluntarily give a lock back (the try-lock method, Step 5) |
| **Circular wait** | **Yes, with a small change to the code (Step 3)** |

#### Step 3: Apply a global lock order

A **global lock order** is one ranking of locks, shared by the whole program, with one rule:

> While holding a lock, request only locks of **strictly higher** rank.

Here the rank is the account `id`, which is unique and never changes. Replace `transfer` with this:

```c
static bool transfer(struct account *from, struct account *to, long amount) {
    if (from == to)                                   /* (1) */
        return true;

    struct account *first  = from->id < to->id ? from : to;   /* (2) */
    struct account *second = from->id < to->id ? to   : from;

    pthread_mutex_lock(&first->lock);                 /* (3) */
    sleep_us(1000);                                   /* same window as before */
    pthread_mutex_lock(&second->lock);

    bool ok = from->balance >= amount;                /* (4) */
    if (ok) { from->balance -= amount; to->balance += amount; }

    pthread_mutex_unlock(&second->lock);              /* (5) */
    pthread_mutex_unlock(&first->lock);
    return ok;
}
```

| Line | Why it is there |
| --- | --- |
| (1) | A self-transfer would lock the same mutex twice, and the thread would wait for itself |
| (2) | Locking order now depends on **identity**, not on the direction of the money |
| (3) | Every caller competes for the lower `id` first |
| (4) | Money still moves `from` → `to`. Only the locking order changed |
| (5) | Unlocking never waits, so unlock order cannot create a deadlock |

Run it again. It should print `total = 200` after a few seconds.

#### Step 4: Why it works

Trace the same bad timing:

| Time | T1 (A → B) | T2 (B → A) |
| --- | --- | --- |
| 1 | locks A |  |
| 2 |  | asks for A, blocks **while holding nothing** |
| 3 | locks B, transfers | blocked |
| 4 | unlocks B and A | wakes, locks A, then B |

Now the general argument. Suppose a cycle of $n$ threads existed, where each thread $T_i$ holds lock $L_i$ and waits for the next one, and $T_n$ waits for $L_1$. The rule says every request goes upward in rank:

$$
\text{rank}(L_1) < \text{rank}(L_2) < \dots < \text{rank}(L_n) < \text{rank}(L_1)
$$

That says $\text{rank}(L_1)$ is smaller than itself, which is impossible. So **no such cycle can form**, for any number of threads or accounts, under any timing. A successful test run only shows one timing. This argument covers all of them.

#### Step 5: The other tool, try-lock with back-off

Sometimes following an order is awkward, for example when you learn which second lock you need only after holding a first lock of higher rank.

`pthread_mutex_trylock` **never blocks**. It returns `0` if it got the lock, and the error code `EBUSY` at once if the lock is already held. A **try-lock loop** takes the first lock, *tries* the second, and on failure releases the first and starts over. The thread never sleeps on a second lock while holding a first one.

The naive version looks like this:

```c
for (;;) {
    pthread_mutex_lock(&from->lock);
    if (pthread_mutex_trylock(&to->lock) == 0)
        break;                              /* got both */
    pthread_mutex_unlock(&from->lock);      /* give up, retry at once */
}
```

#### Step 6: Watch it livelock

| Step | T1 (A → B) | T2 (B → A) | Locks held afterwards |
| --- | --- | --- | --- |
| 1 | lock A ✔ |  | A by T1 |
| 2 |  | lock B ✔ | A by T1, B by T2 |
| 3 | trylock B → `EBUSY` |  | unchanged |
| 4 |  | trylock A → `EBUSY` | unchanged |
| 5 | unlock A |  | B by T2 |
| 6 |  | unlock B | **none, same as the start** |

```mermaid
stateDiagram-v2
    Free: Both locks free
    Split: T1 holds A and T2 holds B
    Failed: Both try-locks returned EBUSY
    Done: One thread holds both and finishes its transfer
    [*] --> Free
    Free --> Split: each locks its source
    Split --> Failed: each tries its destination
    Failed --> Free: each releases its source
    Free --> Done: one thread runs both steps first
```

**Livelock** means threads keep running and changing state, but none of them gets its work done. The schedule above can repeat indefinitely.

| Situation | What the threads do | Who finishes? |
| --- | --- | --- |
| Deadlock | Blocked, waiting on each other | No one in the cycle |
| Livelock | Keep executing retries | No one, for as long as the pattern repeats |
| Starvation | One is repeatedly passed over | Others do, that one does not |

**This refutes "release and retry guarantees progress."** Releasing prevents the permanent wait. Finishing is a *liveness* property (something good eventually happens), and the loop gives no guarantee of it. Real timing often breaks the rhythm by luck, but luck is not a guarantee.

#### Step 7: Add back-off

**Back-off** means pausing after a failure before retrying. The pause should be **random**, so the two threads are unlikely to stay in step, and its upper limit should **grow** after repeated failures.

```c
/* needs <stdlib.h> for rand_r; each thread passes its own seed */
static void lock_both(struct account *x, struct account *y, unsigned *seed) {
    long limit_us = 1;
    for (;;) {
        pthread_mutex_lock(&x->lock);          /* caller holds no other lock */
        if (pthread_mutex_trylock(&y->lock) == 0)
            return;                            /* caller now holds both */
        pthread_mutex_unlock(&x->lock);        /* release BEFORE sleeping */
        sleep_us(rand_r(seed) % limit_us + 1); /* random pause */
        if (limit_us < 1000)
            limit_us *= 2;                     /* allow longer pauses */
    }
}
```

This helper requires `x != y`.

To see why randomness helps, take a toy model: each thread picks one of two delays with equal chance, and they stay in step only if they pick the same one. The chance of staying in step for 10 rounds in a row is $(1/2)^{10} = 1/1024$. Long livelock becomes very unlikely. It does not give a fixed maximum number of retries, and it does not stop one unlucky thread from losing repeatedly.

**Choosing between them:** use a global order when you can, because it rules out the cycle by construction. Use try-lock with random back-off when an order is impractical.

---

### Faded Example

Each CPU has a run queue protected by its own lock. A load balancer moves one task from a busy queue to an idle one, so it needs both locks. (The Linux scheduler has a helper, `double_rq_lock`, that takes two run-queue locks in a fixed order for this reason.)

> [!question] Fill the five blanks
>
> 
>
```c
struct runq {
    int cpu;                    /* unique: 0, 1, 2, ... never changes */
    struct task *head, *tail;   /* FIFO list, protected by lock */
    pthread_mutex_t lock;
};
/* pop(q) removes and returns the head task, or NULL if q is empty.
   push(q, t) appends t at the tail. Both require q->lock to be held. */

bool migrate_one(struct runq *src, struct runq *dst) {
    if (________)                          /* (1) */
        return false;

    struct runq *first  = ________;        /* (2) */
    struct runq *second = ________;        /* (3) */

    pthread_mutex_lock(________);          /* (4) */
    pthread_mutex_lock(________);          /* (5) */

    struct task *t = pop(src);
    if (t != NULL)
        push(dst, t);

    pthread_mutex_unlock(&second->lock);
    pthread_mutex_unlock(&first->lock);
    return t != NULL;
}
```
>
> Then explain in one sentence why `migrate_one(&q0, &q1)` and `migrate_one(&q1, &q0)` cannot deadlock each other.

> [!check]- Answer & Why
>
> 1. `src == dst`. Otherwise the thread locks one mutex twice and waits for itself.
> 2. `src->cpu < dst->cpu ? src : dst`, the lower rank.
> 3. `src->cpu < dst->cpu ? dst : src`, the higher rank.
> 4. `&first->lock`
> 5. `&second->lock`
>
> **Why no deadlock:** both calls request q0's lock before q1's, so neither can hold q1's lock while waiting for q0's.
>
> Note that `pop(src)` and `push(dst, t)` still use the source and destination roles. `first` and `second` control locking only.

---

### Boundary Conditions & Failure Modes

#### Ordering works only if every code path follows it

Suppose `transfer` is correct, but someone later adds this:

```c
void print_pair(struct account *x, struct account *y) {
    pthread_mutex_lock(&x->lock);     /* argument order, not rank order */
    pthread_mutex_lock(&y->lock);
    printf("%ld %ld\n", x->balance, y->balance);
    pthread_mutex_unlock(&y->lock);
    pthread_mutex_unlock(&x->lock);
}
```

A call to `print_pair(&b, &a)` can lock B while a transfer locks A. Then each waits for the other. One function that only *reads* is enough to bring the deadlock back. When auditing, search for **every** place that takes these locks, not just the functions that change data.

#### Other ways the guarantee is lost

| Breaks when | Why | What to do |
| --- | --- | --- |
| A function you call takes a lock | You may request a lower rank without seeing it in your code | Document which locks each function takes |
| Two locks share a rank | "Lower first" has no answer, so callers may disagree | Use unique ranks |
| A rank changes while the program runs (for example, ranking by balance) | Two threads can see opposite orders | Rank by something fixed |
| A thread holds a lock while in `pthread_join` or a condition wait | The wait-for cycle can pass through something that has no rank. A condition wait releases only the one mutex passed to it | Do not hold other locks across such waits |

If objects have no `id`, programs often rank by memory address. Convert each pointer to the integer type `uintptr_t` (from `<stdint.h>`) before comparing, because C does not define `<` between pointers to unrelated objects.

#### Limits of try-lock

- **Changed data:** if you modify anything under the first lock and the try then fails, you must undo the change before releasing. It is simplest to change nothing until you hold both.
- **Locks held by the caller:** `lock_both` avoids deadlock only if the caller arrives holding nothing. Otherwise its first, blocking `lock` can be part of a cycle.
- **No fairness:** neither method promises that a particular thread gets its turn soon.

---

### Exit Check (Unassisted Problem & Transfer)

Attempt both on paper before opening the keys.

> [!question] Problem 1: the fee ledger  
> `transfer` locks accounts in `id` order. There are `N` accounts with `acct[i].id == i`. Money taken as fees is counted in `fees_collected`, so balances plus fees must always equal the starting total.
>
> 
>
```c
pthread_mutex_t stats_lock = PTHREAD_MUTEX_INITIALIZER;
long fees_collected = 0;                /* protected by stats_lock */

void add_fee(struct account *x, long fee) {
    pthread_mutex_lock(&x->lock);
    pthread_mutex_lock(&stats_lock);
    x->balance     -= fee;
    fees_collected += fee;
    pthread_mutex_unlock(&stats_lock);
    pthread_mutex_unlock(&x->lock);
}

long audit(void) {                      /* should return the starting total */
    pthread_mutex_lock(&stats_lock);
    long sum = fees_collected;
    for (int i = 0; i < N; i++) pthread_mutex_lock(&acct[i].lock);
    for (int i = 0; i < N; i++) sum += acct[i].balance;
    for (int i = 0; i < N; i++) pthread_mutex_unlock(&acct[i].lock);
    pthread_mutex_unlock(&stats_lock);
    return sum;
}
```
>
> 1. Give an order of steps that deadlocks, and name the cycle.
> 2. A teammate proposes that `add_fee` should unlock the account before locking `stats_lock`. Evaluate this.
> 3. State a global lock order and write the fix.

> [!check]- Answer & Why  
> **1.** `audit` locks `stats_lock`. `add_fee(&acct[3], 5)` locks account 3, then blocks on `stats_lock`. `audit` locks accounts 0, 1, 2, then blocks on account 3. Cycle: audit → add_fee (account 3) → audit (`stats_lock`). Assume `N > 3`.
>
> **2.** It removes this cycle, because `add_fee` no longer holds two locks. But it breaks the invariant. Between "balance reduced" and "fees increased", `audit` can run and return a total that is short by `fee`. Preventing deadlock must not expose half-finished updates.
>
> **3.** Order: `acct[0] < acct[1] < … < acct[N-1] < stats_lock`. `transfer` and `add_fee` already obey it. Only `audit` changes:
>
> 
>
```c
long audit(void) {
    for (int i = 0; i < N; i++) pthread_mutex_lock(&acct[i].lock);
    pthread_mutex_lock(&stats_lock);
    long sum = fees_collected;          /* read only after locking */
    for (int i = 0; i < N; i++) sum += acct[i].balance;
    pthread_mutex_unlock(&stats_lock);
    for (int i = 0; i < N; i++) pthread_mutex_unlock(&acct[i].lock);
    return sum;
}
```
>
> The order covers **all** locks involved, not only locks of the same kind.

> [!question] Problem 2 (transfer to a new setting): the booking scripts  
> Two scripts use a booking server. A request to reserve an item answers "yes" or "no" immediately. Script X reserves the room, then asks for the projector. Script Y reserves the projector, then asks for the room. On "no", a script cancels what it has, waits exactly 5 seconds, and retries. Both logs show reserve and cancel messages for an hour, with no booking completed.
>
> 1. Name the failure. Why is it not deadlock?
> 2. Would changing both waits to 60 seconds fix it?
> 3. Give two fixes and say what each guarantees.
> 4. After you make X and Y reserve the room first, a third script Z appears. It reserves the projector first, then **waits** for the room without giving up the projector. What can go wrong?

> [!check]- Answer & Why  
> **1.** Livelock. Both scripts keep acting, but neither completes. Neither one waits indefinitely while holding an item, since each cancels its reservation after a "no".
>
> **2.** No. Equal waits preserve the rhythm whatever their length. Each round just takes longer.
>
> **3.** (a) A global order: both reserve the room before the projector. With "cancel and retry" kept, the two can no longer each hold the item the other needs. (b) Random, growing back-off: prolonged lockstep becomes very unlikely, but there is no guaranteed limit on retries. Fix (a) gives the stronger structural guarantee against this pattern, although it does not promise fairness.
>
> **4.** If X switches to waiting as well, X can hold the room while waiting for the projector, and Z can hold the projector while waiting for the room: deadlock. If X still cancels and retries, there is no permanent deadlock between them, but the outcome now depends on X giving way. The global order no longer protects anything, because not every participant follows it.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A thread taking a second lock while holding one | Write down the rank of each |
| Two objects of the same kind locked from function arguments | Sort by a fixed, unique key, and handle "same object" |
| An order that cannot be followed | Try-lock, release on failure, back off randomly |
| Threads busy retrying with nothing finishing | Suspect livelock |

**Invariants to keep**

- While holding a lock, request only strictly higher ranks.
- The order holds across **every** code path, or it does not hold.
- Release before backing off.
- Protect the data invariant first. A deadlock fix must not expose half-done updates.

**Common traps**

- "I ran it a thousand times and it never hung." Testing samples timings. The ordering argument covers them all.
- "Retrying means someone eventually wins." Retrying permits progress but does not guarantee it.
- "That function only reads, so its lock order does not matter." Any path that takes the locks can complete a cycle.
