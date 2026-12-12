## Chapter 0 Synthesis: Foundations: Algebra, Geometry, and Reasoning

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U1["Signed numbers and fractions<br/>sign rules, order of operations"]
    U2["Variables, powers, distribution<br/>simplifying never changes value"]
    U3["One linear equation<br/>same operation to both sides"]
    U4["Points, axes, lines<br/>a line is the set of all solutions"]
    U5["Two equations, two unknowns<br/>a solution lies on both lines"]
    U6["Area, square roots, Pythagoras<br/>distance between two points"]
    U7["Angles, cosine, sine<br/>signed coordinates on the unit circle"]
    U8["Quadratic equations<br/>zero-product and discriminant"]
    U9["Functions and composition<br/>the inside function runs first"]
    U10["Subscripts and summation<br/>row then column, then add"]
    U11["Examples to derivations<br/>general argument vs counterexample"]
    U12["Readiness gate<br/>choose a method, check the original"]
    CH1["Chapter 1<br/>pictures of movement"]

    U1 -->|"sign and fraction habits"| U2
    U2 -->|"distribute and combine first"| U3
    U3 -->|"each solution becomes a point"| U4
    U4 -->|"overlap of two solution sets"| U5
    U4 -->|"grid steps become triangle legs"| U6
    U1 -->|"squares of negatives are positive"| U6
    U6 -->|"radius 1 forces cos squared plus sin squared equals 1"| U7
    U2 -->|"expanding a bracket squared"| U8
    U3 -->|"balance both sides, get 0 alone"| U8
    U6 -->|"square roots give plus or minus"| U8
    U2 -->|"substitute expressions into rules"| U9
    U2 -->|"label low vs power high; factor out of a sum"| U10
    U4 -->|"across-first vs down-first clash"| U10
    U2 -->|"a plus b squared trap refuted"| U11
    U8 -->|"squaring is not reversible"| U11
    U5 --> U12
    U7 --> U12
    U8 --> U12
    U9 --> U12
    U10 --> U12
    U11 --> U12
    U12 --> CH1
    U5 -->|"systems of equations"| CH1
    U7 -->|"direction as a pair of numbers"| CH1
    U10 -->|"grids of entries"| CH1
```

The chapter has one spine and two branches. The spine runs from arithmetic to algebra to equations to pictures of equations: *an equation's line is the set of all pairs that satisfy it*, and solving a system means finding where those sets overlap. The geometry branch turns grid steps into right-triangle legs, which gives distance, and distance 1 from the origin gives cosine and sine. The reasoning branch (functions, subscripts, derivations) supplies the language Chapter 1 will use: a rule acting on an input, a labeled grid of numbers, and the habit of proving rather than trusting examples.

### Side-by-Side Discrimination Table

| Looks like… | …but differs from | How to tell them apart | Failure mode if confused |
| --- | --- | --- | --- |
| $-3^2 = -9$ | $(-3)^2 = 9$ | Do parentheses wrap the minus? Only then is the minus squared. | In the discriminant with $b=-7$, writing $-7^2=-49$ instead of $(-7)^2 = 49$. |
| $x_2$ (a label) | $x^2$ (a power) | Low means a name, high means repeated multiplication. | Multiplying $x_2$ by itself, or treating $x^2$ as "the second $x$". |
| Point $(x, y)$ | Entry $a_{ij}$ | A point goes **across** first. An entry goes **down** to row $i$ first. | Reading $a_{23}$ as "column 2, row 3". |
| $a(b + c) = ab + ac$ and $(ab)^n = a^n b^n$ | $(a + b)^n \ne a^n + b^n$ | Multiplication spreads over addition. Powers spread over multiplication, **not** over addition. | Dropping the $2ab$ cross term when squaring a bracket. |
| Substitution | Elimination | An unknown already alone means substitute it into the **other** equation. Otherwise scale until one unknown has opposite amounts, then add. | Substituting back into the equation the expression came from gives $0 = 0$ and no information. |
| $0 = 0$ | $0 =$ nonzero (e.g. $0 = 4$) | Both lose the unknowns. A true leftover means the same line (infinitely many solutions). A false one means parallel lines (none). | Calling $0 = 4$ a mistake instead of the answer "no solution". |
| Factoring + zero-product | Discriminant / quadratic formula | Use factoring when the product side equals $0$ **and** a whole-number pair works. Use the discriminant when the pair hunt stalls or the leading number is not $1$. | Using $(x-2)(x-3) = 6$ as "a factor equals 6", or concluding "no solution" because factoring failed. |
| Linear equation (one root) | Quadratic equation (up to two roots) | Is the highest power $x$ or $x^2$? | Dividing both sides by $x$ and losing $x = 0$. |
| $f(g(x))$ | $g(f(x))$ | Read from the inside out: the innermost function runs first. | Running the function that is *written* first, which usually changes the answer. |
| $f(x)$, function notation | $f \cdot x$, multiplication | $f$ names a rule, not a number. | "Distributing" $f$ over $x + 1$. |
| Triangle side lengths | $\cos\theta$, $\sin\theta$ | Lengths are never negative. Cosine and sine are signed coordinates, and the sides have lengths $\lvert\cos\theta\rvert$ and $\lvert\sin\theta\rvert$. | Dropping minus signs for tips outside the first region. |
| $\sqrt{a^2} = \lvert a\rvert$ | Solving $x^2 = a^2$ gives $x = \pm a$ | The $\sqrt{\ }$ symbol returns one non-negative number. *Solving* has to undo squaring in both directions. | Losing the negative root. |
| $\sum_j a_{2j}$ | $\sum_i a_{i2}$ | The slot that moves sets the direction: a moving second slot walks **across** row 2, a moving first slot walks **down** column 2. | Adding the wrong line of the grid. |
| Many examples that agree | A proof / one counterexample | "Every" over infinitely many cases needs a placeholder argument. One case that meets the hypothesis and breaks the conclusion disproves it. | Trusting $n^2 - n + 41$ until $n = 41$. |
| If $A$ then $B$ | Its converse, if $B$ then $A$ | Swap hypothesis and conclusion and test the result as a **separate** claim. | "$x = 3 \Rightarrow x^2 = 9$, so $x^2 = 9 \Rightarrow x = 3$", which forgets $x = -3$. |

### Interleaved Practice Set

> [!question] Problem 1: Where the Lines Cross, and How Far Away  
> Two lines are given by $x + y = 5$ and $2x - y = 1$.
>
> (a) Before solving, find two points on each line and predict whether the lines meet in 0, 1, or infinitely many points.  
> (b) Find the intersection point $P$.  
> (c) Find the distance from $P$ to the point $Q = (-1, -1)$.

> [!check]- Answer & Why  
> **(a)** $x + y = 5$ passes through $(0, 5)$ and $(5, 0)$. $2x - y = 1$ passes through $(0, -1)$ and $(1, 1)$. One line falls from left to right and the other rises, so they cross. **Prediction: exactly one point.**
>
> **(b)** No unknown is alone, but the $y$ amounts are already opposite ($+y$ and $-y$), so add the equations:
>
> $$
> 3x = 6 \quad\Rightarrow\quad x = 2.
> $$
>
> Substituting into $x + y = 5$ gives $y = 3$, so $P = (2, 3)$. Check **both** originals: $2 + 3 = 5$ ✓ and $2(2) - 3 = 1$ ✓.
>
> **(c)** The legs are $2 - (-1) = 3$ and $3 - (-1) = 4$. Subtracting a negative means adding.
>
> $$
> PQ = \sqrt{3^2 + 4^2} = \sqrt{25} = 5.
> $$
>
> **Why this blends units:** systems (*Two Equations*), the meaning of a point (*Points, Axes, Lines*), sign rules (*Signed Numbers*), and the distance formula (*Pythagoras*). The most common slip is computing $2 - (-1) = 1$, which gives the wrong leg.

> [!question] Problem 2: Composition Meets a Quadratic  
> Let $f(x) = x^2 - 5x$ and $g(x) = x + 1$.
>
> (a) Write $f(g(x))$ in simplified form.  
> (b) Solve $f(g(x)) = 6$, and check every root.  
> (c) Without fully solving, say how many real solutions $g(f(x)) = 6$ has.

> [!check]- Answer & Why  
> **(a)** The inside runs first, so $f$ receives $x + 1$ as its input:
>
> $$
> f(x+1) = (x+1)^2 - 5(x+1) = x^2 + 2x + 1 - 5x - 5 = x^2 - 3x - 4.
> $$
>
> There are two traps here. $(x+1)^2$ is **not** $x^2 + 1$, and the $-5$ must reach **both** terms in the bracket.
>
> **(b)** Get $0$ on one side first: $x^2 - 3x - 10 = 0$. The pair with product $-10$ and sum $-3$ is $-5$ and $2$:
>
> $$
> (x - 5)(x + 2) = 0 \quad\Rightarrow\quad x = 5 \text{ or } x = -2.
> $$
>
> Check in the **original** composition. For $x = 5$: $g(5) = 6$, and $f(6) = 36 - 30 = 6$ ✓. For $x = -2$: $g(-2) = -1$, and $f(-1) = 1 + 5 = 6$ ✓.
>
> **(c)** $g(f(x)) = x^2 - 5x + 1$, so the equation becomes $x^2 - 5x - 5 = 0$. The discriminant is $(-5)^2 - 4(1)(-5) = 25 + 20 = 45 > 0$, so there are **two real roots**. They are $x = \frac{5 \pm \sqrt{45}}{2}$, which are not whole numbers, so factoring would have stalled.
>
> **Why this blends units:** composition order (*Functions*), expanding brackets (*Distribution*), zero-product and the discriminant (*Quadratics*), and checking in the original (*Readiness Gate*). Parts (b) and (c) have different answers, which is concrete evidence that order matters.

> [!question] Problem 3: Reading a Grid of Fractions
>
> $$
> A = \begin{pmatrix} \tfrac12 & -\tfrac13 & 2 \\[4pt] -\tfrac34 & \tfrac56 & -1 \end{pmatrix}
> $$
>
> (a) What is the size of $A$? What are $a_{23}$ and $a_{32}$?  
> (b) Compute $\displaystyle\sum_{j=1}^{3} a_{2j}$ and $\displaystyle\sum_{i=1}^{2} a_{i2}$.  
> (c) Compute $\displaystyle\sum_{j=1}^{3} 6a_{1j}$ two ways.

> [!check]- Answer & Why  
> **(a)** $A$ has 2 rows and 3 columns, so it is $2 \times 3$. For $a_{23}$, go down to row 2, then across to column 3: $a_{23} = -1$. $a_{32}$ **does not exist**, because there is no row 3. Swapping subscripts can point outside the grid.
>
> **(b)** The moving index $j$ is in the column slot, so the first sum walks **across row 2**. Use the common bottom 12:
>
> $$
> -\tfrac34 + \tfrac56 - 1 = -\tfrac{9}{12} + \tfrac{10}{12} - \tfrac{12}{12} = -\tfrac{11}{12}.
> $$
>
> The moving index $i$ is in the row slot, so the second sum walks **down column 2**:
>
> $$
> -\tfrac13 + \tfrac56 = -\tfrac26 + \tfrac56 = \tfrac36 = \tfrac12.
> $$
>
> **(c)** Term by term: $6 \cdot \tfrac12 + 6 \cdot (-\tfrac13) + 6 \cdot 2 = 3 - 2 + 12 = 13$. Pulling the factor out first: $6\left(\tfrac12 - \tfrac13 + 2\right) = 6 \cdot \tfrac{13}{6} = 13$. The two routes agree, which is distribution run backwards.
>
> **Why this blends units:** subscripts and summation, fraction addition with a common bottom (*Signed Numbers and Fractions*), and distribution. A frequent error is adding $\tfrac12 + \tfrac13$ as $\tfrac25$, or walking the wrong direction through the grid.

> [!question] Problem 4: A Tidy-Looking Wrong Argument  
> A student is told that $\cos\theta = \tfrac12$ for some angle $\theta$ between $0^\circ$ and $360^\circ$, and writes:
>
> "$(\sin\theta)^2 = 1 - \left(\tfrac12\right)^2 = \tfrac34$, so $\sin\theta = \sqrt{\tfrac34} = \tfrac{\sqrt3}{2}$. Since $\cos 60^\circ = \tfrac12$, it follows that if $\cos\theta = \tfrac12$, then $\theta = 60^\circ$."
>
> (a) Find the algebra flaw. (b) Find the logic flaw and give a counterexample. (c) List every possible tip $(\cos\theta, \sin\theta)$.

> [!check]- Answer & Why  
> **(a)** Solving $(\sin\theta)^2 = \tfrac34$ undoes squaring, which is not reversible, so $\sin\theta = \pm\tfrac{\sqrt3}{2}$. The $\sqrt{\ }$ symbol alone gives only the non-negative value.
>
> **(b)** The true statement is "if $\theta = 60^\circ$, then $\cos\theta = \tfrac12$". The student used its **converse**, which is a separate claim. Counterexample: $\theta = 300^\circ$. Its tip is the mirror of the $60^\circ$ tip across the across-axis, so only the up-coordinate flips sign: $\left(\tfrac12, -\tfrac{\sqrt3}{2}\right)$. It meets the hypothesis ($\cos\theta = \tfrac12$) and breaks the conclusion ($\theta \ne 60^\circ$).
>
> **(c)** The tips are $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ at $60^\circ$ and $\left(\tfrac12, -\tfrac{\sqrt3}{2}\right)$ at $300^\circ$. Check the second: $\tfrac14 + \tfrac34 = 1$ ✓, so it is on the unit circle.
>
> **Why this blends units:** the unit-circle identity and signed coordinates (*Angles*), square roots giving $\pm$ (*Pythagoras*, *Quadratics*), and converse vs. counterexample (*Derivations*). The argument fails at exactly the point where sign information was thrown away.

### Novel Transfer Challenge

> [!question] The Rover and the Sensor Ring  
> A sensor sits at the origin of a grid in which both axes use the same unit. It detects anything **exactly 5 units** away, which forms a ring. A rover drives along the line $y = x + 1$, moving in the direction of increasing $x$. Nobody has taught you how a line meets a ring, so build the method from tools you already own.
>
> (a) Write the condition "the point $(x, y)$ is 5 units from the origin" as an equation. Is its picture a straight line?  
> (b) Combine it with the rover's path into one equation in $x$. Before solving, predict how many times the rover touches the ring.  
> (c) Find the contact points, check them, and say which point is the entry and which is the exit.  
> (d) How far does the rover travel inside the ring?  
> (e) Shrink the entry point's coordinates by a factor of 5. Show that the result lies on the unit circle, give $\cos\theta$ and $\sin\theta$ for its direction, and name the region it lies in.  
> (f) A second rover drives along $y = x + 10$. Will the sensor ever detect it?

> [!check]- Answer & Why  
> **(a)** The distance formula gives $\sqrt{x^2 + y^2} = 5$, so $x^2 + y^2 = 25$. This is **not** a straight line, because $x$ and $y$ are squared. (The boundary condition from *Points, Axes, Lines* applies, and the picture is a circle.)
>
> **(b)** The rover's equation already has $y$ alone, so substitute it:
>
> $$
> x^2 + (x + 1)^2 = 25 \;\Rightarrow\; 2x^2 + 2x + 1 = 25 \;\Rightarrow\; 2x^2 + 2x - 24 = 0 \;\Rightarrow\; x^2 + x - 12 = 0.
> $$
>
> Divide **every** term by 2. The discriminant is $1^2 - 4(1)(-12) = 49 > 0$. **Prediction: two contact points.**
>
> **(c)** $(x + 4)(x - 3) = 0$, so $x = -4$ or $x = 3$. Using $y = x + 1$ gives the points $(-4, -3)$ and $(3, 4)$. Check **both** original conditions. For $(-4,-3)$: $16 + 9 = 25$ ✓ and $-3 = -4 + 1$ ✓. For $(3, 4)$: $9 + 16 = 25$ ✓ and $4 = 3 + 1$ ✓. Since $x$ increases along the route, the rover **enters at $(-4, -3)$ and exits at $(3, 4)$**.
>
> **(d)** The legs are $3 - (-4) = 7$ and $4 - (-3) = 7$, so the distance is $\sqrt{49 + 49} = \sqrt{98} \approx 9.9$ units.
>
> **(e)** The shrunk point is $\left(-\tfrac45, -\tfrac35\right)$, and $\tfrac{16}{25} + \tfrac{9}{25} = 1$ ✓. Here is a general argument for why shrinking works: if $x^2 + y^2 = 25$, then $\left(\tfrac{x}{5}\right)^2 + \left(\tfrac{y}{5}\right)^2 = \tfrac{25}{25} = 1$. So $\cos\theta = -\tfrac45$ and $\sin\theta = -\tfrac35$. Both are negative, so the direction lies in the region between $180^\circ$ and $270^\circ$, down and to the left of the sensor.
>
> **(f)** $x^2 + (x + 10)^2 = 25$ becomes $2x^2 + 20x + 75 = 0$, whose discriminant is $400 - 600 = -200 < 0$. There are **no real contact points**, so this path misses the ring entirely. The negative discriminant is the answer, not a mistake.
>
> **Why this is synthesis:** a new question ("line meets ring") is answered by chaining tools that were each learned separately:
>
> - the distance formula turns a geometric condition into an equation;
> - substitution, from systems, merges the two conditions into one;
> - the bracket expansion $(x+1)^2 \ne x^2 + 1$ comes from *Distribution*;
> - the discriminant predicts the outcome before any solving happens;
> - the ordered-pair answers are checked against both originals;
> - a short placeholder argument shows why scaling lands on the unit circle;
> - signed cosine and sine give the direction.
>
> This is the Readiness Gate habit in action: read the cues, pick the tool, predict, and then confirm.
