## Finite-State Machines: Legal Moves Only

### Advance Organizer

**Goal.** Given a multi-step workflow that changes things in the real world, you will:

1. write down which steps are allowed to follow which,
2. trace a list of steps and name the first one that breaks the rules, and
3. implement those rules in Python as a dictionary and a loop.

**Prerequisite refresher (ch00.it02).** An `if` chooses a path, a `for` loop repeats work over a list, and `try/except` handles an exception without crashing the script.

**When this procedure applies.** Use it when the order of steps matters and you can name that order in advance: refunds, approvals, account deletion, publishing. It matters most when a step causes a side effect, such as money moving or a row being deleted.

> [!question] Entry Prediction  
> A shop uses an *agent* (a program in which an AI model chooses what to do next) to handle refunds. After one run, the shop has this list of what happened:
>
> 
>
```text
1. request_received
2. order_found
3. refund_paid
4. refund_approved
5. refund_paid
6. case_closed
```
>
> A programmer checks the run with this code:
>
> 
>
```python
KNOWN = ["request_received", "order_found", "refund_approved",
         "refund_paid", "case_closed"]

for event in events:          # events holds the six names above
    if event not in KNOWN:
        print("bad step: " + event)
```
>
> What does the code print? What is the first thing that actually went wrong?

> [!check]- Answer & Why  
> It prints **nothing**, because every name is a known step.
>
> The first thing that went wrong is **line 3**: money was paid before anyone approved it. The customer was then paid a second time at line 5.
>
> The check asked whether each step *exists*. It never asked whether the step was *allowed at that moment*. To ask that, the code must remember what has already happened.

### Conceptual Why + Worked Example

#### States and events

An **event** is one named thing that happened, such as `order_found` or `refund_paid`.

A **state** is a short name for where the job stands right now, such as `checked` or `approved`. It keeps just enough of the past to decide what is allowed next.

Look at line 3 of the failing run. After `order_found`, the job is in the state `checked`. From `checked`, a reviewer may approve or deny. Paying is not one of the choices.

A **finite-state machine** is a fixed list of states (*finite* means you can count them), a starting state, and rules saying which event moves the job from one state to another.

#### The transition table

A **transition** is one move from a state to the next. The **transition table** lists every legal move:

| Current state | Legal event | Next state |
| --- | --- | --- |
| `waiting` | `request_received` | `received` |
| `received` | `order_found` | `checked` |
| `received` | `order_missing` | `denied` |
| `checked` | `refund_approved` | `approved` |
| `checked` | `refund_denied` | `denied` |
| `approved` | `refund_paid` | `paid` |
| `approved` | `payment_failed` | `approved` |
| `paid` | `case_closed` | `closed` |
| `denied` | `case_closed` | `closed` |
| `closed` | *(none)* | *(none)* |

Here `payment_failed` means the payment service replied that **nothing was paid**, so the job stays in `approved`.

The key rule: **a move that is not in the table is forbidden.**

The same table as a picture (`[*]` marks the start and the finish):

```mermaid
stateDiagram-v2
    [*] --> waiting
    waiting --> received: request_received
    received --> checked: order_found
    received --> denied: order_missing
    checked --> approved: refund_approved
    checked --> denied: refund_denied
    approved --> paid: refund_paid
    approved --> approved: payment_failed
    paid --> closed: case_closed
    denied --> closed: case_closed
    closed --> [*]
```

**A common mistake:** "A state machine is just a flowchart, so any step may follow any step." The drawings do look alike. A flowchart is often read as *the usual path*. A state machine is read as *the only paths*. No arrow leads from `checked` to `paid`, so that move is illegal, however sensible it may seem to the program or the AI model.

#### Terminal and rejecting outcomes

A **terminal state** is a state where the job is properly finished. Here that is `closed`.

Checking a list of events gives one of three outcomes:

| Outcome | Meaning |
| --- | --- |
| **accepted** | Every move was legal, and the run ended in a terminal state. |
| **illegal** (rejected) | Some event had no entry for the current state. Stop there and report it. |
| **incomplete** (rejected) | Every move was legal, but the events ran out before a terminal state. |

Why stop at the first illegal event? The table has no next state for it. Any judgment about later events would rest on a guess.

#### Worked trace by hand

Start in `waiting`. For each event, find the row matching *current state* and *event*.

| # | State before | Event | Row found? | State after |
| --- | --- | --- | --- | --- |
| 1 | `waiting` | `request_received` | yes | `received` |
| 2 | `received` | `order_found` | yes | `checked` |
| 3 | `checked` | `refund_paid` | **no** | rejected |

Outcome: **illegal at event 3**, `refund_paid`, while in state `checked`.

#### Turning the table into code

Use a dictionary of dictionaries. The outer key is the current state. The inner dictionary maps each legal event to the next state.

```python
TABLE = {
    "waiting":  {"request_received": "received"},
    "received": {"order_found": "checked",
                 "order_missing": "denied"},
    "checked":  {"refund_approved": "approved",
                 "refund_denied": "denied"},
    "approved": {"refund_paid": "paid",
                 "payment_failed": "approved"},
    "paid":     {"case_closed": "closed"},
    "denied":   {"case_closed": "closed"},
    "closed":   {},                      # a row with no moves out
}

TERMINAL = ["closed"]

def check_run(events):
    state = "waiting"                    # every run starts here
    for i in range(len(events)):         # i counts 0, 1, 2, ...
        event = events[i]
        moves = TABLE[state]             # legal moves from here only
        if event not in moves:           # no entry means forbidden
            return {"outcome": "illegal", "position": i + 1,
                    "event": event, "state": state}
        state = moves[event]             # advance only after the check

    if state in TERMINAL:                # reached only if all were legal
        return {"outcome": "accepted", "state": state}
    return {"outcome": "incomplete", "state": state}
```

Why each part is there:

- **`moves = TABLE[state]`** narrows the question to what is legal *now*.
- **`return` inside the loop** stops at the first illegal event.
- **`i + 1`** gives the position as a person counts, starting from 1.
- **The final `if`** catches a run that obeyed the rules but stopped halfway.

Three runs:

```python
print(check_run(["request_received", "order_found", "refund_paid",
                 "refund_approved", "refund_paid", "case_closed"]))
print(check_run(["request_received", "order_missing", "case_closed"]))
print(check_run(["request_received", "order_found",
                 "refund_approved", "refund_paid"]))
```

```text
{'outcome': 'illegal', 'position': 3, 'event': 'refund_paid', 'state': 'checked'}
{'outcome': 'accepted', 'state': 'closed'}
{'outcome': 'incomplete', 'state': 'paid'}
```

#### Check before you act

`check_run` inspects a list **afterwards**. It can tell you the money left early, but it cannot bring the money back. To prevent the mistake, consult the same table **before** the side effect:

```python
state = "checked"                        # not approved yet

if "refund_paid" in TABLE[state]:
    pay_refund()                         # your payment function
    state = TABLE[state]["refund_paid"]  # record that it happened
else:
    print("refused: cannot pay in state " + state)
```

This prints `refused: cannot pay in state checked`, and `pay_refund` never runs. The AI model may *ask* for any step. Your code decides whether that step happens.

### Faded Example

A newsletter tool follows these rules:

- A newsletter starts in `draft` and can be submitted for review.
- A reviewer either approves it or sends it back to `draft`.
- Only an approved newsletter can be sent.
- If the mail service replies that nothing was sent, it stays approved.
- Once sent, nothing more may happen.

> [!question] Fill the five blanks  
> Copy this into a file, replace each `____`, and run it.
>
> 
>
```python
TABLE = {
    "draft":     {"submit": "in_review"},
    "in_review": {"approve": "approved",
                  "send_back": ____},        # (1)
    "approved":  {"send_ok": "sent",
                  "send_failed": ____},      # (2)
    "sent":      ____,                       # (3)
}
TERMINAL = ["sent"]

def check_run(events):
    state = "draft"
    for i in range(len(events)):
        event = events[i]
        if ____:                             # (4)
            return {"outcome": "illegal", "position": i + 1,
                    "event": event, "state": state}
        state = ____                         # (5)
    if state in TERMINAL:
        return {"outcome": "accepted", "state": state}
    return {"outcome": "incomplete", "state": state}
```
>
> Before running it, predict the result for `["submit", "send_back", "send_ok"]`.

> [!check]- Answer & Why
>
> 1. `"draft"`: sending it back means it must be submitted and reviewed again.
> 2. `"approved"`: nothing was sent, so the job has not moved.
> 3. `{}`: `sent` needs a row with no moves. If you leave the row out, any event arriving after `sent` makes `TABLE[state]` raise a `KeyError` (missing key) instead of returning a clear rejection.
> 4. `event not in TABLE[state]`: look only at the moves legal from the current state.
> 5. `TABLE[state][event]`: the first lookup picks the row, the second picks the next state.
>
> Result: **illegal**, position **3**, event `send_ok`, state `draft`. An approval never happened, so sending is not allowed.

### Boundary Conditions & Failure Modes

#### The table checks order, not contents

`refund_paid` in state `approved` is legal whether the amount is 90 or 9,000. Check the data separately, for example with your recursive schema walk and its error path, plus business rules such as "not more than the order total". An action should run only if **both** the move and the data pass.

#### A self-loop has no limit

A **self-loop** is an arrow from a state back to itself, like `payment_failed`. A run with 500 failed payments never produces an illegal move. A script that keeps trying could spend time and money indefinitely.

The table limits *which* moves happen, not *how many*. Add a counter, or add states that record the count (see the Exit Check).

#### The state can be lost or shared

- If the script restarts and `state` goes back to `waiting`, it forgets that payment happened. Save the state in a database row.
- If two copies of the script read `approved` at the same moment, both may pay. The table alone does not stop this. The database update that claims the job must let only one copy succeed, for instance by changing the row only if it still says `approved`, *before* paying. That calls for an extra state such as `paying`.

#### The table can have typos

If a next state is misspelled, such as `"aproved"`, the code fails later. Check the table when the script starts:

```python
for state in TABLE:
    for event in TABLE[state]:
        if TABLE[state][event] not in TABLE:
            print("missing row: " + TABLE[state][event])
```

This finds next states that have no row. It cannot tell whether an arrow points to the *wrong* real state.

#### When a plain table fits badly

- **Order unknown in advance.** In open-ended research, the next useful step may depend on what was just found. You can give the model more freedom there, while still guarding actions that change things.
- **Many independent checkboxes.** Ten tasks that can be done in any order need $2^{10} = 1024$ states to record which are done. Ten true/false variables are simpler.
- **Unlimited counting.** A fixed set of states cannot keep an exact count with no upper limit. The next unit introduces a notation for rules that nest.

#### Three shortcuts that do not replace the table

| Shortcut | Why it is not enough |
| --- | --- |
| "Let the model loop and pick any step. It is more capable than a fixed path." | Freedom helps when the path is unknown. When the legal order is known, freedom only adds ways to break it. |
| "Ask the model to double-check itself." | With no outside fact to check against, the second answer can be wrong too. The table is a check outside the model. |
| "Use several AI models playing clerk, reviewer and cashier. It is simpler." | Their messages still need order rules, and now there are more parts to coordinate. Start with one table. |

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and write your code in an empty file.

> [!question] Problem 1: account deletion  
> Rules:
>
| Current state | Legal event | Next state |
| --- | --- | --- |
| `open` (start) | `delete_requested` | `requested` |
| `requested` | `identity_confirmed` | `confirmed` |
| `requested` | `identity_failed` | `open` |
| `confirmed` | `data_erased` | `erased` |
| `confirmed` | `user_cancelled` | `open` |
| `erased` | `email_sent` | `done` |
>
> Only `done` is terminal.
>
> **(a)** Write `TABLE`, `TERMINAL` and `check_run` from memory.
>
> **(b)** Predict the outcome of each run, then test your code.
>
> - A: `delete_requested, identity_failed, data_erased`
> - B: `delete_requested, identity_confirmed, data_erased`
> - C: `delete_requested, identity_confirmed, user_cancelled`
> - D: `delete_requested, identity_confirmed, data_erased, email_sent, data_erased`

> [!check]- Answer & Why
>
> 
>
```python
TABLE = {
    "open":      {"delete_requested": "requested"},
    "requested": {"identity_confirmed": "confirmed",
                  "identity_failed": "open"},
    "confirmed": {"data_erased": "erased",
                  "user_cancelled": "open"},
    "erased":    {"email_sent": "done"},
    "done":      {},
}
TERMINAL = ["done"]

def check_run(events):
    state = "open"
    for i in range(len(events)):
        event = events[i]
        if event not in TABLE[state]:
            return {"outcome": "illegal", "position": i + 1,
                    "event": event, "state": state}
        state = TABLE[state][event]
    if state in TERMINAL:
        return {"outcome": "accepted", "state": state}
    return {"outcome": "incomplete", "state": state}
```
>
> - **A: illegal** at position 3, `data_erased`, in state `open`. The identity check failed, so erasing is forbidden.
> - **B: incomplete** in `erased`. The data is gone but the user was not told.
> - **C: incomplete** in `open`. All moves were legal, but `open` is not terminal.
> - **D: illegal** at position 5, `data_erased`, in state `done`. A finished job accepts nothing more.
>
> About C: if a cancellation should count as finished, send it to a new terminal state, `cancelled`. Making `open` terminal would also accept an empty list, where nothing happened at all.

> [!question] Problem 2 (transfer): a booking with two card attempts  
> A hotel booking starts on hold. The card may be charged. A successful charge finishes the booking. After a first decline, one more attempt is allowed. After a second decline, the only legal event is `cancel`, which finishes the booking. Use the events `charge_ok`, `charge_declined` and `cancel`.
>
> **(a)** Design `TABLE` and `TERMINAL` **without any counter variable**.
>
> **(b)** What is the outcome of `charge_declined, charge_declined, charge_ok`?
>
> **(c)** After two declines, the AI model asks for a third charge. It says it has re-checked and is certain this is fine. What should your code do before calling the card service, and why?

> [!check]- Answer & Why  
> **(a)** Let the state name record the count:
>
> 
>
```python
TABLE = {
    "held":           {"charge_ok": "paid",
                       "charge_declined": "declined_once"},
    "declined_once":  {"charge_ok": "paid",
                       "charge_declined": "declined_twice"},
    "declined_twice": {"cancel": "cancelled"},
    "paid":           {},
    "cancelled":      {},
}
TERMINAL = ["paid", "cancelled"]
```
>
> A self-loop on `held` would allow unlimited declines. Separate states make the limit part of the table. This rule asks for cancelling only after two declines, so `cancel` appears only there.
>
> **(b) Illegal** at position 3, `charge_ok`, in state `declined_twice`. The start state in `check_run` must be `"held"`.
>
> **(c)** Refuse the charge. Before any attempt, the code checks that the current state allows a charge result:
>
> 
>
```python
if "charge_ok" in TABLE[state]:
    ...  # only here may the card service be called
else:
    print("refused in state " + state)
```
>
> In `declined_twice` there is no such entry. The model's certainty is not an input to the table, so it cannot open a move.

### Retention Anchors

**Decision triggers**

- "This must happen before that" means you should write a transition table.
- A step moves money, deletes data or sends a message: check the table **before** running it.
- "At most N attempts" means counted states or a counter.

**Invariants** (things that must always hold)

- A move not listed is forbidden.
- The state changes only through a listed move.
- Every next state has its own row, even if that row is `{}`.
- Accepted means **all moves legal and** ended in a terminal state.
- Report the first illegal event, with its position and the current state.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Checking only that each step name exists | Check the name *against the current state*. |
| Treating "no illegal move" as success | Also check for a terminal state. |
| Checking only after the run | Also check before each side effect. |
| Assuming a legal move has correct data | Validate the contents separately. |
| Assuming the table bounds the run | Self-loops and cycles need their own limit. |
