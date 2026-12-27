## Scoring Forecasts with the Brier Score

### Advance Organizer

You are in Chapter 3, on testing your own confidence. Three tools carry over:

- A **calibration table** groups your forecasts by stated confidence and compares each group with its hit rate.
- A **base rate** is how often something happens in a reference class of similar cases.
- **Expected value from repeated plays** is the average result per play that you approach over many plays.

A calibration table leaves a gap. It can show that your numbers match reality, but it gives no single score, and it cannot tell an informative forecaster from one who repeats the same safe number. This unit closes that gap.

> [!question] Entry Prediction  
> You believe there is a 0.7 chance that a river will pass its alert level this week. Your penalty will be the **square** of the gap between your reported number and what happens (1 if it passes, 0 if it does not). Smaller is better.
>
> To get the smallest expected penalty, should you report 0.5, 0.7 or 1.0? Would your answer change if the penalty were the plain gap, not squared? Write down both answers.

> [!check]- Answer & Why  
> With the squared gap, report **0.7**. With the plain gap, report **1.0**, even though you do not believe the event is certain. The shape of the penalty decides whether exaggerating pays. The next section shows why.

### Concrete-to-Abstract Model

#### The concrete case

A disaster officer writes "0.7" in a memo. At the end of the week the river either passes the alert level or it does not, so the forecast is resolvable.

The **penalty** for one forecast is $(r - o)^2$, where $r$ is the reported probability and $o$ is the outcome: 1 for yes, 0 for no. If she reports 0.7 and the river passes, the penalty is $(0.7-1)^2 = 0.09$. If it does not pass, the penalty is $(0.7-0)^2 = 0.49$.

The **Brier score** is the mean of these penalties over many resolved forecasts. It runs from 0 (certain and always right) to 1 (certain and always wrong). Reporting 0.5 every time scores exactly 0.25. Brier's original 1950 version ranges from 0 to 2, so check which version a report uses. [wikipedia](https://www.wikipedia.com/wiki/Brier_score)

#### The structure

Before the week resolves, choosing what to report is a decision followed by a chance event.

```mermaid
flowchart LR
    D["Choose report r"] --> C(("River passes<br/>alert level?"))
    C -->|"yes: belief p = 0.7"| Y["penalty (r − 1)²"]
    C -->|"no: 1 − p = 0.3"| N["penalty r²"]
    Y -.->|"fold back"| E["Expected penalty"]
    N -.->|"fold back"| E
```

Here $p$ is what you believe and $r$ is what you say. They are separate numbers, and you control only $r$. Folding back the tree gives

$$
\text{expected penalty} = p(1-r)^2 + (1-p)r^2
$$

#### Tabulate it in code

```python
def expected_penalty(belief, report):
    penalty_if_yes = (report - 1) ** 2
    penalty_if_no = (report - 0) ** 2
    return belief * penalty_if_yes + (1 - belief) * penalty_if_no

belief = 0.7
results = []
for step in range(11):              # step goes 0, 1, ..., 10
    report = step / 10
    penalty = expected_penalty(belief, report)
    results.append((penalty, report))
    print(f"{report:.1f}  {penalty:.2f}")

best_penalty, best_report = min(results)  # pair with the smallest penalty
print("best report:", best_report)
```

The output should be as follows. The last column, for the plain gap $p(1-r) + (1-p)r$, is added for comparison.

| Report $r$ | Squared gap | Plain gap |
| --- | --- | --- |
| 0.0 | 0.70 | 0.70 |
| 0.1 | 0.57 | 0.66 |
| 0.2 | 0.46 | 0.62 |
| 0.3 | 0.37 | 0.58 |
| 0.4 | 0.30 | 0.54 |
| 0.5 | 0.25 | 0.50 |
| 0.6 | 0.22 | 0.46 |
| **0.7** | **0.21** | 0.42 |
| 0.8 | 0.22 | 0.38 |
| 0.9 | 0.25 | 0.34 |
| 1.0 | 0.30 | **0.30** |

The squared penalty bottoms out at your belief. The plain gap keeps falling as you exaggerate.

#### The invariant

The table checks one belief. Rearranging the equation covers every belief.

1. Expand the brackets: $p - 2pr + pr^2 + r^2 - pr^2$
2. Cancel the $pr^2$ terms: $r^2 - 2pr + p$
3. Add and subtract $p^2$: $(r^2 - 2pr + p^2) + p - p^2$
4. Group:

$$
\text{expected penalty} = (r-p)^2 + p(1-p)
$$

The first part, $(r-p)^2$, is the **cost of saying something other than what you believe**. A square is never negative, and it is zero only when $r = p$. The second part, $p(1-p)$, comes from the event being uncertain, and no report can remove it.

A **proper scoring rule** is one where telling the truth is a best strategy in expectation. It is *strictly* proper when the truth is the only best report. The Brier score is strictly proper for yes/no outcomes. The plain gap is not proper. [arxiv](https://arxiv.org/pdf/1806.07144v1)[arxiv](https://arxiv.org/pdf/2504.01781)

"Honest" means reporting what you actually believe. It does not mean your belief is correct. If events like this really happen in a long-run proportion $q$, the same algebra shows that a report of $q$ would score best, so better beliefs still earn better scores.

### Worked → Faded Practice + Misconception Repair

#### Worked example: what does exaggerating cost?

The officer believes 0.7 but writes 1.0 to sound decisive.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Penalty if yes | $(1.0-1)^2 = 0$ | Score each branch separately. |
| 2. Penalty if no | $(1.0-0)^2 = 1$ | A confident miss gets the maximum penalty. |
| 3. Fold back | $0.7 \times 0 + 0.3 \times 1 = 0.30$ | Weight each branch by her belief. |
| 4. Compare with honesty | $0.30 - 0.21 = 0.09$ | This equals $(1.0-0.7)^2$, as the invariant says. |
| 5. Repeat 100 times | $30$ versus $21$ expected total | Expected value per play adds up over repeated forecasts. |

#### Faded step

> [!question] Your turn  
> You believe there is a 0.2 chance that a key supplier will miss a deadline. A colleague says, "It probably won't happen, so just write 0."
>
> 1. The penalty if the deadline is missed and you wrote 0.2 is $(0.2-1)^2 = 0.64$. Find the other branch and fold back.
> 2. Find the expected penalty for writing 0.
> 3. Check the difference against $(r-p)^2$.

> [!check]- Answer & Why
>
> 1. The other branch is $0.2^2 = 0.04$. Fold back: $0.2 \times 0.64 + 0.8 \times 0.04 = 0.16$.
> 2. $0.2 \times 1 + 0.8 \times 0 = 0.20$.
> 3. $0.20 - 0.16 = 0.04 = (0-0.2)^2$.
>
> **Why:** writing 0 wins slightly on the 80% branch (0 instead of 0.04) but loses far more on the 20% branch (1 instead of 0.64). Rounding "unlikely" down to "impossible" costs you on average.

#### Misconception repair: "Quoting the base rate is skilled, because it is calibrated"

Over 100 weeks, the river passed the alert level in 30, a base rate of 0.3. Compare three forecasters.

| Forecaster | What they said | What happened | Brier score |
| --- | --- | --- | --- |
| Base-rate quoter | 0.3 all 100 weeks | 30 of 100 | 0.21 |
| Discriminator | 0.6 on 40 weeks; 0.1 on 60 weeks | 24 of 40; 6 of 60 | 0.15 |
| Overconfident | 1.0 on the same 40; 0.0 on the same 60 | 24 of 40; 6 of 60 | 0.22 |

The first two are **both perfectly calibrated**: every stated number matches its hit rate. Yet the discriminator scores much better, because her numbers separate risky weeks from quiet ones. The quoter's numbers separate nothing.

**Skill beyond the base rate** is how much you improve on always quoting the base rate. The usual measure is the Brier skill score: [wikipedia](https://www.wikipedia.com/wiki/Brier_score)

$$
\text{skill} = 1 - \frac{\text{your Brier score}}{\text{base-rate Brier score}}
$$

A value of 1 is perfect, 0 is no better than the base rate, and below 0 is worse than the baseline. [wikipedia](https://www.wikipedia.com/wiki/Brier_score)

- Base-rate quoter: $1 - 0.21/0.21 = 0$
- Discriminator: $1 - 0.15/0.21 \approx 0.29$
- Overconfident: $1 - 0.22/0.21 \approx -0.05$

The third row also breaks the idea that **confidence tracks accuracy**. The overconfident forecaster tells risky weeks from quiet ones exactly as well as the discriminator does, but claims certainty. The result is worse than saying 0.3 every week.

Quoting the base rate is still a sensible starting point when you know nothing about the particular case. It is the outside view. It just earns no credit for case-specific judgment.

> [!question] Quick check  
> An event has a base rate of 0.02. A memo boasts of a Brier score of 0.0196. Is that impressive?

> [!check]- Answer & Why  
> No, not by itself. Always saying 0.02 gives an expected score of $0.02 \times 0.98 = 0.0196$. **Why:** rare events make low scores easy to get, so a raw Brier score means little without the base-rate score beside it.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A procurement memo praises Analyst A: "Every time she said 20%, delays happened 20% of the time." She said 0.2 for all 50 contracts, and 10 were delayed.
>
> Analyst B forecast the same 50 contracts:
>
> - 0.7 on 10 contracts, of which 7 were delayed
> - 0.1 on 30 contracts, of which 3 were delayed
> - 0.0 on 10 contracts, of which none were delayed
>
> 1. Find both Brier scores and B's skill over the base rate.
> 2. The memo proposes paying bonuses using the plain gap instead. What would an analyst who believes 0.2 be tempted to report, and why?
> 3. In two sentences, explain why squaring the gap removes that temptation.

> [!check]- Answer & Why  
> **1.** A: $(10 \times 0.64 + 40 \times 0.04)/50 = 8.0/50 = 0.16$.
>
> B's total penalty by group:
>
> - 0.7 group: $7 \times 0.09 + 3 \times 0.49 = 2.10$
> - 0.1 group: $3 \times 0.81 + 27 \times 0.01 = 2.70$
> - 0.0 group: $0$
>
> B's score is $4.80/50 = 0.096$, and her skill is $1 - 0.096/0.16 = 0.40$.
>
> **Why:** A is calibrated but has zero skill over the base rate. B is also calibrated and identifies which contracts carry more risk.
>
> **2.** Report **0**. The expected plain gap is $0.2(1-r) + 0.8r = 0.2 + 0.6r$, which is smallest at $r = 0$. Honesty costs 0.32 and reporting 0 costs 0.20. **Why:** every step toward 0 gains on the likelier branch at the same rate it loses on the other, so the likelier branch always wins.
>
> **3.** With squaring, the penalty grows faster the further you are from the outcome, so pushing toward an extreme eventually adds more risk on one branch than it saves on the other. The balance point is exactly your belief, because expected penalty equals $(r-p)^2 + p(1-p)$.

### Retention Anchors

**Core primitives**

- Penalty for one forecast: $(r-o)^2$. Brier score: the mean penalty. Lower is better.
- Proper scoring rule: honest reporting is a best strategy in expectation.
- Skill: improvement over the base-rate score.

**Causal edges**

- Squared penalty → expected penalty is $(r-p)^2 + p(1-p)$ → any misreport adds cost.
- Same base-rate number every time → can be calibrated → zero skill.
- Overconfidence → large penalties on misses → useful information can score worse than none.

**Boundary conditions**

- The honesty guarantee is about **expected** penalty. A lucky exaggeration can still win on one week.
- It assumes the score is what you care about. A reward for something else, such as sounding decisive or avoiding blame, can still pull reports away from belief.
- Compare forecasters on the **same questions**, with enough of them to limit small-sample noise.
- Fix the base rate before outcomes are known where you can. Turning a score into a skill score can lose propriety, so reward forecasters on the Brier score itself and use skill to interpret results. [stormrisk.github.io](https://stormrisk.github.io/2008/jolliffe.pdf)

**Sources** (the 1950 paper, G. W. Brier, "Verification of forecasts expressed in terms of probability," was not opened for this unit)

- [Waghmare and Ziegel, review of proper scoring rules](https://arxiv.org/pdf/2504.01781)
- [Gneiting and Raftery, strictly proper scoring rules (2004 technical report, later published in 2007)](https://apps.dtic.mil/sti/pdfs/ADA459827.pdf)
- [Brier score overview, Wikipedia](https://www.wikipedia.com/wiki/Brier_score)
- [Jolliffe, 2008 paper on Brier skill scores](https://stormrisk.github.io/2008/jolliffe.pdf)
