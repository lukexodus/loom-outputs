---
deck: Learning::python_production_numerical_computing
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / DataFrames] A CSV ID column `00042` was parsed as an integer. Why does casting it to string afterward not repair it?
A: The leading zeros were discarded during parsing, so the cast produces `"42"`.
Extra: Declare the ID as a string at read time, because a later cast cannot recover lost characters.

---

Q: [Ch07 / DataFrames] After declaring dtypes in a CSV reader, what does asserting the resulting schema add?
A: It turns an unexpected column set, order, or dtype into an immediate, visible failure.
Extra: A schema is an ordered column-to-dtype mapping. It does not check that the values themselves make sense.

---

Q: [Ch07 / Polars Expressions] You want to add a derived column and keep every existing column: `select` or `with_columns`?
A: `with_columns`.
Extra: `select` returns only what you name. Both return a new frame and leave the input unchanged.

---

Q: [Ch07 / Polars Expressions] Why does `pl.col("a") > 0 & pl.col("b") < 10` fail to express two separate conditions?
A: `&` binds more tightly than comparisons, so each comparison needs its own parentheses.
Extra: Write `(pl.col("a") > 0) & (pl.col("b") < 10)`.

---

Q: [Ch07 / Polars Expressions] `x = [1, 3, 8]`. You filter to `x < 5` and then add `x - x.mean()`. What are the derived values?
A: `[-1, 1]`
Extra: The mean is 2 after filtering but 4 before it, so step order defines which population is summarized.

---

Q: [Ch07 / Group-By vs Windows] You need each row to show its group's total while keeping all rows. Which construct do you use?
A: `with_columns(pl.col("v").sum().over("key"))`
Extra: `group_by(...).agg` returns one row per group, while `over` copies the result to every member row.

---

Q: [Ch07 / Group-By] Group A is `[10]` and group B is `[20, 20, 20]`. Why does averaging the two group means give the wrong overall mean?
A: It gives each group equal weight, yielding 15 instead of the row-level mean of 17.5.
Extra: Weight each group mean by its count of present values.

---

Q: [Ch07 / Group-By] What must you do if downstream code needs Polars groups in first-appearance order?
A: Pass `maintain_order=True` to `group_by`.
Extra: Without it, group output order is not guaranteed.

---

Q: [Ch07 / Joins] Why can a left join return more rows than its left table?
A: A repeated right key matches one left row several times.
Extra: This fan-out silently inflates sums of left-table values.

---

Q: [Ch07 / Joins] Which join argument makes repeated keys in a lookup table raise an error in an orders-to-customers join?
A: `validate="m:1"`
Extra: Many left rows may share a key, but each key may appear at most once on the right.

---

Q: [Ch07 / Joins] You want the orders that have no matching customer. Which join type answers this directly?
A: An anti join, with orders on the left.
Extra: It returns unmatched left rows only and adds no right-table columns.

---

Q: [Ch07 / Missing Data] Why does replacing nulls with 0 lower the mean of `[10, null, 20]`?
A: The divisor grows from 2 to 3 while the sum stays 30, so the mean falls from 15 to 10.
Extra: Zero is a claim that a value was observed, so use it only when a gap truly means zero.

---

Q: [Ch07 / Missing Data] How do `null` and `NaN` differ when Polars computes a float column's mean?
A: `null` is skipped, while `NaN` is included and makes the mean `NaN`.
Extra: Use `.fill_nan(None)` when `NaN` really means missing.

---

Q: [Ch07 / Missing Data] Filling gaps with the column mean preserves the mean. What statistical side effect must you check?
A: The spread shrinks.
Extra: The filled values add observations with zero deviation from the center, so flag them.

---

Q: [Ch07 / Missing Data] A Polars column is `[1, null, 5]`. Which rows survive `filter(pl.col("x") <= 2)`?
A: Only the row containing 1.
Extra: A null test result is not kept, so `x <= 2` and `x > 2` together need not cover every row.

---

Q: [Ch07 / Missing Data] What does Polars return for the `sum` and `mean` of an all-null float group?
A: The sum is `0.0` and the mean is `null`.
Extra: Check the present-value count so that "no data" is not reported as a real zero total.

---

Q: [Ch07 / Time Zones] A naive timestamp is known to be Manila local time. Which operation attaches that fact without shifting the clock reading?
A: `.dt.replace_time_zone("Asia/Manila")`
Extra: `.dt.convert_time_zone` is for viewing an already zoned moment elsewhere, preserving the instant.

---

Q: [Ch07 / Rolling Windows] Values 10, 20, 30 fall on days 1, 2, 5. What is the trailing 3-day sum on day 5 using Polars' default window closure?
A: 30
Extra: A 3-row window would give 60, because it counts records and ignores the date gap.

---

Q: [Ch07 / Rolling Windows] In a table with several stores, why apply `.over("store")` to a rolling sum?
A: It gives each store a separate history, so a window cannot include another store's rows.
Extra: Sort by store and time first, especially for row-count windows.

---

Q: [Ch07 / Lazy Queries] Why can `scan_csv(...).filter(...).select(...).collect()` read less than an eager read followed by the same steps?
A: The optimizer sees the whole plan and can push row filters and column selection into the scan.
Extra: An intermediate `collect` prevents later steps from pruning that earlier read.

---

Q: [Ch07 / Lazy Queries] When is the optimizer unable to move a filter earlier in a plan?
A: When moving it would change the result, such as across a window or aggregate that needs the removed rows.
Extra: Use `explain()` to see where the filter actually runs, reading the plan bottom-up.

---

Q: [Ch07 / Testable Transforms] Why separate file reading from the transformation function?
A: The transformation can then be tested with tiny in-memory frames.
Extra: This makes edge cases such as empty inputs, nulls, and ties cheap to construct.

---

Q: [Ch07 / Testable Transforms] Should a regression test compare Polars `explain()` text or the collected result frame?
A: The result frame, using `assert_frame_equal`.
Extra: Plan text can change between versions even when behavior does not.

---

Q: [Ch07 / Pandas Indexing] With index labels 0, 1, 2, 3, how do `.loc[0:2]` and `.iloc[0:2]` differ?
A: `.loc` returns three rows (0, 1, 2), while `.iloc` returns two (positions 0, 1).
Extra: Label slices include the stop, and position slices exclude it.

---

Q: [Ch07 / Pandas Alignment] `a` has index `[0, 1]` and `b` has index `[1, 2]`. Which labels in `a + b` contain `NaN`, assuming no missing input values?
A: Labels 0 and 2.
Extra: Series arithmetic aligns by label, so only label 1 has two operands.

---

Q: [Ch07 / Pandas Assignment] You must assign a reordered Series to a column in its current positional order. What must you avoid?
A: Assigning the Series directly, because Pandas realigns it by index label.
Extra: Assign `s.to_numpy()` for deliberate positional placement, after checking the length.

---

Q: [Ch07 / Pandas Copy-on-Write] Why does `df[mask]["col"] = v` leave `df` unchanged under Copy-on-Write?
A: The first indexing step creates a derived object, and the assignment changes only that object.
Extra: Use one indexing operation, `df.loc[mask, "col"] = v`.

---

Q: [Ch07 / Pandas Copy-on-Write] After `b = df`, why does adding a column through `b` also show up in `df`?
A: Both names refer to the same object.
Extra: Copy-on-Write applies to derived objects, not plain assignment. Use `df.copy()` for independence.

---

Q: [Ch07 / Pandas vs Polars Joins] A lookup table has a null key. Why might a Pandas port enrich rows that default Polars leaves unmatched?
A: Pandas `merge` matches null keys to each other, while Polars does not by default.
Extra: Remove null lookup keys before merging if the specification says they never match.

---

Q: [Ch07 / Pandas Group-By] Which `groupby` setting keeps rows with a missing group key in the totals?
A: `dropna=False`
Extra: The default drops those groups without raising an error.

---

Q: [Ch07 / NumPy Hand-Off] Why can `np.std(x)` disagree with a DataFrame's default standard deviation?
A: NumPy defaults to `ddof=0`, while Pandas and Polars default to `ddof=1`.
Extra: Choose `ddof` from the specification, noting that `ddof=1` is undefined for one observation.

---

Q: [Ch07 / NumPy Hand-Off] What shape results from `df[["a"]].to_numpy() - df["b"].to_numpy()` for `n` rows?
A: `(n, n)`
Extra: `(n, 1)` broadcasts against `(n,)` without an error. Use `df["a"]` for row-wise subtraction.

---

Q: [Ch07 / Shipping] Why should a CLI use `main(argv) -> int` and pass `argv` to `parse_args`?
A: Tests can supply arguments directly and inspect the returned exit status.
Extra: With `argv=None` as the default, the installed command still reads the real command line.

---

Q: [Ch07 / Shipping] Write the `pyproject.toml` entry that exposes `main` in `report/cli.py` as the command `station-report`.
A:

```toml
[project.scripts]
station-report = "report.cli:main"
```

Extra: The left side is the command name, and the right side is `module:function`.

---

Q: [Ch07 / Shipping] A command works in the project but raises `ModuleNotFoundError` for a third-party package after clean installation. What is the first thing to check?
A: Whether the package is declared in `[project].dependencies`.
Extra: The development environment can hide an omission because the package is already installed there.

---

Q: [Ch07 / Shipping] You changed code and rebuilt the wheel, but a normal `pip install` keeps the old behavior. What release step was likely missed?
A: Incrementing the package version.
Extra: pip can treat the same installed version as already satisfied and skip it.

---

Q: [Ch07 / Dependencies] When do you need a lock file instead of only version ranges in package metadata?
A: When you must reproduce an exact environment.
Extra: Ranges let users combine your package with others, while a lock records specific resolved versions.

---

Q: [Ch07 / Capstone Contracts] A stage accepts a correctly typed DataFrame. Why must it still validate conditions such as unique `(station_id, day)` pairs?
A: A type annotation does not express constraints on the data's contents.
Extra: Check the contract at the stage boundary, before later stages rely on it.

---

Q: [Ch07 / Rows to Matrix] Why is `height == n_stations * n_days` alone insufficient before reshaping long-form rows?
A: A duplicate station-day pair can offset a missing pair and leave the count correct.
Extra: Check pair uniqueness and full coverage, then sort by station and day.

---

Q: [Ch07 / Matrix Shapes] Values have shape `(stations, days)`. How do you subtract each station's mean across days?
A: `x - x.mean(axis=1, keepdims=True)`
Extra: The `(stations, 1)` result broadcasts across days. Square test data can hide an axis mistake.

---

Q: [Ch07 / Matrix Layout] Why can't `reshape` replace a transpose when swapping station and day axes?
A: `reshape` regroups the same element sequence, while a transpose swaps each element's indices.
Extra: A correct output shape therefore does not prove that row and column labels still match.

---

Q: [Ch07 / Floating Point] Why is `std == 0` an unreliable test for a constant float row?
A: Rounding in the mean can leave a tiny nonzero standard deviation.
Extra: For finite data, test `np.ptp(row) == 0` when you mean exactly identical values.

---

Q: [Ch07 / Performance] A pipeline is slow. What should you measure before editing or increasing concurrency?
A: The time spent in each stage.
Extra: Raise concurrency only if waiting dominates, stay within service limits, and measure again.
