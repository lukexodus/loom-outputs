## A Gallery of Motions

### Advance Organizer

**Where you are.** This is Chapter 3, *Matrices as Motions of Space*. Last unit you learned that a matrix times a vector is a combination of the matrix's columns:

$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix}\begin{pmatrix} x \\ y \end{pmatrix} = x\begin{pmatrix} a \\ c \end{pmatrix} + y\begin{pmatrix} b \\ d \end{pmatrix}.
$$

The columns are the landing places of the standard unit vectors $\mathbf e_1=(1,0)$ and $\mathbf e_2=(0,1)$. From Chapter 0 you also know that the point on the unit circle at angle $\theta$ is $(\cos\theta,\sin\theta)$. Angles are measured *counterclockwise* (against the way clock hands turn) from the positive $x$-axis. We use that convention throughout, and matrices act on column vectors.

**The problem this unit solves.** Right now a matrix is four numbers plus a rule. You will learn to *see* a matrix as a motion of the plane, and to *write down* the matrix for one motion, the rotation, from the unit circle. Four ideas are new: **scaling**, **shear**, the **rotation matrix**, and **reflection and projection**. Each is defined where it first appears.

**A probe for any matrix: the unit square.** The *unit square* has corners $(0,0)$, $(1,0)$, $(1,1)$, $(0,1)$, and its two edges from the origin are $\mathbf e_1$ and $\mathbf e_2$. A linear transformation keeps the origin fixed and keeps the grid evenly spaced. So once you know where $\mathbf e_1$ and $\mathbf e_2$ land, you know where every grid point lands. The corner $(1,1)=\mathbf e_1+\mathbf e_2$ lands at column 1 plus column 2, by tip-to-tail addition. The square's image is a *parallelogram*, a four-sided shape whose opposite sides are parallel. Its shape tells you the matrix's whole story.

> [!question] Entry Prediction  
> Take $A=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$. Before reading further, commit to answers on paper:
>
> 1. Where do the corners $(0,1)$ and $(1,1)$ of the unit square land?
> 2. Sketch the image. Does the square's right angle at the origin survive? Does the side that started as $\mathbf e_2$ keep its length?

> [!check]- Answer & Why  
> The columns are $(1,0)$ and $(1,1)$, so $\mathbf e_1$ stays put and $\mathbf e_2=(0,1)$ lands at $(1,1)$. The corner $(1,1)$ lands at $(1,0)+(1,1)=(2,1)$. The square leans over into a slanted parallelogram with corners $(0,0)$, $(1,0)$, $(2,1)$, $(1,1)$.
>
> The side that started as $\mathbf e_2$ is now the arrow to $(1,1)$, with length $\sqrt{1^2+1^2}=\sqrt2\neq1$. The right angle is gone: $(1,0)\cdot(1,1)=1\neq0$, so the two sides are no longer perpendicular. Many people predict "it just tilts, so nothing changes", and this unit shows why that is wrong.

### Concrete-to-Abstract Model

#### Grounded case: following four corners

Apply $A=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ to each corner, using "product = combination of columns" with column 1 $=(1,0)$ and column 2 $=(1,1)$.

| Corner | Combination of columns | Lands at |
| --- | --- | --- |
| $(0,0)$ | $0\cdot(1,0)+0\cdot(1,1)$ | $(0,0)$ |
| $(1,0)$ | $1\cdot(1,0)+0\cdot(1,1)$ | $(1,0)$ |
| $(0,1)$ | $0\cdot(1,0)+1\cdot(1,1)$ | $(1,1)$ |
| $(1,1)$ | $1\cdot(1,0)+1\cdot(1,1)$ | $(2,1)$ |

The pattern: every point keeps its height $y$ and slides right by an amount equal to that height. Points on the $x$-axis do not move. A motion that slides each point sideways in proportion to its height is called a **shear**.

#### Structural diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 200" width="420" role="img">  
<title>(svg_diagram) Unit square (dashed) and its image under the shear with columns (1,0) and (1,1)</title>  
<line x1="30" y1="150" x2="240" y2="150" stroke="currentColor" stroke-width="1" />  
<line x1="50" y1="172" x2="50" y2="40" stroke="currentColor" stroke-width="1" />  
<text x="244" y="154" font-size="12" fill="currentColor">x</text>  
<text x="54" y="40" font-size="12" fill="currentColor">y</text>  
<polygon points="50,150 110,150 170,90 110,90" fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-width="1.5" />  
<polygon points="50,150 110,150 110,90 50,90" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<line x1="50" y1="150" x2="108" y2="150" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah1)" />  
<line x1="50" y1="150" x2="108" y2="92" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah1)" />  
<text x="14" y="168" font-size="12" fill="currentColor">(0,0)</text>  
<text x="100" y="167" font-size="12" fill="currentColor">(1,0)</text>  
<text x="14" y="94" font-size="12" fill="currentColor">(0,1)</text>  
<text x="76" y="82" font-size="12" fill="currentColor">(1,1)</text>  
<text x="176" y="88" font-size="12" fill="currentColor">(2,1)</text>  
<text x="20" y="192" font-size="11" fill="currentColor">dashed: unit square · shaded: its image · thick arrows: the columns</text>  
</svg>

#### The invariant

> **Columns rule for pictures.** The image of the unit square is the parallelogram with sides along the two columns. The corner $(1,1)$ lands at their sum. Every other point follows, because the origin is fixed and the grid stays evenly spaced.

#### The gallery

Reading a matrix is now a three-step routine: **read the columns, plot the landing places of $\mathbf e_1$ and $\mathbf e_2$, complete the parallelogram.**

| Motion | Matrix | Columns | Unit square becomes | Lengths and angles kept? |
| --- | --- | --- | --- | --- |
| **Scaling**: stretch or shrink by $s$ along $x$ and $t$ along $y$ (a negative factor also flips direction) | $\begin{pmatrix}s&0\quad 0&t\end{pmatrix}$ | $(s,0)$, $(0,t)$ | rectangle, $s$ wide and $t$ tall | lengths change unless $s,t$ are $\pm1$ |
| **Shear**: slide sideways in proportion to height | $\begin{pmatrix}1&k\quad 0&1\end{pmatrix}$ | $(1,0)$, $(k,1)$ | slanted parallelogram | both change (if $k\ne0$) |
| **Rotation** by $\theta$ | derived below | $(\cos\theta,\sin\theta)$, $(-\sin\theta,\cos\theta)$ | the same square, turned | both kept |
| **Reflection** across the $x$-axis: each point jumps to its mirror twin | $\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ | $(1,0)$, $(0,-1)$ | the square flipped below the axis | both kept |
| **Projection** onto the $x$-axis: each point drops straight down to its shadow | $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ | $(1,0)$, $(0,0)$ | a flat segment from $(0,0)$ to $(1,0)$ | neither: the plane is flattened |

Two quick checks. For the shear, $x(1,0)+y(k,1)=(x+ky,\,y)$, which is exactly "slide right by $k$ times the height." For the projection, $x(1,0)+y(0,0)=(x,0)$. This equals $(\mathbf v\cdot\mathbf e_1)\,\mathbf e_1$, the *shadow* of $\mathbf v=(x,y)$ on the $x$-axis from the dot-product unit. So projection is the dot-product shadow, now performed by a matrix.

#### Deriving the rotation matrix from the unit circle

A rotation about the origin keeps the origin fixed and the grid evenly spaced, so the columns rule applies. We only need to find where $\mathbf e_1$ and $\mathbf e_2$ land.

**Column 1.** $\mathbf e_1=(1,0)$ is the unit-circle point at angle $0^\circ$. Rotating by $\theta$ moves it to the unit-circle point at angle $\theta$. By the definition of cosine and sine, that is $(\cos\theta,\sin\theta)$.

**Column 2.** $\mathbf e_2$ sits a quarter turn ($90^\circ$) counterclockwise from $\mathbf e_1$, and the rotation keeps that relationship. So its landing place is a quarter turn counterclockwise from $(\cos\theta,\sin\theta)$. What does a quarter turn do to a general point $(p,q)$? It sends $\mathbf e_1=(1,0)$ to $(0,1)$ and $\mathbf e_2=(0,1)$ to $(-1,0)$. By the columns rule,

$$
(p,q)\;\mapsto\; p\,(0,1)+q\,(-1,0)=(-q,\,p).
$$

Applying this to $(\cos\theta,\sin\theta)$ gives $(-\sin\theta,\cos\theta)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" width="440" role="img">  
<title>(svg_diagram) Unit circle with e1 and e2 rotated by theta (drawn for 30 degrees), showing the columns of the rotation matrix</title>  
<circle cx="140" cy="120" r="90" fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.5" />  
<line x1="30" y1="120" x2="250" y2="120" stroke="currentColor" stroke-width="1" />  
<line x1="140" y1="228" x2="140" y2="14" stroke="currentColor" stroke-width="1" />  
<line x1="217.9" y1="75" x2="217.9" y2="120" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<line x1="95" y1="42.1" x2="95" y2="120" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<line x1="140" y1="120" x2="216" y2="76" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah2)" />  
<line x1="140" y1="120" x2="96" y2="44" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah2)" />  
<path d="M170 120 A30 30 0 0 0 166 105" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="174" y="113" font-size="12" fill="currentColor">θ</text>  
<text x="224" y="70" font-size="12" fill="currentColor">(cos θ, sin θ)</text>  
<text x="100" y="26" font-size="12" text-anchor="end" fill="currentColor">(−sin θ, cos θ)</text>  
<text x="222" y="102" font-size="11" fill="currentColor">sin θ</text>  
<text x="165" y="135" font-size="11" fill="currentColor">cos θ</text>  
<text x="91" y="85" font-size="11" text-anchor="end" fill="currentColor">cos θ</text>  
<text x="96" y="135" font-size="11" fill="currentColor">sin θ</text>  
<text x="236" y="136" font-size="11" fill="currentColor">e₁</text>  
<text x="146" y="22" font-size="11" fill="currentColor">e₂</text>  
</svg>

The second arrow's dashed triangle is the first one turned a quarter turn: its legs swap roles, and the horizontal leg now points left, hence the minus sign. Placing the landing places as columns gives the **rotation matrix**:

$$
R_\theta=\begin{pmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{pmatrix}.
$$

**Checks.**

- At $\theta=0^\circ$ the columns are $(1,0)$ and $(0,1)$, so nothing moves, as it should.
- At $\theta=90^\circ$ they are $(0,1)$ and $(-1,0)$, matching the quarter turn above.
- Each column has length $\sqrt{\cos^2\theta+\sin^2\theta}=1$.
- The columns' dot product is $-\cos\theta\sin\theta+\sin\theta\cos\theta=0$.

So the unit square stays a unit square, only turned. That is the reason rotation preserves lengths and angles.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: does a shear keep lengths and angles?

Let $B=\begin{pmatrix}1&2\quad 0&1\end{pmatrix}$. We test the unit square's two sides from the origin.

1. **Read the columns.** Column 1 is $(1,0)$ and column 2 is $(2,1)$. These are where $\mathbf e_1$ and $\mathbf e_2$ land, so they are the two sides of the new parallelogram at the origin.
2. **Compare lengths.** $|(1,0)|=1$, unchanged. $|(2,1)|=\sqrt{2^2+1^2}=\sqrt5\approx2.24$, while $\mathbf e_2$ had length $1$. The side was stretched.
3. **Test the angle.** The dot product is $(1,0)\cdot(2,1)=1\cdot2+0\cdot1=2$. The sides were perpendicular (dot product $0$), and now the dot product is not $0$. Equivalently, $\cos(\text{angle})=\dfrac{2}{1\cdot\sqrt5}\approx0.894$, whereas a right angle has cosine $0$.
4. **Conclude.** The shear changed a length and destroyed the right angle.

#### Worked Example 2: applying a rotation matrix

Rotate $\mathbf v=(2,2)$ by $60^\circ$.

1. **Fill in the formula.** $\cos60^\circ=\tfrac12$ and $\sin60^\circ=\tfrac{\sqrt3}{2}$, so the columns are $\left(\tfrac12,\tfrac{\sqrt3}2\right)$ and $\left(-\tfrac{\sqrt3}2,\tfrac12\right)$.
2. **Combine columns.**

   $$
   2\left(\tfrac12,\tfrac{\sqrt3}2\right)+2\left(-\tfrac{\sqrt3}2,\tfrac12\right)=(1,\sqrt3)+(-\sqrt3,1)=(1-\sqrt3,\;1+\sqrt3).
   $$
3. **Self-check by length.** Before: $\sqrt{4+4}=\sqrt8$. After: $(1-\sqrt3)^2+(1+\sqrt3)^2=(4-2\sqrt3)+(4+2\sqrt3)=8$. The cross terms cancel and the length is kept.
4. **Self-check by sketch.** $(2,2)$ points at $45^\circ$. Adding $60^\circ$ gives $105^\circ$, in the upper left, and indeed $(1-\sqrt3,1+\sqrt3)\approx(-0.73,\,2.73)$.

#### Faded Example 1: reflection and projection

Let $\mathbf v=(3,4)$, let $F$ be the reflection with columns $(1,0),(0,-1)$, and let $P$ be the projection with columns $(1,0),(0,0)$.

*Done for you:* $F\mathbf v=3(1,0)+4(0,-1)=(3,-4)$.

> [!question]  
> Compute $P\mathbf v$ as a combination of columns. Then compare the lengths $|\mathbf v|$, $|F\mathbf v|$, $|P\mathbf v|$. Which motion kept the length, and what does $P\mathbf v$ look like next to the dot product $\mathbf v\cdot\mathbf e_1$?

> [!check]- Answer & Why  
> $P\mathbf v=3(1,0)+4(0,0)=(3,0)$. The lengths are $|\mathbf v|=\sqrt{9+16}=5$, $|F\mathbf v|=\sqrt{9+16}=5$, and $|P\mathbf v|=3$.
>
> Reflection moves each point to its mirror twin, the same distance from the axis on the other side, so length is kept. Projection throws away the $y$-part, so the vector shrinks to its shadow. The shadow's length $3$ equals $\mathbf v\cdot\mathbf e_1=3\cdot1+4\cdot0$, the dot-product shadow from earlier.

#### Faded Example 2: a quarter-turn, mostly on your own

Rotate $\mathbf v=(3,1)$ by $90^\circ$ counterclockwise.

> [!question]  
> (a) Write the matrix $R_{90^\circ}$ from the formula. (b) Compute $R_{90^\circ}\mathbf v$. (c) Use the dot product to confirm that the result is perpendicular to $\mathbf v$.

> [!check]- Answer & Why  
> (a) $\cos90^\circ=0$ and $\sin90^\circ=1$, so $R_{90^\circ}=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$, with columns $(0,1)$ and $(-1,0)$.
>
> (b) $3(0,1)+1(-1,0)=(-1,3)$. This matches the quarter-turn rule $(p,q)\mapsto(-q,p)$.
>
> (c) $(3,1)\cdot(-1,3)=-3+3=0$, so the vectors are perpendicular, as a $90^\circ$ turn requires. The lengths also agree: $\sqrt{10}$ before and after.

#### Misconception repair

> [!warning] Misconception: "Every linear transformation preserves lengths and angles."  
> **Why it tempts.** Rotations and reflections are the motions we meet first. The grid stays evenly spaced and the origin stays fixed, and that *feels* rigid.
>
> **Why it is false.** One counterexample refutes "every". Worked Example 1 already supplies one: the shear $B$ stretched $\mathbf e_2$ from length $1$ to $\sqrt5$ and turned a right angle into a non-right angle. Scaling by $s=2$ doubles lengths. Projection sends $\mathbf e_2$ to length $0$.
>
> **What linearity actually promises.** Only that the origin is fixed and straight, evenly spaced grid lines stay straight and evenly spaced. Keeping lengths and angles is an *extra* property. In this unit's examples it appears exactly when the two columns have length $1$ and are perpendicular, so the unit square stays a unit square.
>
> **Direction of the implication.** "If a matrix is a rotation, then it keeps lengths" is true. The converse, "if it keeps lengths, then it is a rotation," is false, because reflections keep lengths too.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** The columns of $R_\theta$ are $(\cos\theta,\sin\theta)$ and $(-\sin\theta,\cos\theta)$. Explain, using what happens to the unit square, *why* a rotation keeps every length and angle, and *why* the same argument fails for the shear $\begin{pmatrix}1&k\quad 0&1\end{pmatrix}$ with $k\neq0$.
>
> **Novel application.** Consider $M=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$, which is not in the gallery. (a) Where do $\mathbf e_1$ and $\mathbf e_2$ land, and what does the unit square become? (b) Compute $M(3,1)$ and compare lengths. (c) Does $M$ keep lengths and angles? Is it a rotation? Give a reason.

> [!check]- Answer & Why  
> **Causal explanation.** The rotation's columns each have length $\sqrt{\cos^2\theta+\sin^2\theta}=1$, and their dot product is $0$. So the unit square lands as a unit square, merely turned. Since the grid is evenly spaced, every grid square becomes a congruent turned copy, so distances and angles are unchanged. For the shear, column 2 is $(k,1)$ with length $\sqrt{k^2+1}>1$, and its dot product with column 1 is $k\neq0$. The square becomes a slanted parallelogram, so the argument breaks at both the length and the perpendicularity requirements.
>
> **(a)** $\mathbf e_1\mapsto(0,1)$ and $\mathbf e_2\mapsto(1,0)$. The corners $(1,0)$ and $(0,1)$ swap, while $(0,0)$ and $(1,1)$ stay. The unit square lands on itself. This is a **reflection** across the line $y=x$, and points on that line do not move.
>
> **(b)** $M(3,1)=3(0,1)+1(1,0)=(1,3)$. Both vectors have length $\sqrt{10}$.
>
> **(c)** Yes, lengths and angles are kept: the columns have length $1$ and their dot product is $0\cdot1+1\cdot0=0$. But it is **not** a rotation. A rotation with first column $(0,1)$ needs $\cos\theta=0$ and $\sin\theta=1$, which forces column 2 to be $(-1,0)$, not $(1,0)$. Another telltale sign is that a reflection reverses the turning direction. Before, going from $\mathbf e_1$ to $\mathbf e_2$ was a counterclockwise quarter turn. Afterward, going from $(0,1)$ to $(1,0)$ is clockwise. This is the converse failure from the misconception repair: length-keeping does not imply rotation.

### Retention Anchors

**Core primitives**

- A matrix's columns are the landing places of $\mathbf e_1$ and $\mathbf e_2$. The unit square's image is the parallelogram on those columns, with $(1,1)$ landing at their sum.
- Gallery: scaling $\begin{pmatrix}s&0\quad 0&t\end{pmatrix}$, shear $\begin{pmatrix}1&k\quad 0&1\end{pmatrix}$, rotation $R_\theta=\begin{pmatrix}\cos\theta&-\sin\theta\quad \sin\theta&\cos\theta\end{pmatrix}$, reflection (mirror twin), projection (shadow).

**Causal edges**

- Fixed origin and evenly spaced grid $\Rightarrow$ the two columns determine the whole motion $\Rightarrow$ the unit square is a complete probe.
- Unit circle: $\mathbf e_1\mapsto(\cos\theta,\sin\theta)$. A quarter turn sends $(p,q)\mapsto(-q,p)$, so $\mathbf e_2\mapsto(-\sin\theta,\cos\theta)$.
- Unit-length, perpendicular columns $\Rightarrow$ the unit square stays a unit square $\Rightarrow$ lengths and angles are kept (rotations, reflections).
- Projection is the dot-product shadow, performed by a matrix, and it flattens the plane.

**Boundary conditions**

- Preserving lengths and angles is **not** a property of all linear transformations. Scaling, shear, and projection each break it.
- Rotation implies length-keeping, but length-keeping does not imply rotation (reflections keep lengths too).
- $R_\theta$ assumes counterclockwise angles from the positive $x$-axis and column vectors.
- Next unit (ch03.it04): sums and multiples of matrices.
