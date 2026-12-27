## When Pay Buys More Effort

### Advance Organizer

This chapter asks what changes how hard people try. Here the question is when **tying a reward to results** raises those results. This helps you judge pay schemes, referral bonuses and "earn money for every upload" campaigns.

**Refresher (Fair Comparisons):** to credit a difference to one cause, compare conditions that differ in that one thing and are otherwise alike.

Two pay words appear throughout:

- **Hourly pay** (or a fixed wage) pays for time, whatever you produce in it.
- **Piece-rate pay** pays for each unit you produce, such as each box packed.

> [!question] Entry Prediction  
> Two teams of packers switch from hourly pay to pay per box.
>
> - **Team A** packs by hand, at whatever speed each person chooses.
> - **Team B** packs at a moving belt that delivers exactly 100 items an hour, and every item already gets packed.
>
> For each team, will output rise, fall or stay about the same? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Team A: expect a rise.** Working faster produces more boxes, and each extra box now pays.
>
> **Team B: expect about the same.** The belt sets the number of items. Trying harder cannot create a 101st item, however attractive the pay.
>
> The same pay change gives different predictions because the *tasks* differ.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three studies

**Key pressing.** In a large online experiment (DellaVigna and Pope), people alternately pressed two keys for 10 minutes. Everyone got a flat fee, and random assignment decided whether they also earned money for their score.

| Extra pay | Average score (rounded) |
| --- | --- |
| None | 1,500 |
| 1 cent per 100 points | 2,000 |
| 10 cents per 100 points | 2,200 |

**Tree planting.** A firm in British Columbia let a researcher (Shearer) randomly assign planters to pay per tree or a fixed daily wage. Planting was about 20% higher under pay per tree.

**School scores.** In a randomized trial in New York City schools (Fryer), some students were paid for scores on tests taken during the year. Researchers found no detectable gain on achievement tests.

#### Representational: what differs?

| Question | Key pressing | Tree planting | School scores |
| --- | --- | --- | --- |
| Does the person know what to do to get more? | Yes: press faster | Yes: plant faster | Possibly not |
| Is the result counted? | Each press pair | Each tree | Each test |
| Is own reward tied to own count? | Yes, when paid | Yes, under pay per tree | Yes |
| Measured gain? | Yes | Yes | None detected |

The school study paid for a result, but a student may not have known which actions would raise a test score. This is a **candidate mechanism** (a proposed cause), not a proven one. `[Inference]`

#### Name the parts

- An **effort-responsive task** is one where trying harder, longer or more carefully actually raises the result, using methods the person knows.
- A **reward-performance link** is the connection from a person's own result, through a measurement of it, to their own reward. A strong link is accurate, clear and known in advance.
- An **incentive effect** is the change in behavior *caused* by tying a reward to it, judged against a comparison condition without that tie.

```mermaid
flowchart LR
    A["Extra effort"] --> B{"Effort-responsive task?"}
    B -->|Yes| C["Better result"]
    B -->|No| X["Predict little or no gain"]
    C --> D{"Strong reward-performance link?"}
    D -->|Yes| E["More reward for the same person"]
    D -->|No| X
    E --> F["Predict an incentive effect: output rises"]
```

#### Abstract: the rule

**Predict a gain in the measured result when extra effort clearly raises it, it is measured well, and the person's own reward visibly rises with it.** The person must also want the reward. If any part is missing, do not predict the gain from the pay scheme alone.

### First-Principles Mechanism & Misconceptions

#### Why the link matters

Extra effort costs something: tiredness, attention or a skipped break. A reward link changes what that cost buys.

Suppose you earn $12 an hour and fold one extra flyer. Your extra pay is $0. At 6 cents per flyer, it is 6 cents.

Now suppose the 6 cents is split equally among 100 workers:

$$
\text{your extra pay per flyer}=\frac{6\text{ cents}}{100}=0.06\text{ cents}
$$

The scheme still "pays per flyer," but *your own* link is far weaker. Other things, such as teamwork or group expectations, could still matter, so examine them separately.

#### Worked example: the flyer shop

A shop's workers fold flyers by hand for $12 an hour. It considers 6 cents per correctly folded flyer.

| Step | Finding | Why this step matters |
| --- | --- | --- |
| 1. Effort-responsive? | Yes, faster careful folding yields more | Pay cannot buy output that effort cannot produce |
| 2. Measured well? | Yes, good folds are counted and misfolds rejected | A poor count weakens the link |
| 3. Own reward tied to own result? | Yes, 6 cents each, announced in advance | The person must see what extra work earns |
| 4. Prediction | Output will rise | Both conditions hold |
| 5. Fair comparison | Randomly assign shifts to each pay scheme, with the same workers and equipment | This guards against confounds, such as busy days getting one scheme |
| 6. Result (invented numbers) | Hourly: 200 per hour. Piece rate: 240 | Compare output on the same measure |

The estimated incentive effect is $240-200=40$ flyers per hour. The percent change is $40/200=20\%$.

At 200 flyers, piece pay equals $200\times6=1{,}200$ cents, the old $12. At 240 flyers it is $14.40.

#### Faded example: your turn

A company moves typists from hourly pay to pay per correct record.

- **Task:** typists can enter more records by concentrating harder. *(Effort-responsive.)*
- **Link:** software checks each record, and each typist is paid for their own. *(Strong.)*
- **Prediction:** output will rise.

Some typists then leave and new ones join. The whole team's average goes from 50 to 65 records an hour. Typists present both before and after go from 50 to 56.

> [!question] Finish the diagnosis
>
> 1. What is the percent change for the whole team, and for those who stayed?
> 2. Which is the better estimate of the incentive effect?
> 3. What keeps that estimate from being certain?

> [!check]- Answer & Why
>
> 1. Whole team: $15/50=30\%$. Stayers: $6/50=12\%$.
> 2. **12%**, because it follows the same people. The 30% mixes changed behavior with a change in *who is working*. The gap is 18 percentage points.
> 3. There is no random assignment or comparison group. New software, extra practice or a change in workload could also explain some of the 12%.

This split matters in real data. When the windshield company Safelite moved installers to piece rates, output per worker rose about 44% (Lazear). Only about half reflected the incentive effect on workers' own output. Much of the rest came from changes in who worked there. The switch was phased in, not randomly assigned.

#### Misconception 1: "Paying for a task always destroys motivation"

- **Predict:** this claim says paid key pressers and planters should do less.
- **Refute:** in both randomized comparisons above, paid effort was higher.
- **Repair:** "always" is wrong. Check the task, the measure and the link. These studies do not show that payment is harmless in every setting.

#### Misconception 2: "Incentives always raise effort"

- **Predict:** this claim says any reward should improve the result.
- **Refute:** the school-score payments produced no detectable achievement gain, and Team B's belt leaves no room for one.
- **Repair:** a reward needs something effort can move and a usable link to it. A flat result also does not prove nobody tried harder. Effort and output are different things.

#### Misconception 3: "A study result applies everywhere"

- **Predict:** this claim says every job switching to piece rates should gain 20%, as in tree planting.
- **Refute:** that figure came from particular planters, work conditions and rates. In key pressing, ten times the rate did not produce ten times the score.
- **Repair:** use the rule to predict a *direction* under stated conditions. Measure the *size* in the new setting, ideally with replication.

#### Misconception 4: "If I can name the effect, I have it handled"

- **Predict:** saying "that's an incentive effect" should settle the diagnosis, and knowing a bias by name should protect you from it.
- **Refute:** the label does not check the task, link or comparison. In illusory truth research, warnings can reduce the effect without reliably removing it.
- **Repair:** run the checks. Ask what was compared and what else changed.

### Contrasting Cases

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Left: a hand packer with a full supply bin can pack faster and finish more boxes. Right: a packer waits for items on a motorized belt that limits how many boxes can be filled.](Attachments/ch06_it02_v1.jpg)
*Same pay per box, different room for effort to change output.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

In the picture, the left station passes the first check. At the right station, the belt blocks it.

| Case | Effort moves result? | Own reward follows own result? | Prediction |
| --- | --- | --- | --- |
| **Example:** hand-picking fruit, paid per accepted basket | Yes | Yes | More baskets |
| **Example:** survey collector paid per complete, verified interview, with many people available to ask | Yes, by approaching more people | Yes | More interviews |
| **Non-example:** $5 per correct call of a fair coin | No, concentrating cannot reveal a random flip | Yes | Accuracy stays near chance |
| **Non-example:** clerk gets a bonus if national company sales rise | The clerk's own effort barely moves it | Very weak | Little gain expected from this bonus |

The coin case shows that a perfectly clear link is not enough. The sales case shows that a large, attractive bonus can still be only loosely connected to one person's effort.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Why might pay per unit raise output when hourly pay does not? Name the two main conditions.

> [!check]- Answer & Why  
> Under piece pay, one more unit directly earns more, so extra effort has a new payoff. Under hourly pay, that unit adds nothing immediately to pay.
>
> The conditions are an **effort-responsive task** and a strong **reward-performance link**, with a reward the person wants. Hourly workers may still work hard for other reasons.

> [!question] 2. Discrimination  
> Which scheme gives the clearest reason to predict an incentive effect?
>
> - A. A gardener is paid per garden bed properly weeded.
> - B. A shopper is paid if a randomly drawn number is even.
> - C. A bus driver is paid per trip, but the timetable fixes the number of trips.

> [!check]- Answer & Why  
> **A.** More or faster careful work can finish more beds, and each bed pays.
>
> B's result does not respond to effort. C's trip count is fixed by the timetable, so paying per trip leaves no room to add trips.

> [!question] 3. Novel transfer  
> A recycling campaign considers two plans:
>
> - **Plan A:** each household gets 5 cents for each bottle it returns.
> - **Plan B:** 5 cents per bottle goes into a pot split equally among 500 households.
>
> What does a household's own extra bottle earn it under each? Which plan gives the stronger reason to predict more returns?

> [!check]- Answer & Why  
> Plan A earns **5 cents**. Plan B earns $5/500=0.01$ cents for that household.
>
> **Plan A** has the much stronger reward-performance link. The prediction assumes households have more bottles they could return, can do so with extra effort and care about the money. It does not show that people will buy and recycle the same amounts as before.

> [!question] 4. Spiral link: fair comparison  
> A warehouse starts piece pay on the same day it posts "Most packers here finish 40 boxes an hour." Output rises. Can you credit the rise to piece pay? Design a fairer test.

> [!check]- Answer & Why  
> **Not by itself.** The poster states a **descriptive norm** (what others do), which is a rival explanation. Two things changed together, so they are confounded.
>
> Randomly assign comparable shifts or workers to hourly or piece pay, and give both the same poster or no poster. Keep equipment, workload and quality checks alike. Keeping the groups from influencing each other also helps.

### Retention Anchors

**Primitives**

- **Incentive effect:** behavior change caused by tying a reward to it.
- **Effort-responsive task:** more or better effort can raise the result.
- **Reward-performance link:** own result → accurate measure → own reward.

**Causal edges**

- Effort moves result + strong link + wanted reward → predict more measured output.
- Fixed pace or pure chance → little room for effort to help.
- Reward shared widely → weaker own link.
- Before-and-after change → may include new workers or other confounds.

**Refuted shortcuts**

- "Pay always destroys motivation."
- "Pay always raises effort."
- "One study's effect size applies everywhere."
- "Naming the mechanism is the same as testing it."
