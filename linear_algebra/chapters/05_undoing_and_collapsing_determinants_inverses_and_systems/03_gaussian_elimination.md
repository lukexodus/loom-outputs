## Gaussian Elimination

### Advance Organizer

**Goal.** Take a system of equations, simplify it without changing its solutions, and write down *all* of those solutions.

**What you already have**

- **Two equations, two unknowns:** the elimination method combines equations to remove an unknown, and the result can be one solution, none, or infinitely many.
- **Row-by-column rule:** a row of coefficients (the numbers multiplying the unknowns) times a column of unknowns gives the left side of one equation, so each row of numbers can stand for one equation.

**When this procedure applies.** Use it on **linear** equations, where each unknown is only multiplied by a number and then added to the others. Terms such as $x^2$ or $xy$ are not allowed. It works for any number of equations and unknowns.

**Gaussian elimination** is the elimination method run in a fixed, organized order, so that it still works when there are many unknowns.

> [!question] Entry Prediction  
> You solve this system by subtracting 2 times the first equation from the second:
>
> $$
> x + y = 2
> $$
>
>
>
> $$
> 2x + 2y = 4
> $$
>
> The second equation becomes $0 = 0$. Does the system have no solution, one solution, or infinitely many? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Infinitely many.** The statement $0 = 0$ is true no matter what $x$ and $y$ are, so it rules nothing out. The only remaining condition is $x + y = 2$, which is a whole line of points. Choosing $y = t$ (any number) gives $x = 2 - t$.
>
> If you answered "no solution", watch for the difference between $0 = 0$ (always true) and something like $0 = 5$ (never true).

### Conceptual Why + Worked Example

#### Start concrete: the same steps, written two ways

An **augmented matrix** is a system written as a grid of numbers: one row per equation, one column per unknown, then a vertical bar and one extra column for the right-hand sides. The bar stands where the equals signs were.

| Step | As equations | As an augmented matrix |
| --- | --- | --- |
| Start | $x + y = 3$   $2x - y = 0$ | $\left[\begin{array}{rr:r} 1 & 1 & 3 \quad  2 & -1 & 0 \end{array}\right]$ |
| Subtract 2 × equation 1 from equation 2, to remove $x$ | $x + y = 3$   $-3y = -6$ | $\left[\begin{array}{rr:r} 1 & 1 & 3 \quad  0 & -3 & -6 \end{array}\right]$ |

The second row now says $-3y = -6$, so $y = 2$. Putting that into row 1 gives $x = 1$. Solving from the bottom row upward like this is called **back-substitution**.

#### See it: one line changes, the meeting point stays

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 340" width="100%" style="max-width:480px" role="img" aria-label="(svg_diagram) Row replacement keeps the intersection point">  
<title>(svg_diagram) A row replacement trades one line for another through the same solution point</title>  
<line x1="30" y1="300" x2="280" y2="300" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<line x1="60" y1="20" x2="60" y2="330" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<text x="270" y="316" font-size="13" fill="currentColor">x</text>  
<text x="44" y="30" font-size="13" fill="currentColor">y</text>  
<line x1="42" y1="102" x2="258" y2="318" stroke="`#2563eb`" stroke-width="2.5" />  
<line x1="48" y1="324" x2="192" y2="36" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 5" />  
<line x1="36" y1="180" x2="264" y2="180" stroke="`#16a34a`" stroke-width="2.5" />  
<circle cx="120" cy="180" r="5" fill="currentColor" />  
<text x="130" y="171" font-size="13" fill="currentColor">(1, 2)</text>  
<line x1="285" y1="60" x2="309" y2="60" stroke="`#2563eb`" stroke-width="2.5" />  
<text x="315" y="64" font-size="13" fill="currentColor">x + y = 3 (kept)</text>  
<line x1="285" y1="85" x2="309" y2="85" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 5" />  
<text x="315" y="89" font-size="13" fill="currentColor">2x − y = 0 (old)</text>  
<line x1="285" y1="110" x2="309" y2="110" stroke="`#16a34a`" stroke-width="2.5" />  
<text x="315" y="114" font-size="13" fill="currentColor">y = 2 (new)</text>  
</svg>

The dashed line is replaced by a flat one. The new line is different, but it passes through the same point where the old pair met. Elimination trades awkward lines for simple ones while keeping the shared points.

#### The three row operations, and why they are safe

A **row operation** is one of these three moves. Here $R_2$ means "row 2" and $\leftarrow$ means "is replaced by".

| Row operation | Example | How to undo it |
| --- | --- | --- |
| Swap two rows | $R_1 \leftrightarrow R_2$ | Swap them again |
| Multiply a row by a **nonzero** number | $R_2 \leftarrow 5R_2$ | $R_2 \leftarrow \tfrac{1}{5}R_2$ |
| Add a multiple of one row to a **different** row | $R_2 \leftarrow R_2 - 2R_1$ | $R_2 \leftarrow R_2 + 2R_1$ |

**Why the solutions stay exactly the same** takes two directions:

1. **No solution is lost.** Suppose some values make every old equation true. Reordering them, multiplying both sides by a number, or adding equal amounts to both sides keeps the equations true. So those values solve the new system.
2. **No false solution is gained.** Every operation can be undone by an operation of the same kind. Apply direction 1 to the undoing step: any solution of the new system also solves the old one.

Multiplying by $0$ is banned because it cannot be undone. It turns $x = 2$ into $0 = 0$, which suddenly allows every value of $x$.

#### Where to stop: echelon form, pivots, free variables

A matrix is in **echelon form** (a staircase shape) when:

- any row made entirely of zeros is at the bottom, and
- the first nonzero entry of each row is strictly to the right of the first nonzero entry in the row above.

That first nonzero entry in a row is a **pivot**. An unknown whose column contains a pivot is a **pivot variable**. An unknown whose column has no pivot is a **free variable**: it may take any value, and the pivot variables then adjust to match.

**The routine**

1. Find the leftmost column that has a nonzero entry among the rows you are still working on.
2. If needed, swap so that a nonzero entry is at the top of those rows. This is your pivot.
3. Subtract multiples of the pivot row to make every entry *below* the pivot zero.
4. Set that row aside and repeat on the rows underneath.

#### Worked example: three unknowns

$$
x + 2y + z = 4
$$

$$
2x + 4y + 3z = 11
$$

$$
3x + 6y + 4z = 15
$$

**Step 1. Write the augmented matrix.** The columns stand for $x$, $y$, $z$, then the right side.

$$
\left[\begin{array}{rrr|r} 1 & 2 & 1 & 4 \\ 2 & 4 & 3 & 11 \\ 3 & 6 & 4 & 15 \end{array}\right]
$$

**Step 2. Clear below the first pivot** (the $1$ at top left). The multipliers $2$ and $3$ are chosen to cancel the $2$ and $3$ underneath it.

$$
\xrightarrow{\substack{R_2 \leftarrow R_2 - 2R_1 \\ R_3 \leftarrow R_3 - 3R_1}} \left[\begin{array}{rrr|r} 1 & 2 & 1 & 4 \\ 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 3 \end{array}\right]
$$

**Step 3. Move to the next usable column.** The $y$ column has only zeros below row 1, so no pivot can go there. Skip to the $z$ column and clear below its pivot.

$$
\xrightarrow{R_3 \leftarrow R_3 - R_2} \left[\begin{array}{rrr|r} 1 & 2 & 1 & 4 \\ 0 & 0 & 1 & 3 \\ 0 & 0 & 0 & 0 \end{array}\right]
$$

**Step 4. Read the staircase.** Pivots are in the $x$ and $z$ columns, so $y$ is free. The zero row says $0 = 0$: the third equation added no new condition (it was equation 1 plus equation 2).

**Step 5. Back-substitute.** Set $y = t$, where $t$ stands for any number. Row 2 gives $z = 3$. Row 1 gives $x + 2t + 3 = 4$, so $x = 1 - 2t$.

**Step 6. Write all solutions as vectors.** Separate the fixed part from the part that scales with $t$:

$$
\begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \\ 3 \end{bmatrix} + t\begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix}
$$

Geometrically, this is a line in 3D: start at $(1, 0, 3)$ and slide any distance along $(-2, 1, 0)$. All three equations describe flat planes, and this line lies in all of them.

**Step 7. Check in an original equation.** In equation 2: $2(1 - 2t) + 4t + 3(3) = 11$. ✓ The $t$ terms cancel, as they must. The other two check the same way.

#### Reading any echelon form

```mermaid
flowchart TD
    A["Augmented matrix in echelon form"] --> B{"Any row with all zeros left of the bar<br/>and a nonzero number right of it?"}
    B -- Yes --> C["No solution"]
    B -- No --> D{"Does every unknown's column<br/>have a pivot?"}
    D -- Yes --> E["Exactly one solution"]
    D -- No --> F["Infinitely many solutions<br/>one letter for each free variable"]
```

### Faded Example

Solve the system below. The first move is done for you.

$$
y + z = 5
$$

$$
x + y + z = 6
$$

$$
2x + 3y + z = 11
$$

Row 1 has a $0$ in the $x$ column, so it cannot supply the first pivot. Swap:

$$
\left[\begin{array}{rrr|r} 0 & 1 & 1 & 5 \\ 1 & 1 & 1 & 6 \\ 2 & 3 & 1 & 11 \end{array}\right] \xrightarrow{R_1 \leftrightarrow R_2} \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & 1 & 1 & 5 \\ 2 & 3 & 1 & 11 \end{array}\right]
$$

> [!question] Fill in the missing steps
>
> 1. Which operation clears the $2$ in row 3, and what is the new row 3?
> 2. Which operation then finishes the echelon form?
> 3. Which variables are pivot variables, and which are free?
> 4. Back-substitute to find the solution.

> [!check]- Answer & Why
>
> 1. $R_3 \leftarrow R_3 - 2R_1$ gives $[\,0,\ 1,\ -1 \mid -1\,]$. The right side changes too ($11 - 12 = -1$), because the operation acts on the whole equation.
> 2. $R_3 \leftarrow R_3 - R_2$ gives $[\,0,\ 0,\ -2 \mid -6\,]$. Use row 2 here: using row 1 again would bring back a nonzero $x$ entry.
> 3. $x$, $y$, and $z$ all have pivots, so there are **no free variables** and the solution is unique.
> 4. $-2z = -6$ gives $z = 3$. Then $y + 3 = 5$ gives $y = 2$. Then $x + 2 + 3 = 6$ gives $x = 1$. The solution is $(1, 2, 3)$.
>
> Check in the third original equation: $2 + 6 + 3 = 11$ ✓

### Boundary Conditions & Failure Modes

#### A row of zeros does not mean "no solution"

Read the **whole row**, including the entry right of the bar.

| Bottom row | What it says | What it tells you |
| --- | --- | --- |
| $[\,0,\ 0,\ 0 \mid 0\,]$ | $0 = 0$, always true | This row adds no condition. Judge the system by the other rows. |
| $[\,0,\ 0,\ 0 \mid 5\,]$ | $0 = 5$, never true | No solution |
| $[\,0,\ 0,\ 5 \mid 0\,]$ | $5z = 0$ | An ordinary equation: $z = 0$ |

A zero row also does **not** guarantee infinitely many solutions. Add the equation $3x = 3$ to the two lines in the picture above. Reduction produces a zero row, yet both unknowns have pivots, so the single solution $(1, 2)$ remains. **Free variables, not zero rows, create infinitely many solutions** (provided there is no contradiction).

#### Moves that break the method

- **Multiplying a row by 0** erases a condition. Take care with unknown constants too: multiplying or dividing by $k$ is only safe when $k \neq 0$.
- **Replacing two rows using each other at once.** Doing $R_1 \leftarrow R_1 - R_2$ and $R_2 \leftarrow R_2 - R_1$ from the same old rows makes the new rows negatives of each other, so a condition is lost. Apply operations one at a time.
- **Leaving out a zero.** A missing unknown has coefficient $0$ and still needs its place in the column.
- **Applying it to nonlinear terms.** A grid of coefficients has no way to record $xy$ or $x^2$ as a combination of $x$ and $y$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **(a)** Find all solutions, written as a fixed vector plus multiples of other vectors:
>
> $$
> x + 2y + z + w = 4
> $$
>
>
>
> $$
> 2x + 4y + 3z + w = 9
> $$
>
>
>
> $$
> x + 2y + 2z = 5
> $$
>
> **(b)** Pick one row operation you used and explain why it neither lost nor added solutions.

> [!check]- Answer & Why  
> **(a)** The columns are $x, y, z, w$. The third equation has coefficient $0$ for $w$.
>
> $$
> \left[\begin{array}{rrrr|r} 1 & 2 & 1 & 1 & 4 \\ 2 & 4 & 3 & 1 & 9 \\ 1 & 2 & 2 & 0 & 5 \end{array}\right] \xrightarrow{\substack{R_2 \leftarrow R_2 - 2R_1 \\ R_3 \leftarrow R_3 - R_1}} \left[\begin{array}{rrrr|r} 1 & 2 & 1 & 1 & 4 \\ 0 & 0 & 1 & -1 & 1 \\ 0 & 0 & 1 & -1 & 1 \end{array}\right] \xrightarrow{R_3 \leftarrow R_3 - R_2} \left[\begin{array}{rrrr|r} 1 & 2 & 1 & 1 & 4 \\ 0 & 0 & 1 & -1 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]
> $$
>
> Pivot variables are $x$ and $z$. Free variables are $y = s$ and $w = t$. Row 2 gives $z = 1 + t$. Row 1 gives $x = 4 - 2s - (1 + t) - t = 3 - 2s - 2t$.
>
> $$
> \begin{bmatrix} x \\ y \\ z \\ w \end{bmatrix} = \begin{bmatrix} 3 \\ 0 \\ 1 \\ 0 \end{bmatrix} + s\begin{bmatrix} -2 \\ 1 \\ 0 \\ 0 \end{bmatrix} + t\begin{bmatrix} -2 \\ 0 \\ 1 \\ 1 \end{bmatrix}
> $$
>
> Two free variables give two independent directions: a flat, plane-like set inside 4-component space.
>
> **(b)** For example, $R_2 \leftarrow R_2 - 2R_1$. Any solution of the old rows satisfies the new row, since equal amounts were subtracted from both sides. The step is undone by $R_2 \leftarrow R_2 + 2R_1$, so any solution of the new rows also satisfies the old ones.

> [!question] Transfer: choose the right-hand side  
> For which values of $k$ does this system have no solution, exactly one solution, or infinitely many? Give all solutions whenever they exist.
>
> $$
> x + y + z = 2
> $$
>
>
>
> $$
> x + 2y + 3z = 5
> $$
>
>
>
> $$
> 2x + 3y + 4z = k
> $$

> [!check]- Answer & Why  
> Apply $R_2 \leftarrow R_2 - R_1$, then $R_3 \leftarrow R_3 - 2R_1$, then $R_3 \leftarrow R_3 - R_2$:
>
> $$
> \left[\begin{array}{rrr|r} 1 & 1 & 1 & 2 \\ 0 & 1 & 2 & 3 \\ 0 & 0 & 0 & k - 7 \end{array}\right]
> $$
>
> - **$k \neq 7$:** the last row says $0 = \text{nonzero number}$, so there is no solution.
> - **$k = 7$:** the last row is $0 = 0$, and $z = t$ is free. Then $y = 3 - 2t$ and $x = -1 + t$:
>
>
>   $$
>   \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} -1 \\ 3 \\ 0 \end{bmatrix} + t\begin{bmatrix} 1 \\ -2 \\ 1 \end{bmatrix}
>   $$
> - **Exactly one solution:** impossible for any $k$. The $z$ column never gets a pivot, and changing the right side cannot change where the pivots fall on the left.
>
> This is the three-dimensional version of parallel lines versus identical lines: the left sides are redundant, and the right side decides whether the redundancy agrees or contradicts.

### Retention Anchors

**Decision triggers**

- Several linear equations to solve together: write the augmented matrix.
- Zero where you want a pivot: swap with a row below. If every candidate is zero, move to the next column.
- Echelon form reached: look for a contradiction first, then for free variables.

**Invariant**

- Row operations change the equations but **never the set of solutions**, because each one can be undone.

**Error traps**

- $0 = 0$ is harmless; $0 = \text{nonzero}$ means no solution.
- Apply every operation to the entire row, including the right side.
- The column right of the bar is not an unknown and is never "free".
- An answer with free variables must include all of them, not just one sample solution.
- Check your answer in the **original** equations.

**Say it from memory:** reduce to a staircase, check for contradictions, name the free variables, back-substitute, verify.
