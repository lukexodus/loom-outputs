## From Secant to Tangent

### Advance Organizer

This chapter has given you three tools. This unit is the first place they work together.

| Tool you already own | What it gives you | What it cannot do alone |
| --- | --- | --- |
| Difference quotient | Slope of the line through two points of a graph (the average rate over a window) | Needs two different points |
| Limit | The number a quantity settles toward | Needs a quantity that actually settles |
| Rewrite before substituting | Removes $0/0$ trouble so a limit can be read off | Needs a limit to be asking for |

**One-sentence refresher (Evaluating Limits with Algebra):** when plugging in the target value gives $0/0$, rewrite the expression (factor, cancel, multiply by a conjugate) while the variable is only *near* the target, then substitute into the rewritten form.

**The problem this unit solves.** A car's speedometer shows one number at one instant. But speed is distance ÷ time, and in a single instant the car covers zero distance in zero time, which is $0/0$. A slope also needs two points, yet the direction of a curve at one spot involves only one point. Both puzzles have the same answer: take average rates over windows that shrink, then read off the limit.

**Terms used below.**

- A **secant** is a line through two points of a curve.
- A **tangent** is, as a working picture, the line through one point of a curve that points the same way the curve points there. The abstract stage below makes this exact.

**The three new ideas.**

- *Instantaneous rate of change* is the rate at one input value, not over a stretch.
- *Tangent slope as a limit* is the geometric reading of that same number.
- *Derivative notation* is the short symbols $f'(a)$ and $\frac{dy}{dx}$ for it.

### Entry Prediction

> [!question] Entry Prediction  
> A square tile has side $x$ metres, so its area is $A(x)=x^2$ square metres. The side is 3 m and grows to 3.01 m.
>
> 1. Compute the average rate of change of area, in square metres per metre of side, from $x=3$ to $x=3.01$.
> 2. Predict, before reading on, what single number the averages head toward as the second side length closes in on 3 (3.001, 3.0001, …).
>
> Write both answers down. A wrong guess is useful here because it shows you which idea needs repair.

> [!check]- Answer & Why
>
> 1. $A(3.01)=9.0601$, so the area gained is $9.0601-9=0.0601$. Dividing by the $0.01$ m of added side gives $6.01$ m²/m.
> 2. The averages head toward $6$.
>
> The reason is that the added area is two strips, each 3 m long and $h$ wide, plus a tiny $h\times h$ corner. Gain per metre is therefore $2\cdot3+h=6+h$, which is $6.01$ for $h=0.01$ and $6.001$ for $h=0.001$.
>
> If you guessed 9, you gave the area itself. If you guessed 3, you gave the side itself. Both are the quantity, not the rate at which the quantity changes.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: shrinking windows on the tile

Keep the tile at side 3 m and add a width $h$ to the side. The **average rate** over that window is the area gained divided by the side added. The table does this for windows that shrink.

| Added side $h$ (m) | New side (m) | New area (m²) | Area gained (m²) | Average rate (m²/m) |
| --- | --- | --- | --- | --- |
| 1 | 4 | 16 | 7 | 7 |
| 0.5 | 3.5 | 12.25 | 3.25 | 6.5 |
| 0.1 | 3.1 | 9.61 | 0.61 | 6.1 |
| 0.01 | 3.01 | 9.0601 | 0.0601 | 6.01 |
| 0.001 | 3.001 | 9.006001 | 0.006001 | 6.001 |

Every row equals $6+h$. There is no row for $h=0$, because then no side is added, no area is gained, and the quotient is $0/0$. Convention in this unit: $h$ may be positive or negative, and units are written as *output unit per input unit*.

#### Stage 2a — Representational: why the pattern is $6+h$

A square of side $a$ grows to side $a+h$. The picture splits the new area into four pieces.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 250 225" width="250" height="225" role="img" aria-label="A square of side a grows to side a plus h, adding two strips of area a times h and a corner of area h times h (svg_diagram)" font-family="sans-serif" font-size="14">  
<title>Square of side a grows to side a + h (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5">  
<rect x="40" y="35" width="120" height="120" fill="currentColor" fill-opacity="0.10" />  
<rect x="160" y="35" width="40" height="120" fill="currentColor" fill-opacity="0.25" />  
<rect x="40" y="155" width="120" height="40" fill="currentColor" fill-opacity="0.25" />  
<rect x="160" y="155" width="40" height="40" fill="none" stroke-dasharray="4 3" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="100" y="100">a²</text>  
<text x="180" y="100">ah</text>  
<text x="100" y="180">ah</text>  
<text x="180" y="180">h²</text>  
<text x="100" y="27">a</text>  
<text x="180" y="27">h</text>  
<text x="26" y="100">a</text>  
<text x="26" y="180">h</text>  
<text x="120" y="217" font-size="11">dashed corner: h × h</text>  
</g>  
</svg>

The new area is $(a+h)^2=a^2+ah+ah+h^2$. The gain over the old area is $2ah+h^2$, and dividing by the added side $h$ gives $2a+h$. For $a=3$ that is $6+h$, matching the table. The corner $h^2$ is the only piece that is not a strip. After dividing by $h$ it becomes the leftover "$+h$", which is exactly the part that dies as the window shrinks.

#### Stage 2b — Representational: secants turning into a tangent

On the graph of $y=x^2$, fix $P=(1,1)$ and let a second point $Q$ slide toward it. Each position of $Q$ gives a secant, and its slope is the average rate over that window.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 290" width="380" height="290" role="img" aria-label="Secant lines through P(1,1) on y = x squared tilt toward the tangent line of slope 2 as the second point Q moves toward P (svg_diagram)" font-family="sans-serif" font-size="11">  
<title>Secants through P on y = x² rotating toward the tangent at P (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="30" y1="260" x2="355" y2="260" stroke-width="1" />  
<line x1="40" y1="266" x2="40" y2="26" stroke-width="1" />  
<line x1="140" y1="256" x2="140" y2="264" stroke-width="1" />  
<line x1="240" y1="256" x2="240" y2="264" stroke-width="1" />  
<line x1="340" y1="256" x2="340" y2="264" stroke-width="1" />  
<line x1="36" y1="235" x2="44" y2="235" stroke-width="1" />  
<line x1="36" y1="160" x2="44" y2="160" stroke-width="1" />  
<line x1="36" y1="35" x2="44" y2="35" stroke-width="1" />  
<path d="M40,260 Q190,260 340,35" stroke-width="2.5" />  
<line x1="90" y1="260" x2="290" y2="160" stroke-width="1.5" />  
<line x1="110" y1="257.5" x2="270" y2="137.5" stroke-width="1.5" stroke-dasharray="8 4" />  
<line x1="100" y1="260" x2="270" y2="153.75" stroke-width="1.5" stroke-dasharray="2 4" />  
<circle cx="240" cy="160" r="3.5" />  
<circle cx="190" cy="203.75" r="3.5" />  
<line x1="55" y1="38" x2="90" y2="38" stroke-width="1.5" stroke-dasharray="8 4" />  
<line x1="55" y1="56" x2="90" y2="56" stroke-width="1.5" stroke-dasharray="2 4" />  
<line x1="55" y1="74" x2="90" y2="74" stroke-width="1.5" />  
<line x1="55" y1="92" x2="90" y2="92" stroke-width="2.5" />  
</g>  
<circle cx="140" cy="235" r="4.5" fill="currentColor" />  
<g fill="currentColor">  
<text x="98" y="42">secant, h = 1 (slope 3)</text>  
<text x="98" y="60">secant, h = 0.5 (slope 2.5)</text>  
<text x="98" y="78">tangent at P (slope 2)</text>  
<text x="98" y="96">y = x²</text>  
<text x="146" y="252">P = (1, 1)</text>  
<text x="234" y="150" text-anchor="end">Q, h = 1</text>  
<text x="182" y="196" text-anchor="end">Q, h = 0.5</text>  
<text x="140" y="277" text-anchor="middle">1</text>  
<text x="240" y="277" text-anchor="middle">2</text>  
<text x="340" y="277" text-anchor="middle">3</text>  
<text x="32" y="239" text-anchor="end">1</text>  
<text x="32" y="164" text-anchor="end">4</text>  
<text x="32" y="39" text-anchor="end">9</text>  
<text x="352" y="277">x</text>  
<text x="46" y="22">y</text>  
</g>  
</svg>

Here $Q=(1+h,\,(1+h)^2)$, so the secant slope is $2+h$. $Q$ can approach from the right ($h>0$) or from the left ($h<0$).

| $h$ | $Q$ | Secant slope |
| --- | --- | --- |
| 1 | $(2,\,4)$ | 3 |
| 0.5 | $(1.5,\,2.25)$ | 2.5 |
| 0.1 | $(1.1,\,1.21)$ | 2.1 |
| 0.01 | $(1.01,\,1.0201)$ | 2.01 |
| −0.1 | $(0.9,\,0.81)$ | 1.9 |
| −0.01 | $(0.99,\,0.9801)$ | 1.99 |

Both sides squeeze toward 2. Spiral link (Slope as Rate of Change): slope is still "output change per unit of input." The only new part is that the two points are now allowed to merge.

#### Stage 3 — Abstract: the invariant rule

**Instantaneous rate of change.** For a function $f$ and a fixed input $a$:

$$
\lim_{h\to 0}\frac{f(a+h)-f(a)}{h}
$$

This is the instantaneous rate of change of $f$ at $x=a$ when the limit exists, meaning it is one number that both sides ($h>0$ and $h<0$) agree on. It is the number the average rates settle toward.

**Tangent slope as a limit.** The same number is the slope of the **tangent line** at $P=(a,f(a))$. The tangent line is the line through $P$ whose slope is that limit, written by point-slope form as $y-f(a)=m(x-a)$. "Instantaneous rate" and "tangent slope" are one number read two ways: as a rate (motion, growth) and as a slope (geometry).

**Derivative notation.** The limit above is called the **derivative** of $f$ at $a$.

- $f'(a)$ is read "f prime of a."
- $f'(x)$ is the rule that gives that number for every allowed $x$.
- With $y=f(x)$, the symbol $\frac{dy}{dx}$ means the same thing. Read the $d$ as "a tiny change in," and treat the whole symbol as one name for the limit of (change in $y$) over (change in $x$). It is not a fraction whose $d$'s you cancel.

**Units.** $f'(a)$ has units of (units of $f$) per (unit of $x$).

#### Worked Example 1 (complete): the slope of $x^2$ at any point

Goal: find $f'(a)$ for $f(x)=x^2$, with $a$ a fixed number.

| Step | Line | Reason |
| --- | --- | --- |
| 1 | $\dfrac{f(a+h)-f(a)}{h}$ | Definition of the average rate (secant slope) |
| 2 | $\dfrac{(a+h)^2-a^2}{h}$ | Substitute $f(x)=x^2$, using parentheses around $a+h$ |
| 3 | $\dfrac{a^2+2ah+h^2-a^2}{h}$ | Square of a binomial |
| 4 | $\dfrac{2ah+h^2}{h}$ | $a^2-a^2=0$ (a number plus its opposite) |
| 5 | $\dfrac{h\,(2a+h)}{h}$ | Factoring out the common factor $h$ |
| 6 | $2a+h$ for $h\neq 0$ | Cancel the factor $h$. This is allowed because a limit only looks at $h$ *near* 0, never at 0 |
| 7 | $\lim_{h\to0}(2a+h)=2a$ | $2a+h$ is continuous in $h$, so substitute $h=0$ |
| 8 | $f'(a)=2a$, so $f'(x)=2x$ | Name the result with derivative notation |

Reading the result: $f'(3)=6$, $f'(1)=2$, $f'(0)=0$ (flat at the bottom of the parabola), and $f'(-2)=-4$ (falling).

#### Worked Example 2 (complete): tangent line and units for the tile

*Question.* For $A(x)=x^2$ (side $x$ in m, area in m²), find the rate of change of area at $x=3$ with units, and the tangent line there.

1. **Rate.** $A'(3)=2\cdot3=6$. Units are m² of area per m of side, written $6\ \text{m}^2/\text{m}$. Keeping "m² per m" rather than simplifying to "m" preserves the meaning: area gained per unit of side added.
2. **Meaning.** At side 3 m, each extra metre of side adds about 6 m². These are the two strips, each 3 m long. The word "about" matters because the full one-metre window gains 7 m² (Stage 1), and the extra 1 m² is the corner $h^2$ with $h=1$.
3. **Point.** $A(3)=9$, so $P=(3,9)$.
4. **Tangent line.** $y-9=6(x-3)$, so $y=6x-9$. Reason: point-slope form with the slope from step 1.
5. **Check by substitution.** The line meets $y=x^2$ where $x^2=6x-9$, that is $(x-3)^2=0$, so only at $x=3$. This is consistent with the line touching at $P$ and not crossing there.

#### Faded Example 1: the farm plot

A square plot has side $x$ km and area $f(x)=x^2$ km². Find the instantaneous rate of change of area at $x=5$, with units. Steps 1–3 are given.

1. Quotient at $a=5$: $\dfrac{(5+h)^2-25}{h}$.
2. Expand: $\dfrac{25+10h+h^2-25}{h}$.
3. Combine: $\dfrac{10h+h^2}{h}$.

> [!question] Faded Example 1 — finish the last three lines  
> Cancel the common factor, take the limit as $h\to0$, and state the result with units and a one-sentence meaning.

> [!check]- Answer & Why  
> Factoring gives $\dfrac{h(10+h)}{h}=10+h$ for $h\neq0$. The limit as $h\to0$ is $10$, so $f'(5)=10$ km² per km.
>
> Meaning: when the side is 5 km, each extra kilometre of side adds about 10 km² of area, which is the two strips of length 5 km each. The cancellation is legal because $h\neq0$ throughout the limit. Only the simplified form $10+h$ is then evaluated at $h=0$.

#### Faded Example 2: a shifted parabola

> [!question] Faded Example 2 — only the setup is given  
> For $f(x)=x^2+1$, the quotient is $\dfrac{[(a+h)^2+1]-[a^2+1]}{h}$. Finish the derivation to get $f'(a)$, then explain in one sentence why the answer matches the one for $x^2$.

> [!check]- Answer & Why  
> The numerator is $a^2+2ah+h^2+1-a^2-1=2ah+h^2$. Dividing by $h$ gives $2a+h$, and the limit is $2a$, so $f'(a)=2a$.
>
> The $+1$ cancels in the subtraction. Adding 1 shifts the whole graph up without changing how steep it is anywhere, the same "shifts" idea you met with graph transformations.

### First-Principles Mechanism & Misconceptions

**Why the limit gives the slope.** Two different points $P$ and $Q$ on a graph determine exactly one line. As $Q$ slides toward $P$, the secant line rotates, and its slope $2a+h$ (for $x^2$) approaches a fixed number. The tangent line is defined as the line through $P$ with that limiting slope. "First principles" means using only this definition (the difference quotient and a limit) with no shortcut rules.

**Why the algebra is legal.** At $h=0$ the quotient is $0/0$ and has no value. For every $h\neq0$ it equals the simplified form $2a+h$. A limit looks only at $h\neq0$ near 0, which is the "limit versus value" distinction from earlier. So the limit of the messy quotient equals the limit of the simplified one, and that is just $2a$.

**Boundary condition.** The two sides ($h>0$ and $h<0$) must agree. If they do not, there is no single tangent slope (see the non-example below).

```mermaid
flowchart LR
  A["Secant slope through P and Q<br/>(f(a+h) - f(a)) / h"] -->|"h is not 0, so expand and cancel h"| B["Simplified quotient<br/>2a + h"]
  B -->|"Q slides to P: h tends to 0 from both sides"| C["Limit<br/>2a"]
  C -->|"name the number"| D["f'(a) = 2a<br/>tangent slope = instantaneous rate"]
```

#### Misconception 1 — "The instantaneous rate means dividing by $h=0$."

> [!question] Predict  
> A classmate sets $h=0$ directly in $\dfrac{(3+h)^2-9}{h}$. What do they get, and can it be the instantaneous rate?

> [!check]- Answer & Why (Refute)  
> They get $\dfrac{9-9}{0}=\dfrac00$. Division is the inverse of multiplication, so $0/0=k$ would mean $0=0\cdot k$. That is true for *every* number $k$, so there is no single value, and division by zero stays undefined. Physically, no side added means no area gained, and the quotient cannot say how fast area grows per metre.

**Repair.** The instantaneous rate is never a quotient evaluated at $h=0$. It is the limit of quotients at $h\neq0$. The safe order is to simplify while $h\neq0$, which removes the division, and only then let $h\to0$ in the simplified expression. The final substitution of $0$ into $2a+h$ is not a division by zero, because the division was already done.

#### Misconception 2 — "A tangent line can meet a curve only once."

> [!question] Predict  
> The tangent to $y=x^2$ at $(1,1)$ meets the parabola only once, which makes the claim feel true. Test it on $f(x)=x^3-3x$ at $(1,-2)$.
>
> (a) Use the difference quotient to find the slope at $a=1$. Hint: $(1+h)^3=1+3h+3h^2+h^3$.  
> (b) Write the tangent line.  
> (c) Find every point where that line meets the curve.

> [!check]- Answer & Why (Refute)  
> (a) $f(1+h)=1+3h+3h^2+h^3-3-3h=-2+3h^2+h^3$, so $f(1+h)-f(1)=3h^2+h^3$. The quotient is $3h+h^2$ for $h\neq0$, with limit $0$. The slope is $0$.
>
> (b) The tangent is the horizontal line $y=-2$.
>
> (c) Solve $x^3-3x=-2$, which is $x^3-3x+2=0$. This factors as $(x-1)^2(x+2)=0$, so $x=1$ (double) or $x=-2$. The line also meets the curve at $(-2,-2)$, since $f(-2)=-8+6=-2$.
>
> The tangent at $(1,-2)$ meets the curve twice, so the claim is false.

**Repair.** A tangent is defined by local direction, which is the slope as a limit. It is not defined by counting intersections. Parabolas and circles bend one way throughout, so their tangents happen to meet them once. A curve that changes how it bends can cross its tangent far from the touching point. The reverse also fails. The vertical line $x=1$ meets $y=x^2$ only at $(1,1)$, yet it is not the tangent, because the tangent has slope 2 and a vertical line has no slope. So "meets once" is neither necessary nor sufficient. The double factor $(x-1)^2$ is the multiplicity-2 signal: at that point the line touches the curve without crossing it.

### Contrasting Cases

All four cases use the same procedure: form the quotient, rewrite it while $h\neq0$, then take the limit.

| Case | Function and point | Quotient after rewriting ($h\neq0$) | Limit as $h\to0$ | Reading |
| --- | --- | --- | --- | --- |
| A | $x^2$ at $a=3$ (tile, m²/m) | $6+h$ | $6$ | Rising; 6 m² per m |
| B | $x^2$ at $a=-2$ | $-4+h$ | $-4$ | Falling (negative slope) |
| C | $3x+1$ at any $a$ | $3$ (no $h$ left) | $3$ | Secant slope equals tangent slope |
| D (non-example) | $\lvert x\rvert$ at $a=0$ | $1$ if $h>0$, $-1$ if $h<0$ | does not exist | The two sides disagree, so no single tangent slope |

**What varies and what stays fixed.**

- **A and B:** the quotient depends on $h$ because the graph bends. The limit still exists, and its sign tells you whether the graph rises or falls there.
- **C:** a straight line does not bend, so every secant has the same slope as the line, 3. This is the constant slope you proved with similar triangles.
- **D:** each side gives a constant, but the constants differ ($1$ and $-1$). By the one-sided-limits idea, the two-sided limit fails, so there is no instantaneous rate at that point.

**Same point, different questions.** For the tile at $a=3$, the average over a one-metre window is $7$ m²/m, while the instantaneous rate is $6$ m²/m. They answer different questions.

### Exit Check (Unassisted Production)

Answer each question on paper before opening its answer.

> [!question] Exit Check 1 — Mechanism recall  
> Derive $f'(a)$ for $f(x)=x^2$ in four moves (quotient, expand and simplify, cancel, limit). Then say why cancelling $h$ is allowed even though $h$ is heading to $0$.

> [!check]- Answer & Why  
> $\dfrac{(a+h)^2-a^2}{h}=\dfrac{2ah+h^2}{h}=2a+h$ for $h\neq0$, and $\lim_{h\to0}(2a+h)=2a$, so $f'(a)=2a$.
>
> Cancelling is allowed because the limit only uses values of $h$ near 0 but not equal to 0. At $h\neq0$ the factor $h$ is a legitimate nonzero divisor.

> [!question] Exit Check 2 — Discrimination  
> For $f(x)=x^2$, classify each expression as an average rate (secant slope), an instantaneous rate (tangent slope), or not a number at all:  
> (i) $\dfrac{f(3.5)-f(3)}{0.5}$ (ii) $\lim_{h\to0}\dfrac{f(3+h)-f(3)}{h}$ (iii) $\dfrac{f(3+0)-f(3)}{0}$

> [!check]- Answer & Why  
> (i) Average rate: $\dfrac{12.25-9}{0.5}=6.5$, the slope of a secant over a window of width $0.5$.  
> (ii) Instantaneous rate, $f'(3)=6$, the tangent slope.  
> (iii) Not a number: it is $0/0$.
>
> Only (ii) uses a limit, which is why it can report the rate at a single input.

> [!question] Exit Check 3 — Discrimination  
> Which of these lines is the tangent to $y=x^2$ at $(1,1)$?  
> (a) $x=1$ (b) $y=2x-1$ (c) $y=3x-2$ (d) $y=1$

> [!check]- Answer & Why  
> Only (b). Its slope is $f'(1)=2$ and it passes through $(1,1)$.
>
> - (a) meets the parabola once but is vertical, with no slope, so "meets once" does not make a tangent.
> - (c) has slope 3 and is the $h=1$ secant. It meets the parabola again, since $x^2=3x-2$ gives $x=1$ or $x=2$.
> - (d) has slope 0 and meets the parabola again at $(-1,1)$.

> [!question] Exit Check 4 — Novel transfer (new function)  
> For $f(x)=x^2-4x$, derive $f'(a)$ with the difference quotient. Then evaluate $f'(2)$ and say what it tells you about the graph near $x=2$.

> [!check]- Answer & Why  
> The numerator is $(a+h)^2-4(a+h)-(a^2-4a)=2ah+h^2-4h$. Dividing by $h$ gives $2a-4+h$, and the limit is $f'(a)=2a-4$.
>
> At $a=2$, $f'(2)=0$, so the tangent is horizontal. In vertex form $f(x)=(x-2)^2-4$, the point $(2,-4)$ is the vertex, which is the minimum. The graph is momentarily neither rising nor falling there.

> [!question] Exit Check 5 — Novel transfer (units in context)  
> A toy cart is released at $t=0$, and its distance from the start is $s(t)=t^2$ metres after $t$ seconds. Find its speed at the instant $t=4$ s, with units. Then compare it to its average speed from $t=4$ to $t=5$ and explain the difference.

> [!check]- Answer & Why  
> The slope rule is the same as before, so $s'(t)=2t$. At $t=4$, $s'(4)=8$ m/s: at that instant the cart's distance is changing at 8 metres per second.
>
> The average speed from $t=4$ to $t=5$ is $\dfrac{25-16}{1}=9$ m/s, which is $8+h$ with $h=1$. It is larger because the cart keeps speeding up during that second, so the window includes faster moments than the one at $t=4$.

> [!question] Exit Check 6 — Spiral link  
> For the straight line $y=3x+1$, use the difference quotient to find the instantaneous rate at any $a$. Why does the quotient contain no $h$ here, when for $x^2$ it contained $2a+h$?

> [!check]- Answer & Why  
> $\dfrac{[3(a+h)+1]-[3a+1]}{h}=\dfrac{3h}{h}=3$ for every $h$, so the rate is $3$ everywhere. It equals the slope from the earlier "slope as rate of change" work.
>
> A line has the same slope between any two of its points (similar triangles), so shrinking the window changes nothing. A parabola bends, so its secant slopes change as the window changes, and the limit is needed to pin down one value.

### Retention Anchors

**Primitives**

- Average rate over a window of width $h$ equals the secant slope $\dfrac{f(a+h)-f(a)}{h}$.
- Instantaneous rate equals tangent slope equals $f'(a)=\lim_{h\to0}\dfrac{f(a+h)-f(a)}{h}$.
- For $f(x)=x^2$, the quotient simplifies to $2a+h$, so $f'(a)=2a$ and $f'(x)=2x$.
- Units are (output units) per (input unit). For the tile, $6\ \text{m}^2/\text{m}$ at side 3 m.
- $\frac{dy}{dx}$ is one symbol for the same limit, not a fraction to cancel.

**Causal edges**

- $h\neq0$ in the limit, so cancelling $h$ is legal, so the rewritten quotient has a limit even though $h=0$ gives $0/0$.
- The graph bends, so the quotient depends on $h$. The graph is straight, so it does not (Case C).
- Left and right approaches must agree, or there is no single tangent slope (Case D).
- Slope as a limit, a local direction, defines the tangent. Counting intersections does not.

**Refuted misconceptions**

- ✗ "Plug in $h=0$" → ✓ Simplify with $h\neq0$ first, then let $h\to0$.
- ✗ "A tangent meets a curve only once" → ✓ The tangent to $x^3-3x$ at $(1,-2)$ also meets the curve at $(-2,-2)$. A vertical line can meet $y=x^2$ once without being tangent.

**Bridge to the next unit.** This unit turned average rates into one instantaneous rate. The next unit turns to accumulation: how many small contributions add up to a total.
