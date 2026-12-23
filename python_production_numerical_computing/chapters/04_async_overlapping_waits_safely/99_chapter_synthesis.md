## Chapter 4 Synthesis: Async: Overlapping Waits Safely

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Where does the time go?"] -->|"computing"| B["Core is busy<br/>async alone will not speed it up"]
    A -->|"waiting"| C["Core is free during each wait"]
    C --> D{"Can the waits start independently?"}
    D -->|"no"| E["Await in order<br/>delays add up"]
    D -->|"yes"| F["Call async def<br/>coroutine object, nothing runs yet"]
    F --> G["Schedule as tasks<br/>gather, TaskGroup, create_task"]
    G --> H["Event loop switches<br/>when a task pauses"]
    H --> I["Waits overlap<br/>total is near the longest chain"]
    X["Blocking call inside async code"] -->|"stalls"| H
    X -->|"fix for blocking waits"| Y["await asyncio.to_thread"]
    Y --> H
    I --> J["Too many at once?<br/>Semaphore, or workers plus bounded Queue"]
    I --> K["Slow or failing job?<br/>timeout, cancellation, except*, finally"]
    X -->|"delays timeouts and cancellation"| K
    J --> L["Prove it with tests<br/>peak count, order, awkward timing, sabotage"]
    K --> L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| Concurrency vs parallelism | Many jobs spend their time waiting | Many jobs need to compute at the same instant | You add async to heavy computing and get no speedup |
| Plain `await` vs `create_task` | The next step needs this answer | The job should start while you await other things | Independent waits run one after another |
| `gather` vs `TaskGroup` | You want a simple ordered list of results | One failure should cancel the other tasks | After a `gather` failure, the other jobs can keep running |
| `asyncio.sleep` vs `time.sleep` | You are inside a coroutine | You are in ordinary synchronous code or a worker thread | `time.sleep` in a coroutine freezes every task on the loop |
| `await` directly vs `to_thread` | The function is async | The function is synchronous and blocks on waiting | A direct blocking call stalls the loop |
| `Semaphore` vs worker pool with `Queue` | The number of jobs is modest | The job stream is huge or open-ended | A semaphore limits calls, but not how many tasks you create |
| Timeout per child vs around the group | Each job has its own limit | The whole batch has one deadline | One slow job ends the entire batch |
| `except` vs `except*` | A single exception comes from a plain `await` | Exceptions come out of a `TaskGroup` | `except ValueError` misses the exception group |

### Interleaved Practice Set

Assume Python 3.11 or later.

> [!question] 1. Predict the time
>
> 
>
```python
import asyncio

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return name

async def main():
    a = fetch("a", 2)
    b = asyncio.create_task(fetch("b", 3))
    x = await a
    y = await b
    print(x, y)

asyncio.run(main())
```
>
> (a) About how long does this take, and what prints?  
> (b) What changes if `b` is a plain `fetch("b", 3)`, with no `create_task`?  
> (c) Keep `create_task`, but replace `await asyncio.sleep(delay)` with `time.sleep(delay)`. How long now?

> [!check]- Answer & Why  
> **(a) About 3 seconds, printing `a b`.** `a` is only a coroutine object at first. `b` is scheduled. When `await a` reaches its sleep, the loop gets a chance to start `b`, so the two waits overlap.
>
> **(b) About 5 seconds.** `b` cannot start until it is awaited, and that happens after `a` has finished.
>
> **(c) About 5 seconds.** `time.sleep` never pauses the coroutine. `a` holds the loop for 2 seconds, then `b` holds it for 3. Creating a task cannot create overlap if the body blocks.

> [!question] 2. Find the broken promises  
> The requirements are: at most 3 fetches at once, 2 seconds **per fetch**, one failure must not stop the others, and results stay in input order.
>
> 
>
```python
async def load_all(ids):
    slots = asyncio.Semaphore(3)

    async def one(i):
        async with slots:
            return await fetch(i)   # may raise FetchError

    try:
        async with asyncio.timeout(2):
            async with asyncio.TaskGroup() as tg:
                tasks = [tg.create_task(one(i)) for i in ids]
    except FetchError:
        print("a fetch failed")
    return [t.result() for t in tasks]
```
>
> Which requirements fail, and how would you fix them?

> [!check]- Answer & Why
>
> - **The time limit is in the wrong place.** It gives the whole batch 2 seconds, including time spent waiting for a slot.
> - **One failure stops the others.** A `FetchError` escapes its child, so the group cancels the remaining tasks.
> - **The handler does not match.** The group raises an exception group, which `except FetchError` does not catch.
>
> The limit of 3 and the input order are already correct. Put the timeout and the handler inside each child:
>
> 
>
```python
async def load_all(ids):
    slots = asyncio.Semaphore(3)

    async def one(i):
        async with slots:
            try:
                async with asyncio.timeout(2):
                    return i, await fetch(i), None
            except (FetchError, TimeoutError) as error:
                return i, None, error

    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(one(i)) for i in ids]
    return [t.result() for t in tasks]
```
>
> Expected failures become values. Unexpected bugs still escape and stop the group, which is what you want.

> [!question] 3. Pick the tool  
> Choose an approach for each job and say why.
>
> - **A.** A page needs a profile, a cart, and a price list. The three calls are independent, and the page is useless if any one fails.
> - **B.** An async server must resize images using a pure-Python loop, while still answering other requests.
> - **C.** A script must check URLs read line by line from a file with millions of lines.

> [!check]- Answer & Why
>
> - **A: `TaskGroup`.** The waits are independent, and one failure should cancel the other calls.
> - **B: `to_thread` helps responsiveness, not speed.** On standard CPython, the GIL still limits pure-Python computing. If you need the resizing itself to run in parallel, use something such as separate processes.
> - **C: A worker pool with a bounded `Queue`.** A semaphore alone would still let you create millions of tasks. The bounded queue makes the file reader wait when the workers fall behind.

> [!question] 4. The program that never ends
>
> 
>
```python
async def worker(queue, out):
    while True:
        job = await queue.get()
        if not job:
            break
        out.append(await handle(job))

async def main():
    queue = asyncio.Queue(maxsize=10)
    out = []
    async with asyncio.TaskGroup() as tg:
        for _ in range(4):
            tg.create_task(worker(queue, out))
        for job in range(100):
            await queue.put(job)
        await queue.put(None)
```
>
> Why does it hang? Is `out` guaranteed to be in input order?

> [!check]- Answer & Why  
> There are two bugs:
>
> 1. Job `0` is falsy, so the worker that receives it stops without handling it.
> 2. Only one `None` is sent. One of the three remaining workers takes it, and the other two wait in `get()` forever. The `TaskGroup` cannot exit while they are running.
>
> Use `if job is None:` and send one signal per worker:
>
> 
>
```python
for _ in range(4):
    await queue.put(None)
```
>
> **Order is not guaranteed.** `out` is filled as jobs finish. To keep input order, queue `(index, job)` pairs and store each result under its index.

### Novel Transfer Challenge

> [!question] The greenhouse sensors  
> A greenhouse controller must read 200 soil sensors. The vendor library provides one **synchronous** function:
>
> `read_sensor(sensor_id, timeout=None)`
>
> It raises `TimeoutError` if its own time limit passes. The sensor hub allows **at most 5 reads at once**. Dead sensors can hang for 30 seconds, but each read should give up after 1 second. A dead sensor should be recorded as `None` without stopping the rest.
>
> A teammate proposes this inside a 5-permit semaphore:
>
> 
>
```python
async with asyncio.timeout(1):
    value = await asyncio.to_thread(read_sensor, sensor_id)
```
>
> 1. What is wrong with the proposal?
> 2. Write a better `read_all(sensor_ids)`.
> 3. If all 200 sensors are dead, about how long should your version take?
> 4. How would you test the 5-read limit without real hardware?

> [!check]- Answer & Why  
> **1. The timeout stops the waiting, not the thread.** After 1 second the coroutine gives up and releases its permit, but `read_sensor` keeps running. New reads then start while old ones still occupy the hub, so the limit of 5 can be broken. Stuck threads can also fill the thread pool.
>
> **2.** Use the library's own timeout, so the blocking call itself ends:
>
> 
>
```python
import asyncio

async def read_all(sensor_ids):
    slots = asyncio.Semaphore(5)

    async def one(sensor_id):
        async with slots:
            try:
                value = await asyncio.to_thread(
                    read_sensor, sensor_id, timeout=1
                )
            except TimeoutError:
                value = None
            return sensor_id, value

    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(one(s)) for s in sensor_ids]
    return [t.result() for t in tasks]
```
>
> In normal running, the permit is now held until the read really ends. Cancelling `read_all` from outside would still not stop reads already running in threads.
>
> **3. About 40 seconds**, plus a little overhead: 200 reads ÷ 5 at a time = 40 rounds of 1 second.
>
> **4.** Pass the read function into `read_all` so a test can supply a fake. The fake counts active calls and records the peak, using a `threading.Lock` because it runs in several threads. Have it stay busy briefly so calls overlap, use more than 5 sensors, and assert `peak == 5`. Then raise the semaphore to 6 and confirm that the test fails.
>
> **The transferable idea:** a concurrency limit is only real if the permit is held for as long as the underlying work is running.
