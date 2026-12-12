## Matrix Powers and Long-Run Behavior

### Advance Organizer

**Where we are:** Chapter 7, Eigen-Decomposition, unit 3 of 4. So far you can find eigenvectors and eigenvalues, and you can rewrite a matrix as $A = PDP^{-1}$.

**Refresher (ch07.it02):** If $A$ has enough independent eigenvectors, then $P$ holds them as columns, $D$ is diagonal with the matching eigenvalues, and $A = PDP^{-1}$. This unit assumes $A$ is diagonalizable, and $n$ is a whole number.

**The problem this unit solves:** Many situations apply the same transformation again and again, and $A^n$ means exactly that: $A$ applied $n$ times. Multiplying $A$ by itself 50 times by hand is hopeless, and it hides the answer to the real question: *what does the vector look like after a very long time?* Eigen-decomposition gives both a shortcut and a prediction.

**New ideas (four):**

- the formula $A^n = PD^nP^{-1}$
- the **dominant eigenvalue**: the eigenvalue with the largest absolute value
- **growth and decay**: whether vectors get longer or shorter over time
- the **steady direction**: the line a vector settles onto, even while its length keeps changing

> [!question] Entry Prediction  
> Suppose a matrix $A$ has two special vectors: $A\mathbf{u} = 5\mathbf{u}$ and $A\mathbf{w} = 2\mathbf{w}$. You start with $\mathbf{x} = \mathbf{u} + \mathbf{w}$, so the two pieces begin at equal weight. After applying $A$ ten times, how do the sizes of the $\mathbf{u}$-piece and the $\mathbf{w}$-piece compare? Commit to a rough ratio before opening the answer.

> [!check]- Answer & Why  
> Each application multiplies the $\mathbf{u}$-piece by 5 and the $\mathbf{w}$-piece by 2, so after ten steps the pieces are $5^{10}\mathbf{u} = 9{,}765{,}625\,\mathbf{u}$ and $2^{10}\mathbf{w} = 1{,}024\,\mathbf{w}$. The $\mathbf{u}$-piece is about 9,500 times larger. The ratio is $(5/2)^{10}$, because repeated multiplication compounds. The starting equal weights are almost forgotten, and the result points almost exactly along $\mathbf{u}$. The rest of the unit makes this precise.

### Concrete-to-Abstract Model

**Concrete case.** Take

$$
A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}.
$$

Its eigen-data (found with the blank-page workflow from earlier units):

- $\lambda_1 = 5$ with eigenvector $\mathbf{v}_1 = (1,1)$
- $\lambda_2 = 2$ with eigenvector $\mathbf{v}_2 = (1,-2)$

Check: the trace is $4+3 = 7 = 5+2$ and the determinant is $12-2 = 10 = 5\cdot 2$. Start at $\mathbf{x}_0 = (1,0)$ and apply $A$ over and over, with $\mathbf{x}_n = A^n\mathbf{x}_0$:

| $n$ | $\mathbf{x}_n$ | $y/x$ | $x_n / x_{n-1}$ |
| --- | --- | --- | --- |
| 0 | $(1,0)$ | 0 | — |
| 1 | $(4,2)$ | 0.50 | 4.00 |
| 2 | $(18,14)$ | 0.78 | 4.50 |
| 3 | $(86,78)$ | 0.91 | 4.78 |
| 4 | $(422,406)$ | 0.96 | 4.91 |

Two patterns stand out. The ratio $y/x$ climbs toward 1, so the arrow is turning toward the line $y = x$, which is the line through $\mathbf{v}_1$. The growth factor per step climbs toward 5, which is $\lambda_1$.

**Representational view.** Here only the *direction* of each $\mathbf{x}_n$ is drawn, as a unit-length arrow from the origin:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 230" width="300" height="230" role="img" aria-label="Direction of A to the n times x0 settling onto the eigenvector line y equals x (svg_diagram)">  
 <title>Direction of Aⁿx₀ settling onto the eigenvector line (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="1.5">  
 <line x1="40" y1="200" x2="240" y2="200" />  
 <line x1="40" y1="200" x2="40" y2="30" />  
 <line x1="40" y1="200" x2="174" y2="66" stroke-dasharray="5 4" />  
 <line x1="40" y1="200" x2="190" y2="200" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="174" y2="133" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="158" y2="108" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="151" y2="99" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="148" y2="96" stroke-width="2.5" />  
 </g>  
 <g fill="currentColor" font-size="11" font-family="sans-serif">  
 <text x="194" y="216">n=0, along (1,0)</text>  
 <text x="180" y="138">n=1</text>  
 <text x="164" y="116">n=2</text>  
 <text x="176" y="62">dashed: line through (1,1)</text>  
 <text x="156" y="88">n=3, n=4 …</text>  
 </g>  
</svg>

Each arrow lands closer to the dashed eigenvector line than the one before. That line is the **steady direction**.

### Deriving the Shortcut

Start from $A = PDP^{-1}$. Square it using associativity, so the middle factors can be grouped:

$$
A^2 = (PDP^{-1})(PDP^{-1}) = PD\,(P^{-1}P)\,DP^{-1} = PD\,I\,DP^{-1} = PD^2P^{-1}.
$$

The inner $P^{-1}P$ cancels to the identity because $P^{-1}$ undoes $P$. Multiplying by one more $A$ cancels the same way, and so on:

$$
\boxed{A^n = PD^nP^{-1}}
$$

Only one $P$ and one $P^{-1}$ survive, at the two ends. The rest of the work is $D^n$. Multiplying two diagonal matrices just multiplies matching diagonal entries, because every off-diagonal term is zero. So

$$
D = \begin{bmatrix}\lambda_1 & 0\\ 0 & \lambda_2\end{bmatrix} \implies D^n = \begin{bmatrix}\lambda_1^n & 0\\ 0 & \lambda_2^n\end{bmatrix}.
$$

The same idea reads as a pipeline that translates, scales, and translates back:

```mermaid
graph LR
  X["x in standard coordinates"] -->|"P⁻¹ translates"| C["c = coordinates along eigenvectors"]
  C -->|"Dⁿ scales coordinate i by λᵢⁿ"| S["Dⁿc"]
  S -->|"P translates back"| Y["Aⁿx"]
```

**The invariant.** In eigenvector coordinates, each coordinate evolves on its own: coordinate $i$ is multiplied by $\lambda_i$ at every step. Writing $\mathbf{x}_0 = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$ gives

$$
A^n\mathbf{x}_0 = c_1\lambda_1^n\mathbf{v}_1 + c_2\lambda_2^n\mathbf{v}_2 = \lambda_1^n\Big[c_1\mathbf{v}_1 + c_2\Big(\tfrac{\lambda_2}{\lambda_1}\Big)^n\mathbf{v}_2\Big].
$$

If $|\lambda_1| > |\lambda_2|$, then $|\lambda_2/\lambda_1| < 1$, so $(\lambda_2/\lambda_1)^n$ shrinks to 0. Only the $\mathbf{v}_1$ piece is left in the bracket. That is why $\lambda_1$ is called **dominant**.

### Worked → Faded Practice + Misconception Repair

**Worked example: find $A^n$ for $A = \begin{bmatrix}4&1\quad 2&3\end{bmatrix}$.**

*Step 1: assemble $P$ and $D$.* Eigenvectors become columns, and eigenvalues go on the diagonal in the same order:

$$
P = \begin{bmatrix}1&1\\1&-2\end{bmatrix},\quad D = \begin{bmatrix}5&0\\0&2\end{bmatrix}.
$$

*Step 2: find $P^{-1}$.* The determinant of $P$ is $(1)(-2)-(1)(1) = -3$. Use the 2×2 inverse formula (swap the diagonal, negate the off-diagonal, divide by the determinant):

$$
P^{-1} = \tfrac{1}{3}\begin{bmatrix}2&1\\1&-1\end{bmatrix}.
$$

Check: row 1 of $P$ times column 1 of $P^{-1}$ gives $\tfrac13(2+1) = 1$, and row 1 times column 2 gives $\tfrac13(1-1) = 0$. ✓

*Step 3: compute $PD^n$.* Multiplying by a diagonal matrix on the right scales the *columns* of $P$: column 1 by $5^n$ and column 2 by $2^n$:

$$
PD^n = \begin{bmatrix}5^n & 2^n\\ 5^n & -2\cdot 2^n\end{bmatrix}.
$$

*Step 4: multiply by $P^{-1}$* using the row-by-column rule:

$$
A^n = \tfrac13\begin{bmatrix}2\cdot5^n + 2^n & 5^n - 2^n\\ 2\cdot 5^n - 2\cdot 2^n & 5^n + 2\cdot 2^n\end{bmatrix}.
$$

*Step 5: check by substitution.* At $n=1$ the formula gives $\tfrac13\begin{bmatrix}12&3\quad 6&9\end{bmatrix} = \begin{bmatrix}4&1\quad 2&3\end{bmatrix} = A$ ✓. At $n=0$ it gives $\tfrac13\begin{bmatrix}3&0\quad 0&3\end{bmatrix} = I$ ✓, as every matrix to the zero power should. At $n=2$ it gives $\begin{bmatrix}18&7\quad 14&11\end{bmatrix}$, which matches direct multiplication $A\cdot A$ ✓.

*Step 6: read off the long run.* For large $n$, $5^n$ dwarfs $2^n$, so $A^n \approx \tfrac{5^n}{3}\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$. Every column is a multiple of... wait, check the shape: column 1 is $(2,2)$ and column 2 is $(1,1)$, both multiples of $(1,1)$. So every starting vector is sent to the line through $(1,1)$ and stretched by about 5 per step, matching the table above.

**Faded example.** Now you do the later steps. Take $M = \begin{bmatrix}3&2\quad 1&2\end{bmatrix}$. Steps 1 and 2 are done for you: the eigenpairs are $\lambda_1 = 4$ with $(2,1)$ and $\lambda_2 = 1$ with $(1,-1)$, so

$$
P = \begin{bmatrix}2&1\\1&-1\end{bmatrix},\quad D = \begin{bmatrix}4&0\\0&1\end{bmatrix},\quad P^{-1} = \tfrac13\begin{bmatrix}1&1\\1&-2\end{bmatrix}.
$$

> [!question]  
> (a) Compute $M^2 = PD^2P^{-1}$. (b) Verify it by multiplying $M\cdot M$ directly. (c) Name the dominant eigenvalue and the steady direction.

> [!check]- Answer & Why  
> (a) $D^2 = \begin{bmatrix}16&0\quad 0&1\end{bmatrix}$, so $PD^2 = \begin{bmatrix}32&1\quad 16&-1\end{bmatrix}$. Multiplying by $P^{-1}$ gives $\tfrac13\begin{bmatrix}33&30\quad 15&18\end{bmatrix} = \begin{bmatrix}11&10\quad 5&6\end{bmatrix}$. (b) Directly, $M\cdot M = \begin{bmatrix}9+2 & 6+4\quad  3+2 & 2+4\end{bmatrix} = \begin{bmatrix}11&10\quad 5&6\end{bmatrix}$ ✓. The two routes agree, which confirms $P$, $D$, and $P^{-1}$ are correct. (c) The dominant eigenvalue is 4, since $|4| > |1|$. The steady direction is the line through $(2,1)$. Vectors grow by roughly 4 per step. The eigenvalue 1 does not decay, but its piece stays at constant size while the other piece grows by 4 each step, so its share still vanishes.

**Misconception repair: "$A^n$ means raise every entry to the $n$th power."**

For $A$ above, that rule gives $\begin{bmatrix}4^2&1^2\quad 2^2&3^2\end{bmatrix} = \begin{bmatrix}16&1\quad 4&9\end{bmatrix}$. The true $A^2$ is $\begin{bmatrix}18&7\quad 14&11\end{bmatrix}$. Every entry is different, so that is a counterexample.

The cause is the row-by-column rule. Each entry of $A^2$ is a *sum of products* of different entries, such as $4\cdot 4 + 1\cdot 2 = 18$. Squaring entries alone drops the cross term $1\cdot2$. This is the same trap as $(a+b)^2 \neq a^2 + b^2$, where the missing piece is $2ab$ (ch00.it02). The entry-wise rule is correct for exactly one kind of matrix: a **diagonal** one, because there every cross term is zero. That is why $D^n$ is easy, and why we move to eigen-coordinates to get there.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In the concrete case, the $\mathbf{v}_2 = (1,-2)$ piece of $A^n\mathbf{x}_0$ also grows, since $2^n$ increases. Explain in two or three sentences why the direction of $A^n\mathbf{x}_0$ still settles onto the line through $(1,1)$.

> [!check]- Answer & Why  
> Direction depends on the *share* each piece has, not on whether a piece grows. The $\mathbf{v}_1$ piece grows like $5^n$ and the $\mathbf{v}_2$ piece like $2^n$. Their size ratio is $(2/5)^n$, which shrinks toward 0. The second piece keeps growing but is eventually negligible next to the first, so the sum points along $\mathbf{v}_1$.

> [!question]  
> **Novel application (decay).** Let $K = \begin{bmatrix}3/4 & -1/4\quad  1/2 & 0\end{bmatrix}$ and $\mathbf{x}_0 = (1,0)$. (a) Find the eigenvalues and an eigenvector for each. (b) Predict the long-run behavior: growth or decay, and the steady direction. (c) Use $\mathbf{x}_0 = 2\mathbf{v}_1 - \mathbf{v}_2$ to compute $K^3\mathbf{x}_0$ by the eigen-formula, then confirm by multiplying by $K$ three times.

> [!check]- Answer & Why  
> (a) The characteristic polynomial is $\lambda^2 - \tfrac34\lambda + \tfrac18 = 0$. The discriminant is $\tfrac{9}{16} - \tfrac12 = \tfrac1{16}$, so $\lambda = \tfrac{3/4 \pm 1/4}{2}$, giving $\lambda_1 = \tfrac12$ and $\lambda_2 = \tfrac14$. Null space of $K - \tfrac12 I$ gives $\mathbf{v}_1 = (1,1)$; null space of $K - \tfrac14 I$ gives $\mathbf{v}_2 = (1,2)$. (b) The dominant eigenvalue is $\tfrac12$, and $|\tfrac12| < 1$, so this is **decay**: vectors shrink toward the origin, about half as long each step. The steady direction is the line through $(1,1)$. (c) $K^3\mathbf{x}_0 = 2(\tfrac12)^3(1,1) - (\tfrac14)^3(1,2) = (\tfrac14,\tfrac14) - (\tfrac1{64},\tfrac2{64}) = (\tfrac{15}{64},\tfrac{14}{64})$. Repeated multiplication gives $(\tfrac34,\tfrac12) \to (\tfrac7{16},\tfrac6{16}) \to (\tfrac{15}{64},\tfrac{14}{64})$ ✓. The two ways agree, and the nearly equal components show the vector is already close to the line $y = x$.

> [!question]  
> **Boundary case.** A matrix has eigenvalues $-3$ and $2$. Which eigenvalue is dominant, and what happens to the vector at each step along the steady direction?

> [!check]- Answer & Why  
> Dominance uses absolute value, so $|-3| = 3 > 2$ makes $-3$ dominant. The vector grows by a factor of about 3 per step, but the negative sign flips it to the opposite side of the origin each step. It alternates sides while staying on the same line, so the line is the steady direction even though the arrow itself keeps reversing.

### Retention Anchors

**Core primitives**

- $A^n = PD^nP^{-1}$, where $D^n$ raises each diagonal entry (and only those) to the $n$th power.
- The dominant eigenvalue is the one with the largest absolute value.
- Steady direction: the line through the dominant eigenvector.
- Growth: $|\lambda_1| > 1$. Decay: $|\lambda_1| < 1$. Steady size: $|\lambda_1| = 1$.

**Causal edges**

- Inner $P^{-1}P$ pairs cancel to $I$, so the translators appear only once, at the ends.
- Each eigen-coordinate is multiplied by its own $\lambda_i$ per step, so the coordinates never interact.
- The ratio $(\lambda_2/\lambda_1)^n \to 0$ is why the dominant piece takes over the direction.
- Entry-wise powering fails because row-by-column products are sums, so they have cross terms.

**Boundary conditions**

- A tie in absolute value, such as $\lambda = 2$ and $\lambda = -2$, has no single dominant piece, so no single settling direction is guaranteed.
- If $\mathbf{x}_0$ has $c_1 = 0$ (no component along $\mathbf{v}_1$), the dominant piece is absent and the next eigenvalue takes over.
- A negative dominant eigenvalue flips the vector each step along the steady line.
- The shortcut requires $A$ to be diagonalizable, so that $P$ has an inverse.

**Next Steps:** In ch07.it04, the focus is how the choice of the basis matrix $P$ can make $P^{-1}$ much cheaper to obtain than the determinant-and-swap formula used here.
