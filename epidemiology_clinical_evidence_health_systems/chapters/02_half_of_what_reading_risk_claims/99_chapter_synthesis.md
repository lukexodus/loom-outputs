## Chapter 2 Synthesis: Half of What? Reading Risk Claims

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Claim: cuts risk in half"] --> Q{"Half of what?"}
    Q --> K{"What kind of number is it?"}
    K --> R["Risks or risk ratio"]
    K --> O["Odds ratio"]
    K --> HZ["Hazard ratio: event speed among those still at risk"]
    O -->|"close to risk ratio only if outcome is rare in both groups"| R
    HZ -->|"does not give a head count by itself"| S["Read survival curves at a stated time"]
    R --> A["Apply the risk ratio to a baseline, if it carries over"]
    B["Your baseline: same event, same time span"] --> A
    A --> D["Subtract: events spared or added per 1,000"]
    S --> D
    D --> N["NNT or NNH = 1000 / difference per 1,000"]
    N --> J["Put benefit and harm on the same ruler"]
    J --> U["State what still cannot be judged"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Relative** vs **absolute** risk reduction | You want the share of events removed | You want how many people are spared | Reading "50% lower" as "50 fewer in every 100" |
| **Risk** vs **odds** | You want "how many out of everyone" | A study reports yes compared with no | Treating 1 to 4 odds as a 1 in 4 risk (it is 1 in 5) |
| **Risk ratio** vs **odds ratio** | You can trust the risks in each group | The study design or analysis gives odds | Saying "times as likely" for a common outcome |
| **Risk ratio** vs **hazard ratio** | You compare totals by one fixed time | You compare how fast events happen over follow-up | Assuming HR equals the risk ratio at every time |
| **Head-count gap** vs **time gained** on survival curves | You pick a time and read across the two curves | You pick a share event-free and compare times | Reading HR 0.75 as "25% longer life" |
| **NNT** vs **NNH** | The treatment removes bad events | The treatment adds bad events | Comparing them across different time spans, or ignoring severity |
| **Trial baseline** vs **your baseline** | You describe what happened in the trial | You estimate what might happen in your group | Copying the trial's NNT onto a lower-risk person |
| **Risk** vs **person-time rate** | Everyone is followed for the same stated period | People are watched for different lengths of time | Reading "5 per 100 person-years" as a guaranteed 5 in 100 people |

### Interleaved Practice Set

> [!question] Problem 1: The night-shift headline  
> *All numbers in these problems are invented for practice.*
>
> A survey finds poor sleep in 60 of 100 night-shift workers and 30 of 100 day-shift workers. A headline says: "Night workers are 3.5 times as likely to sleep poorly."
>
> 1. Where did 3.5 come from, and is the wording right?
> 2. At another company, 10 of 100 day workers sleep poorly. If the relative difference carried over, what would you estimate for its night workers?

> [!check]- Answer & Why  
> **1.** It is the odds ratio. Night odds are 60/40 = 1.5. Day odds are 30/70 ≈ 0.43. Their ratio is 3.5.
>
> The **risk ratio** is 60/30 = **2**, so night workers were twice as likely to report poor sleep. The outcome is common, so the odds ratio sits much farther from 1.
>
> A fairer sentence: "Poor sleep was reported by 600 per 1,000 night workers and 300 per 1,000 day workers." The survey alone does not show that night work *caused* the difference.
>
> **2.** 100 per 1,000 × 2 = **200 per 1,000**, or 100 extra. Multiplying by 3.5 would wrongly give 350. This remains an *if* estimate.

> [!question] Problem 2: Which tablet is stronger?  
> Two separate one-year trials study the same event.
>
> - **Tablet A:** 4 per 1,000 without it, 2 per 1,000 with it.
> - **Tablet B:** 150 per 1,000 without it, 120 per 1,000 with it.
>
> 1. Which spared more people *in its own trial*?
> 2. If both relative effects held in a group with a baseline of 150 per 1,000, which would spare more?

> [!check]- Answer & Why
>
|  | Tablet A | Tablet B |
| --- | --- | --- |
| Relative risk reduction | 50% | 20% |
| Spared in own trial | 2 per 1,000 | 30 per 1,000 |
| NNT in own trial | 500 | about 33 |
| Spared at baseline 150 (if the ratio holds) | 75 per 1,000 | 30 per 1,000 |
| NNT at baseline 150 | about 13 | about 33 |
>
> **1.** B spared more in its trial, because its group had far more events to prevent.
>
> **2.** A would spare more, *if* its ratio really holds in the higher-risk group. Neither trial tested that here, and no harms are reported. This is not enough to choose a tablet.

> [!question] Problem 3: The "30% longer" advert  
> A trial reports a hazard ratio of 0.70 for first heart attack. The survival curves show the share still free of heart attack:
>
| Time | Comparison | Treated |
| --- | --- | --- |
| 2 years | 95.0% | 96.5% |
| 10 years | 70% | 78% |
>
> An advert says: "Stay heart-attack free 30% longer!"
>
> 1. How many people per 1,000 are spared by each time point, and what is the NNT?
> 2. Is the advert justified?

> [!check]- Answer & Why  
> **1.**
>
> - **2 years:** 50 − 35 = **15 per 1,000** spared. NNT ≈ 67.
> - **10 years:** 300 − 220 = **80 per 1,000** spared. NNT = 12.5, or about 13.
>
> **2.** No. A hazard ratio compares the *speed* of events among people still at risk. It does not say how much extra event-free time anyone gets.
>
> It is also not one fixed risk ratio. The relative reduction in risk is 30% at 2 years (15/50) but about 27% at 10 years (80/300).

> [!question] Problem 4: Your patient, not the trial's  
> A five-year trial of a tablet reports:
>
| Event | Without tablet | With tablet |
| --- | --- | --- |
| Stroke | 80 per 1,000 | 60 per 1,000 |
| Serious bleeding | 10 per 1,000 | 22 per 1,000 |
>
> A woman's estimated five-year stroke risk without the tablet is 20 per 1,000. Compare the benefit in the trial with her estimated benefit, then consider the harm.

> [!check]- Answer & Why  
> **Trial:** 20 strokes prevented per 1,000 (NNT 50) and 12 extra serious bleeds per 1,000 (NNH about 83).
>
> **Her benefit, if the stroke risk ratio of 0.75 applies:** 20 × 0.75 = 15, so **5 strokes prevented per 1,000** (NNT 200).
>
> **Her harm:** we were not given her bleeding risk. *If* she had the same 12 extra per 1,000 as the trial group, extra bleeds would outnumber strokes prevented.
>
> Counts alone do not settle the choice, because a stroke and a serious bleed may differ in severity and in how much she fears each one.

### Novel Transfer Challenge

> [!question] The fish-pond additive  
> A seller's leaflet says: **"Cuts the odds of disease death by over 60%! Only 5% of treated fish were stunted."**
>
> The small print describes a six-month test with 1,000 fish per group:
>
| Outcome | No additive | Additive |
| --- | --- | --- |
| Died of the disease | 400 | 200 |
| Stunted | 20 | 50 |
>
> On your farm, about 60 of every 1,000 fish die of this disease over six months.
>
> 1. Check the "over 60%" claim and restate it in head counts.
> 2. Estimate the benefit on your farm.
> 3. Put the harm on the same ruler.
> 4. What if you harvest at three months?

> [!check]- Answer & Why  
> **1. Odds versus risk.** Odds of death are 400/600 ≈ 0.67 without the additive and 200/800 = 0.25 with it. The odds ratio is 0.375, a 62.5% cut in *odds*.
>
> The **risk** fell from 400 to 200 per 1,000, which is a **50%** cut. That is 200 deaths prevented per 1,000 fish (NNT 5).
>
> **2. Your baseline.** If the risk ratio of 0.5 carries over, 60 becomes 30. That is **30 deaths prevented per 1,000** (NNT about 33).
>
> Do not calculate 60 × 0.375. That treats an odds ratio as a risk ratio.
>
> **3. Harm.** "Only 5%" hides the comparison group. Stunting rose from 20 to 50 per 1,000, so there were **30 extra per 1,000** (NNH about 33).
>
| Per 1,000 fish, six months | Test ponds | Your farm (*if* scenario) |
| --- | --- | --- |
| Deaths prevented | 200 | 30 |
| Extra stunted | 30 | 30, assuming the same added risk |
>
> The same product that looked clearly favourable in the test could be a close trade-off for you.
>
> **4. Three months.** The six-month figures cannot simply be halved, because deaths may not happen at a steady pace. You would need three-month results or survival curves.
>
> **Still unknown:** whether your ponds, fish, disease strain and dosing match the test; how much chance affected the small stunting counts; and what a death, a stunted fish and the additive each cost you.
