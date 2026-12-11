## Rational Function Graphs

> **Refresher (ch12.it02):** A polynomial's graph is unbroken, its zeros come from its factors (multiplicity decides cross versus touch), and its leading term controls its end behavior.  
> **Refresher (ch08.it01):** A rational expression's excluded values are the inputs that make the *original* denominator zero, and you may cancel common *factors*, never terms.

### Advance Organizer

A **rational function** is a quotient of two polynomials, $r(x) = \dfrac{p(x)}{q(x)}$, where $q$ is not the zero polynomial. You already know how polynomials behave: smooth, unbroken, ends set by the leading term. Dividing one polynomial by another breaks that picture in two places:

1. **Near excluded inputs.** At $x = a$ where $q(a) = 0$, the function has no value. Something must happen to the graph *near* $a$. It either shoots off without bound or quietly skips one point.
2. **For very large inputs.** The top and bottom both grow, and their leading terms compete. Sometimes the quotient settles toward a fixed height, and sometimes it does not.

This unit introduces three words for these behaviors:

- An **asymptote** is a line that the graph gets as close to as you like as it runs off in some direction.
- A **vertical asymptote** is the line $x = a$ that the graph runs up or down beside, without bound.
- A **hole** is a single missing point in an otherwise unbroken curve.
- A **horizontal asymptote** is the line $y = c$ that the graph settles toward as $|x|$ grows without bound.

These are the first informal "what does the function *approach*?" questions. Calculus later makes them precise as limits. The shorthand $x \to 2^{+}$ means "$x$ moves toward 2 through values slightly *bigger* than 2," and $x \to 2^{-}$ means "through values slightly *smaller* than 2." By default, "very large inputs" here covers both directions, $x$ growing positive and $x$ growing negative.

> [!question] Entry Prediction  
> Both $f(x) = \dfrac{1}{x-2}$ and $g(x) = \dfrac{x^2-4}{x-2}$ are undefined at $x = 2$. Commit before reading on: near $x = 2$, do their graphs look the same? Do both shoot off toward huge values, or does one behave calmly?

> [!check]- Answer & Why  
> They behave completely differently. $f$ shoots off: at $x = 2.001$ it equals $1000$. $g$ stays calm: $g(x) = \frac{(x-2)(x+2)}{x-2}$, so for every $x \neq 2$ it equals $x + 2$. Near 2 its values sit close to 4. Being an excluded value says only that *no point exists at 2*. What happens *near* 2 depends on whether the numerator also goes to zero there and whether the troublesome factor cancels. If you predicted "both blow up," that is the misconception this unit dismantles.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a 60 km trip

The time for a 60 km trip at speed $v$ km/h is $t = \dfrac{60}{v}$ hours.

| Speed $v$ (km/h) | 6000 | 600 | 120 | 60 | 10 | 1 | 0.1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Time $t$ (h) | 0.01 | 0.1 | 0.5 | 1 | 6 | 60 | 600 |

There are two behaviors to notice:

- **As the speed shrinks toward 0, the time explodes.** You are dividing a fixed 60 by smaller and smaller numbers. The input $v = 0$ is excluded, and near it the output grows without bound. This is a **vertical asymptote** at $v = 0$.
- **As the speed grows huge, the time sinks toward 0 but never reaches it.** A fixed 60 divided by an enormous number is tiny but still positive. This is a **horizontal asymptote** at $t = 0$.

#### Representational: two tables near the same excluded input

| $x$ | $f(x) = \dfrac{1}{x-2}$ | $g(x) = \dfrac{x^2-4}{x-2}$ |
| --- | --- | --- |
| 1.9 | $-10$ | 3.9 |
| 1.99 | $-100$ | 3.99 |
| 1.999 | $-1000$ | 3.999 |
| **2** | **undefined** (form $\tfrac{1}{0}$) | **undefined** (form $\tfrac{0}{0}$) |
| 2.001 | $1000$ | 4.001 |
| 2.01 | $100$ | 4.01 |
| 2.1 | $10$ | 4.1 |

The difference is in the numerators. In $f$, the numerator stays at 1 while the denominator becomes tiny, so the quotient becomes huge. In $g$, the numerator *also* becomes tiny at the same rate, because both contain the factor $(x-2)$. The two tiny quantities cancel, which leaves $x + 2 \approx 4$.

Now consider large inputs for $h(x) = \dfrac{2x+3}{x-1}$:

| $x$ | 10 | 100 | 1000 | $-1000$ |
| --- | --- | --- | --- | --- |
| $h(x)$ | $\tfrac{23}{9} \approx 2.556$ | $\tfrac{203}{99} \approx 2.051$ | $\tfrac{2003}{999} \approx 2.005$ | $\tfrac{-1997}{-1001} \approx 1.995$ |

The outputs crowd toward 2, which is the ratio of the leading coefficients, $\tfrac{2}{1}$.

#### Abstract: the three rules

First factor $p$ and $q$ completely, then cancel common factors to get the simplified form.

| Feature | Rule | Location |
| --- | --- | --- |
| **Hole** | The factor $(x-a)$ makes the *original* denominator zero but cancels **completely** | At $x = a$, with height equal to the *simplified* expression evaluated at $a$ |
| **Vertical asymptote** | The factor $(x-a)$ is **still in the denominator** after cancelling | The line $x = a$ |
| **Horizontal asymptote** | Compare the top degree $n$ with the bottom degree $m$ | $n < m$: $y = 0$. $n = m$: $y = \dfrac{\text{leading coeff. of } p}{\text{leading coeff. of } q}$. $n > m$: none |

```mermaid
flowchart TD
  A["Excluded value x = a<br/>(ORIGINAL denominator is 0 at a)"] --> B{"After cancelling common factors,<br/>is (x − a) still in the denominator?"}
  B -- "No: fully cancelled" --> C["HOLE at x = a<br/>height = simplified expression at a"]
  B -- "Yes: factor survives" --> D["VERTICAL ASYMPTOTE x = a<br/>side behavior from a sign chart"]
  E["Very large |x|"] --> F{"Compare degrees:<br/>top n vs bottom m"}
  F -- "n < m" --> G["HA: y = 0"]
  F -- "n = m" --> H["HA: y = ratio of leading coefficients"]
  F -- "n > m" --> I["No HA<br/>far behavior follows the long-division quotient"]
```

#### Worked Example (complete, with a reason beside every line)

Graph $r(x) = \dfrac{x^2 - x - 2}{x^2 - 1}$.

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $r(x) = \dfrac{(x-2)(x+1)}{(x-1)(x+1)}$ | Sum-product factoring on the top, difference of squares on the bottom |
| 2 | Excluded: $x = 1,\ x = -1$ | Zeros of the **original** denominator |
| 3 | $r(x) = \dfrac{x-2}{x-1}$ for $x \neq \pm 1$ | Cancel the common *factor* $(x+1)$. The exclusions remain. |
| 4 | Hole at $x = -1$: $\dfrac{-1-2}{-1-1} = \dfrac{3}{2}$, so $\left(-1, \tfrac32\right)$ | $(x+1)$ cancelled completely, so evaluate the simplified form at $-1$ |
| 5 | Vertical asymptote $x = 1$ | $(x-1)$ survives in the denominator |
| 6 | $x \to 1^{+}$: try $1.01$, giving $\frac{-0.99}{0.01} = -99$, so the graph goes **down**. $x \to 1^{-}$: try $0.99$, giving $\frac{-1.01}{-0.01} = 101$, so it goes **up**. | Sign chart: the top is negative near 1, and the bottom changes sign at 1 |
| 7 | Horizontal asymptote $y = \frac{1}{1} = 1$ | $n = m = 2$, so use the ratio of leading coefficients |
| 8 | Crossing? $\frac{x-2}{x-1} = 1 \Rightarrow x - 2 = x - 1 \Rightarrow -2 = -1$. This is a contradiction, so there is no crossing. | Clearing denominators (ch08.it03) |
| 9 | $x$-intercept $(2, 0)$. $y$-intercept $r(0) = \frac{-2}{-1} = 2$, so $(0, 2)$. | Zero of the simplified top, and 2 is not excluded. $0$ is not excluded either. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 440" width="440" height="440" role="img" aria-label="(svg_diagram) Graph of r(x) = (x^2 - x - 2)/(x^2 - 1) showing vertical asymptote x = 1, horizontal asymptote y = 1, and hole at (-1, 3/2)"><title>(svg_diagram) r(x) = (x² − x − 2)/(x² − 1): vertical asymptote x = 1, horizontal asymptote y = 1, hole at (−1, 3/2)</title><line x1="40" y1="256" x2="400" y2="256" stroke="gray" stroke-width="1" /><line x1="184" y1="40" x2="184" y2="400" stroke="gray" stroke-width="1" /><line x1="220" y1="40" x2="220" y2="400" stroke="gray" stroke-width="1.5" stroke-dasharray="6 4" /><line x1="40" y1="220" x2="400" y2="220" stroke="gray" stroke-width="1.5" stroke-dasharray="6 4" /><polyline fill="none" stroke="currentColor" stroke-width="2.5" points="40,212.8 76,211 112,208 142.6,203.3" /><polyline fill="none" stroke="currentColor" stroke-width="2.5" points="153.4,200.5 184,184 193,172 202,148 205.6,130 209.2,100 211,76 212.8,40" /><polyline fill="none" stroke="currentColor" stroke-width="2.5" points="227.2,400 229,364 232,328 238,292 247,268 256,256 292,238 328,232 364,229 400,227.2" /><circle cx="148" cy="202" r="5" fill="none" stroke="currentColor" stroke-width="2" /><circle cx="256" cy="256" r="3.5" fill="currentColor" /><circle cx="184" cy="184" r="3.5" fill="currentColor" /><text x="224" y="56" font-size="12" fill="currentColor">VA: x = 1</text><text x="330" y="214" font-size="12" fill="currentColor">HA: y = 1</text><text x="70" y="188" font-size="12" fill="currentColor">hole (−1, 3/2)</text><text x="262" y="272" font-size="12" fill="currentColor">x-int (2, 0)</text><text x="128" y="180" font-size="12" fill="currentColor">y-int (0, 2)</text><text x="404" y="252" font-size="12" fill="currentColor">x</text><text x="188" y="50" font-size="12" fill="currentColor">y</text></svg>

### First-Principles Mechanism & Misconceptions

#### Why a vertical asymptote happens

Near $x = a$, suppose the simplified denominator is tiny while the numerator stays near a **nonzero** number $k$. A fixed nonzero number divided by something shrinking toward 0 has a size that grows without bound, as in the 60 km trip at a crawl. The sign on each side comes from a sign chart, and **multiplicity** (ch12.it02) predicts the pattern:

- **Odd** power of $(x-a)$ left in the denominator: the denominator changes sign at $a$, so the two sides go in **opposite** directions. For example, $\frac{1}{x-1}$ goes down on the left and up on the right.
- **Even** power: the denominator keeps its sign, so both sides go the **same** way. For example, $\frac{1}{(x-1)^2}$ goes up on both sides.

**Boundary condition:** the graph can **never cross** a vertical asymptote, because at $x = a$ there is no point at all.

#### Why a hole happens

If $(x-a)$ is a factor of both the top and the bottom, then for every $x \neq a$ the cancelled form gives exactly the same outputs (ch08.it01). Near $a$ the outputs follow that unbroken simplified curve. Only the single point at $x = a$ is missing, because the *original* expression is $\tfrac{0}{0}$ there. **Simplifying does not repair the hole.** The domain is set by the original denominator.

#### Why a horizontal asymptote happens

Divide the top and bottom by the highest power of $x$ in the denominator. This multiplies by $\tfrac{1/x^m}{1/x^m} = 1$, so the fraction is unchanged:

$$
\frac{2x^2 + x}{x^2 + 1} = \frac{2 + \frac{1}{x}}{1 + \frac{1}{x^2}}.
$$

As $|x|$ grows, $\frac{1}{x}$ and $\frac{1}{x^2}$ shrink toward 0, so the quotient approaches $\frac{2}{1} = 2$. When $n < m$, every top term keeps an $x$ in its denominator, so the top shrinks toward 0 and the asymptote is $y = 0$. When $n > m$, long division leaves a non-constant quotient. For example, $\frac{x^2+1}{x-1} = x + 1 + \frac{2}{x-1}$, so far away the graph follows $y = x+1$ and has **no** horizontal asymptote.

#### Misconception 1: "A graph can never cross a horizontal asymptote."

- **Predict:** $r(x) = \dfrac{2x^2 + x}{x^2 + 1}$ has horizontal asymptote $y = 2$, so the graph never reaches height 2.
- **Refute:** $r(2) = \dfrac{8 + 2}{4 + 1} = \dfrac{10}{5} = 2$. The point $(2, 2)$ is on the graph.
- **Repair:** A horizontal asymptote describes behavior **only for very large $|x|$**. In the middle of the graph, the curve can sit at any height. To find crossings, solve $r(x) = c$. Here the gap is $r(x) - 2 = \dfrac{x-2}{x^2+1}$, which is zero at $x = 2$. That gap is positive for $x > 2$, so far to the right the graph approaches 2 from above. It is negative for $x < 2$, so far to the left the graph approaches 2 from below. The vertical asymptote is the one that can never be crossed, because no point exists there.

#### Misconception 2: "Every excluded value gives a vertical asymptote."

- **Predict:** $g(x) = \dfrac{x^2-4}{x-2}$ has a vertical asymptote at $x = 2$.
- **Refute:** The table above shows $g(1.999) = 3.999$ and $g(2.001) = 4.001$. The outputs settle near 4 and do not explode.
- **Repair:** Excluded means **no point**, not **asymptote**. Classify each excluded value by whether its factor *survives cancellation*. A factor that survives gives an asymptote, and a factor that cancels completely gives a hole. Watch partial cancellation: $\dfrac{x-1}{(x-1)^2} = \dfrac{1}{x-1}$ still has $(x-1)$ in the denominator, so it has a **vertical asymptote**, not a hole.

#### Faded Example

Graph $s(x) = \dfrac{x^2 + 2x}{x^2 - 4}$. Steps 1 and 2 are done for you:

- Step 1: $s(x) = \dfrac{x(x+2)}{(x-2)(x+2)}$, by factoring out $x$ on top and using difference of squares on the bottom.
- Step 2: The excluded values are $x = 2$ and $x = -2$.

> [!question] Step 3: Locate the hole and its height.

> [!check]- Answer & Why  
> $(x+2)$ cancels completely, so $s(x) = \dfrac{x}{x-2}$ for $x \neq \pm 2$. The hole's height is the simplified form at $-2$: $\dfrac{-2}{-4} = \dfrac12$. The hole is at $\left(-2, \tfrac12\right)$. The height must come from the *simplified* form because the original gives $\tfrac{0}{0}$ there.

> [!question] Step 4: Find the vertical asymptote and the direction of each side.

> [!check]- Answer & Why  
> $(x-2)$ survives, so there is a vertical asymptote at $x = 2$. At $x = 2.01$: $\frac{2.01}{0.01} = 201$, so the graph goes **up** on the right. At $x = 1.99$: $\frac{1.99}{-0.01} = -199$, so it goes **down** on the left. The opposite directions match the odd multiplicity (power 1).

> [!question] Step 5: Find the horizontal asymptote and decide whether the graph crosses it.

> [!check]- Answer & Why  
> The degrees are equal ($2 = 2$) and the leading coefficients are $\frac11$, so the asymptote is $y = 1$. To test for a crossing, solve $\frac{x}{x-2} = 1$, which gives $x = x - 2$ and then $0 = -2$. That is a contradiction, so the graph never crosses $y = 1$.

> [!question] Step 6: Find the intercepts.

> [!check]- Answer & Why  
> The simplified top is zero at $x = 0$, and 0 is not excluded, so the $x$-intercept is $(0, 0)$. Also $s(0) = \frac{0}{-4} = 0$, so the $y$-intercept is the same point. Always check that a candidate intercept is not an excluded value. An excluded value gives a hole, not a point on the graph.

### Contrasting Cases

| Function | Factored | Holes | Vertical asymptotes | Horizontal asymptote | Crosses it? |
| --- | --- | --- | --- | --- | --- |
| $\dfrac{3}{x-2}$ | already factored | none | $x = 2$ | $y = 0$ ($n=0 < m=1$) | No: $\frac{3}{x-2} = 0$ is impossible |
| $\dfrac{x^2-9}{x-3}$ | $\dfrac{(x-3)(x+3)}{x-3}$ | $(3, 6)$ | none | none ($n > m$). The graph is the line $y = x+3$ minus one point. | — |
| $\dfrac{2x^2-2}{x^2-4x+3}$ | $\dfrac{2(x-1)(x+1)}{(x-1)(x-3)}$ | $(1, -2)$ | $x = 3$ | $y = 2$ | No: $x+1 = x-3$ is a contradiction |
| $\dfrac{2x^2+x}{x^2+1}$ | $\dfrac{x(2x+1)}{x^2+1}$ | none | none ($x^2+1 \geq 1$, never 0) | $y = 2$ | **Yes**, at $(2, 2)$ |
| **Non-example of a hole:** $\dfrac{x-1}{(x-1)^2}$ | $\dfrac{1}{x-1}$ | **none** | $x = 1$ (a factor survives) | $y = 0$ | No |
| **Non-example of a horizontal asymptote:** $\dfrac{x^3}{x^2+1}$ | already factored | none | none | **none** ($n=3 > m=2$) | — |

**What varies:** Excluded values are always "no point," but cancellation decides between a hole and an asymptote. Degree comparison alone decides the horizontal asymptote, and solving $r(x) = c$ alone decides crossings. The last two rows look like they belong to the earlier categories but fail the test.

### Exit Check (Unassisted Production)

> [!question] 1 · Mechanism recall  
> In two sentences, explain why $\dfrac{5}{x-3}$ explodes near $x = 3$ but $\dfrac{x^2-9}{x-3}$ does not.

> [!check]- Answer & Why  
> In $\frac{5}{x-3}$, a fixed nonzero numerator is divided by a denominator shrinking toward 0, so the size grows without bound. In $\frac{x^2-9}{x-3} = \frac{(x-3)(x+3)}{x-3}$, the numerator shrinks along with the denominator through the shared factor, so for $x \neq 3$ the outputs equal $x + 3$ and approach 6, leaving only a hole at $(3, 6)$.

> [!question] 2 · Discrimination  
> For each function, classify the excluded value $x = 4$ as a hole or a vertical asymptote, and give the hole's coordinates where relevant.  
> (a) $\dfrac{x-4}{x^2-16}$ (b) $\dfrac{(x-4)^2}{x-4}$ (c) $\dfrac{x-4}{(x-4)^2}$

> [!check]- Answer & Why  
> (a) $\frac{x-4}{(x-4)(x+4)} = \frac{1}{x+4}$. This gives a **hole** at $\left(4, \tfrac18\right)$, and there is also a vertical asymptote at $x = -4$.  
> (b) This simplifies to $x - 4$, so there is a **hole** at $(4, 0)$. That point lies on the $x$-axis but is **not** an $x$-intercept, because 4 is excluded.  
> (c) This simplifies to $\frac{1}{x-4}$, so there is a **vertical asymptote** at $x = 4$, because one factor survives in the denominator.  
> The test each time is whether the factor survives cancellation, not whether 4 is excluded. All three exclude 4.

> [!question] 3 · Misconception probe  
> True or false: "$y = 0$ is the horizontal asymptote of $\dfrac{x}{x^2+1}$, so the graph never touches the $x$-axis." Justify.

> [!check]- Answer & Why  
> **False.** $n = 1 < m = 2$, so the asymptote is $y = 0$. But $\frac{0}{0^2+1} = 0$, so $(0, 0)$ is on the graph. A horizontal asymptote constrains only far-away behavior. Solving $\frac{x}{x^2+1} = 0$ finds the crossing at $x = 0$.

> [!question] 4 · Novel transfer  
> A print shop pays a ₱500 setup fee per order plus ₱20 per mug. The average cost per mug for an order of $n$ mugs is $A(n) = \dfrac{500 + 20n}{n}$ pesos per mug.  
> (a) What horizontal asymptote does $A$ have, and what does it mean in context?  
> (b) Can $A(n)$ ever equal exactly ₱20?  
> (c) What is the smallest order that brings the average to at most ₱25?

> [!check]- Answer & Why  
> (a) $n = m = 1$, so the asymptote is $y = \frac{20}{1} = 20$ pesos per mug. In large orders, the fixed ₱500 is spread over so many mugs that the average approaches the ₱20 per-mug cost.  
> (b) No. $A(n) - 20 = \frac{500}{n}$, which is positive for every $n > 0$. Here the graph truly never reaches its asymptote, but that is a fact about this function, verified by algebra, not a general rule.  
> (c) Solve $\frac{500 + 20n}{n} \le 25$. Because $n > 0$, multiplying both sides by $n$ preserves the order: $500 + 20n \le 25n$, so $500 \le 5n$, so $n \ge 100$. The smallest order is **100 mugs**. The vertical asymptote at $n = 0$ is also meaningful here: ₱500 spread over almost no mugs makes the average enormous.

> [!question] 5 · Spiral link (ch08.it03 Extraneous Solutions)  
> Solve $\dfrac{x^2-1}{x-1} = 2$. Then explain the result using the graph of the left side.

> [!check]- Answer & Why  
> Cancelling gives $x + 1 = 2$, so $x = 1$. But 1 is excluded from the original equation, so the candidate is **extraneous** and the solution set is $\varnothing$.  
> Graphically, $y = \frac{x^2-1}{x-1}$ is the line $y = x + 1$ with a **hole at $(1, 2)$**. The horizontal line $y = 2$ would meet it exactly at the missing point. An extraneous root produced by clearing denominators is often the algebraic shadow of a hole. Height 2 is the only output this function never takes.

### Retention Anchors

**Lean primitives**

- Excluded value means the *original* denominator is 0 there, so the graph has no point at that input.
- Hole: the factor cancels completely. Its height is the simplified expression at $a$.
- Vertical asymptote: the factor survives cancellation. The graph never crosses it.
- Horizontal asymptote by degree: $n < m$ gives $y = 0$. $n = m$ gives the ratio of leading coefficients. $n > m$ gives none.

**Causal edges**

- Nonzero numerator ÷ shrinking denominator → output size grows without bound → vertical asymptote.
- Shared factor → the tiny quantities cancel → the curve stays unbroken except for one missing point → hole.
- Dividing the top and bottom by $x^m$ → the lower-power terms shrink to 0 as $|x|$ grows → the leading terms decide the far behavior.
- Odd surviving multiplicity → the sides go opposite ways. Even surviving multiplicity → both sides go the same way.
- Solving $r(x) = c$ → the crossings of $y = c$. An extraneous root may mark a hole.

**Refuted misconceptions**

- ✗ "Graphs never cross a horizontal asymptote." ✓ It governs only large $|x|$. Example: $\frac{2x^2+x}{x^2+1}$ passes through $(2,2)$.
- ✗ "Every excluded value gives a vertical asymptote." ✓ Only a factor that survives cancellation does. Example: $\frac{x^2-4}{x-2}$ has a hole at $(2,4)$.
