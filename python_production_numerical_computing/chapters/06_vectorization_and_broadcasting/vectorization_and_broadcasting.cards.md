---
deck: Learning::python_production_numerical_computing
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Ufuncs] Why can a ufunc beat a Python loop when both do the same arithmetic on a large array?
A: It decides the `dtype` once, then runs a compiled loop, so Python overhead is not repeated per element.
Extra: The saving is in organizing the work, not in doing less math.

---

Q: [Ch06 / Ufuncs] You wrap a Python function in `np.vectorize`. Why should you not expect compiled speed?
A: Your Python function is still called element by element.
Extra: It gives an array-style interface, but the Python-level work remains.

---

Q: [Ch06 / Ufuncs] A ufunc gives little or no speedup on a 3-element array. What cost explains this?
A: The fixed setup cost of the array operation.
Extra: Setup pays off when it is spread across many elements.

---

Q: [Ch06 / Ufuncs] Why does `a * 2` lose most of the NumPy advantage when `a.dtype` is `object`?
A: Each element still requires Python-level work.
Extra: An array container alone does not guarantee a numeric compiled loop.

---

Q: [Ch06 / Timing] `timeit.repeat(lambda: f(x), number=100, repeat=5)` returns a value `t` in `t`'s list. What does one `t` measure?
A: The total seconds for 100 calls in one trial.
Extra: Seconds per call for that trial is `t / 100`.

---

Q: [Ch06 / Reductions] `sales` has shape `(stores, days)`. Which expression gives one total per store?
A: `sales.sum(axis=1)`
Extra: "Per store" keeps the store axis and collapses days.

---

Q: [Ch06 / Reductions] `x` has shape `(2, 3, 4)` and `y = x.sum(axis=0)`. Which axis of `y` was axis 2 of `x`?
A: Axis 1.
Extra: Removing axis 0 shifts the later axis numbers down.

---

Q: [Ch06 / Reductions] For `x.shape == (3, 4)`, how does `x.mean(axis=1, keepdims=True)` differ from `x.mean(axis=1)`?
A: Its shape is `(3, 1)` instead of `(3,)`.
Extra: The values are the same; only the shape changes.

---

Q: [Ch06 / Reductions] For `x.shape == (3, 4)`, how do you subtract each row's mean from that row?
A: `x - x.mean(axis=1, keepdims=True)`
Extra: Without `keepdims`, shape `(3,)` aligns with the 4 columns and raises an error.

---

Q: [Ch06 / Missing Values] When is replacing `sum` with `nansum` justified?
A: When skipping missing values is the intended meaning of the calculation.
Extra: An all-NaN lane gives 0 with `nansum`, which can look like a real total.

---

Q: [Ch06 / Broadcasting] Why does adding shapes `(4, 3)` and `(4,)` fail?
A: Shapes align from the right, so 3 is paired with 4.
Extra: A matching size on the left does not help.

---

Q: [Ch06 / Broadcasting] What shape results from adding arrays of shapes `(5, 1)` and `(3,)`?
A: `(5, 3)`
Extra: `(3,)` is treated as `(1, 3)`, and each size-1 axis is reused.

---

Q: [Ch06 / Broadcasting] Why can a length-1 axis fill length 4, while a length-2 axis cannot?
A: Broadcasting reuses a single value; it does not cycle through several values.
Extra: Each aligned pair must be equal or include a 1.

---

Q: [Ch06 / Broadcasting] How can a broadcast input be reused without first making a full-size copy?
A: The reused axis can have stride 0, so each step reads the same data.
Extra: The result of the arithmetic can still be full size.

---

Q: [Ch06 / Broadcasting] `table` is `(n_rows, n_cols)` and `f` is `(n_rows,)`. How do you scale each row by its factor?
A: `table * f[:, np.newaxis]`
Extra: `(n_rows, 1)` aligns the factors with rows.

---

Q: [Ch06 / Pairwise] For 1-D arrays `a` `(n,)` and `b` `(m,)`, how do you compute every `a - b` difference?
A: `a[:, np.newaxis] - b[np.newaxis, :]`
Extra: Shapes `(n, 1)` and `(1, m)` produce `(n, m)`.

---

Q: [Ch06 / Pairwise] Pairwise point differences have shape `(n, m, d)`. Which axis do you reduce for one distance per pair?
A: The coordinate axis, `axis=-1`.
Extra: The pair axes `(n, m)` must survive.

---

Q: [Ch06 / Pairwise Memory] How large is a `float64` difference array of shape `(10_000, 10_000, 3)`?
A: 2.4 billion bytes (2.4 GB).
Extra: Multiply `n × m × d × 8` before allocating.

---

Q: [Ch06 / Pairwise Memory] Why does chunking help with a nearest-neighbour search but not with keeping the full distance matrix?
A: The search can reduce and discard each chunk; the full matrix must still be stored.
Extra: Chunking limits temporary memory, not the size of a result you keep.

---

Q: [Ch06 / Silent Bugs] `pred` is `(n, 1)` and `target` is `(n,)`, with `n > 1`. What shape is `pred - target`?
A: `(n, n)`
Extra: It compares every prediction with every target instead of matching them one to one.

---

Q: [Ch06 / Silent Bugs] Why can a correct final shape still hide a broadcasting bug?
A: A later reduction can collapse an oversized intermediate into the expected shape.
Extra: For example, a mean over `(n, n)` errors is a scalar, just like the intended mean.

---

Q: [Ch06 / Testing] `w` of shape `(3,)` should scale rows, but `x * w` is run on a `(3, 3)` array. What happens?
A: It scales the columns and raises no error.
Extra: Test non-square data and compare values with a readable loop.

---

Q: [Ch06 / Conditional] Why can `np.where(x > 0, np.log(x), 0)` still warn about invalid inputs?
A: `np.log(x)` is evaluated on all of `x` before `where` selects values.
Extra: To skip bad inputs, mask them: `out[m] = np.log(x[m])`, with `out` preset to float zeros.

---

Q: [Ch06 / Sliding Windows] Why put a leading zero on the prefix array before computing `prefix[w:] - prefix[:-w]`?
A: It provides the starting total needed for the first window.
Extra: The prefix has length `n + 1`, giving `n - w + 1` full windows.

---

Q: [Ch06 / Ordering] `np.argmax(x > 10)` returns 0. How do you tell whether any value actually matched?
A: Check `(x > 10).any()`.
Extra: 0 can mean "first element matched" or "nothing matched".

---

Q: [Ch06 / Ordering] For `x = np.array([5, 9, 9, 1])`, what does `np.argsort(-x, kind="stable")[:2]` return?
A: Positions `[1, 2]`.
Extra: A stable sort keeps tied values in their original order.

---

Q: [Ch06 / Indexing] `a` is 2-D and `idx` holds one column number per row. How do you select those values?
A: `a[np.arange(a.shape[0]), idx]`
Extra: `a[:, idx]` instead takes all listed columns for every row.

---

Q: [Ch06 / Loop Boundary] A balance must never drop below 0. Why is `np.clip(np.cumsum(x), 0, None)` wrong?
A: Clipping happens afterward, so the corrected balance never feeds into the next step.
Extra: For `[-5, 3]` it gives `[0, 0]`; the rule requires `[0, 3]`.

---

Q: [Ch06 / Matrix Multiply] How does `A @ B` differ from `A * B` for 2-D arrays?
A: `@` takes dot products of rows with columns; `*` multiplies matching positions with broadcasting.
Extra: Matching shapes may allow both, with different results.

---

Q: [Ch06 / Matrix Multiply] `X` is `(n, k)` and `w` is `(k,)`. What shape is `X @ w`?
A: `(n,)`
Extra: The shared `k` axis is summed away, leaving one weighted sum per row.

---

Q: [Ch06 / Orientation] A matrix is stored as `(m, k)` but must be `(k, m)`. Why use `.T` rather than `reshape`?
A: `.T` swaps the axes; `reshape` regroups elements without swapping their meaning.
Extra: A correct shape does not show that values are in the correct places.

---

Q: [Ch06 / Precision] Why can adding the same floating-point numbers in a different order change the total?
A: Rounding happens at each step, and the intermediate values differ.
Extra: `float64` also rounds, at a finer scale than `float32`.

---

Q: [Ch06 / Precision] A large `float32` array needs a more precise total without converting the whole array first. What do you call?
A: `x.sum(dtype=np.float64)`
Extra: This accumulates in `float64`; it cannot restore precision already lost in `x`.

---

Q: [Ch06 / NaN] Why can `(x > 100).any()` fail as a data-quality check?
A: `NaN > 100` is `False`, so missing values pass unnoticed.
Extra: Check `np.isfinite(x).all()` first when both NaN and infinity are invalid.

---

Q: [Ch06 / Testing Floats] Why can `assert_allclose` need `atol` when the expected value is 0?
A: The relative allowance, `rtol × |expected|`, is then 0.
Extra: Choose `atol` from the error that is acceptable near zero.

---

Q: [Ch06 / Seeds] A seeded random test passes. What does the seed contribute?
A: Repeatable test data, not proof of correctness or coverage.
Extra: Keep hand-picked edge cases; streams may also differ across NumPy versions.

---

Q: [Ch06 / Pipeline] Which statistics should standardize new data against previously fitted data?
A: The old data's per-column mean and standard deviation.
Extra: Recomputing them on new data changes the reference scale.

---

Q: [Ch06 / Pipeline] A column is constant. Why does `(x - mean) / std` need special handling?
A: Its standard deviation is 0; on the fitted data this gives `0 / 0`.
Extra: State a policy, such as replacing zero `std` with 1.

---

Q: [Ch06 / Pipeline] In a square float distance matrix of a dataset against itself, how do you stop a row choosing itself as neighbour?
A: `np.fill_diagonal(dist, np.inf)` before `argmin`.
Extra: This needs at least two rows; a different row with identical values can still be a neighbour.
