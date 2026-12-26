## Unaided: Stop a Saturation Cascade

[Unverified] **This label covers the whole unit.** Both systems, their logs and their traces are invented for teaching. I ran the two Python simulators shown here, and the quoted simulation results come from those runs. The CPU and per-request spans in the first case are added or reconstructed from the same model. The two methods taught are teaching heuristics that I have not checked against an outside source, and real systems can behave differently.

### Advance Organizer

**Where you are:** Chapter 6, Overload and Cascading Failure. This is its closing unit.

**Problem solved:** an alert fires on one service, several others look strange, and you must find where the trouble began, decide what to do first, and prove that your fix works.

A **cascade** is a failure that spreads from one part of a system to others. We need these earlier ideas first, because each is a clue you will read:

| Prerequisite | One-line refresher | Why you need it here |
| --- | --- | --- |
| Little's law | requests in flight = arrival rate × time each one spends inside | Slowness turns into pile-up |
| Saturation | work is waiting for a busy resource | Finds the bottleneck |
| Spans and self time | a span times one operation; self time is the part not spent in child spans | Shows who is waiting on whom |
| Trigger and sustaining loop | what started it, and what keeps it going | These can need different fixes |
| Retry budget, queue-age limit, admission control | cap retries; drop work that waited too long; refuse work at the door | These are your **brakes**, the actions that break a loop |

From **ch06.it09**, your direct prerequisite: you read a retry storm from telemetry and chose a brake for it.

**Links back:** *Trace 1: The Retry Storm* (ch01.it02) showed amplification, *Find the Saturated Resource* (ch03.it09) showed where work waits, and *Metastable Failure* (ch06.it08) showed why removing the trigger may not be enough.

**New here, only two ideas:** cascade path reconstruction and mitigation ordering.

> [!question] Entry Prediction  
> A user's request goes `gateway → booking → seatmap → database`. The alert says the **gateway** is failing 100% of requests. Seatmap reports no errors and its CPU is at 20%. Booking tries each seatmap call up to 3 times.
>
> 1. Where do you think the trouble is?
> 2. If you limit retries to 10% extra traffic, after a backlog has built up for 20 seconds, will recovery take about 2 seconds, 30 seconds, or several minutes?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **Seatmap**, as you will see from the evidence. The gateway is where users feel the failure. Low CPU does not clear seatmap, because it can spend its time waiting on database connections.
> 2. **Several minutes.** Limiting retries slows the arrivals, but the requests already queued are still there. Most of the spare capacity is small, so the queue drains slowly. You will calculate this below.

### Concrete-to-Abstract Model

#### The case: a ferry booking system

The **gateway** is the front door that receives user requests. It waits for `booking`, which asks `seatmap` which seats are free. Seatmap reads a database through a **connection pool**: a fixed set of 10 reusable database connections. A request that finds all 10 busy waits in a queue.

- Users send 80 requests per second.
- A query normally takes 100 ms, so the pool can finish $10 / 0.1 = 100$ queries per second.
- Booking gives up on a seatmap call after 1 second and tries again, 3 tries in total.

The alert rule is "gateway error ratio above 10% for 5 seconds". It fires at about t = 19 s. Here is the raw telemetry, with t in seconds.

| t | gateway failures/s | booking → seatmap calls/s | seatmap queue | oldest wait (s) | queries done/s | **useful**/s | seatmap CPU |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 0 | 80 | 0 | 0 | 80 | 80 | 16% |
| 11 | 0 | 80 | 50 | 0.6 | 28 | 28 | 6% |
| 12 | 0 | 120 | 139 | 1.2 | 31 | 20 | 6% |
| 14 | 40 | 240 | 517 | 2.5 | 31 | 0 | 6% |
| 15 | 80 | 240 | 726 | 3.3 | 31 | 0 | 6% |
| 21 | 80 | 240 | 1931 | 8.0 | 81 | 0 | 16% |
| 30 | 80 | 240 | 3191 | 13.3 | 100 | 0 | 20% |

**Useful** means someone was still waiting for the answer. The CPU column assumes 2 ms of CPU per query on one core.

Log events, as key-value records:

```text
t=10.0 service=seatmap event=layout_cache_cleared
t=11.0 service=booking event=call_timeout target=seatmap attempt=1 request_id=r-812
t=62.0 service=seatmap event=request_done request_id=r-2401 queue_wait_ms=31910 outcome=ok
```

One trace, for a request that arrived at t = 30 s:

```text
gateway  GET /seats                                3000 ms  ERROR
└─ booking  GET /seats                             3000 ms  ERROR
   ├─ call seatmap, try 1                          1000 ms  timeout
   │    └─ seatmap: queue.wait 31,910 ms, then db.query 100 ms
   ├─ call seatmap, try 2                          1000 ms  timeout
   │    └─ seatmap: queue.wait 33,300 ms, then db.query 100 ms
   └─ call seatmap, try 3                          1000 ms  timeout
        └─ seatmap: queue.wait 34,700 ms, then db.query 100 ms
```

Notice that seatmap finishes this work about half a minute after the user has left, and records it as `ok`.

#### New idea 1: cascade path reconstruction

This means rebuilding the chain of cause and effect from the evidence. Use four steps.

1. **Walk down by waiting.** Start at the alerting service. Follow each span into the child that holds the time, until you reach a service whose time is its own work or its own queue.
2. **Order by onset.** For each service, note the first moment a signal left normal.
3. **Label** the trigger, the sustaining loop (including any amplifier) and the symptom. Cite one evidence line for each.
4. **Try to disprove it.** Name an observation that would show your story is wrong, then look for it.

```mermaid
flowchart TD
    T["Trigger: layout cache cleared, t=10"] --> S["Queries slow: pool finishes about 30 per second"]
    S --> Q["Seatmap queue grows"]
    Q --> O["Calls wait longer than 1 s"]
    O --> R["Booking retries: 80 becomes 240 calls per second"]
    R --> Q
    Q --> D["Connections serve abandoned requests"]
    D --> O
    O --> G["Symptom: gateway errors and alert"]
```

The principle: **trace the waiting downward, then trace time forward.** The alert marks where the harm became visible, which may be far from where it began.

> [!question] Checkpoint  
> At t = 30 the cache has been full again for 10 seconds and queries take 100 ms. Why are users still failing?

> [!check]- Answer & Why  
> The loop now feeds itself. Calls arrive at 240/s and only 100/s can be served, so the queue keeps growing. The queue is served oldest first, so each query answers a request that was abandoned long ago. That causes more timeouts and retries. The trigger is gone, and the **stable bad state** remains.

#### New idea 2: mitigation ordering

A **mitigation** is an action that reduces harm now, before the full repair. We need the path first, because you cannot choose a brake for a loop you have not found.

Ordering matters because some actions help, some do nothing and some add load. [Inference] A useful default order is:

1. **Add no new harm.** Hold off on anything that loads the bottleneck or empties a cache.
2. **Cut the extra flow.** Stop amplification, such as retries.
3. **Clear the stock.** Remove the **backlog** (work already waiting) that nobody wants.
4. **Verify** with the same signals that showed the failure.
5. **Repair** the trigger and add headroom (spare capacity). Remove temporary brakes only after that, one at a time.

**Flow** is what keeps arriving. **Stock** is what has already piled up. A brake can fix one and leave the other. Apply steps 2 and 3 as close together as you can. If only one is available quickly, calculate what each would do.

### Worked → Faded Practice + Misconception Repair

#### Worked example, part 1: rebuild the path

| Step | What we do | What we find | Why |
| --- | --- | --- | --- |
| Walk down | Follow the trace | Gateway and booking only wait; seatmap holds the time in `queue.wait` | Long spans upstream are inherited from the child |
| Order | Read onsets | Queue grows at t=11, retries at t=12, gateway failures at t=14 | The alerting service degraded last |
| Label | Cite evidence | Trigger: `layout_cache_cleared`. Loop: 240 calls/s and useful = 0. Symptom: gateway failures | Each label needs its own line |
| Disprove | "Slow queries alone explain it" | At t=30 queries are at normal speed and failures continue | So something else sustains it |

#### Worked example, part 2: choose and order the actions

| Candidate action | Effect | Decision |
| --- | --- | --- |
| Restart the gateway | Flow and backlog unchanged | No |
| Lengthen booking's timeout | Callers wait longer and more requests stay in flight, while queue waits already exceed 10 s | No |
| Restart seatmap | Clears the queue but also empties its cache again, which was the trigger | Avoid |
| **Retry budget, 10%** | Calls fall from 240/s to 88/s | Cuts the flow |
| **Drop work waiting 800 ms or more** | Throws away dead work, so connections serve people who are still waiting | Clears the stock |

Suppose only the retry budget is switched on at t = 30. Arrivals are 88/s and capacity is 100/s, so the queue drains at 12/s:

$$
\frac{3191}{100 - 88} \approx 266 \text{ seconds}
$$

That predicts recovery near t = 296. The simulator says **294**.

#### Worked example, part 3: the protective code and the proof

Save this as `ferry.py` and run `python3 ferry.py`. It needs only standard Python. Read the two `BRAKE` comments. **Tokens** are the retry allowance: each first try earns a tenth of a retry.

```python
from collections import deque

def run(retry_budget=False, drop_stale=False, max_queue=None, on_at=0, end_s=600):
    queue, waiting, busy, rows = deque(), deque(), [], []
    acc = tokens = 0
    win = dict(new=0, sent=0, done=0, useful=0, failed=0)

    def send(user, n, now):                      # booking -> seatmap, try number n
        a = dict(user=user, n=n, sent=now, over=False)
        win["sent"] += 1
        if max_queue is not None and now >= on_at:
            pass                                 # FADED STEP goes here
        queue.append(a); waiting.append(a)

    for t in range(end_s * 100):                 # one step = 10 ms
        now, on = t * 10, t * 10 >= on_at
        query_ms = 330 if 10_000 <= now < 20_000 else 100   # the trigger
        for job in [j for j in busy if j[0] <= now]:        # queries that finish
            busy.remove(job); a = job[1]; win["done"] += 1
            if not a["over"]:                    # someone is still waiting
                a["over"] = True; win["useful"] += 1
        while waiting and now - waiting[0]["sent"] >= 1000: # 1 s timeout
            a = waiting.popleft()
            if a["over"]: continue
            a["over"] = True
            retry = a["n"] < 3                   # at most 3 tries
            if retry and retry_budget and on:    # BRAKE 1: retry budget
                retry = tokens >= 10
                if retry: tokens -= 10
            if retry: send(a["user"], a["n"] + 1, now)
            else: win["failed"] += 1
        acc += 80                                # 80 new requests per second
        while acc >= 100:
            acc -= 100; win["new"] += 1
            tokens = min(tokens + 1, 100)        # 10 first tries earn 1 retry
            send(win["new"], 1, now)
        while len(busy) < 10 and queue:          # 10 database connections
            a = queue.popleft()
            if drop_stale and on and now - a["sent"] >= 800:
                continue                         # BRAKE 2: skip dead work
            busy.append((now + query_ms, a))
        if (t + 1) % 100 == 0:                   # record one row per second
            rows.append(dict(t=(t + 1) // 100, queue=len(queue), busy=len(busy), **win))
            win = dict.fromkeys(win, 0)
    return rows

def healthy_from(rows):                          # first second it stays healthy
    for i, r in enumerate(rows):
        if r["t"] > 20 and all(x["failed"] == 0 and x["queue"] < 5 for x in rows[i:]):
            return r["t"]

if __name__ == "__main__":
    for name, kw in [("no brakes", {}),
                     ("retry budget at t=30", dict(retry_budget=True, on_at=30_000)),
                     ("drop stale at t=30", dict(drop_stale=True, on_at=30_000)),
                     ("both at t=30", dict(retry_budget=True, drop_stale=True, on_at=30_000))]:
        rows = run(**kw)
        print(f"{name:24} healthy from: {healthy_from(rows)}   at t=40: {rows[39]}")
```

| Run | Healthy from |
| --- | --- |
| No brakes | never, within 600 s |
| Retry budget only | 294 s |
| Drop stale only | 38 s |
| Both | 35 s |

The lesson is sharper than "always stop retries first". Here the backlog is what keeps every answer late. Once stale work is dropped, answers arrive on time and booking stops retrying. The retry budget still helps, but on its own it is slow.

#### Faded step: your turn

> [!question] Faded Step  
> A teammate proposes a **bounded queue** instead: if 50 requests are already waiting, fail the new one at once, with no retry.
>
> 1. Replace the `pass` line with code that does this.
> 2. Before running it, predict when the system is healthy if only this brake is switched on at t = 30, with 3,191 requests queued.

> [!check]- Answer & Why
>
> 
>
```python
            if len(queue) >= max_queue:
                win["failed"] += 1
                return
```
>
> The queue still holds 3,191 old entries and drains at 100/s, so it needs about 32 s. Meanwhile new arrivals are rejected. That predicts roughly t = 62. Running `healthy_from(run(max_queue=50, on_at=30_000))` gives **64**.
>
> **Why:** a limit on *entry* stops growth but leaves the existing stock in place. Switched on from the start, the same limit gives healthy from 23 s, because a large backlog never forms.

#### Misconception repair: "the alerting service is the one at fault"

The gateway raised the alert, yet it spent its time waiting and was the last to degrade. Restarting it changes neither the flow nor the backlog.

Two related traps:

- **"The quietest service is healthy."** Seatmap logged `outcome=ok` for work nobody received.
- **"Low CPU means fast responses."** CPU was 20% while requests waited over 30 s. The scarce resource was connections.

What exposed the fault was queue depth, oldest wait and one `queue.wait` span. Logging more lines would not replace those.

### Exit Check (Production & Transfer)

Do parts A, B and C in order, **before** opening any answer. Part C contains simulator code that reveals how the failure works, so finish A and B before reading it.

#### An unseen system: exam results portal

`portal → results (4 instances) → records`

- Students send 300 requests per second. A request succeeds if answered within 1 s.
- A load balancer shares requests among the results instances that are up. If none is up, the request fails at once.
- Each instance has 8 workers. A worker is busy for the whole records call.
- Each instance uses 200 MB when empty, plus 5 MB for each request it holds (waiting or being worked on). Its memory limit is 512 MB.
- There are no retries.

The portal alerts on its error ratio. The rates below are 5-second averages. Instance count and memory are single samples at time t, and a down or newly started instance shows 200 MB.

| t (s) | records latency (ms) | good/s | failed/s | OOM kills in window | instances up | memory per instance (MB) |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 100 | 300 | 0 | 0 | 4 | 235, 235, 240, 240 |
| 15 | 2000 | 6 | 300 | 4 | 0 | 200, 200, 200, 200 |
| 20 | 100 | 8 | 283 | 2 | 1 | 200, 200, 415, 200 |
| 30 | 100 | 10 | 290 | 3 | 0 | 200, 200, 200, 200 |
| 60 | 100 | 10 | 290 | 3 | 0 | 200, 200, 200, 200 |
| 900 | 100 | 19 | 281 | 3 | 0 | 200, 200, 200, 200 |

```text
t=10.82 instance=results-0 event=OOMKilled
t=10.83 instance=results-1 event=OOMKilled
t=10.83 instance=results-2 event=OOMKilled
t=10.83 instance=results-3 event=OOMKilled
t=15.82 instance=results-0 event=started
t=16.08 instance=results-0 event=OOMKilled
t=17.83 instance=results-1 event=started
t=18.09 instance=results-1 event=OOMKilled
```

Trace for a request that arrived at t = 10.02:

```text
portal  GET /results              800 ms   ERROR connection reset
   (no span received from results)
      records  records.get       2000 ms   OK   parent span ID never arrived
```

> [!question] A. Diagnose  
> Give the cascade path in time order. Label trigger, sustaining loop and symptom, with one evidence line each. Explain why the outage continued after records recovered, using a calculation. Name one observation that would have disproved your story.

> [!check]- Answer & Why  
> **Path:** records slows (t = 10) → results holds more and more requests → memory passes 512 MB → all four are OOM-killed (t ≈ 10.8) → they restart one at a time → each is flooded and killed again → the portal fails requests and alerts.
>
| Label | Evidence |
| --- | --- |
| Trigger | records latency 2000 ms at t = 15 |
| Sustaining loop: **shrinking-capacity spiral** | `started` at 15.82, `OOMKilled` at 16.08 |
| Symptom | portal failed/s near 300 |
>
> **Why it continues:** one instance alone receives 300/s. It can finish $8 / 0.1 = 80$ per second. The surplus piles up, and only 62 held requests fit under the limit, so it dies in about a quarter of a second. It never survives long enough for enough others to join it. Even three instances give only 240/s, which is below 300.
>
> **The trace:** the killed process never exported its span, so the `records.get` span has a missing parent. A missing span is evidence too.
>
> **Disproof:** if records were sustaining the outage, its latency would still be high. It is 100 ms. If this were a slow memory leak, a new instance would survive far longer than 0.26 s.
>
> **Trap:** the sampled memory mostly reads 200 MB during the outage. Sampling missed the short spikes, so the kill events are the better evidence.

> [!question] B. Order the mitigations  
> Which do you do first, which later, and which never? Say why.
>
> 1. Restart the portal
> 2. Raise the memory limit to 1024 MB
> 3. Cap how many requests each instance holds
> 4. Restart records
> 5. Add retries in the portal
> 6. Add a fifth results instance

> [!check]- Answer & Why  
> **First: 3.** It refuses excess work, so a lone instance stays alive until the others return. This cuts the loop.
>
> **Then:** verify, then **6** for headroom. Four of five instances would give $4 \times 80 = 320$ per second, enough if one is lost. Then investigate why records slowed.
>
> **Never here: 5.** It adds flow to the saturated service.
>
> **Not useful: 1 and 4.** The portal only reports the harm, and records has already recovered.
>
> **2 is not a sound first brake.** It lets each instance survive longer but sets no bound on held work. In this simulator, 768 MB recovered only at 355 s and 1024 MB at 75 s. [Inference] A heavier or longer overload could defeat a larger limit too.
>
> **A fair alternative:** block traffic, restart all four together, then readmit. In the model, a simultaneous restart at t = 40 with a 5 s startup was healthy by t = 50. It does not stop the next trigger from starting the same loop.

> [!question] C. Write the brake and prove recovery  
> Save the code below as `exam.py`. Change only `admit(held)`: return `True` to accept a request and `False` to reject it. Justify your limit from both memory and the 1 s deadline. Then change the last line to `show(run(on_at=40_000), 75)`, which switches your brake on in the middle of the outage, and run `python3 exam.py`.
>
> **Pass mark:** from some point on, every row shows 0 failed, 0 rejected, 0 kills and 4 instances up.

```python
from collections import deque

def admit(held):
    return True          # YOUR CODE: the only function you change

def run(admit=admit, on_at=0, end_s=180, limit_mb=512):
    inst = [dict(up=True, back=0, queue=deque(), busy=[], delay=d)
            for d in (5000, 7000, 9000, 11000)]   # restart times in ms
    turn, rows = 0, []
    ok = bad = shed = kills = 0
    for t in range(end_s * 100):
        now = t * 10
        query_ms = 2000 if 10_000 <= now < 15_000 else 100
        for s in inst:
            if not s["up"] and now >= s["back"]:
                s["up"] = True
            for a in [a for a in s["busy"] if a[1] <= now]:
                s["busy"].remove(a)
                if now - a[0] <= 1000: ok += 1
                else: bad += 1
        for _ in range(3):                        # 300 new requests per second
            live = [s for s in inst if s["up"]]
            if not live: bad += 1; continue
            s = live[turn % len(live)]; turn += 1
            held = len(s["queue"]) + len(s["busy"])
            if now >= on_at and not admit(held): shed += 1; continue
            s["queue"].append(now)
        for s in inst:
            while s["up"] and len(s["busy"]) < 8 and s["queue"]:
                s["busy"].append((s["queue"].popleft(), now + query_ms))
            held = len(s["queue"]) + len(s["busy"])
            if s["up"] and 200 + 5 * held > limit_mb:     # memory in MB
                bad += held; kills += 1
                s["up"], s["back"] = False, now + s["delay"]
                s["queue"].clear(); s["busy"].clear()
        if (t + 1) % 500 == 0:
            rows.append(((t+1)//100, ok/5, bad/5, shed/5, kills,
                         sum(s["up"] for s in inst)))
            ok = bad = shed = kills = 0
    return rows

def show(rows, upto=None):
    print("t(s)  good/s  failed/s  rejected/s  kills  up")
    for t, ok, bad, shed, kills, up in rows:
        if upto is None or t <= upto:
            print(f"{t:>4} {ok:>7.0f} {bad:>9.0f} {shed:>11.0f} {kills:>6} {up:>3}")

if __name__ == "__main__":
    show(run())
```

> [!check]- Answer & Why
>
> 
>
```python
def admit(held):
    return held < 24
```
>
> **Memory bound:** $200 + 5 \times \text{held} \le 512$ gives at most 62 held.
>
> **Deadline bound:** 8 requests are being worked on and the rest wait, draining at 80/s. So $(\text{held} - 8)/80 + 0.1 \le 1$ gives at most 80. Memory is the tighter bound. A limit of 24 leaves a wide margin and gives about 0.3 s latency.
>
| t (s) | good/s | failed/s | rejected/s | kills | up |
| --- | --- | --- | --- | --- | --- |
| 40 | 10 | 290 | 0 | 3 | 0 |
| 45 | 54 | 127 | 109 | 0 | 2 |
| 50 | 243 | 0 | 59 | 0 | 4 |
| 55 | 301 | 0 | 0 | 0 | 4 |
>
> Healthy from the t = 55 row onward. Rejections during recovery are intended: a fast refusal to some users keeps instances alive to serve others.
>
> **Transfer point:** a retry budget would do nothing here, because nobody retries. Find the loop first, then choose the brake.

**You have met the goal if** you placed the origin correctly without starting from the alert, explained the loop with numbers, and your own limit passed the simulation. If A was hard, revisit spans and onset ordering. If B or C was hard, revisit flow versus stock and Little's law.

### Retention Anchors

**Core primitives**

- **Path:** walk down by waiting, order by onset, label, try to disprove.
- **Mitigation order:** add no harm, cut flow, clear stock, verify, repair.
- **Flow and stock:** what keeps arriving, and what has already piled up.

**Causal edges**

- Slow dependency → more work in flight → queue or memory growth.
- Late answers → timeouts → retries → more queue → later answers.
- OOM kill → fewer instances → more load on each → more OOM kills.

**Boundary conditions**

- The alerting service *can* be the origin. Let spans and onsets decide.
- [Inference] Timestamps from different machines and sampled metrics can blur the order, so do not rely on tiny onset gaps.
- Removing the trigger may leave the loop running.
- A limit on new work does not remove work already queued.
- A brake that works for one loop may do nothing for another.
