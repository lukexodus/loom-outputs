## PCA: Directions of Maximum Variance

### Advance Organizer

**Goal.** Replace several numeric features with fewer new numbers while losing as little of the data's spread as possible. You will derive the method, code it and test where it fails. The method is **principal component analysis (PCA)**.

**Three refreshers:**

- **Least-squares geometry:** the best approximation of a point on a line or plane leaves a leftover (**residual**) at right angles to that line or plane.
- **Lagrangian:** to maximize a function subject to an equality rule, subtract a multiplier times the rule, then set the gradient to zero.
- **Covariance matrix:** for **centred** data (each column has had its mean subtracted), $C$ holds each feature's variance on its diagonal and the covariances elsewhere.

**When to reach for PCA:** your features are numeric and correlated, and you want to compress, plot or de-correlate them. PCA never looks at a target $y$, so it is an unsupervised method.

**Notation.** $x_i$ is row $i$, $\mu$ is the vector of column means, $\tilde{x}_i = x_i - \mu$ is the centred row, and there are $n$ rows and $d$ features. This unit uses $C = \frac{1}{n}\tilde{X}^\top \tilde{X}$. Dividing by $n-1$ instead gives the same directions and the same variance ratios.

### The data we will use

| Row | Raw $(x_1, x_2)$ | Centred $(\tilde{x}_1, \tilde{x}_2)$ |
| --- | --- | --- |
| P | (30, 35) | (10, 5) |
| Q | (22, 41) | (2, 11) |
| R | (18, 19) | (−2, −11) |
| S | (10, 25) | (−10, −5) |

The mean is $\mu = (20, 30)$. From the centred columns:

$$
C=\begin{bmatrix}52 & 36\\ 36 & 73\end{bmatrix}
$$

> [!question] Entry Prediction  
> You may build one new number per row, $z = v_1\tilde{x}_1 + v_2\tilde{x}_2$.
>
> 1. Feature 1 has variance 52 and feature 2 has variance 73. Can $z$ have variance above 73 if $v_1^2 + v_2^2 = 1$?
> 2. What goes wrong if you maximize the variance of $z$ with no limit on $v_1$ and $v_2$?

> [!check]- Answer & Why
>
> 1. **Yes, it can reach 100.** The two features rise together, so a weighted mix lines up with that shared movement better than either axis does.
> 2. **There is no maximum.** Multiplying both weights by 10 multiplies the variance by 100 without changing the direction. Fixing the length of $v$ at 1 makes the comparison about direction only.

### Conceptual Why + Worked Example

#### Step 1: Measure variance along a direction

A **unit direction** is a vector $v$ with length 1, so $v^\top v = 1$. The number $z_i = v^\top \tilde{x}_i$ is the position of row $i$ along that direction. We call it the row's **score**.

Try $v = (0.6, 0.8)$. The scores for P, Q, R, S are $10, 10, -10, -10$. Their mean is 0, so their variance is the average square, which is **100**.

| Direction $v$ | Variance of scores |
| --- | --- |
| (1, 0), feature 1 alone | 52 |
| (0, 1), feature 2 alone | 73 |
| $(1,1)/\sqrt{2}$ | 98.5 |
| (0.6, 0.8) | 100 |
| (−0.8, 0.6), at right angles to the row above | 25 |

Now the general formula. Scores of centred data always average 0, so:

$$
\text{Var}(z)=\frac1n\sum_i (v^\top\tilde{x}_i)^2=\frac1n\sum_i v^\top\tilde{x}_i\,\tilde{x}_i^\top v = v^\top\Big(\frac1n\sum_i\tilde{x}_i\tilde{x}_i^\top\Big)v = v^\top C v
$$

One matrix, $C$, therefore tells you the variance in **every** direction.

#### Step 2: Derive $Cv = \lambda v$

We want to maximize $v^\top C v$ subject to $v^\top v = 1$. The Lagrangian is

$$
\mathcal{L}(v,\lambda)=v^\top C v-\lambda\,(v^\top v-1)
$$

$C$ is **symmetric** (it equals its own transpose), so the gradient of $v^\top C v$ is $2Cv$. Setting the gradient to zero gives

$$
2Cv-2\lambda v=0 \quad\Longrightarrow\quad \boxed{Cv=\lambda v}
$$

So every candidate is an eigenvector of $C$. To see which one wins, multiply both sides on the left by $v^\top$:

$$
v^\top C v=\lambda\, v^\top v=\lambda
$$

**The eigenvalue is the variance along its eigenvector.** A maximum exists (a continuous function on the unit circle or sphere attains one), so it is the eigenvector with the largest $\lambda$. That direction is the **first principal component**, PC1.

#### Step 3: Solve our example

We need a nonzero $v$ with $(C-\lambda I)v = 0$. For a $2\times2$ matrix, this requires the two rows of $C - \lambda I$ to be dependent (rank below 2):

$$
(52-\lambda)(73-\lambda)=36\times36 \;\Rightarrow\; \lambda^2-125\lambda+2500=0 \;\Rightarrow\; \lambda=100 \text{ or } 25
$$

For $\lambda = 100$, the first row reads $-48v_1 + 36v_2 = 0$, so $v$ is proportional to $(3,4)$. Scaling to length 1 gives $v_1 = (0.6, 0.8)$. For $\lambda = 25$, the same method gives $v_2 = (-0.8, 0.6)$.

From here on, $v_1$ and $v_2$ name whole direction vectors, not single weights.

**Refute a misconception: "PCA selects some of the original features."** It does not. PC1's score is $0.6\tilde{x}_1 + 0.8\tilde{x}_2$, a blend of both. You still have to measure both features to compute it. The blend has variance 100, which neither original column reaches.

#### Step 4: Project, then reconstruct

**Projecting** turns each row into its score. **Reconstructing** places that score back on the line in the original coordinates:

$$
z_i=v^\top(x_i-\mu),\qquad \hat{x}_i=\mu+z_i\,v
$$

For row P, $z = 10$ and $\hat{x} = (20,30) + 10\,(0.6, 0.8) = (26, 38)$. The original was $(30,35)$, so the residual is $(4,-3)$, with squared length 25.

(svg_diagram) PC1 minimizes perpendicular residuals; regression minimizes vertical ones.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 370 400" width="370" role="img" aria-label="PCA versus regression residuals (svg_diagram)">  
<title>PCA versus regression residuals (svg_diagram)</title>  
<line x1="10" y1="200" x2="350" y2="200" stroke="#888" stroke-width="1" />  
<line x1="180" y1="10" x2="180" y2="390" stroke="#888" stroke-width="1" />  
<line x1="63" y1="356" x2="297" y2="44" stroke="`#2563eb`" stroke-width="2.5" />  
<line x1="15" y1="314" x2="345" y2="86" stroke="`#d97706`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="210" y1="35" x2="210" y2="179" stroke="`#d97706`" stroke-width="2" stroke-dasharray="2 4" />  
<line x1="330" y1="125" x2="270" y2="80" stroke="`#dc2626`" stroke-width="2" />  
<line x1="210" y1="35" x2="270" y2="80" stroke="`#dc2626`" stroke-width="2" />  
<line x1="150" y1="365" x2="90" y2="320" stroke="`#dc2626`" stroke-width="2" />  
<line x1="30" y1="275" x2="90" y2="320" stroke="`#dc2626`" stroke-width="2" />  
<circle cx="330" cy="125" r="5" fill="currentColor" />  
<circle cx="210" cy="35" r="5" fill="currentColor" />  
<circle cx="150" cy="365" r="5" fill="currentColor" />  
<circle cx="30" cy="275" r="5" fill="currentColor" />  
<circle cx="270" cy="80" r="4" fill="`#2563eb`" />  
<circle cx="90" cy="320" r="4" fill="`#2563eb`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="338" y="122">P</text>  
<text x="192" y="32">Q</text>  
<text x="156" y="382">R</text>  
<text x="12" y="270">S</text>  
<text x="300" y="40">PC1</text>  
<text x="232" y="186">regression line</text>  
<text x="330" y="216">x̃₁</text>  
<text x="156" y="18">x̃₂</text>  
</g>  
</svg>

This links back to least-squares geometry, with one difference. Regressing $x_2$ on $x_1$ treats $x_2$ as the target and measures **vertical** misses; its slope here is $36/52 \approx 0.69$. PCA has no target and measures **perpendicular** misses; its slope is $0.8/0.6 \approx 1.33$.

#### Step 5: Why maximum variance means minimum reconstruction error

The **reconstruction error** $J(v)$ is the average squared distance between $x_i$ and $\hat{x}_i$. Let $r_i = \tilde{x}_i - z_i v$ be the residual. Then

$$
v^\top r_i = v^\top\tilde{x}_i - z_i\,v^\top v = z_i - z_i = 0
$$

The residual is at right angles to $v$, so Pythagoras applies:

$$
\lVert\tilde{x}_i\rVert^2 = z_i^2 + \lVert r_i\rVert^2
$$

Average over all rows:

$$
\underbrace{\text{total variance}}_{\text{fixed by the data}} = \underbrace{v^\top C v}_{\text{kept}} + \underbrace{J(v)}_{\text{lost}}
$$

The left side does not depend on $v$. **Making the kept part as large as possible is the same act as making the lost part as small as possible.** Check: $52 + 73 = 125 = 100 + 25$.

#### Step 6: More components and the explained variance ratio

For $k$ components, put $v_1, \dots, v_k$ in the columns of $V$. They must be **orthonormal**: each has length 1 and each pair is at right angles.

$$
z_i = V^\top\tilde{x}_i,\qquad \hat{x}_i=\mu+V z_i
$$

A symmetric $C$ has $d$ orthonormal eigenvectors (a standard theorem, used here without proof). Order them so that $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d$. Keeping all $d$ rebuilds each row exactly. Keeping $k$ leaves a residual made of the other directions, so the error is $\lambda_{k+1} + \dots + \lambda_d$.

The **explained variance ratio** is the share of total variance along one component:

$$
\text{EVR}_j=\frac{\lambda_j}{\lambda_1+\dots+\lambda_d}
$$

Here PC1 has $100/125 = 0.80$ and PC2 has $0.20$. For $k$ components, add their ratios.

#### Step 7: Code it with no black boxes

```mermaid
flowchart LR
    A[Training rows X] --> B[fit: column means]
    B --> C[Centre and build C]
    C --> D[Power iteration and deflation]
    D --> E[Stored mean and V]
    E --> F[transform: scores Z]
    F --> G[inverse_transform: X hat]
    E --> G
```

**Power iteration** repeatedly multiplies a vector by the matrix and rescales it to length 1, which pulls it toward the top eigenvector. **Deflation** then subtracts that component so the next one can be found.

```python
import numpy as np

def top_eigen(A, rng, steps=1000, tol=1e-12):
    v = rng.normal(size=A.shape[0])            # random starting direction
    v = v / np.linalg.norm(v)
    for _ in range(steps):
        w = A @ v
        size = np.linalg.norm(w)
        assert size > 0, "no variance left: k is too large"
        w = w / size                           # keep unit length
        done = np.linalg.norm(w - v) < tol
        v = w
        if done:
            break
    return v @ A @ v, v                        # eigenvalue, eigenvector

class PCA:
    def __init__(self, k, seed=0):
        self.k = k
        self.seed = seed

    def fit(self, X):                          # learn from training rows only
        self.mean_ = X.mean(axis=0)
        Xc = X - self.mean_
        A = Xc.T @ Xc / len(X)
        self.total_var_ = np.sum(Xc**2) / len(X)
        rng = np.random.default_rng(self.seed)
        values, vectors = [], []
        for _ in range(self.k):
            lam, v = top_eigen(A, rng)
            values.append(lam)
            vectors.append(v)
            A = A - lam * np.outer(v, v)       # deflate
        self.var_ = np.array(values)
        self.V_ = np.column_stack(vectors)     # shape (d, k)
        self.ratio_ = self.var_ / self.total_var_
        return self

    def transform(self, X):                    # (n, d) -> (n, k)
        return (X - self.mean_) @ self.V_      # reuse the training mean

    def inverse_transform(self, Z):            # (n, k) -> (n, d)
        return Z @ self.V_.T + self.mean_

X = np.array([[30., 35.], [22., 41.], [18., 19.], [10., 25.]])
model = PCA(k=1).fit(X)
X_hat = model.inverse_transform(model.transform(X))
error = np.mean(np.sum((X - X_hat)**2, axis=1))

assert np.allclose(model.var_, [100])
assert np.allclose(model.ratio_, [0.8])
assert np.allclose(error, 25)
assert np.allclose(X_hat, [[26, 38], [26, 38], [14, 22], [14, 22]])
```

An eigenvector's sign is arbitrary: $v$ and $-v$ describe the same line. If $v$ flips, the scores flip too, and $\hat{x}$ stays the same.

### Faded Example

#### Part A: Derive the second component

PC2 should have the most variance among unit directions at right angles to $v_1$. With two rules there are two multipliers:

$$
\mathcal{L}=v^\top Cv-\lambda\,(v^\top v-1)-\beta\,(v^\top v_1)
$$

> [!question] Fill the gaps
>
> 1. Set the gradient with respect to $v$ to zero: ______ $= 0$.
> 2. Multiply on the left by $v_1^\top$ and show that $\beta =$ ______.
> 3. What equation is left, and which solution do you choose?

> [!check]- Answer & Why
>
> 1. $2Cv - 2\lambda v - \beta v_1 = 0$.
> 2. $2v_1^\top Cv - 2\lambda v_1^\top v - \beta v_1^\top v_1 = 0$. Symmetry gives $v_1^\top C v = (Cv_1)^\top v = \lambda_1 v_1^\top v = 0$. The middle term is 0 and $v_1^\top v_1 = 1$, so $\beta = 0$.
> 3. $Cv = \lambda v$ again. Choose the largest eigenvalue among eigenvectors at right angles to $v_1$. The extra rule costs nothing at the solution because $C$ does not mix $v_1$ with directions at right angles to it.

#### Part B: Run the procedure on new data

Raw rows: $(9,7),\ (7,9),\ (1,3),\ (3,1)$.

> [!question] Fill the gaps
>
> 1. $\mu =$ ______ and the centred rows are ______.
> 2. $C = \begin{bmatrix}10 & \_\quad  \_ & \_\end{bmatrix}$
> 3. The dependent-rows condition is $(10-\lambda)^2 =$ ______, so $\lambda =$ ______.
> 4. The unit vector $v_1 =$ ______.
> 5. For row $(9,7)$: $z =$ ______ and $\hat{x} =$ ______.
> 6. Mean squared error $=$ ______ and $\text{EVR}_1 =$ ______.

> [!check]- Answer & Why
>
> 1. $\mu = (5,5)$; centred rows $(4,2), (2,4), (-4,-2), (-2,-4)$. Without centring, the direction would partly point at where the cloud **sits** instead of how it **spreads**.
> 2. $C = \begin{bmatrix}10 & 8\quad  8 & 10\end{bmatrix}$.
> 3. $64$, so $\lambda = 18$ or $2$.
> 4. $(1,1)/\sqrt{2}$. The first row gives $-8a + 8b = 0$, so the two entries are equal.
> 5. $z = 6/\sqrt{2} \approx 4.243$ and $\hat{x} = (5,5) + (3,3) = (8,8)$. Add the mean back to return to raw units.
> 6. Error $= 2$, which equals the discarded $\lambda_2$. $\text{EVR}_1 = 18/20 = 0.90$. Every row has residual $(\pm1, \mp1)$, which confirms it directly.

### Boundary Conditions & Failure Modes

#### Units change the answer

Record feature 1 in a unit ten times smaller, so that every value is multiplied by 10. The facts are the same, but:

|  | PC1 direction | $\text{EVR}_1$ |
| --- | --- | --- |
| Original units | (0.600, 0.800) | 80.0% |
| Feature 1 × 10 | about (0.998, 0.070) | about 99.1% |
| Both features standardized | (0.707, 0.707) | about 79.2% |

PCA chases numerical variance, so a small unit can make a feature dominate. When units are unrelated or arbitrary, **standardize** first (subtract the mean and divide by the standard deviation), using statistics from training rows only. When features share a meaningful unit and their differences in spread matter, centring alone can be the right choice.

#### High variance need not predict anything

**Refute a misconception: "The top components are the most useful for prediction."** Here is a counterexample:

| $x_1$ | $x_2$ | $y$ |
| --- | --- | --- |
| 10 | 1 | 1 |
| 10 | −1 | 0 |
| −10 | 1 | 1 |
| −10 | −1 | 0 |

The variances are 100 and 1, with zero covariance. PC1 is $x_1$ and explains $100/101 \approx 99\%$. Yet $y$ depends only on $x_2$, which is PC2. Keeping one component makes the two classes identical, so no rule can do better than 50% on these rows.

PCA never saw $y$. Judge the choice of $k$ for a prediction task by validation performance, not by EVR alone.

#### Other limits

- **Linear only.** The points $(1,0), (0,1), (-1,0), (0,-1)$ lie on a circle, where one angle describes each point. PCA finds variance 0.5 in every direction, and one straight line keeps only 50%.
- **Ties.** Equal eigenvalues, as on that circle, mean there is no unique component. Nearly equal ones make directions unstable across samples and make power iteration slow.
- **Outliers.** Distances are squared, so one extreme row can pull PC1 toward itself.
- **Too many components.** Centred data give at most $\min(d, n-1)$ positive eigenvalues. Beyond the true rank, rounding noise can slip past the `assert` and yield a meaningless direction.
- **Non-convergence.** The loop stops silently after `steps`. Check that `C @ v` is close to `lam * v` using the undeflated covariance.
- **A claim taken on trust.** We built components one at a time. That the top $k$ eigenvectors also minimize error over **all** possible $k$-dimensional flat subspaces is a standard theorem, not proved here.

### Exit Check (Unassisted Problem & Transfer)

Work from a blank page before opening either answer.

> [!question] Problem 1: Derive, compute, code  
> Centred three-feature data have
>
> $$
> C=\begin{bmatrix}5&4&0\\4&5&0\\0&0&3\end{bmatrix}
> $$
>
> 1. Derive the equation PC1 must satisfy, and show that its variance equals its eigenvalue.
> 2. List the eigenvalues in order with unit eigenvectors.
> 3. Find the smallest $k$ that keeps at least 90% of the variance, and state its mean squared reconstruction error.
> 4. For the centred row $(3,1,2)$, compute the scores and reconstruction with that $k$.
> 5. Write `project_and_reconstruct(X, mean, V)` returning `Z` and `X_hat`.

> [!check]- Answer & Why
>
> 1. Maximize $v^\top Cv - \lambda(v^\top v - 1)$. The zero gradient gives $Cv = \lambda v$, and then $v^\top Cv = \lambda$ because $v^\top v = 1$.
> 2. $9$ with $(1,1,0)/\sqrt2$; $3$ with $(0,0,1)$; $1$ with $(1,-1,0)/\sqrt2$. PC2 is the third feature because ordering follows variance, not position in the matrix.
> 3. Total variance is 13. One component keeps $9/13 \approx 69\%$ and two keep $12/13 \approx 92\%$, so $k=2$. The error is the discarded eigenvalue, 1.
> 4. $z = (2\sqrt2,\ 2)$ and $\hat{\tilde{x}} = (2,2,2)$. The residual $(1,-1,0)$ has squared length 2. One row's error may differ from 1, which is the **average** over all rows.
> 5. The training mean is passed in, not recomputed from `X`:
>
> 
>
```python
def project_and_reconstruct(X, mean, V):
    Z = (X - mean) @ V
    X_hat = Z @ V.T + mean
    return Z, X_hat
```

> [!question] Problem 2: Transfer to unusual readings  
> A machine's two sensors, in comparable units, produced the training data in our worked example: $\mu = (20,30)$ and $v_1 = (0.6, 0.8)$. Two new readings arrive: $A = (38, 54)$ and $B = (12, 36)$.
>
> 1. Which one breaks the usual relationship between the sensors more? Use one-component reconstruction error.
> 2. A colleague says, "A small error proves the machine is healthy, and PC1 will predict failures because it explains 80%." Assess both claims.

> [!check]- Answer & Why
>
> 1. A is centred $(18,24)$, with $z = 30$, $\hat{x} = A$ and squared error 0. B is centred $(-8,6)$, with $z = 0$, $\hat{x} = (20,30)$ and squared error 100. **B breaks the relationship more**, although A is much farther from the mean.
> 2. Neither claim follows. A has zero error but an extreme score, three times the largest training magnitude of 10, so it deserves attention too. EVR measures sensor spread, not association with failure. Testing prediction requires failure labels and evaluation on held-out data.

### Retention Anchors

**Decision triggers**

- Correlated numeric features that you want to compress: consider PCA.
- Arbitrary or unrelated units: standardize before PCA.
- A prediction task: compare choices of $k$ on validation data.
- Curved structure: a straight-line method may miss it.

**Invariants**

- Variance along unit $v$ is $v^\top Cv$.
- Components satisfy $Cv = \lambda v$ and are orthonormal.
- Total variance = kept variance + mean squared reconstruction error.
- Error with $k$ components = sum of the discarded eigenvalues.

**Procedure:** fit the mean (and scale, if used) → build $C$ → find eigenvectors → project → reconstruct by undoing each step.

| Error trap | Correction |
| --- | --- |
| Forgetting to centre | Subtract the training mean before projecting |
| Forgetting to add the mean back | $\hat{x} = \mu + Vz$ |
| Recomputing the mean on new rows | Reuse the stored training mean |
| Treating components as selected columns | Each may blend every feature |
| Reading high EVR as high accuracy | EVR ignores $y$ |
| Comparing eigenvector signs | $v$ and $-v$ are the same component |
