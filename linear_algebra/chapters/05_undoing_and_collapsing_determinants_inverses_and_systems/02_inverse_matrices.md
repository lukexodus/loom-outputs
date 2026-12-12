## Inverse Matrices

### Advance Organizer

**Where you are.** In the last unit you learned that a matrix transforms the plane, and that its determinant tells you how much area is scaled (and whether orientation flips). This unit asks the next natural question: **can a transformation be reversed?**

**Three things you already know, in one line each:**

- **Determinant as area scaling:** for $A=\begin{pmatrix}a&b\quad c&d\end{pmatrix}$, $\det A = ad-bc$ is the factor by which areas change, and $0$ means the plane collapsed.
- **Multiplication as composition:** $AB$ means "do $B$ first, then $A$," and the columns of $AB$ are $A$ applied to the columns of $B$.
- **Two equations, two unknowns:** elimination finds the one pair of numbers that satisfies both equations. We will use this to build the inverse.

**The problem this unit solves.** If a matrix $A$ moves a vector $v$ to $Av$, we want a second matrix that takes $Av$ back to $v$. We need to find that matrix and to know when it exists.

**Three new ideas:** *inverse as undo*, the *2×2 inverse formula*, and the *invertibility condition*.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> **(a)** The matrix $D=\begin{pmatrix}2&0\quad 0&3\end{pmatrix}$ stretches $x$-distances by 2 and $y$-distances by 3. Write a matrix you think undoes $D$.
>
> **(b)** The matrix $P=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ sends every point $(x,y)$ to $(x,0)$, flattening the plane onto the $x$-axis. Do you think any matrix can undo $P$? Why or why not?

> [!check]- Answer & Why  
> **(a)** $\begin{pmatrix}\tfrac12&0\quad 0&\tfrac13\end{pmatrix}$. Stretching by 2 is undone by shrinking to $\tfrac12$ of the size, and the same holds for 3 and $\tfrac13$. Check: $\begin{pmatrix}\tfrac12&0\quad 0&\tfrac13\end{pmatrix}\begin{pmatrix}2&0\quad 0&3\end{pmatrix}=I$.
>
> **(b)** No. $P$ sends both $(3,1)$ and $(3,5)$ to $(3,0)$. An undoing matrix would have to send $(3,0)$ back to *both* places at once, and a transformation gives each input exactly one output. Information was destroyed, so nothing can restore it. The rest of the unit makes this precise.

### Concrete-to-Abstract Model

#### Concrete: undoing a shear

The shear $S=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ has columns $(1,0)$ and $(1,1)$, so it sends:

- $(1,0)\mapsto(1,0)$
- $(0,1)\mapsto(1,1)$

An undoing transformation must run these arrows backwards. Call it $S^{-1}$. It must send $(1,0)\mapsto(1,0)$ and $(1,1)\mapsto(0,1)$.

We still need where $S^{-1}$ sends $(0,1)$. Since linearity lets us split vectors, write $(0,1)=(1,1)-(1,0)$. Then

$$
S^{-1}(0,1)=S^{-1}(1,1)-S^{-1}(1,0)=(0,1)-(1,0)=(-1,1).
$$

The columns of $S^{-1}$ are where the basis vectors land, so

$$
S^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}.
$$

**Check by composition:** $S^{-1}S=\begin{pmatrix}1&-1\quad 0&1\end{pmatrix}\begin{pmatrix}1&1\quad 0&1\end{pmatrix}=\begin{pmatrix}1&0\quad 0&1\end{pmatrix}=I$. Doing $S$ and then $S^{-1}$ changes nothing.

#### Representational: the undo loop

```mermaid
flowchart LR
    V["vector v"] -->|"apply A"| W["landing point Av"]
    W -->|"apply A⁻¹"| V2["v again"]
    V2 -.->|"same as doing nothing: I"| V
```

Reading the diagram: the whole round trip $A^{-1}A$ must equal the **identity matrix** $I$, which leaves every vector unchanged. This is the definition.

> **Definition.** A matrix $B$ is an **inverse** of $A$ when $BA=I$ and $AB=I$. We write $B=A^{-1}$ and call $A$ **invertible** (a matrix that can be undone). The $-1$ is a *name*, not an exponent you can compute with ordinary arithmetic: $A^{-1}$ does **not** mean "$1/A$."

#### Abstract: deriving the 2×2 formula from $AB=I$

Let $A=\begin{pmatrix}a&b\quad c&d\end{pmatrix}$ and look for $B=\begin{pmatrix}p&q\quad r&s\end{pmatrix}$ with $AB=I$. The columns of $AB$ are $A$ applied to the columns of $B$, and the columns of $I$ are $(1,0)$ and $(0,1)$. So $AB=I$ splits into **two small systems**, one per column of $B$.

**First column of $B$:** $A\binom{p}{r}=\binom10$

$$
ap+br=1,\qquad cp+dr=0.
$$

*Eliminate $r$:* multiply the first equation by $d$ and the second by $b$, then subtract. This gives $(ad-bc)\,p=d$.  
*Eliminate $p$:* multiply the first by $c$ and the second by $a$, then subtract the first from the second. This gives $(ad-bc)\,r=-c$.

**Second column of $B$:** $A\binom{q}{s}=\binom01$, which gives $aq+bs=0$ and $cq+ds=1$. The same eliminations give $(ad-bc)\,q=-b$ and $(ad-bc)\,s=a$.

Every unknown is multiplied by the same quantity, $\Delta=ad-bc$, which is the determinant. We found

$$
\Delta p=d,\quad \Delta q=-b,\quad \Delta r=-c,\quad \Delta s=a.
$$

**If $\Delta\neq0$**, divide by it:

$$
\boxed{A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}}
$$

In words: **swap the diagonal entries, negate the off-diagonal entries, divide everything by the determinant.**

**Verify it works** (derivation alone is not proof that it works; test it):

$$
A\cdot\tfrac1\Delta\begin{pmatrix}d&-b\\-c&a\end{pmatrix}=\tfrac1\Delta\begin{pmatrix}ad-bc&-ab+ba\\cd-dc&-cb+da\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}.
$$

Multiplying in the other order, $BA$, gives $I$ the same way, so $B$ undoes $A$ both ways.

#### The invariant: when does an inverse exist?

**If $\Delta=0$**, the equations above read $0=d,\ 0=-b,\ 0=-c,\ 0=a$. That forces $A$ to be the zero matrix, and the zero matrix times anything is the zero matrix, never $I$. So no $B$ can exist.

> **Invertibility condition.** A 2×2 matrix is invertible exactly when $\det A\neq0$.

The picture matches the algebra. A zero determinant means the plane collapsed onto a line (or a point), so many inputs share one output:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 230" role="img" font-family="sans-serif" font-size="13">  
 <title>Collapse cannot be undone (svg_diagram)</title>  
 <text x="40" y="18" fill="currentColor">Input plane</text>  
 <line x1="50" y1="190" x2="220" y2="190" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
 <line x1="50" y1="190" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
 <circle cx="125" cy="165" r="5" fill="currentColor" />  
 <text x="133" y="169" fill="currentColor">(3, 1)</text>  
 <circle cx="125" cy="65" r="5" fill="currentColor" />  
 <text x="133" y="69" fill="currentColor">(3, 5)</text>  
 <text x="320" y="18" fill="currentColor">Output: everything lands on the x-axis</text>  
 <line x1="320" y1="190" x2="520" y2="190" stroke="currentColor" stroke-width="3" marker-end="url(#arr)" />  
 <circle cx="395" cy="190" r="6" fill="currentColor" />  
 <text x="375" y="215" fill="currentColor">(3, 0)</text>  
 <line x1="132" y1="167" x2="388" y2="188" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,3" marker-end="url(#arr)" />  
 <line x1="132" y1="68" x2="388" y2="185" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,3" marker-end="url(#arr)" />  
 <text x="225" y="120" fill="currentColor">two inputs,</text>  
 <text x="225" y="137" fill="currentColor">one output</text>  
</svg>

An undo rule would have to send $(3,0)$ to two different places, which no transformation can do.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: invert $A=\begin{pmatrix}4&3\quad 2&2\end{pmatrix}$ and use it

| Step | Action | Why |
| --- | --- | --- |
| 1 | $\Delta=4\cdot2-3\cdot2=8-6=2$ | The inverse exists only if $\Delta\ne0$. Here $2\neq0$, so we may proceed. |
| 2 | Swap the diagonal: $4\leftrightarrow2$, giving $\begin{pmatrix}2&\cdot\quad \cdot&4\end{pmatrix}$ | This is the $d$ and $a$ in the formula. |
| 3 | Negate the off-diagonal: $3\to-3$, $2\to-2$, giving $\begin{pmatrix}2&-3\quad -2&4\end{pmatrix}$ | This is the $-b$ and $-c$ in the formula. |
| 4 | Divide by $\Delta=2$: $A^{-1}=\begin{pmatrix}1&-\tfrac32\quad -1&2\end{pmatrix}$ | The $\tfrac1\Delta$ in front of the matrix. |
| 5 | **Check:** row 1 of $A$ with column 1 of $A^{-1}$: $4(1)+3(-1)=1$. Row 1 with column 2: $4(-\tfrac32)+3(2)=0$. Row 2 with column 1: $2(1)+2(-1)=0$. Row 2 with column 2: $2(-\tfrac32)+2(2)=1$. | The result is $I$, as required. |

**Using the undo.** Suppose $A$ sent some unknown vector $v$ to $(7,4)$. Applying the undo gives

$$
v=A^{-1}\binom74=\binom{7-\tfrac32\cdot4}{-7+2\cdot4}=\binom{1}{1}.
$$

Test: $A\binom11=\binom{4+3}{2+2}=\binom74$. ✓ (This is the same answer elimination would give for "which $(x,y)$ satisfies $4x+3y=7$ and $2x+2y=4$?")

#### Faded example: your turn

> [!question] Faded Step  
> Invert $M=\begin{pmatrix}5&2\quad 3&1\end{pmatrix}$.
>
> **Step 1 (done for you):** $\Delta=5\cdot1-2\cdot3=-1$. This is negative, which means orientation flips, but it is *not zero*, so an inverse exists.
>
> **Steps 2–4 (you):** Swap the diagonal, negate the off-diagonal, then divide by $\Delta$. Then check one entry of $MM^{-1}$ of your choice.

> [!check]- Answer & Why  
> Swap the diagonal: $\begin{pmatrix}1&\cdot\quad \cdot&5\end{pmatrix}$. Negate the off-diagonal: $\begin{pmatrix}1&-2\quad -3&5\end{pmatrix}$. Divide by $-1$ (which flips every sign):
>
> $$
> M^{-1}=\begin{pmatrix}-1&2\\3&-5\end{pmatrix}.
> $$
>
> Full check: row 1 of $M$ times column 1: $5(-1)+2(3)=1$; row 1 times column 2: $5(2)+2(-5)=0$; row 2 times column 1: $3(-1)+1(3)=0$; row 2 times column 2: $3(2)+1(-5)=1$. That gives $I$. The key idea is that a negative determinant does *not* block the inverse. Only $\Delta=0$ does.

> [!question] Faded Step: collapse diagnosis  
> Let $N=\begin{pmatrix}2&6\quad 1&3\end{pmatrix}$. Compute $\det N$. Then find two *different* input vectors that $N$ sends to the same output, to show no undo can exist.

> [!check]- Answer & Why  
> $\det N=2\cdot3-6\cdot1=0$, so $N$ is not invertible. The columns $(2,1)$ and $(6,3)$ point along the same line, so every output lies on that line. Concretely, $N\binom30=3\binom21=\binom63$ and $N\binom01=\binom63$. Two different inputs, $(3,0)$ and $(0,1)$, land on the same point $(6,3)$. An undo would have to send $(6,3)$ to both, which is impossible. This is the same collapse as in the picture, and it shows why the formula's division by $\Delta$ must fail when $\Delta=0$.

#### Misconception repair: "just take the reciprocal of each entry"

A tempting idea: the reciprocal of $4$ is $\tfrac14$, so build the inverse by replacing each entry with its reciprocal. Test it on $A=\begin{pmatrix}4&3\quad 2&2\end{pmatrix}$:

$$
R=\begin{pmatrix}\tfrac14&\tfrac13\\\tfrac12&\tfrac12\end{pmatrix},\qquad \text{row 1 of }A\text{ times column 1 of }R:\ 4\cdot\tfrac14+3\cdot\tfrac12=\tfrac52\neq1.
$$

So $AR\neq I$ and the idea fails at the first entry. There is a second, structural reason: the shear $S=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ has a $0$ entry, and $\tfrac10$ does not exist, yet $S$ has the inverse $\begin{pmatrix}1&-1\quad 0&1\end{pmatrix}$.

**Why the idea feels right.** For the stretch $D=\begin{pmatrix}2&0\quad 0&3\end{pmatrix}$ the inverse really is diagonal with $\tfrac12,\tfrac13$. But that works only because each axis is handled *separately*. In general, every output coordinate mixes both input coordinates, so undoing must untangle the mixing, which is what swapping, negating, and dividing by $\Delta$ accomplish.

### Exit Check (Production & Transfer)

> [!question] Explain  
> In your own words, explain *why* a matrix with $\det=0$ cannot have an inverse. Use both the picture (what happens to the plane) and the algebra (what happens in the formula).

> [!check]- Answer & Why  
> **Picture:** $\det=0$ means the plane is collapsed onto a line or a point, so different inputs land on the same output. An undo would have to return that single output to several different places, but a transformation gives each input exactly one result. The information about where each point started is gone.
>
> **Algebra:** The inverse formula divides by $ad-bc$, and dividing by zero is undefined. Our derivation made this unavoidable: solving $AB=I$ gave $(ad-bc)p=d$, $(ad-bc)q=-b$, and so on. If $ad-bc=0$, these force $a=b=c=d=0$, and then $AB=0\ne I$.
>
> Both explanations say the same thing: zero determinant means irreversible loss.

> [!question] Apply (new situation)  
> **(a)** The rotation by $90^\circ$ counterclockwise is $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$. Use the formula to find $R^{-1}$, and say what transformation it is.
>
> **(b)** For which value of $k$ is $T=\begin{pmatrix}k&2\quad 3&6\end{pmatrix}$ *not* invertible? Describe what $T$ does to the plane at that value.

> [!check]- Answer & Why  
> **(a)** $\det R=0\cdot0-(-1)(1)=1\neq0$. Swap the diagonal (both entries are $0$, so nothing changes) and negate the off-diagonal: $\begin{pmatrix}0&1\quad -1&0\end{pmatrix}$. Dividing by $1$ changes nothing, so $R^{-1}=\begin{pmatrix}0&1\quad -1&0\end{pmatrix}$. This sends $(1,0)\mapsto(0,-1)$ and $(0,1)\mapsto(1,0)$, which is the rotation by $90^\circ$ *clockwise*. That is exactly what undoing a counterclockwise quarter turn should be, so the algebra agrees with the geometry.
>
> **(b)** $\det T=6k-6$. This is zero when $k=1$. Then $T=\begin{pmatrix}1&2\quad 3&6\end{pmatrix}$ has columns $(1,3)$ and $(2,6)$, and the second is twice the first. Every output lies on the line through $(1,3)$, so the plane collapses onto that line and cannot be restored.

### Retention Anchors

**Core primitives**

- **Inverse:** $A^{-1}$ is the matrix with $A^{-1}A=AA^{-1}=I$. It is the undo transformation.
- **2×2 formula:** $\begin{pmatrix}a&b\quad c&d\end{pmatrix}^{-1}=\dfrac{1}{ad-bc}\begin{pmatrix}d&-b\quad -c&a\end{pmatrix}$. In words: swap the diagonal, negate the off-diagonal, divide by the determinant.
- **Invertibility condition:** the inverse exists exactly when $ad-bc\neq0$.

**Causal edges**

- $AB=I$ splits into two "two equations, two unknowns" problems, one per column of $B$. Elimination makes $ad-bc$ appear in every answer, which is why it is the determinant that governs invertibility.
- Zero determinant $\Rightarrow$ collapse $\Rightarrow$ different inputs share an output $\Rightarrow$ no undo is possible.
- Always check a computed inverse by multiplying: you should get $I$.

**Boundary conditions**

- The inverse is **not** the entry-by-entry reciprocal. The notation $A^{-1}$ does not mean $1/A$.
- A *negative* determinant is fine: orientation flips, but nothing is lost.
- The swap-negate-divide recipe is for **2×2 matrices only**. Larger matrices need a more systematic step-by-step method, which is the topic of the next unit, *Gaussian Elimination*.
