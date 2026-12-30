## Your Baseline, Not the Trial's

### Advance Organizer

**Where you are:** You can read one trial and work out its absolute risk reduction (ARR), relative risk reduction (RRR) and number needed to treat (NNT). In *Same Test, Different Crowd*, you saw that one test gives different predictive values in different crowds.

**The problem this unit solves:** A trial studied *those* people. A patient, a town or a health budget involves *other* people. What benefit should *they* expect?

---

> [!question] Entry Prediction  
> A headline says: **"New pill cuts stroke risk by 25%."**
>
> In the trial, high-risk adults were assigned by chance to the pill or to no pill. Over 5 years, strokes occurred in 200 per 1,000 without it and 150 per 1,000 with it.
>
> Ana is low-risk. Among 1,000 people like her, 20 would have a stroke in 5 years without the pill. If all 1,000 take it, about how many strokes are prevented?
>
> **A)** 50 **B)** 5 **C)** 250
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **B) 5**, assuming the pill removes the same *fraction* of risk in people like Ana. A quarter of 20 is 5.
>
> - **A** copies the trial's difference (50) onto a group that only had 20 strokes coming.
> - **C** reads "25%" as 25 out of every 100 *people*. It means 25% of the *strokes that would have happened*.

---

### Concrete-to-Abstract Model

#### Concrete: two patients, one pill

Ben resembles the trial participants. Ana does not. Picture 1,000 copies of each.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 265" role="img" aria-label="Two bars drawn to the same scale. A quarter of each is prevented: 50 of 200 strokes in the high-risk group and 5 of 20 in the low-risk group." style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Same fraction removed, different number prevented (svg_diagram)</title>  
 <text x="280" y="16" text-anchor="middle" fill="currentColor">Strokes per 1,000 over 5 years (svg_diagram)</text>  
 <rect x="100" y="30" width="90" height="50" fill="`#e08a3c`" />  
 <rect x="100" y="80" width="90" height="150" fill="`#7a8aa0`" />  
 <text x="198" y="60" fill="currentColor">50 prevented</text>  
 <text x="198" y="160" fill="currentColor">150 still happen</text>  
 <rect x="340" y="210" width="90" height="5" fill="`#e08a3c`" />  
 <rect x="340" y="215" width="90" height="15" fill="`#7a8aa0`" />  
 <text x="438" y="213" fill="currentColor">5 prevented</text>  
 <text x="438" y="230" fill="currentColor">15 still happen</text>  
 <line x1="80" y1="230" x2="450" y2="230" stroke="currentColor" />  
 <text x="145" y="250" text-anchor="middle" fill="currentColor">Ben: 200 at risk</text>  
 <text x="385" y="250" text-anchor="middle" fill="currentColor">Ana: 20 at risk</text>  
</svg>

The orange slice is **one quarter of each bar**. The bars differ tenfold in height, so the slices do too.

It works like a 25%-off coupon: it saves more on a big bill than on a small one. The comparison breaks in two places. A coupon saves every shopper something for certain, while the pill changes the outcome for only a few people. A shop also *fixes* its discount rate, while we only *assume* the pill's fraction stays the same.

#### Representational: the procedure

This move is called **applying a relative effect to a new baseline**.

```mermaid
flowchart TD
    A["Trial: risk ratio = treated risk / untreated risk"] --> C["Multiply: new treated risk = new baseline x risk ratio"]
    B["Target group: its OWN untreated risk, same outcome, same time span"] --> C
    D{"Is it reasonable that the ratio stays the same here?"} -->|Yes| C
    D -->|No or unknown| E["Stop or label the result as doubtful"]
    C --> F["Subtract: ARR = new baseline - new treated risk"]
    F --> G["NNT = 1,000 / ARR per 1,000"]
```

#### Abstract: the rule

Let $p_0$ be the target group's **own** baseline risk, and $RR$ the trial's risk ratio.

$$
\text{treated risk} = p_0 \times RR
$$

$$
ARR = p_0 \times (1 - RR) = p_0 \times RRR
$$

Borrowing $RR$ from the trial rests on the **constant-relative-effect assumption**: *the treatment multiplies risk by the same number in the target group as it did in the trial.*

With $RR = 0.75$:

| Untreated risk per 1,000 (5 years) | Treated risk | ARR per 1,000 | NNT |
| --- | --- | --- | --- |
| 400 | 300 | 100 | 10 |
| 200 (the trial) | 150 | 50 | 20 |
| 20 (Ana) | 15 | 5 | 200 |
| 4 | 3 | 1 | 1,000 |

**The invariant:** under this assumption, ARR grows and shrinks in proportion to baseline risk.

#### You have seen this shape before

Take a test with 90% sensitivity and 90% specificity:

| Prevalence per 1,000 | True positives | False positives | Positive predictive value |
| --- | --- | --- | --- |
| 200 | 180 | 80 | $180/260 \approx 69\%$ |
| 20 | 18 | 98 | $18/116 \approx 16\%$ |

|  | Carried across crowds (an assumption) | Recalculated for each crowd |
| --- | --- | --- |
| Testing | sensitivity, specificity | predictive values |
| Treatment | risk ratio | ARR, NNT |

The *spectrum effect* warned you that test accuracy can change with the kind of patients tested. A risk ratio can change too.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Claim:** "The trial showed 50 strokes prevented per 1,000, so treating 1,000 people like Ana prevents 50."

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Extract the ratio | $150/200 = 0.75$ | This is the part we are willing to carry over. |
| 2. Get Ana's baseline | 20 per 1,000, 5 years, stroke | It must come from information about people like her, matched on outcome and time span. |
| 3. State the assumption | Ratio is 0.75 for her group too | Without this, the trial gives no number for her. |
| 4. Apply it | $20 \times 0.75 = 15$ | This estimates her group's risk on the pill. |
| 5. Subtract | $20 - 15 = 5$ per 1,000 | This is the benefit in people. |
| 6. Convert | $1000/5 = 200$ | 200 people like Ana take it for 5 years to prevent one stroke. |

**Verdict:** The claim is 10 times too large. For Ana herself, the estimated 5-year risk moves from 2% to 1.5%: **0.5 percentage points**, not 25.

#### Misconception repair: "The trial's absolute benefit applies to everyone"

Test it on the last row of the table. That group has 4 strokes per 1,000. Preventing 50 would leave $4 - 50 = -46$ strokes. That is impossible: **you cannot prevent events that were never going to happen.**

The ratio never produces a negative risk here, because it removes a share of what is there. That makes it *possible* to carry over, but does not make it *true*.

The evidence for carrying it over is practical. Reviewers at Cochrane, an organisation that combines results from many trials, report that ratios hold steadier between risk groups than absolute differences do. This is a tendency, not a law. A large 2024 re-analysis suggested that the ratio shifts with baseline risk in perhaps one in five pooled comparisons. Baseline risk is hard to measure in such work, so treat that fraction as approximate. [training-noproxy.cochrane.org](https://training-noproxy.cochrane.org/handbook/archive/v5.1/chapter_12/12_5_3_expressing_absolute_risk_reductions.htm)[abstracts.cochrane.org](https://abstracts.cochrane.org/2024-prague-global-evidence-summit/variability-relative-treatment-effect-among-populations-low)

#### When the assumption fails

- **The treatment's target is missing.** An antibiotic tested on confirmed bacterial throat infections cannot be expected to give the same ratio across all sore throats, many of which are viral.
- **The treatment is used differently.** A changed dose, or people skipping doses, can change the ratio.
- **The time span differs.** A 5-year ratio applied to 20 years adds a further assumption that the effect lasts.

#### Check which ratio you hold

The multiplication above is for a **risk ratio**. An **odds ratio** multiplies *odds*. Suppose baseline risk is 40% and the odds ratio is 0.5:

$$
\text{odds} = \tfrac{0.40}{0.60} \approx 0.667 \;\rightarrow\; 0.667 \times 0.5 \approx 0.333 \;\rightarrow\; \text{risk} = \tfrac{0.333}{1.333} = 25\%
$$

Multiplying the risk directly would give 20%, which is wrong. A **hazard ratio** compares event rates over time. It is close to a risk ratio when events are rare, but not identical.

#### Faded practice 1

> [!question] Fill in the last three steps  
> A trial in care homes tested a balance programme. Falls with injury over 1 year: 300 per 1,000 without it, 210 per 1,000 with it. Apply it to active older adults living at home, whose baseline is 60 per 1,000 per year.
>
> 1. $RR = 210/300 = 0.70$
> 2. Baseline: 60 per 1,000, same outcome, same year
> 3. Treated risk = ?
> 4. ARR = ?
> 5. NNT = ?
>
> Then name one reason the assumption might fail.

> [!check]- Answer & Why  
> 3. $60 \times 0.70 = 42$ per 1,000  
> 4. $60 - 42 = 18$ per 1,000  
> 5. $1000/18 \approx 56$
>
> The trial's ARR was 90 per 1,000. Yours is one fifth as large because the baseline is one fifth as large.
>
> **Possible failure:** care-home residents may fall mainly from weak balance, while active adults may fall during riskier activities that balance training does less to prevent. That would push the ratio toward 1, meaning less effect.

#### Faded practice 2: a funding proposal

> [!question] Where should the courses go?  
> A health office can pay for 1,000 treatment courses at $10 each. The trial's risk ratio is 0.60. Group A has a baseline of 150 per 1,000 and Group B has 30 per 1,000, both over 1 year. For each group, find the events prevented and the cost per event prevented.

> [!check]- Answer & Why
>
| Group | Events prevented | Cost per event prevented |
| --- | --- | --- |
| A | $150 \times 0.40 = 60$ | $10{,}000/60 \approx$ $167 |
| B | $30 \times 0.40 = 12$ | $10{,}000/12 \approx$ $833 |
>
> The same spending prevents five times as many events in Group A, because Group A has five times as many events available to prevent. This assumes the ratio is 0.60 in both groups. It informs the funding choice but does not settle it by itself.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three sentences or fewer, explain to a friend why one treatment can have an NNT of 20 for one person and 200 for another. Include what you are assuming.

> [!check]- Answer & Why  
> **Model answer:** "We assume the treatment removes the same fraction of risk in both people. The first person starts with ten times more risk, so that fraction is ten times more actual risk. Ten times the ARR means one tenth the NNT."
>
> A complete answer has all three links: **same ratio (assumed) → different baseline → different ARR and NNT**. "It works better in one person" misses the point, since the relative effect is identical.

> [!question] 2. Transfer to a new case  
> During an outbreak, a trial gave a preventive medicine to people living with an infected person. Infections over 2 weeks were 100 per 1,000 without it and 40 per 1,000 with it.
>
> A city now proposes giving it to all residents, whose 2-week risk is 2 per 1,000. The proposal says: "This will prevent 60 infections per 1,000 residents."
>
> Judge the claim. Give the corrected estimate, the NNT, and the assumption. What could change your answer a month from now?

> [!check]- Answer & Why
>
> - **The claim is impossible:** only 2 infections per 1,000 were expected.
> - **Ratio:** $40/100 = 0.40$
> - **Treated risk:** $2 \times 0.40 = 0.8$ per 1,000
> - **ARR:** $2 - 0.8 = 1.2$ per 1,000, so the claim is 50 times too large
> - **NNT:** $1000/1.2 \approx 833$
> - **Assumption:** the medicine cuts risk by the same 60% in ordinary residents as in household contacts. Differences in exposure or in how reliably people take it could break this.
> - **A month from now:** an outbreak's risk can rise or fall quickly. If the 2-week risk became 20 per 1,000 and the ratio held, ARR would be 12 and NNT about 83.
>
> This counts only direct protection of those who take the medicine. Preventing one infection may also prevent others from catching it, which this calculation leaves out.

---

### Retention Anchors

**Core primitives**

- **Baseline risk ($p_0$):** the untreated risk of *your* group, for a stated outcome and time span.
- **Applying a relative effect:** $p_0 \times RR$, then subtract from $p_0$.
- **Constant-relative-effect assumption:** the ratio from the trial holds in the target group.

**Causal edges**

- Higher baseline → larger ARR → smaller NNT
- Lower baseline → smaller ARR → larger NNT
- Ratio changes in the target group → the borrowed estimate is wrong

**Boundary conditions**

- Match the outcome and the time span.
- Question the assumption when the cause of risk, the kind of patient, the dose or the adherence differs.
- Do not multiply a risk by an odds ratio as though it were a risk ratio.

**One line to keep:** *Borrow the trial's ratio with care, but bring your own baseline.*
