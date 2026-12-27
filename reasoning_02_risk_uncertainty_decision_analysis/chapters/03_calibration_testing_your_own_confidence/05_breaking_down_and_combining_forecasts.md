## Breaking Down and Combining Forecasts

### Advance Organizer

**Where you are:** This is Unit 21 of 47, in the calibration chapter. You can already check past forecasts. This unit helps you build a better one before the result is known.

**What you need first:**

- **Paths:** In a tree, you multiply the chances along one path, then add the separate paths that lead to the same result.
- **Base rate:** The share of similar past cases (the reference class) in which the event happened is your starting point, before case-specific adjustment.
- **Brier score:** It is (forecast − outcome)², where the outcome is 1 if the event happened and 0 if not, and lower is better.

**The problem this solves:** A *headline forecast* is one number or phrase for a big result, such as "we'll very likely open on time." It can hide many things that all have to go right.

**The progression:** split the forecast, then join the pieces correctly, then combine different people's answers. All names, projects and numbers here are invented for teaching.

> [!question] Entry Prediction  
> A café can open on 1 June only if five things all happen: permit, renovation, equipment delivery, hiring and inspection. You judge each step 80% likely, supposing the earlier steps have succeeded.
>
> What is the chance of opening on time: about **80%**, **60%**, **33%** or **10%**? Commit to one and write down why.

> [!check]- Answer & Why  
> **About 33%.** Each step removes 20% of the cases *still remaining*. The losses pile up, so the chance of getting through all five is much lower than the chance of getting through any one.

### Concrete-to-Abstract Model

#### Step 1: Count the cafés

Picture 3,125 café openings just like this one. That number is chosen only because it keeps every count whole.

```mermaid
flowchart TD
    A["3,125 planned openings"] -->|"80% pass"| B["2,500 have permit"]
    B -->|"80% pass"| C["2,000 also renovated"]
    C -->|"80% pass"| D["1,600 also equipped"]
    D -->|"80% pass"| E["1,280 also staffed"]
    E -->|"80% pass"| F["1,024 open on time"]
    A -->|"625 fail"| X["2,101 miss the date"]
    B -->|"500 fail"| X
    C -->|"400 fail"| X
    D -->|"320 fail"| X
    E -->|"256 fail"| X
```

Only one path reaches "open on time," and it passes every step:

$$
0.8 \times 0.8 \times 0.8 \times 0.8 \times 0.8 = 0.8^5 \approx 0.33
$$

The count agrees: $1{,}024 / 3{,}125 \approx 0.33$.

#### Step 2: Name what you did

**Decomposition into linked steps** means replacing one big question with smaller questions that follow from one another. "Will we open?" becomes "Will we get the permit?", then "With the permit, will renovation finish?", and so on.

A **chain of required conditions** is a set of steps where *every* step must happen. If one fails, the whole result fails. For such a chain:

$$
\text{chance of whole} = s_1 \times s_2 \times \cdots \times s_n
$$

Here $s_1$ is the chance of the first step. Each later $s$ is the chance of that step **supposing all earlier steps succeeded**, just like the number on a later branch of a tree.

**The rule that always holds:** the whole chain can never be more likely than its least likely step. Adding a required step can leave the chance unchanged (if the step is certain) or lower it. It can never raise it.

#### Step 3: Watch for steps that depend on each other

Suppose a permit is 80% likely and renovation, judged by itself, is also 80% likely.

| How the two steps are linked | Chance both happen |
| --- | --- |
| Independent: the permit tells you nothing about renovation | $0.8 \times 0.8 = 0.64$ |
| Fully tied: renovation succeeds whenever the permit does | $0.8 \times 1 = 0.80$ |

The multiplication rule works in both rows. What changes is the second number. So always ask: "Now that the earlier step has worked, what is the chance of this one?"

> [!question] Checkpoint 1  
> A plan has three required steps with chances 0.9, 0.5 and 0.9, each judged on its own branch. Without calculating, what is the highest the whole could be? Then calculate it.

> [!check]- Answer & Why  
> It cannot exceed **0.5**, because only half of the cases that reach the middle step get past it. The exact value is $0.9 \times 0.5 \times 0.9 = 0.405$. The other two steps lower it further, even though both are very likely.

#### Step 4: Combine separate forecasts

Now Ana and Ben each forecast "The café opens by 1 June." Each works alone and writes a number before seeing the other's. Ana says 0.30 and Ben says 0.70.

**Averaging independent forecasts** means taking the mean of numbers that were produced separately, for the same resolvable question:

$$
\text{combined} = \frac{0.30 + 0.70}{2} = 0.50
$$

Here "independent" means that neither forecaster copied or was steered by the other. Score both possible results:

| Result | Ana's Brier | Ben's Brier | Mean of their scores | Brier of the 0.50 average |
| --- | --- | --- | --- | --- |
| Opens (1) | 0.49 | 0.09 | 0.29 | **0.25** |
| Does not open (0) | 0.09 | 0.49 | 0.29 | **0.25** |

The averaged forecast scores better than the two forecasters do on average, whichever way it turns out. With Brier scoring, **an average forecast never scores worse than the mean of the individual scores**. If everyone gives the same number, there is no gain.

It does **not** promise to beat the best person. In each row, one forecaster did better than the average. Before the result, though, you may not know which one that will be.

> [!question] Checkpoint 2  
> Ben saw Ana's worksheet and copied her 0.30. What does averaging their numbers gain you?

> [!check]- Answer & Why  
> **Nothing.** The average is still 0.30. You have two names but only one piece of work. Any mistake in Ana's reasoning passes straight into the average. The same problem can arise when two people rely on the same faulty source: averaging cannot remove an error that both share.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the app launch

A team says, "We are 75% confident our delivery app will launch by 1 March."

A marketing booking costs $40,000. It returns $70,000 if the launch is on time and nothing otherwise. Should the team book?

**1. Split the forecast.** A launch requires payment approval, then app store approval, then at least 20 restaurants signed up. *Why:* each can be checked separately.

**2. Judge each step on its branch,** using similar past cases where available. Payment approval is 0.9. Store approval, supposing payment is approved, is 0.8.

**3. Look for other routes.** The sales team has a 0.6 chance of signing 20 restaurants. If it falls short, a partner company has a 0.25 chance of closing the gap. *Why:* a backup route means that one failure does not end the plan.

```mermaid
flowchart LR
    S["Start"] -->|"0.9"| P["Payment approved"]
    S -->|"0.1"| N["Late"]
    P -->|"0.8"| A["App approved"]
    P -->|"0.2"| N
    A -->|"0.6 sales succeeds"| Y1["On time"]
    A -->|"0.4 sales falls short"| R["Try partner"]
    R -->|"0.25"| Y2["On time"]
    R -->|"0.75"| N
```

**4. Add the routes, then multiply the chain.**

$$
\text{restaurants} = 0.6 + (0.4 \times 0.25) = 0.7
$$

$$
\text{launch} = 0.9 \times 0.8 \times 0.7 = 0.504
$$

**5. Check against the outside view.** Say 9 of the team's 20 similar launches were on time, a base rate of 0.45. The chain's 0.50 is close to it. The headline's 0.75 is far above it and needs a specific reason.

**6. Make the decision.** The net payoff is +$30,000 if on time and −$40,000 if late. The break-even probability is $40{,}000 / 70{,}000 \approx 0.57$.

| Forecast used | Expected value of booking |
| --- | --- |
| Headline, 0.75 | **+$12,500** |
| Chain, 0.504 | **−$4,720** |

The decision flips. On the chain forecast, the team should not book yet, assuming it is choosing by expected value and that not booking pays $0.

#### Your turn: the bus lane

> [!question] Faded Step  
> A policy memo says a new bus lane is "very likely" to be running by December.
>
> - Council approves it: 0.9
> - Money is released, supposing approval: 0.8
> - A contractor is hired: the first round of bids succeeds with chance 0.7. If it fails, a second round succeeds in time with chance 0.5.
> - Construction finishes in time, supposing all of the above: 0.75
>
> The first two steps give $0.9 \times 0.8 = 0.72$.
>
> 1. Chance a contractor is hired = ______
> 2. Chance the lane is running by December = ______
> 3. Is "very likely" a fair description?

> [!check]- Answer & Why
>
> 1. $0.7 + (0.3 \times 0.5) = 0.85$. These are two separate routes to the same result, so you add them.
> 2. $0.72 \times 0.85 \times 0.75 = 0.459$, or about **46%**. All these stages are required, so you multiply.
> 3. **No.** On these inputs the lane is more likely to be late than on time. Every individual stage looks favorable, but the chain as a whole does not.

#### Misconception repair: "Likely steps make a likely plan"

This is false. Here every step is 90% likely on its branch:

| Required steps | Chance all succeed |
| --- | --- |
| 1 | 90% |
| 3 | about 73% |
| 5 | about 59% |
| 7 | about 48% |
| 10 | about 35% |

By seven steps, the plan is more likely to fail than succeed. **Confidence in each step is not confidence in the whole.** If a plan feels more convincing as its story gets more detailed, check how many of those details *must* come true.

Two cautions keep you from overcorrecting:

- **Do not invent extra doubt by slicing.** Splitting one step into ten does not change the world. The ten chances should multiply to a result you can defend for the original step. Giving each slice an automatic 90% would drag it down to about 35%.
- **Do not treat optional steps as required.** If there is a workaround, draw that route and add it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Explain to a colleague why five required steps, each 80% likely, produce a plan that usually fails. Say why each later step must be judged supposing the earlier ones succeeded.

> [!check]- Answer & Why  
> Each step loses 20% of the cases that survived the earlier steps, leaving $0.8^5 \approx 33\%$. The other 67% failed somewhere along the way.
>
> A later step only matters in cases that reached it. Those cases may differ from cases in general. For example, an early success may show that the team is well organized, which would raise the chance of later successes.

> [!question] 2. Apply it to a new case  
> A memo says: "Our vaccination drive has four required stages, each 85% likely. We are therefore about 85% confident of hitting the August target." Treat the stages as independent.
>
> A second reviewer, working alone from records of similar drives, forecasts 0.42.
>
> a. What does the memo's own breakdown imply?  
> b. What is the average of that result and the reviewer's forecast?  
> c. Funding has a break-even probability of 0.60, and it loses money below that. What do you advise on expected value?  
> d. The target is later met. Compare the Brier score of your average with the mean of the two separate scores.  
> e. Suppose all four stages rely on the same truck fleet. Which assumption needs another look?

> [!check]- Answer & Why  
> **a.** $0.85^4 \approx 0.52$. The memo gave the chance of one stage as the chance of all four.
>
> **b.** $(0.52 + 0.42) / 2 = 0.47$.
>
> **c.** Do not fund on these estimates. Both forecasts, and their average, are below 0.60.
>
> **d.** The average scores $(0.47 - 1)^2 \approx 0.281$. The separate scores are about 0.230 and 0.336, with a mean of 0.283. The average beats that mean but not the 0.52 forecast. One result is also too little to show who forecasts better.
>
> **e.** Independence. A shared fleet can make the stages succeed or fail together. If success at one stage raises the chance of the next, multiplying four stand-alone 0.85s understates the whole. In the fully tied case it would be 0.85, which is above break-even. So the funding advice could change. Ask for each stage's chance supposing the earlier stages succeeded.

### Retention Anchors

**Core ideas**

- **Decompose:** turn one big question into linked, checkable ones.
- **Chain:** when every step is required, multiply the chances along the path.
- **Routes:** when there are separate ways to succeed, add their path chances.
- **Average:** combine forecasts that were made separately for the same question.

**Cause and effect**

- More uncertain required steps → a smaller chance that all succeed.
- A corrected chance → a different expected value → possibly a different decision.
- Separate forecasts that disagree → an average that scores better than their mean score.

**Limits**

- Later chances must reflect the success of earlier steps.
- A breakdown is only as good as its step estimates, and it can miss a step or a route.
- Compare the result with a base rate.
- Averaging does not remove shared mistakes or guarantee a win over the best forecaster.

**Next:** you will use counts to work out how many of a set of alarms are real.
