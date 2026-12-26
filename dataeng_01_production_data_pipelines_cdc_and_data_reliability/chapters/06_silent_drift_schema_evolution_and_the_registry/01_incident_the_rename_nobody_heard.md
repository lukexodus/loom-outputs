## Incident: The Rename Nobody Heard

At 09:00 UTC on Tuesday, 3 March 2026, the team that owns an order database renames the column `amount` to `total_amount`. Their application is updated at the same time and works correctly. Your pipeline keeps running, nothing crashes and every monitor stays green. Your revenue numbers are now wrong.

### Advance Organizer

**Where you are:** Chapter 6 of 9, unit 48 of 72: *Silent Drift: Schema Evolution and the Registry*.

**What you bring:**

- **Compatibility:** backward means a new reader can read old data, and forward means an old reader can read new data.
- **Transactional, idempotent apply:** you write data and progress together, so that a retry does no extra damage.
- **Idempotent daily aggregator:** you can recompute a day and overwrite its result safely.

**The problem solved here:** your pipeline already survives crashes, duplicates and late events. None of those defences notices when the *shape* of the source data changes. An effectively-once pipeline can write the same wrong value, exactly once in effect, with perfect reliability.

**Three new ideas:** schema drift, silent null substitution, and strict decoding that fails loudly. **Decoding** means turning a received message into the record your code works with.

> [!question] Entry Prediction  
> Your consumer reads each change event with `row.get("amount")`. In Python, `.get` returns `None` when a key is missing, and `None` is stored in a database as NULL. After the rename, what do you expect to find on Wednesday?
>
> A. The consumer crashed on the first renamed event.  
> B. New orders have a NULL amount, and older orders are safe.  
> C. New orders have a NULL amount, and some older orders have lost theirs too.  
> D. Nothing is wrong, because the database handles renames.

> [!check]- Answer & Why  
> **C.** `.get` never raises for a missing key, so A does not happen. B is the tempting answer, but a change event is also sent when an *old* order is updated. Its new image carries `total_amount`, the reader finds no `amount`, and your upsert replaces a good stored value with NULL. The source kept every value (D is true only of the source), but your copy did not.

### Concrete-to-Abstract Model

#### The grounded case

Before 09:00 on Tuesday, your destination table `orders_current` is correct:

| order_id | customer_id | amount | status | created_day |
| --- | --- | --- | --- | --- |
| 101 | 7 | 50 | paid | 2026-03-02 |
| 102 | 8 | 30 | paid | 2026-03-02 |
| 103 | 7 | 40 | paid | 2026-03-02 |
| 104 | 8 | 25 | paid | 2026-03-03 |

After the rename, three changes arrive:

| Source position (LSN) | Operation | order_id | What happened |
| --- | --- | --- | --- |
| 5001 | insert | 105 | New Tuesday order, total 60, customer 9 |
| 5002 | insert | 106 | New Tuesday order, total 20, customer 9 |
| 5003 | update | 103 | Monday's order marked `shipped`, total still 40 |

Here is the third event, in the change-event layout you already know:

```json
{
  "op": "u",
  "after": {"order_id": 103, "customer_id": 7, "total_amount": 40,
            "status": "shipped", "created_day": "2026-03-02"},
  "source": {"lsn": 5003}
}
```

The value 40 is right there. It is under a name your reader does not ask for.

#### The path of the damage

```mermaid
flowchart LR
    S["Source orders<br/>amount renamed to total_amount"] --> E["Change event 5003<br/>after.total_amount = 40"]
    E --> R["Tolerant reader<br/>row.get('amount') gives None<br/>BREAK HIDDEN HERE"]
    R --> T["orders_current<br/>40 overwritten by NULL"]
    T --> A["Daily revenue<br/>SUM skips NULL"]
    T --> F["Customer spend feature<br/>too low, or NULL"]
    A --> D["Dashboard<br/>plausible but wrong"]
```

#### Naming what you just saw

**Schema drift** is when the shape of the data actually arriving moves away from the shape your code assumes, without the two being changed together. The shape includes field names, types and whether a value may be empty.

A schema is a promise about record shape. Here the promise changed on one side only. In compatibility terms, an old reader met new data and could not read it correctly, so the change is not forward compatible. That label describes the situation. It does not make anything raise an error.

**Silent null substitution** is when a reader turns "I could not find this field" into "this field is empty". A **tolerant lookup**, one that returns a fallback value instead of failing, does exactly this. Two different facts collapse into one:

| What the event holds | What it means | `row.get("amount")` | `row["amount"]` |
| --- | --- | --- | --- |
| `"amount": 40` | The value is 40 | `40` | `40` |
| `"amount": null` | The source says it is empty | `None` | `None` |
| no `amount` key | Your assumption about the shape is wrong | `None` | raises `KeyError` |

The last two rows are identical under `.get`. After that line, no later code can tell them apart.

#### The invariant

> For every field your consumers depend on, the pipeline writes the value the source sent, or it writes nothing and stops. **"I did not find it" must never become "it is empty."**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trace the break station by station

The reader that was in production:

```python
def decode_order(event):          # inserts and updates only
    row = event["after"]
    return {
        "order_id": row["order_id"],
        "customer_id": row.get("customer_id"),
        "amount": row.get("amount"),          # hides the break
        "status": row.get("status"),
        "created_day": row.get("created_day"),
        "lsn": event["source"]["lsn"],
    }
```

**Step 1: the reader.** For events 5001 to 5003, `amount` becomes `None`. *Why it matters:* this is the only point where the evidence (a missing key) exists, and the line discards it.

**Step 2: the table.** Your position-guarded upsert writes a row only if the incoming LSN is newer than the stored one. LSN 5003 is newer, so 40 is replaced by NULL. *Why it matters:* the guard protects ordering. It says nothing about whether the content is sensible.

| order_id | amount stored | true amount |
| --- | --- | --- |
| 101 | 50 | 50 |
| 102 | 30 | 30 |
| 103 | **NULL** | 40 |
| 104 | 25 | 25 |
| 105 | **NULL** | 60 |
| 106 | **NULL** | 20 |

**Step 3: the aggregate.** `SUM` skips NULL inputs.

```sql
SELECT created_day,
       COUNT(*)      AS all_rows,
       COUNT(amount) AS rows_with_amount,   -- counts non-NULL only
       SUM(amount)   AS revenue
FROM orders_current
GROUP BY created_day;
```

| created_day | all_rows | rows_with_amount | revenue | true revenue |
| --- | --- | --- | --- | --- |
| 2026-03-02 | 3 | 2 | 80 | 120 |
| 2026-03-03 | 3 | 1 | 25 | 105 |

*Why it matters:* Monday fell from 120 to 80 although the rename happened on Tuesday. Drift damaged history.

**Step 4: the ML feature.** Customer 7's total spend reads 50 instead of 90. Customer 9 has only NULL amounts, so their `SUM` is NULL. If later code turns that NULL into 0, a model is told this customer never spent anything.

#### Misconception repair: "Row counts would have caught it"

| Check | Result here | Why |
| --- | --- | --- |
| Row count | passes | Every row arrived. |
| Uniqueness of `order_id` | passes | No duplicates. |
| Key-set reconciliation | passes | The keys match the source exactly. |
| Lag and heartbeat | pass | Events flow on time. |
| NULL count on `amount` | **fails** | The source requires a value, but 3 rows have none. |
| Sum of `amount` against source | **fails** | The values differ. |

Counting rows and keys tells you *which* records exist. It cannot tell you what is *inside* them.

#### Worked repair of the reader: strict decoding

**Strict decoding that fails loudly** means the reader states what it expects, checks every expectation, and raises an error with useful detail when one is not met.

```python
class DecodeError(Exception):
    pass

# field name: (Python type, may the value be NULL?)
EXPECTED = {
    "order_id": (int, False),
    "customer_id": (int, False),
    "amount": (int, False),
    "status": (str, False),
    "created_day": (str, False),
}

def decode_order(event):          # inserts and updates only
    row, lsn = event["after"], event["source"]["lsn"]
    record = {"lsn": lsn}
    for field, (kind, nullable) in EXPECTED.items():
        if field not in row:                      # absent
            raise DecodeError(f"lsn {lsn}: no '{field}', got {sorted(row)}")
        value = row[field]
        if value is None:                         # present but empty
            if not nullable:
                raise DecodeError(f"lsn {lsn}: '{field}' is NULL")
        elif type(value) is not kind:             # wrong type
            raise DecodeError(f"lsn {lsn}: '{field}' has wrong type")
        record[field] = value
    return record
```

Even a nullable field must be *present*. Permission to be empty is not permission to disappear. This assumes your capture format sends every column in `after`. Check that for your source, and handle any special "value not sent" marker explicitly.

An error is only loud if it also stops progress:

```python
def apply_batch(conn, events):
    try:
        cur = conn.cursor()
        for event in events:
            record = decode_order(event)   # may raise
            upsert_order(cur, record)      # position-guarded
        save_progress(cur, events[-1])     # same transaction
        conn.commit()
    except Exception:
        conn.rollback()                    # no partial batch, no progress
        raise                              # let monitoring see it
```

#### Where to put the check

```mermaid
flowchart LR
    DB["Source log"] --> C["Capture<br/>persist, then acknowledge"]
    C --> Raw["Raw change table<br/>events as received"]
    Raw --> Dec{"Strict decode"}
    Dec -->|matches| Tx["One transaction<br/>upsert and progress"]
    Dec -->|mismatch| Stop["Roll back, stop, alert"]
```

Place the strict check *after* raw storage. Capture keeps saving and acknowledging events, so the replication slot does not hold back the source log while you investigate. Only the apply step stops.

With this design, event 5001 raises an error. Monday stays at 120. Tuesday shows only 25, which is still incomplete: **strictness does not produce the right answer.** It gives you an undamaged history, a visible stall and an alert that names the problem. The lag then breaks your freshness objective, so consumers can be told the data stops at 09:00.

#### Misconception repair: "A breaking change raises an error immediately"

In this incident the rename succeeded, the JSON parsed, the reader returned a record, the upsert committed and the query ran. JSON parsing checks syntax, not your expectations. An error appears only where something *checks*. A `NOT NULL` rule on the destination `amount` column would have been such a check, but analytical tables are often created without one.

#### Misconception repair: "Filling missing fields with NULL is more robust"

It keeps the process running by giving up correctness. A robust pipeline is right, or it says that it cannot be right. A default value is legitimate when the agreed schema says a field may be absent and states what absence means. It should not be a reflex applied to every lookup.

#### Faded step 1: you finish the trace

> [!question] A different rename  
> Start again from the four correct rows. This time `status` is renamed to `order_status`, and the tolerant reader runs. Orders 105 (60, paid) and 106 (20, paid) are inserted on Tuesday. The dashboard runs:
>
> `SELECT SUM(amount) FROM orders_current WHERE created_day = '2026-03-03' AND status = 'paid';`
>
> Fill in: (1) the stored `status` of order 105, (2) the query result, (3) the true result, (4) whether a NULL check on `amount` notices.

> [!check]- Answer & Why
>
> 1. NULL, because `.get("status")` found no key.
> 2. **25.** A NULL status does not satisfy `status = 'paid'`, so only order 104 is counted.
> 3. **105**, from 25 + 60 + 20.
> 4. No. Every `amount` is correct.
>
> The break appears in a revenue number although no money column changed. Check every field a consumer uses, including fields used only in filters, joins and grouping.

#### Faded step 2: repair the damage

First ask the source team what `total_amount` *means*. It might now include tax. Code cannot infer that from a name. Suppose they confirm the meaning is unchanged. You then tell the decoder, explicitly, that exactly one of `amount` or `total_amount` must be present and that both fill your `amount` column. Neither or both raises an error.

> [!question] The replay that does nothing  
> You pause the apply step, fix the decoder and replay events 5001 to 5003 from the raw change table. Your upsert still writes only when `incoming LSN > stored LSN`. What is the stored amount of order 103 afterwards? How would you repair it safely?

> [!check]- Answer & Why  
> **Still NULL.** The damaged row already stores LSN 5003, so 5003 is not greater than 5003. The guard treats your correction as a duplicate.
>
> One safe procedure:
>
> 1. Copy `orders_current` to `orders_repair`.
> 2. Replay, in LSN order, from 5001 to the end of the raw table into the copy. For this repair only, write when `incoming LSN >= stored LSN`. Each damaged row's latest event is then accepted again, while older events are still rejected.
> 3. Check for unexpected NULLs and compare amounts with the source. Explain any difference by changes newer than your last replayed position.
> 4. Publish the copy atomically, with progress set to the last replayed position, and resume with the normal `>` rule.
> 5. Recompute and overwrite the daily results for **both** 2 and 3 March.
>
> Running the replay twice gives the same result, because it assigns values and adds nothing. If the needed raw events no longer exist, you must re-read the affected data from the source.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague says: "The rename was on Tuesday, so only Tuesday onward can be wrong. Row counts match, so even that is fine." Refute both claims using the mechanism.

> [!check]- Answer & Why  
> **Dates:** damage follows *when a row was changed*, not when it was created. Updating Monday's order 103 after the rename sent an image without `amount`, and the upsert overwrote 40 with NULL.
>
> **Counts:** the rows and keys all arrived, so counts match. The loss is inside a column. `SUM` skips NULL and returns a smaller, believable number.

> [!question] Transfer: tickets for an AI assistant  
> A pipeline captures a `tickets` table and turns each ticket's text into an **embedding**, a list of numbers used to find texts with similar meaning. The vector is upserted by `ticket_id`. The reader uses `text = row.get("body") or ""`. The source renames `body` to `message_body`. The table also has a nullable `closed_at`.
>
> 1. What goes wrong, and would a NULL check find it?
> 2. State the strict rules for `body` and `closed_at`.
> 3. Someone proposes: "Catch `DecodeError`, log it, skip the event and continue." Is that acceptable?

> [!check]- Answer & Why
>
> 1. The missing key becomes an **empty string**. New and updated tickets are embedded from nothing, and updates replace good vectors. A NULL check finds nothing, and the vector count can look normal. The substitute value does not have to be NULL to hide a break.
> 2. `body`: present, a string, not NULL. `closed_at`: present, a string or NULL. An explicit NULL means the source sent "empty". A missing key means the shape changed, so raise.
> 3. No. If progress moves past the skipped event, your destination has lost that change. After a rename, *every* affected event would be skipped. You have replaced silent NULLs with silent gaps plus a log message. Stop before advancing progress, keep the raw events, fix the reader, then resume.

### Retention Anchors

**Core primitives**

- **Schema drift:** arriving data no longer has the shape the reader assumes.
- **Silent null substitution:** "not found" is recorded as "empty".
- **Strict decoding:** check presence, emptiness and type, then raise with the position and the details.

**Causal edges**

- Rename → tolerant lookup returns a fallback → upsert overwrites good values → `SUM` skips NULL → a believable wrong number.
- Absent field → strict decoder raises → rollback and no progress → lag and alert → repair from raw events.

**Boundary conditions**

- Row counts, key matching, lag and heartbeats do not check values.
- Strict decoding checks shape and type, not meaning. If `amount` silently changed from pesos to centavos, both integers would pass.
- Stopping protects correctness at the cost of freshness. Make the stall visible and keep raw capture running.
- A normal `>` position guard blocks a same-position correction, so plan the repair deliberately.

**One sentence to keep:** the lookup that avoids the crash can be the line that destroys the data.

**Next:** *How a Reader Resolves a Writer's Record* examines the rules that decide what a reader receives when its expected shape differs from the writer's.
