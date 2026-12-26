## Finite-State Orchestration

### Advance Organizer

**Goal.** You will build a program that runs a multi-step task with real side effects, where the model supplies judgment and your code keeps control.

Three refreshers:

- **Legal moves only (ch00.it07):** a finite-state machine has a fixed set of states, and a transition table lists which event may move it from one state to another.
- **Parse, then validate, then act (ch02.it01):** model text is untrusted until code has read it and checked it.
- **Chains, gates and routers (ch03.it02):** your code can fix the order of steps, stop bad results between them, and choose among a closed set of branches.

**New terms in this unit:**

- An **orchestrator** is the part of your program that decides what runs next. Its **state** (where the run is, plus any IDs and counters) is **held in code**, not remembered by the model.
- A **validated event** is something that happened or is being proposed, such as `propose_refund`, which code has checked is allowed right now.
- A run ends in one of three **terminal states**. `SUCCEEDED` means the task was done and recorded. `FAILED` means it was not done, and we know nothing was changed. `NEEDS_HUMAN` means a person must judge, or must find out what actually happened.

**Use this when** you can list the steps and their outcomes in advance, especially when some steps write to a database or an external service.

> [!question] Entry Prediction  
> A refund agent lets the model choose where to go next:
>
> 
>
```python
while state != "DONE":
    reply = json.loads(model(history))
    state = reply["next_state"]   # obey the model
    actions[state](ctx)           # run that state's code
```
>
> One run produced this trace:
>
> 
>
```text
turn  model wrote                   code did
1     {"next_state": "RECORDING"}   marked order 812 "refunded"
2     {"next_state": "DONE"}        closed the ticket
payment API calls in this run: 0
```
>
> What is now wrong? Would restricting `next_state` to an `enum` of all real state names fix it?

> [!check]- Answer & Why  
> The database says the customer was refunded, but no money moved. No error was raised, so this is a silent failure.
>
> An `enum` of all state names would not help. `"RECORDING"` is a real state name and the JSON has the right shape. The problem is that it is not a legal move **from here**.
>
> The same design can also pay twice. If a payment reply is lost, the model may simply name `PAYING` again.

### Conceptual Why + Worked Example

#### Who is allowed to move the run?

The tempting idea is: "The model should name the next state and the code should simply obey." This gives model text direct control over your side effects.

Instead, the model reports a **judgment** ("this is a refund request"), and your table turns that judgment into a move.

| Question | Model names the next state | Model proposes an event |
| --- | --- | --- |
| Who picks the destination? | Model text | Table in code |
| Can payment be skipped? | Yes | No, no listed move skips it |
| Can the model claim a payment happened? | Yes | No, only code emits `paid` |
| Where is "how far did we get?" | Conversation history | A variable and a database row |

The last row matters because history grows, constraints get diluted and observations go stale. A variable in your program does not change because a conversation got long.

It also reduces how often the model can steer wrongly. Suppose each model routing choice is right 95% of the time, and the choices do not affect each other. Six choices are all right with chance $0.95^6 \approx 0.74$. One choice is right with chance $0.95$. This counts only the model's routing mistakes; your code and services can still fail.

#### The task and its map

A customer sends a message about an order. If they want a refund, pay it through a payment service, then record it. Refunds above 5000 cents ($50) need a person.

```mermaid
stateDiagram-v2
    [*] --> DECIDING
    DECIDING --> PAYING: propose_refund (model)
    DECIDING --> FAILED: no_refund_asked (model)
    DECIDING --> NEEDS_HUMAN: escalate (model) or no_valid_proposal (code)
    PAYING --> RECORDING: paid (code)
    PAYING --> FAILED: refused (code)
    PAYING --> NEEDS_HUMAN: blocked or unclear (code)
    RECORDING --> SUCCEEDED: recorded (code)
    RECORDING --> NEEDS_HUMAN: record_failed (code)
    SUCCEEDED --> [*]
    FAILED --> [*]
    NEEDS_HUMAN --> [*]
```

Notice two things. Only `DECIDING` listens to the model. No arrow goes backward, so a run takes at most three steps.

#### Part 1: the table and the model's limited choices

```python
import json, time

TERMINAL = {"SUCCEEDED", "FAILED", "NEEDS_HUMAN"}

TABLE = {
    "DECIDING":  {"propose_refund": "PAYING",
                  "no_refund_asked": "FAILED",
                  "escalate": "NEEDS_HUMAN",
                  "no_valid_proposal": "NEEDS_HUMAN"},
    "PAYING":    {"paid": "RECORDING",
                  "refused": "FAILED",
                  "blocked": "NEEDS_HUMAN",
                  "unclear": "NEEDS_HUMAN"},
    "RECORDING": {"recorded": "SUCCEEDED",
                  "record_failed": "NEEDS_HUMAN"},
}

# Events the model may propose. Everything else comes from code.
MODEL_EVENTS = {"propose_refund", "no_refund_asked", "escalate"}

def allowed_proposals(state):
    # Legal from this state AND open to the model.
    return sorted(set(TABLE[state]) & MODEL_EVENTS)

def decision_schema(state):
    return {
        "type": "object",
        "properties": {
            "evidence": {"type": "string"},   # evidence before verdict
            "event": {"type": "string", "enum": allowed_proposals(state)},
        },
        "required": ["evidence", "event"],
        "additionalProperties": False,
    }
```

**Why build the `enum` from the table?** There is then one source of truth. Change the table and the model's choices change with it.

**Why is `escalate` there?** It is the explicit way to abstain. Without it, an unsure model must pick a more consequential answer.

#### Part 2: check the proposal

```python
RULES = """Read the customer's message. Give your evidence, then one event:
propose_refund: they ask for money back for this order.
no_refund_asked: they clearly want something else.
escalate: you cannot tell."""

def check_proposal(text, state):
    try:
        obj = json.loads(text)                        # parse
    except json.JSONDecodeError as e:
        return None, f"not valid JSON: {e.msg}"
    if not isinstance(obj, dict) or set(obj) != {"evidence", "event"}:
        return None, "need exactly the keys evidence and event"
    if not isinstance(obj["evidence"], str):
        return None, "evidence must be a string"
    allowed = allowed_proposals(state)
    if obj["event"] not in allowed:                   # legal from here?
        return None, f"event must be one of {allowed}"
    return obj, None

def decide(ctx, model):
    messages = [{"role": "system", "content": RULES},
                {"role": "user", "content": ctx["message"]}]
    for attempt in range(1, 3):                       # attempt cap: 2
        text = model(messages, decision_schema("DECIDING"))
        proposal, error = check_proposal(text, "DECIDING")
        if proposal:
            return proposal["event"], {"evidence": proposal["evidence"],
                                       "attempts": attempt}
        messages += [{"role": "assistant", "content": text},
                     {"role": "user", "content": "Rejected: " + error}]
    return "no_valid_proposal", {"error": error, "attempts": 2}
```

**Why check when the schema already has an `enum`?** With constrained decoding, a token mask can stop the model from spelling an illegal event. Not every provider enforces every schema, though, and output can be cut off or be a refusal. Your check works in all of these cases.

**Why feed the error back?** An unchanged request tends to repeat the mistake.

#### Part 3: the side effects

```python
def pay(ctx, db, payments):
    order = db.get_order(ctx["order_id"])
    # Gate: facts from the database, never from model text.
    if (order is None
            or order["customer_id"] != ctx["customer_id"]
            or order["status"] != "paid"
            or order["amount_cents"] > 5000):
        return "blocked", {}
    try:
        reply = payments.refund(order["id"], order["amount_cents"], timeout=10)
    except Exception as e:                 # it may or may not have happened
        return "unclear", {"error": type(e).__name__}
    if reply.status == 200:
        return "paid", {"refund_id": reply.body["refund_id"]}
    if reply.status in (400, 422):         # assume documented: nothing done
        return "refused", {"status": reply.status}
    return "unclear", {"status": reply.status}

def record(ctx, db):
    try:
        db.mark_refunded(ctx["order_id"], ctx["refund_id"])
    except Exception as e:
        return "record_failed", {"error": type(e).__name__}
    return "recorded", {}
```

**Why does `unclear` go to a person?** A timeout tells you that no reply arrived, not that nothing happened. Retrying could pay twice.

**Why is the amount read from the database?** The customer's message may contain instructions aimed at the model. Even if the model is fooled into `propose_refund`, it cannot choose the amount or skip the gate. `ctx["customer_id"]` must likewise come from your login or ticket system.

#### Part 4: the orchestrator and its trace

```python
def run(ctx, model, db, payments):
    state = "DECIDING"
    db.save_run(ctx["run_id"], state, None)
    trace = []
    while state not in TERMINAL:
        started = time.monotonic()              # a clock for measuring durations
        if state == "DECIDING":
            event, info = decide(ctx, model)
        elif state == "PAYING":
            event, info = pay(ctx, db, payments)
        else:                                   # RECORDING
            event, info = record(ctx, db)
        next_state = TABLE[state][event]        # unlisted event: crash loudly
        row = {"run": ctx["run_id"], "state": state, "event": event,
               "next": next_state,
               "ms": round((time.monotonic() - started) * 1000), **info}
        trace.append(row)
        if "refund_id" in info:
            ctx["refund_id"] = info["refund_id"]
        db.save_run(ctx["run_id"], next_state, row)  # save BEFORE acting on it
        state = next_state
    return state, trace
```

Here `save_run` stores the current state and adds the trace row. A failing run might leave:

```text
DECIDING  propose_refund  -> PAYING       ms=840
PAYING    unclear         -> NEEDS_HUMAN  ms=10004  error=TimeoutError
```

You can see where it stopped, why, and how long each step took.

#### Part 5: replay a recorded run

Replay checks a saved trace against the table, without calling the model or any service.

```python
def replay(trace):
    state = "DECIDING"
    for i, row in enumerate(trace, 1):
        if row["state"] != state:
            return f"row {i}: expected {state}, got {row['state']}"
        if TABLE.get(state, {}).get(row["event"]) != row["next"]:
            return f"row {i}: illegal move"
        state = row["next"]
    return "ok" if state in TERMINAL else f"stopped early in {state}"
```

The first bad row is the first divergence. Later oddities may only be symptoms of it.

### Faded Example

A room-booking assistant proposes a room, then calls a booking service. The service replies `201` when booked, or `409` when the room is already taken (documented: nothing was booked). After a taken room, the model may choose another. Allow at most **3** taken rooms.

Fill in blanks (A) to (H). Assume the model's schema also carries a `room_id`, and code has checked it.

```python
TABLE = {
    "DECIDING": {"propose_booking": "BOOKING",
                 "none_suitable": "FAILED",
                 "escalate": "NEEDS_HUMAN",
                 "no_valid_proposal": "NEEDS_HUMAN"},
    "BOOKING":  {"booked": "SAVING",
                 "taken": ___,           # (A)
                 "taken_at_cap": ___,    # (B)
                 "unclear": ___},        # (C)
    "SAVING":   {"saved": "SUCCEEDED",
                 "save_failed": ___},    # (D)
}
MODEL_EVENTS = ___                       # (E)

def book(ctx, rooms):
    try:
        reply = rooms.book(ctx["room_id"], ctx["slot"], timeout=10)
    except Exception:
        return ___                       # (F)
    if reply.status == 201:
        return "booked", {"booking_id": reply.body["id"]}
    if reply.status == 409:
        ctx["taken_count"] += 1          # starts at 0, held in code
        return ___                       # (G)
    return ___                           # (H)
```

> [!question] Complete (A) to (H)  
> Then state the largest number of state-machine steps one run can take.

> [!check]- Answer & Why
>
> - **(A)** `"DECIDING"`: going back is safe because `409` confirms nothing was booked.
> - **(B)** `"FAILED"`: the task was not done, and we know nothing changed.
> - **(C)** `"NEEDS_HUMAN"`: the booking may exist.
> - **(D)** `"NEEDS_HUMAN"`: the room is booked but your records do not show it.
> - **(E)** `{"propose_booking", "none_suitable", "escalate"}`: outcomes such as `booked` must come only from code.
> - **(F)** `("unclear", {})`
> - **(G)** `("taken" if ctx["taken_count"] < 3 else "taken_at_cap", {})`
> - **(H)** `("unclear", {})`: an unexplained status proves nothing.
>
> The largest run is **7 steps**: three rounds of `DECIDING` then `BOOKING`, with the third booking succeeding, then `SAVING`. The table now has a backward arrow, so the counter is what stops endless repetition. Save the counter with the state, or a restart forgets it.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Legal but wrong proposal | The table accepts a mistaken `propose_refund` | Check facts and business rules in the gate; send risky cases to a person |
| The table itself is wrong | Code faithfully follows an unsafe move | Review every arrow leaving a write, especially on unclear outcomes |
| Program crashes mid-run | A write may have happened | On restart, `DECIDING` may run again; `PAYING` and `RECORDING` go to `NEEDS_HUMAN` |
| Two runs for one order | Both pass the gate before either records | Have the database allow only one run to claim the order |
| Another caller uses the tool server | Your table does not restrain that caller | The server must check write permission itself |
| Nobody reads `NEEDS_HUMAN` | Work silently stops | Put it in a staffed queue with the trace attached |

#### When a fixed table is the wrong fit

Some tasks, such as investigating an unfamiliar bug, have steps you cannot list in advance. A model-driven loop can suit them because it can reach more paths.

That extra reach is not automatically better. In the refund task, extra paths include skipping payment and paying again. Where you need both, you can let the model explore with read-only tools inside one state, with an attempt cap, while writes remain controlled by the table.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: ticket cancellation  
> A customer sends a message about an event ticket. If they want to cancel, release the seat through a ticketing service, then update your database.
>
> Rules:
>
> - Ineligible requests (not their ticket, or the event has started) are simply refused.
> - The service replies `200` for released and `404` for no such ticket, with nothing changed.
> - A person must handle any disagreement between your records and the service's records.
>
> Without looking back, write the transition table and `MODEL_EVENTS`. Say where the eligibility check runs and what a timeout does.

> [!check]- Answer & Why
>
> 
>
```python
TABLE = {
    "DECIDING":  {"propose_cancel": "RELEASING",
                  "no_cancel_asked": "FAILED",
                  "escalate": "NEEDS_HUMAN",
                  "no_valid_proposal": "NEEDS_HUMAN"},
    "RELEASING": {"released": "RECORDING",
                  "ineligible": "FAILED",
                  "not_found": "NEEDS_HUMAN",
                  "unclear": "NEEDS_HUMAN"},
    "RECORDING": {"recorded": "SUCCEEDED",
                  "record_failed": "NEEDS_HUMAN"},
}
MODEL_EVENTS = {"propose_cancel", "no_cancel_asked", "escalate"}
```
>
> The eligibility check runs in code before the release call, using database facts. A timeout emits `unclear`, because the seat may already be released. `not_found` changes nothing, but it shows that the two sets of records disagree, so a person is needed.

> [!question] Transfer: does a passing replay mean safe?  
> A colleague's server-access tool produced this trace. Every row matches their table, and `replay` returns `"ok"`. They add that an attempt cap of 2 makes it safe.
>
> 
>
```text
1  DECIDING  propose_grant -> GRANTING
2  GRANTING  unclear       -> DECIDING
3  DECIDING  propose_grant -> GRANTING
4  GRANTING  granted       -> SUCCEEDED
```
>
> What is wrong, and where is the first divergence from safe behavior?

> [!check]- Answer & Why  
> The first divergence is **row 2**. `unclear` means the grant may already exist, yet the table allows another attempt. Rows 3 and 4 follow from that mistake and could create a duplicate grant.
>
> Replay proves only that the run obeyed the table, not that the table is safe. A cap of 2 limits repetition but still permits two writes. Change the move to `unclear -> NEEDS_HUMAN`.

### Retention Anchors

**Decision triggers**

- If you can list the steps and outcomes, start with a transition table.
- If a step needs judgment, let the model propose from the events legal in that state.
- If a fact can be checked by code, do not ask the model to report it.

**Invariants**

- The model proposes, the table moves, and code performs writes.
- Only code reports what a service or database did.
- `FAILED` means known unchanged. An unknown write outcome goes to `NEEDS_HUMAN`.
- Every backward arrow has a cap.
- Save the new state before performing its action.

**Error traps**

- Treating a real state name as a legal move.
- Treating a timeout as "nothing happened".
- Letting the model emit `paid`, `booked` or `recorded`.
- Treating a legal proposal as a correct one.
