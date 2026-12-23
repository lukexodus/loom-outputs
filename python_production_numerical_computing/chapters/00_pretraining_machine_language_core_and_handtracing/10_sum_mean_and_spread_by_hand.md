## Sum, Mean, and Spread by Hand

### Advance Organizer

**Goal:** Given four numbers, compute their **mean** (center) and **standard deviation** (spread) in a table, then write the loops from a blank file.

**What you need:**

- **Functions (ch00.it05):** a function takes inputs, uses local names, and hands a result back with `return`.
- **Imports (ch00.it07):** `import math` makes Python's standard math tools available, including the square root `math.sqrt`.
- **Arithmetic:** add, subtract, multiply and divide. The *square* of a number is the number times itself. The *square root* undoes that, so $\sqrt{9} = 3$.

**Link back to ch00.it04:** every loop here is an **accumulator**, a name that starts at a value and is updated on each pass.

**When to use this:** you have a group of measurements in the same unit, and you want to know where their center is and how far they sit from it.

> [!question] Entry Prediction  
> You waited for a bus on four days: **2, 4, 4, 10** minutes.
>
> 1. What is the average wait?
> 2. Subtract that average from each wait, then average those four differences. Will the result tell you how spread out the waits are?

> [!check]- Answer & Why
>
> 1. $(2 + 4 + 4 + 10) / 4 = 5$ minutes.
> 2. No. The differences are $-3, -1, -1, +5$, and they add to $0$. The values below 5 cancel the value above it.

### Conceptual Why + Worked Example

**Step 1: the mean.** The **mean** is the sum divided by the count. It answers: "If the total were shared equally, how much would each item get?"

$$
\text{mean} = \frac{2 + 4 + 4 + 10}{4} = \frac{20}{4} = 5
$$

**Step 2: deviations.** A **deviation** is one value minus the mean. A negative sign means below the mean, and a positive sign means above it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 170" width="100%" role="img" aria-label="Deviations from the mean on a number line (svg_diagram)">  
<title>Deviations from the mean (svg_diagram)</title>  
<g stroke="currentColor" fill="currentColor" font-family="sans-serif" font-size="13">  
<line x1="40" y1="120" x2="535" y2="120" />  
<circle cx="130" cy="108" r="6" />  
<circle cx="220" cy="108" r="6" />  
<circle cx="220" cy="93" r="6" />  
<circle cx="490" cy="108" r="6" />  
<line x1="265" y1="25" x2="265" y2="125" stroke-dasharray="5 4" />  
<line x1="265" y1="75" x2="130" y2="75" />  
<line x1="265" y1="60" x2="220" y2="60" />  
<line x1="265" y1="40" x2="490" y2="40" />  
<g stroke="none" text-anchor="middle">  
<text x="130" y="140">2</text>  
<text x="220" y="140">4</text>  
<text x="265" y="140">mean 5</text>  
<text x="490" y="140">10</text>  
<text x="165" y="70">−3</text>  
<text x="232" y="53">−1 (×2)</text>  
<text x="380" y="33">+5</text>  
<text x="280" y="163">Deviations from the mean (svg_diagram)</text>  
</g>  
</g>  
</svg>

The left side has total distance $3 + 1 + 1 = 5$, and the right side has $5$. The mean is the balance point, so **raw deviations always add to zero**. Their average cannot measure spread, however wide the data is.

**Step 3: square, average, take the root.** Squaring makes every deviation zero or positive, so nothing cancels. The average of the squares is called the **variance**. Its unit is minutes squared, so take the square root to get back to minutes. That result is the **standard deviation (SD)**.

| Value | Deviation (value − 5) | Squared |
| --- | --- | --- |
| 2 | −3 | 9 |
| 4 | −1 | 1 |
| 4 | −1 | 1 |
| 10 | +5 | 25 |
| **Sum: 20** | **Sum: 0** | **Sum: 36** |

$$
\text{variance} = \frac{36}{4} = 9 \qquad \text{SD} = \sqrt{9} = 3 \text{ minutes}
$$

SD is a typical *size* of deviation that gives large deviations extra weight. It is not the plain average distance, which here would be $(3+1+1+5)/4 = 2.5$.

**The order matters**

```mermaid
flowchart TD
    A[Four values] --> B[Pass 1: add them]
    B --> C[Mean = sum / count]
    C --> D[Pass 2: value minus mean]
    A --> D
    D --> E[Square and accumulate]
    E --> F[Divide by count: variance]
    F --> G[Square root: SD]
```

You need the finished mean before you can compute any deviation, so this method uses two loops.

**The module**

We have not yet covered a way to hold many numbers under one name. For now, `value_at(i)` hands back the number at position `i`, counting from 0.

Save this as `spread.py`:

```python
import math

def value_at(i):
    if i == 0:
        return 2
    elif i == 1:
        return 4
    elif i == 2:
        return 4
    else:
        return 10

def mean_of_four():
    total = 0                          # nothing added yet
    for i in range(4):                 # i is 0, 1, 2, 3
        total = total + value_at(i)    # add one value per pass
    return total / 4                   # divide once, after the loop

def std_of_four():
    m = mean_of_four()                 # the mean must come first
    squared_total = 0                  # start before the loop
    for i in range(4):
        d = value_at(i) - m            # deviation
        squared_total = squared_total + d * d
    return math.sqrt(squared_total / 4)

assert abs(mean_of_four() - 5.0) < 1e-9
assert abs(std_of_four() - 3.0) < 1e-9
print(mean_of_four())
print(std_of_four())
```

Run it with `python spread.py`.

**Output**

```text
5.0
3.0
```

`/` produces a floating-point number, hence `5.0`. The asserts use a tolerance: `abs` gives the size of a difference, and `1e-9` means $0.000000001$.

**Trace of both loops**

| `i` | `value_at(i)` | `total` after | `d` | `squared_total` after |
| --- | --- | --- | --- | --- |
| 0 | 2 | 2 | −3.0 | 9.0 |
| 1 | 4 | 6 | −1.0 | 10.0 |
| 2 | 4 | 10 | −1.0 | 11.0 |
| 3 | 10 | 20 | 5.0 | 36.0 |

The `total` column belongs to the first loop. The `d` and `squared_total` columns belong to the second, which starts after the first has finished.

### Faded Example

The values are now **3, 5, 7, 9**.

> [!question] Fill the blanks  
> First complete the table by hand. Then replace each `____` in the code.
>
| Value | Deviation | Squared |
| --- | --- | --- |
| 3 | ____ | ____ |
| 5 | ____ | ____ |
| 7 | ____ | ____ |
| 9 | ____ | ____ |
>
> Mean = ____ Variance = ____ SD = ____
>
> 
>
```python
import math


def value_at(i):
    return 3 + 2 * i          # gives 3, 5, 7, 9


def mean_of_four():
    total = ____
    for i in range(4):
        total = ____
    return ____


def std_of_four():
    m = mean_of_four()
    squared_total = 0
    for i in range(4):
        d = ____
        squared_total = ____
    return ____
```

> [!check]- Answer & Why  
> Mean = 6. Deviations are −3, −1, 1, 3. Squares are 9, 1, 1, 9, with sum 20. Variance = 5 and SD = $\sqrt{5} \approx 2.236$.
>
> 
>
```python
total = 0
total = total + value_at(i)
return total / 4

d = value_at(i) - m
squared_total = squared_total + d * d
return math.sqrt(squared_total / 4)
```
>
> **Why:** each accumulator starts at 0 because nothing has been added. Each update includes the old total, or earlier values would be lost. Division happens after the loop, when the sum is complete.

### Boundary Conditions & Failure Modes

> [!question] Is the mean a typical value?  
> Find the mean of **2, 3, 3, 92**. How many values are close to it?

> [!check]- Answer & Why  
> The mean is $100 / 4 = 25$. **None** of the values is close to 25, and three of the four are far below it. One extreme value drags the balance point toward itself. The SD is large (about 38.68), which warns of wide spread but does not say which value caused it. Look at the data as well as the two summaries.

So the mean is **not** always a typical or middle value. It need not even appear in the data.

| Situation or mistake | What happens | What to do |
| --- | --- | --- |
| Count is 0 | Dividing by zero raises `ZeroDivisionError` | The mean is undefined, so require at least one value |
| All values equal | SD is 0 | This is correct: there is no spread |
| `total = 0` inside the loop | The sum restarts on every pass | Set it before the loop |
| `return` inside the loop | The function stops on the first pass | Line `return` up with `for` |
| Square root forgotten | You report the variance, in squared units | Apply `math.sqrt` last |
| `//` used for the mean | The fraction is rounded down | Use `/` |

**Which divisor?** This unit divides by the count, which describes exactly the values you have (the *population* SD). The *sample* SD divides by count − 1 and is used to estimate the spread of a larger group from a few of its members. Always check which one a tool uses.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. From a blank file  
> Close the examples. For the values **1, 5, 7, 11**:
>
> 1. Build the table of deviations and squares by hand.
> 2. Write `exit_spread.py` with `value_at`, `mean_of_four` and `std_of_four`.
> 3. Add two tolerance asserts using your hand results, then run the file.

> [!check]- Answer & Why  
> Mean = 6. Deviations are −5, −1, 1, 5. Squares are 25, 1, 1, 25, with sum 52. Variance = 13 and SD = $\sqrt{13} \approx 3.6056$.
>
> 
>
```python
import math


def value_at(i):
    if i == 0:
        return 1
    elif i == 1:
        return 5
    elif i == 2:
        return 7
    else:
        return 11


def mean_of_four():
    total = 0
    for i in range(4):
        total = total + value_at(i)
    return total / 4


def std_of_four():
    m = mean_of_four()
    squared_total = 0
    for i in range(4):
        d = value_at(i) - m
        squared_total = squared_total + d * d
    return math.sqrt(squared_total / 4)


assert abs(mean_of_four() - 6.0) < 1e-9
assert abs(std_of_four() - math.sqrt(13)) < 1e-9
```
>
> **Why:** passing asserts print nothing. An `AssertionError` means your code and your expected value disagree, so check both.

> [!question] 2. Transfer: debug the shape  
> A grid has shape **(2, 4)** and is stored row by row:
>
|  | col 0 | col 1 | col 2 | col 3 |
| --- | --- | --- | --- | --- |
| row 0 | 10 | 12 | 14 | 16 |
| row 1 | 20 | 20 | 20 | 40 |
>
> 
>
```python
def value_at(i):
    if i < 4:
        return 10 + 2 * i
    elif i < 7:
        return 20
    else:
        return 40


def row_mean(row, n_rows, n_cols):
    total = 0
    for col in range(n_cols):
        position = row * n_rows + col
        total = total + value_at(position)
    return total / n_cols


print(row_mean(0, 2, 4))
print(row_mean(1, 2, 4))
```
>
> 1. Predict both printed values.
> 2. Fix the bug.
> 3. Compute the correct mean and SD of row 1 by hand. Is that mean typical of the row?

> [!check]- Answer & Why
>
> 1. It prints `13.0`, then `17.5`. For row 1 the code reads positions 2, 3, 4, 5, giving 14, 16, 20, 20.
> 2. Use `position = row * n_cols + col`. Moving down one row skips a whole row of values, and a row's length is the number of **columns**.
> 3. The mean is $100 / 4 = 25$. Deviations are −5, −5, −5, 15, and squares are 25, 25, 25, 225. SD = $\sqrt{300 / 4} = \sqrt{75} \approx 8.660$. The mean is not typical: three values are 20, and the 40 pulls it upward.
>
> **Why the bug hides:** row 0 is correct because $0 \times$ anything is 0. No error is raised for row 1, so test a row other than the first.

### Retention Anchors

**Key Points**

- **Trigger:** "center, shared equally" means the mean. "How far from the center" means the SD.
- **Recipe:** sum → mean → deviations → squares → average → square root.
- **Invariant:** raw deviations add to 0, apart from tiny floating-point error.
- **Invariant:** SD is never negative, and it is 0 only when all values are equal.
- **Code shape:** initialize before the loop, update inside it, divide after it.
- **Trap:** one extreme value can pull the mean far from every typical value.

**Next Steps**

Tomorrow, rewrite `spread.py` from a blank file without looking. Then continue to **ch00.it11, Counting Steps: How Work Grows with Input**, which examines how much work loops like these do as the data gets larger.
