## Chapter 1 Synthesis: Tensors, Shapes, and the PyTorch Execution Model

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Tensor"] --> BUF["Buffer: the stored numbers"]
    T --> META["Shape, stride, offset: how to read the buffer"]
    T --> DT["Dtype: bytes, range, precision"]
    T --> DEV["Device: which memory"]

    META --> NAMES["Named axes give each position a meaning"]
    NAMES --> IDX["Indexing: integer removes an axis, slice keeps it"]
    NAMES --> RED["Reduction: named dim is removed or becomes 1"]
    RED --> BC["Broadcasting: right-align, sizes equal or 1"]
    NAMES --> MM["Matmul and einsum: pair axes, multiply, sum"]
    BC --> MM

    IDX --> VIEW["View: same buffer, new reading rule"]
    META --> VIEW
    META --> COPY["Copy: new buffer"]
    VIEW --> ALIAS["In-place write is seen by all sharers"]
    COPY --> SAFE["In-place write stays local"]

    DT --> MEM["Raw bytes = elements x bytes per element"]
    META --> MEM
    DT --> MATCH["Matmul needs matching dtype and device"]
    DEV --> MATCH
    MATCH --> MM
    DT --> CONV["Changing dtype or device returns a new tensor"]
    DEV --> CONV
    CONV --> COPY
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| Integer index vs. slice | You want one position and the axis gone | You want the axis kept, even at length 1 | `x[0]` and `x[0:1]` give different ranks, which changes later broadcasting |
| `dim=k` vs. `dim=k, keepdim=True` | The result stands on its own | The result goes back into math with the original | Dropped axis causes an error, or a silent wrong alignment |
| `*` vs. `@` | Matching positions multiply, with no sum | Rows pair with columns and are summed | With square matrices, both run and give different values |
| `@` vs. `einsum` | Features already sit in the positions `@` expects | You want to name which axes pair | Swapping axes until the shape fits can pair the wrong values |
| `W` of shape `(D, M)` vs. `(B, D, M)` | All batches share weights | Each batch has its own weights | Sharing by accident, or mixing up per-batch weights |
| Transpose vs. reshape | Axes must trade places | The same reading order needs a new grouping | Correct shape, scrambled meaning |
| `view` vs. `reshape` | You require no copy, and want an error otherwise | Either a view or a copy is acceptable | Writing to a `reshape` result may or may not change the source |
| View vs. `clone()` | Sharing data is intended | You need to write independently | An in-place write corrupts the source |
| `x -= y` vs. `x = x - y` | Every sharer should see the change | The original must survive | Another tensor changes "by itself" |
| `float16` vs. `bfloat16` (both 2 bytes) | You need finer precision | You need wider range | Overflow in one, coarse rounding in the other |
| Dtype mismatch in `*` vs. in `@` | Elementwise: types are promoted | Matrix product: convert explicitly | `@` raises an error; promotion can silently enlarge the result |

### Interleaved Practice Set

> [!question] Problem 1: The weather table  
> `temps` is a `float32` tensor with axes `(week, day, city)` and shape `(4, 7, 3)`.
>
> 
>
```python
week = temps[0]
week -= week.mean(dim=0)
```
>
> 1. What are the shapes of `week` and `week.mean(dim=0)`, and what does the second line compute?
> 2. Is `temps` changed?
> 3. You now want to subtract each **day's** average across cities instead. What must you change?

> [!check]- Answer & Why
>
> 1. `week` has shape `(7, 3)`, axes `(day, city)`. The integer index removed the week axis. `week.mean(dim=0)` has shape `(3,)`: one average per city. The second line centers each city on its own weekly average.
> 2. **Yes.** `temps[0]` is a view, and `-=` writes into the shared buffer. Week 0 of `temps` is now centered. To keep the raw data, write `centered = week - week.mean(dim=0)`.
> 3. Use `week.mean(dim=1, keepdim=True)`, with shape `(7, 1)`. Without `keepdim`, the shape is `(7,)`, and right-aligning `(7, 3)` with `(7,)` compares 3 with 7, which raises an error. If there had been 7 cities, it would have run and subtracted the wrong values.

> [!question] Problem 2: The weights arrived sideways  
> `x` has shape `(2, 3, 4)` with axes `(batch, token, feature)`. You want 5 outputs per token. The weights `W` are stored as `(5, 4)`, meaning `(output, feature)`. A teammate writes:
>
> 
>
```python
out = x @ W.reshape(4, 5)
```
>
> 1. Does it run, and is it right?
> 2. Give two correct versions.
> 3. Does `W.T` copy the data? What happens with `W.T.view(20)`?

> [!check]- Answer & Why
>
> 1. It runs and returns `(2, 3, 5)`, but the values are **wrong**. `reshape` keeps the reading order and regroups the numbers. It does not swap axes. A small case shows the difference:
>
> 
>
```text
W            = [[1, 2], [3, 4], [5, 6]]
W.T          = [[1, 3, 5], [2, 4, 6]]
W.reshape(2, 3) = [[1, 2, 3], [4, 5, 6]]
```
>
> 2. `x @ W.T`, or `torch.einsum("btd,md->btm", x, W)`. In the einsum, `d` is absent from the output, so features are summed.
> 3. `W.T` is a view with swapped strides, so nothing is copied. It is non-contiguous, and `W.T.view(20)` raises an error. `W.T.reshape(20)` works by copying.

> [!question] Problem 3: The tiny row that holds a lot of memory
>
> 
>
```python
x = torch.zeros(1000, 1000, dtype=torch.float32)
row = x[0]
x.to(torch.float16)
```
>
> 1. What is the raw element size of `row`, and how large is the storage behind it?
> 2. What is the dtype of `x` after line 3?
> 3. How do you keep only the row, in `float16`, without holding on to the big buffer?

> [!check]- Answer & Why
>
> 1. `row` has 1,000 elements × 4 bytes = **4,000 bytes**. It is a view, so it keeps the whole **4,000,000-byte** storage alive.
> 2. Still `float32`. `.to(...)` returned a new tensor, and the code discarded it.
> 3. Use `small = x[0].to(torch.float16)`, then drop both `x` and `row`. The dtype change creates a new 2,000-byte buffer. If the dtype stayed the same, you would use `x[0].clone()`. Deleting `x` alone is not enough, because `row` still refers to its storage.

> [!question] Problem 4: Perfect predictions, nonzero loss  
> `x` has shape `(4, 3)`, `w` has shape `(3, 1)`, and `target` has shape `(4,)`. Suppose `x @ w` gives exactly `[[1.], [2.], [3.], [4.]]`, and `target` is `[1., 2., 3., 4.]`.
>
> 
>
```python
pred = x @ w
loss = ((pred - target) ** 2).mean()
```
>
> 1. What is `loss`, and why is it not 0?
> 2. Fix it.
> 3. What changes if `w` is `float64` and `x` is `float32`?

> [!check]- Answer & Why
>
> 1. `loss` is **2.5**. `(4, 1) - (4,)` broadcasts to `(4, 4)`, so every prediction is compared with every target. The 16 squared differences sum to 40, and 40 / 16 = 2.5. `.mean()` then hides the bad shape behind one number.
> 2. Use `pred = (x @ w)[:, 0]`. The integer index removes the length-1 axis, giving shape `(4,)`. Then check `assert pred.shape == target.shape`.
> 3. `x @ w` raises a dtype error before the loss is reached. Convert one side explicitly, for example `w = w.to(x.dtype)`, and keep the returned tensor.

### Novel Transfer Challenge

> [!question] The security camera pipeline  
> `frames` is a `uint8` tensor (1 byte per element) with axes `(clip, time, height, width, channel)` and shape `(2, 8, 64, 64, 3)`. `weights` is a `float32` tensor of shape `(3,)` that mixes the three color channels into one gray value.
>
> 1. How many raw bytes does `frames` use now, and as `float32`?
> 2. Subtract from every pixel the average of **its own clip and channel**. Give the code and the shape of the averages.
> 3. From the converted, uncentered frames, produce a gray video of shape `(2, 8, 64, 64)`.
> 4. You black out a corner with `gray[1, 0, :16, :16] = 0`. Which tensors change?
> 5. A model wants `(clip, time, channel, height, width)`. A colleague suggests `frames.reshape(2, 8, 3, 64, 64)`. Judge this.

> [!check]- Answer & Why
>
> 1. Elements: 2 × 8 × 64 × 64 × 3 = 196,608. As `uint8` that is **196,608 bytes**. As `float32` it is **786,432 bytes**, four times as much.
> 2. Convert first, because `mean` does not accept a `uint8` tensor.
>
> 
>
```python
f = frames.to(torch.float32)
avg = f.mean(dim=(1, 2, 3), keepdim=True)   # (2, 1, 1, 1, 3)
centered = f - avg                          # (2, 8, 64, 64, 3)
```
>
> The dimensions you name (time, height, width) are the ones averaged away. Without `keepdim`, `avg` is `(2, 3)`, and right-alignment compares 2 with 64, which raises an error.
>
> 3. Pair the channel axis with the weights and sum over it:
>
> 
>
```python
gray = torch.einsum("cthwk,k->cthw", f, weights)
```
>
> 4. Only `gray`. The slice on the left selects positions inside `gray`'s buffer, and the assignment writes there. The einsum computed `gray` into a new buffer, so `f` and `frames` are untouched.
> 5. **Wrong.** The shape fits, but `reshape` keeps the reading order, in which the 3 channel values of one pixel sit next to each other. Regrouping them scrambles the images. Axes must be moved:
>
> 
>
```python
channels_first = frames.permute(0, 1, 4, 2, 3)
```
>
> `permute` is transpose extended to several axes. It returns a view, so clone it before any in-place write that must not affect `frames`. To test it, compare a known value: `channels_first[c, t, k, h, w]` must equal `frames[c, t, h, w, k]`.
