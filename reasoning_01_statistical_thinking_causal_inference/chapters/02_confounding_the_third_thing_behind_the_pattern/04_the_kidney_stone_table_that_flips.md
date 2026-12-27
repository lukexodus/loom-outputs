## The Kidney Stone Table That Flips

### Advance Organizer

You have learned to split a comparison into slices so that a confounder is held fixed. This unit shows what can happen when you do: **the winner inside every slice can be the loser in the total.** A headline that reports only the total can then point you the wrong way.

Two ideas carry over:

- **Like with like (ch02.it03):** inside one stratum (slice), the patients are alike on the thing you sliced by.
- **Group sizes matter (ch00.it04):** an overall rate built from groups leans toward the rate of the bigger group.

The next unit, ch02.it05, shows how to rebuild a fair overall number. Here the job is to explain why the raw totals can mislead.

> [!question] Entry Prediction  
> Doctors compare two treatments, A and B. For **small** kidney stones (hard mineral lumps in the kidney), A succeeds more often than B. For **large** stones, A again succeeds more often than B. Every patient is in exactly one of these two groups.
>
> With all patients added together, which treatment has the higher success rate?  
> (a) It must be A. (b) It must be B. (c) It could be either.
>
> Commit to one, with a reason, before opening the answer.

> [!check]- Answer & Why  
> **(c).** The two slice results do not say how many patients of each kind got each treatment, and the totals depend on that. In the real study below, B comes out ahead overall. If you chose (a), your reasoning is right under one condition, which you are about to find.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Picture this headline: **"Keyhole removal beats open surgery: 83% success against 78%."**

The numbers come from a real study of kidney stone treatments (Charig and colleagues, 1986). Treatment A was open surgery. Treatment B removed the stone through a small "keyhole" cut in the back. The doctors did not assign treatments by chance. The researchers recorded what happened to patients.

#### The table

"Small" means a stone under 2 cm across.

| Stone size | A: successes / patients | A rate | B: successes / patients | B rate | Higher rate |
| --- | --- | --- | --- | --- | --- |
| Small | 81 / 87 | **93%** | 234 / 270 | 87% | A |
| Large | 192 / 263 | **73%** | 55 / 80 | 69% | A |
| **All patients** | 273 / 350 | 78% | 289 / 350 | **83%** | **B** |

- A **sliced comparison** reads the rows one at a time: small against small, large against large.
- A **pooled comparison** adds the slices together first and reads only the bottom row.

When the pooled comparison points the opposite way from every slice, it is called **Simpson's paradox**, or reversal on pooling.

#### Who got which cases?

| Share of each treatment's patients | A | B |
| --- | --- | --- |
| Small stones (higher success under both) | about 25% | about 77% |
| Large stones (lower success under both) | about 75% | about 23% |

This breakdown is the **case mix**: what share of each group's cases are easier or harder. Here it is very unequal. A mostly treated large stones, and B mostly treated small ones.

#### Picture it as two balance beams

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Two balance beams. Treatment A's small-stone and large-stone blocks are each further right than Treatment B's. A's heaviest block is the large-stone one and B's heaviest is the small-stone one, so A's balance point lies left of B's.](Attachments/ch02_it04_v1.jpg)
*Each A block sits right of B's matching block, but A's weight is mostly on harder cases, so its balance point ends up left of B's.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

How to read the picture:

- A block's **position** is the success rate in one slice.
- A block's **size** is the number of patients in that slice.
- The **balance point** is the overall rate.

**Where the analogy breaks:** it shows only the arithmetic. It cannot tell you why the heavy blocks landed where they did, whether luck moved a block, or whether a treatment caused any success.

#### The abstract rule

Each overall rate is a weighted average, where the weights are the shares:

$$
\text{overall rate} = (\text{share small} \times \text{rate small}) + (\text{share large} \times \text{rate large})
$$

- A: $0.25 \times 93 + 0.75 \times 73 \approx 78$
- B: $0.77 \times 87 + 0.23 \times 69 \approx 83$

**Invariant:** an overall rate always lies between its slice rates, closer to the slice with more cases.

A's total can be anywhere from 73% to 93%, and B's anywhere from 69% to 87%. These ranges overlap, so the shares can put either treatment on top.

#### Worked example: judging the headline

| Step | What you do | Why this step |
| --- | --- | --- |
| 1. Read the slices | A is ahead for small stones (93 vs 87) and large stones (73 vs 69). | Each row compares like with like on size. |
| 2. Read the pool | B is ahead overall (83 vs 78). | This is the number the headline used. |
| 3. Compare case mix | A had about 75% large stones, B about 23%. | Unequal shares mean the totals average different kinds of cases. |
| 4. Test the slicing variable | Size was there before treatment, is linked to which treatment was given, and affects success. | These make size a confounder, so the pooled gap mixes the effect of size with the effect of treatment. |
| 5. Give the verdict | The headline's causal claim does not hold. The slices lean toward A. | The slices remove the size difference. They do not remove other differences. |

#### Faded example: your turn

> [!question] Finish steps 3 to 5  
> A report says: "Airline Q is more punctual than Airline P."
>
| Airport | P: on time / flights | Q: on time / flights |
| --- | --- | --- |
| Clear-weather | 95 / 100 = 95% | 810 / 900 = 90% |
| Foggy | 720 / 900 = 80% | 75 / 100 = 75% |
| All | 815 / 1,000 = 81.5% | 885 / 1,000 = 88.5% |
>
> Steps 1 and 2 are done: P is ahead at both airports, and Q is ahead overall.  
> Now (3) compare the case mix, (4) say why airport weather is or is not a confounder, and (5) give a verdict.

> [!check]- Answer & Why  
> 3. P flew 90% of its flights from the foggy airport. Q flew only 10% from there.  
> 4. Weather is a confounder here. It affects punctuality, it is linked to which airline is flying, and the airline does not create it.  
> 5. The claim that Q's operations make flights more punctual is not supported. Q's total is high mainly because most of its flights are the easier kind. At each airport, P did better.

### First-Principles Mechanism & Misconceptions

#### Why the flip happens

Stone size does two jobs at once. It changes how likely success is, and it is linked to which treatment a patient got. That is a fork.

```mermaid
graph TD
  S["Stone size (there before treatment)"] --> T["Which treatment is given"]
  S --> Y["Success or failure"]
  T --> Y
```

A likely reason for the first arrow is that doctors used the bigger operation for the harder stones (confounding by indication). The table shows the imbalance but does not prove the reason for it.

The size of the two gaps explains the flip:

- **Between sizes,** under the same treatment, success differs by about 18 to 20 percentage points.
- **Between treatments,** for the same size, it differs by only about 4 to 6 points.

So who received the easy cases moved the totals more than which treatment was used. The direction of bias here is a **flip**.

A reversal needs both of these:

1. The slicing variable is linked to the outcome.
2. The treatments have unequal case mix on it.

Both together still do not guarantee a flip. The imbalance has to be big enough to outweigh the gap inside the slices.

#### The main misconception

> [!question] Predict  
> A classmate says: "A can't win both rows and lose the total. Someone added wrong." How would you check, and what do you expect to find?

> [!check]- Refute and Repair  
> **Refute:** recount. A has $81 + 192 = 273$ successes out of $87 + 263 = 350$. B has $234 + 55 = 289$ out of $270 + 80 = 350$. Every number is correct.
>
> **Repair:** "Winning every slice means winning overall" is guaranteed only when both treatments have the same case mix. Percentages cannot be added like counts. Each one carries the weight of its own group, and A and B put their weight in different places.

#### Three more traps

- **"More patients would fix it."** Multiply every count in the table by 100. Every percentage stays the same, and so does the flip. A larger study reduces the wobble from luck, but not an imbalance built into who gets what.
- **"B goes with more success, so B causes it."** The pooled table shows an association. The causal question is what would have happened to the *same* patients under the other treatment.
- **"Statistics proved it."** A label such as "p < 0.05" (a chance-related score covered later) does not show that two groups were alike, so it cannot by itself make a causal claim true.

#### How far can you trust "A is better"?

The slices are more informative than the pool here, but they are not final proof:

- Patients could differ in other ways, such as age or general health (leftover and unmeasured confounding).
- With groups of these sizes, luck could account for a good part of gaps of 4 to 6 points.
- Slices do not automatically beat totals. The argument here rests on size being a confounder.

| Study design | Protection against this problem | Where it stops |
| --- | --- | --- |
| **Randomized controlled trial** (chance, like a coin flip, assigns treatment) | Stone size cannot steer the assignment, so case mix tends to come out similar. | Small trials can be uneven by luck. Adding together trials that split patients in different proportions can bring unequal mix back. |
| **Natural experiment** (something outside patients' and doctors' choices splits people) | It helps if the split had nothing to do with stone size or other causes of success. | That "if" has to be checked. Start by comparing the case mix. |
| **Regression** (a computer method for comparing like with like on several variables) | It can account for recorded variables such as size, if set up suitably. | It cannot hold fixed what nobody recorded. |

### Contrasting Cases

**Case 1, a website test.** A new checkout page was shown mostly to computer visitors, who buy more often than phone visitors.

| Visitor | Old: bought / visits | New: bought / visits |
| --- | --- | --- |
| Phone | 80 / 800 = 10% | 16 / 200 = 8% |
| Computer | 60 / 200 = 30% | 224 / 800 = 28% |
| All | 140 / 1,000 = 14% | 240 / 1,000 = 24% |

The new page is worse for both kinds of visitor but looks 10 percentage points better overall.

**Case 2 (non-example) and Case 3 (near miss), two reading-lesson studies.** Each compares lesson X with lesson Y. The figures are pass rates.

|  | Case 1: checkout | Case 2: lessons, equal mix | Case 3: lessons, unequal mix |
| --- | --- | --- | --- |
| Mix of easier cases | Old 20%, New 80% | X 50%, Y 50% | X 90%, Y 10% |
| Stronger readers (X vs Y) | not applicable | 90% vs 85% | 90% vs 85% |
| Struggling readers (X vs Y) | not applicable | 50% vs 45% | 50% vs 45% |
| Gap inside slices | New 2 points behind | X 5 points ahead | X 5 points ahead |
| Pooled gap | New 10 points **ahead** | 70% vs 65%: X 5 ahead | 86% vs 49%: X **37** ahead |
| Diagnosis | Reversal | No distortion from reading level | Gap inflated, no reversal |

Case 3 matters: **the absence of a flip does not make a pooled comparison safe.** Unequal case mix can also exaggerate a gap.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain how a treatment can do better in every slice and worse overall.

> [!check]- Answer & Why  
> Each overall rate is a weighted average of slice rates, weighted by that treatment's own case mix. If the better treatment gets mostly hard cases, its total is pulled toward its hard-case rate. The other treatment's total is pulled toward its easy-case rate, which can be higher. A complete answer names both the **unequal mix** and the **different success rates of easy and hard cases**.

> [!question] 2. Discrimination  
> Which report shows Simpson's paradox?
>
|  | Easy: new vs old | Hard: new vs old | All: new vs old |
| --- | --- | --- | --- |
| Report X | 180/200 vs 40/50 | 20/50 vs 60/200 | 200/250 vs 100/250 |
| Report Y | 170/200 vs 45/50 | 25/50 vs 110/200 | 195/250 vs 155/250 |

> [!check]- Answer & Why  
> **Report Y.** New is behind on easy cases (85% vs 90%) and on hard cases (50% vs 55%), yet ahead overall (78% vs 62%).
>
> Report X has unequal mix too, but new is ahead everywhere: 90% vs 80%, 40% vs 30%, and 80% vs 40%. The total exaggerates the gap without reversing it.

> [!question] 3. Novel transfer  
> Headline: "Patients die far more often at City Hospital than at Town Clinic." How serious each patient's illness was is recorded on arrival.
>
| On arrival | City: deaths / patients | Town: deaths / patients |
| --- | --- | --- |
| Serious | 90 / 900 | 15 / 100 |
| Mild | 1 / 100 | 18 / 900 |
>
> Find the slice and overall death rates per 1,000. Does the table support avoiding City if you are seriously ill? Name one thing that could still mislead you.

> [!check]- Answer & Why
>
| Per 1,000 | City | Town |
| --- | --- | --- |
| Serious | 100 | 150 |
| Mild | 10 | 20 |
| All | 91 | 33 |
>
> **No.** City has the lower death rate in both slices. Its total is higher because 90% of its patients arrived seriously ill, against 10% at Town. Here a *lower* rate is better, so check the direction before naming a winner.
>
> Something that could still mislead: "serious" is a broad slice, and the two places may get different patients within it, or patients of different ages.

> [!question] 4. Spiral link (ch00.it04)  
> Treatment A succeeds in 93% of small-stone cases, 73% of large-stone cases, and 78% overall. Without using patient counts, work out roughly what share of its patients had large stones.

> [!check]- Answer & Why  
> **About three quarters.** Call the large-stone share $h$. Each step toward all-large moves the rate from 93 toward 73, a span of 20 points. So $93 - 20h = 78$, which gives $h = 0.75$. The total sits close to 73 because most of the weight is there.

### Retention Anchors

**Primitives**

- **Case mix:** the share of easier and harder cases in each group.
- **Sliced comparison:** like against like, one stratum at a time.
- **Pooled comparison:** all slices added together before comparing.
- **Simpson's paradox:** every slice points one way and the pool points the other.

**Causal edges (kidney stones)**

- Stone size → which treatment was given
- Stone size → success
- Treatment → success (the effect you want to judge)

**Refuted**

- "A reversal must be an arithmetic error." Correct counts can produce it.
- "A bigger sample removes it." The same imbalance at a larger size gives the same flip.
- "No reversal means the total is fine." The total can still exaggerate or hide a gap.
- "The slices prove causation." Other confounders may remain.

**One question to ask of any total:** *did the groups being compared get the same kinds of cases?*
