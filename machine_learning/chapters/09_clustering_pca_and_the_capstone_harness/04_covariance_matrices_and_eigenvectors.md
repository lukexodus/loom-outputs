## Covariance Matrices and Eigenvectors

### Advance Organizer

**Where this sits.** Chapter 9 has grouped rows using distances (clustering). This unit studies the **columns**: how features vary together. The next unit, PCA (principal component analysis), is built on the two tools you make here.

**Refreshers**

- **Matrix multiplication:** each entry of $AB$ is the dot product of a row of $A$ with a column of $B$.
- **Independence and rank:** if one column of a matrix is a multiple of the other, a $2\times2$ matrix has rank below 2, so $Aw=0$ has answers other than $w=0$.
- **Variance and covariance:** variance is the average squared distance of one variable from its mean, and covariance is the average product of two variables' distances from their means.

**Problem solved.** You will pack every variance and covariance into one matrix, then find the special arrows that this matrix stretches without turning.

---

> [!question] Entry Prediction  
> Let $C=\begin{bmatrix}6&2\quad 2&3\end{bmatrix}$. Start with the arrow $v=(1,0)$. Replace $v$ with $Cv$, again and again.  
> Will the arrow (a) stay flat, (b) keep turning forever, or (c) settle toward one line? What happens to its length? Commit before reading on.

> [!check]- Answer & Why  
> **(c).** It settles toward the line through $(2,1)$, and its length eventually grows about $7\times$ per step. $C$ stretches the part of the arrow along $(2,1)$ by 7 and another part by only 2, so the first part takes over. You will prove this below.

---

### Concrete-to-Abstract Model

#### 1. The concrete case: five seedlings

Each row is one seedling. $x_1$ is leaf length (cm) and $x_2$ is stem height (cm).

**Centring** means subtracting each column's mean from that column. The means are $\bar x_1=5$ and $\bar x_2=10$, giving centred values $c_1$ and $c_2$.

| seedling | $x_1$ | $x_2$ | $c_1$ | $c_2$ | $c_1^2$ | $c_2^2$ | $c_1c_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 9 | −4 | −1 | 16 | 1 | 4 |
| 2 | 5 | 9 | 0 | −1 | 0 | 1 | 0 |
| 3 | 5 | 10 | 0 | 0 | 0 | 0 | 0 |
| 4 | 7 | 9 | 2 | −1 | 4 | 1 | −2 |
| 5 | 7 | 13 | 2 | 3 | 4 | 9 | 6 |
| **sum** | 25 | 50 | 0 | 0 | 24 | 12 | 8 |

Divide the last three sums by $n-1=4$ and arrange them in a square:

$$
C=\begin{bmatrix}\text{var}(x_1)&\text{cov}(x_1,x_2)\\ \text{cov}(x_2,x_1)&\text{var}(x_2)\end{bmatrix}=\begin{bmatrix}6&2\\2&3\end{bmatrix}
$$

#### 2. The general rule: covariance matrix

With $X_c$ the centred feature matrix (rows are examples):

$$
C=\frac{1}{n-1}X_c^\top X_c
$$

- Entry $C_{jk}$ is the dot product of centred columns $j$ and $k$, divided by $n-1$.
- $C$ is **symmetric** ($C^\top=C$), because swapping the two columns does not change their dot product.
- We divide by $n-1$, the usual sample estimate. Dividing by $n$ rescales every entry by the same factor.
- **Boundary:** covariance records straight-line co-movement only, and its values depend on units. Changing cm to mm for one feature changes $C$.

#### 3. What does $C$ do to arrows?

| input $v$ | output $Cv$ | same line as input? |
| --- | --- | --- |
| $(1,0)$ | $(6,2)$ | No, it turned |
| $(0,1)$ | $(2,3)$ | No, it turned |
| $(2,1)$ | $(14,7)=7\cdot(2,1)$ | **Yes, 7 times longer** |
| $(1,-2)$ | $(2,-4)=2\cdot(1,-2)$ | **Yes, 2 times longer** |

**Arrows before and after multiplying by C (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" width="420" role="img">  
<title>Arrows before and after multiplying by C (svg_diagram)</title>  
<rect x="0" y="0" width="420" height="270" fill="`#ffffff`" />  
<line x1="20" y1="170" x2="400" y2="170" stroke="`#bbbbbb`" />  
<line x1="60" y1="15" x2="60" y2="260" stroke="`#bbbbbb`" />  
<line x1="60" y1="170" x2="168" y2="134" stroke="`#d35400`" stroke-width="3" marker-end="url(#cv-o)" />  
<line x1="60" y1="170" x2="312" y2="44" stroke="`#1565c0`" stroke-width="3" marker-end="url(#cv-b)" />  
<line x1="60" y1="170" x2="96" y2="242" stroke="`#2e7d32`" stroke-width="3" marker-end="url(#cv-g)" />  
<line x1="60" y1="170" x2="78" y2="170" stroke="`#222222`" stroke-width="5" marker-end="url(#cv-k)" />  
<line x1="60" y1="170" x2="96" y2="152" stroke="`#222222`" stroke-width="5" marker-end="url(#cv-k)" />  
<line x1="60" y1="170" x2="78" y2="206" stroke="`#222222`" stroke-width="5" marker-end="url(#cv-k)" />  
<text x="105" y="40" font-family="sans-serif" font-size="12" fill="`#1565c0`">(2,1) → (14,7): same line, 7×</text>  
<text x="176" y="140" font-family="sans-serif" font-size="12" fill="`#d35400`">(1,0) → (6,2): turned</text>  
<text x="106" y="245" font-family="sans-serif" font-size="12" fill="`#2e7d32`">(1,−2) → (2,−4): same line, 2×</text>  
<text x="210" y="200" font-family="sans-serif" font-size="12" fill="`#222222`">black = input, colour = output</text>  
</svg>

#### 4. The invariant: eigenvector and eigenvalue

A **non-zero** vector $v$ is an **eigenvector** of a square matrix $A$ if

$$
Av=\lambda v
$$

The number $\lambda$ ("lambda") is its **eigenvalue**: the stretch factor. What is preserved is the **line**, while the length may change.

Any non-zero multiple of $v$ also works: $(4,2)$ is as good as $(2,1)$, and so is $(-2,-1)$. By convention we often report a version of length 1, such as $u_1=(2,1)/\sqrt5$. Its sign is still arbitrary.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example A: eigenvectors by hand

**Step 1. Move everything to one side.** Let $I$ be the **identity matrix** (ones on the diagonal, zeros elsewhere, so $Iv=v$). Then $Cv=\lambda v$ becomes $(C-\lambda I)v=0$.

*Why:* this is a linear system, which you already know how to analyse.

**Step 2. Demand a non-zero answer.** That requires rank below 2. For $\begin{bmatrix}a&b\quad c&d\end{bmatrix}$ with $a\ne0$, elimination leaves $d-\frac{cb}{a}$ in the bottom corner. Rank drops exactly when this is zero, that is, when $ad-bc=0$. The number $ad-bc$ is called the **determinant**, and the same test holds when $a=0$.

**Step 3. Apply the test.**

$$
(6-\lambda)(3-\lambda)-2\cdot2=\lambda^2-9\lambda+14=0
$$

An equation $\lambda^2-T\lambda+D=0$ has solutions $\lambda=\frac{T\pm\sqrt{T^2-4D}}{2}$. Here $\lambda=\frac{9\pm5}{2}$, so $\lambda_1=7$ and $\lambda_2=2$.

**Step 4. Solve for each arrow.**

- For $\lambda=7$: the first row reads $-v_1+2v_2=0$, so $v=(2,1)$.
- For $\lambda=2$: the first row reads $4v_1+2v_2=0$, so $v=(1,-2)$.

**Self-check:** $\lambda_1+\lambda_2=9=6+3$, and $(2,1)\cdot(1,-2)=0$.

#### Why the two arrows are at right angles

This holds for any symmetric $C$ with $\lambda_1\ne\lambda_2$. Compute $u_1^\top Cu_2$ in two ways:

- Apply $C$ to $u_2$: the result is $\lambda_2\,u_1^\top u_2$.
- Use symmetry: $u_1^\top C=(Cu_1)^\top$, so the result is $\lambda_1\,u_1^\top u_2$.

Subtracting gives $(\lambda_1-\lambda_2)\,u_1^\top u_2=0$, so $u_1^\top u_2=0$.

#### Worked example B: power iteration

**Power iteration** means: multiply by $C$, rescale to length 1, repeat. Rescaling keeps numbers manageable without changing the line. For hand work you can rescale at the end.

The **slope** below is second component ÷ first. The target is $1/2$. For covariance matrices, eigenvalues are never negative, so $\lVert Cv\rVert$ with $v$ of length 1 estimates $\lambda_1$.

| step | unscaled arrow | slope | estimate of $\lambda_1$ |
| --- | --- | --- | --- |
| 0 | $(1,0)$ | 0.000 | 6.32 |
| 1 | $(6,2)$ | 0.333 | 6.94 |
| 2 | $(40,18)$ | 0.450 | 6.99 |
| 3 | $(276,134)$ | 0.486 | 7.00 |
| 4 | $(1924,954)$ | 0.496 | 7.00 |

**Why it works.** Write the start as a combination of the two eigenvectors: $(1,0)=0.4\,(2,1)+0.2\,(1,-2)$. Each multiplication stretches each part by its own eigenvalue:

$$
C^k(1,0)=0.4\cdot7^k(2,1)+0.2\cdot2^k(1,-2)=7^k\Big[0.4\,(2,1)+0.2\left(\tfrac27\right)^k(1,-2)\Big]
$$

The unwanted part shrinks, relative to the wanted part, by a factor of $\lambda_2/\lambda_1=2/7$ at every step.

**Conditions.** You need $\lambda_1>\lambda_2$, and the start must contain some of $u_1$. Starting exactly at $(1,-2)$ would stay on that line in exact arithmetic. A seeded random start makes this very unlikely.

#### Worked example C: deflation finds the second one

**Deflation** means subtracting the found direction's contribution from the matrix:

$$
C'=C-\lambda_1u_1u_1^\top
$$

Here $u_1u_1^\top$ is a column times a row, a $2\times2$ table with entries $u_ju_k$.

$$
C'=\begin{bmatrix}6&2\\2&3\end{bmatrix}-\frac75\begin{bmatrix}4&2\\2&1\end{bmatrix}=\begin{bmatrix}0.4&-0.8\\-0.8&1.6\end{bmatrix}
$$

*Why it works:*

- $C'u_1=\lambda_1u_1-\lambda_1u_1(u_1^\top u_1)=0$, so the old direction now has eigenvalue 0.
- $C'u_2=\lambda_2u_2-\lambda_1u_1(u_1^\top u_2)=\lambda_2u_2$, so the other direction is untouched.

Power iteration on $C'$ from $(1,0)$ gives $(0.4,-0.8)$, which lies along $(1,-2)$ after one step. Any error in $u_1$ carries into $C'$, so compute the first pair accurately.

#### Run and audit it

[Unverified] This script was not executed while writing the unit. Its expected values come from the hand work above.

```python
import numpy as np

X = np.array([[1, 9], [5, 9], [5, 10], [7, 9], [7, 13]], dtype=float)
Xc = X - X.mean(axis=0)                 # centre each column
C = Xc.T @ Xc / (len(X) - 1)

def power_iteration(A, v0, steps=100):
    v = v0 / np.linalg.norm(v0)
    for _ in range(steps):
        w = A @ v
        v = w / np.linalg.norm(w)       # fails if w is all zeros
    return np.linalg.norm(A @ v), v     # valid when no eigenvalue is negative

rng = np.random.default_rng(0)
lam1, u1 = power_iteration(C, rng.normal(size=2))
C2 = C - lam1 * np.outer(u1, u1)        # deflation
lam2, u2 = power_iteration(C2, rng.normal(size=2))

assert np.allclose(C, np.cov(X, rowvar=False))   # rowvar=False: columns are features
assert np.allclose([lam1, lam2], [7, 2])
assert np.allclose(C @ u1, lam1 * u1)
assert np.allclose(C @ u2, lam2 * u2)
assert np.isclose(u1 @ u2, 0)
```

#### Faded practice

> [!question] Fill the gaps  
> Raw rows: $(6,4),(8,2),(10,4),(12,4),(14,6)$. The means are $(10,4)$.
>
> 1. Centred rows are $(-4,0),(-2,-2),\_\_,\_\_,\_\_$.
> 2. $C=\begin{bmatrix}10&\_\_\quad  \_\_&\_\_\end{bmatrix}$
> 3. $\lambda^2-\_\_\lambda+\_\_=0$, so $\lambda_1=\_\_$ and $\lambda_2=\_\_$.
> 4. Find both eigenvectors.
> 5. Do two power steps from $(1,0)$ and give the slope.
> 6. Compute the deflated matrix $C'$.

> [!check]- Answer & Why
>
> 1. $(0,0),(2,0),(4,2)$. Subtract the mean of each column.
> 2. $C=\begin{bmatrix}10&3\quad 3&2\end{bmatrix}$. The column sums of squares and products are 40, 8 and 12, each divided by 4.
> 3. $\lambda^2-12\lambda+11=0$, so $\lambda_1=11$ and $\lambda_2=1$.
> 4. $(3,1)$ and $(1,-3)$. Their dot product is 0, as symmetry requires.
> 5. $(10,3)$, then $(109,36)$. The slope is $36/109\approx0.330$, close to $1/3$. It is fast because $\lambda_2/\lambda_1=1/11$.
> 6. $u_1=(3,1)/\sqrt{10}$, so $C'=C-\frac{11}{10}\begin{bmatrix}9&3\quad 3&1\end{bmatrix}=\begin{bmatrix}0.1&-0.3\quad -0.3&0.9\end{bmatrix}$. Its columns lie along $(1,-3)$.

#### Misconception repair 1: "An eigenvector is left unchanged by its matrix"

**False.** $C(2,1)=(14,7)$, which is 7 times longer. The vector is unchanged only when $\lambda=1$, as with $(1,-3)$ in the faded practice. With $\lambda=0$ the vector is sent to zero, as $C'u_1$ was.

#### Misconception repair 2: "Centring is optional"

**False.** Skip it on the seedlings and you get

$$
M=\frac14X^\top X=\begin{bmatrix}37.25&64.5\\64.5&128\end{bmatrix}
$$

|  | top eigenvector slope | what it mostly reflects |
| --- | --- | --- |
| centred $C$ | 0.50 | how the features vary together |
| uncentred $M$ | about 1.93 | where the cloud sits: the mean $(5,10)$ has slope 2 |

*Why:* $M=C+\frac{n}{n-1}\bar x\bar x^\top$, where $\bar x$ is the vector of means. The extra term depends only on location. Adding 100 cm to every height leaves $C$ unchanged but changes $M$ enormously.

---

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Produce it from raw data  
> Rows: $(3,50),(5,54),(7,58)$. Find $C$, both eigenvalues and both eigenvectors. Then say how many power steps from $(1,0)$ reach the top eigenvector's line, and name a start that would break the code.

> [!check]- Answer & Why  
> Means are $(5,54)$, and centred rows are $(-2,-4),(0,0),(2,4)$. Dividing by $n-1=2$ gives $C=\begin{bmatrix}4&8\quad 8&16\end{bmatrix}$.  
> The equation is $\lambda^2-20\lambda=0$, so $\lambda=20$ with $(1,2)$, and $\lambda=0$ with $(2,-1)$.  
> **One step:** $C(1,0)=(4,8)$. The ratio $\lambda_2/\lambda_1$ is 0, so the unwanted part vanishes immediately.  
> **Breaking start:** $(2,-1)$ gives $Cv=0$, and rescaling divides by zero. The eigenvalue 0 reflects that one centred column is exactly twice the other.

> [!question] 2. Explain the cause  
> Why does repeated multiplication line an arrow up with the top eigenvector, and why can this be slow?

> [!check]- Answer & Why  
> The start splits into eigenvector parts: $au_1+bu_2$. After $k$ multiplications it is $\lambda_1^k\big[au_1+b(\lambda_2/\lambda_1)^ku_2\big]$. If $\lambda_1>\lambda_2\ge0$ and $a\ne0$, the second part fades relative to the first. When $\lambda_2/\lambda_1$ is near 1, it fades very slowly. Rescaling controls size only and does not affect this rate.

> [!question] 3. Transfer: audit a stopping rule  
> A teammate runs power iteration on $A=\begin{bmatrix}4&0\quad 0&3.96\end{bmatrix}$ from $(1,1)$. They stop when the slope changes by less than 0.01 between steps. What do they get, and is it right?

> [!check]- Answer & Why  
> The top eigenvector is $(1,0)$, with slope 0. After $k$ steps the slope is $0.99^k$. From step 1 to step 2 it moves from 0.99 to 0.9801, a change below 0.01, so they stop with an arrow still near 45°. **It is badly wrong.**  
> A small step can mean slow progress rather than arrival. The leftover $\lVert Av-\lambda v\rVert$ is only about 0.02 here, so it also looks deceptively good when eigenvalues are close. Getting the slope below 0.001 takes 688 steps. Check the gap between the two eigenvalues before trusting one direction.

---

### Retention Anchors

**Core primitives**

- Covariance matrix: **centre first**, then $C=X_c^\top X_c/(n-1)$.
- Eigenvector: $Av=\lambda v$ with $v\ne0$. The line is kept and the length scales by $\lambda$.
- Power iteration: multiply, rescale, repeat.
- Deflation: $C-\lambda_1u_1u_1^\top$, then iterate again.

**Causal edges**

- Skipping centring → the mean's location contaminates the matrix.
- Symmetric $C$ with distinct eigenvalues → eigenvectors at right angles → deflation leaves the other one intact.
- Unequal stretching → the part with the largest eigenvalue dominates.

**Boundary conditions**

| $\lambda_2/\lambda_1$ | steps to shrink the leftover ratio 1000 times |
| --- | --- |
| 2/7 | 6 |
| 0.9 | 66 |
| 0.99 | 688 |
| 1 | it never shrinks, and there is no unique top direction |

In the $2\times2$ symmetric case, an exact tie means $C=\lambda I$, so every non-zero arrow is an eigenvector.
