## Capstone: Concurrent Ingest to Vectorized Report

### Advance Organizer

**Goal.** Starting from an empty directory, you will build an installable package that fetches many stations' temperatures concurrently, checks them, computes a report without Python loops in the math, and tells you which step is slow.

**Prerequisite refreshers**

- **ch07.it10, shipping:** `argparse` reads the command line, a console-script entry turns a function into a command, and a wheel is the installable file.
- **ch07.it09, NumPy hand-off:** a DataFrame handles labelled columns, and `to_numpy()` passes numbers to array code.
- **ch04.it07, async ingester:** a `Semaphore` limits how many fetches run at once, and a `TaskGroup` waits for all of them.
- **ch03.it09, pluggable pipeline:** a `Protocol` lets a real source and a test fake fit the same slot.

**Two new ideas**

- A **typed data contract** is the written and checked agreement about what one stage hands to the next. A **stage** is one step of the pipeline.
- **Profiling** means measuring where the time goes. The stage that limits the total is called the **bottleneck**.

**When this applies:** batch programs that collect data, transform it and report, where the data fits in memory.

> [!question] Entry Prediction  
> A program has four stages:
>
> 1. **fetch:** 40 stations, each a 50 ms wait, at most 5 at once
> 2. **parse:** check 80,000 raw records one by one in Python
> 3. **matrix:** sort them into a 40 × 2000 table
> 4. **summarize:** NumPy means, deviations and maxima
>
> Which stage takes longest? Which is second? Would your answer change if all 40 fetches ran at once? Write your guess down before reading on.

> [!check]- Answer & Why  
> One measured run, in milliseconds:
>
| Stage | limit 5 | limit 40 |
| --- | --- | --- |
| fetch | 431 | 76 |
| parse | 60 | 58 |
| matrix | 17 | 17 |
| summarize | 0.6 | 0.6 |
>
> At limit 5, the waiting dominates: $40 / 5 = 8$ waves of 50 ms. The "math" stage, which looks like the real work, is the cheapest.
>
> At limit 40, fetch falls sharply and the plain parsing loop becomes a large share of the total. Fixing one bottleneck changes which stage matters next.

### Conceptual Why + Worked Example

#### Step 1: Trace tiny data by hand

Use 2 stations and 3 days. The table is deliberately **not square**, so that a swapped axis shows up. A **spike** is a day more than 2.0 degrees above that station's own mean.

| Station | Day 1 | Day 2 | Day 3 | Mean | Deviations | Max | Hottest day | Spikes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 20 | 22 | 27 | 23 | −3, −1, 4 | 27 | 3 | 1 |
| B | 30 | 30 | 33 | 31 | −1, −1, 2 | 33 | 3 | 0 |

B has 0 spikes because 2 is not *greater than* 2.0. These numbers become your test.

#### Step 2: Draw the contracts

```mermaid
flowchart LR
    S["Source: outside service"] -->|"raw dicts, no promises"| P["parse_all"]
    P -->|"list of Reading: fields checked"| M["to_matrix"]
    M -->|"StationMatrix: S by D, float64, finite"| C["summarize"]
    C -->|"list of StationSummary"| O["command line output"]
```

Each arrow is a contract with two halves:

| Half | Checked by | Catches |
| --- | --- | --- |
| Type annotations | mypy, before running | wrong field names, passing the wrong object |
| Runtime checks | your code, while running | bad values, wrong array shape, missing rows |

You need both. `NDArray[np.float64]` states the dtype but says nothing about the shape, so here the shape must be checked while the program runs.

#### Step 3: Create the files

```plaintext
stationreport/
├── pyproject.toml
├── src/stationreport/
│   ├── __init__.py      (empty)
│   ├── py.typed         (empty; tells type checkers the package is annotated)
│   ├── contracts.py
│   ├── ingest.py
│   ├── transform.py
│   └── cli.py
└── tests/test_pipeline.py
```

#### Step 4: `contracts.py`, written first

Write the handoff shapes before the stages, so each stage has a fixed target.

```python
"""The only shapes of data allowed to cross a stage boundary."""

from dataclasses import dataclass

import numpy as np
from numpy.typing import NDArray

class ContractError(ValueError):
    """Data broke the agreement between two stages."""

@dataclass(frozen=True)
class Reading:
    station_id: str
    day: int
    temp_c: float

@dataclass(frozen=True, eq=False)  # eq=False: == on array fields is ambiguous
class StationMatrix:
    station_ids: tuple[str, ...]  # labels the rows
    days: NDArray[np.int64]  # labels the columns
    temps: NDArray[np.float64]  # shape (n_stations, n_days)

    def __post_init__(self) -> None:  # dataclass calls this right after __init__
        expected = (len(self.station_ids), self.days.size)
        if self.temps.shape != expected:
            raise ContractError(f"temps shape {self.temps.shape}, expected {expected}")
        if self.temps.dtype != np.float64:
            raise ContractError(f"temps dtype {self.temps.dtype}, expected float64")
        if not np.isfinite(self.temps).all():  # no NaN, no infinity
            raise ContractError("temps contains NaN or infinity")

@dataclass(frozen=True)
class StationSummary:
    station_id: str
    mean_c: float
    max_c: float
    hottest_day: int
    spikes: int
```

**Why this works:** an invalid `StationMatrix` cannot be constructed, so `summarize` does not have to re-check it.

#### Step 5: `ingest.py`, fetch and then parse

Fetching and parsing are separate functions for two reasons. Fetching waits on the outside world (I/O-bound), while parsing uses the processor (CPU-bound). Keeping them apart also lets you time each one.

```python
"""Stage 1 fetches concurrently. Stage 2 turns raw dicts into typed readings."""

import asyncio
import math
from collections.abc import Sequence
from typing import Protocol

from stationreport.contracts import ContractError, Reading

Raw = dict[str, object]  # object: "could be anything, check before use"

class Source(Protocol):
    async def fetch(self, station_id: str) -> list[Raw]: ...

class SimulatedSource:
    """Stands in for a network service: waits, then returns made-up records."""

    def __init__(self, n_days: int, delay_s: float = 0.05) -> None:
        self.n_days = n_days
        self.delay_s = delay_s

    async def fetch(self, station_id: str) -> list[Raw]:
        await asyncio.sleep(self.delay_s)
        base = 20 + sum(station_id.encode()) % 10  # same ID, same numbers
        return [
            {"day": d, "temp_c": base + 0.5 * (d % 7) + (4.0 if d % 10 == 0 else 0.0)}
            for d in range(1, self.n_days + 1)
        ]

async def fetch_all(
    source: Source, station_ids: Sequence[str], limit: int
) -> dict[str, list[Raw]]:
    if limit < 1:  # Semaphore(0) would never let anyone in
        raise ContractError("limit must be at least 1")
    gate = asyncio.Semaphore(limit)

    async def fetch_one(station_id: str) -> list[Raw]:
        async with gate:  # wait for a free slot
            async with asyncio.timeout(5):  # clock starts after getting the slot
                return await source.fetch(station_id)

    async with asyncio.TaskGroup() as group:
        tasks = {sid: group.create_task(fetch_one(sid)) for sid in station_ids}
    return {sid: task.result() for sid, task in tasks.items()}  # all done here

def parse_reading(station_id: str, raw: Raw) -> Reading:
    day = raw.get("day")
    temp = raw.get("temp_c")
    if not isinstance(day, int):
        raise ContractError(f"{station_id}: day must be an int, got {day!r}")
    if not isinstance(temp, int | float) or not math.isfinite(temp):
        raise ContractError(f"{station_id}: temp_c must be finite, got {temp!r}")
    return Reading(station_id, day, float(temp))

def parse_all(raw: dict[str, list[Raw]]) -> list[Reading]:
    empty = [sid for sid, records in raw.items() if not records]
    if empty:  # otherwise the station would silently vanish
        raise ContractError(f"no records for stations {empty}")
    return [parse_reading(sid, rec) for sid, records in raw.items() for rec in records]
```

(`{day!r}` prints the value the way code would show it, so the text `'1'` looks different from the number `1`.)

#### Step 6: `transform.py`, from rows to a matrix

A matrix position carries no label. **Sort first**, then `reshape`, so that position matches meaning.

```python
"""Stage 3 builds the station-by-day matrix. Stage 4 computes on it."""

import polars as pl

from stationreport.contracts import (
    ContractError,
    Reading,
    StationMatrix,
    StationSummary,
)

def to_matrix(readings: list[Reading]) -> StationMatrix:
    if not readings:
        raise ContractError("no readings")
    frame = pl.DataFrame(
        {
            "station_id": [r.station_id for r in readings],
            "day": [r.day for r in readings],
            "temp_c": [r.temp_c for r in readings],
        },
        schema={"station_id": pl.String, "day": pl.Int64, "temp_c": pl.Float64},
    ).sort("station_id", "day")  # row order becomes matrix position

    station_ids = tuple(frame["station_id"].unique(maintain_order=True).to_list())
    days = frame["day"].unique().sort().to_numpy()
    cells = len(station_ids) * days.size
    pairs = frame.select("station_id", "day").unique().height
    if not frame.height == pairs == cells:  # no duplicates and no holes
        raise ContractError(
            "need one reading per station per day: "
            f"rows={frame.height}, unique pairs={pairs}, cells={cells}"
        )
    temps = frame["temp_c"].to_numpy().reshape(len(station_ids), days.size)
    return StationMatrix(station_ids, days, temps)

def summarize(matrix: StationMatrix, spike_c: float) -> list[StationSummary]:
    temps = matrix.temps  # (S, D)
    means = temps.mean(axis=1, keepdims=True)  # (S, 1)
    deviation = temps - means  # (S, D) - (S, 1) -> (S, D)
    spikes = (deviation > spike_c).sum(axis=1)  # (S,)  True counts as 1
    maxima = temps.max(axis=1)  # (S,)
    hottest = matrix.days[temps.argmax(axis=1)]  # (S,) positions -> day labels
    columns = zip(matrix.station_ids, means[:, 0], maxima, hottest, spikes, strict=True)
    return [  # loops once per station, only to build output objects
        StationSummary(sid, float(mean), float(high), int(day), int(count))
        for sid, mean, high, day, count in columns
    ]
```

`strict=True` makes `zip` raise an error if the lengths differ, instead of silently stopping at the shortest.

Shapes for the hand trace ($S = 2$, $D = 3$):

| Name | Shape | Value |
| --- | --- | --- |
| `temps` | (2, 3) | `[[20,22,27],[30,30,33]]` |
| `means` | (2, 1) | `[[23],[31]]` |
| `deviation` | (2, 3) | `[[-3,-1,4],[-1,-1,2]]` |
| `spikes` | (2,) | `[1, 0]` |

In general, for station $s$ and day $j$:

$$
\text{dev}_{s,j} = T_{s,j} - \frac{1}{D}\sum_{k=0}^{D-1} T_{s,k}
$$

#### Step 7: `cli.py`, wiring and timing

```python
"""Command line: wires the stages together and times each one."""

import argparse
import asyncio
import sys
import time
from collections.abc import Iterator
from contextlib import contextmanager

from stationreport.contracts import ContractError
from stationreport.ingest import SimulatedSource, fetch_all, parse_all
from stationreport.transform import summarize, to_matrix

@contextmanager
def timed(stage: str, seconds: dict[str, float]) -> Iterator[None]:
    start = time.perf_counter()
    try:
        yield
    finally:  # record the time even if the stage fails
        seconds[stage] = time.perf_counter() - start

def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(prog="stationreport")
    parser.add_argument("stations", nargs="+")  # one or more
    parser.add_argument("--days", type=int, default=7)
    parser.add_argument("--limit", type=int, default=5)
    parser.add_argument("--spike", type=float, default=2.0)
    parser.add_argument("--timings", action="store_true")  # on/off switch
    args = parser.parse_args(argv)

    seconds: dict[str, float] = {}
    status = 0
    try:
        source = SimulatedSource(args.days)
        with timed("fetch", seconds):
            raw = asyncio.run(fetch_all(source, args.stations, args.limit))
        with timed("parse", seconds):
            readings = parse_all(raw)
        with timed("matrix", seconds):
            matrix = to_matrix(readings)
        with timed("summarize", seconds):
            report = summarize(matrix, args.spike)
        for s in report:
            print(
                f"{s.station_id} mean={s.mean_c:.2f} max={s.max_c:.2f} "
                f"hottest_day={s.hottest_day} spikes={s.spikes}"
            )
    except* (ContractError, TimeoutError) as group:
        for error in group.exceptions:
            print(f"error: {error!r}", file=sys.stderr)
        status = 1  # `return` is a syntax error inside except*

    if args.timings:
        for stage, spent in seconds.items():
            print(f"{stage:<10}{spent * 1000:8.1f} ms", file=sys.stderr)
    return status

if __name__ == "__main__":
    raise SystemExit(main())
```

A `TaskGroup` reports failures as an `ExceptionGroup`, which is why this uses `except*`. It also catches a plain `ContractError` raised by the later stages.

#### Step 8: Tests and project file

`tests/test_pipeline.py`:

```python
import asyncio

import numpy as np
import pytest

from stationreport.contracts import ContractError, StationMatrix
from stationreport.ingest import Raw, fetch_all, parse_all
from stationreport.transform import summarize, to_matrix

class FakeSource:
    def __init__(self, data: dict[str, list[float]]) -> None:
        self.data = data
        self.active = 0
        self.peak = 0

    async def fetch(self, station_id: str) -> list[Raw]:
        self.active += 1
        self.peak = max(self.peak, self.active)
        await asyncio.sleep(0)  # let other tasks run
        self.active -= 1
        rows: list[Raw] = [
            {"day": day, "temp_c": temp}
            for day, temp in enumerate(self.data[station_id], start=1)
        ]
        return rows[::-1]  # deliberately out of order

@pytest.mark.asyncio
async def test_matches_hand_trace() -> None:
    source = FakeSource({"A": [20, 22, 27], "B": [30, 30, 33]})
    raw = await fetch_all(source, ["B", "A"], limit=2)
    a, b = summarize(to_matrix(parse_all(raw)), spike_c=2.0)
    assert (a.station_id, a.hottest_day, a.spikes) == ("A", 3, 1)
    assert (b.station_id, b.hottest_day, b.spikes) == ("B", 3, 0)
    np.testing.assert_allclose([a.mean_c, b.mean_c], [23.0, 31.0])

@pytest.mark.asyncio
async def test_limit_is_respected() -> None:
    source = FakeSource({name: [1.0] for name in "ABCDE"})
    await fetch_all(source, list("ABCDE"), limit=2)
    assert source.peak == 2

@pytest.mark.parametrize(
    "raw",
    [
        {"day": "1", "temp_c": 20.0},
        {"day": 1},
        {"day": 1, "temp_c": float("nan")},
    ],
)
def test_bad_record_rejected(raw: Raw) -> None:
    with pytest.raises(ContractError):
        parse_all({"A": [raw]})

def test_missing_day_rejected() -> None:
    readings = parse_all(
        {
            "A": [{"day": 1, "temp_c": 1.0}, {"day": 2, "temp_c": 2.0}],
            "B": [{"day": 1, "temp_c": 3.0}],
        }
    )
    with pytest.raises(ContractError, match="one reading per station"):
        to_matrix(readings)

def test_transposed_matrix_rejected() -> None:
    with pytest.raises(ContractError, match="shape"):
        StationMatrix(("A", "B"), np.array([1, 2, 3]), np.zeros((3, 2)))
```

`pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=69"]
build-backend = "setuptools.build_meta"

[project]
name = "stationreport"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["numpy>=2", "polars>=1"]

[project.optional-dependencies]
dev = ["pytest", "pytest-asyncio", "mypy", "ruff"]

[project.scripts]
stationreport = "stationreport.cli:main"

[tool.pytest.ini_options]
asyncio_default_fixture_loop_scope = "function"
```

#### Step 9: Gate, build, clean install

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -e ".[dev]" build     # [dev] adds the optional tools
pytest && mypy --strict src tests && ruff check . && ruff format --check .
python -m build --wheel
python -m venv /tmp/clean
/tmp/clean/bin/python -m pip install dist/*.whl
/tmp/clean/bin/stationreport S01 S02 --days 10
```

With Python 3.12, NumPy 2.5 and Polars 2.2, the tests and checks passed and the clean install printed:

```plaintext
S01 mean=21.75 max=25.50 hottest_day=10 spikes=1
S02 mean=22.75 max=26.50 hottest_day=10 spikes=1
```

#### Step 10: Profile before changing anything

**Misconception to refute: "I can see the slow stage by reading the code."** Reading shows *what* runs, not *how long* it takes. Measure in two passes.

**Pass 1: stage timers**, to find the slow stage. Run each setting several times.

```bash
stationreport $(seq -f 'S%02g' 0 39) --days 2000 --limit 5 --timings > /dev/null
stationreport $(seq -f 'S%02g' 0 39) --days 2000 --limit 40 --timings > /dev/null
```

**Pass 2: `cProfile`**, to look inside. It is a standard-library tool that records every function call.

```bash
python -m cProfile -s tottime -m stationreport.cli \
    $(seq -f 'S%02g' 0 39) --days 2000 --limit 40
```

Trimmed output from a measured run (seconds):

| ncalls | tottime | cumtime | function | Meaning |
| --- | --- | --- | --- | --- |
| 80000 | 0.094 | 0.161 | `parse_reading` | your checking loop |
| 11 | 0.050 | 0.050 | `epoll.poll` | the event loop waiting |
| 401 | 0.026 | 0.026 | `marshal.loads` | Python loading imports |
| 80 | 0.025 | 0.025 | `fetch` | building fake records |

`tottime` is time inside that function alone. `cumtime` includes everything it calls. The 80 calls to `fetch` for 40 stations happen because each resume after `await` is counted again.

The profiler adds its own cost to every call. Parsing took about 60 ms on the stage timer but about 170 ms (cumulative, `parse_all`) under `cProfile`. Use timers for durations and `cProfile` for ranking.

#### Step 11: Measure conversion cost

> [!question] Predict the conversions  
> `np.shares_memory(a, b)` is `True` if two arrays use the same memory. Each series below is converted twice. For which is `shared` True, and what dtype comes out?
>
> 
>
```python
import numpy as np
import polars as pl

def report(name: str, s: pl.Series) -> None:
    a, b = s.to_numpy(), s.to_numpy()
    print(name, a.dtype, np.shares_memory(a, b), a.flags.writeable)

report("clean", pl.Series([1, 2, 3]))
report("null", pl.Series([1, None, 3]))
report("text", pl.Series(["a", "b", "c"]))
```

> [!check]- Answer & Why
>
> 
>
```plaintext
clean int64 True False
null float64 False True
text object False True
```
>
> - **clean:** both arrays look at the Polars buffer itself. This is **zero-copy** (no data duplicated), so the array is read-only.
> - **null:** NumPy integers have no "missing" value, so a new float array is built with NaN. The dtype changed without any error.
> - **text:** the result is an array of references to Python objects, which has to be built.

**Misconception to refute: "Converting between libraries is always free."** For 10 million floats, one measured run gave:

| Conversion | Time |
| --- | --- |
| Polars to NumPy, no nulls (zero-copy) | about 0.001 ms |
| Polars to NumPy, one null (copy) | about 40 ms |
| Python list to Polars (copy) | about 80 ms |

To make a surprise copy fail loudly, use `series.to_numpy(allow_copy=False)`, which raises `RuntimeError` if a copy would be needed.

### Faded Example

A shop sales pipeline has the same skeleton. Fill blanks **A to E** in a new file, then run it.

```python
import asyncio
from dataclasses import dataclass
from typing import Protocol

import numpy as np
from numpy.typing import NDArray

class SalesSource(Protocol):
    async def fetch(self, shop: str) -> list[int]: ...  # sales per hour

@dataclass(frozen=True, eq=False)
class SalesMatrix:
    shops: tuple[str, ...]
    counts: NDArray[np.int64]  # (n_shops, n_hours)

    def __post_init__(self) -> None:
        if ____A____:  # not 2-D, or row count disagrees with shops
            raise ValueError(f"bad shape {self.counts.shape}")

async def fetch_all(
    source: SalesSource, shops: list[str], limit: int
) -> list[list[int]]:
    gate = asyncio.Semaphore(limit)

    async def one(shop: str) -> list[int]:
        ____B____  # respect the limit
            return await source.fetch(shop)

    return await asyncio.gather(____C____)  # results in input order

def hourly_share(matrix: SalesMatrix) -> NDArray[np.float64]:
    """Each hour's fraction of its own shop's daily total."""
    totals = matrix.counts.sum(axis=____D____, keepdims=____E____)
    return matrix.counts / totals

class Fake:
    async def fetch(self, shop: str) -> list[int]:
        return {"A": [1, 1, 2, 4], "B": [5, 0, 0, 5]}[shop]

rows = asyncio.run(fetch_all(Fake(), ["A", "B"], 1))
matrix = SalesMatrix(("A", "B"), np.array(rows, dtype=np.int64))
print(hourly_share(matrix))
```

> [!question] Fill A to E and predict the printed array

> [!check]- Answer & Why
>
> - **A:** `self.counts.ndim != 2 or self.counts.shape[0] != len(self.shops)`. Check `ndim` first so the shape test is meaningful.
> - **B:** `async with gate:`. The slot is released even if the fetch raises.
> - **C:** `*(one(shop) for shop in shops)`. `gather` takes separate arguments, so unpack them.
> - **D:** `1`. Collapse the hours to get one total per shop.
> - **E:** `True`. Totals become (2, 1), which stretches across (2, 4). Shape (2,) would not align with the 4 columns.
>
> 
>
```plaintext
[[0.125 0.125 0.25  0.5  ]
 [0.5   0.    0.    0.5  ]]
```
>
> A shop with zero total sales would produce NaN. Decide on that case before shipping.

#### Shape-debugging drill

> [!question] Error, correct or silently wrong?  
> `t = np.array([[20., 22, 27], [30, 30, 33]])`, shape (2, 3), rows are stations. Predict each result and its shape.
>
> 1. `t - t.mean(axis=1)`
> 2. `t - t.mean(axis=0)`
> 3. `t.argmax(axis=0)` (intended: hottest day per station)
> 4. `t.reshape(3, 2)` (intended: transpose)
> 5. What happens to line 1 if `t` is 3 × 3?

> [!check]- Answer & Why
>
> 1. **Error:** `operands could not be broadcast together with shapes (2,3) (2,)`. Right alignment compares 3 with 2. Fix with `keepdims=True`.
> 2. **Silently wrong:** `[[-5,-4,-3],[5,4,3]]`. It compares each station with the daily average across stations.
> 3. **Silently wrong:** `[1, 1, 1]`, shape (3,). It answers "which station was hottest each day". Use `axis=1`.
> 4. **Silently wrong:** `[[20,22],[27,30],[30,33]]`. `reshape` keeps the reading order. A transpose is `t.T`.
> 5. It **runs** and subtracts the means along the wrong direction. This is why test data should not be square.

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| *Every* station is missing day 5 | Grid check passes, since it only proves a rectangle | Compare `days` with the expected range |
| Writing into a frozen dataclass's array | `frozen` blocks reassigning the field, not editing array contents | Treat inputs as read-only, or copy and set the flag |
| Parsing inside a long-running async server | The CPU loop stalls every task | `await asyncio.to_thread(parse_all, raw)` keeps the loop responsive, though it may not finish parsing faster |
| One timing run | Noise looks like a result | Repeat and compare |
| Tuning a stage that is 1% of the total | Saves at most 1% | Optimize only a measured bottleneck that misses a stated target |
| Data larger than memory | Lists of dicts and a dense matrix do not fit | Stream |

**Streaming** means processing the data in pieces instead of loading all of it. In Polars, start lazily from the file:

```python
import polars as pl

readings = pl.scan_csv(
    "meters.csv",
    schema={"meter_id": pl.String, "hour": pl.Int64, "kwh": pl.Float64},
)
stats = readings.group_by("meter_id").agg(
    mean=pl.col("kwh").mean(),
    std=pl.col("kwh").std(ddof=0),  # Polars defaults to 1, NumPy to 0
)
hits = readings.join(stats, on="meter_id").filter(
    (pl.col("std") > 1e-9)
    & (pl.col("kwh") - pl.col("mean") > 1.2 * pl.col("std"))
)
hits.sink_csv("hits.csv")  # writes the result without returning it to Python
```

(`ddof` is the number subtracted from the count before dividing when computing spread.) For a small result you want in memory, use `.collect(engine="streaming")`. Not every operation can stream, so check peak memory on a realistic file.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Blank-file build: `meterreport`  
> Start in an empty directory with this page closed. Build an installable package.
>
> **Input:** `async fetch(meter_id) -> list[dict[str, object]]`, records like `{"hour": 1, "kwh": 2.0}`.
>
> **Required**
>
> - `fetch_all(source, meter_ids, limit)` with a `Protocol`, limit and timeout.
> - `parse_all(raw)`: reject a non-int hour, non-finite or negative kWh, and empty meters.
> - `to_matrix(readings)`: a contract of shape (meters, hours), with no Python loop for sorting or filling cells.
> - `zscores(matrix)`: per meter, $z = (x - \text{mean}) / \text{std}$ using NumPy's default std. A constant meter gets all zeros.
> - `unusual(matrix, threshold) -> list[tuple[str, int]]` of (meter, hour) where $z >$ threshold.
> - A command with `--limit` and `--timings`, plus tests with a fake source.
>
> **Hand values:** M1 = `[2, 2, 8]`, M2 = `[0.1, 0.1, 0.1]`, threshold 1.2 gives `[("M1", 3)]`.
>
> **Done when:** pytest, `mypy --strict` and ruff pass, and the wheel runs in a fresh environment.

> [!check]- Answer & Why  
> `fetch_all`, `parse_all`, `cli.py` and `pyproject.toml` follow the worked example with the names changed. Your parser also needs `kwh < 0` rejection. The new parts are:
>
> 
>
```python
@dataclass(frozen=True, eq=False)
class MeterMatrix:
    meter_ids: tuple[str, ...]
    hours: NDArray[np.int64]
    kwh: NDArray[np.float64]  # (n_meters, n_hours)

    def __post_init__(self) -> None:
        expected = (len(self.meter_ids), self.hours.size)
        if self.kwh.shape != expected:
            raise ContractError(f"kwh shape {self.kwh.shape}, expected {expected}")
        if self.kwh.dtype != np.float64:
            raise ContractError(f"kwh dtype {self.kwh.dtype}, expected float64")
        if not (np.isfinite(self.kwh) & (self.kwh >= 0)).all():
            raise ContractError("kwh must be finite and non-negative")


def to_matrix(readings: list[Reading]) -> MeterMatrix:
    if not readings:
        raise ContractError("no readings")
    frame = pl.DataFrame(
        {
            "meter_id": [r.meter_id for r in readings],
            "hour": [r.hour for r in readings],
            "kwh": [r.kwh for r in readings],
        },
        schema={"meter_id": pl.String, "hour": pl.Int64, "kwh": pl.Float64},
    ).sort("meter_id", "hour")
    meter_ids = tuple(frame["meter_id"].unique(maintain_order=True).to_list())
    hours = frame["hour"].unique().sort().to_numpy()
    pairs = frame.select("meter_id", "hour").unique().height
    if not frame.height == pairs == len(meter_ids) * hours.size:
        raise ContractError("need exactly one reading per meter per hour")
    kwh = frame["kwh"].to_numpy().reshape(len(meter_ids), hours.size)
    return MeterMatrix(meter_ids, hours, kwh)


def zscores(matrix: MeterMatrix) -> NDArray[np.float64]:
    values = matrix.kwh  # (M, H)
    deviation = values - values.mean(axis=1, keepdims=True)  # (M, H)
    std = values.std(axis=1, keepdims=True)  # (M, 1)
    flat = std < 1e-9  # constant rows, allowing rounding dust
    return np.where(flat, 0.0, deviation / np.where(flat, 1.0, std))


def unusual(matrix: MeterMatrix, threshold: float) -> list[tuple[str, int]]:
    rows, cols = np.where(zscores(matrix) > threshold)  # positions of True cells
    return [
        (matrix.meter_ids[row], int(matrix.hours[col]))
        for row, col in zip(rows, cols, strict=True)
    ]
```
>
> **Why the tolerance:** for `[0.1, 0.1, 0.1]`, NumPy gives a mean of `0.10000000000000002` and a std of about `1.4e-17`, not 0. A test for `std == 0` misses it, and every z-score becomes −1. The `1e-9` cutoff suits this scale; choose it to match your units.
>
> **Why two `np.where` calls:** the inner one replaces the divisor before dividing. The outer one sets flat rows to zero.
>
> **M1 check:** mean 4, std $\sqrt{8} \approx 2.83$, so z ≈ −0.71, −0.71, 1.41.

> [!question] Transfer 1: "Make the math faster"  
> An 80-meter job has these timings with `--limit 1` and a 50 ms wait per meter: fetch 4.0 s, parse 0.02 s, matrix 0.01 s, zscores 0.001 s. A colleague wants to rewrite the NumPy code. What do you do, and what do you predict?

> [!check]- Answer & Why  
> Leave the math alone. It is under 0.1% of the total, so even making it free changes nothing noticeable. Fetch is about 99%. With `--limit 16` there are $80/16 = 5$ waves, so predict about 0.25 s of fetching. Measure to confirm, and stay within what the service allows: more concurrency can cause rejections or timeouts.

> [!question] Transfer 2: A new constraint  
> The input is now one 40 GB CSV on a 16 GB computer, and you need each meter's total per day. The file has `meter_id`, `day` and `kwh` columns. Which parts of your design survive?

> [!check]- Answer & Why  
> The **contracts** survive: an explicit schema and checks on values. `fetch_all` is not needed for one local file. The list of `Reading` objects and the full matrix must go.
>
> Use `pl.scan_csv(...)`, then `group_by("meter_id", "day").agg(pl.col("kwh").sum())`, then `sink_csv(...)`. Check bad values with expressions too, because streaming does not excuse validation. Note that Polars `sum` skips nulls, so count and reject them explicitly.

### Retention Anchors

**Build order:** hand trace → contracts → signatures and tests → stages → command line → gate → wheel → measure.

| When you see | Do |
| --- | --- |
| Data crossing from one stage to another | Name its type and check what the type cannot express |
| Rows becoming a matrix | Sort, check the full grid, then reshape |
| A reduction used in later arithmetic | Write the shape and consider `keepdims=True` |
| "It's slow" | Time the stages before editing code |
| Moving data between libraries | Check dtype, nulls and whether it copies |
| Waiting dominates | Raise concurrency within the service's limit |
| Data exceeds memory | Scan lazily and stream |

**Invariants**

- Row `i` of the matrix always belongs to `station_ids[i]`, and column `j` to `days[j]`.
- A stage receives only data that satisfies its contract.
- A speed claim needs a before and an after measurement.

**Common traps:** square test data, `reshape` used as a transpose, `std == 0` on floats, assuming `to_numpy()` never copies, and reading `cProfile` times as normal run times.
