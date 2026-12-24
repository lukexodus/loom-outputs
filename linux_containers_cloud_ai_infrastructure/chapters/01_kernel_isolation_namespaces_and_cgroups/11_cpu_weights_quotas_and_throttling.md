## CPU Weights, Quotas, and Throttling

### Advance Organizer

**Where you are.** Namespaces control what a process can *see*. cgroups control what it can *use*. You have capped memory, and now you will control CPU.

**Two refreshers:**

- **cgroups v2:** the kernel groups processes into directories under `/sys/fs/cgroup`, and files in each directory report or control that group's resource use.
- **Units and rates:** always keep the unit attached, and note that 1 ms (millisecond) = 1,000 µs (microseconds).

**The problem this unit solves.** A server has plenty of idle CPU, yet one service on it is sometimes mysteriously slow. You will be able to explain why and prove it.

**Words to learn first:**

| Term | Plain meaning |
| --- | --- |
| CPU | Here, one core, which runs one thing at a time |
| Thread | One line of execution inside a process. A process has one or more, and they can run on different CPUs at once |
| Scheduler | The part of the kernel that decides which thread runs next on each CPU |
| Runnable | A thread that wants a CPU right now, whether running or waiting for a turn |
| CPU time | Time spent running on CPUs. 4 CPUs busy for 10 ms = 40 ms of CPU time |
| Wall-clock time | Time on a stopwatch. This is what a user waiting for a reply feels |
| Contention | Runnable threads want more CPU than is available, so they must share |

> [!question] Entry Prediction  
> A 4-CPU server is otherwise completely idle. Your service is limited to "half a CPU": in every 100 ms window it may use 50 ms of CPU time. One request needs 200 ms of CPU time on a single thread, and it arrives just as a window starts.
>
> How long does the request take on a stopwatch? What is the thread doing along the way? Write down both answers.

> [!check]- Answer & Why  
> **350 ms.** The thread runs at full speed for 50 ms, stops completely for 50 ms, and repeats:
>
> run 0–50, run 100–150, run 200–250, run 300–350.
>
> If you said 200 ms, you assumed idle CPUs override the limit. They do not. If you said 400 ms, you pictured a thread running smoothly at half speed. It actually alternates between full speed and zero, and it finishes during its fourth "on" stretch.

---

### Concrete-to-Abstract Model

#### Concrete: watch a limit act

Run this in a root shell in your lab VM (take a snapshot first).

```bash
cd /sys/fs/cgroup
echo "+cpu" > cgroup.subtree_control    # let child groups use the CPU controller
mkdir demo
echo "50000 100000" > demo/cpu.max      # 50,000 µs of CPU time per 100,000 µs

# Start a shell that joins the group, then loops forever. & runs it in the background.
sh -c 'echo $$ > /sys/fs/cgroup/demo/cgroup.procs; while :; do :; done' &
BUSY=$!                                 # PID of that background shell

cat demo/cpu.stat
sleep 10
cat demo/cpu.stat
```

Subtract the first reading from the second. You should see roughly this (illustrative values, yours will differ slightly):

| Field in `cpu.stat` | Change over 10 s | Meaning |
| --- | --- | --- |
| `usage_usec` | about 5,000,000 | CPU time used: 5 s out of 10 |
| `nr_periods` | about 100 | 100 ms windows that went by |
| `nr_throttled` | about 100 | Windows in which the group was stopped |
| `throttled_usec` | about 5,000,000 | Time spent stopped |

The loop wants a whole CPU continuously and gets half. It is still alive. Now clean up:

```bash
kill $BUSY
wait $BUSY      # wait until it has fully exited
rmdir demo
```

#### Representational: the budget loop

The file `cpu.max` holds two numbers:

- The **quota** is how much CPU time the group may spend in each window.
- The **period** is how long each window lasts.

**Throttling** is what happens when the quota runs out: the kernel stops giving the group's threads any CPU until the next period begins.

```mermaid
flowchart TD
    A["New period starts: budget is refilled to the quota"] --> B["Group's runnable threads run and spend the budget"]
    B --> C{"Budget used up before the period ends?"}
    C -- "No" --> D["cpu.max causes no delay"]
    C -- "Yes" --> E["THROTTLED: threads wait, even if CPUs are idle"]
    D --> F["Period ends"]
    E --> F
    F --> A
```

The budget is **shared by every thread in the group, across all CPUs**. Four threads running together spend it four times as fast as one.

#### Abstract: the quota rule

$$
\text{CPU limit (in CPUs)} = \frac{\text{quota}}{\text{period}}
$$

| `cpu.max` contents | Limit |
| --- | --- |
| `max 100000` | No limit (the default) |
| `50000 100000` | 0.5 CPU |
| `200000 100000` | 2 CPUs' worth |

**Invariant:** in each period, the group's total CPU time does not exceed its quota (assuming the default settings used in this unit).

#### Concrete: sharing when two groups compete

A quota is a ceiling. The second control, `cpu.weight`, is a **relative share used only when there is competition**. It ranges from 1 to 10000, and the default is 100.

`taskset -c 0` restricts a command to CPU number 0, which forces two busy loops to compete:

```bash
cd /sys/fs/cgroup
mkdir api batch
echo 300 > api/cpu.weight
echo 100 > batch/cpu.weight

pids=""
for g in api batch; do
  taskset -c 0 sh -c "echo \$\$ > /sys/fs/cgroup/$g/cgroup.procs; while :; do :; done" &
  pids="$pids $!"
done

grep usage_usec api/cpu.stat batch/cpu.stat   # prints that line from each file
sleep 10
grep usage_usec api/cpu.stat batch/cpu.stat
```

Over 10 s, expect `api` to gain about 7.5 s of CPU time and `batch` about 2.5 s. That is a 3:1 ratio, matching 300:100. Anything else wanting CPU 0 will lower both numbers a little.

Now stop only the `api` loop with `kill ${pids% *}` (this picks the first PID in the list) and measure again. `batch` rises to nearly the whole CPU, although its weight is still 100. Then clean up:

```bash
kill ${pids##* }      # the second PID: the batch loop
wait $pids
rmdir api batch
```

#### Abstract: the weight rule

**Proportional sharing** means competing groups receive CPU in the ratio of their weights. For sibling groups (groups with the same parent directory) that want CPU:

$$
\text{share of group } i = \text{CPUs being shared} \times \frac{w_i}{\sum w \text{ of groups that want CPU}}
$$

A group with nothing runnable is left out of the sum, and its share goes to the others. So a weight never leaves a CPU idle while some group could use it.

To compute who gets what, follow these steps:

```mermaid
flowchart TD
    A["1. Demand: which groups want CPU, and how many CPUs can their threads fill?"] --> B["2. Split the CPUs among them by weight"]
    B --> C["3. Cap each group at its demand and at quota divided by period"]
    C --> D{"CPUs left over, and someone can still use them?"}
    D -- "Yes" --> E["4. Split the leftover by weight among those groups"]
    E --> C
    D -- "No" --> F["Done: any remaining CPU sits idle"]
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example A: who gets how much?

A host has 4 CPUs. The sibling groups are `api` (weight 300, 4 busy threads) and `batch` (weight 100, 4 busy threads).

| Situation | `api` gets | `batch` gets | Why |
| --- | --- | --- | --- |
| Both busy, no quota | 3 CPUs | 1 CPU | $4 \times 300/400 = 3$ and $4 \times 100/400 = 1$ |
| `batch` idle, no quota | 4 CPUs | 0 | Only `api` is in the sum |
| Both busy, `api` quota 2 CPUs | 2 CPUs | 2 CPUs | `api` is capped at 2, so the leftover goes to `batch` |
| `batch` idle, `api` quota 2 CPUs | 2 CPUs | 0 | 2 CPUs stay idle because the quota forbids `api` from using them |

The last row is the key difference. **Weight adapts to what others are doing. Quota does not.**

#### Worked example B: a latency spike on an idle host

The host has 4 idle CPUs, and `api` has `cpu.max` = `200000 100000` (2 CPUs). One request is split across 4 threads, each needing 75 ms of CPU time. It arrives at the start of a period.

**Step 1. Find how fast the budget drains.** Four threads run at once, so each wall-clock ms costs 4 ms of CPU time.

**Step 2. Find when it runs out.** $200 / 4 = 50$ ms.

**Step 3. Trace the periods.**

| Wall-clock time | What happens | Budget left at the end |
| --- | --- | --- |
| 0–50 ms | 4 threads run; each still needs 25 ms | 0 |
| 50–100 ms | Throttled; all 4 CPUs sit idle | 0 |
| 100 ms | Refill | 200 ms |
| 100–125 ms | 4 threads finish | 100 ms |

**Result:** 125 ms, compared with 75 ms without a quota.

**Why dashboards miss it.** If this is the only request that second, average use is 300 ms of CPU time per 1,000 ms, or 0.3 CPU. That is far below the 2-CPU limit. The limit is enforced per 100 ms period, and a one-second average hides what happened inside one period.

> [!question] Faded Example 1: finish the trace  
> An 8-CPU idle host. The group has `cpu.max` = `100000 100000`. A request uses 5 threads, each needing 50 ms of CPU time, and arrives at the start of a period.
>
> 1. The budget drains at ___ ms of CPU time per wall-clock ms.
> 2. It first runs out at ___ ms.
> 3. After period 1, each thread still needs ___ ms.
> 4. The request finishes at ___ ms.
> 5. The number of periods in which the group was throttled is ___.

> [!check]- Answer & Why
>
> 1. **5**, one for each running thread.
> 2. **20 ms**, from $100 / 5$.
> 3. **30 ms**, from $50 - 20$.
> 4. **210 ms.** Period 2 runs from 100 to 120 ms, leaving 10 ms per thread. Period 3 runs from 200 to 210 ms.
> 5. **2.** The budget ran out in periods 1 and 2. Period 3 needed only 50 of its 100 ms.
>
> Without the quota this takes 50 ms. Adding more CPUs would not help, because the quota is the constraint.

> [!question] Faded Example 2: weights plus a cap  
> A 2-CPU host has `web` (weight 100, 2 busy threads) and `report` (weight 300, 2 busy threads). First find each share with no quotas. Then set `report` to `100000 100000` and find the shares again.

> [!check]- Answer & Why  
> **No quotas:** `web` gets $2 \times 100/400 = 0.5$ CPU and `report` gets 1.5 CPUs.
>
> **With the cap:** `report` is limited to 1 CPU. The 0.5 CPU it gives up goes to `web`, so each gets **1 CPU**. A higher weight does not lift a group above its quota.

#### Misconception 1: "A half-CPU quota runs my program at half speed"

With `50000 100000`, one thread, and a request arriving at the start of a period:

| CPU time needed | "Half speed" predicts | Actual |
| --- | --- | --- |
| 40 ms | 80 ms | **40 ms** (fits inside the quota) |
| 60 ms | 120 ms | **110 ms** (run 50, stop 50, run 10) |
| 200 ms | 400 ms | **350 ms** |

You can see the stops yourself. Save this as `/root/gaps.py`. It reads a clock continuously and reports any sudden jump:

```python
import time

last = time.monotonic()                  # a stopwatch reading, in seconds
while True:
    now = time.monotonic()
    if now - last > 0.02:                # more than 20 ms vanished
        print(f"gap of {(now - last) * 1000:.0f} ms")
    last = now
```

Run it for one second inside a limited group:

```bash
cd /sys/fs/cgroup
mkdir demo
echo "50000 100000" > demo/cpu.max
sh -c 'echo $$ > /sys/fs/cgroup/demo/cgroup.procs; exec timeout 1 python3 /root/gaps.py'
rmdir demo
```

`timeout 1` ends the program after one second. Expect repeated gaps of roughly 50 ms. A program running smoothly at half speed would show none.

#### Misconception 2: "Exceeding a CPU limit kills the process, like a memory limit"

|  | `memory.max` | `cpu.max` |
| --- | --- | --- |
| At the limit | Kernel tries to reclaim memory | Budget for this period is gone |
| If that is not enough | cgroup OOM kill (`SIGKILL`) | Threads wait for the next period |
| Process survives? | The killed process does not | Yes |
| What you observe | Exit status 137 | Slowness, and `nr_throttled` rising |

The reason for the difference: CPU work can be **postponed** with nothing lost. Memory already holding data cannot be postponed, so when none can be reclaimed, something must be killed.

Throttling can still lead to a restart *indirectly*. A health checker might time out on a slow service and kill it. In that case the checker did the killing, not the CPU controller.

---

### Exit Check (Production & Transfer)

Attempt all three without scrolling up.

> [!question] 1. Explain the incident  
> A service on a 32-CPU host has `cpu.max` = `100000 100000`. Each request uses 10 threads, each needing 18 ms of CPU time. About two requests arrive per second. Some take over 100 ms. A teammate says, "The host is almost entirely idle and we average under half a CPU, so CPU cannot be the problem."
>
> Show why the teammate is wrong. Name the evidence you would collect, and propose a fix with its trade-off.

> [!check]- Answer & Why  
> **Cause.** Ten threads drain the 100 ms budget in 10 ms of wall-clock time. Each still needs 8 ms, but the group is stopped until 100 ms. The request finishes at **108 ms** instead of 18 ms. Average use is only about 0.36 CPU, but the quota applies to each period, not to the one-second average or to how idle the host is.
>
> **Evidence.** Read `cpu.stat` twice, some time apart under real traffic. A rising `nr_throttled` confirms throttling, and the change in `nr_throttled` divided by the change in `nr_periods` shows how often it happens. Check parent groups too: a parent's quota also limits its children, and the throttle count appears on the group that owns the limit.
>
> **Fix.** Raise the quota to at least 180 ms per 100 ms period for one request at a time, with extra room for overlapping requests, for example `400000 100000`. The trade-off is that this group can now take more CPU from others. Another option is to remove the quota and rely on weights, which gives up the hard ceiling.
>
> A shorter period with the same ratio is not automatically a fix. It makes each stop shorter but allows a smaller burst in each period.

> [!question] 2. New situation: allocate the CPUs  
> An 8-CPU host has three sibling groups:
>
> - `web`: weight 100, 8 busy threads, no quota
> - `etl` (a data-processing job): weight 300, 8 busy threads, `cpu.max` = `400000 100000`
> - `cron` (scheduled tasks): weight 500, nothing runnable
>
> How many CPUs does each get? What changes if `etl` has no quota but only 2 busy threads?

> [!check]- Answer & Why  
> **First case:** `cron` is left out because it wants nothing. Splitting 8 CPUs 100:300 gives `web` 2 and `etl` 6. The quota caps `etl` at 4, and the leftover 2 go to `web`. Result: **`web` 4, `etl` 4, `cron` 0.**
>
> **Second case:** `etl`'s weighted share is 6, but 2 threads can fill only 2 CPUs. Result: **`web` 6, `etl` 2.** Demand limits a group just as a quota does.

> [!question] 3. Unassisted production  
> (a) Write the commands, run from `/sys/fs/cgroup` with existing groups `api` and `batch` and the CPU controller enabled, so that `batch` never exceeds 1.5 CPUs and gets one quarter as much as `api` when they compete.
>
> (b) A different group has `cpu.max` = `20000 100000`. A single-thread request needing 40 ms of CPU time arrives when 5 ms of budget remains and the next refill is 30 ms away. When does it finish?

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```bash
echo "150000 100000" > batch/cpu.max
echo 400 > api/cpu.weight
echo 100 > batch/cpu.weight
```
>
> The quota supplies the hard ceiling. The 4:1 weight ratio supplies the sharing rule. Any two weights in that ratio work.
>
> **(b) 145 ms after arrival.**
>
| Time after arrival | CPU time done |
| --- | --- |
| 0–5 ms | 5 ms (leftover budget) |
| 30–50 ms | 20 ms |
| 130–145 ms | 15 ms, for a total of 40 ms |
>
> Arrival time within a period matters, so identical requests can have different latencies.

---

### Retention Anchors

**Core primitives**

- `cpu.weight`: your relative share **when competing** with sibling groups.
- `cpu.max`: quota and period, a **ceiling even when CPUs are idle**.
- Throttling: the budget is spent, so the group waits for the refill.
- `cpu.stat`: `nr_periods`, `nr_throttled`, and `throttled_usec` are your evidence. With many threads, `throttled_usec` can add up waiting across CPUs, so do not read it as one request's delay.

**Causal edges**

- More threads running at once → budget drains sooner → a longer wait until refill.
- Work exceeds the remaining budget → throttling → a latency spike, even on an idle host.
- A sibling goes idle → its weighted share flows to others, but never past their quota or demand.

**Boundary conditions**

- Weights matter only under contention, and they compare **siblings** only. A child divides what its parent receives.
- A weight ratio shows up cleanly when groups compete for the same CPUs. Two single-thread groups on two free CPUs each get a full CPU, whatever their weights.
- A quota is not a reservation. A busy host can give a group less than its quota.
- The hand traces assume one request at a time, stated arrival points, and no saved-up budget. An optional burst setting (`cpu.max.burst`, default 0) lets unused quota carry over. Real timings differ by a few milliseconds.
- These controls, as described here, apply to ordinary processes, not to the kernel's special real-time scheduling classes.

**Connect back:** at a memory limit, the kernel reclaims and then may **kill**. At a CPU quota, it makes the group **wait**.
