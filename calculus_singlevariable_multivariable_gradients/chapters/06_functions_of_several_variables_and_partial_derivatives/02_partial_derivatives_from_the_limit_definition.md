## Partial derivatives from the limit definition

### Advance Organizer

**Where you are:** Chapter 6, Functions of several variables, unit 40 of 54.

**What you already have:**

- A function of two variables $f(x, y)$ is a height surface, and freezing one input leaves a one-variable **slice**.
- The derivative at a point is the limit of secant slopes, $\lim_{h\to0}\dfrac{g(a+h)-g(a)}{h}$.
- The derivative as a function obeys the power rule and linearity, so constant factors carry through and sums split.

**Problem solved here:** a quantity often depends on two inputs. The volume of a container depends on its width and its height, and "the rate of change" is unclear until you say *which input is changing*.

**Three new ideas:**

1. The limit definition of a **partial derivative** (a rate of change with respect to one input while the others are held still).
2. The shortcut of treating the other inputs as constants.
3. The geometric meaning as the slope of a slice.

**Our running object:** a tank with a square base of side $x$ meters and height $y$ meters, plus a cube-shaped tank with edge $y$ meters. Their total volume, in cubic meters, is

$$
f(x,y)=x^2y+y^3
$$

---

> [!question] Entry Prediction  
> Right now $x=2$ and $y=1$, so $f=5\ \text{m}^3$. You increase $x$ very slightly and keep $y$ at 1. About how many cubic meters does $f$ gain per meter of increase in $x$?
>
> - **A.** 0, because $y$ is not changing, so it counts as zero
> - **B.** 4
> - **C.** 5, the current value of $f$
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **B.** "Not changing" means $y$ stays at its current value, 1. It does not become 0. With $y=1$ the volume is $x^2+1$, whose slope at $x=2$ is $2\cdot2=4$.
>
> **A** would empty both tanks: at $y=0$ there is no height and no cube. **C** is an amount of volume, not a rate of change.

---

### Concrete-to-Abstract Model

#### Concrete: nudge one input and measure

Keep $y=1$. Change $x$ from 2 to $2+h$, where $h$ is a small nonzero step.

$$
f(2+h,1)=(2+h)^2\cdot1+1^3=5+4h+h^2
$$

$$
\frac{f(2+h,1)-f(2,1)}{h}=\frac{4h+h^2}{h}=4+h
$$

Now start again at $(2,1)$, keep $x=2$, and change only $y$:

$$
f(2,1+h)=4(1+h)+(1+h)^3=5+7h+3h^2+h^3
$$

$$
\frac{f(2,1+h)-f(2,1)}{h}=7+3h+h^2
$$

| Step $h$ (m) | Move only $x$: $4+h$ | Move only $y$: $7+3h+h^2$ |
| --- | --- | --- |
| 1 | 5 | 11 |
| 0.1 | 4.1 | 7.31 |
| 0.01 | 4.01 | 7.0301 |
| 0.001 | 4.001 | 7.003001 |
| settles toward | **4** | **7** |

The same point has two different rates. At $(2,1)$, volume responds more strongly to height than to base side.

#### Representational: two cuts through one surface

On the surface $z=f(x,y)$, holding $y=1$ means cutting vertically, parallel to the $x$-axis. Holding $x=2$ means cutting parallel to the $y$-axis. Each cut exposes an ordinary curve.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img">  
<title>Two slices through the point (2, 1) with their tangent lines (svg_diagram)</title>  
<text x="320" y="16" text-anchor="middle" font-size="13" fill="currentColor">Two slices through the point (2, 1) (svg_diagram)</text>  
<line x1="50" y1="250" x2="305" y2="250" stroke="currentColor" />  
<line x1="50" y1="250" x2="50" y2="40" stroke="currentColor" />  
<path d="M50,230 Q170,230 290,50" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="130" y1="230" x2="290" y2="70" stroke="`#ea580c`" stroke-width="2" />  
<circle cx="210" cy="150" r="5" fill="`#ea580c`" />  
<line x1="210" y1="150" x2="210" y2="250" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="210" y="266" text-anchor="middle" font-size="12" fill="currentColor">x = 2</text>  
<text x="60" y="50" font-size="12" fill="currentColor">freeze y = 1</text>  
<text x="60" y="66" font-size="12" fill="currentColor">z = x² + 1</text>  
<text x="218" y="170" font-size="12" fill="currentColor">slope 4</text>  
<text x="295" y="266" font-size="12" fill="currentColor">x</text>  
<line x1="370" y1="250" x2="625" y2="250" stroke="currentColor" />  
<line x1="370" y1="250" x2="370" y2="40" stroke="currentColor" />  
<path d="M370,250 C450,215.3 530,180.7 610,42" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="430" y1="230.5" x2="574" y2="121.3" stroke="`#ea580c`" stroke-width="2" />  
<circle cx="490" cy="185" r="5" fill="`#ea580c`" />  
<line x1="490" y1="185" x2="490" y2="250" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="490" y="266" text-anchor="middle" font-size="12" fill="currentColor">y = 1</text>  
<text x="380" y="50" font-size="12" fill="currentColor">freeze x = 2</text>  
<text x="380" y="66" font-size="12" fill="currentColor">z = 4y + y³</text>  
<text x="500" y="200" font-size="12" fill="currentColor">slope 7</text>  
<text x="615" y="266" font-size="12" fill="currentColor">y</text>  
</svg>

The two panels use different drawing scales, so compare the slope *numbers*, not how steep the lines look.

#### Abstract: name the invariant

The **partial derivative of $f$ with respect to $x$** at $(a,b)$ is written $\dfrac{\partial f}{\partial x}(a,b)$. The curly $\partial$ is read "partial", and it signals that other inputs exist and are being held fixed.

$$
\frac{\partial f}{\partial x}(a,b)=\lim_{h\to0}\frac{f(a+h,\;b)-f(a,\;b)}{h}
$$

$$
\frac{\partial f}{\partial y}(a,b)=\lim_{h\to0}\frac{f(a,\;b+h)-f(a,\;b)}{h}
$$

Each exists only if its limit exists, with $h$ approaching 0 from both sides.

```mermaid
flowchart TD
    F["Two-input function f(x, y) near the point (a, b)"]
    F -->|"freeze y = b"| G["One-input slice g(x) = f(x, b)"]
    F -->|"freeze x = a"| K["One-input slice k(y) = f(a, y)"]
    G -->|"ordinary derivative at a"| PX["∂f/∂x at (a, b) equals g'(a)"]
    K -->|"ordinary derivative at b"| PY["∂f/∂y at (a, b) equals k'(b)"]
```

**The invariant:** exactly one input moves. A partial derivative is an ordinary derivative of a slice. Substitute $g(x)=f(x,b)$ into the first limit and it becomes the definition of $g'(a)$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1A: both partials from the limit

Now let the point $(x,y)$ be general.

**With respect to $x$:**

| Step | Algebra | Why |
| --- | --- | --- |
| 1. Move only $x$ | $f(x+h,y)=(x+h)^2y+y^3$ | Every $x$ becomes $x+h$; $y$ is untouched |
| 2. Expand | $x^2y+2xyh+yh^2+y^3$ | Expose the terms containing $h$ |
| 3. Subtract $f(x,y)$ | $2xyh+yh^2$ | Keep only the *change*; $y^3$ cancels |
| 4. Divide by $h\neq0$ | $2xy+yh$ | Change per unit step |
| 5. Let $h\to0$ | $\dfrac{\partial f}{\partial x}=2xy$ | $x$ and $y$ stay fixed; only $h$ moves |

**With respect to $y$:**

| Step | Algebra | Why |
| --- | --- | --- |
| 1. Move only $y$ | $f(x,y+h)=x^2(y+h)+(y+h)^3$ | **Both** places containing $y$ change |
| 2. Expand | $x^2y+x^2h+y^3+3y^2h+3yh^2+h^3$ | Binomial expansion of the cube |
| 3. Subtract $f(x,y)$ | $x^2h+3y^2h+3yh^2+h^3$ | The original terms cancel |
| 4. Divide by $h\neq0$ | $x^2+3y^2+3yh+h^2$ | Change per unit step |
| 5. Let $h\to0$ | $\dfrac{\partial f}{\partial y}=x^2+3y^2$ | Terms still containing $h$ vanish |

At $(2,1)$ these give $4$ and $7$, matching the table above.

#### Worked Example 1B: the shortcut

Since a frozen input is just a number, the one-variable rules apply directly.

| Term | For $\partial/\partial x$ ($y$ frozen) | For $\partial/\partial y$ ($x$ frozen) |
| --- | --- | --- |
| $x^2y$ | $y$ is a constant **factor**: $2x\cdot y$ | $x^2$ is a constant **factor**: $x^2\cdot1$ |
| $y^3$ | constant **term**: $0$ | power rule: $3y^2$ |
| Total | $2xy$ | $x^2+3y^2$ |

A constant factor stays and multiplies. A constant term has no change, so its derivative is 0.

#### Read the answers with units

Both rates are in $\text{m}^3$ of volume per meter of input. The geometry shows where they come from, taking $h>0$.

- **Widen the base by $h$.** The square tank gains two side slabs of volume $xyh$ each and a thin corner post of volume $yh^2$. Per meter this is $2xy+yh$. The corner's contribution vanishes, like the corner term in the product rule.
- **Raise $y$ by $h$.** The square tank gains a top slab of volume $x^2h$. The cube gains three face slabs of volume $y^2h$ each, plus smaller edge and corner pieces that vanish in the limit. The result is $x^2+3y^2$.

#### Worked Example 2: a bridge to machine learning

A model predicts an output as $w\cdot 2+b$ from the data value 2. The correct output is 7. The adjustable numbers are $w$ (the *weight*, a multiplier) and $b$ (the *bias*, an added offset). The squared error, called the *loss*, is

$$
L(w,b)=(2w+b-7)^2
$$

Let $r=2w+b-7$ be the miss, so $L=r^2$.

**Limit first, for $w$:** replacing $w$ by $w+h$ turns $r$ into $r+2h$. Then

$$
\frac{(r+2h)^2-r^2}{h}=\frac{4rh+4h^2}{h}=4r+4h\;\longrightarrow\;4r
$$

**Shortcut check:** by the chain rule (outer square, inner $r$),

$$
\frac{\partial L}{\partial w}=2r\cdot2=4r,\qquad\frac{\partial L}{\partial b}=2r\cdot1=2r
$$

At $w=1,\ b=1$ the miss is $r=-4$, so the partials are $-16$ and $-8$. Increasing either number slightly, with the other fixed, *reduces* the loss. The loss is initially twice as sensitive to $w$ as to $b$, because $w$ is multiplied by the data value 2.

Physics and machine learning both use these one-input rates as raw ingredients. This unit stops at computing and reading them; combining them comes later.

#### Faded Example

> [!question] Complete the missing steps  
> Let $f(x,y)=xy^2+3x^2$. The start of $\partial f/\partial y$ is done:
>
> $$
> f(x,y+h)=x(y+h)^2+3x^2=xy^2+2xyh+xh^2+3x^2
> $$
>
> 1. Subtract $f(x,y)$.
> 2. Divide by $h$.
> 3. Take the limit.
> 4. Find $\partial f/\partial x$ by the shortcut, saying what each term does.

> [!check]- Answer & Why
>
> 1. $2xyh+xh^2$. The term $3x^2$ cancels because it does not involve the moving input $y$.
> 2. $2xy+xh$, valid because $h\neq0$ in the quotient.
> 3. $\partial f/\partial y=2xy$, since $xh\to0$.
> 4. $\partial f/\partial x=y^2+6x$. In $xy^2$, $y^2$ is a constant factor multiplying $x$, so the term gives $y^2$. The term $3x^2$ now *does* vary and gives $6x$.

#### Misconception Repair 1: "frozen means zero"

**Claim:** "For $\partial/\partial x$, set $y=0$."

**Test it:** in our tank function, $f(x,0)=0$ for every $x$, so this method always reports a slope of 0. The measured rate at $(2,1)$ was 4.

**Repair:** differentiate first with $y$ held at an arbitrary value, then substitute the point's actual $y$. Zero is correct only if the point really has $y=0$.

#### Misconception Repair 2: "both partials exist, so the surface is unbroken"

In one variable, you showed that differentiable implies continuous. It is tempting to think two partials give the same guarantee.

Define a "cross-shaped floor":

$$
c(x,y)=\begin{cases}0 & \text{if } x=0 \text{ or } y=0\\ 1 & \text{otherwise}\end{cases}
$$

**Along the axes** the floor is flat at height 0:

$$
\frac{\partial c}{\partial x}(0,0)=\lim_{h\to0}\frac{c(h,0)-c(0,0)}{h}=\lim_{h\to0}\frac{0-0}{h}=0
$$

The same calculation gives $\partial c/\partial y(0,0)=0$.

**Along the diagonal**, $c(t,t)=1$ for every $t\neq0$, however close to 0.

For two inputs, *continuous* means that outputs approach $c(0,0)$ as inputs approach $(0,0)$ **from any direction**. The diagonal outputs stay at 1 while $c(0,0)=0$, so $c$ is not continuous there.

**Why the old proof does not carry over:** multiplying the quotient by $h$ shows that $c(h,0)\to c(0,0)$. It controls movement along an axis and says nothing about diagonal movement.

This also rules out a **tangent plane** (a flat sheet hugging a surface closely in every direction, made precise later). A flat sheet through height 0 at the origin cannot closely hug diagonal points that remain 1 unit above it.

#### Boundary: what one partial cannot tell you

At $(2,1)$ in the tank function, increase *both* inputs by $h$:

$$
f(2+h,1+h)=5+11h+8h^2+2h^3
$$

The rate per meter added to each input is therefore $11$. Neither partial alone ($4$ or $7$) describes this motion. Here the two happen to add to 11, but the cross-shaped floor shows that axis information cannot always predict diagonal behavior. The conditions for combining partials have not been established yet.

> [!question] Can one partial exist while the other fails?  
> For $p(x,y)=\lvert x\rvert+y$, predict whether each partial exists at $(0,0)$, then test with the limit.

> [!check]- Answer & Why  
> For $x$: the quotient is $\lvert h\rvert/h$, which is $+1$ for $h>0$ and $-1$ for $h<0$. The one-sided limits disagree, so $\partial p/\partial x$ does not exist. This is the corner failure you met earlier.
>
> For $y$: the quotient is $h/h=1$, so $\partial p/\partial y=1$. Each partial must be tested separately. Note that $p$ is still continuous, so continuity does not guarantee partials either.

---

### Exit Check (Production & Transfer)

Work on paper with the material above hidden.

> [!question] 1. Produce from the definition  
> For $g(x,y)=x^2y^2+5y$, derive both partials from the limit. Then verify them by the shortcut.

> [!check]- Answer & Why  
> **In $x$:**
>
> $$
> \frac{(x+h)^2y^2+5y-(x^2y^2+5y)}{h}=2xy^2+hy^2\to 2xy^2
> $$
>
> The term $5y$ cancels because $y$ is frozen.
>
> **In $y$:**
>
> $$
> \frac{x^2(y+h)^2+5(y+h)-(x^2y^2+5y)}{h}=2x^2y+x^2h+5\to 2x^2y+5
> $$
>
> Here $x^2$ is a constant factor, and both terms vary with $y$.
>
> **Shortcut:** $\partial g/\partial x=2x\cdot y^2+0$ and $\partial g/\partial y=x^2\cdot 2y+5$. Both agree.

> [!question] 2. Transfer to physics  
> Kinetic energy (energy of motion) is $K(m,v)=\tfrac12mv^2$, with mass $m$ in kilograms, speed $v$ in meters per second, and $K$ in joules (J, the unit of energy).
>
> - (a) Derive $\partial K/\partial v$ from the limit, and find $\partial K/\partial m$ by the shortcut.
> - (b) Evaluate both at $m=2$, $v=3$, with units.
> - (c) Does raising both $m$ and $v$ by 1 raise $K$ by the sum of those two numbers? Compute and explain.

> [!check]- Answer & Why  
> **(a)**
>
> $$
> \frac{\tfrac12m(v+h)^2-\tfrac12mv^2}{h}=mv+\tfrac12mh\to mv
> $$
>
> So $\partial K/\partial v=mv$. With $v$ frozen, $\tfrac12v^2$ is a constant factor of $m$, so $\partial K/\partial m=\tfrac12v^2$.
>
> **(b)** $\partial K/\partial v=6$ J per (m/s). $\partial K/\partial m=4.5$ J per kg.
>
> **(c)** No. $K(2,3)=9$ J and $K(3,4)=24$ J, a gain of 15 J, while $6+4.5=10.5$. The partials are instantaneous rates at $(2,3)$, each with the other input fixed. A step of size 1 is not tiny, the rates change along the way, and both inputs are moving.

> [!question] 3. Explain and refute  
> Let $q(x,y)=\dfrac{xy}{x^2+y^2}$ away from the origin, and $q(0,0)=0$. A classmate says: "Both partials at the origin are 0, so $q$ must be close to 0 near the origin." Check the premise, then judge the conclusion.

> [!check]- Answer & Why  
> **The premise is true.** $q(h,0)=0$ and $q(0,h)=0$, so both difference quotients are 0 and both partials equal 0.
>
> **The conclusion is false.** For $t\neq0$,
>
> $$
> q(t,t)=\frac{t^2}{2t^2}=\frac12
> $$
>
> Points arbitrarily near the origin on the diagonal have height $\tfrac12$, so $q$ is not continuous there. Partials sample behavior only along lines parallel to the axes.

**Readiness gate:** move on when you can do all three unaided and can also reproduce $2xy$ and $x^2+3y^2$ for $x^2y+y^3$ from the limit. If question 1 stalls, redo Worked Example 1A. If question 3 stalls, redraw the axis path and the diagonal path for the cross-shaped floor.

---

### Retention Anchors

**Core primitives**

- $\partial f/\partial x$: move $x$, hold every other input at its current value.
- $\partial f/\partial y$: move $y$, hold every other input at its current value.
- Units: output units per unit of the moving input.

**Causal edges**

- Freeze one input → get a one-variable slice → its derivative is the partial.
- Frozen input as a factor → it stays.
- Frozen quantity as a separate term → it differentiates to 0.

**Boundary conditions**

- A partial exists only if its two-sided limit exists.
- A partial describes change along one axis, not motion in both inputs together.
- Two existing partials do **not** guarantee continuity or a tangent plane.

**Recall sentence:** *One input moves, the others hold, and the answer is the slope of that slice.*
