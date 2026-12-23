## The Kink at Zero: Why L1 Gives Exact Zeros

### Advance Organizer

**Where you are.** Ridge regression added a penalty on squared weights to reduce variance. This unit changes the penalty from squares to absolute values, and that changes what kind of answer you get.

**Refreshers**

- **Derivative:** the local slope of a curve, found as the limit of a difference quotient.
- **Ridge:** adding a penalty on $w^2$ shrinks weights toward zero, with strength set by $\lambda$.

**The problem solved.** Suppose your model has many features and some barely help. You would like the fit to set their weights to **exactly** $0$, not merely to $0.003$. A weight of exactly zero means the model ignores that feature.

**Two terms used throughout**

- The **L1 penalty** is $\lambda$ times the sum of the absolute values of the weights, $\lambda\sum_j \lvert w_j\rvert$.
- The **lasso** is squared-error fitting with an L1 penalty.

> [!question] Entry Prediction  
> Two separate one-weight problems have best unpenalized weights $z=3$ and $z=0.5$. With $\lambda=1$ you minimise:
>
> - Ridge: $\tfrac12(w-z)^2+\tfrac{\lambda}{2}w^2$
> - Lasso: $\tfrac12(w-z)^2+\lambda\lvert w\rvert$
>
> Which of the four answers, if any, is exactly zero? Write down all four guesses.

> [!check]- Answer & Why  
> Ridge gives $1.5$ and $0.25$. Lasso gives $2$ and **exactly $0$**.
>
> Ridge divides each $z$ by $2$, and half of a nonzero number is still nonzero. Lasso moves each $z$ toward zero by $1$ and stops at zero if it gets there. The rest of this unit derives that rule.

### Concrete-to-Abstract Model

#### Step 1: Look at numbers first

Take $z=0.5$ and $\lambda=1$, and evaluate both losses at a few weights.

| $w$ | $-0.1$ | $0$ | $0.1$ | $0.25$ | $0.5$ |
| --- | --- | --- | --- | --- | --- |
| Lasso loss | 0.280 | **0.125** | 0.180 | 0.281 | 0.500 |
| Ridge loss | 0.185 | 0.125 | 0.085 | **0.063** | 0.125 |

The lasso loss rises when you leave zero in either direction. The ridge loss still falls when you move right from zero.

#### Step 2: Compare slopes at zero

Each total slope is the slope of the data-fit term plus the slope of the penalty. At $w=0$ the data-fit slope is $w-z=-0.5$.

|  | Penalty slope just left of 0 | Penalty slope just right of 0 | Total slope, left → right |
| --- | --- | --- | --- |
| Lasso, $\lvert w\rvert$ | $-1$ | $+1$ | $-1.5 \to +0.5$ |
| Ridge, $\tfrac12 w^2$ | $\approx 0$ | $\approx 0$ | $-0.5 \to -0.5$ |

For lasso, the slope jumps from downhill to uphill at zero, so zero is the bottom. That sharp corner in $\lvert w\rvert$ is called a **kink**.

For ridge, the penalty is flat at zero. It offers no resistance there, so any nonzero $z$ moves the weight off zero.

#### Step 3: Where $z$ comes from

Take one feature with no intercept, standardized so that its mean is $0$ and $\frac1n\sum_i x_i^2=1$. Expand the square and use linearity of sums:

$$
\frac{1}{2n}\sum_i (y_i-wx_i)^2=\frac{1}{2n}\sum_i y_i^2-w\underbrace{\frac1n\sum_i x_iy_i}_{z}+\frac12 w^2=\frac12(w-z)^2+\text{constant}
$$

The constant does not depend on $w$, so it cannot move the minimum. Therefore $z$ is the ordinary least-squares weight, and the lasso problem is:

$$
J(w)=\tfrac12(w-z)^2+\lambda\lvert w\rvert,\qquad \lambda\ge 0
$$

The $\tfrac12$ is there only to cancel the $2$ that appears when you differentiate.

#### Step 4: A slope idea that survives the kink

At $w=0$, the function $\lvert w\rvert$ has no derivative, because the difference quotient $\lvert h\rvert/h$ is $+1$ from the right and $-1$ from the left.

We can still ask which straight lines through the corner stay **on or below** the graph. For a convex function $f$, a number $g$ is a **subgradient** at $w_0$ if:

$$
f(w)\ge f(w_0)+g\,(w-w_0)\quad\text{for every }w
$$

- Where $f$ is differentiable, the only subgradient is the ordinary derivative.
- For $\lvert w\rvert$ at $0$, the condition is $\lvert w\rvert\ge gw$. This holds for every $w$ exactly when $-1\le g\le 1$. So there is a whole interval of subgradients.

**Minimum test:** $w_0$ minimises $f$ exactly when $0$ is a subgradient there. To see why, put $g=0$ into the definition. It becomes $f(w)\ge f(w_0)$ for every $w$, which is what "minimum" means.

#### Step 5: Solve by cases

$J$ is a sum of two convex functions, so it is convex, and any local minimum is global.

| Case | Condition for the minimum | Solution | Valid only when |
| --- | --- | --- | --- |
| $w>0$ | $w-z+\lambda=0$ | $w=z-\lambda$ | $z>\lambda$ |
| $w<0$ | $w-z-\lambda=0$ | $w=z+\lambda$ | $z<-\lambda$ |
| $w=0$ | $0$ lies in $[-z-\lambda,\,-z+\lambda]$ | $w=0$ | $-\lambda\le z\le\lambda$ |

The interval in the last row runs from the left slope of $J$ at zero to its right slope.

You can confirm the zero case directly. If $\lvert z\rvert\le\lambda$, then $zw\le\lambda\lvert w\rvert$, so:

$$
J(w)-J(0)=\tfrac12w^2+\lambda\lvert w\rvert-zw\ \ge\ \tfrac12 w^2\ \ge 0
$$

#### Step 6: The rule and its shape

This rule is called **soft-thresholding**:

$$
S(z,\lambda)=\operatorname{sign}(z)\,\max(\lvert z\rvert-\lambda,\;0)
$$

Here $\operatorname{sign}(z)$ is $+1$, $-1$ or $0$ according to the sign of $z$. "Threshold" means small inputs are cut to zero. "Soft" means the surviving inputs are also moved toward zero by $\lambda$, so the output has no jump.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 365" width="100%" style="max-width:480px" role="img">  
<title>How z maps to w with lambda equal to 1 (svg_diagram)</title>  
<rect x="170" y="15" width="80" height="320" fill="`#2563eb`" opacity="0.12" />  
<line x1="50" y1="175" x2="370" y2="175" stroke="currentColor" stroke-width="1" />  
<line x1="210" y1="15" x2="210" y2="335" stroke="currentColor" stroke-width="1" />  
<line x1="50" y1="335" x2="370" y2="15" stroke="`#888888`" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="50" y1="255" x2="370" y2="95" stroke="`#d97706`" stroke-width="2.5" />  
<polyline points="50,295 170,175 250,175 370,55" fill="none" stroke="`#2563eb`" stroke-width="3.5" />  
<text x="374" y="18" font-size="12" fill="currentColor">none</text>  
<text x="374" y="59" font-size="12" fill="`#2563eb`">lasso</text>  
<text x="374" y="99" font-size="12" fill="`#d97706`">ridge</text>  
<text x="160" y="168" font-size="12" fill="currentColor">−λ</text>  
<text x="244" y="192" font-size="12" fill="currentColor">+λ</text>  
<text x="376" y="179" font-size="12" fill="currentColor">z</text>  
<text x="216" y="24" font-size="12" fill="currentColor">w</text>  
<text x="210" y="357" font-size="12" text-anchor="middle" fill="currentColor">shaded: lasso gives w = 0 (svg_diagram)</text>  
</svg>

**Invariant to remember:** the weight is exactly zero whenever the data's pull at zero, $\lvert z\rvert$, is no stronger than $\lambda$. A tie also gives zero.

### Worked → Faded Practice + Misconception Repair

#### Worked example

Data: $x=[-1,-1,1,1]$, $y=[-4,-2,2,4]$, $\lambda=1$.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Check scaling | mean of $x$ is $0$; mean of $x^2$ is $1$ | The formula for $z$ assumes this |
| 2. Find $z$ | $\frac14(4+2+2+4)=3$ | This is the unpenalized weight |
| 3. Pick the case | $3>1$, so $w>0$ | The data's pull beats the penalty |
| 4. Solve | $w=3-1=2$ | Soft-threshold moves $z$ by $\lambda$ |
| 5. Verify | $J'(2)=2-3+1=0$ | $J$ is smooth away from zero |

Ridge on the same data gives $3/(1+1)=1.5$.

#### Faded example

> [!question] Complete steps 3 to 6  
> Data: $x=[-1,-1,1,1]$, $y=[3,2,-2,-3]$, $\lambda=1$.
>
> 1. Scaling is already checked.
> 2. $z=\frac14(-3-2-2-3)=-2.5$
> 3. Which case applies? ______
> 4. $w=$ ______
> 5. Verify with a slope: ______
> 6. What is the smallest $\lambda$ that makes $w=0$? ______

> [!check]- Answer & Why  
> 3. $z<-\lambda$ because $-2.5<-1$, so $w<0$.  
> 4. $w=z+\lambda=-1.5$. Moving toward zero means **adding** $\lambda$ to a negative number.  
> 5. $J'(-1.5)=-1.5-(-2.5)-1=0$. The penalty slope is $-1$ on the negative side.  
> 6. $\lambda=2.5=\lvert z\rvert$. At this value the zero interval just reaches $z$.

#### Misconception 1: "L1 and L2 shrink weights the same way"

With $\lambda=1$:

| $z$ | 4 | 2 | 1 | 0.5 |
| --- | --- | --- | --- | --- |
| Ridge, $z/(1+\lambda)$ | 2 | 1 | 0.5 | 0.25 |
| Lasso, $S(z,\lambda)$ | 3 | 1 | **0** | **0** |

Ridge removes a fixed **fraction** of each weight. Lasso removes a fixed **amount**, up to the whole weight. Lasso is not simply "stronger": at $z=4$, ridge shrinks more.

(This ridge formula uses the same $\frac{1}{2n}$ and standardized feature as above. Other scalings change what a given $\lambda$ means, not the proportional behaviour.)

#### Misconception 2: "The derivative of $\lvert w\rvert$ at zero is zero"

It does not exist. Two things make the mistake tempting:

- A central finite difference gives $(\lvert h\rvert-\lvert -h\rvert)/2h=0$. It averages the two sides and hides the kink.
- `np.sign(0)` returns `0`. That picks **one** subgradient from $[-1,1]$.

If the derivative really were $0$, then $J'(0)=-z$, and $w=0$ could be optimal only when $z=0$. The table in Step 1 shows zero is optimal at $z=0.5$.

#### Boundary: subgradient steps rarely give exact zeros

You might reuse gradient descent, $w\leftarrow w-\eta g$, with a subgradient $g$ in place of the gradient. Here $\eta$ is the learning rate. Run it and see:

```python
import numpy as np

def soft_threshold(z, lam):
    """Minimizer of 0.5*(w - z)**2 + lam*abs(w), for lam >= 0."""
    return np.sign(z) * np.maximum(np.abs(z) - lam, 0.0)

def subgradient_descent(z, lam, eta, steps, w=0.0):
    history = [w]
    for _ in range(steps):
        g = (w - z) + lam * np.sign(w)   # picks 0 for the penalty at w = 0
        w = w - eta * g
        history.append(w)
    return np.array(history)

hist = subgradient_descent(z=0.5, lam=1.0, eta=0.3, steps=1000)
print(hist[:6])                 # about 0, 0.15, -0.045, 0.4185, 0.143, -0.050
print(np.sum(hist[1:] == 0.0))  # 0
print(soft_threshold(0.5, 1.0))  # 0.0

# Self-check against brute-force search
grid = np.linspace(-5.0, 5.0, 100_001)
for z in [3.0, 0.5, -0.8, -2.5]:
    J = 0.5 * (grid - z) ** 2 + np.abs(grid)
    assert abs(grid[np.argmin(J)] - soft_threshold(z, 1.0)) < 1e-3
```

The run **starts at the correct answer and walks away**, then keeps hopping around zero. A smaller or decaying learning rate makes the hops smaller, but landing on exactly $0.0$ generally takes a numerical coincidence. Use the soft-threshold formula when you need exact zeros.

#### Boundary: when one formula per weight works

For several features, the lasso loss is $\frac{1}{2n}\lVert y-Xw\rVert^2+\lambda\sum_j\lvert w_j\rvert$. Suppose $\frac1nX^\top X=I$, meaning each column has mean square $1$ and different columns have zero dot product. Expanding the square then gives:

$$
\text{constant}+\sum_j\Big[\tfrac12(w_j-z_j)^2+\lambda\lvert w_j\rvert\Big],\qquad z=\tfrac1nX^\top y
$$

Each weight can be solved alone: $w_j=S(z_j,\lambda)$. If columns overlap (nonzero dot products), the weights affect one another and applying this formula once is generally **wrong**. The next unit handles that case.

### Exit Check (Production & Transfer)

Close the material above and answer on paper or in a notebook before opening each key.

> [!question] 1. Explain the cause  
> In three or four sentences, explain why $\lambda\lvert w\rvert$ can hold a weight at exactly zero but $\tfrac{\lambda}{2}w^2$ cannot when $z\ne0$. Use the word "slope".

> [!check]- Answer & Why  
> At zero, the data-fit term has slope $-z$. The L1 penalty has slope $-\lambda$ on the left and $+\lambda$ on the right, so if $\lvert z\rvert\le\lambda$ the total slope goes from non-positive to non-negative and zero is the minimum. The squared penalty has slope $\lambda w$, which is $0$ at zero. The total slope there is just $-z$, so for $z\ne0$ a small move in the direction of $z$ lowers the loss.
>
> A good answer compares the penalty slopes **near zero**. Saying only "L1 is stronger" misses the cause.

> [!question] 2. Transfer: a feature in different units  
> Let $x=[-2,-2,2,2]$, $y=[-1,-1,1,1]$, $\lambda=1.5$, with loss $\frac{1}{2n}\sum_i(y_i-wx_i)^2+\lambda\lvert w\rvert$.
>
> (a) This $x$ is not standardized. Derive the minimising $w$.  
> (b) Divide $x$ by $2$ and solve again.  
> (c) What does the comparison tell you?

> [!check]- Answer & Why  
> (a) Here $\frac1n\sum x_i^2=4$ and $\frac1n\sum x_iy_i=2$, so the loss is $2w^2-2w+1.5\lvert w\rvert$ plus a constant. At zero the slopes are $-3.5$ and $-0.5$, so the minimum is to the right. Solving $4w-2+1.5=0$ gives $w=0.125$.
>
> (b) Now $z=1\le1.5$, so $w=0$.
>
> (c) The information is the same, but the decision to keep the feature changed. A feature with larger numbers needs a smaller weight for the same predictions, so it pays less penalty. Standardize before using lasso, with the mean and standard deviation computed from training data only.

> [!question] 3. Produce and predict  
> (a) Features are standardized and uncorrelated, $z=[2.4,\,-0.3,\,0.9,\,-1.1,\,-0.9]$ and $\lambda=0.9$. Which weights are exactly zero, and what are the others?
>
> (b) Write `lasso_uncorrelated(X, y, lam)`, including a check of its assumption. Predict its output for `X = [[1,1],[1,-1],[-1,1],[-1,-1]]`, `y = [4,2,-1,-5]`, `lam = 2`.

> [!check]- Answer & Why  
> (a) $w=[1.5,\,0,\,0,\,-0.2,\,0]$. The second, third and fifth have $\lvert z_j\rvert\le0.9$, including two exact ties.
>
> (b)
>
> 
>
```python
def lasso_uncorrelated(X, y, lam):
    n = len(y)
    assert np.allclose(X.T @ X / n, np.eye(X.shape[1]))
    z = X.T @ y / n
    return soft_threshold(z, lam)

X = np.array([[1, 1], [1, -1], [-1, 1], [-1, -1]])
y = np.array([4, 2, -1, -5])
assert np.allclose(lasso_uncorrelated(X, y, 2.0), [1.0, 0.0])
```
>
> Here $z=[3,\,1.5]$. With $\lambda=2$, the first weight shrinks to $1$ and the second is cut to $0$. The assertion matters because solving each weight separately is justified only when $\frac1nX^\top X=I$.

### Retention Anchors

**Core primitives**

- **L1 penalty:** $\lambda\sum_j\lvert w_j\rvert$.
- **Subgradient:** the slope of a line that touches a convex function at a point and never rises above it. A minimum is where $0$ is one of them.
- **Soft-threshold:** $S(z,\lambda)=\operatorname{sign}(z)\max(\lvert z\rvert-\lambda,0)$.

**Causal edges**

- Kink in $\lvert w\rvert$ → a range of slopes at zero → a range of $z$ values all give $w=0$.
- Squared penalty is flat at zero → no resistance there → nonzero $z$ gives nonzero $w$.
- Larger $\lambda$ → wider zero range → more weights cut to zero.

**Boundary conditions**

- $S(z,\lambda)$ solves $\tfrac12(w-z)^2+\lambda\lvert w\rvert$. If the scaling differs, derive the cases again.
- One formula per weight requires $\frac1nX^\top X=I$.
- Plain subgradient steps rarely produce exact zeros.
- A zero weight describes this training sample, feature scaling and $\lambda$. It does not prove the feature is irrelevant in the world.
- Choose $\lambda$ by validation or cross-validation, and keep the test set for the final evaluation.
