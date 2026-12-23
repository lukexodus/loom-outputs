## Text and Time Columns Without Loops

### Advance Organizer

**Goal.** From a blank file, turn messy labels and date text into clean columns, then compute a recent-history figure separately for each branch, rider or sensor, without a Python `for` loop.

**Refresher (Missing Data).** A Polars `null` means "no value here", so you decide whether to fill or drop it and check how each calculation treats it.

**When this applies.** Your table has labels typed inconsistently, dates stored as text, and a question like "what is each branch's average over the last 3 days?"

**New terms**

| Term | Plain meaning |
| --- | --- |
| Namespace | A named group of methods: `.str` holds text methods, `.dt` holds date and time methods |
| Parse | Turn text into a typed value, such as `"05/12/2026"` into a real date |
| Entity | The thing whose history you track, such as one branch |
| Rolling window | For each row, a calculation over that row and some earlier ones |

> [!question] Entry Prediction
>
> 1. These are day/month/year dates stored as text. What does `sorted(["02/01/2027", "15/12/2026", "03/11/2026"])` return?
> 2. A shop records one row each Monday, Wednesday and Friday. About how many calendar days do its last 7 rows cover?

> [!check]- Answer & Why
>
> 1. `['02/01/2027', '03/11/2026', '15/12/2026']`. Text is compared character by character from the left, so the **day** digits decide first. January 2027 lands before both 2026 dates.
> 2. **15 days**, counting both ends: Monday through the Monday two weeks later. "7 rows" counts records and knows nothing about the calendar.

### Conceptual Why + Worked Example

#### The order of work

```mermaid
flowchart TD
    A["Raw text: messy labels and date strings"] --> B["Clean labels with .str so each entity has one spelling"]
    A --> C["Parse date text with .str, then state the time zone with .dt"]
    C --> D["Take the local calendar day with .dt"]
    B --> E["Sort by entity, then time"]
    D --> E
    E --> F["Roll within each entity using over"]
```

Each arrow is a dependency. If `"North "` and `"north"` are still different strings, Polars treats them as two branches. If dates are still text, their order and distance apart are unreliable.

#### `.str`: the string methods you know, applied to a column

| One Python string | A whole Polars column |
| --- | --- |
| `s.strip()` | `pl.col("x").str.strip_chars()` |
| `s.lower()` | `pl.col("x").str.to_lowercase()` |
| `s.replace("_", " ")` | `pl.col("x").str.replace_all("_", " ", literal=True)` |
| `s.split(",")` | `pl.col("x").str.split(",")` (each cell becomes a list) |

`literal=True` means "match exactly these characters". Without it, Polars reads the first argument as a *regular expression*, a separate pattern language in which some punctuation has special meanings.

#### Parsing dates

You describe the text's layout with **format codes**:

| Code | Meaning |
| --- | --- |
| `%d` | day of month |
| `%m` | month number |
| `%Y` | four-digit year |
| `%H`, `%M` | hour (24-hour clock), minute |

`.str.to_date(format)` makes a `Date`. `.str.to_datetime(format)` makes a `Datetime`, which is a date plus a clock time. After parsing, `.dt` can pull out parts: `.dt.date()`, `.dt.month()`, `.dt.hour()`, `.dt.weekday()` (Monday is 1).

#### Time zones

`07:30` is not one moment until you say *where*. **UTC** is the world's reference clock, and Manila is 8 hours ahead of it. A **naive** datetime has no zone attached.

| Method | What it does | Use it when |
| --- | --- | --- |
| `.dt.replace_time_zone("Asia/Manila")` | Keeps the clock reading and attaches the zone | The text was written in Manila time but does not say so |
| `.dt.convert_time_zone("Asia/Manila")` | Keeps the moment and changes the clock reading | The data already has a zone, such as UTC |

For example, `2026-12-21 07:30` in Manila is `2026-12-20 23:30` in UTC. It is the same moment on a different calendar date.

#### The complete module

Save this as `rolling_cups.py` and run `python rolling_cups.py` in your virtual environment (with `polars` installed).

```python
"""Clean messy sales rows and add per-branch rolling figures."""

import polars as pl

def add_rolling_cups(raw: pl.DataFrame) -> pl.DataFrame:
    cleaned = raw.with_columns(
        # Same output name as the input, so the messy column is replaced.
        pl.col("branch").str.strip_chars().str.to_lowercase(),
        # Text -> naive Datetime -> Manila Datetime.
        pl.col("sold_at")
        .str.to_datetime("%d/%m/%Y %H:%M")
        .dt.replace_time_zone("Asia/Manila"),
    )
    # A separate step, because it needs the parsed sold_at.
    dated = cleaned.with_columns(day=pl.col("sold_at").dt.date())
    # sort returns a new table; keep the result.
    ordered = dated.sort("branch", "sold_at")
    return ordered.with_columns(
        # This row and the 2 rows before it, inside one branch.
        last_3_rows=pl.col("cups").rolling_mean(window_size=3).over("branch"),
        # This day and the 2 calendar days before it, inside one branch.
        last_3_days=pl.col("cups")
        .rolling_mean_by("day", window_size="3d")
        .over("branch"),
    )

if __name__ == "__main__":
    raw = pl.DataFrame(
        {
            "branch": ["  North ", "south", "NORTH", "North", "South ", "north"],
            "sold_at": [
                "05/12/2026 07:30",
                "01/12/2026 09:00",
                "01/12/2026 08:00",
                "02/12/2026 07:45",
                "03/12/2026 10:15",
                "06/12/2026 09:10",
            ],
            "cups": [50, 20, 10, 30, 40, 70],
        }
    )
    out = add_rolling_cups(raw)
    print(out)
    assert out.shape == (6, 6)
    # to_list() turns one column into an ordinary Python list.
    assert out["last_3_days"].to_list() == [10, 20, 50, 60, 20, 30]
```

#### Trace the result

The input shape is `(6, 3)`. The output is `(6, 6)`: `with_columns` keeps every row and adds `day`, `last_3_rows` and `last_3_days`.

| branch | day (Dec) | cups | last_3_rows | last_3_days |
| --- | --- | --- | --- | --- |
| north | 1 | 10 | null | 10 |
| north | 2 | 30 | null | (10+30)/2 = 20 |
| north | 5 | 50 | (10+30+50)/3 = **30** | 50/1 = **50** |
| north | 6 | 70 | (30+50+70)/3 = 50 | (50+70)/2 = 60 |
| south | 1 | 20 | null | 20 |
| south | 3 | 40 | null | (20+40)/2 = 30 |

Look at north on 5 December. The row window reaches back to 1 December. The 3-day window covers only 3, 4 and 5 December, and only the 5th has a row.

`.over("branch")` restarts the window for each branch, so south never borrows north's numbers.

#### What a row window means, in NumPy

This builds the same 3-row means for north using array indexing. It is a small independent check, not a description of Polars internals.

```python
import numpy as np

cups = np.array([10.0, 30.0, 50.0, 70.0])            # shape (4,)
starts = np.arange(cups.size - 3 + 1)                # [0, 1], shape (2,)
idx = starts[:, np.newaxis] + np.arange(3)           # (2, 1) + (3,) -> (2, 3)
windows = cups[idx]                                  # shape (2, 3)
print(windows.mean(axis=1))                          # [30. 50.], shape (2,)
```

Each row of `idx` lists the positions in one window: `[0,1,2]`, then `[1,2,3]`. There are no dates anywhere in this code. A row window is purely **positional**.

### Faded Example

A delivery log uses month/day/year dates. Fill the five blanks to total each rider's km over 2 calendar days.

```python
import polars as pl

def add_two_day_km(raw: pl.DataFrame) -> pl.DataFrame:
    cleaned = raw.with_columns(
        pl.col("rider")
        .____                                   # 1: clean the label (two calls)
        .str.replace_all("_", " ", literal=True),
        pl.col("date").str.to_date(____),       # 2
    )
    ordered = cleaned.____                      # 3
    return ordered.with_columns(
        km_2d=pl.col("km")
        .____("date", window_size="2d")         # 4
        .over(____)                             # 5
    )

raw = pl.DataFrame(
    {
        "rider": [" Ben_Reyes", "ana_cruz ", "ANA_CRUZ", "Ana_Cruz", "ben_reyes"],
        "date": ["12/03/2026", "12/01/2026", "12/02/2026", "12/04/2026", "12/02/2026"],
        "km": [8, 5, 7, 4, 6],
    }
)
out = add_two_day_km(raw)
assert out["km_2d"].to_list() == [5, 12, 4, 6, 14]
```

> [!question] Fill the blanks and predict `out.shape`  
> Write all five answers before opening the key.

> [!check]- Answer & Why
>
> 1. `str.strip_chars().str.to_lowercase()`: without this, one rider appears under several names.
> 2. `"%m/%d/%Y"`: month comes first here. Using `%d/%m/%Y` would run without error and give wrong months.
> 3. `sort("rider", "date")`: entity first, then time.
> 4. `rolling_sum_by`: the window is measured in calendar time, and the figure is a total.
> 5. `"rider"`: each rider has a separate history.
>
> The shape is `(5, 4)`: `rider` and `date` are replaced, and `km_2d` is the only added column. Ana's 4 December total is 4 because she has no row on 3 December.

### Boundary Conditions & Failure Modes

#### Order

| Situation | What happens |
| --- | --- |
| `rolling_mean` or `rolling_sum` on unsorted rows | Runs without error, but "previous rows" are not earlier in time, so the result is meaningless |
| `rolling_mean_by` or `rolling_sum_by` on unsorted rows | Polars 2.2.0 orders by the named time column itself; still sort, so you can read and check the output |
| Text dates | Sorting is chronological only if every value is year-month-day with zero padding, such as `2026-02-09`; `"2026-2-9"` sorts *after* `"2026-11-01"` |

#### Windows

- **Date versus Datetime.** On a `Datetime`, `"3d"` means the previous 72 hours. In the worked example, rolling by `sold_at` would make 5 December equal 40 instead of 50, because the sale at 07:45 on the 2nd is just within 72 hours of 07:30 on the 5th. Roll by a `Date` column when you mean calendar days.
- **Start of history.** By default, the 3-row window gives `null` until it has 3 values. The time window answers from as little as 1 value.
- **Gaps.** A day with no row is not counted as zero. The mean covers only the rows that exist.
- **Several rows per day.** The mean weights each row equally, not each day. Rows sharing a date all include one another.
- **Nulls.** By default, a `null` inside a row window makes that result `null`. A time-based window skips it and uses the remaining values.

#### Parsing and zones

- A wrong format normally raises an error. With `strict=False`, failures become `null`, so check `.null_count()` afterwards.
- Some wrong formats cannot fail: `"03/04/2026"` is valid as both 3 April and 4 March. Only the data's source can tell you which.
- `convert_time_zone` on a naive datetime treats it as UTC **without warning**. Manila text `07:30` would become `15:30`.
- Where clocks shift for daylight saving, some local times happen twice or never. `replace_time_zone` raises by default; the `ambiguous` and `non_existent` arguments let you state what to do.
- Polars may print Manila times as `PST`. Here that means Philippine Standard Time.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work from a blank file.

#### A. Write a runnable module

> [!question] `sensors.py`  
> Write `summarize_readings(raw: pl.DataFrame) -> pl.DataFrame` and a main guard with `assert` checks.
>
> 
>
```python
raw = pl.DataFrame(
    {
        "sensor": ["Tank_B ", " Pump-A", "PUMP-A", "tank-b", "pump_a "],
        "read_at": [
            "2026-12-10 01:00",
            "2026-12-10 17:30",
            "2026-12-09 23:00",
            "2026-12-09 01:00",
            "2026-12-10 02:00",
        ],
        "litres": [None, 4, 5, 10, 3],
    }
)
```
>
> Requirements:
>
> - Labels look like `pump-a`.
> - `read_at` is written in **UTC**; show it in `Asia/Manila`.
> - Add `day`, the Manila calendar date.
> - Sort by sensor, then time.
> - Add `total_2d`, each sensor's litres over 2 calendar days.
>
> Before running, predict the output shape and the `total_2d` values.

> [!check]- Answer & Why
>
> 
>
```python
"""Clean sensor readings and total the litres over two local days."""

import polars as pl


def summarize_readings(raw: pl.DataFrame) -> pl.DataFrame:
    cleaned = raw.with_columns(
        pl.col("sensor")
        .str.strip_chars()
        .str.to_lowercase()
        .str.replace_all("_", "-", literal=True),
        pl.col("read_at")
        .str.to_datetime("%Y-%m-%d %H:%M", time_zone="UTC")
        .dt.convert_time_zone("Asia/Manila"),
    )
    dated = cleaned.with_columns(day=pl.col("read_at").dt.date())
    ordered = dated.sort("sensor", "read_at")
    return ordered.with_columns(
        total_2d=pl.col("litres")
        .rolling_sum_by("day", window_size="2d")
        .over("sensor")
    )


if __name__ == "__main__":
    raw = pl.DataFrame(
        {
            "sensor": ["Tank_B ", " Pump-A", "PUMP-A", "tank-b", "pump_a "],
            "read_at": [
                "2026-12-10 01:00",
                "2026-12-10 17:30",
                "2026-12-09 23:00",
                "2026-12-09 01:00",
                "2026-12-10 02:00",
            ],
            "litres": [None, 4, 5, 10, 3],
        }
    )
    out = summarize_readings(raw)
    assert out.shape == (5, 5)
    assert out["sensor"].to_list() == ["pump-a"] * 3 + ["tank-b"] * 2
    assert out["total_2d"].to_list() == [8, 8, 12, 10, 10]
```
>
> **Why.** `time_zone="UTC"` states what the text means, and `convert_time_zone` then changes the clock reading. The 23:00 UTC reading on 9 December belongs to **10 December** in Manila. Both pump rows on the 10th show 8 because they share a date. The last tank total skips the `null` and keeps 10, while `litres` itself stays `null`.

#### B. Debug the shapes

> [!question] One bug, two behaviours
>
> 
>
```python
import numpy as np

values = np.array([10.0, 30.0, 50.0, 70.0, 90.0])
starts = np.arange(values.size - 3 + 1)
offsets = np.arange(3)
means = values[starts + offsets].mean()
```
>
> The goal is all 3-row means.
>
> 1. Give the shapes of `starts`, `offsets` and `starts + offsets`, and the value of `means`.
> 2. What happens if `values` has only 4 elements?
> 3. Fix it.

> [!check]- Answer & Why
>
> 1. All three shapes are `(3,)`. The sum is `[0, 2, 4]`, so `means` is the single number `50.0`. It runs and is **wrong**.
> 2. `starts` has shape `(2,)` and `offsets` has `(3,)`. Neither size is 1, so you get `ValueError: operands could not be broadcast together`.
> 3. 
>
   ```python
   idx = starts[:, np.newaxis] + offsets   # (3, 1) + (3,) -> (3, 3)
   means = values[idx].mean(axis=1)        # [30. 50. 70.], shape (3,)
   ```
>
> **Why.** You need every start combined with every offset, so `starts` needs its own size-1 axis to stretch. The 5-element case hid the bug because the two lengths happened to match.

#### C. Transfer: a library's fines

> [!question] It runs, but the answer is wrong  
> A library wants each member's total fines over the last 7 calendar days, including today. Dates arrive as either `YYYY-MM-DD` or day/month/year with slashes.
>
> 
>
```python
loans = pl.DataFrame(
    {
        "member": ["Lia", "lia ", "Mon", "LIA"],
        "returned": ["02/12/2026", "2026-12-08", "2026-12-03", "2026-12-09"],
        "fine": [5, 10, 7, 20],
    }
)
bad = loans.sort("returned").with_columns(
    weekly=pl.col("fine").rolling_sum(window_size=7)
)
```
>
> Name every defect, then write a correct version.

> [!check]- Answer & Why  
> Defects: labels are not cleaned; the date sort is a text sort; 7 rows are not 7 days; there is no `.over("member")`, so members would share a window.
>
> 
>
```python
parsed = loans.with_columns(
    pl.col("member").str.strip_chars().str.to_lowercase(),
    returned=pl.col("returned")
    .str.to_date("%Y-%m-%d", strict=False)
    .fill_null(pl.col("returned").str.to_date("%d/%m/%Y", strict=False)),
)
assert parsed["returned"].null_count() == 0
good = parsed.sort("member", "returned").with_columns(
    fine_7d=pl.col("fine")
    .rolling_sum_by("returned", window_size="7d")
    .over("member")
)
assert good["fine_7d"].to_list() == [5, 15, 30, 7]
```
>
> **Why.** Each parser turns the layout it does not match into `null`, and `fill_null` supplies the other parser's result. The assert catches a third, unexpected layout. Lia's 9 December window starts after 2 December, so it totals 10 + 20 = 30.
>
> The bad version returns all `null` here only because there are fewer than 7 rows. With more data it would produce believable wrong numbers.

### Retention Anchors

**Decision triggers**

| If you need... | Reach for... |
| --- | --- |
| To tidy text | `.str` |
| To turn text into time | `.str.to_date` or `.str.to_datetime` with a format |
| To name a naive time's zone | `.dt.replace_time_zone` |
| To view the same moment elsewhere | `.dt.convert_time_zone` |
| The last *N records* | `rolling_sum(window_size=N)` |
| The last *N days* | `rolling_sum_by("day", window_size="Nd")` |
| A separate history per entity | `.over("entity")` |

**Invariants:** clean labels → parse → state the zone → sort by entity and time → roll within the entity. Adding columns with `with_columns` does not change the row count.

**Error traps**

- A date that *looks* right as text is still text. Check the dtype in `df.schema`.
- "7 rows" and "7 days" match only when there is exactly one row per entity on every day.
- No error does not mean correct. Hand-trace one window that contains a gap.
