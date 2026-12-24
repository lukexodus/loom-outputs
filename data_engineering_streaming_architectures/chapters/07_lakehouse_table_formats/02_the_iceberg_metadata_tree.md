## The Iceberg Metadata Tree

*Source note: format behaviour here was checked against the Apache Iceberg table specification. All file names and numbers are invented for teaching.*

### Advance Organizer

**Where you are.** The last unit showed that a folder of files is not a table, because listing a directory cannot make a multi-file change atomic (all or nothing). This unit shows the structure Apache Iceberg uses in place of the listing.

**Two refreshers:**

- **Why a folder is not a table:** half-written or leftover files appear in a listing exactly like finished ones.
- **Columnar files and data skipping:** a Parquet file (a columnar data file) stores minimum and maximum values for its row groups, so a reader can skip groups that cannot match.

**The problem solved.** A query engine, such as Spark, must decide *which files to open* before it reads any rows. This step is called **planning**.

**Build order.** We build the tree from the bottom up, because each level is a list of the level below:

1. Manifest (lists data files)
2. Manifest list (lists manifests)
3. Snapshot (one version of the table)
4. Table metadata file (the front door)

> [!question] Entry Prediction  
> A table `orders` received three appends, on December 1, 2 and 3. Its data folder holds `a, b, c, d, e, f, g, x` (all `.parquet`). File `x` was left behind by a job that crashed before committing.
>
> 1. How can the engine know that `x` is not part of the table?
> 2. The third append added `f` and `g`. How many older data files had to be copied to record the new table version?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. The table keeps an **explicit list** of its files. `x` is on no list, so it is never read. Looking at the folder cannot tell you this.
> 2. **Zero.** A new version only needs a new *list* that refers to the old files and the new ones. The old files never change, so they are safe to share.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A manifest is a list of data files

Our table has columns `order_id`, `order_date` and `amount`, and is partitioned by `order_date`. The third append wrote two files, then wrote this small list about them:

**Manifest M3**

| data file | partition (`order_date`) | lowest `amount` | highest `amount` |
| --- | --- | --- | --- |
| `f.parquet` | 2026-12-03 | 15 | 600 |
| `g.parquet` | 2026-12-03 | 700 | 2000 |

A **manifest** is a file that lists data files, one entry per file. Each entry also carries **file-level statistics**: facts about that file, such as its row count and the lower and upper bounds of its columns.

The bounds let you rule files out. For `amount > 650`, file `f` cannot match, because nothing in it exceeds 600.

> [!question] Checkpoint 1  
> For `amount < 100`, which file in M3 can be skipped? Do you need to open either file to decide?

> [!check]- Answer & Why  
> Skip `g`: its smallest value is at least 700, so no row is below 100. Keep `f`: its range starts at 15. You open neither file to decide, because the bounds are stored in the manifest.

#### Step 2: A manifest list is a list of manifests

Each append in our example wrote one manifest: M1 (December 1), M2 (December 2), M3 (December 3). Something must say which manifests belong together:

**Manifest list for the third version**

| manifest | files in it | lowest `order_date` | highest `order_date` |
| --- | --- | --- | --- |
| M1 | 2 | 2026-12-01 | 2026-12-01 |
| M2 | 3 | 2026-12-02 | 2026-12-02 |
| M3 | 2 | 2026-12-03 | 2026-12-03 |

A **manifest list** names the manifests and summarises each one. The summary covers **partition values**, here the date range. It has no `amount` range.

> [!question] Checkpoint 2  
> A query asks for `order_date = '2026-12-01'`. Which manifests must the engine open?

> [!check]- Answer & Why  
> Only M1. The other summaries show that M2 and M3 hold no December 1 files, so their entries are never read. One line in the list rules out a whole group of files.

#### Step 3: A snapshot is one version of the table

A **snapshot** is the state of the table at one moment. In the format described here, each snapshot points to one manifest list.

| snapshot | what the append wrote | its manifest list names | files in the table |
| --- | --- | --- | --- |
| S1 | `a`, `b`, M1, list-S1 | M1 | 2 |
| S2 | `c`, `d`, `e`, M2, list-S2 | M1, M2 | 5 |
| S3 | `f`, `g`, M3, list-S3 | M1, M2, M3 | 7 |

Look at S3. It wrote two data files, one manifest and one manifest list. It **reused** M1 and M2 without rewriting them.

> [!question] Checkpoint 3  
> Is `a.parquet` part of S3? Trace how you know.

> [!check]- Answer & Why  
> Yes. S3 points to list-S3, which names M1, and M1 lists `a`. Membership is found by following references, even though S3 wrote neither `a` nor M1.

#### Step 4: The table metadata file is the front door

The **table metadata file** is a text file that records the table's schema (columns and types), how it is partitioned, its snapshots, and which snapshot is current. Each change to the table writes a new metadata file.

The engine gets the current metadata file's location from a small lookup service called the **catalog**. How a new file safely takes over is the next unit.

```mermaid
flowchart TD
    META["Table metadata file: current = S3"]
    META -. older .-> L1["S1 manifest list"]
    META -. older .-> L2["S2 manifest list"]
    META == current ==> L3["S3 manifest list"]
    L1 --> M1["Manifest M1"]
    L2 --> M1
    L2 --> M2["Manifest M2"]
    L3 --> M1
    L3 --> M2
    L3 --> M3["Manifest M3"]
    M1 --> D1["a, b"]
    M2 --> D2["c, d, e"]
    M3 --> D3["f, g"]
    X["x.parquet: in the folder, on no list"]
```

Several arrows enter M1. That is the sharing.

#### Worked Example: walk the whole tree

```sql
SELECT order_id, amount FROM orders
WHERE order_date = '2026-12-02' AND amount > 500;
```

The `WHERE` condition is called the **predicate**.

| step | read | decision | why |
| --- | --- | --- | --- |
| 1 | metadata file | follow S3 | it is the current version |
| 2 | list-S3 | keep M2; skip M1, M3 | only M2's date range contains December 2 |
| 3 | M2, entry `c` (10 to 450) | skip | highest value 450 is not above 500 |
| 4 | M2, entry `d` (200 to 950) | keep | some values **may** exceed 500 |
| 5 | M2, entry `e` (520 to 1500) | keep | its range is above 500 |

**Result: read `d.parquet` and `e.parquet`.** Planning read three metadata files (metadata file, manifest list, M2) and listed no directory.

"Keep" means "cannot be ruled out". File `d` also holds rows of 500 or less, so the engine still applies the predicate to the rows it reads.

#### Runnable experiment

Save this as `plan.py` and run `python3 plan.py`.

```python
# A miniature of the tree. Real Iceberg files are not Python dictionaries.
current_snapshot = "S3"
snapshot_to_list = {"S1": "list-S1", "S2": "list-S2", "S3": "list-S3"}

# manifest summary: (manifest name, lowest date, highest date)
M1 = ("M1", "2026-12-01", "2026-12-01")
M2 = ("M2", "2026-12-02", "2026-12-02")
M3 = ("M3", "2026-12-03", "2026-12-03")
manifest_lists = {"list-S1": [M1], "list-S2": [M1, M2], "list-S3": [M1, M2, M3]}

# file entry: (file, date, lowest amount, highest amount)
manifests = {
    "M1": [("a", "2026-12-01", 5, 300), ("b", "2026-12-01", 20, 900)],
    "M2": [("c", "2026-12-02", 10, 450), ("d", "2026-12-02", 200, 950),
           ("e", "2026-12-02", 520, 1500)],
    "M3": [("f", "2026-12-03", 15, 600), ("g", "2026-12-03", 700, 2000)],
}

def plan(day, over):
    opened, keep = [], []
    for name, low_day, high_day in manifest_lists[snapshot_to_list[current_snapshot]]:
        if not (low_day <= day <= high_day):
            continue                      # skip the whole manifest
        opened.append(name)
        for path, file_day, low, high in manifests[name]:
            if file_day == day and high > over:
                keep.append(path)
    return opened, keep

print(plan("2026-12-02", 500))
```

Output:

```plaintext
(['M2'], ['d', 'e'])
```

> [!question] Predict, then run  
> What does `plan("2026-12-03", 650)` return?

> [!check]- Answer & Why  
> `(['M3'], ['g'])`. Only M3 covers December 3. Inside it, `f` tops out at 600, which is not above 650, while `g` reaches 2000.

#### Faded Example: late orders arrive

A Kafka consumer delivers late December 2 orders after December 3. Snapshot S4 appends them:

**Manifest M4**

| data file | `order_date` | lowest `amount` | highest `amount` |
| --- | --- | --- | --- |
| `h.parquet` | 2026-12-02 | 30 | 480 |
| `i.parquet` | 2026-12-04 | 100 | 800 |

> [!question] Fill in the walk  
> The query is now `order_date = '2026-12-02' AND amount > 400`.
>
> 1. S4's manifest list names: ______
> 2. M4's date summary is: ______ to ______
> 3. Manifests opened: ______
> 4. Data files read: ______

> [!check]- Answer & Why
>
> 1. M1, M2, M3, M4. The first three are reused.
> 2. December 2 to December 4.
> 3. M2 **and** M4, because December 2 falls inside both ranges. M1 and M3 are skipped.
> 4. `c, d, e, h`. The threshold dropped to 400, so `c` (up to 450) now survives. `h` reaches 480. `i` is the wrong date.
>
> The lesson: a late event belongs to its event date, but it sits in a newer manifest. The tree finds it anyway.

#### The abstract rule

Planning follows references from one chosen snapshot and discards a branch only when its statistics **prove** that no row there can match.

If every value $v$ in a file satisfies $low \le v \le high$:

| predicate | skip when |
| --- | --- |
| `v > t` | $high \le t$ |
| `v < t` | $low \ge t$ |
| `v = t` | $t < low$ or $t > high$ |
| two conditions joined by `AND` | either one rules the file out |
| needed bound is missing | this condition cannot rule it out |

### First-Principles Mechanism & Misconceptions

**Why sharing is safe.** The data files and manifests involved are immutable (never edited in place). A reference to M1 therefore means the same contents in S1 and in S3. The specification says manifests are reused between snapshots so that slowly changing metadata is not rewritten. [iceberg.apache.org](https://iceberg.apache.org/spec/)

**Why skipping is safe.** A bound is a guarantee, though not necessarily an exact minimum or maximum. For example, bounds can be configured to be stored truncated, or not stored at all. A loose bound costs extra reading. A *wrong* bound, one that excludes a value the file really holds, would silently lose rows. [iceberg.apache.org](https://iceberg.apache.org/javadoc/1.4.2/org/apache/iceberg/package-summary.html)

**Removed entries.** A manifest entry can be marked as removed. A scan uses only the live entries. [iceberg.apache.org](https://iceberg.apache.org/spec/)

#### Misconception 1: "The engine lists the table's directory"

> [!question] Predict  
> Someone copies a perfectly valid Parquet file, full of December 2 orders, into the table's data folder. What does the next query return?

> [!check]- Answer & Why  
> **Refute:** the same result as before. The new file's rows do not appear.
>
> **Repair:** Iceberg tracks individual data files instead of directories. A file joins the table only when a committed snapshot reaches it through a manifest. The folder is just storage. [iceberg.apache.org](https://iceberg.apache.org/spec/)

#### Misconception 2: "Each snapshot is a full copy of the data"

> [!question] Predict  
> S1, S2 and S3 contain 2, 5 and 7 files. Are there $2 + 5 + 7 = 14$ data files in storage?

> [!check]- Answer & Why  
> **Refute:** there are 7 files that belong to these snapshots (plus the unrelated leftover `x`).
>
> **Repair:** a snapshot is a set of **references**. The counts overlap. S3 added 2 data files and some new metadata, and pointed at everything else.

#### Boundary conditions

- **Format version.** This three-level picture fits versions 1 to 3. Version 4 was still under development and not formally adopted in the copy of the specification I read. It replaces the manifest list with a root manifest that can also list data files directly. [iceberg.apache.org](https://iceberg.apache.org/spec/)
- **Manifest grouping.** We assume each append adds one manifest. Manifests can also be rewritten to regroup their entries.
- **Skipping depends on layout.** If every manifest spanned December 1 to 3, a date query could skip none of them. It could still skip files inside them.
- **Metadata has a cost.** When $k$ manifests are opened, planning reads $1 + 1 + k$ metadata files. It stays fast only while $k$ and the entries inside those manifests stay small.

### Contrasting Cases

All cases use snapshot S3.

| case | manifests opened | data files read | what it shows |
| --- | --- | --- | --- |
| A: `order_date = '2026-12-02'` | M2 | `c, d, e` | the manifest list does the work |
| B: `amount > 1000` | M1, M2, M3 | `e, g` | no `amount` summary in the list, so only file bounds help |
| C: `amount > 0` | M1, M2, M3 | all seven | statistics cannot help a condition every file may satisfy |
| **Non-example:** read every file in the folder | none | `a` to `g` **and `x`** | includes a file that was never committed |

> [!question] Why do A and B differ so much?  
> Explain using what each level summarises.

> [!check]- Answer & Why  
> The manifest list summarises partition values (`order_date`), so A discards two manifests without opening them. `amount` is not a partition column, so B must open every manifest and compare file bounds. B still reads only two data files.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Name the path from the catalog to a data file. State what each level contributes.

> [!check]- Answer & Why  
> Catalog gives the current metadata file's location → **metadata file** identifies the current snapshot → **snapshot** points to its manifest list → **manifest list** names manifests with partition summaries → **manifests** list data files with statistics → **data files** hold the rows.
>
> Each level lets the engine find, or rule out, things in the level below.

> [!question] 2. Discrimination  
> The query is `amount > 10`. Read or skip?
>
> - P: in the folder, listed in no manifest
> - Q: listed, but its entry is marked removed in the current snapshot
> - R: live, bounds 0 to 10
> - S: live, no bounds recorded for `amount`

> [!check]- Answer & Why
>
> - **P skip:** it is not part of the table.
> - **Q skip:** only live entries are scanned.
> - **R skip:** every value is at most 10, and the query needs more than 10.
> - **S read:** a missing bound proves nothing.

> [!question] 3. Novel transfer: walk a new tree  
> A table `readings` is partitioned by `site`. The query is `site = 'B' AND temp < 0`.
>
> Current manifest list: P covers sites A to A. Q covers A to C. R covers C to D.
>
| Q's files | site | `temp` bounds |
| --- | --- | --- |
| q1 | A | -5 to 10 |
| q2 | B | 2 to 30 |
| q3 | B | -8 to 4 |
| q4 | C | -3 to 9 |
| q5 | B | not recorded |
>
> The folder also holds `z.parquet`, listed nowhere, with site B readings of -20. List the manifests opened and the files read.

> [!check]- Answer & Why  
> **Opened: Q only.** B is outside A to A and outside C to D.
>
> **Read: q3 and q5.**
>
> - q1 and q4 are the wrong site.
> - q2 cannot go below 2.
> - q3 may hold negative values.
> - q5 has no bounds, so it cannot be ruled out on temperature.
> - `z` is not in the table, however relevant its rows look.

> [!question] 4. Novel transfer: when planning slows  
> A Kafka consumer appends once a minute for 24 hours. Each append writes one data file and one new manifest, and nothing is ever regrouped. The table started empty.
>
> A query filters only on `amount`, which is not a partition column. How many metadata files does planning read? How many would it read if the same entries were grouped 60 per manifest?

> [!check]- Answer & Why  
> There are $24 \times 60 = 1440$ appends. The query cannot skip manifests, so it reads $1 + 1 + 1440 = 1442$ metadata files.
>
> Grouped, there are $1440 / 60 = 24$ manifests, giving $1 + 1 + 24 = 26$ metadata files.
>
> The data files are identical in both cases. Only the organisation of the metadata changed.

> [!question] 5. Spiral link  
> (a) How do file-level statistics relate to Parquet row-group statistics?  
> (b) Why does the small-files trap still apply to an Iceberg table?

> [!check]- Answer & Why  
> (a) It is the same skipping idea at a higher level. Bounds in the manifest can rule out a whole file **before it is opened**. Row-group statistics then rule out parts of a file that survived.
>
> (b) Each data file still needs a manifest entry to be tracked, and still has to be opened if it survives pruning. Many tiny files mean more entries to check and more files to open. Iceberg removes the dependence on directory listing, but not the cost of having many files.

### Retention Anchors

**Primitives**

- **Metadata file:** the table's definition, its snapshots, and which one is current.
- **Snapshot:** one version of the table.
- **Manifest list:** the manifests of one snapshot, with partition summaries.
- **Manifest:** data files, with per-file statistics.

**Causal edges**

- Explicit file lists → leftover files in the folder are ignored.
- Immutable files → snapshots can safely share them.
- Guaranteed bounds → branches can be skipped without opening them.
- More manifests and entries to examine → more planning work.

**Refuted**

- ~~The engine finds files by listing the directory.~~ It follows references.
- ~~Each snapshot copies the data.~~ It reuses unchanged files.

**Carry forward:** every change writes a new metadata file. What happens when two writers each try to make theirs current?
