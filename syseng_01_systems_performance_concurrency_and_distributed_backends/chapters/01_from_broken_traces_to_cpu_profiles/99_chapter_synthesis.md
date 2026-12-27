## Chapter 1 Synthesis: From Broken Traces to CPU Profiles

This chapter teaches one loop: **see a symptom, reproduce it honestly, find the limiting resource, look in the right place, change one thing, and check your prediction.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Symptom: slow, stalled or growing"] --> B["Reproduce with a fixed schedule (latency = done - due)"]
    B --> C["Triage each resource: utilization, saturation, errors"]
    C --> D["Write a hypothesis and what would disprove it"]
    D --> E{"Is the time spent running or waiting?"}
    E -->|Running| F["On-CPU flamegraph"]
    E -->|Waiting| G["Off-CPU profile"]
    E -->|Waiting with no thread| H["Request timestamps"]
    F --> I["Hot path: a wide share of CPU samples"]
    G --> J["Wait stack, then ask what the holder is doing"]
    H --> K["Queue delay before any thread picks up the work"]
    I --> L["Bound the gain: Amdahl limit and c/D ceiling"]
    J --> L
    K --> L
    L --> M["Change one thing"]
    M --> N["Rerun the same load and check every prediction"]
    N -->|A prediction failed| D
    N -->|All held| O["Claim supported, now look for the next limit"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Symptom** vs **root cause** | Describing what you observed | Naming the flaw that allows the damage | You patch the warning sign and the flaw stays |
| **Closed-loop** vs **open-loop** load | Real users wait for a reply before sending again | Requests arrive regardless of server speed | A closed loop hides most of a stall from p99 |
| **Utilization** vs **saturation** | Asking how busy a resource is | Asking whether work is waiting for it | A moderate average hides a line during bursts |
| **On-CPU** vs **off-CPU** profile | Threads are running | Threads are blocked or waiting to run | A healthy-looking CPU graph "clears" a stalled service |
| **Wait stack** vs **holder stack** | Finding who is waiting | Finding who causes the wait | You tune the victim |
| **c/D ceiling** vs **Amdahl limit** | Bounding completed requests per second | Bounding speedup from improving one part | You promise throughput from a latency calculation |
| **Sample share** vs **CPU per request** | Finding where CPU time goes within one run | Comparing cost before and after a change | A shrinking total looks like a regression elsewhere |
| **More workers** vs **shorter hold time** | Work can proceed in parallel and workers are the limit | One lock serializes the path | Extra threads only lengthen the line |
| **TCP acknowledgment** vs **application OK** | Knowing the peer's TCP stack received bytes | Knowing what the application reports it did | You treat received bytes as handled or durable work |

### Interleaved Practice Set

> [!question] 1. The one-second freeze  
> A service normally replies in 10 ms. Your load tool has 10 clients, and each sends its next request only after the last reply, giving about 1,000 requests per second. During a 60-second run, the server freezes completely for 1 second.
>
> 1. Roughly what p99 does the tool report?
> 2. If 1,000 requests per second instead arrived on a fixed schedule, roughly what would p99 be? Assume the backlog clears almost instantly after the freeze.

> [!check]- Answer & Why  
> **1. About 10 ms.** Only the 10 in-flight requests see the freeze. The run has about 59,010 samples, so the slow ones are about 0.017%, far below the 1% that would move p99. The maximum is about 1 s.
>
> **2. About 400 ms.** There are 60,000 requests, so the slowest 1% is 600 requests. About 1,000 requests fall due during the freeze, waiting between nearly 0 and 1,000 ms. The 600 slowest of those waited more than about 400 ms.
>
> **Why:** the server behaved the same way both times. The closed loop stopped sending exactly when there was something bad to measure.

> [!question] 2. Eight idle cores  
> An 8-core service handles each request with 2 ms of CPU work outside any lock. It then takes a global lock and holds it during a 5 ms blocking disk write. Offered load is 300 requests per second, with plenty of worker threads.
>
> 1. What is the throughput ceiling?
> 2. About how many cores are busy at that ceiling?
> 3. Which profile do you take first, and what do you expect to see?
> 4. A teammate proposes doubling the workers. What do you predict?

> [!check]- Answer & Why  
> **1. About 200 requests per second.** The lock has $c = 1$ and $D = 0.005$ s, so $c/D = 200$. The CPU ceiling is $8/0.002 = 4{,}000$. The smaller one limits.
>
> **2. About 0.4 cores**, which is $200 \times 0.002$. That is 5% of the machine. The line at the lock grows by about 100 requests per second.
>
> **3. Off-CPU.** Expect wide lock-wait stacks, plus a holder blocked in the disk write.
>
> **4. No increase in completed rate.** More threads join the same line. If throughput rose materially, the lock hypothesis would be wrong.
>
> **Caution:** moving the write outside the lock changes ordering. Check correctness first, and never reply OK before the data is durable. The disk may then become the next limit.

> [!question] 3. The narrower frame  
> Before a change, a profile has 1,000 samples, with 600 in `serialize`. After it, under the same load, duration and sampling rate, with the same completed requests, there are 600 samples, with 200 in `serialize`.
>
> Each request originally took 50 ms of wall time, including 3 ms of CPU in `serialize`, with no overlapping work. Your teammate predicted that p99 would drop by half. What can you claim?

> [!check]- Answer & Why  
> **The CPU claim holds.** The `serialize` share fell from 60% to 33%, but its samples fell from 600 to 200, so it became about 3 times cheaper. Total CPU per request fell 40%.
>
> **The latency claim was never plausible.** `serialize` went from 3 ms to about 1 ms, so a typical 50 ms request becomes about 48 ms. The improved fraction is $f = 3/50 = 0.06$, which limits speedup for that request to $1/0.94 \approx 1.06$.
>
> **p99 must be measured.** The 50 ms figure describes one request, not necessarily the slow tail. If p99 did not halve, report that prediction as failed.

> [!question] 4. The fast OK  
> A service puts each 20 KB job into an unlimited in-memory queue and immediately replies OK. Jobs arrive at 500 per second. A worker stores 400 per second to disk. About 2 GB of memory is free.
>
> When does memory run out, what are the two separate flaws, and what would you change? Count only job data and use decimal units.

> [!check]- Answer & Why  
> **About 1,000 seconds (roughly 17 minutes).** The backlog grows by 100 jobs per second, which is 2 MB per second. Swapping may slow the worker sooner and make this worse.
>
> **Flaw 1: no queue limit.** Bound the queue, then block or reject when it is full. This controls memory but does not raise the 400 per second capacity.
>
> **Flaw 2: OK before durable storage.** A crash can lose acknowledged jobs. Reply OK only after the job is durably stored. A bounded queue alone does not fix this.

### Novel Transfer Challenge

> [!question] The once-a-second digest  
> A chat notification server runs as one Node.js process, with one JavaScript thread, on an 8-core machine.
>
> - Ordinary requests arrive at 1,000 per second. Each uses 0.2 ms of JavaScript CPU, then `await`s a 10 ms database call that does not block.
> - Once per second, a digest task compresses a large payload **synchronously** on the JavaScript thread, taking 200 ms.
> - Machine CPU reads about 5%. The team's load tool uses one client that waits for each reply, and it reports a good p99.
>
> A teammate says, "CPU is idle and we already use async/await, so the database must be the problem."
>
> 1. Explain the 5% CPU reading.
> 2. Estimate p50 and p99 for ordinary requests under a fixed arrival schedule.
> 3. What evidence would you collect?
> 4. Propose one change, a prediction, and a result that would disprove your explanation.

> [!check]- Answer & Why  
> **1. Average CPU hides a blocked thread.** Each second holds 200 ms of ordinary JavaScript and 200 ms of compression. That is 40% of one core, or 5% of eight. During each 200 ms block, the one thread that matters is fully busy.
>
> **2. p50 is about 10 ms; p99 is about 200 ms.** At least 20% of requests arrive during a block and wait for it to end. The slowest 1% are those arriving near its start.
>
> **3. Evidence:**
>
> - An open-loop test timing **done − due**.
> - An on-CPU flamegraph under that load, with Node's symbol map enabled. Expect compression to be about half of the process's JavaScript CPU samples.
> - Event loop delay measurements and request timestamps, to see whether delays line up with each digest.
>
> Callbacks waiting for the loop have no thread of their own, so neither thread profile shows each request's wait.
>
> **4. Change:** move compression to a worker thread.
>
> **Prediction:** with the same load, p99 falls from about 200 ms to near the ordinary 10 ms range. Compression CPU stays about the same, because it moved and did not get cheaper.
>
> **Disproof:** the 200 ms tail remains even though event loop stalls have disappeared. Then compression was not the whole explanation, so break down the slow requests again.
>
> **Why the teammate is wrong:** `await` helps when the awaited operation yields. It does not make synchronous computation yield. Speeding up the database would shorten p50 but leave most of the 200 ms stall.
