## The Worst Stores Improved: Regression to the Mean

### Advance Organizer

You are in **Noise: What Luck Alone Can Do**. In *Deal Again*, you saw that the same deck can give different results. Here, luck meets a **choosing rule**: someone picks the worst (or best) cases and then watches what happens to them.

This solves a common headline problem: *"We helped the strugglers, and they improved!"*

**The path:** first averages and luck, then scores built from two parts, then what picking the lowest scores does, and finally how to test a claim of improvement. We need luck and averages first because the whole effect comes from how luck averages out.

All stores, studies and numbers in this unit are invented for teaching.

> [!question] Prerequisite Check
>
> 1. What is the average of 40, 55 and 55?
> 2. A card says −15, 0 or +15, each equally likely. Over very many draws, what is the average card?

> [!check]- Answer & Why
>
> 1. **50**, because $150 \div 3 = 50$.
> 2. **0**. Each value turns up about one third of the time, so the −15s and +15s cancel.
>
> If either felt shaky, redo it with real slips of paper before continuing. Everything below rests on these two ideas.

> [!question] Entry Prediction  
> A chain's stores average 70 points on a monthly sales score. The three lowest stores average 50. Suppose **nobody helps them**. Next month, what would you expect their average to be?
>
> (a) about 50 (b) somewhere between 50 and 70 (c) about 70
>
> Choose one and say why.

> [!check]- Answer & Why  
> Usually **(b)**, when scores are partly lasting quality and partly luck.
>
> (a) would be right if luck played no part. (c) would be right if the scores were *all* luck. The next section shows why the mix lands in between.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A score has two parts

Think of each month's score as:

- **Usual level** (call it "skill"): what stays with the store from month to month, such as its location or staff.
- **Luck**: what does not repeat, such as one rainy week or a surprise bulk order.

This is the idea of **a score as skill plus luck**.

Our chain has 9 stores, with usual levels of 55, 70 or 85. Each month, each store draws a fresh luck card: −15, 0 or +15. To make counting easy, suppose Month 1 gave each luck card exactly once to each kind of store.

| Usual level | Luck −15 | Luck 0 | Luck +15 |
| --- | --- | --- | --- |
| 55 | **40** | **55** | 70 |
| 70 | **55** | 70 | 85 |
| 85 | 70 | 85 | 100 |

The bold scores are the **three worst stores**.

#### Step 2: Worked example, the worst three

| Store | Usual level | Month 1 luck | Month 1 score | Possible Month 2 scores | Long-run Month 2 average |
| --- | --- | --- | --- | --- | --- |
| A | 55 | −15 | 40 | 40, 55, 70 | 55 |
| B | 55 | 0 | 55 | 40, 55, 70 | 55 |
| C | 70 | −15 | 55 | 55, 70, 85 | 70 |
| **Average** | **60** | **−10** | **50** |  | **60** |

1. **Split the group's score.** $50 = 60 + (-10)$. These stores are somewhat weaker than average, *and* they had a bad month.
2. **Ask what carries over.** The usual level of 60 stays, because nothing has changed the stores.
3. **Ask what does not carry over.** The −10 was last month's luck. The new cards average 0.
4. **Conclude.** Expected Month 2 average: $60 + 0 = 60$.

The group rises 10 points **with no help at all**. It does not reach 70, because these stores really are weaker on average.

Any single month can come out higher or lower than 60. The 60 is the average over many repeats of Month 2.

> [!question] Faded Example: the best three  
> The top three scored 100, 85 and 85. Their usual levels are 85, 85 and 70. Nothing is done to them.
>
> 1. Average Month 1 score?
> 2. Average usual level?
> 3. Average Month 1 luck?
> 4. Expected Month 2 average, and why?

> [!check]- Answer & Why
>
> 1. **90**
> 2. **80**
> 3. **+10**, because $90 - 80 = 10$.
> 4. **80**. The usual level stays, while the new luck averages 0.
>
> The best fall by 10 for the same reason the worst rise by 10. If you got 70, you removed the skill along with the luck. Return to the worked example, step 2.

#### Step 3: The picture

**Drift with no help (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" width="100%" role="img">  
<title>Drift with no help (svg_diagram): top and bottom groups move toward the overall average</title>  
<text x="150" y="35" text-anchor="middle" font-size="14" fill="`#888888`">Month 1 (groups picked)</text>  
<text x="430" y="35" text-anchor="middle" font-size="14" fill="`#888888`">Month 2 (no help)</text>  
<line x1="150" y1="190" x2="430" y2="190" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="150" y1="90" x2="430" y2="140" stroke="`#d9822b`" stroke-width="3" />  
<line x1="150" y1="290" x2="430" y2="240" stroke="`#2f80ed`" stroke-width="3" />  
<circle cx="150" cy="90" r="6" fill="`#d9822b`" /><circle cx="430" cy="140" r="6" fill="`#d9822b`" />  
<circle cx="150" cy="290" r="6" fill="`#2f80ed`" /><circle cx="430" cy="240" r="6" fill="`#2f80ed`" />  
<circle cx="150" cy="190" r="6" fill="`#888888`" /><circle cx="430" cy="190" r="6" fill="`#888888`" />  
<text x="135" y="95" text-anchor="end" font-size="14" fill="`#d9822b`">Top three: 90</text>  
<text x="135" y="195" text-anchor="end" font-size="14" fill="`#888888`">All nine: 70</text>  
<text x="135" y="295" text-anchor="end" font-size="14" fill="`#2f80ed`">Bottom three: 50</text>  
<text x="445" y="145" font-size="14" fill="`#d9822b`">80</text>  
<text x="445" y="195" font-size="14" fill="`#888888`">70</text>  
<text x="445" y="245" font-size="14" fill="`#2f80ed`">60</text>  
</svg>

#### Step 4: The general rule

**Selecting on extremes** means choosing cases *because* their scores were unusually high or low.

**Regression to the mean** means that such cases are expected to score closer to the average next time. ("Regression" here means moving back, and "mean" means average.)

$$
\text{score} = \text{usual level} + \text{luck}
$$

$$
\text{expected change with no help} = 0 - \text{picked group's average luck at picking}
$$

For our worst three: $0 - (-10) = +10$.

This rule assumes that usual levels stay the same and that each new round of luck is fresh and averages zero.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A very low score is easier to get if you are weak **and** unlucky. So when you collect the lowest scores, you also collect more bad luck than good.

```mermaid
flowchart LR
  S["Usual level (stays)"] --> M1["Month 1 score"]
  L1["Month 1 luck (does not repeat)"] --> M1
  M1 --> P["Picked as worst"]
  P --> C["Coaching"]
  S --> M2["Month 2 score"]
  L2["Month 2 luck (fresh)"] --> M2
  C -. "effect? this is the claim" .-> M2
```

The Month 1 score has two causes, so it is a **collider**. Picking stores by that score is selecting on a shared effect. The filter leaves you with a group whose Month 1 luck leans bad.

Next month's luck is not "paying the stores back." It owes them nothing. It is simply no longer filtered to be bad.

#### Boundary conditions

| Situation | What to expect |
| --- | --- |
| Scores are all usual level, no luck | No drift |
| Scores are all luck | The picked group's expected score returns fully to the overall average |
| A mix of both | Partial drift; a bigger role for luck means more drift |
| Cases picked by coin flip | No drift caused by picking |
| Luck lingers, such as months of roadworks | Less drift while it lasts |

#### Misconception: "The worst ones improved after help, so the help worked"

Now picture 900 stores following the same pattern. The worst 300 average 50.

> [!question] Predict  
> All 300 get coaching. Next month they average 60. How many of those 10 points did coaching cause?

> [!check]- Answer & Why  
> **You cannot tell from this.** In our model, 60 is exactly what happens with no help.
>
> In a real chain you would not know that number. Coaching might add to the drift, do nothing, or even hurt while the drift hides the harm.

**Refute.** Coaching and improvement appear together, but that association does not show cause. The picking rule alone can produce the improvement.

**A bigger group does not fix it.** With 300 stores the group average wobbles less than with 3, so the drift from 50 to 60 shows up *more reliably*.

**A tempting wrong repair:** compare with the other 600 stores. In our model, those stores average 80 in Month 1 and are expected to average 75 in Month 2.

- Coached worst stores: $+10$
- Other stores: $-5$
- Apparent gain from coaching: $10 - (-5) = 15$ points, even though coaching did **nothing**

Those stores fail the stand-in test. They do not show what would have happened to the worst stores.

**Repair.** Take the 300 equally extreme stores and let a coin flip decide which get coaching.

| Group (about 150 each) | Month 1 | Month 2 | Change |
| --- | --- | --- | --- |
| Worst stores, coached | 50 | 66 | +16 |
| Worst stores, not coached | 50 | 60 | +10 |

Both groups drift. The **extra 6 points** is the estimate of coaching's average effect. It is still an estimate, because luck can leave some gap between two groups, especially small ones.

### Contrasting Cases

| Case | Picked for an extreme score? | Does the score include luck? | Reading |
| --- | --- | --- | --- |
| Lowest quiz scorers get tutoring, then score higher | Yes, low | Yes (guesses, a bad night) | A rise is expected even without tutoring |
| Road junctions with last year's most crashes get cameras, then have fewer | Yes, high | Yes (crash counts vary by chance) | A fall is expected even without cameras |
| Best seller gets a bonus, then sells less | Yes, high | Yes | A fall does not show the bonus backfired |
| **Non-example:** shortest adults measured Monday, again Tuesday | Yes, low | Hardly any | Expect almost no drift |

In the first three cases the help, or the bonus, may still have an effect. The before-and-after change just cannot measure it.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why the lowest scorers tend to improve with no help. Use "usual level" and "luck."

> [!check]- Answer & Why  
> Picking the lowest scores collects cases with low usual levels, bad luck, or both, so the group's luck leans bad. The usual level carries over. The bad luck does not, because new luck is fresh. The expected score therefore moves toward the average.
>
> If your answer was "luck has to balance out," revisit "Why it happens." Nothing is owed.

> [!question] 2. Discrimination  
> Coaching does nothing and usual levels are stable. In which design is a rise expected?
>
> (a) Pick the worst stores by October's score, then measure change from October to November.  
> (b) Pick the worst stores by October's score, then measure change from November to December.  
> (c) Pick stores by coin flip, then measure change from October to November.

> [!check]- Answer & Why  
> **Only (a).** October's bad luck helped choose the stores *and* sits in the starting score.
>
> In (b), October's luck was used for picking, but November and December both have fresh luck. No change is expected between them. In (c), picking has nothing to do with luck.

> [!question] 3. Novel transfer  
> Headline: *"Reading app works! The 200 lowest scorers out of 5,000 students rose from 42 to 51."*
>
> Judge the claim. Then say what evidence you would want.

> [!check]- Answer & Why  
> The headline does not establish that the app works. The students were picked for extreme low scores, and test scores include luck, so some rise is expected anyway. A group of 200 does not remove that drift.
>
> Ask for equally low scorers, split by coin flip into app and no-app groups, tested the same way. Compare the two changes. If the no-app group rose from 42 to 48, the estimated app effect would be 3 points, not 9.

> [!question] 4. Spiral link  
> (i) How does this connect to *"90% Recovered!" Compared to What?*  
> (ii) How is this filter like, and unlike, the one in *The Planes That Came Back*?

> [!check]- Answer & Why  
> (i) "They went from 50 to 60" has no comparison. The counterfactual is what **these same kinds of cases** would have done without help, and it may well be improvement.
>
> (ii) In both, a filter decides which cases get your attention, and ignoring the filter misleads you. With the planes, the crucial cases were missing from view. Here, every store may be on record, but you follow a group chosen partly by its luck.

If questions 1 and 2 were not solid, rebuild the nine-store table from memory before moving on.

### Retention Anchors

**Primitives**

- Score = usual level + luck.
- Selecting on extremes means picking cases *because* of very high or low scores.
- Regression to the mean is the expected drift toward the average.

**Causal edges**

- Usual level → every month's score.
- One month's luck → that month's score only, in this model.
- Extreme score → getting picked → group whose luck leans the same way.

**Refuted**

- "They improved after help, so it worked." The same rise can happen with no help.
- "A bigger group removes the drift." It only makes the group average steadier.
- "Luck owes them a good month." New luck is just fresh.
- "Any untreated group will do." It must be similarly extreme.

**The question to ask:** *Were they picked for being extreme, and what happened to equally extreme cases that got no help?*
