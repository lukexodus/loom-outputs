## Group-By and Windows

### Advance Organizer

In the previous unit you used **expressions** (descriptions of a column calculation, such as `pl.col("amount") * 2`) to select, derive and filter. Those questions were about single rows or whole columns. This unit answers **"per something"** questions:

- What is the total for **each stall**?
- How far is **each sale** from **its own stall's** average?

The first question shrinks the table to one row per stall. The second keeps every sale and adds group information beside it. Joins, the next unit, will combine two tables. Here there is only one.

**Refresher:** a mean is the sum divided by the count, and a deviation is a value minus the mean.

**Setup:** run `python -m pip install polars numpy` inside your virtual environment. The code here was run with Polars 2.2.0 and NumPy 2.5.4.

### Entry Prediction

| row | stall | amount |
| --- | --- | --- |
| 0 | B | 10 |
| 1 | A | 4 |
| 2 | B | 20 |
| 3 | C | 7 |
| 4 | A | 8 |
| 5 | B | 30 |

> [!question] Commit before reading on
>
> 1. A "total per stall" table has how many rows?
> 2. If you add each sale's stall average as a new column, how many rows are there?
> 3. Is the average of the three stall averages equal to the average of all six sales?

> [!check]- Answer & Why
>
> 1. **Three**, one for each distinct stall.
> 2. **Six**. Adding information to a sale does not remove any sale.
> 3. **No**. The stall averages are 20, 6 and 7, and their average is 11. The average of all six sales is 79 / 6 ≈ 13.17. Stall B has three sales, but averaging the averages gives it the same weight as C, which has one.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: make piles by hand

Imagine six paper receipts. Put them into one pile per stall, then work on each pile separately.

| stall (the **key**) | original rows | amounts | total | count | mean |
| --- | --- | --- | --- | --- | --- |
| B | 0, 2, 5 | 10, 20, 30 | 60 | 3 | 20 |
| A | 1, 4 | 4, 8 | 12 | 2 | 6 |
| C | 3 | 7 | 7 | 1 | 7 |

A **key** is the value that decides which pile a row goes into. A **group** is one pile. This procedure is called **split-apply-combine**:

1. **Split** the rows by key.
2. **Apply** a calculation to each group.
3. **Combine** the results into one output.

#### Representational: two ways to combine

```mermaid
flowchart TD
    T["6 sales rows"] --> S{"Split by stall"}
    S --> B["B: 10, 20, 30"]
    S --> A["A: 4, 8"]
    S --> C["C: 7"]
    B --> M["Apply mean: B=20, A=6, C=7"]
    A --> M
    C --> M
    M --> G["group_by + agg: 3 rows, one per stall"]
    M --> W["over: 6 rows, each gets its stall's mean"]
    T -. "original row positions" .-> W
```

The split and apply steps are the same. Only the **combine** step differs.

#### Code: the same two results

```python
import polars as pl

sales = pl.DataFrame(
    {
        "stall": ["B", "A", "B", "C", "A", "B"],
        "amount": [10, 4, 20, 7, 8, 30],
    }
)

# One row per group
per_stall = sales.group_by("stall", maintain_order=True).agg(
    total=pl.col("amount").sum(),
    n=pl.len(),
    mean=pl.col("amount").mean(),
)

# One row per original row
per_sale = sales.with_columns(
    stall_mean=pl.col("amount").mean().over("stall")
)
```

- `group_by("stall")` performs the split.
- `agg(...)` means **aggregate**: reduce many values in each group to a summary. `total=...` names the output column.
- `pl.len()` counts the rows in a group.
- `maintain_order=True` asks for groups in the order their keys first appear.
- `.over("stall")` makes a **window expression**. The "window" is the set of rows a calculation may look at, here the rows with the same stall as the current row.

`per_stall`:

| stall | total | n | mean |
| --- | --- | --- | --- |
| B | 60 | 3 | 20.0 |
| A | 12 | 2 | 6.0 |
| C | 7 | 1 | 7.0 |

`per_sale`:

| stall | amount | stall_mean |
| --- | --- | --- |
| B | 10 | 20.0 |
| A | 4 | 6.0 |
| B | 20 | 20.0 |
| C | 7 | 7.0 |
| A | 8 | 6.0 |
| B | 30 | 20.0 |

#### Abstract rule

For a table with $n$ rows and $g$ distinct keys:

| operation | output rows | what output row $i$ holds |
| --- | --- | --- |
| `group_by(key).agg(f)` | $g$ | the key of group $i$, and `f` of that group |
| `with_columns(f.over(key))` | $n$ | original row $i$, plus `f` of the group that row belongs to |

### Worked Example: a typed, tested module

Save this as `stall_stats.py` and run `python stall_stats.py`.

```python
"""Per-stall sales statistics."""

import polars as pl

def summarize(sales: pl.DataFrame) -> pl.DataFrame:
    """One row per stall, in order of first appearance."""
    return sales.group_by("stall", maintain_order=True).agg(
        total=pl.col("amount").sum(),
        n=pl.len(),
        mean=pl.col("amount").mean(),
    )

def annotate(sales: pl.DataFrame) -> pl.DataFrame:
    """Every sale, plus its stall mean and its distance from that mean."""
    stall_mean = pl.col("amount").mean().over("stall")
    return sales.with_columns(
        stall_mean=stall_mean,
        diff=pl.col("amount") - stall_mean,
    )

if __name__ == "__main__":
    sales = pl.DataFrame(
        {
            "stall": ["B", "A", "B", "C", "A", "B"],
            "amount": [10, 4, 20, 7, 8, 30],
        }
    )
    per_stall = summarize(sales)
    per_sale = annotate(sales)

    assert per_stall.rows() == [
        ("B", 60, 3, 20.0),
        ("A", 12, 2, 6.0),
        ("C", 7, 1, 7.0),
    ]
    assert per_sale["diff"].to_list() == [-10.0, -2.0, 0.0, 0.0, 2.0, 10.0]
    print(per_stall)
    print(per_sale)
```

| step | why |
| --- | --- |
| Two functions | The two results have different row counts, so they are different tables. |
| `stall_mean = ...` stored in a variable | An expression is only a description, so you can reuse it in two places. |
| `diff` does not use `pl.col("stall_mean")` | Columns created in one `with_columns` call cannot see each other. |
| `.rows()` in the assert | It returns a list with one tuple per row, which is easy to compare. |
| `per_sale["diff"].to_list()` | It takes one column and turns it into a plain Python list. |
| Exact `==` on decimals | Safe for these small whole-number results. In general, compare with a tolerance. |

### Faded Example

> [!question] Fill the four blanks, then predict both results
>
> 
>
```python
top = sales.group_by("stall", ______=True).______(
    largest=pl.col("amount").______()
)
shares = sales.with_columns(
    share=pl.col("amount") / pl.col("amount").sum().______("stall")
)
```

> [!check]- Answer & Why  
> The blanks are `maintain_order`, `agg`, `max`, `over`.
>
> `top` has three rows: B 30, A 8, C 7. It asks for one answer per stall.
>
> `shares` has six values: 1/6, 1/3, 1/3, 1, 2/3, 1/2. Each sale is divided by **its stall's** total (60, 12 or 7). The numerator has no `over` because it is each row's own amount.

### First-Principles Mechanism & Misconceptions

#### Why the row counts differ

An **aggregation** such as `sum` or `mean` turns many values into one. `group_by().agg()` writes that one value once per group. `over` computes the same value, then copies it back to every row position that belongs to the group. So `over` can sit beside the original columns: the lengths match.

#### Misconception 1: "Groups come back in row order"

**Predict.** Without `maintain_order=True`, will the stalls always come out as B, A, C?

```python
orders = set()
for _ in range(200):
    result = sales.group_by("stall").agg(n=pl.len())
    orders.add(tuple(result["stall"].to_list()))
print(orders)
```

**Refute.** When I ran this, all six possible orders of A, B and C appeared. Your run may differ. The Polars 2.0 upgrade guide names `group_by` among operations whose row order is not guaranteed, and says to pass `maintain_order` if your code relies on it. [docs.pola.rs](https://docs.pola.rs/releases/upgrade/2/)

**Repair.** If position matters, write `maintain_order=True`. It gives **first-appearance** order (B, A, C), not alphabetical order. A test that happens to pass once proves nothing about order.

#### Misconception 2: "The mean of group means is the overall mean"

**Predict.** Do these print the same number?

```python
print(per_stall["mean"].mean())
print(sales["amount"].mean())
```

**Refute.** They print `11.0` and about `13.17`.

**Repair.** Weight each group mean by its count:

$$
\frac{3(20) + 2(6) + 1(7)}{3 + 2 + 1} = \frac{79}{6} \approx 13.17
$$

The two are always equal when all groups have the same size. With unequal sizes they usually differ, though they can match by coincidence.

#### Boundary conditions

- `maintain_order` matters for `group_by`. The `over` results above stay attached to their original rows without it.
- Inside `agg`, an expression that does not reduce, such as plain `pl.col("amount")`, gives a **list** of values per group, not a number.
- `over` does not rename anything. `with_columns(pl.col("amount").mean().over("stall"))` **replaces** `amount` with the means. Give the result a new name.
- This unit assumes every key and amount is present. Missing values come later.

### See the Shapes: group-by as broadcasting

This NumPy version is a cross-check that exposes the mechanism. Use Polars for the real table.

```python
import numpy as np

keys = np.array(["B", "A", "B", "C", "A", "B"])                # (6,)
amounts = np.array([10, 4, 20, 7, 8, 30], dtype=np.float64)    # (6,)
groups = np.array(["B", "A", "C"])                             # (3,)

mask = keys[:, np.newaxis] == groups          # (6,1) vs (3,) -> (6,3)
totals = (mask * amounts[:, np.newaxis]).sum(axis=0)           # (3,)
counts = mask.sum(axis=0)                                      # (3,)
means = totals / counts                                        # (3,)
per_row = mask @ means                        # (6,3) @ (3,) -> (6,)
```

`mask[i, j]` answers "does row `i` belong to group `j`?" Summing down `axis=0` removes the row dimension, like `agg`. Each mask row contains exactly one `True`, so `mask @ means` picks that row's group mean, like `over`.

The mask holds $n \times g$ entries, so it becomes expensive when there are many rows and many groups.

> [!question] Shape debugging 1  
> What happens with `mask * amounts`?

> [!check]- Answer & Why  
> It raises `ValueError`: shapes `(6,3)` and `(6,)` cannot be broadcast. Shapes are compared from the right, so 3 is matched with 6. `amounts[:, np.newaxis]` has shape `(6,1)`, which lines up rows with rows and stretches across the three groups.

> [!question] Shape debugging 2  
> What shape and values does `(mask * amounts[:, np.newaxis]).sum(axis=1)` give?

> [!check]- Answer & Why  
> Shape `(6,)`, values `[10, 4, 20, 7, 8, 30]`. `axis=1` collapses the **groups**, not the rows, so you get the original amounts back. No error appears. `assert totals.shape == groups.shape` would catch it.

### Contrasting Cases

All four use the same six sales.

| code | rows out | result |
| --- | --- | --- |
| `group_by("stall").agg(m=pl.col("amount").mean())` | 3 | one mean per stall |
| `with_columns(m=pl.col("amount").mean().over("stall"))` | 6 | each row gets its stall's mean |
| `with_columns(m=pl.col("amount").mean())` | 6 | **non-example of grouping:** every row gets 13.17 |
| `select(m=pl.col("amount").mean())` | 1 | **non-example of grouping:** the overall mean |

A window expression can also go inside `filter`:

```python
sales.filter(pl.col("amount") > pl.col("amount").mean().over("stall"))
```

This keeps `("A", 8)` and `("B", 30)`: the sales above their **own** stall's mean. C's only sale equals its mean, so it is not above it.

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Name the three steps of split-apply-combine. Then explain why `agg` and `over` give different row counts, and what `maintain_order=True` promises.

> [!check]- Answer & Why  
> Split rows by key, apply a calculation per group, combine the results. `agg` combines into one row per group. `over` sends each group's result back to that group's original rows. `maintain_order=True` returns groups in order of each key's first appearance.

> [!question] 2. Discrimination  
> Choose `group_by`, `over`, or neither:
>
> - (a) A report of revenue per stall.
> - (b) Mark every sale that is its stall's largest.
> - (c) Each sale as a fraction of all revenue.
> - (d) How many stalls had more than one sale?

> [!check]- Answer & Why
>
> - (a) `group_by` with `agg`, because the report has one row per stall.
> - (b) `over`: `pl.col("amount") == pl.col("amount").max().over("stall")`, because every sale stays.
> - (c) Neither: `pl.col("amount") / pl.col("amount").sum()`, because the denominator covers all rows.
> - (d) `group_by` with `agg(n=pl.len())`, then filter `n > 1`. The answer is two rows (B and A).

> [!question] 3. Novel transfer, from a blank file  
> Create `sensor_stats.py` with this data:
>
> - `sensor`: `["s2", "s1", "s2", "s1", "s3", "s2"]`
> - `value`: `[5, 40, 9, 60, 12, 10]`
>
> Write these typed functions, with asserts under a main guard:
>
> 1. `sensor_summary`: per sensor, in first-appearance order, the lowest, highest and standard deviation (divide by the count: `.std(ddof=0)`). Use `.min()` and `.max()`.
> 2. `above_own_mean`: keep readings above their own sensor's mean.
> 3. `group_means`: the per-sensor means in NumPy, using a broadcast mask and no loop. Assert the mask's shape.
>
> Before running, write down the expected rows and every array shape. Then run Python and your type checker.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np
import polars as pl
from numpy.typing import NDArray


def sensor_summary(readings: pl.DataFrame) -> pl.DataFrame:
    return readings.group_by("sensor", maintain_order=True).agg(
        lowest=pl.col("value").min(),
        highest=pl.col("value").max(),
        spread=pl.col("value").std(ddof=0),
    )


def above_own_mean(readings: pl.DataFrame) -> pl.DataFrame:
    return readings.filter(
        pl.col("value") > pl.col("value").mean().over("sensor")
    )


def group_means(
    keys: NDArray[np.str_],
    values: NDArray[np.float64],
    groups: NDArray[np.str_],
) -> NDArray[np.float64]:
    mask = keys[:, np.newaxis] == groups
    assert mask.shape == (keys.size, groups.size)
    totals = (mask * values[:, np.newaxis]).sum(axis=0)
    means: NDArray[np.float64] = totals / mask.sum(axis=0)
    return means


if __name__ == "__main__":
    sensors = ["s2", "s1", "s2", "s1", "s3", "s2"]
    numbers = [5, 40, 9, 60, 12, 10]
    readings = pl.DataFrame({"sensor": sensors, "value": numbers})

    summary = sensor_summary(readings)
    assert summary["sensor"].to_list() == ["s2", "s1", "s3"]
    assert summary["lowest"].to_list() == [5, 40, 12]
    assert summary["highest"].to_list() == [10, 60, 12]
    np.testing.assert_allclose(
        summary["spread"].to_list(), [2.1602469, 10.0, 0.0]
    )

    assert above_own_mean(readings).rows() == [
        ("s2", 9), ("s1", 60), ("s2", 10)
    ]

    means = group_means(
        np.array(sensors),
        np.array(numbers, dtype=np.float64),
        np.array(["s2", "s1", "s3"]),
    )
    np.testing.assert_allclose(means, [8, 50, 12])
```
>
> The means are 8, 50 and 12. The mask is `(6,3)`, `values[:, np.newaxis]` is `(6,1)`, and both `totals` and `means` are `(3,)`. The filter keeps original row order because it only removes rows. A group with one reading has zero spread, since its value equals its mean.

> [!question] 4. Spiral link  
> Without Polars, total the stall amounts using a dictionary. Which split-apply-combine steps does each part perform? Then find B's standard deviation by hand, dividing by the count.

> [!check]- Answer & Why
>
> 
>
```python
keys = ["B", "A", "B", "C", "A", "B"]
amounts = [10, 4, 20, 7, 8, 30]

groups: dict[str, list[int]] = {}
for key, amount in zip(keys, amounts):
    if key not in groups:
        groups[key] = []
    groups[key].append(amount)  # split

totals = {key: sum(values) for key, values in groups.items()}  # apply, combine
```
>
> The result is `{"B": 60, "A": 12, "C": 7}`. A dictionary keeps keys in insertion order.
>
> For B, the mean is 20 and the deviations are −10, 0 and 10. The standard deviation is $\sqrt{(100 + 0 + 100)/3} \approx 8.16$.

**Pass gate:** all four answered unaided, and `sensor_stats.py` written from blank with its asserts and type check passing. If the syntax would not come, rewrite it from blank after a break.

### Retention Anchors

**Primitives**

- `df.group_by(key, maintain_order=True).agg(name=expression)`
- `df.with_columns(name=expression.over(key))`
- `pl.len()` counts rows.

**Causal edges**

- Key → decides group membership.
- `agg` → one result row per group.
- `over` → group result copied to each member row, so the row count stays.
- Unequal group sizes → the mean of means can differ from the overall mean.

**Refuted**

- ~~Groups come out in row order.~~ Order must be requested.
- ~~Every mean counts the same.~~ Weight group means by group size.
