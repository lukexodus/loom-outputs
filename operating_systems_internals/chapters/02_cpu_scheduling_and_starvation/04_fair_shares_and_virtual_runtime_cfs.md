## Fair Shares and Virtual Runtime (CFS)

### Advance Organizer

**Where you are.** In ch02.it02 you saw that round-robin gives every runnable thread an equal time slice in turn. In ch02.it03, MLFQ moved threads between priority queues based on their behaviour, and it needed a periodic boost so low queues were not ignored forever. Both approaches are about *who goes next*.

**Prerequisite refreshers.**

- *Round-robin:* each runnable thread gets one slice, then goes to the back of the line, so shares are always equal.
- *Ordered tree (ch00.it08):* a tree that keeps keys sorted, so the leftmost node always holds the smallest key and is found without scanning every node.

**The problem this unit solves.** Sometimes you want unequal but *predictable* shares. A video encoder might deserve three times the CPU of a background indexer, and neither should be locked out. Linux's Completely Fair Scheduler (CFS) answers with one number per thread and one rule: *always run whoever has received the least so far, measured fairly*.

**Three new ideas, defined as they appear:**

1. **Weight and nice value:** a thread's claim on the CPU.
2. **Virtual runtime (vruntime):** a per-thread score of "how much CPU it has had, adjusted for weight."
3. **Smallest-vruntime selection:** the scheduler's only decision rule.

**Setup used throughout.**

- One CPU.
- Every task is always runnable (never blocks).
- Each pick runs a fixed 2 ms slice. This is a simplification, since real kernels compute slice lengths dynamically.
- If two tasks tie, the alphabetically first runs. This is a stated default, not a kernel guarantee.

> [!question] Entry Prediction  
> Two CPU-bound tasks share one CPU. Task A has the default priority (nice 0). Task B is "niced" to nice 5, meaning it asked to be treated as less important. Both are always runnable. Over one second, which outcome do you predict?  
> (a) B gets 0% because A always outranks it.  
> (b) B gets a tiny sliver, around 1%.  
> (c) B gets roughly a quarter of the CPU, and A the rest.  
> Commit to one and write one sentence on why.
>
> > [!check]- Answer & Why  
> > **(c).** With the standard Linux weights, A gets about 75% and B about 25%. Choice (a) is the MLFQ-style intuition that a higher priority level always wins. In CFS, a lower priority does not mean "wait until the higher one is done." It means "accumulate your score faster," so you are chosen less often but never shut out. The rest of the unit builds that mechanism.

### Concrete-to-Abstract Model

#### Concrete: a score that rises faster for light tasks

Suppose every task carries a **weight**, a number saying how big its entitled share is. A task with twice the weight deserves twice the CPU. Users never set weights directly. They set a **nice value** from $-20$ to $19$, and the kernel looks the weight up in a fixed table. Lower nice means more weight. Each step of nice changes the weight by about 25%.

| nice | $-20$ | $-5$ | $0$ | $5$ | $10$ | $19$ |
| --- | --- | --- | --- | --- | --- | --- |
| weight | 88761 | 3121 | 1024 | 335 | 110 | 15 |

Nice 0 is the reference point, with weight $1024$.

The **virtual runtime** (vruntime) is a running total, in ms, that starts at 0. Each time a task runs for $t$ ms of real time, its vruntime grows by

$$
\Delta v = t \times \frac{1024}{w}
$$

where $w$ is its weight.

- A weight-1024 task grows its score at 1 per real ms.
- A task with double the weight grows at half that rate.
- A task with half the weight grows at double that rate.

The scheduler then does one thing: **pick the runnable task with the smallest vruntime.** Equal scores mean equal treatment, and a lagging score means the task is owed CPU.

#### Structural view

Runnable tasks sit in an ordered tree keyed by vruntime. This is the tree from ch00.it08, so the leftmost node is the minimum and is found immediately. When the running task's slice ends, its vruntime is updated and it is reinserted at its new position.

```mermaid
graph TD
    C["C: vruntime 7"] --> B["B: vruntime 4"]
    C --> D["D: vruntime 9"]
    B --> A["A: vruntime 2 (leftmost = next pick)"]
```

*Figure: Tasks ordered by vruntime. The leftmost node has received the least weighted CPU, so it runs next.*

#### Invariant

> **Smallest-vruntime selection keeps all runnable tasks' scores within about one slice of each other. If the scores stay level, then each task's real time is proportional to its weight.**

Why proportional: if a weight-$w$ task has run $t$ real ms, its score is $t \times 1024/w$. Equal scores therefore give $t \propto w$. So for task $i$ among always-runnable tasks:

$$
\text{share}_i = \frac{w_i}{\sum_j w_j}
$$

Check with the entry prediction: nice 0 versus nice 5 gives $1024/(1024+335) \approx 75.3\%$ and $335/1359 \approx 24.7\%$.

### Worked → Faded Practice + Misconception Repair

#### Worked example (toy weights for easy arithmetic)

Task A has weight $2048$ and task B has weight $1024$, with 2 ms slices:

- A's increment per slice: $2 \times 1024/2048 = 1$.
- B's increment per slice: $2 \times 1024/1024 = 2$.

Both start at vruntime 0.

| Pick # | A before | B before | Rule applied | Runs | A after | B after |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | tie → A (default) | A | 1 | 0 |
| 1 | 1 | 0 | $0 < 1$ → B | B | 1 | 2 |
| 2 | 1 | 2 | $1 < 2$ → A | A | 2 | 2 |
| 3 | 2 | 2 | tie → A | A | 3 | 2 |
| 4 | 3 | 2 | $2 < 3$ → B | B | 3 | 4 |
| 5 | 3 | 4 | $3 < 4$ → A | A | 4 | 4 |

The state after pick 5 is $(4,4)$, which is just the state after pick 2, $(2,2)$, with every score shifted by 2. So the pattern **A, B, A** repeats forever. In every three picks (6 ms), A runs 4 ms and B runs 2 ms, giving shares of $2/3$ and $1/3$. This matches the formula: $2048/3072 = 2/3$.

#### Faded example

Now X has weight $1024$ and Y has weight $4096$, with 2 ms slices. Their per-slice increments are $2$ for X and $0.5$ for Y. The first rows are done for you:

| Pick # | X before | Y before | Runs | X after | Y after |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | X (tie) | 2 | 0 |
| 1 | 2 | 0 | Y | 2 | 0.5 |
| 2 | 2 | 0.5 | ? | ? | ? |

> [!question] Faded Step  
> Continue until the state first returns to a tie, then state the repeating pick pattern and the shares of X and Y.
>
> > [!check]- Answer & Why  
> > Y keeps winning while $Y < X = 2$. Y's score goes $0.5 \to 1 \to 1.5 \to 2$, so Y runs at picks 1, 2, 3, 4 (four times). Then it is $(2,2)$, a tie, and X runs. The pattern is **X, Y, Y, Y, Y**, repeating. X's share is $1/5 = 20\%$ and Y's is $80\%$. This matches $1024:4096 = 1:4$. The key causal step is that the heavy task's score climbs slowly, so it is the minimum more often.

#### Misconception repair

**Misconception [Inference]:** "A niced task never runs while a higher-weight task is runnable."

**Refutation.** Look at the worked table. B, the lighter task, ran at pick 1 even though A was runnable. A's score rose to 1, while B stood at 0, so B was the minimum. A heavier task's score also rises. It cannot stay below a lighter task's score forever, because every time it runs it climbs, and eventually it passes the waiting task. A niced task's score does rise faster, so it gets picked less often. It is never excluded. This differs from the top MLFQ queue, where level alone decides. Weight changes the *rate* of a score. It does not change the *rank order*.

**Boundary conditions.** The share formula holds only when:

- the tasks stay runnable,
- they compete at the same level (same scheduling class and same group), and
- they share one CPU.

If a task blocks for I/O, it leaves the comparison, so it receives less than its formula share while others receive more. How a task's score is set when it wakes up is the topic of the next unit.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In two or three sentences, explain why a nice 19 task (weight 15) sharing one CPU with a nice 0 task (weight 1024), both always runnable, still gets some CPU time. Include what happens to the nice 0 task's vruntime while the nice 19 task waits.
>
> > [!check]- Answer & Why  
> > Every time the nice 0 task runs, its vruntime rises, at 1 per real ms. The waiting nice 19 task's score stays fixed. Eventually the nice 0 task's score passes the nice 19 task's score, and the nice 19 task becomes the minimum and is picked. Its share is only $15/1039 \approx 1.4\%$, but it is not zero. The key point is that weight sets the *rate* of score growth, and the minimum rule guarantees every runnable task is eventually the minimum.

> [!question] Exit Check 2: Novel trace  
> Three always-runnable tasks, P (weight 1024), Q (weight 1024) and R (weight 2048), have 2 ms slices and all start at vruntime 0. Ties go to the alphabetically first task. (a) What are the per-slice vruntime increments? (b) List the first 8 picks. (c) What is each task's CPU share?
>
> > [!check]- Answer & Why  
> > (a) P: $2$, Q: $2$, R: $2 \times 1024/2048 = 1$.  
> > (b) Pick 1 is P, with scores $(2,0,0)$. Pick 2 is Q, with scores $(2,2,0)$. Pick 3 is R, with $(2,2,1)$. Pick 4 is R again, since $1 < 2$, with $(2,2,2)$. Then it is a tie and P runs: $(4,2,2)$. Then Q: $(4,4,2)$. Then R: $(4,4,3)$. Then R: $(4,4,4)$. The sequence is **P, Q, R, R, P, Q, R, R**.  
> > (c) In each repeat of 4 picks, P runs once, Q runs once, and R runs twice. So the shares are $25\%$, $25\%$ and $50\%$, which matches $1024:1024:2048$. R is picked twice as often because its score rises half as fast.

> [!question] Exit Check 3: Boundary  
> In Exit Check 2, suppose Q spends half its time blocked on disk I/O. Does Q still get exactly 25% of the CPU? Why or why not?
>
> > [!check]- Answer & Why  
> > No. The 25% figure assumes all three tasks are always runnable. While Q is blocked, it is not in the tree and cannot be picked. P and R share the CPU in a $1024:2048$ ratio during that time. Q's total CPU is therefore below its formula share, and P and R both get more. The formula predicts shares among tasks that are *currently runnable*.

### Retention Anchors

**Core primitives**

- **Weight:** looked up from the nice value. Lower nice means more weight, and each nice step is about 25%.
- **vruntime:** a score that grows by $t \times 1024/w$ for $t$ real ms run.
- **Selection rule:** run the runnable task with the smallest vruntime. This is the leftmost node of the ordered tree.

**Causal edges**

- Higher weight → slower score growth → minimum more often → larger CPU share.
- Equal scores among always-runnable tasks → real time proportional to weight → $\text{share}_i = w_i/\sum w_j$.
- Every runnable task's score is eventually the minimum, so weight alone never causes starvation among always-runnable tasks.

**Boundary conditions**

- Shares hold only for tasks that stay runnable, compete at the same level, and share one CPU.
- Blocking removes a task from the comparison. The next unit covers how a waking task's score is set.
- The fixed 2 ms slice and the alphabetical tie-break are teaching simplifications.

**Spiral links**

- *Ordered trees (ch00.it08):* the leftmost-minimum property is what makes the pick cheap.
- *MLFQ (ch02.it03):* MLFQ steers by level and boosts to prevent starvation. CFS steers by a continuously updated score, so no boost is needed.
