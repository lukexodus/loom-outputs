## Chapter 6 Synthesis: Schedulers: Thread Pools, Reactors and Async Tail Latency

The chapter in one sentence: **a scheduler decides who runs next, so latency depends on how long work waits for its turn as well as how long it takes.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LOOP["Event loop: one thread, run-to-completion"]
    CPU["Long CPU burst in a handler"]
    WAIT["Blocking call in a handler"]
    HOLD["Loop thread held"]
    HOL["Head-of-line blocking: about rate x stall requests pile up"]
    TAIL["High tail latency"]

    LOOP --> HOLD
    CPU --> HOLD
    WAIT --> HOLD
    HOLD --> HOL --> TAIL

    EPOLL["Non-blocking sockets + epoll readiness"]
    PARTIAL["Partial reads and writes"]
    STATE["Per-connection state: framing, unsent tail, caps"]
    PRESS["Backpressure when a cap is reached"]
    ASYNC["async/await: saved continuation state"]
    STALE["Other tasks run at pauses, so checked facts can go stale"]

    EPOLL -->|"removes socket waits"| WAIT
    EPOLL --> PARTIAL --> STATE --> PRESS
    ASYNC -->|"stores progress for you"| STATE
    ASYNC --> STALE

    POOL["Bounded offload pool"]
    CHUNK["Chunk and yield"]
    SIZE["Size from load, then check against CPU"]
    QUEUE["The queue moves: limit it and define the full action"]

    WAIT -->|"unavoidable blocking"| POOL
    CPU -->|"spare core"| POOL
    CPU -->|"own loop, modest total demand"| CHUNK
    SIZE --> POOL --> QUEUE
    QUEUE -->|"too slow or too full"| TAIL

    MEASURE["Measure: loop lag, wall vs CPU time, pool queue wait"]
    VERIFY["Load test against a latency budget"]
    TAIL --> MEASURE --> VERIFY
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect the first when | Use or suspect the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **On-CPU stall** vs **blocked stall** | Wall time is close to CPU time | Wall time is far above CPU time | An on-CPU profile misses the wait |
| **Non-blocking I/O** vs **offload pool** | The descriptor supports readiness, such as a socket | The call blocks and you cannot change it | A regular file stalls the loop despite `epoll` |
| **Offload pool** vs **chunking** | A call blocks, or CPU work has a spare core | The loop is your own code and total demand is modest | Chunking cannot split one blocking call |
| **`async/await`** vs **worker thread** | The wait can give the loop thread back | Work would otherwise keep or block that thread | Adding `async` changes the syntax but the stall remains |
| **Readiness event** vs **call result** | The event tells you it is worth trying | The return value tells you what happened | You assume a full message arrived or was sent |
| **`EAGAIN`** vs **`recv` returning 0** | Nothing available now: keep the connection | The peer finished sending: handle end of stream | You drop healthy clients or spin on closed ones |
| **Level-triggered** vs **edge-triggered** | You want repeat reports while data remains | You will drain to `EAGAIN` or track unfinished work | Data sits unread with no new event |
| **$N_{\text{load}}$** vs **$N_{\text{cpu}}$** | Estimating workers needed for the arrival rate | Estimating how many workers the cores can support | More threads are added to a CPU limit |
| **Longer queue** vs **more capacity** | Absorbing a short burst | Arrivals exceed completions for a long time | Rejections become long waits |
| **Loop lag** vs **pool queue wait** | Ready events are waiting for the loop | Submitted jobs are waiting for a worker | A healthy loop hides an overloaded pool |

Here $N_{\text{load}} = \lambda S / U_w$ and $N_{\text{cpu}} = P \cdot U_{cpu}(1 + B/C)$. $\lambda$ is arrivals per second, $S$ is service time, $U_w$ and $U_{cpu}$ are target utilizations, $P$ is cores, and $B$ and $C$ are blocked and CPU time per job.

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The quiet server with a loud tail  
> A single event loop serves 500 fast requests per second, each using 0.2 ms of CPU. A rare route arrives once per second. Its handler takes 40 ms of wall time but only 2 ms of CPU. Average CPU is about 10%, and p99 is bad.
>
> 1. Does the low CPU figure clear the loop of blame?
> 2. About how many fast requests arrive during one stall?
> 3. What evidence do you collect next?

> [!check]- Answer & Why
>
> 1. **No.** The loop cannot serve others while it is blocked, even though it uses no CPU. It is held for about $500 \times 0.2 + 40 = 140$ ms each second, not 100 ms.
> 2. $\lambda \times \text{stall} = 500 \times 0.040 = 20$ requests. The loop is stalled $1 \times 0.040 = 4\%$ of the time, so about 4% of fast requests arrive behind a stall. That is more than 1%, so p99 is at risk. With evenly spread arrivals, and ignoring the short drain afterwards, p99 waiting is roughly **30 ms**.
> 3. Wall time is far above CPU time, so look for a **wait**: syscall or off-CPU evidence.
>
> If it is a blocking file read, move it to a bounded offload pool. Then rerun the same load. The diagnosis is finished only if the tail improves by the expected amount.

> [!question] Problem 2: The loop is healthy, the users are not  
> You moved a blocking call into an offload pool. Loop lag is now 1 ms, but requests are slow and some are rejected.
>
> Jobs arrive at 200 per second. Each needs 2 ms of CPU and 38 ms blocked. The pool may use 2 cores, with $U_{cpu}=0.7$ and $U_w=0.8$. The queue holds 50 jobs. The downstream service allows only 6 calls at once.
>
> Size the pool from the formulas, then explain what actually happens.

> [!check]- Answer & Why
>
> - $S = 40$ ms, so $N_{\text{load}} = 200 \times 0.040 / 0.8 = 10$.
> - $N_{\text{cpu}} = 2 \times 0.7 \times (1 + 38/2) = 28$.
>
> CPU allows 10 workers, but **the downstream limit does not**. Six calls of 40 ms each complete at most $6 / 0.040 = 150$ jobs per second.
>
> Arrivals exceed this by 50 per second, so an empty queue of 50 fills in about 1 s. After that, jobs are rejected. An admitted job behind a full queue waits about $50/150 \approx 0.33$ s.
>
> More workers or a longer queue will not fix this. Raise the downstream limit, reduce calls, or accept less load. Keep the queue short enough for the latency budget, and reject quickly when it is full. The loop must never wait for room.

> [!question] Problem 3: Three bugs, one server  
> A reactor uses level-triggered `epoll` and a length-prefixed protocol. Each read event does one `recv`, handles the first frame, and calls `send`, checking only for -1.
>
> - A client sends three requests together, gets one reply, and waits forever.
> - Large replies are sometimes cut short.
> - CPU sits at 100% while all clients are idle. `EPOLLOUT` is enabled at accept time.
>
> Explain each symptom. Then find the user-space buffer ceiling for 10,000 connections, each capped at 64 KiB of input and 256 KiB of output.

> [!check]- Answer & Why
>
| Symptom | Cause | Fix |
| --- | --- | --- |
| One reply, then silence | All three frames were read into `in`, and two were left there. No socket event announces bytes already in your buffer. | Handle every complete frame and keep any partial tail. If you stop early, schedule a resume. |
| Cut replies | A short `send` succeeded, and the remainder was lost. | Save the unsent tail, enable `EPOLLOUT`, and continue later. |
| Idle CPU at 100% | An idle socket is usually writable, so `epoll_wait` keeps returning. | Enable `EPOLLOUT` only while output is pending. |
>
> Memory ceiling: $10{,}000 \times (64 + 256)$ KiB $\approx$ **3.05 GiB**. Kernel socket buffers and other objects are extra.
>
> When output is full, apply a stated action, such as pausing input or closing the slow client. Resume input when there is space again.

> [!question] Problem 4: It passed every single-user test  
> This runs on one event loop. `run_in_pool` has an unbounded queue and calls a blocking vendor library. Assume tasks are never cancelled.
>
> 
>
```python
async def handle_report(conn, user):
    if quota[user] > 0:
        report = await run_in_pool(fetch_report, user)
        quota[user] -= 1
        conn.queue_reply(report)
```
>
> Find three problems that appear under concurrency or overload, and repair them.

> [!check]- Answer & Why
>
> 1. **Stale check:** with a quota of 1, two tasks can both pass the check before either subtracts.
> 2. **Unbounded waiting:** jobs can pile up without limit.
> 3. **Outdated connection:** the client may close, and its slot may be reused, before the result returns.
>
> 
>
```python
async def handle_report(conn, user):
    global in_flight
    if quota[user] <= 0:
        conn.queue_reply(NO_QUOTA)
        return
    if in_flight >= MAX_IN_FLIGHT:
        conn.queue_reply(BUSY)
        return

    quota[user] -= 1              # reserve before pausing
    in_flight += 1
    generation = conn.generation
    try:
        report = await run_in_pool(fetch_report, user)
    except Exception:
        quota[user] += 1          # refund a failed job
        raise
    finally:
        in_flight -= 1

    if conn.generation != generation:
        return                    # never reply to a reused slot
    conn.queue_reply(report)      # must itself respect the output cap
```
>
> No lock is needed for the check and reservation **here**, because only the loop touches these values and there is no `await` between them.

### Novel Transfer Challenge

> [!question] The toll gantry  
> A toll-road controller receives plate readings from cameras over long-lived TCP connections. One event loop replies with a charge decision. The target is **p99 under 50 ms** on a 2-core machine.
>
> - Normal load is 800 readings per second, each using 0.5 ms of CPU.
> - Every 5 s, the loop computes traffic statistics from its own in-memory table. This takes 120 ms of CPU.
> - Each reading is written synchronously to an audit file. Writes are usually tiny, but about once a minute one blocks for 200 ms.
> - After a network outage, one camera sends 5,000 saved readings at once. The handler reads and processes until `EAGAIN`.
>
> 1. Which of these threatens the target, and by how much?
> 2. Redesign the server.
> 3. How would you prove that it works?

> [!check]- Answer & Why  
> **1. Diagnosis**
>
> Total CPU demand is well below one core: about 0.40 for readings plus 0.024 for statistics, plus a little for logging. The problem is long holds.
>
| Source | Estimate | Meaning |
| --- | --- | --- |
| Statistics | Stalled $0.12/5 = 2.4\%$ of the time; about 96 arrivals per stall | Readings in the first 70 ms of a stall wait over 50 ms. That is $70/5000 = 1.4\%$, so **the target fails from this alone**. |
| Audit write | Stalled $0.2/60 \approx 0.33\%$; about 160 arrivals per stall | By itself it may not move p99, but it badly affects the worst cases and adds to the other delays. |
| Camera burst | $5000 \times 0.5$ ms $= 2.5$ s of work | If it is all available together, one handler can hold every other camera for seconds. |
>
> **2. Redesign**
>
> - **Statistics:** split into slices of about 2 ms and let ready events run between them. The table can now change between slices, so take a consistent snapshot or explicitly accept approximate figures. The snapshot's own copy time must be short. A spare-core worker with a copy of the data is another option.
> - **Audit file:** use one writer thread with a bounded queue, which also keeps records in order. A 200 ms stall collects about 160 records, so a cap of 1,000 gives headroom. Decide what happens when it is full. For required audit records, refuse new readings or enter a defined fail-safe mode instead of silently dropping them. If a reply requires the record to be durable first, send it only after the writer confirms that, and include this wait in the budget.
> - **Camera burst:** process a fixed number of frames per connection per turn, for example 4 (about 2 ms). Keep a ready list so that leftover buffered or unread data is resumed even without a new event. When the input buffer is full, stop reading so TCP slows the sender.
>
> **3. Proof**
>
> - Load test at 800 readings per second, with the statistics job, injected 200 ms disk stalls and a 5,000-reading replay.
> - Time each request from **when it was due**, so waiting is not hidden.
> - State the budget with route, percentile, load and allowed rejections. Judge replayed old readings by a separate, stated rule.
> - Watch loop lag, audit queue depth and wait, and memory. The estimates above only screen for trouble. The load test decides.
