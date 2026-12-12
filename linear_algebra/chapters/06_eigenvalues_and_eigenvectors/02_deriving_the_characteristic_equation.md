## Deriving the Characteristic Equation

### Advance Organizer

**Where you are:** Chapter 6 of 8, second unit. You know what an eigenvector is. Now you will find the eigenvalues of a given matrix.

**The problem:** The equation $A\mathbf v=\lambda\mathbf v$ has two unknowns, the vector $\mathbf v$ and the number $\lambda$ (read "lambda"). This unit removes $\mathbf v$, so you can solve for $\lambda$ first.

**What you will reuse:**

- **Eigenvectors:** an eigenvector is a **nonzero** vector with $A\mathbf v=\lambda\mathbf v$, and $\lambda$ is its eigenvalue.
- **Identity matrix:** $I$ leaves every vector unchanged ($I\mathbf v=\mathbf v$), and matrices add, subtract and scale entry by entry.
- **Undoing a motion:** a square matrix can be undone (is invertible) exactly when its determinant is not zero.
- **Quadratic equations:** you can solve them by factoring or with the quadratic formula.

> [!question] Entry Prediction  
> A matrix $M$ sends some **nonzero** vector $\mathbf v$ to the zero vector $\mathbf 0$. Predict whether $\det M$ is zero or nonzero. Why?

> [!check]- Answer & Why  
> $\det M=0$. Every matrix sends $\mathbf 0$ to $\mathbf 0$. If $M$ also sends a nonzero $\mathbf v$ to $\mathbf 0$, two different inputs share one output. No "undo" matrix could know which input to return, so $M$ is not invertible, and its determinant is zero.

### Concrete-to-Abstract Model

#### A grounded case: measure the gap

Take

$$
A=\begin{bmatrix}4&1\\2&3\end{bmatrix}
$$

For a chosen number $\lambda$, compare two arrows: where $A$ sends $\mathbf v$, and where plain scaling by $\lambda$ sends it. The **gap** between them is $A\mathbf v-\lambda\mathbf v$. You want a nonzero $\mathbf v$ whose gap is zero.

The matrix that produces this gap is $A-\lambda I$ (justified below). It subtracts $\lambda$ from the diagonal entries only. Try some values:

| $\lambda$ | $A-\lambda I$ | $\det(A-\lambda I)$ | Can a nonzero $\mathbf v$ have zero gap? |
| --- | --- | --- | --- |
| $1$ | $\begin{bmatrix}3&1\quad 2&2\end{bmatrix}$ | $4$ | No |
| $2$ | $\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$ | $0$ | **Yes** |
| $3$ | $\begin{bmatrix}1&1\quad 2&0\end{bmatrix}$ | $-2$ | No |
| $5$ | $\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$ | $0$ | **Yes** |

#### The picture: collapse makes it possible

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 280" width="100%" style="max-width:500px" role="img" aria-label="Unit square under A minus lambda I for lambda 1 and lambda 2 (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Area versus collapse under A − λI (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.5">  
<line x1="25" y1="220" x2="220" y2="220" /><line x1="40" y1="235" x2="40" y2="45" />  
<line x1="285" y1="220" x2="480" y2="220" /><line x1="300" y1="235" x2="300" y2="45" />  
</g>  
<polygon points="40,220 160,140 200,60 80,140" fill="`#3b82f6`" fill-opacity="0.25" stroke="`#3b82f6`" />  
<g stroke-width="3" fill="none">  
<line x1="40" y1="220" x2="160" y2="140" stroke="`#3b82f6`" />  
<line x1="40" y1="220" x2="80" y2="140" stroke="`#f97316`" />  
<line x1="300" y1="220" x2="420" y2="100" stroke="`#888888`" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="300" y1="220" x2="380" y2="140" stroke="`#3b82f6`" stroke-width="6" />  
<line x1="300" y1="220" x2="340" y2="180" stroke="`#f97316`" stroke-width="3" />  
</g>  
<circle cx="160" cy="140" r="5" fill="`#3b82f6`" /><circle cx="80" cy="140" r="5" fill="`#f97316`" />  
<circle cx="380" cy="140" r="5" fill="`#3b82f6`" /><circle cx="340" cy="180" r="5" fill="`#f97316`" />  
<g fill="currentColor">  
<text x="40" y="25">λ = 1: area remains (det = 4)</text>  
<text x="285" y="25">λ = 2: collapse (det = 0)</text>  
<text x="165" y="150">(3, 2)</text><text x="48" y="132">(1, 2)</text>  
<text x="388" y="148">(2, 2)</text><text x="348" y="192">(1, 1)</text>  
<text x="40" y="265">Blue: first column. Orange: second. (svg_diagram)</text>  
</g>  
</svg>

At $\lambda=2$, the two columns lie on one line, and the square is flattened. The first column is twice the second, so $1(\text{column }1)-2(\text{column }2)=\mathbf 0$. A nonzero input really is sent to $\mathbf 0$.

#### The invariant: derive it for any square matrix

| Step | Statement | Why it is allowed |
| --- | --- | --- |
| 1 | $A\mathbf v=\lambda\mathbf v,\ \mathbf v\neq\mathbf 0$ | Definition of an eigenvector |
| 2 | $A\mathbf v-\lambda\mathbf v=\mathbf 0$ | Subtract $\lambda\mathbf v$ from both sides |
| 3 | $A\mathbf v-(\lambda I)\mathbf v=\mathbf 0$ | $\lambda\mathbf v=\lambda(I\mathbf v)=(\lambda I)\mathbf v$ |
| 4 | $(A-\lambda I)\mathbf v=\mathbf 0$ | Distributivity: factor out $\mathbf v$ on the right |
| 5 | $A-\lambda I$ is not invertible | See below |
| 6 | $\det(A-\lambda I)=0$ | Not invertible means zero determinant |

**Why step 5 holds:** suppose $A-\lambda I$ had an inverse. Applying it to both sides of step 4 would give $\mathbf v=\mathbf 0$. That contradicts $\mathbf v\neq\mathbf 0$.

**Why it also works backwards:** if $\det(A-\lambda I)=0$, the columns of $A-\lambda I$ are linearly dependent. So some combination of them, with weights not all zero, gives $\mathbf 0$. Those weights form a nonzero $\mathbf v$ with $(A-\lambda I)\mathbf v=\mathbf 0$, which means $A\mathbf v=\lambda\mathbf v$.

Therefore:

$$
\lambda \text{ is an eigenvalue of } A \iff \det(A-\lambda I)=0
$$

The symbol $\iff$ means each side guarantees the other.

#### Two names

A **polynomial** is a sum of terms made of numbers times whole-number powers of a variable, such as $\lambda^2-7\lambda+10$.

- The expression $\det(A-\lambda I)$ is the **characteristic polynomial** of $A$.
- The equation $\det(A-\lambda I)=0$ is the **characteristic equation**. Its solutions are the eigenvalues.

For a $2\times2$ matrix:

$$
\det\begin{bmatrix}a-\lambda&b\\c&d-\lambda\end{bmatrix}=(a-\lambda)(d-\lambda)-bc
$$

The product $(a-\lambda)(d-\lambda)$ contains $\lambda^2$, so you get a quadratic. For the matrix $A$ above:

$$
(4-\lambda)(3-\lambda)-2=\lambda^2-7\lambda+10=(\lambda-2)(\lambda-5)
$$

The solutions are $\lambda=2$ and $\lambda=5$, matching the two collapses in the table.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Find the eigenvalues of $B=\begin{bmatrix}1&2\quad 3&2\end{bmatrix}$.

| Step | Work | Reason |
| --- | --- | --- |
| Subtract on the diagonal | $B-\lambda I=\begin{bmatrix}1-\lambda&2\quad 3&2-\lambda\end{bmatrix}$ | $\lambda I$ has zeros off the diagonal |
| Take the determinant | $(1-\lambda)(2-\lambda)-(2)(3)=0$ | A collapse is required |
| Expand | $2-3\lambda+\lambda^2-6=0$ | Distributive property |
| Combine like terms | $\lambda^2-3\lambda-4=0$ | Standard quadratic form |
| Factor | $(\lambda-4)(\lambda+1)=0$ | Product $-4$, sum $-3$ |
| Solve | $\lambda=4$ or $\lambda=-1$ | Zero-product property |

**Self-check:** substitute each value back into the matrix.

- $B-4I=\begin{bmatrix}-3&2\quad 3&-2\end{bmatrix}$ has determinant $6-6=0$.
- $B-(-1)I=\begin{bmatrix}2&2\quad 3&3\end{bmatrix}$ has determinant $6-6=0$.

#### Faded example 1: finish the calculation

> [!question] Complete the steps  
> For $C=\begin{bmatrix}5&2\quad 2&2\end{bmatrix}$, the setup is $(5-\lambda)(2-\lambda)-4=0$. Expand, solve, and check one answer.

> [!check]- Answer & Why  
> Expanding gives $10-7\lambda+\lambda^2-4=0$, so $\lambda^2-7\lambda+6=0$.
>
> Factoring gives $(\lambda-1)(\lambda-6)=0$, so $\lambda=1$ or $\lambda=6$.
>
> Check $\lambda=1$: $C-I=\begin{bmatrix}4&2\quad 2&1\end{bmatrix}$, with determinant $4-4=0$. The collapse confirms that $1$ is an eigenvalue.

#### Faded example 2: set it up yourself

> [!question] Find both eigenvalues  
> $D=\begin{bmatrix}2&1\quad 1&1\end{bmatrix}$. Choose a method for solving the quadratic.

> [!check]- Answer & Why  
> $\det(D-\lambda I)=(2-\lambda)(1-\lambda)-1=\lambda^2-3\lambda+1$.
>
> This does not factor with whole numbers, so use the quadratic formula. The discriminant is $(-3)^2-4(1)(1)=5$, giving
>
> $$
> \lambda=\frac{3+\sqrt5}{2}\quad\text{or}\quad\lambda=\frac{3-\sqrt5}{2}
> $$
>
> Eigenvalues do not have to be whole numbers. The characteristic equation still finds them.

#### Misconception repair: "$A\mathbf v-\lambda\mathbf v=(A-\lambda)\mathbf v$"

[Inference] This is a tempting slip because it looks like ordinary factoring. However, $A-\lambda$ asks you to subtract a single number from a $2\times2$ matrix. Matrix subtraction needs two matrices of the same shape, so the expression is undefined.

> [!question] Test the tempting repair  
> Someone reads $A-2$ as "subtract $2$ from **every** entry." Using $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$ and $\mathbf v=(1,0)$, compare that result with the true value of $A\mathbf v-2\mathbf v$.

> [!check]- Answer & Why  
> The true value is $A\mathbf v-2\mathbf v=(4,2)-(2,0)=(2,2)$.
>
> Subtracting from every entry gives $\begin{bmatrix}2&-1\quad 0&1\end{bmatrix}\mathbf v=(2,0)$, which is **wrong**.
>
> The correct matrix is $A-2I=\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$, and it gives $(2,2)$.
>
> Scaling by $2$ is the matrix $2I=\begin{bmatrix}2&0\quad 0&2\end{bmatrix}$. Its off-diagonal zeros leave those entries of $A$ unchanged.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without calculating, explain why an eigenvalue must make $\det(A-\lambda I)$ zero. Say where $\mathbf v\neq\mathbf 0$ is used.

> [!check]- Answer & Why  
> Rewrite $A\mathbf v=\lambda\mathbf v$ as $(A-\lambda I)\mathbf v=\mathbf 0$. Because $\mathbf v\neq\mathbf 0$, the matrix $A-\lambda I$ sends a nonzero input to the same place as the zero input. That cannot be undone, so its determinant is zero.
>
> Without the nonzero condition there is no conclusion: $(A-\lambda I)\mathbf 0=\mathbf 0$ is true for every $\lambda$.

> [!question] 2. Work in reverse  
> Find $k$ so that $E=\begin{bmatrix}k&2\quad 3&1\end{bmatrix}$ has $4$ as an eigenvalue.

> [!check]- Answer & Why  
> The number $4$ is an eigenvalue exactly when $\det(E-4I)=0$:
>
> $$
> \det\begin{bmatrix}k-4&2\\3&-3\end{bmatrix}=-3(k-4)-6=6-3k=0
> $$
>
> So $k=2$. Here $\lambda$ was known and a matrix entry was unknown, but the collapse condition is the same.

> [!question] 3. Connect to undoing  
> A $2\times2$ matrix $F$ cannot be undone. Name one eigenvalue it must have, and justify it.

> [!check]- Answer & Why  
> It must have the eigenvalue $0$. Since $F$ is not invertible, $\det F=0$. Also $F-0I=F$, so $\det(F-0I)=0$. This means some nonzero $\mathbf v$ satisfies $F\mathbf v=0\mathbf v=\mathbf 0$.

### Retention Anchors

**Core primitives**

- $A\mathbf v=\lambda\mathbf v$ with $\mathbf v\neq\mathbf 0$
- $A-\lambda I$: subtract $\lambda$ from the diagonal entries only
- Characteristic polynomial: $\det(A-\lambda I)$
- Characteristic equation: $\det(A-\lambda I)=0$

**Causal chain**

Zero gap for a nonzero vector → $(A-\lambda I)\mathbf v=\mathbf 0$ → not invertible → determinant zero → solve for $\lambda$

**Boundary conditions**

- $A$ must be square, so that $A-\lambda I$ is defined for the equation $A\mathbf v=\lambda\mathbf v$.
- The vector $\mathbf v$ cannot be zero, but the number $\lambda$ can be zero.
- Set $\det(A-\lambda I)$ to zero, not $\det A$.
- Solving the characteristic equation gives eigenvalues. Finding the matching eigenvectors comes in the next unit.
