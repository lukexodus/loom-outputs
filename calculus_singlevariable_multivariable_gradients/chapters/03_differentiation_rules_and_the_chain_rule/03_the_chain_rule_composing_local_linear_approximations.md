## The chain rule: composing local linear approximations

### Advance Organizer

**Where you are:** Chapter 3, unit 25 of 54. You can already differentiate powers, sums, products and quotients.

**The problem this unit solves:** formulas are often *nested*, with one calculation feeding another, as in $(3x+1)^5$ or $\sqrt{1-x^2}$. The **chain rule** gives the derivative of a nested formula from the derivatives of its parts.

| Idea you need | Refresher |
| --- | --- |
| Composition (ch00.it02) | $(f\circ g)(x)=f(g(x))$, read "$f$ after $g$", means run the **inner** function $g$ first and feed its result to the **outer** function $f$. |
| Derivative and power rule (ch02.it02) | $f'(x)$ is the instantaneous rate of change of $f$ at $x$, and for positive whole numbers $n$, $(x^n)'=n x^{n-1}$. |
| Local linearity (ch02.it03) | If $f$ is **differentiable** at $a$ (has a derivative there), then for a small step $h$, $f(a+h)\approx f(a)+f'(a)h$, with an error that shrinks faster than $h$. |

> [!question] Entry Prediction  
> A square has side $s=3t+1$ cm at time $t$ seconds. Its area is $A=s^2$. At $t=1$, how fast is the area growing: **6**, **8**, or **24** cm² per second? Choose one and write down your reason before reading on.

> [!check]- Answer & Why  
> **24 cm²/s.** At $t=1$ the side is 4 cm. Each cm of side growth adds about $2\times 4=8$ cm² of area, and the side grows 3 cm each second, so $8\times 3=24$.
>
> If you chose **8**, you left out how fast the side moves. If you chose **6**, you computed the outer rate $2s$ at $s=1$, but $1$ is the time. The side length at that moment is $4$.

### Concrete-to-Abstract Model

#### Case 1: rates in a row

A hiker gains 300 metres of height per hour. Air temperature changes by $-0.006$ °C per metre of height. How fast does the hiker's temperature change?

$$
\left(-0.006\ \tfrac{\text{°C}}{\text{m}}\right)\times\left(300\ \tfrac{\text{m}}{\text{h}}\right)=-1.8\ \tfrac{\text{°C}}{\text{h}}
$$

The rates **multiply**, and the units confirm it.

#### Case 2: two straight lines

Let the inner function be $u=3x+1$ and the outer function be $y=5u+2$. Substitute the first into the second:

$$
y=5(3x+1)+2=15x+7
$$

The new slope is $15=5\times 3$. Composing two lines multiplies their slopes.

#### Case 3: a curved outer function

Return to the square. Let a small time $h$ pass after $t=1$. The side goes from $4$ to $4+3h$, so

$$
A_{\text{new}}=(4+3h)^2=16+24h+9h^2,\qquad \frac{A_{\text{new}}-16}{h}=24+9h
$$

| $h$ | side | area | average rate |
| --- | --- | --- | --- |
| 0.1 | 4.3 | 18.49 | 24.9 |
| 0.01 | 4.03 | 16.2409 | 24.09 |
| 0.001 | 4.003 | 16.024009 | 24.009 |

The rate settles toward **24**. The picture shows why. Here $\Delta s$ (read "delta s") means "the change in $s$".

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 350 250" width="350" role="img">  
<title>Growing square: two strips and a corner (svg_diagram)</title>  
<rect x="30" y="30" width="160" height="160" fill="`#4a90d9`" fill-opacity="0.18" stroke="currentColor" />  
<rect x="190" y="30" width="36" height="160" fill="`#e8a33d`" fill-opacity="0.4" stroke="currentColor" />  
<rect x="30" y="190" width="160" height="36" fill="`#e8a33d`" fill-opacity="0.4" stroke="currentColor" />  
<rect x="190" y="190" width="36" height="36" fill="`#d9534f`" fill-opacity="0.5" stroke="currentColor" />  
<text x="110" y="115" text-anchor="middle" fill="currentColor">old area s²</text>  
<text x="110" y="21" text-anchor="middle" fill="currentColor">s</text>  
<text x="208" y="21" text-anchor="middle" fill="currentColor">Δs</text>  
<text x="110" y="213" text-anchor="middle" fill="currentColor">strip s·Δs</text>  
<text x="234" y="115" fill="currentColor">strip s·Δs</text>  
<text x="234" y="213" fill="currentColor">corner (Δs)²</text>  
<text x="175" y="245" text-anchor="middle" fill="currentColor">Growing square (svg_diagram)</text>  
</svg>

The two strips give $2s\cdot\Delta s$, and $\Delta s=3h$. The area rate is therefore (outer rate $2s=8$) × (inner rate $3$). The corner $(\Delta s)^2=9h^2$ is too small to matter in the limit.

#### The invariant: what stays true in every case

```mermaid
flowchart LR
    X["input x<br/>small change h"] -->|"inner g<br/>scales the change by g'(x)"| U["middle u = g(x)<br/>change ≈ g'(x)·h"]
    U -->|"outer f<br/>scales the change by f'(u)"| Y["output y = f(u)<br/>change ≈ f'(g(x))·g'(x)·h"]
```

$$
\boxed{(f\circ g)'(x)=f'(g(x))\cdot g'(x)}
$$

This requires $g$ to be differentiable at $x$, and $f$ to be differentiable at the value $g(x)$.

Read $f'(g(x))$ as: **differentiate the outer function, then evaluate it at the inner value.** The same rule in other notation, with $u=g(x)$ and $y=f(u)$, is

$$
\frac{dy}{dx}=\frac{dy}{du}\cdot\frac{du}{dx}
$$

### Why the rule is true

#### First attempt, and its hole

Let $\Delta u=g(x+h)-g(x)$ and $\Delta y=f(g(x+h))-f(g(x))$. It is tempting to write

$$
\frac{\Delta y}{h}=\frac{\Delta y}{\Delta u}\cdot\frac{\Delta u}{h}
$$

This works only when $\Delta u\neq 0$. If $g(x)=7$ for every $x$, then $\Delta u=0$ for every $h$, and we have divided by zero. Some non-constant functions also return to the same value again and again, arbitrarily close to a point.

So "cancel the $du$" is a **memory aid, not a proof**.

#### The repair: never divide by $\Delta u$

**Step 1. Name the outer error.** Write $u=g(x)$, and let $k$ be any small change in the outer function's input. Define

$$
E(k)=\frac{f(u+k)-f(u)}{k}-f'(u)\quad (k\neq 0),\qquad E(0)=0
$$

$E(k)$ is the gap between the average slope and the true slope. For $f(u)=u^2$, it is $E(k)=(2u+k)-2u=k$.

**Step 2. Rewrite as a multiplication.** Rearranging gives

$$
f(u+k)-f(u)=\big[f'(u)+E(k)\big]\cdot k
$$

This also holds at $k=0$, because both sides are $0$.

**Step 3. Feed the inner change into the outer.** Put $k=\Delta u$. Since $g(x+h)=u+\Delta u$,

$$
\Delta y=\big[f'(u)+E(\Delta u)\big]\cdot\Delta u
$$

**Step 4. Divide by $h$**, which is not zero inside a difference quotient:

$$
\frac{\Delta y}{h}=\big[f'(u)+E(\Delta u)\big]\cdot\frac{\Delta u}{h}
$$

**Step 5. Let $h\to 0$.**

- $g$ is differentiable, so it is continuous (no break at $x$). Therefore $\Delta u\to 0$.
- By the definition of $f'(u)$, $E(k)\to 0=E(0)$. So $E$ is continuous at $0$, and $E(\Delta u)\to 0$.
- By the definition of $g'(x)$, $\Delta u/h\to g'(x)$.

The limit laws then give $\big[f'(u)+0\big]\cdot g'(x)=f'(g(x))\,g'(x)$. ∎

### Worked -> Faded Practice + Misconception Repair

#### The routine: label every layer

To find the **outer** function, ask which operation you would do **last** if you were calculating with a number.

1. Name the inner part $u$.
2. Write the outer function in terms of $u$.
3. Differentiate each layer separately.
4. Multiply, then replace $u$ with its formula in $x$.

#### Worked Example 1: $y=(3x+1)^5$

| Layer | Function | Derivative | Why |
| --- | --- | --- | --- |
| Inner | $u=3x+1$ | $du/dx=3$ | $u$ changes 3 times as fast as $x$ |
| Outer | $y=u^5$ | $dy/du=5u^4$ | raising to the 5th power is done last |

$$
\frac{dy}{dx}=5u^4\cdot 3=15(3x+1)^4
$$

**Verify by expanding first.** The binomial expansion is

$$
(3x+1)^5=243x^5+405x^4+270x^3+90x^2+15x+1
$$

Differentiate term by term:

$$
1215x^4+1620x^3+810x^2+180x+15
$$

Factor out 15:

$$
15(81x^4+108x^3+54x^2+12x+1)=15(3x+1)^4\quad✓
$$

#### Worked Example 2: $y=\sqrt{1-x^2}$

| Layer | Function | Derivative | Why |
| --- | --- | --- | --- |
| Inner | $u=1-x^2$ | $du/dx=-2x$ | sum and power rules |
| Outer | $y=\sqrt{u}$ | $dy/du=\dfrac{1}{2\sqrt u}$ | derived earlier from the difference quotient, for $u>0$ |

$$
\frac{dy}{dx}=\frac{1}{2\sqrt{1-x^2}}\cdot(-2x)=\frac{-x}{\sqrt{1-x^2}},\qquad -1<x<1
$$

**Geometric check.** The graph is the top half of the circle of radius 1. At $x=0.6$, the height is $0.8$ and the formula gives slope $-0.75$. The radius to that point has slope $0.8/0.6=4/3$. A circle's tangent is perpendicular to its radius (a geometry fact used here without proof), so the tangent slope is $-3/4$ ✓.

#### Faded practice 1

> [!question] Fill the blanks: $y=(x^2+4)^3$  
> Inner: $u=x^2+4$, so $du/dx=$ ____
>
> Outer: $y=u^3$, so $dy/du=$ ____
>
> Product, written in $x$: ____

> [!check]- Answer & Why  
> $du/dx=2x$ and $dy/du=3u^2$, so $dy/dx=3(x^2+4)^2\cdot 2x=6x(x^2+4)^2$.
>
> The factor $2x$ is there because $u$ does not change at the same speed as $x$.

#### Faded practice 2

> [!question] Label the layers yourself: $y=\dfrac{1}{x^2+1}$  
> Name the inner and outer functions, differentiate each, and combine.

> [!check]- Answer & Why  
> Inner: $u=x^2+1$, with $du/dx=2x$. Outer: $y=1/u$, with $dy/du=-1/u^2$.
>
> So $dy/dx=-\dfrac{2x}{(x^2+1)^2}$. This is valid for every $x$, because $u$ is never zero. It agrees with the reciprocal rule $-g'/g^2$.

#### Misconception repair

**Wrong idea 1: "$(f\circ g)'(x)=f'(x)\cdot g'(x)$."**

Take $f(u)=u^2$ and $g(x)=3x+1$ at $x=1$. The wrong rule gives $f'(1)\cdot g'(1)=2\cdot 3=6$. The table in Case 3 shows the true rate is $24=f'(4)\cdot 3$. The outer function never receives $x$. It receives $g(x)$, so its slope must be read there.

**Wrong idea 2: "$\dfrac{d}{dx}(3x+1)^5=5(3x+1)^4$."**

Test it at $x=0$, where this claims a slope of $5$. A direct numerical check gives

$$
\frac{(1.003)^5-1}{0.001}\approx 15.09
$$

The true slope is $15$. The expression $5(3x+1)^4$ is the rate **per unit change in $u$**. We asked for the rate per unit change in $x$, and $u$ moves 3 units for each one of those.

#### Where the rule applies, and where it stops

- At $x=\pm1$, $\sqrt{1-x^2}$ has $u=0$, where $\sqrt u$ is not differentiable. Here the graph approaches a vertical tangent, and no finite derivative exists.
- If a layer is not differentiable, the chain rule gives **no verdict**. For example, $g(x)=\lvert x\rvert$ has a corner at $0$, yet $(\lvert x\rvert)^2=x^2$ is differentiable there. You must check such a case another way.
- For three or more layers, multiply one rate for **each** layer.

### Bridge: several inputs (for Physics 02 and Machine Learning)

#### Two paths to one output

A rectangle has sides $p=2+3t$ and $q=5+t$. Its area $A=pq$ depends on **two** changing inputs.

A **partial derivative** is an ordinary derivative taken while every other input is held fixed. It is written with $\partial$, read "partial":

$$
\frac{\partial A}{\partial p}=q,\qquad\frac{\partial A}{\partial q}=p
$$

The **gradient**, written $\nabla A$, is the list of these partial derivatives: $\nabla A=(q,\;p)$.

**Derivation.** Over a time step $h$:

1. $\Delta A=(p+\Delta p)(q+\Delta q)-pq=q\,\Delta p+p\,\Delta q+\Delta p\,\Delta q$
2. $\dfrac{\Delta A}{h}=q\dfrac{\Delta p}{h}+p\dfrac{\Delta q}{h}+\dfrac{\Delta p}{h}\Delta q$
3. As $h\to0$, the last term vanishes because $\Delta q\to0$. So $\dfrac{dA}{dt}=q\,p'+p\,q'$.

This is the product rule, now read as a dot product: $\dfrac{dA}{dt}=\nabla A\cdot(p',q')$. At $t=0$ it gives $5\cdot3+2\cdot1=17$.

```mermaid
flowchart LR
    T["t"] -->|"p'(t)"| P["p"]
    T -->|"q'(t)"| Q["q"]
    P -->|"∂A/∂p = q"| A["A"]
    Q -->|"∂A/∂q = p"| A
```

**Multiply along each path, then add the paths.**

For a general $z=f(x,y)$, the same pattern is

$$
\frac{dz}{dt}=\frac{\partial f}{\partial x}\frac{dx}{dt}+\frac{\partial f}{\partial y}\frac{dy}{dt}
$$

It holds when $x(t)$ and $y(t)$ are differentiable and $f$ is closely matched near the point by a flat **tangent plane**:

$$
\Delta z\approx \frac{\partial f}{\partial x}\Delta x+\frac{\partial f}{\partial y}\Delta y
$$

"Closely" means the error shrinks faster than the size of the step. Having both partial derivatives is not enough on its own to guarantee this. The general proof is not covered in this unit.

#### Physics: distance of a moving point

The distance from the origin is $r=\sqrt{x^2+y^2}$, where $x$ and $y$ change with time. Primes mean rates with respect to time.

1. Inner: $u=x^2+y^2$. By the chain rule on each square, $u'=2x\,x'+2y\,y'$.
2. Outer: $r=\sqrt u$, so $dr/du=1/(2\sqrt u)$.
3. Multiply: $r'=\dfrac{x\,x'+y\,y'}{r}=\left(\dfrac{x}{r},\dfrac{y}{r}\right)\cdot(x',y')$, for $r>0$.

This is (gradient of $r$) · (velocity). At $(3,4)$ with velocity $(2,1)$, $r'=(6+4)/5=2$.

#### Machine learning: sensitivity of an error

A model predicts $wx$, where $w$ is an adjustable number called a **weight**. The **loss** $L=(wx-y)^2$ measures how far the prediction is from the target $y$. Here $x$ and $y$ are fixed data.

With $e=wx-y$, we have $L=e^2$, so

$$
\frac{\partial L}{\partial w}=2e\cdot x
$$

For $x=2$, $y=10$, $w=3$: $e=-4$ and $\partial L/\partial w=-16$. Check with $w=3.001$: $L$ goes from $16$ to $15.984004$, a rate of about $-15.996$ ✓.

### Exit Check (Production & Transfer)

Work on blank paper without looking back.

> [!question] A. Explain and derive
>
> 1. In two sentences, explain why the two rates multiply, and where each one is evaluated.
> 2. Derive the chain rule from the linear behaviour of $g$ and of $f$. Explain how you avoid dividing by $\Delta u$.

> [!check]- Answer & Why
>
> 1. A small change $h$ in $x$ becomes about $g'(x)h$ in $u$. The outer function then scales **that** change by its slope at $u=g(x)$, giving $f'(g(x))\,g'(x)\,h$. The second scaling acts on the result of the first, which is why they multiply.
> 2. Define $E(k)$ as the average slope of $f$ minus $f'(u)$, with $E(0)=0$. Then $\Delta y=[f'(u)+E(\Delta u)]\,\Delta u$, even when $\Delta u=0$. Divide by $h$ and take the limit: $\Delta u\to0$, $E(\Delta u)\to0$, and $\Delta u/h\to g'(x)$.

> [!question] B. Produce
>
> 1. Differentiate $(3x+1)^5$ and $\sqrt{1-x^2}$ from scratch, labelling each layer.
> 2. Differentiate $(x^2+1)^3$, then verify your result by expanding first.
> 3. Differentiate $\sqrt{1+(2x+1)^3}$ and state where your formula is valid.

> [!check]- Answer & Why
>
> 1. $15(3x+1)^4$, and $-x/\sqrt{1-x^2}$ for $-1<x<1$.
> 2. Chain rule: $3(x^2+1)^2\cdot 2x=6x(x^2+1)^2$. Expanding gives $x^6+3x^4+3x^2+1$, with derivative $6x^5+12x^3+6x=6x(x^4+2x^2+1)$ ✓.
> 3. There are three layers: $2x+1$, then $1+v^3$ (where $v=2x+1$), then the square root. The product is $\dfrac{1}{2\sqrt{1+(2x+1)^3}}\cdot 3(2x+1)^2\cdot 2=\dfrac{3(2x+1)^2}{\sqrt{1+(2x+1)^3}}$. It requires $1+(2x+1)^3>0$, which means $x>-1$.

> [!question] C. Transfer
>
> 1. You are told $g(2)=5$, $g'(2)=-3$, $f'(2)=7$ and $f'(5)=4$, with $f$ and $g$ differentiable there. Find $(f\circ g)'(2)$.
> 2. A circular ripple has radius $r=1+2t$ metres at time $t$ seconds. How fast is its area growing at $t=2$?

> [!check]- Answer & Why
>
> 1. $f'(g(2))\cdot g'(2)=f'(5)\cdot(-3)=-12$. The value $f'(2)=7$ is a distractor, because the outer function receives $5$, not $2$.
> 2. $A=\pi r^2$, so $dA/dt=2\pi r\cdot 2$. At $t=2$, $r=5$, giving $20\pi$ m²/s. Geometrically, this is the circle's edge length $10\pi$ times its outward speed of $2$.

> [!question] D. Gradient transfer  
> Let $L=(wx+b-y)^2$ with data $x=3$, $y=5$, and adjustable numbers $w=1$, $b=1$. Find $\nabla L=(\partial L/\partial w,\ \partial L/\partial b)$. Then estimate the change in $L$ if both $w$ and $b$ increase by $0.01$.

> [!check]- Answer & Why  
> Let $e=wx+b-y=-1$. Holding $b$ fixed, $\partial L/\partial w=2e\cdot x=-6$. Holding $w$ fixed, $\partial L/\partial b=2e\cdot 1=-2$. So $\nabla L=(-6,-2)$.
>
> The estimate is $\nabla L\cdot(0.01,0.01)=-0.08$. The exact change is $0.9216-1=-0.0784$. The small gap is the error of the flat approximation.

### Retention Anchors

**Core primitives**

- Chain rule: $(f\circ g)'(x)=f'(g(x))\cdot g'(x)$.
- Routine: name $u$, differentiate each layer, multiply, substitute back.
- Several inputs: multiply along each path, then add the paths.

**Causal links**

- A small input change is scaled by the inner function, and the result is scaled again by the outer function, so the rates multiply.
- The outer function receives $g(x)$, so its derivative is evaluated at $g(x)$.
- Writing $\Delta y=[f'(u)+E(\Delta u)]\,\Delta u$ keeps the proof valid when $\Delta u=0$.

**Boundary conditions**

- $g$ must be differentiable at $x$, and $f$ at $g(x)$.
- If either condition fails, the rule is silent, and the composition needs a separate check.
- "Cancelling $du$" helps you remember the formula, but it does not prove it.
- The several-input rule needs a good tangent-plane approximation, not merely existing partial derivatives.
