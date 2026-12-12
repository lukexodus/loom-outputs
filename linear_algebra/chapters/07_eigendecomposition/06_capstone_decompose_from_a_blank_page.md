## Capstone: Decompose from a Blank Page

### Advance Organizer

**Where you are.** This is the last unit of the curriculum. You have met every tool already. Here you use them together, with no hints about which one to reach for.

**Two ideas to refresh.**

- *Matrix powers (ch07.it03):* if $A = PDP^{-1}$ with $D$ diagonal, then $A^n = PD^nP^{-1}$. Repeated multiplication becomes raising a few numbers to a power.
- *Symmetric matrices (ch07.it05):* if $A^T = A$, the eigenvalues are real and the eigenvectors can be chosen perpendicular. This gives $A = QDQ^T$, where $Q$ is an orthogonal matrix (its columns are perpendicular unit vectors, so $Q^T = Q^{-1}$).

**The problem this unit solves.** Someone hands you an unseen square matrix. You must decide which decomposition fits, or whether none does. Then you must derive it by hand, verify it, and explain what the matrix does to the plane. This unit introduces two skills:

1. **Choosing a decomposition:** a short decision procedure that uses the matrix's structure.
2. **End-to-end derivation and verification:** a complete pipeline that ends in a check and a geometric sentence, not in a calculation.

> [!question] Entry Prediction  
> Two matrices both have trace 6 and determinant 9:
>
> $$
> S=\begin{bmatrix}3&0\\0&3\end{bmatrix},\qquad T=\begin{bmatrix}3&1\\0&3\end{bmatrix}.
> $$
>
> Without computing anything else, predict: can both be written as $PDP^{-1}$? Commit to a yes or no, and say which quantity you would need to look at.

> [!check]- Answer & Why  
> **Only $S$ can.** Both have characteristic polynomial $(\lambda-3)^2$, so both have the single eigenvalue 3 repeated. The polynomial cannot tell them apart, so you must count independent eigenvectors.
>
> - For $S$: $S-3I$ is the zero matrix, so every vector is an eigenvector. The eigenspace is 2-dimensional. $S$ is already diagonal.
> - For $T$: $T-3I=\begin{bmatrix}0&1\quad 0&0\end{bmatrix}$. Solving gives $y=0$, so the only eigenvectors are multiples of $(1,0)$. That is one direction, and $P$ needs two independent columns. $T$ is defective.
>
> Eigenvalues alone do not decide diagonalizability. The size of each eigenspace does.

---

### Concrete-to-Abstract Model

#### Grounded case

Take $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$. Feed it a few test vectors:

| Input | Output | What happened |
| --- | --- | --- |
| $(1,1)$ | $(5,5)$ | Same direction, stretched ×5 |
| $(1,-2)$ | $(2,-4)$ | Same direction, stretched ×2 |
| $(1,0)=\mathbf e_1$ | $(4,2)$ | Direction changed |

Two special directions survive unturned. Every other vector gets pulled toward them. These special directions are the eigenvectors. The picture below shows them.

#### Representational picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 300" width="340" role="img">  
<title>Eigen-directions of A = [[4,1],[2,3]] (svg_diagram)</title>  
<line x1="10" y1="150" x2="290" y2="150" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="150" y1="10" x2="150" y2="290" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="30" y1="270" x2="270" y2="30" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="90" y1="30" x2="210" y2="270" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="150" y1="150" x2="180" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<line x1="150" y1="150" x2="270" y2="90" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="262" y="22" text-anchor="end" font-size="11" fill="currentColor">stretch ×5 along (1,1)</text>  
<text x="160" y="288" font-size="11" fill="currentColor">stretch ×2 along (1,−2)</text>  
<text x="176" y="168" font-size="11" fill="currentColor">e₁</text>  
<text x="275" y="95" font-size="11" fill="currentColor">Ae₁ = (4,2)</text>  
</svg>

The dashed lines are the eigen-directions. The arrow $\mathbf e_1$ lies on neither line, and its image $A\mathbf e_1$ lands somewhere new. Along each dashed line, though, $A$ acts as a simple stretch.

#### Abstract structure: the choice procedure

```mermaid
flowchart TD
  S["Square matrix A"] --> Q1{"Is A symmetric? (Aᵀ = A)"}
  Q1 -- "yes" --> R1["Use A = Q D Qᵀ. Real eigenvalues and perpendicular eigenvectors are guaranteed"]
  Q1 -- "no" --> Q2{"Does the characteristic polynomial have only real roots?"}
  Q2 -- "no" --> R2["No real eigen-decomposition (rotation-like)"]
  Q2 -- "yes" --> Q3{"Do the eigenspaces supply n independent eigenvectors?"}
  Q3 -- "yes" --> R3["Use A = P D P⁻¹"]
  Q3 -- "no" --> R4["Defective: no diagonalization"]
```

**Invariant.** Every decomposition is a change of coordinates in which the motion becomes pure stretching. The choice depends on two questions. Do enough independent stretch directions exist? Can they be made perpendicular? Symmetry guarantees both answers are yes. For other matrices you must check.

---

### Worked -> Faded Practice + Misconception Repair

#### Fully worked example: $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$

**Step 0, choose.** $A^T=\begin{bmatrix}4&2\quad 1&3\end{bmatrix}\neq A$, so $A$ is not symmetric. We follow the "no" branch and plan for $PDP^{-1}$, provided real roots and enough eigenvectors exist.

**Step 1, eigenvalues.** The trace is $4+3=7$ and the determinant is $4\cdot3-1\cdot2=10$. So $\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)=0$, giving $\lambda=5$ and $\lambda=2$. Both are real and distinct, which guarantees two independent eigenvectors.

**Step 2, eigenvectors.** Find the null space of $A-\lambda I$ for each eigenvalue.

- $\lambda=5$: $\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$ gives $-x+y=0$, so $\mathbf v_1=(1,1)$.
- $\lambda=2$: $\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$ gives $2x+y=0$, so $\mathbf v_2=(1,-2)$.

**Step 3, assemble.** Put the eigenvectors in the columns of $P$ and the eigenvalues, in the same order, on the diagonal of $D$:

$$
P=\begin{bmatrix}1&1\\1&-2\end{bmatrix},\quad D=\begin{bmatrix}5&0\\0&2\end{bmatrix},\quad \det P=-3,\quad P^{-1}=\tfrac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}.
$$

**Step 4, verify.** Check $AP=PD$, which avoids using $P^{-1}$:

$$
AP=\begin{bmatrix}5&2\\5&-4\end{bmatrix}=PD.\ \checkmark
$$

As a second check, compute $A^3$ two ways. Directly, $A^2=\begin{bmatrix}18&7\quad 14&11\end{bmatrix}$ and $A^3=\begin{bmatrix}86&39\quad 78&47\end{bmatrix}$. Via the decomposition, $PD^3P^{-1}=\tfrac13\begin{bmatrix}258&117\quad 234&141\end{bmatrix}=\begin{bmatrix}86&39\quad 78&47\end{bmatrix}$. The two results agree. $\checkmark$

**Step 5, say the geometry.** $A$ stretches by 5 along the line through $(1,1)$ and by 2 along the line through $(1,-2)$. Areas scale by $5\cdot2=10=\det A$. The sign is positive, so there is no flip. The two stretch directions are not perpendicular, because $(1,1)\cdot(1,-2)=-1$. That is why $Q^T$ cannot replace $P^{-1}$ here.

#### Faded example: a symmetric matrix

> [!question] Faded Step  
> Let $M=\begin{bmatrix}5&2\quad 2&2\end{bmatrix}$. The choice and the eigenvalues are done for you.
>
> - **Step 0:** $M^T=M$, so use $M=QDQ^T$.
> - **Step 1:** trace 7 and determinant 6 give $\lambda=6$ and $\lambda=1$.
> - **Step 2a:** for $\lambda=6$, an eigenvector is $(2,1)$.
>
> **Your turn:** (a) find an eigenvector for $\lambda=1$, (b) normalize both to unit length, (c) write $Q$ and $D$, (d) verify one eigenpair, (e) state the geometry in one sentence.

> [!check]- Answer & Why  
> (a) $M-I=\begin{bmatrix}4&2\quad 2&1\end{bmatrix}$ gives $4x+2y=0$, so $(1,-2)$. Check: $(2,1)\cdot(1,-2)=0$. The eigenvectors are perpendicular, as symmetry guarantees.  
> (b) Both have length $\sqrt5$, so divide each by $\sqrt5$.  
> (c) $Q=\tfrac1{\sqrt5}\begin{bmatrix}2&1\quad 1&-2\end{bmatrix}$ and $D=\begin{bmatrix}6&0\quad 0&1\end{bmatrix}$. This $Q$ happens to equal its own transpose. That is a coincidence of this example, not a rule.  
> (d) $M(1,-2)=(5-4,\,2-4)=(1,-2)=1\cdot(1,-2)$. $\checkmark$  
> (e) $M$ stretches by 6 along $(2,1)$ and leaves the perpendicular direction $(1,-2)$ unchanged in length. The unit circle becomes an ellipse with semi-axes 6 and 1 lying along those two directions, and areas scale by 6.

#### Faded method selection

> [!question] Faded Step  
> For each matrix, follow the choice procedure and name the outcome. Do not compute full eigenvectors.
>
> $$
> \text{(i) }\begin{bmatrix}1&2\\2&1\end{bmatrix}\qquad\text{(ii) }\begin{bmatrix}0&-1\\1&0\end{bmatrix}\qquad\text{(iii) }\begin{bmatrix}3&1\\0&3\end{bmatrix}
> $$

> [!check]- Answer & Why  
> (i) Symmetric, so use $QDQ^T$. The eigenvalues are 3 and $-1$, with perpendicular eigenvectors $(1,1)$ and $(1,-1)$.  
> (ii) Not symmetric. The characteristic polynomial is $\lambda^2+1$, which has no real roots. This is a 90° rotation, so no real direction is left unturned. No real decomposition exists.  
> (iii) Not symmetric. The roots are real, but $\lambda=3$ is repeated with only a one-dimensional eigenspace. It is defective, so no $PDP^{-1}$ exists.

#### Misconception repair

**The tempting belief:** "If my arithmetic is right and $AP=PD$ checks out, I understand the matrix."

> [!question] Diagnose the Claim  
> A student correctly finds $D=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$ for the matrix $A$ above and verifies $AP=PD$. They then write: "So $A$ stretches the $x$-direction by 5 and the $y$-direction by 2." The arithmetic is flawless. What is wrong, and how can you test it with one vector?

> [!check]- Answer & Why  
> The claim describes $D$, not $A$. $D$ acts in *eigen-coordinates*, the coordinates measured along $\mathbf v_1$ and $\mathbf v_2$. The standard axes are not the stretch directions of $A$. Test: if $A$ stretched the $x$-axis by 5, then $A\mathbf e_1$ would be $(5,0)$. It is actually $(4,2)$. A correct calculation only certifies the numbers. Understanding the geometry means saying which directions are stretched, by how much, and in which coordinate system.

---

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In one or two sentences, explain why a symmetric matrix lets you use $Q^T$ in place of $P^{-1}$, and what geometric fact makes this possible.

> [!check]- Answer & Why  
> For a symmetric matrix the eigenvectors can be chosen perpendicular. Scaled to length 1, they form an orthonormal basis, so the matrix $Q$ of these columns satisfies $Q^TQ=I$. That means $Q^T=Q^{-1}$, and the costly inverse reduces to a transpose. For a non-symmetric matrix the eigenvectors are generally not perpendicular, so $P^TP\neq I$ and the shortcut fails.

> [!question] Novel Application  
> Let $B=\begin{bmatrix}1&4\quad 0&3\end{bmatrix}$.  
> (a) Which decomposition does the choice procedure select, and why?  
> (b) Find $P$ and $D$.  
> (c) Write $B^n\begin{bmatrix}0\quad 1\end{bmatrix}$ in closed form. Describe what happens to its direction as $n$ grows.

> [!check]- Answer & Why  
> (a) $B^T\neq B$, so $QDQ^T$ is off the table. The characteristic polynomial is $(1-\lambda)(3-\lambda)$, which has real, distinct roots 1 and 3. That guarantees two independent eigenvectors, so use $PDP^{-1}$.  
> (b) For $\lambda=1$: $B-I=\begin{bmatrix}0&4\quad 0&2\end{bmatrix}$ gives $y=0$, so $(1,0)$. For $\lambda=3$: $B-3I=\begin{bmatrix}-2&4\quad 0&0\end{bmatrix}$ gives $x=2y$, so $(2,1)$. Then $P=\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ and $D=\begin{bmatrix}1&0\quad 0&3\end{bmatrix}$.  
> (c) Write $(0,1)$ in eigen-coordinates: $(0,1)=-2(1,0)+1(2,1)$. Each eigen-direction scales by its own eigenvalue power, so $B^n(0,1)=-2\cdot1^n(1,0)+3^n(2,1)=(2\cdot3^n-2,\;3^n)$. Check at $n=1$: $B(0,1)=(4,3)$ and the formula gives $(6-2,\,3)=(4,3)$. $\checkmark$ As $n$ grows, the $3^n$ term dominates. The vector's direction approaches the dominant eigenvector $(2,1)$, while its length grows without bound.

---

### Retention Anchors

**Core primitives**

- Eigenpair: $A\mathbf v=\lambda\mathbf v$ with $\mathbf v\neq\mathbf 0$. Find it from $\det(A-\lambda I)=0$, then take the null space of $A-\lambda I$.
- $PDP^{-1}$ needs $n$ independent eigenvectors. $QDQ^T$ needs symmetry.
- Verify with $AP=PD$ or an eigenpair test, and add a second check such as $A^n$ or $\det A=\prod\lambda$.

**Causal edges**

- Symmetry $\Rightarrow$ real eigenvalues and perpendicular eigenvectors $\Rightarrow$ $Q^T=Q^{-1}$.
- Enough independent eigenvectors $\Rightarrow$ $P$ is invertible $\Rightarrow$ $A^n=PD^nP^{-1}$ $\Rightarrow$ dominant eigenvalue controls the long-run direction.
- $D$ describes the motion in eigen-coordinates. $P$ and $P^{-1}$ translate to and from standard coordinates.

**Boundary conditions**

- Repeated eigenvalue: look at the eigenspace size, not just the root. $S$ passes and $T$ fails in the entry example.
- No real roots (rotation-like): there is no real decomposition.
- Non-symmetric: the stretch directions need not be perpendicular, so do not use $Q^T$.
- A correct calculation is not the finish line. End every derivation with a geometric sentence naming the directions, the factors, and the area scale $\det A$.
