## Backpropagation by hand: the Jacobian chain rule on a tiny computational graph

### Advance Organizer

**Goal.** By the end you can:

1. Draw a loss as a graph of simple steps.
2. Derive $\sigma'(z)=\sigma(z)\,(1-\sigma(z))$.
3. Compute $\partial L/\partial w$ and $\partial L/\partial b$ for $L=(\sigma(wx+b)-y)^2$ with exact numbers, using a **forward pass** and then a **backward pass**.

There is no new calculus here. This is the chain rule you already know, organized as bookkeeping.

**Terms, defined once.**

- **Parameters** are the adjustable numbers (here $w$ and $b$). **Data** are the fixed numbers (here the input $x$ and the target $y$, the answer we wish the model produced).
- **Loss** $L$ is one number measuring how wrong a prediction is. Smaller is better.
- **Sigmoid** is $\sigma(z)=\dfrac{1}{1+e^{-z}}$. It squashes any number into the interval $(0,1)$, with $\sigma(0)=\tfrac12$.
- **Forward pass** means computing values from inputs toward the loss. **Backward pass** means computing derivatives from the loss back toward the parameters.

**Prerequisites in one sentence each.**

- *Jacobians multiply (ch08.it03):* when one map feeds another, the matrix of rates of the composite is the product of the matrices, with the later map on the left.
- *Reciprocal and quotient rules (ch03.it02):* $(1/g)'=-g'/g^2$ and $(f/g)'=(f'g-fg')/g^2$, valid where $g\neq 0$.
- *Exponentials (ch03.it04):* $\frac{d}{dz}e^{z}=e^{z}$, and $\ln$ undoes $e^{(\cdot)}$.

**When it applies.** Use this procedure whenever one number (a loss) is built by composing many simple differentiable steps and you want its sensitivity to several inputs at once.

### Entry Prediction

> [!question] Entry Prediction  
> A one-neuron model runs this forward pass: $z=wx+b$, then $a=\sigma(z)$, then $d=a-y$, then $L=d^2$. Suppose you finish it, **keep only the final number $L$**, and erase $z$, $a$ and $d$. You are now asked for $\partial L/\partial w$.
>
> Predict which numbers you must re-create before you can finish, and why. (Hint: a derivative formula such as $2d$ gives a number only once you say *where* to evaluate it.)

> [!check]- Answer & Why  
> You must re-create $d$ (for $2d$), $z$ or $a$ (for $\sigma'$), and you still need $x$ (because $\partial z/\partial w=x$). Each "local" derivative is a formula, and its value depends on the point where it is evaluated. That point is the intermediate value the forward pass produced. Re-creating those values means re-running the forward pass. So the forward pass **stores** its values, and the backward pass reads them back. The backward pass itself is then only multiplication.

### Conceptual Why + Worked Example

#### 1. The concrete situation

We use one training example and one neuron with these numbers:

| Role | Symbol | Value |
| --- | --- | --- |
| input (data) | $x$ | $2$ |
| target (data) | $y$ | $1$ |
| weight (parameter) | $w$ | $1$ |
| bias (parameter) | $b$ | $-2$ |

The recipe is: multiply, add, squash, compare, square. The question is: **if we nudge $w$ or $b$ slightly, how fast does $L$ change?** The two answers, $\partial L/\partial w$ and $\partial L/\partial b$, are the two entries of the gradient $\nabla L$ with respect to the parameters.

#### 2. The computational graph

A **computational graph** has one node per intermediate value. An arrow means "is used to compute". Each node applies one simple **local function** to its incoming arrows. Because every node is simple, every node has an easy derivative.

```mermaid
flowchart LR
  x["x = 2 (data)"] --> z
  w["w = 1 (parameter)"] --> z
  b["b = -2 (parameter)"] --> z
  z["z = w*x + b"] --> a["a = sigma(z)"]
  a --> d["d = a - y"]
  y["y = 1 (data)"] --> d
  d --> L["L = d^2"]
```

Nothing loops back: no value feeds into itself. Each of the four computed nodes ($z,a,d,L$) is one local function.

#### 3. Forward pass: compute and store

| Node | Rule | Value |
| --- | --- | --- |
| $z$ | $wx+b$ | $1\cdot 2+(-2)=0$ |
| $a$ | $\sigma(z)$ | $\dfrac{1}{1+e^{0}}=\dfrac12$ |
| $d$ | $a-y$ | $\tfrac12-1=-\tfrac12$ |
| $L$ | $d^2$ | $\tfrac14$ |

**Why store?** The backward pass needs these numbers as the points where local derivatives are evaluated (see the Entry Prediction).

#### 4. The one new derivative: $\sigma'$

We differentiate $\sigma(z)=\dfrac{1}{1+e^{-z}}$ in four steps.

1. **Name the denominator** $g(z)=1+e^{-z}$. The chain rule on $e^{-z}$ has inner function $u=-z$ (with $u'=-1$) and outer function $e^{u}$, so $g'(z)=e^{-z}\cdot(-1)=-e^{-z}$.
2. **Apply the quotient rule** to $1/g$, with numerator $f=1$ and $f'=0$:

   $$
   \sigma'=\frac{f'g-fg'}{g^2}=\frac{0-g'}{g^2}=\frac{e^{-z}}{(1+e^{-z})^2}.
   $$
3. **Split the square into two factors:**

   $$
   \sigma'=\underbrace{\frac{1}{1+e^{-z}}}_{\sigma(z)}\cdot\frac{e^{-z}}{1+e^{-z}}.
   $$
4. **Rewrite the second factor.** Write the numerator as $e^{-z}=(1+e^{-z})-1$. Splitting over the common denominator gives

   $$
   \frac{e^{-z}}{1+e^{-z}}=1-\frac{1}{1+e^{-z}}=1-\sigma(z).
   $$

$$
\boxed{\sigma'(z)=\sigma(z)\bigl(1-\sigma(z)\bigr)}
$$

**Substitution check.**

- At $z=0$: the formula from step 2 gives $\frac{1}{(1+1)^2}=\frac14$, and $\sigma(0)(1-\sigma(0))=\frac12\cdot\frac12=\frac14$. ✓
- At $z=1$: both give $\approx 0.1966$. ✓

**Two consequences.**

- After the forward pass you already hold $a=\sigma(z)$, so $\sigma'(z)=a(1-a)$ needs no new exponential.
- Completing the square gives $a(1-a)=\tfrac14-\bigl(a-\tfrac12\bigr)^2\le\tfrac14$. The sigmoid is never steeper than $\tfrac14$, and it is steepest at $a=\tfrac12$.

#### 5. Local derivatives, evaluated at the stored values

| Node | Local derivative | Formula | At stored values |
| --- | --- | --- | --- |
| $L=d^2$ | $\partial L/\partial d$ | $2d$ | $2(-\tfrac12)=-1$ |
| $d=a-y$ | $\partial d/\partial a$ | $1$ | $1$ |
| $a=\sigma(z)$ | $da/dz$ | $a(1-a)$ | $\tfrac12\cdot\tfrac12=\tfrac14$ |
| $z=wx+b$ | $\partial z/\partial w,\ \partial z/\partial b$ | $x,\ 1$ | $2,\ 1$ |

We skip derivatives with respect to $x$ and $y$. They are fixed data, not knobs.

#### 6. Backward pass: multiply local derivatives from the loss backward

Each step multiplies the sensitivity we already have by one local derivative.

1. **Seed.** $\partial L/\partial L=1$. $L$ changes by exactly one unit per unit change in $L$.
2. $\partial L/\partial d=2d=-1$. The local derivative of $d^2$ is read at the stored $d=-\tfrac12$.
3. $\partial L/\partial a=\dfrac{\partial L}{\partial d}\cdot\dfrac{\partial d}{\partial a}=(-1)(1)=-1$.
4. $\partial L/\partial z=\dfrac{\partial L}{\partial a}\cdot\sigma'(z)=(-1)\bigl(\tfrac14\bigr)=-\tfrac14$.
5. $\partial L/\partial w=\dfrac{\partial L}{\partial z}\cdot x=\bigl(-\tfrac14\bigr)(2)=-\tfrac12$ and $\partial L/\partial b=\dfrac{\partial L}{\partial z}\cdot 1=-\tfrac14$.

```mermaid
flowchart LR
  L["L: dL/dL = 1"] -->|"× 2d = -1"| d["d: dL/dd = -1"]
  d -->|"× 1"| a["a: dL/da = -1"]
  a -->|"× 1/4"| z["z: dL/dz = -1/4"]
  z -->|"× x = 2"| w["w: dL/dw = -1/2"]
  z -->|"× 1"| b["b: dL/db = -1/4"]
```

In this picture the arrows run **backward**, opposite to the forward graph. They show the direction in which sensitivity flows.

**Result:** $\nabla L=\bigl(-\tfrac12,\,-\tfrac14\bigr)$. Both entries are negative, so raising $w$ or $b$ lowers $L$. That makes sense: $a=\tfrac12$ is below the target $1$, and raising $z$ raises $a$. The $-\tfrac14$ at $z$ was computed **once** and reused for both $w$ and $b$.

#### 7. Why multiplying works, and why paths add

**Rates multiply along a pipeline (concrete).** Nudge $z$ by $+0.1$.

- $a$ moves by about $0.1\times\tfrac14=0.025$, so $a\approx0.525$.
- $d$ moves by the same amount, to about $-0.475$.
- $L\approx 0.475^2\approx0.2256$, a drop of about $0.0244$.

The prediction $\partial L/\partial z\cdot 0.1=-0.025$ matches. Each factor in the backward product is one link in this pipeline.

**The same thing as a Jacobian product (abstract).** Fix $x=2$. The graph composes four maps, and each has a small Jacobian:

$$
J_L=\underbrace{[2d]}_{1\times1}\cdot\underbrace{[1]}_{1\times1}\cdot\underbrace{[\sigma'(z)]}_{1\times1}\cdot\underbrace{[\,x\ \ 1\,]}_{1\times2}=[-1][1]\bigl[\tfrac14\bigr][\,2\ \ 1\,]=\bigl[-\tfrac12\ \ -\tfrac14\bigr].
$$

The shapes $(1\times1)(1\times1)(1\times1)(1\times2)=1\times2$ confirm that the result has one entry per parameter. Because $L$ is a single number, this row is the gradient written sideways. Grouping the product from the loss end keeps every intermediate result a single number until the final step.

**Paths add.** When a value feeds *two* later nodes, you multiply along each path and add across paths. Take $p=w^2$, $q=3w$ and $L=p\,q$ at $w=2$. Then $p=4$, $q=6$ and $L=24$.

```mermaid
flowchart LR
  w["w = 2"] --> p["p = w^2 = 4"]
  w --> q["q = 3w = 6"]
  p --> L["L = p*q = 24"]
  q --> L
```

| Path | Product of local derivatives | Value |
| --- | --- | --- |
| $w\to p\to L$ | $\dfrac{\partial L}{\partial p}\cdot\dfrac{dp}{dw}=q\cdot 2w$ | $6\cdot4=24$ |
| $w\to q\to L$ | $\dfrac{\partial L}{\partial q}\cdot\dfrac{dq}{dw}=p\cdot 3$ | $4\cdot3=12$ |
| **Sum** |  | $\mathbf{36}$ |

Direct check: $L=3w^3$, so $dL/dw=9w^2=36$. ✓ Either path alone would give a wrong answer. In the neuron graph each parameter has only one path, so no addition was needed there.

#### 8. Two misconceptions, refuted

**Misconception 1: "Backpropagation is a different calculus from the chain rule."** Differentiate the one-line formula $L=(\sigma(wx+b)-y)^2$ from the outside in:

$$
\frac{\partial L}{\partial w}=2\bigl(\sigma(z)-y\bigr)\cdot\sigma'(z)\cdot x=2\bigl(-\tfrac12\bigr)\bigl(\tfrac14\bigr)(2)=-\tfrac12.
$$

This is the same three factors as the backward pass. Backpropagation adds no new mathematics. It adds an **organization**: evaluate every factor at stored forward values, and multiply from the loss end so shared prefixes such as $\partial L/\partial z$ are computed once.

**Misconception 2: "Evaluate local derivatives at the inputs."** A tempting mistake is to evaluate $\sigma'$ at the input $x=2$, which gives $\sigma'(2)\approx0.105$. Then $\partial L/\partial w\approx(-1)(0.105)(2)=-0.21$. The correct answer is $-0.5$. The chain rule says $(f\circ g)'(x)=f'(g(x))\cdot g'(x)$: the outer derivative is read at $g(x)$, the **output of the inner function**. That output is exactly the stored node value, here $z=0$.

#### 9. Using the gradient (spiral: gradient descent)

Take one descent step with $\eta=0.1$:

$$
(w,b)\leftarrow(1,-2)-0.1\bigl(-\tfrac12,-\tfrac14\bigr)=(1.05,\,-1.975).
$$

The linear approximation predicts

$$
\Delta L\approx\nabla L\cdot\Delta(w,b)=(-\tfrac12)(0.05)+(-\tfrac14)(0.025)=-0.03125.
$$

Re-running the forward pass gives $z=1.05\cdot2-1.975=0.125$ and $a\approx0.5312$, so $L\approx0.2198$. The actual drop is about $0.030$, and the small gap is the second-order error that the linear approximation ignores.

### Faded Example

> [!question] Faded Example: fill in the blanks  
> **Setup:** $x=2$, $w=\tfrac{\ln 3}{2}\approx0.549$, $b=0$, $y=0$.
>
> **Forward (done for you).** $z=wx+b=\ln 3$. A logarithm undoes an exponential and a negative exponent flips, so $e^{-\ln 3}=\tfrac13$. Hence $a=\sigma(z)=\dfrac{1}{1+1/3}=\dfrac34$.
>
> **Backward (you finish):**
>
> 1. $d=a-y=$ ___ and $L=d^2=$ ___
> 2. $\partial L/\partial d=2d=$ ___, $\ \partial d/\partial a=$ ___, so $\partial L/\partial a=$ ___
> 3. Using the stored $a$: $\sigma'(z)=a(1-a)=$ ___
> 4. $\partial L/\partial z=\partial L/\partial a\cdot\sigma'(z)=$ ___
> 5. $\partial L/\partial w=$ ___ and $\partial L/\partial b=$ ___
> 6. Confirm $\partial L/\partial w$ with the one-line formula $2(\sigma(z)-y)\,\sigma'(z)\,x$.

> [!check]- Answer & Why
>
> 1. $d=\tfrac34$, $L=\tfrac{9}{16}$.
> 2. $\partial L/\partial d=\tfrac32$, $\partial d/\partial a=1$, so $\partial L/\partial a=\tfrac32$.
> 3. $\sigma'(z)=\tfrac34\cdot\tfrac14=\tfrac{3}{16}$. It comes from the **stored** $a$, so no new exponential is needed.
> 4. $\partial L/\partial z=\tfrac32\cdot\tfrac{3}{16}=\tfrac{9}{32}$.
> 5. $\partial L/\partial w=\tfrac{9}{32}\cdot x=\tfrac{9}{32}\cdot2=\tfrac{9}{16}$ and $\partial L/\partial b=\tfrac{9}{32}\cdot1=\tfrac{9}{32}$.
> 6. $2\cdot\tfrac34\cdot\tfrac{3}{16}\cdot2=\tfrac{9}{16}$ ✓.
>
> **Why the signs are positive:** the prediction $\tfrac34$ is above the target $0$, so raising $w$ or $b$ raises $a$ and increases the error. The gradient points uphill, and descent would subtract it. Also, $\partial L/\partial w$ is twice $\partial L/\partial b$ only because $x=2$. The local derivative $\partial z/\partial w=x$ is a stored data value.

### Boundary Conditions & Failure Modes

The procedure assumes every node is differentiable at its stored value, the graph has no loops, and the stored values are current.

| Situation | What breaks | Rule of thumb |
| --- | --- | --- |
| **Saturated sigmoid** ($\lvert z\rvert$ large) | $\sigma'=a(1-a)\approx0$, so everything upstream is multiplied by about $0$ (**vanishing gradient**) | Gradient shrinks even when the prediction is badly wrong |
| **Many sigmoids in a row** | Each contributes a factor $\le\tfrac14$, and $(\tfrac14)^{10}\approx10^{-6}$ | Signal fades with depth |
| **ReLU** $\max(0,z)$ **at $z=0$** | Left slope $0$, right slope $1$: a corner, so not differentiable (like $\lvert x\rvert$) | Libraries commonly pick a convention (often $0$) at exactly $0$, but that is a choice, not a derivative |
| **ReLU for $z<0$** | Local derivative is $0$, so the gradient through this node is blocked | The node is "off" for this example |
| **Stale stored values** | Changing $w$ after the forward pass but reusing old $z,a,d$ | Recompute the forward pass after any change |

> [!question] Predict before you compute  
> Keep $x=2$, $y=1$, $w=1$ but set $b=-12$, so $z=-10$ and the model is *far* more wrong ($a\approx0$ versus target $1$). Is $\lvert\partial L/\partial b\rvert$ bigger or smaller than the $\tfrac14$ from the worked example?

> [!check]- Answer & Why  
> It is much smaller. Here $a=\sigma(-10)\approx4.5\times10^{-5}$, so $\partial L/\partial a=2(a-1)\approx-2$ and $\sigma'=a(1-a)\approx4.5\times10^{-5}$. Therefore $\partial L/\partial z\approx-9\times10^{-5}$, so $\partial L/\partial b\approx-9\times10^{-5}$ and $\partial L/\partial w\approx-1.8\times10^{-4}$. These are thousands of times smaller than in the worked example. A large error does not guarantee a large gradient: the sigmoid node multiplies by almost nothing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> One neuron as before: $z=wx+b$, $a=\sigma(z)$, $L=(a-y)^2$, with $x=4$, $w=\tfrac12$, $b=-2$, $y=0$.  
> (a) Run the forward pass and store $z,a,d,L$.  
> (b) Run the backward pass to get $\partial L/\partial w$ and $\partial L/\partial b$.  
> (c) Take one descent step with $\eta=0.1$.  
> (d) Use the linear approximation to predict $\Delta L$.

> [!check]- Answer & Why  
> (a) $z=\tfrac12\cdot4-2=0$, so $a=\tfrac12$, $d=\tfrac12$, $L=\tfrac14$.
>
> (b) $\partial L/\partial d=2d=1$ and $\partial L/\partial a=1$. With $\sigma'=a(1-a)=\tfrac14$, we get $\partial L/\partial z=\tfrac14$. Then $\partial L/\partial w=\tfrac14\cdot x=1$ and $\partial L/\partial b=\tfrac14$.
>
> (c) $w\leftarrow0.5-0.1(1)=0.4$ and $b\leftarrow-2-0.1(0.25)=-2.025$. Both gradient entries are positive because $a=\tfrac12$ is above the target $0$, so descent lowers $w$ and $b$.
>
> (d) $\Delta L\approx(1)(-0.1)+(\tfrac14)(-0.025)=-0.10625$.
>
> Re-running the forward pass gives $z=-0.425$, $a\approx0.395$ and $L\approx0.156$. The true drop is about $0.094$, a little smaller than predicted, because the linear approximation ignores curvature.

> [!question] Problem 2 (transfer to a new graph)  
> Now the weight is used twice: $p=w\,x$, $q=w\,b$, $z=p+q$, $a=\sigma(z)$, $L=(a-y)^2$, with $x=3$, $w=0$, $b=-1$, $y=1$. Draw the graph, then compute $\partial L/\partial w$ (careful: two paths) and $\partial L/\partial b$. Explain the value of $\partial L/\partial b$ even though the prediction is wrong.

> [!check]- Answer & Why  
> Forward: $p=0$, $q=0$, $z=0$, $a=\tfrac12$, $d=-\tfrac12$, $L=\tfrac14$.
>
> Backward: $\partial L/\partial a=2d=-1$, $\partial L/\partial z=(-1)(\tfrac14)=-\tfrac14$. Since $z=p+q$, both $\partial z/\partial p$ and $\partial z/\partial q$ equal $1$, so $\partial L/\partial p=\partial L/\partial q=-\tfrac14$.
>
> For $w$, add the two paths. Via $p$: $(-\tfrac14)\cdot\partial p/\partial w=(-\tfrac14)(x)=-\tfrac34$. Via $q$: $(-\tfrac14)\cdot\partial q/\partial w=(-\tfrac14)(b)=+\tfrac14$. The sum is $\partial L/\partial w=-\tfrac12$. Cross-check: $z=w(x+b)$, so $\partial z/\partial w=x+b=2$ and $(-\tfrac14)(2)=-\tfrac12$. ✓
>
> For $b$, there is one path: $\partial L/\partial b=(-\tfrac14)\cdot\partial q/\partial b=(-\tfrac14)(w)=0$.
>
> The gradient is zero not because $b$ never matters, but because $b$'s influence is multiplied by the stored value $w=0$. Nudging $b$ has no first-order effect *at this point*. A local derivative can depend on the other parameters' stored values.

### Retention Anchors

**Decision triggers**

- A scalar loss is built from many simple steps, and you need its sensitivity to several parameters. Run forward and store every node, then run backward from $\partial L/\partial L=1$.
- A node is $\sigma$. Its local derivative is $a(1-a)$, computed from the stored $a$.
- A node feeds two or more later nodes. Add the contributions from each path.

**Invariants**

- Every backward step is: sensitivity at the parent $=\sum_{\text{children}}$ (sensitivity at the child) $\times$ (local derivative of the child with respect to the parent).
- Local derivatives are evaluated at the **stored forward values**, never at the raw inputs.
- Jacobian shapes must chain. For a scalar loss, the result has one entry per parameter, and $\nabla L$ is that row written as a vector.
- $0<\sigma'\le\tfrac14$, with the maximum at $z=0$.

**Common error traps**

- Using $\sigma'(x)$ instead of $\sigma'(z)$.
- Forgetting to add across paths, or adding when there is only one path.
- Writing $\partial z/\partial w=w$ instead of $x$. The local derivative is the *other* factor.
- Reusing stale stored values after a parameter changed.
- Trusting a tiny gradient at a saturated sigmoid, or a ReLU "derivative" at exactly $0$.

The next unit carries these gradient tools into a physics setting.
