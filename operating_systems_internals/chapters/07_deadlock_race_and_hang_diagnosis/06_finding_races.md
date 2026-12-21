## Finding Races

### Advance Organizer

**Where you are.** Chapter 7 is about diagnosing deadlocks, races and hangs. This unit covers races that a tool can find, and races that it cannot.

**Two refreshers.**

- **First kernel traces (ch01.it05):** a trace is a recorded log of what actually ran, so it says nothing about code that did not run.
- **Memory ordering (ch05.it04):** event A *happens-before* event B only if program order, or a synchronization such as unlock then lock (release then acquire), chains A to B.

**The problem.** Shared-memory bugs (ch05.it01) depend on interleaving, so a program can pass a thousand tests and fail on the next one. A **race detector** is a tool that watches a running program for suspicious memory accesses. To use one well, you need to read its report and know what it never checks.

**Three new ideas:** data race versus race condition, the ThreadSanitizer report, and the KCSAN report.

---

> [!question] Entry Prediction  
> Two buyers want the last seat. Every access to `seats` in `buyer` is made while holding the lock. `usleep(1000)` pauses for 1 ms to imitate taking payment.
>
> 
>
```c
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static int seats = 1, sold = 0;

static void *buyer(void *arg) {
    pthread_mutex_lock(&lock);
    int available = seats;          /* check */
    pthread_mutex_unlock(&lock);

    usleep(1000);                   /* "take payment" */

    if (available > 0) {
        pthread_mutex_lock(&lock);
        seats--;                    /* act */
        sold++;
        pthread_mutex_unlock(&lock);
    }
    return NULL;
}
```
>
> Two threads run `buyer`, and `main` prints the totals after joining both. The program is built with a race detector. Commit to two answers: what is printed, and does the detector warn?

> [!check]- Answer & Why  
> A captured run printed `seats=-1 sold=2`, with **no warning** and exit status 0.
>
> **Why the result is wrong:** both buyers checked while one seat remained. Each then acted on its old answer.
>
> **Why there is no warning:** the lock orders every pair of accesses to `seats` and `sold`. The detector looks for unordered accesses. It does not know your rule that one seat can be sold only once.

---

### Concrete-to-Abstract Model

#### A case the detector does catch

Here two ticket windows add to one total, and one window forgot the lock. Line numbers matter, so they are shown.

```c
 4  static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
 5  static long sold;
 7  static void *window_a(void *arg) {
 8      pthread_mutex_lock(&lock);
 9      sold++;
10      pthread_mutex_unlock(&lock);
11      return NULL;
12  }
14  static void *window_b(void *arg) {
15      sold++;               /* lock forgotten */
16      return NULL;
17  }
```

`sold++` is a non-atomic read-modify-write: load, add, store. A bad interleaving loses a sale:

| Step | `window_a` (holds lock) | `window_b` (no lock) | `sold` in memory |
| --- | --- | --- | --- |
| 1 | loads 0 |  | 0 |
| 2 |  | loads 0 | 0 |
| 3 | stores 1 |  | 1 |
| 4 |  | stores 1 | **1**, but 2 sales happened |

The lock does not stop `window_b`, because a mutex only restrains threads that ask for it.

```mermaid
flowchart TB
    M["main creates both threads"]
    subgraph T1["Thread T1: window_a"]
        A1["lock"] --> A2["sold++ at line 9"] --> A3["unlock"]
    end
    subgraph T2["Thread T2: window_b"]
        B["sold++ at line 15"]
    end
    M --> A1
    M --> B
    A2 -. "no happens-before path either way" .- B
```

Solid arrows are happens-before. No chain of them connects line 9 to line 15.

#### Two different questions

A **data race** is a fact about a pair of memory accesses. All of these must hold:

1. Two threads access the same memory location.
2. At least one access is a write.
3. Neither access happens-before the other.
4. At least one is a **plain** access, meaning an ordinary load or store rather than an atomic one.

In C, a data race is *undefined behavior*: the language promises nothing about what the program then does.

A **race condition** is a fact about your program's correctness: some allowed timing of threads breaks a rule the program must keep (its invariant).

|  | Race condition | No race condition |
| --- | --- | --- |
| **Data race** | ticket windows: a sale can be lost | a rough statistics counter whose design tolerates lost updates (still undefined behavior in standard C) |
| **No data race** | seat buyers: one seat sold twice | check and act inside one critical section |

**The principle:** a data race detector checks *how accesses are ordered*. Only you can state *what must stay true*.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: reading a ThreadSanitizer report

**ThreadSanitizer (TSan)** is a race detector for user programs, built into GCC and Clang. The compiler adds bookkeeping code around memory accesses and synchronization calls, so that the running program tracks happens-before.

```bash
gcc -Wall -Wextra -g -O1 -fsanitize=thread -pthread kiosk.c -o kiosk
./kiosk
```

`-g` keeps line numbers. If TSan stops with `unexpected memory mapping`, run `setarch $(uname -m) -R ./kiosk`, which turns off address randomization for that run.

This output is from a real run, with paths shortened and thread-creation details removed:

```text
WARNING: ThreadSanitizer: data race (pid=417)
  Read of size 8 at 0x555555558040 by thread T1 (mutexes: write M0):
    #0 window_a kiosk.c:9

  Previous write of size 8 at 0x555555558040 by thread T2:
    #0 window_b kiosk.c:15

  Location is global 'sold' of size 8 at 0x555555558040

  Mutex M0 (0x555555558060) created at:
    #0 pthread_mutex_lock
    #1 window_a kiosk.c:8

SUMMARY: ThreadSanitizer: data race kiosk.c:9 in window_a
sold=2
```

Read it in this order:

| Step | Look at | What you learn | Why it matters |
| --- | --- | --- | --- |
| 1 | First access block | T1 **read** 8 bytes at line 9, holding M0 | This is the access being made when the race was noticed (the read half of `sold++`) |
| 2 | `Previous` block | T2 **wrote** at line 15, holding **no** mutex | This is the other half of the pair |
| 3 | Both addresses and `Location` | Same address, the global `sold` | Confirms what is shared |
| 4 | The two mutex notes | Only one side holds M0 | Explains why no happens-before path exists |
| 5 | Fix | Lock M0 around line 15 | Creates the missing ordering |

`#0` is the innermost function of each call stack. `SUMMARY` names only **one** side, so never diagnose from that line alone.

Notice `sold=2`: the answer was **correct** in this run. TSan reported the missing ordering even though no sale was lost.

#### Worked Example 2: constructing a race condition with no data race

Use this recipe on the seat program.

| Step | Action | Reason |
| --- | --- | --- |
| 1 | State the invariant: `sold` is at most 1 and `seats` is at least 0 | Without a rule, "wrong" has no meaning |
| 2 | Find a **decision** and the **action** that relies on it | Here: the check, then `seats--` |
| 3 | Lock each access | This removes every data race |
| 4 | Release the lock between decision and action | The decision can now go stale |
| 5 | Schedule a second thread inside that gap | This breaks the invariant |

```mermaid
sequenceDiagram
    participant A as Buyer A
    participant S as seats (under lock)
    participant B as Buyer B
    A->>S: check, reads 1, unlocks
    B->>S: check, reads 1, unlocks
    Note over A,B: both now hold a decision that can go stale
    A->>S: lock, seats 1 to 0, unlock
    B->>S: lock, seats 0 to -1, unlock
```

`usleep` did not create the bug. It only widened the gap so that this interleaving shows up readily.

**Repair:** make the decision and the action one critical section.

```c
pthread_mutex_lock(&lock);
if (seats > 0) {
    seats--;
    sold++;
}
pthread_mutex_unlock(&lock);
```

The repaired program printed `seats=0 sold=1`. If payment must happen outside the lock, reserve the seat inside this critical section first, pay afterwards, and give the seat back under the lock if payment fails.

#### Faded Example: the publication bug

This returns to memory ordering (ch05.it04). One thread prepares a value, then raises a flag.

```c
 5  static int config;
 6  static int ready;
 8  static void *publisher(void *arg) {
 9      config = 42;
10      ready = 1;
11      return NULL;
12  }
14  static void *consumer(void *arg) {
15      while (!ready)
16          usleep(100);
17      printf("config=%d\n", config);
```

TSan reported two warnings, shown here trimmed:

```text
Warning 1
  Write of size 4 by thread T2:          publisher publish.c:10
  Previous read of size 4 by thread T1:  consumer  publish.c:15

Warning 2
  Read of size 4 by thread T1:           consumer  publish.c:17
  Previous write of size 4 by thread T2: publisher publish.c:9
  As if synchronized via sleep:          consumer  publish.c:16
```

**Warning 1, solved for you:** the pair is the write and read of `ready`. Both are plain, and nothing orders them.

> [!question] Your step
>
> 1. Which variable and which two accesses make up Warning 2?
> 2. Does the `usleep` order them?
> 3. Which change removes **both** warnings? You may use `atomic_int`, a type whose accesses are atomic, with `atomic_store_explicit` and `atomic_load_explicit`, which let you choose the memory order.

> [!check]- Answer & Why
>
> 1. The write of `config` at line 9 and the read of `config` at line 17.
> 2. No. A sleep passes time but creates no happens-before edge. TSan prints that note to warn you that timing may be making the code *look* ordered.
> 3. Make the flag a release/acquire pair:
>
> 
>
```c
static atomic_int ready;
/* publisher */
atomic_store_explicit(&ready, 1, memory_order_release);
/* consumer */
while (!atomic_load_explicit(&ready, memory_order_acquire))
    usleep(100);
```
>
> **Why one change fixes both:** the flag accesses are now atomic, so that pair is no longer a data race. When the acquire load reads the released 1, this chain forms: write `config` → release store → acquire load → read `config`.
>
> **Why `memory_order_relaxed` is not enough:** it makes `ready` atomic but creates no ordering. TSan then still reports the race on `config`.

#### The kernel version: a KCSAN report

**KCSAN** (Kernel Concurrency Sanitizer) is a race detector compiled into a specially built Linux kernel. It works differently from TSan. It periodically sets a watchpoint on an address and stalls the access for a short random delay. A **watchpoint** is a note saying "tell me if anyone else touches this address now". If a conflicting access arrives during the stall, the two are racing. [kernel](https://www.kernel.org/doc/html/latest/dev-tools/kcsan.html)

The report below is **illustrative**, with invented function names:

```text
BUG: KCSAN: data-race in conn_reap / conn_receive

write to 0xffff888104a3c010 of 4 bytes by task 212 on cpu 1:
 conn_receive+0x4c/0x90

read to 0xffff888104a3c010 of 4 bytes by task 57 on cpu 3:
 conn_reap+0x2e/0x70

value changed: 0x00000001 -> 0x00000002
```

- The two blocks are the access pair. A **task** is the kernel's name for a schedulable thread.
- `conn_receive+0x4c/0x90` means 0x4c bytes into a function that is 0x90 bytes long.
- `value changed` shows the old and new values, when KCSAN observed a change. [kernel](https://www.kernel.org/doc/html/latest/dev-tools/kcsan.html)
- No locks are listed, unlike in the TSan report. You must read the source to find which lock each side held.
- A report may say `race at unknown origin`. Then KCSAN saw the value change but could not identify the other thread, and you must search the source for writers. [kernel](https://www.kernel.org/doc/html/latest/dev-tools/kcsan.html)

The kernel marks intentionally concurrent accesses with `READ_ONCE(x)` and `WRITE_ONCE(x, v)`. These are **marked accesses**, the opposite of plain ones. If every concurrent access to a variable is marked, KCSAN will not report them. [kernel](https://www.kernel.org/doc/html/latest/dev-tools/kcsan.html)

#### Misconception Repair

**Misconception 1: "The sanitizer run was clean, so there is no race."** This fails in three separate ways.

**(a) It does not check your invariant.** The seat program sold one seat twice and ran clean.

**(b) It sees only code that ran.** A race inside an error path that no test triggers is invisible.

**(c) Even code that ran can hide a data race.** Here both writes to `status` are unprotected, and each thread also takes an unrelated logging lock:

```c
/* first thread */                  /* second thread */
status = 1;                         pthread_mutex_lock(&log_lock);
pthread_mutex_lock(&log_lock);      pthread_mutex_unlock(&log_lock);
pthread_mutex_unlock(&log_lock);    status = 2;
```

Real runs of the same binary, with a sleep used to choose who goes first:

| Who ran first | Ordering TSan saw | Result |
| --- | --- | --- |
| first thread | `status = 1` → its unlock → other's lock → `status = 2` | **clean** |
| second thread | no chain between the two writes | **data race reported** |

In the clean run, the logging lock ordered the writes by accident. Nothing guarantees that order next time.

KCSAN has a further limit because it samples. Its documentation says that missed races are possible. Some build settings also deliberately hide certain kinds of report. [kernel](https://www.kernel.org/doc/html/latest/dev-tools/kcsan.html)

**Misconception 2: "Making the access atomic or marked fixes the race."** It can remove a *data race* and silence the report while the stale decision remains. You will prove this in the Exit Check.

**Boundary summary**

| Question | TSan | KCSAN |
| --- | --- | --- |
| Target | user programs | Linux kernel |
| Method | tracks happens-before | watches sampled accesses for a conflict or value change |
| Must the two accesses overlap in time? | no | essentially yes, so that it can observe them |
| A report means | an unordered pair was observed | a concurrent conflict was observed or inferred |
| Silence means | nothing was found in this run | nothing was found in the sampled activity |

---

### Exit Check (Production & Transfer)

> [!question] 1. Locate the pair in a kernel report  
> This report and code are illustrative.
>
> 
>
```text
BUG: KCSAN: data-race in queue_drain / queue_push

write to 0xffff88810a2b4c08 of 4 bytes by task 88 on cpu 2:
 queue_push+0x3a/0x80

read to 0xffff88810a2b4c08 of 4 bytes by task 91 on cpu 0:
 queue_drain+0x1f/0xb0

value changed: 0x00000003 -> 0x00000004
```
>
> 
>
```c
void queue_push(struct queue *q) {
    spin_lock(&q->lock);
    /* add the item */
    q->len++;
    spin_unlock(&q->lock);
}
void queue_drain(struct queue *q) {
    if (q->len == 0)          /* quick check, no lock */
        return;
    spin_lock(&q->lock);
    /* remove whatever is there */
    spin_unlock(&q->lock);
}
```
>
> Name the two accesses and explain why the lock does not order them. The author wants to keep the quick check. What must be true, and what would you change?

> [!check]- Answer & Why  
> **Pair:** the write in `q->len++` inside `queue_push`, and the plain read of `q->len` in the quick check of `queue_drain`. The length went from 3 to 4 while the reader was being watched.
>
> **Why unordered:** only the writer holds `q->lock`. A lock orders two threads only when both use it.
>
> **Keeping the check is acceptable only if** a stale answer is harmless. Seeing 0 just after a push must be tolerable, for example because something guarantees that `queue_drain` runs again. A nonzero answer must be treated only as a hint, so the code under the lock must check again for an empty queue.
>
> **Change:** state the intent with `READ_ONCE(q->len)` in the check and `WRITE_ONCE(q->len, q->len + 1)` in the push. The lock still keeps writers from interfering with each other. If a stale 0 is *not* harmless, move the check inside the lock.

> [!question] 2. Explain the cause  
> A teammate says: "Our full test suite passed under TSan, so the program has no races." Give the reasons this does not follow, and say what a clean run does tell you.

> [!check]- Answer & Why
>
> - **Wrong property:** TSan looks for data races. A race condition built from correctly locked or atomic accesses breaks an invariant without any unordered plain pair.
> - **Paths:** code that the tests never ran was never observed.
> - **Schedules:** another synchronization can accidentally order a racy pair in the runs that happened.
>
> A clean run says only that TSan found no data race in those executions. It is useful evidence, not a proof. To go further, run more paths and schedules, and argue from the invariant by searching for adversarial interleavings.

> [!question] 3. Transfer: an atomic connection slot  
> Only one thread may ever claim the slot. `busy` and `owners` start at 0.
>
> 
>
```c
static atomic_int busy, owners;

static void *claim(void *arg) {
    if (atomic_load(&busy) == 0) {
        usleep(1000);                 /* prepare the connection */
        atomic_store(&busy, 1);
        atomic_fetch_add(&owners, 1); /* atomically add 1 */
    }
    return NULL;
}
```
>
> Two threads run `claim`. Is there a data race? Give an interleaving that breaks the rule, predict TSan's verdict, and write the fix.

> [!check]- Answer & Why  
> **Data race:** none. Every access to the shared variables is atomic.
>
> **Race condition:** A loads 0, B loads 0, A stores 1 and adds 1, B stores 1 and adds 1. The result is `owners=2`.
>
> **TSan:** silent. The test run printed `owners=2` with exit status 0.
>
> **Fix:** use compare-and-swap, so that testing for 0 and writing 1 are one indivisible step.
>
> 
>
```c
int expected = 0;
if (atomic_compare_exchange_strong(&busy, &expected, 1)) {
    usleep(1000);
    atomic_fetch_add(&owners, 1);
}
```
>
> Only one thread can change `busy` from 0 to 1. The fixed program printed `owners=1`. Atomic *steps* did not make an atomic *decision* until check and claim became one operation.
>
> **Limit:** `busy == 1` now means "claimed", not "ready to use". A thread that needs the prepared connection requires a separate release/acquire ready flag or a condition variable.

---

### Retention Anchors

**Core primitives**

- **Data race:** same location, at least one write, different threads, no happens-before, at least one plain access.
- **Race condition:** some allowed interleaving breaks an invariant.
- **Report reading:** find both access blocks, then the variable, then what each side held, then the missing ordering.

**Causal edges**

- One side skips the lock → no happens-before path → data race.
- Decision, then unlock, then action → the decision goes stale → race condition, even with no data race.
- Release store read by an acquire load → earlier writes become ordered before later reads.

**Boundary conditions**

- TSan and KCSAN observe only what ran.
- Neither knows your invariant unless you express it as a check.
- A sleep is not synchronization.
- A silenced report is not a repaired design.

**One sentence to keep:** a detector report shows you a bad pair, but a clean run does not show you a correct program.
