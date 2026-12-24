## Gradient Checking and Custom Backward

### Advance Organizer

**Goal.** You will write your own backward rule for $\max(0, x)$ and test it against an independent estimate, so that you have evidence it is right.

**Refreshers**

- **PyTorch autograd:** it records operations on tensors in a computation graph, and `.backward()` walks that graph in reverse, applying local × upstream at each node.
- **Floating point:** a float keeps only a limited number of significant digits, about 7 in `float32` and 16 in `float64`.
- **Derivative:** it is the local sensitivity, meaning how much the output moves per tiny nudge of the input.

**Two new words.** The **analytic gradient** is what your backward formula returns. The **numeric gradient** is what you measure by nudging the input and rerunning only the forward computation.

**When this applies.** Use it whenever you write a backward rule yourself. PyTorch can already differentiate $\max(0,x)$. We practice on it because you can check every answer by hand.

```mermaid
flowchart TD
    X["Test input x, float64"] --> F["Your forward"]
    F --> L["Scalar L = sum of g times y"]
    L -->|"L.backward runs YOUR backward"| A["Analytic gradient a"]
    X -->|"Nudge one entry by +h and -h"| P["Run forward only, twice"]
    P --> N["Numeric gradient n"]
    A --> C{"Relative error of a vs n within tolerance?"}
    N --> C
```

The numeric path never calls your backward. That independence is why it can catch backward's mistakes. Here `g` is an upstream gradient that we pick ourselves.

> [!question] Entry Prediction  
> Let $y = \max(0, w)$ entry by entry, with loss $\sum (y - t)^2$, $w = [5, -2]$, $t = [3, 1]$ and learning rate $0.1$.
>
> A buggy backward for the max returns the upstream gradient **unchanged**, as if the slope were always 1.
>
> Over 30 gradient-descent steps, does the buggy version's loss fall? Does it end higher or lower than the correct version's loss?

> [!check]- Answer & Why  
> It falls, and it ends **lower** than the correct version.
>
| Step | Correct loss | Buggy loss | Buggy $w_2$ |
| --- | --- | --- | --- |
| 0 | 5.000 | 5.000 | −2.00 |
| 1 | 3.560 | 3.560 | −1.80 |
| 10 | 1.046 | 1.046 | 0.00 |
| 15 | 1.005 | 0.112 | 0.67 |
| 30 | 1.000 | 0.0001 | 0.99 |
>
> With the correct rule, $w_2$ sits where the output is flat, so its true gradient is 0 and it never moves. The bug pushes it anyway, and here that push happens to help.
>
> **Misconception 1: "A falling loss proves the gradients are correct."** It does not. This wrong gradient produced a better-looking loss curve. Check the gradient itself.

### Conceptual Why + Worked Example

#### Step 1: Nudge both ways

A one-sided finite difference nudges only forward. A **central-difference check** nudges both ways:

$$
\text{forward: } \frac{f(x+h)-f(x)}{h} \qquad \text{central: } \frac{f(x+h)-f(x-h)}{2h}
$$

Take $f(x) = x^3$ at $x = 2$, where the true derivative is $3x^2 = 12$. Let $h = 0.1$.

| Method | Arithmetic | Result | Error |
| --- | --- | --- | --- |
| Forward | $(9.261 - 8)/0.1$ | 12.61 | 0.61 |
| Central | $(9.261 - 6.859)/0.2$ | 12.01 | 0.01 |

**Why central wins.** Expand both cubes and subtract:

$$
(x+h)^3 - (x-h)^3 = 6x^2h + 2h^3
$$

Divide by $2h$ and you get $3x^2 + h^2$. The leftover error is $h^2$, so making $h$ 10 times smaller makes it 100 times smaller. The forward version has a leftover $3xh + h^2$, which shrinks only about 10 times.

#### Step 2: Do not make h too small

Here is the error of the central difference for the same $x^3$ example:

| $h$ | Error in `float64` | Error in `float32` |
| --- | --- | --- |
| $10^{-1}$ | $1\times10^{-2}$ | $1\times10^{-2}$ |
| $10^{-3}$ | $1\times10^{-6}$ | $4\times10^{-4}$ |
| $10^{-5}$ | $2\times10^{-10}$ | $2\times10^{-2}$ |
| $10^{-7}$ | $6\times10^{-9}$ | $4.8$ |
| $10^{-11}$ | $1\times10^{-6}$ | $12$ (estimate is 0) |

**Why the error comes back.** When $h$ is tiny, $f(x+h)$ and $f(x-h)$ agree in almost all their digits. Subtracting them cancels those digits and leaves mostly rounding noise, which dividing by $2h$ then magnifies.

So check in `float64`, with $h \approx 10^{-6}$.

#### Step 3: Judge the gap relative to size

A gap of 0.001 is tiny if the gradient is 1000 and huge if the gradient is 0.002. So we divide the gap by the size of the numbers:

$$
\text{rel} = \frac{|a - n|}{\max(|a|,\ |n|,\ 10^{-8})}
$$

The $10^{-8}$ floor prevents division by zero. A **relative error tolerance** is the largest `rel` you accept. A working default here, for `float64` and smooth regions, is $10^{-6}$. It is a convention, not a law.

#### Step 4: Write the custom Function

A **custom autograd Function** is one graph node for which you supply both directions.

```python
import torch

class MaxZero(torch.autograd.Function):
    @staticmethod                      # lives in the class, takes no self
    def forward(ctx, x):
        ctx.save_for_backward(x)       # ctx: this call's storage box
        return x.clamp(min=0)          # entries below 0 become 0

    @staticmethod
    def backward(ctx, grad_output):    # grad_output = upstream gradient
        (x,) = ctx.saved_tensors       # unpack the one saved tensor
        mask = (x > 0).to(grad_output.dtype)   # True/False -> 1.0/0.0
        return grad_output * mask      # upstream times local slope
```

- **Why save `x`?** The slope depends on which side of 0 each input was. This is your "closure that remembers its inputs".
- **Why multiply `grad_output`?** A backward returns a vector-Jacobian product, not the local slope alone.
- **Why is the return shaped like `x`?** A gradient takes its variable's shape. A backward returns one value for each input of `forward`, in the same order.
- **How do you call it?** Use `MaxZero.apply(x)`, which runs `forward` and records the node. Autograd does not look inside `forward`, so your `backward` is its only source for this gradient.

#### Step 5: Trace one check by hand

Take $x = [2, -1.5, 0.5]$ and $g = [2, -3, 5]$. Then $y = [2, 0, 0.5]$ and $L = \sum g\,y = 6.5$.

The analytic gradient is $g \times \text{mask} = [2, -3, 5] \times [1, 0, 1] = [2, 0, 5]$.

For the numeric gradient, use $h = 0.001$ and nudge **one entry at a time**:

| Nudged entry | $L(+h)$ | $L(-h)$ | $n = \Delta L / 2h$ |
| --- | --- | --- | --- |
| $x_1 = 2$ | 6.502 | 6.498 | 2 |
| $x_2 = -1.5$ | 6.500 | 6.500 | 0 |
| $x_3 = 0.5$ | 6.505 | 6.495 | 5 |

They match. Notice the test input includes both positive and negative entries, so both behaviors of the op get tested.

#### Step 6: Automate it

Run this after the class above. Here `numel()` counts entries, `clone()` makes an independent copy, and `view(-1)` lets you index any shape as a flat list.

```python
def numeric_grad(f, x, h=1e-6):
    grad = torch.zeros_like(x)
    with torch.no_grad():
        for i in range(x.numel()):
            plus, minus = x.clone(), x.clone()
            plus.view(-1)[i] += h
            minus.view(-1)[i] -= h
            grad.view(-1)[i] = (f(plus) - f(minus)) / (2 * h)
    return grad

def rel_error(a, n):
    scale = torch.maximum(a.abs(), n.abs()).clamp(min=1e-8)
    return ((a - n).abs() / scale).max().item()   # worst entry

g = torch.tensor([2.0, -3.0, 5.0], dtype=torch.float64)
x = torch.tensor([2.0, -1.5, 0.5], dtype=torch.float64, requires_grad=True)

def loss(z):
    return (g * MaxZero.apply(z)).sum()

loss(x).backward()
n = numeric_grad(loss, x.detach())
assert rel_error(x.grad, n) < 1e-6

# PyTorch's built-in checker: raises an error if the check fails
assert torch.autograd.gradcheck(MaxZero.apply, (x,))
```

`gradcheck` also uses central differences. Its default pass rule is $|a-n| \le \text{atol} + \text{rtol}\cdot|n|$, with `atol=1e-5`, `rtol=1e-3` and `eps=1e-6` (its name for $h$).

### Faded Example

Now cap values at 1, so $f(x) = \min(x, 1)$. Fill in blanks A to D.

```python
class CapAtOne(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x):
        ctx.save_for_backward(x)
        return x.clamp(max=1)

    @staticmethod
    def backward(ctx, grad_output):
        (x,) = ctx.saved_tensors
        mask = ________      # Blank A
        return ________      # Blank B
```

> [!question] Faded steps  
> Use $x = [0.2, 3.0, -4.0]$ and $g = [4, 7, -2]$, so $L = 15.8$.
>
> - **A, B:** complete `backward`.
> - **C:** nudge only the third entry with $h = 0.001$. Find $L(+h)$, $L(-h)$ and $n_3$.
> - **D:** which input value would be a bad test point, and why?

> [!check]- Answer & Why  
> **A:** `(x < 1).to(grad_output.dtype)`. The output follows the input only below the cap, so the slope there is 1. Above the cap the output is stuck, so the slope is 0.
>
> **B:** `grad_output * mask`. The result is $[4, 0, -2]$.
>
> **C:** $L(+h) = 15.798$ and $L(-h) = 15.802$, so $n_3 = -0.004/0.002 = -2$. It matches the third analytic entry.
>
> **D:** $x = 1$. The slope jumps from 1 to 0 there, so no single derivative exists. Notice the sharp corner moved from 0 to 1 because the op changed.

### Boundary Conditions & Failure Modes

#### 1. The check misleads at the kink

A **kink** is a sharp corner in a graph. At $x = 0$, the slope of $\max(0,x)$ is 0 from the left and 1 from the right.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 240" width="100%" style="max-width:420px" role="img">  
 <title>Central difference across the kink of max(0,x) (svg_diagram)</title>  
 <line x1="30" y1="190" x2="390" y2="190" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <line x1="210" y1="30" x2="210" y2="205" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <polyline points="35,190 210,190 350,50" fill="none" stroke="currentColor" stroke-width="3" />  
 <line x1="126" y1="190" x2="294" y2="106" stroke="`#d9480f`" stroke-width="3" stroke-dasharray="7 5" />  
 <circle cx="126" cy="190" r="5" fill="`#d9480f`" />  
 <circle cx="294" cy="106" r="5" fill="`#d9480f`" />  
 <text x="126" y="212" text-anchor="middle" font-size="13" fill="currentColor">−h</text>  
 <text x="294" y="212" text-anchor="middle" font-size="13" fill="currentColor">+h</text>  
 <text x="70" y="176" font-size="13" fill="currentColor">slope 0</text>  
 <text x="340" y="88" font-size="13" fill="currentColor">slope 1</text>  
 <text x="228" y="160" font-size="13" fill="`#d9480f`">central slope 0.5</text>  
 <text x="210" y="232" text-anchor="middle" font-size="12" fill="currentColor">Central difference at the kink (svg_diagram)</text>  
</svg>

The central difference averages the two sides and reports 0.5. Our backward says 0, so the check fails although 0 is an accepted choice there.

The trouble also reaches nearby points. At $x = 3\times10^{-7}$ with $h = 10^{-6}$, the nudge crosses the corner and the estimate is 0.65 instead of 1. **Keep test points much farther than $h$ from any kink.**

Built-ins also differ exactly at the corner: `torch.relu` (PyTorch's built-in $\max(0,x)$) gives slope 0 at 0, while `x.clamp(min=0)` gives 1.

#### 2. The check misleads in low precision

Run the correct op in `float32` with $h = 10^{-6}$. At $x = 2$ the numeric slope comes out as **0.954** instead of 1.

Near 2, neighboring `float32` values are about $2\times10^{-7}$ apart. So $x+h$ and $x-h$ get rounded, and their real gap is not $2h$. Correct code then looks about 5% wrong. A larger $h$ reduces this but cannot reach `float64` accuracy.

#### 3. A weak test can pass wrong code

| Weak test | Bug it misses | Fix |
| --- | --- | --- |
| Only positive inputs | Forgetting the mask | Test both sides of the kink |
| $L = \sum y$, so $g$ is all ones | Ignoring `grad_output` and returning `mask` | Use uneven `g` |
| `gradcheck` on a one-entry input | Same bug, since the upstream it sends is just 1 | Use several entries |
| Very small gradients with default `atol` | Returning 0 when the truth is $10^{-6}$ | Also check relative error, or tighten `atol` |
| A few test points | Errors in input regions never visited | Cover each branch and relevant scales |

A passing check is evidence **at the points and upstream values you tested**. It is not a proof for all inputs.

#### 4. Numeric gradients are too expensive for training

**Misconception 2: "Numeric gradients are cheap enough to train with."** Each parameter needs two forward runs of its own.

Suppose there are 1,000,000 parameters and one forward run takes 10 ms. One numeric gradient costs $2{,}000{,}000 \times 0.01 = 20{,}000$ seconds, about **5.6 hours per update**.

One backward pass gets all million entries for roughly the cost of a few forward runs, well under a second here. Use numeric gradients to **test small cases**, and backward to **train**.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: build and verify  
> Write a custom Function `SquareMaxZero` for $f(x) = \max(0,x)^2$.
>
> 1. For $x = [3, -2, 0.5]$ and $g = [1, 4, -6]$, compute the analytic gradient by hand.
> 2. Write `forward` and `backward`.
> 3. Write the lines that check it with `numeric_grad`, `rel_error` and `gradcheck`.

> [!check]- Answer & Why  
> The local slope is $2\max(0,x) = [6, 0, 1]$. Multiplying by $g$ gives $[6, 0, -6]$.
>
> 
>
```python
class SquareMaxZero(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x):
        ctx.save_for_backward(x)
        return x.clamp(min=0) ** 2

    @staticmethod
    def backward(ctx, grad_output):
        (x,) = ctx.saved_tensors
        return grad_output * 2 * x.clamp(min=0)

g = torch.tensor([1.0, 4.0, -6.0], dtype=torch.float64)
x = torch.tensor([3.0, -2.0, 0.5], dtype=torch.float64, requires_grad=True)

def loss(z):
    return (g * SquareMaxZero.apply(z)).sum()

loss(x).backward()
assert rel_error(x.grad, numeric_grad(loss, x.detach())) < 1e-6
assert torch.autograd.gradcheck(SquareMaxZero.apply, (x,))
```
>
> No separate mask is needed because `x.clamp(min=0)` is already 0 for negative inputs. Squaring also smooths the corner: the slope approaches 0 from both sides.

> [!question] Problem 2: transfer to two inputs  
> A teammate writes a Function for the elementwise larger of `a` and `b`. Its backward returns `g * (a > b)` for `a` and `g * (b > a)` for `b`.
>
> With $a = [1, 4]$, $b = [3, 4]$ and $g = [2, 10]$, the check fails. Which entry fails, what do the two methods report, and what would you change in the test?

> [!check]- Answer & Why  
> The **second** entry fails, where $a = b = 4$.
>
> - Analytically, both strict comparisons are false, so both gradients are 0.
> - Numerically, nudging $a_2$ gives $(\max(4+h,4) - \max(4-h,4))/2h = 0.5$. Times $g_2 = 10$, that is 5. The same happens for $b_2$.
>
> A tie is a kink, just like $x = 0$ before. Use values where $a$ and $b$ differ by much more than $h$, and include cases where **each** one wins. For example, $a = [1, 6]$ and $b = [3, 4]$.
>
> Separately, decide what a tie should do. This rule sends no gradient to either input, which may be undesirable even though the numeric check cannot settle the choice.

> [!question] Problem 3: judge the evidence  
> A colleague says: "`gradcheck` passed on `torch.tensor([2.0])` in `float64`, and the loss fell for 100 steps. My backward is correct." Name two bugs that could still be there.
>
> Then estimate the cost of one numeric gradient for 50,000 parameters at 4 ms per forward run.

> [!check]- Answer & Why  
> **Missed bug 1:** the mask is missing. The only test input is positive, so the flat side was never visited.
>
> **Missed bug 2:** `grad_output` is ignored. With one output, `gradcheck` sends an upstream of 1, so multiplying by it or not looks identical.
>
> The falling loss does not rule out either one.
>
> **Cost:** $2 \times 50{,}000 \times 0.004 = 400$ seconds, for a single update.

### Retention Anchors

**Decision triggers**

- You wrote a `backward`: check it before training with it.
- A check fails: look for a test point near a kink and for `float32`, then suspect the formula.

**Invariants**

- `backward` returns upstream × local slope, one result per input, shaped like that input.
- Central difference: $(f(x+h) - f(x-h))/2h$, one entry at a time.
- Default test setup: `float64`, $h = 10^{-6}$, several entries, both branches, uneven upstream values.

**Error traps**

- "The loss fell, so the gradient is right."
- "The check passed, so it is right everywhere."
- "A smaller $h$ is always better."
- "I can train with numeric gradients."
