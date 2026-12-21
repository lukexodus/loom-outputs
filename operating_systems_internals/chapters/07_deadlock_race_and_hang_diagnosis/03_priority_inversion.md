## Priority Inversion

### Advance Organizer

**Where you are.** This is Chapter 7, which is about diagnosing hangs, races and deadlocks from evidence. In ch07.it01 you learned that a deadlock is a cycle in the wait-for graph, so nobody in the cycle can ever proceed. This unit covers a different kind of stall: **no cycle exists**, every thread is "healthy", and a high-importance thread still waits far longer than the lock it needs should take.

**Refreshers.**

- ch02.it06: a thread waiting for something (a lock, I/O) is *blocked*. It is off the run queue and uses no CPU until the thing it waits for happens.
- ch05.it05: a futex-based lock sleeps in the kernel only when contended. The kernel parks the waiter and wakes it when the holder unlocks.
- ch06.it03: a semaphore is a counter with wait and post, and it does not record *who* posted.

**Setup stated as defaults for this unit.**

- One CPU.
- *Fixed-priority preemptive scheduling*, as in the real-time classes from ch02. At every instant the CPU runs the runnable thread with the highest priority. When a higher-priority thread becomes runnable, it takes the CPU immediately (an involuntary switch for the loser).
- Equal-priority threads never preempt each other, so a running thread keeps the CPU until it finishes or blocks.
- "Priority" means this real-time rank, not nice values or vruntime. We name the ranks **H** (high), **M** (medium) and **L** (low). H beats M beats L.

**New ideas (three).** *Lock ownership*, *priority inversion*, *priority inheritance*.

> [!question] Entry Prediction  
> L runs and locks mutex `m`. H wakes up, preempts L, and calls `lock(m)`, so H blocks. L is the only runnable thread, so it resumes. Now M wakes up. M never touches `m`.
>
> Who runs next, L or M? And does H's total wait depend on how long M computes?
>
> > [!check]- Answer & Why  
> > M runs. M outranks L, and H is *blocked*, so it is not competing for the CPU at all. L stays runnable but is preempted. H's wait therefore includes **all of M's CPU time** plus L's remaining critical section. The scheduler only compares runnable threads, and it does not know that H is waiting on L. If M computes for 10 ms, H waits at least 10 ms more, even though M has nothing to do with H or the lock.

### Concrete-to-Abstract Model

**Concrete case: Mars Pathfinder.** According to a widely circulated account of a talk by a VxWorks engineer, the spacecraft's high-priority bus thread blocked on a mutex held by a low-priority meteorological thread, while a medium-priority communications task also ran. The result, per that account, was that a watchdog timer noticed something was wrong and forced total system resets. The lead of the flight software team gave his own account, and he reports that the team could reproduce the failure in the lab in under 18 hours, after which the inversion was obvious. [Priority Inversion +2](https://lkml.rescloud.iu.edu/9712.3/0017.html)

> **Source note (labeled uncertainty).** The Jones account is a secondhand summary of a talk, and the Reeves message is a first-hand correction from the software lead. They name some tasks differently (for example, which task is "medium"). The mechanism (low-priority holder, high-priority waiter, medium-priority interference) is the same in all the sources I checked. Treat task names as approximate and the mechanism as established.

**Our own traced version.** Same shape, small numbers. L's critical section (the code between `lock(m)` and `unlock(m)`) needs 3 ms of CPU in total. M needs 10 ms of CPU. H needs 1 ms inside the lock.

| Time (ms) | Plain mutex | Mutex with inheritance |
| --- | --- | --- |
| 0–1 | L runs | L runs |
| 1 | L locks `m`; **owner = L** | same |
| 1–2 | L runs in critical section (1 of 3 ms done) | same |
| 2 | H wakes, preempts L | same |
| 3 | H calls `lock(m)`, **blocks** | H blocks; kernel raises L to H's priority |
| 4 | M wakes, preempts L | M wakes, but L now outranks M, so L keeps the CPU |
| 3–4 / 3–5 | L runs 1 ms, then M takes over | L runs until it unlocks at t=5 |
| 4–14 | **M runs 10 ms**; L is runnable but not running | L has already unlocked; H runs 5–7 |
| 14–15 | L finishes its last 1 ms and unlocks at t=15 | M runs 7–17 |
| 15–17 | H finally gets `m` and runs | n/a |
| **H waited** | **12 ms** (t=3 to t=15) | **2 ms** (t=3 to t=5) |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 360" width="100%" role="img" aria-label="Timeline of threads H, M and L with a plain mutex versus with priority inheritance" font-family="sans-serif" font-size="11">  
<title>Priority inversion timeline for H, M, L with and without inheritance (svg_diagram)</title>  
<text x="60" y="16" font-weight="bold" fill="currentColor">A. Plain mutex: H waits 12 ms (t=3 to t=15)</text>  
<text x="50" y="42" text-anchor="end" fill="currentColor">H</text>  
<text x="50" y="70" text-anchor="end" fill="currentColor">M</text>  
<text x="50" y="98" text-anchor="end" fill="currentColor">L</text>  
<rect x="116" y="28" width="28" height="20" fill="`#4C8BF5`" />  
<rect x="144" y="28" width="336" height="20" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<rect x="480" y="28" width="56" height="20" fill="`#4C8BF5`" />  
<rect x="172" y="56" width="280" height="20" fill="`#4C8BF5`" />  
<rect x="60" y="84" width="56" height="20" fill="`#4C8BF5`" />  
<rect x="144" y="84" width="28" height="20" fill="`#4C8BF5`" />  
<rect x="452" y="84" width="28" height="20" fill="`#4C8BF5`" />  
<rect x="88" y="108" width="392" height="4" fill="currentColor" opacity="0.5" />  
<line x1="88" y1="24" x2="88" y2="124" stroke="currentColor" stroke-dasharray="2 3" opacity="0.6" />  
<line x1="144" y1="24" x2="144" y2="124" stroke="currentColor" stroke-dasharray="2 3" opacity="0.6" />  
<line x1="480" y1="24" x2="480" y2="124" stroke="currentColor" stroke-dasharray="2 3" opacity="0.6" />  
<line x1="60" y1="124" x2="536" y2="124" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="60" y="138">0</text><text x="116" y="138">2</text><text x="172" y="138">4</text><text x="228" y="138">6</text><text x="284" y="138">8</text><text x="340" y="138">10</text><text x="396" y="138">12</text><text x="452" y="138">14</text><text x="508" y="138">16</text>  
<text x="88" y="152">L locks</text><text x="144" y="152">H blocks</text><text x="480" y="152">unlock</text>  
</g>  
<text x="548" y="138" fill="currentColor">ms</text>  
<text x="60" y="191" font-weight="bold" fill="currentColor">B. Inheritance: H waits 2 ms (t=3 to t=5)</text>  
<text x="50" y="217" text-anchor="end" fill="currentColor">H</text>  
<text x="50" y="245" text-anchor="end" fill="currentColor">M</text>  
<text x="50" y="273" text-anchor="end" fill="currentColor">L</text>  
<rect x="116" y="203" width="28" height="20" fill="`#4C8BF5`" />  
<rect x="144" y="203" width="56" height="20" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<rect x="200" y="203" width="56" height="20" fill="`#4C8BF5`" />  
<rect x="256" y="231" width="280" height="20" fill="`#4C8BF5`" />  
<rect x="60" y="259" width="56" height="20" fill="`#4C8BF5`" />  
<rect x="144" y="259" width="56" height="20" fill="`#F59E0B`" />  
<rect x="88" y="283" width="112" height="4" fill="currentColor" opacity="0.5" />  
<line x1="88" y1="199" x2="88" y2="299" stroke="currentColor" stroke-dasharray="2 3" opacity="0.6" />  
<line x1="144" y1="199" x2="144" y2="299" stroke="currentColor" stroke-dasharray="2 3" opacity="0.6" />  
<line x1="200" y1="199" x2="200" y2="299" stroke="currentColor" stroke-dasharray="2 3" opacity="0.6" />  
<line x1="60" y1="299" x2="536" y2="299" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="60" y="313">0</text><text x="116" y="313">2</text><text x="172" y="313">4</text><text x="228" y="313">6</text><text x="284" y="313">8</text><text x="340" y="313">10</text><text x="396" y="313">12</text><text x="452" y="313">14</text><text x="508" y="313">16</text>  
<text x="88" y="327">L locks</text><text x="144" y="327">H blocks</text><text x="200" y="327">unlock</text>  
</g>  
<text x="548" y="313" fill="currentColor">ms</text>  
<rect x="60" y="340" width="14" height="10" fill="`#4C8BF5`" /><text x="80" y="349" fill="currentColor">running</text>  
<rect x="140" y="340" width="14" height="10" fill="none" stroke="currentColor" stroke-dasharray="3 2" /><text x="160" y="349" fill="currentColor">blocked on m</text>  
<rect x="260" y="340" width="14" height="10" fill="`#F59E0B`" /><text x="280" y="349" fill="currentColor">L at inherited priority</text>  
<rect x="430" y="342" width="14" height="4" fill="currentColor" opacity="0.5" /><text x="450" y="349" fill="currentColor">m held</text>  
</svg>

**Now the three ideas, each pinned to the trace.**

- **Lock ownership.** A mutex *remembers which thread currently holds it* (L, from t=1), and only that thread may unlock it. The kernel can look up "who is H waiting on?" only because the owner is recorded.
- **Priority inversion.** H is the most important thread, but from t=4 to t=14 a *less* important thread (M) runs while H waits. The ordering the scheduler is supposed to enforce is inverted. It happens when three things line up: a low-priority owner, a high-priority waiter, and a medium-priority thread that does not use the lock.
- **Priority inheritance.** While L owns a lock that H waits on, the kernel runs L *as if it had H's priority*. When L unlocks, it drops back to its own priority. Pathfinder's account says the fix was exactly this: the mutex had been created with inheritance turned off, and turning it on would have let the low-priority thread run above the medium-priority one. The lead engineer likewise describes the change as flipping a creation flag on the semaphore to enable inheritance. [rescloud.iu.edu](https://lkml.rescloud.iu.edu/9712.3/0017.html)[cs.unc.edu](https://www.cs.unc.edu/~anderson/teach/comp790/papers/mars_pathfinder_long_version.html)

**Invariant.** Let $r$ be L's remaining critical-section CPU time when H blocks, and $c$ the total CPU time that medium threads consume while H waits. On one CPU:

$$
W_{\text{plain}} = r + c \qquad\qquad W_{\text{inherit}} = r
$$

In the trace, $r = 2$ ms and $c = 10$ ms, so 12 ms versus 2 ms. Inheritance does not make H's wait zero. It makes the wait **bounded by the length of the critical section**, rather than by whatever unrelated threads decide to do. The original inheritance protocols come from the real-time literature (Sha, Rajkumar and Lehoczky, IEEE Transactions on Computers, 1990). [cs.cmu.edu](https://www.cs.cmu.edu/~rajkumar/mars.html)

**Why this is not a deadlock.** Draw the wait-for graph at t=5 in trace A: H → L, and L waits for nothing, only for the CPU. There is no cycle, so the stall ends once M finishes. What makes it dangerous is that the end time is controlled by M, which has no relationship to H. A watchdog that expects H every few milliseconds sees a hang.

**Evidence-to-mechanism reading (spiral from ch02.it07).** In trace A between t=4 and t=14:

- H is *blocked*, not starved. It is not runnable.
- L is *starved while holding a lock*: it is runnable but not running, so it shows large run-queue latency.
- M is running normally.

The thread suffering visible damage (H) and the thread that is starved (L) are different threads. That is why the symptom is easy to misread.

### Worked → Faded Practice + Misconception Repair

**Worked example (full causal rationale).** L owns `m` and has 4 ms of critical section left when H blocks at t=10. M1 wakes at t=11 and needs 5 ms. M2 wakes at t=12 and needs 5 ms. Neither M uses `m`. Equal priority means no preemption among M threads.

*Plain mutex*

1. t=10–11: only L is runnable, so L runs 1 ms (3 ms left). *Rationale:* H is blocked, and nothing outranks L yet.
2. t=11: M1 wakes and outranks L, so L is preempted. M1 runs 11–16. *Rationale:* fixed-priority preemption compares only runnable threads.
3. t=12: M2 wakes, but it equals M1, so it waits. At t=16 M1 finishes and M2 runs 16–21.
4. t=21–24: L finally runs its last 3 ms and unlocks at t=24. H resumes.
5. $W_{\text{plain}} = 24 - 10 = 14$ ms, which matches $r + c = 4 + (5+5)$.

*With inheritance.*

1. At t=10 L is boosted to H's priority.
2. M1 (t=11) and M2 (t=12) cannot preempt L. L runs 10–14 and unlocks at t=14.
3. H resumes at t=14. $W_{\text{inherit}} = 4$ ms $= r$.

**Faded practice.** Same shape, new numbers. L owns `m` with 3 ms of critical section left when H blocks at t=20. M1 wakes at t=21 and needs 8 ms. M2 wakes at t=22 and needs 6 ms. Compute H's wait with a plain mutex and with inheritance. Fill in the steps yourself.

> [!question]  
> What is $W_{\text{plain}}$, and what is $W_{\text{inherit}}$? Which terms of $r + c$ appear in each?
>
> > [!check]- Answer & Why  
> > *Plain:* L runs 20–21 (2 ms left). M1 runs 21–29 (8 ms). M2 runs 29–35 (6 ms). L runs 35–37 and unlocks. H waits 37 − 20 = **17 ms** $= r + c = 3 + (8 + 6)$. Both mediums fully run inside the window because each outranks L.  
> > *Inheritance:* L is boosted at t=20, runs 20–23, unlocks. $W = $ **3 ms** $= r$. The mediums run later, after H, at their own priorities.

**Misconception repair.**

*Likely misconception ([Inference] about what learners tend to believe):* "A medium-priority thread can never delay a high-priority one, because the scheduler always prefers the higher priority."

*Refutation.* The rule is true about **runnable** threads. At t=3 H stops being runnable, because it is blocked on L's lock. From then on, H's progress depends on L, and L's priority is what the scheduler sees. A thread ranked between L and H can therefore run ahead of H's real work, as M did from t=4 to t=14. The rule that "H beats M" holds only while H is on the run queue.

*Second misconception:* "Priority inversion is a kind of deadlock." There is no cycle in the wait-for graph, and the stall does end on its own. Its length is just not bounded by anything that H or L controls.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Diagnose a trace (constructed for this unit, not real kernel output)  
> One CPU, plain mutex `m`, ranks H > M > L.
>
> 
>
```
t=0   L: lock(m) ok (owner L)
t=0–1 L runs (1 of 4 ms critical section done)
t=1   H wakes, preempts L
t=2   H: lock(m) blocks (owner L)
t=2–3 L runs (2 of 4 ms done)
t=3   M wakes, preempts L
t=3–9 M runs
t=9   M sleeps; L runs 9–11 (4 of 4 ms done)
t=11  L: unlock(m); H runs
```
>
> (a) How long did H wait, and how does that split into $r$ and $c$? (b) Which thread is blocked and which is starved? (c) Why is there no deadlock? (d) How long would H wait with inheritance, and what exactly must the kernel know to do the boost?
>
> > [!check]- Answer & Why  
> > (a) H waited from t=2 to t=11, so **9 ms**. At t=2, L had done 1 of 4 ms, so $r = 3$ ms. M ran 6 ms, so $c = 6$ ms, and 3 + 6 = 9.  
> > (b) H is *blocked* on `m` (not runnable). L is *starved*: runnable but kept off the CPU by M from t=3 to t=9. This is the same starved-versus-blocked distinction from ch02.it07.  
> > (c) The wait-for graph has H → L and L waits for nothing, so there is no cycle. L can finish as soon as it gets the CPU.  
> > (d) With inheritance, L runs 2–5 (3 ms) and unlocks at t=5, so H waits **3 ms** $= r$. The kernel must know **who owns `m`**. That is lock ownership: without a recorded owner, it cannot find L to boost.

> [!question] Exit Check 2: Transfer to a boundary  
> A system guards a pool of 2 identical buffers with a plain counting semaphore initialized to 2. L1 and L2 (both low priority) each hold one buffer, so the count is 0. H calls `wait` and blocks. M then wakes and runs a long computation.
>
> (a) Can priority inheritance, as defined in this unit, rescue H? (b) Name one design change that gives H a bounded wait.
>
> > [!check]- Answer & Why  
> > (a) **No, not in the form defined here.** Inheritance requires the kernel to name an owner to boost. A counting semaphore records only a number, and *any* thread may post it, so there is no owner to look up. Here two threads each hold a permit, and either one's post would wake H. Boosting both, or guessing one, would not be justified by what the semaphore tells the kernel. This is why the boundary is "inheritance needs a known owner".  
> > (b) Options: give each buffer its own *owner-tracking mutex* with inheritance enabled, or restructure so H never waits on a resource that low-priority threads hold (for example, a separate buffer set reserved for H). On Linux, the pthread API for the first option is the `PTHREAD_PRIO_INHERIT` mutex protocol, which is backed by priority-inheriting futexes. [Unverified in this unit's sources: I did not check the man pages here, so confirm with `man pthread_mutexattr_setprotocol` and `man futex`.] The three-state futex lock word from ch05.it05 holds only a state number, not an owner's thread ID. That is plausibly why a *separate* priority-inheriting variant exists, but that reasoning is my [Inference], not a checked fact.

### Retention Anchors

**Core primitives**

- **Lock ownership:** the lock records which thread holds it, and only that thread unlocks.
- **Priority inversion:** H waits on a lock owned by L while a thread of intermediate priority (M) runs. M does not need the lock.
- **Priority inheritance:** the owner temporarily runs at the highest waiter's priority, then returns to its own priority at unlock.

**Causal edges**

- H blocks on a lock → H leaves the run queue → the scheduler sees only L's priority → M can preempt L → L cannot reach `unlock` → H keeps waiting.
- Inheritance raises L's effective priority → M cannot preempt L → L finishes the critical section → $W = r$ instead of $r + c$.
- Unbounded wait + watchdog that expects timely progress → looks like a hang or triggers a reset (as in the Pathfinder accounts).

**Boundary conditions**

- **Not a deadlock:** no cycle in the wait-for graph, and the stall does end, but its length is controlled by unrelated threads.
- **Owner required:** a plain counting semaphore has no owner, so inheritance cannot apply to it.
- **Bound, not elimination:** H still waits for the rest of L's critical section ($r$).
- **Owner must be runnable:** if L is itself blocked on something else (for example, sleeping on I/O), boosting its priority does not make it run. [Inference] H waits for that event too.
- **One-CPU formulas:** $W = r + c$ assumes one CPU. On several CPUs the same pattern appears when every CPU available to L is occupied by threads that outrank it. [Inference, from the scheduling rule; not traced in this unit.]
- **Mechanism, not default:** in the Pathfinder accounts the inheritance option existed but was off for the mutex in question.
