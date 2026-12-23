## Loss, Empirical Risk and the Best Constant

### Advance Organizer

**Where you are.** You can lay data out as a table: one row per case, **features** (what you know beforehand) in $X$, and the **target** (what you want to predict) in $y$. Before building a predictor that reads $X$, you need two things: a way to **score** predictions, and a **bar** that any predictor must beat.

**Refreshers**

- A **derivative** is the local slope of a function: negative means the output falls as you move right, positive means it rises.
- A **claim** needs a proof to hold in general, and a single **counterexample** is enough to sink it.
- A **target vector** $y = (y_1, \dots, y_n)$ holds one recorded answer for each of the $n$ rows.

**Problem solved here.** If you must give the *same* number for every row, which number is best, and what does "best" mean?

---

> [!question] Entry Prediction  
> Five food deliveries took **10, 12, 13, 15 and 30** minutes. An app must quote one single number for every order.
>
> 1. Would you quote 13 (the middle value), 16 (the average), or does it depend on something? On what?
> 2. If the 30 had been 300, which of 13 and 16 would change, and to what?
>
> Write your answers down before going on.

> [!check]- Answer & Why
>
> 1. It **depends on how you charge for a miss**. Under one charging rule 16 is the best quote, and under another 13 is. The data alone do not settle it.
> 2. The average becomes $(10+12+13+15+300)/5 = 70$. The middle value stays 13, because it depends on how many values lie on each side, and that count did not change.

---

### Concrete-to-Abstract Model

#### Step 1: Put a price on one miss

A **prediction** is written $\hat y$ ("y-hat"). A **loss function** $L(y, \hat y)$ takes the true value and the prediction and returns a number saying how bad that miss was. Zero means perfect, and bigger means worse.

Two common choices:

| Name | Formula | Miss of 2 min costs | Miss of 10 min costs |
| --- | --- | --- | --- |
| **Squared loss** | $(y-\hat y)^2$ | 4 | 100 |
| **Absolute loss** | $\lvert y-\hat y\rvert$ | 2 | 10 |

The bars $\lvert\cdot\rvert$ mean **absolute value**, the size of a number ignoring its sign: $\lvert -3\rvert = 3$.

A miss that is 5 times bigger costs **25 times** more under squared loss, but only **5 times** more under absolute loss.

#### Step 2: Average the prices

Quote $\hat y = 13$ for all five orders:

| True $y$ | Miss $y - 13$ | Squared | Absolute |
| --- | --- | --- | --- |
| 10 | −3 | 9 | 3 |
| 12 | −1 | 1 | 1 |
| 13 | 0 | 0 | 0 |
| 15 | 2 | 4 | 2 |
| 30 | 17 | 289 | 17 |
| **Average** |  | **60.6** | **4.6** |

That average is the **empirical risk**. "Empirical" means computed from data you actually observed, and "risk" here means average loss. For a quote of $c$ on every row:

$$
\hat R(c) = \frac{1}{n}\sum_{i=1}^{n} L(y_i, c)
$$

#### Step 3: Try several quotes

| Quote $c$ | 10 | 12 | 13 | 15 | 16 | 20 |
| --- | --- | --- | --- | --- | --- | --- |
| Squared risk (min²) | 87.6 | 67.6 | 60.6 | 52.6 | **51.6** | 67.6 |
| Absolute risk (min) | 6.0 | 4.8 | **4.6** | 5.0 | 5.6 | 8.0 |

Two words for reading this table:

- **min** is the smallest *risk* reached. For squared loss here it is 51.6.
- **argmin** is the *input* that reaches it. For squared loss here it is $c = 16$.

So "$\arg\min_c \hat R(c)$" reads as "the value of $c$ that makes the risk smallest".

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
 <title>Squared and absolute empirical risk curves with different minimizers (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1" fill="none">  
 <path d="M50 30 V230 H300" />  
 <path d="M370 30 V230 H620" />  
 </g>  
 <path d="M50 50.5 Q170 354.5 290 50.5" fill="none" stroke="`#2f6fed`" stroke-width="2.5" />  
 <polyline points="370,121.4 400,175.7 430,208.3 445,213.7 475,202.9 610,56.3" fill="none" stroke="`#d9730d`" stroke-width="2.5" />  
 <circle cx="170" cy="202.5" r="5" fill="`#2f6fed`" />  
 <circle cx="125" cy="181.1" r="5" fill="none" stroke="`#d9730d`" stroke-width="2" />  
 <circle cx="445" cy="213.7" r="5" fill="`#d9730d`" />  
 <circle cx="490" cy="186.6" r="5" fill="none" stroke="`#2f6fed`" stroke-width="2" />  
 <g fill="currentColor" text-anchor="middle">  
 <text x="175" y="20" font-weight="bold">Squared risk: smooth bowl</text>  
 <text x="495" y="20" font-weight="bold">Absolute risk: straight pieces</text>  
 <text x="170" y="192">16: 51.6</text>  
 <text x="100" y="175">13: 60.6</text>  
 <text x="440" y="200">13: 4.6</text>  
 <text x="520" y="192">16: 5.6</text>  
 <text x="50" y="246">8</text>  
 <text x="170" y="246">16</text>  
 <text x="290" y="246">24</text>  
 <text x="370" y="246">8</text>  
 <text x="490" y="246">16</text>  
 <text x="610" y="246">24</text>  
 <text x="175" y="265">quote c (minutes)</text>  
 <text x="495" y="265">quote c (minutes)</text>  
 </g>  
</svg>

*Filled dot: the winner under that panel's loss. Hollow dot: the winner borrowed from the other panel. The two panels have different vertical units.*

#### Step 4: The structure

```mermaid
flowchart LR
  A["Recorded targets y"] --> C["Empirical risk: average price"]
  B["Loss: price of one miss (your choice)"] --> C
  C --> D["argmin: best constant"]
  D --> E["Baseline predictor"]
  E --> F{"Is the model's risk lower? Same loss, same rows"}
  M["Your model's predictions"] --> F
  B --> F
```

A **baseline predictor** is a deliberately simple predictor that sets the bar. Here it is the best constant: it ignores every feature and always outputs the argmin. A model that reads features but cannot score below this has shown no benefit from reading them.

**Invariant to carry:** a risk number has meaning only together with its **loss**, its **rows** and its **baseline**.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: why squared loss picks the mean

The **mean** is $\bar y = \frac1n\sum_i y_i$.

**Claim.** For any list of $n \ge 1$ numbers, $\hat R_{\text{sq}}(c) = \frac1n\sum_i (y_i-c)^2$ is smallest at $c = \bar y$, and only there.

**Step 1. Differentiate with respect to $c$.** The data are fixed; the quote is the only thing we can move. By the chain rule, each term gives $2(y_i - c)\cdot(-1)$:

$$
\hat R_{\text{sq}}'(c) = -\frac{2}{n}\sum_{i=1}^n (y_i - c)
$$

**Step 2. Split the sum.** Sums are linear, and adding $c$ a total of $n$ times gives $nc$:

$$
\hat R_{\text{sq}}'(c) = -\frac{2}{n}\Big(\sum_i y_i - nc\Big) = 2(c - \bar y)
$$

**Step 3. Read the slope.** It is negative when $c < \bar y$ (risk still falling), zero at $c=\bar y$, and positive when $c > \bar y$ (risk rising). So $\bar y$ is the bottom of the bowl. The second derivative is $2 > 0$, which agrees. $\qquad\blacksquare$

**What it means causally.** Each row pulls the quote toward itself with strength proportional to the size of its miss. The mean is where those pulls cancel. At $c=16$ the misses are $-6, -4, -3, -1, +14$, which sum to zero. One far value pulls hard.

#### Faded Step 1: the same result without calculus

Write $y_i - c = (y_i - \bar y) + (\bar y - c)$, then square and average:

$$
\hat R_{\text{sq}}(c) = \frac1n\sum_i (y_i-\bar y)^2 \;+\; 2(\bar y - c)\cdot\frac1n\sum_i (y_i - \bar y) \;+\; (\bar y - c)^2
$$

> [!question] Finish the proof  
> What is the middle term, and why? What does the remaining expression tell you about every $c \ne \bar y$?

> [!check]- Answer & Why  
> $\frac1n\sum_i (y_i-\bar y) = \bar y - \bar y = 0$, so the middle term vanishes:
>
> $$
> \hat R_{\text{sq}}(c) = \underbrace{\frac1n\sum_i (y_i-\bar y)^2}_{\text{does not involve } c} + (\bar y - c)^2
> $$
>
> The last piece is a square, so it is never negative and is zero only when $c=\bar y$. Every other constant pays an extra penalty of exactly $(\bar y - c)^2$. Check: $c=13$ gives $51.6 + 3^2 = 60.6$.
>
> The first piece is the **variance** of the recorded values (dividing by $n$). So the squared-loss baseline's risk *is* that variance.

#### Worked Example B: why absolute loss picks the median

The **median** is the middle value after sorting. With an even count, take the average of the two middle values.

**Step 1. Notice the corner.** $\lvert y_i - c\rvert$ has a sharp corner at $c = y_i$. The difference quotient approaches $-1$ from one side and $+1$ from the other, so no derivative exists there. "Set the derivative to zero" is not enough.

**Step 2. Take slopes between the data points.**

- If $y_i > c$, the term is $y_i - c$, with slope $-1$.
- If $y_i < c$, the term is $c - y_i$, with slope $+1$.

**Step 3. Add them up.**

$$
\hat R_{\text{abs}}'(c) = \frac{(\text{number of values below } c) - (\text{number above } c)}{n}
$$

**Step 4. Walk from left to right** through 10, 12, 13, 15, 30:

| Interval | Below / above | Slope | Risk is |
| --- | --- | --- | --- |
| 10 to 12 | 1 / 4 | −0.6 | falling |
| 12 to 13 | 2 / 3 | −0.2 | falling |
| 13 to 15 | 3 / 2 | +0.2 | rising |
| 15 to 30 | 4 / 1 | +0.6 | rising |

**Step 5. Conclude.** The risk has no jumps, falls until 13 and rises afterwards, so 13 is the argmin. The same reasoning works for any list: the slope stays negative while more values lie above than below, and turns positive once more lie below. The switch happens at the median. $\qquad\blacksquare$

**What it means causally.** Every row pulls with strength exactly 1, however far away it is. The median is where the head counts balance. Moving 30 to 300 changes no head count.

#### Run it: no black boxes

In this code, `np.arange` builds evenly spaced numbers (the stop value is excluded), `[None, :]` adds an axis of length 1 so broadcasting can pair every quote with every row, `np.argmin` returns the **position** of the smallest entry, and `np.full(n, c)` builds `n` copies of `c`.

```python
import numpy as np

y = np.array([10.0, 12.0, 13.0, 15.0, 30.0])

def squared(y_true, y_pred):
    return (y_true - y_pred) ** 2

def absolute(y_true, y_pred):
    return abs(y_true - y_pred)

def risk_loop(y, c, loss):              # empirical risk of the constant c
    total = 0.0
    for i in range(len(y)):
        total += loss(y[i], c)
    return total / len(y)

def mean_by_hand(v):
    return sum(v) / len(v)

def median_by_hand(v):
    s = sorted(v)
    n = len(s)
    mid = n // 2                        # // divides and drops the remainder
    if n % 2 == 1:                      # % gives the remainder: 1 means odd
        return s[mid]
    return (s[mid - 1] + s[mid]) / 2

class ConstantBaseline:
    def __init__(self, kind):
        assert kind in ("squared", "absolute")
        self.kind = kind
        self.c = None                   # nothing learned yet

    def fit(self, y):
        if self.kind == "squared":
            self.c = mean_by_hand(y)
        else:
            self.c = median_by_hand(y)
        return self

    def predict(self, X):               # uses only the number of rows
        return np.full(X.shape[0], self.c)

# Brute-force check of both derivations
quotes = np.arange(0.0, 40.5, 0.5)             # 81 candidate quotes
misses = y[None, :] - quotes[:, None]          # shape (81, 5)
risk_sq = (misses ** 2).mean(axis=1)
risk_abs = np.abs(misses).mean(axis=1)

assert quotes[np.argmin(risk_sq)] == 16.0
assert quotes[np.argmin(risk_abs)] == 13.0
assert abs(risk_loop(y, 16.0, squared) - 51.6) < 1e-9
assert abs(risk_loop(y, 13.0, absolute) - 4.6) < 1e-9

X = np.zeros((5, 1))                           # placeholder features, 5 rows
assert np.all(ConstantBaseline("squared").fit(y).predict(X) == 16.0)
assert np.all(ConstantBaseline("absolute").fit(y).predict(X) == 13.0)
print("all checks passed")
```

The grid search *supports* the claims for this one dataset. The proofs above are what cover every dataset.

#### Faded Step 2: an even count

> [!question] Your turn  
> New targets: **4, 6, 8, 22**.
>
> 1. Find the squared-loss baseline and its risk.
> 2. Work out the slope of the absolute risk between 6 and 8.
> 3. Using that slope, which quotes minimize absolute loss? Compute the risk at 6, 7 and 8 to check.

> [!check]- Answer & Why
>
> 1. Mean $= 40/4 = 10$. Risk $= (36+16+4+144)/4 = 50$.
> 2. Two values lie below and two above, so the slope is $(2-2)/4 = 0$.
> 3. **Every** $c$ from 6 to 8 is a minimizer. At 6, 7 and 8 the risk is $20/4 = 5$. The risk falls before 6, is flat until 8, then rises. Reporting 7 is a convention, so "argmin" can be a whole set of values, not one number.

#### Misconception repair 1: "There is one objectively correct loss"

**Counterexample.** Compare the quotes 13 and 16 on the same five rows:

| Quote | Squared risk | Absolute risk |
| --- | --- | --- |
| 13 | 60.6 | **4.6 (wins)** |
| 16 | **51.6 (wins)** | 5.6 |

The winner flips, so "the better predictor" is undefined until you name the loss. The loss states **what misses cost you**:

- If one 10-minute miss hurts far more than five 2-minute misses, squared loss reflects that (100 against 20).
- If cost grows in step with the size of the miss, absolute loss reflects that (10 against 10).

Choose the loss from the consequences **before** comparing predictors. Picking it afterwards so that your favorite wins is not an honest test. Also, never compare 51.6 with 4.6: one is in minutes², the other in minutes.

#### Misconception repair 2: "A small error number is good"

A second kitchen records **29, 30, 30, 30, 31** minutes. A colleague's model predicts **31, 31, 29, 32, 29** and reports an average miss of only 1.6 minutes.

The absolute-loss baseline quotes the median, 30. Its misses are 1, 0, 0, 0, 1, for a risk of **0.4**.

The model is **four times worse** than ignoring all features. The 1.6 looked small only because these times barely vary.

**Boundary:** beating the baseline is *necessary* for a model to be worth anything, but it does not show the model is good enough to use.

---

### Exit Check (Production & Transfer)

Do all three without looking back.

> [!question] 1. Explain the cause  
> Why does changing 30 to 300 move the squared-loss best quote but not the absolute-loss one? Answer in terms of slopes.

> [!check]- Answer & Why  
> Under squared loss, a row's slope contribution is $-2(y_i - c)$, which grows with the size of its miss. A value of 300 pulls much harder, so the balance point moves from 16 to 70.
>
> Under absolute loss, a row above $c$ contributes $-1$ whether it is at 30 or 300. The below and above counts are unchanged, so the median stays 13.

> [!question] 2. Judge two predictors  
> A bakery's daily orders for a special cake were **2, 3, 3, 4, 18**.  
> Rule A predicts **2, 3, 3, 4, 8**. Rule B predicts **5, 6, 6, 7, 15**.
>
> Compute both risks for each rule and both baselines. Then say which rule you would use if (i) every cake over or short costs the same, and (ii) large misses are disproportionately damaging.

> [!check]- Answer & Why  
> Baselines: median $=3$, with absolute risk $(1+0+0+1+15)/5 = 3.4$. Mean $=6$, with squared risk $(16+9+9+4+144)/5 = 36.4$.
>
| Predictor | Absolute risk | Squared risk |
| --- | --- | --- |
| Baseline for that loss | 3.4 | 36.4 |
| Rule A (misses 0, 0, 0, 0, 10) | **2.0** | 20.0 |
| Rule B (each miss is size 3) | 3.0 | **9.0** |
>
> (i) Use **A**, since cost is proportional to miss size. (ii) Use **B**, since it avoids the single 10-cake miss. Both clear both baselines, yet their ranking flips.

> [!question] 3. Transfer to a loss you have not seen  
> Back to the deliveries **10, 12, 13, 15, 30**. Customers hate lateness, so each minute the order takes **longer** than quoted costs 3, while each minute it arrives **early** costs 1. Find the best constant quote. Use a slope argument, not trial and error.

> [!check]- Answer & Why  
> A row **above** the quote (late) contributes slope $-3$, because raising the quote saves 3 per minute. A row **below** the quote (early) contributes $+1$.
>
> $$
> \text{slope} = \frac{(\text{number below}) - 3\,(\text{number above})}{5}
> $$
>
| Interval | 10–12 | 12–13 | 13–15 | 15–30 |
| --- | --- | --- | --- | --- |
| Slope | −11/5 | −7/5 | −3/5 | +1/5 |
>
> The slope changes sign at 15, so **quote 15**. Its risk is $(5+3+2+0+45)/5 = 11$.
>
> This is neither the mean (16) nor the median (13). Because lateness costs more, the balance point sits higher than the median. The method is the same as before: write down the loss, average it, find where the slope turns from negative to positive.

---

### Retention Anchors

**Core primitives**

- **Loss** $L(y,\hat y)$: the price of one miss.
- **Empirical risk**: the average loss over the recorded rows.
- **argmin**: the input giving the smallest output (possibly several inputs).
- **Baseline predictor**: the best constant under your loss, using no features.

**Causal edges**

- Squared loss → pull grows with miss size → pulls cancel at the **mean** → sensitive to far values.
- Absolute loss → every row pulls equally → head counts balance at the **median** → far values can move farther with no effect.
- Change the loss → the best constant and even the ranking of models can change.

**Boundary conditions**

- "Mean is best" holds for **squared** loss, and "median is best" holds for **absolute** loss. Neither is best for every loss.
- Compare risks only with the same loss and the same rows.
- Everything here describes the rows you have. It does not yet tell you how a predictor will do on new rows.

**Next:** you will build a first learner that actually reads the features. The baseline is the bar it has to clear.
