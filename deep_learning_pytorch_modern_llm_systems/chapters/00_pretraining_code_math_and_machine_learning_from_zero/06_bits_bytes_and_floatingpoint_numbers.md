## Bits, Bytes, and Floating-Point Numbers

### Advance Organizer

So far, numbers have behaved like perfect math objects. A computer instead stores each number using a **fixed count of on/off switches**. That one fact creates the four questions in this unit.

| Question | Idea that answers it |
| --- | --- |
| How much memory do my numbers take? | bit and byte |
| Which numbers can be stored? | floating-point exponent and mantissa |
| What happens to all the other numbers? | rounding |
| What happens to huge or tiny results? | overflow and underflow |

Model training does enormous amounts of arithmetic on stored numbers, so these questions come up constantly.

**Refresher (ch00.it04):** exponent rules give $2^a \cdot 2^b = 2^{a+b}$, and $\ln$ undoes $\exp$, so $\ln(e^x) = x$.

Two words used throughout:

- An **array** is a long list of numbers of the same type, stored side by side.
- **PyTorch** is a Python library for machine learning. Its array is called a **tensor**.

> [!question] Entry Prediction  
> Write down an answer to each before reading on.
>
> 1. What does `print(0.1 + 0.2 == 0.3)` show in Python?
> 2. How many bytes do a million numbers take in PyTorch's default number type?
> 3. PyTorch computes $e^{100}$ in that type. Do you get the number, an error, or something else?

> [!check]- Answer & Why
>
> 1. `False`. The computer stores nearby values, not exactly 0.1, 0.2, and 0.3.
> 2. 4,000,000 bytes. The default type, `float32`, uses 4 bytes per number.
> 3. Something else: `inf` ("infinity"), with **no error**. The true result is too large for the type.
>
> A wrong guess is useful here. Note which one surprised you and look for its cause below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Count the switches

One light switch has 2 settings: off or on. Two switches have 4 settings: off-off, off-on, on-off, on-on. Each extra switch **doubles** the count.

A **bit** is one such switch, written `0` or `1`. A **byte** is a group of 8 bits.

| Bits | Different patterns |
| --- | --- |
| 1 | $2^1 = 2$ |
| 2 | $2^2 = 4$ |
| 3 | $2^3 = 8$ |
| 8 (one byte) | $2^8 = 256$ |
| 32 (four bytes) | $2^{32} = 4{,}294{,}967{,}296$ |

**Rule:** $n$ bits give $2^n$ patterns. A number type with a fixed number of bits can name only a **finite** set of values.

#### Worked Example A: size a million-number array

A **data type** (`dtype` in PyTorch) says how to read a group of bits as a number.

| Type | What it holds | Bits | Bytes |
| --- | --- | --- | --- |
| `float64` | numbers with fractional parts | 64 | 8 |
| `float32` | numbers with fractional parts | 32 | 4 |
| `float16`, `bfloat16` | numbers with fractional parts | 16 | 2 |
| `int64` | whole numbers only | 64 | 8 |

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Find bytes per number | $32 \div 8 = 4$ | A byte is 8 bits |
| 2. Multiply by the count | $1{,}000{,}000 \times 4 = 4{,}000{,}000$ bytes | Every element takes the same space |
| 3. Change units | $4{,}000{,}000 \div 1{,}000{,}000 = 4$ MB | Here 1 MB means a million bytes |

Some tools report **MiB** ($2^{20} = 1{,}048{,}576$ bytes) instead, so the same array shows as about 3.81 MiB.

```python
import torch

x = torch.zeros(1_000_000)        # a million zeros
assert x.dtype == torch.float32   # the default type
assert x.element_size() == 4      # bytes per element
assert x.numel() == 1_000_000     # number of elements
assert x.numel() * x.element_size() == 4_000_000
```

> [!question] Faded Example A  
> An array holds 2,500,000 numbers in `float16`. Fill the blanks.  
> Bytes per number = $16 \div \square = \square$. Total = $2{,}500{,}000 \times \square = \square$ bytes $= \square$ MB.

> [!check]- Answer & Why  
> $16 \div 8 = 2$ bytes. Total $= 2{,}500{,}000 \times 2 = 5{,}000{,}000$ bytes $= 5$ MB.
>
> Why: memory depends only on the **count** and the **type**. An array of zeros costs as much as an array of long decimals.

#### Step 2: Scientific notation on a budget

Suppose you may keep only **3 digits**, plus a power of ten saying where the decimal point goes.

| True value | What you can write | Exact? |
| --- | --- | --- |
| 6500 | $6.50 \times 10^3$ | yes |
| 0.00042 | $4.20 \times 10^{-4}$ | yes |
| $1/3$ | $3.33 \times 10^{-1}$ | no |
| 1001 | $1.00 \times 10^3$ | no, the final 1 is lost |

This is the idea of **floating point**: the point "floats" to wherever the number needs it.

- The **mantissa** is the digits you keep (`6.50`). It controls **precision**, meaning how finely you can tell numbers apart.
- The **exponent** is the power (`3`). It controls **range**, meaning how large or small you can go.
- **Rounding** is replacing a value with a nearby one that fits.

Computers do this in **binary** (base 2). After the binary point, the places are worth $\tfrac12, \tfrac14, \tfrac18, \dots$ So binary $1.01$ means $1 + \tfrac14 = 1.25$.

Now build a toy format: $1.\text{mm} \times 2^e$, with only **2 mantissa bits**.

| Exponent $e$ | `1.00` | `1.01` | `1.10` | `1.11` | Gap between neighbors |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1.25 | 1.5 | 1.75 | 0.25 |
| 1 | 2 | 2.5 | 3 | 3.5 | 0.5 |
| 2 | 4 | 5 | 6 | 7 | 1 |
| 3 | 8 | 10 | 12 | 14 | 2 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img">  
<title>Spacing of storable values in the toy format (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="170" rx="8" fill="`#ffffff`" />  
<text x="320" y="24" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">Storable values from 1 to 8 (svg_diagram)</text>  
<line x1="40" y1="80" x2="600" y2="80" stroke="`#333333`" stroke-width="2" />  
<g stroke="`#1f5fbf`" stroke-width="3">  
<path d="M40 66V94 M60 70V90 M80 70V90 M100 70V90 M120 66V94 M160 70V90 M200 70V90 M240 70V90 M280 66V94 M360 70V90 M440 70V90 M520 70V90 M600 66V94" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="40" y="56">1</text>  
<text x="120" y="56">2</text>  
<text x="280" y="56">4</text>  
<text x="600" y="56">8</text>  
</g>  
<path d="M42 108V116H118V108 M122 108V116H278V108 M282 108V116H598V108" fill="none" stroke="`#555555`" stroke-width="1.5" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="80" y="136">gap 0.25</text>  
<text x="200" y="136">gap 0.5</text>  
<text x="440" y="136">gap 1</text>  
<text x="320" y="160">Each time the size doubles, the gap doubles too</text>  
</g>  
</svg>

**Invariant:** with $m$ mantissa bits, numbers from $2^e$ up to $2^{e+1}$ are spaced $2^{e-m}$ apart. Floating point is **dense near zero and sparse far from it**.

#### Step 3: The real `float32`

| Field | sign $s$ | exponent $E$ | mantissa $f$ |
| --- | --- | --- | --- |
| Bits | 1 | 8 | 23 |

For ordinary numbers:

$$
\text{value} = (-1)^s \times 1.f \times 2^{E - 127}
$$

- $s = 0$ means positive and $s = 1$ means negative.
- The `1.` before $f$ is **not stored**. It is assumed, which gives 24 bits of precision from 23 stored bits.
- Subtracting 127 lets the stored, non-negative $E$ describe negative exponents too.
- $E = 0$ and $E = 255$ are reserved for special cases: zero, extremely tiny values, infinity, and "not a number".

#### Worked Example B: store 6.5

| Step | Result | Why |
| --- | --- | --- |
| 1. Write in binary | $6.5 = 4 + 2 + \tfrac12 = 110.1$ | Hardware works in base 2 |
| 2. Move the point | $1.101 \times 2^2$ | The format needs exactly one `1` before the point |
| 3. Sign | $s = 0$ | 6.5 is positive |
| 4. Exponent field | $E = 2 + 127 = 129 =$ `10000001` | Add the 127 that reading will subtract |
| 5. Mantissa field | `101` followed by twenty `0`s | Drop the assumed `1.` and pad to 23 bits |

```python
import struct   # standard library tool for viewing raw bytes

raw = struct.pack(">f", 6.5)    # 6.5 as float32, sign bit first
bits = format(int.from_bytes(raw, "big"), "032b")
assert bits == "0" + "10000001" + "101" + "0" * 20
```

> [!question] Faded Example B  
> Store $-0.375$. You are given $0.375 = \tfrac14 + \tfrac18 = 0.011$ in binary.  
> Moved form: $1.\square \times 2^{\square}$. Sign $s = \square$. Field $E = \square + 127 = \square$. Mantissa begins with $\square$.

> [!check]- Answer & Why  
> $1.1 \times 2^{-2}$, $s = 1$, $E = -2 + 127 = 125$ (`01111101`), mantissa `1` followed by twenty-two `0`s.
>
> Why: the point moves **right** two places to get one leading `1`, so the exponent is $-2$ to compensate. The sign lives in its own bit and does not change the other fields. This value is stored exactly because it is a sum of powers of two.

#### The same design, different budgets

| Type | sign / exponent / mantissa bits | Largest finite value (about) | Every integer exact up to |
| --- | --- | --- | --- |
| `float64` | 1 / 11 / 52 | $1.8 \times 10^{308}$ | $2^{53}$ |
| `float32` | 1 / 8 / 23 | $3.4 \times 10^{38}$ | $2^{24}$ |
| `float16` | 1 / 5 / 10 | 65,504 | $2^{11}$ |
| `bfloat16` | 1 / 8 / 7 | $3.39 \times 10^{38}$ | $2^{8}$ |

Exponent bits buy **range**. Mantissa bits buy **precision**. `float16` and `bfloat16` are the same size but split the budget differently. Python's own `float` is `float64`, while PyTorch defaults to `float32`.

---

### First-Principles Mechanism & Misconceptions

#### Why rounding happens

A basic operation such as $+$ or $\times$ behaves like this:

1. Take the stored inputs.
2. Find the true mathematical result of those inputs.
3. Store the **nearest representable value**. If it is exactly halfway between two, pick the one whose last mantissa bit is `0` (called **ties to even**).

For 0.1, the problem begins before any addition. To get binary digits, double repeatedly and record the whole-number part each time:

| Start | Doubled | Digit | Carry forward |
| --- | --- | --- | --- |
| 0.1 | 0.2 | 0 | 0.2 |
| 0.2 | 0.4 | 0 | 0.4 |
| 0.4 | 0.8 | 0 | 0.8 |
| 0.8 | 1.6 | 1 | 0.6 |
| 0.6 | 1.2 | 1 | 0.2 (seen before) |

The digits repeat forever: $0.1 = 0.000110011001100\ldots$ in binary. It is like $1/3 = 0.333\ldots$ in decimal. A fraction in lowest terms ends in binary only if its denominator is a power of 2, and $10 = 2 \times 5$ is not.

#### Misconception 1: "Computers store decimal numbers exactly"

> [!question] Predict  
> `print(0.1)` shows `0.1`. Does that prove the stored value is exactly one tenth?

> [!check]- Answer & Why  
> No. `print` shows a **short** decimal that is enough to identify the stored value. It does not show every digit of that value.

**Refute.** Ask Python for the exact stored values:

```python
from decimal import Decimal   # displays a float's exact stored value

print(Decimal(0.1))  # 0.1000000000000000055511151231257827021181583404541015625
print(Decimal(0.3))  # 0.299999999999999988897769753748434595763683319091796875
print(0.1 + 0.2)     # 0.30000000000000004
```

Here is the full cause. Both 0.1 and 0.2 are stored slightly **high**. Their exact total falls halfway between two storable values, and ties-to-even picks the **upper** one. But 0.3 by itself was stored as the **lower** one. The two results are one gap apart ($2^{-54}$).

**Repair.** Compare computed floats with a tolerance, meaning an allowed small difference:

```python
import math

assert 0.1 + 0.2 != 0.3
assert math.isclose(0.1 + 0.2, 0.3)
```

**Boundary:** by default, `math.isclose` judges the difference relative to the size of the numbers. When one side is `0.0`, also pass an absolute tolerance, such as `abs_tol=1e-12`. Pick it to suit your problem.

#### The integer boundary: $2^{24}$

In `float32` ($m = 23$), the gap rule $2^{e-23}$ gives:

| Range | Gap | Can every integer be stored? |
| --- | --- | --- |
| $2^{23}$ to $2^{24}$ | 1 | yes |
| $2^{24}$ to $2^{25}$ | 2 | no, only even integers |
| $2^{25}$ to $2^{26}$ | 4 | no, only multiples of 4 |

So `float32` stores **every** integer exactly only up to $2^{24} = 16{,}777{,}216$. This can freeze a loop with an accumulator:

```python
import torch

total = torch.tensor(16_777_216.0)      # 2**24 as float32
for _ in range(10):
    total = total + 1.0                 # halfway case, rounds back down
assert total.item() == 16_777_216.0     # ten additions, no movement

once = torch.tensor(16_777_216.0) + 10.0
assert once.item() == 16_777_226.0      # one larger step does move
```

`.item()` turns a one-number tensor into an ordinary Python number.

#### Overflow and underflow

- **Overflow:** a result's size is beyond the largest finite value. Floating-point tensor math typically stores `inf` or `-inf`.
- **Underflow:** a nonzero result is too close to zero. It loses precision and may become `0`.

Logarithms tell you where `exp` overflows. $e^x$ fits only if $x \le \ln(\text{largest value})$:

| Type | $e^x$ overflows when $x$ is above about |
| --- | --- |
| `float16` | 11.09 |
| `float32` | 88.72 |
| `float64` | 709.78 |

Underflow has a soft edge. Below about $1.2 \times 10^{-38}$, `float32` keeps some even smaller values with reduced precision (called **subnormal** numbers), down to about $1.4 \times 10^{-45}$. The gap rule above does not cover this zone, and some hardware settings turn these values straight into 0.

#### Misconception 2: "Overflow inside a tensor operation always raises an error"

> [!question] Predict  
> What happens on each line?
>
> 
>
```python
y = torch.exp(torch.tensor(100.0))
z = y / y
```

> [!check]- Answer & Why  
> `y` is `inf` and `z` is `nan` ("not a number"). Neither line raises an error. The arithmetic follows a standard that defines special values, so the program keeps running. And $\infty / \infty$ has no meaningful single answer.

**Refute.**

```python
y = torch.exp(torch.tensor(100.0))
assert torch.isinf(y)
assert torch.isnan(y / y)
assert torch.exp(torch.tensor(-200.0)).item() == 0.0   # silent underflow
```

```mermaid
flowchart LR
    A["x = 100 in float32"] --> B["true exp is about 2.7e43"]
    B --> C["above the 3.4e38 ceiling"]
    C --> D["stored as inf, no error"]
    D --> E["inf divided by inf"]
    E --> F["nan, no error"]
    F --> G["later arithmetic using it gives nan"]
```

**Repair.** Do two things.

First, **check** where it matters. `.all()` asks whether every element passed:

```python
def check_finite(t):
    assert torch.isfinite(t).all(), "found inf or nan"
```

Second, **rearrange the math** so the huge number is never created.

> [!question] Faded Example C  
> Computing $\dfrac{e^{100}}{e^{100} + e^{99}}$ directly in `float32` gives `nan`. Factor out $e^{100}$:
>
> $$
> \frac{e^{100}}{e^{100}\,(1 + e^{\square})} = \frac{1}{1 + e^{\square}} \approx \square
> $$

> [!check]- Answer & Why  
> Both blanks in the exponent are $-1$, and the value is about $0.731$.
>
> Why: $e^{99} = e^{100} \cdot e^{-1}$. The shared factor cancels **on paper**, before the computer ever has to store it. The answer was always an ordinary-sized number. Only the route to it overflowed.

---

### Contrasting Cases

#### Exact, inexact, and lucky

| Computation | Result | What is different |
| --- | --- | --- |
| `0.5 + 0.25 == 0.75` | `True` | **Non-example of rounding:** every value is a short sum of powers of two |
| `0.1 + 0.2 == 0.3` in `float64` | `False` | Rounded values land one gap apart |
| Same test in `float32` | `True` | Rounded values happen to land on the same pattern, which is not exactness |
| $2^{24} + 1$ in `float32` | $2^{24}$ | The true result falls between storable values |
| $2^{24} + 2$ in `float32` | $2^{24} + 2$ | The true result is storable |

#### Order can change the answer

```python
assert (0.1 + 0.2) + 0.3 == 0.6000000000000001
assert 0.1 + (0.2 + 0.3) == 0.6
```

Each addition rounds separately, so regrouping can change the final bits. This is one reason two correct programs, or two machines adding in different orders, can give slightly different results.

#### Same problem, different behavior

| Operation | What you see |
| --- | --- |
| `math.exp(1000)` (plain Python) | raises `OverflowError` |
| `1e308 * 10` (plain Python) | `inf`, no error |
| `torch.exp(torch.tensor(89.0))` | `inf`, no error |
| Same with `dtype=torch.float64` | about $4.49 \times 10^{38}$, which fits |

Whether you get an error depends on the **operation and library**. Whether it overflows depends on the **type's range**.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> In a floating-point number, what do the exponent and the mantissa each control? Why do the gaps grow as numbers grow?

> [!check]- Answer & Why  
> The exponent controls range (scale). The mantissa controls precision. The mantissa offers the same **number of steps** between $2^e$ and $2^{e+1}$ for every $e$. That interval doubles in width each time $e$ rises by 1, so each step doubles too.

> [!question] 2. Discrimination  
> Which of these does `float32` store exactly: 0.75, 0.2, 1,000,000, 16,777,217, $2^{30}$?

> [!check]- Answer & Why  
> Exact: **0.75** (equals $\tfrac12 + \tfrac14$), **1,000,000** (an integer below $2^{24}$), and **$2^{30}$** (mantissa `1.000…`, exponent 30).
>
> Not exact: **0.2** (repeats forever in binary) and **16,777,217** (falls between neighbors spaced 2 apart).
>
> The trap is $2^{30}$. The boundary says *every* integer is exact up to $2^{24}$. It does not say *no* integer is exact above it.

> [!question] 3. Write the code  
> Write `ratio(a, b)` that returns $e^a / (e^a + e^b)$. It must work for the inputs `(1000, 999)`, `(999, 1000)`, and `(0, 1000)`. Add assert-based tests.

> [!check]- Answer & Why
>
> 
>
```python
import math

def ratio(a, b):
    if a >= b:
        return 1 / (1 + math.exp(b - a))   # exponent is never positive
    t = math.exp(a - b)                    # exponent is negative
    return t / (1 + t)

assert math.isclose(ratio(1000, 999), 0.7310585786300049)
assert math.isclose(ratio(999, 1000), 0.2689414213699951)
assert ratio(0, 1000) == 0.0
```
>
> Why: factoring out the **larger** exponential means `exp` only ever receives zero or a negative number, so it cannot overflow. It can underflow to 0, which is acceptable here because the true value of the last case is far smaller than `float64` can hold. A single formula using `exp(b - a)` would raise `OverflowError` on `(0, 1000)`.

> [!question] 4. Novel transfer  
> A model is a program whose behavior is set by stored numbers. One model has 7 billion of them. How much memory do the numbers need in `float32`, and in `bfloat16`? Which could fit on a graphics card with 16 GB of memory (1 GB = a billion bytes)? What do you give up?

> [!check]- Answer & Why  
> `float32`: $7 \times 10^9 \times 4 = 28$ GB, which does not fit. `bfloat16`: $7 \times 10^9 \times 2 = 14$ GB, which fits the numbers with 2 GB to spare. Actually running the model needs extra working memory, so that margin may not be enough.
>
> You give up **precision**: 7 stored mantissa bits instead of 23. The range stays about the same because both have 8 exponent bits.

> [!question] 5. Spiral link: logarithms  
> A loop multiplies `0.001` into a running product 200 times using Python floats. What is printed? Which rule from ch00.it04 lets you keep the information, and what value do you get?

> [!check]- Answer & Why  
> It prints `0.0`. The true value $10^{-600}$ is far below what `float64` can hold, so it underflows silently.
>
> Use "log turns products into sums": add $\ln(0.001)$ 200 times, giving $200 \times \ln(0.001) \approx -1381.55$. That is an ordinary-sized number. Do not apply `exp` to it at the end, because that would underflow again.

---

### Retention Anchors

**Primitives**

- Bit: one 0 or 1. Byte: 8 bits. $n$ bits give $2^n$ patterns.
- Array memory = element count × bytes per element.
- Floating point = sign, exponent (range), mantissa (precision).
- Gap for ordinary numbers from $2^e$ to $2^{e+1}$ is $2^{e-m}$, with $m$ stored mantissa bits.

**Causal edges**

- Finite bits → finite set of values → rounding.
- Larger size → larger gap → `float32` starts skipping integers past $2^{24}$.
- Result beyond the range → `inf`. Result too near zero → possibly `0`.
- `inf / inf` or `inf - inf` → `nan`.
- Factoring or logarithms → huge and tiny intermediate values can be avoided.

**Refuted misconceptions**

- ~~Computers store decimal numbers exactly.~~ Most decimals are stored as nearby binary values.
- ~~Overflow in a tensor operation always raises an error.~~ It usually gives `inf` silently, so check with `torch.isfinite`.

**Next (ch00.it07):** organizing many stored numbers into structured shapes and multiplying them together.
