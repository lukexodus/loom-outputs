## Convexity: When Downhill Is Enough

### Advance Organizer

In the last unit you walked downhill with the update rule $w \leftarrow w - \eta \nabla L$. It stops changing where the slope is zero. This unit asks: **when you stop, have you found the best weights, or only the best ones nearby?**

| Already known | This unit adds | Why it matters |
| --- | --- | --- |
| Gradient descent follows the local slope | A property of the whole surface that makes local information trustworthy | Tells you whether the starting point can change your answer |
| Normal equations solve squared error | A proof that squared error has that property | Explains why a flat slope there means "optimal" |
| Dependent columns give non-unique answers | What that looks like on the loss surface | Two correct programs can return different weights |

Three short refreshers:

- A **counterexample** is one case that satisfies the assumptions but breaks the claim, and one is enough to disprove it.
- The **normal equations** $X^\top Xw = X^\top y$ are what you get by setting the gradient of squared error to zero.
- The **update rule** moves the weights a small step, sized by the learning rate $\eta$, against the gradient.

> [!question] Entry Prediction  
> Let $f(w) = 3w^4 + 4w^3 - 12w^2$. You run gradient descent with a small learning rate, once from $w=2$ and once from $w=-3$.
>
> 1. Do both runs end at the same place?
> 2. Suppose a different loss never curves downward anywhere. Must it have exactly one best weight?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **No.** The run from $2$ settles near $w=1$, and the run from $-3$ settles near $w=-2$. Each follows only the slope under its feet.
> 2. **No.** "Never curves downward" allows perfectly flat directions, where many weights tie. It even allows having no best weight at all.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete trace

The slope is $f'(w) = 12w^3 + 12w^2 - 24w = 12w(w+2)(w-1)$. Use $\eta = 0.01$. The first step from $w=2$ is $2 - 0.01 \times 96 = 1.04$.

| Step | Run A: $w$ | slope | $f(w)$ | Run B: $w$ | slope | $f(w)$ |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 2.000 | 96.00 | 32.00 | −3.000 | −144.00 | 27.00 |
| 1 | 1.040 | 1.52 | −4.97 | −1.560 | 21.09 | −26.62 |
| 2 | 1.025 | 0.92 | −4.99 | −1.771 | 13.49 | −30.34 |
| limit | **1** | 0 | **−5** | **−2** | 0 | **−32** |

Both runs did their job, and both found a flat spot. Run A's answer is much worse.

- A **global minimum** is a point $w^*$ with $f(w^*) \le f(w)$ for **every** $w$. Here that is $w=-2$.
- A **local minimum** is a point $w^*$ with $f(w^*) \le f(w)$ for every $w$ **within some small distance** of it. Here $w=1$ is a local minimum that is not global.

Every global minimum is also local. The reverse can fail.

#### Step 2: The chord picture

A **chord** is the straight line segment joining two points on a graph. Join the points at $w=-2$ and $w=1$.

**Figure 1: A chord that fails (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" role="img">  
<title>Chord test on a non-convex curve (svg_diagram)</title>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="49.6,157.5 68.8,214.2 92.7,252.4 116.7,263.2 140.6,255 164.6,235.2 188.5,209.7 212.5,183.5 236.5,160.4 260.4,142.9 284.4,132.4 308.3,129 332.3,131.9 356.2,138.7 380.2,146.3 404.2,150 428.1,144.2 452.1,121.9 476,75.2 490.4,31.7" />  
<line x1="116.7" y1="263.2" x2="404.2" y2="150" stroke="`#d9534f`" stroke-width="2" />  
<line x1="260.4" y1="206.6" x2="260.4" y2="142.9" stroke="`#d9534f`" stroke-width="1.5" stroke-dasharray="4 4" />  
<circle cx="116.7" cy="263.2" r="4" fill="`#d9534f`" />  
<circle cx="404.2" cy="150" r="4" fill="`#d9534f`" />  
<circle cx="260.4" cy="206.6" r="4" fill="`#d9534f`" />  
<circle cx="260.4" cy="142.9" r="4" fill="currentColor" />  
<text x="116.7" y="286" font-size="13" text-anchor="middle" fill="currentColor">global min (−2, −32)</text>  
<text x="404.2" y="172" font-size="13" text-anchor="middle" fill="currentColor">local min (1, −5)</text>  
<text x="260.4" y="108" font-size="13" text-anchor="middle" fill="currentColor">graph: −3.31</text>  
<text x="272" y="224" font-size="13" fill="currentColor">chord: −18.5</text>  
</svg>

At the halfway point $w=-0.5$, the graph ($-3.31$) is **above** the chord ($-18.5$). The curve bulges up between two dips.

Now try the same test on $g(w)=w^2$, using the chord from $u=-1$ to $v=3$. The number $t$, between 0 and 1, says how far along you are from $u$ to $v$.

| $t$ | point $(1-t)u + tv$ | chord height | graph height | chord − graph |
| --- | --- | --- | --- | --- |
| 0 | −1 | 1 | 1 | 0 |
| 0.25 | 0 | 3 | 0 | 3 |
| 0.5 | 1 | 5 | 1 | 4 |
| 0.75 | 2 | 7 | 4 | 3 |
| 1 | 3 | 9 | 9 | 0 |

The graph never rises above the chord.

#### Step 3: The abstract rule

A function $f$ is **convex** if, for every pair of inputs $u, v$ and every $t \in [0,1]$:

$$
f\big((1-t)u + tv\big) \le (1-t)f(u) + tf(v)
$$

In words: **the graph never goes above any of its chords.** In this unit, inputs can be any weight vector.

Notice the asymmetry. **One** bad chord disproves convexity. A thousand good chords do not prove it, so a proof needs algebra.

### First-Principles Mechanism & Misconceptions

#### Why convexity makes local mean global

Assume $f$ is convex and $w^*$ is a local minimum. Suppose some far-off $v$ were lower: $f(v) < f(w^*)$.

1. Convexity says $f((1-t)w^* + tv) \le (1-t)f(w^*) + tf(v)$.
2. Since $f(v) < f(w^*)$, the right side is **less than** $f(w^*)$ for every $t>0$.
3. A tiny $t$ gives a point very close to $w^*$.
4. So there are points right next to $w^*$ that are lower, which contradicts "local minimum".

Therefore no such $v$ exists. **In a convex function, every local minimum is global.** A far-away better point would pull the nearby ground downhill toward it.

#### Curvature: a test you can calculate

In one dimension, if the second derivative exists and is continuous, $f$ is convex exactly when $f''(w) \ge 0$ **everywhere**. For our bumpy function, $f''(w) = 36w^2 + 24w - 24$, so $f''(0) = -24 < 0$. It is not convex.

Note that $f''(-2) = 72 > 0$. Curving upward at one point says nothing about the rest.

With several weights there are several second derivatives. The **Hessian** $H$ is the table that holds them:

$$
H_{jk} = \frac{\partial^2 f}{\partial w_j \, \partial w_k}
$$

This means: differentiate with respect to $w_k$, then differentiate the result with respect to $w_j$.

To find the curvature in one direction $a$, walk along the line $w + sa$ and set $g(s) = f(w+sa)$. Applying the chain rule twice, and adding the contributions across all paths, gives

$$
g''(0) = \sum_j \sum_k a_j H_{jk} a_k = a^\top H a
$$

A chord always lies on a straight line. So $f$ is convex exactly when every line slice is convex:

$$
a^\top H a \ge 0 \quad \text{for every point } w \text{ and every direction } a
$$

This is **non-negative curvature**. It assumes the second partial derivatives exist and are continuous.

#### Worked example: squared error never curves downward

Let $L(w) = \lVert Xw - y \rVert^2$, and write the residuals as $r = Xw - y$.

| Step | Result | Why this step |
| --- | --- | --- |
| 1. First derivative | $\dfrac{\partial L}{\partial w_j} = 2\sum_i r_i X_{ij}$ | Chain rule on each $r_i^2$ |
| 2. Second derivative | $H_{jk} = 2\sum_i X_{ij}X_{ik}$ | $r_i$ changes by $X_{ik}$ per unit of $w_k$ |
| 3. Matrix form | $H = 2X^\top X$ | That sum is an entry of $X^\top X$ |
| 4. Test a direction | $a^\top H a = 2a^\top X^\top X a$ | Substitute $H$ |
| 5. Regroup | $= 2(Xa)^\top (Xa)$ | $(Xa)^\top = a^\top X^\top$ |
| 6. Conclude | $= 2\lVert Xa \rVert^2 \ge 0$ | A squared length cannot be negative |

So squared error is convex for **any** data $X$ and $y$. Dividing by the number of rows $n$ changes nothing, because $1/n$ is positive.

You can also see this without derivatives. Move from $w$ by any step $a$:

$$
L(w+a) = \lVert r + Xa \rVert^2 = L(w) + \nabla L(w)^\top a + \lVert Xa \rVert^2
$$

If $\nabla L(w^*) = 0$, the middle term vanishes, so $L(w^*+a) = L(w^*) + \lVert Xa\rVert^2 \ge L(w^*)$. **Any solution of the normal equations is a global minimum.**

#### Faded example

> [!question] Fill the blanks  
> One weight, no intercept, two data points $(x,y) = (1,2)$ and $(3,5)$, so $L(w) = (w-2)^2 + (3w-5)^2$.
>
> 1. $L'(w) = 2(w-2) + 6(3w-5) =$ ____
> 2. $L''(w) =$ ____
> 3. $\lVert Xa \rVert^2 =$ ____
> 4. Convex? ____ The minimizer is $w^* =$ ____. Is it unique? ____

> [!check]- Answer & Why
>
> 1. $20w - 34$
> 2. $20$
> 3. $a^2(1^2+3^2) = 10a^2$, and $2 \times 10a^2 = 20a^2$ matches $a^\top H a$.
> 4. Yes, it is convex. $w^* = 1.7$, and it is unique because $\lVert Xa\rVert^2 > 0$ for every $a \ne 0$. Every step away from $w^*$ strictly raises the loss.

#### Misconception 1: "Gradient descent always finds the global minimum"

> [!question] Predict  
> For $f(w)=e^w$, we have $f''(w)=e^w>0$, so it is convex. Where does gradient descent end up?

> [!check]- Answer & Why  
> Nowhere. The slope $e^w$ is always positive, so $w$ keeps moving left. The loss approaches 0 but no $w$ ever reaches it. This convex function has **no minimizer**.

**Refute.** The claim fails in three separate ways:

- A non-convex loss can trap the run, as Run A showed.
- A learning rate that is too large can make the run diverge, even on a convex bowl.
- A convex function may have no minimum to find.

**Repair.** For a convex, differentiable loss, **if** a point has zero gradient, it is a global minimum. Getting there still needs a suitable learning rate. Squared error always has at least one minimizer, because projecting $y$ onto the column space of $X$ is always possible.

#### Misconception 2: "A convex loss has exactly one solution"

> [!question] Predict  
> Here the second column is twice the first:
>
> $$
> X = \begin{bmatrix}1&2\\2&4\\3&6\end{bmatrix}, \quad y = \begin{bmatrix}5\\10\\15\end{bmatrix}
> $$
>
> How many weight vectors give zero loss?

> [!check]- Answer & Why  
> Infinitely many. Each prediction is $x w_1 + 2x w_2 = x(w_1+2w_2)$, so every pair with $w_1 + 2w_2 = 5$ fits exactly: $(5,0)$, $(1,2)$, $(3,1)$, $(-1,3)$.

**Refute.** Take $a = (2,-1)$. Then $Xa = 0$, so $L(w + sa) = L(w)$ for every $s$. The surface has a **flat valley**: a whole line of equally good weights.

**Repair.** Convexity says that no minimum is worse than another. It does **not** say there is only one.

- If $Xa \ne 0$ for every $a \ne 0$ (independent columns), the loss bends strictly upward in every direction and the minimizer is unique.
- If $Xa = 0$ for some $a \ne 0$ (dependent, or **collinear**, columns), there are infinitely many minimizers.

#### Run it

```python
import numpy as np

def chord_gap(f, u, v, t):
    """Chord height minus graph height. Negative: graph is above the chord."""
    chord = (1 - t) * f(u) + t * f(v)
    return chord - f((1 - t) * u + t * v)

def bumpy(w):
    return 3*w**4 + 4*w**3 - 12*w**2

assert chord_gap(bumpy, -2.0, 1.0, 0.5) < 0   # one bad chord: not convex

X = np.array([[1., 2.], [2., 4.], [3., 6.]])
y = np.array([5., 10., 15.])

def loss(w):
    r = X @ w - y
    return r @ r

# For squared error the gap is exactly t(1-t) * ||X(u-v)||^2
rng = np.random.default_rng(0)
for _ in range(1000):
    u, v = rng.normal(size=2), rng.normal(size=2)
    t = rng.uniform()
    expected = t * (1 - t) * np.sum((X @ (u - v))**2)
    assert np.isclose(chord_gap(loss, u, v, t), expected)

def descend(w0, eta=0.005, steps=100):
    w = np.array(w0, dtype=float)
    for _ in range(steps):
        w = w - eta * 2 * X.T @ (X @ w - y)
    return w

a, b = descend([0, 0]), descend([4, 3])
assert np.allclose(a, [1, 2])
assert np.allclose(b, [3, 1])
assert np.isclose(loss(a), 0) and np.isclose(loss(b), 0)
print(a, b)
```

The two starts give **different weights with the same loss**. Every gradient here is a multiple of $(1,2)$, so no step ever changes $2w_1 - w_2$. The starting point decides where in the valley you land.

The random loop is only a check on the code. The proof is the algebra: the gap $t(1-t)\lVert X(u-v)\rVert^2$ can never be negative.

#### What a convexity result lets you conclude

```mermaid
flowchart TD
    A["Is the loss convex?"] -->|No| B["A flat spot may not be the best one"]
    A -->|Yes| C["Every local minimum is global"]
    C --> D["Does a minimizer exist?"]
    D -->|No| E["Descent never arrives"]
    D -->|Yes| F["Is there a flat direction through it?"]
    F -->|No| G["One best weight vector"]
    F -->|Yes| H["Many best weight vectors"]
```

### Contrasting Cases

| Loss | Convex? | Minimizers | What it teaches |
| --- | --- | --- | --- |
| $w^2$ | Yes | Only $0$ | The plain bowl |
| $w^4$ | Yes | Only $0$ | Curvature is 0 at one point, yet the answer is unique |
| $\lvert w-1\rvert + \lvert w-3\rvert$ | Yes | Every $w$ in $[1,3]$ | Convexity needs no derivative everywhere, and ties can occur |
| $e^w$ | Yes | None | Convex does not promise a minimum |
| Collinear squared error | Yes | A whole line | Flat valley |
| **Non-example:** $3w^4+4w^3-12w^2$ | **No** | One global, plus a separate local minimum | Start matters |

A tempting non-example is $f(w_1,w_2) = w_1^2 + 4w_1w_2 + w_2^2$. Its Hessian is $\begin{bmatrix}2&4\quad 4&2\end{bmatrix}$, and every entry is positive. But for $a=(1,-1)$, $a^\top H a = -4$. It curves **down** along that diagonal. Checking each weight's axis separately is not enough.

### Exit Check (Unassisted Production)

Close the explanations above and work on paper.

> [!question] 1. Mechanism recall  
> Prove that $\lVert Xw-y\rVert^2$ never curves downward. Which single fact makes the final inequality true?

> [!check]- Answer & Why  
> The Hessian is $H = 2X^\top X$. For any $a$, $a^\top H a = 2(Xa)^\top(Xa) = 2\lVert Xa\rVert^2 \ge 0$. The deciding fact is that a squared length is a sum of squares, so it cannot be negative. No assumption about $y$, $w$ or the independence of columns is needed.

> [!question] 2. Proof recall  
> Why can a convex function not have a local minimum that is worse than the global one?

> [!check]- Answer & Why  
> If a lower point $v$ existed, the chord from the local minimum to $v$ would slope downward. Convexity keeps the graph on or below that chord. So points arbitrarily close to the local minimum would be lower than it, which is a contradiction.

> [!question] 3. Discrimination  
> Which are convex? (a) $(w_1-w_2)^2$ (b) $w_1 w_2$ (c) $w^4 - w^2$

> [!check]- Answer & Why
>
> - **(a) Convex.** $a^\top Ha = 2(a_1-a_2)^2 \ge 0$. It is flat along $(1,1)$, so it has a line of minimizers.
> - **(b) Not convex.** For $a=(1,-1)$, $a^\top Ha = -2$. It curves up along $(1,1)$ and down along $(1,-1)$.
> - **(c) Not convex.** $f''(0) = -2 < 0$. Curving upward far from zero does not repair that.

> [!question] 4. Novel transfer  
> A linear model has an intercept, a temperature in Celsius $C$, and the same temperature in Fahrenheit $F = 32 + 1.8C$. No rounding occurs.
>
> 1. Find a nonzero $a$ with $Xa=0$.
> 2. Is squared error convex? Is the minimizer unique?
> 3. Two teammates get different weights with equal training loss. Is one of them necessarily wrong?
> 4. A later row arrives where $F$ was typed incorrectly. Will their predictions agree?

> [!check]- Answer & Why
>
> 1. $a = (32,\ 1.8,\ -1)$, because $32 + 1.8C - F = 0$ on every row.
> 2. It is convex, as squared error always is. The minimizer is not unique, since moving along $a$ leaves every training prediction unchanged.
> 3. No. Both can be exact minimizers on different points of the valley.
> 4. Not necessarily. The weights agree on inputs that obey $F = 32+1.8C$. A row that breaks the rule has $x^\top a \ne 0$, so predictions that differ by a multiple of $a$ can separate. Equal training loss does not mean equal behavior on every new input.

> [!question] 5. Spiral link  
> With dependent columns, what happens when you apply Gaussian elimination to $X^\top Xw = X^\top y$? Which is unique: $w$ or the fitted values $\hat y = Xw$?

> [!check]- Answer & Why  
> Elimination produces a zero row whose right-hand side is also zero, leaving a free variable and infinitely many solutions for $w$. The fitted values $\hat y$ are unique, because they are the orthogonal projection of $y$ onto the column space. Redundant columns change how you can **write** that projection, not where it lands.

### Retention Anchors

**Primitives**

- **Convex:** the graph never goes above a chord.
- **Global minimum:** best everywhere. **Local minimum:** best nearby.
- **Hessian test:** $a^\top Ha \ge 0$ at every point, in every direction.

**Causal edges**

- Convex → a better point far away forces better points nearby → local means global.
- Squared error → $a^\top Ha = 2\lVert Xa\rVert^2$ → convex.
- $Xa = 0$ with $a \ne 0$ → loss unchanged along $a$ → many minimizers.

**Refuted**

- ~~Gradient descent always finds the global minimum.~~ It depends on the loss shape, on a minimum existing and on the learning rate.
- ~~A convex loss has exactly one solution.~~ It can have one, many or none.
