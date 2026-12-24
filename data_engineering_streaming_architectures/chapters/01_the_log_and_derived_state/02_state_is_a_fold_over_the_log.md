## State Is a Fold over the Log

### Advance Organizer

In the last unit you built an **append-only log**: new records go only at the end, and each has an **offset**, its position number (we start at 0). Earlier, you saw that a **write-ahead log** records a change durably before the data files are updated, so that crash recovery can finish **atomic** (all-or-nothing) changes.

This unit answers the next question: **if you have the log, what is the table?**

| Step on the map | Question it answers |
| --- | --- |
| Append-only log (done) | What happened, and in what order? |
| **State from the log (this unit)** | What is true now, and can I recompute it? |
| Safe repeats (next) | What if the same request lands twice? |

The problem it solves: tables get damaged, code has bugs, and people need new summaries of old activity. If a table can be recomputed from the log, you can repair all three.

An **event** here means one record in the log saying that something happened or was requested. **State** means what you currently hold as a result, such as each account's balance.

> [!question] Entry Prediction  
> A log holds two events for Ana: offset 0 says "deposit 100", and offset 1 says "withdraw 30". A table shows her balance as 70.
>
> 1. Someone deletes the table. Can you get the 70 back?
> 2. Now suppose the program also charges a fee of 2 if **today** is a weekend. It first ran on Friday. You rebuild the table on Saturday from the same log. Do you get the same number?
>
> Write down both answers before opening.

> [!check]- Answer & Why
>
> 1. **Yes.** Start with nothing, add 100, subtract 30, and you have 70. The log held everything the calculation needed.
> 2. **No.** Friday gives 70 and Saturday gives 68. The log did not change, but the program also used something that is *not in the log*: today's date.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: rebuild balances by hand

A `withdraw` record is a **request**. The rule decides whether it goes through.

- A deposit adds the amount.
- A withdrawal subtracts the amount only if the balance covers it. Otherwise nothing changes.
- An account not seen before has balance 0.

Start with no balances and take one event at a time, in offset order.

| Offset | Event | Ana | Ben | Why |
| --- | --- | --- | --- | --- |
| start | none | 0 | 0 | Nothing has happened |
| 0 | Ana deposit 100 | **100** | 0 | 0 + 100 |
| 1 | Ben deposit 50 | 100 | **50** | 0 + 50 |
| 2 | Ana withdraw 30 | **70** | 50 | 100 covers 30 |
| 3 | Ben deposit 20 | 70 | **70** | 50 + 20 |
| 4 | Ana withdraw 90 | 70 | 70 | 70 does not cover 90, so rejected |

Each row needs only two things: **the row above it** and **the current event**.

#### The same thing in code

This is your accumulator loop, where the accumulator is a dictionary of balances. Save it as `replay.py`.

```python
LOG = [
    {"account": "ana", "kind": "deposit",  "amount": 100},  # offset 0
    {"account": "ben", "kind": "deposit",  "amount": 50},   # offset 1
    {"account": "ana", "kind": "withdraw", "amount": 30},   # offset 2
    {"account": "ben", "kind": "deposit",  "amount": 20},   # offset 3
    {"account": "ana", "kind": "withdraw", "amount": 90},   # offset 4
]

def apply(balances, event):
    name = event["account"]
    old = balances.get(name, 0)          # 0 if the name is not there yet
    if event["kind"] == "deposit":
        balances[name] = old + event["amount"]
    elif old >= event["amount"]:         # a withdrawal that is covered
        balances[name] = old - event["amount"]
    return balances

def replay(log):
    balances = {}                        # a fresh start every time
    for event in log:                    # offset order
        balances = apply(balances, event)
    return balances

print(replay(LOG))
print(replay(LOG) == replay(LOG))
```

Run `python3 replay.py`. You should see:

```text
{'ana': 70, 'ben': 70}
True
```

#### Representational: the shape of the computation

```mermaid
flowchart LR
    S0["Starting state: empty"] --> F["apply: the rule"]
    L["Log: events in offset order"] -->|"one event at a time"| F
    F --> S["State so far"]
    S -->|"input to the next step"| F
    F --> R["After the last event: balances table"]
```

#### Abstract: name the parts

A **fold** is the name for this pattern: begin with a starting value, combine it with one item at a time, and carry the result forward.

Call the starting state $S_0$, the event at offset $i$ $e_i$, and the rule $f$. Then:

$$
S_{i+1} = f(S_i,\ e_i)
$$

In words: the next state comes from applying the rule to the current state and the current event.

Three terms to keep:

- **Derived state** is state that can be computed from other data by a rule. Here the balances are derived from the log.
- **Replay** is computing it again: begin at $S_0$ and apply the logged events in offset order.
- **Deterministic processing** means the rule's result depends only on the inputs you hand it, here the state and the event. Same inputs, same result, on any run, on any day, on any machine.

#### Faded example: you finish it

> [!question] Fill the blanks  
> Same rule, new log. A new kind, `fee`, always subtracts its amount.
>
| Offset | Event | Cy |
| --- | --- | --- |
| 0 | deposit 40 | 40 |
| 1 | withdraw 50 | ____ |
| 2 | deposit 30 | ____ |
| 3 | withdraw 50 | ____ |
| 4 | fee 5 | ____ |
>
> Then complete the new branch. It must go **above** the `elif old >= ...` line:
>
> 
>
```python
    elif event["kind"] == "fee":
        balances[name] = ____________
```

> [!check]- Answer & Why  
> The balances are **40, 70, 20, 15**.
>
> - Offset 1 is rejected because 40 does not cover 50. A rejected request stays in the log but leaves the state unchanged.
> - Offset 3 asks for the same 50 and now succeeds, because the state it meets is different.
>
> The line is `balances[name] = old - event["amount"]`. It goes above the withdrawal branch because Python takes the first branch that matches. Placed below, a covered fee would be handled as a withdrawal, and an uncovered fee would reach your branch: it would work only by accident of the two doing the same arithmetic.

---

### First-Principles Mechanism & Misconceptions

#### Why replay reproduces the state

Compare two replays step by step.

1. Both begin with the same $S_0$.
2. Both read the same event $e_0$. A deterministic rule given the same two inputs returns the same $S_1$.
3. Now both hold the same $S_1$ and read the same $e_1$, so they get the same $S_2$.
4. This repeats to the end of the log.

So two replays **must agree** when they share the starting state, the events, the order, and a deterministic rule. If any of these differs, the guarantee is gone.

The arrow also runs only one way. The log `deposit 70` and the log `deposit 100, withdraw 30` both produce a balance of 70. From the log you can compute the balance. From the balance you cannot tell which log produced it.

#### Misconception 1: "The table is the truth and the log is only a backup"

> [!question] Predict  
> Balances are rebuilt from the log every night. A support worker gives Ana 30 units of goodwill by editing the table:
>
> 
>
```sql
UPDATE balances SET balance = 100 WHERE account = 'ana';
```
>
> No event is appended. What is Ana's balance after tonight's rebuild?

> [!check]- Answer & Why  
> **70.** The rebuild starts from empty and reads only the log. The log has no record of the gift, so the edit is silently lost.
>
> **Repair:** append an event, `{"account": "ana", "kind": "deposit", "amount": 30}`, and let the rule update the table. The gift now survives every rebuild, and there is a record that it happened.

In a log-first design, **the log is the source of truth and the table is a convenient computed answer**. You keep the table because reading one row is faster than replaying every event.

**Boundary conditions.** This holds only if:

- **Every change enters the log first.** If an application updates a table directly and logs nothing, that table really is the only copy of the truth.
- **You still have the history.** You need every event from the start, or a trusted saved state plus every event after it. Postgres removes or reuses old write-ahead log files once it no longer needs them, so its log alone cannot normally rebuild a whole database.

A useful consequence: if the rule had a bug, fix the code and replay to get a corrected table. The new result differs from the old one because the rule changed, which is what you wanted.

#### Misconception 2: "Same events means same result, whatever the code reads"

> [!question] Predict  
> Each accepted withdrawal now costs 2 on weekends. (`weekday()` returns 0 for Monday through 6 for Sunday.)
>
> 
>
```python
from datetime import datetime, timezone

def apply(balances, event):
    name = event["account"]
    old = balances.get(name, 0)
    if event["kind"] == "deposit":
        balances[name] = old + event["amount"]
    elif old >= event["amount"]:
        weekend = datetime.now(timezone.utc).weekday() >= 5
        fee = 2 if weekend else 0
        balances[name] = old - event["amount"] - fee
    return balances
```
>
> Add one event to the log: offset 5, Ana withdraw 70. What is Ana's balance if you replay on Friday? On Saturday?

> [!check]- Answer & Why
>
| Offset | Ana's request | Friday | Saturday |
| --- | --- | --- | --- |
| 0 | deposit 100 | 100 | 100 |
| 2 | withdraw 30 | 70 | **68** |
| 4 | withdraw 90 | 70 (rejected) | 68 (rejected) |
| 5 | withdraw 70 | **0** (accepted) | **68** (rejected) |
>
> A difference of 2 flips a later decision and becomes a difference of 68. Divergence does not stay small, because every step builds on the one before.

The clock is a **hidden input**: it affects the result but is not stored in the log.

```mermaid
flowchart LR
    E["Logged event"] --> F["apply"]
    S["State so far"] --> F
    F --> N["Next state"]
    C["Clock or machine time zone"] -.->|"hidden input"| F
    R["Random number"] -.->|"hidden input"| F
    X["Table that someone can UPDATE"] -.->|"hidden input"| F
```

**Repair: turn the hidden input into recorded data.** Read the clock once, when the request is first appended, and store the answer in the event.

> [!question] Faded repair  
> The Friday event is now stored as `{"account": "ana", "kind": "withdraw", "amount": 30, "fee": 0}`. Every withdrawal carries its `fee`. Which single line replaces the two lines that compute `weekend` and `fee`?

> [!check]- Answer & Why  
> `fee = event["fee"]`
>
> The rule now uses only the state and the event. A replay on Saturday reads the 0 recorded on Friday. The clock was still consulted, but only once, and its answer became part of history.

#### Try it: watch two replays disagree

```python
import random

LOG = [{"amount": 100}, {"amount": 50}]

def replay(log):
    total = 0
    for event in log:
        total = total + event["amount"] + random.randint(0, 1000)
    return total

print(replay(LOG), replay(LOG))
```

The two numbers will usually differ, though nothing in `LOG` changed.

Note the wording: hidden inputs mean replays **can** diverge, not that they always will. Two weekday runs of the weekend-fee rule agree by luck. **One matching pair of runs does not prove determinism.** Read the rule and list everything it uses.

---

### Contrasting Cases

| Case | What happens on replay | Why |
| --- | --- | --- |
| Fee is a fixed `FEE = 2` written in the code | Agrees | Same code, same value |
| Rule uses `event["rate"]` | Agrees | The rate used is stored in history |
| Rule looks up today's rate in a `rates` table | Can diverge | Someone may have updated the table |
| Rule draws a random bonus while replaying | Can diverge | A new draw each run |
| Rule reads the bonus saved in the event | Agrees | The draw happened once |

#### Deterministic does not mean order-free

Use the balance rule on the same two events:

| Order | Steps | Result |
| --- | --- | --- |
| deposit 50, then withdraw 40 | 0 → 50 → 10 | **10** |
| withdraw 40, then deposit 50 | 0 → 0 (rejected) → 50 | **50** |

The rule is deterministic in both rows. The input **order** differs. Offsets matter because they fix one order for every replay.

#### Non-example: this is not a replay

Suppose you run the five original events **on top of** the existing table `{ana: 70, ben: 70}`. You get `{ana: 50, ben: 140}`. Deposits are counted again, and the rejected 90 now goes through. A replay begins at $S_0$, so clear the old result or build into a new empty table.

#### Two limits

- **Deterministic is not the same as correct.** A buggy rule gives the same wrong answer every time. A request that was accidentally appended twice is also counted twice every time.
- **Replay repeats whatever the rule does.** If the rule sends an email, rebuilding the table sends it again. Keep outside actions out of a rule you intend to replay.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Recall the mechanism  
> What makes balances *derived* state? What must two replays share to be guaranteed to agree?

> [!check]- Answer & Why  
> Balances are derived because a rule can compute them from the log. Two replays must share the **starting state**, the **events**, their **order**, and a **deterministic rule** (the same code, using only its given inputs).
>
> The reason is step-by-step: equal states plus equal events give equal next states, all the way to the end.

> [!question] 2. Discriminate  
> Which rules are guaranteed to give the same totals on any replay?
>
> - A. Add `event["amount"] * 2`.
> - B. Add `event["amount"]` times a discount looked up in a table that is updated weekly.
> - C. Each event holds a UTC instant. Convert it to a date using **the machine's local time zone**, then add the amount to that date's total.
> - D. Add `event["amount"] + event["bonus"]`, where the bonus was chosen at random before the event was appended.

> [!check]- Answer & Why  
> **A and D.**
>
> - B reads changeable external data.
> - C has a hidden input even though the instant is stored: 23:30 UTC on 31 December is already 1 January at UTC+8. Two machines can file the same event under different dates. Naming one fixed time zone in the rule removes the machine dependence.
> - D involves randomness, but the draw is over. Replay only reads the saved number.

> [!question] 3. Transfer: a parking garage
>
> 
>
```python
def apply(cars, event):
    capacity = read_capacity_from_settings_table()
    if event["kind"] == "enter" and cars < capacity:
        return cars + 1
    if event["kind"] == "leave":
        return cars - 1
    return cars
```
>
> Log: `enter, enter, enter, leave, enter`. Start with 0 cars.
>
> 1. Trace the replay when the table says capacity 2.
> 2. An admin updates capacity to 5. Trace the replay again.
> 3. Write the replacement for the faulty line, and say what must change about the events.

> [!check]- Answer & Why
>
> 1. Capacity 2: **1, 2, 2** (rejected)**, 1, 2**. Final state is 2.
> 2. Capacity 5: **1, 2, 3, 2, 3**. Final state is 3. The replay now claims a car got in when it was actually turned away.
> 3. `capacity = event["capacity"]`, with each `enter` event storing the capacity in force when it was appended.
>
> If old events never recorded it, adding the line does not recover the past. You would need another trustworthy record of what the capacity was.

> [!question] 4. Spiral link: loops and crash recovery  
> (a) In an accumulator loop, which part is the state, which is the event, and which is the rule?
>
> (b) A database has durably logged a committed transfer, then crashes before updating its data files. Using today's ideas, why can it recover? How does this differ from your `replay.py`?

> [!check]- Answer & Why  
> (a) The **accumulator** is the state, the **loop item** is the event, and the **loop body** is the rule.
>
> (b) The data files can be derived from what came before plus the log, so recovery replays the logged changes and both sides of the transfer appear. The difference: `replay.py` starts empty and reads business events such as "withdraw 30". A database such as Postgres starts from data files already on disk and replays lower-level records of changes to those files.

---

### Retention Anchors

**Primitives**

- **Derived state:** computable from the log by a rule.
- **Replay:** start at $S_0$ and apply events in offset order.
- **Deterministic processing:** the result depends only on the given state and event.

**Causal edges**

- Same start, events, order and deterministic rule → same state.
- Hidden input (clock, time zone, randomness, changeable data) → replays **can** diverge.
- Record the value in the event → the hidden input becomes fixed history.
- Table edited without an event → the edit is lost on rebuild.

**Refuted**

- ~~"The table is the truth and the log is just a backup."~~ In a log-first design, the table is computed from the log.
- ~~"Same events always give the same result."~~ Only if the rule reads nothing that can change, and the order is the same.

**Carry forward:** replay faithfully counts every event in the log. Next comes the question of what to do when a retry puts the same request there twice.
