## Writing Functions from a Blank File

### Advance Organizer

**Goal.** Turn a plain-English specification ("spec": a description of what the code must do) into a working function, starting from an empty file.

**Prerequisite refreshers**

- **Reading short programs:** you can follow variables, `if` statements, loops and function calls line by line and say what each does.
- **Running code:** you can execute a Python file or notebook cell and see its output or error message.

**When this procedure applies:** whenever you know *what* an answer should be for small inputs but have no code yet. Later machine learning algorithms in this course are built this way. All code here is Python 3 with no extra libraries.

**Vocabulary**

| Term | Meaning | Example |
| --- | --- | --- |
| Function contract | The promise: what goes in, what comes out, what must be true of the inputs | "Give me a non-empty list of numbers, I give back one number" |
| Parameter / argument | The name in the definition / the actual value passed in a call | `values` / `[4, 8, 6]` |
| Return value | The object a call hands back to the code that called it | `6.0` |
| `None` | Python's "no value"; a function with no `return` hands this back |  |
| List | An ordered collection of items | `[4, 8, 6]` |
| Index | An item's position, counted from **0** | `values[0]` is `4` |
| Accumulator | A variable that builds up a result across loop passes | a running total |
| `assert` | A statement that stops the program if a condition is false | `assert 2 + 2 == 4` |
| Hand-trace | Executing code yourself, writing down each variable's value | a table on paper |

---

> [!question] Entry Prediction  
> What appears on screen when this runs? Commit to an answer before opening the key.
>
> 
>
```python
def add(a, b):
    print(a + b)

total = add(2, 3)
print(total + 1)
```

> [!check]- Answer & Why  
> It prints `5`, then crashes: `TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'`.
>
> `print` shows `5` to a human. It gives nothing back to the program. `add` has no `return`, so `total` is `None`, and `None + 1` is meaningless. Replace `print(a + b)` with `return a + b` and the script prints `6`.

> [!warning] Misconception: "`print` and `return` are interchangeable"  
> They send a value to different places. `return` also **ends the function immediately**. `print` does not.

```mermaid
flowchart LR
    C["Caller: total = add(2, 3)"] -->|"arguments 2 and 3"| F["Function body"]
    F -->|"return: value goes back"| C
    F -->|"print: text goes out"| S["Screen: a human reads it"]
```

---

### Conceptual Why + Worked Example

#### The procedure

```mermaid
flowchart TD
    A[Plain-English spec] --> B[Step 1: write the contract]
    B --> C[Step 2: solve small cases by hand]
    C --> D[Step 3: write the code]
    D --> E[Step 4: hand-trace the code]
    E --> F{Trace matches hand answer?}
    F -- no --> D
    F -- yes --> G[Step 5: run asserts]
    G --> H{Error?}
    H -- yes --> E
    H -- no --> I[Correct for the tested cases]
```

**Spec:** "Given some temperature readings, give me their average."

#### Step 1: Write the contract

| Question | Decision |
| --- | --- |
| Name | `average` |
| Input | `values`, a list of numbers |
| Must be true of the input | At least one item (nothing can be averaged otherwise) |
| Output | One number, **returned** |
| Side effects (anything else it does) | None: prints nothing, leaves the list unchanged |

*Why first:* each row settles a choice you would otherwise make by accident while typing.

#### Step 2: Solve small cases by hand

$$
\text{average} = \frac{\text{total of the items}}{\text{number of items}}
$$

| Input | By hand | Expected | What it probes |
| --- | --- | --- | --- |
| `[4, 8, 6]` | 18 / 3 | 6 | ordinary case |
| `[5]` | 5 / 1 | 5 | smallest allowed list |
| `[-2, 2]` | 0 / 2 | 0 | negative numbers |
| `[1, 2]` | 3 / 2 | 1.5 | non-whole answer |

*Why before coding:* the expected values must come from the spec. If you copy them from your program's output, a wrong program approves itself.

#### Step 3: Write the code

First, how a loop reaches items. `len(values)` is the number of items. `range(n)` produces `0, 1, ..., n-1`. So `range(len(values))` produces exactly the valid indexes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 140" width="440" role="img">  
<title>(svg_diagram) Index positions in the list [4, 8, 6]</title>  
<text x="220" y="18" text-anchor="middle" font-size="13" fill="currentColor">(svg_diagram) values = [4, 8, 6], len(values) = 3</text>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="100" y="34" width="70" height="44" />  
<rect x="170" y="34" width="70" height="44" />  
<rect x="240" y="34" width="70" height="44" />  
<rect x="310" y="34" width="70" height="44" stroke-dasharray="5 4" />  
</g>  
<g fill="currentColor" text-anchor="middle" font-size="16">  
<text x="135" y="62">4</text>  
<text x="205" y="62">8</text>  
<text x="275" y="62">6</text>  
<text x="345" y="62">none</text>  
</g>  
<g fill="currentColor" text-anchor="middle" font-size="13">  
<text x="50" y="100">index</text>  
<text x="135" y="100">0</text>  
<text x="205" y="100">1</text>  
<text x="275" y="100">2</text>  
<text x="345" y="100">3: error</text>  
<text x="50" y="124">from end</text>  
<text x="135" y="124">-3</text>  
<text x="205" y="124">-2</text>  
<text x="275" y="124">-1</text>  
</g>  
</svg>

The complete file, `average.py`:

```python
def average(values):
    """Return the average of values.

    values: a list with at least one number.
    Returns one number. Prints nothing. Does not change values.
    """
    total = 0                          # nothing added yet, so the total is 0
    for i in range(len(values)):       # visit every valid index once
        total = total + values[i]      # add item i to the running total
    return total / len(values)         # outside the loop: divide once, at the end

assert average([4, 8, 6]) == 6
assert average([5]) == 5
assert average([-2, 2]) == 0
assert average([1, 2]) == 1.5
print("all checks passed")
```

The triple-quoted text is a **docstring**: the contract, stored with the function and not executed as instructions.

| Line choice | Causal reason |
| --- | --- |
| `total = 0` **before** the loop | Set once. Inside the loop it would erase progress on every pass. |
| `total = total + values[i]` | Read the old total, add one item, store the new total. |
| `return` **after** the loop | `return` exits at once, so all items must be added first. |
| `/ len(values)` | Works for any list length, not just 3. |

The invariant (a fact that stays true every pass): **`total` equals the sum of the items visited so far.**

#### Step 4: Hand-trace `average([4, 8, 6])`

| Moment | `i` | `values[i]` | `total` |
| --- | --- | --- | --- |
| before loop |  |  | 0 |
| pass 1 | 0 | 4 | 4 |
| pass 2 | 1 | 8 | 12 |
| pass 3 | 2 | 6 | 18 |
| return |  |  | 18 / 3 = **6.0** |

Python's `/` gives a decimal-point number (`6.0`), and `6.0 == 6` is true.

#### Step 5: Run the asserts

`assert condition` does nothing when the condition is true. When it is false, Python stops with a **traceback** (an error report naming the line) ending in `AssertionError`. Adding a value after a comma shows it in the report, here the wrong result:

```python
assert average([4, 8, 6]) == 6, average([4, 8, 6])
```

> [!question] Break it on paper  
> For input `[4, 8, 6]`, what is returned if (a) `return` is indented into the loop, or (b) `total = 0` is moved inside the loop?

> [!check]- Answer & Why  
> (a) `4 / 3`, about `1.333`. The first pass reaches `return`, which ends the function before `8` and `6` are seen.
>
> (b) `2.0`. Every pass resets `total`, so only the last item survives: `6 / 3`.
>
> Neither bug raises an error by itself. Only the comparison with your hand answer exposes it.

> [!warning] Misconception: "I can follow this code, so I can write it"  
> Following code means checking choices someone else already made. Writing means making them: the starting value, the loop range, the position of `return`. Test the difference with the drill below.

> [!question] Blank-file drill  
> Hide the example. In an empty file, rewrite `average` from the spec alone, including the contract and two asserts.

> [!check]- Answer & Why  
> Compare against the worked file. Grade these four: accumulator set before the loop, loop covers every index, `return` outside the loop, asserts use hand-computed values. Different variable names are fine. If any item failed, wait a few minutes and rewrite from empty; copying the fix does not practise the choice.

---

### Faded Example

**Spec:** "How many readings are above a limit?"

Hand cases first: in `[3, 9, 5]` with limit 4, the items above are 9 and 5, so the answer is 2.

> [!question] Fill blanks (1) to (6), then hand-trace the first assert  
> The blanks are not valid Python until you replace them.
>
> 
>
```python
def count_above(values, limit):
    """Return how many items in values are strictly greater than limit.

    values: a list of numbers (may be empty). limit: a number.
    Returns a whole number from 0 to len(values). Prints nothing.
    """
    count = ____                              # (1)
    for i in range(____):                     # (2)
        if ____:                              # (3)
            count = count + 1
    ____                                      # (4)


assert count_above([3, 9, 5], 4) == 2
assert count_above([5, 5, 5], 5) == ____      # (5)
assert count_above([], 10) == ____            # (6)
```

> [!check]- Answer & Why
>
| Blank | Answer | Why |
| --- | --- | --- |
| 1 | `0` | Nothing has been counted yet. |
| 2 | `len(values)` | Produces every valid index and no others. |
| 3 | `values[i] > limit` | Compare the **item**, not the index `i`. "Strictly" excludes equality. |
| 4 | `return count` | Outside the loop, so every item is checked. |
| 5 | `0` | No 5 is strictly greater than 5. |
| 6 | `0` | `range(0)` is empty, the loop runs zero times, and the starting value is returned. |
>
> Trace for `([3, 9, 5], 4)`:
>
| `i` | `values[i]` | above 4? | `count` |
| --- | --- | --- | --- |
| start |  |  | 0 |
| 0 | 3 | no | 0 |
| 1 | 9 | yes | 1 |
| 2 | 5 | yes | 2 |

---

### Boundary Conditions & Failure Modes

#### Passing asserts covers only the tested cases

> [!question] Find the hidden bug  
> This passes its check. Give an input where it is wrong.
>
> 
>
```python
def average(values):
    total = 0
    for i in range(len(values)):
        total = total + values[i]
    return total / 3

assert average([4, 8, 6]) == 6
```

> [!check]- Answer & Why  
> Any list whose length is not 3 and whose total is not 0. For example, `average([10])` returns about `3.33` instead of `10`. The single test happened to match the hard-coded `3`. Vary length, sign and position across tests. Even then, asserts are evidence, not proof for all inputs.

> [!question] The quiet off-by-one  
> An off-by-one error means stopping or starting one position wrong. Suppose the loop is `range(len(values) - 1)` and the division is correct. Does `assert average([4, 8, 0]) == 4` catch it?

> [!check]- Answer & Why  
> No. The loop skips the last item, but that item is `0`, so the total is still 12. With `[4, 8, 6]` the result would be `4.0` instead of `6`, and the assert would fail. Choose test values where every item affects the answer.

#### Where the procedure needs care

| Situation | What happens | Response |
| --- | --- | --- |
| `average([])` | `ZeroDivisionError` | The contract forbids it. If empty input is possible, decide the behaviour in the contract and code it. |
| `range(len(values) + 1)` | `IndexError: list index out of range` | Use `range(len(values))`. |
| `values[-1]` by mistake | No error: returns the last item | Check computed indexes in your trace. |
| Decimal results | `0.1 + 0.2 == 0.3` is `False` | Allow a tiny gap (below). |
| Running with `python -O` | All asserts are skipped | Use asserts for self-checks, never to guard real user input. |
| You cannot solve a small case by hand | No trustworthy expected value | Clarify the spec before writing code. |

Computers store most decimals approximately. For decimal answers, check that the difference is very small. `abs(x)` is the size of `x` ignoring its sign, and `1e-9` means 0.000000001:

```python
result = average([0.1, 0.2, 0.3])
assert abs(result - 0.2) < 1e-9, result
```

---

### Exit Check (Unassisted Problem & Transfer)

**Pass condition:** empty file, no looking back, hand-trace completed **before** running, all asserts passing.

> [!question] Unassisted problem: `largest`  
> "Give me the largest reading." The list has at least one number, and any of them may be negative. Do not use Python's built-in `max`. Produce the contract, the code, a hand-trace for `[-7, -2, -9]`, and at least three asserts.

> [!check]- Answer & Why
>
> 
>
```python
def largest(values):
    """Return the largest number in values.

    values: a list with at least one number.
    Returns one of its items. Prints nothing. Does not change values.
    """
    best = values[0]                    # a real item, so always a valid candidate
    for i in range(len(values)):
        if values[i] > best:
            best = values[i]            # replace only when something beats it
    return best


assert largest([-7, -2, -9]) == -2      # all negative
assert largest([5]) == 5                # one item
assert largest([1, 4, 9]) == 9          # answer is last
assert largest([9, 4, 1]) == 9          # answer is first
```
>
> Trace: `best` starts at -7. At `i=0`, -7 is not greater than -7. At `i=1`, -2 is greater, so `best` becomes -2. At `i=2`, -9 is not greater. Returns -2.
>
> **Key trap:** `best = 0` returns `0` for `[-7, -2, -9]`, a number that is not even in the list. Here the accumulator means "best item seen so far", so it must start as an item.

> [!question] Transfer: `average_miss`  
> Someone guesses several temperatures. `guesses` and `actuals` are non-empty lists of equal length, matched by position.
>
> 1. Write `average_miss(guesses, actuals)`: the average amount by which guesses are off, where too high and too low both count as misses. `abs` is allowed.
> 2. Hand-compute and assert the result for guesses `[10, 20]`, actuals `[13, 17]`.
> 3. With actuals `[12, 17, 31]`, use your function to decide who is closer: A guessed `[10, 20, 30]`, B guessed `[15, 15, 15]`.

> [!check]- Answer & Why
>
> 
>
```python
def average_miss(guesses, actuals):
    """Return the average size of the gap between guesses and actuals.

    Both: non-empty lists of numbers with equal length.
    Returns one number that is 0 or more. Prints nothing.
    """
    total = 0
    for i in range(len(guesses)):
        total = total + abs(guesses[i] - actuals[i])   # same i pairs the items
    return total / len(guesses)


assert average_miss([10, 20], [13, 17]) == 3
assert average_miss([7], [7]) == 0

a = average_miss([10, 20, 30], [12, 17, 31])
b = average_miss([15, 15, 15], [12, 17, 31])
assert a == 2
assert b == 7
assert a < b          # A is closer
```
>
> - **Why `abs`:** for `[10, 20]` against `[13, 17]` the signed gaps are -3 and +3. They cancel to 0, falsely reporting perfect guessing.
> - **Why indexes:** one `i` reaches matching positions in two lists.
> - **Why `return`:** `a < b` needs two values. A printing version would hand back `None` twice, and `None < None` raises `TypeError`.
> - **Contract boundary:** if `actuals` is shorter, you get `IndexError`. If it is longer, the extra items are silently ignored. The equal-length requirement matters.

---

### Retention Anchors

**Decision triggers**

| When you need to... | Reach for... |
| --- | --- |
| Use the result later in code | `return` |
| Show something to a person | `print` |
| Add up items | accumulator starting at `0` |
| Count matches | accumulator starting at `0`, add 1 inside `if` |
| Keep the best item | accumulator starting at `values[0]` |
| Match positions across two lists | `for i in range(len(...))` |

With a single list and no need for positions, `for v in values:` also works.

**Invariants**

- Order of work: **contract, hand cases, code, trace, asserts**.
- Valid non-negative indexes run from `0` to `len(values) - 1`.
- After each pass, you can state in words what the accumulator holds.
- Passing asserts means "correct on these cases".

**Error traps**

| Symptom | Likely cause |
| --- | --- |
| Result is `None` | Missing `return` |
| Only the first item is used | `return` inside the loop |
| Only the last item survives | Accumulator reset inside the loop |
| `IndexError` | Loop or index goes past the end |
| An assert never fails | Written as `assert (condition, "message")`; the parentheses make a two-item bundle that always counts as true. Drop them. |

**Next unit:** ch00.it02, *Objects That Remember*.
