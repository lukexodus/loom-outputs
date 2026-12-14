## Physics bridge: force as negative gradient, power by the chain rule, equilibria as critical points

### Advance Organizer

This chapter taught you that $\nabla f$ points uphill on a height surface, so $-\nabla f$ points steepest downhill (ch07.it03). Physics uses the same geometry with new names. The height is **potential energy** $U$, and the force on an object is $F=-\nabla U$.

The payoff is compression. A force in the plane is two numbers at every point, but a potential is one number at every point. One landscape $U$ encodes the whole force field. Machine learning uses the same trick: one loss number $L$ encodes every update direction $-\nabla L$.

This unit has three new ideas:

1. $F=-\nabla U$, which in one dimension reads $U(x)=-\int F\,dx$.
2. $\dfrac{dU}{dt}=\nabla U\cdot v$ along a trajectory, which equals $-F\cdot v$.
3. Equilibria are critical points of $U$, and stability is read from the Hessian.

**One-sentence refreshers of what we lean on:**

- **ch08.it01:** along a path, $\frac{d}{dt}f(x(t),y(t))=f_x\,x'+f_y\,y'=\nabla f\cdot r'(t)$.
- **ch09.it01:** a critical point has $\nabla f=0$, and $D=f_{xx}f_{yy}-f_{xy}^2$ with the sign of $f_{xx}$ classifies it.
- **ch05.it05:** if $G'=f$ then $\int_a^b f\,dx=G(b)-G(a)$. (We call the antiderivative $G$ so it does not clash with force $F$.)

**Vocabulary we will use (pre-trained here):**

| Term | Meaning in this unit | Unit |
| --- | --- | --- |
| Force $F$ | A push or pull, drawn as an arrow (a vector) | newton (N) |
| Velocity $v$ | $r'(t)$, the arrow of motion | m/s |
| Work | Energy a force hands to an object as it moves: slice the path into tiny steps $h$ and add up $F\cdot h$ | joule (J) = N·m |
| Potential energy $U$ | Stored energy depending only on position. It is one number (a *scalar*) per point, defined so that **work done by the force = −(change in $U$)** | J |
| Power | Rate of energy transfer | watt (W) = J/s |
| Equilibrium | A position where $F=0$, so a resting object stays put | — |
| Stable / unstable | After a small nudge, the force pushes the object back / pushes it further away | — |
| Conservative force | A force whose work between two points is the same along every route. Only these have a potential | — |

We use $g=10$ m/s² (rounded from 9.8) so every calculation can be done by hand.

---

### Entry Prediction

> [!question] Entry Prediction  
> A marble sits in a bowl whose energy landscape is $U(x,y)=\tfrac{k}{2}(x^2+y^2)$ with $k=2$ N/m. The marble is at $(3,4)$ m. Commit to two guesses before opening the answer:  
> (a) Does the force on the marble point toward the origin, away from it, or sideways?  
> (b) If you move the marble farther from the origin, does the force get weaker, stay the same, or get stronger?

> [!check]- Answer & Why  
> (a) Toward the origin. (b) Stronger.  
> $U$ grows with distance from the center, so the bowl gets steeper farther out. The force is the steepest-downhill push, and its size is the steepness. Here $F=-k(x,y)=(-6,-8)$ N, and $|F|=\sqrt{36+64}=10$ N. If you guessed "away, because $U$ is bigger out there," that is Misconception 1, which we refute below.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete. A 2 kg ball and gravity

Let $y$ be height in metres, pointing up. Gravity's force on the ball is $F_y=-mg=-(2)(10)=-20$ N: 20 N downward.

> **Worked Example 1: build $U$ from the definition.**
>
> 1. Lift the ball from $y=0$ to $y=1$. The displacement is $+1$ m, and gravity's force is $-20$ N.
> 2. Work done *by gravity* $=F_y\cdot\Delta y=(-20)(1)=-20$ J. Gravity lost energy to the lift.
> 3. By the definition, $\Delta U=-\text{work}=+20$ J. Choose $U(0)=0$.
> 4. Each extra metre of height costs another 20 J, so $U(y)=20y$.

| $y$ (m) | $U=20y$ (J) | $dU/dy$ (J/m = N) | $F_y$ (N) |
| --- | --- | --- | --- |
| 0 | 0 | +20 | −20 |
| 1 | 20 | +20 | −20 |
| 2 | 40 | +20 | −20 |
| 3 | 60 | +20 | −20 |

The slope of $U$ is $+20$, and the force is $-20$, the same size with the opposite sign. The force points toward *smaller* $U$.

#### Stage 2: Representational. A varying force and the integral

Gravity was constant. A spring pulls back harder the more it is stretched: $F=-kx$. To get $U$, the work must be accumulated over slices.

> **Worked Example 2: spring potential.**
>
> 1. Slice the path from $0$ to $x$ into pieces of width $\Delta s$. On each piece the force is nearly constant, so the work is about $F(s)\Delta s$. Summing and taking the limit gives $W=\int_0^x F(s)\,ds$ (the Riemann-sum idea).
> 2. $W=\int_0^x(-ks)\,ds=\left[-\tfrac{k s^2}{2}\right]_0^x=-\tfrac{kx^2}{2}$, using the evaluation theorem with antiderivative $-ks^2/2$.
> 3. $\Delta U=-W$, so $U(x)=\tfrac{k x^2}{2}$ with $U(0)=0$.
> 4. Differentiate to test it: $\frac{dU}{dx}=kx$, so $-\frac{dU}{dx}=-kx=F$. ✓

Step 4 is the Fundamental Theorem, part 1 (ch05.it04). The derivative of accumulated area is the integrand, and the minus sign comes along. In general:

$$
U(x)=-\int_{x_0}^{x}F(s)\,ds\quad\Longrightarrow\quad \frac{dU}{dx}=-F(x).
$$

Changing the reference point $x_0$ shifts $U$ by a constant. A constant has derivative $0$, so the force is unchanged. The zero of potential is a free choice.

With $k=50$ N/m:

| $x$ (m) | 0 | 0.1 | 0.2 | 0.3 |
| --- | --- | --- | --- | --- |
| $U=25x^2$ (J) | 0 | 0.25 | 1.00 | 2.25 |
| $F=-50x$ (N) | 0 | −5 | −10 | −15 |

Between $x=0.1$ and $0.2$, the average slope of $U$ is $0.75/0.1=7.5$ J/m. That matches $-F$ at the midpoint $x=0.15$, which is $+7.5$.

#### Stage 3: Abstract. The rule in the plane and in $n$ variables

Take a small step $h=(h_1,h_2)$.

1. The work done by the force over that step is about $F\cdot h$.
2. By definition, $\Delta U=-F\cdot h$.
3. The linear approximation (tangent plane) says $\Delta U\approx\nabla U\cdot h$.
4. Therefore $\nabla U\cdot h=-F\cdot h$ for *every* small step $h$.
5. Choose $h=(\varepsilon,0)$ to get $U_x=-F_x$. Choose $h=(0,\varepsilon)$ to get $U_y=-F_y$.

$$
\boxed{F=-\nabla U,\qquad F_i=-\frac{\partial U}{\partial x_i}}
$$

Geometrically, $\nabla U$ points steepest uphill with rate $|\nabla U|$ (ch07.it03). So $F$ points steepest downhill, with size $|\nabla U|$ in J/m = N.

> **Worked Example 3: two potentials in the plane.**  
> **(i)** $U=\tfrac k2(x^2+y^2)$. Freeze $y$: $U_x=kx$. Freeze $x$: $U_y=ky$. So $F=(-kx,-ky)=-k\,\mathbf r$, which points at the origin and grows with distance.  
> **(ii)** $U=mgy$. Freezing $y$ leaves no $x$ in $U$, so $U_x=0$. Also $U_y=mg$. So $F=(0,-mg)$: straight down, constant. The level curves $y=\text{const}$ are horizontal, and $F$ is perpendicular to them.

> [!question] Faded Example 1  
> A sliding bead has $U=\tfrac12kx^2+mgy$ with $k=50$ N/m, $m=2$ kg, $g=10$. Step 1 is done: $U_x=kx=50x$. Finish: (i) find $U_y$, (ii) write $F$, (iii) evaluate $F$ and $|F|$ at $(0.2,\,1)$.

> [!check]- Answer & Why  
> (i) $U_y=mg=20$. (ii) $F=(-50x,\,-20)$. (iii) At $(0.2,1)$: $F=(-10,-20)$ N, and $|F|=\sqrt{100+400}\approx22.4$ N. The $x$-part and $y$-part are independent because $U$ is a sum and each partial freezes the other variable. The height $y=1$ never entered the force: gravity's steepness is the same at every height.

The chain of reasoning, so far and next:

```mermaid
flowchart LR
  U["U(x,y): height of the energy landscape"] -->|"partial derivatives"| G["gradient: uphill arrow"]
  G -->|"flip the sign"| F["F = -grad U: downhill push"]
  F -->|"dot with velocity v"| P["power F.v"]
  G -->|"dot with velocity v"| D["dU/dt = grad U . v"]
  P -->|"opposite sign"| D
```

---

### First-Principles Mechanism & Misconceptions

#### Mechanism A: how fast does $U$ change along a trajectory?

A moving object follows a path $r(t)=(x(t),y(t))$ with velocity $v=r'(t)$. The chain rule along a path (ch08.it01) gives

$$
\frac{dU}{dt}=U_x\,x'+U_y\,y'=\nabla U\cdot v=-F\cdot v.
$$

**Why it works.** In a short time $\Delta t$ the object moves by $\Delta x\approx x'\Delta t$ and $\Delta y\approx y'\Delta t$. The linear approximation gives $\Delta U\approx U_x\Delta x+U_y\Delta y$. Divide by $\Delta t$ and let $\Delta t\to0$.

**Reading the sign.** $F\cdot v$ is the *power* the force delivers (J/s = W). If the force pushes along the motion ($F\cdot v>0$), $U$ falls. If the force pushes against the motion, $U$ rises. If $F\perp v$, $U$ is momentarily constant. Sliding along a level curve is the case $v\perp\nabla U$.

> **Worked Example 4: a thrown ball, two ways.** The ball has $m=2$ kg and $U=20y$. Its path is $x(t)=3t$, $y(t)=10t-5t^2$, so $v=(3,\,10-10t)$.
>
> **Route 1: substitute first.** $U(t)=20(10t-5t^2)=200t-100t^2$, so $\dfrac{dU}{dt}=200-200t$.
>
> **Route 2: the formula.** $\nabla U=(0,20)$, so $\nabla U\cdot v=0\cdot3+20(10-10t)=200-200t$. ✓  
> Equivalently, $F=(0,-20)$ gives $F\cdot v=-200+200t$, and $-F\cdot v=200-200t$. ✓

| $t$ (s) | 0 | 0.5 | 1 | 1.5 | 2 |
| --- | --- | --- | --- | --- | --- |
| $dU/dt$ (W) | +200 | +100 | 0 | −100 | −200 |

At $t=1$ s the ball is at its apex: $v_y=0$, so $v\perp\nabla U$ and $U$ is momentarily flat at its maximum, 100 J. Units: N·(m/s) = J/s = W. ✓

> [!question] Faded Example 2  
> Use $U=2(x^2+y^2)$ (that is $k=4$) and the path $r(t)=(t,2t)$. Step 1 is done: $\nabla U=(4x,4y)$. Finish: (i) $\nabla U$ along the path as a function of $t$, (ii) $v$, (iii) $dU/dt$ from $\nabla U\cdot v$, (iv) confirm by substituting the path into $U$ first, and say whether the force helps or opposes the motion.

> [!check]- Answer & Why  
> (i) $\nabla U=(4t,8t)$. (ii) $v=(1,2)$. (iii) $dU/dt=4t+16t=20t$. (iv) $U(t)=2(t^2+4t^2)=10t^2$, so $dU/dt=20t$. ✓ Since $dU/dt>0$, $F\cdot v=-20t<0$: the bowl's force opposes the outward motion and removes kinetic energy. The two routes agree because the chain rule is exactly the linear approximation divided by $\Delta t$.

#### Mechanism B: equilibria and stability

An object at rest stays at rest when $F=0$. Since $F=-\nabla U$, this is $\nabla U=0$: **equilibria are the critical points of $U$** (ch09.it01).

**Stability.** Let $p$ be an equilibrium and nudge by a small $h$. Linearize each component of the gradient (tangent plane applied to $U_x$ and $U_y$):

$$
U_x(p+h)\approx U_{xx}h_1+U_{xy}h_2,\qquad U_y(p+h)\approx U_{yx}h_1+U_{yy}h_2.
$$

The first-order terms are zero because $\nabla U(p)=0$. So $\nabla U(p+h)\approx Hh$ and

$$
F(p+h)\approx -H\,h,\qquad H=\begin{pmatrix}U_{xx}&U_{xy}\\U_{xy}&U_{yy}\end{pmatrix}\ \text{(the Hessian)}.
$$

In one dimension this reads $F\approx-U''(p)\,h$. If $U''>0$, the force opposes the nudge, so the equilibrium is stable. If $U''<0$, it amplifies the nudge, so it is unstable. In the plane, $D>0$ with $U_{xx}>0$ is a minimum (stable). $D>0$ with $U_{xx}<0$ is a maximum (unstable). $D<0$ is a saddle: uphill in one direction, downhill in another, so unstable. $D=0$ is inconclusive.

> **Worked Example 5: $U=\tfrac{x^4}{4}-\tfrac{x^2}{2}+y^2$.** Coefficients carry whatever units make $U$ a number of joules, and we track only the numbers.
>
> 1. **Gradient:** $U_x=x^3-x$ and $U_y=2y$.
> 2. **Force:** $F=(x-x^3,\,-2y)$.
> 3. **Equilibria:** $x^3-x=x(x-1)(x+1)=0$ gives $x\in\{0,\pm1\}$ by the zero-product property, and $2y=0$ gives $y=0$. The points are $(0,0)$, $(1,0)$, $(-1,0)$.
> 4. **Second partials:** $U_{xx}=3x^2-1$, $U_{yy}=2$, $U_{xy}=0$ (differentiate $x^3-x$ with respect to $y$).
> 5. **Discriminant:** $D=U_{xx}U_{yy}-U_{xy}^2=2(3x^2-1)$.

| Point | $U_{xx}$ | $D$ | Verdict | Nudge test |
| --- | --- | --- | --- | --- |
| $(\pm1,0)$ | $2$ | $4$ | min: **stable** | at $x=1.1$: $F_x=1.1-1.331=-0.231$, pushes back |
| $(0,0)$ | $-1$ | $-2$ | saddle: **unstable** | at $x=0.1$: $F_x=+0.099$, pushes further out; at $y=0.1$: $F_y=-0.2$, pushes back |

The valleys have $U=\tfrac14-\tfrac12=-\tfrac14$ J, and the point $(0,0)$ has $U=0$. Along $x$ alone the origin is a hilltop, but the $y^2$ term makes it a valley in the other direction, so overall it is a saddle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 230" role="img" width="100%" style="max-width:520px" font-family="sans-serif" font-size="11">  
<title>(svg_diagram) Slice y = 0 of U = x^4/4 − x^2/2: force arrows point toward the valleys at x = ±1 and away from the hilltop at x = 0</title>  
<line x1="30" y1="90" x2="450" y2="90" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.5" />  
<text x="32" y="84" fill="currentColor" opacity="0.7">U = 0</text>  
<polyline points="48,36.2 60,68.9 72,92.9 96,120.2 120,127.5 150,120.3 180,106.4 210,94.5 240,90 270,94.5 300,106.4 330,120.3 360,127.5 384,120.2 408,92.9 420,68.9 432,36.2" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round" />  
<circle cx="120" cy="127.5" r="4" fill="currentColor" />  
<circle cx="360" cy="127.5" r="4" fill="currentColor" />  
<circle cx="240" cy="90" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="120" y="148" text-anchor="middle" fill="currentColor">x = −1 (min)</text>  
<text x="360" y="148" text-anchor="middle" fill="currentColor">x = +1 (min)</text>  
<text x="240" y="74" text-anchor="middle" fill="currentColor">x = 0 (hilltop in this slice)</text>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" opacity="0.5">  
<line x1="72" y1="95" x2="72" y2="180" /><line x1="180" y1="108" x2="180" y2="180" /><line x1="300" y1="108" x2="300" y2="180" /><line x1="408" y1="95" x2="408" y2="180" />  
</g>  
<g stroke="currentColor" stroke-width="2" marker-end="url(#ah)">  
<line x1="72" y1="185" x2="126" y2="185" /><line x1="180" y1="185" x2="165" y2="185" /><line x1="300" y1="185" x2="322" y2="185" /><line x1="408" y1="185" x2="354" y2="185" />  
</g>  
<text x="240" y="212" text-anchor="middle" fill="currentColor">arrows: F = −dU/dx at x = −1.4, −0.5, 0.5, 1.4 (length ∝ force)</text>  
</svg>

> [!question] Faded Example 3  
> Classify the equilibria of $U=\tfrac{x^3}{3}-x+y^2$. Steps 1–2 are done: $U_x=x^2-1$ and $U_y=2y$. Finish: (i) find the equilibria, (ii) compute $U_{xx},U_{yy},U_{xy}$ and $D$, (iii) classify each point and say what a small nudge does.

> [!check]- Answer & Why  
> (i) $x^2-1=0$ gives $x=\pm1$, and $y=0$: points $(1,0)$ and $(-1,0)$. (ii) $U_{xx}=2x$, $U_{yy}=2$, $U_{xy}=0$, so $D=4x$. (iii) At $(1,0)$: $D=4>0$ and $U_{xx}=2>0$, a minimum, so it is stable and nudges are pushed back. At $(-1,0)$: $D=-4<0$, a saddle, so it is unstable. A nudge along $x$ rolls away, while a nudge along $y$ is pushed back. The test works because the Hessian is the Jacobian of $\nabla U$: it says how the force changes near the point.

---

#### Misconception 1: "Force points toward higher potential energy"

> [!question] Predict  
> A ball on a spring has $U=25x^2$ J. It sits at $x=+2$ m. Is $U$ larger at $x=2$ or at $x=1$? Predict whether the spring's force points toward $x=3$ or toward $x=1$.

> [!check]- Answer & Why  
> $U(2)=100$ J and $U(1)=25$ J. The force $F=-50x=-100$ N points toward $x=1$, which is lower $U$. The spring pulls back toward its relaxed position at the bottom of the bowl.

**Refute.** The gravity table in Worked Example 1 shows $U$ increasing with $y$ while $F_y=-20$ N points down. The arrows in the SVG all point toward the valleys, never toward the hilltop.

**Repair.** $\nabla U$ points uphill, and the minus sign in $F=-\nabla U$ flips it. The confusion usually comes from a *different* force: to lift the ball slowly *you* push along $+\nabla U$, which is uphill. The potential's own force is the opposite push.

#### Misconception 2: "Every force is $-\nabla U$ of some potential"

> [!question] Predict  
> Stir a cup so the water circles the center. The stirring force always pushes along the direction of motion, for example $F=(-y,x)$. After one full lap back to the start, is the net work done by this force zero or not?

> [!check]- Answer & Why  
> Not zero. At every moment the force is along the motion, so every slice of the lap adds positive work. A potential would force the net work around a closed loop to be zero, since $U$ returns to its starting value. So no potential can describe this force.

**Refute with calculation.** On the unit circle, $r(t)=(\cos t,\sin t)$ and $v=(-\sin t,\cos t)$. The force at the point is $F=(-\sin t,\cos t)$, so $F\cdot v=\sin^2t+\cos^2t=1$. Over one lap, the work is $\int_0^{2\pi}1\,dt=2\pi\neq0$. If $F=-\nabla U$ existed, then $F\cdot v=-dU/dt$, and the lap's work would be $-[U(2\pi)-U(0)]=0$ because $r(2\pi)=r(0)$. That is a contradiction.

**A quick algebraic test.** If $F=-\nabla U$, then $\partial F_x/\partial y=-U_{xy}$ and $\partial F_y/\partial x=-U_{yx}$. Mixed partials are equal when continuous, so these must match. For the swirl, $\partial F_x/\partial y=-1$ but $\partial F_y/\partial x=+1$. So no $U$ exists. This test is necessary, not a construction.

**Friction.** $F=-cv$ depends on *velocity*, but $-\nabla U$ depends only on *position*. At the same point, an object moving right and one moving left feel opposite friction, so no single $\nabla U$ can match. Also $F\cdot v=-c|v|^2\le0$ always.

**Repair: why potentials are valuable.** Let kinetic energy be $K=\tfrac12m|v|^2=\tfrac12m(v_x^2+v_y^2)$. Then $\frac{dK}{dt}=m(v_xa_x+v_ya_y)=m\,a\cdot v$. Newton's second law says $m\,a=F$, so $\frac{dK}{dt}=F\cdot v$. If the *only* force is $F=-\nabla U$, then $\frac{d(K+U)}{dt}=F\cdot v-F\cdot v=0$, so $K+U$ is constant. Friction has no potential, and it drains energy at the rate $c|v|^2$.

---

### Contrasting Cases

| Case | Force $F$ | Mixed-partial test: $\partial F_x/\partial y$ vs $\partial F_y/\partial x$ | Potential $U$ | Equilibria and stability |
| --- | --- | --- | --- | --- |
| Gravity | $(0,-mg)$ | $0=0$ ✓ | $mgy$ | None: $\nabla U=(0,mg)\neq0$ everywhere |
| Spring bowl | $(-kx,-ky)$ | $0=0$ ✓ | $\tfrac k2(x^2+y^2)$ | Origin. $H=\mathrm{diag}(k,k)$, $D=k^2>0$, $U_{xx}>0$: stable |
| Double well | $(x-x^3,-2y)$ | $0=0$ ✓ | $\tfrac{x^4}{4}-\tfrac{x^2}{2}+y^2$ | Three points: two stable, one saddle |
| **Non-example:** swirl | $(-y,x)$ | $-1\neq+1$ ✗ | none | $F=0$ at the origin, but there is no $U$ to read a Hessian from |
| **Non-example:** friction | $-cv$ | not a function of position alone | none | Not a force field on the plane |

**What varies:** the shape of the landscape and the number of equilibria. **What stays fixed in every conservative case:** $F$ is perpendicular to the level curves and points downhill, $dU/dt=-F\cdot v$ along any path, and an equilibrium is a place where $\nabla U=0$.

The swirl row shows that "equilibrium" means $F=0$. Reading it as "critical point of $U$" only works when a $U$ exists.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from $U(x(t),y(t))$, derive $dU/dt=-F\cdot v$ for $F=-\nabla U$. Then say what happens to $U$ when the object slides along a level curve, and why.

> [!check]- Answer & Why  
> The chain rule along a path gives $\frac{dU}{dt}=U_xx'+U_yy'=\nabla U\cdot v$, and $\nabla U=-F$ gives $-F\cdot v$. Along a level curve, $U$ is constant, so $dU/dt=0$. Equivalently, $\nabla U\perp$ the curve, so $\nabla U\cdot v=0$ and the force does zero work. The first-order change of $U$ is zero in directions perpendicular to $\nabla U$.

> [!question] 2. Discrimination  
> Which of these forces can be $-\nabla U$ for some potential? (a) $F=(2xy,\,x^2)$ (b) $F=(y,\,-x)$ (c) friction $F=-0.5\,v$. For each one that can, find $U$.

> [!check]- Answer & Why  
> (a) The mixed-partial test: $\partial F_x/\partial y=2x$ and $\partial F_y/\partial x=2x$, so it passes. Solve $U_x=-2xy$, giving $U=-x^2y+g(y)$. Then $U_y=-x^2+g'(y)$ must equal $-F_y=-x^2$, so $g'=0$ and $U=-x^2y$. (b) $\partial F_x/\partial y=1$ but $\partial F_y/\partial x=-1$: it fails. (c) Friction depends on velocity, not position, so it fails. Only forces that pass can have a potential, and the construction then pins it down up to an additive constant.

> [!question] 3. Novel transfer: equilibria  
> For $U=x^2+3xy+y^2$, find $F$, find all equilibria, and classify them with the Hessian. Describe the landscape along the lines $y=x$ and $y=-x$.

> [!check]- Answer & Why  
> $\nabla U=(2x+3y,\,3x+2y)$, so $F=-(2x+3y,\,3x+2y)$. Setting both to zero gives a linear system with determinant $4-9=-5\neq0$, so the only equilibrium is $(0,0)$. The second partials are $U_{xx}=2$, $U_{yy}=2$, $U_{xy}=3$, so $D=4-9=-5<0$: a saddle, which is unstable. Along $y=x$: $U=5x^2$, a valley. Along $y=-x$: $U=x^2-3x^2+x^2=-x^2$, a ridge. The cross term $3xy$ tilts the principal directions away from the axes.

> [!question] 4. Novel transfer: power along a path  
> With the same $U=x^2+3xy+y^2$, an object follows $r(t)=(t,-t)$. Find $dU/dt$ at $t=1$ using $\nabla U\cdot v$, then confirm by substituting the path into $U$. Is the force speeding it up or slowing it down?

> [!check]- Answer & Why  
> At $t=1$: $r=(1,-1)$, $\nabla U=(2-3,\,3-2)=(-1,\,1)$, and $v=(1,-1)$. So $dU/dt=\nabla U\cdot v=-1-1=-2$. Check: $U(t)=t^2-3t^2+t^2=-t^2$, so $dU/dt=-2t=-2$ at $t=1$. ✓ The force $F=(1,-1)$ is along $v$, so $F\cdot v=+2$: positive power, speeding the object up. A falling $U$ means the force is doing positive work.

> [!question] 5. Spiral link: accumulation and steepest ascent  
> A one-dimensional force is $F(x)=4-2x$ (in N, with $x$ in m). Build $U(x)=-\int_0^xF(s)\,ds$. Show with the Fundamental Theorem that $dU/dx=-F(x)$. Locate and classify the equilibrium. Then use steepest ascent (ch07.it03) to explain why the force points downhill.

> [!check]- Answer & Why  
> $U(x)=-\int_0^x(4-2s)\,ds=-(4x-x^2)=x^2-4x$. By the Fundamental Theorem, part 1, the derivative of accumulated area is the integrand, so $\frac{d}{dx}\left[-\int_0^xF\right]=-F(x)$; directly, $U'=2x-4=-(4-2x)$ ✓. The equilibrium is $F=0$ at $x=2$, and $U''=2>0$, so it is a minimum and stable. $\nabla U$ is the direction of fastest increase of $U$ with size equal to the steepest rate, and $F=-\nabla U$ is the opposite: the fastest-decrease direction. A particle at rest released anywhere rolls toward $x=2$.

---

### Retention Anchors

- **Primitives:** potential energy $U$ is a scalar landscape. Force $F$ is a vector field. Velocity is $v=r'(t)$. Power is $F\cdot v$.
- **Causal edges:** $U$'s definition ($\Delta U=-\text{work}$) $\Rightarrow$ $F=-\nabla U$, and in 1-D $U=-\int F\,dx$ with $U'=-F$ by the Fundamental Theorem. The path chain rule gives $dU/dt=\nabla U\cdot v=-F\cdot v$. $F=0\Leftrightarrow\nabla U=0$, and linearizing gives $F\approx-Hh$, so $D$ and $U_{xx}$ read stability.
- **Computations to own:** $U=\tfrac k2(x^2+y^2)\Rightarrow F=-k\,\mathbf r$. $U=mgy\Rightarrow F=(0,-mg)$. $\tfrac{x^4}{4}-\tfrac{x^2}{2}+y^2$ has stable points at $(\pm1,0)$ and a saddle at $(0,0)$.
- **Refuted misconception 1:** force does *not* point to higher $U$. $F=-\nabla U$ points steepest downhill.
- **Refuted misconception 2:** not every force has a potential. Friction and the swirl $(-y,x)$ fail, and only conservative forces satisfy $F=-\nabla U$.
- **Boundary:** if the work around any closed loop is nonzero, or the force depends on velocity, there is no $U$.
- **Bridge to ML:** the descent step $x\leftarrow x-\eta\nabla f$ moves the same way a ball rolls, along $-\nabla f$. The next unit (ch09.it06) is the capstone: derive, optimize, and check a multivariable problem unaided.
