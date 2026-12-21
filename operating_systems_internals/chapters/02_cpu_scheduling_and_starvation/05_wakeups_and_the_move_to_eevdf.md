## Wakeups and the Move to EEVDF

### Advance Organizer

In the last unit (ch02.it04, Fair Shares and Virtual Runtime), each thread carried a **virtual runtime** (`vruntime`): CPU time used, scaled by weight. The Completely Fair Scheduler (CFS) ran the thread with the smallest one.

That leaves two questions open:

1. A thread **wakes up** after sleeping. Where does it belong among threads that kept running?
2. A thread needs only short turns, but wants them **soon**. How can it say so without taking a bigger share?

Linux's newer rule is **EEVDF** (Earliest Eligible Virtual Deadline First). It governs the **fair class**, the kernel code that schedules ordinary threads. Linux began moving to it in version 6.6. [kernel](https://kernel.org/doc/html/latest/scheduler/sched-eevdf.html)

```mermaid
flowchart LR
    S["Thread goes to sleep:<br/>remember its lag"] --> W["Thread wakes:<br/>place it using that lag"]
    W --> D["Give it a<br/>virtual deadline"]
    D --> E{"Eligible?"}
    E -- "no" --> N["Waits, not a candidate"]
    E -- "yes" --> P["Earliest deadline<br/>is picked"]
    P --> R["Switch happens now<br/>or somewhat later"]
```

**Assumptions for every example:** one CPU, one queue of threads, and nice 0 (weight 1024) unless stated. At weight 1024, 1 ms of running adds exactly 1 ms of `vruntime`.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. Three runnable threads have these values. Which runs next?
>
| Thread | `vruntime` (ms) | Length of turn it asks for (ms) |
| --- | --- | --- |
| A | 10 | 8 |
| B | 11 | 6 |
| C | 15 | 1 |
>
> 2. Thread D slept for one hour while two other threads shared the CPU. When D wakes, is it owed about 30 minutes of CPU, or something far smaller?

> [!check]- Answer & Why
>
> 1. Under EEVDF, **B** runs. A has the smallest `vruntime` and C asks for the shortest turn, but neither fact decides it alone. The next section shows why.
> 2. Something far smaller, on the order of milliseconds. Sleeping does not pile up credit.
>
> If you said "A" for question 1, you applied the CFS rule correctly. The rule has changed.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Who is owed CPU time?

A, B and C have `vruntime` 10, 11 and 15. That totals 36, so an equal split would be **12 each**. The fair point is called $V$.

The difference between the fair point and what a thread actually got is its **lag**:

| Thread | Lag = $V$ − `vruntime` | Meaning | Eligible? |
| --- | --- | --- | --- |
| A | 12 − 10 = **+2** | owed time | yes |
| B | 12 − 11 = **+1** | owed time | yes |
| C | 12 − 15 = **−3** | ran ahead of its share | no |

A thread is **eligible** (allowed to compete) when its lag is zero or more. Here the lags add to zero. With unequal weights, the weighted lags do, so someone is always eligible.

#### Step 2: Whose turn should finish first?

Each eligible thread gets a **virtual deadline**: the `vruntime` it would reach after completing the turn it asks for.

- A: 10 + 8 = 18
- B: 11 + 6 = 17
- C: 15 + 1 = 16

C's number is smallest, but C is not eligible. Between A and B, **B's 17 is earlier**, so B runs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 205" role="img" aria-label="(svg_diagram) Eligibility and virtual deadlines on a vruntime line" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) Eligibility and virtual deadlines</title>  
<rect x="40" y="35" width="150" height="130" fill="`#3a9d5d`" opacity="0.15" />  
<text x="45" y="20" fill="currentColor">(svg_diagram) shaded = eligible</text>  
<line x1="190" y1="30" x2="190" y2="170" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="196" y="42" fill="currentColor">V = 12</text>  
<line x1="40" y1="170" x2="555" y2="170" stroke="currentColor" />  
<g stroke="currentColor" stroke-width="3">  
<line x1="90" y1="65" x2="490" y2="65" />  
<line x1="140" y1="105" x2="440" y2="105" />  
<line x1="340" y1="145" x2="390" y2="145" />  
<line x1="490" y1="55" x2="490" y2="75" />  
<line x1="440" y1="95" x2="440" y2="115" />  
<line x1="390" y1="135" x2="390" y2="155" />  
</g>  
<g fill="currentColor">  
<circle cx="90" cy="65" r="6" />  
<circle cx="140" cy="105" r="6" />  
<circle cx="340" cy="145" r="6" />  
<text x="65" y="70">A</text>  
<text x="115" y="110">B</text>  
<text x="315" y="150">C</text>  
<text x="500" y="70">d=18</text>  
<text x="450" y="110">d=17 ← picked</text>  
<text x="400" y="150">d=16, not eligible</text>  
<text x="82" y="188">10</text>  
<text x="132" y="188">11</text>  
<text x="182" y="188">12</text>  
<text x="332" y="188">15</text>  
<text x="382" y="188">16</text>  
<text x="432" y="188">17</text>  
<text x="482" y="188">18</text>  
<text x="490" y="203">vruntime (ms)</text>  
</g>  
</svg>

Dot = where the thread is now. Bar end = its deadline.

#### Step 3: Run it forward

Assume nobody sleeps or wakes, and each pick uses its whole turn. A thread that finishes a turn gets a new deadline one turn further on.

| Pick | `vruntime` A, B, C | $V$ | Eligible | Deadlines A, B, C | Runs |
| --- | --- | --- | --- | --- | --- |
| 1 | 10, 11, 15 | 12 | A, B | 18, 17, 16 | B for 6 ms |
| 2 | 10, **17**, 15 | 14 | A | 18, **23**, 16 | A for 8 ms |
| 3 | **18**, 17, 15 | 16.67 | C | **26**, 23, 16 | C for 1 ms |

C never ran during picks 1 and 2, yet became eligible. The others ran, which moved $V$ forward past C.

#### Step 4: The general rule

$V$ is the weighted average `vruntime` of the threads competing, including the one running. With weight $w_i$ and `vruntime` $v_i$:

$$
V = \frac{\sum w_i v_i}{\sum w_i} \qquad \text{lag}_i = V - v_i \qquad d_i = v_i + r_i \times \frac{1024}{w_i}
$$

Here $r_i$ is the requested turn length (the **slice**) and $d_i$ the virtual deadline.

> **Invariant:** among threads with lag ≥ 0, pick the earliest virtual deadline. [kernel](https://kernel.org/doc/html/latest/scheduler/sched-eevdf.html)

A virtual deadline is a **ranking number**, not a promise about clock time. (Textbooks multiply lag by weight. The sign, and so eligibility, is the same.)

---

### Placing a Woken Thread

A sleeping thread is not running, so its `vruntime` stands still while $V$ moves on. Reusing that old number after a long sleep would put it far behind, and it would hold the CPU until it caught up.

Instead, the kernel remembers the **lag** and rebuilds `vruntime` from the current $V$. This step is called **placement**.

#### Worked Example: waking with credit

A (`vruntime` 20, deadline 22) and B (22, deadline 24) are runnable, so $V = 21$. C wakes with a saved lag of **+2** and a 3 ms slice.

1. **Why not simply use 21 − 2 = 19?** Adding C changes the average. $V$ would become 20.33, leaving C a lag of only 1.33.
2. **Compensate.** The kernel enlarges the lag by (total weight after) ÷ (total weight before): $2 \times \tfrac{3}{2} = 3$.
3. **Place C.** $v_C = 21 - 3 = 18$.
4. **Check.** New $V = (20+22+18)/3 = 20$. C's lag is 20 − 18 = **+2**, as remembered.
5. **Deadline.** $d_C = 18 + 3 = 21$.
6. **Pick.** A (lag 0) and C (lag +2) are eligible. B (lag −2) is not. C's 21 beats A's 22, so **C** is the pick.

If the saved lag is 0, C is placed exactly at $V$ and the average does not move.

#### Faded Example

> [!question] Finish the placement  
> A: `vruntime` 50, deadline 52. B: `vruntime` 54, deadline 55. So $V = 52$. C wakes with saved lag **+1** and a 3 ms slice.
>
> - Step 1 (done for you): enlarged lag $= 1 \times \tfrac{3}{2} = 1.5$
> - Step 2: $v_C = $ ?
> - Step 3: new $V = $ ? Is C's lag +1?
> - Step 4: $d_C = $ ?
> - Step 5: who is eligible, and who is picked?

> [!check]- Answer & Why
>
> - $v_C = 52 - 1.5 = 50.5$
> - New $V = (50+54+50.5)/3 = 51.5$, and 51.5 − 50.5 = +1 ✓
> - $d_C = 50.5 + 3 = 53.5$
> - A and C are eligible. B is not. **A** is picked, because 52 is earlier than 53.5.
>
> Waking with credit makes C eligible. It does not guarantee that C wins.

#### Waking with debt

Suppose a thread goes to sleep while its lag is **negative**. Newer kernels use **delayed dequeue** (dequeue means removal from the queue). The thread is asleep and will not execute, but stays on the run queue, marked for later removal. This behavior first appeared in 6.12. [kernel](https://kernel.org/doc/html/latest/scheduler/sched-eevdf.html)[ratatoskr](https://ratatoskr.run/lkml/2026/04/3516253/t)

Here A runs while C sleeps in that marked state:

| A has run | `vruntime` A | `vruntime` C | $V$ | C's lag |
| --- | --- | --- | --- | --- |
| 0 ms | 10 | 14 | 12 | −2 |
| 2 ms | 12 | 14 | 13 | −1 |
| 4 ms | 14 | 14 | 14 | 0 |

C's debt shrinks because **others run**, not because clock time passes. Once C is eligible and gets selected, the kernel removes it instead of running it. The kernel also trims lag to zero at removal or wakeup for such a thread, so the wait cannot turn debt into credit. [github](https://github.com/torvalds/linux/blob/master/kernel/sched/features.h)

---

### First-Principles Mechanism & Misconceptions

**Why two tests?** Each does a separate job.

- **Eligibility protects the share.** A thread that has run ahead must wait, however short its turn.
- **The deadline orders the rest.** A shorter slice gives an earlier deadline, so the thread is served sooner, in smaller pieces.

#### Misconception 1: "Linux always picks the smallest `vruntime`"

> [!question] Predict  
> A: `vruntime` 30, slice 6. B: `vruntime` 31, slice 2. C: `vruntime` 38, slice 1. A colleague's trace shows B chosen and calls it a bug. Is it?

> [!check]- Refute & Repair  
> **Refute:** $V = 33$, so A and B are eligible. Deadlines are A = 36 and B = 33. EEVDF picks **B**. No bug.
>
> **Repair:** "smallest `vruntime`" describes CFS, which is what a kernel older than 6.6 runs. Run `uname -r` (it prints the kernel version) on the machine that produced the trace before choosing a model.

#### Misconception 2: "An hour asleep earns an hour of CPU"

> [!question] Predict  
> D goes to sleep with lag +1 ms. It wakes (a) 5 ms later or (b) one hour later. How much more credit does it have in case (b)?

> [!check]- Refute & Repair  
> **Refute:** none. Lag is measured **when the thread leaves**, then stored. Sleep time is never added to it. The kernel also limits how large the stored value can be, to roughly a turn or two (the exact limit varies by version).
>
> **Repair:** lag is a small memory of unfairness while the thread was competing. It is not a log of time spent away. CFS also limited a sleeper's head start, so neither design repays the hour.

#### Boundary: the pick is not always an immediate switch

A newly woken thread may win on paper while the current thread keeps the CPU for a while.

| Setting | Effect |
| --- | --- |
| `RUN_TO_PARITY` | A wakeup does not interrupt the current thread until its lag falls to zero or its slice is used up. |
| `PREEMPT_SHORT` | A woken thread with a shorter slice can cancel that protection. |
| Lazy preemption | A mode that can postpone interrupting a thread while it is executing kernel code. Linux 7.0 made it the default on major processor types. [github](https://github.com/torvalds/linux/blob/master/kernel/sched/features.h)[lwn](https://lwn.net/Articles/1067029/) |

These are **tunables** or build choices: settings that change behavior without changing your program. Check them on the target machine. The last two commands need administrator rights and read from `debugfs`, a directory where the kernel exposes internal settings.

```bash
uname -r
sudo cat /sys/kernel/debug/sched/features        # a NO_ prefix means off
sudo cat /sys/kernel/debug/sched/base_slice_ns   # default slice, in ns
```

#### What a trace can and cannot show

```text
A-101 [000] 12.000000: sched_wakeup: comm=C pid=103
A-101 [000] 12.001400: sched_switch: prev_comm=A prev_pid=101 ==> next_comm=C next_pid=103
```

(Fields are trimmed.) C woke and ran 1.4 ms later. Protection of A would explain this. These two events show **no** lag or deadline, so they cannot prove it.

**Where this model breaks:**

- Before 6.6, use CFS.
- From 6.6 to 6.11, there is no delayed dequeue. A sleeper's debt is saved and handed back when it wakes.
- Vendors may copy newer changes into older version numbers, and details keep changing between releases.

---

### Contrasting Cases

| Case | Given | Result | What it shows |
| --- | --- | --- | --- |
| Short slice | X and Y both at `vruntime` 5, Z at 8. Slices: X = 3, Y = 1 | $V = 6$. Deadlines X = 8, Y = 6. **Y** runs | A short request is served sooner |
| Higher weight | Same start, X weight 1024, Y weight 2048, both slice 3 | Deadlines X = 8, Y = 6.5. **Y** runs | Higher weight also gives an earlier deadline, and a larger share |
| **Non-example:** ran ahead | C in the first trace: deadline 16, lag −3 | Not picked | An early deadline cannot override ineligibility |
| **Non-example:** blocked | W is waiting for keyboard input | Not in the contest | Only runnable threads compete |

Follow the short-slice case further. Y runs 1 ms (now at 6) and is still eligible, so it runs again. At 7 it is ahead of $V = 6.67$, so X runs. **A short slice changes how soon and how often, while eligibility keeps the share in check.** Newer kernels let a program request its own slice with `sched_setattr()`. [kernel](https://kernel.org/doc/html/latest/scheduler/sched-eevdf.html)

---

### Exit Check (Unassisted Production)

Answer on paper before opening each key.

> [!question] 1. Mechanism recall  
> State the two-stage pick rule and the deadline formula. Then explain why a woken thread does not simply reuse its old `vruntime`.

> [!check]- Answer & Why  
> Keep threads with lag ≥ 0, then pick the smallest $d = v + r \times 1024/w$.
>
> The old `vruntime` stood still while others ran. Reusing it would turn sleep time into a huge claim on the CPU. Placement instead rebuilds `vruntime` from the current $V$ and the small saved lag.

> [!question] 2. Discrimination  
> All weights are equal. Which thread is picked under CFS, and which under EEVDF?
>
| Thread | A | B | C | D |
| --- | --- | --- | --- | --- |
| `vruntime` | 7 | 8 | 11 | 14 |
| slice | 8 | 5 | 1 | 3 |

> [!check]- Answer & Why  
> CFS picks **A**, the smallest `vruntime`.
>
> For EEVDF, $V = 40/4 = 10$, so only A and B are eligible. Their deadlines are 15 and 13, so it picks **B**. C's deadline of 12 is earlier, but C has lag −1.

> [!question] 3. Novel transfer  
> A program has used more than its share. To "reset" itself, it sleeps for 1 µs and wakes at once, hoping to return as a fresh thread. What happens on 6.12 or later, and why?

> [!check]- Answer & Why  
> It gains nothing. Its lag is negative, so it stays on the queue under delayed dequeue. Others have had almost no time to run, so $V$ has barely moved. It wakes still in debt and still ineligible.
>
> The general idea: debt is paid down by other threads running, not by the act of sleeping.

> [!question] 4. Spiral link (ch02.it04)  
> Threads P (weight 1024) and Q (weight 2048) each run for 4 ms. How far does each `vruntime` advance? What does this mean for their long-term shares under EEVDF?

> [!check]- Answer & Why  
> P advances 4 ms and Q advances 4 × 1024/2048 = 2 ms.
>
> EEVDF keeps this accounting from CFS. Q can run twice as long for the same virtual progress, so it still gets about twice P's share when both stay runnable. EEVDF changes **which** thread is chosen next, not what weight means.

---

### Retention Anchors

**Primitives**

- **Lag** = $V - v$. Positive means owed, negative means ran ahead.
- **Eligible** = lag ≥ 0.
- **Virtual deadline** = `vruntime` + slice scaled by weight.
- **Placement** = rebuilding a woken thread's `vruntime` from $V$ and its saved lag.

**Causal edges**

- Others run → $V$ advances → a waiting thread's lag rises → it becomes eligible.
- Shorter slice → earlier deadline → served sooner.
- Sleep with debt (6.12+) → stays queued → debt shrinks as others run.
- Preemption settings → the switch may come after the wakeup, not at it.

**Refuted**

- ✗ "Every Linux kernel picks the smallest `vruntime`." Check the version first.
- ✗ "An hour asleep is an hour owed." Sleep time adds no credit.
