## Why Loops Are Slow: Universal Functions

### Advance Organizer

You can already create and index NumPy arrays. This unit is about **computing** with them: replacing "visit each element in Python" with "describe the whole operation once". The next unit builds on this by combining many values into fewer.

Here are four terms you need first.

| Term | Plain meaning |
| --- | --- |
| **Interpreter** | The program (`python`) that reads your instructions and carries them out as it goes |
| **Compiled code** | Code translated into processor instructions *before* you run it |
| **Overhead** | Time spent organizing the work rather than doing it |
| **Element-wise** | Done separately to each position: result `[i]` comes from input `[i]` |

> [!question] Entry Prediction  
> You convert Celsius to Fahrenheit (`c * 9 / 5 + 32`) in two ways: a `for` loop over an array, and that one expression applied to the whole array.
>
> Write down your guesses:
>
> 1. For 1,000,000 values, how many times faster is the one-line version: 2×, 10×, or 100×?
> 2. For 1 value, which is faster?
> 3. Does the one-line version do fewer multiplications?

> [!check]- Answer & Why  
> In the run measured below: (1) about **100×**. (2) The **loop**, by about 3×. (3) **No.** Both multiply once per element.
>
> The speed difference comes from *who drives the repetition*, not from how much arithmetic there is. The one-line version also pays a small starting cost, which one element cannot repay.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what one loop step involves

```python
for i in range(c.shape[0]):
    out[i] = c[i] * 9 / 5 + 32
```

Suppose `c` holds `[0.0, 100.0]`. For **each** position the interpreter does roughly this:

| Step | Work | Arithmetic you asked for? |
| --- | --- | --- |
| 1 | Get the next `i` from `range` | No |
| 2 | Read `c[i]` and wrap the raw bytes in a new Python object | No |
| 3 | Check the object's type to decide what `*` means, then multiply | Partly |
| 4 | Create an object for that result | No |
| 5 | Check types again, divide, create another object | Partly |
| 6 | Check types again, add, create another object | Partly |
| 7 | Convert back to raw bytes and store in `out[i]` | No |

This repeated organizing cost is **per-element interpreter overhead**.

An array already promises that every element has the same `dtype`. So the type can be checked **once**, and compiled code can then run straight through the bytes.

#### Representational: two routes to the same answer

```mermaid
flowchart TB
    subgraph L["Python loop: interpreter drives all n steps"]
        L1["fetch i"] --> L2["box c[i] as an object"] --> L3["check types, compute"] --> L4["store out[i]"]
        L4 -->|"repeat n times"| L1
    end
    subgraph U["Array expression: interpreter starts each operation once"]
        U1["check dtype and shape once"] --> U2["create result array"] --> U3["compiled loop over n raw values"]
    end
```

#### The name for the right-hand route

A **universal function** (**ufunc**) is a NumPy function that applies one operation element-wise, with the loop running in compiled code. Ordinary operators on arrays call ufuncs for you.

| You write | NumPy calls |
| --- | --- |
| `a + b`, `a - b` | `np.add`, `np.subtract` |
| `a * b`, `a / b` | `np.multiply`, `np.divide` |
| `a ** b`, `a // b`, `a % b` | `np.power`, `np.floor_divide`, `np.remainder` |
| `a > b` | `np.greater` (gives a Boolean array) |
| no operator | `np.sqrt(a)`, `np.exp(a)`, `np.abs(a)` |

A single number such as `9` is applied to every element. So `c * 9 / 5 + 32` is **three ufunc calls**: multiply, divide, add.

For now, when combining two arrays, keep their shapes **identical**. NumPy has a wider rule, which comes later.

#### Measuring with `timeit`

One fast call is too brief to time reliably once. `timeit.repeat` runs it many times:

```python
times = timeit.repeat(lambda: func(c), number=1_000, repeat=5)
seconds_per_call = min(times) / 1_000
```

- `lambda: func(c)` is a zero-argument function that `timeit` can call again and again.
- `number=1_000` is the number of calls in one trial.
- `repeat=5` is the number of trials. You get back a list of 5 **total** times in seconds.
- `min` picks the smallest. Other programs on your computer can slow a trial down, so the fastest trial is the least disturbed.

#### Worked example: `bench.py`

```python
import timeit
from collections.abc import Callable

import numpy as np
from numpy.typing import NDArray

def to_fahrenheit_loop(c: NDArray[np.float64]) -> NDArray[np.float64]:
    out = np.zeros(c.shape)
    for i in range(c.shape[0]):
        out[i] = c[i] * 9 / 5 + 32
    return out

def to_fahrenheit_array(c: NDArray[np.float64]) -> NDArray[np.float64]:
    return c * 9 / 5 + 32

def best(
    func: Callable[[NDArray[np.float64]], NDArray[np.float64]],
    c: NDArray[np.float64],
    number: int,
) -> float:
    """Seconds per call: the fastest of 5 trials."""
    times = timeit.repeat(lambda: func(c), number=number, repeat=5)
    return min(times) / number

if __name__ == "__main__":
    test = np.array([0.0, 100.0, -40.0])
    for f in (to_fahrenheit_loop, to_fahrenheit_array):
        np.testing.assert_allclose(f(test), np.array([32.0, 212.0, -40.0]))

    sizes = [(1, 100_000), (10, 50_000), (100, 10_000),
             (1_000, 1_000), (100_000, 10), (1_000_000, 3)]
    for n, number in sizes:
        c = np.arange(n, dtype=np.float64)
        loop = best(to_fahrenheit_loop, c, number)
        array = best(to_fahrenheit_array, c, number)
        print(
            f"n={n:>9,}  loop={loop * 1e6:11.2f} us"
            f"  array={array * 1e6:8.2f} us  ratio={loop / array:6.1f}"
        )
```

Why each step is there:

1. **Check correctness first**, with answers worked out by hand. A fast wrong function is useless.
2. **Create `c` outside the timed `lambda`**, so you time the conversion and not the setup.
3. **Use fewer calls for bigger arrays**, so the experiment finishes quickly.
4. **Try several sizes**, because one size cannot show how the advantage changes.

`Callable[[X], Y]` means "a function that takes an `X` and returns a `Y`".

One run on a test machine (Python 3.12.3, NumPy 2.5.4; `us` means microseconds). Your numbers will differ.

| `n` | Loop (µs) | Array (µs) | Loop ÷ array |
| --- | --- | --- | --- |
| 1 | 0.46 | 1.57 | 0.3 |
| 10 | 1.94 | 1.61 | 1.2 |
| 100 | 17.0 | 1.62 | 10.5 |
| 1,000 | 172 | 2.53 | 68 |
| 100,000 | 16,619 | 89 | 186 |
| 1,000,000 | 166,950 | 1,723 | 97 |

#### Abstract: the cost model

$$
T_{\text{loop}}(n) \approx n \cdot p \qquad T_{\text{array}}(n) \approx s + n \cdot q
$$

- $p$ is the loop's cost per element (arithmetic **plus** interpreter overhead).
- $s$ is the one-time setup cost of the array operations.
- $q$ is the compiled cost per element, with $q$ much smaller than $p$.

For small $n$, $s$ dominates. For large $n$, the speed-up is roughly $p/q$, so it does not grow forever. In the table it even falls at the largest size; `[Inference]` processor memory effects are a likely contributor.

> [!question] Use the model  
> Take $s = 1500$ ns, $p = 170$ ns, $q = 1$ ns. Estimate the speed-up at $n = 50$.

> [!check]- Answer & Why  
> Loop: $50 \times 170 = 8500$ ns. Array: $1500 + 50 = 1550$ ns. Speed-up is about **5.5×**.
>
> At this size the setup cost is still almost all of the array time, so you get far less than $p/q = 170$.

#### Faded Example 1: fill one blank

```python
def squared_distance(
    x: NDArray[np.float64], centre: float
) -> NDArray[np.float64]:
    out = np.zeros(x.shape)
    for i in range(x.shape[0]):
        out[i] = (x[i] - centre) ** 2
    return out
```

> [!question] Rewrite the body as one line  
> `return ______`  
> Then give the result for `x = [1.0, 2.0, 6.0]`, `centre = 3.0`.

> [!check]- Answer & Why  
> `return (x - centre) ** 2`, giving `[4.0, 1.0, 9.0]`.
>
> Remove `[i]`, the loop, and the empty output array. The expression now names whole arrays, and each operator is a ufunc call that creates its own result.

#### Faded Example 2: an `if` inside the loop

The loop version copies `x` and sets every negative value to zero with `if out[i] < 0`.

> [!question] Fill the three blanks
>
> 
>
```python
def floor_at_zero(x: NDArray[np.float64]) -> NDArray[np.float64]:
    out = x.______()
    out[______] = ______
    return out
```

> [!check]- Answer & Why
>
> 
>
```python
out = x.copy()
out[out < 0] = 0.0
```
>
> `out < 0` is an element-wise comparison that builds a Boolean mask, and mask assignment changes only the `True` positions. `copy()` matters: with plain `out = x`, both names would refer to the same array and you would change the caller's data.
>
> Writing `if out < 0:` fails, because `if` needs one yes-or-no answer and the mask holds many.

#### Shape debugging

Element-wise work pairs positions, so predict shapes **before** running.

```python
g = np.arange(6, dtype=np.float64).reshape(2, 3)  # [[0,1,2],[3,4,5]]
a = g[0, :] * 10
b = g[:, 1] + 1
d = g[:, 1:] * g[:, 1:]
e = g.T + 1
f = a + b
```

> [!question] Predict  
> Give the shapes of `a`, `b`, `d`, and `e`. What happens at `f`, and why?

> [!check]- Answer & Why
>
> - `a` is `(3,)`: the integer `0` drops the row axis.
> - `b` is `(2,)`: one column has one value per row.
> - `d` is `(2, 2)`: the slice keeps both axes and takes two columns.
> - `e` is `(3, 2)`: the transpose swaps the axes, and adding `1` keeps that shape.
> - `f` raises `ValueError`: `a` has 3 positions and `b` has 2, so they cannot be paired.
>
> The repair depends on intent. To add the two rows, use `b = g[1, :]`. Do not reshape or cut arrays just to silence an error.

---

### First-Principles Mechanism & Misconceptions

The causal chain is:

**same `dtype` in one buffer → type decided once → compiled loop → no Python object or interpreter step per element → less time per element.**

`[Inference]` Compiled loops may also use processor instructions that handle several values at once (called SIMD). This can add speed, depending on the operation and the machine.

#### Misconception 1: "`np.vectorize` runs my function at compiled speed"

> [!question] Predict  
> How many lines will this print?
>
> 
>
```python
def double(x: float) -> float:
    print("called")
    return x * 2

fast_double = np.vectorize(double, otypes=[np.float64])
fast_double(np.array([1.0, 2.0, 3.0]))
```

> [!check]- Answer & Why  
> **Refute:** it prints `called` **three times**, once per element. A compiled ufunc could not run your Python `print`.
>
> **Repair:** `np.vectorize` is a convenience that lets a one-value function accept arrays. It is still a Python-level loop. Write `x * 2` instead.
>
> `otypes` states the output type. Without it, NumPy makes one extra call to discover the type, so you would see four lines.

For the Fahrenheit conversion at 100,000 elements, the same test machine gave:

| Version | Time (µs) |
| --- | --- |
| Indexed `for` loop | 16,619 |
| `np.vectorize` | 9,770 |
| Array expression | 89 |

`np.vectorize` beat this particular loop, but was still about 110× slower than the ufuncs.

#### Misconception 2: "Vectorized code is fast because it does less arithmetic"

> [!question] Predict  
> For `n = 1_000`, count the multiplications, divisions, and additions in each Fahrenheit version.

> [!check]- Answer & Why  
> **Refute:** both versions do 1,000 of each.
>
> **Repair:** the saving is in the *cost per step*, not the number of arithmetic steps. Both versions grow linearly with `n`. The array version has a much smaller per-element cost.

#### Boundary conditions: when the model breaks

- **Tiny arrays:** setup cost $s$ can make the array version slower, as at `n=1`.
- **`dtype=object`:** the array holds references to Python objects, so type checks and Python arithmetic still happen for every element. At 100,000 values, the same expression took 91 µs with `float64` and 4,707 µs with `object`.
- **Fixed-width integers:** `np.array([100], dtype=np.int8) * 2` gives `[-56]`, while Python's `100 * 2` gives `200`. Speed does not protect you from overflow.
- **Dependent steps:** if step `i` needs the result from step `i - 1`, a plain element-wise expression does not describe the job.

---

### Contrasting Cases

The goal is the square root of every element of a `float64` array `x`.

| Code | Who loops? | Verdict |
| --- | --- | --- |
| `np.sqrt(x)` | Compiled ufunc | ✅ Preferred |
| `x ** 0.5` | Compiled ufunc | ✅ Also element-wise |
| `[math.sqrt(v) for v in x]` | Interpreter | ❌ Shorter loop syntax, still per-element work |
| `np.vectorize(math.sqrt)(x)` | Python-level loop | ❌ Looks like an array call |
| `out[i] = np.sqrt(x[i])` in a `for` | Interpreter | ❌ Pays ufunc setup `n` times |
| `math.sqrt(x)` | Nobody | ❌ `TypeError` for an array with several values |

The fifth row shows that **using NumPy is not the same as vectorizing**. What matters is that one call receives the whole array.

A related non-example: `[1, 2] * 2` repeats a list, giving `[1, 2, 1, 2]`. `np.array([1, 2]) * 2` multiplies element-wise, giving `[2, 4]`.

---

### Exit Check (Unassisted Production)

Close the unit above. Answer before opening each key.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why `a * b` on large `float64` arrays beats a Python loop.

> [!check]- Answer & Why  
> NumPy checks types and shapes once, then a compiled loop works directly on the raw values. The Python loop pays interpreter overhead and handles Python objects for every element. The number of multiplications is the same.
>
> A complete answer names *where the loop runs* and *what is no longer repeated*. "NumPy is optimized" does not explain the cause.

> [!question] 2. Discrimination  
> Which of these does Python-level work **for every element**?  
> A) `np.exp(x) + 1`  
> B) `np.vectorize(lambda v: v + 1)(x)`  
> C) `x.astype(object) * 2`  
> D) `x[x > 0] * 2`

> [!check]- Answer & Why  
> **B and C.** B calls a Python function per element. C multiplies Python objects one by one. A and D, with numeric `x`, use compiled operations throughout.

> [!question] 3. Novel transfer: write from a blank file  
> Create `pricing.py` and `test_pricing.py`.
>
> - `order_totals(price, qty)` takes a float array and an integer array and returns `price * qty`.
> - Totals **strictly above** 100 get 10% off.
> - Reject different shapes with an `assert`.
> - Use no loop inside the function, and annotate all types.
> - Test the discount, the value exactly 100, and the shape rejection.
> - Under a main guard, time the function at sizes 10, 1,000, and 100,000.
>
> Then run `python pricing.py`, `pytest`, `mypy pricing.py`, and `ruff check .`

> [!check]- Answer & Why  
> `pricing.py`
>
> 
>
```python
import timeit

import numpy as np
from numpy.typing import NDArray


def order_totals(
    price: NDArray[np.float64], qty: NDArray[np.int64]
) -> NDArray[np.float64]:
    """Return price * qty per order, with 10% off totals above 100."""
    assert price.shape == qty.shape, f"{price.shape} != {qty.shape}"
    totals = price * qty
    large = totals > 100
    totals[large] = totals[large] * 0.9
    return totals


def seconds_per_call(n: int, number: int) -> float:
    price = np.arange(n, dtype=np.float64)
    qty = np.arange(n, dtype=np.int64)
    times = timeit.repeat(lambda: order_totals(price, qty), number=number, repeat=5)
    return min(times) / number


if __name__ == "__main__":
    for n, number in [(10, 20_000), (1_000, 2_000), (100_000, 100)]:
        print(f"n={n:>7,}  {seconds_per_call(n, number) * 1e6:9.2f} us per call")
```
>
> `test_pricing.py`
>
> 
>
```python
import numpy as np
import pytest

from pricing import order_totals


def test_discount_applies_only_above_100() -> None:
    price = np.array([10.0, 50.0, 30.0])
    qty = np.array([2, 2, 4])
    expected = np.array([20.0, 100.0, 108.0])
    np.testing.assert_allclose(order_totals(price, qty), expected)


def test_shape_mismatch_is_rejected() -> None:
    with pytest.raises(AssertionError):
        order_totals(np.array([1.0, 2.0]), np.array([1, 2, 3]))
```
>
> Why it works: `price * qty` creates a new array, so mask assignment changes neither input. `>` leaves exactly 100 undiscounted. Putting the timing setup in its own function also gives the `lambda` stable `price` and `qty` names, instead of names that a loop keeps rebinding.

> [!question] 4. Spiral link: growth  
> From `n=100` to `n=1_000`, the loop did 10× as much arithmetic. So did the array version. Why did their times grow about 10× and 1.6×?

> [!check]- Answer & Why  
> Both do linearly growing work. The loop's time is mostly per-element cost, so it grew about 10×. The array version's fixed setup cost was still most of its time, so the extra elements added little. Counting operations tells you how work grows; timing shows the constants hidden behind that growth.

> [!question] 5. Spiral link: comprehensions  
> A teammate replaces the loop with `np.array([v * 9 / 5 + 32 for v in c])` and calls it vectorized. Is it?

> [!check]- Answer & Why  
> **No.** A comprehension is still an interpreter-driven loop. On the test machine at 100,000 values it took about 14,100 µs, against 16,800 µs for the indexed loop and roughly 90 µs for the array expression. The fix is `c * 9 / 5 + 32`.

---

### Retention Anchors

**Primitives**

- Interpreter overhead: organizing work repeated for every element of a Python loop.
- Ufunc: one element-wise operation with a compiled loop.
- `timeit.repeat(lambda: f(x), number=..., repeat=...)`: a list of total seconds, one per trial.

**Causal edges**

- One `dtype` → decide the type once → compiled loop → lower cost per element.
- Fixed setup cost → little or no gain on tiny arrays.
- `object` dtype → Python work per element → the advantage is largely lost.

**Refuted misconceptions**

- `np.vectorize` is **not** compiled speed for your Python function.
- Vectorized code does **not** need less arithmetic to be faster.
- A one-line expression is **not** automatically vectorized; check who drives the loop.
