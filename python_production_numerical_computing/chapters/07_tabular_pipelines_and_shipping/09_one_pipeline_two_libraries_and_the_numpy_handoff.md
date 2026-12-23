## One Pipeline, Two Libraries, and the NumPy Hand-Off

### Advance Organizer

You are near the end of the tabular pipelines chapter. You will rewrite a working Polars pipeline in Pandas, then pass its columns to NumPy. The danger is that a rewrite can run without any error and still **return different numbers**.

You need three earlier ideas:

- **Pandas alignment:** Pandas rows carry index labels, and assigning a Series matches rows by label.
- **Testable transforms:** a function that takes frames and returns a new frame can be checked against expected output.
- **Loop-free pipelines:** a numerical step should operate on whole arrays.

This unit adds three ideas:

1. The Pandas forms of group-by, join (`merge`) and new columns (`assign`).
2. The `to_numpy` hand-off to a **numeric kernel**, meaning a small function that takes arrays and returns arrays, with no tables inside.
3. The places where the libraries' **defaults** differ. A default is what a function does when you don't say otherwise.

The code and outputs below were run with Python 3.12, pandas 3.1.2, Polars 2.2.0 and NumPy 2.5.5.

> [!question] Entry Prediction  
> A **null key** is a missing value in the column used for joining.
>
| order_id | customer_id | amount |
| --- | --- | --- |
| 1 | c1 | 10 |
| 2 | c2 | 20 |
| 3 | c1 | 14 |
| 4 | *null* | 90 |
| 5 | c2 | 26 |
| 6 | c3 | 50 |
| 7 | c1 | 18 |
>
| customer_id | region |
| --- | --- |
| c1 | west |
| c2 | east |
| *null* | test |
>
> A teammate writes this:
>
> 
>
```python
(orders.merge(customers, on="customer_id", how="left")
       .groupby("region", as_index=False)
       .agg(total=("amount", "sum")))
```
>
> Which regions appear, in what order? Do the totals add up to all 228?

> [!check]- Answer & Why  
> The result is `east 46`, `test 90`, `west 42`, which adds to **178**.
>
> - Order 4 has a null key. Pandas `merge` **matches null with null**, so the order lands in `test`.
> - Order 6 (`c3`) has no match, so its region is missing. Pandas `groupby` **drops missing group keys** by default, and 50 disappears.
> - Pandas `groupby` **sorts the keys** by default, so `east` comes first.

### Concrete-to-Abstract Model

#### Step 1: Decide the intended answer by hand

We treat the Polars behavior as the specification (the description of the correct result). A null customer matches nobody, unmatched orders stay visible as a null region, and groups appear in first-seen order.

| region | amounts | count | total |
| --- | --- | --- | --- |
| west | 10, 14, 18 | 3 | 42 |
| east | 20, 26 | 2 | 46 |
| *null* | 90, 50 | 2 | 140 |

The totals add to 228, so no money is lost.

Now compute the spread of `west`, as you did by hand with sum, mean and deviations. The mean is $42/3 = 14$. The deviations are $-4, 0, 4$, and their squares sum to $32$.

$$
\text{std} = \sqrt{\frac{\sum (x - \text{mean})^2}{n - \text{ddof}}}
$$

`ddof` ("delta degrees of freedom") is simply the number subtracted from $n$ in the divisor.

| Choice | Calculation | Result | Who does this by default |
| --- | --- | --- | --- |
| ddof = 0, divide by $n$ | $\sqrt{32/3}$ | 3.266 | `np.std` |
| ddof = 1, divide by $n-1$ | $\sqrt{32/2}$ | 4.0 | Polars `.std()`, Pandas `.std()` |

Dividing by $n-1$ is the usual choice when your rows are a sample from something larger.

#### Step 2: Translate the verbs

| Job | Polars | Pandas |
| --- | --- | --- |
| Add a column | `with_columns(t=pl.col("a") * 2)` | `assign(t=lambda d: d["a"] * 2)` |
| Keep some rows | `filter(pl.col("a") > 0)` | `loc[lambda d: d["a"] > 0]` |
| Join | `join(other, on="k", how="left")` | `merge(other, on="k", how="left")` |
| One row per group | `group_by("k").agg(t=pl.col("v").sum())` | `groupby("k", as_index=False).agg(t=("v", "sum"))` |
| One value per original row | `pl.col("v").mean().over("k")` | `groupby("k")["v"].transform("mean")` |
| Rows per group | `pl.len()` | `("any_column", "size")` |

`as_index=False` keeps the group key as an ordinary column instead of turning it into row labels. The `lambda` given to `assign` receives the **whole frame once**, not one row at a time.

#### Step 3: Locate where results can split

```mermaid
flowchart TD
    A["orders + customers"] --> J{"Join: does null match null?"}
    J -->|"Polars: no"| G{"Group: what about a null region?"}
    J -->|"Pandas: yes"| J2["null order takes the lookup's null row"]
    J2 --> G
    G -->|"Polars: keeps it as a group"| O{"Order of groups?"}
    G -->|"Pandas: drops it"| G2["rows vanish from totals"]
    G2 --> O
    O -->|"Polars: request first-seen order"| H["to_numpy hand-off"]
    O -->|"Pandas: sorts keys"| H
    H --> S{"std divisor?"}
    S -->|"frame .std: n - 1"| R1["4.0 for west"]
    S -->|"np.std: n"| R2["3.266 for west"]
```

#### Step 4: The defaults, side by side

| Behavior | Polars default | Pandas default | To get the Polars-style result |
| --- | --- | --- | --- |
| Null join keys | Do not match each other | Match each other | Drop null keys from the lookup table |
| Null group key | Forms its own group | Dropped | `dropna=False` |
| Group order | Not guaranteed | Sorted by key | Pandas `sort=False`; Polars `maintain_order=True` |
| Row order after left join | Not guaranteed | Left order kept | Polars `maintain_order="left"` |
| Nulls when sorting | Placed first | Placed last | Pandas `na_position="first"` |
| `.std()` divisor | $n-1$ | $n-1$ | Already agree |

**Invariant** (a statement that must stay true): a rewrite is correct only if join matches, group membership, row accounting, order and formulas all agree. Running without an error proves none of these.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: `pipeline.py`

```python
"""Region summary of orders: one Polars version, one Pandas rewrite."""

import pandas as pd
import polars as pl

ORDERS: dict[str, list] = {
    "order_id": [1, 2, 3, 4, 5, 6, 7],
    "customer_id": ["c1", "c2", "c1", None, "c2", "c3", "c1"],
    "amount": [10.0, 20.0, 14.0, 90.0, 26.0, 50.0, 18.0],
}
CUSTOMERS: dict[str, list] = {
    "customer_id": ["c1", "c2", None],
    "region": ["west", "east", "test"],
}

def summarize_polars(orders: pl.DataFrame, customers: pl.DataFrame) -> pl.DataFrame:
    joined = orders.join(
        customers,
        on="customer_id",
        how="left",
        validate="m:1",
        maintain_order="left",
    )
    return joined.group_by("region", maintain_order=True).agg(
        n_orders=pl.len(),
        total=pl.col("amount").sum(),
        spread=pl.col("amount").std(),
    )

def summarize_pandas(orders: pd.DataFrame, customers: pd.DataFrame) -> pd.DataFrame:
    lookup = customers.dropna(subset=["customer_id"])
    joined = orders.merge(
        lookup, on="customer_id", how="left", validate="many_to_one"
    )
    grouped = joined.groupby("region", sort=False, dropna=False, as_index=False)
    return grouped.agg(
        n_orders=("order_id", "size"),
        total=("amount", "sum"),
        spread=("amount", "std"),
    )

if __name__ == "__main__":
    print(summarize_polars(pl.DataFrame(ORDERS), pl.DataFrame(CUSTOMERS)))
    print(summarize_pandas(pd.DataFrame(ORDERS), pd.DataFrame(CUSTOMERS)))
```

Run `python pipeline.py`. Both frames show the same three rows (the Pandas one prints `NaN` where Polars prints `null`):

```text
  region  n_orders  total     spread
0   west         3   42.0   4.000000
1   east         2   46.0   4.242641
2    NaN         2  140.0  28.284271
```

| Choice in the code | Why it is there |
| --- | --- |
| `lookup = customers.dropna(...)` | Removes the row that a null order key could match. |
| `validate="many_to_one"` | Raises an error if a lookup key repeats, which would multiply order rows. |
| `sort=False` | Keeps groups in first-seen order. |
| `dropna=False` | Keeps unmatched orders in the totals. |
| `"size"` | Counts rows. `"count"` would count only non-missing values in that column. |

**A row count alone would not catch the join bug.** The naive merge also returns 7 rows, and `many_to_one` passes because there is only one null key. The count is right, but order 4 has the wrong region.

#### Lock it in with a test: `test_pipeline.py`

```python
import numpy as np
import pandas as pd
import polars as pl

from pipeline import CUSTOMERS, ORDERS, summarize_pandas, summarize_polars

def test_pandas_matches_polars() -> None:
    expected = summarize_polars(pl.DataFrame(ORDERS), pl.DataFrame(CUSTOMERS))
    result = summarize_pandas(pd.DataFrame(ORDERS), pd.DataFrame(CUSTOMERS))

    regions = [None if pd.isna(r) else r for r in result["region"]]
    assert regions == expected["region"].to_list()
    for name in ["n_orders", "total", "spread"]:
        np.testing.assert_allclose(result[name].to_numpy(), expected[name].to_numpy())
```

The test data has a null key **on both sides**. Without the null row in `customers`, the join bug would stay hidden until someone added one.

#### The hand-off: from a column to an array

```python
x = joined["amount"].to_numpy(dtype="float64")       # shape (7,)
table = joined[["amount"]].to_numpy(dtype="float64")  # shape (7, 1)
```

Single brackets select one column and give a 1-D array. Double brackets select a one-column frame and give a 2-D array. Mixing them can broadcast silently:

```text
table          (7, 1)
mean              (7,)
table - mean   (7, 7)   <- no error, wrong meaning
```

Three things change when data leaves the frame:

- **Labels are gone.** An array matches by position, so keep its length and row order unchanged if you put results back.
- **Treat the array as read-only.** It may share memory with the frame, so compute a new array.
- **Missing values stop being skipped.** For `[1.0, missing, 3.0]`, the Pandas `.mean()` is 2.0, but NumPy's `.mean()` on the converted array is `NaN`. Decide on a fill or drop rule before the hand-off.

#### Faded practice: score each order within its region

A **z-score** says how many standard deviations a value lies from its group's mean. Here is the Polars version and the kernel. Add them to `pipeline.py`, with these imports at the top:

```python
import numpy as np
from numpy.typing import NDArray

def zscore_kernel(
    x: NDArray[np.float64],
    mean: NDArray[np.float64],
    std: NDArray[np.float64],
) -> NDArray[np.float64]:
    assert x.ndim == 1 and x.shape == mean.shape == std.shape
    return (x - mean) / std

def order_z_polars(orders: pl.DataFrame, customers: pl.DataFrame) -> pl.DataFrame:
    joined = orders.join(
        customers, on="customer_id", how="left",
        validate="m:1", maintain_order="left",
    )
    amount = pl.col("amount")
    return joined.with_columns(
        z=(amount - amount.mean().over("region")) / amount.std().over("region")
    )
```

> [!question] Fill the five blanks, then predict `z` for orders 1 and 4
>
> 
>
```python
def order_z_pandas(orders: pd.DataFrame, customers: pd.DataFrame) -> pd.DataFrame:
    lookup = customers.dropna(subset=["customer_id"])
    joined = orders.merge(
        lookup, on="customer_id", how="left", validate="many_to_one"
    )
    by_region = joined.groupby("region", ______)["amount"]
    mean = by_region.______("mean").to_numpy(dtype="float64")
    std = by_region.______("std").to_numpy(dtype="float64")
    x = joined[______].to_numpy(dtype="float64")
    return joined.______(z=zscore_kernel(x, mean, std))
```

> [!check]- Answer & Why  
> The blanks are `dropna=False`, `transform`, `transform`, `"amount"` and `assign`.
>
> - `dropna=False`: without it, the two null-region rows get a `NaN` mean and std.
> - `transform`: it returns one value per original row (7 values), like `over`. `agg` would return 3 values and fail the shape assertion.
> - `"amount"` in single brackets: gives shape `(7,)`.
> - `assign`: returns a new frame with the array attached by position.
>
> Order 1: $(10 - 14)/4 = -1$. Order 4: $(90 - 70)/28.284 \approx 0.707$.
>
> A group with only one row has no $n-1$ spread (the divisor would be 0), so its z-score is missing.

#### Misconception 1: "`DataFrame.apply` is vectorized"

**Vectorized** means the per-element work happens in compiled array code, not by repeatedly calling your Python code.

> [!question] How many times is `add_tax` called for 7 orders?
>
> 
>
```python
import pandas as pd
from pipeline import ORDERS

calls: list[int] = []

def add_tax(row: pd.Series) -> float:
    calls.append(1)
    return row["amount"] * 1.12

pd.DataFrame(ORDERS).apply(add_tax, axis=1)
print(len(calls))
```

> [!check]- Answer & Why  
> It prints **7**, one Python call per row. `apply` hides the loop but does not remove it, and here it also builds a Series object for each row.
>
> The vectorized form is `orders["amount"] * 1.12`.
>
> **Boundary:** NumPy universal functions such as `np.sqrt` are a special case that can run on whole columns. A Python function that you write, applied with `axis=1`, runs row by row.

#### Misconception 2: "`np.std` and a frame's `std` agree"

For `[10, 14, 18]`, `np.std` gives 3.266 while Pandas and Polars give 4.0. To match the frames in NumPy, write `np.std(x, ddof=1)`.

The trap also hides inside Pandas. In the version used here, `.agg(np.std)` divides by $n$ with no warning, while `.agg("std")` divides by $n-1$. Use the string.

Neither divisor is wrong. The specification must say which one you want.

### Exit Check (Production & Transfer)

Close the worked code. Start from two blank files, `report.py` and `test_report.py`.

> [!question] Rewrite, extend and debug a sensor report  
> **Data**
>
> 
>
```python
READINGS = {
    "sensor_id": ["s2", "s1", None, "s2", "s1", "s3", "s4"],
    "temp": [30.0, 20.0, 99.0, 34.0, 22.0, 25.0, 31.0],
}
ROOMS = {"sensor_id": ["s1", "s2", None], "room": ["attic", "lab", "spare"]}
```
>
> **Specification, in Polars**
>
> 
>
```python
(readings.join(rooms, on="sensor_id", how="left",
               validate="m:1", maintain_order="left")
         .group_by("room", maintain_order=True)
         .agg(n=pl.len(),
              mean=pl.col("temp").mean(),
              spread=pl.col("temp").std()))
```
>
> **A. Explain.** What goes wrong with a plain Pandas `merge` followed by `groupby("room")`, and why? Why could `np.std` disagree with `spread`?
>
> **B. Build.** Write:
>
> - `room_report_pandas(readings, rooms)`, matching the specification.
> - `nearest_room(temps, means)`: `temps` has shape `(m,)` and `means` has shape `(k,)`, with `k > 0`. Return shape `(m,)`, giving the index of the closest mean. Use broadcasting and no loop. `np.argmin` is the smallest-value counterpart of `argmax`.
> - `suggest_rooms(readings, rooms)`: for each reading with no room, return the name of the known room with the closest mean temperature.
> - Tests, including a non-square case for the kernel.
>
> **C. Shape-debug.** Someone selects the unmatched temperatures with `[["temp"]]` (3 rows) and removes the assertions. With 2 known rooms, predict the shapes of `temps[:, np.newaxis]`, `gap`, `np.argmin(gap, axis=1)` and `names[that_result]`.

> [!check]- Answer & Why  
> **A.** The null sensor matches the `spare` row. The readings from `s3` and `s4` have a missing room and are dropped, so only 5 of 7 readings are counted. Groups are also sorted by name instead of first-seen order. `np.std` divides by $n$ by default, while the frame `std` divides by $n-1$.
>
> **B.** `report.py`:
>
> 
>
```python
import numpy as np
import pandas as pd
from numpy.typing import NDArray

READINGS: dict[str, list] = {
    "sensor_id": ["s2", "s1", None, "s2", "s1", "s3", "s4"],
    "temp": [30.0, 20.0, 99.0, 34.0, 22.0, 25.0, 31.0],
}
ROOMS: dict[str, list] = {
    "sensor_id": ["s1", "s2", None],
    "room": ["attic", "lab", "spare"],
}


def join_rooms(readings: pd.DataFrame, rooms: pd.DataFrame) -> pd.DataFrame:
    lookup = rooms.dropna(subset=["sensor_id"])
    return readings.merge(
        lookup, on="sensor_id", how="left", validate="many_to_one"
    )


def room_report_pandas(readings: pd.DataFrame, rooms: pd.DataFrame) -> pd.DataFrame:
    grouped = join_rooms(readings, rooms).groupby(
        "room", sort=False, dropna=False, as_index=False
    )
    return grouped.agg(
        n=("temp", "size"), mean=("temp", "mean"), spread=("temp", "std")
    )


def nearest_room(
    temps: NDArray[np.float64], means: NDArray[np.float64]
) -> NDArray[np.intp]:
    assert temps.ndim == 1 and means.ndim == 1 and means.size > 0
    gap = np.abs(temps[:, np.newaxis] - means)  # (m, 1) - (k,) -> (m, k)
    assert gap.shape == (temps.size, means.size)
    return np.argmin(gap, axis=1)  # (m,)


def suggest_rooms(readings: pd.DataFrame, rooms: pd.DataFrame) -> list[str]:
    joined = join_rooms(readings, rooms)
    known = room_report_pandas(readings, rooms).dropna(subset=["room"])
    means = known["mean"].to_numpy(dtype="float64")
    names = known["room"].to_numpy()
    temps = joined.loc[joined["room"].isna(), "temp"].to_numpy(dtype="float64")
    return names[nearest_room(temps, means)].tolist()


if __name__ == "__main__":
    r, m = pd.DataFrame(READINGS), pd.DataFrame(ROOMS)
    print(room_report_pandas(r, m))
    print(suggest_rooms(r, m))
```
>
> `test_report.py`:
>
> 
>
```python
import numpy as np
import pandas as pd
import polars as pl

from report import (
    READINGS, ROOMS, nearest_room, room_report_pandas, suggest_rooms,
)


def test_report_matches_polars() -> None:
    expected = (
        pl.DataFrame(READINGS)
        .join(pl.DataFrame(ROOMS), on="sensor_id", how="left",
              validate="m:1", maintain_order="left")
        .group_by("room", maintain_order=True)
        .agg(n=pl.len(), mean=pl.col("temp").mean(),
             spread=pl.col("temp").std())
    )
    result = room_report_pandas(pd.DataFrame(READINGS), pd.DataFrame(ROOMS))
    rooms = [None if pd.isna(v) else v for v in result["room"]]
    assert rooms == expected["room"].to_list()
    for name in ["n", "mean", "spread"]:
        np.testing.assert_allclose(
            result[name].to_numpy(), expected[name].to_numpy()
        )


def test_nearest_room_non_square() -> None:
    result = nearest_room(np.array([99.0, 25.0, 31.0]), np.array([32.0, 21.0]))
    np.testing.assert_array_equal(result, np.array([0, 1, 0]))


def test_suggest_rooms() -> None:
    result = suggest_rooms(pd.DataFrame(READINGS), pd.DataFrame(ROOMS))
    assert result == ["lab", "attic", "lab"]
```
>
> The report rows are `lab` (n=2, mean 32, spread 2.828), `attic` (2, 21, 1.414) and missing (3, 51.667, 41.101).
>
> **Why the kernel works:** adding an axis makes every temperature meet every room mean. `axis=1` then collapses the room dimension, leaving one index per reading. Indexing `names` with those integers turns positions into room names.
>
> **C.** The shapes are:
>
| Expression | Shape |
| --- | --- |
| `temps` | `(3, 1)` |
| `temps[:, np.newaxis]` | `(3, 1, 1)` |
| `gap` | `(3, 1, 2)` |
| `np.argmin(gap, axis=1)` | `(3, 2)` |
| `names[that_result]` | `(3, 2)` |
>
> `axis=1` now has length 1, so every index is 0 and every entry says `lab`. No error is raised. The `temps.ndim == 1` assertion stops this at the function boundary.

**Pass criteria:** your files run with `python report.py`, `pytest` passes, and you can explain every `sort`, `dropna`, shape and divisor choice without looking back.

### Retention Anchors

**Core primitives**

- `merge` is the join, `groupby(...).agg` gives one row per group, `transform` gives one value per original row, and `assign` returns a new frame with added columns.
- `to_numpy` crosses from labeled table to positional array. `df["a"]` gives `(n,)`, and `df[["a"]]` gives `(n, 1)`.

**Cause and effect**

- Null lookup key + Pandas `merge` → null rows take that row's values.
- Missing group key + default `groupby` → rows disappear from totals.
- Default `np.std` on data a frame would treat as a sample → a smaller spread.
- `apply` with your own function on `axis=1` → one Python call per row.
- `(n, 1)` minus `(n,)` → a silent `(n, n)` result.

**Boundary conditions**

- Matching Polars is right only when the Polars behavior is what the specification asks for.
- A correct row count does not prove that rows matched correctly.
- With $n = 1$, the $n-1$ standard deviation is undefined.
- Defaults can change between library versions, so state the important ones in code and test them.
