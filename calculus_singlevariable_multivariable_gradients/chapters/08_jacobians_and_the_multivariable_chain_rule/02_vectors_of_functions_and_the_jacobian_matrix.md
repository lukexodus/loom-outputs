## Vectors of functions and the Jacobian matrix

### Advance Organizer

**Where you are.** Chapter 8 (Jacobians and the multivariable chain rule), second unit. So far every function you differentiated produced **one** number out. This unit handles functions that produce **several** numbers out.

**Two refreshers you need:**

- *Chain rule along a path (ch08.it01):* if a point moves along a path $\mathbf{r}(t)=(x(t),y(t))$, then $\frac{d}{dt}f(x(t),y(t))=\nabla f\cdot\mathbf{r}'(t)$, so the rate of change of one output is a dot product of a gradient with a velocity.
- *Matrices as linear maps (ch00.it13):* a matrix times a vector is computed by dotting each **row** with the input vector, and each row produces one entry of the output vector.

**Problem solved.** Converting polar coordinates $(r,\theta)$ to Cartesian $(x,y)$ takes 2 numbers in and gives 2 numbers out. A neural-network layer might take 3 numbers in and give 2 out. We need **one object** that records how *every* output reacts to *every* input. With it we can (a) estimate outputs near a known point without recomputing, and (b) see how the map stretches or shrinks area.

**New words, defined now:**

- **Map** (also "vector-valued function"): a rule $F$ taking $n$ input numbers $(x_1,\dots,x_n)$ and returning $m$ output numbers $(F_1,\dots,F_m)$. Each $F_i$ is called a **component** and is an ordinary scalar function of the inputs.
- **Jacobian matrix** $J$: the matrix of all first partial derivatives of a map (defined below).
- **Determinant** of a $2\times2$ matrix $\begin{pmatrix}a&b\quad c&d\end{pmatrix}$: the single number $ad-bc$.
- **First-order / local:** using only straight-line (flat-plane) information from the first derivative, valid only for small steps near the base point.

> [!question] Entry Prediction  
> The polar map is $F(r,\theta)=(r\cos\theta,\ r\sin\theta)$. Take two tiny rectangles in the $(r,\theta)$ plane, both with $\Delta r=0.01$ and $\Delta\theta=0.01$. One sits at $r=1$ and the other at $r=10$. Their images in the $xy$ plane are small curved patches. **Predict:** do the two patches have about the same area? If not, by what factor do they differ, and why?
>
> > [!check]- Answer & Why  
> > No. The patch at $r=10$ has about **10 times** the area of the one at $r=1$. Changing $r$ by $0.01$ moves the point $0.01$ units outward at any radius. Changing $\theta$ by $0.01$ moves the point along a circle of radius $r$, a distance of $r\cdot0.01$ (arc length). So the patch is about $0.01$ by $r\cdot0.01$, with area $\approx r\cdot 0.0001$. That gives $0.0001$ at $r=1$ and $0.001$ at $r=10$. The factor $r$ is what the Jacobian determinant will produce algebraically.

### Concrete-to-Abstract Model

#### Step 1: A numeric experiment (grounded case)

Base point $(r,\theta)=(2,\pi/6)$, so $F=(2\cos\frac{\pi}{6},\,2\sin\frac{\pi}{6})=(\sqrt3,1)\approx(1.7321,\,1.0000)$. Now nudge **one input at a time**:

| Input change | New input | New output | Output change | Change per unit of input |
| --- | --- | --- | --- | --- |
| $\Delta r=0.1$ | $(2.1,\ \pi/6)$ | $(1.8187,\ 1.0500)$ | $(0.0866,\ 0.0500)$ | $(0.866,\ 0.500)$ |
| $\Delta\theta=0.05$ | $(2,\ \pi/6+0.05)$ | $(1.6799,\ 1.0853)$ | $(-0.0521,\ 0.0853)$ | $(-1.043,\ 1.706)$ |

The first row's per-unit change equals $(\cos\frac{\pi}{6},\sin\frac{\pi}{6})=(0.866,0.5)$. The second row is close to $(-r\sin\theta,\ r\cos\theta)=(-1,\ 1.732)$, and the gap is the finite step size (shrinking $\Delta\theta$ closes it). These are **partial derivatives of a whole output vector**: $\partial F/\partial r$ and $\partial F/\partial\theta$.

#### Step 2: Structure (who affects whom)

```mermaid
graph LR
  r["input r"] -->|"dx/dr = cos θ"| x["output x"]
  r -->|"dy/dr = sin θ"| y["output y"]
  t["input θ"] -->|"dx/dθ = - r sin θ"| x
  t -->|"dy/dθ = r cos θ"| y
```

Every arrow is one partial derivative: 2 inputs times 2 outputs gives 4 arrows. A matrix is the natural way to store a grid of arrows.

#### Step 3: The invariant (definition)

$$
J(\mathbf{x})=\begin{pmatrix}\dfrac{\partial F_1}{\partial x_1}&\cdots&\dfrac{\partial F_1}{\partial x_n}\\ \vdots&&\vdots\\ \dfrac{\partial F_m}{\partial x_1}&\cdots&\dfrac{\partial F_m}{\partial x_n}\end{pmatrix},\qquad J_{ij}=\frac{\partial F_i}{\partial x_j}
$$

- **Row $i$** is the gradient of component $F_i$ (one output, all inputs).
- **Column $j$** is $\partial F/\partial x_j$ (one input, all outputs), as you just measured numerically.
- **Shape rule:** $m$ outputs and $n$ inputs give an $m\times n$ matrix. Rows count outputs and columns count inputs.

| Map | $n$ in | $m$ out | $J$ shape | What $J$ is |
| --- | --- | --- | --- | --- |
| Path $\mathbf{r}(t)$ | 1 | 2 | $2\times1$ | the velocity column $\mathbf{r}'(t)$ |
| Height $f(x,y)$ | 2 | 1 | $1\times2$ | the gradient written as a row, $(f_x\ \ f_y)$ |
| Polar to Cartesian | 2 | 2 | $2\times2$ | square, so it has a determinant |
| Layer $F(\mathbf{x})=W\mathbf{x}+\mathbf{b}$, $W$ is $2\times3$ | 3 | 2 | $2\times3$ | $W$ itself, since $\partial F_i/\partial x_j=W_{ij}$ |

The second and third rows connect to earlier units: the velocity from the path chain rule and the gradient from the tangent plane. The Jacobian generalizes both.

#### Step 4: Derivation of the local linear approximation

1. Each output $F_i$ is a scalar function. The tangent-plane approximation (ch07.it01) extends to $n$ inputs: $F_i(\mathbf{x}+\mathbf{h})\approx F_i(\mathbf{x})+\sum_{j}\frac{\partial F_i}{\partial x_j}h_j$. The sum is $\nabla F_i\cdot\mathbf{h}$.
2. Row $i$ of $J$ *is* $\nabla F_i$. So the sum is "row $i$ dotted with $\mathbf{h}$", which is entry $i$ of the product $J\mathbf{h}$.
3. Stack all $m$ equations into one vector equation:

$$
\boxed{F(\mathbf{x}+\mathbf{h})\approx F(\mathbf{x})+J(\mathbf{x})\,\mathbf{h}}
$$

The error shrinks faster than $|\mathbf{h}|$ when the partials are continuous, as in the earlier "differentiable" definition.

#### Step 5: Derivation of the area scale factor

A rectangle with sides $\Delta r$ and $\Delta\theta$ has corner steps $\mathbf{h}=(\Delta r,0)$ and $\mathbf{h}=(0,\Delta\theta)$. By Step 4 these map to $\Delta r\cdot(\text{column 1})$ and $\Delta\theta\cdot(\text{column 2})$. So the image is approximately the parallelogram spanned by those two column vectors.

*General parallelogram area.* Let the sides be $(a,c)$ and $(b,d)$, all entries positive. Take the bounding box, $(a+b)(c+d)$, and cut away two triangles of legs $a,c$ (total $ac$), two triangles of legs $b,d$ (total $bd$), and two $b\times c$ rectangles (total $2bc$):

$$
(a+b)(c+d)-ac-bd-2bc=ad-bc=\det\begin{pmatrix}a&b\\c&d\end{pmatrix}.
$$

So the patch area is about $|\det J|\times(\text{input area})$.

*Polar case.* $\det J=\cos\theta\cdot r\cos\theta-(-r\sin\theta)\sin\theta=r(\cos^2\theta+\sin^2\theta)=r$. Geometric cross-check: column 1 $=(\cos\theta,\sin\theta)$ has length $1$ by the Pythagorean identity. Column 2 $=(-r\sin\theta,r\cos\theta)$ has length $r$. Their dot product is $-r\sin\theta\cos\theta+r\sin\theta\cos\theta=0$, so they are perpendicular and the patch is nearly a rectangle with sides $\Delta r$ and $r\Delta\theta$.

The exact annular-sector area (sector formula $\tfrac{\Delta\theta}{2}$ times difference of squared radii) is $r\Delta r\Delta\theta+\tfrac12\Delta\theta\,\Delta r^2$. The leftover term is relatively tiny when $\Delta r\ll r$.

(svg_diagram) The same rectangle before and after the polar map:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 200" width="100%" role="img" aria-label="(svg_diagram) A small rectangle of size delta r by delta theta in the r-theta plane maps to a nearly rectangular curved patch with sides delta r and r times delta theta in the xy plane.">  
 <title>(svg_diagram) Polar patch: rectangle Δr × Δθ maps to a patch with sides Δr and rΔθ</title>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <line x1="30" y1="170" x2="190" y2="170" />  
 <line x1="30" y1="170" x2="30" y2="30" />  
 <rect x="90" y="80" width="40" height="30" />  
 <line x1="205" y1="105" x2="238" y2="105" />  
 <path d="M331.6,142.0 L376.9,120.8 A140,140 0 0 0 330.3,65.3 L301.6,106.3 A90,90 0 0 1 331.6,142.0 Z" />  
 </g>  
 <g fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="4 3">  
 <line x1="250" y1="180" x2="331.6" y2="142.0" />  
 <line x1="250" y1="180" x2="301.6" y2="106.3" />  
 </g>  
 <circle cx="250" cy="180" r="2.5" fill="currentColor" />  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="192" y="184">r</text>  
 <text x="22" y="26">θ</text>  
 <text x="102" y="126">Δr</text>  
 <text x="64" y="99">Δθ</text>  
 <text x="212" y="97">F</text>  
 <text x="352" y="146">Δr</text>  
 <text x="362" y="84">r·Δθ</text>  
 <text x="236" y="196">origin</text>  
 </g>  
</svg>

### Worked → Faded Practice + Misconception Repair

#### Worked example: Jacobian of the polar map and a nearby estimate

**Goal:** build $J$ for $F(r,\theta)=(r\cos\theta,\ r\sin\theta)$, then estimate $F(2.1,\ \pi/6+0.05)$ using only information at $(2,\pi/6)$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Shape | $n=2$ inputs, $m=2$ outputs, so $J$ is $2\times2$ | Rows count outputs, columns count inputs. |
| 2. Components | $F_1=r\cos\theta$, $F_2=r\sin\theta$ | Each row of $J$ is the gradient of one component. |
| 3. Row 1 | $\partial F_1/\partial r=\cos\theta$ (freeze $\theta$; $r$ is a multiplier), $\partial F_1/\partial\theta=-r\sin\theta$ | Partials freeze the other input. |
| 4. Row 2 | $\partial F_2/\partial r=\sin\theta$, $\partial F_2/\partial\theta=r\cos\theta$ | Same method on $F_2$. |
| 5. Assemble | $J=\begin{pmatrix}\cos\theta&-r\sin\theta\quad  \sin\theta&r\cos\theta\end{pmatrix}$ | Row $i$ is $\nabla F_i$, column $j$ is $\partial F/\partial x_j$. |
| 6. Evaluate at $(2,\pi/6)$ | $J=\begin{pmatrix}0.8660&-1\quad 0.5&1.7321\end{pmatrix}$ | Using $\cos\frac{\pi}{6}=\frac{\sqrt3}{2}$ and $\sin\frac{\pi}{6}=\frac12$. |
| 7. Step | $\mathbf{h}=(0.1,\ 0.05)$, so $J\mathbf{h}=(0.0866-0.05,\ 0.05+0.0866)=(0.0366,\ 0.1366)$ | Each row dots $\mathbf{h}$. |
| 8. Estimate | $F\approx(1.7321,1)+(0.0366,0.1366)=(1.7687,\ 1.1366)$ | $F(\mathbf{x}+\mathbf{h})\approx F(\mathbf{x})+J\mathbf{h}$. |
| 9. Exact | $(2.1\cos0.5736,\ 2.1\sin0.5736)=(1.7639,\ 1.1396)$ | The error is about $(0.005,\,-0.003)$, much smaller than the step. |

#### Misconception repair 1: "Any arrangement of the partials is a valid Jacobian"

Suppose you put the same four numbers in transposed order (columns become rows): $J^{\mathsf T}=\begin{pmatrix}\cos\theta&\sin\theta\quad -r\sin\theta&r\cos\theta\end{pmatrix}$. At our point, $J^{\mathsf T}\mathbf{h}=(0.0866+0.025,\ -0.1+0.0866)=(0.1116,\,-0.0134)$. The estimate is $(1.8437,\ 0.9866)$, against the exact $(1.7639,\ 1.1396)$. That is wrong by about $0.08$ and $0.15$, roughly $20$ to $50$ times the correct estimate's error.

The cause is that entry $i$ of $J\mathbf{h}$ must be $\nabla F_i\cdot\mathbf{h}$, so row $i$ must be the gradient of output $i$. Swapping rows and columns pairs the wrong partials with the wrong step components. For a $2\times3$ map the transposed $3\times2$ matrix cannot even multiply a 3-entry $\mathbf{h}$. Note that $\det J^{\mathsf T}=\det J$, so the area factor survives, but a matrix that shares a determinant can still be a different map.

> [!question] Faded Step  
> Let $G(x,y,z)=(x^2y,\ x+yz)$, which has 3 inputs and 2 outputs. Here **row 1 is given**: $\nabla G_1=(2xy,\ x^2,\ 0)$.  
> **(a)** State the shape of $J$ and write row 2.  
> **(b)** Evaluate $J$ and $G$ at $p=(1,2,3)$.  
> **(c)** Estimate $G(1.1,\ 1.9,\ 3.2)$ with $\mathbf{h}=(0.1,-0.1,0.2)$ and compare with the exact value.
>
> > [!check]- Answer & Why  
> > **(a)** $m=2$ outputs and $n=3$ inputs, so $J$ is $2\times3$. Row 2 is $\nabla G_2$ for $G_2=x+yz$: $\partial/\partial x=1$, $\partial/\partial y=z$, $\partial/\partial z=y$. So row 2 is $(1,\ z,\ y)$. Each partial freezes the other two variables.  
> > **(b)** $J(p)=\begin{pmatrix}4&1&0\quad 1&3&2\end{pmatrix}$ (row 1: $2\cdot1\cdot2=4$, $1^2=1$, $0$; row 2: $1$, $z=3$, $y=2$). $G(p)=(1\cdot2,\ 1+6)=(2,7)$.  
> > **(c)** $J\mathbf{h}=(0.4-0.1+0,\ 0.1-0.3+0.4)=(0.3,\ 0.2)$, so $G\approx(2.3,\ 7.2)$. Exact: $(1.21\cdot1.9,\ 1.1+1.9\cdot3.2)=(2.299,\ 7.18)$. The errors ($0.001$ and $0.02$) are small because the step is small. The approximation is first-order, so the error is not zero.

#### Misconception repair 2: "The determinant gives exact area scaling for big regions"

Take the half-annulus $1\le r\le3$, $0\le\theta\le\pi$. Its true area is half of $\pi(3^2-1^2)$, which is $4\pi\approx12.57$. Using a single patch with $\det J=r$ gives a different answer depending on where you evaluate it:

| Evaluate $\det J=r$ at | Estimate (area $=r\cdot\Delta r\cdot\Delta\theta=r\cdot2\cdot\pi$) |
| --- | --- |
| $r=1$ | $2\pi\approx6.28$ |
| $r=3$ | $6\pi\approx18.85$ |

The determinant **changes from place to place**, so no single value scales a large region exactly. The fix is the Riemann-sum idea from ch05.it02: slice the region into thin rings and add the patch estimates.

| Slices | Left-endpoint sum | Right-endpoint sum | True |
| --- | --- | --- | --- |
| 2 ($\Delta r=1$) | $(1+2)\pi\approx9.42$ | $(2+3)\pi\approx15.71$ | $12.57$ |
| 4 ($\Delta r=0.5$) | $0.5(1+1.5+2+2.5)\pi\approx10.99$ | $0.5(1.5+2+2.5+3)\pi\approx14.14$ | $12.57$ |

Both sums close in on the true area as the slices shrink. The Jacobian determinant is a **local** scale factor.

**Boundary condition: $\det J=0$.** At $r=0$, $J=\begin{pmatrix}\cos\theta&0\quad  \sin\theta&0\end{pmatrix}$ and $\det J=0$. Column 2 is zero, so a small step in $\theta$ produces no first-order movement. Near $r=0$ the map squashes the $\theta$ direction, and the patch collapses to a line segment.

### Exit Check (Production & Transfer)

> [!question] Part 1: Causal explanation (unaided)  
> Using the **columns** of $J$ for the polar map, explain in 3 to 4 sentences why a fixed $\Delta r\times\Delta\theta$ rectangle produces an image whose area is proportional to $r$. Then state what changes if you try to use that factor for a rectangle spanning $r$ from $1$ to $10$.
>
> > [!check]- Answer & Why  
> > Column 1 $=\partial F/\partial r=(\cos\theta,\sin\theta)$ has length 1, so an $r$-step of $\Delta r$ moves the point $\Delta r$. Column 2 $=\partial F/\partial\theta=(-r\sin\theta,r\cos\theta)$ has length $r$, so a $\theta$-step of $\Delta\theta$ moves the point $r\Delta\theta$ along a circle. The two columns are perpendicular, so the image is nearly a rectangle with area $\Delta r\cdot r\Delta\theta=r\,\Delta r\Delta\theta$, and $\det J=r$. The approximation is local and first-order: $r$ itself varies from $1$ to $10$ across a big rectangle, so one value of $\det J$ is wrong. You must slice and add (a Riemann sum).

> [!question] Part 2: Novel application  
> Let $F(u,v)=(u^2,\ u+v)$.  
> **(a)** Write $J$ and its shape.  
> **(b)** At $p=(1,2)$, estimate $F(1.05,\ 1.9)$ with $J$ and compare with the exact value.  
> **(c)** By what factor does $F$ scale tiny areas at $p$?  
> **(d)** Where is $\det J=0$, and what happens to a small patch there?
>
> > [!check]- Answer & Why  
> > **(a)** $J=\begin{pmatrix}2u&0\quad 1&1\end{pmatrix}$, shape $2\times2$ (2 inputs, 2 outputs). Row 1 is $\nabla(u^2)=(2u,0)$ and row 2 is $\nabla(u+v)=(1,1)$.  
> > **(b)** $F(p)=(1,3)$, $J(p)=\begin{pmatrix}2&0\quad 1&1\end{pmatrix}$, $\mathbf{h}=(0.05,-0.1)$, so $J\mathbf{h}=(0.1,\ -0.05)$ and the estimate is $(1.1,\ 2.95)$. Exact: $(1.1025,\ 2.95)$. The $v$-slot is exact because $u+v$ is linear. The $u$-slot is off by $0.0025=(\Delta u)^2$, the curvature the straight-line estimate ignores.  
> > **(c)** $\det J=2u\cdot1-0\cdot1=2u=2$ at $u=1$, so tiny areas double.  
> > **(d)** $\det J=2u=0$ at $u=0$. There $J=\begin{pmatrix}0&0\quad 1&1\end{pmatrix}$, with both columns pointing along $(0,1)$ and parallel. A small patch flattens (to first order) onto a segment in the $y$ direction. The map also folds the plane there: $F(1,2)=(1,3)=F(-1,4)$.

> [!question] Part 3: Transfer to a network-style layer  
> A layer is $F(\mathbf{x})=W\mathbf{x}+\mathbf{b}$ with $W=\begin{pmatrix}1&2&0\quad 0&-1&3\end{pmatrix}$ and $\mathbf{b}=(1,1)$. Without any limit computation, give $J$ at an arbitrary $\mathbf{x}$, its shape, and say whether $F(\mathbf{x}+\mathbf{h})\approx F(\mathbf{x})+J\mathbf{h}$ is exact or approximate.
>
> > [!check]- Answer & Why  
> > $F_1=x_1+2x_2+1$ and $F_2=-x_2+3x_3+1$. Their partials are $(1,2,0)$ and $(0,-1,3)$, so $J=W$ at every $\mathbf{x}$, with shape $2\times3$. The approximation is **exact**: $F(\mathbf{x}+\mathbf{h})=W\mathbf{x}+W\mathbf{h}+\mathbf{b}=F(\mathbf{x})+W\mathbf{h}$, and $\mathbf{b}$ cancels. A map that is already linear has no curvature to ignore, and its $J$ is constant. This is the baseline against which curved maps (polar, $u^2$) are measured.

### Retention Anchors

**Core primitives**

- **Map**: $n$ inputs to $m$ outputs, built from $m$ scalar component functions.
- **Jacobian** $J_{ij}=\partial F_i/\partial x_j$: shape $m\times n$, **row $i$ $=\nabla F_i$**, **column $j$ $=\partial F/\partial x_j$**.
- **Local linear model:** $F(\mathbf{x}+\mathbf{h})\approx F(\mathbf{x})+J(\mathbf{x})\mathbf{h}$.
- **Area scale factor** (square case): $|\det J|$; for polar, $\det J=r$.

**Causal edges**

- Row $i$ must be $\nabla F_i$ because entry $i$ of $J\mathbf{h}$ is $\nabla F_i\cdot\mathbf{h}$, so a transposed arrangement pairs the wrong partials with the wrong steps.
- The columns are the images of the unit input steps, so they span the parallelogram whose area is $|ad-bc|$.
- Polar: column lengths $1$ and $r$ at right angles give area $r\,\Delta r\,\Delta\theta$.
- Special cases: $m=1$ gives the gradient row (tangent plane); $n=1$ gives the velocity column; a linear map gives constant $J=W$.

**Boundary conditions**

- The approximation is **first-order and local**: error shrinks faster than $|\mathbf{h}|$ but is not zero, and it grows with step size and curvature.
- $\det J$ varies from point to point, so large regions need slicing and summing (Riemann sums).
- $\det J=0$ means the map locally collapses (polar at $r=0$ squashes the $\theta$ direction; $(u^2,u+v)$ flattens at $u=0$).
- Next unit (ch08.it03): what happens when the output of one map becomes the input of another.
