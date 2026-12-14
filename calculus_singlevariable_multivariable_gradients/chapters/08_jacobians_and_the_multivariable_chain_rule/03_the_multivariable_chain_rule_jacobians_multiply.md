## The multivariable chain rule: Jacobians multiply

### Advance Organizer

**Goal.** Given a pipeline of two maps, $F = G\circ H$, compute the Jacobian of the whole pipeline from the Jacobians of its parts. Then use that to get $\partial f/\partial r$ and $\partial f/\partial\theta$ for a function written in $x, y$ when $x = r\cos\theta$ and $y = r\sin\theta$.

**Quick refreshers (one line each).**

- *Chain rule along a path (ch08.it01):* $\dfrac{d}{dt}f(x(t),y(t)) = f_x\,x'(t) + f_y\,y'(t)$.
- *Jacobian (ch08.it02):* for a map $F$ with several inputs and outputs, $J_{ij} = \partial F_i/\partial x_j$. Row $i$ is the gradient of output $i$, and column $j$ holds the partials with respect to input $j$.
- *Matrix products (ch00.it13):* multiplying matrices means composing the linear maps they represent, with the right-hand matrix acting first.

**Spiral link.** In ch03.it03 the single-variable chain rule $(f\circ g)'(x) = f'(g(x))\,g'(x)$ came from feeding one linear approximation into another. Here we do the same thing, with matrices in place of slopes.

**When this procedure applies.** Use it when a quantity depends on some variables, and those variables depend on other variables. Examples: switching from $(x,y)$ to polar $(r,\theta)$, or an output that depends on parameters through an intermediate stage.

> [!question] Entry Prediction  
> Let $f(x,y) = x + y$, with $x = r\cos\theta$ and $y = r\sin\theta$. A student claims $\dfrac{\partial f}{\partial r} = \dfrac{\partial f}{\partial x}\cdot\dfrac{\partial x}{\partial r}$, "because the $\partial x$ cancels." Before reading on, compute $\partial f/\partial r$ by substituting first. Does the student's formula agree?

> [!check]- Answer & Why  
> Substituting first gives $f = r\cos\theta + r\sin\theta$. Holding $\theta$ fixed and differentiating in $r$ gives $\partial f/\partial r = \cos\theta + \sin\theta$.
>
> The student's formula gives $(1)(\cos\theta) = \cos\theta$, so it is missing $\sin\theta$. Changing $r$ moves **both** $x$ and $y$, and $f$ responds to both. The formula leaves out the $y$ route. Cancelling "$\partial x$" is not legitimate either: $\partial f/\partial x$ means "vary $x$, freeze $y$", while $\partial x/\partial r$ describes how $x$ moves when $r$ changes, so the symbols are not interchangeable fractions. The rest of this unit builds a rule that includes every route.

---

### Conceptual Why + Worked Example

#### Step 1 — Concrete first: numbers in a two-stage pipeline

Take two stages. The inner map $H$ sends $(u,v)$ to $(x,y)$, and the outer function $f$ turns $(x,y)$ into one number:

$$
x = uv,\qquad y = u+v,\qquad f(x,y) = x^2 + 3y.
$$

We want $\partial f/\partial u$ and $\partial f/\partial v$ at $(u,v) = (2,1)$.

**Stage 1: where does the inner map send the point?** $H(2,1) = (2\cdot 1,\ 2+1) = (2,3)$. The outer derivative must be evaluated at this middle point, because that is where $f$ actually receives its input.

**Stage 2: the inner Jacobian.** Rows are outputs $x,y$ and columns are inputs $u,v$:

$$
J_H = \begin{bmatrix} \partial x/\partial u & \partial x/\partial v\\ \partial y/\partial u & \partial y/\partial v\end{bmatrix} = \begin{bmatrix} v & u\\ 1 & 1\end{bmatrix}\ \xrightarrow{(2,1)}\ \begin{bmatrix} 1 & 2\\ 1 & 1\end{bmatrix}.
$$

**Stage 3: the outer Jacobian at the middle point.** For a single output, $J_f$ is one row, the gradient: $[\,f_x\ \ f_y\,] = [\,2x\ \ 3\,]$. At $(x,y) = (2,3)$ this is $[\,4\ \ 3\,]$.

**Stage 4: multiply, outer on the left.**

$$
J_F = [\,4\ \ 3\,]\begin{bmatrix} 1 & 2\\ 1 & 1\end{bmatrix} = [\,4\cdot1+3\cdot1\ \ \ 4\cdot2+3\cdot1\,] = [\,7\ \ 11\,].
$$

**Check by substituting first.** $f = u^2v^2 + 3u + 3v$, so $f_u = 2uv^2 + 3 = 7$ and $f_v = 2u^2v + 3 = 11$. Both match.

Look at what the first entry did: $7 = f_x\,\tfrac{\partial x}{\partial u} + f_y\,\tfrac{\partial y}{\partial u} = 4\cdot 1 + 3\cdot 1$. One term came from each route that $u$ can take to reach $f$.

---

#### Step 2 — Why it works: compose the linear approximations

Let $H$ map $n$ inputs to $m$ outputs and let $G$ map those $m$ numbers to $p$ outputs, so $F = G\circ H$. Fix an input $\mathbf x$ and nudge it by a small step $\mathbf h$. Both maps are differentiable, which means each is locally linear (ch08.it02):

1. **Inner map.** $H(\mathbf x+\mathbf h)\approx H(\mathbf x) + J_H(\mathbf x)\,\mathbf h$. Call the middle-stage nudge $\mathbf k = J_H(\mathbf x)\,\mathbf h$, so $H(\mathbf x+\mathbf h)\approx H(\mathbf x)+\mathbf k$.
2. **Outer map.** $G$ receives a point near $H(\mathbf x)$, shifted by $\mathbf k$. Linearizing at the point $H(\mathbf x)$ gives $G(H(\mathbf x)+\mathbf k)\approx G(H(\mathbf x)) + J_G(H(\mathbf x))\,\mathbf k$.
3. **Substitute $\mathbf k$ from step 1:**

   $$
   F(\mathbf x+\mathbf h)\approx F(\mathbf x) + J_G(H(\mathbf x))\,J_H(\mathbf x)\,\mathbf h.
   $$

**Why the errors stay small.** The size of $\mathbf k$ is at most a constant times $|\mathbf h|$. The error made by $G$'s linearization shrinks faster than $|\mathbf k|$, so it also shrinks faster than $|\mathbf h|$. This is the same bookkeeping as the single-variable chain rule.

**Why the product *is* the Jacobian.** By definition, $F(\mathbf x+\mathbf h)\approx F(\mathbf x)+J_F(\mathbf x)\mathbf h$. Two matrices that give the same output for every small step, up to an error faster than $|\mathbf h|$, must be equal. To see this, take $\mathbf h = t\,\mathbf e_j$ (a step along input $j$), divide by $t$, and let $t\to0$. Column $j$ of each matrix is then forced to be the same. Therefore

$$
\boxed{J_F(\mathbf x) = J_G\big(H(\mathbf x)\big)\cdot J_H(\mathbf x)}
$$

When all matrices are $1\times1$, this is exactly $f'(g(x))\,g'(x)$.

---

#### Step 3 — Shapes track dependencies; the tree diagram

A matrix product only exists when the inner sizes match. This turns into a bookkeeping check:

| Object | Maps | Jacobian shape |
| --- | --- | --- |
| $H$ | $n$ inputs $\to m$ middle values | $m\times n$ |
| $G$ | $m$ middle values $\to p$ outputs | $p\times m$ |
| $F=G\circ H$ | $n$ inputs $\to p$ outputs | $(p\times m)(m\times n) = p\times n$ ✓ |

The shared $m$ is the set of middle variables. Matrix multiplication sums over $m$, so **it adds up one contribution per middle variable**. The tree diagram draws the same thing, for $f(x,y)$ with $x,y$ depending on $r,\theta$:

```mermaid
graph TD
  F["f(x, y)"] -->|"f_x"| X["x"]
  F -->|"f_y"| Y["y"]
  X -->|"∂x/∂r"| R["r"]
  Y -->|"∂y/∂r"| R
  X -->|"∂x/∂θ"| T["θ"]
  Y -->|"∂y/∂θ"| T
```

**Rule for reading the tree.** To get $\partial f/\partial r$, list every path from $f$ down to $r$. **Multiply** the edge labels along each path, then **add** the products across paths. There are two paths ($f\to x\to r$ and $f\to y\to r$), so there are two terms.

---

#### Step 4 — Worked case: polar coordinates

Let $f(x,y)$ be any differentiable function. Define $g(r,\theta) = f(r\cos\theta,\ r\sin\theta)$. Inner map $H(r,\theta) = (r\cos\theta,\ r\sin\theta)$ (rows $x,y$; columns $r,\theta$):

$$
J_H = \begin{bmatrix}\cos\theta & -r\sin\theta\\ \sin\theta & r\cos\theta\end{bmatrix}.
$$

Outer function: $J_f = [\,f_x\ \ f_y\,]$, evaluated at $(x,y)=(r\cos\theta, r\sin\theta)$. Shapes: $(1\times2)(2\times2) = 1\times2$ ✓.

$$
[\,\partial g/\partial r\ \ \ \partial g/\partial\theta\,] = [\,f_x\ \ f_y\,]\begin{bmatrix}\cos\theta & -r\sin\theta\\ \sin\theta & r\cos\theta\end{bmatrix}
$$

$$
\boxed{\frac{\partial f}{\partial r} = f_x\cos\theta + f_y\sin\theta},\qquad \boxed{\frac{\partial f}{\partial\theta} = -r\sin\theta\,f_x + r\cos\theta\,f_y}.
$$

Compare with the student's formula from the entry prediction: it kept only the $f_x\cos\theta$ term and dropped the $y$ path.

**Check by substituting first**, using $f = x^2y$.

- Direct: $f = r^3\cos^2\theta\sin\theta$, so $\partial f/\partial r = 3r^2\cos^2\theta\sin\theta$.
- Formula: $f_x = 2xy = 2r^2\cos\theta\sin\theta$ and $f_y = x^2 = r^2\cos^2\theta$, so  
  $f_x\cos\theta + f_y\sin\theta = 2r^2\cos^2\theta\sin\theta + r^2\cos^2\theta\sin\theta = 3r^2\cos^2\theta\sin\theta$ ✓.
- For $\theta$: direct is $r^3(\cos^3\theta - 2\cos\theta\sin^2\theta)$. The formula gives $-r\sin\theta(2r^2\cos\theta\sin\theta) + r\cos\theta(r^2\cos^2\theta) = r^3\cos^3\theta - 2r^3\cos\theta\sin^2\theta$ ✓.

**Geometric reading.** The first column of $J_H$, $(\cos\theta,\sin\theta)$, is the unit vector pointing outward. So $\partial f/\partial r = \nabla f\cdot(\cos\theta,\sin\theta)$ is the directional derivative of $f$ in the outward direction. The second column, $(-r\sin\theta, r\cos\theta)$, is the sideways velocity when $\theta$ increases, a vector of length $r$.

---

#### Step 5 — Two misconceptions, refuted

> [!question]  
> **Misconception A:** "$\partial f/\partial r = (\partial f/\partial x)(\partial x/\partial r)$ — the $\partial x$ cancels." **Misconception B:** "Jacobians can be multiplied in either order." Test B with two linear maps: $H$ rotates by $90^\circ$, with matrix $R=\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$, and $G$ doubles the first coordinate, with matrix $D=\begin{bmatrix}2&0\quad 0&1\end{bmatrix}$. (For a linear map, the Jacobian is the matrix itself.) Compute $J_G J_H$ and $J_H J_G$. Are they equal?

> [!check]- Answer & Why  
> $DR = \begin{bmatrix}0&-2\quad 1&0\end{bmatrix}$ but $RD = \begin{bmatrix}0&-1\quad 2&0\end{bmatrix}$, so they differ. $DR$ means "rotate first, then double the first coordinate", which is the pipeline $G\circ H$. $RD$ is the other pipeline, $H\circ G$, and it is a different map.
>
> **Order rule:** the matrix for the stage applied **first** sits on the **right**, next to the input. In the polar case the shapes enforce this: $(2\times2)(1\times2)$ is not even defined.
>
> For A, the single-term formula treats $\partial x$ as a cancellable number. But $\partial f/\partial x$ holds $y$ fixed, while changing $r$ changes $y$ too. Each middle variable contributes its own term, and the terms add.

---

#### Bridge to Physics 02 and Machine Learning

The same rule scales to any number of stages: for $G_3\circ G_2\circ G_1$, the Jacobian is $J_{G_3}\,J_{G_2}\,J_{G_1}$, each factor evaluated at the output of the stage before it. Later units rely on two cases. In physics, changing coordinates (such as $(x,y)\to(r,\theta)$) rewrites rates of change in new variables. In machine learning, a model's output is a stack of layers, each of which is a map of the kind you met in ch08.it02, so the sensitivity of the output to the inputs is a product of layer Jacobians.

---

### Faded Example

**Problem.** Let $f(x,y) = x^2y$ with $x = st$ and $y = s+t$. Find $\partial f/\partial s$ and $\partial f/\partial t$ at $(s,t)=(1,2)$.

**Given (steps 1–2).**

- Middle point: $H(1,2) = (st,\ s+t) = (2,3)$.
- Inner Jacobian: $J_H = \begin{bmatrix} t & s\quad  1 & 1\end{bmatrix}$, which at $(1,2)$ is $\begin{bmatrix} 2&1\quad 1&1\end{bmatrix}$.

**You complete (steps 3–5).**  
3. Write $J_f = [\,f_x\ \ f_y\,]$ as formulas, then evaluate it at the correct point.  
4. Multiply in the correct order and state the shape of the result.  
5. Verify by substituting $x$ and $y$ into $f$ first and differentiating directly.

> [!question]  
> Carry out steps 3–5. One warning: there is a tempting wrong point at which to evaluate $J_f$. Which is it, and what wrong answer would it produce?

> [!check]- Answer & Why  
> **Step 3.** $f_x = 2xy$ and $f_y = x^2$. At the **middle** point $(x,y)=(2,3)$: $J_f = [\,12\ \ 4\,]$.
>
> **Step 4.** $J_F = [\,12\ \ 4\,]\begin{bmatrix}2&1\quad 1&1\end{bmatrix} = [\,12\cdot2+4\cdot1\ \ \ 12\cdot1+4\cdot1\,] = [\,28\ \ 16\,]$. Shape: $(1\times2)(2\times2) = 1\times2$, one output with two inputs ✓.
>
> **Step 5.** Substituting gives $f = s^2t^2(s+t) = s^3t^2 + s^2t^3$. Then $f_s = 3s^2t^2 + 2st^3 = 12 + 16 = 28$ ✓ and $f_t = 2s^3t + 3s^2t^2 = 4 + 12 = 16$ ✓.
>
> **The trap:** evaluating $J_f$ at $(s,t) = (1,2)$ instead of $(x,y)=(2,3)$. That gives $[\,4\ \ 1\,]$ and a final answer $[\,9\ \ 5\,]$, which fails the check. The outer Jacobian must be evaluated at $H(\mathbf x)$, because $f$ receives $x,y$, not $s,t$.

---

### Boundary Conditions & Failure Modes

| Condition | What goes wrong if it fails |
| --- | --- |
| **Both maps differentiable** (inner at $\mathbf x$, outer at $H(\mathbf x)$) | The linear approximations in Step 2 do not exist. Example: $f(x,y)=|x|$ along $x=t$ has a corner at $t=0$, so there is no $J_f$ there and the product is meaningless. Note that partials existing is not enough. The error must shrink faster than the step, and continuous partials suffice. |
| **Shapes chain** (inner dimension $m$ matches) | If the product is undefined, the pipeline is mis-specified. Recount the middle variables. |
| **Order: outer on the left** | Reversed products are usually different matrices, or not defined at all. |
| **Outer Jacobian evaluated at $H(\mathbf x)$** | Evaluating at $\mathbf x$ is a quiet numerical error, as in the faded example. |
| **Same letter, different function** | $\partial f/\partial r$ means "the function $f(r\cos\theta, r\sin\theta)$, varied in $r$". It is a different function from $f(x,y)$, so $\partial f/\partial x$ and $\partial f/\partial r$ do not cancel as fractions. |

**A point that looks like a failure but isn't.** At $r=0$ the polar map has $\det J_H = r = 0$, and the polar Jacobian squashes area to zero. The chain rule still holds there, because $H$ is differentiable. Only operations that need to invert $J_H$ break down, and the chain rule does not invert anything.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem 1 (unassisted).** Let $f(x,y) = x^2 - y^2$, with $x = r\cos\theta$ and $y = r\sin\theta$.  
> (a) Use the Jacobian product to find $\partial f/\partial r$ and $\partial f/\partial\theta$. State the shapes of the matrices you multiply.  
> (b) Check both by substituting first. (Hint: $\cos^2\theta - \sin^2\theta = \cos2\theta$ and $2\sin\theta\cos\theta = \sin2\theta$, from the angle-addition identities.)

> [!check]- Answer & Why  
> **(a)** $J_f = [\,2x\ \ -2y\,]$ ($1\times2$) and $J_H = \begin{bmatrix}\cos\theta&-r\sin\theta\quad \sin\theta&r\cos\theta\end{bmatrix}$ ($2\times2$), giving a $1\times2$ result.  
> $\partial f/\partial r = 2x\cos\theta - 2y\sin\theta = 2r\cos^2\theta - 2r\sin^2\theta = 2r\cos2\theta$.  
> $\partial f/\partial\theta = -r\sin\theta(2x) + r\cos\theta(-2y) = -2r^2\sin\theta\cos\theta - 2r^2\sin\theta\cos\theta = -2r^2\sin2\theta$.
>
> **(b)** Substituting first gives $f = r^2(\cos^2\theta - \sin^2\theta) = r^2\cos2\theta$. Then $\partial f/\partial r = 2r\cos2\theta$ ✓ and $\partial f/\partial\theta = -2r^2\sin2\theta$ ✓.
>
> **Why this is a good check:** two completely different routes (matrix product versus direct substitution) agree, which is strong evidence that the evaluation point, the order, and both paths were handled correctly.

> [!question]  
> **Problem 2 (transfer, a new shape).** Let $H(u,v) = (u,\ v,\ uv)$, a map from $2$ inputs to $3$ values, and $G(x,y,z) = (x+z,\ yz)$, a map from $3$ values to $2$ outputs. Let $F = G\circ H$.  
> (a) State the shapes of $J_G$, $J_H$, and $J_F$.  
> (b) Compute $J_F$ at $(u,v)=(1,2)$ using the product rule.  
> (c) Verify by writing $F(u,v)$ explicitly and differentiating.

> [!check]- Answer & Why  
> **(a)** $J_G$ is $2\times3$, $J_H$ is $3\times2$, and $J_F$ is $2\times2$. The inner $3$ matches, and the three middle variables $x,y,z$ each add a term.
>
> **(b)** Middle point: $H(1,2) = (1,2,2)$.  
> $J_H = \begin{bmatrix}1&0\quad 0&1\quad v&u\end{bmatrix}\to\begin{bmatrix}1&0\quad 0&1\quad 2&1\end{bmatrix}$ and $J_G = \begin{bmatrix}1&0&1\quad 0&z&y\end{bmatrix}\to\begin{bmatrix}1&0&1\quad 0&2&2\end{bmatrix}$ at $(x,y,z)=(1,2,2)$.  
> $J_F = \begin{bmatrix}1&0&1\quad 0&2&2\end{bmatrix}\begin{bmatrix}1&0\quad 0&1\quad 2&1\end{bmatrix} = \begin{bmatrix}3&1\quad 4&4\end{bmatrix}$.
>
> **(c)** $F(u,v) = (u+uv,\ uv^2)$. Differentiating at $(1,2)$: $\partial F_1/\partial u = 1+v = 3$, $\partial F_1/\partial v = u = 1$, $\partial F_2/\partial u = v^2 = 4$, $\partial F_2/\partial v = 2uv = 4$ ✓.
>
> **Why it matters:** nothing in the method changes when the shapes change. The shapes only dictate how many terms are summed in each entry.

---

### Retention Anchors

**Decision triggers**

- A quantity depends on variables that themselves depend on other variables: **draw the tree, then write one Jacobian per stage.**
- You want derivatives with respect to new variables (polar, parameters): **inner Jacobian on the right, outer on the left.**

**Invariants**

- $J_F(\mathbf x) = J_G(H(\mathbf x))\,J_H(\mathbf x)$, because composed linear approximations multiply.
- Shapes: $(p\times m)(m\times n) = p\times n$. The middle $m$ counts the paths that get summed.
- Tree rule: **multiply along a path, add across paths.**
- Polar: $\partial f/\partial r = f_x\cos\theta + f_y\sin\theta$ and $\partial f/\partial\theta = -r\sin\theta\,f_x + r\cos\theta\,f_y$.
- Always verify by substituting first, then differentiating.

**Error traps**

| Trap | Fix |
| --- | --- |
| Keeping only one path ($f_x\,\partial x/\partial r$) | List **every** path from $f$ to the variable. One term per middle variable. |
| Cancelling $\partial x$ like a fraction | The partials hold different things fixed. The sum over paths is what the matrix product does. |
| Reversed order | Stage applied first goes on the right. Check that shapes chain. |
| Evaluating $J_f$ at $(r,\theta)$ or $(s,t)$ | Evaluate at the middle point $H(\mathbf x)$. |
| Applying the rule at a non-differentiable point | First confirm both maps are differentiable there. |
