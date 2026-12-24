---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Indexing] `x` has shape `(batch=8, seq=10, feat=16)`. You want the last time step while keeping three axes. What do you write?
A: `x[:, -1:]`, with shape `(8, 1, 16)`.
Extra: A slice keeps its axis even at length 1, whereas `x[:, -1]` removes it and gives `(8, 16)`.

---

Q: [Ch1 / Indexing] Why does `A[:, j]` have lower rank than `A[:, j:j+1]` for a matrix `A`?
A: The integer `j` removes the column axis, while the slice keeps it with length 1.
Extra: Both select the same values, but their shapes can broadcast very differently.

---

Q: [Ch1 / Indexing] `x` has shape `(5,)`. How do `x[3:100]` and `x[100]` differ in behavior?
A: `x[3:100]` silently returns 2 elements, while `x[100]` raises an `IndexError`.
Extra: A wrong slice bound can therefore slip through, even producing an empty tensor, as with `x[7:9]`.

---

Q: [Ch1 / Named Shapes] A tensor has shape `(students=3, tests=3)`. Why can't the shape alone confirm that the axes weren't swapped?
A: Both layouts have shape `(3, 3)`, so you must check a known value at a known position.
Extra: Axis names are meanings you assign, and ordinary PyTorch tensor shapes do not enforce them.

---

Q: [Ch1 / Reductions] `scores` has shape `(students, tests)`. Which call gives one total per student?
A: `scores.sum(dim=1)`
Extra: The named dimension is the one whose index moves, so you reduce over tests to keep students.

---

Q: [Ch1 / Reductions] `x` has shape `(2, 3, 4)`. What is the shape of `x.sum(dim=1, keepdim=True)`?
A: `(2, 1, 4)`
Extra: Without `keepdim=True`, position 1 is removed and the shape is `(2, 4)`.

---

Q: [Ch1 / Reductions] Why can `x - x.mean(dim=1)` be silently wrong when `x` has shape `(4, 4)`?
A: The `(4,)` row means align with the columns, so each column gets a different row's mean subtracted.
Extra: Use `keepdim=True` to get `(4, 1)`, which subtracts each row's own mean.

---

Q: [Ch1 / Broadcasting] What shape results from combining tensors of shapes `(4, 1, 3)` and `(5, 1)` elementwise?
A: `(4, 5, 3)`
Extra: Right-align, fill the missing left dimension with 1, and require each column to be equal or contain a 1.

---

Q: [Ch1 / Broadcasting] Why does subtracting a `(5,)` target from a `(5, 1)` prediction produce 25 values?
A: `(5,)` is treated as `(1, 5)`, and both size-1 axes expand to give `(5, 5)`.
Extra: Every prediction is compared with every target, not only its own.

---

Q: [Ch1 / Loss Shapes] `pred` is `(N, 1)` and `y` is `(N,)`. How do you get exactly `N` paired differences?
A: `pred.squeeze(1) - y`
Extra: Naming the axis in `squeeze(1)` avoids also removing the batch axis when `N = 1`.

---

Q: [Ch1 / Loss Shapes] Why can `((pred - y) ** 2).mean()` hide a `(N, 1)` versus `(N,)` shape bug?
A: `.mean()` collapses the unintended `(N, N)` result to a scalar, the same shape as a correct loss.
Extra: Check that prediction and target shapes are identical before reducing.

---

Q: [Ch1 / Batched Matmul] `x` has shape `(B, N, D)`. What shape should `W` have to apply a separate `D → M` map to each batch?
A: `(B, D, M)`
Extra: A `(D, M)` weight would instead be shared by every row in every batch.

---

Q: [Ch1 / Matmul vs Elementwise] `A` and `B` both have shape `(3, 3)`. How does `A * B` differ from `A @ B`?
A: `A * B` multiplies matching positions, while `A @ B` takes dot products of rows of `A` with columns of `B`.
Extra: Square inputs give the same output shape for both, so the shape will not expose the wrong operator.

---

Q: [Ch1 / einsum] `x` is `(B, N, D)` and `y` is `(B, M, D)`. Which einsum gives every `x`–`y` dot product within each batch?
A: `torch.einsum("bnd,bmd->bnm", x, y)`
Extra: `d` is summed because it is omitted from the output, while `b`, `n`, and `m` survive.

---

Q: [Ch1 / einsum] For two `(B, N, D)` tensors, how does output `->bn` differ from `->bnd` after inputs `bnd,bnd`?
A: `->bn` sums over features, while `->bnd` keeps each feature product separate.
Extra: Leaving a letter out of an explicit output is what requests the sum.

---

Q: [Ch1 / Testing Tensor Code] Why should a shape test for a matrix operation use all-different axis sizes?
A: Swapped axes are then more likely to cause an error or a visibly wrong shape.
Extra: A correct shape still does not prove correct values.

---

Q: [Ch1 / Testing Vectorization] Why compare a vectorized float result with its loop version using `torch.allclose` rather than exact equality?
A: The two can accumulate values in different orders, which can produce small rounding differences.
Extra: Vectorization should preserve the mathematical rule, not necessarily every last bit.

---

Q: [Ch1 / Strides] A tensor has offset 0 and stride `(4, 1)`. What buffer position does index `(2, 1)` read?
A: Position 9, from `0 + 2×4 + 1×1`.
Extra: Strides here count elements in the buffer, not bytes.

---

Q: [Ch1 / Views] Why can a matrix be transposed without copying its data?
A: Swapping the shape and stride entries changes how the same buffer is read.
Extra: The result is a view, so in-place writes through it also affect the original.

---

Q: [Ch1 / Transpose vs Reshape] For `A = [[0,1,2],[3,4,5]]`, why does `A.T` differ from `A.reshape(3, 2)`?
A: `A.T` swaps the axes, while `reshape` preserves row-major reading order.
Extra: `A.T` is `[[0,3],[1,4],[2,5]]`, but the reshape is `[[0,1],[2,3],[4,5]]`.

---

Q: [Ch1 / view vs reshape] When no strides can express the requested shape over the existing buffer, how do `view` and `reshape` differ?
A: `view` raises an error, while `reshape` makes a copy.
Extra: Non-contiguity alone does not force a copy, because suitable strides may still exist.

---

Q: [Ch1 / In-place Writes] After `b = a[0]`, why can `b += 1` change `a` while `b = b + 1` does not?
A: `b += 1` writes into the shared buffer, while `b = b + 1` binds `b` to a new result tensor.
Extra: Before any in-place write, ask who else reads the buffer.

---

Q: [Ch1 / Views vs Copies] You need to edit a row of `a` without affecting `a`. What do you write to get the row?
A: `row = a[0].clone()`
Extra: Basic slicing and integer indexing return views, so indexing alone does not isolate the data.

---

Q: [Ch1 / Memory Footprint] How much raw data memory does a `float32` tensor of shape `(8, 512, 768)` hold?
A: 12 MiB (3,145,728 elements × 4 bytes).
Extra: This excludes gradients, activations, and allocator overhead.

---

Q: [Ch1 / float16 vs bfloat16] Why can `bfloat16` hold 70,000 as a finite value when `float16` cannot?
A: `bfloat16` has more exponent bits (8 versus 5), giving it a wider range.
Extra: Both use 2 bytes, and 70,000 is stored only approximately in `bfloat16`.

---

Q: [Ch1 / float16 vs bfloat16] Which 16-bit format gives finer precision near 1.0, and why?
A: `float16`, because it has more mantissa bits (10 versus 7).
Extra: The trade-off for this finer precision is a much narrower range.

---

Q: [Ch1 / Device and Dtype] Why can `x` remain a CPU tensor after the line `x.to("cuda")`?
A: `.to(...)` returns the converted tensor, and the line never assigns it.
Extra: Write `x = x.to("cuda")`; by contrast, `nn.Module.to` moves the module in place.

---

Q: [Ch1 / Dtype Mismatch] On one device, how do `a + b` and `a @ b` differ when `a` is `float32` and `b` is `float64` with compatible shapes?
A: `a + b` promotes to `float64`, while `a @ b` raises a dtype error.
Extra: Cast explicitly before matrix products so the chosen precision is deliberate.

---

Q: [Ch1 / Device Testing] Why can code pass every test on a CPU-only run and still fail on a GPU with a device mismatch?
A: All tensors share the CPU during the test, so a misplaced tensor is never exposed.
Extra: Run at least a small test with the model and inputs on the accelerator.

---

Q: [Ch1 / Views and Memory] Why can `torch.ones(1, 4).expand(1000, 4)` report far more bytes than it actually stores?
A: The expanded view repeats the same 4 values using a zero stride, but element count × element size counts every repeat.
Extra: With `float32`, that calculation gives 16,000 bytes although the data buffer holds only 16.
