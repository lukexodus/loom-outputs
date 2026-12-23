## Many Features: The Normal Equations

### Advance Organizer

**Goal.** Given several input numbers per example, find the weights that make the total squared error as small as possible. You will derive the equations for those weights and solve them with your own code.

**Use this procedure when:**

- you predict a number,
- your model is a **weighted sum** of the features plus an **intercept** (the prediction when every feature is zero), and
- your loss is squared error.

**What you already have:**

| Earlier unit | One-sentence refresher |
| --- | --- |
| ch00.it07 | A matrix product is a grid of dot products, each a row of the left matrix with a column of the right one. |
| ch00.it08 | Elimination turns $Aw=b$ into a triangular system, which back substitution solves from the bottom up. |
| ch00.it09 | If some columns are dependent (one can be built from the others), a system cannot have a unique solution. |
| ch00.it12 | The gradient collects all the partial derivatives, and central differences check it numerically. |
| ch02.it01 | With one feature, setting two derivatives to zero gave the best slope and intercept. |

Our running example is a café. We predict the minutes needed to prepare an order:

| Order | Drinks $x_1$ | Food items $x_2$ | Minutes $y$ |
| --- | --- | --- | --- |
| A | 0 | 0 | 2 |
| B | 1 | 0 | 2 |
| C | 1 | 1 | 5 |
| D | 2 | 1 | 9 |

> [!question] Entry Prediction  
> Using the one-feature formula from ch02.it01, **drinks alone** gives a slope of 3.5 minutes per drink. **Food alone** gives 5 minutes per food item. If you fit both features together, will the two weights still be 3.5 and 5? Say why before opening.

> [!check]- Answer & Why  
> No. The joint weights turn out to be **2** and **3**.
>
> Drinks and food rise together in this data. When you fit drinks alone, the drinks slope also picks up time that is really spent on the food that tends to come with them. The food slope does the reverse.
>
> Adding the two solo slopes counts some time twice. From order A to order D they would predict $2(3.5)+1(5)=12$ extra minutes, but the data show only $9-2=7$. So the weights must be solved **together**.

### Conceptual Why + Worked Example

#### Step 1: Build the design matrix

Each prediction has the form

$$
\hat y = w_0\cdot 1 + w_1x_1 + w_2x_2
$$

The intercept $w_0$ is multiplied by 1. So we can treat "1" as an extra feature that every row has. The **design matrix** $X$ is the feature table with that column of ones added:

$$
X=\begin{bmatrix}1&0&0\\1&1&0\\1&1&1\\1&2&1\end{bmatrix},\quad w=\begin{bmatrix}w_0\\w_1\\w_2\end{bmatrix},\quad y=\begin{bmatrix}2\\2\\5\\9\end{bmatrix}
$$

Now all four predictions are one product, $\hat y = Xw$. With $n$ rows and $d$ features, the shapes are:

| Object | Shape | Here |
| --- | --- | --- |
| $X$ | $n\times(d+1)$ | $4\times 3$ |
| $w$ | $d+1$ | 3 |
| $Xw$ and $y$ | $n$ | 4 |

**Why the ones column?** Without it, an order with zero drinks and zero food would be forced to take zero minutes.

#### Step 2: Derive entry by entry

Call the residual of row $i$ $r_i=y_i-\hat y_i$. The loss is the sum of squared residuals:

$$
L(w)=\sum_i r_i^2=\sum_i\big(y_i-w_0X_{i0}-w_1X_{i1}-w_2X_{i2}\big)^2
$$

Here $X_{ij}$ is row $i$, column $j$, and $X_{i0}=1$. (Dividing by $n$ to get the average would not change which weights win.)

Differentiate with respect to one weight $w_j$. The chain rule gives "2 × inside × derivative of inside", and the derivative of $r_i$ is $-X_{ij}$:

$$
\frac{\partial L}{\partial w_j}=-2\sum_i X_{ij}\,r_i
$$

At the smallest loss, every one of these is zero:

$$
\sum_i X_{ij}\,r_i=0\quad\text{for every column }j
$$

For $j=0$ this says the residuals sum to zero, exactly as with one feature. Now substitute $r_i = y_i-\sum_k X_{ik}w_k$ and move the unknowns to the left:

$$
\sum_k\Big(\sum_i X_{ij}X_{ik}\Big)w_k=\sum_i X_{ij}\,y_i
$$

The bracket is the dot product of columns $j$ and $k$, which is entry $(j,k)$ of $X^\top X$. The right side is entry $j$ of $X^\top y$.

#### Step 3: The same derivation in matrix form

**Squared error as a matrix expression.** A sum of squares is a vector dotted with itself:

$$
L(w)=(y-Xw)^\top(y-Xw)
$$

Expand it like a square, using the rule $(Xw)^\top=w^\top X^\top$ (transposing a product reverses the order):

$$
L(w)=y^\top y-2\,w^\top(X^\top y)+w^\top(X^\top X)\,w
$$

The two middle terms merged because each is a single number, and a single number equals its own transpose.

**Gradient of a quadratic.** Try a small case first. Take a **symmetric** matrix (equal to its own transpose):

$$
q=\begin{bmatrix}w_1&w_2\end{bmatrix}\begin{bmatrix}a&b\\b&c\end{bmatrix}\begin{bmatrix}w_1\\w_2\end{bmatrix}=aw_1^2+2bw_1w_2+cw_2^2
$$

Its partial derivatives are $2aw_1+2bw_2$ and $2bw_1+2cw_2$. Stacked together, that is $2Aw$. The general rules are:

| Term | Gradient | One-variable cousin |
| --- | --- | --- |
| constant $y^\top y$ | $0$ | constant → 0 |
| $c^\top w$ | $c$ | $cw\to c$ |
| $w^\top Aw$, with $A$ symmetric | $2Aw$ | $aw^2\to 2aw$ |

$X^\top X$ is symmetric, because entry $(j,k)$ and entry $(k,j)$ are the same dot product. Therefore:

$$
\nabla L=-2X^\top y+2X^\top Xw=-2X^\top(y-Xw)
$$

Setting the gradient to zero gives the **normal equations**:

$$
\boxed{X^\top X\,w=X^\top y}
$$

This matches Step 2, obtained in two lines.

#### Step 4: Why this is a minimum

A zero gradient alone only says the point is flat. Here is a direct proof that nothing does better. Let $w$ solve the normal equations, so $X^\top r=0$. Move to any other weights $w+d$:

$$
L(w+d)=\|r-Xd\|^2=\|r\|^2-2\,d^\top(X^\top r)+\|Xd\|^2=L(w)+\|Xd\|^2
$$

The middle term vanished because $X^\top r=0$. A squared length is never negative, so **no other weights give a smaller loss**.

#### Step 5: Solve by elimination

Compute each entry as a column dot product:

$$
X^\top X=\begin{bmatrix}4&4&2\\4&6&3\\2&3&2\end{bmatrix},\qquad X^\top y=\begin{bmatrix}18\\25\\14\end{bmatrix}
$$

| Operation | New row (coefficients, then right side) | Why |
| --- | --- | --- |
| $R_2-R_1$ | $[0,\ 2,\ 1 \mid 7]$ | removes $w_0$ from row 2 |
| $R_3-\tfrac12R_1$ | $[0,\ 1,\ 1 \mid 5]$ | removes $w_0$ from row 3 |
| $R_3-\tfrac12R_2$ | $[0,\ 0,\ \tfrac12 \mid \tfrac32]$ | removes $w_1$ from row 3 |

Back substitution:

1. $\tfrac12w_2=\tfrac32$, so $w_2=3$.
2. $2w_1+3=7$, so $w_1=2$.
3. $4w_0+8+6=18$, so $w_0=1$.

The model is **minutes = 1 + 2·drinks + 3·food**. The residuals are $(1,-1,-1,1)$ and the loss is 4.

**Misconception: "You must compute $(X^\top X)^{-1}$."** We just found $w$ without any inverse. Writing $w=(X^\top X)^{-1}X^\top y$ correctly *describes* the answer when the inverse exists, but it is a poor *procedure*. Building the inverse means solving $d+1$ systems (one per column of the identity matrix) and then multiplying. You only need to solve one, which is less work and leaves fewer places for rounding error.

#### Step 6: Implement it yourself

```python
import numpy as np

def solve(A, b, tol=1e-10):
    """Solve Aw = b by elimination with row swaps, then back substitution."""
    M = np.column_stack([A, b]).astype(float)      # augmented matrix [A | b]
    n = len(b)
    scale = np.abs(A).max()                        # size of a "normal" entry
    for col in range(n):
        pivot = col + np.argmax(np.abs(M[col:, col]))  # largest usable entry
        if abs(M[pivot, col]) <= tol * scale:          # effectively zero
            raise ValueError(f"no pivot in column {col}: weights not unique")
        M[[col, pivot]] = M[[pivot, col]]              # swap rows
        for row in range(col + 1, n):
            factor = M[row, col] / M[col, col]
            M[row, col:] -= factor * M[col, col:]
    w = np.zeros(n)
    for row in range(n - 1, -1, -1):                   # bottom row first
        known = M[row, row + 1:n] @ w[row + 1:]
        w[row] = (M[row, -1] - known) / M[row, row]
    return w

def add_intercept(features):
    return np.column_stack([np.ones(len(features)), features])

def fit_linear(features, y):
    X = add_intercept(features)
    return solve(X.T @ X, X.T @ y)

features = np.array([[0, 0], [1, 0], [1, 1], [2, 1]], dtype=float)
y = np.array([2, 2, 5, 9], dtype=float)
X = add_intercept(features)
w = fit_linear(features, y)
r = y - X @ w
assert np.allclose(w, [1, 2, 3])
assert np.allclose(X.T @ r, 0)          # the condition we derived

# Gradient check at an arbitrary point (all zeros)
loss = lambda v: np.sum((y - X @ v) ** 2)
v, h = np.zeros(3), 1e-6
numeric = np.array([(loss(v + h*e) - loss(v - h*e)) / (2*h) for e in np.eye(3)])
assert np.allclose(numeric, -2 * X.T @ (y - X @ v))
```

```mermaid
flowchart TD
    A["Feature table, n rows by d columns"] --> B["Add ones column: X"]
    B --> C["Form XᵀX and Xᵀy"]
    C --> D["Eliminate with row swaps"]
    D --> E{"Usable pivot in every column?"}
    E -- "yes" --> F["Back substitute: unique w"]
    E -- "no" --> G["Stop: columns are dependent"]
    F --> H["Check that Xᵀr is zero"]
```

#### Step 7: Read the weights carefully

**Misconception: "The largest coefficient marks the most important feature."** Count drinks in **dozens** instead of single drinks:

```python
scaled = features.copy()
scaled[:, 0] /= 12
w_scaled = fit_linear(scaled, y)        # [1, 24, 3]
assert np.allclose(add_intercept(scaled) @ w_scaled, X @ w)
```

The drinks weight jumps from 2 to 24 and now dwarfs the food weight of 3. Every prediction is unchanged. A coefficient means "change in prediction per **one unit** of this feature, with the other features held fixed". Its size depends on the unit you chose, so it cannot rank importance by itself.

### Faded Example

New data, same procedure. Fill in the blanks ① to ⑤.

| $x_1$ | $x_2$ | $y$ |
| --- | --- | --- |
| 0 | 1 | 6 |
| 1 | 0 | 4 |
| 1 | 1 | 3 |
| 2 | 2 | 11 |

> [!question] Complete the solution
>
> $$
> X^\top X=\begin{bmatrix}4&4&4\\4&①&②\\4&②&6\end{bmatrix},\quad X^\top y=\begin{bmatrix}24\\29\\③\end{bmatrix}
> $$
>
> - $R_2-R_1$ gives $[0,\ 2,\ 1\mid 5]$.
> - $R_3-R_1$ gives $[0,\ 1,\ 2\mid 7]$.
> - $R_3-\tfrac12R_2$ gives ④.
> - Back substitution gives $(w_0,w_1,w_2)=$ ⑤.

> [!check]- Answer & Why
>
> - ① $=\sum x_1^2=0+1+1+4=6$. It is column $x_1$ dotted with itself.
> - ② $=\sum x_1x_2=0+0+1+4=5$. It appears twice because $X^\top X$ is symmetric.
> - ③ $=\sum x_2y=6+0+3+22=31$.
> - ④ $=[0,\ 0,\ \tfrac32\mid\tfrac92]$. This removes $w_1$, leaving one unknown.
> - ⑤ $=(2,1,3)$. First $w_2=3$. Then $2w_1+3=5$ gives $w_1=1$. Then $4w_0+4+12=24$ gives $w_0=2$.
>
> Check: the residuals are $(1,1,-3,1)$. They sum to zero, and their dot product with each feature column is also zero.

### Boundary Conditions & Failure Modes

#### Collinear features: the weights are not unique

Features are **collinear** when one column of $X$ can be built from the others. Add "total items" $x_3=x_1+x_2$ to the café data. Then the change $d=(0,1,1,-1)$ gives $Xd=0$, so adding any multiple of $d$ to the weights changes no prediction:

| $(w_0,w_1,w_2,w_3)$ | Prediction for order D (2 drinks, 1 food, 3 total) |
| --- | --- |
| $(1,2,3,0)$ | 8 |
| $(1,0,1,2)$ | 8 |
| $(1,100,101,-98)$ | 8 |

All three have the same loss. Your `solve` raises an error instead of picking one.

**Why $X^\top X$ becomes singular** (has no inverse):

- If $Xd=0$, then $X^\top Xd=0$.
- In the other direction, if $X^\top Xd=0$, then $d^\top X^\top Xd=\|Xd\|^2=0$, so $Xd=0$.

So $X^\top X$ is invertible **exactly when** the columns of $X$ are independent. When they are not, the normal equations still have solutions (stated here without proof), just infinitely many.

**Fix:** remove the redundant column.

#### Nearly collinear features: unique but fragile

Take two almost identical columns and no intercept, to keep it small:

$$
X=\begin{bmatrix}1&1\\1&1.001\end{bmatrix}
$$

| Targets $y$ | Solution $w$ |
| --- | --- |
| $(2,\ 2)$ | $(2,\ 0)$ |
| $(2,\ 2.001)$ | $(1,\ 1)$ |

A change of 0.001 in one target moved each weight by 1. Elimination succeeds, but do not read much into the individual weights.

#### Other limits

| Situation | What happens |
| --- | --- |
| Fewer rows than weights ($n<d+1$) | Columns must be dependent, so the weights are not unique. |
| A feature has the same value in every row | It duplicates the ones column, up to a multiple. |
| The true pattern is not a weighted sum | You get the best weighted sum, which may still predict badly. |
| Many features relative to rows | Low training loss can be overfitting, so judge on held-out data. |
| A feature is unknown at prediction time | The fit can look excellent and be useless, because of leakage. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: solve it unaided
>
| $x_1$ | $x_2$ | $y$ |
| --- | --- | --- |
| 0 | 0 | 5 |
| 1 | 1 | 7 |
| 2 | 1 | 6 |
| 3 | 2 | 12 |
>
> (a) Form the normal equations, solve them by hand, and confirm with your code.
>
> (b) Fitting $y$ on $x_1$ alone gives a slope of $+2$. Compare that with your joint $w_1$ and explain.

> [!check]- Answer & Why  
> (a)
>
> $$
> \begin{bmatrix}4&6&4\\6&14&9\\4&9&6\end{bmatrix}w=\begin{bmatrix}30\\55\\37\end{bmatrix}
> $$
>
> - $R_2-1.5R_1$ gives $[0,5,3\mid10]$.
> - $R_3-R_1$ gives $[0,3,2\mid7]$.
> - $R_3-0.6R_2$ gives $[0,0,0.2\mid1]$.
>
> So $w=(4,-1,5)$. The residuals $(1,-1,-1,1)$ satisfy $X^\top r=0$.
>
> (b) The joint weight is $w_1=-1$, the opposite sign. There is no contradiction, because they answer different questions. The solo slope asks how $y$ differs as $x_1$ grows, **while $x_2$ is allowed to grow with it**. The joint weight asks how the prediction changes as $x_1$ grows **with $x_2$ held fixed**.

> [!question] Problem 2: a new case  
> A model has an intercept, temperature in °C, and the same temperature in °F, where $F=32+1.8C$.
>
> Analyst A reports $(w_0,w_C,w_F)=(10,2,0)$ and says °F is irrelevant. Analyst B reports $(170,11,-5)$ and says both temperatures matter a lot.
>
> (a) Is $X^\top X$ invertible?  
> (b) Can both fits have the same loss?  
> (c) What happens for a faulty row with $C=10$ and $F=60$?

> [!check]- Answer & Why  
> (a) No. The °F column equals $32\times$ the ones column plus $1.8\times$ the °C column. So $d=(32,\,1.8,\,-1)$ gives $Xd=0$. The dependence involves the intercept column, which is easy to miss if you compare only °C with °F.
>
> (b) Yes. B equals A $+\,5d$, so every consistent row gets the same prediction. At $C=10$, $F=50$: A gives $10+20=30$ and B gives $170+110-250=30$. Neither analyst's claim about importance is supported.
>
> (c) The row breaks the conversion rule. A predicts $30$, but B predicts $170+110-300=-20$. Weights that agree on the training data can disagree sharply once the dependence between features stops holding. Drop one of the two temperature columns.

### Retention Anchors

**Decision triggers**

- Several numeric features, a weighted sum and squared error: build $X$ with a ones column and solve $X^\top Xw=X^\top y$.
- A missing pivot: look for a feature built from others, including from the ones column.

**Invariants**

- $X^\top X$ is $(d+1)\times(d+1)$ and symmetric, and its top-left entry is $n$.
- At the solution, $X^\top(y-Xw)=0$.
- $L(w+d)=L(w)+\|Xd\|^2$ when $w$ solves the normal equations.

**Error traps**

- Forgetting the ones column.
- Fitting features one at a time and combining the slopes.
- Computing an inverse when you only need to solve a system.
- Ranking features by raw coefficient size.
- Trusting individual weights when features are collinear or nearly so.
