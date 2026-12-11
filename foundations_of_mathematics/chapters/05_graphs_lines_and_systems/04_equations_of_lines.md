## Equations of Lines

### Advance Organizer

**Goal:** Given enough information about a line, write its equation, convert it between three standard shapes, and decide whether two lines are parallel or perpendicular.

**Two refreshers.**

- *Slope as rate of change (ch05.it03):* slope is the change in $y$ for each 1-unit change in $x$. It equals rise ÷ run, and it is the same between any two points on a line.
- *Rearranging formulas (ch03.it04):* to solve for a chosen letter, do the same operation to both sides and undo operations from the outside in.

**What is new.** A line is the set of all ordered pairs $(x, y)$ that make an equation true. Finding "the equation of a line" means finding one rule that every point on the line obeys and no other point obeys. You will meet four ideas:

| Name | Shape | Best used when |
| --- | --- | --- |
| Point-slope form | $y - y_1 = m(x - x_1)$ | you know a point and the slope |
| Slope-intercept form | $y = mx + b$ | you want to read the slope and graph quickly |
| Standard form | $Ax + By = C$ | you want intercepts or whole-number coefficients |
| Parallel and perpendicular | slope comparisons | a new line must relate to a known line |

**When this applies:** you know a point and a slope, or two points, or a slope and where the line crosses the $y$-axis, or a point plus a line to match or turn away from.

### Entry Prediction

> [!question] Entry Prediction  
> A line passes through the point $(2, 3)$ and has slope $4$. A student writes its equation as $y = 4x$. Test the student's rule on $(2, 3)$. Then predict: what is wrong with $y = 4x$ as an equation for *this* line?

> [!check]- Answer & Why  
> Substitute $(2, 3)$ into $y = 4x$: the right side is $4 \cdot 2 = 8$, but $y = 3$. Since $3 \neq 8$, the point $(2, 3)$ is not on the student's line, so the equation fails.
>
> The slope $4$ is right. What is missing is *where the line sits*. The rule $y = 4x$ always passes through $(0, 0)$, because $y = 0$ when $x = 0$. A slope alone describes a direction, and many parallel lines share it. We also need one anchor point. The next section builds an equation that uses both.

### Conceptual Why + Worked Example

#### Start concrete: walk along the line

Start at $(2, 3)$. Slope $4$ means each step of $1$ in $x$ moves $y$ by $4$. Walking right and left gives:

| $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $y$ | $-5$ | $-1$ | $3$ | $7$ | $11$ |

Look at the gaps from the anchor. At $x = 4$, we moved $2$ in $x$ and $8$ in $y$, so $y - 3 = 4 \cdot (4 - 2)$. At $x = 0$, we moved $-2$ in $x$ and $-8$ in $y$, so $y - 3 = 4 \cdot (0 - 2)$. The pattern is the same in every column.

#### Go representational: the slope triangle

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 280" width="380" role="img" aria-label="(svg_diagram) A line through a fixed point (x1, y1) and any other point (x, y), with a right triangle showing run x minus x1 and rise y minus y1">  
<title>(svg_diagram) Slope triangle between a fixed point and any point on the line</title>  
<line x1="40" y1="240" x2="340" y2="60" stroke="currentColor" stroke-width="2" />  
<line x1="100" y1="204" x2="280" y2="204" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="280" y1="204" x2="280" y2="96" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<circle cx="100" cy="204" r="4" fill="currentColor" />  
<circle cx="280" cy="96" r="4" fill="currentColor" />  
<text x="92" y="190" text-anchor="end" font-size="13" fill="currentColor">(x₁, y₁) fixed</text>  
<text x="270" y="82" text-anchor="end" font-size="13" fill="currentColor">(x, y) any point</text>  
<text x="190" y="224" text-anchor="middle" font-size="13" fill="currentColor">run = x − x₁</text>  
<text x="288" y="154" text-anchor="start" font-size="13" fill="currentColor">rise = y − y₁</text>  
<text x="190" y="264" text-anchor="middle" font-size="12" fill="currentColor">slope m = rise ÷ run, the same for every pair of points</text>  
</svg>

#### Now the abstract rule

The slope between the fixed point $(x_1, y_1)$ and any other point $(x, y)$ on the line is always the same number $m$:

$$
\frac{y - y_1}{x - x_1} = m
$$

To clear the fraction, multiply both sides by $x - x_1$. This is a same-operation move, and it is only allowed when $x - x_1 \neq 0$ (we cannot divide by zero). The result is

$$
y - y_1 = m(x - x_1)
$$

This is **point-slope form**. The point $(x_1, y_1)$ itself also satisfies it, since $0 = m \cdot 0$, so the anchor is not lost.

### Worked Example: From a Point and Slope to All Three Forms

Find the line through $(2, 3)$ with slope $4$.

| Step | Line | Reason |
| --- | --- | --- |
| 1 | $y - 3 = 4(x - 2)$ | Point-slope form with $x_1 = 2$, $y_1 = 3$, $m = 4$. |
| 2 | $y - 3 = 4x - 8$ | Distribute $4$ over $x - 2$: $4 \cdot x$ and $4 \cdot 2$. |
| 3 | $y = 4x - 5$ | Add $3$ to both sides, which undoes the "$-3$" on the left. This is **slope-intercept form**. |
| 4 | $-4x + y = -5$ | Subtract $4x$ from both sides, so the unknowns sit together on the left. |
| 5 | $4x - y = 5$ | Multiply both sides by $-1$. This is **standard form** $Ax + By = C$. By convention $A$ is made positive. |

**Verify by substitution.** In $y = 4x - 5$, $(2, 3)$ gives $4 \cdot 2 - 5 = 3$ ✓. The table's point $(3, 7)$ gives $12 - 5 = 7$ ✓. The line passes through the anchor with the right slope.

### Reading $b$ Correctly

Set $x = 0$ in $y = mx + b$. The $mx$ part vanishes and $y = b$. So $b$ is the **$y$-coordinate** where the line crosses the $y$-axis, at the point $(0, b)$.

If a taxi charges a $3 fee plus $2 per kilometre, then $y = 2x + 3$, and the $3$ is the cost at $0$ km. The $2$ is dollars per kilometre, the unit of the rate.

The **$x$-intercept** is a different point. Set $y = 0$ and solve. For $y = 2x + 6$, $b = 6$, but $0 = 2x + 6$ gives $x = -3$. In general the $x$-intercept is $-b/m$, so $b$ is not the $x$-intercept.

### Two Points: Find the Slope First

Find the line through $(-1, 5)$ and $(3, -3)$.

1. Slope: $m = \dfrac{-3 - 5}{3 - (-1)} = \dfrac{-8}{4} = -2$. Subtract in the same order on top and bottom.
2. Point-slope with $(-1, 5)$: $y - 5 = -2(x - (-1)) = -2(x + 1)$. Subtracting a negative number adds.
3. Distribute: $y - 5 = -2x - 2$.
4. Add $5$: $y = -2x + 3$.
5. Check the *other* point: $(3, -3)$ gives $-2 \cdot 3 + 3 = -3$ ✓.

### Parallel and Perpendicular Lines

**Parallel lines** are two different lines in a plane that never cross. Suppose they have the same slope $m$ but different intercepts: $y = mx + b_1$ and $y = mx + b_2$. At any $x$, the vertical gap between them is $(mx + b_1) - (mx + b_2) = b_1 - b_2$. That gap is the same everywhere and is not $0$, so the lines never meet. Two lines with equal slope *and* equal $b$ are the same line, not two lines.

**Perpendicular lines** meet at a right angle. Take a line with slope $\dfrac{a}{b}$, meaning run $b$ and rise $a$. Turning the whole picture by a quarter-turn (a right angle) swaps the roles of the two legs: the step "run $b$, rise $a$" becomes "run $-a$, rise $b$". The new slope is

$$
\frac{b}{-a} = -\frac{b}{a} = -\frac{1}{a/b}
$$

So perpendicular slopes are **negative reciprocals**: their product is $-1$. This works when neither slope is $0$ (see the boundary section).

**Worked example.** Find the line through $(4, 5)$ perpendicular to $y = 2x + 1$.

1. The given slope is $2$, so the perpendicular slope is $-\tfrac12$.
2. Point-slope: $y - 5 = -\tfrac12(x - 4)$.
3. Distribute: $y - 5 = -\tfrac12 x + 2$.
4. Add $5$: $y = -\tfrac12 x + 7$.
5. Check $(4, 5)$: $-2 + 7 = 5$ ✓. Check the product of slopes: $2 \cdot (-\tfrac12) = -1$ ✓.

### Choosing a Path

```mermaid
flowchart TD
  A[What is known about the line?] --> B{Two points?}
  A --> G{Parallel or perpendicular to a known line?}
  B -->|x-values differ| C[m = change in y over change in x]
  B -->|x-values equal| V[Vertical line x = c]
  G --> H[Read m of the known line, then copy it or take the negative reciprocal]
  C --> D[Point-slope form with any one known point]
  H --> D
  A -->|point and slope| D
  D --> E[Distribute and add y1 to get slope-intercept form]
  E --> F[Move the x term, clear fractions, get standard form]
```

### Faded Example

> [!question] Faded Example  
> Find the line through $(4, 1)$ and $(-2, 4)$, then write it in all three forms. Fill each blank before opening the answer.
>
> 1. Slope: $m = \dfrac{4 - 1}{-2 - 4} = \;\_\_\_$
> 2. Point-slope using $(4, 1)$: $y - 1 = \_\_\_\,(x - \_\_\_)$
> 3. Distribute the slope: $y - 1 = \_\_\_$
> 4. Slope-intercept form: $y = \_\_\_$
> 5. Standard form (clear the fraction by multiplying both sides by $2$, then gather $x$ and $y$): $\_\_\_ = \_\_\_$
> 6. Check with the point you did *not* use.

> [!check]- Answer & Why
>
> 1. $m = \dfrac{3}{-6} = -\dfrac12$. Top and bottom were subtracted in the same order (second point minus first).
> 2. $y - 1 = -\tfrac12(x - 4)$.
> 3. $y - 1 = -\tfrac12 x + 2$, because $-\tfrac12 \cdot (-4) = +2$.
> 4. Add $1$: $y = -\tfrac12 x + 3$. Here $b = 3$ is the $y$-intercept.
> 5. Multiply both sides by $2$: $2y = -x + 6$. Add $x$ to both sides: $x + 2y = 6$. Multiplying by $2$ keeps the equation equivalent (same operation on both sides) and makes every coefficient a whole number.
> 6. Check $(-2, 4)$: $-\tfrac12 \cdot (-2) + 3 = 1 + 3 = 4$ ✓. Also $-2 + 2 \cdot 4 = 6$ ✓ in standard form.
>
> Using the second point in step 2 would give the same final line, because the slope and the line do not depend on which of its points you anchor to.

### Boundary Conditions & Failure Modes

**Vertical lines.** Take the points $(3, 1)$ and $(3, 6)$. The run is $3 - 3 = 0$, so the slope $\dfrac{5}{0}$ asks for division by zero, which is undefined. A vertical line does not have slope $0$; it has *no* slope. Its equation is $x = 3$ (every point has $x = 3$, and $y$ is free). It cannot be written as $y = mx + b$, but it fits standard form: $1 \cdot x + 0 \cdot y = 3$.

**Horizontal lines.** Run is nonzero and rise is $0$, so the slope is $0$ and the equation is $y = c$. This is where the "slope zero" belongs.

**Perpendicular rule breaks at slope $0$.** A horizontal line's slope is $0$, and $-1/0$ is undefined. A horizontal line and a vertical line are perpendicular, but the negative-reciprocal calculation cannot show it. Treat that pair as a special case.

**Common errors.**

- Treating $b$ as the $x$-intercept. It is the $y$-value at $x = 0$.
- Subtracting in different orders: $\dfrac{y_2 - y_1}{x_1 - x_2}$ flips the sign of the slope.
- Writing $x - (-1)$ as $x - 1$ instead of $x + 1$.
- Distributing to only one term: $-2(x + 1) = -2x - 2$, not $-2x + 1$.
- Using the reciprocal but forgetting the sign change (or the reverse) for perpendicular slopes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Find the line through $(-2, 1)$ and $(4, 4)$. Write it in point-slope, slope-intercept, and standard form (whole-number coefficients, positive $x$-coefficient). Then find its $x$-intercept and say what $b$ means here.

> [!check]- Answer & Why  
> Slope: $m = \dfrac{4 - 1}{4 - (-2)} = \dfrac36 = \dfrac12$.
>
> Point-slope with $(-2, 1)$: $y - 1 = \tfrac12(x + 2)$.
>
> Distribute and add $1$: $y - 1 = \tfrac12 x + 1$, so $y = \tfrac12 x + 2$.
>
> Standard form: multiply by $2$: $2y = x + 4$. Subtract $2y$ and $4$ from both sides... more simply, subtract $2y$ from both sides to get $0 = x - 2y + 4$, so $x - 2y = -4$.
>
> $x$-intercept: set $y = 0$: $0 = \tfrac12 x + 2$, so $x = -4$. The intercept is $(-4, 0)$.
>
> Meaning of $b$: $b = 2$ is the $y$-coordinate where the line crosses the $y$-axis, the point $(0, 2)$. It is not the $x$-intercept. Checks: $(4, 4)$ gives $2 + 2 = 4$ ✓, and $(-4, 0)$ gives $-2 + 2 = 0$ ✓.

> [!question] Transfer Problem  
> A line is given in standard form: $3x + 2y = 6$. (a) Find the equation of the line through $(3, -1)$ perpendicular to it. (b) Is the line $6x + 4y = 5$ parallel to $3x + 2y = 6$? Give a reason from the slopes and the intercepts.

> [!check]- Answer & Why  
> **(a)** First rearrange the given line to find its slope. Subtract $3x$: $2y = -3x + 6$. Divide both sides by $2$: $y = -\tfrac32 x + 3$, so the slope is $-\tfrac32$. The perpendicular slope is the negative reciprocal, $\tfrac23$. Check the product: $-\tfrac32 \cdot \tfrac23 = -1$ ✓.
>
> Point-slope with $(3, -1)$: $y - (-1) = \tfrac23(x - 3)$, which is $y + 1 = \tfrac23 x - 2$. Subtract $1$: $y = \tfrac23 x - 3$.
>
> Standard form: multiply both sides by $3$: $3y = 2x - 9$, so $2x - 3y = 9$. Check $(3, -1)$: $6 + 3 = 9$ ✓.
>
> **(b)** Rearrange: $4y = -6x + 5$, so $y = -\tfrac32 x + \tfrac54$. The slope is $-\tfrac32$, the same as the first line, and the intercepts differ ($\tfrac54 \neq 3$). Same slope with different $b$ means a constant, nonzero vertical gap, so the lines are parallel and distinct.

### Retention Anchors

**Decision triggers**

- Point and slope given → write point-slope first, then rearrange if asked.
- Two points given → compute the slope first (same subtraction order top and bottom), then use either point.
- "Parallel to" → copy the slope. "Perpendicular to" → flip and change the sign.
- Equation given in standard form → solve for $y$ to read the slope.
- Two equal $x$-values → vertical line $x = c$.

**Invariants**

- Every point on the line satisfies the equation, and the check is always substitution.
- Slope is the same between any two points on a line, and the line does not depend on which anchor you choose.
- $b$ is the $y$-value at $x = 0$. In real settings it is the starting amount, and $m$ carries the units of the rate.
- Perpendicular slopes multiply to $-1$. Parallel lines have equal slopes with different $b$.

**Error traps**

| Trap | Fix |
| --- | --- |
| Calling $b$ the $x$-intercept | Set $x = 0$ for $b$; set $y = 0$ for the $x$-intercept. |
| Vertical line has slope $0$ | Vertical has run $0$, so the slope is undefined; horizontal has slope $0$. |
| Sign slip in $x - x_1$ | Write the parentheses: $x - (-1) = x + 1$. |
| Only one term distributed | Multiply the slope by *both* terms inside. |

Next: ch05.it05 uses these equations when two lines are drawn on the same graph.
