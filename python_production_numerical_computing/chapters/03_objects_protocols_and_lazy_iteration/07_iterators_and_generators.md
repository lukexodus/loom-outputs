## Iterators and Generators

### Advance Organizer

**Where this fits:** dunder methods → **iteration (this unit)** → context managers (next unit).

**The problem:** a log file has ten million lines and you want one average. If you build a list of all the lines first, memory use grows with the file. If you handle one line, discard it, and then fetch the next, memory use stays about the same however long the file is.

Two refreshers:

- **Dunder methods:** built-in syntax calls specially named methods, so `len(x)` runs `x.__len__()`.
- **Comprehensions:** `[f(x) for x in data]` builds a whole list now, while `(f(x) for x in data)` produces values only when asked.

| New term | Plain meaning |
| --- | --- |
| **Lazy** | A value is computed only when something asks for it |
| **Constant memory** | Memory use does not grow as the number of items grows |
| **Pipeline** | Steps connected so that each one feeds the next |

This unit's shape-debugging uses plain-Python `(rows, columns)` grids. NumPy arrays and broadcasting are outside its scope.

> [!question] Entry Prediction  
> A function containing the word `yield` behaves differently from the functions you have written so far. Write down the exact output, line by line, before reading on.
>
> 
>
```python
from collections.abc import Iterator

def countdown(start: int) -> Iterator[int]:
    print("body starts")
    while start > 0:
        yield start
        start -= 1
    print("body ends")

gen = countdown(2)
print("created")
print(next(gen))
print("between")
print(next(gen))
```

> [!check]- Answer & Why
>
> 
>
```text
created
body starts
2
between
1
```
>
> - `countdown(2)` runs **none** of the body. It only creates an object that is ready to run it, so `created` appears first.
> - The first `next(gen)` runs the body until it reaches `yield`, then pauses there.
> - The second `next(gen)` continues from that pause, so `body starts` is not printed again.
> - `body ends` never appears, because nobody asked the body to continue past the second `yield`.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A list and a bookmark

Think of a book and a bookmark. The book holds the pages. The bookmark remembers where you are. Run this in a REPL:

```python
>>> readings = [18, 21]
>>> cursor = iter(readings)
>>> next(cursor)
18
>>> next(cursor)
21
>>> next(cursor)
Traceback (most recent call last):
  ...
StopIteration
```

- An **iterable** is an object you can ask for a bookmark, using `iter(x)`. The list is the book.
- An **iterator** is the bookmark. `next(it)` returns the next item and moves forward.
- `StopIteration` is the exception that means "there are no more items".

These are dunder methods again: `iter(x)` calls `x.__iter__()`, and `next(it)` calls `it.__next__()`.

| Object | Iterable? | Iterator? | Is `iter(x) is x`? |
| --- | --- | --- | --- |
| list, string, dict, set | yes | no | `False`: you get a new bookmark |
| open file | yes | yes | `True` |
| generator object | yes | yes | `True` |

Every iterator is also iterable, because asking it for an iterator returns itself. Not every iterable is an iterator: `next([18, 21])` raises `TypeError`.

#### Step 2: What `for` really does

`for value in readings:` performs these steps for you. (`break` leaves the loop immediately.)

```python
readings = [18, 21]
cursor = iter(readings)
while True:
    try:
        value = next(cursor)
    except StopIteration:
        break
    print(value)
```

A `for` loop therefore works with anything that answers `iter` and then `next`.

#### Step 3: Writing your own iterator with `yield`

A function with `yield` in its body is a **generator function**. Calling it gives a **generator object**, which is an iterator. The annotation `Iterator[int]` means "something you can call `next` on, which produces ints".

```python
def countdown(start: int) -> Iterator[int]:   # L1
    print("body starts")                      # L2
    while start > 0:                          # L3
        yield start                           # L4
        start -= 1                            # L5
    print("body ends")                        # L6
```

Trace `gen = countdown(2)`:

| Caller does | Body lines that run | `start` | Caller receives | Generator afterwards |
| --- | --- | --- | --- | --- |
| `gen = countdown(2)` | none | 2 | the generator object | not started |
| `next(gen)` | L2, L3, L4 | 2 | `2` | paused at L4 |
| `next(gen)` | L5, L3, L4 | 1 | `1` | paused at L4 |
| `next(gen)` | L5, L3 (false), L6 | 0 | `StopIteration` | finished |
| `next(gen)` | none | none | `StopIteration` | still finished |

```mermaid
stateDiagram-v2
    [*] --> NotStarted: call the generator function
    NotStarted --> Running: next
    Running --> Paused: reach yield and hand out a value
    Paused --> Running: next continues after that yield
    Running --> Finished: body ends or return, raises StopIteration
    Finished --> Finished: next raises StopIteration again
```

**The invariant rule:**

1. Calling a generator function runs zero lines of its body.
2. Each `next` runs from the current position to the next `yield`.
3. `yield` hands out a value and keeps the local names and the position.
4. Reaching the end, or a `return`, finishes the generator for good.

#### Step 4: Worked example of a chained lazy pipeline

**Task:** find the mean of the numbers in a text file, skipping blank lines and `#` comment lines, without building a list.

Save this as `temps.py` and run `python temps.py`. It writes its own sample file, `temps.txt`, in the working directory.

```python
from collections.abc import Iterable, Iterator
from pathlib import Path

def read_lines(path: Path) -> Iterator[str]:
    with path.open(encoding="utf-8") as handle:
        for line in handle:
            yield line

def data_lines(lines: Iterable[str]) -> Iterator[str]:
    for line in lines:
        text = line.strip()
        if text and not text.startswith("#"):
            yield text

def to_floats(texts: Iterable[str]) -> Iterator[float]:
    for text in texts:
        yield float(text)

def mean(values: Iterable[float]) -> float:
    total = 0.0
    count = 0
    for value in values:
        total += value
        count += 1
    if count == 0:
        raise ValueError("no data lines")
    return total / count

def main() -> None:
    path = Path("temps.txt")
    path.write_text("# sensor log\n21.5\n\n19.0\n25.5\n", encoding="utf-8")
    values = to_floats(data_lines(read_lines(path)))
    print(f"mean = {mean(values):.2f}")

if __name__ == "__main__":
    main()
```

Output: `mean = 22.00`

| Design step | Why |
| --- | --- |
| `Path` from `pathlib` | An object holding a file location, with `.open()` and `.write_text()` |
| `read_lines` yields inside `with` | It hands out one line while the file stays open. The `with` block has not ended, only paused |
| Stages accept `Iterable[str]`, meaning anything you can loop over that gives strings | Tests can pass a small list instead of a real file |
| `if text and ...` | An empty string counts as false, so blank lines are dropped |
| `mean` keeps `total` and `count` | A running accumulator needs no stored list, and `len()` does not work on generators |
| `values = ...` line | It only connects the stages. No body has run and the file is not yet open |

`mean` drives everything. Each time it asks for a value, the request travels back to the file:

```mermaid
sequenceDiagram
    participant M as mean
    participant F as to_floats
    participant D as data_lines
    participant R as read_lines
    M->>F: next
    F->>D: next
    D->>R: next
    R-->>D: comment line
    Note over D: reject it and ask again
    D->>R: next
    R-->>D: line 21.5 with newline
    D-->>F: text 21.5
    F-->>M: float 21.5
```

| Request from `mean` | Lines pulled from the file | Value delivered | `total`, `count` |
| --- | --- | --- | --- |
| 1st | comment (rejected), `21.5` | 21.5 | 21.5, 1 |
| 2nd | blank (rejected), `19.0` | 19.0 | 40.5, 2 |
| 3rd | `25.5` | 25.5 | 66.0, 3 |
| 4th | none left | `StopIteration` | loop ends |

At the end, each stage's `for` loop sees that its source is finished. That stage then finishes too, which signals the stage after it.

#### Step 5: Measure the memory

`tracemalloc` is a standard-library memory meter. Its **peak** is the largest number of bytes in use at one time.

```python
import tracemalloc

def peak_bytes(n: int, *, keep_list: bool) -> int:
    tracemalloc.start()
    if keep_list:
        sum([i * i for i in range(n)])
    else:
        sum(i * i for i in range(n))
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    return peak

for n in (100_000, 1_000_000):
    print(n, peak_bytes(n, keep_list=True), peak_bytes(n, keep_list=False))
```

> [!question] Predict the Measurement  
> When `n` becomes ten times larger, what happens to each peak? Commit to an answer, then run it.

> [!check]- Answer & Why  
> The list peak grows roughly tenfold, because all `n` results exist at once. The generator peak stays small and nearly flat, because each square can be discarded after `sum` adds it. Exact byte counts depend on your Python build. Both versions still do `n` multiplications, so laziness saves memory, not the amount of counting work.

---

### First-Principles Mechanism & Misconceptions

#### Why a generator can resume

A normal function call creates a **call frame**, which holds its local names and current position. `return` discards that frame.

A generator object keeps its frame. At `yield`, the frame is set aside inside the object. At the next `next`, the same frame continues. Python knows to do this because `yield` appears anywhere in the function body.

#### Misconception 1: "Calling a generator function runs its body"

> [!question] Predict  
> Does this program raise an error, and if so, where?
>
> 
>
```python
def squares(n: int) -> Iterator[int]:
    if n < 0:
        raise ValueError("n must be >= 0")
    for i in range(n):
        yield i * i

result = squares(-1)
print("no error yet")
```

> [!check]- Answer & Why  
> **Refute:** it prints `no error yet` and raises nothing. The `if` is part of the body, and no line of the body has run. The `ValueError` would appear only at the first `next(result)`, possibly far from the faulty call.
>
> **Repair:** to validate at call time, use a normal function (no `yield`) that checks first and then returns a generator:
>
> 
>
```python
def squares(n: int) -> Iterator[int]:
    if n < 0:
        raise ValueError("n must be >= 0")
    return (i * i for i in range(n))
```

#### Misconception 2: "`yield` ends the function like `return`"

> [!question] Predict
>
> 
>
```python
def two_steps() -> Iterator[str]:
    yield "a"
    print("still alive")
    yield "b"

print(list(two_steps()))
```

> [!check]- Answer & Why
>
> 
>
```text
still alive
['a', 'b']
```
>
> **Refute:** code after the first `yield` did run. `list` keeps calling `next` until `StopIteration`.
>
> **Repair:** read `yield` as "hand this out and **pause**". Read `return` as "**finish**".

#### Boundary: generators are single-pass

```python
values = (x for x in [1, 2, 3])
print(sum(values))   # 6
print(sum(values))   # 0, with no error
```

The bookmark is already at the end. There is no rewind.

| What you need | Does a generator fit? |
| --- | --- |
| One pass over large or endless data | Yes |
| Two or more passes | No. Build `items = list(gen)`, if it fits in memory |
| `len(x)` or `x[0]` | No. Both raise `TypeError` |
| Sorted output | `sorted(gen)` works, but it builds a list of everything |
| A test such as `5 in gen` | Works, but consumes items up to the match, or all of them |

Never call `list` or `sum` on a generator that has no end: the call cannot finish. "Constant memory" also assumes that each item has a bounded size. A file that is one enormous line is still loaded as one enormous string.

---

### Contrasting Cases

| Code | Work done immediately | Holds all results? | Second pass |
| --- | --- | --- | --- |
| `[x * 2 for x in data]` | all of it | yes | works |
| `(x * 2 for x in data)` | no doubling yet | no | empty |
| call to a function with `yield` | none of the body | no | empty, unless you call the function again |
| **Non-example:** `return x * 2` inside a loop | runs until the first item | no, only one result | each call starts over |

The non-example in full:

```python
def first_double(data: list[int]) -> int | None:
    for x in data:
        return x * 2      # finishes the function on the first item
    return None
```

`first_double([4, 5])` gives `8`. It can never produce `10`.

**A reusable iterable.** An object whose `__iter__` builds a *new* generator can be looped over repeatedly:

```python
class DataFile:
    def __init__(self, path: Path) -> None:
        self.path = path

    def __iter__(self) -> Iterator[str]:
        return data_lines(read_lines(self.path))
```

Each `for` loop calls `__iter__` and reads the file again. Memory stays low, but the reading time is paid on every pass.

#### Faded Example 1: fill the two blanks

> [!question] Running totals  
> Complete the function so that `list(running_totals([5, 2, 4]))` equals `[5, 7, 11]`.
>
> 
>
```python
def running_totals(values: Iterable[int]) -> Iterator[int]:
    total = ____
    for value in values:
        total += value
        ____ total
```

> [!check]- Answer & Why  
> The blanks are `0` and `yield`. `total` survives between `next` calls because the generator keeps its frame. With `return` instead of `yield`, the function would be a normal function that returns `5` once.

#### Faded Example 2: shape debugging

> [!question] Why does a 2 × 3 grid crash?  
> The expected shape is `(2, 3)`. Name the failing line, explain the cause, then rewrite `shape` so that it makes one pass and rejects uneven rows.
>
> 
>
```python
from collections.abc import Iterable, Iterator

def read_rows(lines: Iterable[str]) -> Iterator[list[int]]:
    for line in lines:
        yield [int(part) for part in line.split(",")]

def shape(rows: Iterable[list[int]]) -> tuple[int, int]:
    n_rows = sum(1 for _ in rows)
    n_cols = len(next(iter(rows)))
    return n_rows, n_cols

print(shape(read_rows(["1,2,3\n", "4,5,6\n"])))
```
>
> (`_` is the usual name for a value you ignore.)

> [!check]- Answer & Why  
> The `n_cols` line raises `StopIteration`. The line above it counted the rows by consuming all of them, so no first row remains. Passing a list would hide the bug, because a list gives a fresh iterator each time.
>
> 
>
```python
def shape(rows: Iterable[list[int]]) -> tuple[int, int]:
    n_rows = 0
    n_cols = 0
    for row in rows:
        if n_rows == 0:
            n_cols = len(row)
        elif len(row) != n_cols:
            raise ValueError(
                f"row {n_rows}: expected {n_cols} columns, got {len(row)}"
            )
        n_rows += 1
    return n_rows, n_cols
```
>
> Everything needed is collected during the single pass. Empty input gives `(0, 0)`. The row number in the error is zero-based.

---

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> Say what happens (a) when a generator function is called, (b) on the first `next`, (c) on the following `next`, and (d) when the body ends.

> [!check]- Answer & Why  
> (a) A generator object is created and no body line runs. (b) The body runs from the top to the first `yield`, hands out the value, and pauses. (c) The same frame continues just after that `yield`, with its local names intact. (d) `StopIteration` is raised, and every later `next` raises it again. The key cause is that the frame is stored in the generator object.

> [!question] 2. Discrimination  
> Predict the single output line.
>
> 
>
```python
def count_up() -> Iterator[int]:
    n = 0
    while True:
        n += 1
        yield n

a = count_up()
b = count_up()
print(next(a), next(a), next(b), next(count_up()), next(count_up()), next(a))
```

> [!check]- Answer & Why  
> `1 2 1 1 1 3`
>
> `a` and `b` have separate frames. Each `count_up()` call creates a new generator, so `next(count_up())` always gives `1`. The loop has no end, but it is safe here because each `next` runs only as far as one `yield`.

> [!question] 3. Novel transfer: write it from a blank file  
> Create `grid_rows.py` and `test_grid_rows.py`. Write `rows_from_flat(values, n_cols)`, which turns a stream of numbers into rows of width `n_cols`. For example, `1, 2, 3, 4` with width 2 gives `[1, 2]` and then `[3, 4]`.
>
> - Add full type annotations.
> - Read the input once and hold at most one row at a time.
> - Raise `ValueError` **at call time** if `n_cols < 1`.
> - Raise `ValueError` when the stream ends with an incomplete row.
> - Give the module a `main()` demonstration behind the main guard.
> - Test empty input, one row, many rows, invalid width, an incomplete row, and one-pass input.
>
> Then run `python grid_rows.py`, `python -m pytest`, `mypy .`, and `ruff check .`.

> [!check]- Answer & Why  
> `grid_rows.py`:
>
> 
>
```python
from collections.abc import Iterable, Iterator


def rows_from_flat(values: Iterable[float], n_cols: int) -> Iterator[list[float]]:
    if n_cols < 1:
        raise ValueError("n_cols must be at least 1")
    return _rows(values, n_cols)


def _rows(values: Iterable[float], n_cols: int) -> Iterator[list[float]]:
    row: list[float] = []
    for value in values:
        row.append(value)
        if len(row) == n_cols:
            yield row
            row = []
    if row:
        raise ValueError(f"incomplete row: got {len(row)} of {n_cols}")


def main() -> None:
    for row in rows_from_flat(range(6), 3):
        print(row)


if __name__ == "__main__":
    main()
```
>
> `test_grid_rows.py`:
>
> 
>
```python
import pytest

from grid_rows import rows_from_flat


@pytest.mark.parametrize(
    ("values", "expected"),
    [([], []), ([1, 2], [[1, 2]]), ([1, 2, 3, 4], [[1, 2], [3, 4]])],
)
def test_rows(values: list[float], expected: list[list[float]]) -> None:
    assert list(rows_from_flat(values, 2)) == expected


def test_invalid_width_fails_at_call() -> None:
    with pytest.raises(ValueError):
        rows_from_flat([1.0], 0)


def test_incomplete_row_fails_when_reached() -> None:
    rows = rows_from_flat([1, 2, 3], 2)
    assert next(rows) == [1, 2]
    with pytest.raises(ValueError):
        next(rows)


def test_accepts_one_pass_input() -> None:
    source = (x for x in [1, 2, 3, 4])
    assert list(rows_from_flat(source, 2)) == [[1, 2], [3, 4]]
```
>
> **Why it is built this way:**
>
> - The public function has no `yield`, so its width check runs immediately.
> - `row = []` binds a new list. Using `row.clear()` would empty the very list you had just yielded, because the caller holds an alias to it.
> - The incomplete row is detected only after the source ends, so earlier rows have already been delivered. If nothing may be processed unless the whole shape is valid, finish `list(...)` first and accept the memory cost.

> [!question] 4. Spiral link  
> (a) Rewrite `data_lines` as two generator expressions inside a normal function. (b) A classmate writes the code below using `read_lines`. What goes wrong?
>
> 
>
```python
lines = read_lines(path)
count = sum(1 for _ in lines)
longest = max(len(line) for line in lines)
```

> [!check]- Answer & Why  
> (a)
>
> 
>
```python
def data_lines(lines: Iterable[str]) -> Iterator[str]:
    stripped = (line.strip() for line in lines)
    return (t for t in stripped if t and not t.startswith("#"))
```
>
> Both versions process one line at a time. Expressions suit short filter and transform steps. A `yield` function is clearer when a step keeps state or has several branches.
>
> (b) `sum` consumes every line, so `max` receives nothing and raises `ValueError`. Either update both `count` and `longest` in one loop, or call `read_lines(path)` again for a second pass.

---

### Retention Anchors

**Primitives**

- `iter(x)` gets an iterator from an iterable.
- `next(it)` gets one item or raises `StopIteration`.
- `yield value` hands out a value and pauses.
- `def f(...) -> Iterator[T]:` is the usual annotation for a generator function.

**Causal edges**

- The frame is kept, so local names and position survive between calls.
- The final consumer asks, so each stage works only on demand.
- One item moves at a time, so memory does not grow with the item count.
- The position only moves forward, so a generator is single-pass.

**Refuted misconceptions**

- Calling a generator function does **not** run its body.
- `yield` does **not** end the function.

**Blank-file drill for tomorrow:** write a source stage, a filter stage, and a consuming function from memory. Before running it, predict which line runs first.
