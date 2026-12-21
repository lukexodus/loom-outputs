## Reading Hang Evidence

*Chapter 7: Deadlock, Race, and Hang Diagnosis · Unit 48 of 61*

### Advance Organizer

**Goal.** Given a program or kernel that has stopped making progress, work out **who is waiting, what they are waiting for, and who is supposed to provide it**.

**What you already have**

- **First kernel traces:** `strace` shows the system calls a program makes, which are its requests to the kernel.
- **Futexes:** an uncontended lock stays entirely in user space, and a thread asks the kernel to put it to sleep (`FUTEX_WAIT`) only when it has to wait.
- **Locking inside the kernel:** kernel code has its own locks, and whether it may sleep while waiting depends on its context.

**New words**

| Term | Plain meaning |
| --- | --- |
| Hang | The program is still alive but has stopped doing useful work |
| TID (thread ID) | The kernel's number for one thread. `gdb` calls it **LWP** (lightweight process) |
| Backtrace (stack) | The chain of function calls a thread is inside right now, innermost first |
| `gdb` | A debugger: a tool that pauses a running program and lets you inspect it |
| glibc | The standard C library on most Linux systems, which implements `pthread_mutex_lock` |
| Kernel log | The kernel's message record, printed by the command `dmesg` |

**When to use this procedure:** threads appear to be **asleep and staying asleep**. It reconstructs the wait-for graph you met in *Anatomy of Deadlock*, but from live evidence instead of from source code.

> [!question] Entry Prediction  
> Two threads deadlock on two ordinary `pthread` mutexes. You wait ten minutes.
>
> 1. What deadlock warning will `dmesg` show?
> 2. If you now attach `strace` to all threads, will you see a busy stream of calls or almost nothing?

> [!check]- Answer & Why
>
> 1. **None.** The threads are in *interruptible* sleep (state `S`). The kernel's hung-task check looks for *uninterruptible* sleep (state `D`). To the kernel, these threads look like any program waiting patiently.
> 2. **Almost nothing.** Each thread shows one unfinished `futex` call. A sleeping thread makes no new system calls.
>
> A silent kernel log does **not** mean there is no deadlock.

### Conceptual Why + Worked Example

#### Why a snapshot works

A blocked thread is frozen at the point where it went to sleep. Its stack does not change until something wakes it, so a snapshot taken minutes later still describes the original wait.

Each arrow in a wait-for graph needs **two facts**:

1. **The wait:** thread X is asleep trying to get R.
2. **The provider:** thread Y holds R, or is the one expected to signal it.

A backtrace or `strace` line gives the first fact. The second usually needs extra evidence, because an ordinary futex wait gives the kernel an address and an expected value, not the name of an owner.

```mermaid
graph LR
    S["Thread states<br/>asleep or running?"] --> T["strace -f<br/>which address or value?"]
    T --> B["gdb backtraces<br/>which line of my code?"]
    B --> O["Owner lookup<br/>who must act?"]
    O --> G["Wait-for graph<br/>is there a cycle?"]
```

#### Worked Example 1: a user-space deadlock

```c
#include <pthread.h>
#include <unistd.h>

pthread_mutex_t accounts = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_t audit    = PTHREAD_MUTEX_INITIALIZER;

void *transfer(void *arg) {
    pthread_mutex_lock(&accounts);
    sleep(1);                        /* lets the other thread take audit */
    pthread_mutex_lock(&audit);
    pthread_mutex_unlock(&audit);
    pthread_mutex_unlock(&accounts);
    return NULL;
}

void *report(void *arg) {
    pthread_mutex_lock(&audit);
    sleep(1);                        /* lets the other thread take accounts */
    pthread_mutex_lock(&accounts);
    pthread_mutex_unlock(&accounts);
    pthread_mutex_unlock(&audit);
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, transfer, NULL);
    pthread_create(&b, NULL, report, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    return 0;
}
```

Build and run it. The `-g` flag keeps file names and line numbers for the debugger.

```bash
gcc -g -O0 -pthread -Wall hang.c -o hang
./hang &
```

The output below comes from a real run on Linux 6.18 with glibc 2.39, trimmed for length. Your numbers and addresses will differ.

**Step 1: are the threads asleep?**

```text
$ ps -L -o pid,tid,stat,wchan:30,comm -p 682
  PID   TID STAT WCHAN           COMMAND
  682   682 Sl   futex_do_wait   hang
  682   689 Sl   futex_do_wait   hang
  682   690 Sl   futex_do_wait   hang
```

*Why this step:* `S` means interruptible sleep (the `l` only means "multi-threaded"). `WCHAN` names the kernel function where each thread sleeps. All three are waiting on futexes, so the procedure applies.

**Step 2: what is each thread asking the kernel for?**

```text
$ strace -f -p 682
[pid 689] futex(0x55abf9720080, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
[pid 682] futex(0x7fea005ff990, FUTEX_WAIT_BITSET|FUTEX_CLOCK_REALTIME, 689, NULL, ... <unfinished ...>
[pid 690] futex(0x55abf9720040, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
```

How to read a **futex wait**:

| Piece | Meaning |
| --- | --- |
| First argument | Address of the word being waited on |
| `2` (threads 689, 690) | The three-state lock value "locked, with waiters": the signature of a glibc mutex wait here |
| `689` (thread 682) | `pthread_join` waits on a word holding the target's TID, so this says "waiting for thread 689 to exit" |
| `NULL` | No timeout: the thread will not give up on its own |
| `<unfinished ...>` | The call has not returned |

*Why this is not enough:* you have two addresses but no names, and no owners.

**Step 3: where in the source is each thread?**

```text
$ gdb -p 682 -batch -ex 'thread apply all bt' \
      -ex 'print accounts.__data.__owner' \
      -ex 'print audit.__data.__owner'

Thread 3 (LWP 689):
#0  futex_wait (expected=2, futex_word=0x55abf9720080 <audit>)
...
#4  transfer (arg=0x0) at hang.c:10
Thread 2 (LWP 690):
#0  futex_wait (expected=2, futex_word=0x55abf9720040 <accounts>)
...
#4  report (arg=0x0) at hang.c:19
Thread 1 (LWP 682):
...
#4  main () at hang.c:29
$1 = 689
$2 = 690
```

*How to read blocked-thread stacks:* frame `#0` tells you **how** the thread waits. Walk down to the first frame in **your own** code to learn **why**. Here `gdb` also translates the addresses into `audit` and `accounts`.

**Step 4: who holds each lock?** `$1` says thread 689 holds `accounts`, and `$2` says thread 690 holds `audit`. The `__owner` field is an internal detail of glibc, not a promised interface, but it is very useful for ordinary mutexes. The source agrees: lines 8 and 17 are where each lock was taken.

**Step 5: draw the graph.** Arrows point from the waiter to the thread it needs.

```mermaid
graph LR
    M["682 main"] -->|"join"| A["689 transfer<br/>holds accounts"]
    A -->|"wants audit"| B["690 report<br/>holds audit"]
    B -->|"wants accounts"| A
```

**Conclusion.** 689 and 690 form a cycle, and neither lock wait can time out, so this is a deadlock. Thread 682 is a **bystander**: stuck behind the cycle but not part of it.

**Fix.** Impose a global lock order: `report` must take `accounts` before `audit`, just as `transfer` does. This removes circular wait, one of the four necessary conditions.

#### Kernel reports: two different detectors

The kernel has two relevant reporters for **its own** waiting. They answer different questions.

|  | Lockdep report | Hung-task report |
| --- | --- | --- |
| Question | Could these kernel locks be taken in a circle? | Has a task been stuck in `D` state too long? |
| Fires when | A risky ordering is first observed | A timeout expires (commonly 120 s) |
| Shows | Lock names, both orderings, stacks | One stuck task and its stack |
| Does **not** prove | That anything is stuck now | That there is a cycle |
| Sees your `pthread` mutexes? | No | No lock knowledge of them; their `S`-state waits are skipped |

Lockdep works on **lock classes**: groups of locks that follow the same locking rules, however many individual locks there are. For example, the same kind of lock in a thousand objects is one class. [kernel](https://www.kernel.org/dochtml/latest/_sources/locking/lockdep-design.rst.txt)

#### Worked Example 2: lockdep warns, but nothing is stuck

A small kernel module (code loaded into a running kernel) runs this in **one thread**:

```c
/* first: A then B */
mutex_lock(&lock_a);  mutex_lock(&lock_b);
mutex_unlock(&lock_b); mutex_unlock(&lock_a);
/* later: B then A */
mutex_lock(&lock_b);  mutex_lock(&lock_a);
mutex_unlock(&lock_a); mutex_unlock(&lock_b);
```

This cannot deadlock here, since all of the first half is released before the second half starts. Yet a lockdep-enabled kernel complains (*illustrative and abridged, not captured from a run*):

```text
WARNING: possible circular locking dependency detected
insmod/412 is trying to acquire lock:        (lock_a)
but task is already holding lock:            (lock_b)
which lock already depends on the new lock.
...
 Possible unsafe locking scenario:
       CPU0                    CPU1
       lock(lock_b);
                               lock(lock_a);
                               lock(lock_b);
       lock(lock_a);
 *** DEADLOCK ***
```

Read it in this order:

1. **"possible"** in the first line is the key word.
2. **Trying / holding** gives the new ordering: B, then A.
3. **"already depends"** means the order A, then B was seen earlier.
4. **The CPU0/CPU1 table is a hypothetical timeline.** It shows how two threads *could* collide.

> **Misconception to drop:** "`*** DEADLOCK ***` means a deadlock happened." In this run, the module finishes loading normally. Lockdep checks whether the locks can be acquired in a circle, without waiting for the unlucky timing. Still fix the order: other threads running these paths together could hang. [docs.kernel.org](https://docs.kernel.org/7.2/_sources/locking/lockdep-design.rst.txt)

#### Worked Example 3: a hung-task report

Now two kernel threads really do take A and B in opposite orders and collide. Assume lockdep is not enabled. After the timeout (*illustrative and abridged*):

```text
INFO: task demo_t1:501 blocked for more than 122 seconds.
task:demo_t1  state:D  pid:501
Call Trace:
  __schedule
  schedule
  schedule_preempt_disabled
  __mutex_lock
  t1_fn [hungdemo]
  kthread
INFO: task demo_t1:501 is blocked on a mutex likely owned by task demo_t2:502.
```

*Reasoning:* `state:D` is why the check noticed it. The detector is built to find tasks stuck in D state. Reading the trace, `__mutex_lock` is **how** it waits and `t1_fn` is **where** your code asked. [gbmc.googlesource.com](https://gbmc.googlesource.com/linux/+/abf8c33470f78e2226ee3dcdc69004660020ab47/kernel/hung_task.c)

The last line appears only on newer kernels built with `CONFIG_DETECT_HUNG_TASK_BLOCKER`, and its owner is reported as likely, not certain. To claim a cycle, you still need the matching report or stack for `demo_t2` showing that it waits for `demo_t1`. [gbmc.googlesource.com](https://gbmc.googlesource.com/linux/+/1ea806165ec5fb8bca5d9990392fdb4f53a97977/kernel/hung_task.c)[kunit.googlesource.com](https://kunit.googlesource.com/linux/+/46fec1c3029b552ec63b2d01af9d43a386f043ea/kernel/hung_task.c)

> **Misconception to drop:** "A deadlocked program will eventually trigger a hung-task warning." In Worked Example 1 the threads were in `S`, not `D`. Waiting ten hours changes nothing.

### Faded Example

A different program hangs. The first two steps are done for you.

```text
[pid 719] futex(0x55d5e5b3e040, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
[pid 717] futex(0x7ff3185ff990, FUTEX_WAIT_BITSET|FUTEX_CLOCK_REALTIME, 719, NULL, ... <unfinished ...>

LWP 719:  futex_wait (futex_word=... <settings>)  ←  worker () at join.c:4
LWP 717:  __pthread_clockjoin_ex (...)            ←  main ()   at join.c:12

(gdb) print settings.__data.__owner
$1 = 717
```

> [!question] Complete the diagnosis
>
> 1. Thread 719 waits for ______, which is provided by thread ______.
> 2. Thread 717 waits for ______, which is provided by thread ______.
> 3. Is there a cycle? Only one mutex exists, so how is that possible?
> 4. Propose a fix.

> [!check]- Answer & Why
>
> 1. 719 waits for the mutex `settings`, **held by 717** (the owner field).
> 2. 717 waits for **719 to exit** (the expected value in the join's futex wait is 719).
> 3. **Yes:** 719 → 717 → 719. A cycle does not need two locks. One arrow is a mutex and the other is a join. Anything a thread can only get from another thread can form an arrow.
> 4. Release `settings` **before** `pthread_join`. `worker` can then take the lock, finish and exit. Do not remove `worker`'s lock if it protects shared data.

### Boundary Conditions & Failure Modes

**Collecting evidence**

- Attaching `strace` or `gdb` may require `sudo` because of system security settings. `gdb` also **pauses the whole process** while attached, which matters for a live service.
- Without `-g`, you may lose line numbers. Optimized builds can merge or remove frames.
- `/proc/PID/task/TID/stack` (usually root only) shows the **kernel** side of a stack. In Worked Example 1 it ends in futex functions for every thread and says nothing about your source lines.

**Drawing arrows**

- A condition variable or semaphore has **no owner**. You must find from the code which thread was supposed to signal or post.
- A reader-writer lock may have several holders, so one owner number is not the whole story.
- One unchanged snapshot can be a slow wait. Take a second one later. A **cycle of waits with no timeout or back-off** is far stronger evidence than elapsed time.
- Running threads (`R`), as in spinning or livelock, do not fit this procedure. Their stacks keep changing, and a user-space spinlock makes no system call for `strace` to show.

**Kernel detectors**

- Lockdep knows only kernel lock orderings that have **actually executed**. Silence is not proof of safety. It can also raise false alarms when same-class nesting is safe but not annotated.
- Lockdep is often disabled in production kernels, and it stops checking after its first report.
- Hung-task detection is about **sleep state**, not program type. A thread of your application *can* be reported if it is stuck in `D` inside the kernel.
- Killable and interruptible kernel waits are not reported. There is also a report limit, which has defaulted to 10, so later hangs may go unprinted. [android-kvm.googlesource.com](https://android-kvm.googlesource.com/linux/+/refs/heads/for/upstream/pkvm-panic-instr/kernel/hung_task.c)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: reconstruct the graph
>
> 
>
```text
[pid 738] futex(0x...b080, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
[pid 739] futex(0x...b0c0, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
[pid 740] futex(0x...b040, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
[pid 741] futex(0x...b080, FUTEX_WAIT_PRIVATE, 2, NULL <unfinished ...>
[pid 736] futex(0x...f990, FUTEX_WAIT_BITSET|..., 738, NULL, ... <unfinished ...>

Addresses:  cache = 0x...b040   idx = 0x...b080   stats = 0x...b0c0
Owners:     cache = 738         idx = 739         stats = 740
```
>
> Draw the wait-for graph. Which threads are in the cycle, and which are bystanders? Would ending thread 741's wait cure the hang? Give a lock order that prevents it.

> [!check]- Answer & Why
>
| Waiter | Waits for | Needs thread |
| --- | --- | --- |
| 738 | `idx` | 739 |
| 739 | `stats` | 740 |
| 740 | `cache` | 738 |
| 741 | `idx` | 739 |
| 736 | exit of 738 | 738 |
>
> **Cycle:** 738 → 739 → 740 → 738. **Bystanders:** 741 and 736, which point into the cycle while nothing in the cycle points back to them.
>
> Ending 741's wait cures nothing, because it holds none of the three locks.
>
> **Order:** `cache` before `idx` before `stats`. Thread 740 broke it by holding `stats` while asking for `cache`.

> [!question] Problem B: a new kind of wait  
> A program creates a `producer` and a `consumer`, then joins them. It hangs, and only `main` and `consumer` still exist.
>
> 
>
```text
[pid 758] futex(..., FUTEX_WAIT_BITSET|..., 761, NULL, ... <unfinished ...>
[pid 761] futex(0x...0a8, FUTEX_WAIT_BITSET_PRIVATE|..., 0, NULL, ... <unfinished ...>

LWP 761:  pthread_cond_wait (cond=<ready>, mutex=<m>)  ←  consumer () at cv.c:14
(gdb) print m.__data.__owner
$1 = 0
```
>
> Is this a deadlock cycle? What probably happened, and what code change would fix it?

> [!check]- Answer & Why  
> **No cycle.** 758 waits for 761, but 761 waits for a *signal*. No thread holds `m` (a condition wait releases it), and the only thread expected to signal has exited.
>
> The likely cause is a **lost wakeup**: the producer signalled before the consumer began waiting, and a signal is not stored for later. Confirm this in the source by looking for a missing predicate. The snapshot alone shows the current wait, not the history.
>
> 
>
```c
bool has_data = false;          /* guarded by m; needs <stdbool.h> */

/* producer */
pthread_mutex_lock(&m);
has_data = true;
pthread_cond_signal(&ready);
pthread_mutex_unlock(&m);

/* consumer */
pthread_mutex_lock(&m);
while (!has_data)
    pthread_cond_wait(&ready, &m);
pthread_mutex_unlock(&m);
```
>
> The predicate **remembers** that the event happened. The `while` loop rechecks it after every wakeup.
>
> Note that the `0` in the futex call is internal condition-variable bookkeeping. It does not mean "unlocked mutex" or "thread 0".

> [!question] Problem C: judge a claim  
> Your application is frozen, with all threads in `S` on futexes. The kernel log holds one lockdep warning about two driver locks from yesterday, and no hung-task message. A teammate says: "The driver deadlocked, and that froze our app. No hung task, so our own locks are fine." Assess both claims.

> [!check]- Answer & Why  
> **First claim: not supported.** A lockdep warning reports a *possible* ordering problem, possibly seen on a run that completed normally. Nothing shown links it to these futex waits. It is still a real item to report to the driver's maintainers.
>
> **Second claim: wrong.** Hung-task checks skip interruptible sleep, so a user-space futex deadlock produces no message.
>
> **Next action:** capture all thread backtraces, map each futex address to an object, find each owner or expected signaller, and draw the graph.

### Retention Anchors

**Decision triggers**

| You see | Do this |
| --- | --- |
| Threads in `S`, waiting on futexes | `strace -f`, then all backtraces, then owners |
| Futex value `2` in a glibc mutex stack | Look up which thread owns that mutex |
| Join futex with a TID as its value | Draw an arrow to that TID |
| `pthread_cond_wait` in the stack | Find the predicate and the thread that should signal |
| "possible circular locking dependency" | Compare the two orderings. Do not assume a hang |
| "blocked for more than N seconds" | Read the `D`-state stack, then look for who it needs |

**Invariants**

- Every arrow needs both a waiter and a provider.
- Only a cycle shows circular wait. A long wait alone does not.
- A detector's silence is not evidence of correct locking.

**Error traps**

- Stopping at frame `#0` instead of walking down to your own code.
- Calling every stuck thread part of the deadlock, including bystanders.
- Expecting `dmesg` to diagnose user-space mutexes.
- Reading a lockdep warning as a record of something that already happened.
