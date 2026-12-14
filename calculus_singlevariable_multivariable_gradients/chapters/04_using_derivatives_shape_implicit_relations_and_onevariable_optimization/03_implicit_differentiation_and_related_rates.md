## Implicit differentiation and related rates

### Advance Organizer

**Goal.** Find slopes and rates when quantities are tied together by an equation that you have not solved (or cannot easily solve) for one of them.

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Relation** | An equation linking variables | $x^2+y^2=25$ |
| **Implicit** | $y$ is pinned down by the relation but not written as $y=\dots$ | The circle above |
| **Explicit** | $y$ is written alone on one side | $y=\sqrt{25-x^2}$ |
| **Related rates** | Rates of change (per unit time) of linked quantities | Two ends of a sliding ladder |

**Prerequisite refreshers**

- **Chain rule:** $\dfrac{d}{dx}f(g(x)) = f'(g(x))\cdot g'(x)$, so rates multiply from the outer layer to the inner layer.
- **Derivative notation:** $y'$, short for $dy/dx$, is the instantaneous rate of $y$ per unit of $x$; the power rule and linearity let you differentiate term by term.

**Use this procedure when** an equation holds along a whole curve, or at every instant of a time interval, and you need one rate from the others.

> [!question] Entry Prediction
>
> 1. Let $y=3x$. Is $\dfrac{d}{dx}(y^2)$ equal to $2y$?
> 2. A 5 m ladder leans on a wall. Its bottom is pulled away at a constant 0.5 m/s. Does the top also slide down at a constant speed?

> [!check]- Answer & Why
>
> 1. **No.** $y^2=9x^2$, whose derivative is $18x$. But $2y=6x$. The missing factor is $3=y'$. The expression $2y$ is the rate of $y^2$ **per unit of $y$**, not per unit of $x$.
> 2. **No.** The ladder's length links the two speeds through the current position. The top moves faster and faster as the ladder flattens, as computed below.

---

### Conceptual Why + Worked Example

#### Part A: Slope of a circle at (3, 4)

The circle $x^2+y^2=25$ is not the graph of one function: $x=3$ gives both $y=4$ and $y=-4$. Near $(3,4)$, however, the top arc **is** a function. Measure its slope numerically first, using $y=\sqrt{25-x^2}$.

| Step $h$ | $y$ at $x=3+h$ | Secant slope $(y-4)/h$ |
| --- | --- | --- |
| 0.1 | 3.923009 | −0.7699 |
| 0.01 | 3.992480 | −0.7520 |
| 0.001 | 3.999250 | −0.7502 |

The slopes settle toward $-3/4$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 410 300" width="410" role="img">  
<title>Circle with tangents at (3,4) and (5,0) (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="20" y1="150" x2="290" y2="150" opacity="0.4" />  
<line x1="150" y1="20" x2="150" y2="285" opacity="0.4" />  
<circle cx="150" cy="150" r="110" />  
<line x1="150" y1="150" x2="216" y2="62" />  
<line x1="156" y1="17" x2="292" y2="119" stroke-width="2.5" />  
<path d="M210 70 L218 76 L224 68" />  
<line x1="260" y1="95" x2="260" y2="210" stroke-dasharray="5 4" />  
</g>  
<g fill="currentColor" font-size="13">  
<circle cx="216" cy="62" r="4" />  
<circle cx="260" cy="150" r="4" />  
<text x="228" y="55">(3, 4): slope −3/4</text>  
<text x="266" y="205">(5, 0): vertical</text>  
<text x="160" y="105">radius</text>  
</g>  
</svg>

#### Why you may differentiate both sides

On the top arc, $y$ is some function $y(x)$, and $x^2+y(x)^2$ equals $25$ for **every** $x$ near 3. Two functions that agree on a whole interval have identical difference quotients:

$$
\frac{L(x+h)-L(x)}{h}=\frac{R(x+h)-R(x)}{h}
$$

Their limits, the derivatives, are therefore equal. An equation true at only **one** point does not qualify: $x^2=4$ holds at $x=2$, but differentiating it gives the false statement $4=0$.

#### Why $y^2$ produces $2y\,y'$

Factor the difference quotient as a difference of squares:

$$
\frac{y(x+h)^2-y(x)^2}{h}=\underbrace{\frac{y(x+h)-y(x)}{h}}_{\to\,y'(x)}\cdot\underbrace{\big(y(x+h)+y(x)\big)}_{\to\,2y(x)}
$$

The second limit uses continuity, which follows from differentiability. So $\dfrac{d}{dx}(y^2)=2y\,y'$. This is the chain rule: the outer layer is "square", the inner layer is $y(x)$.

#### Worked solution

| Step | Algebra | Reason |
| --- | --- | --- |
| 1. Check the point | $3^2+4^2=25$ | A slope only makes sense on the curve. |
| 2. Differentiate both sides in $x$ | $2x+2y\,y'=0$ | $y$ depends on $x$; the constant 25 has rate 0. |
| 3. Isolate $y'$ | $y'=-\dfrac{x}{y}$, for $y\neq0$ | Dividing by zero is not allowed. |
| 4. Substitute | $y'=-\dfrac{3}{4}$ | Values go in after differentiating. |

**Two independent checks**

- **Explicit route:** $\dfrac{d}{dx}(25-x^2)^{1/2}=\dfrac{-2x}{2\sqrt{25-x^2}}=-\dfrac{x}{\sqrt{25-x^2}}$, which is $-\tfrac34$ at $x=3$.
- **Geometry:** the tangent direction $(4,-3)$ and radius $(3,4)$ have dot product $12-12=0$, so they are perpendicular.

**Spiral link.** You have used this method before. From $y=\ln x$, write $e^y=x$, differentiate to get $e^y\,y'=1$, and solve: $y'=1/e^y=1/x$.

#### Part B: The sliding ladder

The bottom of a 5 m ladder is $x=3$ m from the wall and moving away at 0.5 m/s. How fast is the top moving?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 280" width="440" role="img">  
<title>Sliding ladder with horizontal and vertical rates (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<line x1="160" y1="30" x2="160" y2="240" />  
<line x1="160" y1="240" x2="420" y2="240" />  
<line x1="160" y1="80" x2="280" y2="240" stroke-width="4" />  
<line x1="286" y1="226" x2="336" y2="226" />  
<line x1="146" y1="85" x2="146" y2="130" />  
</g>  
<g fill="currentColor" font-size="13">  
<path d="M346 226 L334 220 L334 232 Z" />  
<path d="M146 140 L140 128 L152 128 Z" />  
<text x="292" y="214">dx/dt = +0.5 m/s</text>  
<text x="136" y="112" text-anchor="end">dy/dt = ?</text>  
<text x="205" y="260">x = 3 m</text>  
<text x="100" y="175">y = 4 m</text>  
<text x="228" y="150">5 m</text>  
</g>  
</svg>

**Concrete estimate.** Advance time slightly and recompute the height $y=\sqrt{25-x^2}$.

| Time elapsed | $x$ | $y$ | Average rate of $y$ (m/s) |
| --- | --- | --- | --- |
| 0.1 s | 3.05 | 3.962007 | −0.3799 |
| 0.01 s | 3.005 | 3.996245 | −0.3755 |

**Exact method.** Now $x$ and $y$ are both functions of time $t$, so **each** carries its own time rate.

| Step | Algebra | Reason |
| --- | --- | --- |
| 1. Relation true at every instant | $x^2+y^2=25$ | Pythagorean theorem; the length never changes. |
| 2. Differentiate in $t$ | $2x\dfrac{dx}{dt}+2y\dfrac{dy}{dt}=0$ | Chain rule on both changing quantities. |
| 3. Find values at the instant | $x=3,\ y=4,\ \dfrac{dx}{dt}=0.5$ | $y=\sqrt{25-9}$. |
| 4. Substitute | $3+8\dfrac{dy}{dt}=0$ | Safe now that the rates exist in the equation. |
| 5. Solve and interpret | $\dfrac{dy}{dt}=-0.375$ m/s | Negative means the height is decreasing. |

The two parts agree: $\dfrac{dy/dt}{dx/dt}=\dfrac{-0.375}{0.5}=-\dfrac34$, the circle's slope.

**Refuting "substitute first."** Putting $x=3$ into the relation before differentiating declares that $x$ is *always* 3.

```mermaid
flowchart TD
    A["True at every instant: x² + y² = 25"] --> B["Differentiate in t: 2x·dx/dt + 2y·dy/dt = 0"]
    B --> C["Substitute: x = 3, y = 4, dx/dt = 0.5"]
    C --> D["dy/dt = -0.375 m/s"]
    A -. "wrong order" .-> E["Substitute x = 3 first: 9 + y² = 25"]
    E --> F["Differentiate: 2y·dy/dt = 0"]
    F --> G["dy/dt = 0: top frozen, which is false"]
```

A true constant, such as the ladder length, may be substituted at any time. A changing quantity must wait.

#### Bridge: the gradient (preview for Physics 02 and Machine Learning)

Name the left side $F(x,y)=x^2+y^2$.

- Differentiate in $x$ while holding $y$ fixed: $2x$. This is a **partial derivative**, written $\partial F/\partial x$.
- Holding $x$ fixed gives $\partial F/\partial y=2y$.
- The pair $\nabla F=(2x,\,2y)$ is the **gradient**.

Step 2 of the ladder solution is then a dot product:

$$
\frac{dF}{dt}=2x\frac{dx}{dt}+2y\frac{dy}{dt}=\nabla F\cdot\left(\frac{dx}{dt},\frac{dy}{dt}\right)
$$

At the ladder instant, $(6,8)\cdot(0.5,-0.375)=3-3=0$. While $F$ stays constant, the gradient is perpendicular to the velocity of the point $(x,y)$. In machine learning, $F$ may measure a model's error and $(x,y)$ its adjustable numbers; the same dot product gives how fast the error changes. The general two-variable chain rule will be derived later.

---

### Faded Example

> [!question] F1: Slope with a product term  
> Curve: $x^2+xy+y^2=7$, point $(1,2)$.
>
> 1. Point check: $1+2+4=7$.
> 2. Differentiate: $2x+\big[\,①\,\big]+2y\,y'=0$, where ① is the derivative of $xy$.
> 3. Collect: $\big[\,②\,\big]\,y'=-(2x+y)$.
> 4. Evaluate: $y'=\big[\,③\,\big]$.
> 5. Tangent line: $\big[\,④\,\big]$.

> [!check]- Answer & Why
>
> - ① $y+x\,y'$. Both factors depend on $x$, so the product rule applies.
> - ② $x+2y$. Both $y'$ terms are factored together.
> - ③ $-\dfrac{4}{5}$. Substitute $x=1$, $y=2$ into $-(2x+y)/(x+2y)$.
> - ④ $y-2=-\tfrac45(x-1)$. Point-slope form uses the point and the slope.

> [!question] F2: Expanding ripple  
> A circular ripple's radius grows at 0.2 m/s. How fast is its area growing when $r=3$ m?
>
> 1. Relation: $A=\big[\,①\,\big]$.
> 2. Differentiate in $t$: $\dfrac{dA}{dt}=\big[\,②\,\big]$.
> 3. Substitute: $\dfrac{dA}{dt}=\big[\,③\,\big]$, with units.

> [!check]- Answer & Why
>
> - ① $\pi r^2$. This holds at every instant.
> - ② $2\pi r\,\dfrac{dr}{dt}$. The chain rule supplies $dr/dt$. Geometrically, a thin new ring has area of about circumference × added width.
> - ③ $1.2\pi\approx3.77$ m²/s. Substitute $r=3$ only after step 2.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Circle at $(\pm5,0)$ | $-x/y$ divides by zero; the tangent is vertical. | Report $dy/dx$ as undefined. Here $dx/dy=0$. |
| $y^2=x^2$ at $(0,0)$ | Differentiating gives $2y\,y'=2x$, or $0=0$. Two lines cross with slopes $1$ and $-1$. | No single slope exists; examine the branches. |
| $x^2+y^2=-1$ | Algebra still yields $y'=-x/y$, but no real points exist. | Always check the point first. |
| Only $x=3$ is given on the circle | $y=\pm4$ gives slopes $\mp\tfrac34$. | Specify the full point. |
| Ladder as $x\to5$ | The predicted top speed grows without bound. | The model assumes wall contact; a real ladder top would leave the wall first. |
| Relation changes, e.g. the ladder lands | The old equation no longer holds. | Apply it only over the interval where it is true. |
| Angles in trig relations | Standard trig derivatives assume radians. | Convert degrees before differentiating. |

The method **assumes** that $y$ is a differentiable function near the point. For smooth relations such as polynomials, a nonzero coefficient on $y'$ at a point on the curve guarantees this. A zero coefficient means you must inspect further.

---

### Exit Check (Unassisted Problem & Transfer)

Work these without looking above.

> [!question] E1: Implicit slope  
> For $y^3+xy=14$:  
> (a) Find $dy/dx$ at $(3,2)$.  
> (b) At which point is the tangent vertical?

> [!check]- Answer & Why  
> (a) Differentiate: $3y^2y'+y+x\,y'=0$, so $y'=-\dfrac{y}{3y^2+x}=-\dfrac{2}{15}$. The $y^3$ term needs the chain rule and $xy$ needs the product rule.
>
> (b) Set the coefficient to zero: $x=-3y^2$. Substituting into the curve gives $-2y^3=14$, so $y=-\sqrt[3]{7}$ and $x=-3\cdot 7^{2/3}$. The numerator is nonzero there, so the tangent is vertical. The point must satisfy both equations.

> [!question] E2: Two cars  
> Roads meet at a right angle. Car A is 3 km from the intersection, driving **away** at 40 km/h. Car B is 4 km from it, driving **toward** it at 60 km/h. How fast is the straight-line distance between them changing?

> [!check]- Answer & Why  
> Let $x,y$ be the distances from the intersection and $s$ the separation: $s^2=x^2+y^2$. Differentiating gives $s\dfrac{ds}{dt}=x\dfrac{dx}{dt}+y\dfrac{dy}{dt}$.
>
> At the instant, $s=5$, $dx/dt=+40$ and $dy/dt=-60$. So $5\dfrac{ds}{dt}=120-240$, giving $\dfrac{ds}{dt}=-24$ km/h. The cars are getting closer. B's rate is negative because its distance is shrinking. Unlike the ladder length, $s$ changes.

> [!question] E3: Transfer to a tracking camera  
> A camera on the ground is 100 m horizontally from a balloon's launch point. The balloon rises vertically at 20 m/s. How fast must the camera's elevation angle $\theta$ turn when the balloon is 100 m high? Treat the camera as being at ground level.

> [!check]- Answer & Why  
> Relation: $\tan\theta=h/100$. Differentiate in $t$:
>
> $$
> \frac{1}{\cos^2\theta}\frac{d\theta}{dt}=\frac{1}{100}\frac{dh}{dt}
> $$
>
> At $h=100$, $\theta=\pi/4$ and $\cos^2\theta=\tfrac12$. So $\dfrac{d\theta}{dt}=\tfrac12\cdot0.2=0.1$ rad/s. The angle is a changing function of time, so it carries $d\theta/dt$. Its value $\pi/4$ goes in only after differentiating.

**Exit gate:** pass E1–E3 unaided, stating why each rate factor appears. If a factor is missing, redo the difference-of-squares derivation and F1.

---

### Retention Anchors

| Decision trigger | Action |
| --- | --- |
| "Slope of this curve" and $y$ is not isolated | Differentiate both sides in $x$. |
| "How fast" with linked changing quantities | Write a relation, then differentiate in $t$. |

**Invariant sequence:** relation → differentiate → substitute → solve → check sign and units.

| Error trap | Correction |
| --- | --- |
| $\frac{d}{dx}y^2=2y$ | $2y\,y'$ |
| $\frac{d}{dx}(xy)=y'$ | $y+x\,y'$ |
| Substituting a changing value early | Differentiate first. |
| Dividing without checking for zero | State the nonzero condition. |
| Dropping a negative rate | A shrinking quantity has a negative derivative. |
