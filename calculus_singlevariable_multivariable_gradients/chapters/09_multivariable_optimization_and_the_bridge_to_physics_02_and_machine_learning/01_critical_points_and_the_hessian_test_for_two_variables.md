## Critical points and the Hessian test for two variables

### Advance Organizer

**Where you are.** A function $z = f(x,y)$ is a height surface over the plane. This unit answers one question: **where is the surface at a low point, a high point, or neither?**

Four words to learn first:

- **Near $p$** means inside some small circular patch (a *disk*) centered at the point $p$.
- A **local minimum** at $p$ means $f(p) \le f(q)$ for every point $q$ near $p$. A **local maximum** means $f(p) \ge f(q)$.
- An **interior point** of the domain has a whole small disk around it where $f$ is defined, so you can step in every direction.
- A **global** minimum or maximum compares against the whole domain, not only nearby points.

**Tools you will reuse:**

| Tool | One-sentence refresher |
| --- | --- |
| Second-derivative test | In one variable, $f'(c)=0$ with $f''(c)>0$ gives a local minimum, $f''(c)<0$ gives a local maximum, and $f''(c)=0$ decides nothing. |
| Second partials | $f_{xx}, f_{xy}, f_{yy}$ come from differentiating twice, and $f_{xy}=f_{yx}$ when they are continuous. |
| Gradient | $\nabla f = (f_x, f_y)$, and the slope in unit direction $\mathbf u$ is $\nabla f\cdot\mathbf u$. |
| Chain rule along a path | $\frac{d}{dt}f(x(t),y(t)) = f_x\,x'(t) + f_y\,y'(t)$. |
| Completing the square | $h^2 + 2mh = (h+m)^2 - m^2$. |
| Zero-product property | $ab=0$ means $a=0$ or $b=0$. |

> [!question] Entry Prediction  
> Let $f(x,y) = x^2 - 4xy + y^2$. Along the $x$-axis it is $x^2$, and along the $y$-axis it is $y^2$. Both slices bottom out at the origin.
>
> Is $(0,0)$ a local minimum of the surface? Write **yes** or **no** and one reason before opening the answer.

> [!check]- Answer & Why  
> **No.** Step diagonally: $f(0.1, 0.1) = 0.01 - 0.04 + 0.01 = -0.02$, which is below $f(0,0)=0$.
>
> **Why:** the two slices test only two directions. A surface has infinitely many directions through a point.

### Concrete-to-Abstract Model

#### 1. Concrete: walk away from the origin

Keep $f = x^2 - 4xy + y^2$ and take small steps of size $0.1$ in each coordinate.

| Step to | Value of $f$ | Compared with $f(0,0)=0$ |
| --- | --- | --- |
| $(0.1,\ 0)$ | $0.01$ | higher |
| $(0,\ 0.1)$ | $0.01$ | higher |
| $(0.1,\ 0.1)$ | $-0.02$ | **lower** |
| $(0.1,\ -0.1)$ | $0.06$ | higher |

The picture shows where the surface is above zero and where it is below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 372" width="100%" style="max-width:420px" role="img">  
<title>Sign map of x^2 - 4xy + y^2 around the origin (svg_diagram)</title>  
<polygon points="180,180 220.2,30 330,30 330,139.8" fill="`#e0584f`" fill-opacity="0.28" />  
<polygon points="180,180 139.8,330 30,330 30,220.2" fill="`#e0584f`" fill-opacity="0.28" />  
<line x1="30" y1="180" x2="330" y2="180" stroke="currentColor" stroke-width="1.5" />  
<line x1="180" y1="30" x2="180" y2="330" stroke="currentColor" stroke-width="1.5" />  
<line x1="139.8" y1="330" x2="220.2" y2="30" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="30" y1="220.2" x2="330" y2="139.8" stroke="currentColor" stroke-dasharray="5 4" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<circle cx="280" cy="180" r="3.5" /><text x="280" y="197" text-anchor="middle">(1,0): f = 1</text>  
<circle cx="180" cy="80" r="3.5" /><text x="173" y="76" text-anchor="end">(0,1): f = 1</text>  
<circle cx="280" cy="80" r="3.5" /><text x="280" y="68" text-anchor="middle">(1,1): f = −2</text>  
<circle cx="280" cy="280" r="3.5" /><text x="280" y="298" text-anchor="middle">(1,−1): f = 6</text>  
<text x="285" y="115" text-anchor="middle">f &lt; 0</text>  
<text x="75" y="285" text-anchor="middle">f &lt; 0</text>  
<text x="90" y="110" text-anchor="middle">f &gt; 0</text>  
<text x="240" y="245" text-anchor="middle">f &gt; 0</text>  
<text x="180" y="362" text-anchor="middle">Dashed lines: f = 0 (svg_diagram)</text>  
</g>  
</svg>

The origin has higher ground in some directions and lower ground in others. That is a **saddle point**, like the middle of a horse saddle: every small disk around it contains both higher and lower values.

#### 2. Where can a low or high point hide?

Suppose $f$ is differentiable and has a local minimum at an interior point $p$.

1. Pick **any** unit vector $\mathbf u$ and walk the straight line $p + t\mathbf u$.
2. Record the height along the walk: $g(t) = f(p+t\mathbf u)$.
3. Small $t$ keeps you near $p$, so $g$ has a local minimum at $t=0$.
4. **Fermat's theorem** (an interior extremum of a differentiable one-variable function has zero derivative) gives $g'(0)=0$.
5. The path chain rule gives $g'(0) = \nabla f(p)\cdot\mathbf u$.
6. So $\nabla f(p)\cdot\mathbf u = 0$ for **every** $\mathbf u$. Choosing $\mathbf u=(1,0)$ gives $f_x=0$, and choosing $\mathbf u=(0,1)$ gives $f_y=0$.

The same argument works for a maximum. An interior point with $\nabla f = (0,0)$ is called a **critical point**. Geometrically, the tangent plane there is flat: $z = f(p)$.

(Some books also call points where the gradient does not exist "critical". Here we check those separately.)

$$
\text{interior local min or max of a differentiable } f \;\Longrightarrow\; \nabla f = \mathbf 0
$$

The arrow points **one way only**. A flat tangent plane gives you a *candidate*.

#### 3. Which kind of flat point? Look at the bending

Let $p=(a,b)$ and let $\mathbf h = (h,k)$ be a small step. Assume the second partials are continuous near $p$. Define

$$
g(t) = f(a+th,\; b+tk)
$$

**First derivative**, by the path chain rule:

$$
g'(t) = f_x\,h + f_y\,k
$$

**Second derivative.** $f_x$ and $f_y$ also change along the path, so apply the chain rule to each:

$$
g''(t) = (f_{xx}h + f_{xy}k)\,h + (f_{yx}h + f_{yy}k)\,k = f_{xx}h^2 + 2f_{xy}hk + f_{yy}k^2
$$

The two middle terms combine because $f_{xy}=f_{yx}$.

**Now use the one-variable quadratic approximation** $g(1)\approx g(0)+g'(0)+\tfrac12 g''(0)$. It is accurate when the step $(h,k)$ is small.

The **Hessian** $H$ is the table of second partials:

$$
H = \begin{pmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy}\end{pmatrix}
$$

Write $\mathbf h$ as a column. Then $\mathbf h^{T}$ (the *transpose*) is the same numbers written as a row, and $\mathbf h^{T}H\mathbf h$ means "compute $H\mathbf h$, then dot it with $\mathbf h$". The result is exactly $g''(0)$. Therefore

$$
f(p+\mathbf h) \approx f(p) + \nabla f(p)\cdot\mathbf h + \tfrac12\,\mathbf h^{T}H\mathbf h
$$

The three terms are **height**, **tilt**, and **bending**. The error shrinks faster than $h^2+k^2$ (a standard result of Taylor's theorem, used here without proof).

#### 4. Read the sign by completing the square

At a critical point the tilt term is zero, so

$$
f(p+\mathbf h) - f(p) \approx \tfrac12 Q, \qquad Q = Ah^2 + 2Bhk + Ck^2
$$

where $A=f_{xx}$, $B=f_{xy}$, $C=f_{yy}$, all evaluated at $p$. If $A\ne0$:

$$
\begin{aligned} Q &= A\left(h^2 + 2\tfrac{B}{A}hk\right) + Ck^2 \\ &= A\left[\left(h+\tfrac{B}{A}k\right)^2 - \tfrac{B^2}{A^2}k^2\right] + Ck^2 \\ &= A\left(h+\tfrac{B}{A}k\right)^2 + \frac{AC-B^2}{A}\,k^2 \end{aligned}
$$

Name the key number $D = AC - B^2 = f_{xx}f_{yy} - f_{xy}^2$. (This plain $D$ is unrelated to the directional derivative $D_{\mathbf u}f$.)

The squares are never negative, so the **coefficients** $A$ and $D/A$ decide the sign:

- **$D>0$ and $A>0$:** both coefficients are positive, so $Q>0$ for every nonzero step. **Local minimum.**
- **$D>0$ and $A<0$:** both are negative, so $Q<0$. **Local maximum.**
- **$D<0$:** the coefficients have opposite signs. Step $(1,0)$ gives $Q=A$, while step $(-B/A,\,1)$ gives $Q=D/A$. **Saddle.**
- **$A=0$ and $B\ne0$:** here $D=-B^2<0$ and $Q = k(2Bh+Ck)$. With $k=1$, you can choose $h$ to make $Q=1$ or $Q=-1$. **Saddle.**

**Why the approximation error cannot flip these answers.** Scaling a step by $t$ scales $Q$ by $t^2$, and the error shrinks faster than $t^2$. So for a saddle, the two opposite signs survive arbitrarily close to $p$. For a minimum, $Q$ has a smallest value $m>0$ over all unit-length steps. Thus $\tfrac12 Q$ is at least $\tfrac m2(h^2+k^2)$, which outweighs the error for small steps. The maximum case is the mirror image.

```mermaid
flowchart TD
    S["Solve f_x = 0 and f_y = 0 together"] --> D{"At each solution, compute D = f_xx * f_yy - (f_xy)^2"}
    D -->|"D > 0"| A{"Sign of f_xx"}
    A -->|"positive"| MIN["Local minimum"]
    A -->|"negative"| MAX["Local maximum"]
    D -->|"D < 0"| SAD["Saddle point"]
    D -->|"D = 0"| INC["Inconclusive: study f itself"]
    X["Check separately: non-differentiable points and domain edges"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $f(x,y)=x^3-3x+y^2$

**Step 1: find the gradient.** Candidates can only be where the tilt vanishes.

$$
f_x = 3x^2-3, \qquad f_y = 2y
$$

**Step 2: solve both equations together.** A critical point must be flat in both directions at once.

$$
3(x-1)(x+1)=0 \Rightarrow x=\pm1, \qquad 2y=0 \Rightarrow y=0
$$

The candidates are $(1,0)$ and $(-1,0)$.

**Step 3: find the second partials.** These measure bending.

$$
f_{xx}=6x,\quad f_{xy}=0,\quad f_{yy}=2,\quad D = 12x - 0 = 12x
$$

**Step 4: evaluate at each point separately**, because bending changes from place to place.

| Point | $f_{xx}$ | $D$ | Verdict | Height |
| --- | --- | --- | --- | --- |
| $(1,0)$ | $6$ | $12$ | local minimum | $-2$ |
| $(-1,0)$ | $-6$ | $-12$ | saddle | $2$ |

**Step 5: check with numbers.**

- At $(-1,0)$: $f(-0.9,0)=1.971$ is below $2$, and $f(-1,0.1)=2.01$ is above $2$. This is a saddle.
- At $(1,0)$: $f(1.1,0)=-1.969$ and $f(1,0.1)=-1.99$ are both above $-2$. This agrees with a minimum.

**The test is local.** $f(-3,0) = -18$ is far below $-2$, so $(1,0)$ is not a global minimum.

#### Faded example: $f(x,y)=x^2-3xy+y^2$

> [!question] Finish the analysis  
> The first step is done for you:
>
> $$
> f_x = 2x-3y, \qquad f_y = -3x+2y
> $$
>
> 1. Solve $f_x=0$ and $f_y=0$ together.
> 2. Compute $f_{xx}, f_{xy}, f_{yy}$ and $D$, then classify.
> 3. Complete the square in $f$ and name one point near the origin where $f<0$.

> [!check]- Answer & Why  
> **1.** From $f_x=0$, $x=\tfrac32 y$. Substituting into $f_y=0$ gives $-\tfrac92y+2y = -\tfrac52 y=0$. So $y=0$ and $x=0$. The only critical point is $(0,0)$.
>
> **2.** $f_{xx}=2$, $f_{xy}=-3$, $f_{yy}=2$, so $D = (2)(2)-(-3)^2 = -5<0$. It is a **saddle**.
>
> **3.** $f = \left(x-\tfrac32 y\right)^2 - \tfrac54 y^2$. Make the first square zero by taking $x=\tfrac32 y$. For example, $(0.3, 0.2)$ gives $0.09-0.18+0.04=-0.05<0$.
>
> **Why:** one square is added and the other subtracted, so you can go uphill or downhill by choosing which one to switch off.

#### Misconception repair

**Misconception 1: "The gradient is zero, so this is a minimum or a maximum."**  
Refutation: $x^3-3x+y^2$ has zero gradient at $(-1,0)$, yet nearby values are both above and below $2$. Zero gradient describes only the tilt. Bending decides the type.

**Misconception 2: "It is a minimum along the $x$-slice and the $y$-slice, so it is a local minimum."**  
Refutation: $x^2-3xy+y^2$ has $f_{xx}=2>0$ and $f_{yy}=2>0$, yet along $y=x$ it equals $-x^2$. The slices inspect $Q(1,0)=A$ and $Q(0,1)=C$. They never see the mixed term $2Bhk$, which acts only when both coordinates move.

#### When $D=0$, the test is silent

All three functions below have a critical point at the origin where every second partial is $0$, so $D=0$.

| Function | Nearby behavior | Type at origin |
| --- | --- | --- |
| $x^4+y^4$ | positive away from origin | minimum |
| $-(x^4+y^4)$ | negative away from origin | maximum |
| $x^4-y^4$ | positive on $x$-axis, negative on $y$-axis | saddle |

> [!question] Predict, then verify  
> Classify the origin for $u(x,y)=(x-y)^2+y^4$ and for $v(x,y)=(x-y)^2-y^4$.

> [!check]- Answer & Why  
> Both have $f_{xx}=2$, $f_{xy}=-2$, $f_{yy}=2$ at the origin, so $D=0$.
>
> - $u$ is a sum of even powers. It is zero only when $y=0$ and $x=y$, so the origin is a **minimum**.
> - $v$ equals $-y^4<0$ on the line $x=y$, and $x^2>0$ on the line $y=0$. The origin is a **saddle**.
>
> **Why:** along $x=y$ the quadratic bending is zero, so the fourth-power term decides. The Hessian cannot see it.

#### Where else to look

| Situation | Example | What happens |
| --- | --- | --- |
| Gradient does not exist | $\sqrt{x^2+y^2}$ at $(0,0)$ | It is a minimum (a cone tip), but $f_x$ does not exist there. |
| Edge of a restricted domain | $x+y$ with $0\le x\le1$, $0\le y\le1$ | $\nabla f=(1,1)$ is never zero, yet the minimum is at $(0,0)$ and the maximum at $(1,1)$. |

#### Bridge to Physics 02 and Machine Learning

Both subjects use quantities that depend on several inputs. The chain rule turns any straight walk through those inputs into a one-variable problem:

$$
g'(0)=\nabla f(p)\cdot\mathbf h, \qquad g''(0)=\mathbf h^{T}H\mathbf h
$$

With $n$ inputs, $\nabla f$ has $n$ entries and $H$ is $n\times n$. The meaning stays the same: tilt, then bending. The shortcut using $D$ and $f_{xx}$ is **only for two variables**.

### Exit Check (Production & Transfer)

Work these with the sections above closed.

> [!question] A. Explain the cause  
> Why must a differentiable function have $\nabla f=\mathbf 0$ at an interior local minimum? Why does the reverse fail?

> [!check]- Answer & Why  
> Every line through the point gives a one-variable function with a local minimum at $t=0$. Fermat's theorem and the chain rule give $\nabla f\cdot\mathbf u=0$ for every direction $\mathbf u$, so the gradient is zero.
>
> The reverse fails because zero gradient says only that the first-order change vanishes. Higher-order changes can still be positive one way and negative another.

> [!question] B. New surface  
> Find and classify all critical points of $f(x,y)=x^3+y^3-3xy$.

> [!check]- Answer & Why  
> $f_x=3x^2-3y=0$ gives $y=x^2$. $f_y=3y^2-3x=0$ then gives $x^4-x=0$, or $x(x-1)(x^2+x+1)=0$. The last factor has no real roots (discriminant $-3$). The points are $(0,0)$ and $(1,1)$.
>
> $f_{xx}=6x$, $f_{yy}=6y$, $f_{xy}=-3$, so $D=36xy-9$.
>
> - $(0,0)$: $D=-9<0$, a **saddle**. Here $f_{xx}=0$, but $D<0$ still settles it.
> - $(1,1)$: $D=27>0$ and $f_{xx}=6>0$, a **local minimum** with value $-1$.
>
> It is not global, since $f(-2,0)=-8$.

> [!question] C. Transfer: fit a line to data  
> You want a line $y=mx+c$ close to the points $(0,1)$, $(1,3)$, $(2,4)$. At each point, the *miss* is the line's height minus the data height. The total squared miss is
>
> $$
> L(m,c)=(c-1)^2+(m+c-3)^2+(2m+c-4)^2
> $$
>
> Find the critical point and classify it. Is it only a local result?

> [!check]- Answer & Why  
> $L_m = 2(m+c-3)+4(2m+c-4)=10m+6c-22$.
>
> $L_c = 2(c-1)+2(m+c-3)+2(2m+c-4)=6m+6c-16$.
>
> Setting both to zero and subtracting the second equation from the first gives $4m=6$. So $m=\tfrac32$ and $c=\tfrac76$.
>
> $L_{mm}=10$, $L_{mc}=6$, $L_{cc}=6$, so $D=60-36=24>0$ with $L_{mm}>0$. It is a minimum, with $L=\tfrac16$.
>
> **It is also global.** $L$ is exactly quadratic, so the second-order formula has no error term. Therefore $L(p+\mathbf h)-L(p)=\tfrac12 Q>0$ for every nonzero step, large or small. This conclusion comes from the special form of $L$, not from the local test alone.

### Retention Anchors

**Core primitives**

- Critical point: an interior point where $\nabla f=\mathbf 0$.
- Second-order model: $f(p+\mathbf h)\approx f(p)+\nabla f\cdot\mathbf h+\tfrac12\mathbf h^{T}H\mathbf h$.
- Test number: $D=f_{xx}f_{yy}-f_{xy}^2$.

**Causal edges**

- Extremum along every line → every directional slope is zero → $\nabla f=\mathbf 0$.
- Zero tilt → the bending term controls nearby heights.
- Completing the square → the signs of $f_{xx}$ and $D/f_{xx}$ give minimum, maximum, or saddle.

**Boundary conditions**

- The test is **local**.
- It assumes an interior point and continuous second partials.
- $D=0$ is **inconclusive**, so study the function's values directly.
- Check domain edges and non-differentiable points separately.
- The $D$ shortcut applies to two variables.

**Self-test cue:** *flat first, bending second, exceptions third.*
