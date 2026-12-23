## The Chain Rule, Node by Node

### Advance Organizer

**Goal.** You will find how a model's error changes when you adjust each of its two settings, $w$ and $b$, and then compute those rates in Python.

**Refresher (Derivatives as Local Slopes).** A derivative is a local slope: nudge the input by a tiny amount $h$, and the output changes by about (derivative $\times h$).

**The setting.** A straight-line model predicts $\hat y = wx + b$. Here $x$ is the input, $y$ is the true answer and $\hat y$ ("y-hat") is the model's guess. The **loss** is a number that scores how bad the guess is:

$$
L = (y - (wx+b))^2
$$

**When to use this procedure.** Use it when a calculation is built from steps, each feeding the next, and you want to know how the final output responds to an earlier quantity.

**Notation for this unit.** $\dfrac{dL}{dw}$ means that only $w$ moves, while $b$, $x$ and $y$ stay frozen at their current values. $\dfrac{dL}{db}$ is the same idea with only $b$ moving.

> [!question] Entry Prediction  
> Let $F(x) = (3x+1)^2$. What is the slope of $F$ at $x = 1$?
>
> **A)** 6 **B)** 8 **C)** 24
>
> Commit to one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **C) 24.** Expanding gives $9x^2 + 6x + 1$, with derivative $18x + 6$, which is 24 at $x=1$.
>
> - **A (6)** comes from multiplying $2x$ by $3$. It reads the slope of the squaring step at $x = 1$, but the squaring step actually receives $3x+1 = 4$.
> - **B (8)** reads the squaring slope at the right place, $2 \times 4$, but forgets that the inside moves 3 times as fast as $x$.

### Conceptual Why + Worked Example

#### Watch two rates multiply

Split $F(x) = (3x+1)^2$ into two steps: first $u = 3x+1$, then $F = u^2$. Now nudge $x$ from 1 to 1.001.

|  | $x$ | $u = 3x+1$ | $F = u^2$ |
| --- | --- | --- | --- |
| Before | 1 | 4 | 16 |
| After | 1.001 | 4.003 | 16.024009 |
| Change | 0.001 | 0.003 | 0.024009 |

- $u$ changed **3** times as much as $x$.
- $F$ changed about **8** times as much as $u$.
- So $F$ changed about $8 \times 3 = $ **24** times as much as $x$.

Think of gears. If gear B turns 3 times as fast as gear A, and gear C turns 8 times as fast as B, then C turns 24 times as fast as A.

#### Name what you just did

A **composite function** feeds the output of one function into another, written $f(g(x))$. Here $g$ is the **inner** step ($3x+1$) and $f$ is the **outer** step (squaring).

The **chain rule** says:

$$
\frac{d}{dx}f(g(x)) = f'(g(x)) \cdot g'(x)
$$

**Why it works.** Let $u = g(x)$, and let $\Delta u = g(x+h) - g(x)$ be how far $u$ moves. When $\Delta u \neq 0$, you can split the difference quotient:

$$
\frac{f(u+\Delta u) - f(u)}{h} = \frac{f(u+\Delta u) - f(u)}{\Delta u}\cdot\frac{\Delta u}{h}
$$

As $h$ shrinks to 0, the first fraction approaches $f'(u)$ and the second approaches $g'(x)$. This sketch does not cover the case $\Delta u = 0$, but the rule still holds there when both derivatives exist.

> **Misconception: "the derivative of $f(g(x))$ is $f'(x)\cdot g'(x)$."**  
> The outer slope must be read at **what the outer step receives**, which is $g(x)$, not $x$. In the example, $f'(x)\,g'(x) = 2 \cdot 3 = 6$, while $f'(g(x))\,g'(x) = 8 \cdot 3 = 24$. The nudge table agrees with 24.

#### The procedure

1. **Split** the formula into small steps. Each step is a **node**: one box doing one simple operation.
2. **Forward sweep:** compute and record the value at every node, from inputs to output.
3. **Label local slopes:** for each arrow, find how fast that node's output changes with that one input, holding its other inputs frozen.
4. **Backward sweep:** start at the output and multiply the local slopes along the path back to your variable.

#### Worked example: the squared loss

Take $x = 2$, $y = 7$, $w = 1.5$, $b = 1$.

```mermaid
flowchart LR
    W["w = 1.5"] -->|"local slope x = 2"| P["p = w·x = 3"]
    X["x = 2 (frozen)"] --> P
    P -->|"local slope 1"| Y["ŷ = p + b = 4"]
    B["b = 1"] -->|"local slope 1"| Y
    Y -->|"local slope −1"| R["r = y − ŷ = 3"]
    T["y = 7 (frozen)"] --> R
    R -->|"local slope 2r = 6"| L["L = r² = 9"]
```

The quantity $r$ is the **miss**: how far the true answer is from the guess.

**Backward sweep.** Each row reuses the result of an earlier row.

| Move back to | Local slope | Why | Running result |
| --- | --- | --- | --- |
| $r$ | $\frac{dL}{dr} = 2r = 6$ | Power rule on $r^2$ | $\frac{dL}{dr} = 6$ |
| $\hat y$ | $\frac{dr}{d\hat y} = -1$ | Raising the guess shrinks $y - \hat y$ | $\frac{dL}{d\hat y} = 6(-1) = -6$ |
| $b$ | $\frac{d\hat y}{db} = 1$ | $b$ is added directly | $\frac{dL}{db} = -6(1) = -6$ |
| $p$ | $\frac{d\hat y}{dp} = 1$ | $p$ is added directly | $\frac{dL}{dp} = -6(1) = -6$ |
| $w$ | $\frac{dp}{dw} = x = 2$ | $p = wx$ with $x$ frozen | $\frac{dL}{dw} = -6(2) = -12$ |

**Read the result.** Both slopes are negative, so a small increase in $w$ or $b$ lowers the loss. That makes sense: the guess (4) is below the truth (7).

**The general formulas** come from the same multiplications with letters:

$$
\frac{dL}{dw} = 2r\cdot(-1)\cdot 1\cdot x = -2x\,(y-(wx+b))
$$

$$
\frac{dL}{db} = 2r\cdot(-1)\cdot 1 = -2\,(y-(wx+b))
$$

**Cross-check by algebra.** Expanding gives $L = (y-b)^2 - 2wx(y-b) + w^2x^2$. Differentiating in $w$ gives $-2x(y-b) + 2wx^2 = -2x(y - b - wx)$, which matches.

#### Implement it

The code mirrors the two sweeps. A final **nudge test** compares each answer with a difference quotient using a small $h$.

```python
def loss(w, b, x, y):
    return (y - (w * x + b)) ** 2

def loss_slopes(w, b, x, y):
    # Forward sweep: node values
    p = w * x
    y_hat = p + b
    r = y - y_hat
    L = r ** 2

    # Backward sweep: one local slope per arrow
    dL_dr = 2 * r
    dL_dyhat = dL_dr * (-1)
    dL_db = dL_dyhat * 1
    dL_dp = dL_dyhat * 1
    dL_dw = dL_dp * x
    return L, dL_dw, dL_db

L, dw, db = loss_slopes(1.5, 1.0, 2.0, 7.0)
assert (L, dw, db) == (9.0, -12.0, -6.0)

# Nudge test: move one setting at a time
h = 1e-6
base = loss(1.5, 1.0, 2.0, 7.0)
assert abs((loss(1.5 + h, 1.0, 2.0, 7.0) - base) / h - dw) < 1e-4
assert abs((loss(1.5, 1.0 + h, 2.0, 7.0) - base) / h - db) < 1e-4
```

#### When one variable feeds two paths, contributions add

Consider $q = x \cdot x$. Treat it as a product node $q = a \cdot c$, where both $a$ and $c$ are copies of $x$.

```mermaid
flowchart LR
    X["x = 5"] -->|"slope 1"| A["a = x = 5"]
    X -->|"slope 1"| C["c = x = 5"]
    A -->|"slope c = 5"| Q["q = a·c = 25"]
    C -->|"slope a = 5"| Q
```

- Path through $a$: $5 \times 1 = 5$
- Path through $c$: $5 \times 1 = 5$
- Total: $5 + 5 = 10$, matching the power rule $2x$.

**Why add?** A nudge in $x$ moves $a$ and $c$ at the same time, and each movement changes $q$. In exact terms, $(x+h)^2 - x^2 = xh + xh + h^2$. There is one $xh$ from each path, and the leftover $h^2$ vanishes from the slope as $h \to 0$.

**The rule: multiply along a path, then add across paths.** This is **adding contributions across paths**.

> **Misconception: "if a variable appears twice, I only need to follow one path."**  
> Following one path here gives 5. The true slope is 10. Every route from the variable to the output must be counted.

### Faded Example

The structure is given. You fill in the missing steps.

> [!question] Faded A: a chain with an exponential  
> $L = (y - e^{wx})^2$ at $w = 0$, $x = 3$, $y = 5$.
>
> **Forward (done):** $p = wx = 0$, then $\hat y = e^p = 1$, then $r = y - \hat y = 4$, then $L = r^2 = 16$.
>
> **Backward (fill in):**
>
> 1. $\frac{dL}{dr} = 2r = 8$
> 2. $\frac{dr}{d\hat y} = \;?$
> 3. $\frac{d\hat y}{dp} = \;?$
> 4. $\frac{dp}{dw} = \;?$
> 5. $\frac{dL}{dw} = \;?$

> [!check]- Answer & Why  
> 2. $-1$, because $y$ is frozen and $\hat y$ is subtracted.  
> 3. $e^p = e^0 = 1$, because the exponential is its own derivative, read at the value $p$ that it receives.  
> 4. $x = 3$, because $w$ is multiplied by the frozen input.  
> 5. $8 \times (-1) \times 1 \times 3 = -24$. These steps lie in a row on one path, so their slopes multiply.

> [!question] Faded B: two paths  
> $s = a \cdot c$, where $a = x^2$ and $c = 3x+1$. Find $\frac{ds}{dx}$ at $x = 2$.
>
> **Forward (done):** $a = 4$, $c = 7$, $s = 28$.
>
> **Fill in:**
>
> - Path through $a$: $\frac{ds}{da}\cdot\frac{da}{dx} = \;? \times \;?$
> - Path through $c$: $\frac{ds}{dc}\cdot\frac{dc}{dx} = \;? \times \;?$
> - Total: $?$

> [!check]- Answer & Why
>
> - Through $a$: $c \times 2x = 7 \times 4 = 28$. With $c$ frozen, $s$ changes $c$ times as fast as $a$.
> - Through $c$: $a \times 3 = 4 \times 3 = 12$.
> - Total: $28 + 12 = 40$. The paths add because $x$ moves both inputs at once.
>
> Check: $s = 3x^3 + x^2$, so $s' = 9x^2 + 2x = 40$ at $x=2$.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A step has no slope at the value it receives | $\sqrt{r^2}$ has a sharp corner at $r=0$, and the chain formula gives $0/0$ | Check every node at its forward value |
| A step is not defined there | $\ln u$ needs $u > 0$ | Fix the input range before differentiating |
| A "frozen" quantity secretly depends on your variable | If the model forces $b = 2w$, then $w$ has two paths | Add the path through $b$ to the path through $p$ |
| You treat a local slope as valid for big moves | See below | Trust it only for small nudges |
| The nudge $h$ is far too small | In Python, `1.5 + 1e-20 == 1.5`, so the test reports slope 0 | Use a moderate value such as `1e-6` |

**A local slope is only local.** In the worked example, $\frac{dL}{dw} = -12$. Using it to predict a jump of $+1$ in $w$ gives $L \approx 9 - 12 = -3$. A square can never be negative. The true value at $w = 2.5$ is $(7-6)^2 = 1$.

**A zero link wipes out its whole path.** If the guess is exactly right, then $r = 0$ and $2r = 0$, so both loss slopes are zero. You are at a stationary point, and here it is the smallest possible loss.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work on paper. **To pass**, get every number right and be able to say where each factor came from.

> [!question] 1. Full trace  
> For $L = (y-(wx+b))^2$ with $x = 3$, $y = 2$, $w = 2$, $b = -1$:
>
> a) Draw the nodes and record the forward values.  
> b) Find $\frac{dL}{dw}$ and $\frac{dL}{db}$.  
> c) Should $w$ go up or down slightly to reduce the loss?

> [!check]- Answer & Why  
> a) $p = 6$, $\hat y = 5$, $r = -3$, $L = 9$.
>
> b) $\frac{dL}{dr} = 2r = -6$. Then $\frac{dL}{d\hat y} = (-6)(-1) = 6$. So $\frac{dL}{db} = 6 \times 1 = 6$ and $\frac{dL}{dw} = 6 \times 1 \times 3 = 18$.
>
> c) **Down.** A positive slope means the loss rises when $w$ rises. The guess (5) is above the truth (2), so lowering it helps.

> [!question] 2. Spot the error  
> A classmate writes $\frac{dL}{dw} = 2\,(y-(wx+b))\cdot x$. What is missing, and what wrong decision would it cause?

> [!check]- Answer & Why  
> The local slope $-1$ from $r = y - \hat y$ is missing. The sign is therefore reversed, so you would move $w$ in the direction that **raises** the loss for a small step.

> [!question] 3. A new composite  
> Find the slope of $F(x) = \ln(x^2+1)$ at $x = 1$.

> [!check]- Answer & Why  
> Inner: $u = x^2+1 = 2$, with slope $2x = 2$. Outer: $\ln u$, with slope $1/u = 1/2$. The product is $\frac12 \times 2 = 1$. The outer slope is read at $u = 2$, not at $x = 1$.

> [!question] 4. Transfer: one $w$ shared by two data points  
> Now the loss adds the squared misses of two points:
>
> $$
> L = (y_1-(wx_1+b))^2 + (y_2-(wx_2+b))^2
> $$
>
> Use $(x_1,y_1) = (1,3)$, $(x_2,y_2) = (2,4)$, $w = 1$, $b = 0$.
>
> a) How many paths lead from $w$ to $L$?  
> b) Compute $\frac{dL}{dw}$ and $\frac{dL}{db}$.  
> c) Write `loss_slopes_many(w, b, xs, ys)` for any number of points, using a loop and an `assert` test.

> [!check]- Answer & Why  
> a) **Two**, one through each point's miss.
>
> b) Both misses are 2. For $w$: $(-2)(2)(1) + (-2)(2)(2) = -4 - 8 = -12$. For $b$: $-4 - 4 = -8$. Multiply along each point's path, then add the paths.
>
> c) With $r_i = y_i - (wx_i+b)$, the formulas are $\frac{dL}{dw} = \sum_i -2x_i r_i$ and $\frac{dL}{db} = \sum_i -2r_i$.
>
> 
>
```python
def loss_slopes_many(w, b, xs, ys):
    dL_dw = 0.0
    dL_db = 0.0
    for i in range(len(xs)):
        r = ys[i] - (w * xs[i] + b)
        dL_dw += 2 * r * (-1) * xs[i]
        dL_db += 2 * r * (-1)
    return dL_dw, dL_db

assert loss_slopes_many(1.0, 0.0, [1.0, 2.0], [3.0, 4.0]) == (-12.0, -8.0)
```
>
> The `+=` is the "add across paths" rule written as code. Using `=` instead would keep only the last point's path.

### Retention Anchors

**Decision triggers**

- A function sits inside another function: use the chain rule.
- A variable reaches the output by more than one route: add the routes.
- You want the effect of one setting: freeze the others.

**Invariants**

- **Multiply along a path. Add across paths.**
- Every local slope is read at the value from the forward sweep.
- For squared loss on one point: $\frac{dL}{dw} = -2xr$ and $\frac{dL}{db} = -2r$, where $r = y - \hat y$.

**Error traps**

- Writing $f'(x)\,g'(x)$ instead of $f'(g(x))\,g'(x)$.
- Dropping the $-1$ from $y - \hat y$.
- Keeping only one of several paths.
- Using a local slope to predict a large jump.

**Come back tomorrow.** From a blank page, draw the loss nodes and derive both slopes. The next unit builds on this freeze-one-setting move and organizes the resulting slopes.
