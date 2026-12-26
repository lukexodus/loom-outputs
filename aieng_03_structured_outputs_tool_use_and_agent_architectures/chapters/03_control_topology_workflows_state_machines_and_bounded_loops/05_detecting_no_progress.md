## Detecting No Progress

### Advance Organizer

**Goal.** You will build a **stall detector**: code that notices a loop is no longer getting anywhere and ends the run early. You will also predict which kinds of looping it catches and which it misses.

**Refresher (budgets).** A budget is a ceiling, held in code, on steps, tokens, money, or time, and crossing it ends the run in the *budget-exhausted* state.

**When this applies.** Use it in a **model-driven loop**, where the model picks the next action each time. A code-defined workflow with no path back to an earlier step cannot circle, so it does not need one.

**Spiral link.** In Failure Trace 2, the Infinite Retry Loop, you saw that an unchanged request tends to repeat the mistake. An attempt cap limits retries of *one* step. Here you watch the *whole run*, including loops that move between several actions.

### A Failing Trace

A customer says parcel A-1042 has not arrived. The agent should read the order, read the shipment, and open a support ticket. The shipment record is missing, so `get_shipment` returns an empty reply and raises no error. The step budget is 20.

```plaintext
step  action                             observation
1     get_order    {order_id: A-1042}    order found
2     get_shipment {order_id: A-1042}    {}
3     get_shipment {order_id: A-1042}    {}
4     get_shipment {order_id: A-1042}    {}
...   (the model keeps proposing the same call)
```

> [!question] Entry Prediction  
> With the step budget as the only stop, how many shipment calls run, how does the run end, and what does that ending tell the person who reads it? Suppose the first model call reads 1,000 tokens and each later call reads 500 more than the one before. How many input tokens do 20 calls read?

> [!check]- Answer & Why  
> **19 shipment calls** run (steps 2 to 20), and the run ends as *budget-exhausted*.
>
> That label says only that the run hit a ceiling. It does not say whether the task was long, the shipment was missing, or the model was stuck.
>
> Input tokens: $20 \times 1000 + 500 \times (0 + 1 + \dots + 19) = 20000 + 500 \times 190 = 115000$.
>
> Stopping at the 4th call would have read $4 \times 1000 + 500 \times 6 = 7000$.

**The misconception to drop: "A step limit alone is adequate loop control."** A step limit guarantees that the run *ends*. It does not end it when the run stops being useful, and it does not say why. Lowering the limit does not fix this, because a small limit also cuts off long tasks that were going well.

### Conceptual Why + Worked Example

Two different questions reveal a stall.

#### Question 1: "Have I just done this?" (action fingerprint)

To compare actions cheaply, turn each one into a short label.

- A **hash** is a function that turns any text into a fixed-length string. The same text always gives the same string. Different text gives a different string, for all practical purposes.
- An **action fingerprint** is a hash of the tool name together with its arguments, written in a consistent order.

The order matters. `{"carrier": "LBC", "order_id": "A-1042"}` and `{"order_id": "A-1042", "carrier": "LBC"}` mean the same thing but are different text. Sorting the dictionary keys before hashing makes both produce one fingerprint.

With fingerprints in a list, you can check the end of the list for two patterns:

| Pattern | Name | Trigger used here | Why that many |
| --- | --- | --- | --- |
| A A A | **Repeated action** | 3 copies in a row | One retry can be reasonable; a third identical try is rarely useful |
| A B A B | **Alternating action** | the pair twice | Going back and forth once more adds nothing new |

These trigger counts are design choices, not laws.

#### Question 2: "Am I closer than before?" (progress measure)

A model can circle without ever repeating itself exactly, for instance by rewording a search each time. So you also need an **explicit progress measure**: a number, computed by code, that rises only when the task gets closer to done.

For the parcel task, count how many of these three facts have been recorded from tool results: `order`, `shipment`, `ticket_id`. The score runs from 0 to 3.

- **Compute it from recorded facts**, never from the model saying "making good progress".
- **Compare with the best score so far**, not the previous score. A score that goes 2, 1, 2 has risen since the last step but has achieved nothing new.
- **Patience** is the number of steps allowed without a new best. Here it is 4.

#### Where the two checks sit

```mermaid
flowchart TD
    A["Model proposes an action"] --> B{"Parse and validate"}
    B -->|rejected| K["Feed error back, count the attempt"]
    B -->|accepted| C["Fingerprint it, add to history"]
    C --> D{"Repeating pattern?"}
    D -->|"yes, do NOT run it"| H["needs-human"]
    D -->|no| E["Run the tool"]
    E --> F["Score the recorded facts"]
    F --> G{"Goal met?"}
    G -->|yes| S["success"]
    G -->|no| I{"Patience used up?"}
    I -->|yes| H
    I -->|no| J{"Budget left?"}
    K --> J
    J -->|yes| A
    J -->|no| X["budget-exhausted"]
```

The fingerprint check comes **before** the tool runs, so the triggering call never happens. The progress check comes **after**, because only a result can change the score. Fingerprint the *validated* arguments rather than the raw model text, so that spacing differences do not matter.

#### The complete program

A fixed list of proposals stands in for the model, so you can run this with no model at all.

```python
import hashlib
import json

STEP_BUDGET = 20
PATIENCE = 4                      # steps allowed without a new best score
RULES = [(1, 3), (2, 2)]          # (cycle length, copies that trigger)

def fingerprint(tool, args):
    call = {"tool": tool, "args": args}
    text = json.dumps(call, sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(text.encode("utf-8")).hexdigest()

def repeating_cycle(history):
    for length, copies in RULES:
        size = length * copies
        tail = history[-size:]    # the last `size` fingerprints
        if len(tail) == size and tail == tail[:length] * copies:
            return length
    return None

def score(facts):
    total = 0
    for name in ["order", "shipment", "ticket_id"]:
        if name in facts:
            total = total + 1
    return total

# Stand-ins for the real read tools. The shipment record is missing.
def get_order(args):
    return {"order": "found"}

def get_shipment(args):
    return {}                     # empty reply, no error raised

def search_shipments(args):
    return {}

TOOLS = {"get_order": get_order, "get_shipment": get_shipment,
         "search_shipments": search_shipments}

def run(proposals):
    facts = {}
    history = []
    best = 0
    idle = 0
    for step in range(1, STEP_BUDGET + 1):
        tool, args = proposals[step - 1]       # stands in for the model call
        mark = fingerprint(tool, args)
        history.append(mark)

        length = repeating_cycle(history)      # check 1: BEFORE running
        if length:
            print(step, tool, mark[:8], "NOT RUN")
            return "needs_human: cycle of length " + str(length)

        facts.update(TOOLS[tool](args))        # add what the tool returned

        current = score(facts)                 # check 2: AFTER running
        if current > best:
            best = current
            idle = 0
        else:
            idle = idle + 1
        print(step, tool, mark[:8], "score", current, "idle", idle)

        if current == 3:
            return "success"
        if idle >= PATIENCE:
            return "needs_human: no progress"
    return "budget_exhausted"

ORDER = ("get_order", {"order_id": "A-1042"})
SHIP = ("get_shipment", {"order_id": "A-1042"})

repeat = [ORDER] + [SHIP] * 19
alternate = [ORDER, SHIP] * 10
reworded = [ORDER]
for text in ["A-1042", "A1042", "order A-1042", "parcel A-1042"] * 5:
    reworded.append(("search_shipments", {"query": text}))

for name, proposals in [("repeat", repeat), ("alternate", alternate),
                        ("reworded", reworded)]:
    print("--", name)
    print(run(proposals))
```

#### Why each part is there

| Code | Causal reason |
| --- | --- |
| `sort_keys=True` | Same arguments in a different order give the same fingerprint |
| `hashlib.sha256` | Stays the same between runs, so saved traces can be compared. Python's built-in `hash()` of text can change from run to run |
| `tail[:length] * copies` | Takes the first `length` items of the tail and repeats them; if that rebuilds the tail, the tail is a cycle |
| `current > best` | Only a new high counts |
| Returned reason text | The person taking over learns *which* kind of stall happened |

#### What it prints

```plaintext
-- repeat
1 get_order 99e419ab score 1 idle 0
2 get_shipment 2c3fd838 score 1 idle 1
3 get_shipment 2c3fd838 score 1 idle 2
4 get_shipment 2c3fd838 NOT RUN
needs_human: cycle of length 1
-- alternate
1 get_order 99e419ab score 1 idle 0
2 get_shipment 2c3fd838 score 1 idle 1
3 get_order 99e419ab score 1 idle 2
4 get_shipment 2c3fd838 NOT RUN
needs_human: cycle of length 2
-- reworded
1 get_order 99e419ab score 1 idle 0
2 search_shipments 5f403938 score 1 idle 1
3 search_shipments 826b3cbe score 1 idle 2
4 search_shipments 66ff1ea8 score 1 idle 3
5 search_shipments 9e624aa8 score 1 idle 4
needs_human: no progress
```

In the third run every fingerprint differs, so check 1 never fires. The score stays at 1, so check 2 stops the run.

### Faded Example

A booking-cancellation agent must record three facts: `booking`, `policy`, and `refund_id`.

> [!question] Fill the five blanks, then predict the stop
>
> 
>
```python
text = json.dumps(call, ______, separators=(",", ":"))     # (1)

for length, copies in [(1, 3), (2, 2)]:
    size = ______                                          # (2)
    tail = history[-size:]
    if len(tail) == size and tail == ______:               # (3)
        return length

if ______:                                                 # (4)
    best = current
    idle = 0
else:
    ______                                                 # (5)
```
>
> Then, with patience 4, say at which step this run stops and why:
>
> 1. `get_booking` (records `booking`)
> 2. `get_policy` (records `policy`)
> 3. `find_refunds` (returns empty)
> 4. `get_policy` (same arguments as step 2)
> 5. `find_refunds` (same arguments as step 3)

> [!check]- Answer & Why
>
> 1. `sort_keys=True`: otherwise key order alone could hide a repeat.
> 2. `length * copies`: you need that many recent items to see all the copies.
> 3. `tail[:length] * copies`: the tail must equal its first block repeated.
> 4. `current > best`: a new best, not merely a change.
> 5. `idle = idle + 1`: without this, patience never runs out.
>
> **The stop:** step 5, **not run**, cycle of length 2. The history reads A B C B C, and its last four items are B C B C. The scores after steps 1 to 4 are 1, 2, 2, 2, so the idle count is only 2. The fingerprint check fired first. Note that the cycle did not have to start at step 1.

### Boundary Conditions & Failure Modes

#### What slips past which check

| Behavior | Fingerprint check | Progress check | Result |
| --- | --- | --- | --- |
| A A A | Catches | Would catch later | Early stop |
| A B A B | Catches | Would catch later | Early stop |
| A B C A B C | **Misses** (length 3) | Catches if score is flat | Stops after patience |
| A A B A A B | **Misses** | Catches if score is flat | Stops after patience |
| Reworded arguments | **Misses** | Catches if score is flat | Stops after patience |
| Measure keeps rising without nearing the goal | Misses if arguments vary | **Misses** | **Runs to budget** |

The last row is the dangerous one. A measure such as "number of searches made" rises on every step, so patience never runs out.

A measure with a fixed maximum behaves much better. With a top score of 3 and patience of 4, each new best must arrive within 4 steps, so no run can pass step $3 \times 4 = 12$. The budget is still needed, because tokens, money, or time can run out sooner, and your measure may have a bug.

#### Other ways it breaks

- **Changing fields in the arguments.** A timestamp or random request number makes every fingerprint unique. Leave such fields out before hashing, but only those you know do not change what the action means.
- **Equal meaning, different text.** `"A-1042"` and `"a-1042"` hash differently, as do `5` and `5.0`. Sorting keys does not repair this. Normalize values only where your system truly treats them as the same.
- **Legitimate waiting.** Checking "is the export ready?" five times is correct behavior that looks like a stall. Do the waiting in code *inside one tool call*, with its own deadline, so it counts as one step.
- **Writes.** The detector stops the third identical call, so the **second has already run**. If the call was `create_ticket`, you may now have two tickets. Preventing duplicate writes needs its own check inside the write path.
- **Patience too short.** A task that needs five reads before any fact is recorded will be stopped wrongly. Set patience from traces of runs that succeeded, or give the measure finer milestones.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: where does each run stop?  
> Settings: step budget 12, patience 4, cycle rules as above. Each letter is one distinct fingerprint. For each run, give the step, the rule that ends it, and whether that step's tool ran.
>
| Run | Proposals | Score after each step |
| --- | --- | --- |
| P | A B C B C B … | 1, 1, 2, 2, 2 … |
| Q | A B C D B C D … | 1, then 2 from step 2 on |
| R | A A B A A B … | 1 on every step |
| S | 12 different actions | 1, 2, 3 … 12 (never reaching the real goal) |

> [!check]- Answer & Why
>
> - **P:** step 5, cycle of length 2, **not run**. The last four items are B C B C.
> - **Q:** step 6, no progress, **ran**. The cycle B C D has length 3, so the fingerprint check cannot see it. The last new best was at step 2, and steps 3 to 6 make four idle steps.
> - **R:** step 5, no progress, **ran**. There are never three A's in a row and no pair repeats back to back. The only new best was at step 1.
> - **S:** step 12, budget-exhausted, **ran**. Nothing repeats and every step sets a new best, so neither check can fire. The fault is in the measure.

> [!question] Transfer: a code-fixing agent  
> An agent edits files until a project's 10 tests pass. It alternates between running the tests and editing, and every edit is different. The test results are 7, 8, 7, 8, …
>
> 
>
```plaintext
1 run_tests -> 7 pass     5 run_tests -> 7 pass
2 edit                    6 edit
3 run_tests -> 8 pass     7 run_tests -> 8 pass
4 edit                    8 edit
```
>
> Patience is 4. A teammate proposes "number of edits made" as the progress measure. What happens with that measure? Propose a better one, say when it stops the run, and say whether the fingerprint check helps.

> [!check]- Answer & Why  
> **Edits made** rises every second step no matter what the edits do. The idle count never gets past 1, so the run goes to the budget. It measures *activity*, not *closeness to the goal*.
>
> **Better:** the highest number of passing tests reported by the test runner. The new bests are 7 at step 1 and 8 at step 3. Steps 4, 5, 6, and 7 are idle, so the run stops **after step 7**. The 8 at step 7 only ties the best.
>
> **Fingerprint check:** it does not fire. The `run_tests` calls match, but the edits between them differ, so no block repeats.
>
> **Caveat:** if real fixes often need several edits before any new test passes, patience 4 would stop good runs. Check it against successful traces.

### Retention Anchors

**Decision triggers**

- The model chooses the next action: add a stall detector as well as budgets.
- About to run a tool: check the fingerprint history first.
- A tool has returned: recompute the score and update the idle count.

**Invariants**

- Fingerprint = hash of tool name plus consistently ordered, validated arguments.
- Progress is computed by code from recorded facts.
- Only a new best resets the idle count.
- The budget stays, even with both checks in place.

**Error traps**

| Trap | Correction |
| --- | --- |
| "A step limit is enough" | It bounds the run but neither stops a stall early nor names it |
| "Fingerprints catch all loops" | Longer cycles and reworded arguments slip past |
| "Any rising number is progress" | It must rise only when the goal gets closer |
| "The detector prevents duplicate writes" | The earlier copies have already run |

**Self-test sentence:** *Fingerprints ask "did I just do this?", the progress measure asks "am I closer?", and the budget asks "have I spent too much?"*
