## Other Ways to Keep a Task off the CPU

### Advance Organizer

**Where you are:** Chapter 2, Unit 21 of 61. So far, a waiting thread was waiting for its turn under some sharing rule. This unit covers three things that can override or limit that turn-taking:

1. A **real-time** thread outranks it.
2. Its group has **used up a CPU allowance**.
3. It is **only allowed on certain CPUs**, and those are busy.

**Refreshers**

- *How a CPU Runs a Function:* a CPU executes one instruction stream at a time, tracked by its program counter, stack pointer and other registers.
- *Wakeups and the Move to EEVDF:* a woken thread becomes runnable, and EEVDF (the normal scheduler's selection rule) picks among eligible threads by earliest virtual deadline, so waking does not mean running at once.

**Links back**

- From *Threads, Task States, and Queues:* "runnable" means ready to run and sitting on a run queue. It does not mean running.
- From *MLFQ:* a busy top queue can shut out lower queues, which is why MLFQ adds a periodic priority boost.

**Assumed setup:** Linux 6.12 or newer with cgroup version 2, unless stated otherwise.

**Two words you need first**

- A **spinner** is a thread stuck in a loop such as `while (1) {}`. It never blocks, so it is always running or runnable.
- A thread is **pinned** when it is allowed to run on only one CPU.

---

> [!question] Entry Prediction  
> A machine has CPU 0 and CPU 1.
>
> - Thread A is a **real-time** spinner, pinned to CPU 0.
> - Thread B is an ordinary thread, also pinned to CPU 0. It wakes and needs 1 ms of CPU to answer a request.
> - CPU 1 is completely idle.
>
> A has been spinning for a long time. Roughly how long might B wait?
>
> 1. A few ms, because idle CPU 1 takes it.
> 2. A few ms, because EEVDF gives B its turn.
> 3. Up to about a second.
> 4. Forever, on a default system.
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **3.** CPU 1 cannot help, because B is not allowed there. EEVDF cannot help either, because it only chooses among ordinary threads, and A is in a higher-ranked class.
>
> B is not stuck forever because default Linux keeps a small reserve of CPU time for ordinary threads. The reserve may arrive late in each one-second window. Option 4 becomes possible if that safeguard is switched off.

---

### Concrete-to-Abstract Model

#### Concept 1: CPU affinity and per-CPU run queues

Linux does not keep one shared line of runnable threads. **Each CPU has its own run queue**, and a runnable thread that is waiting sits on exactly one of them.

| CPU | Running now | Waiting in its run queue |
| --- | --- | --- |
| CPU 0 | A | B |
| CPU 1 | nothing (idle) | empty |

Kernel code called the **load balancer** can move a waiting thread from a busy CPU's queue to a less busy one. Moving it is called **migration**.

A thread's **affinity** is the set of CPUs it may use. You can write it as a bit mask, where bit $n$ stands for CPU $n$. The thread may use CPU $n$ only if `mask & (1 << n)` is nonzero.

| Mask | Binary (4 CPUs) | Allowed CPUs |
| --- | --- | --- |
| `0x1` | `0001` | 0 |
| `0x5` | `0101` | 0 and 2 |
| `0xF` | `1111` | 0, 1, 2, 3 |

The balancer never moves a thread outside its mask. To set or read affinity:

```bash
taskset -c 0,2 ./prog                        # start prog on CPUs 0 and 2 only
grep Cpus_allowed_list /proc/1234/status     # read the allowed CPUs of PID 1234
```

#### Concept 2: Real-time scheduling classes

A **scheduling class** is a rank of threads with its own selection rule. A CPU looks at higher classes first.

| Rank | Policy name | How the next thread is chosen |
| --- | --- | --- |
| Higher: real-time | `SCHED_FIFO` | Highest priority (1 to 99). It keeps the CPU until it blocks, gives it up, or a higher rank preempts it. |
| Higher: real-time | `SCHED_RR` | Same, except threads of **equal** priority take turns in time slices. |
| Lower: ordinary ("fair") | `SCHED_OTHER` | EEVDF, using nice-based weights. |

(A further "deadline" class ranks above these. You only meet it here as the machinery behind the safeguard.)

"Real-time" means **urgent by rank**. It does not mean fast.

The timer interrupt still fires while a `SCHED_FIFO` spinner runs. The kernel gets control, asks who should run, and picks the spinner again. **An interrupt gives the kernel a chance to switch. It does not force a switch.**

Compare this with MLFQ. A real-time priority is like a high queue with **no demotion**: using lots of CPU never lowers it.

**The safeguard.** Since Linux 6.12, the job of holding back real-time threads belongs to the "fair server", a kernel mechanism that protects time for ordinary threads. By default it reserves 50 ms in every 1000 ms on each CPU, shared by all ordinary threads there. It is deferred: ordinary time already received counts against the reserve, and the server steps in only when needed. [lwn.net +2](https://lwn.net/Articles/1107485/)

#### Concept 3: cgroup CPU quota throttling

A **cgroup** (control group) is a named set of processes that the kernel limits together. It appears as a folder under `/sys/fs/cgroup/`. Services and containers (packaged, separately limited programs) are commonly placed in one.

Its file `cpu.max` holds two numbers in microseconds:

```text
20000 100000
```

This means: in every 100 ms window (the **period**), all threads in the group **together** may use 20 ms of CPU time (the **quota**), added up across all CPUs.

When the quota is gone, the group is **throttled**: its ordinary threads are not picked until the next period refills the allowance. This happens **even if every CPU is idle**. The word `max` in place of the first number means no limit.

#### Putting the three together

```mermaid
flowchart TD
    W["Ordinary thread B is runnable on CPU c"] --> Q{"Is B's cgroup, or a parent group, out of quota?"}
    Q -- yes --> T["B waits for a refill. Idle CPUs do not help"]
    Q -- no --> R{"Is a real-time thread claiming CPU c?"}
    R -- no --> F["B competes under EEVDF"]
    R -- yes --> M{"Does B's mask allow a less busy CPU?"}
    M -- yes --> G["Balancer can move B there"]
    M -- no --> S["B waits for the real-time thread to stop or for the fair server"]
```

**Invariant.** "Runnable" only gets a thread into a queue. To run on CPU $c$, it also needs all of these:

1. **Budget:** its group is not throttled.
2. **Permission:** $c$ is in its affinity mask.
3. **Rank:** the scheduler's class and priority rules choose it on $c$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: a quota that stalls a service

A group has `cpu.max` = `200000 100000`. It runs 4 busy threads on 4 CPUs. All have a long backlog, so none sleeps. A new request lands at 60 ms into a period and needs 2 ms of work. Assume one of the 4 threads handles it as soon as that thread can run again.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Read the limit | 200 ms per 100 ms | This equals 2 CPUs' worth of time. |
| 2. Find the burn rate | 4 ms of budget per 1 ms of clock | Quota counts CPU time, and 4 CPUs spend it at once. |
| 3. Find when it empties | $200 / 4 = 50$ ms | Budget divided by burn rate. |
| 4. Find the throttled span | $100 - 50 = 50$ ms | Nothing refills until the period ends. |
| 5. Find the request's wait | $100 - 60 = 40$ ms | It arrived while the group was throttled. |
| 6. Find its response time | $40 + 2 = 42$ ms | Wait plus run time. |

```text
clock (ms)   0 ................ 50 ................ 100
4 threads    |---- running -----|---- throttled ----|  refill, repeat
request                               ^ arrives at 60, starts at 100
```

**How to confirm it:** read the group's `cpu.stat`. `nr_periods` counts periods that have passed, `nr_throttled` counts periods in which throttling happened, and `throttled_usec` records throttled time. If `nr_throttled` keeps rising, the quota is biting. Do not read `throttled_usec` as plain clock time, since it can add up time across CPUs.

#### Worked Example B: a real-time spinner in a trace

This is the Entry Prediction as an illustrative, simplified trace. Times are in seconds.

```text
100.000000 sched_wakeup: comm=B pid=812 prio=120 target_cpu=000
100.612000 sched_switch: prev_comm=A prev_pid=700 prev_prio=49 prev_state=R ==>
                         next_comm=B next_pid=812 next_prio=120
100.613000 sched_switch: prev_comm=B prev_pid=812 prev_prio=120 prev_state=S ==>
                         next_comm=A next_pid=700 next_prio=49
```

In these trace lines, a **lower** `prio` number is more urgent. An ordinary thread with nice 0 shows 120. A real-time thread shows $99 - \text{its priority}$, so priority 50 shows 49.

1. **Read the wakeup.** B became runnable on CPU 0 at 100.000. This says nothing yet about running.
2. **Find when B was switched in.** It was at 100.612, so B waited 612 ms.
3. **Ask who had the CPU.** A did, with `prio=49`, which is a real-time value.
4. **Read `prev_state=R`.** A was still runnable, so it did not leave by choice. The fair server pushed it aside.
5. **Read the second switch.** B finished, went to sleep (`S`), and A returned.

The 612 ms depends on where in the reserve's window B woke. [Inference] With the defaults and deferred mode, a wait on the order of 950 ms is the bad case.

#### Try it (disposable virtual machine with at least 2 CPUs)

```bash
# Terminal 1: a real-time spinner on CPU 1, stopped after 20 s
sudo taskset -c 1 chrt -f 60 timeout 20 chrt -f 50 sh -c 'while :; do :; done'

# Terminal 2: run several times while the spinner is active
time taskset -c 1 true
```

`chrt -f 50` means "run as `SCHED_FIFO` priority 50". The `timeout` program gets priority 60 so that it can preempt the spinner and stop it. Expect some runs to take a large fraction of a second. I have not run this on your kernel, so treat the timing as a prediction to test.

---

> [!question] Faded Step 1: quota  
> `cpu.max` = `50000 100000`. Two spinners in this group run on an 8-CPU machine.
>
> - Limit: 50 ms per 100 ms (given).
> - Burn rate: 2 ms of budget per 1 ms of clock (given).
> - **You:** When does the budget empty? How long is the throttled span? How long does work arriving at 70 ms wait?

> [!check]- Answer & Why  
> It empties at $50 / 2 = 25$ ms. The throttled span is $100 - 25 = 75$ ms. Work arriving at 70 ms waits $100 - 70 = 30$ ms.
>
> The 6 other CPUs make no difference. The group lacks **budget**, not a free CPU.

> [!question] Faded Step 2: affinity  
> CPUs 0 to 3 exist. Thread B has mask `0x6` and waits on CPU 1 behind a real-time spinner. CPUs 2 and 3 are idle.
>
> - **You:** Which CPUs may B use? Where can the balancer move it? What changes if the mask is `0x2`?

> [!check]- Answer & Why  
> `0x6` is binary `0110`, so B may use CPUs 1 and 2. The balancer can move it to CPU 2, but not to CPU 3, even though CPU 3 is idle.
>
> With `0x2`, only CPU 1 is allowed. B must wait there for the spinner to stop or for the fair server.

#### Misconception repair

**Wrong idea 1: "A CPU is idle, so nothing can be starved."** [Inference] This is tempting because idle capacity looks like something any waiting thread could use.

| Situation | Idle CPU exists? | Why the thread still waits |
| --- | --- | --- |
| Group out of quota | Yes, possibly all of them | No budget |
| Pinned behind a real-time spinner | Yes | The idle CPU is outside the mask |

An idle CPU helps only a thread that is **allowed there** and **has budget**. So low overall CPU utilization does not clear the scheduler of blame.

**Wrong idea 2: "Set nice to -20 and it will beat the real-time spinner."** Nice changes the weight of a thread **among ordinary threads**. It never lifts a thread into the real-time class. A nice -20 thread and a nice 19 thread both rank below real-time priority 1.

#### Where this model breaks

- **The safeguard is configurable.** Its settings are under `/sys/kernel/debug/sched/fair_server/`. With a CPU's runtime set to 0, a real-time spinner can shut out ordinary threads there indefinitely.
- **Older kernels differ.** They used a throttle whose defaults allowed real-time threads 0.95 s of each 1 s. Distribution kernels and custom settings vary, so check the system in front of you. [kernel](https://www.kernel.org/doc/html/v5.3/scheduler/sched-rt-group.html)
- **Severe slowness can be the symptom.** With the default reserve, starvation by a real-time thread often looks like a program crawling, not a total freeze.
- **The reserve is for ordinary threads only.** It does not rescue a low-priority real-time thread stuck behind a higher one.
- **`cpu.max` limits ordinary threads.** It does not rein in a real-time spinner.
- **Quota arithmetic is approximate.** The kernel hands budget to CPUs in small portions, and the exact moment a running thread stops varies by kernel version. Settings such as `cpu.max.burst` (saving unused quota) and limits on parent groups change the numbers.
- **Migration is not instant.** An allowed idle CPU usually picks up waiting work, but not necessarily at once.

---

### Exit Check (Production & Transfer)

Answer without looking back. Write your reasoning before opening each key.

> [!question] 1. Explain the cause  
> Timer interrupts keep firing. Why can a `SCHED_FIFO` thread at priority 1 still hold a CPU against a nice -20 ordinary thread?

> [!check]- Answer & Why  
> Each interrupt enters the kernel, which may then choose again. The choice is made by class first. A runnable real-time thread outranks every ordinary thread, so the same FIFO thread is picked.
>
> Nice only affects sharing inside the ordinary class. The exception is the fair server's reserve, which by default gives ordinary threads a small part of each second.

> [!question] 2. Transfer: the failing health check  
> A service runs on 8 CPUs with `cpu.max` = `100000 100000`. It has 5 worker threads, all busy with a backlog. A health check request arrives 35 ms into a period, is handled by one of these workers, and must be answered within 50 ms. The machine looks mostly idle.
>
> Does it meet the limit? Would adding CPUs or lowering nice help? Give one change that would.

> [!check]- Answer & Why  
> The budget empties at $100 / 5 = 20$ ms. The group is throttled for the remaining 80 ms. The request waits $100 - 35 = 65$ ms, so it misses the 50 ms limit before it has run at all.
>
> More CPUs do not add budget. Lower nice does not add budget either, because it only changes how CPUs are shared between competing threads.
>
> Raising `cpu.max` to `500000 100000` would work here: 5 threads can use at most $5 \times 100 = 500$ ms per period, so they could no longer run out. The machine must also have that capacity to spare.

> [!question] 3. Transfer: who gets nothing?  
> Three threads are pinned to CPU 2, and none ever blocks:
>
> - X is `SCHED_FIFO` priority 80.
> - Y is `SCHED_FIFO` priority 10.
> - Z is ordinary, nice 0.
>
> Defaults apply, with no special group settings for real-time threads. Estimate each thread's share of CPU 2. What `prio` values would a trace show for X and Y?

> [!check]- Answer & Why  
> X gets about 95%, Z about 5%, and Y gets **nothing**.
>
> The fair server protects time for ordinary threads only, so Z receives the reserve. All remaining time goes to the highest-priority real-time thread, X. Y is outranked by X and is not covered by the reserve. So a real-time thread can end up worse off than an ordinary one.
>
> The trace values are $99 - 80 = 19$ for X and $99 - 10 = 89$ for Y. CPUs other than 2 are irrelevant because all three threads are pinned.

---

### Retention Anchors

**Core primitives**

- **Per-CPU run queue:** where a runnable thread waits.
- **Affinity mask:** which CPUs it may wait and run on.
- **Real-time class:** `SCHED_FIFO` and `SCHED_RR` rank above all ordinary threads.
- **Fair server:** default reserve of 50 ms per 1000 ms per CPU for ordinary threads.
- **Quota and period:** a CPU-time allowance shared by a whole cgroup, refilled each period.

**Causal edges**

- Real-time thread runnable → ordinary threads on that CPU wait, apart from the reserve.
- Quota used up → the group waits for refill, even with idle CPUs.
- Restrictive mask → idle CPUs outside it are useless to that thread.
- More busy threads under the same quota → budget empties sooner → longer stall.

**Boundary conditions**

- The reserve can be changed or disabled, and older kernels use a different mechanism.
- The reserve helps ordinary threads, not lower-priority real-time threads.
- Quota timing is approximate.

**Three questions to ask about any runnable thread that is not running:** Does it have budget? Which CPUs may it use? Who outranks it there?
