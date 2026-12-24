## Chapter 4 Synthesis: Partitioning, Layout, and Parallelism

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Query and ordering needs"] --> K["Choose how to group data: key or sort order"]

    K --> TP["Table partition key"]
    K --> SO["Sort order inside files"]
    K --> LK["Log message key"]
    K --> SK["Shuffle key"]

    TP --> PR["Partition pruning: skip whole groups"]
    TP -->|too many distinct values| SF["Small files"]
    SO --> ST["Narrow min/max ranges"]
    ST --> DS["Data skipping inside files"]
    COL["Columnar layout"] --> CP["Column pushdown: read fewer columns"]

    LK --> ORD["Order within one partition"]
    LK --> PC["Partition count"]
    PC --> MAX["Ceiling on busy consumers per group"]
    MAX --> RB["Rebalance moves ownership"]
    RB --> REP["Uncommitted work repeats"]
    REP --> IDEM["Need idempotent processing"]
    MAX -->|frequent commits by many writers| SF
    SF --> CMP["File compaction"]
    CMP --> SO

    SK --> HOT["Hot key overloads one worker"]
    LK --> HOT
    HOT --> SALT["Salt, subtotal, merge"]
    SALT -->|on a log key| LOST["Per-key order is lost"]
```

### Side-by-Side Discrimination Table

| Confusable ideas | Use the first when | Use the second when | Failure mode to watch |
| --- | --- | --- | --- |
| **Partition pruning** vs **predicate pushdown** | The filter maps to the table's partition key | The filter is on a column with useful file statistics | A pushed-down filter can still skip nothing |
| **Column pushdown** vs **predicate pushdown** | You need only some **columns** | You need only some **rows** | `SELECT *` gives up column savings, even with a good filter |
| **Table partitioning** vs **sorting within files** | A common filter has a manageable number of values | A filter column has many values, such as `customer_id` | Partitioning by a high-cardinality column creates tiny files |
| **Table partition** vs **topic partition** | You are organizing stored data for queries | You are organizing a log for ordering and parallel consumption | A good key for one can be a poor key for the other |
| **More consumers** vs **more topic partitions** | You have fewer consumers than partitions | You have reached the partition ceiling | Adding partitions can move keys and split their history; it does not split one hot key |
| **One consumer group** vs **separate groups** | Consumers should share the work | Each application needs the full stream | Putting two applications in one group gives each only part of the data |
| **Salting** vs **partial aggregation** | A hot key still overloads one worker and results can be merged | Rows can be combined before the shuffle | Salting breaks per-key order on a log |
| **Retry-safe producer** vs **idempotent processing** | A send may be retried | A consumer may repeat work after a restart or rebalance | The producer setting does not stop duplicate writes by consumers |

### Interleaved Practice Set

> [!question] 1. The busy orders pipeline  
> A topic has 6 partitions and is keyed by `customer_id`. A group of 6 consumers writes Parquet files into a table partitioned by `order_date`. Each consumer writes one file per commit, once per minute, all day. The data totals 4,320 MB per day, and all of it belongs to that day's partition.
>
> (a) How many files are created per day, and what is their average size?  
> (b) The team wants 6 more consumers to reduce the file problem. What happens?  
> (c) How would you help queries filtering on both `order_date` and `customer_id`?

> [!check]- Answer & Why  
> **(a)** 6 consumers × 1,440 commits = **8,640 files per day**. The average is 4,320 MB ÷ 8,640 = **0.5 MB**.
>
> **(b)** The 6 extra consumers sit idle because the group has only 6 partitions to assign. They improve neither throughput nor file size.
>
> **(c)** Keep partitioning by `order_date`. Compact the small files, sorting by `customer_id` as you rewrite them. At an illustrative target of 128 MB, one day needs about 34 files. Pruning picks the date, and narrower `customer_id` ranges can then skip row groups. Committing less often would also create fewer files, at the cost of staler data and more work to repeat after a failure.

> [!question] 2. The crash and the replay  
> A consumer's last committed offset is 500, meaning the next record to read is 500. It writes records 500–639 to a table and crashes before committing again. A teammate says, "The new owner can just replace today's table partition with its next batch, so duplicates disappear."
>
> What happens after the rebalance, and is the fix safe?

> [!check]- Answer & Why  
> The new owner resumes at offset 500, so **140 records are processed again**. Plain appends would store them twice.
>
> The proposed fix is **unsafe**. One batch does not contain everything that belongs in today's partition, so replacing the partition would delete valid rows.
>
> Make the write idempotent instead, for example by upserting on a stable event ID, if the table system supports it. A full partition replacement is safe only when the job's input covers the whole partition.

> [!question] 3. The giant merchant  
> A job computes total and average order value per merchant over 200 million rows using 20 workers. One merchant owns 80 million rows. The engine currently shuffles raw rows.
>
> Why is this slow, and how would you fix it without changing the answers?

> [!check]- Answer & Why  
> An even load would be 10 million rows per worker, but the worker receiving the giant merchant gets **at least 80 million**. That worker sets the stage time.
>
> First check whether the engine can **partially aggregate before shuffling**, sending a sum and count instead of raw rows. That may solve the problem by itself.
>
> If skew remains, group by `(merchant_id, salt)` to get a sum and count, then merge by `merchant_id`. Compute the average as total sum ÷ total count. Do not average the subgroup averages. With 16 salts, the giant merchant has about 5 million rows per salt if evenly spread. Derive the salt from stable data such as `order_id`, and measure the actual loads because salts can collide.

> [!question] 4. The filter that skipped nothing  
> A query runs `SELECT * ... WHERE event_date = '2026-12-01' AND status = 'FAILED'`. The table is partitioned by `event_date`. The plan shows the status filter pushed down, yet every row group for that date is read. Each has `min = CANCELLED` and `max = SUCCESS`.
>
> What worked, what failed, and what would you change?

> [!check]- Answer & Why  
> The date filter maps to the partition key, so other dates can be pruned.
>
> Within the date, `FAILED` falls between `CANCELLED` and `SUCCESS`, so the statistics **cannot rule out** any row group. Pushdown only made the filter available to the reader.
>
> Sort by `status` within each date's files to narrow the ranges, and select only the columns you need. Then check the footer and log to confirm the effect. Weigh this against other common filters, since the chosen sort order may help them less.

### Novel Transfer Challenge

> [!question] The scooter fleet and the noisy test rig  
> A city e-scooter service sends `unlock`, `ride_ping` and `lock` events for 50,000 scooters.
>
> - Events are keyed by `scooter_id`, and each scooter's events go through one producer.
> - Events for each scooter must be processed in order.
> - The topic has 12 partitions, and its consumer group has 8 consumers.
> - Peak traffic is 60,000 events per second. One consumer handles 4,000 per second.
> - A test rig with ID `SIM-0` produces 30% of all events. Its events do not need to stay in order.
> - Analysts often query by date and city, and sometimes one scooter's history. There are 5 cities.
> - A nightly job sums the `distance_delta` field per scooter.
>
> Design the fix for the consumer lag, then choose the table layout and check the nightly job. Assume real scooter traffic spreads evenly across partitions.

> [!check]- Answer & Why  
> **Would more consumers be enough?** No. The group can use at most 12, giving 48,000 events per second against 60,000. Also, `SIM-0` alone sends 18,000 per second into one partition, far above one consumer's 4,000.
>
> **Fix the hot key.** Move rig traffic to a **separate topic** with its own consumer group. It needs no ordering, so spread it across at least 5 partitions with 5 consumers (18,000 ÷ 4,000 = 4.5).
>
> **Real scooter traffic** is now 42,000 events per second. Raise its group to 12 consumers. Each handles 3,500 per second, below the 4,000 limit. Keep the key and the 12 partitions, so routing does not change and scooter order is preserved with retry-safe producer settings. Headroom is modest, so measure per-partition lag. Drain any existing backlog carefully during the cutover.
>
> **Handle repeats.** Adding consumers triggers a rebalance, and uncommitted events may be processed again. Writes should be idempotent, keyed on a stable event ID.
>
> **Table layout.** Partition by `event_date`, and add `city` if each date and city still holds enough data for well-sized files. Sort by `scooter_id` and time within files, and compact small files. Do not partition by `scooter_id`: it would create up to 50,000 groups for each date. A month-long history query still visits multiple date partitions, but statistics may skip row groups inside them.
>
> **Nightly job.** Exclude test data if it does not belong in the result. `distance_delta` sums can be combined before the shuffle. If the rig must be included and remains skewed, salt it and merge the subtotals. This is exact for integer distance units; floating-point totals may differ very slightly with addition order.
