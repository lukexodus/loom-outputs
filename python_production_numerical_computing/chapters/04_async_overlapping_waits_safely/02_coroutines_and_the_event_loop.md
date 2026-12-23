## Coroutines and the Event Loop

### Advance Organizer

**Where this fits:** Waiting vs Computing → **coroutines and the event loop** → making waits overlap (next unit).

- **Refresher, waiting vs computing:** I/O-bound work spends its time *waiting* on something outside your program (network, disk), while CPU-bound work spends it *calculating*.
- **Refresher, generators:** calling a generator function builds a paused object, and `next()` runs it until the next `yield`.

**The problem:** a program that downloads prices spends most of its time waiting. Before several waits can overlap, you need code that can **pause partway through and resume later**. This unit teaches how to write that code and trace it. Array practice belongs to the later array units.

Four terms before you start:

| Term | Plain meaning |
| --- | --- |
| `asyncio` | A standard-library module for writing code that can pause while it waits |
| `async def` | The way you define a function whose body can pause |
| `await` | "Run this, and do not go past this line until it has finished" |
| Event loop | The manager that runs pausable code and resumes it when its wait is over |

> [!question] Entry Prediction  
> Write down the order of the four letters before reading on.
>
> 
>
```python
import asyncio

async def greet() -> None:
    print("B")

async def main() -> None:
    print("A")
    pending = greet()
    print("C")
    await pending
    print("D")

asyncio.run(main())
```

> [!check]- Answer & Why  
> **A, C, B, D.**
>
> `greet()` only *builds an object* that is ready to run. The body of `greet` starts at `await pending`, so `B` comes after `C`. `D` comes last because `main` cannot pass the `await` line until `greet` has finished.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scenario

Think of a kitchen order slip that says "boil water." Writing the slip does not boil anything. Someone has to work through it, and while the water heats, that person is stuck at one step of the slip until the kettle clicks.

#### Step 2: Worked example

Save this as `boil.py` and run `python boil.py`.

```python
import asyncio

async def boil(item: str, seconds: float) -> str:
    print(f"start {item}")
    await asyncio.sleep(seconds)  # stands in for a network or disk wait
    print(f"done {item}")
    return item.upper()

async def main() -> None:
    order = boil("water", 1.0)
    print(type(order).__name__)
    result = await order
    print(result)

if __name__ == "__main__":
    asyncio.run(main())
```

Output, with about one second between the second and third lines:

```text
coroutine
start water
done water
WATER
```

Two names matter here:

- `boil` is a **coroutine function**: the thing you define with `async def`.
- `order` is a **coroutine object**: what you get by calling it. It holds the arguments and remembers where execution has reached.

`asyncio.sleep(seconds)` is a wait that lets the current code pause for that long. Inside `async def`, use it in place of `time.sleep`.

#### Step 3: Trace what runs and what is paused

| # | Line reached | Running | Paused partway | Printed | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | `asyncio.run(main())` | loop starts `main` | none |  | `main()` builds an object, and `asyncio.run` runs it |
| 2 | `order = boil(...)` | `main` | none |  | Calling builds an object only |
| 3 | `print(type(order)...)` | `main` | none | `coroutine` | `boil` has not started |
| 4 | `result = await order` | `boil` | `main` | `start water` | `await` starts `boil`, and `main` needs its result |
| 5 | `await asyncio.sleep(...)` | loop (waiting) | `main`, `boil` |  | Nothing can continue until the time is up |
| 6 | line after the sleep | `boil` | `main` | `done water` | The loop resumes where the pause happened |
| 7 | `return item.upper()` | `main` | none | `WATER` | The return value becomes `result` |
| 8 | end of `main` | none | none |  | `asyncio.run` closes the loop |

```mermaid
sequenceDiagram
    participant L as Event loop
    participant M as main
    participant B as boil
    L->>M: asyncio.run starts main
    Note over M: order = boil(...) builds an object only
    M->>B: await order (body starts now)
    Note over M: paused at await
    B->>L: asyncio.sleep(1.0) must wait
    Note over M,B: both paused
    L->>B: time is up, resume
    B-->>M: return "WATER"
    M-->>L: main finishes, loop closes
```

#### Step 4: The abstract rules

1. **Calling** an `async def` function builds a coroutine object. Zero lines of its body run.
2. The body runs only when something **drives** it: `asyncio.run(...)` from ordinary code, or `await` from inside another coroutine.
3. In `x = await coro`, the next line runs only after `coro` has finished, and `x` receives its return value.
4. When code deep inside has to wait, **the whole chain** of awaiting coroutines pauses, and control goes back to the event loop.

#### Step 5: Faded example

> [!question] Fill the four blanks, then predict the output and the rough running time
>
> 
>
```python
import asyncio


____ def fetch_price(item: str) -> float:
    ____ asyncio.sleep(0.1)
    return {"tea": 2.5, "rice": 4.0}[item]


async def total(items: list[str]) -> float:
    running = 0.0
    for item in items:
        price = ______________________
        running += price
    return running


if __name__ == "__main__":
    print(______________(total(["tea", "rice"])))
```

> [!check]- Answer & Why  
> The blanks are `async`, `await`, `await fetch_price(item)`, and `asyncio.run`. The output is `6.5` after about **0.2 s**.
>
> - `async def` is required because the body uses `await`.
> - Without `await` in the loop, `price` would be a coroutine object, and `running += price` would raise `TypeError`.
> - `asyncio.run` is needed at the bottom because that line is ordinary code, where `await` is not allowed.
> - The loop finishes one 0.1 s wait before starting the next, so the waits add up.

---

### First-Principles Mechanism & Misconceptions

#### Why calling does not run the body

A function that can pause needs somewhere to keep its local variables and its current line while it is paused. That is the job of the coroutine object. You have seen this design before:

|  | Generator | Coroutine |
| --- | --- | --- |
| Defined with | `def` containing `yield` | `async def` |
| Calling it gives | a generator object, body not run | a coroutine object, body not run |
| Driven by | `next()` or `for` | `await` or `asyncio.run` |
| Pauses at | `yield` | an `await` that leads to a real wait |
| Hands back | a series of yielded values | one return value |
| After finishing | exhausted | cannot be awaited again (`RuntimeError`) |

#### What `asyncio.run` does

It creates an event loop, runs your coroutine until it finishes, closes the loop, and gives you the return value. The loop is what notices that a wait is over and resumes the paused code. In a normal script, call `asyncio.run` **once**, at the entry point.

#### Misconception 1: "Calling an async function runs it"

> [!question] Predict  
> What does this print?
>
> 
>
```python
import asyncio

async def save(log: list[str]) -> None:
    log.append("saved")

async def main() -> None:
    log: list[str] = []
    save(log)
    print(log)

asyncio.run(main())
```

> [!check]- Answer & Why (refute and repair)  
> It prints `[]`. You also get `RuntimeWarning: coroutine 'save' was never awaited`.
>
> **Refute:** `save(log)` built a coroutine object and threw it away, so `append` never ran. A warning does not stop the program, which makes this bug easy to miss.
>
> **Repair:** write `await save(log)`, and the output becomes `['saved']`. A type checker catches this before you run it: mypy reports that the coroutine value "must be used".

#### Misconception 2: "`await` sends work to the background and moves on"

> [!question] Predict  
> Give the print order and the total time.
>
> 
>
```python
import asyncio
import time

async def step(name: str) -> None:
    print(f"start {name}")
    await asyncio.sleep(1.0)
    print(f"end {name}")

async def main() -> None:
    began = time.perf_counter()
    await step("A")
    await step("B")
    print(f"{time.perf_counter() - began:.1f} s")

asyncio.run(main())
```

> [!check]- Answer & Why (refute and repair)  
> `start A`, `end A`, `start B`, `end B`, then about `2.0 s`.
>
> **Refute:** if `await` moved on immediately, `start B` would appear before `end A`, and the total would be about 1 s.
>
> **Repair:** read `await` as "**I stop here until this finishes**." The event loop *could* run other work during the pause, but this program has given it none. Awaiting one after another is still sequential. The next unit shows how to give the loop several waits at once.

#### Boundary conditions

- **Where `await` is legal:** inside `async def`. In an ordinary script, using it elsewhere is a `SyntaxError`.
- **Already inside a loop:** notebooks usually have a loop running. There you can write `await main()` directly, and `asyncio.run` raises `RuntimeError`.
- **`await` does not always pause:** if the awaited coroutine never has to wait, it runs straight through, much like a normal function call.
- **Not everything can be awaited:** `await time.sleep(1)` sleeps and then raises `TypeError`, because `time.sleep` returns `None`.
- **Waiting, not computing:** writing `async def` in front of a CPU-bound calculation does not make it faster.

---

### Contrasting Cases

#### Case A: Order of creation does not matter

```python
import asyncio

async def say(word: str) -> None:
    print(word)

async def main() -> None:
    first = say("one")
    second = say("two")
    print("ready")
    await second
    await first

asyncio.run(main())
```

This prints `ready`, `two`, `one`. The **`await` lines** decide when bodies run. For the same reason, creating both `step` objects before awaiting them would still take 2 s.

#### Case B: Nested awaits with no waiting

```python
import asyncio

async def inner() -> None:
    print("inner")

async def outer() -> None:
    print("before")
    await inner()
    print("after")

asyncio.run(outer())
```

This prints `before`, `inner`, `after`. It is the same order you would get from ordinary functions, because nothing here has to wait.

#### Non-example: Treating the call as the result

Given `async def double(n: int) -> int: return n * 2`, compare these lines inside a coroutine:

| Line | What happens | Body ran? |
| --- | --- | --- |
| `x = double(4)` | `x` is a coroutine object | No |
| `x = await double(4)` | `x` is `8` | Yes |
| `x = double(4) + 1` | `TypeError` (coroutine plus int) | No |
| `x = await double(4) + 1` | `x` is `9`, since `await` applies before `+` | Yes |

The annotation `-> int` describes what **`await` gives back**, not what the bare call gives.

---

### Exit Check (Unassisted Production)

Close the sections above. Answer on paper or in a blank file before opening any key.

> [!question] 1. Mechanism recall  
> In one sentence each, what happens at (a) calling a coroutine function, (b) `await coro`, and (c) `asyncio.run(coro)`?

> [!check]- Answer & Why
>
> - **(a)** It builds a coroutine object and runs none of the body, because execution needs something to drive it.
> - **(b)** It runs `coro` to completion before the current coroutine continues, then produces its return value. If `coro` has to wait, both pause.
> - **(c)** It starts an event loop, runs `coro` to completion, closes the loop, and returns the result. It is the bridge from ordinary code into async code.

> [!question] 2. Discrimination and trace  
> List every printed line in order, name any warning, and estimate the running time.
>
> 
>
```python
import asyncio

async def child(tag: str) -> str:
    print(f"in {tag}")
    await asyncio.sleep(0.1)
    print(f"out {tag}")
    return tag

async def main() -> None:
    a = child("a")
    b = child("b")
    c = child("c")
    print("made")
    x = await b
    y = await a
    print(x + y)

asyncio.run(main())
```

> [!check]- Answer & Why  
> `made`, `in b`, `out b`, `in a`, `out a`, `ba`, in about **0.2 s**.
>
> - Creating `a`, `b`, and `c` runs nothing.
> - `b` is awaited first, so it runs first and finishes before `a` starts.
> - `c` is never awaited, so it never prints, and you get `RuntimeWarning: coroutine 'child' was never awaited`.

> [!question] 3. Debug it  
> This raises a `TypeError`. Explain the cause and fix it.
>
> 
>
```python
async def count_rows(name: str) -> int:
    await asyncio.sleep(0.1)
    return len(name)

async def main() -> None:
    total = 0
    for name in ["a.csv", "bb.csv"]:
        total += count_rows(name)
    print(total)
```

> [!check]- Answer & Why  
> `count_rows(name)` is a coroutine object, and an `int` cannot be added to it. Fix the line to `total += await count_rows(name)`. The script also needs `import asyncio` at the top and `asyncio.run(main())` at the bottom. It then prints `11` (5 characters plus 6).

> [!question] 4. Novel transfer: write `shelf.py` from a blank file
>
> - `lookup(sku, stock)` is a typed coroutine function. It waits 0.2 s, then returns the unit count. An unknown `sku` raises `KeyError`.
> - `total_units(skus, stock)` is a typed coroutine function that sums the counts, one lookup at a time. An empty list gives `0`.
> - `main` asserts the normal case and the empty case, then prints the elapsed time of a two-item lookup.
> - Run it with `python shelf.py`, then run `ruff check shelf.py` and `mypy shelf.py`.
>
> Before running, predict the printed time.

> [!check]- Answer & Why
>
> 
>
```python
import asyncio
import time


async def lookup(sku: str, stock: dict[str, int]) -> int:
    await asyncio.sleep(0.2)
    return stock[sku]


async def total_units(skus: list[str], stock: dict[str, int]) -> int:
    total = 0
    for sku in skus:
        total += await lookup(sku, stock)
    return total


async def main() -> None:
    stock = {"A": 3, "B": 4}
    assert await total_units([], stock) == 0
    began = time.perf_counter()
    assert await total_units(["A", "B"], stock) == 7
    print(f"{time.perf_counter() - began:.1f} s")


if __name__ == "__main__":
    asyncio.run(main())
```
>
> It prints about `0.4 s`: two sequential 0.2 s waits.
>
> - `stock[sku]` already raises `KeyError`, so no extra check is needed.
> - Each caller of a coroutine uses `await`, so `total_units` and `main` must also be `async def`.
> - The empty list never enters the loop, so it returns `0` without waiting.

> [!question] 5. Spiral link: generators  
> Name two ways a coroutine object resembles a generator object, and one way they differ in use.

> [!check]- Answer & Why  
> **Alike:** calling the function runs none of the body, and the object keeps local variables and its position across pauses. Both are also used up after they finish.
>
> **Different:** you drive a generator with `next()` or `for` to receive a series of values. You drive a coroutine with `await` or `asyncio.run` to receive one return value.

**Gate to move on:** you traced question 2 correctly without running it, and your `shelf.py` passed its asserts and checks when written from a blank file. If either failed, redo the trace table for your own code, then rewrite it tomorrow without looking.

---

### Retention Anchors

**Primitives**

- `async def` → coroutine function
- Calling it → coroutine object (nothing has run)
- `await obj` → run it to the end, then take the result
- `asyncio.run(main())` → start the loop from ordinary code

**Causal edges**

- A body must be able to pause → the call returns an object that can hold its place
- Inner code must wait → every coroutine awaiting it pauses too → the event loop takes over
- One `await` finishes before the next line → sequential waits add up

**Refuted**

- ~~Calling an async function runs it.~~ It only builds the object.
- ~~`await` backgrounds the work and moves on.~~ The current coroutine stops until the work finishes.
