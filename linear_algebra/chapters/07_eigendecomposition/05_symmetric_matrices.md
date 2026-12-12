## Symmetric Matrices

### Advance Organizer

**Where you are.** This is Chapter 7 of 8, unit 52 of 53. In *Diagonalization* you wrote $A = PDP^{-1}$, where the columns of $P$ are eigenvectors and $D$ is a diagonal matrix of eigenvalues. In *Orthonormal Bases and Orthogonal Matrices* you met $Q$, a matrix whose columns are perpendicular unit vectors, so that $Q^T = Q^{-1}$.

**The problem this unit solves.** Diagonalizing a general matrix has two costs:

- The eigenvalues might not be real numbers. A 90° rotation has none (*Directions That Do Not Turn*).
- You must compute $P^{-1}$ by hand.

For one family of matrices, both costs disappear.

**Definition.** A matrix is **symmetric** when $A^T = A$. Row $i$, column $j$ holds the same number as row $j$, column $i$, so the table of numbers is a mirror image across the main diagonal. For example, $\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ is symmetric, and $\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$ is not.

**Four new ideas, each with a reason:**

1. **Real eigenvalues:** a symmetric $2\times2$ matrix always has real eigenvalues, because its discriminant cannot be negative.
2. **Perpendicular eigenvectors:** eigenvectors with different eigenvalues are at right angles to each other.
3. **$A = QDQ^T$:** $Q^{-1}$ becomes a free transpose.
4. **Circle to ellipse:** the unit circle becomes an ellipse whose axes lie along the eigenvectors.

> [!question] Entry Prediction  
> Let $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$. By hand, $A\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}3\quad 3\end{pmatrix}$ and $A\begin{pmatrix}1\quad -1\end{pmatrix}=\begin{pmatrix}1\quad -1\end{pmatrix}$, so each direction is only stretched, never turned.
>
> Before reading on, commit to two predictions:  
> (a) What is the angle between the directions $(1,1)$ and $(1,-1)$?  
> (b) The unit circle is made of all vectors of length 1. What shape do you expect $A$ to turn it into, and along which directions is it longest and shortest?

> [!check]- Answer & Why  
> (a) The dot product is $1\cdot1+1\cdot(-1)=0$, so the directions are **perpendicular**. The rest of the unit shows this is no coincidence.
>
> (b) The circle becomes an **ellipse** (an oval). It is stretched by 3 along $(1,1)$ and by 1 along $(1,-1)$, so the long axis points along $(1,1)$ and the short axis along $(1,-1)$. A matrix moves every point on a line through the origin by the same stretch factor. The two special directions are where that factor is simplest, so they should set the ellipse's axes.

### Concrete-to-Abstract Model

#### Step 1: The grounded case

For $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ we found two eigenvector directions:

| Direction | $A\cdot$direction | Eigenvalue |
| --- | --- | --- |
| $(1,1)$ | $(3,3)$ | $3$ |
| $(1,-1)$ | $(1,-1)$ | $1$ |

Test a direction that is not special: $A(1,0)=(2,1)$, which has length $\sqrt5\approx2.24$. That lies between the shortest stretch (1) and the longest (3), as an ellipse would require.

#### Step 2: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300" width="400" role="img" aria-labelledby="ellipse-title">  
 <title id="ellipse-title">Unit circle mapped to an ellipse by the symmetric matrix with rows (2,1) and (1,2) (svg_diagram)</title>  
 <line x1="20" y1="150" x2="380" y2="150" stroke="currentColor" stroke-opacity="0.25" />  
 <line x1="200" y1="20" x2="200" y2="280" stroke="currentColor" stroke-opacity="0.25" />  
 <circle cx="200" cy="150" r="40" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <ellipse cx="200" cy="150" rx="120" ry="40" fill="none" stroke="currentColor" stroke-width="2" transform="rotate(-45 200 150)" />  
 <line x1="200" y1="150" x2="283" y2="67" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="200" y1="150" x2="226" y2="176" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <path d="M209.9 140.1 L219.8 150 L209.9 159.9" fill="none" stroke="currentColor" />  
 <text x="290" y="62" font-size="13" fill="currentColor">3 · q₁ (direction (1,1))</text>  
 <text x="234" y="196" font-size="13" fill="currentColor">1 · q₂ (direction (1,−1))</text>  
 <text x="14" y="26" font-size="12" fill="currentColor">dashed: unit circle</text>  
 <text x="14" y="44" font-size="12" fill="currentColor">solid: its image under A</text>  
</svg>

The small square marks the right angle between the two axes. The ellipse is the circle stretched by 3 along $q_1$ and by 1 along $q_2$. Here $q_1,q_2$ are the unit-length versions of the eigenvectors.

#### Step 3a: Why the eigenvalues are real

Take any symmetric $A=\begin{pmatrix}a&b\quad b&d\end{pmatrix}$. Its characteristic polynomial is

$$
\det(A-\lambda I)=(a-\lambda)(d-\lambda)-b^2=\lambda^2-(a+d)\lambda+(ad-b^2).
$$

Whether this quadratic has real roots depends on its discriminant:

$$
(a+d)^2-4(ad-b^2)=a^2-2ad+d^2+4b^2=(a-d)^2+4b^2.
$$

Both terms are squares, so the sum is never negative, and the roots are always real.

The mirror symmetry is what makes this work. For a general matrix $\begin{pmatrix}a&b\quad c&d\end{pmatrix}$ the discriminant is $(a-d)^2+4bc$. A rotation by 90° has $b=-1$ and $c=1$, so $4bc=-4$, and the discriminant is negative. Symmetry forces $c=b$, which turns $4bc$ into $4b^2$ and cannot go negative.

#### Step 3b: Why the eigenvectors are perpendicular

Let $Av=\lambda v$ and $Aw=\mu w$, with $\lambda\neq\mu$. Compute the number $(Av)\cdot w$ in two ways.

- **Way 1:** $(Av)\cdot w=\lambda\,(v\cdot w)$, because $Av=\lambda v$.
- **Way 2:** Write the dot product as $u^Tw$ and use the transpose of a product:  
  $(Av)\cdot w=(Av)^Tw=v^TA^Tw=v^TAw=v\cdot(Aw)=\mu\,(v\cdot w).$  
  The step $A^T=A$ is where symmetry is used.

Setting the two ways equal gives $\lambda(v\cdot w)=\mu(v\cdot w)$, so $(\lambda-\mu)(v\cdot w)=0$. By the zero-product property, and since $\lambda-\mu\neq0$, we get $v\cdot w=0$.

**Repeated eigenvalue.** For a symmetric $2\times2$ matrix, the discriminant $(a-d)^2+4b^2$ is zero only if $a=d$ and $b=0$. That means $A=aI$, where every vector is an eigenvector, so you may simply pick two perpendicular ones. Either way you get a perpendicular pair.

#### Step 4: Assembling $A = QDQ^T$

Normalize the two perpendicular eigenvectors into unit vectors $q_1,q_2$. Put them in the columns of $Q$, and put the eigenvalues on the diagonal of $D$. From diagonalization, $AQ=QD$. Because the columns of $Q$ are orthonormal, $Q^{-1}=Q^T$, and multiplying by $Q^T$ on the right gives

$$
A=QDQ^T.
$$

```mermaid
flowchart LR
  X["vector x"] --> QT["Qᵀ: coordinates along q₁, q₂ (dot products)"]
  QT --> D["D: scale coordinate 1 by λ₁, coordinate 2 by λ₂"]
  D --> Q["Q: rebuild the vector from the new coordinates"]
  Q --> AX["Ax"]
```

Read the product right to left: $Q^T$ acts first. This is the "same motion in new coordinates" idea from *Diagonalization*, but now the translator $Q^T$ is just a transpose.

#### Step 5: From circle to ellipse

A point on the unit circle can be written $x=c_1q_1+c_2q_2$, where $c_1=x\cdot q_1$ and $c_2=x\cdot q_2$ are its coordinates in the $q$-frame. Because $q_1,q_2$ are orthonormal, $c_1^2+c_2^2=1$ is exactly the circle condition.

Then $Ax=\lambda_1c_1q_1+\lambda_2c_2q_2$. The new coordinates are $(u,v)=(\lambda_1c_1,\lambda_2c_2)$, so

$$
\left(\frac{u}{\lambda_1}\right)^2+\left(\frac{v}{\lambda_2}\right)^2=1,
$$

which is an ellipse with semi-axes $|\lambda_1|$ and $|\lambda_2|$ along $q_1$ and $q_2$.

**Invariant:** a symmetric matrix is a perpendicular pair of pure stretches. A negative eigenvalue also flips the direction along its axis.

### Worked → Faded Practice + Misconception Repair

#### Worked example: full decomposition of $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$

1. **Characteristic polynomial.** $\det(A-\lambda I)=(2-\lambda)^2-1=(1-\lambda)(3-\lambda)$. *Why:* we need the $\lambda$ that make $A-\lambda I$ collapse. Keeping the factored form shows the roots at once.
2. **Eigenvalues.** $\lambda=1$ and $\lambda=3$. *Check:* the trace is $4=1+3$ and the determinant is $3=1\cdot3$.
3. **Eigenvector for $\lambda=3$.** $A-3I=\begin{pmatrix}-1&1\quad 1&-1\end{pmatrix}$ gives $-x+y=0$, so $v=(1,1)$.
4. **Eigenvector for $\lambda=1$.** $A-I=\begin{pmatrix}1&1\quad 1&1\end{pmatrix}$ gives $x+y=0$, so $w=(1,-1)$.
5. **Perpendicular check.** $v\cdot w=1-1=0$. *Why we expect this:* $3\neq1$ and $A$ is symmetric.
6. **Normalize.** Each has length $\sqrt2$, so $q_1=\tfrac1{\sqrt2}(1,1)$ and $q_2=\tfrac1{\sqrt2}(1,-1)$.
7. **Assemble.** $Q=\tfrac1{\sqrt2}\begin{pmatrix}1&1\quad 1&-1\end{pmatrix}$ and $D=\begin{pmatrix}3&0\quad 0&1\end{pmatrix}$.
8. **Verify.** $QD=\tfrac1{\sqrt2}\begin{pmatrix}3&1\quad 3&-1\end{pmatrix}$, and multiplying by $Q^T=Q$ gives $\tfrac12\begin{pmatrix}4&2\quad 2&4\end{pmatrix}=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ ✓.
9. **Ellipse check.** $A(1,0)=(2,1)$ has $q$-coordinates $u=\tfrac3{\sqrt2}$ and $v=\tfrac1{\sqrt2}$. Then $(u/3)^2+v^2=\tfrac12+\tfrac12=1$ ✓.

#### Faded example: $B=\begin{pmatrix}3&2\quad 2&0\end{pmatrix}$

Steps 1 and 2 are done for you. $\det(B-\lambda I)=(3-\lambda)(-\lambda)-4=\lambda^2-3\lambda-4=(\lambda-4)(\lambda+1)$, so the eigenvalues are $4$ and $-1$. The trace is $3=4+(-1)$ and the determinant is $-4=4\cdot(-1)$ ✓.

> [!question] Faded Step  
> Finish the job:  
> (a) Find an eigenvector for each eigenvalue and confirm the two are perpendicular.  
> (b) Normalize them and write $Q$ and $D$.  
> (c) Describe the image of the unit circle. What does the negative eigenvalue do?

> [!check]- Answer & Why  
> (a) For $\lambda=4$, $B-4I=\begin{pmatrix}-1&2\quad 2&-4\end{pmatrix}$ gives $-x+2y=0$, so $v=(2,1)$. For $\lambda=-1$, $B+I=\begin{pmatrix}4&2\quad 2&1\end{pmatrix}$ gives $2x+y=0$, so $w=(1,-2)$. The dot product is $2\cdot1+1\cdot(-2)=0$ ✓. Test: $B(2,1)=(8,4)=4(2,1)$ and $B(1,-2)=(-1,2)=-1\cdot(1,-2)$.
>
> (b) Both have length $\sqrt5$. So $Q=\tfrac1{\sqrt5}\begin{pmatrix}2&1\quad 1&-2\end{pmatrix}$ and $D=\begin{pmatrix}4&0\quad 0&-1\end{pmatrix}$.
>
> (c) The result is an ellipse with semi-axis 4 along $(2,1)$ and semi-axis 1 along $(1,-2)$. The $-1$ sends $c_2q_2$ to $-c_2q_2$, so each point lands on the opposite side of the long axis. The outline is the same ellipse as for $|{-1}|=1$, but the plane is flipped, which matches $\det B=-4<0$.

#### Misconception repair

> [!question] "Every matrix has perpendicular eigenvectors."  
> A student claims this after seeing the examples above. Disprove it with $C=\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$, then say exactly which step of the Step 3b argument breaks.

> [!check]- Answer & Why  
> $\det(C-\lambda I)=(1-\lambda)(2-\lambda)$, so $\lambda=1$ or $\lambda=2$.
>
> - For $\lambda=1$: $C-I=\begin{pmatrix}0&1\quad 0&1\end{pmatrix}$ gives $y=0$, so $v=(1,0)$.
> - For $\lambda=2$: $C-2I=\begin{pmatrix}-1&1\quad 0&0\end{pmatrix}$ gives $x=y$, so $w=(1,1)$.
>
> Then $v\cdot w=1\neq0$, so the eigenvectors are not perpendicular, and the claim is false.
>
> The step that breaks is $v^TA^Tw=v^TAw$, which needs $A^T=A$. Here $C^T\neq C$, so $(Cv)\cdot w$ and $v\cdot(Cw)$ are different numbers, and no zero-product conclusion follows. Perpendicularity is a **consequence of symmetry**, not a property of eigenvectors in general.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In your own words, explain why a symmetric matrix with eigenvalues $5$ and $-2$ must have perpendicular eigenvectors. Name the single fact about the matrix that carries the argument, and say where in the argument it is used.

> [!check]- Answer & Why  
> Take eigenvectors $v$ for $5$ and $w$ for $-2$, and compute $(Av)\cdot w$ two ways. Using $Av=5v$ gives $5(v\cdot w)$. Moving $A$ across the dot product gives $v\cdot(Aw)=-2(v\cdot w)$. So $7(v\cdot w)=0$, which forces $v\cdot w=0$.
>
> The fact that carries it is $A^T=A$. It is used in the step that moves $A$ from one side of the dot product to the other, since $(Av)^Tw=v^TA^Tw=v^TAw$. Without it, the two sides differ and nothing forces $v\cdot w=0$.

> [!question] Novel Application  
> A symmetric $2\times2$ matrix $A$ has eigenvector $(1,2)$ with eigenvalue $5$, and its other eigenvalue is $-1$.  
> (a) Find a direction for the second eigenvector and justify it.  
> (b) Write $A$ as a single matrix with numbers.  
> (c) Describe the image of the unit circle.

> [!check]- Answer & Why  
> (a) The eigenvalues $5$ and $-1$ differ and $A$ is symmetric, so the second eigenvector is perpendicular to $(1,2)$. Take $(2,-1)$, since $1\cdot2+2\cdot(-1)=0$.
>
> (b) Both vectors have length $\sqrt5$, so $Q=\tfrac1{\sqrt5}\begin{pmatrix}1&2\quad 2&-1\end{pmatrix}$ and $D=\begin{pmatrix}5&0\quad 0&-1\end{pmatrix}$. Then $QD=\tfrac1{\sqrt5}\begin{pmatrix}5&-2\quad 10&1\end{pmatrix}$, and multiplying by $Q^T=Q$ gives
>
> $$
> A=\tfrac15\begin{pmatrix}1&12\\12&19\end{pmatrix}=\begin{pmatrix}\tfrac15&\tfrac{12}5\\[2pt]\tfrac{12}5&\tfrac{19}5\end{pmatrix}.
> $$
>
> Checks: $A$ is symmetric; the trace is $\tfrac{20}5=4=5+(-1)$; the determinant is $\tfrac{19-144}{25}=-5=5\cdot(-1)$; and $A(1,2)=(5,10)=5(1,2)$ ✓.
>
> (c) An ellipse with semi-axis 5 along $(1,2)$ and semi-axis 1 along $(2,-1)$, with points flipped across the long axis by the $-1$.

### Retention Anchors

**Core primitives**

- Symmetric means $A^T=A$, a mirror image across the diagonal.
- For $\begin{pmatrix}a&b\quad b&d\end{pmatrix}$, the discriminant is $(a-d)^2+4b^2\ge0$.
- $A=QDQ^T$ reads right to left: coordinates by dot products, then stretch, then rebuild.
- The unit circle becomes an ellipse with semi-axes $|\lambda_1|,|\lambda_2|$ along $q_1,q_2$.

**Causal edges**

- Symmetry gives $v^TA^Tw=v^TAw$, which gives $(\lambda-\mu)(v\cdot w)=0$, which gives perpendicular eigenvectors.
- Symmetry also gives $c=b$ in the discriminant $(a-d)^2+4bc$, so $4bc=4b^2\ge0$ and the eigenvalues are real.
- Perpendicular unit eigenvectors make $Q$ orthogonal, so $Q^{-1}=Q^T$ and the inverse costs nothing.

**Boundary conditions**

- Symmetric implies perpendicular eigenvectors; the claim does not hold for non-symmetric matrices, as $C=\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$ shows.
- The proof needs $\lambda\neq\mu$. A repeated eigenvalue in a symmetric $2\times2$ matrix means $A=aI$, where you choose a perpendicular pair yourself.
- A negative eigenvalue gives the same ellipse outline as its absolute value, but flips orientation, so $\det A<0$.
- The decomposition needs real, perpendicular unit eigenvectors, so a rotation by 90° (not symmetric, no real eigenvalues) has no such form.
