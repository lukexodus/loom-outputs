## Diagonalization

### Advance Organizer

**Where this sits.** This is chapter 7 (Eigen-Decomposition), unit 2. You can already find eigenvalues and eigenvectors. This unit packs them into one equation that rewrites the matrix itself. Everything uses real numbers.

**What you are bringing:**

- **Change of Basis (ch07.it01):** a matrix $P$ whose columns form a basis turns coordinates in that basis into standard coordinates, and $P^{-1}$ translates back.
- **Finding Eigenvectors (ch06.it03):** for each root $\lambda$ of the characteristic polynomial, the eigenvectors are the nonzero vectors in the null space of $A-\lambda I$.
- **Missing and Repeated Eigen-Directions (ch06.it05):** a repeated eigenvalue can give fewer independent eigenvectors than its repeat count (a defective matrix), and a rotation can give none.

**The problem.** Most matrices mix coordinates: each output entry depends on several input entries, so the motion is hard to picture. A **diagonal matrix** is a square matrix whose entries off the main diagonal (top-left to bottom-right) are all zero. It mixes nothing and simply scales each coordinate on its own. This unit shows when a matrix $A$ can be rewritten as a diagonal matrix wrapped in a change of basis, and gives a recipe whose last step rebuilds $A$ as a check.

**New ideas (three):** diagonal matrix, the matching equation $AP=PD$, and the diagonalizability condition.

> [!question] Entry Prediction  
> $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$ satisfies $A\begin{bmatrix}1\quad 1\end{bmatrix}=5\begin{bmatrix}1\quad 1\end{bmatrix}$ and $A\begin{bmatrix}1\quad -2\end{bmatrix}=2\begin{bmatrix}1\quad -2\end{bmatrix}$. Place these two eigenvectors side by side as the columns of $P$.
>
> 1. Without multiplying $A$ into $P$ entry by entry, predict column 1 and column 2 of $AP$.
> 2. Predict a very simple matrix $M$ for which $PM$ equals $AP$.
>
> Commit to both guesses before opening the answer.

> [!check]- Answer & Why  
> Column 1 of $AP$ is $A$ applied to column 1 of $P$, which is $5v_1=(5,5)$. Column 2 is $2v_2=(2,-4)$. So $AP=\begin{bmatrix}5&2\quad 5&-4\end{bmatrix}$, which is $P$'s own columns, each scaled by its eigenvalue.
>
> The matrix $M=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$ works. The columns of $PM$ are $P$ applied to the columns of $M$, so $P(5,0)=5v_1$ and $P(0,2)=2v_2$. A matrix with zeros everywhere except the eigenvalues on its diagonal gives "5 copies of column 1" and "2 copies of column 2". That is exactly what the eigenvector equations produce.

### Concrete-to-Abstract Model

#### Grounded case: the stretch you can see

Use the same $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$ with eigenpairs $\lambda_1=5,\ v_1=(1,1)$ and $\lambda_2=2,\ v_2=(1,-2)$. Geometrically, $A$ stretches the line through $v_1$ by a factor of 5 and the line through $v_2$ by a factor of 2. The two vectors are independent, so they form a basis of the plane. Every vector is a combination of them, and linearity says $A$'s action on any vector follows from those two stretches.

Take $x=(3,0)$ and do three moves by hand:

| Move | What happens | Result |
| --- | --- | --- |
| 1. Split | Write $x$ as a combination of $v_1,v_2$: $(3,0)=2v_1+1v_2$ | coordinates $(2,1)$ |
| 2. Stretch | Multiply each coordinate by its own eigenvalue | $(2\cdot5,\ 1\cdot2)=(10,2)$ |
| 3. Recombine | $10v_1+2v_2=(10,10)+(2,-4)$ | $(12,6)$ |

Direct check: $A(3,0)=(4\cdot3,\ 2\cdot3)=(12,6)$ ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 310" width="100%" style="max-width:560px" role="img" aria-label="Splitting x = (3,0) along the two eigen-directions, stretching each piece, and recombining (svg_diagram)" font-family="sans-serif" font-size="11" fill="currentColor">  
<title>Split x along the two eigen-directions, stretch each piece, recombine (svg_diagram)</title>  
<line x1="20" y1="210" x2="300" y2="210" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="30" y1="5" x2="30" y2="300" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="30" y1="210" x2="70" y2="290" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="2 4" />  
<line x1="30" y1="210" x2="70" y2="170" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="70" y1="170" x2="90" y2="210" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="30" y1="210" x2="230" y2="10" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<line x1="230" y1="10" x2="270" y2="90" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<circle cx="90" cy="210" r="2.5" />  
<circle cx="270" cy="90" r="2.5" />  
<text x="50" y="164">2v₁</text>  
<text x="92" y="186">v₂</text>  
<text x="96" y="228">x = (3,0)</text>  
<text x="210" y="24" text-anchor="end">10v₁</text>  
<text x="258" y="52">2v₂</text>  
<text x="276" y="92">Ax = (12,6)</text>  
<text x="276" y="106">= 10v₁ + 2v₂</text>  
<text x="120" y="130">line of v₁, λ = 5</text>  
<text x="76" y="288">line of v₂, λ = 2</text>  
<text x="200" y="262">thin arrows: x = 2v₁ + v₂</text>  
<text x="200" y="278">thick arrows: stretched pieces, 10v₁ + 2v₂</text>  
</svg>

The thin path reaches $x$ by going $2v_1$ then $v_2$. The thick path keeps the same recipe but stretches each piece along its own line, and it lands on $Ax$.

#### From three moves to three matrices

Each move is a matrix multiplication you already know:

- **Split** is multiplication by $P^{-1}$, the coordinate translator. $P^{-1}(3,0)=(2,1)$.
- **Stretch** is multiplication by $D=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$, a diagonal matrix. It sends $(c_1,c_2)\mapsto(5c_1,\,2c_2)$, so no coordinate touches another.
- **Recombine** is multiplication by $P$, the translator back to standard coordinates.

```mermaid
flowchart LR
    X["x<br/>standard coordinates"] -->|"P⁻¹ : split into eigenvector coordinates"| C["c = P⁻¹x<br/>(2, 1) for x = (3, 0)"]
    C -->|"D : scale each coordinate"| S["Dc<br/>(10, 2)"]
    S -->|"P : recombine"| Y["Ax<br/>(12, 6)"]
    X -.->|"A : the same motion in one step"| Y
```

Spiral link, Multiplication as Composition (ch04.it01): a composition applies its rightmost matrix first, so the three moves read as $A=P\,D\,P^{-1}$. This is the "same motion in new coordinates" idea from ch07.it01, with the new basis chosen so the motion becomes diagonal.

#### Why the matching equation holds

Let $A$ be $n\times n$ with eigenpairs $Av_j=\lambda_jv_j$ for $j=1,\dots,n$. Put the eigenvectors in the columns of $P$, and put the eigenvalues on the diagonal of $D$ in the **same order**. Compare the two products column by column.

- **Column $j$ of $AP$:** $A$ applied to column $j$ of $P$, so $Av_j=\lambda_jv_j$.
- **Column $j$ of $PD$:** $P$ applied to column $j$ of $D$, which is $\lambda_je_j$. Since $Pe_j=v_j$, this gives $P(\lambda_je_j)=\lambda_jv_j$.

Every column agrees, so

$$
AP=PD
$$

If $P$ is invertible, multiply on the right by $P^{-1}$:

$$
A=PDP^{-1}\qquad\text{equivalently}\qquad P^{-1}AP=D
$$

> **Invariant.** Column $j$ of $P$ and diagonal entry $j$ of $D$ always come from one eigenpair, and $P$ must be invertible.

#### The diagonalizability condition

$A$ is **diagonalizable** when some invertible $P$ and diagonal $D$ satisfy $A=PDP^{-1}$.

**Condition:** an $n\times n$ matrix $A$ is diagonalizable exactly when it has $n$ linearly independent eigenvectors. Equivalently, the eigenspace dimensions, summed over the distinct eigenvalues, total $n$.

- **Needed:** $AP=PD$ forces every column of $P$ to be an eigenvector (column $j$ says $Ap_j=d_jp_j$). $P$ is invertible, so its $n$ columns are independent.
- **Enough:** $n$ independent vectors in $n$ dimensions form a basis, so the matrix holding them as columns is invertible.

**Shortcut, with a symbolic argument.** Suppose $v_1,v_2$ belong to different eigenvalues $\lambda_1\neq\lambda_2$, and suppose $v_2=cv_1$. Applying $A$ gives $\lambda_2cv_1=c\lambda_1v_1$, so $c(\lambda_2-\lambda_1)v_1=0$. Since $v_1\neq 0$ and $\lambda_2\neq\lambda_1$, this forces $c=0$, which makes $v_2=0$. That is impossible for an eigenvector. So different eigenvalues give independent eigenvectors. In general, if $A$ has $n$ distinct eigenvalues, then $A$ is diagonalizable. The converse is false, as the misconception repair below shows.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: diagonalize $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$, then rebuild it

**Step 1: Eigenvalues.** For a 2×2 matrix the characteristic polynomial is $\lambda^2-(\text{trace})\lambda+\det$. Here the trace is $7$ and the determinant is $4\cdot3-1\cdot2=10$:

$$
\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)
$$

*Why:* eigenvalues are the $\lambda$ that make $A-\lambda I$ collapse (determinant zero), so they are the roots. *Check:* $5+2=7$ (trace) and $5\cdot2=10$ (determinant).

**Step 2: Eigenvectors, one eigenvalue at a time.** Take the null space of $A-\lambda I$.

- $\lambda=5$: $\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$ gives $-x+y=0$, so $v_1=(1,1)$.
- $\lambda=2$: $\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$ gives $2x+y=0$, so $v_2=(1,-2)$.

*Why:* each matrix has dependent rows, which is the signature of a nonzero null space.

**Step 3: Fix one order and build $P$ and $D$ from the same list.**

| Slot | Eigenvalue | Eigenvector | Used as |
| --- | --- | --- | --- |
| 1 | 5 | $(1,1)$ | column 1 of $P$ and diagonal entry 1 of $D$ |
| 2 | 2 | $(1,-2)$ | column 2 of $P$ and diagonal entry 2 of $D$ |

$$
P=\begin{bmatrix}1&1\\1&-2\end{bmatrix},\qquad D=\begin{bmatrix}5&0\\0&2\end{bmatrix}
$$

*Why one list:* in $AP=PD$, entry $d_j$ scales column $j$ of $P$, so each slot must hold a single eigenpair.

**Step 4: Check the matching equation.**

$$
AP=\begin{bmatrix}A(1,1)\mid A(1,-2)\end{bmatrix}=\begin{bmatrix}5&2\\5&-4\end{bmatrix},\qquad PD=\begin{bmatrix}5\cdot(1,1)\mid 2\cdot(1,-2)\end{bmatrix}=\begin{bmatrix}5&2\\5&-4\end{bmatrix}\ ✓
$$

*Why:* right-multiplying by $D$ scales the columns of $P$. This is the quick way to compute $PD$.

**Step 5: Invert $P$.** Use the 2×2 formula $\frac{1}{ad-bc}\begin{bmatrix}d&-b\quad -c&a\end{bmatrix}$. Here $\det P=1\cdot(-2)-1\cdot1=-3$, which is nonzero, so $P$ is invertible:

$$
P^{-1}=\frac{1}{-3}\begin{bmatrix}-2&-1\\-1&1\end{bmatrix}=\frac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}
$$

**Step 6: Rebuild $A$.** Since $PD=AP$, compute $(PD)P^{-1}$:

$$
\begin{bmatrix}5&2\\5&-4\end{bmatrix}\cdot\frac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}=\frac13\begin{bmatrix}12&3\\6&9\end{bmatrix}=\begin{bmatrix}4&1\\2&3\end{bmatrix}=A\ ✓
$$

Getting $A$ back confirms the eigenpairs, the order, and the inverse together.

#### Faded Practice

Let $A=\begin{bmatrix}1&2\quad 0&3\end{bmatrix}$. Its characteristic polynomial is $(1-\lambda)(3-\lambda)$ by the triangular shortcut, so the eigenvalues are $1$ and $3$. For $\lambda=1$, $A-I=\begin{bmatrix}0&2\quad 0&2\end{bmatrix}$ gives $v_1=(1,0)$.

> [!question]  
> **Faded step 1.** Find the eigenvector for $\lambda=3$. Then write $P$ and $D$ so that slot 1 is $\lambda=1$ and slot 2 is $\lambda=3$.

> [!check]- Answer & Why  
> $A-3I=\begin{bmatrix}-2&2\quad 0&0\end{bmatrix}$ gives $-2x+2y=0$, so $x=y$ and $v_2=(1,1)$. The row of zeros means $y$ is free, which confirms a nonzero null space.
>
> $$
> P=\begin{bmatrix}1&1\\0&1\end{bmatrix},\qquad D=\begin{bmatrix}1&0\\0&3\end{bmatrix}
> $$
>
> Column 1 pairs with $\lambda=1$ and column 2 pairs with $\lambda=3$, one list for both matrices.

> [!question]  
> **Faded step 2.** Verify $AP=PD$ by computing both sides. Then compute $P^{-1}$ and rebuild $A$ as $(PD)P^{-1}$.

> [!check]- Answer & Why  
> $A(1,0)=(1,0)$ and $A(1,1)=(1+2,\ 3)=(3,3)$, so $AP=\begin{bmatrix}1&3\quad 0&3\end{bmatrix}$. Scaling the columns of $P$ by $1$ and $3$ gives the same $PD$ ✓.  
> $\det P=1$, so $P^{-1}=\begin{bmatrix}1&-1\quad 0&1\end{bmatrix}$. Then
>
> $$
> \begin{bmatrix}1&3\\0&3\end{bmatrix}\begin{bmatrix}1&-1\\0&1\end{bmatrix}=\begin{bmatrix}1&2\\0&3\end{bmatrix}=A\ ✓
> $$
>
> The rebuild matching $A$ is the proof that the pairing and the inverse are both right.

#### Misconception Repair 1: "The order in $D$ doesn't have to match the order of the eigenvectors in $P$"

> [!question]  
> Keep $P=\begin{bmatrix}1&1\quad 1&-2\end{bmatrix}$ from the worked example, but write $D=\begin{bmatrix}2&0\quad 0&5\end{bmatrix}$ (eigenvalues swapped, columns not). Predict whether $PDP^{-1}$ is still $A$, then compute it.

> [!check]- Answer & Why  
> It is not $A$. $PD$ scales column 1 of $P$ by $2$ and column 2 by $5$:
>
> $$
> PD=\begin{bmatrix}2&5\\2&-10\end{bmatrix},\qquad PDP^{-1}=\frac13\begin{bmatrix}2&5\\2&-10\end{bmatrix}\begin{bmatrix}2&1\\1&-1\end{bmatrix}=\begin{bmatrix}3&-1\\-2&4\end{bmatrix}\neq A
> $$
>
> This swapped version claims $(1,1)$ is stretched by $2$ and $(1,-2)$ by $5$, which describes a different matrix. Entry $d_j$ scales column $j$ of $P$, so it must be that column's own eigenvalue.  
> **Order is free only if you move both together.** Take $P'=\begin{bmatrix}1&1\quad -2&1\end{bmatrix}$ (columns $v_2,v_1$) and $D'=\operatorname{diag}(2,5)$. Then $P'D'P'^{-1}=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}=A$ ✓. Many valid pairs exist, but each one must keep its pairing.

#### Misconception Repair 2: "Only matrices with distinct eigenvalues can be diagonalized"

> [!question]  
> $C=\begin{bmatrix}2&0&0\quad 1&3&0\quad 0&0&2\end{bmatrix}$ has the eigenvalue $2$ twice. Count its independent eigenvectors and decide whether it is diagonalizable.

> [!check]- Answer & Why  
> It is diagonalizable. The eigenvalues are $2,3,2$ by the triangular shortcut.
>
> - $\lambda=2$: $C-2I=\begin{bmatrix}0&0&0\quad 1&1&0\quad 0&0&0\end{bmatrix}$ has rank 1, so its null space has dimension 2. The vectors $(1,-1,0)$ and $(0,0,1)$ span it.
> - $\lambda=3$: $C-3I$ has rank 2, so the null space has dimension 1. It is spanned by $(0,1,0)$.
>
> The dimensions total $2+1=3=n$, so $P=\begin{bmatrix}1&0&0\quad -1&0&1\quad 0&1&0\end{bmatrix}$ (nonzero determinant) and $D=\operatorname{diag}(2,2,3)$ work. Columns 1 and 2 pair with $2$, and column 3 pairs with $3$.  
> Distinct eigenvalues are enough for diagonalizability, but they are not necessary. The true condition is the count of independent eigenvectors. The converse of "distinct implies diagonalizable" fails.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** (a) From $AP=PD$ alone, explain why every column of $P$ must be an eigenvector of $A$. (b) Explain why swapping two diagonal entries of $D$, without swapping the matching columns of $P$, rebuilds a different matrix.

> [!check]- Answer & Why  
> (a) Column $j$ of $AP$ is $Ap_j$, and column $j$ of $PD$ is $d_jp_j$, because $D$'s column $j$ is $d_je_j$ and $Pe_j=p_j$. So $Ap_j=d_jp_j$. That is the eigenvector equation. $P$ is invertible, so $p_j\neq0$ and $d_j$ is its eigenvalue.  
> (b) Diagonal entry $d_j$ scales exactly column $j$ of $P$. Swapping entries makes $PDP^{-1}$ stretch each direction by the other direction's eigenvalue. The result is a different matrix, as in $\begin{bmatrix}3&-1\quad -2&4\end{bmatrix}$ above.

> [!question]  
> **Novel application: rebuild.** $P=\begin{bmatrix}2&1\quad 1&1\end{bmatrix}$ has eigenvectors as columns, with eigenvalue $3$ for column 1 and $-1$ for column 2. Compute $A=PDP^{-1}$, then verify using the trace, the determinant, and one eigenvector.

> [!check]- Answer & Why  
> $D=\operatorname{diag}(3,-1)$. Also $\det P=2-1=1$, so $P^{-1}=\begin{bmatrix}1&-1\quad -1&2\end{bmatrix}$. Scale the columns: $PD=\begin{bmatrix}6&-1\quad 3&-1\end{bmatrix}$. Then
>
> $$
> A=\begin{bmatrix}6&-1\\3&-1\end{bmatrix}\begin{bmatrix}1&-1\\-1&2\end{bmatrix}=\begin{bmatrix}7&-8\\4&-5\end{bmatrix}
> $$
>
> Checks:
>
> - Trace $7-5=2=3+(-1)$.
> - Determinant $-35+32=-3=3\cdot(-1)$.
> - $A(2,1)=(14-8,\ 8-5)=(6,3)=3(2,1)$ ✓.
>
> Each check tests a different part of the rebuild: the diagonal entries, the pairing, and the inverse.

> [!question]  
> **Novel application: diagnose.** Decide whether each matrix is diagonalizable, with a reason. (a) $E=\begin{bmatrix}2&1&0\quad 0&2&0\quad 0&0&5\end{bmatrix}$. (b) $F=\begin{bmatrix}1&5&7\quad 0&2&9\quad 0&0&3\end{bmatrix}$. If one is, say what you still would need to compute to write $P$.

> [!check]- Answer & Why  
> (a) **Not diagonalizable.** The eigenvalues are $2,2,5$. $E-2I=\begin{bmatrix}0&1&0\quad 0&0&0\quad 0&0&3\end{bmatrix}$ forces $y=0$ and $z=0$ with $x$ free, so the null space has dimension 1. The eigenvalue $5$ adds another 1, for a total of $2<3$. It is defective, so no invertible $P$ exists.  
> (b) **Diagonalizable.** It is triangular, so the eigenvalues are $1,2,3$, three distinct values. Distinct eigenvalues give independent eigenvectors, so there are three of them with no further counting. To write $P$ you would still compute the three null spaces of $F-\lambda I$, then use $D=\operatorname{diag}(1,2,3)$ in the matching order.

### Retention Anchors

**Core primitives**

- Diagonal matrix: zeros off the main diagonal. It scales each coordinate independently, and $De_j=d_je_j$.
- Matching equation: $AP=PD$. Column $j$ of $P$ is an eigenvector and entry $d_j$ is its eigenvalue.
- Factorization: $A=PDP^{-1}$, read right to left as translate in, scale, translate out.
- Recipe: eigenvalues, then eigenvectors, then $P$ and $D$ from one ordered list, then check $AP=PD$, then rebuild $A$.

**Causal edges**

- The eigenvector equation $Av_j=\lambda_jv_j$ gives matching columns, so $AP=PD$. An invertible $P$ then gives $A=PDP^{-1}$.
- Right-multiplying by $D$ scales columns, so entry $d_j$ acts on column $j$. This is why pairing and order must agree.
- $n$ independent eigenvectors give an invertible $P$, because they form a basis.

**Boundary conditions**

- The condition is $n$ independent eigenvectors. Distinct eigenvalues are sufficient but not necessary.
- A repeated eigenvalue can still work (the 3×3 matrix $C$ above) or can fail (the defective matrices $E$ above and $\begin{bmatrix}3&1\quad 0&3\end{bmatrix}$). Count the null-space dimension to tell which.
- A matrix with no eigenvector at all, such as a 90° rotation of the plane, cannot be diagonalized.
- Order is free only when you reorder columns of $P$ and entries of $D$ together.

**Next:** ch07.it03 puts this factorization to work on matrix powers and long-run behavior.
