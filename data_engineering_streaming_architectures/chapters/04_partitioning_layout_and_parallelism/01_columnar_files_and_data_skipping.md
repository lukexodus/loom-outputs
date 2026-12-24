## Columnar Files and Data Skipping

### Advance Organizer

A nightly job often needs one day's sales totals out of a file holding years of sales, with dozens of columns. Reading every byte to use a tiny share of them wastes time and money. This unit shows how a file can be arranged so that a reader can safely **not read** most of it, and when that fails.

**Refreshers**

- **Serialization and appends:** data on disk is a sequence of bytes, and adding to the end of a file is simple, while changing bytes in the middle is awkward.
- **Filtering and aggregating:** `WHERE` keeps matching rows, and `SUM` combines them into one number.
- **A batch job:** each run processes the data for one stated time interval, such as yesterday.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Parquet | A widely used file format for tables that stores values column by column |
| Engine | The program that runs your query (here **Polars**, a Python table library) |
| Metadata | Data that describes other data, such as "the smallest day in this block is 5" |
| Decode | Turn stored bytes back into usable values (the reverse of serialization) |
| Predicate | A true-or-false condition on a row, such as `day = 5` |

---

> [!question] Entry Prediction  
> Here is a table of 12 orders, or $12 \times 4 = 48$ values.
>
| order_id | day | country | amount |
| --- | --- | --- | --- |
| 101 | 1 | JP | 20 |
| 102 | 1 | PH | 35 |
| 103 | 2 | US | 50 |
| 104 | 2 | PH | 15 |
| 105 | 3 | JP | 40 |
| 106 | 3 | US | 25 |
| 107 | 4 | US | 60 |
| 108 | 4 | JP | 10 |
| 109 | 5 | PH | 30 |
| 110 | 5 | JP | 45 |
| 111 | 6 | US | 55 |
| 112 | 6 | PH | 70 |
>
> The file is cut into 3 blocks of 4 rows. Inside a block, each column is stored separately, and the file records each column's smallest and largest value.
>
> How many of the 48 values must be decoded to total `amount` where `day = 5`? How many where `country = 'PH'`? Write down both numbers.

> [!check]- Answer & Why  
> **`day = 5`: 8 values.** Only the third block can contain day 5, and only the `day` and `amount` columns are needed: $2 \times 4 = 8$.
>
> **`country = 'PH'`: 24 values.** Every block has country codes running from `JP` to `US`, and `PH` falls inside that range. So no block can be ruled out: 2 columns $\times$ 12 rows $= 24$.
>
> Same table, same kind of query, three times the work. The rest of the unit explains why.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two ways to line up the same values

A file is one long line of bytes, so a table must be flattened into some order. Here are the first four orders (real files use binary bytes, not commas):

```text
Row layout (one whole record after another):
101,1,JP,20 | 102,1,PH,35 | 103,2,US,50 | 104,2,PH,15

Columnar layout (one whole column after another):
101,102,103,104 | 1,1,2,2 | JP,PH,US,PH | 20,35,50,15
```

To total `amount`, the row layout makes you walk past every ID, day and country. The columnar layout keeps the four amounts side by side, so you can jump to them.

A CSV text file uses a row layout. So does a Postgres table, which keeps the fields of each row together in fixed-size blocks called pages.

#### Step 2: How Parquet arranges a file

Parquet does not store one column for the whole table in one piece. It first cuts the rows into **row groups** (horizontal blocks). Inside each row group, every column gets its own contiguous piece, called a **column chunk**. At the end of the file sits the **footer**: metadata listing where each chunk is, plus its **min** (smallest value), **max** (largest value) and count of NULLs.

**Orders file layout (svg_diagram): shaded chunks are the only ones read for `day = 5`**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-label="Three row groups, each with four column chunks, followed by a footer. Only the day and amount chunks of row group 2 are shaded.">  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="185" y="28" font-weight="bold">order_id</text><text x="305" y="28" font-weight="bold">day</text><text x="425" y="28" font-weight="bold">country</text><text x="545" y="28" font-weight="bold">amount</text>  
<text x="66" y="65">row group 0</text><text x="66" y="115">row group 1</text><text x="66" y="165">row group 2</text>  
<g fill="`#eeeeee`" stroke="`#555555`">  
<rect x="130" y="40" width="110" height="42" /><rect x="250" y="40" width="110" height="42" /><rect x="370" y="40" width="110" height="42" /><rect x="490" y="40" width="110" height="42" />  
<rect x="130" y="90" width="110" height="42" /><rect x="250" y="90" width="110" height="42" /><rect x="370" y="90" width="110" height="42" /><rect x="490" y="90" width="110" height="42" />  
<rect x="130" y="140" width="110" height="42" /><rect x="370" y="140" width="110" height="42" />  
</g>  
<g fill="`#ffd166`" stroke="`#111111`" stroke-width="3">  
<rect x="250" y="140" width="110" height="42" /><rect x="490" y="140" width="110" height="42" />  
</g>  
<text x="185" y="66">101 … 104</text><text x="305" y="66">1 1 2 2</text><text x="425" y="66">JP PH US PH</text><text x="545" y="66">20 35 50 15</text>  
<text x="185" y="116">105 … 108</text><text x="305" y="116">3 3 4 4</text><text x="425" y="116">JP US US JP</text><text x="545" y="116">40 25 60 10</text>  
<text x="185" y="166">109 … 112</text><text x="305" y="166">5 5 6 6</text><text x="425" y="166">PH JP US PH</text><text x="545" y="166">30 45 55 70</text>  
<rect x="130" y="200" width="470" height="50" fill="`#cfe8ff`" stroke="`#555555`" />  
<text x="365" y="221" font-weight="bold">Footer (end of file)</text>  
<text x="365" y="240">chunk locations, min, max, NULL count</text>  
</g>  
</svg>

#### Step 3: Worked example, deciding what to read

Query: `SELECT SUM(amount) FROM orders WHERE day = 5`

1. **Which columns?** `amount` is needed for the answer and `day` for the filter. `order_id` and `country` appear nowhere, so skip them. *Why:* their values cannot change the result.
2. **Read the footer.** It gives the `day` range of each row group.
3. **Test each row group.** Could 5 lie between min and max?

| Row group | day min to max | Can contain 5? | Action |
| --- | --- | --- | --- |
| 0 | 1 to 2 | No, 5 is above max | Skip |
| 1 | 3 to 4 | No, 5 is above max | Skip |
| 2 | 5 to 6 | Yes | Read `day` and `amount` |

4. **Filter the rows that were read.** Row group 2 holds days `5,5,6,6`. Keep the two 5s. *Why:* min and max only said the group *might* match, so each row still needs checking.
5. **Aggregate:** $30 + 45 = 75$.

```mermaid
flowchart TD
    Q["Query: columns used and filter"] --> F["Read footer"]
    F --> T{"Could this row group's min-max range match?"}
    T -->|"No, proven"| S["Skip the whole row group"]
    T -->|"Maybe"| R["Read only the needed column chunks"]
    R --> W["Apply the filter to each row"]
    W --> A["Aggregate"]
```

#### Step 4: Check it on a real file

Save this as `orders.py`. It needs `pip install polars pyarrow`.

```python
import polars as pl
import pyarrow.parquet as pq   # used here to look inside the file

orders = pl.DataFrame({
    "order_id": list(range(101, 113)),
    "day":      [1, 1, 2, 2,  3, 3, 4, 4,  5, 5, 6, 6],
    "country":  ["JP","PH","US","PH",  "JP","US","US","JP",  "PH","JP","US","PH"],
    "amount":   [20, 35, 50, 15,  40, 25, 60, 10,  30, 45, 55, 70],
})
orders.write_parquet("orders.parquet", row_group_size=4, statistics=True)

# 1. What the file says about itself (read from the footer)
meta = pq.ParquetFile("orders.parquet").metadata
for g in range(meta.num_row_groups):
    for c in range(meta.num_columns):
        chunk = meta.row_group(g).column(c)
        s = chunk.statistics
        print(g, chunk.path_in_schema, "min", s.min, "max", s.max)

# 2. What Polars intends to do
query = (
    pl.scan_parquet("orders.parquet")
    .filter(pl.col("day") == 5)
    .select(pl.col("amount").sum())
)
print(query.explain())

# 3. Run it
print(query.collect())
```

Run it with extra logging turned on:

```bash
POLARS_VERBOSE=1 python3 orders.py
```

`scan_parquet` builds a **lazy** query: a description that runs only at `.collect()`. Because Polars sees the whole query before reading, it can plan what to leave unread. (`read_parquet(...).filter(...)` would load the table first and filter afterwards.)

`explain()` prints the **query plan**, the engine's list of intended steps:

```text
SELECT [col("amount").sum()]
  simple π 1/1 ["amount"]
    Parquet SCAN [orders.parquet]
    PROJECT 2/4 COLUMNS
    SELECTION: col("day") == 5
    ESTIMATED ROWS: 12
```

Focus on the lines from `Parquet SCAN` downward:

- `PROJECT 2/4 COLUMNS` is **column pushdown**: the file reader is told to fetch only 2 of the 4 columns.
- `SELECTION: col("day") == 5` is **predicate pushdown**: the filter is handed to the file reader, so it can use min and max.
- `ESTIMATED ROWS: 12` is not a count of rows actually read.

The plan does not say how many row groups were skipped. Among the verbose log lines, find this one:

```text
[ParquetFileReader]: Predicate pushdown: reading 1 / 3 row groups
```

These outputs come from Polars 2.2.0. Wording can differ between versions.

#### Step 5: Faded example

> [!question] Complete the trace  
> Query: `SELECT SUM(amount) FROM orders WHERE day >= 4`
>
> 1. Columns needed: ______
> 2. Row group 0 (day 1 to 2): read or skip? ______
> 3. Row group 1 (day 3 to 4): read or skip? ______
> 4. Row group 2 (day 5 to 6): read or skip? ______
> 5. Result: ______

> [!check]- Answer & Why
>
> 1. `day` and `amount`.
> 2. **Skip.** The max is 2, so no row can reach 4.
> 3. **Read.** The max is 4, and `>=` includes 4. It also holds day 3 rows, which the row filter removes.
> 4. **Read.** Every value is at least 5.
> 5. $(60 + 10) + (30 + 45 + 55 + 70) = 270$.
>
> The log reports `reading 2 / 3 row groups`. A row group is read whole (for the needed columns) even if only some of its rows match.

#### Step 6: The general rule

**Columns read** = columns in the output, plus columns used by filtering, grouping or other steps.

**Row groups skipped** = only those where the metadata *proves* that no row can pass.

| Filter | Skip a row group when |
| --- | --- |
| `x = v` | $v < \min$ or $v > \max$ |
| `x > v` | $\max \le v$ |
| `x >= v` | $\max < v$ |
| `x < v` | $\min \ge v$ |
| `x <= v` | $\min > v$ |
| `A AND B` | **either** condition proves no match |
| `A OR B` | **both** conditions prove no match |

NULL means unknown, so a comparison with NULL never passes a `WHERE`. Min and max describe only the non-NULL values, and the NULL count helps with `IS NULL` filters.

---

### First-Principles Mechanism & Misconceptions

#### Why this works

- **Contiguous chunks:** the footer gives each chunk's position, so the reader can jump over unwanted bytes.
- **Similar neighbors:** one column holds one type of value, often with repeats. `1,1,2,2` can be written compactly as "two 1s, two 2s". Fewer bytes are read, but they must be decoded.
- **Summaries prove absence, not presence:** if the max is 4, there is certainly no 5. If the range is `JP` to `US`, there *may or may not* be a `PH`.

#### Why the footer is at the end

The writer knows each chunk's final size, position, min and max only after producing it. Putting the summary last lets the writer move forward through the file without going back to patch the beginning.

The consequence: a file cut off by a crash has no complete footer and cannot be read normally. A safe job writes to a staging location and then makes the finished file visible with an atomic swap.

#### Misconception 1: "Columnar storage is faster for every workload"

> [!question] Predict  
> An app needs (a) all four fields of order 107, then (b) to change its amount from 60 to 65. Is the columnar file a good fit?

> [!check]- Answer & Why  
> **Refute:** No.
>
> - **(a)** The `order_id` ranges narrow the search to row group 1. The reader still has to visit 4 separate chunks and decode them to rebuild one record. A row layout keeps those fields together.
> - **(b)** Parquet files are not edited in place. A changed value can change the chunk's compressed length, which would disturb the positions after it, and the footer's min and max might become wrong. The ordinary approach is to write a **new file** containing all the unchanged rows plus the one change.
>
> **Repair:** columnar layout suits reading *a few columns of many rows*. For finding and changing individual records, use a row-oriented database such as Postgres, which can locate a row by its primary key and write a new version of just that row (and log the change).

#### Misconception 2: "Any filter lets the engine skip most of the file"

> [!question] Predict  
> Row group 1 contains no `PH` orders. Will the filter `country = 'PH'` skip it?

> [!check]- Answer & Why  
> **Refute:** No. The log shows `reading 3 / 3 row groups`. Row group 1 has min `JP` and max `US`, and text is compared alphabetically, so `PH` falls inside. The reader cannot see that `PH` is missing without reading the chunk.
>
> **Repair:** a filter helps only if it lies **outside the ranges** of many row groups. That depends on the filter's value and on how rows were arranged when the file was written.

#### Where skipping breaks down

| Situation | Result on our file |
| --- | --- |
| Every range can match (`country = 'PH'`) | 3 of 3 read |
| Every row really matches (`day >= 1`) | 3 of 3 read |
| Filter value outside all ranges (`day = 7`) | 0 of 3 read |
| Column passed through lowercase conversion, remainder (`day % 2`), or your own Python function | 3 of 3 read in these tests |
| Simple arithmetic (`day * 2 == 10`) | 1 of 3 read in this test |

The last two rows show that engines can reason through some expressions and not others. **Check the log instead of guessing.**

Further limits:

- A file written without min/max statistics gives the reader nothing to test.
- Our tiny file is 3,752 bytes, and most of that is not column data. The savings matter when chunks are large.
- Parquet also has optional finer-grained skipping structures. Their use depends on the writer and engine, and this unit leaves them out.

---

### Contrasting Cases

#### Case A: Same rows, different order

Add this to the script to write the same 12 orders in a mixed order:

```python
mixed = orders[[0,4,8, 1,5,9, 2,6,10, 3,7,11]]
mixed.write_parquet("mixed.parquet", row_group_size=4)
```

| Row group | `orders.parquet` day range | `mixed.parquet` day range |
| --- | --- | --- |
| 0 | 1 to 2 | 1 to 5 |
| 1 | 3 to 4 | 2 to 5 |
| 2 | 5 to 6 | 2 to 6 |
| **Groups read for `day = 5`** | **1 of 3** | **3 of 3** |

Both files return 75. The data and query are identical; only the arrangement changed. Sorting by a commonly filtered column tends to give narrow, separate ranges.

#### Case B: An unsorted column can still help

The filter `amount > 65` reads 1 of 3 groups, although amounts were never sorted. The maxima are 50, 60 and 70, so only the last group can exceed 65.

So "is it sorted?" is a useful clue, but the real test is always **filter against ranges**.

#### Non-example: A plan that looks the same on CSV

Save the data with `orders.write_csv("orders.csv")`, then use `pl.scan_csv` for the same query. The plan still shows:

```text
Csv SCAN [orders.csv]
PROJECT 2/4 COLUMNS
SELECTION: col("day") == 5
```

Polars can avoid keeping unneeded values, but CSV has no column chunks and no footer statistics. The reader still has to go through the file's text to find the fields and rows.

**Debugging lesson:** pushdown in a plan shows what was *requested*. It does not prove that bytes were skipped. Check three things:

1. **Plan:** are the right columns and filter attached to the scan?
2. **Footer:** what are the ranges for the filtered column?
3. **Log:** how many row groups were actually read?

---

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> Why can min/max statistics safely rule a row group out, but never guarantee that it contains a match?

> [!check]- Answer & Why  
> Every non-NULL value lies between min and max, so a value outside that range cannot be present. A value inside the range may be absent, because the two endpoints say nothing about what lies between them. Skipping therefore never loses a matching row, but it may read groups that turn out to have none.

> [!question] 2. Discrimination  
> A `trips` file has 5 columns: `trip_id`, `city`, `fare`, `tip`, `start_day`.
>
| Row group | start_day | city | fare |
| --- | --- | --- | --- |
| 0 | 1 to 10 | Cebu to Manila | 40 to 900 |
| 1 | 11 to 20 | Baguio to Manila | 55 to 300 |
| 2 | 21 to 30 | Cebu to Davao | 35 to 1500 |
>
> (a) For `SELECT city, SUM(fare) ... WHERE start_day > 10 AND fare > 500 GROUP BY city`, which columns and row groups are read?  
> (b) What changes in the row groups if `AND` becomes `OR`?  
> (c) Which row groups are read for `city = 'Iloilo'`?

> [!check]- Answer & Why  
> **(a)** Columns `city`, `fare`, `start_day` (3 of 5). Only **group 2**. Group 0 fails the day condition (max is 10), and group 1 fails the fare condition (max is 300). With `AND`, one proof is enough to skip.
>
> **(b)** **All three** are read. Group 0 may satisfy the fare condition, group 1 satisfies the day condition, and group 2 satisfies the day condition. With `OR`, skipping needs both conditions ruled out.
>
> **(c)** **Groups 0 and 1.** Iloilo falls alphabetically inside both ranges. It comes after Davao, so group 2 is skipped.

> [!question] 3. Novel transfer: debug a slow job  
> A nightly job totals `amount` for `sale_date = 2026-12-23` from a Parquet file holding a year of sales. The plan shows the correct `PROJECT` and `SELECTION`, but the log says `reading 40 / 40 row groups`. The file was written with rows sorted by `customer_id`. Give the likely cause, a fix, how you would verify it, and one cost of the fix.

> [!check]- Answer & Why
>
> - **Likely cause:** sorting by customer scatters dates throughout the file, so each row group's date range probably includes December 23. Confirm by reading the footer's ranges. (Missing date statistics would also produce this log.)
> - **Fix:** rewrite the file sorted by `sale_date`, with statistics on. Write it to staging, then swap it in atomically.
> - **Verify:** compare the footer ranges and the log's row-group count before and after. Also check that the old and new files give the same row count and total.
> - **Cost:** filters on `customer_id` will likely skip much less afterwards, because each row group will then hold a wide spread of customers. The order should favor the most important queries.

> [!question] 4. Choose a layout  
> Which needs a row-oriented store, and which suits Parquet? (i) Users open and edit their own profile thousands of times a minute. (ii) A weekly report averages one column over 100 million past orders.

> [!check]- Answer & Why  
> **(i) Row-oriented database:** each request touches all or most fields of one record and may change it. **(ii) Parquet:** the report reads one column of many rows, so it can leave all other columns unread. Without a filter, it would still read every row group.

> [!question] 5. Spiral link: bytes and durability  
> A teammate wants to open `orders.parquet`, overwrite the bytes for one amount, and save. Explain what is wrong and give a crash-safe alternative.

> [!check]- Answer & Why  
> The amounts are encoded and compressed inside a chunk, so there may be no simple fixed slot to overwrite. The new data may differ in length, and the footer may no longer describe it correctly. A crash during the edit could also damage the only copy.
>
> **Alternative:** read the old file, write a complete new file in staging, flush it durably (`fsync`), validate it, and atomically swap it into place. A crash before the swap leaves the old file intact. To make the swap itself durable on a local Linux filesystem, also `fsync` the containing directory.

---

### Retention Anchors

**Primitives**

- **Row layout:** a record's fields sit together.
- **Columnar layout:** a column's values sit together. In Parquet, this happens inside each row group.
- **Footer statistics:** min, max and NULL count for each column chunk.
- **Column pushdown:** fetch only the columns the query uses.
- **Predicate pushdown:** give the filter to the file reader so it can rule out data early.

**Causal edges**

- Separate column chunks → unused columns can stay unread.
- Filter value outside a range → the row group is proven irrelevant → skip it.
- Rows ordered by the filtered column → narrower, less overlapping ranges → usually more skipping.
- Compressed chunks plus a summary footer → in-place edits are impractical → write a new file.

**Refuted misconceptions**

- ~~Columnar is always faster.~~ It favors reading few columns from many rows, not fetching or updating single records.
- ~~Any filter skips most of a file.~~ Only ranges that prove "no match" allow skipping.
- ~~Pushdown in the plan proves data was skipped.~~ Confirm with the footer and the log.

**One sentence to keep:** *Read only the columns you use, skip only what the statistics rule out, and check the log.*
