## Late Data: Drop, Divert, or Correct

### Advance Organizer

**Where you are:** You can group events into windows by event time and use a watermark to decide when to publish a window's result. This unit covers what happens when an event shows up *after* that decision.

**Three refreshers:**

- A **watermark** is the job's working estimate of how far event time has progressed. Here it is the newest event time seen minus the out-of-orderness bound $B$.
- An **upsert** inserts a row, or updates the existing row that has the same business key.
- An operation is **idempotent** if repeating it leaves the same result as doing it once.

**Two plain terms:** The **sink** is wherever the pipeline writes its results, such as a Postgres table or a Kafka topic. To **emit** a result is to write it to the sink.

**The problem:** A watermark is a guess, so some events will arrive after it has passed their window.

**The running case:** A store's payment terminals send events. A terminal with a weak signal holds its payments and uploads them later. The job adds up payments in 1-minute tumbling windows with $B = 30$ seconds. The window `[10:00:00, 10:01:00)` is emitted once the watermark reaches 10:01:00.

| Arrival | Event | Event time | Amount | Watermark after arrival | Window 10:00 |
| --- | --- | --- | --- | --- | --- |
| 1 | e1 | 10:00:10 | 50 | 09:59:40 | collecting |
| 2 | e2 | 10:00:40 | 20 | 10:00:10 | collecting |
| 3 | e3 | 10:01:35 | 90 | 10:01:05 | **emits total 70** |

> [!question] Entry Prediction  
> Next, payment e4 arrives: event time 10:00:55, amount 30. A job responds by inserting a *second* row for window 10:00 with total 100. A report then sums all rows for that minute.
>
> 1. What number does the report show?
> 2. What does it show if that insert is accidentally run twice?

> [!check]- Answer & Why
>
> 1. **170**, because it adds 70 + 100. The 100 already *includes* the 70. The true total so far is 100.
> 2. **270**, from 70 + 100 + 100. A blind append is not idempotent.
>
> A revised total is a *replacement* for the old one, so the write must say so.

### Concrete-to-Abstract Model

#### Three things you can do with e4

e4 is **late**: when it arrives, the watermark has already passed the end of its window. Being out of order alone does not make an event late. e2 arriving after some newer event would be harmless if its window had not yet been emitted.

1. **Drop** it. The total stays 70 forever.
2. **Divert** it. The total stays 70, and e4 is saved somewhere else.
3. **Correct** the result. Replace 70 with 100.

Three concepts make these choices precise:

- **Allowed lateness** ($L$) is how much further the watermark may advance past the window end while the job still accepts events for that window.
- A **revised result** is a new value for an already emitted window, under the *same key*, replacing the old value.
- A **late-event side output** is a second destination for events that arrive after allowed lateness has run out.

#### The full trace, with $L = 240$ seconds

The window accepts events while the watermark is below 10:01:00 + 240 s = **10:05:00**.

| Arrival | Event (time, amount) | Watermark | Decision | Window 10:00 (total, count) |
| --- | --- | --- | --- | --- |
| 1 | e1 (10:00:10, 50) | 09:59:40 | add | not emitted |
| 2 | e2 (10:00:40, 20) | 10:00:10 | add | not emitted |
| 3 | e3 (10:01:35, 90) | 10:01:05 | next window; triggers 10:00 | **(70, 2)** first result |
| 4 | e4 (10:00:55, 30) | 10:01:05 | late, accept | **(100, 3)** revised |
| 5 | e4 again (retry) | 10:01:05 | duplicate ID, ignore | (100, 3) |
| 6 | e5 (10:03:30, 15) | 10:03:00 | a later window | (100, 3) |
| 7 | e6 (10:00:20, 25) | 10:03:00 | late, accept | **(125, 4)** revised |
| 8 | e7 (10:05:40, 60) | 10:05:10 | a later window | (125, 4) now final |
| 9 | e8 (10:00:30, 40) | 10:05:10 | too late, **side output** | (125, 4) |

The true total is 165: 125 in the window's row plus 40 in the side output.

Note that $L$ is measured by **watermark progress**, not by a clock on the wall. If no newer events arrive, the watermark does not move.

#### The structure

```mermaid
flowchart TD
    A["Event arrives with event time t"] --> B{"Watermark >= window end + L ?"}
    B -- "Yes: too late" --> S["Side output: one row per event_id"]
    B -- "No" --> C["Add to window once, checked by event_id"]
    C --> D{"Watermark >= window end ?"}
    D -- "No" --> W["Wait for the trigger"]
    D -- "Yes" --> E["Upsert full total by store_id and window_start"]
```

**Invariant:** each window has **at most one current row**, and that row is computed from **each accepted event exactly once**. An event that is too late is recorded in the side output instead of vanishing.

#### Choosing $B$ and $L$ from measured delays

For each past event, measure its **disorder** $d$: the newest event time seen when it arrived, minus its own event time. For e4, that is 10:01:35 − 10:00:55 = 40 seconds.

Two guarantees follow:

- If $d \le B$, the event is in the **first** result.
- If $d \le B + L$, the event is in the window's **final** result.

Why the second holds: an event is diverted only if $\text{newest} - B \ge \text{end} + L$. Substitute $\text{newest} = t + d$ and rearrange to get $d \ge B + L + (\text{end} - t)$. Since $\text{end} - t > 0$, a diverted event must have $d > B + L$.

Here are 20 measured values of $d$ in seconds, sorted:

`0, 1, 1, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 28, 35, 70, 140, 260, 1900`

Using percentile by rank, the rank is $\lceil p \times 20 / 100 \rceil$.

- The 75th percentile is rank 15, which is **28 s**. So $B = 30$ guarantees at least 75% of this sample is in the first result.
- The 95th percentile is rank 19, which is **260 s**. To count at least 95% eventually, you need $B + L \ge 260$, so $L \ge 230$. We chose 240.

| Design | First result appears about | Share of sample guaranteed counted |
| --- | --- | --- |
| $B = 270$, $L = 0$ | 270 s after window end | 95%, all in the first result |
| $B = 30$, $L = 240$ | 30 s after window end | 75% at first, 95% after revisions |

The timings assume events keep flowing. Correction buys an early answer *and* later accuracy, at the price of values that change. Past delays are only a sample, so a future outage can be worse.

| Policy beyond the first result | Choose it when | What you pay |
| --- | --- | --- |
| **Drop** (and count what you drop) | A rough live gauge is enough | A permanent undercount |
| **Divert** | Published values must not change, but events must not be lost | Someone or something must process the side output |
| **Correct** | Readers need accuracy and can accept changes | The job holds windows longer, and the sink must update |

Real pipelines often combine them: **correct up to $L$, then divert**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: write the revision as an upsert

For e4, the job writes this in Postgres:

```sql
INSERT INTO window_totals (store_id, window_start, total, event_count)
VALUES ('A', '2026-12-24 10:00:00+00', 100, 3)
ON CONFLICT (store_id, window_start) DO UPDATE
SET total       = EXCLUDED.total,
    event_count = EXCLUDED.event_count
WHERE EXCLUDED.event_count > window_totals.event_count;
```

`EXCLUDED` means the row you just tried to insert.

| Step | Choice | Why |
| --- | --- | --- |
| 1 | Key is `(store_id, window_start)` | That is the grain: one row per store per window. It needs a primary or unique constraint. |
| 2 | Send the whole total, 100, not the change, 30 | Writing "100" twice still gives 100. Adding "30" twice does not. |
| 3 | Overwrite the old values | The new total replaces the old one. |
| 4 | Accept only a larger `event_count` | An old write that is retried or replayed cannot push the row backward. |

Trace the guard:

| Stored row | Incoming write | Result |
| --- | --- | --- |
| none | (70, 2) | inserted: (70, 2) |
| (70, 2) | (100, 3) | updated: (100, 3) |
| (100, 3) | (100, 3), retried | unchanged |
| (100, 3) | (70, 2), replayed | unchanged; without the guard it would fall to 70 |

#### Run it yourself

This uses Python's built-in SQLite, whose upsert syntax here closely matches Postgres. Times are seconds after 10:00:00. The script processes the input, then replays all of it into the same tables.

```python
import sqlite3

B, L, SIZE = 30, 240, 60   # seconds; times count from 10:00:00
EVENTS = [("e1", 10, 50), ("e2", 40, 20), ("e3", 95, 90), ("e4", 55, 30),
          ("e4", 55, 30),  # the network retries e4
          ("e5", 210, 15), ("e6", 20, 25), ("e7", 340, 60), ("e8", 30, 40)]

db = sqlite3.connect(":memory:")
db.execute("""CREATE TABLE window_totals (store_id TEXT, window_start INT,
    total INT, event_count INT, PRIMARY KEY (store_id, window_start))""")
db.execute("CREATE TABLE late_events (event_id TEXT PRIMARY KEY, event_time INT, amount INT)")

UPSERT = """
INSERT INTO window_totals VALUES ('A', ?, ?, ?)
ON CONFLICT (store_id, window_start) DO UPDATE
SET total = excluded.total, event_count = excluded.event_count
WHERE excluded.event_count > window_totals.event_count
"""

def run():
    windows, emitted, newest = {}, set(), 0

    def emit(start):
        amounts = windows[start].values()
        db.execute(UPSERT, (start, sum(amounts), len(amounts)))
        db.commit()
        print(f"  emit window {start}: total={sum(amounts)} count={len(amounts)}")

    for event_id, t, amount in EVENTS:
        newest = max(newest, t)
        watermark = newest - B
        start = t - t % SIZE
        print(event_id, "watermark", watermark)
        if watermark >= start + SIZE + L:              # too late: divert
            db.execute("INSERT INTO late_events VALUES (?, ?, ?) "
                       "ON CONFLICT (event_id) DO NOTHING", (event_id, t, amount))
            db.commit()
            print("  side output")
        else:
            window = windows.setdefault(start, {})
            if event_id not in window:                 # ignore duplicates
                window[event_id] = amount
                if start in emitted:
                    emit(start)                        # revised result
        for s in windows:                              # first results
            if s not in emitted and watermark >= s + SIZE:
                emitted.add(s)
                emit(s)

def show():
    print(db.execute("SELECT * FROM window_totals WHERE window_start = 0").fetchall())
    print(db.execute("SELECT * FROM late_events").fetchall())

run(); show()
run(); show()   # replay the whole input into the same tables
```

Both `show()` calls print `[('A', 0, 125, 4)]` and `[('e8', 30, 40)]`. The replay prints its `emit` lines again, but the guard and the `DO NOTHING` clause leave the tables unchanged.

This toy holds partial totals in ordinary memory. For now, assume that after a crash the job replays input from before the window began.

#### Misconception repair 1: "Late events are errors, so drop them"

e4, e6, and e8 are real payments. They are late because of the **delivery path**, not because the data is wrong. Dropping them leaves 70 where the truth is 165. The loss is also uneven: the stores with the worst signal are undercounted the most.

Dropping can be a valid *choice*, but make it deliberately and count what you drop.

A side output needs follow-up. To reconcile, recompute the affected slice from the retained raw events, deduplicated by `event_id`, and replace it with a transactional delete-and-insert. Do not blindly add side-output amounts to old totals. A very late retry of an already counted event can land there too.

#### Misconception repair 2: "Appending the new total beside the old one is harmless"

| window_start | total |
| --- | --- |
| 10:00 | 70 |
| 10:00 | 100 |

`SUM(total)` gives 170. Both rows look valid, so nothing raises an error.

Keeping a revision history *can* work, but only if every reader is required to pick the newest version for each key. That rule must be designed and enforced, for example through a view that all readers use.

#### Faded practice

> [!question] Step 1: shorten the allowed lateness  
> Keep $B = 30$ but set $L = 60$. Using the trace, what happens to e4 and e6? What total does window 10:00 end with?

> [!check]- Answer & Why  
> The cutoff is now 10:01:00 + 60 s = **10:02:00**.
>
> - e4 arrives with watermark 10:01:05, which is below the cutoff, so it is accepted and the total becomes 100.
> - e6 arrives with watermark 10:03:00, which is past the cutoff, so it goes to the side output.
> - e8 also goes to the side output.
>
> The window ends at **(100, 3)**. A smaller $L$ finalizes sooner and diverts more.

> [!question] Step 2: complete e6's revision (with $L = 240$)  
> Fill in the blanks. Then say what happens if the write for count 3 is retried *after* this one.
>
> 
>
```sql
INSERT INTO window_totals (store_id, window_start, total, event_count)
VALUES ('A', '2026-12-24 10:00:00+00', ____, ____)
ON CONFLICT (__________) DO UPDATE
SET total = EXCLUDED.total, event_count = EXCLUDED.event_count
WHERE __________;
```

> [!check]- Answer & Why
>
> - Values: `125, 4`, the full recomputed total and count.
> - Conflict target: `store_id, window_start`.
> - Guard: `EXCLUDED.event_count > window_totals.event_count`.
>
> The retried write carries count 3. Since `3 > 4` is false, the row stays at (125, 4).

#### Where correction breaks

| Condition | Why it breaks | What to do |
| --- | --- | --- |
| A reader already acted irreversibly (money paid, report signed) | Updating a row cannot undo the action | Treat the published value as final and issue a separate, clearly labeled adjustment |
| The sink is a topic and consumers *add* every message | A revision gets double-counted | Publish under the same key and require consumers to upsert. Compaction does not remove old values immediately |
| Source events can be edited or deleted | A larger count no longer means a newer result | Use a different, reliable version number |
| The measure is a percentile or distinct count | The old result alone cannot absorb a new value | Recompute from the window's events |
| A partition goes quiet | The minimum watermark stops, so windows neither emit nor finalize | Monitor for stalled watermarks |
| Replay interleaves partitions differently | Different events may be classed as too late | Reconcile from the raw events while they are still retained |

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A teammate sends only e4's amount, 30, to a row holding 70:
>
> 
>
```sql
... ON CONFLICT (store_id, window_start)
DO UPDATE SET total = window_totals.total + EXCLUDED.total;
```
>
> The database commits, the acknowledgement is lost, and the job retries. What does the row show? Why did using an upsert not protect it?

> [!check]- Answer & Why  
> It shows **130**, but the correct value is 100. The first attempt made 70 + 30. The retry added 30 again, because the job could not tell whether the first attempt had committed.
>
> `ON CONFLICT` only chooses between inserting and updating. It does not make the update idempotent. Send the full total (100) with its count (3), and guard against older counts.

> [!question] 2. Transfer: vaccine refrigerators  
> Sensors report temperatures. You compute the **maximum** per refrigerator in 5-minute tumbling windows, with $B = 20$ s. Measured disorder in seconds: `2, 3, 5, 8, 12, 15, 40, 90, 200, 5400`.
>
> Three consumers use the result: a live dashboard, a text-message alert when a maximum exceeds 8 °C, and a signed weekly compliance report.
>
> a. Find the smallest $L$ that guarantees at least 90% of this sample is counted.  
> b. Write an idempotent upsert for `fridge_windows(fridge_id, window_start, max_temp, reading_count)`. Use `$1` to `$4` for the values.  
> c. A 9.5 °C reading arrives with $d = 5400$. Where does it go?  
> d. Give a late-data policy for each consumer.

> [!check]- Answer & Why  
> **a.** The rank is $\lceil 0.9 \times 10 \rceil = 9$, so the value is 200 s. From $20 + L \ge 200$, you get **$L = 180$ s**.
>
> **b.**
>
> 
>
```sql
INSERT INTO fridge_windows (fridge_id, window_start, max_temp, reading_count)
VALUES ($1, $2, $3, $4)
ON CONFLICT (fridge_id, window_start) DO UPDATE
SET max_temp = EXCLUDED.max_temp,
    reading_count = EXCLUDED.reading_count
WHERE EXCLUDED.reading_count > fridge_windows.reading_count;
```
>
> The job sends the maximum and count of all accepted, deduplicated readings.
>
> **c.** **The side output.** A reading can be at most 300 s before its window end, so anything with $d \ge 20 + 180 + 300 = 500$ s is certainly too late. At 5400 s, this one qualifies. It records a possible temperature breach, so it needs immediate review and must not be dropped.
>
> **d.**
>
> - **Dashboard:** correct up to $L$, and mark revised values.
> - **Alert:** a sent message cannot be withdrawn. If a revision first pushes the maximum above 8 °C, send an alert labeled as late data. Adding readings can never lower a maximum, so a late reading cannot make an earlier alert false. Record each alert under `(fridge_id, window_start)` and send it through a transactional outbox to avoid creating repeat requests. The receiving service must also tolerate retries.
> - **Signed report:** include only finalized windows. Readings from the side output go into a reviewed amendment, leaving the signed original intact.

### Retention Anchors

**Core primitives**

- **Allowed lateness:** how long, in watermark progress, a window still accepts events after its end.
- **Revised result:** a replacement value under the same key.
- **Side output:** where too-late events are kept.

**Causal edges**

- Larger $B$ → later first result → more events in it.
- Larger $L$ → longer revision period → fewer diverted events, with no added delay to the first result.
- $d \le B + L$ → guaranteed to be counted.
- Full total + business key + version guard → retries and older replays cannot corrupt the row.
- Appending totals that readers sum → double counting.

**Boundary conditions**

- Correction works only if the sink **and its readers** can accept changed values.
- The count guard assumes events are only added and each is counted once.
- A watermark that does not move finalizes nothing.
- "Final" means final for this streaming job. Reconciliation may still be needed.

**Next:** where a job keeps its partial window results, and how they survive a crash.
