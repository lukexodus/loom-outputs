## Critical points and the shape of a graph

### Advance Organizer

**Where you are.** You can compute derivatives. Chapter 4 starts *using* them.

**The problem solved.** Where does a quantity peak or bottom out, and how can you know without plotting hundreds of points?

**Two refreshers.**

- **Local linearity:** near a point $c$, $f(c+h) \approx f(c) + f'(c)h$, so the derivative is the slope of the best straight-line copy of the graph.
- **Failure of differentiability:** $f'(c)$ does not exist at jumps, corners, cusps or vertical tangents.

**Words you need first.**

| Term | Plain meaning |
| --- | --- |
| **Interior point** $c$ of the domain | $f$ is defined on both sides of $c$, at least for a short distance |
| **Endpoint** | An edge of the domain, with room on one side only |
| **Local maximum** at $c$ | $f(c) \ge f(x)$ for every $x$ in the domain near $c$ |
| **Local minimum** at $c$ | $f(c) \le f(x)$ for every $x$ in the domain near $c$ |
| **Extremum** | A maximum or a minimum |
| **Increasing on an interval** | Whenever $p < q$ in that stretch of inputs, $f(p) < f(q)$ |

> [!question] Entry Prediction  
> A ball has height $s(t) = 20t - 5t^2$ meters after $t$ seconds. It is at its highest at $t = 2$.
>
> 1. What sign does $\dfrac{s(2+h) - s(2)}{h}$ have for a small **positive** $h$? For a small **negative** $h$?
> 2. If some function has derivative $0$ at a point, must that point be a top or a bottom?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Negative for $h > 0$, positive for $h < 0$.** The top is higher than its neighbors, so the numerator is negative on both sides. Dividing by $h$ keeps that sign when $h > 0$ and flips it when $h < 0$.
> 2. **No.** $f(x) = x^3$ has $f'(0) = 0$, yet it is lower just to the left of $0$ and higher just to the right. You will prove this below.

### Concrete-to-Abstract Model

#### Step 1: the concrete case

The ball's velocity is $s'(t) = 20 - 10t$, in meters per second.

- At $t = 1$, $s'(1) = 10 > 0$: the ball is rising.
- At $t = 3$, $s'(3) = -10 < 0$: the ball is falling.
- At $t = 2$, $s'(2) = 0$: the ball is at the top, $s(2) = 20$ m.

Now look closely at the top. Expanding gives $s(2+h) = 20 - 5h^2$, so

$$
\frac{s(2+h) - s(2)}{h} = \frac{-5h^2}{h} = -5h \qquad (h \ne 0)
$$

| $h$ | $-0.1$ | $-0.01$ | $0.01$ | $0.1$ |
| --- | --- | --- | --- | --- |
| $s(2+h)$ | $19.95$ | $19.9995$ | $19.9995$ | $19.95$ |
| quotient $-5h$ | $+0.5$ | $+0.05$ | $-0.05$ | $-0.5$ |

The quotients are positive on the left and negative on the right. They close in on one shared value, and the only number that positive and negative values can both close in on here is $0$.

#### Step 2: what the sign of $f'$ tells you at one point

Suppose $f'(c) = L > 0$. We show that nearby points on the right are higher than $f(c)$, and nearby points on the left are lower.

1. By definition, $\dfrac{f(c+h) - f(c)}{h}$ approaches $L$ as $h \to 0$.
2. Play the $\varepsilon$–$\delta$ game with tolerance $\varepsilon = L/2$. There is a $\delta > 0$ such that for $0 < |h| < \delta$, the quotient is within $L/2$ of $L$.
3. So the quotient is bigger than $L - L/2 = L/2$, which is **positive**.
4. A positive fraction has a numerator and denominator with the same sign:
   - $h > 0$ gives $f(c+h) > f(c)$.
   - $h < 0$ gives $f(c+h) < f(c)$.

If $f'(c) < 0$, the same steps give the reverse: higher on the left, lower on the right.

**Limit of this result:** it compares each neighbor *with $c$*. It does not say that any two neighbors are in order with each other. For that, you need information about $f'$ on a whole interval (Step 4).

#### Step 3: Fermat's theorem

> **Fermat's theorem.** If $f$ has a local extremum at an **interior** point $c$, and $f'(c)$ exists, then $f'(c) = 0$.

Derivation for a local maximum:

1. **Use the maximum.** For small $h$ of either sign, $f(c+h) - f(c) \le 0$. Being interior is what lets $h$ take both signs.
2. **Right side, $h > 0$.** A number $\le 0$ divided by a positive number gives a quotient $\le 0$.
3. **Left side, $h < 0$.** A number $\le 0$ divided by a negative number gives a quotient $\ge 0$.
4. **Limits keep $\le$ and $\ge$.** Suppose quotients that are all $\le 0$ had a limit $M > 0$. With $\varepsilon = M/2$, nearby quotients would exceed $M/2 > 0$, which is a contradiction. So the right-hand limit is $\le 0$. The same argument shows the left-hand limit is $\ge 0$.
5. **Use differentiability.** Both one-sided limits equal $f'(c)$. So $f'(c) \le 0$ and $f'(c) \ge 0$, which forces $f'(c) = 0$.

For a local minimum, every inequality in steps 1 to 3 reverses, and the conclusion is the same.

A **critical point** is an interior point $c$ of the domain where $f'(c) = 0$ **or** $f'(c)$ does not exist. (Some books also count endpoints. We do not.)

So every interior local extremum is at a critical point. The reverse is **not** promised: critical points are only *candidates*.

#### Step 4: from one point to a whole interval

We borrow one result without proof.

> **Mean Value Theorem (MVT).** If $f$ is continuous on $[p, q]$ and differentiable between $p$ and $q$, then some point $m$ between them has $f'(m) = \dfrac{f(q) - f(p)}{q - p}$.

In words: if a car averages $50$ km/h over a trip, then at some instant its velocity was exactly $50$ km/h.

Rearranged, $f(q) - f(p) = f'(m)(q - p)$. Since $q - p > 0$:

- If $f' > 0$ everywhere on the interval, then $f(q) > f(p)$, so $f$ is **increasing**.
- If $f' < 0$ everywhere on the interval, then $f(q) < f(p)$, so $f$ is **decreasing**.

This gives the classification rule. A **sign chart** is a record of whether $f'$ is $+$ or $-$ between consecutive critical points. If $f$ is continuous at $c$:

| $f'$ left of $c$ → right of $c$ | Graph | At $c$ |
| --- | --- | --- |
| $+ \to -$ | rises, then falls | local max |
| $- \to +$ | falls, then rises | local min |
| $+ \to +$ or $- \to -$ | keeps going the same way | neither |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" style="max-width:100%;height:auto">  
 <title>Four kinds of critical point (svg_diagram)</title>  
 <g fill="none" stroke="currentColor" stroke-width="2.5">  
 <path d="M 20 130 Q 80 -10 140 130" />  
 <path d="M 180 50 Q 240 190 300 50" />  
 <path d="M 340 145 C 380 35 420 145 460 35" />  
 <path d="M 500 50 L 560 120 L 620 50" />  
 </g>  
 <g stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4">  
 <line x1="48" y1="60" x2="112" y2="60" />  
 <line x1="208" y1="120" x2="272" y2="120" />  
 <line x1="368" y1="90" x2="432" y2="90" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="80" cy="60" r="4" />  
 <circle cx="240" cy="120" r="4" />  
 <circle cx="400" cy="90" r="4" />  
 <circle cx="560" cy="120" r="4" />  
 </g>  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="80" y="20">local max</text>  
 <text x="240" y="20">local min</text>  
 <text x="400" y="20">neither</text>  
 <text x="560" y="20">corner min</text>  
 <text x="80" y="170">f′: + then −</text>  
 <text x="240" y="170">f′: − then +</text>  
 <text x="400" y="170">f′: + then +</text>  
 <text x="560" y="170">f′: − then +</text>  
 <text x="80" y="190">f′(c) = 0</text>  
 <text x="240" y="190">f′(c) = 0</text>  
 <text x="400" y="190">f′(c) = 0</text>  
 <text x="560" y="190">f′(c) undefined</text>  
 </g>  
</svg>

The whole procedure:

```mermaid
flowchart TD
    A["Function f and its domain"] --> B["Compute f'"]
    B --> C["Find interior points where f' is 0 or does not exist"]
    C --> D["Critical points: candidates only"]
    D --> E{"Is f continuous at c?"}
    E -->|No| F["Compare f values near c directly"]
    E -->|Yes| G{"Sign of f' from left to right of c"}
    G -->|"plus to minus"| H["Local max"]
    G -->|"minus to plus"| I["Local min"]
    G -->|"no change"| J["Neither"]
```

**The invariant:** a zero or missing derivative *nominates* a point. The **change of sign** decides what it is.

### Worked → Faded Practice + Misconception Repair

#### Worked example: $f(x) = 3x^4 - 4x^3$

**1. Differentiate and factor.** Factoring lets you read signs without heavy arithmetic.

$$
f'(x) = 12x^3 - 12x^2 = 12x^2(x - 1)
$$

**2. Find critical points.** $f'$ is a polynomial, so it exists everywhere. By the zero-product property, $f'(x) = 0$ at $x = 0$ and $x = 1$.

**3. Build the sign chart.** These two points cut the number line into three pieces. A factor like $(x - 1)$ can change sign only at its own zero, so each piece has one sign.

| Interval | $12x^2$ | $x - 1$ | $f'(x)$ | $f$ is |
| --- | --- | --- | --- | --- |
| $x < 0$ | $+$ | $-$ | $-$ | decreasing |
| $0 < x < 1$ | $+$ | $-$ | $-$ | decreasing |
| $x > 1$ | $+$ | $+$ | $+$ | increasing |

**4. Classify.** $f$ is continuous, so the rule applies.

- At $x = 0$: $- \to -$, so **neither**, even though $f'(0) = 0$.
- At $x = 1$: $- \to +$, so **local min**, with value $f(1) = -1$.

**5. Check with numbers.** $f(-0.1) = 0.0043$, $f(0) = 0$, $f(0.1) = -0.0037$. The values go straight down through $x = 0$, as the chart said.

#### Faded example: you finish it

> [!question] Classify the critical points of $f(x) = x^3 - 3x + 1$  
> **Step 1 (done):** $f'(x) = 3x^2 - 3 = 3(x - 1)(x + 1)$
>
> **Step 2:** The critical points are $x =$ ____ and ____.
>
> **Step 3:** Fill in the signs.
>
| Interval | left piece | middle piece | right piece |
| --- | --- | --- | --- |
| sign of $f'$ | ____ | ____ | ____ |
>
> **Step 4:** Name each critical point's type and compute $f$ there.

> [!check]- Answer & Why  
> **Critical points:** $x = -1$ and $x = 1$, since one factor is zero at each.
>
> **Signs:** $+,\ -,\ +$. Test points give $f'(-2) = 9$, $f'(0) = -3$, $f'(2) = 9$.
>
> **$x = -1$:** $+ \to -$ means the graph rises then falls, so it is a **local max** with $f(-1) = 3$.
>
> **$x = 1$:** $- \to +$ means it falls then rises, so it is a **local min** with $f(1) = -1$.
>
> Note that $f(10) = 971$ is far above $3$. "Local" only compares with nearby inputs.

#### Misconception repair 1: "$f'(c) = 0$ guarantees a max or a min"

Take $f(x) = x^3$ at $c = 0$:

$$
\frac{f(0+h) - f(0)}{h} = \frac{h^3}{h} = h^2
$$

The quotient is **positive on both sides**, so $f$ is lower on the left and higher on the right. Its limit is still $0$, because strictly positive values can shrink to zero.

Fermat's theorem runs one way only: interior extremum (with $f'$ existing) ⟹ $f' = 0$.

#### Misconception repair 2: "Every maximum occurs where $f' = 0$"

**Corner.** Take $g(x) = 4 - |x - 1|$, which has its maximum value $4$ at $x = 1$.

$$
\frac{g(1+h) - g(1)}{h} = \frac{-|h|}{h}
$$

This equals $-1$ for $h > 0$ and $+1$ for $h < 0$. The one-sided limits disagree, so $g'(1)$ does not exist. The point is still critical, and the sign change $+ \to -$ still identifies the maximum.

**Endpoint.** Take $f(x) = x$ with domain $[0, 1]$. The maximum is at $x = 1$, where the slope is $1$. Only $h < 0$ is allowed there, so Fermat's right-side inequality is unavailable.

#### Where the method breaks

- **Jumps.** Let $f(x) = x^2$ for $x \ne 0$ and $f(0) = 1$. The signs go $- \to +$, yet $x = 0$ is a local **max**. The sign rule needs continuity at $c$.
- **Gaps in the domain.** $f(x) = 1/x$ has $f'(x) = -1/x^2 < 0$ wherever it is defined, yet $f(-1) = -1 < f(1) = 1$. It decreases on each side of $0$ separately, not across the gap. Also, $0$ is not a critical point because it is not in the domain.

### Bridge: where this goes in Physics and Machine Learning

This is a preview and is not part of the exit check.

**Downhill steps (ML).** A *loss* $L(w)$ measures how wrong a model is when its adjustable number is $w$. *Gradient descent* updates $w_{\text{new}} = w - \eta L'(w)$, where $\eta > 0$ is a small step size. Local linearity shows why this goes downhill:

$$
L(w_{\text{new}}) \approx L(w) + L'(w)(w_{\text{new}} - w) = L(w) - \eta\,[L'(w)]^2
$$

The subtracted term is never negative. If $L'(w) = 0$, the update stops moving, whether or not $w$ is a minimum.

**Two inputs.** Let $f(x, y) = (x-1)^2 + (y+2)^2$. At an interior minimum $(a, b)$, freezing $y = b$ leaves a one-variable function of $x$ that must also have a minimum, so Fermat applies. The same holds with $x$ frozen:

$$
2(a - 1) = 0, \qquad 2(b + 2) = 0 \quad\Longrightarrow\quad (a, b) = (1, -2)
$$

This pair of slice slopes, $(2(x-1),\ 2(y+2))$, is called the **gradient**.

**Chain rule along a path.** Start at $(a, b)$, move in direction $(u, v)$, and set $g(t) = (a + tu - 1)^2 + (b + tv + 2)^2$. The chain rule you already know gives

$$
g'(0) = 2(a-1)\,u + 2(b+2)\,v = \big(2(a-1),\ 2(b+2)\big) \cdot (u, v)
$$

The slope in any direction is the gradient **dotted** with that direction.

**Physics.** For motion along a line with potential energy $U(x)$, the force is $F = -U'(x)$. Resting positions (zero force) are therefore critical points of $U$.

### Exit Check (Production & Transfer)

Work all three on paper, without looking back.

> [!question] 1. Explain the cause  
> A differentiable function has a local **minimum** at an interior point $c$. Using the signs of difference quotients, explain why $f'(c) = 0$. Which step fails if $c$ is an endpoint?

> [!check]- Answer & Why  
> Near a minimum, $f(c+h) - f(c) \ge 0$.
>
> - For $h > 0$ the quotient is $\ge 0$, so the right-hand limit is $\ge 0$.
> - For $h < 0$ the quotient is $\le 0$, so the left-hand limit is $\le 0$.
>
> Differentiability makes both limits equal $f'(c)$. The only number that is both $\ge 0$ and $\le 0$ is $0$.
>
> At an endpoint, $h$ can take only one sign. You get only one of the two inequalities, so nothing forces $f'(c) = 0$.

> [!question] 2. Apply it to a loss function  
> Let $L(w) = (w^2 - 4)^2$.
>
> - (a) Find and classify every critical point.
> - (b) Gradient descent starts exactly at $w = 0$. Using $w_{\text{new}} = w - \eta L'(w)$, what happens, and is that good?

> [!check]- Answer & Why  
> **(a)** The chain rule gives $L'(w) = 2(w^2 - 4)(2w) = 4w(w-2)(w+2)$, so the critical points are $-2, 0, 2$.
>
| Interval | $w<-2$ | $-2<w<0$ | $0<w<2$ | $w>2$ |
| --- | --- | --- | --- | --- |
| $L'$ | $-$ | $+$ | $-$ | $+$ |
>
> - $w = -2$: $- \to +$, local min, $L = 0$.
> - $w = 0$: $+ \to -$, local max, $L = 16$.
> - $w = 2$: $- \to +$, local min, $L = 0$.
>
> **(b)** $L'(0) = 0$, so $w_{\text{new}} = 0$ forever. This is bad: it is stuck at a local **maximum**. A zero derivative says "flat", not "best".

> [!question] 3. Judge a claim  
> $f$ is differentiable everywhere and $f'(x) = (x-2)^2(x+1)$. A classmate says: "$f$ has extrema at both $x = -1$ and $x = 2$, because $f'$ is zero at both." Decide, and justify.

> [!check]- Answer & Why  
> **Only half right.** The factor $(x-2)^2$ is never negative, so the sign of $f'$ (away from $x = 2$) comes from $(x + 1)$.
>
> The signs are $-$ for $x < -1$, then $+$ on $(-1, 2)$, then $+$ for $x > 2$.
>
> - $x = -1$: $- \to +$, a **local min**. Differentiability guarantees the continuity the rule needs.
> - $x = 2$: $+ \to +$, **neither**. The graph flattens for an instant and keeps rising.
>
> You never needed a formula for $f$: the signs of $f'$ carry the shape.

### Retention Anchors

**Core primitives**

- **Critical point:** an interior domain point where $f' = 0$ or $f'$ does not exist.
- **Sign chart:** the sign of $f'$ on each piece between critical points (and any domain gaps).

**Causal edges**

- $f'(c) > 0$ → the quotient is positive near $c$ → lower just left, higher just right.
- Interior extremum → quotients have opposite (or zero) signs on the two sides → if $f'(c)$ exists, it is $0$.
- $f' > 0$ on an interval → (by MVT) $f$ increases on that interval.
- Sign change in $f'$ at a point of continuity → local max ($+ \to -$) or local min ($- \to +$).

**Boundary conditions**

- $f' = 0$ does not guarantee an extremum ($x^3$).
- An extremum can occur where $f'$ does not exist (corner) or at an endpoint.
- The sign rule needs continuity at $c$.
- Increasing or decreasing conclusions hold on one unbroken interval at a time.
