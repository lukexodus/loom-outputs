## Gates, Quarantine and Circuit Breakers

### Advance Organizer

**Goal.** Build a **promotion gate**, the step that decides whether newly arrived data may move into the tables consumers read. It publishes only audited data, isolates bad records and stops on a serious contract breach.

**Prerequisites**

- **ch07.it06:** raw changes (bronze) become latest-per-key clean rows (silver) and then consumer-ready results (gold).
- **ch07.it04:** a data contract states shape, meaning, quality, freshness, an owner and what happens on violation.
- **Reconnect:** this is the full-copy atomic publish from ch01.it02, with the executable expectations of ch07.it02 run *before* the publish.

**When it applies:** wherever a wrong value in a published table costs more than a short delay.

#### Start from the incidents

A **batch** is the set of changes processed together.

| Incident | What consumers saw | First line of defence | What a gate adds |
| --- | --- | --- | --- |
| Producer renames `amount_cents`; a lenient decoder fills nulls | Revenue collapses | Strict decoding, registration gate | Stops a batch full of nulls |
| A retry redelivers orders into an append-only table | Revenue counted twice | Idempotent upsert by business key | Totals reconciliation catches the excess |
| Late, out-of-order events overwrite a daily total with a partial one | A past day's total shrinks | Event-time windows and recomputation | Audits the restated result |
| Heavy polling queries slow the application database | OLTP writes stall | Log-based CDC | Nothing; the gate must not query the source heavily |
| Producer switches from cents to whole units | Amounts shrink 100-fold | Contract meaning rules | **Stops it on a baseline comparison** |

Two traps sit behind these rows:

- Delivery alone does not give an exactly-once result. The effect happens once only when the **sink** (the receiving table) is idempotent.
- Polling `updated_at` does not see hard-deleted rows, because no row remains to return.

> [!question] Entry Prediction  
> A batch holds four valid-looking orders sent in whole units instead of cents, plus one order for a customer that does not exist.
>
> - **Pipeline X** filters invalid rows with `WHERE`, then loads the rest.
> - **Pipeline Y** loads everything, runs checks afterwards and alerts someone.
>
> What does each catch, and what do consumers see? Would matching row counts between source and target prove the load correct?

> [!check]- Answer & Why  
> **X** drops the unknown-customer order with no record of it, so revenue is short and nobody can list what is missing. The unit-changed rows pass any "amount is positive" filter.
>
> **Y** may detect problems, but consumers can read the wrong rows from the moment of publishing until the repair.
>
> **Row counts prove nothing about the unit change.** Four rows went in and four came out, each with a wrong meaning.

### Conceptual Why + Worked Example

#### Idea 1: Write-audit-publish

**Write-audit-publish (WAP)** has three steps:

1. **Write** the proposed result into a **staging table**, a private table consumers never read.
2. **Audit** it with executable checks.
3. **Publish** it atomically, only if the audit passes.

The order matters because an alert cannot take back a read.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant T as Published table
    participant C as Consumers
    participant O as On-call person
    Note over P,O: Alert after publishing
    P->>T: publish wrong data
    T->>C: dashboard and ML feature job read it
    P->>O: check fails, send alert
    Note over C: wrong values already used
    Note over P,O: Block before publishing
    P->>P: audit of staged data fails
    P->>O: stop and send alert
    T->>C: last audited version, older but trusted
```

#### Idea 2: Quarantine table

A **quarantine table** holds records that failed a rule, together with the reason, the source position and a status (`open`, `released` or `superseded`, meaning a newer change replaced it).

Silently filtering a bad row does not keep a pipeline healthy. It turns a visible error into missing data. The invariant is that **nothing disappears**. For the latest change of each key in a batch:

$$
\text{keys in batch} = \text{upserted} + \text{deleted} + \text{quarantined}
$$

Earlier versions and redeliveries of a key are replaced by its latest change, and all of them remain in bronze.

#### Idea 3: Circuit breaker, halt or continue

A **circuit breaker** is a stored switch that stops publishing after a serious failure. The name comes from electrical breakers: **closed** means data flows, **open** means it is stopped until the cause is dealt with.

The decision turns on whether the damage is isolated or systemic.

| Finding | Scope | Action |
| --- | --- | --- |
| One row breaks a domain or referential rule | Row | Quarantine it and continue |
| Too large a share of rows fail | Batch | Halt: the fault is probably upstream |
| Totals disagree with the source | Batch | Halt: rows were lost or invented |
| Values shift sharply against history | Batch | Halt: each row may look valid alone |
| Duplicate delivery | Expected | Absorb with idempotent apply |
| Late event | Expected | Follow the lateness policy |

#### The whole gate

```mermaid
flowchart TD
    B["Bronze: capture keeps appending raw changes"] --> W["Write: latest change per key into staging"]
    W --> R{"Passes row rules?"}
    R -- no --> Q["Staged quarantine with reason"]
    R -- yes --> K["Candidate: published rows plus good changes"]
    Q --> A{"Batch audit passes?"}
    K --> A
    A -- yes --> P["One transaction: silver, gold, quarantine, cursor"]
    A -- no --> H["Open breaker: publish nothing, keep cursor, alert"]
```

**Put the breaker at promotion, not at capture.** If the CDC consumer stops, its replication slot makes the OLTP database retain log, which can fill the disk and take down the application. Capture should keep persisting to bronze and then acknowledging while promotion is halted.

#### Worked example: contract

| Rule | Level | On failure |
| --- | --- | --- |
| `amount_cents` is a positive integer | Row | Quarantine |
| `customer_id` exists | Row | Quarantine |
| Row count and amount sum match the source at the batch's end position | Batch | Halt |
| At most 25% of keys fail row rules (loose, for tiny batches) | Batch | Halt |
| Average new amount is 0.5 to 2 times the published average | Batch | Halt |

The code uses SQLite, which ships with Python and needs no server. Save the next five blocks, in order, as `gate.py`.

#### Step 1: separate published, staged and quarantined data

```python
import sqlite3

MAX_BAD_FRACTION = 0.25
# isolation_level=None: this script issues BEGIN and COMMIT itself.
db = sqlite3.connect(":memory:", isolation_level=None)
db.executescript("""
CREATE TABLE customers (customer_id INTEGER PRIMARY KEY);
-- Bronze: append-only, never edited.
CREATE TABLE raw_changes (raw_id INTEGER PRIMARY KEY, pos INTEGER, op TEXT,
  order_id INTEGER, customer_id INTEGER, amount_cents INTEGER);
-- Published: the only tables consumers read.
CREATE TABLE silver_orders (order_id INTEGER PRIMARY KEY, customer_id INTEGER,
  amount_cents INTEGER, pos INTEGER);
CREATE TABLE gold_revenue (order_count INTEGER, revenue_cents INTEGER);
-- Staging: private to the gate.
CREATE TABLE staged_latest (pos INTEGER, op TEXT, order_id INTEGER PRIMARY KEY,
  customer_id INTEGER, amount_cents INTEGER);
CREATE TABLE candidate_orders (order_id INTEGER PRIMARY KEY, customer_id INTEGER,
  amount_cents INTEGER, pos INTEGER);
CREATE TABLE staged_quarantine (pos INTEGER, order_id INTEGER,
  customer_id INTEGER, amount_cents INTEGER, reason TEXT);
-- Durable record of rejects and gate state.
CREATE TABLE quarantine (pos INTEGER, order_id INTEGER, customer_id INTEGER,
  amount_cents INTEGER, reason TEXT, status TEXT DEFAULT 'open',
  PRIMARY KEY (pos, order_id));
CREATE TABLE pipeline_state (published_through INTEGER, breaker TEXT,
  halt_reason TEXT);

INSERT INTO pipeline_state VALUES (104, 'closed', NULL);
INSERT INTO customers VALUES (10), (11), (12);
INSERT INTO silver_orders VALUES (1,10,5000,101), (2,11,7500,102),
  (3,10,6000,103), (4,12,5500,104);
INSERT INTO gold_revenue VALUES (4, 24000);
""")

def one(sql):
    return db.execute(sql).fetchone()[0]
```

`published_through` is this layer's **recovery watermark**: the last source position whose effects consumers can see. A restart resumes after it.

#### Step 2: write the candidate

```python
def write(lo, hi):
    db.execute("BEGIN IMMEDIATE")   # take SQLite's write lock now
    for table in ("staged_latest", "candidate_orders", "staged_quarantine"):
        db.execute(f"DELETE FROM {table}")   # safe to rerun
    # Latest change per key; raw_id breaks ties between redeliveries.
    db.execute("""
        INSERT INTO staged_latest
        SELECT pos, op, order_id, customer_id, amount_cents
        FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY order_id
                         ORDER BY pos DESC, raw_id DESC) AS rn
              FROM raw_changes WHERE pos > ? AND pos <= ?)
        WHERE rn = 1""", (lo, hi))
    # Row rules. Deletes carry no amount, so they are exempt.
    db.execute("""
        INSERT INTO staged_quarantine
        SELECT l.pos, l.order_id, l.customer_id, l.amount_cents,
               CASE WHEN c.customer_id IS NULL THEN 'unknown_customer'
                    ELSE 'bad_amount' END
        FROM staged_latest l
        LEFT JOIN customers c ON c.customer_id = l.customer_id
        WHERE l.op <> 'd'
          AND (c.customer_id IS NULL
               OR typeof(l.amount_cents) <> 'integer'
               OR l.amount_cents <= 0)""")
    # Candidate = exactly what readers would see after publishing.
    db.execute("INSERT INTO candidate_orders SELECT * FROM silver_orders")
    db.execute("""DELETE FROM candidate_orders WHERE order_id IN
                  (SELECT order_id FROM staged_latest WHERE op = 'd')""")
    db.execute("""
        INSERT INTO candidate_orders
        SELECT l.order_id, l.customer_id, l.amount_cents, l.pos
        FROM staged_latest l
        LEFT JOIN staged_quarantine q ON q.order_id = l.order_id
        WHERE l.op <> 'd' AND q.order_id IS NULL
        ON CONFLICT (order_id) DO UPDATE SET
            customer_id = excluded.customer_id,   -- excluded = incoming row
            amount_cents = excluded.amount_cents,
            pos = excluded.pos
        WHERE excluded.pos > candidate_orders.pos""")
    db.execute("COMMIT")
```

- **Why copy the published table?** The audit then inspects the real outcome, including deletes and updates.
- **Why commit staging?** If the audit fails, the candidate and its rejects remain available to inspect.
- **What happens to a key with a bad update?** Its last good published version stays, and the open quarantine entry records that this version is behind the source.

#### Step 3: audit

The reconciliation must count quarantined records, or every reject would look like data loss. So the gate compares the source with the candidate rows that have no open reject, plus the open rejects themselves. `UNION ALL` stacks result lists and keeps every row.

```python
# Open rejects as they will be after publishing.
OPEN_AFTER = """
    SELECT order_id, amount_cents FROM quarantine
    WHERE status = 'open'
      AND order_id NOT IN (SELECT order_id FROM staged_latest)
    UNION ALL
    SELECT order_id, amount_cents FROM staged_quarantine"""

def audit(source_count, source_sum):
    problems = []
    # A. Conservation: every source row is publishable or quarantined.
    accounted = db.execute(f"""
        SELECT COUNT(*), SUM(amount_cents) FROM (
            SELECT order_id, amount_cents FROM candidate_orders
            WHERE order_id NOT IN (SELECT order_id FROM ({OPEN_AFTER}))
            UNION ALL {OPEN_AFTER})""").fetchone()
    if accounted != (source_count, source_sum):
        problems.append(
            f"source {(source_count, source_sum)} != accounted {accounted}")
    # B. Many rejects suggest a systemic fault.
    keys = one("SELECT COUNT(*) FROM staged_latest")
    bad = one("SELECT COUNT(*) FROM staged_quarantine")
    if keys and bad / keys > MAX_BAD_FRACTION:
        problems.append(f"{bad}/{keys} keys failed row rules")
    # C. Meaning: new good amounts against published history.
    new_avg = one("""SELECT AVG(l.amount_cents) FROM staged_latest l
        LEFT JOIN staged_quarantine q ON q.order_id = l.order_id
        WHERE l.op <> 'd' AND q.order_id IS NULL""")
    old_avg = one("SELECT AVG(amount_cents) FROM silver_orders")
    if new_avg is not None and old_avg:
        ratio = new_avg / old_avg
        if not 0.5 <= ratio <= 2.0:
            problems.append(f"average amount ratio {ratio:.3f}")
    return problems
```

The source totals are inputs. Measure them at exactly the batch's end position, which must be a source-transaction boundary.

#### Step 4: publish or halt

```python
def rebuild_gold():
    db.execute("DELETE FROM gold_revenue")
    db.execute("""INSERT INTO gold_revenue
                  SELECT COUNT(*), SUM(amount_cents) FROM silver_orders""")

def publish(hi):
    db.execute("BEGIN IMMEDIATE")
    db.execute("""UPDATE quarantine SET status = 'superseded'
                  WHERE status = 'open'
                    AND order_id IN (SELECT order_id FROM staged_latest)""")
    db.execute("""INSERT INTO quarantine
                    (pos, order_id, customer_id, amount_cents, reason)
                  SELECT * FROM staged_quarantine WHERE true
                  ON CONFLICT (pos, order_id) DO NOTHING""")
    db.execute("DELETE FROM silver_orders")
    db.execute("INSERT INTO silver_orders SELECT * FROM candidate_orders")
    rebuild_gold()
    db.execute("UPDATE pipeline_state SET published_through = ?", (hi,))
    db.execute("COMMIT")

def run_gate(hi, source_count, source_sum):
    lo, breaker = db.execute(
        "SELECT published_through, breaker FROM pipeline_state").fetchone()
    if breaker == "open":
        return "BLOCKED: breaker is open"
    if hi <= lo:
        return "NO-OP: already published"
    try:
        write(lo, hi)
        problems = audit(source_count, source_sum)
        if problems:
            reason = "; ".join(problems)
            # Committed on its own, so no rollback can erase the halt.
            db.execute(
                "UPDATE pipeline_state SET breaker='open', halt_reason=?",
                (reason,))
            return "HALT: " + reason
        publish(hi)
    except Exception:
        if db.in_transaction:
            db.execute("ROLLBACK")
        raise
    return f"PUBLISHED through {hi}"
```

Data, rejects and cursor commit together. This code assumes **one gate run at a time**.

| Crash point | State left behind | On rerun |
| --- | --- | --- |
| During write | Staging transaction rolls back | Rebuilds the candidate |
| After write or during audit | Staging only | Rebuilds and audits again |
| Failed audit, breaker not yet saved | Cursor unchanged | Fails again, then opens the breaker |
| During publish | Nothing published | Repeats the run |
| After publish commits | Cursor advanced | No-op |

#### Step 5: drive three situations

```python
def capture(*events):   # stands in for the CDC consumer writing bronze
    db.executemany("""INSERT INTO raw_changes
        (pos, op, order_id, customer_id, amount_cents)
        VALUES (?,?,?,?,?)""", events)

def show(label, result):
    gold = db.execute("SELECT * FROM gold_revenue").fetchone()
    print(f"{label:8} {result} | gold={gold}")

# Batch A: a redelivery, an unknown customer and a delete.
capture((105,"c",5,11,6500), (105,"c",5,11,6500), (106,"u",2,11,8000),
        (107,"c",6,99,4000), (108,"c",7,12,7000), (109,"d",4,None,None))
show("A", run_gate(109, 6, 36500))
show("A rerun", run_gate(109, 6, 36500))

# Batch B: the producer silently switches to whole units.
capture((110,"c",8,10,60), (111,"c",9,11,75),
        (112,"c",10,12,55), (113,"u",1,10,50))
show("B", run_gate(113, 9, 31740))
show("B rerun", run_gate(113, 9, 31740))

# The producer emits corrections; an operator then closes the breaker.
capture((114,"u",8,10,6000), (115,"u",9,11,7500),
        (116,"u",10,12,5500), (117,"u",1,10,5000))
db.execute("UPDATE pipeline_state SET breaker='closed', halt_reason=NULL")
show("B fixed", run_gate(117, 9, 55500))
```

Output:

```text
A        PUBLISHED through 109 | gold=(5, 32500)
A rerun  NO-OP: already published | gold=(5, 32500)
B        HALT: average amount ratio 0.009 | gold=(5, 32500)
B rerun  BLOCKED: breaker is open | gold=(5, 32500)
B fixed  PUBLISHED through 117 | gold=(8, 51500)
```

**Reading the results**

- **A:** one of five keys failed (20%), so the gate continued. Published 32500 plus quarantined 4000 equals the source's 36500.
- **A rerun:** the cursor makes a repeat harmless.
- **B:** every row rule passed, and **source count and sum matched**. That proves a faithful copy, not correct meaning. The baseline caught an average of 60 against 6500.
- **A schema registry would also pass B**, because the field is still an integer.
- **B fixed:** latest-per-key picked the corrected values. Bronze still holds the wrong ones as evidence.

### Faded Example

Customer 99 now arrives, so order 6 was correct all along. Complete the four blanks to **release** it.

```python
def release(pos, order_id):
    db.execute("BEGIN IMMEDIATE")
    row = db.execute("""SELECT customer_id, amount_cents FROM quarantine
        WHERE pos=? AND order_id=? AND ____1____""",
        (pos, order_id)).fetchone()
    if row is None:
        db.execute("ROLLBACK")
        return "nothing to release"
    customer_id, amount = row
    if ____2____:
        db.execute("ROLLBACK")
        return "still invalid"
    db.execute("""INSERT INTO silver_orders VALUES (?,?,?,?)
        ON CONFLICT (order_id) DO UPDATE SET
          customer_id=excluded.customer_id,
          amount_cents=excluded.amount_cents, pos=excluded.pos
        WHERE ____3____""", (order_id, customer_id, amount, pos))
    rebuild_gold()
    ____4____
    db.execute("COMMIT")
    return "released"
```

> [!question] Fill blanks 1 to 4  
> Then predict: if order 6 had been deleted at the source and that delete published before the release, which line protects you?

> [!check]- Answer & Why  
> **Blank 1:** `status='open'`. Released and superseded entries must not be applied again.
>
> **Blank 2:** release must re-run the row rules, not bypass them.
>
> 
>
```python
db.execute("SELECT 1 FROM customers WHERE customer_id=?",
           (customer_id,)).fetchone() is None \
    or not isinstance(amount, int) or amount <= 0
```
>
> **Blank 3:** `excluded.pos > silver_orders.pos`. An older rejected version must not replace a newer published one.
>
> **Blank 4:** mark the entry in the same transaction as the data.
>
> 
>
```python
db.execute("UPDATE quarantine SET status='released' "
           "WHERE pos=? AND order_id=?", (pos, order_id))
```
>
> **The delete case:** blank 1 protects you, because publishing the delete marked the entry `superseded`. The position guard cannot help, since no row remains to compare against.
>
> **Check:** after adding customer 99, `release(107, 6)` gives gold `(9, 55500)`, equal to the source at position 117. A second call returns `nothing to release`. Release moved a record; it did not create one.

### Boundary Conditions & Failure Modes

#### Where the checks can be fooled

| Blind spot | Example | Mitigation |
| --- | --- | --- |
| Averages dilute partial damage | If only orders 8 and 9 had been corrected, the batch average would be 3401.25, ratio 0.52: **it passes with two bad rows** | Add plausible per-row ranges; count outliers |
| Source totals share the source's mistake | Batch B reconciles perfectly | Add meaning rules and history comparisons |
| No history | First load has no baseline | Use contract ranges and a reviewed first publish |
| Real business change | A large sale shifts amounts | Human override, recorded with who, why and which check |
| Slow drift | Small shifts each batch never cross the limit | Compare against a longer trailing baseline |
| Tiny batches | One bad key in three is 33% | Require both a minimum count and a fraction |

#### Where the design can break

| Condition | Consequence | Handling |
| --- | --- | --- |
| Halt outlasts bronze retention | Held changes are lost | Retain beyond the longest halt; detect gaps and re-snapshot |
| Two gate runs overlap | One audits, then publishes the other's staging | Hold one lock for the whole run (PostgreSQL: an advisory lock, a named lock your code chooses) |
| Related tables pass separate gates | Orders publish while their payments are halted | Publish tables sharing an invariant as one unit |
| Gold adds joins | One-to-many fan-out inflates totals after the silver audit | Audit gold before committing it |
| Large silver table | Full candidate copy is too slow | Stage changed keys only, but audit the resulting combined state |
| Release while the breaker is open | A held newer change may already replace the value | Refuse releases until the halt is resolved |
| Quarantine is never reviewed | Silent dropping with an extra table | Assign an owner, alert on entry age, restrict access to personal data |

**PostgreSQL publishing notes**

- Replace rows with `DELETE` and `INSERT` in one transaction. `TRUNCATE` can show an empty table to a transaction whose snapshot predates it.
- A reader running several queries can straddle a publish. Use a `REPEATABLE READ` transaction, which gives all its queries one snapshot.

**Freshness:** a halt trades freshness for trust. Expose the breaker state and publish position so consumers know the data is old.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: halt or continue?  
> The breaker opens on rejects only when **more than 1% of keys fail and at least 5 keys fail**. Judge each batch independently, starting with the breaker closed. Every key is an upsert.
>
| Batch | Changed keys | Row-rule failures | Totals reconcile? |
| --- | --- | --- | --- |
| P | 2,000 | 12 | Yes |
| Q | 2,000 | 31 | Yes |
| R | 40 | 1 | Yes |
| S | 2,000 | 0 | No, source has 3 extra rows |
>
> For each, state what is published and quarantined, and whether the cursor moves. Does the CDC consumer stop for any of them?

> [!check]- Answer & Why
>
| Batch | Decision | Published / quarantined | Cursor | Why |
| --- | --- | --- | --- | --- |
| P | Continue | 1,988 / 12 | Moves | 0.6% is below the fraction limit |
| Q | Halt | 0 / 0 (rejects stay staged) | Holds | 1.55% and 31 keys exceed both limits |
| R | Continue | 39 / 1 | Moves | 2.5%, but fewer than 5 keys |
| S | Halt | 0 / 0 | Holds | Conservation fails, whatever the row results |
>
> The CDC consumer stops for **none** of them. It keeps filling bronze, so the source log is not held back by a promotion problem.

> [!question] Transfer: the vanishing catalogue  
> A published product table has 50,000 rows. A faulty producer script hard-deletes 20,000 of them. Every delete event is well formed, and source totals match the candidate. Do the worked example's checks stop it? What would you add? Would polling `updated_at` have helped?

> [!check]- Answer & Why  
> **Nothing in the worked example stops it.** Deletes are exempt from row rules, reconciliation agrees because the source really lost the rows, and the baseline examines only new values.
>
> **Add a batch rule on delete volume:** here $20{,}000 / 50{,}000 = 40\%$. With a limit such as 5%, open the breaker. Do not quarantine some of the deletes and publish the rest, because that can leave a state that never existed at the source. Confirm intent with the producer, then either record an override or wait for restoring changes.
>
> **Polling would be worse:** it never sees hard deletes, so the target silently keeps 20,000 ghost rows.

### Retention Anchors

**Decision triggers**

- A consumer can read it: **audit before publishing**.
- Damage is isolated to identifiable rows: **quarantine and continue**.
- Completeness or meaning of the whole batch is in doubt: **halt**.
- Data is duplicated or late: apply the **idempotency or lateness policy**, not quarantine by default.

**Invariants**

- Consumers read only audited data.
- Every batch key is upserted, deleted or visibly quarantined.
- Published data, rejects and cursor commit together.
- A halt survives restarts, and capture continues through it.
- Bronze is never edited to make a check pass.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "Dropping bad rows keeps us healthy" | It hides loss |
| "An alert is as good as a block" | Consumers may read before anyone responds |
| "Row counts match, so the data is right" | Counts cannot see wrong meaning |
| "Delivery is exactly-once, so the sink can simply append" | Make the sink idempotent |
| "`updated_at` polling captures every change" | It misses hard deletes and collapses intermediate states |
| "The schema check passed" | A compatible type can carry a new unit |
