## Incident: The Slot Is Gone

A shop's customer table feeds a warehouse table through change data capture (CDC). On Friday at 18:00 the machine running the consumer dies. Over the weekend the source database's disk fills with retained log, and an on-call engineer drops the replication slot to free space.

On Monday someone creates a slot with the same name, `shop_cdc`, and restarts the consumer. It connects, new changes arrive, and nothing reports an error.

### Advance Organizer

**Where you are:** Chapter 4, CDC that survives crashes. So far, recovery meant going back to a saved position and replaying the log. This unit covers the case where the log you need can no longer be had.

**What you are building on:**

- **First load** (*Half the Customers Are Missing*): a snapshot must be paired with the exact log position it represents, so streaming can start there.
- **Recovery watermark:** acknowledge a source position only after everything up to it is safely stored downstream.
- **Replication slot:** the source's bookmark for one consumer, which makes the source keep the log that consumer has not confirmed.

**Terms for this unit:**

| Term | Plain meaning |
| --- | --- |
| **LSN** / position | A number marking a place in the source log; bigger means later |
| **Gap** | A stretch of changes that your pipeline never received and cannot replay |
| **Invalidated slot** | A slot that still exists by name but that the database has marked unusable |
| **Re-snapshot** | Taking a full copy of the tables again, into a sink that already holds data |
| **Staging table** | A scratch table that holds the new copy before it touches the real one |

**The problem solved:** notice the gap, then make the sink correct again, including for rows that were deleted while nobody was listening.

> [!question] Entry Prediction  
> Positions are simplified to small integers.
>
> On Friday the warehouse holds `1 Ana silver`, `2 Ben gold`, `3 Cy bronze`, stored up to position 500.
>
> Over the weekend: at 520 Ana becomes gold, at 560 Ben is deleted, at 610 Dee (`4`, silver) is inserted. The new slot is created at 900. At 950 Cy becomes silver.
>
> After Monday's restart, what does the warehouse hold? Would a check comparing source and warehouse row counts pass?

> [!check]- Answer & Why  
> The warehouse holds `1 Ana silver`, `2 Ben gold`, `3 Cy silver`. The source holds `1 Ana gold`, `3 Cy silver`, `4 Dee silver`.
>
> Both have **3 rows**, so the count check passes. Yet Ana is stale, Ben should not exist and Dee is missing. One missed insert and one missed delete cancel each other in a count.
>
> **Why:** the new slot starts at 900. Changes at 520, 560 and 610 happened before it existed, so it never sends them.

### Concrete-to-Abstract Model

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" width="100%" role="img" aria-label="Log timeline: changes at 520, 560 and 610 fall between the sink watermark at 500 and the new slot at 900, and are never delivered">  
<title>Lost stretch of log (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="250" fill="`#ffffff`" />  
<text x="20" y="22" font-family="sans-serif" font-size="14" font-weight="bold" fill="`#111111`">Source log positions, not to scale (svg_diagram)</text>  
<rect x="110" y="48" width="420" height="96" fill="`#fde8e8`" stroke="`#b91c1c`" stroke-dasharray="5 4" />  
<text x="320" y="64" text-anchor="middle" font-family="sans-serif" font-size="13" font-weight="bold" fill="`#b91c1c`">GAP: the new slot never delivers these</text>  
<line x1="30" y1="128" x2="690" y2="128" stroke="`#111111`" stroke-width="2" />  
<polygon points="690,123 702,128 690,133" fill="`#111111`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`" text-anchor="middle">  
<circle cx="175" cy="128" r="6" fill="`#b91c1c`" /><text x="175" y="94">520</text><text x="175" y="110">update Ana</text>  
<circle cx="295" cy="128" r="6" fill="`#b91c1c`" /><text x="295" y="94">560</text><text x="295" y="110">delete Ben</text>  
<circle cx="415" cy="128" r="6" fill="`#b91c1c`" /><text x="415" y="94">610</text><text x="415" y="110">insert Dee</text>  
<circle cx="625" cy="128" r="6" fill="`#15803d`" /><text x="625" y="94">950</text><text x="625" y="110">update Cy</text>  
<line x1="110" y1="116" x2="110" y2="160" stroke="`#111111`" stroke-width="3" />  
<text x="110" y="176">500</text><text x="110" y="192">sink watermark</text>  
<line x1="530" y1="116" x2="530" y2="160" stroke="`#15803d`" stroke-width="3" />  
<text x="530" y="176">900</text><text x="530" y="192">new slot starts</text>  
<text x="625" y="146" fill="`#15803d`">delivered</text>  
</g>  
<path d="M 135 200 Q 320 250 500 200" fill="none" stroke="`#1d4ed8`" stroke-width="2" stroke-dasharray="6 4" />  
<polygon points="500,200 486,201 493,212" fill="`#1d4ed8`" />  
<text x="320" y="243" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#1d4ed8`">ask to start at 500, silently moved to 900</text>  
</svg>

A slot's name is only a label. A new slot with an old name has its own starting point and none of the old one's history.

You might expect that asking the new slot to start at 500 would raise an error. In PostgreSQL the server instead would skip ahead to the confirmed_flush_lsn, which is the slot's own confirmed position. In a test on PostgreSQL 16 for this unit, the server wrote one line to its log ("has been already streamed, forwarding to ..."), and the client received only the newer change, with no error. [postgresql](https://www.postgresql.org/message-id/e22a4606333ce1032e29fe2fb1aa9036e6f0ca98.camel%40j-davis.com)

#### Concept 1: Detecting an unrecoverable gap

A gap is **unrecoverable** when no log replay can fill it. Check for it before streaming, using two facts from two places:

- **W**, the watermark your **sink** has durably stored.
- The slot's row on the **source**:

```sql
SELECT wal_status, confirmed_flush_lsn
FROM pg_replication_slots
WHERE slot_name = 'shop_cdc';
```

`confirmed_flush_lsn` marks how far the consumer has confirmed; the source treats anything committed earlier as no longer available to that slot. [postgresql](https://www.postgresql.org/docs/17/view-pg-replication-slots.html)

Because you **persist, then acknowledge**, a healthy slot can never be ahead of the sink. That gives the invariant:

$$
\text{log is continuous} \Rightarrow \text{slot is usable and } confirmed \le W
$$

| What you see | Meaning | Action |
| --- | --- | --- |
| No slot row | Dropped, or absent on a replacement server | Gap |
| `wal_status = 'lost'` | Slot invalidated | Gap |
| `confirmed > W` | Slot moved past what the sink holds | Gap |
| `confirmed = W` | In step | Stream |
| `confirmed < W` | Crash between persist and acknowledge | Stream; the position-guarded apply absorbs the replay |

A full log limit is not the only route to `lost`: newer versions can also invalidate a slot because of horizon or wal_level problems, or an idle timeout. An invalidated slot fails loudly. A recreated slot is the quiet one. [postgresql](https://www.postgresql.org/message-id/E1uXKdQ-004WeG-35%40gemulon.postgresql.org)

For the invariant to hold, store W before **every** acknowledgement, including one that advances past transactions with nothing for your tables. Otherwise you get false alarms.

**Check first, stream second.** Once the Monday consumer applied the change at 950 and saved $W = 950$, the check read `confirmed = W` and passed. The evidence had been erased.

#### Concept 2: Re-snapshot

The missing changes are gone, but the source still holds the **current state**. Copy that state again, using the same handoff as a first load:

1. Stop the consumer. Drop the old or recreated slot.
2. Create a new slot and ask it to export a snapshot. You get a handoff position **H** and a snapshot of the tables that matches H.
3. Read the tables through that snapshot.
4. Publish to the sink, then stream from H.

```sql
-- Connection 1, a replication connection: keep it open and idle
CREATE_REPLICATION_SLOT shop_cdc LOGICAL pgoutput (SNAPSHOT 'export');
-- returns consistent_point (this is H) and snapshot_name

-- Connection 2, an ordinary one
BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;  -- one frozen view
SET TRANSACTION SNAPSHOT 'name-returned-above';
SELECT count(*) FROM customers;
SELECT id, name, tier FROM customers;
COMMIT;
```

A new slot is created, not reused, because the snapshot is offered only at the moment of creation.

What differs from a first load is that **the sink is not empty**.

#### Concept 3: Removing rows deleted during the gap

The snapshot lists rows that exist. It has no entry saying "Ben was deleted". Ben's **absence** is the only evidence.

So compare key sets and **tombstone** every live sink key that the complete snapshot lacks. This step is often called a **sweep**.

**Invariant after publishing at H:** the live keys and values in the sink equal those in the source as of H.

```mermaid
flowchart TD
    A["Consumer starts or reconnects"] --> Z{"Sink has a watermark W?"}
    Z -- "no" --> F["First load"]
    Z -- "yes" --> C{"Slot exists and is not lost?"}
    C -- "no" --> G["GAP: do not stream"]
    C -- "yes" --> D{"Slot confirmed position greater than W?"}
    D -- "yes" --> G
    D -- "no" --> S["Stream, apply, save W, then acknowledge"]
    G --> R["Note last good W, drop old slot"]
    R --> N["Create new slot: position H plus snapshot"]
    N --> L["Load the whole snapshot into staging"]
    L --> P["One transaction: upsert, sweep, record gap, set W to H"]
    P --> S
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: repair the Monday damage

The sink is a real SQLite database. The source snapshot is a Python list, so you need no database server. Save the three blocks in order as `resync.py` and run `python resync.py`.

**Step A: detect.**

```python
import sqlite3

def find_gap(slot, watermark):
    """Return why the log is not continuous, or None if no gap shows."""
    if slot is None:
        return "slot is missing"
    if slot["wal_status"] == "lost":
        return "slot is invalidated"
    if slot["confirmed"] > watermark:
        return "slot is ahead of the sink"
    return None
```

*Why this order:* a missing slot has no fields to read, and an invalidated one is unusable whatever its position says. (With real LSNs such as `0/152C5B8`, compare them as the `pg_lsn` type, never as strings.)

**Step B: publish.**

```python
def publish(db, rows, source_count, h, gap_from):
    """Make the sink equal to the source snapshot taken at position h."""
    with db:  # one transaction: all of it commits, or none of it
        db.execute("DELETE FROM stg_customers")
        db.executemany("INSERT INTO stg_customers VALUES (?, ?, ?)", rows)

        staged = db.execute("SELECT COUNT(*) FROM stg_customers").fetchone()[0]
        if staged != source_count:
            raise RuntimeError("incomplete snapshot: refusing to publish")

        # 1. Add and correct every key the snapshot contains
        db.execute("""
            INSERT INTO dim_customers (id, name, tier, src_pos, is_deleted)
            SELECT id, name, tier, :h, 0 FROM stg_customers WHERE true
            ON CONFLICT (id) DO UPDATE SET
                name = excluded.name, tier = excluded.tier,
                src_pos = excluded.src_pos, is_deleted = 0
            WHERE dim_customers.src_pos < excluded.src_pos
        """, {"h": h})

        # 2. Tombstone live keys the snapshot does NOT contain
        db.execute("""
            UPDATE dim_customers SET is_deleted = 1, src_pos = :h
            WHERE is_deleted = 0
              AND src_pos < :h
              AND id NOT IN (SELECT id FROM stg_customers)
        """, {"h": h})

        # 3. Record what was lost, and move the watermark
        db.execute("INSERT INTO cdc_gaps VALUES (?, ?) ON CONFLICT DO NOTHING",
                   (gap_from, h))
        db.execute("UPDATE cdc_state SET watermark = MAX(watermark, ?)", (h,))
```

| Line of defence | Why it is there |
| --- | --- |
| Completeness gate | A half-read snapshot makes live rows look deleted |
| One transaction | Readers never see the upsert without the sweep (atomic publish) |
| `src_pos < h` | An older snapshot never overwrites or removes a newer change |
| Tombstone, not `DELETE` | Keeps a position that blocks old replayed events, and tells consumers to remove the row |
| Gap record | Current state can be repaired; history cannot |
| `MAX(watermark, ?)` | The watermark never moves backwards |

**Step C: run it, including a failure and a retry.**

```python
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE dim_customers (id INTEGER PRIMARY KEY, name TEXT, tier TEXT,
    src_pos INTEGER NOT NULL, is_deleted INTEGER NOT NULL);
CREATE TABLE stg_customers (id INTEGER PRIMARY KEY, name TEXT, tier TEXT);
CREATE TABLE cdc_state (watermark INTEGER NOT NULL);
CREATE TABLE cdc_gaps (gap_from INTEGER, gap_to INTEGER PRIMARY KEY);
-- the damaged sink as found on Monday
INSERT INTO dim_customers VALUES
    (1,'Ana','silver',500,0), (2,'Ben','gold',500,0), (3,'Cy','silver',950,0);
INSERT INTO cdc_state VALUES (950);
""")

def live():
    return db.execute("SELECT id, name, tier FROM dim_customers "
                      "WHERE is_deleted = 0 ORDER BY id").fetchall()

print("check on Monday:", find_gap({"wal_status": "reserved", "confirmed": 950}, 950))
print("check at restart:", find_gap({"wal_status": "reserved", "confirmed": 900}, 500))

snapshot = [(1, "Ana", "gold"), (3, "Cy", "silver"), (4, "Dee", "silver")]

try:
    publish(db, snapshot[:2], 3, 1000, 500)   # snapshot cut short
except RuntimeError as err:
    print(err)
print("after refused run:", live())

publish(db, snapshot, 3, 1000, 500)
print("after publish:", live())

with db:  # the stream resumes and delivers a new insert at 1040
    db.execute("INSERT INTO dim_customers VALUES (5,'Eli','bronze',1040,0)")

publish(db, snapshot, 3, 1000, 500)           # the finished job is retried
print("after retry:", live())
```

Output:

```text
check on Monday: None
check at restart: slot is ahead of the sink
incomplete snapshot: refusing to publish
after refused run: [(1, 'Ana', 'silver'), (2, 'Ben', 'gold'), (3, 'Cy', 'silver')]
after publish: [(1, 'Ana', 'gold'), (3, 'Cy', 'silver'), (4, 'Dee', 'silver')]
after retry: [(1, 'Ana', 'gold'), (3, 'Cy', 'silver'), (4, 'Dee', 'silver'), (5, 'Eli', 'bronze')]
```

Eli survives the retry although he is not in the old snapshot, because $1040 > H = 1000$.

The `500` passed as `gap_from` is the last good watermark, taken from the consumer's records from before the crash. The stored value, 950, is already contaminated.

#### Why a crashed resync is safe to rerun

| Crash point | On restart | Result |
| --- | --- | --- |
| While reading the snapshot | W is old, slot is at H, so `confirmed > W` | Gap detected; drop the slot and start over |
| Inside the publish transaction | Transaction rolls back | Same as above |
| After commit, before first acknowledgement | $W = H = confirmed$ | Stream from H |

Only the final commit declares the repair finished. This assumes the check runs before every start.

> [!question] Faded step: a sweep with limited scope  
> A products sink holds many shops. You re-snapshotted **only shop 7** at $H = 1000$. Staging contains product 10.
>
| product_id | shop_id | src_pos |
| --- | --- | --- |
| 10 | 7 | 500 |
| 11 | 7 | 500 |
| 12 | 8 | 500 |
| 13 | 7 | 1040 |
>
> Complete the condition, then name the rows it tombstones. All rows start live.
>
> 
>
```sql
UPDATE dim_products SET is_deleted = 1, src_pos = :h
WHERE is_deleted = 0
  AND ________            -- scope
  AND ________            -- position guard
  AND product_id NOT IN (SELECT product_id FROM stg_products);
```

> [!check]- Answer & Why
>
> 
>
```sql
  AND shop_id = :shop
  AND src_pos < :h
```
>
> Only **product 11** is tombstoned.
>
> - Product 12 belongs to shop 8. The snapshot never looked there, so its absence proves nothing.
> - Product 13 changed after H, so the snapshot is too old to judge it.
> - Product 10 is present in staging.
>
> **Rule:** the sweep's scope must be exactly the snapshot's scope.

#### Misconception repair

**"A recreated slot resumes where the old one stopped."** It begins at its own creation point. Asking for an older position does not bring back the changes, and PostgreSQL can move you forward without telling the client. Be especially wary of startup scripts that create a slot "if it does not exist".

**"Upserting a fresh snapshot fully repairs the sink."** An upsert visits only keys that are in the snapshot. Ben's key is never visited.

| Repair | Ana | Ben | Dee | Correct? |
| --- | --- | --- | --- | --- |
| Restart only | silver (stale) | present | missing | No |
| Upsert the snapshot | gold | **present (ghost)** | present | No |
| Upsert and sweep | gold | tombstoned | present | Yes, as of H |

Three other shortcuts also fail:

- **"Poll `updated_at` for the weekend's changes."** A hard-deleted row has no `updated_at` left to select. This is the *Deleted at the Source, Alive in the Warehouse* incident again.
- **"The row counts match."** They matched 3 to 3 on Monday. The completeness gate uses a count only to prove that the whole snapshot arrived. To test correctness, compare keys **and values**.
- **"CDC gives exactly-once, so reruns are harmless."** The harmlessness came from the sink: keyed upserts, position guards and one transaction.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "The full snapshot rewrites every row, so the sink must now equal the source." What is wrong, and what evidence reveals a delete?

> [!check]- Answer & Why  
> The snapshot rewrites every row **in the source**, not every row in the sink. A key deleted during the gap is in the sink only, so the upsert never touches it.
>
> The evidence is absence: a live sink key, within the snapshot's scope and older than H, that a **complete** snapshot does not contain.

> [!question] 2. New system: support-article search  
> An `articles` table feeds an embedding index used to retrieve help text. The sink has $W = 7200$. The slot reports `reserved` with `confirmed = 9100`. You start a resync, but reading fails after 6,000 of 10,000 articles. A colleague suggests publishing and sweeping what arrived, since the slot looks healthy. What happens, and what do you do?

> [!check]- Answer & Why  
> `reserved` only says the log is being kept from the slot's current point. Since $9100 > 7200$, there is a gap.
>
> Sweeping a partial snapshot would tombstone every indexed article that was not read, about 4,000 of them including live ones, and search would stop returning them.
>
> Discard staging, drop the slot, create a new one, and read a new complete snapshot. Publish only after the completeness gate passes. Then apply each tombstone to the index by removing that article's vectors, and embed new or changed text. Also record the gap.

> [!question] 3. Production judgement  
> After a repair, an analyst asks for the exact time Ben's account was deleted, for a churn model. A second consumer reports `confirmed = 6800` while its sink has $W = 7200$. What do you tell the analyst, and does the second consumer need a re-snapshot?

> [!check]- Answer & Why  
> **Analyst:** the time is unknown. You know only that the delete happened after the last good watermark and by H. Writing H or the repair time as the deletion time would invent training data. Use the gap record to flag or exclude that interval, and rebuild derived tables with a full refresh.
>
> **Second consumer:** no, provided the slot is usable. `confirmed < W` means the source is behind on acknowledgements. It can send some changes again, and the position guard rejects what the sink already has.

### Retention Anchors

**Core primitives**

- **Gap check:** slot exists, is not `lost`, and `confirmed ≤ W`.
- **Re-snapshot:** new slot, handoff position H, complete snapshot, stream from H.
- **Sweep:** tombstone live, in-scope, older keys that the snapshot lacks.

**Causal edges**

- Lost or recreated slot → changes never delivered → replay cannot repair it.
- Delete during the gap → no event and no snapshot row → only key comparison finds it.
- Streaming before checking → W jumps the gap → the failure becomes invisible to the check.
- W set to H only inside the publish transaction → a crashed resync is detected and rerun.

**Boundary conditions**

- **History is not restored.** Intermediate states and deletion times are gone.
- **Positions compare only within one database history.** After a restore or unexplained failover, treat it as a gap and build a fresh sink table, then publish it atomically. Old positions could make the guards reject correct data.
- **A full refresh with atomic swap also removes ghosts.** It suits a plain mirror, but consumers that rely on tombstones must still be told what disappeared.
- **Schema may have drifted during the gap.** Check writer and reader compatibility before publishing. A schema registry (a service that stores schema versions and can reject incompatible ones) can run this check. Stop on failure.
- **The resync itself retains log.** A long snapshot can get the new slot invalidated too, so make sure there is disk room and check the slot afterward.
- **A surprisingly large sweep is a warning.** Require human approval above a threshold you choose.
- **Slot loss can be made rarer** (PostgreSQL 17 and later can copy logical slots to a standby when configured), but keep the check.
