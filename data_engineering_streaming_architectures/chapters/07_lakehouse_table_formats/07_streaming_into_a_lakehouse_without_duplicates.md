## Streaming into a Lakehouse without Duplicates

### Advance Organizer

**Where you are:** Chapter 7, Lakehouse Table Formats. A **lakehouse table** is a set of data files in storage, plus metadata that lets readers treat those files as one database-like table.

**The problem:** events keep arriving from Kafka, and you want them in an Iceberg table quickly and exactly once in the final result, even when machines crash and replies get lost.

**What you are building on:**

- **Table maintenance (ch07.it05):** compaction merges small files into bigger ones, and snapshot expiry removes old table versions.
- **Effectively-once sinks (ch05.it03):** save the results and the record of progress in one transaction, so a replay has no extra effect.
- **Checkpoints (ch06.it05):** a streaming job saves its position and working memory so that it can resume after a crash.

**Words used in this unit:**

| Word | Plain meaning |
| --- | --- |
| Snapshot | One complete version of the table: a list of exactly which files belong to it |
| Catalog | The service holding the pointer to the table's current snapshot |
| Commit | Moving that pointer to a new snapshot in one atomic step |
| Offset | A record's position number in a Kafka partition |
| Trigger interval ($T$) | How often the job starts a new small batch |

> [!question] Entry Prediction
>
> 1. A job appends 3 rows to a table. The commit request times out, so the job sends the same append again. How many new rows does the table hold: 3, 6, or can you not tell?
> 2. 500 records arrive each second and one commit takes 1 second. Which gives fresher data: committing every record, or committing once a minute?

> [!check]- Answer & Why
>
> 1. **You cannot tell.** A timeout says only that no reply arrived. If the first commit failed, you get 3 rows. If it succeeded and only the reply was lost, a plain second append gives 6.
> 2. **Once a minute.** Committing one record per second cannot keep up with 500 arrivals per second, so the waiting line grows without limit. The trace appears below.

---

### Concrete-to-Abstract Model

#### Step 1: One small batch, one commit

A Kafka topic called `orders` has one partition holding six order amounts:

| Offset | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Amount | 10 | 20 | 30 | 5 | 15 | 25 |

The job does not handle these as one endless stream. It cuts them into **micro-batches**: small bounded groups processed one after another. Here batch 0 is offsets $[0,3)$ and batch 1 is offsets $[3,6)$. The notation $[3,6)$ means 3, 4, and 5, but not 6.

A **micro-batch table commit** does three things for each group:

1. Write new data files. Readers cannot see them yet.
2. Write new metadata that lists the old files plus the new ones.
3. Ask the catalog to swap the pointer to the new snapshot.

Readers see all of the batch or none of it. The correct final table has 6 rows with a total of 105.

#### Step 2: Where atomic is not enough

```mermaid
sequenceDiagram
    participant J as Streaming job
    participant S as File storage
    participant C as Catalog
    J->>S: Write files for offsets 3 to 5
    J->>C: Swap pointer from snapshot S1 to S2
    Note over C: Swap succeeds and rows are visible
    C--xJ: Reply is lost
    Note over J: Timeout, outcome unknown
    J->>S: Write files for offsets 3 to 5 again
    J->>C: Swap pointer from snapshot S2 to S3
    C-->>J: Success
    Note over C: Offsets 3 to 5 now appear twice
```

Both commits were atomic and both were valid. The table now has 9 rows with a total of 150. **Atomic** means "all or nothing". It does not mean "only once".

#### Step 3: Put the progress inside the snapshot

The fix is **progress recorded in the snapshot**. Each snapshot carries a small note, called a **marker**, saying how far the input has been included. Data and marker become visible in the same pointer swap.

| Snapshot | Rows visible | Total | Marker (`next_offset`) |
| --- | --- | --- | --- |
| S0 | 0 | 0 | 0 |
| S1 | 3 | 60 | 3 |
| S2 | 6 | 105 | 6 |

Before retrying $[3,6)$, the job reads the table, sees `next_offset = 6`, and skips.

You can run this model in plain Python. The list plays Kafka and the dictionary plays the current snapshot.

```python
log = [10, 20, 30, 5, 15, 25]           # list position = offset
table = {"rows": [], "next_offset": 0}  # current snapshot

def commit_batch(start, end, lose_reply=False):
    global table
    done = table["next_offset"]         # read the marker
    if done >= end:
        return "skipped"
    if done != start:
        raise ValueError("gap or overlap")
    table = {"rows": table["rows"] + log[start:end],  # data
             "next_offset": end}                      # marker, same swap
    if lose_reply:
        raise TimeoutError
    return "committed"

def run(start, end, lose_reply=False):
    try:
        print(start, end, commit_batch(start, end, lose_reply))
    except TimeoutError:
        print(start, end, "retry:", commit_batch(start, end))

run(0, 3)
run(3, 6, lose_reply=True)
print(len(table["rows"]), sum(table["rows"]))
```

Expected output:

```plaintext
0 3 committed
3 6 retry: skipped
6 105
```

#### Step 4: The general protocol

```mermaid
flowchart TD
    A["1. Fix the batch: exact start and end offsets"] --> B["2. Read the current snapshot and find my latest marker"]
    B --> C{"3. Is this batch already included?"}
    C -- Yes --> D["Skip it"]
    C -- No --> E["4. Write files and metadata carrying the new marker"]
    E --> F{"5. Swap only if the pointer is unchanged since step 2"}
    F -- Success --> G["6. Record the batch as done"]
    F -- "Pointer moved" --> B
    F -- "No reply" --> B
```

Every doubt leads back to step 2: **ask the table**. This also covers a slow first request that lands late. If it lands after your check, your swap fails because the pointer moved, and your next check finds the marker.

The invariant, meaning the statement that must stay true at all times:

$$
\text{batch } n\text{'s rows are in the table} \iff \text{batch } n\text{'s marker was committed with them}
$$

Step 1 matters too. A retried batch must cover **the same offsets** as the first attempt. If "batch 1" grew to $[3,8)$ on retry and the job skipped it by its number alone, offsets 6 and 7 would be lost.

#### How Spark and Iceberg do this

```python
(events.writeStream              # events: a stream read from Kafka
    .format("iceberg")
    .outputMode("append")
    .trigger(processingTime="1 minute")
    .option("checkpointLocation", "s3a://lake/checkpoints/orders")
    .toTable("lake.shop.orders"))
```

Spark numbers each micro-batch; the number is called an **epoch**. Its checkpoint folder records which offsets belong to each epoch and keeps a permanent ID for this streaming query.

The marker is the pair (query ID, epoch). Iceberg's Spark writer stores both in the snapshot summary, then searches back from the current snapshot for this query's latest epoch and skips any epoch not newer than it. [github](https://github.com/apache/iceberg/blob/main/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/SparkWrite.java)

#### Step 5: Choosing the interval

Now the second design choice, **freshness versus file size**. *Freshness* here means how old a record is by the time readers can see it.

Take 500 records per second, 200 bytes each once stored, 4 parallel writers, and all rows going into one table partition (today's date). That is $500 \times 200 = 100{,}000$ bytes, or 0.1 MB, per second. Each writer makes at least one file per commit.

| Interval $T$ | Size of each file | Files per day | Commits per day |
| --- | --- | --- | --- |
| 1 s | 25 kB | 345,600 | 86,400 |
| 10 s | 250 kB | 34,560 | 8,640 |
| 60 s | 1.5 MB | 5,760 | 1,440 |
| 600 s | 15 MB | 144 × 4 = 576 | 144 |

Every file costs something to open. If each open costs 10 ms (an assumed figure), a full-day scan spends about 58 minutes of total opening work at $T = 1$ s, against about 58 seconds at $T = 60$ s.

The same calculation in symbols:

$$
\text{file size} = \frac{r \cdot b \cdot T}{w \cdot p} \qquad \text{files per day} = \frac{w \cdot p \cdot 86{,}400}{T} \qquad \text{worst age} \approx T + P
$$

Here $r$ is records per second, $b$ is stored bytes per record, $w$ is writers, $p$ is table partitions each writer touches per batch, and $P$ is the time to process and commit a batch. These assume rows spread evenly, files stay under the writer's maximum size, and $P$ is shorter than $T$.

**Commit contention** is the other cost of short intervals. Contention means writers getting in each other's way. Suppose a second writer needs $d = 2$ s per commit attempt, and any stream commit during those 2 s forces it to retry. With a stream commit every 1 s, it loses every time. With one every 60 s, it collides about $2/60$, or 3%, of the time.

The Iceberg documentation recommends a trigger interval of at least 1 minute, raised further if needed. Treat that as a starting point and check it against your own numbers. [iceberg.apache.org](https://iceberg.apache.org/docs/latest/spark-structured-streaming/)

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a click-event sink

**Requirements:** 2,000 records/s, 100 stored bytes each, 8 Kafka partitions read by 8 writers, one active table partition, $P = 20$ s, data at most 5 minutes old, and a desired file size of about 128 MB.

| Step | Calculation or choice | Why |
| --- | --- | --- |
| 1. Data rate | $2{,}000 \times 100 = 0.2$ MB/s | File size depends on bytes, not record count |
| 2. Longest interval | $300 - 20 = 280$ s | A record can wait $T$, then needs $P$ more |
| 3. Choose | $T = 240$ s | Leaves 40 s of slack |
| 4. File size | $0.2 \times 240 / 8 = 6$ MB | Far below 128 MB |
| 5. Files per day | $8 \times 86{,}400 / 240 = 2{,}880$ | This is what piles up before maintenance |
| 6. Compaction | $17{,}280 \text{ MB} / 128 = 135$ files per day | Fixes file size without making data staler |
| 7. Marker | Next offset for each of the 8 partitions, or query ID and epoch in Spark | A retry can be recognised |

Reaching 128 MB through the interval alone would need $T = 128 \times 8 / 0.2 = 5{,}120$ s, about 85 minutes. That breaks the 5-minute requirement. So **freshness sets the interval, and compaction repairs the file size.**

Last, test the design with a crash-point matrix:

| Crash happens | Batch in table? | Marked done in checkpoint? | On restart |
| --- | --- | --- | --- |
| While writing files | No | No | Redo. Leftover unlisted files are orphans |
| After files, before swap | No | No | Redo |
| After swap, before "done" is recorded | **Yes** | **No** | Marker check says skip |
| After "done" is recorded | Yes | Yes | Continue with the next batch |

The third row is the reason the marker exists.

#### Faded practice 1: size the interval

> [!question] Fill in the blanks  
> A payment stream has 1,000 records/s, 300 stored bytes each, 6 writers, one active partition, $P = 10$ s, and data must be at most 2 minutes old.
>
> 1. Data rate = ______ MB/s
> 2. Longest allowed $T$ = ______ s
> 3. At $T = 60$ s, each file is ______ MB
> 4. Files per day = ______
> 5. After compaction to 128 MB, files per day ≈ ______

> [!check]- Answer & Why
>
> 1. $1{,}000 \times 300 = 0.3$ MB/s.
> 2. $120 - 10 = 110$ s, because waiting plus processing must fit within 120 s.
> 3. $0.3 \times 60 / 6 = 3$ MB, because one interval's 18 MB is split across 6 writers.
> 4. $6 \times 86{,}400 / 60 = 8{,}640$.
> 5. $0.3 \times 86{,}400 = 25{,}920$ MB, and $25{,}920 / 128 = 202.5$, so about 203.

#### Faded practice 2: apply the marker

> [!question] Skip, commit, or stop?  
> The table's marker says `next_offset = 900`. Decide each case for batches (a) $[600,900)$, (b) $[900,1200)$, (c) $[800,1100)$, and (d) $[1200,1500)$. Treat each case separately.
>
> Then predict the last line of the Python program if **both** `if` checks on `done` are deleted.

> [!check]- Answer & Why
>
> - (a) **Skip.** Everything below 900 is already included.
> - (b) **Commit.** It starts exactly where the table ends.
> - (c) **Stop.** Offsets 800 to 899 are included and 900 to 1099 are not. Committing duplicates the first part; skipping loses the second.
> - (d) **Stop.** Committing would leave offsets 900 to 1199 missing and move the marker past them.
>
> Without the checks, the last line is `9 150`: the retry appends offsets 3 to 5 a second time.

#### Misconception 1: "Retrying after a timeout is automatically safe"

It is not. A timeout is ambiguous (ch00.it08): the commit may or may not have happened. "Iceberg commits are atomic" does not help, and neither does conflict detection. A repeated append looks like a perfectly legitimate new append. **Safety comes from checking the marker, not from the table format alone.**

The same ambiguity applies to cleanup. If the job deletes its new files after a timeout, but the commit had succeeded, the table now lists files that no longer exist. Iceberg's writer deletes files on failure only when the error shows that cleanup is safe. [github](https://github.com/apache/iceberg/blob/main/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/SparkWrite.java)

#### Misconception 2: "Commit every record to get fresh data"

Trace it with 500 arrivals per second and 1 second per commit, one commit at a time:

| Time since start | Records arrived | Records committed | Waiting |
| --- | --- | --- | --- |
| 1 s | 500 | 1 | 499 |
| 60 s | 30,000 | 60 | 29,940 |
| 3,600 s | 1,800,000 | 3,600 | 1,796,400 |

After one hour, the newest visible record is number 3,600, which arrived 7.2 seconds after the start. The table is almost an hour stale. Running many committers at once does not rescue this, because they all compete to move the same pointer.

#### Boundary conditions: when the guarantee breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Checkpoint deleted or replaced | New query ID, so old markers never match | Keep the checkpoint with the table's pipeline; plan any reset around offsets already loaded |
| Marker snapshot expired | The history search cannot find it [Inference from the writer's search logic] | Keep snapshots longer than the longest outage you will restart from |
| Two live copies of one job | Both can pass the check; a library's automatic commit retry may not repeat it [Inference] | Run one live writer per marker |
| Producer sent the same event twice | It sits at two different offsets, so both are loaded | Deduplicate on a stable event ID |
| Kafka retention removed unread offsets | The batch cannot be replayed, so data is lost | Keep retention longer than the worst outage |
| A replay reuses a file name | It could overwrite a file the table already lists | Never overwrite committed files |

On the last row, an Apache Iceberg pull request describes a reproduction in which a replayed Spark epoch replaced a committed file's contents. [Unverified] I have not confirmed its current status or which releases are affected. [github](https://github.com/apache/iceberg/pull/18531)

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> A teammate proposes this: commit the batch to Iceberg, **then** save the offset in a Postgres table. Explain how this can still duplicate rows. Would reversing the order fix it?

> [!check]- Answer & Why  
> This is the dual-write problem: two separate systems, with no single atomic step covering both. A crash after the Iceberg commit but before the Postgres update leaves the rows visible while Postgres says they were never loaded. The restart appends them again.
>
> Reversing the order trades duplication for loss. A crash after the Postgres update but before the Iceberg commit makes the restart skip rows that were never written.
>
> The marker must travel inside the same commit as the data. (A design could still work with an outside record if the restart always verified it against the table, but then the table's own marker is what provides the safety.)

> [!question] 2. Design a new sink  
> You write your own Python and Polars loader for sensor readings. It reads 3 Kafka partitions with 3 writers. There are 5,000 records/s at 80 stored bytes each. The table is split into 4 regions, and every writer receives rows for all 4. $P = 40$ s, data must be at most 10 minutes old, and you want files of about 128 MB.
>
> (a) Choose $T$ and compute file size, files per day, and files per day after compaction.  
> (b) Describe the marker and the order of steps in words.  
> (c) The loader crashed just after a successful swap. A compaction job then committed a newer snapshot. What must the restart do?

> [!check]- Answer & Why  
> **(a)** $T$ can be at most $600 - 40 = 560$ s. One good choice is $T = 480$ s:
>
> - Rate: $5{,}000 \times 80 = 0.4$ MB/s.
> - Files per commit: $3 \times 4 = 12$, because each writer makes one per region.
> - File size: $0.4 \times 480 / 12 = 16$ MB.
> - Files per day: $12 \times 86{,}400 / 480 = 2{,}160$.
> - After compaction: $34{,}560 \text{ MB} / 128 = 270$ files, assuming the regions are equal in size.
>
> A shorter $T$ is also valid if you accept more, smaller files.
>
> **(b)** The marker holds the next offset for each of the 3 partitions. Fix the offset ranges. Read the table and find this loader's latest marker. Skip if the ranges are already included, and stop on a gap or overlap. Otherwise write new files, then commit files and marker together, on condition that the table has not changed since the read. After any conflict or timeout, read again.
>
> **(c)** The newest snapshot belongs to compaction and may carry no loader marker. The restart must search **back through snapshot history** for its own latest marker, then continue reading Kafka from those offsets. Treating "no marker on the newest snapshot" as "nothing loaded" would duplicate data.

> [!question] 3. Debug an incident  
> After a redeployment, every order from the past 6 hours appears twice. The deployment changed `checkpointLocation`. The job is set to begin at the earliest available offset when it has no saved position, and Kafka keeps 6 hours of data. Explain the cause, say how you would confirm it, and say how to prevent it.

> [!check]- Answer & Why  
> **Cause:** the empty checkpoint folder made this a new query. It had no saved position, so it reread all 6 retained hours. It also had a new query ID, so the marker check found no earlier epoch of its own and skipped nothing.
>
> **Confirm:** the snapshot summaries should show two different query IDs, with the second starting at the redeployment. Checking uniqueness of the order ID should show pairs limited to the reread range.
>
> **Prevent:** keep the checkpoint location unchanged across deployments. If it must be replaced, choose the starting offsets to match what the table already holds. Removing the existing duplicates is a separate job; fixing the path does not delete them.

---

### Retention Anchors

**Core primitives**

- **Micro-batch table commit:** write files, then make the whole batch visible with one pointer swap.
- **Progress recorded in the snapshot:** data and marker are committed together.
- **Freshness versus file size:** a shorter interval means newer data but smaller and more numerous files.

**Causal edges**

- Lost reply → unknown outcome → read the table before trying again.
- Marker inside the commit → a retry is recognised → no second append.
- Shorter $T$ → more commits → more small files and more contention.
- Commits slower than arrivals → growing backlog → staler data.
- Freshness requirement → upper limit on $T$; compaction → larger files afterward.

**Boundary conditions**

- The guarantee covers **replayed batches**, not duplicate events already in Kafka.
- It needs the same input range on retry, a stable writer identity, a marker that has not been expired, and one live writer per marker.

**One sentence to keep:** *Commit the data and the proof that you loaded it in the same step, and check for that proof before loading again.*
