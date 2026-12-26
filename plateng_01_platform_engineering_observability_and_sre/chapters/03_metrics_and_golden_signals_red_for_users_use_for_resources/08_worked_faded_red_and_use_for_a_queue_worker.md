## Worked → Faded: RED and USE for a Queue Worker

### Advance Organizer

**Goal.** You will study a fully instrumented web request handler, complete the metrics code for a queue worker, then instrument a database connection pool on your own. To **instrument** code means to add lines that record numbers while it runs.

**What you are building on:**

- **Labels and cardinality (ch03.it03):** every distinct combination of label values creates its own time series, so unlimited values create unlimited series.
- **Golden signals (ch03.it07):** latency, traffic, errors and saturation should each answer a question on a dashboard.
- **Queues and backpressure (ch00.it03):** a queue absorbs bursts, and a bounded queue pushes back on the producer when full.

**When this procedure applies.** Use it for any code that receives work and depends on something limited.

| You are looking at | Method | Ask |
| --- | --- | --- |
| Work someone is waiting for (requests, jobs) | **RED** | **R**ate, **E**rrors, **D**uration |
| Something limited that the work needs (workers, connections) | **USE** | **U**tilization, **S**aturation, **E**rrors |

**The procedure:**

1. List the units of work and the limited resources.
2. Choose the **instrumentation points**: the exact places in the code where a metric is updated, such as where work starts, waits, gets a resource and ends.
3. Make a **bounded label choice**: use only labels whose possible values you can list in advance.
4. Check that every way out of the code, including failure, is recorded.

> [!question] Entry Prediction  
> A team alerts when **queue depth** (the number of messages waiting) exceeds 500.
>
> - Queue A holds 900 messages. Its workers finish 300 per second.
> - Queue B holds 30 messages. Its workers finish 1 every 20 seconds.
>
> Which queue triggers the alert? In which queue does a newly arriving message wait longer?

> [!check]- Answer & Why  
> Only **A** triggers the alert, but **B** is far later.
>
> Assuming first-in, first-out order and a steady finishing rate, the wait is roughly depth divided by that rate:
>
> $$
> \text{A: } \frac{900}{300} = 3\text{ s} \qquad \text{B: } \frac{30}{0.05} = 600\text{ s}
> $$
>
> Depth is a **count**. Lateness is a **time**. You cannot turn one into the other without knowing how fast the queue is draining.

### Conceptual Why + Worked Example

#### The failure that motivates the code

A checkout service slows down. The machine's CPU (processor) sits at 20%, so the team concludes there is spare capacity. Customers still see slow pages and some errors.

Each checkout calls a fraud checker, and the code allows only 8 such calls at once. The other requests stand in line. Waiting uses almost no CPU, so CPU utilization says little about how long the slowest requests take. You have to measure the thing they are waiting for.

The handler below (the function that answers one request) measures both the requests (RED) and the 8 slots (USE). A **semaphore** is the tool that enforces the limit: it hands out a fixed number of permits and makes everyone else wait.

The code uses the Python `prometheus_client` style. A **counter** only goes up, a **gauge** goes up and down, and a **histogram** sorts measurements into buckets.

#### Complete worked example

```python
import threading, time
from prometheus_client import Counter, Gauge, Histogram

# RED: the work users wait for
REQUESTS = Counter("http_requests_total", "Finished requests", ["route", "outcome"])
DURATION = Histogram("http_request_duration_seconds", "Time in handler",
                     ["route", "outcome"], buckets=[0.1, 0.25, 0.5, 1, 2.5, 5])

# USE: the limited resource
SLOTS = threading.BoundedSemaphore(8)
SLOTS_TOTAL   = Gauge("fraud_slots", "Configured slots")
SLOTS_BUSY    = Gauge("fraud_slots_busy", "Slots in use")
SLOTS_WAITING = Gauge("fraud_slot_waiters", "Requests waiting for a slot")
SLOT_WAIT     = Histogram("fraud_slot_wait_seconds", "Time waiting for a slot",
                          buckets=[0.01, 0.1, 0.5, 1, 2])
SLOT_TIMEOUTS = Counter("fraud_slot_timeouts_total", "Gave up waiting")
SLOTS_TOTAL.set(8)

def classify(status):
    if status >= 500: return "server_error"
    if status >= 400: return "client_error"
    return "ok"

def handle_checkout(request):
    start = time.monotonic()                    # P1: work starts
    outcome = "server_error"                    # assume failure until proven otherwise
    try:
        response = checkout(request)
        outcome = classify(response.status)
        return response
    finally:                                    # P5: runs on return AND on exception
        REQUESTS.labels("/checkout", outcome).inc()
        DURATION.labels("/checkout", outcome).observe(time.monotonic() - start)

def checkout(request):
    SLOTS_WAITING.inc()                         # P2: waiting starts
    wait_start = time.monotonic()
    got_slot = SLOTS.acquire(timeout=1.0)
    SLOTS_WAITING.dec()                         # P3: waiting ends
    SLOT_WAIT.observe(time.monotonic() - wait_start)
    if not got_slot:
        SLOT_TIMEOUTS.inc()
        return Response(status=503)

    SLOTS_BUSY.inc()
    try:
        return fraud_check_then_save(request)   # application code
    finally:                                    # P4: always give the slot back
        SLOTS_BUSY.dec()
        SLOTS.release()
```

`time.monotonic()` works like a stopwatch: it never jumps when the computer's clock is corrected.

#### Why each point is where it is

| Choice | Causal reason |
| --- | --- |
| Start timing at P1, before any waiting | The user's wait includes time in line. |
| Start with `server_error` | An unexpected exception skips the classify line but is still counted as a failure. |
| Record in `finally` | If only successful returns were counted, crashes would disappear from the error ratio. |
| Label duration by `outcome` | Fast failures would otherwise pull the percentiles down and hide slow successes. |
| Observe slot wait **before** checking `got_slot` | The longest waits are the ones that time out. Skipping them would hide the worst cases. |
| Release in `finally` | A failed fraud check must not leave a slot, or the gauge, stuck as busy. |

#### Why the labels are bounded

`route` is the fixed text `/checkout`, and `outcome` has 3 values. For routes with IDs, use the pattern `/orders/{id}`, never the actual path `/orders/81723`.

The test is: **can I write the full list of values now?** User IDs and request IDs fail this test, so they belong in the wide event for that request, not in a metric label.

#### Reading the result

Two counter readings taken 60 seconds apart show `ok` rising by 1,140 and `server_error` by 60.

| Signal | Calculation | Meaning |
| --- | --- | --- |
| Rate | $1200 / 60 = 20$ per second | Traffic |
| Errors | $60 / 1200 = 5\%$ | Users are failing |
| Duration | p95 of `ok` requests = 1.2 s (from buckets) | Users are waiting |
| Utilization | $8 / 8 = 100\%$ | Every slot is busy |
| Saturation | 14 requests waiting | A line has formed |
| Resource errors | slot timeouts rising | Some give up |

If each fraud check takes 0.4 s, 8 slots can finish $8 / 0.4 = 20$ per second. A line of 14 then means about $14 / 20 = 0.7$ s of waiting, while CPU still reads 20%.

#### Carrying the pattern to a queue

A **worker** is a program that takes messages from a queue and processes them. It **acknowledges** a message (tells the queue it is done) so the queue can delete it. Here nobody holds a web page open, but someone is still waiting, for example for a password-reset email.

Two new measurements describe that wait:

- **Queue depth:** how many messages are waiting.
- **Oldest-message age:** how long the longest-waiting message has been there.

```mermaid
flowchart LR
    P["Producer<br/>stamps enqueued_at<br/>counts rejected publishes"] --> Q["Queue<br/>depth<br/>oldest-message age"]
    Q -->|pickup: record wait time| W["Worker slots<br/>busy vs total"]
    W -->|finish: rate, errors, duration| D["Email provider"]
    W -->|failure: retry| Q
```

Read age **from the queue itself**. Wait time recorded at pickup only describes messages that were picked up. If the workers hang, no new pickups happen and that histogram goes quiet, which is a silent failure. The oldest message keeps getting older, so the age gauge keeps climbing.

### Faded Example

Four threads each run `work_one()` in a loop. The queue offers `depth()`, `oldest_enqueued_at()` (returns a timestamp, or `None` if empty), `receive()`, `ack()` and `retry()`. The producer stamps each message with `enqueued_at` using `time.time()`, the ordinary wall-clock time.

Fill in blanks A, B and C before opening the answer.

```python
JOB_TYPES = {"receipt", "password_reset", "digest"}

PROCESSED = Counter("jobs_processed_total", "Finished attempts", ["job_type", "outcome"])
PROCESS_TIME = Histogram("job_duration_seconds", "Processing time", ["job_type", "outcome"])
WAIT_TIME = Histogram("job_wait_seconds", "Enqueue to pickup", ["job_type"],
                      buckets=[0.1, 1, 10, 60, 300, 1800])
DEPTH = Gauge("queue_depth", "Messages waiting")
OLDEST_AGE = Gauge("queue_oldest_age_seconds", "Age of oldest waiting message")
SLOTS_TOTAL = Gauge("worker_slots", "Configured worker threads")
BUSY = Gauge("worker_slots_busy", "Threads processing a message")

SLOTS_TOTAL.set(4)
DEPTH.set_function(queue.depth)        # called each time metrics are read

def oldest_age():
    ts = queue.oldest_enqueued_at()
    # ___ BLANK A: return the age, including the empty case ___

OLDEST_AGE.set_function(oldest_age)

def work_one():
    msg = queue.receive()              # waits until a message arrives
    job_type = msg.type if msg.type in JOB_TYPES else "other"
    # ___ BLANK B: record how long this message waited ___
    BUSY.inc()
    start = time.monotonic()
    outcome = "error"
    try:
        send_email(msg)
        queue.ack(msg)
        outcome = "ok"
    except Exception as exc:
        log_job_failure(msg, exc)      # wide event: message ID, user ID, attempt
        queue.retry(msg)
    finally:
        pass  # ___ BLANK C: replace this line ___
```

> [!question] Faded Steps A, B, C
>
> 1. Which clock do A and B need, and why is it different from the one that times processing?
> 2. What must C record so that both RED and USE stay correct when `send_email` fails?
> 3. Why is `job_type` passed through an `"other"` check?

> [!check]- Answer & Why
>
> 
>
```python
# A
return 0 if ts is None else time.time() - ts

# B
WAIT_TIME.labels(job_type).observe(time.time() - msg.enqueued_at)

# C
BUSY.dec()
PROCESSED.labels(job_type, outcome).inc()
PROCESS_TIME.labels(job_type, outcome).observe(time.monotonic() - start)
```
>
> 1. A and B compare against a timestamp written by **another machine**, so both sides must use wall-clock time. A monotonic clock reading only means something on the machine that took it. Processing starts and ends in one process, so `monotonic()` is right there.
> 2. C frees the busy count, counts the attempt and records its duration. In `finally`, this happens on success and failure alike. Without `BUSY.dec()`, utilization would creep upward forever.
> 3. It guarantees at most 4 values even if a producer sends an unexpected type. That is a bounded label choice enforced by code.
>
> An empty queue has age 0 because nobody is waiting. This is different from being unable to read the queue, covered below.

**What this gives you.** RED comes from `PROCESSED` and `PROCESS_TIME`. Worker utilization is busy divided by total. Depth, oldest age and wait time show saturation.

One error signal lives on the producer side. A bounded queue rejects publishes when full, so count those rejections where `publish` is called. The worker never sees a message that did not get in.

### Boundary Conditions & Failure Modes

| Situation | How the numbers mislead | What to do |
| --- | --- | --- |
| Retry re-publishes with a new `enqueued_at` | Age resets, so old work looks fresh | Keep the original timestamp across retries |
| Many retries | Rate counts **attempts**, so it can rise while useful work falls | Compare with arriving messages; check attempt numbers in events |
| One message always fails and returns | Depth stays flat while oldest age climbs | Alert on age; find the message ID in failure events |
| Several worker instances read one shared queue | Summing depth counts the same messages repeatedly | Take the maximum for depth and age; sum busy and total slots |
| The queue cannot be read | Returning 0 looks healthy | Return `float("nan")` (no valid number) and count the read failure |
| The whole worker process dies | Its gauges stop arriving, including age | Get age from the queue server or a separate monitor, and alert on missing data |
| Machine clocks disagree | Ages are off, sometimes negative | Keep clocks synchronized; distrust sub-second differences across machines |
| Messages deliberately delayed until later | Age includes planned waiting | Measure from when the message became eligible to run |

Queue products also differ on whether a message that is picked up but not yet acknowledged counts toward depth or age. Check the definition for the one you use.

A gauge is also only a snapshot. A line that forms and clears between two readings will not appear in it, though the wait-time histogram will still record the delay.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: instrument a connection pool  
> A **connection pool** is a fixed set of open database connections that code borrows and returns. This pool has `size = 10`. `pool.acquire(timeout=2)` returns a connection or raises `PoolTimeout`. `query_fn(conn)` may raise `ConnectionLost`. `pool.release(conn)` returns the connection.
>
> Without scrolling up, write `with_connection(pool, query_fn)` with USE metrics. Then name the reading that would tell you the pool is making callers wait.

> [!check]- Answer & Why
>
> 
>
```python
POOL_SIZE = Gauge("db_pool_connections", "Configured connections")
IN_USE = Gauge("db_pool_in_use", "Borrowed connections")
WAITERS = Gauge("db_pool_waiters", "Callers inside acquire")
ACQUIRE_WAIT = Histogram("db_pool_acquire_wait_seconds", "Time to get a connection",
                         buckets=[0.001, 0.01, 0.1, 0.5, 1, 2])
POOL_ERRORS = Counter("db_pool_errors_total", "Pool failures", ["kind"])
POOL_SIZE.set(10)

def with_connection(pool, query_fn):
    WAITERS.inc()
    start = time.monotonic()
    try:
        conn = pool.acquire(timeout=2)
    except PoolTimeout:
        POOL_ERRORS.labels("acquire_timeout").inc()
        raise
    finally:
        WAITERS.dec()
        ACQUIRE_WAIT.observe(time.monotonic() - start)

    IN_USE.inc()
    try:
        return query_fn(conn)
    except ConnectionLost:
        POOL_ERRORS.labels("connection_lost").inc()
        raise
    finally:
        IN_USE.dec()
        pool.release(conn)
```
>
> **Check your version:**
>
> - Utilization is in-use divided by size.
> - Saturation is waiters plus acquire wait. Waiters above zero, or rising wait percentiles, show callers being held up. 100% in use alone does not show a line.
> - Timeouts are counted and their wait is still recorded.
> - The connection is released even when the query fails.
> - `kind` has exactly two values. SQL text and user IDs are not labels.

> [!question] Transfer: a build system  
> Developers push code, and each build job waits for a **runner** (a machine that executes builds). Runner types are `linux`, `windows` and `gpu`.
>
> Across all runners, the dashboard shows 12 of 20 busy, 6 jobs waiting, oldest waiting job 50 minutes, and 4 jobs finishing per minute. A teammate says, "Only 6 waiting and 8 runners free, so we are fine." The team also proposes these labels: `runner_type`, `result` (success, failure, cancelled), `branch`, `commit_id`.
>
> (a) What is wrong with the teammate's reasoning? (b) State a mechanism hypothesis and an observation that would disprove it. (c) Which labels do you keep?

> [!check]- Answer & Why  
> **(a)** At 4 jobs per minute, 6 eligible jobs should clear in about 1.5 minutes. One has waited 50, so at least some work is not moving. A small depth does not show that the work is on time.
>
> **(b)** One hypothesis: the old jobs need a runner type that has none available, for example all `gpu` runners are offline, while free runners of other types cannot take them. The fleet-wide total would hide that failing subset. Split waiting count, oldest age and busy and total runners by `runner_type`.
>
> The hypothesis is disproved if the old jobs belong to a type that has free, healthy runners. You would then examine how jobs are assigned to runners.
>
> **(c)** Keep `runner_type` and `result`, giving at most $3 \times 3 = 9$ series for a finished-jobs counter. Put `branch` and `commit_id` in the job's wide event, because new values appear without limit.

### Retention Anchors

**Decision triggers**

- Someone is waiting for work to finish: measure **RED**.
- Work needs a limited thing: measure **USE** on that thing.
- There is a queue: record **depth, oldest-message age and wait time**.
- You want to add a label: **list its values first**.

**Invariants**

- Every path out is recorded, especially failures and timeouts.
- Every increase of a busy or waiting gauge has a matching decrease.
- Depth is a count; age is a time.

**Common error traps**

- "The queue is short, so work is on time."
- "CPU is low, so requests are not waiting."
- Counting only successes.
- Reporting 0 when you could not take the measurement.
- Putting request, user or job IDs in metric labels.
