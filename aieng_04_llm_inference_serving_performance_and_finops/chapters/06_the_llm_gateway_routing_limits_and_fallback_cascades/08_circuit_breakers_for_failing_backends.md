## Circuit Breakers for Failing Backends

### Advance Organizer

**Goal.** By the end you can implement a three-state circuit breaker and trace it through an outage, saying when traffic stops, when it is tested, and when it returns.

**Prerequisite refresher.** An ordered fallback chain tries backend A, then backend B, then returns a degraded-mode response, so one failure does not end the request.

**When this applies.** Use a breaker when a **backend** (a model server or provider your gateway sends requests to) can stay broken for many seconds or minutes, and many requests keep arriving during that time.

Here is what that looks like in a gateway log. Backend A has started hanging: it accepts requests and sends nothing back.

```text
start     request  backend  attempt  outcome
12:00:00  r881     A        1        first-token timeout after 5 s
12:00:06  r881     A        2        first-token timeout after 5 s
12:00:13  r881     A        3        first-token timeout after 5 s
12:00:18  r881     B        1        200, first token after 0.6 s
```

The user behind `r881` waited **18.6 s** for the first token.

> [!question] Entry Prediction  
> The team adds a retry budget, so retries are now rare (at most about 10% extra attempts). Backend A keeps hanging. What time to first token (TTFT) does a typical request see **five minutes** into the outage? Is it better than in the first minute?

> [!check]- Answer & Why  
> About **5.6 s**: a 5 s timeout on A, then 0.6 s on B. It is no better than in the first minute.
>
> **Why:** the retry budget removes most second and third attempts, but every new request still makes its *first* attempt on A. Nothing remembers that the previous thousand requests failed there, so each request discovers the outage again.

### Conceptual Why + Worked Example

#### Why retries cannot do this job

It is tempting to think that retries protect users from a broken backend. Retries help when a failure is **brief and random**, so that a second try is likely to succeed. When the backend is down, the second try fails too.

Little's Law shows the cost. Suppose $\lambda = 4$ requests arrive per second, and $W$ is the time each one spends stuck on A.

| Gateway policy | Time on A, $W$ | Requests in flight on A, $L = \lambda \times W$ |
| --- | --- | --- |
| 3 attempts (5 + 1 + 5 + 2 + 5; the 1 and 2 are backoff) | 18 s | $4 \times 18 = 72$ |
| Retry budget, mostly 1 attempt | about 5 s | about $4 \times 5 = 20$ |
| A is skipped | 0 s | $4 \times 0 = 0$ |

The third row is what we want. A **circuit breaker** is a small piece of shared memory in the gateway that says, "A has been failing, so do not send it this request." Skipping at once and moving to the fallback is called **failing fast**.

This builds on your retry budget rather than replacing it. The budget limits **extra** attempts. The breaker can also stop **first** attempts.

#### The three states

A **state** is the mode the breaker is in right now. It is always in exactly one.

| State | What happens to a new request | How it leaves this state |
| --- | --- | --- |
| **Closed** | Goes to A, and the result is recorded | Too many failures → Open |
| **Open** | Skips A and goes to the fallback | A waiting period (**cooldown**) ends → Half-open |
| **Half-open** | One trial request at a time goes to A; others skip it | Enough trials succeed → Closed. Any trial fails → Open |

The names come from electrical switches and can feel backwards. A **closed** circuit is connected, so traffic flows. An **open** circuit is broken, so traffic stops.

```mermaid
stateDiagram-v2
    state "Half-open" as HalfOpen
    [*] --> Closed
    Closed --> Open : failure rate reaches threshold
    Open --> HalfOpen : cooldown has passed
    HalfOpen --> Open : a probe fails
    HalfOpen --> Closed : enough probes succeed
```

A **probe request** is one of those trial requests. It answers "has A recovered?" while risking only one request instead of all of them. It is usually a real user request, so if it fails, the gateway sends it on to B.

#### When to trip

To **trip** is to move from closed to open. The gateway looks at a **window** of recent results, here the last 10 attempts:

$$
\text{failure rate} = \frac{\text{failures in window}}{\text{results in window}}
$$

The **failure-rate trip threshold** is the rate at which the breaker trips. We also require a minimum number of results, because 1 failure out of 1 request is "100% failure" and proves very little.

These settings are illustrative choices, not standard defaults:

| Setting | Value |
| --- | --- |
| Window | last 10 results |
| Minimum results before judging | 5 |
| Trip threshold | 50% |
| Cooldown | 30 s |
| Successful probes in a row needed to close | 2 |

#### Worked example: the code

Each attempt ends in one of three ways. `True` means success. `False` means the backend failed (connection error, 503, timeout). `None` (Python's "no value") means **no verdict**, such as a user cancelling or a 400 error caused by a bad request. In this design, 429 also gets `None` and is left to your retry-after handling.

```python
WINDOW, MIN_RESULTS, THRESHOLD = 10, 5, 0.5
COOLDOWN_S, PROBES_TO_CLOSE = 30, 2

def new_breaker():
    # One dictionary holds everything the breaker remembers
    return {"state": "closed", "results": [], "opened_at": 0,
            "probe_busy": False, "probe_successes": 0}

def trip(b, now):
    b["state"] = "open"
    b["opened_at"] = now          # the cooldown is timed from here

def allow(b, now):
    """Before each attempt: returns "normal", "probe", or "skip"."""
    if b["state"] == "closed":
        return "normal"
    if b["state"] == "open":
        if now - b["opened_at"] < COOLDOWN_S:
            return "skip"         # fail fast
        b["state"] = "half_open"  # cooldown is over
        b["probe_successes"] = 0
    if b["probe_busy"]:
        return "skip"             # only one probe at a time
    b["probe_busy"] = True
    return "probe"

def record(b, kind, ok, now):
    """After each attempt: ok is True, False, or None."""
    if kind == "probe":
        b["probe_busy"] = False   # always free the slot, even for None
        if ok is None:
            return
        if ok == False:
            trip(b, now)          # still broken: new cooldown
            return
        b["probe_successes"] += 1
        if b["probe_successes"] >= PROBES_TO_CLOSE:
            b["state"] = "closed"
            b["results"] = []     # forget the outage
        return
    if ok is None or b["state"] != "closed":
        return                    # no verdict, or a late result after a trip
    b["results"].append(ok)
    if len(b["results"]) > WINDOW:
        b["results"].pop(0)       # drop the oldest result
    failures = b["results"].count(False)
    enough = len(b["results"]) >= MIN_RESULTS
    if enough and failures / len(b["results"]) >= THRESHOLD:
        trip(b, now)
```

`allow` runs before **every** attempt, retries included. So a retry loop also stops reaching A once the breaker trips.

#### Worked example: stepping through an outage

A request arrives every 2 s. A is broken from $t = 11$ to $t = 65$ and returns a 503 immediately. To keep the trace readable, each result is known before the next request arrives.

```python
b = new_breaker()
for t in range(0, 86, 2):                # t = 0, 2, 4, ... 84
    backend_is_down = 11 <= t < 65
    kind = allow(b, t)
    if kind != "skip":
        record(b, kind, not backend_is_down, t)
    print(t, kind, b["state"])
```

| $t$ (s) | Sent to A? | Window after | State after | Why |
| --- | --- | --- | --- | --- |
| 0–10 | yes, 6 successes | 0 of 6 failed | closed | A is healthy |
| 12 | yes, fails | 1/7 = 14% | closed | Below 50% |
| 14 | yes, fails | 2/8 = 25% | closed | Below 50% |
| 16 | yes, fails | 3/9 = 33% | closed | Below 50% |
| 18 | yes, fails | 4/10 = 40% | closed | Below 50% |
| 20 | yes, fails | 5/10 = 50% | **open** | Oldest success drops out; threshold reached |
| 22–48 | no | unused | open | Cooldown lasts until $20 + 30 = 50$ |
| 50 | **probe**, fails | unused | open | Still broken; wait until $50 + 30 = 80$ |
| 52–78 | no | unused | open | A recovered at 65, but the breaker does not know yet |
| 80 | **probe**, succeeds | unused | half-open | 1 of 2 successes |
| 82 | **probe**, succeeds | cleared | **closed** | 2 of 2 successes |
| 84 | yes, succeeds | 0 of 1 failed | closed | Normal service |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 190" width="100%" role="img" aria-label="Breaker outage timeline (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Breaker outage timeline (svg_diagram)</title>  
 <text x="40" y="18">Backend A health</text>  
 <rect x="40" y="26" width="82.5" height="20" fill="`#2e9e5b`" fill-opacity="0.35" />  
 <rect x="122.5" y="26" width="405" height="20" fill="`#d64545`" fill-opacity="0.4" />  
 <rect x="527.5" y="26" width="157.5" height="20" fill="`#2e9e5b`" fill-opacity="0.35" />  
 <text x="325" y="40" text-anchor="middle">broken (11 to 65 s)</text>  
 <text x="40" y="76">Breaker state</text>  
 <rect x="40" y="84" width="150" height="28" fill="`#2e9e5b`" fill-opacity="0.35" stroke="currentColor" />  
 <rect x="190" y="84" width="225" height="28" fill="`#d64545`" fill-opacity="0.4" stroke="currentColor" />  
 <rect x="415" y="84" width="225" height="28" fill="`#d64545`" fill-opacity="0.4" stroke="currentColor" />  
 <rect x="640" y="84" width="15" height="28" fill="`#d99a1e`" fill-opacity="0.55" stroke="currentColor" />  
 <rect x="655" y="84" width="30" height="28" fill="`#2e9e5b`" fill-opacity="0.35" stroke="currentColor" />  
 <text x="115" y="102" text-anchor="middle">closed</text>  
 <text x="302" y="102" text-anchor="middle">open</text>  
 <text x="527" y="102" text-anchor="middle">open</text>  
 <text x="190" y="130" text-anchor="middle">trip</text>  
 <text x="415" y="130" text-anchor="middle">probe fails</text>  
 <text x="627" y="130" text-anchor="middle">probes succeed</text>  
 <line x1="40" y1="145" x2="685" y2="145" stroke="currentColor" />  
 <text x="40" y="164" text-anchor="middle">0</text>  
 <text x="190" y="164" text-anchor="middle">20</text>  
 <text x="415" y="164" text-anchor="middle">50</text>  
 <text x="527.5" y="164" text-anchor="middle">65</text>  
 <text x="640" y="164" text-anchor="end">80</text>  
 <text x="655" y="164" text-anchor="start">82</text>  
 <text x="360" y="184" text-anchor="middle">time (s)</text>  
</svg>

**What the breaker bought.** There were 27 requests during the outage. With 3 attempts each and no breaker, A would have received $27 \times 3 = 81$ failing attempts. With the breaker it received **6**: five before the trip and one probe.

**What it cost.** A was healthy again at 65 s, but normal traffic did not return until after 82 s.

### Faded Example

Fill in the blanks. New settings: window **5**, minimum **4**, threshold **75%**, cooldown **20 s**, **2** successful probes to close. Requests arrive every 3 s. A recovers at $t = 45$. S means success and F means failure.

| $t$ (s) | Result | What you know |
| --- | --- | --- |
| 0, 3, 6, 9 | S, F, S, F | Closed; 2/4 = 50% |
| 12 | F | (a) rate = ___ ; trip? ___ |
| 15 | F | (b) rate = ___ ; trip? ___ |
| next | skipped | (c) first probe is at $t$ = ___ |
| that probe | F | (d) next probe is at $t$ = ___ |
| that probe and the next request | S, S | (e) breaker closes at $t$ = ___ |

(f) Complete the line of code that decides to trip:

```text
if ______________ and ______________:
    trip(b, now)
```

> [!question] Faded Steps  
> Write down (a) through (f) before opening the key.

> [!check]- Answer & Why
>
> - **(a)** 3/5 = 60%. No trip, because it is below 75%.
> - **(b)** 4/5 = 80%. Trip. The window holds only 5 results, so the success from $t = 0$ has dropped out, leaving F, S, F, F, F.
> - **(c)** $t = 36$. The cooldown ends at $15 + 20 = 35$, and the first request at or after 35 arrives at 36. The breaker changes state only when a request calls `allow`.
> - **(d)** $t = 57$. The failed probe at 36 starts a **new** cooldown that ends at 56. The next request is at 57.
> - **(e)** $t = 60$. The probe at 57 is success 1, and the probe at 60 is success 2.
> - **(f)** `len(b["results"]) >= MIN_RESULTS` and `failures / len(b["results"]) >= THRESHOLD`. The first prevents judging on too little evidence; the second measures how bad things are.

### Boundary Conditions & Failure Modes

#### The breaker learns only from finished attempts

With a hanging backend, a failure is known only when its timeout fires. Take $\lambda = 4$ per second, a 5 s timeout, a 10-result window full of successes, and a 50% threshold. The first failure arrives 5 s into the outage, and the fifth about 1 s later. By then roughly $4 \times 6 = 24$ requests have already been sent to A.

A breaker therefore **needs timeouts**. Without them, a hung request produces no result to count. It protects later requests, not the first ones.

#### Other ways it goes wrong

| Situation | What breaks | Response |
| --- | --- | --- |
| Very little traffic | Reaching the minimum takes minutes, and the window holds old results | Lower the minimum, or expire old results by age |
| Threshold too low | A few random errors block a healthy backend | Raise the threshold or the minimum |
| Threshold too high | A backend failing 40% of the time may stay closed under a 50% threshold | Choose it from the failure rate you can tolerate |
| Probe is a tiny "ping" | The ping succeeds while long prompts still fail | Probe with realistic requests |
| One breaker for all backends | A's failures block healthy B | Keep one breaker per backend and model |
| Several gateway replicas | Each learns and probes separately | Expect different states, or share the state |
| A probe never reports back | The breaker stays half-open and skips everyone | Call `record` on every way an attempt can end, and enforce an overall deadline |
| Fallback is weak or limited | B now gets all the traffic and may return 429 | Keep a degraded-mode response at the end of the chain |
| Stream fails partway | Recording it cannot repair that answer | Handle it as a failure after streaming has started |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Trace it  
> Window 6, minimum 4, threshold 50%, cooldown 15 s, 2 successful probes to close. Requests arrive at $t = 0, 4, 8, \dots$ A returns an immediate 503 from $t = 10$ until $t = 40$.
>
> Find (1) when the breaker trips, (2) every probe time and result, (3) when it closes, and (4) how many failed attempts reached A, with no retries.

> [!check]- Answer & Why
>
> 1. **Trips at 20.** Requests at 0, 4, 8 succeed. At 12 the rate is 1/4 = 25%, at 16 it is 2/5 = 40%, and at 20 it is 3/6 = 50%.
> 2. **Probes:** 36 fails, 52 succeeds, 56 succeeds. The first cooldown ends at 35, so 36 is the first eligible request. A is still down, so a new cooldown runs until 51, making 52 the next probe.
> 3. **Closes at 56**, after the second success in a row.
> 4. **4 failed attempts:** at 12, 16, 20, and 36. Requests at 24, 28, 32, 40, 44, and 48 skipped A.

> [!question] Problem 2: A new case  
> A gateway's bill jumps. Its breaker for cheap backend A was open for 40% of the last hour, yet A returned no 503s or timeouts. The log shows bursts of **400** errors from one workflow sending malformed requests, and the code records every non-200 status as `False`.
>
> Traffic is 50 requests per minute, each with 4,000 input and 500 output tokens. Illustrative prices per million input / output tokens are A: $0.50 / $1.50, and B (fallback): $3 / $15.
>
> What is wrong, what is the fix, and what did the hour's fallback traffic cost in extra money? Ignore probes.

> [!check]- Answer & Why  
> **Cause:** a 400 says the *request* is bad, not that A is unhealthy. One workflow's bug tripped a breaker shared by everyone, pushing healthy traffic to the expensive model.
>
> **Fix:** record 400 as `None` (no verdict), do not retry or fall back on it, and return the error to the workflow that sent it. Also raise an alert when a breaker opens.
>
> **Cost per request:**
>
> - A: $(4000 \times 0.50 + 500 \times 1.50) / 1{,}000{,}000 = \$0.00275$
> - B: $(4000 \times 3 + 500 \times 15) / 1{,}000{,}000 = \$0.0195$
>
> **Requests sent to B:** $50 \times 60 \times 0.40 = 1{,}200$.
>
> **Extra cost:** $1{,}200 \times (0.0195 - 0.00275) = \$20.10$ for the hour.
>
> **Why it matters:** fallback can keep users served while quietly multiplying the price of each request, here by about 7 times.

### Retention Anchors

**Decision triggers**

- A failure is brief and random → **retry**, within the retry budget.
- A backend keeps failing across many requests → **break the circuit**.
- The breaker is open → **use the fallback chain at once**.

**Invariants**

- Closed means traffic flows. Open means it does not.
- Trip only when there are enough results **and** the failure rate reaches the threshold.
- Open never goes straight to closed; it passes through half-open probes.
- Only failures that say something about backend health count.

**Common error traps**

- "Retries are enough." Each new request still pays for the outage.
- Treating the breaker as a replacement for timeouts.
- Counting 400s or user cancellations as backend failures.
- Assuming traffic returns the moment the backend recovers. It waits for the cooldown and the probes.
