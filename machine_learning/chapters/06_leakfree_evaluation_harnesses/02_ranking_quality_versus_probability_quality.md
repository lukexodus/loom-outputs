## Ranking Quality versus Probability Quality

### Advance Organizer

**Where you are.** A classifier such as logistic regression gives each case a number between 0 and 1. We call it a **score**. In ch05.it01 the score came from the sigmoid, $p=\sigma(z)$. In ch06.it01 you picked one **threshold**, flagged every case at or above it, and counted a confusion matrix.

**The problem.** One threshold shows the model at only one setting. It also leaves two different questions mixed together:

1. **Ranking quality:** do positive cases tend to get higher scores than negative cases?
2. **Probability quality:** when the model says 0.8, does the event happen about 80% of the time?

A model can do well on one and badly on the other.

**Refresher (ch06.it01).** TP and FP are true and false alarms, FN is a missed positive, and TN is a correctly ignored negative. Precision is $TP/(TP+FP)$ and recall is $TP/(TP+FN)$.

Assume every number in this unit is computed on held-out cases, which were not used to fit the model.

> [!question] Entry Prediction  
> Model B's scores are Model A's scores divided by 10. So 0.90 becomes 0.09.
>
> Which of these change?
>
> 1. The order of the cases
> 2. The best precision and recall you can reach by choosing the threshold freely
> 3. The truth of the statement "a score of 0.90 means a 90% chance"
>
> Write down your answer and a reason.

> [!check]- Answer & Why  
> Only **3** changes.
>
> Dividing by 10 keeps the order. Any set of cases you could flag with A, you can flag with B by dividing the threshold by 10 too. So the same confusion matrices are available.
>
> The numbers themselves are now ten times smaller. If A's probabilities were honest, B's cannot be.

### Concrete-to-Abstract Model

#### Step 1: a grounded case

A fraud model scores 10 transactions. Label 1 means fraud. We **sort by score, highest first**, then lower the threshold one row at a time. Each row means "flag everything from here up".

There are $P=4$ frauds and $N=6$ honest transactions. Two rates are needed:

- **True positive rate (TPR)** $=TP/P$. This is recall under another name.
- **False positive rate (FPR)** $=FP/N$. It is the share of honest cases that get flagged.

| Rank | Score | Label | TP | FP | TPR (recall) | FPR | Precision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.95 | 1 | 1 | 0 | 0.25 | 0.00 | 1.00 |
| 2 | 0.90 | 1 | 2 | 0 | 0.50 | 0.00 | 1.00 |
| 3 | 0.80 | 0 | 2 | 1 | 0.50 | 0.17 | 0.67 |
| 4 | 0.70 | 1 | 3 | 1 | 0.75 | 0.17 | 0.75 |
| 5 | 0.60 | 0 | 3 | 2 | 0.75 | 0.33 | 0.60 |
| 6 | 0.55 | 0 | 3 | 3 | 0.75 | 0.50 | 0.50 |
| 7 | 0.40 | 1 | 4 | 3 | 1.00 | 0.50 | 0.57 |
| 8 | 0.30 | 0 | 4 | 4 | 1.00 | 0.67 | 0.50 |
| 9 | 0.20 | 0 | 4 | 5 | 1.00 | 0.83 | 0.44 |
| 10 | 0.10 | 0 | 4 | 6 | 1.00 | 1.00 | 0.40 |

#### Step 2: draw the two curves

- The **ROC curve** (the name is historical, "receiver operating characteristic") plots TPR against FPR. Start at (0, 0). Each fraud moves you **up** by $1/P$. Each honest case moves you **right** by $1/N$.
- The **precision-recall (PR) curve** plots precision against recall, using the same rows.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 285" role="img" style="max-width:100%;height:auto">  
<title>ROC and precision-recall curves for the ten transactions (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M50 30 V230 H250" />  
<path d="M330 30 V230 H530" />  
<path d="M50 230 L250 30" stroke-dasharray="4 4" opacity="0.5" />  
<path d="M330 150 H530" stroke-dasharray="4 4" opacity="0.5" />  
</g>  
<polyline points="50,230 50,180 50,130 83,130 83,80 117,80 150,80 150,30 183,30 217,30 250,30" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<polyline points="380,30 430,30 430,97 480,80 480,110 480,130 530,116 530,130 530,141 530,150" fill="none" stroke="`#d9702b`" stroke-width="2" />  
<g fill="`#d9702b`">  
<circle cx="380" cy="30" r="3" /><circle cx="430" cy="30" r="3" /><circle cx="430" cy="97" r="3" /><circle cx="480" cy="80" r="3" /><circle cx="480" cy="110" r="3" /><circle cx="480" cy="130" r="3" /><circle cx="530" cy="116" r="3" /><circle cx="530" cy="130" r="3" /><circle cx="530" cy="141" r="3" /><circle cx="530" cy="150" r="3" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="90" y="18">ROC curve (svg_diagram)</text>  
<text x="380" y="18">PR curve</text>  
<text x="120" y="262">FPR, 0 to 1</text>  
<text x="398" y="262">Recall, 0 to 1</text>  
<text x="10" y="34">TPR 1</text>  
<text x="290" y="34">Prec 1</text>  
<text x="38" y="245">0</text>  
<text x="318" y="245">0</text>  
<text x="170" y="145">random order</text>  
<text x="340" y="166">base rate 0.4</text>  
</g>  
</svg>

In the PR picture, the dots are the real settings. The lines only show the order in which you visit them. Precision can fall and then rise again, so the curve zigzags.

#### Step 3: what is the area under the ROC curve?

**AUC** means "area under the curve", here the ROC curve. Only rightward steps add area. Each has width $1/6$ and a height equal to the current TPR:

$$
AUC=\tfrac16(0.5+0.75+0.75+1+1+1)=\tfrac{5}{6}\approx 0.833
$$

Now see why this has a plain meaning. The height at a rightward step is *the fraction of frauds ranked above that honest case*. So in general:

$$
AUC=\sum_{\text{negatives}}\frac1N\cdot\frac{\#\text{positives above it}}{P}=\frac{\#\text{(positive, negative) pairs in the right order}}{P\cdot N}
$$

Here that is 20 of 24 pairs.

**Invariant:** AUC is the chance that a randomly chosen positive outscores a randomly chosen negative, with a tie counting one half. It uses only the **order** of the scores.

(Tied scores are flagged together, giving one diagonal segment. The area under it, computed as width times average height, is exactly the half credit.)

The PR curve is often summarised by **average precision (AP)**: the mean of the precision values at the rows where a positive appears. This assumes no ties.

$$
AP=\frac{1+1+0.75+4/7}{4}\approx 0.830
$$

#### Step 4: calibration asks a different question

A model is **calibrated** when its stated probabilities match observed frequencies:

$$
P(Y=1\mid \hat p=q)=q
$$

In words: collect all cases given probability $q$. A fraction $q$ of them should be positive.

Take 1000 new cases. Model A gives only three different scores. Model B relabels them but keeps the order.

| Group | Cases | Actual frauds | Observed fraction | Model A says | Model B says |
| --- | --- | --- | --- | --- | --- |
| Low | 600 | 60 | 0.10 | 0.10 | 0.40 |
| Middle | 300 | 150 | 0.50 | 0.50 | 0.80 |
| High | 100 | 90 | 0.90 | 0.90 | 0.99 |

Both models have the same order, so both have AUC $\approx 0.814$. Only A is calibrated on these cases. This comparison of stated against observed is called a **reliability table**.

```mermaid
flowchart TD
    S["Scores on held-out cases"] --> O["Order of the scores"]
    S --> V["Numeric values of the scores"]
    L["True labels"] --> R["ROC curve and AUC"]
    O --> R
    L --> P["Precision-recall curve"]
    O --> P
    B["Base rate (share of positives)"] --> P
    V --> C["Calibration check"]
    L --> C
    C --> D["Can a cost formula use the score as a probability?"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: why calibration changes money and decisions

A missed fraud costs 4 units. A false alarm costs 1 unit. Correct decisions cost 0.

**Step 1: derive the threshold.** Suppose a case is fraud with true probability $p$. Flagging it costs $(1-p)\cdot 1$ on average. Ignoring it costs $p\cdot 4$. *Why compare these?* We want the cheaper action. Flag when

$$
(1-p)\,C_{FP} < p\,C_{FN}\iff p>\frac{C_{FP}}{C_{FP}+C_{FN}}=\frac15=0.2
$$

**Step 2: apply it to Model A.** It flags Middle and High, 400 cases with 240 frauds. There are 160 false alarms and 60 missed frauds. Cost $=160+4\cdot 60=400$.

**Step 3: apply it to Model B.** All its scores exceed 0.2, so it flags all 1000. There are 700 false alarms. Cost $=700$.

**Why they differ.** The formula assumed the score *is* $p$. B broke that assumption. Its AUC could not warn you, because AUC never reads the values.

B's ranking is still usable. A threshold of 0.6 on B flags the same cases as 0.2 on A. You would have to find that threshold from labelled validation data instead of reading it from the formula.

**Link to ch05.it01.** The sigmoid always returns a number between 0 and 1, but that alone does not make it honest. For unpenalised logistic regression with an intercept, the gradient $X^\top(p-y)$ is zero at the minimum. The intercept column is all ones, so $\sum_i(p_i-y_i)=0$. The *average* predicted probability therefore equals the base rate on the training data. This says nothing certain about each group, or about new data.

#### Worked Example 2: build it in NumPy

Two helpers are new. `np.argsort` returns the positions that would sort an array. `np.cumsum` returns running totals.

```python
import numpy as np

def curve_points(y, s):
    """TP and FP counts at each distinct threshold, highest first."""
    order = np.argsort(-s)                     # high score to low
    y, s = y[order], s[order]
    tp = np.cumsum(y)                          # positives flagged so far
    fp = np.cumsum(1 - y)                      # negatives flagged so far
    last = np.append(s[1:] != s[:-1], True)    # last row of each tied block
    return tp[last], fp[last]

def roc_auc(y, s):
    tp, fp = curve_points(y, s)
    tpr = np.concatenate(([0.0], tp / y.sum()))
    fpr = np.concatenate(([0.0], fp / (1 - y).sum()))
    width = fpr[1:] - fpr[:-1]
    height = (tpr[1:] + tpr[:-1]) / 2          # average height handles ties
    return np.sum(width * height)

def pairwise_auc(y, s):
    diff = s[y == 1][:, None] - s[y == 0][None, :]   # every pos-neg pair
    return np.mean((diff > 0) + 0.5 * (diff == 0))

def average_precision(y, s):
    tp, fp = curve_points(y, s)
    recall = np.concatenate(([0.0], tp / y.sum()))
    precision = tp / (tp + fp)
    return np.sum((recall[1:] - recall[:-1]) * precision)

y = np.array([1, 1, 0, 1, 0, 0, 1, 0, 0, 0])
s = np.array([.95, .90, .80, .70, .60, .55, .40, .30, .20, .10])

assert np.isclose(roc_auc(y, s), 20 / 24)
assert np.isclose(pairwise_auc(y, s), 20 / 24)       # two methods agree
assert np.isclose(average_precision(y, s), (1 + 1 + 3/4 + 4/7) / 4)
assert np.isclose(roc_auc(y, s / 10), roc_auc(y, s)) # order is all that counts
```

The labels `y` must be integers 0 and 1, and both classes must be present. Otherwise a rate divides by zero.

#### Faded Practice

> [!question] Complete the missing rows  
> Here $P=3$ and $N=5$.
>
| Score | Label | TPR | FPR | Precision |
| --- | --- | --- | --- | --- |
| 0.9 | 1 | 1/3 | 0 | 1 |
| 0.8 | 0 | 1/3 | 1/5 | 1/2 |
| 0.7 | 1 | ? | ? | ? |
| 0.6 | 1 | ? | ? | ? |
| 0.5 | 0 | 1 | 2/5 | 3/5 |
| 0.4 | 0 | 1 | 3/5 | 1/2 |
| 0.3 | 0 | 1 | 4/5 | 3/7 |
| 0.2 | 0 | 1 | 1 | 3/8 |
>
> Then find AUC by counting pairs, and find AP.

> [!check]- Answer & Why  
> Row 0.7: TPR $=2/3$, FPR $=1/5$, precision $=2/3$. A positive moves you up, so FPR stays the same.
>
> Row 0.6: TPR $=1$, FPR $=1/5$, precision $=3/4$.
>
> **AUC:** the positives outrank 5, 4 and 4 negatives, so $13/15\approx 0.867$. Only the one negative at 0.8 causes wrong pairs.
>
> **AP:** $(1+2/3+3/4)/3\approx 0.806$. Only rows with a positive count, because only they increase recall.

#### Misconception 1: "AUC 0.9 means 90% of predictions are correct"

**Counterexample.** Two positives score 0.4 and 0.3. Two negatives score 0.2 and 0.1. Every positive outranks every negative, so **AUC = 1.0**. At threshold 0.5, everything is predicted negative, so **accuracy = 50%**.

AUC describes *pairs* across all thresholds. Accuracy describes *single cases* at one threshold.

#### Misconception 2: "Good ranking implies good probabilities"

Model B above is the counterexample: the same ranking as A, with wrong values.

The reverse fails too. If 30% of cases are positive and a model says 0.3 for everyone, it is calibrated overall. Its AUC is 0.5, because every pair is tied. It cannot tell any two cases apart.

#### Boundary condition: the rare class

Let $\pi$ be the **base rate**, the share of all cases that are positive. With $n$ cases, $TP=TPR\cdot\pi n$ and $FP=FPR\cdot(1-\pi)n$. Therefore

$$
\text{precision}=\frac{\pi\cdot TPR}{\pi\cdot TPR+(1-\pi)\cdot FPR}
$$

This is Bayes' rule applied to a flagged case. Keep TPR $=0.8$ and FPR $=0.1$, the same ROC point:

| Base rate $\pi$ | TP and FP per 10,000 cases | Precision |
| --- | --- | --- |
| 0.50 | 4000 and 500 | 0.89 |
| 0.01 | 80 and 990 | 0.07 |

TPR and FPR are each computed *inside* one class. So if the score behaviour within each class stays the same, changing the class mix leaves ROC and AUC unchanged. Precision changes a great deal. For rare positives, report the PR curve with its base rate, which is the precision you would expect from a random order.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> A colleague says: "AUC is 0.92, so when the model outputs 0.8, there is an 80% chance of fraud." Explain why this does not follow, and say what you would check.

> [!check]- Answer & Why  
> AUC depends only on the order of the scores. Any strictly increasing change to the scores, meaning one that keeps their order, leaves AUC at 0.92 while changing what "0.8" says. So AUC carries no information about the values.
>
> Check calibration on held-out data: group cases by predicted probability, then compare each group's mean prediction with its observed fraction of fraud. Also check how many cases each group holds. The standard error of a fraction is $\sqrt{q(1-q)/n}$. With $q=0.5$ and $n=10$ it is about 0.16, so small groups can look miscalibrated by chance.

> [!question] 2. Transfer to a rare defect  
> A factory check has TPR $=0.90$ and FPR $=0.05$. Only 0.2% of parts are defective. For 100,000 parts, find TP, FP, precision and accuracy. Would you call the check "95% reliable" when it raises an alarm?

> [!check]- Answer & Why  
> There are 200 defective and 99,800 good parts.
>
> $TP=180$ and $FP=4990$. Precision $=180/5170\approx 0.035$.
>
> $TN=94{,}810$, so accuracy $=(180+94{,}810)/100{,}000\approx 0.950$.
>
> No. Only about 3.5% of alarms are real defects. The small false alarm *rate* applies to a very large number of good parts. Note that flagging nothing would score 99.8% accuracy while catching no defects.
>
> The check may still be worth using as a first filter. That depends on the costs of a missed defect and of an extra inspection.

> [!question] 3. Unassisted production  
> Write `reliability_table(y, p)` for a model that outputs only a few distinct probabilities. For each one, return the probability, the case count and the observed fraction of positives.
>
> Test it on this data. `np.full(n, v)` makes `n` copies of `v`.
>
> 
>
```python
p = np.concatenate((np.full(300, 0.2), np.full(200, 0.7)))
y = np.concatenate((np.ones(90), np.zeros(210),
                    np.ones(140), np.zeros(60))).astype(int)
```
>
> Then suppose a false alarm costs 1 and a miss costs 3. What goes wrong if you trust `p`?

> [!check]- Answer & Why
>
> 
>
```python
def reliability_table(y, p):
    rows = []
    for q in np.unique(p):        # sorted distinct values
        inside = (p == q)
        rows.append((q, inside.sum(), y[inside].mean()))
    return rows

rows = reliability_table(y, p)
assert rows[0][1] == 300 and np.isclose(rows[0][2], 0.3)
assert rows[1][1] == 200 and np.isclose(rows[1][2], 0.7)
```
>
> The 0.7 group matches. The 0.2 group is really positive 30% of the time, so the model states too low a probability there.
>
> The threshold is $1/(1+3)=0.25$. Trusting `p`, you ignore the 0.2 group. Its observed rate of 0.3 is above the threshold, so you should flag it. Ignoring those 300 cases costs $90\cdot 3=270$. Flagging them costs $210\cdot 1=210$.
>
> A calibration error matters for a decision when it puts a case on the wrong side of the threshold.

### Retention Anchors

**Core primitives**

- **ROC curve:** TPR against FPR over all thresholds.
- **AUC:** the share of positive-negative pairs ranked correctly, with ties counting half.
- **PR curve:** precision against recall over all thresholds.
- **Calibration:** among cases given probability $q$, a fraction $q$ are positive.

**Causal edges**

- Sort by score, lower the threshold, count TP and FP, and both curves follow.
- Same order gives the same ROC curve, AUC and PR curve.
- Different values can give different decisions under a cost-derived threshold.
- A lower base rate, with TPR and FPR fixed, gives lower precision.

**Boundary conditions**

- AUC ignores calibration.
- AUC can look strong while precision on a rare class is poor.
- Calibration alone does not show that a model can separate the classes.
- A reliability table built from few cases is noisy, and calibration seen on one population may not hold on another.

**Next:** ch06.it03 sorts out the ways an evaluation can be contaminated, so that the curves you have just built can be believed.
