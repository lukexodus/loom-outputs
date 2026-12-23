## Lazy Queries and Testable Transforms

### Advance Organizer

**Where you are:** Chapter 7, Unit 68 of 72. You can already build table pipelines with Polars. This unit makes them do less unnecessary work and makes each step testable.

**Three refreshers:**

- **Joins and row counts:** duplicate join keys multiply rows, so check the row count after a join.
- **Text and time columns:** `.str` and `.dt` transform whole columns without a Python loop.
- **Parametrize and fixtures:** one test function can check many cases, and `tmp_path` gives each test a fresh folder.

**The problem:** suppose a file has 40 columns and millions of rows, and your answer needs 3 columns from some of the rows. Loading everything first wastes memory. A script that mixes file reading with calculation is also hard to test.

**New ideas:** (1) `LazyFrame` and `collect`, (2) reading the optimized query plan, (3) frame-equality tests for pure transforms.

| Term | Plain meaning |
| --- | --- |
| **Eager** | Each line does its work immediately (`DataFrame`) |
| **Lazy** | Each line only adds a step to a recipe (`LazyFrame`) |
| **Query plan** | The written list of steps in that recipe |
| **Optimizer** | The part of Polars that rearranges the plan to do less work |
| **Engine** | The part that carries out the plan |
| **Streaming** | Processing data in batches (chunks) instead of all at once |
| **Pruning** | Leaving out rows or columns that the answer doesn't need |
| **Pure transform** | A function whose result depends only on its inputs, and that changes nothing outside itself |

**Setup:** run `python -m pip install polars pytest mypy ruff` in your virtual environment. Outputs here were checked with Polars 2.2.0 and Python 3.12. All files go in one flat folder to keep the focus on queries.

> [!question] Entry Prediction  
> The file `orders.csv` has 5 columns: `order_id, store, status, amount, note`.
>
> 
>
```python
orders = pl.scan_csv("orders.csv")                       # line A
paid = orders.filter(pl.col("status") == "paid")         # line B
report = (paid.group_by("store")
              .agg(pl.col("amount").sum().alias("total"))
              .sort("store"))                            # line C
table = report.collect()                                 # line D
```
>
> Write down your answers before opening the key.
>
> 1. Which line reads the data rows?
> 2. How many of the 5 columns does the engine need from the file?
> 3. Stores first appear as north, south, east. In what order will `table` list them?

> [!check]- Answer & Why
>
> 1. **Line D.** Lines A to C only describe work. `collect()` asks for the result.
> 2. **Three:** `status` to filter, `store` to group, `amount` to sum. Nothing uses `order_id` or `note`.
> 3. **east, north, south**, because line C sorts by `store`. Without that sort, no particular order is promised.

---

### Concrete-to-Abstract Model

#### The grounded case

Save this as `orders.csv`:

```text
order_id,store,status,amount,note
1,north,paid,120,gift
2,south,void,999,
3,north,paid,80,rush
4,east,paid,50,
5,south,paid,200,gift
6,east,void,70,
```

Save this as `pipeline.py`:

```python
"""Total paid revenue per store, built as small lazy stages."""

from pathlib import Path

import polars as pl

SCHEMA = {
    "order_id": pl.Int64,
    "store": pl.String,
    "status": pl.String,
    "amount": pl.Int64,
    "note": pl.String,
}

def scan_orders(path: Path) -> pl.LazyFrame:
    return pl.scan_csv(path, schema=SCHEMA)

def keep_paid(orders: pl.LazyFrame) -> pl.LazyFrame:
    return orders.filter(pl.col("status") == "paid")

def total_per_store(orders: pl.LazyFrame) -> pl.LazyFrame:
    return (
        orders.group_by("store")
        .agg(pl.col("amount").sum().alias("total"))
        .sort("store")
    )

def build_report(path: Path) -> pl.LazyFrame:
    return total_per_store(keep_paid(scan_orders(path)))

if __name__ == "__main__":
    report = build_report(Path("orders.csv"))
    print(report.explain())   # show the plan
    print(report.collect())   # run the plan
```

Every stage takes a `LazyFrame` or a path and returns a `LazyFrame`. Only the caller decides when to `collect()`.

#### Reading the plan

`python pipeline.py` first prints this:

```text
SORT BY [col("store")]
  AGGREGATE[maintain_order: false]
    [col("amount").sum().alias("total")] BY [col("store")]
    FROM
    simple π 2/2 ["store", "amount"]
      Csv SCAN [orders.csv]
      PROJECT 3/5 COLUMNS
      SELECTION: col("status") == "paid"
```

**Read it from the bottom up.** The data source is at the bottom, and the final step is at the top.

| Plan line | Meaning |
| --- | --- |
| `Csv SCAN [orders.csv]` | Read from this file |
| `PROJECT 3/5 COLUMNS` | Keep only 3 of the file's 5 columns (column pruning) |
| `SELECTION: ...` | Keep only matching rows, while scanning (row pruning) |
| `simple π 2/2 [...]` | Pass on just these two columns; `status` has done its job (π means "pick columns") |
| `AGGREGATE ... BY` | Group and sum |
| `maintain_order: false` | Group order is **not** promised |
| `SORT BY` | Put the rows in a defined order |

You wrote `filter` as a separate step. The optimizer moved it **into the scan**. For comparison, `report.explain(optimized=False)` shows your version, with a separate `FILTER` step and `PROJECT */5` (all columns).

#### The structure

```mermaid
flowchart LR
    subgraph W["As you wrote it"]
        direction TB
        A1["Scan: all rows, 5 columns"] --> A2["Filter: paid"]
        A2 --> A3["Group by store and sum"]
        A3 --> A4["Sort by store"]
    end
    subgraph O["As the engine runs it"]
        direction TB
        B1["Scan: paid rows, 3 columns"] --> B2["Drop status"]
        B2 --> B3["Group by store and sum"]
        B3 --> B4["Sort by store"]
    end
    W -->|"optimizer rewrites"| O
```

Trace the table shape, written as (rows, columns):

| After this optimized step | Shape | Why |
| --- | --- | --- |
| Scan with pruning | (4, 3) | 4 paid rows; `store`, `status`, `amount` |
| Drop `status` | (4, 2) | Filtering is finished |
| Group and sum | (3, 2) | 3 stores |
| Sort | (3, 2) | Only the order changes |

These are totals. A streaming engine may move them through in several batches.

"Pruned" means the values are not carried forward into your table. A CSV file is plain text, so the reader still has to go through it to find the rows and check their status.

#### The invariant

> **Optimization may move or remove work, but it must not change which values are correct. Row order is guaranteed only where the query asks for it.**

This connects to generators, where work also waits until requested:

|  | Generator | `LazyFrame` |
| --- | --- | --- |
| Work starts when | `next` is called (directly or by a `for` loop) | `collect` is called |
| Can it run again? | No, it gets used up | Yes, it runs the plan again from the source |
| Can it be rearranged first? | No, Python just runs the body | Yes, the optimizer can inspect expressions such as `pl.col("status") == "paid"` |

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: test the transforms

**Step 1: separate reading from calculating.** `keep_paid` and `total_per_store` never touch a file, so a test can give them a tiny table built in memory.

**Step 2: state the expected frame completely**, including column names and dtypes.

**Step 3: choose edge cases:** empty, one row, nothing survives the filter, and several unsorted rows.

**Step 4: test the file reader separately**, with one small file in `tmp_path`.

Save this as `test_pipeline.py`:

```python
from pathlib import Path

import polars as pl
import pytest
from polars.testing import assert_frame_equal

from pipeline import build_report, keep_paid, total_per_store

def orders(rows: list[tuple[str, str, int]]) -> pl.LazyFrame:
    """Build a small in-memory input: (store, status, amount)."""
    return pl.LazyFrame(
        rows,
        schema={"store": pl.String, "status": pl.String, "amount": pl.Int64},
        orient="row",  # each tuple is one row
    )

def totals(rows: list[tuple[str, int]]) -> pl.DataFrame:
    return pl.DataFrame(
        rows, schema={"store": pl.String, "total": pl.Int64}, orient="row"
    )

@pytest.mark.parametrize(
    ("rows", "expected"),
    [
        ([], []),
        ([("north", "paid", 5)], [("north", 5)]),
        ([("north", "void", 5)], []),
        (
            [("south", "paid", 1), ("north", "paid", 2), ("south", "paid", 3)],
            [("north", 2), ("south", 4)],
        ),
    ],
)
def test_paid_totals(
    rows: list[tuple[str, str, int]], expected: list[tuple[str, int]]
) -> None:
    actual = total_per_store(keep_paid(orders(rows))).collect()
    assert_frame_equal(actual, totals(expected))

def test_build_report_reads_csv(tmp_path: Path) -> None:
    path = tmp_path / "orders.csv"
    path.write_text(
        "order_id,store,status,amount,note\n"
        "1,north,paid,7,\n"
        "2,north,void,100,\n"
    )
    assert_frame_equal(build_report(path).collect(), totals([("north", 7)]))
```

Run the quality gate. All 5 test cases should pass.

```text
pytest -q
mypy pipeline.py test_pipeline.py
ruff check pipeline.py test_pipeline.py
```

`assert_frame_equal` compares whole frames. By default it behaves like this:

| Difference | Fails? |
| --- | --- |
| A wrong value or missing row | Yes |
| Same rows in another order | Yes (`check_row_order=True`) |
| Columns in another order | Yes (`check_column_order=True`) |
| `Int64` where `Float64` was expected | Yes (`check_dtypes=True`) |
| Tiny floating-point rounding difference | No (`check_exact=False`) |

#### Misconception 1: "`scan_csv` loads the whole file immediately"

Test the claim with a file that doesn't exist:

```python
from pathlib import Path

from pipeline import build_report

query = build_report(Path("nope.csv"))
print("built")      # this prints
query.collect()     # FileNotFoundError is raised here
```

Building the query succeeds because no data has been requested. `scan_csv` records *where and how* to read.

**Boundary:** some requests need column information before `collect`, and may open the file. If you omit `schema=`, Polars has to read part of the file to guess the dtypes. "Lazy" doesn't mean "never touches the file until `collect`."

#### Misconception 2: "A lazy query returns rows in input order"

In Polars 2, lazy queries use the streaming engine by default, and that engine does not guarantee row order for operations that don't require it, such as joins and group-bys. Try it: [docs.pola.rs](https://docs.pola.rs/releases/upgrade/2/)

```python
import polars as pl

lf = pl.LazyFrame({
    "store": ["north", "south", "north", "east", "south", "west"],
    "amount": [1, 2, 3, 4, 5, 6],
})
query = lf.group_by("store").agg(pl.col("amount").sum())
seen = {tuple(query.collect()["store"]) for _ in range(200)}
print(len(seen))  # number of different row orders observed
```

My run printed `2`: the same query on the same data gave two different orders. Your number may differ.

**Repair:** if order matters (for display, `head`, `cum_sum`, `diff`, or a test), sort before relying on it.

**Boundaries:**

- Seeing the same order many times is not a guarantee. Small joins kept their left-hand order in my checks, but that is not promised.
- Ties need a tie-breaker. North and south both total 200, so `.sort("total")` doesn't settle which comes first. Use `.sort(["total", "store"], descending=[True, False])`.
- Joins also accept `maintain_order="left"` when you need the left table's order.

#### When can a filter move down?

The optimizer moves a filter earlier only when the answer stays the same.

| Filter written after... | Filter on | Moves into the scan? | Why |
| --- | --- | --- | --- |
| the scan | `status` | Yes | Each row can be judged alone |
| `group_by("store")` | `store` | Yes | Removing other stores leaves this store's total unchanged |
| `group_by("store")` | `total` | No | `total` doesn't exist until rows are summed |
| `sum().over("store")` | `store` | Yes | Whole windows are kept or removed |
| `sum().over("store")` | `status` | No | Removing rows first would change the window sums |
| `.collect().lazy()` | anything | No | The file was already read by the earlier `collect` |

The last row is a practical rule: **don't `collect` in the middle of a pipeline** unless you really need the values at that point.

> [!question] Faded Step 1: write a stage and predict its plan  
> Complete the function so it returns `order_id` and `amount` for paid orders of at least `minimum`.
>
> 
>
```python
def large_paid(orders: pl.LazyFrame, minimum: int) -> pl.LazyFrame:
    return keep_paid(orders).______(______).______("order_id", "amount")
```
>
> For `large_paid(scan_orders(path), 100)`, predict the output shape, the `PROJECT` count, and the `SELECTION` condition.

> [!check]- Answer & Why
>
> 
>
```python
def large_paid(orders: pl.LazyFrame, minimum: int) -> pl.LazyFrame:
    return (
        keep_paid(orders)
        .filter(pl.col("amount") >= minimum)
        .select("order_id", "amount")
    )
```
>
> - **Shape (2, 2):** orders 1 and 5.
> - **`PROJECT 3/5`:** the output has 2 columns, but `status` must also be read to filter.
> - **`SELECTION`:** both conditions joined with `&`. Each can be judged one row at a time, so both move into the scan.

> [!question] Faded Step 2: shape debugging with broadcasting  
> You can check expected totals a second way, using NumPy on the same data. Run this and explain the error before fixing it.
>
> 
>
```python
import numpy as np

store = np.array(["north", "south", "north", "east", "south", "east"])
paid = np.array([True, False, True, True, True, False])
amount = np.array([120, 999, 80, 50, 200, 70])
names = np.array(["east", "north", "south"])

mask = (store == names) & paid           # broken
expected = (mask * amount).sum(axis=1)
```
>
> What are the shapes of the fixed `mask`, `mask * amount`, and `expected`?

> [!check]- Answer & Why  
> `store` has shape `(6,)` and `names` has shape `(3,)`. Right-aligned, 6 and 3 are unequal and neither is 1, so NumPy raises `ValueError`.
>
> 
>
```python
mask = (store == names[:, np.newaxis]) & paid
```
>
| Expression | Shape | Meaning |
| --- | --- | --- |
| `names[:, np.newaxis]` | `(3, 1)` | One row per store name |
| `mask` | `(3, 6)` | Does this order belong to this store, and is it paid? |
| `mask * amount` | `(3, 6)` | Amounts, with 0 where the mask is false |
| `expected` | `(3,)` | `axis=1` collapses the 6 orders |
>
> The result is `[50, 200, 200]`, matching east, north, south. This all-pairs method uses memory proportional to stores × orders, so it suits a small check, not a huge table.

> [!question] Faded Step 3: diagnose a pruning error  
> Why does this fail?
>
> 
>
```python
keep_paid(scan_orders(path).select("store", "amount")).collect()
```

> [!check]- Answer & Why  
> It raises `ColumnNotFoundError` for `status`. **You** removed that column with `select` before the filter needed it. The optimizer prunes only what is safe to prune, but it cannot repair a query that asks for a missing column. Filter first, then select.

---

### Exit Check (Production & Transfer)

Work from memory. Open each key only after writing your answer.

> [!question] Part A: explain the cause  
> A query groups sensor readings by `sensor`, producing `mean_c` and a row count `n`.
>
> 1. Why can a later filter `sensor == "a"` move into the scan, while `n >= 2` cannot?
> 2. Why should the summarizing function accept a `LazyFrame` instead of a file path?
> 3. A teammate removes `.sort` and sets `check_row_order=False` in the test. When is that acceptable?

> [!check]- Answer & Why
>
> 1. All rows in a group share the same `sensor`, so dropping other sensors first cannot change sensor a's mean or count. `n` is created by the grouping, so it cannot be tested before the grouping happens.
> 2. A test can pass a tiny in-memory table with no file. The function also combines with other lazy stages, so the optimizer can still see the whole plan.
> 3. Only when row order is not part of the function's promise, and nothing that follows depends on it. If callers expect sensor order, removing the sort breaks the function, and relaxing the test hides the break.

> [!question] Part B: build it from blank files  
> Save this as `readings.csv`:
>
> 
>
```text
reading_id,sensor,ok,temp_c,operator
1,a,true,20.0,kim
2,b,true,30.0,lee
3,a,false,99.0,kim
4,a,true,22.0,lee
```
>
> Write `readings.py` with typed functions that:
>
> - scan the file with an explicit schema;
> - keep rows where `ok` is true;
> - produce one row per sensor with columns `sensor`, `mean_c`, `n` (`pl.len()` counts rows), sorted by sensor.
>
> Write `test_readings.py` covering: empty input, all rows rejected, and several unsorted sensors.
>
> Then filter the summary to sensor `"a"`. **Before running `explain()`**, predict the `PROJECT` count, the `SELECTION` condition, and the result. Finally, run `pytest`, `mypy`, and `ruff check`.

> [!check]- Answer & Why  
> `readings.py`:
>
> 
>
```python
from pathlib import Path

import polars as pl

SCHEMA = {
    "reading_id": pl.Int64,
    "sensor": pl.String,
    "ok": pl.Boolean,
    "temp_c": pl.Float64,
    "operator": pl.String,
}


def scan_readings(path: Path) -> pl.LazyFrame:
    return pl.scan_csv(path, schema=SCHEMA)


def keep_ok(readings: pl.LazyFrame) -> pl.LazyFrame:
    return readings.filter(pl.col("ok"))


def summarize(readings: pl.LazyFrame) -> pl.LazyFrame:
    return (
        readings.group_by("sensor")
        .agg(
            pl.col("temp_c").mean().alias("mean_c"),
            pl.len().alias("n"),
        )
        .sort("sensor")
    )


if __name__ == "__main__":
    query = summarize(keep_ok(scan_readings(Path("readings.csv"))))
    query = query.filter(pl.col("sensor") == "a")
    print(query.explain())
    print(query.collect())
```
>
> `test_readings.py`:
>
> 
>
```python
import polars as pl
import pytest
from polars.testing import assert_frame_equal

from readings import keep_ok, summarize

IN = {"sensor": pl.String, "ok": pl.Boolean, "temp_c": pl.Float64}
OUT = {"sensor": pl.String, "mean_c": pl.Float64, "n": pl.UInt32}


@pytest.mark.parametrize(
    ("rows", "expected"),
    [
        ([], []),
        ([("a", False, 9.0)], []),
        (
            [("b", True, 0.3), ("a", True, 0.1),
             ("a", True, 0.2), ("a", False, 99.0)],
            [("a", 0.15, 2), ("b", 0.3, 1)],
        ),
    ],
)
def test_summary(
    rows: list[tuple[str, bool, float]],
    expected: list[tuple[str, float, int]],
) -> None:
    source = pl.LazyFrame(rows, schema=IN, orient="row")
    actual = summarize(keep_ok(source)).collect()
    assert_frame_equal(actual, pl.DataFrame(expected, schema=OUT, orient="row"))
```
>
> **Predictions:**
>
> - `PROJECT 3/5 COLUMNS`: `sensor`, `ok`, `temp_c`.
> - `SELECTION` combines `col("ok")` and `col("sensor") == "a"`.
> - Result: one row, `a`, `21.0`, `2`. The rejected 99.0 is excluded.
>
> **Why the test details matter:** `pl.len()` produces `UInt32` (a whole number that can't be negative), so the expected dtype must match. The mean of 0.1 and 0.2 is not stored as exactly 0.15, and the default tolerance handles that.
>
> **Self-diagnosis:** if `SELECTION` is missing your sensor condition, check whether you collected in the middle of the pipeline.

---

### Retention Anchors

**Core primitives**

| Primitive | Job |
| --- | --- |
| `pl.scan_csv(path, schema=...)` | Start a lazy query from a file |
| `.collect()` | Run the plan and get a `DataFrame` |
| `.explain()` | Show the optimized plan; read it bottom-up |
| `assert_frame_equal(actual, expected)` | Compare values, order, column names, and dtypes |

**Causal chain**

- Lazy steps form a plan → the optimizer sees the whole plan → it prunes rows and columns safely.
- Reading is separate from transforming → tiny in-memory inputs work → edge cases are cheap to test.

**Boundary conditions**

- A filter moves earlier only if the answer stays the same. Aggregates and windows can block it.
- A `collect` in the middle stops later steps from pruning earlier reads.
- Sort by enough columns to break ties before relying on row order.
- Plan text can differ between Polars versions. Test the **result frame**, and use `explain()` to understand the work.
