## Two Equations, Two Unknowns

### Advance Organizer

**Goal.** By the end you will be able to do two things:

1. Sketch two lines and predict whether they share one point, no point, or every point.
2. Compute that shared point by hand with two methods, **substitution** and **elimination**.

**What you already have.**

- From *Solving One Linear Equation*: you can isolate an unknown with inverse operations and confirm the result by substituting it back.
- From *Points, Axes, and Lines*: an ordered pair $(x, y)$ is a point, and the line of an equation is the picture of every pair that makes the equation true.

**Four new ideas, in plain words.**

- **Simultaneous solution:** an ordered pair that makes *both* equations true at the same time ("simultaneous" means "at once").
- **Substitution method:** use one equation to say what an unknown equals, then swap that into the other equation.
- **Elimination method:** combine the two equations so one unknown cancels out ("eliminate" means "remove").
- **Zero or infinitely many solutions:** sometimes no pair works, and sometimes every pair on a line works.

**When this applies.** Both equations look like (number)$x$ + (number)$y$ = (number). The number multiplying an unknown is its **coefficient**. These are called **linear** equations because their pictures are straight lines.

> [!question] Entry Prediction  
> Two equations share the same two unknowns:
>
> $x + y = 10$ and $x + y = 12$
>
> How many ordered pairs $(x, y)$ make **both** true at once: none, exactly one, or infinitely many? Commit to a guess, and say what the two lines would look like.
>
> > [!check]- Answer & Why  
> > **None.** One pair of numbers cannot add up to 10 and to 12 at the same time.
> >
> > Each equation alone has infinitely many solutions, such as $(10,0)$, $(5,5)$ and $(4,6)$ for the first. So each one is a whole line. These two lines run in the same direction but sit in different places, so they never meet.
> >
> > The lesson is that "two equations, two unknowns" does *not* promise exactly one answer. The rest of this unit shows when it does, and how to tell before you compute.

### Conceptual Why + Worked Example

#### Why the answer must sit on both lines

Start with a concrete puzzle: *two numbers add to 10, and the first is 2 more than the second*. In symbols:

$$
(1)\; x + y = 10 \qquad (2)\; x - y = 2
$$

List some pairs that satisfy (1) and see what $x - y$ does for each:

| $x$ | $y$ | $x + y$ (always 10) | $x - y$ |
| --- | --- | --- | --- |
| 10 | 0 | 10 | 10 |
| 8 | 2 | 10 | 6 |
| 7 | 3 | 10 | 4 |
| **6** | **4** | 10 | **2** |
| 5 | 5 | 10 | 0 |

Only $(6, 4)$ gives $x - y = 2$. It lies on the line of (1) because $6 + 4 = 10$, and on the line of (2) because $6 - 4 = 2$. So a simultaneous solution is a point that lies on both lines at once, which means a point where the lines meet.

Two different straight lines can share at most one point. That leaves only three pictures:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 265" width="100%" role="img" aria-label="(svg_diagram) Three ways two lines can meet" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Three ways two lines can meet: cross once, run parallel, or coincide</title>  
<g fill="currentColor" stroke="currentColor">  
<g transform="translate(0,0)">  
<line x1="10" y1="115" x2="210" y2="115" stroke-width="1" opacity="0.5" />  
<line x1="110" y1="10" x2="110" y2="220" stroke-width="1" opacity="0.5" />  
<text x="214" y="119" stroke="none">x</text>  
<text x="114" y="16" stroke="none">y</text>  
<line x1="30" y1="190" x2="190" y2="40" stroke="`#2b6cb0`" stroke-width="3" />  
<line x1="30" y1="40" x2="190" y2="150" stroke="`#c53030`" stroke-width="3" />  
<circle cx="122" cy="104" r="5" stroke="none" />  
<text x="192" y="36" fill="`#2b6cb0`" stroke="none">(1)</text>  
<text x="192" y="164" fill="`#c53030`" stroke="none">(2)</text>  
<text x="110" y="250" text-anchor="middle" stroke="none">Cross: exactly 1 solution</text>  
</g>  
<g transform="translate(240,0)">  
<line x1="10" y1="115" x2="210" y2="115" stroke-width="1" opacity="0.5" />  
<line x1="110" y1="10" x2="110" y2="220" stroke-width="1" opacity="0.5" />  
<text x="214" y="119" stroke="none">x</text>  
<text x="114" y="16" stroke="none">y</text>  
<line x1="30" y1="190" x2="190" y2="90" stroke="`#2b6cb0`" stroke-width="3" />  
<line x1="30" y1="130" x2="190" y2="30" stroke="`#c53030`" stroke-width="3" />  
<text x="192" y="94" fill="`#2b6cb0`" stroke="none">(1)</text>  
<text x="192" y="30" fill="`#c53030`" stroke="none">(2)</text>  
<text x="110" y="250" text-anchor="middle" stroke="none">Parallel: 0 solutions</text>  
</g>  
<g transform="translate(480,0)">  
<line x1="10" y1="115" x2="210" y2="115" stroke-width="1" opacity="0.5" />  
<line x1="110" y1="10" x2="110" y2="220" stroke-width="1" opacity="0.5" />  
<text x="214" y="119" stroke="none">x</text>  
<text x="114" y="16" stroke="none">y</text>  
<line x1="30" y1="190" x2="190" y2="90" stroke="`#2b6cb0`" stroke-width="7" opacity="0.45" />  
<line x1="30" y1="190" x2="190" y2="90" stroke="`#c53030`" stroke-width="2" stroke-dasharray="6 5" />  
<text x="150" y="70" stroke="none">(1) and (2)</text>  
<text x="110" y="250" text-anchor="middle" stroke="none">Same line: infinitely many</text>  
</g>  
</g>  
</svg>

**Parallel** means "running in the same direction, never meeting." The third picture happens when both equations describe the same line, so every point on it is shared.

#### Why each method is allowed

- **Substitution** works because if $y$ and $2x - 1$ are the same number, swapping one for the other cannot change whether an equation is true.
- **Elimination** works because of the balance idea. If $A = B$ and $C = D$, then adding equal amounts to equal amounts gives $A + C = B + D$. You may add the left sides together and the right sides together and the result is still true.

#### Worked Example 1: Elimination

System: $(1)\; x + y = 10$, $(2)\; x - y = 2$.

**Step 0, sketch and predict.**

- Line (1) passes through $(10, 0)$ and $(0, 10)$, so $y$ falls as $x$ grows.
- Line (2) passes through $(2, 0)$ and $(0, -2)$, so $y$ rises as $x$ grows.
- They run in different directions, so they cross exactly once. **Prediction: one solution.**

**Step 1, add the equations.** Add left to left and right to right:

$$
(x + y) + (x - y) = 10 + 2
$$

*Why:* equal amounts added to equal amounts stay equal.

**Step 2, simplify with like terms.** The $y$ and $-y$ cancel, which is the elimination. That leaves $2x = 12$.

**Step 3, solve the one-unknown equation.** Divide both sides by 2 to get $x = 6$.

**Step 4, back-substitute.** This means putting the found value into an original equation. In (1), $6 + y = 10$, so $y = 4$.

**Step 5, check in both equations.** $6 + 4 = 10$ ✓ and $6 - 4 = 2$ ✓.

The solution is $(6, 4)$, the same pair the table found.

#### Worked Example 2: Substitution

System: $(1)\; y = 2x - 1$, $(2)\; 3x + y = 14$.

**Step 0, sketch and predict.**

- Line (1) passes through $(0,-1)$ and $(1,1)$, so it rises.
- Line (2) passes through $(0,14)$ and $(2,8)$, so it falls.
- Different directions mean one crossing. **Prediction: one solution.**

**Step 1, swap.** Equation (1) already says what $y$ equals, so replace $y$ in (2) with $2x - 1$. Put it in brackets so the whole expression travels together:

$$
3x + (2x - 1) = 14
$$

*Why:* $y$ and $2x - 1$ are the same number, so the swap keeps (2) true.

**Step 2, simplify.** Like terms give $5x - 1 = 14$.

**Step 3, solve.** Add 1 to both sides to get $5x = 15$, then divide by 5 to get $x = 3$.

**Step 4, back-substitute.** Use (1): $y = 2(3) - 1 = 5$.

**Step 5, check in both.** (1): $5 = 6 - 1$ ✓. (2): $9 + 5 = 14$ ✓.

The solution is $(3, 5)$.

#### Choosing a method

```mermaid
flowchart TD
    A["Two equations in x and y"] --> B["Sketch: find two points on each line"]
    B --> C{"Predict: cross, parallel, or same line?"}
    C --> D{"Is one unknown already alone on one side?"}
    D -->|yes| E["Substitution: swap it into the OTHER equation"]
    D -->|no| F["Elimination: scale so one unknown has opposite amounts, then add"]
    E --> G{"What is left?"}
    F --> G
    G -->|"x equals a number"| H["Back-substitute for y, then check BOTH equations"]
    G -->|"0 equals 0"| I["Same line: infinitely many solutions"]
    G -->|"0 equals a nonzero number"| J["Parallel: no solution"]
```

### Faded Example

> [!question] Faded Example: Elimination with scaling  
> System: $(1)\; 3x + 2y = 16$, $(2)\; x - y = 2$. Fill every blank $\square$ before opening the answer.
>
> 1. **Sketch.** Line (2) passes through $(2, 0)$ and $(4, \square)$. Line (1) passes through $(0, 8)$ and $(4, \square)$. Prediction: $\square$ solution(s).
> 2. **Match.** Adding (1) and (2) as they stand gives $4x + y = 18$, which still has both unknowns. Multiply **every term** of (2) by 2: $2x - 2y = \square$.
> 3. **Add** this new equation to (1): $(3x + 2y) + (2x - 2y) = 16 + \square$, so $\square x = \square$.
> 4. **Solve:** $x = \square$.
> 5. **Back-substitute** into (2): $\square - y = 2$, so $y = \square$.
> 6. **Check** the pair in both original equations.
>
> > [!check]- Answer & Why
> >
> > 1. $(4, 2)$ on line (2) since $4 - 2 = 2$. $(4, 2)$ on line (1) since $12 + 4 = 16$. **One solution.** Both lines pass through $(4,2)$, so that is already the meeting point.
> > 2. $2x - 2y = 4$. Every term gets multiplied, including the right side. This keeps the balance and uses the distributive property.
> > 3. $16 + 4 = 20$, so $5x = 20$. The $2y$ and $-2y$ cancel, which is why you scaled by 2.
> > 4. $x = 4$.
> > 5. $4 - y = 2$, so $y = 2$.
> > 6. $3(4) + 2(2) = 16$ ✓ and $4 - 2 = 2$ ✓.
> >
> > The solution is $(4, 2)$, matching the sketch.

### Boundary Conditions & Failure Modes

#### When elimination or substitution ends in a surprise

Sometimes **all** the unknowns vanish. What is left tells you which picture you are in:

| Picture | Where the algebra ends | Count |
| --- | --- | --- |
| Lines cross | $x = $ a number | exactly 1 |
| Parallel | $0 = $ a nonzero number (false) | 0 |
| Same line | $0 = 0$ (always true) | infinitely many |

**Same line.** For $x + y = 10$ and $2x + 2y = 20$, multiply (1) by $-2$ to get $-2x - 2y = -20$, then add (2):

$$
0 = 0
$$

The second equation is the first with every term doubled, so it adds no new information. Every pair $(x, 10 - x)$ works. For example $(3, 7)$ gives $6 + 14 = 20$ ✓.

**Parallel.** For $x + y = 10$ and $2x + 2y = 24$, the same steps give $0 = 4$. That is false, so no pair works. The second equation is really $x + y = 12$ in disguise.

Read $0 = 0$ and $0 = 4$ as *answers*, not as arithmetic mistakes.

#### Common failures

| Mistake | What goes wrong | Fix |
| --- | --- | --- |
| Stopping after finding $x$ | The answer is an ordered **pair** | Back-substitute to get $y$ |
| Scaling only one term, or only the left side | Breaks the balance | Multiply every term on both sides |
| Subtracting equations but flipping only the first sign of the second | $(3x + 2y) - (x - y)$ is $3x + 2y - x + y$ | Distribute the minus over every term |
| Checking in only one equation | $(2, 8)$ satisfies $x + y = 10$ but $2 - 8 = -6 \neq 2$ | Check in **both** originals |
| Substituting $y = 2x - 1$ back into itself | You get $2x - 1 = 2x - 1$, true for everything, so no information | Swap into the *other* equation |
| Assuming "two equations, two unknowns" means one answer | Misses the parallel and same-line cases | Sketch first, and watch for $0 = \ldots$ |

**Limit of this unit.** If an unknown is raised to a power like $x^2$, or two unknowns are multiplied together, the picture is a curve. Then "at most one shared point" no longer holds, and these steps need extending.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Solve $(1)\; 3x + y = 5$, $(2)\; x + 2y = 0$.
>
> First find two points on each line and predict how many solutions there are. Then compute with either method, and check in both equations.
>
> > [!check]- Answer & Why  
> > **Predict.**
> >
> > - Line (1) passes through $(0, 5)$ and $(1, 2)$, so it falls steeply.
> > - Line (2) passes through $(0, 0)$ and $(2, -1)$, so it falls gently.
> > - Different directions mean they cross once.
> >
> > **Substitution.**
> >
> > - From (1), $y = 5 - 3x$.
> > - Put that into (2): $x + 2(5 - 3x) = 0$, so $x + 10 - 6x = 0$, so $-5x = -10$ and $x = 2$.
> > - Then $y = 5 - 6 = -1$.
> >
> > **Elimination.**
> >
> > - Multiply (1) by 2 to get $6x + 2y = 10$.
> > - Subtract (2) from it, distributing the minus over every term: $5x = 10$, so $x = 2$. This agrees with substitution.
> >
> > **Check.** (1): $6 + (-1) = 5$ ✓. (2): $2 + 2(-1) = 0$ ✓.
> >
> > The solution is $(2, -1)$.

> [!question] Transfer: receipts that may disagree  
> A shop's receipts say that 2 teas and 1 cake cost 150 pesos, and that 4 teas and 2 cakes cost 320 pesos. Let $t$ be the price of a tea and $k$ the price of a cake.
>
> (a) Predict, then test, whether any prices $(t, k)$ fit both receipts.  
> (b) What changes if the second receipt says 300 pesos instead?
>
> > [!check]- Answer & Why  
> > **(a)** The equations are $2t + k = 150$ and $4t + 2k = 320$.
> >
> > - Doubling the first gives $4t + 2k = 300$.
> > - Subtracting this from the second gives $0 = 20$, which is false.
> > - **No prices fit.** The lines are parallel, and the receipts contradict each other (one is probably misrecorded).
> >
> > **(b)** The second equation becomes the first doubled, so elimination gives $0 = 0$.
> >
> > - The lines coincide, so there are infinitely many consistent prices. Any tea price $t$ with $k = 150 - 2t$ works, for example $t = 40, k = 70$ or $t = 50, k = 50$.
> > - The receipts agree but do not pin the prices down. You would need a differently shaped third receipt, such as 1 tea and 3 cakes.

### Retention Anchors

**Decision triggers**

- Two equations, two unknowns: sketch first by finding two points on each line, then predict one, zero, or infinitely many.
- An unknown is already alone on one side: **substitute** it into the *other* equation.
- Otherwise: scale whole equations until one unknown has opposite amounts, then **add**.
- When the unknowns vanish: $0 = 0$ means same line, and $0 = $ a nonzero number means parallel.

**Invariants**

- A simultaneous solution lies on **both** lines, so every step must keep both equations balanced.
- Two different lines meet in 0 or 1 points, or are the same line. The count is never exactly two.
- A solution is an ordered pair, and it is only confirmed after checking **both** original equations.

**Error traps**

- Stopping at $x$.
- Scaling only part of an equation.
- Dropping a minus sign when subtracting.
- Substituting into the equation the expression came from.
- Treating $0 = 4$ as a mistake instead of "no solution".

**Spiral link.** Everything here rests on one idea from *Points, Axes, and Lines*: an equation's line is the set of all pairs that satisfy it. Solving two equations together is just asking where two such sets overlap.

The next unit moves from lines and equations to measuring shapes.
