## Role-Playing Agents Versus One Modular State Machine

### Advance Organizer

You already have the pieces of **finite-state orchestration** (ch03.it03): code holds the current state, the model proposes an event, and a transition table decides what happens next. This unit uses those pieces to take apart a popular design, the "team" of AI agents.

Some terms first:

- An **agent** here means one model conversation with its own message list, instructions and tools.
- A **role-playing agent** is an agent told to act as a job title, such as "Manager", "Worker" or "Critic".
- A **handoff** is one agent writing a message that another agent reads as input.
- The **harness** is your ordinary code that calls the model, parses replies and runs tools.

Two refreshers:

- **Orchestrator–worker split (ch03.it07):** a coordinator gives independent subtasks to workers, then merges the results with its own checks.
- **Grounded verification (ch03.it08):** a check needs outside evidence, such as a test, a database query or a rule.

**The problem this unit solves:** a team design looks organized because it resembles an office. You will learn to count what it really costs, then rebuild it as one machine.

> [!question] Entry Prediction  
> A customer writes: "The blue mug arrived cracked. Refund only the mug, not the kettle." A Manager briefs a Worker, the Worker issues the refund, and a Critic reviews the Worker's report.
>
> The Worker refunds the whole order. Will the Critic catch it? Write yes or no, plus one reason.

> [!check]- Answer & Why  
> **It depends entirely on what reaches the Critic.** If the report says only "Refunded as requested", the Critic has neither the customer's words nor the amount. It cannot catch what it cannot see. A job title adds no evidence.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a failing team trace

The order holds a kettle (50) and a blue mug (30).

| Row | From → To | What happened |
| --- | --- | --- |
| 0 | Customer → Manager | "The blue mug arrived cracked. Refund only the mug, not the kettle." |
| 1 | Manager → Worker | "Order A-1043 arrived damaged. Please refund." |
| 2 | Worker → tools | Reads the order, then calls `issue_refund` for 80. Status 200. |
| 3 | Worker → Critic | "Refunded damaged order A-1043." |
| 4 | Critic → Manager | "Refund matches the request. Approved." |
| 5 | Manager → Customer | "Your mug has been refunded." |

Nothing raised an exception. This is a **silent failure**: 50 too much left the business, and the customer was told something misleading.

The **first divergence** is row 1. The wrong payment in row 2 is a later symptom.

#### New idea 1: information loss at handoffs

**Information loss at handoffs** means a fact known to one agent is missing from the message it writes for the next.

The cause is mechanical. A model's only input is its message list. The Worker's list does not contain the Manager's list, so "only the mug" no longer exists for the Worker. Each handoff is a model-written summary, and summaries drop things.

#### New idea 2: coordination surface

The **coordination surface** is the set of places that can fail because work was split among agents. Count three things:

| Symbol | What to count | This team |
| --- | --- | --- |
| H | Handoffs on the successful path | 3 (rows 1, 3, 4) |
| W | Model roles that can trigger a write | 1 (Worker) |
| U | Send-back arrows with no limit in code | 1 (Critic may return work to Worker) |

Also count **model calls**. This trace has 6: one brief, three by the Worker (read, refund, report), one review and one customer reply.

Each rejection by the Critic adds at least 2 handoffs and 2 model calls. It also sends "redo this" to an agent that holds the refund tool, so a second payment becomes possible.

If any agent may message any other, $n$ agents have $n(n-1)$ one-way channels. Three agents have 6, and five have 20.

#### Representational: one machine

Now ask of each role: **what does it actually do?**

| Team behavior | Becomes | Why |
| --- | --- | --- |
| Manager reads the request | `INTAKE`, a model state | Reading free text needs judgment |
| Worker looks up the order | `INVESTIGATE`, a model state with a read tool | Matching "mug" to an order line needs judgment |
| Critic approves | `CHECK`, code only | A rule and the database give outside evidence |
| Worker pays | `PAY`, code only | A model should not hold the write tool |
| Manager writes to customer | `REPLY`, a model state | Wording needs judgment |

```mermaid
stateDiagram-v2
    [*] --> INTAKE
    INTAKE --> INVESTIGATE: items_named
    INTAKE --> NEEDS_HUMAN: ask_human
    INVESTIGATE --> CHECK: lines_matched
    INVESTIGATE --> NEEDS_HUMAN: ask_human
    CHECK --> PAY: passed
    CHECK --> NEEDS_HUMAN: failed
    PAY --> REPLY: paid
    PAY --> NEEDS_HUMAN: unknown
    REPLY --> DONE: reply_drafted
    DONE --> [*]
    NEEDS_HUMAN --> [*]
```

The states share one **case record**, a dictionary held by code. Facts move between states because code copies fields, not because a model retells them.

#### New idea 3: per-state prompts and tool sets

**Per-state prompts and tool sets** means each model state gets its own:

1. instruction,
2. list of record fields it may read,
3. list of tools it may use, and
4. list of events it may propose, with the fields each event may write.

You keep the focus that role-play promised, without agents talking to each other.

#### Worked example: the whole machine

This file runs with no API key, because a scripted function stands in for the model.

```python
import json

ORDERS = {"A-1043": [{"name": "kettle", "price": 50},
                     {"name": "blue mug", "price": 30}]}
LEDGER = []  # every refund that really happened

def get_order(record):            # read tool; code supplies the order id
    return ORDERS[record["order_id"]]

def issue_refund(record):         # write tool; no model can reach it
    LEDGER.append((record["order_id"], record["amount"]))
    return {"status": 200}

MODEL_TOOLS = {"get_order": get_order}

STATES = {
    "INTAKE": {
        "instruction": "Name only the items the customer wants refunded. If unclear, ask_human.",
        "reads": ["request"],
        "tools": [],
        "events": {"items_named": ["items"], "ask_human": []},
    },
    "INVESTIGATE": {
        "instruction": "Read the order. Report which order lines match the named items.",
        "reads": ["request", "items"],
        "tools": ["get_order"],
        "events": {"lines_matched": ["matched"], "ask_human": []},
    },
    "REPLY": {
        "instruction": "Tell the customer what was refunded. Use only these fields.",
        "reads": ["matched", "amount"],
        "tools": [],
        "events": {"reply_drafted": ["reply"]},
    },
}

TRANSITIONS = {
    ("INTAKE", "items_named"): "INVESTIGATE",
    ("INTAKE", "ask_human"): "NEEDS_HUMAN",
    ("INVESTIGATE", "lines_matched"): "CHECK",
    ("INVESTIGATE", "ask_human"): "NEEDS_HUMAN",
    ("CHECK", "passed"): "PAY",
    ("CHECK", "failed"): "NEEDS_HUMAN",
    ("PAY", "paid"): "REPLY",
    ("PAY", "unknown"): "NEEDS_HUMAN",   # no arrow leads back into PAY
    ("REPLY", "reply_drafted"): "DONE",
}
TERMINAL = {"DONE", "NEEDS_HUMAN"}

def run_model_state(state, record, model, trace, max_calls=3):
    spec = STATES[state]
    view = {key: record[key] for key in spec["reads"]}   # code copies fields
    messages = [{"role": "system", "content": spec["instruction"]},
                {"role": "user", "content": json.dumps(view)}]
    for _ in range(max_calls):
        text = model(state, messages)
        trace.append((state, "model", text))
        messages.append({"role": "assistant", "content": text})
        try:
            reply = json.loads(text)
            if "tool" in reply:
                name = reply["tool"]
                if name not in spec["tools"]:             # enforced here
                    problem = "Tool not allowed in this state."
                    trace.append((state, "refused", name))
                else:
                    problem = "Observation: " + json.dumps(MODEL_TOOLS[name](record))
            else:
                event, data = reply["event"], reply.get("data", {})
                if set(data) == set(spec["events"][event]):
                    record.update(data)                   # only declared fields
                    return event
                problem = "Wrong fields for that event."
        except (json.JSONDecodeError, KeyError, TypeError):
            problem = "Reply did not match the required JSON shape."
        messages.append({"role": "user", "content": problem})
    return "ask_human"                                    # attempt cap

def check(record):
    prices = {line["name"]: line["price"] for line in get_order(record)}
    names = record["matched"]
    if (not names or len(names) != len(record["items"])
            or len(set(names)) != len(names)
            or any(name not in prices for name in names)):
        return "failed"
    record["amount"] = sum(prices[name] for name in names)  # code does the money
    return "passed"

def pay(record):
    return "paid" if issue_refund(record)["status"] == 200 else "unknown"

def run(record, model, max_steps=8):
    state, trace = "INTAKE", []
    for _ in range(max_steps):
        if state in TERMINAL:
            break
        if state == "CHECK":
            event = check(record)
        elif state == "PAY":
            event = pay(record)
        else:
            event = run_model_state(state, record, model, trace)
        trace.append((state, "event", event))
        state = TRANSITIONS.get((state, event), "NEEDS_HUMAN")
    if state not in TERMINAL:
        state = "BUDGET_EXHAUSTED"
    return state, trace

# A scripted stand-in for the model.
SCRIPT = {
    "INTAKE": ['{"event": "items_named", "data": {"items": ["blue mug"]}}'],
    "INVESTIGATE": ['{"tool": "issue_refund"}',          # tries to write
                    '{"tool": "get_order"}',
                    '{"event": "lines_matched", "data": {"matched": ["blue mug"]}}'],
    "REPLY": ['{"event": "reply_drafted", "data": {"reply": "We refunded 30 for the blue mug."}}'],
}

def scripted_model(state, messages):
    return SCRIPT[state].pop(0)

record = {"order_id": "A-1043",
          "request": "The blue mug arrived cracked. Refund only the mug, not the kettle."}
final, trace = run(record, scripted_model)
print(final, LEDGER)
for row in trace:
    if row[1] != "model":
        print(row)
```

Output:

```text
DONE [('A-1043', 30)]
('INTAKE', 'event', 'items_named')
('INVESTIGATE', 'refused', 'issue_refund')
('INVESTIGATE', 'event', 'lines_matched')
('CHECK', 'event', 'passed')
('PAY', 'event', 'paid')
('REPLY', 'event', 'reply_drafted')
```

#### Why each step is there

| Design choice | Failure it blocks |
| --- | --- |
| `reads` copies exact fields | A later state working from a retelling |
| `events` lists writable fields | A model overwriting `order_id` |
| Tool name checked at dispatch | A tool call the prompt never offered |
| `amount` computed in `check` | A model inventing a money figure |
| No arrow back into `PAY` | A second payment within this run |
| Every trace row names a state | Not knowing where the first divergence happened |

Leaving a tool out of a prompt only **hides** it. The `if name not in spec["tools"]` line **enforces** the rule, at the trust boundary between model text and code.

The model made 5 calls in this run, including the refused one. A clean run makes 4.

#### Abstract: the invariant

> Facts cross steps through a record that code holds. Models propose events, and code chooses the next state. Each state gets only the instruction, fields and tools it needs.

### First-Principles Mechanism & Misconceptions

#### Why more agents can mean more failure

Recall **compounding step errors** (ch01.it08): when all steps must succeed, their success rates multiply.

Assume, purely for illustration, that each model call and each handoff succeeds 95% of the time, independently.

$$
\text{team: } 0.95^{6+3} \approx 0.63 \qquad \text{machine: } 0.95^{4} \approx 0.81
$$

These are not measurements, and real errors are often linked. The point is structural: every extra place that must go right is another factor below 1.

#### Misconception: "Splitting work into roles reduces complexity"

**Predict.** You replace one 60-line prompt with three 20-line agent prompts. Did the system get simpler?

**Refute.** Each prompt got shorter, but the system gained message lists, handoffs, possible loops and questions about who may write. The complexity moved from text you can read into conversations that differ between runs.

Research points the same way, with limits:

- A study of more than 1,600 traces from 7 multi-agent frameworks grouped 14 failure modes into system design, misalignment between agents, and task verification. [neurips](https://neurips.cc/virtual/2025/loc/san-diego/poster/121528)
- A Google-led benchmark study found that on strictly sequential tasks, all the multi-agent designs it tested did worse, by 39 to 70%. [research](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work?a=1)
- Anthropic reports seeing elaborate agent teams where better prompting of a single agent did just as well. [claude](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)

[Inference] A refund is a sequential task, so these findings are relevant here. They did not test this workflow.

**Repair.** Split **instructions and permissions** by state. Add a separate agent only when you can name what it gains that a state cannot provide, then measure it.

#### Boundary: when several agents can earn their cost

Separate message lists help when subtasks are truly independent, or when one subtask's bulky material would crowd out another's. Anthropic's research system, a lead agent with parallel helpers, beat a single agent by 90.2% on the company's internal research evaluation. It also reports multi-agent systems using about 15 times the tokens of a chat. [anthropic](https://www.anthropic.com/news/multi-agent-research-system)[anthropic](https://www.anthropic.com/research/multi-agent-research-system?plain=1)

That is an orchestrator–worker split over independent searches. It is not evidence that job titles improve a sequential refund.

#### What one machine does not fix

- **The record can still lose information.** If the customer also asks for a replacement lid and no field holds that, later states may miss it. The gap is at least visible in code and testable.
- **A code check cannot judge meaning.** If the model matches "blue mug" to `kettle`, `check` passes. A valid shape is not a true fact.
- **A crash and rerun can pay twice.** The missing arrow protects one run only. Repeated runs need a separate defense, covered later.

### Contrasting Cases

The picture below contrasts the two ways of carrying a case. In the team, notes get shorter as they pass along. In the machine, one folder keeps the facts while the active station changes.

The clerk analogy has a limit: the clerk is **not** one model remembering everything. Each model state starts a fresh message list, and the folder carries the facts.

<!-- tapestry-visual:start id=ch03.it09.v1 -->
![Left panel: three office roles pass shrinking notes, and a note reading that only the mug should be refunded lies on the floor. Right panel: one clerk carries a single folder across labeled stations, with money handled only at the pay station.](Attachments/ch03_it09_v1.png)
*A relay of retold notes versus one record moving through controlled states.*
<!-- tapestry-visual:end id=ch03.it09.v1 -->

| Design | What it is | Verdict |
| --- | --- | --- |
| **A.** Three prompts, one record, code chooses the next one. One prompt opens "You are a critic." | One state machine | The title is harmless. Control and data flow make the design, not the name. |
| **B.** Writer and Critic exchange free text until the Critic says "approved" | Multi-agent loop with ungrounded critique | Can alternate forever: "add detail", then "too long". Needs a cap and outside evidence. |
| **C.** Three workers each summarize a different supplier contract in parallel, then code checks all three returned | Orchestrator–worker split | A justified candidate: the subtasks share no facts and write nothing. |
| **Non-example.** One giant prompt with every tool, looping until the model says "done" | One agent, but **not** a modular state machine | No handoffs, yet no per-state limits. The model can reach the write tool at any time. |

The non-example matters. Having one agent is not the goal. Having **controlled states** is.

#### Faded example: you finish the refactor

> [!question] Fill the five blanks  
> A patient writes: "Move my Tuesday cleaning to Friday afternoon. Keep the Thursday X-ray." A team of Scheduler, Booker and Reviewer handles it. Complete the replacement.
>
> 
>
```python
"FIND_SLOT": {
    "instruction": "Identify the booking to move and one open slot that fits.",
    "reads": ["request", "patient_id"],
    "tools": [___1___],
    "events": {"slot_chosen": [___2___], "ask_human": []},
},
# transitions
("FIND_SLOT", "slot_chosen"): "CHECK_MOVE",
("CHECK_MOVE", "passed"): ___3___,
("MOVE", "unknown"): ___4___,
```
>
> 5. Name two facts `CHECK_MOVE` should verify from the database.

> [!check]- Answer & Why
>
> 1. `"get_bookings", "get_open_slots"`. Both only read. `move_booking` must not appear, because proposing and writing are separate jobs.
> 2. `"booking_id", "slot_id"`. These are the only facts this state may write. `patient_id` must come from code, or text in the request could change whose booking is touched.
> 3. `"MOVE"`, a code-only state holding the write.
> 4. `"NEEDS_HUMAN"`. The change may or may not have happened, so calling again blindly is unsafe.
> 5. The booking belongs to this patient, and the slot is still open. These are existence and ownership checks. Code still cannot prove the model picked the cleaning rather than the X-ray unless the record holds something to compare, such as the appointment type.

### Exit Check (Unassisted Production)

Close the unit above before answering.

> [!question] 1. Mechanism recall  
> Why can adding a Critic fail to catch a wrong refund? Explain it using message lists and evidence.

> [!check]- Answer & Why  
> The Critic reads only its own message list. If the handoff dropped "only the mug" or the amount, the Critic cannot recover either one. Without a query or rule, it judges how plausible the report sounds. Asking it to be "stricter" changes the instruction, not the missing evidence.

> [!question] 2. Discrimination  
> System X has one record and a transition table, with prompts titled "Planner" and "Auditor". System Y has one coordinator prompt that sends written briefs to two agents and reads their prose replies. Which has handoffs?

> [!check]- Answer & Why  
> **System Y.** Its facts survive only if a model writes them into a brief or reply. X uses role names, but if code copies fields and chooses states, it is one machine. Judge by who carries the data and who picks the next step.

> [!question] 3. Novel transfer: build from a blank file  
> A team handles software access requests. A Coordinator briefs a Provisioner. The Provisioner reads the employee directory, calls `grant_access` and reports to an Auditor. The Auditor tells the Coordinator the result, and the Coordinator replies to the employee. The Auditor may send work back to the Provisioner without limit. `employee_id` comes from the ticket system.
>
> Without looking back:
>
> 1. Count model calls, H, W and U on the successful path.
> 2. Write `STATES`, `TRANSITIONS`, `check` and `grant` in Python.

> [!check]- Answer & Why  
> **Counts:** 6 model calls (brief, directory read, grant, report, audit, reply), H = 3, W = 1, U = 1.
>
> 
>
```python
STATES = {
    "READ_TICKET": {
        "instruction": "Name the one system and access level requested. If unclear, ask_human.",
        "reads": ["ticket"],
        "tools": [],
        "events": {"request_named": ["system", "level"], "ask_human": []},
    },
    "REPLY": {
        "instruction": "Tell the employee what was granted. Use only these fields.",
        "reads": ["system", "level"],
        "tools": [],
        "events": {"reply_drafted": ["reply"]},
    },
}
TRANSITIONS = {
    ("READ_TICKET", "request_named"): "CHECK",
    ("READ_TICKET", "ask_human"): "NEEDS_HUMAN",
    ("CHECK", "passed"): "GRANT",
    ("CHECK", "failed"): "NEEDS_HUMAN",
    ("GRANT", "granted"): "REPLY",
    ("GRANT", "unknown"): "NEEDS_HUMAN",
    ("REPLY", "reply_drafted"): "DONE",
}
ROLE_ACCESS = {"analyst": [["reports", "read"]]}

def check(record):
    role = read_directory(record)   # your read function; uses employee_id
    wanted = [record["system"], record["level"]]
    return "passed" if wanted in ROLE_ACCESS.get(role, []) else "failed"

def grant(record):
    reply = grant_access(record)    # your write function; only code calls it
    return "granted" if reply["status"] == 200 else "unknown"
```
>
> **Why:** the directory lookup needs no judgment, so it is code and no `INVESTIGATE` state is required. The Auditor becomes a rule. The send-back loop disappears. The model cannot write `employee_id` because no event declares it. The new machine has 2 model calls, H = 0, no model that can write and U = 0.
>
> Your names may differ. Check that no model state lists `grant_access`, every state–event pair has a destination, and no arrow returns to `GRANT`.

> [!question] 4. Spiral link: compounding errors and finite states  
> (a) A team has 11 places that must succeed and a machine has 5. Each succeeds 98% of the time, independently. Estimate both end-to-end rates.  
> (b) In `INTAKE`, the refund model proposes the event `paid`. What happens?

> [!check]- Answer & Why  
> **(a)** $0.98^{11} \approx 0.80$ and $0.98^{5} \approx 0.90$. The per-step rate is unchanged, so the gain comes from having fewer factors.
>
> **(b)** `paid` is not in `INTAKE`'s events. Looking it up raises `KeyError`, which is caught, and the model is told its reply did not match. If it never gives a valid event within 3 calls, the run goes to `NEEDS_HUMAN`. No money moves. The model proposes, and code decides.

### Retention Anchors

**Primitives**

- **Handoff loss:** what is not written into the next agent's input is gone for that agent.
- **Coordination surface:** count handoffs (H), model writers (W) and uncapped send-backs (U).
- **Modular state:** its own instruction, readable fields, tools, and events with writable fields.

**Causal edges**

- Model retells a case → detail may drop → later agents act on the wrong facts → possible silent failure.
- Code holds the record → exact fields cross → losses are limited to what the record never captured.
- Write lives in one code state → models can only propose → permission is enforceable.

**Refuted**

- "More roles means less complexity." Shorter prompts can hide a larger system.
- "A Critic agent is verification." Verification needs outside evidence.
- "One agent is enough to be safe." It also needs controlled states and permissions.
