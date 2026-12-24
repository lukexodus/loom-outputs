## Orchestration DAGs and Data Intervals

### Advance Organizer

**Where you are.** You can write a batch job that is safe to run twice. This unit covers the program that calls it.

**Two refreshers:**

- **DAG (directed acyclic graph):** items joined by one-way dependency edges with no cycle, so a valid *topological order* (every item after the items it depends on) exists.
- **Interval job:** a batch job is a function of a data interval, so you tell it *which slice of time* to process.

**The problem.** A real pipeline has several steps. Something must decide which steps may start, in what order, and for which slice of time. That program is called an **orchestrator**. The part of it that starts work is the **scheduler**.

By the end, you should be able to write a tiny scheduler and say which data each execution is responsible for.

> [!question] Entry Prediction  
> A daily job totals "yesterday's" payments. All times are UTC.
>
> 
>
```python
day = datetime.now(timezone.utc).date() - timedelta(days=1)
total_payments_for(day)
```
>
> It was planned for 00:00 on December 23. The server was down, so it actually runs at 10:00 on **December 24**. Which day does it total? What happens to the day it was meant to total? Does anything report an error?

> [!check]- Answer & Why  
> It totals **December 23**, because `now()` is December 24. **December 22 is not computed** by this execution, and nothing raises an error: the code did exactly what it says.
>
> The fault is that the choice of data depends on *when the computer got around to it*. The fix is to decide the slice when the work is planned, and pass it in.

---

### Concrete-to-Abstract Model

#### The concrete case

A city office publishes a daily report of money collected per office. The work has four steps:

| Step | What it does | Must wait for |
| --- | --- | --- |
| `extract_payments` | Copy one day's payments into a staging file | nothing |
| `extract_offices` | Copy the office names into a staging file | nothing |
| `summarize` | Join the two and total by office | both extracts |
| `publish` | Put the totals in the report location | `summarize` |

Each step is a **task**: one named, finite piece of work. *Finite* means it starts, does its job, and ends.

One execution of the whole graph for one slice of time is a **DAG run**. The graph is the plan, and each run is one use of the plan:

| DAG run | Slice of time it is responsible for |
| --- | --- |
| Run "Dec 21" | `[Dec 21 00:00, Dec 22 00:00)` |
| Run "Dec 22" | `[Dec 22 00:00, Dec 23 00:00)` |
| Run "Dec 23" | `[Dec 23 00:00, Dec 24 00:00)` |

#### The scheduled interval

The slice in the right column is the run's **scheduled interval**, also called its *data interval*. It is half-open: `[start` includes the start, and `end)` excludes the end. A payment at exactly midnight therefore belongs to one day only.

A **schedule tick** is a planned time written into the schedule, such as "every day at 00:00". The run created for the December 23 tick owns the day that just closed, December 22. It keeps that interval however late it executes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 205" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>A late run still owns its scheduled interval (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="205" fill="`#ffffff`" />  
<text x="12" y="18" fill="`#111111`" font-weight="bold">Late run (svg_diagram)</text>  
<rect x="40" y="100" width="150" height="40" fill="`#eeeeee`" stroke="`#555555`" />  
<rect x="190" y="100" width="150" height="40" fill="`#cdeed6`" stroke="`#1b7f3b`" stroke-width="2" />  
<rect x="340" y="100" width="150" height="40" fill="`#eeeeee`" stroke="`#555555`" />  
<rect x="490" y="100" width="150" height="40" fill="`#eeeeee`" stroke="`#555555`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="115" y="124">Dec 21</text>  
<text x="265" y="124">Dec 22</text>  
<text x="415" y="124">Dec 23</text>  
<text x="515" y="124">Dec 24</text>  
<text x="552" y="33">run executes: Dec 24, 10:00</text>  
<text x="340" y="194">planned tick: Dec 23, 00:00 UTC</text>  
</g>  
<line x1="340" y1="100" x2="340" y2="178" stroke="`#111111`" stroke-width="2" />  
<line x1="552" y1="48" x2="552" y2="100" stroke="`#555555`" stroke-dasharray="2 3" />  
<circle cx="552" cy="48" r="4" fill="`#111111`" />  
<path d="M552,48 C480,28 330,45 265,96" fill="none" stroke="`#1b7f3b`" stroke-width="2" marker-end="url(#ok)" />  
<path d="M552,48 Q470,55 420,96" fill="none" stroke="`#b3261e`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#bad)" />  
<text x="265" y="162" fill="`#1b7f3b`" text-anchor="middle">from the tick: Dec 22</text>  
<text x="420" y="162" fill="`#b3261e`" text-anchor="middle">now − 1 day: Dec 23</text>  
</svg>

#### Control flow versus data flow

Two different things move through a pipeline.

- **Control flow** is *permission to start*: "`summarize` may begin because both extracts succeeded." The DAG's edges express this.
- **Data flow** is *where the records travel*: each task writes to durable storage (storage that survives the program exiting), and the next task reads from there.

```mermaid
flowchart LR
  S["Scheduler: supplies start and end"]
  EP["extract_payments"]
  EO["extract_offices"]
  SU["summarize"]
  PU["publish"]
  D[("Durable storage: files named by interval start")]
  S -.->|interval| EP
  S -.->|interval| EO
  EP ==>|control| SU
  EO ==>|control| SU
  SU ==>|control| PU
  EP -.->|writes rows| D
  EO -.->|writes names| D
  D -.->|reads| SU
  SU -.->|writes totals| D
  D -.->|reads| PU
  PU -.->|writes report| D
```

Thick arrows are control. Dotted arrows carry values or data. The scheduler hands the interval to every task (only two of those arrows are drawn). No payment rows pass through the scheduler.

> [!important] The invariant  
> A run's result is determined by its **interval**, the **input data for that interval**, and the **code**. The time of execution is not on that list.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a minimal scheduler

Save this as `sched.py`. The list `PAYMENTS` stands in for a database table whose past rows never change.

**Part 1: storage.** Every file name contains the interval's start date, so each run has its own files.

```python
import json
from datetime import datetime, timedelta, timezone
from pathlib import Path

ROOT = Path("lake")                  # durable storage every task can reach

def path(name, start):               # where ONE interval's data lives
    return ROOT / name / f"{start:%Y-%m-%d}.json"

def save(p, value):                  # write aside, then atomic swap
    p.parent.mkdir(parents=True, exist_ok=True)
    tmp = p.with_suffix(".tmp")
    tmp.write_text(json.dumps(value))
    tmp.replace(p)

def load(p):
    return json.loads(p.read_text())
```

`save` replaces the whole file for that date. A second run overwrites the result and does not append to it.

**Part 2: tasks.** Each task receives `start` and `end`. None of them reads the clock.

```python
PAYMENTS = [  # (paid_at, office code, pesos)
    ("2026-12-21T23:50:00+00:00", "T", 500),
    ("2026-12-22T00:00:00+00:00", "T", 100),
    ("2026-12-22T09:30:00+00:00", "P", 250),
    ("2026-12-22T23:59:59+00:00", "T", 50),
    ("2026-12-23T00:00:00+00:00", "P", 900),
]

def extract_payments(start, end):
    rows = [r for r in PAYMENTS                      # keep each row r
            if start <= datetime.fromisoformat(r[0]) < end]  # if inside
    save(path("staging_payments", start), rows)

def extract_offices(start, end):
    save(path("staging_offices", start), {"T": "Treasury", "P": "Permits"})

def summarize(start, end):
    names = load(path("staging_offices", start))
    totals = {}
    for _, code, pesos in load(path("staging_payments", start)):
        office = names[code]
        totals[office] = totals.get(office, 0) + pesos
    save(path("staging_totals", start), totals)

def publish(start, end):
    save(path("report", start), load(path("staging_totals", start)))
```

**Part 3: the graph and the scheduler.** The dictionary lists each task with the tasks it waits for. It is deliberately written "backwards" to show that writing order does not matter.

```python
TASKS = {  # name: (function, tasks that must finish first)
    "publish":          (publish,          ["summarize"]),
    "summarize":        (summarize,        ["extract_payments",
                                            "extract_offices"]),
    "extract_payments": (extract_payments, []),
    "extract_offices":  (extract_offices,  []),
}

def run_dag(tasks, start, end):
    done = []
    while len(done) < len(tasks):
        ready = sorted(
            name for name, (_, upstream) in tasks.items()
            if name not in done and all(u in done for u in upstream))
        if not ready:
            raise ValueError("cycle: no task is ready")
        name = ready[0]
        print("run", name)
        tasks[name][0](start, end)   # call the task's function
        done.append(name)

def daily_interval(tick):            # tick = planned time on the schedule
    return tick - timedelta(days=1), tick

tick = datetime(2026, 12, 23, tzinfo=timezone.utc)
start, end = daily_interval(tick)
run_dag(TASKS, start, end)
print(path("report", start).read_text())
```

#### Why each step of the loop exists

1. A task is **ready** when it is not done and `all` of its upstream tasks are done. For a task with no upstream tasks, `all` of an empty list is true.
2. `sorted` makes the choice between two ready tasks repeatable.
3. If unfinished tasks remain but none is ready, they are waiting on each other. That is a cycle.
4. `done.append` comes *after* the call. If a task raises an error, the program stops, and nothing downstream of it starts.

| Loop pass | `done` before | `ready` | Runs |
| --- | --- | --- | --- |
| 1 | none | `extract_offices`, `extract_payments` | `extract_offices` |
| 2 | `extract_offices` | `extract_payments` | `extract_payments` |
| 3 | both extracts | `summarize` | `summarize` |
| 4 | three tasks | `publish` | `publish` |

Output from running the code on Python 3.12.3:

```text
run extract_offices
run extract_payments
run summarize
run publish
{"Treasury": 150, "Permits": 250}
```

The 500 (before the start) and the 900 (exactly at the excluded end) are left out. Calling `run_dag` a second time produced an identical report file, so it passes the run-twice test.

#### Faded step: an hourly pipeline

A queue system counts tickets every hour. Fill the three blanks. The tick is `2026-12-22 10:00 UTC`.

```python
def hourly_interval(tick):
    return ______, ______                        # blank 1

def hourly_path(name, start):
    return ROOT / name / f"{start:______}.json"  # blank 2

TICKETS = ["2026-12-22T08:59:00+00:00", "2026-12-22T09:00:00+00:00",
           "2026-12-22T09:59:00+00:00", "2026-12-22T10:00:00+00:00"]

def extract_tickets(start, end):
    rows = [t for t in TICKETS if ______]        # blank 3
    save(hourly_path("staging_tickets", start), rows)
```

> [!question] Faded Step  
> Fill the blanks, then list which tickets this run owns. What would go wrong if you reused the daily `path` function?

> [!check]- Answer & Why
>
> 1. `tick - timedelta(hours=1), tick`. The run for the 10:00 tick owns the hour that just closed.
> 2. `%Y-%m-%dT%H`. The file name must include the hour.
> 3. `start <= datetime.fromisoformat(t) < end`. This is the half-open test.
>
> The run owns the **09:00** and **09:59** tickets. The 10:00 ticket belongs to the next run.
>
> With the daily `path`, all 24 runs in a day would write to the **same file**, each overwriting the last. A run must own its output location as precisely as it owns its input slice.

#### Misconception repair 1: "A run should process data relative to when it executes"

| When the December 22 run executes | Clock-based code picks | Interval-based code picks |
| --- | --- | --- |
| Dec 23, 00:00 (on time) | Dec 22 | Dec 22 |
| Dec 24, 10:00 (late) | Dec 23 | Dec 22 |
| Dec 30 (run again after a bug fix) | Dec 29 | Dec 22 |

The clock-based version looks correct in every on-time test, which is why the bug survives. Reading the clock to *record* when something ran is fine. Using it inside a task to *choose data* is the mistake.

Moving `now()` into the scheduler does not fix it either. A late scheduler that computes "yesterday" still skips a day. The interval must come from the **planned tick**.

#### Misconception repair 2: "The orchestrator should carry the data between tasks"

It is tempting to have `extract_payments` return its rows and let the scheduler hand them to `summarize`. That causes three problems:

- **Separate machines.** In real orchestrators, tasks may not share memory. Airflow's documentation says tasks are isolated by default and may run on entirely different machines. [airflow.apache.org](https://airflow.apache.org/docs/apache-airflow/3.3.0/core-concepts/xcoms.html)
- **Crashes.** Rows held only in the scheduler's memory vanish if it stops. Staged files remain.
- **Size.** The scheduler would have to hold every row of every run.

Airflow does have a mechanism for passing values between tasks, called XCom, but its documentation limits it to small amounts of data, not large values such as dataframes. Pass a date, a file path, or a row count. Leave the records in storage. [airflow.apache.org](https://airflow.apache.org/docs/apache-airflow/3.3.1/core-concepts/xcoms.html)

#### Where this model breaks

| Boundary | What it means |
| --- | --- |
| The clock passing `end` does not mean all data has arrived | A payment from 23:59 may be recorded after the run. Running again then gives a different, fuller answer. Same result requires same input. |
| Old source rows get updated or deleted | The input slice is no longer immutable. Save a copy of what was read, or accept that a second run can differ. |
| A task does something outside its own output, such as sending a text message | Overwriting a file is idempotent. Sending a message twice is not. |
| The work never finishes, as in a continuously running stream job | Interval scheduling does not fit. "After it finishes, start the next task" never happens. |

For streams, the job itself assigns records to windows by event time and saves its own progress. An orchestrator can still schedule *finite* jobs around it, such as daily compaction of the table the stream writes.

> [!warning] A real tool trap: check what interval your schedule produces  
> In Airflow 3, a plain schedule such as `@daily` by default gives each run a zero-width interval, with `data_interval_start` equal to `data_interval_end`. A filter `start <= t < end` would then match **no rows**.  
> [airflow.apache.org](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html)  
> To get a full-day window, use a data-interval timetable such as `CronDataIntervalTimetable`, or pass a non-zero `interval=` to the trigger timetable. Source: Airflow 3.4.1 documentation, "Timetables". [airflow.apache.org](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html)

---

### Exit Check (Production & Transfer)

Answer all three before opening any key.

> [!question] 1. Causal explanation  
> Explain the chain of cause and effect for each:  
> (a) why a task that chooses its data using `now()` can fail the run-twice test;  
> (b) why passing rows from task to task as return values breaks when tasks run on different machines.

> [!check]- Answer & Why  
> **(a)** The second execution happens at a different time, so `now()` returns a different value. That value selects a different slice. The input has changed even though you asked for "the same run", so the output can change. The first test may pass by luck if both executions fall on the same day.
>
> **(b)** A return value lives in the memory of the process that produced it. A task on another machine cannot read that memory. Some channel must move the data, and durable storage does so while also surviving a crash. The dependency edge only says *when* the next task may start.

> [!question] 2. Production: write it from a blank file  
> Without looking back, write a scheduler that **prints** each task, the interval the run owns, and that task's output path.
>
> - Tasks: `extract_permits` and `extract_fees` first, then `join` (needs both), then `publish` (needs `join`).
> - Schedule: every Monday at 00:00 **Manila time** (UTC+8).
> - Tick to run: Monday, December 21, 2026.
> - Output files are named by the Manila date on which the interval starts.
>
> Then state the run's interval in UTC.

> [!check]- Answer & Why
>
> 
>
```python
from datetime import datetime, timedelta, timezone

MNL = timezone(timedelta(hours=8))
DEPS = {"extract_permits": [], "extract_fees": [],
        "join": ["extract_permits", "extract_fees"],
        "publish": ["join"]}

def weekly_interval(tick):
    return tick - timedelta(days=7), tick

def run_dag(deps, start, end):
    done = []
    while len(done) < len(deps):
        ready = sorted(t for t in deps if t not in done
                       and all(u in done for u in deps[t]))
        if not ready:
            raise ValueError("cycle")
        task = ready[0]
        print(task, start.isoformat(), end.isoformat(),
              f"{task}/{start:%Y-%m-%d}.json")
        done.append(task)

start, end = weekly_interval(datetime(2026, 12, 21, tzinfo=MNL))
run_dag(DEPS, start, end)
```
>
> **Order:** `extract_fees`, `extract_permits`, `join`, `publish`.
>
> **Interval:** Manila `[Dec 14 00:00, Dec 21 00:00)`, which is UTC `[Dec 13 16:00, Dec 20 16:00)`. Output files are named `2026-12-14.json`.
>
> **Check yourself on:** the interval coming from the tick and not from `now()`; a half-open week; a time zone attached to the tick; the ready test using *all* upstream tasks; and a cycle error instead of an endless loop. Converting to UTC *before* formatting the file name would give `12-13`, which breaks the naming rule.

> [!question] 3. Transfer  
> A teammate builds a daily DAG. Task 1 is an always-running Kafka consumer that updates a live queue-length display. Task 2 is a daily report that depends on task 1. What happens, and how would you redesign it?

> [!check]- Answer & Why  
> Task 1 never finishes, so it is never marked done, and **the report never becomes ready**. In our `run_dag`, the call to task 1 simply never returns.
>
> **Redesign:** run the consumer as its own long-running service, outside the daily DAG. It tracks its offsets and saved state, and writes events to a table. A separate daily DAG reads the rows whose **event time** falls in `[start, end)` and builds the report.
>
> The report still has the completeness problem: events for the day may arrive after the tick. Waiting some margin after `end` reduces the risk but cannot by itself prove the day is complete.

---

### Retention Anchors

**Core primitives**

- **Task:** a named, finite piece of work.
- **DAG run:** one execution of the graph for one interval.
- **Scheduled interval:** the half-open slice `[start, end)` a run owns, fixed by the planned tick.
- **Control flow:** who may start, and when.
- **Data flow:** where records are written and read.

**Causal edges**

- Interval from the tick → a late or repeated run selects the same slice.
- Same slice + unchanged input + same code + overwrite → same result.
- Upstream success → downstream becomes ready (topological order).
- Records in durable storage → tasks can run in separate processes and data survives a crash.
- Output path as fine as the interval → runs do not overwrite each other.

**Boundary conditions**

- A closed interval is not guaranteed to be complete.
- Changed source rows can change a repeated run's result.
- Interval scheduling suits finite tasks, not a never-ending stream job.
- Check what interval your orchestrator actually gives you before filtering on it.

**One-line recall:** *The tick decides what a run owns, the edges decide when its tasks start, and storage carries the data.*
