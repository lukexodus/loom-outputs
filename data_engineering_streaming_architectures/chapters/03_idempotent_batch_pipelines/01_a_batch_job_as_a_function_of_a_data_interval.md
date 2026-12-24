## A Batch Job as a Function of a Data Interval

### Advance Organizer

**Goal.** Write a job that takes a start time and an end time, and produces the same output every time it runs on the same source rows.

A **batch job** is a program that reads a finite set of rows, computes something, and stops.

**What you already know**

- **Idempotent operation:** doing it again leaves the same result as doing it once.
- **Filtering and aggregating:** `WHERE` picks rows, and grouping collapses each group into summary values.
- **UTC instant:** one exact point on the world's shared timeline, independent of anyone's local clock.
- **Event design:** each event has a stable ID, an event time (when it happened) and a grain (what one row stands for).

**When this procedure applies:** the answer is about a specific span of time, such as "sales on 1 March", and you may need to compute it again after a crash, a bug fix or an audit.

> [!question] Entry Prediction  
> Each row below is one order. `offset` is its position in an append-only log. All times are UTC.
>
| offset | event_id | event_time | store | amount_cents |
| --- | --- | --- | --- | --- |
| 0 | e1 | 02-28 23:50 | north | 500 |
| 1 | e2 | 03-01 00:00 | north | 1200 |
| 2 | e3 | 03-01 09:30 | south | 800 |
| 3 | e4 | 03-01 23:59:59 | north | 300 |
| 4 | e5 | 03-02 00:00 | south | 700 |
| 5 | e3 | 03-01 09:30 | south | 800 |
| 6 | e6 | 03-02 01:00 | north | 400 |
>
> A job meant to report **1 March** removes repeated IDs and then totals "the last 24 hours from now". What totals per store does it give if run on 2 March at 02:00? At 12:00 the same day?

> [!check]- Answer & Why
>
| Run time | Window starts | north | south |
| --- | --- | --- | --- |
| 02:00 | 1 March 02:00 | 700 | 1500 |
| 12:00 | 1 March 12:00 | 700 | 700 |
| **Correct for 1 March** | 1 March 00:00 | **1500** | **800** |
>
> "Now" is a hidden input. It changes on every run, so the set of selected rows changes too. Neither run reported 1 March.

### Conceptual Why + Worked Example

#### Why: make every input visible

You know a function maps an input to an output. We want the whole job to behave like one:

$$
\text{output} = f(\text{start},\ \text{end},\ \text{source rows})
$$

with the code held fixed. A **data interval** is the span of event time that one run is responsible for. Passing it as a **run parameter** means whoever starts the job states `start` and `end`. The job never works them out from the clock.

The interval is **half-open**, written `[start, end)`: it includes `start` and excludes `end`.

$$
\text{start} \le \text{event\_time} < \text{end}
$$

So an event at exactly midnight on 2 March belongs to 2 March only. Neighboring days share no events and leave no gap.

The third input matters just as much. An **immutable input slice** is the set of source rows a run reads, fixed so that it cannot change afterwards. For this example, assume `events.csv` is frozen. The Boundary section removes that assumption.

#### The three stages

**Extract, transform, load (ETL)** names the three parts of a data job.

| Stage | Meaning | In this job |
| --- | --- | --- |
| Extract | Read the source rows | Read `events.csv` |
| Transform | Compute the result from those rows | Filter, deduplicate, total |
| Load | Deliver the result to its destination | Print it |

```mermaid
flowchart LR
    S["Frozen source rows"] --> E["Extract"]
    E --> T["Transform"]
    P["Run parameters: start, end"] --> T
    T --> L["Load"]
    C["Current clock time"] -. "must not enter" .-> T
```

#### DataFrame transformations

**Polars** is a Python library for working with tables. A **DataFrame** is a table held in memory, with named and typed columns. A **DataFrame transformation** is an operation that takes a DataFrame and returns a new one, leaving the original unchanged.

| SQL idea | Polars method |
| --- | --- |
| `WHERE` | `.filter(...)` |
| `GROUP BY` | `.group_by(...).agg(...)` |
| Sort the output rows (`ORDER BY`) | `.sort(...)` |

Inside these methods, `pl.col("store")` means "the column named store".

#### Worked example: `daily_sales.py`

Save the table above as `events.csv`, with the header `offset,event_id,event_time,store,amount_cents`. Write times in the form `2026-03-01T09:30:00Z`, where `Z` means UTC.

```python
import sys                      # gives access to command-line arguments
from datetime import datetime   # Python's date-and-time type

import polars as pl

def extract(path):
    # A CSV file is text. Convert the time column to real UTC instants,
    # so that comparisons are about time and not about spelling.
    return pl.read_csv(path).with_columns(   # add or replace columns
        pl.col("event_time").str.to_datetime(time_zone="UTC")
    )

def transform(events, start, end):
    # Everything this function uses arrives as an argument. No clock.
    return (
        events
        # Keep [start, end). "&" means both conditions must be true.
        .filter((pl.col("event_time") >= start) & (pl.col("event_time") < end))
        # A retry can repeat an event. Keep one row per stable ID,
        # choosing the first in file order.
        .unique(subset="event_id", keep="first", maintain_order=True)
        # One output row per store.
        .group_by("store")
        .agg(
            pl.len().alias("orders"),   # len counts rows; alias names the column
            pl.col("amount_cents").sum().alias("revenue_cents"),
        )
        # group_by does not promise any row order, so impose one.
        .sort("store")
    )

def load(result):
    print(result.write_csv(), end="")   # the table as CSV text

if __name__ == "__main__":   # run this part only when the file is executed
    start = datetime.fromisoformat(sys.argv[1])   # first argument
    end = datetime.fromisoformat(sys.argv[2])     # second argument
    # Refuse ambiguous times (no zone) and empty or backward intervals.
    if start.tzinfo is None or end.tzinfo is None or start >= end:
        sys.exit("need two instants with a zone, start before end")
    load(transform(extract("events.csv"), start, end))
```

Run it for 1 March (`+00:00` means UTC):

```bash
python daily_sales.py 2026-03-01T00:00:00+00:00 2026-03-02T00:00:00+00:00
```

Output (checked with Polars 2.2.0 on Python 3.12):

```text
store,orders,revenue_cents
north,2,1500
south,1,800
```

#### Trace the rows

| Step | Rows remaining (by offset) | Why |
| --- | --- | --- |
| Extract | 0, 1, 2, 3, 4, 5, 6 | Everything in the file |
| Filter | 1, 2, 3, 5 | 0 is too early; 4 and 6 are at or after `end` |
| Deduplicate | 1, 2, 3 | 5 repeats `e3` |
| Group and sort | north: 1200 + 300; south: 800 | One row per store |

Run this next week with the same file and arguments, and the result is the same, because nothing in the calculation depends on when you run it.

#### Two beliefs to drop

**"The last 24 hours is the same as processing a named day."** A named day has fixed edges. "The last 24 hours" has edges that move with the clock. They match only if the job reads the clock at exactly the right instant, and a delayed or repeated run will not.

**"It succeeded once, so it is safe to rerun."** Success shows that the code did not crash that time. It says nothing about whether a later run sees the same inputs or produces the same result.

### Faded Example

Count page views and total viewing time for the hour from 14:00 to 15:00 UTC on 10 April. The file `views.csv` is:

```text
event_id,event_time,page,ms
v1,2026-04-10T13:59:59Z,home,120
v2,2026-04-10T14:00:00Z,home,200
v3,2026-04-10T14:20:00Z,cart,350
v3,2026-04-10T14:20:00Z,cart,350
v4,2026-04-10T14:59:59Z,home,100
v5,2026-04-10T15:00:00Z,cart,90
```

> [!question] Fill blanks A, B and C, then predict the output
>
> 
>
```python
def transform(events, start, end):
    return (
        events
        .filter(____A____)
        .unique(____B____)
        .group_by("page")
        .agg(
            pl.len().alias("views"),
            pl.col("ms").sum().alias("total_ms"),
        )
        .____C____
    )
```

> [!check]- Answer & Why  
> **A:** `(pl.col("event_time") >= start) & (pl.col("event_time") < end)`  
> This keeps `v2`, which is exactly at the start, and drops `v5`, which is exactly at the end.
>
> **B:** `subset="event_id", keep="first", maintain_order=True`  
> The repeated `v3` is one view delivered twice.
>
> **C:** `sort("page")`  
> Without it, the two output rows may come out in either order.
>
> 
>
```text
page,views,total_ms
cart,1,350
home,2,300
```

### Boundary Conditions & Failure Modes

#### The source slice changes

On 3 March, a delayed order arrives and is added to the log:

| offset | event_id | event_time | store | amount_cents |
| --- | --- | --- | --- | --- |
| 7 | e7 | 03-01 22:00 | south | 900 |

Rerunning the same command now reports south as **2 orders, 1700 cents** instead of 1 order, 800 cents. The code and interval did not change. The source rows did.

**An event-time interval alone does not freeze the input.** "Events that happened on 1 March" can keep gaining members.

One fix uses the log: record where it ended on the first run, and pass that position in. Offsets 0 to 6 give `end_offset = 7`, which is excluded just like `end`.

```python
def transform(events, start, end, end_offset):
    return (
        events
        .filter(pl.col("offset") < end_offset)   # fix the input slice first
        # ...then the same steps as before
    )
```

| Run uses | South result | Meaning |
| --- | --- | --- |
| `end_offset = 7` | 1 order, 800 | Reproduces the original report |
| `end_offset = 8` | 2 orders, 1700 | A deliberate revision that includes `e7` |

This is the log idea you met earlier: state is a fold over the log **up to a chosen offset**. The method holds only while records below that offset remain unchanged and available. If retention, compaction or manual editing removes or alters them, the original slice is gone.

#### Other hidden inputs

| Failure | Why output can differ | Repair |
| --- | --- | --- |
| Joining to a table that is updated in place | Today's values are applied to old events | Use versioned rows and an as-of join |
| Writing `datetime.now()` into an output column | Every run writes a new value | Leave it out of the result, or pass it as a parameter |
| Choosing random rows | Selection can change | Use a deterministic rule |
| Adding decimal numbers stored as floating point | Rounding can depend on the order of addition | Store money as integer cents |

#### "A day" needs a time zone

A UTC day and a local day cover different events. A local day is also not always 24 hours. In New York, 8 March 2026 lasts 23 hours because clocks jump forward. Pass both edges explicitly:

```text
start = 2026-03-08T00:00:00-05:00
end   = 2026-03-09T00:00:00-04:00
```

Adding 24 hours to `start` would run one hour into 9 March.

#### What this unit does not yet guarantee

The function **computes** the same result each time. That does not by itself make **storing** the result idempotent. A program that adds its output to a table on every run can still leave two copies.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write from a blank file  
> Create `energy.csv`:
>
> 
>
```text
event_id,event_time,meter_id,watt_hours
r1,2026-05-01T00:00:00Z,m2,40
r2,2026-05-01T12:00:00Z,m1,25
r3,2026-05-02T00:00:00Z,m1,99
r2,2026-05-01T12:00:00Z,m1,25
r4,2026-05-01T23:00:00Z,m1,35
r5,2026-04-30T23:59:59Z,m2,10
```
>
> Without looking above, write `meter_report.py`. It must take `start` and `end` as arguments and print, for each meter, the number of readings, total watt-hours and largest reading. Repeated IDs count once. Keep separate extract, transform and load functions. Predict the output for 1 May UTC before running it.

> [!check]- Answer & Why
>
> 
>
```python
import sys
from datetime import datetime

import polars as pl


def extract(path):
    return pl.read_csv(path).with_columns(
        pl.col("event_time").str.to_datetime(time_zone="UTC")
    )


def transform(events, start, end):
    return (
        events
        .filter((pl.col("event_time") >= start) & (pl.col("event_time") < end))
        .unique(subset="event_id", keep="first", maintain_order=True)
        .group_by("meter_id")
        .agg(
            pl.len().alias("readings"),
            pl.col("watt_hours").sum().alias("total_wh"),
            pl.col("watt_hours").max().alias("max_wh"),
        )
        .sort("meter_id")
    )


def load(result):
    print(result.write_csv(), end="")


if __name__ == "__main__":
    start = datetime.fromisoformat(sys.argv[1])
    end = datetime.fromisoformat(sys.argv[2])
    if start.tzinfo is None or end.tzinfo is None or start >= end:
        sys.exit("need two instants with a zone, start before end")
    load(transform(extract("energy.csv"), start, end))
```
>
> Output:
>
> 
>
```text
meter_id,readings,total_wh,max_wh
m1,2,60,35
m2,1,40,40
```
>
> `r3` is at `end`, so it is excluded. `r5` is before `start`. The second `r2` is a repeat. Check your own script for four things: no clock reading, a half-open filter, deduplication before totaling, and an explicit sort.

> [!question] Problem 2: transfer  
> A job totals each region's sales for 1 March by joining orders to a `store_region` table. On 10 March, south moves from the `coast` region to `inland`, and the table row is overwritten. In April, someone reruns 1 March with the same start, end and order rows. It succeeded the first time. Will the output match? How would you repair it?

> [!check]- Answer & Why  
> **No.** South's 1 March sales were first credited to `coast`, but the rerun credits them to `inland`. The lookup table is also a source, and it changed.
>
> Keep versioned rows with half-open validity intervals:
>
| store | region | valid_from | valid_to |
| --- | --- | --- | --- |
| south | coast | 01-01 | 03-10 |
| south | inland | 03-10 | open |
>
> Then use an as-of join: match the store where `valid_from <= event_time < valid_to`, treating "open" as having no upper limit. A 1 March order finds `coast`, whenever the job runs.
>
> If someone later **corrects** a historical version row, the input has changed again. Exact reproduction then also requires preserving the version of the lookup data that the run read.

### Retention Anchors

**Decision triggers**

- The question names a time span: pass `start` and `end` into the job.
- You are about to call `now()` inside a transformation: ask what hidden input you are adding.
- A rerun gives a different answer: compare the code, the parameters and **every** source.

**Invariants**

- Membership in an interval is `start <= event_time < end`.
- Same code, same parameters and same input slice should give the same output.
- Every time boundary states its zone.
- Output order is sorted explicitly when it matters.

**Common error traps**

- Treating "yesterday" or "the last 24 hours" as if it named fixed data.
- Assuming an event-time filter keeps late events out.
- Freezing the event rows but forgetting the lookup table.
- Treating one successful run as evidence that reruns are safe.

**Next Steps:** your job now computes a repeatable result. Next, make writing that result safe to repeat.
