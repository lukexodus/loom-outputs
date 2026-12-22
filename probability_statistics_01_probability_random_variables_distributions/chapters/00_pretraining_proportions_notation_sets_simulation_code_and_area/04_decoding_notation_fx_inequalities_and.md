## Decoding Notation: f(x), Inequalities and Σ

### Advance Organizer

**Where you are:** Chapter 0 (pre-training), Unit 4 of 48.

**Refresher:** You can already work out powers, factorials (with $0! = 1$) and square roots, rearrange an equation for one unknown, and read Python one line at a time.

**Problem this unit solves:** Later chapters pack instructions such as "add up the counts for every score of 3 or higher" into a few symbols. You will learn to unpack them.

| Notation | Plain meaning |
| --- | --- |
| $f(x)$ | the output a rule gives for input $x$ |
| $\ge, >, \le, <$ | which numbers qualify |
| $\Sigma$ | add up a run of terms |

A **term** is one of the numbers being added. A **whole number** here means $0, 1, 2, 3, \dots$

> [!question] Entry Prediction  
> Commit to an answer for each before reading on.
>
> 1. What does this print? `range(1, 4)` supplies the values that `x` takes, one at a time.
>
> 
>
```python
total = 0
for x in range(1, 4):
    total = total + x
print(total)
```
>
> 2. Do "at least 3" and "more than 3" include the same whole numbers?
> 3. If $f(x) = x + 10$, what is $f(2)$?

> [!check]- Answer & Why
>
> 1. **6.** `range(1, 4)` gives 1, 2, 3. It stops *before* 4.
> 2. **No.** "At least 3" includes 3. "More than 3" starts at 4.
> 3. **12.** The 2 is the input that replaces $x$. Nothing is multiplied by $f$.

---

### Concrete-to-Abstract Model

#### Step 1: A table is already a rule

Twenty students took a 5-question quiz. The table shows how many students got each score.

| Score $x$ (questions right) | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Number of students $f(x)$ | 1 | 2 | 3 | 7 | 5 | 2 |

Read $f(3)$ aloud as "f of 3". It means: **give the rule the input 3 and report what comes out.** Here $f(3) = 7$, so 7 students scored exactly 3.

A **function** is a rule that gives exactly one output for each input it accepts. The letter $f$ is the rule's name, and the parentheses hold the input.

The rule can also be a formula. If $g(x) = x^2 + 1$, replace every $x$ with the input:

$$
g(4) = 4^2 + 1 = 17
$$

You can also run it backwards. If $h(x) = 2x + 1$ and $h(x) = 11$, then $2x + 1 = 11$, so $x = 5$.

#### Step 2: English thresholds become lists

A **threshold** is a cut-off number. An **inequality** is a comparison using $\ge, >, \le$ or $<$. The key question is always: **is the cut-off itself included?**

| English | Symbols | Qualifying quiz scores | Students |
| --- | --- | --- | --- |
| at least 3 (3 or more) | $x \ge 3$ | 3, 4, 5 | 14 |
| strictly more than 3 | $x > 3$ | 4, 5 | 7 |
| at most 3 (3 or fewer) | $x \le 3$ | 0, 1, 2, 3 | 13 |
| strictly fewer than 3 | $x < 3$ | 0, 1, 2 | 6 |

"Strictly" means the cut-off is left out. A plain "more than" or "fewer than" leaves it out too.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 205" width="100%" style="max-width:470px" role="img" fill="currentColor" font-family="sans-serif" font-size="14">  
<title>Which quiz scores qualify (svg_diagram)</title>  
<text x="10" y="18">Filled = included, hollow = left out (svg_diagram)</text>  
<g stroke="currentColor" stroke-width="1" opacity="0.35"><line x1="180" y1="50" x2="430" y2="50" /><line x1="180" y1="85" x2="430" y2="85" /><line x1="180" y1="120" x2="430" y2="120" /><line x1="180" y1="155" x2="430" y2="155" /><line x1="330" y1="35" x2="330" y2="172" stroke-dasharray="4 4" /></g>  
<text x="10" y="55">at least 3</text><text x="10" y="90">more than 3</text><text x="10" y="125">at most 3</text><text x="10" y="160">fewer than 3</text>  
<g stroke="currentColor" stroke-width="2"><g fill="none"><circle cx="180" cy="50" r="7" /><circle cx="230" cy="50" r="7" /><circle cx="280" cy="50" r="7" /><circle cx="180" cy="85" r="7" /><circle cx="230" cy="85" r="7" /><circle cx="280" cy="85" r="7" /><circle cx="330" cy="85" r="7" /><circle cx="380" cy="120" r="7" /><circle cx="430" cy="120" r="7" /><circle cx="330" cy="155" r="7" /><circle cx="380" cy="155" r="7" /><circle cx="430" cy="155" r="7" /></g><g fill="currentColor"><circle cx="330" cy="50" r="7" /><circle cx="380" cy="50" r="7" /><circle cx="430" cy="50" r="7" /><circle cx="380" cy="85" r="7" /><circle cx="430" cy="85" r="7" /><circle cx="180" cy="120" r="7" /><circle cx="230" cy="120" r="7" /><circle cx="280" cy="120" r="7" /><circle cx="330" cy="120" r="7" /><circle cx="180" cy="155" r="7" /><circle cx="230" cy="155" r="7" /><circle cx="280" cy="155" r="7" /></g></g>  
<g text-anchor="middle"><text x="180" y="195">0</text><text x="230" y="195">1</text><text x="280" y="195">2</text><text x="330" y="195">3</text><text x="380" y="195">4</text><text x="430" y="195">5</text></g>  
</svg>

Two thresholds can be combined in one line: $2 < x \le 5$ means "more than 2 and at most 5", so the list is 3, 4, 5.

#### Step 3: Σ is an accumulator loop

An **accumulator** is a variable that keeps a running total. A **loop** repeats some lines, once for each value.

```python
total = 0
for x in range(1, 5):
    term = x**2
    total = total + term
print(total)
```

The symbol $\Sigma$ (the Greek capital "sigma", read as "the sum of") says the same thing:

$$
\sum_{x=1}^{4} x^2
$$

| Part of the symbol | Meaning | Python |
| --- | --- | --- |
| $x = 1$ (below) | first value of $x$ | first number in `range(1, 5)` |
| $4$ (above) | last value of $x$, **included** | second number **minus 1** |
| $x^2$ (to the right) | term made from each $x$ | `term = x**2` |
| $\Sigma$ | add all the terms | `total = 0`, then `total = total + term` |

The letter $x$ here is called the **index**: the counter that moves up by 1 each time.

```mermaid
flowchart TD
    A["total = 0"] --> B["x = bottom number of Σ"]
    B --> C{"Is x at or below the top number?"}
    C -- yes --> D["Compute the term from x"]
    D --> E["total = total + term"]
    E --> F["Move x up by 1"]
    F --> C
    C -- no --> G["total is the value of the Σ"]
```

#### Step 4: Trace it, then find what stays true

| Pass | $x$ | term $x^2$ | total before | total after |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 0 | 1 |
| 2 | 2 | 4 | 1 | 5 |
| 3 | 3 | 9 | 5 | 14 |
| 4 | 4 | 16 | 14 | **30** |

So $\sum_{x=1}^{4} x^2 = 1 + 4 + 9 + 16 = 30$.

**Invariant** (a statement that stays true after every pass): `total` equals the sum of all terms from the start value up to the current $x$. When $x$ reaches the top number, `total` is therefore the whole sum.

**Off-by-one guard:** when the top number is not below the bottom number,

$$
\text{number of terms} = \text{top} - \text{bottom} + 1
$$

Here $4 - 1 + 1 = 4$ terms, matching the four rows.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: What proportion scored at least 3?

| Step | Action | Why |
| --- | --- | --- |
| 1 | "At least 3" gives $x = 3, 4, 5$ | 3 is included; 5 is the highest possible score |
| 2 | Write $\sum_{x=3}^{5} f(x)$ | First qualifying score goes below, last goes above |
| 3 | Expand: $f(3) + f(4) + f(5)$ | One term for each index value |
| 4 | Substitute: $7 + 5 + 2 = 14$ | Each $f(x)$ is read from the table |
| 5 | $14 / 20 = 0.70 = 70\%$ | The reference whole is all 20 students |

The same steps in Python are below. `def` creates a function, `return` sends back its output, and `counts[x]` picks the item at position `x`, counting positions from 0.

```python
def f(x):
    counts = [1, 2, 3, 7, 5, 2]
    return counts[x]

total = 0
for x in range(3, 6):    # 3, 4, 5
    term = f(x)
    total = total + term
print(total)             # 14
```

The top of the sum is 5, so the second number in `range` is $5 + 1 = 6$.

#### Worked Example 2: Expand a formula sum

$$
\sum_{x=0}^{3} x! = 0! + 1! + 2! + 3! = 1 + 1 + 2 + 6 = 10
$$

There are $3 - 0 + 1 = 4$ terms. Starting at 0 matters, because $0! = 1$ contributes to the total.

#### Faded Practice A: Supply the list and the total

> [!question] What proportion scored at most 2?  
> Step 1 (given): "At most 2" includes 2.  
> Step 2: List the qualifying scores.  
> Step 3: Write it with $\Sigma$.  
> Step 4: Find the count and the percentage.

> [!check]- Answer & Why  
> Scores $0, 1, 2$, so $\sum_{x=0}^{2} f(x) = 1 + 2 + 3 = 6$, and $6/20 = 30\%$.
>
> **Why:** The list starts at 0 because a score of 0 is possible. For whole numbers, "at most 2" and "fewer than 3" give the same list.

#### Faded Practice B: Loop back to Σ

> [!question] Fill in the blanks
>
> 
>
```python
total = 0
for x in range(0, 4):
    term = 2**x
    total = total + term
print(total)
```
>
> $$
> \sum_{x=0}^{\square} \square = \square
> $$

> [!check]- Answer & Why
>
> $$
> \sum_{x=0}^{3} 2^x = 1 + 2 + 4 + 8 = 15
> $$
>
> **Why:** `range(0, 4)` stops before 4, so the top number is 3. The `term` line supplies the expression to the right of $\Sigma$.

#### Misconception 1: "At least 3" and "more than 3" are the same

They differ by exactly the cut-off value. On the quiz, "at least 3" counts **14** students and "more than 3" counts **7**. The gap is $f(3) = 7$, which is half of the first group.

**Repair:** Before adding, test the cut-off itself. Ask, "Does a score of exactly 3 satisfy the sentence?"

**Boundary:** For whole numbers, $x > 3$ can be rewritten as $x \ge 4$. This rewrite fails for measurements that can take decimals: 3.5 is more than 3 but is not at least 4.

#### Misconception 2: "f(x) means f multiplied by x"

On the quiz, $f(3) = 7$ is a lookup. There is no number $f$ to multiply by 3.

A formula shows the difference too. Take $g(x) = x^2 + 1$:

| Expression | Calculation | Result |
| --- | --- | --- |
| $g(2 + 3)$ | $g(5) = 25 + 1$ | 26 |
| $g(2) + g(3)$ | $5 + 10$ | 15 |

If $g$ were a multiplying number, both rows would agree, just as $7(2+3) = 7 \times 2 + 7 \times 3$. They do not.

**Boundary:** Parentheses can still mean multiplication, as in $7(2+3)$. Read them as "input" when the letter in front has been introduced as a function.

#### Repair an off-by-one bug

> [!question] Find the error  
> A student wants $\sum_{x=3}^{5} f(x)$ for the quiz and writes `for x in range(3, 5):`. What total do they get, and how do you fix it?

> [!check]- Answer & Why  
> They get $f(3) + f(4) = 7 + 5 = 12$ instead of 14. Write `range(3, 6)`.
>
> **Why:** `range` leaves out its second number, while $\Sigma$ includes its top number. Counting terms exposes the bug: the sum needs $5 - 3 + 1 = 3$ terms, but the loop makes only 2.

---

### Exit Check (Production & Transfer)

Work all three on paper without looking back. You pass when your answers **and reasons** match.

> [!question] 1. New setting: library loans  
> A library records how many books each of 50 members borrowed last month.
>
| Books $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Members $m(x)$ | 8 | 12 | 15 | 9 | 6 |
>
> What percentage borrowed **more than 1 but at most 3** books? Write the list, the $\Sigma$ expression and the answer.

> [!check]- Answer & Why  
> $1 < x \le 3$ gives $x = 2, 3$.
>
> $$
> \sum_{x=2}^{3} m(x) = 15 + 9 = 24, \qquad \frac{24}{50} = 48\%
> $$
>
> **Why:** 1 is left out by "more than", and 3 is kept by "at most". The reference whole is all 50 members.

> [!question] 2. Write the loop and diagnose a mistake  
> Write a five-line accumulator loop for your sum in Question 1, assuming `m(x)` is already defined. A teammate uses `range(1, 3)` instead. Which values do they add, what percentage do they report, and why is it wrong?

> [!check]- Answer & Why
>
> 
>
```python
total = 0
for x in range(2, 4):
    term = m(x)
    total = total + term
print(total)    # 24
```
>
> The teammate adds $x = 1, 2$: $12 + 15 = 27$, reported as $54\%$.
>
> **Why:** Their start wrongly includes 1. Their stop value, 3, is left out by `range`, so the members with 3 books are lost. Both ends are off by one, yet the loop still has two terms. Counting terms alone would miss this, so check the first and last values too.

> [!question] 3. Substitute, expand and explain  
> Let $r(x) = x^2 + 2$. Find $\sum_{x=0}^{3} r(x)$. Then explain why $r(3)$ does not mean "$r$ times 3".

> [!check]- Answer & Why
>
> $$
> r(0) + r(1) + r(2) + r(3) = 2 + 3 + 6 + 11 = 22
> $$
>
> **Why:** $r$ names a rule, and 3 is the input placed wherever $x$ appears: $r(3) = 3^2 + 2 = 11$. The sum has $3 - 0 + 1 = 4$ terms, including the one at $x = 0$.

---

### Retention Anchors

**Core primitives**

- $f(x)$ is the output of rule $f$ for input $x$.
- "At least" means $\ge$ and "at most" means $\le$. Both include the cut-off.
- "More than" means $>$ and "fewer than" means $<$. Both leave it out.
- $\sum_{x=a}^{b} f(x)$ adds $f(x)$ for every whole-number step from $a$ through $b$.

**Causal edges**

- English sentence → decide whether each end is included → list the values → set the bottom and top of $\Sigma$.
- $\Sigma$ includes its top $b$, but `range` excludes its stop → write `range(a, b + 1)`.
- Sum of counts → divide by the reference whole → proportion.

**Boundary conditions**

- The index of $\Sigma$ moves in whole steps of 1, and the accumulator starts at 0.
- "Number of terms $= b - a + 1$" applies when $b \ge a$.
- Parentheses set what belongs in the term: $\sum_{x=1}^{3} (x + 1) = 9$, while $\left(\sum_{x=1}^{3} x\right) + 1 = 7$.
- "More than 3" equals "at least 4" only when values are whole numbers.

**Next unit:** Sets as Filters uses OR, AND and NOT to build more detailed rules for what qualifies.
