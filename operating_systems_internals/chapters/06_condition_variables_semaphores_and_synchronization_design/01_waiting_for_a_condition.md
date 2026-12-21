## Waiting for a Condition

### Advance Organizer

**Where you are.** You can stop two threads from touching shared data at the same time. Now you need one thread to pause **until something has happened**.

**Prerequisite refreshers**

- **Mutex:** a lock that only one thread can hold at a time, used so that a rule about shared data (an *invariant*) is never seen half-updated by others who take the same lock.
- **Futex:** a Linux system call that puts a thread to sleep only if a memory word still holds the value the thread expects, and that lets another thread wake it.

**The problem.** A parent thread starts a child and must not continue until the child has finished its work. A mutex can say "not at the same time". By itself it has no convenient way to say "not yet, so sleep until there is news".

You met a version of this with processes: `wait()` lets a parent wait for a child process. It works even if the child has already exited, because the kernel keeps the exit status until the parent collects it. With threads, you will build the waiting yourself and decide **what does the remembering**.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| Condition variable wait and signal | A place where threads sleep, and a way to wake a sleeper |
| Atomic unlock-and-sleep | Releasing the mutex and going to sleep with no opening in between for a wakeup to be missed |
| Lost wakeup | The wake happens before the sleep, so the sleeper is never woken |

### Entry Prediction

> [!question] Commit before reading on  
> `c` is a condition variable (a place to sleep until signalled). Thread A signals `c` while nobody is sleeping there. One second later, thread B starts waiting on `c`. No other signal is ever sent. What does B do?
>
> 1. Returns at once, because a signal is pending.
> 2. Stays asleep.
> 3. Returns with an error saying the signal was missed.

> [!check]- Answer & Why  
> **2. B stays asleep.** A signal is an action aimed at whoever is sleeping *at that moment*. With no sleeper, it changes nothing that B could later find. There is no pending flag and no count.
>
> (The POSIX standard does allow a wait to return occasionally without a matching signal, but no program can rely on that to rescue it.)

### Concrete-to-Abstract Model

#### The three objects

| Object | Job | Remembers anything? |
| --- | --- | --- |
| `int done` | Records whether the child has finished | **Yes.** It stays 1 once set. |
| `pthread_mutex_t m` | Protects `done` | Only whether it is locked |
| `pthread_cond_t c` | Gives the parent a place to sleep | **No record of past signals** |

The two operations on `c` are:

- `pthread_cond_wait(&c, &m)`: you must already hold `m`. The call releases `m` and puts you to sleep on `c` as one step. After you are woken, it takes `m` again **before returning**.
- `pthread_cond_signal(&c)`: wakes at least one thread currently sleeping on `c`. If there is none, it has no effect.

#### The complete program

```c
#include <pthread.h>
#include <stdio.h>

int done = 0;                                   // the fact
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;  // protects the fact
pthread_cond_t  c = PTHREAD_COND_INITIALIZER;   // place to sleep

void *child(void *arg) {
    (void)arg;
    printf("child: working\n");
    pthread_mutex_lock(&m);
    done = 1;                   // first record the fact
    pthread_cond_signal(&c);    // then wake a sleeper, if any
    pthread_mutex_unlock(&m);
    return NULL;
}

int main(void) {
    pthread_t t;
    printf("parent: begin\n");
    if (pthread_create(&t, NULL, child, NULL) != 0) return 1;

    pthread_mutex_lock(&m);
    while (done == 0)               // has it happened?
        pthread_cond_wait(&c, &m);  // no: release m and sleep
    pthread_mutex_unlock(&m);

    printf("parent: child is done\n");
    pthread_join(t, NULL);          // here, just cleans up the thread
    return 0;
}
```

Compile with `cc -Wall -Wextra -pthread join.c -o join`.

`pthread_join` could do this waiting for you. You are building it by hand to see the parts. Write `while`, not `if`, so the parent looks at `done` again after `wait` returns. A later unit explains that choice fully.

#### Both orders work

The scheduler may let either thread reach the mutex first.

```mermaid
sequenceDiagram
    participant P as Parent
    participant S as Shared objects
    participant C as Child
    alt Parent takes the mutex first
        P->>S: lock m and see done is 0
        P->>S: cond_wait releases m and sleeps on c
        C->>S: lock m and set done to 1
        C->>P: signal c wakes the sleeping parent
        C->>S: unlock m
        P->>S: retake m, see done is 1, unlock
    else Child takes the mutex first
        C->>S: lock m and set done to 1
        C->>S: signal c finds no sleeper
        C->>S: unlock m
        P->>S: lock m, see done is 1, unlock without waiting
    end
```

#### The invariant

> **Whenever `m` is free: if the parent is asleep on `c`, then `done` is 0.**

In words, the parent is never left sleeping through news that has already been published. The child changes `done` and signals while holding `m`, so by the time it releases `m`, a sleeping parent has been woken.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the parent arrives first

| Step | Actor and action | `done` | Holds `m` | Parent | Why it matters |
| --- | --- | --- | --- | --- | --- |
| 1 | Parent locks `m` | 0 | Parent | running | Nobody following the lock rule can change `done` now |
| 2 | Parent tests `done == 0`: true | 0 | Parent | running | It has a reason to sleep |
| 3 | Parent calls `cond_wait` | 0 | free | blocked on `c` | The child can now get in |
| 4 | Child locks `m` | 0 | Child | blocked | The parent is already registered as a sleeper |
| 5 | Child sets `done = 1` | 1 | Child | blocked | The fact is recorded |
| 6 | Child signals `c` | 1 | Child | woken | Waking is not yet running, and `wait` still needs `m` |
| 7 | Child unlocks `m` | 1 | free | runnable | The parent can now take `m` |
| 8 | `cond_wait` retakes `m` and returns | 1 | Parent | running | The caller gets the lock back, as promised |
| 9 | Parent tests again: false, then unlocks | 1 | free | running | It proceeds |

If the child goes first, the signal at its step does nothing. That is harmless: the parent later reads `done == 1` and never calls `wait`.

#### Worked example 2: remove one part at a time

**A. Remove the state variable.**

```c
// child                        // parent
pthread_mutex_lock(&m);         pthread_mutex_lock(&m);
pthread_cond_signal(&c);        pthread_cond_wait(&c, &m);
pthread_mutex_unlock(&m);       pthread_mutex_unlock(&m);
```

If the child runs first, its signal finds no sleeper. The parent then sleeps, with nothing left to wake it. This is a **lost wakeup**. The mutex does not help, because nothing recorded that the child had finished.

**B. Remove the mutex from the child.** (`cond_wait` requires a mutex, so the parent still uses one.)

```c
done = 1;                  // BUG: m not held
pthread_cond_signal(&c);
```

| Order | Parent | Child |
| --- | --- | --- |
| 1 | locks `m`, reads `done == 0` |  |
| 2 |  | writes `done = 1` |
| 3 |  | signals: no sleeper yet |
| 4 | calls `cond_wait` and sleeps |  |

The parent's lock excluded nobody, because the child never asked for it. The child slipped between the **check** and the **sleep**. This unprotected access to `done` is also undefined behaviour in C, meaning the language guarantees nothing about the result.

**C. Split unlock from sleep.** Suppose a made-up function `sleep_on(&c)` only sleeps:

```c
while (done == 0) {
    pthread_mutex_unlock(&m);
    /* <-- child can lock, set done, and signal nobody, right here */
    sleep_on(&c);
    pthread_mutex_lock(&m);
}
```

The wakeup is lost again. Swapping the two lines is no better: the parent would sleep while holding `m`, the child could never lock it, and neither would progress. That is why you need **atomic unlock-and-sleep**, where *atomic* means no signal can fall into a gap between the two actions.

**D. Remove the condition variable.**

```c
for (;;) {
    pthread_mutex_lock(&m);
    int seen = done;
    pthread_mutex_unlock(&m);
    if (seen) break;
}
```

This gives the right answer, but the parent stays runnable and repeatedly uses CPU time to learn nothing. On one core, it can also delay the very child it is waiting for.

#### How the gap is closed: back to futexes

This is a **teaching sketch**, not the real library code. Here `c->seq` is an atomic number that changes on every signal.

```text
wait(c, m):
    old = c->seq              // read while still holding m
    unlock(m)
    futex_wait(&c->seq, old)  // sleep only if seq still equals old
    lock(m)

signal(c):
    c->seq = c->seq + 1       // one indivisible update
    futex_wake(&c->seq, 1)
```

There are still separate instructions between `unlock` and sleeping. But a signal arriving there changes `seq`, so `futex_wait` refuses to sleep. The effect you care about is preserved: the signal is not missed.

Notice that changing `seq` does **not** save the signal for future callers. A thread that starts waiting later reads the new number and sleeps on it. The sketch ignores the number eventually wrapping around.

On Linux, the common C library (glibc) builds condition variables on futexes. When there are no waiters, its `pthread_cond_signal` returns without even making a futex wake call.

#### Faded example: you supply four pieces

> [!question] Wait for a configuration to load  
> The main thread must not read `config_size` until the loader thread has stored it. A size of 0 is legal. Fill blanks (1) to (4) and say why each is needed.
>
> 
>
```c
int ready = 0, config_size = 0;   // m and c as before

void *loader(void *arg) {
    (void)arg;
    int n = read_config();        // slow, so done without holding m
    pthread_mutex_lock(&m);
    config_size = n;
    /* (1) */
    /* (2) */
    pthread_mutex_unlock(&m);
    return NULL;
}

// in main, after creating the loader:
pthread_mutex_lock(&m);
while ( /* (3) */ )
    /* (4) */
int size = config_size;
pthread_mutex_unlock(&m);
```

> [!check]- Answer & Why
>
> 1. `ready = 1;` records the event, so a main thread that arrives late can still see it.
> 2. `pthread_cond_signal(&c);` wakes the main thread if it is already asleep.
> 3. `ready == 0` asks whether the event has not happened. `config_size == 0` would be wrong, because a successfully loaded size of 0 would look like "not loaded".
> 4. `pthread_cond_wait(&c, &m);` releases `m` so the loader can publish, sleeps without a missed-signal gap, and retakes `m` before returning.

#### Misconception repair: "An early signal is saved for later"

Test it. This program signals three times, then waits once.

```c
#include <pthread.h>
#include <stdio.h>

pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  c = PTHREAD_COND_INITIALIZER;

int main(void) {
    pthread_mutex_lock(&m);
    for (int i = 0; i < 3; i++)
        pthread_cond_signal(&c);
    fprintf(stderr, "signalled 3 times, now waiting\n");
    pthread_cond_wait(&c, &m);
    fprintf(stderr, "woke\n");
    pthread_mutex_unlock(&m);
    return 0;
}
```

Run `timeout 3 ./lost; echo $?`. Expect the first message, no `woke`, and exit status `124`, which means `timeout` had to stop the program. Three early signals left nothing behind.

**The repair:** the condition variable delivers a wakeup, while **your state variable remembers the event**.

**A related trap:** `wait` does not keep `m` locked while asleep. If it did, the child in the main program could never lock `m` to set `done`.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> In the correct parent-child program, why can the parent not miss the child's completion, whichever thread takes `m` first?

> [!check]- Answer & Why  
> **Child first:** it sets `done = 1` under `m`. The signal may find no sleeper, but the parent later locks `m`, reads 1, and skips the wait. The variable carried the news.
>
> **Parent first:** it checks `done` while holding `m`, so the child cannot update it between that check and the call to `wait`. `wait` releases `m` and sleeps with no missed-signal gap. The child can signal only after getting `m`, so its signal reaches the waiting parent.
>
> A complete answer needs all three: remembered state, a mutex used by both sides, and atomic unlock-and-sleep.

> [!question] 2. Diagnose and fix new code  
> A screen-drawing thread waits for a network thread to connect. The network thread sets `connected = 1` and signals `c`, both while holding `m`. The program hangs on rare runs. `strace -f` shows the screen thread in a futex wait, the network thread has exited, and no later wake appears.
>
> 
>
```c
// screen thread
if (connected == 0) {
    pthread_mutex_lock(&m);
    pthread_cond_wait(&c, &m);
    pthread_mutex_unlock(&m);
}
```
>
> Write the failing interleaving, name the failure, and write the corrected code.

> [!check]- Answer & Why
>
| Order | Screen thread | Network thread |
| --- | --- | --- |
| 1 | reads `connected == 0` without the lock |  |
| 2 |  | locks `m`, sets `connected = 1`, signals nobody, unlocks |
| 3 | locks `m`, calls `wait`, sleeps |  |
>
> This is a **lost wakeup**. The check happens outside the lock, so the news can arrive between checking and sleeping. It is rare because the other thread must run inside a very short window. The trace is consistent with this explanation, and the code shows how it can happen.
>
> 
>
```c
pthread_mutex_lock(&m);
while (connected == 0)
    pthread_cond_wait(&c, &m);
pthread_mutex_unlock(&m);
```
>
> Now the check and the entry into sleep are both covered. Adding a delay or a second signal would change the timing without removing the gap.

### Retention Anchors

**Core primitives**

- **State variable:** remembers what happened.
- **Mutex:** protects that memory, for readers and writers alike.
- **Condition variable:** a place to sleep and be woken.

**Causal edges**

- Waiter: lock → check → `wait` while not ready → unlock.
- Waker: lock → change the state → signal → unlock.
- Check and sleep separated by a gap → the signal can fall into it → lost wakeup.
- `wait` releases the mutex → the waker can make progress → `wait` retakes it before returning.

**Boundary conditions**

- A condition variable **does not remember signals**.
- The protection fails if any writer changes the state without the same mutex.
- Waiting cannot create the event. If the child has an early-return path that skips setting `done` and signalling, the parent can wait forever.
- Holding the mutex while signalling is the convention used here. POSIX also permits signalling after unlocking, but the **state change still needs the mutex**.
