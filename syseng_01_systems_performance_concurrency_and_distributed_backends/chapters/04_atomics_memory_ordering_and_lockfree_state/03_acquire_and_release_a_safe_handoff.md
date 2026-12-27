## Acquire and Release: A Safe Handoff

### Advance Organizer

**Where you are:** Chapter 4, on sharing memory between threads without a mutex.

**Refresher (ch04.it02):** In a publication bug, one thread fills in data and then sets a flag, but another thread can see the flag set while the data is still old, because the compiler and CPU may reorder memory operations and nothing creates a happens-before relationship.

**Problem solved here:** You will learn the two annotations that create that relationship, so one thread can safely hand data to another. You will also learn to predict what breaks when either annotation is missing.

**Three terms you will need:**

- **Plain data** means an ordinary, non-atomic variable.
- **Program order** means the order in which one thread's statements appear in its code.
- **Memory order** is an extra argument to a C atomic operation that says how that operation may be reordered with the memory operations around it. The weakest choice, `memory_order_relaxed`, keeps the operation itself atomic but asks for no ordering of other data.

> [!question] Entry Prediction  
> A backend loads its configuration on one thread while another thread serves requests.
>
> 
>
```c
struct config { int timeout_ms; int max_conns; };
static struct config cfg;     // plain data, starts as all zeros
static atomic_int ready;      // starts at 0

// loader thread, runs once
cfg.timeout_ms = 500;
cfg.max_conns  = 64;
atomic_store_explicit(&ready, 1, memory_order_relaxed);

// worker thread
if (atomic_load_explicit(&ready, memory_order_relaxed) == 1)
    call_upstream(cfg.timeout_ms);
```
>
> The worker sees `ready == 1`. Which statement is right? Write down your reason before opening the answer.  
> (a) `timeout_ms` must be 500. (b) It is either 500 or 0, and nothing worse. (c) C guarantees nothing about it.

> [!check]- Answer & Why  
> **(c).** The flag is atomic, but `cfg` is not, and relaxed operations create no happens-before between the loader's writes and the worker's read. That makes the access to `cfg` a data race, which in C is **undefined behavior**: the standard places no requirements on what the program does.
>
> In practice you will often see 500, and sometimes may see the old 0. Answer (b) describes a likely symptom, but it is not a promise. Answer (a) assumes that source order is the order other threads observe.

### Concrete-to-Abstract Model

#### The failing case

```text
# Illustrative trace (not a captured log): ARM server, relaxed on both sides
[loader]  cfg.timeout_ms = 500
[loader]  cfg.max_conns  = 64
[loader]  ready = 1
[worker]  sees ready == 1
[worker]  reads cfg.timeout_ms -> 0
[worker]  request fails: "upstream timeout after 0 ms"
```

The loader's code is in the right order. The problem is that another processor core is not promised to *observe* that order.

#### A picture to hold: pack, seal, check, open

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![On the left, a fully packed crate is sealed and a receiver checks the seal before opening it. On the right, an unsealed crate is opened while still half-packed.](Attachments/ch04_it03_v1.jpg)
*Work finished before the seal reaches a receiver who checks that seal.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

**How the picture maps to code:**

| In the picture | In the program |
| --- | --- |
| Packed first | Plain writes to `cfg` |
| Seal: release store | Storing 1 into `ready` with release order |
| Check: acquire load | Loading `ready` with acquire order and finding 1 |
| No seal: relaxed | A handoff with no ordering promise |
| Half-packed contents | Stale values in `cfg` |

**Where the analogy breaks:**

- Nothing is physically inside the flag, and nothing gets copied. The "seal" is only an ordering promise between operations on the same atomic variable.
- You can see that a real crate is half-packed. A stale 0 looks like any other integer.
- A sealed crate cannot be changed, but code can still write to `cfg` after the store. The seal does not protect those later writes.

#### The three new ideas

| Term | What it is | What it promises |
| --- | --- | --- |
| **Release store** | An atomic write using `memory_order_release` | Memory operations *earlier* in this thread cannot be reordered to after it |
| **Acquire load** | An atomic read using `memory_order_acquire` | Memory operations *later* in this thread cannot be reordered to before it |
| **Synchronizes-with** | The link formed when an acquire load reads the value written by a release store on the **same** atomic variable | Everything before the store happens-before everything after the load |

Each barrier works in **one direction only**. A write placed after a release store may still be moved before it, and an operation placed before an acquire load may still be moved after it.

The corrected handoff changes two words:

```c
// loader
cfg.timeout_ms = 500;                                    // W
cfg.max_conns  = 64;                                     // W
atomic_store_explicit(&ready, 1, memory_order_release);  // S

// worker
if (atomic_load_explicit(&ready, memory_order_acquire) == 1)  // L
    call_upstream(cfg.timeout_ms);                            // R
else
    call_upstream(DEFAULT_TIMEOUT_MS);   // does not touch cfg
```

#### The chain, drawn

```mermaid
flowchart TB
  subgraph LOADER["Loader thread"]
    W["W: write cfg fields"] -->|"program order, held by release"| S["S: store ready = 1, release"]
  end
  subgraph WORKER["Worker thread"]
    L["L: load ready, gets 1, acquire"] -->|"program order, held by acquire"| R["R: read cfg fields"]
  end
  S -->|"synchronizes-with, because L read the value S wrote"| L
```

Follow the arrows from W to R. Every link is present, so **W happens-before R**, and the worker must see 500.

**Invariant:** *If an acquire load of atomic X reads the value written by a release store to X, then all writes the storing thread made before that store are visible to the loading thread after that load.*

The word "if" matters. A load that returns 0 did not read the released value, so it has formed no link.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: handing a log record to a disk thread

A network thread receives one record. A disk thread appends it to a log file. This is a one-time handoff, and `n` is at most 4096.

```c
static char       rec[4096];   // plain data
static size_t     rec_len;     // plain data
static atomic_int rec_ready;   // signal, starts at 0

// network thread
memcpy(rec, src, n);                                         // 1
rec_len = n;                                                 // 2
atomic_store_explicit(&rec_ready, 1, memory_order_release);  // 3

// disk thread
if (atomic_load_explicit(&rec_ready, memory_order_acquire) == 1)  // 4
    write_all(log_fd, rec, rec_len);   // 5: loops over partial writes
```

| Step | Decision | Why |
| --- | --- | --- |
| A. List what is handed over | `rec` and `rec_len` | Both are written by one thread and read by the other |
| B. Pick one signal | `rec_ready` | Both sides need the same atomic variable to pair on |
| C. Writer side | Release store, **after** lines 1 and 2 | It keeps both data writes from moving past the signal |
| D. Reader side | Acquire load, **before** line 5 | It keeps the data reads from moving ahead of the check |
| E. Gate the read | Use the data only when the load returns 1 | Only that result creates the link |
| F. State the chain | 1, 2 → 3 → 4 → 5 | If you cannot draw the chain, the handoff is unproven |

If the disk thread saw a stale `rec_len`, it could append the wrong number of bytes and damage the log.

#### Weaken one side at a time

| Writer | Reader | Link formed? | What can go wrong |
| --- | --- | --- | --- |
| release | acquire | Yes, when the load returns 1 | The data is visible |
| **relaxed** | acquire | No | The signal may become visible before the data writes |
| release | **relaxed** | No | The data may be read before the signal is checked |
| relaxed | relaxed | No | Either failure |

The third row often surprises people. An `if` in the source does not by itself make the CPU wait before loading the data. ARM processors may read ahead on a guess, then keep that early value if the guess about the branch turns out right.

An acquire load has nothing to pair with if the store is relaxed, and the reverse is equally true. **You need both halves.**

#### Faded practice

> [!question] Complete and repair this handoff  
> A health-check thread publishes a result for a status endpoint. Fill in both blanks, then find the remaining bug.
>
> 
>
```c
// health-check thread, runs once
status_code = 200;
snprintf(status_msg, sizeof status_msg, "db ok");
atomic_store_explicit(&checked, 1, memory_order_______);
probe_ms = elapsed_ms;

// status-endpoint thread
if (atomic_load_explicit(&checked, memory_order_______) == 1)
    reply(status_code, status_msg, probe_ms);
```

> [!check]- Answer & Why  
> The store takes `release` and the load takes `acquire`.
>
> The remaining bug is that `probe_ms` is written **after** the release store. The release covers only what came before it, so reading `probe_ms` races with that write even though both annotations are correct. Move `probe_ms = elapsed_ms;` above the store.

#### Misconception repair: "The flag is atomic, so the data behind it is protected"

**What relaxed does give you:** the flag is read and written indivisibly, so no thread sees a half-written flag value.

**What it does not give you:** any ordering between the flag and `cfg`, `rec`, or any other variable.

**Why the belief survives testing:** x86-64 processors (typical laptops and many servers) already keep the two hardware orderings this handoff needs: a thread's writes stay in order, and so do its reads. A relaxed version may therefore pass thousands of runs there. The compiler is still allowed to reorder, and ARM hardware is too. Passing tests do not show that the happens-before link exists.

**How to get evidence:** build a stress test with your race detector, for example:

```bash
gcc -std=c11 -O2 -g -fsanitize=thread -pthread handoff.c
```

ThreadSanitizer checks for the missing happens-before link, so it can report the race even when the values printed are correct. It can only do so if the run actually reaches both the write and the read.

**Connection to mutexes:** `pthread_mutex_unlock` acts as a release, and a later `pthread_mutex_lock` of the same mutex acts as an acquire. That is why data written inside one critical section is visible in the next. Here you get the same visibility for a one-way handoff, but **not** mutual exclusion.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the guarantee  
> In the corrected config handoff, the worker's acquire load returns 1. Explain link by link why it must read `timeout_ms == 500`. Then say what is guaranteed about `cfg` if the load returns 0.

> [!check]- Answer & Why
>
> 1. The release store keeps the loader's earlier write of 500 ahead of it.
> 2. The acquire load read the value that store wrote, so the store synchronizes-with the load.
> 3. The acquire load keeps the worker's later read of `cfg` behind it.
>
> Chaining these gives write happens-before read.
>
> If the load returns 0, no link has formed and nothing is guaranteed about `cfg`. Reading it then could race with the loader, so the worker must use the default.

> [!question] 2. Review three pull requests  
> For each, decide whether it is safe. If not, give the smallest fix.
>
> - **A.** The main thread sets `stop = 1` (relaxed). Workers load `stop` (relaxed) and, when it is 1, return. They read nothing else that the main thread wrote for the shutdown.
> - **B.** As in A, but the main thread first writes a plain string `stop_reason`, and each worker logs it before returning.
> - **C.** Thread 1 fills a key table, then release-stores `keys_loaded = 1`. Thread 2 acquire-loads `server_up`, set by an unrelated thread that never looks at `keys_loaded`, and then reads the key table.

> [!check]- Answer & Why
>
> - **A is safe.** The flag is the whole message. No other data depends on its ordering, so relaxed atomicity is enough.
> - **B is unsafe.** The flag now guards `stop_reason`. Make the main thread's store a release **and** the workers' load an acquire. Changing only one side forms no link.
> - **C is unsafe.** The two sides use different atomic variables, and nothing else connects them. Thread 2 must acquire-load `keys_loaded` and read the table only when it returns 1.
>
> The review question is always: *what other data does this signal guard, and can I trace a chain from its write to its read?*

### Retention Anchors

**Core primitives**

- **Release store:** "Everything I did before this stays before it."
- **Acquire load:** "Everything I do after this stays after it."
- **Synchronizes-with:** the acquire load reads what the release store wrote, on the same variable.

**Causal chain**

data writes → release store → *(synchronizes-with)* → acquire load → data reads

**Boundary conditions**

- Both halves are required. Weakening either one to relaxed removes the link.
- A load that does not see the released value guarantees nothing about the data.
- Writes made after the release store are not covered.
- Relaxed is enough when the atomic value itself is the only thing being communicated.
- This handoff is one-way and one-time. Overwriting the data while the other thread may still read it is a new race.

**Next:** you will use this pairing to build a single-producer single-consumer ring buffer, where data is handed over repeatedly.
