## MLFQ: Learning from Behaviour

### Advance Organizer

**Goal.** You will hand-trace a scheduler called **MLFQ** (Multi-Level Feedback Queue), make it starve a job, and then repair it.

**What you already have**

- *Structs, the Heap, and a FIFO Queue:* a first-in, first-out (FIFO) queue adds at the tail and removes from the head.
- *FIFO, Shortest-Job, and Round-Robin:* running short jobs first helps turnaround time (finish − arrival), and taking turns in time slices helps response time (first run − arrival).

**When this procedure applies.** The scheduler must choose among ready jobs without knowing how long any of them will run.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| I/O (input/output) | Waiting for something outside the CPU, such as a keypress or a disk |
| CPU burst | One stretch of computing between two waits |
| Interactive job | Short bursts with frequent waits, such as a text editor |
| CPU-bound job | Long stretches of computing, such as compressing a video |
| Priority | A rank that decides who is chosen first |
| Starvation | A job is ready to run, but the scheduler keeps passing it over with no limit on how long |

> [!question] Entry Prediction  
> A scheduler has a high rank and a low rank. It always runs high-ranked jobs first. It moves a job down **only if** the job uses a whole 10 ms time slice without stopping.
>
> Job G computes for 9 ms, waits 1 ms for I/O, and repeats forever. Job A is a long calculation already in the low rank. What fraction of the CPU does A get?

> [!check]- Answer & Why  
> A gets **10%**. G never uses a whole slice, so it never moves down. A can run only during G's 1 ms waits, which is 1 ms out of every 10 ms.
>
> The rule was meant to identify interactive jobs. G uses 90% of the CPU while looking interactive to the rule.

---

### Conceptual Why + Worked Example

#### Why use behaviour?

Shortest-job scheduling needs run lengths in advance. MLFQ does **not** have them. It also does not know which jobs are interactive.

When a text editor and a video compressor arrive, the scheduler records the same thing for both: top rank, no CPU used yet. It learns the difference only by watching what they do.

So MLFQ starts by treating each new job as if it might be short. A job that keeps consuming CPU loses rank.

#### The three new ideas

1. **Multiple priority queues.** There is one FIFO queue per rank. Here Q2 is the top, Q1 the middle and Q0 the bottom.
2. **Demotion after using an allotment.** An **allotment** is the total CPU time a job may use at one level. It adds up across separate runs. When it is used up, the job moves down one level.
3. **Periodic priority boost.** Every $S$ milliseconds, all jobs return to Q2.

Keep two timers separate. The **time slice** limits one turn. The **allotment** limits the total of all turns at a level.

#### The rules

| Rule | Statement |
| --- | --- |
| 1 | A ready job in a higher queue runs before any job in a lower queue. |
| 2 | Jobs in the same queue take turns (round-robin). |
| 3 | A new job enters Q2. |
| 4 | A job that uses up its allotment moves down one level, even if it used it in small pieces. |
| 5 | Every $S$ ms, move all jobs to Q2. |

```mermaid
flowchart TD
    N["New job"] -->|"enters at the top"| Q2["Q2: top queue"]
    Q2 -->|"allotment used up"| Q1["Q1: middle queue"]
    Q1 -->|"allotment used up"| Q0["Q0: bottom queue"]
    Q1 -.->|"boost every S ms"| Q2
    Q0 -.->|"boost every S ms"| Q2
```

#### The same rules as C

```c
struct job   { int pid; int level; int used_ms; struct job *next; };
struct queue { struct job *head, *tail; };
struct queue q[3];                      /* q[2] is the top */

struct job *pick_next(void) {
    for (int lv = 2; lv >= 0; lv--)     /* rule 1: highest first */
        if (q[lv].head != NULL)
            return dequeue(&q[lv]);     /* rule 2: take the head */
    return NULL;                        /* nothing is ready */
}

void charge(struct job *j, int ran_ms) {
    j->used_ms += ran_ms;               /* rule 4: add up all runs */
    if (j->used_ms >= ALLOT_MS) {
        if (j->level > 0) j->level--;
        j->used_ms = 0;
    }
}
```

The kernel can regain the CPU when a timer interrupt arrives or the job makes a system call that blocks. Those are the points where it can charge the job for its time.

#### Tie-breaking conventions for this unit

These choices make every trace have one answer. Real designs may choose differently.

When several things happen at the same instant, do them in this order:

1. Settle the running job. It finishes, blocks, is demoted, or goes to the back of its queue (slice ended, boost fired, or a higher job became ready).
2. Apply any boost. Jobs already in Q2 keep their places, followed by Q1's jobs and then Q0's. All allotment counts reset, including those of blocked jobs.
3. Add new and newly woken jobs to the back of their queues.
4. Pick the head of the highest non-empty queue.

Each time a job is picked, it gets a fresh slice. Switching between jobs is treated as taking no time.

---

#### Worked example 1: learning who is who

**Settings:** slice 10 ms, allotment 20 ms per level, boost switched off.

- A arrives at 0 and needs 100 ms of CPU.
- B arrives at 50. It needs three 4 ms bursts, with 16 ms of I/O between them.

| Time (ms) | Runs | Level | Used at this level | Why |
| --- | --- | --- | --- | --- |
| 0–20 | A | Q2 | 20/20 | A is alone. It moves to Q1. |
| 20–40 | A | Q1 | 20/20 | It moves to Q0. |
| 40–50 | A | Q0 | bottom | It cannot move lower. |
| 50–54 | B | Q2 | 4/20 | B is new, so it outranks A. B then blocks. |
| 54–70 | A | Q0 | bottom | B is waiting for I/O. |
| 70–74 | B | Q2 | 8/20 | B wakes and preempts A. |
| 74–90 | A | Q0 | bottom | B is blocked again. |
| 90–94 | B | Q2 | 12/20 | B finishes. |
| 94–112 | A | Q0 | bottom | A finishes. |

B ran the instant it was ready, all three times. MLFQ learned that A was long by watching A consume two allotments.

#### Worked example 2: closing the loophole

Job A is in Q0 from time 40. Job G (9 ms burst, 1 ms I/O, repeating) arrives at 40.

With the flawed "one whole slice" rule, G stays in Q2 forever. With rule 4, the trace changes:

| Time (ms) | G's activity | G's count afterwards | Reason |
| --- | --- | --- | --- |
| 40–49 | runs in Q2 | 9/20 | A runs 49–50 while G waits. |
| 50–59 | runs in Q2 | 18/20 | Blocking does **not** erase the count. |
| 60–62 | runs in Q2 | 20/20 | G moves to Q1 partway through a burst. |
| 62–69 | runs in Q1 | 7/20 | G still outranks A. |
| 70–79 | runs in Q1 | 16/20 | A runs in the gaps. |
| 80–84 | runs in Q1 | 20/20 | G moves to Q0, behind A. |

From time 84, A and G share Q0. G's waits no longer protect its rank.

#### Worked example 3: starvation, then repair

Rule 4 does not prevent every kind of starvation.

**Settings:** slice 10 ms, allotment 20 ms. A needs 100 ms and runs alone from 0 to 40, reaching Q0. At time 40, short job J1 arrives needing 10 ms. **Each time one J job finishes, another arrives.**

**Without a boost:** J1 runs 40–50, J2 runs 50–60, and so on forever. Each J uses only 10 ms, so none is demoted. A stays ready in Q0 with 60 ms left and never runs. This is starvation.

**With a boost every $S = 100$ ms:**

| Time (ms) | Runs | Why |
| --- | --- | --- |
| 40–100 | J1 to J6 | A is stuck in Q0. |
| 100–110 | A | The boost puts A in Q2 ahead of the newly arriving J7. |
| 110–120 | J7 | They take turns. |
| 120–130 | A | A has used 20 ms and drops to Q1. |
| 130–200 | J jobs | Q2 is occupied again. |
| 200–230 | A, J, A | Boost: A gets another 20 ms. |
| 230–300 | J jobs | A waits in Q1. |
| 300–330 | A, J, A | Boost: A gets its last 20 ms and finishes. |

The stream has not stopped, yet A finishes at 330 ms.

| Problem | Repair |
| --- | --- |
| A job dodges demotion by blocking early | Cumulative allotment |
| Higher queues stay occupied and a low job never runs | Periodic boost |

A boost also helps a job whose behaviour changes. A long calculation that becomes interactive gets a chance to stay near the top.

---

### Faded Example

**Settings:** slice 5 ms, allotment 10 ms per level, boost every 50 ms.

- X arrives at 0 and needs 60 ms of CPU.
- Y arrives at 25. It needs five 3 ms bursts, with 7 ms of I/O after each of the first four.

> [!question] Fill in steps ① to ⑥
>
| Time (ms) | Runs | Level | Used at this level | What happens at the end |
| --- | --- | --- | --- | --- |
| 0–10 | X | Q2 | 10/10 | X moves to Q1 |
| 10–20 | X | Q1 | 10/10 | X moves to Q0 |
| 20–25 | X | Q0 | bottom | Y arrives |
| 25–28 | Y | Q2 | 3/10 | Y blocks until 35 |
| 28–35 | X | Q0 | bottom | Y wakes |
| 35–38 | ① | ① | ① | Y blocks until 45 |
| 38–45 | X | Q0 | bottom | Y wakes |
| 45–48 | Y | ② | ② | Y blocks until 55 |
| 48–50 | X | Q0 | bottom | ③ |
| 50–55 | ④ | ④ | ④ | Slice ends; Y wakes |
| 55–60 | ⑤ | ⑤ | ⑤ | ⑤ |
>
> ⑥ Continue the trace. When do X and Y finish?

> [!check]- Answer & Why  
> ① **Y, Q2, 6/10.** Its earlier 3 ms still counts.
>
> ② **Q2, 9/10.**
>
> ③ **The boost fires.** X and the blocked Y are assigned to Q2 with counts of 0.
>
> ④ **X, Q2, 5/10.** X is the only ready job until time 55.
>
> ⑤ **X, Q2, 10/10, then moves to Q1.** At time 55, X goes to the back of the queue (step 1) before Y is added (step 3). X is therefore ahead of Y, even though Y just woke. Equal rank means taking turns.
>
> ⑥ The rest of the trace is:
>
| Time (ms) | Runs | Level and count |
| --- | --- | --- |
| 60–63 | Y | Q2, 3/10 |
| 63–70 | X | Q1, 7/10 |
| 70–73 | Y | Q2, 6/10; **Y finishes** |
| 73–75 | X | Q1, 9/10; **X finishes** |
>
> Check: $60 + 15 = 75$ ms of total CPU work, and the CPU was never idle.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Why |
| --- | --- | --- |
| No boost | Low jobs can starve | Higher queues may never empty. |
| $S$ very large | A low job waits a long time | Rescue is rare. |
| $S$ very small | Interactive response can worsen | CPU-bound jobs keep returning to the top to compete. |
| Allotment very large | Long jobs stay high for a long time | MLFQ learns slowly. |
| Allotment very small | Short jobs are demoted | A little computing looks like a lot. |
| Many jobs boosted together | Each may wait a long time for its turn | A boost restores rank, not a fixed CPU share. |

There is no single correct value for the slice, allotment, number of queues or $S$. They depend on the workload.

**Model boundary.** MLFQ is a teaching model here. It is **not** the algorithm of Linux's fair scheduler. If a real Linux `sched_switch` trace shows a thread losing the CPU, do not conclude that it was moved to a lower MLFQ queue.

---

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back. Use the tie-breaking conventions above.

> [!question] Problem 1: trace  
> Slice 10 ms, allotment 10 ms per level, no boost. P arrives at 0 and needs 35 ms. R arrives at 15 and needs 15 ms. Neither does I/O.
>
> Trace the schedule. Give the turnaround and response times for both jobs.

> [!check]- Answer & Why
>
| Time (ms) | Runs | Result |
| --- | --- | --- |
| 0–10 | P in Q2 | P moves to Q1 |
| 10–15 | P in Q1 | R arrives; P has used 5/10 |
| 15–25 | R in Q2 | R moves to Q1, behind P |
| 25–30 | P in Q1 | P reaches 10/10 and moves to Q0 |
| 30–35 | R in Q1 | R finishes |
| 35–50 | P in Q0 | P finishes |
>
> P: turnaround 50 ms, response 0 ms. R: turnaround 20 ms, response 0 ms.
>
> The key step is 25–30. P gets only 5 ms because it had already used 5 ms of its allotment before R interrupted it.

> [!question] Problem 2: repair  
> Job L is in Q0 and has plenty of work left. A new 10 ms job arrives each time the previous one finishes. The slice is 10 ms and the allotment is 20 ms.
>
> 1. With no boost, what share of the CPU does L get from now on?
> 2. What is the largest boost period $S$ that gives L at least 25% of the CPU over repeated periods?

> [!check]- Answer & Why
>
> 1. **0%.** A short job in Q2 is always ready, so rule 1 never reaches Q0.
> 2. After each boost, L gets 20 ms in Q2 before moving down. Therefore $20/S \ge 0.25$, so $S \le 80$ ms.
>
> This calculation depends on this workload. With more jobs competing, the same $S$ need not give L 25%.

> [!question] Transfer: no new arrivals  
> A scheduler uses the **flawed** rule: demote only after a whole 10 ms slice without stopping. G and H are both in Q2. Each repeats a 9 ms burst and 1 ms of I/O. A is a long job in Q0.
>
> 1. Can A starve even though no new jobs arrive?
> 2. If you add only a boost every 100 ms, is starvation fixed? Is the loophole fixed?

> [!check]- Answer & Why
>
> 1. **Yes.** When G blocks, H is ready. While H runs, G wakes. The same happens in reverse, so Q2 always has work and A gets 0%.
> 2. **Starvation is fixed, but the loophole is not.** The boost places A in Q2, so it gets a turn. A uses a whole 10 ms slice and is demoted at once. G and H still avoid demotion by blocking early. A gets 10 ms per 100 ms, about 10%, while G and H share the rest.
>
> Cumulative allotment closes the loophole. The boost protects low jobs from waiting without limit. A sound MLFQ needs both.

---

### Retention Anchors

**Decision triggers**

- At every scheduling point, ask: *what is the highest queue with a ready job?*
- After every run, ask: *how much of the allotment has this job now used?*
- At every boost time, move **all** jobs up and reset their counts.

**Invariants (things that stay true)**

- A lower job does not run while a higher job is ready.
- Blocking does not reset the allotment count. A boost or a level change does.
- MLFQ uses past behaviour. It has no advance knowledge of a job.

**Common error traps**

- Confusing the slice (one turn) with the allotment (total at a level).
- Thinking a job that blocks early must keep its rank.
- Calling a blocked job starved. It cannot run until its wait ends.
- Thinking cumulative allotment alone prevents starvation. A stream of new jobs still can cause it.
- Treating this model as a description of Linux's fair scheduler.
