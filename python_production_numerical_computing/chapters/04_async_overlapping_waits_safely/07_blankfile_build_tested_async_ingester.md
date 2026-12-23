## Blank-File Build: Tested Async Ingester

### Advance Organizer

**Goal.** Starting from empty files, build an **ingester**: a program that fetches many records from a source and collects them. It must be typed and tested, give each fetch a time limit, cap how many run at once, and report which records failed.

**Prerequisites**

- **Bounded concurrency (ch04.it06):** an `asyncio.Semaphore(n)` lets at most `n` tasks into a block at once, and the rest wait.
- **Protocols (ch03.it06):** any object with the right method shapes satisfies a `typing.Protocol`, with no inheritance needed.
- **Fixtures and parametrize (ch02.it08):** `parametrize` runs one test body on several inputs.

**Connections.** The source sits behind a protocol, as in the pluggable record pipeline (ch03.it09). The layout and quality gate come from the typed, tested package (ch02.it09).

**Use this procedure when** a program waits on several independent things (web requests, database reads, device replies) and one failure should not discard the rest.

**New in this unit**

1. **Testing coroutines with `pytest-asyncio`**, a **plugin** (an add-on package that extends pytest).
2. **A deterministic fake async source**: a stand-in for the real source that behaves the same way on every run, because the test scripts it.

> [!question] Entry Prediction  
> Only plain pytest is installed. What does pytest report for each file?
>
> 
>
```python
# test_a.py
async def test_math():
    assert 1 == 2
```
>
> 
>
```python
# test_b.py
async def work() -> int:
    return 0

def test_work():
    assert work()
```

> [!check]- Answer & Why  
> **`test_a` fails, but not because `1 == 2`.** pytest says `async def functions are not natively supported`. Calling an `async def` function only creates a coroutine object. Something must run it on an event loop, and plain pytest does not, so the assertion never executes. Before pytest 8.4.0, such a test was skipped with a warning instead of failing, which was easy to overlook.  
> [github](https://github.com/pactflow/example-consumer-python/pull/23)  
> **`test_b` passes, which is worse.** `work()` is never awaited. `assert` receives the coroutine object, and that object counts as true whatever the function would have returned. The only clue is `RuntimeWarning: coroutine 'work' was never awaited`.

---

### Conceptual Why + Worked Example

#### Step 1: Write the spec before the code

`ingest(source, keys, limit=..., timeout=...)` returns a report.

| Rule | Reason |
| --- | --- |
| At most `limit` fetches are **in flight** (started, not finished) | Protects the source |
| Each fetch gets `timeout` seconds, counted from when it starts | Waiting in line is not the source's slowness |
| A timeout or `SourceError` becomes a `Failure` | These are expected, and the other records are still useful |
| Any other exception propagates | It is probably a bug, so hiding it would be harmful |
| The report follows the order of `keys` | Output should not depend on who finished first |
| `limit < 1`, `timeout <= 0`, or duplicate keys raise `ValueError` | Reject bad input at the boundary (duplicates would collapse in a dict) |

#### Step 2: Create the project

```text
ingester/
├── pyproject.toml
├── src/ingest/
│   ├── __init__.py      (empty)
│   ├── py.typed         (empty; tells type checkers the package has type hints)
│   └── core.py
└── tests/
    └── test_ingest.py
```

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "ingest"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = []

[tool.pytest.ini_options]
asyncio_default_fixture_loop_scope = "function"
```

`TaskGroup` and `asyncio.timeout` need Python 3.11 or newer. The last setting states how long an event loop lasts for async fixtures. This unit has none, but setting it avoids a deprecation warning.

From inside `ingester/`:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -e . pytest pytest-asyncio mypy ruff
```

#### Step 3: Declare the shapes (top of `core.py`)

```python
import asyncio
from dataclasses import dataclass
from typing import Protocol

class SourceError(Exception):
    """A source could not deliver one record."""

class Source(Protocol):
    async def fetch(self, key: str) -> str: ...

@dataclass(frozen=True)
class Failure:
    key: str
    reason: str

@dataclass(frozen=True)
class Report:
    successes: dict[str, str]
    failures: list[Failure]
```

**Why first:** these types fix what the tests can assert. `Source` is the **seam**, the point where a real network client or a fake can be plugged in.

#### Step 4: Build the deterministic fake (top of `test_ingest.py`)

A real network decides for itself how long each reply takes. A fake lets the test decide.

```python
import asyncio

import pytest

from ingest.core import Failure, Report, SourceError, ingest

class FakeSource:
    """A scripted Source: no network, and the test decides who finishes first."""

    def __init__(
        self,
        data: dict[str, str],
        *,
        turns: dict[str, int] | None = None,
        delays: dict[str, float] | None = None,
        broken: set[str] | None = None,
    ) -> None:
        self.data = data
        self.turns = turns or {}
        self.delays = delays or {}
        self.broken = broken or set()
        self.in_flight = 0
        self.peak = 0
        self.finished: list[str] = []

    async def fetch(self, key: str) -> str:
        self.in_flight += 1
        self.peak = max(self.peak, self.in_flight)
        try:
            for _ in range(self.turns.get(key, 1)):
                await asyncio.sleep(0)
            await asyncio.sleep(self.delays.get(key, 0))
            if key in self.broken:
                raise SourceError(f"cannot read {key}")
            value = self.data[key]
            self.finished.append(key)
            return value
        finally:
            self.in_flight -= 1

DATA = {"a": "A", "b": "B", "c": "C", "d": "D", "e": "E"}
```

| Part | What it controls or records |
| --- | --- |
| `await asyncio.sleep(0)` | Pauses once without waiting, so other ready tasks get a turn |
| `turns` | How many such pauses a key takes, which scripts the finishing order |
| `delays` | Real seconds; `3600` means "effectively never answers" |
| `broken` | Keys that raise the expected error |
| `peak` | The most fetches in flight at once (`max` returns the larger value) |
| `finally` | Lowers the count on success, error, **and** cancellation |

The `_` in the loop is a conventional name for a value you do not use.

#### Step 5: Write tests with `pytest-asyncio`

`@pytest.mark.asyncio` is a **marker**, a label pytest reads. It tells the plugin to run that coroutine on an event loop. Add these below the fake.

```python
@pytest.mark.asyncio
@pytest.mark.parametrize(
    ("keys", "expected"),
    [([], {}), (["a"], {"a": "A"}), (["a", "b"], {"a": "A", "b": "B"})],
)
async def test_returns_every_record(
    keys: list[str], expected: dict[str, str]
) -> None:
    report = await ingest(FakeSource(DATA), keys, limit=2, timeout=5)
    assert report == Report(expected, [])

@pytest.mark.asyncio
@pytest.mark.parametrize(("limit", "peak"), [(1, 1), (2, 2), (10, 5)])
async def test_peak_in_flight_matches_limit(limit: int, peak: int) -> None:
    source = FakeSource(DATA)
    await ingest(source, list(DATA), limit=limit, timeout=5)
    assert source.peak == peak

@pytest.mark.asyncio
async def test_report_keeps_input_order() -> None:
    source = FakeSource(DATA, turns={"a": 3, "b": 2, "c": 1})
    report = await ingest(source, ["a", "b", "c"], limit=3, timeout=5)
    assert source.finished == ["c", "b", "a"]
    assert list(report.successes) == ["a", "b", "c"]

@pytest.mark.asyncio
async def test_partial_failure_is_reported() -> None:
    source = FakeSource(DATA, broken={"b"}, delays={"c": 3600})
    report = await ingest(source, ["a", "b", "c", "d"], limit=2, timeout=0.05)
    assert report.successes == {"a": "A", "d": "D"}
    assert report.failures == [
        Failure("b", "cannot read b"),
        Failure("c", "timeout"),
    ]
    assert source.in_flight == 0

@pytest.mark.asyncio
async def test_waiting_for_a_slot_is_not_timed() -> None:
    source = FakeSource(DATA, delays={"a": 3600, "b": 0.05})
    report = await ingest(source, ["a", "b"], limit=1, timeout=0.5)
    assert report.successes == {"b": "B"}

@pytest.mark.asyncio
async def test_unexpected_error_is_not_swallowed() -> None:
    with pytest.raises(ExceptionGroup) as caught:
        await ingest(FakeSource(DATA), ["a", "zzz"], limit=2, timeout=5)
    assert isinstance(caught.value.exceptions[0], KeyError)

@pytest.mark.asyncio
@pytest.mark.parametrize(
    ("keys", "limit", "timeout"),
    [(["a"], 0, 1.0), (["a"], 1, 0.0), (["a", "a"], 1, 1.0)],
)
async def test_rejects_bad_input(
    keys: list[str], limit: int, timeout: float
) -> None:
    with pytest.raises(ValueError):
        await ingest(FakeSource(DATA), keys, limit=limit, timeout=timeout)
```

#### Why these assertions

- `peak == limit` checks two things: never more than the limit, **and** real overlap. `peak <= limit` would also accept a one-at-a-time program.
- The order test first proves that completion order was reversed, then that the report ignored it.
- `caught.value` is the raised group, and `.exceptions` holds the errors inside it. `isinstance(x, KeyError)` asks whether `x` is a `KeyError`. The unknown key `"zzz"` stands in for a bug.

**Timing rule.** Most tests never come near their timeout. Where real time matters, the compared durations differ by at least tenfold (`0.05` s of work against `0.5` s allowed), so ordinary machine slowness is unlikely to change the result.

#### Step 6: Implement (rest of `core.py`)

```python
async def _fetch_one(
    source: Source, key: str, slots: asyncio.Semaphore, timeout: float
) -> str | Failure:
    async with slots:                              # 1. wait for a slot
        try:
            async with asyncio.timeout(timeout):   # 2. start the clock
                return await source.fetch(key)
        except TimeoutError:                       # 3. expected failures only
            return Failure(key, "timeout")
        except SourceError as error:
            return Failure(key, str(error))

async def ingest(
    source: Source, keys: list[str], *, limit: int, timeout: float
) -> Report:
    if limit < 1:
        raise ValueError("limit must be at least 1")
    if timeout <= 0:
        raise ValueError("timeout must be positive")
    if len(set(keys)) != len(keys):
        raise ValueError("keys must be unique")

    slots = asyncio.Semaphore(limit)               # 4. one shared limit
    async with asyncio.TaskGroup() as group:       # 5. owns every task
        tasks = [
            group.create_task(_fetch_one(source, key, slots, timeout))
            for key in keys
        ]

    successes: dict[str, str] = {}
    failures: list[Failure] = []
    for key, task in zip(keys, tasks):             # 6. collect in input order
        outcome = task.result()
        if isinstance(outcome, Failure):
            failures.append(outcome)
        else:
            successes[key] = outcome
    return Report(successes, failures)
```

The leading `_` marks `_fetch_one` as a private helper. After the `TaskGroup` block, every task is finished, and `task.result()` hands back what it returned.

| Line | Why it is there |
| --- | --- |
| 1 before 2 | The clock must not run while the task waits in line |
| 3 catches two types | An expected failure returns a value, so the group keeps going |
| 4 outside the tasks | A semaphore per task would limit nothing |
| 5 | An uncaught error cancels the other tasks, so none are left running |
| 6 | `keys` supplies the order, whatever the finishing order was |

```mermaid
flowchart TD
    K["One key"] --> W["Wait for a slot (not timed)"]
    W --> T["Slot taken, timeout clock starts"]
    T --> F["await source.fetch(key)"]
    F -->|returns text| S["Success"]
    F -->|raises SourceError| E["Failure with error message"]
    F -->|clock expires| O["Failure with reason timeout"]
    F -->|any other exception| X["TaskGroup cancels other tasks and raises ExceptionGroup"]
```

#### Step 7: Trace one schedule

Keys `a` (never answers), `b` (broken), `c` (healthy), with `limit=2`, `timeout=0.05`:

| Moment | Event | Free slots | In flight |
| --- | --- | --- | --- |
| 1 | `a` takes a slot, its clock starts | 1 | a |
| 2 | `b` takes a slot, its clock starts | 0 | a, b |
| 3 | `c` waits, with no clock yet | 0 | a, b |
| 4 | `a` enters its long sleep | 0 | a, b |
| 5 | `b` raises `SourceError`, becomes a `Failure`, releases | 1 | a |
| 6 | `c` takes the slot, its clock starts | 0 | a, c |
| 7 | `c` returns `"C"`, releases | 1 | a |
| 8 | `a`'s clock expires and its sleep is cancelled | 2 | none |

At moment 8, `CancelledError` arrives at `a`'s `await`, `finally` runs, and `asyncio.timeout` turns the cancellation into `TimeoutError`. The report lists failures as `a`, then `b`, because that is input order.

#### Step 8: Run the quality gate

```bash
python -m pytest -q
python -m mypy --strict src tests
ruff check src tests
```

Expected: `13 passed`, no type issues, and no lint findings. These results were obtained with Python 3.12.3, pytest 9.2.0, pytest-asyncio 1.5.0, mypy 2.5.0, and Ruff 0.17.8.

#### Step 9: Prove the tests can fail

A passing run shows that the code satisfied these assertions on this schedule. It does not show that the assertions would notice a mistake. Break the code on purpose, run the tests, then restore it.

| Sabotage | Tests that fail |
| --- | --- |
| Replace `async with slots:` with `if True:` | Peak test, limits 1 and 2 |
| Use `asyncio.Semaphore(1)` | Peak test, limits 2 and 10; order test |
| Change `except SourceError` to `except Exception` | Unexpected-error test |
| Build the report in completion order | Order test |
| Put the timeout **outside** `async with slots:` | Waiting-for-a-slot test only |

The last row matters. Without that one test, all 12 others pass with the bug present.

---

### Faded Example

> [!question] Fill the six blanks  
> `measure` pings hosts. It returns `(up, down)`: latencies for hosts that answered, and reasons for those that did not. The rules for limit, timeout, and order are unchanged. Input validation is omitted to keep the focus on the blanks.
>
> 
>
```python
# src/ingest/probe.py
import asyncio
from typing import Protocol


class ProbeError(Exception):
    """A host could not be measured."""


class Probe(Protocol):
    async def ping(self, host: str) -> int: ...


async def _ping_one(
    probe: Probe, host: str, slots: asyncio.Semaphore, timeout: float
) -> int | str:
    async with __1__:
        try:
            async with __2__:
                return await probe.ping(host)
        except __3__:
            return "timeout"
        except ProbeError as error:
            return str(error)


async def measure(
    probe: Probe, hosts: list[str], *, limit: int, timeout: float
) -> tuple[dict[str, int], dict[str, str]]:
    slots = asyncio.Semaphore(limit)
    async with __4__ as group:
        tasks = [
            group.create_task(_ping_one(probe, host, slots, timeout))
            for host in hosts
        ]
    up: dict[str, int] = {}
    down: dict[str, str] = {}
    for host, task in zip(hosts, tasks):
        outcome = __5__
        if isinstance(outcome, int):
            up[host] = outcome
        else:
            down[host] = outcome
    return up, down
```
>
> 
>
```python
# tests/test_probe.py
import asyncio

import pytest

from ingest.probe import ProbeError, measure


class FakeProbe:
    def __init__(self) -> None:
        self.in_flight = 0
        self.peak = 0

    async def ping(self, host: str) -> int:
        self.in_flight += 1
        self.peak = max(self.peak, self.in_flight)
        try:
            await asyncio.sleep(0)
            if host == "slow":
                await asyncio.sleep(3600)
            if host == "bad":
                raise ProbeError("refused")
            return 7
        finally:
            self.in_flight -= 1


@pytest.mark.asyncio
async def test_measure_splits_outcomes_and_respects_limit() -> None:
    probe = FakeProbe()
    up, down = await measure(
        probe, ["x", "bad", "slow", "y"], limit=2, timeout=0.05
    )
    assert up == {"x": 7, "y": 7}
    assert down == {"bad": "refused", "slow": "timeout"}
    assert __6__
```

> [!check]- Answer & Why
>
| Blank | Answer | Why |
| --- | --- | --- |
| 1 | `slots` | All tasks must share one limit |
| 2 | `asyncio.timeout(timeout)` | Inside the slot, so only the ping is timed |
| 3 | `TimeoutError` | `asyncio.timeout` raises this at its block boundary; catching `CancelledError` here would be wrong |
| 4 | `asyncio.TaskGroup()` | Waits for all tasks and cancels the rest if one crashes |
| 5 | `task.result()` | The task is already finished, so no `await` is needed |
| 6 | `probe.peak == 2` | Checks both the upper limit and actual overlap |

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| `fetch` makes a blocking call | The event loop stalls, so no other task or timer can run | Use an async library, or `asyncio.to_thread` |
| A timeout fires around `to_thread` | Waiting stops, but the thread keeps running after the slot is freed, so real work can exceed `limit` | Also set a timeout inside the blocking library |
| `except Exception` around the fetch | Bugs appear as ordinary failures | Catch named, expected types |
| `except BaseException` swallows `CancelledError` | Timeouts and shutdown stop working properly | Let cancellation propagate |
| Source raises its own `TimeoutError` | It is also reported as `"timeout"` | Translate it to `SourceError` in the adapter if the difference matters |
| Very large number of keys | One task per key uses memory, even though only `limit` are active | Use a bounded `asyncio.Queue` with `limit` workers |
| Tests depend on real network timing | Results change with load and network conditions (**flaky**: passes and fails on the same code) | Use the fake |
| Real adapter differs from the fake | Unit tests pass while the real program fails | Add a small, separate test against the real service |

The blocking case is easy to underestimate:

```python
import asyncio
import time

async def fetch() -> str:
    time.sleep(0.05)          # blocks the whole event loop
    return "late"

async def main() -> None:
    async with asyncio.timeout(0.01):
        print(await fetch())

asyncio.run(main())
```

This prints `late` and raises no `TimeoutError`. The loop never regained control, so it could not act on the expired timer.

**What the fake does not prove:** it replays the schedules you scripted. It does not explore every possible order.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted build: batch sender  
> Close the examples. Create `src/ingest/send.py` and `tests/test_send.py` from blank files.
>
> **Interface**
>
> - A `Sender` protocol with `async send(address: str, body: str) -> None`
> - `SendError`, and `RejectedError` as its subclass
> - A frozen `SendReport(sent: list[str], failed: dict[str, str])`
> - `send_all(sender, messages: dict[str, str], *, limit, timeout) -> SendReport`
>
> **Behavior**
>
> - At most `limit` sends in flight, each timed only after it gets a slot
> - Failure reasons are `"timeout"`, `"rejected"`, or `"error"` (any other `SendError`)
> - Other exceptions propagate
> - `sent` and `failed` follow the order of `messages`
> - `limit < 1` or `timeout <= 0` raises `ValueError`
>
> **Required tests:** empty input, peak, order under reversed completion, all three failure reasons, waiting not timed, a bug propagating, and bad input. No real network.
>
> **Pass condition:** pytest, `mypy --strict`, and Ruff are clean, and removing the semaphore makes a test fail.

> [!check]- Answer & Why
>
> 
>
```python
# src/ingest/send.py
import asyncio
from dataclasses import dataclass
from typing import Protocol


class SendError(Exception):
    """A message could not be delivered."""


class RejectedError(SendError):
    """The receiver refused the message."""


class Sender(Protocol):
    async def send(self, address: str, body: str) -> None: ...


@dataclass(frozen=True)
class SendReport:
    sent: list[str]
    failed: dict[str, str]


async def _send_one(
    sender: Sender,
    address: str,
    body: str,
    slots: asyncio.Semaphore,
    timeout: float,
) -> str | None:
    """Return None on success, otherwise the failure reason."""
    async with slots:
        try:
            async with asyncio.timeout(timeout):
                await sender.send(address, body)
        except TimeoutError:
            return "timeout"
        except RejectedError:
            return "rejected"
        except SendError:
            return "error"
    return None


async def send_all(
    sender: Sender,
    messages: dict[str, str],
    *,
    limit: int,
    timeout: float,
) -> SendReport:
    if limit < 1:
        raise ValueError("limit must be at least 1")
    if timeout <= 0:
        raise ValueError("timeout must be positive")

    slots = asyncio.Semaphore(limit)
    async with asyncio.TaskGroup() as group:
        tasks = {
            address: group.create_task(
                _send_one(sender, address, body, slots, timeout)
            )
            for address, body in messages.items()
        }

    sent: list[str] = []
    failed: dict[str, str] = {}
    for address, task in tasks.items():
        reason = task.result()
        if reason is None:
            sent.append(address)
        else:
            failed[address] = reason
    return SendReport(sent, failed)
```
>
> 
>
```python
# tests/test_send.py
import asyncio

import pytest

from ingest.send import RejectedError, SendError, SendReport, send_all


class FakeSender:
    def __init__(
        self,
        *,
        errors: dict[str, Exception] | None = None,
        turns: dict[str, int] | None = None,
        delays: dict[str, float] | None = None,
    ) -> None:
        self.errors = errors or {}
        self.turns = turns or {}
        self.delays = delays or {}
        self.in_flight = 0
        self.peak = 0
        self.delivered: list[str] = []

    async def send(self, address: str, body: str) -> None:
        self.in_flight += 1
        self.peak = max(self.peak, self.in_flight)
        try:
            for _ in range(self.turns.get(address, 1)):
                await asyncio.sleep(0)
            await asyncio.sleep(self.delays.get(address, 0))
            if address in self.errors:
                raise self.errors[address]
            self.delivered.append(address)
        finally:
            self.in_flight -= 1


MESSAGES = {"a": "1", "b": "2", "c": "3", "d": "4"}


@pytest.mark.asyncio
async def test_empty() -> None:
    report = await send_all(FakeSender(), {}, limit=2, timeout=5)
    assert report == SendReport([], {})


@pytest.mark.asyncio
async def test_peak_equals_limit() -> None:
    sender = FakeSender()
    await send_all(sender, MESSAGES, limit=2, timeout=5)
    assert sender.peak == 2


@pytest.mark.asyncio
async def test_order_follows_input_not_completion() -> None:
    sender = FakeSender(turns={"a": 3, "b": 2})
    report = await send_all(
        sender, {"a": "1", "b": "2", "c": "3"}, limit=3, timeout=5
    )
    assert sender.delivered == ["c", "b", "a"]
    assert report.sent == ["a", "b", "c"]


@pytest.mark.asyncio
async def test_each_failure_kind() -> None:
    sender = FakeSender(
        errors={"a": RejectedError(), "b": SendError()},
        delays={"c": 3600},
    )
    report = await send_all(sender, MESSAGES, limit=2, timeout=0.05)
    assert report.sent == ["d"]
    assert report.failed == {"a": "rejected", "b": "error", "c": "timeout"}


@pytest.mark.asyncio
async def test_waiting_is_not_timed() -> None:
    sender = FakeSender(delays={"a": 3600, "b": 0.05})
    report = await send_all(
        sender, {"a": "1", "b": "2"}, limit=1, timeout=0.5
    )
    assert report.sent == ["b"]


@pytest.mark.asyncio
async def test_bug_propagates() -> None:
    sender = FakeSender(errors={"b": TypeError("bug")})
    with pytest.raises(ExceptionGroup) as caught:
        await send_all(sender, MESSAGES, limit=2, timeout=5)
    assert isinstance(caught.value.exceptions[0], TypeError)


@pytest.mark.asyncio
@pytest.mark.parametrize(("limit", "timeout"), [(0, 1.0), (1, 0.0)])
async def test_bad_input(limit: int, timeout: float) -> None:
    with pytest.raises(ValueError):
        await send_all(FakeSender(), MESSAGES, limit=limit, timeout=timeout)
```
>
> **Why these choices**
>
> - `RejectedError` is caught before `SendError`. In the reverse order, the parent clause would capture rejections too.
> - A dict of tasks keeps insertion order and pairs each address with its task. Dict keys are already unique, so no duplicate check is needed.
> - `return None` sits after the `try`, so it is reached only when no handler returned.

> [!question] Transfer: it passed once  
> A colleague checks concurrency with this test. It passes on their laptop and sometimes fails on a busy build server. (`FakeSource` is the one from Step 4, and `time` is imported.)
>
> 
>
```python
@pytest.mark.asyncio
async def test_fetches_concurrently() -> None:
    source = FakeSource(DATA, delays={"a": 0.1, "b": 0.1, "c": 0.1})
    start = time.perf_counter()
    await ingest(source, ["a", "b", "c"], limit=2, timeout=5)
    assert time.perf_counter() - start < 0.25
```
>
> Name two separate defects and write a replacement.

> [!check]- Answer & Why  
> **Defect 1: it is flaky.** With two slots, the ideal time is about 0.2 s, leaving only about 0.05 s of slack. A loaded machine can use that up while the code is correct.
>
> **Defect 2: it misses a broken limit.** If `limit` were ignored, all three fetches would overlap and finish in about 0.1 s. The test would pass.
>
> 
>
```python
@pytest.mark.asyncio
async def test_fetches_concurrently() -> None:
    source = FakeSource(DATA)
    await ingest(source, ["a", "b", "c"], limit=2, timeout=5)
    assert source.peak == 2
```
>
> Elapsed time is an indirect, noisy sign of concurrency. The number of overlapping fetches is the property itself. It fails for serial code (`peak == 1`) and for unlimited code (`peak == 3`).

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| `async def test_...` | Install `pytest-asyncio` and mark the test (or set `asyncio_mode = "auto"`) |
| "At most N at once" | One shared `Semaphore(N)`, and assert `peak == N` with more than N items |
| "Each call gets T seconds" | `asyncio.timeout` inside the slot |
| "Keep going if some fail" | Turn expected exceptions into returned values |
| "Keep input order" | Collect from the task list, not as tasks finish |
| A test needs network or luck | Put a protocol in front of it and script a fake |

**Invariants**

- Every created task is finished when `ingest` returns.
- Every input key appears exactly once, in `successes` or `failures`.
- In-flight fetches never exceed `limit`, for sources that stop when cancelled.

**Error traps**

- A coroutine that is not awaited does not run, yet `assert coroutine_object` passes.
- Plain pytest does not run `async def` tests.
- One passing run does not prove correct concurrency. Check the property directly, script awkward orders, and confirm that sabotage makes tests fail.
- A blocking call defeats both concurrency and timeouts.
