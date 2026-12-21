## Semaphores

### Advance Organizer

**Where you are.** You can protect shared data with a mutex, and you can make a thread sleep until something becomes true with a condition variable.

**Refresher (The Bounded Buffer):** it is a fixed-size first-in, first-out queue with `N` slots, where producers must sleep when it is full and consumers must sleep when it is empty.

**The problem solved here.** A condition variable remembers nothing: a signal sent while nobody is waiting is gone. So you had to keep your own variable, protect it with a mutex, and re-check it in a `while` loop. A **semaphore** packages a remembered number together with the ability to sleep.

By the end, you should be able to:

- use a semaphore as a lock, as an "it happened" notice, or as a count of free things,
- build the bounded buffer from semaphores,
- explain why swapping two lines can hang the whole program.

> [!question] Entry Prediction  
> A semaphore is an integer managed by the thread library. `sem_post` adds 1 to it. `sem_wait` takes 1 from it, and if the integer is 0, the caller sleeps until there is something to take.
>
> The semaphore `done` starts at **0**.
>
> 
>
```c
// child thread              // parent thread
sem_post(&done);             sleep(1);
                             sem_wait(&done);
```
>
> The child posts long before the parent waits. Does the parent (a) continue at once, (b) sleep forever, or (c) depend on luck? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(a), it continues at once.** The post changed the value from 0 to 1, and that 1 stays there. When the parent calls `sem_wait`, it takes it (1 to 0) and returns.
>
> If you chose (b), you were probably thinking of `pthread_cond_signal`, which has no effect when nobody is waiting. A semaphore post is **recorded in the number**, so arriving early does no harm.

---

### Concrete-to-Abstract Model

#### A grounded case: two permits, three threads

A program allows at most **2** threads to download at the same time. Think of the semaphore as a bowl holding 2 permits.

```c
sem_t permits;
sem_init(&permits, 0, 2);   // middle 0: shared by threads of one process; 2: starting value

// each thread does:
sem_wait(&permits);         // take a permit, or sleep until one exists
download();
sem_post(&permits);         // put a permit back
```

| Step | Event | Value afterwards | Result |
| --- | --- | --- | --- |
| 0 | start | 2 |  |
| 1 | A waits | 1 | A downloads |
| 2 | B waits | 0 | B downloads |
| 3 | C waits | 0 | nothing to take, so C is **blocked** |
| 4 | A posts, C wakes | 1, then 0 | C takes the permit and downloads |
| 5 | B posts | 1 |  |
| 6 | C posts | 2 | back to the start |

#### The two operations

```mermaid
flowchart TD
    W["sem_wait"] --> Q{"value above 0?"}
    Q -- "yes" --> D["subtract 1"]
    D --> R["return to caller"]
    Q -- "no" --> S["sleep in the wait queue"]
    S -- "woken, try again" --> Q
    P["sem_post"] --> I["add 1"]
    I --> K{"anyone sleeping?"}
    K -- "yes" --> WK["wake one, then return"]
    K -- "no" --> Z["return"]
    WK -. "wakes" .-> S
```

Four facts complete the picture:

1. **Each operation is atomic**, meaning no other thread can slip in between "is it above 0?" and "subtract 1".
2. **No wakeup is lost.** On Linux, the C library builds semaphores on futexes. The expected-value check stops a thread from going to sleep after the value has already changed.
3. **The cheap case stays cheap.** If nobody has to sleep or be woken, `sem_wait` and `sem_post` finish in user mode without a system call.
4. **Do not assume which sleeper wakes first.** A newly arriving thread may even take the value before the woken one does. The woken thread then sleeps again *inside* `sem_wait`, which returns only after it has taken 1.

*Reading note:* the textbook *Operating Systems: Three Easy Pieces* (OSTEP) describes a variant in which the value can go negative, and the negative amount counts the sleepers. The Linux interface used here never goes below 0.

#### The one equation to keep

Let $V_0$ be the starting value, $P$ the number of posts so far, and $W$ the number of waits that have **returned**.

$$
\text{value} = V_0 + P - W \ge 0 \quad\Longrightarrow\quad W \le V_0 + P
$$

In words: **successful waits can never outnumber the starting value plus the posts.** Check it after step 4: $2 + 1 - 3 = 0$.

#### One counter, three jobs

The starting value and the placement of the calls decide what the semaphore means.

| Job | Starts at | Pattern | What the value means |
| --- | --- | --- | --- |
| **Lock** | 1 | one thread does wait, critical section, post | 1 is free, 0 is taken |
| **Event** (ordering) | 0 | the "second" thread waits, the "first" thread posts | happenings not yet used up |
| **Resource count** | N | wait before using a unit, post when one becomes available | units available now |

```c
// Lock: guard starts at 1
sem_wait(&guard);
counter++;
sem_post(&guard);

// Event: done starts at 0
// child:  result = compute();  sem_post(&done);
// parent: sem_wait(&done);     print(result);
```

The equation explains all three:

- **Lock:** $W \le 1 + P$, so $W - P \le 1$. If every thread posts only after its own wait, $W - P$ is the number of threads inside, so it is at most 1.
- **Event:** $W \le P$, so the parent cannot pass until the child has posted.
- **Resource count:** $W - P \le N$, so at most N units are held at once, given the same wait-then-post pairing.

A post and the wait that receives it also create a **happens-before** link. That is why the parent safely sees `result`.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the bounded buffer

**Step 1. Ask what can force a thread to stop, and give each reason its own semaphore.**

| Reason to stop | Semaphore | Starts at | Job |
| --- | --- | --- | --- |
| Producer needs a free slot | `empty_slots` | N | resource count |
| Consumer needs an item | `full_slots` | 0 | resource count |
| Someone else is changing the queue | `guard` | 1 | lock |

**Step 2. Write both sides.**

```c
// Producer                          // Consumer
sem_wait(&empty_slots); // claim     sem_wait(&full_slots);  // claim
sem_wait(&guard);       // lock      sem_wait(&guard);       // lock
buf[tail] = item;                    item = buf[head];
tail = (tail + 1) % N;               head = (head + 1) % N;
sem_post(&guard);       // unlock    sem_post(&guard);       // unlock
sem_post(&full_slots);  // announce  sem_post(&empty_slots); // announce
```

**Step 3. See why `guard` is still needed.** With N = 2, two producers can both get past `sem_wait(&empty_slots)`. Without `guard`, both could write the same `buf[tail]`. A count limits *how many* get through, not *one at a time*.

**Step 4. Follow the tokens.**

```mermaid
flowchart LR
    E[("empty_slots<br/>starts at N")] -- "producer wait takes 1" --> P["producer holds a claim<br/>and fills a slot"]
    P -- "producer post adds 1" --> F[("full_slots<br/>starts at 0")]
    F -- "consumer wait takes 1" --> C["consumer holds a claim<br/>and empties a slot"]
    C -- "consumer post adds 1" --> E
```

**Step 5. State the invariant.** Let $E$ and $F$ be the two values. Let $p$ be the number of producers holding a claim (past their first wait, not yet announced), and $c$ the same for consumers. Then:

$$
E + F + p + c = N
$$

It is true at the start ($N + 0 + 0 + 0$). Each operation moves exactly one token from one term to the next, so it stays true.

**Why this prevents overflow and underflow.** Every item in the queue is covered by a token in $F$, $p$ or $c$. So the number of items is at most $F + p + c = N - E$, which is never more than $N$. A consumer that passed `sem_wait(&full_slots)` has an item reserved for it, so it never reads from an empty queue.

#### Worked example 2: swap two waits and watch it hang

Change only the producer's first two lines:

```c
sem_wait(&guard);        // lock first ...
sem_wait(&empty_slots);  // ... then possibly sleep, still holding the lock
```

Start with N = 2 and a **full** buffer:

| Step | Action | `empty_slots` | `full_slots` | `guard` | Why |
| --- | --- | --- | --- | --- | --- |
| 0 | buffer is full | 0 | 2 | 1 |  |
| 1 | Producer waits on `guard` | 0 | 2 | 0 | lock taken |
| 2 | Producer waits on `empty_slots` | 0 | 2 | 0 | **sleeps, holding `guard`** |
| 3 | Consumer waits on `full_slots` | 0 | 1 | 0 | succeeds |
| 4 | Consumer waits on `guard` | 0 | 1 | 0 | **sleeps** |

```mermaid
sequenceDiagram
    participant P as Producer
    participant G as guard
    participant E as empty_slots
    participant C as Consumer
    Note over P,C: Buffer is full
    P->>G: wait succeeds, guard is now 0
    P->>E: wait finds 0, Producer sleeps
    Note over C: wait on full_slots succeeds
    C->>G: wait finds 0, Consumer sleeps
    Note over P,C: Both asleep and nobody left to post
```

The producer needs the consumer to post `empty_slots`. The consumer can do that only after getting `guard`. The producer releases `guard` only after waking. Neither can move, ever. The usual name for this permanent hang is *deadlock*; a later unit studies it in general.

**Why the condition-variable version did not do this.** There you also locked first and slept second. But `pthread_cond_wait` **releases the mutex** as it goes to sleep. `sem_wait` releases nothing: it has no idea that `guard` is related to `empty_slots`.

**The acquisition-order rule.** *Acquisition order* means the order in which one thread takes its semaphores. A wait may sleep; a post never does. Before waiting while you hold a lock, ask: **can the thread that will wake me reach its post without this lock?** If not, do that wait *before* taking the lock.

#### Run it yourself (Linux)

```c
// bb.c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>
#include <unistd.h>

#define N 2
#define ITEMS 5

static int buf[N], head, tail, swapped;
static sem_t empty_slots, full_slots, guard;

static void *producer(void *arg) {
    (void)arg;
    for (int i = 0; i < ITEMS; i++) {
        if (swapped) { sem_wait(&guard); sem_wait(&empty_slots); }
        else         { sem_wait(&empty_slots); sem_wait(&guard); }
        buf[tail] = i;
        tail = (tail + 1) % N;
        printf("put %d\n", i);
        sem_post(&guard);
        sem_post(&full_slots);
    }
    return NULL;
}

static void *consumer(void *arg) {
    (void)arg;
    for (int i = 0; i < ITEMS; i++) {
        sem_wait(&full_slots);
        sem_wait(&guard);
        printf("got %d\n", buf[head]);
        head = (head + 1) % N;
        sem_post(&guard);
        sem_post(&empty_slots);
    }
    return NULL;
}

int main(int argc, char **argv) {
    (void)argv;
    swapped = (argc > 1);          // any argument selects the broken order
    setbuf(stdout, NULL);          // print at once, even if killed later
    sem_init(&empty_slots, 0, N);
    sem_init(&full_slots, 0, 0);
    sem_init(&guard, 0, 1);

    pthread_t p, c;
    pthread_create(&p, NULL, producer, NULL);
    sleep(1);                      // lets the producer fill the buffer first
    pthread_create(&c, NULL, consumer, NULL);
    pthread_join(p, NULL);
    pthread_join(c, NULL);
    return 0;
}
```

```bash
gcc -Wall -Wextra -pthread bb.c -o bb
./bb                                  # finishes, last item is "got 4"
timeout 5 ./bb swap; echo "status $?" # "put 0", "put 1", silence, then status 124
```

Status 124 means `timeout` had to stop the program. The broken order hangs only if the buffer is full when the producer arrives, so a lightly loaded test can pass many times with the bug still present.

#### Faded step: now the consumer is wrong

> [!question] Complete the trace  
> The producer is correct again. The consumer now does `sem_wait(&guard)` **then** `sem_wait(&full_slots)`. N = 2.
>
| Step | Action | `empty_slots` | `full_slots` | `guard` | Result |
| --- | --- | --- | --- | --- | --- |
| 0 | buffer is ____ | ? | ? | 1 |  |
| 1 | Consumer waits on `guard` | ? | ? | ? | ? |
| 2 | Consumer waits on ____ | ? | ? | ? | ? |
| 3 | Producer waits on ____ | ? | ? | ? | ? |
| 4 | Producer waits on ____ | ? | ? | ? | ? |
>
> 1. Fill in the table.
> 2. Which post would have rescued the consumer, and why can it not happen?
> 3. In the *correct* producer, would swapping its two **posts** cause a hang?

> [!check]- Answer & Why
>
| Step | Action | `empty_slots` | `full_slots` | `guard` | Result |
| --- | --- | --- | --- | --- | --- |
| 0 | buffer is **empty** | 2 | 0 | 1 |  |
| 1 | Consumer waits on `guard` | 2 | 0 | 0 | proceeds |
| 2 | Consumer waits on `full_slots` | 2 | 0 | 0 | **sleeps, holding `guard`** |
| 3 | Producer waits on `empty_slots` | 1 | 0 | 0 | proceeds |
| 4 | Producer waits on `guard` | 1 | 0 | 0 | **sleeps** |
>
> **Rescuing post:** `sem_post(&full_slots)`. The producer reaches it only after getting `guard`, which the sleeping consumer holds.
>
> **Swapped posts:** no hang. A post never sleeps, so the thread always reaches its second post. A woken consumer might briefly find `guard` still taken, but the producer releases it on its next line. That costs some extra sleeping and waking, not correctness.

#### Misconception repair: "a semaphore starting at 1 *is* a mutex"

It can do a mutex's job when every thread uses it correctly. It behaves differently the moment one does not.

Suppose a bug lets thread X call `sem_post(&guard)` without having waited:

| Action | `guard` | Threads in the critical section |
| --- | --- | --- |
| start | 1 | none |
| X posts by mistake | **2** | none |
| A waits | 1 | A |
| B waits | 0 | **A and B**, so the data can be corrupted |

The library reports no error, because nothing illegal happened from its point of view.

| Question | pthread mutex | Semaphore starting at 1 |
| --- | --- | --- |
| Who may release it? | only the thread that locked it | **any thread**: a semaphore has no owner |
| Is it limited to two states? | yes, locked or unlocked | no, the value can reach 2, 3 and higher |
| What if the wrong thread releases? | a programming error: undefined behaviour (no guaranteed outcome) for the default type, error `EPERM` ("not permitted") for the error-checking type | it simply adds 1 |

Having no owner is also what makes the event pattern work: the child posts and a *different* thread, the parent, waits. **Use a mutex to protect a critical section. Use a semaphore when you need to remember a count or signal between threads.**

---

### Exit Check (Production & Transfer)

Attempt all three on paper before opening the answers.

> [!question] A. Explain the cause  
> In two or three sentences: why is "lock, then sleep" safe with a condition variable but able to hang with `sem_wait`?

> [!check]- Answer & Why  
> `pthread_cond_wait` atomically releases the mutex and sleeps, so the other side can lock it, change the state and signal. `sem_wait` on one semaphore releases no other semaphore, so the sleeper keeps `guard`. If the waker needs `guard` before it can post, neither thread can continue.
>
> A complete answer names both **what is still held** and **why the waker needs it**.

> [!question] B. Design from scratch  
> A server has 3 database connections kept in a free list, and 10 worker threads that borrow them. A separate logger thread must not write anything until `main` has opened the log file.
>
> Choose the semaphores and starting values, then write the code for `main`, the logger and a worker. Several workers must be able to *use* connections at the same time.

> [!check]- Answer & Why
>
> 
>
```c
sem_t conn_free;   // starts at 3: resource count
sem_t guard;       // starts at 1: lock for the free list
sem_t log_ready;   // starts at 0: event
// all three are initialised before any thread is created

// main
open_log();
sem_post(&log_ready);

// logger
sem_wait(&log_ready);
write_log_header();

// worker
sem_wait(&conn_free);                 // may sleep, so do it before the lock
sem_wait(&guard);
struct conn *c = take_from_free_list();
sem_post(&guard);

use(c);                               // guard is NOT held here

sem_wait(&guard);
put_on_free_list(c);
sem_post(&guard);
sem_post(&conn_free);                 // only after c is really back
```
>
> - **Order of waits:** taking `guard` first would leave a fourth worker sleeping with the lock, and no one could return a connection.
> - **Lock scope:** holding `guard` during `use(c)` would allow only one connection to be in use.
> - **Order when returning:** posting `conn_free` before the connection is on the list lets a woken worker find the list empty.
> - **One event, one post:** this works for one waiter. Two threads each waiting once would need two posts.

> [!question] C. Diagnose new code  
> Both semaphores start at 0. Neither thread may combine until **both** have loaded.
>
> 
>
```c
// thread A                // thread B
load_a();                  load_b();
sem_wait(&b_ready);        sem_wait(&a_ready);
sem_post(&a_ready);        sem_post(&b_ready);
combine_a();               combine_b();
```
>
> 1. What happens?
> 2. Fix it.
> 3. A colleague suggests starting both semaphores at 1 instead. Is that a fix?

> [!check]- Answer & Why
>
> 1. **Both sleep forever.** Each post sits *after* a wait that needs the other thread's post. With $V_0 = 0$ and $P = 0$, the rule $W \le V_0 + P$ means no wait can ever return.
> 2. **Post your own arrival first, then wait for the other:**
>
>    
>
   ```c
   // thread A                // thread B
   load_a();                  load_b();
   sem_post(&a_ready);        sem_post(&b_ready);
   sem_wait(&b_ready);        sem_wait(&a_ready);
   combine_a();               combine_b();
   ```
>
>    Each post now happens without depending on the other thread.
> 3. **No.** The hang disappears, but A can pass `sem_wait(&b_ready)` before `load_b()` has finished. The starting 1 claims that an event happened when it did not.
>
> The lesson goes beyond locks: **never put the post that another thread needs behind a wait that only that thread can satisfy.**

---

### Retention Anchors

**Core primitives**

- `sem_wait`: take 1, sleeping while there is nothing to take.
- `sem_post`: add 1 and wake a sleeper if there is one.
- The starting value sets the job: **1** for a lock, **0** for an event, **N** for a resource count.

**Causal edges**

- A post is stored in the value, so an early post is not lost.
- $\text{value} = V_0 + P - W \ge 0$, so successful waits are limited by the starting value plus posts.
- `sem_wait` releases nothing else, so sleeping while holding a lock the waker needs causes a permanent hang.
- Bounded buffer: wait for the **count**, then take the **lock**; unlock, then announce.

**Boundary conditions**

- A semaphore has **no owner** and no upper limit of 1, so it is not a drop-in mutex.
- One wait takes exactly one unit. For conditions such as "wait until X **and** Y hold, checked together", a mutex and condition variable with a `while` loop is usually the clearer tool.
- There is no broadcast. To release K waiting threads, you need K posts.
- Real code checks return values. `sem_wait` can return early with the error `EINTR` when a Unix signal (a software notification sent to a process) interrupts it, and then it has taken nothing.
- `sem_init` as used here works on Linux but is not supported on macOS.
