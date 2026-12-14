## Higher-order partials, mixed partials, and many variables

### Advance Organizer

**Where you are.** You can already take a partial derivative: freeze every input except one, then differentiate. For $f(x,y)$, that gives $f_x = \lim_{h\to 0}\frac{f(x+h,y)-f(x,y)}{h}$, the slope of the cross-section along the $x$-axis. You also know continuity: a function is continuous at a point when its limit there equals its value.

**The problem this unit solves.** A partial derivative such as $f_x$ is itself a function of $(x,y)$, so you can differentiate it again. That raises three questions:

1. How do we name and compute the results?
2. Does the order of differentiation matter?
3. What changes when the function has $n$ inputs, such as a machine-learning loss with thousands of knobs?

**Four terms to pre-train.**

- A **second partial** is a partial derivative of a partial derivative.
- A **mixed partial** is a second partial that uses two *different* variables, such as "differentiate in $x$, then in $y$."
- A **parameter** is an input you are free to tune. We collect parameters into a list $w=(w_1,\dots,w_n)$.
- A **loss** $L(w)$ is one number measuring how wrong a model is. Smaller means better.

**Spiral link (ch04.it02).** In one variable, $f''$ measured how the slope changes, and its sign told you whether the curve bends up or down. Here, $f_{xx}$ is exactly that quantity for the $x$-slice. The new idea is the mixed partial, which asks how the $x$-slope changes as you move in $y$.

> [!question] Entry Prediction  
> Take $f(x,y)=x^3y^2$. Route 1: differentiate in $x$ first, then in $y$. Route 2: differentiate in $y$ first, then in $x$. Predict whether the two routes give the same function, and commit to a reason before opening the answer.

> [!check]- Answer & Why  
> They agree: both give $6x^2y$. Route 1: $f_x=3x^2y^2$, then $\partial/\partial y$ gives $6x^2y$. Route 2: $f_y=2x^3y$, then $\partial/\partial x$ gives $6x^2y$. The reason is that both routes measure the same quantity, how the function "twists" over a tiny rectangle (made precise below). The agreement is not automatic, though. It needs a condition, and one function below breaks it.

### Concrete-to-Abstract Model

#### Step 1: A concrete case with numbers

Let $f(x,y)=x^2y$ and stand at $(1,1)$ with step sizes $h=k=0.1$. Evaluate $f$ at the four corners of the small rectangle:

| Corner | $f$ value |
| --- | --- |
| $(1,\,1)$ | $1$ |
| $(1.1,\,1)$ | $1.21$ |
| $(1,\,1.1)$ | $1.1$ |
| $(1.1,\,1.1)$ | $1.331$ |

Combine the corners in two groupings.

- **Grouping A (y-changes first).** Along $y$ at $x=1.1$, $f$ changes by $1.331-1.21=0.121$. Along $y$ at $x=1$, it changes by $1.1-1=0.1$. The *difference of these y-changes* is $0.121-0.1=0.021$.
- **Grouping B (x-changes first).** Along $x$ at $y=1.1$, $f$ changes by $1.331-1.1=0.231$. Along $x$ at $y=1$, it changes by $1.21-1=0.21$. The *difference of these x-changes* is $0.231-0.21=0.021$.

Both groupings give $0.021$ because they are the same four numbers added and subtracted in a different order. Dividing by $hk=0.01$ gives $2.1$. Compare that with the exact mixed partial: $f_x=2xy$, so $f_{xy}=2x=2$ at $x=1$. The estimate $2.1$ is close, and it improves as $h,k$ shrink.

#### Step 2: The structure, and how to read the notation

```mermaid
graph TD
  F["f(x, y)"] -->|"differentiate in x"| FX["f_x"]
  F -->|"differentiate in y"| FY["f_y"]
  FX -->|"in x"| FXX["f_xx"]
  FX -->|"in y"| FXY["f_xy : x first, then y"]
  FY -->|"in x"| FYX["f_yx : y first, then x"]
  FY -->|"in y"| FYY["f_yy"]
  FXY -.->|"equal when second partials are continuous"| FYX
```

Two notations name the same four objects, and they read in opposite directions. The Leibniz form works like composition $(f\circ g)(x)=f(g(x))$: evaluate **inside-out**, so the rightmost symbol acts first.

| Subscript form | Leibniz form | Meaning | Which variable acts first |
| --- | --- | --- | --- |
| $f_{xx}$ | $\dfrac{\partial^2 f}{\partial x^2}$ | $\dfrac{\partial}{\partial x}\!\left(\dfrac{\partial f}{\partial x}\right)$ | $x$, then $x$ |
| $f_{xy}$ | $\dfrac{\partial^2 f}{\partial y\,\partial x}$ | $\dfrac{\partial}{\partial y}\!\left(\dfrac{\partial f}{\partial x}\right)$ | $x$ first |
| $f_{yx}$ | $\dfrac{\partial^2 f}{\partial x\,\partial y}$ | $\dfrac{\partial}{\partial x}\!\left(\dfrac{\partial f}{\partial y}\right)$ | $y$ first |
| $f_{yy}$ | $\dfrac{\partial^2 f}{\partial y^2}$ | $\dfrac{\partial}{\partial y}\!\left(\dfrac{\partial f}{\partial y}\right)$ | $y$, then $y$ |

Subscripts read **left to right** and Leibniz denominators read **right to left**. Some textbooks swap the subscript convention, so this unit fixes the table above.

#### Step 3: The invariant

1. **Grounding.** $f_{xx}$ is the one-variable $f''$ of the $x$-slice. If $f_{xx}>0$, the $x$-slice bends upward there. $f_{xy}$ asks how the $x$-slope changes as $y$ moves.
2. **Why mixed partials usually agree.** Grouping A, divided by $hk$, approximates "the $y$-slope at $x+h$ minus the $y$-slope at $x$, over $h$," which is $f_{yx}$. Grouping B approximates $f_{xy}$. The two groupings are the same four-corner number. Turning each into an exact partial requires two limits taken in opposite orders, and the order can matter.
3. **The theorem.** If $f_{xy}$ and $f_{yx}$ are continuous near a point, then $f_{xy}=f_{yx}$ there. Continuity is what lets the two limit orders swap. We use the theorem without proving it, because a proof needs tools beyond this unit. You verify it by hand on each example.
4. **Many variables.** For $L(w_1,\dots,w_n)$, the symbol $\frac{\partial}{\partial w_i}$ means: freeze all $w_j$ with $j\ne i$ and differentiate in $w_i$. Second partials are $\frac{\partial^2 L}{\partial w_j\,\partial w_i}$, one for each ordered pair $(i,j)$.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: all four second partials of $f(x,y)=x^3y^2+e^{xy}$

**Step 1: $f_x$ (freeze $y$).**

- $\frac{\partial}{\partial x}(x^3y^2)=3x^2y^2$, since $y^2$ is a constant multiplier.
- For $e^{xy}$, the outer function is $e^u$ and the inner function is $u=xy$. With $y$ frozen, $\frac{\partial u}{\partial x}=y$, so the chain rule gives $y\,e^{xy}$.
- $$
  f_x=3x^2y^2+y\,e^{xy}
  $$

**Step 2: $f_y$ (freeze $x$).**

- $\frac{\partial}{\partial y}(x^3y^2)=2x^3y$.
- For $e^{xy}$, the inner derivative is now $\frac{\partial u}{\partial y}=x$, giving $x\,e^{xy}$.
- $$
  f_y=2x^3y+x\,e^{xy}
  $$

**Step 3: $f_{xx}$ (differentiate $f_x$ in $x$).**

- $\frac{\partial}{\partial x}(3x^2y^2)=6xy^2$.
- $\frac{\partial}{\partial x}(y\,e^{xy})=y\cdot y\,e^{xy}$, because $y$ is a constant multiplier.
- $$
  f_{xx}=6xy^2+y^2e^{xy}
  $$

**Step 4: $f_{xy}$ (differentiate $f_x$ in $y$, $x$ frozen).**

- $\frac{\partial}{\partial y}(3x^2y^2)=6x^2y$.
- $y\,e^{xy}$ is a product of two $y$-dependent factors, so use the product rule: $1\cdot e^{xy}+y\cdot x\,e^{xy}$.
- $$
  f_{xy}=6x^2y+(1+xy)\,e^{xy}
  $$

**Step 5: $f_{yx}$ (differentiate $f_y$ in $x$, $y$ frozen).**

- $\frac{\partial}{\partial x}(2x^3y)=6x^2y$.
- $x\,e^{xy}$ is a product, so $1\cdot e^{xy}+x\cdot y\,e^{xy}$.
- $$
  f_{yx}=6x^2y+(1+xy)\,e^{xy}
  $$

**Step 6: $f_{yy}$.**

- $\frac{\partial}{\partial y}(2x^3y)=2x^3$.
- $\frac{\partial}{\partial y}(x\,e^{xy})=x\cdot x\,e^{xy}$.
- $$
  f_{yy}=2x^3+x^2e^{xy}
  $$

**Check.** $f_{xy}=f_{yx}$, as the theorem predicts. $f$ is built from polynomials and $e^{xy}$, so every second partial is continuous everywhere. At $(1,1)$: $f_{xx}=6+e\approx 8.72>0$, so the $x$-slice bends upward there. $f_{xy}=f_{yx}=6+2e\approx 11.44$.

#### Faded Example: you finish the computation

Let $g(x,y)=x^2y^3+y\,e^{x}$. The first partials are given:

$$
g_x=2xy^3+y\,e^{x},\qquad g_y=3x^2y^2+e^{x}.
$$

> [!question]  
> Compute $g_{xx}$, $g_{xy}$, $g_{yx}$, and $g_{yy}$. Then decide whether $g_{xy}=g_{yx}$ and say why you should expect that outcome.

> [!check]- Answer & Why
>
> - $g_{xx}=\frac{\partial}{\partial x}(2xy^3+y\,e^x)=2y^3+y\,e^x$.
> - $g_{xy}=\frac{\partial}{\partial y}(2xy^3+y\,e^x)=6xy^2+e^x$. Here $2x$ and $e^x$ are constants because $x$ is frozen.
> - $g_{yx}=\frac{\partial}{\partial x}(3x^2y^2+e^x)=6xy^2+e^x$.
> - $g_{yy}=\frac{\partial}{\partial y}(3x^2y^2+e^x)=6x^2y$. The term $e^x$ is constant in $y$, so it vanishes.
>
> $g_{xy}=g_{yx}$. Every second partial is a sum of products of polynomials and $e^x$, so all are continuous everywhere and the theorem applies. The hand check is still worth doing, because an unequal result would signal an arithmetic slip.

#### Misconception 1: "$f_{xy}=f_{yx}$ for every function"

This is false. Define $f(x,y)=\dfrac{xy(x^2-y^2)}{x^2+y^2}$ for $(x,y)\neq(0,0)$, and $f(0,0)=0$. We compute both mixed partials at the origin straight from the limit definition.

**$f_x(0,y)$ for $y\ne0$.** $f(h,y)/h=\dfrac{y(h^2-y^2)}{h^2+y^2}$. As $h\to0$ this settles to $\dfrac{y(-y^2)}{y^2}=-y$. So $f_x(0,y)=-y$, and differentiating in $y$ gives $f_{xy}(0,0)=-1$.

**$f_y(x,0)$ for $x\ne0$.** $f(x,k)/k=\dfrac{x(x^2-k^2)}{x^2+k^2}\to x$ as $k\to0$. So $f_y(x,0)=x$, and differentiating in $x$ gives $f_{yx}(0,0)=+1$.

So $f_{xy}(0,0)=-1\neq 1=f_{yx}(0,0)$. The theorem is not violated, because its hypothesis fails here. Away from the origin, the quotient rule gives $f_x=\dfrac{y(x^4+4x^2y^2-y^4)}{(x^2+y^2)^2}$. At fixed $x\ne0$, write this as $y\cdot G(y)$ with $G(0)=\frac{x^4}{x^4}=1$. Then $\frac{d}{dy}[yG(y)]$ at $y=0$ equals $G(0)$, so $f_{xy}(x,0)=1$ for every $x\neq0$. Approaching the origin along the $x$-axis, $f_{xy}$ stays at $1$. At the origin it equals $-1$. That jump means $f_{xy}$ is not continuous at $(0,0)$, which is exactly what the theorem demands.

#### Misconception 2: "$\partial^2 f/\partial x\,\partial y$ means differentiate in $x$ first"

Read it inside-out, like $f(g(x))$: $\dfrac{\partial^2 f}{\partial x\,\partial y}=\dfrac{\partial}{\partial x}\!\left(\dfrac{\partial f}{\partial y}\right)$. The rightmost symbol, $\partial y$, acts first. For the pathological function above, this is $f_{yx}(0,0)=+1$, while the subscript $f_{xy}(0,0)=-1$. Misreading the order flips the sign of the answer. For nice functions like Example A the order is harmless, but the habit of reading it correctly costs nothing.

#### Worked Example B: partials of a loss in $n=3$ variables, plus a physics check

**Setup.** A model predicts $\hat y=w_1x_1+w_2x_2+w_3x_3$ from fixed inputs $x=(1,2,3)$. The target is $t=4$, and the loss is $L(w_1,w_2,w_3)=(\hat y-4)^2$. At $w=(1,1,1)$, $\hat y=1+2+3=6$ and the error is $\hat y-4=2$.

**Step 1: $\frac{\partial L}{\partial w_i}$.**

- Freeze every $w_j$ with $j\neq i$.
- The outer function is $(\cdot)^2$ and the inner function is $\hat y-4$.
- $\frac{\partial\hat y}{\partial w_i}=x_i$, because only the $i$-th term depends on $w_i$.
- The chain rule gives $\frac{\partial L}{\partial w_i}=2(\hat y-4)\,x_i.$
- At $w=(1,1,1)$ the three partials are $2\cdot2\cdot1=4$, $\;2\cdot2\cdot2=8$, and $2\cdot2\cdot3=12$.

**Step 2: second partials.**

- Differentiate $2(\hat y-4)x_i$ in $w_j$. The factor $x_i$ is constant.
- $\frac{\partial\hat y}{\partial w_j}=x_j$, so $\frac{\partial^2 L}{\partial w_j\,\partial w_i}=2x_ix_j.$
- All nine values, for $x=(1,2,3)$:

|  | $j=1$ | $j=2$ | $j=3$ |
| --- | --- | --- | --- |
| $i=1$ | $2$ | $4$ | $6$ |
| $i=2$ | $4$ | $8$ | $12$ |
| $i=3$ | $6$ | $12$ | $18$ |

**Step 3: check symmetry and count.**

- $2x_ix_j=2x_jx_i$, so the table equals its own mirror image across the diagonal. $L$ is a polynomial in $w$, so the theorem applies.
- With $n$ parameters there are $n^2$ ordered second partials, but only $\frac{n(n+1)}{2}$ distinct ones when symmetry holds. For $n=3$ that is 9 versus 6.
- Models with millions of parameters would need a table of about $10^{12}$ entries. This is why practical methods avoid forming it.

**Bridge to what comes next.**

- *Machine learning:* the list $\left(\frac{\partial L}{\partial w_1},\dots,\frac{\partial L}{\partial w_n}\right)=(4,8,12)$ is the raw data that the next units package into a tool for finding which way to move $w$. Right now, your job is only to compute each entry correctly.
- *Physics 02:* for a wave $u(x,t)=\sin(x-ct)$, $u_x=\cos(x-ct)$ and $u_{xx}=-\sin(x-ct)$. By the chain rule in $t$, $u_t=-c\cos(x-ct)$ and $u_{tt}=-c^2\sin(x-ct)$. Therefore $u_{tt}=c^2u_{xx}$, the wave equation. The mixed partials agree: $u_{xt}=\partial_t\cos(x-ct)=c\sin(x-ct)$ and $u_{tx}=\partial_x[-c\cos(x-ct)]=c\sin(x-ct)$.

**Boundary conditions.** Mixed-partial symmetry is a theorem that needs continuous second partials near the point. It holds for polynomials, exponentials, sines and cosines, and their sums, products, and compositions, wherever they are defined. Be suspicious at points where a formula divides by zero, or where a function is defined piecewise (like $f(0,0)=0$ above), because the symmetry may fail there.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation (no notes).**  
> (a) Using the four corners $f(x,y),\ f(x+h,y),\ f(x,y+k),\ f(x+h,y+k)$, explain why $f_{xy}$ and $f_{yx}$ are approximated by the same number.  
> (b) State precisely what extra condition turns "approximately the same" into "exactly equal."  
> (c) In the counterexample $f=\frac{xy(x^2-y^2)}{x^2+y^2}$, which of $f_{xy}(0,0)$ and $f_{yx}(0,0)$ equals $\dfrac{\partial^2 f}{\partial x\,\partial y}(0,0)$, and what is its value?

> [!check]- Answer & Why  
> (a) Subtracting the two $y$-changes (at $x+h$ and at $x$) and dividing by $hk$ approximates $f_{yx}$. Subtracting the two $x$-changes (at $y+k$ and at $y$) and dividing by $hk$ approximates $f_{xy}$. Both expressions expand to the same signed sum of the same four values, so they are the same number.  
> (b) The second partials $f_{xy}$ and $f_{yx}$ must be continuous near the point. Continuity is what allows the two limit orders to be swapped, so the two exact limits coincide.  
> (c) Inside-out reading gives $\frac{\partial^2 f}{\partial x\,\partial y}=\frac{\partial}{\partial x}\!\left(\frac{\partial f}{\partial y}\right)=f_{yx}$, so the value is $+1$. The subscript $f_{xy}(0,0)=-1$ differs because $f_{xy}$ jumps from $1$ on the $x$-axis to $-1$ at the origin.

> [!question]  
> **Novel application 1 (by hand).** Let $h(x,y)=x^2e^{3y}+y^3$. Compute $h_{xx},\ h_{xy},\ h_{yx},\ h_{yy}$, and confirm $h_{xy}=h_{yx}$.

> [!check]- Answer & Why  
> First partials: $h_x=2x\,e^{3y}$ and $h_y=3x^2e^{3y}+3y^2$. The chain rule supplies the factor $3$, because $\frac{\partial}{\partial y}(3y)=3$.
>
> - $h_{xx}=2e^{3y}$.
> - $h_{xy}=\frac{\partial}{\partial y}(2x\,e^{3y})=6x\,e^{3y}$.
> - $h_{yx}=\frac{\partial}{\partial x}(3x^2e^{3y}+3y^2)=6x\,e^{3y}$. The term $3y^2$ vanishes because it does not contain $x$.
> - $h_{yy}=9x^2e^{3y}+6y$.
>
> $h_{xy}=h_{yx}$, as expected: exponentials and polynomials give continuous second partials.

> [!question]  
> **Novel application 2 (loss in $n$ variables).** A model predicts $\hat y=2w_1-w_2$ from inputs $x=(2,-1)$, with target $t=3$ and loss $L(w_1,w_2)=(\hat y-3)^2$. At $w=(1,1)$, compute $\frac{\partial L}{\partial w_1}$, $\frac{\partial L}{\partial w_2}$, and all second partials. Then, for a model with $n=4$ parameters, how many *distinct* second partials are there if symmetry holds?

> [!check]- Answer & Why  
> At $w=(1,1)$: $\hat y=2-1=1$ and the error is $\hat y-3=-2$. The chain rule gives $\frac{\partial L}{\partial w_i}=2(\hat y-3)x_i$, so $\frac{\partial L}{\partial w_1}=2(-2)(2)=-8$ and $\frac{\partial L}{\partial w_2}=2(-2)(-1)=4$. The second partials are $2x_ix_j$: $L_{11}=2\cdot2\cdot2=8$, $L_{12}=L_{21}=2\cdot2\cdot(-1)=-4$, and $L_{22}=2\cdot(-1)(-1)=2$. The cross terms are equal because $L$ is a polynomial in $w$. With $n=4$ there are $4^2=16$ ordered pairs but only $\frac{4\cdot5}{2}=10$ distinct values: the 4 diagonal entries plus 6 off-diagonal pairs.

### Retention Anchors

**Core primitives**

- A second partial is a partial derivative of a partial derivative: $f_{xx}, f_{xy}, f_{yx}, f_{yy}$.
- Subscripts read left to right ($f_{xy}$: $x$ first). Leibniz denominators read right to left ($\frac{\partial^2 f}{\partial x\,\partial y}$: $y$ first).
- For $L(w_1,\dots,w_n)$, $\frac{\partial}{\partial w_i}$ freezes every other $w_j$.
- $n$ parameters produce $n$ first partials and $n^2$ ordered second partials.

**Causal edges**

- $f_{xx}>0$ means the $x$-slice bends upward, the same meaning as $f''>0$ in one variable.
- $f_{xy}$ and $f_{yx}$ are two limits of the same four-corner difference, grouped in different orders.
- Continuous second partials let the two limit orders swap, so $f_{xy}=f_{yx}$.
- For a squared-error loss $(\hat y-t)^2$ with $\hat y=\sum w_ix_i$, the chain rule gives $\frac{\partial L}{\partial w_i}=2(\hat y-t)x_i$ and $\frac{\partial^2L}{\partial w_j\partial w_i}=2x_ix_j$.

**Boundary conditions**

- Mixed-partial equality is a theorem with a continuity hypothesis, not a notational law. The counterexample has $f_{xy}(0,0)=-1\neq1=f_{yx}(0,0)$.
- Polynomials, exponentials, sines, cosines, and their combinations are safe wherever they are defined. Suspect points where a formula divides by zero or a function is defined piecewise.
- Subscript conventions differ between textbooks, so confirm which reading a source uses before comparing its answers with yours.
