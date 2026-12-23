## Pandas: Index, Alignment, and Assignment

*Chapter 7, Tabular Pipelines and Shipping · Unit 69 of 72*

### Advance Organizer

You can already build tables, filter them and handle missing values. This unit covers two pandas behaviors that can give you wrong results without stopping your program:

1. Arithmetic matches values by **name**, not by order.
2. Some assignments write into a temporary object, so your table never changes.

**Refreshers**

- **Missing data (ch07.it05):** `NaN` marks a missing number, and you must decide whether to keep it, fill it or drop it.
- **Views and copies (ch05.it03):** a basic NumPy slice is a *view*, so writing into it changes the original array.

**Words you need**

| Word | Meaning |
| --- | --- |
| pandas | A Python library for tables, usually imported as `pd` |
| `Series` | One column of values, where each value has a name |
| `DataFrame` | A table: several columns that share the same row names |
| label | The name of a row or column, such as `"bolt"` |
| index | The full set of row labels |
| position | Where something sits, counting from 0 |

**Setup** (inside your virtual environment):

```bash
python -m pip install "pandas>=3" pytest mypy pandas-stubs ruff
```

The outputs below were run with pandas 3.1.2. `pandas-stubs` gives the type checker its information about pandas.

**Building the two objects**

```python
import pandas as pd

one_column = pd.Series([4, 12], index=["nut", "bolt"])
table = pd.DataFrame({"units": [4, 12]}, index=["nut", "bolt"])
```

If you leave out `index=`, pandas labels the rows `0, 1, 2, ...`.

### Entry Prediction

> [!question] Commit to both answers before reading on
>
> 
>
```python
import pandas as pd

monday = pd.Series([4, 12, 2], index=["nut", "bolt", "gear"])
truck = pd.Series([10, 5, 7], index=["gear", "bolt", "screw"])
print(monday + truck)

df = pd.DataFrame({"units": [4, 12, 2]}, index=["nut", "bolt", "gear"])
df[df["units"] < 5]["units"] = 0
print(df)
```
>
> A. How many rows does `monday + truck` have, and what is in them?  
> B. Which values does `df` hold at the end?

> [!check]- Answer & Why  
> **A.** There are four rows:
>
> 
>
```text
bolt     17.0
gear     12.0
nut       NaN
screw     NaN
dtype: float64
```
>
> pandas pairs values with the same label. `nut` and `screw` each appear on one side only, so there is no pair to add.
>
> **B.** `df` still holds `4, 12, 2`. The first pair of brackets made a new object, and the `0` was written into that object. pandas also prints a `ChainedAssignmentError` warning.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: add the warehouse lists by hand

`monday` is what was on the shelf, and `truck` is what arrived. You would match them by product name:

| label | `monday` | `truck` | `monday + truck` |
| --- | --- | --- | --- |
| bolt | 12 | 5 | 17 |
| gear | 2 | 10 | 12 |
| nut | 4 | (absent) | NaN |
| screw | (absent) | 7 | NaN |

pandas does the same thing. This matching is called **index-label alignment**.

#### Representational

```mermaid
flowchart LR
    M["monday<br/>nut 4, bolt 12, gear 2"] --> U["1. Collect all labels<br/>bolt, gear, nut, screw"]
    T["truck<br/>gear 10, bolt 5, screw 7"] --> U
    U --> L["2. Look up each label<br/>on both sides"]
    L --> B["Found on both: add<br/>bolt 17, gear 12"]
    L --> N["Found on one: NaN<br/>nut, screw"]
```

#### Abstract rule

$$
\text{labels}(a + b) = \text{labels}(a) \cup \text{labels}(b)
$$

The symbol $\cup$ means *union*: every label from either side. The same rule holds for `-`, `*` and `/`.

- A label found on only one side gives `NaN`.
- An `int64` column cannot store `NaN`, so the result above became `float64`.

If "absent" truly means zero, say so explicitly:

```python
monday.add(truck, fill_value=0)   # bolt 17.0, gear 12.0, nut 4.0, screw 7.0
```

This is a fill decision like the ones in ch07.it05. It is correct for stock counts and wrong for something like an unrecorded temperature.

#### `.loc` uses labels, `.iloc` uses positions

The row labels here are integers in shuffled order, which makes the difference visible:

```python
stock = pd.DataFrame(
    {"item": ["nut", "bolt", "gear"], "units": [4, 12, 2]},
    index=[2, 0, 1],
)
```

| position | label | item | units |
| --- | --- | --- | --- |
| 0 | 2 | nut | 4 |
| 1 | 0 | bolt | 12 |
| 2 | 1 | gear | 2 |

Both take `[rows, columns]`:

| Expression | Result | Why |
| --- | --- | --- |
| `stock.loc[0, "units"]` | `12` | Row **labelled** 0 |
| `stock.iloc[0, 1]` | `4` | **First** row, second column |
| `stock.loc[2:0]` | nut, bolt | A label slice **includes** the stop |
| `stock.iloc[0:2]` | nut, bolt | A position slice **excludes** the stop |
| `stock.loc[0].shape` | `(2,)` | One label drops an axis, giving a `Series` |
| `stock.loc[[0]].shape` | `(1, 2)` | A list keeps the axis, giving a `DataFrame` |

#### Worked Example: restock the low rows

**Task:** every item with fewer than 5 units gets set to 20. Save this as `restock_rule.py`, using the `stock` table above:

```python
import pandas as pd

stock = pd.DataFrame(
    {"item": ["nut", "bolt", "gear"], "units": [4, 12, 2]},
    index=[2, 0, 1],
)
low = stock["units"] < 5          # step 1
stock.loc[low, "units"] = 20      # step 2
print(stock)
```

```text
   item  units
2   nut     20
0  bolt     12
1  gear     20
```

- **Step 1** builds a boolean `Series` (`True, False, True`) with the same labels as `stock`. It answers "which rows?".
- **Step 2** names the rows and the column inside **one** pair of brackets. pandas therefore receives a single request: write into `stock`, at these rows, in this column.

#### Faded Example

> [!question] Fill the three blanks  
> This function must return a flagged copy and leave the caller's table alone.
>
> 
>
```python
import pandas as pd


def flag_low(stock: pd.DataFrame, limit: int) -> pd.DataFrame:
    out = ______
    out["low"] = False
    out.______[______, "low"] = True
    return out
```

> [!check]- Answer & Why
>
> 
>
```python
import pandas as pd


def flag_low(stock: pd.DataFrame, limit: int) -> pd.DataFrame:
    out = stock.copy()
    out["low"] = False
    out.loc[out["units"] < limit, "low"] = True
    return out
```
>
> - `stock.copy()`: writing `out = stock` would give the caller's table a second name, and adding `"low"` would change it.
> - `loc`: the selector is made of labelled booleans and a column label.
> - `out["units"] < limit`: one `True` or `False` per row.

### First-Principles Mechanism & Misconceptions

#### Why alignment exists

pandas treats a label as the identity of a row. Order is only how the rows happen to be stored. Sorting or filtering can change positions, but each value keeps its label.

The same rule applies when you **assign** to a column. What sits on the right side decides how values are placed:

| Right side | Placement |
| --- | --- |
| A single value, such as `0` | Written to every selected cell |
| A list or NumPy array | By **position**; the length must match |
| A `Series` | By **label**; unmatched rows get `NaN` |

With the `stock` table labelled `2, 0, 1`:

```python
stock["a"] = [100, 200, 300]                              # rows get 100, 200, 300
stock["b"] = pd.Series([100, 200, 300], index=[0, 1, 2])  # rows get 300, 100, 200
```

A `DataFrame` combined with a `Series` matches the Series labels against **column names**. For `m` below, `m.mean()` is labelled `mon` and `tue`, so each column has its own mean subtracted:

```python
m = pd.DataFrame(
    {"mon": [10, 20, 30], "tue": [11, 22, 33]},
    index=["nut", "bolt", "gear"],
)
centered = m - m.mean()                 # shape stays (3, 2)
```

To match a Series against **row** labels instead, use `m.sub(series, axis="index")`.

#### Why chained assignment fails

In pandas 3, Copy-on-Write is the only mode. The rule is this: **an object you get by indexing another one behaves as a separate copy when you write to it.** pandas may share memory at first to save time, and it copies when a write would otherwise affect both. [pandas.pydata.org](https://pandas.pydata.org/docs/dev/user_guide/migration.html)

```mermaid
flowchart TB
    subgraph C["Two steps: df[mask]['units'] = 0"]
        A["df"] -->|"1. df[mask] makes"| B["temporary object"]
        B -->|"2. write 0 into it"| D["temporary is thrown away"]
    end
    subgraph O["One step: df.loc[mask, 'units'] = 0"]
        E["df"] -->|"write 0 into df itself"| F["df is changed"]
    end
```

Writing through two indexing steps is called **chained assignment**. It never works and raises a warning named `ChainedAssignmentError`. Despite "Error" in the name, your script **keeps running**. [pandas.pydata.org](https://pandas.pydata.org/pandas-docs/version/3.0/user_guide/copy_on_write.html)

#### Misconception 1: "Series arithmetic pairs values by position"

> [!question] Predict
>
> 
>
```python
a = pd.Series([1, 2], index=["b", "a"])
b = pd.Series([10, 20], index=["a", "b"])
print(a + b)
```

> [!check]- Answer & Why  
> **Refute:** position pairing would give `11, 22`. The real output is `a 12`, `b 21`, because `a` pairs with `a` (2 + 10) and `b` pairs with `b` (1 + 20). No `NaN` appears to warn you.
>
> **Repair:** read the labels first. If you really want position pairing, discard the labels on both sides:
>
> 
>
```python
a.reset_index(drop=True) + b.reset_index(drop=True)   # 11, 22
```
>
> `reset_index(drop=True)` replaces the labels with `0, 1, 2, ...`. Do this only when you know the orders correspond.

#### Misconception 2: "`df[mask]['col'] = v` updates `df`"

> [!question] Predict  
> Splitting the chain onto two lines, does this change `df`?
>
> 
>
```python
low = df[df["units"] < 5]
low.loc[:, "units"] = 0
```

> [!check]- Answer & Why  
> **Refute:** no. `low` changes and `df` does not. There may be no warning at all, because writing to `low` is legitimate if `low` is what you meant to change.
>
> **Repair:** to change `df`, write `df.loc[df["units"] < 5, "units"] = 0`.

#### Boundary conditions

| Situation | What happens |
| --- | --- |
| Both indexes have the same labels in the same order | The result looks position-based and keeps that order |
| Indexes differ | Labels are combined, often sorted; read results by label |
| Indexes differ and contain repeated labels | Every match pairs with every match, so rows multiply |
| `other = df` | **No copy.** Both names refer to one object (ch01.it02) |
| A function runs `df.loc[...] = v` on its parameter | The caller's table changes |

Copy-on-Write covers objects *derived* from a table. It does not change how `=` binds names.

**Shape-debugging habit:** when a result looks wrong, print `a.index`, `b.index` and `result.shape`. `a.index.equals(b.index)` tells you whether the labels and their order are identical.

### Contrasting Cases

Each case starts fresh with `df` labelled `nut, bolt, gear` and `units` equal to `4, 12, 2`. Here `mask = df["units"] < 5`.

| Code | `df` changes? | What changes |
| --- | --- | --- |
| `df.loc[mask, "units"] = 0` | **Yes** | `df` |
| `out = df.copy()` then `out.loc[mask, "units"] = 0` | No | `out` |
| `other = df` then `other.loc[mask, "units"] = 0` | **Yes** | The one object with two names |
| `col = df["units"]` then `col.loc["nut"] = 0` | No | `col` |
| **Non-example:** `df[mask]["units"] = 0` | No | A temporary object that is discarded |

**Same-looking slices, different behavior**

```python
import numpy as np
import pandas as pd

array = np.array([1, 2, 3, 4])
array[0:2][0] = 99            # array is now [99, 2, 3, 4]

series = pd.Series([1, 2, 3, 4])
series.iloc[0:2].iloc[0] = 99  # series stays [1, 2, 3, 4], with a warning
```

NumPy basic slicing gives a view that writes through. pandas indexing does not write through.

### Exit Check (Unassisted Production)

Answer without running code or scrolling up. Then run it to check.

> [!question] 1. Mechanism recall  
> In two sentences, explain why `df[mask]["units"] = 0` cannot update `df`, and why `.loc` can.

> [!check]- Answer & Why  
> `df[mask]` first produces a separate object, and the assignment writes into that temporary object, which is then thrown away. `df.loc[mask, "units"] = 0` is one assignment made directly on `df`, naming both rows and column.

> [!question] 2. Discrimination  
> What does `df["units"]` hold at the end?
>
> 
>
```python
df = pd.DataFrame({"units": [4, 12, 2]}, index=["nut", "bolt", "gear"])
alias = df
part = df.iloc[0:2]
col = df["units"]

df[df["units"] < 5]["units"] = 0     # A
part.loc["nut", "units"] = 100       # B
col.loc["bolt"] = 200                # C
alias.loc["gear", "units"] = 300     # D
```

> [!check]- Answer & Why  
> `4, 12, 300`. Only D changes `df`.
>
> - A writes into a temporary object.
> - B writes into `part`, and C writes into `col`. Both were derived by indexing.
> - D writes through a second name for the same table.

> [!question] 3. Shape debugging: repeated labels  
> What is `(sales + bonus).shape`?
>
> 
>
```python
sales = pd.Series([5, 6, 7], index=["nut", "nut", "bolt"])
bonus = pd.Series([1, 2, 3], index=["nut", "nut", "nut"])
```

> [!check]- Answer & Why  
> `(7,)`. The two `nut` rows on the left each pair with all three on the right, giving $2 \times 3 = 6$ rows. `bolt` has no partner and adds one `NaN` row. This is the same row multiplication you saw with duplicate join keys.

> [!question] 4. Shape debugging: two silent failures  
> Explain each result and fix it, assuming the values are listed in the table's row order.
>
> 
>
```python
m = pd.DataFrame(
    {"mon": [10, 20, 30], "tue": [11, 22, 33]},
    index=["nut", "bolt", "gear"],
)
offset = pd.Series([1, 2, 3], index=["nut", "bolt", "gear"])
print((m - offset).shape)        # (3, 5), every value NaN

m["sold"] = pd.Series([1, 2, 3])
print(m["sold"])                 # every value NaN
```

> [!check]- Answer & Why  
> **First:** `offset` labels were matched against column names. The columns `mon, tue` and the labels `nut, bolt, gear` share nothing, so the result has 5 columns of `NaN`. Fix:
>
> 
>
```python
m.sub(offset, axis="index")      # shape (3, 2)
```
>
> **Second:** the new Series has labels `0, 1, 2`, and none match `nut, bolt, gear`. Fix it by giving the Series the right labels:
>
> 
>
```python
m["sold"] = pd.Series([1, 2, 3], index=m.index)
```
>
> Assigning the plain list `[1, 2, 3]` also works, because a list is placed by position.

> [!question] 5. Novel transfer: write a module from a blank file  
> Create `restock.py` and `test_restock.py`.
>
> Write `apply_delivery(stock, delivered)`:
>
> - `stock` is a `DataFrame` with item names as its index and an `int64` column `units`.
> - `delivered` is an integer `Series` indexed by item name, in any order, possibly leaving items out.
> - Return a new table with deliveries added. Items not delivered stay the same, `units` stays `int64`, and the input is not changed.
> - Raise `ValueError` for repeated labels on either side, or for a delivered item that is not in `stock`.
> - Add type annotations, a `__main__` guard and tests.
>
> Three new tools will help:
>
> - `x.index.is_unique` is `True` when no label repeats.
> - `a.index.difference(b.index)` gives the labels in `a` that are not in `b`.
> - `series.astype("int64")` returns the values converted to that dtype.

> [!check]- Answer & Why  
> `restock.py`:
>
> 
>
```python
"""Add a delivery to a stock table, matching rows by item label."""

import pandas as pd


def apply_delivery(stock: pd.DataFrame, delivered: pd.Series) -> pd.DataFrame:
    """Return a new table with delivered units added to stock["units"]."""
    if not stock.index.is_unique or not delivered.index.is_unique:
        raise ValueError("item labels must be unique")
    unknown = delivered.index.difference(stock.index)
    if len(unknown) > 0:
        raise ValueError(f"unknown items: {list(unknown)}")
    out = stock.copy()
    total = out["units"].add(delivered, fill_value=0)
    out["units"] = total.astype("int64")
    return out


if __name__ == "__main__":
    shelf = pd.DataFrame({"units": [4, 12, 2]}, index=["nut", "bolt", "gear"])
    truck = pd.Series([10, 5], index=["gear", "nut"])
    print(apply_delivery(shelf, truck))
```
>
> `test_restock.py`:
>
> 
>
```python
import pandas as pd
import pytest

from restock import apply_delivery


def make_stock() -> pd.DataFrame:
    return pd.DataFrame({"units": [4, 12, 2]}, index=["nut", "bolt", "gear"])


def test_matches_by_label_and_keeps_input() -> None:
    stock = make_stock()
    delivered = pd.Series([10, 5], index=["gear", "nut"])
    result = apply_delivery(stock, delivered)
    expected = pd.DataFrame({"units": [9, 12, 12]}, index=["nut", "bolt", "gear"])
    pd.testing.assert_frame_equal(result, expected)
    pd.testing.assert_frame_equal(stock, make_stock())


def test_empty_delivery_changes_nothing() -> None:
    nothing = pd.Series([], index=pd.Index([], dtype="str"), dtype="int64")
    result = apply_delivery(make_stock(), nothing)
    pd.testing.assert_frame_equal(result, make_stock())


@pytest.mark.parametrize("labels", [["washer"], ["nut", "nut"]])
def test_rejects_bad_labels(labels: list[str]) -> None:
    delivered = pd.Series([1] * len(labels), index=labels)
    with pytest.raises(ValueError):
        apply_delivery(make_stock(), delivered)
```
>
> Run the quality gate:
>
> 
>
```bash
python restock.py
python -m pytest
python -m mypy .
python -m ruff check .
```
>
> **Why it works:**
>
> - The checks run first, because an unknown item would otherwise enter the sum as a new label.
> - `.add(..., fill_value=0)` treats "not delivered" as zero.
> - Assigning `total` back to `out["units"]` aligns by label, so rows keep their original order even if `total` is ordered differently.
> - `.astype("int64")` restores the integer dtype after alignment introduces floats.

> [!question] 6. Spiral link: ch05.it03 and ch01.it02  
> After this runs, what are `a[0]` and `s.iloc[0]`?
>
> 
>
```python
a = np.array([1, 2, 3, 4])
window_a = a[0:2]
window_a[0] = 99

s = pd.Series([1, 2, 3, 4])
window_s = s.iloc[0:2]
window_s.iloc[0] = 99
```

> [!check]- Answer & Why  
> `a[0]` is `99` and `s.iloc[0]` is `1`. `window_a` is a view into the array's memory. `window_s` behaves as a copy when written to. Writing `window_s = s` with no indexing would be plain aliasing, and then `s` would change.

### Retention Anchors

**Primitives**

- `.loc[row_labels, column_labels]`: label slices include the stop.
- `.iloc[row_positions, column_positions]`: position slices exclude the stop.
- `.copy()`: an independent table you intend to change.

**Cause and effect**

- `Series` operation `Series` → match by label → unmatched gives `NaN`.
- Assign a `Series` → placed by label. Assign a list or array → placed by position.
- `DataFrame` operation `Series` → Series labels match column names.
- Index, then write → the derived object changes, not the source.

**Refuted**

- ~~Series arithmetic goes by position.~~ It goes by label.
- ~~`df[mask]["col"] = v` updates `df`.~~ Use `df.loc[mask, "col"] = v`.
- ~~Copy-on-Write makes `b = df` a copy.~~ It is still the same object.

**Next:** ch07.it09, One Pipeline, Two Libraries, and the NumPy Hand-Off.
