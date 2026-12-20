## Capstone: Write and Audit a Concurrent Server Unaided

### Advance Organizer

**Where you are.** This is the last unit of the curriculum (Chapter 9, unit 44 of 44). Every earlier unit gave you one tool. Here you use all of them at once, starting from a blank file.

**What you already have (one-line refreshers):**

- *Deadlock, lock ordering, audit tools (ch09.it05):* two threads waiting on each other's locks freeze forever, and ThreadSanitizer (TSan) and Helgrind report races and lock-order problems.
- *Edge-triggered mode and event-loop audit (ch08.it05):* an `epoll` loop reports which descriptors are ready, and a running server can leak file descriptors just as it leaks memory.
- *Dynamic array and linked list from a blank file (ch05.it05):* you can write a container with `create`/`destroy` pairing and prove it leak-free.

**The problem this unit solves.** Each tool so far was practiced alone. A real server has to get four things right *at the same time*:

1. Heap objects have exactly one owner.
2. Shared data is protected by locks.
3. The code contains no undefined behavior.
4. A reviewer can see evidence for all three.

**Two new ideas (and only two):**

- **Integrated design under constraints:** you choose a design *because* it makes ownership and locking easy to state and check, and you write the invariants (statements that must always be true) down before the code.
- **Audit workflow checklist:** a fixed sequence of checks (static warnings → sanitizers → Valgrind → GDB), run after every milestone, not once at the end.

**Defaults chosen for you** (so no decisions block you): Linux only, loopback address, port 9090, 4 worker threads, queue capacity 16, maximum message 1024 bytes, 2-second socket timeouts.

> [!question] Entry Prediction  
> A finished server passes a test script. The script runs 8 clients in parallel, each sends 125 well-formed requests, and every reply is correct. Two bugs are hidden in the code:
>
> - **Bug A:** if a request's length field is invalid, the worker skips `close(fd)` and `free(conn)` for that connection.
> - **Bug B:** the counter of served requests is incremented with a bare `served++`, no lock.
>
> You now run four checks *on that same test workload*: (1) the test script's own pass/fail, (2) `gcc -Wall -Wextra`, (3) a ThreadSanitizer build, (4) Valgrind memcheck with leak checking. Predict which of the four report Bug A and which report Bug B.
>
> > [!check]- Answer & Why
> >
> > - **Test script:** reports neither. Bug A lives on a path the script never takes. Bug B needs two threads to interleave inside a window of a few instructions, so the final count may well still be 1000.
> > - **`-Wall -Wextra`:** reports neither. Both are legal C, and the compiler cannot know that a path ought to release something.
> > - **TSan:** reports Bug B. It flags two threads touching one variable with no ordering between them, even on a run where the total came out right. It cannot see Bug A, because a leak is not a race.
> > - **Valgrind memcheck:** does *not* report Bug A on this workload. It only sees code that actually ran, and no malformed frame was ever sent.
> >
> > The lesson: a tool can only judge executions you give it. The audit workload must deliberately exercise error paths, and the checklist below includes a workload set for that reason.

### Concrete-to-Abstract Model

**Concrete: one connection's life.** Follow a single client (its socket is descriptor 7) through the design. Ownership means "the one piece of code responsible for eventually calling `close` and `free` on it."

| Step | Thread | Action | Who owns the `struct conn` |
| --- | --- | --- | --- |
| 1 | Acceptor | `accept()` returns fd 7; `malloc` a `struct conn` holding it | Acceptor's local variable |
| 2 | Acceptor | `queue_push` takes the lock, stores the pointer in a slot | The queue |
| 3 | Worker 2 | `queue_pop` removes the pointer under the lock | Worker 2's local variable |
| 4 | Worker 2 | Reads the request, writes the reply | Worker 2 |
| 5 | Worker 2 | `close(7)`, `free(c)` | Nobody; the object is gone |

A **worker pool** is a fixed set of threads that each loop "take a job from the queue, do it, repeat." The **bounded queue** is the shared waiting line between the acceptor and the workers. The `epoll` thread (the *acceptor*) only discovers new connections. It never talks to clients, so a slow client cannot stall it.

**Representational: the structure.**

```mermaid
flowchart LR
  L["listening socket, O_NONBLOCK"] -->|"EPOLLIN ready"| A["acceptor thread: epoll_wait, accept, malloc conn"]
  A -->|"queue_push moves ownership"| Q["bounded queue, mutex mu, capacity 16"]
  Q -->|"queue_pop moves ownership"| W1["worker 1: serve, close, free"]
  Q -->|"queue_pop moves ownership"| W2["workers 2 to 4"]
  W1 -->|"served++ under stats_mu"| S["served counter"]
  W2 -->|"served++ under stats_mu"| S
```

```mermaid
stateDiagram-v2
  [*] --> AcceptorOwns: accept then malloc
  AcceptorOwns --> QueueOwns: queue_push returns 0
  AcceptorOwns --> Destroyed: queue_push returns -1, acceptor closes and frees
  QueueOwns --> WorkerOwns: queue_pop
  WorkerOwns --> Destroyed: worker closes and frees
  Destroyed --> [*]
```

**Abstract: the invariants you will state, implement, and then audit.**

- **I1 (ownership):** each `struct conn` is referenced by exactly one of {acceptor local, one queue slot, one worker local}, and its fd is open exactly as long as the object exists.
- **I2 (queue):** whenever `mu` is held, `0 <= count <= 16`, the `count` slots starting at `head` (wrapping around) are non-NULL, and the others are NULL.
- **I3 (counter):** `served` is read or written only while holding `stats_mu`.
- **I4 (lock scope):** no thread holds two mutexes at once, and no thread does blocking I/O while holding any mutex.
- **I5 (shutdown order):** stop accepting → close the queue → join workers → close the listening socket.

**Boundary conditions.** This design suits modest connection counts. A full queue blocks the acceptor (the kernel's `listen` backlog absorbs a short burst). A stalled client occupies a worker until the 2-second timeout fires. Backpressure policy and fairness between clients are out of scope here.

### Worked -> Faded Practice + Misconception Repair

#### Worked: the shared data structures

Compile with `gcc -std=c11 -g -Wall -Wextra -pthread`. The `_GNU_SOURCE` line is needed because strict `-std=c11` hides Linux extras such as `SOCK_NONBLOCK`.

```c
#define _GNU_SOURCE
#include <errno.h>
#include <netinet/in.h>
#include <pthread.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define QCAP 16
#define NWORKERS 4

struct conn { int fd; };          /* heap object; exactly one owner at a time (I1) */

struct queue {
    pthread_mutex_t mu;
    pthread_cond_t  not_empty, not_full;
    struct conn    *slot[QCAP];   /* I2: live range is head .. head+count-1 (mod QCAP) */
    size_t          head, count;
    int             closed;       /* set once, under mu, at shutdown */
};

static struct queue g_queue = {
    .mu = PTHREAD_MUTEX_INITIALIZER,
    .not_empty = PTHREAD_COND_INITIALIZER,
    .not_full = PTHREAD_COND_INITIALIZER,
};   /* static storage: zero-filled, so slot[] starts all NULL and the
        address stays valid for every thread's whole lifetime */

static pthread_mutex_t stats_mu = PTHREAD_MUTEX_INITIALIZER;
static unsigned long served;      /* I3: guarded by stats_mu */

static void count_served(void)
{
    pthread_mutex_lock(&stats_mu);
    served++;
    pthread_mutex_unlock(&stats_mu);
}

/* returns 0: queue now owns c.  returns -1: closed, caller still owns c. */
static int queue_push(struct queue *q, struct conn *c)
{
    pthread_mutex_lock(&q->mu);
    while (q->count == QCAP && !q->closed)      /* predicate loop, not "if" */
        pthread_cond_wait(&q->not_full, &q->mu);
    if (q->closed) {
        pthread_mutex_unlock(&q->mu);
        return -1;
    }
    q->slot[(q->head + q->count) % QCAP] = c;
    q->count++;
    pthread_cond_signal(&q->not_empty);
    pthread_mutex_unlock(&q->mu);
    return 0;
}

/* queue_pop goes here: you write it in the faded step below */

static void queue_close(struct queue *q)
{
    pthread_mutex_lock(&q->mu);
    q->closed = 1;
    pthread_cond_broadcast(&q->not_empty);      /* broadcast: EVERY sleeper must */
    pthread_cond_broadcast(&q->not_full);       /* wake up and notice 'closed'   */
    pthread_mutex_unlock(&q->mu);
}
```

**Why it is built this way:**

- `while`, not `if`, around `pthread_cond_wait`: a waiter can wake spuriously, or another thread can take the slot first, so the condition must be rechecked.
- `queue_push` returns -1 without taking ownership, so the caller's cleanup is unambiguous.
- `queue_close` uses broadcast because `signal` wakes only one sleeping worker, and the other three would sleep forever and `pthread_join` would hang.

#### Worked: workers, acceptor, and `main`

```c
static int serve(int fd) { (void)fd; return 0; }   /* milestone-1 stub; contract in the gate */

static void *worker_main(void *arg)
{
    struct queue *q = arg;                 /* points at a static: safe lifetime */
    struct conn *c;
    while ((c = queue_pop(q)) != NULL) {   /* NULL = closed AND empty */
        if (serve(c->fd) == 0)             /* serve() NEVER closes the fd */
            count_served();
        close(c->fd);                      /* single exit: one close, */
        free(c);                           /* one free, on every path */
    }
    return NULL;
}

static volatile sig_atomic_t stop;
static void on_signal(int sig) { (void)sig; stop = 1; }   /* flag-and-handle */

static void acceptor_loop(int lfd, struct queue *q)
{
    int ep = epoll_create1(EPOLL_CLOEXEC);
    if (ep < 0) { perror("epoll_create1"); return; }
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = lfd };
    if (epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev) < 0) { perror("epoll_ctl"); close(ep); return; }

    while (!stop) {
        struct epoll_event out;
        int n = epoll_wait(ep, &out, 1, 200);       /* 200 ms timeout: re-check 'stop' */
        if (n < 0) { if (errno == EINTR) continue; perror("epoll_wait"); break; }
        if (n == 0) continue;
        for (;;) {                                  /* drain pending connections */
            int fd = accept(lfd, NULL, NULL);       /* lfd is O_NONBLOCK */
            if (fd < 0) {
                if (errno == EINTR || errno == ECONNABORTED) continue;
                break;                              /* EAGAIN: nothing more now */
            }
            struct conn *c = malloc(sizeof *c);
            if (c == NULL) { close(fd); continue; }
            c->fd = fd;
            if (queue_push(q, c) < 0) { close(fd); free(c); break; }
        }
    }
    close(ep);
}
```

**Why:**

- The 200 ms timeout exists because a signal may be delivered to a *worker* thread. Then the acceptor's `epoll_wait` gets no `EINTR`, and only the timeout lets it notice `stop`.
- The `accept` loop runs until `EAGAIN`. With a non-blocking listener, one readiness report can cover several waiting connections.
- Accepted sockets are ordinary blocking sockets on Linux, because they do not inherit `O_NONBLOCK` from the listener.

```c
static int listen_on(unsigned short port)
{
    int fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
    if (fd < 0) return -1;
    int one = 1;
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(port),
                             .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    if (setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one) < 0 ||
        bind(fd, (struct sockaddr *)&a, sizeof a) < 0 ||
        listen(fd, 128) < 0) {
        close(fd);
        return -1;
    }
    return fd;
}

int main(void)
{
    struct sigaction sa = { .sa_handler = on_signal };   /* no SA_RESTART on purpose */
    sigemptyset(&sa.sa_mask);
    sigaction(SIGINT, &sa, NULL);
    sigaction(SIGTERM, &sa, NULL);
    struct sigaction ign = { .sa_handler = SIG_IGN };    /* writes to dead clients */
    sigemptyset(&ign.sa_mask);                           /* return EPIPE, not kill us */
    sigaction(SIGPIPE, &ign, NULL);

    int lfd = listen_on(9090);
    if (lfd < 0) { perror("listen_on"); return 1; }

    pthread_t tid[NWORKERS];
    int started = 0;
    for (; started < NWORKERS; started++)
        if (pthread_create(&tid[started], NULL, worker_main, &g_queue) != 0) break;

    if (started == NWORKERS) acceptor_loop(lfd, &g_queue);   /* I5, in order: */
    queue_close(&g_queue);                                    /* 1 stop accepting (loop ended) */
    for (int i = 0; i < started; i++) pthread_join(tid[i], NULL);  /* 2-3 close queue, join */
    close(lfd);                                               /* 4 close listener */
    printf("served %lu\n", served);   /* safe: all workers joined, no concurrent access */
    return started == NWORKERS ? 0 : 1;
}
```

Because `main` returns normally after a signal, leak checkers get their end-of-run report. A process killed with `kill -9` produces none, so always stop audited runs with SIGINT.

#### Faded: you write `queue_pop`

> [!question]  
> Write `static struct conn *queue_pop(struct queue *q)`. Requirements:
>
> - It blocks while the queue is empty and not closed.
> - It returns `NULL` only when the queue is closed **and** empty. Items already queued when shutdown starts must still be handed out so they get closed and freed.
> - It must keep invariant I2 and wake a blocked producer.
>
> Write it before opening the key.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > static struct conn *queue_pop(struct queue *q)
> > {
> >     pthread_mutex_lock(&q->mu);
> >     while (q->count == 0 && !q->closed)
> >         pthread_cond_wait(&q->not_empty, &q->mu);
> >     if (q->count == 0) {                 /* here: closed AND drained */
> >         pthread_mutex_unlock(&q->mu);
> >         return NULL;
> >     }
> >     struct conn *c = q->slot[q->head];
> >     q->slot[q->head] = NULL;             /* I2: non-live slots are NULL */
> >     q->head = (q->head + 1) % QCAP;
> >     q->count--;
> >     pthread_cond_signal(&q->not_full);   /* a slot just freed up */
> >     pthread_mutex_unlock(&q->mu);
> >     return c;                            /* ownership: queue -> caller */
> > }
> > ```
> >
> > - The loop exits when either `count > 0` or `closed`. Testing `count == 0` afterwards distinguishes "closed and empty" (return `NULL`) from "closed but items remain" (keep draining). If you tested `closed` alone, queued connections would leak with their fds still open.
> > - Every path that returns unlocks first. A missed unlock on the `NULL` path would freeze the shutdown.
> > - Setting the slot to `NULL` makes the invariant checkable: a debugger or assertion can confirm that slots outside the live range are empty.

#### Misconception repair

**Misconception 1: "Auditing is a one-time step after the code is finished."**  
The entry prediction already shows the problem. An end-of-project audit faces the whole program with no hint of which of dozens of lines caused a report. It also tends to run with only the workload that already passes.

The fix is the checklist, run after **every milestone** (queue → acceptor → `serve` → counter). A new report then points at the few lines you just wrote. It also makes bug reports cheap, because the suspect is the code you just added.

**Misconception 2: "If all tests pass, ownership and locking are correct."**  
Tests check *outputs*. Ownership and locking are properties of *every possible execution*, including the rare interleaving and the error path. Here is a concrete case. Compile this and look at the counter:

```bash
gcc -S -O1 -o - -std=c11 server.c | grep -A3 'served'
```

You will see either a load, an add, and a store, or a single `add DWORD PTR served[rip], 1`. Without a `lock` prefix, even the single-instruction form is not atomic across cores. Two workers can both load 41 and both store 42. That is the same three-step interleaving from the earlier `counter++` unit, and it is also undefined behavior in C11.

Whether a test *observes* the lost update depends on timing, which is why TSan, which checks for missing ordering rather than wrong totals, is the right tool.

### The Audit Workflow Checklist

Run these four stages in order after each milestone. Each one catches what the previous ones cannot.

| Stage | Command (via Makefile targets below) | Catches | Blind to |
| --- | --- | --- | --- |
| 1. Static | `make server` (`-Wall -Wextra -Wshadow`), then a manual read against I1–I5 | Missing returns, unused results, type mix-ups; ownership gaps you can see by reading | Anything that depends on runtime behavior |
| 2a. ASan + UBSan | `make asan`, run the workload, stop with SIGINT | Out-of-bounds, use-after-free, double free, leaks at exit (LeakSanitizer), signed overflow, bad shifts | Races; code paths not run |
| 2b. TSan | `make tsan`, run the workload | Data races, lock-order inversions | Leaks, memory errors. It cannot be combined with ASan in one binary. |
| 3. Valgrind | `valgrind --leak-check=full --show-leak-kinds=all --track-fds=yes ./vg` (and `--tool=helgrind` as a race cross-check) | Leak categories with allocation stacks, leaked descriptors, uninitialized reads | Slow; needs a plain `-O0 -g` build, not a sanitizer build |
| 4. GDB | `gdb -p PID`, then `info threads`, `thread apply all bt`; `watch g_queue.count if g_queue.count > 16` | The *live* state: who is blocked where, and whether an invariant ever breaks | It only shows what you ask it to look at |

```make
CFLAGS = -std=c11 -Wall -Wextra -Wshadow -g -pthread
server: server.c ; $(CC) $(CFLAGS) -O2 -o $@ $<
asan:   server.c ; $(CC) $(CFLAGS) -O1 -fno-omit-frame-pointer -fsanitize=address,undefined -o $@ $<
tsan:   server.c ; $(CC) $(CFLAGS) -O1 -fsanitize=thread -o $@ $<
vg:     server.c ; $(CC) $(CFLAGS) -O0 -o $@ $<
```

**Environment notes:**

- In some containers LeakSanitizer refuses to run without ptrace permission. If so, use Valgrind for leak checks.
- On some kernel and toolchain combinations TSan aborts at startup with a memory-mapping error. Lowering `vm.mmap_rnd_bits` (for example `sudo sysctl vm.mmap_rnd_bits=28`) is a commonly reported fix. [Unverified for your exact toolchain.] Helgrind is the fallback.

**Expected healthy GDB view** of an idle server: the main thread is inside `epoll_wait`, and the four workers are inside `pthread_cond_wait`. The names of glibc's internal futex frames vary by version. If a worker is elsewhere while idle, something is wrong with I4 or the shutdown logic.

**Audit workload set.** Run each of these against every sanitizer build, because a tool only judges executions it sees:

- **W1:** 8 clients × 125 well-formed requests.
- **W2:** length field 0, and length field 2000 (both invalid).
- **W3:** a client that disconnects after sending half a payload.
- **W4:** a client that connects and sends nothing (exercises the 2-second timeout).
- **W5:** 50 simultaneous connections, more than the queue capacity of 16, to exercise the full-queue wait.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** Why does the worker loop call `close(c->fd)` and `free(c)` in one place after `serve` returns, rather than having `serve` close the fd on its error paths? Name the invariant this protects and describe the leak it prevents.
>
> > [!check]- Answer & Why  
> > It protects **I1**: exactly one owner, and the fd is open exactly as long as the object exists. If `serve` closed the fd on some paths, the worker would also need to know *which* paths did, or it would double-close (closing a number another thread may already have reused for a different connection) or skip the free. With one cleanup point, every outcome of `serve`, success or any error, ends in the same two calls, so no path can leave the fd open or the struct allocated. This is the single-exit cleanup pattern from the earlier ownership unit, applied across a thread boundary.

> [!question]  
> **Transfer.** A teammate adds a `/stats` feature. A new function `report()` locks `stats_mu` and, while holding it, locks `g_queue.mu` to read `count`. Meanwhile a modified `queue_pop` locks `g_queue.mu` and, while holding it, calls `count_served()`, which locks `stats_mu`. All tests pass. (a) What can go wrong and under which condition? (b) Which tools would show it, and what would each show? (c) State two repairs.
>
> > [!check]- Answer & Why  
> > (a) **Deadlock by lock-order inversion:** one thread holds `stats_mu` and waits for `mu`, another holds `mu` and waits for `stats_mu`. Both wait forever. It happens only when the two calls overlap in a narrow window, which is why tests pass. It also violates I4 (no nested locks).  
> > (b) **GDB:** `thread apply all bt` on the frozen process shows both threads inside `pthread_mutex_lock`, each in a different function. **TSan** and **Helgrind** can report a lock-order violation *before* any hang, because they record the order in which locks are taken, so one run that acquires them in both orders is enough to produce the warning.  
> > (c) *Repair 1:* a global lock order (always `mu` before `stats_mu`) applied everywhere. *Repair 2 (preferred, restores I4):* never nest. `report()` copies `served` under `stats_mu`, releases it, then reads `count` under `mu`; `queue_pop` releases `mu` before calling `count_served()`. With no nesting, no ordering can be wrong.

> [!question]  
> **Unaided gate.** From a **blank file**, with this unit's code closed, build and audit the server.
>
> **Build** (in this milestone order, running the checklist after each):
>
> 1. `server.c` skeleton: queue, acceptor, workers, stub `serve`. Audit with a client that only connects and closes.
> 2. `serve(int fd)`:
>    - First set 2-second `SO_RCVTIMEO` and `SO_SNDTIMEO` on the fd.
>    - Read a 4-byte big-endian length `n`, then `n` bytes into a `unsigned char buf[1024]`, using retry loops that handle short reads and `EINTR`.
>    - Reject `n == 0` and `n > 1024` by returning -1.
>    - Reply with the same framing, bytes upper-cased with `toupper((unsigned char)ch)`.
>    - Send with `send(..., MSG_NOSIGNAL)`.
>    - Return 0 on success, -1 on any failure, and never close the fd.
> 3. `client.c` (about 40 lines): connect, send one framed message, check the reply, plus modes for W2–W4.
> 4. The `served` counter, with its lock.
>
> **Audit and report.** Run all four checklist stages against workloads W1–W5. Then inject exactly one bug of each kind, one at a time, revert each, and record in a report which tool found it:
>
> - **Leak:** in the worker, `continue` before `free(c)` when `serve` returns -1.
> - **Undefined behavior:** in `serve`, write `buf[n] = 0` when `n == 1024`.
> - **Race:** remove the lock around `served++`.
>
> The report is a table with the columns *tool, command, workload, result, evidence line*. The clean baseline must show zero leaks, zero undefined-behavior reports, and zero races. It also needs a line stating that a clean report covers only the workloads W1–W5.
>
> > [!check]- Answer & Why  
> > **Self-grading key:**
> >
> > - **Leak bug** → found by **Valgrind** (`definitely lost`, with an allocation stack ending at the acceptor's `malloc`, plus `--track-fds=yes` listing the still-open socket) or by ASan's LeakSanitizer at exit. It appears *only* under W2 (invalid length). Under W1 alone it is invisible, which is the entry-prediction lesson. If your report shows it under W1, your injection is on the wrong path.
> > - **UB bug** → found by **ASan** as a stack-buffer-overflow with access type WRITE of size 1, pointing at your `serve` line. It appears only when a request has exactly 1024 bytes, so W2 or a dedicated max-length message must be in the workload.
> > - **Race bug** → found by **TSan** as `data race` with two stacks both ending in your counter update, usually even on W1 with correct totals. Helgrind gives an equivalent "possible data race" report.
> > - **Wrong-tool control:** also run the race build under ASan and the leak build under TSan, and note that they stay silent. This confirms the tool choice from evidence rather than assumption.
> >
> > **Clean baseline check:** `echo $?` after SIGINT-driven shutdown is 0; Valgrind summary says `definitely lost: 0 bytes` and shows no open descriptors beyond the three standard ones; TSan and ASan print nothing; `info threads` at idle shows the expected parked state.
> >
> > **Why this proves the skill:** each injected bug is invisible to the passing tests and found only by the matching tool on a workload that reaches it. That demonstrates the claim, which is not "tests pass" but "the evidence covers the paths that matter."

### Retention Anchors

**Core primitives (what you now compose):** `malloc`/`free` with one owner; `pthread_mutex` and `pthread_cond` with a predicate loop; non-blocking `accept` under `epoll_wait`; the flag-and-handle signal pattern; blocking socket I/O with retry loops and timeouts; the four-stage audit.

**Causal edges to remember:**

- Single exit cleanup → no path can leak (I1).
- Predicate loop + broadcast at close → no lost wakeups and no hung `join`.
- No nested locks and no I/O under a lock (I4) → no lock-order deadlock and no stalled queue.
- Normal exit after SIGINT → leak checkers get to report.
- A tool only judges executions it sees → the workload must include error paths.
- Audit after each milestone → a report names the few lines you just wrote.

**Boundary conditions:**

- This design suits modest connection counts. Backpressure policy (the acceptor blocks on a full queue) and fairness between clients are not addressed.
- A stalled client holds one worker for up to the 2-second timeout.
- Dynamic tools show only observed behavior. A clean report means "none found on these workloads," not "none exist."
- ASan, TSan, and Valgrind do not combine: use separate builds and runs.

**What comes next:** nothing. This is the final unit of the curriculum, and the checklist above is meant to carry into the programs you write on your own.
