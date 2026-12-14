## Gradients and level sets: perpendicularity and contour spacing

### Advance Organizer

**Where you are.** This is the fourth unit of Chapter 7. You can already compute the gradient $\nabla f = (f_x, f_y)$, and you know that stepping a small distance in a unit direction $u$ changes $f$ at the rate $D_u f = \nabla f \cdot u = |\nabla f|\cos\theta$.

**Two one-line refreshers.**

- *Steepest ascent (ch07.it03):* $|\nabla f|\cos\theta$ is largest when $\theta = 0$, so $\nabla f$ points straight uphill and its length is the uphill rate.
- *Level curves (ch06.it01):* the level curve at height $c$ is the set of all points $(x, y)$ with $f(x, y) = c$, like a contour line on a hiking map.

**Problems this unit solves.**

1. Given a formula and a point, find the tangent line to the contour through that point.
2. Given a contour map, decide where the ground is steepest.

**Words used below.**

- **Tangent line:** the line a curve looks like when you zoom in on one point.
- **Normal vector:** an arrow perpendicular to a curve (or surface) at a point.
- **First-order change:** the part of a change that is proportional to the step size $t$. Leftovers like $t^2$ are *higher-order*: they shrink much faster than $t$.

**Three ideas to learn.**

1. $\nabla f$ is perpendicular to the level curve through the same point.
2. A normal vector gives the tangent line (in 2D) or tangent plane (in 3D).
3. Closer contours mean a larger $|\nabla f|$.

**Boundary for all three:** they need $\nabla f \neq 0$ at the point.

> [!question] Entry Prediction  
> The surface is $f(x, y) = x^2 + y^2$, a bowl. A hiker stands at $(3, 4)$ on the contour $f = 25$, a circle of radius 5. There $\nabla f = (6, 8)$. The hiker walks along the contour, so their altitude never changes.
>
> **Predict:** what angle does the hiker's walking direction make with $\nabla f$? Commit to a number of degrees and give a one-sentence reason before opening the answer.

> [!check]- Answer & Why  
> **90°.** Walking along the contour means $f$ has no first-order change. Since $D_u f = |\nabla f|\cos\theta$ and $|\nabla f| = 10 \neq 0$, we need $\cos\theta = 0$, so $\theta = 90°$. The rest of this unit turns that argument into a general rule and shows what it can do.

### Concrete-to-Abstract Model

#### Step 1: a grounded numerical experiment

Stay with the bowl $f = x^2 + y^2$ at $p = (3, 4)$, where $f(p) = 9 + 16 = 25$.

Two unit directions:

- **Gradient direction:** $u = \nabla f/|\nabla f| = (6, 8)/10 = (0.6, 0.8)$.
- **Tangent direction:** the radius points along $(3, 4)$. Swapping the entries and negating one gives a perpendicular, $(-4, 3)$, which has length 5. So $T = (-0.8, 0.6)$.

Take a step of length $t$ from $p$ in each direction and expand by hand:

- Along $T$: $(3 - 0.8t)^2 + (4 + 0.6t)^2 = 9 - 4.8t + 0.64t^2 + 16 + 4.8t + 0.36t^2 = 25 + t^2$.
- Along $u$: $(3 + 0.6t)^2 + (4 + 0.8t)^2 = 9 + 3.6t + 0.36t^2 + 16 + 6.4t + 0.64t^2 = 25 + 10t + t^2$.

| Step $t$ | Change in $f$ along $T$ | (change)$/t$ | Change in $f$ along $u$ | (change)$/t$ |
| --- | --- | --- | --- | --- |
| 0.1 | $0.01$ | $0.1$ | $1.01$ | $10.1$ |
| 0.01 | $0.0001$ | $0.01$ | $0.1001$ | $10.01$ |
| $t \to 0$ |  | $\to 0$ |  | $\to 10 = \lvert\nabla f\rvert$ |

Along $T$ the change is pure $t^2$, which is higher-order, so the first-order change is zero. Along $u$ the first-order change is $10t = |\nabla f|\,t$.

A straight step along the tangent line drifts slightly off the circle, by exactly that $t^2$. This is why we only claim the first-order change vanishes.

#### Step 2: the picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 420" width="100%" style="max-width:420px" role="img" aria-label="(svg_diagram) Level curves of x squared plus y squared; the gradient at (3,4) is perpendicular to the tangent line">  
<title>(svg_diagram) Gradient at (3, 4) is perpendicular to the level curve x² + y² = 25</title>  
<line x1="10" y1="190" x2="350" y2="190" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="180" y1="10" x2="180" y2="350" stroke="currentColor" stroke-opacity="0.35" />  
<text x="344" y="182" font-size="12" fill="currentColor">x</text>  
<text x="186" y="20" font-size="12" fill="currentColor">y</text>  
<circle cx="180" cy="190" r="120" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="5 4" />  
<circle cx="180" cy="190" r="150" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="180" y1="190" x2="270" y2="70" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="2 3" />  
<line x1="190" y1="10" x2="350" y2="130" stroke="`#dc2626`" stroke-width="2" />  
<line x1="270" y1="70" x2="306" y2="22" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#ah)" />  
<path d="M277.2,60.4 L286.8,67.6 L279.6,77.2" fill="none" stroke="currentColor" stroke-width="1.2" />  
<circle cx="270" cy="70" r="4" fill="currentColor" />  
<text x="246" y="88" font-size="12" text-anchor="end" fill="currentColor">(3, 4)</text>  
<text x="312" y="34" font-size="13" fill="`#2563eb`">∇f</text>  
<line x1="10" y1="368" x2="30" y2="368" stroke="`#2563eb`" stroke-width="2.5" />  
<text x="38" y="372" font-size="12" fill="currentColor">∇f = (6, 8): normal, points uphill</text>  
<line x1="10" y1="386" x2="30" y2="386" stroke="`#dc2626`" stroke-width="2" />  
<text x="38" y="390" font-size="12" fill="currentColor">tangent line 3x + 4y = 25</text>  
<line x1="10" y1="404" x2="30" y2="404" stroke="currentColor" stroke-width="2" />  
<text x="38" y="408" font-size="12" fill="currentColor">solid: f = 25, dashed: f = 16</text>  
</svg>

The gradient lies along the radius (dotted line), and the tangent line meets it at the right-angle mark. The inner dashed circle ($f = 16$) is lower ground, and $\nabla f$ points outward toward higher values.

#### Step 3: the general derivation

**Claim.** Let $p$ lie on the level curve $f(x, y) = c$, with $\nabla f(p) \neq 0$ and unit tangent direction $T$. Then $\nabla f(p) \cdot T = 0$.

1. **Along the curve, $f$ does not change.** Take a curve point $q$ near $p$. Then $f(q) - f(p) = c - c = 0$ exactly.
2. **The curve near $p$ looks like its tangent line.** So $q - p = tT + (\text{leftover})$, where $t$ is the step length and the leftover shrinks faster than $t$. That is what "tangent" means: the limit of secant lines.
3. **Use the linear approximation.** $f(q) - f(p) \approx \nabla f(p) \cdot (q - p) = t\,\nabla f(p)\cdot T + (\text{something faster than } t)$.
4. **Combine.** From steps 1 and 3, $0 \approx t\,\nabla f(p)\cdot T$ up to terms faster than $t$.
5. **Divide by $t$ and let $t \to 0$.** The leftovers vanish, so $\nabla f(p)\cdot T = 0$.

Because $\cos\theta = \dfrac{\nabla f\cdot T}{|\nabla f||T|} = 0$, the angle is $90°$.

**Cross-check by implicit differentiation (spiral from ch04.it03).** Differentiate $f(x, y) = c$ with respect to $x$, treating $y$ as a function of $x$:

$$
f_x + f_y\,\frac{dy}{dx} = 0 \quad\Longrightarrow\quad \frac{dy}{dx} = -\frac{f_x}{f_y}.
$$

The tangent direction is $T = (1, dy/dx) = (1, -f_x/f_y)$, so

$$
\nabla f \cdot T = f_x + f_y\left(-\frac{f_x}{f_y}\right) = 0.
$$

The slope you computed in Chapter 4 was this perpendicularity all along. On the circle, $-f_x/f_y = -6/8 = -3/4$, the same slope as the red line.

#### Step 4: normal vector gives tangent line or plane

If $n = \nabla f(p)$ is perpendicular to the curve at $p$, the tangent line is every point whose displacement from $p$ is perpendicular to $n$:

$$
\boxed{\;\nabla f(p)\cdot\big((x, y) - p\big) = 0\;}
$$

In three variables, a level surface $F(x, y, z) = c$ works the same way, giving the tangent plane $\nabla F(p)\cdot\big((x, y, z) - p\big) = 0$.

**Consistency check with the established tangent plane.** The graph $z = f(x, y)$ is the level surface $F = f(x, y) - z = 0$, with $\nabla F = (f_x, f_y, -1)$. The formula gives $f_x(x - a) + f_y(y - b) - (z - f(a, b)) = 0$. Solving for $z$ gives $z = f(a, b) + f_x(x - a) + f_y(y - b)$, exactly the tangent plane from Chapter 6. This is one rule, not two.

```mermaid
flowchart TD
  A["Level curve f(x,y)=c and a point p on it"] --> B["Compute grad f at p"]
  B --> C{"grad f at p equals 0?"}
  C -- yes --> D["Stop: no normal exists. The level set may cross itself or collapse to a point"]
  C -- no --> E["n = grad f(p) is the normal vector"]
  E --> F["Tangent line: n . (x - p) = 0"]
  E --> G["Contour gap d is about delta-c divided by length of n"]
```

#### Step 5: contour spacing

Suppose neighboring contours have heights $c$ and $c + \Delta c$. Start on contour $c$ and walk straight uphill, in direction $u = \nabla f/|\nabla f|$, for a distance $d$ until you reach the next contour.

1. The change in $f$ along the way is about $D_u f \cdot d = |\nabla f|\,d$.
2. That change must equal $\Delta c$.
3. So $d \approx \dfrac{\Delta c}{|\nabla f|}$.

Walking in a different direction at angle $\theta$ from $\nabla f$ needs the longer distance $\Delta c/(|\nabla f|\cos\theta)$. So the shortest gap between contours lies along the gradient. **Large $|\nabla f|$ means a small gap, so contours crowd together.**

Check on the bowl, where $|\nabla f| = 2r$, using heights $c = 1, 2, 3, \dots$ (radius $= \sqrt{c}$):

| Contours | True gap in radius | Predicted $\Delta c/\lvert\nabla f\rvert$ at inner radius |
| --- | --- | --- |
| $c = 1 \to 2$ | $1.414 - 1 = 0.414$ | $1/2 = 0.500$ |
| $c = 2 \to 3$ | $1.732 - 1.414 = 0.318$ | $1/2.828 = 0.354$ |
| $c = 3 \to 4$ | $2 - 1.732 = 0.268$ | $1/3.464 = 0.289$ |
| $c = 4 \to 5$ | $2.236 - 2 = 0.236$ | $1/4 = 0.250$ |

The gaps shrink as $r$ grows, matching the prediction. The prediction runs slightly high because $|\nabla f|$ itself grows across the gap.

#### Bridge to Physics and Machine Learning

All three ideas come from one engine: $\Delta f \approx \nabla f \cdot \Delta x$.

| Step direction | $\nabla f\cdot\Delta x$ | Consequence |
| --- | --- | --- |
| Parallel to $\nabla f$ | $+\lvert\nabla f\rvert\,\lvert\Delta x\rvert$ (maximum) | Steepest ascent |
| Perpendicular to $\nabla f$ | $0$ | Level curve; $\nabla f$ is normal |
| Any direction, with $\Delta f$ fixed at $\Delta c$ | $\lvert\Delta x\rvert = \Delta c/(\lvert\nabla f\rvert\cos\theta)$ | Contour spacing |

- **Physics 02:** for an electric potential $V$, the field is $\vec E = -\nabla V$. So field lines cross equipotentials at right angles, and the field is strong where equipotentials crowd.
- **Machine learning:** for a loss $L(w)$ over parameters $w = (w_1, \dots, w_n)$, the steepest-descent direction $-\nabla L$ crosses loss contours at right angles. Tightly packed contours signal a steep valley wall.
- **Next unit (ch08.it01):** we will let the input point itself change with time. The same "gradient dotted with a small step" idea will do the work.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: tangent line to $x^2 + y^2 = 25$ at $(3, 4)$

1. **Name the function.** Let $f(x, y) = x^2 + y^2$ so the curve is $f = 25$. *Why:* the recipe needs a function whose level curve is our curve.
2. **Check the point is on it.** $9 + 16 = 25$ ✓. *Why:* the formula only describes the tangent at a point of the curve.
3. **Compute the gradient.** $f_x = 2x$ and $f_y = 2y$, so $\nabla f(3, 4) = (6, 8)$. *Why:* this is the normal vector, and it is not zero, so the method applies.
4. **Write the tangent condition.** $6(x - 3) + 8(y - 4) = 0$. *Why:* the displacement from $p$ must be perpendicular to $n$.
5. **Simplify.** $6x + 8y = 18 + 32 = 50$, so $3x + 4y = 25$.
6. **Verify two ways.**
   - Slope: $-3/4$ equals $-f_x/f_y = -6/8$ ✓. The radius slope is $4/3$, and $(-3/4)(4/3) = -1$ ✓ (perpendicular slopes).
   - Distance: the line $3x + 4y = 25$ sits $25/\sqrt{3^2 + 4^2} = 5$ from the origin, equal to the radius, so it touches the circle once ✓.

#### Worked Example 2: sphere, three variables

Find the tangent plane to $x^2 + y^2 + z^2 = 14$ at $(1, 2, 3)$.

- Check: $1 + 4 + 9 = 14$ ✓.
- $F = x^2 + y^2 + z^2$ gives $\nabla F = (2x, 2y, 2z) = (2, 4, 6)$, nonzero.
- Plane: $2(x - 1) + 4(y - 2) + 6(z - 3) = 0$, so $2x + 4y + 6z = 28$, or $x + 2y + 3z = 14$.
- Check: the point gives $1 + 4 + 9 = 14$ ✓. The normal $(1, 2, 3)$ points along the radius, as it should for a sphere.

#### Worked Example 3: ranking steepness on a contour map

Contours are drawn every $\Delta c = 100$ m of elevation. At three spots we measure the *shortest* distance between adjacent contours: A is 200 m, B is 50 m, C is 100 m.

Apply $|\nabla f| \approx \Delta c/d$:

- A: $100/200 = 0.5$ m of rise per m of horizontal distance.
- B: $100/50 = 2$.
- C: $100/100 = 1$.

The ranking, steepest first, is **B > C > A**. Units are meters per meter, so B rises 2 m for every meter you walk toward it. Measure the shortest gap. A slanted measurement overestimates $d$ and so underestimates steepness.

#### Faded Example: ellipse $x^2 + 4y^2 = 20$ at $(2, 2)$

Steps 1 and 2 are done for you:

1. Let $f = x^2 + 4y^2$. Check: $4 + 16 = 20$ ✓.
2. $f_x = 2x$ and $f_y = 8y$.

> [!question] Faded Step  
> Finish the problem.
>
> 1. Compute $\nabla f(2, 2)$ and state why the method applies.
> 2. Write the tangent condition and simplify to a line equation.
> 3. Verify by checking the slope against $-f_x/f_y$.

> [!check]- Answer & Why
>
> 1. $\nabla f(2, 2) = (4, 16)$. It is nonzero, so a normal exists.
> 2. $4(x - 2) + 16(y - 2) = 0$, so $4x + 16y = 40$, which simplifies to $x + 4y = 10$.
> 3. The slope of $x + 4y = 10$ is $-1/4$, and $-f_x/f_y = -4/16 = -1/4$ ✓. Also, the tangent direction $(4, -1)$ gives $\nabla f \cdot (4, -1) = 16 - 16 = 0$ ✓. The point $(2, 2)$ satisfies the line: $2 + 8 = 10$ ✓.

#### Misconception repair

**Misconception 1: "The gradient is tangent to the level curve."**

It feels natural because "gradient" sounds like a slope, and slopes are tangent. But a tangent direction does not change $f$ to first order, while the gradient direction changes it fastest. In Step 1 we measured this: along $\nabla f$ the change is $25 + 10t + t^2$, which is not constant, so $\nabla f$ cannot lie along the contour. Also $(6, 8)\cdot(-4, 3) = -24 + 24 = 0$ says the tangent is perpendicular, not parallel.

**Misconception 2: "Level curves of different heights can cross."**

Suppose a point $p$ lay on both the $c = 1$ and $c = 2$ contours. Then $f(p) = 1$ and $f(p) = 2$, giving one input two outputs. That breaks the definition of a function, so it cannot happen.

What *can* happen is that one contour at a single height crosses *itself*, and only where $\nabla f = 0$. Take $f = x^2 - y^2$ at $c = 0$. Then $x^2 = y^2$, which is the X-shaped pair of lines $y = x$ and $y = -x$. They cross at the origin, where $\nabla f = (2x, -2y) = (0, 0)$. Another case is $f = x^2 + y^2$ at $c = 0$, which collapses to the single point $(0, 0)$, again where $\nabla f = 0$.

**Boundary condition.** At $\nabla f = 0$, the equation $\nabla f \cdot T = 0$ is satisfied by *every* $T$. It no longer picks out the curve's direction, so there is no normal and no tangent-line recipe. The linear approximation gives no first-order information there.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why $\nabla f$ must be perpendicular to the level curve. Your answer should mention (a) what happens to $f$ along the curve, (b) the linear approximation, and (c) the role of the angle formula. Then state when the argument fails.

> [!check]- Answer & Why  
> (a) Every point on the curve has the same height, so $f$ has zero change along the curve. (b) A small step along the curve is approximately $tT$ with $T$ tangent, and the linear approximation says the change in $f$ is approximately $t\,\nabla f\cdot T$ plus terms faster than $t$. (c) Setting this equal to zero and dividing by $t$ gives $\nabla f \cdot T = 0$, so $\cos\theta = 0$ and $\theta = 90°$. The argument fails to give a useful direction when $\nabla f = 0$, because then the dot product is zero for every $T$ and no normal exists.

> [!question] Exit Check 2: Novel application  
> The paraboloid $z = x^2 + y^2$ passes through $(1, 2, 5)$. Write it as a level surface $F(x, y, z) = 0$, find $\nabla F$ there, and give the tangent plane in the form $ax + by + cz = d$. Verify it against the tangent-plane formula $z = f(a, b) + f_x(x - a) + f_y(y - b)$.

> [!check]- Answer & Why  
> Let $F = x^2 + y^2 - z$. At $(1, 2, 5)$, $F = 1 + 4 - 5 = 0$ ✓. $\nabla F = (2x, 2y, -1) = (2, 4, -1)$, nonzero. The plane is $2(x - 1) + 4(y - 2) - (z - 5) = 0$, so $2x + 4y - z = 2 + 8 - 5 = 5$. Verification: with $f_x = 2$ and $f_y = 4$, the formula gives $z = 5 + 2(x - 1) + 4(y - 2) = 2x + 4y - 5$, which rearranges to $2x + 4y - z = 5$ ✓. The two routes agree because the graph is a level surface of $f(x, y) - z$.

> [!question] Exit Check 3: Transfer to contour spacing  
> For $f = x^2 + y^2$, compare the gap between the contours $c = 100$ and $c = 101$ with the gap between $c = 4$ and $c = 5$. Use $d \approx \Delta c/|\nabla f|$ at the inner contour, then check against the exact radii. Which pair is closer together, and why?

> [!check]- Answer & Why  
> At $c = 100$, $r = 10$ and $|\nabla f| = 2r = 20$, so $d \approx 1/20 = 0.05$. Exactly, $\sqrt{101} - 10 \approx 0.0499$ ✓. At $c = 4$, $r = 2$ and $|\nabla f| = 4$, so $d \approx 0.25$. Exactly, $\sqrt{5} - 2 \approx 0.236$ ✓. The $c = 100$ pair is about five times closer, because $|\nabla f|$ is five times larger far from the center. Larger $|\nabla f|$ means a smaller gap for the same height step.

> [!question] Exit Check 4: Boundary  
> The curve $x^2 - y^2 = 0$ passes through the origin. Can you write a tangent line there with $\nabla f \cdot (x - p) = 0$? Explain what goes wrong and what the curve actually looks like.

> [!check]- Answer & Why  
> No. Here $\nabla f = (2x, -2y)$, which is $(0, 0)$ at the origin, so the equation becomes $0 = 0$ and describes every point, not a line. The level set is the pair of lines $y = x$ and $y = -x$ crossing at the origin, so it has two tangent directions there and no single tangent line. The method needs $\nabla f \neq 0$ to guarantee exactly one normal direction.

### Retention Anchors

**Core primitives**

- $\nabla f \cdot T = 0$: the gradient is perpendicular to the tangent of the level curve.
- Tangent line or plane: $\nabla f(p) \cdot (x - p) = 0$.
- Contour gap: $d \approx \Delta c/|\nabla f|$, measured along the gradient.

**Causal edges**

- Constant height along the curve means zero first-order change. With the linear approximation, that gives $\nabla f \cdot T = 0$, which gives $90°$.
- $\Delta f = |\nabla f|\,d$ over a gap forces $d$ to be small when $|\nabla f|$ is large, so steep terrain has crowded contours.
- The normal vector is the same object in implicit differentiation, where the slope is $-f_x/f_y$, and in the tangent plane to a graph, where $F = f - z$.

**Boundary conditions**

- Everything above requires $\nabla f \neq 0$.
- At $\nabla f = 0$, a level set can cross itself ($x^2 - y^2 = 0$) or collapse to a point ($x^2 + y^2 = 0$).
- Different-height contours never cross, because $f$ gives one output per input.
- Spacing is a first-order estimate and slightly off when $|\nabla f|$ changes quickly across the gap.
