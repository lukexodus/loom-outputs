## Blank-File Build: Pluggable Record Pipeline

### Advance Organizer

**Goal.** Starting from an empty folder, you will turn a written request into an installable, typed, tested program that reads records, cleans them and summarizes them.

Four words used throughout:

| Word | Meaning here |
| --- | --- |
| **Spec** | The written request saying what the program must do |
| **Domain** | The real-world subject of the spec (here, greenhouse temperatures) |
| **Record** | One bundle of related values, such as one sensor reading |
| **Pipeline** | A chain of steps that each record passes through |

**Two new skills**

1. **Modeling a domain from a spec:** deciding which things become records, which become functions, and which parts must be swappable.
2. **Injecting components through protocols:** *injecting* means handing a part to a function as an argument, so the function does not create or choose it itself.

**Refreshers**

- **Protocols (ch03.it06):** a `Protocol` names the methods a value must have. Any class with matching methods fits, without inheriting from it.
- **Context managers (ch03.it08):** `with` guarantees that cleanup, such as closing a file, happens even if an error occurs.

**Connections:** the package layout comes from ch02.it09, record invariants (facts that must stay true) from ch03.it02, and generators from ch03.it07.

**When this procedure applies:** many records of the same kind, processed one at a time, with rules that may change.

This unit uses only the standard library. NumPy arrays have not been introduced yet, so the shape-debugging drill below uses a plain Python grid.

---

### The Spec

> A greenhouse logs temperatures to a text file, one reading per line, as `sensor_id,celsius`. For each sensor, report how many readings were accepted and their mean temperature.
>
> Sensor `bed-b` reads 0.5 degrees too high. A true temperature outside -40.0 to 60.0 means a broken sensor, so reject it. The team will add more cleaning rules later.
>
> Skip blank lines. A malformed line must stop the run with a message that gives its line number.

> [!question] Entry Prediction
>
> 1. The spec mentions a greenhouse, file, line, sensor, reading, temperature, rule and mean. How many of these nouns should become classes?
> 2. `bed-b` logs `60.3`. Should that reading be kept or rejected? What would a program do if it checked the range *first*?

> [!check]- Answer & Why
>
> 1. **Not one per noun.** The design below has a record for a reading, a record for a result, and two cleaning rules. A greenhouse, file or line needs no class of its own.
> 2. **Kept.** The limit applies to the *true* temperature, which is 60.3 - 0.5 = 59.8. A program that checks the range first rejects 60.3 and loses a valid reading without any error message. Order is part of the design.

---

### Conceptual Why + Worked Example

#### Step 1: See why injection helps

Here is a naive version. It works, but every choice is locked inside it.

```python
def run() -> None:
    with open("readings.txt", encoding="utf-8") as file:   # file name fixed
        for line in file:
            sensor_id, text = line.split(",")
            celsius = float(text)
            if -40.0 <= celsius <= 60.0:                    # rule fixed
                print(sensor_id, celsius)
```

To test the range rule, you must create a file and read printed text. To add a rule, you must edit a loop that already works.

The cure is to pass in the parts that vary:

```python
run_pipeline(source, transforms)
```

- `source` is anything you can loop over that gives readings. A file reader works, and so does a list typed into a test.
- `transforms` is a list of cleaning rules. A **transform** takes one reading and returns a reading, or `None` to drop it.

(Python allows `low <= x <= high`. It means `low <= x and x <= high`.)

#### Step 2: Model the domain

Go through the spec phrase by phrase. For each, ask: is it **data that travels together**, an **action**, or a **choice that varies**?

| Spec phrase | Decision | Why |
| --- | --- | --- |
| `sensor_id,celsius` | `Reading` dataclass, frozen | Two values travel together and should not change |
| "count and mean" | `Summary` dataclass | A named result is clearer than a bare pair |
| "text file, one per line" | `read_readings` generator function | Reads one line at a time; needs no stored settings |
| "reads 0.5 too high" | `Calibrate` class | A rule with settings: which sensor, what offset |
| "reject outside -40 to 60" | `KeepRange` class | A rule with settings: low and high |
| "more cleaning rules later" | `Transform` protocol | Two rules already exist, and more are expected |
| "for each sensor" | `summarize` function | A group-by-key loop |
| "malformed line" | built-in `ValueError` | It already means "bad value" |

#### Misconception: "Good design means a class for everything"

Compare two ways to parse a line:

```python
class LineParser:                      # holds nothing
    def parse(self, line: str) -> Reading: ...

def parse_line(line: str) -> Reading: ...   # same job, less to read
```

`LineParser` has no settings, no stored state and no second version. The class adds a name to learn and an object to create, and gives nothing back.

**Rule:** add an abstraction (a class or protocol that stands for several possible parts) only when a second implementation or a test needs it.

The source shows this well. You do **not** need to write a `Source` protocol. Python's `Iterable[Reading]` already means "anything you can loop over to get readings."

#### Step 3: See the shape of the program

```mermaid
flowchart LR
    F["readings.txt"] --> S["read_readings"]
    S --> P["run_pipeline"]
    L["list of readings in a test"] -.-> P
    C["Calibrate"] -. matches .-> T["Transform protocol: apply"]
    K["KeepRange"] -. matches .-> T
    T --> P
    P --> M["summarize"]
    M --> O["print report"]
```

#### Step 4: Create the files

```
greenhouse/
├── pyproject.toml
├── readings.txt
├── src/greenhouse/
│   ├── __init__.py      (empty)
│   ├── py.typed         (empty)
│   └── pipeline.py
└── tests/
    └── test_pipeline.py
```

`py.typed` is an empty marker file that tells the type checker this installed package includes type hints.

`pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "greenhouse"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []
```

#### Step 5: Write the module

On a blank file, write in this order: **records, protocol, function headers, then bodies.** The records and headers fix what flows between steps before you worry about how each step works.

`src/greenhouse/pipeline.py`:

```python
"""Greenhouse pipeline: source -> transforms -> summary."""

from collections.abc import Iterable, Iterator, Sequence
from dataclasses import dataclass
from pathlib import Path
from typing import Protocol

# --- Records ---
@dataclass(frozen=True)          # frozen: no rule can silently edit a reading
class Reading:
    sensor_id: str
    celsius: float

@dataclass(frozen=True)
class Summary:
    count: int
    mean_celsius: float

# --- The swappable slot ---
class Transform(Protocol):
    def apply(self, reading: Reading) -> Reading | None:
        """Return a reading to keep it, or None to drop it."""
        ...

# --- Rules: neither inherits from Transform; matching shape is enough ---
@dataclass(frozen=True)
class Calibrate:
    sensor_id: str
    offset: float

    def apply(self, reading: Reading) -> Reading | None:
        if reading.sensor_id != self.sensor_id:
            return reading                      # not our sensor: unchanged
        return Reading(reading.sensor_id, reading.celsius + self.offset)

@dataclass(frozen=True)
class KeepRange:
    low: float
    high: float

    def apply(self, reading: Reading) -> Reading | None:
        if self.low <= reading.celsius <= self.high:
            return reading
        return None

# --- Source: validate here, at the boundary ---
def parse_line(line: str, line_number: int) -> Reading:
    parts = line.strip().split(",")
    if len(parts) != 2 or not parts[0].strip():
        raise ValueError(f"line {line_number}: expected sensor_id,celsius")
    try:
        celsius = float(parts[1])
    except ValueError:
        raise ValueError(f"line {line_number}: '{parts[1]}' is not a number")
    return Reading(parts[0].strip(), celsius)

def read_readings(path: Path) -> Iterator[Reading]:
    with path.open(encoding="utf-8") as file:   # closed even after an error
        for line_number, line in enumerate(file, start=1):  # count from 1
            if line.strip():                    # empty text counts as False
                yield parse_line(line, line_number)

# --- Pipeline: parts are injected as arguments ---
def apply_all(reading: Reading, transforms: Sequence[Transform]) -> Reading | None:
    current = reading
    for transform in transforms:                # list order is rule order
        result = transform.apply(current)
        if result is None:
            return None                         # dropped: skip later rules
        current = result
    return current

def run_pipeline(
    source: Iterable[Reading], transforms: Sequence[Transform]
) -> Iterator[Reading]:
    for reading in source:
        result = apply_all(reading, transforms)
        if result is not None:
            yield result                        # one at a time, never a full list

def summarize(readings: Iterable[Reading]) -> dict[str, Summary]:
    counts: dict[str, int] = {}
    totals: dict[str, float] = {}
    for reading in readings:
        key = reading.sensor_id
        counts[key] = counts.get(key, 0) + 1
        totals[key] = totals.get(key, 0.0) + reading.celsius
    return {key: Summary(counts[key], totals[key] / counts[key]) for key in counts}

# --- Wiring: the one place where real parts are chosen ---
def main() -> None:
    transforms: list[Transform] = [Calibrate("bed-b", -0.5), KeepRange(-40.0, 60.0)]
    readings = run_pipeline(read_readings(Path("readings.txt")), transforms)
    for sensor_id, summary in summarize(readings).items():
        print(f"{sensor_id}: n={summary.count} mean={summary.mean_celsius:.2f}")

if __name__ == "__main__":
    main()
```

(`Sequence` means an ordered collection such as a list. `:.2f` prints two decimal places.)

#### Step 6: Trace one run

`readings.txt` (line 4 is blank):

```
bed-a,21.5
bed-b,60.3
bed-a,999

bed-b,19.5
bed-a,22.5
```

Each line travels through the whole chain **before the next line is read**, because generators produce values only when asked.

| Line | Parsed value | After `Calibrate` | After `KeepRange` | Running total (count) |
| --- | --- | --- | --- | --- |
| 1 | bed-a 21.5 | 21.5 | kept | bed-a 21.5 (1) |
| 2 | bed-b 60.3 | about 59.8 | kept | bed-b 59.8 (1) |
| 3 | bed-a 999 | 999 | **dropped** | no change |
| 4 | blank | not reached | not reached | no change |
| 5 | bed-b 19.5 | 19.0 | kept | bed-b 78.8 (2) |
| 6 | bed-a 22.5 | 22.5 | kept | bed-a 44.0 (2) |

#### Step 7: Test the behavior

`tests/test_pipeline.py`:

```python
from pathlib import Path

import pytest

from greenhouse.pipeline import (
    Calibrate,
    KeepRange,
    Reading,
    Summary,
    Transform,
    read_readings,
    run_pipeline,
    summarize,
)

def test_calibration_happens_before_range_check() -> None:
    source = [Reading("bed-b", 60.3)]           # a plain list is the fake source
    transforms: list[Transform] = [Calibrate("bed-b", -0.5), KeepRange(-40.0, 60.0)]
    result = list(run_pipeline(source, transforms))
    assert len(result) == 1
    assert result[0].celsius == pytest.approx(59.8)   # float tolerance

@pytest.mark.parametrize(
    ("celsius", "kept"),
    [(-40.1, False), (-40.0, True), (60.0, True), (60.1, False)],
)
def test_keep_range_edges(celsius: float, kept: bool) -> None:
    result = KeepRange(-40.0, 60.0).apply(Reading("bed-a", celsius))
    assert (result is not None) == kept

def test_summarize_empty() -> None:
    assert summarize([]) == {}

def test_summarize_one_sensor() -> None:
    readings = [Reading("bed-a", 20.0), Reading("bed-a", 22.0)]
    assert summarize(readings) == {"bed-a": Summary(2, 21.0)}

def test_file_source_streams_and_names_bad_line(tmp_path: Path) -> None:
    path = tmp_path / "readings.txt"
    path.write_text("bed-a,21.5\n\nbed-a,warm\n", encoding="utf-8")
    stream = read_readings(path)
    assert next(stream) == Reading("bed-a", 21.5)   # arrives before the error
    with pytest.raises(ValueError, match="line 3"):
        next(stream)
```

#### Step 8: Install, run, and pass the quality gate

Run these inside the `greenhouse/` folder.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e .
python -m pip install pytest mypy ruff

python -m greenhouse.pipeline
python -m pytest
python -m mypy src tests
python -m ruff check .
```

The program should print:

```
bed-a: n=2 mean=22.00
bed-b: n=2 mean=39.40
```

pytest should report 8 passing tests, and mypy and ruff should report no errors.

---

### Faded Example

#### Part A: Plug in a new rule

New requirement: **ignore one named sensor while it is under repair.** Fill in every `___`. Do not edit `run_pipeline` or `summarize`.

> [!question] Complete the rule, the wiring and the test
>
> 
>
```python
@dataclass(frozen=True)
class IgnoreSensor:
    sensor_id: str

    def apply(self, reading: ___) -> ___:
        if ___:
            return ___
        return ___

# in main()
transforms: list[Transform] = [
    Calibrate("bed-b", -0.5),
    KeepRange(-40.0, 60.0),
    ___,
]

# in the tests
def test_ignore_sensor() -> None:
    source = [Reading("bed-a", 20.0), Reading("bed-c", 18.0)]
    result = list(run_pipeline(source, [___]))
    assert result == ___
```

> [!check]- Answer & Why
>
> 
>
```python
@dataclass(frozen=True)
class IgnoreSensor:
    sensor_id: str

    def apply(self, reading: Reading) -> Reading | None:
        if reading.sensor_id == self.sensor_id:
            return None
        return reading

# in main()
transforms: list[Transform] = [
    Calibrate("bed-b", -0.5),
    KeepRange(-40.0, 60.0),
    IgnoreSensor("bed-c"),
]

# in the tests (add IgnoreSensor to the import list)
def test_ignore_sensor() -> None:
    source = [Reading("bed-a", 20.0), Reading("bed-c", 18.0)]
    result = list(run_pipeline(source, [IgnoreSensor("bed-c")]))
    assert result == [Reading("bed-a", 20.0)]
```
>
> **Why:** the method name and signature match `Transform`, so the pipeline accepts the new class without changes. The test uses only the rule it is checking, so a failure points to that rule.

#### Part B: Shape-debugging drill

A teammate wants the report as a grid stored in one flat list. The shape is `(number of sensors, 2)`: column 0 is the count and column 1 is the mean. (`[0.0] * 6` makes a list of six zeros.)

```python
def flatten_report(summaries: dict[str, Summary]) -> list[float]:
    n_rows = len(summaries)
    n_cols = 2
    grid = [0.0] * (n_rows * n_cols)
    for row, summary in enumerate(summaries.values()):
        values = (float(summary.count), summary.mean_celsius)
        for col, value in enumerate(values):
            grid[row * n_rows + col] = value
    return grid
```

> [!question] Debug the shape  
> With 3 sensors: (a) what is the length of `grid`, (b) at which `(row, col)` does the program crash, (c) what is the fix, and (d) why would a test with 2 sensors miss the bug?

> [!check]- Answer & Why  
> (a) 3 × 2 = **6**, so valid positions are 0 to 5.
>
> (b) At **(2, 0)**. The code computes 2 × 3 + 0 = 6, which raises `IndexError`.
>
| `(row, col)` | Buggy position | Correct position |
| --- | --- | --- |
| (0, 0), (0, 1) | 0, 1 | 0, 1 |
| (1, 0), (1, 1) | 3, 4 | 2, 3 |
| (2, 0) | **6, crash** | 4 |
>
> Row 1 was already written to the wrong places, with no error.
>
> (c) Use `row * n_cols + col`. To get to a row, you skip whole rows, and each row is `n_cols` long.
>
> (d) With 2 sensors, `n_rows == n_cols`, so the wrong formula gives right answers. **Test grids whose two sides differ**, such as 3 × 2.

---

### Boundary Conditions & Failure Modes

**The stream can be used only once.**

```python
readings = run_pipeline(source, transforms)
first = summarize(readings)     # consumes every value
second = summarize(readings)    # {} because nothing is left
```

Build a new pipeline for a second pass. You can also store `list(readings)`, at the cost of keeping every record in memory.

**Errors appear late.** Calling `read_readings(Path("missing.txt"))` only creates the generator. `FileNotFoundError` appears when the first value is requested.

**Protocols are checked by the type checker, not while the program runs.** If you misspell `apply` as `aply`, mypy reports it. Without mypy, the program fails only when a reading reaches that rule, so empty input hides the mistake.

**Mixed rules need a type hint.** Keep `list[Transform]` on the list of rules. Without it, mypy may infer `list[object]` and reject the call to `run_pipeline`.

**One-record rules have limits.** "Drop readings far from the overall mean" cannot be decided by looking at one reading. It needs all the data first, then a second pass.

**Text can parse and still be nonsense.** `float("nan")` succeeds. `nan` means "not a number", and range comparisons with it are `False`, so `KeepRange` drops it silently. If the spec calls this malformed, reject it in `parse_line` using `math.isnan`.

**The record does not validate itself.** `parse_line` guards file input, but code can still construct `Reading("", 20.0)` directly. `frozen=True` prevents later changes; it does not check the starting values.

**Small scripts may need none of this.** A one-off calculation with one rule and no tests is fine as a single function.

---

### Exit Check (Unassisted Problem & Transfer)

Close the code above. Start in a new, empty folder.

> [!question] 1. Unassisted build: parcel weigh station  
> **Spec:** a text file holds one scan per line as `parcel_id,grams`, where grams is a whole number. Every parcel sits in a box weighing 150 g, which must be subtracted. Reject scans whose remaining weight is zero or less. More rules will come. Skip blank lines. A malformed line stops the run and names its line number. Print the accepted parcel count and total net grams.
>
> **Acceptance input** (the third line is blank):
>
> 
>
```
p1,650
p2,150

p3,1150
```
>
> **Expected output:** `parcels=2 net_grams=1500`
>
> **Deliver:**
>
> 1. A modeling table: spec phrase, decision, reason.
> 2. An installable `src` package with typed code.
> 3. Tests covering empty input, the zero-weight edge and a malformed line.
> 4. Clean runs of pytest, mypy and ruff.

> [!check]- Answer & Why  
> **Model:** a scan is a frozen record. The box weight and the minimum weight are rules with settings. A protocol is justified by two rules and the promise of more. Reading, running and totaling are functions. `Iterable` serves as the source protocol.
>
> 
>
```python
from collections.abc import Iterable, Iterator, Sequence
from dataclasses import dataclass
from pathlib import Path
from typing import Protocol


@dataclass(frozen=True)
class Parcel:
    parcel_id: str
    grams: int


class Transform(Protocol):
    def apply(self, parcel: Parcel) -> Parcel | None: ...


@dataclass(frozen=True)
class SubtractBox:
    box_grams: int

    def apply(self, parcel: Parcel) -> Parcel | None:
        return Parcel(parcel.parcel_id, parcel.grams - self.box_grams)


@dataclass(frozen=True)
class KeepAbove:
    minimum: int

    def apply(self, parcel: Parcel) -> Parcel | None:
        if parcel.grams > self.minimum:
            return parcel
        return None


def read_parcels(path: Path) -> Iterator[Parcel]:
    with path.open(encoding="utf-8") as file:
        for number, line in enumerate(file, start=1):
            if not line.strip():
                continue  # skip to the next line
            parts = line.strip().split(",")
            if len(parts) != 2 or not parts[0].strip():
                raise ValueError(f"line {number}: expected parcel_id,grams")
            try:
                grams = int(parts[1])
            except ValueError:
                raise ValueError(f"line {number}: grams must be a whole number")
            yield Parcel(parts[0].strip(), grams)


def run_pipeline(
    source: Iterable[Parcel], transforms: Sequence[Transform]
) -> Iterator[Parcel]:
    for parcel in source:
        current: Parcel | None = parcel
        for transform in transforms:
            if current is not None:
                current = transform.apply(current)
        if current is not None:
            yield current


def total(parcels: Iterable[Parcel]) -> tuple[int, int]:
    count = 0
    grams = 0
    for parcel in parcels:
        count += 1
        grams += parcel.grams
    return count, grams


def main() -> None:
    transforms: list[Transform] = [SubtractBox(150), KeepAbove(0)]
    source = read_parcels(Path("parcels.txt"))
    count, grams = total(run_pipeline(source, transforms))
    print(f"parcels={count} net_grams={grams}")


if __name__ == "__main__":
    main()
```
>
> Save this as `src/parcels/pipeline.py`. Add empty `__init__.py` and `py.typed` files, and a `pyproject.toml` whose name is `parcels`.
>
> 
>
```python
from pathlib import Path

import pytest

from parcels.pipeline import (
    KeepAbove,
    Parcel,
    read_parcels,
    total,
)


def test_empty() -> None:
    assert total([]) == (0, 0)


def test_zero_is_rejected() -> None:
    assert KeepAbove(0).apply(Parcel("p", 0)) is None


def test_bad_line(tmp_path: Path) -> None:
    path = tmp_path / "parcels.txt"
    path.write_text("p1,heavy\n", encoding="utf-8")
    with pytest.raises(ValueError, match="line 1"):
        list(read_parcels(path))
```
>
> **Why `list(...)` in the last test:** a generator does no work until values are requested.
>
> Your names and structure may differ. Judge your work by the behavior, the gate, and whether each class has a reason to exist.

> [!question] 2. Transfer: a rule that remembers  
> The scanner sometimes sends the same parcel twice. Count only the **first scan that passes the weight rules**. Do not change the reader, `run_pipeline` or `total`.
>
> Your solution must give `parcels=1 net_grams=500` for:
>
> 
>
```
p1,150
p1,650
p1,650
```
>
> Where in the rule list does your new rule go, and what happens if you reuse it for a second run?

> [!check]- Answer & Why
>
> 
>
```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class DropRepeats:
    seen: set[str] = field(default_factory=set)

    def apply(self, parcel: Parcel) -> Parcel | None:
        if parcel.parcel_id in self.seen:
            return None
        self.seen.add(parcel.parcel_id)
        return parcel
```
>
> Wire it **last**: `[SubtractBox(150), KeepAbove(0), DropRepeats()]`.
>
> - **Why last:** if it ran first, the empty-looking scan `p1,150` would mark `p1` as seen. That scan would then be rejected for weight, and the real scans would be dropped as repeats. The result would be zero parcels.
> - **Why `frozen` still works:** it stops you from rebinding `self.seen` to another object. It does not stop the set itself from changing.
> - **Reuse:** the set keeps its contents, so a second run over the same file drops everything. Create a new `DropRepeats()` for each run.
> - **Memory:** the file is still streamed, but the set grows with the number of different parcel IDs.

> [!question] 3. Design judgment  
> A teammate proposes adding `ParcelFileManager`, `TotalCalculator` and a custom `SourceProtocol`. Would you accept them for this spec?

> [!check]- Answer & Why  
> **No, not yet.** Reading and totaling hold no settings and have no second version, so functions are enough. `Iterable[Parcel]` already describes the source, and a list serves as the test fake.
>
> Revisit this if a real need appears. For example, a reader that must keep settings and be looped over repeatedly could become a class with an `__iter__` method. It would still fit `Iterable[Parcel]`.

---

### Retention Anchors

**Blank-file order**

1. Model the spec.
2. Write the records.
3. Write the protocol and function headers.
4. Write a test.
5. Write the bodies.
6. Wire the parts in `main`.
7. Run the gate.

**Decision triggers**

| If you see... | Use... |
| --- | --- |
| Values that travel together | A dataclass, frozen if they should not change |
| An action with no stored settings | A function |
| A rule with settings or memory | A small class |
| Two or more interchangeable parts | A protocol or an existing one such as `Iterable` |
| A part a test must replace | An argument, so you can inject it |

**Invariants**

- Check outside input where it enters.
- The pipeline knows the protocol, not the concrete rule classes.
- Rule order is part of the program's behavior.
- A grid position is `row * n_cols + col`.

**Error traps**

- Turning every noun into a class.
- Looping over a generator twice.
- Reusing a rule that remembers earlier records.
- Testing only square grids.
- Skipping the type checker and trusting a protocol to check itself.
