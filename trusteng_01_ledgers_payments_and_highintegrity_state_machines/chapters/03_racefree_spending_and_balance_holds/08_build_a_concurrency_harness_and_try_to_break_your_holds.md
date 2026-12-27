## Build a Concurrency Harness and Try to Break Your Holds

### Advance Organizer

**Goal.** By the end you can, unaided, fire many simultaneous spends and holds at your own code, show with queries that nothing was overspent or leaked, and justify the control you chose.

**What you need from earlier.**

- **Invariant checks (ch01.it07):** an executable check is a query that returns one row per violation, so an empty result means the rule held in that data.
- **Capture against expiry (ch03.it07):** when two actions try to end the same hold, a status change conditional on `status = 'active'` lets only one of them win.

In Crime Scene 1 (ch01.it03) you arranged a double-spend by stepping two sessions by hand. Now a program will do the arranging, hundreds of times.

**When this applies.** Use it for any rule about shared value that two requests can touch at the same moment: wallet funds, seats, vouchers, credit limits.

**Terms used here.**

| Term | Plain meaning |
| --- | --- |
| Harness | A program that sets up data, runs your code, and checks the result |
| Thread (worker) | An independent line of execution inside one program |
| Barrier | A waiting point that opens only when all expected threads have arrived |
| Assertion | A statement that must be true, checked by the program |
| Contention | How many transactions want the same row at the same time |

**Setup assumed:** Python 3, PostgreSQL, the psycopg 3 library (`pip install "psycopg[binary]"`), and a **throwaway** database. The harness deletes its tables on every run. Money is in integer centavos, so PHP 100.00 is `10000`.

> [!question] Entry Prediction  
> Ana's wallet holds `10000`. A table rule says `held_minor <= posted_minor`. Twenty requests arrive together, each asking to hold `3000` with this code:
>
> 
>
```python
posted, held = read_wallet()          # plain SELECT
if posted - held < 3000:
    return False
write_held(held + 3000)               # UPDATE with a number computed in Python
insert_hold(3000)
return True
```
>
> (1) How many requests can get `True`? (2) Will the table rule stop them? (3) What available balance might the wallet row show afterwards?

> [!check]- Answer & Why  
> (1) **All 20.** In my test run they all did. Each read `held = 0` before any other had committed.  
> (2) **No.** Each writes `0 + 3000 = 3000`, which satisfies the rule. The writes overwrite each other (a lost update).  
> (3) **`7000`**, which looks healthy. The hold rows add up to `60000`, six times the money that exists.
>
> So checking only the wallet row would report success. A useful check compares the row with an independent source.

### Conceptual Why + Worked Example

#### Why ordinary tests miss this

An ordinary test sends one request, waits, then sends the next. The bug needs a second request to read **after** the first one reads and **before** the first one commits. That gap is the check-then-act gap.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" font-family="sans-serif" font-size="13" role="img" aria-label="Overlapping requests can double-spend; spaced requests do not overlap">  
<rect x="0" y="0" width="680" height="270" fill="`#ffffff`" />  
<text x="20" y="22" font-size="15" font-weight="bold" fill="`#111111`">Same buggy code, two arrival patterns (svg_diagram)</text>  
<text x="20" y="52" font-weight="bold" fill="`#111111`">A. Arrive together: the gaps overlap, the bug can happen</text>  
<rect x="152" y="62" width="188" height="66" fill="`#fde2e2`" />  
<text x="20" y="82" fill="`#111111`">Request 1</text>  
<rect x="140" y="68" width="200" height="20" fill="`#3b6fb6`" />  
<text x="146" y="83" fill="`#ffffff`">read</text>  
<text x="290" y="83" fill="`#ffffff`">commit</text>  
<text x="20" y="114" fill="`#111111`">Request 2</text>  
<rect x="152" y="100" width="200" height="20" fill="`#b4691f`" />  
<text x="158" y="115" fill="`#ffffff`">read (old value)</text>  
<text x="20" y="166" font-weight="bold" fill="`#111111`">B. Arrive spaced out: no overlap, the bug stays hidden</text>  
<text x="20" y="196" fill="`#111111`">Request 1</text>  
<rect x="140" y="182" width="200" height="20" fill="`#3b6fb6`" />  
<text x="146" y="197" fill="`#ffffff`">read</text>  
<text x="290" y="197" fill="`#ffffff`">commit</text>  
<text x="20" y="228" fill="`#111111`">Request 2</text>  
<rect x="400" y="214" width="200" height="20" fill="`#b4691f`" />  
<text x="406" y="229" fill="`#ffffff`">read (new value)</text>  
<line x1="140" y1="248" x2="640" y2="248" stroke="`#111111`" stroke-width="1.5" />  
<polygon points="640,244 650,248 640,252" fill="`#111111`" />  
<text x="600" y="264" fill="`#111111`">time</text>  
</svg>

I ran the naive hold with two requests of `6000` against `10000`, changing only the delay between their starts. Each row is 300 trials on a single-core PostgreSQL 16 test machine.

| Delay between starts | Trials where the bug appeared |
| --- | --- |
| 0 ms | 300 of 300 |
| 1 ms | 297 of 300 |
| 2 ms | 172 of 300 |
| 3 ms | 1 of 300 |
| 10 ms | 1 of 300 |

The code never changed. Only the timing did. Your numbers will differ, but the lesson carries: **a test can only catch a race it actually causes.**

#### Step 0: Write down the right answer first

Ana has `10000` and each request wants `3000`. Exactly `10000 // 3000 = 3` requests must succeed (`//` is whole-number division), 17 must be declined, and `1000` stays free.

Write this **before** running anything. Otherwise you will tend to accept whatever the program prints.

#### Step 1: Build a disposable, known world

Put the next blocks, in order, into `harness.py`.

```python
import threading, uuid
import psycopg

DSN = "dbname=ledger_test"   # THROWAWAY database; adjust to your setup

SCHEMA = """
DROP TABLE IF EXISTS hold, posting, journal_entry, wallet_balance, account;
CREATE TABLE account (id text PRIMARY KEY);
CREATE TABLE journal_entry (id bigserial PRIMARY KEY, business_ref text NOT NULL UNIQUE);
CREATE TABLE posting (
  entry_id     bigint NOT NULL REFERENCES journal_entry,
  account_id   text   NOT NULL REFERENCES account,
  currency     text   NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor <> 0));   -- debit +, credit -
CREATE TABLE wallet_balance (          -- cached totals, PHP wallets only
  account_id   text PRIMARY KEY REFERENCES account,
  posted_minor bigint NOT NULL,
  held_minor   bigint NOT NULL,
  version      bigint NOT NULL DEFAULT 0,   -- used in Step 6
  CHECK (held_minor >= 0 AND held_minor <= posted_minor));
CREATE TABLE hold (
  id           bigserial PRIMARY KEY,
  account_id   text   NOT NULL REFERENCES account,
  amount_minor bigint NOT NULL CHECK (amount_minor > 0),
  status       text   NOT NULL CHECK (status IN ('active','captured','released','expired')),
  expires_at   timestamptz NOT NULL);
"""

def post(cur, ref, lines):
    """The single posting function: one journal entry plus its posting lines."""
    entry = cur.execute("INSERT INTO journal_entry (business_ref) VALUES (%s) RETURNING id",
                        (ref,)).fetchone()[0]       # RETURNING hands back the new id
    for account, amount in lines:
        cur.execute("INSERT INTO posting VALUES (%s, %s, 'PHP', %s)", (entry, account, amount))

def reset(funds=10_000):
    with psycopg.connect(DSN) as conn:              # commits when the block ends
        conn.execute(SCHEMA)
        for a in ("provider_receivable", "wallet:ana", "seller_payable", "fee_revenue"):
            conn.execute("INSERT INTO account VALUES (%s)", (a,))
        post(conn.cursor(), "deposit-1",
             [("provider_receivable", funds), ("wallet:ana", -funds)])
        conn.execute("INSERT INTO wallet_balance (account_id, posted_minor, held_minor) "
                     "VALUES ('wallet:ana', %s, 0)", (funds,))
```

**Why reset every trial:** leftovers from one trial could hide or fake a failure in the next. **Why keep both a journal and a cached row:** the journal is the record, and the harness checks the cache against it. A mutable balance column with no journal behind it gives you nothing to check it against.

#### Step 2: Write the code under test, broken and fixed

```python
def insert_hold(cur, amount):
    cur.execute("INSERT INTO hold (account_id, amount_minor, status, expires_at) "
                "VALUES ('wallet:ana', %s, 'active', now() + interval '15 minutes')", (amount,))

def post_spend(cur, amount):
    fee = amount // 10                   # fee rounded down; the seller gets the rest
    post(cur, f"spend-{uuid.uuid4()}",   # uuid4 makes a unique reference
         [("wallet:ana", amount), ("seller_payable", -(amount - fee)), ("fee_revenue", -fee)])

def read_wallet(cur):
    return cur.execute("SELECT posted_minor, held_minor FROM wallet_balance "
                       "WHERE account_id = 'wallet:ana'").fetchone()

# ----- broken: check, then act -----
def hold_naive(cur, amount):
    posted, held = read_wallet(cur)
    if posted - held < amount:
        return False
    cur.execute("UPDATE wallet_balance SET held_minor = %s WHERE account_id = 'wallet:ana'",
                (held + amount,))
    insert_hold(cur, amount)
    return True

def spend_naive(cur, amount):
    posted, held = read_wallet(cur)
    if posted - held < amount:
        return False
    cur.execute("UPDATE wallet_balance SET posted_minor = %s WHERE account_id = 'wallet:ana'",
                (posted - amount,))
    post_spend(cur, amount)
    return True

# ----- fixed: the check lives inside the write -----
def hold_atomic(cur, amount):
    cur.execute("UPDATE wallet_balance SET held_minor = held_minor + %s "
                "WHERE account_id = 'wallet:ana' AND posted_minor - held_minor >= %s",
                (amount, amount))
    if cur.rowcount != 1:
        return False
    insert_hold(cur, amount)
    return True

def spend_atomic(cur, amount):
    cur.execute("UPDATE wallet_balance SET posted_minor = posted_minor - %s "
                "WHERE account_id = 'wallet:ana' AND posted_minor - held_minor >= %s",
                (amount, amount))
    if cur.rowcount != 1:
        return False
    post_spend(cur, amount)
    return True
```

**Why the fix works:** under PostgreSQL's READ COMMITTED, an `UPDATE` that meets a row locked by another writer waits. After that writer commits, it re-checks its `WHERE` against the **new** row. The fourth request therefore sees too little money and changes 0 rows.

#### Step 3: Barrier-synchronized concurrent test

A **barrier-synchronized concurrent test** prepares every worker fully, holds them all at a barrier, then releases them together. It aims to create the overlap in picture A.

```mermaid
sequenceDiagram
    participant T as Test program
    participant A as Worker A
    participant B as Worker B
    participant DB as PostgreSQL
    T->>DB: reset to a known state
    T->>A: start
    T->>B: start
    A->>DB: open own connection
    B->>DB: open own connection
    Note over A,B: Barrier opens only when both have arrived
    par released together
        A->>DB: one transaction
    and
        B->>DB: one transaction
    end
    A-->>T: result or error
    B-->>T: result or error
    Note over T: wait for all, then run the checks
```

```python
def run_together(jobs):
    gate = threading.Barrier(len(jobs), timeout=10)
    results = [None] * len(jobs)

    def worker(i, job):
        try:
            with psycopg.connect(DSN) as conn:    # own connection, opened BEFORE the gate
                gate.wait()                       # wait until everybody is here
                results[i] = job(conn)            # set only after the job has committed
        except Exception as e:                    # never lose a worker's error
            results[i] = e

    threads = [threading.Thread(target=worker, args=(i, j)) for i, j in enumerate(jobs)]
    for t in threads: t.start()
    for t in threads: t.join()                    # join = wait for this thread to finish
    return results

def once(fn, arg):
    """Turn fn(cursor, arg) into a job that runs it in one transaction."""
    def job(conn):
        with conn.transaction():
            return fn(conn.cursor(), arg)
    return job
```

| Design choice | What goes wrong without it |
| --- | --- |
| One connection per worker | Sharing one connection makes the transactions take turns |
| Connect before the barrier | Slow connection setup spreads the arrivals apart |
| Barrier timeout | One crashed worker leaves the test hanging |
| Store exceptions | A failed thread vanishes while the test reports success |
| Join before checking | You inspect a half-finished world |

#### Step 4: Post-run invariant assertions

**Post-run invariant assertions** are checks made after every worker has finished. They ask whether the rules hold, not which worker won, because the winner changes from run to run.

Compare **independent sources**: the answers given to callers, the cached row, the hold rows and the journal.

```python
UNBALANCED = """
SELECT entry_id, currency, SUM(amount_minor) FROM posting
GROUP BY entry_id, currency HAVING SUM(amount_minor) <> 0"""

WALLET_BROKEN = """
WITH truth AS (          -- a named temporary result
  SELECT b.account_id, b.posted_minor, b.held_minor,
    (SELECT COALESCE(-SUM(amount_minor), 0) FROM posting p
      WHERE p.account_id = b.account_id) AS ledger_minor,
    (SELECT COALESCE(SUM(amount_minor), 0) FROM hold h
      WHERE h.account_id = b.account_id AND h.status = 'active') AS holds_minor
  FROM wallet_balance b)
SELECT * FROM truth
WHERE posted_minor <> ledger_minor      -- cache drifted from the journal
   OR held_minor   <> holds_minor       -- held money leaked or lost
   OR ledger_minor <  holds_minor       -- overspent"""
```

A query in brackets is a *subquery*, run here once per wallet. `COALESCE(x, 0)` means "use 0 if there was nothing to add." The minus sign is there because a wallet is a liability, so its money is stored as credits (negative).

```python
def violations(results, amount, expected_yes):
    found = []
    errors = [r for r in results if isinstance(r, Exception)]
    if errors:
        found.append(f"{len(errors)} worker errors, first: {errors[0]!r}")
    yes = sum(r is True for r in results)
    if yes != expected_yes:
        found.append(f"told 'yes' to {yes} requests, expected {expected_yes}")
    with psycopg.connect(DSN) as conn:
        for name, sql in (("unbalanced entry", UNBALANCED), ("wallet", WALLET_BROKEN)):
            for row in conn.execute(sql):
                found.append(f"{name}: {tuple(str(v) for v in row)}")
        recorded = conn.execute(
            "SELECT (SELECT COUNT(*) FROM hold) + "
            "(SELECT COUNT(*) FROM journal_entry WHERE business_ref LIKE 'spend-%')"
        ).fetchone()[0]
    if recorded != yes:
        found.append(f"told 'yes' {yes} times but recorded {recorded} holds/spends")
    return found
```

**Why demand exactly 3, not "at most 3":** code that declines everyone never overspends, but it is still broken.

#### Step 5: Make it fail first, then fix it

```python
def trial(hold_fn, spend_fn, n=20, amount=3000):
    reset()
    jobs = [once(hold_fn if i % 2 == 0 else spend_fn, amount) for i in range(n)]
    return violations(run_together(jobs), amount, expected_yes=10_000 // amount)

def campaign(hold_fn, spend_fn, trials=200):
    bad, example = 0, None
    for _ in range(trials):
        v = trial(hold_fn, spend_fn)
        if v:
            bad += 1
            example = example or v       # keep the first failure to read
    print(f"{hold_fn.__name__}: {bad}/{trials} trials failed")
    for line in example or []:
        print("   ", line)
```

In a second file, `run.py`:

```python
from harness import *
campaign(hold_naive, spend_naive)
campaign(hold_atomic, spend_atomic)
```

Output from my run:

```text
hold_naive: 200/200 trials failed
    told 'yes' to 20 requests, expected 3
    wallet: ('wallet:ana', '7000', '3000', '-20000', '30000')
hold_atomic: 0/200 trials failed
```

Read the wallet line as account, cached posted, cached held, journal balance, active holds. The cache says `4000` is still free. In truth, ten spends of `3000` left the journal balance at `-20000`, and another `30000` is on hold.

**Why run the broken version at all?** It shows that your harness can detect the bug. A harness that has never failed might be unable to.

#### One passing run does not show the race is gone

Let $p$ be the chance that one trial exposes a bug. If trials are independent, the chance that all $n$ trials pass **while the bug is still there** is

$$
(1-p)^n
$$

| Chance per trial $p$ | 1 clean trial | 100 clean trials | 1000 clean trials |
| --- | --- | --- | --- |
| $1/300$ (starts 3 ms apart) | 99.7% | about 72% | about 4% |
| $172/300$ (starts 2 ms apart) | about 43% | almost 0% | almost 0% |

These are the chances of being fooled. In real use you do not know $p$. So:

1. Raise $p$ with a barrier and many workers. You can also add a test-only pause, `cur.execute("SELECT pg_sleep(0.05)")`, between the read and the write. Remove it afterwards.
2. Run many trials.
3. Explain **why** the fix works (the re-checked `WHERE`). The test tries to disprove that explanation; it cannot prove it.

#### Step 6: Contention-based choice of control

**Contention-based choice of control** means: first discard every control that fails your invariants, then pick among the correct ones by how many transactions will fight over the same row.

Here are two other ways to make the hold safe:

```python
class Conflict(Exception):
    pass

def hold_locked(cur, amount):            # pessimistic: lock first, then decide
    posted, held = cur.execute("SELECT posted_minor, held_minor FROM wallet_balance "
                               "WHERE account_id = 'wallet:ana' FOR UPDATE").fetchone()
    if posted - held < amount:
        return False
    cur.execute("UPDATE wallet_balance SET held_minor = %s WHERE account_id = 'wallet:ana'",
                (held + amount,))
    insert_hold(cur, amount)
    return True

def hold_versioned(cur, amount):         # optimistic: decide, then confirm nothing moved
    posted, held, ver = cur.execute(
        "SELECT posted_minor, held_minor, version FROM wallet_balance "
        "WHERE account_id = 'wallet:ana'").fetchone()
    if posted - held < amount:
        return False
    cur.execute("UPDATE wallet_balance SET held_minor = %s, version = version + 1 "
                "WHERE account_id = 'wallet:ana' AND version = %s", (held + amount, ver))
    if cur.rowcount != 1:
        raise Conflict                   # someone else changed the row: redo
    insert_hold(cur, amount)
    return True

retries = []                             # one item per redone attempt

def retrying(fn, arg, isolation=None, attempts=100):
    def job(conn):
        conn.isolation_level = isolation
        for _ in range(attempts):
            try:
                with conn.transaction():
                    return fn(conn.cursor(), arg)
            except (Conflict, psycopg.errors.SerializationFailure):
                retries.append(1)
        raise RuntimeError("gave up")    # must show up as a failure
    return job
```

For every other version of `spend_atomic` or a hold that you change, keep the rule that **all** writers of the wallet bump `version`, or the version check will miss their changes. The measurement below therefore used holds only.

`retrying(hold_naive, amount, psycopg.IsolationLevel.SERIALIZABLE)` gives the fourth option. The retried function touches only the database, so redoing it is safe here.

I ran 20 simultaneous holds of `100`, all of which should succeed, for 100 trials per setup. Every run passed the wallet checks.

| Control | Retries per 20 requests, 20 separate wallets | Retries per 20 requests, 1 shared wallet |
| --- | --- | --- |
| Atomic conditional update | 0 | 0 |
| `SELECT FOR UPDATE` | 0 | 0 |
| Version column | 0 | 91 |
| SERIALIZABLE + retry | 0 | 163 |

With one busy (**hot**) row, the first two make transactions wait in line. The last two let them do work and then throw much of it away.

```mermaid
flowchart TD
    A["Write the rule that must stay true"] --> B{"Fits in the WHERE of one UPDATE on one row?"}
    B -- Yes --> C["Atomic conditional update"]
    B -- No --> D{"Is there an existing row all contenders must pass through?"}
    D -- "No: rule counts rows not yet created" --> E["Lock a shared parent row, or use SERIALIZABLE with retry"]
    D -- Yes --> F{"Contention on that row?"}
    F -- High --> G["SELECT FOR UPDATE: contenders queue"]
    F -- Low --> H["Version column: re-read and retry"]
    C --> Z["Run the harness and count violations and retries"]
    E --> Z
    G --> Z
    H --> Z
```

**The justification for Ana's wallet:** "The rule fits in one row's `WHERE`. Many requests may hit that row. I use an atomic conditional update: the naive code failed 200 of 200 trials, the fix failed 0 of 200, and it needs no retries."

### Faded Example

Now race the two ways a hold can end: **capture** (take the money) against **release** (cancel). Each of three holds gets one of each, all fired together. Fill in blanks 1 to 4 in `race.py`.

> [!question] Complete the race harness
>
> 
>
```python
from harness import *

def capture(cur, hold_id):
    row = cur.execute("UPDATE hold SET status = 'captured' "
                      "WHERE id = %s AND __(1)__ "
                      "RETURNING amount_minor", (hold_id,)).fetchone()
    if row is None:
        return False
    amount = row[0]
    cur.execute("UPDATE wallet_balance SET posted_minor = posted_minor - %s, "
                "held_minor = held_minor - %s WHERE account_id = 'wallet:ana'",
                (amount, amount))
    fee = amount // 10
    post(cur, f"capture-{hold_id}", [("wallet:ana", amount),
         ("seller_payable", -(amount - fee)), ("fee_revenue", -fee)])
    return True

def release(cur, hold_id):
    row = cur.execute("UPDATE hold SET status = 'released' "
                      "WHERE id = %s AND __(2)__ RETURNING amount_minor",
                      (hold_id,)).fetchone()
    if row is None:
        return False
    cur.execute("UPDATE wallet_balance SET held_minor = held_minor - %s "
                "WHERE account_id = 'wallet:ana'", (row[0],))
    return True

# One row per hold that is wrong. || joins text.
HOLD_MISMATCH = """
SELECT h.id, h.status FROM hold h
WHERE h.status = 'active'
   OR (SELECT COUNT(*) FROM journal_entry e WHERE e.business_ref = 'capture-' || h.id)
      <> CASE WHEN h.status = 'captured' THEN __(3)__ ELSE __(4)__ END"""

def race_trial():
    reset()
    with psycopg.connect(DSN) as conn:
        for _ in range(3):
            hold_atomic(conn.cursor(), 3000)
        ids = [r[0] for r in conn.execute("SELECT id FROM hold")]
    jobs = [once(fn, h) for h in ids for fn in (capture, release)]
    results = run_together(jobs)
    found = [repr(r) for r in results if isinstance(r, Exception)]
    winners = sum(r is True for r in results)
    if winners != len(ids):
        found.append(f"winners={winners}")
    with psycopg.connect(DSN) as conn:
        for sql in (UNBALANCED, WALLET_BROKEN, HOLD_MISMATCH):
            found += [str(tuple(map(str, r))) for r in conn.execute(sql)]
    return found

bad = sum(bool(race_trial()) for _ in range(100))
print(f"{bad}/100 trials failed")
```

> [!check]- Answer & Why  
> **(1)** `status = 'active' AND expires_at > now()`. The status test picks a single winner. The time test stops capture of an expired hold, and it sits inside the write so there is no gap.
>
> **(2)** `status = 'active'`. Without it, a release could "cancel" a captured hold and subtract the held amount twice.
>
> **(3)** `1`, **(4)** `0`. A captured hold has exactly one capture entry and a released hold has none. This catches status and money disagreeing.
>
> My run: `0/100 trials failed`. I then replaced capture's conditional update with "SELECT the active hold, then UPDATE by id": **100 of 100 trials failed**. The table rule rejected a negative `held_minor`, which appeared as a worker error. The same rule never fired in Step 5. Table rules catch some races, not all.

### Boundary Conditions & Failure Modes

#### False passes: the harness is green but the code is wrong

- **The workers take turns.** A shared connection, or a connection pool (a reusable set of connections) smaller than the worker count, removes the overlap.
- **The test database behaves differently.** Another engine or isolation level may lock differently. Test on the engine and settings you deploy.
- **You test a copy.** Fire the real application function, not SQL retyped into the test.
- **The workload is too polite.** Holds alone will not expose a bug between holds and spends. Mix every writer of the same money.
- **You check only safety.** "Nothing overspent" passes when everything was declined or crashed.

#### What this harness cannot show

- **Exact ordering.** A barrier lines up the starts. It does not control what happens after them.
- **Crashes.** It does not stop a process halfway. The crash window needs its own test that kills the process.
- **External providers.** Your database transaction covers your database only. Card and wallet APIs generally do not let you include them in an all-or-nothing commit across both systems (called two-phase commit). A green harness says nothing about the money on their side.
- **Delivery between systems.** Duplicate webhook deliveries and dual writes (database commit plus message publish) need their own failure tests.

#### A variation that changes the assertion

If you race capture against an **expiry job** instead of release, "exactly one winner" is too strong. The job can run just before expiry and do nothing, while the capture runs just after and is refused. The correct rule is **at most one winner**, and a later run of the job must end the leftover hold. Assert both.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: transfers in both directions  
> Ana and Ben each have `10000`. Twenty workers transfer `1000` at once: ten from Ana to Ben, ten from Ben to Ana. Each transfer updates both wallet rows and posts one journal entry. Write the expected outcome, the assertions, the control, and the failure you would expect if the control were incomplete.

> [!check]- Answer & Why  
> **Expected:** all 20 succeed, since even ten in one direction first can be covered. Both wallets end at `10000`.
>
> **Assertions:** 20 `True` results; no worker errors; 20 transfer entries, each summing to zero; both caches match the journal; the two balances total `20000`.
>
> **Control:** an atomic conditional update for each debit, **plus consistent lock ordering**. Always update the wallets in account-id order. If the debit is refused after the credit was applied, raise an error so the whole transaction rolls back.
>
> 
>
```python
steps = sorted([(src, debit), (dst, credit)])   # debit and credit are functions
for _, step in steps:
    step()
```
>
> **Failure without ordering:** deadlock. One transfer holds Ana and wants Ben while another holds Ben and wants Ana. In my run, the unordered version had deadlock errors in **20 of 20 trials** while the wallet checks stayed clean, because rollback protected the money. Only collecting worker errors caught it. The ordered version had errors in 0 of 20.

> [!question] Transfer: the clinic voucher cap  
> A sponsor funds clinic vouchers from one shared budget. Each patient may redeem at most **2 per day**. Each redemption inserts a new row; there is no per-patient-per-day total. A colleague says: "I added `FOR UPDATE` to the query that reads today's redemption rows, and my test passed."
>
> Is the code safe? Design the harness and choose the controls.

> [!check]- Answer & Why  
> **Not safe.** `FOR UPDATE` locks rows that exist. It cannot block the **insert** of a new row, and with no rows yet it locks nothing. This is the multi-row limit problem. One passing test is weak evidence.
>
> **Harness:** one worker per request, released by a barrier. Send many requests for the same patient and also for many patients, with a budget smaller than total demand, so both limits are under pressure.
>
> **Assertions:** no patient and day with more than 2 rows; budget spent equals redemptions × voucher value in the journal; the cached budget matches the journal and is not negative; `True` results equal new rows; the exact number of successes matches what you calculated beforehand; no errors.
>
> **Controls:**
>
> - *Daily cap:* lock the **patient's row** with `FOR UPDATE`, then count in a following statement, then insert. All of that patient's requests pass through one row. Under READ COMMITTED the count sees what the previous holder committed. Contention is low, because one patient sends few requests.
> - *Budget:* one hot row shared by everyone, so use an atomic conditional update. Keep the order fixed (patient, then budget) and roll back everything if the budget refuses.
>
> SERIALIZABLE with a retry wrapper is also a correct option, but with a hot budget row, expect many retries.
>
> In a test of the cap alone, 20 simultaneous requests for one patient, 100 trials: no lock failed 100, locking the redemption rows failed 100, locking the patient row failed 0.

### Retention Anchors

**Decision triggers**

- "Two requests could touch this value" → write a barrier test.
- "The rule fits one row's `WHERE`" → atomic conditional update.
- "I must read, then decide, on a hot row" → `SELECT FOR UPDATE`.
- "Conflicts are rare" → a version column is reasonable.
- "The rule counts rows that may not exist yet" → a shared parent row, or SERIALIZABLE with retry.

**Invariants to assert after every trial**

- Each entry sums to zero per currency.
- Cached posted equals the journal, and cached held equals the active holds.
- Active holds never exceed the journal balance.
- Every "yes" has a record, and the number of successes is exactly what you predicted.
- No worker error went unexplained.

**The procedure:** predict, reset, release together, wait for all, check independent sources, see the broken version fail, fix, repeat many times, justify the control.

**Error traps**

- "It passed once, so the race is gone."
- "The balance column looks fine."
- "Nothing overspent", when nothing succeeded either.
- "`FOR UPDATE` protects rows I have not inserted yet."
