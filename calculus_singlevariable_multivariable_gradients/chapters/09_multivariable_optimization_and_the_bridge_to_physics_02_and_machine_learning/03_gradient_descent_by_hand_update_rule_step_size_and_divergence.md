## Gradient descent by hand: update rule, step size, and divergence

### Advance Organizer

**Position:** Chapter 9 of 10, Unit 51 of 54. You can already find the bottom of a simple surface by solving $\nabla f = 0$. This unit reaches a bottom by **taking repeated small steps**, which helps when that equation is too hard to solve.

**Three refreshers**

- **Steepest descent:** the gradient $\nabla f$ (the list of partial derivatives) points uphill fastest, so $-\nabla f$ points downhill fastest at the point where you stand.
- **Critical points:** a point with $\nabla f = 0$ can be a minimum, a maximum, or a saddle (up in one direction, down in another), and the Hessian test (second partials) helps tell them apart.
- **Limits of powers:** if $|r| < 1$, then $r^n \to 0$ as $n \to \infty$.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Step size $\eta$ (Greek "eta") | A positive number you choose that scales each step |
| Iterate | One of the points visited, in order |
| Converge | The points settle toward one point |
| Diverge | The points fail to settle; in the main cases here they run away |
| Quadratic bowl | A surface such as $x^2 + 3y^2$, built from squares, with one lowest point |

> [!question] Entry Prediction  
> Let $f(x,y) = x^2 + 3y^2$ and start at $(5,5)$. You step against the gradient three times. Which step size gives the **lowest** $f$ afterward: $\eta = 0.1$, $\eta = 0.3$, or $\eta = 0.4$? Write down your choice and one reason.

> [!check]- Answer & Why  
> $\eta = 0.1$ wins. After three steps, $f$ is about $6.86$ for $\eta=0.1$, about $19.76$ for $\eta=0.3$, and about $564.72$ for $\eta = 0.4$.
>
> **Why:** a long step can jump across the valley and land on the opposite wall. If it lands higher than where it started, the next gradient is bigger, so the next jump is bigger still.

---

### Concrete-to-Abstract Model

#### One step, by hand

Take $f(x,y) = x^2 + 3y^2$. Picture a valley that is three times as steeply curved in the $y$ direction as in the $x$ direction. You stand at $(5,5)$, where $f = 100$.

1. **Partials:** $f_x = 2x$ and $f_y = 6y$.
2. **Gradient here:** $\nabla f(5,5) = (10, 30)$.
3. **Choose a step size:** $\eta = 0.1$.
4. **Step against the gradient:** $(5,5) - 0.1\,(10,30) = (4, 2)$.
5. **New height:** $f(4,2) = 16 + 12 = 28$.

Repeating this is called **gradient descent**:

$$
\mathbf{x}_{\text{new}} = \mathbf{x} - \eta\,\nabla f(\mathbf{x})
$$

Here $\mathbf{x}$ means the whole point, $(x,y)$. The gradient must be **recomputed at every new point**.

#### Why the minus sign works, and why step length matters

Call the step $\mathbf{h} = -\eta\nabla f$. The linear approximation (the tangent plane) predicts

$$
\text{change in } f \approx \nabla f\cdot\mathbf{h} = -\eta\,|\nabla f|^2 \le 0
$$

So the tangent plane always predicts "down" when $\eta>0$ and $\nabla f \neq 0$. But the real surface curves upward away from that plane. For this $f$, expanding the squares gives the exact change:

$$
f(x+h_1,\,y+h_2) - f(x,y) = \underbrace{2x\,h_1 + 6y\,h_2}_{\text{tangent plane: downhill}} + \underbrace{h_1^2 + 3h_2^2}_{\text{curvature: uphill}}
$$

At $(5,5)$, where $|\nabla f|^2 = 10^2 + 30^2 = 1000$:

| $\eta$ | Plane predicts | Curvature adds back | Actual change | New $f$ |
| --- | --- | --- | --- | --- |
| $0.1$ | $-100$ | $+28$ | $-72$ | $28$ |
| $0.3$ | $-300$ | $+252$ | $-48$ | $52$ |
| $0.4$ | $-400$ | $+448$ | $+48$ | $148$ |

The downhill term grows like $\eta$, but the uphill term grows like $\eta^2$. A long enough step lets curvature win.

#### The picture

The ovals are **level curves**: all points on one oval have the same height.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 400" width="100%" role="img" aria-label="Level curves of x squared plus 3 y squared with two descent paths">  
<title>Descent paths on level curves (svg_diagram)</title>  
<g fill="none" stroke="`#888888`" stroke-width="1">  
<ellipse cx="300" cy="190" rx="260" ry="150.1" />  
<ellipse cx="300" cy="190" rx="187.5" ry="108.3" />  
<ellipse cx="300" cy="190" rx="137.6" ry="79.4" />  
<ellipse cx="300" cy="190" rx="90.7" ry="52.3" />  
</g>  
<polyline points="430,60 352,294 320.8,106.8 308.3,256.6" fill="none" stroke="`#e8710a`" stroke-width="2.5" stroke-dasharray="7 4" />  
<polyline points="430,60 404,138 383.2,169.2 366.6,181.7" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<g fill="`#e8710a`"><circle cx="352" cy="294" r="4" /><circle cx="320.8" cy="106.8" r="4" /><circle cx="308.3" cy="256.6" r="4" /></g>  
<g fill="`#2f7ed8`"><circle cx="404" cy="138" r="4" /><circle cx="383.2" cy="169.2" r="4" /><circle cx="366.6" cy="181.7" r="4" /></g>  
<circle cx="430" cy="60" r="5" fill="`#888888`" />  
<circle cx="300" cy="190" r="4" fill="`#888888`" />  
<g font-size="13" fill="`#888888`">  
<text x="438" y="55">start (5,5)</text>  
<text x="262" y="186">min</text>  
<text x="548" y="186">f=100</text>  
</g>  
<g font-size="13">  
<text x="40" y="372" fill="`#2f7ed8`">Solid: η = 0.1, stays on one side</text>  
<text x="330" y="372" fill="`#e8710a`">Dashed: η = 0.3, zig-zags</text>  
<text x="40" y="392" fill="`#888888`">Level curves of x² + 3y² (svg_diagram)</text>  
</g>  
</svg>

Notice that $-\nabla f$ at $(5,5)$ is $(-10,-30)$, while the direction to the minimum is $(-5,-5)$. **Steepest descent is perpendicular to the level curve. It usually does not point at the bottom.**

#### The pattern: each coordinate has its own multiplier

Write the bowl in general form, with $a>0$ and $b>0$:

$$
f = \tfrac12\,(a x^2 + b y^2)
$$

The $\tfrac12$ makes the second derivatives come out clean: $f_{xx} = a$ and $f_{yy} = b$. So $a$ and $b$ are the **curvatures** along the two axes. For $x^2+3y^2$, $a=2$ and $b=6$.

Now apply one step. Since $f_x = ax$ and $f_y = by$:

$$
x_{\text{new}} = x - \eta a x = (1-\eta a)\,x \qquad y_{\text{new}} = y - \eta b y = (1 - \eta b)\,y
$$

Each step multiplies each coordinate by a fixed number. After $n$ steps:

$$
x_n = (1-\eta a)^n x_0 \qquad y_n = (1-\eta b)^n y_0
$$

The two coordinates never affect each other, because $f$ has no $xy$ term.

#### Deriving the safe range

Let $r = 1 - \eta a$, and suppose $x_0 \neq 0$.

**When does $x_n$ shrink to 0?** We need $|r|<1$:

$$
-1 < 1 - \eta a < 1
$$

Subtract 1 from all three parts:

$$
-2 < -\eta a < 0
$$

Divide by $-a$, which is negative, so both inequalities flip:

$$
0 < \eta < \frac{2}{a}
$$

**What if $|r| > 1$?** Write $|r| = 1 + c$ with $c>0$. The binomial expansion of $(1+c)^n$ starts with $1 + nc$, and all other terms are positive. So $|r|^n \ge 1 + nc$, which grows without limit.

**Both coordinates** must shrink, so we need $\eta < 2/a$ **and** $\eta < 2/b$. The stricter one is set by the larger curvature:

$$
\boxed{\text{converges from every start} \iff 0 < \eta < \dfrac{2}{\max(a,b)}}
$$

For $x^2+3y^2$: $0<\eta<\tfrac{2}{6} = \tfrac13$.

#### What the multiplier does

```mermaid
flowchart TD
    A["Multiplier for one coordinate: r = 1 - eta × curvature, with eta > 0"] --> B{"Where is eta × curvature?"}
    B -->|"between 0 and 1"| C["0 < r < 1: shrinks, same side"]
    B -->|"exactly 1"| D["r = 0: reaches 0 in one step"]
    B -->|"between 1 and 2"| E["-1 < r < 0: shrinks, switches sides"]
    B -->|"exactly 2"| F["r = -1: bounces forever"]
    B -->|"above 2"| G["r < -1: grows, switches sides"]
```

**Zig-zag** means a coordinate changes sign at every step. With $\eta=0.3$, the multipliers are $1-0.6 = 0.4$ for $x$ and $1-1.8 = -0.8$ for $y$. So $x$ slides steadily inward while $y$ jumps from wall to wall.

Very different curvatures make this painful. If $a=2$ and $b=200$, safety requires $\eta < 0.01$. Then the $x$ multiplier $1-2\eta$ is above $0.98$. The steep direction limits the step, and the flat direction crawls.

#### Bridge to Machine Learning and Physics 02

**The chain rule view.** Walk straight along the path $\mathbf r(t) = \mathbf p - t\,\nabla f(\mathbf p)$. Its velocity is $-\nabla f(\mathbf p)$. By the path chain rule, at the starting moment:

$$
\frac{d}{dt} f(\mathbf r(t))\Big|_{t=0} = \nabla f(\mathbf p)\cdot \mathbf r'(0) = -|\nabla f(\mathbf p)|^2
$$

This is the initial downhill rate. One descent step walks this straight line until $t=\eta$, **without re-checking the gradient along the way**.

**Machine Learning** uses the same rule with many variables. The inputs are a model's adjustable numbers $\mathbf w = (w_1,\dots,w_n)$. The function is a **loss** $L(\mathbf w)$, a score of how wrong the model is. The update is $\mathbf w \leftarrow \mathbf w - \eta \nabla L(\mathbf w)$, where the arrow means "replace with". There, $\eta$ is often called the **learning rate**.

**Physics 02** will reuse the two tools practised here: reading a gradient from level curves, and finding rates of change along a path.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: three steps with $\eta = 0.1$

**Goal:** minimize $x^2+3y^2$ from $(5,5)$.

**Check the step size first:** $0.1 < \tfrac13$, so we expect convergence.

| Step | Start point | Gradient $(2x, 6y)$ | Move $-\eta\nabla f$ | New point | New $f$ |
| --- | --- | --- | --- | --- | --- |
| 1 | $(5, 5)$ | $(10, 30)$ | $(-1, -3)$ | $(4, 2)$ | $28$ |
| 2 | $(4, 2)$ | $(8, 12)$ | $(-0.8, -1.2)$ | $(3.2, 0.8)$ | $12.16$ |
| 3 | $(3.2, 0.8)$ | $(6.4, 4.8)$ | $(-0.64, -0.48)$ | $(2.56, 0.32)$ | $6.8608$ |

**Why the moves get shorter:** the surface flattens near the bottom, so the gradient shrinks. $\eta$ stays fixed.

**Independent check with multipliers:** $1 - 0.1(2) = 0.8$ and $1 - 0.1(6) = 0.4$. So $x_3 = 5(0.8)^3 = 2.56$ and $y_3 = 5(0.4)^3 = 0.32$. Both match.

#### Faded Example

> [!question] Complete steps 2 and 3  
> Minimize $x^2+3y^2$ from $(8,4)$ with $\eta = 0.25$. Here $f(8,4) = 112$.
>
> **Step 1 (done):** gradient $(16, 24)$; move $(-4,-6)$; new point $(4,-2)$; $f = 28$.
>
> **Step 2:** gradient $(\_\_, \_\_)$; move $(\_\_, \_\_)$; new point $(\_\_, \_\_)$; $f = \_\_$.
>
> **Step 3:** gradient $(\_\_, \_\_)$; move $(\_\_, \_\_)$; new point $(\_\_, \_\_)$; $f = \_\_$.
>
> Then state both multipliers and say which coordinate zig-zags.

> [!check]- Answer & Why  
> **Step 2:** gradient $(8,-12)$; move $(-2, +3)$; new point $(2, 1)$; $f = 7$.
>
> **Step 3:** gradient $(4, 6)$; move $(-1, -1.5)$; new point $(1, -0.5)$; $f = 1.75$.
>
> **Multipliers:** $1-0.25(2) = 0.5$ for $x$ and $1 - 0.25(6) = -0.5$ for $y$. The $y$ coordinate zig-zags because its multiplier is negative.
>
> **Why $f$ divides by 4 each time:** both coordinates halve in size, and $f$ uses their squares. A zig-zag can still converge quickly.

#### Misconception 1: "A larger step size always converges faster"

Run three steps from $(5,5)$ with five step sizes:

| $\eta$ | Multipliers $(x, y)$ | $f$ after 3 steps | Behavior |
| --- | --- | --- | --- |
| $0.1$ | $(0.8,\ 0.4)$ | $6.86$ | steady |
| $0.25$ | $(0.5,\ -0.5)$ | $1.56$ | zig-zag, fast |
| $0.3$ | $(0.4,\ -0.8)$ | $19.76$ | zig-zag, slower |
| $1/3$ | $(1/3,\ -1)$ | $75.03$ | $y$ bounces between $\pm5$ |
| $0.4$ | $(0.2,\ -1.4)$ | $564.72$ | diverges |

**Repair:** long-run speed is set by the multiplier with the **larger size** $|r|$, the slowest one to shrink. For this bowl, $\eta=0.25$ is best. A smaller $\eta$ leaves the $x$ multiplier above $0.5$. A larger $\eta$ pushes the size of the $y$ multiplier above $0.5$.

**A trap:** at $\eta = 0.35$, the first step goes down (from $100$ to $93$), but the second goes up (to about $110$). The $y$ multiplier is $-1.1$. **One successful step does not prove convergence.**

#### Misconception 2: "Gradient descent always reaches the global minimum"

A **local** minimum is lowest among nearby points. A **global** minimum is lowest everywhere. The gradient only reports the slope where you stand.

**Counterexample A.** Take $g(x) = x^3 - 3x$, so $g'(x) = 3x^2 - 3$. Use $\eta = 0.1$.

- From $x=2$: the iterates are $2 \to 1.1 \to 1.037 \to 1.0144$. They approach $x=1$, where $g=-2$.
- But $g(-3) = -18$ is far lower. In fact $g$ has no global minimum.
- From $x=-2$: the first step goes to $-2.9$, then about $-5.12$, running away downhill.

**Counterexample B (saddle).** Take $s(x,y) = x^2 - y^2$ and start at $(4, 0)$ with $\eta=0.1$. Since $s_y = -2y = 0$, $y$ stays 0 forever. The iterates approach $(0,0)$, a saddle. Start at $(4, 0.001)$ instead, and $y$ is multiplied by $1.2$ each step, so the path eventually leaves.

#### Where the multiplier rule applies

**Exact:** for $\tfrac12(ax^2+by^2)$, at every distance from the minimum.

**Only approximate, near a minimum:** for other smooth functions. In example A, let $e = x - 1$ be the distance from the minimum. Then $g'(1+e) = 6e + 3e^2$, so

$$
e_{\text{new}} = (1-6\eta)\,e - 3\eta e^2
$$

When $e$ is tiny, $e^2$ is much tinier, so the multiplier is nearly $1 - 6\eta$. Here $6 = g''(1)$, the same curvature used in the second-derivative test and quadratic approximation. Near this minimum, $\eta < 2/6$ is the relevant limit. It guarantees nothing for starts far away.

**Not directly covered:** tilted bowls with an $xy$ term, because $x$ and $y$ then affect each other.

---

### Exit Check (Production & Transfer)

Work all three on paper before opening any answer.

> [!question] 1. Explain the cause  
> For $x^2+3y^2$ with $\eta = 0.4$, why does $x$ shrink while $y$ grows? Explain using both the multipliers and the shape of the surface.

> [!check]- Answer & Why  
> **Multipliers:** $x$ gets $1-0.4(2) = 0.2$, which has size below 1. $y$ gets $1 - 0.4(6) = -1.4$, which has size above 1.
>
> **Shape:** the surface curves three times as strongly along $y$. The same $\eta$ is short enough for the gentle direction but too long for the steep one. In $y$, each step passes the bottom and lands farther up the opposite side, where the slope is larger.
>
> A complete answer names **different curvature** and **one shared step size**.

> [!question] 2. Apply it to a new bowl  
> Let $q(x,y) = 5x^2 + y^2$ and start at $(1, 10)$.
>
> a. Derive the range of $\eta$ that converges from every start.  
> b. Take three steps with $\eta = 0.15$, giving each point and value of $q$.  
> c. Say which coordinate zig-zags and why.

> [!check]- Answer & Why  
> **a.** $q = \tfrac12(10x^2 + 2y^2)$, so $a=10$ and $b=2$. The range is $0<\eta<2/10 = 0.2$. Here $x$ is the steep direction.
>
> **b.** The multipliers are $1 - 1.5 = -0.5$ and $1 - 0.3 = 0.7$.
>
| Step | Point | $q$ |
| --- | --- | --- |
| 0 | $(1, 10)$ | $105$ |
| 1 | $(-0.5, 7)$ | $50.25$ |
| 2 | $(0.25, 4.9)$ | $24.3225$ |
| 3 | $(-0.125, 3.43)$ | $11.843025$ |
>
> **c.** $x$ zig-zags because $\eta a = 1.5$ lies between 1 and 2. It still converges because $|-0.5|<1$. The steep direction is not always $y$: check the curvatures each time.

> [!question] 3. Transfer: has it really found the minimum?  
> Let $h(x,y) = x^2 + y^4 - 2y^2$. A run from $(4,0)$ with $\eta = 0.1$ settles toward $(0,0)$.
>
> a. Explain why the run goes there.  
> b. Is $(0,0)$ a minimum? Test it.  
> c. Predict what changes if the start is $(4, 0.01)$.

> [!check]- Answer & Why  
> **a.** $h_y = 4y^3 - 4y$ is zero when $y=0$, so $y$ never moves. Meanwhile $x$ is multiplied by $0.8$ each step.
>
> **b.** No. At $(0,0)$, $h_{xx}=2$, $h_{yy}=-4$, and $h_{xy}=0$. So $D = -8<0$, which means a saddle.
>
> **c.** Now $y_1 \approx 0.014$. Near 0, $y$ grows by about $1+4\eta = 1.4$ per step, so it leaves the saddle. It then settles toward $y=1$, where the local multiplier is $1 - 8\eta = 0.2$. The path heads to $(0,1)$.
>
> Rewriting $h = x^2 + (y^2-1)^2 - 1$ shows that $h \ge -1$. So $(0,1)$ and $(0,-1)$ are both global minima. This conclusion comes from the algebra, not from the descent run.

---

### Retention Anchors

**Core primitives**

- Update: $\mathbf x_{\text{new}} = \mathbf x - \eta\nabla f(\mathbf x)$, with the gradient recomputed each step.
- On $\tfrac12(ax^2+by^2)$: the multipliers are $1-\eta a$ and $1-\eta b$.
- Converges from every start exactly when $0<\eta<2/\max(a,b)$.

**Causal links**

- The tangent plane predicts descent, but curvature can overturn that prediction on a long step.
- $\eta \times \text{curvature} > 1$ makes a coordinate switch sides.
- $\eta \times \text{curvature} > 2$ makes it grow.
- The steepest direction limits $\eta$, which can leave flat directions crawling.

**Boundary conditions**

- The exact multiplier rule needs a bowl with $a,b>0$ and no $xy$ term.
- Special starts can converge outside the safe range. For example, $y_0=0$ removes any restriction coming from $b$.
- For general smooth functions, the rule is only a local guide near a minimum.
- On surfaces with several dips or saddles, settling down does not show that you found the global minimum.

**Next:** Unit ch09.it04 shows how to compute gradients by hand, using the Jacobian chain rule, when a function is built from several smaller steps.
