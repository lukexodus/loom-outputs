## Change of Basis

### Advance Organizer

**Where this fits.** In earlier units you described a motion (a matrix $A$) using the standard grid, where every address is "so many steps along $\mathbf{e}_1$, so many along $\mathbf{e}_2$". You also learned that any basis can serve as a grid (*Basis and Coordinates*), and that the inverse of a matrix undoes it (*Inverse Matrices*). This unit joins those two ideas.

**The problem it solves.** The same motion can look messy in one grid and simple in another. Before we can pick a better grid, we need a reliable way to:

1. translate a vector's address from one grid to the other, and
2. rewrite a matrix so that it works on addresses in the new grid.

The next unit (ch07.it02) uses this translation tool to ask which grid makes a matrix easiest to read. Here we build the tool and practice it until it is reliable.

**Jargon check.** "Standard coordinates" means addresses on the usual grid, built from $\mathbf{e}_1=(1,0)$ and $\mathbf{e}_2=(0,1)$. "$B$-coordinates" means addresses on the grid built from a basis $B=\{\mathbf{b}_1,\mathbf{b}_2\}$. We write $[\mathbf{v}]_B$ for the $B$-coordinates of $\mathbf{v}$. **The order of the basis vectors matters**, so we always list them as $\mathbf{b}_1$ first, $\mathbf{b}_2$ second.

> [!question] Entry Prediction  
> Take the basis $\mathbf{b}_1=(2,1)$, $\mathbf{b}_2=(1,1)$. A vector $\mathbf{v}$ has $B$-coordinates $[\mathbf{v}]_B=(3,-2)$, meaning "three copies of $\mathbf{b}_1$, then two copies of $\mathbf{b}_2$ backwards."
>
> Before reading on, predict: what are the standard coordinates of $\mathbf{v}$? And can you think of one matrix, built only from $\mathbf{b}_1$ and $\mathbf{b}_2$, that would do this conversion for any recipe?

> [!check]- Answer & Why  
> $\mathbf{v}=3\mathbf{b}_1-2\mathbf{b}_2=3(2,1)-2(1,1)=(6-2,\,3-2)=(4,1)$.
>
> The conversion is a linear combination of $\mathbf{b}_1$ and $\mathbf{b}_2$, which is exactly what "matrix times vector = combination of columns" computes. So the matrix with $\mathbf{b}_1$ and $\mathbf{b}_2$ as its columns does the job. That matrix is $P$, defined below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to give directions

Imagine a city with a regular street grid. You tell a friend where a café is: "4 blocks east, 1 block north." Another friend uses two main roads instead. Road 1 climbs 2 blocks north for every 1... more simply, step along Road 1 by $(2,1)$ and along Road 2 by $(1,1)$. This friend says: "3 steps along Road 1, then 2 steps backwards along Road 2."

Both directions reach the **same café**. Only the *recipe* differs. Translating between the two recipes does not move the café.

#### Representational: the picture and the table

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 190" role="img" width="100%" style="max-width:420px">  
<title>One point, two routes: standard coordinates and B-coordinates (svg_diagram)</title>  
<line x1="30" y1="150" x2="290" y2="150" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="150" x2="30" y2="10" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="150" x2="240" y2="45" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<line x1="240" y1="45" x2="170" y2="115" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#ah)" />  
<line x1="30" y1="150" x2="170" y2="115" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="110" y="78" font-size="11" fill="currentColor">3·b₁</text>  
<text x="215" y="95" font-size="11" fill="currentColor">−2·b₂</text>  
<text x="175" y="132" font-size="11" fill="currentColor">v = (4, 1)</text>  
<text x="34" y="164" font-size="10" fill="currentColor">origin</text>  
</svg>

The thick arrow is $\mathbf{v}$ itself. The solid-then-dashed route is the $B$-recipe: three $\mathbf{b}_1$-steps, then two backwards $\mathbf{b}_2$-steps. The arrow is the same; only the route to it changes.

|  | Standard grid | $B$-grid |
| --- | --- | --- |
| Recipe for $\mathbf{v}$ | $(4,1)$ | $(3,-2)$ |
| Meaning | $4\mathbf{e}_1+1\mathbf{e}_2$ | $3\mathbf{b}_1-2\mathbf{b}_2$ |

#### Abstract: the rule

Put the basis vectors in the columns of the **basis matrix**:

$$
P=\begin{bmatrix}\mathbf{b}_1 & \mathbf{b}_2\end{bmatrix}=\begin{bmatrix}2&1\\1&1\end{bmatrix}
$$

Because a matrix times a vector is a combination of the matrix's columns,

$$
P\,[\mathbf{v}]_B=\mathbf{v}\qquad\text{(recipe in, vector out in standard coordinates).}
$$

Since $\mathbf{b}_1,\mathbf{b}_2$ are independent, $\det P\neq 0$, so $P^{-1}$ exists and undoes $P$:

$$
[\mathbf{v}]_B=P^{-1}\mathbf{v}.
$$

So $P^{-1}$ is the **coordinate translator**: it takes a standard address and returns the recipe in the $B$-grid.

---

#### Worked Example 1: translating a vector both ways

**Goal.** Convert $\mathbf{v}=(4,1)$ into $B$-coordinates, then back.

**Step 1: find $P^{-1}$.** For $2\times2$ matrices, $\det P=2\cdot1-1\cdot1=1$, and the inverse formula swaps the diagonal, negates the off-diagonal entries, and divides by the determinant:

$$
P^{-1}=\frac{1}{1}\begin{bmatrix}1&-1\\-1&2\end{bmatrix}.
$$

*Why:* we want the undo-machine for $P$, and this formula produces it.

**Step 2: translate to $B$.**

$$
P^{-1}\begin{bmatrix}4\\1\end{bmatrix}=\begin{bmatrix}1\cdot4-1\cdot1\\-1\cdot4+2\cdot1\end{bmatrix}=\begin{bmatrix}3\\-2\end{bmatrix}.
$$

*Why:* this reproduces the recipe $(3,-2)$ from the entry prediction, as it must.

**Step 3: translate back (check).**

$$
P\begin{bmatrix}3\\-2\end{bmatrix}=\begin{bmatrix}2\cdot3+1\cdot(-2)\\1\cdot3+1\cdot(-2)\end{bmatrix}=\begin{bmatrix}4\\1\end{bmatrix}.\ \checkmark
$$

---

### First-Principles Mechanism & Misconceptions

#### From vectors to motions: "translate, act, translate back"

A matrix $A$ is a motion described in standard coordinates: it takes standard addresses in and returns standard addresses out. Suppose we hold a vector as a $B$-recipe $[\mathbf{v}]_B$ and want the $B$-recipe of the moved vector, $[A\mathbf{v}]_B$. We cannot feed a $B$-recipe straight into $A$, because $A$ expects standard addresses. So we use three machines in order:

1. **Translate** the recipe into standard coordinates: apply $P$.
2. **Act**: apply $A$.
3. **Translate back** into a $B$-recipe: apply $P^{-1}$.

Matrices act right to left, as in *Multiplication as Composition*. Machine 1 is written rightmost:

$$
A_B \;=\; P^{-1}\,A\,P.
$$

Here $A_B$ is the **same motion described in $B$-coordinates**. It takes $[\mathbf{v}]_B$ in and returns $[A\mathbf{v}]_B$ out.

```mermaid
flowchart LR
  V["v in standard coordinates"] -->|"apply A"| AV["Av in standard coordinates"]
  VB["[v]_B in B-coordinates"] -->|"P: build the vector"| V
  AV -->|"P inverse: read the recipe"| AVB["[Av]_B in B-coordinates"]
  VB -.->|"A_B = P inverse A P, the whole trip"| AVB
```

The solid path goes up through $P$, across through $A$, and back down through $P^{-1}$. The dotted arrow is that whole trip packed into one matrix.

#### Worked Example 2: the quarter-turn seen from the $B$-grid

Let $A=\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$ (rotation by $90^\circ$) and use the same $P$.

**Step 1: compute $AP$ (act on the basis vectors).** Each column of $AP$ is $A$ applied to a column of $P$:

$$
A\mathbf{b}_1=A(2,1)=(-1,2),\qquad A\mathbf{b}_2=A(1,1)=(-1,1),\qquad AP=\begin{bmatrix}-1&-1\\2&1\end{bmatrix}.
$$

**Step 2: translate the result back with $P^{-1}$.**

$$
A_B=P^{-1}(AP)=\begin{bmatrix}1&-1\\-1&2\end{bmatrix}\begin{bmatrix}-1&-1\\2&1\end{bmatrix}=\begin{bmatrix}-3&-2\\5&3\end{bmatrix}.
$$

**Step 3: verify with a test vector.** Take the recipe $[\mathbf{v}]_B=(1,0)$, which is the vector $\mathbf{b}_1=(2,1)$. Rotating gives $(-1,2)$. Its $B$-recipe is $P^{-1}(-1,2)=(-1-2,\;1+4)=(-3,5)$. The first column of $A_B$ is $(-3,5)$. $\checkmark$

**Why this works as a second reading.** Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf{b}_j$. That is the same "columns are landing places" idea as before, with landings reported in $B$-addresses.

**Sanity check.** The original $A$ has trace $0$ and determinant $1$. So does $A_B$: $-3+3=0$ and $(-3)(3)-(-2)(5)=1$. A motion keeps these numbers whichever grid describes it, so this is a quick way to catch arithmetic slips.

#### Faded Example: a shear in the $B$-grid

Let $S=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ and use the same $P$ and $P^{-1}$.

**Step 1 (done for you).** $S\mathbf{b}_1=(3,1)$ and $S\mathbf{b}_2=(2,1)$, so $SP=\begin{bmatrix}3&2\quad 1&1\end{bmatrix}$.

> [!question] Step 2 (yours)  
> Compute $S_B=P^{-1}(SP)$.

> [!check]- Answer & Why
>
> $$
> S_B=\begin{bmatrix}1&-1\\-1&2\end{bmatrix}\begin{bmatrix}3&2\\1&1\end{bmatrix}=\begin{bmatrix}3-1&2-1\\-3+2&-2+2\end{bmatrix}=\begin{bmatrix}2&1\\-1&0\end{bmatrix}.
> $$
>
> Each column is the $B$-recipe of $S$ applied to a basis vector. This is the translate-back step done on both columns at once.

> [!question] Step 3 (yours)  
> Verify $S_B$ using the test recipe $(0,1)$, which is the vector $\mathbf{b}_2$. Compute $S\mathbf{b}_2$, convert it to a $B$-recipe, and compare with the second column of $S_B$.

> [!check]- Answer & Why  
> $S\mathbf{b}_2=(2,1)$, which is exactly $\mathbf{b}_1$, so its $B$-recipe is $(1,0)$. Computing it: $P^{-1}(2,1)=(2-1,\,-2+2)=(1,0)$. The second column of $S_B$ is $(1,0)$. $\checkmark$
>
> A match between the two routes shows that the arithmetic and the order of the three machines are both right.

#### Misconception: "P converts standard coordinates into $B$-coordinates"

> [!question] Predict  
> A classmate says: "$P$ holds the new basis, so $P$ turns a standard address into a $B$-address." Test this on $\mathbf{b}_1$ itself. In standard coordinates $\mathbf{b}_1=(2,1)$, and its $B$-recipe should obviously be $(1,0)$ (one $\mathbf{b}_1$, zero $\mathbf{b}_2$). What does $P(2,1)$ give?

> [!check]- Refute & Repair  
> **Refute.** $P(2,1)=(2\cdot2+1\cdot1,\;1\cdot2+1\cdot1)=(5,3)\neq(1,0)$. The claim fails on the simplest possible test.
>
> **Repair.** $P$ works in the other direction. Feed it the recipe $(1,0)$ and it returns the first column, $\mathbf{b}_1=(2,1)$. So $P$ turns $B$-recipes into standard addresses. The conversion the classmate wanted is $P^{-1}$: $P^{-1}(2,1)=(1\cdot2-1\cdot1,\;-2+2)=(1,0)$. $\checkmark$
>
> **Memory aid.** $P$ *builds* the vector from its recipe, and $P^{-1}$ *reads* the recipe off the vector.

**Boundary conditions.**

- If the columns of $P$ were dependent, for instance $(1,2)$ and $(2,4)$, then $\det P=0$, no $P^{-1}$ exists, and recipes would not be unique. We need a genuine basis.
- If $B$ is the standard basis, $P=I$ and nothing changes.
- Swapping the order of $\mathbf{b}_1,\mathbf{b}_2$ swaps the columns of $P$ and changes every recipe accordingly.

---

### Contrasting Cases

| Case | Motion $A$ | Basis | Computation | Result in new grid |
| --- | --- | --- | --- | --- |
| 1 | Quarter-turn | $B=\{(2,1),(1,1)\}$ | $P^{-1}AP$ | $\begin{bmatrix}-3&-2\quad 5&3\end{bmatrix}$ |
| 2 | Shear $S$ | $B$ (same) | $P^{-1}SP$ | $\begin{bmatrix}2&1\quad -1&0\end{bmatrix}$ |
| 3 | Quarter-turn | $C=\{(1,0),(1,1)\}$, so $P=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ | $P^{-1}AP$ | $\begin{bmatrix}-1&-2\quad 1&1\end{bmatrix}$ |
| Non-example 1 | Quarter-turn | $B$ | $P\,A\,P^{-1}$ (wrong order) | $\begin{bmatrix}3&-5\quad 2&-3\end{bmatrix}$ |
| Non-example 2 | Any | $\{(1,2),(2,4)\}$ | $P^{-1}$ | does not exist ($\det P=0$) |

**What to notice.**

- **Cases 1 and 3** describe the *same* quarter-turn in two different grids and produce two different matrices. A matrix is a description of a motion relative to a grid, not the motion itself.
- **Cases 1 and 2** share the grid but change the motion, so the matrices differ.
- **Non-example 1 fails the test vector.** If $PAP^{-1}$ were $A_B$, then recipe $(1,0)$ should map to $(-3,5)$. Instead it gives $(3,2)$. The wrong order puts $P^{-1}$ first, which feeds a $B$-recipe into a machine that expects a standard address and reads it backwards.
- **Non-example 2** fails before any multiplication: the vectors do not form a basis.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> With $B=\{(2,1),(1,1)\}$, say in words what $P$ does and what $P^{-1}$ does, and then write $A_B$ in terms of $A$, $P$, and $P^{-1}$. Which of the three machines acts first when $A_B$ is applied to a $B$-recipe?

> [!check]- Answer & Why  
> $P$ turns a $B$-recipe into standard coordinates. $P^{-1}$ turns standard coordinates into a $B$-recipe. $A_B=P^{-1}AP$. In a product, the rightmost matrix acts first, so $P$ acts first: the recipe must become a standard address before $A$, which only understands standard addresses, can use it. $P^{-1}$ acts last to report the answer as a recipe again.

> [!question] Discrimination  
> A vector has standard coordinates $(5,3)$. A student computes $P(5,3)$ and reports $(13,8)$ as its $B$-coordinates. Is that right? Find the correct $B$-coordinates and check your answer.

> [!check]- Answer & Why  
> No. The student used $P$ where $P^{-1}$ is needed (the same error as the misconception above). Correct: $P^{-1}(5,3)=(1\cdot5-1\cdot3,\;-5+2\cdot3)=(2,1)$. Check by rebuilding: $2(2,1)+1(1,1)=(5,3)$. $\checkmark$ The reported $(13,8)$ is the standard address of the vector with $B$-recipe $(5,3)$, which is a different vector.

> [!question] Novel transfer  
> Use the new basis $D=\{(1,1),(0,1)\}$, so $P=\begin{bmatrix}1&0\quad 1&1\end{bmatrix}$, and the horizontal shear $A=\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$.  
> (a) Find $P^{-1}$. (b) Compute $A_D=P^{-1}AP$. (c) Verify it with the test recipe $(1,0)$.

> [!check]- Answer & Why  
> (a) $\det P=1$, so $P^{-1}=\begin{bmatrix}1&0\quad -1&1\end{bmatrix}$.
>
> (b) $AP$ has columns $A(1,1)=(3,1)$ and $A(0,1)=(2,1)$, so $AP=\begin{bmatrix}3&2\quad 1&1\end{bmatrix}$. Then
>
> $$
> A_D=\begin{bmatrix}1&0\\-1&1\end{bmatrix}\begin{bmatrix}3&2\\1&1\end{bmatrix}=\begin{bmatrix}3&2\\-2&-1\end{bmatrix}.
> $$
>
> (c) Recipe $(1,0)$ is the vector $(1,1)$. Then $A(1,1)=(3,1)$, and $P^{-1}(3,1)=(3,\,-3+1)=(3,-2)$. The first column of $A_D$ is $(3,-2)$. $\checkmark$
>
> Quick extra check: trace $=3-1=2$ and determinant $=-3+4=1$, matching $A$.

> [!question] Spiral link  
> (From *Multiplication as Composition* and *Inverse Matrices*.) Explain in one or two sentences why $P^{-1}AP$ is a composition of three transformations, and why the inverse is exactly the right "undo" for the first one. Then say what you would expect $P^{-1}AP$ to equal if $A=I$ (the motion that does nothing), and why.

> [!check]- Answer & Why  
> Each of $P$, $A$, $P^{-1}$ is a transformation of the plane, and multiplying matrices composes them right to left. $P^{-1}$ is the exact undo of $P$ because $P^{-1}P=I$, so translating to standard coordinates and then back leaves a recipe unchanged.
>
> For $A=I$: $P^{-1}IP=P^{-1}P=I$. Doing nothing looks like doing nothing in every grid, so the identity matrix describes it in every basis.

---

### Retention Anchors

**Lean primitives**

- $P=[\mathbf{b}_1\ \mathbf{b}_2]$: the basis vectors sit in the columns, in the chosen order.
- $P$: $B$-recipe → standard coordinates. $P^{-1}$: standard coordinates → $B$-recipe.
- $A_B=P^{-1}AP$ is the same motion written for $B$-recipes.

**Causal edges**

- $A$ only understands standard addresses, so a recipe must first go through $P$ → this is why $P$ is the rightmost factor.
- The output of $A$ is a standard address, and we want a recipe → this is why $P^{-1}$ comes last, on the left.
- Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf{b}_j$ → a second, independent way to compute or check $A_B$.
- A true basis means $\det P\neq0$ → $P^{-1}$ exists and recipes are unique.
- Trace and determinant are the same for $A$ and $A_B$ in all our examples → a fast sanity check on arithmetic.

**Refuted misconception**

- *"$P$ converts standard coordinates into new-basis coordinates."* False: $P(2,1)=(5,3)$, not $(1,0)$. $P$ builds vectors from recipes; $P^{-1}$ reads recipes from vectors.
- *"$PAP^{-1}$ and $P^{-1}AP$ are interchangeable."* False: the wrong order fails the test vector (it gives $(3,2)$ instead of $(-3,5)$).

**Next:** ch07.it02 uses this translation to ask which grid makes a motion's matrix simplest to read.
