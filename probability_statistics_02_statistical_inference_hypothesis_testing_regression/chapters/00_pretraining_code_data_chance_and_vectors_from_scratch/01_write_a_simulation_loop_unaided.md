## Write a Simulation Loop Unaided

### Advance Organizer

**Goal.** Starting from an empty file, write a small program that walks through a collection of recorded results and counts or totals them. Then check by hand that it is right.

**What you already have**

- **Tracing code:** you can follow code line by line and say what each line does.
- **Running a script:** you can run a provided program and read what it prints.

**When this procedure applies.** You have many items and want **one answer** from them, such as "how many were heads?" or "what do these scores add up to?"

A *simulation* is a program that imitates a process many times and keeps track of what happened. This unit builds the keeping-track part, using results already written down for you. The code is Python 3.

**Three ideas to learn**

| Idea | Plain meaning |
| --- | --- |
| List and index | An ordered row of items, and the position number of each |
| Loop with a condition and an accumulator | Repeat for each item, decide whether it matters, and keep a running answer |
| Function with inputs and a return value | A named recipe that takes something in and hands an answer back |

**A common trap before you start:** "I can follow this code, so I can write it." Following means the lines are supplied for you. Writing means *you* supply each line, in order. You will practise both, and only the blank-page check shows that you can write.

---

> [!question] Entry Prediction  
> `"H"` means heads and `"T"` means tails. Text inside quotes is just text. A *function* (`def`) is a named recipe, `return` hands back its answer, and `==` asks "are these equal?"
>
> 
>
```python
def count_heads(flips):
    for flip in flips:
        count = 0
        if flip == "H":
            count = count + 1
    return count

print(count_heads(["H", "T", "H", "H"]))
```
>
> The list holds three heads. Write down what you think is printed, and why.

> [!check]- Answer & Why  
> It prints **1**, not 3.
>
> The line `count = 0` sits inside the loop, so it runs again for every item and erases what was counted before.
>
| Item | After `count = 0` | After the `if` |
| --- | --- | --- |
| `"H"` | 0 | 1 |
| `"T"` | 0 | 0 |
| `"H"` | 0 | 1 |
| `"H"` | 0 | **1** |
>
> Only the last item affects the answer. If you predicted 3, you probably read what the code was *meant* to do. A trace follows what it *does*.

---

### Conceptual Why + Worked Example

#### Step 1: A list and its indexes

A **list** is an ordered row of items, written inside square brackets.

```python
flips = ["H", "T", "H", "H"]
```

Each item has an **index**, which is its position number. Python starts counting at **0**.

| Index | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Item | `"H"` | `"T"` | `"H"` | `"H"` |

- `flips[0]` is the first item, `"H"`.
- `flips[1]` is the second item, `"T"`.
- `len(flips)` is the **length**, meaning the number of items. Here it is 4.
- `flips[len(flips) - 1]` is the last item, at index 3.

With $n$ items, the indexes run from $0$ to $n - 1$. There is **no** `flips[4]`, and asking for it stops the program with an `IndexError`.

An **empty list**, written `[]`, has length 0. It has no first item and no last item.

#### Step 2: The five questions

Before writing any code, answer these in plain words.

| Question | Answer for "count the heads" |
| --- | --- |
| 1. What goes in? | A list of flips |
| 2. What do I hold before looking at anything? | A count of 0 |
| 3. Which items do I visit? | Every one, once |
| 4. What do I do with each? | If it is heads, add 1 |
| 5. What comes out, and when? | The count, after the last item |

#### Step 3: Turn each answer into a line

```python
def count_heads(flips):        # 1. name the recipe and its input
    count = 0                  # 2. start BEFORE the loop: happens once
    for flip in flips:         # 3. take each item in order
        if flip == "H":        # 4. condition: does this item matter?
            count = count + 1  #    update the running answer
    return count               # 5. AFTER the loop: hand back the answer
```

**The words used**

- **Input:** `flips` is a name for whatever list you hand to the function.
- **Call:** `count_heads(["T", "H"])` runs the recipe on that list.
- **Return value:** what the call hands back, here `1`.
- **Loop:** `for flip in flips:` repeats the indented lines once per item. Each repeat is a **pass**.
- **Condition:** the `if` line is either true or false. Its indented line runs only when true.
- **Accumulator:** `count`, the variable (named storage) that carries the running answer from one pass to the next.

`count = count + 1` is **not an equation**. Solving it as one would give $0 = 1$. It is an instruction: take the old value, add 1, and store the result under the same name. A single `=` stores, while `==` compares.

**Indentation** (the spaces at the start of a line) decides what belongs to what. Use 4 spaces per level. Lines that open a block (`def`, `for`, `if`) end with a colon.

#### Step 4: See the shape

```mermaid
flowchart TD
    A["Receive the list"] --> B["Set count to 0 (once)"]
    B --> C{"Any item not yet visited?"}
    C -- yes --> D["Take the next item"]
    D --> E{"Is it H?"}
    E -- yes --> F["Add 1 to count"]
    E -- no --> C
    F --> C
    C -- no --> G["Return count"]
```

The arrows going back lead to the question "any item left?" They never lead to "set count to 0". That is why the count survives between passes.

#### Step 5: Trace it

Call `count_heads(["H", "T", "H", "H"])`.

| Moment | Index | `flip` | `flip == "H"` | `count` afterwards |
| --- | --- | --- | --- | --- |
| Before the loop | none | none | none | 0 |
| Pass 1 (first index) | 0 | `"H"` | True | 1 |
| Pass 2 | 1 | `"T"` | False | 1 |
| Pass 3 | 2 | `"H"` | True | 2 |
| Pass 4 (last index) | 3 | `"H"` | True | 3 |
| `return` | none | none | none | **3** |

**Why it works:** after every pass, `count` equals the number of heads **among the items visited so far**. It is true at the start (nothing visited, count 0), and each pass keeps it true. So when every item has been visited, it is the answer for the whole list.

#### Step 6: Check the edges

Add these lines below the function, without indentation, and run the file.

```python
print(count_heads(["H", "T", "H", "H"]))  # expect 3: ordinary case
print(count_heads([]))                    # expect 0: empty list
print(count_heads(["H", "T", "T"]))       # expect 1: only the first index matches
print(count_heads(["T", "T", "H"]))       # expect 1: only the last index matches
```

For `[]`, the loop makes zero passes, so the starting 0 is returned. Write the expected answers **before** running. Otherwise it is easy to accept whatever appears.

#### Step 7: Visiting by index

Sometimes you need the position as well as the item. `range` supplies the position numbers.

| Code | Numbers produced when the length is 4 |
| --- | --- |
| `range(len(flips))` | 0, 1, 2, 3 |
| `range(1, len(flips))` | 1, 2, 3 |
| `range(len(flips) - 1)` | 0, 1, 2 |

`range` stops **before** the end number. With two numbers, the first is where it starts.

```python
def count_heads_by_index(flips):
    count = 0
    for i in range(len(flips)):   # i is the index: 0, 1, 2, ...
        if flips[i] == "H":       # look up the item at that index
            count = count + 1
    return count
```

> [!question] Blank-page rehearsal  
> Cover everything above. In an empty file, write `count_tails(flips)`. Then run it on `[]`, `["T", "H"]` and `["H", "T"]`, writing the expected answers first.

> [!check]- Answer & Why
>
> 
>
```python
def count_tails(flips):
    count = 0
    for flip in flips:
        if flip == "T":
            count = count + 1
    return count
```
>
> Expected: `0`, `1`, `1`. The last two tests put the only match at the first and then the last position.
>
> If you could trace `count_heads` but stalled here, that is the gap between following and writing. Say the five questions aloud, type them as lines starting with `#` (notes Python ignores), and write one line of code under each.

---

### Faded Example

#### Part A: Total instead of count

A count adds **1** per item. A total adds **the item's own value**.

> [!question] Fill the three blanks
>
> 
>
```python
def total_points(scores):
    total = ______            # (1)
    for score in scores:
        total = ______        # (2)
    return ______             # (3)
```
>
> Then trace `total_points([4, 0, 7])`.

> [!check]- Answer & Why
>
> 1. `0`: before visiting anything, nothing has been added.
> 2. `total + score`: keep the old total and add this item. Writing only `score` would throw the earlier items away.
> 3. `total`: hand back the running answer after the loop.
>
> Trace: 0, then 4, then 4, then **11**. For `[]` the answer is 0.

#### Part B: Two inputs and a condition

> [!question] Write every missing line  
> Count the scores that are **at least** `cutoff`. The symbol `>=` means "greater than or equal to". Keep the indentation shown.
>
> 
>
```python
def count_at_least(scores, cutoff):
    ______                    # (1) starting answer
    ______                    # (2) visit each item
        ______                # (3) does it matter?
            ______            # (4) update
    ______                    # (5) hand back
```
>
> Predict `count_at_least([5, 8, 6, 8], 6)` before running it.

> [!check]- Answer & Why
>
> 
>
```python
def count_at_least(scores, cutoff):
    count = 0
    for score in scores:
        if score >= cutoff:
            count = count + 1
    return count
```
>
> The result is **3**: the items 8, 6 and 8 qualify.
>
> - `>=` includes the 6. Using `>` would give 2.
> - `cutoff` is an input, so the same function works for any cutoff.
> - Line (5) lines up with `for`, so it runs after the loop has finished.

---

### Boundary Conditions & Failure Modes

#### Loops that break

| Mistake | What happens | A test that exposes it |
| --- | --- | --- |
| `count = 0` inside the loop | Answer is only ever 0 or 1; `[]` causes an error | `["H", "T", "T"]` |
| `return` inside the loop | Can stop before all items are visited | `["T", "H"]` |
| `print(count)` in place of `return count` | A number appears, but the call hands back `None` (Python's "nothing") | Store the result, then use it |
| `range(1, len(flips))` when every item is needed | Skips the first item | `["H", "T"]` |
| `range(len(flips) - 1)` | Skips the last item | `["T", "H"]` |
| `range(len(flips) + 1)` | `IndexError` | Any list |

**"Resetting inside the loop makes no difference" is false.** It can *look* true: the faulty version gives correct answers for `[]`-free lists such as `["T", "T", "H"]` or `["T", "T"]`. One passing test does not show that a loop is right.

On `[]`, the faulty version never creates `count`, so `return count` fails with `UnboundLocalError`.

#### Where the pattern needs more care

- **Starting at 0 is not always right.** To find the *largest* item, starting with `largest = 0` returns 0 for `[-5, -2, -9]`, a number that is not even in the list. An empty list has no largest item at all.
- **Text must match exactly.** `"h" == "H"` is false, so a lowercase entry is silently left out of the count.
- **Decimal totals can be very slightly off.** Adding 0.1, 0.2 and 0.3 in a loop gives `0.6000000000000001`, because the computer stores most decimals approximately.
- **A negative index does not raise an error here.** `flips[-1]` means the last item. A calculation that accidentally produces index -1 can give a wrong answer without any warning.

---

### Exit Check (Unassisted Problem & Transfer)

Work from an empty file, with this page closed apart from the question. You pass if your code gives every expected answer **and** you can explain the starting value and the items visited.

> [!question] Exit 1: Unassisted problem  
> A shop records sales as positive numbers and refunds as negative numbers. Write `total_refunds(transactions)`, which returns the total of the negative numbers only.
>
> Before running:
>
> 1. Hand-trace `[-7, 4, -2]`.
> 2. Choose your own tests for the empty list, a match only at the first index, and a match only at the last index. Write the expected answers.

> [!check]- Answer & Why
>
> 
>
```python
def total_refunds(transactions):
    total = 0
    for amount in transactions:
        if amount < 0:
            total = total + amount
    return total
```
>
> **Trace:** start 0. After -7 the total is -7. The 4 is skipped. After -2 the total is **-9**.
>
> **Sample tests**
>
| Input | Expected | What it checks |
| --- | --- | --- |
| `[]` | 0 | Zero passes |
| `[-7, 4]` | -7 | First index |
| `[4, -7]` | -7 | Last index |
>
> The total starts at 0 before the loop so that it is set once and also answers the empty case. The condition `amount < 0` keeps sales out.

> [!question] Exit 2: Transfer to a new case  
> Write `count_changes(flips)`, which returns how many times a flip differs from the flip **just before it**. For `["H", "H", "T", "T", "H"]` the answer is 2. The symbol `!=` means "is not equal to".
>
> Decide which indexes to visit, and test `[]`, `["H"]` and `["H", "H", "T"]`.

> [!check]- Answer & Why
>
> 
>
```python
def count_changes(flips):
    changes = 0
    for i in range(1, len(flips)):
        if flips[i] != flips[i - 1]:
            changes = changes + 1
    return changes
```
>
> **Expected:** `[]` gives 0, `["H"]` gives 0, and `["H", "H", "T"]` gives 1.
>
> **Why start at 1:** the first item has nothing before it. Starting at 0 would compare `flips[0]` with `flips[-1]`, which is the *last* item. On `["H", "H", "T"]` that gives 2 instead of 1, with no error message.
>
> **Why stop at the length:** `range` already stops at the last valid index, so the final pair is included.
>
> The accumulator is the same as before. What changed is that each decision uses **two neighbouring items**, so the set of indexes to visit changed too.

If either exit failed, note which of the five questions you answered wrongly, wait a while, and rewrite the function from an empty file. Copying the key does not count as a pass.

---

### Retention Anchors

**Decision triggers**

| When you need | Use |
| --- | --- |
| "How many ...?" | Start at 0, add 1 |
| "How much altogether?" | Start at 0, add the item |
| "Only those that ..." | Put an `if` inside the loop |
| "Compare with the previous item" | Loop by index, starting at 1 |

**The skeleton, in words:** name and inputs → start the running answer → visit items → decide and update → return.

**The invariant** (the statement that stays true): after each pass, the accumulator holds the correct answer for the items visited so far.

**Placement rule**

- Set up **before** the loop.
- Update **inside** the loop.
- Return **after** the loop.

**Edge routine:** test the empty list, a match only at the first index, and a match only at the last index.

**Error traps**

- Being able to trace a loop does not show that you can write it.
- Moving `count = 0` into the loop changes the result.
- `print` shows a value, while `return` hands it back.
- Indexes start at 0 and end at $n - 1$.

**Next unit, Randomness You Can Replay:** you will have the computer produce the results, and loops like these will keep track of them.
