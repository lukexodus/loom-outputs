## Conditioning and Leak-Safe Feature Scaling

### Advance Organizer

**Where you are:** Chapter 3, on how gradient descent moves over a loss surface.

**What you need:**

- **Variance** is the average squared distance from the mean. Its square root, the **standard deviation** or "spread", has the same units as the data.
- **Test error** estimates performance on unseen data only if the test rows played no part in building the model.
- A **convex** loss has no false bottoms: every local minimum is a global one.

**The problem:** Convexity says that downhill is enough. It does not say that downhill is *fast*. Changing a feature from kilometres to metres can turn an easy problem into a very slow one. This unit explains why, fixes it, and keeps the fix from contaminating your test score.

---

> [!question] Entry Prediction  
> A model predicts delivery time from two inputs. After subtracting each input's average, the first takes values $\pm 1$ and the second $\pm 10$. Gradient descent uses one learning rate for both weights.
>
> Which weight is more likely to jump back and forth past its target, and which is more likely to creep? Write down your reason.

> [!check]- Answer & Why  
> The weight on the **$\pm 10$ input** jumps, and the weight on the **$\pm 1$ input** creeps.
>
> A small change in the second weight gets multiplied by 10 in every prediction, so the loss reacts sharply to it. A step size that barely moves the first weight can be too large for the second.

---

### Concrete-to-Abstract Model

#### 1. The grounded case

Four past deliveries, used as training data:

| Distance $x_1$ (km) | Stairs to the door $x_2$ | Time $y$ (min) |
| --- | --- | --- |
| 2 | 10 | 16 |
| 2 | 30 | 22 |
| 4 | 10 | 24 |
| 4 | 30 | 30 |

These times fit $y = 5 + 4x_1 + 0.3x_2$ exactly, so we know where gradient descent should end up.

First **centre** each input, which means subtracting its column mean (3 km and 20 stairs). The centred columns take values $\pm1$ and $\pm10$. Our model is now $\hat y = c + w_1x_1 + w_2x_2$ with centred $x$. The best values are $c = 23$ (the mean time), $w_1 = 4$ and $w_2 = 0.3$.

We use half the mean squared error. The ½ only cancels a 2 when we differentiate:

$$
L = \frac{1}{2n}\sum_{i=1}^{n}(\hat y_i - y_i)^2
$$

#### 2. How sharply does the loss bend?

**Curvature** is the second derivative of the loss: how quickly the slope changes as you move one weight. Differentiating $L$ twice with respect to $w_j$ gives

$$
h_j = \frac1n\sum_i x_{ij}^2
$$

For a centred column, this is exactly its **variance**. So $h_1 = 1$ and $h_2 = 100$.

The mixed second derivative $\frac1n\sum_i x_{i1}x_{i2}$ is zero here, so the two weights do not interfere. A **contour** is a line joining weight settings that have equal loss, like a height line on a map. Here the contours are ellipses 10 times longer in $w_1$ than in $w_2$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 430" width="100%" role="img">  
 <title>Contours and gradient descent paths before and after standardization (svg_diagram)</title>  
 <text x="20" y="20" font-size="14" fill="currentColor">(svg_diagram) Centred only: stretched valley, learning rate 0.018, first 30 steps</text>  
 <g fill="none" stroke="currentColor" stroke-opacity="0.35">  
 <ellipse cx="340" cy="92" rx="300" ry="30" />  
 <ellipse cx="340" cy="92" rx="210" ry="21" />  
 <ellipse cx="340" cy="92" rx="120" ry="12" />  
 </g>  
 <polyline fill="none" stroke="`#e8590c`" stroke-width="1.8" points="100.0,110.0 104.3,77.6 108.6,103.5 112.7,82.8 116.8,99.4 120.8,86.1 124.8,96.7 128.7,88.2 132.5,95.0 136.2,89.6 139.9,93.9 143.5,90.5 147.0,93.2 150.5,91.0 153.9,92.8 157.2,91.4 160.5,92.5 163.8,91.6 166.9,92.3 170.0,91.7 173.1,92.2 176.1,91.8 179.1,92.1 182.0,91.9 184.8,92.1 187.6,91.9 190.3,92.1 193.0,92.0 195.7,92.0 198.3,92.0 200.8,92.0" />  
 <circle cx="100" cy="110" r="4" fill="`#e8590c`" />  
 <circle cx="340" cy="92" r="4" fill="currentColor" />  
 <text x="60" y="135" font-size="13" fill="currentColor">start (0, 0)</text>  
 <text x="318" y="78" font-size="13" fill="currentColor">best (4, 0.3)</text>  
 <text x="440" y="140" font-size="13" fill="currentColor">horizontal: w1, vertical: w2</text>  
 <text x="20" y="175" font-size="14" fill="currentColor">Standardized (section 4): round valley, learning rate 1, one step (different drawing scale)</text>  
 <g fill="none" stroke="currentColor" stroke-opacity="0.35">  
 <circle cx="340" cy="300" r="100" />  
 <circle cx="340" cy="300" r="70" />  
 <circle cx="340" cy="300" r="40" />  
 </g>  
 <line x1="260" y1="360" x2="340" y2="300" stroke="`#1c7ed6`" stroke-width="2.5" />  
 <circle cx="260" cy="360" r="4" fill="`#1c7ed6`" />  
 <circle cx="340" cy="300" r="4" fill="currentColor" />  
 <text x="185" y="380" font-size="13" fill="currentColor">start (0, 0)</text>  
 <text x="350" y="297" font-size="13" fill="currentColor">best (4, 3)</text>  
</svg>

At the start, the distance left to travel is mostly in $w_1$ (4, against 0.3). Yet the downhill direction is $(4, 30)$, mostly in $w_2$. Steepest descent points *across* the valley more than *along* it.

#### 3. The invariant: each error shrinks by its own factor

Let $e_j = w_j - w_j^{*}$ be the error in weight $j$, where $w_j^*$ is the best value. In this non-interfering case:

1. The slope of the loss in that direction is $h_j e_j$.
2. The update rule gives $e_j^{\text{new}} = e_j - \eta h_j e_j$.
3. Therefore $e_j^{\text{new}} = (1 - \eta h_j)\,e_j$.

| Value of $\eta h_j$ | Factor $1-\eta h_j$ | What you see |
| --- | --- | --- |
| between 0 and 1 | between 0 and 1 | smooth approach (slow if near 0) |
| exactly 1 | 0 | arrives in one step |
| between 1 and 2 | between −1 and 0 | **zig-zag** that dies out |
| 2 or more | −1 or below | never converges |

The sharpest direction limits the learning rate: $\eta < 2/h_{\max}$. The flattest direction then crawls.

A loss surface is **ill-conditioned** when its largest curvature is far bigger than its smallest. The ratio $h_{\max}/h_{\min}$, called the **condition number**, measures this. Here it is $100$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: predicting the zig-zag

**Step 1. Find the limit.** $\eta < 2/100 = 0.02$. *Why:* the steep weight must not grow its error. Choose $\eta = 0.018$.

**Step 2. Find the factors.** For $w_1$: $1 - 0.018 = 0.982$. For $w_2$: $1 - 1.8 = -0.8$. *Why:* each error is multiplied by its factor on every step.

**Step 3. Trace from $(0,0)$,** keeping $c = 23$ (its slope there is already zero).

| Step | $e_1$ | $e_2$ | $w_1$ | $w_2$ (target 0.3) |
| --- | --- | --- | --- | --- |
| 0 | −4.000 | −0.300 | 0.000 | 0.000 |
| 1 | −3.928 | +0.240 | 0.072 | 0.540 |
| 2 | −3.857 | −0.192 | 0.143 | 0.108 |
| 3 | −3.788 | +0.154 | 0.212 | 0.454 |

**Step 4. Count the slow direction.** To cut $e_1$ to 1% we need $0.982^k \le 0.01$, so $k \ge \ln 0.01 / \ln 0.982 \approx 253.5$. That is **254 steps**, caused by the flat direction.

Stretched contours do not force a zig-zag. It also needs $\eta h_j > 1$ and a start that is off target in that steep direction.

> [!question] Faded Step 1  
> Two non-interfering weights have $h = (4, 64)$, and $\eta = 0.03$. Both errors start at $1$.  
> Find the two factors, the errors after two steps, and say which one zig-zags.

> [!check]- Answer & Why  
> Factors: $1 - 0.12 = 0.88$ and $1 - 1.92 = -0.92$.
>
> After two steps: $0.88^2 = 0.774$ and $(-0.92)^2 = 0.846$.
>
> The second zig-zags because its factor is negative: its error goes $1 \to -0.92 \to 0.846$. It is within the limit $2/64 = 0.03125$, but only just.

#### 4. Standardization: give every column spread 1

**Standardization** replaces each value by the number of spreads it sits above the mean:

$$
z_{ij} = \frac{x_{ij} - m_j}{s_j}
$$

Here $m_j$ is the column mean and $s_j$ its standard deviation. Each new column has mean 0 and variance 1, so $h_j = 1$.

#### Worked Example 2: standardize, fit, map back

**Step 1. Compute the statistics.** $m = (3, 20)$ and $s = (1, 10)$.

**Step 2. Transform.** The row $(4, 10)$ becomes $\left(\frac{4-3}{1}, \frac{10-20}{10}\right) = (1, -1)$.

**Step 3. Fit.** Write the model as $\hat y = c + v_1z_1 + v_2z_2$. The best values are $c = 23$, $v_1 = 4$, $v_2 = 3$. *Why $v_2 = 3$:* one spread is 10 stairs, and 10 stairs cost $10 \times 0.3 = 3$ minutes.

**Step 4. Map back.** Substitute the definition of $z$ and regroup:

$$
\hat y = c + \sum_j v_j\frac{x_j - m_j}{s_j} = \underbrace{\Big(c - \sum_j \frac{v_j m_j}{s_j}\Big)}_{b} + \sum_j \underbrace{\frac{v_j}{s_j}}_{w_j}x_j
$$

So $w_1 = 4/1 = 4$, $w_2 = 3/10 = 0.3$, and $b = 23 - 4(3) - 0.3(20) = 5$. We have recovered the original equation.

#### Run it yourself

This class follows the same pattern as your earlier `fit` and `predict` objects: `fit` stores numbers, and a later method uses them. Here that method is called `transform`.

```python
import numpy as np

class Standardizer:
    def fit(self, X):                      # training rows only
        self.mean = X.mean(axis=0)         # one mean per column
        std = X.std(axis=0)                # one spread per column (divides by n)
        self.scale = np.where(std == 0, 1.0, std)  # constant column: avoid 0/0
        return self

    def transform(self, X):                # reuses the stored numbers
        return (X - self.mean) / self.scale

def steps_to_fit(X, y, eta, tol=0.01, max_steps=100_000):
    A = np.column_stack([np.ones(len(X)), X])   # intercept column is not scaled
    w = np.zeros(A.shape[1])
    for step in range(max_steps):
        r = A @ w - y
        if 0.5 * np.mean(r ** 2) <= tol:
            return w, step
        w = w - eta * (A.T @ r) / len(y)
    return w, None                              # did not get there

X = np.array([[2, 10], [2, 30], [4, 10], [4, 30]], dtype=float)
y = np.array([16, 22, 24, 30], dtype=float)

scaler = Standardizer().fit(X)
Z = scaler.transform(X)

print(steps_to_fit(X, y, eta=0.0039)[1])                   # raw
print(steps_to_fit(X - X.mean(axis=0), y, eta=0.018)[1])   # centred only
theta, steps = steps_to_fit(Z, y, eta=1.0)                 # standardized
print(steps)

# Map back to original units
w = theta[1:] / scaler.scale
b = theta[0] - w @ scaler.mean
assert np.allclose(w, [4.0, 0.3])
assert np.isclose(b, 5.0)
assert np.allclose(b + X @ w, theta[0] + Z @ theta[1:])
```

| Inputs | Learning rate | Steps until $L \le 0.01$ |
| --- | --- | --- |
| Raw | 0.0039 (just under the divergence limit) | 7537 |
| Centred only | 0.018 | 282 |
| Standardized | 1 | 1 |

Raw columns are worse than centred ones because their large means make the intercept and weights interfere. The valley is then tilted as well as stretched.

**Boundary: the one-step result is special.** It happens because our two inputs have zero correlation. If two standardized inputs have correlation $r$, the curvature matrix (Hessian) is

$$
H = \begin{pmatrix}1 & r\\ r & 1\end{pmatrix}
$$

Its curvature along the unit direction $(1,1)/\sqrt2$ is $1+r$, and along $(1,-1)/\sqrt2$ it is $1-r$. With $r = 0.99$, the ratio is still $199$. **Standardization fixes mismatched units, not correlated inputs.**

> [!question] Faded Step 2  
> Training inputs are floor area (m²) with values $40, 60, 40, 60$ and building age (years) with values $1, 1, 5, 5$, paired row by row. A fit on standardized inputs gives $c = 300$, $v_1 = 50$, $v_2 = -8$ (price in thousands).
>
> 1. Find $m$ and $s$.
> 2. Predict the price for area 70, age 9.
> 3. Recover $w_1$, $w_2$ and $b$, then check your prediction with them.

> [!check]- Answer & Why
>
> 1. $m = (50, 3)$ and $s = (10, 2)$.
> 2. $z = (2, 3)$, so $\hat y = 300 + 100 - 24 = 376$. The new row uses the **training** $m$ and $s$, because the weights were learned on that scale.
> 3. $w_1 = 50/10 = 5$, $w_2 = -8/2 = -4$, and $b = 300 - 5(50) + 4(3) = 62$. Check: $62 + 350 - 36 = 376$.

#### Misconception 1: "Standardize the whole dataset, then split"

$m$ and $s$ are **learned from data**, just as weights are. If test rows help compute them, test information has reached your model. This is **leakage**. The rule is **statistics fitted on training data only**.


```mermaid
flowchart TD
    D[All rows] --> S{Split FIRST}
    S --> Tr[Training rows]
    S --> Te[Test rows]
    Tr --> F[Fit: compute mean and spread]
    F --> P[(Stored mean and spread)]
    Tr --> T1[Transform training rows]
    P --> T1
    Te --> T2[Transform test rows]
    P --> T2
    T1 --> M[Fit model]
    M --> Pr[Predict]
    T2 --> Pr
    Pr --> Sc[Test score]
    Te -. never feeds .-x F
```

**See it change a prediction.** Use 1-nearest-neighbour: copy the time of the closest training row. Keep just two training rows, A = $(2, 10)$ with 16 min and B = $(4, 30)$ with 30 min. The test rows are Q = $(2.5, 26)$ and a tower-block delivery R = $(3, 80)$.

| Statistics from | $m$ | $s$ | Squared distance Q→A | Squared distance Q→B | Prediction for Q |
| --- | --- | --- | --- | --- | --- |
| Training rows | (3, 20) | (1, 10) | 2.81 | **2.41** | 30 |
| All rows (leak) | (2.875, 36.5) | (0.74, 26.21) | **0.83** | 4.14 | 16 |

R's 80 stairs inflated the stair spread, so stairs suddenly counted for less. The prediction for Q now depends on **which other rows are in the test set**. A live system receiving Q alone could not know about R.

Suppose Q actually took 19 minutes (a made-up value). The leaked error is 3 and the honest error is 11, so the leaked version looks much better. In other cases leakage can move a score the other way. In both cases, the score does not measure the system you would deploy.

#### Misconception 2: "Scaling changes what least squares can represent"

Step 4 above turns any standardized model into an original-units model. In reverse, set $v_j = s_jw_j$ and $c = b + \sum_j w_jm_j$. Therefore both forms describe **exactly the same set of prediction functions**, for any $m_j$ and any non-zero $s_j$.

So for ordinary (unpenalized) least squares with an intercept and a single solution, solved exactly, predictions do not change. Only the weights' units change.

| Method | Can rescaling change predictions? | Why |
| --- | --- | --- |
| Exact least squares | No | weights absorb the change |
| Gradient descent stopped early | Yes | it follows a different path |
| Nearest neighbours | Yes | distances change |
| Models that charge extra for large weights (later chapter) | Yes | weight size depends on units |

A leak that happens not to change one model's predictions is still a broken procedure. Fit the statistics on training rows every time.

---

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Explain the causal chain  
> Why does a large difference in feature spreads make gradient descent slow? Why does standardizing help, and when might it not help enough?

> [!check]- Answer & Why  
> For centred inputs, curvature along each weight equals that input's variance. Unequal spreads therefore give unequal curvatures.
>
> One learning rate serves all weights and must stay below the limit set by the sharpest direction. In the flattest direction, $\eta h$ is then tiny, so the error shrinks by a factor close to 1.
>
> Standardizing makes each of those curvatures 1. It does not remove correlation, which can leave a long diagonal valley.

> [!question] 2. New numbers, from scratch  
> Two centred, uncorrelated inputs have spreads $0.5$ and $20$.
>
> 1. Find both curvatures and the learning-rate limit.
> 2. With $\eta = 0.004$, which weight zig-zags? How many steps cut the slower error to 1%?
> 3. After standardizing, with $\eta = 0.5$, how many steps cut each error to 1%?
> 4. Training means are $(2, 100)$, and the standardized fit gives $c = 50$, $v = (3, -10)$. Find the original-unit $w$ and $b$.

> [!check]- Answer & Why
>
> 1. $h = (0.25, 400)$, since curvature is spread **squared**. The limit is $2/400 = 0.005$.
> 2. The factors are $0.999$ and $-0.6$, so the second zig-zags. The first needs $\ln 0.01/\ln 0.999 \approx 4602.9$, so **4603 steps**.
> 3. Each factor is $0.5$, so **7 steps**.
> 4. $w_1 = 3/0.5 = 6$ and $w_2 = -10/20 = -0.5$. Then $b = 50 - 6(2) + 0.5(100) = 88$.

> [!question] 3. Audit and repair  
> A colleague writes:
>
> 
>
```python
Z = (X - X.mean(axis=0)) / X.std(axis=0)
Z_train, Z_test = Z[:80], Z[80:]
```
>
> Assume the first 80 rows are an appropriate training split.
>
> 1. Name the fault and write the fix using `Standardizer`.
> 2. Another colleague suggests standardizing the test rows with their own mean and spread. Is that right?
> 3. After the correct fix, must exact least-squares predictions change? Could nearest-neighbour predictions change?

> [!check]- Answer & Why
>
> 1. The statistics include test rows. Split first, then fit on training rows only:
>
> 
>
```python
X_train, X_test = X[:80], X[80:]
scaler = Standardizer().fit(X_train)
Z_train = scaler.transform(X_train)
Z_test = scaler.transform(X_test)
```
>
> 2. No. Training and test rows would be measured on different scales, so the same raw delivery could get two different codes. A single test row would have zero spread.
> 3. Exact least squares need not change, given an intercept and a single solution, because the weights absorb any shift and non-zero rescaling. Nearest neighbours can change, because the relative importance of features in the distance changes.

---

### Retention Anchors

**Core primitives**

- **Ill-conditioned surface:** curvatures differ greatly between directions.
- **Standardization:** $z = (x - m)/s$.
- **Training-only statistics:** `fit` on training rows, `transform` everything with the stored values.
- **Map back:** $w_j = v_j/s_j$ and $b = c - \sum_j w_jm_j$.

**Causal edges**

- Unequal spreads → unequal curvatures → the sharpest direction caps $\eta$ → the flattest direction crawls.
- $1 < \eta h < 2$ → the error flips sign each step → zig-zag.
- Test rows influence $m$ or $s$ → the test score no longer describes the deployable system.

**Boundary conditions**

- The simple factor $(1-\eta h_j)$ applies to squared error when the weights do not interfere.
- Standardization does not remove correlation.
- A constant column has $s = 0$ and needs special handling.
- Rescaling leaves exact, unpenalized least-squares predictions unchanged under the conditions above. It can change distance-based, penalized or early-stopped models.
