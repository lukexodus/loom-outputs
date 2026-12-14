## Chapter 8 Synthesis: Jacobians and the multivariable chain rule

The chapter rests on one idea: **near a point, a differentiable map acts like a matrix.** The path rule, the Jacobian and the chain rule all follow from it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Differentiability: near a point, change in output ≈ linear function of change in input"]
    A --> B["One output: gradient row, change in f ≈ grad f · h"]
    A --> C["One input: velocity column, change in r ≈ r' Δt"]
    B -->|"stack one gradient per output"| D["Jacobian J, shape m × n: change in F ≈ J h"]
    C -->|"columns are responses to single inputs"| D
    B --> E["Path rule: df/dt = grad f · r'"]
    C --> E
    E -->|"rate is zero along a level curve"| F["grad f is perpendicular to r'"]
    E -->|"f also depends on t directly"| G["Add the partial of f with respect to t"]
    D -->|"feed one linear model into another"| H["Chain rule: J of G∘H = J_G at H(x), times J_H"]
    E -->|"special case: 1 output, 1 input"| H
    H --> I["Tree rule: multiply along a path, add across paths"]
    D -->|"square J"| J["abs(det J) = local area scale"]
    J -->|"det J = 0"| K["Local collapse: a direction is lost to first order"]
    J -->|"polar map"| L["area ≈ r Δr Δθ"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Gradient** $\nabla f$ vs **Jacobian** $J$ | There is one output | There are several outputs (one gradient per row) | Treating a map with 2 outputs as if it had one gradient |
| **Row** $i$ of $J$ vs **column** $j$ of $J$ | You ask how output $i$ responds to all inputs | You ask how all outputs respond to input $j$ | Writing the transpose, which pairs partials with the wrong steps |
| **Partial** $\partial f/\partial t$ vs **total** $df/dt$ | The position is held fixed | The position moves with $t$ | Dropping either the motion terms or the explicit $t$ term |
| **Rate per time** $df/dt$ vs **slope per distance** $D_u f$ | You care how fast the mover's reading changes | You care how steep $f$ is in direction $u$ | Forgetting the speed: $df/dt = \lVert r'\rVert\, D_u f$ |
| $J_G J_H$ vs $J_H J_G$ | $H$ acts first, then $G$ | $G$ acts first, then $H$ | Reversed order; the shapes may not chain, or may chain and still be wrong |
| $J$ vs $\det J$ | You predict **which way and how much** outputs change | You need **how areas scale** (square $J$ only) | Using one number to predict a vector change |
| **Linear estimate** vs **exact value** | The step is small and an approximation is enough | The step is large or accuracy matters | Treating a zero first-order change as "no change at all" |

### Interleaved Practice Set

Decide which tool each problem needs before you calculate.

> [!question] Problem 1: Two sensors, one moving bug  
> A bug follows $r(t) = (2t,\ t^2)$. Its two sensors read $F(x,y) = (x^2 + y,\ xy)$.  
> Find the rate of change of **both** readings at $t = 1$ using a single matrix product.

> [!check]- Answer & Why  
> At $t=1$ the position is $(2,1)$ and the velocity is $r'(1) = (2,2)$.
>
> $$
> J = \begin{bmatrix} 2x & 1 \\ y & x \end{bmatrix}_{(2,1)} = \begin{bmatrix} 4 & 1 \\ 1 & 2 \end{bmatrix}, \qquad J\,r' = \begin{bmatrix} 4 & 1 \\ 1 & 2 \end{bmatrix}\begin{bmatrix} 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 10 \\ 6 \end{bmatrix}
> $$
>
> **Why:** each row is a gradient, so each output entry is the path rule for one sensor. The shapes are $(2\times2)(2\times1) = 2\times1$.
>
> **Check by substituting first:** the readings are $5t^2$ and $2t^3$. Their derivatives at $t=1$ are $10$ and $6$.

> [!question] Problem 2: Find the mistake  
> Let $f(u,v) = u^2 v$ with $u = s+t$ and $v = st$. At $(s,t) = (1,2)$ a student writes:
>
> $$
> J_f = [\,2uv,\ u^2\,] = [4,\ 1], \qquad [4,\ 1]\begin{bmatrix} 1 & 1 \\ 2 & 1 \end{bmatrix} = [6,\ 5]
> $$
>
> (a) Fix the error.  
> (b) Then find the rate of change of $f$ if $(s,t)$ leaves $(1,2)$ with velocity $(1,-1)$.

> [!check]- Answer & Why  
> **(a)** The student evaluated the outer Jacobian at $(s,t) = (1,2)$. It must be evaluated at the middle point $(u,v) = (3,2)$:
>
> $$
> J_f = [12,\ 9], \qquad [12,\ 9]\begin{bmatrix} 1 & 1 \\ 2 & 1 \end{bmatrix} = [30,\ 21]
> $$
>
> So $\partial f/\partial s = 30$ and $\partial f/\partial t = 21$. The matrix shapes and the order were already correct.
>
> **(b)** Apply the path rule to the result: $[30,\ 21]\cdot(1,-1) = 9$.
>
> **Check:** along this motion $u = 3$ stays fixed, so $f = 9v$. Also $v = (1+\tau)(2-\tau)$ has derivative $1$ at $\tau = 0$, giving a rate of $9$.

> [!question] Problem 3: Hold one output steady  
> Let $F(x,y) = (x^2 + y^2,\ y - 2x)$ at the point $(1,2)$.  
> (a) Find a velocity that keeps $F_1$ momentarily constant. What is the rate of $F_2$ then?  
> (b) Step by $0.1$ times that velocity. Does $F_1$ stay exactly the same?

> [!check]- Answer & Why
>
> $$
> J(1,2) = \begin{bmatrix} 2 & 4 \\ -2 & 1 \end{bmatrix}
> $$
>
> **(a)** We need $\nabla F_1 \cdot r' = (2,4)\cdot r' = 0$. One choice is $r' = (-2,1)$, which runs tangent to the level circle. Then $F_2$ changes at rate $(-2,1)\cdot(-2,1) = 5$. Any nonzero multiple of $r'$ also keeps $F_1$ steady, with the $F_2$ rate scaled to match.
>
> **(b)** The new point is $(0.8,\ 2.1)$. There $F_1 = 5.05$, compared with $5$ at the start. It is **not** exactly constant, because the straight step leaves the curved level set. The error $0.05$ is second order: it equals $\lVert h\rVert^2$. $F_2$ changes by exactly $0.5$ because $F_2$ is linear.

> [!question] Problem 4: Polar motion in a warming field  
> A particle has polar coordinates $(r,\theta)$. At one instant $r=2$, $\theta = \pi/2$, $r' = 3$ and $\theta' = 1$. The temperature is $f(x,y,t) = x + y^2 + t$.  
> (a) Find $df/dt$ for the particle.  
> (b) About how much $xy$-area does the patch $\Delta r = 0.1$, $\Delta\theta = 0.05$ cover at this location?

> [!check]- Answer & Why  
> **(a)** Work in stages. First convert the polar velocity into an $xy$ velocity:
>
> $$
> \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix}\begin{bmatrix} r' \\ \theta' \end{bmatrix} = \begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} 3 \\ 1 \end{bmatrix} = \begin{bmatrix} -2 \\ 3 \end{bmatrix}
> $$
>
> The position is $(0,2)$, so $\nabla f = (1,4)$ in the spatial variables. Add the explicit time term:
>
> $$
> \frac{df}{dt} = (1,4)\cdot(-2,3) + \frac{\partial f}{\partial t} = 10 + 1 = 11
> $$
>
> **(b)** Area $\approx r\,\Delta r\,\Delta\theta = 2(0.1)(0.05) = 0.01$.
>
> **Why:** part (a) needs the full Jacobian because direction matters. Part (b) needs only $\lvert\det J\rvert = r$.

### Novel Transfer Challenge

> [!question] The robot arm and the signal  
> A robot arm has two links of length $1$. Its motor angles $(\alpha,\beta)$ place the tip at
>
> $$
> x = \cos\alpha + \cos(\alpha+\beta), \qquad y = \sin\alpha + \sin(\alpha+\beta)
> $$
>
> A sensor on the tip reads the signal $S(x,y) = x^2 + 3y$. Take $\alpha = 0$ and $\beta = \pi/2$.
>
> (a) How sensitive is the signal to each motor angle?  
> (b) Find a nonzero motor velocity that moves the tip while keeping the signal momentarily constant.  
> (c) The source now fades, so $S = x^2 + 3y - 0.5t$. With the velocity from (b), what does the sensor report?  
> (d) Compute $\det J$ for general $(\alpha,\beta)$. Which arm poses lose a direction of motion?

> [!check]- Answer & Why  
> **Structure:** motor angles → tip position → signal. That is two stages, so use one Jacobian per stage.
>
> **(a)** The tip is at $(1,1)$.
>
> $$
> J_{\text{arm}} = \begin{bmatrix} -\sin\alpha - \sin(\alpha+\beta) & -\sin(\alpha+\beta) \\ \cos\alpha + \cos(\alpha+\beta) & \cos(\alpha+\beta) \end{bmatrix} = \begin{bmatrix} -1 & -1 \\ 1 & 0 \end{bmatrix}
> $$
>
> The outer Jacobian at the tip is $\nabla S = [2,\ 3]$. Therefore
>
> $$
> \left[\frac{\partial S}{\partial\alpha},\ \frac{\partial S}{\partial\beta}\right] = [2,\ 3]\begin{bmatrix} -1 & -1 \\ 1 & 0 \end{bmatrix} = [1,\ -2]
> $$
>
> **(b)** We need $(1,-2)\cdot(\alpha',\beta') = 0$, for example $(\alpha',\beta') = (2,1)$. The tip velocity is $J_{\text{arm}}(2,1) = (-3,2)$. This is nonzero, yet $(2,3)\cdot(-3,2) = 0$. The tip is moving along a level curve of $S$. This holds only at this instant unless the motor velocities keep adjusting.
>
> **(c)** The total rate is the motion part plus the explicit time part: $0 + (-0.5) = -0.5$ per unit time.
>
> **(d)** Expanding the determinant and using the sine subtraction identity gives $\det J_{\text{arm}} = \sin\beta$. It is zero when $\beta = 0$ (arm straight) or $\beta = \pi$ (arm folded). In those poses the two columns are parallel. To first order, the tip can move only perpendicular to the arm, not along it.
>
> **Why this transfers:** the same steps work for any chain of stages. Identify the middle variables, evaluate each Jacobian at the correct point, multiply in order, then add any direct time dependence.
