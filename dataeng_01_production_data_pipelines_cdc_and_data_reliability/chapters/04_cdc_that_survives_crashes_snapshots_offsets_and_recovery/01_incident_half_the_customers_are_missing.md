## Incident: Half the Customers Are Missing

A team switches on change data capture for a `customers` table that already holds 10,000 rows. The publication and replication slot are in place, the consumer applies changes idempotently, and nothing logs an error.

Three weeks later, the dashboard reports **4,900 customers**.

Every row that did arrive is correct. The missing customers have one thing in common: **nobody has inserted or updated them since the slot was created**. The pipeline faithfully delivered every *change*, but nobody ever copied the *starting state*.

### Advance Organizer

**Where you are:** Chapter 4 of 9, unit 34 of 72. You can already read changes from PostgreSQL's log. Now you must start a pipeline against a database that already has data and is still being written to.

**Two refreshers:**

- **Full copy by hand (ch01.it02):** you read every source row in keyset batches and published the result atomically, so readers never saw a half-loaded table.
- **Transactional, idempotent apply (ch03.it07):** you committed changes together with the saved log position, and a position guard made replayed changes harmless.

**The problem this unit solves:** how to join a *copy of what exists* to a *stream of what changes* without losing anything at the seam.

> [!question] Entry Prediction  
> The team proposes a fix: "Copy the whole table first, which takes 40 minutes. Then create a new slot and start streaming." The application keeps writing throughout, and the apply step upserts by `customer_id`.
>
> After a week of streaming, which of these rows are correct?
>
> 1. Updated during the copy, after the copy had read it, and never touched again.
> 2. Inserted during the copy behind the copy's read point, then updated the next day.
> 3. Deleted during the copy, after the copy had read it.

> [!check]- Answer & Why
>
> 1. **Wrong (stale).** The copy holds the old value. The update committed before the slot existed, so the stream does not carry it.
> 2. **Correct, by luck.** The next day's update is in the stream, and it carries the new row values, so the upsert creates the row.
> 3. **Wrong (a ghost row).** The delete predates the slot, and a deleted row never changes again.
>
> Some errors heal by accident and others never do. That makes this failure hard to spot.

### Concrete-to-Abstract Model

#### Picture it first

Imagine you need to know where everyone in a room is, now and from now on. You take one group photo, and you have a security camera. If the **camera is already recording** when the **group photo is taken**, then every **later movement is recorded**. If the **camera is switched on late**, there is an **unrecorded stretch**, and someone may have left during it.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
> [!info]- Visual Pending (`ch04.it01.v1` — failed)
> *Start recording before the photo: seeing a moment twice is manageable, never seeing it is not.*
> Run `loom weave visuals dataeng_01_production_data_pipelines_cdc_and_data_reliability` to retry rendering. ('MetaDriver' object has no attribute 'wait_done')
<!-- tapestry-visual:end id=ch04.it01.v1 -->

| In the picture | In the pipeline |
| --- | --- |
| Group photo | **Initial snapshot** |
| Camera starts recording | Replication slot is created |
| Footage after the photo | Change stream |
| Unrecorded stretch | Gap |

**Where the analogy breaks:**

- Footage does not update a photo by itself. Your apply code must do that, and it must tolerate seeing a change twice.
- Stored footage costs disk. A slot holds back log until your consumer confirms it.
- A real copy takes minutes to read, yet it can still represent a single instant, as shown below.

#### Three new ideas

An **initial snapshot** is a one-time copy of all the existing rows, taken so the stream has something to build on.

The stream has a starting point in the log, called $r$: it delivers transactions committed after $r$. The copy reflects the database as of some point $s$: it contains the effects of transactions committed up to $s$. We write $(a, b]$ for "after $a$, up to and including $b$".

| Relationship | Name | What happens to commits in between |
| --- | --- | --- |
| $r > s$ | **Gap** | Those in $(s, r]$ are in neither the copy nor the stream |
| $r < s$ | **Overlap** | Those in $(r, s]$ are in both |
| $r = s$ | **Exact seam** | Each commit is in exactly one |

When $r = s$ by construction, that shared point is the **consistent handoff position**.

#### One table, four start-up orders

Positions are small integers here. Real PostgreSQL log positions look like `0/16B3748`.

At position 100 the table holds Ana (silver), Ben (bronze) and Cara (gold). Then three transactions commit:

- **T1 at 110:** Ben becomes silver.
- **T2 at 120:** Dan is inserted (bronze).
- **T3 at 130:** Cara is deleted.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img" aria-label="Timeline of four start-up orders showing gap, overlap and exact handoff" font-family="sans-serif" font-size="13">  
<title>Coverage of commits under four start-up orders (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="290" fill="`#ffffff`" />  
<g stroke="`#888888`" stroke-dasharray="4 4">  
<line x1="330" y1="35" x2="330" y2="250" />  
<line x1="450" y1="35" x2="450" y2="250" />  
<line x1="570" y1="35" x2="570" y2="250" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="330" y="25">T1 (110)</text>  
<text x="450" y="25">T2 (120)</text>  
<text x="570" y="25">T3 (130)</text>  
</g>  
<rect x="150" y="55" width="120" height="30" fill="`#f4b6b6`" />  
<rect x="210" y="105" width="420" height="30" fill="`#f4b6b6`" />  
<rect x="270" y="155" width="240" height="30" fill="`#ffe0a3`" />  
<g stroke="`#1f5fbf`" stroke-width="4">  
<line x1="270" y1="70" x2="705" y2="70" />  
<line x1="630" y1="120" x2="705" y2="120" />  
<line x1="270" y1="170" x2="705" y2="170" />  
<line x1="270" y1="220" x2="705" y2="220" />  
</g>  
<g fill="`#1f5fbf`">  
<rect x="267" y="60" width="6" height="20" />  
<rect x="627" y="110" width="6" height="20" />  
<rect x="267" y="160" width="6" height="20" />  
<rect x="267" y="210" width="6" height="20" />  
</g>  
<g fill="`#222222`">  
<circle cx="210" cy="120" r="8" />  
<circle cx="510" cy="170" r="8" />  
<circle cx="270" cy="220" r="8" />  
<text x="10" y="75">A: stream only</text>  
<text x="10" y="125">B: copy, then slot</text>  
<text x="10" y="175">C: slot, then copy</text>  
<text x="10" y="225">D: exported view</text>  
<text x="158" y="53">never copied</text>  
<text x="370" y="104">GAP</text>  
<text x="370" y="154">OVERLAP</text>  
<text x="280" y="248">exact handoff at 105</text>  
<text x="150" y="278">Dot = copy. Blue bar = slot start. Blue line = stream. Log position increases rightward.</text>  
</g>  
</svg>

| Customer | Source now | A: slot at 105, no copy | B: copy at 100, slot at 135 | C: slot at 105, copy at 125 | D: slot and copy at 105 |
| --- | --- | --- | --- | --- | --- |
| Ana | silver | **missing** | silver | silver | silver |
| Ben | silver | silver | **bronze (stale)** | silver | silver |
| Cara | gone | gone | **gold (ghost)** | gone | gone |
| Dan | bronze | bronze | **missing** | bronze | bronze |
| Row count | 3 | 2 | 3 | 3 | 3 |

Look at column B. **The row count is 3 on both sides**, yet one row is stale, one is missing and one should not exist. A count check passes on badly wrong data. Comparing key sets would catch Dan and Cara but still miss Ben.

#### The invariant

$$
r \le s
$$

**The stream must start no later than the point the copy reflects.** Then every commit is in the copy, in the stream, or both.

- **A gap is permanent.** The stream will never send those commits, and a new slot cannot be created in the past. Waiting and replaying do not help.
- **An overlap is absorbable.** The information arrives twice, and an idempotent apply step can make the second arrival harmless.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: get an exact seam

When you create a logical slot over a **replication connection** (the special connection type used for streaming), PostgreSQL can also **export a snapshot**. This is a named, frozen view of the database that another connection can borrow. PostgreSQL's documentation states that a copy read through that view can then be brought up to date from the slot with no changes lost. [postgresql](https://www.postgresql.org/docs/16/logicaldecoding-explanation.html)

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant S as Source
    participant D as Destination
    P->>S: 1. Create slot
    S-->>P: handoff position and snapshot name
    P->>S: 2. Borrow that snapshot
    S-->>P: 3. All rows as of the handoff
    Note over S: Application keeps writing, slot retains the log
    P->>D: 4. Commit rows and handoff position together
    P->>S: 5. Stream from the handoff position
```

Before running this, create the publication: `CREATE PUBLICATION customer_pub FOR TABLE customers;`. It must exist before the slot does. The code assumes positive integer customer IDs, and `SOURCE_DSN` and `DEST_DSN` are your connection strings.

```python
import psycopg2
from psycopg2.extras import LogicalReplicationConnection

SLOT = "customer_slot"

# 1. Slot FIRST: from here on, the source keeps the log we need.
repl = psycopg2.connect(SOURCE_DSN, connection_factory=LogicalReplicationConnection)
rcur = repl.cursor()
rcur.create_replication_slot(SLOT, output_plugin="pgoutput")
_, handoff, snapshot_name, _ = rcur.fetchone()

# 2. Borrow the frozen view. Run nothing else on `repl` before this.
src = psycopg2.connect(SOURCE_DSN)
src.set_session(isolation_level="REPEATABLE READ", readonly=True)
scur = src.cursor()
scur.execute("SET TRANSACTION SNAPSHOT %s", (snapshot_name,))

dst = psycopg2.connect(DEST_DSN)
with dst, dst.cursor() as dcur:       # one destination transaction
    dcur.execute("DELETE FROM customers")
    last_id = 0
    while True:                       # 3. keyset batches, same view
        scur.execute(
            "SELECT customer_id, name, tier FROM customers "
            "WHERE customer_id > %s ORDER BY customer_id LIMIT 1000",
            (last_id,))
        batch = scur.fetchall()
        if not batch:
            break
        dcur.executemany(
            "INSERT INTO customers (customer_id, name, tier, source_pos) "
            "VALUES (%s, %s, %s, %s)",
            [(*row, handoff) for row in batch])
        last_id = batch[-1][0]
    # 4. Position is saved in the SAME transaction as the rows.
    dcur.execute(
        "INSERT INTO pipeline_position (slot_name, position) VALUES (%s, %s) "
        "ON CONFLICT (slot_name) DO UPDATE SET position = EXCLUDED.position",
        (SLOT, handoff))
src.commit()

# 5. Stream from the handoff position.
rcur.start_replication(
    slot_name=SLOT, decode=False, start_lsn=handoff,
    options={"proto_version": "1", "publication_names": "customer_pub"})
consume(rcur)   # your Chapter 3 loop: apply, commit, then acknowledge
```

#### Why each step is there

| Step | Reason |
| --- | --- |
| Slot before copy | Changes made during the copy are retained |
| `REPEATABLE READ` | Every batch sees the same instant, however long the copy takes |
| Borrowed snapshot | That instant is exactly the handoff, so $s = r$ |
| `source_pos = handoff` | Every streamed change is newer than the copied rows. Use a column type such as `pg_lsn` that compares positions correctly |
| Rows and position in one commit | A crash cannot save one without the other |

Two cautions. The SQL function `pg_create_logical_replication_slot` creates a slot but **exports no snapshot**. Also, the long read transaction does not block writers, but it delays cleanup of old row versions, while the slot keeps resources from being removed even with no consumer connected. Watch disk usage during a large copy. [postgresql](https://www.postgresql.org/docs/16/logicaldecoding-explanation.html)

#### What if it crashes?

| Crash point | What survives | Safe action |
| --- | --- | --- |
| After slot creation, before the destination commit | Old destination data. The slot remains, but the borrowed view is lost | Drop the slot with `pg_drop_replication_slot`, then begin again at step 1 |
| After the commit, before streaming | Rows and handoff position | Skip the copy and stream from the saved position |
| During streaming | Last committed changes and position | Resume as in Chapter 3 |

#### Faded step: replay an overlap

This time the slot starts at $r = 200$, and you take an **ordinary** copy afterwards. It reflects $s = 240$. Customer 7 changed like this:

| Position | Tier becomes |
| --- | --- |
| before 200 | bronze |
| 210 | silver |
| 230 | gold |
| 250 | platinum |

The copy reads **gold**, and you stamp it with `source_pos = 200`. The apply rule is to update only if the incoming position is greater than the stored one.

> [!question] Complete the trace
>
> 1. What is the stored tier after applying 210, then 230, then 250?
> 2. A teammate says: "Stamp copied rows with 260, the position when the copy finished, so old changes are skipped." What happens?

> [!check]- Answer & Why
>
> 1. **silver, then gold, then platinum.** The value briefly moves backwards from gold to silver. It converges because you replay *every* change after 200, in commit order, and each one *assigns* a value.
> 2. **All three changes are skipped, and the row stays gold forever.** The change at 250 happened after the copy read the row. A stamp that claims too much turns the guard into a gap. Stamp with a position you know the copy has reached, here $r$.
>
> Because of that temporary step backwards, do not let consumers read the table until replay has passed everything the copy could have seen.

In this hand-built version, you rely on every commit before $r$ being visible to your later copy. A commit can reach the log slightly before other sessions can see it, so prefer the exported snapshot, which carries PostgreSQL's documented guarantee.

#### Misconception repair

> **"Start the stream and the existing rows will arrive eventually."**

The stream carries changes, not table contents. A row that nobody modifies after $r$ produces nothing to send. Ana can stay absent for years. This was the opening incident.

> **"Copy first, then start capture. Nothing is lost."**

Everything committed between $s$ and $r$ is lost, including commits during the setup pause after the copy. A shorter window loses fewer changes, but it is still a gap.

> **"Overlap is always harmless."**

It is harmless only if applying a change again leaves the correct result. Keyed upserts and deletes can do that. Appending rows or adding to totals cannot, and revenue gets inflated.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why you can recover from an overlap but not from a gap. Use $r$ and $s$.

> [!check]- Answer & Why  
> With $r < s$, commits in $(r, s]$ are present twice: in the copy and in the stream. A keyed, ordered, assignment-based apply reaches the same final state despite the repetition. With $r > s$, commits in $(s, r]$ are present nowhere, so no apply logic can reconstruct them from the pipeline's inputs.

> [!question] 2. Review an unfamiliar design  
> A pipeline feeds an ML model from an `orders` table where new orders keep arriving. It does the following:
>
> 1. Creates the publication, then a slot using the SQL function.
> 2. Copies `orders` in keyset batches over two hours, **each batch in its own transaction**.
> 3. Applies the stream afterwards. For each insert event it runs `revenue = revenue + amount` on a per-customer total. The copy had already computed those totals from the copied orders.
>
> Is there a gap? What breaks, and how would you fix it?

> [!check]- Answer & Why  
> **There is no gap from the ordering.** The slot exists before the first batch, so every batch reflects a point at or after $r$. No single handoff position exists, because different batches reflect different instants, but $r \le s$ holds for all of them.
>
> **The overlap breaks the totals.** An order inserted during those two hours can be picked up by a later batch *and* arrive as an insert event. The increment counts its amount twice.
>
> **Fix:**
>
> - Keep one destination row per `order_id`, loaded by both the copy and the stream using upsert. Apply deletes too.
> - Compute customer totals from that table.
> - Stamp copied rows at or below $r$.
> - Finish all batches, then replay from $r$.
> - Before the model reads the data, record the source's log position after the last batch (`pg_current_wal_insert_lsn()`) and replay at least that far.
> - Monitor retained log throughout, since the slot holds it for the whole copy.

### Retention Anchors

**Core primitives**

- **Initial snapshot:** the one-time copy of existing rows.
- **Consistent handoff position:** the point where the copy's contents end and the stream's coverage begins.
- **Gap versus overlap:** changes seen zero times versus twice.

**Causal edges**

- Slot created first → log retained → changes during the copy survive.
- Exported snapshot → copy matches the slot's start → exact seam.
- Keyed, ordered, assigning apply → overlap converges.
- Capture started after the copy's view → gap → stale rows, missing rows and ghost rows with no error.

**Boundary conditions**

- $r \le s$ is required. $r = s$ is cleanest.
- A borrowed view cannot be recovered after the load crashes, so begin the initial load again.
- Matching row counts do not show that the values or keys match.
- Safe slot ordering does not make a non-idempotent destination safe.
