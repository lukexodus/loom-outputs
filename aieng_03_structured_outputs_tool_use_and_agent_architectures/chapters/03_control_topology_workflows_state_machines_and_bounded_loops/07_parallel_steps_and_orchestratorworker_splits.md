## Parallel Steps and Orchestrator–Worker Splits

### Advance Organizer

**Where you are.** You are choosing the *control topology* of an agent system, meaning the shape of the order in which steps run. In the last unit you ran a ReAct loop and a fixed workflow side by side and compared success, cost and latency. **Latency** is the time from the start of a run to its end.

**What you already have.** From Chapter 0 you know that an API request or database query can *read* something, or can *write* and leave a side effect. That difference now decides which steps may overlap in time.

**The problem.** An agent that does one thing at a time spends much of its time waiting. Running steps together can cut that wait, but it can also corrupt data while every step reports success.

Two words used throughout:

- **Serial:** steps run one after another.
- **Parallel:** steps overlap in time. Each separate line of work is a **branch**.

> [!question] Entry Prediction  
> A customer's store credit is 100. An agent starts two branches in parallel:
>
> - Branch A reads the credit, adds a 25 refund, and writes the new number.
> - Branch B reads the credit, adds a 10 apology bonus, and writes the new number.
>
> Both writes return "ok". What final values are possible? If each branch takes 1 second, how long do serial and parallel runs take?

> [!check]- Answer & Why  
> The final value can be **135, 125 or 110**.
>
> - **135** happens if one branch finishes writing before the other reads.
> - **125** happens if both read 100 and A writes last.
> - **110** happens if both read 100 and B writes last.
>
> Serial takes about 2 seconds and parallel about 1 second. The speed gain is real, but the result now depends on timing. A test can pass today and fail tomorrow with the same input.

### Concrete-to-Abstract Model

#### Start with the failing trace

```text
t=0.0  orchestrator  start both branches
t=0.1  refund        READ  credit          -> 100
t=0.1  bonus         READ  credit          -> 100
t=0.9  refund        WRITE credit = 125    -> ok
t=1.1  bonus         WRITE credit = 110    -> ok
final credit: 110        expected: 135
```

The **first divergence** is the second read. The bonus branch read a number that the refund branch was about to change. The visible symptom, a missing 25, appears later, and no error is raised.

This is a **write conflict between branches**: two overlapping branches touch the same thing, and at least one of them writes to it.

Two repairs work here:

1. **Run the two steps serially**, so the second read sees the first write.
2. **Let the database do the addition in one statement**, such as `UPDATE accounts SET credit = credit + 25 WHERE id = 17`. Your code then never holds an old number that it later writes back.

#### When are two steps independent?

**Independent subtasks** can run in parallel. To test a pair, ask three questions:

| Question | Example of a "yes" |
| --- | --- |
| Does one need the other's **result or success**? | The refund amount comes from the order row. |
| Does one **write** something the other reads or writes? | Both change customer 17's credit. |
| Would the world be **wrong or unsafe** if they took effect in the other order? | An email says "refunded" before the refund happens. |

Any "yes" means serial. All "no" means they may run together. If you cannot say what a step reads and writes, run it serially.

#### The latency rule

Call a group of steps started together a **wave**. A wave ends only when its slowest branch ends.

$$
T_{\text{serial}} = t_1 + t_2 + t_3 \qquad T_{\text{one wave}} = \max(t_1, t_2, t_3)
$$

Here $\max$ means "the largest of". With several waves, add up the slowest time in each wave.

For reads taking 0.2, 1.5 and 2.0 seconds, serial needs 3.7 seconds and one wave needs 2.0. Speeding up the 0.2-second read would not help the wave at all.

These figures ignore the small extra time needed to start branches and combine results.

#### Who starts the branches and who combines them?

In an **orchestrator–worker split**:

- The **orchestrator** is your code. It holds the state, chooses the subtasks, starts them and collects the results.
- A **worker** handles one subtask. It can be a plain function or a model call with its own message list.

With fixed parallel steps, you write the branches in advance. In an orchestrator–worker split, the number of subtasks can depend on the run, such as one worker per damaged item.

The **merge step** is where the branch results come together. It has its own checks, because results that each look fine can be wrong in combination.

A safe default design is that **workers read and propose, and only orchestrator code writes**, after the merge.

```mermaid
flowchart TD
    S(["Return request"]) --> F{{"Start wave of reads"}}
    F --> O["Order row"]
    F --> T["Carrier status"]
    F --> R["Model labels the reason"]
    O --> M["Merge checks in code"]
    T --> M
    R --> M
    M -->|"order not valid"| X(["Rejected"])
    M -->|"doubt or failed branch"| H(["Needs human"])
    M -->|"approved"| P["Refund write, alone"]
    P -->|"failed or unknown"| H
    P -->|"ok"| U["Update order row"]
    P -->|"ok"| E["Send email"]
    U --> J["Check both outcomes"]
    E --> J
    J -->|"all ok"| D(["Done"])
    J -->|"any failed"| H
```

**Invariant (the rule that must always hold):** branches that overlap must not depend on each other, and nothing irreversible happens until the merge has accepted the combined result.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a return request

**Step 1. List what each step touches.**

| Step | Reads | Writes | Seconds | Must come after |
| --- | --- | --- | --- | --- |
| Get order | order row | nothing | 0.2 | — |
| Get tracking | carrier API | nothing | 1.5 | — |
| Label reason (model) | customer message | nothing | 2.0 | — |
| Issue refund | merged result | payment service | 1.0 | merge |
| Mark order refunded | merged result | order row | 0.1 | refund success |
| Send email | merged result | mail service | 0.5 | refund success |

**Step 2. Form waves.** The three reads go together. The refund runs alone. The order update and email go together, because both use the merged result and neither needs the other.

This assumes the email makes no claim about the order row having been updated.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 285" width="100%" role="img" aria-label="Timeline comparing a 5.3 second serial run with a 3.5 second run in three waves" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Serial versus parallel timeline (svg_diagram)</title>  
<text x="10" y="16" font-weight="bold">Timeline (svg_diagram): solid = read, dashed = write</text>  
<text x="10" y="56">Serial 5.3 s</text>  
<g fill="currentColor" fill-opacity="0.15" stroke="currentColor">  
<rect x="90" y="40" width="20" height="24" />  
<rect x="110" y="40" width="150" height="24" />  
<rect x="260" y="40" width="200" height="24" />  
<rect x="460" y="40" width="100" height="24" stroke-dasharray="4 2" />  
<rect x="560" y="40" width="10" height="24" stroke-dasharray="4 2" />  
<rect x="570" y="40" width="50" height="24" stroke-dasharray="4 2" />  
<rect x="90" y="100" width="20" height="18" />  
<rect x="90" y="124" width="150" height="18" />  
<rect x="90" y="148" width="200" height="18" />  
<rect x="290" y="172" width="100" height="18" stroke-dasharray="4 2" />  
<rect x="390" y="196" width="10" height="18" stroke-dasharray="4 2" />  
<rect x="390" y="220" width="50" height="18" stroke-dasharray="4 2" />  
</g>  
<text x="185" y="56" text-anchor="middle">tracking</text>  
<text x="360" y="56" text-anchor="middle">reason</text>  
<text x="510" y="56" text-anchor="middle">refund</text>  
<text x="595" y="56" text-anchor="middle">email</text>  
<text x="100" y="78" text-anchor="middle">order</text>  
<text x="565" y="78" text-anchor="middle">status</text>  
<text x="10" y="113">Parallel 3.5 s</text>  
<text x="118" y="113">order 0.2</text>  
<text x="165" y="137" text-anchor="middle">tracking 1.5</text>  
<text x="190" y="161" text-anchor="middle">reason 2.0</text>  
<text x="340" y="185" text-anchor="middle">refund 1.0</text>  
<text x="408" y="209">status 0.1</text>  
<text x="448" y="233">email 0.5</text>  
<g stroke="currentColor" fill="none">  
<line x1="290" y1="90" x2="290" y2="250" stroke-dasharray="2 3" />  
<line x1="390" y1="90" x2="390" y2="250" stroke-dasharray="2 3" />  
<line x1="90" y1="250" x2="620" y2="250" />  
<path d="M90 250v5M190 250v5M290 250v5M390 250v5M490 250v5M590 250v5" />  
</g>  
<g text-anchor="middle">  
<text x="90" y="268">0 s</text>  
<text x="190" y="268">1</text>  
<text x="290" y="268">2</text>  
<text x="390" y="268">3</text>  
<text x="490" y="268">4</text>  
<text x="590" y="268">5</text>  
</g>  
</svg>

Serial takes $0.2+1.5+2.0+1.0+0.1+0.5 = 5.3$ seconds. Waves take $2.0+1.0+0.5 = 3.5$ seconds.

**Step 3. Start a wave in code.** A **thread** lets one part of a program wait on a request while another part carries on. Threads suit these branches because they mostly wait. In standard Python they do little to speed up heavy calculation.

`submit` starts a branch and returns a **future**, a claim ticket for a result that may not be ready. `.result()` waits for that result.

```python
import time
from concurrent.futures import ThreadPoolExecutor

def run_branch(name, fn, arg):
    start = time.perf_counter()
    try:
        result = {"ok": True, "value": fn(arg)}
    except Exception as error:
        result = {"ok": False, "error": repr(error)}
    seconds = time.perf_counter() - start
    status = "ok" if result["ok"] else "FAILED"
    print("TRACE", name, status, round(seconds, 2))
    return result

def fan_out(jobs):   # jobs: {name: (function, argument)}
    with ThreadPoolExecutor(max_workers=5) as pool:   # at most 5 at once
        tickets = {name: pool.submit(run_branch, name, fn, arg)
                   for name, (fn, arg) in jobs.items()}
        return {name: t.result() for name, t in tickets.items()}
```

Why it is built this way:

- Each branch returns a **typed result**, so one failure does not erase what the others found.
- Each branch writes its own trace line, so you can see which one failed and which was slowest.
- The wave waits for every branch. Each request therefore needs a timeout, or one stuck call stalls the run.
- Each branch that uses a database should open its own connection. Some libraries, including Python's `sqlite3` by default, reject a connection shared across threads.

**Step 4. Merge with checks.**

```python
def merge(order_id, customer_id, r):
    failed = [name for name, res in r.items() if not res["ok"]]
    if failed:
        return "needs_human", f"branches failed: {failed}"

    order = r["order"]["value"]
    tracking = r["tracking"]["value"]
    reason = r["reason"]["value"]      # already parsed and validated

    if order is None or order["customer_id"] != customer_id:
        return "rejected", "no such order for this customer"
    if tracking["order_id"] != order_id:
        return "needs_human", "tracking is for another order"

    allowed = [("never_arrived", "lost"), ("damaged", "delivered")]
    if (reason["category"], tracking["status"]) not in allowed:
        return "needs_human", "claim and carrier status do not allow auto-refund"

    amount = order["paid"] - order["refunded"]   # code computes money
    if amount <= 0:
        return "rejected", "nothing left to refund"
    return "approved", {"order_id": order_id, "amount": amount}
```

The merge asks whether **all** results arrived, whether they concern the **same** order, and whether they **agree** under the business rules. A missing result never counts as approval. The `allowed` list is a sample policy for this example.

**Step 5. Write in the safe order.**

```python
def handle(order_id, customer_id, message):
    results = fan_out({
        "order":    (get_order, order_id),
        "tracking": (get_tracking, order_id),
        "reason":   (classify_reason, message),
    })
    state, detail = merge(order_id, customer_id, results)
    if state != "approved":
        return state, detail

    refund = run_branch("refund", issue_refund, detail)
    if not refund["ok"]:
        return "needs_human", "check the payment record before any resend"

    after = fan_out({
        "status": (mark_refunded, detail),
        "email":  (send_email, detail),
    })
    if not all(res["ok"] for res in after.values()):
        return "needs_human", after
    return "done", detail
```

The functions such as `get_order` are your own wrappers. Each must raise an exception when its request fails, including on an error status code.

A wave can **partly succeed**: the email may go out while the order update fails. Do not rerun the whole workflow, because that can repeat a write that already happened. Record each branch's outcome and resolve only what is missing. A lost reply also means a "failed" write may have succeeded.

#### Faded practice 1: form the waves

> [!question] Schedule an order dispatch  
> Policy: make no writes until both checks pass. Charge only after stock is reserved. Create a label and send a receipt only after the charge succeeds.
>
| Step | Writes | Seconds |
| --- | --- | --- |
| Check stock | nothing | 0.4 |
| Check address | nothing | 1.2 |
| Reserve stock | stock row | 0.3 |
| Charge card | payment service | 1.5 |
| Create label | carrier | 0.8 |
| Send receipt | mail service | 0.5 |
>
> The receipt does not mention the label. Name the waves, then calculate both latencies.

> [!check]- Answer & Why
>
> 1. Check stock and check address together: 1.2 s.
> 2. Reserve stock: 0.3 s.
> 3. Charge card: 1.5 s.
> 4. Create label and send receipt together: 0.8 s.
>
> Waves take $1.2+0.3+1.5+0.8 = 3.8$ seconds. Serial takes $0.4+1.2+0.3+1.5+0.8+0.5 = 4.7$ seconds.
>
> Reserve and charge write to different places, yet they stay serial because policy requires an order. Different write targets alone do not prove independence.

#### Faded practice 2: merge worker proposals

An orchestrator starts one worker per damaged item. Each worker proposes a refund amount. Before starting, code limits the number of workers and reserves the token budget. Parallel calls spend at the same time, so a check made only after they return is too late.

> [!question] Fill the three missing checks
>
> 
>
```python
def propose_refunds(order, item_ids, tokens_left, tokens_per_worker):
    if not item_ids or len(item_ids) > 5:
        return "needs_human", "bad item count"
    if len(set(item_ids)) != len(item_ids):     # set() drops repeats
        return "rejected", "item listed twice"
    if len(item_ids) * tokens_per_worker > tokens_left:
        return "budget_exhausted", None
    results = fan_out({i: (quote_worker, i) for i in item_ids})

    total = 0
    for item_id, res in results.items():
        if not res["ok"]:
            return "needs_human", f"no quote for {item_id}"
        amount = res["value"]["amount"]
        # BLANK 1: does the item belong to this order?
        # BLANK 2: is the amount sensible for this item?
        total += amount
    # BLANK 3: is the combined amount allowed?
    return "approved", total
```
>
> `order` looks like `{"items": {"mug": 40, "lamp": 35}, "paid": 60, "refunded": 0}`. The customer had a discount.

> [!check]- Answer & Why
>
> 
>
```python
# BLANK 1
if item_id not in order["items"]:
    return "rejected", "item not in order"
# BLANK 2
if not 0 < amount <= order["items"][item_id]:
    return "needs_human", "amount out of range"
# BLANK 3 (after the loop)
if total > order["paid"] - order["refunded"]:
    return "needs_human", "total exceeds what was paid"
```
>
> Proposals of 40 and 35 each pass the item check, but their total of 75 exceeds the 60 paid. Only the merge can see that, because neither worker sees the other's proposal.
>
> The function only *proposes* a total. A separate write step acts on it.

#### Misconception repair: "Separate calls can always run at the same time safely"

Separate calls can still share things:

| What looks separate | What they share | What goes wrong |
| --- | --- | --- |
| Refund worker and bonus worker | one credit balance | an update is lost |
| Refund call and email call | a required order | the email makes a false claim |
| Twenty lookup workers | one provider's request limit | some requests are refused |
| Five model workers | one token budget | the run overspends |

Two related traps:

- **A model asking for several tool calls in one reply** does not make them independent. Some model APIs allow this. Your harness still applies the three questions and decides what overlaps.
- **Giving workers job titles** and calling them a team removes none of these conflicts. One state machine with a parallel wave, a merge and terminal states is easier to trace.

Parallel execution also does not improve reliability by itself. If three required reads each succeed 95% of the time, independently, all three succeed $0.95^3 \approx 85.7\%$ of the time, whether serial or parallel. The model calls and token use also stay the same unless you change them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Every branch in a parallel run returned "ok", and your test passed yesterday. Today the stored balance is wrong. Explain how both facts can be true, and what you would look for in the trace.

> [!check]- Answer & Why  
> "Ok" means each request was accepted. It does not mean the combined effect is what you intended.
>
> If two branches read a balance and then write calculated values, the result depends on which operations overlap. Yesterday one branch may have finished before the other read. Today both may have read the old value.
>
> In the trace, look for a second read of the same record **between** another branch's read and write. Record start and end times, the record touched, and the values read and written. The one-line trace in the worked example would need these extra fields.

> [!question] 2. Apply it to a new workflow  
> A system secures a compromised account.
>
| Step | Effect | Seconds |
| --- | --- | --- |
| Fetch login log | read | 2.0 |
| Read account row | read | 0.3 |
| Model summarizes support tickets | read | 3.0 |
| Set account status to locked | writes account row | 0.2 |
| Revoke active sessions | writes to login service | 1.0 |
| Append an investigation note | writes account row | 0.2 |
| Email user: "locked and signed out" | writes to mail service | 0.5 |
>
> All reads must be merged before any write. A locked account cannot log in. Design the waves, give the latency, and state what could make the note unsafe to run beside the lock.

> [!check]- Answer & Why
>
> 1. Run the three reads together: 3.0 s. Then merge and check.
> 2. Lock the account and append the note together: 0.2 s.
> 3. Revoke sessions: 1.0 s.
> 4. Send the email: 0.5 s.
>
> The total is **4.7 seconds**, compared with 7.2 serially.
>
> **Lock before revoking.** The two writes go to different places and pass no values to each other. But if you revoke first, an attacker could log in again before the lock takes effect. The third question catches this.
>
> **The note and lock share a row.** They may overlap here only if each database update changes just its own column. If either reads the whole row and saves the whole row back, it can erase the other's change. In that case, run them serially.
>
> **Stop on failure.** If the lock fails, do not continue to revocation or tell the user the account is locked. Send the run to needs-human. Also check that revocation succeeded before emailing.

### Retention Anchors

**Core primitives**

- **Parallel wave:** branches started together. It takes as long as its slowest branch.
- **Orchestrator:** code that holds state, starts workers and controls what happens next.
- **Worker:** handles one subtask and returns a typed result.
- **Merge step:** checks completeness, matching identity, agreement and combined limits.
- **Write conflict:** overlapping branches touch the same thing and at least one writes.

**Causal edges**

- Overlapping waits → lower latency.
- Read, then write a calculated value, in two branches → possible lost update.
- Results that are each valid → possibly invalid when combined.
- Rerunning a partly successful wave → possible repeated writes.

**Boundary conditions**

- Before overlapping steps, ask: does one need the other, do they conflict over a write, and does the world require an order?
- Parallel execution saves little when one branch takes most of the time.
- Serial order inside one run does not protect against *another* run or program. For example, two copies of the return workflow could both see an unrefunded order. One protection is to claim the row first with `UPDATE orders SET state = 'refunding' WHERE id = ? AND state = 'open'`, and continue only if exactly one row changed.
- Budgets and stopping rules still apply. Reserve the cost of a wave before starting it.
