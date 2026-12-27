---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Unbounded Queue Growth] A service receives 1,200 items/s and can finish 1,000/s. Each unfinished item holds 10 KB, and 1.2 GB is free. About how long until memory is exhausted?
A: About 600 s (10 minutes), since it grows at $200 \times 10$ KB $= 2$ MB/s.
Extra: Memory grows at $b(\lambda-\mu)$; this assumes decimal units, steady rates and no other memory growth.

---

Q: [Ch05 / Backlog Drain] After a spike, 30,000 items are queued. Arrivals fall to 900/s and workers finish 1,000/s. How long does draining take?
A: 300 s.
Extra: Only the surplus capacity, $\mu-\lambda = 100$/s, removes old backlog.

---

Q: [Ch05 / Queue Capacity] Why does enlarging a queue not fix sustained overload?
A: It leaves the drain rate unchanged, so it only delays the limit and permits longer waits.
Extra: While $\lambda > \mu$, any finite queue eventually fills.

---

Q: [Ch05 / Little's Law / Application] A service sustains 500 requests/s with a mean time in the system of 200 ms. How many requests are inside on average?
A: 100.
Extra: $L = \lambda W = 500 \times 0.2$, with the same box and time units for all three.

---

Q: [Ch05 / Little's Law / Worker Ceiling] With 20 workers, mean service time rises from 50 ms to 80 ms. What happens to maximum throughput?
A: It falls from 400/s to 250/s.
Extra: At saturation all 20 workers are busy, so $\lambda_{max} = 20 / W_{service}$.

---

Q: [Ch05 / Little's Law / Boundary] Why can't you multiply arrival rate by p99 latency to get the average number of in-flight requests?
A: Little's Law relates time averages and means, not percentiles.
Extra: The p99 says nothing by itself about the total request time accumulated in the box.

---

Q: [Ch05 / Latency Cliff / Causal] Why does the same temporary backlog take much longer to clear at 99% utilization than at 90%?
A: Spare capacity falls from 10% to 1%, so draining takes 10 times as long.
Extra: For $B$ seconds of work, drain time is $B/(1-\rho)$ at average load; for $B$ items, use $B/(\mu-\lambda)$.

---

Q: [Ch05 / Latency Cliff / Burstiness] At 90% utilization with fixed service time, why can evenly spaced arrivals avoid queueing while random arrivals do not?
A: Even spacing lets each item finish before the next arrives; random arrivals bunch up.
Extra: Average load below capacity does not rule out temporary overload.

---

Q: [Ch05 / Latency Cliff / Transfer] With random arrivals and fixed 10 ms service on one server, average queue wait is 45 ms at 90% load. What happens at 99%?
A: It rises to 495 ms, 11 times as long, for 10% more throughput.
Extra: For this M/D/1 model, $W_q = \rho s / (2(1-\rho))$.

---

Q: [Ch05 / Serial Bottleneck] Throughput stays flat as threads increase, and threads pile up on one lock. Why won't still more threads help?
A: They lengthen the line without increasing the lock's service capacity.
Extra: Shorten the critical section or split the serial resource.

---

Q: [Ch05 / Condition Variables / Why] Why must a condition-variable wait sit inside a `while` loop rather than an `if`?
A: The predicate may be false when the thread resumes, so it must be tested again.
Extra: Another thread may consume the change first, and spurious wakeups are allowed by common APIs such as POSIX.

---

Q: [Ch05 / Condition Variables / Missed Signal] A signal fires before the consumer starts waiting. Why does a correct predicate loop still make progress?
A: The consumer checks the shared state under the mutex, sees the item and never waits.
Extra: Condition signals are not stored; the protected data is what records the event.

---

Q: [Ch05 / Bounded Queue / One Condition Variable] Producers and consumers share one condition variable and use `signal`. How can every thread end up asleep?
A: A wakeup goes to a thread of the wrong kind, which finds it cannot proceed and sleeps again.
Extra: Use separate `not_full` and `not_empty` condition variables, or `broadcast`.

---

Q: [Ch05 / Signal vs Broadcast] When waiters need different amounts of a resource, why can `signal` be insufficient after some is freed?
A: It may wake a waiter whose need is still unmet while another that could proceed stays asleep.
Extra: `broadcast` lets every waiter re-test, at the cost of extra wakeups.

---

Q: [Ch05 / Full-Queue Policy / Disposable Data] A live dashboard needs only the newest sensor reading, and its queue is full. Block, reject or drop?
A: Drop the oldest reading and keep the new one.
Extra: Count drops; this policy is wrong if every reading must be retained.

---

Q: [Ch05 / Full-Queue Policy / Required Data] A queue is full, the request cannot be discarded, and the caller cannot safely wait. What should admission do?
A: Reject explicitly before changing any state.
Extra: The caller learns that the work was not accepted and can decide what to do.

---

Q: [Ch05 / Blocking Boundary] Why is it dangerous to block on a full queue while holding an unrelated lock?
A: Work that only needs that lock also stalls, spreading the slowdown.
Extra: If the consumer needs the same lock to make room, the program deadlocks.

---

Q: [Ch05 / Queue Sizing] A FIFO queue holds at most 200 items, 4 workers serve it, and each service takes at most 10 ms. What is the queue-wait bound?
A: 500 ms.
Extra: $\lceil 200/4 \rceil \times 10$ ms; the item's own service time is additional.

---

Q: [Ch05 / Backpressure / TCP] How can a slow application consumer eventually stop a remote TCP sender?
A: The application stops reading, the receive window closes, and the sender's writes stop making progress once its send buffer fills.
Extra: Blocking sockets block; nonblocking sockets report that they would block.

---

Q: [Ch05 / Backpressure / Weak Link] Why can TCP flow control fail to protect a server that reads into an unbounded list?
A: Reading keeps freeing receive-buffer space, so the sender continues while application memory grows.
Extra: TCP sees bytes leave its buffer, not whether the application has processed them.

---

Q: [Ch05 / Backpressure / ACK vs Completion] What does a TCP acknowledgment establish, compared with an application-level completion reply?
A: TCP says the receiving TCP stack has the bytes; a completion reply can say the application processed them.
Extra: Neither implies crash safety unless the application's reply promises durable storage.

---

Q: [Ch05 / Deadlines / Queue Depth] A FIFO service completes 1,000 requests/s and clients wait at most 200 ms. Above roughly what depth will new requests miss the deadline?
A: About 200 requests.
Extra: $\mu D = 1000 \times 0.2$; service and network time reduce the usable depth.

---

Q: [Ch05 / Retry Storm / Causal] Why can overload persist after the original spike has ended?
A: Delays cause timeouts and retries, which keep effective arrivals above capacity and create more delay.
Extra: Abandoned work still consuming capacity strengthens the loop.

---

Q: [Ch05 / Timeout Boundary] A client times out on a payment request. Why is an immediate blind retry unsafe?
A: The first attempt may have succeeded or may still be running.
Extra: Make the operation safe to repeat, for example with a server-enforced idempotency key.

---

Q: [Ch05 / Expiry vs Retry Budget] Under overload, what does deadline expiry reduce that a retry budget does not directly reduce?
A: Capacity wasted on queued work that can no longer finish in time.
Extra: A retry budget limits extra arrivals; expiry protects goodput from dead work.

---

Q: [Ch05 / Backoff vs Budget] Why is jittered backoff alone not enough to limit retry load?
A: It spreads retries over time but does not by itself cap their total.
Extra: A retry budget caps volume, though separate client budgets can still add up to a large burst.

---

Q: [Ch05 / Adaptive Limit / Application] A service completes 1,000 requests/s, has 20 ms unqueued latency and allows 5 ms of queueing delay. What is the highest acceptable concurrency limit?
A: 25.
Extra: $R(W_0+T) = 1000 \times 0.025$; the value moves when capacity or baseline latency changes.

---

Q: [Ch05 / AIMD / Limit Reached] Why should an adaptive limiter raise its limit only if the current limit was actually reached?
A: Good latency at lower concurrency is no evidence that a higher limit is safe.
Extra: Otherwise quiet periods can inflate the limit and admit a damaging burst later.

---

Q: [Ch05 / AIMD / Decision Window] Why should one window of slow replies cause at most one multiplicative cut?
A: The replies may all reflect the same queue, so repeated cuts punish one event many times.
Extra: Requests admitted before a cut can keep reporting high latency after it.

---

Q: [Ch05 / Adaptive Limit / Stale Baseline] Unqueued latency permanently rises, and the limiter falls to its minimum and stays there. What should you suspect?
A: A stale baseline is making normal service time look like queueing delay.
Extra: Slowness not caused by your own concurrency can produce the same symptom.

---

Q: [Ch05 / Adaptive Limit / Failures] Why can ignoring fast failures push an adaptive limit upward during an outage?
A: The limiter sees only healthy-looking latency and misses the overload evidence.
Extra: Feed overload failures into the decision, and release each acquired slot exactly once.

---

Q: [Ch05 / Adaptive Limit / Shrinking] A limiter cuts its limit from 40 to 20 while 35 requests are in flight. What should happen next?
A: Admit nothing new until in-flight work is below 20.
Extra: Temporarily having `in_flight > limit` is expected and need not cancel running work.

---

Q: [Ch05 / Overload / Little's Law Boundary] Offered load is 3,000/s, but a full queue of 500 drains at 1,000/s. Which rate converts its depth into waiting time, and what is the wait?
A: The drain rate, giving about 500 ms.
Extra: $W = L/\lambda$ uses the rate entering that queue, which while full matches departures, not rejected offered load.

---

Q: [Ch05 / Overload Defense / Recovery] Why is surviving a 3x spike without an OOM insufficient to pass an overload test?
A: The service may still produce little goodput after normal load returns.
Extra: Include client retries in the test and require timely completions to recover.
