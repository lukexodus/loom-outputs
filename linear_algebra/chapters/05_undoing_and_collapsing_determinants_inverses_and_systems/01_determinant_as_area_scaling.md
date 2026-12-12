## Determinant as Area Scaling

### Advance Organizer

You already know that a $2\times2$ matrix moves every point of the plane, and that its **columns** say where the two basis arrows $(1,0)$ and $(0,1)$ land. You have seen stretches, shears, rotations, reflections and projections.

This unit asks one question about any of those motions: **what happens to area?** A single number answers it, called the **determinant** and written $\det M$.

| You already have | This unit adds |
| --- | --- |
| Columns are the landing places of the basis arrows | How much area those two arrows enclose |
| A gallery of motions | A number that sorts them: grows, shrinks, flips or flattens |
| Linear dependence (arrows on one line) | A quick numerical test for it with two arrows |

**Refreshers**

- **Matrix operations:** $M\mathbf{x}$ is a combination of the columns of $M$, weighted by the entries of $\mathbf{x}$.
- **Area:** a rectangle has area width × height, and a triangle has area ½ × base × height.

**Two terms before we start**

- A **parallelogram** is a four-sided shape whose opposite sides are parallel (a "slanted rectangle").
- **Counterclockwise** is the turning direction opposite to a clock's hands. Throughout, $x$ points right and $y$ points up.

> [!question] Entry Prediction  
> A $1\times1$ square sits on the grid. The matrix $M=\begin{bmatrix}3&1\quad 1&2\end{bmatrix}$ moves the plane. What is the area of the shape the square becomes: **3, 5, 6 or 7**? Commit to one and note your reason.

> [!check]- Answer & Why  
> **5.** A common guess is $6 = 3\times2$, using only the diagonal entries. That would be right for a pure stretch, where the new shape is a rectangle. Here the other two entries tilt both sides, so the shape is a parallelogram and all four entries matter.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete

Picture a square sticker, 1 cm by 1 cm, on a stretchy sheet. The sheet is deformed by $M$:

- the bottom edge, arrow $(1,0)$, becomes $\mathbf{u}=(3,1)$
- the left edge, arrow $(0,1)$, becomes $\mathbf{v}=(1,2)$

The square becomes the parallelogram with sides $\mathbf{u}$ and $\mathbf{v}$. To find its area, draw the smallest upright box around it and **subtract the leftover pieces**, since those are only rectangles and right triangles.

#### Step 2: Representational

**Figure 1 (svg_diagram): the parallelogram inside its box. Numbers in the outer pieces are their areas.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 250" width="400" role="img">  
<title>Parallelogram inside a 4 by 3 box with six leftover pieces (svg_diagram)</title>  
<rect x="0" y="0" width="320" height="250" fill="`#ffffff`" />  
<rect x="40" y="40" width="240" height="180" fill="`#e5e7eb`" stroke="`#374151`" stroke-width="1.5" />  
<polygon points="40,220 220,160 280,40 100,100" fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2.5" />  
<path d="M220,220 L220,160 L280,160 M100,40 L100,100 L40,100" fill="none" stroke="`#374151`" stroke-width="1" stroke-dasharray="4 3" />  
<g font-family="sans-serif" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="165" y="206">1.5</text>  
<text x="250" y="195">1</text>  
<text x="262" y="122">1</text>  
<text x="160" y="64">1.5</text>  
<text x="70" y="75">1</text>  
<text x="58" y="145">1</text>  
<text x="160" y="134" font-weight="bold">area = ?</text>  
<text x="212" y="148" text-anchor="end">u = (3,1)</text>  
<text x="108" y="97" text-anchor="start">v = (1,2)</text>  
<text x="278" y="30">(4,3)</text>  
<text x="30" y="236">(0,0)</text>  
</g>  
</svg>

| Piece | How many | Area each | Total |
| --- | --- | --- | --- |
| Whole box, $4\times3$ | 1 | 12 | 12 |
| Triangles with legs 3 and 1 | 2 | 1.5 | 3 |
| Triangles with legs 1 and 2 | 2 | 1 | 2 |
| Corner rectangles $1\times1$ | 2 | 1 | 2 |

Parallelogram area $= 12-3-2-2 = \mathbf{5}$.

#### Step 3: Abstract

Replace the numbers with letters:

$$
M=\begin{bmatrix}a&b\\c&d\end{bmatrix},\qquad \mathbf{u}=(a,c),\quad \mathbf{v}=(b,d)
$$

Take $a,b,c,d$ positive, with $\mathbf{v}$ counterclockwise from $\mathbf{u}$, as in Figure 1.

| Action | Result | Why |
| --- | --- | --- |
| Area of the box | $(a+b)(c+d)$ | Width is $a+b$, height is $c+d$ |
| Remove two triangles with legs $a,c$ | $-\,ac$ | $2\times\tfrac12 ac$ |
| Remove two triangles with legs $b,d$ | $-\,bd$ | $2\times\tfrac12 bd$ |
| Remove two corner rectangles | $-\,2bc$ | Each is $b$ by $c$ |

$$
(a+b)(c+d)-ac-bd-2bc \;=\; (ac+ad+bc+bd)-ac-bd-2bc \;=\; ad-bc
$$

> **The determinant of a $2\times2$ matrix**
>
> $$
> \det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc
> $$

Read it as "main diagonal product minus the other diagonal product."

### First-Principles Mechanism & Misconceptions

#### Why the formula works for any signs

The box picture used positive entries. This argument covers every case.

1. Use $\mathbf{u}$ as the base. A parallelogram splits into two equal triangles, so its area is base × height.
2. Rotate $\mathbf{u}$ by $90^\circ$ counterclockwise to get $\mathbf{n}=(-c,a)$. It is perpendicular to $\mathbf{u}$ and has the same length.
3. The height is the length of the shadow of $\mathbf{v}$ on $\mathbf{n}$. The **signed** shadow is $\dfrac{\mathbf{v}\cdot\mathbf{n}}{\lVert\mathbf{u}\rVert}$.
4. Compute the dot product:

$$
\mathbf{v}\cdot\mathbf{n}=b(-c)+d(a)=ad-bc
$$

So $ad-bc$ is **base × signed height** (when $\mathbf{u}$ is the zero arrow, both area and $ad-bc$ are 0).

- Its **size** $\lvert ad-bc\rvert$ is the area.
- It is **positive** when $\mathbf{v}$ is on the counterclockwise side of $\mathbf{u}$.
- It is **negative** when $\mathbf{v}$ is on the clockwise side.
- It is **zero** when $\mathbf{v}$ has no height above the line of $\mathbf{u}$.

#### Orientation flip

**Orientation** means which way you turn to get from the first arrow to the second, taking the turn smaller than $180^\circ$. For the original basis arrows, that turn is counterclockwise. If the matrix makes it clockwise, the plane has been **flipped over**, like a sheet of paper turned onto its back.

**Figure 2 (svg_diagram): swapping the two columns keeps the area and reverses the turn.** Solid arrow = first column, dashed arrow = second column.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" width="600" role="img">  
<title>Unit square, an unflipped image and a flipped image (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="220" fill="`#ffffff`" />  
<polygon points="30,170 65,170 65,135 30,135" fill="`#e5e7eb`" />  
<polygon points="230,170 335,135 370,65 265,100" fill="`#bfdbfe`" />  
<polygon points="430,170 465,100 570,65 535,135" fill="`#fed7aa`" />  
<g stroke="`#1d4ed8`" stroke-width="2.5" marker-end="url(#det-head1)">  
<line x1="30" y1="170" x2="65" y2="170" />  
<line x1="230" y1="170" x2="335" y2="135" />  
<line x1="430" y1="170" x2="465" y2="100" />  
</g>  
<g stroke="`#c2410c`" stroke-width="2.5" stroke-dasharray="6 3" marker-end="url(#det-head2)">  
<line x1="30" y1="170" x2="30" y2="135" />  
<line x1="230" y1="170" x2="265" y2="100" />  
<line x1="430" y1="170" x2="535" y2="135" />  
</g>  
<g font-family="sans-serif" font-size="12" fill="`#111827`">  
<text x="68" y="174">1st</text>  
<text x="20" y="128">2nd</text>  
<text x="339" y="139">1st (3,1)</text>  
<text x="222" y="94">2nd (1,2)</text>  
<text x="422" y="94">1st (1,2)</text>  
<text x="528" y="153">2nd (3,1)</text>  
<text x="20" y="195">Start: area 1</text>  
<text x="20" y="211">counterclockwise</text>  
<text x="220" y="195">det = +5</text>  
<text x="220" y="211">counterclockwise: no flip</text>  
<text x="420" y="195">det = −5</text>  
<text x="420" y="211">clockwise: flipped</text>  
</g>  
</svg>

#### Why one square tells you about every shape

A matrix keeps grid lines straight, parallel and evenly spaced. A tiny square of side $h$ becomes a parallelogram with both sides scaled by $h$, so its area is $h^2\lvert\det M\rvert$. Its old area was $h^2$.

Every tiny square is therefore multiplied by the **same factor**. Fill any region with tiny squares, and its total area is multiplied by that factor too. (Smaller squares fit curved edges better. Making that limit fully rigorous belongs to calculus.)

> **Area scale factor:** new area $= \lvert\det M\rvert \times$ old area.

#### Zero determinant as collapse

If $ad-bc=0$, the two columns lie on one line: they are linearly dependent. Every output is a combination of those columns, so the **whole plane is squeezed onto a line**, or onto a point if both columns are zero. All areas become 0.

#### Predict the sign, then compute

```mermaid
flowchart TD
    A["Sketch column 1, then column 2"] --> B{"Do they lie on one line,<br/>or is either one zero?"}
    B -- "Yes" --> Z["Predict det = 0<br/>plane collapses"]
    B -- "No" --> C{"Short turn from<br/>column 1 to column 2?"}
    C -- "Counterclockwise" --> P["Predict det > 0<br/>no flip"]
    C -- "Clockwise" --> N["Predict det < 0<br/>flip"]
    Z --> D["Compute ad − bc and compare"]
    P --> D
    N --> D
```

#### Worked Example A: positive

$M=\begin{bmatrix}2&-1\quad 1&3\end{bmatrix}$. A region of area 4 is moved by $M$. Find its new area.

| Step | Work | Reason |
| --- | --- | --- |
| 1. Read columns | $(2,1)$ and $(-1,3)$ | These are the images of the basis arrows |
| 2. Predict sign | Positive | From $(2,1)$, turn counterclockwise to reach $(-1,3)$ |
| 3. Compute | $(2)(3)-(-1)(1)=7$ | $ad-bc$, keeping the signs |
| 4. Apply | $7\times4=28$ | Every region scales by $\lvert\det M\rvert$ |

#### Worked Example B: negative

$N=\begin{bmatrix}1&4\quad 2&3\end{bmatrix}$. Find the area of the image of the unit square.

| Step | Work | Reason |
| --- | --- | --- |
| 1. Read columns | $(1,2)$ and $(4,3)$ | First column is the steeper arrow |
| 2. Predict sign | Negative | Going from steep to shallow is a clockwise turn |
| 3. Compute | $(1)(3)-(4)(2)=-5$ | Agrees with the prediction |
| 4. Apply | Area $=\lvert-5\rvert=5$, flipped | Size gives area, sign gives flip |

> [!question] Faded Example 1  
> $P=\begin{bmatrix}2&3\quad 3&1\end{bmatrix}$ moves a region of area 2.
>
> 1. Columns: $(2,3)$ and $(3,1)$
> 2. Predicted sign: ______
> 3. $\det P = (2)(\_\_) - (3)(\_\_) = \_\_$
> 4. New area: ______

> [!check]- Answer & Why  
> 2. **Negative**, because turning from $(2,3)$ to the shallower $(3,1)$ is clockwise.  
> 3. $(2)(1)-(3)(3)=-7$.  
> 4. $\lvert-7\rvert\times2=14$. The minus sign reports a flip and does not make the area negative.

> [!question] Faded Example 2  
> For $Q=\begin{bmatrix}4&-6\quad -2&3\end{bmatrix}$, predict the sign, compute, and describe what happens to the plane. No steps are given.

> [!check]- Answer & Why  
> The columns are $(4,-2)$ and $(-6,3)$. The second is $-\tfrac32$ times the first, so they lie on one line: predict 0. Check: $(4)(3)-(-6)(-2)=12-12=0$. The whole plane collapses onto the line through $(4,-2)$ and the origin.

#### Misconception 1: "Area is positive, so a determinant cannot be negative"

> [!question] Predict  
> What is $\det\begin{bmatrix}1&0\quad 0&-1\end{bmatrix}$, the reflection across the $x$-axis?

> [!check]- Answer & Why  
> **Refute:** $(1)(-1)-(0)(0)=-1$.
>
> **Repair:** the determinant is a **signed** scale factor and carries two facts. $\lvert-1\rvert=1$ says areas are unchanged. The minus sign says the plane was flipped. Area is $\lvert\det M\rvert$, which is never negative.

#### Misconception 2: "$\det(A+B)=\det A+\det B$"

> [!question] Predict  
> Let $A=\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ and $B=\begin{bmatrix}0&0\quad 0&1\end{bmatrix}$. Predict $\det(A+B)$ before adding.

> [!check]- Answer & Why  
> **Refute:** $\det A=0$ and $\det B=0$, but $A+B$ is the identity matrix, with $\det=1$.
>
> **Repair:** each matrix alone flattens the plane, yet adding them gives columns that point in two different directions and enclose area. The formula **multiplies** entries, and multiplying sums creates cross terms. For example, $(a+e)(d+h)$ contains $ah$ and $ed$, which belong to neither separate determinant. Add the matrices first, then take the determinant.

### Contrasting Cases

| Motion | Matrix | $\det$ | Area | Flip? | What to notice |
| --- | --- | --- | --- | --- | --- |
| Stretch | $\begin{bmatrix}2&0\quad 0&3\end{bmatrix}$ | $6$ | ×6 | No | Two stretch factors multiply |
| Shear | $\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ | $1$ | Same | No | Shape slants, base and height stay |
| Rotation by $90^\circ$ | $\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$ | $1$ | Same | No | Same number as the shear, very different motion |
| Reflection | $\begin{bmatrix}0&1\quad 1&0\end{bmatrix}$ | $-1$ | Same | Yes | Swaps the two basis arrows |
| Projection onto $x$-axis | $\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ | $0$ | 0 | Collapse | No area left to orient |
| **Non-example of a flip** | $\begin{bmatrix}-1&0\quad 0&-1\end{bmatrix}$ | $+1$ | Same | **No** | Negative entries, but it is a $180^\circ$ rotation |

**Boundaries to keep in mind**

- The determinant describes **area and flip only**. It does not tell you the shape, lengths or angles.
- $\det M=1$ does not mean that nothing moved.
- The formula $ad-bc$ is for $2\times2$ matrices. A $2\times3$ matrix has no determinant.

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> For $\mathbf{u}=(4,1)$ and $\mathbf{v}=(2,3)$, draw the box, subtract the leftover pieces, and compare your result with $ad-bc$. Say why each piece is removed.

> [!check]- Answer & Why  
> The box is $6\times4=24$. Two triangles with legs 4 and 1 total 4. Two triangles with legs 2 and 3 total 6. Two corner rectangles, each $2\times1$, total 4. Area $=24-4-6-4=10$, and $ad-bc=(4)(3)-(2)(1)=10$.
>
> The removed pieces are exactly the parts of the box outside the parallelogram, so what remains is its area.

> [!question] 2. Discrimination  
> Predict each sign from a sketch, **then** compute:  
> $R=\begin{bmatrix}0&2\quad 3&0\end{bmatrix},\quad S=\begin{bmatrix}-2&0\quad 0&-3\end{bmatrix},\quad T=\begin{bmatrix}2&4\quad 3&6\end{bmatrix}$

> [!check]- Answer & Why
>
> - $R$: from up $(0,3)$ to right $(2,0)$ is clockwise, so negative. $\det R=0-6=-6$.
> - $S$: from left $(-2,0)$ to down $(0,-3)$ is counterclockwise, so positive. $\det S=6-0=6$. Negative entries alone do not decide the sign.
> - $T$: $(4,6)=2\cdot(2,3)$, so the columns share a line. $\det T=12-12=0$.

> [!question] 3. Refute a claim  
> A classmate says $\det(A+B)=4$ for $A=\begin{bmatrix}2&0\quad 0&1\end{bmatrix}$ and $B=\begin{bmatrix}1&0\quad 0&2\end{bmatrix}$ because $2+2=4$. What is correct, and why?

> [!check]- Answer & Why  
> $A+B=\begin{bmatrix}3&0\quad 0&3\end{bmatrix}$, so $\det(A+B)=9$. The sum stretches **both** directions by 3, and area is the product of the two stretches. Adding the separate determinants misses the cross terms.

> [!question] 4. Novel transfer  
> A triangle has corners $(1,1)$, $(5,2)$ and $(2,4)$.
>
> - (a) Find its area using a determinant.
> - (b) The matrix $\begin{bmatrix}1&2\quad 3&1\end{bmatrix}$ moves it. Find the new area without computing the new corners, and say whether it flips.

> [!check]- Answer & Why  
> (a) Subtract $(1,1)$ to get the edge arrows $(4,1)$ and $(1,3)$. Their determinant is $12-1=11$. A triangle is half the parallelogram, so its area is $5.5$.
>
> (b) The matrix has $\det=1-6=-5$. The new area is $\lvert-5\rvert\times5.5=27.5$, and the triangle flips. This works because every region scales by the same factor.

> [!question] 5. Work backward  
> For which $k$ does $\begin{bmatrix}k&6\quad 2&3\end{bmatrix}$ collapse the plane? Check your answer with the columns.

> [!check]- Answer & Why  
> Collapse means $\det=0$, so $3k-12=0$ and $k=4$. The columns are then $(4,2)$ and $(6,3)=\tfrac32(4,2)$, which lie on one line.

> [!question] 6. Spiral link  
> The rotation matrix is $\begin{bmatrix}\cos\theta&-\sin\theta\quad \sin\theta&\cos\theta\end{bmatrix}$. Predict its determinant from the motion, then prove it.

> [!check]- Answer & Why  
> Turning a shape changes neither its area nor its orientation, so predict $+1$. Proof: $\cos^2\theta-(-\sin\theta)(\sin\theta)=\cos^2\theta+\sin^2\theta=1$. The last step is the Pythagorean theorem on the unit circle.

### Retention Anchors

**Primitives**

- $\det\begin{bmatrix}a&b\quad c&d\end{bmatrix}=ad-bc$
- $\lvert\det M\rvert$ is the **area scale factor**
- Negative sign means **orientation flip**
- Zero means **collapse** onto a line or point

**Causal edges**

- Columns are where the basis arrows land → they form the image of the unit square
- Box minus leftovers → $ad-bc$
- Evenly spaced grid → every region scales by the same factor
- Columns on one line → no height → zero determinant

**Refuted**

- ~~A determinant cannot be negative.~~ Area is $\lvert\det M\rvert$; the sign records a flip.
- ~~$\det(A+B)=\det A+\det B$.~~ Two matrices with determinant 0 can add to one with determinant 1.

**One-line habit:** sketch the columns, call the sign, then compute.
