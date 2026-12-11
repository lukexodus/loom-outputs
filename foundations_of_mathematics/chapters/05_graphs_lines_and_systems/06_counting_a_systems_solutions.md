## Counting a System's Solutions

### Advance Organizer

You can already graph a line, write its equation, and solve a system by substitution or elimination. This unit adds a step to do **before** solving: work out how many answers to expect.

| You already know | One-sentence refresher |
| --- | --- |
| Equations of lines (ch05.it04) | In $y = mx + b$, the slope $m$ is the change in $y$ for each 1-unit increase in $x$, and $b$ is the value of $y$ when $x = 0$ (the $y$-intercept). |
| Systems (ch05.it05) | A **system** here is two equations that must both be true, and a **solution** is an ordered pair $(x, y)$ that makes both true. |
| One, none, or every number (ch03.it03) | An equation in one unknown can be true for one value (conditional), for no value (contradiction), or for every value (identity). |

**The problem this solves:** sometimes solving gives a strange line such as $0 = 18$ or $0 = 0$. You will be able to say why that happens and see it coming.

Throughout this unit, each equation describes a straight line. In the form $Ax + By = C$, this means $A$ and $B$ are not both $0$.

> [!question] Entry Prediction  
> Three pairs of water tanks are filling. $V$ is the volume in litres after $t$ minutes.
>
> - Tank A: $V = 5t + 20$
> - Tank B: $V = 8t + 8$
> - Tank C: $V = 5t + 8$
> - Tank D: $2V = 10t + 40$
>
> For each pair (A and B, A and C, A and D), at how many moments do the two tanks hold the same volume? Assume they keep filling, and write down your three guesses.

> [!check]- Answer & Why
>
> - **A and B: one moment.** A starts 12 L ahead, and B gains 3 L on it every minute, so B catches up once, at $t = 4$.
> - **A and C: never.** Both gain 5 L per minute, so A stays 12 L ahead.
> - **A and D: every moment.** Dividing both sides of D's equation by 2 gives $V = 5t + 20$, which is A's rule.
>
> If you guessed "once" for all three, keep that guess in mind. The rest of the unit tests it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: watch the gap

| $t$ (min) | A | B | C | D | A − B | A − C | A − D |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 8 | 8 | 20 | 12 | 12 | 0 |
| 1 | 25 | 16 | 13 | 25 | 9 | 12 | 0 |
| 2 | 30 | 24 | 18 | 30 | 6 | 12 | 0 |
| 3 | 35 | 32 | 23 | 35 | 3 | 12 | 0 |
| 4 | 40 | 40 | 28 | 40 | **0** | 12 | 0 |
| 5 | 45 | 48 | 33 | 45 | −3 | 12 | 0 |

The last three columns are **gaps**. Two tanks match exactly when their gap is $0$.

- The A − B gap changes by $-3$ each minute, so it passes through $0$ once.
- The A − C gap never changes and is not $0$.
- The A − D gap never changes and is already $0$.

#### Representational: three pictures

Each tank rule is a line. A moment when two tanks match is a point that lies on both lines.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 220" role="img" width="100%">  
<title>Intersecting, parallel and coincident lines (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.5" fill="none">  
<path d="M20 30 V180 H190" />  
<path d="M240 30 V180 H410" />  
<path d="M460 30 V180 H630" />  
</g>  
<g stroke="currentColor" fill="none" stroke-width="2.5">  
<line x1="20" y1="130" x2="180" y2="55" />  
<line x1="20" y1="160" x2="180" y2="40" stroke-dasharray="7 4" />  
<line x1="240" y1="130" x2="400" y2="55" />  
<line x1="240" y1="160" x2="400" y2="85" stroke-dasharray="7 4" />  
<line x1="460" y1="130" x2="620" y2="55" stroke-width="7" opacity="0.35" />  
<line x1="460" y1="130" x2="620" y2="55" stroke-dasharray="7 4" />  
</g>  
<circle cx="126.7" cy="80" r="5" fill="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="185" y="60">A</text>  
<text x="185" y="42">B</text>  
<text x="80" y="74">(4, 40)</text>  
<text x="405" y="60">A</text>  
<text x="405" y="90">C</text>  
<text x="615" y="45">A, D</text>  
<text x="55" y="205">Intersecting</text>  
<text x="295" y="205">Parallel</text>  
<text x="505" y="205">Coincident</text>  
</g>  
</svg>

Three words name these pictures:

- **Intersecting** lines cross at one point.
- **Parallel** lines run in the same direction with a fixed separation and never meet.
- **Coincident** lines lie exactly on top of each other. They are one line written as two equations.

#### Abstract: the invariant rule

For two lines $y = m_1x + b_1$ and $y = m_2x + b_2$ (the small numbers just label "first line" and "second line"):

| Slopes | $y$-intercepts | Picture | Number of solutions |
| --- | --- | --- | --- |
| $m_1 \neq m_2$ | any | intersecting | exactly one |
| $m_1 = m_2$ | $b_1 \neq b_2$ | parallel | none |
| $m_1 = m_2$ | $b_1 = b_2$ | coincident | infinitely many |

**Infinitely many** means that however many solutions you list, there are always more.

#### Worked Example 1: standard form, no solution

How many solutions does this system have?

$$
3x - y = 4 \qquad\qquad -6x + 2y = 10
$$

| Step | Reason |
| --- | --- |
| First equation: $-y = -3x + 4$ | Subtract $3x$ from both sides to start isolating $y$. |
| $y = 3x - 4$ | Multiply both sides by $-1$. Now $m_1 = 3$ and $b_1 = -4$. |
| Second equation: $2y = 6x + 10$ | Add $6x$ to both sides. |
| $y = 3x + 5$ | Divide both sides by $2$, which is not zero. Now $m_2 = 3$ and $b_2 = 5$. |
| Same slope, different intercepts | The gap between the lines never changes and is not zero. |
| **No solution** | The lines are parallel. |

**Check by elimination:** doubling the first equation gives $6x - 2y = 8$. Adding the second gives $0 = 18$. That statement is false, so no pair $(x, y)$ can satisfy both equations.

#### Worked Example 2: same line in disguise

$$
x + 2y = 6 \qquad\qquad y = -\tfrac{1}{2}x + 3
$$

| Step | Reason |
| --- | --- |
| $2y = -x + 6$ | Subtract $x$ from both sides of the first equation. |
| $y = -\tfrac{1}{2}x + 3$ | Divide both sides by $2$. |
| Same slope and same intercept | Both equations now give the same output for every $x$. |
| **Infinitely many solutions** | The lines are coincident. |

The solutions are all pairs $\left(x,\ -\tfrac{1}{2}x + 3\right)$, such as $(0, 3)$, $(2, 2)$ and $(6, 0)$. "Infinitely many" does **not** mean every pair works: $(0, 0)$ gives $0 + 0 = 6$, which is false.

> [!question] Faded Example (fill in the blanks)
>
> $$
> 4x + 2y = 8 \qquad\qquad y = -2x + 1
> $$
>
> 1. Subtract $4x$ from both sides of the first equation: $2y =$ ______
> 2. Divide both sides by $2$: $y =$ ______
> 3. Compare slopes: ______ and ______
> 4. Compare $y$-intercepts: ______ and ______
> 5. Number of solutions, and why: ______

> [!check]- Answer & Why
>
> 1. $2y = -4x + 8$
> 2. $y = -2x + 4$
> 3. $-2$ and $-2$, so the gap between the lines never changes.
> 4. $4$ and $1$, so that unchanging gap is $3$, not zero.
> 5. **No solution.** The lines are parallel. A point on both would need $-2x + 4 = -2x + 1$, which reduces to $4 = 1$.

### First-Principles Mechanism & Misconceptions

#### Why slopes and intercepts decide everything

Suppose a point lies on both lines. Its single $y$-value must satisfy both rules.

| Algebra | Reason |
| --- | --- |
| $m_1x + b_1 = m_2x + b_2$ | Both sides equal the same $y$ (substitution). |
| $m_1x - m_2x = b_2 - b_1$ | Subtract $m_2x$ and $b_1$ from both sides. |
| $(m_1 - m_2)x = b_2 - b_1$ | Factor out the repeated target $x$. |

Everything now depends on whether $m_1 - m_2$ is zero.

- **If $m_1 \neq m_2$:** the factor $m_1 - m_2$ is not zero, so you may divide by it. This gives exactly one value $x = \dfrac{b_2 - b_1}{m_1 - m_2}$, and either line then gives exactly one $y$.
- **If $m_1 = m_2$:** the equation becomes $0 \cdot x = b_2 - b_1$. Dividing by zero is undefined, so you must inspect the statement instead.
  - If $b_1 = b_2$, it says $0 = 0$. This is an identity: every $x$ works.
  - If $b_1 \neq b_2$, it says $0 =$ a nonzero number. This is a contradiction: no $x$ works.

Each successful $x$ gives one point, so counting values of $x$ counts the solutions of the system.

#### Why two lines can never meet exactly twice

Suppose two non-vertical lines share two different points. Both slopes are calculated from those same two points, so the slopes are equal. Both lines also pass through the same first point. By point-slope form, they have the same equation. So sharing two points forces them to share **all** points.

#### Boundary condition: vertical lines

A **vertical** line such as $x = 3$ runs straight up and down. Its $x$ never changes, so slope (change in $y$ divided by change in $x$) would require division by zero. It has no slope and cannot be written as $y = mx + b$. Check for it first.

```mermaid
flowchart TD
    S["Two equations, each a line"] --> V{"How many lines are vertical?"}
    V -- "Neither" --> M{"Same slope?"}
    V -- "Exactly one" --> ONE["Intersecting: one solution"]
    V -- "Both" --> X{"Same x-value?"}
    M -- "No" --> ONE
    M -- "Yes" --> B{"Same y-intercept?"}
    B -- "No" --> NONE["Parallel: no solution"]
    B -- "Yes" --> INF["Coincident: infinitely many"]
    X -- "No" --> NONE
    X -- "Yes" --> INF
```

#### Misconception: "Every two lines meet exactly once"

> [!question] Predict  
> A classmate says: "Two equations and two unknowns, so there is always exactly one answer." Test the claim on $y = x + 1$ and $y = x + 4$. What happens when you solve?

> [!check]- Answer & Why  
> **Refute:** substitution gives $x + 1 = x + 4$, so $1 = 4$. No $x$ makes this true. This one counterexample defeats the claim that *every* system has exactly one solution.
>
> **Repair:** counting equations and unknowns is not enough. The second equation must give a **different direction** (a different slope) to pin down one point. With equal slopes, it either conflicts with the first equation (none) or repeats it (infinitely many).

**A second trap:** "Same slope means no solution." This skips the intercept check. $y = x + 1$ and $2y = 2x + 2$ have the same slope **and** are the same line.

### Contrasting Cases

Compare each case with $y = 2x + 1$.

| Second equation | What looks tempting | What is true | Solutions |
| --- | --- | --- | --- |
| $y = -x + 1$ | "Same intercept, so same line." | Slopes differ, so the lines cross at their shared intercept. | one: $(0, 1)$ |
| $y = 2x - 3$ | "Different equations, so they cross." | Equal slopes, different intercepts. | none |
| $4x - 2y = -2$ | "It looks different, so it is a different line." | Rearranged, it is $y = 2x + 1$. | infinitely many |
| $y = 4x + 2$ | "The right side doubled, so same line." | Only one side was doubled. The slope changed. | one: $\left(-\tfrac{1}{2}, 0\right)$ |
| $y = 2.01x + 1000$ | "Nearly parallel, so they never meet." | Any difference in slope closes the gap eventually. | one: $(-99900, -199799)$ |
| $x = 3$ | "No slope, so no rule applies." | A vertical line crosses a non-vertical line once. | one: $(3, 7)$ |

**Non-example (not two lines):** take $y = \lvert x \rvert$ and $y = 2$. The first graph is V-shaped, not a straight line. Since $\lvert x \rvert = 2$ means $x = -2$ or $x = 2$, there are **two** solutions. The "one, none, or infinitely many" rule is a fact about straight lines, not about every pair of graphs.

> [!question] Discriminate  
> Without finding any points, explain why $2x - 3y = 6$ and $2x + 3y = 6$ differ from $2x - 3y = 6$ and $4x - 6y = 6$.

> [!check]- Answer & Why  
> **First pair:** the slopes are $\tfrac{2}{3}$ and $-\tfrac{2}{3}$. They differ, so there is exactly one solution.
>
> **Second pair:** the lines are $y = \tfrac{2}{3}x - 2$ and $y = \tfrac{2}{3}x - 1$. The slopes match and the intercepts differ, so there is no solution. Doubling $x$ and $y$ without also doubling the constant $6$ produces a parallel line, not the same one.

### Exit Check (Unassisted Production)

Answer from memory and write a reason beside each step.

> [!question] 1. Mechanism recall  
> Starting from $m_1x + b_1 = m_2x + b_2$, explain why equal slopes make "exactly one solution" impossible.

> [!check]- Answer & Why  
> Rearranging gives $(m_1 - m_2)x = b_2 - b_1$. Equal slopes make the left side $0$ for every $x$. The truth of the statement then no longer depends on $x$. It is either true for all $x$ (equal intercepts) or false for all $x$ (different intercepts). Neither can select one value.

> [!question] 2. Discrimination  
> State the number of solutions for each system without solving it.
>
> - (a) $2x + y = 5$ and $4x + 2y = 7$
> - (b) $x - 4y = 8$ and $y = \tfrac{1}{4}x - 2$
> - (c) $y = 5x - 1$ and $y = -5x - 1$

> [!check]- Answer & Why
>
> - **(a) None.** The lines are $y = -2x + 5$ and $y = -2x + \tfrac{7}{2}$: same slope, different intercepts.
> - **(b) Infinitely many.** The first rearranges to $y = \tfrac{1}{4}x - 2$, which is the second.
> - **(c) One.** The slopes $5$ and $-5$ differ. The shared intercept tells you the point is $(0, -1)$.

> [!question] 3. Novel transfer: unknown constants  
> $k$ and $h$ are fixed numbers. For which values does the system $y = kx + 3$ and $2y - 8x = h$ have one solution, none, or infinitely many?

> [!check]- Answer & Why  
> Rearrange the second equation: $2y = 8x + h$, so $y = 4x + \tfrac{h}{2}$.
>
> - **One:** $k \neq 4$, with any $h$, because the slopes differ.
> - **None:** $k = 4$ and $h \neq 6$, because the slopes match but $\tfrac{h}{2} \neq 3$.
> - **Infinitely many:** $k = 4$ and $h = 6$, because both slope and intercept match.
>
> Check the slopes first. The value of $h$ matters for the count only when $k = 4$.

> [!question] 4. Novel transfer: lines versus the situation  
> Candle P is 30 cm tall and burns 1 cm per hour. Candle Q is 24 cm tall and burns 2 cm per hour. Both are lit at the same time. How many solutions does the pair of line equations have? Do the candles ever have equal height after lighting?

> [!check]- Answer & Why  
> The equations are $H = 30 - t$ and $H = 24 - 2t$, where $H$ is height in cm and $t$ is hours. The slopes $-1$ and $-2$ differ, so the **lines** meet exactly once.
>
> Solving $30 - t = 24 - 2t$ gives $t = -6$. That is before the candles were lit, so they **never** have equal height while burning. Q starts shorter and burns faster. Counting intersections of whole lines is the first step; then check that the point makes sense in the situation.

> [!question] 5. Spiral link  
> In one unknown, $3(x + 2) = 3x + 6$ is an identity and $3x + 6 = 3x + 1$ is a contradiction. Describe the pair of lines behind each, using slope as a rate of change.

> [!check]- Answer & Why  
> Treat each side of an equation as the rule for a line.
>
> - **Identity:** $y = 3(x + 2)$ and $y = 3x + 6$ are coincident. Both change by 3 per unit of $x$ and have the same value at $x = 0$.
> - **Contradiction:** $y = 3x + 6$ and $y = 3x + 1$ are parallel. Both change by 3 per unit, so their gap stays at 5.
>
> A conditional equation corresponds to lines with different rates, whose gap reaches zero at one input.

### Retention Anchors

**Primitives**

- **Intersecting:** one shared point, so one solution.
- **Parallel:** no shared point, so no solution.
- **Coincident:** the same line, so infinitely many solutions (the points on that line only).

**Causal edges**

- Different slopes → the gap changes steadily → it equals zero exactly once.
- Same slope → the gap is constant → intercepts decide whether it is always zero or never zero.
- $0 = 0$ after valid solving steps on two line equations → coincident lines.
- A false statement such as $0 = 18$ → parallel lines.
- Vertical line → no slope → compare $x$-values separately.

**Refuted**

- ✗ "Every two lines meet exactly once." Parallel and coincident lines break this.
- ✗ "Same slope means no solution." Check the intercepts.
- ✗ "Equations that look different are different lines." Rearrange before comparing.

**One-line habit:** rewrite as $y = mx + b$, compare $m$, then compare $b$, and only then solve.
