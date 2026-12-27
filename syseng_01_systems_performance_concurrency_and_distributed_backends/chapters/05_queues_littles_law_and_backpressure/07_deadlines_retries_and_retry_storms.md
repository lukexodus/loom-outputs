## Deadlines, Retries and Retry Storms

### Advance Organizer

**Where you are.** You know that queueing delay rises sharply as arrivals approach capacity (the latency cliff), and that a full bounded queue must block, reject or drop. This unit adds the part those models left out: **callers react to delay**. They give up, and then they ask again.

**The problem it solves.** A server slows down for 10 seconds. The cause goes away, yet the service stays broken for as long as traffic continues. Its CPU is 100% busy, it completes requests at full speed, and almost no user gets an answer.

Three words you need first:

- A **brownout** is a period when a service is still running but has less capacity than usual.
- A **timeout** is how long a caller waits for a reply before giving up.
- An **original request** is one thing a user wants done. An **attempt** is one send of it. A **retry** is any attempt after the first.

> [!question] Entry Prediction  
> A server can finish 1000 requests/s. New requests arrive at 800/s. Clients time out after 100 ms and immediately retry, up to 3 times. The queue is unbounded. For 10 seconds, capacity drops to 500/s, then returns to 1000/s.
>
> **One minute after capacity returns**, how many requests per second get a reply to a caller who is still waiting?
>
> A. About 800 B. About 500, still recovering C. About 0

> [!check]- Answer & Why  
> **C.** The queue is full of attempts whose callers left long ago, and the server works through them in arrival order. Each timeout also creates another attempt, so about 3200 attempts/s arrive at a server that handles 1000/s. The 10-second slowdown started the failure, but retries and abandoned work now sustain it.

### Concrete-to-Abstract Model

#### The trace

A key-value server has one worker thread and a first-in, first-out queue. At `t=10`, a statistics thread begins holding the table lock while it writes a dump. Lock waiting doubles the time per request from 1 ms to 2 ms.

```text
t=9.900   healthy: 1 ms per request, queue depth 3
t=10.000  stats dump starts: 2 ms per request
t=10.170  server: queues req#8136 attempt 1, 51 requests ahead
t=10.270  client: 100 ms timeout on req#8136, sends attempt 2
t=10.272  server: STARTS req#8136 attempt 1   <- caller already gave up
t=10.274  server: writes reply                <- client ignores it
   ...
t=20.000  stats dump ends: 1 ms per request again
t=80.000  depth about 158,000, CPU 100%, 1000 completions/s,
          0 successful calls/s
```

At `t=10.272` the server does real work that helps nobody. The first new idea names what that costs.

**Goodput** is the rate of completions that reach a caller in time to be useful. **Throughput** counts every completion, useful or not. At `t=80`, throughput is 1000/s and goodput is 0.

| Time (s) | Capacity /s | Attempts arriving /s | Throughput /s | Goodput /s | Queue depth |
| --- | --- | --- | --- | --- | --- |
| 9.9 | 1000 | 800 | 800 | 800 | a few |
| 11 | 500 | 3200 | 500 | 0 | about 1,800 |
| 20 | 1000 | 3200 | 1000 | 0 | about 26,000 |
| 80 | 1000 | 3200 | 1000 | 0 | about 158,000 |

A flamegraph taken at `t=80` shows ordinary request-handling frames. It tells you where CPU time goes, but not whether anyone still wants the result. To see that, count goodput and record each request's **age when it leaves the queue**.

#### The structure

The **retry amplification loop** is this cycle: delay causes timeouts, timeouts cause retries, and retries cause more delay.

```mermaid
flowchart TD
    T["Trigger: brownout cuts capacity"] --> Q["Queue grows"]
    Q --> W["Wait exceeds client timeout"]
    W --> R["Client sends another attempt"]
    R --> Q
    W --> S["Server still executes the abandoned attempt"]
    S --> Q2["Live requests wait behind dead ones"]
    Q2 --> W
    X["Fix 1: deadline expiry at dequeue"] -. cuts .-> S
    Y["Fix 2: retry budget"] -. limits .-> R
```

#### How much load do retries add?

Let $\lambda$ be the rate of original requests, $r$ the maximum retries per request, and $p$ the fraction of attempts that fail. A second attempt happens with probability $p$, a third with $p^2$, and so on:

$$
A = \lambda\,(1 + p + p^2 + \dots + p^r)
$$

$A$ is the rate of attempts the server actually receives. This treats every attempt as having the same, independent chance of failing, which is a simplification.

| Situation | $p$ | $A$ with $\lambda=800$, $r=3$ |
| --- | --- | --- |
| Rare lost packet | 0.01 | about 808/s |
| Heavy overload | 0.5 | 1500/s |
| Every attempt times out | 1.0 | 3200/s |

Retries are cheap when failures are rare and expensive when failures are common. They add the most load at exactly the moment the server has the least room.

In latency-cliff terms, utilization after recovery is $\rho = 3200/1000 = 3.2$. Anything above 1 means the backlog grows without limit.

#### The three invariants

1. **Goodput cannot exceed** the smaller of $\lambda$ and capacity $\mu$. Extra attempts never raise that ceiling.
2. **Do not start work that cannot finish before its deadline.**
3. **Keep total retries to a small fraction of original requests.**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: break the storm

Given $\lambda = 800$/s, brownout capacity $\mu = 500$/s for 10 s, healthy $\mu = 1000$/s, timeout $D = 100$ ms, and $r = 3$. All figures below are average-rate estimates that ignore random bursts.

**Step 1: Find when replies become useless.** A queued request waits about depth $/ \mu$. It misses the 100 ms timeout when depth exceeds $\mu D = 500 \times 0.1 = 50$. The backlog grows at $800 - 500 = 300$/s, so this takes $50/300 \approx 0.17$ s.  
*Why:* this is the longest useful queue. It is Little's Law, $L = \lambda W$, with throughput 500/s and the wait capped at 0.1 s.

**Step 2: See what happens with no retries at all.** The brownout leaves $300 \times 10 = 3000$ queued requests. After recovery they drain at $1000 - 800 = 200$/s. Replies stay late until depth falls below $1000 \times 0.1 = 100$, which takes $(3000-100)/200 = 14.5$ s.  
*Why:* stale queued work destroys goodput even without a storm. Retries make it permanent.

**Step 3: Add deadline expiry.** A **deadline** is the moment after which the answer is useless. **Deadline expiry of queued work** means that when the worker takes a request off the queue, it discards the request if it can no longer finish in time.

```c
static uint64_t now_us(void) {            /* clock that never jumps back */
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (uint64_t)ts.tv_sec * 1000000u + ts.tv_nsec / 1000u;
}

/* Reader thread: stamp as early as possible. */
req->deadline_us = now_us() + (uint64_t)req->timeout_ms * 1000u;

/* Worker loop: after popping, with the queue mutex already released. */
if (now_us() + SERVICE_EST_US > req->deadline_us) {
    atomic_fetch_add(&expired_count, 1);
    pool_release(req);                    /* cheap: do not execute */
    continue;
}
execute(req);
```

*Why send `timeout_ms`, a duration:* the client's and server's clocks may disagree, so each side measures with its own. The server's stamp misses time spent in the network and in unread socket buffers, so leave a margin.

*Why add `SERVICE_EST_US`:* a request with 1 ms left that needs 2 ms of work is already lost.

**Step 4: Check what expiry fixes and what it does not.** Discarded work costs almost nothing, so all 500/s of brownout capacity goes to live requests. Goodput is about 500/s instead of 0, and the service recovers within about a second of the trigger ending.

Clients still retry the discarded ones. Of 800 originals, 300 per second fail all four attempts, so $p^4 = 300/800$, giving $p \approx 0.78$. Then $A = 500/(1-p) \approx 2300$/s. The server now spends effort rejecting about 1800 attempts every second.

**Step 5: Limit retries at the client.** Two tools work together, called **jittered backoff with a retry budget**.

- **Backoff** means waiting before a retry, with the wait limit doubling each time.
- **Jitter** means picking a random wait up to that limit. If 500 calls fail together and all wait exactly 100 ms, they return as one spike. Random waits spread them out.
- A **retry budget** is a shared allowance. Here, each original earns 0.1 of a retry, and each retry spends 1.

```c
static pthread_mutex_t budget_mu = PTHREAD_MUTEX_INITIALIZER;
static int tenths;                        /* 10 tenths = one retry */

static void budget_deposit(void) {
    pthread_mutex_lock(&budget_mu);
    if (tenths < 100) tenths++;           /* bank at most 10 retries */
    pthread_mutex_unlock(&budget_mu);
}

static bool budget_spend(void) {
    pthread_mutex_lock(&budget_mu);
    bool ok = tenths >= 10;
    if (ok) tenths -= 10;
    pthread_mutex_unlock(&budget_mu);
    return ok;
}

int call(struct request *req) {
    uint64_t deadline = now_us() + 300000;       /* whole operation */
    budget_deposit();                            /* once per original */
    for (int attempt = 0; ; attempt++) {
        uint64_t now = now_us();
        if (now >= deadline) return ERR_DEADLINE;
        /* this also becomes req->timeout_ms on the wire */
        uint64_t wait = min_u64(deadline - now, 100000);
        if (send_and_wait(req, wait) == OK) return OK;

        if (attempt == 3) return ERR_FAILED;
        uint64_t limit = min_u64(80000, 10000u << attempt);
        uint64_t delay = random_below(limit + 1);
        if (now_us() + delay >= deadline) return ERR_DEADLINE;
        if (!budget_spend()) return ERR_BUDGET;
        sleep_us(delay);
    }
}
```

*Why a budget as well as a per-request cap:* a cap of 3 still permits $4\times$ load when everything fails. The budget permits about $1.1\times$, so $A \le 880$/s.

*Why backoff alone is not enough:* new originals keep arriving. If each one still makes all four attempts, delaying them does not lower the long-run attempt rate. Backoff spreads load out; the budget reduces it.

**Step 6: Compare.**

| Policy | Attempts/s in brownout | Goodput/s in brownout | Zero goodput after recovery |
| --- | --- | --- | --- |
| Retries, no fix | 3200 | about 0 | for as long as load continues |
| No retries, no expiry | 800 | about 0 | about 14.5 s |
| Budget only | 880 | about 0 | about 31 s |
| Expiry only | about 2300 | about 500 | under 1 s |
| **Both** | **880** | **about 500** | **under 1 s** |

Expiry protects the server's time. The budget protects it from excess arrivals. Keep the queue bounded as well, because expiry alone does not cap memory during a large enough burst.

#### Faded practice

> [!question] Complete steps 2 to 5  
> $\lambda = 600$/s, healthy $\mu = 900$/s, brownout $\mu = 300$/s for 10 s, $D = 200$ ms, 2 immediate retries, unbounded queue, no expiry.
>
> 1. *(Done for you.)* During the brownout, depth above $300 \times 0.2 = 60$ means a late reply. Backlog grows at 300/s, so this starts after 0.2 s.
> 2. What is $A$ once every attempt times out?
> 3. Does the service recover when $\mu$ returns to 900/s? At what rate does the backlog change?
> 4. With a 10% retry budget instead, what is $A$, and does the backlog drain?
> 5. With that budget, roughly how long after recovery are replies still late?

> [!check]- Answer & Why  
> 2. $A = 600 \times 3 = 1800$/s, because each original makes three attempts.  
> 3. No. Arrivals of 1800/s exceed 900/s, so the backlog grows by 900/s. Every reply stays late, which keeps every retry firing.  
> 4. $A \le 660$/s. This is below 900/s, so the backlog drains at 240/s.  
> 5. The brownout leaves about $(660-300) \times 10 = 3600$ requests. Replies are on time once depth is below $900 \times 0.2 = 180$. That takes $(3600-180)/240 \approx 14$ s. The budget stops the storm from sustaining itself, but only expiry removes the stale backlog quickly.

#### Misconception 1: "The client timed out, so the server stops working on it"

A timeout is a decision made inside the client. The request bytes are already on the server.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Server kernel
    participant W as Server worker
    C->>K: attempt 1
    K-->>C: TCP ACK: bytes arrived, nothing processed yet
    Note over K,W: request waits to be handled
    Note over C: 100 ms passes and the client gives up
    C->>K: attempt 2
    W->>W: executes attempt 1 anyway
    W--xC: reply that nobody uses
    W->>W: executes attempt 2 as well
```

Closing the socket does not reach into your queue either. Your worker may learn of it only when it writes the reply, after the work is done. That write may appear to succeed, or fail with a "broken pipe" error. On Linux it can also raise the `SIGPIPE` signal, which kills the process unless you ignore it.

Cancellation exists only if you build it: the server must check a deadline or a cancel message and act on it. Check before expensive steps, and abandon only where no shared state is half-changed.

**A related danger.** A timeout does not tell the client whether the work happened. The server may have applied a write and been slow to reply. Retry only operations that are safe to run twice: "set x to 5" is, but "add 5 to x" is not unless the server can recognise and skip a repeat.

#### Misconception 2: "Retrying immediately improves availability"

It does when a failure is **random and isolated**, such as one dropped connection while the server has spare capacity. It does the opposite when the failure is **caused by load**, because the retry adds to the cause. In the trace, immediate retries turned 800/s into 3200/s and held goodput at zero.

Adding retries at several layers multiplies them. If a gateway, a service and a storage client each make up to 3 attempts, one user request can become $3 \times 3 \times 3 = 27$ storage attempts. Retry at one chosen layer, and pass the **remaining** time downward so lower layers can expire work too.

#### Reproduce it in your load harness

Extend the open-loop harness you built to reproduce a stall:

- Send originals on a fixed schedule, then add timeouts and retries.
- Add a switch that doubles service time for 10 s.
- Report originals, attempts, completions and goodput **separately**, every second.
- Keep measuring for at least 60 s after the switch turns off.

A closed-loop harness would hide much of the storm, since its clients stop issuing new requests while they wait.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In the trace, capacity (1000/s) exceeds new demand (800/s) after `t=20`. Why is goodput still zero? Name the two behaviours that keep it there, and the fix for each.

> [!check]- Answer & Why  
> **Abandoned work:** the server executes attempts whose callers have left, so live attempts wait behind dead ones. Fix it with deadline expiry at dequeue.
>
> **Amplification:** each timeout produces another attempt, so arrivals are 3200/s, not 800/s. Fix it with a retry budget, plus jittered backoff to prevent synchronized spikes.
>
> Comparing capacity with *original* demand misleads here. The server experiences *attempt* demand.

> [!question] 2. Apply it to a new service  
> A thumbnail service handles 200 requests/s and receives 150 originals/s. Clients time out after 1 s and immediately retry up to 4 times. The queue is unbounded. A slow disk cuts capacity to 100/s for 4 s.
>
> a. When does the first abandoned attempt occur?  
> b. Does the service recover when the disk does?  
> c. A teammate proposes a 10 s timeout and twice as many threads. Evaluate this.  
> d. Give a better design and its bound on attempt rate.

> [!check]- Answer & Why  
> **a.** The useful depth is $100 \times 1 = 100$. Backlog grows at 50/s, so requests arriving after 2 s are doomed. The first of those callers gives up at about 3 s.
>
> **b.** No. At 4 s the backlog is about 350 ($50 \times 3$, then $200 \times 1$ once retries begin). That is 1.75 s of work at 200/s, longer than the timeout. Retries keep stacking until arrivals reach $150 \times 5 = 750$/s.
>
> **c.** The longer timeout avoids *this* storm: the 4 s brownout leaves only 200 queued, a 2 s wait. It only moves the threshold, though. A brownout lasting more than 20 s crosses it again, and users now wait up to 10 s. More threads do not make a slow disk faster, and if they contend for a lock they can reduce capacity. Confirm the bottleneck before changing the thread count.
>
> **d.** Bound the queue, expire stale work at dequeue, and use jittered backoff with a 10% budget at one layer. Long-run attempts are then at most about $150 \times 1.1 = 165$/s, below the healthy 200/s. During the brownout, expiry keeps the capacity on requests that can still succeed.

### Retention Anchors

**Core primitives**

- **Goodput:** completions that arrive in time to be useful.
- **Deadline expiry:** at dequeue, discard work that cannot finish in time.
- **Retry amplification loop:** delay, timeout, retry, more delay.
- **Jittered backoff with retry budget:** spread retries out, and cap their total.

**Causal edges**

- Depth above $\mu D$ makes replies late in a first-in, first-out queue.
- Late replies create retries, raising $A$ toward $\lambda(r+1)$.
- Executing dead work spends capacity without adding goodput.
- Expiry cuts wasted work; the budget cuts excess arrivals.

**Boundary conditions**

- A client timeout does not cancel server work, and does not prove the work never happened.
- Rejecting is not free. At 0.1 ms each, 1800 rejections/s would use 18% of one core.
- A budget held separately by each client can still add up to a large burst across thousands of clients, since each may bank some retries.
- Retry only operations that are safe to repeat.

**Next:** the 100 ms timeout and 10% budget were chosen by hand. The next unit asks how a system can adjust how much work it admits as its capacity changes.
