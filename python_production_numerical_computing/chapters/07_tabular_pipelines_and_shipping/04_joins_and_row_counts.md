## Joins and Row Counts

### Advance Organizer

So far you have worked inside **one** table: reading it, filtering rows, adding columns, and computing per-group values with `group_by` and `over`. Real data is usually split across tables. Orders live in one and customer details in another.

A **join** builds a new table by gluing rows of two tables side by side wherever they agree on a shared value.

| Step | Question it answers |
| --- | --- |
| `filter` | Which rows do I keep? |
| `over` | What does this row's group look like? (row count unchanged) |
| **join** | What does *another table* know about this row? (row count **can change**) |
| Next unit | What do I do about the empty cells this can create? |

The danger is that a join can silently duplicate rows. Your totals become wrong and nothing crashes.

This unit uses Polars. Install it in your virtual environment with `python -m pip install polars numpy pytest mypy ruff`. The code here was run on Polars 2.2.0.

### Entry Prediction

> [!question] Commit before reading on  
> You have 4 orders. You glue each one to the customer rows that have the same `cust_id`, and you keep every order.
>
| order_id | cust_id | amount |
| --- | --- | --- |
| 101 | 1 | 20 |
| 102 | 2 | 35 |
| 103 | 1 | 15 |
| 104 | 4 | 50 |
>
| cust_id | city |
| --- | --- |
| 1 | Oslo |
| 1 | Quito |
| 2 | Lima |
| 3 | Cairo |
>
> How many rows come out? What is the sum of `amount` in the result? Write both numbers down.

> [!check]- Answer & Why  
> **6 rows, and the amounts sum to 155.** The true total is 20 + 35 + 15 + 50 = **120**.
>
> Customer 1 has two rows, so orders 101 and 103 each come out twice. Their amounts are counted twice. If you answered 4, the rest of this unit is aimed at exactly that intuition.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: match by hand

Start with a **clean** customers table, where each customer appears once: (1, Oslo), (2, Lima), (3, Cairo).

Call `orders` the **left table** and `customers` the **right table**. A **match** is one left row paired with one right row that has the same value. For each order, count its matches and call that number $m$.

| order_id | cust_id | matching customer rows | $m$ |
| --- | --- | --- | --- |
| 101 | 1 | Oslo | 1 |
| 102 | 2 | Lima | 1 |
| 103 | 1 | Oslo | 1 |
| 104 | 4 | none | 0 |

The **join key** is the column (or columns) whose equal values decide what matches. Here it is `cust_id`.

#### Three kinds of join

The only difference between them is what happens to a left row, depending on $m$.

| Kind | Keeps | Right columns added? | Rows here |
| --- | --- | --- | --- |
| **inner** | matched pairs only | yes | 3 (104 is dropped) |
| **left** | matched pairs, plus unmatched left rows | yes | 4 (104 has an empty city) |
| **anti** | left rows with **no** match | no | 1 (only 104) |

An empty cell prints as `null`, which is Polars' marker for "no value here".

```python
import polars as pl

orders = pl.DataFrame(
    {"order_id": [101, 102, 103, 104],
     "cust_id": [1, 2, 1, 4],
     "amount": [20, 35, 15, 50]}
)
customers = pl.DataFrame(
    {"cust_id": [1, 2, 3], "city": ["Oslo", "Lima", "Cairo"]}
)

for how in ("inner", "left", "anti"):
    out = orders.join(customers, on="cust_id", how=how)
    print(how, out.height)  # .height is the number of rows
```

This prints `inner 3`, `left 4`, `anti 1`. Customer 3 never appears, because all three kinds here start from the orders.

#### Naming the key

| Situation | How to write it |
| --- | --- |
| Same column name on both sides | `on="cust_id"` |
| Different names | `left_on="sensor", right_on="sensor_id"` |
| The key is a combination of columns | `on=["store", "item"]` |

#### Now add the duplicate

Give customer 1 a second row, (1, Quito). Each solid arrow below is **one output row** of an inner join.

```mermaid
flowchart LR
    A["order 101, key 1"] --> X["customer 1, Oslo"]
    A --> Y["customer 1, Quito"]
    B["order 102, key 2"] --> Z["customer 2, Lima"]
    C["order 103, key 1"] --> X
    C --> Y
    D["order 104, key 4"] -.-> N["no match"]
```

The values of $m$ are now 2, 1, 2, 0.

- **Inner:** 2 + 1 + 2 + 0 = **5** rows.
- **Left:** order 104 still gets one row, so 2 + 1 + 2 + 1 = **6** rows.
- **Anti:** only order 104, so **1** row.

This is **row multiplication**, also called **fan-out**: one left row becomes several output rows because its key is repeated on the right.

#### Abstract rule

Let $m_i$ be the number of right rows matching left row $i$. The symbol $\sum_i$ means "add up over every left row".

$$
\text{inner}=\sum_i m_i \qquad \text{left}=\sum_i \max(m_i, 1) \qquad \text{anti}=\text{number of rows with } m_i=0
$$

Two consequences follow:

- It is always true that **left = inner + anti**.
- If the right key is **unique** (no value appears twice), every $m_i$ is 0 or 1. Then a left join has exactly as many rows as the left table.

### First-Principles Mechanism & Misconceptions

#### Why does a join duplicate rows?

A join returns one row per match. When customer 1 is listed in both Oslo and Quito, Polars has no rule for choosing between them, so it keeps both pairs.

Compare this with the dictionaries you used for lookup. A dictionary holds **one** value per key, so `city[1] = "Quito"` silently overwrites Oslo. A join keeps **every** value. A dictionary loses information, while a join multiplies rows.

#### Worked example: a guarded join module

Save this as `orders_city.py`.

```python
"""Attach a city to every order and refuse silent row multiplication."""

import polars as pl

def repeated_keys(table: pl.DataFrame, key: str) -> list[int]:
    """Return the key values that appear on more than one row."""
    counts = table.group_by(key).agg(pl.len().alias("n"))  # pl.len(): rows per group
    return sorted(counts.filter(pl.col("n") > 1)[key].to_list())

def attach_city(orders: pl.DataFrame, customers: pl.DataFrame) -> pl.DataFrame:
    """Return exactly one output row per order, in the order of `orders`."""
    bad = repeated_keys(customers, "cust_id")
    if bad:  # a non-empty list counts as True
        raise ValueError(f"customers repeats cust_id: {bad}")
    out = orders.join(
        customers,
        on="cust_id",
        how="left",
        validate="m:1",
        maintain_order="left",
    )
    assert out.height == orders.height, "left join changed the row count"
    return out

def orders_without_customer(
    orders: pl.DataFrame, customers: pl.DataFrame
) -> pl.DataFrame:
    """Return the orders whose cust_id is absent from `customers`."""
    return orders.join(customers, on="cust_id", how="anti", maintain_order="left")

if __name__ == "__main__":
    orders = pl.DataFrame(
        {"order_id": [101, 102, 103, 104],
         "cust_id": [1, 2, 1, 4],
         "amount": [20, 35, 15, 50]}
    )
    customers = pl.DataFrame(
        {"cust_id": [1, 2, 3], "city": ["Oslo", "Lima", "Cairo"]}
    )
    print(attach_city(orders, customers))
    print(orders_without_customer(orders, customers))
```

#### Why there are three guards

| Line | Job |
| --- | --- |
| `repeated_keys` then `raise` | Rejects bad input and **names the guilty keys** |
| `validate="m:1"` | Built-in check. "m:1" means many-to-one: left keys may repeat, right keys may not. Other choices are `1:1`, `1:m`, and the unchecked default `m:m` |
| `assert out.height == ...` | States the function's promise about its output [docs.pola.rs](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.join.html) |

In this module your own check fires first. `validate` is the one-line alternative when you don't need the key names; on failure it raises `pl.exceptions.ComputeError`.

Test it in `test_orders_city.py`:

```python
import polars as pl
import pytest

from orders_city import attach_city

def test_keeps_one_row_per_order() -> None:
    orders = pl.DataFrame({"order_id": [101, 102, 103], "cust_id": [1, 1, 4]})
    customers = pl.DataFrame({"cust_id": [1, 2], "city": ["Oslo", "Lima"]})
    out = attach_city(orders, customers)
    assert out["order_id"].to_list() == [101, 102, 103]
    assert out["city"].to_list() == ["Oslo", "Oslo", None]  # None is null in Python

def test_rejects_repeated_customer() -> None:
    orders = pl.DataFrame({"order_id": [101], "cust_id": [1]})
    customers = pl.DataFrame({"cust_id": [1, 1], "city": ["Oslo", "Quito"]})
    with pytest.raises(ValueError, match="repeats cust_id"):
        attach_city(orders, customers)
```

#### Misconception 1: "A left join keeps the left table's row count"

> [!question] Predict  
> A left table has 1,000 rows. You left-join a right table. What can you say for certain about the output's row count?

> [!check]- Answer & Why  
> **Refute:** The opening example turned 4 rows into 6 with a left join.
>
> **Repair:** You can only say it has **at least** 1,000 rows, because $\max(m_i, 1) \ge 1$. It has exactly 1,000 only if no left row has two or more matches. A unique right key guarantees that.

#### Misconception 2: "A left join keeps the left table's row order"

> [!question] Predict  
> The left keys are `[1, 5, 9, 100000, 3]`. The right table holds 1 to 200,000 counting **downward**. You join without mentioning order. What order comes out?

> [!check]- Answer & Why  
> **Refute:** You cannot know from the code. In a test run on Polars 2.2.0, an **inner** join returned `[100000, 9, 5, 3, 1]`, the right table's order. A left join kept the left order in that test, but this was luck you cannot rely on.
>
> The documentation says that without a requested order, results may be ordered differently between Polars versions or even between runs. The 2.0 upgrade guide also warns that the newer streaming engine does not guarantee join row order. (An engine is the internal machinery that does the work.) Older tutorials that promise left-join order are out of date.  
> [docs.pola.rs](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.join.html)[docs.pola.rs](https://docs.pola.rs/releases/upgrade/2/)  
> **Repair:** Ask for it with `maintain_order="left"`.

#### Boundary conditions

| Condition | What happens |
| --- | --- |
| Key dtypes differ, such as integer on one side and text on the other | Raises `SchemaError`. Fix the dtypes when reading the CSV. |
| Text keys differ slightly, such as `"A1"` and `"a1"` | **No error.** They simply do not match. An anti join exposes them. |
| A key is `null` | By default it matches nothing. |
| Right table repeats a key that no left row uses | Row count is unaffected, but `validate="m:1"` still raises. |
| Both tables have a non-key column named `x` | The right one is renamed `x_right`. |
| Anti join with `validate="m:1"` | Not supported. An anti join cannot multiply rows anyway. [docs.pola.rs](https://docs.pola.rs/api/python/version/1/reference/dataframe/api/polars.DataFrame.join.html) |

Polars has other join kinds too. This unit uses only inner, left, and anti.

#### Faded example 1: fill the blanks

> [!question] Sensors  
> Each reading should gain its room. Every reading must survive, in order.
>
> 
>
```python
readings = pl.DataFrame({"reading_id": [1, 2, 3, 4, 5],
                         "sensor": ["a", "b", "a", "z", "b"]})
sensors = pl.DataFrame({"sensor_id": ["a", "b", "c"],
                        "room": ["lab", "hall", "roof"]})
out = readings.join(
    sensors,
    left_on=____, right_on=____,
    how=____, validate=____, maintain_order=____,
)
```
>
> Fill the blanks. Then predict the row counts for your join, for an inner join, and for an anti join.

> [!check]- Answer & Why
>
> 
>
```python
out = readings.join(
    sensors,
    left_on="sensor", right_on="sensor_id",
    how="left", validate="m:1", maintain_order="left",
)
```
>
> Matches per reading are 1, 1, 1, 0, 1. So **left = 5, inner = 4, anti = 1** (sensor `z`).
>
> `left` keeps every reading, `m:1` demands one row per sensor, and many readings may share a sensor. The output keeps the key column `sensor` and drops `sensor_id`. Sensor `c` is unused.

#### Faded example 2: shape debugging

You can check the counting rule with NumPy by comparing **every** left key with **every** right key. This is the all-pairs broadcasting pattern.

> [!question] Find the bug
>
> 
>
```python
import numpy as np

left_keys = np.array([1, 2, 1, 4])
right_keys = np.array([1, 1, 2, 3])
matches = left_keys == right_keys
per_left = matches.sum(axis=1)
```
>
> 1. What are the shape and contents of `matches`?
> 2. What happens on the last line?
> 3. What would happen if `right_keys` had 5 items?
> 4. Rewrite the comparison and give every intermediate shape.

> [!check]- Answer & Why
>
> 1. Shape `(4,)`, contents `[True, False, False, False]`. It compared position with position and raised no error. Equal lengths hid the bug.
> 2. `AxisError`: axis 1 does not exist in a 1-D array.
> 3. `ValueError`: shapes `(4,)` and `(5,)` cannot be broadcast together.
> 4. Put the two arrays on different axes. This version uses 5 right keys, so a swapped axis cannot hide.
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def count_rows(
    left_keys: NDArray[np.int64], right_keys: NDArray[np.int64]
) -> tuple[int, int, int]:
    """Return (inner, left, anti). For tiny arrays only."""
    # (L, 1) == (1, R) -> (L, R)
    matches = left_keys[:, np.newaxis] == right_keys[np.newaxis, :]
    assert matches.shape == (left_keys.size, right_keys.size)
    per_left = matches.sum(axis=1)  # (L,)
    assert per_left.shape == (left_keys.size,)
    inner = int(per_left.sum())
    left = int(np.where(per_left == 0, 1, per_left).sum())
    anti = int((per_left == 0).sum())
    return inner, left, anti


left_keys = np.array([1, 2, 1, 4])
right_keys = np.array([1, 1, 2, 3, 3])
assert count_rows(left_keys, right_keys) == (5, 6, 1)
```
>
> `matches` holds L × R booleans. That is fine for a reference check, but far too much memory for two large tables.

### Contrasting Cases

The left keys stay `[1, 2, 1, 4]` throughout. Only the right keys change.

| Case | Right keys | inner | left | anti | Lesson |
| --- | --- | --- | --- | --- | --- |
| A | `[1, 2, 3]` | 3 | 4 | 1 | Left repeats key 1. This is normal many-to-one. |
| B | `[1, 1, 2, 3]` | **5** | **6** | 1 | A **used** key repeats on the right: fan-out. |
| C | `[1, 2, 3, 3]` | 3 | 4 | 1 | An **unused** key repeats: no fan-out today. |
| D | `[1, 2, 3, 4]` | 4 | 4 | 0 | Every order matches, so inner equals left. |

**Composite keys.** Suppose prices depend on store **and** item. Joining on `item` alone would pair a sale in store N with store S's price as well. Uniqueness must be judged on the **whole combination**.

**Non-examples (these are not joins):**

- `pl.col("amount").sum().over("cust_id")` adds a column computed from the same table. The row count never changes.
- `np.concatenate` puts arrays end to end. It never looks for matching values.

### Exit Check (Unassisted Production)

Close the material above before starting.

> [!question] 1. Mechanism recall  
> Explain in two sentences why a left join can return more rows than its left table. Then state how to compute inner, left, and anti counts from the values $m_i$.

> [!check]- Answer & Why  
> A join emits one row for each matching pair. If a left row's key appears $k \ge 2$ times on the right, that left row appears $k$ times.
>
> Inner is the sum of $m_i$. Left is the sum of $\max(m_i, 1)$. Anti is the number of rows with $m_i = 0$.

> [!question] 2. Discrimination  
> Left keys are `[7, 7, 8]` and right keys are `[7, 8, 8, 9]`.
>
> 1. Give the inner, left, and anti counts.
> 2. Which duplicate causes fan-out?
> 3. A colleague says, "My inner join's height equals the left table's height, so there was no fan-out." Is that a valid check?

> [!check]- Answer & Why
>
> 1. The values of $m$ are 1, 1, 2, so **inner 4, left 4, anti 0**.
> 2. The repeated **8 on the right**. The repeated 7 on the left is harmless.
> 3. **No.** Dropped rows can cancel duplicated ones. With left `[1, 2]` and right `[1, 1]`, $m$ is 2, 0. The inner height is 2, the same as the left table, yet row 1 was duplicated and row 2 vanished. Check right-key uniqueness instead. For a **left** join, equal heights do rule out fan-out, because no row can be dropped.

> [!question] 3. Novel transfer: write a module from a blank file  
> Write `attach_price.py` containing `attach_price(sales, prices)`, fully annotated.
>
> - Both tables have `store` and `item`. `prices` also has `price`.
> - Return one row per sale, in sales order. Unmatched sales stay.
> - Raise `ValueError` showing any repeated `(store, item)` pair.
>
> Then write two tests: one for correct matching, one for rejection. Run `python -m pytest -q`, `mypy .`, and `ruff check .`.

> [!check]- Answer & Why  
> `attach_price.py`
>
> 
>
```python
"""Attach a price to each sale using the (store, item) pair."""

import polars as pl

KEYS = ["store", "item"]


def attach_price(sales: pl.DataFrame, prices: pl.DataFrame) -> pl.DataFrame:
    """Return one row per sale, in sales order, with a price column."""
    counts = prices.group_by(KEYS).agg(pl.len().alias("n"))
    bad = counts.filter(pl.col("n") > 1).select(KEYS)
    if bad.height > 0:
        # .rows() gives a list of tuples, one per row
        raise ValueError(f"prices repeats (store, item): {sorted(bad.rows())}")
    out = sales.join(
        prices, on=KEYS, how="left", validate="m:1", maintain_order="left"
    )
    assert out.height == sales.height, "left join changed the row count"
    return out
```
>
> `test_attach_price.py`
>
> 
>
```python
import polars as pl
import pytest

from attach_price import attach_price

SALES = pl.DataFrame({"store": ["S", "N", "S"], "item": ["tea", "tea", "jam"]})


def test_matches_on_both_columns() -> None:
    prices = pl.DataFrame(
        {"store": ["N", "S"], "item": ["tea", "tea"], "price": [3, 4]}
    )
    out = attach_price(SALES, prices)
    assert out["price"].to_list() == [4, 3, None]


def test_rejects_repeated_pair() -> None:
    prices = pl.DataFrame(
        {"store": ["N", "N"], "item": ["tea", "tea"], "price": [3, 9]}
    )
    with pytest.raises(ValueError, match="repeats"):
        attach_price(SALES, prices)
```
>
> **Why:** Grouping on both columns tests uniqueness of the combination. The first test uses a sales order that differs from the price order, so it checks both matching and ordering.

> [!question] 4. Spiral link: predict counts with a dictionary  
> Without Polars or NumPy, write `predict_rows(left: list[int], right: list[int]) -> tuple[int, int, int]` returning `(inner, left, anti)`. Use count-by-key. Include asserts for an empty left list and an empty right list.

> [!check]- Answer & Why
>
> 
>
```python
def predict_rows(left: list[int], right: list[int]) -> tuple[int, int, int]:
    """Return (inner, left, anti) row counts."""
    counts: dict[int, int] = {}
    for key in right:
        counts[key] = counts.get(key, 0) + 1
    inner = left_total = anti = 0
    for key in left:
        m = counts.get(key, 0)
        inner += m
        left_total += max(m, 1)
        if m == 0:
            anti += 1
    return inner, left_total, anti


assert predict_rows([1, 2, 1, 4], [1, 1, 2, 3]) == (5, 6, 1)
assert predict_rows([], [1]) == (0, 0, 0)
assert predict_rows([1], []) == (0, 1, 1)
```
>
> **Why:** `counts.get(key, 0)` is exactly $m_i$. A join is a key lookup that keeps every match, so counting the right keys is all you need to predict its size.

### Retention Anchors

**Primitives**

- **Join key:** the column or columns whose equal values create matches.
- **inner:** matches only. **left:** matches plus unmatched left rows. **anti:** unmatched left rows only.
- **Fan-out:** one left row becomes several because the right key repeats.

**Causal edges**

- Right key repeats and is used → extra rows → inflated sums.
- Right key unique → left join height equals left table height.
- `validate="m:1"` → repeated right keys raise an error instead of passing silently.
- Order requested with `maintain_order` → order you can rely on.

**Refuted**

- ~~A left join keeps the left row count.~~ It keeps **at least** that many.
- ~~A left join keeps the left row order.~~ Only if you ask for it.
