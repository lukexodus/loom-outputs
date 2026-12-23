## Waiting vs Computing

**Chapter 4: Async: Overlapping Waits Safely · Unit 39/72**

**Refresher (Counting Steps):** you can predict how running time grows by counting how many basic operations a program performs as its input gets larger.

### Advance Organizer

This chapter is about **async** (short for *asynchronous*), Python's style for writing programs that have several waits in progress at once. Before learning its syntax, you need to know **which programs it can help**.

| Question | Where it is answered |
| --- | --- |
| Where does my program's time go? | **This unit** |
| How do I write code that overlaps waits? | Next units |

Four plain words used below:

- **Processor (CPU):** the chip that executes your program's instructions.
- **Core:** one part of that chip that can execute instructions. Most computers have several.
- **Request:** a message asking another program, often on another computer, for something. A reply comes back later.
- **Wall-clock time:** the time a clock on the wall would show between start and finish.

> [!question] Entry Prediction  
> Three requests take 2 s, 3 s, and 1 s to reply. Write down three numbers:
>
> 1. Total time if each one is sent only after the previous reply arrives.
> 2. Total time if all three are sent at once, then you wait for all the replies.
> 3. Replace the waiting with 2 s, 3 s, and 1 s of **arithmetic** on one core. What is the total if you "start them all at once"?

> [!check]- Answer & Why
>
> 1. **6 s.** The waits sit end to end: 2 + 3 + 1.
> 2. **About 3 s.** All three waits run during the same period, so the longest one decides.
> 3. **Still 6 s.** One core must execute every instruction. Starting the jobs together does not remove any instructions.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Worked example, the sequential baseline

A **baseline** is a measurement of the simple version, so that later changes have something to be compared with. `time.sleep(x)` pauses the program for about `x` seconds. Here it stands in for waiting on a reply.

Save this as `baseline.py`:

```python
import time

def fetch(name: str, wait_s: float) -> str:
    """Simulate one slow request: pause, then return a reply."""
    time.sleep(wait_s)
    return f"{name}: ok"

def fetch_all(requests: list[tuple[str, float]]) -> list[str]:
    """Run the requests one after another and collect the replies."""
    replies: list[str] = []
    for name, wait_s in requests:
        replies.append(fetch(name, wait_s))
    return replies

def main() -> None:
    requests = [("users", 2.0), ("orders", 3.0), ("prices", 1.0)]
    start = time.perf_counter()
    replies = fetch_all(requests)
    elapsed_s = time.perf_counter() - start
    print(replies)
    print(f"elapsed: {elapsed_s:.2f} s")

if __name__ == "__main__":
    main()
```

Run `python baseline.py`. You should see the three replies and an elapsed time close to `6.00 s`.

| Line or choice | Why it is there |
| --- | --- |
| `wait_s` | The `_s` suffix records the unit, seconds. |
| `fetch` is separate from `fetch_all` | One request and the order of requests are separate decisions. Later units change the order logic. |
| Timer starts just before `fetch_all` | Only the work you care about gets measured. |
| `:.2f` | Shows the number with two digits after the decimal point. |
| `__main__` guard | A test can import the functions without triggering the 6 s run. |

A matching test, saved as `test_baseline.py`, uses zero-second waits so it runs fast:

```python
from baseline import fetch_all

def test_replies_keep_request_order() -> None:
    assert fetch_all([("a", 0.0), ("b", 0.0)]) == ["a: ok", "b: ok"]

def test_no_requests_gives_no_replies() -> None:
    assert fetch_all([]) == []
```

#### Step 2: The picture

The top half is what your script does. The bottom half is a **prediction** for code you have not written yet.

```mermaid
gantt
    title Three requests, time in seconds
    dateFormat X
    axisFormat %s
    section Sequential (measured)
    users 2 s   :s1, 0, 2
    orders 3 s  :s2, 2, 5
    prices 1 s  :s3, 5, 6
    section Overlapped (predicted)
    users 2 s   :o1, 0, 2
    orders 3 s  :o2, 0, 3
    prices 1 s  :o3, 0, 1
```

In the top half, each bar starts where the previous one ends. In the bottom half, all bars start at 0, and the job is done when the **last** bar ends.

#### Step 3: Add some computing

Suppose each request waits 2 s, and its reply then needs 0.5 s of processing by your code. With one core doing your work, the overlapped timeline is:

| Time (s) | Your core is | Waits in progress |
| --- | --- | --- |
| 0.0 to 2.0 | idle | A, B, C |
| 2.0 to 2.5 | processing A | none |
| 2.5 to 3.0 | processing B | none |
| 3.0 to 3.5 | processing C | none |

Sequential total: $3 \times (2 + 0.5) = 7.5$ s. Overlapped total: $2 + 3 \times 0.5 = 3.5$ s. The waits stacked on top of each other. The processing did not.

#### Step 4: The rule

Give each job $i$ a waiting time $w_i$ and a computing time $c_i$.

$$
T_{\text{sequential}} = \sum_i (w_i + c_i)
$$

In words: add up everything. For overlapped waits on one core:

$$
T_{\text{overlapped}} \ge \max\left(\max_i (w_i + c_i),\ \sum_i c_i\right)
$$

In words: you can never finish sooner than the longest single job, and never sooner than the total computing. This is a floor, not always the exact answer. It also ignores the small cost of sending requests and switching between them.

### First-Principles Mechanism & Misconceptions

#### Why waits can overlap

During a network wait, the work is happening somewhere else: on the cable or on the other computer. Your core is not needed, so it is free to send the next request. During arithmetic, your core **is** the thing doing the work.

#### The three new concepts

**1. I/O-bound vs CPU-bound.** **I/O** means input/output: moving data between your program and the outside, such as a network or a disk.

- A job is **I/O-bound** when most of its time is spent waiting for I/O.
- A job is **CPU-bound** when most of its time is spent executing instructions.
- Quick test: *would a processor twice as fast nearly halve the time?* Yes suggests CPU-bound. No suggests waiting.

**2. Blocking call.** A call that does not return until its job is finished, so the next line cannot start. `time.sleep(2.0)` is one. The term is mostly used for waits, but a long computation also holds up the next line.

Your baseline has waits that *could* overlap, yet they do not, because each call blocks. Overlap needs different code, not just suitable work.

**3. Concurrency vs parallelism.**

| Term | Meaning | Kitchen picture |
| --- | --- | --- |
| **Concurrency** | Several jobs are *in progress* during the same period | One cook with three pots simmering |
| **Parallelism** | Several jobs are *being executed* at the same instant | Three cooks chopping at once |

Parallelism of your own computing needs at least two cores working.

#### Experiment: measure which kind you have

`time.process_time()` counts the processor time your program has used. Time spent sleeping is not counted. Comparing it with wall-clock time shows where the time went. Save as `classify.py`:

```python
import time
from collections.abc import Callable

def crunch(n: int) -> int:
    total = 0
    for i in range(n):
        total += i * i
    return total

def measure(job: Callable[[], object]) -> tuple[float, float]:
    """Return (wall seconds, CPU seconds) for one run of job."""
    wall_start = time.perf_counter()
    cpu_start = time.process_time()
    job()
    cpu_s = time.process_time() - cpu_start
    wall_s = time.perf_counter() - wall_start
    return wall_s, cpu_s

def main() -> None:
    jobs: list[tuple[str, Callable[[], object]]] = [
        ("sleep", lambda: time.sleep(2.0)),
        ("crunch", lambda: crunch(10_000_000)),
    ]
    for label, job in jobs:
        wall_s, cpu_s = measure(job)
        print(f"{label:6} wall {wall_s:.2f} s  cpu {cpu_s:.2f} s")

if __name__ == "__main__":
    main()
```

`Callable[[], object]` means "a function that takes no arguments and returns something".

Read the result as follows:

- `sleep`: wall is about 2 s and CPU is about 0 s, so it is **waiting**.
- `crunch`: CPU is close to wall, so it is **computing**. The exact seconds depend on your machine.

#### Misconception 1: "Async makes any code faster"

> [!question] Predict  
> Three calls to `crunch` each take 1 s. You rewrite the program in async style, still on one core. What is the total?

> [!check]- Answer & Why  
> **About 3 s, possibly slightly more.**
>
> - **Refute:** here $w_i = 0$ and $\sum c_i = 3$, so the floor is 3 s. There is no idle time to fill, and managing the jobs adds a little work.
> - **Repair:** async can reduce time lost to *waiting*. For CPU-bound work, either do less work, use several **processes** (separate running copies of Python, which can use separate cores), or use **native array code** (libraries whose loops are already compiled into machine instructions, covered later). Processes cost time to start and to send data between, so measure before and after.

#### Misconception 2: "Concurrent means running at the same instant"

> [!question] Predict  
> In the overlapped timeline, at time 0.5 s all three requests are in progress. How many of them is your core executing instructions for?

> [!check]- Answer & Why  
> **None.** All three are waiting.
>
> - **Refute:** "in progress" means started and not yet finished. It does not mean executing.
> - **Repair:** one core can manage many concurrent waits by handling each job only when there is something to do. That is concurrency without parallelism.

#### Boundary conditions

The "longest wait wins" prediction **applies** when the requests are independent, the computing is tiny, and the other side can serve them all at once.

It **breaks** when:

- One request needs another's reply, so their waits must be end to end.
- Computing is large compared with waiting.
- The server limits how many requests it handles at once.
- The waits are so short that the cost of managing overlap matters.

### Contrasting Cases

| Case | Where the time goes | Does overlapping on one core help? | Why |
| --- | --- | --- | --- |
| Download 30 web pages | Network replies | **Yes, usually a lot** | The waits are independent. |
| Brighten 30 photos with Python loops | Pixel arithmetic | **No** | The core is already busy. |
| Download 30 files, then heavily analyze each | Both | **Partly** | Downloads overlap, analysis adds up. |
| Non-example: log in, then use the login key to fetch orders | Two network replies | **No** | It is I/O-bound, but the second request cannot start early. |

The last row matters: **I/O-bound is necessary for this kind of speedup, but not sufficient.** The waits must also be independent.

### Faded Example: turn the prediction into code

> [!question] Fill the two blanks  
> Assume independent requests, no computing, and no overhead. `max(values)` gives the largest item. `pytest.approx` compares decimals with a small tolerance.
>
> 
>
```python
# timing_model.py
def predict_sequential_s(waits_s: list[float]) -> float:
    return ______


def predict_overlapped_s(waits_s: list[float]) -> float:
    return ______
```
>
> 
>
```python
# test_timing_model.py
import pytest

from timing_model import predict_overlapped_s, predict_sequential_s


@pytest.mark.parametrize(
    ("waits_s", "sequential", "overlapped"),
    [([], 0.0, 0.0), ([4.0], 4.0, 4.0), ([2.0, 3.0, 1.0], 6.0, 3.0)],
)
def test_predictions(
    waits_s: list[float], sequential: float, overlapped: float
) -> None:
    assert predict_sequential_s(waits_s) == pytest.approx(sequential)
    assert predict_overlapped_s(waits_s) == pytest.approx(overlapped)
```

> [!check]- Answer & Why
>
> 
>
```python
def predict_sequential_s(waits_s: list[float]) -> float:
    return sum(waits_s)


def predict_overlapped_s(waits_s: list[float]) -> float:
    return max(waits_s, default=0.0)
```
>
> `sum` places the waits end to end. `max` places them on top of each other. `default=0.0` handles the empty list, where plain `max([])` raises `ValueError`.

### Exit Check (Unassisted Production)

Close the notes above. Use a blank file and write your answer before opening each key.

> [!question] 1. Mechanism recall  
> In two or three sentences: why can waits overlap while computations on one core cannot? What makes a call "blocking"?

> [!check]- Answer & Why  
> During an I/O wait the work happens elsewhere, so the core is free to start something else. A computation needs the core for every instruction, so two computations on one core take turns. A call is blocking when the program cannot move to the next line until that call's job is finished.

> [!question] 2. Production: baseline, timeline, prediction  
> From a blank file, write a typed script that runs simulated requests of 1.5 s, 0.5 s, and 2.5 s one after another and prints the elapsed time. On paper, draw both timelines. Predict both totals **before** running.

> [!check]- Answer & Why
>
> 
>
```python
import time


def wait_all(waits_s: list[float]) -> None:
    for wait_s in waits_s:
        time.sleep(wait_s)


def main() -> None:
    start = time.perf_counter()
    wait_all([1.5, 0.5, 2.5])
    print(f"elapsed: {time.perf_counter() - start:.2f} s")


if __name__ == "__main__":
    main()
```
>
> Sequential bars run 0 to 1.5, 1.5 to 2.0, and 2.0 to 4.5, so the total is **4.5 s** and your script should measure about that. Overlapped bars all start at 0, so the predicted total is **2.5 s**. The script cannot measure the second figure, because its calls block one another.

> [!question] 3. Discrimination  
> Label each as I/O-bound or CPU-bound, and say whether overlapping helps.  
> a. Asking 50 weather stations for their latest reading.  
> b. Testing every number up to ten million to see whether it is prime.  
> c. A job with wall time 8.0 s and CPU time 7.8 s.  
> d. Three requests where each needs the previous reply.

> [!check]- Answer & Why
>
> - **a.** I/O-bound. Overlap helps because the replies are independent.
> - **b.** CPU-bound. Overlap on one core does not help, since the time is arithmetic.
> - **c.** CPU-bound. The core was busy for almost the whole run.
> - **d.** I/O-bound, but overlap does not help. The dependency forces the order.

> [!question] 4. Novel transfer  
> From a blank file, write `overlapped_total_s(jobs: list[tuple[float, float]]) -> float`. Each job is `(wait_s, compute_s)`. All waits start at time 0. One core processes replies in the order they arrive, finishing one before starting the next. Ignore overhead. Include assert checks for: no jobs, waits only, computing only, and a mixed case.

> [!check]- Answer & Why
>
> 
>
```python
def overlapped_total_s(jobs: list[tuple[float, float]]) -> float:
    free_at_s = 0.0
    for wait_s, compute_s in sorted(jobs):
        start_s = max(free_at_s, wait_s)
        free_at_s = start_s + compute_s
    return free_at_s


assert overlapped_total_s([]) == 0.0
assert overlapped_total_s([(2.0, 0.0), (3.0, 0.0), (1.0, 0.0)]) == 3.0
assert overlapped_total_s([(0.0, 1.0), (0.0, 1.0), (0.0, 1.0)]) == 3.0
assert overlapped_total_s([(5.0, 0.5), (1.0, 2.0)]) == 5.5
```
>
> Sorting puts the replies in arrival order. Processing can start only when **both** the reply has arrived and the core is free, hence `max`. In the last check, the first reply arrives at 1 s and is processed until 3 s. The core then idles until 5 s and finishes at 5.5 s.

> [!question] 5. Spiral link: counting steps  
> (a) `crunch(n)` runs its loop $n$ times. What happens to its time, roughly, when $n$ doubles? Does splitting it into two overlapped halves on one core change the step count?  
> (b) You have $k$ independent requests of $w$ seconds each. How does each total grow with $k$?

> [!check]- Answer & Why
>
> - **(a)** The time roughly doubles, because the growth is linear. Two halves of $n/2$ iterations still make $n$ iterations, so overlap removes no work.
> - **(b)** Sequential time is $k \times w$, which grows linearly. Ideal overlapped time stays near $w$ while overhead is small and the server keeps up.

### Retention Anchors

**Primitives**

- **I/O-bound:** time goes mostly to waiting on the outside.
- **CPU-bound:** time goes mostly to executing instructions.
- **Blocking call:** the next line waits until the call finishes.
- **Concurrency:** jobs in progress during the same period.
- **Parallelism:** jobs executing at the same instant.

**Causal edges**

- Waiting leaves the core free → independent waits can overlap.
- Computing occupies the core → computing times add up on one core.
- Dependency between requests → their waits stay end to end.
- Blocking calls in a row → sequential total, even when overlap was possible.

**Refuted**

- ~~Async makes any code faster.~~ It can reduce time lost to waiting.
- ~~Concurrent means simultaneous execution.~~ One core can have many waits in progress while executing none of them.

**One-line test:** *Where does the time go, and can the waits start independently?*
