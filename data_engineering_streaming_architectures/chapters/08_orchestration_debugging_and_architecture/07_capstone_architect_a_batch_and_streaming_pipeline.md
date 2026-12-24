## Capstone: Architect a Batch and Streaming Pipeline

### Advance Organizer

**Where you are.** This is the last unit. You already know the parts, and here you assemble them from a blank page and then try to break your own design.

**What you bring:**

- **Fault Drill:** you find a broken stage by comparing counts stage by stage, reproducing the fault in a small case, and repairing by replay.
- **Backfills:** rerunning past intervals is safe when writes replace data and reference values are historically correct.
- **Schema and Partition Evolution:** Iceberg tracks columns by ID and can change the partition rule without rewriting old files.
- **Stream Joins:** each event is enriched with the reference value that was valid at its event time.
- **Facts and Dimensions:** a fact table records measurements at a stated grain (what one row means), and dimension tables describe them.

**What you revisit:** bounded and unbounded reads, replacing a slice or upserting by key, committing results and progress together, and streaming into a lakehouse without duplicates.

**Problem solved.** "Build us a sales pipeline" is not yet a design. You need a way to turn that sentence into choices you can defend when a process crashes.

> [!question] Entry Prediction  
> Shop tills upload sales to Postgres. Changes flow to Kafka, and a Spark job appends them to an Iceberg table. The team says: "All these tools are reliable, so we are safe."
>
> In their setup, Postgres has no unique key on the sale. The job appends rows first and saves its Kafka offsets in a separate step.
>
> One till upload succeeds but its reply is lost, so the till resends. Later the job crashes after appending that sale's rows but before saving offsets. **How many copies of the one sale are in the Iceberg table after restart?** Write down a number and a reason.

> [!check]- Answer & Why  
> **Four.** The resend creates 2 rows in Postgres, so 2 events reach Kafka. The job appends 2 rows, crashes, rereads the same 2 events, and appends 2 more.
>
> Each tool did what it was told. The duplicates come from two design gaps: nothing identifies the sale at the entrance, and the table and the offsets can disagree.

### Concrete-to-Abstract Model

#### The grounded case

A retail chain asks for a live revenue dashboard and a daily finance report. You first turn the request into numbers:

- Traffic averages 200 sales per second and peaks at 1,000. Each event is about 500 bytes.
- The dashboard shows revenue per region per minute, at most 2 minutes stale in normal operation. It may be revised later.
- The finance report must match the accepted sales in Postgres to the cent once it is final.
- A till can be offline for up to 48 hours.
- After a 10-minute processing outage at peak, the pipeline must catch up within 10 minutes.
- Assumptions for this unit: a sale never changes after it is recorded (no refunds or edits), and a "business day" is a UTC day.

#### New idea 1: requirements-to-guarantees mapping

A **guarantee** is a statement about the output that stays true even when a process crashes or a message is sent twice. **Requirements-to-guarantees mapping** means writing, for each need, the guarantee it demands, the mechanism that provides it, and the check that proves it.

| Need | Guarantee | Mechanism | Check |
| --- | --- | --- | --- |
| No sale counted twice | Redelivery changes nothing | Stable `sale_id`, deduplication at each destination | Uniqueness at the grain |
| No accepted sale lost | Once accepted, it can be replayed | Sale and outbox in one transaction, replicated Kafka | Count reconciliation |
| Dashboard under 2 minutes | Early results appear before windows are final | Stream job that upserts every 10 seconds | Freshness signal |
| Report exact | Final output covers every accepted sale once | Daily rebuild from a deduplicated fact table | Cents reconciliation |
| Catch up in 10 minutes | Spare processing capacity exists | Enough Kafka partitions | Consumer lag |

Notice that product names enter only after the guarantee is written.

#### Schema and grain

Every event carries these fields:

| Field | Meaning | Why it exists |
| --- | --- | --- |
| `sale_id` | ID created by the till, unchanged on resend | Deduplication |
| `store_id` | Which shop | Join to the store dimension |
| `amount_cents` | Whole number of cents | Additive, with no rounding drift |
| `sold_at` | UTC instant from the till | Event time |
| `received_at` | UTC instant set by the server | Defines batch input slices |

- `fact_sales` has a grain of **one row per sale**.
- `dim_store(store_id, region, valid_from, valid_to)` is versioned, because a store can move between regions. Join with `valid_from <= sold_at < valid_to`.
- A later field such as `channel` is added with a default, so old and new readers keep working.

The server rejects a malformed event into a dead-letter quarantine (a holding area for bad records). It also quarantines any `sold_at` more than 5 minutes ahead of `received_at`. A till with a fast clock would otherwise push the watermark forward and make honest sales look late.

#### The structure

```mermaid
flowchart LR
    T["Tills (retry on timeout)"] --> PG[("Postgres: sales + outbox in one transaction")]
    PG -->|"change data capture from WAL"| K["Kafka topic: 6 partitions, key = sale_id"]
    K --> S["Stream job: event-time windows"]
    S -->|"upsert by region and minute"| D[("Dashboard table")]
    K --> W["Raw writer"]
    W -->|"rows + offsets in one snapshot"| R[("Iceberg raw_sales")]
    R -->|"MERGE on sale_id"| F[("Iceberg fact_sales")]
    F --> B["Daily build and audit"]
    PG -.->|"reconcile count and cents"| B
    B -->|"one transaction"| P[("Finance report")]
    B -->|"repair old minutes"| D
```

#### The invariant

> **Each accepted sale counts exactly once in every final result, wherever a process crashes and however often an input is redelivered.**

"Final" matters. A dashboard minute may be incomplete or briefly wrong, because the requirements allow it. Every design decision below either protects this invariant or meets a stated speed target.

### Worked -> Faded Practice + Misconception Repair

#### Worked 1: partitions from arithmetic

A load test (a given for this case) shows that one partition's consumer handles 400 events per second.

1. **Keep up with peak:** $1000 / 400 = 2.5$, so at least 3 partitions. This leaves little room to recover.
2. **Size the backlog:** 10 minutes at peak is $1000 \times 600 = 600{,}000$ events.
3. **Find the spare capacity needed:** $600{,}000 / 600 = 1{,}000$ per second, on top of the incoming 1,000.
4. **Convert to partitions:** $2000 / 400 = 5$. This gives no margin, so choose **6**.
5. **Verify:** capacity is 2,400 per second, spare is 1,400, and drain time is $600{,}000 / 1400 \approx 429$ seconds, about 7 minutes.

**Why key by `sale_id`?** It spreads load evenly, and copies of one sale land in the same partition. Keying by `store_id` would risk data skew from one very busy store. The cost is that region totals require a shuffle by key.

This arithmetic assumes the load really is even. Recheck it against per-partition consumer lag.

#### Worked 2: watermark and late data

Measured delays (`received_at - sold_at`) show a 99th percentile of 40 seconds and a 99.9th percentile of 4 minutes, with rare offline delays of many hours.

Choose 1-minute tumbling windows, an out-of-orderness bound of 60 seconds, and 5 minutes of allowed lateness. The watermark is the smallest of each partition's newest `sold_at`, minus 60 seconds.

The trace below shows two partitions and the window from 12:00 to 12:01, for one region.

| Step | Partition, sale | `sold_at` | Cents | Watermark after | Window 12:00 result |
| --- | --- | --- | --- | --- | --- |
| 1 | P0, a1 | 12:00:10 | 100 | not yet known | 100, provisional |
| 2 | P1, b1 | 12:00:50 | 200 | 11:59:10 | 300, provisional |
| 3 | P0, a2 | 12:02:30 | 50 | 11:59:50 | 300 |
| 4 | P1, b1 again | 12:00:50 | 200 | 11:59:50 | 300, duplicate ignored |
| 5 | P1, b2 | 12:02:05 | 70 | 12:01:05 | 300, fires |
| 6 | P0, a3 | 12:00:40 | 30 | 12:01:05 | **330, revised** |

At step 3, P0 has raced ahead, but the watermark waits for P1. At step 6, a3 is late but still accepted, because the window's state lives until the watermark reaches 12:06.

A sale arriving after that goes to a late-event side output, and the daily batch picks it up from the raw data.

**When can the job forget sale IDs?** A duplicate has the same `sold_at` as the original. So it either finds its window's IDs still in state, or it is too late and is not counted. The IDs can therefore expire with the window. That is about 7 minutes of IDs: roughly 84,000 at average load and 420,000 at peak.

**Boundary:** a partition that receives nothing stalls the watermark. Configure an idle timeout so that a quiet partition stops holding back the others.

#### Worked 3: one rule, two drivers

This code shows the logic. `region_at` performs the as-of lookup.

```python
def apply(state, sale):
    region = region_at(sale["store_id"], sale["sold_at"])
    window = (region, minute_start(sale["sold_at"]))
    ids = state["seen"].setdefault(window, set())
    if sale["sale_id"] not in ids:          # a repeat changes nothing
        ids.add(sale["sale_id"])
        state["total"][window] = state["total"].get(window, 0) + sale["amount_cents"]
    return window

def run_batch(sales):                       # bounded: start empty, finish
    state = {"seen": {}, "total": {}}
    for sale in sales:
        apply(state, sale)
    return state["total"]

def run_micro_batch(state, sales, next_offsets):   # unbounded: repeats forever
    on_time = drop_to_side_output_if_too_late(sales)
    touched = {apply(state, sale) for sale in on_time}
    upsert_dashboard({w: state["total"][w] for w in touched})   # full totals
    save_checkpoint(state, next_offsets)                        # saved together
```

**Why this works:** the business rule lives in `apply`. The two drivers differ only in where state starts, when they stop, and how late data is treated.

> **Misconception: "Correct results always require separate batch and streaming codebases."**  
> Two copies of a rule can drift apart, for example if only one is updated to use the as-of region. Share the rule and vary the driver. At 17 million sales a day, you would express `apply` as a DataFrame transformation in an engine such as Spark, which can reuse much of that code across batch and streaming. Separate logic can still be justified when the two outputs answer different business questions.

#### Worked 4: new idea 2, the end-to-end failure-point table

An **end-to-end failure-point table** walks every arrow in the diagram and asks: if a crash happens here, what is left behind, what does restart do, and why is the result still right?

| Crash point | Left behind | Restart does | Why it stays right |
| --- | --- | --- | --- |
| Postgres commits, reply to till is lost | Sale and outbox rows | Till resends | Unique `sale_id`: no second row or outbox entry |
| Capture process publishes, dies before saving its WAL position | Event in Kafka | Publishes it again | Destinations deduplicate by `sale_id` |
| Kafka leader dies after acknowledging | Copies on in-sync replicas | A replica takes over | 3 copies, and acknowledgement needs at least 2 in sync |
| Stream job upserts, dies before checkpoint | New dashboard value, old state | Restores and replays | Full totals overwrite; a value may dip briefly |
| Raw writer writes files, dies before commit | Invisible orphan files | Redoes the batch | Snapshot offsets did not move |
| Raw writer's commit reply is lost | Unknown outcome | Reads offsets from the table first | The table is the record of progress |
| An old paused writer wakes after its replacement | A stale batch | Tries to commit | Start-offset check rejects it |
| Daily MERGE task dies | No new snapshot | Retries | Existing sales are not inserted again |
| Report publish dies mid-transaction | Old report still visible | Rolls back and retries | Delete and insert commit together |

The postgres entrance in one statement copies only a newly inserted sale to the outbox:

```sql
WITH new_sale AS (
  INSERT INTO sales (sale_id, store_id, amount_cents, sold_at, received_at)
  VALUES (:sale_id, :store_id, :amount_cents, :sold_at, now())
  ON CONFLICT (sale_id) DO NOTHING      -- skip if this ID already exists
  RETURNING *
)
INSERT INTO outbox SELECT * FROM new_sale;
```

#### Injecting a crash into the raw writer

The writer commits one snapshot every 5 minutes, holding the new files and the next offset for all 6 partitions. Follow one partition:

```python
def commit_batch(table, files, start, end):
    # searches back to the newest snapshot that carries offsets
    if newest_recorded_offsets(table) != start:
        raise StaleWriter
    table.commit(files, properties={"next_offsets": end},
                 only_if_table_unchanged=True)   # on conflict, run the check again
```

| Injected event | Recorded next offset | Outcome |
| --- | --- | --- |
| Writers A and B both start a batch at 400 | 400 | Nothing visible yet |
| B commits offsets 400 to 499 | 500 | 100 rows visible |
| A tries to commit the same batch | 500 | $500 \ne 400$, so A stops |
| B crashes and restarts | 500 | Reading resumes at 500 |

**Why the check must be tied to the commit:** in Iceberg, two plain appends do not conflict with each other by themselves. If your writer library cannot validate this condition at commit time, you need another enforced single-writer mechanism, such as a fencing token that the commit path checks.

> **Misconception: "Choosing the tools first settles the architecture."**  
> Keep the tools and change one decision: append to Iceberg, then save Kafka offsets separately. A crash between the two after appending offsets 100 to 199 turns 100 rows into 200. Reverse the order and a crash can lose all 100. Kafka's transactions cover Kafka writes and offsets, and they do not automatically cover an Iceberg commit. The guarantee comes from how the steps are joined.

#### Worked 5: table layout and DAG

**Layout.** `raw_sales` keeps every delivery and is partitioned by `days(received_at)`. `fact_sales` is partitioned by `days(sold_at)`. Both use hidden partition transforms, so queries filter on the timestamp and Iceberg prunes files. Partitioning by store would multiply small files.

The raw table receives about $200 \times 86{,}400 \times 500$ bytes, or 8.64 GB per day before compression. Kafka retains 7 days.

**Daily DAG.** The run parameter is a received date `R`, the cutoff is midnight at the end of `R`, and the run starts at 02:00. Only one run is allowed at a time.

| Task, in order | What it does | Safe to rerun because |
| --- | --- | --- |
| 1. `merge_facts` | Adds sales received on `R` to `fact_sales` | MERGE matches on `sale_id` |
| 2. `build_staging` | Rebuilds sale dates `R-2`, `R-1`, `R` from rows received before the cutoff | Fixed input slice; staging is replaced |
| 3. `audit` | Blocks unless IDs are unique and count and cents match Postgres under the same cutoff | Only reads |
| 4. `publish` | Replaces those dates in the report and repairs their dashboard minutes | One transaction for the report; upsert for minutes |
| 5. `maintain` | Compacts files and expires old snapshots | Table contents do not change |

```sql
MERGE INTO fact_sales AS f
USING (
  SELECT sale_id, MIN(store_id) AS store_id, MIN(amount_cents) AS amount_cents,
         MIN(sold_at) AS sold_at, MIN(received_at) AS received_at
  FROM raw_sales
  WHERE received_at >= :start AND received_at < :cutoff
  GROUP BY sale_id          -- copies are identical, so MIN keeps their value
) AS s
ON f.sale_id = s.sale_id
WHEN NOT MATCHED THEN INSERT *;
```

The `GROUP BY` matters: two new copies in the source could otherwise both be inserted.

**Why three dates?** A sale made late on day D, delayed 48 hours, arrives before the end of D+2. The run with `R = D+2`, at 02:00 on D+3, includes it. Day D is provisional until then.

#### New idea 3: trade-off justification

A **trade-off justification** states, for each choice, which need it serves, what it costs, and what change would reverse it.

| Choice | Serves | Costs | Reconsider if |
| --- | --- | --- | --- |
| Always-on stream job | 2-minute dashboard | State and checkpoints to operate | 1-hour staleness is fine: use hourly batch |
| Raw commit every 5 minutes | Fewer small files | Raw table up to about 5 minutes behind | Raw data is needed in seconds |
| 60-second bound | Timely window firing | Some results get revised | Measured delays change |
| Daily MERGE, raw appends | Cheap ingest, exact report | Facts up to a day behind | Analysts need facts within minutes |
| Report from the lakehouse, not Postgres | Keeps heavy history scans off the sales database | A longer path to verify | Volume is small enough to query Postgres directly |

For the commit interval: 6 files every 10 seconds is 51,840 files a day, averaging under 0.2 MB. Every 5 minutes is 1,728 files averaging 5 MB, which compaction then merges.

**Where this design stops being valid:**

- Refunds or edits need new event types or update rules, since this MERGE ignores matches.
- Tills offline longer than 48 hours need a wider rebuild range or an adjustment process. An alert should catch these arrivals.
- Blocking a suspicious sale within milliseconds needs a check in the sale request itself.
- Much higher volume requires new capacity tests and arithmetic.
- A long outage of the capture process makes Postgres hold more WAL, so monitor its disk.

#### Faded practice

> [!question] Faded 1: size the partitions  
> A warehouse scanner stream peaks at 3,000 events per second. One partition handles 500 per second. After a 15-minute outage at peak, it must catch up within 15 minutes.
>
> Backlog = ____ events. Spare capacity needed = ____ per second. Minimum partitions = ____. Your choice = ____, because ____.

> [!check]- Answer & Why  
> Backlog is $3000 \times 900 = 2{,}700{,}000$. Spare capacity needed is $2{,}700{,}000 / 900 = 3{,}000$ per second. Total capacity is therefore 6,000, so the minimum is **12** partitions.
>
> Choose more, for example 16. Capacity becomes 8,000, spare 5,000, and drain time 540 seconds. Exactly 12 would miss the target after any skew or slowdown.

> [!question] Faded 2: fill one failure row  
> A teammate changes the dashboard write to `total = total + this_batch_sum`. The checkpoint holds 300. A micro-batch adds 50, the dashboard is updated, and the job crashes before the next checkpoint.
>
> Left behind: ____. Value after replay: ____. Fix: ____.

> [!check]- Answer & Why  
> Left behind: the dashboard shows 350, while the checkpoint still says 300 with the old offsets. Replay adds 50 again, giving **400**.
>
> Fix: write the full total from state, so both attempts set 350. Replay repeats the write, so the write must be idempotent. Deduplication inside `state` cannot protect a sink that adds on its own.

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] Exit 1: explain and debug  
> A teammate "simplifies" offset recovery in the raw writer to:
>
> `start = table.current_snapshot().properties.get("next_offsets", EARLIEST)`
>
> Tests pass. One morning, after nightly compaction and a writer restart, `raw_sales` gains millions of rows. The finance reconciliation still passes.
>
> Explain the causal chain, explain why finance survived, give a minimal reproduction, and propose a fix and repair.

> [!check]- Answer & Why  
> **Cause:** compaction created a new current snapshot without the `next_offsets` property. The code treated "not on this snapshot" as "no progress at all" and replayed from the earliest retained offset, up to 7 days back.
>
> **Why finance survived:** replayed events have the same `sale_id`, and the MERGE into `fact_sales` does not add existing sales again. The dashboard job has its own checkpoint, so it was unaffected.
>
> **Minimal reproduction:** commit one small batch, run compaction, restart the writer, and observe that it starts from the earliest offset.
>
> **Fix:** search back to the newest snapshot that carries offsets. If a non-empty table has none, stop and alert instead of guessing. Make sure snapshot expiry cannot remove the only record of progress, or have maintenance carry the property forward.
>
> **Repair:** published results are already correct. If the duplicate raw rows matter for storage or cost, rewrite the affected partitions keeping one row per `sale_id`. If `raw_sales` is meant to record every delivery, decide that deliberately.
>
> **The lesson:** a second layer of protection contained the fault. It did not make the first layer correct.

> [!question] Exit 2: design from a blank page  
> A delivery company pays couriers per delivered parcel.
>
> - Couriers' phones send "parcel delivered" events. Phones can be offline for 72 hours.
> - Traffic averages 100 events per second and peaks at 600. One partition handles 250 per second.
> - Catch up within 20 minutes after a 20-minute outage at peak.
> - Operations want deliveries per depot per 5 minutes, at most 5 minutes stale.
> - Couriers move between depots.
> - Daily payouts must be exact and are sent through an external payment service.
> - 99% of events arrive within 90 seconds and 99.9% within 8 minutes.
>
> Produce: (a) schema and grain, (b) partitioning, (c) windows and watermark, (d) delivery guarantees and table layout, (e) a DAG, (f) at least three failure rows including payment, and (g) one trade-off justification.

> [!check]- Answer & Why  
> Other designs can pass if each choice traces to a requirement.
>
> **(a) Schema and grain.** `delivery_id`, `parcel_id`, `courier_id`, `delivered_at` (event time), `received_at`. One fact row per delivery, with a unique ID that survives resends. Assume one delivery per parcel and enforce a unique `parcel_id`, so nobody is paid twice for it. A versioned courier dimension gives the depot as of `delivered_at`.
>
> **(b) Partitions.** Backlog is $600 \times 1200 = 720{,}000$. Spare needed is 600 per second, so capacity is 1,200 and the minimum is 5 partitions. Six gives spare 900 and a drain time of 800 seconds. Key by `delivery_id` for even load. Table partitions: raw by day received, fact by day delivered.
>
> **(c) Time.** 5-minute tumbling windows by depot, upserting provisional counts about every 30 seconds. A bound of 2 minutes and allowed lateness of 10 minutes are reasonable for the measured delays. Later events go to a side output for the batch.
>
> **(d) Guarantees and tables.** Delivery and outbox in one transaction, at-least-once capture into Kafka with in-sync acknowledgement, ID deduplication in the stream state, full-value upserts, raw appends committed with offsets in the snapshot, and MERGE into facts.
>
> **(e) DAG.** For received date `R`, at 02:00 after it ends: check inputs, MERGE, rebuild delivery dates `R-3` to `R`, audit against the source, publish, then pay only date `R-3`, which is now final. Run one at a time.
>
> **(f) Failure rows.**
>
| Crash point | Protection |
| --- | --- |
| Phone never receives the upload reply | Unique ID, so the resend adds nothing |
| Raw writer dies before commit | Progress did not move, so the batch is redone |
| Payment request is sent and the reply times out | Retry with the same key, built from `courier_id` and payout date |
>
> The payment sits outside your database transaction. The key works only if the payment service honors it and remembers it long enough. If it does not, record the intended payment, ask the service for its status before any retry, and hold uncertain cases for review.
>
> **(g) Example trade-off.** Paying after 72 hours plus the batch delay gives exactness and costs couriers several days of waiting. If they must be paid next day, pay provisionally and define later adjustments, which changes the correctness requirement and the design.
>
> **Also check:** an event arriving after a date is paid must raise an alert and become an adjustment, never a silent change to a paid total.

### Retention Anchors

**Design order**

1. State volume, latency, correctness, and lateness as numbers.
2. Map each requirement to a guarantee, a mechanism, and a check.
3. Fix the grain, schema, and stable ID.
4. Size partitions and state with arithmetic.
5. Walk every arrow with a failure-point table.
6. Justify each choice by need, cost, and reversal condition.
7. Choose or confirm tools by whether they can enforce those guarantees.

**Causal edges**

- Lost reply → retry → duplicate, unless a stable ID makes the repeat harmless.
- Result and progress saved separately → a crash between them → duplicates or loss.
- Replay → rewrites → safe only with idempotent or deduplicated writes.
- Larger watermark bound → later firing and fewer revisions.
- Shorter commit interval → fresher table and more small files.
- Little spare capacity → slow backlog drain.

**Boundary conditions**

- A design is valid only for its stated volume, latency, and correctness needs.
- A guarantee ends where its mechanism ends: a Kafka transaction does not cover a payment call.
- Deduplication works only within the scope and time that IDs are remembered.
- Reconciliation shows that the compared counts and sums agree. It cannot find a sale that never reached the source.

**The closing question for any pipeline:** *"If it crashes right here, what is left behind, and what happens next?"*
