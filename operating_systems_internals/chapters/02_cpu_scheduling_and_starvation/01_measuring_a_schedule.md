## Measuring a Schedule

### Advance Organizer

| Item | Content |
| --- | --- |
| **Goal** | From a timeline or scheduler trace, compute turnaround time, response time, waiting time and CPU utilization, then find the longest wait |
| **Prerequisite: threads and states** | A *task* here is a thread, which is **running** (on a core), **runnable** (wants a core, sits in a run queue) or **blocked** (waiting for an event, sits in a wait queue) |
| **Prerequisite: linear equations** | If $T = C + W$ and you know $T$ and $C$, then $W = T - C$ |
| **Use this when** | You have timestamps showing when tasks became runnable, ran and finished |
| **This does not tell you** | How the kernel *should* choose the next task; this unit only measures choices already made |

Terms used throughout:

- **Scheduler:** the kernel code that picks which runnable task gets a core.
- **Schedule:** the record of which task ran on which core, and when.
- **Metric:** a number computed from a schedule to summarize one property of it.
- **Idle:** a core has no runnable task to run.

### Entry Prediction

> [!question] Entry Prediction  
> Ten tasks had an **average** delay of 10 ms before first getting the CPU. What is the largest delay any one of them could have had: 10 ms, about 20 ms, or 100 ms? Decide before opening the answer.

> [!check]- Answer & Why  
> **100 ms.** An average of 10 ms over 10 tasks fixes only the *total*: $10 \times 10 = 100$ ms. Nine tasks could have waited 0 ms and one could have waited all 100 ms. An average says nothing about how that total is shared.

### Conceptual Why + Worked Example

#### Step 0: Start with the raw events

This is a **simplified** trace of one core, with timestamps in ms. PID 0 is the idle task, which the core runs when nothing else is runnable.

```text
 0.000 sched_wakeup  pid=101                              # task A
 0.000 sched_switch  prev_pid=0   prev_state=R next_pid=101
 1.000 sched_wakeup  pid=102                              # task B
 4.000 sched_switch  prev_pid=101 prev_state=R next_pid=102
 6.000 sched_switch  prev_pid=102 prev_state=Z next_pid=101
 8.000 sched_switch  prev_pid=101 prev_state=Z next_pid=0
10.000 sched_wakeup  pid=103                              # task C
10.000 sched_switch  prev_pid=0   prev_state=R next_pid=103
12.000 sched_switch  prev_pid=103 prev_state=Z next_pid=0
```

Here `prev_state=R` means the outgoing task is still runnable, and `Z` means it has exited.

As in the earlier timeline unit, each `sched_switch` closes one running interval and opens the next:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 252" width="100%" role="img" aria-label="Schedule of tasks A, B and C on one core (svg_diagram)">  
<title>Schedule of tasks A, B and C on one core (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="10" y="52">Task A</text>  
<text x="10" y="92">Task B</text>  
<text x="10" y="132">Task C</text>  
<text x="10" y="182">Core</text>  
<polygon points="84,24 96,24 90,35" />  
<polygon points="124,64 136,64 130,75" />  
<polygon points="484,104 496,104 490,115" />  
<rect x="90" y="36" width="160" height="22" fill="`#4c8bf5`" />  
<rect x="250" y="36" width="80" height="22" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<rect x="330" y="36" width="80" height="22" fill="`#4c8bf5`" />  
<rect x="130" y="76" width="120" height="22" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<rect x="250" y="76" width="80" height="22" fill="`#e8a33d`" />  
<rect x="490" y="116" width="80" height="22" fill="`#3fa66b`" />  
<rect x="90" y="166" width="160" height="22" fill="`#4c8bf5`" />  
<rect x="250" y="166" width="80" height="22" fill="`#e8a33d`" />  
<rect x="330" y="166" width="80" height="22" fill="`#4c8bf5`" />  
<rect x="410" y="166" width="80" height="22" fill="none" stroke="currentColor" />  
<rect x="490" y="166" width="80" height="22" fill="`#3fa66b`" />  
<text x="170" y="182" text-anchor="middle" fill="#000">A</text>  
<text x="290" y="182" text-anchor="middle" fill="#000">B</text>  
<text x="370" y="182" text-anchor="middle" fill="#000">A</text>  
<text x="450" y="182" text-anchor="middle">idle</text>  
<text x="530" y="182" text-anchor="middle" fill="#000">C</text>  
<path d="M90 205H570M90 201v8M130 201v8M170 201v8M210 201v8M250 201v8M290 201v8M330 201v8M370 201v8M410 201v8M450 201v8M490 201v8M530 201v8M570 201v8" stroke="currentColor" fill="none" />  
<g text-anchor="middle">  
<text x="90" y="224">0</text><text x="130" y="224">1</text><text x="170" y="224">2</text><text x="210" y="224">3</text><text x="250" y="224">4</text><text x="290" y="224">5</text><text x="330" y="224">6</text><text x="370" y="224">7</text><text x="410" y="224">8</text><text x="450" y="224">9</text><text x="490" y="224">10</text><text x="530" y="224">11</text><text x="570" y="224">12</text>  
</g>  
<text x="90" y="245">▼ arrival · filled = running · dashed = runnable but waiting · time in ms</text>  
</g>  
</svg>

#### Step 1: Extract three timestamps per task

| Timestamp | Meaning | Where to find it |
| --- | --- | --- |
| **Arrival** | Task first wants the CPU | Its first `sched_wakeup` (Linux uses `sched_wakeup_new` for a newly created task) |
| **First run** | Task first gets a core | First `sched_switch` with `next_pid` equal to the task |
| **Completion** | Task finishes | `sched_switch` with `prev_pid` equal to the task and an exit state (`Z` or `X`) |

```mermaid
stateDiagram-v2
    [*] --> Runnable: wakeup, ARRIVAL
    Runnable --> Running: switch in, first time is FIRST RUN
    Running --> Runnable: preempted
    Running --> Blocked: goes to sleep
    Blocked --> Runnable: later wakeup, not a new arrival
    Running --> [*]: exit, COMPLETION
```

#### Step 2: Turn timestamps into metrics

**Turnaround time** is how long the whole job took from the moment it wanted to start:

$$
T_{turnaround} = T_{completion} - T_{arrival}
$$

**Response time** is how long it took to get the CPU for the first time:

$$
T_{response} = T_{firstrun} - T_{arrival}
$$

Both subtract arrival because a task cannot be kept waiting before it asks for the CPU.

**Waiting time** $W$ is the total time spent runnable but not running. Let $C$ be the CPU time the task used. A task that **never blocks** is always either running or waiting, so:

$$
T_{turnaround} = C + W \quad\Rightarrow\quad W = T_{turnaround} - C
$$

**CPU utilization** $U$ is the fraction of an observed stretch of time (the *window*) during which the core ran a real task:

$$
U = \frac{\text{busy time}}{\text{window length}}
$$

Utilization describes the **core**. The other three describe **tasks**. This model treats a context switch as taking zero time.

#### Step 3: Compute, task by task

| Task | Arrival | First run | Completion | $C$ | Turnaround | Response | Waiting |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 0 | 0 | 8 | 4 + 2 = 6 | 8 − 0 = **8** | 0 − 0 = **0** | 8 − 6 = **2** |
| B | 1 | 4 | 6 | 2 | 6 − 1 = **5** | 4 − 1 = **3** | 5 − 2 = **3** |
| C | 10 | 10 | 12 | 2 | 12 − 10 = **2** | 10 − 10 = **0** | 2 − 2 = **0** |

A has a response time of 0 but still waited 2 ms. **Response time sees only the wait before the first run.**

#### Step 4: Summarize

| Summary | Calculation | Why this calculation |
| --- | --- | --- |
| Average turnaround | $(8+5+2)/3 = 5$ ms | Each task counts once |
| Average response | $(0+3+0)/3 = 1$ ms | Each task counts once |
| Average waiting | $(2+3+0)/3 \approx 1.67$ ms | Each task counts once |
| Longest total wait | $\max(2,3,0) = 3$ ms (B) | Exposes the worst-treated task |
| Utilization, window 0 to 12 | $(6+2+2)/12 \approx 83.3\%$ | The idle gap from 8 to 10 is in the window but is not busy time |

#### Worked counterexample: excellent averages, one badly delayed task

**Misconception:** "The average is low, so no task waited long."

Long task L needs 5 ms and arrives at 0. Short tasks S1 to S99 each need 1 ms and arrive one per millisecond, at 0, 1, …, 98. In this schedule, the scheduler picks each new short task ahead of L.

```text
time (ms)  0    1    2         98    99          104
core       | S1 | S2 |   ...   | S99 |     L      |
L          arrives ---- runnable, waiting ----> first run
```

| Metric | Calculation | Result | Impression |
| --- | --- | --- | --- |
| Average response | $(99 \times 0 + 99)/100$ | 0.99 ms | Looks excellent |
| Average turnaround | $(99 \times 1 + 104)/100$ | 2.03 ms | Looks excellent |
| Utilization | $104/104$ | 100% | Looks excellent |
| **Longest wait** | L, from 0 to 99 | **99 ms** | Reveals the problem |

L is being **starved**: it stays runnable for a long time while other tasks keep getting the core. If short tasks kept arriving forever, L would never run. Averaging only *finished* tasks would then report a 0 ms response time and omit L entirely.

**Rule:** report every average together with the maximum wait and a list of unfinished tasks.

### Faded Example

The window is 0 to 10 ms on one core. No task blocks.

```text
0.000 sched_wakeup  pid=201                              # task D
0.000 sched_switch  prev_pid=0   prev_state=R next_pid=201
1.000 sched_wakeup  pid=202                              # task E
2.000 sched_wakeup  pid=203                              # task F
2.000 sched_switch  prev_pid=201 prev_state=R next_pid=203
3.000 sched_switch  prev_pid=203 prev_state=Z next_pid=201
6.000 sched_switch  prev_pid=201 prev_state=Z next_pid=202
9.000 sched_switch  prev_pid=202 prev_state=Z next_pid=0
```

> [!question] Fill the blanks
>
| Task | Arrival | First run | Completion | $C$ | Turnaround | Response | Waiting |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 0 | 0 | 6 | 2 + 3 = 5 | 6 | 0 | 1 |
| E | 1 | ___ | ___ | ___ | ___ | ___ | ___ |
| F | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
>
> Average turnaround = ___ , average response = ___ , average waiting = ___ , utilization = ___ , longest wait = ___ (task ___ ).

> [!check]- Answer & Why
>
| Task | Arrival | First run | Completion | $C$ | Turnaround | Response | Waiting |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E | 1 | 6 | 9 | 3 | 9 − 1 = 8 | 6 − 1 = 5 | 8 − 3 = 5 |
| F | 2 | 2 | 3 | 1 | 3 − 2 = 1 | 2 − 2 = 0 | 1 − 1 = 0 |
>
> - **Average turnaround:** $(6+8+1)/3 = 5$ ms.
> - **Average response:** $(0+5+0)/3 \approx 1.67$ ms.
> - **Average waiting:** $(1+5+0)/3 = 2$ ms.
> - **Utilization:** busy $5+3+1 = 9$ ms, so $9/10 = 90\%$.
> - **Longest wait:** 5 ms (E).
>
> **Why:** E's clock starts at its wakeup (1), not at its first run (6). D's $C$ is the sum of both running intervals; using $6 - 0$ would wrongly count its 1 ms off the core as CPU use.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Task blocks during its life | $W = T_{turnaround} - C$ counts sleep as waiting | Use $W = T_{turnaround} - C - B$, where $B$ is blocked time |
| Task has not finished | It has no turnaround time yet | List it separately with its age and waiting time so far |
| Task has never run | It has no final response time yet | Report "at least (window end − arrival)" |
| Trace starts after the task woke | Arrival is unknown | Mark it unknown; do not substitute the trace start as the true arrival |
| Long-lived server task | One lifetime figure hides delays on individual wakeups | Measure the delay after each wakeup |
| More than one core | Dividing by window length alone can exceed 100% | Divide total busy time by (number of cores × window length) |
| Different window chosen | Utilization changes | State the window: the worked example gives 100% for 0 to 8 and 83.3% for 0 to 12 |

**Blocking example.** Task J wakes at 0, runs from 0 to 2, blocks from 2 to 7, wakes at 7, then runs from 9 to 10 and exits.

- Turnaround is $10$ ms, $C = 3$ ms and $B = 5$ ms.
- Waiting is $10 - 3 - 5 = 2$ ms.
- Response time is $0$, so it misses the 2 ms delay after the second wakeup.

**Two-core example.** Over a 10 ms window, the cores are busy for 10 ms and 2 ms. Utilization is $12/(2 \times 10) = 60\%$, even though one core was never idle.

**Naming trap:** some application tools use "response time" to mean the time until a whole request finishes. In this unit it means time until the **first run**. Check the definition before comparing numbers.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> One core, window 0 to 16 ms, no task blocks.
>
> 
>
```text
 1.000 sched_wakeup  pid=301
 1.000 sched_switch  prev_pid=0   prev_state=R next_pid=301
 2.000 sched_wakeup  pid=302
 2.000 sched_switch  prev_pid=301 prev_state=R next_pid=302
 4.000 sched_wakeup  pid=303
 5.000 sched_switch  prev_pid=302 prev_state=Z next_pid=303
 9.000 sched_switch  prev_pid=303 prev_state=Z next_pid=301
12.000 sched_switch  prev_pid=301 prev_state=Z next_pid=0
```
>
> Draw the timeline. Compute turnaround, response and waiting time for each task, their averages, and utilization. Then name the longest single stretch of waiting and explain whether response time revealed it.

> [!check]- Answer & Why
>
> 
>
```text
time  0    1     2     5     9     12       16
core  idle | 301 | 302 | 303 | 301 | idle   |
```
>
| PID | Arrival | First run | Completion | $C$ | Turnaround | Response | Waiting |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 301 | 1 | 1 | 12 | 1 + 3 = 4 | 11 | 0 | 7 |
| 302 | 2 | 2 | 5 | 3 | 3 | 0 | 0 |
| 303 | 4 | 5 | 9 | 4 | 5 | 1 | 1 |
>
> - **Averages:** turnaround $19/3 \approx 6.33$ ms, response $1/3 \approx 0.33$ ms, waiting $8/3 \approx 2.67$ ms.
> - **Utilization:** $11/16 = 68.75\%$.
> - **Longest stretch:** PID 301 waited from 2 to 9, which is 7 ms.
>
> **Why response missed it:** 301 ran immediately on arrival, so its response time is 0. The long wait came *after* its first run. You must inspect the gaps between running intervals. Idle time before 1 and after 12 reduces utilization but adds to no task's wait, because no task was runnable then.

> [!question] Problem 2: transfer  
> A health report covers one core from 0 to 200 ms: "40 completed tasks, average response 2 ms, utilization 100%. System healthy." The raw trace also shows that task X woke at 20 ms and had still not run at 200 ms.
>
> 1. What can you say about X's response time?
> 2. What is the smallest possible average response time over all 41 tasks?
> 3. Could one of the 40 completed tasks also have had a long response time? How long at most?
> 4. Does 100% utilization support "healthy"?
> 5. A second machine has two cores, busy for 200 ms and 60 ms in the same window. What is its utilization?

> [!check]- Answer & Why
>
> 1. **At least** $200 - 20 = 180$ ms. It has not run, so the final value is still unknown and can only be 180 ms or more.
> 2. The completed tasks total $40 \times 2 = 80$ ms. The average over all 41 is at least $(80+180)/41 = 260/41 \approx 6.34$ ms.
> 3. Yes, **up to 80 ms**, if the other 39 had a response time of 0. The average fixes only the total.
> 4. No. It shows that the core was never idle, not that every runnable task got a turn.
> 5. $(200+60)/(2 \times 200) = 65\%$.
>
> **Why the report fails:** it averages only completed tasks, so the worst-treated task disappears from the result. A useful report gives the average, the maximum, and every pending task with its wait so far.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "How long did the job take?" | Completion − arrival |
| "How soon did it start?" | First run − arrival |
| "How long was it kept off the CPU?" | Add every runnable, not-running interval |
| "How busy was the machine?" | Busy time ÷ (cores × window) |
| A good-looking average | Check the maximum wait and unfinished tasks |

**Invariants** (use these to check your arithmetic)

- $\text{response} \le \text{waiting} \le \text{turnaround}$ for a finished task.
- $\text{turnaround} = \text{running} + \text{waiting} + \text{blocked}$.
- $0 \le U \le 1$.
- On one core, the running intervals never overlap, and their sum is the busy time.
- With $N$ non-negative values, the maximum is at most $N \times$ the average.

**Error traps**

- Measuring from time 0 instead of from each task's arrival.
- Computing $C$ as completion − first run when the task was interrupted.
- Treating a low response time as proof of no later waiting.
- Counting blocked time as time spent in the run queue.
- Dropping unfinished tasks from a report.
