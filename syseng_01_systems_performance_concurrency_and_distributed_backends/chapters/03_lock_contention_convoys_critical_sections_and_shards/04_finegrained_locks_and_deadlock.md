## Fine-Grained Locks and Deadlock

### Advance Organizer

**Where you are:** Chapter 3, unit 26. You can already find a lock convoy (threads queuing behind one lock) and shrink a critical section.

**Refresher (ch03.it03):** move work outside the lock where you can, but never let another thread see a protected invariant half-updated.

**The problem:** after shrinking the section, one lock may still limit throughput. The natural next step is to use more locks. That lets unrelated work run at the same time, but it creates a way for the program to stop forever.

**We need one fact first**, because the whole unit rests on it: when a thread calls `pthread_mutex_lock` on a mutex another thread holds, it sleeps until the mutex is released. While asleep, it keeps every other mutex it already holds.

**Evidence labels used here:** *measured* means the program was compiled with `gcc -O2` and run on a 1-CPU Linux sandbox. *Illustrative* or *assumed* means the numbers are made up for teaching.

> [!question] Entry Prediction  
> Each account has its own mutex. Both balances are large.
>
> 
>
```c
typedef struct { int id; long balance; pthread_mutex_t lock; } Account;

void transfer_bad(Account *from, Account *to, long amt) {
    pthread_mutex_lock(&from->lock);
    pthread_mutex_lock(&to->lock);
    if (from->balance >= amt) { from->balance -= amt; to->balance += amt; }
    pthread_mutex_unlock(&to->lock);
    pthread_mutex_unlock(&from->lock);
}
```
>
> Thread T1 calls `transfer_bad(&A, &B, 1)`. Thread T2 calls `transfer_bad(&B, &A, 1)`. T1 is paused right after its first lock, and T2 runs. Predict what each thread does next, and how busy the CPU is afterwards.

> [!check]- Answer & Why  
> T2 locks B, then asks for A. T1 holds A, so T2 sleeps. T1 resumes, asks for B, and sleeps too. Neither can reach an unlock line. CPU use falls to about zero, because sleeping threads do no work. The balances are not corrupted. The program has simply stopped making progress on these accounts.

### Concrete-to-Abstract Model

#### Case 1: one big lock, slow but moving

*Illustrative* blocking stacks from a 10-second window with 8 worker threads:

```text
where the thread was blocked               total blocked time
transfer → pthread_mutex_lock(&bank_lock)        61 s
handle_request → read (socket)                    9 s
```

Every transfer waits for `bank_lock`, even when two transfers touch completely different accounts.

**Lock granularity** means how much data one lock protects.

| Design | One lock protects | Transfer A→B and transfer C→D | Locks per transfer |
| --- | --- | --- | --- |
| **Coarse-grained** | every account | take turns | 1 |
| **Fine-grained** | one account | can run at the same time | 2 |

The last column is the catch. A transfer must change two balances together, so it must hold **two locks at once**.

#### Case 2: many small locks, stopped

A **deadlock** is a state where a set of threads each wait for something only another thread in the set can release.

*Measured:* the Entry Prediction code, with a 1 ms pause added between the two locks, hung in **20 of 20** runs. This is condensed from `gdb -batch -p PID -ex 'thread apply all bt'` and `ps` on one hung run:

```text
T1: transfer_bad(from=A, to=B) → pthread_mutex_lock(&B.lock) → futex_wait
T2: transfer_bad(from=B, to=A) → pthread_mutex_lock(&A.lock) → futex_wait
A.lock owner: T1        B.lock owner: T2
process CPU: 0.0%       thread state: S (sleeping)
```

`futex_wait` is the Linux kernel call that a pthread mutex uses to put a waiting thread to sleep.

Take a stack dump like this when you suspect deadlock. A profiler that adds up a wait only when the thread wakes can miss a wait that never ends.

#### The picture: a loop of waiting

```mermaid
flowchart LR
    T1["Thread T1"] -->|"waits for"| B["Lock B"]
    B -->|"is held by"| T2["Thread T2"]
    T2 -->|"waits for"| A["Lock A"]
    A -->|"is held by"| T1
```

Follow the arrows from T1 and you return to T1. This closed loop is a **circular wait**: each thread in the loop waits for a lock held by the next one.

Three ordinary mutex behaviours make the loop permanent:

1. Only one thread can hold the lock.
2. A thread keeps its locks while it waits for another.
3. Nothing forcibly takes a lock away from it.

So if the loop can never form, this kind of hang cannot happen.

#### The rule: one global order

A **global lock order** is a single ranking of all locks that every code path obeys: while holding a lock, you may only acquire a lock of **higher** rank. Here, the rank is the account `id`.

```mermaid
flowchart LR
    A["A, rank 1"] -->|"may then lock"| B["B, rank 2"]
    B -->|"may then lock"| C["C, rank 3"]
```

**Why this works.** Suppose a loop formed anyway. Some thread holds $L_1$ and waits for $L_2$, the holder of $L_2$ waits for $L_3$, and so on, until the holder of $L_n$ waits for $L_1$. The rule says every thread waits only for a higher rank than it holds, so:

$$
\text{rank}(L_1) < \text{rank}(L_2) < \dots < \text{rank}(L_n) < \text{rank}(L_1)
$$

A rank cannot be lower than itself. Therefore the loop cannot exist, under any timing.

> [!question] Checkpoint  
> T1 holds lock 2 and wants lock 5. T2 holds lock 5 and wants lock 7. T3 holds lock 7 and wants lock 2. Is this a circular wait? Which thread broke the rule?

> [!check]- Answer & Why  
> Yes: T1 waits for T2, T2 waits for T3, and T3 waits for T1. T3 broke the rule by asking for rank 2 while holding rank 7. A loop always needs at least one such "downward" request.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: fix `transfer`

```c
void transfer(Account *from, Account *to, long amt) {
    if (from == to) return;                                   /* 1 */
    Account *first  = from->id < to->id ? from : to;          /* 2 */
    Account *second = from->id < to->id ? to   : from;
    pthread_mutex_lock(&first->lock);                         /* 3 */
    pthread_mutex_lock(&second->lock);
    if (from->balance >= amt) {                               /* 4 */
        from->balance -= amt;
        to->balance   += amt;
    }
    pthread_mutex_unlock(&second->lock);                      /* 5 */
    pthread_mutex_unlock(&first->lock);
}
```

| Step | What | Why |
| --- | --- | --- |
| 1 | Reject a self-transfer | Re-locking a default mutex you already hold is undefined behaviour in POSIX, and on Linux it typically hangs. |
| 2 | Pick the order by `id` | Argument order depends on the caller. Ids must be unique and never change. |
| 3 | Lock lower id, then higher | This is the global order. |
| 4 | Move money using `from` and `to` | Lock order and payment direction are separate things. |
| 5 | Unlock both | Unlocking never waits, so unlock order cannot create a loop. |

Now replay the bad timing:

| Time | T1: A→B | T2: B→A |
| --- | --- | --- |
| 1 | locks A |  |
| 2 | (paused) | asks for A, sleeps **holding nothing** |
| 3 | locks B, moves money, unlocks both |  |
| 4 | done | wakes, locks A, then B, finishes |

*Measured:* with the same 1 ms pause, this version hung in **0 of 20** runs. The runs agree with the rule, but the proof above is what shows the hang is impossible.

If your objects have no id, you can rank them by `(uintptr_t)` of their addresses. C does not define `<` between pointers to separate objects.

#### Faded step: add a fee

Now each transfer also pays a fee into a third account, `fees`. All three balances must change together. Assume the three pointers are distinct.

> [!question] Faded Practice  
> Complete the missing part. Then say what goes wrong if you always lock `from`, `to`, `fees` in that order.
>
> 
>
```c
void transfer_with_fee(Account *from, Account *to, Account *fees,
                       long amt, long fee) {
    Account *a = from, *b = to, *c = fees;
    /* TODO: arrange a, b, c, then lock */
    if (from->balance >= amt + fee) {
        from->balance -= amt + fee;
        to->balance   += amt;
        fees->balance += fee;
    }
    /* TODO: unlock */
}
```

> [!check]- Answer & Why  
> Add a helper above the function:
>
> 
>
```c
static void swap(Account **x, Account **y) {
    Account *t = *x; *x = *y; *y = t;
}
```
>
> Then the first TODO is:
>
> 
>
```c
if (a->id > b->id) swap(&a, &b);
if (b->id > c->id) swap(&b, &c);   /* largest is now in c */
if (a->id > b->id) swap(&a, &b);   /* order the other two */
pthread_mutex_lock(&a->lock);
pthread_mutex_lock(&b->lock);
pthread_mutex_lock(&c->lock);
```
>
> Unlock all three afterwards.
>
> Locking in argument order still allows `from`→`to` in one thread to be `to`→`from` in another, so A and B can form a loop. Placing `fees` third does not help the first two.

#### Misconception 1: "Finer-grained locks are strictly better"

Finer locks buy parallel work only when operations need *different* locks. They also cost something:

| Cost | Cause |
| --- | --- |
| Deadlock risk | Threads now hold several locks at once. |
| Extra work | Each operation locks and unlocks more often. |
| Expensive totals | A consistent total of all balances must hold **every** account lock, taken in id order. |
| Chained waiting | A thread holding A while waiting for B makes everyone who needs A wait too. |

The fee example adds another limit. Every transfer needs `fees.lock`. If it is held for an *assumed* $h = 2\,\mu s$ each time:

$$
\text{max throughput} \le \frac{1}{h} = \frac{1}{2 \times 10^{-6}\ \text{s}} = 500{,}000 \text{ transfers/s}
$$

A million account locks do not raise that ceiling, and neither do more threads.

Ordering also affects $h$. If `fees` has the **highest** rank, it is locked last and held briefly. If it has the lowest, it stays held while the thread waits for both other accounts. So give a heavily used lock a high rank where your design lets you.

#### Misconception 2: "It never deadlocked in testing, so it cannot"

*Measured*, using `transfer_bad` with two opposite threads and **no added pause**:

| Transfers per thread | Runs that hung (2 s timeout) |
| --- | --- |
| 10 | **0 of 200** |
| 1,000,000 | **19 of 20** |

The code is identical in both rows. A short test gives the operating system few chances to switch threads between the two lock calls.

For a service, *assume* each overlapping pair of opposite transfers has a 1 in 1,000,000 chance of hanging, independently. A test with 10,000 such pairs passes about 99% of the time, since $(1-10^{-6})^{10{,}000} \approx 0.99$. A service with 500 such pairs per second expects a hang after about $10^6 / 500 = 2{,}000$ s, roughly 33 minutes.

A passing test shows that the bad timing did not occur. An enforced lock order shows that it cannot matter.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Lock ordering just makes the deadlock window very small." Refute this in two or three sentences.

> [!check]- Answer & Why  
> A deadlock between locks needs a loop in which each thread waits for the next. If every thread only asks for higher ranks, the ranks must rise all the way around the loop and end above where they started, which is impossible. The argument never mentions timing, so there is no window at all.

> [!question] 2. New case: a warehouse service  
> Each item has a lock. A separate `stats_lock` protects `total_reserved`.
>
> - `reserve(x)`: lock `x`, then `stats_lock`.
> - `swap_stock(x, y)`: lock `x`, then `y`, in argument order.
> - `report()`: lock `stats_lock`, then lock every item in ascending id.
>
> The report's item counts and `total_reserved` must agree. Find the possible loops and give one order that fixes all of them.

> [!check]- Answer & Why  
> **Loop 1:** `reserve(x)` holds `x` and wants `stats_lock`, while `report()` holds `stats_lock` and wants `x`.
>
> **Loop 2:** `swap_stock(x, y)` and `swap_stock(y, x)` each hold one item and want the other.
>
> **Loop 3:** `swap_stock` with arguments in descending order can also loop with `report()`, which locks items in ascending order. Here `swap_stock` holds the higher item and wants the lower one.
>
> **One fix:** rank items by id, and rank `stats_lock` above all items.
>
> - `reserve` already complies.
> - `swap_stock` locks the lower id first and rejects `x == y`.
> - `report` locks all items in ascending id, then `stats_lock`.
>
> `report` must still hold everything together, because its numbers have to agree. It is correct but stalls other work while it runs. Ranking `stats_lock` below all items would also prevent deadlock, but `reserve` would then hold this shared lock while waiting for an item.

> [!question] 3. Diagnose from evidence  
> Completed requests drop to zero while clients keep sending. CPU is near idle. Three stack dumps, 10 seconds apart, show the same two threads blocked in `pthread_mutex_lock`, and more workers piling up behind them. Is this a convoy or a deadlock? What one further check would confirm it?

> [!check]- Answer & Why  
> The evidence points to deadlock. A convoy is slow but keeps completing work, and its lock holder changes over time. To confirm, find the owner of each contested mutex and check that the waits form a loop. An unchanged stack alone is not proof: one holder stuck in a long `read` would look similar from the waiters' side. Adding workers would only lengthen the queue.

### Retention Anchors

**Core primitives**

- **Lock granularity:** how much data one lock protects.
- **Circular wait:** a closed loop of threads, each waiting for a lock the next one holds.
- **Global lock order:** one ranking of locks, always acquired upward.

**Causal edges**

- Finer locks → more independent work can run in parallel.
- Finer locks → several locks held at once → circular wait becomes possible.
- One enforced order → no loop → no lock-to-lock deadlock.
- A lock needed by every operation → a throughput ceiling that other fine locks cannot lift.

**Boundary conditions**

- **Every** code path must follow the order. One violating function removes the guarantee.
- Ids must be unique and stable, and the same mutex must not be locked twice.
- Do not release a low-ranked lock and reacquire it while still holding a higher one.
- Lock order covers only lock waits. Holding a lock while waiting for a socket reply or a `pthread_join` can still hang the program.
