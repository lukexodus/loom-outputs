## Branches, Loops, and Errors

### Advance Organizer

**Goal.** By the end of this unit you can:

- predict how many times a loop body runs,
- predict where Python jumps when an error is raised, and
- write, unaided, a loop that gives up after a fixed number of failed attempts.

**Refresher (from ch00.it01).** A function takes inputs and returns a value, a list holds several values in order (counting positions from 0), and running a script shows what it prints.

**When this applies.** Use this procedure whenever your program depends on something that may give a bad answer, such as an AI model.

Three terms used below:

- An **agent** is, for now, a program that asks a helper for an answer, checks it, and acts on it.
- A **helper** is a function standing in for an AI model. We write its answers ourselves so you can predict every run.
- A **trace** is a record of what a program did, step by step.

> [!question] Entry Prediction  
> The program wants the number of eggs in a dozen. Two pieces of notation: `while X:` means "as long as X is true, run the indented lines again", and `!=` means "is not equal to".
>
> 
>
```python
def ask_helper():
    return "about twelve"

answer = ask_helper()
while answer != "12":
    print("Not usable, asking again:", answer)
    answer = ask_helper()
print("Done:", answer)
```
>
> The answer is basically right. How many times does the warning print, and does `Done:` ever appear?

> [!check]- Answer & Why  
> The warning prints without end, and `Done:` never appears.
>
> 
>
```text
Not usable, asking again: about twelve
Not usable, asking again: about twelve
Not usable, asking again: about twelve
... (continues until you stop it)
```
>
> A `while` loop knows nothing about what you meant. It only tests the condition you wrote. `"about twelve"` is not equal to `"12"`, so the loop continues. You can stop a running script by pressing Ctrl and C together in the window where it runs.
>
> This is an **infinite retry loop**: the program keeps trying and has no rule for giving up.

---

### Conceptual Why + Worked Example

#### 1. Conditional branches: choose which lines run

A **branch** is a point where the program picks which lines to run. A **condition** is an expression that is either `True` or `False`.

| Notation | Meaning |
| --- | --- |
| `==` | is equal to (a single `=` stores a value) |
| `!=` | is not equal to |
| `<`, `>` | less than, greater than |
| `<=`, `>=` | at most, at least |

```python
score = 70
if score >= 90:
    print("excellent")
elif score >= 60:      # "else, if": tested only if the line above was False
    print("pass")
else:                  # runs if nothing above was True
    print("fail")
```

This prints `pass`. Python tests from top to bottom, runs the **first** true block only, and skips the rest. The indented lines are what belong to each branch.

#### 2. Loops: repeat lines

The **loop body** is the indented block that gets repeated.

A **counted loop** (`for`) is for when the number of repeats has a limit known before it starts.

```python
for attempt in range(1, 4):
    print(attempt)
```

This prints `1`, `2`, `3`. `range(1, 4)` starts at 1 and stops **before** 4, so the body runs $4 - 1 = 3$ times. A `for` loop can also walk through a list: `for item in items:` runs the body once per item.

A **condition-controlled loop** (`while`) repeats as long as a condition stays true. It tests the condition **before** each pass.

```python
tries = 0
while tries < 3:
    tries = tries + 1
    print(tries)
```

| Test number | `tries` at test | `tries < 3` | Prints |
| --- | --- | --- | --- |
| 1 | 0 | True | 1 |
| 2 | 1 | True | 2 |
| 3 | 2 | True | 3 |
| 4 | 3 | False | nothing, loop ends |

The condition is tested 4 times and the body runs 3 times. The loop ends only because the body changes `tries`.

Two ways to leave a loop early:

- `break` leaves the loop and continues with the line after it.
- `return`, inside a function, leaves the loop **and** the whole function.

> [!question] Check: count the passes  
> How many times does the body run in `for n in range(2, 6):`, and what is the last value of `n`?

> [!check]- Answer & Why  
> It runs 4 times, with `n` equal to 2, 3, 4, 5. The end number 6 is never used, so the last value is 5.

#### 3. Exceptions: jump away from a line that cannot finish

An **exception** is Python's signal that a line could not do its job. For example, `int("12")` turns text into the number 12, but `int("twelve")` raises a `ValueError`. **Raise** means "send out that signal". If nothing handles it, the script stops and prints a **traceback** (Python's error report):

```text
Traceback (most recent call last):
  ...
ValueError: invalid literal for int() with base 10: 'twelve'
```

`try` / `except` handles it: you put the risky lines under `try`, and the recovery lines under `except`.

> [!question] Check: where does control go?  
> "Control" means which line Python runs next. What does this print?
>
> 
>
```python
print("A")
try:
    print("B")
    number = int("twelve")
    print("C")
except ValueError:
    print("D")
print("E")
```

> [!check]- Answer & Why  
> `A`, `B`, `D`, `E`.
>
> The `int` line raises, so Python jumps straight to `except ValueError`. The rest of the `try` block (`C`) is skipped and is **not** resumed later. After the `except` block, the program carries on normally with `E`.
>
> If the text had been `"12"`, the output would be `A`, `B`, `C`, `E`.

#### 4. A wrong answer is not an error

> [!question] Check: will this be caught?  
> The correct count is 12, but the helper answered `"21"`.
>
> 
>
```python
try:
    count = int("21")
    print("accepted", count)
except ValueError:
    print("rejected")
```

> [!check]- Answer & Why  
> It prints `accepted 21`. `"21"` converts to a number without trouble, so nothing is raised. `try`/`except` reacts to raised exceptions, **not** to answers that are untrue or unwanted.

| What the helper gives | Exception raised by `int`? | What must catch it |
| --- | --- | --- |
| `"twelve"` | Yes | `except ValueError` |
| `"500"` when the limit is 50 | No | an `if` test |
| `"21"` when the truth is 12 | No | an `if` test against a trusted fact |

The last row matters for agents. Asking the same helper "are you sure?" is not a dependable check, because the second answer comes from the same unreliable source. Where you can, test against something your program can verify itself.

#### 5. Worked example: a bounded retry loop

**Problem.** A helper should give the number of seats to reserve, from 1 to 50. Try at most a fixed number of times, then give up clearly. A loop with such a limit is called **bounded**.

```mermaid
flowchart TD
    A["Start"] --> B{"Attempts left?"}
    B -- "no" --> H["raise RuntimeError: give up"]
    B -- "yes" --> C["Ask helper, then try int(text)"]
    C -- "ValueError raised" --> E["except: print why"]
    C -- "got a number" --> D{"From 1 to 50?"}
    D -- "yes" --> F["return seats"]
    D -- "no" --> G["print why"]
    E --> B
    G --> B
```

```python
def ask_helper(attempt):
    answers = ["twelve", "500", "12"]      # one answer per attempt
    return answers[attempt - 1]            # positions count from 0

def get_seat_count(max_attempts):
    for attempt in range(1, max_attempts + 1):     # (1) hard limit
        text = ask_helper(attempt)
        try:
            seats = int(text)                      # (2) may raise
            if 1 <= seats <= 50:                   # (3) may be silently wrong
                return seats                       # (4) success: leave now
            print("attempt", attempt, "out of range:", seats)
        except ValueError:
            print("attempt", attempt, "not a number:", text)
    raise RuntimeError("no usable seat count")     # (5) give up loudly

try:
    print("reserved", get_seat_count(3))
except RuntimeError as error:                      # (6) caller handles it
    print("stopped:", error)
```

| Line | Why it is there |
| --- | --- |
| (1) | The loop cannot exceed `max_attempts` passes. The `+ 1` is needed because `range` stops before its end. |
| (2) | Converting is the step that can raise, so it sits inside `try`. |
| (3) | `1 <= seats <= 50` means "at least 1 and at most 50". No exception would catch 500. |
| (4) | A good answer ends the work, so no extra attempts are spent. |
| (5) | This line is reached only if the loop finished without returning. Raising prevents a made-up number from being used. |
| (6) | An exception raised inside a function travels out to the code that called it, until an `except` handles it. `as error` gives the message a name. |

**Trace for `get_seat_count(3)`:**

```text
attempt 1 not a number: twelve
attempt 2 out of range: 500
reserved 12
```

**Trace for `get_seat_count(2)`:**

```text
attempt 1 not a number: twelve
attempt 2 out of range: 500
stopped: no usable seat count
```

In the second run, `reserved` never prints: the function raised before it could hand a value to `print`.

---

### Faded Example

A helper should answer `"yes"` or `"no"`. Allow at most `max_attempts` tries, then return `"ask a human"`. This time use `while`. The word `or` makes a condition true if either side is true.

> [!question] Fill the three blanks
>
> 
>
```python
def ask_helper(attempt):
    answers = ["maybe", "Yes!", "yes", "no"]
    return answers[attempt - 1]

def get_decision(max_attempts):
    attempts_used = 0
    while ____(1)____:
        attempts_used = ____(2)____
        text = ask_helper(attempts_used)
        if ____(3)____:
            return text
        print("attempt", attempts_used, "rejected:", text)
    return "ask a human"
```
>
> Then predict how many times the body runs for `get_decision(4)` and for `get_decision(2)`.

> [!check]- Answer & Why
>
> 1. `attempts_used < max_attempts`
> 2. `attempts_used + 1`
> 3. `text == "yes" or text == "no"`
>
> **Why (1) uses `<`.** The test happens before the attempt is counted. With `<=`, one extra attempt would slip through.
>
> **Why (2) is essential.** Without it, `attempts_used` stays 0 and the limit is never reached. The line `ask_helper(0)` would also read position `-1`, which in Python means the last item of the list, so no error would warn you.
>
> **Why (3) repeats `text ==`.** Writing `text == "yes" or "no"` is a common trap. Python reads it as `(text == "yes") or ("no")`, and non-empty text counts as true, so **every** answer would be accepted.
>
> **Passes.** `get_decision(4)` runs the body 3 times and returns `"yes"`. `get_decision(2)` runs it twice and returns `"ask a human"`.
>
> There is no `try` here because no line raises on a bad answer. Only the `if` can reject it.

---

### Boundary Conditions & Failure Modes

#### Ways the limit or the handling breaks

| Failure | What you observe | Fix |
| --- | --- | --- |
| Counter never increases | Loop never ends | Update it on every pass, or use `for` |
| `attempts = 0` written inside the `while` body | Limit keeps resetting | Set it before the loop |
| `<=` where `<` was meant (counter starting at 0) | One extra attempt | Count the passes with a small table |
| Bare `except:` | Your own typos look like bad answers | Name the exception: `except ValueError:` |

The last one is easy to miss:

```python
for attempt in range(1, 4):
    try:
        text = "12"
        seats = int(txet)        # typo: txet
        print("accepted", seats)
        break
    except:                      # catches far too much
        print("bad answer")
```

This prints `bad answer` three times although the answer was fine. With `except ValueError:`, the script would stop at once with a `NameError` pointing to the typo. A bare `except:` even catches your Ctrl+C.

#### What a retry limit cannot do

- **It cannot fix a failure that never changes.** If the helper always answers `"twelve"`, more attempts only waste work.
- **It counts attempts, not time.** If one call never finishes, the loop never reaches its next pass.
- **It helps less when failures are linked.** Suppose each attempt fails 20% of the time, *independently* (one failure does not make the next more likely). All three fail with chance $0.2 \times 0.2 \times 0.2 = 0.008$, or 0.8%. If the same cause breaks every attempt, the chance of total failure can stay near 20%.

#### Many steps add up

Suppose a job has 10 steps, each succeeds 95% of the time, independently, and all must succeed. The chance the whole job succeeds is $0.95$ multiplied by itself 10 times, which is about $0.60$. Steps that each look reliable can give a job that fails about 4 times in 10. This is why each step needs its own check.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write it from a blank file  
> Use this helper:
>
> 
>
```python
def ask_helper(attempt):
    answers = ["great", "9", "4", "5"]
    return answers[attempt - 1]
```
>
> Write `get_rating(max_attempts)`, where `max_attempts` is from 1 to 4. It returns the first whole number from 1 to 5. After `max_attempts` failures it raises `RuntimeError`. The calling code prints either the rating or `stopped:` with the message.
>
> Before running it, predict the output for limits of 4 and of 2.

> [!check]- Answer & Why
>
> 
>
```python
def get_rating(max_attempts):
    for attempt in range(1, max_attempts + 1):
        text = ask_helper(attempt)
        try:
            rating = int(text)
            if 1 <= rating <= 5:
                return rating
            print("attempt", attempt, "out of range:", rating)
        except ValueError:
            print("attempt", attempt, "not a number:", text)
    raise RuntimeError("no usable rating")

try:
    print("rating:", get_rating(4))
except RuntimeError as error:
    print("stopped:", error)
```
>
> **Limit 4:** `great` raises, `9` fails the range test, `4` is returned. The body runs 3 times and the last line printed is `rating: 4`.
>
> **Limit 2:** the body runs twice, the loop ends, the function raises, and you see `stopped: no usable rating`.
>
> Check your version for four things: a limit, a `try` around the conversion, an `if` for the range, and a give-up line **after** the loop. If the `raise` is indented inside the loop, you give up after the first failure.

> [!question] Transfer: a limit on failures, not attempts  
> Here the program adds up order quantities. Predict how many times the body runs, what prints, and where control goes at the second failure. Then: would this notice if `"3"` had been mistyped as `"30"`?
>
> 
>
```python
items = ["3", "two", "5", "?", "7"]
total = 0
failures = 0
for text in items:
    try:
        total = total + int(text)
    except ValueError:
        failures = failures + 1
        if failures == 2:
            break
print(total, failures)
```

> [!check]- Answer & Why  
> The body runs 4 times and the program prints `8 2`.
>
| Pass | `text` | `total` | `failures` |
| --- | --- | --- | --- |
| 1 | `"3"` | 3 | 0 |
| 2 | `"two"` | 3 | 1 |
| 3 | `"5"` | 8 | 1 |
| 4 | `"?"` | 8 | 2, then `break` |
>
> At the second failure, control goes from the failing `int` line to `except`, then `break` leaves the loop and reaches `print`. `"7"` is never processed, so `8` is a **partial** total. A real program should say so.
>
> It would **not** notice `"30"`: that converts without an exception. You would need an `if` rule, such as a largest believable quantity, and even that cannot catch every wrong value.

---

### Retention Anchors

**Decision triggers**

| When you see... | Reach for... |
| --- | --- |
| Different actions for different cases | `if` / `elif` / `else` |
| A fixed maximum number of tries | `for` with `range` |
| Repeating until a condition changes | `while`, plus a limit |
| A line that can raise | `try` / `except` with a named exception |
| A value that may be wrong but raises nothing | an `if` test |

**Invariants (things that must always hold)**

- Every retry loop has a rule for giving up.
- `range(a, b)` stops before `b`.
- An exception skips the rest of the `try` block.
- Giving up must be visible: raise an error or return a clearly marked fallback.

**Error traps**

- "The loop will stop when the job is basically done." It stops when its condition becomes false, or through `break`, `return`, or an exception.
- "`try`/`except` will catch bad answers." It catches raised exceptions only.
