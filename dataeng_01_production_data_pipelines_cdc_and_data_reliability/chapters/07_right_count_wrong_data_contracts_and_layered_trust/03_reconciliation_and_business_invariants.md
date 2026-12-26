## Reconciliation and Business Invariants

### Advance Organizer

**Where this sits:** Chapter 7, *Right Count, Wrong Data*. Your pipeline already runs column and reference checks. This unit handles the corruption they cannot see, where every row looks legal but the data is still wrong.

**What you need from earlier units:**

- **Expectations as executable queries (ch07.it02):** a check is a query that returns the offending rows, so zero rows means pass.
- **Recovery watermarks (ch04.it04):** a source position is safe to claim only when everything up to it has been completed.
- **Deterministic identity (ch02.it04):** the same logical row must always produce the same key and the same encoded bytes.

**The problem:** to know that a legal-looking value is wrong, you must compare it with something else. This unit gives you three things to compare against: the **source**, the **business's rules** and the **past**.

Two terms are used throughout:

- A **false alarm** is a check that fails on good data.
- A **miss** is a check that passes on bad data.

> [!question] Entry Prediction  
> A nightly job compares `COUNT(*)` and `SUM(amount)` between the source `orders` table and its copy in the sink. Both match. Which of these could still be true, and why?
>
> - **A.** The amounts of two orders are swapped in the copy.
> - **B.** A retry appended one order twice, and nothing else is wrong.
> - **C.** The application itself saved 2000 for a 200-peso order.

> [!check]- Answer & Why  
> **A and C.** A swap moves value between rows without changing how many rows there are or what they add up to. C is wrong in the source, so a faithful copy matches it exactly. B cannot hide here: an extra row raises the count.

### Concrete-to-Abstract Model

#### Grounded case: four orders, four broken copies

The source holds four orders. Each row below shows one way the copy could go wrong. The last column multiplies each `order_id` by its amount and adds the results.

| Copy | What happened | Rows (`id:amount`) | COUNT | SUM | Σ id×amount |
| --- | --- | --- | --- | --- | --- |
| Source | Correct | 101:500, 102:300, 103:200, 104:400 | 4 | 1400 | 143300 |
| A | Retry appended 102 again | 101:500, 102:300, 102:300, 103:200, 104:400 | **5** | **1700** | **173900** |
| B | 102 duplicated, 103 lost | 101:500, 102:300, 102:300, 104:400 | 4 | **1500** | **153300** |
| C | Two amounts swapped | 101:300, 102:500, 103:200, 104:400 | 4 | 1400 | **143500** |
| D | Two errors cancel | 101:550, 102:250, 103:200, 104:400 | 4 | 1400 | **143250** |

Read it from left to right:

- **Count** catches only A. In B, one extra row and one missing row cancel.
- **Sum** also catches B, but C and D keep the total at 1400.
- **The last column** catches all four, because it depends on *which row* holds each amount.

A **checksum** is one number computed from many values, designed so that a changed value very likely changes the number. The last column is a toy checksum. It is easy to fool: 101:510, 102:280, 103:210, 104:400 still gives 4, 1400 and 143300.

#### A real row checksum

Real pipelines **hash** each whole row (turn it into a large, scrambled, repeatable number) and add the hashes together.

```python
import hashlib, json

def row_hash(row):
    canonical = json.dumps([row["order_id"], row["amount"], row["status"]],
                           separators=(",", ":"), ensure_ascii=False)
    digest = hashlib.sha256(canonical.encode("utf-8")).digest()
    return int.from_bytes(digest[:8], "big")

def fingerprint(rows):
    count = total = checksum = 0
    for row in rows:
        count += 1
        total += row["amount"]
        checksum = (checksum + row_hash(row)) % 2**64  # remainder: fixed size
    return count, total, checksum
```

Why each choice matters:

- **One fixed encoding on both sides.** If one side hashes `500` and the other `"500"`, you get a false alarm.
- **The key is inside the hash**, so swapped amounts change the result.
- **Addition ignores row order.** XOR (a bit-by-bit combine) also ignores order, but two identical rows cancel to zero, which hides duplicates.
- **SHA-256, not Python's `hash()`**, whose results for strings change between program runs.

A **fingerprint** here means the three numbers together. Matching fingerprints make a difference very unlikely, but only in the rows and columns you hashed.

#### The three references

```mermaid
flowchart LR
    APP["Application"] --> SRC[("Source tables")]
    SRC -->|"CDC pipeline"| SINK[("Sink tables")]
    SRC -. "fingerprint" .-> R{"Reconciliation:<br/>is the sink a true copy?"}
    SINK --> R
    RULE["Business rules"] -.-> I{"Invariant:<br/>does the data make sense?"}
    SINK --> I
    HIST["Recent past values"] -.-> B{"Baseline:<br/>is today unusual?"}
    SINK --> B
```

| Check | Compares the data with | Passes when |
| --- | --- | --- |
| **Totals and checksums at one source position** | The source, as of one point in its change log | Both fingerprints are equal |
| **Cross-table business invariant** (a rule linking tables that must always hold) | What the business says is possible | The violation query returns zero rows |
| **Trailing-baseline comparison** (today against a recent window) | What has been normal | Today falls inside a band built from past values |

The organizing rule: **a check can expose an error only if its reference does not share that error.**

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: reconcile at one source position

**The false alarm first.** At 02:00:00 your job sums the source and gets 1400. At 02:00:01 order 105, worth 250, commits, and the sink applies it. The job then sums the sink and gets 1650. Nothing is broken. The two numbers describe different moments. A lagging sink causes the same problem in the other direction.

**The fix:** take the source fingerprint at a known point, and send it *through the change log* as a **marker**, an ordinary row in a small table. Add that table to the publication so CDC captures it.

```python
from psycopg.rows import dict_row

def write_marker(conn, run_id, lo, hi):
    with conn.transaction():
        cur = conn.cursor(row_factory=dict_row)
        cur.execute("SET LOCAL lock_timeout = '2s'")
        cur.execute("SET LOCAL statement_timeout = '10s'")
        cur.execute("LOCK TABLE orders IN SHARE MODE")
        cur.execute("SELECT order_id, amount, status FROM orders "
                    "WHERE order_id >= %s AND order_id < %s", (lo, hi))
        n, total, checksum = fingerprint(cur)
        cur.execute("INSERT INTO recon_marker (run_id, lo, hi, n, total, checksum) "
                    "VALUES (%s, %s, %s, %s, %s, %s)",
                    (run_id, lo, hi, n, total, str(checksum)))  # text column
```

Step by step (this is PostgreSQL behavior):

1. **`SHARE` lock:** others can still read `orders`, but cannot change it. Getting the lock means waiting for every open writer to finish.
2. **Read after locking:** the query now sees all earlier commits, and no new change can slip in.
3. **Insert the marker in the same transaction:** its commit lands in the log after every change it counted and before every change it did not.
4. **Time limits:** while you wait behind a long transaction, new writers queue behind *you*. `lock_timeout` caps that wait, and `statement_timeout` caps the scan.
5. **Half-open slice `[lo, hi)`:** a small indexed range keeps the lock short. Writes to the whole table still pause during it.

```mermaid
sequenceDiagram
    participant J as Recon job
    participant S as Source DB
    participant A as Sink applier
    J->>S: Lock, read slice, compute fingerprint
    J->>S: Insert marker M and commit
    S->>A: Changes T1 and T2
    A->>A: Apply T1 and T2
    S->>A: Marker M
    A->>A: Fingerprint the sink and compare
    S->>A: Change T3
    A->>A: Apply T3 only after comparing
```

On the sink side, the applier (the code that writes changes into the sink) compares *before* applying anything later:

```python
def on_marker(sink, marker, marker_pos, applied_pos):
    if applied_pos > marker_pos:      # replayed marker: the sink has moved on
        return "SKIPPED"
    rows = sink_rows(sink, marker["lo"], marker["hi"])  # your query; no tombstones
    theirs = (marker["n"], marker["total"], int(marker["checksum"]))
    return "PASS" if fingerprint(rows) == theirs else "FAIL"
```

Delivery is at-least-once, so a marker can arrive again. By then the sink may hold newer rows, and comparing would raise a false alarm. Record `SKIPPED` as "not checked", never as a pass.

This design assumes one ordered applier. With several partitions, each one needs its own copy of the marker.

> [!question] Faded step 1  
> At marker M the source is the four-order table above. The sink holds 101:500, 102:300, **103:400, 104:200**.
>
> 1. Compute COUNT, SUM and Σ id×amount. Which of them expose the fault?
> 2. After a crash, M is redelivered, and `applied_pos` is already past `marker_pos`. What should happen, and why?

> [!check]- Answer & Why
>
> 1. COUNT = 4 and SUM = 1400, both matching. Σ id×amount = 50500 + 30600 + 41200 + 20800 = **143100**, not 143300. Only the checksum exposes it, because only it ties each amount to a row.
> 2. Return `SKIPPED`. The sink now reflects a later position than M's fingerprint, so a difference would prove nothing.

#### Worked example 2: a cross-table business invariant

**Incident:** the application saves order 103 with `total = 2000`, although its single item costs 200 and the customer paid 200. CDC copies 2000 faithfully, so reconciliation passes.

**The rule:** for every paid order, the order total equals the sum of its item lines and also the sum of its captured payments.

```sql
SELECT o.order_id, o.total, i.items_total, p.paid_total
FROM orders o
LEFT JOIN (SELECT order_id, SUM(qty * unit_price) AS items_total
           FROM order_items GROUP BY order_id) AS i ON i.order_id = o.order_id
LEFT JOIN (SELECT order_id, SUM(amount) AS paid_total
           FROM payments WHERE state = 'captured'
           GROUP BY order_id) AS p ON p.order_id = o.order_id
WHERE o.status = 'paid'
  AND (COALESCE(i.items_total, 0) <> o.total
       OR COALESCE(p.paid_total, 0) <> o.total);
-- Returns: 103 | 2000 | 200 | 200
```

Why it is built this way:

1. **Summarize each child table first.** A query in parentheses acts as a temporary table. Joining items and payments directly causes fan-out: an order with 2 lines and 2 payments becomes 4 rows, doubling both sums.
2. **`LEFT JOIN`** keeps an order that has no items at all.
3. **`COALESCE(x, 0)`** replaces a missing sum (`NULL`) with 0, so that order is reported.
4. **Run it at a source-transaction boundary**, excluding tombstoned rows. A half-applied order looks like a violation.

**Predicted false alarms:** a legitimate discount or shipping fee that the rule omits, or items arriving later through a separate stream. **Predicted misses:** all three tables being wrong in the same way.

> [!question] Faded step 2  
> A table `refunds(order_id, amount)` is added. Rule: an order's refunds never exceed its captured payments. Which subquery and `WHERE` condition do you need?

> [!check]- Answer & Why  
> Add `LEFT JOIN (SELECT order_id, SUM(amount) AS refund_total FROM refunds GROUP BY order_id) AS r ON r.order_id = o.order_id`, then use `WHERE COALESCE(r.refund_total, 0) > COALESCE(p.paid_total, 0)`.
>
> Summing first catches several small refunds that are fine individually but too large together. Drop the `status = 'paid'` filter, because a refunded order may have a different status, and the rule still applies to it.

#### Worked example 3: derive a threshold from the past

**Incident:** a release starts writing amounts in centavos instead of pesos, in every table. The copy is faithful and the tables agree with each other. The schema is unchanged (still an integer), so a schema compatibility check passes too.

Paid revenue for the last nine Mondays, in thousands of pesos, was: 98, 103, 101, 97, 105, 99, 102, 100, 104.

| Step | Calculation | Reason |
| --- | --- | --- |
| 1. Choose comparable periods | Mondays only | Weekdays have different patterns |
| 2. Find the **median** (middle value after sorting) | 101 | One odd day barely moves it |
| 3. Find the typical wobble | Distances from 101, sorted: 0,1,1,2,2,3,3,4,4. Median = **2** | It measures normal variation (the *median absolute deviation*) |
| 4. Build the band with multiplier 3 | 101 ± 3×2 = **95 to 107** | Wider than normal variation |
| 5. Judge today, never included in its own history | Centavo values give about 10,100: **fail** | A 100× jump is far outside |

In symbols, with today's value $x$, median $m$, wobble $w$, multiplier $k$ and minimum width $f$:

$$
|x - m| \le \max(k \cdot w,\; f)
$$

The floor $f$ matters when history never varies. Then $w = 0$, and without a floor any change at all fails.

**The multiplier trades false alarms for misses:**

| $k$ | Band | Good day at 106 | 5% of rows lost (about 96) | 10% lost (about 91) |
| --- | --- | --- | --- | --- |
| 2 | 97–105 | False alarm | Caught | Caught |
| 3 | 95–107 | Pass | Missed | Caught |
| 6 | 89–113 | Pass | Missed | Missed |

At any $k$ here, a payday sale reaching 140 is a false alarm, and amounts swapped between customers are a miss. A slow drift can also escape, because each accepted day shifts the baseline. Remove days confirmed as bad from the history.

> [!question] Faded step 3  
> Average order value on the last seven Fridays was 420, 450, 430, 445, 435, 425, 440. With $k = 3$, find the band. Judge today's values of 415 and 470 separately. Does "inside the band" mean correct?

> [!check]- Answer & Why  
> Sorted: 420, 425, 430, **435**, 440, 445, 450, so the median is 435. Distances sorted: 0, 5, 5, **10**, 10, 15, 15, so the wobble is 10. The band is **405 to 465**. 415 passes and 470 fails.
>
> Passing only means "not unusual". A failure only means "investigate", since 470 could be a real promotion.

#### Choosing the check

| Incident | Check that exposes it | What it cannot do |
| --- | --- | --- |
| Retry appends duplicate rows | Count and checksum | Prevent it: that needs an idempotent sink (upsert or unique key) |
| `updated_at` polling misses a hard delete | Count or key-set reconciliation finds the ghost row | Recover the missed history: log-based CDC captures deletes |
| Late events left out of a finalized daily total | Source totals by business date against the sink's daily table | Tell you why the events were late |
| Pipeline turns a renamed field into `NULL` | Checksum that includes the field | Help if the field is not hashed |
| Application itself stops filling a field | Baseline on the share of `NULL`s | Catch a very small share |
| Application computes a wrong order total | Cross-table invariant | Catch mutually consistent errors |
| Application changes units everywhere | Trailing baseline | Catch a change within normal variation |

Check the tables that consumers actually read. A perfect copy of `orders` says nothing about a wrong daily total or ML feature derived from it.

#### Misconception repair

**"Matching totals prove every row is right."** They do not. Copy C (swap) and copy D (cancelling errors) both have 4 rows totaling 1400. A total is a summary, and many different tables share it. A row checksum is much stronger, but it still covers only the hashed columns and slice.

**"Source-to-sink reconciliation detects an error that began at the source."** It cannot. Order 103's 2000 exists on both sides, so the fingerprints match. Reconciliation answers "Did the pipeline copy faithfully?" It does not answer "Is the value true?" For that, use a reference the error did not touch, such as items, payments or history.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Why does inserting the marker while holding the `SHARE` lock make the two fingerprints comparable? What could go wrong if you computed the source fingerprint, released the lock, and inserted the marker in a second transaction?

> [!check]- Answer & Why  
> Under the lock, no write to `orders` can commit between the read and the marker's commit. So the marker's place in the log matches the state that was fingerprinted.
>
> With two transactions, order 105 could commit in the gap. It would come before the marker in the log, so the sink would apply it, but the source fingerprint would not include it. The result is a false alarm on a correct pipeline.

> [!question] 2. New system: a mobile wallet  
> Tables are `accounts(account_id, balance)` and `ledger_entries(entry_id, transfer_id, account_id, amount)`. The sink feeds a fraud model. Choose a check for each fault, then name one false alarm or miss for that check.
>
> - **A.** A consumer retry appends some ledger entries twice in the sink.
> - **B.** An application bug debits the sender but never writes the receiver's credit.
> - **C.** A release records every entry and balance at 100 times its true value.

> [!check]- Answer & Why
>
> - **A: fingerprint reconciliation** of `ledger_entries` at a marker. Duplicates change the count and checksum. A replayed marker compared carelessly would be a false alarm. A sink invariant (balance equals the sum of entries) would also expose it, provided balances were not corrupted the same way. The prevention is a unique constraint on `entry_id` with an idempotent write.
> - **B: invariant**, the entries of each `transfer_id` sum to zero: `SELECT transfer_id FROM ledger_entries GROUP BY transfer_id HAVING SUM(amount) <> 0`. (`HAVING` filters groups after summing.) Reconciliation misses B because the source is wrong too. Checking a half-applied transfer would be a false alarm, as would a fee that leaves the ledger without its own entry.
> - **C: trailing baseline** on a summary such as the median transfer size. Transfers still sum to zero, balances still agree and the copy is faithful. A real salary-day surge could be a false alarm if the history holds no comparable days.
>
> The reasoning to carry over: ask which reference the fault did **not** corrupt.

### Retention Anchors

**Core primitives**

- **Fingerprint:** count, total and summed row hashes over one slice.
- **Marker:** a source fingerprint that travels through the change log, fixing the position being compared.
- **Business invariant:** a cross-table rule written as a query that returns violations.
- **Trailing baseline:** median of comparable past values, plus or minus a multiple of the typical wobble.

**Causal edges**

- Different source positions → false alarms.
- Errors that cancel → matching totals.
- Error born in the source → faithful copy → reconciliation passes.
- Joining several child tables before summing → fan-out → wrong sums.
- Larger $k$ → fewer false alarms, more misses.

**Boundary conditions**

- A checksum speaks only for the rows and columns it hashed.
- An invariant speaks only for its rule, and must allow for legitimate exceptions.
- A baseline detects the unusual, not the incorrect.
- A skipped or timed-out check is not a pass.
- Checks detect damage. Idempotent writes and correct CDC prevent it.
