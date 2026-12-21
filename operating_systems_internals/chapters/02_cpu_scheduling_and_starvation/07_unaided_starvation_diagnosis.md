## Unaided Starvation Diagnosis

### Advance Organizer

**Position:** Chapter 2 (CPU Scheduling and Starvation), unit 22 of 61.

**Problem solved:** A program is "stuck" or slow. You have a recording of scheduler events, and you must decide whether the program **wants a CPU and isn't getting one**, or **is asleep waiting for something else**. These need different fixes.

**Refreshers:**

- **First Kernel Traces (ch01.it05):** `sched_switch` records a CPU changing from one task (`prev`) to another (`next`), and `sched_wakeup` records a sleeping task becoming runnable.
- **MLFQ (ch02.it03):** a priority-queue scheduler can leave low-priority work waiting, which is why it periodically boosts everything.
- **Other ways off the CPU (ch02.it06):** real-time classes, cgroup quotas and CPU affinity can each keep a runnable task from running.

This unit builds on reading a timeline (ch00.it10), task states and queues (ch01.it03), and measuring a schedule (ch02.it01).

> [!question] Entry Prediction  
> Tasks A and B have both been off the CPU for 500 ms.
>
> - **A** was last switched out in state `S` (sleeping). No wakeup has appeared since.
> - **B** was woken 500 ms ago and has not run yet.
>
> Which one might be starved? Which one could a higher priority help? Commit to an answer.

> [!check]- Answer & Why  
> **Only B**, for both questions. B is ready to run and is being passed over. A is waiting for some event, so it is not competing for a CPU. The scheduler's priorities choose only among **runnable** tasks.

### Concrete-to-Abstract Model

#### A grounded case: one CPU, two tasks

All traces here are simplified from real output. Times are in milliseconds (ms), unneeded fields are removed, and `editor/31` means the task named `editor` with ID 31.

```text
t(ms)  cpu  event
  0.0  000  sched_switch  prev=editor/31  prev_state=S ==> next=encoder/40
 50.0  000  sched_wakeup  editor/31
 53.0  000  sched_switch  prev=encoder/40 prev_state=R ==> next=editor/31
 55.0  000  sched_switch  prev=editor/31  prev_state=S ==> next=encoder/40
```

The `prev_state` field tells you why the old task left:

- `S` or `D`: it went to sleep (interruptible or uninterruptible). It is **blocked**.
- `R` (sometimes printed `R+`): it still wanted the CPU. It is **runnable**.

The editor was off the CPU from 0 to 53 ms, but those 53 ms have two different parts.

| Interval | Editor's condition | Length |
| --- | --- | --- |
| 0 → 50 | Asleep, waiting for an event | 50 ms |
| 50 → 53 | Ready, waiting for the CPU | 3 ms |

That second part is **run-queue latency**: the time from becoming runnable to actually getting a CPU. ("Latency" means delay.) The encoder also has some: from 53, when it was switched out in state `R`, to 55, so 2 ms.

#### The structure

```mermaid
stateDiagram-v2
    direction LR
    Running --> Blocked : switch out in S or D
    Blocked --> Runnable : wakeup, latency clock starts
    Running --> Runnable : switch out in R, latency clock starts
    Runnable --> Running : switch in, latency clock stops
```

**Invariant** (a rule that always holds in this model):

$$
T_{\text{off CPU}} = T_{\text{blocked}} + T_{\text{runnable but waiting}}
$$

Only the second term counts toward starvation.

A useful second rule: **a task must be running to put itself to sleep.** So once a task is runnable, it cannot drift back to sleep before it is switched in.

#### Starved versus blocked

|  | Starved (or badly delayed) | Blocked |
| --- | --- | --- |
| Wants a CPU now? | Yes | No |
| Trace evidence | Wakeup or `R`, then a long wait for switch-in | `S` or `D`, and no wakeup yet |
| What to investigate | Who or what is keeping it off the CPU | What event it is waiting for |

How long is "long"? Compare with what you would expect. If $n$ equal-priority tasks take turns with a time slice of $s$, a task should wait about $(n-1) \times s$. Three tasks with 3 ms slices give about 6 ms. A wait of 600 ms needs an explanation.

Strictly, starvation means a task can be postponed **without limit**. A recording has an end, so it can show a long delay but cannot prove "forever."

#### The evidence-to-mechanism report

A **mechanism** is the specific rule causing the delay. Write your diagnosis in six lines, each backed by evidence:

1. **Victim:** which task is delayed.
2. **Latency:** start event, end event and duration. Write "≥" if the recording ends first.
3. **Not blocked:** the evidence that it was runnable.
4. **Mechanism:** what the CPU did instead, confirmed by a configuration check.
5. **Fix and verify:** a change, plus the measurement that should improve.
6. **Limit:** what this recording cannot show.

```mermaid
flowchart TD
    A["Find a long gap for one task"] --> B{"How did the gap begin?"}
    B -->|"S or D, no wakeup yet"| C["Blocked: find what it waits for"]
    B -->|"Wakeup, or switched out in R"| D{"What did its CPU run meanwhile?"}
    D -->|"A real-time task"| E["Check policy with chrt -p PID"]
    D -->|"Many normal tasks"| F["Check nice values"]
    D -->|"Nothing, it was idle"| G["Check cgroup cpu.max and cpu.stat"]
    E --> H["If another CPU is free, check taskset -p PID"]
    F --> H
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a heartbeat that stops

The machine has one CPU. `prio` is the kernel's internal priority number, and **lower means more urgent**. Values 0–99 here are real-time. A normal task with nice 0 shows 120.

```text
t(ms)   cpu  event
1990.0  000  sched_switch  prev=heartbeat/512 prev_state=S ==> next=idle
2000.0  000  sched_wakeup  filter/600    prio=89
2000.0  000  sched_switch  prev=idle ==> next=filter/600 next_prio=89
2010.0  000  sched_wakeup  heartbeat/512 prio=120
2600.0       recording ends; no further switch on cpu 000
```

(`idle` is the placeholder task a CPU runs when it has nothing to do. Real output calls it `swapper`.)

| Report line | Conclusion | Why this step |
| --- | --- | --- |
| 1. Victim | `heartbeat/512` | It was woken and never switched in. |
| 2. Latency | **≥ 590 ms** (2010 → 2600) | The clock starts at the wakeup, not at 1990. The first 20 ms were sleep. |
| 3. Not blocked | Woken at 2010, no run since | It cannot go back to sleep without running first. |
| 4. Mechanism | A real-time task never gives up the CPU | `filter` has prio 89. Real-time tasks are chosen before normal ones, and no switch away from `filter` appears. |

**Line 5, fix and verify.** Best: change `filter` so it sleeps while it has no input, instead of looping. Alternative: move it to normal scheduling with `chrt -o -p 0 600`, if it has no real-time deadline to meet. Then record again and check that the heartbeat's wakeup-to-switch-in time is a few ms.

Changing the heartbeat's nice value would not help. Nice values weigh normal tasks against each other and do not lift one above a real-time task.

**Line 6, limit.** The recording proves at least 590 ms of delay, not an endless one. Kernels since 6.12 include a deadline server, a reserved allowance that by default gives normal tasks 50 ms out of every second. On such a system with default settings, a longer recording should show the heartbeat running occasionally. It would still be badly delayed. [lkml.iu.edu](https://lkml.iu.edu/hypermail/linux/kernel/2412.0/09054.html)[lwn](https://lwn.net/Articles/1024757)

#### Faded example: you finish the report

One CPU. A request arrives for `api/700` at t = 0 and needs **50 ms of CPU time**. The task belongs to a cgroup (a named group of tasks with shared limits).

```text
t(ms)  cpu  event
  0.0  000  sched_wakeup  api/700
  0.0  000  sched_switch  prev=idle ==> next=api/700
 20.0  000  sched_switch  prev=api/700 prev_state=R ==> next=idle
100.0  000  sched_switch  prev=idle ==> next=api/700
120.0  000  sched_switch  prev=api/700 prev_state=R ==> next=idle
200.0  000  sched_switch  prev=idle ==> next=api/700
210.0  000  sched_switch  prev=api/700 prev_state=S ==> next=idle

cpu.max:  20000 100000        (quota and period, in µs)
cpu.stat change over the recording:
  nr_throttled   +2
  throttled_usec +160000
```

> [!question] Complete lines 3–6
>
> 1. **Victim:** `api/700`
> 2. **Latency:** 80 ms (20 → 100), and again 80 ms (120 → 200)
> 3. **Not blocked:** ______
> 4. **Mechanism:** ______
> 5. **Fix and verify:** ______
> 6. **Limit:** ______
>
> Also: when does the request finish, and when could it have finished?

> [!check]- Answer & Why  
> 3. **Not blocked:** both gaps begin with `prev_state=R`. The task still wanted the CPU.  
> 4. **Mechanism:** **cgroup quota throttling.** The group may use 20 ms of CPU per 100 ms period. `api` runs exactly 20 ms, then the CPU sits idle although `api` is ready. The counters agree: 2 throttling events, and 2 × 80 ms = 160,000 µs.  
> 5. **Fix and verify:** raise the quota, for example to `60000 100000`, or reduce the CPU work per request. Then confirm that `nr_throttled` stops rising and the request takes about 50 ms.  
> 6. **Limit:** this is not endless starvation. The setting still grants 20 ms in every period, so the delay repeats but each gap is bounded.
>
> **Finish time:** 210 ms (20 + 20 + 10 ms of running). Without the limit, and with the CPU otherwise free, it would be 50 ms.
>
> **Why it matters:** an idle CPU does **not** prove that nobody is waiting for CPU time. A rule can hold a ready task back.

#### Misconception repair: "off the CPU means starved"

```text
t(ms)    cpu  event
    0.0  000  sched_switch  prev=shell/90 prev_state=S ==> next=idle
30000.0  000  sched_wakeup  shell/90
30000.1  000  sched_switch  prev=idle ==> next=shell/90
```

The shell was off the CPU for over 30 seconds. Its run-queue latency was **0.1 ms**. It slept while waiting for input and ran almost as soon as input arrived.

Raising its priority would change nearly nothing. The same reasoning applies to a long `D` sleep while waiting for a disk: it may be a real performance problem, but the wait is not for a CPU.

### Exit Check (Production & Transfer)

Work without looking back. This machine has **two CPUs**.

```text
t(ms)   cpu  event
5000.0  000  sched_switch  prev=mailer/803  prev_state=S ==> next=report/801
5003.0  000  sched_switch  prev=report/801  prev_state=R ==> next=index-a/811
5006.0  000  sched_switch  prev=index-a/811 prev_state=R ==> next=index-b/812
5009.0  000  sched_switch  prev=index-b/812 prev_state=R ==> next=index-c/813
5012.0  000  sched_switch  prev=index-c/813 prev_state=R ==> next=index-d/814
  ...        index-a, b, c, d keep taking 3 ms turns
5831.0  000  sched_switch  prev=index-d/814 prev_state=R ==> next=report/801
5834.0  000  sched_switch  prev=report/801  prev_state=R ==> next=index-a/811
5900.0       recording ends; cpu 001 was idle throughout
             mailer/803 never appears again

ps:          report nice 19; all index tasks nice 0
taskset -p:  affinity mask 1 for report and all index tasks
weights:     nice 0 = 1024, nice 19 = 15
```

> [!question] Produce the diagnosis
>
> 1. Write all six report lines for the delayed task.
> 2. Is `mailer` starved? Give your evidence.
> 3. Explain with arithmetic why the delay is roughly this long. Virtual runtime grows by (real run time) × 1024 / weight, and the scheduler favors the smallest value. Assume all five tasks start level.
> 4. Why does the idle CPU 001 not help? Name two different fixes and predict the wait after each.

> [!check]- Answer & Why  
> **1. Report**
>
> - **Victim:** `report/801`.
> - **Latency:** 828 ms (5003 → 5831), then ≥ 66 ms (5834 → 5900).
> - **Not blocked:** switched out in state `R`, so it remained ready.
> - **Mechanism:** a very low weight (nice 19) against four nice-0 competitors, all restricted to CPU 000. Mask 1 is binary `01`, so only CPU 000 is allowed.
> - **Fix and verify:** see part 4, then record again and compare wakeup-or-`R` to switch-in times.
> - **Limit:** this is long but not endless delay. `report` did get the CPU again. Whether 828 ms is a bug depends on how quickly its work is needed.
>
> **2. `mailer`:** not starved on this evidence. It left in state `S` and has no wakeup, so it is blocked. What it is waiting for is unknown.
>
> **3. Arithmetic:** in its 3 ms turn, `report` gains $3 \times 1024 / 15 = 204.8$ ms of virtual runtime. A nice-0 task gains 1 virtual ms per real ms, so each competitor needs 69 turns (207 ms) to pass 204.8. Four competitors need $4 \times 207 = 828$ ms. This is a simplified model of Linux's fair scheduler that matches this trace.
>
> **4. Idle CPU:** affinity forbids all these tasks from using CPU 001.
>
> - **Widen affinity:** `taskset -p 0x3 801` allows CPUs 0 and 1. `report` can move to the idle CPU, so its wait should be near zero.
> - **Restore weight:** `sudo renice -n 0 -p 801`. It then takes equal turns on CPU 000, waiting about $4 \times 3 = 12$ ms.
>
> Before choosing, find out **why** the task was restricted and given low priority.

### Retention Anchors

**Core primitives**

- **Run-queue latency:** runnable → running.
- **Blocked:** waiting for an event, not for a CPU.
- **Starved:** ready but passed over, without limit in the strict sense.
- **Report:** victim, latency, not blocked, mechanism, fix and verify, limit.

**Causal edges**

- A real-time task that never sleeps → normal tasks on that CPU are badly delayed.
- Quota used up → ready tasks wait for the next period, even with an idle CPU.
- Restrictive affinity → a free CPU elsewhere cannot help.
- Low weight plus competitors → long gaps between turns.

**Boundary conditions**

- A finite recording gives a lower bound on an unfinished wait, never proof of "forever."
- Missing events, or a recording that begins mid-gap, can hide how the gap started.
- With several CPUs, follow the task across all of them, since it may move.
- A trace shows what happened. Confirm the suspected rule with its configuration or counters.

Sources:

- [Linux kernel mailing list: deadline server is part of 6.12](https://lkml.iu.edu/hypermail/linux/kernel/2412.0/09054.html)
- [LWN: deadline servers and the 50 ms per second default](https://lwn.net/Articles/1024757)
