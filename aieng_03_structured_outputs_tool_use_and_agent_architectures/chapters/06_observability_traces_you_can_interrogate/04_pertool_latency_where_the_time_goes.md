## Per-Tool Latency: Where the Time Goes

### Advance Organizer

A support agent handles refund requests, and users say it "sometimes hangs." The team's dashboard says the payment service averages about 1.1 seconds. One engineer spends a week making the order lookup six times faster. **The runs get no faster.**

Two things went wrong. The average hid how slow the slow calls were, and the order lookup was never what the run was waiting for.

**Latency** is the time from starting a call until its result comes back. **Per-tool latency** means collecting those times separately for each tool or model call, so that one slow tool cannot hide inside a run total.

**Goal:** from raw start and end times, work out each tool's typical and slow-case latency, then find the chain of steps that sets the run's total duration.

**You need two earlier ideas:**

- **Parallel steps:** independent calls can run at the same time, and a merge step waits for their results.
- **Instrumented harness:** your wrapper writes a span (name, start, end, status) for every model and tool call.

**Use this procedure when** a run is too slow, before choosing what to speed up, and again after the change to check that it worked.

---

> [!question] Entry Prediction  
> A log holds 20 calls to `get_payment`. Their average is 1,078.5 milliseconds (ms; 1,000 ms is one second). How many of the 20 calls do you expect took somewhere near 1,078 ms?

> [!check]- Answer & Why  
> In the log used below, **none did**. Seventeen calls took under 500 ms, one took 2,400 ms, and two took 6,000 ms.
>
> An average adds everything up and shares it out evenly. A few very large values pull it upward, to a number that may describe neither the fast calls nor the slow ones.

---

### Conceptual Why + Worked Example

#### Step 1: Turn spans into durations, grouped by tool

Each log line is one span. Here are two:

```json
{"trace_id": "r-118", "name": "get_order",   "start_ms": 800, "end_ms": 1100, "status": "ok"}
{"trace_id": "r-118", "name": "get_payment", "start_ms": 800, "end_ms": 3200, "status": "ok"}
```

The duration is end minus start: 300 ms and 2,400 ms. Do this for every span, and put each result in a list for its `name`.

**Why:** "the run took 4.9 s" cannot tell you which tool was slow. A list per tool can.

#### Step 2: Sort, then read two positions

These are all 20 `get_payment` durations, sorted from fastest to slowest:

| Positions | Durations (ms) |
| --- | --- |
| 1–5 | 360, 370, 380, 390, 400 |
| 6–10 | 400, 410, 420, 420, **430** |
| 11–15 | **430**, 440, 450, 450, 460 |
| 16–20 | 470, 490, 2400, **6000**, 6000 |

The **median** is the middle of the sorted list. With an even count there are two middle values (positions 10 and 11), so take their average: 430 ms. It answers "what is a typical call like?"

A **percentile** is a cut-off that a given share of values falls at or below. The **95th percentile (p95)** is a value that at least 95 of every 100 calls were as fast as, or faster than. To find it, compute a position and round **up** to a whole number:

$$
\text{position} = \lceil 0.95 \times n \rceil
$$

Here $n$ is the number of calls and $\lceil\ \rceil$ means "round up." With $n = 20$, the position is 19, so p95 is **6,000 ms**. It answers "how bad is the slow end?"

Some libraries estimate percentiles by blending neighbouring values, so their results can differ slightly. State which method you used.

#### Step 3: Compare with the average

| Summary | Value | What it tells you |
| --- | --- | --- |
| Average | 1,078.5 ms | Total time shared evenly; matches no call here |
| Median | 430 ms | The typical call is quick |
| p95 | 6,000 ms | The slow end is about 14 times the median |

**Why this matters:** the average suggests every call is mildly slow. The sorted list shows that most are fast and a few are very slow. Those need different fixes: the slow few call for a look at timeouts and retries, not a general speed-up.

#### The same steps in code

```python
import math

def latency_by_tool(spans):
    durations = {}                          # name -> list of ms
    for s in spans:
        ms = s["end_ms"] - s["start_ms"]
        durations.setdefault(s["name"], []).append(ms)

    report = {}
    for name, values in durations.items():
        ordered = sorted(values)
        n = len(ordered)
        mid = n // 2                        # divide, drop the remainder
        if n % 2 == 1:                      # odd count: one middle value
            median = ordered[mid]
        else:                               # even count: average two
            median = (ordered[mid - 1] + ordered[mid]) / 2
        position = math.ceil(95 * n / 100)  # round up; counts from 1
        report[name] = {"count": n, "median": median,
                        "p95": ordered[position - 1]}  # lists count from 0
    return report
```

A user waits for the **whole run**, not for one tool. Apply the same sorting to the durations of your top-level run spans to see what users actually wait.

#### Step 4: Find the critical path

Now look inside one run, `r-118`. It classifies the request, makes three lookups in parallel, decides, then issues the refund with its idempotency key.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 280" role="img" aria-label="Timeline of run r-118. The critical path is classify, get_payment, decide, issue_refund. get_order and get_policy finish early and have spare time.">  
<title>Run r-118 timeline, drawn to scale (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="280" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="`#111827`">Run r-118, drawn to scale (svg_diagram)</text>  
<g font-size="12" fill="`#111827`" text-anchor="end">  
<text x="140" y="59">classify</text>  
<text x="140" y="89">get_order</text>  
<text x="140" y="119">get_payment</text>  
<text x="140" y="149">get_policy</text>  
<text x="140" y="179">decide</text>  
<text x="140" y="209">issue_refund</text>  
</g>  
<g fill="`#c2410c`">  
<rect x="150" y="45" width="80" height="20" />  
<rect x="230" y="105" width="240" height="20" />  
<rect x="470" y="165" width="120" height="20" />  
<rect x="590" y="195" width="50" height="20" />  
</g>  
<g fill="`#94a3b8`">  
<rect x="230" y="75" width="30" height="20" />  
<rect x="230" y="135" width="90" height="20" />  
</g>  
<g stroke="`#64748b`" stroke-width="2" stroke-dasharray="5 4">  
<line x1="315" y1="85" x2="470" y2="85" />  
<line x1="375" y1="145" x2="470" y2="145" />  
</g>  
<g font-size="11" fill="`#111827`">  
<text x="236" y="59">800 ms</text>  
<text x="266" y="89">300 ms</text>  
<text x="476" y="119">2400 ms</text>  
<text x="326" y="149">900 ms</text>  
<text x="596" y="179">1200 ms</text>  
<text x="646" y="209">500 ms</text>  
</g>  
<line x1="150" y1="228" x2="640" y2="228" stroke="`#111827`" />  
<g font-size="11" fill="`#111827`" text-anchor="middle">  
<text x="150" y="243">0</text>  
<text x="250" y="243">1000</text>  
<text x="350" y="243">2000</text>  
<text x="450" y="243">3000</text>  
<text x="550" y="243">4000</text>  
<text x="640" y="243">4900</text>  
</g>  
<rect x="150" y="257" width="14" height="12" fill="`#c2410c`" />  
<text x="170" y="267" font-size="11" fill="`#111827`">critical path</text>  
<rect x="270" y="257" width="14" height="12" fill="`#94a3b8`" />  
<text x="290" y="267" font-size="11" fill="`#111827`">off the path</text>  
<line x1="390" y1="263" x2="420" y2="263" stroke="`#64748b`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="426" y="267" font-size="11" fill="`#111827`">spare time</text>  
</svg>

The **critical path** is the chain of dependent steps that determines when the run ends. To find it, walk backwards:

1. Start at the step that finished last: `issue_refund`.
2. Ask what it had to wait for: `decide`.
3. `decide` waited for three lookups. Keep the one that **finished last**: `get_payment`.
4. `get_payment` waited for `classify`, which waited for nothing. Stop.

Read in forward order, the path is `classify → get_payment → decide → issue_refund`.

**Why:** a merge cannot start until its slowest input arrives. The other inputs are already waiting, so their speed does not affect the end time.

In code, each span also needs a `waits_for` list. Your workflow code knows these dependencies, so have it record them.

```python
def critical_path(spans):                   # dictionary: name -> span
    def end_of(name):
        return spans[name]["end_ms"]

    current = max(spans, key=end_of)        # finished last
    path = [current]
    while spans[current]["waits_for"]:
        current = max(spans[current]["waits_for"], key=end_of)
        path.append(current)
    return path[::-1]                       # reverse into forward order
```

#### Step 5: Check the sum, then test the fix on paper

$$
800 + 2400 + 1200 + 500 = 4900 \text{ ms}
$$

This equals the run's duration, so nothing is unaccounted for. Adding **all** spans gives 6,100 ms, which overstates the wait because parallel time is counted more than once.

For this shape of workflow, sequential steps **add**, and a parallel block costs its **maximum**:

$$
T = 800 + \max(300, 2400, 900) + 1200 + 500
$$

| Proposed change | New run time | Saved |
| --- | --- | --- |
| `get_order`: 300 → 50 ms | 4,900 ms | 0 ms |
| `get_payment`: 2,400 → 400 ms | 3,400 ms | 1,500 ms |

The second change makes the call 2,000 ms faster but saves only 1,500 ms. Once payment drops below 900 ms, `get_policy` becomes the slowest branch and **the critical path moves**.

---

### Faded Example

A different agent tells customers about delayed orders. It looks up the order, gathers three facts in parallel, drafts a message with a model call, and sends it.

```mermaid
flowchart LR
    A["lookup_order<br/>0 to 200"] --> B["carrier_api<br/>200 to 1700"]
    A --> C["inventory_db<br/>200 to 600"]
    A --> D["customer_history<br/>200 to 1300"]
    B --> E["draft_message<br/>1750 to 2650"]
    C --> E
    D --> E
    E --> F["send_email<br/>2650 to 2950"]
```

Ten logged `carrier_api` durations, in ms: 1500, 310, 290, 340, 300, 5000, 320, 280, 330, 310.

> [!question] Fill the four blanks  
> Sorted: 280, 290, 300, 310, 310, 320, 330, 340, 1500, 5000. The average is 898 ms.
>
> 1. Median = ______
> 2. p95 position = ______, so p95 = ______
> 3. Critical path = ______. Does its total span time equal the 2,950 ms run? If not, where is the rest?
> 4. If `carrier_api` in this run took 600 ms instead of 1,500 ms, the run would save ______ ms. Assume the gap before drafting stays the same.

> [!check]- Answer & Why
>
> 1. **315 ms**, the average of the 5th and 6th values (310 and 320). An even count has two middle values.
> 2. $0.95 \times 10 = 9.5$, which rounds up to **10**, so p95 is **5,000 ms**. With so few calls, p95 is just the slowest one.
> 3. `lookup_order → carrier_api → draft_message → send_email`. The spans add to $200 + 1500 + 900 + 300 = 2900$. The other **50 ms** is the gap between 1,700 and 1,750, when the harness was working or waiting with no span recorded. Count it.
> 4. **400 ms**, not 900. `carrier_api` would end at 800, but `customer_history` still ends at 1,300 and becomes the slowest branch. Drafting starts at 1,350 and the run ends at 2,550.

---

### Boundary Conditions & Failure Modes

#### When the numbers mislead

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Fewer than 20 calls | p95 is simply the slowest call | Report the count; collect more |
| Errors and timeouts filtered out | The slowest calls vanish from the data | Keep them; show their status. A 6,000 ms timeout means "at least this slow" |
| Retries logged per attempt | Each attempt looks shorter than the caller's wait | Report attempt time **and** total time including backoff |
| Only timestamps, no `waits_for` | A step that merely ended earlier looks like a dependency | Take dependencies from the workflow |
| Start and end read from different machines' clocks | Durations can be wrong or even negative | Time each span on one machine with a clock that only moves forward (`time.monotonic()` in Python) |

#### Summaries do not combine simply

**Percentiles do not add.** The p95 of a run is generally not the sum of each step's p95. Measure run durations directly.

**Find the critical path run by run, not from medians.** Suppose branches A and B take 100 and 1,000 ms in one run, then 1,000 and 100 ms in the next. Each branch has a median of 550 ms, yet **both runs waited 1,000 ms**.

**Parallel branches make slow runs more common.** Say each of three branches independently exceeds its own p95 on 5% of calls. The chance that at least one does so is

$$
1 - 0.95^3 \approx 14\%
$$

Branches that share a provider may slow down together, which breaks the independence assumption.

#### Faster must still be safe

- Cutting off a slow **write** with a timeout leaves its outcome **unknown**. Reconcile by reading before writing again, and reuse the same idempotency key.
- A permission check or approval may sit on the critical path. Do not run it alongside the write it guards just to save time.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Summaries  
> A tool was called 40 times. Thirty-six calls took 200 ms and four took 3,000 ms. Find the average, median, and p95. Which would you report to describe user-facing slowness for this tool, and why?

> [!check]- Answer & Why
>
> - Average: $(36 \times 200 + 4 \times 3000) / 40 = 480$ ms.
> - Median: positions 20 and 21 are both 200, so **200 ms**.
> - p95: position $0.95 \times 40 = 38$. Positions 37–40 are 3,000, so **3,000 ms**.
>
> Report the **median and p95 together**, with the count. The median shows the typical call and p95 shows the slow case. The average of 480 ms matches no call.

> [!question] Problem 2: A run with a retry  
> An invoice agent produces these spans (ms):
>
| Span | Start | End | Status | Waits for |
| --- | --- | --- | --- | --- |
| fetch_invoice | 0 | 400 | ok | nothing |
| fraud_api, attempt 1 | 400 | 2400 | timeout | fetch_invoice |
| fraud_api, attempt 2 | 2900 | 3400 | ok | attempt 1 |
| ledger_db | 400 | 3100 | ok | fetch_invoice |
| decide | 3400 | 4400 | ok | attempt 2, ledger_db |
>
> (a) Give the critical path and account for all 4,400 ms. (b) What is saved if `ledger_db` becomes instant? (c) What is saved if attempt 1 had succeeded in 500 ms, with no retry?

> [!check]- Answer & Why  
> (a) `fetch_invoice → attempt 1 → backoff wait → attempt 2 → decide`: $400 + 2000 + 500 + 500 + 1000 = 4400$. The 500 ms backoff has no span, but the run still waited through it.
>
> (b) **Nothing.** `decide` was waiting for attempt 2, which ended after `ledger_db`.
>
> (c) **300 ms**, not 2,500. The fraud check would end at 900, so `ledger_db` (ending at 3,100) becomes critical. `decide` runs from 3,100 to 4,100.

> [!question] Problem 3: Transfer  
> An orchestrator splits a contract into 8 sections and gives each to a worker in parallel. A merge waits for all of them. Each worker independently takes longer than 4 s on 5% of calls. A teammate says, "Slow runs are rare, since slow calls are only 1 in 20." Are they right? What should the merge do if you add a per-call timeout?

> [!check]- Answer & Why  
> **No.** The merge waits for the slowest worker, so one slow section delays the run:
>
> $$
> 1 - 0.95^8 \approx 34\%
> $$
>
> About **1 run in 3** has at least one worker over 4 s.
>
> A timeout limits the wait but creates a missing result. The merge must detect it, then retry within the retry budget and deadline, or end as needs-human. It must **not** present 7 sections as a complete review.

---

### Retention Anchors

**Decision triggers**

- "The average latency is X": ask for the count, median, and p95.
- "Let's speed up this tool": first check that it is on the critical path.
- After any speed-up: recompute the path, because it may have moved.

**Invariants**

- Duration = end − start.
- For a single run, critical-path spans plus the gaps between them equal the run's duration.
- A parallel block that waits for every branch lasts as long as its slowest branch.

**Common error traps**

- Treating the average as a typical experience.
- Adding parallel spans together.
- Dropping timeouts from the statistics.
- Expecting the full local saving to show up in the run total.
