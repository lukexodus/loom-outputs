## Chapter 2 Synthesis: CPU Scheduling and Starvation

### Cross-Unit Mental Model Map

The whole chapter asks one question: **when a thread is ready, what decides how soon it runs?** The map shows a simplified order of checks, not the kernel's actual code path.

```mermaid
flowchart TD
    B["Blocked: waiting for an event"] -->|wakeup| R["Runnable: waiting on a per-CPU run queue"]
    A["Affinity mask"] -->|limits which CPUs| R
    R --> K{"Scheduling class?"}
    K -->|real-time| RT["Runs ahead of ordinary threads"]
    K -->|ordinary| Q{"Group quota left?"}
    Q -->|no| W["Wait for the next refill"]
    W --> R
    Q -->|yes| H{"Real-time thread holding this CPU?"}
    H -->|yes| FS["Wait, apart from the fair server reserve"]
    H -->|no| P["Fair pick: CFS or EEVDF, by kernel version"]
    FS --> P
    RT --> X["Running"]
    P --> X
    X -->|preempted| R
    X -->|needs an event| B
    X --> M["Measure: response, waiting, turnaround, utilization"]
    R -->|long or unbounded gap| S["Starvation diagnosis"]

    F1["FIFO: convoy effect"] -->|shorten waits| F2["SJF needs known lengths, RR uses time slices"]
    F2 -->|learn from behaviour| F3["MLFQ: levels, allotments, boosts"]
    F3 -->|weighted shares| F4["CFS: smallest vruntime"]
    F4 -->|add eligibility and deadlines| F5["EEVDF"]
    F5 -.->|is one form of| P
```

### Side-by-Side Discrimination Table

| Confusable pair | A | B | Failure if you mix them up |
| --- | --- | --- | --- |
| **Response vs. waiting** | Response: arrival to *first* run | Waiting: *all* runnable, not-running time | A quick first run hides long later gaps |
| **Blocked vs. starved** | Blocked: cannot run until an event | Starved: ready but passed over | You tune the scheduler when the real delay is I/O or a lock |
| **Convoy effect vs. starvation** | Convoy: a long job delays those behind it, but they do run | Starvation: a ready task can be passed over without limit | You call every long wait "starvation" |
| **SJF vs. RR** | SJF: favours turnaround when jobs arrive together with known lengths | RR: favours early first runs | You pick a policy without naming the metric |
| **Slice vs. allotment (MLFQ)** | Slice: length of one turn | Allotment: total time allowed at a level | You think blocking early resets a job's rank |
| **MLFQ boost vs. vruntime** | Boost: periodically lifts all jobs | vruntime: waiting tasks become relatively favoured as others run | You expect a periodic boost in CFS |
| **CFS vs. EEVDF pick** | CFS: smallest `vruntime` | EEVDF: earliest virtual deadline *among eligible* threads | You predict the wrong thread on a newer kernel |
| **Weight vs. quota** | Weight: your share when competing | Quota: a cap on the group's CPU time | You lower nice to fix a throttled group |
| **Affinity vs. real-time preemption** | Affinity: *where* a thread may run | Real-time class: *who goes first* there | You see an idle CPU and assume the thread can use it |

### Interleaved Practice Set

> [!question] Problem 1: The quick job behind the slow one  
> One core, no switch cost. Job A arrives at 0 ms and needs 8 ms. Job B arrives at 1 ms and needs 2 ms. Neither blocks.
>
> Compare FIFO with Round-Robin (2 ms slice). For each, find B's response, waiting and turnaround times, and the average turnaround of both jobs. Who pays for B's improvement?

> [!check]- Answer & Why  
> **FIFO:** A runs 0–8, B runs 8–10.  
> **RR:** A runs 0–2, B runs 2–4, A runs 4–10.
>
|  | B response | B waiting | B turnaround | A turnaround | Average turnaround |
| --- | --- | --- | --- | --- | --- |
| FIFO | 7 ms | 7 ms | 9 ms | 8 ms | 8.5 ms |
| RR | 1 ms | 1 ms | 3 ms | 10 ms | 6.5 ms |
>
> A pays: its turnaround rises from 8 to 10 ms. Utilization is 100% in both schedules over 0–10 ms, so a busy CPU tells you nothing about who waited.
>
> FIFO shows a convoy effect here, not starvation, because B's wait ends when A finishes.

> [!question] Problem 2: The job that keeps stepping aside  
> In an MLFQ, the top queue has a 10 ms allotment and there is a boost every 100 ms. Job J starts in the top queue, repeatedly runs 4 ms, then blocks for I/O.
>
> 1. When is J demoted?
> 2. After demotion, new short jobs keep the top queue busy. Is J starved forever?
> 3. While J is blocked, is it being starved?

> [!check]- Answer & Why
>
> 1. J has used 4 ms after its first burst and 8 ms after its second. It is demoted **2 ms into the third burst**, when the total reaches 10 ms. Blocking does not reset the count.
> 2. No. At the next boost, at most 100 ms away, J returns to the top queue and takes its turn there. Without the boost, a continuous stream of new jobs could keep it waiting without limit.
> 3. No. A blocked job cannot run, so that time is not waiting in the run queue.

> [!question] Problem 3: Three rules, three answers  
> Three runnable threads each have weight 1024. The average virtual time is $V = 10$.
>
| Thread | `vruntime` | Slice |
| --- | --- | --- |
| X | 8 | 6 |
| Y | 10 | 3 |
| Z | 12 | 0.5 |
>
> Which thread does the simplified CFS rule pick? Which does EEVDF pick? Why is the earliest deadline alone not enough?

> [!check]- Answer & Why  
> At weight 1024, each virtual deadline is simply `vruntime` + slice.
>
| Thread | Lag $V - v$ | Eligible? | Virtual deadline |
| --- | --- | --- | --- |
| X | +2 | Yes | 14 |
| Y | 0 | Yes | 13 |
| Z | −2 | No | 12.5 |
>
> **CFS picks X**, which has the smallest `vruntime`.  
> **EEVDF picks Y**, which has the earliest deadline among eligible threads.
>
> Z has the earliest deadline of all, but it has run ahead of its share. A short slice gets a thread served sooner only once it is eligible.

> [!question] Problem 4: More threads, longer stalls  
> A container on an idle 8-CPU machine has a quota of 200 ms per 100 ms period. A developer raises its always-busy threads from 4 to 8 to "use the machine better."
>
> Assume each thread gets its own CPU and the quota is enforced exactly. What happens to the stall in each period, to total CPU work, and to machine utilization? Would `nice -20` help?

> [!check]- Answer & Why
>
| Busy threads | Budget lasts | Stall per period | CPU work per period |
| --- | --- | --- | --- |
| 4 | 50 ms | 50 ms | 200 ms |
| 8 | 25 ms | 75 ms | 200 ms |
>
> The stall grows and total CPU work stays the same. Utilization is $200 / (8 \times 100) = 25\%$, so idle CPUs and throttled threads exist together.
>
> `nice -20` does not help, because weight changes shares among competitors and does not enlarge the quota. Raise the quota, or reduce the number of busy threads. Then check that `nr_throttled` and `throttled_usec` in the group's `cpu.stat` grow more slowly or stop growing.
>
> These threads are badly delayed, but each wait ends at a refill, so this is not unbounded starvation.

### Novel Transfer Challenge

> [!question] The silent battery monitor  
> A warehouse robot has a 4-CPU computer running Linux 6.12 with the default fair server. A bug makes a `SCHED_FIFO` motor thread loop without sleeping. It is pinned to CPU 0.
>
> An ordinary battery monitor, also pinned to CPU 0, becomes runnable at $t = 0$. It needs 120 ms of CPU time to send a low-battery warning and never blocks. It is the only ordinary thread on CPU 0. CPUs 1–3 are idle.
>
> **Teaching simplification:** the reserve arrives as one 50 ms block at the *end* of each 1000 ms window, starting at $t = 0$.
>
> 1. When is the warning sent? Give response, waiting and turnaround times.
> 2. What does machine-wide utilization show over the first 3000 ms?
> 3. A teammate proposes `nice -20`. Will it work?
> 4. Write a short diagnosis: victim, latency, not blocked, mechanism, fix and verify, limit.

> [!check]- Answer & Why  
> **1. Timeline.** The monitor runs 950–1000 (50 ms), 1950–2000 (50 ms), then 2950–2970 (the last 20 ms).
>
> - Response time is 950 ms.
> - Turnaround time is 2970 ms.
> - Waiting time is $2970 - 120 = 2850$ ms.
>
> This satisfies response ≤ waiting ≤ turnaround.
>
> **2. Utilization.** CPU 0 is always busy and the others are idle, so $U = 3000 / (4 \times 3000) = 25\%$. The dashboard looks relaxed while a warning is almost 3 seconds late.
>
> **3. Nice.** No. Nice affects competition among ordinary threads. It does not outrank `SCHED_FIFO` or enlarge the reserve, and the monitor has no ordinary competitor on CPU 0.
>
> **4. Diagnosis.**
>
> - **Victim:** the battery monitor.
> - **Latency:** gaps of 950 ms between runnable and running, repeated three times.
> - **Not blocked:** it stays ready throughout.
> - **Mechanism:** a looping real-time thread holds CPU 0, and affinity prevents the monitor from moving to an idle CPU.
> - **Fix and verify:** make the motor thread block properly, and widen the monitor's affinity so it can use CPUs 1–3. Record a new trace and confirm that run-queue latency has dropped.
> - **Limit:** the exact times depend on the simplified reserve timing. The reserve prevents total starvation here, but it does not guarantee a timely warning.
>
> **The lesson:** "it will run eventually" and "it will run soon enough" are different promises.
