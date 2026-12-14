## Curvature and quadratic approximation: the second-derivative test

### Advance Organizer

**Where you are.** Chapter 4 uses derivatives to read the *shape* of a graph. In the previous unit you learned that an interior local minimum or maximum must be a **critical point** (a place where $f'(c)=0$ or $f'$ does not exist), and that $f'(c)=0$ alone does not settle which kind it is ($x^3$ has $f'(0)=0$ but no min or max).

**Two ideas you will reuse.**

- *Linear approximation* (from the unit on local linearity): $f(a+h)\approx f(a)+f'(a)\,h$, with an error that shrinks faster than $h$.
- *Sign of $f'$*: $f'>0$ means $f$ is rising, and $f'<0$ means $f$ is falling.

**The problem this unit solves.** At a critical point, $f'(a)=0$, so the linear approximation says $f(a+h)\approx f(a)$, a flat line. That cannot tell a valley from a hilltop. We need the *next layer of detail*: how the slope itself is changing. That is **curvature**.

**What you will be able to do.**

1. Define the second derivative as the rate of change of slope, and read it as concavity.
2. Derive the quadratic approximation, including the $\tfrac12$.
3. Apply the second-derivative test and say exactly when it fails.

> [!question] Entry Prediction  
> Take $f(x)=x^2$, whose slope function is $f'(x)=2x$.
>
> 1. Compute the slope at $x=-2,-1,0,1,2$.
> 2. As you step right by 1, does the slope rise, fall, or stay put, and by how much each step?
> 3. Predict what shape of graph that produces.

> [!check]- Answer & Why  
> The slopes are $-4,-2,0,2,4$. The slope *increases by exactly 2 per step*. The graph falls (negative slope), flattens at $x=0$, then rises (positive slope). That is a bowl. The constant "2 per step" is the rate at which the slope changes, which is what we are about to name the second derivative. The commitment to make is that the *change in slope* decides the shape.

---

### Concrete-to-Abstract Model

#### Step 1: Grounded case (slope tables)

The **second derivative** $f''$ is the derivative of the derivative: $f''(x)=\dfrac{d}{dx}\big(f'(x)\big)$. It is also written $\dfrac{d^2y}{dx^2}$. It measures how fast the *slope* is changing.

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- |
| $f=x^2$: slope $f'=2x$ | $-4$ | $-2$ | $0$ | $2$ | $4$ |
| $f''=2$ | $2$ | $2$ | $2$ | $2$ | $2$ |
| $f=x^3$: slope $f'=3x^2$ | $12$ | $3$ | $0$ | $3$ | $12$ |
| $f''=6x$ | $-12$ | $-6$ | $0$ | $6$ | $12$ |

Read the $x^3$ rows carefully. The slope is never negative, so $x^3$ is *rising everywhere*. Yet $f''$ takes both signs. So the sign of $f''$ is **not** about whether $f$ rises or falls. It is about whether the *slope is climbing* ($f''>0$) or *dropping* ($f''<0$).

**Units.** If $s(t)$ is position in meters and $t$ is in seconds, then $s'$ is in m/s and $s''$ is in (m/s)/s $=$ m/s², which is acceleration. In general, $f''$ has units of ($f$-units) per ($x$-units)$^2$.

**Vocabulary.**

- **Concave up** ($f''>0$): slope increasing, the curve bends upward like a bowl and sits above its tangent lines nearby.
- **Concave down** ($f''<0$): slope decreasing, the curve bends downward like a cap.
- **Inflection point**: a point where the concavity *changes* (where $f''$ changes sign).

#### Step 2: Structural diagram

Why a positive $f''$ at a critical point forces a minimum:

```mermaid
flowchart TD
  A["Critical point: f prime of a equals 0"] --> B["Second derivative: f double-prime of a is positive"]
  B --> C["Difference quotient of f prime at a is positive for small h"]
  C --> D["f prime of a+h has the same sign as h"]
  D --> E["Slope is negative on the left and positive on the right"]
  E --> F["f falls, then rises: local minimum at a"]
  B -.-> G["Local parabola f(a) + half f double-prime times h squared opens upward"]
  G -.-> F
```

The solid path is a complete argument using only what you already know. Here is why each link holds. Since $f'(a)=0$, the difference quotient of $f'$ at $a$ is

$$
\frac{f'(a+h)-f'(a)}{h}=\frac{f'(a+h)}{h}\;\longrightarrow\; f''(a)>0 .
$$

A quantity that settles toward a positive number is positive once $h$ is small enough. So $f'(a+h)/h>0$, which means $f'(a+h)$ has the *same sign as $h$*. Left of $a$ the slope is negative and right of $a$ it is positive, so $f$ falls and then rises. If $f''(a)<0$, every sign flips and you get a local maximum.

#### Step 3: Abstract rule, deriving the quadratic approximation

The dashed path in the diagram says a parabola describes the local shape. Let us build it. A parabola $p(h)=c_0+c_1h+c_2h^2$ has three free numbers, so we can force it to agree with $f$ near $a$ in three ways: **height**, **tilt (slope)**, and **bend (curvature)**.

Let $g(h)=f(a+h)$ be $f$ viewed from $a$. By the chain rule (inner function $a+h$ has derivative 1), $g'(h)=f'(a+h)$ and $g''(h)=f''(a+h)$. So at $h=0$:

$$
g(0)=f(a),\qquad g'(0)=f'(a),\qquad g''(0)=f''(a).
$$

Now differentiate the parabola:

$$
p(h)=c_0+c_1h+c_2h^2,\qquad p'(h)=c_1+2c_2h,\qquad p''(h)=2c_2 .
$$

At $h=0$: $p(0)=c_0$, $p'(0)=c_1$, $p''(0)=2c_2$. Matching each to $g$:

1. $c_0=f(a)$ (same height)
2. $c_1=f'(a)$ (same slope)
3. $2c_2=f''(a)\;\Rightarrow\; c_2=\tfrac12 f''(a)$ (same curvature)

$$
\boxed{f(a+h)\approx f(a)+f'(a)\,h+\tfrac12 f''(a)\,h^2}
$$

**Where the $\tfrac12$ comes from.** Differentiating $h^2$ twice produces a factor of 2 (first $2h$, then $2$), so to *match* $f''(a)$ we must divide by 2. It is not a mysterious constant.

#### Step 4: Numerical evidence

For $f(x)=e^x$ at $a=0$, every derivative equals $e^x$, so $f(0)=f'(0)=f''(0)=1$. The linear fit is $1+h$ and the quadratic fit is $1+h+\tfrac12h^2$.

| $h$ | $e^h$ | linear $1+h$ | linear error | quadratic $1+h+\frac{h^2}{2}$ | quadratic error |
| --- | --- | --- | --- | --- | --- |
| $0.5$ | $1.648721$ | $1.5$ | $0.148721$ | $1.625$ | $0.023721$ |
| $0.1$ | $1.105171$ | $1.1$ | $0.005171$ | $1.105$ | $0.000171$ |
| $0.01$ | $1.010050$ | $1.01$ | $0.0000502$ | $1.01005$ | $0.00000017$ |

Shrinking $h$ tenfold (0.1 to 0.01) cuts the linear error by about 100 and the quadratic error by about 1000. Adding curvature makes the fit much better, and the improvement grows as you zoom in.

#### Step 5: Spiral link, completing the square

From the unit on factoring and completing the square, any parabola can be rewritten in vertex form:

$$
c_0+c_1h+c_2h^2=c_2\Big(h+\frac{c_1}{2c_2}\Big)^2+\Big(c_0-\frac{c_1^2}{4c_2}\Big).
$$

(Check by expanding: $c_2\big(h^2+\tfrac{c_1}{c_2}h+\tfrac{c_1^2}{4c_2^2}\big)=c_2h^2+c_1h+\tfrac{c_1^2}{4c_2}$, then subtracting $\tfrac{c_1^2}{4c_2}$ leaves $c_1h$ and $c_0$ intact.) The parabola opens up exactly when $c_2>0$. At a critical point $c_1=f'(a)=0$, so the vertex sits at $h=0$ and the sign of $c_2=\tfrac12f''(a)$ alone decides valley or hilltop. The second-derivative test is the "does this parabola open up or down?" question.

**Boundary.** The parabola is a *local* model. It is trustworthy only for small $|h|$, as the $h=0.5$ row shows.

#### Bridge: the same idea in more variables (preview, not assessed here)

Many real problems have several inputs. For a surface $z=f(x,y)$, imagine freezing $y$ and moving only in $x$. You get an ordinary one-variable function whose slope and curvature you can compute. The **gradient** is the list of these axis-direction slopes. The multivariable analogue of $f''$ is a table of such curvatures, developed in later units.

Take $f(x,y)=x^2+3y^2$. Along $x$ (with $y=0$) it is $x^2$, curvature $2$. Along $y$ (with $x=0$) it is $3y^2$, curvature $6$. Both are positive, so it is a bowl, steeper in $y$.

- **Physics:** near a stable equilibrium, potential energy behaves like $U(a)+\tfrac12U''(a)h^2$. This is the energy of a spring $\tfrac12kh^2$ with stiffness $k=U''(a)$.
- **Machine learning:** gradient descent updates $w\leftarrow w-\eta L'(w)$, where $\eta$ is the step size. For $L=\tfrac12kw^2$, $L'=kw$, so $w\leftarrow(1-\eta k)w$. After $n$ steps $w=(1-\eta k)^nw_0$, which settles to 0 only when $|1-\eta k|<1$, that is $0<\eta<2/k$. With $k=6$: $\eta=0.2$ gives ratio $-0.2$ (converges), while $\eta=0.5$ gives ratio $-2$ (blows up). The *largest* curvature limits the safe step size.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: classify the critical points of $f(x)=x^3-3x$

**Step 1: slope function.** By the power rule and linearity, $f'(x)=3x^2-3$. *Why:* extrema can only hide where $f'=0$ (Fermat's theorem), so we need $f'$ first.

**Step 2: critical points.** Factor: $3x^2-3=3(x-1)(x+1)=0$. By the zero-product property, $x=1$ or $x=-1$. *Why:* these are the only candidates.

**Step 3: second derivative.** Differentiate $f'$: $f''(x)=6x$. *Why:* curvature tells us which way the local parabola opens.

**Step 4: evaluate.** $f''(1)=6>0$, so a local minimum at $x=1$. $f''(-1)=-6<0$, so a local maximum at $x=-1$.

**Step 5: verify with an exact expansion.** Using the binomial expansion:

$$
f(1+h)=(1+h)^3-3(1+h)=-2+3h^2+h^3=-2+h^2(3+h).
$$

The quadratic recipe predicts $f(1)+\tfrac12 f''(1)h^2=-2+3h^2$, which matches. And $h^2(3+h)>0$ for $0<|h|<3$, so $f(1+h)>-2$ nearby: a genuine minimum. Likewise $f(-1+h)=2-h^2(3-h)<2$ for $0<|h|<3$, a genuine maximum.

#### Faded Example B (you finish it): $f(x)=2x^3-9x^2+12x$

Steps 1 and 2 are done for you: $f'(x)=6x^2-18x+12=6(x-1)(x-2)$, so the critical points are $x=1$ and $x=2$.

> [!question] Your turn (Steps 3 to 5)
>
> 1. Compute $f''(x)$.
> 2. Evaluate $f''$ at each critical point and classify each as local min or max.
> 3. Compute $f(1)$ and $f(2)$ and say which is higher.

> [!check]- Answer & Why  
> $f''(x)=12x-18$. At $x=1$: $f''(1)=-6<0$, so the parabola opens downward: **local maximum**. At $x=2$: $f''(2)=6>0$, so it opens upward: **local minimum**. Values: $f(1)=2-9+12=5$ and $f(2)=16-36+24=4$. The local max (5) is higher than the local min (4), which is consistent: the graph rises to a peak at $x=1$, dips to a valley at $x=2$, then rises again. The test only looks at the sign of $f''$ at the critical point, and the values just confirm the shape.

#### Worked Example C: when $f''=0$ the test says nothing

Compare $f_1=x^3$, $f_2=x^4$, and $f_3=-x^4$ at $x=0$.

| Function | $f'$ | $f''$ | $f'(0)$ | $f''(0)$ |
| --- | --- | --- | --- | --- |
| $x^3$ | $3x^2$ | $6x$ | $0$ | $0$ |
| $x^4$ | $4x^3$ | $12x^2$ | $0$ | $0$ |
| $-x^4$ | $-4x^3$ | $-12x^2$ | $0$ | $0$ |

All three have the *same* value, slope, and curvature at $0$. So the quadratic approximation is $0+0\cdot h+0\cdot h^2=0$ for all of them, which is a completely flat parabola with no information about which side is higher. The three graphs behave differently:

- $x^3$: $f'=3x^2\ge0$ on both sides, so it keeps rising through $0$. It is **neither** a min nor a max.
- $x^4$: $f'=4x^3$ is negative for $x<0$ and positive for $x>0$, so it falls then rises: a **minimum**.
- $-x^4$: the slopes flip, so a **maximum**.

*What to do instead:* when $f''(a)=0$, fall back on checking the sign of $f'$ on both sides of $a$ (the method from the previous unit).

#### Misconception Repair

> [!question] Misconception 1: "If $f''>0$, then $f$ is increasing."  
> Test the claim on $f(x)=x^2$ at $x=-1$. What are $f''(-1)$ and $f'(-1)$? Is $f$ rising or falling there?

> [!check]- Answer & Why  
> $f''(-1)=2>0$, but $f'(-1)=-2<0$, so $f$ is *falling* at $x=-1$. The claim is false. $f''>0$ says the slope is *increasing* (becoming less negative or more positive), not that the slope is positive. Whether $f$ rises or falls is decided by the sign of $f'$. The sign of $f''$ decides how the slope is *trending*.

> [!question] Misconception 2: "If $f''(a)=0$, then $a$ is an inflection point."  
> Test the claim on $f(x)=x^4$ at $a=0$. Is the curve concave up on both sides of $0$ or does the concavity change?

> [!check]- Answer & Why  
> $f''(x)=12x^2\ge0$ on both sides of $0$, so it is concave up on both sides. Concavity never changes, so $0$ is **not** an inflection point even though $f''(0)=0$. By contrast, $x^3$ has $f''=6x$, which changes sign at $0$, so there it *is* an inflection. An inflection point requires $f''$ to **change sign**, and $f''=0$ is only a necessary clue, not a proof.

---

### Exit Check (Production & Transfer)

> [!question] Q1 (causal explanation, unaided)  
> At a critical point $a$ where $f'(a)=0$ and $f''(a)>0$, explain in your own words, using the quadratic approximation, why $f$ has a local minimum. Then explain where the factor $\tfrac12$ in the formula comes from.

> [!check]- Answer & Why  
> Near $a$, $f(a+h)\approx f(a)+0\cdot h+\tfrac12f''(a)h^2$. Since $h^2>0$ for $h\ne0$ and $f''(a)>0$, the correction term is positive, so nearby values sit *above* $f(a)$: a local minimum. The $\tfrac12$ appears because we choose $c_2$ so that the parabola's second derivative, $2c_2$, equals $f''(a)$; differentiating $h^2$ twice gives 2, so $c_2=\tfrac12f''(a)$. The argument is local: the approximation holds only for small $h$.

> [!question] Q2 (novel application, with the boundary case)  
> For $f(x)=x^4-4x^3$:
>
> 1. Find $f'$, factor it, and list the critical points.
> 2. Find $f''$ and apply the second-derivative test at each critical point.
> 3. Where the test is inconclusive, decide the behavior using the sign of $f'$ on both sides.

> [!check]- Answer & Why  
> $f'(x)=4x^3-12x^2=4x^2(x-3)$, so the critical points are $x=0$ and $x=3$. Then $f''(x)=12x^2-24x$. At $x=3$: $f''(3)=108-72=36>0$, so a **local minimum**. At $x=0$: $f''(0)=0$, so the test is **inconclusive**. Check $f'=4x^2(x-3)$ near $0$: $x^2>0$ and $x-3<0$ on both sides, so $f'<0$ both just left and just right of $0$. The function is falling through $0$, so it is **neither a min nor a max**. The $f''=0$ case needs the fallback, and it can produce "neither," exactly as for $x^3$.

> [!question] Q3 (transfer to a new function)  
> The derivatives of trig functions are $\frac{d}{dx}\cos x=-\sin x$ and $\frac{d}{dx}\sin x=\cos x$. Use these to build the quadratic approximation of $\cos h$ at $a=0$, then estimate $\cos(0.2)$ (in radians). What does the sign of $f''(0)$ say about the graph of $\cos$ at $0$?

> [!check]- Answer & Why  
> $f(h)=\cos h$, so $f'(h)=-\sin h$ and $f''(h)=-\cos h$. At $0$: $f(0)=1$, $f'(0)=0$, $f''(0)=-1$. The quadratic approximation is $1+0\cdot h+\tfrac12(-1)h^2=1-\tfrac{h^2}{2}$. For $h=0.2$: $1-0.02=0.98$ (the true value is about $0.980067$, so the error is about $0.00007$). Since $f'(0)=0$ and $f''(0)=-1<0$, the parabola opens downward, so $\cos$ has a **local maximum** at $0$, matching the unit-circle picture where the $x$-coordinate peaks at angle $0$.

---

### Retention Anchors

**Core primitives**

- $f''=\dfrac{d}{dx}f'$: the rate of change of slope. Units are ($f$-units)/($x$-units)$^2$.
- $f''>0$: concave up (slope increasing). $f''<0$: concave down (slope decreasing).
- Quadratic approximation: $f(a+h)\approx f(a)+f'(a)h+\tfrac12f''(a)h^2$, from matching height, slope, and curvature.
- Second-derivative test: at $f'(a)=0$, $f''(a)>0$ gives a local min and $f''(a)<0$ gives a local max.

**Causal edges**

- Matching $p''(0)=2c_2$ to $f''(a)$ is why the $\tfrac12$ appears.
- $f'(a)=0$ and $f''(a)>0$ mean $f'(a+h)$ has the sign of $h$, so the slope goes from negative to positive, so $f$ falls then rises.
- At a critical point $c_1=0$, so the vertex of the local parabola is at $h=0$ and the sign of $f''$ alone decides which way it opens (completing the square).
- Curvature bridges forward: potential-energy curvature is spring stiffness, and loss curvature limits the safe gradient-descent step size ($\eta<2/k$).

**Boundary conditions**

- The quadratic fit is local: trustworthy for small $|h|$ only.
- $f''(a)=0$ at a critical point is **inconclusive**: $x^3$ gives neither, $x^4$ gives a min, $-x^4$ gives a max. Use the sign of $f'$ on both sides instead.
- $f''>0$ does **not** mean $f$ is increasing, and $f''=0$ does **not** mean an inflection point (an inflection needs a sign change in $f''$).
