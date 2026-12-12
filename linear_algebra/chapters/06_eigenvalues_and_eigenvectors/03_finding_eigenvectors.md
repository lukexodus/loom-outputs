## Finding Eigenvectors

### Advance Organizer

**Goal.** Given a 2×2 matrix $A$ and one of its eigenvalues $\lambda$, find *every* eigenvector that belongs to $\lambda$. Then check each one with $A\mathbf{v} = \lambda\mathbf{v}$.

**What you already have.**

- From the last unit, the eigenvalues are the roots of $\det(A - \lambda I) = 0$. That condition is what lets $(A - \lambda I)\mathbf{v} = \mathbf{0}$ have a nonzero solution.
- From the unit on rank, the **null space** of a matrix $M$ is the set of all vectors $\mathbf{v}$ with $M\mathbf{v} = \mathbf{0}$. It is found by row-reducing, and a column without a pivot gives a free variable.

**When to use this procedure.** Use it whenever you hold a matrix and a number $\lambda$ you believe is one of its eigenvalues, and you want the vectors that $A$ merely stretches, flips, or flattens to zero instead of turning.

**New ideas in this unit (three).**

1. The *null space of $A - \lambda I$*, which is where eigenvectors live.
2. The *eigenspace*, the name for that whole collection.
3. *Freedom of scale*, the fact that one eigenvector always comes with many.

> [!question] Entry Prediction  
> Take $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$, which has eigenvalue $\lambda = 5$. Substituting $\lambda = 5$ into $(A - \lambda I)\mathbf{v} = \mathbf{0}$ gives two equations in two unknowns $x, y$:
>
> $$
> -x + y = 0, \qquad 2x - 2y = 0
> $$
>
> A pair of equations with two unknowns usually has exactly one solution. Predict how many solutions this pair has, and what they look like.
>
> > [!check]- Answer & Why  
> > Infinitely many. The second equation is $-2$ times the first, so it carries no new information. Both equations say the same thing, $y = x$. Every vector $(t, t)$ solves them, which is a whole line through the origin.
> >
> > The usual "two equations, two unknowns, one answer" expectation only holds when the equations are independent. Here $\lambda = 5$ was chosen so that $\det(A - 5I) = 0$, and a zero determinant means the rows depend on each other. The dependence is not an accident or an error. It is exactly what makes a nonzero eigenvector possible.

### Conceptual Why + Worked Example

**Why the steps work.** An eigenvector satisfies $A\mathbf{v} = \lambda\mathbf{v}$. Moving everything to one side gives $(A - \lambda I)\mathbf{v} = \mathbf{0}$. So **the eigenvectors for $\lambda$ are exactly the nonzero vectors in the null space of $A - \lambda I$.** Finding them is a null-space computation, the same Gaussian elimination you already know, applied to the matrix $A - \lambda I$.

The procedure has five moves:

```mermaid
flowchart TD
  A["Start: eigenvalue lambda of A"] --> B["Build A minus lambda I<br/>subtract lambda from the diagonal only"]
  B --> C["Row-reduce A minus lambda I<br/>expect a row of zeros"]
  C --> D{"Free variable<br/>present?"}
  D -- "yes" --> E["Set free variable = t<br/>solve for the others"]
  D -- "no: two pivots" --> F["Only v = 0 solves it<br/>lambda or arithmetic is wrong"]
  E --> G["Write v = t times a direction<br/>pick any nonzero t"]
  G --> H["Check: A v equals lambda v"]
```

**Worked example.** Find all eigenvectors of $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$.

**Step 0: eigenvalues (from the last unit).**

$$
\det(A - \lambda I) = (4-\lambda)(3-\lambda) - (1)(2) = \lambda^2 - 7\lambda + 10 = (\lambda - 5)(\lambda - 2).
$$

So $\lambda = 5$ and $\lambda = 2$. We handle each one separately, because each has its own $A - \lambda I$ and its own null space.

**Step 1: case $\lambda = 5$. Build $A - 5I$.** Subtract 5 from the diagonal entries only, since $I$ has zeros off the diagonal:

$$
A - 5I = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}.
$$

**Step 2: row-reduce.** Replace $R_2$ with $R_2 + 2R_1$:

$$
\begin{pmatrix} -1 & 1 \\ 0 & 0 \end{pmatrix}.
$$

The zero row is the dependence from the entry prediction. There is one pivot (the $x$ column) and one free variable ($y$).

**Step 3: solve.** The remaining equation is $-x + y = 0$. Let the free variable be $y = t$. Then $x = t$, so

$$
\mathbf{v} = t\begin{pmatrix} 1 \\ 1 \end{pmatrix}.
$$

**Step 4: choose a member.** Taking $t = 1$ gives $\mathbf{v} = (1, 1)$.

**Step 5: check by substitution.**

$$
A\begin{pmatrix}1\\1\end{pmatrix} = \begin{pmatrix}4+1\\2+3\end{pmatrix} = \begin{pmatrix}5\\5\end{pmatrix} = 5\begin{pmatrix}1\\1\end{pmatrix}. \checkmark
$$

Try $t = 3$ as well: $A(3,3) = (15, 15) = 5\,(3,3)$. ✓

### Worked Example, Second Eigenvalue, and the Picture

**Case $\lambda = 2$.**

$$
A - 2I = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \xrightarrow{R_2 - R_1} \begin{pmatrix} 2 & 1 \\ 0 & 0 \end{pmatrix}.
$$

The one remaining equation is $2x + y = 0$, so $y = -2x$. This time the free variable is $x$, since its column has no pivot. Setting $x = t$ gives

$$
\mathbf{v} = t\begin{pmatrix} 1 \\ -2 \end{pmatrix}.
$$

Check with $t = 1$:

$$
A\begin{pmatrix}1\\-2\end{pmatrix} = \begin{pmatrix}4-2\\2-6\end{pmatrix} = \begin{pmatrix}2\\-4\end{pmatrix} = 2\begin{pmatrix}1\\-2\end{pmatrix}. \checkmark
$$

**The picture.** Each eigenvalue picks out one line through the origin. $A$ moves every vector on a line along that same line, scaling it by that line's $\lambda$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 310" role="img" aria-labelledby="eig-title" style="max-width:360px;width:100%;height:auto">  
 <title id="eig-title">Two eigenspaces of A, each a line through the origin (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="1" opacity="0.45">  
 <line x1="20" y1="170" x2="285" y2="170" />  
 <line x1="100" y1="305" x2="100" y2="8" />  
 </g>  
 <line x1="25" y1="245" x2="250" y2="20" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,4" />  
 <line x1="50" y1="70" x2="162" y2="295" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2,3" />  
 <g stroke="currentColor" stroke-width="2.5" fill="none" marker-end="url(#arr)">  
 <line x1="100" y1="170" x2="123" y2="147" />  
 <line x1="100" y1="170" x2="123" y2="218" />  
 </g>  
 <g stroke="currentColor" stroke-width="1.5" fill="none" marker-end="url(#arr)" opacity="0.7">  
 <line x1="127" y1="143" x2="223" y2="47" />  
 <line x1="127" y1="222" x2="148" y2="266" />  
 </g>  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="128" y="132">v = (1,1)</text>  
 <text x="207" y="38">Av = (5,5)</text>  
 <text x="60" y="235">w = (1,−2)</text>  
 <text x="153" y="285">Aw = (2,−4)</text>  
 <text x="200" y="110">eigenspace of 5</text>  
 <text x="30" y="62">eigenspace of 2</text>  
 <text x="104" y="184">0</text>  
 </g>  
</svg>

Both $\mathbf{v}$ and $A\mathbf{v}$ sit on the same line, and so do $\mathbf{w}$ and $A\mathbf{w}$. The matrix never knocks either vector off its line.

### Three New Ideas, Named

| Idea | Plain meaning | In our example |
| --- | --- | --- |
| **Null space of $A - \lambda I$** | All vectors $\mathbf{v}$ with $(A-\lambda I)\mathbf{v} = \mathbf{0}$ | For $\lambda = 5$: all $(t,t)$ |
| **Eigenspace** | The null space of $A - \lambda I$, viewed as "everything $A$ treats as a pure $\lambda$-stretch." It includes $\mathbf{0}$, but $\mathbf{0}$ is never called an eigenvector. | The line $y = x$ for $\lambda = 5$; the line $y = -2x$ for $\lambda = 2$ |
| **Freedom of scale** | If $\mathbf{v}$ is an eigenvector for $\lambda$, so is $c\mathbf{v}$ for every nonzero number $c$ | $(1,1)$, $(3,3)$, $(-2,-2)$ all work for 5 |

**Why freedom of scale is guaranteed.** Suppose $A\mathbf{v} = \lambda\mathbf{v}$ and $c$ is any number. By linearity of the transformation, $A(c\mathbf{v}) = c\,(A\mathbf{v}) = c\,(\lambda\mathbf{v}) = \lambda\,(c\mathbf{v})$. So $c\mathbf{v}$ is again stretched by exactly $\lambda$. This is a general argument with symbols, so no single test number can contradict it.

**Refuting a tempting belief.** It is easy to say "each eigenvalue has exactly one eigenvector." The example above is a counterexample, since $\lambda = 5$ owns $(1,1)$, $(3,3)$, $(-2,-2)$, and infinitely more. The accurate statement for these 2×2 examples is that each eigenvalue owns one **line** of eigenvectors. Any nonzero vector on that line is a correct answer, and the standard way to present it is the formula $t\,(\text{direction})$ together with one chosen member.

### Faded Example

Let $A = \begin{pmatrix} 3 & 2 \quad  1 & 2 \end{pmatrix}$. Part of the solution is done for you.

**Done:** $\det(A - \lambda I) = (3-\lambda)(2-\lambda) - 2 = \lambda^2 - 5\lambda + 4$.

> [!question] Fill in the missing steps  
> **(a)** Factor the polynomial to find the two eigenvalues.
>
> **(b)** For the larger eigenvalue, write $A - \lambda I$, row-reduce it, name the free variable, and write the eigenvectors as $t\,(\ldots)$.
>
> **(c)** Do the same for the smaller eigenvalue.
>
> **(d)** Check one vector from each eigenspace with $A\mathbf{v} = \lambda\mathbf{v}$.
>
> > [!check]- Answer & Why  
> > **(a)** $\lambda^2 - 5\lambda + 4 = (\lambda - 4)(\lambda - 1)$, so $\lambda = 4$ and $\lambda = 1$.
> >
> > **(b)** $\lambda = 4$:
> >
> > $$
> > A - 4I = \begin{pmatrix} -1 & 2 \\ 1 & -2 \end{pmatrix} \xrightarrow{R_2 + R_1} \begin{pmatrix} -1 & 2 \\ 0 & 0 \end{pmatrix}.
> > $$
> >
> > The zero row confirms $\lambda = 4$ is a true eigenvalue. The equation $-x + 2y = 0$ gives $x = 2y$. The $y$ column has no pivot, so $y = t$ is free and $\mathbf{v} = t\,(2, 1)$.
> >
> > **(c)** $\lambda = 1$:
> >
> > $$
> > A - I = \begin{pmatrix} 2 & 2 \\ 1 & 1 \end{pmatrix} \xrightarrow{R_1 - 2R_2} \begin{pmatrix} 0 & 0 \\ 1 & 1 \end{pmatrix}.
> > $$
> >
> > The equation $x + y = 0$ gives $y = -x$. With $x = t$ free, $\mathbf{v} = t\,(1, -1)$.
> >
> > **(d)** $A(2,1) = (6+2,\ 2+2) = (8, 4) = 4\,(2,1)$ ✓. $A(1,-1) = (3-2,\ 1-2) = (1,-1) = 1\cdot(1,-1)$ ✓.
> >
> > Notice that each reduction produced a row of zeros. That is your built-in alarm: no zero row means something upstream is wrong.

### Boundary Conditions & Failure Modes

**1. Two pivots means a wrong $\lambda$.** If row reduction of $A - \lambda I$ leaves two pivots, the only solution is $\mathbf{v} = \mathbf{0}$. That cannot be an eigenvector, so either the eigenvalue or an arithmetic step is wrong. Recheck $\det(A-\lambda I)$ and the subtraction on the diagonal.

**2. The zero vector is not an eigenvector.** $\mathbf{0}$ solves $(A-\lambda I)\mathbf{v}=\mathbf{0}$ for every $\lambda$, which is why the definition demands a *nonzero* vector. Always choose $t \neq 0$ for your final answer.

**3. Subtract $\lambda$ from the diagonal only.** Writing $A - \lambda$ and subtracting from every entry is a common slip. Only $\lambda I$ is subtracted, which touches just the diagonal.

**4. The free variable is not always $y$.** Consider $B = \begin{pmatrix} 3 & 1 \quad  0 & 2 \end{pmatrix}$ with $\lambda = 3$:

$$
B - 3I = \begin{pmatrix} 0 & 1 \\ 0 & -1 \end{pmatrix} \longrightarrow y = 0, \text{ with } x \text{ free}.
$$

The eigenvectors are $t\,(1, 0)$. A learner who always "sets $y = t$" would wrongly conclude $x = 0$ and then have only the zero vector. Look at which column lacks a pivot.

**5. One chosen vector is a sample, not "the" eigenvector.** Answers like $(1,1)$ and $(2,2)$ are both correct for the same eigenvalue. Different-looking answers can describe the same eigenspace, so compare directions, not raw numbers.

**6. Different eigenvalues give different lines.** Do not reuse a vector across eigenvalues. In our worked example $(1,1)$ is stretched by 5 and $(1,-2)$ by 2, and neither works for the other eigenvalue. Check: $A(1,1) = (5,5) \neq 2\,(1,1)$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> Let $A = \begin{pmatrix} 5 & -2 \quad  1 & 2 \end{pmatrix}$. Find both eigenvalues, then for each one find all eigenvectors in the form $t\,(\ldots)$, and verify one vector from each with $A\mathbf{v} = \lambda\mathbf{v}$.
>
> > [!check]- Answer & Why  
> > **Eigenvalues.** $\det(A-\lambda I) = (5-\lambda)(2-\lambda) - (-2)(1) = \lambda^2 - 7\lambda + 12 = (\lambda - 3)(\lambda - 4)$, so $\lambda = 3, 4$.
> >
> > **$\lambda = 4$.** $A - 4I = \begin{pmatrix} 1 & -2 \quad  1 & -2 \end{pmatrix} \to \begin{pmatrix} 1 & -2 \quad  0 & 0 \end{pmatrix}$. Then $x = 2y$, so $\mathbf{v} = t\,(2, 1)$. Check: $A(2,1) = (10-2,\ 2+2) = (8,4) = 4\,(2,1)$ ✓.
> >
> > **$\lambda = 3$.** $A - 3I = \begin{pmatrix} 2 & -2 \quad  1 & -1 \end{pmatrix} \to \begin{pmatrix} 1 & -1 \quad  0 & 0 \end{pmatrix}$. Then $x = y$, so $\mathbf{v} = t\,(1, 1)$. Check: $A(1,1) = (3, 3) = 3\,(1,1)$ ✓.
> >
> > Each reduction gave a zero row, one free variable, and one line of eigenvectors, as the procedure predicts.

> [!question] Problem 2 (transfer)  
> Let $M = \begin{pmatrix} 2 & 4 \quad  1 & 2 \end{pmatrix}$.
>
> **(a)** Find its eigenvalues and all eigenvectors for each. One eigenvalue is zero, so ask what $A - \lambda I$ becomes when $\lambda = 0$.
>
> **(b)** A classmate says: "For the nonzero eigenvalue, $(2,1)$ is the eigenvector, so $(6,3)$ must be wrong because it is a different vector." Decide who is right and defend it with a symbolic argument.
>
> > [!check]- Answer & Why  
> > **(a)** $\det(M - \lambda I) = (2-\lambda)^2 - 4 = \lambda^2 - 4\lambda = \lambda(\lambda - 4)$, so $\lambda = 0$ and $\lambda = 4$.
> >
> > For $\lambda = 0$, $M - 0\cdot I = M$ itself, so the eigenspace is the ordinary null space of $M$: $\begin{pmatrix} 2 & 4 \quad  1 & 2 \end{pmatrix} \to \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$, giving $x = -2y$ and $\mathbf{v} = t\,(-2, 1)$. Check: $M(-2,1) = (-4+4,\ -2+2) = (0,0) = 0\cdot(-2,1)$ ✓. The vector is sent to zero, which is allowed, because the *vector* must be nonzero but the *eigenvalue* may be zero.
> >
> > For $\lambda = 4$: $M - 4I = \begin{pmatrix} -2 & 4 \quad  1 & -2 \end{pmatrix} \to \begin{pmatrix} 1 & -2 \quad  0 & 0 \end{pmatrix}$, so $x = 2y$ and $\mathbf{v} = t\,(2,1)$. Check: $M(2,1) = (8, 4) = 4\,(2,1)$ ✓.
> >
> > **(b)** The classmate is wrong. $(6,3) = 3\,(2,1)$, and by freedom of scale $M(3\mathbf{v}) = 3M\mathbf{v} = 3\cdot 4\mathbf{v} = 4\,(3\mathbf{v})$. Direct check: $M(6,3) = (12+12,\ 6+6)$ would be wrong arithmetic. The correct computation is $M(6,3) = (12+12,\ 6+6)$ only if the entries were $2\cdot6+4\cdot3 = 24$ and $1\cdot 6 + 2\cdot 3 = 12$, so $M(6,3) = (24, 12) = 4\,(6,3)$ ✓. Both $(2,1)$ and $(6,3)$ lie on the same eigenspace line.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| "Find the eigenvectors for $\lambda$" | Build $A - \lambda I$ and find its null space |
| A zero row after elimination | Good sign: a free variable is coming |
| No zero row (two pivots) | Stop: recheck $\lambda$ and the diagonal subtraction |
| A final answer is needed | Give $t\,(\text{direction})$ plus one nonzero example |
| Any candidate vector | Test it: $A\mathbf{v}$ must equal $\lambda\mathbf{v}$ |

**Invariants (always true)**

- Eigenvectors for $\lambda$ = nonzero vectors in the null space of $A - \lambda I$.
- Scaling an eigenvector by any nonzero $c$ gives another eigenvector with the same $\lambda$, because $A(c\mathbf{v}) = \lambda(c\mathbf{v})$.
- Each eigenvalue in these 2×2 examples owns one line of eigenvectors, and different eigenvalues own different lines.
- $\mathbf{0}$ is in every eigenspace but is never an eigenvector.

**Common error traps**

- Believing "one eigenvalue, one eigenvector." The truth is one eigenvalue, one line of eigenvectors.
- Subtracting $\lambda$ from every entry instead of only the diagonal.
- Always taking $y$ as the free variable instead of finding the column with no pivot.
- Reporting $\mathbf{v} = \mathbf{0}$ as the answer.
- Skipping the substitution check, which catches every one of the slips above.

The next unit gives you faster ways to sanity-check the eigenvalues you feed into this procedure.
