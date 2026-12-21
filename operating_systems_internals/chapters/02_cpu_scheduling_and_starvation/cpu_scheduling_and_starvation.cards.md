---
deck: Learning::operating_systems_internals
tags: [weave, ch02]
status: draft
---

Q: [Scheduling / Metrics] A task arrives at 10 ms, first runs at 14 ms, is later preempted, and finishes at 30 ms. It runs for 8 ms in total and never blocks. What is its waiting time?

A: 12 ms (20 ms turnaround − 8 ms running).

Extra: Waiting includes every runnable, not-running interval, not just the 4 ms before the first run.

---

Q: [Scheduling / Metrics] Why can a task with a very low response time still have a very high waiting time?

A: Response time measures only the gap before the first run. The task can be kept off the CPU many times afterwards.

Extra: For a finished task, response ≤ waiting, with no guarantee that the two are close.

---

Q: [Scheduling / Metrics] A task spends 40 ms asleep on a disk read. Does that time count toward waiting time, turnaround time, or both?

A: Turnaround only.

Extra: Waiting means runnable but not running; a blocked task could not use a CPU even if one were free.

---

Q: [Scheduling / Utilization] A 4-core machine records 300 core-ms of busy time in a 100 ms window. What is its utilization?

A: 75%.

Extra: Divide by cores × window (400 core-ms), not by the window alone.

---

Q: [Scheduling / Reporting] Why can leaving unfinished tasks out of a latency report make a starving scheduler look good?

A: The tasks delayed the most may be exactly the ones that never finished.

Extra: Report the maximum wait and the unfinished tasks alongside the average.

---

Q: [FIFO / Convoy Effect] Why does running a long job ahead of several short ones raise average turnaround?

A: Each short job has to wait through the whole long job, so one long delay is counted many times.

Extra: This is the convoy effect of FIFO's run-to-completion rule.

---

Q: [SJF / Application] Jobs of 10 ms, 1 ms and 1 ms arrive together on one core. What is the average turnaround under SJF?

A: 5 ms (finish times 1, 2 and 12 ms).

Extra: FIFO with the 10 ms job first would average 11 ms.

---

Q: [Round-Robin / Switch Cost] With a 1 ms slice and a 0.25 ms context switch after every slice, what fraction of CPU time does useful work?

A: 80% (1 ÷ 1.25).

Extra: A shorter slice usually improves response time but spends more of the CPU on switching.

---

Q: [Round-Robin vs FIFO] Two 10 ms jobs arrive together. Which gives the lower average turnaround, FIFO or round-robin with a 1 ms slice and no switch cost?

A: FIFO: 15 ms, against 19.5 ms for round-robin.

Extra: Interleaving equal-length jobs delays the first finisher without helping the second.

---

Q: [SJF / Boundary] What information does SJF require that a general-purpose kernel does not have?

A: How long each job will run.

Extra: The kernel can observe past behaviour, which is what MLFQ learns from.

---

Q: [MLFQ / Slice vs Allotment] How does a job's allotment differ from its time slice?

A: A slice limits one turn; the allotment limits total CPU time used at one queue level.

Extra: Using up the allotment demotes the job, even if it got there over many short turns.

---

Q: [MLFQ / Gaming] The slice is 5 ms and the allotment is 10 ms. A job repeatedly runs 4 ms and then blocks. During which turn is it demoted, assuming no boost?

A: The third turn, when its total reaches 10 ms.

Extra: Blocking does not reset the allotment count.

---

Q: [MLFQ / Starvation] Why is a periodic boost still needed when allotments already demote CPU-heavy jobs?

A: A steady stream of new or higher-level jobs can keep lower queues from ever running.

Extra: A boost moves all jobs up and resets their counts.

---

Q: [CFS / vruntime] A task with weight 2048 runs for 6 real ms. How much does its `vruntime` increase?

A: 3 ms (6 × 1024 / 2048).

Extra: A heavier task's score grows more slowly.

---

Q: [CFS / Weights] Why does a higher-weight task receive more CPU time under a smallest-`vruntime` rule?

A: Its `vruntime` grows more slowly, so it is the minimum more often.

Extra: Lower nice means higher weight, about 25% more per nice step.

---

Q: [CFS / Boundary] Two always-runnable tasks with weights 2048 and 1024 each have their own otherwise idle CPU. Why don't they split CPU time 2:1?

A: They are not competing for the same CPU, so each can use a whole one.

Extra: $w_i/\sum w_j$ applies to runnable tasks competing at the same level on one CPU.

---

Q: [CFS vs MLFQ / Starvation] Why does the CFS model need no priority boost among always-runnable tasks?

A: Waiting tasks keep their scores while running tasks' scores rise, so each waiting task eventually becomes the minimum.

Extra: This does not protect ordinary tasks from higher scheduling classes or quota throttling.

---

Q: [EEVDF / Lag] $V = 100$ and a thread's `vruntime` is 104. Is the thread eligible?

A: No. Its lag is −4, so it has run ahead.

Extra: Eligible means lag $= V - v \ge 0$.

---

Q: [CFS vs EEVDF] How does EEVDF's choice of the next fair task differ from CFS's?

A: CFS picks the smallest `vruntime`; EEVDF picks the earliest virtual deadline among eligible tasks.

Extra: Check the kernel version before assuming either rule.

---

Q: [EEVDF / Slice] Why does requesting a shorter slice tend to get a thread served sooner without raising its long-run share?

A: A shorter slice gives an earlier virtual deadline but leaves the thread's weight unchanged.

Extra: The thread must still be eligible to be picked.

---

Q: [EEVDF / Wakeups] A thread sleeps for an hour. Why is it not owed an hour of CPU time when it wakes?

A: Placement rebuilds its `vruntime` from the current $V$ and its saved lag; sleep duration adds no credit.

Extra: Otherwise a long sleeper could monopolize the CPU after waking.

---

Q: [EEVDF / Delayed Dequeue] On Linux 6.12+, why can a thread that goes to sleep with negative lag remain on the run queue for a while?

A: So its debt can shrink as other threads run.

Extra: It is still asleep and is not given CPU time to run its code.

---

Q: [Wakeups / Preemption] A trace shows a thread woken but not switched in at once. Why is this not by itself proof of starvation?

A: Preemption settings can place the switch after the wakeup.

Extra: Judge the measured run-queue latency and whether it keeps growing.

---

Q: [Affinity / Application] A runnable thread is allowed only on busy CPU 0 while CPUs 1–7 are idle. Why does it keep waiting?

A: Its affinity mask forbids it from running on the idle CPUs.

Extra: Idle capacity helps a thread only if it is allowed to use it.

---

Q: [cgroup Quota / Application] A group has a 100 ms quota per 100 ms period. Four busy threads run on four CPUs from a full budget. About how long is the group stalled in each period?

A: About 75 ms (the shared budget is gone after 25 ms).

Extra: The threads wait for the refill even if other CPUs are idle.

---

Q: [Real-Time / Fair Server] On Linux 6.12+ with default settings, a `SCHED_FIFO` thread never sleeps. How much time is reserved for ordinary threads on that CPU?

A: 50 ms in every 1000 ms.

Extra: The reserve can be changed or disabled, and older kernels use a different mechanism.

---

Q: [Real-Time / Boundary] Why doesn't the fair server rescue a low-priority `SCHED_FIFO` thread stuck behind a higher-priority one?

A: The reserve is for ordinary threads, not real-time threads.

Extra: Preventing one kind of starvation does not prevent starvation within the real-time class.

---

Q: [Diagnosis / Blocked vs Starved] A thread has made no progress for 5 s. What scheduler state separates starvation from blocking?

A: A starved thread is runnable and passed over; a blocked thread is waiting for an event.

Extra: A long ready wait can be severe delay without being unbounded starvation.

---

Q: [Diagnosis / Finite Traces] A recording ends while a thread has been runnable but not running for 3 s. What can you claim about that wait?

A: It lasted at least 3 s.

Extra: A finite trace cannot prove "forever," and missing events can weaken what it shows.

---

Q: [Diagnosis / Confirmation] A trace suggests a cgroup is being throttled. What evidence would you check to confirm it?

A: The group's quota setting (`cpu.max`) and throttling counters (`cpu.stat`), assuming cgroup v2.

Extra: The trace shows the gap; configuration and counters support the proposed cause.
