---
deck: Learning::python_production_numerical_computing
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Signatures: default timing] What does `f()` return, and why?

```python
n = 1
def f(x=n):
    return x
n = 2
```

A: `1`, because the default was evaluated when `def` ran.

Extra: A body that reads the global `n` directly would instead see its value at call time.

---

Q: [Ch02 / Signatures: mutable defaults] Why can `add(2)` return `[1, 2]` after an earlier `add(1)`, if `add` is declared with `items=[]` and appends to it?

A: Both calls use the one list created when `def` ran.

Extra: Use `items=None` and create the list inside the body.

---

Q: [Ch02 / Signatures: `None` check] A function appends to the caller's `items`, defaulting to `None`. Why is `if items is None:` correct but `if not items:` wrong?

A: `not items` is also true for a caller's empty list, so that list gets replaced and never receives the item.

Extra: "Missing" and "empty" are different states.

---

Q: [Ch02 / Signatures: keyword-only] You are designing `resize(width, height, keep_ratio)`, and calls like `resize(800, 600, True)` are unclear. How do you force callers to name the flag?

A: `def resize(width, height, *, keep_ratio):`

Extra: Every parameter after a bare `*` must be passed by keyword.

---

Q: [Ch02 / Signatures: unpacking] Given `def count(*args): return len(args)` and `xs = [4, 5, 6]`, why do `count(xs)` and `count(*xs)` differ?

A: `count(xs)` passes one list and returns `1`. `count(*xs)` passes three items and returns `3`.

Extra: `*` collects in a definition and spreads in a call.

---

Q: [Ch02 / Signatures: `**kwargs`] A function reads options from `**kwargs` with `.get("timeout", 10)`. A caller writes `timout=60`. What happens?

A: No error from the call itself. The function silently uses `10`.

Extra: An explicit keyword-only parameter would reject the misspelled name with `TypeError`.

---

Q: [Ch02 / Type hints: runtime] `def double(x: int) -> int: return x * 2` is called as `double("ab")`. What happens at run time?

A: It returns `"abab"` with no error.

Extra: Python does not enforce hints. A static checker reports the call only if it checks that code.

---

Q: [Ch02 / Type hints: omittable vs `None`] How does `x: int | None` differ from `x: int = 0` for a caller?

A: `int | None` still requires an argument but allows `None`. `= 0` lets the caller leave it out.

Extra: A default controls omission, while the type controls which values fit.

---

Q: [Ch02 / Type hints: narrowing] `name` is `str | None`. Why does a checker accept `name.upper()` after `if name is None: return ""`?

A: The `None` case has already left the function, so `name` is narrowed to `str`.

Extra: Without the guard, the checker must consider every value the hint allows.

---

Q: [Ch02 / Type hints: limits] A function takes `flat: list[float]`, `n_rows: int` and `n_cols: int`, and mypy passes. Why do you still need a runtime shape check?

A: These types cannot express that the dimensions are positive and that `n_rows * n_cols == len(flat)`.

Extra: Static types describe kinds of values, and your code must enforce this relationship.

---

Q: [Ch02 / Exceptions: `else`] Why put success-only code in `else` instead of at the end of the `try` block?

A: So the `except` clauses cannot accidentally catch errors raised by that later code.

Extra: Keep `try` limited to the step whose failure you intend to handle.

---

Q: [Ch02 / Exceptions: `finally`] A `try` block executes `return result`, and the statement has a `finally` clause. Does the cleanup run?

A: Yes. `finally` runs before the function actually returns.

Extra: `else` is skipped in this case because `try` did not finish by falling through.

---

Q: [Ch02 / Exceptions: chaining] When translating a parsing `ValueError` into a clearer `ValueError`, why add `from err`?

A: It records the original exception as the direct cause of the new one.

Extra: The traceback then shows both the low-level failure and your boundary message.

---

Q: [Ch02 / Exceptions: `assert` vs `raise`] Why should invalid user input be rejected with `if ...: raise ValueError(...)` rather than `assert`?

A: Assertions can be disabled, which would remove the input check.

Extra: `python -O` disables them. Reserve `assert` for your own assumptions and test expectations.

---

Q: [Ch02 / Exceptions: coordinates] In a flat 2×3 grid, why is checking `0 <= row * 3 + col < 6` not enough for `(0, 4)`?

A: It gives valid position `4`, but column `4` does not exist, so it silently reads another row.

Extra: Check `row` and `col` separately before computing the position.

---

Q: [Ch02 / Decorators: timing] What is printed if you only define these, without calling `f`?

```python
def deco(func):
    print("A")
    def wrapper():
        print("B")
        return func()
    return wrapper

@deco
def f():
    print("C")
```

A: Only `A`.

Extra: `@deco` runs `f = deco(f)` at definition time, while the wrapper body waits for a call.

---

Q: [Ch02 / Closures: late binding] After `fs = [lambda: i for i in range(3)]`, why does `fs[0]()` return `2`?

A: The lambdas share a live link to `i`, whose final value is `2`.

Extra: `lambda i=i: i` keeps each value because defaults are evaluated at definition time.

---

Q: [Ch02 / Closures: `nonlocal`] Why does `calls += 1` inside a wrapper need `nonlocal calls`, when `seen.append(x)` on a captured list does not?

A: `+=` assigns to the name `calls`, while `.append` only mutates the object that `seen` refers to.

Extra: Without `nonlocal`, `calls` is local and the increment raises `UnboundLocalError`.

---

Q: [Ch02 / Decorators: return value] A function returns `42` before decoration and `None` afterwards. What is the first wrapper bug to check?

A: The wrapper calls `func(*args, **kwargs)` but does not return its result.

Extra: A wrapper replaces the original name, so it must pass the result back.

---

Q: [Ch02 / Decorators: metadata] After decorating `load`, `load.__name__` shows `"wrapper"`. What fixes it?

A: Put `@functools.wraps(func)` on the inner wrapper.

Extra: It also carries over metadata such as the docstring.

---

Q: [Ch02 / Imports: first load] `main.py` executes `import helper` twice, and `helper.py` has a top-level `print`. Why is there only one line of output?

A: The second import reuses the module stored in `sys.modules`.

Extra: The first import runs the whole top level of the file.

---

Q: [Ch02 / Imports: main guard] Why does code under `if __name__ == "__main__":` in `tool.py` run with `python tool.py` but not with `import tool`?

A: The launched file is named `"__main__"`, while the imported module is named `"tool"`.

Extra: The guard separates script actions from reusable definitions.

---

Q: [Ch02 / Imports: shadowing] You add your own `random.py` beside `main.py`, and then `random.randint` fails with `AttributeError`. Why?

A: `import random` found your file before the standard-library module.

Extra: Rename your file. Running a script puts its folder early in the import search list.

---

Q: [Ch02 / Packaging: environments] `pip install -e .` succeeds, but `python` raises `ModuleNotFoundError` for your package. What should you suspect first?

A: `pip` installed it into a different environment from the one `python` is using.

Extra: `python -m pip install -e .` ties the install to that interpreter.

---

Q: [Ch02 / Packaging: editable installs] Which change calls for reinstalling an editable project: editing a function body or editing `pyproject.toml`?

A: Editing `pyproject.toml`.

Extra: Source edits are picked up on the next run, while project settings are applied at install time.

---

Q: [Ch02 / Packaging: `src` layout] Why is it useful that code under `src/` normally cannot be imported from the project root before installation?

A: A successful import is then less likely to hide a missing or broken install.

Extra: Inspect the package's `__file__` to confirm where the import came from.

---

Q: [Ch02 / pytest: false pass] Why does a test containing only `total([1, 2]) == 6` pass?

A: The comparison's `False` result is discarded and no exception is raised.

Extra: Write `assert total([1, 2]) == expected`.

---

Q: [Ch02 / pytest: seeing failure] A newly written test passes immediately against existing code. How do you check that it can detect the bug it targets?

A: Temporarily introduce that bug and confirm that the test fails.

Extra: A test that stays green is not protecting the intended behavior.

---

Q: [Ch02 / pytest: exception type] Why is `pytest.raises(Exception)` weak for a spec that requires `ValueError` on bad input?

A: An unrelated error, such as a `TypeError` from a bug, would also pass.

Extra: Expect the specific exception that the contract promises.

---

Q: [Ch02 / pytest: input mutation] A spec says `normalize(data)` must not change `data`. What should the test compare after the call?

A: `data` against a copy taken before the call.

Extra: `before = data` is only another name for the same list; nested data may need `copy.deepcopy`.

---

Q: [Ch02 / Test design: parametrize vs fixture] Several tests need the same setup, not different input rows. Should you use `parametrize` or a fixture?

A: A fixture.

Extra: A fixture supplies setup, while `parametrize` runs one test body over several cases.

---

Q: [Ch02 / Test design: isolation] Why can a list returned by a default fixture be safely mutated in one test, when a module-level list cannot?

A: The fixture runs again for each test that requests it, while the module-level list persists between tests.

Extra: This assumes the fixture creates a new list rather than returning shared state.

---

Q: [Ch02 / Test design: floats] Why should a test of computed `0.1 + 0.2` compare with `pytest.approx(0.3)`?

A: Binary floating-point rounding makes the computed value slightly different from `0.3`.

Extra: `approx` allows a small tolerance instead of requiring exact equality.

---

Q: [Ch02 / Build: stubs] Why create function stubs before running your first tests?

A: So the tests can import the functions and fail on missing behavior, not on missing names.

Extra: Seeing the expected failure confirms that the test reaches the unfinished code.

---

Q: [Ch02 / Build: expected values] Why should you not copy your program's output into a test's expected value?

A: The test would treat any existing bug as correct behavior.

Extra: Work the value out from the spec, independently of the code under test.

---

Q: [Ch02 / Build: discriminating cases] Why is a 2×3 grid better than a 3×3 grid for testing row-major indexing?

A: It can expose a wrong `row * n_rows + col`, which gives the right answer when rows equal columns.

Extra: At `(1, 0)` in the 2×3 grid, the correct position is `3` but the wrong formula gives `2`.

---

Q: [Ch02 / Build: three gates] pytest, mypy and Ruff all pass. What should you still check against the spec?

A: Whether any rule has no test.

Extra: Passing gates cover only what each tool actually checks.
