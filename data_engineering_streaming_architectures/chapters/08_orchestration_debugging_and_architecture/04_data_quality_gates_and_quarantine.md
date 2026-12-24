## Data Quality Gates and Quarantine

### Advance Organizer

**Where you are.** You can already make a pipeline safe to rerun and make its output appear all at once. Neither property says whether the output is **correct**. A job can atomically and idempotently publish garbage.

**Prerequisite refreshers:**

- **Retries and task boundaries (ch08.it02):** a task may run more than once, so a rerun must leave the same result.
- **Data contracts (ch02.it04):** a producer and its readers agree on field names, types and rules.
- **Debugging batch output (ch03.it04):** uniqueness checks expose duplicates, and source-to-target reconciliation (comparing what went in with what came out) exposes gaps and drift.
- **ACID commits (ch07.it03):** a table changes by atomically moving a pointer to a new snapshot.

**The problem this unit solves.** You have checks. *When* do they run, what happens when one fails, and where does a bad record go?

**Words used here:**

| Word | Plain meaning |
| --- | --- |
| **Check** | A yes/no rule about data, such as "amount is not negative" |
| **Gate** | The point where checks decide what happens next |
| **Publish** | Make data visible to the people and programs that read it |
| **Quarantine** | Set a bad record aside, with the reason, without discarding it |

---

> [!question] Entry Prediction  
> A nightly job loads 10,000 orders. One has the amount `12O` (the last character is the letter O). Choose one and give your causal reason:
>
> - **A.** Fail the whole job and publish nothing.
> - **B.** Skip the row and publish 9,999.
> - **C.** Publish 9,999, and store the bad row with its reason so it can be processed later.

> [!check]- Answer & Why  
> **C** is the usual default, if each order stands on its own and readers can tolerate one missing order for a while.
>
> - **A** makes 9,999 good orders late because of one bad one.
> - **B** creates a silent gap: nobody knows a row is missing or can recover it.
> - **C** keeps the gap **visible and repairable**.
>
> A is right in other situations, for example when a total must be complete or not shown at all. The choice depends on what a partial result does to the reader.

---

### Concrete-to-Abstract Model

#### A grounded case

Here is one day of orders, written as `order_id, amount, region`:

| Line | Raw text | What is wrong? |
| --- | --- | --- |
| 1 | `A1,100,north` | nothing |
| 2 | `A2,250,south` | nothing |
| 3 | `A3,12O,north` | amount is not a number |
| 4 | `A4,80,` | region is blank |
| 5 | `A5,40,south` | nothing |
| 6 | `A6,300,north` | nothing |

Lines 3 and 4 are both imperfect, but they deserve different treatment. Line 3 cannot be added into a total. Line 4 can, and only the per-region report suffers.

#### Three new ideas

**1. Write-audit-publish (WAP).** First **write** the new data somewhere readers cannot see. Then **audit** it (run the checks). Then **publish** it in one atomic step, only if it passed.

**2. Blocking versus warning checks.** A **blocking** check stops publication when it fails. A **warning** check records a message and lets publication continue.

**3. Dead-letter quarantine.** A record that cannot be processed goes to a separate store (a table, or a Kafka topic) with its original content, the reason and where it came from. "Dead-letter" comes from postal mail that cannot be delivered.

#### Structure

```mermaid
flowchart TD
    I["Immutable input slice"] --> R{"Record checks"}
    R -->|fails| Q["Quarantine: raw text, reason, position"]
    R -->|passes| S["Staging: invisible to readers"]
    S --> A{"Batch checks"}
    A -->|blocking check fails| X["Stop: readers keep old version"]
    A -->|only warnings fail| W["Record the warning"]
    A -->|all pass| P["Atomic publish"]
    W --> P
    Q -->|fix the cause, then replay| R
```

Note the two levels. **Record checks** judge one row and can quarantine it. **Batch checks** judge the whole set, because some faults (a duplicate ID, too many bad rows) are invisible from inside one row.

#### Invariants

**Audited equals published.** Readers only ever receive the exact data that passed the blocking checks.

**Every input is accounted for.** In this simple pipeline:

$$
\text{rows in} = \text{rows staged} + \text{rows quarantined}
$$

If your job also filters or deduplicates on purpose, count those rows as extra terms on the right.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a runnable gate

This uses SQLite, a small database that ships with Python, so there is nothing to install. Save it as `gate.py` and run `python3 gate.py`. In the code, `INSERT OR IGNORE` means "do nothing if this key already exists", and `with db:` wraps the statements inside it in one transaction.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE sales(day TEXT, order_id TEXT PRIMARY KEY, amount REAL, region TEXT);
CREATE TABLE staging(day TEXT, order_id TEXT, amount REAL, region TEXT);
CREATE TABLE quarantine(day TEXT, line_no INTEGER, raw TEXT, reason TEXT,
                        status TEXT, PRIMARY KEY(day, line_no));
""")

def record_problem(raw):                      # rules about ONE record
    parts = raw.split(",")
    if len(parts) != 3:        return "wrong field count"
    order_id, amount, region = parts
    if order_id == "":         return "missing order_id"
    try:                       value = float(amount)
    except ValueError:         return "amount not a number"
    if value < 0:              return "negative amount"
    return None

def one(sql):
    return db.execute(sql).fetchone()[0]

def run(day, lines, corrections=None):
    corrections = corrections or {}
    db.execute("DELETE FROM staging")
    bad, fixed = 0, []
    # 1. WRITE: good rows to staging, bad rows to quarantine
    for line_no, original in enumerate(lines, start=1):
        raw = corrections.get((day, line_no), original)
        reason = record_problem(raw)
        if reason:
            bad += 1
            db.execute("INSERT OR IGNORE INTO quarantine VALUES (?,?,?,?,'open')",
                       (day, line_no, original, reason))
        else:
            db.execute("INSERT INTO staging VALUES (?,?,?,?)", (day, *raw.split(",")))
            if raw != original:
                fixed.append(line_no)
    db.commit()                               # evidence survives a blocked run
    # 2. AUDIT: rules about the WHOLE batch
    staged = one("SELECT COUNT(*) FROM staging")
    blockers = []
    if staged == 0:
        blockers.append("empty batch")
    if one("SELECT COUNT(*) - COUNT(DISTINCT order_id) FROM staging") > 0:
        blockers.append("duplicate order_id")
    if staged + bad != len(lines):
        blockers.append("rows unaccounted for")
    if bad > 0.25 * len(lines):
        blockers.append("too many bad records")
    if one("SELECT COUNT(*) FROM staging WHERE region = ''") > 0.10 * staged:
        print("  WARN: more than 10% of rows have no region")
    if blockers:
        print("  BLOCKED:", blockers)
    else:
        # 3. PUBLISH: one transaction
        with db:
            db.execute("DELETE FROM sales WHERE day = ?", (day,))
            db.execute("INSERT INTO sales SELECT * FROM staging")
            for line_no in fixed:
                db.execute("UPDATE quarantine SET status='replayed' "
                           "WHERE day=? AND line_no=?", (day, line_no))
        print("  PUBLISHED")
    rows, total = db.execute("SELECT COUNT(*), SUM(amount) FROM sales WHERE day=?",
                             (day,)).fetchone()
    open_q = one("SELECT COUNT(*) FROM quarantine WHERE status='open'")
    print(f"  readers see {rows} rows, total {total}; open quarantine: {open_q}")

day23 = ["A1,100,north", "A2,250,south", "A3,12O,north",
         "A4,80,", "A5,40,south", "A6,300,north"]

print("Run 1: one typo (letter O in line 3)");  run("12-23", day23)
print("Run 2: same input again");               run("12-23", day23)
fix = {("12-23", 3): "A3,120,north"}
print("Run 3: replay with a correction");       run("12-23", day23, fix)
print("Run 4: a retry appended line 1 again");  run("12-23", day23 + [day23[0]], fix)
day24 = ["B1,10000,north", "B2,25000,south", "B3,9000,north"]
print("Run 5: source silently switched to centavos"); run("12-24", day24)
```

Output:

```text
Run 1: one typo (letter O in line 3)
  WARN: more than 10% of rows have no region
  PUBLISHED
  readers see 5 rows, total 770.0; open quarantine: 1
Run 2: same input again
  WARN: more than 10% of rows have no region
  PUBLISHED
  readers see 5 rows, total 770.0; open quarantine: 1
Run 3: replay with a correction
  WARN: more than 10% of rows have no region
  PUBLISHED
  readers see 6 rows, total 890.0; open quarantine: 0
Run 4: a retry appended line 1 again
  WARN: more than 10% of rows have no region
  BLOCKED: ['duplicate order_id']
  readers see 6 rows, total 890.0; open quarantine: 0
Run 5: source silently switched to centavos
  PUBLISHED
  readers see 3 rows, total 44000.0; open quarantine: 0
```

#### Why each run behaves this way

| Run | What happened | Causal reason |
| --- | --- | --- |
| 1 | 5 published, 1 quarantined | The bad amount fails a record check. 1 of 6 is under the illustrative 25% limit. |
| 2 | Identical result | Delete-and-insert replaces the day. The key `(day, line_no)` stops a second quarantine entry. |
| 3 | 6 published | The **same input** is rerun, with a correction for line 3. The fixed row passes the **same checks** as every other row. |
| 4 | Blocked | A duplicate breaks the grain (one row per order). Readers keep Run 3's good version. |
| 5 | Published, but **wrong** | 100 centavos make 1 peso, so every amount is 100 times too big. No check knows about units. |

**Run 5 is the boundary of this whole unit.** A gate catches only the failure modes someone thought to encode. "All checks passed" means "none of *these* rules was broken", not "the data is true". You could add a warning when a day's average amount is far from recent days, but only after imagining that failure or being burned by it.

#### Choosing what a check should do

| Question to ask | Action | Example |
| --- | --- | --- |
| Is only this record unusable, and can the rest stand without it? | Quarantine | Amount is not a number |
| Would publishing the batch mislead readers more than waiting would? | Block | Duplicate IDs, empty batch |
| Is it suspicious but still usable? | Warn | Some regions blank |
| Are many records failing at once? | Block | A producer renamed a field |

The last row matters. If a schema change breaks every record, quarantining them one by one would publish an almost empty table. A **threshold** (the limit that turns many record failures into a batch failure) prevents that. A warning also needs a person who reads it, or it changes nothing.

#### The same shape in a lakehouse table

In Apache Iceberg, a **branch** is a second named pointer to a snapshot of the same table. Readers follow the pointer called `main`. Writes made on a separate audit branch stay independent of main's history, and after validation main can be fast-forwarded to the branch. To fast-forward is to move `main` to the branch's newest snapshot. [iceberg.apache.org](https://iceberg.apache.org/docs/1.4.2/branching)

```sql
ALTER TABLE cat.db.sales SET TBLPROPERTIES ('write.wap.enabled'='true');
ALTER TABLE cat.db.sales CREATE BRANCH audit_1223;
SET spark.wap.branch = audit_1223;   -- writes now go to the branch
-- ... run the load job here ...
SELECT order_id FROM cat.db.sales VERSION AS OF 'audit_1223'
GROUP BY order_id HAVING COUNT(*) > 1;          -- audit: expect no rows
CALL cat.system.fast_forward('db.sales', 'main', 'audit_1223');  -- publish
```

The script or orchestrator must run the final `CALL` **only if** the audit returned no rows; SQL lines written one after another do not enforce that by themselves. If another writer has moved `main` since the branch was created, the fast-forward is refused, and you must rebuild on the new `main` and audit again. This is optimistic concurrency. Syntax follows the Iceberg 1.4.2 documentation, so check the page for your version.

#### Faded step 1: the forgotten correction

> [!question] Complete the trace  
> A week after Run 3, a backfill calls `run("12-23", day23)` **without** `fix`. Predict (a) the row count and total readers see, (b) the status of the quarantine entry, and (c) the design change that prevents the problem.

> [!check]- Answer & Why  
> (a) **5 rows, total 770.0**. Line 3 fails again, and delete-and-insert removes the previously repaired row.
>
> (b) Still **`replayed`**. `INSERT OR IGNORE` leaves the existing entry alone, so the quarantine table now claims a repair that readers no longer have. This is a silent gap.
>
> (c) Store corrections **durably**, keyed by `(day, line_no)`, and make every run of that day read them. A run's complete input is then "immutable slice + recorded corrections", and reruns keep the repair. Passing corrections as a temporary argument made the replay a one-time patch.

#### The streaming version: a dead-letter topic

A Kafka consumer handles one record at a time, so quarantine goes to another topic, often called a **dead-letter queue (DLQ)**. This is pseudocode: the function names are illustrative.

```python
for rec in consumer:                       # rec knows its topic, partition, offset
    reason = record_problem(rec.value)
    if reason is None:
        apply_to_sink(rec)                 # idempotent upsert
    else:
        send_and_wait_for_ack("orders.dlq", value=rec.value, reason=reason,
                              source=(rec.topic, rec.partition, rec.offset))
    commit_offset(rec)                     # only after the record is safe somewhere
```

One distinction is essential. If `apply_to_sink` fails because the database is down, the **record** is not at fault. Retry with backoff. Quarantine is for records that would fail again however many times you tried them unchanged.

#### Faded step 2: find the crash behavior

> [!question] Fill in the crash-point matrix
>
| Order of steps for a bad record | Crash between the two steps. What happens? |
| --- | --- |
| DLQ send, then offset commit | ? |
| Offset commit, then DLQ send | ? |

> [!check]- Answer & Why  
> **Send, then commit:** after restart the consumer reads the record again and sends it to the DLQ again. You get a **duplicate**, which you can detect because both copies carry the same `(topic, partition, offset)`. This is at-least-once quarantine.
>
> **Commit, then send:** after restart the consumer starts past the record. It is in neither the sink nor the DLQ, so it is **lost** to this consumer. Always make the record safe before advancing the offset.

#### Misconception 1: "Checking after publishing is good enough"

| Time | Publish, then check | Write-audit-publish |
| --- | --- | --- |
| 02:00 | Bad batch becomes visible | Bad batch sits in staging |
| 02:05 | A report job reads it and emails totals | Report job reads the old, good version |
| 02:10 | Check fails; you remove the batch | Check fails; nothing to remove |

Removing data, or returning a table to an earlier snapshot, repairs the **table**. It does not unsend the email or undo anything computed from those rows. Checks after publishing can still detect problems, but they cannot **prevent** exposure.

#### Misconception 2: "One bad record should always halt the pipeline"

Suppose a consumer crashes on the record at offset 500. It restarts from the committed offset, reads offset 500 and crashes again, indefinitely. If records arrive on that partition at 200 per second, one hour of this leaves

$$
200 \times 3600 = 720{,}000
$$

records waiting, counting arrivals only. Quarantining the one record lets the others proceed.

The opposite rule, "never halt", is also wrong. Halt when many records fail together, or when later records are only meaningful if the earlier one was applied.

---

### Exit Check (Production & Transfer)

Answer from memory and write your reasoning before opening each key.

> [!question] 1. Explain the cause  
> A team checks the **source file**, finds it clean, then runs a transformation containing a join and writes straight to the live table. Why is this not write-audit-publish, and what can slip through?

> [!check]- Answer & Why  
> The audited data is not the published data, and nothing is hidden from readers while it is checked. The transformation runs **after** the check, so it can introduce faults the source never had, such as join fan-out duplicating orders or an inner join dropping them. Write the transformation's result to staging, audit that result (including uniqueness at its grain and reconciliation with the source), then publish exactly what was audited.

> [!question] 2. Design a gate  
> A clinic loads a daily appointments table with one row per appointment. Assign **block**, **warn** or **quarantine** to each, and justify it:
>
> - (a) One row has the date `2026-02-30`.
> - (b) The same appointment ID appears twice.
> - (c) 4% of rows lack an optional phone number.
> - (d) 90% of rows fail because a field was renamed.

> [!check]- Answer & Why
>
> - **(a) Quarantine** the row, since the date does not exist. If staff treat the list as the complete schedule, **blocking** is defensible, because a missing appointment could mislead them. You must state who reads the table.
> - **(b) Block.** The grain is broken, and you cannot safely guess which copy is right. If the copies are proven identical retries, deduplicate by a written rule before the audit and count the removed rows.
> - **(c) Warn.** The field is optional and the rows remain usable.
> - **(d) Block.** This is a contract break, not a few bad records. Fix it at the producer's contract check, then rerun.

> [!question] 3. Transfer: replay meets ordering  
> A topic is keyed by `account_id`, and each event holds the account's **full current address**. Offset 40 ("address = X, postcode unreadable") goes to the DLQ. Offset 41 for the same account ("address = Y") is applied. Later someone fixes offset 40 and replays it.
>
> What goes wrong, and how do you prevent it? Would your fix still work if events were **changes** such as "add 50 to the balance" and later changes depended on earlier ones (for example, a withdrawal allowed only if the funds exist)?

> [!check]- Answer & Why  
> **The problem:** the replayed, older event arrives last and overwrites Y with X. Quarantining offset 40 while continuing broke per-key processing order, and Kafka's per-partition ordering cannot restore it: a replayed record is processed later than offset 41.
>
> **For full-state events:** give each event a per-account version number assigned at the source. The sink applies an event only if its version is greater than the stored one, checked atomically with the write. The replayed event is then correctly ignored as out of date.
>
> **For dependent changes:** that rule fails, because skipping the old event loses a change that still counts. Instead, **hold the whole key**: once one event for an account is quarantined, quarantine that account's later events too, then replay them all in order. Record the held keys durably so a restarted or reassigned consumer still knows them. Other accounts keep flowing.

---

### Retention Anchors

**Core primitives**

- **Write-audit-publish:** hide, check, then expose atomically.
- **Blocking check:** failure means readers keep the old version.
- **Warning check:** failure is recorded, publication continues, and someone must look.
- **Dead-letter quarantine:** keep the original, the reason and the source position.

**Causal edges**

- Audit before publish → readers never see data that failed a blocking check.
- Quarantine one record → healthy records keep moving, but a visible gap opens.
- Stable quarantine key → reruns do not pile up duplicate entries.
- Durable corrections + rerun through the same gate → the repair survives later reruns.
- DLQ acknowledgement before offset commit → possible duplicate, but no loss at this step.

**Boundary conditions**

- Checks catch only what someone encoded. Passing is not proof of correctness.
- Audit and publish must use the same data. A shared staging area that two runs can overwrite breaks this, so give each run its own.
- A dead-letter topic has retention. Unrepaired records can expire.
- Skipping a record is unsafe when later records depend on it.
- Transient failures call for retries, not quarantine.
