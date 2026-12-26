## Rolling Updates and Graceful Shutdown

### Advance Organizer

**Goal.** You will write the startup and shutdown code that lets a service be replaced while users keep using it. You will also predict which requests fail when that code is missing.

**Prerequisites, one line each**

- **Probe contracts (ch00.it04):** a failed *liveness* check restarts an instance, while a failed *readiness* check only stops traffic to it.
- **Expand/contract (ch00.it05):** old and new code run at the same time, so shared data must stay usable by both.

**When this applies.** Use it whenever you stop a running instance on purpose: a new release, a machine being emptied for maintenance, or a reduction in the number of instances.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Router (load balancer) | The component that picks which instance receives each request |
| Process | One running copy of a program |
| Connection | An open channel between two programs, which can carry several requests one after another |
| Port | The numbered "door" on a machine where a program accepts connections |
| In-flight request | A request that has arrived but has not been answered yet |
| `SIGTERM` | A message from the operating system asking a process to stop, which the program can catch and handle |
| `SIGKILL` | A forced stop, which the program cannot catch |
| Grace period | How long the platform waits after `SIGTERM` before sending `SIGKILL` |
| Rollout program | Whatever script or platform performs the release |

> [!question] Entry Prediction  
> Four checkout instances share 200 requests per second. A deploy script handles one instance at a time: it starts a new copy, then immediately stops the old one. The team says, "There are always four processes, so there is no downtime."
>
> A new copy needs 10 s to warm up (load its caches). The router notices changes up to 3 s late. A typical request takes 0.4 s.
>
> Name the groups of requests that fail.

> [!check]- Answer & Why  
> Three groups fail.
>
> 1. **Requests the old instance was working on.** Its process ends, so their connections break.
> 2. **Requests sent to the old instance after it died.** The router has not noticed yet, so the connections are refused.
> 3. **Requests sent to the new instance while it warms up.** The process exists but cannot do the work yet.
>
> The team counted **processes**. Users depend on **instances that can answer and that the router knows about**. Starting a new instance does not make stopping the old one harmless.

---

### Conceptual Why + Worked Example

#### The failure, counted

**Rolling replacement** means replacing instances a few at a time while the others keep serving.

For this count, assume a simple model: each instance's 50 requests per second keep going to the old address for 3 s, then move to the new one. Replacements are far enough apart that they do not overlap.

Using Little's law, each instance holds $50 \times 0.4 = 20$ requests in flight.

| Time after old instance stops | What happens | Failed requests |
| --- | --- | --- |
| 0 s | In-flight requests are cut off | $20$ |
| 0 to 3 s | Router still sends to the dead instance | $50 \times 3 = 150$ |
| 3 to 10 s | Router sends to the warming instance | $50 \times 7 = 350$ |
| **Per instance** |  | $520$ |
| **Per rollout (4 instances)** |  | $2{,}080$ |

Is that a lot? With a 99.9% success target over 30 days at this traffic:

$$
\text{budget} = 0.001 \times 200 \times 86400 \times 30 = 518{,}400 \text{ failed requests}
$$

One rollout spends only 0.4% of the budget, so it is easy to ignore. Ten rollouts a day for 30 days produce $624{,}000$ failures, which is **120% of the budget** from deploying alone.

#### Why two separate fixes are needed

**Readiness gating** means a new instance gets no traffic, and the rollout does not move on, until that instance reports ready. This protects the **arriving** side.

**Connection draining** means a stopping instance takes itself out of rotation, keeps serving while the router catches up, finishes its in-flight work, and only then exits. This protects the **leaving** side.

| Protection in place | Failures per instance | Why |
| --- | --- | --- |
| Neither | $520$ | All three groups fail |
| Gating only | $170$ | Old instance still dies abruptly ($20 + 150$) |
| Draining only | $350$ | New instance still gets traffic too early |
| Both | $0$ in this model | Each handover is covered |

The order of events with both fixes:

```mermaid
sequenceDiagram
    participant P as Rollout program
    participant R as Router
    participant O as Old instance
    participant N as New instance
    P->>N: Start
    N-->>P: Readiness 503 while warming
    N-->>P: Readiness 200
    R->>N: Begin sending requests
    P->>O: SIGTERM
    O-->>R: Readiness 503, liveness still 200
    R->>O: Late requests during router lag
    O-->>R: Served normally, then connection closed
    Note over R,O: Router stops choosing the old instance
    O->>O: Close port, finish in-flight work
    O-->>P: Process exits
```

The new instance is started **before** the old one is stopped, so you briefly run five. That keeps four able to serve. Stopping first would push each of the remaining three from 50 to about 67 requests per second.

#### The code

This program runs as written with Python 3 on Linux or macOS. A *thread* is a line of execution inside a process, and this server uses one per connection.

```python
# checkout.py
import signal
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

ROUTING_DELAY_S = 5     # must exceed the router's 3 s lag
DRAIN_DEADLINE_S = 15   # longest request (10 s) plus margin

ready = False
draining = False
in_flight = 0
changed = threading.Condition()       # guards in_flight
stop_requested = threading.Event()

class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"     # lets clients reuse a connection
    timeout = 5                       # close a silent connection after 5 s

    def do_GET(self):
        global in_flight
        if self.path == "/live":
            self.reply(200)
        elif self.path == "/ready":
            self.reply(200 if ready and not draining else 503)
        else:
            with changed:
                in_flight += 1
            try:
                time.sleep(0.4)       # stands in for real work
                self.reply(200)
            finally:
                with changed:
                    in_flight -= 1
                    changed.notify_all()

    def reply(self, status):
        self.send_response(status)
        self.send_header("Content-Length", "0")
        if draining:
            self.send_header("Connection", "close")
        self.end_headers()

def warm_up():
    time.sleep(10)                    # stands in for loading caches

def main():
    global ready, draining
    signal.signal(signal.SIGTERM, lambda signum, frame: stop_requested.set())
    server = ThreadingHTTPServer(("127.0.0.1", 8080), Handler)
    threading.Thread(target=server.serve_forever).start()
    warm_up()
    ready = True                      # readiness gate opens

    stop_requested.wait()             # sleeps here until SIGTERM
    draining = True                   # 1. /ready now answers 503
    time.sleep(ROUTING_DELAY_S)       # 2. keep serving late arrivals
    server.shutdown()                 # 3. stop accepting ...
    server.server_close()             #    ... and close the port
    with changed:                     # 4. wait for unfinished requests
        done = changed.wait_for(lambda: in_flight == 0, DRAIN_DEADLINE_S)
    print("drained" if done else f"deadline hit, {in_flight} unfinished")

if __name__ == "__main__":
    main()
```

#### Why each step is there

| Step | Reason | If you skip it |
| --- | --- | --- |
| Catch `SIGTERM` | By default the process ends at once | All in-flight requests break |
| `/live` stays 200 | A draining instance is healthy and only leaving | A restart can cut the drain short |
| `/ready` returns 503 | Tells the router to stop choosing this instance | The router learns only when requests fail |
| Sleep 5 s while serving | The router is up to 3 s behind | Late arrivals are refused |
| `Connection: close` | Stops the router from reusing this connection | A later request may hit a closing channel |
| Close the port | No new work can start | The work may never finish |
| Wait for `in_flight == 0` | This server's request threads do not keep the process alive by themselves | Exit cuts off unfinished requests |
| Deadline on the wait | One stuck request must not block forever | `SIGKILL` ends the process without a report |

The time budget must fit inside the grace period:

$$
\text{routing delay} + \text{drain deadline} < \text{grace period}
$$

Here $5 + 15 = 20$ s, which fits inside a 30 s grace period.

To try it, run the program, wait 10 s, send requests in a loop, then run `kill -TERM <process id>`. In a local test with no router, requests sent before the signal and during the following 5 s all succeeded (48 of 48), and the process then exited.

#### The failure draining cannot fix: version skew

**Version skew** means two versions of the code are serving at once during a rollout. One user's first request may reach the new version and the next may reach the old one.

Suppose the new checkout stores a price in the shared cache as `{"amount": 500, "currency": "PHP"}`, where the old one stored `500`. An old instance that reads the new shape fails, even though every shutdown was perfect.

The fix follows the expand/contract idea, using two releases:

1. **Release 1:** every instance learns to *read both shapes* and still *writes the old one*.
2. **Release 2:** starts only after release 1 has replaced every instance. It writes the new shape.

At every moment, whatever one running version writes, the other can read. Keep the old-shape reader until no old entries remain.

---

### Faded Example

A search service has five instances and 400 requests per second in total. A typical request takes 0.25 s and the longest takes 12 s. Warm-up takes 6 s, the router lags up to 4 s, and the grace period is 30 s.

> [!question] Part 1: Predict  
> Using the same simple model, how many requests fail per rollout with neither protection? How many with gating only?

> [!check]- Answer & Why  
> Each instance receives $400 / 5 = 80$ requests per second.
>
| Group | Count per instance |
| --- | --- |
| In flight at the stop | $80 \times 0.25 = 20$ |
| Sent to the dead instance | $80 \times 4 = 320$ |
| Sent to the warming instance | $80 \times (6 - 4) = 160$ |
>
> With neither protection: $500 \times 5 = 2{,}500$. With gating only, the warming group disappears: $340 \times 5 = 1{,}700$.
>
> Router lag is the largest group, so waiting only for in-flight requests would miss most of the damage.

> [!question] Part 2: Fill the blanks
>
> 
>
```python
signal.signal(signal.SIGTERM, lambda s, f: ______)   # A

def ready_status():
    return 200 if ______ else 503                    # B

def live_status():
    return ______                                    # C

# after warm-up, in main()
stop_requested.wait()
draining = True
time.sleep(______)                                   # D
______                                               # E (two calls)
with changed:
    changed.wait_for(lambda: ______, ______)         # F (condition, seconds)
```

> [!check]- Answer & Why
>
> - **A:** `stop_requested.set()`. The signal handler only records the request, and the main flow does the slow work.
> - **B:** `ready and not draining`. It covers both ends of the instance's life.
> - **C:** `200`. Warming and draining are not reasons to restart.
> - **D:** `6`, or another value safely above the 4 s lag.
> - **E:** `server.shutdown()` then `server.server_close()`.
> - **F:** `in_flight == 0` and `15`. The longest request is 12 s, plus margin.
>
> Check the time budget: $6 + 15 = 21 < 30$.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks | What to do |
| --- | --- | --- |
| Crash, out-of-memory kill, or `SIGKILL` | No shutdown code runs | Rely on client retries, only for idempotent operations, within a retry budget |
| Longest request exceeds the grace period | Work is cut off at the deadline | Lengthen the grace period, or make long work resumable |
| A startup script receives `SIGTERM` but does not pass it on | Your handler never runs | Make your program receive the signal directly, and test it |
| Long-lived streams | They may never finish by themselves | Tell clients to reconnect, spread out with jitter |
| Router lag is longer than your delay | Requests reach a closed port | Measure the lag and set the delay above it |
| Readiness returns 200 too early | Gating lets traffic into a cold instance | Report ready only after required startup work is done |
| No spare capacity | A slow or extra-loaded handover causes queueing | Keep headroom and start the new instance first |
| Incompatible shared data | Draining does not change what code can read | Split the change into compatible releases |

A further limit of the sample code: a connection that has been accepted, but whose request has not yet been read, is not counted in `in_flight`. The routing delay makes this unlikely at shutdown but does not rule it out.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: review this service before it ships  
> An image-export service has three instances and 30 requests per second in total. A typical request takes 2 s and the longest takes 20 s. Warm-up takes 25 s, the router lags up to 6 s, and the grace period is 60 s.
>
> Both probes call `/health`. The liveness probe runs every 5 s and restarts after 3 failures in a row. It keeps running during shutdown. The rollout uses readiness gating.
>
> 
>
```python
# /health
status = 200 if ready and not draining else 503

# on shutdown
draining = True
server.shutdown()
server.server_close()
with changed:
    changed.wait_for(lambda: in_flight == 0, 60)
```
>
> (a) What happens on the first rollout?  
> (b) After fixing only that problem, which requests still fail, and how many per rollout?  
> (c) Give the corrected timing values.

> [!check]- Answer & Why  
> **(a) The rollout stalls.** A warming instance answers 503 to the liveness probe. It is restarted after about 15 s, but it needs 25 s, so it never becomes ready. This is a crash-restart loop. Gating keeps the old instances serving, so users may see nothing while the release goes nowhere.
>
> The fix is a separate `/live` that stays 200 during warm-up and draining. The shared endpoint would also have restarted a draining instance after about 15 s, cutting off long requests.
>
> **(b) Late arrivals are refused.** The port closes at once, while the router needs up to 6 s to notice: $10 \times 6 = 60$ per instance, or **180 per rollout**. The roughly $10 \times 2 = 20$ requests already in flight on each instance survive, because the code waits for them.
>
> **(c)** Sleep about 8 s before closing the port. Then use a drain deadline of about 25 s, above the 20 s longest request. The total of 33 s fits inside 60 s. The original 60 s deadline plus any delay would not fit.

> [!question] Transfer: no router, no incoming requests  
> A receipt worker takes jobs from a queue. Taking a job **removes it from the queue at once**. Each job takes up to 8 s, and the grace period is 30 s. The worker has no `SIGTERM` handler.
>
> The new release also writes a new order status, `on_hold`, to the database. The old code looks up each status in a map and crashes on unknown values.
>
> (a) What is lost during a rollout?  
> (b) What does draining mean here?  
> (c) How do you release `on_hold` safely?

> [!check]- Answer & Why  
> **(a)** Each stopped worker can lose the job it was running. The job is already gone from the queue and the receipt is never sent. No caller receives an error, so this is a silent failure.
>
> **(b)** On `SIGTERM`, stop taking new jobs, finish the current one, then exit. There is no routing delay because work is *pulled* by the worker, not *pushed* by a router. The 8 s maximum fits inside 30 s. A crash or `SIGKILL` can still lose a job, so draining covers planned stops only.
>
> **(c)** First release code that can handle `on_hold` to **everything that reads the status**, including services other than this worker. After no old readers remain, release the code that writes it. A single rolling release would let old instances read a value they cannot handle.

---

### Retention Anchors

**Decision triggers**

- You are about to stop an instance: ask what it is holding and who still thinks it is available.
- A release changes stored data: ask whether the old version can read what the new one writes.

**Invariants**

- Ready before traffic.
- Not ready before closed.
- Closed before exit, with in-flight work finished in between.
- Liveness stays healthy while warming and draining.
- Routing delay plus drain deadline is less than the grace period.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "The new one started, so the old one can go." | Started is not ready, and the old one still has work and late arrivals. |
| "I wait for in-flight requests, so I'm done." | The router may still be sending more. |
| "Failing every health check is the safe way to leave." | A failed liveness check asks for a restart. |
| "No errors during shutdown means a safe rollout." | Version skew can still break requests between releases. |
