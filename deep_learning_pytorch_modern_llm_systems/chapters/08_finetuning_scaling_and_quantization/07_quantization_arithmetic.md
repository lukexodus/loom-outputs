## Quantization Arithmetic

### Advance Organizer

**Goal.** By the end you can turn a small matrix of decimals into 8-bit integers and back, by hand and in PyTorch. You can also state the largest rounding error in advance and predict what one unusually large value will do.

**Two refreshers.**

- **Dtypes and memory (ch01.it05):** a tensor's memory is its number of elements times the bytes per element, so `float32` costs 4 bytes per element and `int8` costs 1.
- **Bits and floating point (ch00.it06):** 8 bits give $2^8 = 256$ patterns, and a float's exponent lets its spacing grow with the size of the number.

**When this procedure applies.** Use it to store decimals in fewer bytes when a small, predictable error is acceptable. **Quantizing** means replacing each decimal with an integer from a small set. **Dequantizing** means turning that integer back into an approximate decimal.

> [!question] Entry Prediction  
> You must store `w = [0.104, -0.253, 0.398, 1.27]` as whole numbers from $-127$ to $127$. You divide every entry by **one shared step size**, chosen so that the largest magnitude (size ignoring sign) lands on $127$. Then you round.
>
> 1. What do the four values become after you multiply the integers by the step size again?
> 2. Now replace `1.27` with `127.0`. What happens to the other three values?

> [!check]- Answer & Why
>
> 1. The step is $1.27/127 = 0.01$. The integers are `[10, -25, 40, 127]`, which restore to `[0.10, -0.25, 0.40, 1.27]`. **Why:** the decimals survive because we divide by the step *before* rounding. Simply dropping the decimals of `w` would give `[0, 0, 0, 1]`.
> 2. The step becomes $127/127 = 1$, and the result is `[0, 0, 0, 127]`. **Why:** all four values share one step. A large value forces a coarse step on everyone, and the small values are erased.

### Conceptual Why + Worked Example

#### Scale and zero-point

A signed 8-bit integer (`int8`) can hold $-128$ to $127$. An unsigned one (`uint8`) can hold $0$ to $255$. The stored integer is called a **code**, written $q$.

A code means nothing until you know two extra numbers:

| Symbol | Name | Meaning |
| --- | --- | --- |
| $s > 0$ | **scale** | real-value width of one integer step |
| $z$ | **zero-point** | the code that stands for real $0.0$ |

To dequantize, count how many steps $q$ is from the zero-point, then multiply by the step width:

$$
\hat{x} = s\,(q - z)
$$

To quantize, run that backwards, then round and clip:

$$
q = \text{clip}\big(\text{round}(x/s) + z,\; q_{\min},\; q_{\max}\big)
$$

**Clip** (also called clamp) means that a result below $q_{\min}$ becomes $q_{\min}$, and a result above $q_{\max}$ becomes $q_{\max}$. The hat in $\hat{x}$ means "approximation of $x$".

```mermaid
flowchart LR
  X["float x"] --> D["divide by s"]
  D --> R["round<br/>moves at most half a step"]
  R --> Z["add zero-point z"]
  Z --> C{"inside q_min to q_max?"}
  C -- yes --> Q["store 8-bit code q"]
  C -- "no" --> E["clip to end code<br/>error can exceed half a step"]
  E --> Q
  Q --> U["compute s times (q minus z)"]
  U --> H["approximation x-hat"]
```

#### Symmetric mapping, worked by hand

A **symmetric** mapping fixes $z = 0$, so real zero is code $0$ and the positive and negative sides mirror each other. In this unit we use codes $[-127, 127]$ and leave $-128$ unused:

$$
s = \frac{\max \lvert x \rvert}{127}
$$

Take this matrix:

$$
W = \begin{bmatrix} 0.50 & -1.234 & 0.073 \\ 2.54 & -0.315 & 0.009 \end{bmatrix}
$$

**Step 1: find the largest magnitude.** It is $2.54$. This decides how far the codes must reach.

**Step 2: compute the scale.** $s = 2.54/127 = 0.02$. Now $2.54$ lands exactly on code $127$.

**Step 3: divide, round, and restore.**

| $x$ | $x/s$ | $q$ | $\hat{x} = 0.02q$ | $x - \hat{x}$ |
| --- | --- | --- | --- | --- |
| 0.50 | 25.00 | 25 | 0.50 | 0.000 |
| −1.234 | −61.70 | −62 | −1.24 | 0.006 |
| 0.073 | 3.65 | 4 | 0.08 | −0.007 |
| 2.54 | 127.00 | 127 | 2.54 | 0.000 |
| −0.315 | −15.75 | −16 | −0.32 | 0.005 |
| 0.009 | 0.45 | 0 | 0.00 | 0.009 |

**Step 4: check the errors.** The largest is $0.009$, which is below $s/2 = 0.01$.

#### Why the rounding error is at most half a step

Rounding moves a number to the nearest whole number, so it moves it by at most $0.5$:

$$
\left\lvert \frac{x}{s} - \text{round}\!\left(\frac{x}{s}\right) \right\rvert \le \frac{1}{2}
$$

If no clipping happens, $q - z = \text{round}(x/s)$. Multiply both sides by $s$:

$$
\lvert x - \hat{x} \rvert \le \frac{s}{2}
$$

This is the **rounding error** bound. The **clipping error** is the extra damage when a value falls outside the codes' reach, and this bound does not cover it.

**Link to floating point.** A float's spacing shrinks near zero, so small numbers keep their detail. Here the spacing is $s$ everywhere. In the table, $0.009$ became $0$: the error is within the bound, yet it is $100\%$ of that value.

> [!warning] Misconception: "int8 quantization just chops off decimal places"  
> Chopping $W$ gives `[[0, -1, 0], [2, 0, 0]]`, with a worst error of $0.54$. That is 54 times our bound of $0.01$. Quantization first **stretches** the values across the available codes by dividing by $s$, and only then rounds to the nearest code. In PyTorch, `W.to(torch.int8)` on its own only chops toward zero.

#### Asymmetric mapping

An **asymmetric** mapping lets $z$ move, so the codes can cover a lopsided range exactly from its low end to its high end. We use `uint8`, with $q_{\min}=0$ and $q_{\max}=255$:

$$
s = \frac{x_{\max} - x_{\min}}{q_{\max} - q_{\min}}, \qquad z = \text{round}\!\left(q_{\min} - \frac{x_{\min}}{s}\right)
$$

Always stretch the range to include $0$: use $x_{\min} \le 0 \le x_{\max}$. This lets real zero, which is common after an activation function or in padding, be stored exactly.

For `x = [-0.50, 0.00, 0.637, 2.05]`, the scale is $s = 2.55/255 = 0.01$ and the zero-point is $z = 0 - (-0.50/0.01) = 50$.

| $x$ | $\text{round}(x/s)$ | $q$ (add 50) | $\hat{x} = s(q-50)$ | $x - \hat{x}$ |
| --- | --- | --- | --- | --- |
| −0.50 | −50 | 0 | −0.50 | 0.000 |
| 0.00 | 0 | 50 | 0.00 | 0.000 |
| 0.637 | 64 | 114 | 0.64 | −0.003 |
| 2.05 | 205 | 255 | 2.05 | 0.000 |

A symmetric mapping of the same data has $s = 2.05/127 \approx 0.0161$. Its error bound is about $0.0081$, compared with $0.005$ here, because many of its negative codes are never used.

| Choice | Strength | Cost |
| --- | --- | --- |
| Symmetric ($z=0$) | simpler: dequantizing is one multiply | wastes codes on lopsided data |
| Asymmetric | finer steps for lopsided data | must store and subtract $z$ |

#### Rounding versus clipping, as a picture

This toy uses only the codes $-3$ to $3$ so that every step is visible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 165" width="100%" role="img" aria-label="Rounding versus clipping number line (svg_diagram)">  
<title>Rounding versus clipping number line (svg_diagram)</title>  
<line x1="50" y1="70" x2="575" y2="70" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1.5"><line x1="80" y1="63" x2="80" y2="77" /><line x1="140" y1="63" x2="140" y2="77" /><line x1="200" y1="63" x2="200" y2="77" /><line x1="260" y1="63" x2="260" y2="77" /><line x1="320" y1="63" x2="320" y2="77" /><line x1="380" y1="63" x2="380" y2="77" /><line x1="440" y1="63" x2="440" y2="77" /></g>  
<g fill="currentColor" font-size="13" text-anchor="middle"><text x="80" y="92">−3</text><text x="140" y="92">−2</text><text x="200" y="92">−1</text><text x="260" y="92">0</text><text x="320" y="92">1</text><text x="380" y="92">2</text><text x="440" y="92">3</text><circle cx="338" cy="70" r="4" /><circle cx="536" cy="70" r="4" /><text x="315" y="32">x = 1.3 becomes 1</text><text x="495" y="22">x = 4.6 becomes 3</text><text x="260" y="124">codes reach from −3 to 3 (s = 1)</text><text x="260" y="152">rounding: error 0.3, within s/2</text><text x="495" y="152">clipping: error 1.6, beyond s/2</text></g>  
<g fill="none" stroke="currentColor" stroke-width="1.5"><path d="M338,64 Q329,36 320,62" /><path d="M536,64 Q488,8 440,62" /><path d="M80,101 L80,108 L440,108 L440,101" /></g>  
<g fill="currentColor"><polygon points="320,66 316,57 324,57" /><polygon points="440,66 440,55 448,61" /></g>  
</svg>

#### One outlier damages its neighbours

An **outlier** is a value far larger in size than the rest. Under a symmetric mapping, the error bound is $s/2 = \max\lvert x\rvert / 254$. Make the largest value 10 times bigger and the bound for **every** entry sharing that scale becomes 10 times bigger.

Here the vector is `[0.104, -0.253, 0.398, M]`:

| $M$ | $s$ | restored values | worst error on the small three |
| --- | --- | --- | --- |
| 1.27 | 0.01 | 0.10, −0.25, 0.40, 1.27 | 0.004 |
| 12.7 | 0.1 | 0.1, −0.3, 0.4, 12.7 | 0.047 |
| 127 | 1 | 0, 0, 0, 127 | 0.398 |

> [!warning] Misconception: "An outlier affects only its own value"  
> The outlier itself is restored perfectly in all three rows. Its **neighbours** pay, because it sets the step size they must use.

#### Per-channel scaling

Using one scale for a whole tensor is called **per-tensor** scaling. **Per-channel** scaling gives each channel its own scale. For an affine layer's weight in PyTorch, with shape `(outputs, inputs)`, each row feeds one output channel, so we use one scale per row.

$$
A = \begin{bmatrix} 0.0132 & -0.127 & 0.0647 \\ 12.7 & -3.14 & 0.52 \end{bmatrix}
$$

| Method | Row 0 scale | Row 0 restored | Row 1 scale | Row 1 restored |
| --- | --- | --- | --- | --- |
| Per-tensor | 0.1 | 0.0, −0.1, 0.1 | 0.1 | 12.7, −3.1, 0.5 |
| Per-channel | 0.001 | 0.013, −0.127, 0.065 | 0.1 | 12.7, −3.1, 0.5 |

Row 1 is unchanged. Row 0 is rescued because the large values no longer set its step. The price is one stored scale per row.

For a $4096 \times 4096$ weight, `float32` needs 64 MiB (1 MiB = $1024^2$ bytes). The `int8` codes need 16 MiB, and 4096 `float32` scales add only 16 KiB (1 KiB = 1024 bytes).

#### Runnable implementation

```python
import torch

def quantize_symmetric(x, dim=None):
    # dim=None: one scale for the whole tensor
    # dim=1 on a matrix: take the max ACROSS columns, so one scale per row
    if dim is None:
        max_abs = x.abs().max()
    else:
        max_abs = x.abs().amax(dim=dim, keepdim=True)  # keepdim so it broadcasts
    s = max_abs / 127
    s = torch.where(s == 0, torch.ones_like(s), s)     # all zeros: avoid 0/0
    q = torch.clamp(torch.round(x / s), -127, 127).to(torch.int8)
    return q, s

def quantize_asymmetric(x, q_min=0, q_max=255):
    lo = torch.clamp(x.min(), max=0.0)                 # range must include 0
    hi = torch.clamp(x.max(), min=0.0)
    s = (hi - lo) / (q_max - q_min)
    s = torch.where(s == 0, torch.ones_like(s), s)
    z = torch.clamp(torch.round(q_min - lo / s), q_min, q_max)
    q = torch.clamp(torch.round(x / s) + z, q_min, q_max).to(torch.uint8)
    return q, s, z

def dequantize(q, s, z=0):
    return s * (q.to(torch.float32) - z)               # convert BEFORE subtracting

# symmetric, per-tensor
W = torch.tensor([[0.50, -1.234, 0.073], [2.54, -0.315, 0.009]])
q, s = quantize_symmetric(W)
assert q.tolist() == [[25, -62, 4], [127, -16, 0]]
assert (W - dequantize(q, s)).abs().max() <= s / 2 + 1e-6  # slack for float rounding
assert q.element_size() == 1 and W.element_size() == 4

# asymmetric
x = torch.tensor([-0.50, 0.00, 0.637, 2.05])
q, s, z = quantize_asymmetric(x)
assert q.tolist() == [0, 50, 114, 255]
assert (x - dequantize(q, s, z)).abs().max() <= s / 2 + 1e-6

# per-row
A = torch.tensor([[0.0132, -0.127, 0.0647], [12.7, -3.14, 0.52]])
q, s = quantize_symmetric(A, dim=1)
assert s.shape == (2, 1)
assert q.tolist() == [[13, -127, 65], [127, -31, 5]]
assert ((A - dequantize(q, s)).abs() <= s / 2 + 1e-6).all()
print("all checks passed")
```

### Faded Example

Use symmetric, per-tensor quantization on:

$$
B = \begin{bmatrix} 0.80 & -0.333 & 0.041 \\ -1.905 & 0.62 & -0.007 \end{bmatrix}
$$

> [!question] Fill the missing steps
>
> 1. Largest magnitude: $1.905$. Scale: $s =$ ____
> 2. Codes: `[[53, ____, ____], [____, 41, ____]]`
> 3. Restored values: ____
> 4. Worst absolute error: ____. Error bound: ____
> 5. Complete the per-row version of the function:
>
> 
>
```python
def quantize_rows(x):
    max_abs = x.abs().amax(dim=____, keepdim=____)
    s = ____
    q = torch.clamp(torch.____(x / s), -127, 127).to(____)
    return q, s
```

> [!check]- Answer & Why
>
> 1. $s = 1.905/127 = 0.015$. **Why:** the largest magnitude must land on code 127, even though it is negative.
> 2. `[[53, -22, 3], [-127, 41, 0]]`. **Why:** the quotients are $53.33, -22.2, 2.73, -127, 41.33, -0.47$, and each goes to the nearest whole number.
> 3. `[[0.795, -0.330, 0.045], [-1.905, 0.615, 0.000]]`. **Why:** each is $0.015q$, since $z=0$.
> 4. Worst error $0.007$ (at $-0.007$). Bound $s/2 = 0.0075$. **Why:** nothing was clipped, so the half-step bound applies.
> 5. The completed function is below. **Why:** `dim=1` reduces across the columns, leaving one maximum per row. `keepdim=True` gives shape `(rows, 1)`, which broadcasts along each row. This version assumes no row is entirely zero.
>
> 
>
```python
def quantize_rows(x):
    max_abs = x.abs().amax(dim=1, keepdim=True)
    s = max_abs / 127
    q = torch.clamp(torch.round(x / s), -127, 127).to(torch.int8)
    return q, s
```

> [!question] One asymmetric step  
> For `x = [-1.0, 0.0, 0.333, 4.1]` with `uint8`, find $s$, $z$, the code for $0.333$, and its error.

> [!check]- Answer & Why  
> $s = 5.1/255 = 0.02$ and $z = 0 - (-1.0/0.02) = 50$. The code is $\text{round}(16.65) + 50 = 67$, which restores to $0.02 \times 17 = 0.34$. The error is $-0.007$, within $s/2 = 0.01$. **Why:** $z$ shifts the codes so that the lowest value, $-1.0$, sits at code $0$.

### Boundary Conditions & Failure Modes

**The half-step bound holds only inside the clipping range.** For a given $s$ and $z$, that range runs from $s(q_{\min} - z)$ to $s(q_{\max} - z)$.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A saved scale is reused on larger data | values are clipped, and error can be far above $s/2$ | check the range, or compute a new scale |
| One outlier under a shared scale | small values collapse to the same few codes | separate scales by channel, or clip on purpose |
| Several outliers inside one channel | per-channel scaling does not protect that channel | inspect the values within the channel |
| `inf` or `NaN` (not-a-number) in the input | the scale or the codes become meaningless | assert `torch.isfinite(x).all()` first |
| Missing clamp before the integer cast | out-of-range results are not guaranteed to stop at the end code and may flip sign | always clamp, then cast |
| Subtracting $z$ while still in `uint8` | negative results wrap around: $14 - 50$ becomes $220$ | convert to float first |
| A value exactly halfway between codes | `torch.round` picks the even neighbour: $2.5 \to 2$, $3.5 \to 4$ | expect this in hand checks; the error is still $s/2$ |

**Clipping on purpose is a trade.** Keep $s = 0.01$ for `[0.104, -0.253, 0.398, 127]`. The small values restore to `0.10, -0.25, 0.40`, but the outlier becomes $1.27$, an error of $125.73$. Whether that is acceptable depends on how much the outlier matters to the result. Error size alone cannot tell you.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: by hand
>
> $$
> C = \begin{bmatrix} 0.254 & -0.1014 & 0.0333 \\ -50.8 & 7.3 & 0.9 \end{bmatrix}
> $$
>
> Using symmetric `int8`:
>
> 1. Quantize and dequantize with one scale for the whole matrix. Give the worst absolute error.
> 2. Repeat with one scale per row. Which row changes, and why?
> 3. Count the bytes for the original `float32` matrix and for both quantized versions, including `float32` scales.

> [!check]- Answer & Why
>
> 1. $s = 50.8/127 = 0.4$. Codes: `[[1, 0, 0], [-127, 18, 2]]`. Restored: `[[0.4, 0, 0], [-50.8, 7.2, 0.8]]`. The worst error is $0.146$ (at $0.254$), within $s/2 = 0.2$. **Why:** $-50.8$ sets the step, so row 0 is almost erased.
> 2. Row 0 gets $s = 0.254/127 = 0.002$. Its codes are `[127, -51, 17]`, restoring to `[0.254, -0.102, 0.034]`, with worst error $0.0007$. Row 1 is identical to before. **Why:** row 1 already contained the matrix maximum, so its own scale is the old shared scale.
> 3. Original: $6 \times 4 = 24$ bytes. Per-tensor: $6 + 4 = 10$ bytes. Per-row: $6 + 2 \times 4 = 14$ bytes. **Why:** scale overhead is large for tiny matrices and becomes negligible as rows get longer.

> [!question] Problem 2: code from a blank file  
> Write functions that quantize a matrix to symmetric `int8` with **one scale per column** and dequantize it. Test them on `D = torch.tensor([[0.254, 40.0], [-0.1, -10.0]])`. Assert the scale's shape, the exact codes, and the error bound.

> [!check]- Answer & Why
>
> 
>
```python
import torch

def quantize_columns(x):
    max_abs = x.abs().amax(dim=0, keepdim=True)
    s = max_abs / 127
    s = torch.where(s == 0, torch.ones_like(s), s)
    q = torch.clamp(torch.round(x / s), -127, 127).to(torch.int8)
    return q, s

def dequantize(q, s):
    return s * q.to(torch.float32)

D = torch.tensor([[0.254, 40.0], [-0.1, -10.0]])
q, s = quantize_columns(D)
assert s.shape == (1, 2)
assert q.tolist() == [[127, 127], [-50, -32]]
assert ((D - dequantize(q, s)).abs() <= s / 2 + 1e-6).all()
```
>
> **Why:** `dim=0` reduces down the rows, leaving one maximum per column. The shape `(1, 2)` then broadcasts down each column. The argument names the axis you collapse, not the axis that keeps separate scales.

> [!question] Problem 3: transfer to a new case  
> A program computed $s = 0.05$ (symmetric `int8`) from yesterday's numbers and reuses it. Today it receives `[3.02, -0.024, 9.0, -7.0]`.
>
> 1. Predict the restored values.
> 2. Which entries satisfy the $s/2$ bound?
> 3. Choose a new scale that clips nothing, and state its bound.
> 4. What does that new scale cost the small value $-0.024$?

> [!check]- Answer & Why
>
> 1. `[3.0, 0.0, 6.35, -6.35]`. **Why:** the largest reachable magnitude is $127 \times 0.05 = 6.35$.
> 2. Only $3.02$ (error $0.02$) and $-0.024$ (error $0.024$) satisfy the bound of $0.025$. The errors for $9.0$ and $-7.0$ are $2.65$ and $0.65$. **Why:** both lie outside the clipping range, where the bound makes no promise.
> 3. $s = 9.0/127 \approx 0.0709$, with bound $s/2 \approx 0.0354$.
> 4. $-0.024/0.0709 \approx -0.34$, so it still becomes $0$. The guaranteed error for **all** entries has grown from $0.025$ (for in-range values) to about $0.035$. **Why:** reaching further with the same number of codes means wider steps.

### Retention Anchors

**Decision triggers**

- Data centred around zero: start with symmetric.
- Data mostly on one side of zero: consider asymmetric.
- Channels with very different magnitudes: use per-channel.
- A scale reused on new data: check for clipping.

**Invariants**

- Dequantize: $\hat{x} = s(q - z)$.
- Quantize: divide, round, add $z$, clip, cast.
- Inside the clipping range: $\lvert x - \hat{x}\rvert \le s/2$.
- Symmetric `int8`: $s = \max\lvert x\rvert/127$, so the bound is $\max\lvert x\rvert/254$.
- Real zero is stored exactly as code $z$.

**Common error traps**

- Casting to `int8` without scaling.
- Assuming an outlier hurts only itself.
- Applying the $s/2$ bound to a clipped value.
- Confusing `dim=0` (per column) with `dim=1` (per row).
- Subtracting the zero-point before converting from `uint8`.
- Reading a small absolute error as a small relative error.
