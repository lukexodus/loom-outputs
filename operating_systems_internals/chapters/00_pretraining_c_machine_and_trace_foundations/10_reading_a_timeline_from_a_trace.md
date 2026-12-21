## Reading a Timeline from a Trace

### Advance Organizer

**Goal.** Turn timestamped lines into a timeline showing which state something was in, and for how long.

**Refresher.** A process is a program in execution, identified by a PID; `fork` creates a child process, `exec` replaces the program a process is executing, and `wait` lets a parent collect a child that has ended.

**When to use this.** Use it when something was slow or stuck and you have a record of what happened and when. Later units apply the same method to records produced by the operating system.

| New idea | Plain meaning |
| --- | --- |
| **Time units** (ms, µs, ns) | Thousandths, millionths and billionths of a second |
| **Timestamped event log** (also called a **trace**) | A list of lines, each saying *when* something happened and *what* happened |
| **State machine** | A list of the situations a thing can be in, plus the events that move it between them |

A program is **instrumented** at the places where someone added code to write a log line. Only those places show up in the trace.

> [!question] Entry Prediction  
> A program takes jobs from a FIFO queue and handles **one job at a time**. Each timestamp is in seconds.
>
> 
>
```text
10.000000  enqueue job=A
10.000200  start   job=A
10.000500  enqueue job=B
10.480300  finish  job=A
10.480350  reload  config
10.480400  start   job=B
10.482400  finish  job=B
```
>
> A user says job B was slow. Before calculating, guess which line points to the cause. Then estimate how long B was actually being worked on.

> [!check]- Answer & Why  
> B was worked on from `start` to `finish`: 10.482400 − 10.480400 = 0.002000 s, which is 2 ms. It sat in the queue for 479.9 ms.
>
> A tempting guess is `reload config`, because it sits just before `start job=B`. But only 100 µs passed between `finish job=A` and `start job=B`, so the reload can explain at most 100 µs of a 479.9 ms delay.
>
> The long wait overlaps the time when job A was being worked on. Since the program handles one job at a time, B could not start until A finished. **Closeness in the file is not the same as size in time.**

---

### Conceptual Why + Worked Example

#### Step A: Time units

| Unit | Symbol | How many make 1 second |
| --- | --- | --- |
| millisecond | ms | 1,000 |
| microsecond | µs | 1,000,000 |
| nanosecond | ns | 1,000,000,000 |

Each step is a factor of **1000**, not the 1024 you use for KiB and MiB.

A timestamp with six digits after the point can be read in two groups of three:

```text
10 . 482 400
│     │   └── 400 µs
│     └────── 482 ms
└──────────── 10 s
```

To subtract safely, write both times as whole microseconds: 10,480,400 − 10,000,500 = 479,900 µs = 479.9 ms.

#### Step B: The log and the state machine

A log line usually has three parts:

```text
5.000040        start            job=1
when            what happened    to which thing
```

A timestamp marks one **instant**. A **duration** is the gap between two instants.

Our example program is a small backup tool. It handles one job at a time, from `start` to `finish`. It can `pause` a job and later `resume` it, and it keeps holding that job while paused. Each job follows this state machine:

```mermaid
stateDiagram-v2
    [*] --> QUEUED: enqueue
    QUEUED --> ACTIVE: start
    ACTIVE --> PAUSED: pause
    PAUSED --> ACTIVE: resume
    ACTIVE --> DONE: finish
    DONE --> [*]
```

A **state** is a situation that lasts for some time, such as `PAUSED`. An **event** happens at an instant and moves the job to another state, such as `pause`. An arrow is called a **transition**. If the diagram has no arrow for an event from the current state, that move is not allowed.

#### Step C: The procedure, and why it works

| Step | Do this | Why |
| --- | --- | --- |
| 1. Normalize | Rewrite times as µs after the first line | Small whole numbers prevent subtraction slips |
| 2. Filter | Keep the lines for one job | Each job has its own state |
| 3. Walk | Apply each event to the state machine | This checks that every move is allowed |
| 4. Subtract | Time in a state = exit time − entry time | A state stays the same between its transitions, *if all transitions were logged* |
| 5. Check and explain | Add the durations, then compare with other jobs | The sum catches arithmetic slips; overlap suggests causes |

#### Worked example: why was job 2 slow?

```text
line  time      event
L1    5.000000  enqueue job=1
L2    5.000040  start   job=1
L3    5.000900  enqueue job=2
L4    5.003040  pause   job=1
L5    5.203040  resume  job=1
L6    5.203500  enqueue job=3
L7    5.205040  finish  job=1
L8    5.205100  start   job=2
L9    5.206100  finish  job=2
```

**1. Normalize.** L1 to L9 become 0, 40, 900, 3040, 203040, 203500, 205040, 205100 and 206100 µs.

**2 and 3. Filter job 2 and walk it.** L3 puts it in `QUEUED`, L8 moves it to `ACTIVE`, and L9 moves it to `DONE`. All moves are allowed.

**4. Subtract.**

- `QUEUED`: 205100 − 900 = **204200 µs** (204.2 ms)
- `ACTIVE`: 206100 − 205100 = **1000 µs** (1 ms)

**5. Check.** 204200 + 1000 = 205200, which equals 206100 − 900. ✓

So job 2 was slow because it was **queued**, not because its own work was slow. The program handles one job at a time, so now build job 1's timeline:

| Job 1 state | From → to (µs) | Duration (µs) |
| --- | --- | --- |
| `QUEUED` | 0 → 40 | 40 |
| `ACTIVE` | 40 → 3040 | 3000 |
| `PAUSED` | 3040 → 203040 | 200000 |
| `ACTIVE` | 203040 → 205040 | 2000 |

A state can be visited more than once. Job 1's total `ACTIVE` time is 3000 + 2000 = 5000 µs. All four rows add to 205040 µs. ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" role="img" aria-label="Job 2 stays queued while job 1 is paused">  
<title>Job 1 and job 2 timelines (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="190" fill="`#ffffff`" />  
<text x="10" y="20" font-size="13" fill="`#111111`">Job 1 and job 2 on one time axis, to scale (svg_diagram)</text>  
<text x="20" y="64" font-size="13" fill="`#111111`">job 1</text>  
<rect x="90.1" y="45" width="8.1" height="28" fill="`#2b6cb0`" />  
<rect x="98.2" y="45" width="540" height="28" fill="`#f6ad55`" />  
<rect x="638.2" y="45" width="5.4" height="28" fill="`#2b6cb0`" />  
<text x="368" y="64" font-size="13" text-anchor="middle" fill="`#111111`">PAUSED 200 ms</text>  
<text x="20" y="114" font-size="13" fill="`#111111`">job 2</text>  
<rect x="92.4" y="95" width="551.4" height="28" fill="`#cbd5e0`" />  
<rect x="643.8" y="95" width="2.7" height="28" fill="`#2b6cb0`" />  
<text x="368" y="114" font-size="13" text-anchor="middle" fill="`#111111`">QUEUED 204.2 ms</text>  
<line x1="90" y1="138" x2="646.5" y2="138" stroke="`#111111`" />  
<path d="M90 138v6 M225 138v6 M360 138v6 M495 138v6 M630 138v6" stroke="`#111111`" />  
<g font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="90" y="158">0</text><text x="225" y="158">50</text><text x="360" y="158">100</text><text x="495" y="158">150</text><text x="630" y="158">200 ms</text>  
</g>  
<text x="90" y="180" font-size="12" fill="`#111111`">blue = ACTIVE, orange = PAUSED, grey = QUEUED</text>  
</svg>

Job 2's 204200 µs in the queue splits exactly into what job 1 was doing:

| Portion of job 2's wait | µs |
| --- | --- |
| Job 1 `ACTIVE` (900 → 3040) | 2140 |
| Job 1 `PAUSED` | 200000 |
| Job 1 `ACTIVE` again | 2000 |
| After job 1 finished, before job 2 started | 60 |
| **Total** | **204200** |

**Diagnosis.** About 98% of job 2's wait happened while job 1 was paused and still being held. The line just before `start job=2` is `finish job=1`, which shows when the wait ended but not why it was long. The trace also does **not** say why job 1 was paused. You would need the code or more log lines.

---

### Faded Example

The same program and state machine produce this trace. Explain where **job 8's** time went.

```text
line  time       event
L1    20.100000  enqueue job=7
L2    20.100100  start   job=7
L3    20.100600  enqueue job=8
L4    20.104100  finish  job=7
L5    20.104150  start   job=8
L6    20.104650  pause   job=8
L7    20.134650  resume  job=8
L8    20.135150  finish  job=8
```

> [!question] Fill in the missing steps  
> **1. Normalize (done):** 0, 100, 600, 4100, 4150, 4650, 34650, 35150 µs.
>
> **2. Filter (done):** job 8 has L3, L5, L6, L7 and L8.
>
> **3 and 4. Walk and subtract:**
>
| State | From → to | Duration (µs) |
| --- | --- | --- |
| `QUEUED` | 600 → 4150 | 3550 |
| ___ | ___ → ___ | ___ |
| ___ | ___ → ___ | ___ |
| ___ | ___ → ___ | ___ |
>
> **5.** Check the sum. Which state dominates? How much of job 8's total time overlaps job 7 being `ACTIVE`?

> [!check]- Answer & Why
>
| State | From → to | Duration (µs) |
| --- | --- | --- |
| `QUEUED` | 600 → 4150 | 3550 |
| `ACTIVE` | 4150 → 4650 | 500 |
| `PAUSED` | 4650 → 34650 | 30000 |
| `ACTIVE` | 34650 → 35150 | 500 |
>
> **Sum:** 34550 µs, which equals 35150 − 600. ✓
>
> `PAUSED` dominates at 30 ms, about 87% of the total. Job 7's `ACTIVE` time overlaps only 600 → 4100, which is 3500 µs.
>
> This differs from the worked example. There, another job's pause delayed job 2. Here, job 8's **own** pause is the main cost. Build the timeline before deciding whom to blame.

---

### Boundary Conditions & Failure Modes

#### A trace does not record everything

Save this as `trace_gap.c`. `clock_gettime` with `CLOCK_MONOTONIC` reads a clock meant for measuring elapsed time, which is not reset when someone changes the date. `nanosleep` asks the program to do nothing for a chosen time.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <time.h>

static struct timespec t0;                 /* time the program began */

static void log_event(const char *event)
{
    struct timespec now;
    clock_gettime(CLOCK_MONOTONIC, &now);  /* seconds + nanoseconds */
    long long ns = (now.tv_sec - t0.tv_sec) * 1000000000LL
                 + (now.tv_nsec - t0.tv_nsec);
    printf("%8lld us  %s\n", ns / 1000, event);
}

static void sleep_ms(long ms)              /* ms must be below 1000 */
{
    struct timespec d = { 0, ms * 1000000L };
    nanosleep(&d, NULL);
}

static void hidden_step(void)              /* not instrumented */
{
    sleep_ms(200);
}

int main(void)
{
    clock_gettime(CLOCK_MONOTONIC, &t0);
    log_event("start   job=1");
    sleep_ms(3);
    hidden_step();
    sleep_ms(2);
    log_event("finish  job=1");
    return 0;
}
```

```bash
gcc -std=c11 -Wall -Wextra trace_gap.c -o trace_gap && ./trace_gap
```

> [!question] Predict before running  
> How many lines appear? About how far apart are they? Will anything reveal `hidden_step`?

> [!check]- Answer & Why  
> Two lines appear, about 205 ms apart or a little more. Nothing names `hidden_step`, although it accounts for about 200 ms. It has no `log_event` call, so its time is silently counted as part of `ACTIVE`.
>
> Add `log_event` calls at the start and end of `hidden_step`, then run it again. The same gap now splits into three visible parts.

**Misconception 1: "The trace records everything."** It records only instrumented events. A missing line does not prove that nothing happened. In the job program, an unlogged `pause` and `resume` pair would still leave a valid-looking `start` → `finish`, and the durations would still add up.

**Misconception 2: "The line just before the symptom caused it."** That line is only a neighbor. A proposed cause needs enough time to account for the delay, and a mechanism that links the two, such as "one job at a time." Overlap alone does not prove cause.

#### Other ways the procedure breaks

| Situation | What you can conclude |
| --- | --- |
| A move is not in the state machine, such as `finish` while `PAUSED` | A line is missing, the model is wrong, or lines were mixed up |
| The trace ends while a job is still `QUEUED` | It was queued **at least** until the last recorded time |
| The trace begins after the job was already active | The true start is unknown, so you have only a minimum duration |
| Several processes write to one log | File order may differ from time order; sort by timestamp |
| Timestamps come from two different computers | Do not subtract them unless you know how their clocks differ |
| Gaps are only a few µs | Logging takes time and clocks have limited precision, so avoid fine conclusions |

In the worked example, job 3 is enqueued at 203500 and the trace ends at 206100. It was queued for **at least** 2600 µs.

---

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back.

> [!question] Exit 1: Unassisted  
> The same program and state machine produce this trace:
>
> 
>
```text
8.000000  enqueue job=4
8.000020  start   job=4
8.000500  enqueue job=5
8.060020  finish  job=4
8.060090  heartbeat ok
8.060120  start   job=5
8.061120  pause   job=5
8.062120  finish  job=5
8.062200  enqueue job=6
```
>
> (a) Build job 5's timeline and flag any problem.  
> (b) Someone says, "The heartbeat delayed job 5." Test this claim.  
> (c) What can you say about job 6?

> [!check]- Answer & Why  
> **(a)** Times after the first line are 0, 20, 500, 60020, 60090, 60120, 61120, 62120 and 62200 µs.
>
| Interval | State | µs |
| --- | --- | --- |
| 500 → 60120 | `QUEUED` | 59620 |
| 60120 → 61120 | `ACTIVE` | 1000 |
| 61120 → 62120 | **uncertain** | 1000 |
>
> The sum is 61620 µs, which equals 62120 − 500. ✓
>
> `finish` while `PAUSED` is not allowed. A `resume` line may be missing, or the program may have an unmodeled way to finish a paused job. You cannot divide the last 1000 µs between `PAUSED` and `ACTIVE`.
>
> **(b)** Job 4 was `ACTIVE` for 59520 µs of job 5's wait. Only 100 µs passed between job 4 finishing and job 5 starting, and the heartbeat line falls in that gap. It cannot explain more than 100 µs of the 59620 µs wait. The one-job-at-a-time rule explains why job 4 held job 5 back.
>
> **(c)** Job 6 entered `QUEUED` at 62200 µs. The trace ends there, so how long it stayed queued is unknown (at least 0). This does not show that it never started.

> [!question] Exit 2: Transfer  
> A parent creates a child, and the child executes another program, `./report`, which writes no log lines.
>
> 
>
```text
30.000000  parent     fork returned child=412
30.000300  child=412  calling exec ./report
30.900000  parent     calling wait
30.900050  parent     wait returned child=412
```
>
> A colleague says, "`./report` worked for about 900 ms, and it did nothing worth logging." What can you actually conclude? Which one log line would help most?

> [!check]- Answer & Why  
> **Name the state honestly.** From the child's `calling exec` line to the parent's `wait returned` line, the state is "exec requested, child not yet collected." It is not necessarily "`./report` working."
>
> **Duration:** 30.900050 − 30.000300 = 0.899750 s = 899.75 ms. If `exec` succeeded, this is an **upper limit** on how long `./report` existed in that child, not a measurement of it.
>
> **Why:** the child's ending has no log line. `wait` returned only 50 µs after it was called, so the child may have ended just then or long before. The parent may simply have asked late.
>
> **What else is unknown:** `calling exec` shows an attempt, not success. The silence says nothing about what `./report` did.
>
> **Best line to add:** one inside `./report` just before it ends, using a timestamp from the same clock. It would show that the program really began and when its work was nearly over. Adding a line at its start would further separate startup from work.

---

### Retention Anchors

**Decision triggers**

- "Why was this slow?" → Build the slow item's timeline first.
- Most time is spent queued → Ask what held up the queue during that exact interval.
- An event is not allowed from the current state → Stop and mark the interval as uncertain.

**Invariants**

- Events are instants; states have durations.
- For a complete start-to-end timeline, the state durations add up to last time − first time.
- 1 s = 1,000 ms = 1,000,000 µs = 1,000,000,000 ns.

**Error traps**

- **A matching sum does not mean a complete trace.** It checks arithmetic, not missing events.
- **No line does not mean no event.**
- **The previous line is not automatically the cause.**
- **A state name must not claim more than the log shows.**

**One-sentence report pattern:** "X spent T in state S; during that time Y was in state R; rule Z links them; the trace does not show W."
