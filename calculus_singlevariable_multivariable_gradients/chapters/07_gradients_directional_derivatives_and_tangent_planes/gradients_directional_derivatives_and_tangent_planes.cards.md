---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch07]
status: draft
---

Q: [Linear approximation / Why the two-leg argument works] Moving from $(a,b)$ to $(a+h,b+k)$ one variable at a time, the second leg's slope is $f_y(a+h,b)$. Why may we replace it with $f_y(a,b)$?

A: Continuity of $f_y$ makes the difference between them shrink to zero as $h \to 0$.

Extra: The slope error is multiplied by $k$, so it vanishes faster than the step length.

---

Q: [Differentiability / Why divide by step length] Why does differentiability require $E/r \to 0$, not merely $E \to 0$, where $E$ is the plane's error and $r=\sqrt{h^2+k^2}$?

A: $E \to 0$ only says the plane and surface meet at the point. $E/r \to 0$ says the error is negligible compared with the step, so the plane captures the first-order change.

Extra: For continuous $f$, even a wrongly tilted plane through the point has $E \to 0$.

---

Q: [Tangent plane / Existing partials vs differentiability] Let $f = xy/(x^2+y^2)$ with $f(0,0)=0$. Both partials exist at the origin. Why is there still no tangent plane there?

A: $f$ is discontinuous at the origin, so it cannot be differentiable there.

Extra: Partials test only the two axis directions, while along $y=x$ the function stays at $1/2$ away from the origin.

---

Q: [Linear approximation / Transfer] For $f(x,y)=x^2y$, use linearization at $(3,2)$ to estimate $f(3.01,\,1.98)$.

A: $18 + 12(0.01) + 9(-0.02) = 17.94$.

Extra: The estimate is local; the exact value is about $17.939$.

---

Q: [Tangent plane / Transfer] What is the tangent plane to $z=x^2+y^2$ at $(1,2)$?

A: $z = 5 + 2(x-1) + 4(y-2)$.

Extra: The slopes are evaluated at the point of tangency, so they are numbers, not $2x$ and $2y$.

---

Q: [Directional derivative / Unit direction] Why must $u$ have length $1$ in $D_u f(p)=\lim_{t\to0}[f(p+tu)-f(p)]/t$?

A: It makes $|t|$ the distance walked, so the result is change per unit distance.

Extra: With a non-unit $v$, $\nabla f\cdot v = |v|\,D_{v/|v|}f$, which mixes direction with speed.

---

Q: [Directional derivative / Transfer] If $\nabla f(p)=(3,-1)$, what is the rate of change of $f$ at $p$ toward the vector $v=(3,4)$? Assume $f$ is differentiable.

A: $(3,-1)\cdot(0.6,0.8)=1$.

Extra: Normalize first; using $v$ directly gives $5$, which is five times too large.

---

Q: [Directional derivative / Why the dot product formula holds] What property of $f$ lets two partial derivatives determine the slope in every direction?

A: Differentiability: one tangent plane approximates $f$ along every line through the point.

Extra: Continuous partials near the point are sufficient to guarantee it.

---

Q: [Directional derivative / Boundary] For $f=x^2y/(x^2+y^2)$ with $f(0,0)=0$, $\nabla f(0,0)=(0,0)$. Is the slope along $u=(1,1)/\sqrt2$ also zero?

A: No. From the limit definition it is $\sqrt2/4$.

Extra: $f$ is continuous but not differentiable at the origin, so $D_u f=\nabla f\cdot u$ does not apply.

---

Q: [Steepest ascent / Why the gradient direction wins] Why does $u=\nabla f/|\nabla f|$ maximize $D_u f$ when $\nabla f\neq0$?

A: $D_u f=|\nabla f|\cos\theta$, and $\cos\theta$ is largest at $\theta=0$.

Extra: This assumes differentiability and compares only unit-length directions.

---

Q: [Steepest ascent / Largest partial vs gradient norm] At a point, $f_x=2$ and $f_y=6$. Why can the steepest rate exceed $6$?

A: A unit step can tilt to gain from both variables, giving rate $\sqrt{2^2+6^2}\approx6.32$.

Extra: Moving only along the $y$-axis ignores the increase available from $x$.

---

Q: [Steepest ascent / Transfer] Temperature has $\nabla T(p)=(-5,12)$. In which unit direction does it cool fastest?

A: $(5/13,\,-12/13)$.

Extra: The rate in that direction is $-|\nabla T|=-13$ per unit distance.

---

Q: [Steepest ascent / Angle transfer] At what angle to a nonzero gradient is the rate of increase half the maximum?

A: $60^\circ$ on either side.

Extra: The rate scales with $\cos\theta$, not linearly with the angle.

---

Q: [Steepest ascent / Local vs global] Why can the gradient of a hill-shaped function point somewhere other than straight at its peak?

A: It uses only the first-order behavior at the current point, not the location of the peak.

Extra: For $-(x^2+3y^2)$ at $(1,1)$, the gradient leans more strongly in $y$ than the straight line to the origin.

---

Q: [Critical points / Boundary] If $f$ is differentiable and $\nabla f(p)=0$, what can you conclude about first-order change at $p$?

A: It is zero in every direction.

Extra: This alone does not decide between a minimum, a maximum, or neither.

---

Q: [Level sets / Why perpendicular] Why is $\nabla f$ perpendicular to the tangent $T$ of a smooth level curve?

A: $f$ stays constant along the curve, so its first-order change along $T$ is $\nabla f\cdot T=0$.

Extra: When $\nabla f=0$, the equation holds for every vector and picks out no normal direction.

---

Q: [Level sets / Transfer] What is the tangent line to $x^2+4y^2=8$ at $(2,1)$?

A: $x+2y=4$.

Extra: $\nabla f=(4,8)$ is the line's normal, so $4(x-2)+8(y-1)=0$.

---

Q: [Normals / Level curve vs graph] For $z=f(x,y)$, how does $\nabla f$ differ from a normal vector to the graph surface?

A: $\nabla f=(f_x,f_y)$ is normal to level curves in the input plane, while $(f_x,f_y,-1)$ is normal to the graph in 3D.

Extra: The second is the gradient of $F(x,y,z)=f(x,y)-z$.

---

Q: [Contour spacing / Transfer] Contours are drawn every $10$ m of height, and $|\nabla f|=0.5$ m per m. About how far apart are neighboring contours?

A: About $20$ m, measured along the gradient.

Extra: $d\approx\Delta c/|\nabla f|$ is first-order and loses accuracy if steepness changes quickly across the gap.

---

Q: [Level sets / Crossing boundary] Why can $x^2-y^2=0$ cross itself when contours of two different heights cannot cross?

A: The crossing belongs to a single height, while two heights at one point would give $f$ two outputs there.

Extra: The self-crossing occurs at the origin, where $\nabla f=0$.

---

Q: [Gradient / ML transfer] For a differentiable loss, why does the small update $\Delta\mathbf w=-\eta\nabla L$ lower the loss when $\nabla L\neq0$ and $\eta>0$?

A: Linearization gives $\Delta L\approx-\eta|\nabla L|^2<0$.

Extra: A large $\eta$ can leave the region where the linear approximation is reliable and raise the loss.
