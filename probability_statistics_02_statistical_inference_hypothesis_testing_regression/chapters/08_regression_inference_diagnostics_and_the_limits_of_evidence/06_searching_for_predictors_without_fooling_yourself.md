## Searching for Predictors Without Fooling Yourself

### Advance Organizer

**Where you are.** You can fit a regression and read its table of coefficients and p-values. This unit asks what happens to that table when you **search** for what to put in the model.

**Three refreshers:**

- **Regression table:** each coefficient comes with a standard error, a t-test and a p-value (the chance, if the null hypothesis is true, of a result at least this extreme).
- **Several predictors:** a coefficient is the predicted difference in the outcome per 1-unit difference in that input, holding the other inputs fixed.
- **Forking paths:** if you try many analyses and report the best one, the best one looks stronger than it really is.

**Words used here.** A **predictor** is an input column used to guess the outcome. **Training rows** are the rows used to choose and fit the model. A **junk column** is a column of random numbers that has nothing to do with the outcome.

**Problem solved.** You have 20 possible predictors and one dataset. How do you tell a real finding from the luckiest piece of noise?

> [!question] Entry Prediction  
> You have 40 students, their exam scores and their hours studied. You add 20 junk columns.
>
> 1. When all 20 join the model, does training $R^2$ go up, down or stay the same?
> 2. You try the junk columns one at a time and keep the best, which has $p = 0.039$. How often would a search through pure noise find something at least that good: about 4%, 20% or over 50%?

> [!check]- Answer & Why
>
> 1. **Up.** Each extra column gives the fit more freedom to chase the accidents in these particular 40 rows.
> 2. **Over 50%** (about 57% in the run below). The value 0.039 describes one column named in advance. You picked the smallest of 20, which is a different and much easier thing to achieve.

### Concrete-to-Abstract Model

#### The grounded case

We build a world where we **know the truth**:

$$
\text{score} = 50 + 3 \times \text{hours} + \text{random noise}
$$

The junk columns play no part in this rule. We make 40 training students and 40 more who are **held out**, meaning set aside and not used for any choosing or fitting.

Run this script (it needs `numpy` and `scipy`, and may take a minute or two).

```python
import numpy as np
from scipy import stats

def make(n, rng):
    hours = rng.uniform(0, 10, n)
    score = 50 + 3 * hours + rng.normal(0, 10, n)   # the true rule
    junk = rng.normal(0, 1, (n, 30))                # unrelated to score
    return hours, junk, score

def design(hours, cols):                            # columns: ones, hours, extras
    return np.column_stack([np.ones(len(hours)), hours, cols])

def fit(X, y):                                      # smallest sum of squared errors
    return np.linalg.lstsq(X, y, rcond=None)[0]

def r2(X, y, b):
    return 1 - np.sum((y - X @ b) ** 2) / np.sum((y - y.mean()) ** 2)

def p_last(X, y):                                   # usual t-test, last column
    b = fit(X, y)
    df = len(y) - X.shape[1]
    s2 = np.sum((y - X @ b) ** 2) / df
    se = np.sqrt(s2 * np.linalg.inv(X.T @ X)[-1, -1])
    return 2 * stats.t.sf(abs(b[-1] / se), df)

def screen(h, J, y):                                # try 20 junk columns one by one
    return np.array([p_last(design(h, J[:, j]), y) for j in range(20)])

rng = np.random.default_rng(2959)
h, J, y = make(40, rng)                             # training rows
H, K, Y = make(40, rng)                             # held-out rows

print("junk_cols  train_R2  holdout_R2")
for k in [0, 5, 10, 20, 30]:
    b = fit(design(h, J[:, :k]), y)                 # fit on training only
    print(k, round(r2(design(h, J[:, :k]), y, b), 2),
             round(r2(design(H, K[:, :k]), Y, b), 2))

p = screen(h, J, y)
w = int(np.argmin(p))                               # the search picks a winner
X, Xh = design(h, J[:, w]), design(H, K[:, w])
b = fit(X, y)
print("\nwinner: junk column", w + 1, " count p<0.05:", int((p < 0.05).sum()))
print("train coef", round(b[-1], 2), " naive p", round(p[w], 4))
print("Bonferroni p", round(min(1, 20 * p[w]), 3))

B = 2000
naive = honest = 0
for _ in range(B):
    order = rng.permutation(40)                     # shuffle which junk row goes with whom
    ps = screen(h, J[order], y)
    naive += ps[w] <= p[w]                          # re-test only the winner
    honest += ps.min() <= p[w]                      # redo the whole search
print("shuffle p, winner only :", round((naive + 1) / (B + 1), 4))
print("shuffle p, search redone:", round((honest + 1) / (B + 1), 4))

bh = fit(Xh, Y)
print("holdout coef", round(bh[-1], 2), " holdout p", round(p_last(Xh, Y), 3))
print("holdout R2: hours only", round(r2(design(H, K[:, :0]), Y, fit(design(h, J[:, :0]), y)), 2),
      " hours+winner", round(r2(Xh, Y, b), 2))

# --- repeat the whole study 4000 times ---
rng = np.random.default_rng(1)
ks, R = [0, 5, 10, 20, 30], 4000
tr, ho = np.zeros((R, 5)), np.zeros((R, 5))
hit, confirm, train_size, hold_size = [], [], [], []
for r in range(R):
    h, J, y = make(40, rng)
    H, K, Y = make(40, rng)
    for i, k in enumerate(ks):
        b = fit(design(h, J[:, :k]), y)
        tr[r, i] = r2(design(h, J[:, :k]), y, b)
        ho[r, i] = r2(design(H, K[:, :k]), Y, b)
    p = screen(h, J, y)
    w = int(np.argmin(p))
    bt = fit(design(h, J[:, w]), y)[-1]
    bh = fit(design(H, K[:, w]), Y)[-1]
    hit.append(p[w] < 0.05)
    confirm.append(p_last(design(H, K[:, w]), Y) < 0.05)
    train_size.append(abs(bt))
    hold_size.append(bh * np.sign(bt))              # size in the direction first seen
print()
for i, k in enumerate(ks):
    print(k, round(tr[:, i].mean(), 2), round(ho[:, i].mean(), 2))
print(np.mean(hit), np.mean(confirm), round(np.mean(train_size), 2), round(np.mean(hold_size), 2))
```

#### What the first table shows

| Junk columns in the model | Training $R^2$ | Held-out $R^2$ |
| --- | --- | --- |
| 0 | 0.42 | 0.34 |
| 5 | 0.49 | 0.23 |
| 10 | 0.56 | −0.04 |
| 20 | 0.71 | −0.34 |
| 30 | 0.91 | −1.86 |

Training $R^2$ climbs while the model gets worse on new students. Seed 2959 was chosen because this run is close to the average of 4,000 repeats, plotted here.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img" aria-label="Training and held-out R squared against number of junk columns (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Training vs held-out R² as junk columns are added (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14">Average R² over 4,000 repeats (svg_diagram)</text>  
<g stroke="currentColor" stroke-opacity="0.25">  
<line x1="80" y1="40" x2="560" y2="40" /><line x1="80" y1="120" x2="560" y2="120" /><line x1="80" y1="280" x2="560" y2="280" />  
</g>  
<line x1="80" y1="200" x2="560" y2="200" stroke="currentColor" stroke-opacity="0.7" />  
<g text-anchor="end"><text x="70" y="44">1.0</text><text x="70" y="124">0.5</text><text x="70" y="204">0.0</text><text x="70" y="284">−0.5</text></g>  
<g text-anchor="middle"><text x="80" y="300">0</text><text x="160" y="300">5</text><text x="240" y="300">10</text><text x="400" y="300">20</text><text x="560" y="300">30</text><text x="320" y="320">junk columns added</text></g>  
<polyline fill="none" stroke="`#2f80ed`" stroke-width="3" points="80,131 160,118 240,107 400,83 560,59" />  
<polyline fill="none" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 5" points="80,141 160,157 240,179 400,261 409,280" />  
<text x="420" y="270" fill="`#e8590c`">at 30: −2.42 (below chart)</text>  
<text x="440" y="100" fill="`#2f80ed`">training (solid)</text>  
<text x="160" y="220" fill="`#e8590c`">held out (dashed)</text>  
</svg>

#### Name the three ideas

**Overfitting** is when a model uses its freedom to match accidents of the training rows, so it fits them better while predicting new rows worse than it appears to.

*Why training $R^2$ cannot fall:* the old model is still available inside the bigger one, by giving the new column a coefficient of 0. The best fit in the bigger model therefore has an equal or smaller sum of squared errors. In vector terms, you are projecting onto a larger column space, so the closest point cannot be farther away. With 40 rows and 40 independent columns (the column of ones included), training $R^2$ reaches 1 even if the other columns are junk.

**Holdout evaluation** means making every choice using the training rows, then judging the frozen result on rows that played no part.

**Post-selection inference** is computing a p-value or interval for something you chose *because it looked good in the same data*. The ordinary formulas assume the column was named before you looked.

```mermaid
flowchart TD
    A["All rows"] --> T["Training rows"]
    A --> H["Held-out rows, locked away"]
    T --> S["Search many columns and keep the winner"]
    S --> F["Freeze the choice and coefficients"]
    F --> E["Evaluate on held-out rows"]
    H --> E
    S -. "p-value from the same rows" .-> X["Too optimistic after a search"]
    E -. "go back and pick again" .-> C["Held-out rows are now training rows"]
```

**Invariant:** data that helped you choose a claim cannot also serve as an independent test of that claim using the ordinary formula.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: held-out $R^2$ by hand

A frozen **model A** says: guess $= 50 + 3 \times \text{hours}$. Four held-out students:

| Student | Hours | Actual score | Guess | Residual (actual − guess) |
| --- | --- | --- | --- | --- |
| 1 | 3 | 65 | 59 | 6 |
| 2 | 4 | 58 | 62 | −4 |
| 3 | 9 | 80 | 77 | 3 |
| 4 | 7 | 77 | 71 | 6 |

1. **Model error.** $SSE = 36 + 16 + 9 + 36 = 97$. The coefficients stay frozen, because refitting here would let these students grade their own answers.
2. **Baseline error.** The mean held-out score is 70. The deviations are −5, −12, 10 and 7, so $SST = 25 + 144 + 100 + 49 = 318$. This is the error from guessing 70 for everyone.
3. **Compare.** $R^2 = 1 - 97/318 \approx 0.69$. Model A removes about 69% of the baseline's squared error.

#### Faded step 1

> [!question] Your turn  
> **Model B** adds a junk column $z$: guess $= 50 + 3 \times \text{hours} + 4z$. For students 1 to 4, $z = -1, 2, 0, -1$. Model B beat model A on the training rows. Compute its held-out $R^2$ and say what the sign means.

> [!check]- Answer & Why  
> The guesses are 55, 70, 77 and 67. The residuals are 10, −12, 3 and 10.
>
> $SSE = 100 + 144 + 9 + 100 = 353$, so $R^2 = 1 - 353/318 \approx -0.11$.
>
> **Why negative:** model B's error is larger than the error from guessing the held-out mean. On training rows, a least-squares fit with a column of ones cannot do worse than the mean. Frozen coefficients on new rows have no such guarantee.

#### Worked example 2: auditing the search

The script's middle block prints:

```text
winner: junk column 1   count p<0.05: 1
train coef 4.07   naive p 0.0391
Bonferroni p 0.781
shuffle p, winner only : 0.0345
shuffle p, search redone: 0.5712
holdout coef 0.54   holdout p 0.683
holdout R2: hours only 0.34   hours+winner 0.27
```

| Line | What it did | Verdict |
| --- | --- | --- |
| Naive p = 0.039 | t formula on the winner | **Misleading:** ignores the 19 losers |
| Shuffle, winner only = 0.035 | Simulation on the winner | **Also misleading:** same omission |
| Bonferroni = 0.78 | $20 \times 0.039$ | Accounts for 20 tries; errs on the cautious side |
| Shuffle, search redone = 0.57 | Picks a new winner in every shuffle | Accounts for the search as it was run |
| Held-out p = 0.68 | Tests the one chosen column on new rows | A fair test: no evidence of an effect |

The key lesson: **simulation does not rescue you by itself.** A shuffle test must repeat everything you did with the data, including the choosing. This one is valid here because, if the junk is unrelated to hours and score, any pairing of junk rows with students was equally likely.

#### Faded step 2

> [!question] Your turn  
> You screen 10 junk columns, and the winner has naive $p = 0.02$.
>
> 1. Treating the tests as independent, what is the chance that at least one junk column gets $p < 0.05$?
> 2. What is the Bonferroni-corrected p-value?
> 3. Which shuffle loop would you write: re-test the winner, or search all 10 again?

> [!check]- Answer & Why
>
> 1. $1 - 0.95^{10} \approx 0.40$. Each column has a 0.95 chance of staying above 0.05, and all 10 must do so to avoid a false hit.
> 2. $10 \times 0.02 = 0.20$. You had 10 chances, so this is weak evidence.
> 3. **Search all 10 again** and keep each shuffle's smallest p-value. The comparison must be winner against winner.

#### Misconception 1: "A higher $R^2$ means a better model"

The 30-junk model had training $R^2 = 0.91$ and held-out $R^2 = -1.86$. Training $R^2$ measures closeness to rows the model was allowed to adjust itself to.

Even with no junk, the average was 0.43 on training rows and 0.37 on held-out rows. A higher held-out $R^2$ is better evidence about prediction, but it is still an estimate that varies from sample to sample.

#### Misconception 2: "The final model's p-values read as usual"

The software sees only the final columns. It does not know how many you discarded.

Across 4,000 repeats, the winning junk column had $p < 0.05$ in about **65%** of them, not 5%. This matches the family-wise error idea: $1 - 0.95^{20} \approx 0.64$. Testing the same winner on held-out rows rejected about **4.6%** of the time, close to the intended 5%.

The **winner's curse** shows up too. The winner's coefficient averaged a size of 3.53 in training, larger than the true effect of an hour of study. On held-out rows, measured in the direction first seen, it averaged about 0.

The same trap applies if you fit all 20 columns, delete the ones that look weak and refit. Confidence intervals suffer as well, since they are built around the inflated coefficient.

#### When these tools apply, and when they break

- **Named in advance:** if you fixed the predictors before seeing outcomes, ordinary p-values can be read as usual, provided the regression assumptions are reasonable.
- **Choose after splitting:** screening on all rows and splitting afterwards contaminates the held-out rows.
- **One evaluation:** changing the model after seeing the held-out result turns those rows into training data.
- **Linked rows:** for repeated measurements on one person, hold out whole people. For time-ordered data where you want to predict the future, hold out the later period.
- **Small holdouts:** results are noisy, and failing to reject does not show that the effect is zero.
- **Different population:** held-out rows from the same source say little about a group that differs from it.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> In two or three sentences each: why can training $R^2$ not fall when a column is added? Why is the smallest of 20 p-values not an ordinary p-value?

> [!check]- Answer & Why  
> **$R^2$:** the bigger model can set the new coefficient to 0 and reproduce the old fit, so its best SSE is no larger. SST is unchanged, so $R^2 = 1 - SSE/SST$ cannot fall.
>
> **Smallest p:** an ordinary p-value asks how surprising one pre-named result would be under the null. The minimum of 20 had 20 chances to look surprising, so it must be compared with the minima that noise produces.

> [!question] 2. New situation  
> A developer records build times for 60 runs and splits them into 40 training and 20 held-out rows. They screen 40 settings on the training rows. The top setting fails on the held-out rows, so they try the second, then the third. The fifth gives $p = 0.03$, and they report it as "confirmed on held-out data."
>
> What went wrong, how much is the 0.03 worth, and what should they do next?

> [!check]- Answer & Why  
> **What went wrong:** the held-out rows were used to choose among settings, so they became part of the search. Stopping at the first success is also an unplanned stopping rule.
>
> **Worth of 0.03:** correcting for the 5 looks gives $5 \times 0.03 = 0.15$. Since they were apparently ready to keep going through all 40, the cautious count is 40, and $40 \times 0.03 = 1.2$ is capped at 1. It is a lead to follow up, not a confirmation.
>
> **Next:** freeze that one setting, collect new build runs and test it once. If the runs can be controlled, randomly assign the setting on and off, which also addresses confounding.

> [!question] 3. Design your own safeguard  
> You have 200 rows from 50 students (4 quizzes each) and 15 candidate habits. You want one habit that predicts scores for **new students**. Write your procedure.

> [!check]- Answer & Why
>
> 1. Randomly set aside whole students (say 15 of the 50) before looking at any habit results. Splitting individual quizzes would put the same person on both sides.
> 2. Fix the outcome and the selection rule in advance.
> 3. Screen the 15 habits using the other 35 students only. Treat screening p-values as ranking scores, because repeated quizzes are dependent and you are selecting.
> 4. Freeze one habit and its coefficients.
> 5. Evaluate once on the 15 held-out students: prediction error, plus the size of the habit's effect with an interval that resamples whole students (cluster resampling).
> 6. Report that 15 habits were tried, whatever the result.

### Retention Anchors

**Core primitives**

- **Overfitting:** fitting accidents of the training rows.
- **Holdout evaluation:** choose on one set of rows, judge on untouched rows.
- **Post-selection inference:** inference on something the same data helped you pick.

**Causal edges**

- More columns → more freedom → training SSE stays equal or falls.
- More candidates tried → a more impressive-looking winner by luck alone.
- Selection on the same rows → p-values too small and effects typically too large.
- Looking at held-out rows and then revising → they are no longer held out.

**Boundary conditions**

- Training $R^2$ describes fit, not performance on new rows.
- A corrected or search-redone p-value covers only the search you counted or repeated.
- A random row split needs rows that can fairly be treated as independent.

**One-line test to carry with you:** *Did these rows help choose what I am now testing on them?*
