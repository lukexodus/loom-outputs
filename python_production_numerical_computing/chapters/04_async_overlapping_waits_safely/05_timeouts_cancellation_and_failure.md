## Timeouts, Cancellation, and Failure

### Advance Organizer

**Goal.** You will be able to predict which tasks finish, which are cancelled, and which raise when something goes wrong. You will also write cleanup code that runs in all three cases.

**Refreshers**

- From *The Blocked Event Loop*: the event loop can switch tasks only when the running task pauses at an `await`, so a blocking call stalls every task.
- From *Composition, Inheritance, and Domain Errors*: you can define your own error classes, such as `class FetchError(Exception)`.
- You met **exceptions as contracts** (errors a function promises to raise) and **context managers** (`with` blocks that always clean up). Both rules still apply in async code.

**Use this procedure when** your program waits on something that might be slow or might fail, such as a web server or a database.

| Word | Plain meaning here |
| --- | --- |
| Timeout | A time limit on a block of code |
| Cancel | Ask a task to stop |
| Cleanup | Code that releases what you were using, such as closing a connection |
| Sibling tasks | Tasks started by the same `TaskGroup` |

**Setup.** You need Python 3.11 or newer (`python --version`). Save each example as its own `.py` file and run it with `python file.py`. In these examples, `await asyncio.sleep(0.1)` stands in for a network wait of 0.1 seconds.

> [!question] Entry Prediction  
> Which letters print, and in what order?
>
> 
>
```python
import asyncio

async def download() -> None:
    print("A: start")
    await asyncio.sleep(0.1)
    print("B: got header")
    await asyncio.sleep(0.5)
    print("C: got body")

async def main() -> None:
    try:
        async with asyncio.timeout(0.3):
            await download()
            print("D: saved")
    except TimeoutError:
        print("E: gave up")
    print("F: carry on")

asyncio.run(main())
```

> [!check]- Answer & Why  
> **A, B, E, F.**
>
> The time limit expires at 0.3 s, while `download` is paused in the second sleep. That wait is interrupted, so `C` never runs. The interruption travels out through `main`'s timed block, so `D` is skipped too.
>
> **Misconception refuted:** "After a timeout, the rest of the timed block still runs." It does not. The program continues **after the whole block**, in the matching `except`, and then moves on.

---

### Conceptual Why + Worked Example

#### Why cancellation works through `await`

Python does not freeze a task halfway through a line. Cancellation is cooperative:

1. `task.cancel()` records a **request** to stop.
2. The task is paused at an `await`. When the event loop next resumes it, an exception called `asyncio.CancelledError` is **raised at that `await`**.
3. The exception travels outward like any other, running `finally` blocks and `with` exits on the way.

#### Worked Example 1: cancel one task

```python
import asyncio

async def worker(log: list[str]) -> None:
    try:
        log.append("worker: step 1")
        await asyncio.sleep(0.1)         # paused here when cancel arrives
        log.append("worker: step 2")     # skipped
    finally:
        log.append("worker: cleanup")    # runs however we leave the try

async def main() -> None:
    log: list[str] = []
    task = asyncio.create_task(worker(log))
    await asyncio.sleep(0.01)            # pause so that worker can start
    task.cancel()                        # only a request
    log.append(f"main: asked, done={task.done()}")
    try:
        await task                       # wait until it has really stopped
    except asyncio.CancelledError:       # expected: we cancelled it ourselves
        log.append(f"main: cancelled={task.cancelled()}")
    print("\n".join(log))

asyncio.run(main())
```

Output:

```text
worker: step 1
main: asked, done=False
worker: cleanup
main: cancelled=True
```

Look at `done=False`. Right after `cancel()`, the worker has not stopped yet. It stops only once `main` pauses and the loop gives the worker a turn.

> **Misconception refuted:** "Cancellation stops a task instantly at any line." It takes effect where the task is paused. A long calculation with no pause cannot be interrupted.

You can ask a task how it ended:

| Call | Answers | Caution |
| --- | --- | --- |
| `task.done()` | Has it ended in any way? |  |
| `task.cancelled()` | Did it end by cancellation? |  |
| `task.exception()` | What error ended it, or `None`? | Raises if the task was cancelled or is unfinished |
| `task.result()` | What did it return? | Raises if it failed, was cancelled, or is unfinished |

#### Let `CancelledError` pass through

`CancelledError` is a signal to stop, so Python places it outside the ordinary error family:

| Handler | Catches `CancelledError`? |
| --- | --- |
| `except Exception:` | No |
| `except BaseException:` or bare `except:` | **Yes (dangerous)** |
| `except asyncio.CancelledError:` | Yes, so end it with `raise` |

For cleanup, prefer `finally` or a `with` block. If you need to react specifically to cancellation, react and then **re-raise**:

```python
except asyncio.CancelledError:
    log.append("cancelled")
    raise   # keeps the cancellation going
```

#### `asyncio.timeout`: cancellation triggered by a clock

`async with asyncio.timeout(seconds):` cancels the current task if the block is still running at the deadline. Here is your Entry Prediction as a timeline.

```mermaid
sequenceDiagram
    participant C as Event loop clock
    participant B as Timed block in main
    participant D as download
    B->>D: await download()
    Note over D: prints A, waits 0.1 s, prints B
    Note over D: paused in the 0.5 s sleep
    C->>D: at 0.3 s, CancelledError raised at this await
    D->>B: error travels outward, C and D are skipped
    Note over B: block exit turns CancelledError into TimeoutError
    Note over B: except TimeoutError prints E, then F runs
```

So **inside** the block the interruption is a `CancelledError`. **Outside** the block it is a `TimeoutError`. Put `except TimeoutError` outside the `async with`.

#### Worked Example 2: one failure in a group

A `TaskGroup` treats its tasks as one unit of work. If one raises an ordinary error:

1. The group cancels the siblings that are still running.
2. It waits for them to finish their cleanup.
3. It raises an **`ExceptionGroup`**, which is one exception object holding a collection of errors in `.exceptions`.

A plain `except FetchError` looks at the outer object, which is a group, so it does not match. **`except*`** looks inside the group.

```python
import asyncio

class FetchError(Exception):
    """A source answered with something unusable."""

async def fetch(name: str, delay: float, fail: bool, log: list[str]) -> str:
    try:
        await asyncio.sleep(delay)
        if fail:
            raise FetchError(f"{name} sent bad data")
        log.append(f"{name}: finished")
        return name.upper()
    except asyncio.CancelledError:
        log.append(f"{name}: cancelled")
        raise                              # never swallow it
    finally:
        log.append(f"{name}: cleanup")     # all three outcomes pass here

async def main() -> None:
    log: list[str] = []
    try:
        async with asyncio.TaskGroup() as tg:
            news = tg.create_task(fetch("news", 0.01, False, log))
            stocks = tg.create_task(fetch("stocks", 0.05, True, log))
            weather = tg.create_task(fetch("weather", 0.50, False, log))
    except* FetchError as group:           # group holds the matching errors
        for error in group.exceptions:
            log.append(f"caught: {error}")
    print("\n".join(log))
    assert news.result() == "NEWS"         # finished work is still available
    assert isinstance(stocks.exception(), FetchError)
    assert weather.cancelled()

asyncio.run(main())
```

| Time | `news` | `stocks` | `weather` |
| --- | --- | --- | --- |
| 0.00 s | waiting | waiting | waiting |
| 0.01 s | **finishes**, cleanup | waiting | waiting |
| 0.05 s | done | **raises**, cleanup | cancel requested |
| just after | done | failed | **cancelled**, cleanup |

Only then does the `except*` clause run. The cancelled sibling is **not** listed as an error in the group.

#### How `except*` differs from `except`

With ordinary `except`, at most one clause runs. With `except*`, **several can run**, one for each matching kind. Anything unmatched is raised again.

```python
try:
    raise ExceptionGroup("batch", [ValueError("v"), KeyError("k"), OSError("o")])
except* ValueError as g:
    print("values:", g.exceptions)
except* KeyError as g:
    print("keys:", g.exceptions)
```

Both lines print. The program then ends with a traceback for an `ExceptionGroup` containing the unhandled `OSError`.

Where you place a timeout changes what you receive:

| Timeout placement | If it expires and nothing inside handles it |
| --- | --- |
| Around the whole `TaskGroup` | A plain `TimeoutError` |
| Inside one child task | A `TimeoutError` inside an `ExceptionGroup`, and siblings are cancelled |

`except* TimeoutError` matches both forms.

**Contrast with `gather`:** if one awaitable fails, `gather` passes that error to you but does **not** cancel the others. Use `TaskGroup` when one failure should stop the rest.

---

### Faded Example

Fill the four blanks in this file.

```python
import asyncio

class SourceError(Exception):
    """A source sent back data we cannot use."""

async def read_source(name: str, delay: float, closed: list[str]) -> int:
    try:
        await asyncio.sleep(delay)
        if name.startswith("bad"):
            raise SourceError(name)
        return len(name)
    # ___(1)___ : must run on success, failure, AND cancellation
        closed.append(name)

async def load_all(delays: dict[str, float], budget: float,
                   closed: list[str]) -> str:
    try:
        # ___(2)___ : one time limit for everything below
            async with asyncio.TaskGroup() as tg:
                tasks = [tg.create_task(read_source(n, d, closed))
                         for n, d in delays.items()]
    # ___(3)___ : the time limit expired
        status = "timeout"
    # ___(4)___ : a source failed (name the group "group")
        status = f"failed: {group.exceptions[0]}"
    else:
        status = f"ok: {sum(t.result() for t in tasks)}"
    return status

async def main() -> None:
    closed: list[str] = []
    assert await load_all({"ab": 0.01, "cde": 0.02}, 1.0, closed) == "ok: 5"
    assert closed == ["ab", "cde"]
    closed = []
    assert await load_all({"bad": 0.01, "slow": 0.5}, 1.0, closed) == "failed: bad"
    assert closed == ["bad", "slow"]
    closed = []
    assert await load_all({"ab": 0.01, "slow": 0.5}, 0.1, closed) == "timeout"
    assert closed == ["ab", "slow"]
    print("all checks passed")

asyncio.run(main())
```

> [!question] Fill the blanks  
> Write all four lines. Then explain why `"slow"` appears in `closed` even though it never returned.

> [!check]- Answer & Why
>
> 1. `finally:`
> 2. `async with asyncio.timeout(budget):`
> 3. `except* TimeoutError:`
> 4. `except* SourceError as group:`
>
> **Why `slow` is closed:** cancellation raises `CancelledError` at its `await`, and that exception passes through `finally`.
>
> **Why `except*` for the timeout:** one `try` cannot mix `except` and `except*`. `except*` also matches a plain exception that is not in a group.
>
> **Why the `status` variable:** `return` is not allowed inside an `except*` block.

---

### Boundary Conditions & Failure Modes

#### 1. A blocking call defeats the timeout

```python
import asyncio
import time

async def main() -> None:
    try:
        async with asyncio.timeout(0.05):
            time.sleep(0.2)              # blocks the event loop
            print("block body finished")
    except TimeoutError:
        print("timed out")

asyncio.run(main())
```

This prints only `block body finished`. The loop never got a chance to act on the deadline, and the block ended without pausing. Use an awaitable wait, or move blocking work to `asyncio.to_thread`.

**Thread caveat:** cancelling an `await asyncio.to_thread(...)` stops your task from waiting for the answer. It does **not** stop the function already running in the thread.

#### 2. Swallowing `CancelledError` breaks the timeout

```python
import asyncio

async def stubborn() -> str:
    try:
        await asyncio.sleep(1.0)
    except asyncio.CancelledError:
        print("swallowed the cancel")    # BUG: no raise
    await asyncio.sleep(0.2)
    return "late result"

async def main() -> None:
    try:
        async with asyncio.timeout(0.05):
            print(await stubborn())
    except TimeoutError:
        print("timed out")

asyncio.run(main())
```

Output is `swallowed the cancel`, then `late result`. **No timeout is reported**, and the 0.05 s limit is badly overrun. A task group has the same problem: it asks the sibling to stop and then has to keep waiting for it.

#### 3. Cleanup has limits

- A task cancelled **before its first turn** runs none of its body, including its `try` and `finally`. Acquire a resource inside the task, immediately before the `try` or with a `with` block, so there is nothing to release if it never starts.
- An `await` inside `finally` can itself be interrupted by a **second** cancel. Keep async cleanup short.
- In Worked Example 1, `main` caught `CancelledError` because it had cancelled the child itself. In a larger program, a cancel aimed at `main` could arrive during that same `await` and be caught by mistake. Prefer `TaskGroup` and `timeout` to hand-managed cancellation.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above and start from a blank file.

> [!question] Unassisted problem: `run_batch.py`  
> Write a typed module with this interface:
>
> 
>
```python
Job = tuple[str, float, bool]   # (name, delay in seconds, fails?)

async def run_batch(jobs: list[Job], budget: float,
                    released: list[str]) -> dict[str, str]:
```
>
> Requirements:
>
> - All jobs overlap in one `TaskGroup`, under one time limit of `budget` seconds.
> - Each job waits `delay` seconds, then raises your own `JobError` if `fails` is true.
> - Every job that starts appends its name to `released`, however it ends.
> - Return each name mapped to `"done"`, `"failed"`, or `"cancelled"`.
>
> Write `assert` checks for these cases, using an `if __name__ == "__main__":` guard:
>
| Jobs | Budget | Expected result |
| --- | --- | --- |
| a (0.01), b (0.02) | 1.0 | both done |
| a (0.01), b (0.05, fails), c (0.5) | 1.0 | done, failed, cancelled |
| a (0.01), c (0.5) | 0.1 | done, cancelled |
| none | 1.0 | `{}` |
>
> Then run your type checker and `ruff`.

> [!check]- Answer & Why
>
> 
>
```python
import asyncio

Job = tuple[str, float, bool]


class JobError(Exception):
    """A job ran but could not produce a result."""


async def run_job(name: str, delay: float, fails: bool,
                  released: list[str]) -> None:
    try:
        await asyncio.sleep(delay)
        if fails:
            raise JobError(name)
    finally:
        released.append(name)


def status_of(task: asyncio.Task[None]) -> str:
    if task.cancelled():          # check first: exception() would raise
        return "cancelled"
    if task.exception() is not None:
        return "failed"
    return "done"


async def run_batch(jobs: list[Job], budget: float,
                    released: list[str]) -> dict[str, str]:
    tasks: dict[str, asyncio.Task[None]] = {}
    try:
        async with asyncio.timeout(budget):
            async with asyncio.TaskGroup() as tg:
                for name, delay, fails in jobs:
                    tasks[name] = tg.create_task(
                        run_job(name, delay, fails, released))
    except* (JobError, TimeoutError):
        pass                      # outcomes are read from the tasks
    return {name: status_of(task) for name, task in tasks.items()}


async def main() -> None:
    released: list[str] = []
    out = await run_batch([("a", 0.01, False), ("b", 0.02, False)],
                          1.0, released)
    assert out == {"a": "done", "b": "done"}
    assert released == ["a", "b"]

    released = []
    jobs = [("a", 0.01, False), ("b", 0.05, True), ("c", 0.5, False)]
    out = await run_batch(jobs, 1.0, released)
    assert out == {"a": "done", "b": "failed", "c": "cancelled"}
    assert released == ["a", "b", "c"]

    released = []
    out = await run_batch([("a", 0.01, False), ("c", 0.5, False)],
                          0.1, released)
    assert out == {"a": "done", "c": "cancelled"}
    assert released == ["a", "c"]

    assert await run_batch([], 1.0, []) == {}


if __name__ == "__main__":
    asyncio.run(main())
```
>
> **Why it works:** `finally` covers all three endings. The task dictionary is created **outside** the `try`, so it survives the failure. Catching the two expected errors is safe because neither is `CancelledError`. Any other error, such as a bug, is still raised.

> [!question] Transfer: one time limit per item  
> Look up several cities at once. **Each** lookup gets its own 0.1 s limit. A slow city must give `None` without cancelling the others. Write `lookup_all(delays: dict[str, float]) -> list[str | None]`, where a success is `"Cebu: ok"`.
>
> Where must `timeout` and `except TimeoutError` go?

> [!check]- Answer & Why
>
> 
>
```python
import asyncio

async def lookup(city: str, delay: float) -> str | None:
    try:
        async with asyncio.timeout(0.1):
            await asyncio.sleep(delay)
            return f"{city}: ok"
    except TimeoutError:
        return None

async def lookup_all(delays: dict[str, float]) -> list[str | None]:
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(lookup(c, d)) for c, d in delays.items()]
    return [t.result() for t in tasks]

result = asyncio.run(
    lookup_all({"Cebu": 0.01, "Davao": 0.5, "Baguio": 0.02}))
assert result == ["Cebu: ok", None, "Baguio: ok"]
```
>
> Both go **inside the child**. The child handles its own timeout and returns normally, so the group sees no failure. A timeout around the group would be one shared limit that cancels every unfinished lookup.

**Pass gate:** both programs run from your own blank files with all assertions passing, and you can state before running which tasks will be cancelled. If not, redraw the time table from Worked Example 2 for your own jobs and try again.

---

### Retention Anchors

| When you need | Reach for |
| --- | --- |
| A time limit | `async with asyncio.timeout(s)`, with `except TimeoutError` outside it |
| One failure to stop all siblings | `TaskGroup` |
| To handle errors from a group | `except*` |
| Cleanup on every ending | `finally` or `with` |
| One slow item not to affect others | Timeout and handler inside each child |

**Invariants**

- `cancel()` is a request, delivered where the task pauses.
- A cancelled block does not resume where it left off.
- If you catch `CancelledError` in the task being cancelled, re-raise it.

**Error traps**

- Using bare `except:` or `except BaseException:` in async code.
- Using `except FetchError` around a `TaskGroup` and missing the group.
- Expecting a timeout to interrupt `time.sleep` or a long calculation.
- Calling `.result()` on a task without knowing how it ended.
