---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Path chain rule] Why does $\frac{d}{dt}f(r(t))$ take the form of a **dot product**?
A: Linearize both stages, $\Delta f\approx\nabla f\cdot\Delta r$ and $\Delta r\approx r'\Delta t$, then divide by $\Delta t$ and take the limit to get $\nabla f(r(t))\cdot r'(t)$.
Extra: Differentiability of $f$ and $r$ makes the discarded error vanish faster than $\Delta t$.

---

Q: [Ch8 / Total vs partial] A moving sensor reads a temperature field $T(x,y,t)$. What is the rate of change of its reading?
A: $\dfrac{dT}{dt}=T_x\,x'+T_y\,y'+T_t$
Extra: $T_t$ alone is the rate seen by a stationary sensor; the other two terms come from moving through the field.

---

Q: [Ch8 / Speed vs direction] Two particles pass through the same point in the same direction, one twice as fast. How do their values of $df/dt$ compare there?
A: The faster particle's $df/dt$ is twice as large.
Extra: $df/dt=|r'|\,D_uf$; the directional slope $D_uf$ depends on the point and direction, not the speed.

---

Q: [Ch8 / Level curves] If $df/dt=0$ at one instant, must the particle be travelling along a level curve?
A: No. It only means $\nabla f\cdot r'=0$ at that instant.
Extra: With $f=y$ and $r=(t,t^2)$, $df/dt=0$ at $t=0$, yet the path immediately leaves the level line $y=0$.

---

Q: [Ch8 / Path rule boundary] Let $f=\dfrac{x^2y}{x^2+y^2}$ with $f(0,0)=0$, and $r(t)=(t,t)$. Why does $\nabla f\cdot r'$ give the wrong rate at $t=0$?
A: $f$ is not differentiable at the origin: $\nabla f=(0,0)$ predicts $0$, but $f(r(t))=t/2$ has rate $1/2$.
Extra: Existence of both partials, even with continuity of $f$, does not guarantee the chain rule.

---

Q: [Ch8 / Jacobian layout] Why must row $i$ of the Jacobian be $\nabla F_i$?
A: Entry $i$ of $J\mathbf h$ must equal $\Delta F_i\approx\nabla F_i\cdot\mathbf h$.
Extra: Transposing pairs partial derivatives with the wrong input steps, or breaks the shapes when $m\ne n$.

---

Q: [Ch8 / Rows vs columns] To find how **all outputs** respond to nudging only input $x_j$, do you read a row or a column of $J$?
A: Column $j$, which is $\partial F/\partial x_j$.
Extra: A row answers the other question: how one output responds to all inputs.

---

Q: [Ch8 / Local linear model] For $F(x,y)=(x^2y,\;x+y)$, use the Jacobian at $(1,2)$ to estimate $F(1.1,\,1.9)$.
A: $(2,3)+\begin{pmatrix}4&1\quad 1&1\end{pmatrix}\begin{pmatrix}0.1\quad -0.1\end{pmatrix}=(2.3,\;3.0)$
Extra: The true value is $(2.299,\;3.0)$; only the nonlinear component carries first-order approximation error.

---

Q: [Ch8 / Linear maps] For $F(\mathbf x)=W\mathbf x+\mathbf b$, how does the Jacobian vary from point to point?
A: It does not vary: $J=W$ everywhere.
Extra: There is no curvature, so the linear model is exact for any step size.

---

Q: [Ch8 / Determinant sign] The map $F(x,y)=(y,x)$ has $\det J=-1$. By what factor does it scale area?
A: $1$, because area scales by $|\det J|$.
Extra: The negative sign records an orientation flip, not negative area.

---

Q: [Ch8 / Polar area] Why does a small polar cell have area approximately $r\,\Delta r\,\Delta\theta$ rather than $\Delta r\,\Delta\theta$?
A: The Jacobian columns are perpendicular with lengths $1$ and $r$, so the angular side has length about $r\,\Delta\theta$.
Extra: The same angle step sweeps a longer arc farther from the origin.

---

Q: [Ch8 / Local vs global area] Why can't one value of $|\det J|$ times the input area give the image area of a large region under a nonlinear map?
A: The scale factor generally varies across the region, so you must sum $|\det J|\,\Delta A$ over small cells and take the limit.
Extra: The result counts overlaps repeatedly if the map is not one-to-one.

---

Q: [Ch8 / Singular Jacobian] Does $\det J=0$ at a point prove that a map is not one-to-one near that point?
A: No. $(u,v)\mapsto(u^3,v)$ has $\det J=0$ at $u=0$ but is one-to-one.
Extra: Zero determinant says the **linear model** collapses a direction; higher-order terms can still separate points.

---

Q: [Ch8 / Jacobian chain rule] Why does composing two differentiable maps **multiply** their Jacobians?
A: The inner linear map sends $\mathbf h$ to $J_H\mathbf h$, and the outer one then applies $J_G$ to that step, giving $J_GJ_H\mathbf h$.
Extra: Composition of linear maps is matrix multiplication, with the first map applied on the right.

---

Q: [Ch8 / Evaluation points] In $J_{G\circ H}(\mathbf x)=J_G(\,?\,)\,J_H(\mathbf x)$, where is the outer Jacobian evaluated?
A: At $H(\mathbf x)$.
Extra: The outer map receives the inner map's output, not the original input.

---

Q: [Ch8 / Counting paths] For $H:\mathbb R^2\to\mathbb R^3$ and $G:\mathbb R^3\to\mathbb R^4$, how many path terms are summed in each entry of $J_{G\circ H}$?
A: $3$, one per middle variable.
Extra: $(4\times3)(3\times2)=4\times2$; the shared inner dimension counts the paths.

---

Q: [Ch8 / Path rule as Jacobians] How is $\nabla f(r(t))\cdot r'(t)$ a special case of multiplying Jacobians?
A: It is the $1\times2$ gradient row times the $2\times1$ velocity column.
Extra: One input and one output overall gives a $1\times1$ product, with a sum over two middle variables.

---

Q: [Ch8 / Tree rule] For $f=xy$, $x=s+t$, $y=st$, what is $\partial f/\partial s$ at $(s,t)=(2,3)$?
A: $f_x x_s+f_y y_s=(6)(1)+(5)(3)=21$
Extra: Substitution check: $f=s^2t+st^2$, so $f_s=2st+t^2=21$.

---

Q: [Ch8 / Partials are not fractions] Why can't $\partial x$ be cancelled in $\frac{\partial f}{\partial x}\frac{\partial x}{\partial r}$ to obtain $\frac{\partial f}{\partial r}$ in polar coordinates?
A: That product is only the path through $x$; the full derivative also needs $f_y\,y_r$.
Extra: Each partial holds particular variables fixed, so its symbols are not detachable quantities.

---

Q: [Ch8 / Polar transfer] If $f$ depends only on distance from the origin, $f=g\!\left(\sqrt{x^2+y^2}\right)$ with $g$ differentiable, what is $\partial f/\partial\theta$ for $r>0$?
A: $0$
Extra: Changing $\theta$ moves along a level circle, so $\nabla f$ is perpendicular to that motion.
