## Blank-File Code: Functions, Lists, and Loops

### Advance Organizer

**Goal.** Start with an empty file, write a small Python program that walks through a list of numbers and hands back a total or a largest value, predict the result, and check your prediction automatically.

**What you need already**

- **Arithmetic:** you can add, multiply, and compare whole numbers and decimals by hand.
- **Text files:** you can create, edit, and save a plain text file.

**When this procedure applies.** Use it when you have many values and need one answer from them, such as "How many words are in all these pieces of a document?" or "Which piece is longest?"

**Why it matters for this course.** You will later build a system that searches documents and answers questions from them. Some of its worst failures are silent. If it shows someone a document they are not allowed to see, the program may not crash at all. You need the habit of checking *answers*, not just checking that code runs. This first unit uses only small lists of numbers so that you can verify every result by hand.

> [!question] Entry Prediction  
> **Python** is a programming language. Read this as: "`def` creates a named set of steps, and `print` shows something on the screen." What appears on the screen when this runs?
>
> 
>
```python
def add(a, b):
    print(a + b)

result = add(2, 3)
print(result)
```
>
> Write down your guess before opening the answer.

> [!check]- Answer & Why  
> The screen shows:
>
> 
>
```
5
None
```
>
> `add` **displays** 5, but it never **hands 5 back** to the line that asked for it. So `result` receives `None`, which is Python's value for "nothing here". Printing and returning are different actions. Step 1 shows how to hand a value back.

---

### Conceptual Why + Worked Example

#### Step 0: Run a script and read its errors

A **script** is a plain text file of instructions that Python runs from top to bottom.

1. Install Python 3 from python.org if you do not have it.
2. Create a file named `practice.py` containing the single line `print("hello")`. Make sure the name does not end in `.py.txt`.
3. Open a **terminal**, a window where you type commands (PowerShell on Windows, Terminal on macOS or Linux).
4. Move to the file's folder by typing `cd`, a space, and the folder's location, then pressing Enter. `cd` means "change directory", and a directory is a folder.
5. Run `python3 practice.py` (on Windows, `py practice.py`). You should see `hello`.

The cycle is always: **edit, save, run, read**. Forgetting to save means Python runs the old version.

Now misspell `print` as `pritn` and run again. Python shows a **traceback**, its report of where it stopped. It looks roughly like this (wording varies by version):

```
Traceback (most recent call last):
  File ".../practice.py", line 1, in <module>
    pritn("hello")
NameError: name 'pritn' is not defined. Did you mean: 'print'?
```

Read it in this order:

| Order | Look at | It tells you |
| --- | --- | --- |
| 1 | Last line | The kind of error and a description |
| 2 | Line number | Where Python noticed the problem |
| 3 | The quoted code | What to inspect (if nothing looks wrong, check the line above) |

Fix **one** thing, save, and run again.

> [!question] Predict  
> What appears when this two-line script runs?
>
> 
>
```python
print("start")
pritn("end")
```

> [!check]- Answer & Why  
> `start` appears, followed by a `NameError` pointing at line 2. Python runs line by line, so line 1 had already finished.
>
> A `SyntaxError` is different. It means Python cannot understand how the file is written (for example, a missing `:`), so **no line runs at all**.

#### Step 1: A function takes values in and hands one value back

A **function** is a named set of steps that you can reuse.

```python
def add(a, b):          # define: a and b are names for the inputs
    answer = a + b      # work happens in the indented lines
    return answer       # hand the value back to whoever asked

result = add(2, 3)      # call: run the steps with 2 and 3
print(result)           # shows 5
print(result * 10)      # shows 50, because result really holds 5
```

The terms you need:

- **Parameters** are the input names in the `def` line (`a`, `b`).
- **Arguments** are the actual values you supply (`2`, `3`).
- A **variable** is a name attached to a value (`answer`, `result`).
- **Indentation** is the space at the start of a line. Use 4 spaces to show which lines belong inside the function.
- Text after `#` is a **comment**. Python ignores it.

Defining a function does not run it. Its steps run only when you **call** it, as `add(2, 3)` does.

```mermaid
flowchart LR
    C["Calling line: result = add(2, 3)"] -->|"arguments 2 and 3 go in"| F["Steps inside add"]
    F -->|"return: value goes back"| C
    F -->|"print: text goes out"| S["Screen: you see it, the program cannot reuse it"]
```

#### Step 2: Walk a list with a running total

A **list** is an ordered group of values written in square brackets: `[120, 45, 300]`. Suppose these are the word counts of three pieces of a document.

By hand, you would keep one number in your head and update it as you read: 0, then 120, then 165, then 465. That kept number is called an **accumulator**. A **loop** repeats the update once for each item.

Type this into your blank file. Predict the output before running it.

```python
def total_words(counts):
    total = 0                     # nothing seen yet, so the total is 0
    for count in counts:          # take each item in order, naming it count
        total = total + count     # fold this item into the running total
    return total                  # not indented under for: runs after the loop

assert total_words([120, 45, 300]) == 465   # typical case
assert total_words([7]) == 7                # one item
assert total_words([]) == 0                 # no items
print(total_words([120, 45, 300]))
```

**Read `=` carefully.** `total = total + count` is *not* an equation to solve. It means "work out the right side using the old `total`, then attach the name `total` to the new result."

**`==` asks a question:** "are these equal?" The answer is `True` or `False`.

**`assert` is a check.** If the statement after it is `True`, nothing happens and the script continues. If it is `False`, the script stops with `AssertionError`. Work out the expected number **by hand**. If you copy it from your program's output, the check only confirms that the program agrees with itself.

Here is the trace for `[120, 45, 300]`:

| Moment | `count` | `total` before | `total` after |
| --- | --- | --- | --- |
| Before the loop | none yet | none yet | 0 |
| Pass 1 | 120 | 0 | 120 |
| Pass 2 | 45 | 120 | 165 |
| Pass 3 | 300 | 165 | **465** |

**Why it works:** after every pass, `total` is the correct total of the items seen so far. When no items are left, "seen so far" means the whole list.

```mermaid
flowchart TD
    A["Set the starting value"] --> B{"Is there another item?"}
    B -->|"Yes"| C["Take the next item"]
    C --> D["Update the running value"]
    D --> B
    B -->|"No"| E["Return the running value"]
```

#### Step 3: Keep a running maximum

To find the largest value, keep "the biggest seen so far". Replace it only when you meet something bigger.

```python
def largest(values):
    best = values[0]          # start with a real item from the list
    for value in values:
        if value > best:      # do the indented line only when this is True
            best = value      # a new biggest value so far
    return best

assert largest([120, 45, 300]) == 300
assert largest([-5, -2, -9]) == -2
assert largest([7]) == 7
print(largest([120, 45, 300]))    # shows 300
```

`values[0]` means "the first item", because Python numbers list positions starting at 0. `>` means "is greater than".

| `value` | Is `value > best`? | `best` afterwards |
| --- | --- | --- |
| start | not asked | 120 |
| 120 | 120 > 120 is False | 120 |
| 45 | 45 > 120 is False | 120 |
| 300 | 300 > 120 is True | **300** |

**Why not start with `best = 0`?** For `[-5, -2, -9]`, no item is greater than 0, so the function would return 0, a number that is not even in the list. No error would appear. The check expecting `-2` is what catches it.

---

### Faded Example

A piece is "too long" if it has **more** words than a limit. Count how many pieces are too long.

> [!question] Fill in the five blanks  
> Copy this into a file, replace each `______`, and predict every check before running.
>
> 
>
```python
def count_too_long(counts, limit):
    found = ______              # (1) how many found before looking?
    for count in counts:
        if ______:              # (2) when is this piece too long?
            found = ______      # (3) record one more
    ______                      # (4) give the answer back

assert count_too_long([120, 45, 300], 100) == 2
assert count_too_long([120, 45, 300], 120) == ______    # (5)
assert count_too_long([], 100) == 0
```

> [!check]- Answer & Why
>
> 1. `0`: before looking at anything, you have found nothing.
> 2. `count > limit`: "more than the limit" means strictly greater.
> 3. `found + 1`: you are counting pieces, so add 1. Adding `count` would total their words instead.
> 4. `return found`: line it up with `for`, so it runs after all items have been checked.
> 5. `1`: only 300 is more than 120. The piece with exactly 120 words is at the limit, not over it. Testing a value that sits exactly on the limit catches a mix-up between `>` and `>=` ("greater than or equal to").

---

### Boundary Conditions & Failure Modes

#### Wrong answers with no error message

Each change below still runs. The results are for `total_words([120, 45, 300])`, where the correct answer is 465.

| Mistake | What you get | Cause |
| --- | --- | --- |
| `return total` indented inside the loop | 120 | The function ends during pass 1 |
| `total = 0` placed inside the loop | 300 | The total is wiped on every pass |
| `print(total)` used instead of `return total` | Shows 465, returns `None` | The caller receives nothing |

**Code that runs is not necessarily correct.** A check with at least two different items exposes the first two mistakes, while a one-item check such as `[7]` misses both.

#### Cases that stop with an error, or need care

- **Empty list in `largest([])`:** you get `IndexError: list index out of range`, because there is no first item ("index" means position number). This unit's `largest` requires at least one item. Stopping is better than inventing a largest value.
- **Text mixed with numbers:** `total_words([120, "45"])` raises `TypeError`. Quotation marks make `"45"` text, and Python will not add text to a number.
- **Using a printed result:** if `add` only prints, then `add(2, 3) + 1` raises `TypeError` mentioning `NoneType`. Look for a missing `return`.
- **Decimals:** Python stores most decimals approximately, so `0.1 + 0.2 == 0.3` is `False`. Check that the gap is tiny instead. `abs` removes a minus sign, giving the size of the gap.

```python
assert abs(total_words([0.1, 0.2]) - 0.3) < 0.000001
```

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before starting. Use a new, blank file.

> [!question] Problem 1: Write it from nothing  
> Write a function `smallest(values)` that **returns** the smallest number in a list that has at least one item. Then:
>
> 1. Work out by hand the expected results for `[8, 3, 9]`, `[-2, -7, -1]`, and `[5]`.
> 2. Write one `assert` for each.
> 3. Run the file.

> [!check]- Answer & Why
>
> 
>
```python
def smallest(values):
    best = values[0]
    for value in values:
        if value < best:
            best = value
    return best

assert smallest([8, 3, 9]) == 3
assert smallest([-2, -7, -1]) == -7
assert smallest([5]) == 5
```
>
> When all checks pass, the script shows nothing, which is expected because it has no `print`.
>
> `best` starts as a real item, so it works for any sign of number. `<` ("is less than") replaces it only when something smaller appears. `-7` is the smallest of the second list because it is furthest below zero.

> [!question] Problem 2: Find the leak (new situation)  
> Each document has an access level, and a user may see a document only if its level is **at most** the user's level. This function should return `True` only when **every** document in the list is allowed. Both checks pass.
>
> 
>
```python
def all_allowed(levels, user_level):
    allowed = True
    for level in levels:
        if level <= user_level:     # <= means "at most"
            allowed = True
        else:                       # otherwise
            allowed = False
    return allowed

assert all_allowed([1, 2, 1], 2) == True
assert all_allowed([1, 1, 3], 2) == False
```
>
> Find an input that gives a wrong answer, explain why, fix the function, and add a check that would have caught the bug.

> [!check]- Answer & Why  
> **Failing input:** `all_allowed([3, 1], 2)` returns `True`, although the level 3 document is forbidden.
>
> **Why:** every pass overwrites `allowed`, so only the **last** document decides. The old checks passed because their last item happened to give the right answer.
>
> **Fix:** once a forbidden document is found, nothing later should undo that finding.
>
> 
>
```python
def all_allowed(levels, user_level):
    allowed = True
    for level in levels:
        if level > user_level:
            allowed = False
    return allowed

assert all_allowed([3, 1], 2) == False
```
>
> Here the accumulator holds `True` or `False` instead of a number, but the meaning is the same: the correct answer for the items seen so far. An empty list gives `True`, because it contains no forbidden document.

---

### Retention Anchors

**Decision triggers**

| You need | Start with | Update on each item |
| --- | --- | --- |
| A total | `0` | Add the item |
| A count of matches | `0` | If it matches, add 1 |
| A largest value | The first item | If it is bigger, replace |
| A smallest value | The first item | If it is smaller, replace |

**Invariant** (a statement that stays true throughout): after each pass, the accumulator is the correct answer for the items seen so far.

**Error traps**

- `print` shows a value. `return` hands it back to the program.
- Check where `return` is indented. Inside the loop, it can end the function early.
- No error message does not mean a correct answer.
- Test more than one item, the awkward position (first, middle, or last), and values exactly on a limit.

**Blank-file routine:** predict by hand → write `def` → set the starting value → loop → `return` → `assert` → run → read the last line of any error first.

Tomorrow, rewrite `total_words` and `largest` in an empty file without looking. The next unit moves from plain lists to records with named fields.
