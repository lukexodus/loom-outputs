## Null Space, Column Space, and Rank

### Advance Organizer

Three ideas from earlier units carry this one:

- **Gaussian elimination** uses row operations to reach echelon form, where each pivot marks a column that brings a new equation and each free variable marks a column that doesn't.
- **Determinant as area scaling** says that a zero determinant squashes the plane flat.
- **Linear independence** asks whether some combination of vectors with weights not all zero can make the zero vector.

A matrix is a machine that takes an input arrow and produces an output arrow. Two questions about any such machine are:

1. **Which inputs get flattened to the zero vector?** Nothing is left of them in the output.
2. **Which outputs can the machine ever produce?**

The **null space** answers the first question and the **column space** answers the second. The **rank** is one number that measures how much of the output the machine fills. The determinant told us *whether* a collapse happens. This unit describes *what* collapses and *what* survives.

> [!question] Entry Prediction  
> Take $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$. Its columns are $(1,2)$ and $(2,4)$. Picture the unit square being sent through $A$ (the grid is carried along, as in earlier units).
>
> 1. What shape does the square land on?
> 2. Is there a nonzero input arrow that $A$ sends to $(0,0)$? If so, guess one.

> [!check]- Answer & Why
>
> 1. The square lands on a flat sliver along the line through $(1,2)$, because both columns point along that line. This matches the determinant $1\cdot4-2\cdot2=0$ (area scale factor 0).
> 2. Yes. The input $(-2,1)$ works, because $-2\cdot(1,2)+1\cdot(2,4)=(0,0)$. Parallel columns let one cancel the other. If you didn't find it, don't worry; the next section computes it.

### Intuition to Formalism (Concreteness Fading)

**Concrete: probe the machine.** Feed $A$ several inputs $v=(x,y)$. The output is $Av=(x+2y,\;2x+4y)$.

| Input $v$ | Output $Av$ | Comment |
| --- | --- | --- |
| $(1,0)$ | $(1,2)$ | column 1 |
| $(0,1)$ | $(2,4)$ | column 2 |
| $(1,1)$ | $(3,6)$ | on the line through $(1,2)$ |
| $(-2,1)$ | $(0,0)$ | killed |
| $(4,-2)$ | $(0,0)$ | killed (twice the previous input) |

Every output is a multiple of $(1,2)$. The killed inputs are all multiples of $(-2,1)$.

**Representational: the picture.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 230" width="440" role="img" aria-label="(svg_diagram) A sends the input plane onto one line; one input line lands on the origin">  
<title>(svg_diagram) Left: input plane with the null line. Right: output plane with the column-space line.</title>  
<g stroke="currentColor" stroke-opacity="0.4" stroke-width="1">  
<line x1="20" y1="110" x2="200" y2="110" /><line x1="110" y1="20" x2="110" y2="200" />  
<line x1="240" y1="110" x2="420" y2="110" /><line x1="330" y1="20" x2="330" y2="200" />  
</g>  
<line x1="30" y1="70" x2="190" y2="150" stroke="`#d9480f`" stroke-width="3" />  
<line x1="290" y1="190" x2="370" y2="30" stroke="`#1c7ed6`" stroke-width="3" />  
<line x1="205" y1="110" x2="235" y2="110" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="220" y="100">A</text>  
<text x="110" y="14">Input plane</text>  
<text x="330" y="14">Output plane</text>  
<text x="110" y="218" fill="`#d9480f`">Null space: line along (−2, 1)</text>  
<text x="330" y="218" fill="`#1c7ed6`">Column space: line along (1, 2)</text>  
</g>  
</svg>

Every point on the orange input line lands on the origin of the output plane. Every other input lands somewhere on the blue line, and nothing lands off it.

**Abstract: the definitions.** Let $A$ be an $m\times n$ matrix, so it takes inputs with $n$ components and gives outputs with $m$ components.

- **Null space** (*null* means zero): all inputs $v$ with $Av=\mathbf 0$. It lives in the *input* space and always contains $\mathbf 0$, since $A\mathbf 0=\mathbf 0$.
- **Column space**: all outputs $Av$. Since $Av=x_1(\text{col }1)+\dots+x_n(\text{col }n)$ (the product as a combination of columns), the column space is the **span of the columns of $A$**. It lives in the *output* space.
- **Rank**: the dimension of the column space, which is the number of independent columns, which is the number of pivots.
- **Nullity** (a helper word): the dimension of the null space, which is the number of free variables.

Because every column of $A$ either holds a pivot or is free, **rank + nullity = $n$**, the number of columns.

**The hand procedure:**

1. Row-reduce $A$ to echelon form and note which columns hold pivots.
2. *Null space:* give each free variable a name, solve for the pivot variables, and write $v$ as a combination of direction vectors.
3. *Column space:* take the columns of the **original** $A$ in the pivot positions.
4. *Rank:* count the pivots.

Step 3 says "original" because row operations mix rows. They keep the weights that cancel the columns to zero (the null space), but they change the columns themselves, so they change the column space. The next example shows this.

### Worked Example 1: the full procedure on $A$

$A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$.

**Step 1: reduce.** Apply $R_2\leftarrow R_2-2R_1$ to get $\begin{bmatrix}1&2\quad 0&0\end{bmatrix}$. Row 2 was twice row 1, so it carried no new information. The pivot is in column 1, so $y$ is free.

**Step 2: null space.** Row 1 says $x+2y=0$, so $x=-2y$. Then

$$
v=\begin{bmatrix}-2y\\y\end{bmatrix}=y\begin{bmatrix}-2\\1\end{bmatrix}.
$$

The null space is the line along $(-2,1)$, and the nullity is 1. Check: $A(-2,1)=(-2+2,\,-4+4)=(0,0)$ ✓.

**Step 3: column space.** The pivot is in column 1, so use column 1 of the *original* $A$, which is $(1,2)$. The column space is the line along $(1,2)$. The echelon form's column 1 is $(1,0)$, which is a *different* line and not the column space. Column 2 is $2\cdot(1,2)$, so it adds nothing.

**Step 4: rank.** One pivot gives rank 1. Check the count: rank 1 + nullity 1 = 2 columns ✓. A 2D plane was squashed onto a 1D line, so one dimension survived and one was lost.

### Worked Example 2: more columns than rows

$B=\begin{bmatrix}1&0&1\quad 0&1&1\end{bmatrix}$ takes 3-component inputs to 2-component outputs. It is already in echelon form, with pivots in columns 1 and 2, so $z$ is free.

- **Null space:** The rows say $x+z=0$ and $y+z=0$, so $x=-z$ and $y=-z$. Then $v=z\,(-1,-1,1)$. Check: $B(-1,-1,1)=(-1+0+1,\;0-1+1)=(0,0)$ ✓. This is a line in 3D, so the nullity is 1.
- **Column space:** The pivot columns of $B$ are $(1,0)$ and $(0,1)$, and they span the whole plane. The rank is 2.
- **Count:** $2+1=3$ columns ✓.

The output space is only 2D, so the rank can never exceed 2 here, no matter how many columns there are.

### Faded Example: you finish it

$C=\begin{bmatrix}1&2&3\quad 0&1&1\quad 1&3&4\end{bmatrix}$. Row 3 equals row 1 plus row 2.

> [!question] Step 1: reduce  
> Row-reduce $C$. How many pivots do you expect, and which variable is free?

> [!check]- Answer & Why  
> $R_3\leftarrow R_3-R_1$ gives $(0,1,1)$, and then $R_3\leftarrow R_3-R_2$ gives $(0,0,0)$. The echelon form is $\begin{bmatrix}1&2&3\quad 0&1&1\quad 0&0&0\end{bmatrix}$. There are 2 pivots (columns 1 and 2), and $z$ is free. The zero row appears because row 3 was built from rows 1 and 2.

> [!question] Step 2: null space  
> Write the null space as $z$ times a direction vector.

> [!check]- Answer & Why  
> From row 2, $y=-z$. From row 1, $x=-2y-3z=2z-3z=-z$. So $v=z\,(-1,-1,1)$. Check: row 1 gives $-1-2+3=0$, row 2 gives $0-1+1=0$, and row 3 gives $-1-3+4=0$ ✓.

> [!question] Step 3: column space and rank  
> Which columns of $C$ span the column space? What is the rank? Then read the null vector as a recipe: what does $(-1,-1,1)$ say about the columns?

> [!check]- Answer & Why  
> The pivots are in columns 1 and 2, so the column space is the plane spanned by $(1,0,1)$ and $(2,1,3)$, and the rank is 2. The null vector says $-\text{col}_1-\text{col}_2+\text{col}_3=\mathbf 0$. Check: $(-1-2+3,\;0-1+1,\;-1-3+4)=(0,0,0)$ ✓. Column 3 is the sum of the first two, which is why it adds no new direction. Rank 2 + nullity 1 = 3 ✓.

### First-Principles Mechanism & Misconceptions

**Why a null vector is a recipe.** $Av=x_1\text{col}_1+\dots+x_n\text{col}_n$, so $Av=\mathbf 0$ means the entries of $v$ are weights that combine the columns into the zero vector. This is the zero-combination test from the independence unit. The null space is the complete list of zero-making recipes. If it holds only $\mathbf 0$, the columns are independent. If it holds anything else, some column is redundant. That is why the free columns are exactly the ones that add no new direction, and why rank counts pivots.

**Why the null space is a line or plane through the origin.** If $Au=\mathbf 0$ and $Aw=\mathbf 0$, then $A(u+w)=Au+Aw=\mathbf 0$ and $A(cu)=c\,Au=\mathbf 0$ by linearity. Sums and multiples of killed inputs are killed too.

**Boundary:** the rank is at most the number of rows and at most the number of columns.

**Misconception: "A matrix that isn't all zeros sends only the zero vector to zero."**

> [!question] Predict  
> $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$ is clearly not the zero matrix. Does it send any *nonzero* vector to zero? Say yes or no before opening.

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** Yes. $A(-2,1)=(0,0)$ and $A(4,-2)=(0,0)$, as computed above. **Repair:** "Not all zeros" only guarantees that *some* input survives (at least one column is nonzero). Killing *only* the zero vector is a much stronger demand: it needs every column to bring a new direction. At the other extreme, the zero matrix kills every input, so its null space is the entire input space and its rank is 0.

**A second trap: inputs versus outputs.** The null space lives among inputs and the column space among outputs. For $A$, the vector $(1,2)$ is *in* the column space because $A(1,0)=(1,2)$. It is *not* in the null space, because $A(1,2)=(5,10)\ne\mathbf 0$.

### Contrasting Cases

| Matrix | What it does | Null space | Column space | Rank |
| --- | --- | --- | --- | --- |
| $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$ | squashes the plane onto a slanted line | line along $(-2,1)$ | line along $(1,2)$ | 1 |
| $P=\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ (projection onto the $x$-axis) | drops each point straight down onto the $x$-axis | the $y$-axis, along $(0,1)$ | the $x$-axis, along $(1,0)$ | 1 |
| $S=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ (shear) | slides the grid sideways without collapsing it | only $\mathbf 0$ | the whole plane | 2 |
| $B=\begin{bmatrix}1&0&1\quad 0&1&1\end{bmatrix}$ | 3D inputs to a 2D output plane | line along $(-1,-1,1)$ | the whole plane | 2 |
| *Non-example:* the vector $(1,2)$ as a null vector of $A$ | confuses an output with an input | not in the null space, since $A(1,2)=(5,10)$ | — | — |

**What to notice.**

- $A$ and $P$ both have rank 1, but they lose different directions. $P$ kills the perpendicular direction, while $A$ kills a slanted one.
- $S$ has det $1\cdot1-1\cdot0=1\neq0$ and keeps everything, so its null space is only $\mathbf 0$.
- $B$ has rank 2, the most its 2D output space allows, even though it has 3 columns.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A matrix $M$ has columns $c_1,c_2,c_3$, and $(2,-1,1)$ is in its null space. Write the equation among the columns that this says. Then say whether the columns are independent.

> [!check]- Answer & Why  
> $Mv=2c_1-c_2+c_3=\mathbf 0$, since the entries of $v$ are the weights in a combination of the columns. The weights are not all zero, so the columns are **dependent**. Any column with a nonzero weight can be written using the others.

> [!question] 2. Discrimination  
> A student row-reduces $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$ to $\begin{bmatrix}1&2\quad 0&0\end{bmatrix}$ and says the column space is the line along $(1,0)$. What is wrong, and what is the correct column space?

> [!check]- Answer & Why  
> Row operations change the columns, so the echelon form's columns are not the outputs of $A$. They keep only the *pivot positions*. Take the pivot column from the original $A$. The column space is the line along $(1,2)$, because $A(1,0)=(1,2)$ is an actual output.

> [!question] 3. Novel transfer  
> Find the null space, column space, and rank of $D=\begin{bmatrix}1&2&0\quad 2&4&1\end{bmatrix}$.

> [!check]- Answer & Why  
> $R_2\leftarrow R_2-2R_1$ gives $\begin{bmatrix}1&2&0\quad 0&0&1\end{bmatrix}$. The pivots are in columns 1 and 3, so $y$ is free. The rows say $z=0$ and $x=-2y$, so the null space is the line $y\,(-2,1,0)$. Check: $D(-2,1,0)=(-2+2+0,\,-4+4+0)=(0,0)$ ✓. The pivot columns of the original $D$ are $(1,2)$ and $(0,1)$. They are independent, so they span the whole plane. The rank is 2, and $2+1=3$ columns ✓.

> [!question] 4. Spiral link (determinant, span, independence)  
> $E=\begin{bmatrix}3&1\quad 6&2\end{bmatrix}$. Use the determinant to predict whether $E$ has a nonzero null vector and what its rank is. Then compute the null space and column space to confirm.

> [!check]- Answer & Why  
> $\det E=3\cdot2-1\cdot6=0$, so the plane collapses and the rank must be below 2. $E$ is not the zero matrix, so the rank is 1. Computing: $R_2\leftarrow R_2-2R_1$ gives $\begin{bmatrix}3&1\quad 0&0\end{bmatrix}$, so $y$ is free and $3x+y=0$, giving $v=y(-\tfrac13,1)$, or equivalently multiples of $(1,-3)$. Check: $E(1,-3)=(3-3,\,6-6)=(0,0)$ ✓. The pivot is in column 1, so the column space is the span of $(3,6)$, the line along $(1,2)$. Column 1 is $3\times$ column 2, which is the dependence that the null vector records.

### Retention Anchors

- **Null space:** all inputs with $Av=\mathbf 0$. It is a line or plane through the origin in the input space.
- **Column space:** all outputs $Av$, which is the span of the columns of $A$.
- **Rank** is the dimension of the column space, which equals the number of pivots. **Nullity** is the dimension of the null space, which equals the number of free variables.
- **Count:** rank + nullity = number of columns.
- **Causal edge:** a null vector holds the weights that make the columns cancel to $\mathbf 0$, so a nonzero null space means dependent columns.
- **Causal edge:** row operations keep the null space but change the column space, so read the column space from the *original* pivot columns.
- **Refuted:** "a nonzero matrix sends only $\mathbf 0$ to zero." For example, $A(-2,1)=\mathbf 0$ even though $A\ne 0$.
- **Refuted:** "(1,2) is a null vector of $A$." Inputs and outputs live in different places, and $A(1,2)=(5,10)$.
