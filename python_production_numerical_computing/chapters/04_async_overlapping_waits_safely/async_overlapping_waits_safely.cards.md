---
deck: Learning::python_production_numerical_computing
tags: [weave, ch04]
status: draft
---

Q: [Async / Waiting vs Computing] Why can three independent network waits overlap on one core, while three pure-Python calculations cannot?
A: Waiting leaves the core free, but each calculation occupies it.
Extra: Async recovers time lost to waiting; it does not add computing capacity.

---

Q: [Async / Waiting vs Computing] One core has 100 requests awaiting replies. Is this concurrency or parallel execution of those requests?
A: Concurrency. All are in progress, but the core is not executing 100 of them at once.
Extra: Concurrency is about overlapping periods; parallelism is about the same instant.

---

Q: [Async / Waiting vs Computing] You must fetch a user, then use the returned account ID to fetch invoices. Can async overlap these two requests?
A: No. The second cannot start until the first returns its ID.
Extra: The chain may still overlap with other, independent chains.

---

Q: [Async / Coroutines] In running async code, `job = fetch()` calls an `async def` function. How much of its body has run?
A: None. The call only creates a coroutine object.
Extra: The body runs when the coroutine is awaited or driven by a task.

---

Q: [Async / Coroutines] How does `await fetch()` differ from `asyncio.create_task(fetch())` for the caller's next line?
A: `await` reaches the next line only after `fetch` finishes; `create_task` continues at once.
Extra: While the caller is paused at an `await`, other scheduled tasks can still run.

---

Q: [Async / Tasks] `t = asyncio.create_task(fetch())` is followed by `time.sleep(2)`. Has `fetch` started during the sleep?
A: No. It is scheduled, but the current task has not given up the loop.
Extra: This assumes the default task factory; an eager factory starts tasks immediately.

---

Q: [Async / Tasks] A loop creates one task per URL and awaits it in the same iteration. Why is the total time still the sum of the waits?
A: Each task finishes before the next one is created.
Extra: Create all the tasks first, then collect their results.

---

Q: [Async / Tasks] `gather(slow(), fast())` finishes `fast` first. Whose result is at index 0?
A: `slow`'s result.
Extra: `gather` orders results by input position, not completion time.

---

Q: [Async / Structured Concurrency] One child raises an ordinary exception. How does the fate of its siblings differ between default `gather` and `TaskGroup`?
A: `gather` leaves them running; `TaskGroup` cancels the unfinished ones.
Extra: A `TaskGroup` also waits for them to finish cancelling before the block exits.

---

Q: [Async / Structured Concurrency] A `TaskGroup` child raises `FetchError`. Why does `except FetchError` around the group miss it?
A: The group raises an `ExceptionGroup` containing it; use `except* FetchError`.
Extra: This applies even when only one child failed.

---

Q: [Async / Blocked Loop] Why does `time.sleep(1)` inside one coroutine delay unrelated tasks, while `await asyncio.sleep(1)` does not?
A: `time.sleep` holds the loop's thread; `asyncio.sleep` pauses the task and frees the loop.
Extra: Scheduling is cooperative, so the loop cannot forcibly take control back.

---

Q: [Async / Blocked Loop] A coroutine contains `await helper()`, but nothing inside `helper` ever actually pauses. Can another task run during that call?
A: No. `await` alone does not guarantee a switch to the event loop.
Extra: A switch needs a real pause somewhere down the await chain.

---

Q: [Async / Blocked Loop] An async service must call a synchronous, blocking file-reading function. How do you keep the loop responsive?
A: `await asyncio.to_thread(read_file, path)`.
Extra: Pass the function and its arguments; do not call the function first.

---

Q: [Async / Blocked Loop] On standard GIL-enabled CPython, what does moving a pure-Python calculation to `to_thread` improve: responsiveness or calculation throughput?
A: Responsiveness only.
Extra: Threads still contend for the GIL; some native extensions and free-threaded builds behave differently.

---

Q: [Async / Blocked Loop] A batch finishes quickly overall. Why does this not prove that none of its coroutines blocks the loop?
A: A brief or partly hidden blocking call can stall tasks without making the total look unusual.
Extra: Test responsiveness directly, for example by checking that a heartbeat task keeps ticking.

---

Q: [Async / Cancellation] A block under `asyncio.timeout(1)` only calls `time.sleep(3)`. Does the timeout interrupt it or raise `TimeoutError`?
A: Neither. The sleep runs for 3 seconds and the block exits without that error.
Extra: The loop never gets a chance to deliver the cancellation.

---

Q: [Async / Cancellation] Where should `except TimeoutError` go relative to `async with asyncio.timeout(2)`?
A: Outside the `async with` block.
Extra: Inside, you see cancellation; the context manager converts it to `TimeoutError` on exit.

---

Q: [Async / Cancellation] A task catches `CancelledError` to log a message. What must it do after logging?
A: Re-raise the exception.
Extra: Swallowing it can break the behavior of timeouts and task groups.

---

Q: [Async / Cancellation] A connection must be closed after success, failure, or cancellation. Where should the cleanup go?
A: In `finally`, or in a context manager that closes it.
Extra: Code placed only after an `await` is skipped if that `await` raises.

---

Q: [Async / Failure] In a `TaskGroup`, one slow item may time out but the others must continue. Where do the timeout and its handler belong?
A: Inside each child task.
Extra: Turning the expected failure into a returned value stops it from cancelling siblings.

---

Q: [Async / Bounded Concurrency] Each job runs `async with asyncio.Semaphore(5)`. Why can 100 jobs still be in flight at once?
A: Every job creates its own semaphore. They must share one.
Extra: A limit only works across jobs that draw from the same permits.

---

Q: [Async / Bounded Concurrency] Six independent 1-second requests share `Semaphore(2)`. About how long does the batch take?
A: About 3 seconds.
Extra: They proceed in three waves of two, ignoring overhead.

---

Q: [Async / Backpressure] For an endless job stream, why is a worker pool with a bounded queue safer than one semaphore-limited task per job?
A: It bounds waiting work as well as active work; a semaphore alone still lets tasks pile up.
Extra: `await queue.put(job)` pauses the producer when the queue is full.

---

Q: [Async / Backpressure] A worker sees that the queue is empty. Why is that not a safe reason to exit?
A: The producer may still add more jobs.
Extra: Use a defined stop signal, one for each worker.

---

Q: [Async / Backpressure] `None` is the queue's stop signal and `0` is a valid job. Why is `if not job: break` wrong?
A: It also stops on `0`. Use `if job is None`.
Extra: Test for the signal's identity, not its truthiness.

---

Q: [Async / Async Iteration] Does `async for page in pages():` by itself process several pages concurrently?
A: No. It handles one item at a time, allowing other tasks to run while waiting.
Extra: Overlapping page processing needs separate tasks or workers.

---

Q: [Async / Testing] Why can `assert fetch_ok()` pass even though the async function `fetch_ok` would return `False`?
A: The assertion checks the unawaited coroutine object, which is truthy.
Extra: Use `assert await fetch_ok()` inside a test that actually runs async code.

---

Q: [Async / Testing] How do you test both that a limit of 3 is respected and that its capacity is used?
A: Submit more than 3 overlapping jobs and assert that peak in-flight is exactly 3.
Extra: `peak <= 3` alone would also pass for fully sequential code.

---

Q: [Async / Testing] An ingester must return results in input order, although fetches finish out of order. What should it collect from?
A: The task list created in input order.
Extra: Script a fake to finish out of order so the test can detect a violation.

---

Q: [Async / Testing] Your concurrency test passes once. How do you check that it can detect a broken limiter?
A: Deliberately remove the limit and confirm that the test fails.
Extra: A test that survives the sabotage is not checking the property.

---

Q: [Async / Ingester Boundary] A timed-out fetch is running through `to_thread`. Why can actual fetches now exceed the semaphore limit?
A: The await is cancelled and the permit released, but the worker thread keeps running.
Extra: The in-flight guarantee holds for sources that really stop when cancelled.
