## USE: Utilization, Saturation and Errors

### Advance Organizer

You can already describe what **users** experience: request rate, error ratio, and duration split by success and failure. These request-level measurements are often called RED (Rate, Errors, Duration). They tell you *that* requests are failing or slow, but not what inside the instance has run out.

This unit adds the second view. **USE** is a checklist, popularized by the performance engineer Brendan Gregg: for every **resource**, check **Utilization, Saturation and Errors**. A resource is anything with a limited amount that a request needs in order to make progress.

| View | Question it answers | Unit of observation |
| --- | --- | --- |
| RED | Are users being served well? | Requests |
| USE | Is something the requests need running out? | Resources |

Two refreshers:

- **Counters and gauges:** a gauge is a value right now, while a counter only accumulates (apart from restarts), so you turn two counter readings into a rate.
- **Bounded queue and backpressure:** when arrivals outpace service, a queue with a fixed size fills and then makes producers wait or rejects them.

> [!question] Entry Prediction  
> One instance of a checkout service shows CPU 22% busy and memory at 41% of its limit. At the same moment, 1 in 3 checkout requests fails with a timeout. Is this instance running out of something? Commit to yes or no, and name what you suspect.

> [!check]- Answer & Why  
> You cannot rule it out. Only two resources have been checked. In the trace below, the instance has completely run out of a third one, and neither CPU nor memory shows it.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the checkout trace

Two terms first:

- A **worker thread** is one line of execution inside the program. In this service, each thread handles one request at a time.
- A **database connection pool** is a fixed set of already-open database connections. A request borrows one, runs its query, and returns it. If none is free, the request waits.

This instance has 10 pooled connections, and requests arrive at 30 per second.

1. Normally each request holds a connection for 0.05 s. One connection can serve 20 requests per second, so ten can serve 200 per second. That is far above 30.
2. The database slows down, and each request now holds its connection for 0.5 s. One connection serves 2 per second, so ten serve **20 per second**.
3. Arrivals (30 per second) now exceed the pool's service rate (20 per second). Requests start waiting for a connection.
4. A request that has waited 2 s gives up. Once the line has built up, about 10 requests per second fail this way.
5. CPU stays low because a thread waiting for a connection does no computing.

Here is what the instance reports once this has settled:

| Resource | How full | Who is waiting | What failed |
| --- | --- | --- | --- |
| CPU (4 cores) | 22% busy | 0 tasks waiting for a core | none reported |
| Memory | 41% of limit | no stalls | 0 out-of-memory kills |
| Worker threads | 70 of 200 busy | 0 waiting for a thread | 0 rejected |
| **Connection pool** | **10 of 10 in use** | **60 waiting to borrow** | **600 borrow timeouts in 60 s** |

The 70 busy threads are the 10 holding a connection plus the 60 waiting for one. The timeout counter rose by 600 in 60 s, which is 10 per second. Against 30 arrivals per second, that is the 33% error ratio users see.

#### Representational: a counter with windows

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Four occupied service windows, a line of waiting customers, and one customer leaving without being served.](Attachments/ch03_it05_v1.jpg)
*Busy windows, the waiting line and the people who give up are three separate readings.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

The windows map to the pool's 10 connections, the line to the 60 waiting requests, and the person leaving to a borrow timeout. The analogy breaks in two places. A waiting request still holds *another* resource (its worker thread), and some resources, such as memory, have no orderly line.

#### Abstract: the invariant rule

> **For every resource with a limit, take three readings:**
>
> 1. **Utilization:** how much of its capacity is in use.
> 2. **Saturation:** how much work wants it and is being made to wait.
> 3. **Resource errors:** how many times it failed work that asked for it.

Utilization takes one of two forms. For resources made of slots or space (connections, threads, memory):

$$
U = \frac{\text{units in use}}{\text{units that exist}}
$$

For resources measured by busy time (CPU), take a counter of busy seconds across all cores:

$$
U_{\text{CPU}} = \frac{\Delta\,\text{busy seconds}}{\Delta t \times \text{number of cores}}
$$

For example, a counter that rises by 120 s over a 60 s window on 4 cores gives $120 / (60 \times 4) = 50\%$.

#### The instance as a set of resources

```mermaid
flowchart LR
    R["Incoming request"] --> W["Worker threads<br/>U: busy of total<br/>S: requests waiting for a thread<br/>E: rejected requests"]
    W --> C["CPU cores<br/>U: share of time busy<br/>S: tasks waiting for a core<br/>E: hardware faults, rarely visible"]
    W --> M["Memory<br/>U: used of limit<br/>S: time stalled for memory<br/>E: failed allocations, OOM kills"]
    W --> P["Connection pool<br/>U: in use of maximum<br/>S: callers waiting to borrow<br/>E: borrow timeouts"]
    W --> Q["Bounded job queue<br/>U: slots filled of capacity<br/>S: jobs or producers waiting<br/>E: rejected jobs"]
    P --> D[("Database: a separate system")]
```

An **allocation** is a program asking for more memory. An **OOM (out-of-memory) kill** is the operating system ending a process for exceeding what memory allows.

---

### First-Principles Mechanism & Misconceptions

#### Why three readings and not one

Each reading catches something the others miss.

- **Utilization** shows how close you are to the limit. It cannot show how much demand is beyond it, because it stops at 100%. A pool with 0 waiters and a pool with 60 waiters both read 10 of 10.
- **Saturation** shows the excess demand. It comes from arrivals outpacing service, the same mechanism that fills a queue.
- **Errors** show demand that was refused or abandoned. Work that gave up is no longer waiting, so it leaves the saturation reading.

Resource errors also differ from request errors. If a borrow times out and a retry then succeeds, the user sees success, but the pool's error counter still records the failure.

#### Where the numbers come from

- A **gauge** only shows the moment it is read. A pool that is full for 2 s between readings taken every 15 s can go unseen. A **counter** of "borrows that had to wait" or "borrows that timed out" keeps the evidence.
- A process killed for memory cannot reliably report its own death. The OOM kill count must be kept outside it, by the operating system or the platform that restarts it.
- Read resources **per instance**. One pool at 100% and four at 20% average to 36%, which hides the failing one.
- For CPU saturation, count tasks ready to run but waiting for a core. If the instance has a CPU cap, also count how often it is held back at that cap.
- For memory saturation, Linux can report time that tasks spent stalled waiting for memory (called *pressure stall information*).

#### Misconception: "CPU and memory are the only resources that can run out"

> [!question] Predict  
> In the checkout incident, you double the instance's CPU cores and memory. What happens to the 33% error ratio?

> [!check]- Answer & Why  
> **Refute:** expect essentially no change. The pool still has 10 connections, each still held for 0.5 s, so it still serves 20 requests per second against 30 arriving. CPU and memory were never what requests were waiting for.
>
> **Repair:** a resource is *anything with a limit that a request needs*. Many limits are numbers in a configuration file: pool size, thread count, queue capacity.

To list an instance's resources, follow one request and ask at each step: **"What must it get hold of, and how many are there?"**

Two boundaries apply. First, "the pool is full" does not mean "make the pool bigger". The trigger here is slow queries, and more connections could add load to an already struggling database. Second, USE tells you *which* resource is full, not *why*.

---

### Contrasting Cases

#### Worked example: a thumbnail service instance

This instance takes image-resizing jobs from its own queue. It has 4 cores, 8 worker threads, a queue holding 500 jobs, and 10 GiB of temporary disk space.

**Step 1: List what a job must get hold of.** A queue slot, a worker thread, CPU time, memory and temporary disk space. *Why:* each has a limit, so each can run out.

**Step 2: Turn counters into rates.** *Why:* a raw total does not say what is happening now. Over the last 60 s:

- CPU busy seconds went from 5,000 to 5,228, so $228 / (60 \times 4) = 95\%$.
- Rejected jobs went from 40 to 340, which is 5 per second.

**Step 3: Fill in all three readings for each resource.** *Why:* a blank cell shows you something you have not measured.

| Resource | Utilization | Saturation | Errors | Full? |
| --- | --- | --- | --- | --- |
| Job queue | 500 of 500 | 500 jobs waiting | 5 rejects per second | **Yes** |
| Worker threads | 8 of 8 | the queued jobs are waiting for them | 0 failures | **Yes** |
| CPU | 95% | 4 tasks waiting for a core | none reported | **Yes** |
| Memory | 55% | no stalls | 0 OOM kills | No |
| Temporary disk space | 30% | nothing waiting | 0 failed writes | No |

**Step 4: State the claim with its evidence.** "Queue, workers and CPU are full. The queue is rejecting 5 jobs per second, and 4 tasks are waiting for a core." *Why:* naming the reading lets someone else check or disprove the claim.

#### Faded example: a search service instance

> [!question] Complete steps 2 to 4  
> A search instance has 4 cores and 50 worker threads. Over the last 300 s:
>
> - CPU busy seconds: 9,000 → 9,180
> - Rejected requests (no thread available): 200 → 800
> - Right now: 50 of 50 threads busy, 30 requests waiting for a thread
> - Memory: 60% of limit, no stalls, 0 OOM kills
>
> Compute the two derived values, say which resource is full, and state your evidence.

> [!check]- Answer & Why
>
> - CPU utilization is $180 / (300 \times 4) = 15\%$.
> - Rejections are $600 / 300 = 2$ per second.
> - **Worker threads are full:** utilization is 50 of 50, saturation is 30 waiting requests, and errors are 2 rejections per second.
>
> CPU being at 15% does not contradict this. A thread counts as busy while it holds a request, even if it is only waiting for a reply from elsewhere. That waiting is a plausible hypothesis here, but these readings do not prove it.

#### Side by side: same-looking numbers, different situations

| Case | Readings | Verdict |
| --- | --- | --- |
| A. Nightly batch job | 4 tasks on 4 cores, CPU 100%, 0 waiting | Fully used, **not** saturated |
| B. Checkout pool | 10 of 10, 60 waiting, timeouts rising | Saturated, with errors |
| C. Memory-pressure OOM loop | memory 35% now, 5 OOM kills in 10 minutes | Errors reveal a problem the current gauge misses, because each restart empties memory |
| D. Small queue burst | 3 of 1,000 slots, draining, 0 rejects | Normal buffering |

**Non-examples.** These are useful measurements, but none is a USE reading on its own:

- "33% of requests failed" describes requests (RED), and does not name a resource.
- "300 requests per second" is demand, with no capacity to compare it against.
- "The database is slow" describes a separate system, not a limit inside this instance.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can two resources both read 100% utilization while only one is causing trouble? Which readings tell them apart?

> [!check]- Answer & Why  
> Utilization stops at 100%, so it cannot show demand beyond capacity. **Saturation** (work waiting) and **errors** (work refused or abandoned) tell the two apart. A fully busy CPU with nothing waiting is simply being used.

> [!question] 2. Discrimination  
> Label each as utilization, saturation, resource error, or none:  
> (a) 8 of 10 connections in use  
> (b) 12 callers waiting to borrow a connection  
> (c) 3 OOM kills in 10 minutes  
> (d) 4% of requests return an error  
> (e) 14 tasks ready to run but waiting for a core

> [!check]- Answer & Why
>
> - (a) **Utilization:** units in use out of units that exist.
> - (b) **Saturation:** work is waiting.
> - (c) **Resource error:** memory failed the work that needed it.
> - (d) **None:** this is a request error ratio. It could come from a bug or bad input with no resource running out.
> - (e) **Saturation:** the tasks want CPU and cannot have it yet.

> [!question] 3. Novel transfer  
> An invoice service instance writes each PDF to 5 GiB of temporary disk. It allows at most **4 calls at once** to a payment provider. It puts log events into an in-memory buffer of 10,000, which a background sender empties. A full buffer **drops** new events.
>
> (i) List the instance's resources.  
> (ii) Give U, S and E for the call limit and the log buffer.  
> (iii) The call limit reads 4 of 4, with 0 waiting and 0 timeouts. The buffer reads 10,000 of 10,000, and its dropped-events counter is rising. Which one is losing work?

> [!check]- Answer & Why  
> (i) CPU, memory, worker threads, temporary disk space, payment call slots and the log buffer.
>
> (ii)
>
| Resource | U | S | E |
| --- | --- | --- | --- |
| Call limit | calls in progress of 4 | requests waiting for a slot | waits that timed out |
| Log buffer | events held of 10,000 | events waiting to be sent | events dropped |
>
> (iii) **The log buffer.** It is full and discarding events, so events arrive faster than the sender removes them. The call limit is fully used but has no waiting or failures. Notice that the dropped events also mean your logs are now incomplete.

> [!question] 4. Spiral link: queues and backpressure  
> A bounded queue is full. Design A makes producers wait. Design B rejects new jobs. In which USE reading does the excess demand appear under each?

> [!check]- Answer & Why  
> Under A it appears as **saturation**, because producers are waiting. Under B it appears as **errors**, in the rejection counter. Utilization reads 100% in both, so you must know the full-queue behavior to know which reading to watch.

> [!question] 5. Spiral link: the OOM loop  
> In a memory-pressure OOM loop, you check the memory gauge and see 30%. Why is this not reassuring, and what would you check instead?

> [!check]- Answer & Why  
> The process may have just restarted. Memory climbs, the process is killed, and usage falls again, so one reading can land anywhere in that cycle. Check the **OOM kill counter kept outside the process**, and graph memory over time to see whether it repeatedly climbs and drops.

---

### Retention Anchors

**Primitives**

- **Resource:** anything with a limit that requests need.
- **Utilization:** how much of it is in use.
- **Saturation:** work waiting for it.
- **Resource errors:** times it failed that work.

**Causal edges**

- Arrivals exceed service rate → work waits → waiting work times out or is rejected → users may see errors.
- Slower downstream calls → connections held longer → the pool serves fewer requests per second → the pool saturates while CPU can stay low.
- Process killed for memory → its memory gauge resets → only history and an outside counter preserve the evidence.

**Refuted misconceptions**

- ✗ "Only CPU and memory run out." ✓ Pools, threads, queues, call limits, buffers and disks run out too.
- ✗ "100% utilization means trouble." ✓ Check for waiting and failures.
- ✗ "Low utilization now means healthy." ✓ A gauge can miss bursts and restarts.

**The one habit:** follow a request, list what it must get hold of, and ask for U, S and E on each.

**Next:** why CPU utilization does not predict how slow your slowest requests are.
