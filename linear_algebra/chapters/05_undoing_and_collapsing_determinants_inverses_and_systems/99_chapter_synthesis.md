## Chapter 5 Synthesis: Undoing and Collapsing: Determinants, Inverses, and Systems

This chapter has one story told six ways. A matrix moves space around. Either the move keeps all information (the box keeps its area, the columns stay independent, nothing is lost) or it **collapses** something (the area goes to zero, a null vector appears, and different inputs share an output). Determinants, inverses, elimination, null space, column space, and rank are different ways of asking *which of those two cases are we in?*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Matrix A moves space<br/>(columns = where basis arrows land)"] --> B["Unit square becomes a parallelogram"]
    B --> C["det = signed area scale factor<br/>(3x3: volume scale factor)"]
    C --> D{"det = 0?"}
    D -->|"No: box has real area"| E["Columns independent<br/>Null space = only 0"]
    D -->|"Yes: box is flat"| F["Columns dependent<br/>A nonzero null vector exists"]
    E --> G["n pivots, no free variables<br/>(Gaussian elimination)"]
    G --> H["Every b reachable<br/>Unique solution to Ax = b"]
    H --> I["Undo rule exists:<br/>inverse A^-1, with A^-1 A = I"]
    F --> J["Fewer than n pivots,<br/>free variables appear"]
    J --> K["rank + nullity = number of columns<br/>Column space is smaller than whole space"]
    K --> L["Ax = b: solvable only if b is in the column space.<br/>If solvable, particular solution + null space (infinitely many)"]
    L --> M["Different inputs share an output,<br/>so no inverse"]
    N["Elimination: row operations<br/>never change the solution set"] -.->|"the tool used to find pivots, free variables, inverses of big matrices"| G
    N -.-> J
```

### Side-by-Side Discrimination Table

| Question you are facing | Tool A | Tool B | How to choose | Failure mode |
| --- | --- | --- | --- | --- |
| **"Is this motion reversible?"** | Determinant: $\det\neq0$? | Pivot count: are there $n$ pivots? | $2\times2$ or a visibly structured $3\times3$: use the determinant. Large or messy matrix: eliminate and count pivots. | Concluding "negative determinant means not invertible." A negative sign is only a flip; **only zero** blocks the undo. |
| **"Find $A^{-1}$"** | Swap-negate-divide formula | Gaussian elimination on $[A\mid I]$ | The formula works for **$2\times2$ only**. Anything larger needs elimination. | Taking the reciprocal of each entry, or using the $2\times2$ recipe on a $3\times3$. Always check that $A^{-1}A=I$. |
| **"Solve $Ax=b$"** | Multiply by $A^{-1}$ | Row-reduce the augmented matrix $[A\mid b]$ | If $A^{-1}$ is already known, multiply. Otherwise eliminate, which also handles non-square or singular $A$. | Using $A^{-1}$ when $\det A=0$ (it does not exist). Forgetting to apply operations to the right-hand side. |
| **"What does $A$ reach?" vs. "What does $A$ crush?"** | Column space (outputs $Av$) | Null space (inputs with $Av=\mathbf0$) | Reachability of $b$ is a column-space question. Uniqueness of solutions is a null-space question. | Mixing up where vectors live: a null vector is an *input*, so $(1,2)$ is not a null vector just because $A(1,2)$ looks interesting. |
| **"How many solutions?"** | Contradiction row ($0=\text{nonzero}$) | Free variables (pivot-less columns) | Check for a contradiction **first**. If none, count free variables: none means unique, some means infinitely many. | Treating $0=0$ as "no solution", or treating the column right of the bar as a free variable. |
| **"Compute a $3\times3$ determinant"** | Spot a shortcut (dependent column, triangular shape) | Cofactor expansion down the column with the most zeros | Look for shortcuts first. Otherwise expand along the zero-richest column. | Forgetting the checkerboard of position signs, or assuming $\det(2A)=2\det A$ (for $3\times3$ it scales by $2^3$). |
| **"Combine matrices"** | $\det(AB)$: determinants multiply, since scalings compose | $\det(A+B)$: no rule | Composing motions multiplies the scale factors; adding matrices does not combine areas. | Assuming $\det(A+B)=\det A+\det B$. |

### Interleaved Practice Set

> [!question] **Problem 1: Sketch, sign, solve**  
> Let $A=\begin{pmatrix}2&1\quad 4&2\end{pmatrix}$ and $b=\begin{pmatrix}3\quad 6\end{pmatrix}$.  
> (a) Without computing, sketch the columns. What do you expect the determinant to be?  
> (b) Confirm by computing it.  
> (c) Does $Ax=b$ have a solution? If so, how many?  
> (d) Your friend says "$\det A=0$, so $Ax=b$ has no solution." What is wrong with that?

> [!check]- Answer & Why  
> (a) The second column $(1,2)$ is half of the first column $(2,4)$, so both columns lie on one line. The box is flat, so expect $\det=0$.  
> (b) $\det A=2\cdot2-1\cdot4=0$. ✓  
> (c) Row-reduce $[A\mid b]$: $R_2\to R_2-2R_1$ gives $\begin{pmatrix}2&1&\mid&3\quad 0&0&\mid&0\end{pmatrix}$. The bottom row is $0=0$, harmless, so there is no contradiction. There is one pivot and one free variable, so there are **infinitely many** solutions: $2x_1+x_2=3$. Here $b=(3,6)$ is a multiple of the column $(2,4)$, so it lies in the column space.  
> (d) Zero determinant means there is no *guarantee* of a solution, not that none exists. Solutions exist exactly when $b$ is in the column space, and then there are infinitely many. If $b$ had been, say, $(3,7)$, the bottom row would read $0=1$ and there would be no solution.

> [!question] **Problem 2: Count the pieces**  
> A $3\times4$ matrix $A$ row-reduces to a form with **2 pivots**.  
> (a) What are its rank and nullity?  
> (b) Is $Ax=b$ solvable for every $b$ in $\mathbb R^3$?  
> (c) If $Ax=b$ is solvable for some $b$, can the solution be unique?  
> (d) Which matrix columns should you use as a basis for the column space: the original pivot columns or the reduced ones?

> [!check]- Answer & Why  
> (a) Rank = number of pivots = 2. Nullity = number of free variables = $4-2=2$. This matches rank + nullity = number of columns = 4.  
> (b) No. The column space has dimension 2 but $\mathbb R^3$ has dimension 3, so some $b$ are unreachable. There is a zero row in the reduced form, which puts a condition on $b$.  
> (c) No. With 2 free variables, any solution can be shifted by any null vector (a 2-dimensional family), so solutions come in infinite families.  
> (d) The **original** pivot columns. Row operations keep the null space but change the column space, so the reduced columns do not describe what $A$ can actually reach.

> [!question] **Problem 3: Undo it, or explain why you can't**  
> (a) Find $B^{-1}$ for $B=\begin{pmatrix}3&1\quad 5&2\end{pmatrix}$ and verify it.  
> (b) Use $B^{-1}$ to solve $Bx=\begin{pmatrix}1\quad 3\end{pmatrix}$.  
> (c) The matrix $C=\begin{pmatrix}1&2\quad 3&6\end{pmatrix}$ sends both $(2,0)$ and $(0,1)$ to the same output. Show this, and explain what it means for $C^{-1}$.

> [!check]- Answer & Why  
> (a) $\det B=3\cdot2-1\cdot5=1$. Swap the diagonal, negate the off-diagonal, divide by 1: $B^{-1}=\begin{pmatrix}2&-1\quad -5&3\end{pmatrix}$. Check: $B^{-1}B=\begin{pmatrix}2\cdot3-1\cdot5 & 2\cdot1-1\cdot2\quad  -5\cdot3+3\cdot5 & -5\cdot1+3\cdot2\end{pmatrix}=\begin{pmatrix}1&0\quad 0&1\end{pmatrix}$ ✓  
> (b) $x=B^{-1}\begin{pmatrix}1\quad 3\end{pmatrix}=\begin{pmatrix}2-3\quad -5+9\end{pmatrix}=\begin{pmatrix}-1\quad 4\end{pmatrix}$. Check in the original: $3(-1)+1(4)=1$ ✓ and $5(-1)+2(4)=3$ ✓.  
> (c) $C(2,0)=(2,6)$ and $C(0,1)=(2,6)$. Same output from different inputs, so no rule can recover which input was used. Consistent with $\det C=1\cdot6-2\cdot3=0$: the transformation collapses the plane onto a line, so $C^{-1}$ does not exist.

> [!question] **Problem 4: Volume, flips, and scaling**  
> Let $M$ be a $3\times3$ matrix with $\det M=-4$.  
> (a) What does $M$ do to volumes, and what does the sign tell you?  
> (b) What is $\det$ of the matrix you get by swapping two columns of $M$?  
> (c) A classmate says "$\det(2M)=-8$." Do you agree?  
> (d) Does $M$ have an inverse? How many pivots does it have, and what is its null space?

> [!check]- Answer & Why  
> (a) Volumes are scaled by $|{-4}|=4$. The negative sign means space is mirrored (orientation flipped), but nothing is flattened.  
> (b) Swapping two columns flips the sign: $\det=+4$.  
> (c) No. Doubling a $3\times3$ matrix doubles all three columns, scaling volume by $2\times2\times2=8$, so $\det(2M)=8\cdot(-4)=-32$. The classmate applied the rule "multiply the determinant by 2", which is wrong.  
> (d) Yes. A nonzero determinant (negative is fine) means $M$ is invertible, so it has 3 pivots, no free variables, and null space $=\{\mathbf 0\}$. Every $b$ is reachable and solutions are unique.

### Novel Transfer Challenge

> [!question] **The Mixing Station**  
> A lab has three stock solutions. Each liter of Stock 1, Stock 2, and Stock 3 contains the following amounts (in grams) of ingredients X, Y, Z:
>
|  | Stock 1 | Stock 2 | Stock 3 |
| --- | --- | --- | --- |
| X | 1 | 2 | 3 |
| Y | 0 | 1 | 1 |
| Z | 2 | 1 | $k$ |
>
> A chemist mixes $s_1,s_2,s_3$ liters to hit a target recipe $b=(x,y,z)$ grams, so the mixing is $Ax=b$ with the columns above.
>
> (a) For which value(s) of $k$ is the mixing process **not** guaranteed to hit every target recipe?  
> (b) For that $k$, the chemist wants the target $b=(3,1,4)$. Is it reachable? If so, describe all the ways to make it.  
> (c) For a *different* $k$ (say $k=0$), explain without further computation why every recipe is reachable by exactly one mixture, and what the "undo rule" represents physically.  
> (d) The chemist adds a fourth stock so the table becomes $3\times4$. Can the equivalence list ("unique solutions, every $b$ reachable, ...") still hold? Why or why not?

> [!check]- Answer & Why  
> **(a)** Guarantees fail exactly when $\det A=0$. Expand down column 1 (entries $1,0,2$; the zero helps):  
> $\det A = 1\cdot\det\begin{pmatrix}1&1\quad 1&k\end{pmatrix} - 0 + 2\cdot\det\begin{pmatrix}2&3\quad 1&1\end{pmatrix}$  
> $=(k-1)+2(2-3)=k-1-2=k-3$.  
> So $\det A=0$ exactly when $k=3$. For $k=3$, Stock 3 $=(3,1,3)$ is Stock 1 $+$ Stock 2 $=(1,0,2)+(2,1,1)=(3,1,3)$. ✓ The third column is built from the others: the columns are dependent, the box is flat.
>
> **(b)** With $k=3$, reachable targets are exactly the combinations of Stocks 1 and 2 (the column space, a plane). Is $(3,1,4)$ in it? Solve $s_1(1,0,2)+s_2(2,1,1)=(3,1,4)$: the Y row gives $s_2=1$; the X row gives $s_1+2=3$, so $s_1=1$; the Z row gives $2+1=3\neq4$. **Contradiction**, so $(3,1,4)$ is **not reachable**.  
> (If the target were reachable, e.g. $(3,1,3)$, the answer would be one particular mixture plus any multiple of the null vector $(1,1,-1)$, which says "1 L of Stock 1 plus 1 L of Stock 2 minus 1 L of Stock 3 gives nothing". Infinitely many mixtures would work, though negative amounts would be physically impossible.)
>
> **(c)** For $k=0$, $\det A=-3\neq0$ (negative is fine: orientation flipped, nothing lost). Nonzero determinant means independent columns, 3 pivots, no free variables, a pivot in every row, so no condition on $b$: every recipe is reachable, and since the null space is $\{\mathbf 0\}$, any two mixtures giving the same recipe would differ by a null vector, so there is exactly one. The inverse matrix $A^{-1}$ is the undo rule: feed it a desired recipe and it returns the unique volumes of each stock to pour. (Physical caveat: the answer might require negative liters, which the math allows but the lab cannot.)
>
> **(d)** No. The equivalence list needs a **square** matrix. A $3\times4$ matrix has at most 3 pivots, so there is at least 1 free variable (rank + nullity = 4). If it has 3 pivots, every $b$ is reachable, but solutions are never unique: there is always a null vector to add. Reachability and uniqueness cannot both hold, so "the list" breaks apart.
