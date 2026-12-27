## Publication Bugs: Writes Seen Out of Order

### Advance Organizer

A backend often has one thread **build** something (a config, a session record, a connection pool) and other threads **use** it. Making that data findable by other threads is called **publishing** it. This unit is about a publisher announcing "it's ready" and a reader receiving the announcement before the data.

Two refreshers:

- **Lost updates (ch00.it05):** `count++` is a read, a modify and a write, so two threads can interleave those steps and lose an increment.
- **Hot counters (ch04.it01):** an atomic fetch-add makes that update one indivisible step, and striping spreads the updates to reduce cache-line traffic.

| Property | Question it answers | Where you are |
| --- | --- | --- |
| **Indivisibility** | Can another thread cut into the middle of this operation? | ch00.it05, ch04.it01 |
| **Ordering** | When another thread sees this write, must it also see my earlier writes? | **This unit** |

> [!question] Entry Prediction  
> All three variables start at 0. The two functions run on different threads at the same time.
>
> 
>
```c
int port, timeout_ms, ready;

void loader(void) {
    port = 8080;
    timeout_ms = 250;
    ready = 1;
}

void worker(void) {
    if (ready)
        printf("%d %d\n", port, timeout_ms);
}
```
>
> Write down every output you think is possible.

> [!check]- Answer & Why  
> You may see `8080 250`, or nothing (the worker checked too early). You are **not** protected from `0 0`, `8080 0` or `0 250`.
>
> Source code order tells you what the loader does from its own point of view. Nothing here forces the worker to observe the three writes in that order. In C, this program has no guaranteed behavior at all, for reasons you will be able to state by the end of the unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an impossible-looking log

A service reloads its upstream settings while worker threads handle requests. This trace is constructed for teaching:

```text
[loader  ] parsed config: port=8080 timeout_ms=250
[loader  ] ready=1
[worker-3] saw ready=1, using port=0 timeout_ms=0
[worker-3] upstream connect failed
```

Try to explain it the way you explained lost updates, by interleaving the two threads' steps. Label the steps:

- Loader: **W1** write `port`, **W2** write `timeout_ms`, **W3** write `ready`
- Worker: **R1** read `ready`, **R2** read `port`, **R3** read `timeout_ms`

If R1 returned 1, then W3 came before R1. W1 and W2 come before W3, and R2 and R3 come after R1. So both fields were written before they were read.

**No interleaving of the source lines produces this log.** Something else is going on: the order in which writes become visible to the worker differs from the order in the source.

#### Representational: what the worker's core can see

A **core** is one of the processor's independent execution units. Suppose the loader's writes reach the worker's core with the flag first:

| Moment | What just became visible | `port` | `timeout_ms` | `ready` |
| --- | --- | --- | --- | --- |
| 0 | nothing yet | 0 | 0 | 0 |
| 1 | the flag | 0 | 0 | **1** |
| 2 | the port | 8080 | 0 | **1** |
| 3 | the timeout | 8080 | 250 | **1** |

A worker that reads at moment 1 or 2 believes the flag and gets unfinished data.

```mermaid
sequenceDiagram
    participant L as Loader on core 0
    participant M as Memory as seen by core 1
    participant W as Worker on core 1
    Note over L: Source order is port, timeout_ms, ready
    L->>M: ready = 1 becomes visible first
    W->>M: read ready
    M-->>W: 1
    W->>M: read port and timeout_ms
    M-->>W: 0 and 0 (old values)
    L->>M: port and timeout_ms become visible late
```

This is **unsafe publication**: data is announced to another thread without anything that guarantees the reader sees the data along with the announcement.

#### Abstract: the happens-before rule

We need a way to say which orders are guaranteed. **Happens-before** is that relation. Write $A \rightarrow B$ for "A happens-before B", meaning B is guaranteed to see the effects of A. You build it from three things:

1. **Program order:** within one thread, an earlier statement happens-before a later one.
2. **Ordering links between threads:** created only by specific operations. From pthreads you already know:

| Earlier event | links to | Later event |
| --- | --- | --- |
| `pthread_mutex_unlock(&m)` | → | a later `pthread_mutex_lock(&m)` on the **same** mutex |
| `pthread_create` | → | the start of the new thread |
| the end of a thread | → | the return of `pthread_join` on it |

3. **Chaining:** if $A \rightarrow B$ and $B \rightarrow C$, then $A \rightarrow C$.

> **Invariant:** a reader may safely use data only if there is an unbroken happens-before path from the writes of that data to the reads of it.

If two threads access the same ordinary (non-atomic) variable, at least one access is a write, and neither happens-before the other, that is a **data race**. C calls the result **undefined behavior**: the language promises nothing about what the program does.

---

### First-Principles Mechanism & Misconceptions

#### Why writes get reordered

**Compiler and CPU reordering** means that the compiler or the processor performs memory operations in an order different from your source, while keeping the results the same *for that one thread*.

- The **compiler** translates C into machine instructions. To make them faster, it may move independent writes around, or keep a value in a register (a tiny storage slot inside the core) instead of reading memory again. It assumes your program has no data races.
- The **CPU** hides slow memory using tricks such as a **store buffer**, a per-core waiting line where writes sit before other cores can see them.

| Source of reordering | Can the worker see the flag before the data? |
| --- | --- |
| Compiler, on any CPU | Permitted: it may move the flag write earlier, or the data reads earlier |
| x86-64 processor | Not from the hardware for this pattern: it keeps write-to-write and read-to-read order. It *can* let a later read finish before an earlier write is visible to others |
| ARM64 processor | Yes: it may reorder both the writer's writes and the reader's reads |

#### Worked example: find the missing link

Use this procedure on the config bug.

**Step 1. Separate the data from the announcement.** The data is `port` and `timeout_ms`. The announcement is `ready`. *Why:* the bug is a relationship between these two groups.

**Step 2. Draw program-order arrows inside each thread.** W1 → W2 → W3 and R1 → R2 → R3. *Why:* these are free.

**Step 3. Draw cross-thread links, only for operations in the table.** There is no lock, create or join between W3 and R1. *Why:* reading a value another thread wrote into a plain variable creates no link.

**Step 4. Look for a path from each data write to each data read.** There is none from W1 to R2, or from W2 to R3.

```mermaid
flowchart LR
    subgraph Loader
        W1["W1 write port"] --> W2["W2 write timeout_ms"] --> W3["W3 write ready"]
    end
    subgraph Worker
        R1["R1 read ready"] --> R2["R2 read port"] --> R3["R3 read timeout_ms"]
    end
    W3 -. "MISSING LINK" .-> R1
```

**Step 5. State the diagnosis.** "Nothing links the loader's publication of `ready` to the worker's read of it, so the field writes do not happen-before the field reads."

**Step 6. Repair by adding a link.** Use one mutex on both sides, and keep the slow network call outside the lock:

```c
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

void loader(void) {
    pthread_mutex_lock(&m);
    port = 8080;
    timeout_ms = 250;
    ready = 1;
    pthread_mutex_unlock(&m);
}

void worker(void) {
    pthread_mutex_lock(&m);
    int ok = ready, p = port, t = timeout_ms;   /* private copy */
    pthread_mutex_unlock(&m);
    if (ok)
        connect_upstream(p, t);                 /* slow work, unlocked */
}
```

*Why it works:* if the worker reads `ok == 1`, it locked after the loader unlocked. The path is: field writes → unlock → lock → field reads. If the worker locked first, it reads `ready == 0` and skips, which is also correct.

#### Faded example 1: build outside the lock

You want the critical section to be as small as possible:

```c
/* loader */                      /* worker */
port = 8080;                      pthread_mutex_lock(&m);
timeout_ms = 250;                 int ok = ready;
pthread_mutex_lock(&m);           pthread_mutex_unlock(&m);
ready = 1;                        if (ok)
pthread_mutex_unlock(&m);             connect_upstream(port, timeout_ms);
```

> [!question] Complete the path  
> The fields are written and read outside the lock, and are never changed again. Is this safe? Write the happens-before chain, or name the missing link.

> [!check]- Answer & Why  
> **Safe.** When `ok == 1`, the chain is: write fields → (program order) → loader's unlock → (link) → worker's lock → (program order) → read fields.
>
> A link carries **everything the publisher did before the unlock**, including work done before it took the lock. This is why prepare-then-publish works: prepare privately, then publish through a link. It stops being safe if the loader later modifies the fields in place while workers may be reading them.

#### Faded example 2: lock only the writer

Keep the loader from Step 6, but the worker now does `if (ready) connect_upstream(port, timeout_ms);` with no lock, "because reading doesn't change anything."

> [!question] Name the gap  
> Which part of the chain is now absent?

> [!check]- Answer & Why  
> The **receiving end**. An unlock links only to a later lock of the same mutex. A worker that never locks receives nothing, so there is no path from the field writes to the field reads. A link always has two ends, one in each thread.

#### Misconception 1: "Other threads see my writes in source-code order"

> [!question] Predict  
> A shutdown loop reads a plain `int stop`, initially 0: `while (!stop) { }`. Another thread sets `stop = 1`. Must the loop exit?

> [!check]- Answer & Why  
> **No.** **Refute:** nothing in the loop changes `stop` and there is no link to another thread, so the compiler may read it once and reuse that value, producing the equivalent of:
>
> 
>
```c
if (!stop) { for (;;) { } }
```
>
> **Repair:** think of source order as a promise to *your own thread* only. For another thread, order and visibility exist where you can draw a happens-before path. Here, check `stop` under a mutex that the setter also uses.

#### Misconception 2: "It passed on my x86 laptop, so the ordering is correct"

> [!question] Predict  
> The broken config code runs a million times on an x86 laptop with no bad output. What has been established?

> [!check]- Answer & Why  
> Only that those runs, with that compiler output and that hardware, did not expose it.
>
> **Refute:** x86 hardware keeps these writes in order, which can hide the missing link. A different compiler version, optimization level or surrounding code may reorder them. An ARM64 server adds hardware reordering.
>
> **Repair:** verify the *path*, not only the output. A race detector checks for missing happens-before links, so it can report the bug even on a run that printed correct values.

Save the unlocked `loader` and `worker` as two pthread start functions, start both from `main`, join both, and build with:

```bash
gcc -O1 -g -fsanitize=thread -pthread pub.c -o pub && ./pub
```

Expect ThreadSanitizer to report a `data race` on the shared variables. A clean report covers only the code paths that actually ran, so stress those paths.

#### Boundary conditions

- **Earlier by the clock is not happens-before.** `sleep(1)` in the reader makes stale data less likely but creates no link.
- **`volatile` is not a link.** It makes the compiler perform that particular access, but does not order your ordinary data between threads.
- **Atomic does not automatically mean ordered.** C lets you request an atomic operation with no ordering, using `memory_order_relaxed`. (C's default atomic operations, with no order argument, do carry ordering guarantees. The next unit explains how to rely on them.)

---

### Contrasting Cases

**Case A: atomic flag, still broken**

```c
/* loader */
port = 8080;
atomic_store_explicit(&ready, 1, memory_order_relaxed);

/* worker */
if (atomic_load_explicit(&ready, memory_order_relaxed))
    use(port);
```

The race on `ready` is gone, but no link was created, so `port` still races.

**Case B: publishing a pointer, broken**

```c
/* builder */                      /* reader */
struct session *s = malloc(sizeof *s);   if (current != NULL)
s->user_id = 42;                             handle(current->user_id);
current = s;
```

There is no variable named `ready`, but `current` plays that role. The reader can find the pointer and still not be guaranteed to see the initialized `user_id`. (Allocation-failure checks are omitted here.)

**Non-example 1: initialize, then create the threads**

```c
port = 8080;                              /* plain write */
pthread_create(&t, NULL, worker, NULL);   /* link */
```

No flag, lock or atomic is needed, provided nobody writes `port` afterwards. The create call links everything before it to the new thread.

**Non-example 2: a relaxed statistics counter**

Workers do a relaxed fetch-add on `requests_served`, and a monitor prints the number. Nothing else is read on the strength of that number, so there is **no publication**. A slightly old count is acceptable for a dashboard.

| Case | Is other data trusted because of this value? | Link present? | Verdict |
| --- | --- | --- | --- |
| A: relaxed flag | Yes | No | Broken |
| B: plain pointer | Yes | No | Broken |
| Create after init | Yes | Yes | Safe |
| Statistics counter | No | Not needed | Safe |

The deciding question: **what will the reader assume is true after seeing this value?**

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A worker sees `ready == 1` and `port == 0`. Name the two layers that can cause this, and the condition that rules it out.

> [!check]- Answer & Why  
> The **compiler** (reordering writes or reads of ordinary variables) and the **CPU** (making them take effect out of order, depending on the architecture). It is ruled out when the write of `port` happens-before the read of `port`, through program order plus a cross-thread link. Fixing only the hardware side would still leave the compiler free to reorder.

> [!question] 2. Discrimination  
> Safe or unsafe? Give the link or say it is missing.
>
> - **A.** A thread writes `result`. `main` calls `pthread_join` on it, then reads `result`.
> - **B.** A loader fills a table, then sets `volatile int ready = 1`. A reader checks `ready`, then reads the table.
> - **C.** A loader fills a table. A reader calls `sleep(1)`, then reads it.

> [!check]- Answer & Why
>
> - **A is safe.** The thread's end links to the return of `pthread_join`.
> - **B is unsafe.** `volatile` creates no cross-thread link.
> - **C is unsafe.** Elapsed time creates no link, however long the sleep.

> [!question] 3. Novel transfer  
> A service builds its connection pool on first use. Profiling showed lock waits, so someone added "check 1". Find the bug, state the missing link, and repair it using only tools from this unit or earlier.
>
> 
>
```c
struct pool *g_pool;                         /* NULL until built */

struct pool *get_pool(void) {
    if (g_pool == NULL) {                    /* check 1: no lock */
        pthread_mutex_lock(&m);
        if (g_pool == NULL) {                /* check 2: locked */
            struct pool *p = malloc(sizeof *p);
            init_pool(p);                    /* fills the fields */
            g_pool = p;
        }
        pthread_mutex_unlock(&m);
    }
    return g_pool;
}
```

> [!check]- Answer & Why  
> A thread that finds `g_pool != NULL` at check 1 **never locks**. No link connects the builder's `init_pool` writes to that thread's reads of the pool's fields, and `g_pool` itself is raced on. This is unsafe publication of a pointer.
>
> One repair is to always lock:
>
> 
>
```c
pthread_mutex_lock(&m);
if (g_pool == NULL) { /* build and assign as before */ }
struct pool *p = g_pool;
pthread_mutex_unlock(&m);
return p;
```
>
> To avoid locking on every request, either build the pool **before** creating the workers, or have each worker call `get_pool` once at startup and keep the pointer in a local variable. Both keep a link and remove the lock from the hot path. (Handle a failed `malloc` in real code.)

> [!question] 4. Spiral link: two bugs, two missing properties
>
> - **Bug X:** workers run `total++` on a plain `long`.
> - **Bug Y:** worker `i` writes `result[i]`, then does a relaxed atomic fetch-add on `done`. A reporter loops on a relaxed load until `done == N`, then sums `result`.
>
> What is missing in each? Why does the fix for X not fix Y?

> [!check]- Answer & Why  
> **X lacks indivisibility** (and is also a data race): two increments can interleave and one is lost. An atomic fetch-add or per-thread stripes fix the count, as in ch00.it05 and ch04.it01.
>
> **Y lacks ordering.** `done` counts correctly, but reaching `N` creates no link from the `result[i]` writes to the reporter's reads. Making the increment indivisible says nothing about neighboring data.
>
> Repair Y by joining all the workers before summing, or by updating and checking `done` under one mutex.

---

### Retention Anchors

**Primitives**

- **Unsafe publication:** announcing data without guaranteeing the reader sees it.
- **Reordering:** compiler or CPU changes the order of memory effects while one thread's own results stay the same.
- **Happens-before:** program order, plus cross-thread links, chained together.

**Causal edges**

- No link → no guaranteed order → the flag can be seen before the data.
- Unlock → later lock of the same mutex → everything before the unlock is visible after the lock.
- Thread create and join → links you can use without any lock.

**Refuted**

- "Other threads see source order." Source order is guaranteed only to the writing thread itself.
- "It works on x86, so it's correct." Test runs can hide a missing link.
- "Atomic, `volatile` or `sleep` settles it." Ask which link exists. `volatile`, `sleep` and relaxed atomics supply none.

**Your one-line diagnostic:** *Which data does the reader trust because of this signal, and what path gets the writes there first?*

**Next:** *Acquire and Release* builds a safe handoff from atomics, supplying the missing link without a mutex.
