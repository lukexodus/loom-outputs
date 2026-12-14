---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch09]
status: draft
---

Q: [Ch09 / Critical points] Why must $\nabla f=\mathbf 0$ at an interior local extremum of a differentiable $f(x,y)$?
A: An extremum is an extremum along every line through the point, so every directional slope there is zero. The only vector orthogonal to all directions is $\mathbf 0$.
Extra: Each line gives a 1-D extremum, where the derivative must vanish, and $D_{\mathbf u}f=\nabla f\cdot\mathbf u=0$ for all $\mathbf u$ forces $\nabla f=\mathbf 0$.

---

Q: [Ch09 / Hessian test] At a critical point, why does the bending term $\tfrac12\mathbf h^{T}H\mathbf h$ decide whether nearby heights go up or down?
A: Because $\nabla f=\mathbf 0$ deletes the linear (tilt) term, so $f(p+\mathbf h)-f(p)\approx\tfrac12\mathbf h^{T}H\mathbf h$ is the leading change.
Extra: Flat first, bending second: the sign of that quadratic form across all directions $\mathbf h$ is the classification.

---

Q: [Ch09 / Hessian test] Completing the square on the quadratic form gives $f_{xx}\big(h+\tfrac{f_{xy}}{f_{xx}}k\big)^2+\tfrac{D}{f_{xx}}k^2$. Which two signs decide the classification?
A: The signs of $f_{xx}$ and $D/f_{xx}$ (equivalently $f_{xx}$ and $D$). Both squared terms carry the same sign as $f_{xx}$ exactly when $D>0$. If $D<0$, the two terms have opposite signs.
Extra: Same sign on both terms gives a bowl (min) or a dome (max). Opposite signs give a saddle.

---

Q: [Ch09 / Hessian test] Given $D>0$ at a critical point, how do you tell a minimum from a maximum?
A: Check the sign of $f_{xx}$: $f_{xx}>0$ is a local minimum and $f_{xx}<0$ is a local maximum.
Extra: $D>0$ only says both directions bend the same way, and $f_{xx}$ says which way.

---

Q: [Ch09 / Hessian test] What does $D<0$ say about the shape at a critical point, and why is the sign of $f_{xx}$ then irrelevant?
A: It is a saddle: the function rises in some directions and falls in others. The two completed-square terms already have opposite signs, so the sign of $f_{xx}$ cannot change that.
Extra: $D<0$ means the Hessian has one positive and one negative eigenvalue.

---

Q: [Ch09 / Boundary: D = 0] Contrast $f=x^4+y^4$ and $f=x^4-y^4$ at the origin. What does this show about $D=0$?
A: Both have $\nabla f=\mathbf 0$ and $D=0$ at the origin, but the first is a minimum and the second is a saddle. So $D=0$ is inconclusive.
Extra: With no usable quadratic term, higher-order terms decide, so study the function's values directly.

---

Q: [Ch09 / Boundary: where else extrema hide] Name two places the $\nabla f=\mathbf 0$ plus Hessian method cannot see an extremum.
A: Points on the edge of the domain, and points where $f$ is not differentiable or the second partials are not continuous.
Extra: The test is local and assumes an interior point. $f=|x|+|y|$ has a minimum at the origin with no gradient there.

---

Q: [Ch09 / Lagrange] On a constraint path $\mathbf r(t)$ with objective $h(t)=f(\mathbf r(t))$, why does an optimum force $\nabla f\perp\mathbf T$?
A: At an optimum on the curve $h'(0)=0$, and the chain rule gives $h'(t)=\nabla f\cdot\mathbf r'(t)$. So $\nabla f\cdot\mathbf T=0$ at that point.
Extra: This reduces a constrained problem to a 1-D critical-point condition along the curve.

---

Q: [Ch09 / Lagrange] Why is $\nabla g$ also perpendicular to the constraint curve's tangent $\mathbf T$?
A: $g$ is constant on the curve, so $\tfrac{d}{dt}g(\mathbf r(t))=\nabla g\cdot\mathbf r'(t)=0$.
Extra: It is the same chain-rule move as for $f$, applied to a quantity that does not change.

---

Q: [Ch09 / Lagrange] In the plane, how do "$\nabla f\perp\mathbf T$" and "$\nabla g\perp\mathbf T$" combine into $\nabla f=\lambda\nabla g$, and what hidden assumption does this use?
A: Two vectors perpendicular to the same nonzero vector in the plane must be parallel, so $\nabla f=\lambda\nabla g$. This needs $\nabla g\neq\mathbf 0$ so that $\lambda$ exists.
Extra: If $\nabla g=\mathbf 0$ the parallel argument breaks, and that is the cusp failure mode.

---

Q: [Ch09 / Lagrange] What is the geometric picture of $\nabla f=\lambda\nabla g$?
A: At the candidate, a level curve of $f$ is tangent to the constraint curve.
Extra: Parallel gradients mean parallel normals, so the curves share a tangent line instead of crossing.

---

Q: [Ch09 / Lagrange] What does $\lambda=\dfrac{df_{\text{opt}}}{dc}$ mean in practice?
A: It is the price, in units of $f$, of loosening the constraint $g=c$ by one unit of $c$.
Extra: The multiplier is a sensitivity of the optimal value, not just a solving device.

---

Q: [Ch09 / Lagrange boundary] For the constraint $y^2=x^3$ (written $g=y^2-x^3=0$), why can Lagrange's method miss the point $(0,0)$?
A: There $\nabla g=(-3x^2,\,2y)=\mathbf 0$, so $\nabla f=\lambda\nabla g$ would force $\nabla f=\mathbf 0$ and generally has no solution. An optimum at the cusp is never produced by the system.
Extra: Check points where $\nabla g=\mathbf 0$, and curve endpoints, separately.

---

Q: [Ch09 / Lagrange vs unconstrained] Contrast the Lagrange condition with the unconstrained condition. Must $\nabla f=\mathbf 0$ at a constrained optimum?
A: No. Only the component of $\nabla f$ along the curve must vanish. The component normal to the curve can be nonzero, and it equals $\lambda\nabla g$.
Extra: The constraint absorbs the normal component of the "push".

---

Q: [Ch09 / Lagrange boundary] Why is a solution of $\nabla f=\lambda\nabla g,\ g=c$ only a candidate, and what do you do with the candidates?
A: The condition is only first-order, so a candidate can be a max, a min, or neither. Compare $f$ at all candidates, plus endpoints and $\nabla g=\mathbf 0$ points, or use a second-derivative check.
Extra: The inflection example $y=x^3$ shows zero slope without an extremum. If no max or min exists, the system may still return a candidate.

---

Q: [Ch09 / Lagrange] How can you cross-check a Lagrange answer independently?
A: Substitute the constraint into $f$ to get a 1-D function $h$, then solve $h'=0$ and test with $h''$.
Extra: It works when the constraint can be solved for one variable, and agreement between the two routes gives real confidence.

---

Q: [Ch09 / Transfer to physics] A bead slides frictionlessly on a wire $g(x,y)=c$. Why does the wire's force do no work, in terms of $\nabla g$?
A: The constraint force points along $\nabla g$, normal to the wire, while the velocity is tangent. So $\mathbf F_c\cdot\mathbf v=0$.
Extra: This is the "$\nabla$ is perpendicular to allowed motion" idea reused; friction breaks it because it has a tangent component.

---

Q: [Ch09 / Gradient descent] On $f=\tfrac12(ax^2+by^2)$, why does one step multiply each coordinate by $1-\eta a$ and $1-\eta b$?
A: $\nabla f=(ax,by)$, so $x_{\text{new}}=x-\eta ax=(1-\eta a)x$, and likewise for $y$.
Extra: With no $xy$ term the coordinates decouple, so each follows its own geometric sequence.

---

Q: [Ch09 / Gradient descent] Why is $0<\eta<2/\max(a,b)$ exactly the condition to converge from every start on $\tfrac12(ax^2+by^2)$?
A: A coordinate converges iff its multiplier satisfies $|1-\eta a|<1$, which is $0<\eta a<2$. Every coordinate needs this, so the largest curvature sets the limit.
Extra: This exact rule needs $a,b>0$ and no cross term, and it is only a local guide for general smooth functions.

---

Q: [Ch09 / Gradient descent] Contrast $\eta\times\text{curvature}>1$ with $\eta\times\text{curvature}>2$. What does the iterate do in each case?
A: Above 1 the multiplier $1-\eta\kappa$ is negative, so the coordinate overshoots to the other side of the minimum. Above 2 the multiplier has magnitude greater than 1, so each overshoot is larger and the coordinate diverges.
Extra: Between 1 and 2 it oscillates but still shrinks.

---

Q: [Ch09 / Gradient descent] The tangent plane says "$-\nabla f$ is downhill". Why can a long step still increase $f$?
A: The tangent plane ignores curvature. Over a long step the bending term can dominate, so the step jumps past the bottom and lands higher up the opposite wall.
Extra: The descent guarantee holds for small enough $\eta$, and curvature sets how small.

---

Q: [Ch09 / Gradient descent] With $a=100$ and $b=1$, what is the best you can do on the slow coordinate while still converging, and why?
A: Stability needs $\eta<2/100=0.02$, so the $y$ multiplier is $1-\eta b>0.98$. It shrinks by at most about 2% per step.
Extra: The steepest direction limits $\eta$ and the flat direction crawls. This is ill-conditioning.

---

Q: [Ch09 / Gradient descent boundary] Why can starting at $y_0=0$ converge even with $\eta$ outside the safe range for $b$?
A: With $y_0=0$ the gradient's $y$-component is $0$ and stays $0$. The multiplier $1-\eta b$ then acts on zero, so it cannot cause divergence.
Extra: Special starts can mask a bad $\eta$, so a safe range must hold for every start, not one lucky one.

---

Q: [Ch09 / Gradient descent boundary] If gradient descent settles down on a surface with several dips or saddles, what has been shown about the global minimum?
A: Nothing. It has only found a point where the gradient is near zero, which may be a local minimum or a saddle.
Extra: Settling down is a local statement, and the Hessian test and global comparison remain separate steps.

---

Q: [Ch09 / Backprop] State the one rule behind every backward step in backpropagation.
A: Sensitivity at a parent equals the sum over its children of (sensitivity at the child) × (local derivative of the child with respect to the parent).
Extra: Start from $\partial L/\partial L=1$ and move backward node by node. This is the Jacobian chain rule applied locally.

---

Q: [Ch09 / Backprop] A node feeds two later nodes. Why must you add the two contributions rather than pick one or multiply?
A: Changing that node changes the loss through both routes, and first-order effects of independent routes add. The multivariable chain rule is the sum over paths.
Extra: Multiply along a path, add across paths. A node with only one path gets no addition.

---

Q: [Ch09 / Backprop] For $z=wx+b$, why is $\partial z/\partial w=x$ and not $w$?
A: The local derivative with respect to a factor is the other factor, because $w$ is the variable being nudged and $x$ is its coefficient.
Extra: The common trap writes $w$ here. It treats the weight as if it were the input.

---

Q: [Ch09 / Backprop] Why must local derivatives be evaluated at the stored forward values, and what does that mean for $\sigma$?
A: Each local derivative describes sensitivity at the actual point the forward pass visited. For $a=\sigma(z)$, use $\sigma'(z)=a(1-a)$ computed from the stored $a$, never $\sigma'(x)$ at the raw input.
Extra: If a parameter changes, the stored values are stale and the forward pass must be rerun.

---

Q: [Ch09 / Backprop] Since $0<\sigma'\le\tfrac14$, what happens to the $\sigma'$ factors in the gradient through a deep chain of sigmoid nodes?
A: Each sigmoid node contributes a factor of at most $\tfrac14$, so across $n$ such nodes these factors alone shrink the gradient by at least $4^{-n}$. This is the vanishing-gradient pressure.
Extra: The maximum $\tfrac14$ occurs at $z=0$. Weight factors also enter the product, but they do not remove the $\sigma'$ bound.

---

Q: [Ch09 / Backprop boundary] A parameter's gradient is tiny at a saturated sigmoid. Why is that not evidence you are near a minimum?
A: Saturation makes $\sigma'(z)\approx0$ even when the loss is large, so the gradient vanishes because the node is flat, not because the loss has bottomed out.
Extra: Also, ReLU's "derivative" at exactly $0$ is undefined and needs a convention.

---

Q: [Ch09 / Physics bridge] Why does force point toward lower $U$, as $\mathbf F=-\nabla U$, and not toward higher $U$?
A: Potential energy is defined by $\Delta U=-\text{work}$, so the force does positive work as $U$ drops. $\nabla U$ points uphill, so $-\nabla U$ is steepest downhill.
Extra: In 1-D the same statement is $U'=-F$, which follows from $U=-\int F\,dx$ and the Fundamental Theorem.

---

Q: [Ch09 / Physics bridge boundary] Why does the swirl force $\mathbf F=(-y,x)$ have no potential $U$ with $\mathbf F=-\nabla U$?
A: Its work around a closed loop is nonzero (around a circle of radius $r$ it is $2\pi r^2$). A potential requires zero work around every closed loop.
Extra: Only conservative forces have a $U$. Friction, or any force that depends on velocity, also fails.

---

Q: [Ch09 / Physics bridge] How does the path chain rule turn $U(\mathbf r(t))$ into a power statement?
A: $\dfrac{dU}{dt}=\nabla U\cdot\mathbf v=-\mathbf F\cdot\mathbf v$. So $U$ falls at the rate the force delivers power, $\mathbf F\cdot\mathbf v$.
Extra: It is the same chain rule as in backprop and as in Lagrange's $h'=\nabla f\cdot\mathbf r'$.

---

Q: [Ch09 / Physics bridge] Why do equilibria of a potential correspond to critical points of $U$, and how is stability read from the Hessian?
A: $\mathbf F=\mathbf 0\iff\nabla U=\mathbf 0$. Near the point, linearizing gives $\mathbf F\approx-H\mathbf h$, so a minimum ($D>0$, $U_{xx}>0$) pushes back toward the point and is stable, while a saddle is unstable.
Extra: For $U=\tfrac{x^4}{4}-\tfrac{x^2}{2}+y^2$, the points $(\pm1,0)$ are stable and $(0,0)$ is a saddle.

---

Q: [Ch09 / Bridge to ML] How is the descent update $\mathbf x\leftarrow\mathbf x-\eta\nabla f$ related to a ball rolling on the landscape $f$?
A: Both move along $-\nabla f$: the ball feels $\mathbf F=-\nabla U$ and the update steps in the same downhill direction.
Extra: One chain-rule idea underlies physics and machine learning. The difference is that $\eta$ is a chosen step size, not a physical time step.

---

Q: [Ch09 / Capstone check] Why does a central-difference check at a generic point shrink its error about ×100 when $h$ shrinks ×10, while a forward difference shrinks only ×10?
A: Central difference equals $f'(x)+\tfrac16f'''(x)h^2+\cdots$, so its error scales as $h^2$. Forward difference carries an extra $\tfrac12f''h$ term, so its error scales as $h$.
Extra: The $h^2$ rate is the diagnostic signature of a correct gradient, since a wrong derivative shows a stuck, non-shrinking error.

---

Q: [Ch09 / Capstone check] Why is "shrink $h$ as small as possible" a mistake in a numerical gradient check?
A: Truncation error falls with $h$, but round-off error grows as $h$ gets tiny because $f(x+h)-f(x-h)$ cancels. The best $h$ balances the two, about $10^{-5}$ in double precision for typical smooth functions *[Inference]*.
Extra: Past the optimum the error rises again, so an error that stops shrinking does not necessarily mean a wrong gradient.

---

Q: [Ch09 / Capstone check] Why does passing a gradient check at $(1,1)$, or at a point with a variable equal to $0$ or $1$, prove little?
A: Special values can make wrong terms vanish or coincide, for example $x\cdot1=x$ or $x^0=1$, so a dropped factor goes unnoticed.
Extra: Use a generic point with unequal, non-round coordinates. Also avoid kinks such as $|x|$ at $0$, where a numerical check is unreliable.
