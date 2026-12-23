## Loops and Accumulators, Traced Line by Line

### Advance Organizer

**Goal.** From a blank file, you will write loops that find a **sum**, a **count**, and a **maximum** (the largest value). You will also predict their results by hand before running them.

**Refresher from ch00.it03.** An `if` line asks a True/False question, and its indented lines run only when the answer is True.

**When this applies.** Use a loop when the same steps must happen again and again. You could add 1, 2, and 3 like this:

```python
total = 0
total = total + 1
total = total + 2
total = total + 3
print(total)        # shows 6
```

(`print(...)` shows a value on the screen. Text after `#` is a **comment**, a note that Python ignores.)

Adding the numbers up to 1000 this way would take 1000 nearly identical lines. A **loop** lets you write the repeated line once.

| Term | Meaning |
| --- | --- |
| Loop | An instruction that repeats lines of code |
| Body | The indented lines that get repeated |
| Iteration | One run of the body |

Every value in this unit is a plain number, so you need nothing beyond Python itself.

> [!question] Entry Prediction  
> `for i in range(5):` means: take the numbers that `range(5)` supplies, one at a time, call the current one `i`, and run the body.
>
> 
>
```python
total = 0
for i in range(5):
    total = total + i
print(total)
```
>
> Write down two things before opening the answer: what gets printed, and which values `i` takes.

> [!check]- Answer & Why  
> It prints `10`. The name `i` takes the values **0, 1, 2, 3, 4**.
>
> `range(5)` supplies five numbers, starting at 0 and stopping *before* 5. So the sum is 0 + 1 + 2 + 3 + 4 = 10.
>
> If you answered 15, you assumed `range(5)` means 1 through 5. That is the most common first mistake with `range`.

### Conceptual Why + Worked Example

#### Step 1: `for` walks through a `range`

Run this and watch the output:

```python
for i in range(5):
    print(i)
print("done")
```

It shows `0`, `1`, `2`, `3`, `4`, each on its own line, then `done` once.

The syntax has five parts you must be able to type from memory:

1. The word `for`
2. A name you choose (the **loop variable**, here `i`)
3. The word `in`
4. A `range(...)`
5. A colon `:`, followed by an indented body

Before each iteration, Python binds `i` to the next number. When no numbers are left, it continues with the first unindented line.

`range` has three forms:

| Code | Numbers supplied | Rule |
| --- | --- | --- |
| `range(5)` | 0, 1, 2, 3, 4 | start at 0, stop before 5 |
| `range(2, 6)` | 2, 3, 4, 5 | start at 2, stop before 6 |
| `range(1, 10, 3)` | 1, 4, 7 | move in steps of 3, stop before 10 |
| `range(5, 0, -1)` | 5, 4, 3, 2, 1 | count down, stop before 0 |

**The stop number is never included.** This is why `range(5)` gives exactly five numbers. To get 1 through 5, write `range(1, 6)`.

#### Step 2: an accumulator remembers across iterations

An **accumulator** is a name that carries a running result from one iteration to the next. It always has three parts:

| Part | Where it goes | Why it goes there |
| --- | --- | --- |
| Start value | Before the loop | It must be set only once |
| Update | Inside the body | It must happen for every value |
| Use the result | After the loop | The result is complete only then |

The update `total = total + v` is **rebinding**, which you met in ch00.it02. Python first works out the right side using the object `total` currently names. It then points the name `total` at the result. You may also write the shorthand `total += v`, which does the same thing for numbers.

#### Step 3: the worked program

**Problem.** For each `i` from 1 to 5, make a value `v = (i * 7) % 10`. Find the sum of the values, how many are even, and the largest one.

Save this as `loops.py` and run it with `python loops.py`:

```python
total = 0                  # nothing added yet
even_count = 0             # nothing counted yet
largest = (1 * 7) % 10     # the first value, a real candidate

for i in range(1, 6):      # 1, 2, 3, 4, 5
    v = (i * 7) % 10       # this iteration's value
    total = total + v      # sum: add the value
    if v % 2 == 0:         # even means remainder 0
        even_count = even_count + 1   # count: add 1, not v
    if v > largest:        # found a bigger one?
        largest = v        # maximum: replace the old best

print("total:", total)
print("even count:", even_count)
print("largest:", largest)
```

(A comma inside `print` shows both items with a space between them.)

#### Step 4: trace it in a state table

A **trace table** records what each name refers to as the program runs. Write one row for the setup, then one row at the **end** of each iteration.

| Moment | `i` | `v` | `total` | `v` even? | `even_count` | `v > largest`? | `largest` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| before loop |  |  | 0 |  | 0 |  | 7 |
| iteration 1 | 1 | 7 | 7 | False | 0 | False | 7 |
| iteration 2 | 2 | 4 | 11 | True | 1 | False | 7 |
| iteration 3 | 3 | 1 | 12 | False | 1 | False | 7 |
| iteration 4 | 4 | 8 | 20 | True | 2 | True | 8 |
| iteration 5 | 5 | 5 | 25 | False | 2 | False | 8 |

The output is:

```plaintext
total: 25
even count: 2
largest: 8
```

**Why this works.** After every row, three statements are true: `total` is the sum of the values seen so far, `even_count` counts the even values seen so far, and `largest` is the biggest seen so far. When the loop ends, "so far" means "all of them".

#### Step 5: `while` repeats until a condition fails

A `for` loop fits when you know which numbers to walk through. A `while` loop fits when you **do not know the repeat count** in advance. It repeats as long as a condition is True.

**Problem.** How many times can you halve 20 (using `//`) before reaching 0?

```python
n = 20
steps = 0

while n > 0:            # checked before each iteration
    n = n // 2          # changes what the condition reads
    steps = steps + 1   # count this halving

print(steps)            # shows 5
```

| Check `n > 0` | `n` after body | `steps` after body |
| --- | --- | --- |
| before loop | 20 | 0 |
| True | 10 | 1 |
| True | 5 | 2 |
| True | 2 | 3 |
| True | 1 | 4 |
| True | 0 | 5 |
| False, so stop |  |  |

A loop **terminates** when it stops repeating. This one terminates because each iteration makes `n` smaller, so `n > 0` eventually becomes False.

#### Step 6: the condition is checked only at the top

A tempting belief is that Python leaves a `while` loop the instant the condition becomes False. It does not.

```python
x = 1
while x < 3:
    x = x + 5                      # x is now 6, so x < 3 is False
    print("still inside, x is", x) # this line STILL runs
print("after the loop")
```

The output is:

```plaintext
still inside, x is 6
after the loop
```

Python finishes the whole body, then goes back to the top and checks again.

```mermaid
flowchart TD
    A["Set up names before the loop"] --> B{"Check the condition"}
    B -- "True" --> C["Run the WHOLE body, top to bottom"]
    C -- "go back to the top" --> B
    B -- "False" --> D["Run the first line after the loop"]
```

### Faded Example

Now you supply the missing pieces. Trace on paper first, then type the finished program.

> [!question] Faded Step 1: sum, count, and maximum  
> For each `i` from 1 to 6, let `v = (i * 5) % 7`. Find the sum of the values, how many are **greater than 3**, and the largest one. Fill in blanks A to H.
>
> 
>
```python
total = ____                    # A
big_count = ____                # B
largest = ____                  # C

for i in range(____, ____):     # D
    v = (i * 5) % 7
    total = ____                # E
    if ____:                    # F
        big_count = ____        # G
    if ____:                    # H
        largest = v

print(total, big_count, largest)
```
>
> Then complete this table:
>
| `i` | `v` | `total` | `big_count` | `largest` |
| --- | --- | --- | --- | --- |
| before loop |  | ? | ? | ? |
| 1 | 5 | 5 | 1 | 5 |
| 2 | 3 | ? | ? | ? |
| 3 | ? | ? | ? | ? |
| 4 | ? | ? | ? | ? |
| 5 | ? | ? | ? | ? |
| 6 | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Blank | Code | Why |
| --- | --- | --- |
| A | `0` | Adding to 0 leaves the first value unchanged |
| B | `0` | Nothing has been counted yet |
| C | `(1 * 5) % 7` | The maximum starts at a value that really occurs |
| D | `1, 7` | The stop is excluded, so use 7 to include 6 |
| E | `total + v` | A sum adds the value |
| F | `v > 3` | Only these values are counted |
| G | `big_count + 1` | A count adds 1, whatever the value is |
| H | `v > largest` | Replace the best only when beaten |
>
| `i` | `v` | `total` | `big_count` | `largest` |
| --- | --- | --- | --- | --- |
| before loop |  | 0 | 0 | 5 |
| 1 | 5 | 5 | 1 | 5 |
| 2 | 3 | 8 | 1 | 5 |
| 3 | 1 | 9 | 1 | 5 |
| 4 | 6 | 15 | 2 | 6 |
| 5 | 4 | 19 | 3 | 6 |
| 6 | 2 | 21 | 3 | 6 |
>
> The program prints `21 3 6`.

> [!question] Faded Step 2: an unknown repeat count  
> Start at 1 and keep doubling until the number is **above** 100. Report that number and how many doublings it took. Fill in the three blanks.
>
> 
>
```python
n = 1
doublings = 0

while ____:
    n = ____
    doublings = ____

print(n, doublings)
```

> [!check]- Answer & Why
>
> 
>
```python
while n <= 100:
    n = n * 2
    doublings = doublings + 1
```
>
> It prints `128 7`. The values of `n` are 1, 2, 4, 8, 16, 32, 64, 128.
>
> The condition says when to **keep going**, which is the opposite of when to stop. You want to stop once `n > 100`, so you continue while `n <= 100`.

### Boundary Conditions & Failure Modes

#### Which loop?

| Situation | Use | Caution |
| --- | --- | --- |
| You know which numbers to visit | `for` with `range` | The stop number is excluded |
| You only know when to stop | `while` | The body must move toward making the condition False |

#### Trap 1: resetting the accumulator inside the loop

```python
for i in range(1, 4):
    total = 0             # wrong place: erased every iteration
    total = total + i
print(total)              # shows 3, not 6
```

#### Trap 2: starting a maximum at 0

The values `i * (i - 6)` for `i` from 1 to 5 are -5, -8, -9, -8, -5.

```python
largest = 0               # 0 is not one of the values
for i in range(1, 6):
    v = i * (i - 6)
    if v > largest:
        largest = v
print(largest)            # shows 0, but the correct answer is -5
```

Start from the first real value instead. This also means a maximum needs at least one value to exist.

#### Trap 3: a `while` that never ends

```python
n = 10
while n != 0:     # != means "is not equal to"
    n = n - 3     # 7, 4, 1, -2, -5, ... skips past 0
```

Here `n` changes, but it jumps over the only value that would stop the loop. The condition `n > 0` would stop it. A loop whose body changes nothing in the condition also never ends. If your program hangs, press **Ctrl+C** in the terminal. Python will show some error text, which you can ignore for now.

#### Boundary: zero iterations

A loop body may never run. `range(5, 5)` supplies no numbers, and `while n > 0` does nothing if `n` starts at 0. The accumulators keep their start values.

#### Boundary: changing `i` inside a `for`

```python
for i in range(3):
    print(i)      # shows 0, then 1, then 2
    i = 100       # rebinds the name only until the next iteration
```

The `range` decides the next number. Rebinding `i` does not change the range.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Start each program from an empty file.

> [!question] Exit Problem: trace, then write  
> For each `n` from 1 to 8, let `v = (n * 13) % 31`.
>
> 1. Fill in a trace table by hand for the sum of the values, the count of **odd** values, and the largest value.
> 2. Write `exit_loops.py` from a blank file so that it prints those three results.
> 3. Run it and compare the output with your table. If they differ, find the first row where they part.

> [!check]- Answer & Why
>
> 
>
```python
total = 0
odd_count = 0
largest = (1 * 13) % 31

for n in range(1, 9):
    v = (n * 13) % 31
    total = total + v
    if v % 2 == 1:
        odd_count = odd_count + 1
    if v > largest:
        largest = v

print(total, odd_count, largest)
```
>
| `n` | `v` | `total` | `odd_count` | `largest` |
| --- | --- | --- | --- | --- |
| before loop |  | 0 | 0 | 13 |
| 1 | 13 | 13 | 1 | 13 |
| 2 | 26 | 39 | 1 | 26 |
| 3 | 8 | 47 | 1 | 26 |
| 4 | 21 | 68 | 2 | 26 |
| 5 | 3 | 71 | 3 | 26 |
| 6 | 16 | 87 | 3 | 26 |
| 7 | 29 | 116 | 4 | 29 |
| 8 | 11 | 127 | 5 | 29 |
>
> The output is `127 5 29`. The range stops at 9 so that 8 is included. All three start values sit before the loop, and the `print` sits after it.

> [!question] Transfer: the digits of a number  
> Start with `number = 4075`. Write a program that finds how many digits it has, the sum of its digits, and its largest digit. Do not count the digits by eye in your code.
>
> Hints: `number % 10` gives the last digit, and `number // 10` removes it. Decide which kind of loop fits, and explain why.

> [!check]- Answer & Why
>
> 
>
```python
number = 4075
count = 0
total = 0
largest = 0

while number > 0:
    digit = number % 10
    count = count + 1
    total = total + digit
    if digit > largest:
        largest = digit
    number = number // 10

print(count, total, largest)
```
>
| `digit` | `number` after body | `count` | `total` | `largest` |
| --- | --- | --- | --- | --- |
| before loop | 4075 | 0 | 0 | 0 |
| 5 | 407 | 1 | 5 | 5 |
| 7 | 40 | 2 | 12 | 7 |
| 0 | 4 | 3 | 12 | 7 |
| 4 | 0 | 4 | 16 | 7 |
>
> The output is `4 16 7`.
>
> - **Why `while`:** the number of repeats depends on how long the number is.
> - **Why it terminates:** `number // 10` makes a positive number smaller every time, so it reaches 0.
> - **Why starting `largest` at 0 is safe here:** a digit is never negative, and there is at least one digit.
> - **Where it breaks:** if `number = 0`, the body never runs and `count` is 0, although "0" has one digit. An `if number == 0:` branch would be needed to handle that case.

### Retention Anchors

**Decision triggers**

- "For each number from a to b" means `for i in range(a, b + 1):`.
- "Keep going until something happens" means `while`, with the *keep going* condition.

**The three accumulators**

| Goal | Start value | Update |
| --- | --- | --- |
| Sum | `0` | `total = total + v` |
| Count | `0` | `count = count + 1` |
| Maximum | the first value | `if v > largest:` then `largest = v` |

**Invariant.** After each iteration, the accumulator holds the correct answer for the values seen so far.

**Error traps**

- `range(5)` is 0 to 4.
- Start values go before the loop, and final results are used after it.
- A `while` condition is checked only at the top of each iteration.
- Something in the body must move a `while` condition toward False.

**Recall drill for tomorrow.** Open a blank file and write all three accumulators for the numbers 1 to 10 without looking. You should get a sum of 55, a count of 10, and a maximum of 10.
