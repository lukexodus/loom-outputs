## Rate Limits: Token Buckets for Requests and Model Tokens

### Advance Organizer

**Goal.** You will build a rate limiter from scratch, predict which requests in a burst it rejects, and say when each rejected request may try again.

**Prerequisite refreshers**

- **Reading logs (ch00.it09):** a JSON Lines file holds one JSON record per line, and you loop over it and parse each line into a dictionary.
- **The gateway (ch06.it01):** the gateway is the single service every model request passes through, so it can refuse a request before any backend does work on it.

**Spiral link (ch00.it08).** You met status 200 (success), 429 (Too Many Requests) and 503 (Service Unavailable). Here you write the logic that decides between 200 and 429.

**When this applies.** Use it when callers share limited serving capacity or a limited budget, and one caller's **burst** (many requests in a short time) must not take all of it.

> [!question] Entry Prediction  
> A gateway advertises **60 requests per minute** and **60,000 model tokens per minute**. It allows a saved-up burst of at most **3 requests** and **10,000 model tokens**. This log arrives (`t` is in seconds):
>
> 
>
```json
{"id":"A","t":0.0,"prompt_tokens":1500,"max_tokens":500}
{"id":"B","t":0.2,"prompt_tokens":6000,"max_tokens":1000}
{"id":"C","t":0.4,"prompt_tokens":2000,"max_tokens":500}
{"id":"D","t":0.5,"prompt_tokens":200,"max_tokens":100}
{"id":"E","t":0.6,"prompt_tokens":100,"max_tokens":100}
{"id":"F","t":2.0,"prompt_tokens":3000,"max_tokens":1000}
```
>
> That is 6 requests and at most 16,000 model tokens. Which requests are rejected? Write your guess before reading on.

> [!check]- Answer & Why  
> **C, E and F are rejected.** Comparing 6 with 60 and 16,000 with 60,000 misses the point. "Per minute" describes how fast the allowance comes back. It does not mean the whole minute's allowance is available at once. C and F find too few model tokens saved up. E finds plenty of model tokens but less than one request's worth of allowance.

---

### Conceptual Why + Worked Example

#### Why counting requests is not enough

Take a model with 32 layers, 8 key/value heads, head dimension 128 and a 16-bit (2-byte) KV cache:

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072
$$

Now compare two requests that each count as "1 request":

| Request | Prompt + output tokens | KV cache at full length | Prompt tokens to prefill |
| --- | --- | --- | --- |
| Short chat | 500 + 100 = 600 | 78,643,200 bytes (75 MiB) | 500 |
| Long document | 30,000 + 1,000 = 31,000 | 4,063,232,000 bytes (≈ 4.06 GB) | 30,000 |

The second request needs about **52 times** the cache memory and **60 times** the prefill tokens. A limit of 60 requests per minute treats them as equal.

This refutes the idea that **limiting request count controls load regardless of request size**. So a gateway usually enforces two limits together:

- **Requests per minute (RPM):** how many calls a caller may start.
- **Tokens per minute (TPM):** how many model tokens (prompt plus output) a caller may consume.

#### The token bucket

A **token bucket** is a stored number that works like an allowance:

- **Level:** how much allowance is available now.
- **Capacity:** the most it can hold, which sets the largest burst.
- **Refill rate:** how much comes back each second, which sets the long-run speed.
- **Cost:** how much one request takes out.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A bucket under a running tap. Water above the brim spills. A small cup is filled from the bucket, while a large cup is refused because there is not enough water.](Attachments/ch06_it02_v1.png)
*Refill sets the sustained speed; capacity sets the burst.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

In the picture, the tap is the refill rate, the brim is the capacity, the water height is the level and each scoop is a request's cost. The analogy breaks in two places. No tap actually runs: the code calculates the refill only when a request arrives. Also, a refused request takes nothing, not even a partial scoop.

#### "Token" means two different things

The "token" in *token bucket* is just one unit of allowance. It is **not** necessarily a language-model token.

| Bucket | One unit of its level means | Cost of one request |
| --- | --- | --- |
| RPM bucket | one request | 1 |
| TPM bucket | one model token | prompt tokens + reserved output |
| A spending bucket | one cent | the request's price |

The gateway can count prompt tokens on arrival, but it cannot know the output length yet. It therefore **reserves** `max_tokens`, the output cap, and returns the unused part when the request finishes.

#### The two equations, numbers first

**Refill.** A bucket holds 1,400 and gains 1,000 per second. After 0.1 s it holds 1,400 + 1,000 × 0.1 = 1,500.

$$
\text{level}_{\text{now}} = \min(\text{capacity},\ \text{level}_{\text{then}} + \text{rate} \times \text{elapsed})
$$

**Wait.** A request costs 2,500, the bucket holds 1,400, and it gains 1,000 per second. The shortfall is 1,100, so the wait is 1.1 s.

$$
\text{wait} = \frac{\text{cost} - \text{level}}{\text{rate}}
$$

A negative result means there is no wait.

#### 429 with retry-after

A rejection should tell the caller when to come back:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
```

`Retry-After` is an HTTP header, a labeled line sent with the response. Here it gives whole seconds, so **round the wait up**: 1.1 becomes 2. Rounding down would invite the caller back too early.

#### The admission procedure

```mermaid
flowchart TD
    A[Request arrives] --> B{Cost above token capacity?}
    B -- Yes --> C[400: can never fit]
    B -- No --> D[Refill both buckets to now]
    D --> E{Both have enough?}
    E -- No --> F[429 with Retry-After = longer wait, rounded up]
    E -- Yes --> G[Deduct 1 request and reserved model tokens]
    G --> H[200: forward to backend]
    H --> I[On finish: refund unused reservation]
```

(400, "Bad Request", means the request itself is unacceptable as sent.)

The check happens **before** anything is deducted. If one bucket passes and the other fails, neither is charged, because no work will be done.

#### The code

```python
import json
import math

def make_bucket(capacity, rate_per_s):
    # Starts full. "last" is when the level was last updated.
    return {"capacity": capacity, "rate": rate_per_s,
            "level": capacity, "last": 0.0}

def refill(bucket, now):
    gained = bucket["rate"] * (now - bucket["last"])
    bucket["level"] = min(bucket["capacity"], bucket["level"] + gained)  # cap
    bucket["last"] = now          # never count the same time twice

def seconds_until(bucket, cost):
    return max(0.0, (cost - bucket["level"]) / bucket["rate"])

def admit(requests, tokens, req):
    cost = req["prompt_tokens"] + req["max_tokens"]   # reserve the worst case
    if cost > tokens["capacity"]:                     # waiting cannot help
        return {"status": 400}
    refill(requests, req["t"])
    refill(tokens, req["t"])
    request_wait = seconds_until(requests, 1)
    token_wait = seconds_until(tokens, cost)
    wait = max(request_wait, token_wait)              # both must be satisfied
    if wait > 0:                                      # deduct from neither
        limit = "model_tokens" if token_wait >= request_wait else "requests"
        return {"status": 429, "retry_after": math.ceil(wait), "limit": limit}
    requests["level"] -= 1
    tokens["level"] -= cost
    return {"status": 200, "charged": cost}

requests = make_bucket(3, 60 / 60)            # 60 per minute = 1 per second
tokens = make_bucket(10_000, 60_000 / 60)     # 1,000 per second

with open("burst.jsonl") as f:
    for line in f:
        req = json.loads(line)
        print(req["id"], admit(requests, tokens, req))
```

Passing the time in as `req["t"]` lets you replay a log and get the same result. A live gateway would read one **monotonic clock** (a clock that never jumps backward) and set `last` from it when creating each bucket.

#### The trace, step by step

Levels are written as **requests / model tokens**, after refill.

| Time | Request | Level before | Cost in model tokens | Result | Level after |
| --- | --- | --- | --- | --- | --- |
| 0.0 | A | 3 / 10,000 | 2,000 | 200 | 2 / 8,000 |
| 0.2 | B | 2.2 / 8,200 | 7,000 | 200 | 1.2 / 1,200 |
| 0.4 | C | 1.4 / 1,400 | 2,500 | **429**, tokens, retry 2 | 1.4 / 1,400 |
| 0.5 | D | 1.5 / 1,500 | 300 | 200 | 0.5 / 1,200 |
| 0.6 | E | 0.6 / 1,300 | 200 | **429**, requests, retry 1 | 0.6 / 1,300 |
| 2.0 | F | 2.0 / 2,700 | 4,000 | **429**, tokens, retry 2 | 2.0 / 2,700 |
| 2.4 | C again | 2.4 / 3,100 | 2,500 | 200 | 1.4 / 600 |

Why the interesting rows happen (in this trace only C retries):

- **C** is short 1,100 model tokens. It has enough request allowance, but both buckets must pass.
- **D** arrives after C and still gets in because it is small. A bucket keeps no line of waiting callers.
- **E** needs only 200 model tokens and 1,300 are available. It fails on the request bucket, which is 0.4 short.
- **C again** succeeds at 2.4 s. At 0.4 s the exact wait was 1.1 s, pointing to 1.5 s. But D spent 300 in between, so at 1.5 s the bucket would hold only 2,200. **Retry-after is an estimate of the earliest time, not a reservation.**

**Settling the reservation.** Suppose A produces only 120 output tokens. It was charged 2,000 but used 1,500 + 120 = 1,620, so 380 go back into the model-token bucket when it finishes. The table above assumes none of these requests has finished yet.

**In real APIs**, details differ, so check current provider documentation. Microsoft's developer guide reports that Anthropic limits requests, input tokens and output tokens per minute separately, with continuous refill, that OpenAI's token estimate counts max_tokens, and that a 60 RPM limit might be applied as 1 request per second. [learn.microsoft.com](https://learn.microsoft.com/en-us/microsoft-cloud/dev/dev-proxy/concepts/llm-rate-limits)

---

### Faded Example

A different gateway has these buckets:

| Bucket | Capacity | Refill | Level at t = 10.0 |
| --- | --- | --- | --- |
| Requests | 5 | 120 per minute | 0.5 |
| Model tokens | 20,000 | 120,000 per minute | 4,000 |

Request G arrives at t = 11.5 with a 6,500-token prompt and `max_tokens` of 1,500.

> [!question] Fill the blanks
>
> 1. Rates per second: requests = ___, model tokens = ___
> 2. G's cost in model tokens = ___
> 3. Levels at t = 11.5: requests = ___, model tokens = ___
> 4. Status = ___, `Retry-After` = ___
> 5. G retries after exactly that many seconds, with no other traffic. Levels after admission: requests = ___, model tokens = ___
> 6. G finishes at t = 14.5 having produced 200 output tokens. Complete the code, then give the model-token level: ___
>
> 
>
```python
def settle(tokens, charged, prompt_tokens, output_tokens, now):
    ______(tokens, now)
    refund = charged - (______ + ______)
    tokens["level"] = ______(tokens["capacity"], tokens["level"] + refund)
```

> [!check]- Answer & Why
>
> 1. **2 requests/s and 2,000 model tokens/s.** Divide each per-minute figure by 60.
> 2. **8,000** = 6,500 + 1,500, reserving the longest possible output.
> 3. **Requests 3.5** = min(5, 0.5 + 2 × 1.5). **Model tokens 7,000** = min(20,000, 4,000 + 2,000 × 1.5).
> 4. **429, Retry-After 1.** The shortfall is 1,000 and 1,000 ÷ 2,000 = 0.5 s, rounded up to 1.
> 5. At t = 12.5 the levels before admission are 5 (capped, not 5.5) and 9,000. After admission: **4 requests and 1,000 model tokens**.
> 6. **6,300.** The code is:
>
> 
>
```python
def settle(tokens, charged, prompt_tokens, output_tokens, now):
    refill(tokens, now)
    refund = charged - (prompt_tokens + output_tokens)
    tokens["level"] = min(tokens["capacity"], tokens["level"] + refund)
```
>
> Refill gives 1,000 + 2,000 × 2 = 5,000. The refund is 8,000 − 6,700 = 1,300. You refill first so elapsed time is counted correctly, and cap afterward so a refund cannot overfill the bucket. A cancelled request should be settled the same way, using the tokens it actually consumed.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Cost exceeds capacity | No amount of waiting admits it | Reject with a clear error and no `Retry-After` |
| Capacity equals the per-minute figure | A full bucket admits a burst **plus** a minute of refill, nearly double the figure in the first minute | Choose capacity separately, as the burst you can absorb |
| Steady small requests | A large request can lose again and again because the level never builds up | Watch rejections by request size in the usage log |
| 3 gateway copies, each with its own full buckets | A caller can get up to 3 times the limit | Share one bucket, or give each copy a third (uneven traffic then wastes some allowance) |
| `max_tokens` far above real output | Allowance is tied up until settlement, causing early 429s | Set caps close to the lengths the workflow needs |
| Cached prompt prefix | Charging every prompt token overstates the prefill work actually done | Decide explicitly whether cached tokens are discounted |

#### A rate limit does not cap requests in flight

A bucket limits how fast requests **start**, not how many are running. With Little's Law, 1 request per second that stays 90 s in the system gives L = 1 × 90 = 90 in flight.

If each were the 31,000-token request above, their KV cache at full length would be 90 × 4,063,232,000 bytes ≈ **366 GB**. A 60 RPM limit alone allows this. The TPM limit and your memory budget must be checked against each other.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Requests bucket: capacity **2**, refill **30 per minute**. Model-token bucket: capacity **12,000**, refill **90,000 per minute**. Both are full at t = 0. No request finishes during this window.
>
| Request | Arrives | Prompt | max_tokens |
| --- | --- | --- | --- |
| P | 0.0 | 8,000 | 1,000 |
| X | 0.5 | 11,000 | 2,000 |
| Q | 1.0 | 5,000 | 1,000 |
| S | 1.5 | 500 | 250 |
| V | 2.2 | 400 | 100 |
>
> Q retries exactly as told each time until admitted. For every attempt, give the status, any `Retry-After`, and the limit responsible.

> [!check]- Answer & Why  
> The rates are 0.5 requests/s and 1,500 model tokens/s. Levels are requests / model tokens.
>
| Time | Request | Level before | Result | Why |
| --- | --- | --- | --- | --- |
| 0.0 | P | 2 / 12,000 | 200 | Leaves 1 / 3,000 |
| 0.5 | X | unchanged | 400 | Cost 13,000 exceeds capacity |
| 1.0 | Q | 1.5 / 4,500 | 429, retry 1 | Model tokens short 1,500 |
| 1.5 | S | 1.75 / 5,250 | 200 | Leaves 0.75 / 4,500 |
| 2.0 | Q | 1.0 / 5,250 | 429, retry 1 | Model tokens short 750, because S spent 750 |
| 2.2 | V | 1.1 / 5,550 | 200 | Leaves 0.1 / 5,050 |
| 3.0 | Q | 0.5 / 6,250 | 429, retry 1 | **Requests** now short 0.5 |
| 4.0 | Q | 1.0 / 7,750 | 200 | Leaves 0 / 1,750 |
>
> The binding limit (the one causing the rejection) changed from model tokens to requests while Q was retrying. Logging only "429" would hide this, so record which bucket refused.

> [!question] Transfer: a spending bucket for an agent workflow  
> An **agent workflow** (one task that makes many model calls) gets a bucket measured in **cents**: capacity 60, refill 0.5 per second. Prices are hypothetical: $3 per million input tokens and $15 per million output tokens. Each call has 20,000 input tokens and `max_tokens` of 4,000.
>
> 1. The agent fires 8 calls at t = 0. How many are admitted, and what do the rest receive?
> 2. Starting full, what is the most it can spend in one hour?
> 3. What changes if 3 gateway copies each keep their own such bucket?

> [!check]- Answer & Why  
> **1.** Reserved input cost is 20,000 × $3 ÷ 1,000,000 = $0.06. Reserved output cost is 4,000 × $15 ÷ 1,000,000 = $0.06. Each call costs **12 cents**, so **5 are admitted** and the bucket is empty. The other 3 receive 429 with `Retry-After: 24`, since 12 ÷ 0.5 = 24. All three hear 24, but with no refunds only one can succeed at that time.
>
> **2.** 60 + 0.5 × 3,600 = 1,860 cents = **$18.60**. Refunds return unused reservations, so they allow more calls without raising actual spending above this bound.
>
> **3.** If traffic reaches all three, the bound becomes **$55.80**.
>
> The units in this bucket are cents, not language-model tokens. The algorithm is the same: only the meaning of level, rate and cost changed.

---

### Retention Anchors

**Decision triggers**

- Request sizes vary widely → limit model tokens as well as requests.
- You need to bound spending → use a bucket measured in money.
- Someone quotes "N per minute" → ask what the **burst capacity** is.

**Invariants** (statements that should always hold)

- Level never exceeds capacity.
- A rejected request deducts nothing.
- Admit only when **every** bucket has enough.
- Retry-after is the **longer** of the waits, rounded up.
- Starting full, the net amount charged over T seconds is at most capacity + rate × T, for one shared bucket.

**Error traps**

- Treating 60 RPM as "60 available right now."
- Reading "token bucket" as "bucket of model tokens."
- Treating `Retry-After` as a guaranteed slot.
- Assuming a start-rate limit also bounds in-flight KV memory.
