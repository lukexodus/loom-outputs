## The Blocked Event Loop

*Chapter 4, Async: Overlapping Waits Safely · Unit 42/72 · ch04.it04*

**Refresher (ch04.it03):** tasks created with `gather`, `create_task` or a `TaskGroup` are all in progress at once, so their waits *can* overlap.

### Advance Organizer

| Step | Question it answers |
| --- | --- |
| Waiting vs computing | What kind of slowness do I have? |
| Coroutines, `await`, tasks | How do I ask for waits to overlap? |
| **This unit** | **Why is my concurrent program still running one job at a time?** |
| Next: timeouts and failure | What if a wait goes wrong? |

A program can use `async`, `await` and `gather`, run without any error, and still do its jobs one after another. You will learn to find the cause and rewrite it.

Two plain-language terms first:

- **Hand control back:** a task pauses so that the event loop can run a different task.
- **Stall:** the event loop cannot move on to anything else, so every other task is stuck.

### Entry Prediction

> [!question] Commit before you read on  
> How long does this take, about 1 second or about 3 seconds? Write down your answer and one reason.
>
> 
>
```python
import asyncio
import time

async def fetch(name: str) -> str:
    time.sleep(1)  # stands for "waiting for a server"
    return name.upper()

async def main() -> None:
    start = time.perf_counter()
    results = await asyncio.gather(fetch("a"), fetch("b"), fetch("c"))
    print(results, f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
```

> [!check]- Answer & Why  
> It prints `['A', 'B', 'C'] 3.0s`. `gather` did schedule three tasks, but `time.sleep(1)` never hands control back. Each task keeps the event loop for its whole second, so the next one cannot start until it finishes.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one desk, three phone calls

One clerk's desk has room for one person at a time. Each visitor must make a phone call that includes 1 second on hold.

- A **polite** visitor steps away from the desk while on hold, so the next visitor can dial.
- A **blocking** visitor stays in the chair while on hold. Everyone else queues.

Nobody can pull the visitor out of the chair. The visitor has to stand up.

#### Representational: who holds the loop?

With `time.sleep(1)`:

| Time | Task a | Task b | Task c |
| --- | --- | --- | --- |
| 0–1 s | **holds loop** | not started | not started |
| 1–2 s | done | **holds loop** | not started |
| 2–3 s | done | done | **holds loop** |

With `await asyncio.sleep(1)` in its place:

| Time | Task a | Task b | Task c |
| --- | --- | --- | --- |
| 0 s | starts, pauses | starts, pauses | starts, pauses |
| 0–1 s | waiting | waiting | waiting |
| 1 s | resumes, done | resumes, done | resumes, done |

#### Abstract: the invariant

**Cooperative scheduling** means the event loop runs one task at a time, and a running task keeps the loop until **it** pauses or finishes.

Call $b_i$ the time task $i$ holds the loop, and $w_i$ the time it spends paused and waiting. Then the total time $T$ is at least:

$$
T \ge \max\left(\sum_i b_i,\ \max_i (b_i + w_i)\right)
$$

In words: holding times **add up**, while paused waits **can overlap**. In the first table $b=1$ for each of three tasks, so $T \ge 3$. In the second, $b \approx 0$ and $w = 1$, so $T$ can be close to 1.

### First-Principles Mechanism & Misconceptions

#### Why the loop cannot interrupt you

The event loop is itself ordinary Python code. It calls into your coroutine, then waits for your coroutine to give control back. While your line `time.sleep(1)` is running on that path, the loop's own code is not running, so it cannot start or resume anything.

Control returns in only two ways:

1. The coroutine reaches an `await` on something that **is not ready yet**.
2. The coroutine finishes (returns or raises).

Note the condition in the first one. Writing `await` is not enough by itself. If everything inside the awaited coroutine is ordinary blocking code, nothing ever pauses.

That gives the second new idea: **a blocking call stalls every task**, including tasks that have nothing to do with it.

#### Misconception 1: "`time.sleep` and `asyncio.sleep` behave the same in a coroutine"

A **heartbeat** is a small task that prints at regular intervals. A gap in its output shows that the loop was stalled.

> [!question] Predict  
> At what times do the five ticks print?
>
> 
>
```python
import asyncio
import time

async def heartbeat(start: float) -> None:
    for i in range(5):
        print(f"tick {i} at {time.perf_counter() - start:.1f}s")
        await asyncio.sleep(0.2)

async def job() -> None:
    time.sleep(1)

async def main() -> None:
    await asyncio.gather(heartbeat(time.perf_counter()), job())

asyncio.run(main())
```

> [!check]- Answer & Why  
> **Refute:** the ticks print at `0.0, 1.0, 1.2, 1.4, 1.6`, not every 0.2 s from the start. The heartbeat prints tick 0 and pauses. `job` then holds the loop for 1 s. The heartbeat's 0.2 s timer expires during that time, but nobody can resume it.
>
> **Repair:** replace the line with `await asyncio.sleep(1)`. The ticks become `0.0, 0.2, 0.4, 0.6, 0.8`. `time.sleep` pauses the whole thread. `asyncio.sleep` pauses only the current task.

#### Misconception 2: "Adding `async` makes a function non-blocking"

> [!question] Predict  
> A teammate "fixes" a slow function by putting `async` in front of `def`. Three of these run under `gather`. What is the total time?
>
> 
>
```python
async def load_report(name: str) -> str:
    time.sleep(1)
    return name
```

> [!check]- Answer & Why  
> **Refute:** about 3 s. `async def` changes what *calling* the function gives you (a coroutine object). It does not change how the lines in the body run. `time.sleep` still blocks.
>
> **Repair:** the body must reach a real pause: either `await` an async version of the operation, or move the blocking call off the loop's thread, as shown next.

#### The repair: `asyncio.to_thread`

A **thread** is a separate line of execution inside the same program. The operating system can switch between threads without their cooperation. Your event loop runs on one thread. **Offloading** means handing a blocking function to another, "worker", thread:

```python
result = await asyncio.to_thread(func, arg1, arg2)
```

You pass the function **itself**, then its arguments. Your task pauses at the `await`, the loop runs other tasks, and your task resumes with the return value. If `func` raises an exception, it is raised at that `await`.

```mermaid
sequenceDiagram
    participant L as Event loop thread
    participant W as Worker threads
    L->>W: Task a hands over read_report a
    Note over L: a pauses at await
    L->>W: Task b hands over read_report b
    Note over L: b pauses at await
    L->>W: Task c hands over read_report c
    Note over L: c pauses at await
    Note over W: three threads wait about 1 s together
    W-->>L: three results come back
    Note over L: a, b, c resume and finish
```

#### Worked Example: diagnose and repair

Save this as `reports.py`. It contains the broken and repaired versions side by side.

```python
"""Three blocking reads: before and after offloading."""
import asyncio
import time

def read_report(name: str) -> str:
    """Stand-in for a library call that blocks while it waits."""
    time.sleep(1)
    return f"report:{name}"

async def load_before(name: str) -> str:
    return read_report(name)

async def load_after(name: str) -> str:
    return await asyncio.to_thread(read_report, name)

async def main() -> None:
    for label, loader in [("before", load_before), ("after", load_after)]:
        start = time.perf_counter()
        results = await asyncio.gather(loader("a"), loader("b"), loader("c"))
        print(f"{label}: {results} {time.perf_counter() - start:.1f}s")

if __name__ == "__main__":
    asyncio.run(main())
```

```text
before: ['report:a', 'report:b', 'report:c'] 3.0s
after: ['report:a', 'report:b', 'report:c'] 1.0s
```

**The diagnosis, step by step:**

1. **Compare the total with the parts.** Three 1 s jobs took 3 s. That is the *sum*, but overlapping waits should take about the *longest* one.
2. **Confirm the stall.** Add the heartbeat, or run `asyncio.run(main(), debug=True)`, which logs a warning when one task step holds the loop for more than 0.1 s.
3. **Read every line the coroutine runs.** `load_before` has no `await`. Its one call goes into a plain function, so follow it.
4. **Name the culprit.** `time.sleep(1)` inside `read_report`. The blocking line is often hidden one or two calls deep.
5. **Choose the fix.** This call is *waiting*, and we are pretending no async version exists, so offload it.
6. **Measure again.** 1.0 s.

```mermaid
flowchart TD
    A["A call inside a coroutine takes noticeable time"] --> B{"Is it waiting or computing?"}
    B -->|waiting| C{"Is there an async version?"}
    C -->|yes| D["await the async version"]
    C -->|no| E["await asyncio.to_thread with the function and its arguments"]
    B -->|computing| F["to_thread will not shorten it on a standard build"]
```

#### Faded Example

> [!question] Fill the two blanks, then predict the time  
> Four lookups each block for 0.5 s. Make them overlap.
>
> 
>
```python
import asyncio
import time

def lookup_price(item: str, *, currency: str) -> str:
    time.sleep(0.5)
    return f"{item}:{currency}"

async def quote(item: str) -> str:
    return ________  # (1) offload, with currency "EUR"

async def main() -> None:
    start = time.perf_counter()
    async with asyncio.TaskGroup() as tg:
        tasks = [________ for i in ["pen", "ink", "pad", "clip"]]  # (2)
    print([t.result() for t in tasks], f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
```

> [!check]- Answer & Why
>
> 1. `await asyncio.to_thread(lookup_price, item, currency="EUR")`
> 2. `tg.create_task(quote(i))`
>
> The time is about 0.5 s instead of 2.0 s. `to_thread` forwards positional and keyword arguments to your function. The `TaskGroup` gets all four tasks in progress, and offloading lets their waits overlap. You need both.

#### Boundary conditions

- **Computing is different from waiting.** A standard Python build has a *global interpreter lock* (GIL): only one thread at a time can run Python code. Offloading a pure-Python calculation keeps the loop responsive, because threads take turns, but it does not make the total work finish sooner.
- **Exceptions to that rule exist.** Some compiled libraries release the lock while computing. Python 3.13 and later also offer an optional *free-threaded* build that can run without it. Measure in your own setup.
- **The worker threads are limited.** By default there are at most `min(32, CPU count + 4)`. Extra calls wait for a free worker, so 100 one-second calls do not finish in 1 second.
- **Threads can collide on shared data.** Give the offloaded function its own inputs and have it return a result, instead of having several threads edit one dictionary.
- **Very quick calls can stay where they are.** A few additions hold the loop for a negligible time.

### Contrasting Cases

Each row describes three jobs run with `gather`.

| Body of each job | Total | Heartbeat | Why |
| --- | --- | --- | --- |
| `await asyncio.sleep(1)` | about 1 s | steady | real pause |
| `time.sleep(1)` | about 3 s | frozen | never pauses |
| `await asyncio.to_thread(time.sleep, 1)` | about 1 s | steady | wait moved to workers |
| `await asyncio.to_thread(crunch, n)`, where `crunch` is a pure-Python loop | about the same as one after another | keeps ticking | threads take turns computing |

The last row shows that **responsive** and **faster** are two different results.

> [!question] Non-example: it looks offloaded  
> What happens here, and in what order?
>
> 
>
```python
await asyncio.to_thread(time.sleep(1))
```

> [!check]- Answer & Why  
> First, `time.sleep(1)` runs **on the loop's thread** and stalls everything for 1 s, because Python evaluates arguments before making the outer call. It returns `None`. Then `to_thread` tries to call `None` as a function and you get `TypeError: 'NoneType' object is not callable`.
>
> Correct form: `await asyncio.to_thread(time.sleep, 1)`.

### Exit Check (Unassisted Production)

Close the examples above before you start.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why one `time.sleep` delays tasks that never call it.

> [!check]- Answer & Why  
> All tasks share one event loop on one thread. The loop can resume another task only after the current one pauses at a not-ready `await` or finishes. `time.sleep` does neither while it runs, so the loop cannot act.

> [!question] 2. Discrimination  
> `good()` does `await asyncio.sleep(1)`. `bad()` is a coroutine that does `time.sleep(1)`. Predict both totals:
>
> - (A) `await asyncio.gather(bad(), good(), good())`
> - (B) `await asyncio.gather(good(), good(), bad())`

> [!check]- Answer & Why  
> **A takes about 2 s.** `bad` runs first and holds the loop from 0 to 1 s. Only then do the two `good` tasks start their 1 s waits.
>
> **B takes about 1 s.** Both `good` tasks start their timers and pause, then `bad` holds the loop from 0 to 1 s. The timers expire during that time.
>
> B still contains the bug: the loop was stalled for a full second. A good total does not prove the loop is healthy, so check with a heartbeat or debug mode.

> [!question] 3. Write a module from a blank file  
> Create `notify.py` with:
>
> - `send_sms(number: str) -> bool`, a plain function that blocks for 0.3 s and returns `True` only if the number starts with `"+"`.
> - `async def send_all(numbers: list[str]) -> dict[str, bool]`, which keeps `send_sms` unchanged and overlaps the calls.
> - A guarded entry point with `assert` checks for the results, the overlap (under 0.6 s for three numbers) and an empty list.

> [!check]- Answer & Why
>
> 
>
```python
import asyncio
import time


def send_sms(number: str) -> bool:
    time.sleep(0.3)
    return number.startswith("+")


async def send_all(numbers: list[str]) -> dict[str, bool]:
    sent = await asyncio.gather(
        *(asyncio.to_thread(send_sms, n) for n in numbers)
    )
    return dict(zip(numbers, sent))


async def main() -> None:
    start = time.perf_counter()
    result = await send_all(["+81-1", "+81-2", "090"])
    elapsed = time.perf_counter() - start
    assert result == {"+81-1": True, "+81-2": True, "090": False}
    assert elapsed < 0.6, f"calls did not overlap: {elapsed:.2f}s"
    assert await send_all([]) == {}
    print("ok")


if __name__ == "__main__":
    asyncio.run(main())
```
>
> **Why it works:** each `to_thread` call creates something awaitable, `gather` runs them together and keeps input order, and so `zip` pairs each number with its own result. An empty list gives an empty `gather` and then `{}`.

> [!question] 4. Novel transfer  
> A colleague has a pure-Python loop that computes checksums for four large files already loaded in memory. They offload each one with `to_thread` to make the batch four times faster. What do you tell them?

> [!check]- Answer & Why  
> On a standard build, expect little or no speed-up. This is CPU-bound work, and the GIL lets only one thread run Python code at a time. Offloading can keep a heartbeat alive, but speed needs a different approach, such as parallel work in separate processes. Measure before and after.

> [!question] 5. Spiral link to ch04.it01 (Waiting vs Computing)  
> Classify each and name the change: (a) a blocking database library waiting for a reply, with no async version; (b) `time.sleep(2)` between retries inside a coroutine; (c) summing ten million numbers in a Python loop.

> [!check]- Answer & Why
>
> - (a) Waiting: `await asyncio.to_thread(...)`.
> - (b) Waiting, with an async version available: `await asyncio.sleep(2)`.
> - (c) Computing: overlapping does not help on a standard build. Reduce the work or run it in parallel another way.
>
> The question from ch04.it01, "waiting or computing?", still decides the tool.

### Retention Anchors

**Primitives**

- Cooperative scheduling: one task runs until **it** pauses or finishes.
- Blocking call: holds the loop's thread and stalls every task.
- Offload: `await asyncio.to_thread(func, *args, **kwargs)`.

**Causal edges**

- No real pause → loop cannot switch → holding times add up.
- Blocking wait moved to a worker thread → loop is free → waits overlap.
- Pure-Python computing moved to a thread → GIL still applies → responsive, but not faster.

**Refuted**

- ✗ `time.sleep` acts like `asyncio.sleep`.
- ✗ `async def` makes the body non-blocking.
- ✗ A short total proves nothing is blocking.
