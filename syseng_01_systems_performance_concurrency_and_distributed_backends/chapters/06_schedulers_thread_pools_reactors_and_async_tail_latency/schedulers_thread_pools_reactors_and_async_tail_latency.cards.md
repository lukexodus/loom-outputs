---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Event Loop] Why can one long handler raise latency for requests that need almost no work?
A: The loop cannot take their events until the long handler returns, so they inherit its duration as waiting time.
Extra: This is head-of-line blocking under run-to-completion scheduling.

---

Q: [Ch06 / Event Loop] A handler timer reports 2 ms, but the client sees 80 ms. What can the timer be missing?
A: Time spent waiting before the handler started.
Extra: Latency includes waiting and own work, and a timer started inside the handler sees only the latter (network delay is another possible gap).

---

Q: [Ch06 / Event Loop] Average loop utilization is 50%. Why can a long queue still form?
A: Utilization averages over time, while arrivals that cluster or land behind a long handler pile up during that interval.
Extra: Idle time later cannot undo the waiting that already happened.

---

Q: [Ch06 / Event Loop] For other ready requests, how does an on-CPU handler differ from one blocked in a syscall on the loop thread?
A: Not in availability: both keep the loop from running any other handler.
Extra: The distinction matters for diagnosis and for the choice of fix.

---

Q: [Ch06 / Thread Pool] Why can a larger share of blocking time justify more workers than cores?
A: A blocked worker is not using a core, so other workers can run on it.
Extra: The benefit ends when CPU, a lock or a downstream limit becomes the constraint.

---

Q: [Ch06 / Thread Pool] λ = 200 req/s, mean hold time S = 50 ms, target worker utilization 0.8. What is the load-based pool estimate?
A: N = 200 × 0.05 / 0.8 = 12.5, so start with 13 workers.
Extra: Averages give a starting hypothesis; a thread-count sweep under load tests it.

---

Q: [Ch06 / Thread Pool] The load-based estimate is 5 workers, but the CPU-based estimate at target utilization is 2.8. What does the mismatch tell you?
A: CPU is the binding constraint, so the offered load will not fit within the CPU target just by adding threads.
Extra: Reduce CPU work per request, add cores or lower the admitted load.

---

Q: [Ch06 / Thread Pool] A pool has 8 workers, each request holds one for 100 ms, and 100 req/s arrive. What happens even if CPU is mostly idle?
A: Capacity is only 80 req/s, so the queue grows until it is full and requests are rejected.
Extra: Workers, not cores, are the exhausted resource.

---

Q: [Ch06 / Thread Pool] Why must queue wait be excluded from the service time S used for pool sizing?
A: Queue wait is time without a worker, so including it inflates the estimated worker demand.
Extra: It also depends on the current pool size, which is the value you are trying to choose.

---

Q: [Ch06 / Thread Pool] Every request holds one global lock for 5 ms. What throughput ceiling remains after doubling the pool?
A: At most 200 req/s.
Extra: Serialized time limits throughput to 1 / 0.005 s regardless of thread count.

---

Q: [Ch06 / Thread Pool] Why can slow tasks in a shared pool hurt fast tasks that use different code and data?
A: They occupy the workers, so fast tasks wait in the queue for one.
Extra: Separate bounded pools isolate the worker supply, though CPU and downstream resources may still be shared.

---

Q: [Ch06 / epoll] What is the difference between an `epoll` readiness event and the result of the following `read`?
A: The event is a reason to try; the call's return value says what actually happened.
Extra: Keep the socket non-blocking so a stale or misleading readiness report cannot stall the loop.

---

Q: [Ch06 / epoll] On a non-blocking TCP socket with a nonzero read size, how does `read` returning 0 differ from -1 with `EAGAIN`?
A: 0 means end of stream; `EAGAIN` means no data is available now and the connection should be kept.
Extra: End of stream means the peer will send no more, though you may still have output to send.

---

Q: [Ch06 / epoll] An edge-triggered server stops partway through input the client has fully sent. What is the likely bug?
A: It did not drain the socket until `EAGAIN` before waiting again.
Extra: Data already buffered is not guaranteed to produce another edge.

---

Q: [Ch06 / epoll] With level-triggered `epoll`, why can leaving `EPOLLOUT` enabled on idle connections burn 100% CPU?
A: A writable socket stays ready, so `epoll_wait` keeps returning with nothing to do.
Extra: Watch for writability only while unsent output exists.

---

Q: [Ch06 / epoll] Why does moving to `epoll` not fix a loop that stalls while reading a large regular file?
A: `epoll` provides no readiness-based non-blocking I/O for regular files.
Extra: `epoll_ctl` rejects them with `EPERM`; use an offload pool or an asynchronous file I/O interface.

---

Q: [Ch06 / Reactor] One `recv` returns half a message. Where must that half live until the next event?
A: In the connection's own input buffer.
Extra: A handler-local buffer is gone on return, and TCP preserves no message boundaries.

---

Q: [Ch06 / Reactor] A non-blocking `send` accepts 3,000 of 10,000 bytes. What must the server do with the rest?
A: Keep the 7,000-byte tail in connection output state and resume when the socket is writable.
Extra: Dropping it truncates the reply; spinning on `send` stalls the loop.

---

Q: [Ch06 / Reactor] Why can a frame limit larger than the input buffer leave a connection permanently stuck?
A: The buffer fills before the frame is complete, so nothing can be consumed and nothing more can be read.
Extra: The largest frame must fit an empty buffer or be processed in pieces.

---

Q: [Ch06 / Reactor] When should the server stop watching a connection for input?
A: When it has no room to store more input.
Extra: This applies backpressure and avoids repeated events that cannot be acted on.

---

Q: [Ch06 / Reactor] Output space frees up while complete requests already sit in the input buffer. Why is waiting for `EPOLLIN` wrong?
A: `epoll` cannot see user-space buffers, so no new event may ever arrive for those requests.
Extra: The code that frees space must resume the pending work itself or schedule it.

---

Q: [Ch06 / Reactor] Each connection may buffer 64 KiB in and 256 KiB out, with 10,000 connections. What buffer memory must you budget?
A: 320 KiB × 10,000, about 3.05 GiB.
Extra: This excludes kernel socket buffers and other per-connection or process memory.

---

Q: [Ch06 / Reactor] Why does a successful `send` not justify telling the user an operation completed remotely?
A: It shows the local kernel accepted bytes, not that the peer processed them.
Extra: Proof of processing needs an application-level reply.

---

Q: [Ch06 / Async] Why must values needed after a suspension be saved in task state?
A: The function returns to the loop at that point, and its ordinary stack frame does not survive for later resumption.
Extra: More suspended tasks or larger saved state means more memory.

---

Q: [Ch06 / Async] A handler checks that stock is available, awaits, then reserves it. Why can this fail on a single thread?
A: Other tasks can run during the suspension and change the stock.
Extra: Recheck after resuming or make the check and reservation atomic.

---

Q: [Ch06 / Async] In Node.js, why does `await Promise.resolve()` inside a long loop fail to let pending socket callbacks run?
A: It queues a microtask, and microtasks drain before the event loop moves on to I/O callbacks.
Extra: Awaiting a `setImmediate`-based promise yields to the event loop.

---

Q: [Ch06 / Async] What is the difference between marking a function `async` and making its blocking call non-blocking?
A: `async` allows suspension at suspension points; an ordinary blocking call inside it still holds the thread.
Extra: The operation itself must be asynchronous or moved off the loop.

---

Q: [Ch06 / Diagnosis] A slow handler's wall time far exceeds its CPU time. What evidence should you collect next?
A: Syscall or off-CPU traces showing where it waits.
Extra: An on-CPU flamegraph samples running code and can miss blocked time, including the cause of the wait.

---

Q: [Ch06 / Diagnosis] A handler's wall time is close to its CPU time. What kind of problem and evidence does this suggest?
A: A compute burst; use CPU stack samples to locate it.
Extra: A low average CPU figure can hide short, long-enough bursts.

---

Q: [Ch06 / Diagnosis] A loop takes 400 req/s and stalls for 50 ms. About how many requests arrive during the stall?
A: About 20.
Extra: Arrivals are approximately λ × B, assuming the rate holds during the stall.

---

Q: [Ch06 / Diagnosis] You found a blocking call in the loop. Why is that not yet a completed diagnosis of the p99?
A: You must show it explains the size of the tail and that removing it changes the result.
Extra: A real defect can still be a minor contributor.

---

Q: [Ch06 / Offload] When is chunking a CPU task insufficient, even though each chunk is short?
A: When total CPU demand is near or above one core.
Extra: Chunking interleaves work on the same core but adds no capacity.

---

Q: [Ch06 / Offload] Loop lag becomes low after offloading, but requests remain slow. Where should you look first?
A: The offload pool's queue wait.
Extra: Offloading moves the queue, so it needs its own limit, full-queue action and measurement.

---

Q: [Ch06 / Offload] Why must a worker publish its result before signaling the loop?
A: Otherwise the loop can wake, find nothing, clear the signal and miss the result published afterward.
Extra: A stranded result waits until some unrelated or later wake-up.

---

Q: [Ch06 / Offload] Why should the loop clear the completion signal before draining completed results?
A: Clearing after draining can erase the signal for a result that arrived in between.
Extra: After clearing, drain everything because one wake-up can represent several completions.

---

Q: [Ch06 / Offload] A job finishes after its client disconnected and the connection slot was reused. What prevents a wrong-client reply?
A: Compare the job's connection generation with the slot's current generation.
Extra: A matching slot or file descriptor number does not prove it is the same connection.

---

Q: [Ch06 / Tail Latency] A route receives 2 random req/s and holds the loop 80 ms each time. Why can it threaten overall p99?
A: It holds the loop about 16% of the time, so far more than 1% of arrivals can be delayed.
Extra: Whether p99 misses its budget also depends on the delay size and other load, so load-test it.

---

Q: [Ch06 / Tail Latency] Why can a lower mean latency coexist with an unfixed tail?
A: Many fast requests can improve while the slowest ones stay just as slow.
Extra: Verify the target percentile directly.

---

Q: [Ch06 / Tail Latency] Why time a load-test request from when it was due instead of when it was actually sent?
A: A delayed generator would otherwise omit waiting that the intended request experienced.
Extra: This measurement error is called coordinated omission.

---

Q: [Ch06 / Tail Latency] Why must a p99 budget state the allowed rejection rate?
A: A server could otherwise meet the latency target by rejecting requests it cannot serve quickly.
Extra: The budget also needs a named route and load to be testable.
