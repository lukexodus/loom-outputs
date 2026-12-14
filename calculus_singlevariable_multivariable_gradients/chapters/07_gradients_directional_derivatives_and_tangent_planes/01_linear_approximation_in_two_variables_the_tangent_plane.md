## Linear approximation in two variables: the tangent plane

### Advance Organizer

**Where you are.** In Chapter 6 you learned to vary one input of $f(x, y)$ while freezing the other. In Chapter 2 you learned that near a point a smooth one-variable curve looks like its tangent line. This unit combines the two ideas for a surface.

**Three things you already own** (one-line refreshers):

- **Partial derivative** (ch06.it02): $f_x(a,b)$ is the slope of the slice of the surface where $y$ is frozen at $b$. It is the limit of $[f(a+h,b)-f(a,b)]/h$ as $h \to 0$.
- **Local linearity** (ch02.it03): $f(a+h) \approx f(a) + f'(a)\,h$. The error shrinks faster than $h$.
- **Continuity** (ch01.it05): $f$ is continuous at a point when the limit there equals the value there.

**The problem this unit solves.** Suppose $f(x,y)$ is expensive or awkward to compute, but you know its value and its two slopes at one point. How do you estimate $f$ at nearby points? And when can you trust that estimate?

**New terms, defined as they arrive:**

- *Linearization*: a replacement of $f$ by a function that is flat in the sense of "straight-line" in every direction.
- *Tangent plane*: the flat sheet that best fits the surface at one point.
- *Differentiable*: the sheet really does fit, with the error shrinking faster than the distance you move.

> [!question] Entry Prediction  
> Let $f(x,y) = x^2 y$. At the point $(1, 2)$ the surface has height $f(1,2) = 2$. You are told only this: walking along the line $y = 2$, the height rises at about $4$ per unit of $x$. Walking along the line $x = 1$, it rises at about $1$ per unit of $y$.
>
> Predict $f(1.1,\, 2.1)$, the height after taking *both* steps. Then say whether you expect your prediction to be exactly right.
>
> > [!check]- Answer & Why  
> > The natural prediction is $2 + 4(0.1) + 1(0.1) = 2.5$. The true value is $1.1^2 \cdot 2.1 = 1.21 \cdot 2.1 = 2.541$.
> >
> > The prediction is close but not exact. Each slope was measured at the *starting* point, but the second step happens at a *different* place, where the slope has changed a little. The leftover $0.041$ is small compared with the step length $\sqrt{0.1^2+0.1^2}\approx 0.141$. The rest of this unit explains why it is small and when it fails to be.

### Concrete-to-Abstract Model

#### A grounded case: walking on a hill

Picture a hill whose height above sea level at map position $(x, y)$ is $z = f(x,y)$. You stand at $(a, b)$. Facing east (the $x$ direction), the ground rises at $f_x(a,b)$ meters per meter. Facing north (the $y$ direction), it rises at $f_y(a,b)$ meters per meter.

You now walk $h$ meters east and then $k$ meters north. The height change is two separate one-variable stories:

1. **East leg.** You walk along the line $y = b$. That slice is a one-variable function of $x$, so local linearity applies: the change is about $f_x(a,b)\,h$.
2. **North leg.** You walk along the line $x = a+h$. That slice is a one-variable function of $y$, so the change is about $f_y(a+h,\,b)\,k$.

Here is the same walk with real numbers, for $f = x^2y$, starting at $(1,2)$ and ending at $(1.1,\,1.9)$:

| Leg | Move | Actual change in $f$ | Slope used | Predicted change |
| --- | --- | --- | --- | --- |
| East | $x: 1 \to 1.1$ at $y=2$ | $2.42 - 2 = 0.42$ | $f_x(1,2) = 4$ | $4(0.1) = 0.4$ |
| North | $y: 2 \to 1.9$ at $x=1.1$ | $2.299 - 2.42 = -0.121$ | $f_y(1.1,2) = 1.21$ | $1.21(-0.1) = -0.121$ |

The north-leg slope was measured at $x = 1.1$, not at the starting $x = 1$. To get a *single* formula that needs only the starting point, we swap $f_y(a+h, b)$ for $f_y(a,b)$. That swap is the only place where something is lost, and it is where *continuity* enters.

#### Structural diagram

```mermaid
flowchart LR
  A["Start (a, b)<br/>known value f(a,b)"] -->|"East leg: change x by h<br/>adds about f_x · h"| B["(a+h, b)"]
  B -->|"North leg: change y by k<br/>adds about f_y · k"| C["(a+h, b+k)<br/>f ≈ f(a,b) + f_x·h + f_y·k"]
```

#### The invariant

**Linearization (two variables).** If $f_x$ and $f_y$ are continuous near $(a,b)$, then for small steps $h, k$:

$$
f(a+h,\, b+k) \;\approx\; f(a,b) + f_x(a,b)\,h + f_y(a,b)\,k.
$$

Writing $x = a + h$ and $y = b + k$ turns this into the **tangent plane**:

$$
z = f(a,b) + f_x(a,b)\,(x - a) + f_y(a,b)\,(y - b).
$$

This sheet passes through the point $(a, b, f(a,b))$. Set $y = b$ and it collapses to the tangent *line* of the $x$-slice, with slope $f_x$. Set $x = a$ and it collapses to the tangent line of the $y$-slice, with slope $f_y$. The plane contains both lines.

**Definition of differentiable.** Let $r = \sqrt{h^2 + k^2}$ be the **step length**, the straight-line distance you moved (Pythagorean theorem). Define the error $E(h,k) = f(a+h,b+k) - \big[f(a,b) + f_x h + f_y k\big]$. Then $f$ is *differentiable* at $(a,b)$ when

$$
\frac{E(h,k)}{r} \to 0 \quad \text{as } (h,k) \to (0,0).
$$

In words: the error is not merely small, it is small *relative to how far you moved*. This is the same "shrinks faster than $h$" idea from one variable, now measured against step length because the step has two parts.

**A standard theorem you can rely on:** if $f_x$ and $f_y$ both exist and are continuous near $(a,b)$, then $f$ is differentiable there. The careful proof needs the mean value theorem, which is beyond this unit. The picture above is the reason it is true, and the examples below let you check it by hand.

**Beyond two variables.** For $n$ inputs $\mathbf{x} = (x_1,\dots,x_n)$ near a point $\mathbf{p} = (p_1,\dots,p_n)$, the same argument (one leg per variable) gives the **tangent hyperplane**. A hyperplane is the $n$-variable version of a plane, a flat sheet sitting in $n+1$ dimensions:

$$
z = f(\mathbf{p}) + \sum_{i=1}^{n} \frac{\partial f}{\partial x_i}(\mathbf{p})\,(x_i - p_i).
$$

### Worked → Faded Practice + Misconception Repair

#### Worked example: the tangent plane of $x^2y$ at $(1,2)$

**Step 1: the height.** $f(1,2) = 1^2 \cdot 2 = 2$. *Why first:* the plane must pass through the surface at the point of tangency.

**Step 2: the $x$-slope.** Freeze $y$ as a constant and differentiate in $x$: $f_x = 2xy$, so $f_x(1,2) = 2(1)(2) = 4$.  
*Check against the limit first:* $\dfrac{f(1+h,2) - f(1,2)}{h} = \dfrac{2(1+h)^2 - 2}{h} = \dfrac{4h + 2h^2}{h} = 4 + 2h \to 4$. ✓

**Step 3: the $y$-slope.** Freeze $x$ and differentiate in $y$: $f_y = x^2$, so $f_y(1,2) = 1$.  
*Check:* $\dfrac{1\cdot(2+k) - 2}{k} = 1$. ✓

**Step 4: assemble the plane.** Substitute into the formula:

$$
z = 2 + 4(x-1) + 1\cdot(y-2).
$$

**Step 5: use it.** Estimate $f(1.1,\,1.9)$ with $h = 0.1$ and $k = -0.1$:

$$
z = 2 + 4(0.1) + (-0.1) = 2.3.
$$

The true value is $1.21 \times 1.9 = 2.299$. The error is $-0.001$.

**Step 6: sanity check.** Put $y = 2$ in the plane: $z = 2 + 4(x-1)$. That is the tangent line to $f(x,2) = 2x^2$ at $x=1$, whose slope is $4x = 4$. ✓

#### Faded example: your turn

> [!question]  
> Let $g(x,y) = x\,y^2$ at the point $(3, 1)$. The value is $g(3,1) = 3$.  
> (a) Find $g_x(3,1)$ and $g_y(3,1)$.  
> (b) Write the tangent plane.  
> (c) Use it to estimate $g(3.02,\, 0.99)$.
>
> > [!check]- Answer & Why  
> > (a) Freezing $y$: $g_x = y^2$, so $g_x(3,1) = 1$. Freezing $x$: $g_y = 2xy$, so $g_y(3,1) = 2(3)(1) = 6$.
> >
> > (b) $z = 3 + 1\cdot(x-3) + 6\,(y-1)$.
> >
> > (c) Here $h = 0.02$ and $k = -0.01$, so $z = 3 + 0.02 + 6(-0.01) = 3 + 0.02 - 0.06 = 2.96$. The true value is $3.02 \times 0.9801 = 2.959902$, so the error is about $0.0001$.
> >
> > *Why it works:* a tiny step in each variable, each priced by its own slope, and the two prices simply add.

#### Misconception 1: "the tangent plane is accurate far from the point"

It is accurate only near the point. Measure the error $E$ for $x^2y$ at $(1,2)$ as the step $(h,k) = (s,s)$ shrinks. Here $E = 2h^2 + 2hk + h^2k$ exactly (expand $(1+h)^2(2+k)$ and subtract the plane), and $r = s\sqrt 2$.

| Step $s$ | True $f$ | Plane | Error $E$ | $E/r$ |
| --- | --- | --- | --- | --- |
| $1$ | $12$ | $7$ | $5$ | $3.54$ |
| $0.5$ | $5.625$ | $4.5$ | $1.125$ | $1.59$ |
| $0.1$ | $2.541$ | $2.5$ | $0.041$ | $0.29$ |
| $0.01$ | $2.050401$ | $2.05$ | $0.000401$ | $0.028$ |

Two things to read off this table. At $s = 1$ the plane predicts $7$ where the truth is $12$, which is a bad estimate. And each tenfold shrink in step shrinks $E/r$ about tenfold, which is exactly the "error faster than step length" behavior in the definition.

#### Misconception 2: "if both partials exist, a tangent plane exists"

False. Existing partials only check *two routes* into the point, the $x$-axis and the $y$-axis. A plane must fit along *every* route.

Take $f(x,y) = \dfrac{xy}{x^2+y^2}$ for $(x,y)\neq(0,0)$, with $f(0,0) = 0$.

**Step 1: the partials exist and are zero.** On the $x$-axis, $f(h,0) = 0/h^2 = 0$, so $\dfrac{f(h,0)-f(0,0)}{h} = 0$ and $f_x(0,0) = 0$. By the same argument on the $y$-axis, $f_y(0,0) = 0$. The only candidate plane is the flat sheet $z = 0$.

**Step 2: another route disagrees.** On the diagonal $y = x$, $f(t,t) = \dfrac{t^2}{2t^2} = \tfrac12$ for every $t \neq 0$. Along $y = -x$ it is $-\tfrac12$.

**Step 3: the error never shrinks.** At $(t,t)$ the error against the flat sheet is $\tfrac12$, while the step length is $|t|\sqrt2$. So $E/r = \dfrac{1}{2\sqrt2\,|t|} \to \infty$ as $t \to 0$. The definition of differentiable fails.

**Step 4: the zoom-in test (spiral to ch02.it04).** In one variable, a corner such as $|x|$ fails because zooming in never flattens it. Here the same thing happens in two variables: the surface contains a line at height $\tfrac12$ and a line at height $-\tfrac12$ through the origin, and no zoom makes the surface flat. This function is not even continuous at the origin (the limit is $\tfrac12$ along one route and $0$ along another), which already blocks a tangent plane. The lesson is that in several variables the partials alone cannot tell you that the surface is locally flat.

### Exit Check (Production & Transfer)

> [!question]  
> **A. Causal explanation.** In the derivation, the north leg uses $f_y(a+h, b)$ but the final formula uses $f_y(a,b)$. Explain why that swap is allowed, and what could go wrong if $f_y$ were not continuous.
>
> > [!check]- Answer & Why  
> > The first leg moves the base point from $(a,b)$ to $(a+h,b)$. The slope $f_y$ is measured at the new location. If $f_y$ is continuous at $(a,b)$, then $f_y(a+h,b)$ is close to $f_y(a,b)$ when $h$ is small, so the swap changes the prediction by only a small amount times $k$, which is smaller than the step length.
> >
> > If $f_y$ jumped near $(a,b)$, the slope on the north leg could be very different from the slope at the start. The swap would then introduce an error that does not vanish relative to $r$, and the plane would not fit.

> [!question]  
> **B. Novel application.** Let $f(x,y) = e^x \sin y$ at $(0, \pi/2)$.  
> (a) Find the tangent plane.  
> (b) Estimate $f(0.1,\; \pi/2 + 0.05)$.  
> (c) Explain why $f_y = 0$ here in terms of the shape of $\sin y$.
>
> > [!check]- Answer & Why  
> > (a) $f(0,\pi/2) = e^0 \sin(\pi/2) = 1$. Next, $f_x = e^x\sin y$, so $f_x(0,\pi/2) = 1$. Also $f_y = e^x\cos y$, so $f_y(0,\pi/2) = 1\cdot 0 = 0$. The plane is $z = 1 + (x - 0) + 0\cdot(y - \pi/2) = 1 + x$.
> >
> > (b) Plane: $1 + 0.1 = 1.1$. True value: $e^{0.1}\cos(0.05) \approx 1.10517 \times 0.99875 \approx 1.1038$. The plane is off by about $0.004$, small for a step of length $\approx 0.11$.
> >
> > (c) $\sin y$ peaks at $y = \pi/2$, so its tangent line there is horizontal. Freezing $x = 0$ leaves $\sin y$, whose slope is $0$ at the top of its hump. The plane is therefore flat in the $y$ direction.

> [!question]  
> **C. Transfer (measurement error and the product-rule corner).** A rectangle is measured as $5$ by $8$ (area $A = xy = 40$), and each side may be off by up to $0.1$.  
> (a) Use the linearization to estimate the largest possible error in $A$.  
> (b) Compute the exact worst-case error and say what the difference is.
>
> > [!check]- Answer & Why  
> > (a) $A_x = y = 8$ and $A_y = x = 5$, so $\Delta A \approx 8h + 5k$. By the triangle inequality, with $|h|,|k|\le 0.1$, the worst case is $8(0.1) + 5(0.1) = 1.3$.
> >
> > (b) Exactly, $(5.1)(8.1) - 40 = 41.31 - 40 = 1.31$. The extra $0.01 = hk$ is the small corner rectangle that the linearization drops. It is the same "corner term $\Delta f \cdot \Delta g$" you saw vanish in the product rule derivation, and it shrinks faster than the step length because it is a product of two small numbers.

### Retention Anchors

**Core primitives**

- *Linearization:* $f(a+h,b+k) \approx f(a,b) + f_x h + f_y k$.
- *Tangent plane:* $z = f(a,b) + f_x(x-a) + f_y(y-b)$. It contains both axis-slice tangent lines.
- *Tangent hyperplane in $n$ variables:* $z = f(\mathbf p) + \sum_i \partial_i f(\mathbf p)\,(x_i - p_i)$, where $\partial_i f$ means $\partial f/\partial x_i$.
- *Differentiable:* $E/r \to 0$, where $r = \sqrt{h^2+k^2}$ is the step length.

**Causal edges**

- Change one variable at a time, and each leg is a one-variable linear approximation.
- The slope on the second leg is measured at a shifted point. Continuity of the partials is what makes that shift harmless.
- Continuous partials lead to differentiable, which leads to a tangent plane whose error shrinks faster than the step length.

**Boundary conditions**

- The plane is local. The error scales roughly like the step *squared* here, so it grows fast for large steps (error $5$ at step $1$ in the table).
- Existing partials alone are not enough. $xy/(x^2+y^2)$ with $f(0,0)=0$ has both partials at the origin but no tangent plane.
- Differentiable implies continuous, so any discontinuity at the point rules out a tangent plane, as one-variable corners and jumps did in ch02.it04.

**Bridge to what follows.** For a model with parameters $\mathbf w=(w_1,\dots,w_n)$ and loss $L(\mathbf w)$, linearization says a small parameter change $\Delta\mathbf w$ changes the loss by about $\sum_i \partial L/\partial w_i \cdot \Delta w_i$. This sum is a dot product of the list of partials with the step vector.

Check: with $L(w_1,w_2) = (w_1w_2-1)^2$ at $(1,2)$, the partials are $4$ and $2$. A step $(-0.01,\,-0.02)$ predicts $\Delta L \approx 4(-0.01)+2(-0.02) = -0.08$. The true change is $0.92198\ldots - 1 \approx -0.0780$. The next unit (ch07.it02) gives that list of partials a name and asks which step direction changes $f$ the most.
