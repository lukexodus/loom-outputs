## 3×3 Eigen-Problems

### Advance Organizer

**Goal:** Given a 3×3 matrix whose characteristic cubic factors by hand, find every eigenvalue and a basis for each eigenspace, without multiplying the cubic out.

**Quick refreshers (one line each):**

- *Finding Eigenvectors:* for an eigenvalue $\lambda$, the eigenvectors are the nonzero solutions of $(A-\lambda I)v=0$, which is the null space of $A-\lambda I$.
- *3×3 Determinants:* cofactor expansion along any row or column uses the sign pattern $\begin{smallmatrix}+&-&+\quad -&+&-\quad +&-&+\end{smallmatrix}$, and every zero in the line you expand along removes a term.
- *Gaussian Elimination:* row operations reduce a system to echelon form, which shows the pivots and the free variables.

**When this applies:** you are given a 3×3 matrix and asked for "all eigenvalues and eigenvectors." It is cheapest when the matrix has zeros to exploit.

**Three new ideas:** the 3×3 *characteristic polynomial*, *keeping it in factored form*, and *eigenspaces in 3D*.

> [!question] Entry Prediction  
> Let $A=\begin{bmatrix}3&2&0\quad 1&2&0\quad 1&1&5\end{bmatrix}$.
>
> (a) Each diagonal entry of $A-\lambda I$ contains $\lambda$. What is the highest power of $\lambda$ in $\det(A-\lambda I)$, and so what is the largest number of eigenvalues $A$ can have?
>
> (b) A classmate multiplies out the whole determinant and gets $-\lambda^3+10\lambda^2-29\lambda+20$. They are stuck. Predict why, and what they could have done at the moment they started expanding.

> [!check]- Answer & Why  
> (a) The power is $\lambda^3$. One term of the determinant multiplies the three diagonal entries, giving $(3-\lambda)(2-\lambda)(5-\lambda)$, which contains $(-\lambda)^3$. A cubic has at most 3 zeros, so $A$ has at most 3 eigenvalues.
>
> (b) We have a formula for the roots of a quadratic, but no comparably simple one for a cubic, so the classmate is reduced to guessing roots. The cofactor expansion had already produced a product of factors, and multiplying it out destroys exactly the structure that makes the roots visible. The fix is to keep the factors and set each one to zero.

### Conceptual Why + Worked Example

#### Why the steps work

**Concrete.** The third column of $A$ is $(0,0,5)$, and columns are where the basis vectors land. So $A$ sends the arrow $(0,0,1)$ to $(0,0,5)$. It stays on its own line and is only stretched, which makes it an eigenvector with $\lambda=5$.

**Representational.** The flow below is the whole procedure.

```mermaid
flowchart TD
  A["Matrix A, 3x3"] --> B["Form A - lambda I"]
  B --> C["Expand the determinant along a row or column with zeros"]
  C --> D["Keep the factors: p(lambda) = product of factors"]
  D --> E["Set each factor to 0 (zero-product property): eigenvalues"]
  E --> F["For each eigenvalue: row-reduce A - lambda I"]
  F --> G["Free variables give a basis of that eigenspace"]
```

**Abstract.** The *characteristic polynomial* is $p(\lambda)=\det(A-\lambda I)$. For a 3×3 matrix it has degree 3. A number $\lambda$ is an eigenvalue exactly when $A-\lambda I$ squashes some nonzero arrow to zero. That collapses 3D volume, so $p(\lambda)=0$.

If $p$ is written as a product of factors, the zero-product property gives its zeros at once. Multiplying out replaces that product with a sum, and the zeros are hidden again.

**Eigenspaces in 3D.** The *eigenspace* for $\lambda$ is the null space of $A-\lambda I$. Its shape depends on the number of free variables:

| Free variables | Eigenspace is | Basis size |
| --- | --- | --- |
| 1 | a line through the origin | 1 vector |
| 2 | a plane through the origin | 2 vectors |
| 3 | all of 3D (only when $A=\lambda I$) | 3 vectors |

An eigenvalue always has at least one free variable, because $\det(A-\lambda I)=0$ guarantees a nonzero solution.

#### Worked example

Find the eigenvalues of $A=\begin{bmatrix}3&2&0\quad 1&2&0\quad 1&1&5\end{bmatrix}$ and a basis for each eigenspace.

**Step 1: Form $A-\lambda I$.** Subtract $\lambda$ from each diagonal entry:

$$
A-\lambda I=\begin{bmatrix}3-\lambda&2&0\\1&2-\lambda&0\\1&1&5-\lambda\end{bmatrix}
$$

**Step 2: Expand along column 3.** Its only nonzero entry is $5-\lambda$, at position (3,3). That position has sign $+$. Deleting row 3 and column 3 leaves a 2×2 block:

$$
p(\lambda)=(5-\lambda)\det\begin{bmatrix}3-\lambda&2\\1&2-\lambda\end{bmatrix}
$$

*Rationale:* the zeros killed two of the three terms, and the factor $(5-\lambda)$ came out already isolated.

**Step 3: Factor the small block.**

$$
(3-\lambda)(2-\lambda)-2=\lambda^2-5\lambda+4=(\lambda-1)(\lambda-4)
$$

Two numbers that multiply to $4$ and add to $-5$ are $-1$ and $-4$.

**Step 4: Stop at the factored form.**

$$
p(\lambda)=(5-\lambda)(\lambda-1)(\lambda-4)
$$

By the zero-product property, $\lambda=5,\ 1,\ 4$. We never multiplied out.

**Step 5: Sanity check.** The trace is $3+2+5=10$, and $1+4+5=10$ ✓. The determinant of $A$ is $5\cdot(6-2)=20$, and $1\cdot4\cdot5=20$ ✓.

**Step 6: Eigenspaces.** Row-reduce $A-\lambda I$ for each eigenvalue.

*$\lambda=1$:* $\begin{bmatrix}2&2&0\quad 1&1&0\quad 1&1&4\end{bmatrix}$. Halve row 1 to get $[1,1,0]$. Then $R_2-R_1$ gives a zero row, and $R_3-R_1$ gives $[0,0,4]$. So $z=0$ and $x=-y$. Only $y$ is free. Taking $y=1$ gives $(-1,1,0)$.

*$\lambda=4$:* $\begin{bmatrix}-1&2&0\quad 1&-2&0\quad 1&1&1\end{bmatrix}$. $R_2+R_1$ gives a zero row, and $R_3+R_1$ gives $[0,3,1]$. So $y=-z/3$ and $x=2y$. Only $z$ is free. Taking $z=-3$ gives $y=1$ and $x=2$, so the vector is $(2,1,-3)$.

*$\lambda=5$:* $\begin{bmatrix}-2&2&0\quad 1&-3&0\quad 1&1&0\end{bmatrix}$. The third column is all zeros, so $z$ is free. The first two columns force $x=y=0$. The basis vector is $(0,0,1)$.

**Result:** three eigenvalues, each with a one-dimensional eigenspace (a line):

| $\lambda$ | Basis of eigenspace |
| --- | --- |
| 1 | $\{(-1,1,0)\}$ |
| 4 | $\{(2,1,-3)\}$ |
| 5 | $\{(0,0,1)\}$ |

Check one by substitution: $A(2,1,-3)=(6+2,\ 2+2,\ 2+1-15)=(8,4,-12)=4(2,1,-3)$ ✓.

### Faded Example

Now a matrix where the same factor appears twice: $A=\begin{bmatrix}4&0&1\quad 2&3&2\quad 1&0&4\end{bmatrix}$.

**Given:** $A-\lambda I=\begin{bmatrix}4-\lambda&0&1\quad 2&3-\lambda&2\quad 1&0&4-\lambda\end{bmatrix}$. Column 2 has a single nonzero entry, $3-\lambda$, at position (2,2), which has sign $+$.

> [!question] Your turn, part 1: eigenvalues  
> Expand along column 2, factor completely without multiplying out, and list the eigenvalues. Then check with the trace and the determinant of $A$.

> [!check]- Answer & Why  
> Deleting row 2 and column 2 leaves $\begin{bmatrix}4-\lambda&1\quad 1&4-\lambda\end{bmatrix}$, so
>
> $$
> p(\lambda)=(3-\lambda)\big[(4-\lambda)^2-1\big]=(3-\lambda)(4-\lambda-1)(4-\lambda+1)=(3-\lambda)^2(5-\lambda).
> $$
>
> The difference of squares gave the factors directly. The eigenvalues are $\lambda=3$, which appears twice, and $\lambda=5$.
>
> Trace check: $4+3+4=11$ and $3+3+5=11$ ✓. Determinant check: $3\cdot(16-1)=45$ and $3\cdot3\cdot5=45$ ✓.

> [!question] Your turn, part 2: eigenspaces  
> Row-reduce $A-3I=\begin{bmatrix}1&0&1\quad 2&0&2\quad 1&0&1\end{bmatrix}$ and $A-5I=\begin{bmatrix}-1&0&1\quad 2&-2&2\quad 1&0&-1\end{bmatrix}$. Give a basis for each eigenspace, say whether it is a line or a plane, and verify one vector by substitution.

> [!check]- Answer & Why  
> *$\lambda=3$:* $R_2-2R_1$ and $R_3-R_1$ both give zero rows, so only $x+z=0$ remains. One pivot leaves **two** free variables, $y$ and $z$. Then $v=y(0,1,0)+z(-1,0,1)$, so a basis is $\{(0,1,0),\,(-1,0,1)\}$. This eigenspace is a **plane**. Every arrow in it is stretched by 3.
>
> *$\lambda=5$:* $R_2+2R_1$ gives $[0,-2,4]$ and $R_3+R_1$ gives a zero row. So $y=2z$ and $x=z$. One free variable gives the basis $\{(1,2,1)\}$, a **line**.
>
> Check: $A(1,2,1)=(4+1,\ 2+6+2,\ 1+4)=(5,10,5)=5(1,2,1)$ ✓.
>
> The factor $(3-\lambda)$ appeared twice, and here the eigenspace really is two-dimensional. The next section shows this does not always happen.

### Boundary Conditions & Failure Modes

The procedure rests on the cubic splitting into factors you can read off, and on elimination being done carefully. Here is where it strains:

| Situation | Example and outcome | What to do |
| --- | --- | --- |
| **A quadratic factor with negative discriminant** | $R=\begin{bmatrix}0&-1&0\quad 1&0&0\quad 0&0&2\end{bmatrix}$ has $p=(2-\lambda)(\lambda^2+1)$. The discriminant of $\lambda^2+1$ is $-4$, so that factor has no zeros. | Report only $\lambda=2$, with eigenspace $\{(0,0,1)\}$. Geometrically, $R$ spins the $xy$-plane by 90°, so no arrow in it keeps its direction. Only the rotation axis does. |
| **A repeated factor, but a smaller eigenspace** | $B=\begin{bmatrix}2&0&0\quad 1&3&1\quad 0&1&3\end{bmatrix}$ has $p=(2-\lambda)^2(4-\lambda)$. But $B-2I$ reduces to $x=0,\ y=-z$, which has one free variable. | The eigenspace for 2 is only the line $\{(0,1,-1)\}$. This is a *defective* case. Always count free variables; never copy the factor count. |
| **No zeros to exploit** | The expansion gives a cubic with no visible factor. | Beyond this unit's scope. Problems here are chosen so a zero row or column, or a common factor, shows up. |
| **Sign slip in expansion** | Using $+$ at position (2,1) instead of $-$. | Write the checkerboard $+\,-\,+\ /\ -\,+\,-\ /\ +\,-\,+$ before expanding. |
| **Submitting the zero vector** | Calling $(0,0,0)$ an eigenvector. | Eigenvectors are nonzero. The eigenspace contains $0$, but its basis never does. |

An eigenvalue's eigenspace is never larger than the number of times its factor appears (stated here without proof). It is always at least one-dimensional.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Let $M=\begin{bmatrix}2&1&1\quad 0&3&0\quad 0&1&2\end{bmatrix}$. Find all eigenvalues and a basis for each eigenspace. Verify the trace and determinant. Then state how many linearly independent eigenvectors you found in total, and what their span looks like.

> [!check]- Answer & Why  
> Row 2 has a single nonzero entry, so expand along it, with sign $+$ at (2,2):
>
> $$
> p(\lambda)=(3-\lambda)\det\begin{bmatrix}2-\lambda&1\\0&2-\lambda\end{bmatrix}=(3-\lambda)(2-\lambda)^2.
> $$
>
> The eigenvalues are $3$ and $2$ (twice). Trace: $2+3+2=7=3+2+2$ ✓. Determinant: $3\cdot4=12=3\cdot2\cdot2$ ✓.
>
> *$\lambda=3$:* $M-3I=\begin{bmatrix}-1&1&1\quad 0&0&0\quad 0&1&-1\end{bmatrix}$ gives $y=z$ and $x=2y$, so a basis is $\{(2,1,1)\}$.
>
> *$\lambda=2$:* $M-2I=\begin{bmatrix}0&1&1\quad 0&1&0\quad 0&1&0\end{bmatrix}$. Row 3 equals row 2, so $R_3-R_2$ is a zero row and $R_1-R_2$ gives $z=0$. Then $y=0$, and only $x$ is free, so a basis is $\{(1,0,0)\}$.
>
> The factor $(2-\lambda)$ appears twice but gives only a **line**. This is the defective pattern from the Boundary section. In total there are only **two** independent eigenvectors, and their span is a plane, not all of 3D.

> [!question] Transfer: reading a factored polynomial  
> A 3×3 matrix $C$ is described only by $\det(C-\lambda I)=-\lambda(\lambda-2)(\lambda+3)$. Without knowing any entries of $C$, state its eigenvalues, its trace, and its determinant. Say whether $C$ is invertible, and what shape the eigenspace for $\lambda=0$ must have.

> [!check]- Answer & Why  
> Setting each factor to zero gives eigenvalues $0,\ 2,\ -3$.
>
> The trace is the sum of eigenvalues, $0+2-3=-1$. The determinant is their product, $0\cdot2\cdot(-3)=0$.
>
> Since $\det C=0$, $C$ is **not invertible**. It collapses 3D volume to zero, and the arrows it squashes to zero are exactly the eigenvectors for $\lambda=0$.
>
> The factor $\lambda$ appears once, so the eigenspace for $0$ is at least one-dimensional (because the determinant vanishes) and at most one-dimensional (the factor appears once). It is exactly a **line** through the origin, which is the null space of $C$.

### Retention Anchors

**Decision triggers**

- A row or column with zeros: expand along it and look for a leftover factor.
- A product of factors in hand: *stop*. Set each factor to zero, and do not multiply out.
- A leftover quadratic factor: check its discriminant before expecting two eigenvalues from it.
- A confirmed eigenvalue: row-reduce $A-\lambda I$ and count the free variables.

**Invariants**

- The eigenvalues sum to the trace, and their product equals the determinant. Use both as a quick check.
- Every eigenspace is a line, a plane, or all of 3D through the origin, with dimension equal to the number of free variables.
- Each eigenvalue has at least one eigenvector, and a factor appearing $k$ times gives an eigenspace of dimension between 1 and $k$.

**Common error traps**

| Trap | Why it fails | Remedy |
| --- | --- | --- |
| Multiplying out the cubic first | It hides the factors and leaves a root-guessing problem | Keep the factored form |
| Assuming a repeated factor means a plane | The eigenspace can be a line (defective) | Count free variables from the row reduction |
| Dropping a quadratic factor's meaning | A negative discriminant means no eigenvalues from it, not a mistake | Report only the surviving eigenvalues |
| Sign error in the cofactor expansion | One wrong sign changes the polynomial | Write the sign grid before expanding |
| Skipping the check | Arithmetic slips go unnoticed | Verify trace and determinant, then substitute one vector |

The next unit gives you more of these problems with less scaffolding.
