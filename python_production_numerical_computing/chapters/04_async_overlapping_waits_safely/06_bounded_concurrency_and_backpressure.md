## Bounded Concurrency and Backpressure

### Advance Organizer

**Goal.** From a blank file, write a program that handles 100 simulated requests with **at most 5 in flight** and then shuts down cleanly. *In flight* means started but not yet finished.

**Refresher (ch04.it05).** When one task in a `TaskGroup` fails, the group cancels the others, and each receives `CancelledError` at an `await` point.

**When this applies.** Use it when you have many I/O-bound jobs and something they depend on is limited:

| Limited thing | What it is |
| --- | --- |
| Sockets | The operating system's handles for network connections. A program may hold only so many at once. |
| Quota | A usage limit that a service places on you. |
| Memory | Every waiting job and every queued item takes up space. |

Starting many tasks at once is called **fan-out**. The examples need Python 3.11 or newer.

> [!question] Entry Prediction  
> This server refuses a 6th simultaneous request. What does the program print?
>
> 
>
```python
import asyncio


class Server:
    def __init__(self) -> None:
        self.current = 0

    async def handle(self) -> None:
        if self.current == 5:
            raise ConnectionError("too many connections")
        self.current += 1
        try:
            await asyncio.sleep(0.01)
        finally:
            self.current -= 1


async def attempt(server: Server) -> bool:
    try:
        await server.handle()
    except ConnectionError:
        return False
    return True


async def main() -> None:
    server = Server()
    outcomes = await asyncio.gather(*(attempt(server) for _ in range(100)))
    print(sum(outcomes), "succeeded")


asyncio.run(main())
```

> [!check]- Answer & Why  
> It prints `5 succeeded`. (`sum` counts each `True` as 1.)
>
> `gather` schedules all 100 coroutines. The first five raise `current` to 5 and pause at `sleep`. The other 95 each get a turn **before any of those five finishes**, find the server full, and fail.
>
> Nothing on your side said "wait your turn". The rest of this unit adds that.

### Conceptual Why + Worked Example

#### Step 1: A semaphore limits how many are in flight

A **semaphore** is a counter of free *permits*. A task takes a permit before starting and gives it back when done. If none is free, the task waits.

Here are 5 jobs and 2 permits:

```python
import asyncio

async def fetch(number: int, gate: asyncio.Semaphore) -> int:
    async with gate:  # take a permit, or wait here until one is free
        print(f"start {number}")
        await asyncio.sleep(0.01)  # the simulated network wait
        print(f"end   {number}")
    return number * 10  # the permit was given back when the block ended

async def main() -> None:
    gate = asyncio.Semaphore(2)  # ONE gate, shared by every call
    results = await asyncio.gather(*(fetch(n, gate) for n in range(5)))
    assert results == [0, 10, 20, 30, 40]
    print(results)

asyncio.run(main())
```

It prints:

```text
start 0
start 1
end   0
end   1
start 2
start 3
end   2
end   3
start 4
end   4
[0, 10, 20, 30, 40]
```

| Moment | Holding a permit | Waiting at the gate | Free permits |
| --- | --- | --- | --- |
| Beginning | 0, 1 | 2, 3, 4 | 0 |
| After 0 and 1 end | 2, 3 | 4 | 0 |
| After 2 and 3 end | 4 | none | 1 |
| Finished | none | none | 2 |

**Why `async with`?** It returns the permit when the block is left for any reason: normal finish, exception, or cancellation. It is the awaiting form of the `__enter__` / `__exit__` pattern you know.

#### Misconception 1: "More simultaneous tasks always means more throughput"

**Throughput** is the number of jobs finished per second.

> [!question] Predict before reading on  
> A server works on only 5 requests at a time and makes the rest wait inside it. Each takes 0.01 s. You send 100 requests with a limit of 1, 5, 20, and 100. Roughly how long does each run take?

> [!check]- Answer & Why  
> Run this:
>
> 
>
```python
import asyncio
import time


async def serve(capacity: asyncio.Semaphore) -> None:
    async with capacity:  # inside the server: 5 are worked on at a time
        await asyncio.sleep(0.01)


async def run(limit: int) -> float:
    capacity = asyncio.Semaphore(5)  # the server's side
    gate = asyncio.Semaphore(limit)  # our side

    async def one() -> None:
        async with gate:
            await serve(capacity)

    start = time.perf_counter()
    async with asyncio.TaskGroup() as group:
        for _ in range(100):
            group.create_task(one())
    return time.perf_counter() - start


async def main() -> None:
    for limit in (1, 5, 20, 100):
        print(f"limit={limit:3}  seconds={await run(limit):.2f}")


asyncio.run(main())
```
>
> One test run gave these times (yours will differ slightly):
>
| Your limit | Seconds | What happens |
| --- | --- | --- |
| 1 | 1.03 | The server is mostly idle |
| 5 | 0.21 | The server is exactly full |
| 20 | 0.21 | 15 requests just wait inside the server |
| 100 | 0.21 | 95 requests just wait inside the server |
>
> Raising the limit helps **until the slowest part is full**. After that it adds waiting work, not finished work. A server that rejects the excess, as in the Entry Prediction, makes things worse.

#### Step 2: A bounded queue limits how much is waiting

The semaphore limited requests in flight, but `gather` still created a task for every job immediately. With 10 million jobs, that is 10 million tasks held in memory.

The alternative uses two roles joined by a queue:

- The **producer** puts job numbers into the queue.
- A **consumer**, or **worker**, takes them out and does the work.

`asyncio.Queue(maxsize=2)` holds at most 2 items, first in, first out. Trace one producer and one worker with jobs 1 to 4:

| Step | Event | Queue afterward | Who is paused on the queue |
| --- | --- | --- | --- |
| 1 | Worker calls `get()` | `[]` | worker |
| 2 | Producer puts 1, then 2 | `[1, 2]` | nobody yet |
| 3 | Producer tries `put(3)` | `[1, 2]` | **producer** |
| 4 | Worker takes 1 and starts it | `[2]` | nobody |
| 5 | Producer's `put(3)` completes | `[2, 3]` | nobody yet |
| 6 | Producer tries `put(4)` | `[2, 3]` | **producer** |
| 7 | Worker finishes 1 and takes 2 | `[3]` | nobody |
| 8 | Producer's `put(4)` completes | `[3, 4]` | nobody |

The fast producer was forced down to the slow worker's pace. That is **backpressure**: a full stage makes the stage before it wait.

`await queue.put(x)` pauses when the queue is full. `await queue.get()` pauses when it is empty. Neither pause blocks the event loop.

#### Step 3: Async generators deliver items that need waiting

In ch03.it07, `yield` paused a generator and `for` asked it for the next value. If producing the next value requires an `await`, for example fetching the next page of a listing, write an **async generator**: `async def` containing `yield`. Consume it with `async for`.

```python
import asyncio
from collections.abc import AsyncIterator

async def page_numbers(count: int) -> AsyncIterator[int]:
    for page in range(1, count + 1):
        print(f"  fetching page {page}")
        await asyncio.sleep(0.01)
        yield page

async def main() -> None:
    async for page in page_numbers(3):
        print(f"got page {page}")

asyncio.run(main())
```

It prints:

```text
  fetching page 1
got page 1
  fetching page 2
got page 2
  fetching page 3
got page 3
```

|  | Generator | Async generator |
| --- | --- | --- |
| Defined with | `def` + `yield` | `async def` + `yield` |
| Consumed with | `for` | `async for`, inside a coroutine |
| Can `await` between items | No | Yes |
| Return annotation | `Iterator[int]` | `AsyncIterator[int]` |

It is still **lazy**: page 2 is not fetched until the loop asks for it. `async for` does not make the fetches overlap. It lets *other* tasks run while this one waits.

#### Step 4: The complete worker pool

A **worker pool** is a fixed number of worker tasks sharing one queue. Five workers, each handling one request at a time, means at most five requests in flight. No semaphore is needed.

```mermaid
flowchart LR
    S["Async generator<br/>request ids"] --> P["1 producer"]
    P -->|"await put"| Q["Queue<br/>maxsize 10"]
    Q -->|"await get"| W["5 workers<br/>1 request each"]
    W -->|"at most 5 in flight"| V["Simulated server"]
    W --> R["results dict"]
    Q -.->|"full: producer waits"| P
```

Save this as `worker_pool.py`:

```python
"""Handle 100 simulated requests with at most 5 in flight."""

import asyncio
from collections.abc import AsyncIterator

class SimulatedServer:
    """Answers slowly and records the most requests it saw at once."""

    def __init__(self) -> None:
        self.current = 0
        self.peak = 0

    async def request(self, request_id: int) -> str:
        self.current += 1
        self.peak = max(self.peak, self.current)
        try:
            await asyncio.sleep(0.01)  # stands in for network wait
            return f"ok-{request_id}"
        finally:
            self.current -= 1

async def request_ids(count: int) -> AsyncIterator[int]:
    for request_id in range(count):
        await asyncio.sleep(0)  # give other tasks a turn, like a real source
        yield request_id

async def produce(queue: asyncio.Queue[int | None], count: int, workers: int) -> None:
    async for request_id in request_ids(count):
        await queue.put(request_id)  # pauses while the queue is full
    for _ in range(workers):
        await queue.put(None)  # one stop signal per worker

async def work(
    queue: asyncio.Queue[int | None],
    server: SimulatedServer,
    results: dict[int, str],
) -> None:
    while True:
        request_id = await queue.get()  # pauses while the queue is empty
        if request_id is None:  # "is None", because 0 is a real id
            break
        results[request_id] = await server.request(request_id)

async def run_pool(
    server: SimulatedServer, count: int, workers: int = 5
) -> dict[int, str]:
    if workers < 1:
        raise ValueError("workers must be at least 1")
    queue: asyncio.Queue[int | None] = asyncio.Queue(maxsize=2 * workers)
    results: dict[int, str] = {}
    async with asyncio.TaskGroup() as group:
        for _ in range(workers):
            group.create_task(work(queue, server, results))
        group.create_task(produce(queue, count, workers))
    return results  # reached only after every task has finished

async def main() -> None:
    server = SimulatedServer()
    results = await run_pool(server, count=100)
    assert len(results) == 100
    assert results[0] == "ok-0" and results[99] == "ok-99"
    assert server.peak == 5
    assert server.current == 0
    assert len(asyncio.all_tasks()) == 1  # only main() is left
    print(f"completed={len(results)} peak={server.peak}")

if __name__ == "__main__":
    asyncio.run(main())
```

`python worker_pool.py` prints `completed=100 peak=5`.

**Why each decision:**

| Decision | Reason |
| --- | --- |
| `maxsize=2 * workers` | A small buffer keeps workers supplied while memory for waiting jobs stays capped. The factor 2 is a reasonable starting choice, not a rule. |
| `None` as the stop signal | It cannot be confused with a real id. |
| One `None` per worker | Each `get()` removes an item, so one signal stops only one worker. |
| Signals sent after all jobs | The queue is first in, first out, so real jobs are taken first. |
| `TaskGroup` | Leaving the block proves all tasks ended. If one fails, the rest are cancelled. |
| Results stored by id | Workers can finish in any order. |

#### Misconception 2: "Consumers stop by themselves when the producer finishes"

> [!question] Predict  
> The producer puts 3 items and ends. The consumer loops on `get()`. What happens next?
>
> 
>
```python
import asyncio


async def consume(queue: asyncio.Queue[int]) -> None:
    while True:
        item = await queue.get()
        print("got", item)


async def main() -> None:
    queue: asyncio.Queue[int] = asyncio.Queue(maxsize=2)
    try:
        async with asyncio.timeout(0.5):
            async with asyncio.TaskGroup() as group:
                group.create_task(consume(queue))
                for item in range(3):
                    await queue.put(item)
                print("producer done")
    except TimeoutError:
        print("after 0.5 s the consumer was still waiting")


asyncio.run(main())
```

> [!check]- Answer & Why
>
> 
>
```text
got 0
got 1
producer done
got 2
after 0.5 s the consumer was still waiting
```
>
> An empty queue means "nothing **right now**". It does not mean "nothing ever again". The consumer cannot know the producer ended unless something tells it. Without the timeout, this program would wait forever.

### Faded Example

Price 20 items with 3 workers. Fill blanks `A` to `E`.

```python
import asyncio
from collections.abc import AsyncIterator

async def lookup(item_id: int) -> int:
    await asyncio.sleep(0.01)
    return item_id * 100

async def item_ids() -> AsyncIterator[int]:
    for item_id in range(20):
        yield item_id

async def produce(queue: asyncio.Queue[int | None]) -> None:
    ______ item_id in item_ids():          # A
        ______                             # B: hand over the job
    for _ in range(______):                # C
        await queue.put(None)

async def work(queue: asyncio.Queue[int | None], prices: dict[int, int]) -> None:
    while True:
        item_id = await queue.get()
        if ______:                         # D
            break
        prices[item_id] = await lookup(item_id)

async def main() -> None:
    queue: asyncio.Queue[int | None] = asyncio.Queue(______)  # E: hold at most 6
    prices: dict[int, int] = {}
    async with asyncio.TaskGroup() as group:
        for _ in range(3):
            group.create_task(work(queue, prices))
        group.create_task(produce(queue))
    assert len(prices) == 20
    assert prices[0] == 0 and prices[19] == 1900
    print("all priced")

asyncio.run(main())
```

> [!question] Fill A to E  
> Write all five, then say what would go wrong if `D` were `not item_id`.

> [!check]- Answer & Why
>
| Blank | Code | Why |
| --- | --- | --- |
| A | `async for` | A plain `for` raises `TypeError: 'async_generator' object is not iterable`. |
| B | `await queue.put(item_id)` | `await` lets a full queue pause the producer. |
| C | `3` | One stop signal for each of the 3 workers. |
| D | `item_id is None` | Only the stop signal should end the loop. |
| E | `maxsize=6` | Without it the queue has no size limit. |
>
> With `not item_id`, the real job `0` looks like a stop signal, because `0` counts as false. The worker that takes it quits early, and item 0 is never priced, so `len(prices) == 20` fails.

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| `asyncio.Queue()` or `maxsize=0` | No size limit, so a faster producer can exhaust memory | Pass a positive `maxsize` |
| `Semaphore(5)` created inside each job | Each job gets its own 5 permits, so nothing is limited | Create one and pass it in |
| Fewer stop signals than workers | The program hangs | Send one per worker |
| Several producers | An early stop signal can end workers before later jobs arrive | Send signals only after **all** producers finish |
| One request raises inside a worker | The `TaskGroup` cancels the whole pool | Catch errors you expect, per request. Let unexpected ones stop the pool. |
| Quota such as "100 requests per minute" | 5 in flight at 0.01 s each can send about 500 per second | A concurrency limit is **not** a rate limit. You also need to pace the start times. |
| CPU-bound work | Workers share one event loop, so calculations do not overlap | This pattern is for waiting, not computing |
| A very large number of results | The queue is bounded but `results` still grows | Write or summarize results as they arrive |

A broad `except Exception` does not catch `CancelledError`, so cancellation still works. A bare `except:` does catch it and can keep a worker from stopping.

**Python 3.13 or newer** also offers `queue.shutdown()`. After it is called, workers drain the remaining items, then `get()` raises `asyncio.QueueShutDown`. The worker catches that and exits, so no `None` signals are needed. Learn the `None` method too, because it also works on 3.11 and 3.12.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: from a blank file  
> Close this page and write `check_links.py`.
>
> - `Site.check(link_id)` waits 0.01 s. It raises `ConnectionError` when `link_id % 10 == 0`.
> - `Site` tracks `current` and `peak` requests.
> - An async generator supplies the link ids.
> - `check_all(site, count, workers=4)` uses a bounded queue and returns a `dict[int, str]` of `"ok"` or `"failed"`.
> - A failed link must not stop the others.
>
> Your `main()` must pass these checks:
>
> 
>
```python
site = Site()
report = await check_all(site, count=50)
assert len(report) == 50
failed = [link_id for link_id, status in report.items() if status == "failed"]
assert sorted(failed) == [0, 10, 20, 30, 40]
assert site.peak == 4
assert site.current == 0
assert len(asyncio.all_tasks()) == 1
```
>
> Then run `python check_links.py`, `mypy --strict check_links.py`, and `ruff check check_links.py`.

> [!check]- Answer & Why
>
> 
>
```python
"""Check 50 simulated links with at most 4 in flight."""

import asyncio
from collections.abc import AsyncIterator


class Site:
    def __init__(self) -> None:
        self.current = 0
        self.peak = 0

    async def check(self, link_id: int) -> None:
        self.current += 1
        self.peak = max(self.peak, self.current)
        try:
            await asyncio.sleep(0.01)
            if link_id % 10 == 0:
                raise ConnectionError(f"link {link_id} is down")
        finally:
            self.current -= 1


async def link_ids(count: int) -> AsyncIterator[int]:
    for link_id in range(count):
        yield link_id


async def produce(queue: asyncio.Queue[int | None], count: int, workers: int) -> None:
    async for link_id in link_ids(count):
        await queue.put(link_id)
    for _ in range(workers):
        await queue.put(None)


async def work(
    queue: asyncio.Queue[int | None], site: Site, report: dict[int, str]
) -> None:
    while True:
        link_id = await queue.get()
        if link_id is None:
            break
        try:
            await site.check(link_id)
        except ConnectionError:
            report[link_id] = "failed"
        else:
            report[link_id] = "ok"


async def check_all(site: Site, count: int, workers: int = 4) -> dict[int, str]:
    queue: asyncio.Queue[int | None] = asyncio.Queue(maxsize=8)
    report: dict[int, str] = {}
    async with asyncio.TaskGroup() as group:
        for _ in range(workers):
            group.create_task(work(queue, site, report))
        group.create_task(produce(queue, count, workers))
    return report


async def main() -> None:
    site = Site()
    report = await check_all(site, count=50)
    assert len(report) == 50
    failed = [link_id for link_id, status in report.items() if status == "failed"]
    assert sorted(failed) == [0, 10, 20, 30, 40]
    assert site.peak == 4
    assert site.current == 0
    assert len(asyncio.all_tasks()) == 1
    print("report complete")


if __name__ == "__main__":
    asyncio.run(main())
```
>
> **Check these points in yours:**
>
> - The `try` is **inside** the loop and around one request. A failure is recorded and the worker continues.
> - `finally` lowers `current` even when the check raises.
> - There are as many `None` signals as workers.
> - `report` is returned after the `TaskGroup` block, when it is complete.

> [!question] Problem 2: transfer to a new case  
> A program reads a huge log stream and saves each line to a database. The reader supplies 1,000 lines per second. Ten consumers each take 0.05 s per line. The code uses `asyncio.Queue()`. Each queued line holds about 2,000 bytes, and the database allows only 10 connections.
>
> 1. How large is the backlog (items waiting) after one hour, assuming the stream lasts that long?
> 2. Would 100 consumers fix it?
> 3. What one change stops the memory growth, and what is its cost?

> [!check]- Answer & Why
>
> 1. Consumers finish $10 / 0.05 = 200$ lines per second. The backlog grows by $1000 - 200 = 800$ per second, so after 3,600 s it holds $800 \times 3600 = 2{,}880{,}000$ lines. That is about $5.76$ billion bytes (5.76 GB) of line data alone.
> 2. No. The database allows 10 connections. Extra consumers would wait for a connection or be refused.
> 3. Use a bounded queue, such as `asyncio.Queue(maxsize=100)`, with `await queue.put(line)`. Queued data stays near 200,000 bytes at most. The cost is that the reader slows to 200 lines per second.
>
> Backpressure does not make the slow stage faster. It stops unfinished work from piling up. This works only if the source **can** be slowed, as reading a file can. If lines keep arriving regardless, you must store them elsewhere, drop some, or increase what the database can handle.

### Retention Anchors

**Decision triggers**

| When you see | Reach for |
| --- | --- |
| A modest number of jobs, limited simultaneous calls | One shared `Semaphore` |
| Huge or open-ended job stream | Worker pool + bounded `Queue` |
| Each next item requires waiting | Async generator + `async for` |

**Invariants**

- Requests in flight ≤ permits, or ≤ workers when each handles one request at a time.
- Items in the queue ≤ `maxsize`.
- Every worker has a defined way to stop.

**Error traps**

- Raising the limit after the slowest part is already full.
- Assuming an empty queue means the work is over.
- Testing truthiness for the stop signal when `0` is a real job.
- Forgetting `await` before `put` or `get`.

**Recall skeleton:** bounded queue → start workers → producer puts jobs → one stop signal per worker → `TaskGroup` waits for all.
