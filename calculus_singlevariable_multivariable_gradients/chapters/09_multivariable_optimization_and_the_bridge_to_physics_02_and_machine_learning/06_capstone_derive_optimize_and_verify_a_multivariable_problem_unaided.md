## Capstone: derive, optimize, and verify a multivariable problem unaided

### Advance Organizer

**Goal.** Given an objective you have never seen, you will (1) derive its gradient by hand, (2) run two gradient-descent steps or solve a constrained optimum, and (3) write a short numerical gradient check from a blank page. You will also know what that check proves and what it does not.

**Prerequisites, one line each.**

- **Constrained optimization (ch09.it02):** at a constrained optimum, $\nabla f = \lambda \nabla g$, because both gradients are perpendicular to the constraint curve.
- **Gradient descent (ch09.it03):** the step is $\mathbf{x} \leftarrow \mathbf{x} - \eta \nabla f(\mathbf{x})$. On a quadratic it converges only if $0 < \eta < 2/\lambda_{\max}$, where $\lambda_{\max}$ is the largest curvature.
- **Backpropagation (ch09.it04):** multiply local derivatives along each path from input to output, then add across paths. This is the Jacobian chain rule $J_F = J_G \cdot J_H$ (spiral link: ch08.it03).
- **Physics bridge (ch09.it05):** $\mathbf{F} = -\nabla U$, $\dfrac{dU}{dt} = \nabla U \cdot \mathbf{v}$, and equilibria are critical points of $U$, with stability read from the Hessian (the matrix of second partials; spiral link: ch04.it02).

**Pre-training: floating point.** A computer stores each number with about 16 significant digits. Differences smaller than about $10^{-16}$ relative to 1 are lost: $1 + 10^{-17}$ is stored as exactly $1$. This is called *round-off*.

**Three new tools.**

1. **Dependency graph:** a drawing where each quantity is a node and an arrow $A \to B$ means "$B$ is computed using $A$". Draw it *before* differentiating.
2. **Central-difference check:** $\dfrac{f(x+h) - f(x-h)}{2h}$ as an independent second route to a derivative.
3. **End-to-end workflow:** model, gradient, update or constraint, verify.

**When this applies:** your objective is a composition of simple pieces, and you need both an answer and a reason to trust it.

> [!question] Entry Prediction  
> A student derives the gradient of $f(x,y) = (x+2y)^2 + (xy)^4$ by hand and gets $(10, 16)$ at $(1,1)$. Code using $\dfrac{f(x+h,y) - f(x-h,y)}{2h}$ with $h = 0.1$ prints about $10.04$ for the $x$-component.
>
> 1. Does this match prove the student's *formula* is correct at every point?
> 2. Wanting more accuracy, the student tries $h = 10^{-17}$ on the simpler $f(x) = x^2$ at $x = 1$, where the true derivative is $2$. What does the code print?
>
> > [!check]- Answer & Why
> >
> > 1. **No.** The match shows the formula's *value at one point* is nearly right. A wrong formula can agree with a right one at special points, such as where a variable equals $1$. The Boundary section builds an explicit counterexample.
> > 2. **It prints $0.0$, not $2$.** Both $1 + 10^{-17}$ and $1 - 10^{-17}$ are stored as exactly $1$, so the numerator $f(1+h) - f(1-h)$ is exactly $0$. Smaller $h$ is not always better, because round-off eventually swamps the signal.

### Conceptual Why + Worked Example

#### The workflow

| Stage | Question to answer | Output |
| --- | --- | --- |
| **Model** | What are the inputs, intermediates, and output? | Dependency graph |
| **Gradient** | What is each local derivative? Which paths connect each input to the output? | $\nabla f$ as a formula, then as a number |
| **Update / constraint** | Descent step $\mathbf{x} - \eta\nabla f$, or solve $\nabla f = \lambda \nabla g,\ g = c$ | New point, or candidate list |
| **Verify** | Units, a special case, a numerical check at a *generic* point, and a rate-of-shrinking check | A stated level of trust |

**Problem.** Minimize $f(x,y) = (x + 2y)^2 + (xy)^4$ starting from $(1,1)$ with $\eta = 0.05$. This is made-up on purpose, so you practice the procedure rather than recall a result.

#### Step 1: Model, drawn before any calculus

Name the intermediates $u = x + 2y$ and $v = xy$, so $f = u^2 + v^4$. Each edge is labeled with its *local* derivative: freeze every other input, then differentiate.

```mermaid
graph LR
    x["x"] -->|"∂u/∂x = 1"| u["u = x + 2y"]
    y["y"] -->|"∂u/∂y = 2"| u
    x -->|"∂v/∂x = y"| v["v = x·y"]
    y -->|"∂v/∂y = x"| v
    u -->|"∂f/∂u = 2u"| f["f = u² + v⁴"]
    v -->|"∂f/∂v = 4v³"| f
```

**Why draw it first:** the graph shows that $x$ reaches $f$ by two routes (through $u$ and through $v$), and so does $y$. Forgetting a route is the most common derivation error, and the picture makes it visible. At $(1,1)$ the forward pass stores $u = 3$, $v = 1$, $f = 9 + 1 = 10$.

#### Step 2: Gradient by multiplying along paths and adding across paths

**Why this is legitimate:** a small nudge $dx$ changes $u$ by about $1\cdot dx$ and $v$ by about $y\cdot dx$ (local linear approximations). Each of those changes moves $f$ by (its local slope) × (the change). The linear contributions add:

$$
\frac{\partial f}{\partial x} = \underbrace{\frac{\partial f}{\partial u}\frac{\partial u}{\partial x}}_{\text{path } x\to u\to f} + \underbrace{\frac{\partial f}{\partial v}\frac{\partial v}{\partial x}}_{\text{path } x\to v\to f} = 2u\cdot 1 + 4v^3\cdot y
$$

$$
\frac{\partial f}{\partial y} = 2u\cdot 2 + 4v^3 \cdot x
$$

At $(1,1)$: $\partial_x f = 6\cdot 1 + 4\cdot 1 = 10$ and $\partial_y f = 12 + 4 = 16$.

The same computation in matrix form is the Jacobian chain rule. The row of outer slopes is $[2u,\ 4v^3] = [6,\ 4]$, and the Jacobian of $(u,v)$ with respect to $(x,y)$ is $\begin{bmatrix}1 & 2\quad  y & x\end{bmatrix} = \begin{bmatrix}1&2\quad 1&1\end{bmatrix}$. Shapes: $(1\times 2)(2\times 2) = 1\times 2$.

$$
[6,\ 4]\begin{bmatrix}1&2\\1&1\end{bmatrix} = [6\cdot1 + 4\cdot 1,\ \ 6\cdot 2 + 4\cdot 1] = [10,\ 16] \checkmark
$$

**Geometry:** $\nabla f(1,1) = (10, 16)$ is perpendicular to the level curve through $(1,1)$ and points uphill. The tangent plane is $z = 10 + 10(x-1) + 16(y-1)$. $f$ is more sensitive to $y$ than to $x$.

#### Step 3: Two descent steps

The rule is $\mathbf{x} \leftarrow \mathbf{x} - \eta\nabla f$, which steps opposite the gradient because that is the steepest-descent direction.

**Step A.** $(1,1) \to (1 - 0.05\cdot 10,\ 1 - 0.05\cdot 16) = (0.5,\ 0.2)$. Forward pass: $u = 0.5 + 0.4 = 0.9$, $v = 0.1$, so $f = 0.81 + 0.0001 = 0.8101$.

**Step B.** Recompute the gradient at the new point. The outer row is $[2u, 4v^3] = [1.8,\ 0.004]$, and $J = \begin{bmatrix}1&2\quad 0.2&0.5\end{bmatrix}$:

$$
\nabla f = [1.8\cdot 1 + 0.004\cdot 0.2,\ \ 1.8\cdot 2 + 0.004 \cdot 0.5] = [1.8008,\ 3.602]
$$

New point: $(0.5 - 0.09004,\ 0.2 - 0.1801) = (0.40996,\ 0.0199)$. Then $u = 0.40996 + 0.0398 = 0.44976$, so $f \approx 0.2023$ (the $v^4$ term is about $4\times10^{-9}$).

**Trajectory:** $f$ goes $10 \to 0.8101 \to 0.2023$. It decreases, as it must for a small enough step.

**Contraction check.** Near the origin, $u^2$ has second partials $f_{xx}=2,\ f_{xy}=4,\ f_{yy}=8$. The curvature matrix has trace $10$ and determinant $0$, so $\lambda_{\max} = 10$. The stability limit is $\eta < 2/10 = 0.2$, and $\eta = 0.05$ is safe. The per-step factor on $u$ should be $1 - \eta\lambda = 0.5$. Observed: $0.4498/0.9 \approx 0.4998$ ✓.

#### Step 4: Why the central difference works

We extend the quadratic approximation (match value, slope, curvature) by one term. A term $c_3h^3$ has third derivative $6c_3$, so matching $f'''(a)$ requires $c_3 = f'''(a)/6$:

$$
f(a+h) = f(a) + f'(a)h + \tfrac12 f''(a)h^2 + \tfrac16 f'''(a)h^3 + \cdots
$$

$$
f(a-h) = f(a) - f'(a)h + \tfrac12 f''(a)h^2 - \tfrac16 f'''(a)h^3 + \cdots
$$

Subtract. The $f(a)$ and $h^2$ terms cancel, and so do all even-power terms:

$$
f(a+h) - f(a-h) = 2f'(a)h + \tfrac13 f'''(a)h^3 + \cdots
$$

$$
\boxed{\frac{f(a+h) - f(a-h)}{2h} = f'(a) + \tfrac16 f'''(a)\,h^2 + \cdots}
$$

So the error is $O(h^2)$: cut $h$ by $10$ and the error drops by about $100$. The forward difference $\frac{f(a+h)-f(a)}{h}$ keeps the $\tfrac12 f''(a)h$ term, so it is only $O(h)$. For a multivariable $f$, apply this to one coordinate with the others frozen, which is exactly the definition of $\partial f/\partial x$.

**Data at $(1,1)$, $x$-direction, true value $10$:**

| $h$ | forward diff | error | central diff | error |
| --- | --- | --- | --- | --- |
| $0.1$ | $10.741$ | $0.741$ | $10.04$ | $0.04$ |
| $0.01$ | $10.0704$ | $0.0704$ | $10.0004$ | $0.0004$ |

Forward error shrinks ×10, central error ×100. The predicted central error is $\tfrac{h^2}{6}f_{xxx}$ with $f_{xxx} = 24xy^4 = 24$, giving $0.04$ at $h = 0.1$ ✓.

#### Step 5: Verify, at a generic point

The point $(1,1)$ is convenient for arithmetic but weak for testing, since $x = y = 1$ can hide missing factors. So we also check at $(1.3, 0.7)$:

- Hand formula: $u = 2.7$, $v = 0.91$, $v^3 \approx 0.7536$, so $\partial_x f = 2(2.7) + 4(0.7536)(0.7) \approx 7.510$.
- Central difference, $h = 0.1$: $\dfrac{f(1.4,0.7) - f(1.2,0.7)}{0.2} = \dfrac{8.76237 - 7.25787}{0.2} \approx 7.5225$.
- The gap, $0.0125$, matches the predicted $\tfrac{h^2}{6}\cdot 24xy^4 \approx 0.0125$ ✓.

Here is the code you would write from a blank page. Hand-derived and numeric gradients sit side by side:

```python
def f(x, y):
    return (x + 2*y)**2 + (x*y)**4

def hand_grad(x, y):
    u, v = x + 2*y, x*y
    return 2*u + 4*v**3 * y,  4*u + 4*v**3 * x

def num_grad(f, x, y, h=1e-5):
    gx = (f(x + h, y) - f(x - h, y)) / (2*h)
    gy = (f(x, y + h) - f(x, y - h)) / (2*h)
    return gx, gy
```

#### The bridge in one table

| Machine Learning | Physics 02 | Shared math |
| --- | --- | --- |
| Loss $L(\mathbf{w})$ | Potential energy $U(\mathbf{r})$ | A scalar height over parameter or position space |
| Gradient-descent step $-\eta\nabla L$ | Force $\mathbf{F} = -\nabla U$ | Steepest-descent direction |
| Backprop: multiply along paths, sum across paths | $\dfrac{dU}{dt} = \nabla U\cdot\mathbf{v}$ | Multivariable chain rule: $J_F = J_G J_H$ |
| Critical point, Hessian classification | Equilibrium, stability | $\nabla f = \mathbf{0}$, then second-order test |

### Faded Example

**Problem.** Maximize and minimize $f(x,y) = xy$ subject to $g(x,y) = x^2 + 2y^2 = 8$ (an ellipse).

**Given (steps 1–2).**

- *Model:* $\nabla f = (y, x)$ and $\nabla g = (2x, 4y)$. The tangent-touching condition $\nabla f = \lambda\nabla g$ gives the system

  $$
  y = 2\lambda x,\qquad x = 4\lambda y,\qquad x^2 + 2y^2 = 8.
  $$
- *Exclude degenerate cases:* if $x = 0$, the first equation forces $y = 0$, which violates the constraint. If $y = 0$, the second forces $x = 0$, same problem. So $x \neq 0$ and $y \neq 0$, which also forces $\lambda \ne 0$.

> [!question]  
> **(a)** Divide the first equation by the second to eliminate $\lambda$. What relation between $x^2$ and $y^2$ results?  
> **(b)** Substitute into the constraint and list *all* candidate points. Which combinations of signs are allowed?  
> **(c)** Evaluate $f$ at each candidate, and name the max and min.  
> **(d)** Verify by an independent route: a special case, and a numerical spot-check on the constraint curve.
>
> > [!check]- Answer & Why  
> > **(a)** $\dfrac{y}{x} = \dfrac{2\lambda x}{4\lambda y} = \dfrac{x}{2y}$, so $2y^2 = x^2$. The $\lambda$'s cancel because $\lambda \neq 0$.
> >
> > **(b)** The constraint becomes $2y^2 + 2y^2 = 4y^2 = 8$, so $y^2 = 2$ and $x^2 = 4$. The relation involves only squares, so all four sign combinations work, with $\lambda = y/(2x)$ in each case. The candidates are $(2,\sqrt2),\ (-2,-\sqrt2),\ (2,-\sqrt2),\ (-2,\sqrt2)$.
> >
> > **(c)** $f = xy = +2\sqrt2 \approx 2.83$ at $(2,\sqrt2)$ and $(-2,-\sqrt2)$ (**maximum**). $f = -2\sqrt2$ at the other two (**minimum**). The ellipse is a closed bounded curve, so a maximum and minimum exist, and they must be among the candidates.
> >
> > **(d)** *Special case:* replace $2y^2$ by $y^2$ (a circle). The same method gives $y^2 = x^2$, so $x = y = 2$ and $f_{\max} = 4$. On the ellipse, $y^2 = (8-x^2)/2$, which is half the circle's $y^2$, so $|y|$ shrinks by $\sqrt2$ and $f_{\max}$ should be $4/\sqrt2 = 2\sqrt2$ ✓. *Numeric spot-check:* take the feasible point $x = 2.5$, so $y^2 = (8 - 6.25)/2 = 0.875$ and $y \approx 0.935$. Then $f \approx 2.34 < 2.83$ ✓, so it is below the claimed maximum.

### Boundary Conditions & Failure Modes

**Misconception 1: "A numerical match at one point proves the derivation is right everywhere."** *Counterexample:* suppose a student forgets the factor $y$ and writes $\partial_x f = 2u + 4v^3$.

| Point | Correct $\partial_x f$ | Wrong formula | Central check ($h=0.1$) |
| --- | --- | --- | --- |
| $(1,1)$ | $10$ | $10$ (identical!) | $10.04$ (passes both) |
| $(1.3,\,0.7)$ | $7.510$ | $8.414$ | $7.5225$ (exposes the wrong one) |

The error was invisible at $(1,1)$ because $y = 1$. A numeric check supports a derivation but never proves it. Guards: test at a generic point (not $0$, $\pm1$, or with $x = y$), test at two points, and confirm the error shrinks ×100 when $h$ shrinks ×10.

**Misconception 2: "Smaller $h$ always gives a better numerical derivative."** Total error has two competing parts:

$$
\text{error}(h) \approx \underbrace{\tfrac16|f'''|\,h^2}_{\text{truncation: shrinks with } h} + \underbrace{\varepsilon |f|/h}_{\text{round-off: grows as } h \text{ shrinks}},\quad \varepsilon \approx 10^{-16}
$$

*[Inference]* For the worked $f$ near $(1,1)$ ($|f'''|=24$, $|f|\approx 10$), this order-of-magnitude model gives:

| $h$ | truncation $\approx 4h^2$ | round-off $\approx 10^{-15}/h$ |
| --- | --- | --- |
| $10^{-1}$ | $4\times10^{-2}$ | $10^{-14}$ |
| $10^{-3}$ | $4\times10^{-6}$ | $10^{-12}$ |
| $10^{-5}$ | $4\times10^{-10}$ | $10^{-10}$ |
| $10^{-8}$ | $4\times10^{-16}$ | $10^{-7}$ |
| $10^{-12}$ | negligible | $10^{-3}$ |

The best $h$ is near $10^{-5}$ (balancing both columns), and for $h \lesssim 10^{-16}$ the answer is garbage. Exact figures vary by machine and function.

**Other failure modes.**

| Failure | Why it breaks | Guard |
| --- | --- | --- |
| Non-smooth point, e.g. $f=|x|$ at $0$ | Central difference returns $0$, but no derivative exists (one-sided slopes are $\pm1$) | Check smoothness; compare one-sided differences |
| Step size too large | Per-step factor $1-\eta\lambda$ has magnitude $>1$ when $\eta > 2/\lambda_{\max}$ | Estimate curvature; watch whether $f$ decreases |
| Lagrange candidates | $\nabla f = \lambda\nabla g$ gives *candidates* only; it also fails where $\nabla g = \mathbf 0$ | Compare $f$ at every candidate; check $\nabla g \neq \mathbf0$ |
| Check verifies calculus, not the model | Code and hand formula can agree and still describe the wrong objective | Check units and special cases independently |

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** Let $f(x,y) = (xy - 2)^2 + (x - y)^2$. Work from a blank page.
>
> **(a)** Draw the dependency graph (name $a = xy$ and $b = x - y$) and derive $\nabla f(1,2)$ by multiplying along paths.  
> **(b)** Run two gradient-descent steps from $(1,2)$ with $\eta = 0.1$. Report $f$ before and after each step.  
> **(c)** Using `num_grad` from the worked example, predict its output for `num_grad(f, 1, 2, 0.1)` and explain the result.  
> **(d)** The point $(1,2)$ has $x = 1$. Name one derivation mistake that would stay hidden there, and pick a better test point.
>
> > [!check]- Answer & Why  
> > **(a)** Graph: $x,y \to a,b \to f = (a-2)^2 + b^2$. Local slopes: $\partial_a f = 2(a-2)$, $\partial_b f = 2b$, and $J = \begin{bmatrix}y & x\quad  1 & -1\end{bmatrix}$. At $(1,2)$: $a = 2,\ b = -1,\ f = 0 + 1 = 1$. Outer row $= [0,\ -2]$, $J = \begin{bmatrix}2&1\quad 1&-1\end{bmatrix}$:
> >
> > $$
> > \nabla f = [0\cdot2 + (-2)(1),\ \ 0\cdot 1 + (-2)(-1)] = [-2,\ 2].
> > $$
> >
> > **(b)** Step 1: $(1,2) - 0.1(-2,2) = (1.2,\ 1.8)$. Then $a = 2.16$, $b = -0.6$, $f = 0.0256 + 0.36 = 0.3856$. At that point the outer row is $[0.32,\ -1.2]$ and $J=\begin{bmatrix}1.8&1.2\quad 1&-1\end{bmatrix}$, so $\nabla f = [0.576 - 1.2,\ 0.384 + 1.2] = [-0.624,\ 1.584]$. Step 2: $(1.2 + 0.0624,\ 1.8 - 0.1584) = (1.2624,\ 1.6416)$. Then $a \approx 2.0724$, $b = -0.3792$, so $f \approx 0.0052 + 0.1438 \approx 0.149$. The sequence $1 \to 0.386 \to 0.149$ decreases ✓.
> >
> > **(c)** It returns $(-2,\ 2)$, up to round-off far below $10^{-12}$. At $h=0.1$: $f(1.1,2)=0.85$ and $f(0.9,2)=1.25$, so the $x$-component is $(0.85-1.25)/0.2 = -2$. The result is *exact* because $f$ is quadratic in $x$ alone (and in $y$ alone), so $f''' = 0$ and the $\tfrac16 f'''h^2$ error term vanishes. This is a special feature of quadratics, not something to expect in general.
> >
> > **(d)** Here $x = 1$ would hide a mistake like writing $\partial a/\partial y = 1$ instead of $x$. A better test point has $x,y \notin \{0, \pm1\}$ and $x \ne y$, such as $(0.7,\ 1.9)$. Also run $h$ and $h/10$ and confirm that the error (if nonzero) shrinks about ×100.

> [!question]  
> **Transfer (physics).** A particle with potential energy $U(x,y) = (x^2 - 1)^2 + y^2$ (joules, with $x,y$ in meters) is at $(0.5,\ 1)$ moving with velocity $\mathbf v = (2,\ -1)$ m/s.
>
> **(a)** Find the force $\mathbf F$.  
> **(b)** Find $dU/dt$ and interpret its sign.  
> **(c)** Check (b) with a central difference of $U(\mathbf r(t))$ at $t=0$ for $h = 0.1$ and $h = 0.01$, where $\mathbf r(t) = (0.5 + 2t,\ 1 - t)$. Predict both outputs and the ratio of their errors.  
> **(d)** Find the equilibria and classify them.
>
> > [!check]- Answer & Why  
> > **(a)** $\nabla U = (4x(x^2-1),\ 2y) = (4\cdot0.5\cdot(-0.75),\ 2) = (-1.5,\ 2)$, so $\mathbf F = -\nabla U = (1.5,\ -2)$ N.
> >
> > **(b)** By the path chain rule, $\dfrac{dU}{dt} = \nabla U\cdot\mathbf v = (-1.5)(2) + (2)(-1) = -5$ W. Equivalently, $-\mathbf F\cdot\mathbf v = -(3 + 2) = -5$. Potential energy is falling because the particle moves with the force; that energy becomes kinetic.
> >
> > **(c)** At $h=0.1$: $U(\mathbf r(0.1)) = U(0.7, 0.9) = 0.2601 + 0.81 = 1.0701$ and $U(\mathbf r(-0.1)) = U(0.3,1.1) = 0.8281 + 1.21 = 2.0381$, giving $(1.0701-2.0381)/0.2 = -4.84$ (error $0.16$). At $h = 0.01$ the result is $-4.9984$ (error $0.0016$). The error ratio is $100$ for a ×10 change in $h$, matching $O(h^2)$ and supporting (though not proving) the hand derivation. The $0.16$ error equals $\tfrac{h^2}{6}\cdot 96$, where $96 = d^3U/dt^3$ at $t=0$.
> >
> > **(d)** $\nabla U = \mathbf0$ gives $4x(x^2-1) = 0$ and $y = 0$, so the equilibria are $(0,0)$ and $(\pm1, 0)$. The Hessian is $\begin{bmatrix}12x^2-4 & 0\quad 0&2\end{bmatrix}$. At $(0,0)$: $U_{xx} = -4$ and $D = -8 < 0$, a **saddle** (unstable). At $(\pm1,0)$: $U_{xx} = 8$ and $D = 16 > 0$, a **minimum** (stable). Gradient descent on $U$ would settle at $(\pm1,0)$ and could stall near the saddle.

### Retention Anchors

**Decision triggers.**

- Composite objective? **Draw the dependency graph first**, and label edges with local derivatives.
- Several routes from an input to the output? **Multiply along each path, add across paths.**
- Constraint $g = c$? Solve $\nabla f = \lambda \nabla g$ together with $g = c$, then compare $f$ at *all* candidates.
- Done deriving? Run a **central-difference check at a generic point** and confirm the error shrinks about ×100 when $h$ shrinks ×10.

**Invariants.**

- Central difference: $\dfrac{f(x+h)-f(x-h)}{2h} = f'(x) + \tfrac16 f'''(x)h^2 + \cdots$ (forward difference carries an extra $\tfrac12 f'' h$ term).
- Descent on a quadratic converges iff $0 < \eta < 2/\lambda_{\max}$, with per-step factor $1 - \eta\lambda$ along each curvature direction.
- $\mathbf F = -\nabla U$ and $\dfrac{dU}{dt} = \nabla U\cdot\mathbf v$: one chain rule underlies both physics and machine learning.

**Error traps.**

- Passing at $(1,1)$, or at any point with a variable equal to $0$ or $1$, proves little.
- Shrinking $h$ forever is wrong: the best $h$ balances truncation against round-off (about $10^{-5}$ in double precision for typical smooth functions *[Inference]*).
- Forgetting a path in the graph, or dropping a local factor like $y$ in $\partial v/\partial x$.
- Treating the Lagrange candidates as answers without evaluating $f$ at each.
- Trusting a numerical check at a kink such as $|x|$ at $0$.
