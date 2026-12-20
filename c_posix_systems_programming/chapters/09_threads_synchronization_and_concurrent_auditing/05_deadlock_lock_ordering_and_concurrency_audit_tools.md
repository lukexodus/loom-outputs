## Deadlock, Lock Ordering, and Concurrency Audit Tools

### Advance Organizer

**Where you are.** This is unit 43 of 44, near the end of the threads chapter. You can already protect an invariant with a mutex (ch09.it03) and make threads wait for a condition with `pthread_cond_wait` inside a predicate loop (ch09.it04). You also know GDB's `break`, `run`, `next`, `print`, and `backtrace` (ch05.it01), and you have read AddressSanitizer (ASan) and UBSan reports (ch05.it04).

**The problem this unit solves.** Locks fix one failure and create two new ones:

1. **A hang.** The program stops making progress but does not crash. CPU use drops to about 0%, nothing is printed, and ASan and UBSan stay silent because no memory access is invalid.
2. **A race you cannot see.** A thread touches shared data without the right lock, and the result is only occasionally wrong.

**Three ideas to learn (and no more):**

| New idea | Plain-language definition |
| --- | --- |
| **Deadlock** and **lock ordering** | Deadlock: a group of threads where each is waiting for a lock another member holds, so none can ever continue. Lock ordering: a rule that makes this impossible. |
| **ThreadSanitizer (TSan)** and **Helgrind** | Tools that watch a *running* program and report suspected data races and conflicting lock orders. |
| **GDB thread inspection** | Commands that show what every thread is doing at the moment of a hang. |

**Default assumptions (stated so nothing is hidden):** x86-64 Linux, glibc, gcc, and no `-std=` flag (gcc's default GNU mode keeps the POSIX declarations visible).

> [!question] Entry Prediction  
> Thread 1 runs `lock(A); lock(B); ...; unlock(B); unlock(A);`. Thread 2 runs `lock(B); lock(A); ...; unlock(A); unlock(B);`. Both are started once. Does the program hang every time, never, or sometimes? Commit to an answer and a one-sentence reason before opening the key.
>
> > [!check]- Answer & Why  
> > **Sometimes.** It hangs only on the interleaving where Thread 1 already holds A *and* Thread 2 already holds B. Each then waits for the lock the other holds. If Thread 1 finishes both locks before Thread 2 starts, nothing goes wrong. This is why deadlocks survive testing. The bug is in the lock *order*, which is fixed in the source, but the hang depends on thread *timing*, which changes from run to run. In this unit you will widen the timing window with `sleep(1)` so the hang happens on every run and you can study it.

### Concrete-to-Abstract Model

**Concrete case.** A bank has two accounts, each with its own mutex protecting its `balance`. `transfer(from, to, amount)` locks `from`, then locks `to`, moves the money, and unlocks. Two transfers run at once:

| Time | Thread 1: `transfer(A, B, 10)` | Thread 2: `transfer(B, A, 20)` |
| --- | --- | --- |
| t0 | locks A (succeeds) | locks B (succeeds) |
| t1 | tries to lock B → **blocks** (Thread 2 owns it) | tries to lock A → **blocks** (Thread 1 owns it) |
| t2 | still blocked | still blocked, forever |

Each thread is waiting for a lock that can only be released by the other thread, and the other thread cannot run until it gets its own wait satisfied.

**Structural picture.** Draw each thread and lock as a node. An arrow means "waits for" or "is held by." A deadlock is a closed loop:

```mermaid
flowchart LR
  T1((Thread 1)) -->|"waits for"| B[Lock B]
  B -->|"held by"| T2((Thread 2))
  T2 -->|"waits for"| A[Lock A]
  A -->|"held by"| T1
```

**The invariant.** A deadlock needs all four of these conditions at once. Remove any one and deadlock is impossible.

| Condition | In the example | Way to break it |
| --- | --- | --- |
| Mutual exclusion | Only one thread may own a mutex | Usually not an option, because it is the point of a mutex |
| Hold-and-wait | Thread holds A while waiting for B | Take all locks together, or use `pthread_mutex_trylock` and back off |
| No preemption | The OS will not take a mutex from its owner | Usually not an option |
| **Circular wait** | T1→B→T2→A→T1 | **Lock ordering** |

**Lock ordering** is the cheapest fix. Give every lock a rank, and require every thread to acquire locks in increasing rank. *Why this works:* a cycle would need some thread holding a high-ranked lock while waiting for a lower-ranked one, and the rule forbids exactly that. Without a cycle there is no deadlock.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: reproduce, diagnose, fix

**Step 1: write the buggy program.** Type this into a blank `deadlock.c` rather than pasting it.

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

struct account {
    pthread_mutex_t lock;   /* protects balance */
    long balance;
};

static struct account acct_a = { PTHREAD_MUTEX_INITIALIZER, 100 };
static struct account acct_b = { PTHREAD_MUTEX_INITIALIZER, 100 };

struct transfer_args {
    struct account *from;
    struct account *to;
    long amount;
};

static void check(int rc, const char *what)
{
    if (rc != 0) {                      /* pthread calls return an error code, */
        fprintf(stderr, "%s: %s\n",     /* they do not set errno               */
                what, strerror(rc));
        exit(1);
    }
}

static void transfer(struct account *from, struct account *to, long amount)
{
    check(pthread_mutex_lock(&from->lock), "lock from");
    sleep(1);                           /* widen the window on purpose */
    check(pthread_mutex_lock(&to->lock), "lock to");
    from->balance -= amount;
    to->balance   += amount;
    check(pthread_mutex_unlock(&to->lock), "unlock to");
    check(pthread_mutex_unlock(&from->lock), "unlock from");
}

static void *worker(void *p)
{
    struct transfer_args *t = p;
    transfer(t->from, t->to, t->amount);
    return NULL;
}

int main(void)
{
    struct transfer_args ab = { &acct_a, &acct_b, 10 };
    struct transfer_args ba = { &acct_b, &acct_a, 20 };
    pthread_t t1, t2;

    check(pthread_create(&t1, NULL, worker, &ab), "create t1");
    check(pthread_create(&t2, NULL, worker, &ba), "create t2");
    check(pthread_join(t1, NULL), "join t1");
    check(pthread_join(t2, NULL), "join t2");
    printf("A=%ld B=%ld\n", acct_a.balance, acct_b.balance);
    return 0;
}
```

The `ab` and `ba` structs live on `main`'s stack. That is safe only because `main` joins both threads before returning, which is the stack-lifetime rule from ch09.it02.

**Step 2: compile and observe.**

```
gcc -Wall -Wextra -g -O0 -pthread deadlock.c -o deadlock
./deadlock
```

The program prints nothing and never exits. In a second terminal, `top` shows it using about 0% CPU. The threads are not spinning. The kernel has put them to sleep waiting for a lock, so no instruction is executing and no sanitizer would have anything to flag.

**Step 3: freeze it in GDB.** Run `gdb ./deadlock`, then `run`. After two seconds press **Ctrl-C** to interrupt. Then enter:

```
(gdb) info threads
(gdb) thread apply all bt
```

`info threads` lists every thread with a GDB number and a kernel thread ID (the `LWP` number). `thread apply all bt` runs `backtrace` in every thread. Trimmed, illustrative output (frame names and addresses differ by glibc version):

```
  Id   Target Id                              Frame
* 1    Thread 0x7ffff7d8a740 (LWP 4101) ...   __futex_abstimed_wait_common ...
  2    Thread 0x7ffff7d89640 (LWP 4105) ...   __lll_lock_wait ...
  3    Thread 0x7ffff7588640 (LWP 4106) ...   __lll_lock_wait ...

Thread 3 (LWP 4106):
#0  __lll_lock_wait ...
#1  pthread_mutex_lock ...
#2  transfer (from=0x...<acct_b>, to=0x...<acct_a>, amount=20) at deadlock.c:31
```

*How to read it.* Thread 1 is `main`, asleep inside `pthread_join`. Threads 2 and 3 are both stuck in a lock-wait frame under `pthread_mutex_lock`, called from line 31, which is the *second* lock in `transfer`. Two threads blocked on locks is suspicious but not yet proof of a cycle.

**Step 4: prove the cycle.** glibc records the owner of a locked mutex as a kernel thread ID. Select Thread 2, then its `transfer` frame:

```
(gdb) thread 2
(gdb) frame 2                        # use the frame number that shows transfer
(gdb) print to->lock.__data.__owner
$1 = 4106
```

Thread 2 wants `to` (B), and B is owned by LWP 4106, which is Thread 3. Repeat from Thread 3 and you will see its `to` (A) is owned by LWP 4105, which is Thread 2. That closes the loop, so you have a proven deadlock. The field name `__data.__owner` is glibc's layout, so it will differ on other C libraries.

**Step 5: fix with a global lock order.** Give each account a fixed `id` and always lock the smaller id first. The `from == to` guard is needed because locking the same default mutex twice in one thread is undefined behavior in POSIX, and on glibc it hangs.

```c
struct account { pthread_mutex_t lock; int id; long balance; };
static struct account acct_a = { PTHREAD_MUTEX_INITIALIZER, 0, 100 };
static struct account acct_b = { PTHREAD_MUTEX_INITIALIZER, 1, 100 };

static void transfer(struct account *from, struct account *to, long amount)
{
    if (from == to)
        return;
    struct account *first  = (from->id < to->id) ? from : to;
    struct account *second = (from->id < to->id) ? to : from;

    check(pthread_mutex_lock(&first->lock), "lock first");
    sleep(1);
    check(pthread_mutex_lock(&second->lock), "lock second");
    from->balance -= amount;
    to->balance   += amount;
    check(pthread_mutex_unlock(&second->lock), "unlock second");
    check(pthread_mutex_unlock(&first->lock), "unlock first");
}
```

*Why compare `id` and not the pointers?* In ISO C, relational comparison (`<`) of pointers to unrelated objects is undefined behavior. Integer ids give a well-defined total order. The `sleep(1)` stays in, because a fix that only works when the timing is lucky is not a fix. Both threads now lock A first, so the second one simply waits for the first to finish.

Recompile and run. Expected output after about two seconds: `A=110 B=90`. A is 100 − 10 + 20 and B is 100 + 10 − 20. The sum stays 200, which is the invariant this lock set protects.

#### Second tool: lock-order checkers

Both TSan and Helgrind record which order each thread acquired locks in. They warn when two orders conflict, **even if this run did not hang**. Helgrind runs an unmodified binary: `valgrind --tool=helgrind ./deadlock`. Its report contains a line like `lock order "0x... before 0x..." violated`. TSan prints `lock-order-inversion (potential deadlock)`. This catches the A/B versus B/A bug on the lucky runs where it never hangs.

#### Faded example: read a TSan report

Build and run this racy program with `gcc -g -O1 -fsanitize=thread -pthread race.c -o race && ./race`. TSan is a compile-time instrumentation, so `-fsanitize=thread` is needed at compile and link time. If it aborts at startup with a memory-mapping error, that is an environment problem on some kernels and not your code. [Environment-dependent] Lowering the kernel's `vm.mmap_rnd_bits` is the usual fix.

```c
 1  #include <pthread.h>
 2  #include <stdio.h>
 3
 4  static long hits = 0;
 5
 6  static void *worker(void *arg)
 7  {
 8      (void)arg;
 9      for (int i = 0; i < 100000; i++)
10          hits++;
11      return NULL;
12  }
13
14  int main(void)
15  {
16      pthread_t t1, t2;
17      pthread_create(&t1, NULL, worker, NULL);
18      pthread_create(&t2, NULL, worker, NULL);
19      pthread_join(t1, NULL);
20      pthread_join(t2, NULL);
21      printf("hits = %ld\n", hits);
22      return 0;
23  }
```

Typical (trimmed) report:

```
WARNING: ThreadSanitizer: data race (pid=5120)
  Write of size 8 at 0x55d0c8a3a010 by thread T2:
    #0 worker race.c:10

  Previous write of size 8 at 0x55d0c8a3a010 by thread T1:
    #0 worker race.c:10

  Location is global 'hits' of size 8 at 0x55d0c8a3a010
  Thread T2 created by main thread at:  #1 main race.c:18
  Thread T1 created by main thread at:  #1 main race.c:17
SUMMARY: ThreadSanitizer: data race race.c:10 in worker
```

> [!question]  
> Using only the report: (a) Which variable is racing, and on which source line? (b) Why does a report with two *writes* from two different threads mean a bug? (c) Write the fix (declaration plus the changed lines).
>
> > [!check]- Answer & Why  
> > **(a)** The global `hits`, at `race.c:10` (`hits++`). The `Location is global 'hits'` line names it, and the `#0 worker race.c:10` frames name the line for both accesses.
> >
> > **(b)** `hits++` compiles to load, add, store, and two threads can interleave those steps. TSan saw two accesses to the same address from different threads, at least one of them a write, with **no lock or other synchronization ordering them**. That is the definition of a data race, and in C11 it is undefined behavior. The `Previous write … by thread T1` section is the other half of the pair, because a race always involves two accesses.
> >
> > **(c)** Add `static pthread_mutex_t hits_lock = PTHREAD_MUTEX_INITIALIZER;` and change line 10 to `pthread_mutex_lock(&hits_lock); hits++; pthread_mutex_unlock(&hits_lock);`. Both threads must use the *same* mutex, because two different mutexes order nothing. Rerun: TSan is silent and the program prints `hits = 200000`.

#### Tool choice and the build boundary

| Symptom | First tool | Why |
| --- | --- | --- |
| Program hangs, 0% CPU | GDB: `info threads`, `thread apply all bt` | The evidence exists only while it is hung |
| Occasional wrong totals or data | TSan (or Helgrind) | Finds unsynchronized accesses, not just their symptoms |
| Possible lock-order bug, no hang yet | TSan or Helgrind | Both build a lock-order graph |
| Heap overflow, use-after-free | ASan | Memory-safety bugs, not thread-order bugs |

**Boundary 1.** TSan cannot be combined with ASan in one build. Both reserve their own shadow memory and intercept memory accesses, and the compiler rejects `-fsanitize=address,thread`. Use two separate builds: one with `-fsanitize=thread`, one with `-fsanitize=address,undefined`. (TSan can be paired with UBSan.) Helgrind needs no rebuild but runs the program much more slowly.

#### Misconception repair

**Misconception 1: "Deadlock needs three or more threads."** It does not. Two threads is the classic case, as in the bank example. A deadlock can even need only **one** thread:

```c
pthread_mutex_lock(&m);
pthread_mutex_lock(&m);   /* same default mutex: undefined by POSIX, hangs on glibc */
```

More threads make *longer* cycles (T1→T2→T3→T1), but two or one is enough.

**Misconception 2: "A clean TSan run proves there are no races."** TSan can only judge accesses that actually executed.

```c
static void *worker(void *arg)
{
    int fast = *(int *)arg;
    for (int i = 0; i < 100000; i++) {
        if (fast) {
            hits++;                              /* no lock */
        } else {
            pthread_mutex_lock(&hits_lock);
            hits++;
            pthread_mutex_unlock(&hits_lock);
        }
    }
    return NULL;
}
```

> [!question]  
> Run A starts two workers with `fast = 0`. Run B starts one worker with `fast = 1` and one with `fast = 0`. Predict TSan's result for each, and state what the contrast teaches.
>
> > [!check]- Answer & Why  
> > **Run A: clean. Run B: a data race report.** In Run A every executed `hits++` is protected by the same mutex, so TSan has nothing to flag. The unlocked branch exists in the source but never ran. In Run B the unlocked write races with the locked write, because one side holds no lock. The code was equally buggy in both runs, and only the inputs differed. A clean report means "no race on the paths this run executed." It is not a proof about the program. TSan also keeps only a bounded history of past accesses, so it can occasionally miss a race even on a path that did run. Helgrind shares the same executed-paths-only limit.

### Exit Check (Production & Transfer)

> [!question]  
> **Part A (causal).** In your own words: why does "always lock the lower id first" make deadlock impossible, and which of the four conditions does it remove? Then say why the fixed `transfer` still passes through `sleep(1)` without hanging.
>
> > [!check]- Answer & Why  
> > It removes **circular wait**. A wait-for cycle needs some thread to hold a higher-id lock while waiting for a lower-id one. The rule forbids that, because lower ids are always taken first. The other three conditions still hold: the locks are exclusive, a thread still holds one lock while waiting for the other, and the OS still cannot take a mutex away. The program is safe because the cycle is missing. With the sleep, both threads reach for lock A first, so one simply waits for the other to finish and then proceeds.

> [!question]  
> **Part B (transfer: three unseen failures).** For each, name the first tool, diagnose the cause, and give the fix.
>
> 1. `void log_event(void) { lock(&m); ...; unlock(&m); }` is called from `void work(void) { lock(&m); log_event(); unlock(&m); }`. The program hangs.
> 2. All four worker threads and `main` hang. GDB shows the workers inside `pthread_cond_wait` and `main` inside `pthread_join`. No `transfer`-style lock waits appear, and `__owner` of the queue mutex is 0.
> 3. A stats thread prints `q->size` without a lock while workers update it under `q->lock`. Totals are occasionally off by one, and no hang occurs.
>
> > [!check]- Answer & Why  
> > **1. GDB; self-deadlock.** `thread apply all bt` shows one thread with `work` and `log_event` both on its stack, blocked in `pthread_mutex_lock`. This is the one-thread deadlock: it already owns `m` and waits for `m` again. Fix: make `log_event` assume the caller holds the lock (for example, rename it `log_event_locked` and document that), or lock only in a public wrapper that calls the locked version.
> >
> > **2. GDB; lost wakeup, not a lock cycle.** Every thread is waiting for a *condition*, and nobody holds the mutex, so no cycle of owners exists. This looks like a deadlock but is not. The likely bug is a missing `pthread_cond_signal` or `broadcast` after changing the state, or an `if` where a `while` predicate loop belongs (ch09.it04). Fix: change state under the mutex, then signal, and wait with `while (!predicate) pthread_cond_wait(...)`.
> >
> > **3. TSan.** It is a race, not a hang, and the symptom is wrong data. TSan will point at the unlocked read of `q->size` and the locked write. Fix: take `q->lock` around the read. A clean TSan run would not have proved the code correct, unless the stats thread's path was actually run.

> [!question]  
> **Part C (unassisted production).** From a blank file `ring.c`, write a program with **three** accounts (ids 0, 1, 2, each with a mutex and balance 100) and three threads doing `transfer(0→1, 10)`, `transfer(1→2, 20)`, `transfer(2→0, 30)`, each with a `sleep(1)` between its two locks. First write the naive `from`-then-`to` locking and confirm it hangs. Use `thread apply all bt` and `__owner` to find the cycle. Then fix it with id-ordered locking and print the final balances. Finally run the fixed version under `valgrind --tool=helgrind`.
>
> > [!check]- Answer & Why  
> > **Expected observations:** The naive version hangs with a three-node cycle: Thread 1 holds 0 and waits on 1, Thread 2 holds 1 and waits on 2, Thread 3 holds 2 and waits on 0. Each `__owner` print points at the next thread's LWP, so the three arrows close the loop. This shows the cycle is not limited to two threads. The fixed version prints `0=120 1=90 2=90` (sum 300), and Helgrind reports no lock-order violations.
> >
> > **Key code:** the same `first`/`second` selection by `id`, plus the `from == to` guard, with unlocks in any order. Joining all three threads before the final `printf` gives you a safe unlocked read. If your balances differ, check that every `balance` update happens while holding *both* account locks. A clean Helgrind run only covers the interleaving it saw.

### Retention Anchors

**Core primitives.**

- **Deadlock** = threads in a closed loop of waits. All four conditions must hold: mutual exclusion, hold-and-wait, no preemption, circular wait.
- **Lock ordering** = one global rank for all locks, always acquired in increasing order. Use integer ids, not `<` on pointers to unrelated objects.
- **GDB hang triage**: `info threads` → `thread apply all bt` → `thread N` → `frame K` → `print m->__data.__owner` (glibc layout) to follow lock ownership around the cycle.
- **TSan** (`-fsanitize=thread`) and **Helgrind** (`valgrind --tool=helgrind`) report data races and lock-order conflicts. A race report names two accesses, at least one a write, with no synchronization between them.

**Causal edges.**

- Inconsistent lock order → possible circular wait → timing-dependent hang.
- One global order → no cycle → no deadlock, even with the other three conditions intact.
- Unsynchronized shared write → data race → undefined behavior → intermittent wrong results.
- A hang with every thread in `pthread_cond_wait` and no mutex owner is a lost wakeup, not a lock cycle.

**Boundary conditions.**

- TSan and Helgrind judge only executed paths. A clean report is not a proof of correctness.
- TSan and ASan cannot be combined in one build, so you need separate builds.
- The GDB `__owner` trick is glibc-specific, and frame names in backtraces vary by version.
- Locking the same default mutex twice in one thread is undefined in POSIX and hangs on glibc.

**Next unit (ch09.it06):** the capstone, in which you write a concurrent server from a blank file and audit it unaided.
