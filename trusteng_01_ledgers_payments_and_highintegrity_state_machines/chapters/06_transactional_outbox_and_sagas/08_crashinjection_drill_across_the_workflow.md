## Crash-Injection Drill across the Workflow

### Advance Organizer

**Goal.** Take a payment workflow, kill its process at every step boundary, and show that recovery leaves every cent and every entitlement accounted for, with none lost or duplicated.

**When to use this.** Use it whenever one business action changes more than one thing that is saved separately, such as your database, a payment provider and an access service.

**What you need first.** We need these before the drill, because it only *tests* them:

| Secured earlier | One-line refresher |
| --- | --- |
| Replay testing (ch05.it07) | Shuffle and duplicate events, then assert that the invariants still hold. |
| Failed compensation (ch06.it07) | If an undo keeps failing, park the saga in a visible stuck state with a runbook. |
| Outbox and consumer inbox | Save the message with the change, and have the receiver ignore repeats. |
| Idempotency key, guarded update | The same request or state change takes effect only once. |

**The story.** A buyer pays $10.01 (1001 cents) for a license. The platform keeps a 10% fee, the seller gets the rest, and the buyer gets access. Now imagine the server process vanishes halfway through. What is left behind?

**Three new terms**

- An **injected crash point** is a line where the test can deliberately kill the process. Think of a cook vanishing between two steps of a recipe: whatever is in the oven stays there, but everything in the cook's head is gone.
- A **recovery assertion** is a check run after restart and recovery. It states what must now be true.
- **End-to-end value conservation** means the money the provider moved, the money your ledger records, the shares you owe and the access you granted all agree for each purchase.

> [!question] Entry Prediction  
> A team's unit tests are green. The worker is killed just after the provider accepts the charge. On restart, a recovery job charges again with a **new** idempotency key, then records one sale. Every journal entry sums to zero.
>
> Does the ledger's zero-sum check detect the problem?

> [!check]- Answer & Why  
> **No.** The ledger holds one balanced sale of 1001 cents, but the provider moved 2002 cents. Zero-sum proves that each recorded entry is internally consistent. It cannot see a movement that was never recorded. You have to compare across every place where value or access changes.

### Conceptual Why + Worked Example

#### The workflow and its seven crash points

```mermaid
sequenceDiagram
    participant S as Shop process
    participant D as shop.db
    participant P as Fake provider
    participant A as Access service
    Note over S: K1 before_intent
    S->>D: commit order as pending
    Note over S: K2 after_intent
    S->>P: charge with key charge:o-1
    Note over S: K3 after_charge
    S->>D: begin, mark paid, post entry, add outbox row
    Note over S: K4 before_ledger_commit
    S->>D: commit
    Note over S: K5 after_ledger_commit
    S->>A: commit inbox mark and license grant
    Note over S: K6 after_consume
    S->>D: mark outbox row sent
    Note over S: K7 after_mark_sent
```

**The rule for placing them:** put a crash point before and after every *durable effect*, meaning anything that survives the process dying (a commit, a remote call, a published message). Add one inside an open transaction to show that half-done work disappears.

#### Step 1: Predict the recovery before writing code

Writing the expected result first stops you from accepting whatever the program happens to do.

| Killed at | What survives | What recovery must do | Expected end |
| --- | --- | --- | --- |
| K1 | Nothing | Nothing | No charge, no sale, no access |
| K2 | Pending order | Charge, record, deliver | Exactly once each |
| K3 | Pending order and a charge (**orphaned charge**) | Resend with the **same** key, then record | Exactly once each |
| K4 | Same as K3, because the open transaction rolls back | Same as K3 | Exactly once each |
| K5 | Paid, posted, message unsent (**Crime Scene 4**, ch01.it06) | Relay the message | Exactly once each |
| K6 | Access granted, message still marked unsent | Resend, and the inbox ignores it | Exactly once each |
| K7 | Everything | Nothing | Unchanged |

> [!question] Checkpoint  
> Why does K6 produce a duplicate message even though no code says "send twice"?

> [!check]- Answer & Why  
> The receiver committed, but the sender died before writing "sent". On restart, the sender can only trust its own disk, which still says "unsent". This is how at-least-once delivery creates the duplicates you replayed by hand in ch05.it07.

#### Step 2: Build the drill

We use Python and SQLite so that you can run it with nothing to install. Three database files stand for three separate systems. Paste parts A to D, in order, into `drill.py`.

**Part A: the kill switch and storage.** `SIGKILL` is an operating system signal that ends a process at once. The process gets no chance to tidy up. This version needs Linux or macOS.

```python
import os, signal, sqlite3, subprocess, sys, uuid

ORDER, AMOUNT = "o-1", 1001          # 1001 US cents = $10.01

def db(name):                        # isolation_level=None: we write BEGIN/COMMIT ourselves
    return sqlite3.connect(name, isolation_level=None)

def crash(point):                    # injected crash point
    if os.environ.get("CRASH_AT") == point:
        os.kill(os.getpid(), signal.SIGKILL)   # no except, no finally, no cleanup

def setup():
    for f in ("shop.db", "provider.db", "access.db"):
        if os.path.exists(f):
            os.remove(f)
    db("shop.db").executescript("""
      CREATE TABLE orders(id TEXT PRIMARY KEY, amount INTEGER NOT NULL CHECK (amount > 0),
                          state TEXT NOT NULL CHECK (state IN ('pending','paid')));
      CREATE TABLE entries(ref TEXT PRIMARY KEY);
      CREATE TABLE postings(ref TEXT NOT NULL REFERENCES entries(ref), account TEXT NOT NULL,
                            currency TEXT NOT NULL, amount INTEGER NOT NULL);
      CREATE TABLE outbox(id TEXT PRIMARY KEY, order_id TEXT NOT NULL,
                          sent INTEGER NOT NULL DEFAULT 0);
    """)
    db("provider.db").execute("CREATE TABLE charges(key TEXT PRIMARY KEY, amount INTEGER)")
    db("access.db").executescript(
        "CREATE TABLE inbox(id TEXT PRIMARY KEY); CREATE TABLE grants(order_id TEXT);")

def provider_charge(key, amount):    # fake external API: commits on its own, honors the key
    db("provider.db").execute("INSERT OR IGNORE INTO charges VALUES (?,?)", (key, amount))
```

`grants` deliberately has no uniqueness constraint, so that a duplicate stays visible to the test. In production, add one as a further guard.

**Part B: the workflow and its recovery.**

```python
def place_order():
    crash("before_intent")
    db("shop.db").execute("INSERT OR IGNORE INTO orders VALUES (?,?,'pending')", (ORDER, AMOUNT))
    crash("after_intent")

def settle(s, order_id, amount):     # caller holds the open transaction
    won = s.execute("UPDATE orders SET state='paid' WHERE id=? AND state='pending'",
                    (order_id,)).rowcount
    if won == 1:
        fee = amount * 10 // 100     # declared rule: fee rounds down
        seller = amount - fee        # seller takes the remainder
        ref = f"sale:{order_id}"
        s.execute("INSERT INTO entries VALUES (?)", (ref,))
        s.executemany("INSERT INTO postings VALUES (?,?,'USD',?)",
                      [(ref, "provider_receivable", amount),
                       (ref, "seller_payable", -seller),
                       (ref, "fee_revenue", -fee)])
        s.execute("INSERT INTO outbox(id, order_id) VALUES (?,?)", (f"grant:{order_id}", order_id))

def pay(order_id, amount):
    provider_charge(f"charge:{order_id}", amount)
    crash("after_charge")
    s = db("shop.db")
    s.execute("BEGIN IMMEDIATE")     # take SQLite's write lock now
    settle(s, order_id, amount)
    crash("before_ledger_commit")
    s.execute("COMMIT")
    crash("after_ledger_commit")

def relay():
    s, a = db("shop.db"), db("access.db")
    for msg_id, order_id in s.execute("SELECT id, order_id FROM outbox WHERE sent=0").fetchall():
        a.execute("BEGIN IMMEDIATE")   # consumer: inbox mark + effect, one commit
        if a.execute("INSERT OR IGNORE INTO inbox VALUES (?)", (msg_id,)).rowcount == 1:
            a.execute("INSERT INTO grants VALUES (?)", (order_id,))
        a.execute("COMMIT")
        crash("after_consume")
        s.execute("UPDATE outbox SET sent=1 WHERE id=?", (msg_id,))
        crash("after_mark_sent")

def recover():                       # sweeper + relay; reads only what is on disk
    rows = db("shop.db").execute("SELECT id, amount FROM orders WHERE state='pending'").fetchall()
    for order_id, amount in rows:
        pay(order_id, amount)
    relay()

def run():
    place_order()
    recover()
```

**Why each safeguard is there**

- The order is committed *before* the call, so recovery knows what was attempted.
- The key comes from the business intent (`charge:o-1`), so a restarted process rebuilds the same key.
- The state change, ledger entry and outbox row share one commit, so they appear together or not at all.
- Recovery reuses the normal code. There is no untested "repair" path.

No two-phase commit appears here. That would require the provider to take part in a prepare step, which a plain charge call does not offer. We record intent and drive the work to completion instead.

**Part C: the recovery assertion.** For one purchase, the rule just after the sale is:

$$
\text{provider moved} = \text{receivable} = \text{seller share} + \text{fee}, \qquad \text{grants} = \begin{cases}1 & \text{if paid}\\ 0 & \text{if nothing happened}\end{cases}
$$

```python
def check():                         # recovery assertion: returns {name: (got, want)} for failures
    s, p, a = db("shop.db"), db("provider.db"), db("access.db")
    def one(c, sql):
        return c.execute(sql).fetchone()[0]
    n = one(s, "SELECT COUNT(*) FROM orders")          # 0 or 1 in this drill
    total = n * AMOUNT
    got = {
      "charges": one(p, "SELECT COUNT(*) FROM charges"),
      "money_moved": one(p, "SELECT COALESCE(SUM(amount),0) FROM charges"),
      "receivable": one(s, "SELECT COALESCE(SUM(amount),0) FROM postings "
                           "WHERE account='provider_receivable'"),
      "split": -one(s, "SELECT COALESCE(SUM(amount),0) FROM postings "
                       "WHERE account IN ('seller_payable','fee_revenue')"),
      "entries": one(s, "SELECT COUNT(*) FROM entries"),
      "unbalanced": one(s, "SELECT COUNT(*) FROM (SELECT ref FROM postings "
                           "GROUP BY ref, currency HAVING SUM(amount) <> 0)"),
      "grants": one(a, "SELECT COUNT(*) FROM grants"),
      "unfinished": one(s, "SELECT (SELECT COUNT(*) FROM orders WHERE state <> 'paid')"
                           " + (SELECT COUNT(*) FROM outbox WHERE sent = 0)"),
    }
    want = dict(charges=n, money_moved=total, receivable=total, split=total,
                entries=n, unbalanced=0, grants=n, unfinished=0)
    return {k: (got[k], want[k]) for k in want if got[k] != want[k]}
```

`unfinished` matters. A system that does nothing after a crash creates no duplicates, yet may leave a paying buyer without access.

**Part D: the harness** (the code that runs the experiment). The workflow runs in a *child process*, so the kill does not take the test down with it.

```python
POINTS = ["before_intent", "after_intent", "after_charge", "before_ledger_commit",
          "after_ledger_commit", "after_consume", "after_mark_sent"]

def child(command, point=""):
    return subprocess.run([sys.executable, __file__, command],
                          env={**os.environ, "CRASH_AT": point}).returncode

def drill():
    for point in POINTS:
        setup()
        assert child("run", point) == -signal.SIGKILL, f"{point}: crash never happened"
        assert child("recover") == 0
        first = check()
        assert child("recover") == 0     # recovering again must change nothing
        bad = first or check()
        print(f"{point:22}", f"FAIL {bad}" if bad else "PASS")

if __name__ == "__main__":
    {"drill": drill, "run": run, "recover": recover}[sys.argv[1]]()
```

Running `python3 drill.py drill` printed `PASS` for all seven points.

#### Step 3: Prove the drill can fail

A test you have never seen fail has not shown that it detects anything. I planted one bug at a time and reran it.

| Planted bug | Where it failed | Result |
| --- | --- | --- |
| New key per attempt: `f"charge:{order_id}:{uuid.uuid4()}"` | K3, K4 | 2 charges, 2002 cents moved |
| No outbox: grant access directly after the ledger commit | K5 | 0 grants |
| Consumer remembers message IDs in a Python `set`, not the inbox table | K6 | 2 grants |

In the no-outbox run, the harness then stopped with `after_consume: crash never happened`, because that line was no longer reached. Without that assertion, an untested point could look like a pass.

#### Why fake-based unit tests are not enough

The common belief is that "we mock the provider to throw a timeout, so partial failure is covered." This test was run against the new-key bug, and **it passed**:

```python
import bug_key as m                      # drill.py with the fresh-key-per-attempt bug
m.setup(); m.place_order()
calls, charged = [], {}

def fake_charge(key, amount):
    calls.append(key)
    if len(calls) == 1:
        raise TimeoutError               # fails BEFORE any money moves
    charged[key] = amount

m.provider_charge = fake_charge
try:
    m.recover()
except TimeoutError:
    pass
m.recover()                              # the "retry"
assert len(charged) == 1                 # "charged exactly once"
assert m.db("shop.db").execute("SELECT state FROM orders").fetchone()[0] == "paid"
print("unit test PASS")
```

The fake chose a convenient failure: no money had moved. The `set` bug also survives an in-process "deliver twice" test (1 grant), because the memory is still there.

| A raised exception | A killed process |
| --- | --- |
| `except` and `finally` blocks run | No further code runs |
| Memory survives | Memory is lost |
| The failure happens where the fake's author chose | You sweep every boundary |

Fakes are still useful, and this drill uses one. Its state lives **outside** the process being killed.

The same thinking rules out a mutable `balance` column as your *only* money record: a doubled `+901` leaves no separate rows to count or trace. Integer cents also let the assertions use exact equality, which floating-point amounts do not reliably support.

### Faded Example

Now the provider reports the payment by **webhook**. The buyer has paid, your server has not recorded it, and the webhook may arrive twice. Assume the signature and replay-window checks have already passed.

> [!question] Fill the blanks
>
> 
>
```python
from drill import *
EVENT = "evt-1"

def handle_webhook():
    s = db("shop.db")
    s.execute("BEGIN IMMEDIATE")
    if ___(1)___:
        ___(2)___
    crash("before_webhook_commit")
    s.execute("COMMIT")
    crash("after_webhook_commit")

def child(command, point=""):
    return subprocess.run([sys.executable, __file__, command],
                          env={**os.environ, "CRASH_AT": point}).returncode

if __name__ == "__main__":
    if sys.argv[1] == "hook":
        handle_webhook()
    else:
        for point in ["before_webhook_commit", "after_webhook_commit"]:
            setup()
            db("shop.db").execute("CREATE TABLE webhook_inbox(event_id TEXT PRIMARY KEY)")
            place_order(); provider_charge(f"charge:{ORDER}", AMOUNT)
            assert child("hook", point) == -signal.SIGKILL
            ___(3)___          # what does the provider do next?
            recover()
            print(f"{point:22}", check() or "PASS")
```
>
> **(4)** What protects you if a second event with a *different* ID reports the same charge?

> [!check]- Answer & Why  
> **(1)** `s.execute("INSERT OR IGNORE INTO webhook_inbox VALUES (?)", (EVENT,)).rowcount == 1`  
> Claiming the event ID by unique insert means a repeat delivery does nothing.
>
> **(2)** `settle(s, ORDER, AMOUNT)`  
> The mark and the effect share one commit. A kill before it removes both, so the redelivery can do the work.
>
> **(3)** `assert child("hook") == 0`, written twice.  
> A killed handler never replied "200 OK", so this models the provider sending the event again. The second call adds a further duplicate.
>
> **(4)** The guarded update inside `settle`. The order is no longer `pending`, so `won` is 0 and nothing is posted.
>
> Saved as `hook.py` and run with `python3 hook.py drill`, both points passed. A real handler must also check the reported amount and status against your order, not trust the order constants used here.

### Boundary Conditions & Failure Modes

A passing drill proves less than it may seem to.

| Gap | Why it slips through | What to add |
| --- | --- | --- |
| Two workers alive at once | The drill has one actor at a time, so it misses double-spend and check-then-act races | Barrier-synchronized concurrent tests on your real database |
| Power or machine failure | Killing a process does not test what reaches the physical disk | Review durability settings and test machine-level failure |
| Hangs and network splits | A slow worker is not a dead one | Tests that pause a worker or block its connection |
| Totals cancel out | With two $10 orders, one charged twice and one never charged, the total is still $20 | Assert **per business reference** |
| Provider forgets old keys | A late replay could be treated as a new charge | Query the charge's status before resending |
| Recovery cannot finish | A decline or a failing refund never reaches `paid` | Add named failed or stuck states, and assert where the value sits |
| Checking during active work | Unfinished work looks like a violation | Run recovery until nothing is left, then assert |

The drill's schema models only successful payment. That is a deliberate simplification, and the second exit problem adds an unwind path.

**Recovery can crash too.** Kill the first run at one point, kill recovery at another, then recover cleanly. Save this as `twice.py`:

```python
from drill import *
import drill as d

def child(c, p=""):
    return subprocess.run([sys.executable, d.__file__, c],
                          env={**os.environ, "CRASH_AT": p}).returncode

pairs = bad = 0
for a in POINTS:
    for b in POINTS:
        setup()
        assert child("run", a) == -signal.SIGKILL
        if child("recover", b) != -signal.SIGKILL:
            continue                 # recovery never reached point b
        pairs += 1
        assert child("recover") == 0
        if check():
            bad += 1; print(a, b, check())
print(pairs, "double-crash pairs,", bad, "failures")
```

It reported `19 double-crash pairs, 0 failures`.

### Exit Check (Unassisted Problem & Transfer)

Attempt both on paper before opening the answers.

> [!question] Problem 1: Seller payout  
> The seller is owed 901 cents. A payout API accepts a request with an idempotency key and reports the result later by webhook. You can also query it.
>
> Design the drill: the saved steps and crash points, the recovery for each, the assertions, and one bug to plant.

> [!check]- Answer & Why  
> **Design.** In one commit, save the payout as `requested` and hold 901. Then call with key `payout:<id>`. On confirmed success, in one commit: move to `paid`, capture the hold, and post `seller_payable +901`, `provider_receivable −901`.
>
| Kill | Recovery |
| --- | --- |
| Before the reserve commits | Nothing exists, so nothing is sent |
| After reserve, before the call | Query, and send with the same key if absent |
| After the provider accepts | Query and keep the hold while unknown |
| Inside the confirmation commit | Rollback, then redelivery or sweeper confirms |
| After confirmation, before replying to the webhook | Redelivery changes nothing |
>
> **Assertions for each payout**
>
> - At most one provider payout.
> - A paid payout has exactly one posting and a captured hold.
> - A definitively failed payout has no posting and a released hold.
> - An unknown payout still holds 901.
> - Available balance never goes below zero.
> - After success, `provider_receivable` is 100, which equals the fee (1001 − 901).
>
> **Plant:** release the hold on timeout, then allow a new payout. The drill should report 1802 cents paid out against 901 owed. *Why:* a timeout is an unknown outcome, not a failure.

> [!question] Problem 2 (transfer): Split payment with a sold-out license  
> A buyer pays $25.00: $8.00 in gift credit and $17.00 by card. A separate license service then grants a seat, or definitively answers "sold out".
>
> What are the valid end states? Where do you kill the process? What happens if the license call times out?

> [!check]- Answer & Why  
> **Order of steps.** Save the saga and hold 800. Charge 1700 and record it as money the platform owes the buyer for this order. Request the license. On success, capture the hold and split 2500 between seller and fee. On "sold out", refund 1700, post a **reversing entry** and release the hold.
>
| After recovery | Completed | Unwound |
| --- | --- | --- |
| Card charges minus refunds | 1700 | 0 |
| Gift hold | Captured once | Released once |
| License seats | 1 | 0 |
| Seller share plus fee | 2500 | 0 |
| Still owed to buyer for this order | 0 | 0 |
>
> **Kill points:** before and after every commit, the card charge, the license call and the refund. Include each compensation step.
>
> **Timeout:** query the license service. Refunding on a guess could leave the buyer with both the money and the license. If it cannot be resolved, mark the saga stuck, keep the funds accounted for and follow the runbook. A mix of the two columns is never a silent success.
>
> **Extra trap:** if recovery is slow, the gift hold may expire. Keep the expiry condition inside the capture write and define what the saga does when capture is refused.

**Explain it back:** say why a balanced ledger can still hide a double charge. If you can also apply that to a refund, you have secured this unit.

### Retention Anchors

**Decision triggers**

- New commit, remote call or message: add crash points around it.
- Result unknown: query or resend with the same key. Do not invent a failure.

**Invariants**

- Each business intent takes effect once or not at all.
- Money, ledger and entitlement agree, per reference.
- Unfinished value is visible, with a named owner for its next step.

**Error traps**

- "The entries sum to zero, so nothing was lost."
- "The mock threw, so we tested a crash."
- "It passed," when the crash point never ran.

**Your progression:** replay testing showed that duplicates can be survived. This drill produces those duplicates the way crashes do. One limit remains: you read the fake provider's database directly, and you cannot do that with a real provider. The next chapter takes up how to check the money from outside.
