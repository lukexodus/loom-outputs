---
deck: Learning::python_production_numerical_computing
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Buffer] Why can NumPy calculate an element's location directly from its indices?

A: Every element has the same width, and strides give the byte step along each axis.

Extra: The offset from the array's start is the sum of each index × its stride.

---

Q: [Ch05 / Memory size] How many bytes of element data does a `float32` array of shape `(100, 200)` describe?

A: 80,000 bytes (100 × 200 × 4).

Extra: `nbytes` is element count × `itemsize`; a view reports its own elements' size, even though it allocates no new buffer for them.

---

Q: [Ch05 / dtype on write] `a` has an integer dtype. What happens to the value and the dtype after `a[0] = 3.7`?

A: `a[0]` stores 3, and the dtype stays integer.

Extra: Element assignment converts to the existing dtype; it never upgrades the buffer.

---

Q: [Ch05 / Overflow] `a = np.array([200], dtype=np.uint8)`. What does `a + np.uint8(100)` hold, and are you warned?

A: It holds 44, with no warning.

Extra: Fixed-width array arithmetic wraps modulo 256 here, so choose a wide enough dtype before calculating.

---

Q: [Ch05 / Array creation] Why is `np.zeros(2, 3)` wrong for making a 2×3 grid?

A: The shape must be one tuple: `np.zeros((2, 3))`. The second positional argument is the dtype.

Extra: The result defaults to `float64`; pass `dtype=` if you need integers.

---

Q: [Ch05 / Integer vs slice] `a.shape == (3, 4)`. How do the shapes of `a[1]` and `a[1:2]` differ?

A: `a[1]` is `(4,)`; `a[1:2]` is `(1, 4)`.

Extra: An integer removes its axis, while a slice keeps it, even at length 1.

---

Q: [Ch05 / Chained indexing] `a.shape == (3, 4)`. Why does `a[:2][0]` give a row rather than part of column 0?

A: `[0]` indexes the first axis of the already sliced result, so it picks a row. Column 0 of those rows is `a[:2, 0]`.

Extra: Commas inside one pair of brackets address successive axes.

---

Q: [Ch05 / Slice bounds] `x` has length 4. How do `x[2:10]` and `x[10]` differ?

A: `x[2:10]` silently returns the 2 available items; `x[10]` raises `IndexError`.

Extra: A successful slice does not prove you got the requested size, so check the shape or bounds.

---

Q: [Ch05 / Views] Why can writing to `b = a[1:3]` change `a`?

A: Basic slicing creates a view: a new start, shape and strides over the same buffer.

Extra: Use `a[1:3].copy()` when writes must stay private.

---

Q: [Ch05 / View detection] A row view and a row copy have identical strides. What check tells you whether the result uses the original's bytes?

A: `np.shares_memory(original, result)`.

Extra: Strides describe how to walk a buffer, not which buffer is being walked.

---

Q: [Ch05 / Function calls] Inside `f(x)`, where `x` is a numeric array, how do `x *= 2` and `x = x * 2` differ for the caller?

A: `x *= 2` changes the caller's array; `x = x * 2` only rebinds the local name to a new array.

Extra: Passing an argument does not copy it.

---

Q: [Ch05 / Mask copies] After `b = a[a > 0]`, does writing `b[0] = -1` change `a`?

A: No. Boolean-mask selection makes a copy.

Extra: `a[a > 0] = -1` is different: indexing on the left of `=` writes into `a`.

---

Q: [Ch05 / Masked assignment] Why does `a[mask][:, 1] = 0` leave `a` unchanged when `mask` is a Boolean row mask?

A: `a[mask]` creates a temporary copy, and the assignment writes into that copy. Use `a[mask, 1] = 0`.

Extra: Select the rows and column in one indexing operation.

---

Q: [Ch05 / Compound masks] How do you select values of `x` greater than 2 and less than 8?

A: `x[(x > 2) & (x < 8)]`

Extra: `&` works elementwise and binds more tightly than comparisons, so both parentheses are required; `and` needs a single truth value.

---

Q: [Ch05 / Mask dtype] Why does `x[np.array([1, 0, 1])]` not act as a keep/drop/keep mask?

A: The array holds integers, so it fetches positions 1, 0 and 1.

Extra: A mask must have Boolean dtype, for example `np.array([True, False, True])`.

---

Q: [Ch05 / Paired vs crossed] How do the shapes of `a[[0, 2], [1, 3]]` and `a[np.ix_([0, 2], [1, 3])]` differ for a large enough 2-D `a`?

A: The first is `(2,)`: cells (0,1) and (2,3). The second is `(2, 2)`: rows 0 and 2 crossed with columns 1 and 3.

Extra: Two index arrays pair up elementwise unless `np.ix_` crosses them.

---

Q: [Ch05 / Reshape vs transpose] `x.shape == (2, 3)`. Why can't `x.reshape(3, 2)` stand in for `x.T`?

A: `reshape` regroups values in the same reading order; `.T` swaps the axes.

Extra: Matching output shapes can still put values in different positions.

---

Q: [Ch05 / Reshape meaning] A `reshape` succeeds because the element counts match. What still needs checking?

A: That each new axis has the intended meaning, for example by verifying a known value at a known index.

Extra: Shape checks test lengths, never whether rows, columns or channels were mixed up.

---

Q: [Ch05 / `-1` in reshape] `x.size == 24`. What shape does `x.reshape(2, -1, 3)` produce?

A: `(2, 4, 3)`

Extra: Only one `-1` is allowed, and the remaining division must come out whole.

---

Q: [Ch05 / Reshape copies] Why might `reshape` on a transposed array return a copy instead of a view?

A: The requested reading order may walk the buffer unevenly, so no single set of strides can describe it.

Extra: `reshape` copies only when needed; don't assume either way when later writes matter.

---

Q: [Ch05 / Higher-axis transpose] `x.shape == (2, 3, 4)`. How do you swap only the last two axes?

A: `x.transpose(0, 2, 1)`, giving `(2, 4, 3)`.

Extra: `x.T` would reverse all the axes and give `(4, 3, 2)`.

---

Q: [Ch05 / Data layout] Flat `data` was written channel by channel, then row by row. How do you get an array shaped `(H, W, 3)`?

A: `data.reshape(3, H, W).transpose(1, 2, 0)`

Extra: Reshape to the order the data was written, then transpose to the order you want.

---

Q: [Ch05 / Stack vs concatenate] `a` and `b` both have shape `(3, 4)`. Which operation gives `(2, 3, 4)`?

A: `np.stack((a, b), axis=0)`

Extra: `stack` inserts a new axis; `concatenate` along axis 0 lengthens the existing one to give `(6, 4)`.

---

Q: [Ch05 / Debugging indices] NumPy says an array is "1-dimensional, but 2 were indexed". What upstream causes should you trace first?

A: An earlier integer index that removed an axis, or a join of 1-D arrays that produced a 1-D result.

Extra: Read the reported dimensions, then follow the shapes backward through the code.

---

Q: [Ch05 / First divergence] During shape debugging, why might the traceback line be the wrong place to fix?

A: The shape may have first differed from your intention on an earlier line that raised no error.

Extra: Find the first divergence, explain the fix, then guard the shape and check a known value.

---

Q: [Ch05 / Type contracts] A parameter is annotated `NDArray[np.float64]`. Why still check `x.ndim` for a function that requires a 2-D grid?

A: The annotation describes the dtype and does not enforce the number of dimensions.

Extra: Validate dimensionality at the function boundary.

---

Q: [Ch05 / Return contract] A function promises a new cropped array but returns `grid[r:r+h, c:c+w]`. What must change?

A: Return `grid[r:r+h, c:c+w].copy()`.

Extra: Without the copy, the caller's writes to the crop also change `grid`.

---

Q: [Ch05 / Array tests] Why is `assert result == expected` a poor test for multi-element arrays?

A: `==` returns a Boolean array, whose truth value is ambiguous to `assert`.

Extra: Use `np.testing.assert_array_equal` for exact integer or Boolean results.

---

Q: [Ch05 / Float tests] Which NumPy assertion suits computed floating-point results, and why?

A: `np.testing.assert_allclose`, because it permits small rounding differences within a tolerance.

Extra: Its default absolute tolerance is 0, so set `atol` when comparing values near zero.

---

Q: [Ch05 / Strict tests] With `strict=True`, why can `assert_array_equal` fail when every value matches?

A: Strict mode also requires matching shapes and dtypes.

Extra: Give expected arrays an explicit dtype so the test states the intended contract.
