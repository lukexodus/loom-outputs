## Walking Downhill in One and Two Dimensions

### Advance Organizer

**Goal.** By the end you can trace gradient descent by hand on a quadratic, predict its behaviour before running it, and write the loop yourself.

**Two refreshers.**

- A **partial derivative** is the slope with respect to one input while the others are held fixed, and the **gradient** $\nabla L$ collects these slopes into a vector pointing in the steepest-ascent direction (ch00.it12).
- The **normal equations** solve for the best linear-regression weights in one direct calculation (ch02.it02).

**When the procedure applies.** You have a loss $L(w)$, you can compute its gradient, and you want weights $w$ that make $L$ small. It matters most when no direct formula exists or the formula is too costly. We practise on quadratics because there we can check every answer.

**Four new ideas.**

| Term | Plain meaning |
| --- | --- |
| Update rule | How to get the next $w$ from the current one |
| Learning rate $\eta$ ("eta") | A positive number that scales each step |
| Convergence / divergence | Whether the steps settle on a value or run away |
| Stopping criterion | The test that ends the loop |

Each successive value $w_0, w_1, w_2, \dots$ is called an **iterate**.

### Entry Prediction

> [!question] Entry Prediction  
> Let $L(w) = (w-3)^2$, so the best weight is $w = 3$. Start at $w_0 = 0$ and repeat $w \leftarrow w - \eta L'(w)$, where the arrow means "replace $w$ with".
>
> Try $\eta = 0.1$, $0.4$, $0.9$ and $1.1$. Which gets close to 3 fastest? What does $1.1$ do? Write down your guess.

> [!check]- Answer & Why  
> $\eta = 0.4$ is fastest. $\eta = 0.9$ jumps back and forth across 3 and is exactly as slow as $\eta = 0.1$. $\eta = 1.1$ moves farther from 3 on every step.
>
> The step is $\eta$ times the slope. If it is large enough, it carries you past the bottom to a point even higher than where you began.

### Conceptual Why + Worked Example

#### Why subtract the slope?

At $w=0$ the slope is $L'(0) = -6$. A negative slope means the loss falls as $w$ increases, so we should move right. Subtracting a negative number does that:

$$
w_{\text{new}} = w - \eta\, L'(w)
$$

With several weights, the same **update rule** uses the gradient:

$$
w \leftarrow w - \eta \nabla L(w)
$$

$\nabla L$ points steepest uphill, so $-\nabla L$ points steepest downhill. This is a statement about the ground right where you stand. It does not promise that a long step still goes down.

#### Worked trace: $\eta = 0.1$

Here $L'(w) = 2(w-3)$.

| $k$ | $w_k$ | slope $L'(w_k)$ | step $-\eta L'$ | loss $L(w_k)$ | Why |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | −6 | +0.6 | 9 | Negative slope, so move right |
| 1 | 0.6 | −4.8 | +0.48 | 5.76 | Flatter here, so the step shrinks |
| 2 | 1.08 | −3.84 | +0.384 | 3.6864 | Still left of 3 |
| 3 | 1.464 |  |  | 2.359296 | Each gap to 3 is 0.8 times the last |

#### Where the 0.8 comes from

Track the **error** $e = w - 3$, the signed distance from the best weight:

$$
e_{\text{new}} = (w - \eta\cdot 2(w-3)) - 3 = (1 - 2\eta)\,e
$$

Every step multiplies the error by the same number $r = 1-2\eta$. So $e_k = r^k e_0$.

| $\eta$ | $r$ | iterates from 0 | behaviour |
| --- | --- | --- | --- |
| 0.1 | 0.8 | 0, 0.6, 1.08, 1.464 | crawls |
| 0.4 | 0.2 | 0, 2.4, 2.88, 2.976 | settles quickly |
| 0.9 | −0.8 | 0, 5.4, 1.08, 4.536 | oscillates, shrinking |
| 1.1 | −1.2 | 0, 6.6, −1.32, 8.184 | explodes |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 350" width="100%" role="img" aria-label="Iterates for four learning rates (svg_diagram)">  
<title>Iterates for four learning rates (svg_diagram)</title>  
<text x="8" y="18" font-size="13" fill="currentColor">Jumps along the w-axis (svg_diagram)</text>  
<line x1="350" y1="28" x2="350" y2="330" stroke="`#2b8a3e`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="356" y="342" font-size="12" fill="`#2b8a3e`">best w = 3</text>  
<g stroke="currentColor" stroke-opacity="0.25">  
<line x1="140" y1="60" x2="600" y2="60" /><line x1="140" y1="140" x2="600" y2="140" /><line x1="140" y1="220" x2="600" y2="220" /><line x1="140" y1="300" x2="600" y2="300" />  
</g>  
<g font-size="13" fill="currentColor">  
<text x="8" y="64">η = 0.1 crawl</text><text x="8" y="144">η = 0.4 settle</text><text x="8" y="224">η = 0.9 oscillate</text><text x="8" y="304">η = 1.1 explode</text>  
</g>  
<g fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)">  
<path d="M230,60 Q242,40 254,60" /><path d="M254,60 Q263.6,40 273,60" /><path d="M273,60 Q281,42 289,60" />  
<path d="M230,140 Q278,104 326,140" /><path d="M326,140 Q335.5,122 345,140" />  
<path d="M230,220 Q338,184 446,220" /><path d="M446,220 Q359.5,256 273,220" /><path d="M273,220 Q342,184 411,220" />  
<path d="M230,300 Q362,264 494,300" /><path d="M494,300 Q335.5,336 177,300" /><path d="M177,300 Q367,264 557,300" />  
</g>  
<g fill="currentColor">  
<circle cx="230" cy="60" r="5" /><circle cx="289" cy="60" r="3" /><circle cx="230" cy="140" r="5" /><circle cx="349" cy="140" r="3" /><circle cx="230" cy="220" r="5" /><circle cx="411" cy="220" r="3" /><circle cx="230" cy="300" r="5" /><circle cx="557" cy="300" r="3" />  
</g>  
<text x="214" y="42" font-size="11" fill="currentColor">start</text>  
</svg>

**Misconception refuted: "a larger learning rate always converges faster."** $\eta=0.9$ is nine times $\eta = 0.1$, yet $\lvert r\rvert = 0.8$ for both. Their distances to 3 are identical at every step. Going from 0.9 to 1.1 turns convergence into explosion.

#### The general rule

The **curvature** $c$ is the second derivative $L''(w)$: how fast the slope changes as you move. For a quadratic $L(w)=\frac{c}{2}(w-w^*)^2$ with $c>0$, it is constant, and $w^*$ is the best weight. Then $r = 1 - \eta c$.

**Convergence** means the distance to $w^*$ shrinks toward 0. In this unit, **divergence** means it grows without bound.

| Range of $\eta$ | $r$ | Result |
| --- | --- | --- |
| $0<\eta<1/c$ | between 0 and 1 | approaches from one side |
| $\eta = 1/c$ | 0 | lands in one step |
| $1/c<\eta<2/c$ | between −1 and 0 | oscillates and converges |
| $\eta = 2/c$ | −1 | bounces forever, never converges |
| $\eta>2/c$ | below −1 | diverges |

For our example $c=2$, so you need $\eta < 1$.

#### Two weights

Take $L(w_1,w_2) = \tfrac12(10w_1^2 + w_2^2)$. The best point is $(0,0)$. The gradient is $(10w_1,\ w_2)$.

There is no $w_1w_2$ term, so each weight follows its own 1D rule: $r_1 = 1-10\eta$ and $r_2 = 1-\eta$. Start at $(1,1)$ with $\eta = 0.15$:

| $k$ | $(w_1, w_2)$ | gradient | Why |
| --- | --- | --- | --- |
| 0 | (1, 1) | (10, 1) | $w_1$ direction is ten times steeper here |
| 1 | (−0.5, 0.85) | (−5, 0.85) | $w_1$ overshot because $r_1=-0.5$ |
| 2 | (0.25, 0.7225) | (2.5, 0.7225) | $w_2$ creeps because $r_2=0.85$ |
| 3 | (−0.125, 0.614125) |  | zigzag in $w_1$, crawl in $w_2$ |

One $\eta$ serves both weights. Convergence needs $\eta < 2/10 = 0.2$ **and** $\eta < 2/1 = 2$. **The sharpest curvature sets the limit.** At $\eta=0.25$, $r_2 = 0.75$ behaves well, but $r_1=-1.5$ wrecks the run.

#### When to stop

You normally do not know $w^*$, so you cannot measure the distance to it. A **stopping criterion** uses things you can measure.

```mermaid
flowchart TD
    A["Start at w0"] --> B["Compute g, the gradient at w"]
    B --> C{"Is g huge or not a number?"}
    C -- yes --> X["Stop: blew up"]
    C -- no --> D{"Is the norm of g below tol?"}
    D -- yes --> E["Stop: small gradient"]
    D -- no --> F["Update w = w - eta * g"]
    F --> G{"Step budget used up?"}
    G -- no --> B
    G -- yes --> H["Stop: max steps, not finished"]
```

Here `tol` (tolerance) is the threshold you choose for "small enough".

#### The loop in code

```python
import numpy as np

def gradient_descent(grad, w0, eta, tol=1e-6, max_steps=1000):
    """Return (w, number_of_updates, status)."""
    w = np.array(w0, dtype=float)
    for step in range(max_steps):
        g = grad(w)
        size = np.linalg.norm(g)
        if not np.isfinite(size) or size > 1e12:
            return w, step, "blew_up"
        if size < tol:
            return w, step, "small_gradient"
        w = w - eta * g                      # the update rule
    return w, max_steps, "max_steps"

loss = lambda w: np.sum((w - 3.0) ** 2)
grad = lambda w: 2.0 * (w - 3.0)

# Check the gradient before trusting the loop (central difference)
h = 1e-5
numeric = (loss(np.array([h])) - loss(np.array([-h]))) / (2 * h)
assert np.isclose(numeric, grad(np.array([0.0]))[0])

w, steps, status = gradient_descent(grad, [0.0], eta=0.4)
assert status == "small_gradient" and steps == 10

assert gradient_descent(grad, [0.0], eta=1.1)[2] == "blew_up"
assert gradient_descent(grad, [0.0], eta=1.0)[2] == "max_steps"   # bounces 0, 6, 0, 6
```

Returning a status matters: the returned `w` means something different for each exit.

### Faded Example

$$
L(w_1,w_2) = 2(w_1-1)^2 + 0.25\,(w_2+2)^2
$$

Start at $(0,0)$ with $\eta = 0.4$. The first step is done for you.

- Gradient: $\big(4(w_1-1),\ 0.5(w_2+2)\big)$
- At $(0,0)$: $g_0 = (-4,\ 1)$
- Update: $(0,0) - 0.4\,(-4, 1) = (1.6,\ -0.4)$

> [!question] Fill in the blanks
>
> 1. $g_1 = (\_\_,\ \_\_)$
> 2. $w$ after the second step $= (\_\_,\ \_\_)$
> 3. $r_1 = \_\_$ and $r_2 = \_\_$
> 4. The largest safe $\eta$ is anything below $\_\_$.
> 5. At $\eta = 0.6$, what happens to each weight?

> [!check]- Answer & Why
>
> 1. $g_1 = (4(0.6),\ 0.5(1.6)) = (2.4,\ 0.8)$. The first slope changed sign because $w_1$ passed its best value, 1.
> 2. $(1.6 - 0.96,\ -0.4 - 0.32) = (0.64,\ -0.72)$.
> 3. The curvatures are 4 and 0.5, so $r_1 = 1 - 0.4(4) = -0.6$ and $r_2 = 1-0.4(0.5) = 0.8$. Check: the error in $w_1$ went $-1 \to 0.6 \to -0.36$.
> 4. $2/4 = 0.5$. The sharper direction decides.
> 5. $r_1 = -1.4$, so $w_1$ diverges. $r_2 = 0.7$, so $w_2$ converges. The run as a whole diverges.

### Boundary Conditions & Failure Modes

#### 1. Curvature that changes from place to place

The fixed limit $2/c$ is exact for quadratics. Take $L = w^4$, where $L' = 4w^3$, with $\eta = 0.1$:

- From $w=1$: the next value is $1 - 0.4 = 0.6$, which is closer to 0.
- From $w=3$: the next value is $3 - 10.8 = -7.8$, which is much farther.

The same $\eta$ is safe in one region and explosive in another, because $L'' = 12w^2$ grows with $\lvert w\rvert$.

#### 2. The sharpest direction may not be an axis

Take $L = w_1^2 + w_2^2 + 1.8\,w_1w_2$. Holding one weight fixed, each curvature is 2, which suggests $\eta < 1$. Now try $\eta = 0.6$ from $(1,1)$: the gradient is $(3.8, 3.8)$ and the next point is $(-1.28, -1.28)$. It is diverging.

Along the diagonal the curvature is 3.8, so the real limit is $2/3.8 \approx 0.53$. With a $w_1w_2$ term, you cannot read the limit from one weight at a time.

#### 3. A small gradient is not the same as being close

**Misconception refuted: "a small gradient guarantees a near-optimal solution."** Take $L = 0.001(w-50)^2$ and start at $w=0$ with `tol = 0.2`. The gradient is $-0.1$, so the loop stops **before taking a single step**, 50 away from the answer.

For a 1D quadratic, $\lvert w - w^*\rvert = \lvert L'(w)\rvert / c$. When $c$ is tiny, a tiny slope can hide a large distance.

A zero slope also need not mark a low point. For $L = w^4 - 2w^2$, the slope at $w=0$ is zero, but $L''(0) = -4$, so it is a maximum. A loop started there never moves.

#### 4. Other traps

| Trap | What happens |
| --- | --- |
| Summing the loss over $n$ rows instead of averaging | Gradient and curvature become $n$ times larger, so the safe $\eta$ is $n$ times smaller |
| Flipping the sign to $w + \eta\nabla L$ | You walk uphill |
| Reading `max_steps` as success | The run only used up its budget |
| Treating convergence as proof of a good model | It concerns training loss only; judge prediction on a held-out test set |

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Use paper and a blank file.

#### A. Hand trace

> [!question] A  
> $L(w) = 3(w+1)^2$, $w_0 = 1$, $\eta = 0.25$.
>
> 1. Compute $w_1, w_2, w_3$.
> 2. Name the behaviour.
> 3. Give the range of positive $\eta$ that converges.
> 4. After how many updates is $\lvert L'(w_k)\rvert < 0.1$ for the first time?

> [!check]- Answer & Why
>
> 1. $L' = 6(w+1)$, giving $w_1 = -2$, $w_2 = -0.5$, $w_3 = -1.25$.
> 2. Oscillating convergence: $r = 1 - 0.25(6) = -0.5$.
> 3. $0 < \eta < 2/6 = 1/3$.
> 4. $\lvert L'(w_k)\rvert = 12(0.5)^k$. At $k=6$ it is 0.1875 and at $k=7$ it is 0.09375, so **7**.

#### B. Build it

> [!question] B  
> Fit $\hat y = b + mx$ by gradient descent on the **mean** squared error, with  
> `x = [-2, -1, 0, 1, 2]` and `y = [-3, -2, 1, 2, 7]`.
>
> 1. Derive both partial derivatives.
> 2. Find the safe range of $\eta$.
> 3. Predict what happens at $\eta = 0.6$.
> 4. From a blank file, write the loop, a gradient check, and an assert comparing your result with the closed-form slope and intercept.

> [!check]- Answer & Why  
> **1.** $\partial L/\partial b = \frac{2}{n}\sum (b + mx_i - y_i)$ and $\partial L/\partial m = \frac{2}{n}\sum (b+mx_i-y_i)x_i$. Since $\sum x_i = 0$, $\sum y_i = 5$, $\sum x_i^2 = 10$ and $\sum x_iy_i = 24$, these become $2b - 2$ and $4m - 9.6$.
>
> **2.** The weights do not interact. The curvatures are 2 and 4, so $0<\eta<0.5$.
>
> **3.** $r_b = -0.2$ and $r_m = -1.4$. The intercept settles while the slope diverges.
>
> **4.** The closed form gives $m = 24/10 = 2.4$ and $b = \bar y - m\bar x = 1$.
>
> 
>
```python
import numpy as np

x = np.array([-2., -1., 0., 1., 2.])
y = np.array([-3., -2., 1., 2., 7.])

def loss(w):                          # w = [b, m]
    return np.mean((w[0] + w[1] * x - y) ** 2)

def grad(w):
    r = w[0] + w[1] * x - y
    return np.array([2 * np.mean(r), 2 * np.mean(r * x)])

def descend(w0, eta, tol=1e-6, max_steps=1000):
    w = np.array(w0, dtype=float)
    for step in range(max_steps):
        g = grad(w)
        size = np.linalg.norm(g)
        if not np.isfinite(size) or size > 1e12:
            return w, step, "blew_up"
        if size < tol:
            return w, step, "small_gradient"
        w = w - eta * g
    return w, max_steps, "max_steps"

p, h = np.array([0.3, -0.7]), 1e-5
numeric = np.array([(loss(p + h*e) - loss(p - h*e)) / (2*h) for e in np.eye(2)])
assert np.allclose(numeric, grad(p))

w, steps, status = descend([0.0, 0.0], eta=0.25)
assert status == "small_gradient"
assert np.allclose(w, [1.0, 2.4], atol=1e-5)
```
>
> At $\eta = 0.25$ the slope lands on 2.4 in one step, because $r_m = 0$. The intercept's error halves each step.

#### C. Transfer to new cases

> [!question] C
>
> 1. In problem B, every $x$ is now recorded in units that make it 10 times larger. The $y$ values are unchanged. You choose $\eta = 0.004$. Is it safe, and how does the intercept behave?
> 2. A teammate says: "The gradient size is 0.009, below my tolerance of 0.01, so the weight is within 0.01 of the best value." The loss is a 1D quadratic with curvature 0.001. Are they right?

> [!check]- Answer & Why  
> **1.** Now $\sum x_i^2 = 1000$, so the slope's curvature is $2(1000)/5 = 400$ and you need $\eta < 0.005$. So 0.004 is safe. The intercept's curvature is still 2, so $r_b = 1 - 0.008 = 0.992$. It needs 574 steps to remove 99% of its error. The sharp direction forces a small $\eta$, and the flat direction pays for it by crawling.
>
> **2.** No. The distance is $0.009/0.001 = 9$. A gradient tolerance becomes a distance only after dividing by the curvature.

### Retention Anchors

**Decision triggers**

| You see | Do this |
| --- | --- |
| Loss grows or becomes `nan` | Lower $\eta$, then check the gradient and its sign |
| Weights jump side to side, shrinking | It is converging; a smaller $\eta$ may be faster |
| Loss falls very slowly | $\eta$ may be too small, or some direction is very flat |
| `small_gradient` exit | Ask how flat the loss is before trusting the distance |
| `max_steps` exit | Do not call it converged |

**Invariants for a quadratic**

- One direction: $e_{\text{new}} = (1-\eta c)\,e$.
- Convergence: $0 < \eta < 2/c_{\text{sharpest}}$.
- Stationary point: the update leaves $w$ unchanged when $\nabla L = 0$.

**Error traps**

- Bigger $\eta$ is not automatically faster.
- A small gradient is not a small distance.
- A converged training run is not evidence of good predictions on new data.

**Next:** ch03.it02 asks what property of a loss makes walking downhill enough to reach the best answer.
