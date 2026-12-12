## Chapter 6 Synthesis: Eigenvalues and Eigenvectors

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Eigenvector: nonzero v where Av = λv<br/>(the line is preserved, λ is the stretch)"]
    B["Rewrite as (A - λI)v = 0<br/>with v nonzero"]
    C["A - λI is not invertible<br/>so det(A - λI) = 0"]
    D["Characteristic equation<br/>gives the eigenvalues λ"]
    E["Trace and determinant checks<br/>sum = tr(A), product = det(A)"]
    F["Discriminant sorts 2x2 cases<br/>rotation: none, shear: one, scaling: all"]
    G["3x3 case: expand, keep factors,<br/>set each factor to zero"]
    H["For each λ: row-reduce A - λI<br/>null space = eigenvectors"]
    I["Count free variables<br/>(line, plane, or missing direction)"]
    J["Verify: compute Av and λv<br/>and compare"]
    K["Next: build something from eigenpairs (Ch 7)"]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G
    E --> H
    F --> H
    G --> H
    H --> I --> J --> K
    J -. "mismatch: recheck λ and diagonal subtraction" .-> D
```

**Key Points**

- The whole chapter is one pipeline: *definition → rewrite → determinant → eigenvalues → null space → eigenvectors → verify*.
- The trace and determinant checks, the discriminant, and the free-variable count are three safety nets on that pipeline. Each catches a different kind of mistake.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Eigenvalue** vs **eigenvector** | You need the stretch factor $\lambda$ (a number) | You need the preserved direction $\mathbf v$ (a nonzero arrow) | Reporting a number when asked for a direction, or the reverse |
| **$\det A = 0$** vs **$\det(A-\lambda I)=0$** | Asking whether $A$ itself collapses space (then $0$ is an eigenvalue) | Finding *all* eigenvalues | Setting $\det A=0$ and calling the result "the eigenvalues" |
| **Row-reduce $A$** vs **row-reduce $A-\lambda I$** | Solving $A\mathbf x=\mathbf b$ | Finding eigenvectors for a known $\lambda$ | Reading eigenvalues off a reduced $A$, which row operations change |
| **Sum check** vs **product check** | Catching a wrong or missing eigenvalue by the total | Catching sign errors and the "diagonal guess" | Running only one check, so a specific error slips through |
| **Zero eigenvalue** vs **zero eigenvector** | $\lambda=0$ is allowed (it means collapse) | $\mathbf v=\mathbf 0$ is never allowed | Rejecting $\lambda=0$ or accepting $\mathbf v=\mathbf 0$ |
| **Repeated eigenvalue** vs **repeated direction** | $\Delta=0$ tells you the *number* repeats | Counting free variables tells you how many *directions* exist | Assuming a repeated eigenvalue gives a full plane (shear has only one line) |
| **Two real eigenvalues** vs **none** | $\Delta>0$: two independent lines | $\Delta<0$: no real eigen-directions (rotation) | Hunting for eigenvectors that do not exist |
| **Characteristic equation** vs **eigenvector step** | You are solving for $\lambda$ | You already have $\lambda$ and need $\mathbf v$ | Trying to find $\mathbf v$ before $\lambda$, or stopping after $\lambda$ |

**Key Points**

- When two ideas feel similar, ask: "Is this a number or a direction? Is it about $A$ or about $A-\lambda I$?"
- Every failure mode above is caught by the final substitution check $A\mathbf v=\lambda\mathbf v$.

### Interleaved Practice Set

> [!question]  
> **Problem 1 (checks + eigenvectors).** A student says the matrix $A=\begin{pmatrix}4&1\quad 2&3\end{pmatrix}$ has eigenvalues $4$ and $3$ because those are the diagonal entries. (a) Use the sum and product checks to test this claim. (b) Find the correct eigenvalues. (c) Find an eigenvector for the larger one.

> [!check]- Answer & Why  
> (a) The trace is $4+3=7$ and the determinant is $4\cdot3-1\cdot2=10$. The claimed values sum to $7$ (passes), but multiply to $12\neq10$ (fails). The diagonal only gives eigenvalues when the off-diagonal product is zero, and here $1\cdot 2\neq 0$.
>
> (b) $\lambda^2-7\lambda+10=0$ factors as $(\lambda-5)(\lambda-2)=0$, so $\lambda=5$ and $\lambda=2$.
>
> (c) For $\lambda=5$: $A-5I=\begin{pmatrix}-1&1\quad 2&-2\end{pmatrix}$, which reduces to the single condition $x=y$. An eigenvector is $\mathbf v=(1,1)$, and every nonzero multiple works. Check: $A(1,1)=(5,5)=5(1,1)$. ✓
>
> This is why you run **both** checks: the sum check alone would have let the wrong answer through.

> [!question]  
> **Problem 2 (the three motions).** Without finding eigenvectors, say how many independent eigen-directions each matrix has, and why:  
> $P=\begin{pmatrix}3&1\quad 0&3\end{pmatrix}$, $Q=\begin{pmatrix}3&0\quad 0&3\end{pmatrix}$, $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$.  
> A classmate claims "a repeated eigenvalue always means one direction." Which matrix refutes that?

> [!check]- Answer & Why
>
> - **$P$:** trace $6$, determinant $9$, so $\Delta=36-36=0$ and $\lambda=3$ is repeated. $P-3I=\begin{pmatrix}0&1\quad 0&0\end{pmatrix}\neq0$, so there is only **one** direction, $(1,0)$. This is a shear, and it is defective.
> - **$Q$:** the same repeated $\lambda=3$, but $Q-3I=0$, so **every** direction is an eigenvector. This is uniform scaling.
> - **$R$:** trace $0$, determinant $1$, so $\Delta=-4<0$. There are **no** real eigen-directions. This is a 90° rotation.
>
> $Q$ refutes the classmate: it has a repeated eigenvalue *and* every direction. The rule is that a repeated eigenvalue gives two directions exactly when the matrix equals $\lambda I$.

> [!question]  
> **Problem 3 (3×3 with a missing direction).** Let $A=\begin{pmatrix}2&0&0\quad 0&3&1\quad 0&0&3\end{pmatrix}$. (a) Find the eigenvalues. (b) Check them with trace and determinant. (c) How many independent eigenvectors belong to $\lambda=3$?

> [!check]- Answer & Why  
> (a) Expanding along the first column leaves the factored form $(2-\lambda)(3-\lambda)^2=0$. Do not multiply it out. Setting each factor to zero gives $\lambda=2$ and $\lambda=3$ (appearing twice).
>
> (b) Trace $=2+3+3=8$, and the eigenvalues sum to $2+3+3=8$. ✓ Determinant $=2\cdot3\cdot3=18$, and the eigenvalues multiply to $2\cdot3\cdot3=18$. ✓
>
> (c) $A-3I=\begin{pmatrix}-1&0&0\quad 0&0&1\quad 0&0&0\end{pmatrix}$. This gives $x=0$ and $z=0$, with $y$ free. There is one free variable, so the eigenspace is a single line spanned by $(0,1,0)$. The factor $(3-\lambda)$ appears twice, but only **one** direction exists, so the matrix is defective. Eigenspace dimension lies between 1 and the number of times the factor repeats, and here it lands at 1.

> [!question]  
> **Problem 4 (zero is allowed, sometimes).** For $A=\begin{pmatrix}1&2\quad 2&4\end{pmatrix}$, a student says "$0$ cannot be an eigenvalue, because eigenvectors must be nonzero." (a) Is the student right? (b) Find both eigenvalues and an eigenvector for each. (c) What does the zero eigenvalue say about the motion?

> [!check]- Answer & Why  
> (a) No. The *vector* must be nonzero, but the *number* $\lambda$ may be zero.
>
> (b) Trace $=5$, determinant $=4-4=0$, so $\lambda^2-5\lambda=0$ and $\lambda=0$ or $\lambda=5$.
>
> - For $\lambda=0$: solve $A\mathbf v=\mathbf 0$, which gives $x+2y=0$, so $\mathbf v=(2,-1)$.
> - For $\lambda=5$: $A-5I=\begin{pmatrix}-4&2\quad 2&-1\end{pmatrix}$ gives $y=2x$, so $\mathbf v=(1,2)$. Check: $A(1,2)=(5,10)=5(1,2)$. ✓
>
> (c) $\det A=0$ means a zero eigenvalue, which means a collapse. Arrows along $(2,-1)$ are crushed to the origin, and everything else is squashed onto the line along $(1,2)$.

### Novel Transfer Challenge

> [!question]  
> Two towns, **A** and **B**, trade residents each year. Of the people living in A, $90\%$ stay and $10\%$ move to B. Of the people living in B, $50\%$ stay and $50\%$ move to A. Let $(a,b)$ be the numbers of people in A and B. One year of movement is
>
> $$
> \begin{pmatrix}a_{\text{new}}\\ b_{\text{new}}\end{pmatrix}=M\begin{pmatrix}a\\ b\end{pmatrix},\qquad M=\begin{pmatrix}0.9&0.5\\0.1&0.5\end{pmatrix}.
> $$
>
> (a) Find the eigenvalues of $M$ and check them. (b) Find a population split that does **not change** from year to year, and say what fraction of people live in each town. (c) Another direction has an eigenvalue below $1$. What happens to that part of the population as years pass?

> [!check]- Answer & Why  
> (a) Trace $=0.9+0.5=1.4$ and determinant $=0.45-0.05=0.4$. So $\lambda^2-1.4\lambda+0.4=0$, which factors as $(\lambda-1)(\lambda-0.4)=0$. The eigenvalues are $\lambda=1$ and $\lambda=0.4$. Check: the sum is $1.4$ ✓ and the product is $0.4$ ✓.
>
> (b) A split that never changes is an arrow with $M\mathbf v=1\cdot\mathbf v$, so it is an eigenvector for $\lambda=1$. Then $M-I=\begin{pmatrix}-0.1&0.5\quad 0.1&-0.5\end{pmatrix}$ gives $a=5b$, so $\mathbf v=(5,1)$. Check: $M(5,1)=(4.5+0.5,\,0.5+0.5)=(5,1)$. ✓ Out of every $6$ people, $5$ live in A and $1$ lives in B, so the steady split is $\tfrac56$ in A and $\tfrac16$ in B. Any multiple of $(5,1)$ is the same split with a different total population.
>
> (c) For $\lambda=0.4$, $M-0.4I=\begin{pmatrix}0.5&0.5\quad 0.1&0.1\end{pmatrix}$ gives $a=-b$, so $\mathbf v=(1,-1)$. Check: $M(1,-1)=(0.4,-0.4)=0.4(1,-1)$. ✓ This direction is the *imbalance* between towns. Since $0<0.4<1$, it **shrinks** by a factor of $0.4$ each year (the "shrinks" case from the first unit), so any lopsided starting split drifts toward the steady $5:1$ split.
>
> **Why this synthesis works:** the characteristic equation and both checks give the eigenvalues, null spaces give the directions, and reading $\lambda$ (stay, shrink) turns the numbers into a story about the towns.

**Next Steps**

- Before Chapter 7, redo Problem 3 without looking, using only the decision triggers: stop at the factored form, count free variables, and verify with trace and determinant.
- Chapter 7 starts from a reliable eigenpair procedure and asks what you can *build* from the pairs.
