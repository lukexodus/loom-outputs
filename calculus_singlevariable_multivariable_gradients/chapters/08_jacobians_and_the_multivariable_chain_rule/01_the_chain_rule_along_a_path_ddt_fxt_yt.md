## The chain rule along a path: d/dt f(x(t), y(t))

### Advance Organizer

**Where you are.** This opens Chapter 8. Chapters 1–7 gave you slopes of one-variable functions, then slopes of surfaces `z = f(x, y)`, then the gradient. This unit joins them: what happens to `f` when the point `(x, y)` is not fixed but moves as time passes?

**Two tools you already own** (one-sentence refreshers):

- *The gradient and directional derivative (ch07.it02):* $\nabla f = (f_x, f_y)$ packages the east and north slopes into one vector, and the slope in a unit direction $u$ is $D_u f = \nabla f \cdot u$.
- *The chain rule (ch03.it03):* when one function feeds another, their local linear approximations compose, so rates multiply: $(f\circ g)'(t) = f'(g(t))\,g'(t)$.

**The problem this unit solves.** Suppose $f$ takes two inputs, but both inputs are driven by one clock $t$. You could substitute the formulas and differentiate. That works for small formulas, but it fails when $f$ is known only through its slopes (a contour map, a table of measurements), and it hides *why* the answer has the shape it has. We want a rule built from $f$'s slopes and the motion's speeds.

**Vocabulary pre-trained (we use these precisely):**

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Path $r(t) = (x(t), y(t))$ | A recipe giving a position at every time $t$ | $r(t) = (2t, t^2)$: at $t=1$ you are at $(2,1)$ |
| Velocity $r'(t)$ | The path differentiated one coordinate at a time, $(x'(t), y'(t))$ | $r'(t) = (2, 2t)$ |
| Speed $\lvert r'(t)\rvert$ | Length of the velocity arrow, $\sqrt{x'^2 + y'^2}$ (Pythagorean theorem) | at $t=1$: $\sqrt{4+4} \approx 2.83$ |
| $df/dt$ | Rate of change of $f$ *as seen by the mover* | defined below |

*Convention:* we work with two inputs $(x, y)$ for drawing, then extend to $n$ inputs at the end.

> [!question] Entry Prediction  
> A hiker walks on a hillside whose height is $f(x,y)$ meters. At the hiker's spot, the ground rises $0.2$ m per meter walked east and $0.3$ m per meter walked north. The hiker's velocity is $1.5$ m/s east and $0.5$ m/s north. **How fast, in m/s, is the hiker gaining altitude?** Commit to a number *and* a one-line reason before opening the answer. Candidates: $0.3$, $0.45$, $0.5$, $0.75$.

> [!check]- Answer & Why  
> **0.45 m/s.** In one second the hiker moves $1.5$ m east, which climbs $0.2 \times 1.5 = 0.30$ m. The hiker also moves $0.5$ m north, which climbs $0.3 \times 0.5 = 0.15$ m. The two climbs add: $0.45$.
>
> - $0.3$ counts only the east motion and ignores the north motion.
> - $0.5$ adds the two slopes ($0.2 + 0.3$) and ignores how fast the hiker moves in each direction. A slope is "height per meter" and a speed is "meters per second"; you must multiply them to get "height per second."
> - $0.75$ multiplies the wrong pairs (east slope with north speed, and so on).
>
> Each direction contributes *its slope × its speed*, and the contributions add. The rest of the unit proves that this is no coincidence.

### Concrete-to-Abstract Model

#### Step 1: Concrete (numbers only)

The hiker used the pattern

$$
\underbrace{0.45}_{\text{climb rate, m/s}} = \underbrace{0.2}_{f_x,\ \text{m/m}} \cdot \underbrace{1.5}_{x',\ \text{m/s}} + \underbrace{0.3}_{f_y,\ \text{m/m}} \cdot \underbrace{0.5}_{y',\ \text{m/s}}
$$

The units check: (m/m)·(m/s) = m/s on each term. Now we replace "I guessed it works" with a derivation.

#### Step 2: A path and its velocity, checked by hand

Take $r(t) = (2t, t^2)$. Then $r(1) = (2, 1)$ and $r(1.01) = (2.02, 1.0201)$. The displacement is

$$
r(1.01) - r(1) = (0.02,\ 0.0201).
$$

The velocity is $r'(1) = (2, 2)$, so $r'(1)\cdot 0.01 = (0.02, 0.02)$. These nearly match, and the tiny gap ($0.0001$ in the second coordinate) shrinks faster than the time step.

> **Meaning of the velocity vector:** $r(t+\Delta t) - r(t) \approx r'(t)\,\Delta t$. It is the arrow tangent to the path, and its length is the speed.

#### Step 3: Derive the rule (every step justified)

Let the path be at $(a, b) = (x(t), y(t))$ at time $t$.

1. **Start from the tangent-plane approximation** (ch06): for a small step $(h, k)$,

   $$
   f(a+h,\, b+k) \approx f(a,b) + f_x(a,b)\,h + f_y(a,b)\,k,
   $$

   with an error that shrinks faster than the step length $\sqrt{h^2+k^2}$.
2. **Describe the step by the clock.** Over a short time $\Delta t$, Step 2 gave $h = \Delta x \approx x'(t)\,\Delta t$ and $k = \Delta y \approx y'(t)\,\Delta t$.
3. **Apply the approximation.** The change in $f$ along the path is $\Delta f = f(r(t+\Delta t)) - f(r(t)) \approx f_x\,\Delta x + f_y\,\Delta y$. The partials are evaluated at the *current point* $(a,b)$.
4. **Substitute the clock-based steps:** $\Delta f \approx \big(f_x\,x'(t) + f_y\,y'(t)\big)\,\Delta t$.
5. **Divide by $\Delta t$:** $\dfrac{\Delta f}{\Delta t} \approx f_x\,x'(t) + f_y\,y'(t)$.
6. **Let $\Delta t \to 0$.** The left side becomes $df/dt$ by definition of derivative. The neglected error was smaller than the step length, and the step length is $|r'|\,\Delta t$, which is proportional to $\Delta t$. So error$/\Delta t \to 0$ and the approximation becomes equality.

$$
\boxed{\frac{d}{dt} f\big(x(t), y(t)\big) = f_x\big(r(t)\big)\,x'(t) + f_y\big(r(t)\big)\,y'(t) = \nabla f\big(r(t)\big)\cdot r'(t)}
$$

#### Step 4: Structure diagram

The diagram shows how $t$ reaches $f$. There are two routes, one through $x$ and one through $y$. Each edge carries the local slope of that link.

```mermaid
graph LR
  T["t (clock)"] -->|"x'(t)"| X["x(t)"]
  T -->|"y'(t)"| Y["y(t)"]
  X -->|"f_x"| F["f(x, y)"]
  Y -->|"f_y"| F
```

Each route contributes one term, (slope of the first link) × (slope of the second link), exactly the single-variable chain rule. Here there are two routes, so the contributions are added.

The next picture shows the same rule geometrically at one point of the path used in the worked example below, $r(t) = (\cos t, \sin t)$ at $t = \pi/4$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 285" width="340" role="img" aria-label="Gradient and velocity vectors at one point of a circular path (svg_diagram)">  
 <title>Gradient and velocity at one point of a circular path (svg_diagram)</title>  
 <line x1="30" y1="150" x2="320" y2="150" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <line x1="150" y1="270" x2="150" y2="42" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <circle cx="150" cy="150" r="100" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="220.7" cy="79.3" r="3.5" fill="currentColor" />  
 <line x1="220.7" y1="79.3" x2="276" y2="51.7" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="220.7" y1="79.3" x2="182" y2="40" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#ah)" />  
 <text x="284" y="56" font-size="14" fill="currentColor">∇f</text>  
 <text x="172" y="34" font-size="14" fill="currentColor">r′(t)</text>  
 <text x="226" y="100" font-size="12" fill="currentColor">P</text>  
 <text x="20" y="278" font-size="12" fill="currentColor">path: r(t) = (cos t, sin t)</text>  
</svg>

*Solid arrow:* $\nabla f = (1, 0.5)$. *Dashed arrow:* $r'(t) = (-0.71, 0.71)$. The angle between them is more than $90^\circ$, so their dot product is negative, so $f$ is *decreasing* along the path at this moment.

#### Invariants (true for every path and every $f$ where the rule applies)

- **Evaluate $\nabla f$ at the point $r(t)$, not "at $t$."** $f$'s slopes depend on *where you are*; $t$ only decides where that is.
- **One term per input.** Each input that depends on $t$ adds one slope × speed term.
- **It contains the one-variable chain rule.** If $f$ depends on $x$ only, the $y$ term vanishes and we recover $f'(x)\,x'(t)$.
- **It contains the directional derivative.** Write $r' = |r'|\,u$ with $u$ a unit vector. Then $df/dt = \nabla f\cdot|r'|u = |r'|\,D_u f$: *speed × slope in the direction of motion*.

> [!note] Spiral link (ch07.it04: gradients and level sets)  
> If the path stays on a level curve $f(x,y) = c$, then $f$ never changes, so $df/dt = 0$, so $\nabla f \cdot r' = 0$. The gradient is perpendicular to the velocity, which is the tangent of the level curve. The path rule *reproduces* the perpendicularity you derived earlier.

> [!note] Spiral link (ch04.it03: implicit differentiation and related rates)  
> Differentiating $F(x,y) = c$ with respect to $x$ and "treating $y$ as an unknown function of $x$" is this rule with the clock $t$ replaced by $x$. Setting $x(t) = t$ gives $F_x + F_y\,\tfrac{dy}{dx} = 0$, hence $\tfrac{dy}{dx} = -F_x/F_y$. Related rates do the same with $t$ as the actual time.

### Worked → Faded Practice + Misconception Repair

#### Worked example: $f(x,y) = x^2 y$ along $r(t) = (\cos t, \sin t)$

We compute $df/dt$ **two ways** and demand that they agree. Agreement is the verification.

**Method A, substitute first.**

1. Put the path into $f$: $f(t) = \cos^2 t\cdot\sin t$. *Why:* now $f$ is an ordinary one-variable function of $t$.
2. Differentiate with the product rule and the chain rule on $\cos^2 t$:

   $$
   \frac{df}{dt} = \big(2\cos t\cdot(-\sin t)\big)\sin t + \cos^2 t\cdot\cos t = -2\cos t\,\sin^2 t + \cos^3 t.
   $$

**Method B, the path rule.**

1. Partials of $f$ with the other variable frozen: $f_x = 2xy$, $f_y = x^2$. *Why:* the gradient is the vector of partials.
2. Velocity: $x'(t) = -\sin t$, $y'(t) = \cos t$.
3. Evaluate the partials **at the point** $(x,y) = (\cos t, \sin t)$: $f_x = 2\cos t\,\sin t$, $f_y = \cos^2 t$. *Why:* the rule needs $\nabla f(r(t))$.
4. Combine:

   $$
   \frac{df}{dt} = (2\cos t\,\sin t)(-\sin t) + (\cos^2 t)(\cos t) = -2\cos t\,\sin^2 t + \cos^3 t.
   $$

**Agreement:** A and B give the same expression.

**Numeric spot check at $t = \pi/4$** (where $\cos t = \sin t = \tfrac{\sqrt2}{2} \approx 0.7071$):

| Piece | Value |
| --- | --- |
| $\nabla f = (2xy,\ x^2)$ at $(0.7071, 0.7071)$ | $(1,\ 0.5)$ |
| $r'(\pi/4) = (-\sin t,\ \cos t)$ | $(-0.7071,\ 0.7071)$ |
| Dot product | $-0.7071 + 0.3536 = -0.3536 = -\tfrac{\sqrt2}{4}$ |
| Formula $-2\cos t\sin^2 t + \cos^3 t$ | $-0.7071 + 0.3536 = -0.3536$ |

A direct difference quotient with $\Delta t = 0.001$ gives about $-0.35$, matching the table. These are the vectors drawn in the SVG above.

#### Faded example

> [!question] Faded Example: you finish it  
> Let $f(x,y) = x\,y^2$ and $r(t) = (2t,\ t^2)$. The partials are $f_x = y^2$ and $f_y = 2xy$, and the velocity is $r'(t) = (2,\ 2t)$.  
> (a) Rewrite $f_x$ and $f_y$ **in terms of $t$** by putting $x = 2t$, $y = t^2$ in them.  
> (b) Combine them with the velocity to get $df/dt$.  
> (c) Check by substituting the path into $f$ first and differentiating.

> [!check]- Answer & Why  
> (a) $f_x = y^2 = (t^2)^2 = t^4$ and $f_y = 2xy = 2(2t)(t^2) = 4t^3$. *Why:* the rule needs the gradient at the current point $r(t)$, so every $x$ and $y$ must be replaced by its path formula.  
> (b) $\dfrac{df}{dt} = t^4\cdot 2 + 4t^3\cdot 2t = 2t^4 + 8t^4 = 10\,t^4.$  
> (c) $f(t) = (2t)(t^2)^2 = 2t^5$, so $\dfrac{df}{dt} = 10\,t^4$. ✓  
> *Spot check at $t=1$:* the point is $(2,1)$, so $\nabla f = (1, 4)$ and $r' = (2,2)$, giving $2 + 8 = 10$. ✓

#### Misconception 1: "Only one term matters: $df/dt = f_x\,x'(t)$"

This feels natural because the *first* input is the one we usually think of as "moving." Refute it with the worked example at two moments.

- **At $t = 0$:** the point is $(1, 0)$ and $r'(0) = (0, 1)$, so the walker heads **due north**. The east term gives $f_x x' = 0\cdot 0 = 0$. The true rate, by Method A or B, is $-2(1)(0) + 1 = \mathbf{1}$. All of the change comes from the term the misconception drops, $f_y y' = 1\cdot 1$. Substitution agrees: near $t=0$, $f = \cos^2 t\,\sin t \approx t$, which has slope $1$.
- **At $t = \pi/4$:** $f_x x' = -0.7071$ alone and $f_y y' = +0.3536$ alone. Neither equals the true $-0.3536$; only the *sum* does.

> **Repair:** each input that moves contributes (its slope) × (its speed). Dropping a term is the same error as the hiker ignoring the north-bound half of the walk.

#### Misconception 2: "$\partial f/\partial t$ and $df/dt$ are the same thing"

They answer different questions. A function can even have one equal to zero while the other is not.

- If $f = f(x,y)$ has **no $t$ input**, then $\partial f/\partial t = 0$, yet $df/dt \neq 0$ along a moving path, as the worked example shows.
- If $f = f(x,y,t)$ has $t$ **explicitly** (for example a temperature map that changes through the day), the linear approximation has three inputs: $\Delta f \approx f_x\Delta x + f_y\Delta y + f_t\Delta t$. Dividing by $\Delta t$ gives

$$
\frac{df}{dt} = f_x\,x'(t) + f_y\,y'(t) + \frac{\partial f}{\partial t}.
$$

The last term has a coefficient of $1$ because the clock advances at one unit of time per unit of time.

| Symbol | Question it answers | Example with $f(x,y,t) = xy + t$, path $x=t^2,\ y=3t$ |
| --- | --- | --- |
| $\partial f/\partial t$ | Rate of change if you **stand still** and only time passes | $1$ |
| $df/dt$ | Rate of change **seen by the mover** | $y\cdot 2t + x\cdot 3 + 1 = 9t^2 + 1$ |

*Check by substitution:* $f = t^2\cdot 3t + t = 3t^3 + t$, so $df/dt = 9t^2 + 1$. ✓ At $t=1$ the stationary rate is $1$ but the mover sees $10$.

#### Boundary conditions (when the rule applies and when it breaks)

- $x(t)$ and $y(t)$ must be differentiable at $t$ (no corner or cusp in the path there), or $r'(t)$ does not exist.
- $f$ must be differentiable at $r(t)$; continuous partials are enough. If $f$ has only partials without being locally linear, step 3 of the derivation fails.
- If the path stands still ($r'(t) = 0$), then $df/dt = 0$, because all the terms are slope × 0.
- The rule gives an *instantaneous* rate. Over a long time you must integrate it, not multiply.

#### Bridge: why later subjects use this exact formula

The derivation never used the number of inputs. For $f(x_1,\dots,x_n)$ with every $x_i$ depending on $t$:

$$
\frac{df}{dt} = \sum_{i=1}^{n} \frac{\partial f}{\partial x_i}\,x_i'(t) = \nabla f \cdot x'(t),
$$

since $\Delta f \approx \sum f_{x_i}\Delta x_i$ and you divide by $\Delta t$. Two uses you will meet:

- **Physics:** any field (temperature, pressure, a scalar energy landscape) sampled along a moving object's trajectory has a time rate given by $\nabla(\text{field}) \cdot \text{velocity}$.
- **Machine learning:** a quantity that depends on a parameter vector $w = (w_1,\dots,w_n)$, observed while those parameters change with time, changes at rate $\nabla f \cdot w'(t)$.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation (no notes)  
> In your own words, explain (a) why dividing $\Delta f \approx f_x\Delta x + f_y\Delta y$ by $\Delta t$ produces $f_x x' + f_y y'$, (b) why $\nabla f$ must be evaluated at $r(t)$ and not at $t$, and (c) what goes wrong if you apply the rule to $f(x,y,t) = xy + t$ and forget the $\partial f/\partial t$ term.

> [!check]- Answer & Why  
> (a) $\Delta x/\Delta t \to x'(t)$ and $\Delta y/\Delta t \to y'(t)$ by the definition of the derivative. The slopes $f_x, f_y$ do not involve $\Delta t$ and pass through unchanged. The leftover error shrinks faster than the step length, which is proportional to $\Delta t$, so error$/\Delta t \to 0$.  
> (b) $f$ is a function of position. Its slopes $f_x(x,y)$ and $f_y(x,y)$ depend on the *location* where we measure them, and $t$ matters only through which location the path occupies at that time. Plugging $t$ into $f_x$ would be a type error (a time used as a coordinate).  
> (c) You would miss the contribution from $f$ changing with the clock even at a fixed place. In the example $df/dt = 9t^2 + 1$ and the forgotten term is the "$+1$." The mover sees the spatial change *plus* the stationary rate $\partial f/\partial t$.

> [!question] Exit Check 2: novel application (compute, then cross-check)  
> (a) Let $f(x,y) = x^2 + xy$ and $r(t) = (t^2,\ t^3)$. Find $df/dt$ with the path rule, then find it again by substituting first. At $t=1$, what is the value?  
> (b) At a point, a surface has $\nabla f = (3, 4)$, and a walker moves with velocity $(4, -3)$ m/s. Find $df/dt$ and say what it tells you about the walker's direction relative to the contour line.  
> (c) A drone flies along $x = 2t$, $y = t$ (meters) through a temperature field $T(x,y,t) = 0.1x + 0.3y + 0.5t$ (°C). Find $\partial T/\partial t$ and $dT/dt$ with units, and check by substitution.

> [!check]- Answer & Why  
> (a) $f_x = 2x + y$, $f_y = x$; $x' = 2t$, $y' = 3t^2$. At the path: $f_x = 2t^2 + t^3$ and $f_y = t^2$. So $df/dt = (2t^2 + t^3)(2t) + t^2(3t^2) = 4t^3 + 2t^4 + 3t^4 = 4t^3 + 5t^4$. Substitution: $f = t^4 + t^5$, so $df/dt = 4t^3 + 5t^4$. ✓ At $t = 1$: $9$.  
> (b) $df/dt = 3\cdot 4 + 4\cdot(-3) = 0$. The first-order change is zero, so the walker moves along the contour line. This agrees with $\nabla f \perp r'$, which means the velocity is tangent to the level curve. (Check: $(3,4)\cdot(4,-3) = 0$.)  
> (c) $\partial T/\partial t = 0.5$ °C/s (hold position fixed, let time pass). $dT/dt = 0.1(2) + 0.3(1) + 0.5 = 1.0$ °C/s. Substitution: $T = 0.2t + 0.3t + 0.5t = t$, so $dT/dt = 1$ °C/s. ✓ The drone sees twice the stationary rate because it also flies into warmer ground.

### Retention Anchors

**Core primitives**

- Path $r(t) = (x(t), y(t))$: a position for each time. Velocity $r'(t) = (x'(t), y'(t))$: the tangent arrow, with $r(t+\Delta t) - r(t) \approx r'(t)\Delta t$.
- Path rule: $\dfrac{d}{dt}f(r(t)) = \nabla f(r(t))\cdot r'(t) = f_x x' + f_y y'$.
- Total derivative $df/dt$ (the mover's rate) versus partial $\partial f/\partial t$ (the stationary rate, only if $t$ is an explicit input).

**Causal edges**

- Linear approximation of $f$ + linear approximation of the path ⇒ divide by $\Delta t$ ⇒ dot product.
- Velocity $= |r'|\,u$ ⇒ $df/dt = |r'|\,D_u f$ (speed × directional slope).
- Motion along a level curve ⇒ $df/dt = 0$ ⇒ $\nabla f \perp r'$.
- Explicit $t$ in $f$ adds $\partial f/\partial t \cdot 1$ to $df/dt$.

**Boundary conditions**

- $f$ and the path must be differentiable (continuous partials suffice).
- Evaluate $\nabla f$ at $r(t)$, never at $t$.
- Every moving input contributes a term; dropping one is wrong.
- The rule is an instantaneous rate, valid for $n$ inputs: $df/dt = \sum f_{x_i}\,x_i'(t)$.

**Verification habit:** compute by the rule, compute by substituting first, and compare at one numeric time.

**Next unit (ch08.it02):** we ask what changes when there is not one function $f$ but several, all fed by the same inputs.
