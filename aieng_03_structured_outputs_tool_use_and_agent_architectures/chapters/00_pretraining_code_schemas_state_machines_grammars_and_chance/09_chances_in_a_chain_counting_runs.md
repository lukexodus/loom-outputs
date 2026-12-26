## Chances in a Chain: Counting Runs

### Advance Organizer

**Goal.** Predict how often a multi-step job finishes, then check your prediction with a short program.

**What you need**

- **Branches, loops, and errors (ch00.it02):** `if` chooses a path, `for` repeats work, and an early `return` or an error can stop work before the end.
- **Arithmetic:** 0.9, 90%, and 9/10 are the same number, and "0.9 of 800" means $0.9 \times 800$.

**When this procedure applies.** You have a **workflow** (a fixed series of steps that a program carries out), every step must succeed, and the run stops at the first step that fails.

Here is the job used in this unit. A program handles a customer order in three steps:

1. A model writes the order as JSON, and your code checks it against a schema.
2. A stock service must reply with status 200 before the timeout.
3. The order is inserted into a database table.

> [!question] Entry Prediction  
> Tested one at a time, step 1 succeeds 90% of the time, step 2 80%, and step 3 95%. These figures are invented for practice.
>
> You start 1,000 orders. About how many finish all three steps: **950, 880, 800, or fewer than 700**? Write down your choice and your reason.

> [!check]- Answer & Why  
> **Fewer than 700** (684 on average).
>
> - **800** treats the chain as being as reliable as its weakest step. That ignores the orders lost at steps 1 and 3.
> - **880** is roughly the average of the three percentages. An order does not get an average step; it has to get through all of them.
> - **950** looks only at the last step, but many orders never reach it.

### Conceptual Why + Worked Example

#### Chance is a share of many runs

A **run** is one attempt at the whole job from the start. The **chance** of something is the share of runs in which it happens, over a very large number of runs.

"Step 1 has a 0.90 chance of success" means that out of 1,000 runs, about 900 get through it. It does not promise that exactly 9 of your next 10 will.

#### Imitating chance with random draws

Python comes with a library called `random`. Each call to `random.random()` returns a **random draw**: a number from 0 up to, but not including, 1, with no part of that stretch favored over another.

So the test `random.random() < 0.90` is true in about 90% of calls, because the numbers below 0.90 cover 90% of the stretch.

| Draw | Is it below 0.90? | Meaning |
| --- | --- | --- |
| 0.12 | yes | step succeeds |
| 0.57 | yes | step succeeds |
| 0.93 | no | step fails |
| 0.41 | yes | step succeeds |

This is the same idea as sampling a next token by its share: a bigger share gets picked more often.

#### Worked example, part 1: follow 1,000 runs

**Step 1.** $1000 \times 0.90 = 900$ runs continue and 100 stop.  
*Why:* all 1,000 runs attempt step 1.

**Step 2.** $900 \times 0.80 = 720$ runs continue and 180 stop.  
*Why:* only the 900 survivors attempt step 2, so take 0.80 **of 900**, not of 1,000.

**Step 3.** $720 \times 0.95 = 684$ runs finish and 36 stop.  
*Why:* again, the share applies only to runs that got this far.

```mermaid
flowchart TD
    A["Start: 1000 runs"] --> B{"Step 1: JSON passes check (0.90)"}
    B -->|"900 continue"| C{"Step 2: service replies in time (0.80)"}
    B -->|"100 stop"| X1["Stopped at step 1: 100"]
    C -->|"720 continue"| D{"Step 3: insert succeeds (0.95)"}
    C -->|"180 stop"| X2["Stopped at step 2: 180"]
    D -->|"684 continue"| E["Finished: 684"]
    D -->|"36 stop"| X3["Stopped at step 3: 36"]
```

Check that every run is accounted for: $684 + 100 + 180 + 36 = 1000$.

#### Part 2: the shortcut

Taking a share of a share of a share is one multiplication:

$$
0.90 \times 0.80 \times 0.95 = 0.684
$$

In general, if $p_1$, $p_2$, and $p_3$ are the success shares of the three steps:

$$
\text{chance the chain finishes} = p_1 \times p_2 \times p_3
$$

*Why this is allowed:* we assumed the steps **do not affect each other** (the usual word is **independent**). The 900 runs that passed step 1 are no more and no less likely to pass step 2 than any other run.

#### Part 3: the chance of at least one failure

Every run either finishes or has a step that fails. Those two shares must add to 1, so:

$$
\text{chance of at least one failure} = 1 - p_1 \times p_2 \times p_3
$$

Here that is $1 - 0.684 = 0.316$, or 316 runs in 1,000.

Adding the failure shares gives $0.10 + 0.20 + 0.05 = 0.35$, which is too high. It charges steps 2 and 3 for failures among all 1,000 runs, including runs that had already stopped.

**The weakest step is a ceiling, not the answer.** The chain cannot finish more often than step 2 succeeds (800 in 1,000), but the other steps pull it lower, to 684.

#### Part 4: check it with your own simulation

A **simulation** is a program that imitates many runs and counts what happens.

```python
import random

def run_chain(shares):
    for share in shares:
        if random.random() >= share:   # this step failed
            return False               # stop: later steps never run
    return True                        # every step succeeded

finished = 0
for run in range(1000):
    if run_chain([0.90, 0.80, 0.95]):
        finished = finished + 1

print("finished:", finished)
print("at least one failure:", 1000 - finished)
```

- A step **succeeds** when the draw is below its share, so it **fails** when the draw is at or above it (`>=`).
- `return False` inside the loop is the early exit: a stopped run attempts nothing further.
- Each call to `random.random()` is a fresh draw, which is how the code keeps the steps from affecting each other.

Your count will change each time you run the script. It will nearly always fall between about 640 and 730. That agrees with 684, and is clearly different from the weakest-step guess of 800.

#### Longer chains

Suppose every step succeeds 95% of the time:

| Steps in the chain | Calculation | Finished, per 1,000 (rounded) |
| --- | --- | --- |
| 1 | $0.95$ | 950 |
| 3 | $0.95^3$ | 857 |
| 10 | $0.95^{10}$ | 599 |
| 20 | $0.95^{20}$ | 358 |

($0.95^{10}$ means ten copies of 0.95 multiplied together.) The weakest step is 0.95 in every row, yet the results range from 950 down to 358.

### Faded Example

A refund workflow has three steps that do not affect each other, with success shares 0.95, 0.80, and 0.75.

> [!question] Fill in the gaps
>
| Point in the chain | Calculation | Runs remaining | Stopped here |
| --- | --- | --- | --- |
| Start | none | 1,000 | 0 |
| After step 1 | $1000 \times 0.95$ | 950 | 50 |
| After step 2 | ____ | ____ | ____ |
| After step 3 | ____ | ____ | ____ |
>
> Chance the chain finishes: ____  
> Chance of at least one failure: ____
>
> Complete the code:
>
> 
>
```python
def run_chain(shares):
    for share in shares:
        if random.random() ____ share:
            return False
    return ____
```

> [!check]- Answer & Why
>
| Point in the chain | Calculation | Runs remaining | Stopped here |
| --- | --- | --- | --- |
| After step 2 | $950 \times 0.80$ | 760 | 190 |
| After step 3 | $760 \times 0.75$ | 570 | 190 |
>
> - **Finishes:** 0.57, because $570 / 1000 = 0.57$.
> - **At least one failure:** $1 - 0.57 = 0.43$.
> - **Code:** `>=` and `True`. A draw at or above the share is a failure. Reaching the end of the loop means no step failed.
>
> Steps 2 and 3 each stop 190 runs, although step 3 has the lower share. Fewer runs reach step 3, so the number stopped there depends on both its share and how many arrive.
>
> The weakest step alone would suggest 750. The real figure is 570. Your simulation should print roughly 520 to 620.

### Boundary Conditions & Failure Modes

**1. Steps with a shared cause.** Two steps use the same network connection. It works in 90% of runs, and then both steps succeed. Otherwise both fail.

```python
link_works = random.random() < 0.90   # one draw, shared
step_a_works = link_works
step_b_works = link_works
```

The chain finishes 900 times in 1,000, not $0.9 \times 0.9 = 810$. Here the chain *does* match its weakest step, but only because the two steps always succeed or fail together.

**2. A later step depends on an earlier one.** Use the share measured **among the runs that reached that step**. A share measured in a separate test may not be the right one.

**3. A failure is handled and the run continues.** If a `try/except` supplies a backup value and carries on, that failure no longer ends the run. The simple product no longer describes the workflow, so change the simulation to follow the actual branches.

**4. Too few runs.** Ten runs can easily all succeed even when the true chance is well below 1. Ten successes do not show that a chain never fails.

**5. Side effects remain.** Reordering independent steps does not change the share that finishes. It can change what is left behind: if a database insert comes first and a later step fails, the inserted row is still there.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted problem  
> A workflow has three independent steps with success shares 0.96, 0.75, and 0.90.
>
> 1. Out of 1,000 runs, how many remain after each step?
> 2. What is the chance of at least one failure?
> 3. A teammate says, "Step 2 is the weakest, so this is a 75% system." Reply in one or two sentences.
> 4. Which finishes more runs: raising step 2 to 0.85, or making steps 1 and 3 perfect (1.0)?
> 5. In a blank file, write a simulation that checks your answer to question 1.

> [!check]- Answer & Why
>
> 1. $1000 \to 960 \to 720 \to 648$.
> 2. $1 - 0.648 = 0.352$. A run that does not finish had a failure somewhere.
> 3. "75% is the most it could be. Steps 1 and 3 also stop runs, so it finishes about 64.8% of the time."
> 4. Raising step 2 gives $0.96 \times 0.85 \times 0.90 = 0.7344$, about 734 runs. Perfecting the other two gives $1 \times 0.75 \times 1 = 0.75$, or 750 runs. The second is higher here. Calculate the whole product instead of assuming that improving the weakest step always wins.
> 5. One solution:
>
> 
>
```python
import random

def run_chain(shares):
    for share in shares:
        if random.random() >= share:
            return False
    return True

finished = 0
for run in range(1000):
    if run_chain([0.96, 0.75, 0.90]):
        finished = finished + 1
print(finished)
```
>
> Expect a count of roughly 600 to 695. To check the earlier counts too, run it with only the first share, then with the first two.

> [!question] Transfer: a design requirement  
> An appointment-booking workflow has five steps. At least 900 of every 1,000 runs must finish.
>
> 1. Is 0.97 success per step enough if the steps are independent? Is 0.98?
> 2. Now suppose each step has a 0.98 share, but steps 2 and 4 depend on one shared service. When it works (98% of runs), both succeed; otherwise both fail. What share finishes?

> [!check]- Answer & Why
>
> 1. $0.97^5 \approx 0.859$, about 859 runs, so **no**. $0.98^5 \approx 0.904$, about 904 runs, so **yes**, with little to spare. A high share for each step can still miss a target for the whole chain.
> 2. Steps 2 and 4 now act as one event with share 0.98. Together with the three other steps, that gives four factors: $0.98^4 \approx 0.922$, about 922 runs. Multiplying five factors would count the shared service twice.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "All steps must succeed," with independent steps | Multiply the success shares |
| "What is the chance something goes wrong?" | Calculate 1 minus the chance everything succeeds |
| Steps that share a cause | Model the shared cause once |
| A failure that is handled, with the run continuing | Simulate the real branches |

**Invariants (always true for a stop-at-first-failure chain)**

- Finished runs plus runs stopped at each step equals the number started.
- The number of surviving runs never grows from one step to the next.
- The chain cannot succeed more often than any single one of its steps.

**Error traps**

- **"As reliable as the weakest step":** that figure is only the ceiling.
- **Averaging the shares:** a run must pass every step, not a typical one.
- **Adding failure shares:** this ignores that stopped runs never reach later steps.
- **Expecting the simulation to match exactly:** random draws make the count vary around the calculated value.
