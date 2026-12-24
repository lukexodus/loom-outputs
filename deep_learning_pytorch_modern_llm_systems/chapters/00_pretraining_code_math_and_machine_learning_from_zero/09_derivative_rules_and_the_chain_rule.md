## Derivative Rules and the Chain Rule

### Advance Organizer

**Goal.** By the end you can take $y = \ln(1 + e^w)$, find its derivative line by line, name the rule used on each line, and confirm the result with a short Python check.

**Refreshers.**

- **Exponents and logarithms:** $e \approx 2.71828$, and $\ln$ (the *natural log*) undoes "$e$ to the power of", so $\ln(e^a) = a$.
- **Derivatives:** the derivative is the local slope, meaning how much the output changes per unit of input change, for very small changes.

**Words and symbols used here.**

| Term | Meaning |
| --- | --- |
| **Differentiate** | Find the derivative. |
| $f'(x)$, read "f prime of x" | The derivative of $f$ at $x$. |
| $\frac{d}{dx}$ | "The derivative, as $x$ changes, of what follows." |
| **Differentiable** at a point | There is one well-defined, finite local slope there. |
| **Composition** $f(g(x))$ | Run $g$ first (the *inner* function), then feed its output to $f$ (the *outer* one). |
| $\Delta$ (Greek "delta") | "Change in". $\Delta x$ is a change in $x$. |

**When this procedure applies.** You have a formula built from simple pieces by adding, multiplying, or composing them, and each piece is differentiable where you use it.

> [!question] Entry Prediction  
> Let $y = (3x+1)^2$. What is the slope at $x = 1$? Write down a number and how you got it. Then estimate: how much does $y$ change if $x$ goes from $1$ to $1.001$?

> [!check]- Answer & Why  
> At $x=1$, $y = 16$. At $x = 1.001$, $y = 4.003^2 = 16.024009$. The change in $y$ divided by the change in $x$ is $0.024009 / 0.001 \approx 24$. **The slope is 24.**
>
> Common guesses that fail:
>
> - $2(3x+1) = 8$ treats the inside as if it moved at the same speed as $x$. It moves 3 times as fast.
> - $2 \times 3 = 6$ feeds the inner derivative *into* the outer derivative.
> - $8 + 3 = 11$ adds the two rates. Rates along a chain multiply.

### Conceptual Why + Worked Example

#### The measuring tool: a two-sided finite difference

You can estimate any slope by nudging the input by a small amount $h$ both ways:

$$
f'(x) \approx \frac{f(x+h) - f(x-h)}{2h}
$$

This is a finite-difference estimate called the **central difference**. For smooth functions it is usually much closer than nudging one way only. We use it to *check* rules. The rules give the formula.

#### Rule 1: Power rule

**Concrete.** Take $x^2$ at $x=3$. The quotient $(3.001^2 - 3^2)/0.001$ equals $6.001$, close to $6 = 2 \times 3$.

**Why.** Expand, subtract, divide:

$$
\frac{(x+h)^2 - x^2}{h} = \frac{2xh + h^2}{h} = 2x + h \;\longrightarrow\; 2x \quad \text{as } h \to 0
$$

**General rule** (stated here for any constant power $n$, wherever the expressions are defined):

$$
\frac{d}{dx}x^n = n\,x^{n-1}
$$

So $\frac{d}{dx}x^3 = 3x^2$ and $\frac{d}{dx}x = 1$. A constant such as $7$ never changes, so its derivative is $0$.

#### Rule 2: Sum rule

If $u$ and $v$ both depend on $x$, a nudge in $x$ changes $u$ by $\Delta u$ and $v$ by $\Delta v$. The sum changes by exactly $\Delta u + \Delta v$. Divide by $\Delta x$ and shrink the nudge:

$$
(u + v)' = u' + v'
$$

Example: $\frac{d}{dx}(x^2 + x^3) = 2x + 3x^2$.

#### Rule 3: Product rule

Picture the product $u \cdot v$ as the area of a rectangle. Nudge $x$, and both sides grow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 220" width="100%" role="img">  
 <title>Product rule as a growing rectangle (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1.5" fill="currentColor">  
 <rect x="60" y="45" width="240" height="120" fill-opacity="0.05" />  
 <rect x="300" y="45" width="60" height="120" fill-opacity="0.18" />  
 <rect x="60" y="165" width="240" height="40" fill-opacity="0.18" />  
 <rect x="300" y="165" width="60" height="40" fill-opacity="0.4" stroke-dasharray="4 3" />  
 </g>  
 <g fill="currentColor" font-size="13" font-family="sans-serif" text-anchor="middle">  
 <text x="210" y="18">Product rule as area (svg_diagram)</text>  
 <text x="180" y="38">u</text>  
 <text x="330" y="38">Δu</text>  
 <text x="42" y="109">v</text>  
 <text x="42" y="190">Δv</text>  
 <text x="180" y="109">old area u·v</text>  
 <text x="330" y="109">v·Δu</text>  
 <text x="180" y="190">u·Δv</text>  
 <text x="330" y="190">Δu·Δv</text>  
 </g>  
</svg>

The new area is $v\,\Delta u + u\,\Delta v + \Delta u\,\Delta v$. Divide by $\Delta x$. The corner term becomes $\frac{\Delta u}{\Delta x} \cdot \Delta v$, which goes to $u' \cdot 0 = 0$. Therefore:

$$
(uv)' = u'v + uv'
$$

**Worked instance.** $y = x^2(3x+1)$ at $x = 2$.

- $u = x^2 = 4$ and $u' = 2x = 4$ (power rule).
- $v = 3x+1 = 7$ and $v' = 3$ (sum, power, and constant facts).
- $y' = 4 \cdot 7 + 4 \cdot 3 = 40$.

Cross-check by distributing first: $y = 3x^3 + x^2$, so $y' = 9x^2 + 2x = 40$. ✓

A useful consequence: for a constant $c$, $(c\,u)' = 0 \cdot u + c\,u' = c\,u'$.

#### Rule 4: Derivative of $e^x$

By exponent rules, $e^{x+h} = e^x e^h$, so:

$$
\frac{e^{x+h} - e^x}{h} = e^x \cdot \frac{e^h - 1}{h}
$$

What does the second factor do as $h$ shrinks?

| $h$ | $(e^h - 1)/h$ |
| --- | --- |
| $0.1$ | $1.051709$ |
| $0.01$ | $1.005017$ |
| $0.001$ | $1.000500$ |

It approaches $1$. This is the special property of the number $e$:

$$
\frac{d}{dx}e^x = e^x
$$

The power rule does **not** apply here. In $x^2$ the input is the base. In $e^x$ the input is the exponent.

#### Rule 5: Chain rule

Return to $y = (3x+1)^2$. Name the inside $u = 3x+1$, so $y = u^2$. At $x = 1$:

```mermaid
flowchart LR
    X["x: 1 to 1.001<br/>change 0.001"] -->|"inner slope du/dx = 3"| U["u: 4 to 4.003<br/>change 0.003"]
    U -->|"outer slope dy/du = 2u = 8"| Y["y: 16 to 16.024009<br/>change about 0.024"]
```

The nudge is tripled by the first step, and *that* change is then multiplied by about 8. The total is $3 \times 8 = 24$. Written with changes:

$$
\frac{\Delta y}{\Delta x} = \frac{\Delta y}{\Delta u} \cdot \frac{\Delta u}{\Delta x}
$$

Shrinking the nudge gives the rule:

$$
\frac{d}{dx}f(g(x)) = f'(g(x)) \cdot g'(x)
$$

In words: **the outer slope, evaluated at the inner value, times the inner slope.** (The fraction argument needs $\Delta u \neq 0$. A full proof handles the other case separately and reaches the same rule.)

#### Two misconceptions to remove

| Wrong belief | Applied to $(3x+1)^2$ at $x=1$ | Why it fails |
| --- | --- | --- |
| The answer is $f'(g'(x))$ | $f'(3) = 6$ | The outer function receives $u = 4$, so its slope must be measured at $4$. It never receives $3$. |
| Add the slopes along the chain | $8 + 3 = 11$ | If $y$ moves 8 per unit of $u$, and $u$ moves 3 per unit of $x$, then $y$ moves 24 per unit of $x$. |

Adding belongs to the **sum** rule, where two changes sit side by side. Multiplying belongs to the **chain** rule, where one change feeds the next.

#### Derivative of $\ln x$, using the chain rule

For $x > 0$, $e^{\ln x} = x$. We take as given that $\ln$ is differentiable there, and differentiate both sides:

| Line | Reason |
| --- | --- |
| $e^{\ln x} \cdot (\ln x)' = 1$ | Left: chain rule with the exp rule. Right: power rule. |
| $x \cdot (\ln x)' = 1$ | $e^{\ln x} = x$ |
| $(\ln x)' = \dfrac{1}{x}$ | Divide by $x$. |

#### The procedure

```mermaid
flowchart TD
    A["Which operation would you do LAST when plugging in a number?"] --> S["Add: sum rule"]
    A --> P["Multiply: product rule"]
    A --> C["Apply ln, exp, or a power to a sub-expression: chain rule"]
    S --> R["Repeat on each smaller piece"]
    P --> R
    C --> R
    R --> E["Plug in the point"]
    E --> N["Check with a central difference"]
```

#### Complete worked example: $y = \ln(1 + e^w)$

This function is often called **softplus**. The input is now named $w$.

**Step 0: Split it.** The last operation is $\ln$, so set $u = 1 + e^w$ and $y = \ln u$.

| Line | Result | Rule named | Why it is used |
| --- | --- | --- | --- |
| 1 | $\dfrac{dy}{du} = \dfrac{1}{u}$ | Log rule | The outer function is $\ln$. |
| 2 | $\dfrac{du}{dw} = \dfrac{d}{dw}1 + \dfrac{d}{dw}e^w$ | Sum rule | The inside is two added terms. |
| 3 | $\dfrac{du}{dw} = 0 + e^w$ | Constant fact, exp rule | $1$ never changes, and $e^w$ is its own slope. |
| 4 | $\dfrac{dy}{dw} = \dfrac{1}{u} \cdot e^w$ | Chain rule | Outer slope times inner slope. |
| 5 | $\dfrac{dy}{dw} = \dfrac{e^w}{1 + e^w}$ | Substitute $u$ | Express the answer in terms of $w$. |

At $w = 0$ the slope is $1/2$. At $w = \ln 3$, where $e^w = 3$, it is $3/4$.

**Trap:** $\ln(1 + e^w)$ is *not* $\ln 1 + \ln e^w$. Logs turn **products** into sums. They do nothing of the kind to sums.

**Confirm numerically.**

```python
import math

def softplus(w):
    return math.log(1 + math.exp(w))        # math.log is the natural log

def softplus_slope(w):                      # the formula from line 5
    return math.exp(w) / (1 + math.exp(w))

def central_difference(f, w, h=1e-5):       # f is a function passed in; 1e-5 is 0.00001
    return (f(w + h) - f(w - h)) / (2 * h)

for w in [-2.0, 0.0, 1.0, math.log(3)]:
    rule = softplus_slope(w)
    numeric = central_difference(softplus, w)
    assert abs(rule - numeric) < 1e-8       # abs gives the size of the gap
    print(f"{w:.6f}  {rule:.6f}  {numeric:.6f}")

print("all checks passed")
```

Expected output (input, rule, numeric):

```plaintext
-2.000000  0.119203  0.119203
0.000000  0.500000  0.500000
1.000000  0.731059  0.731059
1.098612  0.750000  0.750000
all checks passed
```

Agreement at several points is strong evidence that the formula is right. It is not a proof. The rules supply the reasoning.

### Faded Example

> [!question] Faded: a three-link chain  
> Differentiate $y = \ln(1 + e^{2w})$ and evaluate at $w = 0$. The links are:
>
> $$
> a = 2w, \qquad b = 1 + e^a, \qquad y = \ln b
> $$
>
> Fill in the blanks.
>
> 1. $\dfrac{da}{dw} = \underline{\quad}$
> 2. $\dfrac{db}{da} = \underline{\quad}$ (name two rules)
> 3. $\dfrac{dy}{db} = \underline{\quad}$
> 4. Combine with the operation $\underline{\quad}$, so $\dfrac{dy}{dw} = \underline{\qquad}$
> 5. Value at $w = 0$: $\underline{\quad}$

> [!check]- Answer & Why
>
> 1. $2$. This is a constant times $w$.
> 2. $e^a$. The sum rule splits the terms. The constant gives $0$ and the exp rule gives $e^a$.
> 3. $1/b$, by the log rule.
> 4. **Multiplication:** $\dfrac{dy}{dw} = \dfrac{1}{b}\cdot e^a \cdot 2 = \dfrac{2e^{2w}}{1 + e^{2w}}$. Each link rescales the change passed on by the one before it.
> 5. $2 \cdot 1 / (1 + 1) = 1$.
>
> If you got $1/2$, you dropped the innermost factor $2$. To check, run `central_difference` on a function returning `math.log(1 + math.exp(2 * w))`.

### Boundary Conditions & Failure Modes

#### The mathematical boundary

**Each composed piece must be differentiable at the point actually used.** That means the inner function at $x$, and the outer function at the value $g(x)$.

- $\ln u$ needs $u > 0$. For $\ln(x^2 - 4)$ at $x = 1$, the inside is $-3$, so the function has no real value and no derivative there.
- $|x|$ (the *absolute value*, meaning the size of $x$ without its sign) has a sharp corner at $0$. The slope is $-1$ on the left and $+1$ on the right, so there is no single derivative.
- $x^{1/2}$ at $0$: the slope grows without limit as you approach from the right, so there is no finite derivative.

> [!question] Can the check fool you?  
> What does the central difference report for $|x|$ at $x = 0$? Does that show the derivative exists?

> [!check]- Answer & Why  
> It reports $(|h| - |-h|)/(2h) = 0$. **The derivative still does not exist.** The two sides are symmetric and cancel. The one-sided quotients give $+1$ and $-1$, which disagree. A numeric check can expose a wrong formula, but it cannot establish differentiability.

One subtlety: if a piece is not differentiable, the chain rule cannot be used there, but the combined function may still have a derivative. For example, $|x|^2 = x^2$ has slope $0$ at $0$. In that case, simplify or go back to the difference quotient.

#### The computer boundary

A correct formula can still fail in floating point.

| Situation | What happens | Remedy |
| --- | --- | --- |
| $w = 1000$ in $e^w/(1+e^w)$ | `math.exp(1000)` overflows and raises `OverflowError` | For $w \ge 0$, use the equal form $1/(1 + e^{-w})$. |
| $w = -1000$ in $1/(1+e^{-w})$ | `math.exp(1000)` overflows again | For $w < 0$, use $e^w/(1+e^w)$. |
| $h = 10^{-17}$ at $w = 1$ | `w + h` and `w - h` both round to `w`, so the estimate is $0$ | Use a moderate value such as $h = 10^{-5}$. |

The two forms are equal because dividing the top and bottom of $e^w/(1+e^w)$ by $e^w$ gives $1/(e^{-w} + 1)$. Note that `softplus` itself also overflows for very large $w$.

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either key.

> [!question] Problem 1: all the rules together  
> Let $y = x^2 \ln(1 + 3x)$.
>
> 1. Differentiate it line by line and name each rule.
> 2. Evaluate at $x = 1$.
> 3. Write an `assert` that checks your formula with a central difference.
> 4. State one input where this procedure cannot be used, and why.

> [!check]- Answer & Why  
> **Last operation:** multiplication, so start with the product rule, with $u = x^2$ and $v = \ln(1+3x)$.
>
> - $u' = 2x$ (power rule).
> - $v' = \dfrac{1}{1+3x} \cdot 3$ (chain rule: log rule outside, sum and constant facts inside).
> - $y' = 2x\ln(1+3x) + \dfrac{3x^2}{1+3x}$ (product rule).
>
> At $x = 1$: $2\ln 4 + 3/4 \approx 3.522589$.
>
> 
>
```python
def F(x):
    return x**2 * math.log(1 + 3 * x)

rule = 2 * math.log(4) + 3 / 4
assert abs(rule - central_difference(F, 1.0)) < 1e-6
```
>
> **Boundary:** any $x \le -1/3$ makes $1 + 3x \le 0$, where the real logarithm is undefined.
>
> If you got $2x \cdot \frac{3}{1+3x} = 1.5$, you multiplied the two derivatives of a *product*. The rectangle shows that there are two separate strips to add.

> [!question] Problem 2 (transfer): the chain rule inside a loop  
> This function squares its input three times.
>
> 
>
```python
def repeated_square(x):
    value = x
    for step in range(3):       # runs three times
        value = value ** 2
    return value
```
>
> Change it to return **both** the value and the slope with respect to the original `x`. Use a second accumulator, without first writing a formula for the whole function. What should `slope` start at, and which line must come first inside the loop? Trace it for $x = 1.1$.

> [!check]- Answer & Why
>
> 
>
```python
def repeated_square(x):
    value = x
    slope = 1.0                     # x changes 1 unit per unit of x
    for step in range(3):
        slope = slope * 2 * value   # uses the value BEFORE squaring
        value = value ** 2
    return value, slope             # returns two results together
```
>
| After pass | `value` | Local slope used | `slope` |
| --- | --- | --- | --- |
| start | $1.1$ | none | $1$ |
| 1 | $1.21$ | $2 \times 1.1 = 2.2$ | $2.2$ |
| 2 | $1.4641$ | $2 \times 1.21 = 2.42$ | $5.324$ |
| 3 | $2.14358881$ | $2 \times 1.4641 = 2.9282$ | $15.5897368$ |
>
> **Why:** the accumulator starts at $1$ because no link has rescaled the change yet, and $1$ leaves a product unchanged. Starting at $0$ would keep it at $0$ forever. Each local slope must be measured at that link's *input*, so update `slope` before `value`.
>
> **Independent check:** the whole function is $x^8$, so the power rule gives $8x^7 = 8(1.1)^7 \approx 15.589737$. ✓

**Gate:** move on only if you can do both without looking back, including naming the rules in Problem 1 and explaining the update order in Problem 2.

### Retention Anchors

**Decision triggers**

| You see | Use |
| --- | --- |
| $x^n$ (input in the base) | $n x^{n-1}$ |
| $e^x$ (input in the exponent) | $e^x$ |
| $\ln x$, with $x > 0$ | $1/x$ |
| $u + v$ | $u' + v'$ |
| $u \cdot v$ | $u'v + uv'$ |
| $f(g(x))$ | $f'(g(x)) \cdot g'(x)$ |

**Invariants**

- Side by side in a sum: **add**. One feeding the next in a chain: **multiply**.
- Measure each slope at the value that link actually receives.
- Every link needs to be differentiable at that value for the chain rule to apply.

**Error traps**

- Writing $f'(g'(x))$ instead of $f'(g(x))\,g'(x)$.
- Forgetting the innermost factor.
- Splitting $\ln(a + b)$ into $\ln a + \ln b$.
- Treating a passed numeric check as proof.

**Say it from memory:** "Softplus: log outside, one plus exp inside. One over the inside, times $e^w$."
