## ReAct Versus a Fixed Workflow: Run Both

### Advance Organizer

**Where you are:** Chapter 3, Control Topology. "Topology" means the shape of a system's control: which step can follow which.

**What you already have:**

- **Who picks the next step** (ch03.it01): in a code-defined workflow your code picks it, and in a model-driven loop the model does.
- **Chains, gates, and routers** (ch03.it02): a chain fixes the step order, a gate is a code check between steps, and a router picks from a closed set of branches, with a default.
- **Detecting no progress** (ch03.it05): action fingerprints and progress measures let code stop a loop that is going nowhere.

**The problem this unit solves:** you have an operational task and two plausible designs. You will build both, run them on the same tasks many times, and let the measurements decide.

> [!question] Entry Prediction  
> Both designs get the same model (right on 95% of its decisions), the same tools, and the same check before any write.
>
> 1. **Late-delivery refunds**, where the steps are always known. Which design succeeds more often, and which is cheaper?
> 2. **Missing parcels**, where each record's note says where to look next, in many combinations. Which succeeds more often?
> 3. If the loop handles one identical refund ticket 2,000 times, how many different action sequences will it take: 1, about 3, or more than 10?
>
> Write down your three answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **The workflow.** It asks the model for one decision, while the loop asks for four or five. Each decision is a chance to slip, and each loop call resends a longer history.
> 2. **The loop**, by a wide margin, but only because code can check its final answer. The workflow handles only the trails its author wrote.
> 3. **More than 10** (21 in the run below). Each sampled choice can differ, and one different choice changes everything after it.

---

### Concrete-to-Abstract Model

#### Start with two traces of one ticket

Ticket: *"Order 1042 arrived 5 days late. Refund the shipping fee of 6.00."* These are illustrative traces from a loop that has **no check before the write**.

```text
RUN 1
1 get_order(1042)          -> shipping_fee 6.00
2 get_shipment(1042)       -> days_late 5
3 issue_refund(1042, 6.00) -> request timed out   (the write DID happen)
4 issue_refund(1042, 6.00) -> ok                  (retried write)
5 finish "Refunded 6.00"   database: TWO refund rows

RUN 2 (same ticket, same prompt)
1 get_order(1042)          -> shipping_fee 6.00
2 get_refunds(1042)        -> none
3 get_shipment(1042)       -> days_late 5
4 issue_refund(1042, 6.00) -> ok
5 finish "Refunded 6.00"   database: ONE refund row
```

Both runs report the same success message, but only one left the database correct. Run 2 checked for an existing refund because the model happened to choose that step.

The first repair belongs in code, whichever design you pick: **before writing a refund, read the database and refuse if the row already exists or the policy is not met.**

#### Name the loop

The design producing those traces is a **reason–act–observe loop**, usually called **ReAct** (from "Reasoning and Acting", Yao et al., 2022). Each turn has three parts:

1. **Reason:** the model writes a short note about what to do next.
2. **Act:** the model writes a tool call.
3. **Observe:** your harness runs the call and appends the result to the message list.

The loop repeats until the model says `finish` or your code stops it. The written reason is more model-written text. It may help the next choice, but it does not prove the choice is right.

#### The two shapes side by side

```mermaid
flowchart TB
  subgraph W["Workflow: code picks the next step"]
    w1["Model: extract order id"] --> wg{"Code gate: does the id exist?"}
    wg -- yes --> w2["Code: read order, shipment, refunds"]
    wg -- no --> wh(["needs human"])
    w2 --> w3{"Code gate: 3+ days late and no refund?"}
    w3 -- yes --> w4["Code: write refund"] --> ws(["done"])
    w3 -- no --> ws
  end
  subgraph L["ReAct loop: model picks the next step"]
    r["Reason: model writes why"] --> a["Act: model writes a tool call"]
    a --> g{"Harness: parse, validate, budget, repeat check, write gate"}
    g -- allowed --> obs["Observe: append result"]
    obs --> r
    g -- finish --> s(["done: scorer judges it"])
    g -- repeat or budget spent --> h(["needs human or budget exhausted"])
  end
```

#### Two things you can only see by running many times

**Path variance across runs** is how much the sequence of actions differs when the input stays the same. A *path* is the ordered list of actions in one run. You measure variance by repeating a task and counting distinct paths. It comes from sampling: the model draws tokens from next-token shares. A lower temperature narrows the spread, but many hosted services do not guarantee identical outputs even at zero.

**Side-by-side scoring on success, cost, and latency** means running both designs on the same tasks and comparing:

| Measure | How to compute it |
| --- | --- |
| Success | Share of runs that leave the database in the correct state. The model's claim does not count. |
| Failure kind | **Stopped** (a human gets it) or **silently wrong** (reported done, but it isn't) |
| Cost | Tokens per run, and **all tokens spent ÷ successful runs** |
| Latency (time taken) | **p50** (half of runs finish within it) and **p95** (95 of 100 do) |

**The invariant:** hold the model, tools, write gates, tasks, and scorer fixed. Change only who picks the next step.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example, step 1: build both and run both

This script needs only standard Python. Its `model` function is a **stand-in**: it is told the right move and picks a wrong one 5% of the time. It does not read, reason, or call any real service. It shows how control shape affects results *under those assumptions*.

Save it as `run_both.py` and run `python3 run_both.py`.

```python
import random

P_RIGHT = 0.95      # ASSUMED chance one model decision is right (same for both designs)
MAX_STEPS = 8       # step budget for the loop

# Set A: late-delivery refunds -> (days_late, refund rows already there)
SET_A = [(5, 0), (1, 0), (4, 1), (3, 0)]
# Set B: missing parcels -> the trail of records you must follow to find the scan
SET_B = [["order", "reshipment"],
         ["order", "depot_return"],
         ["order", "split_box", "neighbour"],
         ["order", "relabel", "reshipment", "locker"]]
KINDS = ["reshipment", "depot_return", "split_box", "neighbour", "relabel", "locker"]

def model(rng, right, wrong):
    """Stand-in for a real model: right answer with chance P_RIGHT."""
    return right if rng.random() < P_RIGHT else rng.choice(wrong)

def call_cost(run, tokens_in, tokens_out, rng):
    run["tokens"] += tokens_in + tokens_out
    run["seconds"] += 0.4 + tokens_in / 2000 + rng.random()

def tool(run, name):
    run["path"].append(name)
    run["seconds"] += 0.3

def refund_gate(db):            # business rule, enforced in code for BOTH designs
    if db["days_late"] >= 3 and db["refunds"] == 0:
        db["refunds"] += 1

# ---------------- Fixed workflow ----------------
def workflow_a(db, rng, run):
    call_cost(run, 300, 30, rng)                  # one narrow call: extract order id
    if model(rng, "ok", ["bad_id"]) != "ok":      # gate: id must exist
        return "needs_human"
    tool(run, "get_order"); tool(run, "get_shipment"); tool(run, "get_refunds")
    if db["days_late"] >= 3 and db["refunds"] == 0:
        tool(run, "issue_refund"); refund_gate(db)
    return "done"

def workflow_b(trail, rng, run):
    call_cost(run, 300, 30, rng)
    if model(rng, "ok", ["bad_id"]) != "ok":
        return "needs_human"
    tool(run, "read:order")
    if trail[1:] == ["reshipment"]:               # the only pattern its author wrote
        tool(run, "read:reshipment")
        return "done"
    return "needs_human"                          # default branch

# ---------------- Bounded ReAct loop ----------------
def react(rng, run, next_right, options, execute):
    seen = set()                                  # a set holds each item once
    for step in range(MAX_STEPS):
        call_cost(run, 600 + 200 * step, 60, rng) # history is resent and grows
        right = next_right()
        action = model(rng, right, [o for o in options if o != right])
        if action == "finish":
            return "done"
        if action in seen:                        # repeated action = no progress
            return "needs_human"
        seen.add(action)
        tool(run, action)
        execute(action)
    return "budget_exhausted"

def react_a(db, rng, run):
    got = []
    def next_right():
        for name in ["get_order", "get_shipment", "get_refunds"]:
            if name not in got:
                return name
        owed = db["days_late"] >= 3 and db["refunds"] == 0
        return "issue_refund" if owed else "finish"
    def execute(action):
        got.append(action)
        if action == "issue_refund":
            refund_gate(db)
    options = ["get_order", "get_shipment", "get_refunds", "issue_refund", "finish"]
    return react(rng, run, next_right, options, execute)

def react_b(trail, rng, run):
    found = [0]          # links followed so far (in a list so inner functions can change it)
    def next_right():
        return "read:" + trail[found[0]] if found[0] < len(trail) else "finish"
    def execute(action):
        if found[0] < len(trail) and action == "read:" + trail[found[0]]:
            found[0] += 1
    options = ["read:order"] + ["read:" + k for k in KINDS] + ["finish"]
    status = react(rng, run, next_right, options, execute)
    if status == "done" and found[0] < len(trail):
        return "needs_human"                      # gate: no scan row, answer rejected
    return status

# ---------------- Same scorer for both ----------------
def one_run(design, set_name, task, rng):
    run = {"tokens": 0, "seconds": 0.0, "path": []}
    if set_name == "A":
        days, already = task
        db = {"days_late": days, "refunds": already}
        want = 1 if (days >= 3 or already) else 0
        status = design(db, rng, run)
        correct = db["refunds"] == want           # read the database, not the model
    else:
        status = design(task, rng, run)
        correct = True                            # "done" passed the scan-row gate
    if status != "done":
        run["result"] = "stopped"
    else:
        run["result"] = "success" if correct else "silent_wrong"
    return run

def report(label, design, set_name, tasks, n=2000):
    rng = random.Random(7)   # fixed seed: reruns give the same random draws
    runs, paths_first_task = [], set()
    for i, task in enumerate(tasks):
        for _ in range(n):
            r = one_run(design, set_name, task, rng)
            runs.append(r)
            if i == 0:
                paths_first_task.add(tuple(r["path"]))
    total = len(runs)
    wins = sum(r["result"] == "success" for r in runs)
    silent = sum(r["result"] == "silent_wrong" for r in runs)
    stopped = sum(r["result"] == "stopped" for r in runs)
    tokens = sum(r["tokens"] for r in runs)
    secs = sorted(r["seconds"] for r in runs)
    print(f"{set_name} {label:8} success {wins/total:6.1%}  silent_wrong {silent/total:5.1%}  "
          f"stopped {stopped/total:5.1%}  tok/run {tokens/total:5.0f}  tok/success {tokens/wins:5.0f}  "
          f"p50 {secs[total//2]:4.1f}s  p95 {secs[int(total*0.95)]:4.1f}s  paths(task 1) {len(paths_first_task)}")

report("workflow", workflow_a, "A", SET_A)
report("react", react_a, "A", SET_A)
report("workflow", workflow_b, "B", SET_B)
report("react", react_b, "B", SET_B)
```

#### Worked example, step 2: read the results

Each task ran 2,000 times per design. The token counts and times are invented inputs to the simulation, so compare the designs with each other and do not treat the values as real-world figures.

| Set / design | Success | Silent wrong | Stopped | Tokens per success | p50 / p95 | Paths, task 1 |
| --- | --- | --- | --- | --- | --- | --- |
| A workflow | 95.2% | 0.0% | 4.8% | 347 | 2.1 / 2.6 s | 2 |
| A ReAct | 88.6% | 2.1% | 9.2% | 4,951 | 7.0 / 9.0 s | 21 |
| B workflow | 23.8% | 0.0% | 76.2% | 1,387 | 1.4 / 1.9 s | 2 |
| B ReAct | 92.0% | 0.0% | 8.0% | 3,949 | 5.6 / 9.0 s | 34 |

#### Worked example, step 3: explain each gap by its cause

**Why the loop loses on Set A.** A refund-owed ticket needs five correct decisions for a clean run. As in the compounding-error trace (ch01.it08), shares for independent steps multiply:

$$
0.95^5 \approx 0.774
$$

So about 23% of those runs contain at least one slip. Measured success is higher than 77% because some slips only waste a read, some tickets need no refund, and the write gate blocks bad refunds. The harmful slip that remains is an early `finish`: the customer is owed money, nothing is written, and no error is raised.

**Why it costs so much more.** Five calls read 600, 800, 1,000, 1,200, and 1,400 input tokens, for 5,000 in total. The workflow reads 300 once.

**Why the loop wins on Set B.** Its choices can follow trails nobody wrote as branches:

```text
read:order      note "box split, part 2 sent separately"
read:split_box  note "driver left part 2 with a neighbour"
read:neighbour  scan row found -> gate accepts the answer
```

**Why that win is safe to accept.** Code can check the ending: a scan row either exists or it does not. A wrong proposal is rejected and goes to a human. The zero silent-wrong figure depends on the scan row being reliable; the script assumes it is.

**Why the workflow's fast p50 on Set B is no advantage.** It is quick because it gives up after one read on most tasks.

**Decision:** use the workflow for Set A. A bounded loop is justified for Set B if about 3,949 tokens and several seconds per solved case are worth it to the business.

> [!question] Faded Step: you finish the scoring  
> A third task set changes a delivery address before dispatch. The steps are always the same.
>
| Design | Runs | Success | Stopped | Silent wrong | Total tokens |
| --- | --- | --- | --- | --- | --- |
| Workflow | 10 | 9 | 1 | 0 | 4,500 |
| ReAct | 10 | 8 | 1 | 1 | 40,000 |
>
> 1. Fill the blanks:
>
> 
>
```python
status = design(db, rng, run)
correct = ______________________          # task["new_address"] is what was asked
tok_per_success = ______________________  # runs is a list; wins counts successes
```
>
> 2. Compute success and tokens per success for both designs.
> 3. Choose a design, and say how much you trust the success gap.

> [!check]- Answer & Why
>
> 1. `correct = db["address"] == task["new_address"]` reads the stored state, so a confident but false "done" cannot pass. `tok_per_success = sum(r["tokens"] for r in runs) / wins` charges failed runs to the successful ones, because you paid for them. If `wins` can be 0, handle that first or Python raises an error. The full script above skips this guard.
> 2. Workflow: 90% and $4500 / 9 = 500$. ReAct: 80% and $40000 / 8 = 5000$.
> 3. Choose the **workflow**. The steps are known, it costs a tenth as much per success, and it had no silent error. With only 10 runs, one run moves success by 10 points, so the success gap alone is weak evidence. Run many more.

#### Misconception repair: "The ReAct loop is better because it can adapt"

Adapting helps only when there is **something the code could not have written in advance**. On Set A there was nothing to adapt to, yet the loop still paid for the freedom: lower success, silent errors, about 14 times the tokens per success, and 21 routes through one identical ticket.

A larger step budget does not fix this. An early `finish` happens well before the budget runs out.

Set B shows the other side: the workflow sent most cases to a human. The useful question is not "which design is smarter?" but these two:

- **Can I write the branches down before the run?** If yes, start with a workflow.
- **If I cannot, can code tell whether the ending is right?** If yes, a bounded loop may be justified. If no, a loop's `finish` is only a claim, so keep a human on the decision.

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Causal explanation  
> Your traffic is 90% Set A and 10% Set B. A teammate says: "Use ReAct for everything. Its blended success rate is higher." Check the claim with the table, then explain what it hides.

> [!check]- Answer & Why  
> **The arithmetic is correct:**
>
> - All ReAct: $0.9 \times 88.6 + 0.1 \times 92.0 = 88.9\%$
> - All workflow: $0.9 \times 95.2 + 0.1 \times 23.8 = 88.1\%$
>
> **What it hides:**
>
> - Silent errors rise from 0% to about $0.9 \times 2.1 = 1.9\%$ of all tickets.
> - Average tokens per run rise from 330 to about $0.9 \times 4389 + 0.1 \times 3632 \approx 4313$.
> - The small gain comes entirely from Set B. Set A gets worse.
>
> **A better design:** a router keeps known patterns in the workflow and sends its default branch to the bounded loop. **[Inference]** If each part performed as measured, success would be about $0.9 \times 95.2 + 0.1 \times 92.0 \approx 94.9\%$. This script did not run that design, and routing mistakes could lower the figure, so build it and measure it.

> [!question] Part 2: Novel application  
> A warehouse count for one item is 3 units short. The explanation could be a mis-scan, a return put on the wrong shelf, a split shipment, or something described only in staff notes. A valid explanation is a movement record for that item, for exactly 3 units, that is not already counted.
>
> Choose a design. State the gate, the stopping rules, the write permission, and what your scorer and trace record.

> [!check]- Answer & Why
>
> - **Design:** a bounded ReAct loop, because free-text notes make the trail hard to write in advance. First move any common, fixed causes into workflow branches.
> - **Gate:** code confirms the proposed record exists, matches the item, has 3 units, and is not already counted. This shows the record *can* explain the gap, not that it *did*. If several records pass, send the case to a human.
> - **Stopping rules:** step, token, and deadline budgets, plus repeated-action and progress checks. End states are success, failure, needs human, and budget exhausted.
> - **Permission:** reads are allowed. A stock correction is written only by code after the gate and any required human approval, and only if that correction does not already exist.
> - **Scorer:** on test cases with known causes, compare the final database state with the expected one. Report success, silent wrong, stopped, tokens per success, p50, and p95.
> - **Trace:** for every step, record the action and arguments, observation, tokens, time taken, gate result, and final state.
> - **Comparison:** still run a workflow baseline on the same cases. "Hard to predict" is a claim to test.

---

### Retention Anchors

**Core primitives**

- **ReAct loop:** reason, act, observe, repeat, inside limits enforced by code.
- **Path variance:** same input, different action sequences.
- **Side-by-side scoring:** same everything except who chooses; compare success, failure kind, cost, and latency.

**Causal edges**

- More model-chosen steps → more chances to slip → more variance.
- Longer history resent each step → token cost grows faster than step count.
- Unwritten trail → workflow falls to its default branch → a loop may solve more.
- Code checks the ending → a wrong proposal can be stopped before it counts as success.

**Boundary conditions**

- A known path favors the workflow.
- An unpredictable but checkable task **may** justify a bounded loop. Measure before deciding.
- A write gate belongs in both designs. It does not stop a loop from skipping work.
- Scoring only the final state can pass a run that skipped a required check and got lucky. Read the traces too.
- Simulated results show what follows from your assumptions. Before shipping, replace the stand-in with your real model and measured tokens and times.
