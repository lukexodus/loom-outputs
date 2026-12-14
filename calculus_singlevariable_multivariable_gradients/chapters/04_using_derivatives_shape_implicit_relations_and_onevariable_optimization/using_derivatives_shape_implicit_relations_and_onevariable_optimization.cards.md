---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Critical Points] Why does $f'(c)>0$ force $f$ to be lower just left of $c$ and higher just right?
A: Near $c$, $\frac{f(c+h)-f(c)}{h}>0$, so the change in $f$ has the same sign as $h$.
Extra: This compares nearby values with $f(c)$ only; it does not compare them with each other.

---

Q: [Ch4 / Critical Points] $f(x)=\frac{x}{2}+x^2\sin(1/x)$ with $f(0)=0$ has $f'(0)>0$. Must $f$ be increasing on some interval around $0$?
A: No. $f'$ takes negative values arbitrarily close to $0$.
Extra: A derivative sign at one point is weaker than a derivative sign throughout an interval.

---

Q: [Ch4 / Critical Points] At an interior maximum where $f'(c)$ exists, why must $f'(c)=0$?
A: The left quotients are $\ge 0$ and the right quotients are $\le 0$, so their common limit must be $0$.
Extra: The argument needs points on both sides, so it does not apply at endpoints.

---

Q: [Ch4 / Critical Points] $x^3$ and $x^2$ both have $f'(0)=0$. What feature of $f'$ makes only $x^2$ have an extremum there?
A: For $x^2$, $f'$ changes sign at $0$; for $x^3$, it stays positive on both sides.
Extra: A zero derivative nominates a candidate but does not classify it.

---

Q: [Ch4 / Critical Points] Classify $x=0$ for $f(x)=x^{1/3}$.
A: It is a critical point ($f'(0)$ does not exist) but not an extremum.
Extra: $f'>0$ on both sides, so a nondifferentiable point still needs a sign check.

---

Q: [Ch4 / Sign Charts] Let $f(x)=|x|$ for $x\ne0$ and $f(0)=1$. Why does the $-\to+$ change in $f'$ fail to give a local minimum at $0$?
A: $f$ is not continuous at $0$, and its value there sits above the nearby values.
Extra: The first-derivative sign rule requires continuity at the point being classified.

---

Q: [Ch4 / Sign Charts] Which theorem turns "$f'>0$ throughout an interval" into "$f$ increases on that interval"?
A: The Mean Value Theorem.
Extra: For $a<b$, $f(b)-f(a)=f'(c)(b-a)>0$.

---

Q: [Ch4 / Sign Charts] $f(x)=1/x$ has $f'<0$ everywhere in its domain. Why is it not decreasing on the whole domain?
A: The domain has a gap at $0$; for example, $f(-1)<f(1)$.
Extra: Monotonicity conclusions apply to one unbroken interval at a time.

---

Q: [Ch4 / Curvature] In $f(a+h)\approx f(a)+f'(a)h+c_2h^2$, why must $c_2=\tfrac12 f''(a)$?
A: The quadratic's second derivative is $2c_2$, and it must match $f''(a)$.
Extra: The $\tfrac12$ cancels the factor produced by differentiating $h^2$ twice.

---

Q: [Ch4 / Quadratic Approximation] Estimate $\sqrt{4.1}$ with a quadratic approximation at $a=4$.
A: $2+\frac{0.1}{4}-\frac{(0.1)^2}{64}\approx 2.02484$
Extra: The negative second-order term reflects the concave-down shape of $\sqrt{x}$.

---

Q: [Ch4 / Second-Derivative Test] At $f'(a)=0$, why does $f''(a)>0$ make $f$ fall and then rise?
A: The slope increases through zero, so it is negative just left of $a$ and positive just right.
Extra: This links the second-derivative test back to the first-derivative sign change.

---

Q: [Ch4 / Concavity] What is the difference between what $f'>0$ and $f''>0$ say about a graph?
A: $f'>0$ means the height is rising; $f''>0$ means the slope is rising.
Extra: $e^{-x}$ is concave up while decreasing.

---

Q: [Ch4 / Second-Derivative Test] At a critical point with $f''(a)=0$, what should you check next to classify it?
A: The sign of $f'$ on both sides of $a$.
Extra: $x^3$, $x^4$ and $-x^4$ share $f'(0)=f''(0)=0$ but behave differently.

---

Q: [Ch4 / Inflection Points] Why is $x=0$ not an inflection point of $x^4$, even though $f''(0)=0$?
A: $f''=12x^2$ does not change sign at $0$.
Extra: An inflection point requires a change in concavity, not just a zero second derivative.

---

Q: [Ch4 / Curvature Transfer] Near a stable equilibrium $a$ with $U''(a)>0$, what is the effective spring stiffness of potential energy $U$?
A: $k=U''(a)$
Extra: Matching $\tfrac12U''(a)h^2$ to spring energy $\tfrac12kh^2$ holds for small displacements.

---

Q: [Ch4 / Curvature Transfer] For gradient descent on $f(x)=\tfrac{k}{2}x^2$ with $k>0$, why must the step size satisfy $0<\eta<2/k$?
A: Each step multiplies $x$ by $1-\eta k$, and convergence requires $|1-\eta k|<1$.
Extra: Sharper curvature permits smaller steps; for general losses this is a local guide.

---

Q: [Ch4 / Implicit Differentiation] When $y$ depends on $x$, why is $\frac{d}{dx}y^2=2y\,y'$ rather than $2y$?
A: The chain rule also multiplies by the rate at which $y$ changes with $x$.
Extra: $2y$ is the derivative with respect to $y$, not $x$.

---

Q: [Ch4 / Implicit Differentiation] Differentiate the term $xy$ with respect to $x$ when $y=y(x)$.
A: $y+x\,y'$
Extra: Both factors vary with $x$, so the product rule applies.

---

Q: [Ch4 / Implicit Differentiation] On $x^2+y^2=25$, why can't $y'=-x/y$ be used at $(5,0)$?
A: Solving for $y'$ required dividing by $y$, which is zero there.
Extra: The circle has a vertical tangent at that point.

---

Q: [Ch4 / Related Rates] Why must you differentiate before substituting the instantaneous value of a changing quantity?
A: Substituting first freezes the variable as a constant and erases its rate of change.
Extra: True constants, such as a fixed ladder length, can be substituted early.

---

Q: [Ch4 / Related Rates] A $5$ m ladder's base is $3$ m from the wall and sliding away at $1$ m/s. What is the rate of change of the top's height?
A: $-\tfrac34$ m/s
Extra: From $x\,x'+y\,y'=0$; the negative sign means the height is shrinking.

---

Q: [Ch4 / Optimization Modeling] "Using $100$ m of fence, enclose the largest area." Which quantity is the objective and which gives the constraint?
A: Area is the objective; the fixed fence length gives the constraint.
Extra: You optimize the objective only over choices that satisfy the constraint.

---

Q: [Ch4 / Tied Variables] In maximizing $A=xy$ under $x+y=10$, why is $dA/dx=y$ wrong?
A: It holds $y$ fixed, but the constraint makes $y'=-1$, so $dA/dx=y-x$.
Extra: Total change includes the change through every tied input.

---

Q: [Ch4 / Optimization Transfer] A rectangle against a wall uses $100$ m of fence on three sides. What dimensions maximize its area?
A: $25$ m out from the wall by $50$ m along it.
Extra: $A(x)=x(100-2x)$ on $0<x<50$, and $A'$ changes from positive to negative at $25$.

---

Q: [Ch4 / Closed Intervals] For a continuous objective on $[a,b]$, why is comparing critical points and endpoints enough to find the maximum?
A: A maximum must exist, and it can only be at an endpoint or an interior critical point.
Extra: Existence comes from the Extreme Value Theorem, which needs continuity and a closed bounded interval.

---

Q: [Ch4 / Open Domains] Does $f(x)=x+1/x$ on $x>0$ have a maximum?
A: No. It grows without bound both as $x\to0^+$ and as $x\to\infty$.
Extra: It still has a minimum at $x=1$, so inspect signs and ends separately.

---

Q: [Ch4 / Local vs Global] A continuous $f$ on an open interval has $f'<0$ before $c$ and $f'>0$ after $c$ everywhere. Why is $c$ a global minimum?
A: $f$ decreases all the way to $c$ and increases all the way after it.
Extra: A sign change only near $c$ would establish just a local minimum.

---

Q: [Ch4 / Local vs Global] At a critical point of an objective, why is $f''(c)<0$ alone insufficient to claim an absolute maximum?
A: It describes curvature only at $c$, so values far away may still be larger.
Extra: Justify a global claim with endpoint comparison, end behavior or the sign of $f'$ across the domain.
