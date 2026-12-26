## Bronze, Silver and Gold as Trust Boundaries

### Advance Organizer

You can capture changes from a database, survive duplicates and late events, and write a data contract. This unit answers the next question: **where is each of those jobs done, and when data turns out wrong, what can you recompute?**

- **From ch07.it04 (Writing the Data Contract):** a data contract states the promised shape, meaning, quality and freshness of data, who owns it, and what happens on a violation.
- **From ch03.it06 (Build a CDC Reader):** your reader takes committed changes from the database log, persists them, and only then acknowledges their position.

#### Four broken pipelines

A shop's **OLTP** database (the one serving live checkouts) feeds a revenue dashboard.

| Incident | What happened | What people saw |
| --- | --- | --- |
| **A. Silent schema drift** | A migration renamed `amount` to `total_amount`. The job ran `row.get("amount")`, got `None`, and `SUM` skipped it. | Revenue quietly fell. No error. |
| **B. Duplicates after retry** | A consumer wrote a change, crashed before acknowledging, and received it again. | Revenue was inflated. |
| **C. Late, out-of-order event** | A Monday order reached the pipeline after Monday's total was computed. | Monday stayed short. |
| **D. Lock-heavy polling** | A polling job ran `SELECT ... FOR SHARE` inside a long transaction. | Checkout updates to those rows waited. |

Incidents A to C need a place to **stop** bad data and a stored copy to **recompute from**. Incident D is different: log-based CDC (change data capture) fixes it at ingestion. Layering alone does not.

#### Three new terms

- A **trust boundary** is a line data crosses only after passing stated checks. Each side promises something different.
- **Bronze**, **silver** and **gold** are the three layers: raw, cleaned, and ready for consumers. This naming is often called the **medallion architecture**.
- **Immutable** means you may add records but not edit existing ones.

> [!question] Entry Prediction  
> A pipeline stores three tables: every raw change received, the current cleaned orders, and daily revenue. The source database has already been told it may discard its log for everything received.
>
> You lose exactly one table. For each of the three, can you rebuild it **exactly**? Write down three answers before reading on.

> [!check]- Answer & Why
>
> - **Daily revenue:** yes, recompute it from the cleaned orders.
> - **Cleaned orders:** yes, replay the raw changes through the cleaning rules.
> - **Raw changes:** no. The source may have discarded that history. A new snapshot shows only what exists now, not earlier values or past deletes.
>
> The answer depends on what each table was **derived from**, and whether that input still exists.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: seven received changes

Days are UTC dates of the order time, `ordered_at`. In the operation column, `c` is insert, `u` is update and `d` is delete. A change's **position** is its commit position in the log plus its sequence number inside that transaction.

| Arrival | Position | Op | Order | Content | What is odd |
| --- | --- | --- | --- | --- | --- |
| 1 | (100,1) | c | 1 | amount 500, paid, Mon 2 Mar 09:00 |  |
| 2 | (200,1) | c | 2 | amount 300, pending, Mon 2 Mar 23:58 |  |
| 3 | (300,1) | u | 2 | amount 300, paid |  |
| 4 | (300,1) | u | 2 | amount 300, paid | redelivered |
| 5 | (400,1) | c | 3 | amount 200, paid, Tue 3 Mar 08:00 |  |
| 6 | (500,1) | d | 3 | key only | delete |
| 7 | (600,1) | c | 4 | **total_amount** 450, paid, Mon 2 Mar 22:00 | late and renamed |

> [!question] Predict the naive total  
> A job sums `row.get("amount")` over every received row whose status is `paid`, grouped by day. What does it report for Monday and Tuesday? What is correct?

> [!check]- Answer & Why
>
| Day | Naive | Correct |
| --- | --- | --- |
| Mon 2 Mar | 500 + 300 + 300 = **1100** | 500 + 300 + 450 = **1250** |
| Tue 3 Mar | **200** | **0** |
>
> The duplicate adds 300, the rename hides 450, and the delete is ignored. Errors in opposite directions partly cancel, so 1100 looks plausible.

#### Representational: three rooms with guarded doors

<!-- tapestry-visual:start id=ch07.it05.ch07-it05-v1 -->
![Three rooms in a row. A change feed delivers records into a sealed archive labeled bronze. Copies pass an inspection desk into a cleaning workshop labeled silver, with a side bay for rejected items, then pass another inspection into a public showroom labeled gold.](Attachments/ch07_it05_ch07_it05_v1.jpg)
*Originals stay in the archive; checked, derived copies move forward through guarded doors.*
<!-- tapestry-visual:end id=ch07.it05.ch07-it05-v1 -->

**How the picture maps:** bronze is the sealed archive, silver the workshop, gold the showroom, and the doorway inspections are contract checks. **Where it breaks:** real objects move from room to room, but data is *derived*. The original stays in bronze. "Sealed" also does not mean closed: new records keep arriving, but old ones are not altered.

| Layer | One row means | Work done here | Check at the entrance | Rebuilt from |
| --- | --- | --- | --- | --- |
| **Bronze** | One change, as received | Append payload, position, operation, schema ID | Is the envelope complete and storable? | Not rebuildable from downstream |
| **Silver** | One order, current state | Decode, rename and convert to one convention, apply by position, mark deletes | Shape, types, allowed values, references | Bronze + silver rules |
| **Gold** | One answer a consumer asks for, such as a day | Join, filter, aggregate | Business invariants, totals, baselines | Silver + gold rules |

"Cleaned and conformed" describes silver. **Conformed** means the same names, types, units and codes, whichever source or schema version the record came from.

#### Abstract: the rebuild invariant

Let $B$ be the bronze records, $f$ the silver rules and $g$ the gold rules:

$$
S = f(B) \qquad G = g(S) = g(f(B))
$$

A redelivered copy must not change the result:

$$
f(B \text{ with redelivered copies}) = f(B)
$$

> **Invariant:** bronze records what arrived and is not edited. Everything downstream is derived from the layer before it, by rules you have kept. So any downstream table can be discarded and recomputed, as long as its input and its rules survive.

---

### First-Principles Mechanism & Misconceptions

#### Why bronze comes first

The CDC reader follows one order: **append, commit, then acknowledge**.

```python
def handle(changes, end_position):
    for change in changes:
        append_to_bronze(change)   # store it as received
    db.commit()                    # now it survives a crash
    acknowledge(end_position)      # only now may the source discard log
```

This fragment shows ordering only; `append_to_bronze` and `acknowledge` stand for your reader's code.

- A crash before the commit means the source sends the changes again. Nothing is lost.
- A crash after the commit but before the acknowledgement also causes redelivery. Bronze now holds a duplicate, which silver must absorb.
- The restart position advances when **bronze** is safe, not when silver succeeds. A broken silver rule therefore does not build up log at the source, provided ingestion runs independently of the transformation.
- After acknowledgement, bronze may be your **only copy of that history**. Back it up like a database.

Silver keeps its own progress marker over bronze, committed atomically with its data.

#### Worked example: build, lose, rebuild

This runs with Python's built-in `sqlite3`. **Step 1** creates the layers. Silver keeps each row's position, so an older copy cannot overwrite newer state.

```python
import json
import sqlite3

db = sqlite3.connect(":memory:")
cur = db.cursor()
cur.executescript("""
CREATE TABLE bronze_orders (
  arrival INTEGER PRIMARY KEY, commit_lsn INTEGER NOT NULL,
  seq INTEGER NOT NULL, op TEXT NOT NULL,
  schema_id INTEGER NOT NULL, payload TEXT NOT NULL);
CREATE TABLE silver_orders (
  order_id INTEGER PRIMARY KEY, amount INTEGER, status TEXT,
  ordered_at TEXT, is_deleted INTEGER NOT NULL,
  commit_lsn INTEGER NOT NULL, seq INTEGER NOT NULL);
CREATE TABLE gold_daily_revenue (
  day TEXT PRIMARY KEY, paid_orders INTEGER NOT NULL,
  revenue INTEGER NOT NULL);
""")
```

**Step 2** loads bronze exactly as received, duplicate and renamed field included.

```python
def order(order_id, amount, status, ordered_at):
    return {"order_id": order_id, "amount": amount,
            "status": status, "ordered_at": ordered_at}

paid_2 = order(2, 300, "paid", "2026-03-02T23:58:00Z")
renamed_4 = {"order_id": 4, "total_amount": 450, "status": "paid",
             "ordered_at": "2026-03-02T22:00:00Z"}

changes = [
    (100, 1, "c", 1, order(1, 500, "paid", "2026-03-02T09:00:00Z")),
    (200, 1, "c", 1, order(2, 300, "pending", "2026-03-02T23:58:00Z")),
    (300, 1, "u", 1, paid_2),
    (300, 1, "u", 1, paid_2),
    (400, 1, "c", 1, order(3, 200, "paid", "2026-03-03T08:00:00Z")),
    (500, 1, "d", 1, {"order_id": 3}),
    (600, 1, "c", 2, renamed_4),
]
for lsn, seq, op, schema_id, row in changes:
    cur.execute(
        "INSERT INTO bronze_orders (commit_lsn, seq, op, schema_id, payload) "
        "VALUES (?, ?, ?, ?, ?)",
        (lsn, seq, op, schema_id, json.dumps(row)))
db.commit()
```

**Step 3** is the silver door. An **alias** lets the reader accept the new name while silver keeps one stable column. A missing field raises an error instead of becoming `None`.

```python
ALIASES = {"amount": ["total_amount"]}

def read_field(row, name):
    for candidate in [name] + ALIASES.get(name, []):
        if candidate in row:
            return row[candidate]
    raise KeyError(f"no field for {name}")

def to_silver(op, payload):
    row = json.loads(payload)
    if op == "d":
        return (row["order_id"], None, None, None, 1)
    amount = read_field(row, "amount")
    if type(amount) is not int or amount < 0:
        raise ValueError(f"bad amount: {amount}")
    if row["status"] not in ("pending", "paid", "refunded"):
        raise ValueError(f"bad status: {row['status']}")
    return (row["order_id"], amount, row["status"], row["ordered_at"], 0)
```

**Step 4** applies changes by position and derives gold. `substr(ordered_at, 1, 10)` takes the date part of the timestamp.

```python
APPLY = """
INSERT INTO silver_orders
  (order_id, amount, status, ordered_at, is_deleted, commit_lsn, seq)
VALUES (?, ?, ?, ?, ?, ?, ?)
ON CONFLICT (order_id) DO UPDATE SET
  amount = excluded.amount, status = excluded.status,
  ordered_at = excluded.ordered_at, is_deleted = excluded.is_deleted,
  commit_lsn = excluded.commit_lsn, seq = excluded.seq
WHERE (excluded.commit_lsn, excluded.seq)
    > (silver_orders.commit_lsn, silver_orders.seq)
"""

GOLD = """
INSERT INTO gold_daily_revenue (day, paid_orders, revenue)
SELECT substr(ordered_at, 1, 10), COUNT(*), SUM(amount)
FROM silver_orders
WHERE is_deleted = 0 AND status = 'paid'
GROUP BY substr(ordered_at, 1, 10)
"""
```

**Step 5** rebuilds both tables in one transaction, so a failure leaves the old versions in place.

```python
def rebuild():
    rejected = []
    try:
        cur.execute("DELETE FROM silver_orders")
        cur.execute("DELETE FROM gold_daily_revenue")
        cur.execute("SELECT arrival, commit_lsn, seq, op, payload "
                    "FROM bronze_orders ORDER BY arrival")
        for arrival, lsn, seq, op, payload in cur.fetchall():
            try:
                values = to_silver(op, payload)
            except (KeyError, ValueError) as error:
                rejected.append((arrival, str(error)))
                continue
            cur.execute(APPLY, values + (lsn, seq))
        cur.execute(GOLD)
        db.commit()
    except Exception:
        db.rollback()
        raise
    return rejected

def gold():
    cur.execute("SELECT * FROM gold_daily_revenue ORDER BY day")
    return cur.fetchall()

print(rebuild(), gold())   # [] [('2026-03-02', 3, 1250)]

cur.execute("DELETE FROM silver_orders")        # simulate losing silver
cur.execute("DELETE FROM gold_daily_revenue")   # and gold
db.commit()
print(rebuild(), gold())   # [] [('2026-03-02', 3, 1250)]
```

#### Why each line of defence works

| Arrival | Silver action | Reason |
| --- | --- | --- |
| 1, 2 | Insert orders 1 and 2 | New keys |
| 3 | Order 2 becomes paid | (300,1) is newer than (200,1) |
| 4 | Ignored | (300,1) is not newer than itself |
| 5 | Insert order 3 | New key |
| 6 | Order 3 becomes a tombstone | The stored position blocks older copies from reviving it |
| 7 | Insert order 4, amount 450 | The alias resolves the rename; business time keeps it on Monday |

The alias handles the old and new data **in this reader**. It does not make the rename safe for every consumer. A producer-side migration gate should still have caught it and pushed an expand-contract migration. If you store Avro bytes instead of JSON, also keep every writer schema those bytes refer to, and confirm your library applies aliases, since Avro makes alias support optional.

> [!question] Faded step 1: break the rules, then repair  
> Remove the alias (`ALIASES = {}`) and run `rebuild()`. What is rejected, what does gold show, and what must you do to recover?

> [!check]- Answer & Why  
> Arrival 7 is rejected with "no field for amount". Gold shows `('2026-03-02', 2, 800)`.
>
> Restore the alias and rebuild to get 1250. Nothing was lost, because rejection happened at the **silver** door and bronze still holds the original. Gold was incomplete in the meantime, so a rejection must be reported, not just collected in a list.

> [!question] Faded step 2: recompute one day  
> Rebuilding everything for one late order is wasteful. Fill the two blanks.
>
> 
>
```python
def recompute_day(day):
    cur.execute("DELETE FROM gold_daily_revenue WHERE day = ?", (________,))
    cur.execute("""
        INSERT INTO gold_daily_revenue (day, paid_orders, revenue)
        SELECT substr(ordered_at, 1, 10), COUNT(*), SUM(amount)
        FROM silver_orders
        WHERE is_deleted = 0 AND status = 'paid'
          AND ________ = ?
        GROUP BY substr(ordered_at, 1, 10)
    """, (day,))
    db.commit()
```
>
> Then: order 1 changes to `refunded`. Which day is dirty, and what should it show?

> [!check]- Answer & Why  
> The blanks are `day` and `substr(ordered_at, 1, 10)`. Monday 2 March is dirty and should show 2 orders, revenue 750.
>
> Delete-then-insert in one transaction **overwrites** the window, so running it twice gives the same result. An increment would not. The grouping matches the full rebuild, including producing no row for an empty day.
>
> To find dirty days, read the order's **old** silver day before applying a change, and the new day after it. A tombstone here has no `ordered_at`, and an update can move an order between days.

**Scope of this example:** it rebuilds small tables with no competing writer. Rebuilding large tables while live processing continues needs more care and comes later.

#### What can be rebuilt

| Lost | Recover from | Same result? | Condition |
| --- | --- | --- | --- |
| Gold | Silver | Yes | Gold rules kept |
| Silver | Bronze | Yes | Silver rules and schemas kept |
| Silver and gold | Bronze | Yes | All of the above |
| Bronze | New source snapshot | **No** | Current state only; past values and delete history are gone |

Boundary conditions that break the promise:

- **Incomplete bronze.** You need the initial snapshot plus every change from the handoff position. Deleting old bronze records by age can remove the only record of rows that never changed again.
- **A capture gap.** A lost replication slot leaves a hole. Re-snapshot, and remove rows deleted during the gap.
- **An uncaptured table.** If silver joins to a table outside the publication, bronze cannot reproduce that input.
- **Legal erasure.** A legal duty to delete can require removing bronze data through a controlled, recorded process. Immutability is a pipeline rule, not an exemption from the law.

#### Misconceptions: predict, refute, repair

> [!question] 1. "The three layers are three copies of the same data"  
> After the worked example, how many rows are in each layer?

> [!check]- Answer & Why  
> **Refute:** bronze has 7 rows, silver 4 (one a tombstone) and gold 1.
>
> **Repair:** bronze records *events received*, silver records *current entities*, and gold records *answers*. Each step discards or combines detail, which is why you cannot rebuild backward from gold.

> [!question] 2. "When we find a bug, we should correct the raw data"  
> A bug is found in how amounts are interpreted. Someone proposes an `UPDATE` on bronze. What can go wrong?

> [!check]- Answer & Why  
> **Refute:** if the correction is itself wrong, say it also changes rows that were fine, the original values are gone. You also lose the evidence of what the source sent, and a later redelivery brings back the old value.
>
> **Repair:** fix the **silver rule** and rebuild. If the source database itself holds wrong values, correct them there, and the corrections arrive as new changes.

> [!question] 3. "CDC with acknowledgements gives exactly-once delivery, so the sink can just add"  
> Arrival 4 is in bronze. Where did exactly-once go?

> [!check]- Answer & Why  
> **Refute:** acknowledging after storing gives **at-least-once** delivery. A crash between those steps produces a repeat. A sink doing `revenue = revenue + 300` counts it twice.
>
> **Repair:** make the sink idempotent, using a position guard, a unique event ID or a window overwrite. The outcome is **effectively-once processing**, even with repeated delivery.

> [!question] 4. "Polling `updated_at` captures deletes safely"  
> Order 3 is hard-deleted. What would a polling query return?

> [!check]- Answer & Why  
> **Refute:** nothing. The row no longer exists, so it has no `updated_at` to select. Silver would keep a ghost row and Tuesday would keep 200. Polling also collapses intermediate states and can miss rows whose timestamps were assigned before a late commit.
>
> **Repair:** use log-based CDC. Soft deletes help only if every writer uses them. For incident D, note that a plain PostgreSQL `SELECT` does not block row updates, but `FOR SHARE` does, until the transaction ends. Polling also adds query load on the source.

> [!question] 5. "If row counts match downstream, the data is correct"  
> The source starts storing amounts in centavos under the same column name and type. What does a count check report?

> [!check]- Answer & Why  
> **Refute:** it passes. There are still 3 paid orders, but revenue reads 125000 instead of 1250. The silver code's type check passes too.
>
> **Repair:** check meaning. An agreed domain rule (for example, amount at most 10000) rejects these rows at silver, and a trailing-baseline comparison flags the jump at gold. A source-to-silver total would **match**, because it verifies faithful copying, not unchanged meaning. No single check covers everything.

---

### Contrasting Cases

|  | **Case 1: parcel tracking** | **Case 2: support-ticket search** | **Non-example: layers in name only** |
| --- | --- | --- | --- |
| Bronze | Every scan message, including repeats and late uploads | Every ticket change as received | A table that a nightly job edits to "fix" values |
| Silver | One status per parcel, one time convention | Current ticket text, markup removed, deletes marked | An unchanged copy of bronze |
| Gold | Deliveries per depot per day | Text chunks and their embeddings (numeric vectors used for similarity search) | Built by querying the OLTP database directly |
| Gold lost | Re-aggregate silver | Re-chunk and re-embed from silver | Depends on whatever the source holds today |
| Verdict | True boundaries | True boundaries | Three names, no guarantees |

In case 2, "rebuildable" does not automatically mean "identical": changing the embedding model or chunking rules produces different vectors.

The non-example fails three ways. Bronze is mutable, silver adds no promise, and gold bypasses both doors. Naming conventions vary between teams, so judge a design by its **write rules, checks and dependencies**, not its table prefixes.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any answer.

> [!question] 1. Mechanism recall  
> Why must the bronze commit come before the acknowledgement? Name one benefit and one new responsibility this creates.

> [!check]- Answer & Why  
> Acknowledging lets the source discard log. If bronze were not yet durable, a crash could lose changes permanently.
>
> **Benefit:** silver can fail or be rewritten without holding back the source log. **Responsibility:** bronze may be the only copy of the history, so protect it. Redelivery remains possible, so silver must be idempotent.

> [!question] 2. Discrimination  
> Assign each to bronze, silver or gold:  
> (a) map status code `P` to `paid`; (b) store the message with its commit position; (c) total revenue per day; (d) make a redelivered change have no effect on current orders; (e) reject a negative amount; (f) check that dashboard totals reconcile with cleaned orders.

> [!check]- Answer & Why  
> Bronze: (b). Silver: (a), (d), (e). Gold: (c), (f).
>
> The test is the promise being made. Preserving what arrived is bronze. Making records trustworthy and consistent is silver. Producing and checking a consumer's answer is gold.

> [!question] 3. Novel transfer  
> A clinic's source sends appointment times as local clock time (UTC+08:00). For three weeks, the silver rule read them as UTC. Reports count appointments per UTC day.  
> (a) What do you change and rebuild, in what order? (b) Which appointments may be on the wrong day? (c) What if bronze keeps only 7 days?

> [!check]- Answer & Why  
> (a) Fix the silver rule, rebuild the affected silver rows from bronze, then recompute both the old and new gold days. Leave bronze unedited.
>
> (b) Stored times are 8 hours later than the truth. Appointments with local times from 00:00 to 07:59 are counted one UTC day too late.
>
> (c) Bronze cannot supply the older two weeks. A source snapshot can restore current values for rows that still exist in their original form, but not deleted rows or earlier versions. Retention sets how far back you can rebuild.

> [!question] 4. Spiral link: replay and the CDC reader  
> (a) In ch03.it02 you rebuilt a table by replaying changes in order. Why also keep a position guard here?  
> (b) Gold needs revenue per product, but the reader never captured `order_items`. Can replaying bronze solve it?

> [!check]- Answer & Why  
> (a) Arrival order can contain redeliveries, including an older change after a newer one. The guard makes replay converge anyway, and the tombstone stops a deleted row from returning.
>
> (b) No. Replay can only use what was captured. Add the table to the publication and take a snapshot with a consistent handoff. That gives current items and future changes, not the history before capture.

---

### Retention Anchors

**Primitives**

- **Bronze:** what arrived, appended and not edited.
- **Silver:** decoded, checked, conformed current state.
- **Gold:** consumer-ready answers derived from silver.

**Causal edges**

- Durable bronze append → safe acknowledgement → source may discard log.
- At-least-once delivery + idempotent silver apply → effectively-once result.
- Kept input + kept rules → downstream layer can be rebuilt.
- Late or changed row → dirty window → overwrite in gold.
- Lost bronze → snapshot restores the present, not the past.

**Refuted**

- Three layers are not three copies.
- Bugs are fixed in rules, not by editing raw data.
- Acknowledgements do not remove the need for idempotent sinks.
- `updated_at` polling cannot see hard deletes.
- Matching row counts do not show that meaning is correct.

**Next:** ch07.it06, *Turn Raw Changes into Clean Tables*, develops the bronze-to-silver step.
