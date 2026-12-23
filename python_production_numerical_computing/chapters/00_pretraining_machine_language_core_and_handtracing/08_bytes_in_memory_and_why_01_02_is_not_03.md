## Bytes in Memory and Why 0.1 + 0.2 Is Not 0.3

### Advance Organizer

| Layer of the domain map | What you know or will learn |
| --- | --- |
| Language core (known) | Objects have a type and a value, names are bound to objects, `assert` checks an expectation |
| **Machine (this unit)** | **A number occupies storage, and the storage format limits which values it can hold** |
| Numeric libraries (later) | Millions of fixed-size numbers processed in bulk |

**Problem solved:** code can run without crashing and still give a wrong number, or reject a right one. This unit teaches you to predict two causes: a value too big for its storage, and a fraction that cannot be stored exactly.

**Prerequisite refresher (ch00.it07):** `import math` makes a standard-library module's tools available as `math.name`, and a third-party library must first be installed into your virtual environment with `python -m pip install`.

**Setup:** run `python -m pip install numpy`. NumPy is a third-party library for numeric computing. `import numpy as np` imports it under the shorter name `np`. Array shapes, indexing and broadcasting come in later units; here you use single NumPy numbers only.

> [!question] Entry Prediction  
> Commit to both answers on paper before reading on.
>
> 1. What does `print(0.1 + 0.2 == 0.3)` show?
> 2. A storage cell holds whole numbers from -128 to 127. It contains 100, and the computer adds 100. What ends up in the cell?

> [!check]- Answer & Why
>
> 1. `False`. None of 0.1, 0.2 or 0.3 is stored exactly, and the tiny errors do not cancel.
> 2. `-56`, in NumPy's 8-bit integer type. 200 does not fit, so the value wraps around to the low end of the range.

---

### Intuition to Formalism (Concreteness Fading)

#### Concept 1: Memory as numbered byte slots

**Concrete.** Picture a long wall of numbered lockers. Each locker holds 8 switches, and each switch is off (0) or on (1).

- A **bit** is one switch.
- A **byte** is 8 bits, one locker.
- An **address** is the locker's number.
- **Memory** is the whole wall.

**Representational.** The addresses below are illustrative.

| Address | 1000 | 1001 | 1002 | 1003 |
| --- | --- | --- | --- | --- |
| Bits | `11001000` | `00000000` | `00000101` | `11111111` |

**Counting patterns.** The notation `2 ** 8` means 2 multiplied by itself 8 times.

| Bits | Patterns |
| --- | --- |
| 1 | 2 (`0`, `1`) |
| 2 | 4 (`00`, `01`, `10`, `11`) |
| 3 | 8 |
| 8 | `2 ** 8` = 256 |
| 64 | `2 ** 64` = 18,446,744,073,709,551,616 |

Each added bit doubles the count, because every old pattern can be followed by either 0 or 1.

**Abstract invariant:** $N$ bits can distinguish exactly $2^N$ values. A fixed number of bytes means a fixed, finite menu of values.

#### The same bits, two meanings

A **type** decides what a pattern means. An **unsigned** integer has no negative values. A **signed** integer allows negative values. In an unsigned byte, each bit position is worth a fixed amount. In a signed byte, the leftmost position is worth *minus* 128.

| Bit pattern `11001000` | Position values used | Value |
| --- | --- | --- |
| Unsigned 8-bit (`uint8`) | 128 + 64 + 8 | 200 |
| Signed 8-bit (`int8`) | -128 + 64 + 8 | -56 |

So `uint8` covers 0 to 255, and `int8` covers -128 to 127. Both ranges contain 256 values.

#### Concept 2: Fixed-width range and overflow

**Fixed-width** means the number of bits never changes. **Overflow** means a result falls outside the range those bits can hold. For NumPy integer arithmetic, the result **wraps around**, like a car's distance counter rolling from 999999 to 000000.

```mermaid
flowchart LR
    A["125"] -->|"+1"| B["126"]
    B -->|"+1"| C["127 (int8 maximum)"]
    C -->|"+1 wraps"| D["-128 (int8 minimum)"]
    D -->|"+1"| E["-127"]
    E -->|"+1, continues upward"| A
```

**Worked example: `int8`, 100 + 100**

| Step | Work | Why |
| --- | --- | --- |
| 1. True result | 100 + 100 = 200 | Do ordinary arithmetic first |
| 2. Check range | 200 > 127 | It does not fit |
| 3. Wrap | 200 - 256 = -56 | One full trip around the circle is 256 |
| 4. Check range again | -128 ≤ -56 ≤ 127 | Done |

```python
import numpy as np

small = np.int8(100)
result = small + small
print(result)        # -56
print(type(result))  # <class 'numpy.int8'>
```

NumPy also prints `RuntimeWarning: overflow encountered in scalar add` (a **scalar** is a single number). A warning does not stop the program.

**Rule.** If the true result is too high, subtract 256 until it fits. If too low, add 256 until it fits. As one expression:

| Type | Stored value for true result `n` |
| --- | --- |
| `uint8` | `n % 256` |
| `int8` | `(n + 128) % 256 - 128` |

The `int8` expression shifts the range up to start at 0, wraps, then shifts it back.

> [!question] Faded Example  
> `np.int8(-120) - np.int8(20)`
>
> 1. True result: -140
> 2. Range check: below -128
> 3. Wrap: -140 ___ 256 = ___

> [!check]- Answer & Why  
> -140 **+** 256 = **116**. The result fell off the low end, so you move one full circle upward. Check with the expression: `(-140 + 128) % 256 - 128` = `244 - 128` = 116. In Python, `%` with a positive right side never gives a negative result, so `-12 % 256` is 244.

#### Concept 3: Floating-point approximation

A Python `float` is a number with a fractional part, stored in 8 bytes (64 bits) using the **IEEE 754 binary64** standard. It works like scientific notation in base 2: a sign, a scale, and a limited run of significant binary digits.

**Concrete.** In decimal, 1/3 is 0.333… and never ends. In binary, 1/10 never ends, because the available pieces are halves, quarters, eighths and so on. Build 0.1 by adding a piece only if the total stays at or below 0.1:

| Piece | Running total |
| --- | --- |
| 1/16 | 0.0625 |
| 1/32 | 0.09375 |
| 1/256 | 0.09765625 |
| 1/512 | 0.099609375 |
| 1/4096 | 0.099853515625 |
| 1/8192 | 0.0999755859375 |

The total keeps approaching 0.1 but no finite list of pieces reaches it. The computer must stop and round.

**Representational.** `Decimal`, from the standard library, can display the exact value a float holds:

```python
from decimal import Decimal

print(Decimal(0.1))        # 0.1000000000000000055511151231257827021181583404541015625
print(Decimal(0.2))        # 0.200000000000000011102230246251565404236316680908203125
print(Decimal(0.1 + 0.2))  # 0.3000000000000000444089209850062616169452667236328125
print(Decimal(0.3))        # 0.299999999999999988897769753748434595763683319091796875
```

The last two lines differ, so `==` correctly reports that the stored values differ.

**Abstract invariant:** a float is usually the *nearest available* value to what you wrote. Compare computed floats by closeness.

```python
import math

print(0.1 + 0.2 == 0.3)              # False
print(math.isclose(0.1 + 0.2, 0.3))  # True
```

---

### First-Principles Mechanism & Misconceptions

#### How `math.isclose` decides

$$
|a-b| \le \max\big(\text{rel\_tol}\times\max(|a|,|b|),\ \text{abs\_tol}\big)
$$

`abs(x)` (written $|x|$) is the distance of `x` from zero. A **tolerance** is how much difference you accept.

| Setting | Meaning | Default |
| --- | --- | --- |
| `rel_tol` | Allowed gap as a fraction of the larger size | `1e-09` |
| `abs_tol` | Allowed gap as a fixed amount | `0.0` |

`1e-09` means 1 divided by 1,000,000,000. You change a setting by naming the parameter in the call: `math.isclose(a, b, abs_tol=1e-9)`.

**Worked example:** `a` = 0.30000000000000004, `b` = 0.3

1. The gap is about `5.6e-17`.
2. The allowed gap is `1e-09` times about 0.3, which is about `3e-10`.
3. The gap is smaller, so the result is `True`.

> [!question] Faded Example  
> What do these two calls return, and why?
>
> 
>
```python
d = 0.1 + 0.2 - 0.3   # about 5.6e-17
print(math.isclose(d, 0.0))
print(math.isclose(d, 0.0, abs_tol=1e-9))
```

> [!check]- Answer & Why  
> `False`, then `True`. Near zero, the relative allowance is a tiny fraction of a tiny number: here `1e-09` times `5.6e-17`, far smaller than the gap itself. `abs_tol` supplies a fixed allowance. Set it whenever a target can be zero, and choose its size from what counts as negligible in your problem.

#### Misconception 1: "Computers store 0.1 exactly"

**Predict:** `print(0.1)` shows `0.1`. Does that prove the stored value is exactly 0.1?

**Refute:** No. `Decimal(0.1)` shows extra digits. `print` shows the shortest decimal text that leads back to the same stored float.

**Repair:** treat printed floats as short labels for stored approximations. Errors can accumulate:

```python
total = 0.0
for step in range(10):
    total = total + 0.1
    print(step, total)
```

| `step` | `total` printed |
| --- | --- |
| 0 | 0.1 |
| 1 | 0.2 |
| 2 | 0.30000000000000004 |
| 6 | 0.7 |
| 7 | 0.7999999999999999 |
| 9 | 0.9999999999999999 |

At the end, `total == 1.0` is `False` and `math.isclose(total, 1.0)` is `True`.

#### Misconception 2: "No number in a Python program can ever overflow"

**Predict:** which of these can fail or go wrong: a Python `int`, a Python `float`, a NumPy `int8`?

**Refute:**

| Code | Outcome |
| --- | --- |
| `2 ** 100` | Exact. Python's `int` takes more bytes as needed |
| `10.0 ** 400` | `OverflowError`: result out of range |
| `1e308 * 10` | `inf` (infinity), with no error |
| `np.int8(127) + np.int8(1)` | `-128`, with a warning |
| `np.int8(200)` | `OverflowError` on NumPy 2: the input does not fit |

**Repair:** only Python's `int` grows, limited by available memory. Floats and NumPy integers are fixed-width. A warning may be shown only once for a given line, and NumPy's bulk operations on integers (a later chapter) can wrap with no warning at all. Check ranges yourself.

#### Boundary conditions

| Model | Applies | Breaks or needs care |
| --- | --- | --- |
| Wrap-around | Fixed-width **integer** arithmetic in NumPy | Python `int` grows; floats go to `inf` or raise instead |
| `math.isclose` | Computed floats with a justified tolerance | Counts and IDs should use `==` |
| Floats are approximate | Most decimal fractions | 0.5, 0.25 and 0.75 are exact |
| Floats hold whole numbers exactly | Up to `2 ** 53` in size | Beyond it, gaps appear: `1e16 + 1 == 1e16` is `True` |
| Money | Store whole cents as `int` | A tolerance can hide a real one-cent error in large totals |
| Byte slots | Size of the raw number | A Python object uses extra bytes for bookkeeping such as its type |

---

### Contrasting Cases

| Case | Code | Result | Deciding feature |
| --- | --- | --- | --- |
| Example: unsigned high end | `np.uint8(200) + np.uint8(100)` | 44 | 300 - 256 |
| Example: unsigned low end | `np.uint8(0) - np.uint8(1)` | 255 | -1 + 256 |
| **Non-example** of wrapping | `200 + 100` | 300 | Python `int` is not limited to 8 bits |
| Example: rounding error | `0.1 * 3 == 0.3` | `False` | 0.1 is approximate |
| **Non-example** of rounding error | `0.5 + 0.25 == 0.75` | `True` | All three are exact binary fractions |
| Tolerance is not a repair for wrong values | `math.isclose(100.0, 100.5)` | `False` | The gap 0.5 far exceeds about `1e-07` |

---

### Exit Check (Unassisted Production)

Close the notes above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> How many values can 8 bits represent, and why? Give the ranges of `uint8` and `int8`. Why can 0.1 not be stored exactly in a float?

> [!check]- Answer & Why  
> 256, because each of 8 bits has 2 states and each added bit doubles the number of patterns. `uint8` is 0 to 255; `int8` is -128 to 127. A float has finitely many binary digits, while 1/10 needs an endless binary expansion, so it is rounded.

> [!question] 2. Discrimination  
> Label each as *exact*, *wraps*, *raises*, or *approximate*:  
> a) `127 + 1`  
> b) `np.int8(127) + np.int8(1)`  
> c) `10.0 ** 400`  
> d) `0.1 + 0.2`

> [!check]- Answer & Why  
> a) Exact: Python `int`. b) Wraps to -128: fixed-width integer. c) Raises `OverflowError`: beyond the float range. d) Approximate: binary rounding. The number's **type** decides the behavior, so identify the type first.

> [!question] 3. Novel transfer (paper only)  
> A sensor counter uses 16 bits.  
> a) Unsigned, it reads 65,000 and counts 1,000 more. What is stored?  
> b) Signed, it reads 30,000 and counts 5,000 more. What is stored?

> [!check]- Answer & Why  
> There are `2 ** 16` = 65,536 patterns.  
> a) 66,000 - 65,536 = **464**.  
> b) The range is -32,768 to 32,767. The true result 35,000 is too high, so 35,000 - 65,536 = **-30,536**.  
> The 8-bit rule carries over; only the size of the circle changes.

> [!question] 4. Spiral link: traceback and hypothesis (ch00.it06)
>
> 
>
```plaintext
Traceback (most recent call last):
  File "spiral.py", line 4, in <module>
    assert total == 0.3
           ^^^^^^^^^^^^
AssertionError
```
>
> `total` was built by adding 0.1 three times, starting from 0.0. Reading from the bottom up, state what failed, give a hypothesis, name one line that tests it, and write the fix.

> [!check]- Answer & Why
>
> - **What failed:** `AssertionError` at line 4; the expectation `total == 0.3` was false.
> - **Hypothesis:** rounding made `total` very close to, but different from, 0.3.
> - **Test:** `print(total)` shows `0.30000000000000004`.
> - **Fix:** `assert math.isclose(total, 0.3)`, with `import math` at the top.
>
> The fix follows from the evidence. If `total` had printed `0.2`, the bug would be in the loop, and loosening the comparison would be wrong.

> [!question] 5. Write a runnable module from a blank file  
> Create `byte_tools.py` containing:
>
> - `wrap_uint8(n)` returning what an unsigned byte would store
> - `wrap_int8(n)` returning what a signed byte would store
> - `same_amount(a, b)` returning whether two floats are close, including when both are near zero
> - at least one `assert` at each range edge, and at least one near-zero `assert`
>
> Use no NumPy. Run it with `python byte_tools.py`.

> [!check]- Answer & Why
>
> 
>
```python
import math


def wrap_uint8(n):
    return n % 256


def wrap_int8(n):
    return (n + 128) % 256 - 128


def same_amount(a, b):
    return math.isclose(a, b, rel_tol=1e-9, abs_tol=1e-9)


assert wrap_uint8(255) == 255
assert wrap_uint8(256) == 0
assert wrap_uint8(-1) == 255
assert wrap_int8(127) == 127
assert wrap_int8(128) == -128
assert wrap_int8(-129) == 127
assert same_amount(0.1 + 0.2, 0.3)
assert same_amount(0.1 + 0.2 - 0.3, 0.0)
assert not same_amount(0.3, 0.31)
print("all checks passed")
```
>
> `return` hands the value to the caller, so `assert` can inspect it. The range edges are where wrap mistakes show up. `abs_tol` handles the near-zero case; the value `1e-9` is a choice suited to these small examples, not a universal constant.

**Gate:** move on when you can do items 3 and 5 without looking anything up. If item 5 fails, read the traceback, fix it, then rewrite the file from blank later.

---

### Retention Anchors

**Primitives**

- 1 byte = 8 bits = 256 patterns; $N$ bits give $2^N$.
- `uint8`: 0 to 255. `int8`: -128 to 127.
- The type decides what a bit pattern means.
- Python `float` = 64-bit binary approximation.

**Causal edges**

- Finite bits → finite range → overflow.
- Finite binary digits → rounding → `==` can fail on computed floats.
- Fixed-width integer overflow → wrap by $2^N$.
- Target near zero → relative tolerance is too small → set `abs_tol`.

**Refuted**

- "0.1 is stored exactly." It is rounded; printing hides the extra digits.
- "Python numbers never overflow." Only Python's `int` grows. Floats and NumPy integers have limits.

**Next:** ch00.it09, Grids on Paper: shape, indices and row-major order, which explains how a grid of numbers is laid out in a single line of slots.
