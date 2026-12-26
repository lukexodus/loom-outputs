## Trace 3: The Memory-Pressure OOM Loop

### Advance Organizer

In this trace the failure starts **inside one service instance**. The instance is killed, comes back, and is killed again. By the end you should be able to read memory samples and restart records, predict when the kill happens, and explain why the new copy gets into the same trouble.

All numbers and incident records here are constructed for teaching, not taken from a real system. This unit covers accidental memory exhaustion. Deliberate attacks belong to the security courses.

You need these ideas first:

| Prerequisite | One-line refresher |
| --- | --- |
| Checkout request path | One checkout depends on several services, and each can fail in its own way. |
| Queue and backpressure | A producer adds jobs and a consumer takes them. A bounded queue has a size cap, and when it is full, whoever is adding must wait or be refused. |
| Liveness and readiness | A liveness failure means restart the instance. A readiness failure means stop sending it traffic. |
| Rate arithmetic | time to fill = free space ÷ net filling rate |

### Intuition to Formalism

#### The scene

Each completed checkout puts one "send receipt" job on a **queue**, a separate service that holds jobs. A **receipt worker** (the consumer) takes jobs from the queue and sends the receipts.

Think of the worker as a clerk at a desk.

- **Process memory** is the desk surface: the working space a running program is using right now for its variables, lists and maps. It is measured here in megabytes (MB).
- The **memory limit** is the size of the desk: the most memory the platform allows this instance to use.

The analogy breaks in one important place. A clerk with a full desk can stop accepting paper. A program keeps taking more unless its code tells it to stop.

Two more facts about this worker:

- It takes jobs from the queue as fast as the queue hands them over, with **no cap**.
- The queue keeps each job until the worker **acknowledges** it, which means reporting "this one is finished, delete it". A job that is taken but never acknowledged goes back to be handed out again.

> [!question] Entry Prediction  
> The memory limit is 1,000 MB. A freshly started worker uses 200 MB, and each job it is holding adds 0.5 MB. It finishes 20 jobs per second. Jobs start arriving at 30 per second, and eventually the worker is killed for using too much memory.
>
> The platform starts a new copy 20 seconds later. The queue can hand out 200 jobs per second.
>
> 1. Will the new copy live about as long as the first, longer, or much shorter?
> 2. If arrivals then drop to 15 per second, will the system recover by itself?

> [!check]- Answer & Why
>
> 1. **Much shorter:** about 9 seconds, compared with 160 seconds.
> 2. **No.**
>
> The restart empties the worker's memory but not the queue. The new copy finds a pile of waiting jobs and pulls them in at up to 200 per second. The worked example below shows each step.

#### Worked example: the first life

The platform recorded these samples:

| Time | Memory (MB) | Jobs held by worker | What happened |
| --- | --- | --- | --- |
| 14:00:00 | 200 | 0 | Arrivals rise to 30 per second |
| 14:00:30 | 350 | 300 |  |
| 14:01:00 | 500 | 600 |  |
| 14:01:30 | 650 | 900 |  |
| 14:02:00 | 800 | 1,200 |  |
| 14:02:30 | 950 | 1,500 |  |
| 14:02:40 | 1,000 | 1,600 | Killed: out of memory |

**Step 1. Find how fast held jobs grow.** Jobs come in at 30 per second and leave at 20 per second, so 10 extra pile up each second. *Why:* only the difference stays on the desk.

**Step 2. Convert jobs into memory.** $10 \times 0.5 = 5$ MB per second. *Why:* the limit is measured in MB, not in jobs.

**Step 3. Find the free space.** $1000 - 200 = 800$ MB. *Why:* the 200 MB baseline is used before any job arrives.

**Step 4. Divide.** $800 \div 5 = 160$ seconds. This matches the kill at 14:02:40.

#### What the kill is

An **out-of-memory (OOM) kill** is the operating system forcibly ending a process because it needs more memory than it is allowed. On Linux containers, the kernel (the core of the operating system) first tries to reclaim memory, and invokes the OOM killer only if it cannot free enough. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/oom-events.md)

The program gets no chance to tidy up or write a final log message. Your evidence therefore comes from the platform. Kubernetes, a widely used system for running service instances, records the reason as OOMKilled. The **exit code**, the number a process leaves behind when it ends, is 137, meaning it was ended by the forced-kill signal (128 + 9). Read the reason along with the number, because 137 by itself only tells you the process was force-killed. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/oom-events)[dev](https://dev.to/yokepost/kubernetes-oomkilled-exit-code-137-causes-and-how-to-fix-it-2bdh)

> [!question] Checkpoint  
> With the same worker, arrivals are 24 per second instead of 30. When is it killed?

> [!check]- Answer & Why  
> After **400 seconds**. The net growth is $24 - 20 = 4$ jobs per second, which is 2 MB per second, and $800 \div 2 = 400$. A smaller overload only delays the kill. Any lasting surplus eventually fills a space with a fixed size.

#### Worked example: the second life

**Step 1. Count what is waiting.** The 1,600 unacknowledged jobs return to the queue. During the 20-second restart, $30 \times 20 = 600$ more arrive. That makes 2,200 waiting.

**Step 2. Find the new intake rate.** It is no longer the arrival rate of 30. The worker now pulls from a full queue at 200 per second. *Why:* a backlog lets intake run at the queue's hand-out speed.

**Step 3. Find memory growth.** $(200 - 20) \times 0.5 = 90$ MB per second.

**Step 4. Divide.** $800 \div 90 \approx 8.9$ seconds.

A **crash-restart loop** is this cycle repeating: start, crash, restart, crash. Kubernetes restarts after the first crash immediately and then applies an exponentially growing delay to later restarts, shown as CrashLoopBackOff. This example keeps a fixed 20 seconds so the arithmetic stays simple. [Pod Lifecycle +2](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" width="100%" role="img" aria-label="Memory over time: one slow climb to the limit, then repeated steep climbs separated by restart gaps">  
<title>Worker memory over time (svg_diagram)</title>  
<line x1="60" y1="220" x2="580" y2="220" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="30" x2="60" y2="220" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="50" x2="580" y2="50" stroke="currentColor" stroke-width="1" stroke-dasharray="6 5" />  
<polyline points="60,186 380,50 380,220 420,220 420,186 438,50 438,220 478,220 478,186 496,50 496,220 536,220 536,186 554,50 554,220" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="66" y="43">memory limit 1,000 MB</text>  
<text x="150" y="105">life 1: 160 s</text>  
<text x="400" y="30">later lives: about 9 s each</text>  
<text x="22" y="54">1000</text>  
<text x="28" y="190">200</text>  
<text x="40" y="224">0</text>  
<text x="56" y="238">0</text>  
<text x="368" y="238">160</text>  
<text x="410" y="238">180</text>  
<text x="500" y="238">seconds</text>  
</g>  
</svg>

*Memory drops to zero while no process is running. Each new copy starts at 200 MB and climbs far more steeply than the first.*

#### Why it cannot recover

Compare one full cycle, 8.9 seconds alive plus 20 seconds down, after arrivals drop to 15 per second:

| In one cycle | Calculation | Jobs |
| --- | --- | --- |
| Finished | $20 \times 8.9$ | about 178 |
| Newly arrived | $15 \times 28.9$ | about 433 |
| Backlog change | $433 - 178$ | **about +255** |

The worker could easily handle 15 per second if it stayed alive. It spends most of its time dead, so the backlog keeps growing. This is a **self-feeding failure loop**:

```mermaid
flowchart TD
    N["New jobs keep arriving"] --> Q["Unfinished jobs wait in the queue"]
    Q --> S["Fresh copy starts with empty memory"]
    S --> P["Pulls jobs much faster than it finishes them"]
    P --> M["Memory reaches the limit"]
    M --> K["Out-of-memory kill"]
    K --> R["Unacknowledged jobs return to the queue"]
    R --> Q
```

#### The general rule

When each held item costs about the same memory:

$$
\text{memory} \approx \text{baseline} + \text{items held} \times \text{size per item}
$$

While intake is faster than finishing:

$$
\text{time to kill} = \frac{\text{limit} - \text{baseline}}{(\text{intake rate} - \text{finish rate}) \times \text{size per item}}
$$

When unfinished jobs return to the queue, the loop can drain the backlog only if **jobs finished per life exceed jobs arriving per life plus downtime**.

#### Faded example: your turn

> [!question] Complete steps 3 to 5  
> A worker has a 512 MB limit, a 112 MB baseline and 2 MB per held job. It finishes 5 jobs per second. Arrivals are 8 per second. After a restart the queue hands out 55 per second, and each restart takes 16 seconds.
>
> 1. Free space: $512 - 112 = 400$ MB. *(done)*
> 2. First life: $400 \div ((8-5) \times 2) \approx 67$ s. *(done)*
> 3. How long is the second life?
> 4. Arrivals fall to 4 per second, below the finish rate. Does the backlog drain?
> 5. What is the largest number of jobs this worker could hold without exceeding the limit?

> [!check]- Answer & Why  
> 3. $400 \div ((55-5) \times 2) = 4$ s. Intake is now the hand-out rate of 55, not the arrival rate.  
> 4. **No.** Each life finishes $5 \times 4 = 20$ jobs. Each 20-second cycle brings $4 \times 20 = 80$ new ones, so the backlog grows by 60 per cycle. Downtime counts.  
> 5. $400 \div 2 = 200$ jobs. A safe cap sits well below this, for example 100, because real job sizes and baseline memory vary.

### First-Principles Mechanism & Misconceptions

#### The cause, and the repair

A restart resets **what is inside the process**. It leaves the queue, the incoming traffic, the memory limit and the code unchanged. If those recreate the conditions for the kill, the kill happens again.

The repair is the backpressure idea applied inside the worker: **cap how many unfinished jobs it may hold**. Queue tools often call this a *prefetch limit*.

With a cap of 400 jobs, memory peaks near $200 + 400 \times 0.5 = 400$ MB. Waiting jobs stay in the queue, which this example assumes has room for them.

The cap stops the crashing but adds **no processing speed**:

| Arrivals | Workers (capped, 20/s each) | Backlog behavior |
| --- | --- | --- |
| 30/s | 1 | Grows by 10/s, but the worker stays alive |
| 30/s | 2 | Shrinks by 10/s |
| 15/s | 1 | Shrinks by 5/s, so 3,000 jobs take 600 s |

#### Misconception 1: "A restart fixes a memory problem"

> [!question] Predict  
> An engineer restarts the looping worker by hand, without changing anything else. What happens?

> [!check]- Answer & Why  
> **Refute:** the new copy meets the same backlog, pulls without a cap, and is killed again within seconds.
>
> **Repair:** a restart can buy time when memory builds up slowly. It removes the cause only if whatever filled the memory will not happen again. Ask, "What will the new copy receive as soon as it starts?"

#### Misconception 2: "Every OOM kill means there is a memory leak"

A **memory leak** is a code defect where a program keeps holding memory it no longer needs.

> [!question] Predict  
> In the receipt trace, memory climbed steadily from 200 to 1,000 MB. Is that proof of a leak?

> [!check]- Answer & Why  
> **Refute:** no. Every extra MB belonged to a job that still had to be done. Memory rose in step with jobs held.
>
> **Repair:** a limit set too low, a sudden load spike, or a leak can each cause an OOM kill. Compare memory with the amount of work being held. A climb that continues while held work stays flat points toward a leak. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/oom-events?authuser=4)

#### Boundary conditions

- **Samples can miss the peak.** With one sample every 30 seconds, a 9-second life may show only a low value or nothing. Check the restart count and recorded reason as well as the memory graph.
- **Memory may not fall visibly.** Some language runtimes keep freed memory for reuse, so the reading can stay high after the work is done. One high reading does not show a leak.
- **Work can repeat.** A receipt sent just before the kill, but not yet acknowledged, is sent again.
- **Queue settings matter.** If a queue deletes each job as soon as it hands it out, this backlog does not return. The held jobs are lost instead.

### Contrasting Cases

All four instances have a 1,000 MB limit and keep restarting, or are about to.

| Case | Work held | Memory | Recorded reason | Reading | Useful response |
| --- | --- | --- | --- | --- | --- |
| **A. Backlog** | 0 → 600 → 1,200 jobs | 200 → 500 → 800 MB | OOMKilled | Memory follows held work | Cap held jobs, then add capacity |
| **B. Leak** | Stays near 5 jobs | 200 → 500 → 800 MB over hours | OOMKilled | Climbs although work is flat | Find what the code keeps; restarts only buy time |
| **C. One huge job** | 1 job needing 900 MB | Jumps past the limit in seconds | OOMKilled | $200 + 900 > 1000$; no pile-up or leak needed | Process it in pieces, reject it, or raise the limit |
| **D. Non-example: liveness restart** | Stays near 5 jobs | Flat at 300 MB | Liveness check failed | Restarted, but **not** an OOM kill | Find why the health check fails |

A and B can draw the same memory line. The work-held column separates them. In C, a cap on the *number* of jobs does not help, because one job is already too large.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a restarted copy can die much sooner than the original.

> [!check]- Answer & Why  
> The original received jobs at the arrival rate. The restarted copy faces a backlog, so it takes jobs at the much faster hand-out rate. Its memory is empty, but the unfinished work is still waiting. With no cap, held jobs and memory climb faster.

> [!question] 2. Discrimination  
> A worker is OOMKilled about every 6 hours. Traffic is steady, it holds 3 to 8 jobs at all times, and memory rises evenly after each restart. Which case is this, and would a cap of 10 held jobs fix it?

> [!check]- Answer & Why  
> The pattern points to a **leak** (case B), because memory grows while held work stays flat. A cap of 10 would not help, since the worker never holds more than 8. Inspecting what the program retains would test this reading. The samples alone do not identify the faulty code.

> [!question] 3. Novel transfer  
> A report service receives requests directly, with no queue. Its limit is 1,024 MB, its baseline is 224 MB, and each report in progress holds 40 MB. A slow database makes reports pile up to 25 at once. The instance is killed, every caller retries immediately, and the new copy is killed too. Explain the loop and choose a repair.

> [!check]- Answer & Why  
> Free space is $1024 - 224 = 800$ MB, enough for at most 20 reports. A pile of 25 would need $224 + 25 \times 40 = 1{,}224$ MB. The callers' synchronized retries recreate the pile on the fresh copy.
>
> Cap reports in progress below 20, for example at 15, which gives a peak near 824 MB. Refuse the extra requests quickly and have callers retry later rather than all at once. The slow database still needs attention, but its slowness no longer kills the instance. No leak is needed to explain this.

> [!question] 4. Spiral link: health checks and backpressure  
> Someone proposes making the receipt worker fail its readiness check when memory passes 800 MB. Someone else proposes failing its liveness check instead. Does either stop the loop?

> [!check]- Answer & Why  
> **Readiness alone does not.** It stops traffic being sent to the instance, but this worker pulls its own jobs from the queue. It would help only if the code also stopped pulling.
>
> **Liveness does not either.** It adds another restart, after which the same backlog is waiting. The repair must limit intake: a bounded number of held jobs.

### Retention Anchors

**Primitives**

- **Process memory:** the working space a running program is using.
- **Memory limit:** the most an instance is allowed to use.
- **OOM kill:** a forced end when that allowance cannot be met.
- **Crash-restart loop:** repeated start, crash and restart.

**Causal edges**

- Intake faster than finishing → held work grows → memory grows → kill.
- Kill → unacknowledged work returns → fresh copy pulls it in again.
- Cap on held work → bounded memory → backlog waits outside the process.

**Refuted ideas**

- A restart empties memory, but it does not remove the work or traffic that filled it.
- An OOM kill does not by itself prove a leak.

**The question to carry forward:** *What is filling the memory, and will the next copy receive it again?*
