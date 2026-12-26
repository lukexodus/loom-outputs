## Slicing the Tail: Which Requests Are Slow?

### Advance Organizer

**Goal.** Turn the report "it is slow" into a precise statement: *these requests* are slow, and the extra time is in *this phase*.

**You already have two pieces:**

- Queue wait, prefill and decode can each be measured from request timestamps as separate intervals.
- The gateway sees every request, so its usage log is where labels such as model and replica can be recorded for each one.

**Use this procedure when** a latency percentile misses its target, or users complain, and you do not yet know which requests are affected.

**Two new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Percentiles segmented by dimension** | Group requests by a label, then compute a percentile inside each group. |
| **Tail attribution by phase** | For the slowest requests in a group, find which phase holds their *extra* time. |

A **dimension** is a label you can group by, such as model, replica or prompt-length bucket. A **slice** is the set of requests that share one value of a dimension, or one combination of values ("replica s2, long prompts").

Earlier you merged histogram buckets across replicas to get one correct fleet-wide p99. Here you take the requests apart again, on purpose.

> [!question] Entry Prediction  
> A chat service promises **p99 TTFT ≤ 2,000 ms**. In the last hour it served 1,000 requests, and the global p99 TTFT was **4,080 ms**. A teammate says: "Long prompts take longest to prefill. Cap the prompt length."
>
> Which statement does the number 4,080 ms support by itself?
>
> - A. Long prompts are the slow requests.
> - B. Every replica is slow.
> - C. At least 1% of requests waited 4,080 ms or longer for their first token.
> - D. A typical request waits about 4,080 ms.

> [!check]- Answer & Why  
> **C.** A percentile sorts the latency values and picks one by position. Sorting keeps the numbers and ignores every label, so the result cannot say which model, replica or prompt length produced it.
>
> A and B may or may not be true; the number alone cannot tell you. D confuses the tail with the middle: p99 describes the slow end, and p50 describes the typical request.

### Conceptual Why + Worked Example

#### Why slicing works

A global percentile blends every population into one list. If one group is slow and the others are healthy, the global p99 reports the slow group's *value* without its *name*.

Grouping restores the name. If you split by a label and one group is bad while its siblings are fine, that label is telling you something. If every group is equally bad, that label does not separate the problem, so you try another.

#### The log

Each line of `requests.jsonl` describes one finished request. This script creates a **synthetic** log (invented data) so that you can reproduce every number below. In it, `prefill_ms` includes the first token step, so TTFT = queue + prefill.

```python
# make_log.py
import json

# model, replica, prompt_tokens, queue_ms, prefill_ms, how_many
groups = [
    ("small", "s1",   400,   20,   80, 360),
    ("small", "s2",   400,   20,   80, 324),
    ("small", "s2",   400, 4000,   80,  36),
    ("small", "s1", 12000,   20,  900,  40),
    ("small", "s2", 12000,   20,  900,  36),
    ("small", "s2", 12000, 4000,  900,   4),
    ("large", "l1",   400,   30,  270, 150),
    ("large", "l1", 12000,   30, 1670,  50),
]

with open("requests.jsonl", "w") as f:
    for model, replica, prompt_tokens, queue_ms, prefill_ms, how_many in groups:
        for i in range(how_many):
            record = {
                "model": model,
                "replica": replica,
                "prompt_tokens": prompt_tokens,
                "queue_ms": queue_ms,
                "prefill_ms": prefill_ms,
                "ttft_ms": queue_ms + prefill_ms,
            }
            f.write(json.dumps(record) + "\n")
```

#### Step 1: Fix the question

Write down the metric, the limit and the window before touching data: **TTFT, p99 ≤ 2,000 ms, the last hour.** "Slow" could also have meant slow token streaming (TPOT) or slow full answers (E2E), and those involve different phases.

#### Step 2: Split by one dimension at a time

```python
# slice.py
import json
import math

SLO_MS = 2000

def percentile(values, p):              # nearest-rank; p is 50, 99, ...
    ordered = sorted(values)
    rank = math.ceil(p * len(ordered) / 100)
    return ordered[rank - 1]

def length_bucket(prompt_tokens):
    if prompt_tokens < 1000:
        return "short"
    if prompt_tokens < 8000:
        return "medium"
    return "long"

def group_by(records, fields):
    groups = {}
    for record in records:
        # a tuple, e.g. ("s2", "long"), can serve as a dictionary key
        key = tuple(record[name] for name in fields)
        if key not in groups:
            groups[key] = []
        groups[key].append(record)
    return groups

def report(records, fields):
    print("by", " + ".join(fields))
    for key, group in sorted(group_by(records, fields).items()):
        values = [r["ttft_ms"] for r in group]
        over = sum(1 for v in values if v > SLO_MS)
        print(" ", " / ".join(key), "n =", len(group),
              "p99 =", percentile(values, 99), "over =", over)

records = []
with open("requests.jsonl") as f:
    for line in f:
        record = json.loads(line)
        record["bucket"] = length_bucket(record["prompt_tokens"])
        records.append(record)

print("global p99 =", percentile([r["ttft_ms"] for r in records], 99))
report(records, ["model"])
report(records, ["replica"])
report(records, ["bucket"])
report(records, ["replica", "bucket"])
```

Why each choice:

- **One `group_by` for every dimension.** A new dimension costs one line, so you are not tempted to stop after the first.
- **`n` beside every p99.** A percentile from very few requests is weak.
- **`over` beside every p99.** It counts how many requests in the slice actually missed the limit.

#### Step 3: Read the single splits

The global p99 is 4,080 ms, and 40 requests are over the limit.

| Split | Slice | n | p99 TTFT (ms) | Over limit |
| --- | --- | --- | --- | --- |
| model | large | 200 | 1,700 | 0 |
| model | small | 800 | **4,080** | 40 |
| replica | l1 | 200 | 1,700 | 0 |
| replica | s1 | 400 | 920 | 0 |
| replica | s2 | 400 | **4,080** | 40 |
| bucket | long | 130 | **4,900** | 4 |
| bucket | short | 870 | **4,080** | 36 |

- **Prompt length does not separate the problem.** Both buckets miss the limit.
- **Model separates it partly.** Only `small` misses.
- **Replica separates it most sharply.** `s1` and `s2` serve the same model with the same mix of prompt lengths, yet only `s2` misses.

#### Step 4: Cross the dimensions

A single split can mislead, because one label may carry another with it. `small` looks bad only because `s2` is inside it. Crossing two dimensions checks this.

| Replica | Short: p99 (n) | Long: p99 (n) |
| --- | --- | --- |
| l1 | 300 (150) | 1,700 (50) |
| s1 | 100 (360) | 920 (40) |
| s2 | **4,080** (360) | **4,900** (40) |

The whole `s2` row is bad, in both columns. The slice is **replica s2**, at every prompt length.

The proposed prompt cap would have touched only the 4 long requests among the 40 misses. The other 36 had short prompts.

#### Step 5: Attribute the tail to a phase

Now compare two sets of requests **inside s2**: the tail (at or above its p99) and the typical ones (at or below its p50). Add this to `slice.py`:

```python
def average(group, field):
    return sum(r[field] for r in group) / len(group)

def compare_phases(tail, baseline, phases):
    for phase in phases:
        base = average(baseline, phase)
        slow = average(tail, phase)
        print(phase, "baseline", base, "tail", slow, "extra", slow - base)

s2 = [r for r in records if r["replica"] == "s2"]
values = [r["ttft_ms"] for r in s2]
tail = [r for r in s2 if r["ttft_ms"] >= percentile(values, 99)]
typical = [r for r in s2 if r["ttft_ms"] <= percentile(values, 50)]
compare_phases(tail, typical, ["queue_ms", "prefill_ms"])
```

| Phase | Typical (ms) | Tail (ms) | Extra (ms) |
| --- | --- | --- | --- |
| Queue | 20 | 4,000 | **3,980** |
| Prefill | 80 | 162 | 82 |

Queue wait holds $3980 / (3980 + 82) \approx 98\%$ of the extra time.

The tail here has 40 requests, which is more than 1% of 400. Many requests tie at the p99 value, and "at or above" keeps all of them.

**Why not take the p99 of each phase instead?** Because percentiles do not add. Inside s2, p99 queue is 4,000 ms and p99 prefill is 900 ms, a sum of 4,900 ms. The p99 TTFT is 4,080 ms. The two phase percentiles come from *different requests*. Attribution must follow the *same* requests through all their phases.

#### The drill-down as a picture

```mermaid
flowchart TD
    A["All requests<br/>p99 TTFT 4,080 ms"] --> L["Model large (l1)<br/>1,700 ms: within limit"]
    A --> S["Model small<br/>4,080 ms: miss"]
    S --> S1["Replica s1<br/>920 ms: within limit"]
    S --> S2["Replica s2<br/>4,080 ms: miss"]
    S2 --> Q["Queue: +3,980 ms<br/>in tail requests"]
    S2 --> P["Prefill: +82 ms<br/>in tail requests"]
```

**The finding:** "p99 TTFT misses because of replica s2, at all prompt lengths, and the extra time is queue wait."

This says *where* the time is. It does not yet say *why* s2 is making requests wait. That is the next unit's job.

### Faded Example

A different service has the same limit, **p99 TTFT ≤ 2,000 ms**. Its 1,000 requests are summarized here:

| Replica | Bucket | n | Queue (ms) | Prefill (ms) | TTFT (ms) |
| --- | --- | --- | --- | --- | --- |
| r1 | short | 470 | 50 | 150 | 200 |
| r1 | long | 30 | 100 | 3,100 | 3,200 |
| r2 | short | 480 | 50 | 150 | 200 |
| r2 | long | 20 | 100 | 3,100 | 3,200 |

**Step 1 (done for you).** The global p99 is at rank $\lceil 0.99 \times 1000 \rceil = 990$, where $\lceil\ \rceil$ means "round up". There are 950 requests at 200 ms, so rank 990 falls among the 3,200 ms requests. Global p99 = **3,200 ms**, a miss.

> [!question] Step 2: Split by replica  
> Each replica has 500 requests. Compute the p99 for r1 and r2. What do you conclude?

> [!check]- Answer & Why  
> Rank $= \lceil 0.99 \times 500 \rceil = 495$. r1 has 470 fast requests and r2 has 480, so rank 495 is 3,200 ms in **both**.
>
> Replica does not separate the problem, because both siblings look the same. Move to another dimension.

> [!question] Step 3: Split by prompt-length bucket  
> Compute n and p99 for short and long.

> [!check]- Answer & Why  
> Short: n = 950, p99 = **200 ms**. Long: n = 50, p99 = **3,200 ms**.
>
> This split puts all the misses on one side and none on the other, so the slice is **long prompts**. With only 50 requests, rank $\lceil 49.5 \rceil = 50$ is the slowest one, so report "50 of 50 over the limit" along with the p99.

> [!question] Step 4: Attribute to a phase  
> Every long request takes 3,200 ms, so comparing the slice's tail with its own typical requests shows no difference. Fill the blanks, then name the phase.
>
> 
>
```python
tail     = [r for r in records if r["bucket"] == ______]
baseline = [r for r in records if r["bucket"] == ______]
compare_phases(tail, baseline, ["queue_ms", "prefill_ms"])
```

> [!check]- Answer & Why  
> The blanks are `"long"` and `"short"`. When the **whole slice** is slow, its own middle is slow too, so the baseline must be a slice that meets the limit.
>
> Queue: $100 - 50 = 50$ ms extra. Prefill: $3100 - 150 = 2950$ ms extra. **Prefill** holds $2950 / 3000 \approx 98\%$ of it.
>
> Long prompts are expected to need more prefill. Attribution does not call this a bug. It shows that reaching the limit for this slice means reducing prefill time, and that removing all queue wait would still leave 3,100 ms.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Slice has fewer than 100 requests | Nearest-rank p99 is simply the maximum, so one odd request sets it. | Report n and the count over the limit, or use a longer window. |
| Many dimensions crossed at once | 3 models × 6 replicas × 3 buckets = 54 slices, about 18 requests each from 1,000. | Split singly first, then cross only the dimensions that separated something. |
| Requests with no TTFT (timeouts, 429s, cancellations) | Leaving them out can make the worst slice look healthy. | Count them per slice and print that count beside the p99. |
| Averaging p99s across slices | $(920 + 4080 + 1700) / 3$ describes no group of requests. | Recompute from the raw requests, or merge histogram bucket counts. |
| No split separates anything | Everything is affected equally, or the label that matters is not in your split. | Try another label, such as the 5-minute window in which the request arrived. |
| Output lengths differ between slices | E2E can be higher only because answers are longer. | Compare TPOT and output token counts, not decode time alone. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> The limit is **p99 E2E ≤ 6,000 ms**. Every request generates 101 output tokens.
>
| Replica | Bucket | n | Queue (ms) | Prefill (ms) | Decode (ms) |
| --- | --- | --- | --- | --- | --- |
| q1 | short | 450 | 40 | 160 | 2,000 |
| q1 | long | 50 | 40 | 960 | 2,000 |
| q2 | short | 460 | 40 | 160 | 2,000 |
| q2 | long | 40 | 40 | 960 | 9,000 |
>
> 1. Find the global p99.
> 2. Split by replica, then by bucket.
> 3. Name the slice, and the `group_by` fields that reveal it.
> 4. Name the phase, choose a fair baseline, and compare TPOT.

> [!check]- Answer & Why  
> **1. Global.** E2E values are 2,200 ms (910 requests), 3,000 ms (50) and 10,000 ms (40). Rank 990 gives **10,000 ms**, a miss.
>
> **2. Single splits.** By replica: q1 = 3,000 ms and q2 = 10,000 ms. By bucket: short = 2,200 ms and long = 10,000 ms. *Both* dimensions look guilty, which is the cue to cross them.
>
> **3. Slice.** `group_by(records, ["replica", "bucket"])` shows that only **q2 / long** misses. q2's short requests and q1's long requests are healthy, so neither "replica q2" nor "long prompts" is precise enough. With n = 40, also report that all 40 are over the limit.
>
> **4. Phase.** Use q1 / long as the baseline: same prompt length, healthy replica. Queue and prefill differ by 0 ms, and decode is 7,000 ms longer. The phase is **decode**.
>
> $$
> \text{TPOT} = \frac{\text{decode time}}{\text{output tokens} - 1}
> $$
>
> Baseline: $2000 / 100 = 20$ ms. Slice: $9000 / 100 = 90$ ms. Output lengths are equal, so each token really is slower in this slice.

> [!question] Transfer  
> A dashboard shows **global p99 TTFT = 900 ms** against a 2,000 ms limit, over 10,000 requests. Users of a code-review feature, which runs on its own model and sent 60 of those requests, say it hangs. A teammate replies: "p99 is green, so it is on their side." Is that justified?

> [!check]- Answer & Why  
> **No.** The 60 requests are $60 / 10{,}000 = 0.6\%$ of traffic, which is less than the 1% that p99 leaves above it. All 60 could take 30 seconds and rank 9,900 would still land among the other 9,940 requests. If those are fast, the dashboard stays green.
>
> Split by model. With n = 60 the p99 is the maximum, so also report how many of the 60 missed the limit and how many never received a first token. Then attribute the slow ones to queue or prefill.
>
> A healthy global p99 does not show that every slice is healthy.

### Retention Anchors

**Decision triggers**

- "It is slow" → fix the metric, limit and window first.
- Global p99 misses → split by model, replica and prompt-length bucket.
- Two dimensions both look bad → cross them.
- You have the slice → compare phases for its tail against a healthy baseline.
- A small group complains while p99 is green → slice for that group.

**Invariants**

- A global percentile carries a value and no labels.
- Phases are attributed on the *same requests*; phase percentiles do not add.
- Every slice's percentile travels with its n.

**Error traps**

- Blaming the usual suspect (long prompts) before splitting.
- Stopping at the first split that looks bad.
- Dropping requests that never produced a first token.
- Treating "where the time is" as if it were "why".

**The sentence to produce:** "*Metric* misses its limit in *slice*, and the extra time is in *phase*."
