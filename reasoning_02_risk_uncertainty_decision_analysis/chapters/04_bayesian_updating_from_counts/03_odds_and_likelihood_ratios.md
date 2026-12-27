## Odds and Likelihood Ratios

### Advance Organizer

**Goal:** update a belief with one multiplication, and judge whether a piece of evidence is strong or nearly worthless.

**Refresher:** Bayes' rule finds how likely a claim is after seeing evidence, by taking all the cases that show the evidence and asking what share of them make the claim true.

**Use this procedure when:**

- You have a yes-or-no claim , such as "this project will be late".
- You have a **prior** (your probability before the evidence).
- You know how often the evidence  appears when  is true **and** when  is false.

> [!question] Entry Prediction  
> A memo says: "This new pump will survive the rainy season. It passed the factory test, and 95% of pumps that survived had passed that test."
>
> Does passing the test raise the chance that this pump survives? Commit to yes, no, or cannot tell, and say why.

> [!check]- Answer & Why  
> **Cannot tell.** The memo gives the pass rate among survivors only. You also need the pass rate among pumps that **failed**.
>
> If 95% of failed pumps also passed, the test does not separate the two groups, and your belief should not move at all. If 99% of failed pumps passed, a pass should slightly *lower* your belief in survival. The evidence "fits" survival in all these cases. Fitting is not the same as supporting.

### Conceptual Why + Worked Example

#### Odds: for compared with against

A probability compares the cases **for** a claim with **all** cases. **Odds** compare the cases for it with the cases **against** it.

If 50 of 200 projects were late:

- Probability of late:
- Odds of late: , which simplifies to  ("1 late for every 3 on time")

To convert in each direction, where  is a probability:

For odds written as , the probability is . In this unit, odds always means odds **in favor** of the claim. Some betting markets quote odds against, so check which you are reading.

#### Likelihood ratio: how well the evidence separates

The **likelihood ratio** (LR) compares how often the evidence shows up in the two worlds:

The top is the detection rate. The bottom is the false-alarm rate.

#### Why one multiplication works

Suppose there are  cases where  is true and  where it is false. The evidence appears in a fraction  of the first group and a fraction  of the second.

After seeing the evidence, only  true cases and  false cases remain. Their odds are:

So:

This is the **odds-form update**. It is Bayes' rule with the shared total cancelled out, because both sides of the odds are divided by the same group of evidence cases.

#### Worked example: a missed milestone

A city office has records of 200 similar projects, of which 50 finished late. A current project has just missed its first milestone. In the records, 30 of the 50 late projects missed it, and so did 15 of the 150 on-time projects. Will this one be late?

```mermaid
flowchart TD
    A["200 past projects"] --> L["Late: 50"]
    A --> O["On time: 150"]
    L -->|"60%"| LM["Late and missed: 30"]
    L -->|"40%"| LN["Late but met: 20"]
    O -->|"10%"| OM["On time but missed: 15"]
    O -->|"90%"| ON["On time and met: 135"]
    LM --> R["Among those that missed: 30 to 15, or 2 to 1"]
    OM --> R
```

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Name the claim | = "late" | Every rate must refer to the same claim. |
| 2. Prior odds |  | This is the outside view, before looking at this project's details. |
| 3. Likelihood ratio |  | A miss is 6 times as common among late projects. |
| 4. Multiply | , so | The evidence rescales the balance of for and against. |
| 5. Convert back |  | Decisions using expected value need a probability. |

**Count check:** 45 projects missed the milestone, and 30 of them were late. . ✓

#### The same office, a different clue

Now consider a different clue **on its own**, starting again from : the contractor says, "We are confident we will finish on time."

Records show that contractors said this in 141 of 150 on-time projects (94%) and in 45 of 50 late projects (90%).

The statement sounds highly relevant and fits an on-time finish very well. It moves the chance of lateness only from 25% to about 24%. Late contractors sound almost as confident as punctual ones, so here **confidence tells you very little about accuracy**.

#### Reading the strength of evidence

These bands are a rough working guide, not a formal standard.

| LR above 1 (raises ) | LR below 1 (lowers ) | Strength |
| --- | --- | --- |
| 1 to 1.25 | 0.8 to 1 | Nearly worthless |
| 1.25 to 3 | 0.33 to 0.8 | Weak |
| 3 to 10 | 0.1 to 0.33 | Moderate |
| Over 10 | Under 0.1 | Strong |

An LR of exactly 1 changes nothing. An LR of 0.1 pushes against  as hard as an LR of 10 pushes for it.

**Strength is not the same as the final probability.** Here is the same  applied to different starting points:

| Prior probability | Prior odds | Posterior odds | Posterior probability |
| --- | --- | --- | --- |
| 1% |  |  | about 6% |
| 25% |  |  | about 67% |
| 50% |  |  | about 86% |
| 90% |  |  | about 98% |

### Faded Example

> [!question] Fill in the missing steps  
> A supplier may default (fail to deliver because it cannot pay its debts) this year. In similar cases, 5% default. A credit warning has appeared. It appears for 70% of suppliers that default and 14% of those that do not.
>
> A backup contract costs $30,000 and would prevent a $200,000 loss if the supplier defaults.
>
> 1. Claim:  = "supplier defaults"
> 2. Prior odds  ______
> 3. ______
> 4. Posterior odds  ______
> 5. Posterior probability  ______
> 6. Break-even probability for the backup  ______
> 7. Decision, and would it differ without the warning? ______

> [!check]- Answer & Why  
> 2. . Compare defaulters with non-defaulters, not with everyone.  
> 3. . The warning is 5 times as common among defaulters.  
> 4. , or .  
> 5. .  
> 6. . Above this, the expected loss avoided exceeds the cost.  
> 7. **Buy the backup**, since 21% is above 15%. Without the warning, 5% is below 15%, so you would not. The evidence changed the decision even though default is still unlikely.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Only one rate is known | "70% of defaulters had the warning" cannot give an LR. | Find the rate among non-defaulters. If you must guess, label it a guess. |
| Multiplying a probability by the LR | , which is impossible as a probability. | Convert to odds, multiply, then convert back. |
| Reading the LR as the answer | does not mean "6 to 1 that  is true". | Multiply by the prior odds first. |
| "Not " is too narrow | Comparing two explanations while a third is possible gives only the odds *between those two*. | For the probability of , "not " must cover every other case. |
| Rates come from the wrong reference class | The arithmetic is correct but describes different kinds of cases. | Check that past cases resemble this one. |
| Rates come from a few cases | Small-sample noise can swing the LR sharply. | Test a range of plausible rates. |
| Prior of exactly 0% or 100% | No finite LR can move it. | Reserve these for claims that are logically certain or impossible. |

**Sensitivity check.** In the milestone example, suppose the false-alarm rate might be anywhere from 10% to 40%. The LR then runs from 6 down to 1.5, and the posterior from about 67% down to 33%. If your decision flips inside that range, the false-alarm rate is what you need to investigate.

This unit handles **one** piece of evidence at a time. Do not yet multiply several ratios together: that needs extra conditions, which come next.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A policy memo says: "Our pilot program hit its target, and 90% of programs that succeeded city-wide had a successful pilot. City-wide success is therefore about 90% likely."
>
> Records show that 20% of piloted programs succeed city-wide. Among those that **failed** city-wide, 60% also had a successful pilot.
>
> Find the posterior probability, rate the strength of the evidence, and name the memo's error.

> [!check]- Answer & Why
>
> - Prior odds:
> - Posterior odds: , or
> - Posterior probability:
>
> The evidence is **weak**. The memo reversed the condition: it treated "pilot succeeded, given city-wide success" as "city-wide success, given pilot succeeded". It also ignored both the 20% base rate and the many failed programs with good pilots.

> [!question] Transfer: what would it take to act?  
> An emergency office will evacuate a district early only if the probability of severe flooding is above 40%. When a storm alert is issued, the base rate of severe flooding is 10%.
>
| Clue | Seen before severe floods | Seen before non-severe events |
| --- | --- | --- |
| A: river gauge above warning mark | 75% | 10% |
| B: heavy rain upstream | 95% | 76% |
>
> First find the smallest LR that would justify evacuating. Then judge each clue **separately**, as if it were the only one observed.

> [!check]- Answer & Why  
> **Required LR.** The threshold of 40% is odds of . The prior odds are .
>
> **Clue A:** . Posterior odds are , about 45%. **Evacuate.**
>
> **Clue B:** . Posterior odds are , about 12%. **Do not evacuate on this clue alone.**
>
> B appears before more severe floods than A does (95% against 75%), yet it is far weaker because it is also common when no severe flood follows. A clue's strength comes from the **gap between the two worlds**, measured as a ratio.
>
> This answers only the single-clue cases. It does not tell you what to do when both appear.

### Retention Anchors

**Decision triggers**

- "This is consistent with our theory" → ask, "How often would we see it if the theory were false?"
- "X% of successes had this trait" → ask for the percentage of failures that had it.
- A forecast moves sharply on new information → work out the LR and see whether it justifies the move.

**Invariants**

- Posterior odds = prior odds × LR.
- LR above 1 raises the claim, below 1 lowers it, and exactly 1 leaves it unchanged.
- Odds  means probability .

**Error traps**

- Evidence that fits a claim can be neutral, or even count against it.
- A high detection rate alone says nothing about strength.
- Strong evidence applied to a tiny prior can still leave a small probability.
- A small probability can still justify action when the loss at stake is large.
