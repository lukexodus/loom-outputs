## Directions That Do Not Turn

### Advance Organizer

**Where this fits.** In Chapters 3 to 5 you learned to read a matrix as a motion of the plane and to ask when that motion can be undone. Most arrows turn when a matrix acts on them. This chapter asks the opposite question: **are there arrows that do not turn?**

**The problem it solves.** A motion such as a stretch, a flip, or a squash can look complicated as a grid of numbers. If you can find the lines it leaves in place, you can describe the whole motion with one stretch factor per line. The later units use this to make hard computations easy.

**Refreshers.** From *A Gallery of Motions* (ch03.it03): scalings, reflections, projections, shears, and rotations are each a matrix, and its columns are where the standard unit vectors $\mathbf{e}_1=(1,0)$ and $\mathbf{e}_2=(0,1)$ land. From *When Can a Motion Be Undone?* (ch05.it06): a motion that squashes some nonzero arrow onto the origin cannot be undone, because that arrow's original is lost.

**New words, introduced in this unit:**

| Term | Plain meaning (made precise below) |
| --- | --- |
| **eigenvector** | a *nonzero* arrow that the matrix sends onto its own line through the origin |
| **eigenvalue** | the stretch factor that goes with that arrow (it can be negative or zero) |

("Eigen" is German for "own" or "characteristic": the matrix's own special directions.)

> [!question] Entry Prediction  
> The matrix $S=\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$ stretches the horizontal direction by 3 and the vertical direction by 2. Without computing, guess: when $S$ acts on each of the arrows $(1,0)$, $(0,1)$, and $(1,1)$, which one ends up pointing in a *different direction* than it started?
>
> > [!check]- Answer & Why  
> > Only $(1,1)$ changes direction. It is the sum of a horizontal piece and a vertical piece, and those pieces are stretched by *different* amounts (3 and 2), so the result tilts. $(1,0)$ and $(0,1)$ each have only one piece, so they are stretched evenly and keep their direction. You will confirm the arithmetic next.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (scalings)

Apply $S$ to three arrows. Each output is a combination of the columns $(3,0)$ and $(0,2)$:

- $S\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}3\quad 0\end{pmatrix}$. This is the same arrow, 3 times as long, on the same line.
- $S\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad 2\end{pmatrix}$. It is on the same line, 2 times as long.
- $S\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}3\quad 2\end{pmatrix}$. The slope changed from 1 to $\tfrac23$, so the arrow left its line.

**Why this happens (causal rationale).** $S$ stretches the whole horizontal axis by 3 and the whole vertical axis by 2. An arrow lying *on* an axis only feels one stretch, so it stays on its line. An arrow between the axes feels two different stretches at once and gets bent.

#### Stage 2: Representational (the three surprising motions)

The picture shows one preserved arrow (solid) and where its image lands (dashed) for three motions. Notice that the image always lies on the same line through the origin as the original.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" role="img" aria-label="Three motions: scaling stretches an arrow by 3, reflection flips an arrow to the opposite side by factor negative 1, projection collapses an arrow to the origin by factor 0 (svg_diagram)">  
 <title>Preserved lines and stretch factors (svg_diagram)</title>  
 <g stroke="#888" stroke-width="1">  
 <line x1="10" y1="100" x2="190" y2="100" /><line x1="100" y1="10" x2="100" y2="190" />  
 <line x1="210" y1="100" x2="390" y2="100" /><line x1="300" y1="10" x2="300" y2="190" />  
 <line x1="410" y1="100" x2="590" y2="100" /><line x1="500" y1="10" x2="500" y2="190" />  
 </g>  
 <g stroke="`#d9822b`" stroke-width="3" stroke-dasharray="6 4">  
 <line x1="100" y1="100" x2="175" y2="100" />  
 <line x1="300" y1="100" x2="300" y2="125" />  
 </g>  
 <g stroke="`#2b6cd9`" stroke-width="3">  
 <line x1="100" y1="100" x2="125" y2="100" />  
 <line x1="300" y1="100" x2="300" y2="75" />  
 <line x1="500" y1="100" x2="500" y2="75" />  
 </g>  
 <circle cx="500" cy="100" r="5" fill="`#d9822b`" />  
 <g font-family="sans-serif" font-size="13" fill="currentColor" text-anchor="middle">  
 <text x="100" y="30">Scaling (x-stretch 3)</text>  
 <text x="100" y="208">arrow (1,0) → (3,0): λ = 3</text>  
 <text x="300" y="30">Reflection in x-axis</text>  
 <text x="300" y="208">arrow (0,1) → (0,−1): λ = −1</text>  
 <text x="500" y="30">Projection onto x-axis</text>  
 <text x="500" y="208">arrow (0,1) → origin: λ = 0</text>  
 </g>  
</svg>

#### Stage 3: Abstract (the definition)

> **Definition.** Let $A$ be a matrix. A **nonzero** arrow $\mathbf{v}$ is an **eigenvector** of $A$ if $A\mathbf{v}$ lies on the same line through the origin as $\mathbf{v}$. That is, there is a number $\lambda$ with
>
> $$
> A\mathbf{v}=\lambda\,\mathbf{v}.
> $$
>
> The number $\lambda$ (the Greek letter lambda, just a placeholder name for a number) is the **eigenvalue** belonging to $\mathbf{v}$. It is the stretch factor along that preserved line.

Read $\lambda$ like this:

| Value of $\lambda$ | What the motion does to the arrow |
| --- | --- |
| $\lambda>1$ | stretches it, same direction |
| $0<\lambda<1$ | shrinks it, same direction |
| $\lambda=1$ | leaves it exactly in place |
| $\lambda<0$ | flips it through the origin onto the *opposite* side of the same line, and stretches or shrinks by $\lvert\lambda\rvert$ |
| $\lambda=0$ | squashes it onto the origin |

### Worked Examples

#### Worked Example A: reflection (a negative stretch factor)

$R=\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ reflects the plane in the $x$-axis. Find its preserved lines and stretch factors.

1. **Look at the picture first.** A mirror along the $x$-axis leaves points *on* the mirror alone and swaps each point above with the one below. Guess two candidate directions: along the mirror and across it.
2. **Test $(1,0)$.** $R\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}1\quad 0\end{pmatrix}=1\cdot\begin{pmatrix}1\quad 0\end{pmatrix}$. It is preserved, so $\lambda=1$. This arrow is the only kind that is "completely unchanged".
3. **Test $(0,1)$.** $R\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad -1\end{pmatrix}=-1\cdot\begin{pmatrix}0\quad 1\end{pmatrix}$. The image is on the same line, pointing the opposite way, so $\lambda=-1$.
4. **Why the second counts.** The definition asks only that the image stay on the *line* through the origin, not that it point the same way. A flip stays on the line.
5. **Sanity check with a third arrow.** $R\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}1\quad -1\end{pmatrix}$, which is on a different line (slope 1 became slope $-1$), so $(1,1)$ is *not* an eigenvector.

#### Worked Example B: projection (a zero stretch factor)

$P=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ casts every arrow's shadow onto the $x$-axis.

1. **Picture.** Anything on the $x$-axis is its own shadow. Anything on the $y$-axis has a shadow of length zero, namely the origin.
2. **Test $(1,0)$.** $P\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}1\quad 0\end{pmatrix}$, so $\lambda=1$.
3. **Test $(0,1)$.** $P\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad 0\end{pmatrix}=0\cdot\begin{pmatrix}0\quad 1\end{pmatrix}$, so $\lambda=0$.
4. **Interpret.** The arrow $(0,1)$ *is* an eigenvector, because it is nonzero and the equation $P\mathbf{v}=\lambda\mathbf{v}$ holds with $\lambda=0$. An eigenvalue of 0 means "this nonzero arrow gets squashed to the origin". This is the same collapse you met when a motion could not be undone.

### First-Principles Mechanism & Misconceptions

**The mechanism in one sentence.** For most arrows, the matrix pushes the pieces along different columns by different amounts, which bends the arrow. An eigenvector is an arrow whose pieces are all pushed by *the same* factor, so it only slides along its own line.

The decision procedure for any candidate arrow:

```mermaid
flowchart TD
    A["Pick a candidate arrow v"] --> B{"Is v the zero vector?"}
    B -->|yes| X["Never an eigenvector"]
    B -->|no| C["Compute Av by columns"]
    C --> D{"Is Av a multiple of v?<br/>(same line through origin)"}
    D -->|no| Y["Not an eigenvector"]
    D -->|yes| E["v is an eigenvector;<br/>the multiplier is the eigenvalue λ"]
```

#### Misconception 1: "An eigenvector is always left completely unchanged."

> [!question] Predict  
> In Worked Example A, the arrow $(0,1)$ was sent to $(0,-1)$. Is $(0,1)$ an eigenvector? In Example B, $(0,1)$ was sent to $(0,0)$. Is that one an eigenvector too?
>
> > [!check]- Refute & Repair  
> > **Refute.** Yes to both. Neither arrow is left unchanged. One is flipped and one is crushed. The definition requires only that the image lie on the same line through the origin as the original arrow.
> >
> > **Repair.** "Unchanged" is only the special case $\lambda=1$. In general the matrix may stretch ($\lambda>1$), shrink ($0<\lambda<1$), flip ($\lambda<0$), or crush ($\lambda=0$) the arrow. What is *preserved* is the line, not the arrow.

#### Misconception 2: "The zero vector counts as an eigenvector."

> [!question] Predict  
> For *any* matrix $A$, compute $A\begin{pmatrix}0\quad 0\end{pmatrix}$. Because the answer is a multiple of $\begin{pmatrix}0\quad 0\end{pmatrix}$, should $\begin{pmatrix}0\quad 0\end{pmatrix}$ be an eigenvector?
>
> > [!check]- Refute & Repair  
> > **Refute.** No. $A\mathbf{0}=\mathbf{0}$ for every matrix, so $A\mathbf{0}=\lambda\mathbf{0}$ holds for *every* number $\lambda$ at once. If $\mathbf{0}$ counted, every number would be an eigenvalue of every matrix, and the idea would say nothing about the motion. The zero vector also has no direction, so it cannot point along a preserved line.
> >
> > **Repair.** The word *nonzero* in the definition is essential. Be careful to keep apart two different things: an **eigenvector** must be nonzero, but an **eigenvalue** may be zero (as in Example B).

#### Boundary condition

Some motions have no preserved line at all. A quarter-turn rotation $\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ sends $(1,0)$ to $(0,1)$, and every arrow turns by 90°, so none stays on its own line. Eigenvectors are a *property of the motion*, and some motions simply do not have them.

### Faded Examples (Worked to Unassisted)

> [!question] Faded Example 1: projection onto the $y$-axis  
> $Q=\begin{pmatrix}0&0\quad 0&1\end{pmatrix}$ casts shadows onto the $y$-axis. Step 1 is done for you: the arrows to test are $(1,0)$ and $(0,1)$, one along the mirror line and one across it. **Complete the rest:** compute $Q\mathbf{v}$ for each, and state each eigenvalue.
>
> > [!check]- Answer & Why  
> > $Q\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}0\quad 0\end{pmatrix}=0\cdot\begin{pmatrix}1\quad 0\end{pmatrix}$, so $\lambda=0$. $Q\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad 1\end{pmatrix}$, so $\lambda=1$. This is Example B with the axes swapped: the arrow lying on the target line is kept, and the arrow perpendicular to it is crushed.

> [!question] Faded Example 2: a diagonal mirror  
> $M=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$ reflects the plane in the line $y=x$. Step 1 (picture): points on the line $y=x$ should stay put, and the arrow perpendicular to it, $(1,-1)$, should be swapped to the opposite side. **Complete the rest:** test $(1,1)$ and $(1,-1)$, and state each eigenvalue.
>
> > [!check]- Answer & Why  
> > $M\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}1\quad 1\end{pmatrix}$, so $\lambda=1$. $M\begin{pmatrix}1\quad -1\end{pmatrix}=\begin{pmatrix}-1\quad 1\end{pmatrix}=-1\cdot\begin{pmatrix}1\quad -1\end{pmatrix}$, so $\lambda=-1$. The picture predicted both answers before any arithmetic: a mirror keeps the arrows along it ($\lambda=1$) and flips the arrows across it ($\lambda=-1$). This works for a mirror in any direction, not just along an axis.

> [!question] Faded Example 3: unassisted  
> Let $B=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$. Decide whether $(1,1)$, $(1,-1)$, and $(1,0)$ are eigenvectors. If they are, give the eigenvalue.
>
> > [!check]- Answer & Why  
> > $B\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}3\quad 3\end{pmatrix}=3\begin{pmatrix}1\quad 1\end{pmatrix}$, so eigenvector with $\lambda=3$. $B\begin{pmatrix}1\quad -1\end{pmatrix}=\begin{pmatrix}1\quad -1\end{pmatrix}$, so eigenvector with $\lambda=1$. $B\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}2\quad 1\end{pmatrix}$, and $(2,1)$ is not a multiple of $(1,0)$ because its second component is nonzero, so this is not an eigenvector. Each test asks only whether *both* components of the output are scaled by the same number.

### Contrasting Cases

| Motion | Matrix | Preserved lines and factors | Notable feature |
| --- | --- | --- | --- |
| Scaling | $\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$ | $x$-axis: $\lambda=3$; $y$-axis: $\lambda=2$ | two different positive stretches |
| Reflection | $\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ | $x$-axis: $\lambda=1$; $y$-axis: $\lambda=-1$ | **negative** factor: flip along the line |
| Projection | $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ | $x$-axis: $\lambda=1$; $y$-axis: $\lambda=0$ | **zero** factor: collapse to the origin |
| Shear | $\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ | $x$-axis only: $\lambda=1$ | $(0,1)\mapsto(1,1)$ leaves its line, so only one preserved line |
| **Non-example:** 90° rotation | $\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ | none | every arrow turns |

What separates the first four from the last is not whether the motion is "big" or "small". It is whether some line through the origin is sent onto itself. The shear shows that a motion can move almost everything and still preserve one line.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the definition of eigenvector and eigenvalue in your own words, including what must be true of the arrow. Then explain why $\mathbf{0}$ is excluded.
>
> > [!check]- Answer & Why  
> > A *nonzero* arrow $\mathbf{v}$ is an eigenvector of $A$ if $A\mathbf{v}=\lambda\mathbf{v}$ for some number $\lambda$, meaning $A\mathbf{v}$ stays on the line through the origin containing $\mathbf{v}$. The number $\lambda$ is the eigenvalue, the stretch factor along that line. $\mathbf{0}$ is excluded because $A\mathbf{0}=\lambda\mathbf{0}$ holds for every $\lambda$, so it would give no information about the motion.

> [!question] 2. Discrimination  
> For each case, say whether the arrow is an eigenvector of the given matrix, and if so give $\lambda$: (a) $(0,5)$ for the reflection $\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$; (b) $(0,0)$ for the projection $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$; (c) $(1,1)$ for $\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$; (d) $(0,1)$ for the projection $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$.
>
> > [!check]- Answer & Why  
> > (a) Yes. $(0,5)\mapsto(0,-5)=-1\cdot(0,5)$, so $\lambda=-1$. It lies on the $y$-axis, which is flipped along itself. (b) No. It is the zero vector, which is never an eigenvector. (c) No. $(1,1)\mapsto(3,2)$ leaves its line. (d) Yes. $(0,1)\mapsto(0,0)=0\cdot(0,1)$, so $\lambda=0$. The arrow is nonzero, so it qualifies even though it is crushed.

> [!question] 3. Novel transfer  
> The matrix $T=\begin{pmatrix}-2&0\quad 0&\tfrac12\end{pmatrix}$ stretches the $x$-direction by $-2$ and the $y$-direction by $\tfrac12$. Without a long computation, name two eigenvectors with their eigenvalues. Then describe in words what $T$ does to the arrow $(1,0)$ and to the arrow $(0,4)$.
>
> > [!check]- Answer & Why  
> > $(1,0)$ with $\lambda=-2$ and $(0,1)$ with $\lambda=\tfrac12$, read off from the columns because each column is a multiple of its own standard vector. $T(1,0)=(-2,0)$: the arrow flips to the other side of the origin and becomes twice as long. $T(0,4)=(0,2)$: the arrow stays on the $y$-axis and shrinks to half its length.

> [!question] 4. Spiral link (span and the gallery of motions)  
> Let $S=\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$ again. Write $(2,5)$ as a linear combination of $\mathbf{e}_1$ and $\mathbf{e}_2$, then use the eigenvalues to find $S(2,5)$ *without* multiplying the matrix by the arrow. Why does this work?
>
> > [!check]- Answer & Why  
> > $(2,5)=2\mathbf{e}_1+5\mathbf{e}_2$. Since $S\mathbf{e}_1=3\mathbf{e}_1$ and $S\mathbf{e}_2=2\mathbf{e}_2$, linearity gives $S(2,5)=2\cdot3\,\mathbf{e}_1+5\cdot2\,\mathbf{e}_2=(6,10)$. It works because each piece of the combination lies on a preserved line and is only stretched, so the combination is rebuilt from the stretched pieces. Each preserved line is also the span of one eigenvector.

### Retention Anchors

- **Primitives.** Eigenvector: a *nonzero* arrow with $A\mathbf{v}=\lambda\mathbf{v}$. Eigenvalue: the number $\lambda$, the stretch factor along that preserved line.
- **Causal edge.** An arrow stays on its line exactly when all its pieces are scaled by the *same* factor. A scaling or reflection along the axes does this for arrows on the axes, and bends everything else.
- **Reading $\lambda$.** $\lambda>1$ stretches, $0<\lambda<1$ shrinks, $\lambda=1$ leaves the arrow in place, $\lambda<0$ flips it to the opposite side of the line, and $\lambda=0$ crushes it to the origin.
- **Refuted:** "Eigenvectors are unchanged." (Only $\lambda=1$ leaves them unchanged. In general only the *line* is kept.)
- **Refuted:** "$\mathbf{0}$ is an eigenvector." (It satisfies the equation for every $\lambda$ and has no direction. Eigenvectors are nonzero, though eigenvalues may be zero.)
- **Boundary.** Some motions, such as a 90° rotation, have no preserved line, so they have no eigenvectors.
