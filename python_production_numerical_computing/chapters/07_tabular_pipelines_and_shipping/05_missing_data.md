## Missing Data

### Advance Organizer

**Position:** Chapter 7, Tabular Pipelines and Shipping. You can already group rows and compute per-group results. This unit deals with what happens when some values are **gaps**, meaning there is no usable number in that spot.

**Problem solved:** A pipeline can run without any error and still report a wrong average because of how its gaps were handled.

**What you need first:**

- **Group-by and windows:** `group_by(...).agg(...)` gives one row per group, while `.over("store")` computes a group result and keeps every original row.
- **NaN:** "Not a Number" is a special floating-point value that spreads through arithmetic and is detected with an `isnan` test.

**New words**

| Word | Meaning here |
| --- | --- |
| Series | One DataFrame column on its own, such as `df["sales"]` |
| `.to_list()` | Turns a Series into a Python list |
| Aggregation | An operation that turns many values into one, such as a sum or mean |
| `null` | Polars' marker for "no value here". It appears as `None` in Python |

The outputs in this unit come from runs with Python 3.12, Polars 2.2.0, NumPy 2.5.4 and pandas 3.0.6. Code snippets assume `import polars as pl`.

> [!question] Prerequisite check  
> A table has 6 rows: 4 for store A and 2 for store B. How many rows come out of `group_by("store")` with an aggregation? How many come out of `with_columns(x=pl.col("sales").mean().over("store"))`?

> [!check]- Answer & Why  
> `group_by` gives **2 rows**, one per store. `.over` keeps all **6 rows** and repeats each store's result on that store's rows. This difference is what lets you fill a gap with its own group's mean.

> [!question] Entry Prediction
>
> 
>
```python
df = pl.DataFrame({
    "store": ["A", "A", "A", "A", "B", "B"],
    "sales": [10.0, None, 20.0, None, 60.0, 30.0],
})
```
>
> Predict: (1) the number of rows, (2) `df["sales"].count()`, (3) `df["sales"].mean()`, (4) the mean after `fill_null(0)`.

> [!check]- Answer & Why  
> (1) **6**. A gap still occupies a row.  
> (2) **4**. `count` counts only the values that are present.  
> (3) **30.0**, which is 120 / 4. The gaps are left out of both the sum and the divisor.  
> (4) **20.0**, which is 120 / 6. The new zeros add nothing to the sum but do add to the divisor.

---

### Concrete-to-Abstract Model

#### 1. A blank is not a zero

Picture a paper sales sheet. A cell reading `0` says "we checked, and nothing sold." A blank cell says "nobody wrote anything down." These are different facts.

| row | store | sales | counted in `len`? | counted in `count`? | adds to `sum`? |
| --- | --- | --- | --- | --- | --- |
| 0 | A | 10 | yes | yes | 10 |
| 1 | A | null | yes | no | nothing |
| 2 | A | 20 | yes | yes | 20 |
| 3 | A | null | yes | no | nothing |
| 4 | B | 60 | yes | yes | 60 |
| 5 | B | 30 | yes | yes | 30 |

Measure the gaps before you change anything:

```python
df.select(
    rows=pl.len(),                          # 6
    present=pl.col("sales").count(),        # 4
    missing=pl.col("sales").null_count(),   # 2
    total=pl.col("sales").sum(),            # 120.0
    mean=pl.col("sales").mean(),            # 30.0
)
```

So for a column containing nulls: **mean = sum of present values / count of present values**.

#### 2. Gaps inside row-by-row work

An aggregation skips nulls. A row-by-row calculation does not skip them: the unknown stays unknown.

| expression on a null row | result |
| --- | --- |
| `pl.col("sales") + 1` | null |
| `pl.col("sales") > 15` | null (not `False`) |
| `pl.col("sales") == None` | null, and Polars warns you |
| `pl.col("sales").is_null()` | `True` |

`filter` keeps only the rows where the test is `True`. On our table, `> 15` keeps 3 rows and `<= 15` keeps 1 row. That is 4 rows, not 6. **The two "opposite" filters silently lose both null rows.**

#### 3. NaN is a different thing

Now compute revenue per order:

```python
r = pl.DataFrame({"revenue": [30.0, 0.0, None],
                  "orders":  [3.0, 0.0, 2.0]})
r = r.with_columns(per=pl.col("revenue") / pl.col("orders"))
# per: [10.0, NaN, null]
```

`0.0 / 0.0` produced **NaN**, a float value that is the result of an undefined calculation. The missing revenue produced **null**.

| question asked of `per` | result | reason |
| --- | --- | --- |
| `count()` | 2 | NaN counts as a value |
| `null_count()` | 1 | NaN is not null |
| `mean()` | NaN | NaN spreads into the result |
| `fill_null(0.0)` | `[10.0, NaN, 0.0]` | NaN is left alone |
| `fill_nan(None)` | `[10.0, null, null]` | NaN becomes null |
| `fill_nan(None).mean()` | 10.0 | both gaps are now skipped |

```mermaid
flowchart LR
  E["Empty CSV field"] --> N["null: no value"]
  T["Text NaN in a float column"] --> Q["NaN: a float value"]
  Z["0.0 divided by 0.0"] --> Q
  N --> S["mean and sum skip it"]
  Q --> P["mean and sum become NaN"]
  Q -->|"fill_nan(None)"| N
```

**Link to the NaN you already know:** in NumPy, `nan == nan` is `False`. In Polars, comparing NaN with NaN gives `True`, and `NaN > 100` also gives `True`. A filter such as `> 100` can therefore keep NaN rows. Use `is_nan()` to find them.

#### 4. When a whole group is missing

For a float column holding only `[null, null]`:

| aggregation | result |
| --- | --- |
| `count()` | 0 |
| `sum()` | **0.0** |
| `mean()` | **null** |

A sum of 0.0 here does **not** mean "zero sales". Report `count()` beside any sum so a reader can tell the two cases apart.

**Invariant (the rule that stays true):** `len = count + null_count`. NaN is inside `count`, not inside `null_count`.

> [!question] Checkpoint  
> A column is `[4.0, NaN, null, 8.0]`. Give `len`, `count`, `null_count` and `mean`. Then give the mean after `fill_nan(None)`.

> [!check]- Answer & Why  
> `len` = 4, `count` = 3, `null_count` = 1, `mean` = NaN. NaN is a value, so it is counted and it spreads into the mean. After `fill_nan(None)` the present values are 4 and 8, so the mean is **6.0**.

---

### Worked -> Faded Practice + Misconception Repair

#### Three fills, three different statistics

A **fill** replaces a gap with a number you chose. A **drop** removes the whole row. Here is the same sales column under each choice:

| choice | column becomes | mean | standard deviation |
| --- | --- | --- | --- |
| leave null | `[10, null, 20, null, 60, 30]` | 30 | 21.60 |
| fill with 0 | `[10, 0, 20, 0, 60, 30]` | 20 | 22.80 |
| fill with overall mean | `[10, 30, 20, 30, 60, 30]` | 30 | 16.73 |
| fill with store mean | `[10, 15, 20, 15, 60, 30]` | 25 | 18.44 |
| drop gap rows | `[10, 20, 60, 30]` | 30 | 21.60 |

Here `std` divides the summed squared deviations by `count - 1`.

Look at the overall-mean row. The mean did not move, but the spread shrank. The squared deviations still total 1400, but they are now divided by 5 instead of 3. The data **looks** more consistent than what you measured.

Dropping keeps these two statistics the same as leaving null, but the table now has 4 rows, so row counts and totals of *other* columns can change.

#### Deciding, then justifying

```mermaid
flowchart TD
  A["A gap in a column"] --> B{"Is it NaN meaning missing?"}
  B -->|yes| C["Convert with fill_nan(None)"]
  B -->|no| D{"Does a known rule give the true value?"}
  C --> D
  D -->|yes| E["Fill that value and flag the row"]
  D -->|no| F{"Is the row useless for this question without it?"}
  F -->|yes| G["Drop, naming the column in subset"]
  F -->|no| H{"Is a group estimate defensible?"}
  H -->|yes| I["Fill the group mean and flag the row"]
  H -->|no| J["Leave it null"]
```

A **flag** is a True/False column recording which values were gaps. Without it, an estimate looks exactly like a measurement.

#### Worked example: a runnable module

Suppose the question is "what is a typical day for each store?" and you decide that a store's own measured days are a fair estimate for its missing ones. Save this as `sales_report.py`:

```python
import polars as pl

def summarize(df: pl.DataFrame) -> pl.DataFrame:
    """One row per store: all rows, measured values, mean of measured."""
    return df.group_by("store", maintain_order=True).agg(
        rows=pl.len(),
        measured=pl.col("sales").count(),
        mean_sales=pl.col("sales").mean(),
    )

def fill_by_store(df: pl.DataFrame) -> pl.DataFrame:
    """Estimate each gap from its own store and remember which were gaps."""
    return df.with_columns(
        was_missing=pl.col("sales").is_null(),
        sales=pl.col("sales").fill_null(pl.col("sales").mean().over("store")),
    )

if __name__ == "__main__":
    df = pl.DataFrame(
        {
            "store": ["A", "A", "A", "A", "B", "B"],
            "sales": [10.0, None, 20.0, None, 60.0, 30.0],
        }
    )
    print(summarize(df))
    out = fill_by_store(df)
    assert out["sales"].to_list() == [10.0, 15.0, 20.0, 15.0, 60.0, 30.0]
    assert out["was_missing"].to_list() == [False, True, False, True, False, False]
    assert out["sales"].mean() == 25.0
    print("ok")
```

Why each step is there:

1. `summarize` runs first so you can see that A has 2 measured days out of 4. Half of A will be estimates.
2. `maintain_order=True` keeps groups in the order they first appear.
3. `.over("store")` gives A's gaps 15 and would give B's gaps 45.
4. `was_missing` and the fill sit in the same `with_columns`. Both read the **input** table, so the flag sees the gaps before they are filled.

#### Faded step

Save as `deliveries.py`. Rows without an `order_id` cannot be used. Missing times are estimated from the same courier. Fill the four blanks.

> [!question] Complete the function
>
> 
>
```python
def clean_deliveries(df: pl.DataFrame) -> pl.DataFrame:
    kept = df.drop_nulls(subset=[______]).with_columns(
        minutes=pl.col("minutes").______(None)
    )
    return kept.with_columns(
        was_missing=pl.col("minutes").______(),
        minutes=pl.col("minutes").fill_null(
            pl.col("minutes").mean().over(______)
        ),
    )
```
>
> Then predict `minutes` for this input:
>
| order_id | 1 | 2 | null | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| courier | x | x | x | y | y |
| minutes | 30 | NaN | 50 | null | 40 |

> [!check]- Answer & Why  
> Blanks: `"order_id"`, `fill_nan`, `is_null`, `"courier"`.
>
> Result: `[30.0, 30.0, 40.0, 40.0]`, with flags `[False, True, True, False]`.
>
> - **NaN is converted first**, so both the flag and the mean treat it as a gap.
> - **The drop happens before the mean.** The dropped row's 50 no longer contributes, so courier x's estimate is 30. If you filled first, it would be 40. The order of steps changes the result.
> - **`subset` matters.** A bare `drop_nulls()` drops a row with a null in *any* column, so one mostly empty notes column could remove your whole table.

#### Shape debugging: the same idea in NumPy

NumPy float arrays have no null, so NaN often serves as the gap marker. Here each column's gaps get that column's mean:

```python
import numpy as np

x = np.array([[1.0, 10.0], [np.nan, 20.0], [5.0, np.nan]])  # (3, 2)
present = ~np.isnan(x)                                      # (3, 2)
counts = present.sum(axis=0)                                # (2,)  [2, 2]
sums = np.where(present, x, 0.0).sum(axis=0)                # (2,)  [6, 30]
means = sums / counts                                       # (2,)  [3, 15]
filled = np.where(present, x, means)                        # (3, 2)
# [[1, 10], [3, 20], [5, 15]]
```

The `(2,)` means line up with the last dimension of `(3, 2)`, so each column gets its own mean.

> [!question] Predict the error, then repair it  
> You switch to `axis=1` to fill with **row** means (only as a shape drill, since these two columns may measure different things):
>
> 
>
```python
rm = np.where(present, x, 0.0).sum(axis=1) / present.sum(axis=1)
filled = np.where(present, x, rm)
```
>
> What is `rm.shape`? What happens on the second line?

> [!check]- Answer & Why  
> `rm.shape` is `(3,)`. Comparing from the right, 2 against 3 is incompatible, so you get `ValueError: operands could not be broadcast together`.
>
> Repair: `np.where(present, x, rm[:, np.newaxis])`. The shape `(3, 1)` stretches across the 2 columns.
>
> **The dangerous case is square data.** With `x = [[1, nan], [10, 20]]`, the row means are `[1, 15]`. The broken line runs without error and fills row 0's gap with **15**, which is row 1's mean. The correct value is 1. Test with non-square data, and also check *values*.

#### Misconceptions to repair

**"NaN and null are the same thing."** In Polars they are not. `null_count`, `fill_null` and `drop_nulls` do not treat NaN as null. If a float column may contain both and both mean "missing", call `fill_nan(None)` first.

**"Filling with 0 is harmless."** It moved the sales mean from 30 to 20. Zero is right only when you know the true value was zero, for example when a documented rule says a closed day is recorded as a blank and had no sales.

The `np.where(present, x, 0.0)` above is different: the zeros are temporary, and you divide by the **present** count.

#### Boundary conditions

- **pandas often marks missing numbers as NaN.** `pd.Series([10.0, None, 20.0])` stores NaN, and its `.mean()` gives 15.0 by skipping it. NumPy's `.mean()` on those NaN data gives NaN, and so does Polars' mean on a column holding an actual NaN. pandas also has other data types that show gaps as `<NA>`.
- **A group with no measured values has a null mean**, so a group-mean fill leaves those rows null.
- **A fill cannot recover information.** If days are missing for a related reason (say, the busiest days go unrecorded), an average of the recorded days can mislead.

---

### Exit Check (Production & Transfer)

Close the examples above and write from blank files.

> [!question] A. Explain the cause  
> A teammate says: "I filled the gaps with the mean. The average is unchanged, so the analysis is unaffected." What is wrong with this?

> [!check]- Answer & Why  
> One unchanged statistic does not show that the others are unchanged. In our data, filling with the overall mean kept the mean at 30 but cut the standard deviation from 21.60 to 16.73. The added values sit exactly at the center, contributing no squared deviation while increasing the count. The count of values also rose from 4 to 6, although only 4 were measured.

> [!question] B. Produce: room temperatures  
> Write `clean_temps.py` using this input:
>
> 
>
```python
RAW = """room,temp
lab,20
lab,
lab,NaN
lab,24
attic,30
attic,34
attic,
shed,
shed,NaN
"""
```
>
> Requirements:
>
> 1. `load(text)` reads it with `pl.read_csv(io.StringIO(text), ...)` and explicit column types. `io.StringIO` lets a string be read as if it were a file.
> 2. `clean(df)` treats NaN as missing, adds `was_missing`, and fills from the room's mean.
> 3. Keep all rows. Both functions have type annotations.
> 4. **Before running**, predict the raw `count`, `null_count` and `mean`, then the cleaned column and its mean.
> 5. Add `assert` checks and one sentence justifying each decision.

> [!check]- Answer & Why
>
> 
>
```python
import io

import polars as pl

RAW = """room,temp
lab,20
lab,
lab,NaN
lab,24
attic,30
attic,34
attic,
shed,
shed,NaN
"""


def load(text: str) -> pl.DataFrame:
    return pl.read_csv(
        io.StringIO(text),
        schema_overrides={"room": pl.String, "temp": pl.Float64},
    )


def clean(df: pl.DataFrame) -> pl.DataFrame:
    nulls_only = df.with_columns(temp=pl.col("temp").fill_nan(None))
    return nulls_only.with_columns(
        was_missing=pl.col("temp").is_null(),
        temp=pl.col("temp").fill_null(pl.col("temp").mean().over("room")),
    )


if __name__ == "__main__":
    out = clean(load(RAW))
    assert out.height == 9
    assert out["was_missing"].sum() == 5
    assert out["temp"].to_list() == [20, 22, 22, 24, 30, 34, 32, None, None]
    assert out["temp"].count() == 7
```
>
> **Raw:** `count` = 6, `null_count` = 3, `mean` = NaN. The two text `NaN` fields count as values.
>
> **Cleaned:** `[20, 22, 22, 24, 30, 34, 32, null, null]`, with a mean of about 26.29. The measured values alone average 27.
>
> **Justifications:**
>
> - NaN becomes null because this task defines both as "no reading".
> - Room means are used because rooms differ. This is an estimate, so it is flagged.
> - The shed stays null because it has no measurement to estimate from. Filling 0 would invent a freezing shed.

> [!question] C. Transfer: rows in NumPy  
> From a blank file, write `fill_rows(x)` for a 2-D float array. Replace each NaN with the mean of its row's present values, using no Python loop. Raise `ValueError` if a row has no present values. State the shape of the means, and test with a `(2, 4)` array.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def fill_rows(x: NDArray[np.float64]) -> NDArray[np.float64]:
    assert x.ndim == 2
    present = ~np.isnan(x)
    counts = present.sum(axis=1, keepdims=True)
    if np.any(counts == 0):
        raise ValueError("a row has no present values")
    means = np.where(present, x, 0.0).sum(axis=1, keepdims=True) / counts
    assert means.shape == (x.shape[0], 1)
    return np.where(present, x, means)


if __name__ == "__main__":
    nan = np.nan
    x = np.array([[2.0, nan, 4.0, 6.0], [nan, 10.0, nan, 30.0]])
    np.testing.assert_allclose(fill_rows(x), [[2, 4, 4, 6], [20, 10, 20, 30]])
```
>
> `keepdims=True` gives `(rows, 1)`, which stretches across the columns. The count check comes before the division, so an empty row raises a clear error.

---

### Retention Anchors

**Core primitives**

| Need | Polars |
| --- | --- |
| Count rows / present / missing | `pl.len()` / `.count()` / `.null_count()` |
| Find gaps | `.is_null()`, `.is_nan()` |
| Turn NaN into null | `.fill_nan(None)` |
| Fill / drop | `.fill_null(value)` / `df.drop_nulls(subset=[...])` |
| Group estimate | `.fill_null(pl.col("c").mean().over("g"))` |

**Causal edges**

- Null skipped by mean → both the sum and the divisor use present values only.
- NaN is a value → it is counted and it spreads into the mean.
- Fill with 0 → the divisor grows while the sum does not.
- Fill with the mean → the center stays and the spread shrinks.
- Null in a filter test → the row is not kept.

**Boundaries**

- All-null group: `sum` is 0.0 and `mean` is null.
- Polars and pandas mark and treat gaps differently, so check which one you are using.

**Routine for every gap:** measure it, ask what it means, choose, flag, and check the statistics again.
