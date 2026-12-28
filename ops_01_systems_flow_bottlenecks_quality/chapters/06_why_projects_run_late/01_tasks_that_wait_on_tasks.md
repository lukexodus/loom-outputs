## Tasks That Wait on Tasks

### Advance Organizer

**Goal.** Given a set of tasks where some must wait for others, you will work out by hand when the whole job can finish, and which late tasks would push that date back.

**What you need.** You only need to add, subtract, and pick the largest or smallest of a few whole numbers.

**Link to Speeding Up the Wrong Station.** In a repeating flow, the bottleneck sets system output, so speeding up another step does not raise it. A one-off project has a similar idea: only some tasks control the finish date.

**When to use this.** Use it for a one-off job with several tasks, such as an opening, a move, a launch or an event, where some tasks cannot start until others are done.

### The Situation

You are opening a small coffee stall.

| Task | What it is | Days needed | Cannot start until |
| --- | --- | --- | --- |
| A | Sign the lease | 2 | (can start now) |
| B | Paint the stall | 3 | A is done |
| C | Order and receive the coffee machine | 8 | A is done |
| D | Build the counter | 4 | B is done |
| E | Wire the power | 3 | D is done |
| F | Install and test the machine | 1 | C **and** E are done |

A picture of tasks joined by "must finish before" arrows is called a **dependency network**. A *dependency* is one of those waiting rules.

```mermaid
flowchart LR
    A["A: Lease<br/>2 days"] --> B["B: Paint<br/>3 days"]
    A --> C["C: Get machine<br/>8 days"]
    B --> D["D: Counter<br/>4 days"]
    D --> E["E: Wiring<br/>3 days"]
    C --> F["F: Install and test<br/>1 day"]
    E --> F
```

> [!question] Entry Prediction  
> The coffee machine is the longest task in the project. Suppose it takes 10 days instead of 8, and everything else goes to plan. How many days later does the stall open: 0, 1 or 2? Write down your answer and your reason.

> [!check]- Answer & Why  
> **0 days.** While the machine is on its way, painting, counter and wiring are happening one after another. That chain takes longer than waiting for the machine, even a machine that is 2 days late.
>
> If you said 2, you may have assumed that any late task delays the project, or that the longest task controls the finish. The method below shows why neither is true.

### Conceptual Why + Worked Example

Assume for now that each duration is exact, and that there are enough people to work on any tasks that are ready at the same time. Day 0 is the moment the project begins.

#### Step 1: Go forward to find the earliest times

For each task, find two numbers:

- **Earliest start (ES):** the soonest it can begin.
- **Earliest finish (EF):** the soonest it can be done.

$$
ES = \text{largest EF among the tasks it waits for (0 if none)}
$$

$$
EF = ES + \text{duration}
$$

**Why the largest?** A task needs *all* of its incoming work. The last one to arrive decides when it can start.

| Task | ES | EF | Reasoning |
| --- | --- | --- | --- |
| A | 0 | 2 | Waits for nothing |
| B | 2 | 5 | Starts when A ends |
| C | 2 | 10 | Also starts when A ends, alongside B |
| D | 5 | 9 | Starts when B ends |
| E | 9 | 12 | Starts when D ends |
| F | **12** | **13** | C is ready at 10, E at 12, so take 12 |

The stall can open at the end of **day 13**.

#### Step 2: Go backward to find the latest times

Now ask how late each task may finish without moving day 13.

- **Latest finish (LF):** the latest a task can end without delaying the project.
- **Latest start (LS):** $LF - \text{duration}$.

$$
LF = \text{smallest LS among the tasks waiting for it (project end if none)}
$$

**Why the smallest?** If several tasks wait for you, you must be done in time for the one that needs you soonest.

| Task | LF | LS | Reasoning |
| --- | --- | --- | --- |
| F | 13 | 12 | Last task, so it uses the project end |
| E | 12 | 9 | Must be done when F has to start |
| D | 9 | 5 | Must be done when E has to start |
| C | 12 | 4 | Must be done when F has to start |
| B | 5 | 2 | Must be done when D has to start |
| A | **2** | 0 | B must start by 2, C by 4, so take 2 |

#### Step 3: Subtract to find slack

**Slack time** is how much a task can slip without moving the end date, if everything else goes to plan.

$$
\text{Slack} = LF - EF
$$

A, B, D, E and F all have slack **0**. C has slack $12 - 10 = 2$.

A **path** is a chain of tasks that follows the arrows from the beginning of the project to the end. The **critical path** is the path with the largest total duration. It sets the end date, and its tasks have zero slack.

| Path | Total days |
| --- | --- |
| A → B → D → E → F | $2+3+4+3+1 = 13$ (critical) |
| A → C → F | $2+8+1 = 11$ |

```mermaid
flowchart LR
    A["A: EF 2<br/>slack 0"] ==> B["B: EF 5<br/>slack 0"]
    A --> C["C: EF 10<br/>slack 2"]
    B ==> D["D: EF 9<br/>slack 0"]
    D ==> E["E: EF 12<br/>slack 0"]
    C --> F["F: EF 13<br/>slack 0"]
    E ==> F
```

*Thick arrows mark the critical path.*

#### Step 4: Test a slip

When **one** task is late and all others go to plan:

$$
\text{Project delay} = \text{slip} - \text{slack, but never below 0}
$$

| What slips | Slack | Project delay |
| --- | --- | --- |
| Machine (C) by 2 days | 2 | 0 |
| Machine (C) by 3 days | 2 | 1 day |
| Painting (B) by 1 day | 0 | 1 day |

This corrects two tempting beliefs:

- **"Any late task delays the project."** C can be 2 days late at no cost to the opening date.
- **"The longest task defines the critical path."** C is the longest at 8 days, yet it is not critical. Compare the totals of whole paths, not single tasks.

It also echoes Speeding Up the Wrong Station. Getting the machine 2 days sooner, on its own, would not bring opening day any closer.

### Faded Example

Your team is moving offices.

| Task | What it is | Days | Waits for |
| --- | --- | --- | --- |
| P | Pack files | 2 | nothing |
| Q | Lay network cables | 5 | nothing |
| R | Move furniture | 1 | P |
| S | Install computers | 2 | Q and R |
| T | Transfer phone lines | 6 | nothing |
| U | Staff move in | 1 | S and T |

```mermaid
flowchart LR
    P["P: 2 days"] --> R["R: 1 day"]
    R --> S["S: 2 days"]
    Q["Q: 5 days"] --> S
    S --> U["U: 1 day"]
    T["T: 6 days"] --> U
```

The first part of the forward pass is done for you.

| Task | ES | EF | LF | Slack |
| --- | --- | --- | --- | --- |
| P | 0 | 2 | ___ | ___ |
| Q | 0 | 5 | ___ | ___ |
| R | 2 | 3 | ___ | ___ |
| T | 0 | 6 | ___ | ___ |
| S | ___ | ___ | ___ | ___ |
| U | ___ | ___ | ___ | ___ |

> [!question] Fill the Gaps
>
> 1. Complete the table.
> 2. Name the critical path.
> 3. The phone transfer (T) takes 3 extra days. How late is the move?

> [!check]- Answer & Why  
> **Forward pass.** S waits for Q (done at 5) and R (done at 3), so ES = 5 and EF = 7. U waits for S (7) and T (6), so ES = 7 and EF = 8.
>
> **Backward pass and slack.** Start at day 8 and work back.
>
| Task | LF | Slack |
| --- | --- | --- |
| U | 8 | 0 |
| S | 7 | 0 |
| T | 7 | 1 |
| Q | 5 | 0 |
| R | 5 | 2 |
| P | 4 | 2 |
>
> **Critical path:** Q → S → U, a total of $5+2+1 = 8$ days. T is the longest single task but has 1 day of slack.
>
> **Slip:** $3 - 1 = 2$ days late, so the move finishes on day 10.

### Boundary Conditions & Failure Modes

**1. Slack can be shared along a chain.** In the office move, P and R each show 2 days of slack. That is *not* 4 days in total. If P slips 2 days, R has no slack left, and one more day lost on R delays the move. After a slip, recalculate.

**2. The critical path can change.** Suppose the stall's counter (D) could be built in 1 day instead of 4. You cut 3 days from a critical task, but the opening moves only from day 13 to day 11. The machine path, at 11 days, is now the critical one. This resembles a shifting bottleneck.

**3. There can be two critical paths.** If two paths tie for longest, shortening only one of them does not move the end date. A task shared by both is different: shortening it can help both.

**4. A missing arrow gives a wrong answer.** If the paint supplier cannot deliver until a permit arrives, and you left the permit out, the arithmetic can be perfect and the date still wrong. Ask of each task: "What must exist before this can start?"

**5. Shared people or machines break an assumption.** If one electrician is needed for two tasks planned at the same time, the arrows alone may give a date that is too early. This basic method does not handle that case.

**6. Durations are treated as known.** The result is the date *if* these numbers hold. It is not a promise that they will.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Trade-Show Booth
>
| Task | What it is | Days | Waits for |
| --- | --- | --- | --- |
| A | Book the floor space | 3 | nothing |
| B | Build demo software | 7 | nothing |
| C | Print banners | 2 | A |
| D | Rent and receive screens | 6 | A |
| E | Load and test software on screens | 2 | B and D |
| F | Set up booth | 1 | C and E |
>
> Draw the network. Find the earliest finish of every task, the end date, the critical path and the slack of each task. Then give the delay caused by each of these, taken one at a time: (i) B is 2 days late, (ii) D is 1 day late, (iii) C is 8 days late.

> [!check]- Answer & Why
>
| Task | EF | LF | Slack |
| --- | --- | --- | --- |
| A | 3 | 3 | 0 |
| B | 7 | 9 | 2 |
| C | 5 | 11 | 6 |
| D | 9 | 9 | 0 |
| E | 11 | 11 | 0 |
| F | 12 | 12 | 0 |
>
> **End date:** day 12. **Critical path:** A → D → E → F.
>
> E starts at 9, the later of B (7) and D (9).
>
> - **(i)** 0 days, because the slip of 2 fits within B's slack of 2.
> - **(ii)** 1 day, because D has no slack.
> - **(iii)** 2 days, because $8 - 6 = 2$. Even a task with plenty of slack can delay the project if it slips far enough.

> [!question] Transfer: Hospital Discharge  
> To send one patient home:
>
| Task | Hours | Waits for |
| --- | --- | --- |
| X: Doctor's review | 4 | nothing |
| Y: Pharmacy prepares medicines | 5 | X |
| W: Arrange transport | 8 | nothing |
| Z: Final handover | 1 | Y and W |
>
> A manager proposes cutting pharmacy time from 5 hours to 2 and expects the patient to leave 3 hours sooner.
>
> 1. Is the manager right?
> 2. After the pharmacy change, what else could bring the discharge down to 7 hours?

> [!check]- Answer & Why  
> **1. No, the saving is 1 hour.** Before the change, X → Y → Z takes 10 hours and W → Z takes 9. After it, X → Y → Z takes 7 hours, but W → Z still takes 9. The discharge goes from 10 hours to 9, and transport is now on the critical path.
>
> **2.** Cut transport from 8 hours to 6. Both paths then take 7 hours, so both are critical. Another option is to remove the 1-hour handover and cut transport by 1 hour, but removing a needed safety step would not be a sensible fix. Shortening the handover safely would help both paths, because Z is on both.
>
> The manager looked at one task. The end date depends on every path, so recalculate after any proposed change.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "This task is late!" | Check its slack before raising the alarm about the end date |
| "Let's speed up the biggest task" | Check that it is on the critical path |
| "We saved days on a critical task" | Recalculate, since another path may now control the date |
| "Everything has some slack" | Check whether tasks in a chain are counting the same slack |

**Invariants**

- Going forward, take the **largest** incoming finish.
- Going backward, take the **smallest** outgoing start.
- The end date equals the total of the longest path.
- For a single slip, the delay is the slip minus the slack, never below zero.

**Common traps**

- Adding up every task in the project, including those that run side by side.
- Picking the longest single task and calling it critical.
- Adding together slack that tasks in a chain share.
- Trusting a result from a network with a missing arrow.
