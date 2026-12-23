## Confusion Matrices, Thresholds and Costs

### Advance Organizer

**Where you are.** You can build a regularized logistic classifier that outputs a score $p=\sigma(w^\top x)$ between 0 and 1 (ch05.it03). This unit turns that score into a **decision** and measures how good the decisions are.

**Refresher (ch00.it14).** $P(A\mid B)=P(A\text{ and }B)/P(B)$ means "among the cases where $B$ happened, the fraction where $A$ also happened".

**The problem.** A fraud model says a transaction scores 0.31. Should the bank block it? The score alone does not answer that. You need a cut-off, a way to count each kind of mistake, and a statement of what each mistake costs.

**Plain-word terms used throughout:**

| Term | Meaning here |
| --- | --- |
| **Positive / negative** | Label $y=1$ (fraud) / $y=0$ (legitimate). "Positive" does not mean "good". |
| **Flag** | Predict $\hat y=1$ |
| **Prevalence** $\pi$ | Fraction of all rows that are truly positive, $P(y=1)$ |
| **Class imbalance** | One class is much rarer than the other |
| **Accuracy** | Fraction of all predictions that are correct |

> [!question] Entry Prediction  
> You have 1,000 transactions, of which 20 are fraud. A logistic model gets **97.2%** accuracy. A second "model" is one line, `return 0` (never fraud).
>
> Predict the second model's accuracy. Which of the two would you deploy, and what information are you missing?

> [!check]- Answer & Why  
> `return 0` is correct on all 980 legitimate rows and wrong on all 20 frauds, so its accuracy is $980/1000=98.0\%$. That is **higher** than the model's 97.2%, although it catches no fraud at all.
>
> Accuracy cannot settle the choice. You need to know which mistakes each model makes and what each kind of mistake costs.

### Concrete-to-Abstract Model

#### Concrete case: score bands on a validation set

A **validation set** is used to make choices. The test set stays untouched. Here are 1,000 validation transactions, grouped by the model's score:

| Score band | Fraud ($y=1$) | Legitimate ($y=0$) |
| --- | --- | --- |
| $0.80 \le p \le 1$ | 6 | 4 |
| $0.50 \le p < 0.80$ | 5 | 15 |
| $0.20 \le p < 0.50$ | 6 | 54 |
| $0.05 \le p < 0.20$ | 2 | 147 |
| $0 \le p < 0.05$ | 1 | 760 |
| **Total** | **20** | **980** |

A **decision threshold** $t$ is the cut-off in the rule

$$
\hat y = 1 \text{ if } p \ge t,\quad \text{otherwise } 0.
$$

Set $t=0.50$. The top two bands are flagged. Every row now falls into exactly one of four boxes:

|  | Flagged ($\hat y=1$) | Allowed ($\hat y=0$) | Row total |
| --- | --- | --- | --- |
| **Fraud** ($y=1$) | True positive, **TP = 11** | False negative, **FN = 9** | 20 |
| **Legitimate** ($y=0$) | False positive, **FP = 19** | True negative, **TN = 961** | 980 |
| **Column total** | 30 | 970 | 1000 |

This table is the **confusion matrix**. Read each name in two parts: "true/false" says whether the prediction was right, and "positive/negative" says what was predicted.

#### Structure

```mermaid
flowchart LR
    X["Transaction features x"] --> M["Fitted logistic model"]
    M --> P["Score p between 0 and 1"]
    P --> D{"p >= t ?"}
    C["Error costs"] --> T["Threshold t, chosen on validation data"]
    T --> D
    D -- "yes: flag, truth is 1" --> TP["TP"]
    D -- "yes: flag, truth is 0" --> FP["FP"]
    D -- "no: allow, truth is 1" --> FN["FN"]
    D -- "no: allow, truth is 0" --> TN["TN"]
```

Changing $t$ does **not** refit the model. The weights and scores stay the same, and only the sorting into boxes changes.

#### Invariant

- $TP+FN$ = number of real positives (20). The **data** fixes it.
- $FP+TN$ = number of real negatives (980). The data fixes it too.
- $TP+FP$ = number flagged. The **threshold** controls it.

#### Two questions, two denominators

**Precision:** of the rows I flagged, what fraction were really fraud?

$$
\text{precision}=\frac{TP}{TP+FP}\approx P(y=1\mid \hat y=1)
$$

**Recall:** of the real frauds, what fraction did I flag?

$$
\text{recall}=\frac{TP}{TP+FN}\approx P(\hat y=1\mid y=1)
$$

They share a numerator but condition in opposite directions. At $t=0.50$, precision is $11/30=0.367$ and recall is $11/20=0.55$.

The symbol $\approx$ is there because counts from a finite sample **estimate** these probabilities.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: choose $t$ from stated costs

**Stated costs:** a missed fraud (FN) costs $200. A false alarm (FP) costs $10 for review and customer contact. Correct decisions cost $0.

**Step 1: count the boxes at several thresholds.** *Why:* each threshold is a different decision rule, so each needs its own matrix. Lowering $t$ adds whole bands to the flagged group, so keep running totals.

| $t$ | TP | FP | FN | TN |
| --- | --- | --- | --- | --- |
| flag nothing | 0 | 0 | 20 | 980 |
| 0.80 | 6 | 4 | 14 | 976 |
| 0.50 | 11 | 19 | 9 | 961 |
| 0.20 | 17 | 73 | 3 | 907 |
| 0.05 | 19 | 220 | 1 | 760 |
| 0 (flag all) | 20 | 980 | 0 | 0 |

**Step 2: compute the metrics and the cost.** *Why:* precision and recall describe the behaviour, while cost ranks the options for this particular bank.

$$
\text{Cost}(t)=10\cdot FP+200\cdot FN
$$

| $t$ | Precision | Recall | Accuracy | Cost |
| --- | --- | --- | --- | --- |
| flag nothing | undefined (0/0) | 0.00 | 0.980 | $4,000 |
| 0.80 | 0.600 | 0.30 | 0.982 | $2,840 |
| 0.50 | 0.367 | 0.55 | 0.972 | $1,990 |
| **0.20** | 0.189 | 0.85 | 0.924 | **$1,330** |
| 0.05 | 0.079 | 0.95 | 0.779 | $2,400 |
| flag all | 0.020 | 1.00 | 0.020 | $9,800 |

**Step 3: pick the lowest cost.** Among these candidates that is $t=0.20$. *Why not the best precision or recall?* Flagging everything has perfect recall and costs the most.

**Connection to ch01.it02.** Cost is a loss, and cost divided by 1,000 rows is the empirical risk ($1.33 per row at $t=0.20$). "Flag nothing" and "flag all" are the two constant predictors. The model must beat the better of them, $4.00 per row.

#### Why the cost goes down and then up

Lower $t$ past one band that holds $a$ frauds and $b$ legitimate rows. The cost changes by

$$
\Delta = 10b - 200a.
$$

So including the band pays off only when $200a > 10b$, that is, when its fraud fraction satisfies

$$
\frac{a}{a+b} > \frac{10}{10+200}\approx 0.048.
$$

The band $0.20$ to $0.50$ has $6/60=0.10$, so include it. The band $0.05$ to $0.20$ has $2/149=0.013$, so leave it out.

#### The same rule from probability

Suppose $p$ were **exactly** the true probability $P(y=1\mid x)$. For one transaction:

- Expected cost of flagging: $(1-p)\,C_{FP}$
- Expected cost of allowing: $p\,C_{FN}$

Flag when the first is no larger than the second:

$$
(1-p)\,C_{FP}\le p\,C_{FN}\iff p\ge \frac{C_{FP}}{C_{FP}+C_{FN}}
$$

This is **cost-based choice**: the costs, not habit, set the cut-off.

**Boundary.** The formula is only as good as its assumption. Here it suggests $t\approx0.048$, yet $t=0.05$ costs $2,400 against $1,330 at $t=0.20$. In the band scored 0.05 to 0.20, only 1.3% of rows are fraud, so those scores overstate the risk. Use the formula as a guide, and **choose from measured validation cost**.

#### Code with no black boxes

```python
import numpy as np

def confusion(y, p, t):
    pred = p >= t
    actual = y == 1
    tp = int(np.sum(pred & actual))
    fp = int(np.sum(pred & ~actual))
    fn = int(np.sum(~pred & actual))
    tn = int(np.sum(~pred & ~actual))
    return tp, fp, fn, tn

def choose_threshold(y_val, p_val, c_fp, c_fn):
    candidates = np.append(np.unique(p_val), np.inf)  # inf flags nothing
    costs = []
    for t in candidates:
        tp, fp, fn, tn = confusion(y_val, p_val, t)
        costs.append(c_fp * fp + c_fn * fn)
    i = int(np.argmin(costs))  # a tie goes to the lower threshold
    return float(candidates[i]), costs[i]

# One representative score per band reproduces the table
scores = np.array([0.90, 0.65, 0.35, 0.10, 0.02])
fraud  = np.array([6, 5, 6, 2, 1])
legit  = np.array([4, 15, 54, 147, 760])
p_val = np.concatenate([np.repeat(scores, fraud), np.repeat(scores, legit)])
y_val = np.concatenate([np.ones(fraud.sum(), int), np.zeros(legit.sum(), int)])

assert confusion(y_val, p_val, 0.50) == (11, 19, 9, 961)
assert choose_threshold(y_val, p_val, 10, 200) == (0.35, 1330)
```

The code returns 0.35 rather than 0.20 because both flag the same rows here: no score lies between 0.10 and 0.35. This data cannot distinguish thresholds inside that gap.

#### Faded practice

> [!question] Faded Step  
> The bank now handles larger transactions. A missed fraud costs **$1,000**, and a false alarm still costs $10. The model is unchanged.
>
| $t$ | FP | FN | Cost |
| --- | --- | --- | --- |
| flag nothing | 0 | 20 | $20,000 |
| 0.80 | 4 | 14 | $14,040 |
| 0.50 | 19 | 9 | $9,190 |
| 0.20 | ___ | ___ | ___ |
| 0.05 | ___ | ___ | ___ |
| flag all | 980 | 0 | $9,800 |
>
> Fill the blanks from the score bands, choose $t$, and say why the answer moved.

> [!check]- Answer & Why
>
> - $t=0.20$: FP = 73, FN = 3, cost $=730+3000=\$3{,}730$.
> - $t=0.05$: FP = 220, FN = 1, cost $=2200+1000=\$3{,}200$.
>
> Choose $t=0.05$. Misses became five times as expensive, so it is now worth accepting more false alarms to catch more fraud. The band 0.05 to 0.20 has fraud fraction 0.013, which exceeds the new break-even $10/1010\approx0.0099$. You changed the decision rule without refitting the model.

#### Misconception repair 1: "High accuracy means a useful classifier"

Accuracy adds TP and TN together, so a large negative class dominates it. "Flag nothing" scores 98.0% and costs $4,000. The rule at $t=0.20$ scores only 92.4\% and costs $1,330.

Accuracy also prices both mistakes equally. Maximizing it is the same as minimizing $FP+FN$, which is a cost choice you may not have intended.

#### Misconception repair 2: "0.5 is always the right threshold"

The value 0.5 follows from the formula above only when $C_{FP}=C_{FN}$ **and** $p$ is the true probability. With $10 and $200, using 0.5 costs $1,990 instead of $1,330.

Even with equal costs it is not guaranteed. In this data $t=0.80$ makes 18 errors and $t=0.50$ makes 28.

#### Boundary: precision shifts with prevalence

Let $r$ be recall and $f=P(\hat y=1\mid y=0)$, the fraction of legitimate rows that get flagged. By Bayes' rule:

$$
\text{precision}=\frac{r\pi}{r\pi+f(1-\pi)}
$$

At $t=0.20$, $r=0.85$ and $f=73/980\approx0.0745$. Hold both fixed, which assumes each class still produces the same spread of scores, and change only the mix:

| Prevalence $\pi$ | Recall | Precision |
| --- | --- | --- |
| 0.5% | 0.85 | 0.054 |
| 2% (validation) | 0.85 | 0.189 |
| 10% | 0.85 | 0.559 |

The model has not changed, but the meaning of a flag has. So a precision figure needs its prevalence stated, and the validation mix should match the mix at deployment.

### Exit Check (Production & Transfer)

> [!question] Exit 1: apply and explain  
> A spam filter has this validation set (spam is positive):
>
| Score band | Spam | Real email |
| --- | --- | --- |
| $p \ge 0.9$ | 30 | 1 |
| $0.6 \le p < 0.9$ | 12 | 6 |
| $0.3 \le p < 0.6$ | 5 | 18 |
| $p < 0.3$ | 3 | 425 |
>
> Hiding a real email (FP) costs $20. Letting spam through (FN) costs $1.
>
> 1. Compare the thresholds 0.9, 0.6, 0.3 and "flag nothing" by cost.
> 2. Give precision, recall and accuracy at 0.9 and at 0.6.
> 3. Explain why accuracy and cost disagree.

> [!check]- Answer & Why
>
| $t$ | TP | FP | FN | TN | Cost |
| --- | --- | --- | --- | --- | --- |
| 0.9 | 30 | 1 | 20 | 449 | **$40** |
| 0.6 | 42 | 7 | 8 | 443 | $148 |
| 0.3 | 47 | 25 | 3 | 425 | $503 |
| nothing | 0 | 0 | 50 | 450 | $50 |
>
> At 0.9: precision $30/31=0.968$, recall $0.60$, accuracy $479/500=0.958$.  
> At 0.6: precision $42/49=0.857$, recall $0.84$, accuracy $485/500=0.970$.
>
> Moving from 0.9 to 0.6 catches 12 more spam and hides 6 more real emails. Accuracy sees a net gain of $12-6=6$ correct decisions. Cost sees $12\times\$1-6\times\$20=-\$108$, a loss. Accuracy counts errors, while cost weighs them.

> [!question] Exit 2: transfer  
> In deployment, spam becomes 50% of mail, and each class keeps the same score behaviour. At $t=0.9$, what are recall and precision? Is the validation precision still a fair promise?

> [!check]- Answer & Why  
> Recall stays $0.60$, because it looks only at spam rows. The fraction of real email flagged stays $f=1/450$.
>
> $$
> \text{precision}=\frac{0.6\times0.5}{0.6\times0.5+\frac{1}{450}\times0.5}\approx0.996
> $$
>
> It rises from 0.968, so the old figure no longer describes deployment. There are now fewer real emails available to become false positives. The expected cost of each threshold also depends on the mix, so recompute the costs before keeping $t=0.9$.

> [!question] Exit 3: unassisted production  
> Without scrolling up, write `evaluate(y_val, p_val, y_test, p_test, c_fp, c_fn)`. It should choose $t$, then return $t$, the test confusion counts and the test cost per row. You may call `confusion` and `choose_threshold`. Which data chooses $t$, and why?

> [!check]- Answer & Why
>
> 
>
```python
def evaluate(y_val, p_val, y_test, p_test, c_fp, c_fn):
    t, _ = choose_threshold(y_val, p_val, c_fp, c_fn)
    tp, fp, fn, tn = confusion(y_test, p_test, t)
    cost_per_row = (c_fp * fp + c_fn * fn) / len(y_test)
    return t, (tp, fp, fn, tn), cost_per_row
```
>
> Only validation data chooses $t$. Picking a threshold is a small act of fitting: the winner is partly the one that happens to suit those particular rows. Its validation cost therefore tends to look too good. The held-out test set estimates performance on unseen data only if it played no part in the choice. Cost **per row** lets you compare sets of different sizes.

### Retention Anchors

**Core primitives**

| Primitive | Form |
| --- | --- |
| Confusion matrix | TP, FN, FP, TN |
| Precision | $TP/(TP+FP)$: trust in a flag |
| Recall | $TP/(TP+FN)$: coverage of real positives |
| Threshold | Flag when $p\ge t$ |
| Total cost | $C_{FP}\cdot FP+C_{FN}\cdot FN$ |

**Causal edges**

- Lowering $t$ flags more rows, so TP and FP can only stay level or rise. Recall therefore never falls.
- Precision usually falls as $t$ is lowered, but it can rise if the newly flagged rows are mostly positive.
- A higher $C_{FN}$ relative to $C_{FP}$ favours a lower threshold.
- Lower prevalence, with class behaviour fixed, gives lower precision.

**Boundary conditions**

- Precision is undefined when nothing is flagged.
- The total cost formula assumes each error of one type costs the same. If losses differ by transaction, add up the cost row by row.
- $t=C_{FP}/(C_{FP}+C_{FN})$ assumes $p$ is the true probability and correct decisions cost nothing.
- With only 20 frauds, one extra miss moves total cost by $200. Treat close rankings as uncertain.

**Next Steps:** ch06.it02, Ranking Quality versus Probability Quality, separates two things this unit exposed: whether a model puts frauds above legitimate rows, and whether its scores can be read as probabilities.
