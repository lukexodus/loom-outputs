## Expressions, Comparisons, and Indented Branches

### Advance Organizer

**Goal.** From a blank file, write a script that sorts a number into exactly one category, and trace by hand which lines run.

**Refresher (ch00.it02).** A name points to an object. After `score = 82`, the name `score` points to an integer (whole number) object with value `82`.

**When this procedure applies.** Use it when a value must lead to different actions depending on where it falls: a test score, a parcel weight, an hour of the day.

**Three ideas, in order:**

1. **Expressions** compute a value.
2. **Comparisons** ask a yes-or-no question.
3. **Branches** choose which lines run, based on the answer.

Two reminders for reading the code: `print(...)` shows values on the screen (commas separate several values), and Python ignores anything after `#` on a line (a *comment*, meant for people).

> [!question] Entry Prediction  
> Write down what this script prints before reading on.
>
> 
>
```python
score = 95
if score >= 50:
    print("pass")
elif score >= 90:
    print("excellent")
```

> [!check]- Answer & Why  
> It prints only `pass`.
>
> `if` and `elif` (short for "else if") form one **chain**. Python checks from the top, runs the block under the **first** true condition, and skips the rest. `score >= 90` is also true, but Python never checks it. The mistake is in the order of the conditions.

---

### Conceptual Why + Worked Example

#### Step 1: Expressions turn into values

An **expression** is a piece of code that Python works out into one object. An **operator** is a symbol that says which calculation to do.

| Expression | Result | Meaning |
| --- | --- | --- |
| `17 + 5` | `22` | add |
| `17 - 5` | `12` | subtract |
| `17 * 5` | `85` | multiply |
| `17 / 5` | `3.4` | divide, keeping the fractional part |
| `17 // 5` | `3` | **floor division**: divide, then round down |
| `17 % 5` | `2` | **remainder** (modulo): what is left over |

`//` and `%` work as a pair. With 135 minutes:

```python
total_minutes = 135
hours = total_minutes // 60    # 2 complete hours
minutes = total_minutes % 60   # 15 minutes left over
print(hours, minutes)          # 2 15
```

**Why it works:** 2 groups of 60, plus 15 left over, rebuilds 135. In general:

$$
a = b \times (a \mathbin{//} b) + (a \mathbin{\%} b)
$$

"Round down" means toward the smaller number, so `-7 // 2` is `-4` (not `-3`), and `-7 % 2` is `1`. Check: $2 \times (-4) + 1 = -7$.

As in arithmetic, `*`, `/`, `//` and `%` happen before `+` and `-`. Parentheses go first.

#### Step 2: Comparisons answer True or False

A comparison is an expression whose result is `True` or `False`. These two values have the type `bool` (short for *Boolean*).

| Operator | Question | Example with `x = 10` | Result |
| --- | --- | --- | --- |
| `==` | equal? | `x == 10` | `True` |
| `!=` | different? | `x != 10` | `False` |
| `<` | less than? | `x < 10` | `False` |
| `<=` | less than or equal? | `x <= 10` | `True` |
| `>` | greater than? | `x > 10` | `False` |
| `>=` | greater than or equal? | `x >= 10` | `True` |

`=` **binds** a name. `==` **asks** whether two values are equal.

Three words combine or flip answers:

| Code | `True` when | With `x = 10` |
| --- | --- | --- |
| `A and B` | both are true | `x > 0 and x < 5` → `False` |
| `A or B` | at least one is true | `x > 0 or x < 5` → `True` |
| `not A` | `A` is false | `not x > 0` → `False` |

Python does arithmetic first, then comparisons, then `not`, then `and`, then `or`. Add parentheses whenever the grouping is not obvious.

#### Step 3: Indentation decides what belongs to a branch

A **block** is a group of lines that run together. The line that opens it ends with a colon `:`, and the block's lines are **indented** (shifted right), by 4 spaces by convention.

**Misconception: "Indentation is only cosmetic."** These two scripts differ only in the spaces before the last line:

```python
# Script A
stock = 0
if stock > 0:
    print("in stock")
print("checked")        # outside the block: always runs
```

```python
# Script B
stock = 0
if stock > 0:
    print("in stock")
    print("checked")    # inside the block: runs only if true
```

Script A prints `checked`. Script B prints nothing. Indentation is part of the program's meaning.

#### Step 4: Worked example, a score classifier

**Task.** 90 and above is `excellent`; 75 to 89 is `good`; 50 to 74 is `pass`; below 50 is `fail`. Scores are whole numbers.

**Plan before typing:**

1. **List the boundaries:** 90, 75, 50.
2. **Decide who owns each boundary.** "90 and above" includes 90, so use `>=`.
3. **Order the tests from strictest to loosest**, here highest first. Each later test then only sees scores that failed the earlier ones.
4. **Finish with `else`** so every score gets a label. `else` takes no condition.

Save this as `classify.py`:

```python
score = 75                   # the input: edit this to test

if score >= 90:              # highest bar first
    label = "excellent"      # text in quotes is a string
elif score >= 75:            # reached only if score < 90
    label = "good"
elif score >= 50:            # reached only if score < 75
    label = "pass"
else:                        # everything left: score < 50
    label = "fail"

print(score, label)          # not indented: always runs
```

Run `python classify.py` from the file's folder. It prints `75 good`.

```mermaid
flowchart TD
    A["score = 75"] --> B{"score >= 90?"}
    B -- True --> E["label = excellent"]
    B -- False --> C{"score >= 75?"}
    C -- True --> G["label = good"]
    C -- False --> D{"score >= 50?"}
    D -- True --> P["label = pass"]
    D -- False --> F["label = fail"]
    E --> Z["print(score, label)"]
    G --> Z
    P --> Z
    F --> Z
```

**Hand trace** for `score = 75`:

| Order | Line examined | Result | Effect |
| --- | --- | --- | --- |
| 1 | `score >= 90` | `False` | skip its block |
| 2 | `score >= 75` | `True` | `label` → `"good"` |
| 3 | remaining `elif` and `else` | not checked | skipped |
| 4 | `print(score, label)` | runs | shows `75 good` |

**Test the edges.** Mistakes hide at boundaries, so run each boundary and the value just below it:

| `score` | 90 | 89 | 75 | 74 | 50 | 49 |
| --- | --- | --- | --- | --- | --- | --- |
| `label` | excellent | good | good | pass | pass | fail |

#### One chain or several `if`s?

**Misconception: "Every true condition in a chain runs."**

> [!question] Predict both outputs
>
> 
>
```python
# Version 1
n = 12
if n > 10:
    print("big")
elif n % 2 == 0:
    print("even")
```
>
> 
>
```python
# Version 2
n = 12
if n > 10:
    print("big")
if n % 2 == 0:
    print("even")
```

> [!check]- Answer & Why  
> Version 1 prints `big`. Version 2 prints `big` and then `even`.
>
> In version 1, `elif` joins the second test to the first chain, so a true first test skips it. In version 2, the second `if` starts a **new** chain that is checked regardless.
>
> Use one chain for categories that exclude each other. Use separate `if`s for independent questions.

---

### Faded Example

**Task.** Eggs are packed 12 to a carton. Compute the full cartons and leftover eggs, then assign one label:

- `empty`: there are no eggs
- `exact`: the eggs fill cartons with none left over
- `mixed`: at least one full carton and some left over
- `loose only`: fewer than 12 eggs, but more than none

> [!question] Fill blanks 1 to 5
>
> 
>
```python
eggs = 30
cartons = eggs ___1___ 12
left = eggs ___2___ 12

if ___3___:
    label = "empty"
elif ___4___:
    label = "exact"
elif cartons >= 1 ___5___ left > 0:
    label = "mixed"
else:
    label = "loose only"

print(cartons, left, label)
```
>
> Then predict the output for `eggs` equal to 30, 0, 12 and 5. Why must the `empty` test come before the `exact` test?

> [!check]- Answer & Why
>
> 1. `//`, because we want the number of complete groups of 12.
> 2. `%`, because we want what remains after those groups.
> 3. `eggs == 0`, using `==` to ask a question.
> 4. `left == 0`.
> 5. `and`, because both facts must hold.
>
| `eggs` | Output |
| --- | --- |
| 30 | `2 6 mixed` |
| 0 | `0 0 empty` |
| 12 | `1 0 exact` |
| 5 | `0 5 loose only` |
>
> **Order:** with 0 eggs, `left == 0` is also true. If `exact` came first, an empty basket would be labeled `exact`. Put the special case before the general rule that would also catch it.

---

### Boundary Conditions & Failure Modes

**The model:** one `if`/`elif`/`else` chain runs **at most one** block. With an `else`, it runs **exactly one**. Without an `else`, it may run none. Separate `if`s may run several.

| Failure | Example | What goes wrong | Fix |
| --- | --- | --- | --- |
| Loosest test first | `>= 50` before `>= 90` | the later block can never run | test the strictest first |
| Wrong edge | `> 90` for "90 and above" | 90 lands in the next category | use `>=` |
| Missing `else` | no test is true | `label` is never bound, so `print(score, label)` stops with an error | cover the remaining cases |
| `=` in a test | `if x = 5:` | Python refuses to run the file | `if x == 5:` |
| Missing colon or indentation | `if x > 5` | Python refuses to run the file | add `:` and indent |
| Text compared with a number | `"5" == 5` | `False`: a string is not an integer | compare matching types |
| Shortened `or` | `day == "sat" or "sun"` | always counts as true, because `"sun"` alone counts as true | `day == "sat" or day == "sun"` |
| Zero divisor | `x // 0` or `x % 0` | the script stops with an error | test for zero in an earlier branch |

---

### Exit Check (Unassisted Problem & Transfer)

Close this page's examples. Start each script from a blank file, run it, and compare only after you have written your predictions.

> [!question] 1. Unassisted: parcel classifier (`parcel.py`)  
> A name `weight` holds a whole number of grams.
>
> - Label it `invalid` if it is 0 or less, `small` up to and including 500, `medium` up to and including 2000, and `large` above that.
> - Compute `kg` (whole kilograms) and `grams` (the remainder). 1 kg is 1000 g.
> - Bind `half_kilo_step` to `True` only if the weight is positive and divides evenly by 500.
> - Print `label`, `kg`, `grams` and `half_kilo_step`.
>
> Predict the output for 0, 500, 501, 2000 and 2001. For 501, list which conditions are checked.

> [!check]- Answer & Why
>
> 
>
```python
weight = 501

if weight <= 0:
    label = "invalid"
elif weight <= 500:
    label = "small"
elif weight <= 2000:
    label = "medium"
else:
    label = "large"

kg = weight // 1000
grams = weight % 1000
half_kilo_step = weight > 0 and weight % 500 == 0

print(label, kg, grams, half_kilo_step)
```
>
| `weight` | Output |
| --- | --- |
| 0 | `invalid 0 0 False` |
| 500 | `small 0 500 True` |
| 501 | `medium 0 501 False` |
| 2000 | `medium 2 0 True` |
| 2001 | `large 2 1 False` |
>
> **For 501:** `weight <= 0` is false, `weight <= 500` is false, `weight <= 2000` is true. Then the chain stops.
>
> **Why this order:** with "up to" rules, the smallest limit is the strictest, so limits go from low to high. This is the reverse of the score example, for the same reason.
>
> **Why `weight > 0 and ...`:** `0 % 500` is `0`, so without the first part, a weight of 0 would give `True`. A comparison is an expression, so its result can be bound to a name without any `if`.
>
> A different layout is fine if all five outputs match.

> [!question] 2. Transfer: finishing time (`shift.py`)  
> A clock uses hours 0 to 23. Given `start` (the starting hour) and `added` (whole hours that pass), compute the finishing hour. Label it `quiet` from 22:00 up to but not including 06:00, and `daytime` otherwise. Print the hour and the label.
>
> Predict the results for `(start, added)` equal to (14, 8), (23, 7), (20, 9) and (9, 3).

> [!check]- Answer & Why
>
> 
>
```python
start = 14
added = 8
hour = (start + added) % 24

if hour >= 22 or hour < 6:
    label = "quiet"
else:
    label = "daytime"

print(hour, label)
```
>
| `(start, added)` | Output |
| --- | --- |
| (14, 8) | `22 quiet` |
| (23, 7) | `6 daytime` |
| (20, 9) | `5 quiet` |
| (9, 3) | `12 daytime` |
>
> **`% 24`** wraps the clock: 23 + 7 is 30, and 30 leaves a remainder of 6.
>
> **`or`, not `and`:** the quiet period crosses midnight. No hour is both at least 22 and below 6, so `and` would never be true.
>
> **Parentheses matter:** `start + added % 24` would take the remainder of `added` alone, then add `start`.

**Gate to continue:** both scripts give every listed output, and you can say which condition selected each branch. If not, trace the failing case in a table like the one in Step 4, then rewrite the script from a blank file.

---

### Retention Anchors

**Decision triggers**

| When you need | Reach for |
| --- | --- |
| how many complete groups | `//` |
| what is left over, or wrapping around | `%` |
| one category out of several | `if` / `elif` / `else` |
| several independent checks | separate `if`s |
| all facts true | `and` |
| any fact true | `or` |

**Invariants**

- A chain runs the block of its **first** true condition, and no other.
- Indentation decides which lines belong to a block.
- `=` binds; `==` compares.

**Before you call a classifier finished:** test each boundary value and its nearest neighbor, check that the strictest test comes first, and check that no input is left without a label.

**Next:** ch00.it04 repeats lines automatically and traces how a running total changes, so you will no longer need to edit the input line for every test.
