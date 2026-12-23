## Chapter 5 Synthesis: NumPy Arrays: Memory, Shape, and Indexing

### Cross-Unit Mental Model Map

Most of this chapter follows from one question: **is this a new way of reading the same buffer, or a new buffer?**

```mermaid
flowchart TD
    BUF["One buffer of equal-width elements"]
    DT["One dtype: how to read each element"]
    REC["Reading recipe: start, shape, strides"]

    BUF --> DT
    DT --> CONV["Writes are converted or rejected"]
    DT --> WRAP["Integer array arithmetic can wrap silently"]
    BUF --> REC

    REC --> SLICE["Integers and slices: new recipe"]
    REC --> TRANS["Transpose: reordered strides"]
    REC --> RESH{"Can reshape describe it with strides?"}

    SLICE --> VIEW["View: same buffer"]
    TRANS --> VIEW
    RESH -->|yes| VIEW
    RESH -->|no| COPY["New buffer"]

    BUF --> PICK["Masks and integer arrays: pick elements"]
    PICK --> COPY
    BUF --> JOIN["concatenate and stack"]
    JOIN --> COPY
    BUF --> EXPL[".copy()"]
    EXPL --> COPY

    VIEW --> SHARED["Writes reach the original"]
    COPY --> PRIVATE["Writes stay private"]

    SHARED --> CHECK["Debug: trace shapes, check meaning, test a known value"]
    PRIVATE --> CHECK
    CONV --> CHECK
    WRAP --> CHECK
    CHECK --> BUILD["Loop-free functions with explicit contracts and tests"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** `a[1]` **B:** `a[1:2]` | You want one row as 1-D | You want one row that is still a grid | A later `[:, 0]` fails on the 1-D result |
| **A:** `a[1:3]` **B:** `a[[1, 2]]` | You want a view, so writes reach `a` | You want a separate selection | Editing the "copy" from A changes `a` |
| **A:** `b = a` **B:** `b = a.copy()` | You want a second name for the same array | You need independent data | A function or alias silently changes the caller's array |
| **A:** `a[rows, cols]` **B:** `a[np.ix_(rows, cols)]` | You want paired cells | You want every row crossed with every column | 1-D result where you expected a grid |
| **A:** `a[mask, 0] = v` **B:** `a[mask][:, 0] = v` | You want to change `a` | Never use this to change `a` | B writes into a temporary copy, and `a` stays the same |
| **A:** `&`, `|`, `~` **B:** `and`, `or`, `not` | You are combining Boolean arrays | You are combining single truth values | `ValueError` about an ambiguous truth value |
| **A:** `reshape` **B:** `.T` | You are regrouping in the same reading order | You are swapping rows and columns | Correct shape, wrong values in each position |
| **A:** `concatenate` **B:** `stack` | You are lengthening an existing axis | You need a new axis | Wrong `ndim`, or a shape mismatch error |
| **A:** `assert_array_equal` **B:** `assert_allclose` | Integers or Booleans must match exactly | Computed floats may differ by rounding | A correct float result fails an exact test |

### Interleaved Practice Set

Write down your prediction before you open each answer. Each snippet assumes `import numpy as np`.

> [!question] 1. The quiet boost
>
> 
>
```python
def boost(block):
    block[:, 0] += 100

a = np.array([[50, 60], [70, 80]], dtype=np.int8)
boost(a[1:])
print(a)
```
>
> What prints? What would print if the call were `boost(a[[1]])`?

> [!check]- Answer & Why
>
> 
>
```plaintext
[[ 50  60]
 [-86  80]]
```
>
> - `a[1:]` is a view with shape `(1, 2)`, so the write inside the function reaches `a`.
> - `int8` holds -128 to 127. The sum 70 + 100 = 170 wraps to 170 - 256 = **-86**, with no warning.
>
> With `boost(a[[1]])`, the integer-array index makes a copy. The function changes only that copy, so `a` prints with its original values.

> [!question] 2. The pass mark that never applied  
> The columns are student ID and score. This line should raise every score below 60 up to 60, but nothing changes.
>
> 
>
```python
scores = np.array([[1, 40], [2, 75], [3, 55]])
scores[scores[:, 1] < 60][:, 1] = 60
```
>
> Explain why. Then write code that returns the corrected table as a **new** array, and get the IDs of the affected students as a 1-D array.

> [!check]- Answer & Why  
> The first pair of brackets uses a mask, which creates a copy. The second assigns into that temporary copy, which is then discarded.
>
> 
>
```python
below = scores[:, 1] < 60          # [ True False  True]
result = scores.copy()
result[below, 1] = 60              # one indexing step
ids = scores[below, 0]             # [1 3], shape (2,)
```
>
> `result` is `[[1, 60], [2, 75], [3, 60]]`, and `scores` is unchanged. Saving the mask first also records who was below 60 before any edit.

> [!question] 3. Right shape, wrong sensors  
> Readings were written one time step at a time, with two sensors per step. You want shape `(2, 3)`, meaning `(sensor, time)`.
>
> 
>
```python
flat = np.array([10, 20, 11, 21, 12, 22])
table = flat.reshape(2, 3)
```
>
> What is wrong? Fix it. After your fix, does `table[1, 0] = 99` change `flat`?

> [!check]- Answer & Why  
> The code gives `[[10, 20, 11], [21, 12, 22]]`, which mixes the two sensors in each row. The element count matches, so no error is raised.
>
> First regroup in the order the data was written, `(time, sensor)`, then transpose:
>
> 
>
```python
table = flat.reshape(-1, 2).T
# [[10 11 12]
#  [20 21 22]]
```
>
> Yes, the write changes `flat`. Both steps here return views. `table[1, 0]` is sensor 1 at time 0, which is `flat[1]`, so `flat` becomes `[10, 99, 11, 21, 12, 22]`.

> [!question] 4. Shape, then ownership
>
> 
>
```python
a = np.arange(12).reshape(3, 4)
p = a[[0, 2], [1, 3]]
q = a[np.ix_([0, 2], [1, 3])]
r = a[1:2, ::-1]
s = a[:, 2]
```
>
> For each of `p` to `s`, give the shape, the values, and whether it shares memory with `a`. Then say what `np.stack([a[0], s])` does.

> [!check]- Answer & Why
>
| Name | Shape | Values | Shares memory? | Reason |
| --- | --- | --- | --- | --- |
| `p` | `(2,)` | `[1, 11]` | No | Paired index arrays |
| `q` | `(2, 2)` | `[[1, 3], [9, 11]]` | No | Crossed index arrays |
| `r` | `(1, 4)` | `[[7, 6, 5, 4]]` | Yes | Slices only |
| `s` | `(3,)` | `[2, 6, 10]` | Yes | Integer and slice |
>
> `np.stack([a[0], s])` raises `ValueError`. The inputs have shapes `(4,)` and `(3,)`, and `stack` needs identical shapes.

### Novel Transfer Challenge

> [!question] The louder left speaker  
> A stereo recording is a flat `int16` array stored as left, right, left, right. You must return a **new** `int16` array with the left channel doubled and limited to the range -32768 to 32767. The right channel and the input must stay unchanged.
>
> A colleague wrote this:
>
> 
>
```python
def louder_left(samples):
    frames = samples.reshape(-1, 2)
    frames[:, 0] = frames[:, 0] * 2
    frames[frames[:, 0] > 32767, 0] = 32767
    return frames.reshape(-1)

samples = np.array([1000, 5, 20000, 6, -30000, 7], dtype=np.int16)
out = louder_left(samples)
```
>
> 1. Predict `out` and `samples`.
> 2. Name every bug.
> 3. Write a correct, loop-free version.

> [!check]- Answer & Why  
> **Prediction:** both `out` and `samples` hold `[2000, 5, -25536, 6, 5536, 7]`.
>
> **Bugs:**
>
> - `reshape` returns a view here, so the function overwrites the caller's input.
> - Doubling happens in `int16`, so 40000 wraps to -25536 and -60000 wraps to 5536.
> - The limit is checked after the damage is done. An `int16` value can never exceed 32767, so the mask is always all `False`.
> - The lower limit is missing.
>
> **Fix:** do the arithmetic in a wider dtype, apply both limits, then store the result as `int16`.
>
> 
>
```python
def louder_left(samples):
    if samples.ndim != 1:
        raise ValueError("samples must be 1-D")

    wide = np.zeros(samples.shape, dtype=np.int32)
    wide[:] = samples                  # copies values into a new buffer

    frames = wide.reshape(-1, 2)       # view of wide, not of samples
    frames[:, 0] *= 2
    frames[frames[:, 0] > 32767, 0] = 32767
    frames[frames[:, 0] < -32768, 0] = -32768

    result = np.zeros(samples.shape, dtype=np.int16)
    result[:] = wide                   # every value now fits
    return result
```
>
> **Check known values, dtype and input safety:**
>
> 
>
```python
samples = np.array([1000, 5, 20000, 6, -30000, 7], dtype=np.int16)
before = samples.copy()
expected = np.array([2000, 5, 32767, 6, -32768, 7], dtype=np.int16)

np.testing.assert_array_equal(louder_left(samples), expected, strict=True)
np.testing.assert_array_equal(samples, before, strict=True)
```
>
> An odd number of samples also raises `ValueError`, because `reshape(-1, 2)` cannot divide it into whole frames.
>
> **Transferable habit:** before writing array code, decide who owns the buffer, what each axis means, and whether the dtype can hold every intermediate value.
