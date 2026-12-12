## Chapter 7 Synthesis: Eigen-Decomposition

This chapter has one main idea. A matrix can look complicated in standard coordinates and simple in a well-chosen basis. Change of basis gives the translator. Diagonalization finds the basis where the motion is pure scaling. Matrix powers exploit that scaling. Orthonormal bases make the translator cheap. Symmetric matrices guarantee the cheap translator exists. The capstone runs the whole pipeline from a blank page.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    CB["Change of Basis: A_B = P^-1 A P"] -->|"ask which basis makes A_B simplest"| EIG["Eigenpairs: det(A - lambda I) = 0, then null space"]
    EIG -->|"n independent eigenvectors as columns of P"| DIAG["Diagonalization: AP = PD, so A = P D P^-1"]
    EIG -->|"repeated root with small null space"| FAIL["Defective: no full eigenbasis, no P^-1"]
    EIG -->|"no real roots, rotation-like"| NOREAL["No real decomposition"]
    DIAG -->|"inner P^-1 P pairs cancel"| POW["Powers: A^n = P D^n P^-1"]
    POW -->|"ratio of eigenvalues to the n goes to 0"| LONG["Long run: dominant eigenvalue sets direction and growth or decay"]
    POW -->|"cost: P^-1 by formula"| COST["Inverse is the bottleneck"]
    COST -->|"choose orthonormal columns"| ORTH["Orthogonal Q: Q^T Q = I, so Q^-1 = Q^T"]
    ORTH -->|"coordinates become dot products"| DOT["c_k = v dot u_k"]
    SYM["Symmetric: A^T = A"] -->|"discriminant (a-d)^2 + 4b^2 >= 0"| REAL["Real eigenvalues"]
    SYM -->|"(lambda - mu)(v dot w) = 0"| PERP["Perpendicular eigenvectors"]
    PERP -->|"normalize each column"| ORTH
    REAL --> SPEC["A = Q D Q^T: dot products, stretch, rebuild"]
    ORTH --> SPEC
    SPEC -->|"unit circle maps to ellipse"| GEO["Geometry: axes q_i, semi-axes abs(lambda_i), area scale det A"]
    DIAG --> CAP["Capstone: decompose, verify AP = PD, second check, geometric sentence"]
    SPEC --> CAP
    LONG --> CAP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode if mixed up |
| --- | --- | --- | --- |
| $P$ vs $P^{-1}$ | You have a $B$-recipe and need a standard vector: $P$ builds vectors from recipes. | You have a standard vector and need its $B$-recipe: $P^{-1}$ reads recipes. | You report $(5,3)$ as a recipe when it is actually the built vector. |
| $A_B = P^{-1}AP$ vs $A = PA_BP^{-1}$ | You know $A$ and want the motion written in the new basis. | You know the motion in the new basis (for example, "double $\mathbf b_1$, flip $\mathbf b_2$") and want standard $A$. | The wrong order fails a test vector. Always check $A\mathbf b_j$ against what column $j$ promises. |
| Distinct eigenvalues vs independent eigenvectors | Distinct eigenvalues: a quick *sufficient* test that guarantees diagonalizability. | Repeated eigenvalue: you must count the null-space dimension of $A-\lambda I$. | Declaring $\begin{bmatrix}3&1\quad 0&3\end{bmatrix}$ diagonalizable because "it has eigenvalue 3." Its eigenspace is only a line. |
| $PDP^{-1}$ vs $QDQ^T$ | Any diagonalizable matrix, including non-symmetric ones with slanted eigenvectors. | Symmetric matrices only, with eigenvectors normalized to unit length. | Using $P^T$ as an inverse when the columns are not orthonormal gives $P^TP\neq I$. |
| Perpendicular vs orthonormal columns | Perpendicular only: coordinates need dividing by length squared, $c_k = \dfrac{v\cdot u_k}{\ell_k^2}$. | Orthonormal: coordinates are plain dot products, $c_k = v\cdot u_k$. | Coordinates come out scaled by $\ell_k^2$, too big or too small. |
| $D^n$ vs entry-wise $A^n$ | Powering a diagonal matrix: raise each diagonal entry, which is legitimate. | Powering a general matrix: go through $PD^nP^{-1}$ or multiply out. | Squaring each entry of $A$ ignores the cross terms in row-by-column sums. |
| Unique dominant eigenvalue vs a tie in absolute value | $\lvert\lambda_1\rvert$ strictly largest: one steady direction emerges. | $\lvert\lambda_1\rvert = \lvert\lambda_2\rvert$ (such as $1$ and $-1$): no single settling direction is guaranteed. | Predicting a steady direction for a vector that actually alternates forever. |
| Eigenvalue size vs sign | $\lvert\lambda\rvert$ controls growth, decay, and ellipse semi-axes. | The sign controls flipping. A negative eigenvalue flips along its line, and $\det A<0$ means orientation reverses. | Two matrices with the same ellipse picture get treated as the same motion. |

### Interleaved Practice Set

> [!question] Problem 1: Shadows, then powers  
> Let $A=\begin{bmatrix}2&1\quad 1&2\end{bmatrix}$ and $\mathbf v=(3,1)$.  
> (a) Write $A = QDQ^T$.  
> (b) Find the coordinates of $\mathbf v$ in the eigenbasis **using only dot products**.  
> (c) Compute $A^5\mathbf v$ without multiplying $A$ by itself, and describe the long-run behavior of $A^n\mathbf v$.

> [!check]- Answer & Why  
> **(a)** $A$ is symmetric, so the eigenvalues are real and the eigenvectors are perpendicular. The trace is 4 and the determinant is 3, so $\lambda^2-4\lambda+3=(\lambda-3)(\lambda-1)$. That gives $\lambda_1=3$ with $\mathbf q_1=\tfrac{1}{\sqrt2}(1,1)$, and $\lambda_2=1$ with $\mathbf q_2=\tfrac{1}{\sqrt2}(1,-1)$. So $Q=\tfrac{1}{\sqrt2}\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}$ and $D=\begin{bmatrix}3&0\quad 0&1\end{bmatrix}$.
>
> **(b)** Orthonormal columns turn coordinates into shadows. $c_1=\mathbf v\cdot\mathbf q_1=\tfrac{4}{\sqrt2}=2\sqrt2$ and $c_2=\mathbf v\cdot\mathbf q_2=\tfrac{2}{\sqrt2}=\sqrt2$. As a length check, $c_1^2+c_2^2=8+2=10=\mathbf v\cdot\mathbf v$. ✓
>
> **(c)** Each eigen-coordinate is multiplied by its own eigenvalue each step:  
> $A^5\mathbf v = 2\sqrt2\cdot3^5\,\mathbf q_1+\sqrt2\cdot1^5\,\mathbf q_2 = 486(1,1)+(1,-1)=(487,\,485).$  
> The dominant eigenvalue is 3, which is greater than 1, so the vector **grows** and its direction approaches the line through $(1,1)$. The $(1,-1)$ piece stays size 1 while the other piece explodes, since $(1/3)^n\to0$.
>
> *Units blended:* orthonormal coordinates, symmetric decomposition, matrix powers.

> [!question] Problem 2: Debug a classmate's decomposition  
> For $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$, a classmate writes:  
> $P=\begin{bmatrix}1&1\quad 1&-2\end{bmatrix},\quad D=\begin{bmatrix}2&0\quad 0&5\end{bmatrix},\quad A=PDP^{T}.$  
> Find **every** error, then give a correct decomposition with a verification and a second check.

> [!check]- Answer & Why  
> First, find the eigenpairs. The trace is 7 and the determinant is 10, so $(\lambda-5)(\lambda-2)=0$.
>
> - For $\lambda=5$: $A-5I=\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$, which gives $\mathbf v_1=(1,1)$.
> - For $\lambda=2$: $A-2I=\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$, which gives $\mathbf v_2=(1,-2)$.
>
> **Error 1, a pairing mismatch.** Column 1 of $P$ is the eigenvector for 5, but $D$ lists 2 first. Then $PD=\begin{bmatrix}2&5\quad 2&-10\end{bmatrix}$, while $AP=\begin{bmatrix}5&2\quad 5&-4\end{bmatrix}$. They don't match. Reordering is allowed only when the columns of $P$ and the entries of $D$ move together.
>
> **Error 2, the wrong inverse.** $A$ is not symmetric, so its eigenvectors need not be perpendicular: $(1,1)\cdot(1,-2)=-1\neq0$. Then $P^TP=\begin{bmatrix}2&-1\quad -1&5\end{bmatrix}\neq I$, so $P^T$ is not $P^{-1}$.
>
> **Correct version.** Use $D=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$ and $P^{-1}=\tfrac{1}{-3}\begin{bmatrix}-2&-1\quad -1&1\end{bmatrix}=\tfrac13\begin{bmatrix}2&1\quad 1&-1\end{bmatrix}$.
>
> - Verification: $AP=PD=\begin{bmatrix}5&2\quad 5&-4\end{bmatrix}$. ✓
> - Second check: $D$ has trace 7 and determinant 10, matching $A$. ✓
>
> **Geometric sentence:** $A$ stretches the $(1,1)$ direction by 5 and the $(1,-2)$ direction by 2. These directions are slanted, not perpendicular, and areas scale by 10.
>
> *Units blended:* diagonalization recipe, orthogonal-matrix boundary, change-of-basis invariants.

> [!question] Problem 3: Build a matrix from a description  
> Let $\mathbf b_1=(1,1)$ and $\mathbf b_2=(1,-1)$. A motion **doubles** $\mathbf b_1$ and **reverses** $\mathbf b_2$.  
> (a) Write the motion in the $B$-basis, $A_B$.  
> (b) Find the standard matrix $A$, and say which order of $P$ and $P^{-1}$ you need and why.  
> (c) Describe what $A$ does to the unit circle, including orientation and area.

> [!check]- Answer & Why  
> **(a)** Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf b_j$. Since $A\mathbf b_1=2\mathbf b_1$ and $A\mathbf b_2=-\mathbf b_2$, we get $A_B=\begin{bmatrix}2&0\quad 0&-1\end{bmatrix}$.
>
> **(b)** Here we go *from* recipes *to* standard, so we rearrange $A_B=P^{-1}AP$ into $A=PA_BP^{-1}$. Read right to left: read the recipe, scale it, rebuild the vector. With $P=\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}$ and $P^{-1}=\tfrac12\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}$:  
> $A=\begin{bmatrix}2&-1\quad 2&1\end{bmatrix}\cdot\tfrac12\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}=\begin{bmatrix}0.5&1.5\quad 1.5&0.5\end{bmatrix}.$
>
> - Test: $A(1,1)=(2,2)$ ✓ and $A(1,-1)=(-1,1)$ ✓.
> - $A$ came out symmetric. That is no accident, because $\mathbf b_1\perp\mathbf b_2$.
>
> **(c)** The unit circle becomes an ellipse with semi-axis 2 along $(1,1)$ and semi-axis 1 along $(1,-1)$. Since $\det A=0.25-2.25=-2$, the motion reverses orientation (from the $-1$ eigenvalue) and scales area by 2. The trace is $1=2+(-1)$. ✓
>
> *Units blended:* change of basis, diagonalization read backwards, symmetric-matrix geometry.

> [!question] Problem 4: Sort the matrices  
> For each matrix, decide: (i) Is it diagonalizable over the reals? (ii) Does it have a $QDQ^T$ form? (iii) Does $A^n\mathbf x_0$ settle into a single direction for a typical starting vector?
>
> $$
> M_1=\begin{bmatrix}3&1\\0&3\end{bmatrix},\quad M_2=\begin{bmatrix}0&1\\1&0\end{bmatrix},\quad M_3=\begin{bmatrix}0&-1\\1&0\end{bmatrix},\quad M_4=\begin{bmatrix}2&0\\0&2\end{bmatrix}
> $$

> [!check]- Answer & Why  
> **$M_1$:** (i) No. The only eigenvalue is 3, and $M_1-3I=\begin{bmatrix}0&1\quad 0&0\end{bmatrix}$ has a null space of dimension 1. That is one eigenvector line, not two. (ii) No, since it is not symmetric. (iii) The shortcut $PD^nP^{-1}$ is unavailable, so this question is outside our tools.
>
> **$M_2$:** (i) Yes. (ii) Yes, because it is symmetric with $\lambda=1$ along $(1,1)$ and $\lambda=-1$ along $(1,-1)$. (iii) **No.** The tie $\lvert1\rvert=\lvert-1\rvert$ means no dominant piece. For example, $(1,0)\to(0,1)\to(1,0)\to\cdots$ alternates forever at a steady size.
>
> **$M_3$:** (i) No. Here $\lambda^2+1=0$ has no real roots, because a 90° rotation leaves no direction unchanged. (ii) No. (iii) No; the vector keeps rotating.
>
> **$M_4$:** (i) Yes, since it is already diagonal. (ii) Yes. *Every* nonzero vector is an eigenvector, so *any* orthonormal pair works for $Q$. (iii) There is no single settling direction, because the eigenvalues tie. Every vector simply keeps its own direction and doubles each step.
>
> *Lesson:* "Repeated eigenvalue" decides nothing on its own ($M_1$ fails, $M_4$ passes), and "diagonalizable" does not guarantee a settling direction ($M_2$).
>
> *Units blended:* diagonalizability boundary, symmetric matrices, long-run behavior.

### Novel Transfer Challenge

> [!question] The rubber sheet  
> A sheet of rubber is stretched by a linear map $A$. An engineer reports three facts:
>
> 1. Drawn circles become ellipses whose axes are the **45° line** and the **−45° line**, with semi-axes **4** and **1** respectively.
> 2. A marker at $(1,1)$ lands at $(4,4)$.
> 3. The stretch **preserves orientation**: clockwise stays clockwise.
>
> You have not seen a problem quite like this before. Use the chapter's tools to:  
> (a) Explain why facts 1–3 together pin down the eigenvalues completely, including their signs, and reconstruct $A$.  
> (b) Find the matrix that **undoes** the stretch, without using the $2\times2$ inverse formula.  
> (c) The "undo" machine is applied over and over to the point $(2,0)$. Where does it end up in the long run, and why is this different from repeatedly applying $A$?

> [!check]- Answer & Why  
> **(a)** Perpendicular ellipse axes point to a symmetric $A=QDQ^T$, with $\mathbf q_1=\tfrac1{\sqrt2}(1,1)$ and $\mathbf q_2=\tfrac1{\sqrt2}(1,-1)$. The semi-axes give only $\lvert\lambda_1\rvert=4$ and $\lvert\lambda_2\rvert=1$, so the signs are still unknown.
>
> - Fact 2 says $A(1,1)=4(1,1)$, so $\lambda_1=+4$.
> - Fact 3 says $\det A=\lambda_1\lambda_2>0$, so $\lambda_2=+1$.
>
> Without fact 2, the pair $(-4,-1)$ would also pass fact 3, so all three facts are needed. The reconstruction is:  
> $A=QDQ^T=\begin{bmatrix}2.5&1.5\quad 1.5&2.5\end{bmatrix}.$
>
> - Check: $A(1,1)=(4,4)$ ✓, $A(1,-1)=(1,-1)$ ✓, $\det A=6.25-2.25=4=4\cdot1$ ✓.
>
> **(b)** Undoing a stretch means un-stretching each eigen-direction. Keep the same $Q$ and replace each $\lambda$ with $1/\lambda$:  
> $A^{-1}=Q\begin{bmatrix}1/4&0\quad 0&1\end{bmatrix}Q^T=\begin{bmatrix}5/8&-3/8\quad -3/8&5/8\end{bmatrix}.$
>
> - Check: row 1 of $A$ times column 1 is $\tfrac{12.5-4.5}{8}=1$, and row 1 times column 2 is $\tfrac{-7.5+7.5}{8}=0$. ✓
> - Why this works: $A^{-1}$ is just the power formula with $n=-1$, and $Q^T=Q^{-1}$ means no inverse computation is needed at all.
>
> **(c)** Split the starting point along the eigenvectors: $(2,0)=1\cdot(1,1)+1\cdot(1,-1)$. Then  
> $A^{-n}(2,0)=(1/4)^n(1,1)+1^n(1,-1)\;\longrightarrow\;(1,-1).$
>
> Under $A$, the dominant eigenvalue is 4, so points race outward along $(1,1)$. Under $A^{-1}$, the dominance **swaps**: the largest eigenvalue in absolute value is now $1$, which belongs to the $(1,-1)$ direction. And because that eigenvalue is exactly 1, the point does not just settle into a *direction*. It settles at the *point* $(1,-1)$ itself, the shadow of $(2,0)$ on the unstretched axis. The $(1,1)$ piece shrinks away at rate $(1/4)^n$.
>
> **Geometric sentence:** The undo map squeezes the 45° direction by a factor of 4 and leaves the −45° direction alone. It shrinks areas to $\tfrac14$, preserves orientation, and repeated use collapses every point onto the −45° line.
>
> *Units synthesized:* symmetric decomposition and its geometry, the determinant sign, orthogonal inverses, powers (extended to $n=-1$), and the dominant-eigenvalue boundary.
