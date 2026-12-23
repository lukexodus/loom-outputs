## Lists, Methods, and Slices

### Advance Organizer

**Goal.** From a blank file, you will build a list, edit it, cut pieces out of it, and predict the result before running the code.

**Prerequisites, refreshed.**

- From *Small Programs from Memory*: you can write a `.py` file, run it with `python file.py`, and check results with `assert`.
- From *Grids on Paper*: a grid of shape `(rows, columns)` can be stored in one line, with position `row * n_cols + col`, counting from zero.

**When this applies.** Use a list when you have several values whose **order** matters and whose number may change, such as readings, a waiting line, or the cells of a grid.

A **list** is an ordered collection of values, written in square brackets: `[10, 20, 30]`. Each value in it is called an **element**. `len(items)` tells you how many elements there are.

> [!question] Entry Prediction  
> Write down both printed lines before reading on.
>
> 
>
```python
scores = [70, 95, 80]
front = scores[0:2]
front[0] = 0
print(scores)
scores = scores.sort()
print(scores)
```

> [!check]- Answer & Why
>
> 
>
```
[70, 95, 80]
None
```
>
> - `scores[0:2]` builds a **new** list, `[70, 95]`. Changing that new list leaves `scores` alone.
> - `scores.sort()` reorders the existing list and hands back `None`, Python's "no value here" value. `scores = ...` then rebinds the name to `None`, so you lose your way to reach the sorted list.
>
> If you guessed differently, that is useful: these are the two traps this unit removes.

---

### Conceptual Why + Worked Example

#### Part 1: Positions

Each element has a numbered position called its **index**. Counting from the front starts at `0`. Counting from the back starts at `-1`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 190" width="100%" role="img" aria-label="List index ruler (svg_diagram)">  
<title>List index ruler (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor" text-anchor="middle">  
<text x="270" y="18">items = [10, 20, 30, 40, 50, 60] (svg_diagram)</text>  
<text x="45" y="47">index</text>  
<text x="115" y="47">0</text><text x="185" y="47">1</text><text x="255" y="47">2</text><text x="325" y="47">3</text><text x="395" y="47">4</text><text x="465" y="47">5</text>  
<rect x="150" y="55" width="210" height="40" fill="currentColor" fill-opacity="0.15" />  
<g fill="none" stroke="currentColor"><rect x="80" y="55" width="70" height="40" /><rect x="150" y="55" width="70" height="40" /><rect x="220" y="55" width="70" height="40" /><rect x="290" y="55" width="70" height="40" /><rect x="360" y="55" width="70" height="40" /><rect x="430" y="55" width="70" height="40" /></g>  
<text x="115" y="80">10</text><text x="185" y="80">20</text><text x="255" y="80">30</text><text x="325" y="80">40</text><text x="395" y="80">50</text><text x="465" y="80">60</text>  
<text x="45" y="115">from end</text>  
<text x="115" y="115">-6</text><text x="185" y="115">-5</text><text x="255" y="115">-4</text><text x="325" y="115">-3</text><text x="395" y="115">-2</text><text x="465" y="115">-1</text>  
<path d="M150 130 L150 140 L360 140 L360 130" fill="none" stroke="currentColor" />  
<text x="255" y="160">items[1:4] takes positions 1, 2, 3</text>  
<text x="430" y="180">position 4 is the stop: not taken</text>  
</g>  
</svg>

So `items[0]` is `10`, `items[-1]` is `60`, and for a negative index the real position is `len(items) + index`.

#### Part 2: Method calls

A **method** is a function that belongs to a particular kind of object. You call it with a dot:

```python
items.append(70)
#  ^      ^    ^
#  |      |    argument
#  |      method name
#  the object it works on
```

Save this as `readings.py` and run `python readings.py`. The `==` between two lists asks whether they hold equal elements in the same order.

```python
readings = [22, 19, 25, 19, 30]
assert len(readings) == 5
assert readings[-1] == 30            # last element, whatever the length

readings[0] = 23                     # replace one element by position
assert readings == [23, 19, 25, 19, 30]

readings.append(27)                  # add at the back
assert readings == [23, 19, 25, 19, 30, 27]

readings.insert(1, 21)               # put 21 BEFORE position 1
assert readings == [23, 21, 19, 25, 19, 30, 27]

readings.remove(19)                  # delete the first element EQUAL to 19
assert readings == [23, 21, 25, 19, 30, 27]

newest = readings.pop()              # take off the last element and keep it
assert newest == 27
assert readings == [23, 21, 25, 19, 30]

last_three = readings[-3:]           # new list: from 3rd-from-end onward
assert last_three == [25, 19, 30]

ranked = sorted(last_three)          # new sorted list
assert ranked == [19, 25, 30]
assert last_three == [25, 19, 30]    # input was left alone

result = last_three.sort()           # sorts last_three itself
assert result is None                # "is None" asks: is this the None value?
assert last_three == [19, 25, 30]
assert readings == [23, 21, 25, 19, 30]  # the slice was separate all along

print("all checks passed")
```

Notice the difference between `insert(1, 21)` and `remove(19)`: `insert` takes a **position**, while `remove` takes a **value**. Use `pop(i)` to remove by position.

#### Part 3: Change in place, or build a new list?

**In place** means the operation edits the existing list itself.

```mermaid
flowchart TD
    A["items holds [3, 1, 2]"] --> B["items.sort()"]
    A --> C["sorted(items)"]
    B --> D["items now holds [1, 2, 3]<br/>the call hands back None"]
    C --> E["items still holds [3, 1, 2]<br/>the call hands back a new list [1, 2, 3]"]
```

| You write | Does `items` change? | What you get back |
| --- | --- | --- |
| `items.append(x)` | Yes, `x` goes at the end | `None` |
| `items.insert(i, x)` | Yes, `x` goes before position `i` | `None` |
| `items.remove(x)` | Yes, first `x` is deleted | `None` |
| `items.sort()` | Yes, reordered low to high | `None` |
| `items.reverse()` | Yes, order flipped | `None` |
| `items.pop()` or `items.pop(i)` | Yes, one element leaves | **The removed element** |
| `items[a:b:s]` | No | New list |
| `items + other` | No | New list |
| `sorted(items)` | No | New list |

**Why it matters:** the left side of `=` should receive something useful.

```python
items.sort()                 # right: stands alone
ordered = sorted(items)      # right: keeps both versions
items = items.sort()         # wrong: items becomes None
```

> **Misconception: "A slice is a live window onto the original list."**  
> It is not. A list slice builds a new list at the moment it runs. Later, replacing or adding elements in the slice does not touch the original, and editing the original does not update the slice.

#### Part 4: Predicting any slice

A **slice** `items[start:stop:step]` means: begin at `start`, move by `step`, and quit **before** reaching `stop`. A missing `step` is `1`.

Follow this recipe, where `n = len(items)`:

1. **Direction.** Check the sign of `step`.
2. **Written bounds.** If a bound is negative, add `n`. Then **clip** it, meaning pull it back into the allowed range.
3. **Missing bounds.** Use the default directly, without adding `n`.
4. **Walk.** Collect elements, stopping before `stop`.

| Direction | Allowed range | Default `start` | Default `stop` |
| --- | --- | --- | --- |
| `step > 0` (forward) | `0` to `n` | `0` | `n` |
| `step < 0` (backward) | `-1` to `n - 1` | `n - 1` | `-1` |

In the backward row, the computed `-1` means "just past the front." It differs from a `-1` that **you** type, which step 2 turns into `n - 1`.

Worked traces with `items = [10, 20, 30, 40, 50, 60]`, so `n = 6`:

| Slice | Start, stop after the recipe | Positions visited | Result |
| --- | --- | --- | --- |
| `items[1:4]` | 1, 4 | 1, 2, 3 | `[20, 30, 40]` |
| `items[-100:3]` | -94 clips to **0**, 3 | 0, 1, 2 | `[10, 20, 30]` |
| `items[4:100]` | 4, 100 clips to **6** | 4, 5 | `[50, 60]` |
| `items[-2:]` | 4, 6 | 4, 5 | `[50, 60]` |
| `items[3:1]` | 3, 1 | none, already past stop | `[]` |
| `items[1::2]` | 1, 6 | 1, 3, 5 | `[20, 40, 60]` |
| `items[::-1]` | 5, -1 | 5, 4, 3, 2, 1, 0 | `[60, 50, 40, 30, 20, 10]` |
| `items[100:-100:-2]` | **5**, **-1** | 5, 3, 1 | `[60, 40, 20]` |

**Why exclude the stop?** It makes pieces fit together. `items[:k] + items[k:]` rebuilds the whole list, with nothing repeated or lost.

---

### Faded Example

The recipe and traces are above. Now you supply the missing code.

> [!question] Fill the blanks: rows and columns of a flat grid  
> This grid has shape `(3, 4)`. Each value is `10 * row + col`, so you can read its location from the number.
>
> 
>
```python
def get_row(flat, n_cols, r):
    start = ______
    stop = ______
    return flat[start:stop]

def get_col(flat, n_cols, c):
    return flat[______ : : ______]

flat = [0, 1, 2, 3,
        10, 11, 12, 13,
        20, 21, 22, 23]

assert get_row(flat, 4, 1) == [10, 11, 12, 13]
assert get_col(flat, 4, 2) == [2, 12, 22]
```

> [!check]- Answer & Why
>
> 
>
```python
start = r * n_cols
stop = start + n_cols
return flat[c::n_cols]
```
>
> - Row `r` begins at row-major position `r * n_cols + 0` and is `n_cols` elements long. Because the stop is excluded, `start + n_cols` is exactly right.
> - A column begins at position `c`. Moving down one row means jumping `n_cols` positions, so that is the step.

> [!question] Fill the blanks: list edits
>
> 
>
```python
log = [1, 2, 3]
log.______(4)
assert log == [1, 2, 3, 4]
log.______(0, 0)
assert log == [0, 1, 2, 3, 4]
gone = log.______(0)
assert gone == 0 and log == [1, 2, 3, 4]
newest_first = log[______]
assert newest_first == [4, 3, 2, 1] and log == [1, 2, 3, 4]
```

> [!check]- Answer & Why  
> In order: `append`, `insert`, `pop`, `::-1`.
>
> - `insert(0, 0)` means "put the value 0 before position 0."
> - `pop(0)` removes by position **and** hands the element back, which `gone` needs.
> - `log[::-1]` builds a reversed new list. `log.reverse()` would change `log` and fail the last check.

---

### Boundary Conditions & Failure Modes

#### Errors you will see, and silent surprises

| Code | What happens |
| --- | --- |
| `items[99]` on a short list | `IndexError`: a single index is **not** clipped |
| `items[99:]` | `[]`, no error: slice bounds **are** clipped |
| `items.remove(x)` when `x` is absent | `ValueError` |
| `[].pop()` | `IndexError` |
| `items[::0]` | `ValueError`: a zero step never moves |
| `items[-0:]` | The **whole** list, because `-0` is just `0` |
| `items.insert(-1, x)` | `x` lands **before** the last element, not at the end |

These slice rules describe Python lists. NumPy arrays, which you meet later, treat slices differently, so do not assume a slice there is a separate new list.

#### Front edits shift everything after them

Positions must stay numbered `0, 1, 2, ...` without gaps. Here is `insert(0, 5)` on `[10, 20, 30]`:

| Stage | pos 0 | pos 1 | pos 2 | pos 3 |
| --- | --- | --- | --- | --- |
| Before | 10 | 20 | 30 |  |
| Shift all three right | (free) | 10 | 20 | 30 |
| Write the new value | 5 | 10 | 20 | 30 |

`pop(0)` does the reverse and shifts every remaining element left. `append(x)` and `pop()` work at the back and normally shift nothing. (Python occasionally has to move a growing list to get more room, but rarely enough that the average cost per `append` stays constant.)

Building `n` elements by front insertion takes `0 + 1 + ... + (n - 1) = n(n - 1)/2` shifts, which is **quadratic** growth. Measure it with `front_cost.py`:

```python
import time

def build_back(n):
    items = []                 # an empty list
    for i in range(n):
        items.append(i)
    return items

def build_front(n):
    items = []
    for i in range(n):
        items.insert(0, i)
    return items

assert build_back(4) == [0, 1, 2, 3]
assert build_front(4) == [3, 2, 1, 0]

n = 20000
start = time.perf_counter()
build_back(n)
middle = time.perf_counter()
build_front(n)
end = time.perf_counter()
print(n, middle - start, end - middle)
```

> [!question] Predict, then run  
> You change `n` to `80000`, four times larger. How should each time grow?

> [!check]- Answer & Why  
> The back-building time should grow about 4 times (linear). The front-building time should grow far more, about 16 times or higher (quadratic). Exact timings vary by computer, and very short timings are noisy. Higher than 16 can happen when the larger list no longer fits in the processor's fast memory.

#### Shape debugging: slices do not check your grid

> [!question] Find the bug  
> The grid should have shape `(3, 4)`, but one value went missing.
>
> 
>
```python
flat = [0, 1, 2, 3,
        10, 11, 13,
        20, 21, 22, 23]
print(flat[4:8])     # row 1
print(flat[8:12])    # row 2
```
>
> What prints? Write one line that would have caught the problem early.

> [!check]- Answer & Why
>
> 
>
```
[10, 11, 13, 20]
[21, 22, 23]
```
>
> Every value after the gap moved one position earlier, so row 1 stole `20`, and row 2 is short. No error appears because slices clip.
>
> 
>
```python
assert len(flat) == n_rows * n_cols     # with n_rows = 3, n_cols = 4
```
>
> A correct length does not prove the values are in the right order, but a wrong length proves the shape is wrong.

Bad row and column numbers can also fail silently on a correct 12-element grid. `get_row(flat, 4, -1)` becomes `flat[-4:0]`, which is `[]`. `get_col(flat, 4, 4)` returns `[10, 20]`, although column 4 does not exist. Guard with checks such as `assert c >= 0 and c < n_cols`.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Use no notes and no autocomplete. You pass when your predictions match and every `assert` you wrote succeeds.

> [!question] A. Predict without running  
> `v = [5, 6, 7, 8, 9]`
>
> 1. `v[-2]`
> 2. `v[-20:2]`
> 3. `v[3:50]`
> 4. `v[::-2]`
> 5. `v[1:-1]`
> 6. `v[50:1:-1]`
> 7. `v[1:4:-1]`
> 8. `v[-50]`

> [!check]- Answer & Why
>
> 1. `8`: position `5 - 2 = 3`.
> 2. `[5, 6]`: start `-15` clips to `0`.
> 3. `[8, 9]`: stop `50` clips to `5`.
> 4. `[9, 7, 5]`: visits positions 4, 2, 0.
> 5. `[6, 7, 8]`: stop `-1` becomes `4`, which is excluded.
> 6. `[9, 8, 7]`: start clips to `4`, then visits 4, 3, 2.
> 7. `[]`: a backward walk from 1 cannot head toward 4.
> 8. `IndexError`: single indexes are not clipped.

> [!question] B. Write `ticket_line.py` from a blank file  
> **Part 1.** Start with tickets `101, 102, 103`. Then do the following, with an `assert` after each step:
>
> 1. Ticket 104 joins the back.
> 2. Ticket 100 is let in at the front.
> 3. The front ticket is served: remove it and store it in `served`.
> 4. Ticket 102 gives up and leaves.
> 5. Make `next_two` from the first two tickets. Change its first element to 999 and check that the line did not change.
>
> **Part 2.** Write and test two functions. Neither may change its input.
>
> - `last_k`: given a list and `k` (zero or more), return the last `k` elements. If `k` exceeds the length, return them all.
> - `top_three`: given a list of scores, return up to three of the highest, largest first.

> [!check]- Answer & Why
>
> 
>
```python
def last_k(items, k):
    if k == 0:
        return []
    return items[-k:]

def top_three(scores):
    return sorted(scores)[::-1][:3]

line = [101, 102, 103]
line.append(104)
assert line == [101, 102, 103, 104]
line.insert(0, 100)
assert line == [100, 101, 102, 103, 104]
served = line.pop(0)
assert served == 100 and line == [101, 102, 103, 104]
line.remove(102)
assert line == [101, 103, 104]
next_two = line[:2]
next_two[0] = 999
assert next_two == [999, 103] and line == [101, 103, 104]

data = [1, 2, 3]
assert last_k(data, 0) == []
assert last_k(data, 2) == [2, 3]
assert last_k(data, 10) == [1, 2, 3]
assert data == [1, 2, 3]

scores = [70, 95, 80, 95]
assert top_three(scores) == [95, 95, 80]
assert top_three([4]) == [4]
assert top_three([]) == []
assert scores == [70, 95, 80, 95]
print("all checks passed")
```
>
> - `last_k` needs the `k == 0` case because `items[-0:]` is everything.
> - `top_three` uses `sorted`, which leaves the input alone. The `[::-1]` puts the largest first, and `[:3]` is safe on short lists because slices clip.
> - Other solutions are fine if they pass all of these checks.

> [!question] C. Transfer: a rotating duty roster  
> Write `rotate_left`: given a list and `k` (zero or more), return a new list with the first `k` turns moved to the end. `[1, 2, 3, 4]` with `k = 1` gives `[2, 3, 4, 1]`. It must also work when `k = 6`, and when the list is empty. Write your own tests.

> [!check]- Answer & Why
>
> 
>
```python
def rotate_left(items, k):
    if len(items) == 0:
        return []
    k = k % len(items)
    return items[k:] + items[:k]

assert rotate_left([1, 2, 3, 4], 1) == [2, 3, 4, 1]
assert rotate_left([1, 2, 3, 4], 6) == [3, 4, 1, 2]
assert rotate_left([1, 2, 3, 4], 4) == [1, 2, 3, 4]
assert rotate_left([], 3) == []
```
>
> - Without `%`, `k = 6` gives `[] + [1, 2, 3, 4]` because of clipping. There is no error, only a wrong answer.
> - `%` turns 6 turns on 4 people into 2 turns.
> - The empty-list check must come first, since `k % 0` raises `ZeroDivisionError`.

If you missed any of A, redo the four-step recipe on paper. If B or C failed, delete your file and rewrite it from blank tomorrow.

---

### Retention Anchors

**Decision triggers**

| When you want to... | Reach for |
| --- | --- |
| Add at the back | `append(x)` |
| Add at a position | `insert(i, x)` |
| Remove by position and keep the element | `pop(i)` |
| Remove by value | `remove(x)` |
| Reorder this list | `sort()` or `reverse()`, alone on a line |
| Keep the original order too | `sorted(items)` or `items[::-1]` |
| Take a piece | `items[start:stop:step]` |

**Invariants**

- Positions run from `0` to `len(items) - 1`.
- The stop of a slice is never included.
- A list slice is a new list.

**Error traps**

- `items = items.sort()` loses your list and leaves `None`.
- `items[-0:]` is the whole list.
- Slices clip silently, so check lengths when the shape matters.
- Repeated `insert(0, x)` or `pop(0)` on a large list is slow because elements keep shifting.
