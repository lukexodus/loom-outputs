## Stopping Runaway Agent Workflows

### Advance Organizer

**Where you are.** An SLO is a target made of a percentile, a threshold and a time window. Reserve-then-settle means setting money aside *before* a model call and correcting to the actual cost afterwards. This unit applies that budget to **agents**.

**New words.**

- An **agent** is a program that calls a model in a loop.
- A **tool** is a function your program runs when the model asks, such as reading a file or running tests.
- A **step** is one model call plus the tool it asks for.
- A **run** is all the steps for one task.

**The problem.** A chat request costs one call. An agent run costs as many calls as the loop makes, and nothing inside the model guarantees that the loop ends.

> [!question] Entry Prediction  
> The first call of a run sends 2,000 input tokens. Each step adds 1,500 tokens to the history, and every call resends the whole history. Roughly how many times more **input tokens** does a 40-step run use than a 10-step run: 4×, 8× or 14×?

> [!check]- Answer & Why  
> **About 14×** (1,250,000 against 87,500). The 40-step run makes 4× as many calls, *and* its average call is much bigger. The two effects multiply. Answering 4× assumes every step costs the same.

---

### Concrete-to-Abstract Model

#### A grounded case: one gateway log

A coding agent is asked to fix a failing test. Prices are illustrative: **$3 per million input tokens** and **$15 per million output tokens**. Every call has `max_tokens=500`.

| Step | Tool requested | Input tokens | Output tokens | Status | Call cost | Run total |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `read_file("auth.py")` | 2,000 | 300 | 200 | $0.0105 | $0.0105 |
| 2 | `run_tests("tests/auth")` | 3,500 | 300 | 200 | $0.0150 | $0.0255 |
| 3 | `read_file("auth.py")` | 5,000 | 300 | 200 | $0.0195 | $0.0450 |
| 4 | `run_tests("tests/auth")` | 6,500 | 300 | 200 | $0.0240 | $0.0690 |
| 5 | `read_file("auth.py")` | 8,000 | 300 | 200 | $0.0285 | $0.0975 |
| … | same two calls | … | … | 200 | … | … |
| 40 | `run_tests("tests/auth")` | 60,500 | 300 | 200 | $0.1860 | $3.93 |

Every call succeeds and stays under `max_tokens`. The run is still going nowhere.

#### Context growth across agent steps

Inside one call, the model produces one token at a time and appends each to the sequence. The agent loop repeats that pattern at a larger scale. The model keeps no memory between calls, so your program must append each tool request and result to the history and send **all of it again**.

Here each step adds 300 output tokens plus a 1,200-token tool result, so 1,500 tokens. This steady increase in what each call must carry is **context growth**.

<!-- tapestry-visual:start id=ch08.it06.v1 -->
![A robot circles a loop path with a backpack of scrolls that grows each lap, while coin stacks beside the path rise by larger and larger amounts.](Attachments/ch08_it06_v1.png)
*Each lap carries the whole history again, so the meter jumps further every time.*
<!-- tapestry-visual:end id=ch08.it06.v1 -->

In the picture, the **backpack** is the message history, a **lap** is one step, and the **meter** is your bill. The analogy breaks in one important place: a tired hiker eventually stops, but an agent feels no weight. It stops only if the model declares it is finished, something fails, or **your code** stops it.

#### Tabulate the climb

| Steps $n$ | Total input tokens | Total output tokens | Run cost |
| --- | --- | --- | --- |
| 1 | 2,000 | 300 | $0.0105 |
| 5 | 25,000 | 1,500 | $0.0975 |
| 10 | 87,500 | 3,000 | $0.31 |
| 20 | 325,000 | 6,000 | $1.07 |
| 40 | 1,250,000 | 12,000 | $3.93 |
| 80 | 4,900,000 | 24,000 | $15.06 |

#### The invariant

Let $B$ be the input of the first call and $G$ the tokens added per step. Call number $k$ sends $B + G(k-1)$ tokens. Add up calls $1$ to $n$:

$$
\text{total input} = nB + G \times \frac{n(n-1)}{2}
$$

The fraction is just $0 + 1 + 2 + \dots + (n-1)$, the number of "history chunks" resent. Check it at $n = 10$:

$$
10 \times 2{,}000 + 1{,}500 \times 45 = 87{,}500
$$

The $nB$ part grows in step with $n$. The second part grows roughly with $n \times n$, so for long runs, doubling the steps nearly **quadruples** input tokens.

**Does prefix caching fix this?** It helps a lot, but it sets no limit. Suppose resent tokens are cached and billed at $0.30 per million, ignoring any cache write premium. The 40-step run falls to about $0.72 and the 80-step run to about $2.16. Twice the steps still costs three times as much, and a loop can still run forever.

#### Guard 1: step and spend caps

A **step cap** is a maximum number of model calls per run. A **spend cap** is a maximum amount of money per run, checked with reserve-then-settle.

```python
def gate(steps_done, spent, input_tokens, max_tokens):
    if steps_done >= 20:                      # step cap
        return "trip: step cap"
    reserve = input_tokens * 3 / 1_000_000 + max_tokens * 15 / 1_000_000
    if spent + reserve > 1.50:                # spend cap in dollars
        return "trip: spend cap"
    return "allow"
```

The gate runs **before** each call. Count the input tokens with the tokenizer, assume the output uses all of `max_tokens`, and assume no cache discount. After the call, settle to the actual cost.

To choose the step cap, look at step counts from **successful** runs. If their nearest-rank p99 (99th percentile) is 14 steps, a cap of 20 leaves room for hard tasks. The size of that margin is your judgment call.

#### Guard 2: repeated-call loop detection

Caps limit the damage. **Loop detection** notices earlier that the agent is repeating itself. Make a **fingerprint** of each tool call, meaning a value that is identical whenever the call is identical, and count it in a dictionary that belongs to the run.

```python
import json

def fingerprint(tool_name, args, result):
    # sort_keys puts arguments in one standard order
    return (tool_name, json.dumps(args, sort_keys=True), result)

def is_loop(counts, fp, limit=3):
    counts[fp] = counts.get(fp, 0) + 1
    return counts[fp] >= limit
```

Three design choices matter:

- **Count across the whole run**, not only back-to-back calls. The log above alternates A, B, A, B, so no two neighbouring calls match.
- **Include the result.** Checking a job's status five times is healthy if the answer changes from 20% to 40% to 60%. Strip timestamps and request IDs from results, or identical outcomes will look different.
- **Keep the caps anyway.** An agent that rewords its search on every step never produces a matching fingerprint.

A limit of 3 is a starting point. Tune it against real successful runs.

#### Guard 3: trip actions

A guard **trips** when its limit is hit. The **trip action** is what happens next.

| Action | What your code does | Fits when | Watch out for |
| --- | --- | --- | --- |
| **Block** | Ends the run and returns partial work with a reason such as `run_budget_exceeded` | A loop, or a hard limit | Mark it non-retryable. A 429 says "wait and try again". |
| **Degrade** | Switches to a cheaper tier, trims history, or turns tools off and asks for a final summary | A soft limit, for example 70% of the spend cap | The wrap-up call still costs money and must fit under the hard cap. |
| **Ask a human** | Pauses, saves state, shows the trace and spend, and requests a specific extra amount | Valuable tasks that can wait | If nobody answers by a deadline, block. |

Tie the budget to the **task ID**, not to each attempt. Otherwise an automatic retry starts the loop again with a fresh budget.

#### The whole structure

```mermaid
flowchart TD
    A["Next agent step"] --> B{"Step cap reached?"}
    B -- "yes" --> T["Trip: block, degrade or ask a human"]
    B -- "no" --> C{"Spent plus reserve over spend cap?"}
    C -- "yes" --> T
    C -- "no" --> D["Call model with full history"]
    D --> E["Settle actual cost"]
    E --> F{"Tool requested?"}
    F -- "no" --> G["Final answer, run ends"]
    F -- "yes" --> H["Run tool"]
    H --> I{"Same call and result 3 times?"}
    I -- "yes" --> T
    I -- "no" --> J["Append request and result to history"]
    J --> A
```

The invariant: **no model call happens unless it has first passed the gate.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: which guard trips first?

Guards: loop limit 3, step cap 20, spend cap $1.50.

**1. The looping run from the log.** The third identical `read_file` result arrives at step 5. The loop detector trips with **$0.0975** spent.  
*Why it wins:* it reacts to the behaviour, long before the money adds up.

**2. A run that never repeats but never finishes.** With normal growth, 20 calls cost **$1.07**, so the step cap trips first.  
*Why:* the spend cap still has room.

**3. A run with one huge tool result.** At step 3, a tool returns a 40,000-token log instead of 1,200 tokens. Call 4 now sends 45,300 input tokens, and every later call carries that log again.

- After 12 calls, the run has spent $1.47.
- Call 13 would send 58,800 tokens. Its reserve is $58{,}800 \times 3/10^6 + 500 \times 15/10^6 = 0.1839$ dollars.
- $1.47 + 0.18 = 1.65 > 1.50$, so call 13 is **not sent**.

*Why it matters:* the step cap alone would have allowed 20 calls, costing about **$3.04**. Step caps count calls; spend caps see their size. You need both. Truncating oversized tool results also reduces the growth at its source.

**4. Pick the action.** For the loop, block: a cheaper model resending the same stuck history is not a fix. For the large log, degrade is reasonable: trim the log and continue within the remaining budget.

#### Faded practice

A nightly report agent has $B = 4{,}000$ and $G = 1{,}000$, writes 200 output tokens per call, and uses `max_tokens=400`. Prices are unchanged. The spend cap is $1.00. A reviewer is available each morning.

- **Done for you:** after 20 calls, spend is $0.87. Call 21 sends 24,000 tokens and reserves $0.078. The total of $0.948 fits, so it runs.
- **Done for you:** call 21 settles at $0.075, giving $0.945 spent.

> [!question] Your step  
> Should call 22 run? Show the reserve. Then choose a trip action.

> [!check]- Answer & Why  
> Call 22 sends $4{,}000 + 21 \times 1{,}000 = 25{,}000$ tokens. Reserve: $25{,}000 \times 3/10^6 + 400 \times 15/10^6 = 0.081$ dollars. Total: $0.945 + 0.081 = 1.026 > 1.00$, so **do not send it**.
>
> **Ask a human** fits, because a nightly job can wait until morning. Save the state, show the trace, request a specific extra amount, and block if nobody approves by the deadline. Checking only `spent < cap` would have let this call through and overshot the limit.

#### Misconception repair 1: "`max_tokens` bounds the cost of a run"

It bounds the **output of one call**. In the log, `max_tokens=500` limits each call's output cost to $0.0075. It says nothing about:

- how many calls the loop makes,
- how large the resent history becomes,
- how large a tool result is.

At step 40, output is $0.0045 of a $0.186 call. `max_tokens` is still useful, because it makes the worst-case reserve computable. It is an ingredient of a cap, not the cap itself.

#### Misconception repair 2: "A monthly bill alert prevents overspend"

An alert **sends a message**. It does not stop a request.

Suppose a stuck agent trims its history, so each call stays at 60,500 input tokens and costs $0.186. At one call every 10 seconds, that is **$66.96 per hour**. Trimming flattened the growth but did not end the loop.

It starts Friday at 8 pm, with $500 of a $2,000 monthly budget already spent. The 80% alert ($1,600) fires about 16 hours later, on Saturday. If nobody acts until Monday at 8 am, this single run has cost **$4,018**.

An account-wide hard limit, where a provider offers one, does block calls. However, it cannot tell the stuck run from healthy ones, so it can cut off everybody. Keep alerts for awareness and enforce limits **per run, before each call**.

#### Connect back: two kinds of circuit breaker

|  | Backend breaker | Cost breaker |
| --- | --- | --- |
| Protects against | A failing backend | A runaway run |
| Signal | Failure rate | Steps, spend, repetition |
| Do calls look healthy? | No | Often yes, all 200 |
| Recovery | Half-open probes after a wait | New approval or changed input |

A looping run does not heal with time, so **do not reopen a cost breaker just because a timer expired**.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Each call is capped at `max_tokens=1000`, so a run with twice as many steps costs at most twice as much." Explain what is wrong.

> [!check]- Answer & Why  
> Every call resends the history, so later calls carry more input than earlier ones. Doubling the steps doubles the number of calls *and* raises the average size of a call. For long runs, the input total approaches 4×. `max_tokens` limits only each call's output, so it does not control the growing part of the bill.

> [!question] 2. Apply it to a new workload  
> A research agent has a 6,000-token first call. Each step adds 3,000 tokens (500 output and 2,500 tool result). Prices are $2 per million input and $8 per million output, and `max_tokens=1000`. You set a step cap of 15, a spend cap of $1.00 and a loop limit of 3.
>
> (a) With normal growth and no repetition, which guard trips first, and at what spend?
>
> (b) A run makes these calls, and each repeat returns the same result: `search("refund policy")`, `fetch(7)`, `search("refund policy")`, `fetch(7)`, `search("refund policy")`. When does it trip, and what action do you take?

> [!check]- Answer & Why  
> **(a)** Call $k$ costs $0.016 + 0.006(k-1)$ dollars. Over $n$ calls the total is $0.016n + 0.003n(n-1)$. At $n = 15$ that is $0.24 + 0.63 = 0.87$ dollars.
>
> Call 15 passes the spend check: $0.77 already spent plus a $0.104 reserve is $0.874. The **step cap** then blocks call 16, with **$0.87** spent. The spend cap stays as protection against oversized results.
>
> **(b)** It trips on the **third identical search**, the fifth call. A detector that compares only neighbouring calls would miss this alternating pattern. **Block**, return the partial findings with a non-retryable reason, and keep the trace. Switching models or approving more money does not address why the same search keeps coming back.

---

### Retention Anchors

**Core primitives**

- **Context growth:** each call resends the history, which gets longer every step.
- **Step cap:** limits the number of calls in a run.
- **Spend cap:** limits money per run, checked before each call.
- **Loop detection:** counts repeated (tool, arguments, result) fingerprints.
- **Trip actions:** block, degrade, or ask a human.

**Causal edges**

- History resent → later calls cost more → total input climbs roughly with steps × steps.
- Prefix caching → cheaper resent tokens → lower curve, but no limit.
- Reserve before the call → the call that would break the cap is never sent.
- Alert after spending → a message only → spending continues.

**Boundary conditions**

- If history is trimmed to a fixed size, cost per step levels off, but a loop still has no end.
- Loop detection misses reworded repetition, so caps remain necessary.
- Identical polling calls with changing results are not a loop.
- A retry must inherit the task's spent budget.
