## Expectation, Variance and Covariance

### Advance Organizer

**Where you are:** this is the unit after random variables. You can list what a random quantity can be and how likely each value is. Now you will compress that list into a few numbers.

- **Summation refresher (ch00.it03):** $\sum_k p_k x_k$ means "for every case $k$, multiply $p_k$ by $x_k$, then add the results", and constants can be pulled outside the sum.
- **Random variable refresher (ch00.it15):** a random variable is a number decided by a chance outcome, and its distribution says how likely each value is.

**The problem this solves:** you need to say where a random quantity centres, how widely it swings, and whether two quantities swing together. These three answers then tell you how uncertain a *total* is.

> [!question] Entry Prediction  
> A drink stall has 10 equally likely kinds of day. $X$ is iced teas sold and $Y$ is snack packs sold.
>
| Kinds of day (out of 10) | $X$ | $Y$ |
| --- | --- | --- |
| 4 | 2 | 1 |
| 1 | 2 | 3 |
| 1 | 6 | 1 |
| 4 | 6 | 3 |
>
> Now imagine a second stall with the same chances for $X$ alone and for $Y$ alone, but where the two are unrelated, so all four pairs are equally likely.
>
> Compared with the second stall, does the first have (a) a larger, smaller or equal average total $X+Y$, and (b) a total that swings more, less or equally?

> [!check]- Answer & Why  
> (a) **Equal.** Both stalls average 6 items. (b) **More.** At the first stall, high teas usually come with high snacks, so the extreme totals 3 and 9 each occur 40% of the time, compared with 25% at the second stall. How values are paired changes the swing of the total but not its average.

### Concrete-to-Abstract Model

#### Step 1: the table of pairs

A **joint table** gives the probability of each *pair* of values. The totals along its edges give the probabilities for one variable alone.

|  | $Y=1$ | $Y=3$ | Total for $X$ |
| --- | --- | --- | --- |
| $X=2$ | 0.4 | 0.1 | 0.5 |
| $X=6$ | 0.1 | 0.4 | 0.5 |
| **Total for $Y$** | 0.5 | 0.5 | 1.0 |

#### Step 2: expectation is a weighted average

Lay out all 10 days and average the teas: five days of 2 and five days of 6 give $(5\times2 + 5\times6)/10 = 4$.

The same calculation using probabilities is $0.5\times 2 + 0.5\times 6 = 4$. This is the **expectation** (or expected value): each value weighted by its probability.

$$
E[X] = \sum_k p_k x_k
$$

Here $k$ runs over the cases, such as the four cells of the table. Similarly, $E[Y] = 0.5\times1 + 0.5\times3 = 2$.

An expectation is a long-run average. It need not be a value that can happen: no day sells exactly 4 teas.

#### Step 3: variance measures swing

Subtract the expectation from each value to get its **deviation**. For teas the deviations are $-2$ and $+2$. Their average is zero, because positives cancel negatives, so it cannot measure swing. Squaring first prevents the cancellation.

Write $\mu_X$ (read "mu X") for $E[X]$. The **variance** is the expected squared deviation:

$$
\mathrm{Var}(X) = E\big[(X-\mu_X)^2\big]
$$

For teas: $0.5\times(-2)^2 + 0.5\times(2)^2 = 4$. For snacks: $0.5\times(-1)^2 + 0.5\times(1)^2 = 1$.

Variance is in squared units (teas²). Its square root, the **standard deviation** $\sigma_X$, is back in teas: $\sigma_X = 2$ and $\sigma_Y = 1$.

#### Step 4: covariance measures swinging together

Multiply the two deviations in each cell. The product is positive when both are above average or both below, and negative when they disagree. **Covariance** is the expected product:

$$
\mathrm{Cov}(X,Y) = E\big[(X-\mu_X)(Y-\mu_Y)\big]
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 264" width="100%" style="max-width:420px" role="img" aria-label="Covariance quadrants (svg_diagram)">  
<title>Covariance quadrants (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<path d="M50 20 V220 H330" />  
<path d="M190 20 V220 M50 120 H330" stroke-dasharray="5 4" />  
</g>  
<g fill="`#2e8b57`"><circle cx="120" cy="170" r="16" /><circle cx="260" cy="70" r="16" /></g>  
<g fill="`#c0562f`"><circle cx="120" cy="70" r="8" /><circle cx="260" cy="170" r="8" /></g>  
<g fill="currentColor" font-size="11" font-family="sans-serif" text-anchor="middle">  
<text x="120" y="38">product negative</text><text x="260" y="38">product positive</text>  
<text x="120" y="212">product positive</text><text x="260" y="212">product negative</text>  
<text x="120" y="98">p=0.1, −2</text><text x="260" y="100">p=0.4, +2</text>  
<text x="120" y="147">p=0.4, +2</text><text x="260" y="149">p=0.1, −2</text>  
<text x="120" y="236">2</text><text x="190" y="236">mean 4</text><text x="260" y="236">6</text>  
<text x="190" y="256">X: iced teas</text>  
<text x="38" y="174">1</text><text x="38" y="124">2</text><text x="38" y="74">3</text>  
<text x="62" y="13">Y: snacks</text>  
</g>  
</svg>

$$
\mathrm{Cov} = 0.4(+2) + 0.1(-2) + 0.1(-2) + 0.4(+2) = 1.2
$$

The large positive dots outweigh the small negative ones.

#### Step 5: correlation removes the units

Covariance is measured in teas × snack packs, so its size depends on the units. Dividing by both standard deviations gives the unit-free **correlation** $\rho$ (read "rho"):

$$
\rho = \frac{\mathrm{Cov}(X,Y)}{\sigma_X\,\sigma_Y} = \frac{1.2}{2\times1} = 0.6
$$

Correlation always lies between $-1$ and $1$, and it is undefined if either standard deviation is zero. It reaches $\pm1$ only when every possible pair lies on one sloped straight line.

#### The structure

```mermaid
flowchart TD
    T["Joint table: probability of each pair"] --> M["Expectations: centre of X and of Y"]
    M --> D["Deviations from the centre"]
    D --> V["Average the squares: Var X, Var Y"]
    D --> C["Average the products: Cov"]
    V --> R["Correlation: Cov divided by both standard deviations"]
    C --> R
    V --> S["Var of X+Y = Var X + Var Y + 2 Cov"]
    C --> S
```

#### Invariant 1: expectations always add

For fixed numbers $a$, $b$ and $c$, use linearity of sums cell by cell:

$$
E[aX+bY+c] = \sum_k p_k(ax_k+by_k+c) = a\sum_k p_k x_k + b\sum_k p_k y_k + c\sum_k p_k
$$

Since $\sum_k p_k = 1$:

$$
E[aX+bY+c] = aE[X] + bE[Y] + c
$$

This is **linearity of expectation**. No step used independence, so it holds however $X$ and $Y$ are linked.

It covers sums and fixed multiples only. In general $E[X^2] \neq (E[X])^2$: for teas, $E[X^2] = 20$ but $(E[X])^2 = 16$.

#### Invariant 2: variances add with a correction

Let $A = X-\mu_X$ and $B = Y-\mu_Y$. By linearity, $E[X+Y] = \mu_X+\mu_Y$, so the deviation of the total is $A+B$. Expand the square, then apply linearity again:

$$
\mathrm{Var}(X+Y) = E[(A+B)^2] = E[A^2] + E[B^2] + 2E[AB]
$$

$$
\boxed{\mathrm{Var}(X+Y) = \mathrm{Var}(X) + \mathrm{Var}(Y) + 2\,\mathrm{Cov}(X,Y)}
$$

The last term is the cross term of the expanded square. In vector language, it plays the role of the dot product in $\lVert a+b\rVert^2 = \lVert a\rVert^2 + \lVert b\rVert^2 + 2\,a\cdot b$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: predict the swing of the total, then check it

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Centres | $E[X]=4$, $E[Y]=2$ | Deviations need a centre |
| 2. Total's centre | $E[X+Y]=4+2=6$ | Linearity needs no further information |
| 3. Separate swings | $\mathrm{Var}(X)=4$, $\mathrm{Var}(Y)=1$ | Each uses only its own edge totals |
| 4. Joint swing | $\mathrm{Cov}=1.2$ | Needs the inside of the table |
| 5. Total's swing | $4+1+2(1.2)=7.4$ | Apply the boxed rule |

**Independent check:** build the total directly. $X+Y$ takes the values $3, 5, 7, 9$ with probabilities $0.4, 0.1, 0.1, 0.4$. Its deviations from 6 are $-3, -1, 1, 3$, so

$$
\mathrm{Var} = 0.4(9)+0.1(1)+0.1(1)+0.4(9) = 7.4 \checkmark
$$

#### Match it by simulation

Each simulated day picks one of the four cells. Averages over many simulated days should land close to the exact values.

```python
import numpy as np

# One position per cell of the joint table
x = np.array([2, 2, 6, 6])
y = np.array([1, 3, 1, 3])
p = np.array([0.4, 0.1, 0.1, 0.4])

def expect(values, probs):
    return np.sum(values * probs)          # probability-weighted sum

mx, my = expect(x, p), expect(y, p)
vx = expect((x - mx) ** 2, p)
vy = expect((y - my) ** 2, p)
cov = expect((x - mx) * (y - my), p)
rho = cov / np.sqrt(vx * vy)
v_sum = vx + vy + 2 * cov
assert np.isclose(rho, 0.6) and np.isclose(v_sum, 7.4)

rng = np.random.default_rng(0)
cell = rng.choice(4, size=200_000, p=p)    # which cell happens each day
X, Y = x[cell], y[cell]                    # same index keeps the pair together

sim_cov = np.mean((X - X.mean()) * (Y - Y.mean()))
assert abs(np.mean(X + Y) - 6) < 0.05
assert abs(sim_cov - cov) < 0.05
assert abs(np.var(X + Y) - v_sum) < 0.05

# Experiment: reorder Y at random, which breaks the pairing
Y_mixed = rng.permutation(Y)
assert abs(np.mean(X + Y_mixed) - 6) < 0.05   # centre unchanged
assert abs(np.var(X + Y_mixed) - 5) < 0.05    # swing drops to 4 + 1
print("all checks passed")
```

The last experiment keeps exactly the same $X$ values and $Y$ values. Only their pairing changes, and the variance of the total falls from about 7.4 to about 5.

#### Faded example: your turn

> [!question] Complete steps 3 to 5
>
|  | $Y=1$ | $Y=5$ |
| --- | --- | --- |
| $X=0$ | 0.1 | 0.4 |
| $X=4$ | 0.4 | 0.1 |
>
> **Step 1 (done):** $E[X]=2$, $E[Y]=3$.  
> **Step 2 (done):** $\mathrm{Var}(X)=4$, $\mathrm{Var}(Y)=4$.  
> **Step 3:** find $\mathrm{Cov}(X,Y)$. Predict its sign before calculating.  
> **Step 4:** find $\rho$.  
> **Step 5:** find $\mathrm{Var}(X+Y)$, then check it by listing the totals.

> [!check]- Answer & Why  
> **Step 3:** the heavy cells pair a low value with a high one, so the sign is negative.  
> $0.1(-2)(-2) + 0.4(-2)(2) + 0.4(2)(-2) + 0.1(2)(2) = 0.4-1.6-1.6+0.4 = -2.4$.
>
> **Step 4:** $\rho = -2.4/(2\times2) = -0.6$.
>
> **Step 5:** $4+4+2(-2.4) = 3.2$.
>
> **Check:** the totals are $1, 5, 9$ with probabilities $0.1, 0.8, 0.1$. The mean is 5 and the variance is $0.1(16)+0.1(16)=3.2$.
>
> The total swings less than either part's variance alone, because a high $X$ tends to be offset by a low $Y$.

#### Misconception 1: "variances always add"

Take $X$ equal to $-1$ or $1$, each with probability 0.5, so $\mathrm{Var}(X)=1$.

| Choice of $Y$ | Total $X+Y$ | True variance | "Just add" claims |
| --- | --- | --- | --- |
| $Y = X$ | $-2$ or $2$ | 4 | 2 |
| $Y = -X$ | always 0 | 0 | 2 |

**Repair:** expectations always add. Variances add exactly when $\mathrm{Cov}(X,Y)=0$.

#### Misconception 2: "zero correlation means independent"

First, one direction is true. If $X$ and $Y$ are independent, each pair's probability is the product $P(x)P(y)$, so the sum for $E[XY]$ factors into $E[X]\,E[Y]$. Expanding the covariance definition gives $\mathrm{Cov} = E[XY]-E[X]E[Y]$, which is therefore zero.

The reverse is **false**. Let $X$ be $-1, 0$ or $1$, each with probability $1/3$, and let $Y = X^2$.

| $X$ | $Y$ | $XY$ |
| --- | --- | --- |
| $-1$ | 1 | $-1$ |
| $0$ | 0 | 0 |
| $1$ | 1 | 1 |

Here $E[X]=0$ and $E[XY]=0$, so $\mathrm{Cov}=0$ and $\rho=0$. Yet $X$ completely determines $Y$: $P(Y=1)=2/3$, while $P(Y=1\mid X=0)=0$. They are dependent.

**Repair:** correlation detects only the straight-line part of a relationship. Here the relationship is a U shape, whose falling and rising halves cancel.

### Exit Check (Production & Transfer)

Answer all four without looking back.

> [!question] 1. Explain the cause  
> Why does $E[X+Y]=E[X]+E[Y]$ need no information about how $X$ and $Y$ are linked, while $\mathrm{Var}(X+Y)$ does?

> [!check]- Answer & Why  
> Expectation is a weighted sum, and a sum can be regrouped into an $X$ part and a $Y$ part whatever the pairing. Variance squares the combined deviation first. Squaring $A+B$ creates the cross term $2AB$, whose average depends on which values of $X$ occur with which values of $Y$.

> [!question] 2. Transfer: averaging two noisy readings  
> Two thermometers have random errors $A$ and $B$, each with expectation 0 and variance 4. You report the average error $M=(A+B)/2$. Find $E[M]$, and find $\mathrm{Var}(M)$ when the correlation between the errors is $0$, $0.5$ and $1$. What does this tell you about combining two guesses?

> [!check]- Answer & Why  
> $E[M]=0$ by linearity.
>
> Multiplying a variable by a fixed number $c$ multiplies its deviations by $c$, so it multiplies variance by $c^2$. The covariance here is $\rho\times2\times2 = 4\rho$. Therefore
>
> $$
> \mathrm{Var}(M) = \tfrac14(4+4+8\rho) = 2+2\rho
> $$
>
> The three answers are **2, 3 and 4**. Averaging cuts the swing in half when the errors are uncorrelated, helps less when they tend to err together, and does nothing at $\rho=1$. This matters later for methods that combine several predictions.

> [!question] 3. Judge the claim  
> "The correlation between daily temperature and electricity use is 0, so temperature tells us nothing about electricity use." Is this valid?

> [!check]- Answer & Why  
> No. Use could be high on both cold days (heating) and hot days (cooling), and low in between. That U shape can give zero correlation while temperature still strongly affects use. Inspect the pairs, for example with a plot or a table of use within temperature ranges.

> [!question] 4. Produce it from scratch  
> Write `var_of_sum(x, y, p)` that computes $\mathrm{Var}(X+Y)$ using means, variances and covariance. Add one assert that would catch a forgotten covariance term.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np

def var_of_sum(x, y, p):
    mx, my = np.sum(p * x), np.sum(p * y)
    vx = np.sum(p * (x - mx) ** 2)
    vy = np.sum(p * (y - my) ** 2)
    cov = np.sum(p * (x - mx) * (y - my))
    return vx + vy + 2 * cov

x = np.array([-1, 1])
p = np.array([0.5, 0.5])
assert np.isclose(var_of_sum(x, -x, p), 0)
```
>
> With $Y=-X$ the total is always 0. A version without the covariance term returns 2, so the assert fails and exposes the mistake. A test using only unrelated variables could not catch it.

### Retention Anchors

**Core primitives**

| Quantity | Meaning | Formula | Shortcut |
| --- | --- | --- | --- |
| Expectation | centre | $\sum_k p_k x_k$ | none needed |
| Variance | swing | $E[(X-\mu_X)^2]$ | $E[X^2]-\mu_X^2$ |
| Covariance | swinging together | $E[(X-\mu_X)(Y-\mu_Y)]$ | $E[XY]-\mu_X\mu_Y$ |
| Correlation | unit-free straight-line link | $\mathrm{Cov}/(\sigma_X\sigma_Y)$ | none needed |

**Causal edges**

- Sums regroup, so expectations add.
- Squaring a total creates a cross term, so the variance of a sum includes $2\,\mathrm{Cov}$.
- Same-direction deviations push covariance up, and opposite-direction deviations push it down.
- $\mathrm{Var}(aX+b)=a^2\,\mathrm{Var}(X)$: shifting moves the centre only, while scaling stretches the swing.

**Boundary conditions**

- Linearity holds with or without independence, provided the expectations are finite.
- Variances add when $\mathrm{Cov}=0$. Independence guarantees this, but is not required for it.
- Independence implies zero covariance. Zero covariance does not imply independence.
- Correlation needs both standard deviations to be nonzero.
- Simulation gives values close to the exact ones, not identical to them.

**Link back to distributions:** for a Bernoulli variable (1 with probability $q$, otherwise 0), $E[X]=q$. Since $X^2=X$, the variance is $q-q^2=q(1-q)$. It is largest at $q=0.5$, where the outcome is hardest to call.
