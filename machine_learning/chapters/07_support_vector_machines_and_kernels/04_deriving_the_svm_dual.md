## Deriving the SVM Dual

### Advance Organizer

**Goal.** Turn the soft-margin SVM (support vector machine) training problem into a second problem with one unknown number per training point. Then show that the data enter it only through dot products between pairs of points.

**Refreshers.**

- **Soft margins (ch07.it02):** each point may miss the margin by a slack $\xi_i \ge 0$, and $C$ is the price per unit of slack.
- **The Lagrangian (ch07.it03):** each constraint written as "something $\le 0$" is multiplied by a multiplier $\ge 0$ and added to the objective.

**When this procedure applies.** A two-class linear SVM with hinge loss and labels $y_i \in \{-1,+1\}$.

**One modelling choice, made up front.** We *absorb the bias*: glue a constant 1 onto every input, so the bias becomes one more weight.

$$
z_i = (x_i,\ 1), \qquad v = (w,\ b), \qquad v\cdot z_i = w\cdot x_i + b
$$

This also penalizes $b$, which is not the standard SVM. The difference is worked out under Boundary Conditions.

The **primal** (original) problem is:

$$
\min_{v,\,\xi}\ \tfrac12\lVert v\rVert^2 + C\sum_{i=1}^n \xi_i \quad\text{subject to}\quad y_i\,(v\cdot z_i) \ge 1-\xi_i,\quad \xi_i \ge 0
$$

> [!question] Entry Prediction  
> Take two points on a number line: $x=2$ with label $+1$ and $x=0$ with label $-1$.
>
> 1. If we solve a *different-looking* problem, with one unknown per point, should the boundary still be at $x=1$?
> 2. Suppose you build the Lagrangian but forget to give the constraint $\xi_i \ge 0$ its own multiplier. What breaks?

> [!check]- Answer & Why
>
> 1. **Yes.** The second problem is derived from the first, and here their best values match exactly. It is a second route to the same $v$.
> 2. The derivative with respect to $\xi_i$ becomes $C - \alpha_i = 0$, which forces $\alpha_i = C$ for **every** point, whatever the data say. Nothing is left to optimize. The missing multiplier is what turns the equation $\alpha_i = C$ into the range $\alpha_i \le C$.

---

### Conceptual Why + Worked Example

#### Step 1: Write the concrete problem

| Point | $x_i$ | $z_i = (x_i, 1)$ | $y_i$ | Constraint in "$\le 0$" form |
| --- | --- | --- | --- | --- |
| 1 | 2 | $(2,1)$ | $+1$ | $1-\xi_1-(2v_1+v_2) \le 0$ |
| 2 | 0 | $(0,1)$ | $-1$ | $1-\xi_2+v_2 \le 0$ |

Here $v_1$ is the slope weight $w$, and $v_2$ is the bias $b$. Take $C=10$.

#### Step 2: Put a price on every constraint

Use $\alpha_i \ge 0$ for the margin constraints and $\mu_i \ge 0$ for the constraints $-\xi_i \le 0$.

$$
\begin{aligned} L =\ & \tfrac12(v_1^2+v_2^2) + 10(\xi_1+\xi_2) \\ &+ \alpha_1(1-\xi_1-2v_1-v_2) + \alpha_2(1-\xi_2+v_2) \\ &- \mu_1\xi_1 - \mu_2\xi_2 \end{aligned}
$$

**Why:** a violated constraint makes its bracket positive, so a large multiplier punishes it. The constraints can now be handled by the prices.

#### Step 3: Minimize over the original variables

The **dual** reverses the order of play: first minimize $L$ over $v$ and $\xi$ with the prices held fixed, then choose the best prices.

| Variable | Set derivative to zero | Result | Why this is the minimum |
| --- | --- | --- | --- |
| $v_1$ | $v_1 - 2\alpha_1 = 0$ | $v_1 = 2\alpha_1$ | $L$ curves upward in $v_1$ |
| $v_2$ | $v_2 - \alpha_1 + \alpha_2 = 0$ | $v_2 = \alpha_1 - \alpha_2$ | $L$ curves upward in $v_2$ |
| $\xi_i$ | $10 - \alpha_i - \mu_i = 0$ | $\mu_i = 10-\alpha_i$ | see below |

$L$ is a straight line in each $\xi_i$. A line with nonzero slope has no lowest value: it runs to $-\infty$. Prices that cause this can never be the best ones, so the slope must be zero. Since $\mu_i = 10 - \alpha_i \ge 0$, we get $0 \le \alpha_i \le 10$.

#### Step 4: Substitute back

All the $\xi_i$ terms cancel. What remains is a function of $\alpha$ alone:

$$
D(\alpha) = \alpha_1+\alpha_2 - \tfrac12\left(5\alpha_1^2 - 2\alpha_1\alpha_2 + \alpha_2^2\right)
$$

The numbers 5, 1 and $-1$ are $z_1\cdot z_1$, $z_2\cdot z_2$ and $y_1y_2\,(z_1\cdot z_2)$.

#### Step 5: Maximize, rebuild, certify

Set both partial derivatives of $D$ to zero:

$$
1 - 5\alpha_1 + \alpha_2 = 0, \qquad 1 + \alpha_1 - \alpha_2 = 0 \;\Rightarrow\; \alpha = (0.5,\ 1.5)
$$

Both values lie inside $[0,10]$. Rebuild the weights:

$$
v = (2\alpha_1,\ \alpha_1-\alpha_2) = (1,\,-1)
$$

So $w=1$, $b=-1$, and the boundary is at $x=1$.

**Certificate** (a check that proves optimality):

- **Primal value:** both points have $y_i(v\cdot z_i)=1$, so the slack is zero and the value is $\tfrac12(1+1) = 1$.
- **Dual value:** $D = 2 - \tfrac12(1.25 - 1.5 + 2.25) = 1$.

No dual value can exceed any primal value (proved in line 3 below). When the two are equal, neither can be improved.

**Figure (svg_diagram): the weights are built by adding one arrow per training point**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 230" width="100%" role="img">  
<title>Weights as a sum of training-point arrows (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.35">  
<line x1="30" y1="110" x2="260" y2="110" />  
<line x1="80" y1="20" x2="80" y2="215" />  
</g>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="80" y1="110" x2="160" y2="70" marker-end="url(#ah)" />  
<line x1="160" y1="70" x2="160" y2="190" marker-end="url(#ah)" />  
<line x1="80" y1="110" x2="160" y2="190" stroke-width="3" stroke-dasharray="6 4" marker-end="url(#ah)" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="245" y="103">w</text>  
<text x="86" y="30">b</text>  
<text x="175" y="70">α₁y₁z₁ = (1, 0.5)</text>  
<text x="175" y="135">α₂y₂z₂ = (0, −1.5)</text>  
<text x="175" y="195">v = (1, −1) (dashed)</text>  
</g>  
</svg>

#### The general derivation, line by line

**Line 1. Lagrangian.**

$$
L = \tfrac12\lVert v\rVert^2 + C\sum_i\xi_i + \sum_i\alpha_i\big(1-\xi_i-y_i\,v\cdot z_i\big) - \sum_i\mu_i\xi_i
$$

*Why:* one price per constraint.

**Line 2. The primal in terms of $L$.**

$$
\text{primal} = \min_{v,\xi}\ \max_{\alpha,\mu\ge0} L
$$

*Why:* if any constraint is broken, the inner maximum is $+\infty$. Otherwise it equals the original objective.

**Line 3. Swap the order.**

$$
\text{dual} = \max_{\alpha,\mu\ge0}\ \min_{v,\xi} L
$$

*Why the dual never overshoots:* take any **feasible** $(v,\xi)$, meaning one that satisfies every constraint. Each added price term is then $\le 0$, so $\min L \le L \le$ primal objective at that point.

*Why the best values are equal:* the objective is convex, the constraints are linear, and a feasible point always exists (make every $\xi_i$ large). A standard theorem, used here without proof, then gives equality. This is called **strong duality**.

**Line 4. Stationarity in $v$.**

$$
\nabla_v L = v - \sum_i\alpha_iy_iz_i = 0 \;\Rightarrow\; \boxed{v = \sum_i\alpha_iy_iz_i}
$$

*New idea, weights as a combination of training points:* $v$ is a sum of the augmented training rows, each scaled by $\alpha_iy_i$.

**Line 5. Stationarity in $\xi_i$.**

$$
C-\alpha_i-\mu_i = 0,\quad \mu_i\ge0 \;\Rightarrow\; \boxed{0\le\alpha_i\le C}
$$

*New idea, the box constraint:* $C$ caps how large any point's coefficient can be. It is called a box because the allowed region for all the $\alpha_i$ together is a square, cube, or higher-dimensional version.

**Line 6. Remove the slack.** Group the terms containing $\xi_i$:

$$
L = \tfrac12\lVert v\rVert^2 + \sum_i\underbrace{(C-\alpha_i-\mu_i)}_{=\,0}\xi_i + \sum_i\alpha_i - v\cdot\sum_i\alpha_iy_iz_i
$$

*Why:* sums are linear, so terms can be regrouped, and $v$ does not depend on $i$.

**Line 7. Use line 4.** The last sum is $v$ itself, so

$$
L = \tfrac12\lVert v\rVert^2 + \sum_i\alpha_i - \lVert v\rVert^2 = \sum_i\alpha_i - \tfrac12\lVert v\rVert^2
$$

**Line 8. Expand the squared norm**, using a different index letter for each copy of the sum:

$$
\lVert v\rVert^2 = \Big(\sum_i\alpha_iy_iz_i\Big)\cdot\Big(\sum_j\alpha_jy_jz_j\Big) = \sum_i\sum_j\alpha_i\alpha_jy_iy_j\,(z_i\cdot z_j)
$$

*New idea, the dual objective in $\alpha$:*

$$
\boxed{\max_{\alpha}\ D(\alpha) = \sum_i\alpha_i - \tfrac12\sum_i\sum_j\alpha_i\alpha_jy_iy_j\,(z_i\cdot z_j)\quad\text{subject to } 0\le\alpha_i\le C}
$$

```mermaid
flowchart TD
    A["Primal: unknowns v and slack"] --> B["Lagrangian: add prices alpha and mu"]
    B --> C["Minimize over v and slack"]
    C --> D["v = sum of alpha_i y_i z_i"]
    C --> E["0 <= alpha_i <= C"]
    D --> F["Dual: maximize D(alpha)"]
    E --> F
    F --> G["Rebuild v from the best alpha"]
    G --> H["Same classifier as the primal"]
```

#### Only pairwise dot products remain

Training needs $z_i\cdot z_j$. Predicting for a new input $x$, with $z=(x,1)$, needs only dot products too:

$$
f(x) = v\cdot z = \sum_i\alpha_iy_i\,(z_i\cdot z), \qquad \text{predict } \operatorname{sign} f(x)
$$

With the absorbed bias, $z_i\cdot z_j = x_i\cdot x_j + 1$.

This connects to feature maps (ch02.it05). Replace $z_i$ by $\phi(x_i)$, for example $\phi(x) = (x, x^2, 1)$. Every line above still holds, and the data appear only as $\phi(x_i)\cdot\phi(x_j)$. The boundary can curve in $x$ while remaining linear in the weights.

> [!warning] Misconception: "The dual gives a different classifier from the primal"  
> Let $v^*$ solve the primal and $\alpha^*$ solve the dual. Their values are equal, so the chain in line 3 has no room left: $v^*$ must minimize $L$ at the prices $\alpha^*$. That minimizer is unique, namely $\sum_i\alpha_i^*y_iz_i$. Therefore **the exact solutions give the same classifier**.
>
> If two programs disagree, look for a difference in the problem solved (bias treatment, loss, $C$ convention, data preparation) or a solver that stopped early.

#### Audit the result in code

This does not search for $\alpha$. It checks a proposed $\alpha$ from first principles.

```python
import numpy as np

def add_constant(X):
    return np.column_stack([X, np.ones(len(X))])

def audit(X, y, alpha, C):
    Z = add_constant(X)
    dots = Z @ Z.T                              # every pairwise dot product
    Q = (y[:, None] * y[None, :]) * dots        # attach the label signs
    dual = alpha.sum() - 0.5 * alpha @ Q @ alpha
    v = (alpha * y) @ Z                         # weighted sum of training rows
    slack = np.maximum(0.0, 1.0 - y * (Z @ v))
    primal = 0.5 * v @ v + C * slack.sum()
    assert np.all((alpha >= 0) & (alpha <= C)), "alpha is outside the box"
    return v, primal, dual

def score_by_dots(X_train, y, alpha, X_new):
    dots = add_constant(X_new) @ add_constant(X_train).T
    return dots @ (alpha * y)

X = np.array([[2.0], [0.0]])
y = np.array([1.0, -1.0])
alpha = np.array([0.5, 1.5])

v, primal, dual = audit(X, y, alpha, C=10.0)
print(v, primal, dual)                          # [ 1. -1.] 1.0 1.0
assert np.allclose(v, [1.0, -1.0])
assert np.isclose(primal, dual)                 # zero gap: both are optimal

X_new = np.array([[-1.0], [1.0], [3.0]])
assert np.allclose(score_by_dots(X, y, alpha, X_new), add_constant(X_new) @ v)

rng = np.random.default_rng(0)
for _ in range(1000):
    a = rng.uniform(0.0, 10.0, size=2)
    _, p_a, d_a = audit(X, y, a, C=10.0)
    assert d_a <= primal + 1e-9                 # no dual value beats the best primal
    assert p_a >= dual - 1e-9                   # no primal value beats the best dual
print("all checks passed")
```

---

### Faded Example

Points: $x_A=(1,1)$ with $y=+1$, and $x_B=(-1,-1)$ with $y=-1$. Use $C=1$.

> [!question] Fill the blanks
>
> 1. $z_A = (1,1,1)$ and $z_B = \underline{\quad}$
> 2. $z_A\cdot z_A = \underline{\quad}$, $z_B\cdot z_B = \underline{\quad}$, $y_Ay_B\,(z_A\cdot z_B) = \underline{\quad}$
> 3. $D(\alpha) = \alpha_A+\alpha_B - \tfrac12(\underline{\quad})$
> 4. Solve the two stationary equations and check the box.
> 5. $v = \sum_i \alpha_iy_iz_i = \underline{\quad}$
> 6. Certify: primal $= \underline{\quad}$, dual $= \underline{\quad}$
> 7. Score $x=(2,-1)$ using **only** dot products with the training points.

> [!check]- Answer & Why
>
> 1. $z_B = (-1,-1,1)$. The appended constant stays $+1$ for every point and does not change sign with the label.
> 2. $3,\ 3,\ +1$. The raw dot product is $-1$, and $y_Ay_B=-1$ flips it.
> 3. $D = \alpha_A+\alpha_B - \tfrac12(3\alpha_A^2 + 2\alpha_A\alpha_B + 3\alpha_B^2)$. The cross term appears twice in the double sum, as $(A,B)$ and $(B,A)$.
> 4. $1 = 3\alpha_A+\alpha_B$ and $1 = \alpha_A+3\alpha_B$ give $\alpha_A=\alpha_B=0.25$, inside $[0,1]$.
> 5. $v = 0.25(1,1,1) - 0.25(-1,-1,1) = (0.5,\ 0.5,\ 0)$, so $b=0$.
> 6. Both margins equal 1, so there is no slack and the primal is $\tfrac12(0.5) = 0.25$. The dual is $0.5 - \tfrac12(0.5) = 0.25$. Zero gap proves optimality.
> 7. $z=(2,-1,1)$, so $z_A\cdot z = 2$ and $z_B\cdot z = 0$. Then $f = 0.25(+1)(2) + 0.25(-1)(0) = 0.5$, predicting $+1$. It matches $v\cdot z = 0.5$.

---

### Boundary Conditions & Failure Modes

#### 1. An unpenalized bias changes the problem

The standard SVM penalizes only $\lVert w\rVert^2$. Then $b$ stays separate, and $L$ is a straight line in $b$. By the same no-floor argument used for $\xi_i$, its slope must vanish:

$$
\frac{\partial L}{\partial b} = -\sum_i\alpha_iy_i = 0
$$

|  | Absorbed bias | Unpenalized bias (standard) |
| --- | --- | --- |
| Primal penalty | $\tfrac12(\lVert w\rVert^2+b^2)$ | $\tfrac12\lVert w\rVert^2$ |
| Dot products in the dual | $x_i\cdot x_j+1$ | $x_i\cdot x_j$ |
| Constraints | $0\le\alpha_i\le C$ | $0\le\alpha_i\le C$ **and** $\sum_i\alpha_iy_i=0$ |
| The bias | $b=\sum_i\alpha_iy_i$ | recovered from the margin conditions |

The difference can be severe. Shift the worked example right by 4, so the points are $x=6\ (+1)$ and $x=4\ (-1)$, and set $C=1$.

- **Unpenalized:** $\alpha=(0.5,0.5)$, $w=1$, $b=-5$. The boundary is at $x=5$.
- **Absorbed:** $\alpha=(26/37,\ 1)$, $w=8/37$, $b=-11/37$. The boundary is at $x=1.375$, and the point at 4 is **misclassified**.

**Figure (svg_diagram): penalizing the bias drags the boundary toward the origin**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 130" width="100%" role="img">  
<title>Boundary position with penalized and unpenalized bias (svg_diagram)</title>  
<line x1="30" y1="70" x2="470" y2="70" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1">  
<line x1="40" y1="65" x2="40" y2="75" />  
<line x1="100" y1="65" x2="100" y2="75" />  
<line x1="160" y1="65" x2="160" y2="75" />  
<line x1="220" y1="65" x2="220" y2="75" />  
<line x1="340" y1="65" x2="340" y2="75" />  
<line x1="460" y1="65" x2="460" y2="75" />  
</g>  
<circle cx="280" cy="70" r="7" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="400" cy="70" r="7" fill="currentColor" />  
<line x1="340" y1="30" x2="340" y2="100" stroke="currentColor" stroke-width="2" />  
<line x1="122.5" y1="30" x2="122.5" y2="100" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<g fill="currentColor" font-size="13" font-family="sans-serif" text-anchor="middle">  
<text x="340" y="22">unpenalized: x = 5</text>  
<text x="122" y="22">absorbed: x = 1.375</text>  
<text x="280" y="55">x = 4 (−1)</text>  
<text x="400" y="55">x = 6 (+1)</text>  
<text x="40" y="92">0</text>  
</g>  
</svg>

A boundary far from the origin needs a large $\lvert b\rvert$, which the absorbed version charges for. Standardizing features, with statistics fitted on training data only, usually shrinks the effect but does not remove the penalty. Libraries differ here: scikit-learn's `LinearSVC` penalizes the intercept, while `SVC` does not.

#### 2. The box is what stops runaway coefficients

Suppose the same $x$ appears once with label $+1$ and once with label $-1$. No boundary can satisfy both margins. Setting both coefficients to $a$ gives $v=0$ and $D=2a$. Without a cap this grows forever. The box stops it at $a=C$.

#### 3. $\alpha$ need not be unique, but $v$ is

Duplicate the point $x=2$ in the worked example. Its total coefficient 0.5 can be split between the two copies in any non-negative way. Every split gives the same $v$.

#### 4. The dual is not automatically cheaper

> [!warning] Misconception: "The dual is always the easier problem to solve"  
> The primal has one weight per feature, plus the slacks. The dual has one $\alpha_i$ per **training point**, and its table of pairwise dot products has $n^2$ entries.
>
> With $n=100{,}000$ and 20 features, that table holds $10^{10}$ numbers, about 80 GB at 8 bytes each. The augmented data take about 17 MB, and $v$ has only 21 entries.
>
> Solvers need not store the whole table, so the best choice depends on $n$, the number of features, and the algorithm. The dual is most attractive when there are many more features than points.

#### 5. Check the $C$ convention

If your code minimizes $\tfrac{\lambda}{2}\lVert v\rVert^2 + \tfrac1n\sum_i\text{hinge}_i$, divide by $\lambda$ to match this unit. The result is $C = 1/(n\lambda)$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: derive and solve without looking up  
> Points $x=4$ with $y=+1$, and $x=0$ with $y=-1$, with the bias absorbed.
>
> - (a) With $C=5$, find $\alpha$, $w$, $b$, the boundary, and certify the answer.
> - (b) Repeat with $C=1$. Your unconstrained stationary point may not be allowed.

> [!check]- Answer & Why  
> $z_1=(4,1)$ and $z_2=(0,1)$, so
>
> $$
> D = \alpha_1+\alpha_2 - \tfrac12(17\alpha_1^2 - 2\alpha_1\alpha_2 + \alpha_2^2)
> $$
>
> **(a)** $1-17\alpha_1+\alpha_2=0$ and $1+\alpha_1-\alpha_2=0$ give $\alpha=(1/8,\ 9/8)$, inside the box. Then $v=(0.5,\,-1)$ and the boundary is $x=2$. Primal and dual both equal $0.625$.
>
> **(b)** Now $9/8 > 1$ is forbidden. At $\alpha_2=1$, maximizing over $\alpha_1$ gives $2-17\alpha_1=0$, so $\alpha_1=2/17$. The slope in $\alpha_2$ there is $1+\alpha_1-\alpha_2 = 2/17>0$: $D$ still wants to increase, but the wall stops it. So $\alpha=(2/17,\ 1)$, $v=(8/17,\,-15/17)$, and the boundary is $x=1.875$. Point 2 has slack $2/17$. Primal and dual both equal $21/34$.
>
> *Why it matters:* a smaller $C$ limits one point's coefficient and accepts some slack in exchange for smaller weights.

> [!question] Problem 2: new case, unequal error costs  
> Missing a positive costs more than missing a negative, so the penalty becomes $C_+\sum_{y_i=+1}\xi_i + C_-\sum_{y_i=-1}\xi_i$.
>
> - (a) Which derivation lines change? State the new dual.
> - (b) For the Problem 1 data with $C_+=5$ and $C_-=1$, what is $\alpha$?

> [!check]- Answer & Why  
> **(a)** Write $C_i$ for the cost belonging to point $i$'s label. Lines 1, 5 and 6 change. Stationarity becomes $C_i-\alpha_i-\mu_i=0$, so $0\le\alpha_i\le C_i$. The formula for $D$ and the expression for $v$ are unchanged, because the slack terms still cancel.
>
> **(b)** $\alpha=(2/17,\ 1)$, the same as Problem 1(b). Only the negative point's wall was limiting the solution. Raising the positive point's cap, which was not reached, changes nothing.

> [!question] Problem 3: transfer to a design decision
>
> - (a) You have 200 rows and 100 inputs, expanded with all terms up to degree 2 (5,151 features). Which side has fewer unknowns?
> - (b) You have 1,000,000 rows and 10 inputs, with no expansion. Would you build the dual's dot-product table?
> - (c) A teammate reports 91% test accuracy "with the dual" and 87% "with the primal" and concludes that the dual generalizes better. Respond.

> [!check]- Answer & Why  
> **(a)** The dual has 200 unknowns. The primal has 5,151 weights plus 200 slacks. The dual's table has only 40,000 entries.
>
> **(b)** No. The table would have $10^{12}$ entries, about 8 TB. The primal has 11 weights.
>
> **(c)** Exact solutions of the same problem give the same classifier, so the gap points to something else. Check the bias penalty, loss function, $C$ scaling, solver convergence, and whether both used the same split with preprocessing fitted on training data only. Choosing between the two by their test scores would also spend the test-set budget and add selection optimism.

---

### Retention Anchors

**Derivation recipe:** price the constraints, differentiate in $v$ and $\xi$, substitute, then maximize over $\alpha$.

| Invariant | Where it comes from |
| --- | --- |
| $v=\sum_i\alpha_iy_iz_i$ | derivative in $v$ |
| $0\le\alpha_i\le C$ | derivative in $\xi_i$, plus $\mu_i\ge0$ |
| Data appear only as $z_i\cdot z_j$ | expanding $\lVert v\rVert^2$ |
| Dual value $\le$ primal value, with equality at the optima | weak and strong duality |
| $\sum_i\alpha_iy_i=0$ | **only** when $b$ is unpenalized |

**Decision triggers**

- Many more features than points: consider the dual.
- Many more points than features: consider the primal.
- Two implementations disagree: compare their objectives before blaming either route.

**Error traps**

- Forgetting $\mu_i$, which forces $\alpha_i=C$.
- Reusing index $i$ for both sums in $\lVert v\rVert^2$.
- Dropping $y_iy_j$, or the factor $\tfrac12$.
- Adding $\sum_i\alpha_iy_i=0$ to the absorbed-bias dual.
- Minimizing $D$ when it must be maximized.

**Next:** solving this boxed maximization by machine when there are too many points for hand algebra.
