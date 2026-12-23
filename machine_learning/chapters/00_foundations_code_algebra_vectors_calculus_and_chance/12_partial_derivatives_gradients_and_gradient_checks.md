## Partial Derivatives, Gradients and Gradient Checks

### Advance Organizer

**Where you are:** you can find the slope of a one-input function and apply the chain rule. Real learning methods adjust many numbers at once, so you need slopes for functions with many inputs.

**Refreshers**

- **Vectors (ch00.it05):** a vector is an ordered list of numbers, the dot product multiplies matching entries and adds them, and the norm $\lVert v\rVert$ is the vector's length.
- **NumPy shapes (ch00.it06):** an array of shape `(n,)` holds $n$ numbers, and adding two such arrays adds them entry by entry.
- **Chain rule (ch00.it11):** multiply rates along each path from input to output, then add the paths.

**Problem solved:** which way should you move several inputs to raise or lower an output fastest, and how do you catch a mistake in your slope formula?

> [!question] Entry Prediction  
> A bowl-shaped valley has height $f(x,y)=x^2+4y^2$, with its bottom at $(0,0)$. You stand at $(2,1)$.
>
> 1. To lose height fastest with one tiny step, should you head straight for the bottom?
> 2. You estimate a slope by comparing heights at two nearby points. Does shrinking the gap from $0.00001$ to $0.00000000000000001$ improve the estimate on a computer?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why  
> **Both are no.**
>
> 1. A step of length 0.1 straight toward the bottom lowers the height by about 0.700. A step of the same length in the best downhill direction lowers it by about 0.860. The fastest drop depends on the slope where you stand, which carries no direct information about where the bottom is.
> 2. A computer stores only about 16 significant digits. When the two points are too close, their difference is lost to rounding.

### Concrete-to-Abstract Model

#### Step 1: Change one input at a time

At $(2,1)$ the height is $f=4+4=8$. Walk a little **east** (change only $x$), then separately a little **north** (change only $y$).

| Move | New height | Height change ÷ distance |
| --- | --- | --- |
| East 0.1, to $(2.1, 1)$ | 8.41 | 4.1 |
| North 0.1, to $(2, 1.1)$ | 8.84 | 8.4 |

As the step shrinks, these rates approach **4** and **8**.

A **partial derivative** is the slope with respect to one input while all other inputs are held fixed. It is written with a curly "d", $\partial$:

$$
\frac{\partial f}{\partial x}(x,y)=\lim_{t\to 0}\frac{f(x+t,\,y)-f(x,y)}{t}
$$

To compute it, treat every other input as an ordinary constant:

$$
\frac{\partial f}{\partial x}=2x=4,\qquad \frac{\partial f}{\partial y}=8y=8
$$

#### Step 2: Collect the slopes into a vector

The **gradient** is the vector of all the partial derivatives, in input order. Its symbol is $\nabla$ ("nabla").

$$
\nabla f(x,y)=(2x,\;8y),\qquad \nabla f(2,1)=(4,\;8)
$$

A function with 50 inputs has a gradient with 50 entries.

#### Step 3: Draw it on a contour map

A **contour line** joins all points of equal height, like the lines on a hiking map. A **tangent line** touches a curve at one point and runs in the curve's direction there.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 340" width="100%" font-family="sans-serif" font-size="12">  
<title>Contour map with gradient at (2,1) (svg_diagram)</title>  
<ellipse cx="260" cy="170" rx="120" ry="60" fill="none" stroke="#888" stroke-width="1.2" />  
<ellipse cx="260" cy="170" rx="169.7" ry="84.9" fill="none" stroke="#888" stroke-width="1.8" />  
<ellipse cx="260" cy="170" rx="240" ry="120" fill="none" stroke="#888" stroke-width="1.2" />  
<text x="248" y="106" fill="currentColor">f=4</text>  
<text x="248" y="81" fill="currentColor">f=8</text>  
<text x="244" y="46" fill="currentColor">f=16</text>  
<line x1="320" y1="80" x2="440" y2="140" stroke="currentColor" stroke-width="1" />  
<text x="445" y="145" fill="currentColor">contour tangent</text>  
<line x1="380" y1="110" x2="416" y2="38" stroke="`#e8590c`" stroke-width="3" />  
<polygon points="416,38 416,49.2 407.1,44.7" fill="`#e8590c`" />  
<text x="423" y="40" fill="`#e8590c`">gradient (uphill)</text>  
<line x1="380" y1="110" x2="344" y2="182" stroke="`#1c7ed6`" stroke-width="3" />  
<polygon points="344,182 353,175.3 344,170.8" fill="`#1c7ed6`" />  
<text x="325" y="199" fill="`#1c7ed6`">negative gradient</text>  
<line x1="380" y1="110" x2="260" y2="170" stroke="`#2f9e44`" stroke-width="2" stroke-dasharray="6 4" />  
<polygon points="260,170 271.2,170 266.7,161.1" fill="`#2f9e44`" />  
<text x="190" y="140" fill="`#2f9e44`">toward the bottom</text>  
<circle cx="260" cy="170" r="3.5" fill="currentColor" />  
<circle cx="380" cy="110" r="4" fill="currentColor" />  
<text x="384" y="124" fill="currentColor">(2,1)</text>  
<text x="232" y="188" fill="currentColor">(0,0)</text>  
<text x="20" y="325" fill="currentColor">Equal x and y scales; gradient arrows shortened (svg_diagram)</text>  
</svg>

The gradient crosses the contour at a right angle. The negative gradient and the dashed line to the bottom point in **different** directions.

#### Step 4: Why the gradient is the steepest way up

A **direction** here is a vector $u$ of length 1. The rate of height change along $u$ at $(2,1)$ comes out as follows.

| Direction $u$ | Rate $\nabla f\cdot u$ |
| --- | --- |
| East $(1,0)$ | 4 |
| North $(0,1)$ | 8 |
| $(1,1)/\sqrt2$ | 8.49 |
| $(1,2)/\sqrt5$, along the gradient | **8.94** |
| $(-2,1)/\sqrt5$, along the contour | 0 |

**Where $\nabla f\cdot u$ comes from.** Walking along $u$ for distance $t$ puts you at $x=2+tu_1$ and $y=1+tu_2$. The variable $t$ affects the height through two paths, so the chain rule adds them:

$$
\text{rate}=\frac{\partial f}{\partial x}u_1+\frac{\partial f}{\partial y}u_2=\nabla f\cdot u
$$

**Why the gradient direction wins.** Call the gradient $g$. Split it into its projection onto $u$, which is $(g\cdot u)u$, and a leftover $r$ at a right angle to $u$. Then

$$
\lVert g\rVert^2=(g\cdot u)^2+\lVert r\rVert^2
$$

So $g\cdot u$ can never exceed $\lVert g\rVert$. It reaches that value when nothing is left over and $u$ points along $g$. This gives the **steepest-ascent direction**:

$$
u_{\text{up}}=\frac{\nabla f}{\lVert\nabla f\rVert}\qquad(\text{needs }\nabla f\neq 0)
$$

The steepest **descent** direction is $-u_{\text{up}}$. These statements hold for **tiny** steps, where the partial derivatives exist nearby and change without sudden jumps (call such a function **smooth**).

#### Step 5: Check a slope numerically

A **finite difference** is a slope estimated from a small but nonzero step $h$. The **central finite-difference check** steps both ways:

$$
\frac{\partial f}{\partial x}\approx\frac{f(x+h,y)-f(x-h,y)}{2h}
$$

Why both ways? Take $x^3$ at $x=2$, where the true slope is 12, with $h=0.1$.

| Method | Estimate | Error |
| --- | --- | --- |
| One-sided: $(f(2.1)-f(2))/0.1$ | 12.61 | 0.61 |
| Central: $(f(2.1)-f(1.9))/0.2$ | 12.01 | 0.01 |

Expanding the central version gives exactly $3x^2+h^2$. The larger error terms on the two sides cancel, leaving only $h^2$.

#### Step 6: Smaller is not always better

This runnable experiment has a true slope of 7. In code, `1e-5` means $0.00001$.

```python
def s(y):
    return 4*y + y**3

for h in [1e-1, 1e-3, 1e-5, 1e-8, 1e-11, 1e-13, 1e-15, 1e-17]:
    est = (s(1 + h) - s(1 - h)) / (2*h)
    print(h, est, abs(est - 7))
```

| $h$ | Estimate | Error | What dominates |
| --- | --- | --- | --- |
| `1e-1` | 7.010000000000 | 1.0e-02 | step too large |
| `1e-3` | 7.000001000000 | 1.0e-06 | step too large |
| `1e-5` | 7.000000000090 | 9.0e-11 | **best in this run** |
| `1e-8` | 7.000000001867 | 1.9e-09 | rounding |
| `1e-11` | 7.000000579183 | 5.8e-07 | rounding |
| `1e-13` | 6.998845947237 | 1.2e-03 | rounding |
| `1e-15` | 7.549516567451 | 5.5e-01 | rounding |
| `1e-17` | 0.000000000000 | 7.0e+00 | $1+h$ is stored as exactly 1 |

Two errors pull in opposite directions. A large $h$ measures the slope over too wide a stretch. A tiny $h$ subtracts two nearly equal numbers and then divides the rounding noise by something tiny.

#### The invariant

```mermaid
flowchart TD
    F["Function and a point"] --> P["By hand: one partial per input, others fixed"]
    F --> N["By computer: nudge one input by plus h and minus h"]
    P --> G["Analytic gradient"]
    N --> E["Numeric gradient"]
    G --> C{"Do they agree closely?"}
    E --> C
    C -->|"yes"| U["Gradient direction: up. Negative: down"]
    C -->|"no"| D["Inspect the formula, the code, h and kinks"]
```

**Keep this:** entry $i$ of the gradient answers one question: "if only input $i$ moves slightly, how fast does the output change?"

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $q(x,y)=x^2y+y^3$ at $(2,1)$

| Step | Work | Why |
| --- | --- | --- |
| 1. Partial in $x$ | $2xy=4$ | $y$ is frozen, so it acts as a constant multiplier of $x^2$; $y^3$ does not move |
| 2. Partial in $y$ | $x^2+3y^2=7$ | $x$ is frozen, so $x^2y$ has slope $x^2$ |
| 3. Gradient | $(4,7)$ | Keep the input order $(x,y)$ |
| 4. Steepest ascent | $(4,7)/\sqrt{65}\approx(0.50,0.87)$ | Divide by the length to get a direction of length 1 |
| 5. Largest rate | $\sqrt{65}\approx 8.06$ | The rate along the gradient equals its length |
| 6. Check | see code | An independent route catches algebra mistakes |

```python
def q(x, y):
    return x**2 * y + y**3

h = 1e-5
num_x = (q(2 + h, 1) - q(2 - h, 1)) / (2*h)   # only x moves
num_y = (q(2, 1 + h) - q(2, 1 - h)) / (2*h)   # only y moves

assert abs(num_x - 4) < 1e-6
assert abs(num_y - 7) < 1e-6
```

#### Faded example: your turn

> [!question] Fill the blanks for $s(w,b)=(2w+b-5)^2$ at $(w,b)=(1,1)$  
> Let $r=2w+b-5$, so that $s=r^2$.
>
> 1. $r=$ ___
> 2. $\dfrac{\partial s}{\partial w}=\dfrac{ds}{dr}\cdot\dfrac{\partial r}{\partial w}=$ ___ $\times$ ___ $=$ ___
> 3. $\dfrac{\partial s}{\partial b}=$ ___ $\times$ ___ $=$ ___
> 4. Central check for $w$ with $h=0.1$: ___
> 5. Direction of steepest **descent**: ___

> [!check]- Answer & Why
>
> 1. $r=-2$.
> 2. $2r\times 2=(-4)\times 2=-8$. The inner slope is 2 because $r$ changes twice as fast as $w$.
> 3. $2r\times 1=-4$.
> 4. $(s(1.1,1)-s(0.9,1))/0.2=(3.24-4.84)/0.2=-8$. It is exact apart from rounding because a squared expression leaves no $h^2$ error term.
> 5. The gradient is $(-8,-4)$, so descent is $(8,4)/\sqrt{80}=(2,1)/\sqrt5$. Flip the sign, then divide by the length.

#### Misconception repair

**"The negative gradient points straight at the minimum."** It gives the fastest drop **from where you stand, for a tiny step**. On the bowl, moving 0.1 from $(2,1)$ gives:

| Direction | New height | Drop from 8 |
| --- | --- | --- |
| Negative gradient, $(-1,-2)/\sqrt5$ | 7.140 | **0.860** |
| Toward the bottom, $(-2,-1)/\sqrt5$ | 7.300 | 0.700 |

The negative gradient wins locally but misses the bottom: following that straight line reaches $x=0$ at $y=-3$. Its direction must be recalculated as you move. It lines up with the bottom from every point only in special shapes, such as circular contours centred there.

**"A smaller $h$ is always more accurate."** The table in Step 6 shows the error falling, then rising. For smooth functions with inputs of ordinary size (around 1), $h\approx 10^{-5}$ is a sensible starting point for central differences. This is a rule of thumb, so try neighbouring values when a check looks doubtful.

#### When this breaks

- **Kinks:** a kink is a sharp corner, such as $\lvert x\rvert$ at 0. The slope from the left and from the right disagree, so there is no derivative there.
- **Zero gradient:** there is no steepest direction. The point is stationary and could be a minimum, a maximum or neither.
- **Large steps:** the gradient describes only the immediate neighbourhood, so a long step downhill can end up higher than it started.
- **Changed units:** rescaling one input changes the contour shape and the steepest direction.

### Exit Check (Production & Transfer)

Close the notes above and answer on paper or in a blank script.

> [!question] 1. Causal explanation  
> For $f(x,y)=9x^2+y^2$ at $(1,3)$, find the steepest-descent direction. Does it point at the minimum? Explain why or why not.

> [!check]- Answer & Why  
> $\nabla f=(18x,2y)=(18,6)$, so descent is $(-3,-1)/\sqrt{10}$. The minimum at $(0,0)$ lies along $(-1,-3)/\sqrt{10}$, so they differ.
>
> The output is far more sensitive to $x$ here, so the fastest immediate drop comes mostly from changing $x$. That direction is at a right angle to the local contour, and on a stretched ellipse this right angle usually does not pass through the centre.

> [!question] 2. Diagnose a teammate's gradient  
> For $k(x,y)=(xy-1)^2$ at $(2,3)$, their formula returns $(30,30)$. A central check returns $(30.000,\ 20.000)$.
>
> Which entry is wrong, what is the likely bug, and why would testing only at $(2,2)$ be risky?

> [!check]- Answer & Why  
> Let $r=xy-1=5$. The correct gradient is $(2ry,\ 2rx)=(30,20)$. The second entry is wrong: the code probably multiplied by $y$ where it needed $x$.
>
> At $(2,2)$, $x=y$, so the wrong and correct formulas give the same number. Check at several uneven points so a bug cannot hide behind a coincidence.

> [!question] 3. New situation  
> For $m(x,y)=\lvert x-1\rvert+y^2$ at $(1,2)$, a central check returns $(0,4)$ for both $h=0.1$ and $h=0.00001$. Can you trust both entries?

> [!check]- Answer & Why  
> Trust the 4, but not the 0. In $x$, the point sits on a kink: the slope is $+1$ to the right and $-1$ to the left. The central formula compares two equal heights and averages those slopes into 0.
>
> So $\partial m/\partial x$ does not exist there, and neither does the gradient. Agreement between two values of $h$ did not reveal the problem. Comparing the two one-sided estimates would.

> [!question] 4. Unassisted production  
> Write `numeric_grad(f, p, h=1e-5)` for any number of inputs, where `f` takes a 1-D array and returns one number. Then assert that it matches your hand gradient for $q(x,y)=x^2y+y^3$ at $(2,1)$.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np

def numeric_grad(f, p, h=1e-5):
    p = np.array(p, dtype=float)      # decimals, not whole numbers
    g = np.zeros_like(p)              # one slot per input
    for i in range(p.size):
        step = np.zeros_like(p)
        step[i] = h                   # move input i only
        g[i] = (f(p + step) - f(p - step)) / (2 * h)
    return g

def q(p):
    x, y = p
    return x**2 * y + y**3

analytic = np.array([4.0, 7.0])
numeric = numeric_grad(q, [2, 1])
scale = np.maximum(1.0, np.maximum(np.abs(analytic), np.abs(numeric)))
gap = np.abs(analytic - numeric) / scale
assert np.all(gap < 1e-6)
```
>
> Only one entry of `step` is nonzero, which is what "hold the others fixed" means in code. Dividing by `scale` judges large gradients in proportion to their size. The threshold `1e-6` is a practical rule of thumb, not a universal law.

**Exit gate:** move on when you can do all four without looking. If question 2 or 4 fails, redo the faded example and rewrite the checker from a blank file.

### Retention Anchors

**Core primitives**

- **Partial derivative:** slope in one input, with the others fixed.
- **Gradient:** all the partials, in input order.
- **Steepest ascent:** $\nabla f/\lVert\nabla f\rVert$, with rate $\lVert\nabla f\rVert$.
- **Central check:** $(f(x+h)-f(x-h))/(2h)$, one input at a time.

**Causal edges**

- Chain rule over all inputs → rate along $u$ is $\nabla f\cdot u$.
- Dot product is largest when $u$ aligns with $\nabla f$ → the gradient points steeply uphill.
- Zero rate along a contour → the gradient is at a right angle to it.
- $h$ too large → wide-stretch error; $h$ too small → rounding error.

**Boundary conditions**

- Steepest direction is local and needs a smooth function with a nonzero gradient.
- Negative gradient does not generally point at the minimum.
- A passing check is evidence at the tested points only, and kinks can fool it.
