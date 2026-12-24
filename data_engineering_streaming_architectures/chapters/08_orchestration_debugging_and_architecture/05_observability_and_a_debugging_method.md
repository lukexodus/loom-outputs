## Observability and a Debugging Method

### Advance Organizer

**Goal.** Given a symptom ("revenue is low", "lag is rising"), rank the possible causes and name the next measurement that would rule one out.

**Use this when** a pipeline's output is late, short, inflated or suspicious, including when every task reports success.

**Prerequisite refreshers**

- **Quality gates and quarantine (ch08.it04):** a gate checks data before publishing it, and quarantine sets rejected records aside where they can be counted.
- **Backpressure and consumer lag (ch05.it06):** lag grows when records arrive faster than they are processed.
- **Watermarks (ch06.it03):** a watermark is the processor's estimate that event time is complete up to some instant, taken here as the minimum across partitions.

**Terms**

| Term | Plain meaning |
| --- | --- |
| **Observability** | Being able to work out what a pipeline is doing from what it records |
| **Metric** | A number measured repeatedly over time |
| **Freshness and lag signals** (new) | How old the newest readable data is, and how much data is still waiting |
| **Stage-by-stage reconciliation** (new) | Comparing the same slice of data at every handoff |
| **Hypothesis** | A specific guess about the cause that predicts something measurable |
| **Hypothesis-driven bisection** (new) | Choosing each measurement so that it eliminates a large share of the remaining guesses |

> [!question] Entry Prediction  
> The task that builds revenue for 10:00–11:00 is green. Its checks ("no NULL `order_id`", "`order_id` is unique") passed. Finance says the total is 7.5% low. Is this possible? Why?

> [!check]- Answer & Why  
> **Yes.** Green means the task finished without reporting an error. The two checks inspect rows that are **present**, so neither can notice rows that are **absent**. A task can correctly and uniquely sum 92.5% of the data. Detecting absence needs a comparison against something outside the task, such as the source.

---

### Conceptual Why + Worked Example

#### The system

```mermaid
flowchart LR
    A["A: Postgres orders table"] -->|change data capture| B["B: Kafka topic orders, 3 partitions"]
    B -->|ingest consumer| C["C: Iceberg lake.orders_raw"]
    B -->|rejected records| Q["Q: quarantine"]
    C -->|hourly DAG task| D["D: lake.revenue_hourly"]
```

All times are UTC. Assume order rows are never updated or deleted after insert, so the source can serve as the reference.

#### The signals

| Signal | Calculation | Question it answers | What it cannot tell you |
| --- | --- | --- | --- |
| Task status | Success or failure | Did the code finish without error? | Whether the data is right |
| Freshness | $t_{now} - \max(t_{event})$ in the output | How old is the newest readable event? | Whether older events are missing |
| Lag, per partition $p$ | $\text{end}_p - \text{committed}_p$ | How many positions are waiting? | Why they are waiting |
| Rates | $\Delta\text{end}/\Delta t$ and $\Delta\text{committed}/\Delta t$ | Is arrival outpacing processing? | Whether processed data was written correctly |
| Counts and sums | Compare across stages | Where did records vanish or multiply? | Which line of code did it |

#### Why the method works

Each stage is a function from input to output. If a stage's input is right and its output is wrong, the fault is in that stage (or in when it ran). Measuring a **middle** boundary therefore clears everything on one side of it. This is bisection: cut the search space, keep the half that still contains the error, repeat.

#### Step 1: State the symptom as a measurable claim

"Revenue looks low" becomes: *for orders with event time in [10:00, 11:00) on 2026-03-14, D holds 11,100 orders totalling 555,000.*

```sql
-- A: the source, for the same slice
SELECT count(*), count(DISTINCT order_id), sum(amount)
FROM orders
WHERE created_at >= '2026-03-14 10:00+00'
  AND created_at <  '2026-03-14 11:00+00';
-- 12000 | 12000 | 600000
```

*Why:* a fixed slice, grain and number make every later measurement comparable. The shortfall is 900 orders and 45,000.

#### Step 2: Rank hypotheses, each with a way to kill it

| Rank | Hypothesis | Ruled out if |
| --- | --- | --- |
| H1 | The task read C before all rows had landed | C held all 12,000 when the task ran |
| H2 | The task's join drops rows | The same query returns 12,000 on complete input |
| H3 | Ingest rejected or lost records | C has 12,000 distinct IDs |
| H4 | Records never left the source | C has 12,000 distinct IDs |
| H5 | Sales really were lower | A also shows about 11,100 |

*Why this order:* a successful run with a partial total makes early execution and row-dropping logic plausible. Rank by likelihood, then by how cheap the check is. H5 is already dead: A shows 12,000.

#### Step 3: Bisect at C

```sql
SELECT count(*), count(DISTINCT order_id), sum(amount)
FROM lake.orders_raw
WHERE created_at >= TIMESTAMP '2026-03-14 10:00:00+00:00'
  AND created_at <  TIMESTAMP '2026-03-14 11:00:00+00:00';
-- 12000 | 12000 | 600000
```

Quarantine holds 0 records for this slice. **H3 and H4 are dead.** Everything reached C. It does **not** show that everything had reached C *when the task ran*.

#### Step 4: One measurement that separates H1 from H2

Run the task's query now, as a read-only `SELECT`:

```sql
SELECT count(*), sum(o.amount)
FROM lake.orders_raw o
JOIN lake.dim_customer c ON c.customer_id = o.customer_id
WHERE o.created_at >= TIMESTAMP '2026-03-14 10:00:00+00:00'
  AND o.created_at <  TIMESTAMP '2026-03-14 11:00:00+00:00';
-- 12000 | 600000
```

*Why:* if the join were still dropping rows, this would return 11,100. It returns 12,000, so the logic works on today's input. The input must have differed at run time.

#### Step 5: Confirm with time travel

The task started reading at 11:05. Iceberg can query the table as it stood then, provided that snapshot has not expired.

```sql
SELECT kafka_partition, count(*) AS rows_visible, max(created_at) AS newest_event
FROM lake.orders_raw TIMESTAMP AS OF '2026-03-14 11:05:00'   -- session zone = UTC
WHERE created_at >= TIMESTAMP '2026-03-14 10:00:00+00:00'
  AND created_at <  TIMESTAMP '2026-03-14 11:00:00+00:00'
GROUP BY kafka_partition
ORDER BY kafka_partition;
```

| Partition | Rows visible at 11:05 | Newest event |
| --- | --- | --- |
| 0 | 4,000 | 10:59:59 |
| 1 | 4,000 | 10:59:59 |
| 2 | **3,100** | **10:46:30** |

The total is 11,100, exactly what D holds. **H1 is confirmed, and H2 is not needed to explain anything.** Partition 2 was about 18 minutes behind when the task ran.

```mermaid
flowchart TD
    S["D is 900 orders short of A"] --> M{"C now vs A"}
    M -->|C is short| U["Search between A and C"]
    M -->|C matches| V{"Task query, run now"}
    V -->|still short| W["Query logic drops rows"]
    V -->|complete| X{"C as of 11:05"}
    X -->|short| Y["Task ran before data landed"]
    X -->|complete| Z["Inspect what else the run read or wrote"]
```

#### Step 6: Why nothing alerted

Partition 2 receives about 1.1 orders per second, so 18.5 minutes of delay is only about 1,200 waiting records. An alert on **total lag above 5,000** stays silent.

Delay per record (time it became readable in C minus event time), read by percentile rank as in ch00.it13:

| p50 | p90 | p95 | max |
| --- | --- | --- | --- |
| 2 s | 4 s | 14 min | 19 min |

With 900 of 12,000 records (7.5%) delayed, p90 (rank 10,800) still falls among the 11,100 punctual records. Only p95 (rank 11,400) reaches the delayed ones.

#### Step 7: Fix, verify, guard

1. **Fix:** rerun the 10:00 data interval. The task uses transactional delete-and-insert, so a rerun replaces the hour instead of adding to it.
2. **Verify:** reconcile again. D must show 12,000 and 600,000.
3. **Guard:** publish the hour only after the watermark, the **minimum across partitions**, passes 11:00.

*Why partition 2 fell behind* is a new symptom. Apply the same loop to it.

---

### Faded Example

**Symptom:** total lag on group `orders-ingest` is rising. A colleague proposes adding consumers.

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group orders-ingest
```

The command is run twice, 60 seconds apart. `LOG-END-OFFSET` is the end position and `CURRENT-OFFSET` is the committed position.

| Partition | End, t0 | Committed, t0 | End, t1 | Committed, t1 |
| --- | --- | --- | --- | --- |
| 0 | 500,000 | 499,900 | 506,000 | 505,900 |
| 1 | 480,000 | 470,000 | 486,000 | 470,000 |
| 2 | 510,000 | 509,800 | 516,000 | 515,900 |

**Step 1 (done): state the claim.** Total lag went from 10,300 to 16,200, a rise of 5,900 in 60 s.

> [!question] Step 2: fill in the rates
>
| Partition | Arrival (/s) | Processing (/s) | Lag at t1 |
| --- | --- | --- | --- |
| 0 | ______ | ______ | ______ |
| 1 | ______ | ______ | ______ |
| 2 | ______ | ______ | ______ |

> [!check]- Answer & Why
>
| Partition | Arrival (/s) | Processing (/s) | Lag at t1 |
| --- | --- | --- | --- |
| 0 | 100 | 100 | 100 |
| 1 | 100 | **0** | 16,000 |
| 2 | 100 | ≈101.7 | 100 |
>
> Each rate is an offset difference divided by 60. The totals (300/s arriving, about 202/s processed) look like a general shortage of capacity. The per-partition view shows that two partitions are keeping up and one has stopped.

> [!question] Step 3: rank or reject  
> Judge each: (a) all consumers are too slow, (b) partition 1 has data skew, (c) partition 1 is stuck.

> [!check]- Answer & Why
>
> - **(a) Rejected.** Partitions 0 and 2 process at least as fast as data arrives.
> - **(b) Rejected.** Skew would show a higher arrival rate on partition 1, but all three receive 100/s.
> - **(c) Leading.** Processing is exactly zero. Candidate causes: a record that makes the consumer fail on every attempt, a hung write to the sink, or no consumer owning the partition.
>
> **Rising lag does not imply slow consumers.** It can mean one stopped partition or a jump in arrivals.

> [!question] Step 4: name the next measurement  
> What do you look at, and what would each result mean?

> [!check]- Answer & Why  
> First check the `CONSUMER-ID` column for partition 1.
>
> - **Empty:** nobody owns it. Investigate partition assignment and rebalancing.
> - **Present:** read that consumer's log around offset 470,000. The same error repeating there points to a bad record. A write that started and never returned points to the sink.
>
> Adding consumers helps in neither case as things stand: a partition has only one owner in the group, and a new owner would resume at 470,000 and meet the same bad record. If the record is the cause, send it to dead-letter quarantine so the partition can advance.
>
> **Then estimate recovery.** If the unstuck consumer handles 150/s while 100/s keep arriving, a 16,000 backlog drains in $16000 / (150 - 100) = 320$ s.

---

### Boundary Conditions & Failure Modes

#### Aggregates hide a stuck partition or key

Table-wide freshness uses the newest event from **any** partition. In the worked example, partitions 0 and 1 keep that number at a few seconds while partition 2 is 18 minutes behind. Measure per partition and alert on the worst:

```sql
WITH expected(p) AS (VALUES (0), (1), (2))
SELECT e.p, max(r.created_at) AS newest_event
FROM expected e
LEFT JOIN lake.orders_raw r
  ON r.kafka_partition = e.p
 AND r.created_at >= current_timestamp() - INTERVAL 1 DAY
GROUP BY e.p;
```

The list of expected partitions matters: a plain `GROUP BY` omits a partition with no rows. Here it appears with `NULL`, which the alert must treat as a failure.

Per-partition metrics can also look healthy while **one key** is broken, for example when every record from one customer goes to quarantine. Group quarantine counts and reconciliation differences by the business key.

#### When a measurement misleads

| Situation | Why it misleads | What to do |
| --- | --- | --- |
| The slice is still receiving data | Stages differ only because records are in flight | Compare a slice the watermark has passed |
| Counts match | One lost record and one duplicate cancel out; values may be wrong | Compare distinct IDs and sums; left join to list missing IDs |
| Offset differences used as record counts | Compaction leaves gaps; transaction markers occupy offsets | Count records and IDs |
| Lag is zero | A consumer that commits before writing can lose data | Reconcile against the sink |
| The engine tracks offsets itself | Spark Structured Streaming uses its checkpoint, so consumer-group lag does not show its progress | Read progress from the engine or the sink |
| The source is quiet | Freshness grows although nothing is broken | Measure source freshness too |
| Source clocks are skewed | Freshness can be wrong or negative | Compare event time with arrival time |
| Evidence has expired | Retention removed records, or snapshot expiry removed history | Capture offsets and snapshot IDs early |

#### Reconciliation accounting

For a closed slice, every input ID needs a destination:

$$
\text{IDs}_{in} = \text{IDs}_{out} + \text{quarantined} + \text{filtered by rule} + \text{sent to late output}
$$

Count duplicates separately as rows minus distinct IDs. This extends the duplicates, gaps and drift checks of ch03.it04 from one output table to every handoff.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: locate the fault  
> One closed day. All tasks are green, lag is 0 and the NULL check passes. `lake.orders_raw` is meant to hold one row per `order_id` and stores `kafka_partition` and `kafka_offset`.
>
| Boundary | Rows or records | Distinct order IDs |
| --- | --- | --- |
| A: source | 50,000 | 50,000 |
| B: topic | 50,400 | 50,000 |
| C: raw table | 50,150 | 49,900 |
| Q: quarantine (IDs absent from C) | 100 | 100 |
| D: sum of order counts | 50,150 | not stored |
>
> 1. Reconcile each handoff.
> 2. Which stage violates its promise?
> 3. Give two hypotheses.
> 4. Name one measurement that separates them.

> [!check]- Answer & Why  
> **1. Handoffs**
>
> - A → B: all 50,000 IDs arrived. The 400 extra records are permitted under at-least-once publishing.
> - B → C: $49{,}900 + 100 = 50{,}000$, so no ID is unaccounted for. The 100 quarantined orders are still missing from revenue and need review.
> - C → D: 50,150 rows in, 50,150 counted. Aggregation passed its input through faithfully.
>
> **2. The write into C.** It holds $50{,}150 - 49{,}900 = 250$ surplus rows despite promising one row per ID. Total row count is above the source (50,150 against 50,000) while 100 IDs are missing: the two errors partly cancel.
>
> **3. Hypotheses**
>
> - H1: deduplication scope is too narrow (for example, within one micro-batch), so separate copies in the log both get written.
> - H2: after a crash or rebalance, the consumer reprocesses the same log records and appends them blindly.
>
> **4. Compare log positions of the duplicates**
>
> 
>
```sql
SELECT order_id,
       count(*) AS copies,
       count(DISTINCT kafka_partition, kafka_offset) AS positions
FROM lake.orders_raw
WHERE order_date = DATE '2026-03-14'
GROUP BY order_id
HAVING count(*) > 1;
```
>
> `positions = 1` means one log record was written repeatedly (H2). `positions = copies` means separate log records escaped deduplication (H1). A mixture means both occur.

> [!question] Transfer: nothing is waiting, yet output is stale  
> A streaming job computes 5-minute tumbling windows of building sensor readings, keyed by building ID, over 4 partitions. The watermark is the minimum across partitions of (newest event time minus 60 s). At 14:40, lag is 0 everywhere and checkpoints succeed. The last window emitted is [14:00, 14:05).
>
> Newest event per partition: P0 14:39:58, P1 14:39:57, P2 14:39:59, **P3 14:06:10**.
>
> Explain the stall, give two hypotheses, and name the measurement to take before changing any setting.

> [!check]- Answer & Why  
> **Mechanism.** P3 pins the watermark at $14{:}06{:}10 - 60\text{ s} = 14{:}05{:}10$. That is enough to close [14:00, 14:05) but not [14:05, 14:10). Output freshness, measured from the last window end, is 35 minutes. Lag is 0 because records are being read; their windows are waiting.
>
> **Hypotheses**
>
> - H1: the buildings that map to P3 are genuinely quiet.
> - H2: they are producing readings, but something before the topic has stopped delivering them.
>
> **Measurement.** Count readings at the source for P3's building IDs with event time after 14:06:10.
>
> - **Zero:** quiet. Excluding idle partitions from the watermark minimum is reasonable (in Apache Flink, `withIdleness`).
> - **More than zero:** delivery upstream is broken. Fix that and keep the watermark waiting. Excluding P3 would let the watermark advance, and its readings would later arrive as late events.
>
> **Scope:** this follows from the per-partition minimum stated in the problem. Spark Structured Streaming derives a single input's watermark from the newest event time across its partitions, so one idle partition does not hold it back in this way.

---

### Retention Anchors

**Loop:** state the claim (slice, grain, number) → rank hypotheses → measure what eliminates the most → repeat → fix → reconcile again.

| When you see | Measure first |
| --- | --- |
| Wrong total, green tasks | The same slice at a middle boundary |
| Rising total lag | Arrival and processing rate **per partition** |
| Zero lag, stale output | Per-partition watermark inputs |
| Output wrong earlier but complete now | The table as of the run's snapshot |
| Duplicate IDs | Whether copies share a log position |

**Invariants**

- Compare the same slice, at the same grain, under the same filter.
- Every input ID is delivered or explicitly accounted for.
- A measurement is worth taking when its possible results would change which hypotheses survive.

**Error traps**

- Treating a green task as proof of correct data.
- Adding consumers before checking per-partition rates.
- Trusting a total, average or percentile to reveal one stuck partition or key.
- Changing several things at once, which leaves the cause unknown.
- Stopping at "the data is there now" without asking whether it was there **then**.
