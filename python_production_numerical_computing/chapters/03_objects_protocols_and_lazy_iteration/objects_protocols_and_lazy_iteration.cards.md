---
deck: Learning::python_production_numerical_computing
tags: [weave, ch03]
status: draft
---

Q: [Ch03 Classes / Method binding] `c` is a `Counter` instance. What explicit class-level call is `c.add(3)` equivalent to?
A: `Counter.add(c, 3)`
Extra: `self` receives the instance on which the method was called, not the class.

---

Q: [Ch03 Classes / Shared state] `seen = []` sits in a class body. Why does `a.seen.append(1)` also show up in `b.seen`?
A: The class body ran once, creating one list that both instances reach through the class.
Extra: Create `self.seen = []` in `__init__` when each instance needs its own list.

---

Q: [Ch03 Classes / Function vs class] You need to convert Celsius to Fahrenheit and remember nothing between calls. Class or function?
A: A function.
Extra: With no state or settings to hold, a class adds structure without a job.

---

Q: [Ch03 Invariants / Failed operations] Why must a method validate a new balance before assigning it?
A: If it assigns first and then raises, the invalid balance stays in the object.
Extra: An invariant must hold after failed public operations too.

---

Q: [Ch03 Properties / Setter recursion] Why does `self.x = value` inside the `x` setter raise `RecursionError`?
A: The assignment calls the same setter again.
Extra: Store the value in the backing attribute, `self._x`.

---

Q: [Ch03 Properties / Construction] A setter rejects negative `price`. Should `__init__` assign `self.price` or `self._price`?
A: `self.price`
Extra: Construction and later updates then pass through the same rule.

---

Q: [Ch03 Invariants / Leaking internals] A `names` property returns the internal list `self._names`, which must stay unique. How can this break?
A: A caller can append a duplicate directly, bypassing your checks.
Extra: Return a copy or a tuple; either one is still shallow if the items are mutable.

---

Q: [Ch03 Dunders / Equality and hashing] You add `__eq__` to `Point`, and `{Point(1, 2)}` now raises `TypeError`. Why?
A: Defining `__eq__` without `__hash__` sets `__hash__` to `None`.
Extra: Add a `__hash__` built from the same unchanging values that equality compares.

---

Q: [Ch03 Dunders / Hash contract] Why must two equal objects have equal hashes?
A: Sets and dicts use the hash to decide where to look before checking equality.
Extra: The reverse is not required: unequal objects may share a hash.

---

Q: [Ch03 Dunders / Mutable keys] An object is in a set, then you change a field used by its `__hash__`. What can happen to `obj in s`?
A: It can return `False`, although the object is still stored in the set.
Extra: The set placed it using the old hash, while lookup uses the new one.

---

Q: [Ch03 Dunders / is vs ==] `a = [1]` and `b = [1]`. How do the results of `a == b` and `a is b` differ?
A: `a == b` is `True` (equal value); `a is b` is `False` (different objects).
Extra: A class without its own `__eq__` falls back to identity for `==`.

---

Q: [Ch03 Dunders / Subscripting] What key does `__getitem__` receive for `grid[1, 2]`?
A: The single tuple `(1, 2)`.
Extra: The method should check the key's shape before unpacking it.

---

Q: [Ch03 Dunders / Membership fallback] A class defines `__iter__` but no `__contains__`. How does `v in obj` work?
A: Python iterates over `obj`, looking for a match.
Extra: On a one-shot iterator, the membership test consumes items.

---

Q: [Ch03 Dataclasses / Per-instance defaults] Why does `field(default_factory=list)` give each object its own list?
A: `list` is called afresh for each construction that omits the argument.
Extra: A bare `items: list[str] = []` is rejected with `ValueError` when the class is defined.

---

Q: [Ch03 Dataclasses / Factory vs result] What is wrong with `field(default_factory=list())`?
A: It passes a list object where a callable such as `list` is required.
Extra: Construction that relies on the default raises `TypeError`.

---

Q: [Ch03 Dataclasses / Field detection] In a dataclass body, how do `limit: int = 5` and `limit = 5` differ?
A: The annotated one is a field; the unannotated one is only a class attribute.
Extra: Only fields appear in the generated `__init__`, `__repr__`, and equality.

---

Q: [Ch03 Dataclasses / Shallow freeze] A frozen record has `tags: list[str]`. Which fails: `r.tags = []` or `r.tags.append("x")`?
A: Only `r.tags = []` fails.
Extra: Freezing blocks rebinding the field, not mutation of the object it refers to.

---

Q: [Ch03 Dataclasses / Frozen keys] A `frozen=True` dataclass with a list field is used as a dict key. What happens?
A: `TypeError`, because hashing the fields reaches an unhashable list.
Extra: A tuple of hashable values works as an immutable alternative.

---

Q: [Ch03 Dataclasses / Type identity] `User` and `Product` are separate dataclasses, each with only `id: int`. Is `User(1) == Product(1)`?
A: `False`
Extra: Generated equality requires the identical class as well as equal fields.

---

Q: [Ch03 Dataclasses / Outside data] A JSON field declared as `int` arrives as text. Why is constructing the dataclass not enough protection?
A: Annotations are not checked at run time, so the string is accepted.
Extra: Validate outside input first, then construct the record.

---

Q: [Ch03 Inheritance / Method lookup] A parent method calls `self.render()`. It runs on a `Child` that overrides `render`. Which version executes?
A: `Child.render`
Extra: Lookup starts at the object's class, even from inside parent code.

---

Q: [Ch03 Inheritance / Parent setup] `Child.__init__` omits `super().__init__(...)`. What is lost?
A: The parent's initialization, including its state and checks.
Extra: Overriding `__init__` does not run the parent's version automatically.

---

Q: [Ch03 Domain errors / Clause order] `except AppError` comes before `except NotFoundError`, a subclass of it. What goes wrong?
A: The `NotFoundError` clause is unreachable.
Extra: Clauses are checked in order, and a parent clause also matches its descendants.

---

Q: [Ch03 Design / Composition vs inheritance] A class wants to reuse a list's storage but must forbid some list operations. Inherit or compose?
A: Compose: hold the list and expose only the allowed operations.
Extra: A child that breaks a parent's promise fails the stand-in test.

---

Q: [Ch03 Grids / Silent indexing] A flat 3×4 grid uses `row * 4 + col` with no bounds check. Which cell does `(0, 5)` actually access?
A: Cell `(1, 1)`, with no error.
Extra: Check row and column separately; a valid flat index does not prove valid coordinates.

---

Q: [Ch03 Protocols / Structural typing] Must a class inherit from a `Protocol` to be passed where that protocol is expected?
A: No. A compatible shape is enough.
Extra: The type checker compares the required members and their signatures.

---

Q: [Ch03 Protocols / Runtime check] A `runtime_checkable` protocol requires `load(path)`, but a class defines `load()` with no parameter. What does `isinstance` report?
A: `True`
Extra: The runtime check looks for member presence, not signatures.

---

Q: [Ch03 Protocols / Test doubles] A function depends on a `Sender` protocol. How can you test it without sending real messages?
A: Pass in a fake with the same shape that records the calls.
Extra: Injection through an argument lets the test replace the real part.

---

Q: [Ch03 Protocols / Limits of typing] Why can a type checker accept code that passes `(col, row)` where `(row, col)` is expected?
A: Both values are `int`, so the types still match.
Extra: Tests must check meaning that the type signature does not express.

---

Q: [Ch03 Generators / Deferred execution] A generator function begins with `print("start")`. What prints when you only call it?
A: Nothing.
Extra: The call creates a generator object; the body starts when an item is first requested.

---

Q: [Ch03 Generators / Demand order] Normal function `consume` loops over `evens(numbers())`, where the two inner functions are generators. In what order do the three bodies start?
A: `consume`, then `evens`, then `numbers`.
Extra: Each stage runs only when the stage downstream asks for an item.

---

Q: [Ch03 Generators / Single pass] `g = (n for n in [1, 2, 3])`. What do two successive `sum(g)` calls return?
A: `6`, then `0`.
Extra: The first call exhausts the generator, and its position cannot move backward.

---

Q: [Ch03 Generators / Memory boundary] Why does adding `sorted()` to a streaming pipeline make memory grow with the input size?
A: Sorting must collect all items before it can return the result.
Extra: Low memory use depends on no stage retaining the whole stream.

---

Q: [Ch03 Context managers / Exception path] In `@contextmanager`, why put cleanup in `finally` around `yield`?
A: An exception from the `with` body is raised at `yield`, and `finally` still runs the cleanup.
Extra: Code placed plainly after `yield` is skipped when that exception propagates.

---

Q: [Ch03 Context managers / Failed entry] `__enter__` acquires one resource, then raises while acquiring a second. Will this manager's `__exit__` release the first?
A: No.
Extra: `__enter__` must clean up its own partial work before letting the error escape.

---

Q: [Ch03 Context managers / Lazy escape] A function returns `(line.strip() for line in f)` from inside `with open(path) as f`. What happens on consumption?
A: `ValueError`, because the file is already closed.
Extra: Consume inside the block, or make the whole function a generator that yields within it.

---

Q: [Ch03 Context managers / Cleanup order] In `with A() as a, B() as b:`, which manager exits first?
A: `B`
Extra: Cleanup reverses setup because later resources may depend on earlier ones.

---

Q: [Ch03 Context managers / finally vs except] You must roll back only when the body fails. Which construct fits around `yield`?
A: `except BaseException:`, roll back, then `raise`.
Extra: `finally` also runs on success; a bare `raise` keeps the failure travelling.

---

Q: [Ch03 Context managers / Snapshot depth] A rollback saves `list(grid)` for a list of lists. Why can a cell edit survive the rollback?
A: The snapshot shares the inner row lists with the live grid.
Extra: Copy every mutable level that the body may change.

---

Q: [Ch03 Context managers / Guarantee boundary] Why can't a `with` block guarantee cleanup when the process is force-killed?
A: Python never regains control to run `__exit__`.
Extra: State that must survive a crash needs a recovery mechanism beyond the context manager.

---

Q: [Ch03 Pipeline / Stateful reuse] Why can reusing one deduplication rule across two runs drop valid records in the second?
A: It still remembers records from the first run.
Extra: Create a fresh rule for each run unless the memory is meant to carry over.

---

Q: [Ch03 Pipeline / Rule order] Input is `6`. How do "keep values above 10, then double" and "double, then keep values above 10" differ?
A: The first drops it; the second outputs `12`.
Extra: Rule order is part of the pipeline's behavior and should be tested.

---

Q: [Ch03 Pipeline / Grid tests] Why can a square-grid test miss the bug `row * n_rows + col`?
A: `n_rows` equals `n_cols`, so the wrong formula gives the right index.
Extra: Test with a non-square grid; the stride is `n_cols`.

---

Q: [Ch03 Pipeline / Choosing a rule's form] A filter rule needs a configurable threshold and must fit a shared rule protocol. What form fits?
A: A small class that stores the threshold and implements the protocol's method.
Extra: A rule with no settings or memory can usually remain a function.
