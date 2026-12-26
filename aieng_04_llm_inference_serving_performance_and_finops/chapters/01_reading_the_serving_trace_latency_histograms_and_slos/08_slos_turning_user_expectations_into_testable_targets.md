## SLOs: Turning User Expectations into Testable Targets

### Advance Organizer

You are learning to read a **serving trace**, the log of what happened to each request. You can already measure waiting. This unit turns those measurements into a yes-or-no answer to "Is the service good enough?"

You will reuse three ideas:

- **TTFT, TPOT, E2E:** time to first token, time per output token after the first, and total time, where E2E = TTFT + (output tokens − 1) × TPOT.
- **Nearest-rank percentile:** sort $n$ values and take the one at position $p\% \times n$, rounded up.
- **Average tokens/sec:** a single rate that mixes the wait and the streaming speed, so it hides what the user felt.

> [!question] Entry Prediction  
> A team's target is "**average** TTFT at most 800 ms". In the last 60 seconds, 10 chat requests had these TTFTs in milliseconds:
>
> `280, 310, 260, 350, 300, 290, 330, 280, 2600, 2400`
>
> Predict two things before calculating. Does the target pass? Did users reliably see a first token within 800 ms?

> [!check]- Answer & Why  
> The target **passes**: the total is 7,400 ms, so the average is 740 ms. Yet 2 of 10 users waited 2.4 seconds or more.
>
> The eight fast requests pull the average down far enough to cover for the two slow ones. An average describes the total waiting shared out equally, and no user receives an equal share.

---

### Concrete-to-Abstract Model

#### The concrete case

The trace below comes from a **gateway**, the single front-door program that receives every request and passes it to a replica. **Telemetry** means the measurements such a system records about itself.

Times are in milliseconds on the gateway's one clock. `first` and `last` mark the first and last output token, and `out` counts output tokens. Status `503` means the service was unavailable and returned no answer.

The `class` field records what kind of work sent the request. Here `interactive` is a person watching a chat reply, and `agent` is a program making model calls one after another.

Save this as `trace.jsonl` (one JSON record per line):

```json
{"id":"i1","class":"interactive","arrive":0,"first":280,"last":3280,"out":101,"status":200}
{"id":"i2","class":"interactive","arrive":6000,"first":6310,"last":9510,"out":101,"status":200}
{"id":"i3","class":"interactive","arrive":12000,"first":12260,"last":15060,"out":101,"status":200}
{"id":"i4","class":"interactive","arrive":18000,"first":18350,"last":25350,"out":101,"status":200}
{"id":"i5","class":"interactive","arrive":24000,"first":24300,"last":27300,"out":101,"status":200}
{"id":"i6","class":"interactive","arrive":30000,"first":30290,"last":33390,"out":101,"status":200}
{"id":"i7","class":"interactive","arrive":36000,"first":36330,"last":39230,"out":101,"status":200}
{"id":"i8","class":"interactive","arrive":42000,"first":42280,"last":45280,"out":101,"status":200}
{"id":"i9","class":"interactive","arrive":48000,"first":50600,"last":54100,"out":101,"status":200}
{"id":"i10","class":"interactive","arrive":54000,"first":56400,"last":60400,"out":101,"status":200}
{"id":"a1","class":"agent","arrive":1000,"first":1900,"last":6900,"out":201,"status":200}
{"id":"a2","class":"agent","arrive":7000,"first":8100,"last":14100,"out":201,"status":200}
{"id":"a3","class":"agent","arrive":13000,"first":14000,"last":19600,"out":201,"status":200}
{"id":"a4","class":"agent","arrive":19000,"first":20200,"last":26600,"out":201,"status":200}
{"id":"a5","class":"agent","arrive":25000,"first":null,"last":null,"out":0,"status":503}
{"id":"a6","class":"agent","arrive":31000,"first":31950,"last":40950,"out":201,"status":200}
{"id":"a7","class":"agent","arrive":37000,"first":38300,"last":44300,"out":201,"status":200}
{"id":"a8","class":"agent","arrive":43000,"first":44050,"last":49850,"out":201,"status":200}
{"id":"a9","class":"agent","arrive":49000,"first":null,"last":null,"out":0,"status":503}
{"id":"a10","class":"agent","arrive":55000,"first":56150,"last":62350,"out":201,"status":200}
```

#### The picture

Here are the ten interactive TTFTs on one line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 180" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
<title>Interactive TTFT values against mean, threshold and p90 (svg_diagram)</title>  
<line x1="40" y1="120" x2="650" y2="120" stroke="currentColor" />  
<g stroke="currentColor"><line x1="40" y1="120" x2="40" y2="126" /><line x1="240" y1="120" x2="240" y2="126" /><line x1="440" y1="120" x2="440" y2="126" /><line x1="640" y1="120" x2="640" y2="126" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="40" y="139">0</text><text x="240" y="139">1000</text><text x="440" y="139">2000</text><text x="640" y="139">3000 ms</text></g>  
<g fill="`#2f7fd1`"><circle cx="92" cy="111" r="4" /><circle cx="96" cy="102" r="4" /><circle cx="96" cy="93" r="4" /><circle cx="98" cy="84" r="4" /><circle cx="100" cy="75" r="4" /><circle cx="102" cy="66" r="4" /><circle cx="106" cy="57" r="4" /><circle cx="110" cy="48" r="4" /></g>  
<g fill="`#d9534f`"><circle cx="520" cy="111" r="5" /><circle cx="560" cy="111" r="5" /></g>  
<line x1="200" y1="30" x2="200" y2="120" stroke="`#e08a00`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="206" y="34" fill="currentColor">threshold 800 ms</text>  
<text x="118" y="52" fill="currentColor">8 fast</text>  
<line x1="520" y1="78" x2="520" y2="104" stroke="currentColor" />  
<text x="520" y="70" fill="currentColor" text-anchor="middle">p90 = 2400 ms (slow side)</text>  
<path d="M188 143 L182 154 L194 154 Z" fill="currentColor" />  
<text x="188" y="170" fill="currentColor" text-anchor="middle">mean 740 ms (looks fine)</text>  
</svg>

The mean (the ordinary average) sits left of the threshold, where no request actually landed. The 90th percentile sits out with the slow requests.

#### The abstraction: an SLO

A **service level objective (SLO)** is a target that a program can test. It has three numeric parts, applied to one metric and one kind of work:

| Part | Question it answers | Example |
| --- | --- | --- |
| **Percentile** | What share of requests must be fine? | 90% |
| **Threshold** | What counts as fine for one request? | TTFT ≤ 800 ms |
| **Window** | Over which stretch of time do we judge? | every 60 s |

Read it as one sentence: "For interactive requests, in every 60-second window, **p90** TTFT is **at most 800 ms**."

The window matters. Suppose each minute of an hour has 100 requests, and during one minute all 100 miss. Over the hour, 5,900 of 6,000 are fine (98.3%), so an hourly p95 target passes. During that one minute, 0% were fine.

#### Attainment and goodput

**Attainment** is the share of requests that met the target:

$$
\text{attainment} = \frac{\text{requests that met it}}{\text{all requests counted}}
$$

**Goodput** is the rate of requests that met *all* their latency targets:

$$
\text{goodput} = \frac{\text{requests that met every target}}{\text{window length in seconds}}
$$

Ordinary request throughput counts every finished answer. Goodput counts only the answers that were good enough. Some serving research (for example, the DistServe paper) uses "goodput" for the highest request rate a system can take while still hitting its attainment goal, so say which meaning you use.

**The invariant.** For one metric, these two checks always give the same verdict with nearest-rank percentiles:

$$
\text{p90 value} \le \text{threshold} \iff \text{attainment} \ge 90\%
$$

The reason is that the p90 is the value at the 90% position in the sorted list. It is within the threshold only if everything up to that position is too.

```mermaid
flowchart LR
    A["One trace record"] --> B["Read its class"]
    B --> C["Compute TTFT and TPOT"]
    C --> D{"Within that class's thresholds?"}
    D -->|yes| E["Good"]
    D -->|no, or failed| F["Miss"]
    E --> G["Attainment = good / all"]
    F --> G
    E --> H["Goodput = good / window seconds"]
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the interactive class

**Step 1: Write the SLOs before looking at results.** Choosing thresholds afterwards tempts you to pick ones that pass.

- p90 TTFT ≤ 800 ms, every 60 s
- p90 TPOT ≤ 50 ms, every 60 s

TTFT and TPOT get separate targets because they are different experiences: waiting for text to start, and watching it flow. We use p90 because with only 10 requests, p95 lands at position 10, which is just the single worst value.

**Step 2: Extract the two metrics per request.** TTFT = `first − arrive`. TPOT = `(last − first) ÷ (out − 1)`. For `i4`, that is 18350 − 18000 = 350 ms, and (25350 − 18350) ÷ 100 = 70 ms.

| Request | i1 | i2 | i3 | i4 | i5 | i6 | i7 | i8 | i9 | i10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TTFT (ms) | 280 | 310 | 260 | 350 | 300 | 290 | 330 | 280 | **2600** | **2400** |
| TPOT (ms) | 30 | 32 | 28 | **70** | 30 | 31 | 29 | 30 | 35 | 40 |

**Step 3: Count attainment for each metric.** TTFT is met by 8 of 10 (80%), which **fails**. TPOT is met by 9 of 10 (90%), which **passes**. Separate results tell you *which* experience is broken: here it is the wait to start.

**Step 4: Cross-check with percentiles.** Position 9 of the sorted TTFTs is 2400 ms, above 800. Position 9 of the sorted TPOTs is 40 ms, below 50. Both agree with Step 3.

**Step 5: Count requests that met both.** `i4`, `i9` and `i10` each miss something, so 7 of 10 are good (70%). A user experiences one whole request, so one miss spoils it.

**Step 6: Compute goodput.** 7 good requests ÷ 60 s ≈ 0.117 requests/s. All 10 finished, but only 7 were delivered as promised. (A request belongs to the window in which it arrived, so `i10` counts here.)

#### Faded practice: the agent class

The SLOs are p90 TTFT ≤ 1500 ms and p90 TPOT ≤ 40 ms, every 60 s. Step 2 is done for you:

| Call | a1 | a2 | a3 | a4 | a5 | a6 | a7 | a8 | a9 | a10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TTFT (ms) | 900 | 1100 | 1000 | 1200 | 503 | 950 | 1300 | 1050 | 503 | 1150 |
| TPOT (ms) | 25 | 30 | 28 | 32 | 503 | 45 | 30 | 29 | 503 | 31 |

> [!question] Your turn  
> Find TTFT attainment, TPOT attainment, the number of calls meeting both, and goodput. First decide how the two `503` calls count, and say why.

> [!check]- Answer & Why  
> **Count each 503 as a miss on every target.** The caller waited and got nothing, which is worse than a slow answer.
>
> - TTFT: 8 of 10 = 80%, **fail**.
> - TPOT: 7 of 10 = 70%, **fail** (`a6`, `a5`, `a9`).
> - Both: 7 of 10 = 70%.
> - Goodput: 7 ÷ 60 ≈ 0.117 requests/s.
>
> If you dropped the 503s, TTFT would show 8 of 8 = 100% and pass. A service could then improve its score by turning people away.

**Counting rules for unfinished requests.** Write these into the SLO. A sensible default is that errors such as `429` (too many requests) and `503`, and timeouts, count as misses. If a user cancels after the TTFT threshold has passed with no token, count a miss. If they cancel before it, leave the request out of TTFT attainment and report how many you left out.

#### Check both classes with your own code

Save this next to `trace.jsonl` and run it. It treats a failed request's times as `float("inf")`, meaning "larger than any number", because the token never arrived.

```python
import json
import math

WINDOW_S = 60
SLOS = {
    "interactive": {"pct": 90, "ttft_ms": 800, "tpot_ms": 50},
    "agent": {"pct": 90, "ttft_ms": 1500, "tpot_ms": 40},
}

def metrics(r):
    if r["status"] != 200:
        return float("inf"), float("inf")
    ttft = r["first"] - r["arrive"]
    if r["out"] > 1:
        tpot = (r["last"] - r["first"]) / (r["out"] - 1)
    else:
        tpot = 0  # one token: there is no gap to time
    return ttft, tpot

def nearest_rank(values, pct):
    ordered = sorted(values)
    rank = math.ceil(pct * len(ordered) / 100)
    return ordered[rank - 1]

def load(path):
    groups = {}
    with open(path) as f:
        for line in f:
            r = json.loads(line)
            name = r["class"]
            if name not in groups:
                groups[name] = []
            groups[name].append(metrics(r))
    return groups

def check(label, values, limit, pct):
    met = 0
    for v in values:
        if v <= limit:
            met += 1
    n = len(values)
    verdict = "PASS" if met * 100 >= pct * n else "FAIL"
    p = nearest_rank(values, pct)
    print(f"  {label}: p{pct}={p} ms  attainment={100 * met / n:.0f}%  {verdict}")

def report(path):
    for name, rows in load(path).items():
        slo = SLOS[name]
        ttfts = []
        tpots = []
        good = 0
        for ttft, tpot in rows:
            ttfts.append(ttft)
            tpots.append(tpot)
            if ttft <= slo["ttft_ms"] and tpot <= slo["tpot_ms"]:
                good += 1
        print(f"{name} (n={len(rows)})")
        check("TTFT", ttfts, slo["ttft_ms"], slo["pct"])
        check("TPOT", tpots, slo["tpot_ms"], slo["pct"])
        print(f"  met both: {good}/{len(rows)}  goodput={good / WINDOW_S:.3f} req/s")

report("trace.jsonl")
```

Expected output:

```text
interactive (n=10)
  TTFT: p90=2400 ms  attainment=80%  FAIL
  TPOT: p90=40.0 ms  attainment=90%  PASS
  met both: 7/10  goodput=0.117 req/s
agent (n=10)
  TTFT: p90=inf ms  attainment=80%  FAIL
  TPOT: p90=inf ms  attainment=70%  FAIL
  met both: 7/10  goodput=0.117 req/s
```

This script covers the trace above, which has no cancelled or cut-off streams. Add your counting rule for those before using it on real logs.

#### Misconception repair 1: "An average target protects users"

It does not. Your trace passes an 800 ms average while 20% of chat users waited more than 2 seconds. A percentile target limits **how many** requests may miss the threshold. An average sets no such limit.

Average tokens/sec fails in the same way. Request `i9` delivered 101 tokens in 6.1 s (16.6 tokens/s). Request `i4` took 7.35 s (13.7 tokens/s). The rate ranks `i9` as better, although its user stared at an empty screen for 2.6 s, against 0.35 s for `i4`.

Even a percentile has a limit: p90 says nothing about *how badly* the other 10% did. Look at the slowest values too.

#### Misconception repair 2: "One latency SLO fits every workflow"

A **workflow class** is a group of requests whose users are hurt by delay in the same way. Each class gets its own SLOs. The numbers below are teaching choices, not industry standards.

| Class | Who is waiting | TTFT SLO | TPOT SLO | Also needed |
| --- | --- | --- | --- | --- |
| **Interactive** | A person watching text appear | p90 ≤ 800 ms | p90 ≤ 50 ms | Nothing extra here |
| **Multi-step agent** | A person waiting for a whole chain of calls | p90 ≤ 1500 ms per call | p90 ≤ 40 ms per call | A finish-time target for the whole run |
| **Batch** | Nobody, until a deadline | None, on purpose | None, on purpose | All jobs done by the deadline |

**Why agents differ: delays add up.** Take a run of 8 calls, one after another, each producing 201 tokens. Even if every call lands exactly on its thresholds:

$$
\text{E2E per call} = 1.5 + 200 \times 0.040 = 9.5 \text{ s}, \qquad 8 \times 9.5 = 76 \text{ s}
$$

Slow calls also get more chances to occur. Suppose each call is on time 95% of the time, independently of the others. All 8 are on time only $0.95^8 \approx 66\%$ of the time, so about a third of runs contain a slow call. Real slowdowns often come in clusters, so measure whole runs directly.

**Why batch differs: the deadline is what matters.** A job producing 1,800,000 output tokens within 1 hour needs, on average across all replicas:

$$
\text{rate} = \frac{1{,}800{,}000 \text{ tokens}}{3600 \text{ s}} = 500 \text{ tokens/s}
$$

An 800 ms TTFT target would mark a 5-minute queue wait as a failure even if the job finishes on time. You might then buy hardware that helps nobody.

---

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> **A. Explain.** TTFT attainment is 92% and TPOT attainment is 93%. Why might a p90 promise that *each request* meets *both* still be broken?
>
> **B. Apply.** A support chat has the SLO "p95 TTFT ≤ 1 s over each 100 s window". Two replicas report counts, with a histogram bucket edge at exactly 1 s:
>
| Replica | Requests | TTFT ≤ 1 s |
| --- | --- | --- |
| X | 150 | 144 |
| Y | 50 | 30 |
>
> Find the service's attainment, its verdict, and its goodput judged on TTFT alone.
>
> **C. Design.** An overnight job labels 40,000 support tickets at about 90 output tokens each. It starts at 02:00 and must be finished by 06:00. Write its SLO and the average output rate it needs.

> [!check]- Answer & Why  
> **A.** The misses can fall on *different* requests. With 8% missing TTFT and 7% missing TPOT, as many as 15% could miss something, leaving only 85% good. Joint attainment must be counted request by request.
>
> **B.** Add the counts: (144 + 30) ÷ (150 + 50) = 174 ÷ 200 = **87%, fail**. Goodput = 174 ÷ 100 s = **1.74 requests/s**.
>
> Averaging the replicas' percentages, (96% + 60%) ÷ 2 = 78%, is wrong because it gives 50 requests the same weight as 150. Replica Y is where to investigate first. The bucket edge at the threshold is what makes these counts exact.
>
> **C.** "Every nightly run finishes all 40,000 tickets by 06:00." Set no TTFT or TPOT target, since nobody watches the tokens arrive.
>
> The job has 40,000 × 90 = 3,600,000 tokens and 4 hours (14,400 s), so it needs at least **250 output tokens/s** on average. Plan some spare capacity for retries.

---

### Retention Anchors

**Core primitives**

- **SLO** = percentile + threshold + window, stated for one metric and one workflow class.
- **Attainment** = requests that met the target ÷ requests counted.
- **Goodput** = requests that met every target ÷ window seconds.
- **Workflow classes:** interactive, multi-step agent, and batch.

**Causal edges**

- Fast requests dilute slow ones, so an average can pass while users suffer.
- Misses on different requests stack up, so joint attainment can be lower than either single attainment.
- Sequential calls add their times, so an agent run is much slower than any one call.

**Boundary conditions**

- "Percentile within threshold" equals "attainment at or above that percentage" for **one metric** at a time.
- With few requests, a high percentile is just the worst value.
- Long windows can hide short outages.
- State how errors, timeouts and cancellations count before computing anything.
- When combining replicas, add the counts. Do not average percentages or percentiles.
