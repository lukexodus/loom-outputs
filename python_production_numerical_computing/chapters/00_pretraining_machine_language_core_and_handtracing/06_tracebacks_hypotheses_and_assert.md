## Tracebacks, Hypotheses, and assert

### Advance Organizer

**Goal.** When a script crashes, you will be able to:

1. **Name** the error.
2. **Locate** where it surfaced.
3. **State** a likely cause.
4. **Check** that cause with one line of code, before you edit anything.

**Prerequisite refresher (ch00.it05).** A function receives inputs through parameters, keeps its own local names in a call frame, and hands a value back with `return` (`print` only displays it).

**When this applies.** Use it when a script stops with an error report, or finishes but gives a wrong answer. Everything here is plain Python in a saved `.py` file, run with `python file.py`. Later units use the same routine on larger numerical programs.

**Three terms first.**

| Term | Plain meaning |
| --- | --- |
| **Exception** | Python's report that it cannot carry out an operation. Unless something handles it (not covered here), the script stops. |
| **Traceback** | The printout showing which calls were still unfinished when the exception happened. |
| **Hypothesis** | A specific guess about the cause that a test could prove wrong. |

> [!question] Entry Prediction  
> This file is saved as `sweets.py`. The numbers on the left are line numbers, not code.
>
> 
>
```text
1  def count_children(girls, boys):
2      return girls - boys
3
4  def share_out(sweets, children):
5      return sweets // children
6
7  children = count_children(4, 4)
8  print(share_out(24, children))
```
>
> The intent is to share 24 sweets among 4 girls and 4 boys. Which line will Python report as failing? Which line would you change?

> [!check]- Answer & Why  
> Python reports **line 5**, but the mistake is on **line 2**, which subtracts where it should add.
>
> Line 2 produces `0` without complaint, because `4 - 4` is legal arithmetic. Python only objects later, when line 5 tries to divide by that `0`. Line 5 is correct code that received a bad value.

---

### Conceptual Why + Worked Example

#### Read a traceback from the bottom up

Running `sweets.py` prints this (your folder path will differ):

```text
Traceback (most recent call last):
  File "/home/ana/py/sweets.py", line 8, in <module>
    print(share_out(24, children))
  File "/home/ana/py/sweets.py", line 5, in share_out
    return sweets // children
ZeroDivisionError: integer division or modulo by zero
```

| Read order | What you look at | What it tells you |
| --- | --- | --- |
| 1st | Last line, before the colon | **Exception type**: the kind of problem (`ZeroDivisionError`) |
| 1st | Last line, after the colon | **Message**: the detail |
| 2nd | The `File` entry just above | The **failing frame**: the line and function where the error surfaced |
| 3rd | Entries further up | Who called that function, one step at a time |

`<module>` means the top level of your file, outside any function. `count_children` is **absent** from the traceback because it had already returned. A traceback lists only unfinished calls.

Two differences you may see on your computer:

- Python 3.14 and newer word this message as `division by zero`. The type is the same.
- Newer versions may add a line of `^` and `~` marks under part of a code line. They are omitted here.

#### Common exception types

| Type | Example message | First question to ask |
| --- | --- | --- |
| `ZeroDivisionError` | `division by zero` | Which value is `0`, and who made it? |
| `NameError` | `name 'totl' is not defined` | Is it spelled right, and bound where this line can see it? |
| `TypeError` | `unsupported operand type(s) for +: 'int' and 'NoneType'` | Which object has the wrong type, and where did it come from? |
| `AssertionError` | whatever you wrote | Is the code wrong, or is the expectation wrong? |

#### `assert`: an expectation Python can run

An `assert` statement has a condition and, optionally, a message:

```python
assert 2 + 3 == 5, "sum should be 5"
print("first check passed")
assert 2 + 3 == 6, "sum should be 6"
print("never printed")
```

If the condition is true, nothing visible happens and the script continues. If it is false, Python raises `AssertionError` with your message:

```text
first check passed
Traceback (most recent call last):
  File "/home/ana/py/try_assert.py", line 3, in <module>
    assert 2 + 3 == 6, "sum should be 6"
AssertionError: sum should be 6
```

This turns "I think this value should be 5" into something the computer tests for you.

#### Worked example: the raffle

Tickets are numbered from 1 up to **and including** the last ticket. Every even-numbered ticket wins, and the winners split the prize. This is `raffle.py`:

```text
 1  def count_winners(last_ticket):
 2      winners = 0
 3      for ticket in range(1, last_ticket):
 4          if ticket % 2 == 0:
 5              winners = winners + 1
 6      return winners
 7
 8  def prize_each(prize, winners):
 9      return prize // winners
10
11  def run_raffle(prize, last_ticket):
12      winners = count_winners(last_ticket)
13      return prize_each(prize, winners)
14
15  print(run_raffle(100, 2))
```

```text
Traceback (most recent call last):
  File "/home/ana/py/raffle.py", line 15, in <module>
    print(run_raffle(100, 2))
  File "/home/ana/py/raffle.py", line 13, in run_raffle
    return prize_each(prize, winners)
  File "/home/ana/py/raffle.py", line 9, in prize_each
    return prize // winners
ZeroDivisionError: integer division or modulo by zero
```

**Step 1: Name it.** `ZeroDivisionError`. *Why first:* the type narrows the search. Here, the value on the right of `//` was `0`.

**Step 2: Locate it, then walk backward.** The failing frame is `prize_each`, line 9, so `winners` was `0`. Line 13 passed it in, and line 12 got it from `count_winners`. *Why walk backward:* line 9 only used the value. You need to find where it was made.

**Step 3: State a hypothesis.** "`count_winners(2)` returns `0` because `range(1, 2)` stops before 2." Trace it with a state table, as in ch00.it04:

| Moment | `ticket` | `ticket % 2 == 0` | `winners` |
| --- | --- | --- | --- |
| Before the loop | none | none | 0 |
| Only pass | 1 | False | 0 |
| After the loop | 1 | none | 0 |

```mermaid
flowchart TD
    A["Line 3: range stops before last_ticket (the mistake)"] --> B["count_winners returns 0"]
    B --> C["Line 12: winners is bound to 0"]
    C --> D["Line 13: 0 is passed to prize_each"]
    D --> E["Line 9: ZeroDivisionError (where it surfaces)"]
```

**Step 4: Check before editing.** Insert this *above* the `print` on line 15:

```python
assert count_winners(2) == 1, "ticket 2 should win"
```

The expected `1` comes from the raffle rules (tickets 1 and 2, one is even), **not** from running the code. The line must sit above the crash, or it never runs. Result:

```text
Traceback (most recent call last):
  File "/home/ana/py/raffle.py", line 15, in <module>
    assert count_winners(2) == 1, "ticket 2 should win"
AssertionError: ticket 2 should win
```

This confirms that `count_winners` returns the wrong value. The state table explains why.

**Step 5: Make one edit and rerun.** Change line 3 to:

```python
    for ticket in range(1, last_ticket + 1):
```

The `assert` now passes silently and the script prints `100`. The same check failed before the edit and passed after it, which is your evidence that the edit mattered.

#### Misconception: "I changed things until the crash stopped, so I debugged it"

Suppose you skip steps 3 and 4 and change line 9 to `prize // (winners + 1)`, leaving line 3 broken.

| `last_ticket` | Correct result | Random edit gives |
| --- | --- | --- |
| 2 | 100 | 100 (looks right) |
| 10 | 20 | 20 (looks right) |
| 5 | 50 | **33** (wrong) |

The crash vanished and two tries looked perfect, yet the program now pays the wrong amount whenever the last ticket is odd. A missing crash is not proof of a correct program.

---

### Faded Example

This is `bake.py`. Two trays, each with 3 rows of 4 cookies, should total 24.

```text
 1  def tray_cookies(rows, per_row):
 2      print(rows * per_row)
 3
 4  def total_cookies(trays):
 5      total = 0
 6      for tray in range(trays):
 7          total = total + tray_cookies(3, 4)
 8      return total
 9
10  print(total_cookies(2))
```

```text
12
Traceback (most recent call last):
  File "/home/ana/py/bake.py", line 10, in <module>
    print(total_cookies(2))
  File "/home/ana/py/bake.py", line 7, in total_cookies
    total = total + tray_cookies(3, 4)
TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'
```

> [!question] Fill in the missing steps  
> Write your answers before opening the key.
>
> 1. **Name:** The type is `______`. The message says `+` received an `int` and a `______`.
> 2. **Locate:** The failing frame is function `______`, line `______`.
> 3. **Hypothesis:** "`tray_cookies` gives back ______ because ______."
> 4. **Check:** `assert ______ == ______, "______"`, placed above line ______.
> 5. **Fix:** Change line ______ to `______`.

> [!check]- Answer & Why
>
> 1. `TypeError`, and `NoneType`. `NoneType` is the type of `None`, the "no value" object.
> 2. `total_cookies`, line 7.
> 3. "`tray_cookies` gives back `None` because it prints the product and never returns it." The lone `12` in the output is a clue: the value reached the screen but not the caller.
> 4. `assert tray_cookies(3, 4) == 12, "a 3 by 4 tray holds 12"`, placed above line 10. It raises `AssertionError` even though `12` appears on screen, which shows that printing and returning differ.
> 5. Change line 2 to `return rows * per_row`. The script then prints `24`.
>
> Line 7 raised the error, but line 2 caused it. `tray_cookies` is not listed because it had already finished.

---

### Boundary Conditions & Failure Modes

#### "The line that raised is the line with the mistake"

This is **sometimes** true. A misspelled name usually fails on the very line with the typo. In the three programs above, however, the bad value was made elsewhere. Treat the failing line as your **starting point**, then ask where each value on it came from.

#### When the routine needs adjusting

| Situation | What happens | What to do |
| --- | --- | --- |
| `SyntaxError` or `IndentationError` found while Python reads your file | No line of the script runs, so no `assert` can run | Fix the reported line, also inspecting the line above it |
| Wrong answer with no exception | No traceback appears | Write an `assert` with a hand-computed expected value to expose it |
| A `while` loop that never ends | The script just keeps running | Press Ctrl+C. The traceback shows where it was interrupted, so check what should make the condition false |
| The input is a legitimate special case | In the fixed raffle, `last_ticket = 1` has no winners and still divides by zero | Decide what should happen, then handle it with `if` |

#### Limits of `assert`

- **A passing `assert` covers one case.** It does not prove the function correct for other inputs.
- **The expected value must be independent.** `assert f(5) == f(5)` compares the code with itself and tells you almost nothing.
- **Do not wrap the condition and message together in parentheses.** `assert (x == 3, "bad x")` tests one bundle of two items, which counts as true, so it never fails. Python usually warns you about this.
- **`assert` can be switched off.** Running `python -O file.py` skips every `assert`. Use it to check your own expectations, not to enforce rules the program must always apply.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Start each coding task from a blank file.

> [!question] Problem 1: debug it  
> Students ride buses. Any leftover students still need a bus. Type this into `buses.py`:
>
> 
>
```python
def buses_needed(students, seats):
    buses = 0
    waiting = students
    while waiting >= seats:
        buses = buses + 1
        waiting = waiting - seats
    return buses

def students_per_bus(students, seats):
    return students // buses_needed(students, seats)

print(students_per_bus(30, 40))
```
>
> **Before running it**, write down the exception type, the failing function, and the chain of calls. Then run it, state a hypothesis, write one `assert` that tests it, run again, and only then fix the code.

> [!check]- Answer & Why  
> **Type:** `ZeroDivisionError`. **Failing function:** `students_per_bus`, on its `return` line. **Chain:** top level (`<module>`), then `students_per_bus`.
>
> `buses_needed` is not listed because it returned `0` before the division happened.
>
> **Hypothesis:** "`buses_needed(30, 40)` returns `0` because the loop only counts full buses, and `30 >= 40` is false at the start."
>
> **Check**, above the `print`:
>
> 
>
```python
assert buses_needed(30, 40) == 1, "30 students need 1 bus"
```
>
> **Fix:** `while waiting > 0:`. The loop now runs while anyone is still waiting, so leftovers get a bus. The script prints `30`.
>
> One more useful check is `buses_needed(41, 40) == 2`. The original code returns `1` there without any crash. Zero students would still divide by zero, which is a special case to handle separately.

> [!question] Problem 2: build a delayed failure  
> From a blank file, write a runnable script of your own in which:
>
> 1. One function produces a wrong value without raising.
> 2. A second function raises an exception because of that value.
> 3. An `assert` catches the wrong value before the second function runs.
>
> Predict the output with the `assert` present and with it removed. Then run both versions.

> [!check]- Answer & Why  
> Many answers work. Here is one:
>
> 
>
```python
def count_pairs(socks):
    return socks % 2

def cost_per_pair(price, pairs):
    return price // pairs

assert count_pairs(6) == 3, "6 socks make 3 pairs"
print(cost_per_pair(12, count_pairs(6)))
```
>
> **With the `assert`:** `AssertionError: 6 socks make 3 pairs`, raised at top level.
>
> **Without it:** `ZeroDivisionError`, raised inside `cost_per_pair`. The mistake is `%` (the remainder) in `count_pairs`, where `//` (whole groups) was needed.
>
> Your answer passes if the function that made the bad value is missing from the second traceback, and your `assert` points to it directly.

> [!question] Problem 3: transfer to a new case  
> A classmate's script stops with `AssertionError`:
>
> 
>
```python
def full_cartons(eggs, size):
    return eggs // size

assert full_cartons(17, 5) == 4, "17 eggs fill 4 cartons of 5"
```
>
> The function is meant to count **completely filled** cartons. The classmate says, "The assert failed, so I must change the function." What do you do?

> [!check]- Answer & Why  
> Change the **expectation**, not the function. By hand, three cartons hold 15 eggs and 2 are left over, so only 3 cartons are full. The correct check is:
>
> 
>
```python
assert full_cartons(17, 5) == 3, "17 eggs fill 3 cartons of 5"
```
>
> A failing `assert` shows that the code and the expectation disagree. It does not say which one is wrong. Go back to the stated rule and work the case by hand. The number 4 would be right for a different question: how many cartons are needed to hold every egg.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A traceback | Read the last line, then the frame just above it, then move upward |
| A bad value on the failing line | Ask which line made it, even if that function has already returned |
| An urge to edit | First say what you think is wrong and how you would test it |
| A wrong answer with no crash | Compute one case by hand and `assert` it |

**Invariants**

- The last line gives the type and message.
- The bottom `File` entry is where the exception surfaced.
- A traceback does not list calls that have already returned.
- A true `assert` is silent. A false one raises `AssertionError`.

**Error traps**

- Blaming the raising line without tracing its values.
- Making random edits until the crash disappears.
- Copying the program's own output into the expected value.
- Placing the `assert` below the line that crashes.

**The routine:** Name, Locate, Hypothesize, Check, then Edit and rerun.
