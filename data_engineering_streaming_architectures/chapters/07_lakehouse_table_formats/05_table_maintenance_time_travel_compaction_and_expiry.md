## Table Maintenance: Time Travel, Compaction, and Expiry

### Advance Organizer

**Goal.** You will plan a maintenance routine for a lakehouse table and predict, before running it, which historical queries will still work and which files will be deleted.

**Prerequisite refreshers**

- **Row-level changes (ch07.it04):** copy-on-write replaces a whole data file to change a row, while merge-on-read keeps the file and adds a delete file that tells readers which rows to skip.
- **Small files (ch04.it02):** many tiny data files slow queries, because every file costs extra work to list, open, and read.

**When this applies.** Use it for any snapshot-based table (Iceberg here) that keeps receiving writes. Frequent commits pile up small files and old snapshots.

**Terms used in this unit**

| Term | Plain meaning |
| --- | --- |
| Snapshot | The exact list of files that made up the table after one commit |
| Time travel | Reading the table as an older snapshot saw it |
| Data file compaction | Rewriting many small data files into fewer large ones, with the same table rows |
| Snapshot expiry | Removing old snapshots, then deleting files that no remaining snapshot needs |
| Orphan file | A file in the table's storage that the table's metadata does not mention |
| Spark | The program used here to run SQL and maintenance jobs against the table |

All times are in UTC.

> [!question] Entry Prediction  
> A table `shop.orders` has five small files. It stores events, so order 101 has two rows: `placed` (Dec 10) and `paid` (Dec 15). Commits happened on Dec 10, 12, 15, 20 and 22.
>
> On Dec 23 a teammate compacts it. On Dec 24 at 04:00 they expire snapshots older than 5 days (before Dec 19 04:00).
>
> 1. How many rows does order 101 have now?
> 2. How much storage was freed?
> 3. Can you read the table as it was on Dec 19 at 12:00, less than 5 days ago?

> [!check]- Answer & Why
>
> 1. **Two rows.** Data file compaction changes which files hold the rows, not which rows exist.
> 2. **Nothing.** Every old small file is still used by a snapshot that survived.
> 3. **No.** The snapshot that was current on Dec 19 at 12:00 was committed on Dec 15, before the cutoff, so it was removed.
>
> If any answer surprised you, follow the trace below file by file.

### Conceptual Why + Worked Example

#### Step 0: Write down the history

Each file starts with one row and is 8 MB (toy numbers).

| Snapshot | Committed | Operation | Files in the snapshot | Rows |
| --- | --- | --- | --- | --- |
| S1 | Dec 10 09:00 | append (101 placed) | f1 | 1 |
| S2 | Dec 12 09:00 | append (102 placed) | f1, f2 | 2 |
| S3 | Dec 15 09:00 | append (101 paid) | f1, f2, f3 | 3 |
| S4 | Dec 20 09:00 | append (103 placed) | f1, f2, f3, f4 | 4 |
| S5 | Dec 22 09:00 | append (104 placed) | f1, f2, f3, f4, f5 | 5 |
| S6 | Dec 23 02:00 | compaction | g1 (40 MB) | 5 |

A file named `x9` also sits in storage. A job wrote it on Dec 18 and crashed before committing.

The diagram shows which files each recent snapshot points to (S1 and S2 are left out).

```mermaid
flowchart LR
    S3["S3 (Dec 15)"] --> A["f1 f2 f3"]
    S4["S4 (Dec 20)"] --> A
    S4 --> B["f4"]
    S5["S5 (Dec 22)"] --> A
    S5 --> B
    S5 --> C["f5"]
    S6["S6 (Dec 23, current)"] --> G["g1: rewrite of f1 to f5"]
    X["x9: no snapshot points here"]
```

**The one idea behind this unit:** a file can be deleted safely only when no snapshot you keep points to it.

#### Step 1: Time travel reads an old file list

Data files are immutable, so an old snapshot's list still describes a complete table as long as its files exist.

```sql
SET spark.sql.session.timeZone = UTC;  -- read the timestamps below as UTC

-- See which snapshots exist
SELECT committed_at, snapshot_id, operation
FROM lake.shop.orders.snapshots
ORDER BY committed_at;

-- By ID. Real IDs are long numbers; 9004 stands for S4's ID.
SELECT * FROM lake.shop.orders VERSION AS OF 9004;

-- By time: the snapshot that was current at that instant
SELECT * FROM lake.shop.orders TIMESTAMP AS OF '2026-12-21 00:00:00';
```

Both queries read S4 and return 4 rows. On Dec 21 at 00:00, S4 was the latest commit, and S5 did not exist yet.

**Why it matters:** you can reproduce yesterday's report, or compare the table before and after a bad job. To undo the bad job, `rollback` moves the table's current pointer back to an earlier snapshot:

```sql
CALL lake.system.rollback_to_snapshot('shop.orders', 9004);
```

`CALL` runs a named, built-in procedure. Do not run this one as part of the example.

#### Step 2: Compaction rewrites files, not meaning

```sql
CALL lake.system.rewrite_data_files(table => 'shop.orders');
```

The job reads f1 to f5, writes their five rows into g1, and commits S6 with an atomic pointer swap.

By default, Iceberg aims for 512 MB output files, and a handful of small files is needed before rewriting is worthwhile (the `min-input-files` setting, default 5). The job works within one partition at a time and never merges files across partitions. This table is unpartitioned. [iceberg.apache.org](https://iceberg.apache.org/docs/1.9.1/spark-procedures)

**Why storage goes up:** f1 to f5 must stay, because S1 to S5 still point to them.

$$
\underbrace{5 \times 8}_{\text{old files}} + \underbrace{40}_{\text{g1}} = 80 \text{ MB}
$$

**Refute the Kafka analogy.** The shared word "compaction" hides two different operations.

|  | Kafka log compaction (ch01.it05) | Data file compaction |
| --- | --- | --- |
| What it combines | Records with the same key | Small files |
| Older values for a key | Eventually removed | **All kept** |
| Order 101 `placed` and `paid` | Only `paid` eventually remains | Both rows remain |
| Purpose | Keep the latest value per key | Make reads faster |

#### Step 3: Expiry removes history, then files

```sql
CALL lake.system.expire_snapshots(
  table       => 'shop.orders',
  older_than  => TIMESTAMP '2026-12-19 04:00:00',
  retain_last => 1
);
```

Apply two rules in order.

**Rule A: which snapshots survive?** A snapshot is kept if it was **committed** at or after `older_than`, or is among the newest `retain_last` snapshots.

- S1, S2, S3 are before the cutoff and are not the newest, so they are expired.
- S4, S5, S6 are kept.

**Rule B: which files are deleted?** Only files used by expired snapshots and by no kept snapshot:

$$
\text{deleted} = \text{files(expired)} \setminus \text{files(kept)}
$$

The symbol $\setminus$ means "in the first set but not in the second."

- files(expired) = {f1, f2, f3}
- files(kept) = {f1, f2, f3, f4, f5, g1}
- deleted = **nothing**

**Why:** S4 and S5 were built by appending, so they still use the older files. Expiring S3 removed a *past table state*, not the rows that state contained.

If you set neither argument, the table's own settings apply, and Iceberg's defaults are a 5-day maximum age and a minimum of one snapshot kept. [iceberg.apache.org](https://iceberg.apache.org/docs/1.4.2/configuration/)

#### Step 4: Move the cutoff and watch storage return

Run expiry again with `older_than => TIMESTAMP '2026-12-23 00:00:00'`.

|  | Result |
| --- | --- |
| Expired | S4, S5 |
| Kept | S6 |
| Deleted | f1, f2, f3, f4, f5 |
| Storage | 80 MB falls to 40 MB |
| Still readable | S6 only |

This is the trade: **you got 40 MB back by giving up every earlier state and the ability to roll back to it.**

#### Step 5: Sweep orphans

Expiry never finds `x9`, because no snapshot ever pointed to it. A separate procedure compares what is in storage with what the metadata mentions.

```sql
CALL lake.system.remove_orphan_files(
  table      => 'shop.orders',
  older_than => TIMESTAMP '2026-12-21 04:00:00',
  dry_run    => true   -- list candidates, delete nothing
);
```

The list should contain `x9`. After checking it, run again with `dry_run => false`. The age limit protects files that a running job has written but not yet committed.

#### The routine, and why this order

1. **Compact**, so reads use large files.
2. **Expire**, so replaced files can actually be deleted once their snapshots go.
3. **Remove orphans**, to catch leftovers from failed writes.

**Make reruns predictable.** Pass `older_than` as an explicit run parameter. A cutoff computed from "now" moves on every rerun, so a retry tomorrow would delete more than the original run.

#### Run the model yourself

This Python code applies Rules A and B. It assumes one straight line of history with no rollbacks.

```python
# snapshot: (commit time "MM-DD HH:MM", files it points to), oldest first
history = {
    "S1": ("12-10 09:00", {"f1"}),
    "S2": ("12-12 09:00", {"f1", "f2"}),
    "S3": ("12-15 09:00", {"f1", "f2", "f3"}),
    "S4": ("12-20 09:00", {"f1", "f2", "f3", "f4"}),
    "S5": ("12-22 09:00", {"f1", "f2", "f3", "f4", "f5"}),
    "S6": ("12-23 02:00", {"g1"}),
}

def files_of(history, names):
    return set().union(*(history[s][1] for s in names))

def expire(history, cutoff, retain_last=1):   # retain_last must be 1 or more
    names = list(history)
    newest = names[-retain_last:]
    kept = [s for s in names if history[s][0] >= cutoff or s in newest]  # Rule A
    gone = [s for s in names if s not in kept]
    deleted = files_of(history, gone) - files_of(history, kept)          # Rule B
    return kept, sorted(deleted)

print(expire(history, "12-19 04:00"))
print(expire(history, "12-23 00:00"))
```

Output:

```text
(['S4', 'S5', 'S6'], [])
(['S6'], ['f1', 'f2', 'f3', 'f4', 'f5'])
```

### Faded Example

Table `shop.clicks` has this history:

| Snapshot | Committed | Operation | Files |
| --- | --- | --- | --- |
| T1 | Dec 1 | append | a, b, c |
| T2 | Dec 8 | append | a, b, c, d, e |
| T3 | Dec 14 | compaction | h |
| T4 | Dec 21 | append | h, i |

You run expiry with `older_than` = Dec 16 and `retain_last => 2`.

> [!question] Fill in the missing steps  
> **Step 1 (done for you).** Snapshots committed before Dec 16: T1, T2, T3.
>
> **Step 2.** The newest 2 snapshots are ______. So the kept snapshots are ______ and the expired ones are ______.
>
> **Step 3.** files(expired) = ______. files(kept) = ______. Deleted = ______.
>
> **Step 4.** Which of these still work, and why?
>
> - `TIMESTAMP AS OF` Dec 18
> - `TIMESTAMP AS OF` Dec 10
> - `VERSION AS OF` T1

> [!check]- Answer & Why  
> **Step 2.** The newest two are T3 and T4. Kept: T3, T4. Expired: T1, T2. T3 is older than the cutoff but survives because `retain_last` protects it.
>
> **Step 3.** files(expired) = {a, b, c, d, e}. files(kept) = {h, i}. Deleted = {a, b, c, d, e}. The compaction at T3 meant no kept snapshot needed the small files.
>
> **Step 4.**
>
> - Dec 18 **works**: T3 was current then, and T3 was kept.
> - Dec 10 **fails**: T2 was current then, and T2 was expired.
> - T1 **fails**: its snapshot no longer exists.
>
> The rows from a to e are still in the table, inside h. What you lost is the table's earlier *states*.

### Boundary Conditions & Failure Modes

#### The window is measured from commit time

"Expire snapshots older than 5 days" does **not** promise that every instant in the last 5 days is queryable.

In the worked example, S3 was committed on Dec 15 and stayed current until Dec 20. With a cutoff of Dec 19 04:00, S3 was expired, so a query for Dec 19 12:00 fails.

**Rule:** to read the table at instant $t$, the cutoff must be no later than the **commit time of the snapshot that was current at** $t$.

This refutes "time travel can reach any past state": it reaches only states whose snapshot and files still exist. Iceberg can also pin a snapshot under a name (a "tag" or "branch"), which protects it from expiry. This unit uses neither.

#### Compaction can collide with other writers

Compaction is an ordinary commit under optimistic concurrency (ch07.it03), so it can lose a conflict check.

| Time | Compaction job | Another writer |
| --- | --- | --- |
| 02:00 | Starts reading f1 to f5 |  |
| 02:01 | Writing g1 | Merge-on-read `DELETE` commits, marking the row in f2 |
| 02:04 | Tries to commit, **conflict** |  |

Committing g1 would bring the deleted row back, since g1 was built without knowing about the delete. The job must redo the affected work.

| Concurrent operation | Outcome |
| --- | --- |
| Append of a new file | No clash over files; compaction can retry its commit and succeed |
| `DELETE`, `UPDATE`, `MERGE` touching the files being rewritten | One side fails its conflict check; if compaction commits first, the other writer can be the loser |

**Reduce the risk:** compact partitions that are no longer being updated (the `where` argument selects them). For large jobs, the `partial-progress.enabled` option lets finished file groups commit before the whole rewrite ends. [iceberg.apache.org](https://iceberg.apache.org/docs/1.9.1/spark-procedures)

#### Orphan cleanup can destroy an in-progress write

A file written but not yet committed looks exactly like an orphan. The default age limit is 3 days. Iceberg's documentation warns that a window shorter than your longest write might corrupt the table. [iceberg.apache.org](https://iceberg.apache.org/docs/1.9.1/spark-procedures)[iceberg.apache.org](https://iceberg.apache.org/docs/1.4.0/maintenance)

#### Rollback is not a selective undo

- Rolling back removes **every** later change from the current table, including good commits made after the bad one.
- Rollback does not rewind a Kafka consumer's committed offsets. You must replay the lost events yourself, while the topic still retains them.

#### Other limits

- **Compaction alone frees no space.** Space returns only after expiry.
- **Delete files may not trigger a rewrite.** By default, the number of deletes against a file effectively never qualifies it (the `delete-file-threshold` setting). [iceberg.apache.org](https://iceberg.apache.org/docs/1.9.1/spark-procedures)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> It is Dec 24 04:00. Table `shop.payments` has this history:
>
| Snapshot | Committed | Operation | Files |
| --- | --- | --- | --- |
| P1 | Dec 17 08:00 | append | m1, m2, m3 |
| P2 | Dec 19 08:00 | append | m1, m2, m3, m4 |
| P3 | Dec 21 08:00 | append | m1, m2, m3, m4, m5 |
| P4 | Dec 22 03:00 | compaction | k |
| P5 | Dec 24 02:00 | append | k, n |
>
> Requirements:
>
> - The report that read the table as of **Dec 20 00:00** must be reproducible until Dec 27.
> - A bad append must be reversible for **48 hours**.
>
> A teammate proposes `older_than` = Dec 22 04:00 (48 hours ago) with `retain_last => 1`.
>
> 1. Which snapshots survive, and which files are deleted?
> 2. Are both requirements met? Explain each.
> 3. Give a corrected cutoff and say what it deletes today.

> [!check]- Answer & Why  
> **1.** Only **P5** survives. P4 was committed at 03:00, one hour before the cutoff. Deleted: **m1, m2, m3, m4, m5**. File k stays because P5 uses it.
>
> **2. Neither is met.**
>
> - The report needs P2, which was current on Dec 20 00:00. P2 is gone.
> - P5 is only 2 hours old, but reversing it means returning to P4, which is gone. The snapshot you roll back **to** must survive, however new the bad commit is.
>
> **3.** The report needs P2 (committed Dec 19 08:00). The 48-hour requirement needs P4. Protect the older one: `older_than` = **Dec 19 08:00** or earlier, but after Dec 17 08:00 if you want P1 expired.
>
> This keeps P2 to P5 and expires P1. It deletes **nothing today**, because P2 still uses m1, m2 and m3. Storage returns after the report requirement ends on Dec 27 and a later cutoff is run.
>
> Setting `retain_last => 4` would give the same result today, but it counts commits, not time. New commits would push P2 out before Dec 27.

> [!question] Transfer: a new situation  
> A customer asks for their data to be erased from `shop.customers`, a merge-on-read table. An engineer runs `DELETE ... WHERE customer_id = 42`, confirms that a normal `SELECT` returns no rows, and reports "erased."
>
> Is that true? If not, describe the maintenance needed and what it costs.

> [!check]- Answer & Why  
> **Not true.** The delete file only tells readers to skip the row. The row is still inside the old data file, and earlier snapshots can still show it through time travel.
>
> 1. **Rewrite the affected files** so the new files leave the row out. A small number of deletes does not trigger this by default:
>
>    
>
   ```sql
   CALL lake.system.rewrite_data_files(
     table   => 'shop.customers',
     options => map('delete-file-threshold', '1')
   );
   ```
> 2. **Expire every snapshot that still uses the old files:** set `older_than` just after that rewrite's commit, with `retain_last => 1`. Run it after any later commit or with a cutoff that leaves no pre-rewrite snapshot.
> 3. **Check for leftovers:** orphan files from failed writes, pinned tags or branches, older object versions kept by the storage service, and upstream copies such as a Kafka topic that could be replayed back into the table.
>
> **Cost:** you give up time travel and rollback to every state before the cutoff, for all customers, not only customer 42.
>
> **Why:** a logical delete changes what the *current* table shows. Physical removal needs both a rewrite (so a new file lacks the row) and expiry (so the old file can be deleted).

### Retention Anchors

**Decision triggers**

| You notice | Do this |
| --- | --- |
| Many small files slowing reads | Compact |
| Storage growing from old versions | Expire snapshots |
| Files that failed writes left behind | Orphan cleanup, dry run first |
| A bad commit | Roll back, then check offsets and later good commits |
| A past state you must reproduce | Set the cutoff from that snapshot's commit time |

**Invariants**

- A file is deletable only when no kept snapshot uses it.
- Compaction keeps the rows and changes the files.
- Expiry trades history and rollback for storage.

**Common traps**

- Thinking table compaction keeps only the latest value per key.
- Thinking a 5-day cutoff covers every instant in the last 5 days.
- Expecting compaction by itself to shrink storage.
- Running compaction against partitions that are being updated.
- Using a short orphan age while writes are still running.
