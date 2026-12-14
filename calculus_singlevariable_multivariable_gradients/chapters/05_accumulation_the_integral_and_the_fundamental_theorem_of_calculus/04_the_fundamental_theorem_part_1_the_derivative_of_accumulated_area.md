## The Fundamental Theorem, part 1: the derivative of accumulated area

### Advance Organizer

**Where you are.** Chapter 5 defined the integral as a limit of Riemann sums and gave it rules: signed area, additivity, linearity, bounds. So far, every integral you could compute needed a geometry trick or a sum-of-squares formula. This unit connects the integral to the derivative from Chapters 2-3.

**What you already own.**

- The integral of $f$ from $a$ to $b$ is the signed area under $f$.
- Additivity: $\int_a^c = \int_a^b + \int_b^c$.
- The bounds $m(b-a) \le \int_a^b f \le M(b-a)$.
- Continuity: the limit equals the value.
- The chain rule: rates multiply along a pipeline.
- Local linearity: near $x$, a function behaves like a line.

**Problem solved here.** You will let the right edge of the area slide and ask: how fast does the area grow? The answer is surprisingly simple. By the end you will differentiate "the area up to $x^2$" by hand, unaided.

**Two new ideas (budget: 2).**

1. The *accumulation function* $A(x)$ and the fact $A'(x) = f(x)$.
2. A *variable upper limit* combined with the chain rule.

**Pre-trained terms.**

- **Dummy variable:** the letter inside an integral, as in $\int_0^x f(t)\,dt$, is just a placeholder, like the index in sigma notation. We use $t$ inside so that $x$ is free to name the right edge.
- **Sliver:** a thin strip of area.
- **Squeeze:** trap a quantity between two others that share a limit.

**Default taken.** To keep this unit within its two-idea budget, the multivariable bridge is limited to the single-knob chain pattern. Handling several knobs at once is deferred to later chapters.

> [!question] Entry Prediction  
> Let $A(x)$ be the area under the line $y = t$ from $t = 0$ to $t = x$. Slide the right edge from $x = 2$ to $x = 2.01$. Roughly how much area is added? Dividing by the nudge $0.01$, what rate of growth does that suggest for $A$ at $x=2$, and how does it compare to the height of the line at $t = 2$?

> [!check]- Answer & Why  
> The added strip is about $0.01$ wide and about $2$ tall (the line's height near $t=2$), so it adds about $2 \times 0.01 = 0.02$. The growth rate is then about $0.02/0.01 = 2$, which is exactly the height of the line at the edge. The area grows at a rate equal to the height at the moving edge: tall edge, fast growth. The rest of this unit shows that this is a theorem, not a coincidence.

### Concrete-to-Abstract Model

**Concrete.** A car's speed at time $t$ is $v(t) = 3$ m/s (constant). Distance travelled up to time $x$ is rate × time, $3x$ meters. That is the area of a rectangle $3$ tall and $x$ wide. Its rate of change is $\frac{d}{dx}(3x) = 3$, which is the speed. Nothing is surprising yet.

**Representational.** Now let the speed vary: $v(t) = t$ m/s. The area under $y=t$ from $0$ to $x$ is a triangle with base $x$ and height $x$:

$$
A(x) = \tfrac12 \cdot x \cdot x = \tfrac{x^2}{2}.
$$

Then $A'(x) = x$, which is again the height of the graph at the right edge. Check at $x=2$ with a table of $\frac{A(2+h)-A(2)}{h}$, where $A(2)=2$:

| $h$ | $A(2+h)$ | difference quotient |
| --- | --- | --- |
| 1 | 4.5 | 2.5 |
| 0.1 | 2.205 | 2.05 |
| 0.01 | 2.02005 | 2.005 |

The quotients settle toward $2 = f(2)$.

**Abstract.** Define the **accumulation function** for a continuous $f$ and a fixed starting point $a$:

$$
A(x) = \int_a^x f(t)\,dt.
$$

It outputs "area gathered so far", as a function of where the right edge sits.

(svg_diagram) *The sliver over $[x, x+h]$ is trapped between a short rectangle and a tall rectangle.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 230" role="img" aria-label="(svg_diagram) Sliver of area between x and x+h, bounded by a rectangle of height m and a rectangle of height M">  
 <line x1="30" y1="190" x2="400" y2="190" stroke="currentColor" stroke-width="1.5" />  
 <line x1="30" y1="20" x2="30" y2="190" stroke="currentColor" stroke-width="1.5" />  
 <polyline points="30,172 110,152 200,120 260,100 380,66" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" />  
 <rect x="200" y="100" width="60" height="90" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,4" />  
 <rect x="200" y="120" width="60" height="70" fill="currentColor" fill-opacity="0.2" stroke="currentColor" stroke-width="1.5" />  
 <text x="200" y="208" text-anchor="middle" font-size="13" fill="currentColor">x</text>  
 <text x="260" y="208" text-anchor="middle" font-size="13" fill="currentColor">x+h</text>  
 <text x="230" y="158" text-anchor="middle" font-size="13" fill="currentColor">m·h</text>  
 <text x="272" y="96" font-size="13" fill="currentColor">M·h (dashed)</text>  
 <text x="300" y="52" font-size="13" fill="currentColor">f</text>  
 <text x="36" y="36" font-size="12" fill="currentColor">height</text>  
</svg>

Here $m$ is the lowest height of $f$ on $[x, x+h]$ and $M$ is the highest. The true sliver area lies between the shaded rectangle and the dashed one.

**Spiral link (local linearity).** Chapter 2 said that near $x$, a differentiable function looks like a line: $A(x+h) \approx A(x) + A'(x)\,h$. The sliver is exactly $A(x+h) - A(x)$. This unit shows that the "line" for $A$ near $x$ has slope $f(x)$.

#### Derivation, step by step (the invariant)

1. **Isolate the sliver.** By additivity, $A(x+h) = A(x) + \int_x^{x+h} f(t)\,dt$, so

   $$
   A(x+h) - A(x) = \int_x^{x+h} f(t)\,dt.
   $$
2. **Bound it.** Take $h > 0$. A continuous function on a closed interval attains a lowest value $m_h$ and a highest value $M_h$ (accepted here without proof). The bounds property gives

   $$
   m_h\,h \le \int_x^{x+h} f(t)\,dt \le M_h\,h.
   $$
3. **Divide by $h>0$.** The direction of the inequalities is unchanged:

   $$
   m_h \le \frac{A(x+h)-A(x)}{h} \le M_h.
   $$
4. **Squeeze.** As $h \to 0$, the interval $[x, x+h]$ shrinks to the single point $x$. Because $f$ is continuous at $x$, every value of $f$ on that interval is forced toward $f(x)$. So $m_h \to f(x)$ and $M_h \to f(x)$. The middle expression is trapped, so its limit exists:

   $$
   A'(x) = \lim_{h\to0}\frac{A(x+h)-A(x)}{h} = f(x).
   $$
5. **Negative $h$.** The same sandwich works with the interval $[x+h, x]$ and signs handled by the same bounds property. The two one-sided limits agree.

**Invariant:** *The rate at which area accumulates equals the height of the graph at the moving edge.*

**Boundary conditions.**

- *Continuity is essential.* If $f$ jumps at $x$, the squeeze fails: $m_h$ and $M_h$ approach different numbers. Example: $f(t)=0$ for $t<0$ and $f(t)=1$ for $t \ge 0$, starting at $a=-1$. Then $A(x)=0$ for $x\le0$ and $A(x)=x$ for $x \ge 0$. That has a corner at $0$, so $A'(0)$ does not exist.
- *The lower limit only shifts $A$ by a constant.* For another start $c$, additivity gives $\int_c^x f = \int_c^a f + \int_a^x f$. The first piece does not depend on $x$, so it vanishes when differentiated.

#### Forward bridge (Physics 02 and Machine Learning)

Suppose a knob $x$ sets where accumulation stops, through a link $u = g(x)$, so the accumulated quantity is $A(g(x))$. By the chain rule:

$$
\frac{d}{dx}A(g(x)) = \underbrace{A'(g(x))}_{\text{rate of area at the edge}}\cdot\underbrace{g'(x)}_{\text{how fast the edge moves}} = f(g(x))\cdot g'(x).
$$

In physics, $s=\int_0^{T} v(t)\,dt$ is the position reached when the stopping time $T$ depends on a setting; its sensitivity is $v(T)\cdot\frac{dT}{d(\text{setting})}$. In machine learning, a cost accumulated up to a cutoff that depends on a parameter has the same form: *rate at the cutoff × how fast the cutoff moves*. Later chapters let several knobs feed one output; the chain rule will then add one such product per knob. Each product is the single-knob pattern you learn here.

```mermaid
flowchart LR
  X["knob x"] -- "g'(x): edge speed" --> U["edge position u = g(x)"]
  U -- "f(u): area rate at the edge" --> A["accumulated area A(u)"]
  A --> R["d/dx = f(g(x)) · g'(x)"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: differentiate $\displaystyle \int_0^{x^2} \sin t\,dt$

*Goal: find $\frac{d}{dx}\int_0^{x^2}\sin t\,dt$ with no area formula available.*

1. **Name the layers.** The outer function is $A(u) = \int_0^u \sin t\,dt$, and the inner is $u = g(x) = x^2$. The expression is $A(g(x))$. *Why:* the chain rule needs a labelled pipeline.
2. **Outer rate.** $\sin$ is continuous everywhere, so the squeeze applies and $A'(u) = \sin u$. *Why:* the rate of accumulation equals the integrand evaluated at the edge.
3. **Inner rate.** $g'(x) = 2x$. *Why:* it is how fast the edge moves as $x$ changes.
4. **Multiply, substituting the edge.** $A'(g(x))\cdot g'(x) = \sin(x^2)\cdot 2x$. *Why:* rates multiply along a pipeline.

$$
\frac{d}{dx}\int_0^{x^2}\sin t\,dt = 2x\sin(x^2).
$$

#### Faded Example

Differentiate $\displaystyle \frac{d}{dx}\int_2^{x^3} e^t\,dt$. Fill each blank, then open the answer.

- Outer function: $A(u)=\int_2^u e^t\,dt$, so $A'(u) = \underline{\ \ }$.
- Inner function: $g(x) = \underline{\ \ }$, so $g'(x) = \underline{\ \ }$.
- Combine: $A'(g(x))\cdot g'(x) = \underline{\ \ }$.

> [!question] Faded Step  
> Complete the three blanks and give the final derivative. Does the lower limit $2$ matter?

> [!check]- Answer & Why  
> $A'(u) = e^u$, $g(x)=x^3$, $g'(x)=3x^2$, so the result is $e^{x^3}\cdot 3x^2$. The lower limit $2$ does not matter. It sets only the constant $\int_2^a e^t\,dt$ in the difference between $A$ and any other starting point, and a constant has derivative $0$. Also, $e^t$ is continuous, so the squeeze applies.

#### Misconception 1: "$\frac{d}{dx}\int_a^x f = f(x) - f(a)$"

This feels natural because "end minus start" shows up in the integral. Test it with $f(t)=t$ and $a=1$. By additivity, the area from $1$ to $x$ is the triangle up to $x$ minus the triangle up to $1$:

$$
A(x) = \tfrac{x^2}{2} - \tfrac12, \qquad A'(x) = x.
$$

But $f(x)-f(1) = x-1 \ne x$. A numeric check agrees: $A(3)=4$ and $A(3.01)=4.03005$, so the quotient is $3.005 \approx 3 = f(3)$, not $2$. The lower limit contributes a constant, which differentiates to $0$. It does not subtract $f(a)$.

#### Misconception 2: "$\frac{d}{dx}\int_0^{x^2} f = f(x^2)$"

This forgets that the edge is moving at speed $g'(x)$. Test with $f(t)=t$: $\int_0^{x^2} t\,dt = \frac{(x^2)^2}{2} = \frac{x^4}{2}$, and its derivative is $2x^3$. The wrong rule gives $f(x^2)=x^2$. The correct rule gives $f(x^2)\cdot 2x = x^2\cdot 2x = 2x^3$ ✓. In the extreme, $f(t)=1$ gives $\int_0^{x^2}1\,dt = x^2$ with derivative $2x$, not $1$.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain why $\frac{A(x+h)-A(x)}{h}$ is squeezed toward $f(x)$. Which two earlier facts do you use (one about integrals, one about $f$), and what goes wrong if $f$ has a jump at $x$?

> [!check]- Answer & Why  
> The numerator equals the sliver $\int_x^{x+h} f$ by additivity. The bounds property traps the sliver between $m_h h$ and $M_h h$, so after dividing by $h$ the quotient lies between the lowest and highest heights of $f$ on the shrinking interval. Continuity at $x$ forces both $m_h$ and $M_h$ toward $f(x)$, so the quotient follows. With a jump at $x$, the lows and highs approach different values from the two sides, no single limit squeezes the quotient, and $A$ has a corner instead of a derivative.

> [!question] Novel application  
> Differentiate $\displaystyle \frac{d}{dx}\int_1^{\sin x}\sqrt{1+t^2}\,dt$. Name the outer rate and the inner rate before multiplying.

> [!check]- Answer & Why  
> The outer function is $A(u)=\int_1^u\sqrt{1+t^2}\,dt$ with $A'(u)=\sqrt{1+u^2}$, valid because the integrand is continuous. The inner function is $g(x)=\sin x$ with $g'(x)=\cos x$. The product is $\sqrt{1+\sin^2 x}\cdot\cos x$. The edge moves at speed $\cos x$ and the area rate at the edge is $\sqrt{1+\sin^2 x}$, so both factors are needed. The lower limit $1$ plays no role in the derivative.

### Retention Anchors

**Core primitives**

- $A(x)=\int_a^x f(t)\,dt$ is area gathered so far, as a function of the right edge.
- The sliver $A(x+h)-A(x)=\int_x^{x+h}f$ is trapped between $m_h h$ and $M_h h$.
- $A'(x)=f(x)$, so the area grows at a rate equal to the height at the moving edge.

**Causal edges**

- Additivity isolates the sliver, and the bounds property sandwiches it.
- Continuity at $x$ makes the min and max converge to $f(x)$, and the squeeze delivers the limit.
- A moving edge $g(x)$ adds a second link, so the rates multiply: $\frac{d}{dx}\int_a^{g(x)}f = f(g(x))\,g'(x)$.

**Boundary conditions**

- $f$ must be continuous at $x$. A jump gives a corner in $A$, not a derivative.
- The lower limit only shifts $A$ by a constant, so it never affects the derivative.
- Forgetting $g'(x)$ is the signature error. Check it with $f(t)=1$ or $f(t)=t$.

**Next unit.** The following unit turns this fact into a fast way to compute areas, so you can stop chasing slivers.
