## Per-Workflow Cost Attribution

### Advance Organizer

**Goal.** Turn a gateway's usage log into two numbers for each kind of job: total cost, and cost per successful outcome.

**Prerequisites**

- **Model routing (ch06.it06):** rules send each request to a model tier, and a failed quality check can *escalate* it to a stronger tier.
- **Fallback cascades (ch06.it07):** when a backend fails, the gateway tries the next one in an ordered list or returns a degraded response.
- **Cost per token (ch08.it01):** GPU price divided by real throughput gives a self-hosted model a price per million tokens.

**When this applies.** Use it when one user request can cause more than one model call, or when several products or customers share one model bill.

**Terms used throughout**

| Term | Meaning |
| --- | --- |
| **Call** | One request the gateway sends to one backend |
| **Task** | One thing the user wanted done, which may take several calls |
| **Workflow tag** | A label on each call naming the kind of job, such as `support_reply` |
| **Tenant tag** | A label naming the customer or department the job belongs to |
| **Usage record** | The log entry for one call, with its token counts |
| **Outcome record** | A later log entry saying whether the task succeeded |

> [!question] Entry Prediction  
> A support workflow handles 4 tasks. The typical first call, to a small model, costs $0.0012. The gateway sends 8 calls in total: one stalls mid-answer, one is rejected with `429`, and three go to a large model costing about 30 times more. Three tasks succeed.
>
> Is the cost per successful task closest to $0.0012, $0.0024, or $0.04?

> [!check]- Answer & Why  
> **About $0.042**, or 35 times the single-call figure. Doubling the call count suggests $0.0024, but the extra calls are not copies of the first one: the large-model calls dominate. The failed task's calls are still on the bill, and only 3 tasks are available to divide by. The worked example shows each line.

### Conceptual Why + Worked Example

#### Why the unit of accounting is the task

A provider or GPU charges for **work performed**, whether or not that work helped. A stalled answer used prompt processing and some generation. An answer that failed your check was generated in full. A retry or fallback processes the prompt again.

The person using the product sees none of this. They asked for one thing and either got it or did not. So cost is collected from **calls** and divided by successful **tasks**.

This requires three identifiers on every call:

- `task_id` ties retries, fallbacks, and escalations to one task.
- `call_id` is unique to each call, so a log line delivered twice is counted once.
- `workflow` and `tenant` say which report row pays.

Assign `task_id`, `workflow`, and `tenant` once, when the task enters the system, and copy them onto every later call. Take `tenant` from the authenticated API key, not from text the user can edit.

```mermaid
flowchart TD
    A["Task enters gateway<br/>task_id, workflow, tenant assigned once"] --> C1["Call 1: small model<br/>reason: first"]
    C1 -->|"stream stalls"| C2["Call 2: small model<br/>reason: retry"]
    C2 -->|"429"| C3["Call 3: large model<br/>reason: fallback"]
    C3 --> K{"Application check passes?"}
    C1 -.->|"usage record"| L[("Gateway log")]
    C2 -.->|"usage record"| L
    C3 -.->|"usage record"| L
    K -->|"outcome record"| L
    L --> R["Sum calls by task_id<br/>then group by workflow or tenant"]
    R --> M["Cost of finished tasks ÷ successful tasks"]
```

#### Step 1: Read the raw trace

The log is a **JSONL** file: a text file with one JSON record per line. Here `input_tokens` counts only prompt tokens processed fresh, and `cached_tokens` counts prompt tokens served from the prefix cache. They do not overlap.

```json
{"type":"call","task_id":"T1","call_id":"c1","workflow":"support_reply","tenant":"acme","model":"small","reason":"first","status":"200","input_tokens":2000,"cached_tokens":8000,"output_tokens":500}
{"type":"outcome","task_id":"T1","success":true}
{"type":"call","task_id":"T2","call_id":"c2","workflow":"support_reply","tenant":"acme","model":"small","reason":"first","status":"200","input_tokens":2000,"cached_tokens":8000,"output_tokens":500}
{"type":"call","task_id":"T2","call_id":"c3","workflow":"support_reply","tenant":"acme","model":"large","reason":"escalation","status":"200","input_tokens":10000,"cached_tokens":0,"output_tokens":600}
{"type":"outcome","task_id":"T2","success":true}
{"type":"call","task_id":"T3","call_id":"c4","workflow":"support_reply","tenant":"globex","model":"small","reason":"first","status":"idle_timeout","input_tokens":2000,"cached_tokens":8000,"output_tokens":300}
{"type":"call","task_id":"T3","call_id":"c5","workflow":"support_reply","tenant":"globex","model":"small","reason":"retry","status":"429","input_tokens":0,"cached_tokens":0,"output_tokens":0}
{"type":"call","task_id":"T3","call_id":"c6","workflow":"support_reply","tenant":"globex","model":"large","reason":"fallback","status":"200","input_tokens":10000,"cached_tokens":0,"output_tokens":500}
{"type":"outcome","task_id":"T3","success":true}
{"type":"call","task_id":"T4","call_id":"c7","workflow":"support_reply","tenant":"globex","model":"small","reason":"first","status":"200","input_tokens":2000,"cached_tokens":8000,"output_tokens":500}
{"type":"call","task_id":"T4","call_id":"c8","workflow":"support_reply","tenant":"globex","model":"large","reason":"escalation","status":"200","input_tokens":10000,"cached_tokens":0,"output_tokens":1000}
{"type":"outcome","task_id":"T4","success":false}
```

#### Step 2: Price each call from its usage

Illustrative prices, in dollars per million tokens:

| Model | Fresh input | Cached input | Output |
| --- | --- | --- | --- |
| `small` | 0.20 | 0.05 | 0.80 |
| `large` | 3.00 | 0.30 | 15.00 |

**Usage-based cost per call** multiplies what the call actually consumed by the matching rate:

$$
\text{call cost} = \frac{n_{\text{input}}\,p_{\text{input}} + n_{\text{cached}}\,p_{\text{cached}} + n_{\text{output}}\,p_{\text{output}}}{1{,}000{,}000}
$$

Shortcut: tokens × (dollars per million tokens) gives **millionths of a dollar** (µ$). For `c1`: $2000(0.20) + 8000(0.05) + 500(0.80) = 1200$ µ$, which is $0.0012.

| Call | Task | Reason | What happened | Cost (µ$) |
| --- | --- | --- | --- | --- |
| c1 | T1 | first | passed | 1,200 |
| c2 | T2 | first | `200`, failed check | 1,200 |
| c3 | T2 | escalation | passed | 39,000 |
| c4 | T3 | first | stalled after 300 output tokens | 1,040 |
| c5 | T3 | retry | `429`, nothing processed | 0 |
| c6 | T3 | fallback | passed | 37,500 |
| c7 | T4 | first | `200`, failed check | 1,200 |
| c8 | T4 | escalation | failed check | 45,000 |
| **Total** |  |  |  | **126,140** |

The large-model calls show `cached_tokens: 0` because the small model's KV cache cannot serve a different model. In this trace, escalation and fallback pay the large model's full input price.

#### Step 3: Divide by successful tasks

$$
\text{cost per successful task} = \frac{\text{cost of all calls for all finished tasks}}{\text{number of successful tasks}}
$$

$$
\frac{126{,}140\ \mu\$}{3} \approx 42{,}047\ \mu\$ \approx \$0.0420
$$

| Accounting method | Result | What it omits |
| --- | --- | --- |
| Price of one typical first call | $0.0012 | Almost everything |
| Only the call that succeeded, per success | $0.0259 | 48,440 µ$, or 38% of the bill |
| Every call, per success | **$0.0420** | Nothing in the log |

The belief that **only successful first attempts cost money** fails here: all first attempts together are 4,640 µ$, under 4% of the total.

#### Step 4: Write the roll-up

This reuses the shape of your trace parser (ch01.it03): read lines, group by ID, and handle records that never completed.

```python
import json

PRICES = {  # dollars per 1,000,000 tokens
    "small": {"input": 0.20, "cached": 0.05, "output": 0.80},
    "large": {"input": 3.00, "cached": 0.30, "output": 15.00},
}

def call_cost(call):
    # An unknown model raises an error here. That is safer than pricing it at zero.
    rate = PRICES[call["model"]]
    micro = (call["input_tokens"] * rate["input"]
             + call["cached_tokens"] * rate["cached"]
             + call["output_tokens"] * rate["output"])
    return micro / 1_000_000          # dollars

def get_task(tasks, task_id):
    if task_id not in tasks:
        tasks[task_id] = {"cost": 0.0, "success": None,
                          "workflow": "UNTAGGED", "tenant": "UNTAGGED"}
    return tasks[task_id]

def roll_up(path, group_by="workflow"):
    tasks = {}
    seen = {}                         # call_id values already counted
    with open(path) as log:
        for line in log:
            rec = json.loads(line)
            task = get_task(tasks, rec["task_id"])
            if rec["type"] == "outcome":
                task["success"] = rec["success"]
            elif rec["call_id"] not in seen:
                seen[rec["call_id"]] = True
                # .get(key, fallback) keeps the earlier tag if this record lacks one
                task["workflow"] = rec.get("workflow", task["workflow"])
                task["tenant"] = rec.get("tenant", task["tenant"])
                task["cost"] += call_cost(rec)      # every status, every reason

    report = {}
    for task in tasks.values():
        name = task[group_by]
        if name not in report:
            report[name] = {"cost": 0.0, "unresolved_cost": 0.0,
                            "tasks": 0, "successes": 0}
        row = report[name]
        if task["success"] is None:   # no outcome yet
            row["unresolved_cost"] += task["cost"]
        else:
            row["cost"] += task["cost"]             # failed tasks included
            row["tasks"] += 1
            if task["success"]:
                row["successes"] += 1

    for row in report.values():
        row["per_success"] = row["cost"] / row["successes"] if row["successes"] else None
    return report
```

**Why each choice**

- Cost is added **without checking `status`**. Token counts already say what was processed, so a rejected call adds zero by itself.
- Outcome is stored **per task**, separately from HTTP status. A `200` means a response arrived, not that it was right.
- Tasks without an outcome are held **apart**. Adding their cost with no matching success or failure would distort the ratio.

Results from this trace (rounded):

| `group_by` | Row | Cost | Successes | Cost per success |
| --- | --- | --- | --- | --- |
| `workflow` | support_reply | $0.12614 | 3 of 4 | $0.04205 |
| `tenant` | acme | $0.04140 | 2 of 2 | $0.02070 |
| `tenant` | globex | $0.08474 | 1 of 2 | $0.08474 |

The tenant rows add to the workflow total. Grouping changes who the cost is assigned to, never how much there is.

### Faded Example

An `invoice_extract` workflow uses the same prices. Every prompt is uncached.

| Call | Task | Model and reason | Input | Output | Result | Cost (µ$) |
| --- | --- | --- | --- | --- | --- | --- |
| d1 | U1 | small, first | 4000 | 250 | passed | 1,000 |
| d2 | U2 | small, first | 4000 | 250 | failed check | 1,000 |
| d3 | U2 | large, escalation | 4000 | 300 | passed | ___ |
| d4 | U3 | small, first | 0 | 0 | `503` | ___ |
| d5 | U3 | small, retry | 4000 | 250 | passed | ___ |
| d6 | U4 | small, first | 4000 | 250 | failed check | ___ |
| d7 | U4 | large, escalation | 4000 | 300 | failed check | ___ |

Fill blanks A, B, and C:

```python
if rec["type"] == "outcome":
    task["success"] = rec["success"]
elif ______:                          # A
    seen[rec["call_id"]] = True
    ______                            # B
# ... later, for each report row:
row["per_success"] = ______ if row["successes"] else None   # C
```

> [!question] Complete the ledger and code  
> Fill in the five costs and three blanks. Then give the cost per successful task, and compare it with counting only the calls that passed.

> [!check]- Answer & Why  
> **Costs (µ$):** d3 = 16,500; d4 = 0; d5 = 1,000; d6 = 1,000; d7 = 16,500.
>
> **A:** `rec["call_id"] not in seen`. It removes repeated log lines while keeping retries, which have their own `call_id`.
>
> **B:** `task["cost"] += call_cost(rec)`. There is no condition on status or check result, because processed tokens are billed work.
>
> **C:** `row["cost"] / row["successes"]`. Dividing by `tasks` would give cost per attempted task and hide the effect of failures.
>
> **Total:** 37,000 µ$. Three tasks succeed, so each success costs about 12,333 µ$ (**$0.0123**). Counting only passing calls (d1, d3, d5) gives 18,500 ÷ 3 ≈ $0.0062, exactly half the real figure.

### Boundary Conditions & Failure Modes

#### The log is incomplete or misread

| Failure | Effect | Handling |
| --- | --- | --- |
| Retries reuse one `call_id` | De-duplication deletes real retries | Create a new `call_id` for every attempt; share only `task_id` |
| Cancelled or stalled stream reports no usage | Work is priced at zero | Count tokens at the gateway, mark the record as estimated, and compare with the invoice |
| API's prompt total already includes cached tokens | Cached tokens are charged twice | Set fresh input = prompt total − cached before logging |
| Provider charges a cache write premium | Writes are underpriced | Log `cache_write_tokens` separately, with its own rate |
| Prices change | History is silently repriced | Keep dated price tables and use the rate in force at the time of the call |
| Missing tags | Some spend has no owner | Keep the `UNTAGGED` row visible and fix its source |

Whether failed or cancelled calls are billed differs by provider. Do not assume `timeout` or `503` means free; check usage data and billing terms.

#### The ratio is misleading

- **Weak success check.** If empty or wrong answers count as success, cost per success looks better than it is. Degraded-mode responses count only if they pass the same check.
- **Abandoned tasks.** A task the user cancels needs `success: false` once it is closed. Otherwise its cost stays in `unresolved_cost` indefinitely.
- **Zero successes.** The ratio is undefined. Report the total cost and the zero.
- **Time windows.** A task can cross midnight. Gather all its calls before assigning it to the day its outcome was recorded; running the code on one day's file alone splits it.
- **Hidden calls.** If your quality check is itself a model call, log it with the same `task_id` and `reason: "check"`.
- **Uneven tasks.** An average can hide a few very expensive tasks. Also report P95 cost per task.

#### Self-hosted models

A per-token price for your own GPUs is a way of **sharing out** a fixed bill, not an extra charge per call. If the fleet costs $10,000 a month and attributed calls total $6,500, show the remaining $3,500 as unallocated (idle or spare capacity). Workflow totals alone will not match the fleet bill.

A retry limit from ch06.it04 reduces how many extra calls can happen. It does not make the permitted retries free.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Roll up an unseen log  
> Use the prices above. All lines have `type: "call"` unless marked as outcomes.
>
| call_id | task | workflow | model, reason | status | input | cached | output |
| --- | --- | --- | --- | --- | --- | --- | --- |
| e1 | F1 | faq | small, first | 200 | 1000 | 4000 | 250 |
| e2 | F2 | faq | small, first | idle_timeout | 1000 | 4000 | 100 |
| e3 | F2 | faq | small, retry | 200 | 1000 | 4000 | 250 |
| e4 | F3 | faq | small, first | 200 | 1000 | 4000 | 250 |
| e5 | F3 | faq | large, escalation | 200 | 5000 | 0 | 200 |
| e6 | E1 | extract | small, first | 200 | 5000 | 0 | 500 |
| e6 | E1 | extract | small, first | 200 | 5000 | 0 | 500 |
| e7 | E2 | extract | small, first | 429 | 0 | 0 | 0 |
| e8 | E2 | extract | large, fallback | 200 | 5000 | 0 | 400 |
>
> Outcomes: F1 true, F2 true, F3 false, E1 true. E2 has none.
>
> 1. For each workflow, give resolved cost, unresolved cost, and cost per successful task.
> 2. Write `cost_by_reason(path)`, returning total dollars for each `reason`.

> [!check]- Answer & Why  
> **Per task (µ$):** F1 = 600; F2 = 480 + 600 = 1,080; F3 = 600 + 18,000 = 18,600; E1 = 1,400; E2 = 0 + 21,000 = 21,000.
>
| Workflow | Resolved | Unresolved | Per success |
| --- | --- | --- | --- |
| faq | $0.02028 | $0 | $0.01014 |
| extract | $0.00140 | $0.02100 | $0.00140 |
>
> The second `e6` line is the same call delivered twice, so it counts once. F3 failed but its cost stays in `faq`. E2 is still unresolved, so its $0.021 is shown separately. Reporting `extract` at $0.0014 without that figure would hide most of its spend.
>
> 
>
```python
def cost_by_reason(path):
    totals = {}
    seen = {}
    with open(path) as log:
        for line in log:
            rec = json.loads(line)
            if rec["type"] == "call" and rec["call_id"] not in seen:
                seen[rec["call_id"]] = True
                reason = rec["reason"]
                totals[reason] = totals.get(reason, 0.0) + call_cost(rec)
    return totals
```
>
> **Expected totals:** first $0.00308, retry $0.00060, escalation $0.01800, fallback $0.02100. They sum to $0.04268, matching resolved plus unresolved cost.

> [!question] Transfer: The dashboard says costs fell  
> A team changes its routing. Both periods have 1,000 finished tasks.
>
|  | Calls | Total cost | Successful tasks |
| --- | --- | --- | --- |
| Before | 1,000 | $20 | 900 |
| After | 1,900 | $24 | 900 |
>
> The dashboard reports that average cost per call fell. Is the change an improvement? What would you inspect next?

> [!check]- Answer & Why  
> **Not on cost.** Cost per call fell from $0.0200 to about $0.0126 (37% lower), but cost per successful task rose from about $0.0222 to $0.0267 (**20% higher**). The same number of successes now costs $4 more. Adding many cheap calls lowers the average per call even when the bill rises.
>
> **Inspect:** cost by `reason` and `model`, to see whether escalations, retries, or fallbacks added the spend; then compare per-task slices on identical inputs, since an equal success count can hide different tasks passing and failing. Latency matters too, because a task that needs more than one call in sequence can take longer. Unless another required gain justifies the extra cost, apply the rollback condition.

### Retention Anchors

**Decision triggers**

- A request can retry, fall back, or escalate → attribute by `task_id`.
- Someone quotes cost per call → ask for cost per successful task.
- Cost per success rises → split by `reason`, `model`, and success rate.

**Invariants**

- Every attempt has its own `call_id` and shares its task's `task_id`.
- Failed calls and failed tasks remain in the numerator.
- Only successful tasks enter the denominator.
- Resolved plus unresolved cost, across all rows, equals the cost of all unique calls.

**Error traps**

- Filtering to `status == "200"` before summing.
- Treating `200` as task success.
- De-duplicating on `task_id` instead of `call_id`.
- Pricing missing usage or an unknown model as zero.
- Expecting attributed self-hosted costs to equal the GPU bill.
