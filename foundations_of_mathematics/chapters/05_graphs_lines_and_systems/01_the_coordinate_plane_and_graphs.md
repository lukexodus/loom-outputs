## The Coordinate Plane and Graphs

### Advance Organizer

**Where this fits.** So far, every equation you solved had **one** unknown, and a solution was a single number. But many situations tie **two** quantities together: time and height, price and quantity. An equation like $y = x + 1$ has two unknowns, so its solutions can't be single numbers. This unit builds the picture that lets you see every solution at once. Later units in this chapter build on that picture.

**Prerequisites we need first, and why:**

- **Signed numbers on the number line** (ch00.it01): positive goes one way from 0, negative the other, and absolute value is distance from 0. We need this because each direction on the new picture is a number line.
- **Equality and solution sets** (ch02.it03): a solution is a number that makes an equation true, and the solution set is all such numbers. We need this because the new idea is a solution set for two unknowns.
- **Solving linear equations** (ch03.it02): undo operations from the outside in, doing the same thing to both sides. We need this because finding intercepts reduces to solving a one-unknown equation.
- **Verification by substitution**: replace each letter by a number, using parentheses, and see if the equation stays true. We need this because every membership test in this unit is that move.

**Three new ideas, each needing the one before it:** ordered pairs → the graph as the set of all solutions → intercepts.

> [!question] Entry Prediction  
> Two numbers are written as a pair in a fixed order: (first, second). The rule is: *the second number is 1 more than the first.*
>
> 1. How many different pairs follow this rule: exactly one, a few, or endlessly many?
> 2. Does the pair (3, 2) follow the rule? Does (2, 3)?
>
> Commit to answers before reading on.

> [!check]- Answer & Why
>
> 1. **Endlessly many.** You may choose the first number freely (0, −5, 2.5, anything), and the rule then forces the second number. Each choice gives a new pair. This differs from an equation like $2x + 1 = 7$, where one unknown is pinned down to one value.
> 2. **(2, 3) follows the rule** because $3 = 2 + 1$. **(3, 2) does not**, because $2 \ne 3 + 1$. The same two numbers in the opposite order give a different answer, so order matters.

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: giving directions on a street grid

You stand at a starting corner. "Walk 3 blocks east, then 2 blocks north" lands you at one spot. "Walk 2 blocks east, then 3 blocks north" lands you somewhere else. So a location is described by **two moves, in a fixed order**: first sideways, then up/down.

Make the moves signed, as with addition as signed movement. East is positive and west is negative. North is positive and south is negative.

#### Step 2. Representational: the coordinate plane

Draw a horizontal number line, the **x-axis**, and a vertical number line, the **y-axis**. They cross at 0 on both. The crossing point is the **origin**.

An **ordered pair** $(a, b)$ is two numbers in a fixed order. Each number is a **coordinate**. The first coordinate $a$ is the signed horizontal move from the origin, and the second coordinate $b$ is the signed vertical move. The pair names exactly one point.

| Ordered pair | Horizontal move from origin | Vertical move from origin |
| --- | --- | --- |
| $(3, 2)$ | 3 right | 2 up |
| $(2, 3)$ | 2 right | 3 up |
| $(-2, 1)$ | 2 left | 1 up |
| $(0, -4)$ | none | 4 down |
| $(0, 0)$ | none | none (the origin) |

The sign gives the direction, and the absolute value gives the distance.

> [!question] Checkpoint  
> Describe the moves from the origin to $(-3, 0)$ and to $(0, 4)$. What do the two points have in common?

> [!check]- Answer & Why  
> $(-3, 0)$ is 3 units left and no vertical move. $(0, 4)$ is 4 units up and no horizontal move. In both, one coordinate is 0, so you never leave an axis: the first point sits on the x-axis and the second on the y-axis. We will use this fact for intercepts.

#### Step 3. Equations with two unknowns have pairs as solutions

Take $y = x + 1$. To test a pair, the first coordinate replaces $x$ and the second replaces $y$. Parentheses keep the replacement clear.

| Pair $(x, y)$ | Replace into $y = x + 1$ | True? |
| --- | --- | --- |
| $(2, 3)$ | $3 = (2) + 1 = 3$ | yes |
| $(3, 2)$ | $2 = (3) + 1 = 4$ | no |
| $(0, 1)$ | $1 = (0) + 1 = 1$ | yes |
| $(-4, -3)$ | $-3 = (-4) + 1 = -3$ | yes |
| $(2.5,\ 3.5)$ | $3.5 = (2.5) + 1 = 3.5$ | yes |

A **solution** of an equation with two unknowns is an ordered pair that makes it true. The **solution set** is all such pairs. It is endless, because any number may be chosen for $x$ and then $y = x + 1$ is determined.

#### Step 4. Abstract: the graph

The **graph** of an equation is the set of all points whose coordinates are solutions. It is the solution set drawn on the plane.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 330" width="100%" style="max-width:440px" role="img" aria-label="Coordinate plane with the graph of y = x + 1, its two intercepts, and one non-solution point (svg_diagram)">  
<title>Graph of y = x + 1 with intercepts and a non-solution point (svg_diagram)</title>  
<rect x="20" y="20" width="360" height="288" fill="url(#grid27)" stroke="currentColor" stroke-opacity="0.15" />  
<line x1="20" y1="200" x2="380" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="200" y1="20" x2="200" y2="308" stroke="currentColor" stroke-width="1.5" />  
<line x1="56" y1="308" x2="344" y2="20" stroke="`#1a73e8`" stroke-width="2" />  
<circle cx="56" cy="308" r="4" fill="`#1a73e8`" />  
<circle cx="92" cy="272" r="4" fill="`#1a73e8`" />  
<circle cx="128" cy="236" r="4" fill="`#1a73e8`" />  
<circle cx="236" cy="128" r="4" fill="`#1a73e8`" />  
<circle cx="272" cy="92" r="4" fill="`#1a73e8`" />  
<circle cx="308" cy="56" r="4" fill="`#1a73e8`" />  
<circle cx="344" cy="20" r="4" fill="`#1a73e8`" />  
<circle cx="164" cy="200" r="6" fill="`#e8710a`" />  
<circle cx="200" cy="164" r="6" fill="`#e8710a`" />  
<circle cx="308" cy="128" r="5" fill="none" stroke="`#d93025`" stroke-width="2" />  
<g font-family="sans-serif" font-size="10" fill="currentColor">  
<text x="56" y="214" text-anchor="middle">−4</text>  
<text x="92" y="214" text-anchor="middle">−3</text>  
<text x="128" y="214" text-anchor="middle">−2</text>  
<text x="164" y="214" text-anchor="middle">−1</text>  
<text x="236" y="214" text-anchor="middle">1</text>  
<text x="272" y="214" text-anchor="middle">2</text>  
<text x="308" y="214" text-anchor="middle">3</text>  
<text x="344" y="214" text-anchor="middle">4</text>  
<text x="192" y="214" text-anchor="end">0</text>  
<text x="192" y="24" text-anchor="end">5</text>  
<text x="192" y="60" text-anchor="end">4</text>  
<text x="192" y="96" text-anchor="end">3</text>  
<text x="192" y="132" text-anchor="end">2</text>  
<text x="192" y="168" text-anchor="end">1</text>  
<text x="192" y="240" text-anchor="end">−1</text>  
<text x="192" y="276" text-anchor="end">−2</text>  
<text x="192" y="312" text-anchor="end">−3</text>  
</g>  
<g font-family="sans-serif" font-size="12" font-style="italic" fill="currentColor">  
<text x="370" y="192">x</text>  
<text x="208" y="32">y</text>  
</g>  
<g font-family="sans-serif" font-size="11" fill="currentColor">  
<text x="264" y="88" text-anchor="end">(2, 3)</text>  
<text x="158" y="190" text-anchor="end" fill="`#e8710a`">(−1, 0)</text>  
<text x="208" y="182" fill="`#e8710a`">(0, 1)</text>  
<text x="316" y="132" fill="`#d93025`">(3, 2)</text>  
</g>  
</svg>

*Blue dots are solutions of $y = x + 1$. Orange dots are where the graph meets an axis. The hollow red circle $(3, 2)$ is **not** a solution. The graph continues past the frame.*

The picture comes out straight. Why it does so is a question for a later unit. For now, rely only on the equation to decide membership.

**The membership rule** (an if-and-only-if statement): a point $(a, b)$ is on the graph **if and only if** replacing $x$ by $a$ and $y$ by $b$ makes the equation true.

```mermaid
flowchart TD
  A["Given an equation and a point (a, b)"] --> B["Replace x with a and y with b, using parentheses"]
  B --> C["Evaluate the left side and the right side"]
  C --> D{"Are the two sides equal?"}
  D -->|"Yes"| E["The point is on the graph"]
  D -->|"No"| F["The point is not on the graph"]
```

#### Worked Example A. Is a point on the graph of $2x + 3y = 12$?

**Test $(3, 2)$.**

1. Assign: $x = 3$, $y = 2$. *(Reason: the first coordinate belongs to $x$, the second to $y$.)*
2. Replace: $2(3) + 3(2)$. *(Reason: parentheses keep each multiplication visible.)*
3. Evaluate: $6 + 6 = 12$. *(Reason: multiply first, then add.)*
4. Compare: $12 = 12$ is true, so $(3, 2)$ **is** on the graph. *(Reason: the graph is the set of solutions.)*

**Test $(4, 1)$.** $2(4) + 3(1) = 8 + 3 = 11$, and $11 \neq 12$. So $(4, 1)$ is **not** on the graph. "Close" does not count, because equality is exact.

**Test $(2, 3)$.** $2(2) + 3(3) = 4 + 9 = 13 \neq 12$. Swapping the coordinates of $(3, 2)$ gave a non-solution, so order matters.

> [!question] Faded Example 1  
> Is $(9, -2)$ on the graph of $2x + 3y = 12$? Fill in the blanks.
>
> 1. Assign: $x = \_\_$, $y = \_\_$.
> 2. Replace: $2(\_\_) + 3(\_\_)$.
> 3. Evaluate: $\_\_ + \_\_ = \_\_$.
> 4. Compare with 12 and conclude.

> [!check]- Answer & Why  
> $x = 9$, $y = -2$. Replace: $2(9) + 3(-2)$. Evaluate: $18 + (-6) = 12$. Since $12 = 12$, the point **is** on the graph. The parentheses around $-2$ matter: they keep the negative sign attached to the number during multiplication.

#### Step 5. Intercepts

Your checkpoint showed that a point on an axis has one coordinate equal to 0. An **intercept** is a point where the graph meets an axis.

| Name | Meets which axis | Known coordinate | Procedure |
| --- | --- | --- | --- |
| **x-intercept** | x-axis | $y = 0$ | Replace $y$ by 0, solve for $x$. Answer: $(x, 0)$. |
| **y-intercept** | y-axis | $x = 0$ | Replace $x$ by 0, solve for $y$. Answer: $(0, y)$. |

We always write the full ordered pair, so the order of the coordinates is never in doubt.

#### Worked Example B. Intercepts of $y = x + 1$

**x-intercept** (set $y = 0$):

1. $0 = x + 1$. *(Reason: on the x-axis, the vertical coordinate is 0.)*
2. $-1 = x$. *(Reason: subtract 1 from both sides, undoing the "+1".)*
3. The point is $(-1, 0)$. *(Reason: the answer is a point, so we restore the 0 as the second coordinate.)*
4. Check: $0 = (-1) + 1$, which is true.

**y-intercept** (set $x = 0$): $y = (0) + 1 = 1$, so the point is $(0, 1)$. Check: $1 = (0) + 1$, true.

These are the orange dots in the diagram.

#### Worked Example C. Intercepts of $2x + 3y = 12$

**x-intercept** (set $y = 0$):

1. $2x + 3(0) = 12$. *(Reason: replace $y$ by 0.)*
2. $2x + 0 = 12$, so $2x = 12$. *(Reason: $3(0) = 0$.)*
3. $x = 6$. *(Reason: divide both sides by 2.)*
4. The point is $(6, 0)$.

**y-intercept** (set $x = 0$): $2(0) + 3y = 12$ gives $3y = 12$, so $y = 4$, and the point is $(0, 4)$.

**Verify:** $2(6) + 3(0) = 12$ ✓ and $2(0) + 3(4) = 12$ ✓.

> [!question] Faded Example 2  
> Find both intercepts of $x - 2y = 8$.
>
> - x-intercept: replace $y$ by 0 and get $x - 2(\_\_) = 8$, so $x = \_\_$. The point is $(\_\_, 0)$.
> - y-intercept: replace $x$ by 0 and get $\_\_ - 2y = 8$, so $y = \_\_$. The point is $(0, \_\_)$.

> [!check]- Answer & Why  
> x-intercept: $x - 2(0) = 8$ gives $x = 8$, so $(8, 0)$. y-intercept: $0 - 2y = 8$ gives $-2y = 8$. Dividing both sides by $-2$ reverses nothing here because we are solving an equation, not an inequality, and gives $y = -4$. So the point is $(0, -4)$. Check: $8 - 2(0) = 8$ ✓ and $0 - 2(-4) = 8$ ✓. The negative intercept sits below the x-axis, as the sign says.

> [!question] Faded Example 3 (almost unassisted)  
> Find both intercepts of $3x - y = 6$ and verify each by substitution.

> [!check]- Answer & Why  
> x-intercept: $3x - 0 = 6$, so $x = 2$ and the point is $(2, 0)$. y-intercept: $3(0) - y = 6$, so $-y = 6$ and $y = -6$. The point is $(0, -6)$. Check: $3(2) - 0 = 6$ ✓ and $3(0) - (-6) = 6$ ✓. Note that $-y = 6$ means $y$ is the opposite of 6.

### First-Principles Mechanism & Misconceptions

#### Why "replace and compare" decides membership

The chain is: the graph is *defined* as the set of points whose coordinates are solutions. A point is nothing more than a pair of numbers located by two signed moves. An equation is either true or false for a given pair. So "is the point on the graph?" and "is the equation true for this pair?" are the same question. Nothing is drawn that is not a solution, and no solution is left out.

#### Why intercepts use a zero

A point on the x-axis has made no vertical move, so its second coordinate is 0. If it is also on the graph, it must satisfy the equation. Replacing $y$ by 0 leaves a one-unknown equation, which you already know how to solve. The same reasoning works for the y-axis with $x = 0$.

#### Misconception 1: "A graph is a picture of the physical scene"

**Predict.** A balloon rises straight up. Its height $h$ in meters, $t$ seconds after release, is $h = 2t$. If you graph this with $t$ on the horizontal axis and $h$ on the vertical axis, do you expect a vertical stripe, like the balloon's path?

> [!question] Commit to an answer  
> Will the graph be a vertical stripe? Write one sentence on why or why not.

> [!check]- Answer & Why  
> No. The graph includes the points $(0, 0)$, $(1, 2)$, $(2, 4)$ and $(3, 6)$, which move to the right as $t$ grows, even though the balloon never moves sideways. The horizontal coordinate records *time*, not sideways distance.

**Refute.** Each point is a record of the form "at this time, this height." The axes measure *quantities*, not directions in the scene. Only pairs with $t \ge 0$ fit the story, yet the equation itself accepts any numbers. So the equation and the scene are different things.

**Repair.** Before reading a graph, ask: "What does the horizontal number stand for? What does the vertical number stand for?" Do not ask "What does it look like?"

#### Misconception 2: "Only the plotted points belong to the graph"

**Predict.** For $y = x + 1$ we drew dots only at whole-number $x$ values. Is $(0.5, 1.5)$ on the graph? Is $(100, 101)$?

> [!question] Commit to an answer  
> Decide for each point, using the membership rule, not the picture.

> [!check]- Answer & Why  
> Both are on the graph: $1.5 = (0.5) + 1$ and $101 = (100) + 1$. Nobody drew either dot, but membership is decided by the equation.

**Refute.** A drawing can show only finitely many dots, but the solution set is endless. Between any two dots there are more solutions with fraction or decimal $x$ values. The reverse also holds: $(2, 3.1)$ may look close to the picture, yet $3.1 \ne 2 + 1$, so it is **not** on the graph.

**Repair.** Treat the dots as samples of the solution set. The equation is the authority.

### Contrasting Cases

Same procedure, different outcomes:

| Case | Equation | Set $y = 0$ | Set $x = 0$ | Intercepts |
| --- | --- | --- | --- | --- |
| A | $2x + 3y = 12$ | $2x = 12$, so $x = 6$ | $3y = 12$, so $y = 4$ | $(6, 0)$ and $(0, 4)$: two different points |
| B | $x + y = 0$ | $x + 0 = 0$, so $x = 0$ | $0 + y = 0$, so $y = 0$ | Both are $(0, 0)$: one point serves as both |
| C | $y = 3$ | $0 = 3$, which is false (a contradiction) | $y = 3$ | **No** x-intercept; y-intercept $(0, 3)$ |
| **Non-example** | $(3, 2)$ on $2x + 3y = 12$ | n/a | n/a | On the graph, but **not** an intercept, because neither coordinate is 0 |

**What changes and what stays the same.** The procedure never changes. In Case C, the equation says $y$ is always 3, so the graph never reaches height 0, and the false equation $0 = 3$ reports exactly that. Being on the graph is necessary but not enough to be an intercept: an intercept must also lie on an axis.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why finding an x-intercept lets you replace $y$ by 0.

> [!check]- Answer & Why  
> A point on the x-axis has made no vertical move from the origin, so its second coordinate is 0. An x-intercept is on both the graph and the x-axis, so it satisfies the equation *and* has $y = 0$. Replacing $y$ by 0 leaves one unknown, $x$, which you can solve.

> [!question] 2. Discrimination  
> Which of these points are on the graph of $3x - y = 5$: $(2, 1)$, $(1, 2)$, $(0, -5)$, $(-1, -8)$? Which one is an intercept?

> [!check]- Answer & Why  
> $(2,1)$: $3(2) - 1 = 5$ ✓. $(1,2)$: $3(1) - 2 = 1 \ne 5$ ✗. $(0,-5)$: $3(0) - (-5) = 5$ ✓. $(-1,-8)$: $3(-1) - (-8) = -3 + 8 = 5$ ✓. So three are on the graph. Only $(0, -5)$ has a zero coordinate, so it is the y-intercept. The others are on the graph but are not intercepts.

> [!question] 3. Novel transfer  
> The graph of $2x + 3y = k$ passes through $(4, -1)$, where $k$ is a fixed number. Find $k$, then find both intercepts.

> [!check]- Answer & Why  
> Since $(4, -1)$ is on the graph, replacing gives $k = 2(4) + 3(-1) = 8 - 3 = 5$. So the equation is $2x + 3y = 5$. x-intercept: $2x = 5$, so $x = \tfrac{5}{2}$ and the point is $\left(\tfrac{5}{2}, 0\right)$. y-intercept: $3y = 5$, so $y = \tfrac{5}{3}$ and the point is $\left(0, \tfrac{5}{3}\right)$. Check: $2\cdot\tfrac52 = 5$ ✓ and $3\cdot\tfrac53 = 5$ ✓. The letter $k$ acts as a fixed number, and membership of a known point determines it.

> [!question] 4. Boundary case  
> Does the graph of $x = -2$ have an x-intercept? A y-intercept? Describe all points on this graph.

> [!check]- Answer & Why  
> The graph is all pairs $(-2, y)$ for any $y$. x-intercept: set $y = 0$, giving the pair $(-2, 0)$, which satisfies $x = -2$, so the x-intercept is $(-2, 0)$. y-intercept: set $x = 0$, giving $0 = -2$, which is false, so there is **no** y-intercept. This mirrors Case C: the first coordinate is stuck at $-2$, so the graph never reaches the y-axis.

> [!question] 5. Spiral link (number line and solution sets)  
> First solve the one-unknown equation $2x + 1 = 0$, as in earlier units. Then find the x-intercept of $y = 2x + 1$. What do you notice? Where does the solution sit on the number line, and where does the intercept sit on the plane?

> [!check]- Answer & Why  
> Solving $2x + 1 = 0$: subtract 1 from both sides to get $2x = -1$, then divide by 2 to get $x = -\tfrac12$. For the x-intercept of $y = 2x + 1$, set $y = 0$ and get $0 = 2x + 1$, which is the same equation, so $x = -\tfrac12$ and the point is $\left(-\tfrac12, 0\right)$. On the number line, $-\tfrac12$ sits half a unit to the left of 0, at distance $\tfrac12$. On the plane, the intercept sits at that same place along the x-axis, because the x-axis *is* that number line. The solution of the one-unknown equation is the first coordinate of the x-intercept.

### Retention Anchors

**Primitives**

- An **ordered pair** $(a, b)$ is a signed horizontal move $a$, then a signed vertical move $b$. Order matters.
- A **solution** of a two-unknown equation is an ordered pair that makes it true.
- The **graph** is the set of all points whose coordinates are solutions.
- An **x-intercept** has the form $(x, 0)$ and a **y-intercept** has the form $(0, y)$.

**Causal edges**

- Graph = solution set ⟹ "on the graph" means "the equation is true for this pair" (if and only if).
- Point on the x-axis ⟹ $y = 0$ ⟹ a one-unknown equation ⟹ solve it. The y-axis works the same way with $x = 0$.
- A false result like $0 = 3$ ⟹ no intercept of that kind exists.

**Refuted misconceptions**

- *A graph is a picture of the scene.* No: each point records a pair of quantities, and the axes are quantities, not physical directions.
- *Only the plotted dots belong.* No: dots are samples, and the equation decides membership.
