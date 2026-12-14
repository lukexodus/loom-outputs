## Constrained optimization: the chain rule along a constraint gives Lagrange's condition

### Advance Organizer

**Where you are.** Chapter 9 is about finding the best value of a multivariable function. Until now you either looked for places where $\nabla f = \mathbf{0}$, or you *eliminated* the constraint by substitution. This unit adds a third tool. It comes from the path chain rule you already own.

**The problem it solves.** You want the largest or smallest value of an **objective** $f(x,y)$, but the point $(x,y)$ must obey a rule $g(x,y)=c$ (the **constraint**). Substitution works only when you can solve the constraint for one variable cleanly, and it breaks the symmetry between $x$ and $y$. The new method needs no solving for a variable, and it produces a bonus number, $\lambda$, that has a real meaning.

**One-sentence refreshers (your prerequisites):**

- *Optimization by modeling (ch04.it04):* the objective is the quantity you want big or small, the constraint is the rule the variables obey, and you check critical points and endpoints.
- *Gradients and level sets (ch07.it04):* $\nabla f$ points uphill, is perpendicular to the level curve through the point, and is longer where contours are closer.
- *Chain rule along a path (ch08.it01):* $\frac{d}{dt} f(\mathbf r(t)) = \nabla f(\mathbf r(t)) \cdot \mathbf r'(t)$.
- *Systems of equations (ch00.it06):* solve by substituting one equation into another, then check every candidate in all original equations.

**New words, defined before use:**

| Term | Meaning here |
| --- | --- |
| Constraint curve | All points $(x,y)$ satisfying $g(x,y)=c$ |
| Extremum | A maximum or a minimum |
| Normal vector | A vector perpendicular to a curve at a point |
| $\lambda$ ("lambda", the multiplier) | A number that scales $\nabla g$ into $\nabla f$ |
| Candidate | A point that passes a necessary test, which is not yet proven to be an optimum |

> [!question] Entry Prediction  
> A rectangle has perimeter 20, so its sides satisfy $x+y=10$. Its area is $f=xy$. Commit to two predictions before reading on: (1) Which $(x,y)$ on the line $x+y=10$ gives the largest area? (2) At that point, is the gradient $\nabla f = (y, x)$ equal to $(0,0)$?
>
> > [!check]- Answer & Why  
> > (1) $(5,5)$, the square. The area is 25, and the neighbors, such as $4\times 6 = 24$, are smaller. (2) **No.** $\nabla f(5,5) = (5,5) \ne \mathbf 0$. The point is best *among allowed points*, not best in the whole plane. Moving uphill along $(5,5)$ would leave the line, which the rule forbids. The rest of the unit explains exactly what *does* vanish there.

### Concrete-to-Abstract Model

**Concrete case.** Walk along the constraint line $x+y=10$. Moving the point one unit right means moving it one unit down, so the direction of travel is $\mathbf T=(1,-1)$. For each point we compute $f=xy$, the gradient $\nabla f=(y,x)$, and how fast $f$ changes per step along the line, which is $\nabla f\cdot \mathbf T = y-x$.

| $x$ | $y=10-x$ | $f=xy$ | $\nabla f=(y,x)$ | $\nabla f\cdot(1,-1)=y-x$ |
| --- | --- | --- | --- | --- |
| 1 | 9 | 9 | (9, 1) | +8 |
| 3 | 7 | 21 | (7, 3) | +4 |
| **5** | **5** | **25** | **(5, 5)** | **0** |
| 7 | 3 | 21 | (3, 7) | −4 |
| 9 | 1 | 9 | (1, 9) | −8 |

The gradient is never zero in this table. What reaches zero at $x=5$ is the *component of $\nabla f$ along the path*. The rate of change along the path switches from positive to negative there.

**Structural picture.** The line $x+y=10$ crosses the level curves $xy=9$ twice, so it is still climbing there. It only *touches* the level curve $xy=25$, and it never reaches $xy=36$. A line that touches a level curve without crossing it is tangent to it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 400" width="100%" style="max-width:540px" role="img" aria-labelledby="svgt1">  
<title id="svgt1">(svg_diagram) Level curves xy = 9, 25, 36 (dashed) and the constraint line x + y = 10 (solid). The line is tangent to xy = 25 at (5, 5), where the gradient of f is parallel to the gradient of g.</title>  
<line x1="40" y1="360" x2="395" y2="360" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="360" x2="40" y2="15" stroke="currentColor" stroke-width="1.5" />  
<text x="398" y="364" fill="currentColor" font-size="13">x</text>  
<text x="28" y="18" fill="currentColor" font-size="13">y</text>  
<text x="176" y="376" fill="currentColor" font-size="11">5</text>  
<text x="314" y="376" fill="currentColor" font-size="11">10</text>  
<text x="24" y="224" fill="currentColor" font-size="11">5</text>  
<text x="20" y="84" fill="currentColor" font-size="11">10</text>  
<polyline points="68,108 82,192 96,234 124,276 166,304 208,318 292,332" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5,4" opacity="0.6" />  
<text x="296" y="346" fill="currentColor" font-size="11">xy=9</text>  
<polyline points="110,80 124,127 152,185 180,220 215,248 273,276 320,290" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5,4" opacity="0.6" />  
<text x="324" y="294" fill="currentColor" font-size="11">xy=25</text>  
<polyline points="124,24 152,108 180,158 208,192 242,220 292,248 376,276" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5,4" opacity="0.6" />  
<text x="380" y="272" fill="currentColor" font-size="11">xy=36</text>  
<line x1="40" y1="80" x2="320" y2="360" stroke="`#1c7ed6`" stroke-width="2.5" />  
<text x="60" y="68" fill="`#1c7ed6`" font-size="12">constraint x+y=10</text>  
<circle cx="180" cy="220" r="5" fill="`#d9480f`" />  
<line x1="180" y1="220" x2="216" y2="184" stroke="`#d9480f`" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="222" y="180" fill="`#d9480f`" font-size="12">∇f ∥ ∇g</text>  
<text x="232" y="228" fill="currentColor" font-size="12">(5, 5)</text>  
</svg>

**Abstract derivation.** Here is the whole argument, which we then execute line by line.

```mermaid
flowchart TD
  A["Constraint g(x,y)=c defines a curve"] --> B["Walk along it: path r(t), with r(0)=p"]
  B --> C["f along the path: h(t)=f(r(t))"]
  B --> D["g along the path: g(r(t))=c, a constant"]
  C --> E["Optimum at t=0 forces h'(0)=0"]
  E --> F["Chain rule: grad f(p) · r'(0) = 0"]
  D --> G["Chain rule: grad g(p) · r'(0) = 0"]
  F --> H["Both gradients are perpendicular to the same tangent r'(0)"]
  G --> H
  H --> I["In the plane: grad f = λ grad g, if grad g is not 0"]
```

### The derivation, step by step

Suppose $p$ is a point on the constraint curve where $f$ is largest or smallest *among points on the curve*.

1. **Make the curve a path.** Choose a smooth path $\mathbf r(t)$ that stays on the curve, with $\mathbf r(0)=p$ and velocity $\mathbf T=\mathbf r'(0)\neq \mathbf 0$. *Why:* a path turns "walk along the curve" into a single-variable problem.
2. **Look at $f$ along the path.** Define $h(t)=f(\mathbf r(t))$. Because $p$ is the best point on the curve, $h$ has an extremum at $t=0$.
3. **Apply Fermat.** An interior extremum of a one-variable function forces $h'(0)=0$.
4. **Apply the chain rule.** $h'(0)=\nabla f(p)\cdot \mathbf T$. So $\nabla f(p)\cdot \mathbf T=0$.
5. **Use the constraint.** Every point of the path satisfies $g(\mathbf r(t))=c$, so $g$ is constant along it and its derivative is $0$. By the same chain rule, $\nabla g(p)\cdot \mathbf T=0$.
6. **Compare.** Both $\nabla f(p)$ and $\nabla g(p)$ are perpendicular to the same nonzero vector $\mathbf T=(a,b)$.
7. **Use the plane's geometry.** A vector $(p_1,q_1)$ with $ap_1+bq_1=0$ must be a multiple of $(-b,a)$. (If $a\ne0$, then $p_1=-bq_1/a$, so $(p_1,q_1)=\tfrac{q_1}{a}(-b,a)$; if $a=0$, then $b\neq0$ forces $q_1=0$, so $(p_1,q_1)=\tfrac{p_1}{-b}(-b,a)$.) So $\nabla g=s_1(-b,a)$ and $\nabla f=s_2(-b,a)$. If $\nabla g\ne\mathbf 0$, then $s_1\neq 0$, and

   $$
   \nabla f(p)=\lambda\,\nabla g(p),\qquad \lambda=\frac{s_2}{s_1}.
   $$

**Why $\nabla g\neq \mathbf 0$ matters.** Implicit differentiation (ch04.it03) gives the same slope information. Using $x$ as the parameter, the path is $(x, y(x))$. Differentiating $g(x,y(x))=c$ gives $g_x+g_y\,y'=0$, so $y'=-g_x/g_y$. This needs $g_y\neq0$. If $\nabla g$ were $\mathbf 0$, the curve might have no well-defined tangent, and step 1 fails. Substituting into step 4 gives $f_x - f_y\,g_x/g_y=0$. Setting $\lambda=f_y/g_y$ gives $f_x=\lambda g_x$ and $f_y=\lambda g_y$, which is the same result.

**The recipe.** The unknowns are $x$, $y$, $\lambda$, and the three equations are

$$
\frac{\partial f}{\partial x}=\lambda\frac{\partial g}{\partial x},\qquad \frac{\partial f}{\partial y}=\lambda\frac{\partial g}{\partial y},\qquad g(x,y)=c.
$$

**Invariant.** At a constrained optimum, the level curve of $f$ is tangent to the constraint curve, and $\nabla f$ is purely normal to the constraint.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: maximize $xy$ subject to $x+y=10$

**Setup.** $f=xy$, $g=x+y$, $c=10$. To find $\nabla f$, freeze one variable at a time: $f_x=y$ and $f_y=x$. So $\nabla f=(y,x)$ and $\nabla g=(1,1)$.

**Way 1: Lagrange's condition.**

1. Write $\nabla f=\lambda\nabla g$: $(y,x)=\lambda(1,1)$, so $y=\lambda$ and $x=\lambda$. *Why:* two equations, one per coordinate.
2. Add the constraint: $x+y=10$ becomes $\lambda+\lambda=10$, so $\lambda=5$ and $x=y=5$. *Why:* the constraint is the third equation that pins down the last unknown.
3. Evaluate: $f(5,5)=25$.
4. Check the constraint: $5+5=10$ ✓.

**Way 2: substitution (the cross-check).**

1. Solve the constraint for $y=10-x$.
2. The objective becomes $h(x)=x(10-x)=10x-x^2$.
3. $h'(x)=10-2x=0$ gives $x=5$, so $y=5$ ✓.
4. $h''(x)=-2<0$, so this is a maximum. The endpoints $x=0$ and $x=10$ give area $0<25$ ✓.

Both ways agree on $(5,5)$ with $f=25$.

**Reading $\lambda$.** For a general constraint $x+y=c$, the same steps give $x=y=c/2$ and optimum value $c^2/4$. The rate at which this best value changes with $c$ is

$$
\frac{d}{dc}\frac{c^2}{4}=\frac{c}{2}=5\quad\text{at }c=10,
$$

which equals $\lambda$. **$\lambda$ is the sensitivity of the best value to the constraint.** Its units are units of $f$ per unit of $c$, here m² of area per m of half-perimeter, which is $5$ m. [Established in these examples; in general the claim needs smoothness conditions, and we verify it by example here rather than prove it.]

#### Faded Example B: extremize $x^2+y^2$ subject to $2x+y=5$

The first two steps are done for you. $f=x^2+y^2$, so $\nabla f=(2x,2y)$. $g=2x+y$, so $\nabla g=(2,1)$. The condition $\nabla f=\lambda\nabla g$ gives

$$
2x=2\lambda,\qquad 2y=\lambda,\qquad 2x+y=5.
$$

> [!question]  
> (a) Solve for $x$, $y$, $\lambda$. (b) Cross-check by substituting $y=5-2x$. (c) Decide whether it is a minimum or maximum, and say what $f$ measures geometrically. (d) Verify that $\lambda$ equals the sensitivity $\frac{d f_{\text{opt}}}{dc}$ by redoing the problem with $2x+y=c$.
>
> > [!check]- Answer & Why  
> > (a) From the first two equations, $x=\lambda$ and $y=\lambda/2$. Into the constraint: $2\lambda+\lambda/2=5$, so $\tfrac52\lambda=5$ and $\lambda=2$. Then $(x,y)=(2,1)$ and $f=4+1=5$.
> >
> > (b) $h(x)=x^2+(5-2x)^2=5x^2-20x+25$. $h'(x)=10x-20=0$ gives $x=2$ and $y=1$ ✓.
> >
> > (c) $h''=10>0$, so it is a **minimum**. No maximum exists, because $h(x)\to\infty$ as $x\to\pm\infty$. Geometrically, $f$ is the squared distance from the origin, so $(2,1)$ is the closest point of the line to the origin. Check: the line's direction is $(1,-2)$ and $(2,1)\cdot(1,-2)=0$, so the segment from the origin is perpendicular to the line ✓.
> >
> > (d) With $2x+y=c$: Lagrange gives $x=\lambda$, $y=\lambda/2$, so $\tfrac52\lambda=c$ and $\lambda=\tfrac{2c}{5}$. Substitution gives $h=x^2+(c-2x)^2=5x^2-4cx+c^2$, so $h'=10x-4c=0$, $x=\tfrac{2c}5$, $y=\tfrac c5$, and $f_{\text{opt}}=\tfrac{4c^2}{25}+\tfrac{c^2}{25}=\tfrac{c^2}{5}$. Then $\frac{d}{dc}\frac{c^2}{5}=\frac{2c}{5}$, which equals $\lambda$ for every $c$ ✓ (and $=2$ at $c=5$).

#### Misconception repair 1: "At a constrained optimum, $\nabla f$ must be zero"

**Refutation by counterexample.** In Example A, $\nabla f(5,5)=(5,5)\neq\mathbf 0$. If you demanded $\nabla f=\mathbf 0$, you would find only $(0,0)$, but $0+0\ne 10$, so that point isn't allowed.

**Why the belief feels right.** Fermat's theorem says $f'=0$ at an interior optimum, but it applies to a function of *one* variable on an *open* stretch. Here the competition is only among points on the curve, so only the **component of $\nabla f$ along the curve** must vanish (step 4). The perpendicular component is allowed to be anything, and it is exactly the part that $\lambda\nabla g$ supplies.

#### Misconception repair 2: "Lagrange multipliers always find the global optimum"

The conditions are *necessary*: they list candidates. Three ways they can mislead:

- **A candidate can be neither max nor min.** Take $f=y$ on $g=y-x^3=0$. Then $\nabla f=(0,1)$ and $\nabla g=(-3x^2,1)$. Equating gives $0=-3\lambda x^2$ and $1=\lambda$, so $x=0$, $y=0$. But along the constraint $f=x^3$, which equals $-1,0,1$ at $x=-1,0,1$. The candidate is an inflection, not an extremum. This is the same $x^3$ warning as for $f'=0$ in one variable.
- **The optimum may not exist.** Example A has no minimum and Example B has no maximum, so only one candidate appeared each time.
- **The method misses points where $\nabla g=\mathbf 0$.** Take $f=x$ on $y^2=x^3$, that is, $g=y^2-x^3=0$. Parametrize as $(t^2,t^3)$. Then $f=t^2$ is smallest at $t=0$, the origin. But $\nabla g=(-3x^2,2y)=(0,0)$ there, and the path's velocity $(2t,3t^2)$ is zero at $t=0$, so step 1 fails. The equations $1=-3\lambda x^2$, $0=2\lambda y$, $y^2=x^3$ have **no solution at all**. The true minimum is invisible to the method.

**What to do.** Compare the candidates' $f$-values, check ends or edges of the constraint curve (as in the closed-interval method), separately check points where $\nabla g=\mathbf 0$, and confirm by substitution when possible.

### Exit Check (Production & Transfer)

> [!question]  
> **1. Causal explanation (unaided).** In three or four sentences, explain *why* $\nabla f$ must be parallel to $\nabla g$ at a constrained maximum, and why $\nabla f$ does not have to be $\mathbf 0$. Name the condition on $g$ the argument needs.
>
> > [!check]- Answer & Why  
> > Along any path on the constraint curve through the optimum $p$, the function $h(t)=f(\mathbf r(t))$ has an extremum, so $h'(0)=\nabla f\cdot \mathbf r'(0)=0$. Also $g$ is constant on the path, so $\nabla g\cdot\mathbf r'(0)=0$. Both gradients are perpendicular to the same nonzero tangent, and in the plane that leaves only one direction, so $\nabla f=\lambda\nabla g$. Only the component of $\nabla f$ along the curve must vanish, and the normal component is free, so $\nabla f\neq\mathbf 0$ is allowed. The argument needs $\nabla g(p)\neq\mathbf 0$, so the curve has a genuine tangent and $\lambda$ is well defined.

> [!question]  
> **2. Novel application.** Find the largest and smallest values of $f(x,y)=x+2y$ on the circle $x^2+y^2=5$. Report $\lambda$ for each candidate. Then (i) cross-check by testing one other point on the circle, and (ii) verify the sensitivity meaning of $\lambda$ for the maximum, using the fact that for a vector $\mathbf u=(1,2)$ and a point $\mathbf v=(x,y)$ on a circle of squared radius $c$, $\mathbf u\cdot\mathbf v=|\mathbf u||\mathbf v|\cos\theta$.
>
> > [!check]- Answer & Why  
> > $\nabla f=(1,2)$ and $\nabla g=(2x,2y)$. So $1=2\lambda x$ and $2=2\lambda y$, giving $x=\tfrac1{2\lambda}$ and $y=\tfrac1\lambda$, hence $y=2x$. The constraint gives $x^2+4x^2=5$, so $x=\pm1$. The candidates are $(1,2)$ with $f=5$ and $\lambda=\tfrac12$, and $(-1,-2)$ with $f=-5$ and $\lambda=-\tfrac12$. A circle is a finite closed loop with no endpoints, so (like the closed-interval method) the largest and smallest values exist and must be among the candidates: **max 5, min −5**.
> >
> > (i) Test $(\sqrt5,0)$: $f=\sqrt5\approx2.24$, which lies between $-5$ and $5$ ✓.
> >
> > (ii) On a circle with $x^2+y^2=c$, $|\mathbf v|=\sqrt c$ and $|\mathbf u|=\sqrt5$, so the largest $\mathbf u\cdot\mathbf v$ is $\sqrt5\sqrt c$ (at $\cos\theta=1$). Then $\frac{d}{dc}\sqrt{5c}=\frac{\sqrt5}{2\sqrt c}$, which at $c=5$ is $\tfrac{\sqrt5}{2\sqrt5}=\tfrac12=\lambda$ ✓.

> [!question]  
> **3. Diagnose.** A student solves a Lagrange system, gets exactly one candidate, and writes "so this is the maximum." Name two checks the student skipped.
>
> > [!check]- Answer & Why  
> > (1) Whether a maximum even exists, and how $f$ compares with the candidate elsewhere on the curve, for example at its ends or far away (Example A has a maximum but no minimum). Comparing values or using substitution settles this. (2) Points where $\nabla g=\mathbf 0$ and ends of the constraint curve, because the derivation breaks there and the equations can't see them (the cusp $y^2=x^3$). The conditions only generate candidates.

### Retention Anchors

**Core primitives**

- Constraint curve $g(x,y)=c$, parametrized as a path $\mathbf r(t)$ with velocity $\mathbf T$.
- Objective along the path: $h(t)=f(\mathbf r(t))$, with $h'(t)=\nabla f\cdot\mathbf r'(t)$.
- Lagrange system: $\nabla f=\lambda\nabla g$ together with $g=c$, which gives 3 equations for $x,y,\lambda$.
- Cross-check: substitute the constraint into $f$, then use $h'=0$ and the second derivative.

**Causal edges**

- Optimum on the curve → $h'(0)=0$ → $\nabla f\perp\mathbf T$.
- Constant $g$ on the curve → $\nabla g\perp\mathbf T$.
- Two vectors perpendicular to the same nonzero vector in the plane → parallel → $\nabla f=\lambda\nabla g$.
- Geometric reading: level curve of $f$ tangent to the constraint curve.
- $\lambda=\dfrac{d f_{\text{opt}}}{dc}$: the price, in units of $f$, of loosening the constraint by one unit of $c$ (verified in both examples).

**Boundary conditions**

| Situation | What happens |
| --- | --- |
| $\nabla g=\mathbf 0$ at a point | Method can miss it; check separately (cusp $y^2=x^3$) |
| Constraint curve has ends | Check the endpoints separately |
| Candidate found | Not yet proven an optimum (inflection example $y=x^3$) |
| No max or min exists | System may still return one candidate (Examples A, B) |
| $\nabla f=\mathbf 0$ required? | No. Only the component along the curve vanishes |

**Bridge to Physics 02 and Machine Learning.** Two ideas carry forward. First, "$\nabla f$ is perpendicular to the allowed motion" is the same geometry as a bead on a wire, where the wire can only push perpendicular to itself, so that push is a multiple of $\nabla g$. Second, a problem of the form "best parameters subject to a budget" is solved by the same three equations, with $\lambda$ reporting what each extra unit of budget buys. In every use, the path chain rule $\frac{d}{dt}f(\mathbf r(t))=\nabla f\cdot\mathbf r'(t)$ is the engine.
