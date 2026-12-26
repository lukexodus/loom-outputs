## Worked Cases: Liveness and Readiness Probe Contracts

*How to read this unit: statements about Kubernetes behaviour carry citations. The services, numbers and timelines are invented teaching cases, calculated with a simplified timing model. They are not recorded incidents.*

### Advance Organizer

**Where you are.** This is Chapter 0, operational prerequisites. You can already measure slow requests and count failed ones. Now you will write the two small checks that let a machine act on a broken program without waking a person.

**What you need first.**

| You already know | Why it matters here |
| --- | --- |
| Request, response, latency | A health check is a request with a deadline |
| Percentile (p99 is the value that 99% of sorted latencies are at or below) | It shows how often a check might miss that deadline |
| Success ratio and error budget | They price the damage of a bad check |
| Bounded queue, arrival rate, service rate | A full queue is one reason to stop sending work |

**Four new everyday words**, needed before the new concepts:

- A **status code** is a number on a web response. Here, `200` means "yes" and `503` means "no, not now".
- A **thread** is a separate line of execution inside one program. One thread can be stuck while another keeps answering.
- A **router** (often called a load balancer) hands each incoming request to one running copy of your program.
- An **orchestrator** is a program that runs those copies and acts when they fail. Kubernetes is the one used in the examples.

**The problem solved.** A program can be running and still be useless. You need a way to say *stop sending me work* and a different way to say *restart me*.

> [!question] Entry Prediction  
> Three copies of your program share one database (a separate program that stores data). Each copy has a check that answers "no" when the database is unreachable, and the orchestrator **restarts** a copy that keeps answering "no". The database goes down for one minute. What happens?
>
> A. The restarts repair the problem.  
> B. Nothing happens until the database returns.  
> C. All three copies are restarted, and the database is still down.
>
> Choose one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **C.** All three ask about the same database, so all three answer "no" together. A restart replaces your program. It does nothing to the database. You lose whatever the copies were doing and gain no repair.

### Concrete-to-Abstract Model

#### Step 1: a case with no checks

A ticket service runs as three copies, A, B and C. Each copy accepts requests into a bounded queue, and one **worker** thread takes jobs out and saves them to the database.

At second 12, B's worker gets permanently stuck. The program is still running.

- The router knows nothing, so it keeps sending B a third of the traffic.
- B's queue fills. Those requests never succeed.
- The orchestrator sees a running program, so it restarts nothing.

#### Step 2: instance and health endpoint

We need names for these things before we can attach actions to them.

- A **service instance** is one running copy of a service. A, B and C are three instances.
- A **health endpoint** is an address on an instance that answers a yes/no question about its condition, such as `/ready`.

The orchestrator calls the endpoint repeatedly. Each call is a **probe**. In Kubernetes, a status code from 200 up to 399 counts as success and any other code as failure. [kubernetes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/)

#### Step 3: two questions, two actions

| Probe | Question | What repeated failure does |
| --- | --- | --- |
| **Readiness** | "Should new requests come to me now?" | Stop sending traffic |
| **Liveness** | "Am I broken in a way that a restart fixes?" | Restart |

In Kubernetes, failing liveness beyond the configured tolerance makes the node's agent (the kubelet) restart the container, which is the packaged running program. A failed readiness state instead removes the instance's network address from the lists that Services use to route traffic. The program keeps running. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

```mermaid
stateDiagram-v2
    state "Running and receiving requests" as In
    state "Running but receiving none" as Out
    state "Being restarted" as Re
    In --> Out: readiness fails N times in a row
    Out --> In: readiness succeeds
    In --> Re: liveness fails N times in a row
    Out --> Re: liveness fails N times in a row
    Re --> Out: new process starts
```

> [!question] Checkpoint 1  
> If B's program had **crashed** (exited) instead of getting stuck, would you need a liveness probe to get it restarted?

> [!check]- Answer & Why  
> Not necessarily. When the process crashes by itself, the kubelet can already act according to the configured restart policy. Liveness matters for the case where the program is still there but cannot make progress. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

#### Step 4: period, timeout and failure threshold

One bad answer might be a blip, so three settings control when action happens.

| Setting | Meaning | Kubernetes default |
| --- | --- | --- |
| **Period** (`periodSeconds`) | How often to probe | 10 s |
| **Timeout** (`timeoutSeconds`) | How long to wait for an answer | 1 s |
| **Failure threshold** (`failureThreshold`) | Failures in a row before acting | 3 [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)[kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) |

One success is enough to recover by default, because the success threshold defaults to 1. [kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

The link to percentiles: if your health endpoint's p99 latency is 1.2 s and the timeout is 1 s, then more than 1 in 100 probes will fail.

**The timing model used in every trace below:**

1. Probes start exactly at 0, P, 2P and so on, where P is the period.
2. A `503` fails immediately. Silence fails when the timeout expires.
3. N failures in a row trigger the action. A success resets the count to zero.
4. The action takes effect instantly.

Real systems have scheduling variation and take time to update routing and restart programs, so treat these times as estimates.

With threshold $N$ and timeout $W$, the delay from "condition begins" to "action" in this model is at most

$$
N \times P + W
$$

Use $W = 0$ when the endpoint replies `503` at once.

#### The invariant

> **Readiness decides who gets requests. Liveness decides who gets restarted. Put a condition in liveness only if restarting this instance would fix it.**

Kubernetes documentation gives a matching caution: liveness should indicate only unrecoverable application failure, such as a deadlock (parts of a program waiting on each other forever). [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: write both handlers

A **handler** is the code that runs when an endpoint is called.

A tempting liveness handler is `return 200`. It would miss B's failure, because the thread answering probes is not the stuck worker. We need evidence that the worker is moving, so the worker records a **heartbeat**: the time it last went round its loop.

```python
import threading, time
from queue import Queue, Empty
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

work = Queue(maxsize=500)        # bounded queue
last_beat = time.monotonic()     # a clock that only moves forward
STALL_LIMIT = 4                  # seconds without progress = stuck

def handle(job):
    time.sleep(0.01)             # stands in for the database write

def worker():
    global last_beat
    while True:
        last_beat = time.monotonic()
        try:
            job = work.get(timeout=1)   # wake up even when idle
        except Empty:
            continue
        handle(job)

def worker_is_moving():
    return time.monotonic() - last_beat < STALL_LIMIT

def live():
    return 200 if worker_is_moving() else 503

def ready():
    if not worker_is_moving():
        return 503
    if work.full():
        return 503
    return 200

class Health(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/live":
            self.send_response(live())
        elif self.path == "/ready":
            self.send_response(ready())
        else:
            self.send_response(404)
        self.end_headers()

threading.Thread(target=worker, daemon=True).start()
ThreadingHTTPServer(("", 8080), Health).serve_forever()
```

The code that accepts user requests and adds them to `work` is left out.

**Why each line of reasoning holds:**

- `work.get(timeout=1)` lets an idle worker keep beating, so "no work" is not mistaken for "stuck".
- `live()` checks only the worker. A restart creates a new worker, so a restart can fix this.
- `ready()` also checks for a full queue. A full queue means "send work elsewhere", not "restart me".
- Neither handler asks about the database.
- **Condition to keep true:** `handle(job)` must always return quickly, whether it succeeds or fails. If it could wait forever on the database, a database outage would stop the heartbeat and trigger restarts.

To try it, save it as `ticket.py`, run `python ticket.py`, then in a second terminal run `curl -i http://localhost:8080/live`. The `curl` command sends a request and `-i` shows the status code.

#### Worked example, part 2: predict probe by probe

Settings for this service:

```yaml
readinessProbe:
  httpGet: {path: /ready, port: 8080}
  periodSeconds: 5
  timeoutSeconds: 1
  failureThreshold: 2
livenessProbe:
  httpGet: {path: /live, port: 8080}
  periodSeconds: 10
  timeoutSeconds: 1
  failureThreshold: 3
```

B's worker records its last heartbeat at t = 12. The heartbeat is 4 s old at t = 16, so any probe after that gets `503`.

| Time (s) | Heartbeat age | Readiness | Liveness |
| --- | --- | --- | --- |
| 10 | fresh | pass | pass |
| 15 | 3 s | pass | not probed |
| 20 | 8 s | fail 1 | fail 1 |
| 25 | 13 s | fail 2, **removed from traffic** | not probed |
| 30 | 18 s | still failing | fail 2 |
| 40 | 28 s | still failing | fail 3, **restart** |
| 45 | new process | pass, **traffic returns** | not probed |

This assumes the new process is up by t = 45.

**Check against the bound.** Add the 4 s stall limit to $N \times P$. Readiness gives at most $4 + 2 \times 5 = 14$ s, and the trace took 13 s. Liveness gives at most $4 + 3 \times 10 = 34$ s, and the trace took 28 s.

**Price it.** Suppose 300 requests arrive each second, split equally, and the error budget window holds 10,000,000 requests at a 99.9% target.

- Budget: $(1 - 0.999) \times 10{,}000{,}000 = 10{,}000$ failures.
- Damage with probes: $100 \times 13 = 1{,}300$ failures, which is 13% of the budget.
- With no probes: B fails 100 requests each second, so the whole budget is gone in 100 s.

> [!question] Checkpoint 2  
> Change one thing: at t = 12 the **whole program** freezes, so probes get no reply at all. When is B removed, and when is it restarted?

> [!check]- Answer & Why  
> Each failure is now counted 1 s after its probe starts, because that is when the timeout expires.
>
> - Readiness: probes at 15 and 20 are counted at 16 and 21, so B is **removed at t = 21**.
> - Liveness: probes at 20, 30 and 40 are counted at 21, 31 and 41, so B is **restarted at t = 41**.
>
> The stall limit plays no part, because no code is running to apply it.

> [!question] Checkpoint 3  
> Readiness already removed B at t = 25. Why still have liveness?

> [!check]- Answer & Why  
> Removal protects users but repairs nothing. B stays stuck, and A and C now take 150 requests per second each instead of 100. If their service rate is below 150, their queues grow. The restart brings the lost capacity back.

Move on when you can explain, without looking, why B was removed before it was restarted.

#### Misconception repair 1: "Liveness should fail when the database is down"

Here is the bad design with default settings, on all three instances. The database is down from t = 5 to t = 65.

| Time (s) | What each instance does |
| --- | --- |
| 10, 20 | liveness fails (count 1, then 2) |
| 30 | count 3, **all three restart**, queued jobs are lost |
| 40, 50 | new processes fail (count 1, then 2) |
| 60 | count 3, **all three restart again** |
| 70 | database is back, probes pass |

That is six restarts and zero repairs. It also takes down any request that never needed the database. The Kubernetes documentation warns that badly implemented liveness probes can cause cascading failures, meaning failures that spread. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

**Replacement rule:** the database is not something a restart of your instance can fix, so it stays out of liveness.

**What about readiness?** That is a design choice:

- If *no* request can succeed without the database, readiness may check it.
- If some requests still work, leave it out so those requests keep being served.
- If all instances share the database and check it, they all leave traffic **together**. Nobody is left to receive requests.

#### Misconception repair 2: "Liveness and readiness can safely share one check"

Suppose both probes call `ready()` with default settings. A burst of traffic keeps B's queue full at the probes at t = 20, 30 and 40.

At t = 40, B is removed from traffic **and restarted**. It was working, only busy. Its 500 queued jobs are lost, which is another 5% of the budget above, and A and C receive B's share.

| Condition | Stop traffic? | Restart? |
| --- | --- | --- |
| Worker stuck | Yes | Yes |
| Queue full | Yes | No |
| Database down, nothing works without it | Your choice | No |
| Required startup data still loading | Yes | No |

The answers differ across the columns, so one yes/no check cannot express them all. Readiness is meant for cases such as recovering from temporary faults or overloads. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

**The nuance.** Kubernetes documentation describes a common pattern that reuses one cheap endpoint for both probes, with a higher failure threshold for liveness. That is reasonable only if every condition that can fail the endpoint is one where a restart is acceptable. A higher threshold delays a wrong restart but does not prevent it. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

#### Faded practice: a quote service

Each instance of a new service:

- answers price quotes from a price list it loads at startup;
- puts "email this quote" jobs into a queue of size 100, handled by one worker with a heartbeat;
- records sent emails in a database. Quotes themselves do not need the database.

> [!question] Fill the blanks
>
> 
>
```python
def live():
    return 200 if ________ else 503

def ready():
    if ________:        # can it quote at all?
        return 503
    if ________:        # is progress happening?
        return 503
    if ________:        # is there room?
        return 503
    return 200
```
>
> Use `price_list_loaded`, `worker_is_moving()` and `work.full()`.

> [!check]- Answer & Why
>
> 
>
```python
def live():
    return 200 if worker_is_moving() else 503

def ready():
    if not price_list_loaded:
        return 503
    if not worker_is_moving():
        return 503
    if work.full():
        return 503
    return 200
```
>
> Loading is left out of `live()` because restarting would begin the load again. The database is absent from both, since quotes still work without it.
>
> Note the limit of this design: readiness is all-or-nothing for an instance. A full email queue also stops quote requests from reaching it.

> [!question] Trace it  
> Readiness: period 5, threshold 2. Liveness: period 10, threshold 3. The price list is loaded and the worker keeps moving. Queue length at each readiness probe is: t = 5 → 60, t = 10 → 100, t = 15 → 100, t = 20 → 35.
>
> At which times is the instance removed, returned or restarted? What changes if the reading at t = 15 is 80?

> [!check]- Answer & Why
>
| Time | Readiness | Liveness |
| --- | --- | --- |
| 5 | pass | not probed |
| 10 | fail 1 | pass |
| 15 | fail 2, **removed** | not probed |
| 20 | pass, **returned** | pass |
>
> There is no restart, because the worker never stalled. If the t = 15 reading is 80, that probe passes and resets the count, so the instance is never removed. The threshold counts failures **in a row**.

### Exit Check (Production & Transfer)

> [!question] A seat-booking service  
> Three instances share one database, and every booking needs it. Each has a queue and one worker with a heartbeat. A teammate uses this handler for **both** probes:
>
> 
>
```python
def health():
    if not database_answers():   # returns True or False quickly
        return 503
    if work.full():
        return 503
    return 200
```
>
> Readiness: period 2, threshold 1. Liveness: period 5, threshold 2. Probes get an immediate reply. A restarted process is up within 3 s.
>
> 1. **Explain:** why may readiness include a condition that liveness must not?
> 2. **Predict:** the database is down from t = 3 to t = 17 and queues are not full. Give removal, restart and return times.
> 3. **Diagnose:** the database is fine but one worker gets stuck. What do these probes do?
> 4. **Rewrite** both handlers.

> [!check]- Answer & Why  
> **1.** The actions differ in what they cost and repair. Removal is temporary and undone by one success. A restart discards work and helps only when the fault is inside the instance.
>
> **2.** All three instances behave alike.
>
> - Readiness passes at 0 and 2, then fails at 4: **all removed at t = 4**.
> - Liveness fails at 5 and 10: **all restarted at t = 10**.
> - Liveness fails once more at 15 (count 1), then passes at 20.
> - Readiness passes at 18: **all return at t = 18**.
>
> No instance receives requests from t = 4 to t = 18, and the three restarts repair nothing.
>
> **3.** At first, nothing. The handler never looks at the worker. If requests keep arriving, the queue eventually fills, and only then do the probes fail. Detection happens by accident and could take a long time under light traffic.
>
> **4.**
>
> 
>
```python
def live():
    return 200 if worker_is_moving() else 503

def ready():
    if not worker_is_moving() or work.full():
        return 503
    if not database_answers():   # optional design choice
        return 503
    return 200
```
>
> Keeping the database check in `ready()` is defensible because every booking needs it, but all instances will leave traffic together and the router must answer for them. Removing it lets each instance return its own error. Either choice needs that consequence stated. It never belongs in `live()`. This also assumes the worker's database calls return quickly, so an outage cannot stop the heartbeat.

You have secured this unit if you can write both handlers for a service you have not seen and fill in its probe table without help.

### Retention Anchors

**Core primitives**

- **Instance:** one running copy of a service.
- **Health endpoint:** an address that answers yes or no about an instance.
- **Readiness failure:** stop sending traffic.
- **Liveness failure:** restart.
- **Period, timeout, threshold:** how often, how long to wait, how many failures in a row.

**Causal edges**

- Stuck worker → heartbeat ages → `503` → removal, then restart.
- Full queue → readiness `503` → traffic stops → queue can drain.
- Database check in liveness → shared outage → restarts everywhere → no repair.
- Longer period or higher threshold → fewer reactions to blips → slower action on real faults.

**Boundary conditions**

- A handler that always returns `200` shows only that the endpoint can answer.
- A shared condition in readiness can remove every instance at once.
- The bound $N \times P + W$ belongs to the simplified model. Real timings include extra delays.
- Slow-starting programs need startup handling so liveness does not kill them early. That setup is outside this unit.
