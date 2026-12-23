## Resampling a Regression

### Advance Organizer

**Goal.** By the end, you can code a pairs-bootstrap interval for a slope, code a shuffle-y test, and say what each one assumes.

**Three ideas you already have**

- **ch08.it01, How Much Would the Slope Wobble?** New data give a new fitted slope, and the spread of those slopes is the slope's sampling distribution.
- **ch02.it02, Percentile Bootstrap Intervals** (building on ch02.it01, *Resample Your Sample*): resample your data with replacement, recompute the statistic many times, and keep the middle 95%.
- **ch03.it03, Permutation Tests:** shuffle the labels to see what the statistic looks like when the labels don't matter.

**When this applies.** You have rows of paired numbers $(x, y)$, you fitted a straight line, and you want to know how far to trust its slope.

**Three new terms**

| Term | Plain meaning | Question it helps answer |
| --- | --- | --- |
| **Pairs bootstrap** | Redraw whole rows, with replacement | How much would the slope wobble? |
| **Residual bootstrap** | Keep every $x$ and the fitted line, and redraw only the leftovers (residuals) | The same question, with stronger assumptions |
| **Permutation test of no association** | Reorder the $y$ values against fixed $x$ values | Could a slope this steep come from arbitrary pairing? |

Here are the data used throughout: eight trips, with distance $x$ in km and trip time $y$ in minutes. The numbers are invented for practice.

| Trip | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x$ | 1 | 2 | 3 | 4 | 6 | 7 | 8 | 9 |
| $y$ | 15 | 10 | 18 | 17 | 17 | 29 | 28 | 26 |

> [!question] Entry Prediction  
> A classmate draws 8 values from the $x$ column with replacement, then **separately** draws 8 values from the $y$ column. They pair them up, fit a slope, and repeat 10,000 times. The original slope is 2. Where will the new slopes pile up: around 2, or somewhere else?

> [!check]- Answer & Why  
> **Around 0.** Drawing the columns separately destroys the link between a trip's distance and its own time. Any $x$ can now meet any $y$.
>
> In a run of this procedure, the slopes averaged about 0.00, their middle 95% was about $-1.84$ to $1.83$, and only 1.7% reached 2 or more. That interval does not even contain the slope you observed.
>
> The classmate has built a picture of "no association", not of how the real slope wobbles. **The row is the thing that was sampled, so the row is the thing you resample.**

### Conceptual Why + Worked Example

#### Step 1: Fit the line

Center $x$ by subtracting its mean, $\bar x = 5$. The slope is then

$$
b=\frac{\sum (x_i-\bar x)\,y_i}{\sum (x_i-\bar x)^2}
$$

You may use $y_i$ here without subtracting $\bar y$, because the centered $x$ values add to zero, so the $\bar y$ part cancels.

The **fitted value** is the line's height at a trip's $x$. The **residual** is observed minus fitted.

| $x$ | $x-\bar x$ | $y$ | fitted $10+2x$ | residual |
| --- | --- | --- | --- | --- |
| 1 | −4 | 15 | 12 | 3 |
| 2 | −3 | 10 | 14 | −4 |
| 3 | −2 | 18 | 16 | 2 |
| 4 | −1 | 17 | 18 | −1 |
| 6 | 1 | 17 | 22 | −5 |
| 7 | 2 | 29 | 24 | 5 |
| 8 | 3 | 28 | 26 | 2 |
| 9 | 4 | 26 | 28 | −2 |

The top of the fraction is 120 and the bottom is 60, so $b = 2$. The intercept is $\bar y - b\bar x = 20 - 2(5) = 10$.

#### Step 2: Decide what gets redrawn

We can't collect more trips, so we imitate "what else could have happened". The three methods imitate different things.

```mermaid
flowchart TD
    D["Observed data: 8 rows of (x, y)"]
    D --> P["Pairs bootstrap<br/>draw whole rows, with replacement"]
    D --> R["Residual bootstrap<br/>keep x and the fitted line<br/>draw residuals, with replacement"]
    D --> S["Shuffle-y test<br/>keep x<br/>reorder y, each value used once"]
    P --> W["Slopes centered near the observed slope<br/>result: an interval"]
    R --> W
    S --> N["Slopes centered near zero<br/>result: a p-value"]
```

#### Step 3: One pairs-bootstrap draw by hand

Suppose the drawn trip numbers are **1, 1, 3, 4, 6, 6, 7, 8**.

- $x^* = 1,1,3,4,7,7,8,9$
- $y^* = 15,15,18,17,29,29,28,26$
- Refit: $b^* = 131/70 \approx 1.87$

A star marks resampled values. Trips 2 and 5 are missing, and trips 1 and 6 count twice. **Why this works:** your sample stands in for the population (the plug-in principle), so drawing rows from it imitates drawing new trips.

#### Step 4: One residual-bootstrap draw by hand

Keep all eight $x$ values and fitted values. Draw eight residuals with replacement, say $5, 2, -4, -4, 3, 2, -1, -5$, and add them in order to the fitted values.

- $y^* = 17, 16, 12, 14, 25, 26, 25, 23$
- Refit: $b^* = 90/60 = 1.5$

**Why this works, and what it costs:** you are declaring that the line is the true signal, and that any leftover could have landed on any trip. A $+5$ seen at 7 km is allowed to occur at 1 km. That is sensible only if the noise behaves the same way at every distance.

#### Step 5: One shuffle by hand

Keep $x$. Reorder the real $y$ values, using each exactly once: $17, 29, 15, 26, 10, 18, 17, 28$.

- Refit: $b^* = -2/60 \approx -0.03$

Is $|-0.03| \ge |2|$? No, so this shuffle is not a "hit". **Why this works:** if times have nothing to do with distances, every ordering of the times was equally likely. That is the **null hypothesis of no association**.

#### Step 6: Repeat 10,000 times in code

Save this as `resample_regression.py`.

```python
import random

x = [1, 2, 3, 4, 6, 7, 8, 9]            # distance in km
y = [15, 10, 18, 17, 17, 29, 28, 26]    # trip time in minutes
B = 10_000

def fit(x, y):
    """Least-squares line: returns (slope, intercept)."""
    mx = sum(x) / len(x)
    my = sum(y) / len(y)
    sxx = sum((u - mx) ** 2 for u in x)
    sxy = sum((u - mx) * (v - my) for u, v in zip(x, y))
    slope = sxy / sxx
    return slope, my - slope * mx

def percentile_interval(values):
    s = sorted(values)
    return s[int(0.025 * len(s))], s[int(0.975 * len(s)) - 1]

def pairs_bootstrap(x, y, rng):
    n = len(x)
    slopes = []
    while len(slopes) < B:
        rows = [rng.randrange(n) for _ in range(n)]   # one draw of ROW numbers
        xs = [x[i] for i in rows]
        ys = [y[i] for i in rows]                     # same row numbers
        if len(set(xs)) > 1:                          # one x value has no slope
            slopes.append(fit(xs, ys)[0])
    return slopes

def residual_bootstrap(x, y, rng):
    b, a = fit(x, y)
    fitted = [a + b * u for u in x]
    resid = [v - f for v, f in zip(y, fitted)]
    slopes = []
    for _ in range(B):
        ys = [f + rng.choice(resid) for f in fitted]  # x never moves
        slopes.append(fit(x, ys)[0])
    return slopes

def shuffle_test(x, y, rng):
    observed = fit(x, y)[0]
    ys = list(y)                                      # copy; keep y intact
    hits = 0
    for _ in range(B):
        rng.shuffle(ys)                               # reorder, no repeats
        if abs(fit(x, ys)[0]) >= abs(observed) - 1e-9:
            hits += 1
    return (hits + 1) / (B + 1)

slope, intercept = fit(x, y)
print("line:", slope, intercept)
print("pairs   :", percentile_interval(pairs_bootstrap(x, y, random.Random(1))))
print("residual:", percentile_interval(residual_bootstrap(x, y, random.Random(2))))
print("shuffle p:", shuffle_test(x, y, random.Random(3)))
```

Three lines carry the logic:

- `ys = [y[i] for i in rows]` keeps each pair together.
- `- 1e-9` stops computer rounding from dropping exact ties.
- `(hits + 1) / (B + 1)` is the add-one Monte Carlo p-value.

#### Step 7: Read the output

Output from Python 3.12.3:

```text
line: 2.0 10.0
pairs   : (1.1703703703703703, 3.0384615384615383)
residual: (1.1833333333333333, 2.816666666666667)
shuffle p: 0.012398760123987601
```

| Result | Reading |
| --- | --- |
| Pairs interval, about 1.17 to 3.04 | Slopes in this range are compatible with the data, in minutes per extra km |
| Residual interval, about 1.18 to 2.82 | Similar, but narrower, and it leans on more assumptions |
| $p \approx 0.012$ | About 1.2% of shuffles gave a slope at least this steep, in either direction |

As a check, listing all $8! = 40{,}320$ orderings gives an exact p of $464/40320 \approx 0.0115$. The gap from 0.0124 is Monte Carlo error.

**Why is the residual interval narrower?** The line was tuned to these points using two numbers (slope and intercept), so residuals tend to be smaller than the true noise. With $n=8$, their typical size is about $\sqrt{6/8}\approx 0.87$ of it under the method's assumptions. [Inference] This probably explains much of the gap here.

#### How this relates to formulas

The **parametric bootstrap** would keep the line but draw new noise from a chosen curve, such as a Normal curve. That adds one more assumption about the noise's shape.

| Method | Straight line must be correct? | Equal noise spread? | Noise shape chosen by you? |
| --- | --- | --- | --- |
| Pairs bootstrap | No | No | No |
| Residual bootstrap | Yes | Yes | No |
| Parametric bootstrap, Normal noise with one spread | Yes | Yes | Yes |

All three also need independent rows. Software regression tables use formulas as shortcuts, and the usual default formulas rest on assumptions like those in the lower two rows. The next unit decodes that table.

The pairs and residual methods were analyzed by David Freedman in 1981. In later summaries of that work, the residual bootstrap is consistent when the noise spread is equal, and the pairs bootstrap also holds up when it is unequal. "Consistent" means it gets the right answer as the sample grows large. It promises nothing exact at $n=8$. [arxiv](https://arxiv.org/pdf/1907.06133)

### Faded Example

Use four new rows: $x = [2, 4, 5, 9]$ and $y = [7, 8, 12, 17]$. The line is $3.5 + 1.5x$, the centered $x$ values are $[-3,-1,0,4]$, and $\sum(x-\bar x)^2 = 26$.

> [!question] Fill the hand traces
>
> 1. Pairs draw: rows 1, 2, 3, 3. Write $x^*$ and $y^*$, then find $b^*$. (The mean of $x^*$ changes, so center again.)
> 2. Residual draw: the drawn residuals are $1, 1, -1.5, 0$. Write $y^*$, then find $b^*$.
> 3. Shuffle: $y^* = [12, 17, 7, 8]$. Find $b^*$. Is it a hit?

> [!check]- Answer & Why
>
> 1. $x^*=[2,4,5,5]$, $y^*=[7,8,12,12]$, centered $x^* = [-2,0,1,1]$. So $b^* = 10/6 \approx 1.67$. Row 3 appears twice and row 4 is absent, because whole rows were drawn.
> 2. Fitted values are $[6.5, 9.5, 11, 17]$, so $y^*=[7.5, 10.5, 9.5, 17]$ and $b^* = 35/26 \approx 1.35$. The $x$ values never moved.
> 3. $b^* = -21/26 \approx -0.81$. It is not a hit, since $0.81 < 1.5$.

> [!question] Fill the code blanks
>
> 
>
```python
# residual bootstrap, inside the loop
ys = [____ + rng.choice(____) for f in fitted]
slopes.append(fit(____, ys)[0])

# shuffle test, inside the loop
rng.____(ys)
if abs(fit(x, ys)[0]) >= ____(observed) - 1e-9:
    hits += 1
# after the loop
return (hits + ____) / (B + ____)
```

> [!check]- Answer & Why
>
> 
>
```python
ys = [f + rng.choice(resid) for f in fitted]
slopes.append(fit(x, ys)[0])

rng.shuffle(ys)
if abs(fit(x, ys)[0]) >= abs(observed) - 1e-9:
    hits += 1
return (hits + 1) / (B + 1)
```
>
> `choice` can repeat a residual, which is resampling **with** replacement. `shuffle` cannot repeat a value, which is permutation. `abs` on both sides makes the test two-sided.

> [!question] Small-sample check  
> With these 4 rows, what is the smallest exact p-value a shuffle test could possibly report?

> [!check]- Answer & Why  
> There are $4! = 24$ orderings, and the observed one always counts, so p cannot go below $1/24 \approx 0.042$. For these data it equals that. Running more random shuffles does not create more distinct orderings. Only more data does.

### Boundary Conditions & Failure Modes

#### Failure 1: Noise spread changes with $x$

Add this below the script. It makes 2,000 datasets of 40 rows where **you know the true slope is 0**. In one setting the noise is equally spread. In the other it fans out toward both ends of the $x$ range. It took about 4 minutes on my test machine.

```python
B = 999                                   # fewer resamples so this finishes sooner
xs40 = [i * 10 / 39 for i in range(40)]   # 40 x values from 0 to 10

def experiment(noise_sd, datasets=2000):
    rng = random.Random(8)
    cover_pairs = cover_resid = rejects = 0
    for _ in range(datasets):
        ys = [rng.gauss(0, noise_sd(u)) for u in xs40]    # TRUE slope is 0
        lo, hi = percentile_interval(pairs_bootstrap(xs40, ys, rng))
        cover_pairs += lo <= 0 <= hi
        lo, hi = percentile_interval(residual_bootstrap(xs40, ys, rng))
        cover_resid += lo <= 0 <= hi
        rejects += shuffle_test(xs40, ys, rng) <= 0.05
    return cover_pairs / datasets, cover_resid / datasets, rejects / datasets

print("equal spread:", experiment(lambda u: 4))
print("fan spread  :", experiment(lambda u: 1.6 * abs(u - 5)))
```

`lambda u: 4` is a one-line function: give it `u`, and it returns 4.

| Noise | Pairs coverage (aim 95%) | Residual coverage (aim 95%) | Shuffle rejects slope-0 data (at α = 0.05) |
| --- | --- | --- | --- |
| Equal spread | 93.0% | 93.5% | 5.3% |
| Fan spread | 92.0% | **81.6%** | **15.9%** |

The residual bootstrap mixes noisy and quiet residuals into one pool, then deals them out everywhere. In this design, that understates the slope's wobble. Pairs resampling keeps each large residual at the $x$ where it happened. It is still slightly short of 95%, so it is not magic.

#### Failure 2: Reading the shuffle test as "the slope is zero"

In the fan setting, the slope is 0 but $x$ and $y$ are still related: $x$ controls how **spread out** $y$ is. Shuffling erases that too.

So the plain shuffle test is exact for testing independence, meaning no link of any kind. It is not automatically reliable for the narrower claim "no straight-line trend". DiCiccio and Romano (2017) show that a modified statistic restores approximate error control for that claim in large samples. The modification is beyond this unit. [ideas.repec.org](https://ideas.repec.org/a/taf/jnlasa/v112y2017i519p1211-1220.html)[econpapers.repec.org](https://econpapers.repec.org/RePEc:taf:jnlasa:v:112:y:2017:i:519:p:1211-1220)

#### Failure 3: "I rejected zero, so the relationship is strong"

One simulated dataset with 2,000 rows gave slope 0.092, $p = 0.002$, and $R^2 = 0.008$. The line accounts for under 1% of the variation in $y$. A small p can come from a large sample detecting a tiny effect.

For the trips, strength is described by the slope (2 minutes per km) and $R^2 = 1 - 88/328 \approx 0.73$, not by p.

#### Failure 4: "I rejected zero, so $x$ causes $y$"

Eight barangays, with streetlights $x$ and monthly incident reports $y$ (invented):

| Group | $x$ | $y$ | Slope within group |
| --- | --- | --- | --- |
| Small population | 10, 12, 14, 16 | 5, 7, 4, 6 | 0 |
| Large population | 40, 42, 44, 46 | 25, 27, 24, 26 | 0 |

Pooled, the slope is 0.65 and the exact shuffle p is 0.016. Within each group, the slope is exactly 0. Population size is a confounder: larger places have more of both.

Shuffling $y$ only **within** each group gives an exact p of 0.56. The calculation was right in both cases, but the first one answered a question that ignored population. A causal reading needs support from the design, such as random assignment of $x$.

#### Other traps

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Several rows per person or office | Row-level resampling treats them as independent | Resample or shuffle whole groups |
| True pattern is curved | Residual bootstrap starts from a wrong signal | Don't use it with a straight line |
| Very small $n$ | Few distinct resamples, unstable intervals | Report the limitation and collect more |
| 20 predictors tried, best one reported | Chance of at least one false hit is about $1-0.95^{20} \approx 0.64$ if the tests are independent and all nulls true | Report all 20 and correct (Bonferroni or Holm) |
| "$p = 0.012$, so the null has a 1.2% chance" | p is computed **assuming** the null | Say how often shuffles are this extreme |

A large p is also not proof of no association. It is a failure to reject.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted production  
> Close the code above. Here $x$ is the number of attached documents in an application, and $y$ is the review time in minutes (invented).
>
> `x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`  
> `y = [12, 9, 15, 11, 18, 14, 17, 25, 16, 22]`
>
> From a blank file:
>
> 1. Code the slope, a 95% pairs-bootstrap interval, and a shuffle-y p-value.
> 2. Write one sentence for each result.
> 3. State what each method assumes.

> [!check]- Answer & Why  
> **Numbers.** The slope is about 1.23 and the intercept about 9.13. Across five seeds, the pairs interval ran from about 0.57–0.58 up to 2.02–2.06, and p from about 0.010 to 0.013. Small differences from your run are Monte Carlo error.
>
> **Sentences.** "Each extra document goes with about 1.2 more minutes of predicted review time, with a 95% pairs interval of roughly 0.6 to 2.0." "If review times were unrelated to document count, a slope this steep in either direction would appear in about 1% of shuffles."
>
> **Assumptions.** Pairs: rows are independent draws from the population you care about. It needs neither a perfect line nor equal spread, but it can be rough in small samples. Shuffle: under the null, any review time could equally have gone with any document count.
>
> **Code check.** You drew row numbers once and used them for both columns. You shuffled without replacement. You used `abs` and add-one.
>
> **If you got an interval centered near 0**, you resampled the columns separately or shuffled inside the bootstrap.

> [!question] Transfer: a new situation  
> An office has 600 applications handled by 12 clerks, 50 each. $x$ is the **clerk's** years of experience, and $y$ is that application's processing days. A classmate bootstraps the 600 rows, shuffles $y$ across the 600 rows, gets $p < 0.001$, and concludes: "Experience strongly speeds up processing."
>
> 1. What is wrong with both resampling steps, and what would you do?
> 2. Which words in the conclusion are unsupported?

> [!check]- Answer & Why
>
> 1. Applications from one clerk share that clerk's habits, so they are not 600 independent pieces of evidence about experience. For the interval, draw **12 clerks** with replacement and bring all of each chosen clerk's rows (cluster resampling). For the test, shuffle the 12 experience values among the 12 clerks, keeping each clerk's applications together. The row-level version will tend to give an interval that is too narrow and a p that is too small when clerks differ from one another. A residual bootstrap on rows has the same independence problem.
> 2. **"Strongly"** needs an effect size, such as days saved per year of experience, with an interval. A p-value doesn't supply it. **"Speeds up"** claims cause. Experience was not randomly assigned, and experienced clerks might, for example, receive different kinds of cases.

### Retention Anchors

**Decision triggers**

| If you want... | and... | use |
| --- | --- | --- |
| How much the slope wobbles | Rows are independent draws | Pairs bootstrap |
| The same, with $x$ held fixed | The line is correct, noise is independent and equally spread | Residual bootstrap |
| Evidence against no association | Any $y$ could have paired with any $x$ under the null | Shuffle-y test |
| Any of these | Rows come in groups | Do it at group level |

**Invariants**

- Bootstrap draws **with** replacement. Permutation reorders **without** replacement.
- Pairs keeps $(x_i, y_i)$ together. Residual keeps $x$ fixed. Shuffle deliberately breaks the pairing.
- Bootstrap slopes center near the observed slope. Shuffled slopes center near 0.

**Error traps**

- Resampling $x$ and $y$ separately.
- Treating a small p as a large effect.
- Treating a small p as proof of cause.
- Using the residual bootstrap when the spread changes with $x$.
- Running many tests and reporting only the winner.
