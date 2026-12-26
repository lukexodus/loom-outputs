## Partial Failure: Journals and Compensation

### Advance Organizer

**Goal.** Your workflow makes several writes, and the program dies partway through. You will read a record of what it was doing and decide whether to **resume** (carry on), **compensate** (cancel out earlier effects) or **escalate** (hand the run to a person).

**Refreshers.**

- **Finite-state orchestration:** your code, not the model, holds the current state and allows only listed transitions, ending in success, failure or needs-human.
- **Closing the check-then-write gap:** a unique constraint and a transaction let the database itself refuse a second claim on the same key.

**Four plain terms.**

- A **crash** is the program stopping suddenly, before it can clean up.
- To **commit** a database transaction is to make its changes permanent.
- A **rollback** discards the changes of a transaction that has not committed.
- **Durable** means the data survives a crash.

**When this applies.** Use it when one task makes two or more writes that a single database transaction cannot cover, such as a payment service, a courier service and an email service.

---

> [!question] Entry Prediction  
> An agent runs this. Every line between `BEGIN` and `ROLLBACK` sits inside one database transaction.
>
> 
>
```text
01  BEGIN
02  insert order row          -> ok
03  charge_card(2400 cents)   -> ok, payment pay_81
04  book_courier(...)         -> error: address not served
05  ROLLBACK
06  (loop retries the whole task)
07  BEGIN
08  insert order row          -> ok
09  charge_card(2400 cents)   -> ok, payment pay_82
```
>
> After line 05, what still exists? After line 09, how many times has the customer paid?

> [!check]- Answer & Why  
> After line 05 the order row is gone, but **payment `pay_81` still exists**. After line 09 the customer has paid **twice**.
>
> The rollback is an instruction to *your* database about *your* uncommitted changes. The payment service is a separate system with its own records, and nothing on line 05 sends it a message. Line 05 also removed your only stored sign that an order had been attempted.

**The wrong belief to drop:** "A rollback undoes everything the transaction did." It is tempting because the calls are written *inside* the transaction in your code. Position in your code does not extend the database's reach.

| Effect | Does your rollback undo it? |
| --- | --- |
| Row inserted or updated in your database, not yet committed | Yes |
| Payment taken by a payment service | No |
| Email or text message sent | No |
| Booking made with a courier service | No |

---

### Conceptual Why + Worked Example

#### Idea 1: write down the intent before you act

A **durable action journal** is a database table with one row per external action. You use it in three moves:

1. Insert a row saying "I am about to do this" (the **intent**), and commit.
2. Make the call.
3. Update the row with what came back (the **outcome**), and commit.

The order matters. If you write only after the call, a crash in between leaves a real payment and no record of it.

```mermaid
sequenceDiagram
    participant C as Your code
    participant J as Journal in your database
    participant S as Payment service
    Note over C: crash point A
    C->>J: insert intent and commit
    Note over C: crash point B
    C->>S: charge with key and arguments
    S-->>C: payment id
    Note over C: crash point C
    C->>J: mark done and commit
    Note over C: crash point D
```

| Crash point | Journal shows | What happened outside | Correct move |
| --- | --- | --- | --- |
| A | no row | nothing | write the intent, then call |
| B | intent only | nothing | send it |
| C | intent only | **the charge happened** | send again with the same key |
| D | done | the charge happened | go to the next step |

B and C look **identical** in the journal. An idempotency key makes one move correct for both. At B the service sees a new key and charges once. At C it recognizes the key and returns the stored result without charging again.

This is why each row stores the **key and the exact arguments**. On restart you reuse them. You never ask the model to produce them again, because it may produce something different.

#### Idea 2: cancel out with a new action

A **compensating action** is a new write that cancels out the business effect of an earlier one.

| Original action | Compensating action |
| --- | --- |
| reserve stock | release that reservation |
| charge card | refund that payment |
| book courier | cancel that booking |
| send email | none (a second email does not remove the first) |

Compensation does not erase history. The customer's statement shows a charge *and* a refund. A compensating action is an ordinary external write, so it needs its own journal row and its own key, and it can fail.

Compensate **newest first**, because later steps often depend on earlier ones. For example, cancel the courier before releasing the stock it was going to collect.

#### Idea 3: resume by reading, then deciding

To **resume after a crash** is to rebuild the run's state from the journal and continue with the correct transition. This is your finite-state orchestrator with its state stored on disk.

```mermaid
flowchart TD
    R[Read journal for this run] --> O{Any row still at intent?}
    O -- yes --> S{Is repeating it safe?}
    S -- yes --> RS[Resend same key and arguments]
    S -- no --> H[needs_human]
    O -- no --> T{Any failed step or undo row?}
    T -- no --> N{Planned step left?}
    N -- yes --> F[Do next step]
    N -- no --> OK[success]
    T -- yes --> X{Was an undo refused?}
    X -- yes --> H
    X -- no --> U{Completed step not yet undone?}
    U -- no --> FL[failure]
    U -- yes --> C{Does it have a compensator?}
    C -- yes --> CP[Compensate the newest one]
    C -- no --> H
    RS --> R
    F --> R
    CP --> R
```

Open intents are settled **first**. Until you settle one, you do not have the full list of things that may need compensating.

#### Worked example

The task is to reserve stock, charge, book a courier, then email. The script crashes right after the charge succeeds. After the restart, the courier refuses the address.

```python
import json, os, sqlite3

if os.path.exists("journal.db"):        # fresh start, for this demo only
    os.remove("journal.db")
# isolation_level=None: every statement commits at once
db = sqlite3.connect("journal.db", isolation_level=None)
db.row_factory = sqlite3.Row
db.execute("""CREATE TABLE journal (
    seq INTEGER PRIMARY KEY, run_id TEXT, step TEXT, direction TEXT,
    tool TEXT, idem_key TEXT UNIQUE, args TEXT, status TEXT, result TEXT)""")

PLAN = ["reserve", "charge", "courier", "email"]   # fixed, code-defined workflow
UNDO = {"reserve": "release", "charge": "refund", "courier": "cancel"}
NO_SAFE_REPEAT = set()      # tools where sending twice could act twice

# ---- stand-in for the outside services ----
seen = {}                   # the services' memory: key -> reply
effects = []                # every real change made outside
crash_on = "o1:charge:do"   # die once, just after the charge succeeds

class Crash(Exception):
    pass

def call_tool(tool, args, key):
    global crash_on
    if tool == "courier":                  # definite refusal: nothing changed
        return {"ok": False, "message": "address not served"}
    if key not in seen:                    # new key: act once and remember
        effects.append(tool)
        seen[key] = {"ok": True, "data": {tool + "_id": len(effects)}}
    if key == crash_on:
        crash_on = None
        raise Crash("died before saving the reply")
    return seen[key]

# ---- journal ----
def send(key, tool, args):
    reply = call_tool(tool, args, key)     # no reply: row stays 'intent'
    status = "done" if reply["ok"] else "failed"
    db.execute("UPDATE journal SET status=?, result=? WHERE idem_key=?",
               (status, json.dumps(reply), key))

def start(run_id, step, direction, tool, args):
    key = f"{run_id}:{step}:{direction}"   # stable across restarts
    db.execute(                            # committed BEFORE the call
        "INSERT INTO journal (run_id, step, direction, tool, idem_key, args, status)"
        " VALUES (?,?,?,?,?,?,'intent')",
        (run_id, step, direction, tool, key, json.dumps(args)))
    send(key, tool, args)

# ---- decision: reads rows, changes nothing ----
def next_action(rows):
    for r in rows:                         # 1. settle open intents first
        if r["status"] == "intent":
            if r["tool"] in NO_SAFE_REPEAT:
                return "needs_human", "cannot safely repeat " + r["tool"]
            return "resend", r

    done = {(r["step"], r["direction"]) for r in rows if r["status"] == "done"}
    turned_back = any(
        r["direction"] == "undo" or r["status"] == "failed" for r in rows)

    if turned_back:                        # 2. never go forward again
        if any(r["direction"] == "undo" and r["status"] == "failed" for r in rows):
            return "needs_human", "a compensating action was refused"
        for step in reversed(PLAN):        # newest first
            if (step, "do") in done and (step, "undo") not in done:
                if step not in UNDO:
                    return "needs_human", step + " has no compensator"
                return "compensate", step
        return "failure", "completed steps were compensated"

    for step in PLAN:                      # 3. otherwise carry on
        if (step, "do") not in done:
            return "forward", step
    return "success", "all steps done"

# ---- one driver for both first run and restart ----
def run(run_id, order, max_actions=12):    # step budget
    for _ in range(max_actions):
        rows = db.execute("SELECT * FROM journal WHERE run_id=? ORDER BY seq",
                          (run_id,)).fetchall()
        decision, detail = next_action(rows)
        try:
            if decision == "resend":
                send(detail["idem_key"], detail["tool"], json.loads(detail["args"]))
            elif decision == "forward":
                start(run_id, detail, "do", detail, order[detail])
            elif decision == "compensate":
                original = [r for r in rows
                            if r["step"] == detail and r["direction"] == "do"][0]
                # the undo needs the id that the original call returned
                start(run_id, detail, "undo", UNDO[detail],
                      json.loads(original["result"])["data"])
            else:
                return decision, detail
        except TimeoutError:               # retries used up; row stays 'intent'
            return "needs_human", "no reply"
    return "budget_exhausted", run_id

ORDER = {"reserve": {"sku": "MUG", "qty": 2}, "charge": {"cents": 2400},
         "courier": {"zone": "north"}, "email": {"to": "c17"}}

try:
    run("o1", ORDER)
except Crash as e:
    print("crashed:", e)
print(run("o1", ORDER))                    # the "restart"
print(effects)
```

Expected output:

```text
crashed: died before saving the reply
('failure', 'completed steps were compensated')
['reserve', 'charge', 'refund', 'release']
```

#### Reading the journal

At the moment of the crash:

| seq | step | direction | status |
| --- | --- | --- | --- |
| 1 | reserve | do | done |
| 2 | charge | do | **intent** |

After the restart finishes:

| seq | step | direction | status | Why this move |
| --- | --- | --- | --- | --- |
| 1 | reserve | do | done | already settled |
| 2 | charge | do | done | resent with the same key, so one charge |
| 3 | courier | do | **failed** | definite refusal, so the run turns back |
| 4 | charge | undo | done | newest completed step first |
| 5 | reserve | undo | done | then the older one |

Two details carry much of the safety:

- **Mark `failed` only when the reply says nothing changed.** A timeout does not say that, because the write may have succeeded and the reply been lost. Leave the row at `intent`.
- **Recovery is code, not model reflection.** Asking a model "did the charge go through?" adds no evidence. The journal and the key do.

---

### Faded Example

A new-employee workflow has the plan `["mailbox", "seat", "laptop", "welcome_email"]`. A "seat" is a paid software licence. Every tool here accepts idempotency keys. The process died, and run `emp9` has this journal:

| seq | step | direction | status | result |
| --- | --- | --- | --- | --- |
| 1 | mailbox | do | done | `mailbox_id: mb_7` |
| 2 | seat | do | done | `seat_id: s_3` |
| 3 | laptop | do | failed | out of stock, nothing ordered |
| 4 | seat | undo | intent | (empty) |

The function below finds the next step to compensate:

```python
def compensation_target(rows, plan):
    done = {(r["step"], r["direction"]) for r in rows if r["status"] == "done"}
    for step in ______:                  # blank 1
        if ______ and ______:            # blanks 2 and 3
            return step
    return None
```

> [!question] Fill the gaps
>
> 1. What is the very first action on restart? Give the key and the argument.
> 2. Fill blanks 1 to 3.
> 3. What happens after that first action succeeds, and which terminal state does the run reach?

> [!check]- Answer & Why
>
> 1. **Resend the seat cancellation** with key `emp9:seat:undo` and the stored argument `seat_id: s_3`. Row 4 is an open intent, and open intents come first. The cancellation may or may not have reached the service, and the same key is correct either way.
> 2. Blank 1 is `reversed(plan)`, so the newest step is handled first. Blank 2 is `(step, "do") in done`, so you only undo things that happened. Blank 3 is `(step, "undo") not in done`, so you do not undo them twice.
> 3. Compensate the mailbox with key `emp9:mailbox:undo` and argument `mailbox_id: mb_7`. The run then ends in **failure**, meaning it did not achieve the task but left no completed step standing. It does not retry the laptop, because a run that has turned back never goes forward. No welcome email is sent.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks | What to do |
| --- | --- | --- |
| Open intent on a tool with no key, where repeating acts again | Resending may duplicate the effect | Escalate to needs-human |
| The service forgets keys after a time limit | An old key now looks new | Check the service's documented limit, store a timestamp, and escalate intents older than the limit |
| A completed step has no compensator | You cannot cancel its effect | Escalate. When designing, place such steps **last** |
| A compensating action is refused | The effect is still standing | Escalate with the journal rows attached |
| The compensator restores an old value, such as "set stock to 40" | It can overwrite someone else's newer change | Undo your own change only, such as "release reservation r_5" |
| Intent row and call share one transaction | A crash discards the intent | Commit the intent separately, before the call |

**Your own database writes are the exception.** If a step only writes to the same database as the journal, put that write and the `done` mark in one transaction. They then commit together or not at all, so there is no gap between them.

**Something must notice the dead run.** Store the validated order durably before step 1. On startup, find runs with no recorded terminal state and call `run()` for each. The demo omits that extra table. With several workers, make sure only one claims each run.

**A journal is not a trace.** Your execution trace helps you understand a run afterwards (timings, token counts, where it first went wrong). The journal controls what the program does next, so its writes must be committed before the program proceeds.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: four crashed runs  
> The plan is `create_server`, then `charge`, then `send_sms`.
>
> - `create_server` is undone by `delete_server` and accepts keys.
> - `charge` is undone by `refund` and accepts keys.
> - `send_sms` has no compensator and accepts no key.
>
> The code always commits the intent before calling. For each journal, choose **resume**, **compensate** or **escalate**, and name the exact next action.
>
| Run | create_server | charge | send_sms |
| --- | --- | --- | --- |
| A | done | intent | no row |
| B | done | done | intent |
| C | done | failed (card declined, nothing taken) | no row |
| D | done | done | no row |

> [!check]- Answer & Why
>
> - **A: resume.** Resend `charge` with its stored key and arguments. The key prevents a second payment.
> - **B: escalate.** The text may already have gone, and there is no key to stop a second one. Do not refund or delete the server either: you have not settled whether the customer was told the service is ready.
> - **C: compensate.** Run `delete_server` using the server id from the first row's result, under a new journal row. Then end in failure. Do not refund, because no money was taken.
> - **D: resume.** Write the intent and send the text. Having no row proves no call was made, so even a tool without keys is safe to call here.
>
> B and D involve the same unsafe tool. The difference is whether an intent row exists.

> [!question] Problem 2: transfer to a new design  
> A teammate's agent grants temporary administrator access, and a later step removes it. The connection `db` has default settings, so `with db:` commits everything together at the end, or discards it all if the block does not finish.
>
> 
>
```python
with db:
    insert_intent(db, key)
    reply = grant_admin(user)      # external service
    mark_done(db, key, reply)
```
>
> 1. The process dies just after `grant_admin` succeeds. What does recovery see, and why is that dangerous here?
> 2. Fix the design.
> 3. `grant_admin` accepts no key, but it means "add this user to the admin group", and adding an existing member changes nothing. With your fix and an open intent, what should recovery do?

> [!check]- Answer & Why
>
> 1. Recovery sees **no row**, because the uncommitted intent was discarded. The user keeps administrator access and nothing records it, so no later step is likely to remove it.
> 2. Commit the intent in its own transaction, call the service **outside** any transaction, then commit the outcome in a second one.
>
> 
>
```python
with db:
    insert_intent(db, key)
reply = grant_admin(user)
with db:
    mark_done(db, key, reply)
```
>
> 3. **Resume by calling it again.** The operation is idempotent by its own meaning, so repeating it is safe without a key. The deciding question is "is repeating safe?", and a key is only one way to make it so.

---

### Retention Anchors

**Decision triggers**

| You see | You do |
| --- | --- |
| Intent with no outcome, repeat is safe | Resume with the same key and arguments |
| Intent with no outcome, repeat is not safe | Escalate |
| A step definitely failed | Compensate completed steps, newest first |
| A completed step cannot be compensated | Escalate |
| No open intent, no failure, steps remain | Resume with the next step |

**Invariants** (rules that must always hold)

- The intent is committed **before** the call.
- Keys and arguments are read from the journal on restart, never regenerated.
- A compensating action is journaled and keyed like any other write.
- A run that has turned back does not go forward again.

**Error traps**

- "Rollback will take care of it." It reaches only your database's uncommitted changes.
- "It timed out, so it failed." Silence is not a refusal.
- "Compensating means erasing." It is a second action, and both remain in the history.

This arrangement of steps paired with compensating actions is commonly called the **saga pattern**, a useful name to search for.
