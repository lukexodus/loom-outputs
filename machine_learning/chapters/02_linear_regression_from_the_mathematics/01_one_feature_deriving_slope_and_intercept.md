## One Feature: Deriving Slope and Intercept

### Advance Organizer

**Goal.** Starting from a blank page, derive the straight line that best predicts one number from another, then verify it by hand and in code.

**The situation.** You have pairs of numbers $(x_i, y_i)$. The small $i$ says which pair you mean.

- $x$ is the **feature**, the input you know when you make a prediction.
- $y$ is the **target**, the number you want to predict.

The model is a line:

$$
\hat{y} = wx + b
$$

$\hat{y}$ (read "y-hat") is the prediction. $w$ is the **slope** and $b$ is the **intercept**, the prediction when $x = 0$. These two adjustable numbers are called **parameters**. To **fit** means to choose them from data. To **predict** means to use them.

**Three refreshers**

- **Chain rule, node by node:** along one path of calculations, multiply the local derivatives, and where several paths meet, add their contributions.
- **Partial derivatives and gradient checks:** a partial derivative changes one variable while holding the others fixed, and a central finite difference checks it numerically.
- **Loss and empirical risk:** the loss scores one prediction, the empirical risk is the average loss on your data, and under squared loss the best constant prediction is the mean of $y$.

**When this procedure applies:** one numeric feature, a numeric target, a pattern that is roughly straight, and squared error as your chosen loss.

> [!question] Entry Prediction  
> Your four data points are $(0,0)$, $(1,3)$, $(2,1)$ and $(3,4)$. A natural shortcut is to draw the line through the first and last points.
>
> Will that line have the smallest possible total of squared vertical misses? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** The line through $(0,0)$ and $(3,4)$ is $\hat{y} = \tfrac{4}{3}x$. Its misses are $0,\ \tfrac{5}{3},\ -\tfrac{5}{3},\ 0$, so the squared misses total $\tfrac{50}{9} \approx 5.56$.
>
> The line $\hat{y} = x + 0.5$ totals only $5.00$.
>
> **Why the shortcut fails:** it lets two points decide everything and gives the middle two no say. A good rule must use every point.

### Conceptual Why + Worked Example

#### Step 1: Measure one miss

The **residual** is the actual value minus the predicted value:

$$
r_i = y_i - \hat{y}_i = y_i - (wx_i + b)
$$

A positive residual means the point is above the line. A negative one means it is below.

For the point $(1,3)$ and the line $\hat{y} = x + 0.5$, the prediction is $1.5$, so the residual is $3 - 1.5 = +1.5$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 430" width="100%" style="max-width:460px" role="img">  
<title>Vertical residuals versus perpendicular distance (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.6">  
<line x1="40" y1="340" x2="340" y2="340" />  
<line x1="60" y1="360" x2="60" y2="20" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="127" y="357">1</text><text x="197" y="357">2</text><text x="267" y="357">3</text><text x="343" y="344">x</text>  
<text x="46" y="274">1</text><text x="46" y="204">2</text><text x="46" y="134">3</text><text x="46" y="64">4</text><text x="56" y="14">y</text>  
</g>  
<line x1="46" y1="319" x2="319" y2="46" stroke="`#3b82f6`" stroke-width="2.5" />  
<g stroke="`#ef4444`" stroke-width="2.5">  
<line x1="60" y1="340" x2="60" y2="305" />  
<line x1="130" y1="130" x2="130" y2="235" />  
<line x1="200" y1="270" x2="200" y2="165" />  
<line x1="270" y1="60" x2="270" y2="95" />  
</g>  
<line x1="130" y1="130" x2="182.5" y2="182.5" stroke="`#a855f7`" stroke-width="2" stroke-dasharray="5 4" />  
<g fill="currentColor">  
<circle cx="60" cy="340" r="5" /><circle cx="130" cy="130" r="5" /><circle cx="200" cy="270" r="5" /><circle cx="270" cy="60" r="5" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="68" y="328">−0.5</text><text x="96" y="205">+1.5</text><text x="207" y="232">−1.5</text><text x="234" y="68">+0.5</text>  
<text x="100" y="122">(1,3)</text><text x="208" y="284">(2,1)</text><text x="278" y="58">(3,4)</text>  
<text x="325" y="44">ŷ = x + 0.5</text>  
<line x1="40" y1="381" x2="70" y2="381" stroke="`#ef4444`" stroke-width="2.5" />  
<text x="78" y="385">vertical residual (this is what we measure)</text>  
<line x1="40" y1="401" x2="70" y2="401" stroke="`#a855f7`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="78" y="405">perpendicular distance (NOT used)</text>  
<text x="40" y="424">Residuals are straight up and down (svg_diagram)</text>  
</g>  
</svg>

#### Misconception 1: "The fit minimizes perpendicular distance to the points"

**It does not.** You are given $x$ and asked to predict $y$, so the error is in $y$ alone, measured straight up and down.

The two rules really do pick different lines. A tilted line's perpendicular distance is $|r| / \sqrt{1 + w^2}$. Compare our line with a steeper one on the same four points:

| Line | Total squared **vertical** | Total squared **perpendicular** |
| --- | --- | --- |
| $\hat{y} = x + 0.5$ | **5.00** (smaller) | 2.50 |
| $\hat{y} \approx 1.618x - 0.427$ | 6.91 | **1.91** (smaller) |

The steeper line wins on perpendicular distance and loses on prediction error. Least squares chooses the first.

#### Step 2: Turn the total miss into a function of $w$ and $b$

We square each residual so that positive and negative misses cannot cancel, then average:

$$
L(w,b) = \frac{1}{n}\sum_{i=1}^{n}\big(y_i - wx_i - b\big)^2
$$

This is **squared error as a function of the parameters**. Notice the change of viewpoint: the data are now **fixed numbers**, while $w$ and $b$ are the **variables**. Each choice of $(w,b)$ is one line with one score.

| $(w, b)$ | Residuals | $L$ |
| --- | --- | --- |
| $(0, 2)$, the mean-of-$y$ baseline | $-2,\ 1,\ -1,\ 2$ | $2.50$ |
| $(1, 0)$ | $0,\ 2,\ -1,\ 1$ | $1.50$ |
| $(4/3, 0)$ | $0,\ 5/3,\ -5/3,\ 0$ | $\approx 1.39$ |
| $(1, 0.5)$ | $-0.5,\ 1.5,\ -1.5,\ 0.5$ | $1.25$ |

Guessing can never prove that nothing lower exists. Calculus can locate the best pair directly.

#### Step 3: Differentiate, node by node

```mermaid
flowchart LR
    w["slope w"] -->|"local derivative: x_i"| p["prediction = w x_i + b"]
    b["intercept b"] -->|"local derivative: 1"| p
    p -->|"local derivative: -1"| r["residual r_i = y_i - prediction"]
    r -->|"local derivative: 2 r_i"| s["r_i squared"]
    s -->|"local derivative: 1/n, then add over i"| L["score L"]
```

Multiply along each path, then add over all the points:

$$
\frac{\partial L}{\partial w} = -\frac{2}{n}\sum x_i r_i \qquad\qquad \frac{\partial L}{\partial b} = -\frac{2}{n}\sum r_i
$$

**Concrete reading:** at $(w,b) = (0,0)$, each residual is just $y_i$. The two partials are $-8.5$ and $-4$. Both are negative, so raising either parameter a little lowers the score.

#### Step 4: Set both partials to zero and solve (four points)

At the bottom of a smooth score, neither parameter can be nudged to go downhill, so both slopes are zero. The constant $-\tfrac{2}{n}$ can be divided away:

$$
\sum r_i = 0 \qquad\text{and}\qquad \sum x_i r_i = 0
$$

For our data, $\sum x = 6$, $\sum y = 8$, $\sum x^2 = 14$ and $\sum xy = 17$.

| Line of work | Why |
| --- | --- |
| $8 - 6w - 4b = 0$ | This is $\sum r_i = 0$. |
| $17 - 14w - 6b = 0$ | This is $\sum x_i r_i = 0$. |
| $b = 2 - 1.5w$ | Isolate $b$ in the first equation. |
| $17 - 14w - 12 + 9w = 0$ | Substitute into the second, leaving one unknown. |
| $w = 1,\quad b = 0.5$ | Solve, then substitute back. |

#### Step 5: Repeat with letters

A **closed-form** solution is a formula you evaluate directly, with no guessing or repeated improvement. Let $\bar{x}$ and $\bar{y}$ be the averages of $x$ and $y$.

**Intercept.** Expand $\sum (y_i - wx_i - b) = 0$ to get $\sum y_i - w\sum x_i - nb = 0$. Divide by $n$:

$$
\boxed{b = \bar{y} - w\bar{x}}
$$

So the fitted line always passes through $(\bar{x}, \bar{y})$.

**Slope.** Substitute this $b$ into the second condition:

$$
\sum x_i\big[(y_i - \bar{y}) - w(x_i - \bar{x})\big] = 0
$$

Deviations from a mean add to zero. Therefore $\sum \bar{x}\,[\dots] = 0$, and we may replace the leading $x_i$ with $(x_i - \bar{x})$ without changing the sum. Then isolate $w$:

$$
\boxed{w = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}}
$$

This is the covariance of $x$ and $y$ divided by the variance of $x$. The averaging factors cancel.

**Spiral link:** if you force $w = 0$, the intercept condition gives $b = \bar{y}$. That is the best constant predictor you already know.

#### Step 6: Verify by hand

Here $\bar{x} = 1.5$ and $\bar{y} = 2$.

| $x$ | $y$ | $x-\bar{x}$ | $y-\bar{y}$ | product | $(x-\bar{x})^2$ | $r$ | $xr$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | −1.5 | −2 | 3 | 2.25 | −0.5 | 0 |
| 1 | 3 | −0.5 | 1 | −0.5 | 0.25 | 1.5 | 1.5 |
| 2 | 1 | 0.5 | −1 | −0.5 | 0.25 | −1.5 | −3 |
| 3 | 4 | 1.5 | 2 | 3 | 2.25 | 0.5 | 1.5 |
| **Sum** |  | 0 | 0 | **5** | **5** | **0** | **0** |

So $w = 5/5 = 1$ and $b = 2 - 1(1.5) = 0.5$. Both residual conditions hold.

#### Step 7: Why this is the minimum, not just a flat spot

Try nudging $w$ up by $0.1$. The residuals become $-0.5,\ 1.4,\ -1.7,\ 0.2$, and their squared total rises from $5.00$ to $5.14$.

Now nudge the fitted $w$ by any amount $u$ and $b$ by any amount $v$. Each residual becomes $r_i - (ux_i + v)$. Expand the square and average:

$$
L(w+u,\ b+v) = L(w,b) - \frac{2}{n}\Big(u\sum x_i r_i + v\sum r_i\Big) + \frac{1}{n}\sum (ux_i + v)^2
$$

The middle term is zero because of your two conditions. The last term is a sum of squares, so it is never negative. **No other line scores lower.** If at least two $x$ values differ, every nonzero nudge scores strictly higher, so the best line is unique.

#### Step 8: Verify in code

```python
import numpy as np

class OneFeatureLine:
    def fit(self, x, y):
        x = np.asarray(x, dtype=float)
        y = np.asarray(y, dtype=float)
        assert x.ndim == 1 and x.shape == y.shape, "need two equal-length 1-D arrays"
        assert x.size > 0 and x.max() > x.min(), "need at least two different x values"
        dx = x - x.mean()                       # one mean subtracted from every entry
        self.w = np.sum(dx * (y - y.mean())) / np.sum(dx ** 2)
        self.b = y.mean() - self.w * x.mean()
        return self

    def predict(self, x):
        return self.w * np.asarray(x, dtype=float) + self.b

def loss(w, b, x, y):
    return np.mean((y - (w * x + b)) ** 2)

x = np.array([0.0, 1.0, 2.0, 3.0])
y = np.array([0.0, 3.0, 1.0, 4.0])
model = OneFeatureLine().fit(x, y)
r = y - model.predict(x)

assert np.isclose(model.w, 1.0) and np.isclose(model.b, 0.5)
assert np.isclose(r.sum(), 0.0)
assert np.isclose(np.sum(x * r), 0.0)
assert np.isclose(loss(model.w, model.b, x, y), 1.25)

# Central finite-difference check of the derived partials at (0, 0)
h = 1e-5
num_dw = (loss(h, 0, x, y) - loss(-h, 0, x, y)) / (2 * h)
num_db = (loss(0, h, x, y) - loss(0, -h, x, y)) / (2 * h)
assert np.isclose(num_dw, -8.5) and np.isclose(num_db, -4.0)

print(model.w, model.b)
```

The expected output is `1.0 0.5`.

### Faded Example

Fit a line to $(1,1)$, $(3,2)$, $(5,6)$, $(7,7)$. Fill in blanks ① to ⑥ before opening the key.

**Derive**

1. $\dfrac{\partial L}{\partial b} = $ ①
2. Setting it to zero gives $b = $ ②

**Compute**, with $\bar{x} = 4$ and $\bar{y} = 4$:

| $x$ | $y$ | $x-\bar{x}$ | $y-\bar{y}$ | product | $(x-\bar{x})^2$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | −3 | −3 | 9 | 9 |
| 3 | 2 | −1 | −2 | 2 | 1 |
| 5 | 6 | ③ | ③ | ③ | ③ |
| 7 | 7 | ③ | ③ | ③ | ③ |

3. $w = $ ④
4. $b = $ ⑤
5. Residuals and the two checks: ⑥

> [!question] Complete blanks ① to ⑥  
> Write all six, including one sentence on what the two checks tell you.

> [!check]- Answer & Why  
> ① $-\frac{2}{n}\sum (y_i - wx_i - b)$. The inner derivative with respect to $b$ is $-1$.
>
> ② $\bar{y} - w\bar{x}$. The residuals must balance to zero.
>
> ③ Row 3: $1,\ 2,\ 2,\ 1$. Row 4: $3,\ 3,\ 9,\ 9$.
>
> ④ $w = 22/20 = 1.1$
>
> ⑤ $b = 4 - 1.1(4) = -0.4$
>
> ⑥ Residuals are $0.3,\ -0.9,\ 0.9,\ -0.3$. Their sum is $0$, and $\sum xr = 0.3 - 2.7 + 4.5 - 2.1 = 0$.
>
> **What the checks mean:** the first says no shift up or down can improve the line. Together with the second, it says no change of tilt can improve it either.

### Boundary Conditions & Failure Modes

#### All $x$ values are equal

With data at $x = 2, 2, 2$, every $(x_i - \bar{x})$ is zero and the slope formula divides by zero. Any line through $(2, \bar{y})$ ties for best. The data contain no information about how $y$ changes with $x$.

#### The relationship is curved

Take $x = -2,-1,0,1,2$ with $y = x^2 = 4,1,0,1,4$.

The formulas give $w = 0$ and $b = 2$: a flat line, even though $x$ determines $y$ exactly. The residuals are $2,-1,-2,-1,2$, positive at both ends and negative in the middle.

Both residual conditions still hold. **Passing those checks confirms the arithmetic, not that a line is a sensible model.**

#### One point drags the line

An **outlier** is a point far from the pattern of the others. In the four-point example, change only the last $y$ from $4$ to $14$:

| Data | $w$ | $b$ |
| --- | --- | --- |
| Original | 1 | 0.5 |
| Last $y = 14$ | 4 | −1.5 |

Squaring makes large misses very costly: a miss of 10 costs 100 times as much as a miss of 1. The line tilts heavily to reduce it. Points whose $x$ is far from $\bar{x}$ have the most pull on the slope.

#### Misconception 2: "A non-zero slope shows that $x$ causes $y$"

Consider made-up records from four days:

| Ice creams sold $x$ | 10 | 20 | 30 | 40 |
| --- | --- | --- | --- | --- |
| Sunburn cases $y$ | 1 | 3 | 4 | 6 |

The slope is $80/500 = 0.16$. Ice cream does not burn skin. Hot, sunny weather could plausibly raise both.

Swap the roles and predict sales from sunburns, and the slope is $80/13 \approx 6.15$, also non-zero. The formula cannot tell which direction causation runs, or whether there is any. **A slope describes how predictions change across the data. It does not say what happens if you intervene and change $x$.**

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and start from a blank page.

> [!question] Exit 1: Full derivation  
> For the points $(0,5)$, $(2,4)$, $(4,2)$, $(6,1)$:
>
> 1. Write $L(w,b)$.
> 2. Derive both partial derivatives and set them to zero.
> 3. Solve for $w$ and $b$.
> 4. Verify both residual conditions by hand.
> 5. Write a function `fit_line(x, y)` with at least two asserts that check its result.

> [!check]- Answer & Why  
> $L = \frac14\sum (y_i - wx_i - b)^2$, with partials $-\frac{2}{4}\sum x_i r_i$ and $-\frac{2}{4}\sum r_i$.
>
> $\bar{x} = 3$, $\bar{y} = 3$, $w = -14/20 = -0.7$ and $b = 3 - (-0.7)(3) = 5.1$.
>
> Residuals are $-0.1,\ 0.3,\ -0.3,\ 0.1$. Then $\sum r = 0$ and $\sum xr = 0 + 0.6 - 1.2 + 0.6 = 0$.
>
> 
>
```python
import numpy as np

def fit_line(x, y):
    assert x.shape == y.shape and x.max() > x.min()
    dx = x - x.mean()
    w = np.sum(dx * (y - y.mean())) / np.sum(dx ** 2)
    return w, y.mean() - w * x.mean()

x = np.array([0.0, 2.0, 4.0, 6.0])
y = np.array([5.0, 4.0, 2.0, 1.0])
w, b = fit_line(x, y)
r = y - (w * x + b)
assert np.isclose(r.sum(), 0.0)
assert np.isclose(np.sum(x * r), 0.0)
assert np.isclose(w, -0.7) and np.isclose(b, 5.1)
```
>
> **Why the slope is negative:** above-average $x$ goes with below-average $y$, so the products are negative.

> [!question] Exit 2: Transfer to a new model  
> A cost is known to be zero when usage is zero, so you use $\hat{y} = wx$ with no intercept. Derive the best $w$ under squared error. Apply it to $(1,3)$, $(2,4)$, $(3,5)$. Must the residuals add to zero?

> [!check]- Answer & Why  
> $L(w) = \frac1n\sum (y_i - wx_i)^2$, so $\frac{dL}{dw} = -\frac2n\sum x_i(y_i - wx_i) = 0$. This gives
>
> $$
> w = \frac{\sum x_i y_i}{\sum x_i^2} = \frac{26}{14} = \frac{13}{7}
> $$
>
> The second derivative is $\frac2n\sum x_i^2 > 0$, so this is a minimum.
>
> Residuals are $\frac87,\ \frac27,\ -\frac47$, which add to $\frac67$, **not zero**. The condition $\sum r = 0$ came from differentiating with respect to $b$, and there is no $b$ here. Only $\sum x r = 0$ remains.
>
> Do not reuse the two-parameter formula on a different model. Derive again.

> [!question] Exit 3: Judge a claim  
> Across a set of towns, the fitted slope of $y$ = fires per year on $x$ = number of fire trucks is $+2.1$. Someone says: "Trucks cause fires. Also, this line is the closest one to the points in every direction." Correct both statements.

> [!check]- Answer & Why  
> **Causation:** the slope shows only that towns with more trucks tend to have more fires. Town size is a plausible common driver, and past fire frequency may also lead towns to buy more trucks. The slope alone cannot separate these explanations or predict the effect of removing a truck.
>
> **Closeness:** the line minimizes total squared **vertical** misses in $y$. It does not generally minimize perpendicular distances.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| One numeric feature, roughly straight pattern, squared loss | Use the closed-form slope and intercept. |
| A changed model or loss | Derive again from the score. |
| All $x$ equal | Stop, because no unique slope exists. |
| A bend in the points | Reject the straight-line description. |
| One point far from the rest | Check whether it is an error, and compare fits with and without it. |

**Invariants for a fitted line with an intercept**

- $\sum r_i = 0$
- $\sum x_i r_i = 0$
- The line passes through $(\bar{x}, \bar{y})$.

**Derivation from memory:** residual → square and average → two partials → set to zero → solve $b$, then $w$.

**Error traps**

- Residual means actual minus predicted.
- The slope's denominator is $\sum (x_i - \bar{x})^2$, built from $x$ only.
- Distance is measured vertically, not perpendicularly.
- A slope is not evidence of cause on its own.
- A small error on the data used to fit does not show how well the line predicts unseen data. Judge that on a held-out test set.
