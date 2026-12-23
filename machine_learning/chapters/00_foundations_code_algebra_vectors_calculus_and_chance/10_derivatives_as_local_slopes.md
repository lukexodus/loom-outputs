## Derivatives as Local Slopes

### Advance Organizer

**Goal.** By the end you can do four things unaided:

1. Estimate the slope of a curve with a few lines of code.
2. Derive that slope exactly with algebra and a short list of rules.
3. Find where a quadratic is smallest by setting its slope to zero.
4. Say when "slope = 0" does **not** mean "smallest".

**Why this matters for machine learning.** A model often has an adjustable number, called a **parameter**. A **loss** is a score of how badly the model misses the data, where lower is better. The slope of the loss tells you which way to adjust the parameter.

**Refreshers**

- **Straight-line slope:** between two points it is "rise over run", $\frac{y_2 - y_1}{x_2 - x_1}$.
- **Summation:** $\sum_{i=1}^{n} a_i$ means $a_1 + a_2 + \dots + a_n$, and constant factors can be pulled out of the sum.
- **Exponentials and logs:** $\ln x$ undoes $e^x$, and $\ln(ab) = \ln a + \ln b$ for positive $a, b$.

**The learning path.** We need the *average slope* between two points first, because the *slope at one point* is built from it. We need the slope at one point before we can ask where it equals zero.

```mermaid
flowchart TD
    A["Average slope between two points"] --> B["Shrink the gap h: slope at one point"]
    B --> C["Shortcut rules give f'(x)"]
    C --> D["Solve f'(x) = 0"]
    D --> E{"Sign of the second derivative there?"}
    E -->|positive| F["Local minimum"]
    E -->|negative| G["Local maximum"]
    E -->|zero| H["No verdict: inspect nearby values"]
    C --> I["Where f' does not exist: check separately"]
```

**When this applies:** one adjustable number goes in, one number comes out, and the curve is smooth (no sharp corners or jumps) where you use the rules.

> [!question] Entry Prediction  
> Take $f(x) = x^2$.
>
> 1. Is the curve equally steep at $x = 1$ and at $x = 3$?
> 2. To get the slope at *exactly* $x = 3$, you try rise over run using the point $x = 3$ twice. What happens?

> [!check]- Answer & Why
>
> 1. No. The curve gets steeper as you move right from 0. A straight line has one slope everywhere, but a curve generally does not.
> 2. You get $\frac{9 - 9}{3 - 3} = \frac{0}{0}$, which has no value. You need two *different* points, and then you watch what happens as they move together.

---

### Conceptual Why + Worked Example

#### Step A: Average slope, then shrink the gap

Pick a point $x$ and a second point a small distance $h$ away. The straight line through both points is called a **secant line**. Its slope is the **difference quotient**:

$$
\frac{f(x+h) - f(x)}{h}, \qquad h \neq 0
$$

The top is the rise and the bottom is the run. For $f(x) = x^2$ at $x = 3$:

| $h$ | second point $3+h$ | $f(3+h)$ | quotient |
| --- | --- | --- | --- |
| $1$ | $4$ | $16$ | $7$ |
| $0.1$ | $3.1$ | $9.61$ | $6.1$ |
| $0.01$ | $3.01$ | $9.0601$ | $6.01$ |
| $-0.01$ | $2.99$ | $8.9401$ | $5.99$ |
| $-0.1$ | $2.9$ | $8.41$ | $5.9$ |

From both sides, the quotient closes in on $6$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300" width="100%" style="max-width:480px" role="img">  
<title>Secant and tangent lines on y = x squared (svg_diagram)</title>  
<line x1="50" y1="270" x2="380" y2="270" stroke="currentColor" stroke-width="1" />  
<line x1="50" y1="270" x2="50" y2="25" stroke="currentColor" stroke-width="1" />  
<path d="M50,270 Q190,270 330,62" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="190" y1="244" x2="344" y2="43.8" stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="176" y1="246.6" x2="351" y2="51.6" stroke="`#e8590c`" stroke-width="2" />  
<circle cx="260" cy="153" r="4" fill="currentColor" />  
<circle cx="330" cy="62" r="4" fill="currentColor" />  
<text x="260" y="287" font-size="12" text-anchor="middle" fill="currentColor">x = 3</text>  
<text x="330" y="287" font-size="12" text-anchor="middle" fill="currentColor">x = 4</text>  
<text x="44" y="157" font-size="12" text-anchor="end" fill="currentColor">9</text>  
<text x="44" y="66" font-size="12" text-anchor="end" fill="currentColor">16</text>  
<line x1="65" y1="45" x2="95" y2="45" stroke="`#e8590c`" stroke-width="2" />  
<text x="102" y="49" font-size="12" fill="currentColor">tangent at x = 3: slope 6</text>  
<line x1="65" y1="65" x2="95" y2="65" stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="102" y="69" font-size="12" fill="currentColor">secant with h = 1: slope 7</text>  
<text x="65" y="89" font-size="12" fill="currentColor">curve: y = x² (svg_diagram)</text>  
</svg>

The **limit** is the value the quotient approaches as $h$ gets closer and closer to $0$ without ever equaling $0$. We write "$h \to 0$" for "$h$ approaches $0$". That limit is the **derivative**, written $f'(x)$ and read "f prime of x":

$$
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
$$

The line with this slope that touches the curve at the point is the **tangent line**.

#### Step B: Get the exact value with algebra

$$
\frac{(x+h)^2 - x^2}{h} = \frac{2xh + h^2}{h} = 2x + h \;\longrightarrow\; 2x
$$

- **Why expand?** It exposes a factor of $h$ on top.
- **Why may we cancel it?** Because $h$ is not zero.
- **Why drop the last $h$?** Now that nothing divides by $h$, we can see that $2x + h$ approaches $2x$.

So $f'(x) = 2x$. The slope is $2$ at $x=1$, $6$ at $x=3$, and $-4$ at $x=-2$ (going downhill). **The slope depends on where you stand.**

"Local" means it describes the curve *near* that point. Near $x = 3$, a step of $0.01$ changes $f$ by about $6 \times 0.01$. The estimate is $9.06$ and the true value is $9.0601$.

#### Step C: Estimate it in code

```python
def slope(f, x, h):
    """Difference quotient of f between x and x + h. h must not be 0."""
    return (f(x + h) - f(x)) / h      # f is a function passed in as input

def square(x):
    return x ** 2

for h in [1, 0.1, 0.01, -0.01]:
    print(h, round(slope(square, 3, h), 4))   # 7.0, 6.1, 6.01, 5.99

assert abs(slope(square, 3, 1e-5) - 6) < 1e-4
```

> [!question] Checkpoint 1  
> For $f(x) = x^2$ at $x = 1$, compute the quotient with $h = 0.5$. Then give $f'(1)$, and explain in one sentence why the two differ.

> [!check]- Answer & Why  
> $\frac{2.25 - 1}{0.5} = 2.5$, while $f'(1) = 2$. The first is the average slope over a stretch from $1$ to $1.5$. The second is the value that average approaches as the stretch shrinks.

#### Step D: Shortcut rules

Taking a limit by hand every time is slow. These rules do it once for whole families of functions. Here $c$ and $n$ are fixed numbers.

| Function | Derivative | Why |
| --- | --- | --- |
| $c$ | $0$ | A flat line has no rise |
| $c\,f(x)$ | $c\,f'(x)$ | $c$ factors out of the quotient |
| $f(x) + g(x)$ | $f'(x) + g'(x)$ | The quotient splits into two quotients |
| $x^n$ | $n\,x^{n-1}$ | Shown below for $n = 3$ |
| $e^x$ | $e^x$ | Shown below |
| $\ln x$, with $x>0$ | $1/x$ | Shown below |

**Power.** Expanding gives $(x+h)^3 = x^3 + 3x^2h + 3xh^2 + h^3$. Subtract $x^3$ and divide by $h$ to get $3x^2 + 3xh + h^2$, which approaches $3x^2$. The same pattern holds for other fixed powers, including negative and fractional ones, wherever the expressions are defined. For example, the derivative of $x^{-1}$ is $-x^{-2}$.

**Exponential.** Factor out $e^x$:

$$
\frac{e^{x+h} - e^x}{h} = e^x \cdot \frac{e^h - 1}{h}
$$

A defining property of the number $e$ is that $\frac{e^h-1}{h} \to 1$. So the slope of $e^x$ equals its own height.

**Logarithm.** Write $x + h = x(1 + u)$ where $u = h/x$. Logs turn that product into a sum:

$$
\frac{\ln(x+h) - \ln x}{h} = \frac{\ln(1+u)}{h} = \frac{1}{x}\cdot\frac{\ln(1+u)}{u}
$$

The last fraction approaches $1$, so the result is $1/x$. Here are both special limits as numbers (rounded):

| small value | $(e^h - 1)/h$ | $\ln(1+u)/u$ |
| --- | --- | --- |
| $0.1$ | $1.0517$ | $0.9531$ |
| $0.01$ | $1.0050$ | $0.9950$ |
| $0.001$ | $1.0005$ | $0.9995$ |

The table illustrates the limits. It is supporting evidence, not a derivation of them.

> [!question] Checkpoint 2  
> Differentiate $p(x) = 4x^3 - 5x + 7 + 2e^x - 3\ln x$ for $x > 0$. Then find $p'(1)$.

> [!check]- Answer & Why  
> $p'(x) = 12x^2 - 5 + 2e^x - \dfrac{3}{x}$. The sum rule lets you handle one term at a time. Constant factors stay, and the lone $7$ contributes $0$.  
> $p'(1) = 12 - 5 + 2e - 3 = 4 + 2e \approx 9.44$.

#### Step E: Flat spots

A point where $f'(x) = 0$ is a **stationary point**: the tangent line is flat there. A **local minimum** is a point at least as low as all its close neighbors. A **local maximum** is at least as high.

The **second derivative** $f''(x)$ is the derivative of $f'(x)$. It tells you how the slope itself is changing.

| At a stationary point | What the slope is doing | Verdict |
| --- | --- | --- |
| $f'' > 0$ | rising: downhill, flat, uphill | local minimum |
| $f'' < 0$ | falling: uphill, flat, downhill | local maximum |
| $f'' = 0$ | this test cannot tell | **no verdict** |

#### Complete Worked Example: fit a line through the origin

We have three made-up data points $(x_i, y_i)$: $(1,3)$, $(2,2)$, $(3,7)$. The model predicts $y$ as $wx$. We want the $w$ with the smallest sum of squared misses:

$$
L(w) = \sum_{i=1}^{3} (w x_i - y_i)^2
$$

**1. Turn it into simple terms.** Expand each square, then split the sum. This is needed because our rules handle sums of powers.

$$
L(w) = w^2 \sum x_i^2 - 2w \sum x_i y_i + \sum y_i^2 = 14w^2 - 56w + 62
$$

Here $\sum x_i^2 = 1+4+9 = 14$, $\sum x_i y_i = 3+4+21 = 28$, and $\sum y_i^2 = 9+4+49 = 62$.

**2. Differentiate term by term.** The variable is now $w$, and the data are just fixed numbers.

$$
L'(w) = 28w - 56
$$

**3. Set the slope to zero.** At the bottom of a smooth bowl the tangent is flat.

$$
28w - 56 = 0 \;\Rightarrow\; w^* = 2
$$

The star marks the chosen value.

**4. Classify it.** $L''(w) = 28 > 0$, so this is a minimum. Its value is $L(2) = 6$.

**5. Check a second way.** Regrouping the square gives $L(w) = 14(w-2)^2 + 6$. A square is never negative, so $6$ is the lowest value over *all* $w$.

**6. Check in code.**

```python
xs, ys = [1, 2, 3], [3, 2, 7]

def slope(f, x, h):
    return (f(x + h) - f(x)) / h

def loss(w):
    total = 0
    for i in range(len(xs)):
        total += (w * xs[i] - ys[i]) ** 2
    return total

def loss_slope(w):                 # derived by hand above
    return 28 * w - 56

w_star = 56 / 28
assert loss_slope(w_star) == 0
assert loss(w_star) == 6
assert loss(w_star) < loss(w_star - 0.1)
assert loss(w_star) < loss(w_star + 0.1)
assert abs(slope(loss, 1.0, 1e-5) - loss_slope(1.0)) < 1e-3
```

**A link to vectors.** The answer is $w^* = \frac{x \cdot y}{x \cdot x}$, the same coefficient you get when projecting the vector $y$ onto the direction of $x$.

**What this does not tell you.** $w^* = 2$ is best for *these three points*. It says nothing yet about how well the model predicts new data.

---

### Faded Example

#### Part 1: a new loss

Data: $(1,4)$ and $(3,2)$, with the same model $wx$. Fill in each blank.

> [!question] Fill the blanks
>
> 1. $\sum x_i^2 = \_\_$, $\sum x_i y_i = \_\_$, $\sum y_i^2 = 20$
> 2. $L(w) = \_\_\,w^2 - \_\_\,w + 20$
> 3. $L'(w) = \_\_$
> 4. $w^* = \_\_$
> 5. $L''(w) = \_\_$, so it is a $\_\_$
> 6. $L(w^*) = \_\_$

> [!check]- Answer & Why
>
> 1. $1 + 9 = 10$ and $4 + 6 = 10$.
> 2. $10w^2 - 20w + 20$. The middle term carries a factor of $2$ from expanding the square.
> 3. $20w - 20$.
> 4. $w^* = 1$, from setting the slope to zero.
> 5. $20 > 0$, so it is a minimum.
> 6. $10$. Directly: $(1-4)^2 + (3-2)^2 = 9 + 1$. The minimum loss is not zero because no single $w$ passes through both points.

#### Part 2: a logarithm

> [!question] Fill the blanks  
> Let $g(w) = w - \ln w$ for $w > 0$.
>
> 1. $g'(w) = \_\_$
> 2. The stationary point is $w = \_\_$
> 3. $g''(w) = \_\_$
> 4. The verdict and the value there: $\_\_$

> [!check]- Answer & Why
>
> 1. $1 - \dfrac{1}{w}$.
> 2. $w = 1$.
> 3. $\dfrac{1}{w^2}$, because $-1/w = -w^{-1}$ and the power rule gives $+w^{-2}$.
> 4. $g''(1) = 1 > 0$, so it is a local minimum with $g(1) = 1$.

---

### Boundary Conditions & Failure Modes

#### 1. A zero derivative does not always mean a minimum

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 165" width="100%" style="max-width:500px" role="img">  
<title>Three kinds of flat spot: minimum, maximum, flat inflection (svg_diagram)</title>  
<path d="M20,30 Q70,170 120,30" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M160,100 Q210,-40 260,100" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M300,105 C333.3,25 366.7,105 400,25" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="100" x2="100" y2="100" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="180" y1="30" x2="240" y2="30" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="320" y1="65" x2="380" y2="65" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="70" y="128" font-size="12" text-anchor="middle" fill="currentColor">minimum: w²</text>  
<text x="210" y="128" font-size="12" text-anchor="middle" fill="currentColor">maximum: −w²</text>  
<text x="350" y="128" font-size="12" text-anchor="middle" fill="currentColor">flat inflection: w³</text>  
<text x="210" y="155" font-size="11" text-anchor="middle" fill="currentColor">all three have slope 0 at the marked point (svg_diagram)</text>  
</svg>

A **flat inflection** is a point where the curve levels off for an instant and then carries on in the same direction. For $w^3$, the slope $3w^2$ is positive on both sides of $0$.

Also note that $w^4$ has $f''(0) = 0$ but *is* a minimum. So "$f'' = 0$" means "look further", not "inflection".

#### 2. A corner has no derivative

The absolute value $\lvert w\rvert$ is the distance of $w$ from zero. At $w = 0$ the quotient is $\frac{\lvert h\rvert}{h}$:

| direction | quotient |
| --- | --- |
| $h > 0$ | $+1$ |
| $h < 0$ | $-1$ |

The two sides disagree, so there is no limit and **no derivative at 0**. Yet $0$ is the minimum. Solving "slope = 0" would miss it completely.

#### 3. Local is not the same as lowest overall

Take $f(w) = w^3 - 3w$. Then $f'(w) = 3w^2 - 3 = 0$ at $w = \pm 1$, and $f''(w) = 6w$ makes $w = 1$ a local minimum with $f(1) = -2$. But $f(-3) = -18$, which is far lower.

#### 4. Other ways the procedure breaks

| Situation | What happens |
| --- | --- |
| $f(w) = 2w$ or $f(w) = e^w$ | The slope is never zero, so there is no stationary point |
| $w$ restricted to $0 \le w \le 5$ | The minimum can sit at an end, so check both ends |
| Every $x_i = 0$ in the fit above | The loss is flat for all $w$, so no single best $w$ exists |
| A product such as $x \cdot x$ | Do **not** multiply the derivatives: that gives $1$, but the true slope is $2x$ |
| Forms like $e^{2x}$ or $\ln(x^2+1)$ | The table above does not directly cover them |

#### 5. On a computer, smaller $h$ is not always better

Computers store decimals with limited precision. In standard Python, `3 + 1e-20` is stored as exactly `3.0`. So `slope(square, 3, 1e-20)` returns `0.0`, although the true slope is $6$. A numeric quotient is an estimate that helps you catch mistakes, while the algebra gives the exact value.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work on paper. You pass when all parts are correct **and** you can say why each step is allowed. If one fails, go back to the matching step:

| Missed | Revisit |
| --- | --- |
| Difference quotient | Steps A and B |
| Differentiating | Step D |
| Minimum or maximum | Step E and Boundary Conditions |

> [!question] A. Full procedure  
> Data: $(2,1)$, $(1,4)$, $(1,6)$. Model: $wx$. Loss: sum of squared misses.
>
> 1. Write $L(w)$ as a quadratic.
> 2. Estimate the slope at $w = 0$ using $h = 0.1$.
> 3. Derive $L'(w)$ and compare it with your estimate.
> 4. Find the best $w$, classify it, and give the minimum loss.

> [!check]- Answer & Why
>
> 1. $\sum x_i^2 = 6$, $\sum x_i y_i = 12$, $\sum y_i^2 = 53$, so $L(w) = 6w^2 - 24w + 53$.
> 2. $\dfrac{L(0.1) - L(0)}{0.1} = \dfrac{50.66 - 53}{0.1} = -23.4$.
> 3. $L'(w) = 12w - 24$, so $L'(0) = -24$. The estimate is close but not exact because $h$ is not zero. The gap here is $6h = 0.6$.
> 4. $w^* = 2$. $L'' = 12 > 0$, so it is a minimum, with $L(2) = 29$.

> [!question] B. Exponential  
> Find and classify the stationary point of $q(w) = e^w - 2w$.

> [!check]- Answer & Why  
> $q'(w) = e^w - 2 = 0$ gives $e^w = 2$, so $w = \ln 2$, using the logarithm to undo the exponential. $q''(w) = e^w$, which equals $2 > 0$ there, so it is a minimum. The value is $2 - 2\ln 2 \approx 0.61$.

> [!question] C. Transfer: the best single guess  
> You must predict every number in a list $y_1, \dots, y_n$ (with $n \ge 1$) using **one** constant $c$. Which $c$ minimizes $\sum_{i=1}^{n} (c - y_i)^2$?

> [!check]- Answer & Why  
> Expand and split the sum: $L(c) = n c^2 - 2c\sum y_i + \sum y_i^2$. Then $L'(c) = 2nc - 2\sum y_i = 0$ gives
>
> $$
> c^* = \frac{1}{n}\sum_{i=1}^{n} y_i
> $$
>
> Since $L'' = 2n > 0$, it is a minimum. The best constant guess under squared error is the **average**.

> [!question] D. Judge these claims
>
> 1. "$r(w) = 5 - w^4$ has $r'(0) = 0$, so $w = 0$ is a minimum."
> 2. "$s(w) = \lvert w - 3\rvert$ never has slope zero, so it has no minimum."

> [!check]- Answer & Why
>
> 1. False. $r''(0) = 0$, so the test gives no verdict. Look at nearby values: $r(\pm 0.1) = 4.9999$, which is below $r(0) = 5$. Since $w^4$ is positive for every $w \ne 0$, $w = 0$ is a **maximum**.
> 2. False. The minimum is at $w = 3$, where $s = 0$ and an absolute value cannot go lower. It is a corner: the one-sided slopes are $-1$ and $+1$, so there is no derivative there.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "How fast does this change here?" | Take the derivative and plug in the point |
| "Which value makes this smallest?" | Solve $f' = 0$, then check $f''$, corners and ends |
| A squared-error loss with one parameter | Expand, split the sum, differentiate |
| A hand-derived slope you want to test | Compare it with a numeric quotient |

**Invariants**

- The derivative is a limit of average slopes.
- For a curve, $f'(x)$ generally changes with $x$.
- A quadratic $aw^2 + bw + c$ with $a > 0$ has its lowest point at $w = -\frac{b}{2a}$.

**Error traps**

- Putting $h = 0$ before cancelling gives $0/0$.
- "Slope zero" alone does not mean "minimum".
- A corner can be a minimum even though no derivative exists there.
- The derivative of a product is not the product of the derivatives.
- The best $w$ on your data is not evidence of good predictions on new data.
