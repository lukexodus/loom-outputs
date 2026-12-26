## Timeouts, Backoff, and Retry Budgets

### Advance Organizer

**Goal.** By the end you can work out a retry schedule and its worst-case duration, and write a wrapper (a function placed around a tool call) that retries only what is safe to repeat.

**When this applies.** Use it whenever a workflow step calls something outside your program, such as a web API (another program's entry point for requests) or a database.

**What you already have:**

- **Budgets:** code, not the model, stops a run that reaches its limit on steps, tokens, money or clock time.
- **Errors as data:** a tool returns a failure as a structured result, classed *transient* (may go away by itself), *caller-fixable* (change the request) or *permanent* (stop).
- **Branches, loops and errors:** a retry wrapper is a loop with `try/except` and explicit exits.
- **The infinite retry loop:** you saw an agent resend the same failing request with no stop condition. Here you build the stop conditions.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Per-call timeout** | The longest you wait for one attempt before giving up on it |
| **Exponential backoff with random jitter** | The wait limit doubles after each failure, and the actual wait is picked at random below that limit |
| **Retry budget** | A cap on the total number of retries shared by a whole run or service |

In this unit, an **attempt** is any try, including the first. A **retry** is any attempt after the first.

---

> [!question] Entry Prediction  
> A service is overloaded for 2 seconds. It rejects each request in 0.05 s with status 503 ("service unavailable"). Your harness retries immediately, up to 4 attempts.
>
> 
>
```text
t=0.00s  get_order_status(A17) -> 503
t=0.05s  get_order_status(A17) -> 503
t=0.10s  get_order_status(A17) -> ???
```
>
> 1. Does this run succeed?
> 2. What does the service receive if 200 runs do this at once?
> 3. The same wrapper calls `create_refund`. The refund is written, but the reply arrives too late. What happens?

> [!check]- Answer & Why
>
> 1. **No.** All 4 attempts are used up by about 0.2 s. The service recovers at 2 s, long after you gave up.
> 2. **Up to 800 requests** in a fraction of a second, aimed at a service that is already struggling. The retries can make the overload last longer.
> 3. **Up to 4 refunds.** Each "failure" you saw was only a missing reply.
>
> "Immediate retries are harmless" fails three ways: they waste your attempts, add load, and can duplicate writes.

---

### Conceptual Why + Worked Example

#### Why a timeout

Without a timeout, a call that never replies holds the run forever. A step budget does not help, because the step never finishes.

Set the timeout from your traces, comfortably above how long successful calls normally take. If nearly all succeed within 0.8 s, then 2 s leaves room. A timeout that is too short abandons calls that would have worked, and then adds load by retrying them.

A timeout tells you that **you stopped waiting**. It does not tell you that the other side stopped working.

#### Why waits that grow, and why random

A short problem needs a short wait, and a longer problem needs a longer one. You do not know which you have, so you start small and double. A cap stops the wait from growing without limit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Immediate retries compared with backoff during a 2 second outage (svg_diagram)</title>  
<rect x="80" y="30" width="260" height="135" fill="`#d9534f`" fill-opacity="0.15" />  
<text x="210" y="22" text-anchor="middle" fill="currentColor">service overloaded (0 to 2 s)</text>  
<text x="4" y="74" fill="currentColor">Immediate</text>  
<line x1="80" y1="70" x2="600" y2="70" stroke="currentColor" stroke-opacity="0.25" />  
<path d="M80 60V80 M86.5 60V80 M93 60V80 M99.5 60V80" stroke="`#d9534f`" stroke-width="2.5" />  
<text x="110" y="62" fill="currentColor">all 4 attempts used by 0.2 s: fails</text>  
<text x="4" y="134" fill="currentColor">Backoff</text>  
<line x1="80" y1="130" x2="600" y2="130" stroke="currentColor" stroke-opacity="0.25" />  
<path d="M80 120V140 M151.5 120V140 M288 120V140" stroke="`#d9534f`" stroke-width="2.5" />  
<circle cx="554.5" cy="130" r="7" fill="`#2e9e5b`" />  
<text x="115" y="118" text-anchor="middle" fill="currentColor">wait 0.5</text>  
<text x="220" y="118" text-anchor="middle" fill="currentColor">wait 1</text>  
<text x="420" y="118" text-anchor="middle" fill="currentColor">wait 2</text>  
<text x="554.5" y="154" text-anchor="middle" fill="currentColor">4th attempt succeeds</text>  
<line x1="80" y1="180" x2="600" y2="180" stroke="currentColor" />  
<path d="M80 176V184 M210 176V184 M340 176V184 M470 176V184 M600 176V184" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle"><text x="80" y="200">0 s</text><text x="210" y="200">1 s</text><text x="340" y="200">2 s</text><text x="470" y="200">3 s</text><text x="600" y="200">4 s</text></g>  
</svg>

The diagram uses the longest possible waits. Random waits average half as long, so a typical run's 4th attempt would start near 1.9 s and could still fail. Size your waits with that in mind.

**Jitter** is the random part. Without it, 200 runs that failed together wait the same time and return together, in waves. Picking each wait at random between 0 and the limit spreads them out. This version is called *full jitter*.

#### The doubling schedule

Let $b$ be the first wait limit, $c$ the cap, $T$ the per-call timeout and $A$ the maximum number of attempts. The wait limit before retry number $k$ is:

$$
w_k = \min(c,\; b \cdot 2^{k-1})
$$

The worst case is that every attempt uses its whole timeout and every wait is as long as allowed. There are $A$ attempts but only $A-1$ waits:

$$
\text{worst time} = A \cdot T + \sum_{k=1}^{A-1} w_k
$$

The symbol $\sum$ means "add these up." If the cap is never reached, there is a shortcut. Write $S = b + 2b + 4b$. Doubling gives $2S = 2b + 4b + 8b$. Subtracting the first from the second leaves $S = 8b - b = 7b$. In general:

$$
S = b\,(2^{A-1} - 1)
$$

**Worked numbers:** $T = 2$, $A = 4$, $b = 0.5$, $c = 4$. The waits are 0.5, 1 and 2, which total 3.5 s. The worst time is $4 \times 2 + 3.5 = 11.5$ s.

#### The decision the wrapper makes

```mermaid
flowchart TD
    A["Attempt the call, with a timeout"] --> B{"Succeeded?"}
    B -- yes --> OK["Return the result"]
    B -- no --> C{"Error class is transient?"}
    C -- no --> E["Return the error as data"]
    C -- yes --> D{"Contract says safe to repeat?"}
    D -- no --> H["needs_human: do not repeat"]
    D -- yes --> F{"Attempts, retry budget and deadline all allow it?"}
    F -- no --> X["Give up with a clear error"]
    F -- yes --> W["Wait a random time up to the limit"]
    W --> A
```

"Safe to repeat" means that doing the action twice leaves the outside world as it would be after doing it once. A plain status lookup qualifies. Creating a refund, as built here, does not. **If a tool does not declare it, treat the answer as no.** In this unit, mark only reads as safe. The next unit shows how to make writes safe.

#### The complete code

The workflow is fixed in code: read the order status, then refund if the item is damaged. The services and the clock are simulated, so you can run it as a single file.

```python
import json
import random

TIMEOUT, MAX_ATTEMPTS, BASE, CAP = 2.0, 4, 0.5, 4.0   # seconds, count, seconds, seconds

# --- simulated time and simulated services, so the script runs instantly ---
sim = {"now": 0.0}

def clock():
    return sim["now"]

def sleep(seconds):
    sim["now"] += seconds

def fail(error_class, message):
    return {"ok": False, "class": error_class, "message": message}

SCRIPTS = {   # each entry: (seconds the service takes, what it replies)
    "get_order_status": [
        (9.0, None),                                        # hangs
        (0.1, fail("transient", "503 service unavailable")),
        (0.3, {"ok": True, "status": "damaged"}),
    ],
    "create_refund": [(9.0, {"ok": True})],                 # works, but replies too late
}
REFUNDS = []

def simulate(name, timeout):
    takes, reply = SCRIPTS[name].pop(0)
    if takes > timeout:
        sleep(timeout)
        raise TimeoutError
    sleep(takes)
    return reply

def get_order_status(order_id, timeout):
    return simulate("get_order_status", timeout)

def create_refund(order_id, amount, timeout):
    REFUNDS.append((order_id, amount))       # the write happens on the other side
    return simulate("create_refund", timeout)

# --- the contract: written by you, never taken from model text ---
TOOLS = {
    "get_order_status": {"fn": get_order_status, "safe_to_repeat": True},
    "create_refund":    {"fn": create_refund,    "safe_to_repeat": False},
}

# --- the wrapper ---
def call_tool(name, args, run):
    if run["state"] != "running":
        return fail("permanent", "the run has ended")
    contract = TOOLS[name]
    fingerprint = json.dumps([name, args], sort_keys=True)
    while True:
        failures = run["failures"].get(fingerprint, 0)
        wait = 0.0
        if failures > 0:                                     # this attempt is a retry
            if failures >= MAX_ATTEMPTS:
                return fail("permanent", "gave up: attempt cap reached")
            if run["retries_left"] == 0:
                return fail("permanent", "gave up: retry budget spent")
            ceiling = min(CAP, BASE * 2 ** (failures - 1))
            wait = run["jitter"](0, ceiling)
        if clock() + wait + TIMEOUT > run["deadline"]:
            return fail("permanent", "gave up: no time left before deadline")
        if failures > 0:
            run["retries_left"] -= 1
            sleep(wait)

        start = clock()
        try:
            result = contract["fn"](**args, timeout=TIMEOUT)
        except TimeoutError:
            result = fail("transient", "no reply before timeout")
        run["trace"].append(
            f'{name:17} try={failures + 1} waited={wait:.1f}s start={start:.1f}s '
            f'took={clock() - start:.1f}s -> {"ok" if result["ok"] else result["message"]}')

        if result["ok"]:
            run["failures"][fingerprint] = 0
            return result
        if result["class"] != "transient":
            return result                    # same request would fail the same way
        if not contract.get("safe_to_repeat", False):
            run["state"] = "needs_human"     # refuse to repeat
            return fail("permanent", "not repeated: tool is not safe to repeat")
        run["failures"][fingerprint] = failures + 1

def worst_case(low, high):                   # real runs: use random.uniform
    return high

run = {"state": "running", "deadline": 20.0, "retries_left": 3,
       "failures": {}, "trace": [], "jitter": worst_case}

status = call_tool("get_order_status", {"order_id": "A17"}, run)
if status["ok"] and status["status"] == "damaged":
    refund = call_tool("create_refund", {"order_id": "A17", "amount": 450}, run)
    print(refund["message"])

print(*run["trace"], sep="\n")
print("state:", run["state"], "| retries left:", run["retries_left"],
      "| refunds written:", len(REFUNDS), "| time:", f"{clock():.1f}s")
```

#### Why each part is there

| Line or idea | Reason |
| --- | --- |
| `TOOLS` holds `safe_to_repeat` | It is part of the tool's contract. Model text cannot switch it on. |
| `.get(..., False)` | A forgotten declaration means "do not repeat." |
| `fingerprint` | The action fingerprint you know, kept as text instead of a hash. |
| `run["failures"]` | If the model asks for the same failed action again, the count does **not** restart. |
| `run["retries_left"]` | One budget shared by every tool in the run. |
| Deadline check | An attempt starts only if its wait and full timeout still fit. |
| `**args` | Passes the dictionary entries to the tool as named inputs. |
| `needs_human` | Ends the run, so the model gets no chance to call the refund again. |

Retrying needs no model call. It is a fixed rule, so it belongs in code instead of in a model-driven loop.

#### Reading the trace

```text
not repeated: tool is not safe to repeat
get_order_status  try=1 waited=0.0s start=0.0s took=2.0s -> no reply before timeout
get_order_status  try=2 waited=0.5s start=2.5s took=0.1s -> 503 service unavailable
get_order_status  try=3 waited=1.0s start=3.6s took=0.3s -> ok
create_refund     try=1 waited=0.0s start=3.9s took=2.0s -> no reply before timeout
state: needs_human | retries left: 1 | refunds written: 1 | time: 5.9s
```

The read recovered after two retries. The refund timed out and was attempted **once**, so one refund exists. The trace gives you per-tool latency (`took`), time lost to waiting (`waited`) and the reason for each failure.

---

### Faded Example

> [!question] Fill in the gaps  
> **Part A.** With $T = 3$, $A = 5$, $b = 1$ and $c = 5$, list the four wait limits and the worst time.
>
> **Part B.** Now add a 20 s deadline and use the longest waits. How many attempts start?
>
> **Part C.** Complete blanks (1) to (3). The function is called after a failed attempt.
>
> 
>
```python
def next_wait(result, safe_to_repeat, attempt, max_attempts, retries_left,
              now, deadline, timeout, base, cap):
    """Return seconds to wait before the next attempt, or None to stop."""
    if result["class"] != "transient":
        return None
    if ________:                      # (1)
        return None
    if attempt >= max_attempts or retries_left <= 0:
        return None
    ceiling = ________                # (2)
    wait = random.uniform(0, ceiling)
    if ________:                      # (3)
        return None
    return wait
```

> [!check]- Answer & Why  
> **Part A.** The waits are 1, 2, 4 and 5. The fourth would be 8, but the cap makes it 5. The total wait is 12 s, so the worst time is $5 \times 3 + 12 = 27$ s.
>
> **Part B.** Four attempts start.
>
| Attempt | Wait before | Starts | Ends |
| --- | --- | --- | --- |
| 1 | 0 | 0 | 3 |
| 2 | 1 | 4 | 7 |
| 3 | 2 | 9 | 12 |
| 4 | 4 | 16 | 19 |
| 5 | 5 | would be 24 | would be 27, so refused |
>
> **Part C.**
>
> 1. `not safe_to_repeat`: even a transient error must not repeat an unsafe action.
> 2. `min(cap, base * 2 ** (attempt - 1))`: it doubles per failed attempt and never exceeds the cap.
> 3. `now + wait + timeout > deadline`: checking only `now + wait` would let the last attempt run past the deadline.

---

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| **Stacked retry layers** | Your wrapper makes 4 attempts, a library inside makes 3 per attempt, and the model calls 3 times: $4 \times 3 \times 3 = 36$ requests | Let one layer own retries and turn the others off |
| **Long outage** | Backoff cannot fix a service that stays down | Stop on the budget, then use a fallback or a person |
| **Failures that are linked** | If 10% of attempts fail *independently*, all 4 fail with share $0.1^4 = 0.0001$. During an outage they are not independent, so the real share is far higher | Do not treat retries as a guarantee |
| **Service states a wait** | A 429 ("too many requests") or 503 reply may carry a `Retry-After` header, a note saying when to return | Wait at least that long, or give up if it misses the deadline |
| **Library timeout means something else** | In Python's `requests`, `timeout` limits connecting and silent gaps, not the total duration | Check what your library limits |
| **Other error types** | The code above converts only `TimeoutError` | Convert connection errors into structured results too |
| **A write clearly rejected** | The wrapper still will not repeat it, which is cautious and may involve a person unnecessarily | Accept this until the write can be made safe |
| **Reads that cost money** | Safe to repeat, but each attempt may be billed | Count retries against the money budget too |

A retry budget can also cover a whole service. A common form allows retries up to a set share, such as 10%, of recent first attempts. This limits extra load even when thousands of calls fail at once.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A run does three steps: `check_stock` (read), `reserve_item` (creates a reservation row) and `send_email`. Settings: $T = 4$, $A = 4$, $b = 1$, $c = 3$, a run deadline of 16 s and a retry budget of 2.
>
> 1. Ignoring the deadline and budget, what are the wait limits and worst time for `check_stock`?
> 2. With both limits, and every attempt timing out after the longest waits, how many attempts happen, and which limit stops them?
> 3. `reserve_item` times out. A colleague says, "Retry at once, it's only a reservation." What should the code do, and why?
> 4. Without looking back, write `with_retries(action, run, safe_to_repeat=False)`. `action(timeout=...)` returns a result dictionary or raises `TimeoutError`.

> [!check]- Answer & Why
>
> 1. The waits are 1, 2 and 3 (4 is capped to 3), a total of 6 s. The worst time is $4 \times 4 + 6 = 22$ s.
> 2. **Three attempts**, ending at 15 s: 0 to 4, wait 1, 5 to 9, wait 2, 11 to 15. The **retry budget** of 2 is now spent.
> 3. Do not repeat it. End in `needs_human` and do not send the email. The first call may have created the row, so another could reserve a second item. Waiting longer would not change that: backoff protects the service, while the safety declaration protects your data.
> 4. One correct solution:
>
> 
>
```python
import random
import time

def with_retries(action, run, safe_to_repeat=False):
    wait = 0.0
    for attempt in range(1, 5):
        if time.monotonic() + wait + 4.0 > run["deadline"]:   # a forward-only clock
            break
        if attempt > 1:
            if run["retries_left"] == 0:
                break
            run["retries_left"] -= 1
            time.sleep(wait)
        try:
            result = action(timeout=4.0)
        except TimeoutError:
            result = {"ok": False, "class": "transient", "message": "timeout"}
        if result["ok"] or result["class"] != "transient":
            return result
        if not safe_to_repeat:
            run["state"] = "needs_human"
            return {"ok": False, "class": "permanent", "message": "not repeated"}
        wait = random.uniform(0, min(3.0, 1.0 * 2 ** (attempt - 1)))
    return {"ok": False, "class": "permanent", "message": "gave up"}
```
>
> Check yours for a safe default of `False`, a bounded loop, a timeout on every attempt, random waits, a shared budget and a deadline check. This short version does not remember failures between calls. Add the fingerprint count if a model can request the same action again.

> [!question] Transfer: a new case  
> A delivery-routing system starts 300 agent runs at 6:00. Each calls a map service. A vendor library makes 3 attempts internally. Your wrapper makes 3 attempts around it, waiting exactly 1 s each time. The model may call a failed tool up to 3 times in total, and nothing counts across those calls.
>
> The map service goes down. How many requests can it receive? Name the flaws and fix them.

> [!check]- Answer & Why  
> **Worst case:** $300 \times 3 \times 3 \times 3 = 8100$ requests, or 27 per run.
>
| Flaw | Fix |
| --- | --- |
| Three layers multiply | Turn off library retries and count failures across model calls, giving at most $300 \times 3 = 900$ requests |
| Fixed 1 s wait | Double the limit and use random jitter, so runs do not return in waves |
| No shared limit | Give each run a retry budget and deadline, and consider a service-wide retry share |
>
> Treating the lookup as safe to repeat is reasonable if it only reads. It still does not justify unlimited attempts.

---

### Retention Anchors

**Decision triggers**

- A call leaves your program → give it a timeout.
- A failure is transient **and** the tool is declared safe → consider a retry.
- A write that is not declared safe gets no reply → do not repeat it.
- The same action is requested again after failing → keep the old count.

**Invariants (always true in a correct design)**

- Every retry loop has an attempt cap, a retry budget and a deadline.
- Safety comes from the tool contract, never from model text.
- A missing declaration means "not safe."
- $A$ attempts have $A - 1$ waits.

**Common traps**

| Trap | Correction |
| --- | --- |
| "Immediate retries are harmless" | They use up attempts, add load and can duplicate writes |
| "It timed out, so nothing happened" | You only know that you stopped waiting |
| "Backoff makes retrying a write safe" | Delay changes *when* it repeats, not *what* repeating does |
| "Each layer only retries a few times" | Layers multiply |
