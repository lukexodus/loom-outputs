## The Kernel Trick: Features You Never Build

### Advance Organizer

| Unit | What you had | What was missing |
| --- | --- | --- |
| ch02.it05, feature maps | A **feature map** $\phi(x)$ turns a row into extra columns (such as $x_1x_2$), so linear weights can draw curves. | You had to build and store every column. |
| ch07.it04–05, SVM dual | Training finds one number $\alpha_i$ per training row by coordinate ascent. | The rows were compared using plain dot products. |
| **This unit** | A shortcut that returns the dot product *of the expanded rows* without expanding them. |  |

One refresher from ch03.it02: a concave objective (a convex one flipped upside down) has no false peaks, so climbing uphill is enough.

**Setup used throughout.** The bias (the constant term of the boundary) is folded into the features as a constant 1. Each $\alpha_i$ then has only one constraint, $0 \le \alpha_i \le C$, so it can be updated on its own.

> [!question] Entry Prediction  
> Let $x=(1,2)$ and $z=(3,1)$.
>
> 1. Compute $(x\cdot z + 1)^2$.
> 2. Each row now has 1000 numbers instead of 2. To compare two rows using *every* squared and pairwise-product feature, roughly how many multiplications are unavoidable: about 1,000, or about 500,000?

> [!check]- Answer & Why
>
> 1. $x\cdot z = 3+2 = 5$, so $(5+1)^2 = 36$.
> 2. About 1,000 is enough. Building the features would take about 500,000 numbers per row, but a shortcut gets the same dot product without them. The rest of this unit shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a problem no straight line solves

A machine has two calibration offsets. A part is good ($y=+1$) when the offsets have the **same sign**, and defective ($y=-1$) when they differ.

| Row | $x_1$ | $x_2$ | $y$ | $x_1x_2$ |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | +1 | +1 |
| 2 | −1 | −1 | +1 | +1 |
| 3 | 1 | −1 | −1 | −1 |
| 4 | −1 | 1 | −1 | −1 |

No rule of the form $\text{sign}(w_1x_1+w_2x_2+b)$ works. Here is the proof:

- Rows 1 and 2 need $w_1+w_2+b>0$ and $-w_1-w_2+b>0$. Adding them gives $b>0$.
- Rows 3 and 4 need $w_1-w_2+b<0$ and $-w_1+w_2+b<0$. Adding them gives $b<0$.
- Both cannot be true.

The column $x_1x_2$ separates the classes perfectly. In real data you don't know which product matters, so you would add all of them.

#### Representational: two routes to one number

Take all terms up to degree 2, with some $\sqrt2$ scale factors whose purpose appears below:

$$
\phi(x) = (1,\ \sqrt2x_1,\ \sqrt2x_2,\ x_1^2,\ x_2^2,\ \sqrt2x_1x_2)
$$

For $x=(1,2)$ and $z=(3,1)$:

| Feature slot | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $\phi(x)$ | 1 | $\sqrt2$ | $2\sqrt2$ | 1 | 4 | $2\sqrt2$ |
| $\phi(z)$ | 1 | $3\sqrt2$ | $\sqrt2$ | 9 | 1 | $3\sqrt2$ |
| Product | 1 | 6 | 4 | 9 | 4 | 12 |

The products add to **36**, the same number as $(x\cdot z+1)^2$.

```mermaid
flowchart LR
    A["Rows x and z"] --> B["Long route: build 6 features per row"]
    B --> C["Dot product of 6 terms"]
    A --> D["Short route: x·z, add 1, square"]
    C --> E["Same number: 36"]
    D --> E
```

#### Abstract: the rule

Expand the short route to see why this always happens:

$$
(x_1z_1+x_2z_2+1)^2 = 1 + 2x_1z_1 + 2x_2z_2 + x_1^2z_1^2 + x_2^2z_2^2 + 2x_1x_2z_1z_2
$$

Each term splits into (something from $x$) × (the same thing from $z$). A factor of 2 splits as $\sqrt2\cdot\sqrt2$, which is where those scale factors come from.

A **kernel** is a function $k(x,z)$ that equals a dot product in some feature space (the space where $\phi(x)$ lives):

$$
k(x,z) = \phi(x)\cdot\phi(z)
$$

The dual touches rows only through dot products, so every one can be swapped:

| Quantity | Linear SVM | Kernel SVM |
| --- | --- | --- |
| Dual objective | $\sum_i\alpha_i - \tfrac12\sum_{i,j}\alpha_i\alpha_jy_iy_j\,(x_i\cdot x_j)$ | $\sum_i\alpha_i - \tfrac12\sum_{i,j}\alpha_i\alpha_jy_iy_j\,k(x_i,x_j)$ |
| Score for a new row | $\sum_i\alpha_iy_i\,(x_i\cdot x)$ | $\sum_i\alpha_iy_i\,k(x_i,x)$ |

The weight vector $w=\sum_i\alpha_iy_i\phi(x_i)$ still exists mathematically. You just never write it down.

#### The Gram matrix

The **Gram matrix** $K$ is the $n\times n$ table of all training-pair kernel values, $K_{ij}=k(x_i,x_j)$. The solver needs only $K$, $y$ and $C$.

For the four rows above with $k=(x\cdot z+1)^2$, a row against itself gives $(2+1)^2=9$. Every other pair has $x\cdot z$ equal to $0$ or $-2$, giving $1$.

$$
K=\begin{pmatrix}9&1&1&1\\1&9&1&1\\1&1&9&1\\1&1&1&9\end{pmatrix}
$$

#### Worked example: one pass of coordinate ascent

Write $f_i=\sum_j\alpha_jy_jK_{ij}$ for the current score of row $i$. The slope of the dual along $\alpha_i$ is $1-y_if_i$, and its curvature is $-K_{ii}$. Jumping to the top of that one-variable parabola, then clipping to the box, gives:

$$
\alpha_i \leftarrow \text{clip}\left(\alpha_i+\frac{1-y_if_i}{K_{ii}},\ 0,\ C\right)
$$

Start with every $\alpha=0$ and take $C=10$.

| Update | $f_i$ before | $y_if_i$ | New $\alpha_i$ | Why it moves this much |
| --- | --- | --- | --- | --- |
| $i=1$ | $0$ | $0$ | $1/9 \approx 0.111$ | Row 1 is short of margin 1 by 1. |
| $i=2$ | $1/9$ | $1/9$ | $8/81 \approx 0.099$ | Row 1 already helps row 2, so less is needed. |
| $i=3$ | $17/81$ | $-17/81$ | $98/729 \approx 0.134$ | Rows 1 and 2 push row 3 the wrong way, so more is needed. |
| $i=4$ | $55/729$ | $-55/729$ | $784/6561 \approx 0.119$ | Row 3 cancels part of that push. |

Repeated passes approach $\alpha_i = 1/8$. Check row 1: $f_1=\tfrac18(9+1-1-1)=1$. All four rows sit exactly on the margin, so all four are support vectors.

#### What did it learn?

For a new row $x$, let $s=x_1+x_2$ and $d=x_1-x_2$. Then:

$$
f(x)=\tfrac18\left[(s+1)^2+(1-s)^2-(d+1)^2-(1-d)^2\right]=\tfrac14(s^2-d^2)=x_1x_2
$$

The solver recovered the product feature, although $x_1x_2$ was never computed as a column during training.

#### Faded example: your turn

> [!question] Same data, linear kernel  
> Use $k(x,z)=x\cdot z+1$.
>
> 1. Fill in the first row of $K$.
> 2. Set every $\alpha_i=a$. Compute $f_1$.
> 3. What does this tell you about the margin, however large $a$ becomes?

> [!check]- Answer & Why
>
> 1. $(3,\,-1,\,1,\,1)$.
> 2. $f_1=a(3\cdot1+(-1)\cdot1+1\cdot(-1)+1\cdot(-1))=0$.
> 3. It stays 0. The contributions cancel because $w=0$. The dual keeps improving by raising every $\alpha_i$ until it hits $C$. This matches the proof that no straight line fits these rows.

---

### First-Principles Mechanism & Misconceptions

#### The solver, with the kernel as a plug-in

```python
import numpy as np

def linear(A, B):
    return A @ B.T + 1.0

def quadratic(A, B):
    return (A @ B.T + 1.0) ** 2

def fit_dual(X, y, kernel, C=10.0, sweeps=50):
    K = kernel(X, X)                      # Gram matrix, shape (n, n)
    alpha = np.zeros(len(y))
    for _ in range(sweeps):
        for i in range(len(y)):
            f_i = np.sum(alpha * y * K[i])
            step = (1.0 - y[i] * f_i) / K[i, i]   # K[i, i] >= 1 for both kernels
            alpha[i] = np.clip(alpha[i] + step, 0.0, C)
    return alpha

def decision(X_train, y_train, alpha, kernel, X_new):
    return kernel(X_new, X_train) @ (alpha * y_train)

X = np.array([[1, 1], [-1, -1], [1, -1], [-1, 1]], dtype=float)
y = np.array([1, 1, -1, -1], dtype=float)

a = fit_dual(X, y, quadratic)
assert np.allclose(a, 0.125)
X_new = np.array([[2.0, 0.5], [-3.0, 1.0]])
assert np.allclose(decision(X, y, a, quadratic, X_new), [1.0, -3.0])

a_lin = fit_dual(X, y, linear)
pred = np.where(decision(X, y, a_lin, linear, X) > 0, 1, -1)
assert np.mean(pred == y) <= 0.75
```

Only the `kernel` argument changes between the two models.

#### Misconception 1: "A kernel first computes the high-dimensional features"

> [!question] Predict  
> With 1000 input columns, how many degree-2 features would `quadratic` create in memory before multiplying?

> [!check]- Answer & Why  
> **Refute:** none. The line `(A @ B.T + 1.0) ** 2` does about 1000 multiplications per pair, one addition and one squaring. The explicit $\phi$ would have $(1001\times1002)/2 = 501{,}501$ entries per row, and no line of the code allocates them.
>
> **Repair:** $\phi$ is the *justification* for the number, not a *step* in computing it. The algebra was done once, on paper.

#### The validity condition

When is a function secretly a dot product? Suppose $k(x,z)=\phi(x)\cdot\phi(z)$. Pick any rows and any list of numbers $c$. Then:

$$
c^\top Kc=\sum_{i,j}c_ic_j\,\phi(x_i)\cdot\phi(x_j)=\Big\lVert\sum_i c_i\phi(x_i)\Big\rVert^2\ge 0
$$

A squared length cannot be negative. A symmetric matrix with $c^\top Kc\ge0$ for **every** $c$ is called **positive semidefinite** (PSD).

The condition for a valid kernel is that $k$ is symmetric and its Gram matrix is PSD for **every finite set of rows**. The argument above shows this is necessary. A standard theorem, used here without proof, says it is also sufficient: some feature map then exists.

#### Misconception 2: "Any similarity function is a valid kernel"

> [!question] Predict  
> Define $k(x,z)=1$ if $x$ and $z$ are within distance 1, otherwise $0$. It is symmetric, and every point is fully similar to itself. Is it valid? Test the points $0, 1, 2$ with $c=(1,-1,1)$.

> [!check]- Answer & Why  
> **Refute:**
>
> $$
> K=\begin{pmatrix}1&1&0\\1&1&1\\0&1&1\end{pmatrix},\quad Kc=(0,1,0),\quad c^\top Kc=-1
> $$
>
> No feature vectors can produce this table, because it would require a squared length of $-1$.
>
> **Repair:** "sounds like similarity" is not the test. Either exhibit a feature map, or prove PSD for all finite sets. One negative $c^\top Kc$ is enough to disprove validity.

**What breaks with an invalid kernel.** The dual is no longer guaranteed to be concave. The box still caps the objective, but coordinate ascent may stop at a point that is not the best one, and the result can depend on the starting point or update order. The margin interpretation is lost too.

#### Boundary conditions

**Memory grows as $n^2$.** At 8 bytes per number:

| Training rows $n$ | Gram entries | Memory |
| --- | --- | --- |
| 1,000 | $10^6$ | 8 MB |
| 10,000 | $10^8$ | 800 MB |
| 100,000 | $10^{10}$ | 80 GB |

The shortcut removes the cost of many *features*, not of many *rows*.

Other limits:

- The swap works only for algorithms that use rows **solely through dot products**.
- Scale matters, since large columns dominate $x\cdot z$. Fit standardization on the training fold only, then apply the kernel.
- Solve for $\alpha$ using $K(\text{train},\text{train})$. Score held-out rows with $K(\text{held-out},\text{train})$.
- More features mean more flexibility and more room to overfit. Choose the degree and $C$ on validation data, never on the test set.

---

### Contrasting Cases

| Function | Hidden features (2 columns) | Valid? | Consequence |
| --- | --- | --- | --- |
| $x\cdot z+1$ | $1, x_1, x_2$ | Yes | Straight boundaries only, so it fails on the offsets data. |
| $(x\cdot z)^2$ | $x_1^2, x_2^2, \sqrt2x_1x_2$ | Yes | Separates the offsets, but always scores $x$ and $-x$ alike. |
| $(x\cdot z+1)^2$ | All six above | Yes | Handles both straight and degree-2 boundaries. |
| "1 if within distance 1" | None can exist | **No** | Fails the PSD test on points $0,1,2$. |

The sign of the entries does **not** decide validity:

| Matrix | $c^\top Kc$ | Verdict |
| --- | --- | --- |
| $\begin{pmatrix}1&-1\quad -1&1\end{pmatrix}$ | $(c_1-c_2)^2$, never negative | PSD despite negative entries |
| $\begin{pmatrix}1&2\quad 2&1\end{pmatrix}$ | equals $-2$ at $c=(1,-1)$ | Not PSD despite all-positive entries |

---

### Exit Check (Unassisted Production)

Close the material above and write your answers before opening any key.

> [!question] 1. Mechanism recall  
> Explain in three sentences why an SVM can train and predict in a feature space it never constructs.

> [!check]- Answer & Why  
> The dual objective and the prediction score use rows only through dot products. A kernel returns the dot product of $\phi(x)$ and $\phi(z)$ directly from $x$ and $z$. So the solver stores $\alpha_i$ and the training rows with $\alpha_i>0$, and never needs $\phi$ or $w$.

> [!question] 2. Discrimination  
> Which are valid kernels? Give a feature map or a counterexample.  
> (a) $3(x\cdot z)+5$  
> (b) $-(x\cdot z)$  
> (c) $k_1+k_2$, where both are already valid

> [!check]- Answer & Why  
> (a) **Valid:** $\phi(x)=(\sqrt3x,\ \sqrt5)$, whose dot product is $3(x\cdot z)+5$.  
> (b) **Invalid:** for the single point $x=1$, $K=(-1)$ and $c=1$ gives $-1$. A row cannot have negative squared length.  
> (c) **Valid:** $c^\top(K_1+K_2)c=c^\top K_1c+c^\top K_2c\ge0$, and the sum stays symmetric. In feature terms, you place the two feature lists end to end.

> [!question] 3. Novel transfer  
> A temperature offset is good ($+1$) near zero and faulty ($-1$) at both extremes. Training rows are $x=-2, 0, 2$ with $y=-1,+1,-1$. Use $k=(xz+1)^2$ and $C=10$.  
> Build $K$. Assume all three rows sit on the margin and that the two outer $\alpha$ values are equal. Solve for them, simplify $f(x)$, and give the boundary.

> [!check]- Answer & Why
>
> $$
> K=\begin{pmatrix}25&1&9\\1&1&1\\9&1&25\end{pmatrix}
> $$
>
> Let the outer values be $a$ and the middle one $b$. The margin conditions are $f(0)=b-2a=1$ and $f(2)=b-34a=-1$. So $a=1/16$ and $b=9/8$, both inside the box.
>
> Then $f(x)=-\tfrac1{16}\left[(1-2x)^2+(1+2x)^2\right]+\tfrac98 = 1-\tfrac{x^2}{2}$.
>
> The boundary is $x=\pm\sqrt2$. A single threshold on $x$ could never keep the middle and reject both ends. The hidden $x^2$ feature does it.

> [!question] 4. Implementation  
> From a blank cell, write a function that searches for evidence that a matrix is **not** a valid Gram matrix. What can you conclude if it finds nothing?

> [!check]- Answer & Why
>
> 
>
```python
def find_violation(K, trials=1000, seed=0):
    if not np.allclose(K, K.T):
        return "not symmetric"
    rng = np.random.default_rng(seed)
    for _ in range(trials):
        c = rng.normal(size=len(K))
        if c @ K @ c < -1e-9:      # tolerance for rounding error
            return c
    return None
```
>
> Finding nothing proves **nothing**. Random trials can miss a bad direction, and one set of rows says nothing about other sets. The "within distance 1" function gives a perfectly PSD identity matrix on points $0,2,4$, yet it is invalid.

> [!question] 5. Spiral link  
> You have 50 rows, 1000 columns and want degree-2 behaviour. Compare the ch02.it05 approach (build $\phi$, then learn $w$) with the kernel dual. What does each learn, and how big is each matrix?

> [!check]- Answer & Why  
> The explicit approach builds a $50\times501{,}501$ matrix $\Phi$ and learns 501,501 weights. The kernel dual builds $K=\Phi\Phi^\top$, which is only $50\times50$, and learns 50 values of $\alpha$. It must also keep the training rows needed for prediction. With millions of rows and only a few columns, the comparison reverses and explicit features can be far cheaper.

---

### Retention Anchors

**Primitives**

- Kernel: $k(x,z)=\phi(x)\cdot\phi(z)$.
- Gram matrix: $K_{ij}=k(x_i,x_j)$, size $n\times n$.
- Validity: symmetric and $c^\top Kc\ge0$, for every finite set of rows and every $c$.

**Causal edges**

- The dual uses only dot products → a kernel can replace them.
- $c^\top Kc$ is a squared length → a negative value rules out any feature map.
- One entry per pair of rows → memory grows as $n^2$.

**Refuted**

- "The kernel builds the features first." It computes their dot product directly.
- "Any similarity score works." Symmetric and intuitive is not enough.

**Next (ch07.it07):** a more flexible kernel, and how to tune that flexibility honestly.
