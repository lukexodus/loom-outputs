## Worked → Faded: Defusing a Retry Storm from Telemetry

### Advance Organizer

**Goal.** Given telemetry from an overloaded service, you will measure how much retries multiply the load, pick the change that stops it, write that change, and show under load that the service recovers.

**When this applies.** Successful throughput has collapsed, attempts far exceed user requests, and the failure may persist after its original cause has gone.

**Prerequisite refreshers**

- **ch06.it06:** A circuit breaker stops calls to a failing dependency, a bulkhead limits how much of your capacity one dependency can occupy, and a fallback gives a reduced answer instead of an error.
- **ch06.it08:** A metastable failure is a stable bad state in which a sustaining loop keeps the system down after the trigger is removed.
- **ch03.it07:** Latency, traffic, errors and saturation show what users feel and where work is waiting.
- **ch04.it06:** Sampling keeps only some traces, so you must know the sampling rule before counting anything in them.

**Connections.** ch06.it02 showed that retries multiply attempts, and you will now measure that factor in a running system. ch06.it04 found the knee and headroom with load tests, and you will now use a load test to prove a fix.

**Three new ideas**

1. **Amplification measured from telemetry**
2. **Choosing the brake**, where a *brake* is a change that cuts the sustaining loop
3. **Load-test verification**

> [!question] Entry Prediction  
> `checkout` calls `pricing` once per user request. Users send 300 requests/s.
>
> - `pricing` has 4 instances with 10 worker slots each (a slot handles one request at a time).
> - Each busy slot holds one database connection, and the database allows **40 connections in total**.
> - One quote normally takes 100 ms.
> - `checkout` waits 500 ms, then retries immediately, for up to 3 attempts.
> - `pricing` can hold 1,000 waiting requests.
>
> The database slows for 20 s (200 ms per quote), then returns to normal. Later, someone adds 50% more working capacity (assume it really adds 20 usable slots).
>
> How many user requests per second succeed (a) after the database recovers, and (b) after capacity is added?

> [!check]- Answer & Why  
> **(a) 0/s. (b) Still 0/s.**
>
> Healthy capacity is 40 / 0.1 s = 400/s. With every request failing, each user request makes 3 attempts, so `pricing` receives 900/s. The queue stays full, the wait is 1000 / 400 = 2.5 s, and every caller has left before its answer is ready.
>
> With 60 slots, capacity is 600/s, still below 900/s. The wait is 1000 / 600 ≈ 1.7 s, still longer than 500 ms.

---

### Conceptual Why + Worked Example

#### Step 1: Read the symptom

Request counts and queue depths below come from the simulator in Step 7. CPU and latency values are illustrative scenario data.

| Signal | Before | During slowdown | Long after database recovered |
| --- | --- | --- | --- |
| User requests/s | 300 | 300 | 300 |
| Attempts/s reaching `pricing` | 300 | 900 | 900 |
| Completions/s at `pricing` | 300 | 200 | 400 |
| Successful user requests/s | 300 | **0** | **0** |
| Queue depth (limit 1000) | 0 | 1000 | 1000 |
| `pricing` CPU | 35% | 25% | 45% |
| `checkout` p99 latency | 130 ms | 1.5 s | 1.5 s |

**Why read it this way:** user traffic never changed, so a traffic surge is ruled out. `pricing` completes 400/s, its full healthy rate, yet no user succeeds. It is busy producing answers nobody is waiting for.

CPU at 45% does **not** predict the 1.5 s tail. The scarce resource is database connections, and a request waiting for one uses almost no CPU.

The cost is severe. With a 99.9% success target over 30 days, a 100% error ratio is a burn rate of 1 / 0.001 = 1000. A full 30-day budget would be gone in about 43 minutes.

#### Step 2: Measure amplification

$$
A = \frac{\text{attempts sent}}{\text{original requests}} \quad \text{(same time window)}
$$

Over 10 s after the database recovered: $A = 9000 / 3000 = 3.0$.

Then split the load into two parts:

- **First attempts alone:** 300/s, which fits within 400/s.
- **Extra attempts from retries:** 600/s, which pushes the total far past 400/s.

**Why the split matters:** it tells you whether users are asking for too much, or your own callers are.

| Where you count | Trust it for $A$? |
| --- | --- |
| Counters such as `attempts_total{kind="first"}` and `{kind="retry"}` | Yes. Counters are not sampled. |
| Wide events grouped by request ID | Yes, if every event for the window was kept. |
| Sampled traces | No. Keeping every error and sampling successes overstates $A$. |

#### Step 3: Confirm the mechanism with one trace

```text
checkout POST /checkout                       0 → 1503 ms   ERROR
├─ client attempt 1                           0 →  500      deadline exceeded
│  └─ pricing server                          1 → 2601
│     ├─ queue.wait                           1 → 2501
│     └─ db.query                          2501 → 2601
├─ client attempt 2 (resend_count=1)        501 → 1001      deadline exceeded
│  └─ pricing server                        502 → 3102
└─ client attempt 3 (resend_count=2)       1002 → 1502      deadline exceeded
   └─ pricing server                       1003 → 3603
```

`resend_count` is short for the OpenTelemetry attribute `http.request.resend_count`, which is set on retries.

The first server span ends about 2.1 s **after** its caller gave up. The counters say attempts multiplied, and the spans show why none succeed.

#### Step 4: Label the loop and try to disprove it

- **Symptom:** no successful requests.
- **Trigger:** the 20 s database slowdown, now over.
- **Amplifier:** immediate retries, fed by a long queue of stale work.

**Hypothesis:** retries and stale queued work keep the 40 connections overloaded.

**What would disprove it:** first attempts above 400/s, or completions still below 400/s with work waiting (which would mean the database had not recovered). Neither is true here.

```mermaid
flowchart LR
  T["Trigger: database slow for 20 s"] --> Q["Queue fills"]
  Q --> W["Queue wait exceeds caller timeout"]
  W --> R["checkout retries"]
  R -->|"900/s into 400/s capacity"| Q
  W --> S["Workers finish abandoned requests"]
  S -->|"users still fail"| R
  B1["Brake 1: retry budget"] -.cuts.-> R
  B2["Brake 2: bounded queue and age limit"] -.cuts.-> S
```

#### Step 5: Choose the brake

Match the brake to the part of the loop your evidence proves.

| Evidence | What it proves | Brake |
| --- | --- | --- |
| $A$ well above 1, first attempts within capacity | Retries create the overload | Retry budget at the caller |
| Server spans end after callers give up | Capacity is spent on abandoned work | Bounded queue and queue-age limit |
| First attempts alone exceed capacity | Real demand is too high | Admission control or shedding, plus capacity at the bottleneck |
| Calls to one dependency hang and occupy the caller's workers | One dependency is consuming shared capacity | Circuit breaker or bulkhead, with a fallback |

This storm matches the first two rows.

**Why not add instances?** "Overloaded, so scale out" is wrong here. New instances do not raise the database's 40-connection limit. Even if they did, the Entry Prediction showed that 50% more capacity gives zero improvement. Adding instances helps when the new instance brings more of the saturated resource **and** enough of it to cover the load.

#### Step 6: Write the brakes

**Retry budget:** each first attempt earns 10 credits and each retry costs 100. This allows about 10 retries per 100 requests. Saved credit is capped, so a long healthy period cannot fund a huge burst later.

**Age limit:** a request is only worth starting if its queue age plus its work time fits inside the caller's 500 ms. Work can take 200 ms when the database is slow, so the age must be under 300 ms. Use 250 ms.

**Queue bound:** by Little's law, 400/s × 0.25 s = 100 requests.

Save this as `brakes.py`:

```python
class RetryBudget:
    """About `percent` retries per 100 first attempts."""
    def __init__(self, percent=10, burst=10):
        self.earn, self.cost = percent, 100   # whole numbers: no rounding drift
        self.cap = burst * self.cost
        self.credit = 0

    def on_first_attempt(self):
        self.credit = min(self.cap, self.credit + self.earn)

    def try_retry(self):
        if self.credit < self.cost:
            return False                      # budget spent: fail now
        self.credit -= self.cost
        return True

def should_shed(age_ms):
    return age_ms > 250                       # too old to finish in time
```

This is how they connect to a real service (a wiring sketch, separate from the load test):

```python
budget = RetryBudget()      # one per process, never one per request

def get_quote(cart):        # in checkout; reading a quote is safe to repeat
    budget.on_first_attempt()
    for n in range(3):
        reply = pricing.quote(cart, timeout=0.5, resend_count=n)
        if reply.ok or not reply.retryable:
            break
        if n == 2 or not budget.try_retry():
            break
        time.sleep(random.uniform(0, 0.1 * 2**n))   # backoff with jitter
    return reply

jobs = queue.Queue(maxsize=100)            # in pricing

def admit(request):
    request.enqueued = time.monotonic()
    try:
        jobs.put_nowait(request)
    except queue.Full:
        request.refuse()                   # cheap "overloaded" reply

def worker():
    while True:
        request = jobs.get()
        if should_shed((time.monotonic() - request.enqueued) * 1000):
            request.refuse()               # no database work
        else:
            handle(request)
```

#### Step 7: Verify with a load test

A fix is a claim until a load test supports it. The test needs four things:

1. **A fixed arrival rate** (called *open loop*): new requests arrive on schedule even when the service is slow. A test where each simulated user waits for a reply before sending again slows itself down and can hide the storm.
2. **The same trigger**, applied and then removed.
3. **A failing baseline:** without the fix, the test must reproduce the outage.
4. **Pass criteria written beforehand.**

For this storm the criteria are: recovery within 10 s, $A \le 1.1$, at least 180 successes/s during the slowdown, and queue depth within its bound.

> [!example]- loadtest.py (the harness: run it, you do not need to write it)
>
> 
>
```python
# loadtest.py: simulated clock in 1 ms steps; standard library only
import random
from collections import deque

def run(Budget=None, should_shed=None, max_queue=1000, rate=300, workers=40,
        fast=100, slow=200, timeout=500, attempts=3, extra_workers=0):
    rng, budget = random.Random(1), Budget() if Budget else None
    queue, done, expiry, later, live = deque(), {}, {}, {}, {}
    rows, busy, owed, new_id, sent = [], 0, 0, 0, 0

    def send(t, rid, n):
        nonlocal sent
        sent += 1
        live[rid] = n                        # caller is now waiting on attempt n
        expiry.setdefault(t + timeout, []).append((rid, n))
        if len(queue) < max_queue:
            queue.append((rid, n, t))
        else:
            fail(t, rid, n)

    def fail(t, rid, n):
        if live.get(rid) != n:               # caller already moved on
            return
        if n + 1 >= attempts or (budget and not budget.try_retry()):
            del live[rid]                    # the user sees an error
            return
        wait = 1 + rng.randrange(100 * 2**n) if budget else 1   # backoff + jitter
        live[rid] = None
        later.setdefault(t + wait, []).append((rid, n + 1))

    for t in range(90_000):
        sent = first = good = 0
        for rid, n in done.pop(t, []):       # a worker finishes
            busy -= 1
            if live.get(rid) == n:           # counts only if someone is waiting
                del live[rid]
                good += 1
        for rid, n in expiry.pop(t, []):
            fail(t, rid, n)
        for rid, n in later.pop(t, []):
            send(t, rid, n)
        owed += rate                         # fixed arrival rate (open loop)
        while owed >= 1000:
            owed, new_id, first = owed - 1000, new_id + 1, first + 1
            if budget:
                budget.on_first_attempt()
            send(t, new_id, 0)
        limit = workers + (extra_workers if t >= 45_000 else 0)
        work = slow if 20_000 <= t < 40_000 else fast           # the trigger
        while queue and busy < limit:
            rid, n, arrived = queue.popleft()
            if should_shed and should_shed(t - arrived):
                fail(t, rid, n)              # refused without using a worker
                continue
            done.setdefault(t + work, []).append((rid, n))
            busy += 1
        rows.append((first, sent, good, len(queue)))
    return rows

def report(name, **kw):
    rows, rate = run(**kw), kw.get("rate", 300)
    cells = []
    for a, b in ((10, 20), (30, 40), (60, 90)):   # before, during, after
        part = rows[a*1000:b*1000]
        first, sent, good = (sum(r[i] for r in part) for i in range(3))
        cells.append(f"{good/(b-a):3.0f}/s A={sent/first:.2f} q={max(r[3] for r in part):4d}")
    ok = [sum(r[2] for r in rows[s*1000:(s+1)*1000]) >= 0.99*rate for s in range(90)]
    rec = next((s - 40 for s in range(40, 86) if all(ok[s:s+5])), "never")
    print(f"{name:13s}| " + " | ".join(cells) + f" | recovered: {rec}")
```

The slowdown runs from second 20 to second 40. Run this as `main.py`:

```python
from loadtest import report
from brakes import RetryBudget, should_shed

report("naive")
report("+50% workers", extra_workers=20)
report("budget only", Budget=RetryBudget)
report("shed only", should_shed=should_shed, max_queue=100)
report("both", Budget=RetryBudget, should_shed=should_shed, max_queue=100)
report("shed at 400", should_shed=lambda ms: ms > 400, max_queue=160)
```

Results from Python 3.12.3 with the harness's fixed random seed (the harness also adds backoff with jitter whenever a budget is supplied):

| Run | Success/s during slowdown | $A$ during | Success/s, 60–90 s | Seconds to recover |
| --- | --- | --- | --- | --- |
| naive | 0 | 3.00 | 0 | never |
| +50% workers at 45 s | 0 | 3.00 | 0 | never |
| budget only | 0 | 1.10 | 300 | 13 |
| shed only | 200 | 2.41 | 300 | 0 |
| **both** | **200** | **1.10** | **300** | **0** |
| shed at 400 ms | 0 | 3.03 | 300 | 0 |

**Why keep both?** Either brake can end this storm. Shedding preserves successes during the slowdown but still allows many retries. The budget limits retries but leaves a stale queue to drain. Only the combination meets all four criteria.

**Check the 13 s by hand.** A request succeeds again once the queue is below about 400/s × 0.4 s = 160. The queue drains at 400 − 330 = 70/s, so (1000 − 160) / 70 = 12 s. The test measured 13 s.

**Headroom.** Normal load is 300 / 400 = 75% of capacity. With the whole retry budget in use it is 330 / 400, about 83%.

---

### Faded Example

A second storm: `search` calls `catalog`.

- `catalog` has 24 worker slots, limited by 24 database connections.
- A request takes 120 ms normally and 300 ms during a 20 s database slowdown.
- Users send 160 requests/s.
- `search` waits 600 ms and makes up to 4 immediate attempts.
- The queue holds 1,000.

| Signal, long after database recovered | Value |
| --- | --- |
| Attempts/s at `catalog` | 640 |
| Successful user requests/s | 0 |
| Queue depth | 1000 |
| `catalog` CPU (illustrative) | 28% |

> [!question] Fill the gaps before opening the key
>
> 1. Healthy capacity = ______ /s.
> 2. $A$ = ______. Do first attempts alone fit? ______
> 3. Offered load with a fully used 10% budget = ______ /s.
> 4. Age limit = ______ ms. Queue bound = ______.
> 5. With the budget only, estimate the seconds to recover: ______
> 6. Complete lines A to D in `brakes2.py`, and E in `main2.py`.
> 7. Write your pass criteria before running.
>
> 
>
```python
# brakes2.py
class RetryBudget:
    def __init__(self, percent=10, burst=10):
        self.earn, self.cost = percent, 100
        self.cap = burst * self.cost
        self.credit = 0

    def on_first_attempt(self):
        self.credit = ...          # A: earn, but respect the cap

    def try_retry(self):
        ...                        # B: refuse when credit is short
        ...                        # C: pay for this retry
        return True

def should_shed(age_ms):
    return ...                     # D: your limit for this storm
```
>
> 
>
```python
# main2.py
from loadtest import report
from brakes2 import RetryBudget, should_shed

s2 = dict(rate=160, workers=24, fast=120, slow=300, timeout=600, attempts=4)
QUEUE = ...                        # E
report("naive", **s2)
report("budget only", Budget=RetryBudget, **s2)
report("both", Budget=RetryBudget, should_shed=should_shed, max_queue=QUEUE, **s2)
```

> [!check]- Answer & Why
>
> 1. 24 / 0.12 s = **200/s**.
> 2. 640 / 160 = **4.0**. First attempts (160/s) fit, so retries are creating the overload.
> 3. 160 × 1.1 = **176/s**, under 200/s.
> 4. Age plus 300 ms slow work must be under 600 ms, so under 300 ms. **250 ms** leaves a margin. Queue = 200 × 0.25 = **50**.
> 5. Success returns when the queue is below 200 × (0.6 − 0.12) = 96. Drain is 200 − 176 = 24/s, so (1000 − 96) / 24 ≈ **38 s**.
> 6. The lines are:
>    - A: `min(self.cap, self.credit + self.earn)`
>    - B: `if self.credit < self.cost: return False`
>    - C: `self.credit -= self.cost`
>    - D: `age_ms > 250`
>    - E: `50`
> 7. Example criteria: naive never recovers; with both brakes, recovery within 10 s, $A \le 1.1$, at least 72 successes/s during the slowdown (90% of 80/s), queue at most 50.
>
| Run | Success/s during slowdown | $A$ during | Seconds to recover |
| --- | --- | --- | --- |
| naive | 0 | 4.00 | never |
| budget only | 0 | 1.10 | 39 |
| both | 80 | 1.10 | 0 |
>
> **Why budget only is so much slower here:** there is little spare capacity (200 − 176) to work off the stale queue.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| First attempts exceed capacity | A retry budget cannot remove real demand | Shed or control admission, and add capacity at the bottleneck |
| Several layers retry | Attempts multiply: 3 × 3 = 9 | Retry at one layer, or budget every layer |
| Work is slower than the age limit assumed | Accepted requests still finish too late (the 400 ms row) | Pass the deadline downstream and compare time left with expected work |
| The trigger is still active | Brakes can protect some requests but cannot restore full capacity | Keep diagnosing the dependency |
| The operation is not idempotent | A retry can perform it twice | Do not retry it until repeating it is safe |

Four further traps:

- **Threads:** a shared budget needs a lock if several threads update it.
- **Many caller instances:** each has its own saved burst, so the fleet's total burst grows with instance count.
- **Refusals are not free:** the simulator treats them as costless, but real ones use some CPU and network.
- **Hostile traffic:** if the excess load is deliberate, it is also a security incident, which belongs to SecEng 05.

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked code first.

> [!question] Problem 1: Two layers of retries  
> `web` calls `report-api`, which calls `stats`. Each caller makes up to 3 immediate attempts.
>
> - `stats` has 30 slots limited by 30 database connections, and a query normally takes 300 ms.
> - `report-api` waits 1 s for `stats`. `web` waits 4 s for `report-api`.
> - Users send 50 requests/s.
> - Queries took 1.2 s for 20 s and have since returned to normal.
> - Now: `report-api` receives 150/s, `stats` receives 450/s and completes 100/s, its queue is pinned at 1000, and successes are 0.
> - The team wants requests to succeed even when queries take up to 600 ms.
>
> 1. Measure $A$ at each layer and in total.
> 2. State the hypothesis and one observation that would disprove it.
> 3. Choose the brakes. Say whether to add `stats` instances.
> 4. From an empty file, write `RetryBudget` (with `on_first_attempt` and `try_retry`) and `should_shed`. Give the queue bound.
> 5. Write pass criteria, then load test the `report-api` → `stats` pair.

> [!check]- Answer & Why
>
> 1. `web`: 150 / 50 = 3. `report-api`: 450 / 150 = 3. Total: **9**.
> 2. Retries at both layers, plus stale queued work, keep `stats` overloaded. It would be disproved if first attempts alone exceeded 100/s, or if queries were still slow.
> 3. Budget retries at both layers (or retry at only one), and bound the `stats` queue by size and age. With two 10% budgets the load is at most about 50 × 1.1 × 1.1 ≈ 61/s, under 100/s. Do not add instances: the connection limit is the bottleneck.
> 4. The age must be under 1000 − 600 = 400 ms, so **350 ms** is reasonable. Queue bound = 100 × 0.35 = **35**. Test your budget with this:
>
> 
>
```python
b = RetryBudget()
assert not b.try_retry()                 # nothing earned yet
for _ in range(9): b.on_first_attempt()
assert not b.try_retry()                 # 90 credits is not enough
b.on_first_attempt()
assert b.try_retry() and not b.try_retry()
for _ in range(10_000): b.on_first_attempt()
assert sum(b.try_retry() for _ in range(100)) == 10   # cap holds
```
>
> `should_shed(350)` should be false and `should_shed(351)` true.
>
> 5. Use `rate=50, workers=30, fast=300, slow=1200, timeout=1000, attempts=3`. In this run the naive version never recovers, and both brakes recover in 1 s with $A = 1.10$. Nothing succeeds during a 1.2 s slowdown, because one query already exceeds the timeout. The harness covers one caller and one server, so verifying both layers together needs a fuller test.

> [!question] Problem 2: Transfer  
> A push notification brings real users to `feed`. It has 10 instances, each handling 50 requests/s, with CPU at 97% and no shared dependency limit. First attempts are 700/s, total attempts 1,260/s, and successes are near zero.
>
> Is a retry budget enough? Would you add instances? If a 10% budget is fully used, how many instances keep load at or below 80% of capacity?

> [!check]- Answer & Why  
> **A budget is not enough.** Even with it, load can reach 700 × 1.1 = 770/s against 500/s capacity.
>
> **Add instances here.** Each one brings more of the saturated resource (CPU), and nothing shared caps them. You need 770 / (0.8 × 50) = 19.25, so **20 instances**.
>
> New instances take time to start. Meanwhile, shed excess work so that admitted requests finish in time. At least 200 of the 700 first attempts per second must be refused.
>
> **Why this differs from the worked storm:** real demand exceeds capacity, and scaling moves the actual bottleneck.

---

### Retention Anchors

**Decision triggers**

| You see | Ask |
| --- | --- |
| Traffic flat, attempts up | What is $A$? |
| Server busy, successes near zero | Are callers still waiting when work finishes? |
| "Let's add instances" | Which resource is saturated, and does an instance add enough of it? |
| "The fix is in" | Did a load test fail without it and pass with it? |

**Invariants**

- $A$ = attempts / original requests, counted over the same window.
- Queue age + work time must be less than the caller's timeout.
- Queue bound ≈ capacity × age limit.

**Common error traps**

- Reading low CPU as spare capacity.
- Calculating $A$ from error-biased trace samples.
- Creating a new budget for every request.
- Setting the age limit from healthy latency only.
- Load testing with users who politely wait, so the storm never forms.
