## Summation Notation and Multi-Step Algebra

### Advance Organizer

**Goal.** By the end of this unit you can turn a sum written in mathematics into a Python loop and back again. You can also expand $\sum (y_i - c)^2$ line by line and give a reason for every line.

**Why it matters.** Suppose you guess one number $c$ to stand in for several measurements. Each difference $y_i - c$ says how far off the guess is for one measurement. Squaring makes every miss count as zero or more, and adding the squares gives one score for the whole guess. This score is called the **total squared error**.

**What you need already**

- **Rearranging an equation:** doing the same operation to both sides, so that $\bar y = \frac{S}{n}$ can become $S = n\bar y$.
- **Writing functions from a blank file (ch00.it01):** a function has a contract (what goes in, what comes out), a loop can build up a running total, and `assert` checks the result.

**When this procedure applies.** Use it when the same calculation is repeated over a numbered, finite list of items and the results are added.

> [!question] Entry Prediction  
> Read this program without running it. Will `direct` and `shortcut` end up equal?
>
> 
>
```python
ys = [3, 5, 10]
c = 4
direct = 0
shortcut = 0
for i in range(len(ys)):
    direct = direct + (ys[i] - c) ** 2
    shortcut = shortcut + (ys[i] ** 2 - c ** 2)
```
>
> Write down both values and one sentence explaining your answer.

> [!check]- Answer & Why  
> They are **not** equal: `direct` is 38 and `shortcut` is 86.
>
> - `direct` adds $(-1)^2 + 1^2 + 6^2 = 38$.
> - `shortcut` adds $(9-16) + (25-16) + (100-16) = -7 + 9 + 84 = 86$.
>
> The shortcut assumes that $(a-b)^2$ equals $a^2 - b^2$. It does not. One warning sign is the term $-7$: a real number squared can never be negative.

---

### Conceptual Why + Worked Example

#### A. A sum is a loop written in one line

The symbol $\sum$ is the Greek capital letter **sigma**, and it means "add these up."

$$
\sum_{i=1}^{n} y_i \;=\; y_1 + y_2 + \dots + y_n
$$

| Part | Name | Meaning |
| --- | --- | --- |
| $i$ | **index** | a counter that says which item you are on |
| $i=1$ (below) | lower limit | the first value of the counter |
| $n$ (above) | upper limit | the last value of the counter, **included** |
| $y_i$ ("y sub i") | **term** | the thing added for the current $i$ |

With $y_1 = 3$, $y_2 = 5$, $y_3 = 10$:

$$
\sum_{i=1}^{3} (y_i - 4)^2 = (3-4)^2 + (5-4)^2 + (10-4)^2 = 1 + 1 + 36 = 38
$$

```mermaid
flowchart TD
    A["Set total to 0"] --> B{"Is there another index i?"}
    B -- "yes" --> C["Compute the term for this i"]
    C --> D["Add the term to total"]
    D --> B
    B -- "no" --> E["total is the value of the sum"]
```

The same sum as a function:

```python
def total_squared_error(ys, c):
    """Return the sum of (y - c)**2 over every y in the list ys."""
    total = 0                              # nothing added yet
    for i in range(len(ys)):               # i takes the values 0, 1, ..., n-1
        total = total + (ys[i] - c) ** 2   # add one term
    return total

assert total_squared_error([3, 5, 10], 4) == 38
```

**One shift to watch.** Mathematics usually counts from 1, while Python counts from 0. So $y_1$ is `ys[0]`, and $y_n$ is `ys[n-1]`.

**Going backwards, from loop to sum.** Ask three questions.

```python
total = 0
for i in range(len(xs)):
    total = total + (2 * xs[i] + 1)
```

1. What is added each time? $2x_i + 1$.
2. What does the counter run over? Every item, so $i = 1$ to $n$.
3. What surrounds the term? It starts at 0 and accumulates, so it is a sum.

The result is $\sum_{i=1}^{n} (2x_i + 1)$.

From here on, $\sum$ with no limits means $\sum_{i=1}^{n}$.

#### B. Two rules for rearranging sums

Together these rules are called **linearity of sums**. They come from ordinary arithmetic.

**Rule 1: a sum of additions or subtractions can be split.** You may add numbers in any order.

$$
\sum (a_i + b_i) = \sum a_i + \sum b_i
$$

For example, $(1+10) + (2+20) = (1+2) + (10+20) = 33$.

**Rule 2: a factor that does not depend on $i$ can move outside.** This is the distributive law, read from right to left.

$$
\sum k\,a_i = k \sum a_i
$$

For example, $7\cdot 1 + 7\cdot 2 = 7\cdot(1+2) = 21$.

**A consequence: adding the same number $n$ times.**

$$
\sum_{i=1}^{n} k = nk
$$

For example, $\sum_{i=1}^{3} 16 = 16 + 16 + 16 = 48$. The term has no $i$ in it, but it is still added once for each value of $i$.

#### C. Expanding a square

To **expand** means to rewrite a bracketed multiplication as separate pieces added together. A square is a bracket multiplied by itself, so every piece of the first copy multiplies every piece of the second.

$$
(a+b)^2 = (a+b)(a+b) = a^2 + ab + ba + b^2 = a^2 + 2ab + b^2
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 300" width="100%" style="max-width:360px" role="img" aria-label="A square of side 5 split into areas 9, 6, 6 and 4">  
<title>Area of a square with side a + b (svg_diagram)</title>  
<text x="180" y="18" text-anchor="middle" font-size="13" fill="currentColor">Square with side a + b (svg_diagram)</text>  
<rect x="80" y="50" width="120" height="120" fill="`#4c8bf5`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="200" y="50" width="80" height="120" fill="`#f5a623`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="80" y="170" width="120" height="80" fill="`#f5a623`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="200" y="170" width="80" height="80" fill="`#34a853`" fill-opacity="0.35" stroke="currentColor" />  
<text x="140" y="42" text-anchor="middle" font-size="13" fill="currentColor">a = 3</text>  
<text x="240" y="42" text-anchor="middle" font-size="13" fill="currentColor">b = 2</text>  
<text x="72" y="115" text-anchor="end" font-size="13" fill="currentColor">a = 3</text>  
<text x="72" y="215" text-anchor="end" font-size="13" fill="currentColor">b = 2</text>  
<text x="140" y="115" text-anchor="middle" font-size="14" fill="currentColor">a² = 9</text>  
<text x="240" y="115" text-anchor="middle" font-size="14" fill="currentColor">ab = 6</text>  
<text x="140" y="215" text-anchor="middle" font-size="14" fill="currentColor">ab = 6</text>  
<text x="240" y="215" text-anchor="middle" font-size="14" fill="currentColor">b² = 4</text>  
<text x="180" y="280" text-anchor="middle" font-size="13" fill="currentColor">9 + 6 + 6 + 4 = 25 = 5²</text>  
</svg>

The two orange rectangles are exactly what $a^2 + b^2$ leaves out. The picture only works for positive lengths, but the multiplication above works for numbers of any sign. Replacing $b$ with $-b$ gives:

$$
(a-b)^2 = a^2 - 2ab + b^2
$$

Check with $a = 10$, $b = 4$: the left side is $36$, and the right side is $100 - 80 + 16 = 36$.

#### D. The full expansion, line by line

Here $y_i$ changes with $i$. The guess $c$ and the count $n$ do not.

| Line | Expression | Reason | Value for 3, 5, 10 with $c=4$ |
| --- | --- | --- | --- |
| 0 | $\sum (y_i - c)^2$ | starting point | $38$ |
| 1 | $\sum (y_i^2 - 2cy_i + c^2)$ | expand the square inside each term | $1 + 1 + 36 = 38$ |
| 2 | $\sum y_i^2 - \sum 2cy_i + \sum c^2$ | Rule 1: split the sum | $134 - 144 + 48 = 38$ |
| 3 | $\sum y_i^2 - 2c\sum y_i + \sum c^2$ | Rule 2: $2c$ has no dependence on $i$ | $134 - 8\cdot 18 + 48 = 38$ |
| 4 | $\sum y_i^2 - 2c\sum y_i + nc^2$ | $c^2$ is added $n$ times | $134 - 144 + 3\cdot 16 = 38$ |

Note that $\sum y_i^2$ means "square first, then add" and equals 134. In contrast, $\left(\sum y_i\right)^2$ means "add first, then square" and equals $18^2 = 324$.

A program can check line 4 against line 0:

```python
def expanded_error(ys, c):
    """Same value as total_squared_error, computed from the expanded form."""
    total_y = 0
    total_y_squared = 0
    for i in range(len(ys)):
        total_y = total_y + ys[i]
        total_y_squared = total_y_squared + ys[i] ** 2
    return total_y_squared - 2 * c * total_y + len(ys) * c ** 2

assert expanded_error([3, 5, 10], 4) == total_squared_error([3, 5, 10], 4)
```

#### E. Regrouping: which guess is best?

To **regroup** means to collect pieces differently so the expression reveals something. Line 4 can be read as a recipe in $c$:

$$
n c^2 - 2\left(\sum y_i\right) c + \sum y_i^2
$$

A second regrouping is more revealing. Let $\bar y$ ("y-bar") be the **average**:

$$
\bar y = \frac{1}{n}\sum y_i \quad\text{so}\quad \sum y_i = n\bar y
$$

**Step 1.** Subtract $\bar y$ and add it back. This changes nothing in value:

$$
y_i - c = (y_i - \bar y) + (\bar y - c)
$$

**Step 2.** Name the two pieces. Let $d_i = y_i - \bar y$, which changes with $i$. Let $g = \bar y - c$, which does not.

**Step 3.** Expand, split and factor, as in part D:

$$
\sum (d_i + g)^2 = \sum d_i^2 + 2g\sum d_i + ng^2
$$

**Step 4.** The differences from the average cancel out:

$$
\sum d_i = \sum y_i - n\bar y = 0
$$

**Result:**

$$
\sum (y_i - c)^2 = \sum (y_i - \bar y)^2 + n(\bar y - c)^2
$$

With our numbers, $\bar y = 6$, the $d_i$ are $-3, -1, 4$, and $g = 2$. This gives $26 + 3\cdot 4 = 38$.

**Why this matters.** The first part does not contain $c$, so no choice of guess can change it. The second part is zero or more, and it is zero only when $c = \bar y$. Therefore **the average is the single guess with the smallest total squared error**.

---

### Faded Example

> [!question] Faded A: expand $\sum (3x_i - k)^2$  
> Here $k$ is the same for every $i$. Fill blanks (a) to (e).
>
| Line | Expression | Reason |
| --- | --- | --- |
| 0 | $\sum (3x_i - k)^2$ | starting point |
| 1 | $\sum (9x_i^2 - \text{(a)} + k^2)$ | expand the square |
| 2 | $\sum 9x_i^2 - \sum 6kx_i + \sum k^2$ | (b) |
| 3 | $9\sum x_i^2 - \text{(c)}\sum x_i + \sum k^2$ | move constant factors outside |
| 4 | $9\sum x_i^2 - 6k\sum x_i + \text{(d)}$ | add the same number $n$ times |
>
> (e) Check lines 0 and 4 using $x = 1, 2, 4$ and $k = 5$.

> [!check]- Answer & Why
>
> - (a) $6kx_i$. The middle piece is twice the product: $2 \cdot 3x_i \cdot k$.
> - (b) Rule 1: a sum of additions and subtractions can be split.
> - (c) $6k$. Neither 6 nor $k$ depends on $i$, while $x_i$ does.
> - (d) $nk^2$. There is one copy of $k^2$ for each item.
> - (e) Line 0 is $(-2)^2 + 1^2 + 7^2 = 54$. Line 4 is $9\cdot 21 - 30\cdot 7 + 3\cdot 25 = 189 - 210 + 75 = 54$.
>
> Note that the 3 is squared along with $x_i$: $(3x_i)^2 = 9x_i^2$.

> [!question] Faded B: regroup around the average  
> Use $y = 2, 3, 10$ and $c = 4$. Fill in each blank.
>
> 1. $\bar y = \_\_$
> 2. The three values of $d_i$ are $\_\_$, and their sum is $\_\_$.
> 3. $g = \bar y - c = \_\_$
> 4. $\sum d_i^2 + ng^2 = \_\_ + \_\_ = \_\_$
> 5. Check by computing $\sum (y_i - 4)^2$ directly.
> 6. Explain why the term $2g\sum d_i$ disappeared.

> [!check]- Answer & Why
>
> 1. $\bar y = 15/3 = 5$.
> 2. The values are $-3, -2, 5$, and their sum is $0$.
> 3. $g = 1$.
> 4. $38 + 3 = 41$.
> 5. $4 + 1 + 36 = 41$.
> 6. Distances below the average exactly balance distances above it, so $\sum d_i = 0$. This relies on measuring from the average. Measuring from another number would generally leave the middle term in place.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "$(a+b)^2 = a^2 + b^2$"

With $a = 3$ and $b = 2$, the left side is 25 and the right side is 13. The missing amount is $2ab = 12$. The two sides agree only when $a = 0$ or $b = 0$, so testing with a zero can hide the mistake.

#### Misconception 2: "A sum of products equals the product of the sums"

Take $x = 1, 2$ and $y = 3, 4$.

- Sum of products: $\sum x_i y_i = 1\cdot 3 + 2\cdot 4 = 11$.
- Product of sums: $\left(\sum x_i\right)\left(\sum y_i\right) = 3 \cdot 7 = 21$.

The product of sums also includes the mismatched pairs $1\cdot 4$ and $2\cdot 3$. With only one item the two agree, so test with at least two.

#### The factor rule has a strict boundary

**A factor leaves a sum only if it does not depend on the summation index.**

| Expression | Can it move? | Why |
| --- | --- | --- |
| $\sum c\,y_i$ | $c$ can | it is the same for every $i$ |
| $\sum x_i y_i$ | neither can | both change with $i$ |
| $\sum i\,y_i$ | $i$ cannot | it is the counter itself |
| $\sum \bar y\, y_i$ | $\bar y$ can | it is computed from all the data, but is the same for every $i$ |
| $\sum c / y_i$ | only $c$ can | the result is $c\sum (1/y_i)$, not $c / \sum y_i$ (all $y_i$ nonzero) |

#### Reading and coding traps

- **Brackets:** $\sum x_i + 1$ is normally read as $\left(\sum x_i\right) + 1$. Write $\sum (x_i + 1)$ if the 1 belongs in every term.
- **Term count:** from $i = m$ to $i = n$ there are $n - m + 1$ terms. For example, $i = 3$ to $7$ has five.
- **Skipped item:** `range(1, len(ys))` silently leaves out `ys[0]`.
- **Paired lists:** when a term uses `xs[i]` and `ys[i]`, first check `assert len(xs) == len(ys)`.
- **Empty list:** the loop never runs and the sum is 0. The average is undefined, because it would divide by zero.

#### Equal in mathematics, different on a computer

Python stores decimal numbers (`float`) with about 16 significant digits. Using the two functions above:

```python
ys = [100000000.0, 100000001.0, 100000002.0]
c = 100000001.0
print(total_squared_error(ys, c))   # 2.0
print(expanded_error(ys, c))        # -4.0
```

A total squared error cannot be negative. The expanded form subtracts enormous, nearly equal numbers, so tiny rounding errors become the whole answer. The algebra is correct, but **for computing with decimals, prefer the direct form**, which subtracts before squaring.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work on paper or in a blank file. You pass when all three are correct, with a reason for each algebra step.

> [!question] Exit 1: unassisted production
>
> 1. Write a function from a blank file that returns $\sum_{i=1}^{n} (2x_i + 5)^2$. Include two `assert` checks.
> 2. Expand the sum line by line.
> 3. Verify your expansion with $x = 1, 3$.

> [!check]- Answer & Why
>
> 
>
```python
def sum_of_squares_shifted(xs):
    """Return the sum of (2*x + 5)**2 over every x in xs."""
    total = 0
    for i in range(len(xs)):
        total = total + (2 * xs[i] + 5) ** 2
    return total

assert sum_of_squares_shifted([1, 3]) == 170
assert sum_of_squares_shifted([]) == 0
```
>
> - $\sum (4x_i^2 + 20x_i + 25)$, by expanding the square.
> - $\sum 4x_i^2 + \sum 20x_i + \sum 25$, by splitting the sum.
> - $4\sum x_i^2 + 20\sum x_i + \sum 25$, because 4 and 20 do not depend on $i$.
> - $4\sum x_i^2 + 20\sum x_i + 25n$, because 25 is added $n$ times.
>
> Check: $4\cdot 10 + 20\cdot 4 + 25\cdot 2 = 170$, which matches $49 + 121$.

> [!question] Exit 2: transfer to a line  
> You predict each $y_i$ using the straight line $wx_i$, which passes through the origin. The slope $w$ is the same for every item. Expand $\sum (y_i - wx_i)^2$, then check your result with $x = 1, 2, 3$, $y = 2, 3, 7$ and $w = 2$.

> [!check]- Answer & Why
>
> - $\sum (y_i^2 - 2wx_iy_i + w^2x_i^2)$, by expanding the square.
> - $\sum y_i^2 - \sum 2wx_iy_i + \sum w^2x_i^2$, by splitting the sum.
> - $\sum y_i^2 - 2w\sum x_iy_i + w^2\sum x_i^2$, by moving out only the factors without $i$.
>
> Check: $62 - 4\cdot 29 + 4\cdot 14 = 2$. Directly, $0^2 + (-1)^2 + 1^2 = 2$.
>
> The last term is $w^2\sum x_i^2$, not $nw^2$, because $x_i$ changes with $i$. Also, $\sum x_iy_i$ must stay as one sum of products. This expression is the starting point for fitting a line to data.

> [!question] Exit 3: novel case, no raw data  
> A teammate has lost a list of 5 measurements but saved $\sum y_i = 40$ and $\sum y_i^2 = 370$.
>
> 1. Find the total squared error for the guess $c = 6$.
> 2. Find the best guess and its total squared error.
> 3. Explain how your two errors are related.

> [!check]- Answer & Why
>
> 1. $370 - 2\cdot 6\cdot 40 + 5\cdot 36 = 70$.
> 2. The best guess is the average, $40/5 = 8$. Its error is $370 - 2\cdot 8\cdot 40 + 5\cdot 64 = 50$.
> 3. $70 = 50 + 5\cdot(8-6)^2$. The extra 20 is the cost of guessing 2 away from the average.
>
> This works because the expanded form needs only $n$, $\sum y_i$ and $\sum y_i^2$, not the individual values.

---

### Retention Anchors

```mermaid
flowchart TD
    A["You want to move a factor outside a sum"] --> B{"Does it change when i changes?"}
    B -- "yes" --> C["Keep it inside"]
    B -- "no" --> D["Move it in front of the sum"]
```

| When you see | Do this |
| --- | --- |
| $\sum$ | set a total to 0, loop, add one term each time |
| $\sum (\dots)^2$ | expand inside, split, move constants, count copies |
| a term with no $i$ | multiply it by the number of terms |
| "which single guess is best for squared error?" | use the average |

**Invariants (always true for finite sums, in exact arithmetic)**

- Each line of an expansion has the same value as the line before it. Test with small whole numbers.
- $\sum (y_i - \bar y) = 0$.
- $\sum (y_i - c)^2 \ge 0$.

**Error traps**

- $(a+b)^2$ has a middle term, $2ab$.
- $\sum x_iy_i$ is not $\left(\sum x_i\right)\left(\sum y_i\right)$.
- $\sum y_i^2$ is not $\left(\sum y_i\right)^2$.
- $\sum k$ is $nk$, not $k$.
- $y_1$ in mathematics is `ys[0]` in Python.
