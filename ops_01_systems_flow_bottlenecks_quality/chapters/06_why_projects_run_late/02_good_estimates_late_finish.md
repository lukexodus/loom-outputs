## Good Estimates, Late Finish

### Advance Organizer

In *Tasks That Wait on Tasks*, you drew a dependency network, found the critical path (the longest chain, which sets the finish date) and measured slack (how far a task can slip without moving that date). Each task had one fixed duration.

Real tasks do not. This unit asks what happens to the network when durations vary.

| You already know | One-line refresher | This unit adds |
| --- | --- | --- |
| Tasks That Wait on Tasks | A task starts only after the tasks it depends on finish. | What happens where paths join |
| Typical, Spread and How Often | An average alone hides the range and how often each result occurs. | Counting every combination of results |
| Same Average, Longer Line | Irregular work makes longer lines, even when the average is unchanged. | The same trap in project schedules |

**The problem it solves:** every team says its estimate is reasonable, most tasks do finish on time, and the project is still late.

> [!question] Entry Prediction  
> Three teams work side by side. Each has an 8 in 10 chance of finishing by Friday, and one team's luck does not affect another's. Final assembly needs all three.
>
> What is the chance assembly can start on Friday: **about 80%, about 65%, or about 50%?** Commit to an answer before reading on.

> [!check]- Answer & Why  
> **About 50%.** Out of 100 such projects, team 1 is on time in 80. Of those 80, team 2 is also on time in 64. Of those 64, team 3 is also on time in about 51.
>
> Each team is usually on time, but assembly needs all three to be on time *together*.

---

### Intuition to Formalism

#### Concrete: the dinner that waits

Five friends agree that dinner starts when everyone has arrived. Each travels by a separate route. Four arrive early and sit waiting. One is delayed, and that friend alone sets the start time.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Four friends wait at a dinner table with one empty chair while the fifth friend is delayed on a separate street.](Attachments/ch06_it02_v1.jpg)
*The table is a merge point: the latest arrival sets the start, however early the others were.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

Here each **friend's route** stands for a path of tasks, the **table** for the place where paths join, and **dinner starting** for the next task starting. The **early guests waiting** show a head start going to waste.

The analogy breaks in two places. Some projects can begin with partial inputs, as friends might start on appetizers. And one evening shows only one outcome, while the chance of starting on time comes from counting many evenings.

#### Concrete: count every outcome

**Task-duration variability** means the same kind of task takes different amounts of time on different occasions.

Suppose a task takes **4 days half the time and 6 days half the time**. Its average is 5 days, so the plan says 5.

A **merge point** is a step that must wait for two or more paths.

```mermaid
flowchart LR
    S([Start]) --> A["Path A: 4 or 6 days"]
    S --> B["Path B: 4 or 6 days"]
    A --> M{"Merge point: wait for the later path"}
    B --> M
    M --> N["Next task"]
```

#### Worked example: two paths merge

**Step 1. List every combination.** The paths are *independent*, meaning one path's result tells you nothing about the other's. With equal chances on each, all four combinations are equally likely.

**Step 2. Take the later finish in each row,** because the next task needs both.

| Path A | Path B | Next task can start after | Ready by day 5? |
| --- | --- | --- | --- |
| 4 | 4 | 4 days | Yes |
| 4 | 6 | 6 days | No |
| 6 | 4 | 6 days | No |
| 6 | 6 | 6 days | No |

**Step 3. Average the results.** $(4 + 6 + 6 + 6) / 4 = 5.5$ days.

**Step 4. Compare with the plan.** Each path averages 5 days, yet the merge averages 5.5. Each path meets day 5 half the time, yet the merge meets it only **1 time in 4**.

No one estimated badly. The delay comes from the shape of the network combined with variability. This is **merge-point delay**.

#### Faded example: your turn

> [!question] Two suppliers, one assembly  
> Each of two independent suppliers delivers in **3 days on 3 orders out of 4**, and in **7 days on 1 order out of 4**. Assembly needs both.
>
> 1. One supplier's average (done for you): $(3+3+3+7)/4 = 4$ days.
> 2. Picture a 4 × 4 grid of 16 equally likely combinations. In how many do **both** take 3 days? ___
> 3. What is the average day assembly can start? ___
> 4. How often can it start by day 3, compared with one supplier alone? ___

> [!check]- Answer & Why  
> 2. $3 \times 3 = 9$ of 16.  
> 3. The other 7 combinations contain at least one 7. So $(9 \times 3 + 7 \times 7)/16 = 76/16 = 4.75$ days, later than either supplier's 4.  
> 4. 9 in 16 (about 56%), compared with 75% for one supplier.
>
> **Why:** a single slow delivery is enough to delay the start, while a fast start needs both deliveries to be fast.

#### Abstract: the invariant rules

The start at a merge is the **latest** of the incoming finish times:

$$
\text{Start} = \max(\text{Finish}_A, \text{Finish}_B, \dots)
$$

For **independent** paths, the chance of being ready on time is the individual chances multiplied:

$$
P(\text{all on time}) = p_A \times p_B \times \dots
$$

| Paths that must all arrive (each 80%) | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Chance of on-time start | 80% | 64% | 51% | 41% | 33% |

---

### First-Principles Mechanism & Misconceptions

#### Why the effect runs one way

At a merge, one late path is enough to move the start. One early path moves nothing unless it was the last one everyone was waiting for. Averaging the paths first throws away this difference.

#### Misconception 1: "Each task is likely on time, so the project is likely on time."

- **Predict:** five paths at 80% each should give a project at about 80%.
- **Refute:** the tally above gives about 33%.
- **Repair:** ask how likely it is that *everything a step needs* is ready together.

#### Misconception 2: "Early finishes cancel out late ones."

They can, but only if the next task starts as soon as the previous one finishes. Now take two tasks **in a row**, each 4 or 6 days, planned at 5 + 5 = 10.

> [!question] Predict first  
> Task 2 is booked to start on day 5. If Task 1 finishes on day 4, the work sits for a day. If Task 1 finishes on day 6, Task 2 starts on day 6. Will the average finish still be 10 days?

> [!check]- Answer & Why  
> **No, it is 10.5 days.** The late result passes to Task 2, but the early result is discarded. See the tally below.

| Task 1 | Task 2 | Finish if passed on | Finish if held to day 5 |
| --- | --- | --- | --- |
| 4 | 4 | 8 | 9 |
| 4 | 6 | 10 | 11 |
| 6 | 4 | 10 | 10 |
| 6 | 6 | 12 | 12 |
| **Average** |  | **10** | **10.5** |
| **Done by day 10** |  | **3 in 4** | **2 in 4** |

This is an **early finish that is not passed on**. It can happen when the next team is booked for a fixed date, when nobody announces the finish, or when the finisher keeps polishing until the due date.

The booked date acts like one more friend at the table:

$$
\text{Next start} = \max(\text{previous finish}, \text{booked date})
$$

#### Does adding time to each task fix it?

Give each task 6 days and book Task 2 for day 6. The finish is now day 10 or day 12, averaging 11. You will always meet day 12, but passing work on immediately *also* always met day 12, and averaged 10. The extra time added a day of waiting and **no protection** for that date. A buffer does not automatically reduce risk; it matters where it sits and whether unused time can move forward.

#### Boundary conditions

| Situation | Effect on merge-point delay |
| --- | --- |
| Durations never vary | None: the latest of 5 and 5 is 5. |
| One path is always the latest (the others have ample slack) | The other paths do not add delay. |
| Several paths are nearly critical | Delay grows, because any of them may end up last. |
| All paths share the same luck (one storm delays everything equally) | They behave more like a single path, so multiplying the chances is wrong. |

The critical path found from average durations is therefore only a starting point. A path with little slack can become the critical one on a bad day.

---

### Contrasting Cases

|  | Case A: app release | Case B: home renovation | Non-example: document approval |
| --- | --- | --- | --- |
| **Situation** | Login, payment and design teams must all finish before testing. | The painter is booked for the 10th. Plastering is done on the 8th. | One reviewer after another, each starting as soon as the draft arrives. |
| **What happens** | Testing waits for the slowest team. | Two early days disappear. | A quick review offsets a slow one. |
| **Diagnosis** | Merge-point delay | Early finish not passed on | Variability alone, with neither effect |
| **Useful fix** | Make the least reliable path steadier. | Make the painter's start movable and give notice as plastering nears completion. | No merge or handoff fix is needed. |

The non-example can still finish late on a particular day. Its delays and savings simply have a fair chance to offset over many runs.

#### A diagnosis routine for a late-project report

| Ask | If yes | Highest-leverage move to test |
| --- | --- | --- |
| Does a late step need several inputs? | Suspect merge-point delay. | Cut variability on the least reliable near-critical path, or remove a dependency that is not really needed. |
| Does work finish early and then sit? | Early finishes are being lost. | Start the next task on completion, not on a calendar date. |
| Is one path short of slack and highly variable? | It can often set the finish. | Start it earlier if possible, and watch it closely. |
| Does a task overrun nearly every time? | The estimate or the work itself has a problem, even without a merge. | Correct the estimate or find what slows the task. |

---

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can two paths that each average 5 days produce a merge that averages more than 5?

> [!check]- Answer & Why  
> The merge takes the **later** finish every time. A slow result on either path delays the start, while a fast result helps only if the other path is also fast. This needs variability, and it needs paths that can overtake each other.

> [!question] 2. Discrimination  
> Report X: "Packaging was ready early, but the truck was booked for Thursday." Report Y: "The launch waited on whichever of legal, marketing or engineering finished last." Which mechanism is each?

> [!check]- Answer & Why  
> **X is an early finish not passed on:** a fixed booking discards the time gained. **Y is merge-point delay:** several paths must all arrive. X can occur on a single chain, while Y needs paths that join.

> [!question] 3. Novel transfer  
> A hospital patient can leave by noon only when three independent things are ready: doctor sign-off (9 in 10), medicines (8 in 10) and transport (7 in 10). How often does the patient leave by noon? If each could be improved by 10 percentage points at equal cost, which would you choose?

> [!check]- Answer & Why  
> $0.9 \times 0.8 \times 0.7 = 0.504$, or about **50%**.
>
| Improve | New on-time chance |
| --- | --- |
| Doctor to 100% | 56.0% |
| Medicines to 90% | 56.7% |
| Transport to 80% | 57.6% |
>
> Choose **transport**. With independent paths and equal costs, 10 points added to the weakest path is the largest relative gain. Different costs or shared causes of delay could change the choice.

> [!question] 4. Spiral link  
> How is a discarded early finish like the problem in *Same Average, Longer Line*?

> [!check]- Answer & Why  
> In both, **a gain on a good occasion is not available to repay a loss on a bad one.** A server's idle minutes cannot be saved for a later rush. A day gained on a task is lost if the next task cannot use it. An average that lets good and bad results cancel misses this.

---

### Retention Anchors

**Primitives**

- **Task-duration variability:** the same kind of task takes different amounts of time.
- **Merge-point delay:** a joining step waits for the latest incoming path.
- **Early finish not passed on:** time is gained, but the next step does not start sooner.

**Causal edges**

- More independent, uncertain paths into one merge → lower chance of an on-time start.
- Variable paths that can overtake each other → average merge start later than either path's average finish.
- Fixed start dates → earliness is discarded while lateness can still travel downstream.
- Enough slack → some lateness is absorbed before it moves the finish.

**Refuted**

- "Likely tasks make a likely project." All required paths must succeed together.
- "Early cancels late." Not at a merge, and not across a handoff that waits for the calendar.
- "More time on every task means less risk." Unused time that cannot move forward may only add waiting.
