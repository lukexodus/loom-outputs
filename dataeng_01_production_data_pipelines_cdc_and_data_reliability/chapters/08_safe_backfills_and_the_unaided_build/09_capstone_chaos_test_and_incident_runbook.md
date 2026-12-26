## Capstone Chaos Test and Incident Runbook

### Advance Organizer

**Where you are:** this is the final unit. In *Capstone Build: End to End by Hand* you built a pipeline from change capture through to consumer tables without managed ETL tools.

**The problem:** you tested each defence against one failure at a time. Real failures overlap, and the way you handle one can change what another does.

Three plain-language terms before we start:

- A **fault** is one thing that goes wrong.
- A **chaos test** means causing faults on purpose, to see what your pipeline does.
- An **incident** is a period when people or programs are receiving wrong, late or missing data.

| New idea | The question it answers |
| --- | --- |
| Combined failure scenario | What happens when faults overlap? |
| Symptom-to-invariant triage | Something looks wrong. What do I check first? |
| Recovery runbook | How do I fix it and prove it is fixed? |

---

> [!question] Entry Prediction  
> Your pipeline has passed five separate tests: a crash, duplicate deliveries, a renamed column, a late order, and a change of money units from dollars to cents. You now cause all five in one run.
>
> Commit to answers before reading on:
>
> 1. Is passing all five separate tests enough to expect a correct revenue figure?
> 2. If revenue is wrong, will comparing row counts between source and pipeline reveal it?

> [!check]- Answer & Why
>
> 1. **No.** A separate test shows that a defence works when nothing else is happening. It says nothing about an event that needs two defences at once, or a repair that one defence blocks.
> 2. **Not necessarily.** A row count asks "did the rows arrive?" It cannot ask "do the values mean what we think?" In the case below, every row arrives and the revenue is still badly wrong.

---

### Concrete-to-Abstract Model

#### The grounded case

A shop has an `orders` table in its transactional database. Your pipeline reads the database's write-ahead log (the ordered record of committed changes) and feeds:

- **bronze:** every change exactly as received
- **silver:** one current row per order, applied only if its log position is newer
- **gold:** revenue per day, read by a dashboard
- an ML feature, "customer spend over 30 days", computed from silver

An `order_items` table is captured too. Its item prices give you a second, independent record of what each order is worth.

For readability, log positions are consecutive integers and each transaction holds one change. All orders shown were placed on 26 December.

| Position | What the source did | What the pipeline did |
| --- | --- | --- |
| 101 | Insert order 1, `amount` = 40 | Stored and confirmed |
| 102 | Insert order 2, `amount` = 60 | Stored, then **crashed** before confirming |
| 103 | Insert order 5, `amount` = 20 | Stored, not confirmed |
| (consumer down) | Column **renamed** `amount` → `total_amount` | Nothing yet |
| 102, 103 again | **Duplicate** delivery after restart | Ignored by the position guard |
| 104 | Insert order 3, `total_amount` = 50 | Strict decoder halted; on-call added the new name; resumed |
| 105 | Delete order 5 | Marked deleted (tombstone) |
| (day closes) |  | Audit passed; published **150** |
| 106 | App now writes **cents**. Order 4, placed 23:58, `total_amount` = 3000, arrives **late** | Day recomputed; published **3150** |

The correct figure is $40 + 60 + 50 + 30 = 180$ dollars.

Every defence did something reasonable. The failure is in the last row. The audit runs when a day first closes, but the late-event path recomputes and publishes **without auditing**. A late order in dollars would have been harmless. A cents order arriving on time would have been blocked.

#### The structure

```mermaid
flowchart LR
  S[("Source OLTP<br/>rename + cents change")] -->|write-ahead log| C["CDC consumer<br/>crash + redelivery"]
  C --> B[("Bronze<br/>keeps duplicates and both schemas")]
  B --> V[("Silver<br/>position-guarded")]
  V -->|day closes| A{"Audit"}
  A -->|pass| G["Gold revenue"]
  V -->|late event: recompute<br/>NO AUDIT| G
  V --> F["ML spend feature"]
```

The diagram shows two routes into gold, and only one is guarded. It also shows that the ML feature reads silver, so it never passes through gold at all.

#### The abstraction

A **combined failure scenario** is a test in which several faults overlap in one run, and the result is judged against an expected answer that the pipeline did not compute.

It has three ingredients:

1. **Overlap:** one event is hit by two faults, or a fault strikes while you are repairing another.
2. **Independent truth:** here, the sum of order items.
3. **Invariants:** statements that must hold however the run went.

The invariant that matters here, for day $d$ at source position $P$:

$$
\text{gold}_P(d) = \sum_{k \,\in\, \text{live orders}_P(d)} \text{item total}(k)
$$

"Live" means not deleted as of position $P$.

#### Symptom-to-invariant triage

**Triage** means deciding what to check first. **Symptom-to-invariant triage** turns "the number looks wrong" into "which promise is broken, and in which layer?"

| Symptom | Invariant at risk | First check | You met it in |
| --- | --- | --- | --- |
| Total high, repeated keys | Uniqueness | `GROUP BY order_id HAVING COUNT(*) > 1` | *The Retry That Inflated Revenue* |
| Sales land on the wrong day | Windows use business time | Compare event date with processing date | *Yesterday's Sales Counted Today* |
| Total low, row counts match | Required values are present | Count nulls in required columns | *The Rename Nobody Heard* |
| Total wildly off, row counts match | Values keep their meaning | Cross-table violation query | *Every Row Arrived, Every Price Was Wrong* |
| Total high, extra keys | Deletes reach the sink | Compare key sets with the source | Ghost rows |
| Numbers old | Freshness | End-to-end lag and heartbeat | Freshness objective |

Then walk the layers in order (source, bronze, silver, gold), comparing at one source position. The **first layer where the invariant breaks** tells you where to look.

#### The recovery runbook

A **recovery runbook** is a written procedure, prepared before the incident, in which every step has an action, the evidence you expect, and a condition for stopping.

```mermaid
flowchart TD
  A["1. Contain: stop publishing bad data"] --> B["2. Triage: find the broken invariant and layer"]
  B --> C{"3. Are all needed changes still available?"}
  C -->|yes| D["4. Fix the cause"]
  C -->|no| R["Re-snapshot and remove deleted rows"] --> D
  D --> E["5. Backfill into a shadow table"]
  E --> F{"6. Caught up and invariants hold?"}
  F -->|no| B
  F -->|yes| H["Swap atomically"]
  H --> I["7. Add this scenario to the test suite"]
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: running the runbook

**Step 1. Contain.** Hold gold publication and mark the dashboard as under incident. Stop serving the affected feature, or serve its last good value. Pause anything that sends emails or coupons from this data.

*Keep capture and bronze running.* If you stop consuming, the source database must retain its log for you, and that can fill its disk and stall checkout.

**Step 2. Triage.** Check at position 106.

| Check | Source | Silver | Verdict |
| --- | --- | --- | --- |
| Live order count | 4 | 4 | passes |
| Total of `total_amount` / `amount` | 3150 | 3150 | passes |
| Order amount equals its item total | order 4: 3000 vs 30 | order 4: 3000 vs 30 | **fails** |

*Why the first two pass:* the source itself holds the wrong-unit value. Matching the source proves faithful copying, not correct meaning. Only a rule comparing two independently written facts exposes it.

The violation query:

```sql
SELECT o.order_id, o.amount, SUM(i.qty * i.unit_price) AS item_total
FROM silver_orders o
LEFT JOIN silver_order_items i ON i.order_id = o.order_id
WHERE o.deleted = FALSE
GROUP BY o.order_id, o.amount
HAVING o.amount IS NULL
    OR SUM(i.qty * i.unit_price) IS NULL
    OR o.amount <> SUM(i.qty * i.unit_price);
```

The join fans out to one row per item, so group by order and do not sum `o.amount`. The `IS NULL` tests matter because a comparison with null would otherwise let a missing value slip through. This assumes item rows also exclude deleted items.

**Step 3. Check recoverability.** Compare three watermarks:

- what bronze has durably stored without gaps (through 106)
- what the source has been told is safe (its confirmed position)
- the oldest change still obtainable

In PostgreSQL, `pg_replication_slots` shows the confirmed position, and a `wal_status` of `lost` means required log has been removed. Here bronze has everything from 101 to 106, so you can rebuild from bronze alone.

**Step 4. Fix the cause at the boundary.**

- The producer team rolls back the cents change. The first dollar write after it is at position 107.
- The producer also repairs order 4 in the source. Otherwise source and sink will disagree after your fix.
- The late-event path gets the **same audit** as the day-close path.
- The decoder keeps a mapping for each schema version.
- A recorded rule says: positions in $[106, 107)$ are in cents.

The rename also needs a schema check. Compare old and new readers in both directions:

| Proposed change | New reader, old data | Old reader, new data | Decision |
| --- | --- | --- | --- |
| Plain rename, no defaults | fails | fails | Reject |
| Rename with an Avro alias, no defaults | works | fails | Reject under full compatibility |
| Remove one nullable field, add another, both default null | "works", reads null | "works", reads null | **Passes the gate, loses the values** |
| Expand-contract: add `total_amount` with a default, keep `amount`, write both | works | works | Accept, then retire `amount` after the deprecation window |

A registry checks structure. It cannot see dollars becoming cents, because name and type stay the same. It also never sees a database `ALTER TABLE` unless your migration gate sends the change to it. Run the check against all earlier versions, since bronze still holds old records.

**Step 5. Backfill into a shadow table.** First, why not just replay over silver with the corrected rule? Order 4 is already stored at position 106. The guard accepts only a **newer** position, so the corrected copy of 106 is rejected.

This is the sharpest combined effect in the incident: **the defence against duplicates blocks the repair of the unit change.** Build a fresh table instead.

Save this as `chaos.py` and run it with `python3 chaos.py`. It models the crash by its effect, the redelivered records.

```python
import random, sqlite3

def rec(pos, op, order_id, version, amount=None):
    field = {1: "amount", 2: "total_amount"}[version]
    return (pos, op, order_id, version, {} if op == "delete" else {field: amount})

# Bronze: exactly what arrived, in arrival order
BRONZE = [
    rec(101, "insert", 1, 1, 40),
    rec(102, "insert", 2, 1, 60),
    rec(103, "insert", 5, 1, 20),
    rec(102, "insert", 2, 1, 60),    # redelivered after the crash
    rec(103, "insert", 5, 1, 20),    # redelivered after the crash
    rec(104, "insert", 3, 2, 50),    # first record after the rename
    rec(105, "delete", 5, 2),
    rec(106, "insert", 4, 2, 3000),  # late, and written in cents
]
AFTER_PIN = rec(107, "insert", 6, 2, 10)      # late, after the producer rollback
ITEMS = {1: 40, 2: 60, 3: 50, 4: 30, 6: 10}   # per-order totals from order_items

FIELD = {1: "amount", 2: "total_amount"}      # version-aware decoding
CENTS_FROM, CENTS_TO = 106, 107               # pinned unit rule, half-open

db = sqlite3.connect(":memory:")

def new_table(name):                          # names are our constants, not user input
    db.execute(f"CREATE TABLE {name} (order_id INTEGER PRIMARY KEY, "
               "amount NUMERIC, deleted INTEGER, pos INTEGER)")

def apply(table, record, unit_rule):
    pos, op, order_id, version, row = record
    amount = None
    if op != "delete":
        amount = row[FIELD[version]]          # a missing field fails loudly
        if unit_rule and CENTS_FROM <= pos < CENTS_TO:
            amount = amount / 100             # toy data; use a decimal type for money
    db.execute(f"""INSERT INTO {table} VALUES (?, ?, ?, ?)
        ON CONFLICT (order_id) DO UPDATE
        SET amount = excluded.amount, deleted = excluded.deleted, pos = excluded.pos
        WHERE excluded.pos > {table}.pos""",
        (order_id, amount, op == "delete", pos))

def live(table):
    return db.execute(f"SELECT order_id, amount FROM {table} "
                      "WHERE deleted = 0 ORDER BY order_id").fetchall()

def revenue(table):
    return sum(amount for _, amount in live(table))

def violations(table):
    return [(k, a, ITEMS[k]) for k, a in live(table) if a != ITEMS[k]]

def build(table, records):
    new_table(table)
    for r in records:
        if 101 <= r[0] < 107:                 # pinned input range
            apply(table, r, unit_rule=True)

new_table("silver")
for r in BRONZE:
    apply("silver", r, unit_rule=False)
print("incident        ", revenue("silver"), violations("silver"))

for r in BRONZE:
    apply("silver", r, unit_rule=True)
print("replay in place ", revenue("silver"), violations("silver"))

build("shadow", BRONZE)
print("shadow rebuild  ", revenue("shadow"), violations("shadow"))

shuffled = BRONZE[:]
random.Random(7).shuffle(shuffled)
build("shadow2", shuffled)
print("deterministic   ", live("shadow") == live("shadow2"))

apply("shadow", AFTER_PIN, unit_rule=True)
print("after catch-up  ", revenue("shadow"), violations("shadow"))
print("key set matches ", {k for k, _ in live("shadow")} == set(ITEMS))
```

Output:

```text
incident         3150 [(4, 3000, 30)]
replay in place  3150 [(4, 3000, 30)]
shadow rebuild   180 []
deterministic    True
after catch-up   190 []
key set matches  True
```

Each ingredient of the backfill removes a specific wrong answer:

| Attempted backfill over bronze | Result | What was missing |
| --- | --- | --- |
| Sum the field `amount` in every row | 200 | New schema ignored; duplicates and deleted order counted |
| Read both names, sum every insert | 3250 | Deduplication and deletes |
| Latest row per order, both names | 3150 | Unit rule |
| Latest per order, both names, unit rule | **180** | Nothing |

**Deterministic** means the same declared inputs give the same output. Those inputs are the bronze range $[101, 107)$, the code version, and the unit rule. Today's date and current source values play no part.

**Step 6. Catch up, verify, swap.** Apply changes after the pinned range (position 107), recompute gold and the ML feature from the shadow table, then check:

| Evidence | Before | After |
| --- | --- | --- |
| Cross-table violations | 1 | 0 |
| Day revenue | 3150 | 190, equal to the item totals |
| Live keys compared with source | match | still match |
| Rebuild from shuffled input | not tested | identical |

The figure is 190 rather than 180 because order 6, a real sale, arrived during the repair.

Swap old for new in one transaction and keep the old table for rollback. In PostgreSQL, a view stays attached to the table it was built on even after a rename, so recreate dependent views in that same transaction. Resume publishing only after the swap.

Record when bad values were visible. A rebuild cannot undo decisions already made from them, and ML training rows built in that window need to be rebuilt or excluded.

**Step 7. Prevent.** Add this exact overlapping run to your automated tests, including the late cents order.

#### Faded step A: recovering the watermark

> [!question] Fill in the decision  
> In a second run, bronze durably holds positions 101, 102, 103 and 106. As above, positions are consecutive, so 104 and 105 are missing.
>
> What do you do if the source's confirmed position is (a) 103, or (b) 106?

> [!check]- Answer & Why  
> The contiguous completed prefix ends at **103**. The highest stored position, 106, is not a safe watermark because it has a hole behind it.
>
> **(a)** Restart so that delivery resumes from 104. The source still owes you those changes. Receiving 106 again is harmless under the position guard.
>
> **(b)** The source was told 106 was safe, for example by a consumer that confirmed before persisting. A replication slot will not send the earlier changes again. Unless you hold another copy of the log, this is an **unrecoverable gap**: take a new snapshot with a consistent handoff position, then mark as deleted every silver key that is absent from it. Without that second action, order 5 (deleted at 105) stays as a ghost row worth 20.
>
> Also note that your position-based cents rule will not apply to snapshot rows. Confirm the source has been repaired, or use a per-row rule.
>
> Real log positions are not consecutive numbers, so track completion in delivery order instead of looking for missing integers.

#### Faded step B: failure during the repair

> [!question] Complete the reasoning  
> The shadow build writes its rows, then crashes before saving its backfill checkpoint. While you restart it, position 108 arrives: **delete order 2**.
>
> 1. What does rerunning the chunk do?
> 2. What must happen before the swap, and what will revenue be?
> 3. Why must a deleted order stay as a tombstone instead of being removed?

> [!check]- Answer & Why
>
> 1. **Nothing changes.** Each rewrite has a position equal to the stored one, so the guard rejects it. A repeat is harmless because the operation is idempotent, not because it ran only once.
> 2. Catch up through 108. Revenue becomes $190 - 60 = 130$. Swapping earlier would publish a table that has already fallen behind the source.
> 3. The tombstone remembers position 108. If the row were removed, a late chunk or replay carrying order 2 at position 102 would find nothing to compare against and would bring the order back.

#### Misconception repair

| Misconception | Why it is wrong | Evidence |
| --- | --- | --- |
| "It survived each fault, so it survives them together." | Faults can reach an unguarded path, or one defence can block another repair. | Late + cents skipped the audit; the position guard blocked the fix. |
| "Correct the dashboard number and the incident is over." | The number is computed from data that is still wrong. | See below. |
| "The broker gives exactly-once, so the sink need not be idempotent." | Writing to an external database and confirming receipt are separate actions. A crash between them causes redelivery. | 102 and 103 arrived twice. |
| "Polling `updated_at` also captures deletes." | A hard-deleted row is no longer there to be returned. Heavy or locking polls can also slow OLTP writes. | A poller would keep order 5 and its 20 dollars. |
| "Row counts would catch corruption." | Counts test presence, not meaning. | 4 = 4 while revenue was 3150 instead of 180. |

**The dashboard patch, played out:** suppose someone runs an `UPDATE` setting gold to 180. Silver still holds 3000. When order 6 arrives, the day is recomputed from silver as $3150 + 10 = 3160$. The patch is gone, and the ML feature was wrong the whole time.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Our duplicate test and our unit-change test both pass, so a unit change during redelivery is covered." Explain, using cause and effect, why this does not follow.

> [!check]- Answer & Why  
> The two defences interact through shared state. The duplicate defence records each row's position and refuses anything not newer. If a wrong-unit value gets stored first, a corrected replay has the same position and is refused. The duplicate test never needs to overwrite a row at the same position, and the unit test usually blocks the value before it is stored. Neither exercises repair after storage. A good answer names the **shared state**, the **order of events**, and the **path that neither test covered**.

> [!question] 2. Apply it to a new system  
> A courier's database has `shipments(shipment_id, weight)` and `parcels(parcel_id, shipment_id, weight_kg)`. A daily table of total weight loaded feeds a dashboard and a delivery-time model.
>
> Overnight, the consumer crashes and receives some changes again, cancelled shipments are hard-deleted, and scans arrive late. An app update rolled out **server by server** makes updated servers write `shipments.weight` in grams while the others still write kilograms. The dashboard shows an enormous total, and row counts match.
>
> Write your plan: (a) what to contain, (b) the check that isolates the bad rows, (c) how to convert them, (d) how to rebuild, (e) what evidence permits release.

> [!check]- Answer & Why  
> **(a)** Hold publication of the daily table and the model's weight feature. Keep capture running so the source log does not pile up.
>
> **(b)** Compare each live shipment's weight with the sum of its parcel weights, flagging mismatches and missing values. Row counts cannot detect a unit change.
>
> **(c)** A log-position range **fails here**, because kilogram and gram writes are interleaved during a server-by-server rollout. Decide row by row: if the weight equals the parcel sum, it is kilograms; if it equals 1000 times the parcel sum, it is grams; otherwise quarantine it. Compare both at the same source position. Ask the producer to repair the source and record the unit explicitly from now on.
>
> **(d)** Build a fresh shadow table from a pinned bronze range, keeping the latest version per shipment, retaining tombstones, and decoding by schema version. Do not replay over silver, since the position guard would reject corrections. Then catch up on newer changes.
>
> **(e)** No unexplained violations; live keys match the source at one position; no duplicate keys; a second run from the same inputs gives the same rows; lag is within the freshness objective. Then swap atomically, keep the old table, and check the late-event path is audited too.
>
> If quarantined rows remain, say so with the published figure or halt it. A total that silently leaves rows out is another wrong total.

---

### Retention Anchors

**Core primitives**

- **Combined failure scenario:** overlapping faults, judged against independent truth.
- **Symptom-to-invariant triage:** name the broken promise, then find the first layer that breaks it.
- **Recovery runbook:** contain, triage, check recoverability, fix, backfill, verify and swap, prevent.

**Causal edges**

- Unguarded publish path + late bad value → corruption reaches consumers.
- Position guard + same-position correction → repair rejected → rebuild in a shadow table.
- Confirm before persisting + crash → gap → re-snapshot.
- Removing a tombstone + replay → deleted row returns.
- Patching gold + recompute from bad silver → bad number returns.

**Boundary conditions**

- Source-to-sink agreement proves faithful copying, not correct values.
- A position-based conversion rule works only if the change has a clean boundary in the log.
- Rebuilding from bronze works only while bronze holds the needed changes.
- Independent truth is only as good as its independence. If the same faulty code writes orders and items, both can be wrong together.
- A rebuild corrects stored data. It does not recall emails sent or decisions made.
- Passing a chaos test shows the pipeline handled **that** run. It does not prove that every ordering of faults is safe.
