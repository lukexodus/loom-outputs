## Trace and Determinant Checks

### Advance Organizer

**Where you are.** Chapter 6, Unit 44 of 53. In Unit 42 (ch06.it02) you rewrote $A\mathbf{v} = \lambda\mathbf{v}$ as $(A - \lambda I)\mathbf{v} = \mathbf{0}$. You then reasoned that a nonzero $\mathbf{v}$ can exist only if $\det(A - \lambda I) = 0$. That equation is the **characteristic equation**, and its left side is the **characteristic polynomial**.

**What you already have.**

- From ch00.it08: the quadratic formula $x = \dfrac{-B \pm \sqrt{B^2 - 4C}}{2}$ for $x^2 + Bx + C = 0$, and the discriminant $B^2 - 4C$.
- From ch05.it01: $\det A$ is the factor by which $A$ scales area, and its sign records whether orientation flips.

**What problem this unit solves.** Solving the characteristic equation has many places to slip: a sign in $-bc$, a factoring mistake, or a dropped minus in the quadratic formula. Two fast checks catch most of these. Both come straight out of the characteristic polynomial:

| Check | Statement (2×2) | Catches |
| --- | --- | --- |
| Sum check | $\lambda_1 + \lambda_2 = a + d$ (the **trace**) | sign flips, wrong roots |
| Product check | $\lambda_1 \lambda_2 = ad - bc$ (the **determinant**) | the "diagonal entries" guess, wrong constants |

**Scope (stated default).** Every matrix in this unit is 2×2 and has two *different* real eigenvalues. Unit 45 (ch06.it05) looks at what happens when that setup breaks.

---

> [!question] Entry Prediction  
> The matrix $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$ has eigenvalues $5$ and $2$.  
> Without computing anything new, predict:  
> (a) Which simple combination of the four entries $4, 1, 2, 3$ equals $5 + 2 = 7$?  
> (b) Which combination equals $5 \cdot 2 = 10$?  
> (c) A classmate says "the eigenvalues are just $4$ and $3$, the numbers on the diagonal." Is that right?

> [!check]- Answer & Why  
> (a) $4 + 3 = 7$. You add the two entries running from top-left to bottom-right.  
> (b) $4\cdot 3 - 1\cdot 2 = 10$. This is exactly $\det A$.  
> (c) No. The eigenvalues are $5$ and $2$, not $4$ and $3$. Notice that $4$ and $3$ still *add* to $7$, which is why the guess looks plausible. However, $4\cdot 3 = 12 \neq 10$. The off-diagonal entries $1$ and $2$ change the product, so they change the eigenvalues. The rest of the unit explains why (a) and (b) are not coincidences.

---

### Concrete-to-Abstract Model

#### Stage 1 — Concrete: one matrix, one picture

**New term: main diagonal.** In a square matrix, the main diagonal is the run of entries from top-left to bottom-right. Those are the entries with the same row and column index: $a_{11}, a_{22}$.

**New term: trace.** The **trace** of a square matrix is the sum of its main-diagonal entries. It is written $\operatorname{tr}(A)$. For $A = \begin{pmatrix} a & b \quad  c & d \end{pmatrix}$:

$$
\operatorname{tr}(A) = a + d.
$$

Take $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$ again. Finding the null spaces of $A - 5I$ and $A - 2I$ gives eigen-directions $\mathbf{v}_1 = (1,1)$ and $\mathbf{v}_2 = (1,-2)$. The matrix stretches $\mathbf{v}_1$ by $5$ and $\mathbf{v}_2$ by $2$:

$$
A\mathbf{v}_1 = (4+1,\ 2+3) = (5,5) = 5\mathbf{v}_1, \qquad A\mathbf{v}_2 = (4-2,\ 2-6) = (2,-4) = 2\mathbf{v}_2.
$$

Now look at the parallelogram built on $\mathbf{v}_1$ and $\mathbf{v}_2$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 255" role="img" aria-labelledby="eigparTitle">  
<title id="eigparTitle">(svg_diagram) Parallelogram on the eigen-directions is stretched by 5 along one side and 2 along the other, so its area multiplies by 10, which equals det A</title>  
<line x1="20" y1="150" x2="360" y2="150" stroke="currentColor" stroke-width="1" />  
<line x1="100" y1="10" x2="100" y2="245" stroke="currentColor" stroke-width="1" />  
<polygon points="100,150 200,50 240,130 140,230" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,3" />  
<polygon points="100,150 120,130 140,170 120,190" fill="currentColor" fill-opacity="0.35" stroke="currentColor" stroke-width="1.5" />  
<text x="104" y="124" font-size="11" fill="currentColor">v₁ = (1, 1)</text>  
<text x="84" y="205" font-size="11" fill="currentColor">v₂ = (1, −2)</text>  
<text x="205" y="48" font-size="11" fill="currentColor">Av₁ = (5, 5) = 5v₁</text>  
<text x="148" y="242" font-size="11" fill="currentColor">Av₂ = (2, −4) = 2v₂</text>  
<text x="215" y="185" font-size="11" fill="currentColor">original area 3</text>  
<text x="215" y="200" font-size="11" fill="currentColor">image area 30</text>  
<text x="215" y="215" font-size="11" fill="currentColor">factor 10 = 5 · 2 = det A</text>  
</svg>

The original parallelogram has area $|1\cdot(-2) - 1\cdot 1| = 3$. One side is stretched by $5$ and the other by $2$, so the area grows by $5 \cdot 2 = 10$. From ch05.it01, the area scale factor of *any* region under $A$ is $\det A = 4\cdot3 - 1\cdot2 = 10$. **The geometry forces the product of the stretches to equal the determinant.**

The sum is harder to see in a picture. Here is one reading of $a + d$. Column 1 is where $\mathbf{e}_1$ lands, and its first entry $a$ is how much of $\mathbf{e}_1$'s own direction survives. Likewise, $d$ is how much of $\mathbf{e}_2$'s own direction survives. Algebra will show that this total equals $\lambda_1 + \lambda_2$.

#### Stage 2 — Representational: the derivation chain

```mermaid
flowchart TD
    A["A = [a b ; c d]"] --> B["det(A − λI) = (a − λ)(d − λ) − bc"]
    B --> C["Expand: λ² − (a + d)λ + (ad − bc)<br/>name T = a + d, Δ = ad − bc<br/>so p(λ) = λ² − Tλ + Δ"]
    C --> D["Quadratic formula with B = −T, C = Δ<br/>λ = (T ± √D) / 2, where D = T² − 4Δ"]
    D --> E["ADD the two roots<br/>the ±√D parts cancel<br/>λ₁ + λ₂ = T = trace"]
    D --> F["MULTIPLY the two roots<br/>(T + √D)(T − √D) / 4 = (T² − D) / 4<br/>λ₁ λ₂ = Δ = det A"]
```

#### Stage 3 — Abstract: the derivation, step by step

**Step 1 — Expand the characteristic polynomial.**

$$
\det(A - \lambda I) = \det\begin{pmatrix} a-\lambda & b \\ c & d-\lambda \end{pmatrix} = (a-\lambda)(d-\lambda) - bc.
$$

Distribute: $(a-\lambda)(d-\lambda) = ad - a\lambda - d\lambda + \lambda^2$. Collecting like terms gives

$$
p(\lambda) = \lambda^2 - (a+d)\lambda + (ad - bc) = \lambda^2 - T\lambda + \Delta,
$$

where $T = \operatorname{tr}(A)$ and $\Delta = \det A$. **The trace and determinant are already sitting in the polynomial as its coefficients.**

**Step 2 — Solve it with the quadratic formula.** Use $B = -T$ and $C = \Delta$, and write $D = T^2 - 4\Delta$ for the discriminant:

$$
\lambda_1 = \frac{T + \sqrt{D}}{2}, \qquad \lambda_2 = \frac{T - \sqrt{D}}{2}.
$$

**Step 3 — Add the roots.**

$$
\lambda_1 + \lambda_2 = \frac{(T + \sqrt{D}) + (T - \sqrt{D})}{2} = \frac{2T}{2} = T.
$$

**Step 4 — Multiply the roots.** Distributing gives $(T+\sqrt{D})(T-\sqrt{D}) = T^2 - D$, because the cross terms $\pm T\sqrt{D}$ cancel. So

$$
\lambda_1 \lambda_2 = \frac{T^2 - D}{4} = \frac{T^2 - (T^2 - 4\Delta)}{4} = \frac{4\Delta}{4} = \Delta.
$$

**The invariants (for every 2×2 matrix in this unit's scope):**

$$
\boxed{\lambda_1 + \lambda_2 = \operatorname{tr}(A) = a + d} \qquad \boxed{\lambda_1 \lambda_2 = \det A = ad - bc}
$$

These are *consequences*, not definitions. The trace and determinant are defined from the entries. That they equal the sum and product of the eigenvalues had to be proved, and Steps 1–4 are that proof.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1 (fully annotated)

**Task.** Find the eigenvalues of $A = \begin{pmatrix} 1 & 2 \quad  3 & 2 \end{pmatrix}$ and check them.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Compute the checks first | $T = 1 + 2 = 3$, $\Delta = 1\cdot 2 - 2\cdot 3 = -4$ | Compute these directly from the matrix *before* solving. They are your answer key. |
| 2. Write the polynomial | $p(\lambda) = \lambda^2 - 3\lambda - 4$ | Step 1 of the derivation: the coefficients are $-T$ and $\Delta$. |
| 3. Factor | $(\lambda - 4)(\lambda + 1) = 0$ | Look for two numbers with product $-4$ and sum $-3$: these are $-4$ and $+1$. |
| 4. Zero-product property | $\lambda_1 = 4$, $\lambda_2 = -1$ | A product is zero only if a factor is zero. |
| 5. Sum check | $4 + (-1) = 3 = T$ ✓ | Must match the trace. |
| 6. Product check | $4 \cdot (-1) = -4 = \Delta$ ✓ | Must match the determinant. |
| 7. Geometric sanity check | $\det A < 0$, and exactly one eigenvalue is negative | A negative product needs one positive and one negative factor. The negative eigenvalue reverses one eigen-direction, and that reversal is the orientation flip that $\det A < 0$ signals (ch05.it01). |

#### Worked Example 2 — an error hunt

A student solves the same matrix differently. The student factors $\lambda^2 - 3\lambda - 4$ as $(\lambda + 4)(\lambda - 1)$ and reports eigenvalues $-4$ and $1$.

- Product check: $(-4)(1) = -4 = \Delta$ ✓, so this check is passed.
- Sum check: $-4 + 1 = -3 \neq 3$ ✗, so the error is caught.

**Diagnosis.** Swapping the signs of both roots keeps their product but negates their sum. That is why the sum check caught this mistake and the product check could not. **Run both checks; each one is blind to some errors.**

#### Faded Example — you finish the steps

**Task.** Find and check the eigenvalues of $A = \begin{pmatrix} 2 & 3 \quad  4 & 1 \end{pmatrix}$.

Step 1 is given: $T = 2 + 1 = 3$.

> [!question] Faded Step A  
> Compute $\Delta = \det A$ directly from the entries.

> [!check]- Answer & Why  
> $\Delta = 2\cdot 1 - 3\cdot 4 = 2 - 12 = -10$. It is computed from the matrix itself, not from any polynomial you might have written wrong. That keeps the check independent of the work it is checking.

Step 2 is given: $p(\lambda) = \lambda^2 - 3\lambda - 10$.

> [!question] Faded Step B  
> Factor $p(\lambda)$, find both eigenvalues, then run both checks.

> [!check]- Answer & Why  
> You need two numbers with product $-10$ and sum $-3$: these are $-5$ and $+2$. So $p(\lambda) = (\lambda - 5)(\lambda + 2)$, giving $\lambda_1 = 5$ and $\lambda_2 = -2$.  
> Sum: $5 + (-2) = 3 = T$ ✓. Product: $5 \cdot (-2) = -10 = \Delta$ ✓.  
> Sanity check: $\Delta < 0$ goes with one negative eigenvalue (an orientation flip). Both checks pass, and for a 2×2 matrix that settles it. Two numbers with a known sum $T$ and product $\Delta$ must be the roots of $\lambda^2 - T\lambda + \Delta$, which is exactly $p(\lambda)$.

#### Misconception Repair: "The eigenvalues are always the diagonal entries."

**Why it feels right.** The diagonal entries *always* pass the sum check, because they add to the trace by definition. So a learner who only checks sums will never notice the error.

**Refutation by counterexample.** For $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$, the diagonal guess is $\{4, 3\}$. Its product is $12$, but $\det A = 10$, so the product check fails. The true eigenvalues are $\{5, 2\}$.

**The causal reason.** The product of the diagonal entries is $ad$. The determinant is $ad - bc$. The diagonal guess matches the determinant only when $bc = 0$. Any nonzero off-diagonal "cross-talk" $bc$ shifts the constant term of $p(\lambda)$, and that moves its roots.

**The boundary where the belief is true.** If $b = 0$ or $c = 0$, the matrix is triangular. Then $p(\lambda) = (a-\lambda)(d-\lambda) - 0$, and the roots really are $a$ and $d$. This is the eigenvalue version of the triangular shortcut for determinants. "Diagonal entries = eigenvalues" is a special case, not a rule.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1 — Causal explanation  
> In two or three sentences, explain *why* the product of the eigenvalues of a 2×2 matrix must equal its determinant. Point to where the determinant appears in the characteristic polynomial, and to what happens when you multiply the two quadratic-formula roots.

> [!check]- Answer & Why  
> Expanding $\det(A - \lambda I)$ gives $\lambda^2 - T\lambda + \Delta$, so $\det A$ sits there as the constant term. The two roots are $(T \pm \sqrt{D})/2$. Multiplying them cancels the cross terms and leaves $(T^2 - D)/4$. Since $D = T^2 - 4\Delta$, this simplifies to $\Delta$.  
> Geometric version: area along the two eigen-directions is stretched by $\lambda_1$ and by $\lambda_2$. The total area factor is therefore $\lambda_1\lambda_2$, and the total area factor is $\det A$.  
> A strong answer names the constant term *and* the cancellation. Saying only "it's a formula" misses the cause.

> [!question] Exit 2 — Find a missing eigenvalue without solving  
> $A = \begin{pmatrix} 7 & -6 \quad  2 & 0 \end{pmatrix}$ has one eigenvalue $\lambda_1 = 3$. Find $\lambda_2$ using one check, then confirm it with the other check.

> [!check]- Answer & Why  
> $T = 7 + 0 = 7$, so $\lambda_2 = 7 - 3 = 4$.  
> Confirm: $\Delta = 7\cdot 0 - (-6)(2) = 12$, and $3 \cdot 4 = 12$ ✓.  
> The sum check *produced* the answer, and the independent product check *verified* it. Note that the diagonal guess $\{7, 0\}$ fails the product check ($0 \neq 12$), even though $A$ has a $0$ on its diagonal.

> [!question] Exit 3 — Transfer to a collapsing matrix  
> $A = \begin{pmatrix} 2 & 4 \quad  1 & 2 \end{pmatrix}$. Find both eigenvalues using only the trace and determinant. Then explain what the zero eigenvalue means geometrically.

> [!check]- Answer & Why  
> $\Delta = 2\cdot2 - 4\cdot1 = 0$ and $T = 4$. A product of $0$ forces one eigenvalue to be $0$ (zero-product property). The sum then gives the other: $0 + \lambda_2 = 4$, so $\lambda_2 = 4$.  
> Cross-check: $p(\lambda) = \lambda^2 - 4\lambda = \lambda(\lambda - 4)$ ✓.  
> Geometrically, $\det A = 0$ means $A$ collapses the plane onto a line (ch05). An eigenvalue of $0$ names the direction that gets crushed to the origin. A matrix with zero determinant always has $0$ as an eigenvalue, and this is the same fact seen from two sides.

> [!question] Exit 4 — Judge a claim  
> A classmate claims the eigenvalues of $\begin{pmatrix} 5 & 4 \quad  1 & 2 \end{pmatrix}$ are $6$ and $1$. Decide using only the two checks, and say whether passing both is enough.

> [!check]- Answer & Why  
> $T = 7$ and $6 + 1 = 7$ ✓. $\Delta = 10 - 4 = 6$ and $6 \cdot 1 = 6$ ✓.  
> For a 2×2 matrix, passing both checks *is* enough. The pair is then the root pair of $\lambda^2 - 7\lambda + 6 = (\lambda - 6)(\lambda - 1)$, which is exactly the characteristic polynomial. Passing only *one* check would not be enough: Worked Example 2 and the diagonal guess both passed a single check while wrong.

---

### Retention Anchors

**Core primitives**

- **Trace:** $\operatorname{tr}(A) = a + d$, the sum of the main-diagonal entries.
- **Characteristic polynomial (2×2):** $p(\lambda) = \lambda^2 - \operatorname{tr}(A)\,\lambda + \det A$.
- **Sum check:** $\lambda_1 + \lambda_2 = \operatorname{tr}(A)$.
- **Product check:** $\lambda_1\lambda_2 = \det A$.

**Causal edges**

- Expanding $\det(A - \lambda I)$ → trace and determinant become the coefficients → quadratic formula → $\pm\sqrt{D}$ cancels in the sum, and $T^2$ cancels in the product.
- Area is stretched by $\lambda_1$ along one eigen-direction and by $\lambda_2$ along the other → the area factor is $\lambda_1\lambda_2$ → this equals $\det A$ (ch05.it01).
- $\det A < 0$ → the eigenvalues have opposite signs → orientation flip. $\det A = 0$ → $0$ is an eigenvalue → collapse.

**Boundary conditions**

- The diagonal entries are the eigenvalues **only** when $bc = 0$ (triangular). Otherwise they pass the sum check and fail the product check.
- Each check alone is blind to some errors: the sum check misses the diagonal guess, and the product check misses a double sign flip. **Always run both.**
- Compute $T$ and $\Delta$ fresh from the matrix entries, never from your own (possibly wrong) polynomial.
- This unit proved the checks for 2×2 matrices with two different real eigenvalues. Unit 45 examines cases outside that setup.
