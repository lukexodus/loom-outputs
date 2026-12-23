## Matrix Multiplication as Batched Dot Products

### Advance Organizer

**Where you are.** You can already compare or combine two vectors. This unit does many of those calculations in one operation, which is how classical machine learning code handles a whole dataset.

**Two refreshers**

- **Dot product:** multiply matching entries of two equal-length vectors, then add, so $[5,2]\cdot[3,2] = 5\times3 + 2\times2 = 19$.
- **Array shape:** a 2-D NumPy array has shape `(rows, columns)`, and `axis=1` sums across the columns, giving one result per row.

**The problem.** You have many data rows and want one prediction for each, without writing the arithmetic row by row.

**Plain-language vocabulary**

| Word | Meaning here |
| --- | --- |
| Matrix | A rectangular grid of numbers (a 2-D array) |
| Feature | One measured property, stored as a column (such as house size) |
| Weight | A number saying how much one feature counts in the prediction |
| Matrix product | A grid of dot products |
| Shape compatibility | The size rule that says whether a product exists |
| Transpose | Flipping a grid so rows become columns |

---

> [!question] Entry Prediction  
> Each row below is a house: `[size in units of 10 m², number of rooms]`.
>
> 
>
```python
X = np.array([[5, 2], [8, 3], [10, 4]])
w = np.array([3, 2])
```
>
> Before reading on, commit to answers:
>
> 1. Which gives one price per house, `X * w` or `X @ w`?
> 2. What shape does the other one give?
> 3. Will `w @ X` run?

> [!check]- Answer & Why
>
> 1. `X @ w` gives `[19, 30, 38]`, one number per house, because `@` multiplies **and adds** along each row.
> 2. `X * w` has shape `(3, 2)`: `[[15, 4], [24, 6], [30, 8]]`. Broadcasting reuses `w` on every row and multiplies position by position. Nothing is added.
> 3. No. With `w` on the left, its length (2) must match the number of **rows** of `X` (3). NumPy raises a `ValueError`.

---

### Concrete-to-Abstract Model

#### Step 1: One house

House 1 is the row $[5, 2]$. The weights are $[3, 2]$: each size unit adds 3 to the price, and each room adds 2 (price in arbitrary units).

$$
\text{price} = 5\times3 + 2\times2 = 19
$$

#### Step 2: All houses (the row reading)

Stack the rows into a matrix $X$ and repeat the same dot product with the same $w$.

| House | Row of $X$ | Dot product with $w=[3,2]$ | Prediction |
| --- | --- | --- | --- |
| 1 | $[5, 2]$ | $5\times3 + 2\times2$ | 19 |
| 2 | $[8, 3]$ | $8\times3 + 3\times2$ | 30 |
| 3 | $[10, 4]$ | $10\times3 + 4\times2$ | 38 |

That list of results is $Xw$. "Batched" means many dot products done as one operation.

#### Step 3: Same numbers, read by columns

Now group the arithmetic by feature instead of by house:

$$
Xw = 3\begin{bmatrix}5\\8\\10\end{bmatrix} + 2\begin{bmatrix}2\\3\\4\end{bmatrix} = \begin{bmatrix}15\\24\\30\end{bmatrix} + \begin{bmatrix}4\\6\\8\end{bmatrix} = \begin{bmatrix}19\\30\\38\end{bmatrix}
$$

So $Xw$ is also a **weighted sum of the columns** of $X$. The first column contributes its share to every price, then the second does. The products are identical; only the grouping of the additions changed.

- The **row reading** answers "what is the prediction for this house?"
- The **column reading** answers "what does this feature contribute across all houses?"

#### Step 4: Several weight vectors at once

Suppose you want to try a second set of weights, $[4, 0]$. Place both sets side by side as the **columns** of a matrix $W$. Every cell of the result is one row of $X$ dotted with one column of $W$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 410 190" width="410" role="img">  
<title>Row times column gives one cell (svg_diagram)</title>  
<rect x="0" y="0" width="410" height="190" fill="`#ffffff`" />  
<rect x="20" y="82" width="88" height="32" fill="`#cfe3ff`" />  
<rect x="150" y="66" width="44" height="64" fill="`#ffe2b8`" />  
<rect x="300" y="82" width="44" height="32" fill="`#c9efc9`" />  
<g stroke="`#333333`" fill="none">  
<rect x="20" y="50" width="88" height="96" />  
<path d="M64 50V146M20 82H108M20 114H108" />  
<rect x="150" y="66" width="88" height="64" />  
<path d="M194 66V130M150 98H238" />  
<rect x="300" y="50" width="88" height="96" />  
<path d="M344 50V146M300 82H388M300 114H388" />  
</g>  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="64" y="38">X (3 × 2)</text>  
<text x="194" y="38">W (2 × 2)</text>  
<text x="344" y="38">XW (3 × 2)</text>  
<text x="42" y="71">5</text><text x="86" y="71">2</text>  
<text x="42" y="103">8</text><text x="86" y="103">3</text>  
<text x="42" y="135">10</text><text x="86" y="135">4</text>  
<text x="172" y="87">3</text><text x="216" y="87">4</text>  
<text x="172" y="119">2</text><text x="216" y="119">0</text>  
<text x="322" y="71">19</text><text x="366" y="71">20</text>  
<text x="322" y="103">30</text><text x="366" y="103">32</text>  
<text x="322" y="135">38</text><text x="366" y="135">40</text>  
<text x="129" y="104">@</text>  
<text x="269" y="104">=</text>  
<text x="205" y="175">row 2 · column 1 = 8×3 + 3×2 = 30</text>  
</g>  
</svg>

#### Step 5: The general rule

Write $A_{ik}$ for the entry of $A$ in row $i$, column $k$. (Math counts from 1; Python counts from 0.) If $A$ has shape $m \times n$ and $B$ has shape $n \times p$, the **matrix product** $C = AB$ has shape $m \times p$:

$$
C_{ij} = \sum_{k=1}^{n} A_{ik}B_{kj}
$$

**Shape compatibility:** write the shapes side by side.

$$
(m \times \underbrace{n)\,(n}_{\text{must match}} \times p) \;\rightarrow\; (m \times p)
$$

The inner sizes must match because a dot product needs two vectors of equal length. The outer sizes survive: one result row per row of $A$, one result column per column of $B$.

In math, a single vector $w$ with $n$ entries is treated as an $n \times 1$ column. In NumPy, a 1-D `w` has shape `(n,)`, and `X @ w` returns shape `(m,)`.

#### Step 6: Transpose

The **transpose** $X^T$ turns row $i$ into column $i$, so $(X^T)_{ji} = X_{ij}$. An $m \times n$ matrix becomes $n \times m$. In NumPy this is `X.T`.

$$
X = \begin{bmatrix}5&2\\8&3\\10&4\end{bmatrix} \qquad X^T = \begin{bmatrix}5&8&10\\2&3&4\end{bmatrix}
$$

Why is this useful? `@` always takes **rows** from the left matrix. To take dot products using the feature **columns** of $X$, first turn them into rows with $X^T$.

#### The shapes to state before computing

Let $X$ have $n$ rows (houses) and $d$ columns (features). Let $r$ hold one number per house.

| Expression | Shapes | Result | What each entry is |
| --- | --- | --- | --- |
| $Xw$ | $(n \times d)(d)$ | $(n)$ | One house dotted with the weights |
| $X^Tr$ | $(d \times n)(n)$ | $(d)$ | One feature column dotted with $r$ |
| $X^TX$ | $(d \times n)(n \times d)$ | $(d \times d)$ | One feature column dotted with another |

**The invariant** (what is always true): entry $(i,j)$ of $AB$ is row $i$ of $A$ dotted with column $j$ of $B$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $X^Tr$ and $X^TX$

The actual prices are $y = [20, 28, 39]$.

**1. Find the misses.** Define $r$ as prediction minus actual (often called the *residuals*):

$$
r = [19,30,38] - [20,28,39] = [-1, 2, -1]
$$

*Why:* each entry keeps the size and direction of one house's error. Negative means the prediction was too low.

**2. State the shape of $X^Tr$.** $(2 \times 3)(3) \rightarrow (2)$.

*Why first:* you now know to expect one number per feature, not per house.

**3. Compute it.**

$$
\text{size: } 5(-1) + 8(2) + 10(-1) = 1
$$

$$
\text{rooms: } 2(-1) + 3(2) + 4(-1) = 0
$$

So $X^Tr = [1, 0]$. *Why it matters:* each entry measures how a feature column lines up with the misses. For rooms, the positive and negative contributions cancel exactly. This does not mean every miss is zero.

**4. State the shape of $X^TX$.** $(2 \times 3)(3 \times 2) \rightarrow (2 \times 2)$.

**5. Compute it** with columns $s = [5,8,10]$ and $q = [2,3,4]$:

$$
X^TX = \begin{bmatrix}s\cdot s & s\cdot q\\ q\cdot s & q\cdot q\end{bmatrix} = \begin{bmatrix}189 & 74\\74 & 29\end{bmatrix}
$$

*Why the two 74s match:* $s\cdot q$ and $q\cdot s$ add the same products. The diagonal entries are squared norms (squared lengths) of the columns.

#### Build it yourself, then check it

The three nested loops are the sum formula written as accumulator loops.

```python
import numpy as np

def matmul(A, B):                      # A and B are both 2-D
    m, n = A.shape
    n_b, p = B.shape
    assert n == n_b, "inner sizes must match"
    C = np.zeros((m, p))
    for i in range(m):                 # each row of A
        for j in range(p):             # each column of B
            for k in range(n):         # walk along both together
                C[i, j] += A[i, k] * B[k, j]
    return C

X = np.array([[5, 2], [8, 3], [10, 4]])
W = np.array([[3, 4], [2, 0]])
w = np.array([3, 2])
y = np.array([20, 28, 39])

assert np.array_equal(matmul(X, W), X @ W)
r = X @ w - y
assert np.array_equal(r, [-1, 2, -1])
assert np.array_equal(X.T @ r, [1, 0])
assert np.array_equal(X.T @ X, [[189, 74], [74, 29]])
```

#### Faded practice

> [!question] Fill in the blanks by hand
>
> $$
> X = \begin{bmatrix}1&2\\3&0\\2&1\end{bmatrix},\quad w=[2,1],\quad y=[5,4,5]
> $$
>
> - $Xw = [4,\ 6,\ \_\_]$
> - $r = Xw - y = [\_\_,\ \_\_,\ \_\_]$
> - Shape of $X^Tr$: $\_\_$
> - $X^Tr = [\_\_,\ \_\_]$
> - Shape of $X^TX$: $\_\_$
> - $X^TX = \begin{bmatrix}14 & \_\_\quad  \_\_ & \_\_\end{bmatrix}$

> [!check]- Answer & Why
>
> - $Xw = [4, 6, 5]$, since row 3 gives $2\times2 + 1\times1 = 5$.
> - $r = [-1, 2, 0]$, one miss per row.
> - $X^Tr$ has shape $(2)$, because $(2\times3)(3)$ leaves one entry per feature.
> - $X^Tr = [5, -2]$: $[1,3,2]\cdot r = 5$ and $[2,0,1]\cdot r = -2$.
> - $X^TX$ has shape $(2\times2)$.
> - $X^TX = \begin{bmatrix}14&4\quad 4&5\end{bmatrix}$: the off-diagonal is $1\times2+3\times0+2\times1 = 4$, and the last entry is $4+0+1=5$.

#### Misconception 1: "Matrix multiplication is element-wise"

It is not. In NumPy, `*` multiplies matching positions (after broadcasting), while `@` multiplies and then adds. `X * w` is only the first half of the job:

```python
assert np.array_equal((X * w).sum(axis=1), X @ w)
```

The mistake is most dangerous with square arrays, because both operations run and return the same shape:

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[0, 1], [1, 0]])
```

| Expression | Result | What happened |
| --- | --- | --- |
| `A * B` | `[[0, 2], [3, 0]]` | Position-by-position multiplication |
| `A @ B` | `[[2, 1], [4, 3]]` | The columns of `A` swapped places |
| `B @ A` | `[[3, 4], [1, 2]]` | The rows of `A` swapped places |

#### Misconception 2: "$AB$ equals $BA$"

The last two table rows already show it can fail. Order decides **whose rows** meet **whose columns**. Three things can happen when you reverse the order:

| Shapes | $AB$ | $BA$ |
| --- | --- | --- |
| $A: 2\times3$, $B: 3\times4$ | $2\times4$ | Does not exist ($4 \neq 2$) |
| $A: 2\times3$, $B: 3\times2$ | $2\times2$ | $3\times3$, a different shape |
| Both $2\times2$ | $2\times2$ | Same shape, values may differ |

Some special pairs do give equal results, so the accurate statement is that you **cannot assume** $AB = BA$.

#### Where correct shapes are not enough

- **Column order carries meaning.** If the columns of `X` are `[size, rooms]` but the weights are stored as `[rooms weight, size weight]`, the code runs and the predictions are wrong.
- **`(n,)` differs from `(n, 1)`.** If `y` has shape `(3, 1)`, then `X @ w - y` broadcasts to `(3, 3)`, and `X.T @ r` becomes `(2, 3)`. Guard with `assert r.shape == (X.shape[0],)`.
- **`.T` does nothing to a 1-D array.** A shape of `(n,)` has only one axis, so there are no rows and columns to swap.

---

### Exit Check (Production & Transfer)

Work without looking back. Write your answer before opening each key.

> [!question] 1. Explain the cause  
> A classmate has 1,000 houses and 4 features. They say: "$X^TX$ is a $1000\times1000$ table, and $XX^T$ is the same thing because both use the same data." Correct both statements and explain what one entry of each product means.

> [!check]- Answer & Why  
> $X^TX$ is $(4\times1000)(1000\times4) \rightarrow 4\times4$. Each entry dots one **feature column** with another, adding over all 1,000 houses.
>
> $XX^T$ is $(1000\times4)(4\times1000) \rightarrow 1000\times1000$. Each entry dots one **house row** with another, adding over the 4 features.
>
> The data is the same, but the order changes which vectors are paired.

> [!question] 2. Apply it to a new situation  
> `Q` gives the quantity of each ingredient (columns: flour, milk, eggs) for two recipes (rows). `P` gives the unit price of each ingredient (rows) at two shops (columns).
>
> $$
> Q=\begin{bmatrix}2&1&0\\1&0&3\end{bmatrix} \qquad P=\begin{bmatrix}10&12\\20&18\\5&6\end{bmatrix}
> $$
>
> 1. Which product gives the cost of each recipe at each shop? State its shape first.
> 2. Compute it by hand.
> 3. Obtain the shop 1 column again as a weighted sum of the columns of `Q`.
> 4. The reverse product also runs. Why is it useless here?
> 5. Write the NumPy line and one assert that checks the shape.

> [!check]- Answer & Why
>
> 1. `Q @ P`, shape $(2\times3)(3\times2) \rightarrow 2\times2$ (recipes × shops). The matching inner dimension is **ingredients**, which is what you want to add over.
> 2. $QP=\begin{bmatrix}40&42\quad 25&30\end{bmatrix}$. For example, recipe 1 at shop 1 is $2(10)+1(20)+0(5)=40$. Shop 1 is cheaper for both recipes.
> 3. $10\begin{bmatrix}2\quad 1\end{bmatrix}+20\begin{bmatrix}1\quad 0\end{bmatrix}+5\begin{bmatrix}0\quad 3\end{bmatrix}=\begin{bmatrix}40\quad 25\end{bmatrix}$. The shop's prices act as the weights.
> 4. `P @ Q` is $3\times3$. Its inner dimension pairs **shop number** with **recipe number**, two unrelated labels that happen to both number 2. Matching sizes make it computable, not meaningful.
> 5. `cost = Q @ P` followed by `assert cost.shape == (Q.shape[0], P.shape[1])`.

> [!question] 3. Keep the evaluation honest  
> `X_train` has shape `(80, 3)`, `X_test` has shape `(20, 3)`, and `w` of shape `(3,)` was fitted using training data only.
>
> 1. What is the shape of `X_test @ w`?
> 2. A fitting routine needs `X.T @ X`. Someone stacks all 100 rows into `X` first. The result is still `(3, 3)`. Is this harmless?

> [!check]- Answer & Why
>
> 1. `(20,)`: one prediction per test row.
> 2. No. Each entry of `X.T @ X` is a sum over rows, so the 20 test rows change the values even though the shape stays the same. Information from the test set has entered fitting (this is called *leakage*), so the test score no longer measures performance on unseen data. Use `X_train.T @ X_train`. A shape check cannot catch this error.

---

### Retention Anchors

**Core primitives**

- Entry $(i,j)$ of $AB$ = row $i$ of $A$ · column $j$ of $B$.
- Shapes: $(m\times n)(n\times p)\rightarrow(m\times p)$.
- Transpose swaps rows and columns: $(m\times n)\rightarrow(n\times m)$.
- $Xw$ is one dot product per row **and** a weighted sum of columns.

**Causal edges**

- A dot product needs equal lengths → inner sizes must match.
- Reversing the order changes which rows meet which columns → $AB$ and $BA$ generally differ.
- $X^T$ turns feature columns into rows → $X^Tr$ has one entry per feature.
- $X^TX$ compares features with features → its size is $d\times d$, however many rows you have.

**Boundary conditions**

- `*` is element-wise; `@` is the matrix product.
- One order of a product may exist while the other does not.
- Valid shapes do not guarantee correct column order, meaningful pairing, or leak-free data.
