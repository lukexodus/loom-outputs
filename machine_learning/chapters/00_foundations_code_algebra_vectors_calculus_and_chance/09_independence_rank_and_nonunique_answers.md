## Independence, Rank and Non-Unique Answers

### Advance Organizer

**Where you are.** You can multiply matrices and solve $Aw = b$ by elimination. This unit explains *why* elimination sometimes ends with one answer, sometimes with none, and sometimes with endlessly many.

**Two refreshers.**

- **ch00.it07:** in $Aw$, each output entry is the dot product of one row of $A$ with $w$.
- **ch00.it08:** elimination swaps rows and subtracts multiples of one row from another, and back substitution then reads off the unknowns from the bottom up.

**Why machine learning cares.** Many models in this course predict with $Aw$:

| Symbol | Plain meaning |
| --- | --- |
| Row of $A$ | One example, such as one house |
| Column of $A$ | One **feature**, meaning one measured property across all examples |
| $w$ | The **weights**, meaning how much each feature counts |
| $b$ | The **targets**, meaning the values you want $Aw$ to equal |

If two features carry the same information, the data cannot say which one deserves the weight. This unit makes that statement exact. Here we ask only for exact matches, $Aw = b$.

### Entry Prediction

> [!question] Entry Prediction  
> For each system, predict **none**, **one** or **infinitely many** solutions. Write down your reason before opening the answer.
>
> **P** (3 equations, 2 unknowns): $w_1 + w_2 = 3$, $w_1 + 2w_2 = 5$, $w_1 + 3w_2 = 7$
>
> **Q** (2 equations, 2 unknowns): $w_1 + 2w_2 = 2$, $2w_1 + 4w_2 = 4$

> [!check]- Answer & Why  
> **P has one solution:** $w = (1, 2)$ satisfies all three equations. The third equation adds no conflict.
>
> **Q has infinitely many:** the second equation is twice the first, so $(2,0)$, $(0,1)$ and every other pair with $w_1 + 2w_2 = 2$ works.
>
> Counting equations and unknowns would mislead you on both. What decides the answer is how the columns relate to each other and to $b$.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: mixing two powders

One scoop of powder X gives 2 g protein and 1 g fibre. One scoop of powder Y gives 1 g protein and 2 g fibre. You want exactly 4 g protein and 5 g fibre.

$$
w_1\begin{bmatrix}2\\1\end{bmatrix} + w_2\begin{bmatrix}1\\2\end{bmatrix} = \begin{bmatrix}4\\5\end{bmatrix}
$$

The answer is $w = (1, 2)$: one scoop of X and two of Y.

Scaling vectors and adding them is called a **linear combination**. The scaling numbers are the weights. They may be zero, negative or fractional.

Now replace Y with powder Z, which gives 4 g protein and 2 g fibre. Z is just a double scoop of X:

$$
w_1\begin{bmatrix}2\\1\end{bmatrix} + w_2\begin{bmatrix}4\\2\end{bmatrix} = (w_1 + 2w_2)\begin{bmatrix}2\\1\end{bmatrix}
$$

Every mix now has twice as much protein as fibre.

- Target $(4,5)$ breaks that ratio, so there is **no** solution.
- Target $(6,3)$ fits it, and only needs $w_1 + 2w_2 = 3$. So $(3,0)$, $(1,1)$ and $(-1,2)$ all work, giving **infinitely many** solutions. (Algebra allows $-1$ scoops even though a kitchen does not.)

#### Representational: the columns as arrows

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 320" role="img" style="max-width:100%;height:auto">  
<title>Independent versus dependent columns (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="320" fill="`#ffffff`" />  
<g stroke="`#9ca3af`" stroke-width="1">  
<line x1="60" y1="260" x2="320" y2="260" /><line x1="60" y1="260" x2="60" y2="40" />  
<line x1="420" y1="260" x2="720" y2="260" /><line x1="420" y1="260" x2="420" y2="40" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#111827`">  
<text x="60" y="24" font-weight="bold">Independent: two directions (svg_diagram)</text>  
<text x="420" y="24" font-weight="bold">Dependent: one direction</text>  
<text x="60" y="290">b = a1 + 2·a2, exactly one recipe</text>  
<text x="420" y="290">Combinations stay on the dashed line</text>  
</g>  
<polyline points="60,260 140,220 220,60" fill="none" stroke="`#6b7280`" stroke-width="2" stroke-dasharray="5,4" />  
<line x1="60" y1="260" x2="140" y2="220" stroke="`#1d4ed8`" stroke-width="3" marker-end="url(#rk-blue)" />  
<line x1="60" y1="260" x2="100" y2="180" stroke="`#c2410c`" stroke-width="3" marker-end="url(#rk-orange)" />  
<circle cx="220" cy="60" r="5" fill="`#111827`" />  
<line x1="420" y1="260" x2="700" y2="120" stroke="`#6b7280`" stroke-width="2" stroke-dasharray="5,4" />  
<line x1="420" y1="260" x2="580" y2="180" stroke="`#c2410c`" stroke-width="3" marker-end="url(#rk-orange)" />  
<line x1="420" y1="260" x2="500" y2="220" stroke="`#1d4ed8`" stroke-width="5" marker-end="url(#rk-blue)" />  
<circle cx="660" cy="140" r="5" fill="`#111827`" />  
<circle cx="580" cy="60" r="5" fill="`#ffffff`" stroke="`#111827`" stroke-width="2" />  
<g font-family="sans-serif" font-size="13" fill="`#111827`">  
<text x="143" y="236">a1 (2,1)</text><text x="66" y="172">a2 (1,2)</text><text x="230" y="64">b (4,5)</text>  
<text x="488" y="244">a1</text><text x="560" y="170">a2 = 2·a1</text>  
<text x="630" y="128">(6,3) reachable</text><text x="592" y="64">(4,5) unreachable</text>  
</g>  
</svg>

#### Abstract: the rules

**Column view of a matrix product.** Call the columns of $A$ by the names $a_1, \dots, a_n$. Then

$$
Aw = \sum_{j=1}^{n} w_j a_j
$$

Why: entry $i$ of $Aw$ is $\sum_j A_{ij}w_j$. Collecting the $j$-th term from every entry gives $w_j$ times column $j$. These are the same numbers grouped differently. So **solving $Aw=b$ means finding a recipe that builds $b$ from the columns**.

**Linear independence.** Let $\mathbf{0}$ be the vector of all zeros. The columns are **linearly independent** if the only weights $z$ with $Az = \mathbf{0}$ are all zeros. They are **dependent** if some not-all-zero $z$ gives $\mathbf{0}$. Call such a $z$ a **zero recipe**.

In the powder example, $z = (-2, 1)$ is a zero recipe for X and Z: remove two scoops of X, add one of Z, and nothing changes. Dependence means at least one column can be built from the others.

**Rank.** The **rank** of $A$ is the largest number of linearly independent columns you can pick from it. X with Y has rank 2. X with Z has rank 1.

#### The invariant: ask two separate questions

|  | Columns independent | Columns dependent |
| --- | --- | --- |
| **$b$ is a combination of the columns** | exactly one | infinitely many |
| **$b$ is not** | none | none |

"Does an answer exist?" depends on $b$ together with $A$. "Could there be more than one?" depends on $A$ alone.

```mermaid
flowchart TD
  S["System Aw = b with n unknowns"] --> Q1{"Is rank of A with b appended larger than rank of A?"}
  Q1 -->|"yes: b adds a new direction"| N["No solution"]
  Q1 -->|"no: b is a combination of the columns"| Q2{"Is rank of A equal to n?"}
  Q2 -->|"yes: no zero recipe"| O["Exactly one"]
  Q2 -->|"no: a zero recipe exists"| M["Infinitely many"]
```

Here "$A$ with $b$ appended", written $[A \mid b]$ and called the **augmented matrix**, is $A$ with $b$ added as one extra column.

### First-Principles Mechanism & Misconceptions

#### Worked example: reading rank from elimination

$$
A = \begin{bmatrix}1&2&3\\2&5&7\\1&3&4\end{bmatrix},\qquad b = \begin{bmatrix}3\\7\\4\end{bmatrix},\qquad b' = \begin{bmatrix}3\\7\\5\end{bmatrix}
$$

Carry both targets along, so one elimination answers both.

$$
\left[\begin{array}{ccc|c|c}1&2&3&3&3\\2&5&7&7&7\\1&3&4&4&5\end{array}\right]
$$

**Step 1.** Do $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - R_1$. *Why:* this clears $w_1$ from the lower equations.

$$
\left[\begin{array}{ccc|c|c}1&2&3&3&3\\0&1&1&1&1\\0&1&1&1&2\end{array}\right]
$$

**Step 2.** Do $R_3 \leftarrow R_3 - R_2$. *Why:* this clears $w_2$ from the last equation.

$$
\left[\begin{array}{ccc|c|c}1&2&3&3&3\\0&1&1&1&1\\0&0&0&0&1\end{array}\right]
$$

**Step 3.** Count **pivots**, the first non-zero entry in each row of $A$'s part. There are two, in columns 1 and 2. So **rank $= 2$**, although $A$ is $3\times3$.

**Step 4.** Check each target.

- For $b'$, the last row says $0 = 1$. No weights can do that, so there is **no solution**.
- For $b$, the last row says $0 = 0$. It is harmless, so solutions exist.

**Step 5.** Column 3 has no pivot, so $w_3$ is **free**: you may choose it. Set $w_3 = t$. Row 2 gives $w_2 = 1 - t$. Row 1 gives $w_1 = 3 - 2(1-t) - 3t = 1 - t$.

$$
w = \begin{bmatrix}1\\1\\0\end{bmatrix} + t\begin{bmatrix}-1\\-1\\1\end{bmatrix}
$$

The second vector is a zero recipe. It records that column 3 equals column 1 plus column 2.

#### Why the mechanism works

**Why pivots count independent columns.** Row operations can be undone, so they do not change which weights solve $Az=\mathbf{0}$. The dependences among columns therefore survive elimination, where they are easy to see. The column *entries* do change, so if you need the independent columns themselves, take them from the **original** $A$.

**Why one zero recipe gives endlessly many answers.** If $Aw=b$ and $Az=\mathbf{0}$, then by linearity

$$
A(w + tz) = Aw + t\,Az = b + \mathbf{0} = b \quad\text{for every } t
$$

**Why there are never exactly two.** Suppose two different $w$ and $w'$ both solve the system. Then $A(w - w') = \mathbf{0}$, so $w-w'$ is a zero recipe, and it generates infinitely many solutions.

**Limits on rank.** Each pivot needs its own row and its own column, so rank is at most the smaller of the two counts. With more unknowns than equations, rank is less than $n$, so "exactly one" is impossible. It is also an established fact that the number of independent rows equals the number of independent columns.

#### Faded example: you finish it

$$
A = \begin{bmatrix}1&1&3\\2&3&8\\1&2&5\end{bmatrix},\qquad b = \begin{bmatrix}2\\5\\3\end{bmatrix}
$$

Step 1 is done for you: $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - R_1$ give

$$
\left[\begin{array}{ccc|c}1&1&3&2\\0&1&2&1\\0&1&2&1\end{array}\right]
$$

> [!question] Faded steps
>
> 1. Which row operation comes next, and what is the new last row?
> 2. What are the rank of $A$ and the rank of $[A \mid b]$?
> 3. Set $w_3 = t$ and write all solutions.
> 4. Which zero recipe do you see, and what does it say about column 3?

> [!check]- Answer & Why
>
> 1. $R_3 \leftarrow R_3 - R_2$ gives $[0\;0\;0 \mid 0]$.
> 2. Both are 2. The target created no new pivot, so $b$ is a combination of the columns.
> 3. $w_2 = 1 - 2t$, and $w_1 = 2 - w_2 - 3t = 1 - t$. So $w = (1-t,\; 1-2t,\; t)$. There are infinitely many because $2 < 3$ unknowns.
> 4. $z = (-1,-2,1)$, so column 3 equals column 1 plus twice column 2.

#### Invertibility: undoing $A$

The **identity matrix** $I$ has ones on its diagonal and zeros elsewhere, so $Iw = w$. A square matrix $A$ is **invertible** if some matrix $A^{-1}$ satisfies $A^{-1}A = AA^{-1} = I$. It undoes $A$, so $Aw=b$ gives $w = A^{-1}b$.

**Worked instance.** For the X and Y powders, solve $Av = (1,0)$ and $Av = (0,1)$ together:

$$
\left[\begin{array}{cc|cc}2&1&1&0\\1&2&0&1\end{array}\right] \;\to\; \left[\begin{array}{cc|cc}1&0&2/3&-1/3\\0&1&-1/3&2/3\end{array}\right]
$$

The right half is $A^{-1}$. Then $A^{-1}(4,5) = (1,2)$, matching the scoops found earlier.

For an $n\times n$ matrix, these statements stand or fall together: it is invertible, its columns are independent, its rank is $n$, and $Aw=b$ has exactly one solution for **every** $b$.

#### Misconception 1: "Every square matrix has an inverse"

> [!question] Predict  
> Let $A = \begin{bmatrix}1&2\quad 2&4\end{bmatrix}$. Compute $A(2,0)$ and $A(0,1)$. Can any $A^{-1}$ exist?

> [!check]- Answer & Why  
> **Refute:** both products equal $(2,4)$. An inverse would have to turn $(2,4)$ back into $(2,0)$ *and* into $(0,1)$. One matrix times one vector gives only one result, so no inverse exists.
>
> **Repair:** being square is required for an inverse but is not enough. The columns must also be independent. Here column 2 is twice column 1.

#### Misconception 2: "More equations than unknowns means no solution"

> [!question] Predict  
> Fit a straight line $y = w_1 + w_2 x$ exactly through $(1,3)$, $(2,5)$ and $(3,7)$. That is 3 equations and 2 unknowns. Is it possible? What if the last point is $(3,8)$?

> [!check]- Answer & Why
>
> $$
> \begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix}\begin{bmatrix}w_1\\w_2\end{bmatrix} = \begin{bmatrix}3\\5\\7\end{bmatrix}
> $$
>
> **Refute:** $w = (1,2)$ works, because the three points lie on $y = 1 + 2x$. With $(3,8)$ there is no exact line.
>
> **Repair:** extra equations are extra conditions. They rule out a solution only if they *conflict*, meaning $b$ is not a combination of the columns.

#### Boundary: nearly dependent columns

The yes/no test hides a practical danger. Take

$$
A = \begin{bmatrix}1&1\\1&1.001\end{bmatrix}
$$

The columns are independent, so every $b$ has exactly one solution. Watch that solution as the second target moves slightly:

| $b$ | Solution $w$ |
| --- | --- |
| $(2,\ 2.000)$ | $(2,\ 0)$ |
| $(2,\ 2.001)$ | $(1,\ 1)$ |
| $(2,\ 2.002)$ | $(0,\ 2)$ |

*Why:* subtracting the rows gives $0.001\,w_2 = b_2 - b_1$, so any change in $b_2$ is multiplied by 1000. The two columns point in almost the same direction, and telling their weights apart relies on their tiny difference. **Unique does not mean stable.** Real measurements contain errors, so such weights should not be trusted.

#### Run it: rank on a computer

`np.linalg.matrix_rank` estimates rank. `np.column_stack` appends $b$ as an extra column.

```python
import numpy as np

def classify(A, b):
    """Return how many exact solutions Aw = b has."""
    r = np.linalg.matrix_rank(A)
    r_aug = np.linalg.matrix_rank(np.column_stack([A, b]))
    if r_aug > r:
        return "none"
    if r == A.shape[1]:          # A.shape[1] is n, the number of unknowns
        return "one"
    return "infinitely many"

A = np.array([[1, 2, 3], [2, 5, 7], [1, 3, 4]], dtype=float)
assert classify(A, np.array([3.0, 7.0, 4.0])) == "infinitely many"
assert classify(A, np.array([3.0, 7.0, 5.0])) == "none"

# Every value of t gives a solution
for t in [-2.0, 0.0, 10.0]:
    assert np.allclose(A @ np.array([1 - t, 1 - t, t]), [3, 7, 4])

# Nearly dependent: full rank, but sensitive
S = np.array([[1.0, 1.0], [1.0, 1.001]])
assert np.linalg.matrix_rank(S) == 2
for b2 in [2.000, 2.001, 2.002]:
    print(b2, np.linalg.solve(S, np.array([2.0, b2])))
```

**Where this breaks.** Computers round decimals, so a value that should be exactly zero may come out as a tiny non-zero number. `matrix_rank` therefore treats very small quantities as zero, using a tolerance. For nearly dependent data, its verdict depends on that tolerance. Do not rely on `np.linalg.solve` raising an error to detect dependence.

### Contrasting Cases

| Case | $A$ | $b$ | Independent columns? | $b$ a combination? | Solutions |
| --- | --- | --- | --- | --- | --- |
| Square, full rank | $\begin{bmatrix}2&1\quad 1&2\end{bmatrix}$ | $(4,5)$ | yes | yes | one |
| Square, dependent | $\begin{bmatrix}2&4\quad 1&2\end{bmatrix}$ | $(6,3)$ | no | yes | infinitely many |
| Same $A$, new target | $\begin{bmatrix}2&4\quad 1&2\end{bmatrix}$ | $(4,5)$ | no | no | none |
| Tall (more rows) | $\begin{bmatrix}1&1\quad 1&2\quad 1&3\end{bmatrix}$ | $(3,5,7)$ | yes | yes | one |
| Wide (more columns) | $\begin{bmatrix}1&0&2\quad 0&1&3\end{bmatrix}$ | $(4,5)$ | no | yes | infinitely many |

#### Looks can deceive

| Matrix | Tempting verdict | Actual verdict |
| --- | --- | --- |
| $\begin{bmatrix}1&2&3\quad 2&5&7\quad 1&3&4\end{bmatrix}$ | "No column is a multiple of another, so independent" | **Dependent:** column 3 is column 1 plus column 2 |
| $\begin{bmatrix}1&2\quad 2&4\quad 3&7\end{bmatrix}$ | "Column 2 is double column 1, so dependent" | **Independent:** the third entry breaks the pattern, since $7 \ne 6$ |

Dependence must hold in **every row** with the **same weights**, and it may involve three or more columns at once.

### Exit Check (Unassisted Production)

Close the material above. Answer on paper or in an empty script.

> [!question] 1. Mechanism recall  
> Explain why a zero recipe turns one solution into infinitely many. Then explain why it cannot create a solution when none exists.

> [!check]- Answer & Why  
> If $Aw=b$ and $Az=\mathbf{0}$ with $z$ not all zeros, then $A(w+tz)=b$ for every $t$. Moving along $z$ changes the weights but not the output.
>
> For the same reason it cannot create a solution: adding a zero recipe never changes the output, so it cannot move an output onto an unreachable $b$.

> [!question] 2. Discrimination  
> Classify each system, and give a solution where one exists.
>
> - (a) $A=\begin{bmatrix}1&2\quad 3&4\end{bmatrix}$, $b=(5,11)$
> - (b) $A=\begin{bmatrix}1&3\quad 2&6\end{bmatrix}$, $b=(4,8)$
> - (c) $A=\begin{bmatrix}1&0\quad 0&1\quad 1&1\end{bmatrix}$, $b=(2,3,6)$
> - (d) $A=\begin{bmatrix}1&0&2\quad 0&1&3\end{bmatrix}$, $b=(4,5)$

> [!check]- Answer & Why
>
> - (a) **One:** $(1,2)$. The columns are not multiples of each other, so there is no zero recipe.
> - (b) **Infinitely many:** $w_1 + 3w_2 = 4$, for example $(1,1)$. Column 2 is three times column 1, and $b$ is four times column 1.
> - (c) **None:** the first two rows force $w=(2,3)$, so the third output is 5, not 6.
> - (d) **Infinitely many:** $w = (4-2t,\; 5-3t,\; t)$. Three columns with two entries each cannot all be independent.

> [!question] 3. Novel transfer: a price model  
> A model predicts price as $w_0 + w_r\cdot\text{is\_red} + w_b\cdot\text{is\_blue}$. Each item is exactly one colour, and each flag is 1 for yes and 0 for no. The rows of $A$ are $(1,1,0)$, $(1,0,1)$, $(1,1,0)$, $(1,0,1)$ and $b=(10,7,10,7)$.
>
> 1. How many solutions are there? Describe them.
> 2. Can you interpret $w_r$ on its own?
> 3. Propose a fix.
> 4. What if $b = (10,7,12,7)$?

> [!check]- Answer & Why
>
> 1. **Infinitely many.** Column 1 equals column 2 plus column 3. With $w_0 = t$, the solutions are $(t,\; 10-t,\; 7-t)$.
> 2. **No.** $w_r$ can be any number, depending on $t$, while every prediction stays the same. Only sums such as $w_0 + w_r = 10$ are fixed by the data.
> 3. Drop one redundant column. Without the all-ones column, $w = (w_r, w_b) = (10,7)$ is unique. Dropping a colour flag instead also works, and changes what the remaining weights mean.
> 4. **None.** Two identical rows demand different outputs, 10 and 12. No change of weights can give identical inputs different predictions.

> [!question] 4. Spiral link to elimination (ch00.it08)
>
> 1. $A=\begin{bmatrix}0&2\quad 3&1\end{bmatrix}$ has a zero in the top-left corner. Is it non-invertible?
> 2. After elimination, what is the difference between the rows $[0\;0 \mid 0]$ and $[0\;0 \mid 4]$?

> [!check]- Answer & Why
>
> 1. **No, it is invertible.** Swap the rows to get pivots 3 and 2, so the rank is 2. A zero in one position may only mean the rows are in an awkward order.
> 2. $[0\;0\mid0]$ says $0=0$, an equation that adds no information. $[0\;0\mid4]$ says $0=4$, a conflict, so there is no solution. A zero row in $A$ alone does not tell you which case you have.

> [!question] 5. Unaided code  
> From an empty file, write a function `zero_recipe_works(A, w, z)`. It should return `True` only if `z` is not all zeros, `A @ z` is zero, and `A @ (w + 5*z)` equals `A @ w`. Add one assert that should pass and one call that should return `False`.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np

def zero_recipe_works(A, w, z):
    nonzero = not np.allclose(z, 0)
    makes_zero = np.allclose(A @ z, 0)
    same_output = np.allclose(A @ (w + 5 * z), A @ w)
    return bool(nonzero and makes_zero and same_output)

A = np.array([[1.0, 2.0], [2.0, 4.0]])
w = np.array([2.0, 0.0])
assert zero_recipe_works(A, w, np.array([-2.0, 1.0]))
assert not zero_recipe_works(A, w, np.array([1.0, 1.0]))
```
>
> The non-zero check matters: all-zero weights give $\mathbf{0}$ for every matrix, so they say nothing about dependence. `np.allclose` allows for rounding.

### Retention Anchors

**Primitives**

- **Linear combination:** scale vectors and add them. $Aw$ is a combination of the columns of $A$.
- **Linear independence:** only all-zero weights give $\mathbf{0}$.
- **Rank:** the number of independent columns, equal to the number of pivots.
- **Invertible:** square with full rank, so it can be undone for every $b$.

**Causal edges**

- $b$ is not a combination of the columns → no solution.
- $b$ is a combination and the columns are independent → exactly one.
- $b$ is a combination and a zero recipe exists → infinitely many.
- Nearly dependent columns → unique weights that can swing sharply with small data changes.

**Refuted misconceptions**

- ~~Every square matrix has an inverse.~~ Its columns must be independent.
- ~~More equations than unknowns means no solution.~~ Only conflicting equations do.
- ~~A unique solution is a trustworthy one.~~ Near dependence can make it unstable.
