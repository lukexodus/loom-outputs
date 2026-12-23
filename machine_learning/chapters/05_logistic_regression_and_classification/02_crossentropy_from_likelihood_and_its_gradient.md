## Cross-Entropy from Likelihood and Its Gradient

### Advance Organizer

**Goal.** Starting from a blank page, you will derive the loss that logistic regression minimizes, derive its gradient, check that gradient numerically and compute the loss without your program breaking.

**When this applies.** Each example has a label $y$ that is exactly 0 or 1 (spam or not, pass or fail), and your model outputs a probability $p$ that $y = 1$.

**Refreshers**

| Earlier idea | What you need from it |
| --- | --- |
| Chain rule, node by node | When values feed into each other in a chain, multiply the local derivatives along the path. |
| Partial derivatives and gradient checks | The gradient lists the slope of the loss for each weight, and nudging one weight at a time tests it. |
| Least squares as maximum likelihood | Choose a model for how the labels arise, then pick the weights that make the observed labels most probable. |
| Odds and the sigmoid | A score $z = w \cdot x$ becomes a probability $p = \sigma(z) = 1/(1+e^{-z})$, where $z$ is the log-odds. |

**Conventions used here.** $\ln$ is the natural logarithm, and the dataset loss is the **mean** over $n$ rows.

> [!question] Entry Prediction  
> Write down your guesses before reading on.
>
> 1. A row has true label $y=1$ but score $z=-6$, so the model is confidently wrong. You could penalize it with $(p-y)^2$ or with $-\ln p$. Will the two push on $z$ about equally hard?
> 2. A row has $y=1$ and $z=40$, so the model is confidently **right**. What does `y*np.log(p) + (1-y)*np.log(1-p)` return?

> [!check]- Answer & Why
>
> 1. No. The push from $-\ln p$ is about **200 times stronger**. Squared error passes through the flat tail of the sigmoid, which almost erases its slope.
> 2. It returns `nan` ("not a number"). The computer rounds $p$ to exactly 1, so `log(1-p)` is $-\infty$, and then $0 \times (-\infty)$ is undefined.
>
> Both results are explained below.

### Conceptual Why + Worked Example

#### Step 1: Score each label by its probability (Bernoulli likelihood)

Take three rows. Each input $x_i$ has a leading 1 for the intercept (its weight is $w_0$) and one feature. Use $w = (0, \ln 3)$, chosen so the probabilities are simple fractions.

| Row | $x_i$ | $y_i$ | $z_i = w\cdot x_i$ | $p_i = \sigma(z_i)$ | Probability given to what **actually happened** |
| --- | --- | --- | --- | --- | --- |
| 1 | $(1,-1)$ | 0 | $-\ln 3$ | $1/4$ | $1-p = 3/4$ |
| 2 | $(1,0)$ | 1 | $0$ | $1/2$ | $p = 1/2$ |
| 3 | $(1,1)$ | 0 | $\ln 3$ | $3/4$ | $1-p = 1/4$ |

The last column can be written as one formula, the **Bernoulli likelihood** of a single label:

$$
P(y_i \mid x_i, w) = p_i^{\,y_i}\,(1-p_i)^{1-y_i}
$$

The exponents act as a switch. If $y=1$, only $p$ survives, and if $y=0$, only $1-p$ survives, because anything to the power 0 equals 1.

**Assumption:** once the inputs are known, the labels are independent. Probabilities of independent events multiply, so the likelihood of the weights is

$$
\text{Likelihood}(w) = \tfrac34 \cdot \tfrac12 \cdot \tfrac14 = \tfrac{3}{32} \approx 0.0938
$$

#### Step 2: Turn it into a loss (cross-entropy)

We want a **large** likelihood, but we minimize losses. A product of many numbers below 1 also becomes too tiny for a computer to store. So we do three things:

1. Take the logarithm, which turns the product into a sum. Because $\ln$ always increases, the best $w$ stays the same.
2. Flip the sign, so that smaller is better.
3. Divide by $n$, so datasets of different sizes are on a comparable scale.

The result is the **negative log-likelihood**, also called **cross-entropy**:

$$
L(w) = -\frac1n\sum_{i=1}^{n}\Big[y_i\ln p_i + (1-y_i)\ln(1-p_i)\Big]
$$

For our rows the individual losses are $-\ln\frac34 = 0.288$, $-\ln\frac12 = 0.693$ and $-\ln\frac14 = 1.386$. Their mean is $L \approx 0.789$. Row 3, the most wrong one, contributes the most.

#### Why confident mistakes cost the most

Fix $y=1$ and vary the probability the model gave it.

| $p$ | Cross-entropy $-\ln p$ | Squared error $(1-p)^2$ |
| --- | --- | --- |
| 0.99 | 0.010 | 0.0001 |
| 0.5 | 0.693 | 0.25 |
| 0.1 | 2.303 | 0.81 |
| 0.01 | 4.605 | 0.980 |
| 0.000001 | 13.816 | 0.999998 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 260" width="100%" style="max-width:480px" role="img">  
<title>Loss against predicted probability when y = 1 (svg_diagram)</title>  
<line x1="50" y1="220" x2="360" y2="220" stroke="currentColor" />  
<line x1="50" y1="220" x2="50" y2="15" stroke="currentColor" />  
<polyline fill="none" stroke="`#d9480f`" stroke-width="2.5" points="53,36 56,64 65,100 80,128 110,156 140,172 200,192 260,206 320,216 350,220" />  
<polyline fill="none" stroke="`#1c7ed6`" stroke-width="2.5" stroke-dasharray="6 4" points="53,181 80,188 110,194 140,200 200,210 260,216 320,220 350,220" />  
<text x="70" y="45" font-size="12" fill="`#d9480f`">cross-entropy: keeps climbing</text>  
<text x="85" y="172" font-size="12" fill="`#1c7ed6`">squared error: never above 1</text>  
<text x="46" y="236" font-size="11" fill="currentColor">0</text>  
<text x="345" y="236" font-size="11" fill="currentColor">1</text>  
<text x="140" y="250" font-size="12" fill="currentColor">probability p given to the true label</text>  
<text x="30" y="224" font-size="11" fill="currentColor">0</text>  
<text x="30" y="184" font-size="11" fill="currentColor">1</text>  
<text x="30" y="24" font-size="11" fill="currentColor">5</text>  
</svg>

The reason comes from the likelihood. One row with $p = 0.000001$ multiplies the probability of the **whole dataset** by one millionth. The logarithm records that as a large penalty, which grows without limit as $p \to 0$.

#### Step 3: Derive the gradient

Follow one weight $w_j$ to one row's loss $\ell_i$.

```mermaid
flowchart LR
  W["weight w_j"] -->|"dz/dw_j = x_ij"| Z["score z_i = w · x_i"]
  Z -->|"dp/dz = p(1 − p)"| P["probability p_i = sigmoid(z_i)"]
  P -->|"dℓ/dp = (p − y) / (p(1 − p))"| L["row loss ℓ_i"]
  L -->|"average over all rows"| T["total loss L"]
```

**Link A, loss with respect to probability.** Differentiate the two log terms, then use a common denominator:

$$
\frac{\partial \ell}{\partial p} = -\frac{y}{p} + \frac{1-y}{1-p} = \frac{p-y}{p(1-p)}
$$

**Link B, probability with respect to score.** Apply the chain rule to $\sigma(z) = (1+e^{-z})^{-1}$:

$$
\frac{dp}{dz} = \frac{e^{-z}}{(1+e^{-z})^2} = \frac{1}{1+e^{-z}}\cdot\frac{e^{-z}}{1+e^{-z}} = p(1-p)
$$

**Link C, score with respect to weight.** Since $z = \sum_j w_j x_j$, the slope for $w_j$ is $x_j$.

**Multiply the links.** The $p(1-p)$ terms cancel:

$$
\frac{\partial \ell}{\partial w_j} = \frac{p-y}{p(1-p)}\cdot p(1-p)\cdot x_j = (p-y)\,x_j
$$

Each weight affects every row, so add the contributions and average. Stacking all weights gives the **gradient** in matrix form:

$$
\boxed{\nabla L = \frac1n X^T(p-y)}
$$

The shapes confirm it: $X^T$ is $d \times n$ and $(p-y)$ has length $n$, so the result has one entry for each of the $d$ weights. (Without the $1/n$ you get the gradient of the summed loss.)

#### Step 4: Compute it by hand

The errors are $p - y = (0.25,\ -0.5,\ 0.75)$.

- Intercept column $(1,1,1)$: $0.25 - 0.5 + 0.75 = 0.5$
- Feature column $(-1,0,1)$: $-0.25 + 0 + 0.75 = 0.5$

Dividing by 3 gives $\nabla L = (1/6,\ 1/6)$. One update $w \leftarrow w - \eta\nabla L$ with learning rate $\eta = 0.6$ gives $w = (-0.1,\ 0.999)$, and the loss falls from **0.789 to 0.757**.

#### Why not squared error on the sigmoid?

**Misconception 1:** "Squared error on sigmoid outputs is just as good." Its chain has the same links B and C, but link A is $2(p-y)$, so nothing cancels:

| At $y=1$, $z=-6$, $p \approx 0.00247$ | Squared error | Cross-entropy |
| --- | --- | --- |
| Loss | 0.995 | 6.002 |
| Slope with respect to $z$ | $2(p-y)\,p(1-p) \approx -0.0049$ | $p-y \approx -0.998$ |

With squared error, the leftover factor $p(1-p)$ is nearly zero exactly when the model is badly wrong, so gradient descent barely moves. Squared error came from assuming Gaussian noise, but a 0/1 label calls for a Bernoulli model.

| Model for the label | Negative log-likelihood gives | Gradient pattern (mean loss) |
| --- | --- | --- |
| Gaussian noise | Squared error | $\frac{2}{n}X^T(\hat y - y)$ for mean squared error |
| Bernoulli | Cross-entropy | $\frac1n X^T(p-y)$ |

#### Step 5: Compute the loss safely

**Misconception 2:** "`np.log(sigmoid(z))` is safe for any $z$." Computers usually store decimals as **float64**, which keeps about 16 significant digits and has a limited range.

| Score | What goes wrong in the direct formula |
| --- | --- |
| $z=-800$ | $e^{800}$ is too large to store (**overflow**), so $p$ becomes 0 and $\ln p = -\infty$. |
| $z=40$ | $1 + e^{-40}$ rounds to 1, so $p = 1$ and $\ln(1-p) = -\infty$. |

The fix is to simplify the algebra **before** the computer evaluates it:

$$
-\ln\sigma(z) = \ln(1+e^{-z}), \qquad -\ln(1-\sigma(z)) = \ln(1+e^{z})
$$

NumPy's `np.logaddexp(a, b)` computes $\ln(e^a+e^b)$ without forming huge numbers, by factoring out the larger term. For example, $\ln(1+e^{800}) = 800 + \ln(1+e^{-800}) \approx 800$. Since $e^0 = 1$, the two losses are `logaddexp(0, -z)` and `logaddexp(0, z)`.

Clipping $p$ into $[10^{-15},\,1-10^{-15}]$ is a weaker fix. It silently caps a row's loss near 34.5, so the loss no longer matches the gradient formula in extreme cases.

#### Step 6: Put it in code and check the gradient

A **central finite difference** estimates each slope as $\dfrac{L(w+he_j) - L(w-he_j)}{2h}$. Here $h$ is a tiny number, and $e_j$ is all zeros except a 1 in position $j$.

```python
import numpy as np

def sigmoid(z):
    return np.exp(-np.logaddexp(0.0, -z))        # stable 1 / (1 + e^-z)

def loss(w, X, y):
    z = X @ w                                    # shape (n,)
    return np.mean(y * np.logaddexp(0.0, -z)     # active when y = 1
                   + (1 - y) * np.logaddexp(0.0, z))  # active when y = 0

def grad(w, X, y):
    return X.T @ (sigmoid(X @ w) - y) / len(y)   # shape (d,)

def numeric_grad(w, X, y, h=1e-6):
    g = np.zeros_like(w)
    for j in range(len(w)):
        step = np.zeros_like(w)
        step[j] = h                              # nudge one weight only
        g[j] = (loss(w + step, X, y) - loss(w - step, X, y)) / (2 * h)
    return g

rng = np.random.default_rng(0)
X = np.column_stack([np.ones(20), rng.normal(size=(20, 2))])
y = rng.integers(0, 2, size=20).astype(float)
w = rng.normal(size=3)                           # avoid testing only at w = 0
assert np.allclose(grad(w, X, y), numeric_grad(w, X, y), rtol=1e-5, atol=1e-7)
```

The check is useful because `numeric_grad` uses only `loss`. It knows nothing about your calculus.

### Faded Example

> [!question] Fill the blanks  
> Use $w = (0, \ln 2)$ and the rows below. Row 1 is done for you.
>
| Row | $x_i$ | $y_i$ | $p_i$ | Probability of observed label | $p_i-y_i$ |
| --- | --- | --- | --- | --- | --- |
| 1 | $(1,2)$ | 1 | $0.8$ | $0.8$ | $-0.2$ |
| 2 | $(1,-1)$ | 1 | ____ | ____ | ____ |
| 3 | $(1,1)$ | 0 | ____ | ____ | ____ |
>
> (a) Compute the likelihood and the mean cross-entropy.
>
> (b) Compute $\nabla L$.
>
> (c) Complete the line for a function returning one loss per row: `return y * np.logaddexp(0, ____) + (1 - y) * np.logaddexp(0, ____)`
>
> (d) Which row contributes the larger loss, row 1 or row 3, and why?

> [!check]- Answer & Why  
> Row 2: $z=-\ln 2$, so $p = 1/3$. The observed label is 1, so its probability is $1/3$ and $p-y=-2/3$.
>
> Row 3: $z=\ln 2$, so $p = 2/3$. The observed label is 0, so its probability is $1/3$ and $p-y=2/3$.
>
> (a) Likelihood $= 0.8 \cdot \frac13 \cdot \frac13 = 4/45 \approx 0.0889$. The mean loss is $-\ln(4/45)/3 \approx 0.807$.
>
> (b) Intercept: $-0.2 - \frac23 + \frac23 = -0.2$. Feature: $2(-0.2) + (-1)(-\frac23) + (1)(\frac23) = \frac{14}{15}$. Divide by 3: $\nabla L = (-1/15,\ 14/45) \approx (-0.067,\ 0.311)$.
>
> (c) `-z`, then `z`. The first term is $-\ln p$ and the second is $-\ln(1-p)$.
>
> (d) Row 3. It gave the true label probability $1/3$, against $0.8$ for row 1. Loss depends on the probability of **what happened**, not on the size of $p$ alone.

### Boundary Conditions & Failure Modes

#### Linearly separable data: the weights never stop growing

Data is **linearly separable** when some $w$ gives every $y=1$ row $z>0$ and every $y=0$ row $z<0$.

Take two rows, $x=-1$ with $y=0$ and $x=+1$ with $y=1$, with no intercept and a single weight $k$. Then $L(k) = \ln(1+e^{-k})$ and $dL/dk = -\sigma(-k)$.

| $k$ | Loss | Slope |
| --- | --- | --- |
| 1 | 0.313 | $-0.269$ |
| 5 | 0.0067 | $-0.0067$ |
| 10 | 0.000045 | $-0.000045$ |
| 20 | 0.000000002 | $-0.000000002$ |

The slope is negative for every finite $k$, so gradient descent always increases $k$. The loss approaches 0 but never reaches it, so **no finite best weight exists**.

The same holds for any separating $w$: replacing it with $cw$, where $c>1$, keeps every row on its correct side, pushes each $p$ closer to its label and lowers the loss. A small gradient here does not mean you have found a minimum. It also does not mean probabilities near 0 or 1 can be trusted on new data. The next unit builds a classifier that has to deal with this.

#### Other ways the procedure breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Labels coded $-1/+1$ | These formulas assume 0/1, so the results are wrong. | Recode $-1$ as 0. |
| Repeated or linked rows | Independence fails, and multiplying probabilities overstates the evidence. | Question how the rows were collected. |
| Log-odds are not linear in $x$ | The derivation is valid, but the model fits poorly. | Consider a feature map. |
| Gradient check with a poor $h$ | A large $h$ is inaccurate, and a tiny $h$ is swamped by rounding. | Start near $h = 10^{-6}$ with float64. |

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and use a blank page.

> [!question] Problem 1: Full derivation and computation  
> Let $X$ have rows $(1,1)$ and $(1,3)$, with $y = (1, 0)$ and $w = (\ln 3, 0)$.
>
> (a) Starting from the Bernoulli likelihood, derive the mean cross-entropy and its gradient.
>
> (b) Compute the loss and gradient at this $w$.
>
> (c) Take one step with $\eta = 0.2$ and check whether the loss decreased.
>
> (d) Write stable `loss` and `grad` functions and a finite-difference assertion.

> [!check]- Answer & Why  
> (a) Multiply $p_i^{y_i}(1-p_i)^{1-y_i}$ over the rows (independence), take $\ln$, negate and divide by $n$. Then chain $\frac{p-y}{p(1-p)} \cdot p(1-p) \cdot x_j$ and add over rows, giving $\frac1n X^T(p-y)$.
>
> (b) Both rows have $p=0.75$. The loss is $\frac12(-\ln 0.75 - \ln 0.25) \approx 0.837$. The errors are $(-0.25,\ 0.75)$, so the gradient is $\frac12(0.5,\ 2.0) = (0.25,\ 1.0)$.
>
> (c) The new $w$ is $(\ln 3 - 0.05,\ -0.2) \approx (1.049,\ -0.2)$. The new loss is about $0.649$, so it decreased. The feature weight moved most because the badly wrong row has a large feature value, 3.
>
> (d) Compare with Step 6. Your loss should use `logaddexp` rather than `log(sigmoid(z))`. Your assertion should compare the formula against differences of the **loss**, at a nonzero $w$.

> [!question] Problem 2: Transfer to grouped counts  
> One setting was tried 40 times and succeeded 30 times. The model has only an intercept, so every trial has $p = \sigma(w)$.
>
> (a) Write the summed negative log-likelihood and derive its derivative with respect to $w$.
>
> (b) Find the best $p$ and $w$.
>
> (c) What changes if all 40 trials succeed?

> [!check]- Answer & Why  
> (a) The 30 successes each contribute $-\ln p$ and the 10 failures each contribute $-\ln(1-p)$:
>
> $$
> L = -30\ln p - 10\ln(1-p), \qquad \frac{dL}{dw} = 30(p-1) + 10p = 40p - 30
> $$
>
> This is "predicted successes minus observed successes", the same $p-y$ pattern added over trials.
>
> (b) Setting $40p - 30 = 0$ gives $p = 0.75$, so $w = \ln\frac{0.75}{0.25} = \ln 3$. The slope is negative below this point and positive above it, so it is a minimum.
>
> (c) The derivative becomes $40p - 40$, which is negative for every finite $w$ because $p<1$. So $w$ grows without bound. This is the separable-data failure in its smallest form.

### Retention Anchors

**Decision triggers**

- A 0/1 target with a predicted probability calls for Bernoulli likelihood, and so for cross-entropy.
- A logarithm of a sigmoid in your code calls for rewriting it with `logaddexp`.
- A new or edited gradient calls for a finite-difference check.

**Invariants**

- The loss is $-\ln$ of the probability given to what actually happened, averaged over rows.
- The gradient is $\frac1n X^T(p-y)$: inputs times errors.
- With finite scores, each row's loss is greater than 0 in exact arithmetic.

**Error traps**

| Trap | Symptom |
| --- | --- |
| Writing $y-p$ while still subtracting the gradient | The loss rises. |
| Mixing a summed loss with a mean gradient | The gradient check is off by a factor of $n$. |
| Using `log(sigmoid(z))` directly | You see `inf` or `nan`. |
| Using squared error on sigmoid outputs | Confidently wrong rows barely move. |
| Expecting finite best weights on separable data | The weights keep growing. |
