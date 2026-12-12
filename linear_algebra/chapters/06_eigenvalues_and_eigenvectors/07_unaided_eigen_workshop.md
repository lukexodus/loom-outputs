## Unaided Eigen Workshop

### Advance Organizer

**Goal.** Given a square matrix you have never seen, find its eigenvalues and eigenvectors with no template, and *prove* your answer is right before you move on.

**Prerequisites in one line each:**

- **Trace and determinant checks (ch06.it04):** the eigenvalues must add up to the trace and multiply to the determinant.
- **Missing and repeated eigen-directions (ch06.it05):** a matrix may have no real eigenvalues, or a repeated eigenvalue with fewer independent directions than its repeat count suggests.
- **3×3 eigen-problems (ch06.it06):** for 3×3 matrices, keep the characteristic polynomial in factored form so the eigenvalues can be read off.

**Two terms for this unit.**

- An **eigenpair** is an eigenvalue $\lambda$ together with one of its eigenvectors $v$ (a nonzero vector with $Av = \lambda v$).
- To **verify** an eigenpair means to compute $Av$ and $\lambda v$ separately, then compare them component by component.

**When this applies.** Use it whenever someone hands you a square matrix and asks "what are its eigen-directions?" All numbers below are chosen to factor cleanly. Real problems will not always do that, and the workflow is the same either way.

> [!question] Entry Prediction  
> A student wants to simplify $A = \begin{pmatrix} 1 & 2 \quad  3 & 4 \end{pmatrix}$ before finding its eigenvalues. They row-reduce with $R_2 \to R_2 - 3R_1$ and get $\begin{pmatrix} 1 & 2 \quad  0 & -2 \end{pmatrix}$. Because this is triangular, they read the eigenvalues off the diagonal: $1$ and $-2$.
>
> Before reading on, use the trace to decide whether this can be right.

> [!check]- Answer & Why  
> It is wrong. The original matrix has trace $1 + 4 = 5$, so its eigenvalues must add to $5$. The student's pair adds to $1 + (-2) = -1$.
>
> The true eigenvalues come from $\lambda^2 - 5\lambda - 2 = 0$, which gives $\lambda = \frac{5 \pm \sqrt{33}}{2} \approx 5.37$ and $-0.37$. The row-reduced matrix is a *different matrix* with different eigenvalues. The trace check caught this in one line, without solving anything.

### Conceptual Why + Worked Example

**Picture first.** An eigenvector is a direction that the matrix does not turn. Everything on that line gets stretched, flipped, or squashed along the *same line*. The eigenvalue is the stretch factor. All the work below is about finding those lines and proving they behave that way.

**Why the student's shortcut fails.** The equation $Av = \lambda v$ ties the output of $A$ to the input $v$. A row operation is multiplication by some invertible matrix $E$, so the new matrix is $EA$. Then $(EA)v = E(Av) = \lambda\,(Ev)$, and $Ev$ is generally not $v$. The special direction is gone. So **row-reducing $A$ itself does not preserve eigenvalues** (I verified this above with a concrete counterexample, not just an argument).

**Why row-reducing $A - \lambda I$ is fine.** There we only ask *which $v$ satisfy $(A-\lambda I)v = 0$*. For invertible $E$, $E M v = 0$ exactly when $Mv = 0$, because $E^{-1}$ undoes $E$. Row operations keep the solution set, which is the only thing this step needs.

| Row-reduce this... | Eigenvalues kept? | Null space kept? |
| --- | --- | --- |
| $A$ itself | No | Not the relevant question |
| $A - \lambda I$ (with $\lambda$ already fixed) | Not asked | Yes, which is what you want |

**The blank-page workflow:**

```mermaid
flowchart TD
  A["Square matrix A"] --> B["1. Predict: trace t and determinant d"]
  B --> C["2. Solve the characteristic equation"]
  C --> D{"Sum equals t and product equals d?"}
  D -- no --> C
  D -- yes --> E["3. For each eigenvalue: row-reduce A minus lambda I"]
  E --> F["4. Pick a nonzero v from the null space"]
  F --> G{"5. Does A times v equal lambda times v?"}
  G -- no --> E
  G -- yes --> H["6. Count directions found against expected"]
```

**Worked example.** Let $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$.

**Step 1: predict.** Trace $= 4 + 3 = 7$. Determinant $= 4\cdot 3 - 1\cdot 2 = 10$. So the eigenvalues must sum to $7$ and multiply to $10$.

**Step 2: characteristic equation.** $\det(A - \lambda I) = (4-\lambda)(3-\lambda) - 2 = \lambda^2 - 7\lambda + 10$. The middle coefficient is minus the trace and the constant is the determinant, which matches Step 1. Factor: $(\lambda - 2)(\lambda - 5) = 0$, so $\lambda = 2$ or $5$. Check: $2 + 5 = 7$ ✓ and $2 \cdot 5 = 10$ ✓.

**Step 3 and 4, for $\lambda = 5$.**

$$
A - 5I = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}
$$

The first row says $-x + y = 0$, so $y = x$. The second row is $-2$ times the first, so it adds nothing new, which is why a free variable exists. Take $x = 1$: $v = (1, 1)$.

**Step 5, verify.**

- $Av = (4\cdot 1 + 1\cdot 1,\; 2\cdot 1 + 3\cdot 1) = (5, 5)$.
- $5v = (5, 5)$. ✓

**Steps 3 to 5, for $\lambda = 2$.**

$$
A - 2I = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix}
$$

Both rows say $2x + y = 0$, so $y = -2x$. Take $x = 1$: $v = (1, -2)$.

- $Av = (4 - 2,\; 2 - 6) = (2, -4)$.
- $2v = (2, -4)$. ✓

**Step 6, count.** Two eigenvalues and two independent directions were found for a 2×2 matrix, so nothing is missing.

### Faded Example

Now you fill in the gaps. Let $A = \begin{pmatrix} 2 & 3 \quad  1 & 4 \end{pmatrix}$.

> [!question]  
> Complete these steps by hand before opening the key.
>
> 1. Trace $t = $ ___ and determinant $d = $ ___.
> 2. Characteristic equation: $\lambda^2 - \_\_\lambda + \_\_ = 0$. Factor it and list the eigenvalues.
> 3. For the *smaller* eigenvalue, write $A - \lambda I$, solve for the null space, and choose a nonzero $v$.
> 4. Verify by computing $Av$ and $\lambda v$ separately.
> 5. Do the same for the larger eigenvalue.

> [!check]- Answer & Why
>
> 1. $t = 2 + 4 = 6$, $d = 8 - 3 = 5$.
> 2. $\lambda^2 - 6\lambda + 5 = (\lambda - 1)(\lambda - 5)$, so $\lambda = 1, 5$. Check: $1 + 5 = 6$ ✓ and $1\cdot 5 = 5$ ✓.
> 3. For $\lambda = 1$: $A - I = \begin{pmatrix} 1 & 3 \quad  1 & 3 \end{pmatrix}$, so $x + 3y = 0$ and $x = -3y$. Take $y = -1$: $v = (3, -1)$.
> 4. $Av = (6 - 3,\; 3 - 4) = (3, -1)$ and $1\cdot v = (3, -1)$ ✓.
> 5. For $\lambda = 5$: $A - 5I = \begin{pmatrix} -3 & 3 \quad  1 & -1 \end{pmatrix}$, so $x = y$ and $v = (1, 1)$. Then $Av = (2 + 3,\; 1 + 4) = (5, 5) = 5v$ ✓.
>
> **Why the steps work:** the trace and determinant fixed the polynomial before you did any algebra, so a wrong factorization would have shown up immediately. Any nonzero multiple of $v$ is equally valid, which is why $(-3, 1)$ would have been accepted too.

### Boundary Conditions & Failure Modes

The workflow reports problems honestly if you read its checks.

- **No real eigenvalues.** For $R = \begin{pmatrix} 0 & -1 \quad  1 & 0 \end{pmatrix}$ (a quarter-turn), $t = 0$ and $d = 1$, so $\lambda^2 + 1 = 0$. No real number solves this. Step 2 stops, and the right report is "no real eigen-directions": every vector gets turned.
- **Repeated eigenvalue, missing direction.** For $\begin{pmatrix} 2 & 1 \quad  0 & 2 \end{pmatrix}$, the polynomial is $(\lambda - 2)^2$. Then $A - 2I = \begin{pmatrix} 0 & 1 \quad  0 & 0 \end{pmatrix}$ forces $y = 0$, giving only the line through $(1, 0)$. Step 5 passes for that vector, but Step 6 fails: one direction was found for a double root.
- **No free variable in Step 3.** If $A - \lambda I$ row-reduces to a full set of pivots, the only solution is $v = 0$, which is not an eigenvector. Your $\lambda$ was wrong, so return to Step 2.
- **Step 5 fails.** If $Av$ is not a multiple of $v$, the arithmetic in Step 3 or 4 is off.
- **Step 2 sum or product check fails.** The error is in the polynomial or the factoring, so do not proceed.
- **3×3 matrices.** The same workflow applies, but the trace check covers all three eigenvalues and the determinant check is their triple product. Keep the characteristic polynomial factored when you can.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** Let $A = \begin{pmatrix} 3 & -2 \quad  1 & 0 \end{pmatrix}$. Run the full workflow, with no hints: both eigenvalues, one eigenvector for each, and a written verification of each pair.

> [!check]- Answer & Why  
> Trace $= 3$ and determinant $= 0\cdot 3 - (-2)(1) = 2$. The polynomial is $\lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$, so $\lambda = 1, 2$. Check: $1 + 2 = 3$ ✓ and $1\cdot 2 = 2$ ✓.
>
> - $\lambda = 1$: $A - I = \begin{pmatrix} 2 & -2 \quad  1 & -1 \end{pmatrix}$ gives $x = y$, so $v = (1, 1)$. Then $Av = (3 - 2,\; 1) = (1, 1) = 1\cdot v$ ✓.
> - $\lambda = 2$: $A - 2I = \begin{pmatrix} 1 & -2 \quad  1 & -2 \end{pmatrix}$ gives $x = 2y$, so $v = (2, 1)$. Then $Av = (6 - 2,\; 2) = (4, 2) = 2v$ ✓.
>
> Two eigenvalues and two independent directions, so the count is complete. Any nonzero multiples of these vectors are also correct.

> [!question]  
> **Novel case: audit someone else's answer.** A classmate claims that $B = \begin{pmatrix} 1 & 4 \quad  2 & 3 \end{pmatrix}$ has the eigenpairs $\lambda = 5$ with $v = (1, 1)$ and $\lambda = -1$ with $v = (1, -1)$. Without redoing the whole problem, decide which claim (if any) is wrong, and repair it.

> [!check]- Answer & Why  
> **Cheap check first.** Trace $= 4$ and determinant $= 3 - 8 = -5$. The claimed eigenvalues give $5 + (-1) = 4$ ✓ and $5\cdot(-1) = -5$ ✓. So the *eigenvalues* are plausible, and any error must be in a vector.
>
> **Verify each pair.**
>
> - $\lambda = 5$: $Bv = (1 + 4,\; 2 + 3) = (5, 5) = 5v$ ✓.
> - $\lambda = -1$: $Bv = (1 - 4,\; 2 - 3) = (-3, -1)$. But $-1\cdot(1, -1) = (-1, 1)$. These differ, so the second pair is wrong. ✗
>
> **Repair.** $B + I = \begin{pmatrix} 2 & 4 \quad  2 & 4 \end{pmatrix}$ gives $2x + 4y = 0$, so $x = -2y$. Take $y = -1$: $v = (2, -1)$. Then $Bv = (2 - 4,\; 4 - 3) = (-2, 1) = -1\cdot(2, -1)$ ✓.
>
> **Lesson:** the trace and determinant checks confirm eigenvalues only. Each eigenvector needs its own $Av$ versus $\lambda v$ comparison.

### Retention Anchors

**Decision triggers**

- A square matrix arrives and you must find eigen-directions: start with trace and determinant, then the characteristic equation.
- You need an eigenvector for a fixed $\lambda$: row-reduce $A - \lambda I$, never $A$.
- You have a candidate pair: compute $Av$ and $\lambda v$ separately and compare.

**Invariants**

- Eigenvalues sum to the trace and multiply to the determinant.
- Row operations on $A - \lambda I$ preserve its null space. Row operations on $A$ do not preserve its eigenvalues.
- An eigenvector is nonzero, and any nonzero multiple of it is equally valid.
- A repeated eigenvalue does not guarantee a repeated set of independent directions.

**Common error traps**

- Row-reducing $A$ and reading the diagonal as eigenvalues (the Entry Prediction trap).
- Accepting an eigenvector because its eigenvalue was correct, without checking $Av = \lambda v$.
- Treating $v = 0$ as a solution when the null space turns out trivial.
- Skipping the Step 6 count, which is the only step that exposes a missing direction.

**Next up (ch07.it01):** you now have a reliable way to produce eigenpairs. The next unit asks what you can *build* from them.
