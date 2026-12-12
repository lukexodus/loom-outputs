## Missing and Repeated Eigen-Directions

### Advance Organizer

**Refresher (ch06.it03, Finding Eigenvectors):** once you have an eigenvalue $\lambda$, its eigenvectors are the nonzero vectors in the null space of $A - \lambda I$, and that null space is the eigenspace for $\lambda$.

So far every example has behaved nicely. You found the characteristic polynomial, it had two different real roots, each root gave one line of eigenvectors, and you ended with two independent eigen-directions. This unit covers the two ways that pattern breaks for a 2×2 matrix:

1. **The roots are not real numbers.** The quadratic has no real solution, so there is no real eigenvalue and no real eigen-direction at all.
2. **The two roots are the same number.** One eigenvalue gets counted twice. That can give *every* direction, or it can give *only one*.

These are not exotic edge cases. They are three motions you met in ch03.it03 (A Gallery of Motions): **rotation, uniform scaling, and shear.** The problem this unit solves is diagnosis. Given a 2×2 matrix, you should be able to say in advance how many independent eigen-directions it has, and then confirm it with algebra. The next unit carries the same diagnosis into 3×3 problems.

> [!question] Entry Prediction  
> Picture three motions of the plane:
>
> - **R:** rotate everything $90^\circ$ counterclockwise.
> - **S:** scale everything by 2 (uniform scaling).
> - **H:** shear right, so $(x, y) \mapsto (x + y,\ y)$.
>
> An eigen-direction is a line through the origin that the motion keeps on itself. For each motion, predict how many independent eigen-directions it has: 0, 1, 2, or "infinitely many lines." Commit before reading on.
>
> > [!check]- Answer & Why
> >
> > - **R: 0.** A $90^\circ$ turn moves every arrow off its own line, so no line through the origin stays put.
> > - **S: every line.** Doubling an arrow keeps it on its line, whatever its direction. You can pick any two non-parallel arrows as independent eigenvectors.
> > - **H: exactly 1.** Arrows along the $x$-axis slide along themselves, since $(x, 0) \mapsto (x, 0)$. Any arrow with $y \neq 0$ gets tilted.
> >
> > S and H both turn out to have a repeated eigenvalue, but they land at opposite extremes. That contrast is the main idea of this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: watch what each motion does to arrows

Draw a few arrows from the origin and apply each motion. Then ask a single question: **does any arrow stay on its own line?**

(svg_diagram) Three motions, with eigen-directions shown as thick lines  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" font-family="sans-serif" font-size="12">

<title>(svg_diagram) Rotation, uniform scaling, and shear: which lines survive</title>  
<g transform="translate(100,110)">  
<line x1="-80" y1="0" x2="80" y2="0" stroke="#999" /><line x1="0" y1="-80" x2="0" y2="80" stroke="#999" />  
<line x1="0" y1="0" x2="50" y2="-20" stroke="#36c" stroke-width="2" />  
<line x1="0" y1="0" x2="20" y2="-50" stroke="#c33" stroke-width="2" stroke-dasharray="4,3" />  
<text x="-60" y="-90">R: rotate 90°</text>  
<text x="-75" y="100">blue → red: line changes</text>  
</g>  
<g transform="translate(300,110)">  
<line x1="-80" y1="80" x2="80" y2="-80" stroke="#2a2" stroke-width="4" />  
<line x1="-80" y1="0" x2="80" y2="0" stroke="#2a2" stroke-width="4" />  
<line x1="0" y1="-80" x2="0" y2="80" stroke="#2a2" stroke-width="4" />  
<line x1="-80" y1="-30" x2="80" y2="30" stroke="#2a2" stroke-width="4" />  
<text x="-55" y="-90">S: scale by 2</text>  
<text x="-70" y="100">every line survives</text>  
</g>  
<g transform="translate(500,110)">  
<line x1="-80" y1="0" x2="80" y2="0" stroke="#2a2" stroke-width="4" />  
<line x1="0" y1="0" x2="0" y2="-50" stroke="#36c" stroke-width="2" />  
<line x1="0" y1="0" x2="50" y2="-50" stroke="#c33" stroke-width="2" stroke-dasharray="4,3" />  
<text x="-50" y="-90">H: shear</text>  
<text x="-70" y="100">only the x-axis survives</text>  
</g>  
</svg>

#### Representational: the characteristic polynomial for each motion

| Motion | Matrix $A$ | $\det(A - \lambda I)$ | Roots |
| --- | --- | --- | --- |
| R: rotate $90^\circ$ | $\begin{pmatrix} 0 & -1 \quad  1 & 0 \end{pmatrix}$ | $\lambda^2 + 1$ | none real |
| S: scale by 2 | $\begin{pmatrix} 2 & 0 \quad  0 & 2 \end{pmatrix}$ | $(2-\lambda)^2$ | $2, 2$ |
| H: shear | $\begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$ | $(1-\lambda)^2$ | $1, 1$ |

To get R's entry, write $\det\begin{pmatrix} -\lambda & -1 \quad  1 & -\lambda \end{pmatrix} = \lambda^2 - (-1)(1) = \lambda^2 + 1$.

The table already separates R from the other two. S and H have the *same kind* of polynomial, a single root repeated, yet the pictures show they behave completely differently. So the root count alone cannot tell you the direction count. You also have to look inside $A - \lambda I$.

#### Abstract: three new terms

- **No real eigenvalues:** the characteristic polynomial has no real roots. With no real $\lambda$, there is no real nonzero $v$ with $Av = \lambda v$, so no line through the origin is kept on itself.
- **Repeated eigenvalue:** a root that appears twice in the characteristic polynomial. "$(2 - \lambda)^2$" means the root 2 is counted twice.
- **Defective matrix:** a matrix that has *fewer* independent eigenvectors than its size, counting only eigenvalues that are real numbers. For 2×2, defective means a repeated real eigenvalue that gives only one eigen-direction. H is defective. S is not.

*Scope note:* the roots of $\lambda^2 + 1$ do exist as numbers outside the real line. Later courses work with them. This unit uses real numbers only, so for us R simply has no eigen-directions.

---

### First-Principles Mechanism & Misconceptions

#### Why the discriminant decides everything for 2×2

For any 2×2 matrix $A = \begin{pmatrix} a & b \quad  c & d \end{pmatrix}$, expanding $\det(A - \lambda I)$ gives

$$
\lambda^2 - (\text{tr}A)\,\lambda + \det A = 0,
$$

where $\text{tr}A = a + d$. This is an ordinary quadratic, which links straight back to ch00.it08, Quadratic Equations. Its discriminant is

$$
\Delta = (\text{tr}A)^2 - 4\det A.
$$

- **$\Delta > 0$:** two different real eigenvalues. Each gives at least one eigen-direction, and the two directions *must* differ. If one arrow sat on both lines, $A$ would scale it by two different numbers at once, which is impossible for a nonzero arrow. So you always get two independent directions.
- **$\Delta < 0$:** no real eigenvalues, so no real eigen-directions.
- **$\Delta = 0$:** one repeated eigenvalue $\lambda = \tfrac{\text{tr}A}{2}$. Now you have to look closer.

#### Why a repeated eigenvalue splits into two outcomes

At the repeated $\lambda$, the matrix $A - \lambda I$ has zero determinant, so its rank is 0 or 1. There are only two possibilities:

- **Rank 0:** every entry of $A - \lambda I$ is zero. Then $A = \lambda I$, which is uniform scaling. Every vector solves $(A - \lambda I)v = 0$, so the eigenspace is the whole plane.
- **Rank 1:** one independent row remains, which imposes one real equation on $v$. The solutions form one line, giving one eigen-direction. The matrix is **defective**.

**The 2×2 invariant:** if $A$ has a repeated eigenvalue $\lambda$, then $A$ has two independent eigen-directions *exactly when* $A = \lambda I$. Otherwise it is defective.

```mermaid
flowchart TD
  A["2×2 matrix A"] --> B["Δ = (tr A)² − 4 det A"]
  B -->|"Δ > 0"| C["Two different real λ → two independent directions"]
  B -->|"Δ < 0"| D["No real λ → no real directions (rotation-like)"]
  B -->|"Δ = 0"| E["Repeated λ = tr A / 2"]
  E --> F{"Is A − λI the zero matrix?"}
  F -->|"yes: A = λI"| G["Every direction (uniform scaling)"]
  F -->|"no: rank 1"| H["One direction → defective (shear-like)"]
```

#### Misconception 1

> [!question] Predict  
> "Every 2×2 matrix has two independent real eigenvectors. You just have to solve hard enough to find them." True?
>
> > [!check]- Answer & Why  
> > **Refute:** the $90^\circ$ rotation gives $\lambda^2 + 1 = 0$, so $\lambda^2 = -1$, and no real number squares to a negative. There is no real $\lambda$ to plug in, so there are zero eigenvectors. The shear does have a real eigenvalue, but solving $(A - I)v = 0$ gives only the $x$-axis line, which is one direction, not two.
> >
> > **Repair:** two independent real eigen-directions are guaranteed only when $\Delta > 0$, or when $A = \lambda I$. A missing direction reflects the geometry of the motion. It is not a calculation mistake.

#### Misconception 2

> [!question] Predict  
> "A repeated eigenvalue always means there is only one eigenvector direction." True?
>
> > [!check]- Answer & Why  
> > **Refute:** for S $= 2I$, the eigenvalue 2 is repeated, and $A - 2I$ is the zero matrix. Every nonzero vector solves $0 \cdot v = 0$, so every direction is an eigen-direction.
> >
> > **Repair:** the root count says how many times $\lambda$ appears in the polynomial. The direction count is the dimension of the null space of $A - \lambda I$. These two numbers can differ. A repeated root gives either the whole plane (when $A = \lambda I$) or a single line (defective).

---

### Contrasting Cases

#### Worked Example: the shear, fully explained

$H = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$

1. **Trace and determinant.** $\text{tr}H = 2$ and $\det H = 1$. *Why:* these fix the quadratic without expanding anything.
2. **Discriminant.** $\Delta = 2^2 - 4(1) = 0$, so there is one repeated root, $\lambda = 2/2 = 1$. *Check:* the sum $1 + 1 = 2$ matches the trace, and the product $1 \cdot 1 = 1$ matches the determinant.
3. **Build $A - \lambda I$.** $H - I = \begin{pmatrix} 0 & 1 \quad  0 & 0 \end{pmatrix}$. This is not the zero matrix, so we expect one direction.
4. **Solve.** $(H - I)\begin{pmatrix} x \quad  y \end{pmatrix} = \begin{pmatrix} y \quad  0 \end{pmatrix} = 0$ forces $y = 0$, with $x$ free. The eigenspace is the $x$-axis, spanned by $\begin{pmatrix} 1 \quad  0 \end{pmatrix}$.
5. **Check by substitution.** $H\begin{pmatrix} 1 \quad  0 \end{pmatrix} = \begin{pmatrix} 1 \quad  0 \end{pmatrix} = 1 \cdot \begin{pmatrix} 1 \quad  0 \end{pmatrix}$ ✓. Also try $\begin{pmatrix} 0 \quad  1 \end{pmatrix} \mapsto \begin{pmatrix} 1 \quad  1 \end{pmatrix}$, which is not a multiple of the original, so that direction is not kept.

**Verdict:** H is defective, with one eigen-direction.

#### Faded Example: a scaled shear

$K = \begin{pmatrix} 3 & 2 \quad  0 & 3 \end{pmatrix}$

> [!question] Step 1–2: Find $\Delta$ and the eigenvalue(s).
>
> > [!check]- Answer & Why  
> > $\text{tr}K = 6$ and $\det K = 9$, so $\Delta = 36 - 36 = 0$. The repeated eigenvalue is $\lambda = 3$. A zero discriminant means one root counted twice.

> [!question] Step 3–4: Is $K - 3I$ zero? Find the eigenspace.
>
> > [!check]- Answer & Why  
> > $K - 3I = \begin{pmatrix} 0 & 2 \quad  0 & 0 \end{pmatrix}$, which is not zero. Solving gives $2y = 0$, so $y = 0$. The only eigen-direction is the $x$-axis, so $K$ is **defective**. Scaling a shear by 3 does not repair it, because $K - 3I$ still has a nonzero entry.

#### Side-by-side

| Matrix | Motion | $\Delta$ | Eigenvalues | $A - \lambda I$ zero? | Directions |
| --- | --- | --- | --- | --- | --- |
| $\begin{pmatrix} 0 & -1 \quad  1 & 0 \end{pmatrix}$ | rotate $90^\circ$ | $-4$ | none real | n/a | 0 |
| $\begin{pmatrix} -1 & 0 \quad  0 & -1 \end{pmatrix}$ | rotate $180^\circ$ | $0$ | $-1, -1$ | yes | every |
| $\begin{pmatrix} 2 & 0 \quad  0 & 2 \end{pmatrix}$ | uniform scale | $0$ | $2, 2$ | yes | every |
| $\begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$ | shear | $0$ | $1, 1$ | no | 1 (defective) |
| $\begin{pmatrix} 3 & 1 \quad  0 & 2 \end{pmatrix}$ | stretch + tilt | $1$ | $3, 2$ | n/a | 2 |

**Non-example of "rotations have no eigenvectors":** the $180^\circ$ rotation equals uniform scaling by $-1$, because every arrow flips onto its own line. So "rotation" by itself does not decide the answer. The angle does.

**For the last row:** $A - 2I = \begin{pmatrix} 1 & 1 \quad  0 & 0 \end{pmatrix}$, which gives $x + y = 0$, so the direction is $\begin{pmatrix} 1 \quad  -1 \end{pmatrix}$. The other eigenvalue, 3, gives $\begin{pmatrix} 1 \quad  0 \end{pmatrix}$. That is two independent directions, as $\Delta > 0$ guarantees.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two sentences why a 2×2 matrix with a repeated eigenvalue $\lambda$ has either every direction or exactly one direction, and never something in between.
>
> > [!check]- Answer & Why  
> > The matrix $A - \lambda I$ has zero determinant, so its rank is 0 or 1. Rank 0 means $A = \lambda I$, so the null space is the whole plane. Rank 1 leaves one real equation, so the null space is a single line. A 2×2 rank can only take those values, so no third outcome is possible.

> [!question] 2. Discrimination  
> Classify each matrix as: no real directions, every direction, one direction (defective), or two directions.  
> (a) $\begin{pmatrix} 4 & 0 \quad  0 & 4 \end{pmatrix}$ (b) $\begin{pmatrix} 4 & 2 \quad  0 & 4 \end{pmatrix}$ (c) $\begin{pmatrix} 0 & 1 \quad  -1 & 0 \end{pmatrix}$ (d) $\begin{pmatrix} 1 & 2 \quad  3 & 2 \end{pmatrix}$
>
> > [!check]- Answer & Why  
> > (a) **Every direction.** $\Delta = 64 - 64 = 0$, and $A - 4I = 0$.  
> > (b) **Defective.** $\Delta = 0$, but $A - 4I$ has a 2 in it, so only the $x$-axis works.  
> > (c) **None.** $\text{tr} = 0$ and $\det = 1$, so $\Delta = -4 < 0$. This is a $90^\circ$ clockwise rotation.  
> > (d) **Two.** $\text{tr} = 3$ and $\det = 2 - 6 = -4$, so $\Delta = 9 + 16 = 25 > 0$. The eigenvalues are $\tfrac{3 \pm 5}{2} = 4$ and $-1$.

> [!question] 3. Novel transfer  
> $M = \begin{pmatrix} 2 & 1 \quad  -1 & 0 \end{pmatrix}$ does not look like a shear. Diagnose it fully: find the eigenvalue(s), the eigen-direction(s), and whether it is defective. Check your vector by substitution.
>
> > [!check]- Answer & Why  
> > $\text{tr} = 2$ and $\det = 0 - (-1) = 1$, so $\Delta = 4 - 4 = 0$ and $\lambda = 1$, repeated.  
> > $M - I = \begin{pmatrix} 1 & 1 \quad  -1 & -1 \end{pmatrix}$ is not zero. Both rows say $x + y = 0$, so the direction is $\begin{pmatrix} 1 \quad  -1 \end{pmatrix}$.  
> > Check: $M\begin{pmatrix} 1 \quad  -1 \end{pmatrix} = \begin{pmatrix} 2 - 1 \quad  -1 + 0 \end{pmatrix} = \begin{pmatrix} 1 \quad  -1 \end{pmatrix}$ ✓.  
> > $M$ is **defective**. It is a shear in disguise: you cannot spot one from the entries, but the test of $\Delta = 0$ plus $A - \lambda I \neq 0$ finds it.

> [!question] 4. Spiral link (ch00.it08 Quadratic Equations, ch03.it03 Gallery of Motions)  
> The rotation by angle $\theta$ is $\begin{pmatrix} \cos\theta & -\sin\theta \quad  \sin\theta & \cos\theta \end{pmatrix}$. Use the discriminant to find every angle in $0^\circ \le \theta < 360^\circ$ for which the rotation has a real eigen-direction.
>
> > [!check]- Answer & Why  
> > $\text{tr} = 2\cos\theta$ and $\det = \cos^2\theta + \sin^2\theta = 1$. So $\Delta = 4\cos^2\theta - 4 = -4\sin^2\theta$.  
> > This is never positive, and it equals zero only when $\sin\theta = 0$, that is, at $\theta = 0^\circ$ or $180^\circ$.  
> > At those angles the matrix is $I$ or $-I$. Both are uniform scalings, so every direction works.  
> > At every other angle there are no real eigen-directions. The quadratic's discriminant says exactly what the picture says: a genuine turn moves every line.

---

### Retention Anchors

- **Primitive:** for a 2×2 matrix, the characteristic polynomial is $\lambda^2 - (\text{tr}A)\lambda + \det A$, and its discriminant $\Delta = (\text{tr}A)^2 - 4\det A$ sorts every case.
- **Causal edge:** if $\Delta > 0$, there are two different eigenvalues and so two independent directions. One arrow cannot be scaled by two different numbers.
- **Causal edge:** if $\Delta < 0$, there are no real eigenvalues and no real eigen-directions. This is the rotation signature.
- **Causal edge:** if $\Delta = 0$, the eigenvalue is repeated. Then $A - \lambda I = 0$ gives every direction (uniform scaling), and $A - \lambda I \neq 0$ gives one direction, which makes the matrix **defective** (the shear signature).
- **Invariant:** a 2×2 matrix with a repeated eigenvalue has two independent directions exactly when $A = \lambda I$.
- **Refuted:** "every 2×2 matrix has two independent real eigenvectors." The rotation has 0 and the shear has 1.
- **Refuted:** "a repeated eigenvalue means one direction." Uniform scaling has a repeated eigenvalue and every direction.
- **Remember the three motions:** rotation means *none*, uniform scaling means *all*, and shear means *one*.
