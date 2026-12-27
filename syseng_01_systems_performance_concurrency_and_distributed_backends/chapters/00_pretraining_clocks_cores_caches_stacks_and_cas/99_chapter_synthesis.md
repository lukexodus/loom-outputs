## Chapter 0 Synthesis: Pre-Training: Clocks, Cores, Caches, Stacks and CAS

The chapter comes down to three questions. **How slow is it?** (latency, throughput, percentiles). **Where does the time go?** (thread states, memory and I/O costs, stack samples). **Is the answer still correct when threads overlap?** (lost updates, mutexes, atomics, CAS).

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REQ["Request: start stamp to end stamp"] --> WALL["Wall time of one request"]
    REQ --> TPUT["Completed requests / window = throughput"]
    WALL --> PCT["Many latencies, sorted: p50, p99"]

    WALL --> RUN["Running: on a core"]
    WALL --> RBL["Runnable: waiting for a core"]
    WALL --> BLK["Blocked: waiting for something else"]

    CPU["Own computation"] --> RUN
    MISS["Cache misses: core stalls on memory"] --> RUN
    CORES["More Runnable threads than cores"] --> RBL
    IO["Network, SSD read, fsync"] --> BLK
    LOCK["Waiting for a sleeping mutex"] --> BLK

    IO -->|"done while holding a lock"| LOCK
    RBL -->|"preempted while holding a lock"| LOCK

    RUN --> FLAME["CPU flamegraph samples"]

    SHARED["Shared data, several threads"] --> GAP["Gap between read and write"]
    GAP --> LOST["Lost update: wrong result"]
    GAP -->|"fix"| MUTEX["Mutex around the whole update"]
    GAP -->|"fix for one value"| ATOM["atomic_fetch_add or CAS loop"]
    MUTEX -->|"if contended"| LOCK
    ATOM -->|"CAS retries use CPU"| RUN
```

### Side-by-Side Discrimination Table

| Confusable pair | Tell them apart | Which to use or check | Trap |
| --- | --- | --- | --- |
| Latency vs throughput | Time per request vs requests per unit time | Latency for user waiting, throughput for capacity | Assuming one improving means the other did |
| p50 vs p99 | Middle of the sorted list vs near the slow end | p50 for the typical request, p99 for the tail | A healthy p50 can hide a bad tail |
| Runnable vs Blocked | Needs only a core vs needs something else | Runnable: look at core demand. Blocked: find what it waits for | Adding cores to fix a disk or lock wait |
| Sleeping wait vs retry loop | Blocked and using no core vs Running | A CPU profile can show the retry loop, not the sleep | Calling every wait "CPU load" |
| CPU flamegraph vs elapsed-time profile | Running samples only vs samples in all states | Check which one your profiler produced | Concluding there is no wait because none is drawn |
| Self time vs total time | Frame on top vs frame anywhere in the stack | Self finds the code using CPU, total finds the path to it | Optimizing a wide caller that does little itself |
| Flamegraph vs flame chart | Width is share of samples vs horizontal axis is time | Check the axis first | Reading left to right as a timeline |
| In-order vs scattered access | Neighboring data reuses lines vs each step may miss | Count lines and dependent waits | Charging 100 ns per byte, or per line of an ordered scan |
| `write()` vs `fsync()` | Accepted by the OS vs stored on the device | `fsync` when data must survive power loss | Reporting success after `write()` alone |
| Data race vs lost update | Unordered conflicting accesses (undefined behavior in C) vs an overwritten result | Fix both the ordering and the size of the protected step | Separate atomic load and store: no data race, updates still lost |
| `atomic_fetch_add` vs CAS loop vs mutex | Plain add vs custom rule on one value vs several values together | Pick the simplest one that covers the whole invariant | Two atomics do not make one atomic step |

### Interleaved Practice Set

> [!question] Problem 1: The quiet, slow server  
> A server has 4 free cores. Four requests arrive at time 0, each on its own thread. Each one locks a shared mutex, appends a record with `write()`, calls `fsync()` (assume 5 ms), unlocks and replies. All other costs are negligible.
>
> 1. What are the four latencies, the p50, the p99 and the throughput for this burst?
> 2. Where does the slowest request spend its time, and what would a CPU flamegraph show?
> 3. Propose a change that keeps every reply durable and improves the numbers.

> [!check]- Answer & Why
>
> 1. The lock makes the syncs happen one after another, so the latencies are **5, 10, 15 and 20 ms**. p50 is rank $\lceil 50 \times 4 / 100 \rceil = 2$, so **10 ms**. p99 is rank $\lceil 3.96 \rceil = 4$, so **20 ms**, which is also the maximum. Throughput is 4 requests / 0.020 s = **200 per second**.
> 2. It is **Blocked** for about 15 ms on the mutex and 5 ms on `fsync`. The CPU flamegraph would show very little, because Blocked time is not sampled.
> 3. **Batch the sync.** Write all four records, call `fsync` once, and reply to all four only after it returns. If all four are written before that call and it still takes 5 ms, each latency is about **5 ms** and throughput is about **800 per second**.
>
> Batching helps both numbers here because the requests were already waiting. If a server holds a request back to wait for a batch to fill, that request's latency can rise.

> [!question] Problem 2: Where is the CPU going?  
> A CPU profile holds 1,000 samples. Each line is a full stack, bottom to top:
>
| Stack | Samples |
| --- | --- |
| `main → report → walk_list` | 600 |
| `main → index → walk_list` | 250 |
| `main → report → sum_array` | 100 |
| `main → report` | 50 |
>
> `walk_list` follows 1,000,000 pointers scattered over a region far larger than the cache. `sum_array` adds 1,000,000 contiguous 8-byte integers.
>
> 1. Give the self time of `walk_list`, and the total and self time of `report`.
> 2. Estimate the memory cost of one call to each function.
> 3. While `walk_list` waits for DRAM, is its thread Blocked?

> [!check]- Answer & Why
>
> 1. `walk_list` appears as two boxes, so add them: 600 + 250 = 850 samples, or **85% self**. `report` has **75% total** (600 + 100 + 50) and only **5% self**.
> 2. `walk_list`: each address is known only after the previous load, so the waits happen in turn: about 1,000,000 × 100 ns = **100 ms**. `sum_array`: 8 MB is 125,000 lines of 64 bytes. Charging every line a full 100 ns gives 12.5 ms, and that **overstates** it, because an ordered scan lets the hardware fetch ahead and overlap waits.
> 3. **No.** A core stalled on a cache miss still counts as Running. That is why these samples show up in a CPU profile.
>
> The first target is how `walk_list` lays out and reaches its data. Rewriting `report`'s own code could save at most about 5%.

> [!question] Problem 3: The maximum that shrinks  
> Threads record the largest latency seen:
>
> 
>
```c
_Atomic long max_us;

void record(long us) {
    long cur = atomic_load(&max_us);
    if (us > cur)
        atomic_store(&max_us, us);
}
```
>
> `max_us` is 10. T1 records 50 and T2 records 30. Find a bad interleaving, say whether it is a data race, and fix it. What state is a thread in while it retries?

> [!check]- Answer & Why  
> Both load 10. T1 stores 50. T2 then stores 30. **The maximum is now 30**, and 50 is lost.
>
> It is **not a data race**, because every access is atomic. It is still a lost update: the decision and the write are two separate steps.
>
> 
>
```c
void record(long us) {
    long cur = atomic_load(&max_us);
    while (us > cur &&
           !atomic_compare_exchange_weak(&max_us, &cur, us)) {
    }
}
```
>
> A failed CAS refreshes `cur`, and the loop **checks `us > cur` again** before retrying. This also covers the weak form failing for no visible reason. A retrying thread is **Running** (or Runnable if preempted), not Blocked. `atomic_fetch_add` would not work, because this is a conditional update and not an addition.

> [!question] Problem 4: Two stopwatches  
> A server has 2 cores and 6 worker threads. Six requests arrive together, and each needs 10 ms of pure computation. Assume each worker runs its request to completion once it gets a core.
>
> 1. Stamping "start" at arrival, find p50, p99 and throughput.
> 2. What changes if the worker stamps "start" when it first runs?
> 3. Would adding more worker threads help?

> [!check]- Answer & Why
>
> 1. Requests finish in pairs, so the latencies are **10, 10, 20, 20, 30, 30 ms**. p50 is rank 3, so **20 ms**. p99 is rank 6, so **30 ms**. Throughput is 6 / 0.030 s = **200 per second**.
> 2. Every latency reads **10 ms**. The server looks three times better at p99, but users wait just as long. The stamp left out the **Runnable** time.
> 3. **No.** Only 2 threads can execute at once. The limit is core demand, so reduce the CPU work per request or add cores.
>
> A real scheduler may time-slice, which changes individual latencies, but 60 ms of work on 2 cores still needs at least 30 ms.

### Novel Transfer Challenge

> [!question] The concert that oversold  
> A ticket service uses this code. `charge_card()` is a network call that takes about 200 ms and returns `true` on success.
>
> 
>
```c
mtx_lock(&m);
if (seats > 0 && charge_card())
    seats = seats - 1;
mtx_unlock(&m);
```
>
> A colleague saw an almost empty CPU flamegraph, said "the code is clearly not slow", and then proposed this anyway, with `seats` made atomic:
>
> 
>
```c
if (atomic_load(&seats) > 0 && charge_card())
    atomic_fetch_sub(&seats, 1);
```
>
> 1. Forty buyers arrive at once and plenty of seats remain. For the **original** code, what are the sales rate, p50 and p99?
> 2. Why was the flamegraph nearly empty?
> 3. What breaks in the proposal?
> 4. Design a version that is both correct and concurrent.

> [!check]- Answer & Why
>
> 1. One 200 ms charge happens at a time, so at most **5 sales per second**, however many cores exist. The latencies are 0.2, 0.4, and so on up to 8.0 s. p50 is rank 20, so **4 s**. p99 is rank $\lceil 39.6 \rceil = 40$, so **8 s**.
> 2. The threads are **Blocked**, either on the network or on the mutex. A CPU flamegraph leaves that time out, so an empty graph does not mean a fast service.
> 3. **It oversells.** With 1 seat left, two threads can both see 1, both charge, and both subtract, leaving −1. Each atomic operation is indivisible, but **check, charge, subtract** is not.
> 4. **Reserve first, charge with no lock held, and give the seat back if the charge is declined.**
>
> 
>
```c
bool reserve(void) {
    int cur = atomic_load(&seats);
    while (cur > 0) {
        if (atomic_compare_exchange_weak(&seats, &cur, cur - 1))
            return true;
    }
    return false;
}

if (reserve() && !charge_card())
    atomic_fetch_add(&seats, 1);
```
>
> The check and the decrement are now one successful CAS. The slow call sits outside that step, so charges can overlap. With 40 free threads and a payment provider that handles 40 calls at once, each buyer waits about **200 ms**.
>
> **Limits of this design:** a reserved seat can make the show look sold out for a moment, even if its charge later fails. A timeout with an unknown outcome must not be treated as a decline. An in-memory counter also does not survive a crash.
