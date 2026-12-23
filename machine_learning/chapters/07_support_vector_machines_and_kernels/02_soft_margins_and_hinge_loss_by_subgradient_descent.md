## Soft Margins and Hinge Loss by Subgradient Descent

### Advance Organizer

**Goal.** Build a linear support vector machine (SVM) from scratch and predict how its one main setting, $C$, changes it.

**Three refreshers:**

- **Margins:** for a label $y \in \{-1,+1\}$, the number $m = y(w\cdot x + b)$ is positive when the point $x$ is on the correct side of the boundary $w\cdot x+b=0$.
- **The kink:** at a sharp corner a function has no single slope, so we use a **subgradient**, meaning any slope of a line through the corner that stays under the function.
- **Mini-batch gradient descent:** we step against a gradient, which may be estimated from a random subset of rows.

**Where you are coming from.** The maximum-margin model minimizes $\tfrac12\lVert w\rVert^2$ while requiring every margin $m_i \ge 1$. The strip between the lines $w\cdot x+b=\pm1$ has width $2/\lVert w\rVert$, so a smaller $w$ means a wider strip.

**When this procedure applies:** two classes, a roughly straight boundary, numeric features on comparable scales, and data that may overlap or contain noisy points.

The running dataset has one feature. Note the odd point at $x=1$.

| $x$ | $-3$ | $-2$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- |
| $y$ | $-1$ | $-1$ | $-1$ (odd one) | $+1$ | $+1$ |

> [!question] Entry Prediction  
> Charge each point a **shortfall** $\max(0,\,1-m)$: how far its margin falls below 1. Score a model by $\tfrac12 w^2 + C\times(\text{total shortfall})$, where lower is better. Take $C=1$.
>
> - Model A: $w=2,\ b=-3$. Every point has margin at least 1.
> - Model B: $w=0.5,\ b=0$. The strip is four times wider, but $x=1$ is on the wrong side.
>
> Which scores lower? What changes if $C=10$?

> [!check]- Answer & Why  
> Model A has no shortfall, so its score is $\tfrac12(4)=2$.
>
> Model B has margin $-0.5$ at $x=1$, so its shortfall there is $1.5$. All other margins are at least 1. Its score is $0.125 + C(1.5)$.
>
> - At $C=1$: B scores $1.625$ and **beats the model with no violations**.
> - At $C=10$: B scores $15.125$, so A wins.
>
> **Why:** $C$ is the price of a violation. When violations are cheap, a wide strip is worth one mistake. When they are expensive, the boundary bends to satisfy every point.

### Conceptual Why + Worked Example

#### Step 1: Slack turns a hard rule into a priced rule

Requiring every $m_i\ge1$ has two problems. One odd point can squeeze the strip. If the classes overlap, no $(w,b)$ satisfies all the rules at once.

So we let each point fall short by an amount $\xi_i \ge 0$ (Greek "xi"), called its **slack**, and we charge for it:

$$
\min_{w,b,\xi}\ \tfrac12\lVert w\rVert^2 + C\sum_{i=1}^{n}\xi_i \quad\text{subject to}\quad y_i(w\cdot x_i+b)\ge 1-\xi_i,\quad \xi_i\ge0
$$

The number $C>0$ is chosen by you before training. It sets the price of one unit of slack.

#### Step 2: Slack is exactly the hinge loss

Fix $w$ and $b$, so every margin $m_i$ is a known number.

1. The rules say $\xi_i \ge 1-m_i$ and $\xi_i\ge 0$.
2. So $\xi_i$ must be at least the larger of those two numbers.
3. Because $C>0$, any extra slack only raises the cost.
4. Therefore the best choice is $\xi_i=\max(0,\,1-m_i)$.

That expression is the **hinge loss**. Substituting it removes both the slack variables and the rules:

$$
J(w,b)=\underbrace{\tfrac12\lVert w\rVert^2}_{\text{L2 penalty}}+C\sum_{i=1}^{n}\underbrace{\max\big(0,\;1-y_i(w\cdot x_i+b)\big)}_{\text{hinge loss}}
$$

| Margin $m$ | Where the point sits | Hinge loss |
| --- | --- | --- |
| $m>1$ | correct side, outside the strip | $0$ |
| $m=1$ | correct side, on the strip's edge | $0$ |
| $0<m<1$ | **correct side**, inside the strip | between $0$ and $1$ |
| $m=0$ | on the boundary | $1$ |
| $m<0$ | wrong side | above $1$ |

**Refuting a misconception:** "correctly classified points never cost anything." A point with $m=0.5$ is classified correctly and still pays $0.5$. The hinge asks for correct *with room to spare*.

#### Step 3: How this connects to ridge and logistic regression

**Ridge.** Dividing $J$ by $C$ gives $\sum \text{hinge} + \lambda\lVert w\rVert^2$ with $\lambda = \dfrac{1}{2C}$. This is the ridge pattern (data loss plus L2 penalty) with a different data loss. As in ridge, the intercept $b$ is not penalized.

**Refuting a misconception:** "larger $C$ means stronger regularization." It is the reverse. $C$ multiplies the **data** term, so large $C$ means small $\lambda$, which means **weak** regularization.

**Logistic regression.** With labels $\pm1$, cross-entropy for one point is $\ln(1+e^{-m})$. Both losses depend only on the margin.

**Hinge loss versus log loss (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 310" width="100%" role="img" aria-label="Loss against margin: hinge, log loss and zero-one mistake count">  
<g stroke="currentColor" stroke-width="1" fill="none">  
<line x1="60" y1="260" x2="470" y2="260" />  
<line x1="220" y1="30" x2="220" y2="260" opacity="0.35" />  
<line x1="300" y1="30" x2="300" y2="260" opacity="0.35" stroke-dasharray="3 3" />  
<line x1="60" y1="30" x2="60" y2="260" />  
</g>  
<polyline points="60,35 300,260 460,260" fill="none" stroke="currentColor" stroke-width="3" />  
<polyline points="60,100 140,162 220,208 300,237 380,250 460,256" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="8 4" />  
<polyline points="60,185 220,185 220,260" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="2 4" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="52" y="278">-2</text><text x="132" y="278">-1</text><text x="217" y="278">0</text><text x="297" y="278">1</text><text x="377" y="278">2</text><text x="457" y="278">3</text>  
<text x="44" y="189">1</text><text x="44" y="114">2</text><text x="44" y="39">3</text>  
<text x="230" y="300">margin m</text><text x="8" y="20">loss</text>  
<text x="100" y="55">hinge (solid)</text>  
<text x="70" y="140">log loss (dashed)</text>  
<text x="70" y="202">mistake count (dotted)</text>  
<text x="308" y="45">m = 1: hinge reaches 0</text>  
</g>  
</svg>

The hinge is **exactly zero** once $m\ge1$, so comfortably correct points stop pushing on the model. Log loss gets small but never reaches zero. Log loss came from a likelihood, while the hinge did not, so an SVM score $w\cdot x+b$ is **not a probability**.

#### Step 4: The subgradient

$J$ is convex (an L2 bowl plus "maximum of two straight lines" terms), so any local minimum is global. But the hinge has a kink at $m=1$.

As a function of $m$, its slope is $-1$ for $m<1$ and $0$ for $m>1$. At $m=1$ any value from $-1$ to $0$ is a valid subgradient, and we pick $0$. The chain rule with $\partial m/\partial w = yx$ and $\partial m/\partial b=y$ gives:

$$
g_w = w - C\sum_{i:\,m_i<1} y_i x_i \qquad g_b = -C\sum_{i:\,m_i<1} y_i
$$

Call the points with $m_i<1$ **active**. The $w$ term shrinks the weights. Each active point pulls the boundary toward satisfying it.

**Primal subgradient training** means applying these updates directly to $w$ and $b$:

```mermaid
flowchart TD
    A["Start: w = 0, b = 0"] --> B["Compute every margin m_i"]
    B --> C["Active set: points with m_i below 1"]
    C --> D["g_w = w - C * sum of y_i x_i over active<br/>g_b = - C * sum of y_i over active"]
    D --> E["Step: w = w - eta_t g_w, b = b - eta_t g_b"]
    E --> F["Evaluate J and keep the best w, b so far"]
    F --> G{"Step budget used?"}
    G -- No --> B
    G -- Yes --> H["Return the best w, b"]
```

#### Step 5: Worked trace by hand

Take $C=1$, start at Model A ($w=2,\ b=-3$), and use a fixed step $\eta=0.25$.

| Step | $(w,b)$ | Margins at $x=-3,-2,1,2,3$ | $J$ | Active | $(g_w,g_b)$ |
| --- | --- | --- | --- | --- | --- |
| 0 | $(2,\,-3)$ | $9,\,7,\,1,\,1,\,3$ | $2.000$ | none | $(2,\,0)$ |
| 1 | $(1.5,\,-3)$ | $7.5,\,6,\,1.5,\,0,\,1.5$ | $2.125$ | $x=2$ | $(-0.5,\,-1)$ |
| 2 | $(1.625,\,-2.75)$ | $7.625,\,6,\,1.125,\,0.5,\,2.125$ | $1.820$ | $x=2$ | $(-0.375,\,-1)$ |

- **Step 0:** no point is active, so only the penalty acts and $w$ shrinks.
- **Step 1:** $J$ went **up**. At a kink, a subgradient step is not guaranteed to go downhill. This is why we keep the best iterate.
- **Step 1 update:** $x=2$ is now short of margin, so it pushes back. With $y x = 2$, we get $g_w = 1.5-2=-0.5$.
- **Step 2:** $J$ is now below its starting value.

#### Step 6: The solver

Two choices need a reason. The step size **decays** like $1/\sqrt t$, because subgradients do not fade to zero near a kink and a fixed step keeps bouncing. It is also divided by about $Cn$, because the data part of the gradient grows with both.

```python
import numpy as np

class LinearSVM:
    def __init__(self, C=1.0, steps=20000, eta0=0.5):
        self.C, self.steps, self.eta0 = C, steps, eta0

    def objective(self, w, b, X, y):
        slack = np.maximum(0.0, 1.0 - y * (X @ w + b))   # hinge per row
        return 0.5 * (w @ w) + self.C * slack.sum()      # b is not penalized

    def subgradient(self, w, b, X, y):
        active = y * (X @ w + b) < 1                     # boolean mask over rows
        g_w = w - self.C * (y[active] @ X[active])
        g_b = -self.C * y[active].sum()
        return g_w, g_b

    def fit(self, X, y):
        assert set(np.unique(y)) <= {-1, 1}, "labels must be -1 or +1"
        w, b = np.zeros(X.shape[1]), 0.0
        best = (self.objective(w, b, X, y), w, b)
        scale = max(1.0, self.C * len(y))
        for t in range(1, self.steps + 1):
            g_w, g_b = self.subgradient(w, b, X, y)
            eta = self.eta0 / (scale * np.sqrt(t))
            w, b = w - eta * g_w, b - eta * g_b
            J = self.objective(w, b, X, y)
            if J < best[0]:                              # not every step improves
                best = (J, w, b)
        self.J_, self.w_, self.b_ = best
        return self

    def predict(self, X):
        return np.where(X @ self.w_ + self.b_ >= 0, 1, -1)

X = np.array([[-3.], [-2.], [1.], [2.], [3.]])
y = np.array([-1, -1, -1, 1, 1])

for C in [0.01, 0.1, 1.0, 10.0]:
    m = LinearSVM(C).fit(X, y)
    width = 2 / np.linalg.norm(m.w_)
    errors = (m.predict(X) != y).sum()
    print(f"C={C:<5} width={width:6.2f}  J={m.J_:.3f}  errors={errors}")
```

Output:

```text
C=0.01  width= 33.33  J=0.038  errors=2
C=0.1   width=  5.00  J=0.240  errors=1
C=1.0   width=  2.00  J=1.500  errors=1
C=10.0  width=  1.00  J=2.000  errors=0
```

For a mini-batch $B$ of rows, multiply the data part of each subgradient by $n/\lvert B\rvert$, so that on average it matches the full sum.

#### Step 7: Predicting what $C$ does

**Claim:** at the true minimum, raising $C$ never increases total hinge loss and never widens the strip.

**Proof.** Let $R=\tfrac12\lVert w\rVert^2$ and $H$ be total hinge. Let solution 1 be best at $C_1$ and solution 2 be best at $C_2$. Each beats the other at its own price:

$$
R_1+C_1H_1\le R_2+C_1H_2 \qquad R_2+C_2H_2\le R_1+C_2H_1
$$

Adding them gives $(C_1-C_2)(H_1-H_2)\le0$. So if $C_2>C_1$, then $H_2\le H_1$. The first inequality then gives $R_1-R_2\le C_1(H_2-H_1)\le 0$, so $\lVert w_2\rVert\ge\lVert w_1\rVert$. ∎

So **larger $C$ gives a narrower (or equal) strip and less (or equal) total slack.**

**A detail at $C=1$.** Every $b$ from $-2$ to $-1$ gives the same $J=1.5$. At $b=-1.5$ all five points are classified correctly, yet total hinge is still $1$. The run above landed near $b=-1$, which puts $x=1$ just on the wrong side. When comparing solvers, compare $J$ first, because the minimizing $b$ need not be unique.

### Faded Example

Now there are two features. Use $C=1$, $\eta=0.2$, $w=(0.5,\,0.5)$, $b=-1.5$.

| Point | $x$ | $y$ | Margin |
| --- | --- | --- | --- |
| P | $(2,2)$ | $+1$ | $0.5$ (given) |
| Q | $(0,0)$ | $-1$ | ① ____ |
| R | $(3,1)$ | $-1$ | ② ____ |

> [!question] Fill in the missing steps
>
> - ③ $J = \tfrac12\lVert w\rVert^2 + C\sum\text{hinge}$ = ____
> - ④ Active points: ____
> - ⑤ $g_w$ = ____ and $g_b$ = ____
> - ⑥ New $w$ = ____ and new $b$ = ____
> - ⑦ New $J$ = ____
> - ⑧ Code for the active mask: `active = ____`

> [!check]- Answer & Why
>
> - ① $m_Q=(-1)(0-1.5)=1.5$.
> - ② $m_R=(-1)(1.5+0.5-1.5)=-0.5$, which is on the wrong side.
> - ③ Hinges are $0.5,\ 0,\ 1.5$. So $J=0.25+2.0=2.25$.
> - ④ P and R, since their margins are below 1. P is correctly classified but still active.
> - ⑤ $\sum y x = (2,2)-(3,1)=(-1,1)$, so $g_w=(0.5,0.5)-(-1,1)=(1.5,-0.5)$. Also $g_b=-(1-1)=0$.
> - ⑥ $w=(0.2,\,0.6)$ and $b=-1.5$. The two active labels cancel, so $b$ does not move.
> - ⑦ The margins become $0.1,\ 1.5,\ 0.3$. So $J=0.2+(0.9+0+0.7)=1.8$.
> - ⑧ `y * (X @ w + b) < 1`. The threshold is **1**, not 0. Using 0 would update only on mistakes and drop the demand for spare room.

### Boundary Conditions & Failure Modes

#### Very large $C$: chasing noisy points

Without the point at $x=1$, the maximum-margin solution is $w=0.5,\ b=0$, with width **4**. With that point and $C=10$, the width is **1**. One point moved the boundary from $0$ to $1.5$. Zero training errors here says nothing about new data.

In bias-variance terms, large $C$ tends toward lower bias and higher variance. Once all the hinge losses are zero, raising $C$ further changes nothing in the exact solution. It only makes this solver slower and more delicate.

#### Very small $C$: ignoring the data

At $C=0.01$ the weights are tiny and the model predicts $-1$, the majority class, everywhere. It has become a baseline predictor. This is underfitting.

#### Unscaled features: a distorted margin

The penalty $w_1^2+w_2^2$ depends on the units of the features. Take a positive point at $(1,1)$ and a negative point at $(-1,-1)$.

| Units used for training | Maximum-margin boundary, written in original units |
| --- | --- |
| Original | $x_1+x_2=0$: both features matter equally |
| Feature 2 multiplied by 1000 | $x_1+10^6x_2=0$: feature 1 is almost ignored |

A large-scale feature needs only a tiny weight to have a big effect, so it is cheap under the penalty and dominates. Standardize first, using **training-fold statistics only**:

```python
mu, sd = X_train.mean(axis=0), X_train.std(axis=0)   # drop constant columns first
model = LinearSVM(C=1.0).fit((X_train - mu) / sd, y_train)
pred = model.predict((X_val - mu) / sd)              # reuse mu and sd
```

Good scaling also improves conditioning, which helps subgradient descent converge.

#### Other ways it breaks

- **Labels coded 0/1:** every 0-labeled row gets margin 0 and contributes $yx=0$, so it can never pull on the model. Convert to $-1/+1$.
- **Curved class boundary:** no choice of $C$ makes a straight line bend.
- **Choosing $C$:** training error is the wrong guide. Try values such as $0.01, 0.1, 1, 10$ with cross-validation, scaling inside each fold, and keep the test set for the final estimate.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build and verify  
> Close the code above.
>
> (a) From a blank file, write `svm_step(w, b, X, y, C, eta)` returning the new `w`, the new `b`, and the new $J$.
>
> (b) By hand, compute one step for $C=2$, $\eta=0.1$, $w=(0,1)$, $b=-0.5$ on these rows: $(1,2)$ with $y=+1$; $(2,0)$ with $y=-1$; $(-1,-1)$ with $y=-1$. Give $J$ before and after.
>
> (c) Turn your hand result into `assert` checks on your function.

> [!check]- Answer & Why  
> **Hand calculation.** The margins are $1.5,\ 0.5,\ 1.5$. Only the second row is active. Before the step, $J=0.5+2(0.5)=1.5$.
>
> $g_w=(0,1)-2(-1)(2,0)=(4,\,1)$ and $g_b=-2(-1)=2$.
>
> The new values are $w=(-0.4,\,0.9)$ and $b=-0.7$. The new margins are $0.7,\ 1.5,\ 1.2$, so $J=0.485+2(0.3)=1.085$.
>
> **Code.**
>
> 
>
```python
import numpy as np

def svm_step(w, b, X, y, C, eta):
    active = y * (X @ w + b) < 1
    w_new = w - eta * (w - C * (y[active] @ X[active]))
    b_new = b - eta * (-C * y[active].sum())
    hinge = np.maximum(0.0, 1.0 - y * (X @ w_new + b_new))
    return w_new, b_new, 0.5 * (w_new @ w_new) + C * hinge.sum()

X = np.array([[1., 2.], [2., 0.], [-1., -1.]])
y = np.array([1, -1, -1])
w, b, J = svm_step(np.array([0., 1.]), -0.5, X, y, C=2.0, eta=0.1)
assert np.allclose(w, [-0.4, 0.9])
assert np.isclose(b, -0.7)
assert np.isclose(J, 1.085)
```
>
> **Why it matters:** the first row was inactive before the step and ends with margin $0.7$, so it will be active next time. The active set must be recomputed at every step.

> [!question] Problem 2: transfer to a new situation  
> On the five-point dataset, $C=0.5$ gives strip width $4$. A colleague accidentally appends a second copy of every row and retrains with the same $C=0.5$.
>
> (a) Predict the new width and explain why.
>
> (b) They then run ordinary 5-fold cross-validation on the 10 rows to choose $C$. What is wrong, and how do you fix it?

> [!check]- Answer & Why  
> **(a) Width 2.** Each hinge term now appears twice, so $0.5\sum_{10\text{ rows}} = 1.0\sum_{5\text{ rows}}$. The objective is identical to $C=1$ on the original data. Because this objective uses a **sum**, the strength of regularization relative to the data depends on the number of rows as well as on $C$. Refitting on a much larger set therefore changes what a given $C$ means.
>
> **(b) Group leakage.** One copy of a row can be in the training folds while its twin is in the validation fold, so the validation score is optimistic and may favor too large a $C$. Remove the duplicates. If repeated rows are legitimate (for example, several records from one patient), use group-aware folds so that related rows stay together.

### Retention Anchors

**Decision triggers**

| You observe | Consider |
| --- | --- |
| Classes overlap or a few points look noisy | Soft margin, with $C$ chosen by cross-validation |
| Training score far above validation score | Smaller $C$ (more regularization) |
| Both scores poor, weights near zero | Larger $C$, or better features |
| Feature scales differ widely | Standardize inside each training fold |
| You need probabilities | Logistic regression, or a separate calibration step |

**Invariants**

- Best slack $=\max(0,\,1-\text{margin})=$ hinge loss.
- Active means margin **below 1**, not below 0.
- $g_w = w - C\sum_{\text{active}} y_ix_i$ and $g_b=-C\sum_{\text{active}} y_i$.
- Larger $C$ means less regularization, a narrower or equal strip, and less or equal total hinge (at the true minimum).

**Error traps**

- "Correctly classified, so zero loss." False whenever $0<m<1$.
- "Large $C$, strong regularization." It is the opposite.
- "$J$ rose, so there is a bug." One subgradient step may raise $J$. Track the best value, and check the gradient by finite differences away from kinks.
- Returning the last iterate instead of the best one.
- Scaling with statistics from all the data.
