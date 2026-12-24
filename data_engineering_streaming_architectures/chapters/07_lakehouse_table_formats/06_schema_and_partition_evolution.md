## Schema and Partition Evolution

### Advance Organizer

You have seen how an Iceberg table commits changes, merges rows and compacts files. This unit asks what happens when the table's **shape** changes after it already holds data: a column gets a new name, or monthly grouping becomes too coarse.

**Refreshers**

- **Metadata tree (ch07.it02):** a catalog pointer leads to a table metadata file, then a snapshot, a manifest list, manifests (lists of files) and finally data files.
- **Schema evolution (ch02.it04):** a schema change is safe only if the readers and writers that depend on the data still work afterwards.
- **Partitioning (ch04.it02):** grouping files by a value lets queries skip groups, but very fine groups create many small files.

**One term to learn first.** A **Parquet file** is a columnar data file. It carries its own short description of the columns it contains.

---

> [!question] Entry Prediction  
> A table `orders` has one data file for January and one for February, grouped by month. You rename `cust_id` to `customer_id`, then switch the grouping to daily.
>
> 1. How many data files are rewritten?
> 2. What does `SELECT customer_id` return for January rows?
> 3. A query asks for 10 February only. Does it read one day of data or the whole month?
>
> Write down all three answers before continuing.

> [!check]- Answer & Why
>
> 1. **None.** Both changes edit the table's description, not its data files.
> 2. **The original customer values.** The table finds the column by a permanent number, not by its name.
> 3. **The whole February file.** That file was written under monthly grouping and keeps that layout.

---

### Intuition to Formalism

#### The starting table

`orders` receives about 10 MB of data per day in January and February. All times in `ordered_at` are UTC.

| Column ID | Column name |
| --- | --- |
| 1 | `order_id` |
| 2 | `cust_id` |
| 3 | `amt` |
| 4 | `ordered_at` |

The **column ID** is a permanent number given to a column when it is created. Each Parquet file records these IDs next to its columns.

The table also declares how to group rows: `month(ordered_at)`. This is a **hidden partition transform**. A *transform* is a function that turns a column value into a group value. It is *hidden* because you never create or query a separate month column.

| You supply | The table derives |
| --- | --- |
| `ordered_at = 2026-02-10 14:05` | partition `2026-02` |

#### Worked example A: rename a column

```sql
ALTER TABLE lake.shop.orders RENAME COLUMN cust_id TO customer_id;
```

**Step 1. What changes?** The table metadata now says that ID 2 is called `customer_id`. No data file has to be rewritten for this. [iceberg.apache.org](https://iceberg.apache.org/docs/1.5.1/evolution)

**Step 2. What is inside the old January file?** It still says "ID 2, named `cust_id`, value `C7`".

**Step 3. What does a query do?** For `SELECT customer_id`, the engine (the program running the query, such as Spark) looks up the name and gets ID 2. It then reads ID 2 from the file and returns `C7`.

**Why it works:** the old name inside the file is never used for matching.

#### Worked example B: change monthly to daily

In March, traffic grows to 500 MB per day. A monthly group would reach about 15 GB, so you change the rule. (These statements need Iceberg's SQL extensions enabled in Spark.)

```sql
ALTER TABLE lake.shop.orders
REPLACE PARTITION FIELD month(ordered_at) WITH day(ordered_at);
```

A **partition spec** is the table's numbered grouping rule. **Partition spec evolution** means adding a new rule while keeping the old ones on record. Spec 0 is monthly and spec 1 is daily.

After the change, two daily files arrive:

| File | Written under | Partition value | Size |
| --- | --- | --- | --- |
| A | spec 0 | `month=2026-01` | 310 MB |
| B | spec 0 | `month=2026-02` | 280 MB |
| C | spec 1 | `day=2026-03-01` | 500 MB |
| D | spec 1 | `day=2026-03-02` | 500 MB |

Now trace three queries. Each filters on `ordered_at`, the real column. Assume each file's minimum and maximum times cover its whole partition.

| Query asks for | Spec 0 test | Spec 1 test | Files read | MB |
| --- | --- | --- | --- | --- |
| 10 Feb | month is `2026-02` | day is `02-10` | B | 280 |
| 2 Mar | month is `2026-03` | day is `03-02` | D | 500 |
| 27 Feb to 2 Mar, inclusive | month is `02` or `03` | day is `02-27` to `03-02` | B, C, D | 1,280 |

**Why:** the engine turns your one time filter into a separate partition test for each spec. Old files get the monthly test and new files get the daily test.

#### The picture

```mermaid
flowchart TD
    CAT["Catalog pointer"] --> META["Table metadata file"]
    META --> SCH["Schema: column ID to name<br/>2 = customer_id"]
    META --> SPEC["Partition specs<br/>0 = month(ordered_at)<br/>1 = day(ordered_at), current"]
    META --> SNAP["Current snapshot and manifest list"]
    SNAP --> M0["Manifest tagged spec 0"]
    SNAP --> M1["Manifest tagged spec 1"]
    M0 --> A["File A: January"]
    M0 --> B["File B: February"]
    M1 --> FC["File C: 1 March"]
    M1 --> FD["File D: 2 March"]
```

#### The general rules

**Rule 1, identity.** A column *is* its ID. Its name is a label stored in table metadata. For file $f$ and column $c$:

$$
\text{value}(f,c)=\begin{cases} f[\text{id}(c)] & \text{if the file contains that ID}\\ \text{a declared default, else NULL} & \text{otherwise}\end{cases}
$$

Declared defaults for old files require Iceberg table format version 3.

**Rule 2, layout.** A file keeps the spec it was written under until something rewrites the file.

**Rule 3, querying.** You filter on the source column. The engine translates that filter once for each spec.

---

### First-Principles Mechanism & Misconceptions

#### Why IDs and not names?

Suppose you drop `amt`, then later add a new column that is also called `amt`, perhaps in a different currency. The new column gets **ID 5**, not ID 3.

> [!question] Predict the output
>
> 
>
```python
old_file = {2: ("cust_id", "C7"), 3: ("amt", 40)}  # ID -> (name in file, value)
schema = {2: "customer_id", 5: "amt"}              # table today: ID -> name

def read_by_id(file, schema):
    return {name: file[i][1] if i in file else None
            for i, name in schema.items()}

def read_by_name(file, schema):
    by_name = dict(file.values())
    return {name: by_name.get(name) for name in schema.values()}

print(read_by_id(old_file, schema))
print(read_by_name(old_file, schema))
```

> [!check]- Answer & Why
>
> 
>
```
{'customer_id': 'C7', 'amt': None}
{'customer_id': None, 'amt': 40}
```
>
> Matching by name fails twice. The renamed column loses its data, and the dropped `amt` values come back under a column that means something else. Matching by ID avoids both, because a newly added column gets a fresh ID and so cannot pick up existing data by mistake. [iceberg.apache.org](https://iceberg.apache.org/docs/1.5.1/evolution)

This is a model of the matching rule only, not of how Iceberg is implemented.

#### Why can two layouts coexist?

Each manifest records which spec its files were written with. The engine therefore knows how to interpret each file's partition value. Queries never name partition values directly, so changing the rule does not force you to change them. [iceberg.apache.org](https://iceberg.apache.org/docs/1.4.0/evolution/)

The spec change itself writes a new metadata file and swaps the catalog pointer. It adds or moves no rows.

#### Misconception 1

> [!question] Predict  
> A teammate says: "Renaming a column in a 40 TB table will take all night, because every file has the old name in it." Do you agree?

> [!check]- Answer & Why  
> **Refute:** no data file is rewritten. The old name stays in old files and does no harm.
>
> **Repair:** "A rename changes the label attached to an ID. Its cost does not grow with the amount of data." Your teammate would be right about a system that matches columns by the names stored in files.

#### Misconception 2

> [!question] Predict  
> After switching to daily partitioning, a teammate expects the query for 10 February to read about 10 MB. What will it read, and why?

> [!check]- Answer & Why  
> **Refute:** it reads all 280 MB of file B at the file-selection stage. Data written under an earlier spec stays as it was.  
> [iceberg.apache.org](https://iceberg.apache.org/docs/1.4.0/evolution/)  
> **Repair:** "A new spec governs new writes. Old files change layout only if I rewrite them." Within file B, row-group statistics may still skip some rows, but that depends on how the rows are ordered. It is not daily partitioning.

#### Boundary conditions

- **You want the new layout for old data.** Run a rewrite (data file compaction). It costs compute, and the replaced files stay in storage until old snapshots expire.

```sql
CALL lake.system.rewrite_data_files(
  table => 'shop.orders', options => map('rewrite-all', 'true'));
```

- **Rewriting is not always a gain.** Splitting January into 31 files of about 10 MB would recreate the small-files trap.
- **Layout follows write time, not order time.** A February order written after the change is stored under spec 1.
- **Days are UTC days here.** An order at 07:00 on 1 April in a UTC+8 zone happened at 23:00 UTC on 31 March, so it belongs to 31 March.
- **Files without column IDs**, such as old Parquet files imported into a table, need an explicit name-to-ID mapping.
- **Type changes are limited** to safe widening, such as a 32-bit integer to a 64-bit integer.

---

### Contrasting Cases

| Case | Data files rewritten? | What old data looks like afterwards |
| --- | --- | --- |
| Rename `cust_id` | No | Same values under the new name |
| Add `coupon` | No | NULL, unless a default applies |
| Drop `amt`, add `amt` again | No | NULL in the new `amt` |
| Month to day | No | Still grouped by month |
| `rewrite_data_files` (not evolution) | **Yes** | Regrouped by the current spec |
| **Non-example:** plain folders such as `month=2026-02/` with readers matching by name | Changing layout or names generally means rewriting data or changing readers | No column IDs or spec history to reconcile old and new |

The first four rows change the *description*. The fifth changes the *data layout*. The last has no table metadata that can do the translation for you.

---

### Faded Example

A table `events` has columns `device_id` (ID 1), `temp` (ID 2) and `seen_at` (ID 3), grouped by `day(seen_at)`. You rename `temp` to `temp_c`, add `humidity` with no default, and switch to `hour(seen_at)`.

| File | Spec | Partition value |
| --- | --- | --- |
| E | 0 (day) | 1 May |
| F | 0 (day) | 2 May |
| G | 1 (hour) | 3 May, 09:00 hour |
| H | 1 (hour) | 3 May, 10:00 hour |

**Step 1 (done for you).** `humidity` gets ID 4, because IDs 1 to 3 are taken.

> [!question] Complete steps 2 to 4  
> 2. File E contains `temp = 21`. What do `temp_c` and `humidity` return for that row?  
> 3. Which files are read for 2 May, 09:00 to 10:00?  
> 4. Which files are read for 3 May, 10:00 to 11:00?

> [!check]- Answer & Why  
> 2. `temp_c = 21`, because ID 2 is unchanged. `humidity` is NULL, because file E has no ID 4.  
> 3. **F.** It was grouped by day, so the whole of 2 May is the smallest unit its partition value can select. G and H belong to other hours.  
> 4. **H.** E and F fail the daily test for 3 May, and G fails the hourly test.

---

### Exit Check

Answer from memory, without scrolling up.

> [!question] 1. Mechanism recall  
> Explain why a rename needs no rewrite, and why a dropped and re-added column does not show its old values.

> [!check]- Answer & Why  
> Files and table metadata are matched by column ID. A rename keeps the ID and changes only the label. A re-added column receives a new ID that old files do not contain, so they return NULL or a declared default.

> [!question] 2. Discrimination  
> Which of these rewrites data files: (a) renaming a column, (b) replacing `month` with `day`, (c) `rewrite_data_files` with `rewrite-all`, (d) adding a column?

> [!check]- Answer & Why  
> **Only (c).** The other three change metadata. (c) reads existing rows and writes new files, which is why it costs compute in proportion to the data rewritten.

> [!question] 3. Novel transfer: is this job still idempotent?  
> After the switch to daily partitioning, a job reloads one day using **dynamic partition overwrite**. This replaces only the existing files that have the same spec and partition value as the new output. It passes the run-twice test on March data. Someone then runs it for 10 February. What happens, and how would you fix it?

> [!check]- Answer & Why  
> **The rows for 10 February are duplicated.** The new output is in spec 1, `day=02-10`. The old rows are in file B, under spec 0, `month=02`. They do not match, so B survives.
>
> The March test missed this because March data was already in spec 1. Spark's documentation warns that dynamic overwrite behaves differently once a table's partitioning changes.  
> [iceberg.apache.org](https://iceberg.apache.org/docs/latest/spark-ddl/)  
> Two possible fixes:
>
> - Use `MERGE` on `order_id`, which Iceberg recommends over insert-overwrite. A plain upsert does not remove target rows that have disappeared from the input, so handle deletions if they can occur.
> - Rewrite February into the daily spec before using the overwrite job on it. [iceberg.apache.org](https://iceberg.apache.org/docs/latest/spark-writes)

> [!question] 4. Spiral link: partitioning (ch04.it02)  
> A 27 February order arrives late and is written on 5 March. Where is it stored, and what does a query for 27 February read?

> [!check]- Answer & Why  
> It is stored under **spec 1, `day=2026-02-27`**, because spec 1 is current at write time. The query reads that new file **and** file B, since either may hold orders from 27 February. One date range can span both layouts.

> [!question] 5. Spiral link: data contracts (ch02.it04)  
> The rename required no rewrite. Does that make it compatible for everyone?

> [!check]- Answer & Why  
> **No.** Stored data stays readable, but a consumer running `SELECT cust_id` against the current table now fails, and a producer that still sends `cust_id` no longer matches the schema. Treat the rename as a breaking contract change: agree it with consumers and producers, and coordinate their updates.

---

### Retention Anchors

**Primitives**

- **Column ID:** the permanent identity of a column.
- **Hidden partition transform:** a rule that derives a file's group from a real column.
- **Partition spec evolution:** a new grouping rule for new writes, with old rules kept on record.

**Causal edges**

- Match by ID → rename without rewriting.
- New ID on re-add → old values stay hidden.
- Spec recorded per manifest → old and new layouts can be queried together.
- Old files keep old specs → old data prunes as coarsely as before.
- Partition spec changes → check every job that overwrites by partition.

**Refuted**

- ~~Renaming a column rewrites every file.~~ It changes a label in metadata.
- ~~A new partition scheme reorganizes old files.~~ Only a rewrite does that.
