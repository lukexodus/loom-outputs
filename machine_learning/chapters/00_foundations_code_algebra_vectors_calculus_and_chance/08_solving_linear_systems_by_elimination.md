## Solving Linear Systems by Elimination

### Advance Organizer

**Goal.** Solve a 3×3 system by hand, turn the same steps into code, and check the answer yourself.

**What you bring:**

- **Rearranging one equation:** from $2w + 3 = 7$ you can isolate $w = 2$.
- **Matrix product:** $Aw$ takes the dot product of each row of $A$ with $w$, giving one number per row.

**The new object.** A stall sells coffee, buns and eggs. You see three receipts but no price list.

| Receipt | Coffees | Buns | Eggs | Total paid |
| --- | --- | --- | --- | --- |
| 1 | 0 | 2 | 1 | 7 |
| 2 | 2 | 1 | 1 | 7 |
| 3 | 4 | 4 | 1 | 15 |

Call the unknown prices $w_1, w_2, w_3$. Each receipt is one equation:

$$
\begin{aligned} 0w_1 + 2w_2 + 1w_3 &= 7\\ 2w_1 + 1w_2 + 1w_3 &= 7\\ 4w_1 + 4w_2 + 1w_3 &= 15 \end{aligned}
$$

A **linear system** is a set of equations like this, where each unknown is only multiplied by a known number and then added. There are no squares of unknowns and no unknowns multiplied together. In compact form it is $Aw = b$:

$$
A=\begin{bmatrix}0&2&1\\2&1&1\\4&4&1\end{bmatrix},\quad w=\begin{bmatrix}w_1\\w_2\\w_3\end{bmatrix},\quad b=\begin{bmatrix}7\\7\\15\end{bmatrix}
$$

Row $i$ says $\sum_{j=1}^{3} A_{ij}w_j = b_i$.

**When this procedure applies:** you have $n$ equations and $n$ unknowns, so $A$ is square. In machine learning terms, rows are data examples, $w$ holds weights and $b$ holds targets.

> [!question] Entry Prediction  
> A natural first move is to use equation 1 to remove $w_1$ from equations 2 and 3. That means subtracting some multiple of equation 1 from each. What multiple removes $2w_1$ from equation 2? Does the difficulty mean the prices cannot be found?

> [!check]- Answer & Why  
> You would need a multiple $m$ with $2 - m\cdot 0 = 0$. No such number exists, and the formula $m = 2/0$ divides by zero. Equation 1 contains no information about $w_1$, so it cannot be used to remove $w_1$.
>
> The prices can still be found. The order in which you wrote the receipts is arbitrary, so put a receipt that contains coffee on top.

### Conceptual Why + Worked Example

#### Why you may change the equations

You may rewrite the system using moves that keep exactly the same solutions.

| Move | Why no solution is lost or invented |
| --- | --- |
| Swap two rows | The same equations are listed in a different order. |
| Subtract $m \times$ one row from another | Any $w$ satisfying both old rows satisfies the new one. Adding $m \times$ that row back undoes the move. |

To save writing, place $b$ beside $A$. This is the **augmented matrix** $[A \mid b]$. Each move applies to the whole row, including the number from $b$.

**Gaussian elimination** uses these moves to create zeros below the diagonal, one column at a time. The diagonal runs from top left to bottom right.

- The **pivot** is the diagonal entry you use to clear the entries under it.
- The **multiplier** is $m = \dfrac{\text{entry to remove}}{\text{pivot}}$.
- The rule for choosing a pivot is to take the entry with the largest size, ignoring sign, in the current column, from the current row downward. Swap its row into place. This rule is called **partial pivoting**.

```mermaid
flowchart TD
    S["Write A with b beside it, start at column 1"] --> P{"Largest size in this column, current row or below"}
    P -->|"zero or negligible"| X["Stop: no usable pivot"]
    P -->|"usable"| W["Swap that row into the current row"]
    W --> E["Subtract multiples of it to zero the entries below"]
    E --> N{"Another column?"}
    N -->|"yes"| P
    N -->|"no"| B["Back substitution from the bottom row up"]
    B --> C["Check Aw - b using the original A and b"]
```

#### Worked example by hand

Start:

$$
\left[\begin{array}{ccc|c}0&2&1&7\\2&1&1&7\\4&4&1&15\end{array}\right]
$$

**Column 1.** The candidates are $0, 2, 4$. The largest is $4$, so swap rows 1 and 3.

$$
\left[\begin{array}{ccc|c}4&4&1&15\\2&1&1&7\\0&2&1&7\end{array}\right]
$$

- Row 2 has $m = 2/4 = 0.5$. Compute $R_2 - 0.5R_1 = [0,\,-1,\,0.5 \mid -0.5]$.
- Row 3 already starts with $0$, so $m = 0$ and it stays the same.

**Column 2.** Look only at rows 2 and 3, because row 1 is finished. The candidates are $-1$ and $2$. The size of $2$ is larger, so swap.

$$
\left[\begin{array}{ccc|c}4&4&1&15\\0&2&1&7\\0&-1&0.5&-0.5\end{array}\right]
$$

- $m = -1/2 = -0.5$, so compute $R_3 - (-0.5)R_2 = [0,\,0,\,1 \mid 3]$.

$$
\left[\begin{array}{ccc|c}4&4&1&15\\0&2&1&7\\0&0&1&3\end{array}\right]
$$

This staircase shape, with zeros below the diagonal, is called **upper triangular**.

#### Back substitution

**Back substitution** solves the staircase from the bottom up. The bottom row has one unknown, and each row above adds only one new unknown.

| Row | Equation | Result |
| --- | --- | --- |
| 3 | $1w_3 = 3$ | $w_3 = 3$ |
| 2 | $2w_2 + 1(3) = 7$ | $w_2 = 2$ |
| 1 | $4w_1 + 4(2) + 1(3) = 15$ | $w_1 = 1$ |

**Check the leftover.** The quantity $Aw - b$ (often called the *residual*) measures how far each equation is from being satisfied. Use the **original** numbers, so that a mistake made during elimination cannot hide.

$$
Aw - b = \begin{bmatrix}4+3\\2+2+3\\4+8+3\end{bmatrix} - \begin{bmatrix}7\\7\\15\end{bmatrix} = \begin{bmatrix}0\\0\\0\end{bmatrix}
$$

**Misconception: "I must compute the inverse of $A$ first."** An inverse, written $A^{-1}$, is a second matrix intended to undo $A$. You just solved the system without building one. For large $n$, building an inverse takes about three times as much arithmetic as elimination, and it gives no benefit for solving one system.

#### The same steps in code

```python
import numpy as np

def solve(A, b, tol=1e-12):
    """Return w with A @ w = b, up to rounding. A: (n, n), b: (n,)."""
    M = np.column_stack([A, b]).astype(float)   # augmented copy, (n, n+1)
    n = len(b)
    scale = np.max(np.abs(M[:, :n]))            # largest size in A

    # Gaussian elimination
    for k in range(n):
        p = k + np.argmax(np.abs(M[k:, k]))     # row of the best pivot
        if np.abs(M[p, k]) <= tol * scale:
            raise ValueError(f"no usable pivot in column {k}")
        M[[k, p]] = M[[p, k]]                   # swap rows k and p
        m = M[k+1:, k] / M[k, k]                # one multiplier per lower row
        M[k+1:] -= m[:, None] * M[k]            # clear the column

    # back substitution
    w = np.zeros(n)
    for i in range(n - 1, -1, -1):              # n-1 down to 0
        known = M[i, i+1:n] @ w[i+1:]           # terms already solved
        w[i] = (M[i, n] - known) / M[i, i]
    return w

A = np.array([[0, 2, 1], [2, 1, 1], [4, 4, 1]])
b = np.array([7, 7, 15])
w = solve(A, b)
print(w)                          # [1. 2. 3.]
print(A @ w - b)                  # [0. 0. 0.]
assert np.allclose(A @ w - b, 0)
```

Notes on the less familiar lines:

- `column_stack` glues `b` on as an extra column. `astype(float)` makes a decimal-number copy, so your inputs are not changed and fractions are not cut off.
- `argmax` returns the position of the largest value *within the slice*. Adding `k` turns it into a row number in `M`.
- `m[:, None]` has shape `(n-k-1, 1)`. Broadcasting it against `M[k]`, of shape `(n+1,)`, updates all lower rows at once.
- `raise ValueError(...)` stops the function with an error message.
- `tol` decides what counts as negligible. The value `1e-12` is a practical choice, not a mathematical law.

### Faded Example

Fill in parts (a) to (f).

$$
\left[\begin{array}{ccc|c}1&2&1&3\\2&2&4&14\\4&2&2&12\end{array}\right]
$$

**Given:** the largest entry in column 1 is $4$, so swap rows 1 and 3. Then $m = 2/4 = 0.5$ for row 2.

$$
\left[\begin{array}{ccc|c}4&2&2&12\\0&1&3&8\\1&2&1&3\end{array}\right]
$$

> [!question] Complete the solution
>
> - **(a)** Find the multiplier for row 3 and the new row 3.
> - **(b)** Is a swap needed for column 2? Why?
> - **(c)** Find the next multiplier and the new bottom row.
> - **(d)** Back-substitute to find $w_1, w_2, w_3$.
> - **(e)** Check all three original equations.
> - **(f)** In the code, why is deleting `k +` from the pivot line a bug?

> [!check]- Answer & Why  
> **(a)** $m = 1/4 = 0.25$. New row 3 is $[0,\,1.5,\,0.5 \mid 0]$. The right side changes too: $3 - 0.25(12) = 0$.
>
> **(b)** Yes. The candidates are $1$ and $1.5$, and partial pivoting puts $1.5$ on top. The pivot $1$ would also work in exact arithmetic, but following the rule keeps every multiplier no larger than 1 in size.
>
> **(c)** After the swap, $m = 1/1.5 = 2/3$. The bottom row is $[0,\,0,\,8/3 \mid 8]$.
>
> **(d)** $w_3 = 8 \div (8/3) = 3$. Then $1.5w_2 + 0.5(3) = 0$ gives $w_2 = -1$. Then $4w_1 + 2(-1) + 2(3) = 12$ gives $w_1 = 2$.
>
> **(e)** $2 - 2 + 3 = 3$, then $4 - 2 + 12 = 14$, then $8 - 2 + 6 = 12$. All match. A computer may show a tiny nonzero leftover, because it cannot store $2/3$ exactly.
>
> **(f)** `argmax` counts from the start of the slice, which is row `k`. Without `k +`, the code can select a different row, including one that is already finished, and swapping that row would destroy the staircase. Some easy systems still give correct answers, so this bug can hide.

### Boundary Conditions & Failure Modes

#### Zero pivot

If the entry in the pivot position is zero but a lower entry in that column is not, swap and continue. If **every** candidate is zero, swapping cannot help. The method then cannot produce a single answer, and the next unit explains what that means.

#### Tiny pivot

**Misconception: "Row order never matters."** In exact arithmetic, swapping rows leaves the solution unchanged. In rounded arithmetic, it can change the **computed** answer.

Imagine a calculator that keeps only 3 significant digits (the first three meaningful digits of every result):

$$
\begin{aligned}0.0001w_1 + w_2 &= 1\\ w_1 + w_2 &= 2\end{aligned}
$$

The true answer is close to $w_1 = 1$, $w_2 = 1$.

| Step | No swap | Swap first |
| --- | --- | --- |
| Multiplier | $1/0.0001 = 10000$ | $0.0001/1 = 0.0001$ |
| New second row, before rounding | $-9999\,w_2 = -9998$ | $0.9999\,w_2 = 0.9998$ |
| After rounding | $-10000\,w_2 = -10000$ | $1.00\,w_2 = 1.00$ |
| $w_2$ | $1.00$ | $1.00$ |
| $w_1$ | $(1 - 1.00)/0.0001 = \mathbf{0}$ | $2 - 1.00 = \mathbf{1.00}$ |

The huge multiplier swamped the original numbers in row 2. Back substitution then divided by the tiny pivot, which magnified what was lost.

Real computers store decimals in a format called *floating point*, which keeps about 16 significant digits. The same failure happens with a pivot of `1e-20`: without a swap the result is `[0, 1]`, and with a swap it is `[1, 1]`.

#### A small leftover can mislead

Take $A = \begin{bmatrix}1&1\quad 1&1.0001\end{bmatrix}$ and $b = \begin{bmatrix}2\quad 2.0001\end{bmatrix}$. The true solution is $w = (1, 1)$.

The very wrong guess $w = (2, 0)$ gives $Aw - b = (0, -0.0001)$. The two equations describe almost the same line, so points far apart can nearly satisfy both. A large leftover signals a problem, but a small one **does not guarantee** an accurate $w$. Row swaps cannot remove this sensitivity, because it comes from the system itself.

#### Other limits

- **Very different row sizes:** multiplying one equation by a huge number can make its entry look like the "largest" pivot without making it a good one. Partial pivoting works well in practice but is not infallible.
- **Non-square data:** 100 examples with 3 unknown weights is outside this procedure. Do not simply drop 97 rows.
- **Large numbers:** `np.allclose(leftover, 0)` uses a small fixed allowance here. When entries of $b$ are very large, judge the leftover relative to their size.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before starting.

> [!question] 1. Unassisted hand solve  
> Solve using partial pivoting, then check $Aw - b$.
>
> $$
> \left[\begin{array}{ccc|c}2&1&-1&3\\4&2&1&12\\2&3&1&5\end{array}\right]
> $$

> [!check]- Answer & Why  
> Swap rows 1 and 2, because $4$ is the largest entry in column 1. Both multipliers are $0.5$:
>
> $$
> \left[\begin{array}{ccc|c}4&2&1&12\\0&0&-1.5&-3\\0&2&0.5&-1\end{array}\right]
> $$
>
> A zero has appeared in the second pivot position, even though the original system did not show one there. Swap rows 2 and 3. The matrix is then already upper triangular.
>
> Back substitution gives $w_3 = 2$, $w_2 = -1$, $w_1 = 3$.
>
> Check: $6 - 1 - 2 = 3$, then $12 - 2 + 2 = 12$, then $6 - 3 + 2 = 5$. So $Aw - b = 0$. Pivot checks are needed at **every** column, because elimination changes the entries.

> [!question] 2. Transfer: fit a bent curve  
> Find $w_1, w_2, w_3$ so that $y = w_1 + w_2x + w_3x^2$ passes through $(0, 2)$, $(1, 2)$ and $(2, 4)$. The curve is bent. Can you still use a linear system? Build $A$ and $b$, then solve.

> [!check]- Answer & Why  
> Yes. The values of $x$ and $x^2$ are **known** numbers. The unknowns $w$ are only multiplied by them and added. Each data point gives a row $[1, x, x^2]$:
>
> $$
> \left[\begin{array}{ccc|c}1&0&0&2\\1&1&1&2\\1&2&4&4\end{array}\right]
> $$
>
> The column 1 candidates tie, so keep row 1. Subtracting it gives rows $[0,1,1 \mid 0]$ and $[0,2,4 \mid 2]$. Swap them, then use $m = 0.5$ to get $[0,0,-1 \mid -1]$.
>
> So $w = (2, -1, 1)$ and $y = 2 - x + x^2$. Substituting $x = 0, 1, 2$ gives $2, 2, 4$.

> [!question] 3. Code from a blank file  
> Write `solve(A, b)` without looking. Test it on problems 1 and 2, on `A = [[1e-20, 1], [1, 1]]` with `b = [1, 2]`, and on `A = [[1, 2], [2, 4]]` with `b = [3, 6]`. Predict each result before running it.

> [!check]- Answer & Why
>
| Test | Expected result | What it catches |
| --- | --- | --- |
| Problem 1 | close to `[3, -1, 2]` | a missing swap in a later column |
| Problem 2 | close to `[2, -1, 1]` | errors in building rows or in back substitution |
| Tiny pivot | close to `[1, 1]` | swapping only when a pivot is exactly zero |
| Last system | your error message | dividing by a zero pivot |
>
> In the last system, the second equation is twice the first. After one elimination step its row is all zeros, so there is no pivot for column 2.
>
> If a test fails, check that you converted to floats, swapped the whole augmented row, added `k` after `argmax`, and ran the back-substitution loop from bottom to top.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| $n$ equations, $n$ unknowns, unknowns only scaled and added | Eliminate, then back-substitute |
| A new column | Choose the largest-size entry at or below the diagonal |
| No usable candidate | Stop and report it |
| A finished answer | Compute $Aw - b$ with the original data |

**Invariants (things that stay true)**

- Allowed row moves keep the same solutions in exact arithmetic.
- After column $k$ is cleared, columns $1$ through $k$ have zeros below the diagonal.
- With partial pivoting, every multiplier has size at most 1.

**Error traps**

- Changing the left side of a row but forgetting its value in $b$.
- Swapping only when the pivot is exactly zero, which misses tiny pivots.
- Treating a small leftover as proof that $w$ is accurate.
- Building an inverse when all you need is $w$.
