## Chapter 7 Synthesis: Gradients, directional derivatives, and tangent planes

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  P["Partials fx, fy exist"]
  CP["Partials continuous near p"]
  DIFF["Differentiable at p: error / step length → 0"]
  TP["Tangent plane and linearization: f(p+h) ≈ f(p) + ∇f · h"]
  DU["Directional derivative: D_u f = ∇f · u (u is a unit vector)"]
  COS["D_u f = ‖∇f‖ cos θ"]
  UP["Steepest ascent: u = ∇f / ‖∇f‖, rate ‖∇f‖"]
  PERP["u ⟂ ∇f gives D_u f = 0"]
  LEVEL["∇f ⟂ tangent of the level curve"]
  GAP["Contour gap d ≈ Δc / ‖∇f‖"]
  ZERO["Boundary: ∇f = 0 means no preferred direction; level set can cross or collapse"]
  LOSS["Bridge: ΔL ≈ ∇L · Δw, so descend along -∇L"]
  LOCAL["Boundary: everything is local and first-order; error grows like step squared"]

  P -. "not enough alone" .-> DIFF
  CP -->|"suffices"| DIFF
  DIFF --> TP
  DIFF -->|"valid along every line through p"| DU
  DU --> COS
  COS -->|"cos θ = 1"| UP
  COS -->|"cos θ = 0"| PERP
  PERP --> LEVEL
  UP --> GAP
  LEVEL --> GAP
  TP --> LOSS
  UP --> LOSS
  UP -. "needs ∇f ≠ 0" .-> ZERO
  LEVEL -. "needs ∇f ≠ 0" .-> ZERO
  TP -. "large steps" .-> LOCAL
  UP -. "large steps" .-> LOCAL
```

*Key:* ‖∇f‖ means the length of the gradient, $\sqrt{f_x^2+f_y^2}$. Solid arrows are "causes or implies." Dotted arrows are limits or boundary conditions.

**Reading the map.** Differentiability is the gateway. Once the tangent plane is valid, the rate along any unit direction is $\nabla f\cdot u$. Writing that as a cosine shows that one direction is steepest and that the perpendicular directions give zero rate. Those two facts explain why contours are perpendicular to the gradient and why crowded contours mean a large gradient. Every arrow after differentiability depends on the step being small and on $\nabla f \neq 0$ where noted.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Typical failure mode |
| --- | --- | --- | --- |
| **Partial derivative** vs **directional derivative** | **A:** you want the slope along an axis only, $f_x$ or $f_y$. | **B:** you want the slope along any direction $u$. Partials are the special cases $u=(1,0)$ and $u=(0,1)$. | Assuming the two axis slopes tell you the slope everywhere. That is only safe if $f$ is differentiable. |
| **$\nabla f\cdot v$** vs **$D_u f$** | **A:** $v$ is an arbitrary vector, giving $\lvert v\rvert\,D_{v/\lvert v\rvert}f$. | **B:** $u$ is a unit vector, giving the true slope per unit distance walked. | Dotting with $(3,4)$ without normalizing, which inflates the answer by a factor of $5$. |
| **Partials exist** vs **differentiable** | **A:** you only need $f_x$, $f_y$ as numbers at a point. | **B:** you need a tangent plane, $D_u f=\nabla f\cdot u$, or the linear approximation. Check that the partials are continuous nearby. | Trusting $\nabla f=(0,0)$ at the origin of $x^2y/(x^2+y^2)$. The partials exist, but directional derivatives are not $0$. |
| **Larger partial** vs **$\lVert\nabla f\rVert$** as the steepest rate | **A:** you are walking along one axis only. | **B:** you are free to choose any direction. The best rate is $\sqrt{f_x^2+f_y^2}$. | Saying the steepest rate is $\max(\lvert f_x\rvert,\lvert f_y\rvert)$, which undercounts. |
| **Tangent plane to a graph** vs **tangent line to a level curve** | **A:** you want a linear model of the height $z$ near $p$: $z=f(p)+\nabla f\cdot(x-p)$. | **B:** you want the line of constant height: $\nabla f(p)\cdot(x-p)=0$. | Using the level-curve line (no $z$) as an estimate of the output, or mixing up the two equations. |
| **Gradient** vs **an arrow on the graph** | **A:** the gradient lives in the input plane, with one entry per input. | **B:** the normal to the graph surface lives in $(x,y,z)$-space. It is $(f_x,f_y,-1)$. | Drawing $\nabla f$ as a vector sticking out of the surface. |
| **$\nabla f=0$** vs **minimum or maximum** | **A:** $\nabla f=0$ tells you no direction is first-order preferred. | **B:** you need more information (e.g. the shape of $f$ nearby) to classify the point. | Concluding "gradient zero, so it's a min." It could be a max or a saddle. |
| **Locally steepest** vs **globally best** | **A:** use $\pm\nabla f$ for tiny steps. | **B:** for a big move, the direction to the peak may differ. | Claiming the gradient points at the global maximum. |

### Interleaved Practice Set

Work each problem before opening the answer. The problems deliberately mix ideas from different units.

> [!question] **Problem 1. The hiker's map.**  
> A hiker stands at point $A$. The map software reports the height gradient $\nabla h(A) = (0.06,\ 0.08)$ in meters of height per meter walked. Contour lines are drawn every $5$ m of height.  
> (a) In which unit direction does the ground rise fastest, and how steep is it?  
> (b) Which unit direction lets the hiker walk along a contour, staying at the same height?  
> (c) What is the slope if the hiker walks due east, $u=(1,0)$?  
> (d) Near $A$, how far apart are neighboring contour lines? At another point $B$ the contours are only $25$ m apart. Is $B$ steeper or gentler than $A$, and by how much?

> [!check]- Answer & Why  
> (a) The steepest direction is $\nabla h/\lVert\nabla h\rVert$. Since $\lVert\nabla h\rVert=\sqrt{0.06^2+0.08^2}=0.1$, the direction is $u=(0.6,\,0.8)$ and the rate is $0.1$ (a 10% grade).
>
> (b) A contour direction is perpendicular to the gradient, so $D_uh=0$. Take $u=(0.8,\,-0.6)$, or its opposite. Check: $0.06(0.8)+0.08(-0.6)=0$ ✓.
>
> (c) $D_{(1,0)}h=\nabla h\cdot(1,0)=0.06$. This is just the partial $h_x$. It is smaller than the steepest rate $0.1$ because east is not the steepest direction.
>
> (d) The contour gap is $d\approx\Delta c/\lVert\nabla h\rVert=5/0.1=50$ m near $A$. At $B$ the gap is $25$ m, so $\lVert\nabla h\rVert\approx 5/25=0.2$. $B$ is about **twice as steep**, which is why its contours crowd together.
>
> *Units blended:* steepest ascent, directional derivative, level-set perpendicularity, contour spacing.

> [!question] **Problem 2. One gradient, many questions.**  
> Let $f(x,y)=x^2+3y^2$ and $p=(1,1)$.  
> (a) Find $D_uf(p)$ in the direction of $v=(3,4)$.  
> (b) Write the tangent plane at $p$ and use it to estimate $f(1.1,\ 0.95)$. Compare with the exact value.  
> (c) A classmate says "the steepest rate at $p$ is $6$, the bigger partial." Explain what is wrong.

> [!check]- Answer & Why  
> First, $\nabla f=(2x,6y)$, so $\nabla f(1,1)=(2,6)$ and $f(1,1)=4$.
>
> (a) $v$ is not a unit vector: $\lvert v\rvert=5$. Normalize to $u=(3/5,\,4/5)$. Then $D_uf=2(3/5)+6(4/5)=30/5=\mathbf{6}$. Skipping the normalization gives $30$, which is $5\times$ too big.
>
> (b) The tangent plane is $z=4+2(x-1)+6(y-1)$. With $h=0.1$, $k=-0.05$, the estimate is $4+0.2-0.3=\mathbf{3.9}$. The exact value is $1.21+3(0.9025)=3.9175$. The error is about $0.0175$, small compared with the step length of about $0.11$, as differentiability promises.
>
> (c) The steepest rate is $\lVert\nabla f\rVert=\sqrt{2^2+6^2}=\sqrt{40}\approx 6.32$, which beats $6$. Tilting toward $(1,3)/\sqrt{10}$ lets the unit-length budget use both axes at once. (The value $6$ in part (a) just happens to equal the larger partial. That is a coincidence and not the maximum.)
>
> *Units blended:* tangent plane and error, normalization, steepest-rate misconception.

> [!question] **Problem 3. A function that looks harmless.**  
> Define $f(x,y)=\dfrac{x^2y}{x^2+y^2}$ for $(x,y)\neq(0,0)$ and $f(0,0)=0$. A student computes $f_x(0,0)=0$ and $f_y(0,0)=0$, then claims: "So $\nabla f=(0,0)$, every directional derivative at the origin is $0$, and the tangent plane is $z=0$."  
> (a) Check that both partials really are $0$.  
> (b) Compute $D_uf(0,0)$ directly from the limit definition for $u=(1/\sqrt2,\ 1/\sqrt2)$.  
> (c) What does this tell you about the formula $D_uf=\nabla f\cdot u$ and about a tangent plane here?

> [!check]- Answer & Why  
> (a) On the $x$-axis ($y=0$), $f(x,0)=0$ for all $x$, so $f_x(0,0)=0$. On the $y$-axis ($x=0$), $f(0,y)=0$, so $f_y(0,0)=0$. The student is right so far.
>
> (b) Along $u$, take $(x,y)=(t/\sqrt2,\ t/\sqrt2)$. Then $x^2y=t^3/(2\sqrt2)$ and $x^2+y^2=t^2$, so $f(tu)=t/(2\sqrt2)$. Therefore $D_uf(0,0)=\lim_{t\to0}\dfrac{f(tu)-0}{t}=\dfrac{1}{2\sqrt2}\approx 0.354$.
>
> (c) The formula would give $\nabla f\cdot u=0$, but the true value is $0.354$. So the formula **fails** here. The partials exist, but $f$ is **not differentiable** at the origin, so there is no valid tangent plane. (The plane $z=0$ would predict zero change along the diagonal, yet $f$ rises there.) Existing partials alone are not enough, and continuous partials near the point are what make $D_uf=\nabla f\cdot u$ safe.
>
> *Units blended:* linearization boundary, differentiability, gradient/directional-derivative formula.

> [!question] **Problem 4. Tuning two knobs.**  
> A model has loss $L(w_1,w_2)=(w_1-2)^2+4w_2^2$ at $\mathbf w=(3,1)$.  
> (a) Compute $\nabla L$ there. What is the steepest-descent direction and the rate of decrease?  
> (b) Predict the change in loss for the step $\Delta\mathbf w=(-0.01,\ -0.04)$ using linearization. Then compute the exact change.  
> (c) A step of the same length is taken along $-w_2$ only (the larger partial). Does it reduce the loss by more or less than the steepest-descent step? Roughly how much?

> [!check]- Answer & Why  
> (a) $\nabla L=(2(w_1-2),\ 8w_2)=(2,8)$ at $(3,1)$, and $L(3,1)=1+4=5$. The descent direction is $-\nabla L/\lVert\nabla L\rVert=-(2,8)/\sqrt{68}$, and the rate is $-\lVert\nabla L\rVert=-\sqrt{68}\approx-8.25$ loss units per unit step.
>
> (b) Linear prediction: $\Delta L\approx 2(-0.01)+8(-0.04)=\mathbf{-0.34}$. Exact: $L(2.99,\ 0.96)=0.9801+3.6864=4.6665$, so $\Delta L=-0.3335$. The error is about $0.0065$, tiny relative to the step length $\approx 0.041$. Note that $\Delta\mathbf w=-0.005\,\nabla L$ points straight down the gradient.
>
> (c) The step length is $\sqrt{0.01^2+0.04^2}\approx0.0412$. Along $-w_2$ only, $\Delta L\approx 8(-0.0412)\approx-0.33$. The steepest step gives $\approx 8.25(0.0412)\approx-0.34$. So the axis-only step is **slightly less effective**. The gap is small here because $w_2$'s partial dominates, but it is never better, since $\cos\theta\le 1$.
>
> *Units blended:* linearization bridge to loss, steepest descent, partial vs. gradient.

### Novel Transfer Challenge

> [!question] **The greenhouse sensor.**  
> The concentration of a gas in a greenhouse is modeled by $C(x,y,z)=x^2+2y^2+z^2$ (in ppm, with positions in meters). A sensor sits at $P=(1,1,2)$.  
> (a) Find $\nabla C(P)$ and the direction in which the concentration rises fastest. What is that rate?  
> (b) Write the equation of the tangent plane to the level surface $C=C(P)$ at $P$.  
> (c) The sensor is carried toward the point $Q=(3,1,4)$. What is the initial rate of change of $C$ per meter walked?  
> (d) Use the linear approximation to estimate $C(1.1,\ 0.9,\ 2.05)$ and compare with the exact value. Explain what you see.

> [!check]- Answer & Why  
> First, $\nabla C=(2x,\ 4y,\ 2z)$. At $P$: $C(P)=1+2+4=7$ and $\nabla C(P)=(2,4,4)$.
>
> (a) $\lVert\nabla C\rVert=\sqrt{4+16+16}=6$. The fastest-rise direction is $(2,4,4)/6=(1/3,\ 2/3,\ 2/3)$, with rate $\mathbf{6}$ ppm per meter. The ideas from two variables carry over unchanged to three: one partial per input, same cosine argument.
>
> (b) The gradient is perpendicular to the level surface, so the tangent plane is $\nabla C(P)\cdot(\mathbf x-P)=0$:  
> $2(x-1)+4(y-1)+4(z-2)=0$, which simplifies to $x+2y+2z=7$.
>
> (c) The direction to $Q$ is $Q-P=(2,0,2)$, with length $\sqrt8=2\sqrt2$. Normalize: $u=(1/\sqrt2,\ 0,\ 1/\sqrt2)$. Then $D_uC=(2\cdot1+4\cdot0+4\cdot1)/\sqrt2=6/\sqrt2=3\sqrt2\approx\mathbf{4.24}$ ppm per meter. This is below the maximum of $6$, as it must be.
>
> (d) The step is $\Delta=(0.1,\ -0.1,\ 0.05)$. The linear estimate is $7+2(0.1)+4(-0.1)+4(0.05)=\mathbf{7.0}$. The exact value is $1.21+1.62+4.2025=7.0325$, so the error is $0.0325$. The estimate predicts no change because this step is nearly perpendicular to $\nabla C$ (it lies in the tangent plane, since $\nabla C\cdot\Delta=0$). The small actual change is **second-order**: the step length is about $0.15$, and the error is about $0.0325$, roughly step squared. This is the "local only" boundary at work: first-order information says "flat," but curvature still adds a little.
>
> *Units blended:* tangent hyperplane in $n$ variables, gradient and directional derivative, steepest ascent, level-set perpendicularity, error scaling.
