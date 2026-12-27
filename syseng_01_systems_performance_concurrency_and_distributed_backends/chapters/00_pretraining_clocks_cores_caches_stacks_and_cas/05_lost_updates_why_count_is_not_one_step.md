## Lost Updates: Why count++ Is Not One Step

### Advance Organizer

You have seen that the operating system moves threads between **Running** (on a core now), **Runnable** (ready, waiting for a core) and **Blocked** (waiting for something, such as a lock). This unit asks what happens to **shared data** when two threads' work overlaps in time.

The problem it solves is a backend that does all its work and still records the wrong numbers. Nothing crashes and no error is logged. A request counter, an account balance or a stock level is simply wrong.

**Refresher:** `pthread_create` starts a thread, `pthread_join` waits for it to finish, and a mutex lets only one thread at a time hold it between `lock` and `unlock`.

By the end, you should be able to list the orders in which two increments can run and say which orders lose one.

> [!question] Entry Prediction  
> A global `long count = 0;` is shared by two threads. Each runs `count++;` exactly once. After joining both, `main` prints `count`. Which values do you think can appear?
>
> A. Only 2  
> B. 1 or 2  
> C. 0, 1 or 2
>
> Commit to one, and write down your reason.

> [!check]- Answer & Why  
> **B.** Usually you will see 2, but 1 is possible: both threads can read 0, and then both write 1. Zero is not possible in this step-by-step picture, because every write stores some value that was read, plus 1.
>
> If you chose A, you assumed `count++` happens all at once. The rest of this unit takes that assumption apart. (The C language is even less forgiving than this picture, as you will see under *data race*.)

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: a server that miscounts

A TCP server has 4 worker threads. After answering each request, a worker runs `served++` on one global counter.

```text
(illustrative numbers)
requests sent:      1,000,000
replies received:   1,000,000
server's `served`:    998,871
```

Every request was answered, yet 1,129 increments vanished.

To see how, you need one term. A **register** is a tiny storage slot inside a core, used to hold the value being worked on. Each thread has its own register values: when a thread is switched off a core, they are saved, and they are restored when it runs again.

A core typically carries out `served++` in three steps:

```text
load    register <- served      (copy from shared memory)
add     register <- register+1  (change the private copy)
store   served   <- register    (copy back to shared memory)
```

This pattern is a **read-modify-write**: read a value, compute a new one from it, write the result back. The danger is the gap between the read and the write, when the thread is working from a copy that may be out of date.

#### 2. Worked example: one lost update, step by step

`served` is 41. Workers A and B each finish one request, so the correct result is 43.

| Step | Action | A's register | B's register | `served` | Why this matters |
| --- | --- | --- | --- | --- | --- |
| 1 | A loads | 41 |  | 41 | A takes a private copy. |
| 2 | B loads | 41 | 41 | 41 | A has not stored yet, so B sees the old value. |
| 3 | A adds | 42 | 41 | 41 | Only A's copy changes. |
| 4 | B adds | 42 | 42 | 41 | B computes from the same old 41. |
| 5 | A stores | 42 | 42 | 42 | A's increment is now visible. |
| 6 | B stores | 42 | 42 | **42** | B writes 42 over 42. A's increment is erased. |

Two increments ran, but the counter moved by one. This is a **lost update**.

#### 3. Representation: private copies, one shared value

```mermaid
flowchart LR
    subgraph TA["Worker A, private"]
        RA["register A: 41, then 42"]
    end
    M["shared memory: served"]
    subgraph TB["Worker B, private"]
        RB["register B: 41, then 42"]
    end
    M -->|"1. A loads 41"| RA
    M -->|"2. B loads 41"| RB
    RA -->|"3. A stores 42"| M
    RB -->|"4. B stores 42"| M
```

The diagram shows why neither thread notices: B never looks at memory again between its load and its store.

#### 4. Enumerate every order

A **thread interleaving** is one particular order in which the steps of several threads happen. Each thread's own steps stay in program order, but steps from different threads can be mixed.

The `add` step touches only a private register, so other threads cannot tell when it happens. That leaves a load (L) and a store (S) per thread. There are 6 ways to mix A's two steps with B's two.

Start with `count = 0`. Here are two worked rows:

| # | Order (left happens first) | Final | Reason |
| --- | --- | --- | --- |
| 1 | L_A, S_A, L_B, S_B | 2 | B loads after A stored, so B reads 1 and writes 2. |
| 2 | L_A, L_B, S_A, S_B | 1 | Both load 0. Both store 1. |

> [!question] Faded Example: finish the table  
> Give the final value for each order. For each loss, say **whose** increment was erased.
>
| # | Order | Final | Whose update is lost? |
| --- | --- | --- | --- |
| 3 | L_A, L_B, S_B, S_A | ? | ? |
| 4 | L_B, L_A, S_A, S_B | ? | ? |
| 5 | L_B, L_A, S_B, S_A | ? | ? |
| 6 | L_B, S_B, L_A, S_A | ? | ? |

> [!check]- Answer & Why
>
| # | Final | Lost | Why |
| --- | --- | --- | --- |
| 3 | 1 | B's | Both loaded 0. A stores last and overwrites B's 1. |
| 4 | 1 | A's | Both loaded 0. B stores last and overwrites A's 1. |
| 5 | 1 | B's | Both loaded 0. A stores last. |
| 6 | 2 | none | A loads after B stored, so A builds on B's result. |
>
> The earlier store is the one that gets erased. The order of the two loads does not matter, only that both happened before either store.

#### 5. The abstract rule

**What must be true** (the *invariant*) once all threads finish:

$$
\text{final value} = \text{starting value} + \text{number of increments run}
$$

**When two increments break it:** an update is lost exactly when **both loads happen before either store**. Put the other way, the result is correct only if one thread stores before the other loads.

So 4 of the 6 orders lose an update. This counts possible orders, **not how likely they are**. In a real server two increments rarely overlap, so most runs of a single pair give 2.

---

### First-Principles Mechanism & Misconceptions

#### Why can the steps interleave at all?

There are two routes.

- **One core:** the scheduler can take the core away from A between two instructions. This is called *preempting* A. A goes from Running to Runnable with its old copy saved in its registers, and B runs.
- **Several cores:** A and B can both be Running at the same moment, each loading the same value into its own core.

So limiting the server to one core does not make `count++` safe.

#### Data race

A **data race** occurs when all three of these hold for an ordinary variable:

1. Two threads access the same memory location.
2. At least one of the accesses is a write.
3. Nothing in the program forces one access to come before the other, such as both threads using the same mutex, or `pthread_create` and `pthread_join`.

In C, a data race is **undefined behaviour**: the language standard makes no promise about what the program does. Our interleaving tables explain a common way it fails, but they do not list everything the compiler is allowed to do.

#### Misconception 1: "One line of C runs as one indivisible step"

**Predict.** `count++;` is one short statement. Can another thread get in the middle of it?

**Refute.** Yes. C statements are translated by the compiler into machine instructions, and one statement can become several. On x86-64, a common desktop and server processor type, the three steps can look like this:

```text
mov  rax, [count]    ; load
add  rax, 1          ; add
mov  [count], rax    ; store
```

The compiler may instead emit a single instruction, `add qword [count], 1`. That still does not help across cores: inside the processor it reads, adds and writes, and another core can access `count` in between.

**Repair.** Judge safety by what memory is read and written, never by how many lines or instructions you see.

#### Misconception 2: "`volatile` makes it thread-safe"

`volatile` tells the compiler to actually perform each read and write written in the source, instead of skipping them or reusing a register copy.

> [!question] Predict before reading on  
> This program declares the counter `volatile`. What will it print on a machine with several cores?
>
> 
>
```c
#include <pthread.h>
#include <stdio.h>
#define N 1000000

volatile long count = 0;

void *worker(void *arg) {
    for (int i = 0; i < N; i++)
        count++;              /* deliberately buggy */
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, worker, NULL);
    pthread_create(&b, NULL, worker, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("%ld (expected %d)\n", count, 2 * N);
    return 0;
}
```

> [!check]- Answer & Why  
> Usually a number **below 2,000,000**, often different on each run. Compile with `gcc -O2 -pthread race.c -o race` and run it several times.
>
> `volatile` forces the load and the store to happen, but it does nothing to stop the other thread from acting **between** them. It also does not order the two threads, so this is still a data race.

**Repair.** `volatile` is about *whether* an access is performed. Safety here needs control over *which orders* are possible.

#### The fix: rule out the bad orders

```c
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

pthread_mutex_lock(&m);
count++;                 /* load, add, store: all while holding m */
pthread_mutex_unlock(&m);
```

Now B cannot load until A has stored and unlocked (or the reverse). Of the 6 orders, only rows 1 and 6 remain.

The mutex does **not** stop the scheduler from preempting A. It means that if B tries to lock while A holds the mutex, B waits (Blocked) instead of reading `count`. This protection works only if **every** thread that accesses `count` uses the same mutex.

#### Boundary conditions

- **A correct run proves nothing.** The bad order may simply not have occurred that time.
- **The compiler can hide the bug.** Without `volatile`, it may turn the whole loop into one `count += N`. There are then far fewer chances to overlap, but the data race remains.
- **One stale store can erase many updates**, not just one. You will work this out in the Exit Check.

---

### Contrasting Cases

Assume two threads run each case, and `m` is the same mutex for both.

**Case 1: plain counter**

```c
count++;
```

**Case 2: selling the last item** (`stock` starts at 1)

```c
if (stock > 0) stock--;
```

**Case 3: locked, but in two pieces**

```c
pthread_mutex_lock(&m);   long tmp = count;   pthread_mutex_unlock(&m);
pthread_mutex_lock(&m);   count = tmp + 1;    pthread_mutex_unlock(&m);
```

**Non-example: private counters**

```c
long local = 0;                      /* each thread has its own */
for (int i = 0; i < N; i++) local++;
*(long *)arg = local;                /* separate slot per thread */
/* main adds the two slots after joining both threads */
```

| Case | Data race? | Can lose or corrupt an update? | Deciding reason |
| --- | --- | --- | --- |
| 1 | Yes | Yes | Shared, written, unordered. |
| 2 | Yes | Yes: two sales of one item | Both can see `stock > 0` before either decrement is stored. |
| 3 | **No** | **Yes** | Each access is locked, but another thread fits between the read and the write. |
| Non-example | No | No | No location is used by both threads at once; `join` orders `main`'s reads. |

Case 3 is the important contrast. **Removing the data race is not enough.** The lock must cover the whole read-modify-write. For Case 2, it must cover both the test and the decrement.

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening it.

> [!question] 1. Mechanism recall  
> Without looking back: name the steps inside `count++`, and state the exact condition under which two increments lose an update.

> [!check]- Answer & Why  
> Load, add, store. An update is lost when both threads load before either one stores. Both then compute from the same old value, and the later store overwrites the earlier one with no record that another increment happened.

> [!question] 2. Discrimination  
> For each, is there a data race?
>
> (a) `main` fills in a `config` struct, then creates two threads that only read it.  
> (b) Two threads each run `ready = 1;` on the same global, with no lock.  
> (c) Thread A runs `total++` under mutex `m1`. Thread B runs `total++` under mutex `m2`.

> [!check]- Answer & Why  
> **(a) No.** After creation there are only reads, and `pthread_create` orders `main`'s earlier writes before the threads' reads.
>
> **(b) Yes.** Same location, both write, nothing orders them. That both write 1 does not make it legal C.
>
> **(c) Yes, and updates can be lost.** Holding `m1` does not stop a thread that holds `m2`. A mutex protects data only when all users agree on the same one.

> [!question] 3. Novel transfer: a job list  
> Two threads push onto a shared linked list:
>
> 
>
```c
n->next = head;   /* n is this thread's new node */
head = n;
```
>
> The list is empty. A pushes node X and B pushes node Y. Give an order that goes wrong, say what is lost, and fix it.

> [!check]- Answer & Why  
> Order: A sets `X->next = head` (NULL). B sets `Y->next = head` (NULL). A sets `head = X`. B sets `head = Y`.
>
> The list is now just Y. X is unreachable, so its job is never processed and its memory is leaked. This is a read-modify-write on `head`: read the old head, build a new state from it, write it back.
>
> Fix: lock one shared mutex before the first line and unlock after the second.

> [!question] 4. Spiral link: one core  
> The server runs on **one** core and `count` is 100. A loads `count`, then is preempted. B completes 5,000 increments. A resumes and finishes its one increment.
>
> (i) What is A's state while B runs? (ii) What is the final `count`, and how many increments were lost? (iii) If all increments used one mutex and A were preempted while holding it, what would B do?

> [!check]- Answer & Why  
> (i) **Runnable.** It is ready to run but has no core.
>
> (ii) **101.** A's saved register still holds 100, so it stores 101 over B's 5,100. The correct value is 5,101, so **5,000** increments are lost. A single old copy can wipe out everything done since it was read.
>
> (iii) B's first attempt to lock would fail to get the mutex, and B would become **Blocked**. A must run again and unlock before B can proceed. The preemption still happens, but it can no longer expose a half-finished update.

---

### Retention Anchors

**Primitives**

- **Read-modify-write:** read a value, compute from it, write it back.
- **Thread interleaving:** one possible ordering of the steps of several threads.
- **Data race:** same location, at least one write, nothing ordering the accesses. In C this is undefined behaviour.

**Causal edges**

- Both load before either stores → both compute from the same value → one update is erased.
- Preemption or parallel cores → other threads can act inside the gap.
- One mutex around the whole read-modify-write → the losing orders cannot happen.

**Refuted**

- ~~One line of C is one step.~~ It can be several, and even one instruction can be split across cores.
- ~~`volatile` makes it thread-safe.~~ It neither closes the gap nor orders threads.
- ~~Every access is locked, so the update is safe.~~ The lock must span the read **and** the write.

**Next (ch00.it06):** help from the hardware for this same gap between reading and writing.
