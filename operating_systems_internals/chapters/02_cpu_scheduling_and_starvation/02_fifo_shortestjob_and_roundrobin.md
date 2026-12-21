## FIFO, Shortest-Job, and Round-Robin

### Advance Organizer

**Where you are.** You can already measure a schedule. This unit compares three rules for producing one.

**Two refreshers.**

- **Context switch:** the kernel preserves one thread's register state and stack position, restores another's, and the CPU continues as the second thread.
- **Measuring a schedule:** *turnaround* is completion time minus arrival time, *response* is first-run time minus arrival time, and *CPU utilization* is the fraction of elapsed time spent on the jobs' own work.

**The problem.** Several threads are runnable, but there is one CPU. Which should run next, and for how long? The rule that answers this is called a **scheduling policy**.

**Starting assumptions.** A **job** here means the CPU work one thread needs before it finishes. There is one CPU, jobs never block, and switching is free until stated otherwise.

> [!question] Entry Prediction  
> Three jobs arrive at time 0, queued in this order: A needs 12 ms, B needs 4 ms, C needs 2 ms. You can run them in queue order, run the shortest first, or rotate among them in 2 ms turns.
>
> 1. Which choice gives the lowest average turnaround? Which gives the lowest average response?
> 2. Now each switch costs 1 ms. If you shorten the turns from 2 ms to 1 ms, does everything improve?

> [!check]- Answer & Why
>
> 1. Shortest first gives the lowest average turnaround because short jobs finish before the long one delays them. The 2 ms rotation gives the lowest average response because nobody waits for a whole job before starting.
> 2. No. Jobs start sooner, but more time goes into switching, so they finish later. The numbers are worked out below.

### Concrete-to-Abstract Model

#### One job set, three policies

- **FIFO** (first in, first out): run jobs in arrival order, each until it finishes.
- **SJF** (shortest job first): when the CPU becomes free, pick the waiting job with the least total work, and run it until it finishes.
- **RR** (round-robin): run the job at the head of the queue for a limited turn. If it is unfinished, move it to the tail.

The limit on one turn is the **time slice** (here 2 ms). Taking the CPU away from a thread that still wants it is **preemption**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 630 190" role="img" aria-label="Timelines for FIFO, SJF and RR (svg_diagram)" style="max-width:100%;height:auto">  
<title>Timelines for FIFO, SJF and RR (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" text-anchor="middle">  
<g fill="currentColor"><text x="35" y="35">FIFO</text><text x="35" y="80">SJF</text><text x="35" y="125">RR q=2</text></g>  
<g stroke="#333" stroke-width="1.5">  
<rect x="70" y="15" width="360" height="30" fill="`#9ecbff`" /><rect x="430" y="15" width="120" height="30" fill="`#ffd08a`" /><rect x="550" y="15" width="60" height="30" fill="`#b7e4a8`" />  
<rect x="70" y="60" width="60" height="30" fill="`#b7e4a8`" /><rect x="130" y="60" width="120" height="30" fill="`#ffd08a`" /><rect x="250" y="60" width="360" height="30" fill="`#9ecbff`" />  
<rect x="70" y="105" width="60" height="30" fill="`#9ecbff`" /><rect x="130" y="105" width="60" height="30" fill="`#ffd08a`" /><rect x="190" y="105" width="60" height="30" fill="`#b7e4a8`" /><rect x="250" y="105" width="60" height="30" fill="`#9ecbff`" /><rect x="310" y="105" width="60" height="30" fill="`#ffd08a`" /><rect x="370" y="105" width="240" height="30" fill="`#9ecbff`" />  
</g>  
<g fill="#111"><text x="250" y="35">A</text><text x="490" y="35">B</text><text x="580" y="35">C</text><text x="100" y="80">C</text><text x="190" y="80">B</text><text x="430" y="80">A</text><text x="100" y="125">A</text><text x="160" y="125">B</text><text x="220" y="125">C</text><text x="280" y="125">A</text><text x="340" y="125">B</text><text x="490" y="125">A</text></g>  
<g fill="currentColor"><text x="70" y="158">0</text><text x="130" y="158">2</text><text x="190" y="158">4</text><text x="250" y="158">6</text><text x="310" y="158">8</text><text x="370" y="158">10</text><text x="430" y="158">12</text><text x="550" y="158">16</text><text x="610" y="158">18</text><text x="340" y="180">time (ms)</text></g>  
</g>  
</svg>

| Policy | Turnaround A, B, C | Average | Response A, B, C | Average |
| --- | --- | --- | --- | --- |
| FIFO | 12, 16, 18 | 15.33 | 0, 12, 16 | 9.33 |
| SJF | 18, 6, 2 | **8.67** | 6, 2, 0 | 2.67 |
| RR | 18, 10, 6 | 11.33 | 0, 2, 4 | **2.00** |

All times are in ms. Every policy does the same 18 ms of work. Only the order of that work changes who waits.

#### What the table shows

Under FIFO, B and C need 6 ms in total but wait 12 ms before either one starts. Short jobs stuck in line behind a long job is the **convoy effect**.

SJF breaks the convoy by putting short jobs first. RR breaks it by refusing to let any job hold the CPU for long.

RR starts everyone soon, but it spreads A and B across several turns, so they finish later than under SJF. This is the **response versus turnaround trade-off**.

#### How round-robin works as a structure

```mermaid
flowchart LR
    Q["Run queue (FIFO)"] -->|"take head"| R["Running"]
    R -->|"job finishes"| D["Exited"]
    R -->|"timer: slice used up"| T["Preempt: append to tail"]
    T --> Q
```

The slice is enforced by the **timer interrupt**. The interrupt enters the kernel, the kernel sees that the slice is used up, switches to the next thread, and returns from the trap into that thread. In this model, a 2 ms slice with a timer firing every 1 ms means the slice expires on the second tick.

**Invariant:** with a fixed set of runnable threads, a thread waiting in the RR queue gets the CPU after each thread ahead of it has had at most one slice.

#### What it looks like in a kernel trace

This is a simplified, constructed `sched_switch` trace of the RR row. `swapper` is the idle thread.

```text
10.000000 prev_comm=shell prev_state=S ==> next_comm=A
10.002000 prev_comm=A     prev_state=R ==> next_comm=B
10.004000 prev_comm=B     prev_state=R ==> next_comm=C
10.006000 prev_comm=C     prev_state=Z ==> next_comm=A
10.008000 prev_comm=A     prev_state=R ==> next_comm=B
10.010000 prev_comm=B     prev_state=Z ==> next_comm=A
10.018000 prev_comm=A     prev_state=Z ==> next_comm=swapper
```

`prev_state=R` means the thread was still runnable when it lost the CPU: an **involuntary** switch. `Z` means it had exited. Between 10.010 and 10.018 no switch appears, because A was the only job left.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: tracing the RR queue

Each entry shows a job and its remaining work. The head of the queue is on the left.

| Time | Queue before | Runs | Why | Queue after |
| --- | --- | --- | --- | --- |
| 0–2 | A12, B4, C2 | A | A is at the head; its slice expires | B4, C2, A10 |
| 2–4 | B4, C2, A10 | B | B's slice expires | C2, A10, B2 |
| 4–6 | C2, A10, B2 | C | C finishes and leaves | A10, B2 |
| 6–8 | A10, B2 | A | A's slice expires | B2, A8 |
| 8–10 | B2, A8 | B | B finishes and leaves | A8 |
| 10–18 | A8 | A | Nobody else is waiting, so A keeps resuming | empty |

Then read off the metrics. C first runs at 4 and completes at 6, so its response is 4 ms and its turnaround is 6 ms.

#### Why SJF wins on turnaround here

Whatever runs first is waited on by all three jobs, including itself. The second is counted in two completion times, and the last in only one:

$$
\text{average turnaround} = \frac{3L_1 + 2L_2 + L_3}{3}
$$

Here $L_1$ is the length of the job run first. To minimize the sum, give the largest multiplier to the smallest length:

- FIFO: $(3\times12 + 2\times4 + 2)/3 = 46/3$
- SJF: $(3\times2 + 2\times4 + 12)/3 = 26/3$

This formula applies when all jobs arrive together and each runs to completion without interruption.

#### Faded example: your turn

New jobs arrive at time 0 in the order P (7 ms), Q (4 ms), R (1 ms). The first two policies are done for you.

| Policy | Timeline | Average turnaround | Average response |
| --- | --- | --- | --- |
| FIFO | P 0–7, Q 7–11, R 11–12 | $(7+11+12)/3 = 10$ | $(0+7+11)/3 = 6$ |
| SJF | R 0–1, Q 1–5, P 5–12 | $(12+5+1)/3 = 6$ | $(5+1+0)/3 = 2$ |

> [!question] Faded Step  
> Using RR with a 2 ms slice, write the timeline and both averages. Then count the switches from one job to another, and find the utilization if each such switch costs 1 ms.

> [!check]- Answer & Why  
> **Timeline:** P 0–2, Q 2–4, R 4–5, P 5–7, Q 7–9, P 9–12.
>
> R needs only 1 ms, so it gives up the CPU when it exits, without using the rest of its slice. P's slice expires at 11, but nobody else is waiting.
>
> **Turnaround:** $(12+9+5)/3 = 8.67$ ms. **Response:** $(0+2+4)/3 = 2$ ms.
>
> **Switches:** 5 (P→Q→R→P→Q→P). Elapsed time is $12 + 5 = 17$ ms, so utilization is $12/17 \approx 71\%$. This ignores the cost of the very first dispatch.

#### Misconception repair: "A shorter slice is always better"

A shorter slice does bring each job to the CPU sooner. But each switch takes time in which no job makes progress.

Return to A, B, C. Charge **1 ms per switch**, a deliberately huge cost chosen to make the effect visible.

| Policy | Switches | All work done at | Utilization | Avg turnaround | Avg response |
| --- | --- | --- | --- | --- | --- |
| FIFO | 2 | 20 ms | 90% | 16.33 ms | 10.33 ms |
| RR, 2 ms slice | 5 | 23 ms | 78% | 15.00 ms | 3.00 ms |
| RR, 1 ms slice | 10 | 28 ms | 64% | 19.33 ms | **2.00 ms** |

Halving the slice improved average response by 1 ms. It also added 5 ms of switching and pushed average turnaround past even FIFO's.

When every slice is fully used and followed by a switch of cost $s$, the useful fraction of CPU time with slice $q$ is:

$$
\frac{q}{q+s}
$$

Real direct switch costs are far smaller, typically microseconds. With $s = 5$ µs, a 4 ms slice loses about 0.12% of the CPU, while a 10 µs slice loses 33%. There is also an indirect cost: the CPU's cache (a small, fast memory holding recently used data) may be filled with the previous thread's data, so the new thread runs slowly for a while.

#### Boundary conditions

- **Very long slice:** if $q$ is at least as long as every job, RR produces the FIFO schedule.
- **Known lengths:** SJF must know how long each job will run. A general-purpose kernel does not. A shell or server may compute for microseconds or for hours, depending on input that has not arrived yet.
- **Later arrivals:** this SJF never interrupts a running job, so a long job that has already started can still cause a convoy.
- **Continual short arrivals:** under SJF, a long job can be postponed indefinitely if shorter jobs keep arriving.
- **Scope:** these are baseline models. Linux's default scheduling of ordinary threads is more elaborate.

### Exit Check (Production & Transfer)

Work these without looking back. Write your answer before opening each key.

> [!question] 1. Explain the cause  
> Why does SJF give low average turnaround when jobs arrive together? Why can RR give better response? Why can't a general-purpose kernel simply use SJF?

> [!check]- Answer & Why  
> A job's length delays itself and every job behind it. Putting short jobs first makes the delay that is repeated most often as small as possible.
>
> RR limits how long each job ahead of you can hold the CPU, so your first turn does not depend on those jobs finishing. This holds when slices are short compared with job lengths and the queue is not too long.
>
> SJF needs future run lengths, which the kernel does not know.

> [!question] 2. A late arrival  
> X (20 ms) arrives at time 0. Y and Z (2 ms each) arrive at time 1. Switching is free. Compare average turnaround and response for SJF and for RR with a 2 ms slice.

> [!check]- Answer & Why  
> **SJF:** X is the only job at time 0, so it runs from 0 to 20. Then Y runs 20–22 and Z runs 22–24. Average turnaround is $(20+21+23)/3 = 21.33$ ms. Average response is $(0+19+21)/3 = 13.33$ ms.
>
> **RR:** X 0–2, Y 2–4, Z 4–6, X 6–24. Average turnaround is $(24+3+5)/3 = 10.67$ ms. Average response is $(0+1+3)/3 = 1.33$ ms.
>
> SJF cannot interrupt X, so Y and Z form a convoy. RR's preemption lets them in. Remember to subtract their arrival time of 1.

> [!question] 3. Test a claim  
> A colleague says, "RR always beats FIFO on average turnaround." Test this on three 5 ms jobs arriving together, with a 1 ms slice and free switching.

> [!check]- Answer & Why  
> The claim is false. FIFO completes the jobs at 5, 10, and 15, for an average of 10 ms. RR completes them at 13, 14, and 15, for an average of 14 ms.
>
> Rotating among equal jobs delays all of them until near the end. RR still wins on average response: 1 ms against 5 ms.

> [!question] 4. Choose a slice  
> A switch costs 4 µs. You want to lose at most 2% of CPU time to switching when slices are fully used. A thread joining the tail behind 20 others must start within 10 ms. What range of slice lengths works? What if there are 100 threads ahead instead?

> [!check]- Answer & Why  
> **Overhead limit:** $4/(q+4) \le 0.02$ gives $q \ge 196$ µs.
>
> **Response limit:** $20(q+4) \le 10000$ gives $q \le 496$ µs.
>
> So choose $196 \le q \le 496$ µs.
>
> With 100 threads ahead, $100(q+4) \le 10000$ gives $q \le 96$ µs. That conflicts with $q \ge 196$ µs, so no slice length meets both targets under plain RR. You would have to relax a target, reduce switch cost, or have fewer threads ahead.

### Retention Anchors

**Core primitives**

- **FIFO:** arrival order, run to completion.
- **SJF:** shortest waiting job, run to completion.
- **RR:** one time slice each, then back to the tail.

**Causal edges**

- Long job first → short jobs wait behind it → **convoy effect**.
- Short jobs first → less repeated waiting → lower average turnaround.
- Shorter slice → usually earlier first run, but more switches → less useful CPU time.

**Boundaries**

- SJF's turnaround advantage shown here assumes simultaneous arrival and known lengths.
- RR's effect on turnaround depends on the job mix and the switch cost.
- Judge a policy by stating the workload and the metric. None of the three is best for everything.

**Looking ahead.** The kernel cannot know job lengths in advance, but it can observe how each thread has behaved so far. The next unit, on MLFQ, builds on that idea.
