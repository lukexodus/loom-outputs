## Steepest ascent: why the gradient points uphill

### Advance Organizer

**Where this fits.** In the last unit you built the *directional derivative*: pick a unit vector $u$ (a direction of length 1), and $D_u f = \nabla f \cdot u$ tells you how fast $f$ changes per unit of distance if you walk that way. That formula answers "how fast in *this* direction?"

**The problem this unit solves.** A hiker, a physics particle, and a machine-learning model all ask a different question: "of *all* directions, which is best?" In a plane there are infinitely many directions. You will see that the dot-product formula picks a winner without any search.

**Three terms, pre-trained.**

- **Steepest ascent direction:** the unit direction with the largest $D_u f$, meaning the biggest increase in $f$ per unit of distance.
- **First-order:** using only the straight-line (linear) approximation of $f$, ignoring curvature.
- **Local:** valid only near the point where you stand. Hold on to both words, because they set the limits of everything below.

**Our running surface.** $f(x,y) = x^2 + 3y^2$ is a bowl-shaped height surface over the plane. At the point $(1,1)$ its height is $f = 1 + 3 = 4$, and from the last unit $\nabla f = (2x,\, 6y)$, so $\nabla f(1,1) = (2, 6)$.

### Entry Prediction

> [!question] Entry Prediction  
> You stand at $(1,1)$ on the bowl $f = x^2 + 3y^2$, where $\nabla f = (2,6)$. You may take one tiny step of fixed length in any direction. Three candidates: due east $(1,0)$, due north $(0,1)$, or a direction *between* them. Which climbs fastest per unit of distance? Is the best rate exactly $6$ (the larger partial derivative), less than $6$, or more than $6$? Commit to a guess before reading on.

> [!check]- Answer & Why  
> The best direction lies **between** east and north, tilted toward north, and its rate is **more than 6**, about $6.32$. East gives only $2$ and north gives $6$, but a blend of the two does better than either. Both steps are cheap to combine because each unit of walking spent in the "north" direction pays 6 and each spent "east" pays 2. Splitting the step cleverly beats spending it all on one axis. The next section shows why.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: try directions and measure

Take a step of length $t = 0.01$ from $(1,1)$ and compute $f$ directly. The starting height is $4$.

| Step direction (unit vector) | New point | New $f$ | Change $\Delta f$ | Rate $\Delta f / 0.01$ |
| --- | --- | --- | --- | --- |
| east $(1, 0)$ | $(1.01,\ 1)$ | $4.0201$ | $+0.0201$ | $\approx 2.0$ |
| north $(0, 1)$ | $(1,\ 1.01)$ | $4.0603$ | $+0.0603$ | $\approx 6.0$ |
| $\tfrac{1}{\sqrt{10}}(1, 3)$ | $(1.00316,\ 1.00949)$ | $4.0635$ | $+0.0635$ | $\approx 6.35$ |

The third row beats both axis directions. Its rate, $6.35$, is slightly above $6$ because the tiny curvature of $f$ adds a little on top of the first-order value $6.32$, which is what the formula below predicts.

#### Stage 2 — Representational: split the budget

A unit step $u = (u_1, u_2)$ obeys $u_1^2 + u_2^2 = 1$. This is a fixed walking budget. The first-order rate is

$$
D_u f = (2,6)\cdot(u_1,u_2) = 2u_1 + 6u_2 .
$$

Each unit of eastward motion earns $2$ and each unit of northward motion earns $6$, but the budget forces a trade-off, because $u_1^2 + u_2^2 = 1$ means a step cannot be fully north and fully east at once. The table shows $\cos\theta$, where $\theta$ is the angle between $u$ and $\nabla f$. We use $|\nabla f| = \sqrt{2^2 + 6^2} = \sqrt{40} \approx 6.325$, and compute $\cos\theta$ as $D_u f / |\nabla f|$.

| Direction $u$ | $D_u f = \nabla f \cdot u$ | $\cos\theta = D_u f/\sqrt{40}$ | Angle $\theta$ |
| --- | --- | --- | --- |
| $(1,0)$ | $2$ | $0.316$ | $\approx 71.6^\circ$ |
| $\tfrac{1}{\sqrt2}(1,1)$ | $5.657$ | $0.894$ | $\approx 26.6^\circ$ |
| $(0,1)$ | $6$ | $0.949$ | $\approx 18.4^\circ$ |
| $\tfrac{1}{\sqrt{10}}(1,3)$ | $6.325$ | $1$ | $0^\circ$ |
| $\tfrac{1}{\sqrt{10}}(3,-1)$ | $0$ | $0$ | $90^\circ$ |
| $\tfrac{1}{\sqrt{10}}(-1,-3)$ | $-6.325$ | $-1$ | $180^\circ$ |

Look at the pattern: the rate is always $\sqrt{40}$ times a number between $-1$ and $1$. That number is a cosine.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 260" width="320" role="img">  
<title>(svg_diagram) Gradient and unit directions at one point</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<line x1="60" y1="200" x2="107" y2="58" marker-end="url(#ah)" />  
<line x1="60" y1="200" x2="131" y2="129" marker-end="url(#ah)" stroke-dasharray="5,3" />  
<line x1="60" y1="200" x2="155" y2="232" marker-end="url(#ah)" stroke-dasharray="2,3" />  
<path d="M80,194 L86,175 L68,170" stroke-width="1" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="112" y="56">∇f = (2, 6): rate |∇f| ≈ 6.32</text>  
<text x="136" y="127">u = (1,1)/√2: rate 5.66</text>  
<text x="160" y="236">u ⊥ ∇f: rate 0</text>  
<text x="20" y="218">point (1,1)</text>  
</g>  
</svg>

#### Stage 3 — Abstract: the invariant rule

You already know two facts: $D_u f = \nabla f \cdot u$, and for any two vectors $a\cdot b = |a||b|\cos\theta$. Combine them:

$$
D_u f = |\nabla f|\,|u|\cos\theta = |\nabla f|\cos\theta \qquad (|u| = 1).
$$

The gradient's length $|\nabla f|$ is fixed once you pick the point. Only $\cos\theta$ depends on your choice of direction.

### First-Principles Mechanism & Misconceptions

#### The causal chain

1. $D_u f = |\nabla f|\cos\theta$, and $|\nabla f|$ is fixed at the point.
2. So the rate is controlled entirely by $\cos\theta$, which always lies between $-1$ and $1$.
3. $\cos\theta = 1$ only at $\theta = 0$, when $u$ points along $\nabla f$. This gives the **steepest ascent** direction

   $$
   u_{\text{up}} = \frac{\nabla f}{|\nabla f|}, \qquad \text{rate } = |\nabla f|.
   $$
4. $\cos\theta = -1$ at $\theta = 180^\circ$, so **steepest descent** is $-\nabla f/|\nabla f|$ with rate $-|\nabla f|$.
5. $\cos\theta = 0$ at $\theta = 90^\circ$. A step perpendicular to $\nabla f$ gives $D_u f = 0$: **no first-order change** in $f$.

#### Worked example (every step justified)

**Problem.** For $f = x^2 + 3y^2$ at $(1,1)$, find the steepest-ascent direction and rate, and a zero-change direction.

1. *Compute the gradient.* $f_x = 2x$ and $f_y = 6y$ (freeze the other variable). At $(1,1)$: $\nabla f = (2,6)$.
2. *Find its length.* By the Pythagorean theorem, $|\nabla f| = \sqrt{4 + 36} = \sqrt{40} = 2\sqrt{10} \approx 6.32$. This is the best rate.
3. *Normalize to a unit vector.* Divide by the length: $u_{\text{up}} = \dfrac{(2,6)}{2\sqrt{10}} = \dfrac{(1,3)}{\sqrt{10}} \approx (0.316,\ 0.949)$.
4. *Check by direct dot product.* $D_{u}f = \dfrac{(2,6)\cdot(1,3)}{\sqrt{10}} = \dfrac{20}{\sqrt{10}} = 2\sqrt{10}$ ✓, matching step 2.
5. *Find a zero-change direction.* We need $(2,6)\cdot(a,b) = 0$, so $2a + 6b = 0$ and $a = -3b$. Choose $(3,-1)$, then normalize: $u_0 = \dfrac{(3,-1)}{\sqrt{10}}$. Check: $\dfrac{6 - 6}{\sqrt{10}} = 0$ ✓.
6. *Test against the real function.* The table above shows a step of $0.01$ along $u_0$ changes $f$ by only about $0.0001$ (versus $0.0635$ along $u_{\text{up}}$). That leftover is the curvature the first-order model ignores, and it shrinks faster than the step length.

#### Faded example (you finish it)

> [!question] Faded Example 1  
> Let $f = 3x^2 + y^2$ at $(1,2)$. Here $\nabla f = (6x,\ 2y)$ evaluates to $(6, 4)$. Finish the job: (a) the steepest-ascent rate $|\nabla f|$, (b) the steepest-ascent unit direction, (c) a unit direction with zero first-order change.

> [!check]- Answer & Why  
> (a) $|\nabla f| = \sqrt{36 + 16} = \sqrt{52} = 2\sqrt{13} \approx 7.21$, which is more than the larger partial, $6$, because the two partials combine by the Pythagorean theorem. (b) $\dfrac{(6,4)}{2\sqrt{13}} = \dfrac{(3,2)}{\sqrt{13}}$. (c) Solve $6a + 4b = 0$, so $a = -\tfrac{2}{3}b$. Take $(2,-3)$ and normalize it to $\dfrac{(2,-3)}{\sqrt{13}}$. Check: $\dfrac{12 - 12}{\sqrt{13}} = 0$ ✓.

#### Misconception refutations (Predict → Refute → Repair)

**Misconception 1: "The steepest rate equals the larger partial derivative."**

*Predict:* at $(1,1)$ this claim says the best rate is $6$.  
*Refute:* the table has a direction with rate $6.325 > 6$.  
*Repair:* the partials are the rates along the two axes only. The best rate is $\sqrt{f_x^2 + f_y^2}$. It equals the larger partial only when the other partial is $0$.

**Misconception 2: "The gradient points toward the global maximum."**

*Predict:* take $h(x,y) = -(x^2 + 3y^2)$, a hill whose single peak is at the origin. At $(1,1)$ the claim says $\nabla h$ aims at the origin, direction $-(1,1)/\sqrt2$.  
*Refute:* $\nabla h = (-2x, -6y) = (-2,-6)$, so the gradient direction is $-(1,3)/\sqrt{10}$. Aiming straight at the peak gives rate $\dfrac{(-2,-6)\cdot(-1,-1)}{\sqrt2} = \dfrac{8}{\sqrt2} \approx 5.66$, which is less than $|\nabla h| = 6.32$.  
*Repair:* the gradient points to the best *local* improvement. The hill is steeper in $y$, so the gradient leans that way. A one-variable picture shows the same thing: on a two-humped curve, $f'>0$ points toward the *nearest* hump, even when a taller one lies on the other side.

#### Boundary conditions

- **First-order and local.** The rate $|\nabla f|$ is exact only in the limit of vanishing step length. After a real step the gradient itself changes.
- **When $\nabla f = (0,0)$:** every direction gives $D_u f = 0$, so there is no preferred direction. The angle $\theta$ is undefined because $\nabla f$ has no direction.

### Contrasting Cases

|  | Case A | Case B | Case C | Non-example |
| --- | --- | --- | --- | --- |
| Function | $x^2 + 3y^2$ | $-(x^2 + 3y^2)$ | $2x + 6y$ (a tilted flat plane) | $x^3 + y^3$ |
| Point | $(1,1)$ | $(1,1)$ | anywhere | $(0,0)$ |
| $\nabla f$ | $(2,6)$ | $(-2,-6)$ | $(2,6)$ always | $(3x^2, 3y^2) = (0,0)$ |
| Steepest ascent | $(1,3)/\sqrt{10}$, rate $6.32$ | $-(1,3)/\sqrt{10}$, rate $6.32$ | $(1,3)/\sqrt{10}$, rate $6.32$ | **undefined** |
| Global maximum exists? | no (bowl opens upward) | yes, at origin, but the gradient does not aim at it | no | none |

**What to notice.** Cases A and B have the same rate with opposite directions: negating $f$ flips $\nabla f$. Case C shows the rule needs no bowl at all, since a plane has the same best direction everywhere and no maximum. In the non-example, the rule "divide by $|\nabla f|$" breaks because $|\nabla f| = 0$. Moving $0.1$ along $(1,1)$ gives $f = 0.002$ and moving $0.1$ the other way gives $-0.002$. Those two changes have opposite signs even though the first-order rate is $0$.

### Bridge: Why Physics and Machine Learning care

You already have $f(p + h) \approx f(p) + \nabla f \cdot h$ from the tangent-plane unit. For a step $h$ of fixed small length $\varepsilon$, the change is $\Delta f \approx \nabla f\cdot h = \varepsilon\,|\nabla f|\cos\theta$. It is most negative when $h = -\varepsilon\,\nabla f/|\nabla f|$, giving $\Delta f \approx -\varepsilon|\nabla f|$.

For our bowl at $(1,1)$ with $\varepsilon = 0.01$ this predicts $-0.0632$, and direct calculation gives $-0.0630$. **"Move along $-\nabla f$ to lower a quantity fastest"** is the one-line idea behind training a model by reducing its error, and the same sign-flipped gradient appears when physics writes forces from a potential energy. Both applications build on exactly this formula, and later units will develop them properly.

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> Starting only from $D_u f = \nabla f\cdot u$ and $a\cdot b = |a||b|\cos\theta$, show that the largest possible rate at a point is $|\nabla f|$, name the direction that achieves it, and say which direction gives zero first-order change.

> [!check]- Answer & Why  
> Substituting the angle formula and $|u|=1$ gives $D_u f = |\nabla f|\cos\theta$. Cosine is at most $1$, reached only at $\theta = 0$, so the maximum rate is $|\nabla f|$ in the direction $\nabla f/|\nabla f|$. Zero change needs $\cos\theta = 0$, i.e. $u \perp \nabla f$. The key is that only $\theta$ is under your control, since $|\nabla f|$ is fixed at the point.

> [!question] Discrimination  
> For $f = x^2 + y^2$ at $(3,4)$, Student A says "the steepest rate is $8$, the larger partial." Student B says "it is $10$." Who is right, and what is the steepest direction?

> [!check]- Answer & Why  
> $\nabla f = (6,8)$, so $|\nabla f| = \sqrt{36 + 64} = 10$. Student B is right. Student A confused the larger partial ($8$) with the combined rate. The direction is $(6,8)/10 = (3,5)^{\,}/\ldots$ simplified: $(0.6, 0.8)$. A step in that direction earns $0.6\cdot 6 + 0.8\cdot 8 = 10$ per unit step.

> [!question] Novel Transfer  
> Let $f(x,y) = xy$ at $(2,1)$. Find (a) the steepest-ascent unit direction and rate, (b) the steepest-descent rate, (c) a unit direction with zero first-order change, and (d) the predicted change in $f$ after a step of length $0.01$ along the ascent direction.

> [!check]- Answer & Why  
> $\nabla f = (f_x, f_y) = (y, x) = (1, 2)$. (a) $|\nabla f| = \sqrt5 \approx 2.236$, direction $(1,2)/\sqrt5$. (b) $-\sqrt5$. (c) Solve $a + 2b = 0$, giving $(2,-1)/\sqrt5$ (or its negative). (d) $\Delta f \approx 0.01\cdot\sqrt5 \approx 0.0224$. The reasoning is the same chain as before: gradient, length, normalize, check by dot product.

> [!question] Spiral Link (ch04.it01)  
> In one variable, $f(x) = x^3$ has $f'(0) = 0$ but no extremum at $0$. For $g(x,y) = x^3 + y^3$ at the origin, what does $\nabla g = (0,0)$ tell you about $D_u g$? Does it prove $(0,0)$ is a minimum or maximum?

> [!check]- Answer & Why  
> $D_u g = \nabla g\cdot u = 0$ for **every** $u$: the first-order change vanishes in all directions, the two-variable echo of "slope is zero." It does **not** prove an extremum. Along $(t,t)$, $g = 2t^3$ takes both signs, so the origin is neither a min nor a max, just like $x^3$ in one variable. A zero gradient only says the straight-line model has nothing to offer; deciding the shape needs more information than first-order data.

### Retention Anchors

**Lean primitives**

- $D_u f = |\nabla f|\cos\theta$, where $\theta$ is the angle between $u$ and $\nabla f$.
- Steepest ascent: $u = \nabla f/|\nabla f|$, rate $|\nabla f|$. Steepest descent: $-\nabla f/|\nabla f|$, rate $-|\nabla f|$.
- Rate $= \sqrt{f_x^2 + f_y^2}$ (Pythagorean combination of the partials).
- Perpendicular to $\nabla f$ means $D_u f = 0$, no first-order change.

**Causal edges**

- Fixed $|\nabla f|$ plus bounded $\cos\theta$ means only direction matters, and one angle wins.
- A unit-length budget splits between axes, so tilting toward the larger partial beats using one axis alone.
- $\nabla f = 0$ means $D_u f = 0$ for every $u$, so there is no preferred direction. It does not tell you whether the point is a min, max, or neither.

**Refuted misconceptions**

- ✗ "Steepest rate = larger partial." The rate is $\sqrt{f_x^2 + f_y^2}$ ($6.32 > 6$ at $(1,1)$ for $x^2 + 3y^2$).
- ✗ "The gradient points at the global maximum." It points to the best *local* first-order improvement, and for $-(x^2+3y^2)$ it leans away from the peak.

**Boundary.** "Steepest" is local and first-order, valid only for tiny steps.
