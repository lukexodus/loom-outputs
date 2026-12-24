## Row-Level Changes: Copy-on-Write and Merge-on-Read

### Advance Organizer

You already know that a lakehouse table is a set of files in storage plus metadata saying which files count. A **snapshot** is that list of files as of one commit. A writer creates new files first, then swaps the catalog pointer to publish a new snapshot.

This unit answers the next question: **how do you change one row when the files cannot be edited?**

| Strategy | In one line |
| --- | --- |
| **Copy-on-write (CoW)** | Write a new copy of every affected data file, with the change applied. |
| **Merge-on-read (MoR)** | Keep the old file, record which rows in it are dead, and write any new row versions separately. Readers combine them. |

The choice decides where you pay: when writing or when reading.

> [!question] Entry Prediction  
> A table has 3,000,000 orders in three Parquet files (a columnar file format) of 100 MB each. You change the status of **one** order. Roughly how much data gets written into new files?  
> (a) about 100 bytes, the size of the row  
> (b) about 100 MB  
> (c) about 300 MB
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> It depends on the strategy. Under copy-on-write it is **(b)**, because the whole file holding the row is written again. Under merge-on-read it is a few kilobytes, which is closest to (a) but still involves new files. It is not (c), because files without the row are reused as they are.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one refund

The numbers below are round, illustrative figures. Each file holds 1,000,000 rows sorted by `order_id`.

| File | `order_id` range | Size |
| --- | --- | --- |
| F1 | 1 to 1,000,000 | 100 MB |
| F2 | 1,000,001 to 2,000,000 | 100 MB |
| F3 | 2,000,001 to 3,000,000 | 100 MB |

```sql
UPDATE orders SET status = 'refunded' WHERE order_id = 1500042;
```

**Step 1, common to both: find the row.** The metadata stores each file's minimum and maximum `order_id`. F1 and F3 cannot contain 1,500,042, so they are skipped. This is the data skipping you used for queries, now helping a write.

**Step 2a, copy-on-write:**

1. Read all of F2 (100 MB). Every column of every row is needed, because all of it must be written again.
2. Write `F2'`: 999,999 unchanged rows plus 1 changed row (about 100 MB).
3. Write metadata saying the table is now F1, `F2'`, F3.
4. Swap the catalog pointer.

**Step 2b, merge-on-read:**

1. Read enough of F2 to locate the row and fetch its other column values. Its **position** (row number in the file, counting from 0) is $1{,}500{,}042 - 1{,}000{,}001 = 500{,}041$.
2. Write a **delete file** D1 containing one entry: "in F2, ignore position 500,041."
3. Write a new data file F4 containing the one updated row.
4. Write metadata listing F1, F2, F3, F4 and D1, then swap the pointer.

An update under merge-on-read is therefore **a delete of the old version plus an insert of the new one**.

#### Representational: what each snapshot points to

Copy-on-write:

```mermaid
flowchart LR
  S1["Snapshot S1 (old)"] --> F1["F1"]
  S1 --> F2["F2 (order 1500042 = paid)"]
  S1 --> F3["F3"]
  S2["Snapshot S2 (new)"] --> F1
  S2 --> F2N["F2' (order 1500042 = refunded)"]
  S2 --> F3
```

Merge-on-read:

```mermaid
flowchart LR
  S1["Snapshot S1 (old)"] --> F1["F1"]
  S1 --> F2["F2 (unchanged)"]
  S1 --> F3["F3"]
  S2["Snapshot S2 (new)"] --> F1
  S2 --> F2
  S2 --> F3
  S2 --> F4["F4 (new row version)"]
  S2 --> D1["D1 (delete file)"]
  D1 -. "hides position 500041" .-> F2
```

| For this one update | Copy-on-write | Merge-on-read |
| --- | --- | --- |
| New data and delete files | `F2'` (100 MB) | D1 and F4 (a few KB each) |
| A later full read opens | F1, `F2'`, F3 | F1, F2, F3, F4, D1 |
| Extra work for readers | None | Drop the hidden position |

Writing 100 MB to change about 100 bytes is a **write amplification** (bytes written divided by bytes logically changed) of roughly 1,000,000.

#### Run it yourself

This model uses tiny files. Save it as `cow_vs_mor.py` and run `python3 cow_vs_mor.py`. Before running, predict which files each strategy writes.

```python
# Each file is a tuple: Python cannot edit a tuple in place (like a stored object).
files = {
    "F1": ((1, "paid"), (2, "paid"), (3, "paid")),
    "F2": ((4, "paid"), (5, "paid"), (6, "paid")),
    "F3": ((7, "paid"), (8, "paid"), (9, "paid")),
}
s1 = {"data": ["F1", "F2", "F3"], "deletes": []}

def find(order_id):
    for name in s1["data"]:
        for position, row in enumerate(files[name]):
            if row[0] == order_id:
                return name, position

def copy_on_write(order_id, status):
    name, _ = find(order_id)
    files["F2_new"] = tuple((i, status if i == order_id else s) for i, s in files[name])
    data = ["F2_new" if n == name else n for n in s1["data"]]
    return {"data": data, "deletes": []}, ["F2_new"]

def merge_on_read(order_id, status):
    files["D1"] = (find(order_id),)           # (file name, row position)
    files["F4"] = ((order_id, status),)       # new version of the row
    return {"data": s1["data"] + ["F4"], "deletes": ["D1"]}, ["D1", "F4"]

def read(snapshot):
    hidden = {entry for d in snapshot["deletes"] for entry in files[d]}
    return [row for name in snapshot["data"]
            for position, row in enumerate(files[name])
            if (name, position) not in hidden]

for label, change in [("copy-on-write", copy_on_write), ("merge-on-read", merge_on_read)]:
    s2, written = change(5, "refunded")
    print(label)
    print("  written:", written, "entries:", sum(len(files[f]) for f in written))
    print("  full read opens:", s2["data"] + s2["deletes"])
    print("  order 5:", [r for r in read(s2) if r[0] == 5], "rows:", len(read(s2)))
print("old snapshot s1 still sees:", [r for r in read(s1) if r[0] == 5])
```

Output:

```text
copy-on-write
  written: ['F2_new'] entries: 3
  full read opens: ['F1', 'F2_new', 'F3']
  order 5: [(5, 'refunded')] rows: 9
merge-on-read
  written: ['D1', 'F4'] entries: 2
  full read opens: ['F1', 'F2', 'F3', 'F4', 'D1']
  order 5: [(5, 'refunded')] rows: 9
old snapshot s1 still sees: [(5, 'paid')]
```

Both strategies give the same answer. The last line shows that the old value is still there.

#### Abstract: the invariant

$$
\text{visible rows}(S) = \text{rows in data files of } S \;-\; \text{rows marked dead by delete files of } S
$$

Copy-on-write applies the subtraction **once, at write time**, so it needs no delete files. Merge-on-read stores the subtraction and applies it **on every read**, until someone rewrites the files.

---

### First-Principles Mechanism & Misconceptions

#### How Iceberg names this

Apache Iceberg has separate table properties for `DELETE`, `UPDATE` and `MERGE`: `write.delete.mode`, `write.update.mode` and `write.merge.mode`. Each defaults to copy-on-write, and merge-on-read needs format version 2 or above. Your engine (for example Spark) does the writing, so check which modes it supports. [iceberg.apache.org](https://iceberg.apache.org/docs/latest/configuration/)

Delete information comes in these forms:

| Form | What it says | Write cost | Read cost |
| --- | --- | --- | --- |
| **Position delete file** (v2) | "Row 500,041 of F2 is dead" | Must find the row first | Skip listed positions |
| **Deletion vector** (v3) | Same, as a bitmap: one on/off switch per row position of one data file | Must find the row first | Check the switches |
| **Equality delete file** (v2, v3) | "Any older row with `order_id = 1500042` is dead" | No search needed | Compare candidate rows against the values |

New position delete files can be created only in v2 tables; v3 uses deletion vectors instead. Equality deletes suit some streaming writers because writing them is so cheap, and readers pay for it. [incubator.apache.org](https://iceberg.incubator.apache.org/spec/)[iceberg.apache.org](https://iceberg.apache.org/spec/?h=speci)

#### Misconception 1: "An update edits the Parquet file in place"

**Predict:** `status` changes from `paid` to `refunded`. Can the engine just overwrite those bytes?

**Refute:** No, for three reasons.

- Stored objects are immutable: you replace a whole object or leave it alone.
- Parquet packs column values into compressed blocks and records their locations and statistics in the file. A new value can change a block's size and contents.
- Older snapshots, and readers still using them, depend on F2 staying exactly as it was.

**Repair:** An update **adds files and changes which files the current snapshot lists**.

#### Misconception 2: "Merge-on-read is better because writes are cheaper"

**Predict:** 200 separate update commits hit rows in F2 during one day. A v2 table uses merge-on-read with no cleanup. What happens to readers?

**Refute:** With one data file and one delete file per commit:

| After 200 commits | Copy-on-write | Merge-on-read |
| --- | --- | --- |
| Data written | $200 \times 100$ MB $= 20$ GB | $200 \times$ about 10 KB $= 2$ MB |
| Files a full read opens | 3 | $3 + 200 + 200 = 403$ |

If opening each extra file costs 20 ms, one after another, each query gains $400 \times 0.02 = 8$ seconds. At 1,000 queries a day, that is 8,000 seconds of added reading. Parallel readers shorten the wait, but the work remains.

**Repair:** Merge-on-read **moves** cost from the writer to every later reader, and the debt grows until files are rewritten. The next unit covers that maintenance.

Deletion vectors reduce the delete-file pile, because a snapshot keeps at most one per data file. They do not remove the small new data files.

#### The lever for copy-on-write: batching

$$
\text{CoW data written per commit} \approx \text{files touched} \times \text{file size}
$$

The number of **files touched** matters far more than the number of rows. If all 200 updates are collected into one commit, F2 is rewritten once: 100 MB instead of 20 GB. The price is that changes become visible later.

#### MERGE into a table

Real pipelines apply a batch of mixed changes, such as change data capture events from Postgres delivered through Kafka. **`MERGE INTO`** is one statement that matches incoming rows (the *source*) against the table (the *target*) on a condition, then updates, deletes or inserts. It extends the upsert by business key that you already know.

```sql
MERGE INTO orders AS t
USING changes AS s
  ON t.order_id = s.order_id
WHEN MATCHED AND s.op = 'd' AND s.version >= t.version THEN DELETE
WHEN MATCHED AND s.op <> 'd' AND s.version > t.version THEN
  UPDATE SET status = s.status, version = s.version
WHEN NOT MATCHED AND s.op <> 'd' THEN
  INSERT (order_id, status, version) VALUES (s.order_id, s.status, s.version)
```

Here `op` is the change type (`c` create, `u` update, `d` delete). `version` is a number that only increases for each newer change, such as a Postgres write-ahead log position. It is safer than wall-clock time because of clock skew.

`MERGE` says **what** should change. The table's mode says **how** files change. The whole statement is published as one commit.

**Rules that keep it correct:**

- **One source row per key.** Deduplicate the batch to the latest change per `order_id`. Two source rows matching one target row is an error.
- **Keys must not be NULL.** NULL never equals NULL, so such a row is inserted again on every run.
- **Rerunning the same batch is safe here.** Updates fail the `>` test, deleted keys match nothing, and inserted keys now match.
- **Replaying an older batch has a limit.** A physically deleted row leaves no version to compare against, so an old create event can bring it back.

#### Faded example

This batch arrives against the original F1, F2, F3:

| `order_id` | `op` | Match result (worked for you) |
| --- | --- | --- |
| 1,500,042 | `u` (newer version) | Matched in F2: update |
| 2,000,007 | `d` (newer version) | Matched in F3: delete |
| 3,000,001 | `c` | No match: insert |

> [!question] Complete the plan
>
> 1. Under copy-on-write, which old files are rewritten, and about how much data is written?
> 2. Under merge-on-read with position deletes, what goes into the delete information, and what goes into new data files?

> [!check]- Answer & Why
>
> 1. F2 and F3 are rewritten, about 200 MB, plus the one inserted row. F1 is untouched because it holds no affected row. The engine may pack output rows into files differently, but all surviving rows of F2 and F3 are written again.
> 2. Two dead positions: F2 position 500,041, and F3 position $2{,}000{,}007 - 2{,}000{,}001 = 6$. New data holds two rows: the new version of 1,500,042 and the inserted 3,000,001. The deleted order gets **no** new row, because a delete has no new version.

#### Boundary: deleted does not mean erased

Suppose a customer asks you to erase their data and you run `DELETE`.

| After the commit | Copy-on-write | Merge-on-read |
| --- | --- | --- |
| Current query shows the row? | No | No |
| Row is inside a file the **current** snapshot uses? | No | **Yes**, only hidden |
| Row is still in storage? | **Yes**, in the old file | **Yes** |

Physical erasure needs all of these:

1. A rewritten data file without the row. Copy-on-write already did this. Merge-on-read has not.
2. Removal of every retained snapshot that lists the old file.
3. Physical deletion of the old file.

You must also check other copies: Kafka topics, backups, object-storage version history, and equality delete files, which can contain the identifying value itself. The next unit teaches the snapshot and file cleanup.

#### When the two commits collide

Both strategies publish with optimistic concurrency. If two writers both try to replace F2, the second fails its conflict check and must redo its work against the new F2. Copy-on-write makes that redo expensive when many writers touch the same files.

---

### Contrasting Cases

| Workload | What changes | Reads | Choice and reason |
| --- | --- | --- | --- |
| **A.** Nightly correction of many rows, concentrated in a few recent files | Once a day, clustered | Heavy dashboards | **CoW.** One rewrite a day buys clean reads all day. |
| **B.** Order changes every minute, scattered across 1,000 files | Frequent, scattered | Occasional | **MoR**, with scheduled file rewrites. CoW could rewrite many large files every minute. |
| **C.** Clickstream that only appends | No existing rows | Any | **Non-example.** There is nothing to update or delete, so these modes do not affect it. |
| **D.** Remove one entire day from a table partitioned by day | Whole files | Any | **Non-example.** Iceberg can drop those files from the snapshot through metadata alone: no rewrite and no delete file. |

A and B differ in **write frequency, how scattered the changes are, and how often the data is read**. Row count alone does not decide it.

---

### Exit Check (Unassisted Production)

Answer each before opening its key.

> [!question] 1. Mechanism recall  
> A table has 10 data files of 200 MB. A `DELETE` removes 3 rows located in 2 of those files. For each strategy, what is written, and which data files does a later full read open?

> [!check]- Answer & Why  
> **CoW:** two new data files holding the survivors, just under 400 MB in total. A full read opens the 8 untouched files and the 2 replacements.
>
> **MoR:** delete information for 3 positions (one or two small files, or two deletion vectors in v3). **No new data file**, because a delete creates no new row version. A full read opens all 10 original data files and applies the delete information.
>
> Both also write new metadata and swap the catalog pointer.

> [!question] 2. Discrimination  
> A teammate says: "Our job updates only 1,000 rows per commit, so copy-on-write is cheap." The table has 1,000 files of 100 MB, and the rows are spread one per file. Evaluate the claim.

> [!check]- Answer & Why  
> It is wrong. Cost follows files touched: $1{,}000 \times 100$ MB $= 100$ GB rewritten per commit, which is the whole table. The same 1,000 rows clustered in one file would cost 100 MB. Options are merge-on-read, fewer and larger batches, or a layout that clusters rows that change together.

> [!question] 3. Debug a pipeline  
> A retried or later batch produces two rows for some orders. The statement uses `ON t.order_id = s.order_id AND t.status = s.status`, with `WHEN NOT MATCHED THEN INSERT`. The source has one row per order. What is the bug?

> [!check]- Answer & Why  
> `status` is a value that changes, not part of the row's identity. When an order goes from `paid` to `refunded`, the condition finds no match, so the new version is **inserted beside** the old one. Match on the business key `order_id` alone, and put change tests in the `WHEN` clauses. An atomic commit does not protect you from wrong matching logic.

> [!question] 4. Novel transfer  
> A team uses merge-on-read. After an erasure request they run `DELETE`, see that `SELECT` returns no rows, and close the request. An auditor finds the customer's email in storage. Where can it be, and what was missed?

> [!check]- Answer & Why  
> It is still in the original data file, which the **current** snapshot uses and only filters at read time. Older snapshots list that file too. The team must rewrite the file without the row, remove the snapshots referencing the old file, and physically delete it. They must also check other copies, including any equality delete file containing the email. A query result shows logical visibility, not physical absence.

> [!question] 5. Spiral link: data skipping  
> Under merge-on-read, one commit updates orders 7, 1,500,042 and 2,900,000, writing all three new versions into one file F4. Why might this slow a later query for `order_id = 2500000`, even though F4 does not contain it?

> [!check]- Answer & Why  
> F4's statistics are minimum 7 and maximum 2,900,000. The value 2,500,000 falls inside that range, so the statistics cannot rule F4 out and the reader must consider it. Min/max skipping works well when each file covers a narrow range. Scattered updates create files with wide ranges, in addition to the small-file overhead.

---

### Retention Anchors

**Primitives**

- Data files are immutable, and a snapshot says which files count.
- **CoW:** rewrite affected data files.
- **MoR:** mark old rows dead, write new versions separately, combine at read time.
- **MERGE:** match source to target by key, then update, delete or insert in one commit.

**Causal edges**

- More files touched → more CoW rewriting.
- More uncleaned MoR commits → more work for every reader.
- Larger batches → fewer rewrites, but later visibility.
- Unstable or NULL match keys → unwanted inserts.

**Refuted**

- "Updates edit Parquet in place." They add files.
- "MoR is always better." It defers cost to readers.
- "`DELETE` erases data." It removes the row from the current view. The bytes can remain.
