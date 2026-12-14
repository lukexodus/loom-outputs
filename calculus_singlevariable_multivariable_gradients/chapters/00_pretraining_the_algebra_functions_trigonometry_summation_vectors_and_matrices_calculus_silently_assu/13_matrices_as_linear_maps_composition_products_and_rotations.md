## Matrices as linear maps: composition, products, and rotations

### Advance Organizer

**Where you are.** This is the last stretch of Chapter 0, the pre-training. Everything later in the course (partial derivatives, gradients, Jacobians, the multivariable chain rule) manipulates *lists of numbers that act on lists of numbers*. This unit gives you the tool for that: the matrix.

**What you already own (one-line refreshers).**

- *Vectors and the dot product (ch00.it12):* $\mathbf u\cdot\mathbf v=\sum_i u_iv_i$, multiply matching entries and add.
- *Composition (ch00.it02):* $(f\circ g)(x)=f(g(x))$ is evaluated inside-out, and order matters.
- *Unit circle (ch00.it09):* the point at angle $\theta$ is $(\cos\theta,\sin\theta)$, and $\sin^2\theta+\cos^2\theta=1$.

**The problem this unit solves.** Suppose one machine turns a 3-number input into 2 numbers, and a second machine turns those 2 numbers into 5. You want a single object that describes "run both machines." Matrices give you that object and a shape rule that tells you in advance whether the pairing is legal.

**Three new ideas (and nothing else):**

1. A matrix times a vector is a function that dots each row with the input.
2. A matrix times a matrix is the composition of two such functions.
3. Rotations are matrices, and composing two rotations yields the angle-addition identities.

**Conventions used here.** Vectors are written as columns. Angles are in radians. Rotations turn counterclockwise about the origin.

> [!question] Entry Prediction  
> Two machines act on a point $(x,y)$. Machine **P** swaps the coordinates: $(x,y)\mapsto(y,x)$. Machine **Q** doubles the first coordinate: $(x,y)\mapsto(2x,y)$.
>
> Start with $(1,3)$. Do you get the same final point whether you run P then Q, or Q then P? Commit to a prediction and compute both before opening the answer.

> [!check]- Answer & Why  
> P then Q: $(1,3)\to(3,1)\to(6,1)$.  
> Q then P: $(1,3)\to(2,3)\to(3,2)$.
>
> The results differ. Doubling "the first coordinate" means something different once the coordinates have been swapped. Order matters for composition (you saw this with $f\circ g$ versus $g\circ f$), and it will matter for matrices.

### Concrete-to-Abstract Model

#### Step 1: Matrix times vector

A **matrix** is a rectangular grid of numbers. Its **shape** is $m\times n$: $m$ rows and $n$ columns. A matrix acts on a vector by **dotting each row with the vector**; each dot product becomes one entry of the output.

$$
\begin{pmatrix}2&1\\0&3\end{pmatrix}\begin{pmatrix}4\\5\end{pmatrix}=\begin{pmatrix}2\cdot4+1\cdot5\\0\cdot4+3\cdot5\end{pmatrix}=\begin{pmatrix}13\\15\end{pmatrix}
$$

Shapes can change. A $2\times3$ matrix has rows of length 3, so it needs a 3-entry input and returns a 2-entry output:

$$
\begin{pmatrix}1&0&2\\0&1&-1\end{pmatrix}\begin{pmatrix}3\\4\\5\end{pmatrix}=\begin{pmatrix}3+0+10\\0+4-5\end{pmatrix}=\begin{pmatrix}13\\-1\end{pmatrix}
$$

Shape rule: $(2\times3)(3\times1)=(2\times1)$. The row length must equal the input length, or the dot products are undefined.

**Why this is called a linear map.** The function $\mathbf v\mapsto A\mathbf v$ is *linear*: it keeps sums and scalings intact, so $A(\mathbf u+\mathbf v)=A\mathbf u+A\mathbf v$ and $A(c\mathbf v)=cA\mathbf v$. Check with the first matrix above:

- $A(1,0)=(2,0)$, which is column 1 of $A$.
- $A(0,1)=(1,3)$, which is column 2 of $A$.
- $A(1,1)=(3,3)=(2,0)+(1,3)$ ✓

So there is a second reading: **the columns of $A$ are where the unit vectors $(1,0)$ and $(0,1)$ land**, and $A(x,y)=x\cdot(\text{col }1)+y\cdot(\text{col }2)$. Check: $4(2,0)+5(1,3)=(13,15)$ ✓. Both readings give the same numbers. We will use the second one to build rotations.

#### Step 2: Matrix times matrix is composition

Machine P is $P=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$, since $P(x,y)=(y,x)$. Machine Q is $Q=\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$, since $Q(x,y)=(2x,y)$.

"Run Q, then P" is $P(Q\mathbf v)$. We want one matrix $PQ$ with $(PQ)\mathbf v=P(Q\mathbf v)$. Its columns are $P$ applied to each column of $Q$, which means entry $(i,j)$ of $PQ$ is (row $i$ of $P$)$\,\cdot\,$(column $j$ of $Q$):

$$
PQ=\begin{pmatrix}0\cdot2+1\cdot0&0\cdot0+1\cdot1\\1\cdot2+0\cdot0&1\cdot0+0\cdot1\end{pmatrix}=\begin{pmatrix}0&1\\2&0\end{pmatrix}
$$

Test on $(1,3)$: $PQ\begin{pmatrix}1\quad 3\end{pmatrix}=\begin{pmatrix}3\quad 2\end{pmatrix}$, matching "Q then P" from the prediction ✓. The product in the other order is $QP=\begin{pmatrix}0&2\quad 1&0\end{pmatrix}$, and $QP(1,3)=(6,1)$ matches "P then Q" ✓.

**Read products right to left**, like $f(g(x))$: in $AB$, the matrix $B$ acts first. This is the same inside-out evaluation as $f\circ g$.

```mermaid
flowchart LR
  v["v: n entries"] -->|"C acts first: k×n"| w["Cv: k entries"]
  w -->|"B acts second: m×k"| u["B(Cv): m entries"]
  v -.->|"BC in one step: m×n"| u
```

The inner number $k$ is the hand-off between the two machines. It must match, and it disappears from the result:

| $A$ | $B$ | $AB$ |
| --- | --- | --- |
| $2\times3$ | $3\times2$ | $2\times2$ (inner 3 = 3) |
| $3\times2$ | $2\times3$ | $3\times3$ (inner 2 = 2) |
| $2\times3$ | $2\times3$ | **undefined** (inner 3 ≠ 2) |

**Invariant:** $(AB)\mathbf v=A(B\mathbf v)$, and the shape rule is $(m\times k)(k\times n)=m\times n$.

#### Bridge forward (a preview, with no calculus needed yet)

- A dot product is a matrix product: a $1\times n$ row times an $n\times1$ column is a $1\times1$ number. Later, a *gradient* will be a list of numbers dotted with a direction, which is exactly this case.
- A layer in a machine-learning model is a matrix acting on a vector, and a stack of layers is a product of matrices, read right to left as above.
- Later you will meet a matrix called the **Jacobian**, and the multivariable chain rule will say that the matrix for a composite is the *product* of the two matrices. The shape rule here will tell you in advance whether that product is legal.

#### Step 3: Rotations

Let $c=\cos\theta$ and $s=\sin\theta$. Rotating the plane by $\theta$ is a linear map, because it turns a whole sum-parallelogram rigidly. By the columns reading, we need only find where $(1,0)$ and $(0,1)$ land.

- $(1,0)$ sits at angle $0$ on the unit circle. Turning by $\theta$ puts it at $(c,s)$.
- $(0,1)$ is $(1,0)$ turned $90^\circ$ counterclockwise. Turning $(x,y)$ by $90^\circ$ gives $(-y,x)$. This follows from linearity: $(x,y)=x(1,0)+y(0,1)\mapsto x(0,1)+y(-1,0)$. So the image of $(0,1)$ is the turn of $(c,s)$ by $90^\circ$, which is $(-s,c)$.

$$
R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}
$$

Sanity check at $\theta=\pi/2$: $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$, and $R(1,0)=(0,1)$ ✓.

### Worked → Faded Practice + Misconception Repair

#### Worked example

Compute $AB$ for $A=\begin{pmatrix}1&2\quad 0&-1\end{pmatrix}$ and $B=\begin{pmatrix}3&0&1\quad 1&2&0\end{pmatrix}$.

1. **Shape first.** $A$ is $2\times2$, $B$ is $2\times3$. The inner numbers match (2 = 2), so the product exists and is $2\times3$. *Why check first:* it is cheap, and it prevents computing something meaningless.
2. **Columns of $B$:** $(3,1)$, $(0,2)$, $(1,0)$. Each column of $AB$ is $A$ applied to one of them.
3. $A(3,1)=(1\cdot3+2\cdot1,\;0\cdot3+(-1)\cdot1)=(5,-1)$.
4. $A(0,2)=(0+4,\;0-2)=(4,-2)$.
5. $A(1,0)=(1,\;0)$.

$$
AB=\begin{pmatrix}5&4&1\\-1&-2&0\end{pmatrix}
$$

6. **Check by composition.** Let $\mathbf v=(1,1,1)$. Then $B\mathbf v=(4,3)$ and $A(4,3)=(10,-3)$. Directly, $(AB)\mathbf v=(5+4+1,\;-1-2+0)=(10,-3)$ ✓.

#### Faded example

Compute $CD$ for $C=\begin{pmatrix}2&1\quad 1&1\end{pmatrix}$ and $D=\begin{pmatrix}1&-1\quad -1&2\end{pmatrix}$.

- Shape: $(2\times2)(2\times2)=2\times2$ ✓.
- Column 1 of $CD$ is $C(1,-1)=(2-1,\;1-1)=(1,0)$.

> [!question] Faded step  
> Find column 2 of $CD$ by applying $C$ to column 2 of $D$, which is $(-1,2)$. Then write the full $CD$. What do you notice about it?

> [!check]- Answer & Why  
> $C(-1,2)=(2\cdot(-1)+1\cdot2,\;1\cdot(-1)+1\cdot2)=(0,1)$.
>
> So $CD=\begin{pmatrix}1&0\quad 0&1\end{pmatrix}$. It sends $(1,0)\mapsto(1,0)$ and $(0,1)\mapsto(0,1)$, so it leaves every vector unchanged. That means $D$ *undoes* $C$, just as $f^{-1}$ undoes $f$ in an undo-pipeline. (Computing $DC$ also gives this "do-nothing" matrix, which is special to undoing pairs.)

#### Misconception repair

**Misconception 1: "$AB=BA$."** Refuted by counterexample, using the substitution-check habit. Above, $PQ=\begin{pmatrix}0&1\quad 2&0\end{pmatrix}$ but $QP=\begin{pmatrix}0&2\quad 1&0\end{pmatrix}$. They are different machines, because "swap then double" and "double then swap" act on different coordinates. For some shapes the reversed product does not even exist: $(2\times3)(3\times2)$ is $2\times2$, but the reversed product is $3\times3$.

**Misconception 2: "A matrix product multiplies entries position by position."** Test it on $P$ and $Q$. Position-by-position gives $\begin{pmatrix}0&0\quad 2&0\end{pmatrix}$, which sends $(1,3)\mapsto(0,2)$. But the true outcomes were $(3,2)$ and $(6,1)$, so the rule fails. It also cannot handle $(2\times3)(3\times2)$, where the grids have different shapes. The correct rule is row-dot-column, because composition feeds the output of one machine into the inputs of the next.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> In your own words: (a) why must the inner shapes match for $AB$ to exist, and (b) why does $AB\neq BA$ in general? Tie both to what the matrices *do*.

> [!check]- Answer & Why  
> (a) $B$ outputs vectors of length $k$ (its row count), and $A$ dots each of its rows with an input, so its rows must also have length $k$. If the lengths differ, the dot products are undefined, because the hand-off between machines is incompatible.  
> (b) $AB$ means "$B$ first, then $A$," and $BA$ means "$A$ first, then $B$." Each machine's action depends on what it receives. Swapping the order changes the inputs, as with swap-then-double versus double-then-swap.

> [!question] Exit 2: Unaided computation  
> For $M=\begin{pmatrix}1&2&0\quad 0&1&3\end{pmatrix}$ and $N=\begin{pmatrix}1&0\quad 2&1\quad 0&4\end{pmatrix}$: predict the shapes of $MN$ and $NM$, then compute $MN$.

> [!check]- Answer & Why  
> $M$ is $2\times3$ and $N$ is $3\times2$, so $MN$ is $2\times2$ and $NM$ is $3\times3$.
>
> Columns of $N$: $(1,2,0)$ and $(0,1,4)$. Row 1 of $M$ is $(1,2,0)$ and row 2 is $(0,1,3)$.
>
> - $1\cdot1+2\cdot2+0=5$ and $1\cdot0+2\cdot1+0=2$.
> - $0+1\cdot2+0=2$ and $0+1\cdot1+3\cdot4=13$.
>
> $MN=\begin{pmatrix}5&2\quad 2&13\end{pmatrix}$. The shapes differ, so $MN\neq NM$ automatically.

> [!question] Exit 3: Transfer  
> Rotating by $b$ and then by $a$ is the same as rotating by $a+b$, so $R(a)R(b)=R(a+b)$. (a) Multiply the two matrices out and read off formulas for $\cos(a+b)$ and $\sin(a+b)$. (b) Use them with $a=\pi/4$, $b=\pi/6$ to find exact values of $\cos(5\pi/12)$ and $\sin(5\pi/12)$, then verify with $\sin^2+\cos^2=1$.

> [!check]- Answer & Why  
> (a) The first column of $R(a)R(b)$ is $R(a)(\cos b,\sin b)$:
>
> - Top entry: $\cos a\cos b-\sin a\sin b$.
> - Bottom entry: $\sin a\cos b+\cos a\sin b$.
>
> The first column of $R(a+b)$ is $(\cos(a+b),\sin(a+b))$. Matching entries gives
>
> $$
> \cos(a+b)=\cos a\cos b-\sin a\sin b,\qquad \sin(a+b)=\sin a\cos b+\cos a\sin b.
> $$
>
> (b) With $\cos\frac\pi4=\sin\frac\pi4=\frac{\sqrt2}2$, $\cos\frac\pi6=\frac{\sqrt3}2$, $\sin\frac\pi6=\frac12$:
>
> - $\cos\frac{5\pi}{12}=\frac{\sqrt2}2\cdot\frac{\sqrt3}2-\frac{\sqrt2}2\cdot\frac12=\frac{\sqrt6-\sqrt2}4\approx0.259$
> - $\sin\frac{5\pi}{12}=\frac{\sqrt2}2\cdot\frac{\sqrt3}2+\frac{\sqrt2}2\cdot\frac12=\frac{\sqrt6+\sqrt2}4\approx0.966$
>
> Check: $\frac{(\sqrt6-\sqrt2)^2+(\sqrt6+\sqrt2)^2}{16}=\frac{(8-2\sqrt{12})+(8+2\sqrt{12})}{16}=1$ ✓.

### Retention Anchors

**Core primitives**

- $A\mathbf v$: dot each row of $A$ with $\mathbf v$. Equivalently, blend the columns of $A$ using the entries of $\mathbf v$.
- $AB$: entry $(i,j)$ is (row $i$ of $A$)$\cdot$(column $j$ of $B$). It is the single matrix for "do $B$, then $A$."
- $R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\quad \sin\theta&\cos\theta\end{pmatrix}$, whose columns are the landing spots of $(1,0)$ and $(0,1)$.

**Causal edges**

- Composition of linear maps → matrix product. The product is *defined* so that $(AB)\mathbf v=A(B\mathbf v)$.
- $R(a)R(b)=R(a+b)$, because turning twice is turning once by the total angle. Expanding the product → the angle-addition identities.
- A $1\times n$ row times a column is a dot product. This is the shape-level link to gradients later.

**Boundary conditions**

- $(m\times k)(k\times n)=m\times n$ holds only if the inner $k$'s match. Otherwise the product is undefined.
- $AB\ne BA$ in general. Plane rotations about one common point are a special family that *does* commute, since $R(a)R(b)=R(a+b)=R(b)R(a)$.
- Never multiply entries position by position; that is a different operation and it is not composition.

**Spiral link.** Matrix products are the same inside-out, order-sensitive composition you met in ch00.it02, now carried out on lists of numbers instead of single numbers.
