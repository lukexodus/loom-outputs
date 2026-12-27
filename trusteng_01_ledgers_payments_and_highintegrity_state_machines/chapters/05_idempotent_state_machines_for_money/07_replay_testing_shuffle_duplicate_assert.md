## Replay Testing: Shuffle, Duplicate, Assert

### Advance Organizer

**Goal.** Write a small program that sends payment messages to your handler in many different orders, sends some of them twice, and checks after each one that money and status are still correct.

**A concrete problem first.** A customer pays 10,000 minor units, and later 3,000 is refunded. Your provider sends three webhook callbacks: `authorized`, `captured` and `refunded`. Your test sends them in that order, and it passes. But the order and number of arrivals are not under your control. A callback can arrive late, arrive early, or arrive again.

**Prerequisites.** We need these first, because the new test is built from them.

| You already know | One-sentence refresher | Its job here |
| --- | --- | --- |
| Executable invariant check | A rule written as a query that returns the rows breaking it, so an empty result means pass. | It is what the test checks. |
| Waiting states and late events | An early event waits, and a late event must not move the state backwards. | It defines correct handling. |
| Partial captures and refunds | Each refund is its own event, and the total refunded has a limit. | It gives us money that can be lost or doubled. |
| Durable inbox | Incoming events are saved in a table and marked done in the same transaction as their effect. | It is where the test feeds events in. |

**New plain words.** A **test driver** is a program that calls your code and checks what happened. A **delivery** is one arrival of one message. An **assert** is a line that stops with an error when a condition is false.

**When to use this.** Use it whenever outside messages change money or access rights.

**Assumptions for this unit.** Signature and time-window checks have already passed. There is one payment, one currency and no fee. Amounts are integers in minor units, never floating-point numbers. Balances are calculated from posting lines, so there is no editable `balance` column. ("Replay testing" here is a test method, not the security *replay time window*.)

---

> [!question] Entry Prediction  
> This handler passes a test that sends `authorized`, then `captured`.
>
> 
>
```python
if kind == "authorized":
    set_state("AUTHORIZED")
elif kind == "captured":
    post_capture_once()      # keyed on the capture's ID
    set_state("CAPTURED")
```
>
> Name an arrival order that leaves the system wrong. What exactly is wrong?

> [!check]- Answer & Why  
> `captured`, then `authorized`. The ledger says the money was captured, but the late `authorized` sets the state back to `AUTHORIZED`.
>
> The capture was protected against posting twice, but the authorization was never protected against arriving late. Those are two separate protections.

---

### Conceptual Why + Worked Example

#### First, write down what correct means

| Current state | `authorized` | `captured` | `refunded` |
| --- | --- | --- | --- |
| `PENDING` | move to `AUTHORIZED` | move to `CAPTURED`, post | wait |
| `AUTHORIZED` | already applied | move to `CAPTURED`, post | wait |
| `CAPTURED` | late, ignore | already applied | post refund once |

We treat a `captured` callback as proof that authorization happened, so `PENDING` may move straight to `CAPTURED`.

#### Idea 1: event-order permutation (shuffle)

A **permutation** is one possible ordering of the same items. Call the events A (authorized), C (captured) and R (refunded). Their orderings are:

`ACR · ARC · CAR · CRA · RAC · RCA`

That is $3 \times 2 \times 1 = 6$. An **event-order permutation** test runs the handler once for each ordering, each time on a fresh database.

The natural order `ACR` is only one of the six. **Testing the successful path in its natural order is not sufficient:** each of the three bugs in this unit passes `ACR`.

#### Idea 2: duplicate injection

**Duplicate injection** means deliberately adding an extra copy to the sequence. There are two kinds, and they test different defenses.

| Kind | Event ID | Business object ID | Example cause | Defense tested |
| --- | --- | --- | --- | --- |
| **Redelivery** | same | same | the same callback arrives again | inbox deduplication by event ID |
| **Twin** | new | same | your recovery sweeper reports a capture that the webhook also reports | posting keyed on the business fact |

#### Idea 3: per-step invariant assertion

A **per-step invariant assertion** runs every invariant after each committed step, not only at the end. Here is why, using the buggy handler and the sequence C, A, twin of C, R.

| Delivery | State afterwards | Capture entries | Check |
| --- | --- | --- | --- |
| 1. `captured` | `CAPTURED` | 1 | pass |
| 2. `authorized` (late) | `AUTHORIZED` | 1 | **fail** |
| 3. `captured` (twin) | `CAPTURED` | 1 | pass again |
| 4. `refunded` | `CAPTURED` | 1 | pass |

The twin at delivery 3 hides the damage. A check made only at the end passes this run. Yet between deliveries 2 and 3, any other code reading the state would see an uncaptured payment.

You therefore need two kinds of check:

- **Always-true invariants** must hold after every step.
- **End expectations** must hold only after everything has arrived, such as "the refund was recorded".

```mermaid
flowchart TD
    S["Pick one sequence: shuffled, maybe with a duplicate"] --> D["Create a fresh database"]
    D --> E["Deliver the next event"]
    E --> P["Apply what can be applied, one transaction each"]
    P --> I{"Always-true invariants hold after each commit?"}
    I -- No --> F["Fail: report sequence, step and rule"]
    I -- Yes --> M{"More events?"}
    M -- Yes --> E
    M -- No --> Z{"End expectations hold?"}
    Z -- No --> F
    Z -- Yes --> OK["Sequence passes"]
```

#### Worked example, part 1: storage and posting

```python
import sqlite3
from itertools import permutations

PAY, REFUND = 10_000, 3_000          # integer minor units

def new_db():
    db = sqlite3.connect(":memory:")  # throwaway database for each run
    db.executescript("""
      CREATE TABLE payment(state TEXT NOT NULL);
      INSERT INTO payment VALUES ('PENDING');
      CREATE TABLE inbox(event_id TEXT PRIMARY KEY, kind TEXT, ref TEXT,
                         done INTEGER NOT NULL DEFAULT 0);
      CREATE TABLE entry(ref TEXT PRIMARY KEY, kind TEXT);
      CREATE TABLE line(ref TEXT REFERENCES entry, account TEXT, amount INTEGER);
    """)
    return db

def post(db, ref, kind, debit, credit, amount):
    new = db.execute("INSERT OR IGNORE INTO entry VALUES (?,?)",
                     (ref, kind)).rowcount
    if new == 1:                      # lines are written only for a new fact
        db.execute("INSERT INTO line VALUES (?,?,?)", (ref, debit, amount))
        db.execute("INSERT INTO line VALUES (?,?,?)", (ref, credit, -amount))
```

**Why.** A fresh database stops one run from affecting the next. The primary key on `entry.ref` means one business reference can post only once. Debits are positive and credits negative.

#### Worked example, part 2: the handler under test

It contains one deliberate bug.

```python
def apply(db, event_id, kind, ref):
    state = db.execute("SELECT state FROM payment").fetchone()[0]
    if kind == "authorized":
        db.execute("UPDATE payment SET state='AUTHORIZED'")    # BUG: no guard
    elif kind == "captured":
        post(db, f"capture:{ref}", "capture",
             "provider_receivable", "seller_payable", PAY)
        db.execute("UPDATE payment SET state='CAPTURED'")
    elif kind == "refunded":
        if state != "CAPTURED":
            return False              # too early: stays in the inbox
        post(db, f"refund:{ref}", "refund",
             "seller_payable", "provider_receivable", REFUND)
    return True                       # finished with this event

def deliver(db, event, check):
    db.execute("INSERT OR IGNORE INTO inbox(event_id, kind, ref) VALUES (?,?,?)",
               event)
    db.commit()
    progress = True
    while progress:                   # retry waiting events after any success
        progress = False
        waiting = db.execute("SELECT event_id, kind, ref FROM inbox "
                             "WHERE done=0 ORDER BY rowid").fetchall()
        for row in waiting:
            with db:                  # effect and done mark commit together
                if apply(db, *row):
                    db.execute("UPDATE inbox SET done=1 WHERE event_id=?",
                               (row[0],))
                    progress = True
            check(db)                 # per-step assertion, after the commit
```

**Why the loop.** An early refund waits in the inbox. Once the capture succeeds, another pass picks the refund up.

#### Worked example, part 3: the checks

```python
ALWAYS = {   # each query returns violations; empty means pass
  "entry unbalanced":
    "SELECT ref FROM line GROUP BY ref HAVING SUM(amount) <> 0",
  "state disagrees with ledger":
    "SELECT state FROM payment WHERE (state='CAPTURED') <> "
    "EXISTS(SELECT 1 FROM entry WHERE kind='capture')",
  "captured more than once":
    "SELECT n FROM (SELECT COUNT(*) AS n FROM entry WHERE kind='capture') "
    "WHERE n > 1",
  "refunded more than the provider did":
    "SELECT total FROM (SELECT SUM(amount) AS total FROM line "
    "JOIN entry USING (ref) WHERE kind='refund' "
    "AND account='seller_payable') WHERE total > 3000",
}

def check(db):
    for name, query in ALWAYS.items():
        bad = db.execute(query).fetchall()
        assert not bad, f"{name}: {bad}"

def check_end(db):
    state = db.execute("SELECT state FROM payment").fetchone()[0]
    balances = dict(db.execute(
        "SELECT account, SUM(amount) FROM line GROUP BY account"))
    waiting = db.execute("SELECT COUNT(*) FROM inbox WHERE done=0").fetchone()[0]
    want = ("CAPTURED",
            {"provider_receivable": 7000, "seller_payable": -7000}, 0)
    assert (state, balances, waiting) == want, \
        f"wrong end: {(state, balances, waiting)}"
```

**Why compare with 3,000 and not 10,000.** The test knows the story: the provider refunded exactly 3,000. A limit of "no more than was captured" would allow two refunds of 3,000.

#### Worked example, part 4: the driver

```python
A = ("evt_1", "authorized", "auth_1")   # (event ID, kind, business object ID)
C = ("evt_2", "captured",   "cap_1")
R = ("evt_3", "refunded",   "re_1")

def replay(sequence):
    db = new_db()
    step = 0
    try:
        for step, event in enumerate(sequence, 1):
            deliver(db, event, check)
        step = "end"
        check_end(db)
    except AssertionError as error:
        return f"step {step}: {error}"   # returns None if the run passes

for order in permutations([A, C, R]):
    failure = replay(order)
    if failure:
        print([event[1] for event in order], "->", failure)
```

Running this prints three failures out of six:

```text
['captured', 'authorized', 'refunded'] -> step 2: state disagrees with ledger: [('AUTHORIZED',)]
['captured', 'refunded', 'authorized'] -> step 3: state disagrees with ledger: [('AUTHORIZED',)]
['refunded', 'captured', 'authorized'] -> step 3: state disagrees with ledger: [('AUTHORIZED',)]
```

**The fix** is a guarded state update:

```python
db.execute("UPDATE payment SET state='AUTHORIZED' WHERE state='PENDING'")
```

A late `authorized` now changes zero rows, is treated as finished, and all six orderings pass.

> [!question] Checkpoint  
> You add a redelivery of R to the three events. How many *different* orderings are there? How many if you add a twin of R instead?

> [!check]- Answer & Why  
> Redelivery: $4! / 2! = 12$. Four items can be arranged $4 \times 3 \times 2 \times 1 = 24$ ways, but swapping the two identical copies gives nothing new, so divide by 2.
>
> Twin: $24$. The twin has a different event ID, so all four items are distinct.

---

### Faded Example

A teammate applies your fix, then changes one line in the refund branch:

```python
post(db, f"refund:{event_id}", "refund",
     "seller_payable", "provider_receivable", REFUND)
```

All six plain orderings pass. Complete the duplicate injector:

```python
def duplicated(events, i, twin):
    extra = events[i]
    if twin:
        extra = (________, extra[1], ________)   # blanks 1 and 2
    return events + [extra]

base = [A, C, R]
for i in range(len(base)):
    for twin in (False, True):
        for order in set(permutations(duplicated(base, i, twin))):
            failure = replay(order)
            if failure:
                print(twin, [event[0] for event in order], failure)
```

> [!question] Fill the gaps
>
> 1. What goes in blanks 1 and 2?
> 2. Which finds the bug: redelivering R, or twinning R? Why?
> 3. What is the one-line fix?

> [!check]- Answer & Why
>
> 1. `extra[0] + "_twin"` and `extra[2]`. A twin is a **new message** about the **same fact**, so the event ID changes and the object ID stays.
> 2. **The twin.** All 12 redelivery orderings of R pass, because the inbox drops the repeated event ID before the handler can post again. All 24 twin orderings of R fail: the new ID creates a second reference, and 6,000 is refunded in the ledger when the provider refunded 3,000. A limit of 10,000 would not stop it.
> 3. Use `f"refund:{ref}"`. The posting's identity must come from the business fact, not from the message that reported it.
>
> With the correct handler, the 6 plain orderings and the $3 \times (12 + 24) = 108$ duplicated orderings all pass.

---

### Boundary Conditions & Failure Modes

**It runs one delivery at a time.** Replay testing cannot expose two handlers running at the same moment. Keep the barrier-synchronized harness you used to attack holds.

| Test | What it varies | Example bug it can find |
| --- | --- | --- |
| Replay test | order and number of arrivals | a late event moves state backwards |
| Concurrency harness | overlap in time | two captures both pass a check |

**It is only as strong as its checks.** A missing invariant lets a bug through. Plant a known bug, as above, and confirm that the test turns red.

**Orderings grow very fast.** Three distinct events give 6 orderings, four give 24, and eight give 40,320. For long sequences, sample instead. A **seed** is a starting number that makes a random shuffle repeatable.

```python
import random
R_twin = ("evt_3_twin", "refunded", "re_1")

for seed in range(1000):
    order = [A, C, R, R_twin]
    random.Random(seed).shuffle(order)
    failure = replay(order)
    assert failure is None, f"seed {seed}: {failure}"
```

Passing samples do not prove that the untried orderings are safe.

**Some workflows have more than one correct ending.** If a capture and a hold expiry compete, either may win. Assert that the result is one of the allowed endings, and that the ledger matches it. For contradictory events, the expected ending is escalation.

**Other gaps.**

- This driver does not simulate crashes. To add one, raise an error inside the transaction before the done mark, confirm that nothing was saved, then deliver again.
- It cannot tell whether the provider's real records match yours. That needs a comparison with those records.
- Python's `-O` option skips `assert` lines, so do not run these tests with it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the vanishing refund  
> Start from the correct handler. The refund branch is changed to:
>
> 
>
```python
elif kind == "refunded":
    if state == "CAPTURED":
        post(db, f"refund:{ref}", "refund",
             "seller_payable", "provider_receivable", REFUND)
return True
```
>
> 1. Which of the six orderings fail?
> 2. Do the always-true invariants or the end expectations catch it? Why?
> 3. Fix it.

> [!check]- Answer & Why
>
> 1. `ARC`, `RAC` and `RCA`: every ordering where R arrives before C.
> 2. **The end expectations.** The early refund is marked done without any effect. The ledger is balanced, the state matches it and nothing is over-refunded. Only the final balance shows the loss: `provider_receivable` is 10,000 instead of 7,000.
> 3. Return `False` when the state is not yet `CAPTURED`, so the event waits.
>
> Always-true invariants catch things that must never happen. End expectations catch things that should have happened and did not.

> [!question] Transfer: course access  
> A platform sells an online course. `paid` grants access and posts the sale. `refunded` (a full refund) revokes access and posts a reversing entry. The current handler does this on `refunded`: "If access is active, revoke and reverse. Mark the event done."
>
> Without code, give:
>
> 1. a failing sequence,
> 2. the always-true invariants,
> 3. the end expectations,
> 4. the number of sequences to run with no duplicate or exactly one duplicate.

> [!check]- Answer & Why
>
> 1. `refunded`, then `paid`. The refund is discarded, then payment grants access. The student keeps the course after getting the money back.
> 2. Every entry sums to zero. Each payment has at most one sale entry, and each refund ID at most one reversing entry. A reversal exists only if the sale exists. Access is active exactly when there is a sale with no reversal.
> 3. Access is revoked, every account nets to zero, and no event is still waiting.
> 4. **20.** There are 2 plain orderings. For each of the 2 events, a redelivery gives $3!/2! = 3$ orderings and a twin gives $3! = 6$. So $2 + 2 \times (3 + 6) = 20$.
>
> The failing run passes every always-true invariant, because access and a sale with no reversal agree with each other. You need the end expectation. The fix is to leave the early refund waiting until the sale is posted.

---

### Retention Anchors

**Decision trigger:** if an outside message can change money or access, shuffle it, duplicate it, and assert after every step.

| Move | Question it asks |
| --- | --- |
| **Shuffle** | What if this arrives early or late? |
| **Redeliver** | What if the same message arrives twice? |
| **Twin** | What if a different message reports the same fact? |
| **Assert each step** | Was anything wrong, even briefly? |
| **Assert the end** | Did anything get silently lost? |

**Invariants to carry forward**

- Every entry sums to zero in each currency.
- One business fact produces at most one posting.
- State and ledger agree after every commit.
- After all events arrive, the money matches what really happened and nothing is left waiting.

**Error traps**

- "The natural order passes, so the handler is correct."
- "I deduplicate by event ID, so I cannot post twice."
- "The final state is right, so every step was right."
- "No invariant failed, so nothing was lost."
- "Replay tests pass, so concurrency is safe."
