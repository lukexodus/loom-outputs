## Table Partitioning and the Small-Files Trap

### Advance Organizer

**Where you are.** Chapter 4 is about how data is physically arranged. You have seen how one columnar file lets a reader skip data. This unit moves up a level, to arranging the *many files* that make up one table.

**Refreshers:**

- **Columnar files and data skipping:** a reader can fetch only the columns it needs, and can use each row group's min/max statistics to skip row groups that cannot match.
- **Idempotent writes:** replacing a whole slice, or upserting by key, leaves the same final table however many times the job runs.

**The problem.** A table grows every day. Most queries need a small part of it. You want the engine to ignore the rest *without opening it*, and you want to avoid creating so many files that opening them becomes the main cost.

> [!question] Entry Prediction  
> A web app's `events` table receives 12 GB of Parquet per day. It has 1,000,000 users, of whom 200,000 are active on any given day. One batch job writes each day's data.
>
> A colleague says: "Split the table by `user_id`. A million small pieces means every query touches less data."
>
> A dashboard counts **one day's** events by country. Compared with splitting by day, will splitting by user be faster, slower, or about the same? How many files does one day's write create under each design?

> [!check]- Answer & Why  
> **Far slower.** The dashboard filters on *date*, and a split by user says nothing about where a date lives. Every user's folder must be checked.
>
> - **By day:** 12 GB cut into files of about 256 MB gives **47 files**.
> - **By user:** each active user needs their own file, giving **200,000 files** of about 60 KB each.
>
> Smaller pieces help only if the query can rule most of them out.

---

### Concrete-to-Abstract Model

#### The grounded case

The table is `events(event_ts, user_id, event_type, country, amount)`, where `event_ts` is a UTC instant. Split by day, its storage looks like this (a **directory** is a folder):

```text
events/
  event_date=2026-12-22/
      part-000.parquet ... part-046.parquet     (47 files)
  event_date=2026-12-23/
      part-000.parquet ... part-046.parquet     (47 files)
```

A query for 23 December opens the second folder and never touches the first.

#### Three new terms

1. **Partition key:** the value that decides which group a row is stored in. Here it is `event_date`, computed from `event_ts`. Each group is a **partition**.
2. **Partition pruning:** skipping whole partitions because the query's filter proves they hold no matching rows.
3. **Small-file overhead:** the fixed cost paid for *every file*, however little it holds. The engine must locate it, open it, and read its **footer** (the summary at the end of a Parquet file, including the min/max statistics).

#### The structure

```mermaid
flowchart TD
    Q["Query with a WHERE filter"] --> D{"Does the filter limit the partition key?"}
    D -- "Yes" --> P["Prune: keep only matching partitions"]
    D -- "No" --> A["Keep every partition"]
    P --> F["Open each remaining file: fixed cost per file"]
    A --> F
    F --> R["Use row-group statistics to skip row groups"]
    R --> B["Read the remaining bytes: cost grows with size"]
```

Notice the order. Row-group statistics can save bytes, but in a plain folder of Parquet files the engine must **open a file to see its statistics**. Pruning avoids the open itself.

#### The cost model

Let $t_o$ be the time to open one file and $R$ the read speed. Then, for one **worker** (one process doing the reading):

$$
T \approx N_{\text{files opened}} \times t_o + \frac{\text{bytes read}}{R}
$$

Throughout this unit, assume $t_o = 0.02$ s, $R = 200$ MB/s, and 1 GB = 1,000 MB. These are illustrative values, not measurements. More workers shorten the waiting time, but the total work of opening files remains.

The share of time wasted on opening a file of size $s$ is:

$$
\text{overhead share} = \frac{t_o}{t_o + s/R}
$$

| File size | Time reading | Share spent on opening |
| --- | --- | --- |
| 256 MB | 1.28 s | about 1.5% |
| 60 KB | 0.0003 s | about 98.5% |

> **Invariant:** every non-empty partition holds at least one file. So once partitions become smaller than your target file size, splitting further forces small files.

A common rule of thumb is to aim for files of roughly 128 MB to 1 GB. This unit targets 256 MB.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: choose a scheme for `events`

**Step 1: Write down the query mix** (which queries run, and how often). *Why:* a partition key is only useful if queries filter on it.

| Query | Filter | Runs per day |
| --- | --- | --- |
| Q1 dashboard | one day | 80 |
| Q2 weekly report | last 7 days | 15 |
| Q3 support lookup | one user, last 30 days | 5 |

**Step 2: Find the volume.** The table keeps 365 days, so $12 \times 365 = 4{,}380$ GB. *Why:* volume sets how much each partition can hold.

**Step 3: Match keys to filters.** All three queries filter on date. Only Q3 filters on user. *Why:* this makes date the leading candidate.

**Step 4: Count partitions and files.** Files per partition is partition size divided by 256 MB, rounded up.

| Partition by | Partitions | Size of each | Total files |
| --- | --- | --- | --- |
| nothing | 1 | 4,380 GB | 17,110 |
| day | 365 | 12 GB | 365 × 47 = 17,155 |
| hour | 8,760 | 500 MB | 8,760 × 2 = 17,520 |
| user | 1,000,000 | 4.4 MB | about 73,000,000 |

The user row is large because of repeated writes: 200,000 new files per day × 365 days.

**Step 5: Cost each query.** *Why:* file counts alone do not say which design wins.

- **Q1 by day:** $47 \times 0.02 + 12{,}000/200 \approx 61$ s.
- **Q1 with no partitioning:** even if statistics limit reading to the right 12 GB, all 17,110 footers are opened: $342 + 60 = 402$ s.
- **Q1 by user:** $73{,}000{,}000 \times 0.02 = 1{,}460{,}000$ s, about **17 days** of worker time.
- **Q3 by user:** one user has about 73 files, so about **1.5 s**. This is the one query where the user key wins.

**Step 6: Decide, then fix the weak query.** Partition by day. For Q3, **sort each day's rows by `user_id`** before writing. Each file then covers a narrow range of users, so statistics can skip all but about one file's data per day.

| Q3 under day partitioning | Files opened | Data read | Time |
| --- | --- | --- | --- |
| unsorted | 1,410 | 360 GB | about 1,828 s |
| sorted by user | 1,410 | about 7.7 GB | about 66 s |

*Why this is a good trade:* Q1 and Q2 dominate the workload, and Q3 becomes acceptable without a second level of folders.

#### See the curve yourself

Save this as `cost.py` and run `python3 cost.py`:

```python
import math

TARGET_MB, OPEN_S, READ_MB_S = 256, 0.02, 200

def cost(partitions_read, mb_each):
    files = partitions_read * math.ceil(mb_each / TARGET_MB)
    seconds = files * OPEN_S + partitions_read * mb_each / READ_MB_S
    return files, round(seconds, 1)

DAY_MB = 12_000
print("day   ", cost(1, DAY_MB))                    # (47, 60.9)
print("hour  ", cost(24, DAY_MB / 24))              # (48, 61.0)
print("minute", cost(1440, DAY_MB / 1440))          # (1440, 88.8)
print("second", cost(86_400, DAY_MB / 86_400))      # (86400, 1788.0)
```

#### Misconception 1: "More partitions always means faster queries"

The output refutes it. All four designs read the same 12 GB for Q1. Going from day to hour gains nothing, because the day filter already excluded everything else. Going further only adds files to open, and by-second partitioning is about 29 times slower than by-day.

#### Misconception 2: "A large event table should be partitioned by user ID"

Table size does not choose the key. The **filters** do. `user_id` also has very many distinct values, which shatters the data into tiny files.

If user lookups mattered more, you could use **modulo bucketing** inside each day: a deterministic hash of `user_id`, modulo 16.

| Design: day + 16 user buckets | Result |
| --- | --- |
| Each day-bucket | 750 MB, so 3 files of 250 MB |
| Q1 | 48 files, about 61 s |
| Q3, sorted by user within each bucket | 90 files, about 39 s |

This gets user-level skipping with 16 groups per day instead of a million.

#### Faded example: your turn

An `orders` table receives 90 MB per day and keeps 730 days. There are 500 stores, with equal sales. The main query reads **one 30-day month, all stores**.

| Partition by | Partitions | Size of each | Files opened by the month query | Time |
| --- | --- | --- | --- | --- |
| day | 730 | 90 MB | 30 | 14.1 s |
| month | 24 | 2.7 GB | 11 | 13.7 s |
| day and store | ? | ? | ? | ? |

> [!question] Faded Step  
> Fill in the last row. Then choose a scheme, given that the job sometimes reruns a single day to correct it.

> [!check]- Answer & Why
>
> - **Partitions:** $730 \times 500 = 365{,}000$.
> - **Size of each:** $90 \text{ MB} / 500 = 180$ KB.
> - **Files opened:** $30 \times 500 = 15{,}000$.
> - **Time:** $15{,}000 \times 0.02 + 2{,}700/200 = 313.5$ s.
>
> Reject day-and-store: the query wants all stores, so the store split prunes nothing.
>
> **Choose day.** It is only 0.4 s slower than month, and rerunning one day means replacing exactly one partition. With month partitions, you would need to rewrite the whole month, or delete and insert just that day's rows in a transaction. Files of 90 MB are below target but close enough that opening them costs little.

#### The second route into the trap: frequent writes

A good partition key does not protect you if the writer commits very often. Suppose new data is written every minute instead of once a day:

- Each day partition receives 1,440 files.
- Each file holds about 8.3 MB.
- Q1 takes 88.8 s instead of 60.9 s, and it gets worse with more frequent commits.

**Diagnose it** by counting files and dividing total size by that count:

```bash
find events/event_date=2026-12-23 -name '*.parquet' | wc -l
du -sh events/event_date=2026-12-23
```

**Repair it** with **file compaction**: rewrite many small files into fewer large ones, keeping every row. (This differs from *key-based log compaction*, which discards older values for a key.)

The swap from old files to new ones must be atomic. Otherwise readers may see rows twice or not at all. In a plain folder, use a staging area and an atomic swap that readers respect.

A **table format** such as Apache Iceberg keeps its own list of the files that make up a table, and changes that list in one atomic commit. It offers a `rewrite_data_files` procedure for compaction.

> [!question] Quick Check: can compaction catch up?  
> You find 30 days of uncompacted data (360 GB). Compaction rewrites 100 GB per hour. New data arrives at 0.5 GB per hour and also needs compacting. How long until the backlog is gone?

> [!check]- Answer & Why  
> Spare capacity is $100 - 0.5 = 99.5$ GB per hour. Drain time is $360 / 99.5 \approx 3.6$ hours.
>
> You divide by *spare* capacity because part of the work goes to keeping up with new arrivals. This assumes the 100 GB per hour rate holds for small input files, which you should measure.

#### Boundary conditions: when pruning works

Pruning helps **only when the engine can map your filter to the partition key**.

| Situation | Pruned? |
| --- | --- |
| Table by day, filter on one user only | No |
| Plain folders keyed `event_date`, filter only on `event_ts` | Usually no: the engine does not know the two are related |
| Postgres table partitioned by range on `event_ts`, filter is a range on `event_ts` | Yes |
| Same Postgres table, filter is `event_ts::date = '2026-12-23'` | No: the conversion hides the key from pruning |
| Iceberg table partitioned by `days(event_ts)`, filter is a range on `event_ts` | Yes: Iceberg records how the key was derived |

In Postgres, each partition is a child table rather than a folder of Parquet files:

```sql
CREATE TABLE events (event_ts timestamptz NOT NULL, user_id bigint)
  PARTITION BY RANGE (event_ts);

CREATE TABLE events_2026_12_23 PARTITION OF events
  FOR VALUES FROM ('2026-12-23 00:00+00') TO ('2026-12-24 00:00+00');
```

**Time zones matter.** With UTC-day partitions, the Manila day of 24 December (UTC+8) runs from 16:00 UTC on the 23rd to 16:00 UTC on the 24th. A correct filter therefore reads **two** partitions.

---

### Exit Check (Production & Transfer)

Answer each one in writing before opening the key.

> [!question] 1. Explain the cause  
> For the one-day dashboard query, why does moving from day to hour partitions barely change the time, while moving to second partitions makes it far slower?

> [!check]- Answer & Why  
> All three designs prune to the same day and read the same 12 GB, so only the number of files differs.
>
> - Hourly partitions hold 500 MB, still above the 256 MB target. The file count moves only from 47 to 48.
> - Second partitions hold about 139 KB. Each must still have its own file, giving 86,400 opens, or about 1,728 s of overhead.
>
> The turning point is where partition size drops below the target file size.

> [!question] 2. Design a new table  
> Sensor readings arrive at 2 GB per day and are kept for 90 days. There are 40,000 sensors. 90% of queries read all sensors for the last 24 hours. 10% read one sensor over all 90 days. The writer commits every 5 minutes.
>
> Choose the partition key and sort order. Estimate the partition count and files per partition. Name the main risk and its fix.

> [!check]- Answer & Why
>
> - **Key:** UTC day of the reading's event time, because the dominant query filters on time.
> - **Count:** 90 partitions of 2 GB, each ideally 8 files of 250 MB.
> - **Sort:** by `sensor_id` within each day. The one-sensor query then takes about 127 s instead of about 914 s.
> - **Risk:** 5-minute commits create 288 files per day of about 6.9 MB each.
> - **Fix:** compact each day after it closes, sorting during the rewrite. The current day stays fragmented, which costs about 6 s of opening time at most for 288 files. Compact it periodically if that is too slow.
>
> "Last 24 hours" usually spans two day partitions, so keep the event-time filter as well. Partitioning by `sensor_id` would prune nothing for the dominant query.

> [!question] 3. Debug a pipeline  
> A table is partitioned by UTC `event_date`. An hourly job for 14:00 to 15:00 on 23 December runs "replace partition `event_date=2026-12-23` with my output". It passes the run-twice test, yet the dashboard shows only one hour of data for that day. Explain the bug and fix it.

> [!check]- Answer & Why  
> **Cause:** the replaced slice (a day) is larger than the input slice (an hour). Each run deletes the other hours. The job is idempotent but wrong: running it twice gives the same *incorrect* result. Source-to-target reconciliation would catch the missing rows.
>
> **Fix:** make the slice you replace exactly match the slice you read. Choose one:
>
> - In a transaction, delete and insert only rows with `event_ts` from 14:00 up to, but not including, 15:00.
> - Upsert on a stable event ID, if source rows are never deleted.
> - Partition by hour. At 500 MB per hour, as in `events`, file sizes would stay healthy. Check this for your own volume.
> - Run the job daily over the full day, if the delay is acceptable.
>
> After the fix, rerun all the affected hours from their input slices to restore the lost rows.

---

### Retention Anchors

**Core primitives**

- **Partition key:** decides which group a row is stored in.
- **Partition pruning:** skips groups the filter rules out.
- **Small-file overhead:** a fixed cost per file.
- **File compaction:** merges small files without changing the rows.

**Causal edges**

- Filter maps to key → partitions pruned → fewer files opened and fewer bytes read.
- Key with very many values → tiny partitions → many small files → opening dominates.
- Frequent commits → small files, even with a good key → compaction needed.

**Design procedure**

1. List the query mix.
2. Find the data volume and retention.
3. Pick the key that matches the common filters.
4. Compute partition count and file size.
5. Handle other filters with sorting or bucketing.
6. Check the write pattern and the rerun slice.

**Boundary conditions**

- Pruning does nothing for filters that cannot be mapped to the key.
- Finer partitions stop helping once they match the filter, and hurt once they fall below the target file size.
- Replacing a partition is safe only when the job's input covers everything that partition should contain.
