---
deck: Learning::python_production_numerical_computing
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Lists: in-place methods] After `scores = [3, 1, 2]` and `ranked = scores.sort()`, what do `ranked` and `scores` hold?
A: `ranked` is `None`; `scores` is `[1, 2, 3]`.
Extra: `sort()` reorders the existing list and returns nothing useful. Use `sorted(scores)` when you need a new list.

---

Q: [Ch1 / Lists: removal] For `q = [10, 20, 30]`, how do `q.pop(1)` and `q.remove(1)` differ?
A: `pop(1)` removes and returns `20` (by position). `remove(1)` searches for the value `1` and raises `ValueError`.
Extra: `pop` takes an index, while `remove` takes a value and deletes only its first match.

---

Q: [Ch1 / Slices: clipping] With `items = [1, 2, 3]`, why does `items[10]` fail while `items[10:12]` does not?
A: Indexing demands one existing element (`IndexError`). Slicing clips to the available range and returns `[]`.
Extra: Silent clipping can hide short data, so check the length when the shape matters.

---

Q: [Ch1 / Slices: last n] A "last `n` lines" function returns `log[-n:]`. What goes wrong when `n == 0`?
A: It returns the whole list, because `-0` is `0`, giving `log[0:]`.
Extra: `log[max(len(log) - n, 0):]` handles zero and also `n` larger than the list.

---

Q: [Ch1 / Lists: cost] Why does repeatedly calling `pop(0)` on a large list become slow?
A: Each call shifts every remaining element one position toward the front.
Extra: `pop()` at the back needs no shifting.

---

Q: [Ch1 / Aliasing: mutate vs rebind] Start with `a = [1]; b = a`. What is `a` after `b += [2]`, compared with after `b = b + [2]`?
A: After `+=`, `a` is `[1, 2]`. After `b = b + [2]`, `a` stays `[1]`.
Extra: For lists, `+=` mutates the shared object; `b + [2]` builds a new one and rebinds only `b`.

---

Q: [Ch1 / Aliasing: nested lists] After `grid = [[0] * 3] * 3` and `grid[0][0] = 1`, what is `grid`?
A: `[[1, 0, 0], [1, 0, 0], [1, 0, 0]]`
Extra: The outer `*` repeats references to one row. The inner `[0] * 3` is safe here because integers are immutable.

---

Q: [Ch1 / Copies: shallow] Given `old = [["a"]]` and `new = old.copy()`, which changes `old`: `new[0].append("x")` or `new[0] = ["x"]`?
A: Only `new[0].append("x")`.
Extra: Appending mutates the shared inner list; assigning to `new[0]` rebinds a slot in the new outer list.

---

Q: [Ch1 / Copies: deep, shared structure] With `row = [0]`, `x = [row, row]` and `y = copy.deepcopy(x)`, what are `y` and `x` after `y[0].append(1)`?
A: `y` is `[[0, 1], [0, 1]]`; `x` is still `[[0], [0]]`.
Extra: A deep copy makes a new inner list but preserves the fact that both slots share it.

---

Q: [Ch1 / Strings: immutability] Why does a line containing only `name.strip()` leave `name` unchanged?
A: Strings cannot be modified, so `strip` returns a result that was thrown away.
Extra: Keep it with `name = name.strip()`.

---

Q: [Ch1 / Unpacking: separators] What happens with `name, score = "Cruz, Jr.,90".split(",")`, and why?
A: `ValueError`: the two separators produce three pieces for two names.
Extra: A separator inside a value breaks a plain `split`. When only the last comma separates fields, `rsplit(",", 1)` works.

---

Q: [Ch1 / Strings: empty input] How do `"".split(",")` and `"".split()` differ?
A: `"".split(",")` gives `[""]`; `"".split()` gives `[]`.
Extra: With an explicit separator, an empty line still produces one piece.

---

Q: [Ch1 / Tuples: mutability] For `record = ("Ana", [80])`, why is `record[1].append(90)` allowed but `record[1] = [90]` not?
A: The first mutates the list; the second tries to replace a reference held by the tuple.
Extra: A tuple fixes which objects it holds, not what is inside them.

---

Q: [Ch1 / Dicts: choosing the shape] For "which residents are in each ward", what are the key and the starting value?
A: Key: the ward. Starting value: `[]`.
Extra: "Which ones" collects items; "how many" would start at `0`.

---

Q: [Ch1 / Dicts: counting] Why does `counts[x] = counts.get(x) + 1` fail the first time a new `x` appears?
A: `get` returns `None` for a missing key, and `None + 1` raises `TypeError`.
Extra: `counts.get(x, 0)` supplies the starting count.

---

Q: [Ch1 / Dicts: grouping] Why can a loop running `groups.get(key, []).append(item)` leave `groups` empty?
A: For a missing key, `get` returns a temporary list without storing it in the dictionary.
Extra: Store `groups[key] = []` first, then append to `groups[key]`.

---

Q: [Ch1 / Dicts: shared values] After `groups = dict.fromkeys(["A", "B"], [])` and `groups["A"].append(1)`, what is `groups["B"]`?
A: `[1]`
Extra: `fromkeys` gives every key the same list object, another form of aliasing.

---

Q: [Ch1 / Dicts: invariant check] What single assertion can detect records lost or duplicated while grouping `pairs` into `groups`?
A: `assert sum(len(v) for v in groups.values()) == len(pairs)`
Extra: It checks totals only; an item placed under the wrong key would still pass.

---

Q: [Ch1 / Sets: hashing] Why does average set membership cost stay roughly flat as the set grows?
A: The value's hash leads to a starting slot, so Python need not scan all elements.
Extra: This is an average-case property; a list `in` check is linear.

---

Q: [Ch1 / Sets: hashability] Why can't a list be stored in a set?
A: A list is mutable and unhashable; a hash based on its contents could stop being valid after a change.
Extra: A tuple works only if everything inside it is also hashable.

---

Q: [Ch1 / Sets: choosing by cost] You must check 10,000 IDs against a list of 1,000,000 blocked IDs. What change pays off?
A: Build `blocked = set(blocked_list)` once, before the loop, and test against it.
Extra: Building the set inside the loop would repeat a linear cost 10,000 times.

---

Q: [Ch1 / Sets: equality] What is `len({1, True, 1.0})`?
A: `1`
Extra: All three compare equal and hash alike, so the set treats them as one value.

---

Q: [Ch1 / Iteration: zip] Two lists should have equal length but one is short. How do `zip(a, b)` and `zip(a, b, strict=True)` differ?
A: Plain `zip` silently drops the extras; `strict=True` raises `ValueError`.
Extra: `strict` requires Python 3.10 or later.

---

Q: [Ch1 / Iteration: neighbors] How would you test in one expression that `items` never decreases?
A: `all(a <= b for a, b in zip(items, items[1:]))`
Extra: `strict=True` would be wrong here because the slice is intentionally one item shorter.

---

Q: [Ch1 / Sorting: key functions] Why pass `key=f` to `sorted`, not `key=f()`?
A: `sorted` needs the function itself so it can call it on each item; `f()` calls it immediately.
Extra: `f()` is valid only if `f` is meant to build and return the key function.

---

Q: [Ch1 / Sorting: mixed directions] Why use `key=lambda r: (-r[1], r[0])` instead of adding `reverse=True`, for score high to low and name A to Z?
A: `reverse=True` would reverse both criteria; negation reverses only the numeric score.
Extra: Tuple keys compare left to right, so the name matters only when scores tie.

---

Q: [Ch1 / Generators: exhaustion] After `g = (x * x for x in range(3))`, what do two successive `sum(g)` calls return?
A: `5`, then `0`.
Extra: A generator only moves forward. Use a list if you need a second pass.

---

Q: [Ch1 / Comprehensions: filter vs choose] How do you replace negative values with `0` while keeping the list's length?
A: `[x if x >= 0 else 0 for x in xs]`
Extra: A conditional before `for` chooses a value; an `if` after `for` removes items.

---

Q: [Ch1 / Comprehensions: grids] Write a 2-row, 3-column zero grid whose rows are independent.
A: `[[0 for c in range(3)] for r in range(2)]`
Extra: The inner comprehension runs again for each row, creating a new list every time.

---

Q: [Ch1 / Log summarizer: files vs strings] A parser works with `for line in f:`. A test passes a multiline string instead. What does the loop receive?
A: Single characters, not lines.
Extra: Use `text.splitlines()` to test the parser with a string.

---

Q: [Ch1 / Log summarizer: blank lines] Why does `if line == "": continue` fail to skip a blank line in the middle of a file?
A: The line is `"\n"`, not `""`.
Extra: `if not line.strip(): continue` also skips lines containing only spaces.

---

Q: [Ch1 / Log summarizer: newline] For `line = "ward1,OK\n"`, why is `line.split(",")[1] == "OK"` false?
A: The last field is `"OK\n"`; `split(",")` keeps the newline.
Extra: Strip the line before splitting.

---

Q: [Ch1 / Log summarizer: aggregation] When computing a mean per service from a huge file, what should you keep for each service?
A: A running total and a count.
Extra: Memory then grows with the number of services rather than the number of lines.
