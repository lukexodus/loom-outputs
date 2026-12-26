## Retries Without Retry Storms

### Advance Organizer

**Goal.** By the end, you can write retry logic from scratch and calculate how much extra load it creates during an outage, with and without a limit.

**What you already have.**

- **Rate limits:** a token bucket holds an allowance that refills over time, and a gateway that rejects you for exceeding it returns status 429, often with a "retry-after" wait.
- **Timeouts:** separate first-token, inter-token idle and overall-deadline timeouts detect different stalls, and cancelling a request should stop the work downstream too.

**When this applies.** A caller sends an LLM request, and it fails **before any output reaches that caller**.

**Words used here.**

| Term | Meaning |
| --- | --- |
| Request | One thing a user wants done |
| Attempt | One actual send of that request |
| Retry | Any attempt after the first |
| Layer | A piece of software that receives a call and makes its own call onward (unrelated to transformer layers) |
| Retry storm | A flood of extra attempts that adds load to a backend that is already struggling |

> [!question] Entry Prediction  
> Your app calls an LLM gateway, the gateway calls a provider's client library, and the library calls the model backend. **Each of the three layers retries 3 times.** Users send 20 requests per second. The backend goes completely down.
>
> About how many attempts per second can reach the backend: 80, 200, or 1,280? Write down your reasoning before opening the answer.

> [!check]- Answer & Why  
> **Up to 1,280 per second.** Three retries means 4 attempts. Each layer repeats *everything below it*, so the counts multiply: $4 \times 4 \times 4 = 64$, and $20 \times 64 = 1{,}280$.
>
> An answer of 200 comes from adding the retries ($1+3+3+3 = 10$). Adding is wrong because a gateway retry triggers a fresh set of 4 library attempts. An answer of 80 counts only one layer.

---

### Conceptual Why + Worked Example

#### Start with the trace

This is one user request during the outage. Every layer retries **immediately**, and each rejection takes 10 ms. The three middle columns show which attempt each layer is on.

```text
t_ms   request   app   gateway   library   status
   0   r-81       1       1         1       503
  10   r-81       1       1         2       503
  20   r-81       1       1         3       503
  30   r-81       1       1         4       503
  40   r-81       1       2         1       503   <- gateway retries, library starts over
 ...
 630   r-81       4       4         4       503   <- 64th attempt
```

A 503 means "service unavailable". One click produced 64 backend hits in under a second, and the user still got an error.

```mermaid
flowchart LR
    U["1 user request"] -->|"x4"| A["App makes 4 gateway calls"]
    A -->|"x4"| G["Gateway makes 16 library calls"]
    G -->|"x4"| L["Library makes 64 attempts"]
    L --> B["Model backend (down)"]
```

The procedure has four steps: **classify, space, count, cap**.

#### Step 1: Classify the failure

A **retryable** error is one where sending the same request again later has a reasonable chance of a different result. A **non-retryable** error is one where it does not.

| What came back | Retry? | Why |
| --- | --- | --- |
| 429 (rate limited) | Yes, after the stated wait | The bucket refills |
| 503 (unavailable) | Yes | Often temporary |
| 500, 502, 504 (server error, bad reply from upstream, upstream too slow) | Yes, a limited number of times | Often temporary, but some inputs fail every time |
| First-token timeout | Yes, after cancelling the old attempt | It may land on a healthy path |
| 400 (malformed, or prompt too long) | **No** | The same input is still wrong |
| 401, 403 (bad or insufficient credentials) | **No** | Waiting does not grant access |
| Overall deadline passed, or caller cancelled | **No** | Nobody is waiting |

Read the error details as well as the number. A 429 for a request **larger than the whole token bucket** can never succeed, and neither can a 429 that means your paid quota is used up.

#### Step 2: Space the retries

**Why not retry immediately?** Suppose the backend is down for 2 seconds. Three immediate retries, 10 ms each, are all used up within 40 ms. The request fails even though the backend recovers less than 2 seconds later. Immediate retrying does not recover fastest, because it spends every chance while nothing has had time to change.

**Exponential backoff** means the maximum wait doubles after each failure, up to a cap. **Jitter** means you pick the actual wait at random, so callers that failed together do not return together.

$$
\text{ceiling}_n = \min(\text{cap},\ \text{base} \times 2^{\,n-1}), \qquad \text{wait}_n = \text{random between } 0 \text{ and ceiling}_n
$$

Here $n$ is the retry number. With base 1 s and cap 8 s:

| Retry number | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Ceiling | 1 s | 2 s | 4 s | 8 s | 8 s |
| Average wait (half the ceiling) | 0.5 s | 1 s | 2 s | 4 s | 4 s |

**Why jitter?** Say 200 requests fail at the same instant. The backend admits requests through a bucket holding 50, refilled at 50 per second, and has already recovered.

```text
arrivals in:       0–1 s   1–2 s   2–3 s   3–4 s   exactly 4.0 s
all wait 4 s         0       0       0       0         200   -> 50 admitted, 150 rejected
random 0–4 s        ~50     ~50     ~50     ~50          0   -> nearly all admitted
```

Think of a shop door after a brief closure. The **shoppers** are your callers and the **shop door** is the backend. Everyone returning at the **same instant** jams it, while **staggered times** let people through.

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![Two panels of one shop door. On the left, a crowd arriving at once is stuck in the doorway. On the right, the same number of people arrive at spaced intervals and pass through.](Attachments/ch06_it04_v1.png)
*Same crowd, same door: only the return timing differs. Jitter produces the staggered case.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

The analogy breaks in one important way: shoppers can see the crowd and hang back, but software callers cannot see each other. The randomness has to be built into each caller.

If the server sends retry-after, treat it as the **minimum** and add the jitter on top: $\text{wait} = \text{retry after} + \text{random}(0, \text{ceiling})$. Everyone who received the same retry-after would otherwise return together.

#### Step 3: Count the multiplication

If layer $i$ makes up to $A_i$ total attempts, the worst case for one request is:

$$
\text{load multiplier} = A_1 \times A_2 \times \dots \times A_k
$$

**Why it looks harmless on a good day.** Let 10% of attempts fail at random. One layer then sends $100 + 10 + 1 + 0.1 = 111.1$ attempts per 100 requests. A layer above it sees a failure only when all 4 attempts fail (about 1 in 10,000), so three layers still send about 111.

**During a full outage** every attempt fails, so every layer uses every retry: $4^3 = 64$. Retries at every layer are not harmless. Their cost is hidden until the worst moment.

**Backoff changes when attempts happen, not how many.** It also keeps requests alive longer. Using average waits and ignoring the rejection time:

| Layer | Time until it gives up |
| --- | --- |
| Library | $0.5+1+2 = 3.5$ s |
| Gateway | $4 \times 3.5 + 3.5 = 17.5$ s |
| App | $4 \times 17.5 + 3.5 = 73.5$ s |

Little's Law, $L = \lambda W$ (requests in flight = arrival rate × time in system), then shows the pile-up. Normally, with 3 s per request, $L = 20 \times 3 = 60$. In the outage, $L = 20 \times 73.5 = 1{,}470$. A 30 s overall deadline, passed down to every layer, would limit this to $20 \times 30 = 600$ and cut off some of the 64 attempts.

#### Step 4: Cap the total with a retry budget

A **retry budget** limits retries to a fraction of first attempts across *all* requests, for example 10%. A per-request limit asks "has this request tried too often?" A budget asks "is this layer retrying too much overall?"

With budget fraction $b$, a layer sends at most about $(1+b)$ times what it receives:

| Design at 20 requests/s, full outage | Multiplier | Backend attempts/s |
| --- | --- | --- |
| 3 layers, 3 retries each, no budget | $4^3 = 64$ | 1,280 |
| 3 layers, each with a 10% budget | $1.1^3 = 1.331$ | about 26.6 |
| Only one layer retries, 10% budget | $1.1$ | 22 |

These are sustained rates. A budget that has saved up some unused allowance permits a small extra burst at the start.

#### The complete logic

The budget is a small token bucket. Each first attempt earns 1 credit, and each retry costs 10, which gives 10%. Whole numbers avoid rounding errors. `send` is a function you pass in; it makes one attempt, cancels it on timeout, and returns a dictionary.

```python
import random   # random numbers, for jitter
import time     # a clock and a pause

# Only these are worth another try
RETRYABLE = {429: True, 500: True, 502: True, 503: True, 504: True,
             "first_token_timeout": True}

MAX_ATTEMPTS = 4                  # 1 first attempt + 3 retries
EARN, COST, BANK = 1, 10, 100     # 10% budget, at most 10 retries saved up
budget = {"credit": 0}            # shared by all requests in this process

def backoff_wait(retry_number, base, cap, retry_after):
    ceiling = min(cap, base * 2 ** (retry_number - 1))   # ** means "to the power of"
    return retry_after + random.uniform(0, ceiling)      # random number in the range

def call_with_retries(send, request, deadline):
    budget["credit"] = min(BANK, budget["credit"] + EARN)    # earned once per request
    for attempt in range(1, MAX_ATTEMPTS + 1):               # 1, 2, 3, 4
        result = send(request, deadline)
        if result["status"] not in RETRYABLE:
            return result        # success, or resending cannot help
        if result.get("never_fits", False):   # .get reads a key, or uses the default
            return result        # rate or quota error that waiting will not fix
        if attempt == MAX_ATTEMPTS:
            return result        # per-request limit
        wait = backoff_wait(attempt, 1.0, 8.0, result.get("retry_after", 0))
        if time.monotonic() + wait >= deadline:   # clock that only moves forward
            return result        # the wait would use up the remaining time
        if budget["credit"] < COST:
            return result        # budget spent: fail now
        budget["credit"] = budget["credit"] - COST
        time.sleep(wait)         # pause, then loop to the next attempt
```

The order matters. All the reasons to stop are checked **before** spending credit or sleeping.

---

### Faded Example

**Part A.** Settings: base 0.5 s, cap 5 s, 4 attempts maximum, each retry costs 10 credits. Row 1 is done. Fill in rows 2–5.

| Row | Error | Failed attempt | Time left | Credit | Retry? Wait range? |
| --- | --- | --- | --- | --- | --- |
| 1 | 503 | 1 | 19 s | 40 | Yes, 0–0.5 s, credit becomes 30 |
| 2 | 400, prompt too long | 1 | 19 s | 40 | ? |
| 3 | 429, retry-after 3 s | 3 | 15 s | 25 | ? |
| 4 | 503 | 2 | 18 s | 7 | ? |
| 5 | 429, retry-after 30 s | 1 | 12 s | 90 | ? |

**Part B.** A document pipeline receives 50 requests/s. Its orchestrator retries 2 times, its gateway 3 times, and its client library once.

1. Worst-case multiplier with no budget: ___ × ___ × ___ = ___, so ___ attempts/s.
2. With a 10% budget at all three layers: ___ attempts/s.

**Part C.** Change the code to a **5%** budget that saves up at most 10 retries: `EARN, COST, BANK = 1, ___, ___`.

> [!question] Complete Parts A, B and C  
> Write your answers, including one reason for each row.

> [!check]- Answer & Why  
> **Part A**
>
> - **Row 2: stop.** The input itself is wrong, so resending it changes nothing. Credit stays 40.
> - **Row 3: retry after 3–5 s.** The ceiling is $\min(5,\ 0.5 \times 2^2) = 2$, added to the 3 s minimum. Credit becomes 15.
> - **Row 4: stop.** The error is retryable, but 7 credits cannot pay for a retry costing 10. A retryable error gives *permission*, not an obligation.
> - **Row 5: stop.** Waiting at least 30 s exceeds the 12 s left. Retrying earlier would ignore the server's instruction.
>
> **Part B**
>
> 1. $3 \times 4 \times 2 = 24$, so $50 \times 24 = 1{,}200$ attempts/s. Convert retries to total attempts (add 1) before multiplying.
> 2. $50 \times 1.1^3 = 66.55$ attempts/s.
>
> **Part C:** `COST = 20`, because 1 retry per 20 first attempts is 5%. `BANK = 200`, because $10 \times 20 = 200$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The step has a real-world effect (sends an email, charges a card) | A timeout does not prove it failed, so a retry may do it twice | Retry only if you can check whether it already happened, or repeating it is safe |
| Old attempt not cancelled | Two copies run, using capacity and possibly costing money twice | Cancel before retrying |
| Backend slow rather than down | Timeouts trigger retries, which add work and slow it further | Keep the budget, and check that timeouts fit the workload |
| Very low traffic | Little credit is earned, so isolated failures may get no retry | Allow a small minimum number of retries per time window |
| Several gateway replicas | Each keeps its own credit, so 4 replicas can save up $4 \times 10 = 40$ retries | Include this in the worst case, or share the budget |
| Many requests updating the credit at once | Simultaneous updates can corrupt the count | Make "check and spend" one uninterruptible step |
| Normal failure rate near the budget | At 10% failures, one layer wants 11.1 retries per 100 but a 10% budget grants 10 | Measure the normal failure rate and choose the budget deliberately |

A budget does **not** repair an outage. Most requests still fail; they fail quickly and stop adding load.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write it and count it  
> A chat product has an app (1 retry), a gateway (2 retries) and a client library (2 retries). Users send 30 requests/s.
>
> 1. In a full outage with no budget, how many attempts per second can reach the backend?
> 2. You disable retries in the app and library, and give the gateway a 20% budget. What is the sustained rate?
> 3. Without looking back, write the gateway function: 3 total attempts, base 0.25 s, cap 2 s, retry-after and deadline respected, 20% budget saving up at most 10 retries.

> [!check]- Answer & Why
>
> 1. $2 \times 3 \times 3 = 18$, so $30 \times 18 = 540$ attempts/s.
> 2. $30 \times 1.2 = 36$ attempts/s. One layer owns retrying, so nothing multiplies.
> 3. One valid solution:
>
> 
>
```python
import random
import time

RETRYABLE = {429: True, 500: True, 502: True, 503: True, 504: True,
             "first_token_timeout": True}
budget = {"credit": 0}

def call(send, request, deadline):
    budget["credit"] = min(50, budget["credit"] + 1)
    for attempt in range(1, 4):
        result = send(request, deadline)
        if result["status"] not in RETRYABLE or result.get("never_fits", False):
            return result
        if attempt == 3:
            return result
        ceiling = min(2.0, 0.25 * 2 ** (attempt - 1))
        wait = result.get("retry_after", 0) + random.uniform(0, ceiling)
        if time.monotonic() + wait >= deadline or budget["credit"] < 5:
            return result
        budget["credit"] = budget["credit"] - 5
        time.sleep(wait)
```
>
> Check yourself on five points: it classifies first, earns credit **once per request** (not per attempt), adds jitter on top of retry-after, respects the deadline, and limits both per request and overall.

> [!question] Transfer: an agent that restarts  
> An agent workflow makes 8 model calls in order. Each call may be attempted 3 times. If any call still fails, the whole workflow restarts once from step 1. Step 8's backend is down; steps 1–7 succeed. Each successful call costs $0.02, and failed calls are free.
>
> How many calls are made, what do you pay, and what would you change?

> [!check]- Answer & Why  
> Each run makes 7 successful calls plus 3 failed attempts, or 10 calls. Two runs make **20 calls**, with 14 billed: $14 \times 0.02 =$ **$0.28**, and no finished result.
>
> The restart is a **retry layer**, even though nobody called it one. It multiplies attempts at step 8 ($2 \times 3 = 6$) and also buys steps 1–7 a second time. Save each completed step's result and retry only the failed step. That gives 10 calls and $0.14. The workflow still fails while the backend is down, but it stops paying for repeated work.

---

### Retention Anchors

**Decision triggers**

- A call failed: **can a later identical send succeed, and is someone still waiting?** If either answer is no, stop.
- Adding retry code: **find every other layer that already retries**, including library defaults and workflow restarts. Prefer one owner.
- Server says retry-after: wait at least that long, plus jitter.

**Invariants**

- Total attempts = retries + 1.
- Across layers, attempts **multiply**.
- Backoff controls *when*, jitter controls *how bunched*, the budget controls *how many*.
- Longer time in system means more requests in flight ($L = \lambda W$).

**Error traps**

- "Retry immediately to recover fastest." This burns every chance before anything changes.
- "A few retries per layer are harmless." That is $4^3 = 64$ in an outage.
- "We have exponential backoff, so we're safe." You still need jitter and a budget.
