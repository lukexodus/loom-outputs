## Backoff, Jitter and Retry Budgets

### Advance Organizer

**Goal.** You will write a retry wrapper (a function that surrounds a call and decides whether to try it again). You will also predict how many requests land on a struggling service, and when.

**Two earlier traces, two different problems:**

| Earlier trace | What hurt | Question | Tool in this unit |
| --- | --- | --- | --- |
| ch01.it02, the retry storm | Too many attempts in total | How *much*? | Retry budget |
| ch01.it03, the thundering herd | Many attempts at the same instant | How *bunched*? | Jitter |

**Prerequisite refreshers**

- **ch06.it02:** retries multiply across layers, so three layers making up to 4 attempts each can send $4^3 = 64$ attempts to the bottom service.
- **ch01.it03:** clients released by the same event act at the same time and hit a service as one spike.

**When this procedure applies.** A caller gets a **retryable** error (one that may succeed later, such as "temporarily unavailable"), the operation is safe to repeat (idempotent), and time remains before the caller's deadline.

> [!question] Entry Prediction  
> 1,000 workers call a service at the same instant, $t = 0$. It is down for 10 seconds and errors come back almost instantly. Each worker waits 1 s, then 2 s, then 4 s before its three retries. Doubling waits like this is called **exponential backoff**.
>
> After $t = 0$, what is the largest number of requests arriving in any 100 ms slice: about 100, about 330, or about 1,000?

> [!check]- Answer & Why  
> **About 1,000.** Every worker failed at the same moment and follows the same schedule, so all of them retry at $t=1$, again at $t=3$, and again at $t=7$.
>
> Backoff changes *when* the group returns. It does not split the group up. The belief that backoff alone spreads synchronized clients apart is false.

### Conceptual Why + Worked Example

#### Step 1: Back off, to leave longer gaps

An immediate retry meets the same fault that caused the failure. Waiting longer after each failure means each client sends fewer attempts per second while the fault lasts.

The wait before retry number $n$ is:

$$
w_n = \min(\text{cap},\ \text{base} \times 2^{\,n-1})
$$

- **base** is the first wait.
- **cap** is the longest wait you allow, so that doubling does not grow without limit.

With base = 1 s and cap = 8 s, the waits are 1, 2, 4, 8, 8, and so on.

#### Step 2: Add jitter, to split the group

**Jitter** is deliberate randomness in the wait. The version used here, called **full jitter**, picks any value between zero and the backoff wait:

$$
\text{delay}_n = \text{random between } 0 \text{ and } w_n
$$

Now $w_n$ is a **window**. Workers that failed together choose different points inside it.

To predict a burst, take $N$ clients, a time slice of width $b$, and a window $w_n$ at least as wide as the slice:

$$
\text{arrivals per slice} \approx N \times \frac{b}{w_n}
$$

For the trace above, with $N = 1000$ and $b = 0.1$ s:

| Retry | Window | No jitter: per slice | Full jitter: expected | One simulated run: peak |
| --- | --- | --- | --- | --- |
| 1 | 1 s | 1,000 | $1000 \times 0.1/1 = 100$ | 117 |
| 2 | 2 s | 1,000 | 50 | 56 |
| 3 | 4 s | 1,000 | 25 | 38 |

Two things to notice:

- **Randomness is lumpy.** The formula gives a typical height, and real peaks sit somewhat above it.
- **Rounds overlap.** A worker that drew a short first wait can send retry 2 while another has not yet sent retry 1. Around $t = 1$ s, add them: about $100 + 50 = 150$. The simulated overall peak was 154.

Later retries spread even more than the formula says, because each one carries the randomness of all the earlier waits.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 360" role="img" aria-label="Retry arrivals per 100 millisecond slice, without and with full jitter (svg_diagram)" style="width:100%;height:auto">  
<title>Retry arrivals: backoff only versus backoff with full jitter (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="60" y="20" font-weight="bold">Backoff only: three spikes of 1,000 (svg_diagram)</text>  
<text x="60" y="200" font-weight="bold">Backoff + full jitter: same 3,000 retries, peak 154</text>  
<text x="143" y="36" text-anchor="middle">1,000</text>  
<text x="303" y="36" text-anchor="middle">1,000</text>  
<text x="623" y="36" text-anchor="middle">1,000</text>  
<text x="60" y="166" text-anchor="middle">0 s</text>  
<text x="140" y="166" text-anchor="middle">1 s</text>  
<text x="300" y="166" text-anchor="middle">3 s</text>  
<text x="620" y="166" text-anchor="middle">7 s</text>  
<text x="60" y="336" text-anchor="middle">0 s</text>  
<text x="140" y="336" text-anchor="middle">1 s</text>  
<text x="300" y="336" text-anchor="middle">3 s</text>  
<text x="620" y="336" text-anchor="middle">7 s</text>  
<text x="340" y="354" text-anchor="middle">time since the shared failure (both panels use the same height scale)</text>  
</g>  
<path d="M60 150H660M60 320H660" stroke="currentColor" fill="none" />  
<path fill="`#d9534f`" d="M140.0 150v-110.0h7.0v110.0zM300.0 150v-110.0h7.0v110.0zM620.0 150v-110.0h7.0v110.0z" />  
<path fill="`#3b82c4`" d="M60.0 320v-11.2h7.0v11.2zM68.0 320v-13.9h7.0v13.9zM76.0 320v-14.7h7.0v14.7zM84.0 320v-12.9h7.0v12.9zM92.0 320v-13.2h7.0v13.2zM100.0 320v-15.9h7.0v15.9zM108.0 320v-14.8h7.0v14.8zM116.0 320v-15.9h7.0v15.9zM124.0 320v-16.9h7.0v16.9zM132.0 320v-16.4h7.0v16.4zM140.0 320v-6.2h7.0v6.2zM148.0 320v-6.4h7.0v6.4zM156.0 320v-6.3h7.0v6.3zM164.0 320v-6.8h7.0v6.8zM172.0 320v-6.3h7.0v6.3zM180.0 320v-6.2h7.0v6.2zM188.0 320v-6.8h7.0v6.8zM196.0 320v-7.2h7.0v7.2zM204.0 320v-6.5h7.0v6.5zM212.0 320v-8.4h7.0v8.4zM220.0 320v-5.6h7.0v5.6zM228.0 320v-5.6h7.0v5.6zM236.0 320v-5.9h7.0v5.9zM244.0 320v-5.7h7.0v5.7zM252.0 320v-5.3h7.0v5.3zM260.0 320v-4.7h7.0v4.7zM268.0 320v-3.7h7.0v3.7zM276.0 320v-4.6h7.0v4.6zM284.0 320v-3.2h7.0v3.2zM292.0 320v-3.0h7.0v3.0zM300.0 320v-3.3h7.0v3.3zM308.0 320v-3.7h7.0v3.7zM316.0 320v-4.2h7.0v4.2zM324.0 320v-2.3h7.0v2.3zM332.0 320v-2.8h7.0v2.8zM340.0 320v-3.0h7.0v3.0zM348.0 320v-3.4h7.0v3.4zM356.0 320v-2.8h7.0v2.8zM364.0 320v-2.5h7.0v2.5zM372.0 320v-1.9h7.0v1.9zM380.0 320v-2.5h7.0v2.5zM388.0 320v-3.5h7.0v3.5zM396.0 320v-2.6h7.0v2.6zM404.0 320v-2.5h7.0v2.5zM412.0 320v-2.8h7.0v2.8zM420.0 320v-1.4h7.0v1.4zM428.0 320v-2.5h7.0v2.5zM436.0 320v-2.3h7.0v2.3zM444.0 320v-1.8h7.0v1.8zM452.0 320v-2.2h7.0v2.2zM460.0 320v-1.6h7.0v1.6zM468.0 320v-2.0h7.0v2.0zM476.0 320v-2.2h7.0v2.2zM484.0 320v-1.3h7.0v1.3zM492.0 320v-1.8h7.0v1.8zM500.0 320v-1.4h7.0v1.4zM508.0 320v-1.0h7.0v1.0zM516.0 320v-0.9h7.0v0.9zM524.0 320v-0.7h7.0v0.7zM532.0 320v-0.9h7.0v0.9zM540.0 320v-0.4h7.0v0.4zM548.0 320v-0.3h7.0v0.3zM556.0 320v-0.6h7.0v0.6zM564.0 320v-0.2h7.0v0.2zM572.0 320v-0.3h7.0v0.3zM596.0 320v-0.1h7.0v0.1z" />  
</svg>

You can reproduce the experiment. Exact numbers change from run to run.

```python
import random
from collections import Counter

slices = Counter()
for worker in range(1000):
    t = 0.0
    for window in (1, 2, 4):
        t += random.uniform(0, window)   # without jitter: t += window
        slices[int(t / 0.1)] += 1        # which 100 ms slice it lands in
print(max(slices.values()))              # roughly 150 (without jitter: 1000)
```

#### Step 3: Add a budget, to limit the total

Jitter reshaped the burst, but the workers still sent **3,000 retries**. For steady traffic this matters most.

Suppose a checkout service sends 1,000 first attempts per second to an inventory service, and inventory fails every one. With up to 4 attempts each, the arrival rate settles near **4,000 per second**, with or without jitter.

A **retry budget** allows retries only as a share of normal traffic. With a 10% budget, each first attempt earns one tenth of a retry. When the saved allowance runs out, the caller returns the error instead of retrying.

| Policy, all calls failing | Attempts per second reaching inventory |
| --- | --- |
| No retries | 1,000 |
| Up to 4 attempts, backoff + jitter | about 4,000 |
| Same, plus 10% budget | about 1,100 |

When failures are rare, the budget is almost never used up, so ordinary one-off errors still get retried. It bites when many calls fail at once, which is exactly when extra traffic is most harmful. A 10% figure is a common starting value (Google's SRE book describes it as a per-client limit), not a law.

#### Step 4: The complete wrapper

```mermaid
flowchart TD
    A["New request: add budget credit"] --> B["Send with a per-try timeout"]
    B -->|success| S["Return result"]
    B -->|final error| F["Return the error"]
    B -->|retryable error| C{"Attempts left?"}
    C -->|no| F
    C -->|yes| D["Pick a random wait inside the window"]
    D --> E{"Wait ends before deadline?"}
    E -->|no| F
    E -->|yes| G{"Budget has credit for a retry?"}
    G -->|no| F
    G -->|yes| H["Sleep"]
    H --> B
```

```python
import random, time

class RetryableError(Exception):
    pass                      # final errors use other types and are never caught here

class RetryBudget:
    EARN = 1                  # units added by each first attempt
    COST = 10                 # units spent by each retry: 1/10 = 10%
    # Whole numbers on purpose: adding 0.1 ten times gives 0.9999999999999999

    def __init__(self, max_saved_retries=10):
        self.limit = max_saved_retries * self.COST   # quiet hours cannot save up forever
        self.units = 0

    def record_request(self):
        self.units = min(self.limit, self.units + self.EARN)

    def try_spend(self):
        if self.units < self.COST:
            return False
        self.units -= self.COST
        return True

def call_with_retry(send, budget, deadline, max_attempts=4,
                    base=0.1, cap=2.0, per_try=0.5,
                    now=time.monotonic, sleep=time.sleep, rand=random.random):
    budget.record_request()                      # once per request, not per attempt
    for attempt in range(1, max_attempts + 1):
        remaining = deadline - now()
        if remaining <= 0:
            raise TimeoutError("deadline passed")
        try:
            return send(timeout=min(per_try, remaining))   # leave time for a retry
        except RetryableError:
            if attempt == max_attempts:
                raise                            # no pointless sleep after the last try
            window = min(cap, base * 2 ** (attempt - 1))   # backoff
            delay = rand() * window                        # full jitter
            if now() + delay >= deadline:
                raise                            # the caller would have given up
            if not budget.try_spend():           # checked last, so credit is not wasted
                raise
            sleep(delay)
```

Create **one** budget per dependency per running process and share it across requests:

```python
inventory_budget = RetryBudget()
# for each request (send_inventory is your own function that makes one attempt):
result = call_with_retry(send_inventory, inventory_budget,
                         deadline=time.monotonic() + 2.0)
```

### Faded Example

A scheduled job starts **600 workers** at the same instant. All call a pricing service that is down, and errors return instantly. Policy: base 0.5 s, cap 4 s, up to 4 attempts.

Separately, the live website sends pricing **400 first attempts per second**, and you want a **20%** budget for it.

> [!question] Fill the six blanks
>
> 
>
```python
window = ______                    # (1) formula using attempt
delay  = ______                    # (2) full jitter
if not ______:                     # (3) budget check
    raise
# in RetryBudget, with EARN = 1:
COST = ______                      # (4) for a 20% budget
```
>
> **(5)** Expected arrivals per 100 ms from each of the 600 workers' three retry rounds, without and with jitter.
>
> **(6)** Website attempts per second when every call fails: without a budget, then with it.

> [!check]- Answer & Why  
> **(1)** `min(cap, base * 2 ** (attempt - 1))`, giving windows of 0.5, 1 and 2 s. The cap of 4 s is never reached.
>
> **(2)** `rand() * window`. The randomness must cover the *whole* window to spread the group widely.
>
> **(3)** `budget.try_spend()`. It both checks and deducts.
>
> **(4)** `5`. One retry per five first attempts is 20%.
>
> **(5)**
>
| Retry | Without jitter | With full jitter |
| --- | --- | --- |
| 1 | 600 at 0.5 s | $600 \times 0.1/0.5 = 120$ |
| 2 | 600 at 1.5 s | 60 |
| 3 | 600 at 3.5 s | 30 |
>
> Rounds 1 and 2 overlap near 0.5 s, so expect up to about 180 there (one simulated run peaked at 177).
>
> **(6)** Without a budget, $400 \times 4 = 1{,}600$ per second. With it, about $400 \times 1.2 = 480$. The difference is in *volume*, which jitter would not have changed.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Operation is not idempotent (charge a card) | A timeout does not prove nothing happened, so a retry may charge twice | Make it idempotent first, or do not retry |
| Final error (bad input, not permitted) | Every retry fails the same way | Raise a different exception type and let it pass through |
| Server says how long to wait (the HTTP `Retry-After` header) | Everyone returns at exactly that moment | Treat it as the minimum, then add jitter *on top* |
| Very low traffic per process | 9 requests earn 0 retries under a 10% budget | Consider a small minimum allowance, knowing it weakens the limit |
| Huge numbers of one-request clients (phones) | Per-process budgets cannot limit the whole group; a free minimum retry each doubles traffic | Rely on jitter and low attempt limits; the budget cannot coordinate them |
| Large saved-credit limit | Healthy hours build up a big burst of retries for the moment of failure | Keep the limit small; with 10 processes at 10 saved retries, the extra burst is at most 100 |
| Several threads share one budget | Two threads can spend the same credit | Protect the budget with a lock |

**Budgets at several layers.** If three layers each have a 10% budget, the sustained multiplier is at most $1.1^3 \approx 1.33$, compared with 64 for three layers of 4 attempts. Retrying at only one layer is simpler still.

**A minimum gap.** Full jitter can choose a wait near zero. If you need a floor, use `window/2 + rand() * window/2`. The random part is then half as wide, so expected bursts are about twice as tall.

**What retry rules cannot fix.** If first attempts alone arrive faster than the service can process them, the queue still grows. These rules only control the *extra* traffic. They also only govern clients that follow them.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit A: Review this wrapper
>
> 
>
```python
def fetch(send):
    delay = 1
    for attempt in range(5):
        try:
            return send()
        except Exception:
            time.sleep(delay + random.random() * 0.1)
            delay *= 2
```
>
> 1. 500 workers fail together and the service stays down. About how many arrive in the busiest 100 ms slice at the first retry? Does "it has jitter" help?
> 2. What would full jitter give at each retry (base 1 s, cap 8 s)?
> 3. List the other faults.
> 4. A steady caller sends 2,000 first attempts per second with this 5-attempt limit. Compare sustained load without a budget and with a 10% budget.

> [!check]- Answer & Why  
> **1.** About **all 500**, between 1.0 and 1.1 s. The random part is only 0.1 s wide, however long the wait becomes. Later rounds widen a little, but in one simulated run they still peaked at over 200 per slice. Jitter helps in proportion to its *width*.
>
> **2.** Expected $500 \times 0.1/w_n$, so about **50, 25, 12.5 and 6** for the four retries. Overlapping rounds raise the overall peak somewhat (84 in one run).
>
> **3.**
>
> - It catches every exception, so final errors are retried.
> - It has no deadline, and `send` gets no timeout.
> - It has no retry budget.
> - It sleeps after the fifth failure even though nothing follows.
> - It then returns `None` without raising, a **silent failure** that the caller may treat as data.
>
> **4.** Without a budget, $2{,}000 \times 5 = 10{,}000$ attempts per second. With 10%, about **2,200**.

> [!question] Exit B (Transfer): No errors, no retries  
> A service loads 10,000 cache entries at startup, each expiring after exactly 300 s. Every five minutes the database behind it receives a spike. The rule is that data must never be more than 300 s old. Which idea transfers, how do you apply it, and how tall is the new load?

> [!check]- Answer & Why  
> **Jitter transfers.** The entries were created together and share one lifetime, so they expire together. It is the same synchronization as workers that fail together.
>
> Because 300 s is a maximum, subtract the randomness: `ttl = 300 - random.uniform(0, 60)`, where `ttl` is the entry's lifetime. The first expiries then spread over 240 to 300 s, about $10{,}000/60 \approx 167$ reloads per second, with random peaks above that. Adding the randomness instead would break the freshness rule.
>
> The cost is that entries refresh somewhat more often (every 270 s on average). Backoff has no role because nothing is failing. A retry budget does not apply either, since these are not retries.
>
> This spreads *many different keys*. It does not by itself stop many callers from reloading the *same* popular key when it expires.

### Retention Anchors

**One line:** backoff moves the burst, jitter flattens it, and the budget limits the total.

**Decision triggers**

- Clients share a start time, failure time or expiry time: add jitter.
- A call path has retries: ask what share of extra traffic is allowed.
- You are about to write a retry loop: check idempotency, error type, deadline, attempts and budget.

**Invariants**

- Expected burst per slice is about $N \times b / w$.
- With all calls failing, sustained load is first attempts times attempt limit without a budget.
- With a 10% budget it is about first attempts times 1.1.

**Common traps**

- "We use exponential backoff, so clients are spread out." They are not.
- Jitter of a few milliseconds on waits of several seconds.
- A new budget object created for every request, so credit never accumulates.
- Retrying at every layer.
- Returning nothing after the last failure.
