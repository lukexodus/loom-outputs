## Four Broken Backends: A Trace Autopsy

### Advance Organizer

A backend can fail by being **slow**, by **dying**, by **losing a write**, or by **corrupting data**. In all four, the first thing you see is usually not the thing you need to fix.

This unit opens Chapter 1. You will read evidence and say what you suspect *before* changing any code. In the next unit you will write a load harness that makes one of these stalls happen on demand.

| Patient | What someone complains about |
| --- | --- |
| 1. Stock service | "Reading stock levels sometimes takes most of a second." |
| 2. Ingest service | "It crashes after running for a while." |
| 3. Booking service | "I was told my seat was booked. It isn't." |
| 4. Key-value store | "After the power cut, it won't start." |

Three ideas are new:

- **Symptom and root cause.** The *symptom* is what you observe. The *root cause* is the flaw that, if removed, stops the whole chain of events.
- **Failure signature.** The combination of clues that a particular kind of failure leaves behind.
- **Layer hypothesis.** A testable guess about which part of the system is at fault and how.

**Refresher:** latency is the time one request takes, throughput is requests finished per second, and you find a percentile by sorting the samples. A thread is Running (on a core), Runnable (waiting for a core) or Blocked (waiting for something else).

All traces assume Linux, C and pthreads. They are hand-built and trimmed for teaching.

> [!question] Entry Prediction  
> A read-only function, `get_stock`, logs `lock wait 705 ms` at `stock.c:41`. A CPU flame graph shows `format_json` taking 60% of the width. Three teammates propose:
>
> - (a) make `format_json` faster
> - (b) raise the worker threads from 8 to 64
> - (c) rewrite `get_stock` around line 41
>
> Which one fixes the 705 ms wait? Write your choice and one reason before reading on.

> [!check]- Answer & Why  
> **None of them.** (a) speeds up work that runs on a core, but this request is *waiting*. (b) adds more threads to the line for the same lock. (c) edits the code that is waiting, not the code making it wait. Autopsy 1 shows where the cause is.

### Intuition to Formalism (Concreteness Fading)

#### Autopsy 1: The convoy stall (fully worked)

A **convoy** is a line of threads stuck behind one lock, all moving at the pace of whoever holds it. The service has 8 worker threads on 8 cores.

```c
int get_stock(int item) {
    pthread_mutex_lock(&g_lock);      // stock.c:41  <- warning logged here
    int n = table[item];
    pthread_mutex_unlock(&g_lock);
    return n;
}

void reserve(int item) {
    pthread_mutex_lock(&g_lock);
    table[item]--;
    audit_append(item);               // stock.c:88  write() then fsync()
    pthread_mutex_unlock(&g_lock);
}
```

`fsync` is a system call that waits until a file's data has reached stable storage, such as the disk.

**Evidence A: latency and CPU time**

```text
get_stock latency:  p50 = 1 ms    p99 = 702 ms
CPU used in a 10 s window:  0.4 CPU-seconds   (8 cores offer 80)
```

A *CPU-second* is one core busy for one second.

**Evidence B: thread states during a stall** (`ps -L` lists each thread)

```text
  TID STAT WCHAN (where it sleeps)
 4102 Dl   jbd2_log_wait_commit      <- waiting on the filesystem and disk
 4103 Sl   futex_wait_queue          <- waiting for a lock
  ...      (4104 to 4108: same as 4103)
 4109 Sl   futex_wait_queue
```

`S` and `D` both mean Blocked (`D` is typically a disk wait). A *futex* is the Linux mechanism that puts a thread to sleep until a lock may be free.

**Evidence C: system calls and their durations** (`strace`, a tool that prints a process's system calls; `<...>` is time spent inside each)

```text
[4102] 14:03:07.000  fsync(7) = 0                <0.101>
[4103] 14:03:07.101  fsync(7) = 0                <0.101>
[4104] 14:03:07.202  fsync(7) = 0                <0.101>
          ... the pattern continues, never overlapping ...
[4109] 14:03:07.707  <... futex resumed>) = 0    <0.705>
```

`strace` slows the program it watches, so capture only briefly.

**Evidence D: where two threads are** (a *backtrace* from the `gdb` debugger lists the function calls that led to the current line)

```text
Thread 4102:  fsync  <- audit_append  <- reserve    (stock.c:88)
Thread 4109:  futex  <- mutex_lock    <- get_stock  (stock.c:41)
```

**Working the case**

1. **State the symptom only.** "`get_stock` p99 is 702 ms." No guesses yet, so that a guess cannot pose as a fact.
2. **Running or waiting?** The process used 0.4 of 80 available CPU-seconds, and the threads are Blocked. The time is off-CPU, so a CPU flame graph cannot explain it.
3. **Waiting for what?** Seven threads sleep on a futex: a lock.
4. **Who holds it, and what are they doing?** Thread 4102 is inside `fsync`, called from `reserve`, with the lock held.
5. **Do the numbers add up?** A reader at the back waits behind 7 reservations:

$$
7 \times 101\ \text{ms} = 707\ \text{ms}
$$

This matches the observed wait of about 705 ms.

6. **State the layer hypothesis.** "**Locking layer:** `reserve` holds `g_lock` across `fsync`, so every other thread waits for the disk. I expect lock waits close to a whole number of `fsync` times. If `fsync` took only 1 ms during the stall, I am wrong."

The disk having a slow day is the **trigger**, meaning the condition that exposed the flaw today. The **root cause** is holding a lock across a slow operation.

#### Autopsy 2: The queue that ate the memory (fully worked)

One thread reads messages from a TCP socket. Four workers take them from a queue and save them to disk. The process has a memory cap of about 1 GB (set with `ulimit -v`).

```c
while ((m = read_message(sock)) != NULL)
    queue_push(&q, m);        // no size limit, never waits
```

**Evidence A: the crash**

```text
SIGSEGV (invalid memory access)
#0 parse_header () at parser.c:88     h->len = len;   // h is NULL
#1 read_message () at ingest.c:31
```

**Evidence B: counters** (each queued message holds 4,096 bytes)

| Time (s) | Pushed per s | Popped per s | Queue length | Process memory (approx.) |
| --- | --- | --- | --- | --- |
| 0 | 5,000 | 5,000 | 0 | 100 MB |
| 10 | 5,000 | falls to 2,000 | 0 | 100 MB |
| 20 | 5,000 | 2,000 | 30,000 | 223 MB |
| 50 | 5,000 | 2,000 | 120,000 | 592 MB |
| 80 | 5,000 | 2,000 | 210,000 | 960 MB |

**Working the case**

1. **Symptom:** a crash in `parse_header`, where `malloc` returned `NULL` and nobody checked.
2. **Ask what ran out.** `parse_header` asked for a few bytes. It was simply the next to ask after the memory was gone.
3. **Find what grew.** From second 10 to 20 the queue gained $30{,}000 \times 4{,}096\ \text{bytes} \approx 123\ \text{MB}$. Memory rose from 100 to 223 MB. The queue accounts for all of it.
4. **Layer hypothesis:** "**Memory layer:** the queue has no limit, so when workers slow down, the backlog is stored in memory until none is left. If memory climbed while queue length stayed flat, I would be wrong."

The slow disk is again the trigger. The root cause is that nothing ever makes the reader wait.

A `NULL` check is still worth adding, but it only changes *how* the process fails. A 2 GB cap only moves the crash from about second 83 to about second 165.

Latency suffers long before the crash: at second 80, a new message has 210,000 ahead of it and waits $210{,}000 / 2{,}000 = 105$ seconds.

#### Representation: the two cases side by side

|  | Convoy | Unbounded queue |
| --- | --- | --- |
| Symptom seen at | `get_stock` | `parse_header` |
| Failure signature | high p99, little CPU, many lock waiters, one slow holder | queue length and memory climb together |
| Shared thing | a lock | a queue, and the memory behind it |
| Flawed code | `reserve` | the reader loop |
| Confirming evidence | holder's backtrace and wait arithmetic | growth arithmetic |

```mermaid
flowchart LR
    T["Trigger: today's condition"] --> F
    F["Flawed code: breaks a rule"] --> S["Shared thing: lock or queue"]
    S --> V["Other code: shows the symptom"]
    V -.->|"investigate backwards"| S
    S -.->|"investigate backwards"| F
```

#### Abstract: the rule

> **A symptom shows up in whatever code next depends on a broken promise. The root cause is in the code or design that broke it.**

Here the promises were "this lock is held briefly" and "this queue stays small."

A **layer hypothesis** turns that rule into something you can check. It has four parts:

1. **Layer:** CPU, memory, I/O (disk or network), locking, or replication (copying data between machines).
2. **Mechanism:** what causes what.
3. **Expected evidence:** what you should see if it is true.
4. **Ruling-out observation:** what would show you are wrong.

"It's probably a disk problem" has only part 1. It cannot yet be checked.

### First-Principles Mechanism & Misconceptions

#### Why symptoms drift away from causes

- **Sharing.** One thread's delay becomes another's, because both need the same lock.
- **Buffering.** A queue absorbs a mismatch quietly. The failure appears later, when room runs out.
- **Delayed testing.** A false "your data is safe" causes no visible harm until a network cut or power loss tests it. Autopsies 3 and 4 show this.

#### Misconception 1: "The line where the symptom appears is where the cause lives"

**Predict:** if this were true, improving `get_stock` near line 41 would remove the wait.

**Refute:** `get_stock` holds the lock for one array read. Even if that read took zero time, it would still queue behind 7 calls to `fsync`.

**Repair:** treat the symptom line as your *starting point*. Ask what it was waiting for or running out of, then who controls that thing.

A related trap is "add more threads." With 64 threads there is still one lock holder, so reservations still finish at most about $1 / 0.101 \approx 9.9$ per second. A line of 63 ahead of you would mean a wait of about 6.4 s. (The default mutex does not promise first-come, first-served order, so individual waits can vary widely.)

#### Misconception 2: "Every slow service has a CPU problem"

**Predict:** the flame graph shows `format_json` at 60%, so optimizing it should cut latency noticeably.

**Refute:** frame width is a *share of samples*. The samples cover only 0.4 CPU-seconds, so 60% is 0.24 CPU-seconds spread over every request in a 10-second window. It cannot explain one request waiting 705 ms.

**Repair:** first ask whether the slow request spent its time running or waiting. Read a CPU flame graph for latency only when running accounts for a meaningful part of it.

#### Where the rule stops

- Symptom and cause **can** sit on the same line. A loop that burns CPU is slow exactly where the flame graph says.
- A signature **suggests** a cause; it does not prove one. Many threads on a futex may also be idle workers waiting for work. Check that requests are pending and that someone holds what they need.
- A trigger can be worth fixing too. A faster disk helps Autopsy 1, but the flaw remains for the next slow day.

### Contrasting Cases

Now the support fades. You supply the reasoning.

#### Autopsy 3: The vanishing booking (partly worked)

Three copies (*replicas*) of a booking service, A, B and C, keep the same log of changes. One is the **leader**, which accepts writes. Each election raises a **term** number. A **heartbeat** is the leader's regular "I am in charge" message.

```mermaid
sequenceDiagram
    participant X as Alice
    participant A as Node A
    participant B as Node B
    participant C as Node C
    participant Y as Bob
    Note over A,C: A is leader in term 1
    Note over A,B: Network cut, A is alone, B and C are together
    B->>C: Vote for me, term 2
    C-->>B: Yes
    X->>A: Claim seat 12A
    A-->>X: OK
    Y->>B: Claim seat 12A
    B->>C: Store entry 7, Bob
    C-->>B: Stored
    B-->>Y: OK
    Note over A,B: Network heals
    B->>A: Heartbeat, term 2
    A->>A: log_repair.c line 41 discards entry 7, Alice
```

**Given:** the symptom is that Alice received OK, but her booking no longer exists. The signature is two leaders in different terms both saying OK, followed by a discarded entry.

> [!question] Faded step 1  
> A teammate says, "`log_repair.c:41` deleted Alice's data. Remove the discard." Is that the root cause? Write your own layer hypothesis, including the mechanism.

> [!check]- Answer & Why  
> **No.** The discard is where the loss becomes visible. Keeping Alice's entry would leave the replicas disagreeing about who owns seat 12A.
>
> **Replication layer:** A replies OK before a majority (2 of 3, counting itself) has stored the entry. A is cut off and can never reach that majority, so it should never have said OK.
>
> The network cut is the trigger. Replying too early is the root cause. Majorities overlap, so an entry stored on a majority would be known to at least one of B's voters. A sound election rule uses this to refuse leadership to a node missing that entry.

> [!question] Faded step 2  
> What evidence would confirm your hypothesis, and what would rule it out?

> [!check]- Answer & Why  
> **Confirm:** A's records or code show OK sent for entry 7 with no "stored" reply from B or C.
>
> **Rule out:** A received "stored" from at least one follower *before* sending OK. Then A had a majority, and you would look elsewhere, such as at an election that chose a leader missing the entry.
>
> Blocking early OKs protects writes. A cut-off old leader could still answer *reads* with outdated data, which is a separate problem.

#### Autopsy 4: The log that won't load (you do the work)

A *log* here is a file to which the store appends one record per change. It reloads the file at startup. A *checksum* is a number computed from a record's bytes and saved with it to detect damage.

```text
Before the power cut (strace, trimmed):
  openat(..., "store.log", O_WRONLY|O_APPEND) = 3
  write(3, <record 501>, 64)   = 64
  sendto(5, "OK", 2, ...)      = 2
  write(3, <record 502>, 64)   = 64
  sendto(6, "OK", 2, ...)      = 2
  write(3, <record 503>, 64)   = 64
  sendto(7, "OK", 2, ...)      = 2

After restart:
  recover.c:57  checksum mismatch at record 502
  On disk: 501 intact, 502 partly zeros, 503 absent
```

> [!question] Faded autopsy  
> Write the symptom, a four-part layer hypothesis, and the root cause. Look for what is **missing** from the trace.

> [!check]- Answer & Why  
> **Symptom:** startup fails at `recover.c:57`, and records that clients were told were saved are damaged or gone.
>
> **Layer (I/O):** durability, meaning whether data survives a failure.
>
> **Mechanism:** `write` normally puts data in the kernel's memory and returns before it is on disk. The server replies OK without waiting, so power loss destroys data it had promised to keep.
>
> **Expected evidence:** no `fsync` or `fdatasync` (a closely related call) between each `write` and its OK, and no `O_SYNC` or `O_DSYNC` flag at open, which would make each write wait. The trace shows exactly this.
>
> **Ruling out:** a successful `fdatasync` on the file before every OK. Then you would suspect the storage device or a different writer damaging the file.
>
> **Root cause:** acknowledging before the data is durable. `recover.c` only discovered the damage.
>
> **Testing trap:** killing just the process (`kill -9`) would usually *not* reveal this, because the kernel survives and still writes its memory to disk. Power loss or a kernel crash is different.

> [!question] Predict, refute, repair  
> "TCP guarantees delivery, so once my client's request is acknowledged by TCP, the server has handled it." What in Autopsy 4 breaks this claim?

> [!check]- Answer & Why  
> A TCP acknowledgment says the receiving machine's network software has the bytes. It does not say the program read them, processed them or saved them. Even the application's own "OK" here was sent before the data was durable.
>
> **Repair:** the application must send its own reply, *after* completing the step that reply promises.

#### Look-alikes and non-examples

Similar clues can point to different verdicts.

| Case | Look-alike | Observation that separates them |
| --- | --- | --- |
| **Convoy:** slow requests | **CPU-heavy work:** slow requests, but cores busy and a wide frame in the flame graph | running or waiting |
| **Unbounded queue:** memory climbs | **Memory leak** (memory never freed): memory climbs, queue stays flat | does queue growth explain memory growth? |
| **Early OK:** "discarding entry 7" | **Not a bug:** same message, but no client was ever told OK | was the entry acknowledged? |
| **Missing `fsync`:** checksum mismatch | **Not a bug in the write path:** a half-written *last* record that was never acknowledged | was the damaged record acknowledged? |

In the last row, recovery should cut off the unfinished record and continue. Doing that to acknowledged records would silently hide data loss.

### Exit Check (Unassisted Production)

Close the sections above and answer from memory.

> [!question] 1. Mechanism recall  
> Why can a symptom appear far from its root cause? Name the four parts of a layer hypothesis.

> [!check]- Answer & Why  
> The flawed code affects something others depend on: a lock, a queue, a replicated log or a file. Whoever depends on it next shows the symptom, sometimes much later.
>
> The four parts are layer, mechanism, expected evidence and ruling-out observation. The last one matters because a guess that no observation could contradict cannot be tested.

> [!question] 2. Discrimination  
> Both services have a high p99.
>
> - **X:** 7.6 of 8 cores busy, threads Running or Runnable, `hash_password` is 70% of the flame graph.
> - **Y:** 0.3 of 8 cores busy, threads Blocked in `recv` (waiting for network data) on replies from another service.
>
> Which layer do you suspect for each, and what would change your mind?

> [!check]- Answer & Why  
> **X: CPU.** Lots of running time makes the wide frame meaningful. You would doubt it if the slow requests turned out to spend most of their time waiting, despite the busy cores.
>
> **Y: I/O (network).** Optimizing local code cannot shorten a wait for someone else's reply. You would doubt it if those `recv` calls belonged to idle threads, or returned quickly while slow requests were stuck elsewhere.

> [!question] 3. Novel transfer  
> A service has a **pool** of 10 database connections: a thread borrows one and must return it. `/health` fails with `timeout waiting for connection` at `health.c:12`. CPU is nearly idle. 190 threads wait for the pool. The 10 holders are all in `recv` from a payment company's API, whose replies now take 5 s instead of 50 ms.
>
> 
>
```c
conn = pool_get();
call_payment_api(order);
db_save(conn, order);
pool_put(conn);
```
>
> Give the symptom, trigger, root cause and ruling-out observation. What is the most checkouts per second?

> [!check]- Answer & Why  
> **Symptom:** `/health` times out. **Trigger:** the payment API slowed. **Root cause:** a scarce connection is held during a slow call that does not use it.
>
> **Layer:** locking (a pool behaves like a lock with 10 slots).
>
> **Ceiling:** $10 / 5\ \text{s} = 2$ checkouts per second.
>
> **Ruling out:** the holders turn out to be waiting on the database, not the payment API.
>
> Changing `health.c` or merely adding threads leaves the flaw in place. This is the convoy pattern with 10 holders instead of 1.

> [!question] 4. Spiral link: percentiles  
> Twenty latencies in ms: `3 3 3 3 4 4 4 4 4 4 4 4 4 5 5 5 5 5 790 810`. Using the nearest-rank method (position = $p\% \times 20$, rounded up), find p50, p90 and p99. What do they tell you, and what can't they tell you?

> [!check]- Answer & Why  
> **p50** is the 10th value: **4 ms**. **p90** is the 18th: **5 ms**. **p99** is position 19.8, rounded up to 20: **810 ms**.
>
> A small group of requests is extremely slow, which p50 and p90 completely hide. The percentiles do **not** say which layer is responsible. For that you need thread states, CPU time, backtraces or counters.

### Retention Anchors

**Primitives**

- **Symptom:** what you observe.
- **Trigger:** what exposed the flaw today.
- **Root cause:** the flaw that lets the trigger do damage.
- **Failure signature:** clues that occur together.
- **Layer hypothesis:** layer, mechanism, expected evidence, ruling-out observation.

**Causal edges**

- Lock held across a slow call → others line up → high p99 with idle CPU.
- Queue with no limit + slower workers → backlog → memory runs out.
- OK before majority storage + network cut → acknowledged write can be discarded.
- OK before durable storage + power loss → acknowledged data lost or damaged.

**Refuted**

- ~~The symptom line is the cause.~~ It is where the investigation starts.
- ~~Slow means CPU.~~ First ask whether the time was spent running or waiting.
- ~~More threads fix contention.~~ One lock still admits one holder.
- ~~A TCP acknowledgment means the request was handled.~~ Only the application can report that.
