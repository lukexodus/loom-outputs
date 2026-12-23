## Polars Expressions: Select, Derive, Filter

### Advance Organizer

**Goal.** From a blank file, you will write code that picks columns, computes new ones and keeps matching rows. Before running it, you will predict the result's **schema** (column names and types) and **row count**.

**What you build on:**

- **DataFrames:** a DataFrame (here also called a *frame*) is a table of equal-length, named columns, each with one dtype (data type).
- **Universal functions:** one whole-array operation runs its loop in compiled code, which avoids the Python interpreter's work on every element.
- **Boolean masks:** an array of `True`/`False` values selects the positions marked `True`.

**When this procedure applies:** your data is in a Polars DataFrame, and each question is about columns ("which ones? computed how?") or rows ("which ones pass a test?").

**Setup.** In your virtual environment, run `python -m pip install polars numpy pytest`. The outputs here were checked with Polars 2.2.0 and Python 3.12.

**Running data.** Every table in this unit has a value in every cell.

```python
import polars as pl

orders = pl.DataFrame(
    {
        "item": ["pen", "bag", "mug", "lamp", "cap"],   # String
        "qty": [10, 1, 4, 2, 3],                        # Int64
        "price": [1.5, 40.0, 8.0, 25.0, 12.0],          # Float64
    }
)
```

`orders.shape` is `(5, 3)`, meaning 5 rows and 3 columns.

> [!question] Entry Prediction  
> The next line computes `qty * price` and calls the result `revenue`. What does the `print` show?
>
> 
>
```python
orders.with_columns((pl.col("qty") * pl.col("price")).alias("revenue"))
print(orders.shape)
```

> [!check]- Answer & Why  
> It prints `(5, 3)`.
>
> `with_columns` **returns a new frame** and leaves `orders` as it was. The line above builds that new frame and then discards it, because no name is bound to it. This is like `sorted(items)`, which returns a new list, as opposed to `items.sort()`, which changes the list in place.
>
> To keep the result, write `with_revenue = orders.with_columns(...)`.

---

### Conceptual Why + Worked Example

#### Step 1: One concrete column, and the slow way to get it

By hand, revenue is `10 × 1.5 = 15.0` for pens, `1 × 40.0 = 40.0` for bags, and so on. A first instinct is to write a row loop:

```python
revenue = []
for i in range(orders.height):          # height = number of rows
    revenue.append(orders["qty"][i] * orders["price"][i])
```

`orders["qty"]` is one column, which Polars calls a **Series**. The loop gives correct numbers, but Python fetches, multiplies and appends once per row. **A row loop is not the normal way to compute a column.**

#### Step 2: Describe the column instead

`pl.col("qty")` means "the column named `qty`, in whichever frame this is applied to". Combining such pieces makes an **expression**: a description of a column computation.

```python
recipe = pl.col("qty") * pl.col("price")
print(type(recipe).__name__)   # Expr
print(recipe)                  # [(col("qty")) * (col("price"))]
```

No multiplication has happened. Like a function you have defined but not called, `recipe` does work only when you hand it to a frame. Polars then receives the whole description and runs it over the columns in compiled code.

**Naming rule for this unit's arithmetic:** the result takes the name of the column on the left, here `qty`. Use `.alias("revenue")` to give it a new name.

#### Step 3: Hand the expression to one of three methods

A method call such as `orders.filter(...)` asks the frame to build a result.

| Method | Question it answers | Rows out | Columns out |
| --- | --- | --- | --- |
| `select` | Which columns make up the result? | Same as input for row-by-row math; 1 if every expression summarizes a column | Only those you list |
| `with_columns` | What do I add or replace? | Same as input | All old ones plus new ones; a matching name is replaced |
| `filter` | Which rows do I keep? | From 0 up to all | Same names and types as input |

A **predicate** is an expression that gives `True` or `False` for each row, such as `pl.col("qty") > 2`. It is what you pass to `filter`.

#### Step 4: Complete worked module

**Spec:** return the `item` and `revenue` of orders worth at least a given amount. Save this as `orders.py`.

```python
import polars as pl

def add_revenue(orders: pl.DataFrame) -> pl.DataFrame:
    """Return a new frame with a revenue column; the input is not changed."""
    return orders.with_columns(          # keep every column, because more work follows
        (pl.col("qty") * pl.col("price")).alias("revenue"),  # alias protects qty
    )

def big_orders(orders: pl.DataFrame, min_revenue: float) -> pl.DataFrame:
    """Return item and revenue for orders with revenue >= min_revenue."""
    return (                             # parentheses let the chain span lines
        add_revenue(orders)              # revenue must exist before we test it
        .filter(pl.col("revenue") >= min_revenue)  # >= includes the boundary
        .select("item", "revenue")       # trim columns last; a string names a column
    )

if __name__ == "__main__":
    orders = pl.DataFrame(
        {
            "item": ["pen", "bag", "mug", "lamp", "cap"],
            "qty": [10, 1, 4, 2, 3],
            "price": [1.5, 40.0, 8.0, 25.0, 12.0],
        }
    )
    print(big_orders(orders, 36.0))
    assert orders.columns == ["item", "qty", "price"]  # input unchanged
```

Run `python orders.py`:

```text
shape: (3, 2)
┌──────┬─────────┐
│ item ┆ revenue │
│ ---  ┆ ---     │
│ str  ┆ f64     │
╞══════╪═════════╡
│ bag  ┆ 40.0    │
│ lamp ┆ 50.0    │
│ cap  ┆ 36.0    │
└──────┴─────────┘
```

In the printout, `str` means String and `f64` means Float64.

#### Trace the shape at every step

```mermaid
flowchart TD
    A["orders: 5 x 3<br/>item, qty, price"]
    B["5 x 4<br/>item, qty, price, revenue"]
    C["3 x 4<br/>item, qty, price, revenue"]
    D["3 x 2<br/>item, revenue"]
    A -->|"with_columns: columns grow"| B
    B -->|"filter: rows shrink"| C
    C -->|"select: columns chosen"| D
    A -.->|"the name orders still refers to"| A2["the original 5 x 3 frame"]
```

#### Connect it to masks

The same filter in NumPy makes the hidden mask visible:

```python
import numpy as np

item = np.array(["pen", "bag", "mug", "lamp", "cap"])
revenue = np.array([15.0, 40.0, 32.0, 50.0, 36.0])
keep = revenue >= 36.0                 # shape (5,): F T F T T
print(item[keep], revenue[keep])       # each result has shape (3,)
```

With separate arrays, you must apply `keep` to each one. `filter` applies it to all columns together, so rows stay matched.

#### Predicting types and summaries

| Expression on these data | Result dtype |
| --- | --- |
| `pl.col("qty") * 2` | Int64 |
| `pl.col("qty") * pl.col("price")` | Float64 |
| `pl.col("qty") / 2` | Float64, even for whole-number answers |
| `pl.col("qty") // 2` | Int64 |
| `pl.col("qty") > 2` | Boolean |
| `pl.col("qty").sum()` | Int64 |
| `pl.col("qty").mean()` | Float64 |

A summary such as `.mean()` collapses a column to one value. Where that value goes depends on the method:

```python
orders.select(pl.col("price").mean())     # shape (1, 1): 17.3
orders.with_columns(
    (pl.col("price") - pl.col("price").mean()).alias("price_gap")
)                                         # shape (5, 4)
```

In the second call, the single mean is stretched across all 5 rows. This is the same idea as broadcasting a size-1 dimension in NumPy.

---

### Faded Example

**Spec:** add `pace` (minutes per km). Keep runs of at least 5 km with a pace of 6.0 or lower. Return only `runner` and `pace`.

```python
runs = pl.DataFrame(
    {
        "runner": ["Ana", "Ben", "Cy", "Dee"],
        "km": [5, 10, 8, 3],
        "minutes": [30.0, 55.0, 56.0, 15.0],
    }
)

def steady_runs(runs: pl.DataFrame) -> pl.DataFrame:
    return (
        runs
        .________(                                      # 1: keep all, add one
            (pl.col("minutes") / ________).________("pace"),   # 2, 3
        )
        .________((pl.col("km") >= 5) ___ (________))   # 4, 5, 6
        .________("runner", "pace")                     # 7
    )
```

> [!question] Fill the seven blanks  
> Also write the shape of `runs` and the shape after each of the three method calls.

> [!check]- Answer & Why
>
> 
>
```python
def steady_runs(runs: pl.DataFrame) -> pl.DataFrame:
    return (
        runs
        .with_columns(
            (pl.col("minutes") / pl.col("km")).alias("pace"),
        )
        .filter((pl.col("km") >= 5) & (pl.col("pace") <= 6.0))
        .select("runner", "pace")
    )
```
>
> Shapes: `(4, 3)` → `(4, 4)` → `(2, 4)` → `(2, 2)`. The survivors are Ana (6.0) and Ben (5.5).
>
> - **`with_columns`:** the filter still needs `km`, so all columns must stay.
> - **`alias("pace")`:** without it, the result would be named `minutes` and would overwrite that column.
> - **`&` with parentheses:** `&` combines the two predicates row by row. It binds more tightly than `>=` and `<=`, so each comparison needs its own parentheses.
> - **`select` last:** selecting `runner` and `pace` earlier would remove `km` before the filter could use it.

---

### Boundary Conditions & Failure Modes

#### Errors and silent traps

| What you write | What happens | Fix |
| --- | --- | --- |
| `with_columns(pl.col("qty") * pl.col("price"))` | **Silent:** `qty` is overwritten with revenue | Add `.alias("revenue")` |
| `select(2 * pl.col("qty"))` | The column is named `literal` (from the plain number on the left) | Add `.alias(...)` |
| `select(pl.col("qty"), pl.col("qty") * 2)` | `DuplicateError`: two outputs named `qty` | Alias one |
| Create `revenue` and use `pl.col("revenue")` in the **same** `with_columns` | `ColumnNotFoundError` | Chain a second `with_columns` |
| `pred_a and pred_b` | `TypeError`: truth value of an Expr is ambiguous | Use `&`, `|`, `~` |
| `pl.col("qty") > 2 & pl.col("price") < 10` | Same `TypeError`, caused by operator order | Parenthesize each comparison |
| `select("item", pl.col("price").max())` | **Silent:** the maximum repeats on every row | Decide whether you meant one summary row or a repeated value |

The "same call" rule exists because every expression in one `with_columns` reads the **input** frame. None of them can see another's output.

#### The speed boundary: `map_elements`

`map_elements` applies your own Python function to a column, one value at a time.

```python
seen: list[int] = []

def double(value: int) -> int:
    seen.append(value)
    return value * 2

orders.with_columns(
    pl.col("qty")
    .map_elements(double, return_dtype=pl.Int64)   # you declare the output type
    .alias("double_qty")
)
print(seen)
```

> [!question] Predict  
> What is in `seen`? What does this tell you about where the loop runs?

> [!check]- Answer & Why  
> `[10, 1, 4, 2, 3]`. Python called `double` once for each value. The code contains no visible `for`, but the per-value interpreter overhead is back.
>
> The expression form is `pl.col("qty") * 2`. In one test on 1,000,000 rows and a single CPU core, it took about 0.7 ms, while `map_elements` took about 130 ms. The ratio will differ on your machine.

**Use `map_elements` only when no expression can do the job**, for example when you must call another library's function on each value. Polars warns you when it recognizes that a simple expression would replace your function.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Start with empty files.

> [!question] Part A: Build a module and its tests  
> Write `parcels.py` and `test_parcels.py`.
>
> **Input columns:** `parcel` (String), `length_cm`, `width_cm`, `height_cm` (Int64), `weight_kg` (Float64).
>
| parcel | length_cm | width_cm | height_cm | weight_kg |
| --- | --- | --- | --- | --- |
| P1 | 20 | 10 | 5 | 0.5 |
| P2 | 40 | 30 | 20 | 6.0 |
| P3 | 50 | 40 | 10 | 10.0 |
| P4 | 10 | 10 | 10 | 2.0 |
>
> **Function:** `bulky_parcels(parcels, min_volume_l)`, fully annotated.
>
> - `volume_l` is length × width × height ÷ 1000.
> - `kg_per_l` is weight ÷ volume.
> - Keep parcels with `volume_l >= min_volume_l`.
> - Return exactly `parcel`, `volume_l`, `kg_per_l`.
> - Use no loops and no `map_elements`.
>
> **Tests:** correct values, unchanged input, and a no-match case that still has the right schema. `out["parcel"].to_list()` turns a column into a Python list, and `out.dtypes` lists the column types.
>
> **Before running:** predict the output shape for `min_volume_l=20.0`.

> [!check]- Answer & Why  
> The shape is `(2, 3)`: P2 (24.0 L) and P3 (exactly 20.0 L).
>
> 
>
```python
# parcels.py
import polars as pl


def bulky_parcels(parcels: pl.DataFrame, min_volume_l: float) -> pl.DataFrame:
    """Return parcel, volume_l, kg_per_l for parcels of at least min_volume_l."""
    volume_cm3 = pl.col("length_cm") * pl.col("width_cm") * pl.col("height_cm")
    return (
        parcels.with_columns((volume_cm3 / 1000).alias("volume_l"))
        .with_columns((pl.col("weight_kg") / pl.col("volume_l")).alias("kg_per_l"))
        .filter(pl.col("volume_l") >= min_volume_l)
        .select("parcel", "volume_l", "kg_per_l")
    )
```
>
> 
>
```python
# test_parcels.py
import numpy as np
import polars as pl
import pytest

from parcels import bulky_parcels


@pytest.fixture
def parcels() -> pl.DataFrame:
    return pl.DataFrame(
        {
            "parcel": ["P1", "P2", "P3", "P4"],
            "length_cm": [20, 40, 50, 10],
            "width_cm": [10, 30, 40, 10],
            "height_cm": [5, 20, 10, 10],
            "weight_kg": [0.5, 6.0, 10.0, 2.0],
        }
    )


def test_values(parcels: pl.DataFrame) -> None:
    out = bulky_parcels(parcels, 20.0)
    assert out.shape == (2, 3)
    assert out.columns == ["parcel", "volume_l", "kg_per_l"]
    assert out["parcel"].to_list() == ["P2", "P3"]
    np.testing.assert_allclose(out["volume_l"].to_list(), [24.0, 20.0])
    np.testing.assert_allclose(out["kg_per_l"].to_list(), [0.25, 0.5])


def test_input_unchanged(parcels: pl.DataFrame) -> None:
    before = parcels.columns
    bulky_parcels(parcels, 20.0)
    assert parcels.columns == before
    assert parcels.shape == (4, 5)


def test_no_match_keeps_schema(parcels: pl.DataFrame) -> None:
    out = bulky_parcels(parcels, 1000.0)
    assert out.shape == (0, 3)
    assert out.dtypes == [pl.String, pl.Float64, pl.Float64]
```
>
> **Why two `with_columns` calls:** `kg_per_l` reads `volume_l`, so `volume_l` must already exist. `volume_cm3` is only an expression bound to a Python name, so it adds no column of its own.

> [!question] Part B: Shape debugging  
> For each line, using `orders`, give the shape and column names, or name the error. Also flag any result that is probably not what the author wanted.
>
> 
>
```python
A = orders.select(pl.col("price").max())
B = orders.select("item", pl.col("price").max())
C = orders.with_columns(pl.col("price") * 2)
D = orders.select(pl.col("qty"), pl.col("qty") * 2)
E = orders.filter(pl.col("qty") > 100)
```

> [!check]- Answer & Why
>
| Line | Result | Why |
| --- | --- | --- |
| A | `(1, 1)`: `price` | The only expression is a summary |
| B | `(5, 2)`: `item`, `price` | The single maximum, 40.0, stretches to match `item`; it looks like each item's price but is not |
| C | `(5, 3)`: `item`, `qty`, `price` | Same name, so `price` is replaced in the **new** frame |
| D | `DuplicateError` | Both outputs are named `qty` |
| E | `(0, 3)`: `item`, `qty`, `price` | No row passes, but the schema remains |

> [!question] Part C: Transfer, where order and axes matter  
> **1.** You want each above-average item's `gap`, meaning its price minus the average price of **all** orders. Predict the rows and `gap` values from both versions. Which one is correct?
>
> 
>
```python
gap = (pl.col("price") - pl.col("price").mean()).alias("gap")

first = orders.with_columns(gap).filter(pl.col("gap") > 0)
second = orders.filter(pl.col("price") > pl.col("price").mean()).with_columns(gap)
```
>
> **2.** Now use NumPy from scratch. `X` has shape `(5, 2)`, with columns `qty` and `price`:
>
> 
>
```python
X = np.array([[10, 1.5], [1, 40.0], [4, 8.0], [2, 25.0], [3, 12.0]])
```
>
> Without loops, subtract each column's mean, then keep the rows whose centered price is positive. Write the shape of every intermediate array.
>
> **3.** A teammate writes `X - X.mean(axis=1, keepdims=True)`. It raises no error. What went wrong?

> [!check]- Answer & Why  
> **1.** Both return shape `(2, 4)` with bag and lamp.
>
> - `first` has gaps `22.7` and `7.7`. This is **correct**, because the mean (17.3) was taken over all five rows.
> - `second` has gaps `7.5` and `-7.5`. Its `with_columns` sees only the two filtered rows, so the mean is now 32.5.
>
> A summary uses the rows of the frame **at that step**. A matching shape does not prove the values are right.
>
> **2.**
>
> 
>
```python
mean = X.mean(axis=0, keepdims=True)   # (1, 2): [[4.0, 17.3]]
centered = X - mean                    # (5, 2)
mask = centered[:, 1] > 0              # (5,): F T F T F
result = centered[mask]                # (2, 2)
np.testing.assert_allclose(result, [[-3, 22.7], [-2, 7.7]])
```
>
> `axis=0` collapses the rows, leaving one mean per column. The integer index in `[:, 1]` drops the column axis, producing a one-dimensional mask.
>
> **3.** `axis=1` collapses the columns, giving shape `(5, 1)`: one mean per row, mixing quantity with price. That shape broadcasts to `(5, 2)`, so NumPy accepts it. In Polars, you name each column, as in `pl.col("price") - pl.col("price").mean()`.

---

### Retention Anchors

**Decision triggers**

| When you think… | Write… |
| --- | --- |
| "I want only these columns" | `select` |
| "I want everything plus this column" | `with_columns` |
| "I want only rows where…" | `filter` |
| "I need to compute from a column" | An expression starting from `pl.col` |

**Blank-file pattern.** Rewrite this from memory tomorrow:

```python
out = (
    frame
    .with_columns((pl.col("a") * pl.col("b")).alias("c"))
    .filter((pl.col("c") > 0) & (pl.col("a") < 10))
    .select("a", "c")
)
```

**Invariants**

- These methods return a new frame; the input stays as it was.
- `with_columns` keeps the row count.
- `filter` keeps the column names and dtypes.

**Error traps to check**

- Did I alias each derived column?
- Does every column I read exist **at this step**?
- Did I use `&` or `|` with parentheses?
- Is a summary being repeated across rows without my intending it?
- Should the summary be computed before or after filtering?
- Am I calling Python once per value when an expression would work?
