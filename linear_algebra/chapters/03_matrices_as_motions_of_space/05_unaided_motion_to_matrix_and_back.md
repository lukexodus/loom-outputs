## Unaided: Motion to Matrix and Back

### Advance Organizer

**Where you are:** this is the "do it from a blank page" unit of Chapter 3, *Matrices as Motions of Space*.

**What you bring:**

- *A Gallery of Motions:* scaling, shear, rotation, reflection and projection can each be written as a matrix.
- *Matrix Sums, Multiples, and Identity:* matrices add and scale entry by entry, and the identity matrix leaves every vector where it is.

**The problem solved:** you will turn a sentence such as "mirror everything across this line" into a matrix, check it, and turn an unfamiliar matrix back into a picture.

**Conventions:** vectors are written as columns when multiplied, $\mathbf{e}_1=(1,0)$, $\mathbf{e}_2=(0,1)$, and rotations are counterclockwise.

> [!question] Entry Prediction  
> A hidden $2\times2$ matrix sends $(1,0)$ to $(0,1)$. A friend says, "So it is the quarter turn." How many different $2\times2$ matrices could it be: one, two, or infinitely many? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Infinitely many.** The input $(1,0)$ reveals only the first column. The matrix has the form
>
> $$
> \begin{pmatrix}0&b\\1&d\end{pmatrix}
> $$
>
> and $b$ and $d$ can be any numbers. The quarter turn is just the choice $b=-1$, $d=0$.

### Concrete-to-Abstract Model

#### Concrete: a quarter turn

Picture a unit square on grid paper, pinned at the origin. Turn the paper a quarter turn.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 220" width="100%" style="max-width:540px" role="img">  
<title>Quarter turn before and after (svg_diagram)</title>  
<rect x="0" y="0" width="540" height="220" fill="`#ffffff`" />  
<g stroke="`#999999`" stroke-width="1"><line x1="55" y1="150" x2="240" y2="150" /><line x1="120" y1="40" x2="120" y2="185" /><line x1="320" y1="150" x2="500" y2="150" /><line x1="400" y1="40" x2="400" y2="185" /></g>  
<polygon points="120,150 160,150 160,110 120,110" fill="`#cccccc`" fill-opacity="0.5" />  
<polygon points="400,150 400,110 360,110 360,150" fill="`#cccccc`" fill-opacity="0.5" />  
<g stroke-width="3"><line x1="120" y1="150" x2="160" y2="150" stroke="`#1f6feb`" /><line x1="120" y1="150" x2="120" y2="110" stroke="`#d9730d`" /><line x1="400" y1="150" x2="400" y2="110" stroke="`#1f6feb`" /><line x1="400" y1="150" x2="360" y2="150" stroke="`#d9730d`" /></g>  
<g fill="`#1f6feb`"><polygon points="160,150 151,145 151,155" /><polygon points="400,110 395,119 405,119" /></g>  
<g fill="`#d9730d`"><polygon points="120,110 115,119 125,119" /><polygon points="360,150 369,145 369,155" /></g>  
<g stroke="`#8250df`" stroke-dasharray="5 4" stroke-width="2"><line x1="120" y1="150" x2="200" y2="110" /><line x1="400" y1="150" x2="360" y2="70" /></g>  
<g fill="`#8250df`"><circle cx="200" cy="110" r="5" /><circle cx="360" cy="70" r="5" /></g>  
<g fill="`#222222`" font-family="sans-serif" font-size="13"><text x="150" y="168">e1</text><text x="97" y="112">e2</text><text x="206" y="108">(2,1)</text><text x="406" y="112">e1 lands</text><text x="338" y="168">e2 lands</text><text x="318" y="68">(-1,2)</text><text x="95" y="210">Before (svg_diagram)</text><text x="385" y="210">After</text></g>  
</svg>

The arrow $\mathbf{e}_1$ now points up, at $(0,1)$. The arrow $\mathbf{e}_2$ now points left, at $(-1,0)$. Those two landing places are the columns:

$$
R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}
$$

#### Representational: the two-way procedure

A **test vector** is an extra input you use to check your matrix. You predict where it lands from the words alone, then see whether the matrix agrees.

```mermaid
flowchart TD
    A["Motion described in words"] --> B{"Origin fixed, grid lines straight and evenly spaced?"}
    B -- No --> C["No 2x2 matrix does this"]
    B -- Yes --> D["Find where e1 and e2 land"]
    D --> E["Write the landing places as columns"]
    E --> F["Predict a test vector from the words"]
    F --> G["Multiply the matrix by the test vector"]
    G --> H{"Same result?"}
    H -- No --> I["Recheck the columns and the prediction"]
    H -- Yes --> J["Spot check passed"]
```

For the quarter turn, take $(2,1)$, which means "2 right, 1 up". After turning, that becomes "2 up, 1 left", or $(-1,2)$. The matrix gives the same:

$$
R\begin{pmatrix}2\\1\end{pmatrix}=\begin{pmatrix}0(2)+(-1)(1)\\1(2)+0(1)\end{pmatrix}=\begin{pmatrix}-1\\2\end{pmatrix}
$$

#### Abstract: the invariant

For any matrix $A$ and any input $(x,y)$:

$$
A\begin{pmatrix}x\\y\end{pmatrix}=x\,(A\mathbf{e}_1)+y\,(A\mathbf{e}_2)
$$

Two landing places decide where **every** point goes. If a motion moves the origin, such as "slide everything right by 2", no $2\times2$ matrix can produce it, because a matrix always sends $(0,0)$ to $(0,0)$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: words to matrix

**Motion:** mirror every point across the line $y=-x$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Can it be a matrix? | The origin is on the mirror, so it stays put; mirroring keeps the grid evenly spaced. | Both conditions are needed. |
| 2. Land $\mathbf{e}_1$ | $(1,0)\to(0,-1)$ | This gives column 1. |
| 3. Land $\mathbf{e}_2$ | $(0,1)\to(-1,0)$ | This gives column 2. |
| 4. Assemble | $F=\begin{pmatrix}0&-1\quad -1&0\end{pmatrix}$ | Landing places go in as columns, not rows. |

**Step 5, test with $(3,1)$.** Predict without using $F$. Split the arrow into a part along the mirror and a part perpendicular to it:

$$
(3,1)=(1,-1)+(2,2)
$$

The mirror keeps $(1,-1)$ and reverses $(2,2)$, giving $(1,-1)+(-2,-2)=(-1,-3)$.

Now use the row-dot-column shortcut: $F(3,1)=(0\cdot3+(-1)\cdot1,\;(-1)\cdot3+0\cdot1)=(-1,-3)$. They match.

#### Worked example B: unseen matrix to sketch

$$
M=\begin{pmatrix}2&1\\0&1\end{pmatrix}
$$

1. **Read the columns:** $\mathbf{e}_1$ lands at $(2,0)$ and $\mathbf{e}_2$ lands at $(1,1)$, because columns are landing places.
2. **Add them for the far corner:** $(1,1)$ lands at $(2,0)+(1,1)=(3,1)$, because of linearity.
3. **Join the four corners:** $(0,0)$, $(2,0)$, $(3,1)$, $(1,1)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 180" width="100%" style="max-width:480px" role="img">  
<title>Unit square moved by M (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="180" fill="`#ffffff`" />  
<g stroke="`#999999`"><line x1="30" y1="130" x2="170" y2="130" /><line x1="60" y1="40" x2="60" y2="150" /><line x1="230" y1="130" x2="460" y2="130" /><line x1="260" y1="40" x2="260" y2="150" /></g>  
<polygon points="60,130 120,130 120,70 60,70" fill="`#cccccc`" fill-opacity="0.5" stroke="`#555555`" />  
<polygon points="260,130 380,130 440,70 320,70" fill="`#cccccc`" fill-opacity="0.5" stroke="`#555555`" />  
<g stroke-width="3"><line x1="60" y1="130" x2="120" y2="130" stroke="`#1f6feb`" /><line x1="60" y1="130" x2="60" y2="70" stroke="`#d9730d`" /><line x1="260" y1="130" x2="380" y2="130" stroke="`#1f6feb`" /><line x1="260" y1="130" x2="320" y2="70" stroke="`#d9730d`" /></g>  
<g fill="`#1f6feb`"><polygon points="120,130 111,125 111,135" /><polygon points="380,130 371,125 371,135" /></g>  
<g fill="`#d9730d`"><polygon points="60,70 55,79 65,79" /><polygon points="320,70 316.4,80.6 309.4,73.6" /></g>  
<g fill="`#222222`" font-family="sans-serif" font-size="13"><text x="105" y="148">(1,0)</text><text x="64" y="62">(0,1)</text><text x="365" y="148">(2,0)</text><text x="300" y="62">(1,1)</text><text x="430" y="62">(3,1)</text><text x="40" y="172">Before (svg_diagram)</text><text x="330" y="172">After</text></g>  
</svg>

**In words:** the bottom edge doubles in length, and the top edge stays at height 1 while sliding right.

#### Your turn: faded steps

> [!question] Faded A: words to matrix  
> **Motion:** project every point onto the line $y=x$ (take its perpendicular shadow on that line).  
> Given: $(1,0)$ casts its shadow at $(\tfrac12,\tfrac12)$.  
> Find where $(0,1)$ lands, write the matrix, and test it with $(3,1)$.

> [!check]- Answer & Why  
> $(0,1)$ also lands at $(\tfrac12,\tfrac12)$, because it sits at the same angle to the line, on the other side.
>
> $$
> P=\begin{pmatrix}\tfrac12&\tfrac12\\ \tfrac12&\tfrac12\end{pmatrix}
> $$
>
> **Prediction from the shadow formula:** with $\mathbf{d}=(1,1)$, the shadow of $(3,1)$ is $\frac{(3,1)\cdot\mathbf{d}}{\mathbf{d}\cdot\mathbf{d}}\,\mathbf{d}=\frac42(1,1)=(2,2)$.  
> **Matrix:** $P(3,1)=(2,2)$. They match. The columns are equal because both unit arrows cast the same shadow.

> [!question] Faded B: matrix to sketch  
> For $N=\begin{pmatrix}1&0\quad -1&1\end{pmatrix}$, list the four corners the unit square moves to and describe the motion in one sentence.

> [!check]- Answer & Why  
> The columns give $\mathbf{e}_1\to(1,-1)$ and $\mathbf{e}_2\to(0,1)$. Their sum is $(1,0)$, so the corners are $(0,0)$, $(1,-1)$, $(1,0)$, $(0,1)$.  
> In general $N(x,y)=(x,\,y-x)$: each point keeps its horizontal position and shifts vertically by $-x$. This is a **vertical shear**. Points right of the vertical axis move down, and points left of it move up.

#### Misconception repair: "one test vector is enough"

**It is not.** Compare the quarter turn $R$ with the mirror across $y=x$, which is $S=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$.

| Input | $R$ (turn) | $S$ (mirror) |
| --- | --- | --- |
| $(1,0)$ | $(0,1)$ | $(0,1)$ |
| $(0,1)$ | $(-1,0)$ | $(1,0)$ |
| $(2,1)$ | $(-1,2)$ | $(1,2)$ |

A "less simple" input does not rescue a single test. The wrong matrix $B=\begin{pmatrix}0&-1\quad 0&2\end{pmatrix}$ also sends $(2,1)$ to $(-1,2)$, yet sends $(1,0)$ to $(0,0)$.

**What does pin it down:** two **linearly independent** inputs (neither is a multiple of the other). Suppose $A$ and $C$ agree on independent $\mathbf{u}$ and $\mathbf{v}$. These form a basis, so any input is $a\mathbf{u}+b\mathbf{v}$, and

$$
A(a\mathbf{u}+b\mathbf{v})=aA\mathbf{u}+bA\mathbf{v}=aC\mathbf{u}+bC\mathbf{v}=C(a\mathbf{u}+b\mathbf{v})
$$

So $A$ and $C$ move every point identically. By contrast, testing $(1,0)$ and then $(3,0)$ adds nothing, since linearity already forces the second result.

**Choosing a spot-check vector:** use two nonzero, unequal entries, such as $(2,1)$. The input $(1,1)$ cannot detect swapped columns, because it simply adds the two columns in either order. A failed test proves something is wrong; one passed test does not prove everything is right.

### Exit Check (Production & Transfer)

Work on blank paper before opening any answer.

> [!question] 1. Explain the cause  
> A classmate checks a matrix for "stretch horizontally by 3" using only the input $(0,1)$, and it passes. Give a wrong matrix that also passes, and explain why the test missed the error.

> [!check]- Answer & Why  
> The identity $\begin{pmatrix}1&0\quad 0&1\end{pmatrix}$ passes, since the correct matrix $\begin{pmatrix}3&0\quad 0&1\end{pmatrix}$ also leaves $(0,1)$ fixed.  
> The input $(0,1)$ equals $0\,\mathbf{e}_1+1\,\mathbf{e}_2$, so it uses none of column 1. An error there is invisible to this test.

> [!question] 2. Build from a blank page  
> Every point keeps its height and slides left by twice its height. Write the matrix and verify it.

> [!check]- Answer & Why  
> $(1,0)$ has height 0, so it stays. $(0,1)$ slides left by 2, to $(-2,1)$.
>
> $$
> \begin{pmatrix}1&-2\\0&1\end{pmatrix}
> $$
>
> **Test $(3,1)$:** the words give $(3-2,\,1)=(1,1)$, and the matrix gives the same. This is a horizontal shear to the left.

> [!question] 3. Transfer: neither input is a standard unit vector  
> An unknown matrix $A$ sends $(1,1)\to(3,1)$ and $(1,-1)\to(1,-1)$. Find $A$, and say why your answer is the only one.

> [!check]- Answer & Why  
> Write the standard unit vectors using the two inputs: $\mathbf{e}_1=\tfrac12[(1,1)+(1,-1)]$ and $\mathbf{e}_2=\tfrac12[(1,1)-(1,-1)]$.  
> By linearity, $A\mathbf{e}_1=\tfrac12[(3,1)+(1,-1)]=(2,0)$ and $A\mathbf{e}_2=\tfrac12[(3,1)-(1,-1)]=(1,1)$.
>
> $$
> A=\begin{pmatrix}2&1\\0&1\end{pmatrix}
> $$
>
> It is the only one because $(1,1)$ and $(1,-1)$ are independent, so they decide where every input goes. This is the matrix $M$ from worked example B.

> [!question] 4. Sketch an unseen matrix  
> Sketch the effect of $\begin{pmatrix}0&2\quad 1&0\end{pmatrix}$ on the unit square. Then explain why the outline alone does not identify the motion.

> [!check]- Answer & Why  
> $\mathbf{e}_1\to(0,1)$ and $\mathbf{e}_2\to(2,0)$. The corners are $(0,0)$, $(0,1)$, $(2,1)$, $(2,0)$: a rectangle 2 wide and 1 tall.  
> The horizontal stretch $\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$ draws the **same outline**, but sends $\mathbf{e}_1$ to $(2,0)$ instead. Label where each arrow lands. The outline shows the region covered, not which point went where.

### Retention Anchors

**Core primitives**

- Column 1 is where $(1,0)$ lands; column 2 is where $(0,1)$ lands.
- A test vector's landing place should be predicted from the words, independently of the matrix.

**Causal edges**

- Linearity → two landing places determine every output.
- Two independent matching inputs → the matrix is uniquely fixed.
- One input, or two on the same line through the origin → part of the matrix remains undetermined.

**Boundary conditions**

- A motion that moves the origin or bends or unevenly spaces the grid has no $2\times2$ matrix.
- Any independent pair can identify a matrix; $\mathbf{e}_1$ and $\mathbf{e}_2$ are the most convenient because their outputs are the columns.
- A sketch needs labeled arrows, not only an outline.
