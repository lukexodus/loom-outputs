## Chapter 3 Synthesis: Matrices as Motions of Space

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LIN["Linearity: T(u+v) = T(u) + T(v) and T(cu) = cT(u)"]
    LIN --> ORI["Origin pinned; grid lines straight, parallel, evenly spaced"]
    LIN --> SPLIT["T(a·e1 + b·e2) = a·T(e1) + b·T(e2)"]
    SPLIT --> TWO["Two landing spots T(e1), T(e2) determine every output"]
    TWO --> COL["Matrix columns = landing spots: col 1 = T(e1), col 2 = T(e2)"]
    COL --> MV["Column view: Av = x·(col 1) + y·(col 2)"]
    MV --> ROW["Row view: component i = (row i) · v; same four products, regrouped"]
    COL --> SQ["Unit square becomes the parallelogram on the columns"]
    SQ --> GAL["Gallery: scale, shear, rotate, reflect, project"]
    GAL --> KEEP["Unit-length, perpendicular columns: lengths and angles kept (rotation, reflection)"]
    COL --> DEP["Dependent columns: whole plane lands on a line or a point"]
    GAL -->|projection| DEP
    COL --> ARITH["Sums and multiples: same shape, position by position"]
    ID["Identity I: columns e1, e2, so Iv = v"] --> SHIFT["(A - cI)v = Av - cv"]
    ARITH --> SHIFT
    TWO --> UNA["Unaided: words to predicted landing spots to matrix; two independent inputs fix it"]
    BAD["Slides, curved or uneven warps"] -.->|break linearity| NOMAT["No 2x2 matrix exists"]
```

### Side-by-Side Discrimination Table

| Confusable pair | It's **A** when... | It's **B** when... | Fast test | Typical failure |
| --- | --- | --- | --- | --- |
| **Linear** vs. **"looks tidy but isn't"** (slides, $(x^2, y)$) | The origin stays put *and* the grid stays evenly spaced | The origin moves, or the spacing stretches unevenly | Check $T(\vec 0)$ first, then check whether $T(2\vec v) = 2T(\vec v)$ | Calling a slide linear because grid lines stay straight and parallel |
| **Column view** vs. **row shortcut** for $A\vec v$ | You want to *see* the motion: combine the landing arrows | You want *numbers* fast: each output component is a row dotted with $\vec v$ | Both must give the same answer, since they add the same four products | Treating a row as a landing arrow (rows give components, columns give arrows) |
| **Rotation** vs. **reflection** | Column 2 is column 1 turned a quarter-turn counterclockwise: $(p,q) \to (-q,p)$ | Column 2 is $(q,-p)$, the opposite quarter-turn, giving a mirror twin | Both keep lengths, so check the column-2 pattern, or look for a whole line of vectors that stays fixed (reflection) | "Unit-length, perpendicular columns, so it must be a rotation" |
| **Shear** vs. **scaling** | One axis stays fixed while the other slides sideways in proportion: $\begin{bmatrix}1&k\quad 0&1\end{bmatrix}$ | Each axis is stretched along itself: $\begin{bmatrix}s&0\quad 0&t\end{bmatrix}$ | Off-diagonal entry nonzero means shear; only diagonal entries means scaling | Calling any slanted picture a rotation |
| **Projection** vs. **invertible motion** | The columns are dependent, so the plane flattens onto a line | The columns are independent, so the image is the whole plane | Is one column a multiple of the other (or zero)? | Expecting to recover the original vector from its shadow |
| **$A - cI$** vs. **"subtract $c$ everywhere"** | Subtract $c$ from the **diagonal only** | Never correct for $A - cI$ | Test one vector: does $(A-cI)\vec v$ equal $A\vec v - c\vec v$? | Writing $A\vec v - c$ instead of $A\vec v - c\vec v$ |
| **Identity $I$** vs. **all-ones matrix** | 1s on the diagonal, 0s elsewhere, so every vector stays put | All entries 1, which squashes the plane onto the line $y=x$ | Apply it to $\mathbf e_1$: $I$ returns $(1,0)$, all-ones returns $(1,1)$ | Reading "identity" as "all ones" |
| **Enough data** vs. **not enough** to pin a matrix | Two inputs not on the same line through the origin | Only one input, or two inputs on the same line | Is one input a multiple of the other? | Concluding a unique matrix from a single match |

### Interleaved Practice Set

> [!question] Problem 1: Build it, compute it twice, then shift it  
> A linear transformation $T$ sends $\mathbf e_1 \mapsto (2, 1)$ and $\mathbf e_2 \mapsto (-1, 3)$.  
> (a) Write its matrix $A$.  
> (b) Compute $T(3, -2)$ with the column view, then check it with the row shortcut.  
> (c) Build $A - 2I$ and verify $(A - 2I)\vec v = A\vec v - 2\vec v$ for $\vec v = (3,-2)$.

> [!check]- Answer & Why  
> **(a)** The columns are the landing spots, so
>
> $$
> A = \begin{bmatrix} 2 & -1 \\ 1 & 3 \end{bmatrix}.
> $$
>
> **(b)** Column view: $3\begin{bmatrix}2\quad 1\end{bmatrix} + (-2)\begin{bmatrix}-1\quad 3\end{bmatrix} = \begin{bmatrix}6\quad 3\end{bmatrix} + \begin{bmatrix}2\quad -6\end{bmatrix} = \begin{bmatrix}8\quad -3\end{bmatrix}$.  
> Row shortcut: $(2,-1)\cdot(3,-2) = 6 + 2 = 8$ and $(1,3)\cdot(3,-2) = 3 - 6 = -3$. The answers agree, as they must, because both methods add the same four products.  
> **(c)** $2I$ has 2s on the diagonal only, so $A - 2I = \begin{bmatrix} 0 & -1 \quad  1 & 1 \end{bmatrix}$. Then $(A-2I)\vec v = (0 + 2,\ 3 - 2) = (2, 1)$. Separately, $A\vec v - 2\vec v = (8,-3) - (6,-4) = (2,1)$. ✓  
> **Why it matters:** this problem uses Unit 2 (columns and two computation methods) and Unit 4 (identity and $A - cI$), and the final check is the "test it on one vector" habit from Unit 4.

> [!question] Problem 2: "That's a shear, right?"  
> A classmate says the rule $S(x, y) = (x + 1,\ y)$ is a shear, because grid lines stay straight and parallel.  
> (a) Is $S$ linear? Give the fastest reason.  
> (b) Write the matrix for a real horizontal shear that sends $\mathbf e_2$ to $(1,1)$, and find where the unit square's four corners land.  
> (c) Use your matrix to find where $(2, 3)$ lands.

> [!check]- Answer & Why  
> **(a)** No. $S(0,0) = (1,0)$, so the origin moves. A slide also fails the sum rule, because the $+1$ gets counted twice: $S(\vec u + \vec v)$ adds 1 once, while $S(\vec u) + S(\vec v)$ adds it twice. Straight, parallel grid lines are a *consequence* of linearity, not the definition of it, and a slide has no $2\times 2$ matrix.  
> **(b)** $\mathbf e_1$ stays put and $\mathbf e_2 \mapsto (1,1)$, so $A = \begin{bmatrix} 1 & 1 \quad  0 & 1 \end{bmatrix}$. The corners land at $(0,0) \to (0,0)$, $(1,0) \to (1,0)$, $(0,1) \to (1,1)$, and $(1,1) \to$ column 1 + column 2 $= (2,1)$. The unit square becomes a slanted parallelogram with the same base and height.  
> **(c)** $2(1,0) + 3(1,1) = (5, 3)$. Row check: $(1,1)\cdot(2,3) = 5$ and $(0,1)\cdot(2,3) = 3$. ✓  
> **Why it matters:** this problem uses Unit 1 (linearity test), Unit 3 (shear and the unit-square probe), and Unit 2 (computation).

> [!question] Problem 3: Two length-keepers, added  
> Let $M = \begin{bmatrix} 0 & 1 \quad  1 & 0 \end{bmatrix}$ and let $R$ be the 90° counterclockwise rotation.  
> (a) A student says $M$ is a rotation because its columns have length 1 and are perpendicular. Is it? Decide using a test vector.  
> (b) Compute $M + R$. Does the sum keep lengths? What does it do to the plane?

> [!check]- Answer & Why  
> **(a)** No. $M$ is the reflection across the line $y = x$. Use the test vector $(1,1)$: $M(1,1) = (1,1)$, so it stays fixed. A 90° rotation moves every nonzero vector, and indeed $R(1,1) = (-1,1)$. You can also use the column pattern: column 1 is $(p,q) = (0,1)$, and column 2 is $(1,0) = (q,-p)$, which is the mirror pattern, not the rotation pattern $(-q,p) = (-1,0)$. Both rotations and reflections keep lengths, so keeping lengths alone does not tell you which one you have.  
> **(b)** $R = \begin{bmatrix} 0 & -1 \quad  1 & 0 \end{bmatrix}$, and adding position by position gives
>
> $$
> M + R = \begin{bmatrix} 0 & 0 \\ 2 & 0 \end{bmatrix}.
> $$
>
> The columns are $(0,2)$ and $(0,0)$, which are dependent, so the whole plane collapses onto the $y$-axis. It does not keep lengths: $\mathbf e_2$ (length 1) lands at length 0.  
> **Why it matters:** this problem uses Unit 3 (gallery, length-keeping boundary), Unit 4 (matrix sums), and Units 1–2 (dependent columns mean the image is a line). Adding two length-keeping motions does not give a length-keeping motion.

> [!question] Problem 4: Is one clue enough?  
> A linear transformation $T$ sends $(1,1) \mapsto (2,2)$. A friend concludes $A = 2I$.  
> (a) Give two *other* matrices consistent with this single clue.  
> (b) You learn one more fact: $T(1,-1) = (0,0)$. Find $A$ exactly, and describe what it does to the plane.

> [!check]- Answer & Why  
> **(a)** Any matrix whose columns add to $(2,2)$ works, because $A(1,1) = \text{col 1} + \text{col 2}$. For example, $\begin{bmatrix} 0 & 2 \quad  2 & 0 \end{bmatrix}$ or $\begin{bmatrix} 1 & 1 \quad  1 & 1 \end{bmatrix}$. One input leaves part of the matrix undetermined.  
> **(b)** The inputs $(1,1)$ and $(1,-1)$ are not on the same line through the origin, so they fix the matrix. Use linearity to recover the basis landings:  
> $\mathbf e_1 = \tfrac12(1,1) + \tfrac12(1,-1)$, so $T(\mathbf e_1) = \tfrac12(2,2) + \tfrac12(0,0) = (1,1)$.  
> $\mathbf e_2 = \tfrac12(1,1) - \tfrac12(1,-1)$, so $T(\mathbf e_2) = \tfrac12(2,2) - \tfrac12(0,0) = (1,1)$.
>
> $$
> A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}.
> $$
>
> This is the all-ones matrix, not $I$. Its columns are equal, so the plane flattens onto the line $y = x$. Check: $A(1,-1) = (1,1) - (1,1) = (0,0)$. ✓  
> **Why it matters:** this problem uses Unit 5 (when the data fixes a matrix), Unit 1 (linearity to split vectors), Unit 4 (identity vs. all-ones), and Unit 3 (flattening motions).

### Novel Transfer Challenge

> [!question] The animator's "motion arrows" panel  
> An animation app has a panel that, for any motion $A$, draws an arrow at each point $\vec v$ from $\vec v$ to where it lands. The arrow is the displacement $\vec d(\vec v) = A\vec v - \vec v$.  
> (a) Explain why the displacement rule $\vec d$ is itself linear, and write its matrix in terms of $A$.  
> (b) The app's "italic" effect pushes each point right by half its height: $(x, y) \mapsto (x + \tfrac12 y,\ y)$. Find $A$, the displacement matrix, and the set of points whose arrow has length zero. Which direction do all the arrows point?  
> (c) For the 90° counterclockwise rotation, find the displacement matrix and the arrows at $\mathbf e_1$ and $\mathbf e_2$. Does any nonzero point have a zero arrow?  
> (d) A user asks for a "slide everything right by 3" effect in the same panel, with its own displacement matrix. Explain why that request cannot be met.

> [!check]- Answer & Why  
> **(a)** From Unit 4, $A\vec v - \vec v = A\vec v - 1\cdot\vec v = (A - I)\vec v$. So $\vec d$ is multiplication by the matrix $A - I$, and every matrix rule is linear. In plain terms, the arrow at a sum is the sum of the arrows, and doubling a point doubles its arrow.  
> **(b)** $\mathbf e_1 \mapsto (1,0)$ and $\mathbf e_2 \mapsto (\tfrac12, 1)$, so $A = \begin{bmatrix} 1 & \tfrac12 \quad  0 & 1 \end{bmatrix}$, a shear. Then
>
> $$
> A - I = \begin{bmatrix} 0 & \tfrac12 \\ 0 & 0 \end{bmatrix}, \qquad \vec d(x,y) = (\tfrac12 y,\ 0).
> $$
>
> The arrow is zero exactly when $y = 0$, so every point on the $x$-axis stays put. The columns of $A - I$ are $(0,0)$ and $(\tfrac12, 0)$, which are dependent, so every arrow lies along the $x$-axis: all arrows are horizontal, longer the higher the point sits, and they point left below the axis.  
> **(c)** $R = \begin{bmatrix} 0 & -1 \quad  1 & 0 \end{bmatrix}$, so $R - I = \begin{bmatrix} -1 & -1 \quad  1 & -1 \end{bmatrix}$. The arrow at $\mathbf e_1$ is column 1, $(-1, 1)$, which matches $(0,1) - (1,0)$. The arrow at $\mathbf e_2$ is column 2, $(-1,-1)$, which matches $(-1,0) - (0,1)$. These two columns are independent, so the only vector with a zero arrow is $\vec 0$. This fits the picture: a rotation moves every point except the center.  
> **(d)** A slide's displacement is $(3,0)$ at *every* point, including the origin. But any matrix sends $\vec 0$ to $\vec 0$, so a displacement matrix must give the origin a zero arrow. The slide itself moves the origin, so it fails linearity (Unit 1) and has no $2\times2$ matrix (Unit 5 boundary). The panel would have to handle slides with a separate "add a constant" mechanism.  
> **Synthesis used:** linearity and the origin test (Unit 1), columns as landing spots and the column view (Unit 2), shear and rotation from the gallery (Unit 3), $A - cI$ with $c = 1$ (Unit 4), and building a matrix from a verbal description (Unit 5). Dependent vs. independent columns explains why the shear's arrows share one direction while the rotation's do not.
