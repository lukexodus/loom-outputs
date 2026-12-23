## Solving the Dual by Coordinate Ascent

### Advance Organizer

**Goal.** Derive a support vector machine (SVM) solver that changes one number at a time, code it in NumPy, prove how close it is to the best answer, and read from its output which training points matter.

**You need two earlier ideas.**

- **Lasso by coordinate descent:** freeze every variable but one, solve that one-variable problem exactly, then move to the next.
- **The SVM dual:** each training point gets a multiplier $\alpha_i$ between $0$ and $C$, and the weights are built from the points as $w=\sum_i \alpha_i y_i x_i$.

**The formulation used here.** We attach a constant $1$ to every input, $z_i=(x_i,1)$. The last entry of $w$ then acts as the bias $b$, and it is penalized along with the other weights. Labels are $y_i\in\{-1,+1\}$.

$$
\text{Primal (minimize):}\quad P(w)=\tfrac12\lVert w\rVert^2+C\sum_i\max(0,\;1-y_i\,w\cdot z_i)
$$

$$
\text{Dual (maximize):}\quad D(\alpha)=\sum_i\alpha_i-\tfrac12\Big\lVert\sum_i\alpha_iy_iz_i\Big\rVert^2,\qquad 0\le\alpha_i\le C
$$

When you derived the dual with a separate, unpenalized $b$, you also got the condition $\sum_i\alpha_iy_i=0$. It came from setting the derivative with respect to $b$ to zero. Here there is no separate $b$, so **that condition does not exist**.

| Term | Plain meaning |
| --- | --- |
| Box | The allowed interval $[0,C]$, one for each $\alpha_i$ |
| Feasible | Obeys all the constraints (here, every $\alpha_i$ is in its box) |
| Coordinate ascent | Raise $D$ by changing one entry ("coordinate") of $\alpha$ at a time |
| Epoch (or pass) | One visit to every training point |
| Gap | $P(w)-D(\alpha)$, a measure of how unfinished the solver is |

**Use this procedure when** you want a linear soft-margin SVM and can accept a penalized bias (or no bias).

---

> [!question] Entry Prediction  
> Here are three one-feature points, with $C=2$. All $\alpha_i$ start at $0$, and you set each one, in order, to its best value while the others are frozen.
>
| Point | $x$ | $y$ | $z=(x,1)$ |
| --- | --- | --- | --- |
| 1 | 2 | $+1$ | $(2,1)$ |
| 2 | 0 | $-1$ | $(0,1)$ |
| 3 | 3 | $+1$ | $(3,1)$ |
>
> Predict: (a) Is the problem solved after one pass? (b) How many $\alpha_i$ are non-zero at the true solution?

> [!check]- Answer & Why  
> (a) **No.** Each update is perfect only for the others' values *at that moment*. Changing $\alpha_2$ changes $w$, which spoils the earlier choice of $\alpha_1$.
>
> (b) **Two.** Point 3 lies well beyond the margin, so it ends at $\alpha_3=0$. It does become non-zero during the first pass, and later updates take that back. The trace below shows this happening.

---

### Conceptual Why + Worked Example

#### Why one variable is easy

Change only $\alpha_i$, by an amount $\delta$. The weights change to $w+\delta y_iz_i$. Substitute into $D$, expand the square, and use $y_i^2=1$:

$$
D_{\text{new}}-D_{\text{old}}=\delta-\tfrac12\Big(\lVert w+\delta y_iz_i\rVert^2-\lVert w\rVert^2\Big)=\delta\,\underbrace{(1-y_i\,w\cdot z_i)}_{g_i}-\tfrac12\delta^2\underbrace{\lVert z_i\rVert^2}_{q_i}
$$

This is a **downward-opening parabola** in $\delta$. Setting its derivative $g_i-\delta q_i$ to zero gives the peak:

$$
\delta^\star=\frac{g_i}{q_i}
$$

Here $g_i$ says how far point $i$ falls short of margin 1. A positive $g_i$ raises $\alpha_i$, and a negative $g_i$ lowers it. No learning rate is needed, because we jump straight to the peak.

#### Clipping to the box

The peak may lie outside $[0,C]$. A downward parabola only gets lower as you move away from its peak, so the best allowed value is the **allowed point nearest the peak**. Moving to that point is called *clipping*:

$$
\alpha_i^{\text{new}}=\min\Big(C,\;\max\big(0,\;\alpha_i+g_i/q_i\big)\Big)
$$

Then update $w$ by the change **actually made**:

$$
w\leftarrow w+(\alpha_i^{\text{new}}-\alpha_i^{\text{old}})\,y_iz_i
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 190" role="img" width="100%" fill="none" stroke="currentColor" font-size="12">  
<title>Clipping the parabola peak to the box (svg_diagram)</title>  
<g transform="translate(0,0)">  
<rect x="80" y="20" width="80" height="125" fill="currentColor" fill-opacity="0.1" stroke="none" />  
<line x1="10" y1="145" x2="190" y2="145" />  
<path d="M20 45 Q100 18.6 180 133" stroke-width="2" />  
<line x1="50" y1="40" x2="50" y2="145" stroke-dasharray="4 4" />  
<circle cx="80" cy="45" r="5" fill="currentColor" />  
<g fill="currentColor" stroke="none" text-anchor="middle"><text x="80" y="160">0</text><text x="160" y="160">C</text><text x="100" y="180">peak below 0: α = 0</text></g>  
</g>  
<g transform="translate(200,0)">  
<rect x="80" y="20" width="80" height="125" fill="currentColor" fill-opacity="0.1" stroke="none" />  
<line x1="10" y1="145" x2="190" y2="145" />  
<path d="M20 95 Q100 7 180 59.8" stroke-width="2" />  
<line x1="120" y1="40" x2="120" y2="145" stroke-dasharray="4 4" />  
<circle cx="120" cy="40" r="5" fill="currentColor" />  
<g fill="currentColor" stroke="none" text-anchor="middle"><text x="80" y="160">0</text><text x="160" y="160">C</text><text x="100" y="180">peak inside: take it</text></g>  
</g>  
<g transform="translate(400,0)">  
<rect x="80" y="20" width="80" height="125" fill="currentColor" fill-opacity="0.1" stroke="none" />  
<line x1="10" y1="145" x2="190" y2="145" />  
<path d="M50 140.2 Q122.5 32.6 195 40.6" stroke-width="2" />  
<line x1="185" y1="40" x2="185" y2="145" stroke-dasharray="4 4" />  
<circle cx="160" cy="43.4" r="5" fill="currentColor" />  
<g fill="currentColor" stroke="none" text-anchor="middle"><text x="80" y="160">0</text><text x="160" y="160">C</text><text x="100" y="180">peak above C: α = C</text></g>  
</g>  
</svg>

This follows the lasso recipe, an exact one-variable solve. There the one-variable answer was soft-thresholding, and here it is clipping.

#### The whole procedure

```mermaid
flowchart TD
    S["Start: all alpha = 0, so w = 0"] --> P["Pick point i"]
    P --> G["Slope: g = 1 - y_i (w . z_i)"]
    G --> V["Unclipped peak: alpha_i + g / q_i"]
    V --> K["Clip into the box 0 to C"]
    K --> U["Move w by the actual change in alpha_i"]
    U --> E{"Every point visited?"}
    E -- no --> P
    E -- yes --> Gap{"Gap P - D small enough?"}
    Gap -- no --> P
    Gap -- yes --> Done["Stop and read support vectors from alpha"]
```

#### Worked trace: pass 1

The squared lengths are $q_1=2^2+1^2=5$, $q_2=1$ and $q_3=10$.

| Visit | $w$ before | $g=1-y\,w\cdot z$ | $\alpha+g/q$ | $\alpha$ after clip | $w$ after |
| --- | --- | --- | --- | --- | --- |
| 1 | $(0,0)$ | $1$ | $0.2$ | $0.2$ | $(0.4,\;0.2)$ |
| 2 | $(0.4,\;0.2)$ | $1.2$ | $1.2$ | $1.2$ | $(0.4,\;-1.0)$ |
| 3 | $(0.4,\;-1.0)$ | $0.8$ | $0.08$ | $0.08$ | $(0.64,\;-0.92)$ |

- **Visit 1:** with $w=0$, every point is short of margin 1 by exactly $1$.
- **Visit 2:** $w\cdot z_2=0.2$ and $y_2=-1$, so $g=1.2$. The update pushes the bias down.
- **Visit 3:** at this moment point 3 has margin $0.2$, so it receives a positive $\alpha$.

Now check point 1. Its margin is $0.64\times2-0.92=0.36$, although visit 1 had made its own update exact. Later updates moved $w$.

#### The moment clipping matters (pass 3, point 3)

By then $\alpha_3=0.0112$, $w=(0.96544,\,-1.0)$ and $g_3=-0.89632$.

1. The unclipped value is $0.0112-0.089632<0$.
2. Clipping gives $\alpha_3=0$.
3. The actual change is $-0.0112$ (not $-0.089632$).
4. So $w$ moves by $-0.0112\times(3,1)$, to $(0.93184,\,-1.0112)$.

#### Results after each pass

| Pass | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $w$ | $D$ | $P$ | Gap |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.2 | 1.2 | 0.08 | $(0.640,\,-0.920)$ | 0.852 | 2.068 | 1.216 |
| 2 | 0.328 | 1.408 | 0.0112 | $(0.690,\,-1.069)$ | 0.938 | 2.188 | 1.250 |
| 3 | 0.466 | 1.477 | 0 | $(0.932,\,-1.011)$ | 0.998 | 1.240 | 0.243 |
| 4 | 0.495 | 1.495 | 0 | $(0.991,\,-1.000)$ | 0.99996 | 1.027 | 0.028 |
| Limit | 0.5 | 1.5 | 0 | $(1,\,-1)$ | 1 | 1 | 0 |

The table corrects two common beliefs.

- **"One pass is enough."** After pass 1 the gap is $1.216$, larger than the optimal objective value of $1$.
- **"Every training point ends with a non-zero $\alpha$."** Point 3 ends at exactly $0$. Stopping after pass 1 would wrongly report it as a support vector.

Notice also that $D$ rises every pass, while $P$ **went up** from pass 1 to pass 2. Each update maximizes $D$, and nothing in it promises to lower $P$.

#### Why the gap is a trustworthy check

Take any weight vector $v$ and any feasible $\alpha$, and let $w=\sum_i\alpha_iy_iz_i$. Because $0\le\alpha_i\le C$, we have $C\max(0,g)\ge\alpha_i g$ for every number $g$. Apply this to each hinge term:

$$
P(v)\ge\tfrac12\lVert v\rVert^2+\sum_i\alpha_i(1-y_i\,v\cdot z_i)=D(\alpha)+\tfrac12\lVert v-w\rVert^2\ge D(\alpha)
$$

So **no primal value can fall below any dual value**. If $P(w)-D(\alpha)=0.028$, then $P(w)$ is at most $0.028$ above the best possible value.

With $v=w$ and $g_i=1-y_i\,w\cdot z_i$, the gap splits into one non-negative piece per point:

$$
P(w)-D(\alpha)=\sum_i\Big[C\max(0,g_i)-\alpha_ig_i\Big]
$$

#### Reading support vectors from α

At the solution the gap is zero, so every piece in that sum is zero. This gives three cases.

| $\alpha_i$ at the solution | Margin $y_i\,w\cdot z_i$ | Reading |
| --- | --- | --- |
| $0$ | at least $1$ | Not a support vector: it adds nothing to $w$ |
| strictly between $0$ and $C$ | exactly $1$ | Support vector on the margin |
| $C$ | at most $1$ | Support vector at the cap: on the margin, inside it, or misclassified |

In the example, points 1 and 2 have margin $1$. Point 3 has margin $3\times1-1=2$ and $\alpha_3=0$. Deleting point 3 would leave $w$ unchanged.

#### The solver in code

```python
import numpy as np

def primal(w, Z, y, C):
    return 0.5 * (w @ w) + C * np.maximum(0.0, 1.0 - y * (Z @ w)).sum()

def dual(alpha, Z, y):
    v = Z.T @ (alpha * y)          # rebuilt from alpha on purpose
    return alpha.sum() - 0.5 * (v @ v)

def svm_dual_ascent(X, y, C, tol=1e-6, max_epochs=1000, shuffle=True, seed=0):
    """X: (n, d) without a constant column. y: (n,) of -1.0 / +1.0.
    Returns w (d+1 entries, last is the bias), alpha (n,), list of (D, P)."""
    Z = np.column_stack([X, np.ones(len(X))])
    q = (Z ** 2).sum(axis=1)       # squared lengths, all >= 1
    alpha, w = np.zeros(len(y)), np.zeros(Z.shape[1])
    rng = np.random.default_rng(seed)
    history = []
    for _ in range(max_epochs):
        order = rng.permutation(len(y)) if shuffle else range(len(y))
        for i in order:
            g = 1.0 - y[i] * (w @ Z[i])
            new = np.clip(alpha[i] + g / q[i], 0.0, C)
            w += (new - alpha[i]) * y[i] * Z[i]   # change actually made
            alpha[i] = new
        history.append((dual(alpha, Z, y), primal(w, Z, y, C)))
        if history[-1][1] - history[-1][0] <= tol:
            break
    return w, alpha, history   # caller must check the final gap
```

Keeping $w$ up to date makes each visit cost time proportional to the number of features. You never have to rebuild the sum over all points inside the loop.

```python
X = np.array([[2.0], [0.0], [3.0]])
y = np.array([1.0, -1.0, 1.0])
Z = np.column_stack([X, np.ones(3)])

# 1. Reproduce the hand trace
w, a, h = svm_dual_ascent(X, y, C=2.0, max_epochs=4, shuffle=False)
assert np.allclose(a, [0.495424, 1.495424, 0.0])
assert np.allclose(w, [0.990848, -1.0])

# 2. Run to convergence, then check
w, a, h = svm_dual_ascent(X, y, C=2.0)
D, P = h[-1]
assert -1e-10 <= P - D <= 1e-6                        # close to optimal
assert np.all((a >= 0) & (a <= 2.0))                  # inside the box
assert np.allclose(w, Z.T @ (a * y))                  # w matches alpha
assert np.all(np.diff([d for d, _ in h]) >= -1e-10)   # dual never falls
assert np.allclose(w, [1.0, -1.0], atol=2e-3)         # error <= sqrt(2*gap)
```

**Cross-check with a second method.** This is primal subgradient training of the same objective, with the bias penalized. It must never go below $D$.

```python
v, best = np.zeros(2), np.inf
for t in range(1, 20001):
    active = y * (Z @ v) < 1
    v -= (v - 2.0 * (Z[active].T @ y[active])) / (t + 10)   # C = 2
    best = min(best, primal(v, Z, y, 2.0))
assert D - 1e-10 <= best <= D + 0.05
```

---

### Faded Example

Use points 1 and 2 only, now with a tighter cap, $C=1$. Visit them in order. The first step is done for you.

| Step | $g$ | $\alpha+g/q$ | $\alpha$ after clip | $w$ after |
| --- | --- | --- | --- | --- |
| Pass 1, point 1 ($q=5$) | $1$ | $0.2$ | $0.2$ | $(0.4,\;0.2)$ |
| Pass 1, point 2 ($q=1$) | ? | ? | ? | ? |
| Pass 2, point 1 | ? | ? | ? | ? |
| Pass 2, point 2 | ? | ? | ? | ? |

> [!question] Fill the gaps  
> Complete the three rows. Then compute $D$, $P$ and the gap, and say what kind of support vector each point is.

> [!check]- Answer & Why
>
| Step | $g$ | $\alpha+g/q$ | $\alpha$ after clip | $w$ after |
| --- | --- | --- | --- | --- |
| Pass 1, point 2 | $1.2$ | $1.2$ | $1$ | $(0.4,\;-0.8)$ |
| Pass 2, point 1 | $1$ | $0.4$ | $0.4$ | $(0.8,\;-0.6)$ |
| Pass 2, point 2 | $0.4$ | $1.4$ | $1$ | $(0.8,\;-0.6)$ |
>
> - The first gap-filling step hits the cap: the peak is $1.2$, but the box ends at $1$. So $w$ moves by a change of $1$, not $1.2$.
> - In the last step $\alpha_2$ still "wants" to rise, but it is already at $C$, so nothing changes.
> - $D=1.4-\tfrac12(0.64+0.36)=0.9$.
> - The margins are $1.0$ and $0.6$, so $P=0.5+1\times0.4=0.9$.
> - The gap is $0$, which proves this is optimal.
> - Point 1 has $0<\alpha_1<C$ and sits on the margin. Point 2 has $\alpha_2=C$ and sits inside the margin, though it is still correctly classified.

---

### Boundary Conditions & Failure Modes

#### 1. An unpenalized bias breaks single-variable moves

With a separate $b$, you must keep $\sum_i\alpha_iy_i=0$. Start at all zeros and raise only $\alpha_1$ to $0.2$: the sum becomes $0.2$, so the constraint is violated. Changing one $\alpha_i$ by $\delta$ always shifts the sum by $\delta y_i$. The only allowed single move is $\delta=0$.

Pairs must move together. Setting $\alpha_i\leftarrow\alpha_i+\delta$ and $\alpha_j\leftarrow\alpha_j-y_iy_j\delta$ leaves the sum unchanged. This idea is the core of **Sequential Minimal Optimization (SMO)**, which needs its own pair solve and clipping limits. The code above is **not** SMO.

Coordinate moves work here because each $\alpha_i$ has its own separate box. An equality constraint ties the variables together.

#### 2. Compare only within one formulation

Take $x=3$ (positive) and $x=1$ (negative), with $C=10$. Both formulations give slope $1$ and bias $-2$. The penalized primal value is $\tfrac12(1+4)=2.5$, but the unpenalized one is $\tfrac12(1)=0.5$. In general, the fitted lines can differ too. If your earlier subgradient code left $b$ out of the penalty, it solves a different problem.

#### 3. Uncentered features can make it crawl

For two points whose $\alpha$ stay strictly inside the box, the remaining error is eventually multiplied each pass by the squared cosine of the angle between their $z$ vectors.

| Feature values | Factor per pass |
| --- | --- |
| $2$ and $0$ | $0.2$ |
| $101$ and $99$ (large $C$) | about $0.99999996$ |
| Those standardized to $+1$ and $-1$ | $0$ (the vectors are perpendicular) |

Standardize the features, with the mean and standard deviation fitted on **training data only**, inside each fold.

#### 4. Other traps

- **Stopping because $\alpha$ barely changes.** Slow progress looks the same as being finished. Stop on the gap.
- **Removing the constant column.** An all-zero $x_i$ then gives $q_i=0$ and a division by zero. Its correct value is $\alpha_i=C$, since $D$ rises steadily with that $\alpha_i$.
- **Treating a tiny gap as a good model.** The gap checks the optimizer on training data. It says nothing about error on unseen data. Choose $C$ on validation folds and keep the test set for the end.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: by hand  
> $C=1$. Visit the points in the order E, F, G.
>
| Point | $x$ | $y$ |
| --- | --- | --- |
| E | 1 | $+1$ |
| F | $-2$ | $-1$ |
| G | 3 | $+1$ |
>
> (a) Run two passes. (b) Find the gap after pass 1. (c) Find the exact limit of $\alpha$ and $w$, and classify each point.

> [!check]- Answer & Why  
> The squared lengths are $2$, $5$ and $10$.
>
| Step | $g$ | New $\alpha$ | $w$ after |
| --- | --- | --- | --- |
| Pass 1, E | $1$ | $0.5$ | $(0.5,\,0.5)$ |
| Pass 1, F | $0.5$ | $0.1$ | $(0.7,\,0.4)$ |
| Pass 1, G | $-1.5$ | $0$ (clipped) | $(0.7,\,0.4)$ |
| Pass 2, E | $-0.1$ | $0.45$ | $(0.65,\,0.35)$ |
| Pass 2, F | $0.05$ | $0.11$ | $(0.67,\,0.34)$ |
| Pass 2, G | $-1.35$ | $0$ | $(0.67,\,0.34)$ |
>
> **(b)** $D=0.6-\tfrac12(0.49+0.16)=0.275$ and $P=0.325$, so the gap is $0.05$. All of it comes from E, which now has margin above $1$ while still holding a positive $\alpha$.
>
> **(c)** E and F end on the margin: $w_1+b=1$ and $-2w_1+b=-1$. So $w=(2/3,\,1/3)$. Solving $\sum_i\alpha_iy_iz_i=w$ gives $\alpha=(4/9,\,1/9,\,0)$. E and F are margin support vectors. G has margin $7/3$ and is not a support vector.

> [!question] Problem 2: from a blank file  
> Write `svm_dual_ascent` without looking. Run Problem 1 with `shuffle=False` and `max_epochs=2`. Which assertions should pass, and which check proves convergence on a longer run?

> [!check]- Answer & Why
>
> 
>
```python
X = np.array([[1.0], [-2.0], [3.0]])
y = np.array([1.0, -1.0, 1.0])
w, a, h = svm_dual_ascent(X, y, C=1.0, max_epochs=2, shuffle=False)
assert np.allclose(a, [0.45, 0.11, 0.0])
assert np.allclose(w, [0.67, 0.34])
w, a, h = svm_dual_ascent(X, y, C=1.0)
assert -1e-10 <= h[-1][1] - h[-1][0] <= 1e-6
```
>
> The first two checks test that your update matches the mathematics. The gap checks that the answer is near optimal. Your code needs four essentials: the constant column, the slope $g$, clipping, and a $w$ update using the clipped change.

> [!question] Transfer 1: a duplicated point  
> Add E′, an exact copy of E, and use the order E, E′, F, G. What does $\alpha_{E'}$ become with $C=1$? With $C=0.3$? Does $\alpha=0$ prove a point is off the margin?

> [!check]- Answer & Why
>
> - **$C=1$:** $\alpha_{E'}$ stays at $0$. E is updated exactly just before E′ is visited, so E′ always sees $g=0$. E takes the whole $4/9$.
> - **$C=0.3$:** on the first visit E is capped at $0.3$, leaving $g=0.4$ for E′, which takes $0.2$. Later E drops below the cap and tends to $4/9-0.2\approx0.244$, while E′ stays at $0.2$.
> - **No.** With $C=1$, E′ is exactly on the margin with $\alpha=0$. Only $\alpha>0$ forces margin at most $1$. The reverse direction does not hold.
>
> The solution $w$ is the same throughout. Only the way $\alpha$ is shared between identical points differs, so individual $\alpha$ values need not be unique.

> [!question] Transfer 2: code audit  
> A teammate writes `w += (g / q[i]) * y[i] * Z[i]` and still clips `alpha`. When does this go wrong, and which check catches it?

> [!check]- Answer & Why  
> It goes wrong as soon as clipping changes a value. Then $w$ receives a larger move than $\alpha$ did, and $w\ne\sum_i\alpha_iy_iz_i$. In the worked example this first happens at pass 3, point 3. The check `np.allclose(w, Z.T @ (a * y))` catches it. A run with no clipping would hide the bug, so test a case where the box actually binds.

---

### Retention Anchors

**Decision triggers**

- Linear SVM with a penalized bias or no bias: use single-coordinate ascent.
- Condition $\sum_i\alpha_iy_i=0$ present: move pairs (SMO).

**The update, in order:** slope $g_i=1-y_i\,w\cdot z_i$, step to $\alpha_i+g_i/\lVert z_i\rVert^2$, clip to $[0,C]$, then move $w$ by the actual change.

**Invariants to assert**

- $0\le\alpha_i\le C$
- $w=\sum_i\alpha_iy_iz_i$
- $D$ never decreases
- $P(w)\ge D(\alpha)$

**Error traps**

- One pass is not convergence.
- A non-zero $\alpha$ partway through training may still return to zero.
- $\alpha=0$ does not rule out a point lying on the margin.
- A small gap certifies the optimization, not generalization.
