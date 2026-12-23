## Nested Cross-Validation and the Sealed Test Set

### Advance Organizer

**Where you are.** You can build a harness in which preprocessing is fitted only on training rows and the splitter respects groups and time. One leak remains, and it can occur even when every pipeline is correct: **you choose the winner using the same scores that you then report**.

**Refreshers.**

- A score computed from a sample is an *estimator*: a different sample would give a different number.
- A pipeline learns with `fit` on training rows only, then applies what it learned to other rows.

**Words used here.**

- A **configuration** is one complete set of choices, such as which features, which model and which $k$ or $\lambda$.
- A **fold** is one of the equal-sized blocks that the rows are cut into.
- A **forecast** is the score you expect on new rows that played no part in any choice.

**Three new ideas:** selection optimism, nested cross-validation and the test-set budget.

> [!question] Entry Prediction  
> The labels are pure coin flips, so no model can have a true accuracy above 0.50. You try 50 configurations on the same 20 validation rows, and their guesses are independent. About what accuracy will the **best** one show?
>
> (a) 0.50 (b) 0.55 (c) 0.75
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(c), about 0.75.** Each configuration averages 0.50, but you are not reporting a typical configuration. You are reporting the luckiest of 50. The maximum of many noisy numbers sits well above their common average.

---

### Concrete-to-Abstract Model

#### Case 1: two identical configurations

Configurations A and B are equally good, with true score 0.5. On your validation set each one scores 0.4 or 0.6, with equal chance, independently of the other. You keep the higher score.

| A | B | Probability | Best score |
| --- | --- | --- | --- |
| 0.4 | 0.4 | 1/4 | 0.4 |
| 0.4 | 0.6 | 1/4 | 0.6 |
| 0.6 | 0.4 | 1/4 | 0.6 |
| 0.6 | 0.6 | 1/4 | 0.6 |

The expected best score is $0.4\cdot\frac14+0.6\cdot\frac34=0.55$. The true score of whichever you picked is still 0.5. The extra 0.05 is pure luck that you selected.

With $M$ such configurations, the best is 0.4 only if all of them score 0.4:

$$
E[\text{best}] = 0.6-0.2\left(\tfrac12\right)^M
$$

This gives 0.500, 0.550 and 0.575 for $M=1,2,3$.

#### The general rule: selection optimism

Configuration $j$ has a true score $\mu_j$ and an observed score $S_j$, with $E[S_j]=\mu_j$ (higher is better). Let $\hat\jmath$ be the winner, the one with the largest $S_j$.

**Selection optimism** is $E[S_{\hat\jmath}-\mu_{\hat\jmath}]$: how much the winner's score overstates the winner's true skill, on average.

**Claim:** it is never negative.

1. For every $k$, $\max_j S_j \ge S_k$, because a maximum is at least each member.
2. Taking expectations, $E[\max_j S_j]\ge \mu_k$ for every $k$, so it is also at least $\max_j \mu_j$.
3. The winner's true skill $\mu_{\hat\jmath}$ can be no larger than $\max_j\mu_j$.
4. Therefore $E[S_{\hat\jmath}-\mu_{\hat\jmath}]\ge E[\max_j S_j]-\max_j\mu_j\ge 0$. ∎

Each single score is unbiased. **The act of picking** creates the bias.

#### What makes optimism large

Here each configuration is a coin-flip guesser scored on $n$ rows. The table gives the expected best accuracy, computed exactly. [Verified: computed while writing this unit]

| Validation rows $n$ | $M=1$ | $M=5$ | $M=20$ | $M=100$ |
| --- | --- | --- | --- | --- |
| 20 | 0.500 | 0.629 | 0.706 | 0.773 |
| 100 | 0.500 | 0.558 | 0.593 | 0.625 |
| 1000 | 0.500 | 0.518 | 0.530 | 0.540 |

- **More configurations** raise the optimism, quickly at first and then more slowly.
- **Fewer rows** raise it, because each score has a larger standard error.
- **Similar true skill** raises it, because luck decides the ranking. If one configuration is far better than the rest, it wins almost every time and optimism is near zero.
- **Similar predictions** lower it. Neighbouring values of $k$ tend to get lucky together, so they act like fewer separate tries. [Inference: this is the usual case for positively correlated scores]

#### The repair: nested cross-validation

If choosing contaminates a score, then **score the chooser on rows it never saw**.

**Nested cross-validation** is two loops:

- The **inner loop** is ordinary cross-validation that picks a configuration.
- The **outer loop** holds out a fold, runs that entire inner loop on the remaining rows, refits the winner on those rows and scores it once on the held-out fold.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 370" width="100%" role="img" aria-label="Nested cross-validation data flow (svg_diagram)" font-family="sans-serif" font-size="12" fill="#111">  
<title>Nested cross-validation data flow (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="370" fill="`#ffffff`" />  
<text x="20" y="22" font-weight="bold">1. Set aside the sealed test rows. The rest are development rows (5 outer folds).</text>  
<g fill="`#cfe2ff`" stroke="#333"><rect x="20" y="32" width="100" height="30" /><rect x="120" y="32" width="100" height="30" /><rect x="220" y="32" width="100" height="30" /><rect x="320" y="32" width="100" height="30" /><rect x="420" y="32" width="100" height="30" /></g>  
<g text-anchor="middle"><text x="70" y="51">fold 1</text><text x="170" y="51">fold 2</text><text x="270" y="51">fold 3</text><text x="370" y="51">fold 4</text><text x="470" y="51">fold 5</text></g>  
<rect x="540" y="32" width="120" height="30" fill="`#d9d9d9`" stroke="#333" stroke-width="2" />  
<g text-anchor="middle"><text x="600" y="51" font-weight="bold">SEALED TEST</text><text x="600" y="80">opened once, after</text><text x="600" y="95">all choices are frozen</text></g>  
<text x="20" y="115" font-weight="bold">2. Outer round 1</text>  
<rect x="20" y="125" width="100" height="32" fill="`#ffd8a8`" stroke="#333" />  
<rect x="120" y="125" width="400" height="32" fill="`#cfe2ff`" stroke="#333" />  
<g text-anchor="middle"><text x="70" y="145">outer val</text><text x="320" y="145">outer training</text></g>  
<line x1="320" y1="157" x2="320" y2="190" stroke="#333" marker-end="url(#ah)" />  
<text x="330" y="178">3. re-split these rows only (inner folds)</text>  
<rect x="120" y="192" width="100" height="30" fill="`#ffe8cc`" stroke="#333" />  
<g fill="`#e7f0ff`" stroke="#333"><rect x="220" y="192" width="100" height="30" /><rect x="320" y="192" width="100" height="30" /><rect x="420" y="192" width="100" height="30" /></g>  
<g text-anchor="middle"><text x="170" y="211">inner val</text><text x="270" y="211">inner train</text><text x="370" y="211">inner train</text><text x="470" y="211">inner train</text></g>  
<line x1="320" y1="222" x2="320" y2="248" stroke="#333" marker-end="url(#ah)" />  
<rect x="170" y="250" width="300" height="32" fill="`#f4f4f4`" stroke="#333" />  
<text x="320" y="270" text-anchor="middle">all M configurations compete; pick the winner</text>  
<line x1="320" y1="282" x2="320" y2="308" stroke="#333" marker-end="url(#ah)" />  
<rect x="170" y="310" width="300" height="32" fill="`#f4f4f4`" stroke="#333" />  
<text x="320" y="330" text-anchor="middle">4. refit winner on all outer training rows</text>  
<path d="M170,326 L70,326 L70,159" fill="none" stroke="#333" marker-end="url(#ah)" />  
<text x="76" y="300">5. score once</text>  
<text x="20" y="362">Repeat steps 2 to 5 with each outer fold held out in turn, then average the 5 outer scores.</text>  
</svg>

**Invariant:** rows that helped make a choice cannot also be the rows that forecast how good that choice is.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example A: trace it by hand

There are 30 development rows, 3 outer folds of 10 rows, and two configurations, A and B. The numbers are illustrative.

| Outer round | Inner CV: A | Inner CV: B | Winner | Winner's outer score |
| --- | --- | --- | --- | --- |
| 1 | **0.75** | 0.65 | A | 0.60 |
| 2 | 0.60 | **0.70** | B | 0.70 |
| 3 | **0.80** | 0.70 | A | 0.50 |

1. **Choose using inner scores only**, so the outer fold stays unseen.
2. **Refit the winner on all 20 outer-training rows**, because that is what you would do in practice after tuning.
3. **Average the outer scores:** $(0.60+0.70+0.50)/3=0.60$.

The winners' inner scores average 0.75, but the forecast is 0.60. The winner changes between rounds. That is allowed, because you are scoring the rule "tune, then refit", not A or B.

One run's gap of 0.15 is not itself the optimism. Optimism is the gap **on average** over many datasets, which the next example measures.

#### Worked example B: code both loops and measure optimism

The labels are coin flips, so the true accuracy of everything is 0.5. This is your shuffled-label leak test. The model is nearest neighbours on a single feature column, and a configuration is the pair `(column, k)`.

```python
import numpy as np

def knn_predict(X_train, y_train, X_new, k):
    dist = np.abs(X_new[:, None] - X_train[None, :])          # (new, train)
    nearest = np.argsort(dist, axis=1, kind="stable")[:, :k]
    return (y_train[nearest].mean(axis=1) > 0.5).astype(int)  # k is odd: no ties

def make_folds(n, n_folds, rng):
    return np.array_split(rng.permutation(n), n_folds)

def fit_and_score(X, y, train, val, config):
    column, k = config
    pred = knn_predict(X[train, column], y[train], X[val, column], k)
    return (pred == y[val]).mean()

def select(X, y, rows, configs, n_inner, rng):
    """Tune using ONLY `rows`. Return (winning config, its CV score)."""
    folds = [rows[f] for f in make_folds(len(rows), n_inner, rng)]
    scores = [np.mean([fit_and_score(X, y, np.setdiff1d(rows, v), v, c)
                       for v in folds]) for c in configs]
    best = int(np.argmax(scores))
    return configs[best], scores[best]

def nested_cv(X, y, configs, n_outer, n_inner, rng):
    rows = np.arange(len(y))
    outer_scores = []
    for val in make_folds(len(y), n_outer, rng):
        train = np.setdiff1d(rows, val)
        winner, _ = select(X, y, train, configs, n_inner, rng)   # inner loop
        outer_scores.append(fit_and_score(X, y, train, val, winner))
    return np.mean(outer_scores)

all_configs = [(col, k) for k in (1, 3, 5, 7, 9) for col in range(20)]

for M in (1, 5, 20, 100):
    naive, nested = [], []
    for seed in range(200):
        rng = np.random.default_rng(seed)
        X = rng.normal(size=(60, 20))
        y = rng.integers(0, 2, size=60)      # pure coin flips: true accuracy 0.5
        _, best = select(X, y, np.arange(60), all_configs[:M], 5, rng)
        naive.append(best)
        nested.append(nested_cv(X, y, all_configs[:M], 5, 5, rng))
    print(f"M={M:3d}  best CV={np.mean(naive):.3f}  nested CV={np.mean(nested):.3f}")
    assert abs(np.mean(nested) - 0.5) < 0.03     # leak test on the harness
```

Output, averaged over 200 datasets: [Verified: the experiment was run while writing this unit; the final `assert` was added afterwards and agrees with these values]

```text
M=  1  best CV=0.504  nested CV=0.497
M=  5  best CV=0.592  nested CV=0.500
M= 20  best CV=0.649  nested CV=0.494
M=100  best CV=0.683  nested CV=0.497
```

**Why the key lines matter.**

| Line | Reason |
| --- | --- |
| `select(..., rows, ...)` | Tuning is confined to the rows passed in, so held-out rows cannot vote. |
| `select(X, y, train, ...)` | The outer validation rows are absent from every inner fit and score. |
| `fit_and_score(X, y, train, val, winner)` | Each outer fold is used once, on an already chosen configuration. |

If your pipeline standardizes, imputes or selects features, those steps belong inside `fit_and_score`, fitted on `train` only.

**Cost.** Each outer round needs $M\times K_{\text{inner}}+1$ fits. With $M=100$ and 5 folds in each loop, that is $5\times(100\times5+1)=2505$ fits.

#### Misconception 1: "The best cross-validation score is an honest forecast"

**Refuted by the output above.** At $M=100$, the best CV score reports 68% accuracy on coin flips. Cross-validation reduces the noise in each score, but it does not remove the effect of picking the highest one. At $M=1$ there is nothing to pick, and the gap disappears.

#### Faded step 1: finish the trace

> [!question] Which scores count?  
> The last three columns show what each configuration would score on the outer fold. In real work you would compute only the winner's.
>
| Round | Inner C1, C2, C3 | Outer C1, C2, C3 |
| --- | --- | --- |
| 1 | 0.70, 0.82, 0.76 | 0.70, 0.60, 0.80 |
| 2 | 0.78, 0.72, 0.74 | 0.65, 0.75, 0.60 |
| 3 | 0.68, 0.74, 0.80 | 0.85, 0.70, 0.65 |
>
> Find each winner, the nested CV score, and the average of the winners' inner scores.

> [!check]- Answer & Why  
> The winners are C2, C1 and C3, chosen by **inner** scores.
>
> Nested CV is $(0.60+0.65+0.65)/3\approx0.633$. The winners' inner average is $(0.82+0.78+0.80)/3=0.80$.
>
> If you took the best outer score in each row, you would get $(0.80+0.75+0.85)/3=0.80$. That is wrong because the outer fold would then be doing the choosing, which makes it an inner fold under another name.

#### Faded step 2: build the model you ship

Nested CV gives a number, not a model. Here `X` and `y` hold all the development rows.

> [!question] Fill the two blanks
>
> 
>
```python
rng = np.random.default_rng(0)
forecast = nested_cv(X, y, all_configs, 5, 5, rng)
winner, inner_best = select(X, y, ______, all_configs, 5, rng)
final_train_rows = ______
```
>
> Which number do you report as the forecast?

> [!check]- Answer & Why  
> Both blanks are `np.arange(len(y))`, meaning all development rows. The forecast is already secured, so every development row can now help choose and fit.
>
> Report `forecast`, **not** `inner_best`, which is a winner's score and carries selection optimism.
>
> The forecast describes the procedure at a slightly smaller training size (80% of the development rows here). It will tend to be a little pessimistic if more data still helps the model. [Inference]

---

#### The sealed test set and its budget

The **sealed test set** is a held-out test set that stays unread while you make choices. Your **test-set budget** is how many times you may look at its score and still call it a forecast. Plan on **one**.

The reason is the same maximum as before. If you try a variant, check the test score, adjust and check again, the test rows are choosing. For coin-flip guessers on 100 test rows:

| Looks, keeping the best | 1 | 2 | 5 | 20 |
| --- | --- | --- | --- | --- |
| Expected reported accuracy (truth: 0.50) | 0.500 | 0.528 | 0.558 | 0.593 |

These values assume independent variants. Related variants usually inflate the score less. [Inference]

#### Misconception 2: "Peeking at the test set a few times is harmless"

**Refuted:** two looks already add about 3 points of false accuracy in the table, and five add about 6. A look costs budget when its result can influence any choice, including the choice to keep working.

A working protocol:

1. Split off the test rows first, respecting groups or time.
2. Do all comparisons and tuning on development rows.
3. Freeze the features, the search list and the code.
4. Open the test set once and report what you see.

If the result is disappointing and you change the model, that test set is now development data. A new forecast needs new rows.

#### Boundary conditions

- **Nested CV scores the whole tuning procedure**, not the particular fitted model you ship.
- **It protects only choices made inside the inner loop.** If you compare three model families by their nested scores and keep the best, you have selected again. Put the family choice inside the inner loop, or confirm on the sealed test set.
- **Both loops need the right splitter.** Nesting does not fix group or time leakage. For time-ordered data, both loops must train on the past and validate on the future.
- **It removes selection contamination, not noise.** On small data the nested score can still be far from the truth. How far is the subject of the next unit.
- **It may be unnecessary.** With one fixed configuration, ordinary cross-validation involves no selection.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Each of my 200 cross-validation scores is unbiased, so the best one is unbiased too." Explain the error in three sentences or fewer, without looking back.

> [!check]- Answer & Why  
> Unbiasedness describes a configuration chosen **before** seeing its score. The winner is chosen **because** its score is high, which favours configurations whose noise happened to be positive. Since $\max_j S_j\ge S_k$ for every $k$, the expected maximum is at least the best true score, so the winner's score tends to overstate its skill.

> [!question] 2. Apply it somewhere new  
> A clinic has 900 visit records from 150 patients, with several visits per patient. A teammate tunes penalized logistic regression over 30 values of $\lambda$ with grouped 5-fold CV. They report the best **log loss**, 0.41 (lower is better). They have also checked the test set four times while revising features.
>
> (a) Which way is 0.41 likely to be wrong?  
> (b) Design a harness with 5 outer and 4 inner folds.  
> (c) Count the fits, including the final model.  
> (d) What do you say about the test set?

> [!check]- Answer & Why  
> **(a) Too low, so it looks too good.** With a loss you select the minimum, and the expected minimum of noisy scores is at or below the best true loss. The direction of the optimism flips, but the cause is the same.
>
> **(b)** Split by patient in **both** loops, so that no patient appears on both sides of any split. In each outer round, run 4-fold grouped CV on the outer-training patients over all 30 values of $\lambda$. Fit standardization on each training portion only. Refit the best $\lambda$ on all outer-training rows and compute log loss once on the outer fold. Average the 5 results.
>
> **(c)** Each outer round takes $30\times4+1=121$ fits, so the nested estimate takes 605. Final tuning on all development rows plus one refit takes another 121. The total is **726**.
>
> **(d)** Those four looks influenced the features, so the set is **spent**. Its score can be reported only as a development score. A sealed forecast needs records from patients never used before.
>
> Nested CV also does not undo feature revisions that were guided by data now inside the outer folds. Any feature choice you can automate should move into the inner loop, and fresh patients are the clean check for the rest.

---

### Retention Anchors

**Core primitives**

- **Selection optimism:** $E[S_{\hat\jmath}-\mu_{\hat\jmath}]\ge0$, where higher scores are better.
- **Nested CV:** the inner loop chooses and the outer loop scores the chooser.
- **Test-set budget:** one look, after everything is frozen.

**Causal edges**

- Noisy scores + picking the best → optimistic winner.
- More similar-quality configurations → more optimism.
- Fewer validation rows → more noise → more optimism.
- A result that changes a choice → those rows are no longer a test.

**Boundaries**

- Nested CV forecasts a procedure, not one fitted model.
- Choices made after seeing outer scores bring optimism back.
- Nesting does not repair group, time or preprocessing leakage.
- A nested score is an estimate, not a certainty.
