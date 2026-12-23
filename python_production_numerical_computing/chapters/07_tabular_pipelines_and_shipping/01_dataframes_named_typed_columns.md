## DataFrames: Named, Typed Columns

### Advance Organizer

So far your NumPy arrays have held one kind of value each. Real tables mix kinds: an order has a text ID, a whole-number quantity, a decimal price and a yes/no "paid" flag. This unit is about holding such a table and loading it from a file without damaging the data.

**We need two earlier ideas first:**

- **ndarray:** one block of memory in which every element has the same `dtype` (data type), described by a `shape`.
- **Dictionary:** a mapping that lets you look up a value by its key, as in `prices["pen"]`.

**Words used in this unit:**

| Word | Meaning |
| --- | --- |
| CSV | A plain text file with one row per line and commas between values |
| Header | The first line of the CSV, which names the columns |
| Parse | Turn text characters into a typed value, such as `"3"` into the integer 3 |
| Infer | Guess the type by looking at the values |

**Setup.** In your virtual environment, run `python -m pip install polars numpy pytest`. Polars is the table library used here. The outputs in this unit come from runs with Polars 2.2.0, NumPy 2.5.5 and Python 3.12.

The path is: **named columns → schema → typed CSV loading → array calculations**.

> [!question] Entry Prediction  
> A file `orders.csv` contains:
>
> 
>
```text
order_id,item,qty,unit_price,paid
00017,pen,3,1.50,true
00042,pad,1,4.00,false
00108,ink,2,7.25,true
00230,pen,10,1.50,true
```
>
> You run `pl.read_csv("orders.csv")` with no other arguments. What will the first order ID be? Does the whole table have one dtype? Write down both answers.

> [!check]- Answer & Why  
> The first ID becomes the integer `17`. The table does not have one dtype: each column has its own. The reader guesses that `00017` is a number, and the number 17 has nowhere to store leading zeros.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A table is a set of named columns

Picture three labeled lists of the same length. Position 0 in every list belongs to the same order.

```python
import polars as pl

df = pl.DataFrame({
    "item": ["pen", "pad", "ink"],
    "qty": [3, 1, 2],
    "unit_price": [1.5, 4.0, 7.25],
})

print(df.shape)    # (3, 3): 3 rows, 3 columns
print(df.columns)  # ['item', 'qty', 'unit_price']
print(df["qty"].to_numpy())  # [3 1 2]
```

A **DataFrame** is a table made of named columns of equal length. One column, such as `df["qty"]`, is called a **Series**. It has a name, a dtype and values.

| Key (column name) | Position 0 | Position 1 | Position 2 | dtype |
| --- | --- | --- | --- | --- |
| `"item"` | pen | pad | ink | `String` (text) |
| `"qty"` | 3 | 1 | 2 | `Int64` (whole number) |
| `"unit_price"` | 1.5 | 4.0 | 7.25 | `Float64` (decimal) |

**Mental model:** a DataFrame is like a dictionary that maps each column name to an array, with all arrays the same length. This model describes how you use the table, not exactly how Polars stores it in memory.

> [!question] Checkpoint 1  
> What happens with `pl.DataFrame({"a": [1, 2, 3], "b": [1, 2]})`, and why?

> [!check]- Answer & Why  
> It raises `ShapeError`, because column `b` has height 2 and column `a` has height 3. Each row needs one value from every column, so a shorter column would leave row 2 incomplete.

#### Step 2: The schema records each column's type

**We need columns first** because a type belongs to a column.

```python
print(df.schema)
# Schema({'item': String, 'qty': Int64, 'unit_price': Float64})
print(df.schema["qty"])  # Int64
```

A **schema** is the ordered mapping from column name to dtype. You look up a column's type the same way you look up a dictionary value.

The four dtypes you need now are `pl.String`, `pl.Int64`, `pl.Float64` and `pl.Boolean` (true or false).

> [!question] Checkpoint 2  
> Predict the schema of `pl.DataFrame({"city": ["Cebu"], "visits": [4], "open": [True]})`.

> [!check]- Answer & Why  
> `city: String`, `visits: Int64`, `open: Boolean`, in that order. Each column gets its type from its own values, and the order follows the order in which you supplied the columns.

#### Step 3: Loading a CSV with explicit types

A CSV holds only characters. The program reading it decides what type each column becomes.

```mermaid
flowchart LR
    A["CSV file: characters only"] --> B["read_csv"]
    C["Types you declare"] --> B
    D["Guesses for undeclared columns"] --> B
    B --> E["DataFrame: typed columns"]
    E --> F["Schema check"]
```

Save the five-line `orders.csv` shown above in your working directory. Then save this as `orders.py` in the same folder.

**Worked example:**

```python
"""Load an orders CSV with explicit column types."""
from pathlib import Path

import numpy as np
import polars as pl
from numpy.typing import NDArray

ORDER_TYPES = {
    "order_id": pl.String,
    "item": pl.String,
    "qty": pl.Int64,
    "unit_price": pl.Float64,
    "paid": pl.Boolean,
}

def load_orders(path: Path) -> pl.DataFrame:
    """Read the file and fail loudly if the schema is not the expected one."""
    df = pl.read_csv(path, schema_overrides=ORDER_TYPES)
    assert df.schema == ORDER_TYPES, f"unexpected schema: {df.schema}"
    return df

def line_totals(df: pl.DataFrame) -> NDArray[np.float64]:
    """Return qty * unit_price for every row, shape (n_rows,)."""
    qty = df["qty"].to_numpy()
    price = df["unit_price"].to_numpy()
    totals = qty * price
    assert totals.shape == (df.height,)  # height = number of rows
    return totals

if __name__ == "__main__":
    orders = load_orders(Path("orders.csv"))
    print(orders.schema)
    print(line_totals(orders))
```

Running `python orders.py` prints:

```text
Schema({'order_id': String, 'item': String, 'qty': Int64, 'unit_price': Float64, 'paid': Boolean})
[ 4.5  4.  14.5 15. ]
```

#### Why each step is there

| Code | Reason |
| --- | --- |
| `ORDER_TYPES` | States your intent in one place |
| `schema_overrides=` | Replaces the guess for each column you name |
| `"order_id": pl.String` | An ID is a label, so its characters must survive |
| `assert df.schema == ...` | Catches wrong, extra, missing or reordered columns |
| `to_numpy()` | Hands a column to NumPy for loop-free arithmetic |

**Test it.** Save this as `test_orders.py` and run `python -m pytest`:

```python
from pathlib import Path

import numpy as np
import pytest

from orders import line_totals, load_orders

HEADER = "order_id,item,qty,unit_price,paid\n"

def test_load_keeps_leading_zeros(tmp_path: Path) -> None:
    path = tmp_path / "o.csv"
    path.write_text(HEADER + "00017,pen,3,1.50,true\n")

    df = load_orders(path)

    assert df["order_id"].to_list() == ["00017"]  # column as a Python list
    np.testing.assert_allclose(line_totals(df), [4.5])

def test_misspelled_header_is_rejected(tmp_path: Path) -> None:
    path = tmp_path / "o.csv"
    path.write_text("orderid,item,qty,unit_price,paid\n00017,pen,3,1.50,true\n")

    with pytest.raises(AssertionError):
        load_orders(path)
```

#### Faded example

> [!question] Fill the blanks  
> `products.csv` contains:
>
> 
>
```text
sku,name,stock,price
0091,mug,12,6.5
0104,cap,0,9.0
```
>
> An SKU is a product code. Complete the code, then predict the schema and the array of stock values (`stock * price`).
>
> 
>
```python
types = {"sku": ____, "name": ____, "stock": ____, "price": ____}
df = pl.read_csv("products.csv", ________=types)
value = df["stock"].________() * df["price"].________()
```

> [!check]- Answer & Why
>
> 
>
```python
types = {"sku": pl.String, "name": pl.String, "stock": pl.Int64, "price": pl.Float64}
df = pl.read_csv("products.csv", schema_overrides=types)
value = df["stock"].to_numpy() * df["price"].to_numpy()
```
>
> The schema matches `types`, and `value` is `[78. 0.]`. The SKU is text because `0091` identifies a product and you never do arithmetic on it. `stock` and `price` are numbers because you multiply them.

#### Step 4: Shapes after the columns leave the table

Each numeric column becomes a 1-D array of shape `(n_rows,)`. Your broadcasting rules then apply unchanged.

Suppose you want tax for every order at each of three rates:

```python
totals = np.array([4.5, 4.0, 14.5, 15.0])  # shape (4,)
rates = np.array([0.0, 0.1, 0.2])          # shape (3,)
tax = totals[:, np.newaxis] * rates        # (4, 1) with (3,) gives (4, 3)
```

Shapes are compared from the right. In `(4, 1)` and `(3,)`, the size-1 dimension stretches to 3, giving one row per order and one column per rate.

> [!question] Shape debugging
>
> 1. Why does `totals * rates` fail?
> 2. Let `qty` and `price` both have shape `(4,)`. What shape is `qty.reshape(-1, 1) * price`? Is it a valid set of line totals?

> [!check]- Answer & Why
>
> 1. The trailing sizes are 4 and 3. They differ and neither is 1, so NumPy raises `ValueError`.
> 2. The shape is `(4, 4)`: every quantity times every price. It runs without an error but is wrong for line totals, which need shape `(4,)`. An assertion on the shape catches this.

### First-Principles Mechanism & Misconceptions

#### Why leading zeros disappear

As integers, `00017` and `17` are the same value. Once the reader parses the text into `Int64`, the original characters are no longer in the column. You must declare the type **before** parsing.

#### Misconception 1: "A DataFrame has one dtype, like a 2-D array"

> [!question] Predict  
> What dtype does `orders.to_numpy().dtype` report for the five-column orders table?

> [!check]- Answer & Why  
> **Refute:** it reports `object`, with shape `(4, 5)`. An `object` array holds references to separate Python objects, so you lose the compact numeric buffer that makes NumPy arithmetic fast.
>
> **Repair:** types belong to columns. Convert only the numeric columns you need, as `line_totals` does.

A related trap: a table with one `Int64` column and one `Float64` column converts to a `float64` array. The integers change type without an error.

#### Misconception 2: "A CSV file stores column types"

> [!question] Predict  
> You read `orders.csv` without overrides, then convert the ID column to text with `.cast(pl.String)`. (`cast` means "convert to this dtype".) Do you get `"00017"` back?

> [!check]- Answer & Why  
> **Refute:** you get `"17"`. The file never said "this is text", and the zeros were discarded during parsing.
>
> **Repair:** the types come from the reading step. Put them in `schema_overrides`.

#### Boundary conditions: when guessing breaks

**Late surprises.** By default, `read_csv` infers types from the first 100 rows (`infer_schema_length=100`).

```python
from pathlib import Path
import polars as pl

Path("late.csv").write_text("sensor,reading\n" + "A,1\n" * 100 + "A,2.5\n")
pl.read_csv("late.csv")  # ComputeError: could not parse `2.5` as dtype `i64`
```

The first 100 readings look like integers, so row 101 does not fit. Declaring `{"reading": pl.Float64}` fixes it.

**Silent typos.** In the version tested, an override naming a column that does not exist is ignored without an error. Writing `"order_ID"` instead of `"order_id"` would leave the real column to inference. The schema assertion catches this.

**Limit of declaring types.** Declaring a type does not repair bad data. Declaring `item` as `pl.Int64` raises `ComputeError` when the reader meets `pen`.

### Contrasting Cases

| Case | Text in file | Correct dtype | Reason |
| --- | --- | --- | --- |
| Postal code | `02134` | `String` | Label; the zero matters |
| Quantity | `10` | `Int64` | Counted and multiplied |
| Price | `4.00` | `Float64` | Decimal arithmetic; compare with a tolerance |
| Paid flag | `true` | `Boolean` | Can serve as a mask |

A useful first question is: **is this value a quantity or a label?** Digits alone do not make something a number.

|  | 2-D ndarray | DataFrame |
| --- | --- | --- |
| Dtype | One for the whole array | One per column |
| Column access | By position, `a[:, 1]` | By name, `df["qty"]` |
| Good fit | Uniform numeric grid | Mixed-type records |

**Non-example:** the dictionary `{"a": [1, 2, 3], "b": [1, 2]}` is a perfectly good dictionary, but it cannot form a DataFrame because its columns have unequal lengths.

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Explain in your own words what a DataFrame is, what its schema records, and why a CSV load can change an ID.

> [!check]- Answer & Why  
> A DataFrame is a set of named, equal-length columns. Its schema maps each name to a dtype, in column order. A CSV contains only characters, so the reader chooses the types. If it parses an ID as an integer, leading zeros are lost.

> [!question] 2. Discrimination  
> Which of these preserve the ID `0007`?
>
> - A. `schema_overrides={"badge": pl.String}`
> - B. Default read, then cast to `pl.String`
> - C. `infer_schema=False`
> - D. Default read of an all-digit ID column

> [!check]- Answer & Why  
> **A and C.** A declares the ID as text before parsing. C turns inference off, so every column is read as text, including ones you wanted as numbers. B converts after the loss, and D guesses an integer.

> [!question] 3. Novel transfer: write it from a blank file  
> `badges.csv` contains:
>
> 
>
```text
badge,floor,hours,active
0007,3,7.5,true
0012,1,8,false
0450,3,6.25,true
```
>
> First predict the schema produced by a **default** read. Then write `badges.py` with:
>
> - `load_badges(path)`, using explicit types and a schema check
> - `active_hours(df)`, returning the hours of active badges with a Boolean mask and no loop
> - A main guard that prints the hours and their sum
>
> Finally, write one pytest test showing that the zeros survive.

> [!check]- Answer & Why  
> A default read gives `badge: Int64`, `floor: Int64`, `hours: Float64`, `active: Boolean`.
>
> 
>
```python
from pathlib import Path

import numpy as np
import polars as pl
from numpy.typing import NDArray

BADGE_TYPES = {
    "badge": pl.String,
    "floor": pl.Int64,
    "hours": pl.Float64,
    "active": pl.Boolean,
}


def load_badges(path: Path) -> pl.DataFrame:
    df = pl.read_csv(path, schema_overrides=BADGE_TYPES)
    assert df.schema == BADGE_TYPES, f"unexpected schema: {df.schema}"
    return df


def active_hours(df: pl.DataFrame) -> NDArray[np.float64]:
    hours = df["hours"].to_numpy()
    active = df["active"].to_numpy()
    assert hours.shape == active.shape == (df.height,)
    return hours[active]


if __name__ == "__main__":
    badges = load_badges(Path("badges.csv"))
    hours = active_hours(badges)
    print(hours, hours.sum())  # [7.5  6.25] 13.75
```
>
> 
>
```python
from pathlib import Path

from badges import load_badges


def test_badge_zeros_survive(tmp_path: Path) -> None:
    path = tmp_path / "b.csv"
    path.write_text("badge,floor,hours,active\n0007,3,7.5,true\n")

    assert load_badges(path)["badge"].to_list() == ["0007"]
```
>
> The mask and the hours both have shape `(3,)`, so each flag selects the value from its own row.

> [!question] 4. Spiral link: back to dictionaries  
> Using the loaded `orders` table, build a dictionary of total quantity per item. Use `zip` and `get`. What result do you expect?

> [!check]- Answer & Why
>
> 
>
```python
totals: dict[str, int] = {}
for item, qty in zip(orders["item"], orders["qty"]):
    totals[item] = totals.get(item, 0) + qty
```
>
> The result is `{'pen': 13, 'pad': 1, 'ink': 2}`. Looking up `orders["qty"]` by name resembles a dictionary lookup, while `totals` groups rows by the values inside a column. This loop revisits the dictionary pattern; it is not a vectorized calculation.

**Ready to move on** when you can write question 3 without help and explain every shape and dtype in it. If the dtypes are the problem, repeat Steps 2 and 3. If the mask or shapes are the problem, revisit Boolean masks and broadcasting first.

### Retention Anchors

**Primitives**

- **DataFrame:** named columns of equal length.
- **Series:** one named, typed column.
- **Schema:** ordered mapping from column name to dtype.

**Cause and effect**

- CSV text → reader chooses types → values are stored in typed columns.
- ID parsed as integer → leading zeros lost.
- Declare types, then assert the schema → surprises become visible.
- Numeric column → `to_numpy()` → shape `(n_rows,)` → check before broadcasting.

**Refuted beliefs**

- "The table has one dtype." Each column has its own.
- "The CSV remembers types." The reading step decides them.
- "Casting later is just as good." It cannot recover discarded characters.
