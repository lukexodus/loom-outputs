## Matrix-Vector Multiplication

### Advance Organizer

**Where you are.** This is the second unit of Chapter 3. In the last unit you met *linear transformations*: rules that move every vector in the plane while keeping the origin fixed and the grid lines straight and evenly spaced. Three earlier skills are needed here:

- **Linear transformation (ch03.it01):** a linear rule $T$ satisfies $T(x\mathbf{u} + y\mathbf{w}) = xT(\mathbf{u}) + yT(\mathbf{w})$.
- **Subscripts and summation (ch00.it10):** a name like $a_{12}$ says *which* number it is by its row and column position.
- **Component formula (ch01.it06):** $\mathbf{p}\cdot\mathbf{q} = p_1q_1 + p_2q_2$.

**The problem this unit solves.** A transformation moves infinitely many vectors, so how could you describe it with a short list of numbers? And once you have that list, how do you find where a particular vector lands? The answer has two parts. Two arrows are enough to describe the whole motion. Those arrows are stored in a table of numbers called a **matrix**, and a short recipe computes the landing place of any vector.

**Three vocabulary items.**

- A **matrix** is a rectangular table of numbers. Here it has 2 rows (horizontal lines of numbers) and 2 columns (vertical lines of numbers), so we call it a *2×2 matrix*.
- We write vectors as columns, with the two components stacked vertically.
- $A\mathbf{v}$ is read "$A$ applied to $\mathbf{v}$". The matrix goes on the left and the vector on the right.

> [!question] Entry Prediction  
> A linear transformation $T$ sends the standard unit vector $\mathbf{e}_1 = \begin{bmatrix}1\quad 0\end{bmatrix}$ to $\begin{bmatrix}2\quad 1\end{bmatrix}$ and sends $\mathbf{e}_2 = \begin{bmatrix}0\quad 1\end{bmatrix}$ to $\begin{bmatrix}-1\quad 3\end{bmatrix}$. You are told nothing else about $T$. Predict where $T$ sends $\mathbf{v} = \begin{bmatrix}2\quad 1\end{bmatrix}$, and say what fact about $T$ you are relying on.
>
> > [!check]- Answer & Why  
> > $T(\mathbf{v}) = \begin{bmatrix}3\quad 5\end{bmatrix}$. First write $\mathbf{v}$ as a combination of the basis: $\mathbf{v} = 2\mathbf{e}_1 + 1\mathbf{e}_2$. Linearity says a combination goes to the same combination of the landing places: $T(\mathbf{v}) = 2\begin{bmatrix}2\quad 1\end{bmatrix} + 1\begin{bmatrix}-1\quad 3\end{bmatrix} = \begin{bmatrix}4-1\quad 2+3\end{bmatrix} = \begin{bmatrix}3\quad 5\end{bmatrix}$. The two landing places were all the information needed. Linearity is what makes that true.

### Concrete-to-Abstract Model

**Step 1: a grounded case.** The picture below follows the prediction above. The grey arrows are the original basis. The blue and orange arrows show where $\mathbf{e}_1$ and $\mathbf{e}_2$ land. The green arrow is where $\mathbf{v}$ lands, built tip-to-tail from $2$ copies of the blue arrow and $1$ copy of the orange arrow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 250" role="img" aria-label="(svg_diagram) Basis vectors landing at the columns of A, and Av built tip-to-tail">  
<title>(svg_diagram) Landing places of e1 and e2, and Av built tip-to-tail</title>  
<line x1="20" y1="210" x2="240" y2="210" stroke="`#888888`" stroke-width="1" />  
<line x1="60" y1="235" x2="60" y2="20" stroke="`#888888`" stroke-width="1" />  
<line x1="60" y1="210" x2="90" y2="210" stroke="`#888888`" stroke-width="2.5" marker-end="url(#mg)" />  
<line x1="60" y1="210" x2="60" y2="180" stroke="`#888888`" stroke-width="2.5" marker-end="url(#mg)" />  
<text x="84" y="224" font-size="10" fill="`#888888`">e₁</text>  
<text x="44" y="186" font-size="10" fill="`#888888`">e₂</text>  
<line x1="60" y1="210" x2="120" y2="180" stroke="`#2b6cb0`" stroke-width="2.5" marker-end="url(#mb)" />  
<text x="124" y="192" font-size="10" fill="`#2b6cb0`">Ae₁ = (2, 1)</text>  
<line x1="60" y1="210" x2="30" y2="120" stroke="`#dd6b20`" stroke-width="2.5" marker-end="url(#mo)" />  
<text x="2" y="112" font-size="10" fill="`#dd6b20`">Ae₂ = (−1, 3)</text>  
<line x1="60" y1="210" x2="180" y2="150" stroke="`#2b6cb0`" stroke-width="1.5" stroke-dasharray="4 3" />  
<text x="186" y="152" font-size="10" fill="`#2b6cb0`">2·Ae₁</text>  
<line x1="180" y1="150" x2="150" y2="60" stroke="`#dd6b20`" stroke-width="1.5" stroke-dasharray="4 3" />  
<text x="174" y="108" font-size="10" fill="`#dd6b20`">+1·Ae₂</text>  
<line x1="60" y1="210" x2="150" y2="60" stroke="`#2f855a`" stroke-width="3" marker-end="url(#mv)" />  
<text x="156" y="56" font-size="11" fill="`#2f855a`">Av = (3, 5)</text>  
</svg>

**Step 2: the structural idea.** Write the two landing arrows side by side, each as a column. We call the result the matrix $A$:

$$
A = \begin{bmatrix} 2 & -1 \\ 1 & 3 \end{bmatrix}
$$

Its **first column** is where $\mathbf{e}_1$ lands. Its **second column** is where $\mathbf{e}_2$ lands. This is the first new idea of the unit: *the columns of a matrix are the landing places of the basis vectors.*

**Step 3: the invariant, in symbols.** Let $A = \begin{bmatrix} a & b \quad  c & d \end{bmatrix}$, so $\mathbf{e}_1 \mapsto \begin{bmatrix}a\quad c\end{bmatrix}$ and $\mathbf{e}_2 \mapsto \begin{bmatrix}b\quad d\end{bmatrix}$. Any vector can be written $\mathbf{v} = x\mathbf{e}_1 + y\mathbf{e}_2$, where $x$ and $y$ are its components. Linearity then gives

$$
A\mathbf{v} = x\begin{bmatrix}a\\c\end{bmatrix} + y\begin{bmatrix}b\\d\end{bmatrix}.
$$

This is the second idea: *the product $A\mathbf{v}$ is a linear combination of the columns of $A$, with the components of $\mathbf{v}$ as the weights.*

Now combine the two scaled columns into one vector, one component at a time:

$$
A\mathbf{v} = \begin{bmatrix} ax + by \\ cx + dy \end{bmatrix}.
$$

Look at the top entry, $ax + by$. By the component formula it equals $\begin{bmatrix}a\quad b\end{bmatrix}\cdot\begin{bmatrix}x\quad y\end{bmatrix}$, which is the dot product of the matrix's first *row* with $\mathbf{v}$. The bottom entry is the second row dotted with $\mathbf{v}$. This is the third idea, the **row-dot-column shortcut**. Each output component is a row of $A$ dotted with $\mathbf{v}$ (the vector $\mathbf{v}$ is itself a column).

```mermaid
flowchart TD
  L["Linearity: v = x·e1 + y·e2 goes to x·(landing of e1) + y·(landing of e2)"]
  C["Columns of A = landing places of e1 and e2"]
  W["Way 1: Av = x·(column 1) + y·(column 2)"]
  R["Way 2: component i of Av = (row i of A) · v"]
  S["Same numbers ax+by and cx+dy, grouped differently"]
  L --> C
  C --> W
  W -->|"collect components of the combination"| R
  W --> S
  R --> S
```

**Why the two ways agree.** Both ways compute the same four products, $ax$, $cx$, $by$ and $dy$. Way 1 groups them by *column* (the $x$-terms together, then the $y$-terms) and adds the two column vectors. Way 2 groups them by *row*, so each output component is finished in one dot product. Only the grouping differs, so the totals match.

|  | Way 1: combination of columns | Way 2: row-dot-column |
| --- | --- | --- |
| What you read | Columns of $A$ | Rows of $A$ |
| What it tells you | *Why* the answer is right (the landing places) | A fast way to get each component |
| Output built | Whole vector at once | One component at a time |

### Worked -> Faded Practice + Misconception Repair

**Worked example.** Compute $A\mathbf{v}$ for $A = \begin{bmatrix} 3 & 1 \quad  -1 & 2 \end{bmatrix}$ and $\mathbf{v} = \begin{bmatrix} 2 \quad  -1 \end{bmatrix}$, both ways.

*Way 1 (columns).*

1. Read the columns: column 1 is $\begin{bmatrix}3\quad -1\end{bmatrix}$, so $\mathbf{e}_1$ lands there. Column 2 is $\begin{bmatrix}1\quad 2\end{bmatrix}$, so $\mathbf{e}_2$ lands there.
2. The components of $\mathbf{v}$ are the weights: $x = 2$, $y = -1$.
3. Combine: $2\begin{bmatrix}3\quad -1\end{bmatrix} + (-1)\begin{bmatrix}1\quad 2\end{bmatrix} = \begin{bmatrix}6\quad -2\end{bmatrix} + \begin{bmatrix}-1\quad -2\end{bmatrix} = \begin{bmatrix}5\quad -4\end{bmatrix}$.

*Way 2 (rows).*

1. Top: row 1 is $(3, 1)$, and $(3,1)\cdot(2,-1) = 6 + (-1) = 5$.
2. Bottom: row 2 is $(-1, 2)$, and $(-1,2)\cdot(2,-1) = -2 + (-2) = -4$.
3. Result: $\begin{bmatrix}5\quad -4\end{bmatrix}$.

The two answers agree. That is the self-check: if they ever differ, one of the arithmetic steps has a sign slip.

**Faded step.** The first way is set up for you. Finish it, then do the second way as a check.

> [!question] Compute $A\mathbf{v}$ for $A = \begin{bmatrix} 2 & 5 \quad  -1 & 3 \end{bmatrix}$ and $\mathbf{v} = \begin{bmatrix} 4 \quad  -2 \end{bmatrix}$.  
> Way 1 is started: $4\begin{bmatrix}2\quad -1\end{bmatrix} + (-2)\,\underline{\hspace{1.5cm}}$. Fill in the blank, finish the sum, then confirm with row-dot-column.
>
> > [!check]- Answer & Why  
> > The blank is the **second column**, $\begin{bmatrix}5\quad 3\end{bmatrix}$, because the weight $-2$ is $\mathbf{v}$'s second component and multiplies where $\mathbf{e}_2$ lands.
> >
> > Way 1: $\begin{bmatrix}8\quad -4\end{bmatrix} + \begin{bmatrix}-10\quad -6\end{bmatrix} = \begin{bmatrix}-2\quad -10\end{bmatrix}$.
> >
> > Way 2: $(2,5)\cdot(4,-2) = 8 - 10 = -2$ and $(-1,3)\cdot(4,-2) = -4 - 6 = -10$. Both ways give $\begin{bmatrix}-2\quad -10\end{bmatrix}$.

**Misconception repair.** A tempting belief is: *"The rows of a matrix show where the basis vectors land."* It is tempting because the shortcut makes you read across rows, so rows feel like the main objects.

> [!question] A classmate says that for $A = \begin{bmatrix} 2 & -1 \quad  1 & 3 \end{bmatrix}$, the first row $(2,-1)$ is where $\mathbf{e}_1$ lands. Find a decisive test, and explain what the rows actually do.
>
> > [!check]- Answer & Why  
> > **Test.** Compute $A\mathbf{e}_1$ with the shortcut: $(2,-1)\cdot(1,0) = 2$ and $(1,3)\cdot(1,0) = 1$. So $A\mathbf{e}_1 = \begin{bmatrix}2\quad 1\end{bmatrix}$. This is the first *column*, not the first row $(2,-1)$. In the Concrete-to-Abstract picture, the blue arrow ends at $(2,1)$.
> >
> > **What rows do.** Dotting a row with $\mathbf{e}_1 = (1,0)$ picks out that row's *first entry*, and dotting with $\mathbf{e}_2$ picks out its second. So the first entries of the rows, stacked, form the first column. Each row builds *one component of the output* for every input. It does not give one landing arrow.

### Exit Check (Production & Transfer)

> [!question] A linear transformation sends $\mathbf{e}_1$ to $\begin{bmatrix}1\quad -2\end{bmatrix}$ and $\mathbf{e}_2$ to $\begin{bmatrix}3\quad 1\end{bmatrix}$.
>
> **(a)** Write its matrix $A$, then compute $A\mathbf{v}$ for $\mathbf{v} = \begin{bmatrix}-2\quad 3\end{bmatrix}$ both ways.
>
> **(b)** In one or two sentences, explain *why* the column method and the row-dot-column method must always agree.
>
> **(c)** Another matrix has columns $\begin{bmatrix}1\quad 2\end{bmatrix}$ and $\begin{bmatrix}2\quad 4\end{bmatrix}$. Using the idea that $A\mathbf{v}$ is a combination of the columns, describe the set of all possible outputs $A\mathbf{v}$.
>
> > [!check]- Answer & Why  
> > **(a)** The landing places become the columns, so $A = \begin{bmatrix}1 & 3\quad -2 & 1\end{bmatrix}$.  
> > Columns: $-2\begin{bmatrix}1\quad -2\end{bmatrix} + 3\begin{bmatrix}3\quad 1\end{bmatrix} = \begin{bmatrix}-2\quad 4\end{bmatrix} + \begin{bmatrix}9\quad 3\end{bmatrix} = \begin{bmatrix}7\quad 7\end{bmatrix}$.  
> > Rows: $(1,3)\cdot(-2,3) = -2 + 9 = 7$ and $(-2,1)\cdot(-2,3) = 4 + 3 = 7$. Both give $\begin{bmatrix}7\quad 7\end{bmatrix}$.
> >
> > **(b)** Both methods add up the same four products ($ax$, $by$, $cx$, $dy$). The column method groups them by which component of $\mathbf{v}$ they use, and the row method groups them by which output component they feed. Regrouping a sum does not change it.
> >
> > **(c)** $A\mathbf{v} = x\begin{bmatrix}1\quad 2\end{bmatrix} + y\begin{bmatrix}2\quad 4\end{bmatrix} = (x + 2y)\begin{bmatrix}1\quad 2\end{bmatrix}$, because the second column is $2$ times the first. Every output is a multiple of $\begin{bmatrix}1\quad 2\end{bmatrix}$, so the outputs fill only the line through the origin in that direction. This is the *span* of the columns, and here it is a line, not the whole plane, since the columns are linearly dependent.

### Retention Anchors

**Core primitives**

- The columns of a 2×2 matrix are the landing places of $\mathbf{e}_1$ (column 1) and $\mathbf{e}_2$ (column 2).
- $A\mathbf{v} = x\,(\text{column 1}) + y\,(\text{column 2})$, where $x$ and $y$ are the components of $\mathbf{v}$.
- Row-dot-column shortcut: component $i$ of $A\mathbf{v}$ is (row $i$ of $A$) $\cdot\ \mathbf{v}$. For the $2\times2$ matrix above this gives $\begin{bmatrix}ax+by\quad cx+dy\end{bmatrix}$.

**Causal edges**

- Linearity (fixed origin, evenly spaced grid) means the landing places of two basis vectors determine the landing place of every vector. That is why two columns are enough.
- Both methods sum the same four products, grouped differently, so they must agree. If they disagree, look for an arithmetic slip.
- Rows produce output *components*. They do not produce landing arrows. Dotting a row with $\mathbf{e}_1$ returns that row's first entry, and these entries make up column 1.

**Boundary conditions**

- The column recipe depends on the transformation being linear. A rule that moves the origin or bends grid lines has no such matrix.
- Order matters in how we write it: the matrix sits on the left and the vector on the right ($A\mathbf{v}$).
- In this unit we stay in the plane, with two columns and two-component vectors. The outputs $A\mathbf{v}$ always lie in the span of the columns. That span may be the whole plane or only a line, as in Exit Check (c).
