## Chapter 9 Synthesis: Multivariable optimization and the bridge to Physics 02 and Machine Learning

This chapter has one idea at its center: **the gradient tells you which way a scalar landscape tilts, and the chain rule turns that tilt into answers about motion, constraints, and sensitivities.** Each unit asks a different question of the same tool. Where is it flat (critical points)? Where can I go while staying on a curve (Lagrange)? How do I walk downhill (descent)? How do I compute the tilt of a long formula (backpropagation)? How does a ball roll on it (physics)?

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Gradient: the vector of partial derivatives"]
  B["Critical point: grad f = 0 (flat first)"]
  C["Hessian and D test: min, max, or saddle (bending second)"]
  D["Chain rule along a path: h'(t) = grad f dot r'(t)"]
  E["Lagrange: grad f = lambda grad g, with g = c"]
  F["Physics: F = - grad U and dU/dt = grad U dot v"]
  G["Equilibrium: critical point of U"]
  H["Stability: D and U_xx decide"]
  I["Gradient descent: x_new = x - eta grad f"]
  J["Curvature sets the safe step: eta < 2 / largest curvature"]
  K["Backpropagation: Jacobian chain rule on a graph"]
  L["Central-difference check at a generic point"]
  M["Exceptions third: edges, kinks, D = 0, grad g = 0"]

  A --> B
  B --> C
  A --> D
  D -->|"constrain the path"| E
  D -->|"path is the motion"| F
  B --> G
  F --> G
  C --> H
  G --> H
  A -->|"follow minus the gradient"| I
  F -->|"a ball rolls the same way"| I
  C -->|"Hessian eigenvalues are the curvatures"| J
  I --> J
  K -->|"supplies the gradient"| I
  K -->|"verified by"| L
  C --> M
  E --> M
```

**How to read it:** Everything grows from the gradient and the chain rule. The left branch (critical points, Hessian, stability) finds where things stop. The right branch (descent, backprop) describes how things move. The physics bridge connects the two, because an equilibrium is a critical point and rolling is descent.

### Side-by-Side Discrimination Table

| Confusable pair | Reach for **A** when… | Reach for **B** when… | Typical failure mode |
| --- | --- | --- | --- |
| **A:** $\nabla f=\mathbf 0$ + $D$ test **B:** Lagrange $\nabla f=\lambda\nabla g$, $g=c$ | **A:** no constraint, and the point is interior. | **B:** you must stay on a curve $g=c$. Only the slope *along* the curve must vanish. | Demanding $\nabla f=\mathbf 0$ on a constraint curve, which usually has no solution. Missing points where $\nabla g=\mathbf 0$. |
| **A:** A candidate point **B:** A proven optimum | **A:** the equations returned a solution. | **B:** you compared $f$ at all candidates and edges, or checked $h''$ or $D$. | Treating "$\nabla f=\lambda\nabla g$ has a solution" as "an optimum exists" ($y=x^3$ inflection). Declaring a max from $D=0$. |
| **A:** Backpropagation (exact, by hand) **B:** Central-difference check | **A:** you need the exact gradient of many parameters from stored forward values. | **B:** you want to *verify* A at a generic point. The error should shrink about ×100 when $h$ shrinks ×10. | Checking at $(1,1)$ or $0$, which hides errors. Shrinking $h$ forever (round-off). Checking at a kink like $\lvert x\rvert$ at $0$. |
| **A:** $\sigma'(z)$ (local derivative at the node) **B:** $\sigma'(x)$ (at the raw input) | **A:** always. Use the stored $a=\sigma(z)$, so $\sigma'=a(1-a)\le\tfrac14$. | **B:** never, unless the input *is* $z$. | Evaluating at the wrong place. Writing $\partial z/\partial w=w$ instead of $x$. Adding paths that don't exist, or forgetting paths that do. |
| **A:** Small step size $\eta$ **B:** Large step size $\eta$ | **A:** you want safe convergence. It is slow along flat directions. | **B:** only up to $\eta<2/\lambda_{\max}$. Past $1/\lambda$ a coordinate overshoots. Past $2/\lambda$ it grows. | Choosing $\eta$ from the flat direction when the steepest one controls stability. Believing that settling down means a *global* minimum. |
| **A:** $\mathbf F=-\nabla U$ (downhill) **B:** $\nabla U$ (uphill) | **A:** conservative forces. The force points steepest *downhill*. | **B:** the direction of fastest *increase* of $U$, which is the opposite of the force. | Sign errors. Assuming every force has a potential (friction and the swirl $(-y,x)$ do not). |
| **A:** Stable equilibrium (min of $U$) **B:** Unstable equilibrium (saddle or max) | **A:** $D>0$ and $U_{xx}>0$. A small push produces a restoring force. | **B:** $D<0$ (saddle) or $D>0$, $U_{xx}<0$ (max). Some pushes grow. | Calling every $F=0$ point "stable". Trusting $D=0$ without looking at values. |

### Interleaved Practice Set

> [!question] **Problem 1 (Physics + Hessian + chain rule).**  
> A potential energy landscape is $U(x,y)=x^3-3x+y^2$.  
> (a) Find every equilibrium and classify its stability.  
> (b) What is the force at $(0.5,\,0)$?  
> (c) A particle at $(0.5,\,0)$ has velocity $\mathbf v=(2,\,0)$. Find $dU/dt$ and the power $\mathbf F\cdot\mathbf v$. How do they relate?

> [!check]- Answer & Why  
> **(a)** Equilibria are critical points of $U$: $U_x=3x^2-3=0$ gives $x=\pm1$, and $U_y=2y=0$ gives $y=0$. So the points are $(1,0)$ and $(-1,0)$.  
> Second partials: $U_{xx}=6x$, $U_{yy}=2$, $U_{xy}=0$, so $D=12x$.
>
> - $(1,0)$: $D=12>0$ and $U_{xx}=6>0$, so it is a minimum and a **stable** equilibrium.
> - $(-1,0)$: $D=-12<0$, so it is a saddle and an **unstable** equilibrium.
>
> **(b)** $\mathbf F=-\nabla U=-(3x^2-3,\;2y)$. At $(0.5,0)$ this is $-(0.75-3,\,0)=(2.25,\,0)$. It points in $+x$, toward the stable point at $x=1$, as it should for a downhill push.
>
> **(c)** $\nabla U=(-2.25,\,0)$, so $dU/dt=\nabla U\cdot\mathbf v=-4.5$. The power is $\mathbf F\cdot\mathbf v=(2.25)(2)=4.5$.  
> They are negatives of each other, $dU/dt=-\mathbf F\cdot\mathbf v$. The force does positive work on the particle, so stored potential energy drops. This is the same chain rule $h'=\nabla f\cdot\mathbf r'$ from the constraint unit.

> [!question] **Problem 2 (Critical point + gradient descent step size).**  
> Let $f(x,y)=x^2+5y^2$.  
> (a) Find and classify the critical point.  
> (b) Gradient descent starts at $(4,\,1)$ with $\eta=0.25$. Compute the first two steps. Does it converge?  
> (c) What range of $\eta$ is safe from every start? What changes if $\eta=0.1$?

> [!check]- Answer & Why  
> **(a)** $\nabla f=(2x,\,10y)=\mathbf 0$ gives $(0,0)$. Also $f_{xx}=2$, $f_{yy}=10$, $f_{xy}=0$, so $D=20>0$ and $f_{xx}>0$. It is a **minimum**, a bowl with curvatures $2$ and $10$. (This matches $\tfrac12(ax^2+by^2)$ with $a=2$, $b=10$.)
>
> **(b)** At $(4,1)$: $\nabla f=(8,10)$, so the new point is $(4-2,\;1-2.5)=(2,\,-1.5)$. At $(2,-1.5)$: $\nabla f=(4,-15)$, so the new point is $(2-1,\;-1.5+3.75)=(1,\,2.25)$.  
> The $x$ values shrink by the factor $1-0.25\cdot2=0.5$. The $y$ values grow by the factor $1-0.25\cdot10=-1.5$, which flips sign and grows. It **diverges** in $y$ because $\eta\times\text{curvature}=2.5>2$.
>
> **(c)** Convergence from every start needs $0<\eta<2/\max(a,b)=2/10=0.2$. The steepest direction, not the flat one, sets the limit.  
> With $\eta=0.1$ the multipliers are $1-0.2=0.8$ for $x$ and $1-1=0$ for $y$. So $y$ lands on $0$ in one step, while $x$ crawls down by a factor of $0.8$ per step. That is the "flat direction crawls" effect.

> [!question] **Problem 3 (Unconstrained vs constrained optimization, and $\lambda$).**  
> Consider $f(x,y)=xy$.  
> (a) Does $f$ have an unconstrained max or min? Use the Hessian test at its critical point.  
> (b) Now maximize $f$ subject to $x+y=c$ with $c=10$, using Lagrange.  
> (c) Confirm with substitution, and show that $\lambda=df_{\text{opt}}/dc$.

> [!check]- Answer & Why  
> **(a)** $\nabla f=(y,\,x)=\mathbf 0$ at $(0,0)$ only. Here $f_{xx}=0$, $f_{yy}=0$, $f_{xy}=1$, so $D=0\cdot0-1=-1<0$. That is a **saddle**, so there is no unconstrained max or min.
>
> **(b)** With $g=x+y$, $\nabla g=(1,1)$. The condition $\nabla f=\lambda\nabla g$ gives $y=\lambda$ and $x=\lambda$, so $x=y$. The constraint $x+y=10$ then gives $x=y=5$, $\lambda=5$, and $f=25$.  
> Note that $\nabla f=(5,5)\ne\mathbf 0$. On the constraint, only the component along the line must vanish.
>
> **(c)** Substitute $y=10-x$: $h(x)=10x-x^2$, so $h'=10-2x=0$ gives $x=5$. And $h''=-2<0$, so it is a **maximum**.  
> For general $c$: $x=y=c/2$ and $f_{\text{opt}}=c^2/4$. Then $df_{\text{opt}}/dc=c/2=5=\lambda$ at $c=10$. ✓  
> This shows that a function with a saddle can still have a clean constrained maximum. The constraint removes the directions that made it a saddle.

> [!question] **Problem 4 (Backpropagation + central-difference check).**  
> A tiny model: $z=wx+b$, $a=\sigma(z)$, $L=(a-t)^2$. Take $x=2$, $t=1$, $w=0$, $b=0$.  
> (a) Run forward, then backward, to get $\partial L/\partial w$ and $\partial L/\partial b$.  
> (b) A central difference in $w$ with $h=0.1$ gives about $-0.49834$. With $h=0.01$ it gives about $-0.49983$. What do these numbers confirm?  
> (c) Why is $w=0$, $b=0$ a weak place to stop checking?

> [!check]- Answer & Why  
> **(a)** Forward: $z=0$, $a=\sigma(0)=0.5$, $L=(0.5-1)^2=0.25$. Store $a$.  
> Backward, starting from $\partial L/\partial L=1$:
>
> - $\partial L/\partial a=2(a-t)=-1$.
> - $\partial a/\partial z=a(1-a)=0.25$ (from the stored $a$), so $\partial L/\partial z=-0.25$.
> - $\partial z/\partial w=x=2$ (the *other* factor), so $\partial L/\partial w=-0.25\cdot2=-0.5$.
> - $\partial z/\partial b=1$, so $\partial L/\partial b=-0.25$.
>
> **(b)** The analytic value is $-0.5$. The errors are about $1.7\times10^{-3}$ at $h=0.1$ and about $1.7\times10^{-5}$ at $h=0.01$. Shrinking $h$ by $10$ shrinks the error by about $100$, the signature of a correct gradient with an $O(h^2)$ central difference. This confirms the backprop result.
>
> **(c)** Here $z=0$, which is the special case where $\sigma'$ is at its maximum of $\tfrac14$ and $b=0$ is a "nice" value. A wrong formula could coincide with the right one there. A sound check uses a *generic* point, such as $w=0.7$, $b=-0.3$, with no variable equal to $0$ or $1$.

### Novel Transfer Challenge

> [!question] **A bead on a wire.**  
> A bead is attached to a spring and sits at position $(x,y)$, so the spring's potential energy is $U(x,y)=x^2+y^2$. The bead is threaded on a straight wire $x+2y=5$ and can only slide along it.
>
> (a) Use Lagrange to find where the bead comes to rest on the wire. Then explain what $\lambda$ means physically, in terms of the spring force $\mathbf F=-\nabla U$ and the push from the wire.  
> (b) Show that $\lambda$ equals the rate at which the minimum energy rises if the wire is moved to $x+2y=c$.  
> (c) Substitute $x=5-2y$ to get a one-variable energy $h(y)$. A student runs gradient descent on $h$ starting at $y=0$. Find the largest safe $\eta$. Then compare $\eta=0.1$ and $\eta=0.25$.  
> (d) In free space, the bowl $x^2+y^2$ would tolerate $\eta=0.25$. Why is the limit so much smaller on the wire?

> [!check]- Answer & Why  
> **(a)** With $g=x+2y$, $\nabla g=(1,2)$. The condition $\nabla U=\lambda\nabla g$ gives $(2x,2y)=\lambda(1,2)$, so $x=\lambda/2$ and $y=\lambda$. The constraint then gives $\lambda/2+2\lambda=5$, so $\lambda=2$, $x=1$, $y=2$, and $U=5$.  
> At that point the spring force is $\mathbf F=-\nabla U=(-2,-4)$. This is **not zero**, because the bead is not at the spring's own minimum $(0,0)$. The wire supplies a constraint force $\lambda\nabla g=(2,4)$, which cancels the spring force exactly. So **$\lambda$ measures the strength of the wire's push** (a normal force perpendicular to the wire, since $\nabla g\perp$ the wire). The bead is at rest because the *tangential* part of $\mathbf F$ is zero, which is exactly "only the component along the curve vanishes."
>
> **(b)** For $x+2y=c$, the same algebra gives $\lambda=2c/5$, $x=c/5$, $y=2c/5$, so $U_{\text{opt}}=c^2/25+4c^2/25=c^2/5$. Then $dU_{\text{opt}}/dc=2c/5$, which at $c=5$ equals $2=\lambda$. ✓ So $\lambda$ is also the energy price of moving the wire outward by one unit of $c$.
>
> **(c)** $h(y)=(5-2y)^2+y^2=25-20y+5y^2$, so $h'(y)=-20+10y=0$ gives $y=2$, and $h''=10>0$ confirms a minimum (matching part (a)). With curvature $10$, descent converges from every start exactly when $0<\eta<2/10=0.2$.
>
> - $\eta=0.1$: the multiplier is $1-1=0$. From $y=0$: $y_1=0-0.1(-20)=2$. It lands on the minimum in one step.
> - $\eta=0.25$: the multiplier is $1-2.5=-1.5$. The error $y-2$ goes $-2\to3\to-4.5\to6.75$, so $y$ goes $0\to5\to-2.5\to8.75$. It **diverges**.
>
> **(d)** In free space the curvature of $x^2+y^2$ is $2$, giving a limit of $\eta<1$. But the step size here is measured in the coordinate $y$. Moving $1$ unit in $y$ along the wire moves the bead $\sqrt5$ units in distance (because $x=5-2y$ changes too). That multiplies the effective curvature by $5$, so $2\times5=10$. The tolerable step shrinks to $2/10=0.2$. Lesson: **the safe step size depends on the curvature in the coordinates you actually step in.** This links the Hessian (bending), the constraint's chain rule, and the descent stability rule from three different units.

**Self-test cue:** *flat first, bending second, exceptions third.* Find where the gradient (or its tangential part) vanishes, read the bending to classify it, and then check edges, kinks, $D=0$, and $\nabla g=\mathbf 0$.
