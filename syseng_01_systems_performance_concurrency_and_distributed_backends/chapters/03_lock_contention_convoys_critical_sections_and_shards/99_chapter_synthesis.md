## Chapter 3 Synthesis: Lock Contention: Convoys, Critical Sections and Shards

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Long or preempted lock holder"] --> B["Arrivals sleep; each handoff costs h + w"]
    B --> C{"Is arrival gap g shorter than h + w?"}
    C -->|"No"| D["Line drains"]
    C -->|"Yes"| E["Convoy persists and grows"]
    H["Total hold time h per request"] --> I["Lock ceiling of 1/h"]
    E --> J["Thread sweep goes flat or falls"]
    I --> J
    J --> K["Shrink the critical section"]
    J --> L["Split into finer locks or shards"]
    K --> M["Preserve invariants: check and act in one hold"]
    L --> M
    L --> N["Holding several locks allows circular wait"]
    N --> O["Enforce one global lock order"]
    L --> P["Hot key or global lock sets a new ceiling"]
    L --> Q["Adjacent written data causes false sharing"]
    Q --> R["Pad and align"]
    M --> S["Prove both: measure speed, stress test correctness"]
    O --> S
    P --> S
    R --> S
```

**The chapter in one sentence:** find what makes threads take turns, reduce how long or how often they must, and then show that the result is both faster and still correct.

**Notation warning:** here $h$ means lock hold time. The sharding formula also used $h$ for the hot-key share, so this sheet calls that share $k$: $p_{max} \approx k + (1-k)/N$.

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | What to do | Failure if confused |
| --- | --- | --- | --- |
| **Slow holder** vs **convoy** | A slow holder is a long $h$. A convoy is a line that remains after the trigger has gone, because $g < h+w$. | Find what delayed the holder, then check whether the line can drain. | You fix the trigger but assume the existing backlog will clear. |
| **Plateau** vs **decline** in a thread sweep | A plateau suggests a fixed ceiling. A decline suggests overhead that grows with contention. | For a lock-bound plateau, lower $h$ or split the lock. For a decline, also reduce colliding threads. | Adding threads makes the line longer. |
| **Shrinking** vs **sharding** | Shrinking lowers hold time. Sharding lowers the share of requests using each lock. | Shrink when movable work is inside the lock. Shard when most operations touch one independent key. | Shards hide slow I/O, or shrinking leaves one lock still saturated. |
| **Convoy** vs **deadlock** | A convoy makes progress, one handoff at a time. Threads in a deadlock make none. | Shorten or split for a convoy. Break the wait cycle for a deadlock. | You tune speed when the real fault is a loop of waiting. |
| **Data race** vs **split check-then-act** | A data race is unsynchronised conflicting access. A split check-then-act can lock every access and still act on a stale answer. | Name each field's protector, and keep the check and action in one hold. | A clean TSan run is mistaken for correct logic. |
| **Lock contention** vs **false sharing** | Contention shows threads waiting for a lock. False sharing shows core stalls from writes to different data on one cache line. | Change the locking for contention. Change the memory layout for false sharing. | You add locks or shards while the cache line still bounces. |

### Interleaved Practice Set

Try each one before opening the answer. Throughput figures are model upper bounds, not measurements.

> [!question] Problem 1: The quick win  
> A service runs 16 threads on 16 cores. Each request spends 90 µs outside the lock and 10 µs inside it:
>
> 
>
```c
pthread_mutex_lock(&m);
balance += amount;
count++;
snprintf(line, sizeof line, "n=%d bal=%ld", count, balance); // 7 µs
pthread_mutex_unlock(&m);
```
>
> Here `line` is private to the thread. A colleague moves `snprintf` below the unlock, unchanged, and predicts 3.3× the throughput.
>
> What is wrong with the code, and what is wrong with the prediction?

> [!check]- Answer & Why  
> **The code:** after unlock, `snprintf` reads shared `count` and `balance` while other threads write them. That is a data race. Copy both inside the lock:
>
> 
>
```c
pthread_mutex_lock(&m);
balance += amount;
count++;
int n = count;
long b = balance;
pthread_mutex_unlock(&m);
snprintf(line, sizeof line, "n=%d bal=%ld", n, b);
```
>
> **The prediction:** before the change, the limit is the smaller of $16/100\,\mu s = 160{,}000/s$ and $1/10\,\mu s = 100{,}000/s$. After it, the lock ceiling is $1/3\,\mu s \approx 333{,}000/s$, but 16 threads can still supply only $160{,}000/s$.
>
> The expected gain is at most **1.6×**. The lock stopped being the limit, so something else took over.

> [!question] Problem 2: Where did the shards go?  
> A key-value store holds one lock for 4 µs per request. The team splits it into 8 shards. The hottest key receives 30% of requests. They also add a global `total_requests` counter, protected by its own mutex with a 2 µs hold, updated by every request.
>
> Assume cores and threads are not the limit. What is the throughput bound? Would 64 shards help?

> [!check]- Answer & Why  
> **Shard bound:** $p_{max} = 0.3 + 0.7/8 = 0.3875$, so the bound is $1/(0.3875 \times 4\,\mu s) \approx 645{,}000/s$.
>
> **Counter bound:** every request takes it, so the bound is $1/2\,\mu s = 500{,}000/s$.
>
> The smaller one wins: **500,000/s**. With 64 shards, the shard bound rises to about $804{,}000/s$, but the total stays at 500,000/s.
>
> **Fix the counter first.** Keep one count per shard, updated under that shard's lock, and add them up when read. The reader must take each shard lock (or use atomic counts). The sum is then not a single instant's snapshot unless all shard locks are held together, in ascending order.

> [!question] Problem 3: The line that will not leave  
> Requests arrive every $g = 5\,\mu s$. A lock is held for $h = 2\,\mu s$, and waking the next waiter takes $w = 8\,\mu s$. The holder is preempted once for 4 ms.
>
> Using the chapter's simple handoff model:
>
> 1. Does the line drain after the holder resumes?
> 2. Does cutting $h$ to 1 µs fix it?
> 3. Do 4 evenly loaded shards fix it?

> [!check]- Answer & Why
>
> 1. **No.** The stall collects about $4{,}000/5 = 800$ waiters. Each handoff costs $2+8 = 10\,\mu s$, while a new request arrives every 5 µs. The line grows even though $h < g$.
> 2. **No.** The handoff costs $1+8 = 9\,\mu s$, which is still longer than $g$.
> 3. **Yes, in this model.** Each shard sees one arrival every 20 µs, longer than the 10 µs handoff. A 4 ms stall on one shard would collect about 200 waiters, which drain in about another 4 ms.
>
> **Why:** comparing only $h$ with $g$ misses the wake-up cost once a convoy has formed. Real mutexes may spin or let a new arrival take the lock first, so measure the actual behaviour.

> [!question] Problem 4: No locks, still no scaling  
> Eight threads on separate physical cores each update their own entry:
>
> 
>
```c
struct stat { uint64_t ops; uint64_t errors; };
struct stat stats[8];
```
>
> The machine has 64-byte cache lines. Throughput scales poorly, cycles per instruction rise with thread count, and no lock-wait stacks appear. A monitor thread also reads `stats` once per second.
>
> Name the likely performance problem and the separate correctness problem.

> [!check]- Answer & Why  
> **Performance: likely false sharing.** Each entry is 16 bytes, so up to four threads' entries can share one line. Align each entry to a line:
>
> 
>
```c
struct stat {
    _Alignas(64) _Atomic uint64_t ops;
    _Atomic uint64_t errors;
};
```
>
> The array grows from 128 to 512 bytes. Confirm the diagnosis by comparing the same workload before and after. On Linux, `perf c2c` can also help locate contended lines.
>
> **Correctness: a data race.** A monitor reading plain integers while workers write them is a race in C. The atomics above fix that. Relaxed ordering is enough for independent statistics, but the two values need not describe the same instant. Padding alone does not fix a race, and atomics alone do not fix false sharing.

### Novel Transfer Challenge

> [!question] The rate limiter that stays slow  
> An API gateway protects all its rate-limit state with **one mutex**. For each request, while holding it, the gateway:
>
> 1. Finds the customer's token bucket and refills it (1 µs).
> 2. Checks the customer has a token and that global `in_flight < LIMIT`.
> 3. Takes a token and increments `in_flight`.
> 4. Formats an audit record (3 µs).
> 5. Writes it to a buffered file (usually 1 µs, occasionally 20 ms).
>
> Traffic is 150,000 requests/s, and wake-up delay is about 5 µs. After one slow write, latency stays high long after the disk recovers. A teammate proposes doubling the worker threads.
>
> Explain the behaviour, then design a fix. State your invariants, your locking rule and the evidence you would require.

> [!check]- Answer & Why  
> **Diagnosis**
>
> Normal hold time is 5 µs, giving a ceiling of 200,000/s. A 20 ms stall collects about 3,000 waiters. During the resulting convoy, a handoff costs $5+5 = 10\,\mu s$, but requests arrive every 6.7 µs. The line keeps growing. More workers add more potential waiters and do not shorten the handoff.
>
> **Invariants**
>
> - Each bucket satisfies `0 <= tokens <= capacity`.
> - `0 <= in_flight <= LIMIT`.
> - Each admitted request releases its global slot exactly once.
>
> **Design**
>
> - Shard buckets by customer. Each bucket is accessed only under its shard lock.
> - Reserve the global slot with one atomic compare-and-swap (CAS) loop, so the check and increment cannot be split:
>
> 
>
```c
// Caller holds the customer's shard lock and unlocks after return.
refill(bucket);
if (bucket->tokens < 1) return REJECT;

int n = atomic_load(&in_flight);
do {
    if (n >= LIMIT) return REJECT;
} while (!atomic_compare_exchange_weak(&in_flight, &n, n + 1));

bucket->tokens -= 1;
return ADMIT;
```
>
> - Release the slot with an atomic decrement when the request finishes, including on error paths.
> - Copy the audit values into a private record under the lock. After unlock, format it and pass it to a writer thread through a bounded queue.
> - Choose what happens when that queue is full. Blocking keeps every record but lets disk delay reach requests. Dropping protects latency but loses audit data.
> - If an operation ever needs two customer shards, lock them in ascending index order, and only once if they are the same.
>
> **Why not a tiny global mutex?** Even with a 0.2 µs hold, a convoyed handoff would cost about 5.2 µs against a 6.7 µs arrival gap. It would drain, but with little margin.
>
> **What can still limit you**
>
> - One very busy customer still maps to one shard.
> - Every admission updates `in_flight`, so its cache line moves between cores.
> - The audit queue can become the next hot lock.
> - Adjacent shard structures may need padding.
>
> **Evidence**
>
> - Under the same workload, including an injected 20 ms write stall, compare throughput, p99 latency, lock wait per operation and backlog recovery time.
> - Run a stress test under TSan that checks all three invariants, including error paths.
> - Plant a bug, such as splitting the global check from the increment, and confirm the invariant test catches it. Use forced pauses to make the bad interleaving happen. TSan may report nothing if both operations are atomic.
