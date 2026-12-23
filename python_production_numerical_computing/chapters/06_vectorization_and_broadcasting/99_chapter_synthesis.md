## Chapter 6 Synthesis: Vectorization and Broadcasting

Most of this chapter comes back to two questions: **which elements meet?** and **which axis disappears?** Answer both on paper before you run the code.

All code below assumes `import numpy as np`.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Python loop: interpreter work for every element"] -->|"move the loop into compiled code"| B["Ufunc: element-wise work on one dtype"]
    B -->|"two arrays must meet"| C["Broadcasting: align right, stretch size 1"]
    B -->|"combine many values"| D["Reduction: the named axis collapses"]
    D -->|"keepdims=True"| C
    C -->|"np.newaxis"| E["All pairs: (n,1,d) with (1,m,d)"]
    E -->|"memory grows as n × m × d"| F["Chunk, then reduce"]
    C -->|"legal but unintended shapes"| G["Silent broadcast bugs"]
    C --> H["Matrix product @: weighted sums"]
    D --> H
    B --> I["where, cumsum, diff, argsort"]
    B -->|"fixed-width numbers"| J["Rounding, NaN, overflow"]
    G --> K["Trace shapes and compare with a loop"]
    J --> K
    F --> L["Pipeline: correct first, then time it"]
    H --> L
    I --> L
    K --> L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode if confused |
| --- | --- | --- | --- |
| Ufunc vs `np.vectorize` | NumPy already has the operation | You want array-style calling of a Python function | Expecting a speedup that does not come |
| `axis=0` vs `axis=1` (2-D) | You want one result per column | You want one result per row | Wrong numbers, hidden on square data |
| Default reduction vs `keepdims=True` | The result stands alone | The result goes back into arithmetic with the table | `(n,)` lines up with columns instead of rows |
| `(n,)` vs `(n, 1)` | You want position-by-position work with another `(n,)` | Each value should scale or shift one row | Mixing them silently gives `(n, n)` |
| `a - b` vs `a[:, np.newaxis] - b` | Item `i` meets item `i` | Every item of `a` meets every item of `b` | Too few answers, or far too many |
| `*` vs `@` | Matching positions multiply | You need multiply **and** add | A table where you wanted totals, or the reverse |
| `.T` vs `reshape` | You need to swap axes | You need to regroup values in their current order | Right shape, scrambled meaning |
| `np.where` vs mask-then-assign | Both branches are safe to compute | One branch must not run on some elements | Warnings from the branch you did not choose |
| `cumsum` vs `diff` | You want totals so far | You want step-to-step changes | Off-by-one lengths and wrong windows |
| `max` vs `argmax` | You need the value | You need its position | Using a position as if it were a measurement |
| `==` vs `assert_allclose` | Exact values such as integers or positions | Computed floats | A correct result fails on rounding |
| `mean` vs `nanmean` | Missing data should be visible | Skipping missing data is a decision you made | Gaps disappear without anyone noticing |

### Interleaved Practice Set

Write your predicted shapes and values before opening each answer.

> [!question] Problem 1: The perfect model with a nonzero error  
> A model returns predictions as a one-column table. Every prediction is exactly right.
>
> 
>
```python
pred = np.array([[1.0], [2.0], [3.0]])
target = np.array([1.0, 2.0, 3.0])
mse = ((pred - target) ** 2).mean()
```
>
> What is the shape of `pred - target`? What is `mse`? How would you fix it, and what would your test check?

> [!check]- Answer & Why  
> `(3, 1)` meets `(3,)`. Align on the right and fill the missing left position, giving `(3, 1)` with `(1, 3)`. The result is `(3, 3)`: every prediction minus every target.
>
> The squared values are `[[0, 1, 4], [1, 0, 1], [4, 1, 0]]`. Their mean is `12 / 9`, about `1.333`, although the true error is `0`.
>
> 
>
```python
diff = pred[:, 0] - target          # (3,)
assert diff.shape == target.shape
mse = (diff ** 2).mean()            # 0.0
```
>
> **Why it hides:** `.mean()` with no axis turns any shape into one number. Check the shape **before** reducing.

> [!question] Problem 2: Shares of each row  
> You want each value as a share of its row total. An empty row should become all zeros.
>
> 
>
```python
counts = np.array([[2, 2, 4],
                   [0, 0, 0]])
shares = counts / counts.sum(axis=1)
```
>
> 1. What happens?
> 2. What would happen on a 3 by 3 table?
> 3. Why is `np.where(totals > 0, counts / totals, 0)` not a complete fix for the empty row?

> [!check]- Answer & Why
>
> 1. It raises `ValueError`. The totals have shape `(2,)`, which lines up with the 3 columns, and 2 does not match 3.
> 2. It would run, and column `j` would be divided by the total of **row** `j`. This is a silent bug.
> 3. Python computes `counts / totals` in full before `np.where` chooses. The zero row still performs `0 / 0` and raises a warning, even though the final values are right.
>
> 
>
```python
totals = counts.sum(axis=1, keepdims=True)       # (2, 1)
safe = np.where(totals == 0, 1, totals)          # (2, 1)
shares = counts / safe                           # (2, 3)
# [[0.25, 0.25, 0.5 ],
#  [0.  , 0.  , 0.  ]]
```
>
> Replacing a zero total with 1 is safe here because counts cannot be negative, so a zero total means every value in that row is zero.

> [!question] Problem 3: Two ways to find the winner
>
> 
>
```python
X = np.array([[1.0,    0.0, 2.0],
              [0.0,    3.0, 1.0],
              [2.0,    2.0, 0.0],
              [np.nan, 1.0, 1.0]])
w = np.array([2.0, 1.0, 3.0])

scores = X @ w
top2 = np.argsort(-scores, kind="stable")[:2]
best = np.argmax(scores)
```
>
> Give the shapes of `X * w` and `X @ w`, then the values of `top2` and `best`.

> [!check]- Answer & Why  
> `X * w` has shape `(4, 3)`: it weights each value but adds nothing. `X @ w` has shape `(4,)`: one weighted sum per row.
>
> The scores are `[8, 6, 6, nan]`.
>
> - `top2` is `[0, 1]`. The stable sort keeps tied rows 1 and 2 in their original order, and NaN sorts to the end.
> - `best` is `3`. `argmax` returns the position of the NaN.
>
> So the "top 2" and the "best" disagree. Decide what missing data means before ranking. If it is not allowed, reject it early:
>
> 
>
```python
if not np.isfinite(X).all():
    raise ValueError("X must contain only finite values")
```

> [!question] Problem 4: Nearest neighbour without running out of memory  
> You have `x` with shape `(20_000, 50)` in `float64`. For each row, you need the position of the nearest **other** row.
>
> 1. How large is the all-pairs difference array?
> 2. Write a version that works in chunks of 100 rows.

> [!check]- Answer & Why
>
> 1. `20_000 × 20_000 × 50 × 8` bytes is **160 GB**.
> 2. You only need one position per row, so reduce each chunk immediately.
>
> 
>
```python
def nearest(x: np.ndarray, chunk: int = 100) -> np.ndarray:
    n = x.shape[0]
    out = np.empty(n, dtype=np.intp)
    for start in range(0, n, chunk):
        block = x[start:start + chunk]                        # (c, d)
        diff = block[:, np.newaxis, :] - x[np.newaxis, :, :]  # (c, n, d)
        sq = (diff ** 2).sum(axis=-1)                         # (c, n)
        rows = np.arange(block.shape[0])
        sq[rows, start + rows] = np.inf                       # exclude self
        out[start:start + block.shape[0]] = sq.argmin(axis=1)
    return out
```
>
> - The function assumes at least 2 rows of finite values.
> - Each `diff` takes 800 MB. `diff ** 2` creates a second array of that size, so peak use is about 1.6 GB. Use a smaller chunk if that is too much.
> - No square root is needed, because it does not change which distance is smallest.
> - The remaining Python loop runs once per **chunk**, not once per element.

### Novel Transfer Challenge

> [!question] Greenhouse alarm  
> Sensors record one value per hour.
>
> - `ref` has shape `(m, s)`: a clean reference week, `float32`. Every sensor varies.
> - `live` has shape `(n, s)`: new readings, `float32`, possibly with NaN. Assume `n >= 3`.
>
> For each sensor, return:
>
> - The first hour at which its **3-hour rolling mean** is more than 3 reference standard deviations from its reference mean, or `-1` if never.
> - The number of windows that could not be judged because they contain a NaN.
>
> Do not loop over hours or sensors. Test with:
>
> 
>
```python
ref = np.array([[9, 18], [11, 22], [9, 18], [11, 22]], dtype=np.float32)
live = np.array([[10, 20], [10, np.nan], [10, 20],
                 [22, 20], [10, 20], [10, 20]], dtype=np.float32)
```
>
> Before coding, ask yourself what one NaN does to a running total.

> [!check]- Answer & Why  
> **The trap:** one NaN makes every later `cumsum` value in that column NaN. It would spoil all later windows, not only the three that could contain it. Comparisons with NaN are `False`, so those hours would look healthy.
>
> **The plan:** fill gaps with 0 for the running total, and count the gaps separately.
>
> 
>
```python
def first_alerts(
    ref: np.ndarray, live: np.ndarray, w: int = 3, limit: float = 3.0
) -> tuple[np.ndarray, np.ndarray]:
    mu = ref.mean(axis=0, dtype=np.float64)                  # (s,)
    sd = ref.std(axis=0, dtype=np.float64)                   # (s,)

    missing = np.isnan(live)                                 # (n, s)
    filled = np.where(missing, 0.0, live)                    # (n, s)

    zero = np.zeros((1, live.shape[1]))                      # (1, s)
    total = np.concatenate(
        [zero, filled.cumsum(axis=0, dtype=np.float64)])     # (n+1, s)
    gaps = np.concatenate([zero, missing.cumsum(axis=0)])    # (n+1, s)

    mean = (total[w:] - total[:-w]) / w                      # (n-w+1, s)
    unknown = (gaps[w:] - gaps[:-w]) > 0                     # (n-w+1, s)

    z = (mean - mu) / sd                                     # (n-w+1, s)
    alert = (np.abs(z) > limit) & ~unknown

    first = np.where(alert.any(axis=0),
                     alert.argmax(axis=0) + w - 1, -1)       # (s,)
    return first, unknown.sum(axis=0)
```
>
> **Expected result:** `first` is `[3, -1]` and the unknown counts are `[0, 2]`.
>
| Decision | Idea it comes from |
| --- | --- |
| `axis=0` for statistics | One result per sensor |
| Reference statistics applied to live data | New data is judged against old data |
| `float64` accumulation | Long `float32` totals lose precision |
| Leading row of zeros | Keeps the first window |
| `(n-w+1, s)` with `(s,)` | Broadcasting by column |
| `alert.any` before trusting `argmax` | Position 0 can mean "no match" |
| Returning the unknown counts | Missing data stays visible |
>
> Adding `w - 1` converts a window's position into the hour at which that window **ends**, which is the earliest time the alarm could actually sound.
