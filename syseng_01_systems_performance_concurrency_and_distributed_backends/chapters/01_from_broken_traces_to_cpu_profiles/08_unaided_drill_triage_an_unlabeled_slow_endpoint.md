## Unaided Drill: Triage an Unlabeled Slow Endpoint

### Advance Organizer

**Goal.** You are given a slow **endpoint** (one address a server answers, such as `GET /quote`), and nothing tells you why it is slow. You will:

1. Choose on-CPU or off-CPU profiling yourself.
2. Isolate the path that limits it.
3. Defend that answer against a competing explanation, using data.

**When to use this procedure:** a request is slow or throughput has hit a ceiling, and you can reproduce it under load.

**What you already have:**

| Earlier unit | One-line refresher |
| --- | --- |
| ch01.it01, trace autopsy | A failure signature suggests a cause but does not prove it. |
| ch01.it02, load harness | An open-loop harness sends at a fixed rate even when the server falls behind. |
| ch01.it03, triage by layer | For each resource, check how busy it is, whether work is queued, and whether it reports errors. |
| ch01.it05, hot path | A wide frame gives a hypothesis, and an experiment confirms it. |
| ch01.it06, off-CPU time | An on-CPU profile cannot show time spent asleep or waiting. |
| ch01.it07, speedup ceiling | If you remove a fraction $p$ of the time, speedup is at most $1/(1-p)$. |

This unit adds two habits.

- An **evidence-first diagnosis note** is a short written record. Every claim in it points to a measurement, and every prediction is written *before* its test runs.
- **Rival-hypothesis elimination** means naming other explanations for the same symptom, finding an observation where they disagree, and making that observation.

The examples use constructed numbers, chosen to agree with each other. Commands assume Linux with `perf` and the BCC tracing tools, both run with root permission.

---

> [!question] Entry Prediction  
> A C server runs 8 **worker threads** (threads that take requests and process them) on 4 cores. Your harness offers 300 requests/s. The server completes 247/s, and p99 latency is 6.4 s.
>
> You take an on-CPU profile first:
>
> 
>
```text
handle_quote;checksum_response   62% of samples
handle_quote;format_body         25%
(everything else)                13%
```
>
> A teammate says, "Found it. Make the checksum 4 times faster." Predict the new completed rate, and name the number you would want before agreeing.

> [!check]- Answer & Why  
> The completed rate stays near 247/s.
>
> The 62% is a share of **CPU samples**, not a share of request time. A thread that is asleep produces no on-CPU samples. The number you need is how much of each request is spent on a CPU at all. In the worked example below it is 0.4 ms out of 32 ms, so the checksum is under 1% of the request.

---

### Conceptual Why + Worked Example

#### The procedure

```mermaid
flowchart TD
    A["1. Reproduce with open-loop load"] --> B["2. Record the symptom in the note"]
    B --> C{"3. Are the cores saturated?"}
    C -- "yes" --> D["On-CPU profile"]
    C -- "no" --> E{"Handler CPU time vs wall time"}
    E -- "mostly CPU" --> D
    E -- "mostly waiting" --> F["Off-CPU profile"]
    E -- "much of both" --> G["Take both profiles"]
    D --> H["4. State hypothesis and rivals"]
    F --> H
    G --> H
    H --> I["5. Write predictions, then test"]
    I -- "prediction fails" --> H
    I -- "rivals eliminated" --> J["6. Ceiling, fix, compare before and after"]
```

**Why this order works:** the split between CPU time and waiting decides which profiler can even *see* the problem. A profiler chosen by habit can give you a detailed picture of the wrong 1%.

#### Step 1: Record the symptom

| Measure (30 s open-loop run) | Value |
| --- | --- |
| Offered rate | 300/s |
| Completed rate | 247/s |
| p50 latency | 3.2 s |
| p99 latency | 6.4 s |

**Why:** completed is below offered, so a backlog is growing. Something is saturated. A closed-loop harness would have slowed down along with the server and hidden this.

#### Step 2: Split wall time from CPU time

The **handler** is the function that processes one request. Time it with two clocks. `CLOCK_MONOTONIC` measures elapsed (wall) time. `CLOCK_THREAD_CPUTIME_ID` advances only while *this thread* is running on a CPU.

```c
struct timespec w0, w1, c0, c1;
clock_gettime(CLOCK_MONOTONIC, &w0);
clock_gettime(CLOCK_THREAD_CPUTIME_ID, &c0);
handle_quote(w, &req, &res);
clock_gettime(CLOCK_THREAD_CPUTIME_ID, &c1);
clock_gettime(CLOCK_MONOTONIC, &w1);
```

The result is **32 ms of wall time and 0.4 ms of CPU time** per request.

- CPU demand is $247 \times 0.0004 \approx 0.1$ core.
- That is about 2.5% of the 4 cores.
- The handler spends about 99% of its time off the CPU.

**Why the handler takes 32 ms but latency is seconds:** most of each request's latency is spent queued *before* any worker picks it up. That queue is a symptom. It grows because the workers finish only 247 requests/s, so you need to find what limits them.

#### Step 3: Take the profile that matches the split

The cores are mostly idle and the handler mostly waits, so take an off-CPU profile.

```bash
sudo offcputime-bpfcc -f -p $PID 30 > off.folded
```

`-f` prints folded stacks. The number ending each line is total waiting time in microseconds, summed over threads. Trimmed output:

```text
server;worker_loop;handle_quote;pthread_mutex_lock;futex_wait  207000000
server;worker_loop;handle_quote;fetch_rate;recv                 30000000
server;main;accept                                              29900000
server;stats_loop;sleep                                         30000000
```

**Why you drop the last two lines:** `accept` is the main thread waiting for new connections, and `stats_loop` is a timer thread. Neither is on a request's path. Idle threads often produce very wide off-CPU frames that mean nothing.

Of the remaining 237 thread-seconds, lock waiting is **87%** and waiting for the rate service's reply (`recv`) is **13%**.

#### Step 4: State the hypothesis, then attack it

The profile points into `handle_quote`, so read it:

```c
void handle_quote(struct worker *w, struct request *req, struct response *res) {
    pthread_mutex_lock(&table_mu);
    struct price p = table_lookup(req->sku);
    double rate = fetch_rate(w->rate_fd, req->currency);  /* network round trip */
    pthread_mutex_unlock(&table_mu);

    format_body(res, p, rate);
    res->checksum = checksum_response(res->body, res->len);
}
```

The wide `pthread_mutex_lock` stack shows the **victims** (threads waiting), not the **holder**. The holder is whatever runs between lock and unlock, called the **critical section**.

The second line of the profile is the clue. There are 30 s of `recv` inside a 30 s window, and every one of those calls happens under this one lock. So the lock is occupied essentially all the time by a thread waiting on the network.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant L as table_mu
    participant B as Worker B
    participant R as Rate service
    A->>L: lock, granted
    A->>R: send request
    B->>L: lock, must wait
    Note over A,R: A sleeps about 4 ms while holding the lock
    R-->>A: reply
    A->>L: unlock
    L-->>B: granted
    B->>R: send request
```

This is a **convoy**: threads lined up one behind another on the same lock.

**Hypothesis (H):** the lock is held across a 4 ms network call, which caps the server at about $1/0.004 = 250$ requests/s.

Now list the rivals. Each one must predict something that H does not.

| Rival | What it predicts | Observation | Verdict |
| --- | --- | --- | --- |
| R1: checksum CPU is the limit | Cores are busy | 2.5% busy | Eliminated |
| R2: slow *computation* under the lock | The holder keeps about 1 core busy (25% of 4) | 2.5% busy | Eliminated |
| R3: too few workers | 16 workers give about 500/s | 248/s | Eliminated |
| R4: the rate service itself is maxed out | 8 parallel direct calls still total about 250/s | 1,950/s at 4.1 ms each | Eliminated |

**Why R3 matters:** adding threads does not add capacity to a lock that one thread holds at a time. The extra 8 threads only join the line.

**Why R4 matters most:** H and R4 both put a 4 ms `recv` in the profile. Only calling the service *without your lock* can separate them.

Finally, run a **confirming experiment** for H. Point the server at a **stub** (a fake rate service you control) and raise its reply delay from 4 ms to 8 ms. H predicts about 125/s. You measure 124/s.

#### Step 5: Compute the ceiling

Of the 32 ms handler time, lock waiting is $32 - 4 - 0.4 = 27.6$ ms.

$$
p = \frac{27.6}{32} = 0.8625 \qquad \frac{1}{1-p} \approx 7.3
$$

Removing lock waiting can make the handler at most 7.3 times faster. Removing the whole 0.25 ms checksum would give at most $1/(1 - 0.25/32) \approx 1.008$.

#### Step 6: Fix, then compare under the same load

```c
    pthread_mutex_lock(&table_mu);
    struct price p = table_lookup(req->sku);              /* copied out by value */
    pthread_mutex_unlock(&table_mu);

    double rate = fetch_rate(w->rate_fd, req->currency);  /* no lock held */
```

**Why this is safe here:** `p` is a private copy, and each worker owns its own `rate_fd`. If workers shared one socket, removing the lock would let their requests and replies interleave.

| At 300/s offered | Before | After |
| --- | --- | --- |
| Completed rate | 247/s | 300/s |
| p50 / p99 | 3.2 s / 6.4 s | 4.5 ms / 5.8 ms |
| Lock-wait thread-seconds | 207 | near 0 |

At 300/s you only see that the server keeps up. To test the new limit, offer 2,400/s. The prediction is $8 / 0.0044 \approx 1{,}818$ completed per second, and you measure 1,790/s.

#### The finished diagnosis note

```text
SYMPTOM     open-loop 300/s offered, 247/s done, p99 6.4 s
SPLIT       handler 32 ms wall, 0.4 ms CPU; cores 2.5% busy
PROFILE     off-CPU (mostly waiting): lock 87%, rate recv 13%
HYPOTHESIS  table_mu held across rate call; cap = 1/4 ms = 250/s
RIVALS      checksum CPU, CPU under lock, few workers, slow service
TESTS       16 workers: predicted 250, got 248
            direct parallel calls: 1,950/s (service has headroom)
            stub 8 ms: predicted 125, got 124
CEILING     handler speedup <= 7.3x
PROOF       at 2,400/s offered: predicted ~1,818 done, got 1,790
OPEN        behavior when the rate service hangs: not tested
```

**The misconception to drop: "the first suspicious frame is sufficient proof."** This one case had three tempting frames. `checksum_response` was wide but nearly irrelevant to request time. `pthread_mutex_lock` was real but showed victims rather than cause. `sleep` was wide and completely idle. A frame is a lead, and the proof is a prediction that could have failed and did not.

---

### Faded Example

A second endpoint, `GET /search`, runs 4 workers on 4 cores. Your harness offers 500/s and it completes 400/s. Each request takes 10 ms of handler wall time and 9.6 ms of thread CPU time.

The handler calls this function on every document:

```c
void normalize(char *buf) {
    for (size_t i = 0; i < strlen(buf); i++)
        buf[i] = tolower((unsigned char)buf[i]);
}
```

> [!question] Fill step 3: which profiler, and why?  
> Show the core-usage arithmetic.

> [!check]- Answer & Why  
> Use an **on-CPU** profile. CPU demand is $400 \times 0.0096 = 3.84$ cores out of 4, or 96%. The cores are saturated, and 96% of handler time is CPU.
>
> 
>
```bash
sudo perf record -F 99 --call-graph fp -p $PID -- sleep 30
```
>
> Build with `-fno-omit-frame-pointer` so stacks can be unwound.

The profile shows `score_documents` with 80% **total** time. Inside it, `strlen` has 55% **self** time.

> [!question] Fill step 4: separate the hypothesis from its rival  
> **H:** `strlen` is recomputed on every loop pass, so cost grows with the square of document length.  
> **R:** scoring is simply expensive, and its cost grows in step with document length.
>
> Keep the number of documents fixed and double each document's length. What CPU time per request does each predict? Assume the other 45% of CPU time grows in step with length.

> [!check]- Answer & Why
>
> - **R** predicts $9.6 \times 2 = 19.2$ ms.
> - **H** splits the time. The `strlen` part is $0.55 \times 9.6 = 5.28$ ms and grows 4 times, to 21.12 ms. The other 4.32 ms doubles to 8.64 ms. The total is about **29.8 ms**.
>
> A measured 29.5 ms matches H and contradicts R. Both explanations accounted for the original profile, so only a change in input could separate them.

> [!question] Fill step 5: what is the ceiling, and what is the fix?

> [!check]- Answer & Why  
> Removing the `strlen` share gives at most $1/(1 - 0.55) \approx 2.2$ times less CPU per request.
>
> 
>
```c
size_t n = strlen(buf);
for (size_t i = 0; i < n; i++)
    buf[i] = tolower((unsigned char)buf[i]);
```
>
> This works because lowercasing does not move the terminating zero byte in this ordinary text, so the length stays fixed. Verify with the same load and a second profile.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure misleads | What to do |
| --- | --- | --- |
| Cores are saturated but wall time far exceeds CPU time | "Off-CPU" includes threads that are ready to run and waiting for a core | Treat it as a CPU shortage and profile on-CPU |
| One core is at 100% and the others are idle | The machine-wide average looks low | Check usage per core and per thread |
| Idle threads dominate the off-CPU profile | Waiting for work looks like waiting for a resource | Keep only stacks on the request path, after checking what each wait is for |
| Stacks are short or skip a caller | Frame-pointer unwinding fails in code built without frame pointers, and small leaf functions can hide their caller | Rebuild with frame pointers and check the source |
| A test changes two things | You cannot tell which one caused the result | Change one thing per run |
| The harness is closed-loop | Slow replies reduce the offered load and hide queueing | Use the open-loop harness |
| All rivals are eliminated | A rival you never thought of may remain | Make the fix predict a number, and record what is untested |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write the full note  
> `GET /profile` runs 32 workers on 8 cores. It uses a **connection pool**, a fixed set of 4 open database connections that threads borrow and return. `pthread_cond_wait` puts a thread to sleep until another thread wakes it.
>
> 
>
```c
struct conn *c = pool_acquire(&db_pool);
struct row r = db_query(c, req->user_id);
pool_release(&db_pool, c);
json_encode(res, &r);
```
>
> - Load: 600/s offered, 400/s completed.
> - Handler: 80 ms wall time, 1.5 ms CPU time.
> - On-CPU profile: `json_encode` has 70% of samples.
> - Off-CPU profile over 20 s, request path only:
>
> 
>
```text
handle_profile;pool_acquire;pthread_cond_wait   548000000
handle_profile;db_query;recv                     80000000
```
>
> State your profiler choice, hypothesis, at least two rivals, one test with a predicted number for each side, and the ceiling.

> [!check]- Answer & Why  
> **Profiler:** off-CPU. CPU demand is $400 \times 0.0015 = 0.6$ core, or 7.5% of 8 cores.
>
> **Hypothesis:** the 4-connection pool is the bottleneck. There are 80 s of `recv` in a 20 s window, so on average 4 queries are in flight, which means every connection is always busy. The cap is $4 / 0.010 = 400$/s. Query time is $80 - 68.5 - 1.5 = 10$ ms.
>
> **Rival 1, JSON CPU:** `json_encode` costs $0.7 \times 1.5 = 1.05$ ms of 80 ms. Its ceiling is about 1.013 times, so it is eliminated.
>
> **Rival 2, the database is maxed out:** this produces the same busy pool. Separate the two by raising the pool from 4 to 8.
>
> - If the pool is the limit, completed reaches 600/s (the offered rate, under a new cap near 800/s) and query time stays near 10 ms.
> - If the database is the limit, completed stays near 400/s and query time rises to about 20 ms.
>
> Suppose you measure 600/s at 10.2 ms. The database had headroom at this level. You have not shown how far that headroom extends.
>
> **Ceiling:** removing all pool waiting gives at most $80 / 11.5 \approx 7$ times faster handling.
>
> **Trap:** `pthread_cond_wait` often means an idle thread. Here it sits *inside a request handler*, so it is time a request is losing.

> [!question] Transfer: a novel case  
> A service has 8 workers and mostly idle cores. It receives 200/s and keeps up. p50 is **2 ms**, but p99 is **42 ms**.
>
> Each request briefly takes a cache mutex, then calls a backend service. A separate refresh thread also uses that mutex. Over 30 s, request-path off-CPU time is:
>
> 
>
```text
handle;backend_call;recv                10800000
handle;pthread_mutex_lock;futex_wait     7500000
```
>
> A colleague says, "`recv` is widest, so the backend causes the p99." Do you agree? What do you measure next, and what does each explanation predict?

> [!check]- Answer & Why  
> Do not agree yet. This profile adds up waiting across **all** requests, so it mostly describes typical ones. p99 is about the slowest 1%.
>
> **Measure:** for every request, record total time, lock wait and backend time. Sort by total time and inspect the slowest 1%.
>
> - **Backend rival:** slow requests show backend time near 40 ms and little lock wait.
> - **Lock hypothesis:** slow requests show backend time near 2 ms and lock wait near 40 ms.
>
> **A likely mechanism to test:** suppose the refresh thread holds the mutex for 50 ms once per second. About 5% of requests arrive during a hold and wait between 0 and 50 ms. The slowest fifth of those, which is 1% of all requests, wait at least 40 ms. That reproduces a p99 near 42 ms with a p50 of 2 ms.
>
> To confirm it, profile the refresh thread while it holds the lock (on-CPU if it is computing, off-CPU if it is waiting). Then shorten the hold and predict the new p99 before running.
>
> **The lesson:** the widest frame explains where *total* time goes. It need not explain the *tail*.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this first |
| --- | --- |
| Saturated cores | On-CPU profile |
| Idle cores and handler wall time far above CPU time | Off-CPU profile |
| Wide lock wait | Find what the *holder* is doing |
| Completed rate flat as workers increase | Look for a shared limit such as a lock, pool or dependency |
| Normal p50 with bad p99 | Break down the slow requests separately |

**Invariants**

- A share of CPU samples is not a share of request time.
- A waiting stack names who waits. It does not by itself name who causes the wait.
- A prediction counts only if you wrote it down before the test.
- A hypothesis is worth trusting after a result that could have contradicted it did not.

**Common error traps**

- Optimizing the first wide frame.
- Adding threads to a serialized path.
- Treating every sleeping stack as a problem, or every `cond_wait` as harmless.
- Calling the fix proven without rerunning the same load.
