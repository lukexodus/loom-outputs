## Chapter 7 Synthesis: Tabular Pipelines and Shipping

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["CSV text on disk"] -->|"reader applies declared schema"| B["Typed columns"]
    B -->|"expressions: select, with_columns, filter"| C["Clean text, parsed time, stated zone"]
    C -->|"measure gaps, then decide"| D["Explicit nulls, fills and flags"]
    D -->|"join on a checked key, m:1"| E["Enriched rows, same row count"]
    E -->|"group_by: one row per group"| F["Summaries"]
    E -->|"over: one value per row"| G["Windows and rolling history"]
    F -->|"sort, check grid, to_numpy"| H["Positional array with a known shape"]
    G --> I["Testable transform: frame in, frame out"]
    H --> I
    I -->|"scan and collect"| J["Lazy plan, optimized"]
    J -->|"main(argv) returns exit status"| K["Command line"]
    K -->|"declare dependencies, build wheel"| L["Run from a clean environment"]
    P["Pandas: labels drive alignment"] -.->|"changes how rows are matched"| E
    P -.->|"to_numpy drops the labels"| H
```

**The thread through the chapter:** each stage makes an assumption about the data it receives. State it (schema, key uniqueness, time zone, shape, dependency), then check it.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure if confused |
| --- | --- | --- | --- |
| `select` / `with_columns` | You want only the listed columns | You want to keep everything and add or replace columns | A later step can't find a dropped column |
| `group_by().agg` / `.over()` | You need one row per group | Each original row needs its group's value | Wrong row count, or summaries repeated and then summed |
| `left` join / `inner` join | Every left row must survive | Only matched rows make sense | `inner` silently drops unmatched rows |
| `left` join / `anti` join | You want the lookup's columns | You want to list the rows with no match | Unmatched keys go unnoticed |
| Null / NaN | The value is absent | A float holds "not a number" | `fill_null` leaves NaN in place |
| `fill_null` / `drop_nulls` | You can defend an estimate | The row is unusable without the value | Filling shrinks spread; dropping loses rows |
| `replace_time_zone` / `convert_time_zone` | A naive time needs its zone named | A zoned time needs viewing elsewhere | The instant itself ends up wrong |
| `rolling_sum` / `rolling_sum_by` | You mean the last *N* records | You mean the last *N* days | Gaps stretch the window without any error |
| `scan_csv` / `read_csv` | The plan can prune a larger input | You want the table in memory now | An early load or `collect` blocks pruning |
| Pandas `.loc` / `.iloc` | You know the labels (stop included) | You know the positions (stop excluded) | Off by one row, or the wrong rows |
| Shape `(n,)` / `(n, 1)` | You need a plain vector | You need a one-column matrix | Subtracting them gives `(n, n)` |
| Version ranges / lock file | Others install your package with theirs | You must recreate one exact environment | Conflicts for users, or results you can't reproduce |

### Interleaved Practice Set

> [!question] Practice 1: The total that grew  
> `orders` has four rows, shown as `(order_id, store, amount)`:  
> `(1, "007", 10)`, `(2, "012", 20)`, `(3, "012", null)`, `(4, null, 5)`
>
> `stores` has three rows, shown as `(store, region)`:  
> `("007", "North")`, `("012", "South")`, `("012", "South")`
>
> You run this in Polars:
>
> 
>
```python
out = (
    orders
    .join(stores, on="store", how="left")
    .group_by("region", maintain_order=True)
    .agg(total=pl.col("amount").sum())
)
```
>
> 1. What is the joined height, and what are the totals?
> 2. What changes if you do the same with Pandas defaults (`merge`, then `groupby`)?
> 3. How do you fix it?

> [!check]- Answer & Why  
> **1.** The joined height is **6**. Each `"012"` order matches two lookup rows. The null store matches nothing and gets a null region.
>
| region | total |
| --- | --- |
| North | 10 |
| South | 40 |
| null | 5 |
>
> The totals add to 55, but the orders add to 35.
>
> **2.** Pandas also fans out, so South is still 40. Its default `groupby` then drops the missing region, so the 5 disappears and the report totals 50.
>
> **3.** Remove exact duplicate lookup rows, then enforce the key:
>
> 
>
```python
lookup = stores.unique(maintain_order=True)
joined = orders.join(
    lookup, on="store", how="left",
    validate="m:1", maintain_order="left",
)
```
>
> If one store had two *different* regions, `unique()` would keep both and `validate` would raise. That is what you want, because someone has to decide which is right. In Pandas, also pass `dropna=False` to `groupby` to keep the missing group.

> [!question] Practice 2: Debug the shapes  
> The data has stations A and B over days 1, 2, 3. A reads `1, 2, 3` and B reads `10, 20, 30`. The goal is to standardize **each station's row** using the sample standard deviation.
>
> 
>
```python
x = frame.sort("day", "station")["temp"].to_numpy().reshape(2, 3)
z = (x - x.mean(axis=1)) / x.std(axis=1)
```
>
> Predict `x`, find every defect, and rewrite the code.

> [!check]- Answer & Why  
> **Predicted `x`:** `[[1, 10, 2], [20, 3, 30]]`. The rows mix both stations.
>
> **Defects**
>
> - The sort order must be station, then day.
> - `x.mean(axis=1)` has shape `(2,)`, which cannot broadcast against `(2, 3)`, so it raises `ValueError`. With square data it would run and give wrong numbers.
> - `np.std` defaults to `ddof=0`, but the sample version needs `ddof=1`.
> - Nothing checks for a full grid or a constant row.
>
> 
>
```python
ordered = frame.sort("station", "day")
n_stations = ordered["station"].n_unique()
n_days = ordered["day"].n_unique()

assert ordered.height == n_stations * n_days
assert not ordered.select("station", "day").is_duplicated().any()
assert ordered["temp"].null_count() == 0

x = ordered["temp"].to_numpy().reshape(n_stations, n_days)   # (2, 3)
mean = x.mean(axis=1, keepdims=True)                         # (2, 1)
std = x.std(axis=1, ddof=1, keepdims=True)                   # (2, 1)
assert not np.isclose(std, 0.0).any()
z = (x - mean) / std                                         # (2, 3)
```
>
> Both rows of `z` are `[-1, 0, 1]`.

> [!question] Practice 3: Labels against positions
>
> 
>
```python
df = pd.DataFrame(
    {"region": ["N", "S", "N"], "sales": [100, 200, 300]},
    index=[2, 0, 1],
)
targets = pd.Series([1, 2, 3])   # meant to follow row order
df["gap"] = df["sales"] - targets
df[df["gap"] > 100]["sales"] = 0
```
>
> 1. What is in `gap`?
> 2. What is `df["sales"]` after the last line?
> 3. Add each row's share of its region's sales, in Pandas and then as a Polars expression.

> [!check]- Answer & Why  
> **1.** `[97, 199, 298]`. The Series align by label: row 2 gets `100 - 3`, row 0 gets `200 - 1`, and row 1 gets `300 - 2`. For row order, use `targets.to_numpy()`.
>
> **2.** Still `[100, 200, 300]`. The chained assignment writes to a derived object. Use:
>
> 
>
```python
df.loc[df["gap"] > 100, "sales"] = 0
```
>
> **3.** Using the original sales values:
>
> 
>
```python
# Pandas
df["share"] = df["sales"] / df.groupby("region")["sales"].transform("sum")

# Polars, on a frame with the same columns
frame = frame.with_columns(
    share=pl.col("sales") / pl.col("sales").sum().over("region")
)
```
>
> The shares are `[0.25, 1.0, 0.75]`. `transform` and `over` both keep one value per row.

> [!question] Practice 4: From a blank file to a clean install  
> Write a runnable module that does the following:
>
> - Reads a CSV with columns `station, day, mm`.
> - Trims and uppercases station names, and parses `day` (`YYYY-MM-DD`).
> - Adds `mm_3d`, the rainfall over the last 3 **calendar days** per station.
> - Takes input and output paths from the command line.
>
> Then predict `mm_3d` for one station with days 1, 2, 5 and values 1, 2, 4. Finally, write the packaging lines that provide a `rainreport` command, assuming the file is `rainreport/cli.py`.

> [!check]- Answer & Why
>
> 
>
```python
import argparse
from pathlib import Path

import polars as pl


def transform(frame: pl.LazyFrame) -> pl.LazyFrame:
    return (
        frame
        .with_columns(
            pl.col("station").str.strip_chars().str.to_uppercase(),
            pl.col("day").str.to_date("%Y-%m-%d"),
        )
        .sort("station", "day")
        .with_columns(
            pl.col("mm")
            .rolling_sum_by("day", window_size="3d")
            .over("station")
            .alias("mm_3d")
        )
    )


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("input", type=Path)
    parser.add_argument("output", type=Path)
    args = parser.parse_args(argv)

    schema = {"station": pl.String, "day": pl.String, "mm": pl.Float64}
    lazy = pl.scan_csv(args.input, schema=schema)
    transform(lazy).collect().write_csv(args.output)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```
>
> **Hand trace:** `mm_3d` is `1, 3, 4`. Day 5's window covers days 3 to 5, so it holds only the day 5 value. A three-*record* window would give `null, null, 7`.
>
> 
>
```toml
[project]
name = "rainreport"
version = "0.1.0"
dependencies = ["polars>=1.0,<2"]

[project.scripts]
rainreport = "rainreport.cli:main"
```
>
> `transform` does no file reading, so you can test it with a tiny in-memory `LazyFrame` and `assert_frame_equal`. Then build the wheel, install it in a new environment, and run `rainreport` from outside the project.

### Novel Transfer Challenge

> [!question] The electricity bill that doesn't add up  
> A cooperative bills members from two files. Its report runs without errors, but members are complaining.
>
> `readings.csv`, with times in UTC:
>
| meter_id | read_at_utc | kwh |
| --- | --- | --- |
| 00417 | 2026-12-01 05:00:00 | 3.0 |
| 00417 | 2026-12-01 16:00:00 | *(blank)* |
| 00417 | 2026-12-01 17:00:00 | 5.0 |
>
> `tariffs.csv`:
>
| meter_id | effective | rate |
| --- | --- | --- |
| 00417 | 2026-01-01 | 10.0 |
| 00417 | 2026-07-01 | 12.0 |
>
> **Billing rules:** days are local days in `Asia/Tokyo` (UTC+9). Use the newest rate in effect on 1 December. Missing readings must be reported, not hidden.
>
> The current script lets the reader guess types, joins the two files on `meter_id`, groups by the UTC date, and fills blanks with 0.
>
> 1. What total does the current script charge, and what is the correct one?
> 2. Name each defect.
> 3. Write the corrected core pipeline.

> [!check]- Answer & Why  
> **1.** The current script charges **176**, because each reading matches both rates: `(3 + 0 + 5) × (10 + 12)`. The correct known charge is **96**, which is `8 × 12`, with one reading flagged as missing.
>
> **2. Defects**
>
> - **Types:** a guessed integer turns `00417` into `417`. Both files may still match each other, but the report shows the wrong ID.
> - **Join:** tariff history repeats the key, so rows fan out.
> - **Time:** local Tokyo times are 1 December 14:00, 2 December 01:00, and 2 December 02:00. Grouping by UTC date puts all three on 1 December.
> - **Missing data:** filling with 0 hides that a reading is absent.
>
> **3.**
>
> 
>
```python
from datetime import date

import polars as pl


def bill(readings: pl.DataFrame, tariffs: pl.DataFrame) -> pl.DataFrame:
    # ID and time columns arrive as strings, numbers as Float64.
    current = (
        tariffs
        .with_columns(pl.col("effective").str.to_date("%Y-%m-%d"))
        .filter(pl.col("effective") <= date(2026, 12, 1))
        .sort("meter_id", "effective")
        .group_by("meter_id", maintain_order=True)
        .agg(pl.col("rate").last())
    )
    return (
        readings
        .with_columns(
            pl.col("read_at_utc")
            .str.to_datetime("%Y-%m-%d %H:%M:%S")
            .dt.replace_time_zone("UTC")
            .dt.convert_time_zone("Asia/Tokyo")
            .dt.date()
            .alias("day")
        )
        .group_by("meter_id", "day", maintain_order=True)
        .agg(
            kwh=pl.col("kwh").sum(),
            missing=pl.col("kwh").null_count(),
        )
        .join(current, on="meter_id", how="left",
              validate="m:1", maintain_order="left")
        .with_columns((pl.col("kwh") * pl.col("rate")).alias("charge"))
    )
```
>
> The result is 3 kWh and a charge of 36 on 1 December, then 5 kWh and a charge of 60 on 2 December with `missing = 1`.
>
> **Two checks still matter**
>
> - A meter with no tariff gets a null charge, which a later `sum` skips. Run an anti join against `current` and fail if it returns rows.
> - A day with only blank readings sums to 0. Read `missing` before treating that as zero use.
