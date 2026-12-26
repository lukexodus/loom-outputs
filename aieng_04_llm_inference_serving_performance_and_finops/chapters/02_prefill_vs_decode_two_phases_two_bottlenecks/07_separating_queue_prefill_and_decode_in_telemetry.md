## Separating Queue, Prefill, and Decode in Telemetry

### Advance Organizer

**Goal.** Given a request log, you will write code that:

- splits each time to first token (TTFT) into its parts,
- estimates how fast the server processes prompt tokens, and
- names the phase responsible for the slowest requests.

**Prerequisite refreshers.**

- **Trace parsing:** you read a log one line at a time, turn each JSON record into a dictionary, and compute latency from timestamp differences.
- **Continuous batching:** the server can admit work between decode steps, so a long prefill can stall or share time with other requests' decoding.

**When to use this.** Use it when TTFT misses its target and someone must decide what to fix. The log is your **telemetry**, meaning measurements a running system records about itself.

| New idea | Plain meaning |
| --- | --- |
| TTFT split | TTFT = queue wait + prefill + first token step |
| Effective prefill speed | Prompt tokens handled per second, *as measured in your log* |
| Phase-level attribution | Naming which part of the time dominates the slow requests |

> [!question] Entry Prediction  
> Two requests from one server, with times in milliseconds (ms):
>
| Request | Prompt tokens | Arrived | First token |
| --- | --- | --- | --- |
| r04 | 8,000 | 3,000 | 5,025 |
| r08 | 400 | 10,010 | 13,230 |
>
> Which request had the slower prefill, in tokens per second? Write down your answer and your method before opening.

> [!check]- Answer & Why  
> **Neither. Both prefilled at 4,000 tokens/sec**, but you cannot know that from these columns alone.
>
> The naive method divides prompt tokens by TTFT. It gives r04 about 3,950 tok/s (8,000 ÷ 2.025 s) and r08 about 124 tok/s (400 ÷ 3.22 s), so r08 looks broken.
>
> The full log shows that r08 waited 3,100 ms in the queue before any work began. Its prefill took only 100 ms. **TTFT includes waiting, so a high TTFT does not by itself mean prefill is slow.**

### Conceptual Why + Worked Example

#### Step 1: Cut one request at its timestamps

Here is r08's full record. All times come from the same server clock.

```json
{"id": "r08", "prompt": 400, "arrive": 10010, "start": 13110,
 "prefill_end": 13210, "first_token": 13230,
 "output_tokens": 101, "last_token": 16230}
```

Here `start` is the moment the server began this request's prefill.

```mermaid
flowchart LR
    A["arrive<br/>10010"] -->|"queue wait<br/>3100 ms"| B["start<br/>13110"]
    B -->|"prefill<br/>100 ms"| C["prefill_end<br/>13210"]
    C -->|"first token step<br/>20 ms"| D["first_token<br/>13230"]
    D -->|"decode<br/>3000 ms"| E["last_token<br/>16230"]
```

The first three arrows sit end to end with no gaps or overlaps, so they must add up to TTFT:

$$
\text{TTFT} = \text{queue wait} + \text{prefill} + \text{first token step}
$$

For r08: $3100 + 100 + 20 = 3220$ ms.

- **Queue wait** (`start − arrive`) is time before the server works on your prompt.
- **Prefill** (`prefill_end − start`) is the time spent processing the prompt.
- **First token step** (`first_token − prefill_end`) is the remaining work needed to produce and record the first output token.

Servers place these timestamps differently. In some, the last prefill pass produces the first token, so the third piece is close to zero. Check what your server's fields mean before comparing two systems.

**Decode** is everything after the first token. It is not part of TTFT. For r08, the time per output token (TPOT) is $3000 \div (101 - 1) = 30$ ms.

#### Step 2: Measure effective prefill speed

$$
\text{effective prefill speed} = \frac{\text{prompt tokens}}{\text{prefill seconds}}
$$

For r08: $400 \div 0.100 = 4000$ tokens/sec.

*Why "effective"?* It is what this request actually got. With chunked prefill (the prompt is processed in pieces), the interval can also contain other requests' decode work. The measured speed then falls even though the hardware is unchanged.

This separates two problems that look alike:

| Prefill time is large because… | Effective speed |
| --- | --- |
| the prompt is **long** | normal |
| prefill is **slow** | lower than usual |

#### Step 3: Attribute the tail, one request at a time

To find the phase that **owns the p99**:

1. Compute the p99 of TTFT using nearest rank.
2. Keep the requests at or above that value. These are the **tail**.
3. Add up each phase across the tail requests only.
4. Divide each sum by the tail's total TTFT. The largest share is the owner.

*Why not take the p99 of each phase separately?* Each of those p99 values may come from a different request, so they do not add up to the p99 of TTFT. You will see this in the numbers below.

#### Step 4: The code and the trace

The file `trace.jsonl` holds one JSON record per line. It is a slice of a longer log, and r07 to r09 arrived during a traffic burst.

```json
{"id":"r01","prompt":1000,"arrive":0,"start":5,"prefill_end":255,"first_token":275}
{"id":"r02","prompt":2000,"arrive":1000,"start":1005,"prefill_end":1505,"first_token":1525}
{"id":"r03","prompt":400,"arrive":2000,"start":2010,"prefill_end":2110,"first_token":2130}
{"id":"r04","prompt":8000,"arrive":3000,"start":3005,"prefill_end":5005,"first_token":5025}
{"id":"r05","prompt":600,"arrive":6000,"start":6005,"prefill_end":6155,"first_token":6175}
{"id":"r06","prompt":1200,"arrive":7000,"start":7010,"prefill_end":7310,"first_token":7330}
{"id":"r07","prompt":800,"arrive":10000,"start":12400,"prefill_end":12600,"first_token":12620}
{"id":"r08","prompt":400,"arrive":10010,"start":13110,"prefill_end":13210,"first_token":13230}
{"id":"r09","prompt":1600,"arrive":10020,"start":12770,"prefill_end":13170,"first_token":13190}
{"id":"r10","prompt":1600,"arrive":20000,"start":20005,"prefill_end":20405,"first_token":20425}
{"id":"r11","prompt":500,"arrive":10030,"start":null,"prefill_end":null,"first_token":null}
```

```python
import json
import math

PHASES = ["queue", "prefill", "first_step"]

def percentile(values, pct):                  # nearest rank
    ordered = sorted(values)
    rank = math.ceil(pct * len(ordered) / 100)
    return ordered[rank - 1]

def split(rec):
    prefill = rec["prefill_end"] - rec["start"]
    return {
        "id": rec["id"],
        "ttft": rec["first_token"] - rec["arrive"],
        "queue": rec["start"] - rec["arrive"],
        "prefill": prefill,
        "first_step": rec["first_token"] - rec["prefill_end"],
        "speed": rec["prompt"] * 1000 / prefill,   # ms -> tokens/sec
    }

def load(path):
    done, unfinished = [], []
    with open(path) as f:
        for line in f:
            rec = json.loads(line)
            if rec["first_token"] is None:    # no TTFT to split
                unfinished.append(rec["id"])
            else:
                done.append(split(rec))
    return done, unfinished

def attribute(rows, pct, phases):
    cut = percentile([r["ttft"] for r in rows], pct)
    tail = [r for r in rows if r["ttft"] >= cut]
    total = sum(r["ttft"] for r in tail)
    shares = {}
    for p in phases:
        shares[p] = sum(r[p] for r in tail) / total
    owner = max(shares, key=shares.get)       # name with the biggest share
    return cut, tail, shares, owner

done, unfinished = load("trace.jsonl")
for pct in (80, 99):
    cut, tail, shares, owner = attribute(done, pct, PHASES)
    print(pct, cut, [r["id"] for r in tail], owner)
    print({p: round(s * 100) for p, s in shares.items()})
print("unfinished:", unfinished)
print("median speed:", percentile([r["speed"] for r in done], 50))
```

Output:

```text
80 2620 ['r07', 'r08', 'r09'] queue
{'queue': 92, 'prefill': 8, 'first_step': 1}
99 3220 ['r08'] queue
{'queue': 96, 'prefill': 3, 'first_step': 1}
unfinished: ['r11']
median speed: 4000.0
```

The shares are rounded, so they may not total exactly 100.

#### Step 5: Read the result

With only 10 completed requests, p99 is simply the slowest one. The p80 cut is used here to show a pattern across three requests.

**Report:** "TTFT p99 is 3,220 ms. Queue wait owns it (96%). Median prefill speed is a normal 4,000 tok/s."

A faster prefill would barely help. Even if r08's prefill took zero time, its TTFT would still be 3,120 ms. Look at capacity and at how requests are spread across replicas (server copies).

**Connect to histograms.** These TTFTs form two humps:

| TTFT bucket (ms) | Count |
| --- | --- |
| 0 to under 500 | 5 |
| 500 to under 1,000 | 1 |
| 1,000 to under 2,000 | 0 |
| 2,000 to under 4,000 | 4 |

The slow hump hides two different populations: three queued requests, plus r04 with its long prompt. The histogram shows *that* there is a tail, and the phase split shows *why*.

**Percentiles do not add.** The separate p99 values are 3,100 ms for queue, 2,000 ms for prefill and 20 ms for the first step. Their sum is 5,120 ms, but the slowest request took only 3,220 ms.

**Do not forget r11.** It has no first token, so it is missing from every TTFT percentile. If it gave up while waiting, the real queue problem is worse than the numbers show.

#### Step 6: When prefill timestamps are missing

You can estimate prefill speed from how TTFT changes with prompt length. Pick two requests that had little or no queueing. Their queue wait and first token step are about equal, so those parts cancel when you subtract:

$$
\text{prefill speed} \approx \frac{\text{extra prompt tokens}}{\text{extra TTFT in seconds}}
$$

Using r10 (1,600 tokens, 425 ms) and r04 (8,000 tokens, 2,025 ms):

$$
\frac{8000 - 1600}{2.025 - 0.425} = \frac{6400}{1.6} = 4000 \text{ tokens/sec}
$$

This assumes prefill time grows roughly in a straight line with prompt length. Check that with a third length when you can.

### Faded Example

A different service misses its TTFT target. Fill in the three blanks, then work out the tail by hand at p80.

```python
def split(rec):
    prefill = ______________________          # blank 1
    return {
        "id": rec["id"],
        "ttft": rec["first_token"] - rec["arrive"],
        "queue": ______________________,      # blank 2
        "prefill": prefill,
        "first_step": rec["first_token"] - rec["prefill_end"],
        "speed": ______________________,      # blank 3
    }
```

| id | prompt | arrive | start | prefill_end | first_token |
| --- | --- | --- | --- | --- | --- |
| a | 2,000 | 0 | 10 | 510 | 530 |
| b | 1,000 | 100 | 120 | 370 | 390 |
| c | 20,000 | 200 | 215 | 5,215 | 5,235 |
| d | 18,000 | 300 | 310 | 4,810 | 4,830 |
| e | 400 | 400 | 420 | 520 | 540 |

> [!question] Complete the procedure
>
> 1. Fill the three blanks.
> 2. Which requests are in the p80 tail?
> 3. Which phase owns it?
> 4. Is prefill **slow**, or are the prompts **long**? Give your evidence.

> [!check]- Answer & Why  
> **Blanks**
>
> 1. `rec["prefill_end"] - rec["start"]`
> 2. `rec["start"] - rec["arrive"]`
> 3. `rec["prompt"] * 1000 / prefill`
>
> **Tail:** the sorted TTFTs are 140, 290, 530, 4,530 and 5,035. The nearest rank is 80% of 5, which is 4. The cut is 4,530, so the tail is c and d.
>
> **Owner:** prefill takes 9,500 of 9,565 ms, about 99%.
>
> **Long, not slow:** c runs at 20,000 ÷ 5.0 = 4,000 tok/s and d at 18,000 ÷ 4.5 = 4,000 tok/s. The short requests run at the same speed. The tail exists because these prompts are far bigger.
>
> **Why it matters:** hunting for a fault that slows prefill would find nothing. The options are to shrink the prompt workload or to get more prefill compute.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| No `start` timestamp | Queue and prefill are merged | Estimate speed from calm-period requests, and check the waiting-requests gauge (a current count) |
| Timestamps from two machines | Their clocks may disagree | Subtract only times from the same clock, then compare the durations |
| Cancelled or unfinished requests | The worst waits can vanish | Report their count and waiting time separately |
| Fewer than 100 requests | p99 is just the maximum | Say so, and collect more before deciding |
| Only merged histogram buckets | You cannot tell which phases belong to which request | Keep per-request records for slow requests |
| Very short prompts | Fixed overhead makes speed look low | Compare speeds at similar prompt lengths |
| No phase clearly dominates | One "owner" misleads | Split by workflow class, prompt length or replica |
| The miss is end-to-end time, not TTFT | A TTFT split ignores decode | Also compute `last_token − first_token` |

On the last row: if decode owns the time, prefill fixes will not remove it. For a single stream, the decode floor is set by weight bytes ÷ memory bandwidth, not by peak FLOP/s.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> This log has **no `prefill_end`**. The running-requests gauge read about 1 during p, q and r, and about 30 during s, t and u.
>
| id | prompt | arrive | start | first_token |
| --- | --- | --- | --- | --- |
| p | 1,000 | 0 | 5 | 280 |
| q | 4,000 | 1,000 | 1,005 | 2,030 |
| r | 500 | 2,000 | 2,005 | 2,155 |
| s | 1,000 | 3,000 | 3,005 | 4,030 |
| t | 2,000 | 4,000 | 4,010 | 6,035 |
| u | 1,500 | 5,000 | 5,010 | 6,535 |
>
> 1. Write code that splits TTFT as far as this log allows.
> 2. Estimate the prefill speed when the server is calm.
> 3. Name what owns the p99, and say whether prompts are long or prefill is slow.

> [!check]- Answer & Why  
> **Code** (reusing `load`'s loop and `attribute`):
>
> 
>
```python
def split(rec):
    after_start = rec["first_token"] - rec["start"]   # prefill + first step
    return {
        "id": rec["id"],
        "ttft": rec["first_token"] - rec["arrive"],
        "queue": rec["start"] - rec["arrive"],
        "after_start": after_start,
        "speed": rec["prompt"] * 1000 / after_start,  # slightly understates
    }

def slope_speed(short, long):                         # takes raw records
    extra_tokens = long["prompt"] - short["prompt"]
    short_ttft = short["first_token"] - short["arrive"]
    long_ttft = long["first_token"] - long["arrive"]
    return extra_tokens * 1000 / (long_ttft - short_ttft)

# call: attribute(rows, 99, ["queue", "after_start"])
```
>
> **Calm speed:** from p and q, (4,000 − 1,000) ÷ (1.030 − 0.280) = **4,000 tok/s**. Using r and p gives the same value, which supports the straight-line assumption.
>
> **p99 owner:** the slowest request is t at 2,035 ms. Only 10 ms is queue wait, so the time after `start` owns about 99.5%.
>
> **Slow, not long:** t got about 988 tok/s and u about 984, roughly a quarter of the calm speed. Compare q and s: both have a TTFT of 1,030 ms, but q processed four times as many tokens.
>
> **Likely cause** [Inference]: prefill was sharing the server with about 30 running requests, for example through chunked prefill. The log fits this but does not prove it. Check the chunk setting and compare speed with the running-requests count over more data.
>
> **Why the wording matters:** without `prefill_end`, say "start to first token", not "pure prefill".

> [!question] Transfer: the dashboard disagrees with the user  
> A **gateway** (the front-door program that forwards requests to model servers) logs that a user's request reached it at 50,000 ms and that the first token was sent back at 54,100 ms. It also logs a `429` (too many requests) reply at 50,020 ms and a retry sent at 53,780 ms.
>
> The model server that handled the retry uses a different clock. It logs arrival at 912,700 and first token at 913,000.
>
> Where did the user's time go? Is prefill the problem?

> [!check]- Answer & Why
>
> - **User-visible TTFT** (gateway clock): 54,100 − 50,000 = **4,100 ms**.
> - **Server TTFT** (server clock): 913,000 − 912,700 = **300 ms**.
> - **Outside that server:** 4,100 − 300 = **3,800 ms**.
> - **Retry wait** (gateway clock): 53,780 − 50,020 = **3,760 ms**.
>
> The wait after the 429 owns this request's TTFT, at about 92%. Prefill is at most part of the 300 ms, so speeding it up cannot fix the complaint. Look at the gateway's retry delay and at why the first server refused the request.
>
> **Why:** the server's "queue wait" starts only when the request reaches that server. Earlier waiting is invisible to it. Subtract within each clock first, then compare durations. Never compute 912,700 − 50,000.
>
> This is one request. To claim the retry wait owns the **p99**, repeat the split across the gateway's tail.

### Retention Anchors

**Decision triggers**

```mermaid
flowchart TD
    A["TTFT misses target"] --> B["Split the tail requests"]
    B --> C{"Largest share?"}
    C -->|"queue"| D["Check capacity, routing, retries"]
    C -->|"prefill"| E{"Speed normal?"}
    C -->|"first token step"| F["Check timestamp meaning and stalls"]
    E -->|"yes"| G["Long prompts"]
    E -->|"no"| H["Check interference and chunk setting"]
```

**Invariants**

- For each request, the three pieces add up exactly to TTFT.
- The percentiles of the pieces do **not** add up to the percentile of TTFT.
- Subtract timestamps only when they come from the same clock.
- Decode time sits outside TTFT.

**Error traps**

- "High TTFT means slow prefill." Check the queue wait first.
- "Prompt tokens ÷ TTFT is the prefill speed." That ratio also counts waiting.
- "Prefill owns the tail, so prefill is broken." The prompts may simply be long.
- "Average tokens/sec is healthy, so users are fine." It does not show how long anyone waited for a first token.
- "No TTFT, so drop the record." Count unfinished requests separately.
