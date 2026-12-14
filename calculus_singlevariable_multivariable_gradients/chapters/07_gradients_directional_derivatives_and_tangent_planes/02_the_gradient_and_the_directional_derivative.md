## The gradient and the directional derivative

### Advance Organizer

**Where we are.** Last unit gave us the tangent plane: near a point $(a, b)$, a smooth surface $z = f(x, y)$ looks like a flat tilted plane, and the two partial derivatives $f_x$ and $f_y$ are its slopes along the $x$-axis and $y$-axis.

**Prerequisites, one line each.**

- *Linear approximation in two variables:* $f(a+h,\, b+k) \approx f(a,b) + f_x\,h + f_y\,k$, with an error that shrinks faster than the step length $\sqrt{h^2+k^2}$.
- *Vectors and the dot product:* for $u = (u_1, u_2)$ and $v = (v_1, v_2)$, $u \cdot v = u_1 v_1 + u_2 v_2$, and a **unit vector** is a vector with norm $|u| = \sqrt{u \cdot u} = 1$.

**The problem this unit solves.** Partial derivatives answer "how fast does $f$ change if I walk along the $x$-axis?" and "along the $y$-axis?" Real motion is rarely axis-aligned, so we need a rate for walking in any direction. We will:

1. Package the partials into one vector, the **gradient** $\nabla f$ (read "grad $f$" or "del $f$").
2. Define the **directional derivative** $D_u f$: the rate of change of $f$ per unit distance walked in direction $u$.
3. Show that $D_u f = \nabla f \cdot u$, so one vector computed once serves every direction.

> [!question] Entry Prediction  
> Let $f(x,y) = x^2 y$ at the point $p = (1, 2)$, where the partials are $f_x = 4$ and $f_y = 1$ (check: $f_x = 2xy = 4$ and $f_y = x^2 = 1$). You walk a small distance $t$ in the direction $u = (3,4)/5$. Using only the tangent-plane approximation, predict the change in $f$ in terms of $t$.
>
> *Hint: first work out how far you move in $x$ and how far in $y$.*
>
> > [!check]- Answer & Why  
> > Since $|u| = 1$, walking distance $t$ moves you $0.6t$ in $x$ and $0.8t$ in $y$. The tangent-plane approximation gives
> >
> > $$
> > \Delta f \approx f_x(0.6t) + f_y(0.8t) = 4(0.6t) + 1(0.8t) = 3.2\,t.
> > $$
> >
> > The change is each axis slope times the amount you move along that axis, added up. This is the whole idea of the unit. The rest is making it precise.

### Concrete-to-Abstract Model

#### Step A: a grounded case with numbers

Treat $f(x,y) = x^2y$ as the height of a hill (in meters) above the ground point $(x, y)$. You stand at $p = (1,2)$, where the hill is $f(1,2) = 2$ m high, and walk in the direction $u = (0.6, 0.8)$. After walking distance $t$ you are at $p + t u = (1 + 0.6t,\; 2 + 0.8t)$.

Expanding by hand, with $(1+0.6t)^2 = 1 + 1.2t + 0.36t^2$:

$$
f(p+tu) = (1+1.2t+0.36t^2)(2+0.8t) = 2 + 3.2t + 1.68t^2 + 0.288t^3.
$$

The average rate of change over the walk is the secant slope (the same idea as the secant table for $s(t)=t^2$):

$$
\frac{f(p+tu) - f(p)}{t} = 3.2 + 1.68t + 0.288t^2.
$$

| $t$ (meters walked) | $f(p+tu)$ | secant slope |
| --- | --- | --- |
| 0.1 | 2.337088 | 3.37088 |
| 0.01 | 2.032168288 | 3.2168288 |
| 0.001 | 2.003201680288 | 3.201680288 |
| $\to 0$ | $\to 2$ | $\to 3.2$ |

The secant slopes settle toward $3.2$ m of height per meter walked, matching the prediction.

#### Step B: name the objects

- The **gradient** of $f$ at a point is the vector of partial derivatives:

  $$
  \nabla f = (f_x,\, f_y), \qquad \text{in } n \text{ variables: } \nabla f = \left(\tfrac{\partial f}{\partial x_1}, \dots, \tfrac{\partial f}{\partial x_n}\right).
  $$
- The **directional derivative** of $f$ at $p$ in the direction of a unit vector $u$ is

  $$
  D_u f(p) = \lim_{t \to 0} \frac{f(p + t\,u) - f(p)}{t}.
  $$

  It is an ordinary one-variable derivative, namely $g'(0)$ for $g(t) = f(p+tu)$, the slope of the cross-section of the hill along your walking line. Negative $t$ simply means walking backward.

For $x^2y$ at $(1,2)$: $\nabla f = (2xy,\, x^2) = (4, 1)$.

#### Step C: the structural picture

The gradient and the direction both live in the **input plane**, the ground you walk on, not up in the 3D graph.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 290" role="img" aria-labelledby="gt">  
<title id="gt">Input plane with point p=(1,2), unit direction u, and the gradient vector, drawn at one scale (svg_diagram)</title>  
<line x1="40" y1="250" x2="365" y2="250" stroke="#555" stroke-width="1.5" />  
<line x1="40" y1="250" x2="40" y2="15" stroke="#555" stroke-width="1.5" />  
<text x="355" y="268" font-size="13" fill="#555">x</text>  
<text x="20" y="25" font-size="13" fill="#555">y</text>  
<text x="86" y="266" font-size="11" fill="#555">1</text>  
<text x="136" y="266" font-size="11" fill="#555">2</text>  
<text x="186" y="266" font-size="11" fill="#555">3</text>  
<text x="236" y="266" font-size="11" fill="#555">4</text>  
<text x="26" y="204" font-size="11" fill="#555">1</text>  
<text x="26" y="154" font-size="11" fill="#555">2</text>  
<text x="26" y="104" font-size="11" fill="#555">3</text>  
<line x1="90" y1="150" x2="116" y2="114" stroke="`#1f6feb`" stroke-width="3" />  
<polygon points="120,110 109,114 117,121" fill="`#1f6feb`" />  
<line x1="90" y1="150" x2="283" y2="102" stroke="`#d1242f`" stroke-width="3" />  
<polygon points="290,100 278,96 281,108" fill="`#d1242f`" />  
<circle cx="90" cy="150" r="4" fill="#222" />  
<text x="60" y="170" font-size="13" fill="#222">p=(1,2)</text>  
<text x="124" y="108" font-size="13" fill="`#1f6feb`">u = (0.6, 0.8)</text>  
<text x="180" y="86" font-size="13" fill="`#d1242f`">∇f = (4, 1)</text>  
</svg>

Both arrows start at $p$ in the $(x,y)$ plane and have two entries, one slot per input. That shared "shape" is what makes the dot product $\nabla f \cdot u$ possible.

#### Step D: derive $D_u f = \nabla f \cdot u$

Assume $f$ is **differentiable** at $p = (a,b)$. This means the tangent-plane error shrinks faster than the step length:

$$
f(a+h,\, b+k) = f(a,b) + f_x h + f_y k + E, \qquad \frac{|E|}{\sqrt{h^2+k^2}} \to 0 \text{ as } (h,k) \to (0,0).
$$

1. **Choose the step.** Walking distance $t$ in direction $u = (u_1,u_2)$ means $h = t u_1$ and $k = t u_2$.
2. **Measure the step length.** $\sqrt{h^2 + k^2} = |t|\sqrt{u_1^2 + u_2^2} = |t| \cdot |u| = |t|$. **This step uses $|u| = 1$**: only then is $t$ the true distance walked.
3. **Substitute:** $f(p+tu) - f(p) = t\,(f_x u_1 + f_y u_2) + E$.
4. **Divide by $t$:**

   $$
   \frac{f(p+tu)-f(p)}{t} = f_x u_1 + f_y u_2 + \frac{E}{t}.
   $$
5. **Take $t \to 0$.** Since $|t|$ equals the step length, $|E/t| = |E|/(\text{step length}) \to 0$ by differentiability. What remains is

   $$
   D_u f(p) = f_x u_1 + f_y u_2 = \nabla f(p) \cdot u.
   $$

**Sanity check:** $u = (1,0)$ gives $D_u f = f_x$, and $u = (0,1)$ gives $f_y$. The partials are just two special directions.

**Check on the example:** $\nabla f \cdot u = 4(0.6) + 1(0.8) = 3.2$, matching the limit in Step A.

#### Bridge: more inputs, same formula

The formula never used "two", only "one slot per input". With a loss function $L(w_1, \dots, w_n)$ in machine learning, or a temperature $T(x,y,z)$ in physics, $\nabla L$ or $\nabla T$ is a list of $n$ partials. Nudging the inputs by a small distance $t$ in a unit direction $u$ changes the output by about $t\,(\nabla L \cdot u)$, in "output units per unit of input distance". Later units reuse exactly this one formula.

### Worked -> Faded Practice + Misconception Repair

#### Worked example (fully annotated)

**Task:** compute $D_u f$ for $f(x,y) = x^2 y$ at $p = (1,2)$, $u = (3,4)/5$, by both methods.

*Method 1: the limit.*

1. Check $u$ is a unit vector: $|u| = \sqrt{(3/5)^2 + (4/5)^2} = \sqrt{9/25 + 16/25} = 1$. ✔ (Without this, $t$ would not mean distance.)
2. Compute $f(p+tu)$ by substitution and expansion (Step A): $2 + 3.2t + 1.68t^2 + 0.288t^3$.
3. Subtract $f(p) = 2$ and divide by $t$: $3.2 + 1.68t + 0.288t^2$.
4. Let $t \to 0$: every term containing $t$ vanishes, leaving $3.2$.

*Method 2: the gradient.*

1. Partials, treating the other variable as a constant: $f_x = 2xy$ and $f_y = x^2$.
2. Evaluate at $(1,2)$: $\nabla f = (4,1)$.
3. Dot with $u$: $4\cdot\tfrac35 + 1\cdot\tfrac45 = \tfrac{12}{5} + \tfrac45 = \tfrac{16}{5} = 3.2$. ✔ Both methods agree.

#### Faded example

> [!question] Faded Step  
> Let $f(x,y) = x y^2$, $p = (2,1)$, and $u = (-3,4)/5$.  
> (a) Confirm $|u| = 1$. (b) Find $\nabla f(p)$. (c) Compute $D_u f(p)$ with the gradient. (d) Verify with the limit by expanding $f(2 - 0.6t,\; 1 + 0.8t)$.
>
> > [!check]- Answer & Why  
> > (a) $\sqrt{9/25 + 16/25} = 1$ ✔ (a negative component is fine; only the norm matters).  
> > (b) $f_x = y^2 = 1$ and $f_y = 2xy = 4$, so $\nabla f = (1, 4)$.  
> > (c) $D_u f = 1\left(-\tfrac35\right) + 4\left(\tfrac45\right) = \tfrac{-3+16}{5} = 2.6$.  
> > (d) $(1+0.8t)^2 = 1 + 1.6t + 0.64t^2$, so  
> > $f = (2-0.6t)(1+1.6t+0.64t^2) = 2 + 2.6t + 0.32t^2 - 0.384t^3$.  
> > Subtract $f(p)=2$, divide by $t$: $2.6 + 0.32t - 0.384t^2 \to 2.6$ ✔.  
> > The negative component of $u$ means "walk toward smaller $x$"; the formula handles it automatically because dot products carry signs.

#### Misconception repair

**Misconception 1: "Any direction vector works without normalizing it."**  
Suppose you use $v = (3,4)$ directly. The limit $\lim_{t\to 0} [f(p+tv) - f(p)]/t$ is computed from

$$
f(1+3t,\, 2+4t) = (1+6t+9t^2)(2+4t) = 2 + 16t + 42t^2 + 36t^3,
$$

giving $16$, which equals $\nabla f \cdot v = 12 + 4$. But $16 \ne 3.2$. Here $|v| = 5$, so each unit of $t$ carries you 5 meters, and $16 = 5 \times 3.2$. The unnormalized number is "change per unit of $t$", not "change per meter walked". The derivation failed exactly at step 2, where $\sqrt{h^2+k^2} = |t|\,|v| \ne |t|$. **Fix:** divide $v$ by $|v|$ first.

**Misconception 2: "The gradient lives in graph space."**  
The graph of $f$ consists of 3-entry points $(x, y, z)$, but $\nabla f = (4,1)$ has 2 entries, one per *input*. It is dotted with $u$, a vector in the input plane, and a dot product only exists between lists of the same length. So $\nabla f$ belongs with $u$ in the $(x,y)$ plane (see the diagram), not on the surface. Its entries are slopes (height per meter), so its arrow length is not a distance on the ground. We draw it in the plane to show which input slots it has.

**Boundary condition: the formula needs differentiability, not just existing partials.**  
Let $f(x,y) = \dfrac{x^2y}{x^2+y^2}$ for $(x,y)\neq(0,0)$ and $f(0,0)=0$. Along each axis $f$ is identically $0$, so $f_x(0,0) = f_y(0,0) = 0$ and $\nabla f(0,0) = (0,0)$. Both partials exist, so the formula would predict $D_u f = 0$ in every direction. Directly, for $u = (u_1,u_2)$:

$$
\frac{f(tu_1, tu_2) - 0}{t} = \frac{t^3 u_1^2 u_2}{t^2 \cdot t} = u_1^2 u_2 .
$$

For $u = (1,1)/\sqrt2$ this is $\tfrac{1}{2\sqrt2} \approx 0.354 \ne 0$. The formula fails, so this $f$ is not differentiable at the origin: no single tangent plane fits. Having partials is not enough. The safe condition is that the partials exist and are *continuous* near the point.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why $u$ must be a unit vector in the definition of $D_u f$, and point to the exact step of the derivation where it is used. Then say what $\nabla f\cdot v$ equals for a non-unit $v$ in terms of $D_u f$.
>
> > [!check]- Answer & Why  
> > The definition divides the change in $f$ by $t$ and wants the answer to mean "change per unit of distance walked." That is true only when walking "$t$" moves you exactly distance $t$, i.e. $|u| = 1$. In derivation step 2, $\sqrt{h^2+k^2} = |t|\,|u|$ equals $|t|$ only then; this is also what lets differentiability (error small relative to step length) imply $E/t \to 0$. For a non-unit $v$, the step length is $|t||v|$, so the limit becomes $\nabla f \cdot v = |v|\,D_{v/|v|} f$: the rate per meter, inflated by $|v|$.

> [!question] Exit Check 2: Novel application  
> Let $f(x,y) = x^2 - xy$ at $p = (2, 1)$. You want the rate of change in the direction of the vector $(12, 5)$. (a) Find $\nabla f(p)$. (b) Build the correct unit vector $u$. (c) Compute $D_u f(p)$. (d) State what the raw value $\nabla f\cdot(12,5)$ is and why it would be wrong as a rate per unit distance. (e) Verify (c) with the limit.
>
> > [!check]- Answer & Why  
> > (a) $f_x = 2x - y = 3$ and $f_y = -x = -2$, so $\nabla f = (3, -2)$.  
> > (b) $|(12,5)| = \sqrt{144+25} = 13$, so $u = (12,5)/13$.  
> > (c) $D_u f = 3\cdot\tfrac{12}{13} + (-2)\cdot\tfrac{5}{13} = \tfrac{36-10}{13} = \tfrac{26}{13} = 2$.  
> > (d) $\nabla f \cdot (12,5) = 36 - 10 = 26 = 13 \times 2$: it overstates the rate by the factor $|v| = 13$, because it counts change per unit of $t$ while each $t$ moves 13 units of distance.  
> > (e) With $s = t/13$: $f(2+12s,\, 1+5s) = (2+12s)^2 - (2+12s)(1+5s) = 2 + 26s + 84s^2$. In terms of $t$ this is $2 + 2t + \tfrac{84}{169}t^2$. Subtract $2$, divide by $t$: $2 + \tfrac{84}{169}t \to 2$ ✔.

### Retention Anchors

**Core primitives**

- $\nabla f = (f_x, f_y)$, one partial per input; it lives in the input plane alongside direction vectors.
- $D_u f(p) = \lim_{t\to 0} [f(p+tu) - f(p)]/t$ with $|u| = 1$: the slope of the cross-section of the surface along the line through $p$ in direction $u$ (a one-variable derivative $g'(0)$).
- $D_u f = \nabla f \cdot u$: one gradient, computed once, gives the rate in every direction.

**Causal edges**

- Differentiability (error small relative to step length) $\Rightarrow$ the tangent-plane approximation is valid along *every* line through $p$ $\Rightarrow$ $D_u f = \nabla f\cdot u$.
- $|u| = 1$ $\Rightarrow$ $t$ is distance walked $\Rightarrow$ the step length in the error condition equals $|t|$ $\Rightarrow$ $E/t \to 0$.
- $u = (1,0)$ or $(0,1)$ recovers $f_x$ or $f_y$: partials are special directional derivatives.
- Non-unit $v$ $\Rightarrow$ $\nabla f\cdot v = |v|\,D_{v/|v|}f$, so always normalize first.

**Boundary conditions**

- Existing partials alone are not enough; the counterexample $x^2y/(x^2+y^2)$ at the origin has $\nabla f = (0,0)$ yet nonzero directional derivatives.
- Continuous partials near $p$ suffice for differentiability, so the formula is safe for ordinary polynomial, exponential, and trigonometric formulas away from their singular points.
- The gradient is a vector in the *input* space with one entry per input, not an arrow on the graph.
