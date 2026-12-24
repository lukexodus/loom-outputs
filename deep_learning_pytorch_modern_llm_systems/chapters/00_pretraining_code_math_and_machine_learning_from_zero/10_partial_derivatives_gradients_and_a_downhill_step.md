## Partial Derivatives, Gradients, and a Downhill Step

### Advance Organizer

**Where this sits.** You can already find the slope of a function with one input, using derivative rules and the chain rule (ch00.it09). You can also multiply lists of numbers with a dot product (ch00.it07).

**The problem.** Suppose a number measures how wrong a guess is, and it depends on **two** adjustable inputs. Think of them as two knobs. Which way should you turn each knob, and how far?

**What you will be able to do.** Compute a slope for each knob, pack the two slopes into one list, take one step that reduces the error, and tell when a step is too big.

**Two words used throughout:**

- **Error** means guess minus target.
- **Squared error** means error × error. It is never negative, and it is zero only when the guess hits the target.

Our running case has knobs $w$ and $b$, a guess of $2w + b$, and a target of $7$:

$$
E(w, b) = (2w + b - 7)^2
$$

At $w=1, b=1$ the guess is $3$, the error is $-4$, and $E = 16$.

> [!question] Entry Prediction  
> Raising $w$ a little lowers $E$, and raising $b$ a little also lowers $E$. So you raise both.
>
> - A small move adds $0.8$ to $w$ and $0.4$ to $b$.
> - A big move is five times that: add $4$ to $w$ and $2$ to $b$.
>
> Compared with the starting value of $16$, what does the big move do?  
> **A)** Lowers $E$ five times as much as the small move. **B)** Lowers $E$, but by less than five times as much. **C)** Leaves $E$ higher than $16$.
>
> Commit to a letter and a reason before opening.

> [!check]- Answer & Why  
> **C.** The small move gives $(w,b) = (1.8, 1.4)$, so the error is $-2$ and $E = 4$. The big move gives $(5, 3)$, so the error is $+6$ and $E = 36$.
>
> **Why:** "raising helps" was measured *at the starting point*. The big move goes so far past the target that the guess is now too high by more than it was too low. A slope is local information and says nothing certain about faraway points.

---

### Concrete-to-Abstract Model

#### Step 1: Turn one knob at a time

Start at $(w,b) = (1,1)$. Nudge one knob by $0.001$, **hold the other still**, and use a finite-difference estimate (change in output divided by change in input).

| What moved | New $E$ | Change in $E$ ÷ 0.001 |
| --- | --- | --- |
| nothing | $16$ | (starting point) |
| $w \to 1.001$ | $15.984004$ | $\approx -16$ |
| $b \to 1.001$ | $15.992001$ | $\approx -8$ |

Each knob has its own slope. Here $w$ affects $E$ about twice as strongly as $b$, because the guess $2w+b$ counts $w$ twice.

#### Step 2: Name it (partial derivative)

A **partial derivative** is the ordinary derivative with respect to one input while every other input is held fixed. It is written $\frac{\partial E}{\partial w}$ and read "partial E, partial w". The curly $\partial$ signals that other inputs exist and are being frozen.

You can get it exactly with the chain rule. Let $r = 2w + b - 7$ (the error), so $E = r^2$.

| Partial | Outer slope | × Inner slope (other knob frozen) | At $(1,1)$, $r=-4$ |
| --- | --- | --- | --- |
| $\frac{\partial E}{\partial w}$ | $2r$ | $\times\ 2$ | $-16$ |
| $\frac{\partial E}{\partial b}$ | $2r$ | $\times\ 1$ | $-8$ |

These match the nudge table.

#### Step 3: Pack the slopes together (gradient vector)

The **gradient vector** is the list of all the partial derivatives, in the same order as the inputs. Its symbol is $\nabla E$, read "gradient of E" (the triangle is called "nabla").

$$
\nabla E = \left(\frac{\partial E}{\partial w},\ \frac{\partial E}{\partial b}\right) = (-16,\ -8) \text{ at } (1,1)
$$

The gradient changes from point to point. At another $(w,b)$ the error $r$ differs, so both entries differ.

#### Step 4: Why the gradient tells you which way to go

For a *small* change $(\Delta w, \Delta b)$, where $\Delta$ means "change in", each knob contributes its slope times its movement:

$$
\Delta E \approx \frac{\partial E}{\partial w}\Delta w + \frac{\partial E}{\partial b}\Delta b
$$

The right side is the **dot product** of the gradient with the change.

Now choose the change to be the gradient times a small negative number, $-\eta$:

$$
\Delta E \approx -\eta \left[\left(\frac{\partial E}{\partial w}\right)^2 + \left(\frac{\partial E}{\partial b}\right)^2\right]
$$

Squares are never negative, so this estimate is never positive. **That is why the minus sign goes downhill.**

#### Step 5: The update rule (learning rate)

A **gradient-descent update** moves every input against its own partial derivative:

$$
w_{\text{new}} = w - \eta \frac{\partial E}{\partial w}, \qquad b_{\text{new}} = b - \eta \frac{\partial E}{\partial b}
$$

The number $\eta$ (Greek "eta") is the **learning rate**. It is a positive number that *you choose*, and it scales the size of the step.

```mermaid
flowchart TD
    P["Old point: w = 1, b = 1"] --> R["Error r = 2w + b - 7 = -4"]
    R --> E["Squared error E = 16"]
    R --> GW["Partial for w: 4r = -16"]
    R --> GB["Partial for b: 2r = -8"]
    GW --> G["Gradient = (-16, -8)"]
    GB --> G
    G --> U["Subtract 0.05 times gradient from old point"]
    P --> U
    U --> N["New point: w = 1.8, b = 1.4, E = 4"]
    N -.->|"recompute the gradient, then repeat"| P
```

**Invariant to carry with you:** compute *all* partial derivatives at the old point, then move *all* inputs together. The promise of going downhill holds only for a small enough step.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: one step, then different step sizes

Start at $(1,1)$ with $\eta = 0.05$.

| Line of work | Result | Why this line |
| --- | --- | --- |
| $r = 2(1) + 1 - 7$ | $-4$ | Both partials need the error. |
| $\nabla E = (4r,\ 2r)$ | $(-16, -8)$ | Chain rule, one knob at a time. |
| $w = 1 - 0.05(-16)$ | $1.8$ | Subtracting a negative raises $w$. |
| $b = 1 - 0.05(-8)$ | $1.4$ | Uses the gradient from the **old** point. |
| $E = (3.6 + 1.4 - 7)^2$ | $4$ | Verify that $E$ fell from $16$. |

**Common slip:** updating $w$ first and then computing the slope for $b$ at the new $w$ gives $b = 1.24$ instead of $1.4$. That is a different procedure from the update rule above.

**When is a step too big?** Substitute the update into the error:

$$
r_{\text{new}} = 2(w - 4\eta r) + (b - 2\eta r) - 7 = r\,(1 - 10\eta)
$$

So $E_{\text{new}} = E\,(1-10\eta)^2$. The error shrinks only if $1 - 10\eta$ lies between $-1$ and $1$, which means $0 < \eta < 0.2$.

| $\eta$ | Estimated change $-320\eta$ | New $E$ | Actual change | What happened |
| --- | --- | --- | --- | --- |
| $0.001$ | $-0.32$ | $15.6816$ | $-0.3184$ | Estimate is very close |
| $0.05$ | $-16$ | $4$ | $-12$ | Lower, estimate is rough |
| $0.1$ | $-32$ | $0$ | $-16$ | Lands on the target |
| $0.2$ | $-64$ | $16$ | $0$ | Overshoots to the mirror-image error |
| $0.25$ | $-80$ | $36$ | $+20$ | **Higher than the start** |

The limit $0.2$ belongs to **this** function. Another function has a different limit, so do not memorize the number.

#### Run it and check yourself

```python
def E(w, b):
    r = 2 * w + b - 7              # error: guess minus target
    return r ** 2

def grad_E(w, b):
    r = 2 * w + b - 7
    return 4 * r, 2 * r            # two values: slope for w, slope for b

def step(w, b, lr):                # lr = learning rate (eta)
    gw, gb = grad_E(w, b)          # both slopes come from the OLD point
    return w - lr * gw, b - lr * gb

# Self-test: the formulas agree with finite differences
h = 0.000001
fd_w = (E(1 + h, 1) - E(1, 1)) / h
fd_b = (E(1, 1 + h) - E(1, 1)) / h
gw, gb = grad_E(1, 1)
assert abs(fd_w - gw) < 0.001
assert abs(fd_b - gb) < 0.001

for lr in [0.05, 0.1, 0.2, 0.25]:
    w, b = step(1, 1, lr)
    print(lr, round(w, 4), round(b, 4), round(E(w, b), 4))
```

Expected output:

```plaintext
0.05 1.8 1.4 4.0
0.1 2.6 1.8 0.0
0.2 4.2 2.6 16.0
0.25 5.0 3.0 36.0
```

#### Faded example: fill in the blanks

> [!question] Your turn  
> Let $E(w,b) = (3w + b - 5)^2$ and start at $(w,b) = (2,1)$. The error is $r = 2$ and $E = 4$.
>
> 1. $\frac{\partial E}{\partial w} = 2r \times \underline{\quad} = \underline{\quad}$
> 2. $\frac{\partial E}{\partial b} = 2r \times \underline{\quad} = \underline{\quad}$
> 3. With $\eta = 0.02$, the new point is $(\underline{\quad}, \underline{\quad})$ and the new $E$ is $\underline{\quad}$.
> 4. With $\eta = 0.15$, does $E$ go up or down? Show the numbers.

> [!check]- Answer & Why
>
> 1. $2r \times 3 = 12$. The inner slope is $3$ because the guess counts $w$ three times.
> 2. $2r \times 1 = 4$.
> 3. $w = 2 - 0.02(12) = 1.76$ and $b = 1 - 0.02(4) = 0.92$. The new error is $1.2$, so $E = 1.44$.
> 4. **Up.** $w = 0.2$ and $b = 0.4$ give an error of $-4$, so $E = 16$, which is above $4$.
>
> **Why:** both gradient entries are positive, so both knobs must decrease. At $\eta = 0.15$ the direction is still right at the start, but the distance carries the guess far past the target.

#### Misconception 1: "The gradient points straight at the minimum"

The **minimum** is the lowest output. Take a squared error with two error terms added together:

$$
G(a,b) = (a-3)^2 + (2b-2)^2
$$

Its lowest value is $0$, at $(3,1)$. The partials are $2(a-3)$ and $8(b-1)$. At $(7,3)$ the gradient is $(8, 16)$.

- The **downhill** direction $(-8,-16)$ goes 1 unit left for every **2 units down**.
- The **direct line** to $(3,1)$ goes 2 units left for every **1 unit down**.

These are clearly different. The picture uses **contour lines**: each oval joins points with the same output, like height lines on a hiking map.

**Contours of G: gradient, downhill step, and direct line (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Contours of G with gradient and downhill step (svg_diagram)</title>  
<g fill="none" stroke="`#888888`" stroke-width="1.2">  
<ellipse cx="280" cy="160" rx="226.3" ry="113.1" />  
<ellipse cx="280" cy="160" rx="120" ry="60" />  
<ellipse cx="280" cy="160" rx="40" ry="20" />  
</g>  
<text x="64" y="140">G=32</text>  
<text x="168" y="150">G=9</text>  
<text x="266" y="195">G=1</text>  
<line x1="440" y1="80" x2="280" y2="160" stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="440" y1="80" x2="465" y2="30" stroke="`#e8590c`" stroke-width="3" />  
<polygon points="465,30 465,41.1 456,36.7" fill="`#e8590c`" />  
<line x1="440" y1="80" x2="400" y2="160" stroke="`#2f9e44`" stroke-width="3" />  
<polygon points="400,160 409,153.3 400,148.9" fill="`#2f9e44`" />  
<line x1="400" y1="160" x2="344" y2="272" stroke="`#2f9e44`" stroke-width="1.5" stroke-dasharray="2 4" />  
<circle cx="440" cy="80" r="5" />  
<circle cx="280" cy="160" r="5" />  
<circle cx="344" cy="272" r="4" />  
<text x="453" y="22" text-anchor="end">+gradient (uphill)</text>  
<text x="430" y="70" text-anchor="end">start (7,3): G=32</text>  
<text x="350" y="106" text-anchor="end">direct line</text>  
<text x="428" y="125">η=0.125</text>  
<text x="408" y="181">(6,1): G=9</text>  
<text x="272" y="148" text-anchor="end">minimum (3,1)</text>  
<text x="336" y="294" text-anchor="end">η=0.3: G=33.9</text>  
<path d="M30 270 L30 320 L80 320" fill="none" stroke="`#888888`" />  
<text x="86" y="324">a</text>  
<text x="26" y="262">b</text>  
</svg>

**Repair:** the downhill direction is the *locally steepest* way down. Among tiny steps of equal length, it lowers the output fastest (stated here as a fact, not proved). It does not know where the minimum is. That is why you recompute the gradient after every step.

In the running example $E$, the downhill direction happens to aim at the nearest zero-error point. That is a special property of a single squared error with a guess like $2w+b$, not a general rule.

#### Misconception 2: "Moving along the gradient lowers the output"

It does the **opposite** for a small step. At $(1,1)$, *add* $0.05 \times (-16,-8)$ to get $(0.2, 0.6)$. The error is $-6$ and $E = 36$, up from $16$.

**Repair:** the gradient points **uphill**. Gradient descent *subtracts* it.

#### Boundary: what a zero gradient does and does not tell you

If every partial derivative is $0$, the update subtracts nothing, so you stay put. That happens at three different kinds of point. Each function below has gradient $(0,0)$ at $(0,0)$.

| Function | Value at $(0.1, 0)$ | Value at $(0, 0.1)$ | Kind of point at $(0,0)$ |
| --- | --- | --- | --- |
| $x^2 + y^2$ | $+0.01$ | $+0.01$ | **Minimum**: every nearby point is higher |
| $-x^2 - y^2$ | $-0.01$ | $-0.01$ | **Maximum**: every nearby point is lower |
| $x^2 - y^2$ | $+0.01$ | $-0.01$ | **Saddle**: up one way, down another, like a horse saddle |

The two sample points illustrate each case. For these functions, the signs of the squared terms show that the pattern holds all around. In general, finding one higher and one lower neighbor rules out both a minimum and a maximum, but checking two neighbors cannot *prove* a minimum.

**Other limits of the method:**

- The partial derivatives must exist where you use them. A sharp corner breaks this.
- A downhill step leads toward *lower* values nearby. It does not guarantee the lowest value anywhere.

---

### Exit Check (Production & Transfer)

Close the sections above and work on paper.

> [!question] Exit 1: Explain the cause  
> A friend says: "I subtracted the gradient, so the output *must* have gone down." In two or three sentences, explain why subtracting usually works and why the word "must" is wrong.

> [!check]- Answer & Why  
> For a small step, the change in output is approximately the dot product of the gradient and the change. With change $= -\eta \times$ gradient, this equals $-\eta$ times a sum of squares, so it is negative whenever the gradient is not zero.
>
> "Must" is wrong because this is only a **local approximation**. With a large $\eta$, the slopes change along the way and the step can overshoot to a higher output. With a zero gradient, nothing moves at all.

> [!question] Exit 2: New function, no scaffolding  
> Let $H(x,y) = (xy - 6)^2$. The two knobs are now **multiplied**.
>
> 1. At $(2,2)$, compute $H$ and its gradient.
> 2. Take one step with $\eta = 0.05$, and separately one with $\eta = 0.25$. Which one raises $H$?
> 3. Compute the gradient at $(0,0)$. Is that point a minimum, maximum, or saddle? Test nearby points to justify your answer.
> 4. Write Python functions for $H$, its gradient, and one update step, with `assert` tests.

> [!check]- Answer & Why  
> **1.** The error is $-2$, so $H = 4$. Holding $y$ fixed, the inner slope for $x$ is $y$. Holding $x$ fixed, the inner slope for $y$ is $x$.
>
> $$
> \nabla H = (2(xy-6)\,y,\ \ 2(xy-6)\,x) = (-8, -8)
> $$
>
> **2.** With $\eta = 0.05$ the point is $(2.4, 2.4)$ and $H = 0.0576$, which is lower. With $\eta = 0.25$ the point is $(4,4)$ and $H = 100$, which is higher. The product jumps from $4$ to $16$, far past the target $6$.
>
> **3.** The gradient is $(0,0)$ and $H = 36$. At $(0.1, 0.1)$, $H = 35.8801$ (lower). At $(0.1, -0.1)$, $H = 36.1201$ (higher). It is a **saddle**. Gradient descent started exactly there never moves, even though the error is large.
>
> **4.**
>
> 
>
```python
def H(x, y):
    return (x * y - 6) ** 2

def grad_H(x, y):
    r = x * y - 6
    return 2 * r * y, 2 * r * x

def step_H(x, y, lr):
    gx, gy = grad_H(x, y)
    return x - lr * gx, y - lr * gy

x1, y1 = step_H(2, 2, 0.05)
assert abs(x1 - 2.4) < 0.000001 and abs(y1 - 2.4) < 0.000001
assert H(x1, y1) < H(2, 2)

x2, y2 = step_H(2, 2, 0.25)
assert H(x2, y2) > H(2, 2)

assert grad_H(0, 0) == (0, 0)
```
>
> **If you missed part 1:** the usual cause is treating the frozen knob as if it disappears. In a sum, a frozen term has slope zero. In a product, the frozen knob stays as a multiplier.

**Pass gate:** you are ready to move on when you can do Exit 2, parts 1 to 3, without looking anything up and can explain Exit 1 in your own words.

---

### Retention Anchors

**Core primitives**

- **Partial derivative:** the slope for one input, with the others frozen.
- **Gradient:** all the partial derivatives, listed in input order.
- **Update:** new point = old point $- \eta \times$ gradient at the old point.

**Causal edges**

- Small change in output ≈ gradient · change in inputs.
- Change $= -\eta \times$ gradient → that dot product is zero or negative → the output falls, if the step is small enough.
- Step too large → the local estimate fails → the output can rise.

**Boundary conditions**

- The gradient points uphill. Its negative is the local downhill direction, which need not aim at the minimum.
- A zero gradient can mark a minimum, a maximum, or a saddle. It can also occur at other flat points, so check the neighbors.
- A safe learning rate depends on the function and on where you are.
