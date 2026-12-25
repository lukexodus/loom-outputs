## Ratios, Sigma Notation, and Logarithms

### Advance Organizer

**Where you are.** This course builds a system that searches documents and answers questions from them. Later you will diagnose failures such as broken tables, missed ID codes, leaked private files and made-up answers. Diagnosis needs numbers you can compute and read.

**What you bring.** From ch00.it01, a function takes inputs, loops over a list, keeps a running total and returns a result. You can also rearrange an equation by doing the same operation to both sides.

**The problem solved here.** Suppose you want to know which file talks more about refunds:

| File | Times "refund" appears | Total words |
| --- | --- | --- |
| Handbook | 6 | 600 |
| Memo | 3 | 100 |

Counting alone picks the handbook. That misleads you, because the handbook has far more room to mention anything. This unit gives you three tools for reading such numbers fairly: **ratios and means**, **Sigma notation** and **logarithms**.

> [!question] Entry Prediction  
> A machine reports how many 10s you must multiply together to make a number. It reports 2 for 100 (10 × 10) and 3 for 1,000 (10 × 10 × 10).
>
> The number 1,000,000 is 1,000 times larger than 1,000. What does the machine report for it: **3,000**, **1,003** or **6**? Commit to one, with a reason.

> [!check]- Answer & Why  
> **6.** Since 1,000,000 = 10 × 10 × 10 × 10 × 10 × 10, it takes six 10s. Becoming 1,000 times larger needs only three *more* 10s, because 1,000 is itself three 10s. The report goes up by 3. It is not multiplied by 1,000.

### Concrete-to-Abstract Model

#### 1. Ratio: one quantity divided by another

A **ratio** tells you how much of one quantity there is for each unit of another.

| File | Calculation | Ratio (refunds per word) |
| --- | --- | --- |
| Handbook | 6 ÷ 600 | 0.01 |
| Memo | 3 ÷ 100 | 0.03 |

Per word, the memo mentions refunds three times as often. In general:

$$
\text{ratio} = \frac{a}{b}
$$

Here $a$ is the quantity you care about and $b$ is what you measure it against. The bottom number $b$ must not be zero.

#### Mean: the total shared equally

The **mean** (often called the average) is a total divided by the number of items. Three files with 100, 600 and 200 words have:

$$
\text{mean} = \frac{100 + 600 + 200}{3} = \frac{900}{3} = 300
$$

A ratio can also compare one item with the mean. The handbook is $600 / 300 = 2$ times the mean length.

A mean can hide the shape of the data. Lengths of 100, 100, 100 and 9,700 have a mean of 2,500, yet no file is close to 2,500 words.

#### 2. Sigma: a loop that adds

Writing "add all the items" with dots gets long. The Greek capital letter **Σ** (Sigma) is the short form:

$$
\sum_{i=1}^{n} x_i
$$

Read it as "for each $i$ from 1 up to $n$, take $x_i$ and add it to the total."

| Symbol | Meaning | In code |
| --- | --- | --- |
| $\sum$ | Add up | `total = total + ...` |
| $i$ | Counter for the current step | loop variable |
| $i=1$ (below) | First value of the counter | start of the loop |
| $n$ (above) | Last value, **included** | end of the loop |
| $x_i$ | Item number $i$ | `x[i - 1]` |

```mermaid
flowchart TD
    A["Set total to 0 and i to the bottom number"] --> B{"Is i no bigger than the top number?"}
    B -- Yes --> C["Work out the expression for this i"]
    C --> D["Add it to total"]
    D --> E["Increase i by 1"]
    E --> B
    B -- No --> F["total is the value of the Sigma"]
```

Two code details often cause errors. Python lists start at position 0, while the formula above starts counting at 1. Also, `range(1, 4)` produces 1, 2, 3 and stops *before* 4.

With this symbol, the mean of $n$ items is:

$$
\text{mean} = \frac{1}{n}\sum_{i=1}^{n} x_i
$$

#### 3. Logarithm: counting repeated multiplications

First, a shorthand. $10^3$ means $10 \times 10 \times 10$. The small raised number, the **exponent**, says how many 10s are multiplied.

A **logarithm** (log) answers the reverse question: what exponent produces this number?

$$
\log_{10}(x) = k \quad \text{means} \quad 10^k = x
$$

The small 10 is the **base**, the number being repeatedly multiplied. So $\log_{10}(1000) = 3$. With base 2, $\log_2(8) = 3$, because $2 \times 2 \times 2 = 8$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 235" role="img" aria-label="Two places where the input is multiplied by 1,000 and the base 10 logarithm goes up by 3 (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Equal multiplications give equal additions (svg_diagram)</title>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="30" y="98">x</text>  
 <text x="35" y="163">log₁₀ x</text>  
 <text x="100" y="98">1</text><text x="185" y="98">10</text><text x="270" y="98">100</text><text x="355" y="98">1,000</text><text x="440" y="98">10,000</text><text x="525" y="98">100,000</text><text x="610" y="98">1,000,000</text>  
 <text x="100" y="163">0</text><text x="185" y="163">1</text><text x="270" y="163">2</text><text x="355" y="163">3</text><text x="440" y="163">4</text><text x="525" y="163">5</text><text x="610" y="163">6</text>  
 <text x="227" y="40">× 1,000</text><text x="482" y="40">× 1,000</text>  
 <text x="227" y="220">+ 3</text><text x="482" y="220">+ 3</text>  
 <text x="355" y="16">(svg_diagram) Multiply above, add below</text>  
 </g>  
 <g stroke="currentColor" fill="none" stroke-width="1.5">  
 <path d="M100 80 Q227 20 355 80" /><path d="M355 80 Q482 20 610 80" />  
 <path d="M100 172 Q227 232 355 172" /><path d="M355 172 Q482 232 610 172" />  
 <path d="M100 108V145M185 108V145M270 108V145M355 108V145M440 108V145M525 108V145M610 108V145" stroke-dasharray="3 4" />  
 </g>  
</svg>

**The invariant** (the rule that stays true): multiplying the input by 1,000 adds exactly 3 to its base-10 log, wherever you start.

$$
\log_{10}(1000 \times x) = 3 + \log_{10}(x)
$$

The reason is that $1000 \times x$ is $x$ with three more 10s multiplied in.

Logs also work between the neat values. Since 500 lies between 100 and 1,000, its log lies between 2 and 3: $\log_{10}(500) \approx 2.699$, where $\approx$ means "about equal to". Then $\log_{10}(500{,}000) \approx 5.699$, again exactly 3 higher.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: all three tools together

A folder holds $N = 1000$ files. You search for three words. The number of files containing each word is $c_1 = 10$, $c_2 = 100$ and $c_3 = 1$. Evaluate:

$$
S = \sum_{i=1}^{3} \log_{10}\left(\frac{N}{c_i}\right)
$$

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Read the limits: $i$ = 1, 2, 3 | This fixes how many terms you add |
| 2 | Form ratios: 1000/10 = 100, 1000/100 = 10, 1000/1 = 1000 | A rarer word gets a larger ratio |
| 3 | Take logs: 2, 1, 3 | The log shrinks large gaps: ratios 10 and 1000 become 1 and 3 |
| 4 | Add: 2 + 1 + 3 = **6** | Sigma says to add the terms |
| 5 | Optional mean: 6 / 3 = 2 | This gives the typical value per word |

The order matters: work out the expression inside the Sigma for each $i$, then add. A later keyword-search formula uses this same idea of taking the log of a ratio to give rare words more weight.

```python
import math

def rarity_total(total_files, counts):
    total = 0
    for c in counts:
        ratio = total_files / c
        total = total + math.log10(ratio)
    return total

print(rarity_total(1000, [10, 100, 1]))  # 6.0
```

Use `math.log10` or `math.log2` to say which base you mean. Plain `math.log(x)` uses a different base, about 2.718.

#### Faded practice: you fill the gaps

> [!question] Complete the function  
> Compute the mean share of "refund" words across three files:
>
> $$
> A = \frac{1}{n}\sum_{i=1}^{n}\frac{h_i}{w_i}
> $$
>
> Here $h_i$ is the number of "refund" words and $w_i$ is the total words in file $i$.
>
> 
>
```python
def mean_share(hits, words):
    n = len(hits)
    total = 0
    for i in range(n):
        total = total + ______
    return ______

print(mean_share([3, 6, 0], [100, 600, 200]))
```
>
> Fill both blanks and predict the printed value.

> [!check]- Answer & Why  
> The blanks are `hits[i] / words[i]` and `total / n`. The result is (0.03 + 0.01 + 0) / 3, or about **0.0133**.
>
> - The division by `words[i]` sits **inside** the loop because each file has its own ratio.
> - The division by `n` happens **after** the loop because it applies to the whole sum.
> - `range(n)` gives positions 0 to $n-1$, which covers items 1 to $n$ in the formula.
>
> Dividing total hits by total words gives 9 / 900 = 0.01, a different answer. The mean of ratios gives each file equal weight. The ratio of totals gives each word equal weight, so long files count for more.

#### Misconception repair

**Tempting claim:** "If the input is 1,000 times larger, the log is 1,000 times larger."

The claim is true for some calculations, such as $5 \times x$. It is false for logs.

| Start $x$ | $1000 \times x$ | $\log_{10}$ before → after | What happened |
| --- | --- | --- | --- |
| 1 | 1,000 | 0 → 3 | Added 3 (1,000 × 0 would still be 0) |
| 10 | 10,000 | 1 → 4 | Added 3 (4 times as large) |
| 1,000 | 1,000,000 | 3 → 6 | Added 3 (2 times as large) |

The "times as large" figure changes from row to row. The amount added does not. To check a log prediction, **subtract** the old value from the new one.

### Exit Check (Production & Transfer)

> [!question] Explain and predict  
> A word's weight is $\log_{10}(N / c)$. Today a company has $N = 5{,}000$ files, and $c = 50$ of them contain the word.
>
> 1. Find today's weight.
> 2. $N$ becomes 1,000 times larger while $c$ stays at 50. Predict the new weight, and explain *why* it changes by that amount.
> 3. Instead, both $N$ and $c$ become 1,000 times larger. What is the weight now?

> [!check]- Answer & Why
>
> 1. $5000/50 = 100$, so the weight is **2**.
> 2. The ratio becomes 100,000, so the weight is **5**. The ratio grew 1,000 times, which means three more 10s are multiplied in. The log counts those 10s, so it rises by 3.
> 3. The weight stays **2**. The 1,000 appears on both top and bottom, so the ratio is unchanged. A log depends only on the number you give it.

> [!question] Turn notation into a loop  
> Write a loop for the expression below and give its value. You have not seen this one.
>
> $$
> \sum_{i=2}^{4} (2 \times i)
> $$

> [!check]- Answer & Why
>
> 
>
```python
total = 0
for i in range(2, 5):
    total = total + 2 * i
print(total)  # 18
```
>
> The terms are 4 + 6 + 8 = **18**. The counter starts at 2 because the bottom of the Sigma says so. The code uses 5 as the end because `range` leaves out its end value, while Sigma includes its top number. No list is needed, since each term is calculated from `i` itself.

### Retention Anchors

**Core primitives**

- **Ratio:** $a / b$, an amount measured against another amount.
- **Mean:** the total divided by the number of items.
- **Sigma:** a loop that works out one term per step and adds it.
- **Log:** the exponent that turns the base into your number.

**Causal edges**

- Larger collection used as the bottom of a ratio → smaller ratio, when the top is unchanged.
- Input multiplied by 1,000 → base-10 log increases by 3.
- Top and bottom multiplied by the same nonzero number → ratio and its log stay the same.

**Boundary conditions**

- A ratio cannot have zero on the bottom, and an empty list has no mean.
- Zero and negative numbers have no logarithm in this course's arithmetic.
- $\log_{10}(1) = 0$, and numbers between 0 and 1 have logs below zero. For example, $\log_{10}(0.1)$ is minus 1.
- The amount added by "× 1,000" depends on the base: 3 for base 10, about 9.97 for base 2.
- Sigma includes its top number; Python's `range` excludes its end.

**Next:** ch00.it04 applies running sums to ordered lists of numbers.
