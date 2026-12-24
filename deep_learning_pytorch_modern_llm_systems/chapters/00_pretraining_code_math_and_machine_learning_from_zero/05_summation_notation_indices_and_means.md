## Summation Notation, Indices, and Means

### Advance Organizer

**Goal.** Read a $\sum$ expression and write it as a Python loop, turn a loop back into $\sum$, expand a double sum term by term, and compute a mean over the correct count.

**Prerequisite refreshers.**

- *Writing Python Functions from a Blank File (ch00.it01):* a function takes arguments, does work such as a loop that builds up a total, returns a value, and can be checked with `assert`.
- *Algebra Moves and Function Composition (ch00.it03):* distributing and factoring let you rewrite $c \cdot a + c \cdot b$ as $c(a+b)$.

**When this applies.** Use it whenever many numbers are added by the same pattern. Model training repeatedly averages a **loss**, which is a number saying how wrong the model was on one example.

> [!question] Entry Prediction  
> The symbol $\sum$ means "add up". Commit to an answer for both before opening the key.
>
> 1. What is $\sum_{i=1}^{4} 5$?
> 2. A **batch** is a group of examples handled together. Batch A has losses `2, 4`. Batch B has losses `6, 8, 10, 12`. The batch averages are 3 and 9. Is the average of all six losses equal to 6?

> [!check]- Answer & Why
>
> 1. **20, not 5.** The index $i$ takes the values 1, 2, 3, 4. Each value contributes one copy of the term, and the term is always 5: $5+5+5+5=20$. A term that ignores the index is still added once per index value.
> 2. **No, it is 7.** The six losses add to 42, and $42/6=7$. Averaging 3 and 9 gives the two-item batch the same influence as the four-item batch.

### Conceptual Why + Worked Example

#### Why the notation exists

Writing $x_1 + x_2 + x_3 + \dots + x_{1000}$ is long and hides the pattern. **Sigma notation** (named for $\sum$, the Greek capital letter sigma) states the pattern once:

$$
\sum_{i=1}^{n} x_i
$$

Read it as "the sum of x sub i, for i from 1 to n". The small lowered label in $x_i$ is a **subscript**: $x_3$ means the third item.

| Notation part | Meaning | Loop equivalent |
| --- | --- | --- |
| $\sum$ | Add up | `total = 0`, then `total += ...` |
| $i$ | **Index**: the counter | Loop variable |
| $i=1$ | First value of the counter | Start of `range` |
| $n$ on top | Last value, **included** | `range(1, n + 1)` |
| Expression to the right | **Term**: what gets added each time | Right side of `+=` |

Python's `range(start, stop)` includes `start` and **excludes** `stop`. That is why the top value needs `+ 1`.

#### Worked Example A: sigma to loop

Evaluate $\sum_{k=2}^{5} (2k - 1)$.

| Step | $k$ | Term $2k-1$ | Running total | Rationale |
| --- | --- | --- | --- | --- |
| start | none | none | 0 | Nothing added yet |
| 1 | 2 | 3 | 3 | Start at the bottom value, 2, not at 1 |
| 2 | 3 | 5 | 8 | The index rises by 1 |
| 3 | 4 | 7 | 15 | Same rule, new index value |
| 4 | 5 | 9 | **24** | The top value is included |

```python
def odd_block():
    total = 0                     # start before anything is added
    for k in range(2, 5 + 1):     # k = 2, 3, 4, 5
        total += 2 * k - 1        # the term
    return total

assert odd_block() == 24
```

The number of terms from a bottom value $m$ to a top value $n$ is $n-m+1$. Here it is $5-2+1=4$.

#### Worked Example B: loop to sigma

```python
total = 0
for t in range(1, 5):
    total += 3 * t
assert total == 30
```

1. **Find the counter.** It is `t`, so the index is $t$.
2. **Find its first and last values.** `range(1, 5)` gives 1 through 4, so the top is 4, not 5.
3. **Find the term.** The amount added is $3t$.

$$
\sum_{t=1}^{4} 3t = 3+6+9+12 = 30
$$

Factoring applies because every term contains the same 3:

$$
\sum_{t=1}^{4} 3t = 3\sum_{t=1}^{4} t = 3 \times 10 = 30
$$

#### The index exists only inside its sum

**Misconception:** "After $\sum_{i=1}^{3} i$, the letter $i$ equals 3."

The index is a temporary name used to describe the terms. Renaming it changes nothing:

$$
\sum_{i=1}^{3} i = \sum_{k=1}^{3} k = 6
$$

The result of $\sum_{i=1}^{n} i$ can depend on $n$, but there is no leftover $i$ for it to depend on.

Python behaves differently from the notation here:

```python
total = 0
for i in range(1, 4):
    total += i

assert total == 6
assert i == 3   # Python keeps the loop variable after the loop
```

That leftover value is a feature of Python's `for` loop. It is not part of the mathematics, so do not carry it back into a formula.

#### Positions: math starts at 1, Python lists start at 0

The math item $x_1$ is `x[0]` in Python. These two describe the same sum:

$$
\sum_{i=1}^{n} x_i \qquad \Longleftrightarrow \qquad \texttt{for i in range(n): total += x[i]}
$$

The loop counter runs from 0 to $n-1$, one less than the math index at every step.

#### Worked Example C: a double sum over a 2×3 grid

A **double sum** uses two indices, one sum inside another. In a grid of numbers, $a_{ij}$ means "the entry in row $i$, column $j$". The two subscripts are labels, not a multiplication.

| $a_{ij}$ | $j=1$ | $j=2$ | $j=3$ |
| --- | --- | --- | --- |
| $i=1$ | 4 | 1 | 3 |
| $i=2$ | 2 | 6 | 5 |

$$
\sum_{i=1}^{2} \sum_{j=1}^{3} a_{ij}
$$

**Rule:** hold the outer index fixed, run the inner index through all its values, then advance the outer index.

$$
= (a_{11}+a_{12}+a_{13}) + (a_{21}+a_{22}+a_{23})
$$

$$
= (4+1+3) + (2+6+5) = 8 + 13 = 21
$$

```mermaid
flowchart TD
    S["total = 0"] --> I1["Outer: i = 1"]
    I1 --> R1["Inner: j = 1, 2, 3<br/>add 4, 1, 3<br/>total goes from 0 to 8"]
    R1 --> I2["Outer: i = 2"]
    I2 --> R2["Inner: j starts again at 1, 2, 3<br/>add 2, 6, 5<br/>total goes from 8 to 21"]
    R2 --> D["Result: 21"]
```

```python
a = [[4, 1, 3],
     [2, 6, 5]]                        # a list of rows

def grid_total(a):
    total = 0                          # set once, outside BOTH loops
    for i in range(len(a)):            # outer sum: each row
        for j in range(len(a[i])):     # inner sum: each column in row i
            total += a[i][j]
    return total

assert grid_total(a) == 21
```

Adding by columns gives $(4+2)+(1+6)+(3+5) = 6+7+8 = 21$. With a finite set of numbers, changing the order of addition does not change the total. Here every row has the same three columns, so the two sum signs can be swapped:

$$
\sum_{i=1}^{2} \sum_{j=1}^{3} a_{ij} = \sum_{j=1}^{3} \sum_{i=1}^{2} a_{ij}
$$

#### Worked Example D: the mean is a normalized sum

The **mean** (ordinary average) of $n$ numbers is their sum divided by how many there are:

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i
$$

$\bar{x}$ is read "x bar". **Normalized** means divided by a count, so the result does not grow merely because there are more items. The lists `3, 3` and `3, 3, 3, 3` have different sums (6 and 12) but the same mean (3).

For the grid, the count is the number of entries, $2 \times 3 = 6$:

$$
\bar{a} = \frac{1}{6}\sum_{i=1}^{2}\sum_{j=1}^{3} a_{ij} = \frac{21}{6} = 3.5
$$

Dividing by 2 (rows) or 3 (columns) would not give the mean of the entries.

```python
def mean(values):
    assert len(values) > 0, "mean of zero items is undefined"
    total = 0
    for i in range(len(values)):
        total += values[i]
    return total / len(values)

assert mean([4, 1, 3, 2, 6, 5]) == 3.5
```

#### The mean of group means is not always the overall mean

**Misconception:** "Average each group, then average those averages. The result is the same."

| Group | Items | Count | Sum | Mean |
| --- | --- | --- | --- | --- |
| A | 2, 4 | 2 | 6 | 3 |
| B | 6, 8, 10, 12 | 4 | 36 | 9 |
| All items | all six | 6 | 42 | **7** |

The mean of the two group means is $(3+9)/2 = 6$. In it, each item in A counts for $\frac{1}{4}$ of the result and each item in B for only $\frac{1}{8}$. In the overall mean, every item counts for $\frac{1}{6}$.

To recover the overall mean from group means, multiply each mean $m_g$ by its group size $n_g$, which rebuilds that group's sum. Here $g$ is the index that numbers the groups:

$$
\text{overall mean} = \frac{\sum_{g=1}^{G} n_g\, m_g}{\sum_{g=1}^{G} n_g} = \frac{2\times3 + 4\times9}{2+4} = \frac{42}{6} = 7
$$

$G$ is the number of groups. **When all groups have equal size, the two methods always agree.** With unequal sizes they can differ.

### Faded Example

> [!question] Step 1: expand a single sum  
> Fill in the blanks.
>
> $$
> \sum_{i=1}^{4} (i^2+1) = \underline{\quad} + \underline{\quad} + \underline{\quad} + \underline{\quad} = \underline{\quad}
> $$

> [!check]- Answer & Why
>
> $$
> 2 + 5 + 10 + 17 = 34
> $$
>
> The index takes four values because $4-1+1=4$. The $+1$ is inside the parentheses, so it is added four times, once per term.

> [!question] Step 2: expand a double sum  
> Evaluate row by row.
>
> $$
> \sum_{i=1}^{2}\sum_{j=1}^{3} i \cdot j = (\underline{\quad}) + (\underline{\quad}) = \underline{\quad}
> $$

> [!check]- Answer & Why
>
> $$
> (1+2+3) + (2+4+6) = 6 + 12 = 18
> $$
>
> In the first group $i$ stays at 1 while $j$ runs from 1 to 3. In the second group $i$ is 2 and $j$ **starts again** at 1. There are $2\times3=6$ terms.

> [!question] Step 3: code the mean of that grid  
> Replace each `____`.
>
> 
>
```python
def product_grid_mean():
    total = 0
    count = 0
    for i in range(1, ____):
        for j in range(1, ____):
            total += ____
            count += ____
    return total / ____

assert product_grid_mean() == 3.0
```

> [!check]- Answer & Why
>
> 
>
```python
def product_grid_mean():
    total = 0
    count = 0
    for i in range(1, 3):          # i = 1, 2 (stop value 3 is excluded)
        for j in range(1, 4):      # j = 1, 2, 3
            total += i * j         # the term
            count += 1             # one more term was added
    return total / count           # 18 / 6

assert product_grid_mean() == 3.0
```
>
> `count` increases inside the inner loop because that is where each term is added. Increasing it in the outer loop would count rows (2) and give 9 instead of 3.

### Boundary Conditions & Failure Modes

#### Zero items

If the top value is below the bottom value, as in $\sum_{i=1}^{0} x_i$, there are no terms. By **convention** (an agreed rule) this empty sum is 0, which matches a loop that never runs and leaves `total = 0`.

A mean over zero items would be $0/0$, which is **undefined**. Do not silently report 0: that claims an average was measured when nothing was. The `assert` in `mean` stops the program instead.

#### Inner limits that depend on the outer index

$$
\sum_{i=1}^{3}\sum_{j=1}^{i} 1 = 1 + 2 + 3 = 6
$$

The inner sum has a different length for each $i$. You cannot just swap the two sum signs, because the limit $j \le i$ would then refer to an $i$ that has not been introduced. The correct swapped form re-describes the same six pairs:

$$
\sum_{j=1}^{3}\sum_{i=j}^{3} 1 = 3 + 2 + 1 = 6
$$

#### Error traps

| Trap | Counterexample with $x_1=1$, $x_2=2$ | Fix |
| --- | --- | --- |
| Ambiguous $+1$ | $\sum (x_i+1) = 5$, but $\left(\sum x_i\right)+1 = 4$ | Write the parentheses |
| Moving a square across $\sum$ | $\sum x_i^2 = 5$, but $\left(\sum x_i\right)^2 = 9$ | Follow the order shown |
| Resetting `total` inside the outer loop | On the grid above, returns 13 (last row only) | Set it once, before both loops |
| Writing `range(1, n)` for a top value of $n$ | Drops the last term | Use `range(1, n + 1)` |

Two rewrites are always valid for finite sums with the same limits. A constant multiplier $c$ can be factored out, and a sum of two quantities can be split:

$$
\sum_{i=1}^{n} c\,x_i = c\sum_{i=1}^{n} x_i \qquad \sum_{i=1}^{n} (x_i+y_i) = \sum_{i=1}^{n} x_i + \sum_{i=1}^{n} y_i
$$

The log rule you already know can now be written compactly. It requires every $x_i > 0$:

$$
\ln(x_1 \times x_2 \times \dots \times x_n) = \sum_{i=1}^{n} \ln x_i
$$

This unit covers only sums with a finite number of terms.

### Exit Check (Unassisted Problem & Transfer)

Work on paper or in a blank file before opening each key.

> [!question] Problem 1: expand and average  
> Write all six terms of $\sum_{i=1}^{2}\sum_{j=1}^{3} (10i - j)$. Give the total and the mean of the terms.

> [!check]- Answer & Why
>
> $$
> (9+8+7) + (19+18+17) = 24 + 54 = 78
> $$
>
> The mean is $78/6 = 13$. The outer index fixes the group, the inner index varies within it, and the divisor is the number of terms (6).

> [!question] Problem 2: loop to notation  
> `s` has 3 rows and 2 columns. Write `m` using sigma notation, with indices starting at 1.
>
> 
>
```python
total = 0
for r in range(3):
    for c in range(2):
        total += s[r][c]
m = total / 6
```

> [!check]- Answer & Why
>
> $$
> m = \frac{1}{6}\sum_{r=1}^{3}\sum_{c=1}^{2} s_{rc}
> $$
>
> Python's `r` takes 0, 1, 2, which are math rows 1, 2, 3. `c` takes 0, 1, which are math columns 1, 2. The outer loop becomes the left sum, and dividing by 6 makes this the mean of all entries.

> [!question] Problem 3: write it from a blank file  
> Write `overall_mean(groups)`, where `groups` is a list of lists that may have different lengths, including empty ones. It must return the mean of all items and refuse the case with no items. Add at least two `assert` checks.

> [!check]- Answer & Why
>
> 
>
```python
def overall_mean(groups):
    total = 0
    count = 0
    for g in range(len(groups)):
        for i in range(len(groups[g])):   # length depends on g
            total += groups[g][i]
            count += 1
    assert count > 0, "mean of zero items is undefined"
    return total / count

assert overall_mean([[2, 4], [6, 8, 10, 12]]) == 7.0
assert overall_mean([[5], []]) == 5.0
```
>
> In notation, with $x_{gi}$ as item $i$ of group $g$:
>
> $$
> \frac{\sum_{g=1}^{G}\sum_{i=1}^{n_g} x_{gi}}{\sum_{g=1}^{G} n_g}
> $$
>
> One empty group is harmless because it adds nothing to either the sum or the count. The check belongs on the **total** count. A version that averages each group first would fail on the empty group and would weight unequal groups wrongly.

> [!question] Transfer: a short final batch  
> Nine examples are split into batches of sizes 4, 4, and 1. The batch mean losses are 2, 3, and 12. A training log reports the average of the three batch means. Compute that number and the true mean loss per example, then explain the gap.

> [!check]- Answer & Why  
> Average of batch means:
>
> $$
> \frac{2+3+12}{3} = \frac{17}{3}
> $$
>
> True mean per example:
>
> $$
> \frac{4\times2 + 4\times3 + 1\times12}{4+4+1} = \frac{32}{9}
> $$
>
> The log is much higher than the true value. The single example in the last batch receives $\frac{1}{3}$ of the logged result, but it is only $\frac{1}{9}$ of the data. To fix the log, accumulate `batch_mean * batch_size` and the batch sizes, then divide once at the end.

### Retention Anchors

| When you see or need | Do this |
| --- | --- |
| $\sum_{i=m}^{n}$ | `total = 0`, then `for i in range(m, n + 1)` |
| A list position | Math $x_i$ is Python `x[i - 1]` |
| Two sum signs | Outer index holds still while the inner index runs |
| A mean | Divide by the number of terms actually added |
| Group means to combine | Multiply by group sizes, then divide by the total size |
| Swapping sum signs | Check whether an inner limit depends on the outer index |

**Invariants.**

- The index has no meaning outside its sum.
- A term that ignores the index is still added once per index value.
- An empty sum is 0; an empty mean is undefined.

**Self-test question for any formula.** "What are the index values, what is added for each, and how many terms are there?"
