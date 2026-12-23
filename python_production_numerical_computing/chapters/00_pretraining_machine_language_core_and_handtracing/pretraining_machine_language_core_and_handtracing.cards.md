---
deck: Learning::python_production_numerical_computing
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Paths] `hello.py` is on your Desktop, but `python hello.py` says it can't open the file. What causes this?
A: The relative path is resolved from the current working directory, which does not contain `hello.py`.
Extra: Check with `pwd` and then `ls` before changing any code.

---

Q: [Ch00 / Terminal vs REPL] Why does typing `python hello.py` at the `>>>` prompt fail?
A: `>>>` expects Python code, and `python hello.py` is a terminal command.
Extra: Exit the REPL first, then run it at the terminal prompt.

---

Q: [Ch00 / Script vs REPL] You edit a script on screen and rerun it, but the old behavior remains. What should you check first?
A: Whether the edit was saved.
Extra: `python file.py` reads what is on disk, not what is in your editor window.

---

Q: [Ch00 / Script vs REPL] You bind `x = 5` in the REPL, exit, and start a new REPL. What does evaluating `x` do?
A: It raises `NameError`.
Extra: Ending a session discards what it set up, so code you want to keep belongs in a file.

---

Q: [Ch00 / Rebinding] After `a = 10`, `b = a`, `a = 20`, what is `b` and why?
A: `10`, because rebinding `a` moves only `a`'s arrow.
Extra: `b = a` attaches `b` to the object. It does not link `b` to the name `a`.

---

Q: [Ch00 / Binding Order] Why is `x = x + 1` a valid instruction even though it is an impossible equation?
A: The right side is evaluated first using the old object, and then `x` is bound to the result.
Extra: `=` means "bind", while `==` asks whether two values are equal.

---

Q: [Ch00 / Swapping Names] Why does `a = b` followed by `b = a` fail to swap two values?
A: The first line removes `a`'s arrow to its original object, so both names end up on `b`'s original object.
Extra: Keep a third name on the old object first: `temp = a`.

---

Q: [Ch00 / `//` vs `%`] For 137 minutes, which expression gives the minutes left over after all complete hours?
A: `137 % 60`, which is `17`.
Extra: `137 // 60` answers the other question: how many complete hours (`2`).

---

Q: [Ch00 / Wrap-around] It is hour 22 on a 24-hour clock. What expression gives the hour 5 hours later?
A: `(22 + 5) % 24`, which is `3`.
Extra: `% 24` keeps a non-negative whole-hour result between 0 and 23.

---

Q: [Ch00 / Branch Order] With `score = 95`, what goes wrong if `if score >= 50` comes before `elif score >= 90`?
A: The `>= 50` branch runs, and the `>= 90` branch is never reached.
Extra: A chain runs only its first true branch, so test the strictest condition first.

---

Q: [Ch00 / `if` vs `elif`] One number may need both the label "even" and the label "large". Should you use `if`/`elif` or two `if`s?
A: Two separate `if`s.
Extra: `elif` is skipped once an earlier condition in its chain has been true.

---

Q: [Ch00 / Boundary Tests] Which three inputs best check the whole-number rule `temp >= 30`?
A: `29`, `30` and `31`.
Extra: Boundary mistakes such as `>` for `>=` show up at the edge value.

---

Q: [Ch00 / `range`] You need every integer from `a` through `b`, including `b`. What is the `for` header?
A: `for i in range(a, b + 1):`
Extra: `range` excludes its stop value.

---

Q: [Ch00 / `for` vs `while`] Which loop fits "keep doubling until the value exceeds 1000", and what is its condition?
A: `while value <= 1000:`
Extra: A `while` takes the "keep going" condition, the opposite of the "stop" condition.

---

Q: [Ch00 / Maximum] Why start a running maximum at the first value instead of `0`?
A: If all values are negative, starting at `0` returns a maximum that is not in the data.
Extra: This assumes at least one value exists.

---

Q: [Ch00 / Accumulator Placement] What happens to a running sum if `total = 0` is inside the loop body?
A: It resets on every iteration, so only the last value survives.
Extra: Initialize before the loop so the total carries the values already seen.

---

Q: [Ch00 / `return` vs `print`] A function prints its answer but has no `return`. What does `result = f(3)` bind to `result`?
A: `None`.
Extra: `print` shows text on screen, while `return` hands an object to the caller.

---

Q: [Ch00 / `return` in Loops] A summing function has `return total` indented inside its `for` loop. What happens on a non-empty range?
A: It returns after the first iteration with only a partial sum.
Extra: `return` ends the whole call, not just the current iteration.

---

Q: [Ch00 / Local Names] A function receives `n` and runs `n = n + 1`. Why is the caller's name unchanged?
A: The assignment rebinds only the local name in that call's frame.
Extra: The parameter and the caller's name may start on the same object, but they are separate names.

---

Q: [Ch00 / Local Names] `total = 10` is outside a function whose body is `total = total + 1`, with no `global`. What happens when it is called?
A: It raises `UnboundLocalError`.
Extra: Assigning a name anywhere in a function makes it local by default, so the right side reads an unbound local.

---

Q: [Ch00 / Tracebacks] Which part of a traceback should you read first?
A: The last line, which gives the exception type and message.
Extra: Then read the frame just above it and move upward.

---

Q: [Ch00 / Tracebacks] Why might the function that created a bad value be missing from the traceback?
A: It had already returned before the exception was raised.
Extra: The failing line is where the problem surfaced, not necessarily where it began.

---

Q: [Ch00 / `assert`] Why is it useless to copy your program's current output into an `assert` as the expected value?
A: The check would agree with the program even when the program is wrong.
Extra: Get expected values from the specification and hand calculation.

---

Q: [Ch00 / Debugging Routine] You have located a failing line and feel ready to edit it. What should you do first?
A: State a hypothesis about the cause and check it.
Extra: Random edits can hide a crash without fixing the fault.

---

Q: [Ch00 / Environments] `pip install` succeeded, but your script raises `ModuleNotFoundError`. What should you check first?
A: Which interpreter is running the script, using `sys.executable`.
Extra: Packages belong to one environment, and the `(.venv)` label alone is not proof.

---

Q: [Ch00 / `pip`] Why prefer `python -m pip install <name>` to a bare `pip install <name>`?
A: It runs the `pip` that belongs to that `python`.
Extra: A bare `pip` command may point to a different installation.

---

Q: [Ch00 / Name Shadowing] Your script does `import random`, but `random.randint` is reported missing. Which filename mistake would cause this?
A: A file of your own named `random.py`.
Extra: It is found before the standard module, although modules built into the interpreter are not shadowed this way.

---

Q: [Ch00 / Bit Interpretation] The byte `11111111` is what value as `uint8`, and what value as `int8`?
A: `255` as `uint8` and `-1` as `int8`.
Extra: The type decides what the same bit pattern means.

---

Q: [Ch00 / Overflow] In wrapping `uint8` arithmetic, what is `250 + 10`?
A: `4`.
Extra: The true result, 260, wraps by 256; Python's own `int` would grow instead.

---

Q: [Ch00 / Floats] Why is `0.1 + 0.2 == 0.3` false in Python?
A: The values are stored as rounded binary approximations, and the rounded sum differs from the stored `0.3`.
Extra: Compare computed floats with a tolerance, such as `math.isclose`.

---

Q: [Ch00 / Tolerance] Why does `math.isclose(1e-12, 0.0)` return `False` with its default settings?
A: The default tolerance is only relative, so it becomes tiny when the values are near zero.
Extra: Set `abs_tol` to a difference that is negligible for your problem.

---

Q: [Ch00 / Row-Major] In a grid of shape `(3, 5)`, what is the row-major position of address `(2, 1)`?
A: `11`, from `2 * 5 + 1`.
Extra: Each skipped row costs `n_cols` boxes, not `n_rows`.

---

Q: [Ch00 / Row-Major Inverse] In a grid of shape `(3, 5)`, what address is at row-major position `13`?
A: `(2, 3)`.
Extra: `row = 13 // 5` and `col = 13 % 5`.

---

Q: [Ch00 / Index Bounds] In shape `(3, 4)`, why is using the position formula on address `(0, 5)` dangerous?
A: It gives position `5`, silently selecting cell `(1, 1)`.
Extra: The arithmetic does not check that `0 <= col < n_cols`.

---

Q: [Ch00 / Row vs Column Order] Which cells sit next to each other in column-major order: horizontal or vertical neighbours?
A: Vertical neighbours.
Extra: Columns are laid end to end, so `position = col * n_rows + row`.

---

Q: [Ch00 / Spread] Why can't the average of the raw deviations from the mean measure spread?
A: Positive and negative deviations cancel to zero.
Extra: Standard deviation squares them first; floating-point results may be only approximately zero.

---

Q: [Ch00 / Spread] `[5, 5, 5]` and `[0, 5, 10]` share a mean. Which statistic separates them?
A: The standard deviation: zero for the first and positive for the second.
Extra: SD is zero only when all values are equal.

---

Q: [Ch00 / Outliers] Why is the mean of `[10, 10, 10, 10, 110]` a poor picture of a typical value?
A: The single extreme value pulls the mean up to `30`.
Extra: Every value contributes to the sum, so one large value can move the center far.

---

Q: [Ch00 / Step Counts] For input size `n`, why do two nested loops over `range(n)` give quadratic work?
A: The inner loop's `n` steps repeat for each of the outer loop's `n` iterations.
Extra: Loops placed one after another add their counts instead.

---

Q: [Ch00 / Step Counts] An outer loop runs `n` times and its inner loop always runs `10` times. How does the work grow?
A: Linearly (`10n` steps).
Extra: Nesting alone does not make work quadratic; both limits must grow with `n`.

---

Q: [Ch00 / Hidden Work] Why can one loop over `values` be quadratic if each iteration calls `sum(values)`?
A: Each call visits all `n` values, and it is called `n` times.
Extra: One source line can hide many basic operations.

---

Q: [Ch00 / Counts vs Time] Can a quadratic method run faster than a linear one?
A: Yes, on small enough inputs it can.
Extra: Step counts describe growth, not seconds.

---

Q: [Ch00 / Termination] For which positive whole numbers does `while n != 0: n = n - 2` never stop?
A: Odd numbers.
Extra: Progress toward a value is not enough if the loop can jump past it.

---

Q: [Ch00 / Testing] Your function passes all its `assert` checks. What can you conclude?
A: No failure was found in the tested cases.
Extra: Untested boundaries and unequal shapes can still break it.
