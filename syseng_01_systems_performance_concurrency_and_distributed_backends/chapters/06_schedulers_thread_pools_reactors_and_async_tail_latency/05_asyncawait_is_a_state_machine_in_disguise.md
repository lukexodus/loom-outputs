## Async/Await Is a State Machine in Disguise

### Advance Organizer

In the last unit you wrote a **reactor**: an event loop that waits for readiness notifications and calls a handler for each ready connection, with each connection's progress kept in its own struct. Many languages offer `async`/`await` syntax that lets you write the same handler as straight-line code, while the compiler builds the struct and the state machine for you.

That convenience hides the two facts you need when debugging a slow service:

- **Where** can this handler pause and let other work run?
- **What** does it keep in memory while paused?

This unit makes both visible by having you do the compiler's job by hand, in C. A **task** here means one in-progress run of a handler. Unless stated otherwise, assume **one loop thread** runs all tasks.

> [!question] Entry Prediction  
> A team rewrites its service with `async`/`await`. One endpoint builds a report:
>
> 
>
```
async report(conn):
    rows = await db_get(conn)     // reply takes 10 ms
    body = render(rows)           // 80 ms of pure CPU
    await write_all(conn, body)   // socket has room
```
>
> A report starts at t = 0 ms. A tiny ping request (0.1 ms of work) arrives at **t = 5 ms**, and another at **t = 30 ms**. What latency does each ping see?

> [!check]- Answer & Why  
> **Ping 1: about 0.1 ms. Ping 2: about 60.1 ms.**
>
> At t = 5 the report is waiting for the database, so it has handed the thread back to the loop, and the ping runs at once.
>
> At t = 30 the loop thread is inside `render`, which runs from t = 10 to t = 90. Nothing in `render` hands the thread back, so the ping waits 60 ms and then runs. Both functions are `async`; only the *waiting* for the database helped.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the slow trace

```mermaid
sequenceDiagram
    participant C as Ping clients
    participant L as Loop thread
    participant D as Database
    Note over L: t=0 run report task
    L->>D: query
    Note over L: task pauses, loop is free
    C->>L: ping 1 arrives at t=5
    L-->>C: reply at t=5.1
    D-->>L: rows arrive at t=10
    Note over L: t=10 to t=90 render, thread never returns to loop
    C->>L: ping 2 arrives at t=30
    Note over C,L: ping 2 sits unread in its socket
    Note over L: t=90 write report, task finishes
    L-->>C: ping 2 reply at about t=90.1
```

The two pings are identical. The only difference is whether the report task had **given the thread back** when they arrived.

#### Representational: translate a handler by hand

Here is the handler we will translate completely:

```
async handle(conn):
    req  = await read_frame(conn)
    user = await db_get(req.user_id)
    body = render(req, user)
    await write_all(conn, body)
```

**Step 1: mark the suspension points.** A **suspension point** is a place where a task may stop, return control to the loop, and continue later. Here there are three, one per `await`.

Why "may"? If the result is already available, there is nothing to wait for, and execution can continue straight on. This is how Rust, C# and Python's `asyncio` behave. JavaScript differs slightly, as covered below.

**Step 2: find what must survive a pause.** When a C function returns, its **stack frame** (the scratch space for that one call, holding its local variables) is gone. So anything needed after a pause has to be stored somewhere else.

| Value | Created | Last used | Needed across a suspension point? | Lives in |
| --- | --- | --- | --- | --- |
| `conn` | before start | write | Yes | task struct |
| `req` | 1st await | `render` | Yes, across the 2nd | task struct |
| `user` | 2nd await | `render` | No | C stack |
| `body` | `render` | write | Yes, across the 3rd | task struct |
| `sent` (bytes written so far) | write loop | write loop | Yes | task struct |

The **saved continuation state** is this struct: *where to continue* plus *the values needed when you get there*. "Continuation" just means "the rest of the function that has not run yet."

**Step 3: write one `case` per place you can resume.** `PENDING` means "call me again later." `DONE` means "finished." The helper functions are assumed to use non-blocking descriptors and to register interest in whatever they are waiting for. Read and database error paths are omitted.

```c
typedef enum { AT_READ, AT_DB, AT_WRITE } step_t;
typedef enum { PENDING, DONE } poll_t;

typedef struct {
    step_t    step;          /* where to continue */
    conn_t   *conn;
    request_t req;
    char     *body;
    size_t    body_len, sent;
} task_t;

poll_t handle_resume(task_t *t) {
    switch (t->step) {
    case AT_READ:
        if (!read_frame(t->conn, &t->req))
            return PENDING;                      /* suspension point 1 */
        db_start(t->conn, t->req.user_id);       /* send the query once */
        t->step = AT_DB;
        /* fall through: the reply might already be here */
    case AT_DB: {
        user_t user;                             /* never needs saving */
        if (!db_poll(t->conn, &user))
            return PENDING;                      /* suspension point 2 */
        t->body = render(&t->req, &user, &t->body_len); /* no way out */
        t->sent = 0;
        t->step = AT_WRITE;
    }   /* fall through */
    case AT_WRITE:
        while (t->sent < t->body_len) {
            ssize_t n = write(t->conn->fd, t->body + t->sent,
                              t->body_len - t->sent);
            if (n > 0) { t->sent += (size_t)n; continue; }
            if (n < 0 && errno == EINTR) continue;
            if (n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK))
                return PENDING;                  /* suspension point 3 */
            break;                               /* connection failed */
        }
        free(t->body);
        return DONE;
    }
    return DONE;
}
```

Why each choice matters:

- `step` is updated **before** a later `return`, so the next call does not resend the query.
- Falling through models "the result was ready, so don't pause."
- `sent` preserves partial-write progress. Without it, a resumed task would send the start of the body again.
- The loop creates the struct with `step = AT_READ`, calls `handle_resume` on each relevant readiness event, and frees the struct on `DONE`.

```mermaid
stateDiagram-v2
    [*] --> AT_READ
    AT_READ --> AT_READ : frame incomplete, return PENDING
    AT_READ --> AT_DB : frame complete, send query
    AT_DB --> AT_DB : no reply yet, return PENDING
    AT_DB --> AT_WRITE : reply ready, render
    AT_WRITE --> AT_WRITE : socket full, return PENDING
    AT_WRITE --> [*] : all sent or failed, return DONE
```

#### Abstract: the rule

**Cooperative scheduling** means the loop can run another task only when the current task *gives the thread back*. Nothing takes it away. In the C version, "giving it back" is literally `return`.

1. Between one resume and the next `return`, no other task on this loop runs.
2. Other tasks can run only after a `return`: `PENDING` at a suspension point, or `DONE`.
3. A value needed after a suspension point must live in the saved state.

#### Faded example: your turn

> [!question] Translate this handler
>
> 
>
```
async forward(conn):
    req  = await read_frame(conn)
    key  = hash(req)
    resp = await upstream(key)    // upstream copies key when it starts
    served_count += 1             // global counter
    await write_all(conn, resp)
```
>
> (a) Which values go in the task struct? (b) Where can other tasks run? (c) Does `served_count += 1` need a mutex?

> [!check]- Answer & Why  
> **(a)** `step`, `conn`, `resp`, and the write progress `sent`. `req` and `key` are both used up before the task can pause at `upstream`, because `upstream` copies the key when it starts. (A partly received frame still has to be kept, in the connection's read buffer.) `served_count` is global, so it is not per-task state.
>
> **(b)** Only at the three awaits, if they actually pause, and after the handler finishes.
>
> **(c)** No, on a single loop thread. There is no `return` in the middle of the increment, so no other task can interleave with it. With several loop threads, it would need an atomic or per-thread counters.

### First-Principles Mechanism & Misconceptions

#### Why this design works, and what it costs

A thread that blocks keeps its whole stack while the OS switches to another thread. A suspended task instead keeps only a struct, and switching tasks is a `return` followed by a function call. This suits services where many requests spend most of their time waiting.

The cost is that the OS cannot see your tasks. It can still interrupt the *loop thread* to run some other thread, but when the loop thread resumes, it continues the same task. A ready task waits for the rest of the current run, plus the runs of any tasks ahead of it.

Saved state also takes memory. If 2,000 requests arrive per second and each stays 0.5 s, then $L = \lambda W = 1000$ tasks are in the system on average. If each holds a 64 KiB body, that is 62.5 MiB. `async` does not cap this number. You still need a capacity bound.

#### Misconception 1: "async/await eliminates blocking tail latency"

> [!question] Predict  
> Pings cost 0.1 ms and arrive evenly over time. An 80 ms `render` runs once every 400 ms on the same loop. Roughly what are the median and p99 ping latencies?

> [!check]- Answer & Why  
> **Median about 0.1 ms; p99 about 76 ms.**

**Refute.** The loop is stuck in `render` for $80/400 = 20\%$ of the time. A ping landing there waits somewhere between 0 and 80 ms. The share of all pings waiting longer than $x$ ms is:

$$
0.2 \times \frac{80 - x}{80}
$$

Setting this to $0.01$ gives $x = 76$. (This ignores the small extra wait behind other queued pings.) The median looks perfect while p99 is hundreds of times worse. A closed-loop load tester could hide much of this through coordinated omission, because it stops sending while it waits.

The same applies to blocking I/O. An ordinary blocking `read` or `sleep` inside an `async` function never returns to the loop while it waits. The `async` keyword does not rewrite the calls inside the function.

**Repair.** `await` helps only when the thing awaited can actually say "not ready" and give the thread back. Wrapping `render` in an `async` function and awaiting it adds no suspension point *inside* the 80 ms of computation.

#### Misconception 2: "await moves the following work to another thread"

> [!question] Predict  
> You log the thread ID just before and just after `await db_get(...)` on a single-threaded loop. Are they equal? Which thread runs `render`?

> [!check]- Answer & Why  
> **Equal, and the loop thread runs `render`.**

**Refute.** Look at the C translation: there is no `pthread_create` and no hand-off. The loop thread calls `handle_resume`, which calls `render` directly.

**Repair.** Read `await` as: "If the result is not ready, save my place and return. Run the rest when I am resumed."

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| Runtime with several loop threads | A task may resume on a different thread. Other tasks can run **in parallel at any moment**, so data races are possible again. |
| JavaScript | `await` always pauses, even for a ready value. Such a task resumes before new network events are handled, so this does not rescue a waiting ping. Other already-ready async code can still run in the gap. |
| An awaited helper that itself awaits | The helper is a smaller state machine. Its pause makes the whole chain of callers return. |

A safe habit follows from the word "may":

- **For correctness**, assume every `await` *does* pause.
- **For latency**, assume no `await` *will* pause until you know what it waits on.

### Contrasting Cases

#### Case A: mostly waiting (good fit)

```
async proxy(conn):
    req  = await read_frame(conn)
    resp = await call_backend(req)
    await write_all(conn, resp)
```

The CPU work between pauses is tiny, so thousands of these can share one thread.

#### Case B: long computation (poor fit as written)

```
async thumbnail(conn):
    img   = await read_frame(conn)
    small = await resize(img)     // async function, but only computes
    await write_all(conn, small)
```

There are three `await`s, but `resize` holds the thread for its whole computation.

#### Case C: a pause in the wrong place (correctness bug)

```
async book(conn):
    if seats_left > 0:
        await charge_card(conn)   // others can run here
        seats_left -= 1
```

With one seat left: task A checks and pauses, task B checks and pauses, then both resume and decrement. `seats_left` ends at **-1**.

This happens on a single thread. It is not a data race, so a race detector would not be expected to flag it. The check and the update are on opposite sides of a suspension point. The repair is to reserve before pausing:

```
async book(conn):
    if seats_left == 0: return sold_out
    seats_left -= 1                  // check and reserve with no pause between
    if not await charge_card(conn):
        seats_left += 1              // charge failed: give the seat back
```

A real version must also give the seat back if the charge ends in an error or is abandoned.

#### Non-example: one thread per connection

```c
void *worker(void *arg) {
    handle_blocking(arg);    /* ordinary read, render, write */
    return NULL;
}
```

This is **preemptive** scheduling: the OS can interrupt a thread at almost any instruction and run another.

| Question | Async tasks on one loop | One thread per connection |
| --- | --- | --- |
| Who decides when to switch? | The running task, by returning | The OS |
| Can a ping run during `render`? | No | Yes, when the OS schedules its thread |
| Where is progress saved? | Your task struct | The thread's stack and registers |
| Can shared data change between two ordinary lines? | Not from tasks on this loop | Yes, from other threads |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a local variable used after an `await` cannot stay an ordinary C local in the translation.

> [!check]- Answer & Why  
> Suspending is a `return`. That destroys the function's stack frame, and later calls may reuse the same stack memory. Resuming is a **new** call, so the value must be in storage that outlives both calls, such as the heap-allocated task struct.

> [!question] 2. Discrimination  
> In a runtime that pauses only when a result is not ready, which of these let a waiting ping run?  
> (a) awaiting a socket read with no data yet  
> (b) awaiting an async function that only loops over an array  
> (c) calling blocking `sleep(1)` inside an async function  
> (d) the handler finishing

> [!check]- Answer & Why  
> **(a) and (d).** Both give the thread back to the loop.
>
> (b) never encounters anything "not ready," so it runs straight through. (c) puts the whole thread to sleep. The thread is off-CPU, yet the loop still cannot run, because the call has not returned.

> [!question] 3. Novel transfer
>
> 
>
```
async get(key):
    if key not in cache:
        cache[key] = await fetch(key)
    return cache[key]
```
>
> 100 requests for the same missing key arrive before the first fetch replies. How many fetches happen? Sketch a repair.

> [!check]- Answer & Why  
> **100 fetches.** Every task checks the cache and then pauses before anyone has filled it.
>
> Repair: **before the first pause**, record that this key is being fetched, for example by storing the pending operation itself in a map. Later tasks find that entry and await the same operation instead of starting another. Remove the entry if the fetch fails, so that the failure is not cached forever.
>
> A mutex held across the `await` is not automatically a fix. A blocking `pthread_mutex_lock` in the second task would stop the loop thread, so the first task could never resume to unlock it.

> [!question] 4. Spiral link: trace a stalled event loop
>
> 
>
```
t=100.0 ms  resume task 7 at AT_DB
t=180.2 ms  task 7 returns PENDING at AT_WRITE
t=180.2 ms  resume task 9 (ping; client sent it at t=101.0)
t=180.3 ms  task 9 returns DONE
```
>
> What latency did task 9's client see (ignore network travel time)? What caused it? Would declaring `render` as `async` and awaiting it fix it?

> [!check]- Answer & Why  
> **79.3 ms** (180.3 − 101.0). This is **head-of-line blocking**: task 7 ran from `AT_DB` to its next `return` without giving up the thread, and task 9 was stuck behind it. Handlers still run to completion between suspension points.
>
> Declaring `render` as `async` would **not** fix it. The computation would still contain no place that returns to the loop. The trace points to the stretch between those two log lines; a CPU profile of that stretch would confirm whether `render` is what fills it.

### Retention Anchors

**Primitives**

- **Suspension point:** a place where a task *may* return to the loop and continue later.
- **Saved continuation state:** the resume step plus every value still needed.
- **Cooperative scheduling:** another task runs only when the current one gives the thread back.

**Causal edges**

- Result not ready → save state → return → loop runs other work.
- Long stretch with no return → ready tasks wait → high tail latency.
- Check, then pause, then act → the checked fact may be stale.
- More suspended tasks, or more state per task → more memory.

**Refuted**

- ✗ "`async` removes blocking." It helps with waits that give the thread back, not with computation or blocking calls.
- ✗ "`await` sends the rest to another thread." It saves your place; the runtime decides who resumes it, and on one loop that is the same thread.

**One-line test:** to find where others can run, translate to C and look for `return`.
