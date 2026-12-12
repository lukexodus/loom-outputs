## Products of Compatible Shapes

### Advance Organizer

**Goal.** Given two matrices, you will be able to:

1. say whether their product exists,
2. predict its shape before calculating,
3. compute any single entry without computing the rest.

**Three words used throughout**

| Term | Meaning |
| --- | --- |
| **Entry** | One number inside a matrix |
| **Shape** $m \times n$ | $m$ rows (across) by $n$ columns (down), always in that order |
| **Undefined** | The expression has no value, so there is nothing to calculate |

**Refreshers**

- **Multiplication as composition:** $AB$ means "do $B$ first, then $A$", and the columns of $AB$ are $A$ applied to the columns of $B$.
- **Matrix sums:** addition works entry by entry on two matrices of the same shape.
- **Summation:** $\sum_{k=1}^{3} x_k$ means $x_1 + x_2 + x_3$.

**When this procedure applies.** Use it whenever two matrices are written side by side, as in $AB$.

### Entry Prediction

> [!question] Entry Prediction  
> These two matrices have the same shape, $2 \times 3$:
>
> $$
> A=\begin{bmatrix}1&2&0\\-1&3&4\end{bmatrix} \qquad M=\begin{bmatrix}2&1&1\\0&5&2\end{bmatrix}
> $$
>
> Can you compute the product $AM$? Decide, and give a reason in terms of "do $M$ first, then $A$".

> [!check]- Answer & Why  
> **No. $AM$ is undefined.**
>
> $M$ has 2 rows, so each of its outputs has 2 components. $A$ has 3 columns, so it needs an input with 3 components, one number to scale each column. The output of $M$ cannot be fed into $A$.
>
> [Inference] A tempting answer is "yes, multiply matching entries", because addition works that way. A product of matrices means one motion followed by another, and matching entries does not carry that out.

### Conceptual Why + Worked Example

#### Why the shapes must fit

An $m \times n$ matrix takes in a vector with $n$ components and gives out a vector with $m$ components.

So let $A$ be $m \times n$ and $B$ be $n \times p$. In $AB$, matrix $B$ acts first.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 180" role="img" aria-label="Shape flow through B then A (svg_diagram)">  
<title>Shape flow through B then A (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="180" fill="`#ffffff`" />  
<text x="360" y="22" text-anchor="middle" font-size="15" fill="`#000000`">Shape flow through B, then A (svg_diagram)</text>  
<g fill="`#f3f3f3`" stroke="`#555555`">  
<rect x="10" y="55" width="120" height="50" rx="20" />  
<rect x="290" y="55" width="140" height="50" rx="20" />  
<rect x="590" y="55" width="120" height="50" rx="20" />  
</g>  
<rect x="160" y="50" width="100" height="60" fill="`#9fc5e8`" stroke="`#222222`" />  
<rect x="460" y="50" width="100" height="60" fill="`#ffd966`" stroke="`#222222`" />  
<g stroke="`#222222`" stroke-width="2">  
<line x1="130" y1="80" x2="154" y2="80" />  
<line x1="260" y1="80" x2="284" y2="80" />  
<line x1="430" y1="80" x2="454" y2="80" />  
<line x1="560" y1="80" x2="584" y2="80" />  
</g>  
<g fill="`#222222`">  
<polygon points="160,80 150,75 150,85" />  
<polygon points="290,80 280,75 280,85" />  
<polygon points="460,80 450,75 450,85" />  
<polygon points="590,80 580,75 580,85" />  
</g>  
<g text-anchor="middle" font-size="14" fill="`#000000`">  
<text x="70" y="85">p numbers</text>  
<text x="210" y="76">B</text>  
<text x="210" y="96">n × p</text>  
<text x="360" y="85">n numbers</text>  
<text x="510" y="76">A</text>  
<text x="510" y="96">m × n</text>  
<text x="650" y="85">m numbers</text>  
<text x="360" y="158">Whole trip AB: p numbers in, m numbers out, so AB is m × p</text>  
</g>  
<path d="M160 122 L160 132 L560 132 L560 122" fill="none" stroke="`#222222`" />  
</svg>

This gives **shape compatibility**. Write the two shapes next to each other:

$$
(m \times \underbrace{n)\,(n}_{\text{must match}} \times p) \;\longrightarrow\; m \times p
$$

- The **inner numbers** (columns of the left, rows of the right) must be equal.
- The **outer numbers** give the shape of the answer.

#### Why rows meet columns

You already know two facts:

1. Column $j$ of $AB$ is $A$ applied to column $j$ of $B$.
2. When $A$ is applied to a vector, component $i$ of the result is (row $i$ of $A$) · (that vector).

Put them together and you get the **row-by-column rule**:

$$
\text{entry in row } i, \text{ column } j \text{ of } AB = (\text{row } i \text{ of } A)\cdot(\text{column } j \text{ of } B)
$$

The row comes from the **left** matrix and the column from the **right** matrix. Their lengths are both $n$, which is the inner-number condition again.

#### Worked Example

Compute $AB$ for

$$
A=\begin{bmatrix}1&2&0\\-1&3&4\end{bmatrix} \qquad B=\begin{bmatrix}2&1\\0&-2\\5&3\end{bmatrix}
$$

**Step 1: check the shapes.** $(2 \times 3)(3 \times 2)$. The inner numbers are $3$ and $3$, so the product exists.  
*Why first:* if they differ, any later arithmetic is meaningless.

**Step 2: draw the empty answer.** The outer numbers give $2 \times 2$.  
*Why:* you now know there are exactly four entries to find.

**Step 3: fill each position with one row and one column.** The position tells you which to use.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 450 230" role="img" aria-label="Row 2 of A meets column 1 of B (svg_diagram)">  
<title>Row 2 of A meets column 1 of B (svg_diagram)</title>  
<rect x="0" y="0" width="450" height="230" fill="`#ffffff`" />  
<text x="225" y="24" text-anchor="middle" font-size="14" fill="`#000000`">Row 2 of A meets column 1 of B (svg_diagram)</text>  
<rect x="20" y="110" width="120" height="40" fill="`#ffd966`" />  
<rect x="190" y="50" width="40" height="120" fill="`#9fc5e8`" />  
<rect x="340" y="110" width="40" height="40" fill="`#b6d7a8`" />  
<g fill="none" stroke="`#333333`">  
<path d="M20 70H140V150H20Z M20 110H140 M60 70V150 M100 70V150" />  
<path d="M190 50H270V170H190Z M190 90H270 M190 130H270 M230 50V170" />  
<path d="M340 70H420V150H340Z M340 110H420 M380 70V150" />  
</g>  
<g text-anchor="middle" font-size="15" fill="`#000000`">  
<text x="40" y="95">1</text><text x="80" y="95">2</text><text x="120" y="95">0</text>  
<text x="40" y="135">−1</text><text x="80" y="135">3</text><text x="120" y="135">4</text>  
<text x="210" y="75">2</text><text x="250" y="75">1</text>  
<text x="210" y="115">0</text><text x="250" y="115">−2</text>  
<text x="210" y="155">5</text><text x="250" y="155">3</text>  
<text x="360" y="95">2</text><text x="400" y="95">−3</text>  
<text x="360" y="135">18</text><text x="400" y="135">5</text>  
<text x="165" y="115">×</text><text x="305" y="115">=</text>  
<text x="80" y="190">A: 2 × 3</text><text x="230" y="190">B: 3 × 2</text><text x="380" y="190">AB: 2 × 2</text>  
<text x="225" y="218">(−1)(2) + (3)(0) + (4)(5) = 18</text>  
</g>  
</svg>

| Position | Row of $A$ | Column of $B$ | Calculation | Entry |
| --- | --- | --- | --- | --- |
| $(1,1)$ | $(1,2,0)$ | $(2,0,5)$ | $2+0+0$ | $2$ |
| $(1,2)$ | $(1,2,0)$ | $(1,-2,3)$ | $1-4+0$ | $-3$ |
| $(2,1)$ | $(-1,3,4)$ | $(2,0,5)$ | $-2+0+20$ | $18$ |
| $(2,2)$ | $(-1,3,4)$ | $(1,-2,3)$ | $-1-6+12$ | $5$ |

$$
AB=\begin{bmatrix}2&-3\\18&5\end{bmatrix}
$$

**Step 4: self-check one column another way.** Column 1 of $AB$ should be a combination of the columns of $A$, weighted by $(2,0,5)$:

$$
2\begin{bmatrix}1\\-1\end{bmatrix}+0\begin{bmatrix}2\\3\end{bmatrix}+5\begin{bmatrix}0\\4\end{bmatrix}=\begin{bmatrix}2\\18\end{bmatrix}
$$

It matches.

#### The entry formula with Σ

Write $a_{ik}$ for the entry of $A$ in row $i$, column $k$, and $(AB)_{ij}$ for the entry of $AB$ in row $i$, column $j$. For $A$ of shape $m \times n$ and $B$ of shape $n \times p$:

$$
(AB)_{ij}=\sum_{k=1}^{n} a_{ik}\,b_{kj}
$$

| Symbol | Job | Range |
| --- | --- | --- |
| $i$ | Picks the row of $A$; stays fixed during the sum | $1$ to $m$ |
| $j$ | Picks the column of $B$; stays fixed during the sum | $1$ to $p$ |
| $k$ | Walks along the row and down the column together | $1$ to $n$ |

For the highlighted entry:

$$
(AB)_{21}=\sum_{k=1}^{3}a_{2k}b_{k1}=a_{21}b_{11}+a_{22}b_{21}+a_{23}b_{31}=18
$$

This is the component formula for the dot product that you derived earlier, $u_1v_1+u_2v_2$, extended to $n$ components. Here $u$ is a row of $A$ and $v$ is a column of $B$.

#### Why not entry by entry?

Take the matrix that reflects the plane across the line $y=x$:

$$
R=\begin{bmatrix}0&1\\1&0\end{bmatrix}
$$

Reflecting twice returns every point to where it started, so $RR$ must be the identity matrix.

| Method | Result for $RR$ | What it claims |
| --- | --- | --- |
| Row-by-column | $\begin{bmatrix}1&0\quad 0&1\end{bmatrix}$ | Two reflections change nothing (correct) |
| Entry by entry | $\begin{bmatrix}0&1\quad 1&0\end{bmatrix}$ | Two reflections equal one reflection (false) |

This one counterexample is enough to rule out the entry-by-entry method.

### Faded Example

Compute $AB$ for

$$
A=\begin{bmatrix}2&-1\\0&3\\4&1\end{bmatrix} \qquad B=\begin{bmatrix}1&0&-2\\5&2&1\end{bmatrix}
$$

> [!question] Part 1: Shape  
> Fill the blanks: $A$ is ___ × ___, $B$ is ___ × ___. The inner numbers are ___ and ___, so $AB$ is ___ × ___. Each entry is a sum of ___ terms.

> [!check]- Answer & Why  
> $A$ is $3\times2$ and $B$ is $2\times3$. The inner numbers are $2$ and $2$, so $AB$ is $3\times3$. Each entry has **2 terms**.
>
> *Why:* the number of terms is the shared inner number, because a row of $A$ and a column of $B$ each hold 2 numbers. The outer numbers do not affect the length of the sum.

**Shown for you:** $(AB)_{11} = (2)(1)+(-1)(5) = -3$

> [!question] Part 2: Missing entries  
> First complete: $(AB)_{12} = (2)(\_\_) + (-1)(\_\_) = \_\_$
>
> Then find the three entries marked "?" with no template:
>
> $$
> AB=\begin{bmatrix}-3&(AB)_{12}&-5\\15&6&?\\?&2&?\end{bmatrix}
> $$

> [!check]- Answer & Why
>
> - $(AB)_{12}=(2)(0)+(-1)(2)=-2$, using row 1 of $A$ and column 2 of $B$.
> - $(AB)_{23}=(0)(-2)+(3)(1)=3$, using row 2 and column 3.
> - $(AB)_{31}=(4)(1)+(1)(5)=9$, using row 3 and column 1.
> - $(AB)_{33}=(4)(-2)+(1)(1)=-7$, using row 3 and column 3.
>
> $$
> AB=\begin{bmatrix}-3&-2&-5\\15&6&3\\9&2&-7\end{bmatrix}
> $$
>
> *Why this works:* the two subscripts of the answer are an address. The first names the row of the left matrix, and the second names the column of the right matrix.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Inner numbers differ | $AB$ is undefined | Stop and state the mismatch |
| Same shape, but not square (such as $2\times3$ twice) | Undefined, although addition would work | Apply the inner-number test, not the "same shape" test |
| Square, same size ($n\times n$ twice) | Defined, and the answer is $n\times n$ | Still use row-by-column |
| Right matrix is a single column ($n\times1$) | The answer is $m\times1$ | This is the familiar matrix-times-vector calculation |
| Asked for $(AB)_{ij}$ with $i>m$ or $j>p$ | That entry does not exist | Check the answer's shape first |

**Do not repair a mismatch.** Adding zeros, dropping a row, or swapping the written order changes the question into a different one.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem
>
> $$
> C=\begin{bmatrix}1&0&2&-1\\3&1&0&2\\-2&4&1&3\end{bmatrix} \qquad D=\begin{bmatrix}1&2\\0&-1\\4&3\\2&5\end{bmatrix}
> $$
>
> 1. What is the shape of $CD$?
> 2. Compute $(CD)_{32}$ and $(CD)_{21}$ only.
> 3. Does $(CD)_{42}$ exist?
> 4. Is $CC$ defined?

> [!check]- Answer & Why
>
> 1. $(3\times4)(4\times2)$ gives $3\times2$. The inner 4s match, and the outer numbers are 3 and 2.
> 2. Row 3 of $C$ with column 2 of $D$: $(-2)(2)+(4)(-1)+(1)(3)+(3)(5)=10$.  
>    Row 2 of $C$ with column 1 of $D$: $(3)(1)+(1)(0)+(0)(4)+(2)(2)=7$.
> 3. **No.** $CD$ has only 3 rows.
> 4. **No.** $(3\times4)(3\times4)$ has inner numbers $4$ and $3$. The output of the first motion has 3 components, but the second needs 4.

> [!question] Transfer: a very thin pair
>
> $$
> u=\begin{bmatrix}2\\-1\\3\end{bmatrix} \qquad w=\begin{bmatrix}1&4&-2\end{bmatrix}
> $$
>
> Here $u$ is $3\times1$ and $w$ is $1\times3$. Is $uw$ defined? If so, compute it. Then describe the span of its columns.

> [!check]- Answer & Why  
> $(3\times1)(1\times3)$ has matching inner 1s, so $uw$ is defined and is $3\times3$.
>
> Each row of $u$ holds one number, and so does each column of $w$. Every entry is therefore a one-term sum:
>
> $$
> uw=\begin{bmatrix}2&8&-4\\-1&-4&2\\3&12&-6\end{bmatrix}
> $$
>
> The columns are $1u$, $4u$ and $-2u$. Their span is the **line** through the origin in the direction of $u$.
>
> *Why:* $w$ acts first and turns a 3-component vector into a single number. Then $u$ scales itself by that number, so every output lies along $u$.

### Retention Anchors

**Decision triggers**

- You see $AB$: write both shapes before any arithmetic.
- You need one entry: take that row from the left and that column from the right.

**Invariants (always true when $AB$ is defined)**

- $(m\times n)(n\times p)$ gives $m\times p$.
- Each entry is a sum of exactly $n$ products.
- $(AB)_{ij}=\sum_{k=1}^{n}a_{ik}b_{kj}$, where the repeated index $k$ is the one that moves.

**Error traps**

| Trap | Correction |
| --- | --- |
| Multiplying matching entries | Rows of the left meet columns of the right |
| "Same shape, so I can multiply" | Only the inner numbers decide |
| Taking the row from the right matrix | Row from the left, column from the right |
| Reading $m\times n$ as columns by rows | Rows first, then columns |

**Coming next:** now that you can compute products, you will test which familiar algebra rules still hold for them.
