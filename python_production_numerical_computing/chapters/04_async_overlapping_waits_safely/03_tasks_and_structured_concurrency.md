## Tasks and Structured Concurrency

### Advance Organizer

**Goal.** From a blank file, you will write code that starts several waits together, predict its running time and result order, and check both by measuring.

This pattern is called **fan-out**: one piece of code sends out several independent jobs, then collects the answers.

**What you need from earlier units:**

- **Coroutines and the event loop:** calling an `async def` function only creates a coroutine object, `await` can suspend the current coroutine, and `asyncio.run` starts the event loop that resumes it.
- **Context managers:** `with` runs setup on entry and guarantees cleanup on exit, even when an error occurs.
- **The stand-in for waiting:** `await asyncio.sleep(0.3)` suspends for about 0.3 s, like waiting for a server's reply.

**When this procedure applies:** you have two or more jobs that spend their time *waiting*, and no job needs another job's answer before it can start.

You need **Python 3.11 or newer**. Check with `python --version`.

---

> [!question] Entry Prediction  
> Before running this, write down (a) every printed line in order, and (b) the total waiting time.
>
> `create_task` is new here. Guess what it does from its name.
>
> 
>
```python
# predict.py
import asyncio


async def fetch(name: str, delay: float) -> str:
    print(f"start {name}")
    await asyncio.sleep(delay)
    print(f"done {name}")
    return name.upper()


async def main() -> None:
    slow = asyncio.create_task(fetch("slow", 0.2))
    fast = asyncio.create_task(fetch("fast", 0.1))
    print("both created")
    first = await slow
    second = await fast
    print([first, second])


asyncio.run(main())
```

> [!check]- Answer & Why
>
> 
>
```text
both created
start slow
start fast
done fast
done slow
['SLOW', 'FAST']
```
>
> The waiting time is about **0.2 s**, not 0.3 s.
>
> - `"both created"` prints **first**. `create_task` only puts the job in line. `main` keeps running until it suspends at `await slow`.
> - `fast` finishes first because its wait is shorter.
> - `await fast` returns at once, because that task has already finished and stored its result.
> - The two waits overlapped, so you pay for the longer one only.

---

### Conceptual Why + Worked Example

#### Why one `await` after another is slow

```python
a = await fetch("a", 0.3)
b = await fetch("b", 0.1)
c = await fetch("c", 0.2)
```

The second coroutine does not start until the first has finished. The waits sit end to end:

$$
0.3 + 0.1 + 0.2 = 0.6 \text{ s}
$$

To overlap them, the event loop must know about all three **before** `main` waits for any one of them.

#### Idea 1: `create_task` books the work

A **task** is an object that holds a coroutine and lets the event loop run it independently of the line that created it.

`asyncio.create_task(coroutine)` does two things: it schedules the coroutine (puts it in line to run) and hands you the task. It does **not** run it yet. The task gets its turn when the current coroutine suspends.

Here is the Entry Prediction as a diagram:

```mermaid
sequenceDiagram
    participant M as main
    participant L as event loop
    participant S as task slow
    participant F as task fast
    M->>L: create_task puts slow in line
    M->>L: create_task puts fast in line
    Note over M: prints "both created"
    M->>L: await slow, so main suspends
    L->>S: run until its sleep
    L->>F: run until its sleep
    F-->>L: at 0.1 s it finishes and stores FAST
    S-->>L: at 0.2 s it finishes and stores SLOW
    L->>M: resume main with SLOW
    Note over M: await fast returns at once
```

> **Misconception: "`create_task` runs the task before the next line."**  
> It does not. The next line of `main` runs first. If `main` never suspends, the task gets no turn while `main` is running.

#### Idea 2: `gather` returns results in input order

`asyncio.gather(x, y, z)` takes several coroutines, makes each one a task, and waits for all of them. When all succeed, it gives you a list in the **order you passed them in**.

Trace of `gather(fetch("a", 0.3), fetch("b", 0.1), fetch("c", 0.2))`:

| Time (s) | `a` | `b` | `c` | Result slots `[0, 1, 2]` |
| --- | --- | --- | --- | --- |
| 0.0 | starts waiting | starts waiting | starts waiting | `[–, –, –]` |
| 0.1 | waiting | finishes | waiting | `[–, B, –]` |
| 0.2 | waiting | done | finishes | `[–, B, C]` |
| 0.3 | finishes | done | done | `[A, B, C]`, and `main` resumes |

> **Misconception: "`gather` returns results in completion order."**  
> Completion order here is `b, c, a`. The list is still `['A', 'B', 'C']`. Each job's position in the call fixes its slot.

#### Idea 3: `TaskGroup` ties tasks to a block

A `TaskGroup` is a context manager that owns tasks. You write it with `async with`, the form of `with` whose exit step is allowed to `await`.

That matters because the exit step **waits for every task in the group**. Once you are past the block, no task from it is still running. This guarantee is called **structured concurrency**: tasks cannot outlive the block that started them.

#### The complete worked module

Type this into `fanout.py`, then run `python fanout.py`.

```python
import asyncio
import time

async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)  # stands in for waiting on a reply
    return name.upper()

async def sequential(jobs: list[tuple[str, float]]) -> list[str]:
    results: list[str] = []
    for name, delay in jobs:
        results.append(await fetch(name, delay))  # start one, finish it, repeat
    return results

async def with_tasks(jobs: list[tuple[str, float]]) -> list[str]:
    # First loop: schedule everything, so the waits can overlap.
    tasks = [asyncio.create_task(fetch(name, delay)) for name, delay in jobs]
    # Second loop: collect in creation order.
    results: list[str] = []
    for task in tasks:
        results.append(await task)
    return results

async def with_gather(jobs: list[tuple[str, float]]) -> list[str]:
    # The * passes each coroutine to gather as a separate argument.
    return await asyncio.gather(*(fetch(name, delay) for name, delay in jobs))

async def with_group(jobs: list[tuple[str, float]]) -> list[str]:
    async with asyncio.TaskGroup() as tg:
        # Use tg.create_task so that the group owns each task.
        tasks = [tg.create_task(fetch(name, delay)) for name, delay in jobs]
    # Leaving the block means all tasks finished, so .result() is ready.
    return [task.result() for task in tasks]

async def main() -> None:
    jobs = [("a", 0.3), ("b", 0.1), ("c", 0.2)]
    for strategy in (sequential, with_tasks, with_gather, with_group):
        start = time.perf_counter()
        results = await strategy(jobs)
        elapsed = time.perf_counter() - start
        print(f"{strategy.__name__:<11} {results} {elapsed:.2f} s")

if __name__ == "__main__":
    asyncio.run(main())
```

Expected output (times can differ by a few hundredths):

```text
sequential  ['A', 'B', 'C'] 0.60 s
with_tasks  ['A', 'B', 'C'] 0.30 s
with_gather ['A', 'B', 'C'] 0.30 s
with_group  ['A', 'B', 'C'] 0.30 s
```

**The prediction rule:** for independent waits that are all started together, the time is about the **largest** delay. Here that is `max(0.3, 0.1, 0.2)`, or 0.3 s. One at a time, you **add** the delays.

---

### Faded Example

> [!question] Fill the four blanks  
> Each shop takes some time to quote a price. Complete the code, then predict the returned shop and the elapsed time. The name `_` marks a value you are ignoring.
>
> 
>
```python
import asyncio


async def quote(price: int, delay: float) -> int:
    await asyncio.sleep(delay)
    return price


async def cheapest_shop(quotes: list[tuple[str, int, float]]) -> str:
    ___1___ ___2___ asyncio.TaskGroup() as tg:
        tasks = [___3___(quote(price, delay)) for _, price, delay in quotes]
    prices = [___4___ for task in tasks]
    shops = [shop for shop, _, _ in quotes]
    best_shop, _ = min(zip(shops, prices), key=lambda pair: pair[1])
    return best_shop


async def main() -> None:
    quotes = [("Ada", 40, 0.25), ("Bo", 35, 0.10), ("Cy", 38, 0.20)]
    print(await cheapest_shop(quotes))


asyncio.run(main())
```
>
> **Second step:** replace the `async with` block and the `prices` line with a single `gather` statement.

> [!check]- Answer & Why
>
> 1. `async`, because the block's exit has to await the tasks.
> 2. `with`, because the group is a context manager.
> 3. `tg.create_task`, so the group owns the task. Plain `asyncio.create_task` would leave it outside the group's guarantee.
> 4. `task.result()`, which reads the stored value of a finished task.
>
> It prints `Bo` after about **0.25 s**, the largest delay. `zip` pairs shops with prices correctly because `tasks` was built in the same order as `quotes`.
>
> Single `gather` statement:
>
> 
>
```python
prices = await asyncio.gather(*(quote(price, delay) for _, price, delay in quotes))
```
>
> One limit of both versions: an empty `quotes` list makes `min` raise `ValueError`, since there is no smallest item.

---

### Boundary Conditions & Failure Modes

#### When one job fails

This is where `gather` and `TaskGroup` really differ. To **cancel** a task means to tell an unfinished task to stop: it gives up its wait and skips the rest of its normal work. Its `finally` cleanup still runs.

> [!question] Predict both outputs
>
> 
>
```python
# failures.py
import asyncio


async def work(name: str, delay: float, fail: bool = False) -> None:
    try:
        await asyncio.sleep(delay)
        if fail:
            raise ValueError(f"{name} failed")
        print(f"{name} finished its work")
    finally:
        print(f"{name} cleanup")


async def demo_gather() -> None:
    try:
        await asyncio.gather(work("bad", 0.1, fail=True), work("slow", 0.3))
    except ValueError as exc:
        print(f"caught: {exc}")
    await asyncio.sleep(0.4)  # stay alive long enough to watch "slow"


async def demo_group() -> None:
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(work("bad", 0.1, fail=True))
            tg.create_task(work("slow", 0.3))
    except Exception:
        print("caught: group failed")
    await asyncio.sleep(0.4)


print("--- gather")
asyncio.run(demo_gather())
print("--- group")
asyncio.run(demo_group())
```

> [!check]- Answer & Why
>
> 
>
```text
--- gather
bad cleanup
caught: bad failed
slow finished its work
slow cleanup
--- group
bad cleanup
slow cleanup
caught: group failed
```
>
> - **`gather`** passes the first error to the waiting line at once. It leaves `slow` running, so `slow` finishes later.
> - **`TaskGroup`** cancels `slow`, waits for it to stop, and only then raises. `slow` never reaches its "finished" line.
> - The group does **not** raise a bare `ValueError`. It raises a wrapper error containing it, so `except ValueError` would not match. A later unit shows how to unpack the wrapper. For now, use `except Exception`.

```mermaid
flowchart TD
    E["One task raises an error"] --> Q{"Who is running the tasks?"}
    Q -->|gather with defaults| G["Error reaches the awaiting line at once"]
    G --> G2["Sibling tasks keep running"]
    Q -->|TaskGroup| T["Unfinished siblings are cancelled"]
    T --> T2["Block waits for them to stop"]
    T2 --> T3["Wrapper error leaves the block"]
```

**Sibling** tasks are the other tasks in the same batch.

#### Other places the procedure breaks

| Situation | What happens | What to do |
| --- | --- | --- |
| `await asyncio.create_task(...)` inside a loop | Each job finishes before the next is created, so times add | Create all tasks first, then await |
| Building a list of coroutines, then awaiting them one by one | A plain coroutine starts only when awaited, so times add | Use `gather` or tasks |
| Job B needs job A's answer | They cannot overlap | Await A, then start B |
| CPU-bound work, such as a long calculation | Tasks give concurrency, not parallelism, so no speed-up | Do not expect the largest-delay rule |
| `create_task` result thrown away | The task can disappear before finishing, because the loop does not hold it firmly | Keep the task in a variable or list, or use a group |
| `main` returns while tasks are unfinished | `asyncio.run` cancels the leftovers | Await them before returning |
| `create_task` called outside a running loop | `RuntimeError` | Call it inside `async def` |

Two further limits:

- Cancelling does not undo work already done. A message that was sent stays sent.
- The "not before the next line" rule describes the default setup. Python 3.12 added an optional *eager* setting that starts a new task immediately.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Use a blank editor.

> [!question] 1. Write a module and its tests  
> Create `sensors.py` and `test_sensors.py` in the same folder.
>
> - `read_sensor(name, delay)` waits `delay` seconds and returns `"<name>:ok"`.
> - `read_all(sensors)` takes a list of `(name, delay)` tuples, overlaps the waits with a `TaskGroup`, and returns results in input order.
> - `main` times a call with delays `0.4, 0.1, 0.3, 0.2`. **Write your predicted time before running.**
> - Tests cover input order, overlapping waits, and an empty list. Use ordinary `def` test functions that call `asyncio.run`.
> - Add type annotations, then run `python sensors.py`, `python -m pytest`, your type checker, and `ruff check .`.

> [!check]- Answer & Why  
> Predicted time: about **0.4 s** (one at a time would be about 1.0 s).
>
> 
>
```python
# sensors.py
import asyncio
import time


async def read_sensor(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"{name}:ok"


async def read_all(sensors: list[tuple[str, float]]) -> list[str]:
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(read_sensor(n, d)) for n, d in sensors]
    return [task.result() for task in tasks]


async def main() -> None:
    sensors = [("temp", 0.4), ("door", 0.1), ("smoke", 0.3), ("light", 0.2)]
    start = time.perf_counter()
    print(await read_all(sensors))
    print(f"{time.perf_counter() - start:.2f} s")


if __name__ == "__main__":
    asyncio.run(main())
```
>
> 
>
```python
# test_sensors.py
import asyncio
import time

from sensors import read_all


def test_results_follow_input_order() -> None:
    result = asyncio.run(read_all([("slow", 0.2), ("fast", 0.1)]))
    assert result == ["slow:ok", "fast:ok"]


def test_waits_overlap() -> None:
    start = time.perf_counter()
    asyncio.run(read_all([("a", 0.2), ("b", 0.2), ("c", 0.2)]))
    assert time.perf_counter() - start < 0.4  # one at a time is about 0.6


def test_empty_input() -> None:
    assert asyncio.run(read_all([])) == []
```
>
> The order test puts the slow job first, so completion order differs from input order. The timing limit leaves room for a busy computer while still rejecting the 0.6 s version.

> [!question] 2. Debug the shape  
> This should return a grid of shape `(2, 3)`: 2 rows, 3 columns. It raises no error, but the answer is wrong.
>
> 
>
```python
import asyncio


async def load_cell(row: int, col: int) -> str:
    await asyncio.sleep(0.05 * (3 - col))  # later columns reply first
    return f"r{row}c{col}"


async def load_grid(n_rows: int, n_cols: int) -> list[list[str]]:
    flat = await asyncio.gather(
        *(load_cell(r, c) for r in range(n_rows) for c in range(n_cols))
    )
    return [[flat[r * n_rows + c] for c in range(n_cols)] for r in range(n_rows)]


print(asyncio.run(load_grid(2, 3)))
```
>
> (a) Write out `flat`. (b) Predict the printed grid and the time. (c) Fix the bug. (d) Why would a test with a `(2, 2)` grid miss it?

> [!check]- Answer & Why  
> (a) `flat` follows input order, regardless of which columns reply first:  
> `['r0c0', 'r0c1', 'r0c2', 'r1c0', 'r1c1', 'r1c2']`
>
> (b) After about **0.15 s** (the largest delay), it prints:  
> `[['r0c0', 'r0c1', 'r0c2'], ['r0c2', 'r1c0', 'r1c1']]`
>
> (c) Row-major position uses the number of **columns**, because each earlier row holds `n_cols` items:
>
> 
>
```python
flat[r * n_cols + c]
```
>
> (d) In a `(2, 2)` grid, `n_rows` equals `n_cols`, so both formulas give the same positions. Test shape logic with unequal sides.
>
> The outer shape looked right, so check **contents** as well as lengths. The bug is in the indexing, not in `gather`.

> [!question] 3. New case: a failing upload batch  
> A program has `step(name, delay, fail)`. It waits, raises `ValueError` if `fail` is true, and otherwise prints `<name> saved`. A `TaskGroup` runs:
>
| name | delay | fail |
| --- | --- | --- |
| photo | 0.1 | no |
| video | 0.2 | yes |
| audio | 0.3 | no |
>
> An `except Exception` around the block prints `batch failed`.
>
> (a) What prints, and at about what time does the failure message appear?  
> (b) With `gather` instead, what could happen to `audio`?

> [!check]- Answer & Why  
> (a) `photo saved`, then `batch failed` at about **0.2 s**. `photo` had already finished, so its save is not undone. `audio` was still waiting, so it is cancelled.
>
> (b) `audio` is left running. If `main` stays alive past 0.3 s, `audio saved` appears **after** the failure message. If `main` returns at once, `asyncio.run` cancels it.
>
> Choose `TaskGroup` when a failure should stop the rest of the batch.

**Exit gate:** you pass when problem 1 runs and passes all checks without copying, and your predictions for problems 2 and 3 match. If not, retype it from a blank file after a break.

---

### Retention Anchors

**Decision triggers**

| If you see... | Reach for... |
| --- | --- |
| Independent waits, results wanted as a list | `gather` |
| Independent waits, and one failure should stop the others | `TaskGroup` |
| Start a job now, do other awaiting, collect later | `create_task` |
| One job needs another's answer | Plain `await`, in order |

**Invariants**

- `create_task` schedules now and runs later.
- `gather` results follow **input** order.
- After a `TaskGroup` block, none of its tasks is still running.
- Overlapped time is about the largest delay. One-at-a-time time is the sum.

**Error traps**

- Forgetting `async` in `async with`.
- Using `asyncio.create_task` inside a group where you meant `tg.create_task`.
- Calling `.result()` before the task has finished.
- Creating and awaiting in the same loop step.
- Expecting `except ValueError` to catch a group's failure.

**Recall line:** *Book all, then collect. `gather` keeps order. A group leaves no one behind.*
