## Exponentials and Logarithms

### Advance Organizer

**Goal.** You will turn a product of many small numbers into a sum, and predict when a computer will wrongly report that product as zero.

**What you need already**

- **Arithmetic and exponents:** $2^3 = 2 \cdot 2 \cdot 2$, $2^0 = 1$, $2^{-3} = 1/2^3$, and $2^3 \cdot 2^4 = 2^7$.
- **Summation (previous unit):** $\sum_{i=1}^{n} x_i$ means $x_1 + x_2 + \dots + x_n$, which in code is an accumulator loop.

**Two terms used throughout**

- A **probability** is a number from 0 to 1 saying how likely something is. When several events don't affect one another, the chance that all of them happen is their probabilities multiplied together. Take that rule as given here.
- A **float** is Python's ordinary type for decimal numbers. It has a limited range.

**When this procedure applies.** Use it when you must multiply many **positive** numbers, or solve for an unknown that sits in an exponent. Machine learning meets the first case when it scores a model by multiplying the probabilities it gave to the correct answers. A higher product means a better score on those examples.

> [!question] Entry Prediction  
> Each of 200 correct answers got probability $0.01$. This code multiplies them.
>
> 
>
```python
total = 1.0
for i in range(200):
    total = total * 0.01
print(total)
```
>
> Does it print a number very close to $10^{-400}$, print `0.0`, or stop with an error? Commit to an answer and a reason.

> [!check]- Answer & Why  
> It prints `0.0`, with **no error or warning**. The true value $10^{-400}$ is positive, but it is smaller than the smallest positive float, about $5 \times 10^{-324}$. A result too small to store is rounded to zero. This is called **underflow**. The rest of the unit builds the fix.

---

### Conceptual Why + Worked Example

#### Step 1: The exponential function and $e$

In $x^2$, the input is the base. In an **exponential function** $b^x$, the input is the **exponent** and the base $b$ is fixed.

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $2^x$ | $0.25$ | $0.5$ | $1$ | $2$ | $4$ | $8$ |

Each step of 1 to the right **multiplies** the output by the base. The output gets close to 0 on the left but stays positive.

One base is special. Suppose $1 grows by 100\% in a year, but the growth is paid in $n$ equal slices, each earning on the previous ones. You end with $(1 + 1/n)^n$ dollars.

| $n$ | $1$ | $2$ | $12$ | $100$ | $1{,}000{,}000$ |
| --- | --- | --- | --- | --- | --- |
| $(1+1/n)^n$ | $2$ | $2.25$ | $2.6130$ | $2.7048$ | $2.71828$ |

The amount keeps rising but settles toward a fixed number called $e \approx 2.71828$. The function $e^x$ is also written $\exp(x)$, and in Python it is `math.exp(x)`. It works for in-between inputs too, such as $e^{0.5} \approx 1.6487$. A later calculus unit shows why this base is so convenient.

#### Step 2: The logarithm undoes the exponential

Ask the question backwards: **which exponent produces this output?**

$$
2^x = 8 \quad\Longrightarrow\quad x = \log_2 8 = 3
$$

The **natural logarithm**, written $\ln y$, is the logarithm with base $e$:

$$
\ln y = x \quad\text{means exactly}\quad e^x = y
$$

So each undoes the other: $\ln(e^x) = x$ for any $x$, and $e^{\ln y} = y$ for $y > 0$. In Python, `math.log(y)` is $\ln y$. In machine learning, a plain "log" usually means $\ln$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 405" width="100%" style="max-width:430px" role="img">  
 <title>exp and ln are mirror images across the line y = x (svg_diagram)</title>  
 <line x1="40" y1="220" x2="400" y2="220" stroke="currentColor" stroke-width="1" />  
 <line x1="190" y1="15" x2="190" y2="370" stroke="currentColor" stroke-width="1" />  
 <line x1="40" y1="370" x2="390" y2="20" stroke="currentColor" stroke-width="1" stroke-dasharray="5 5" opacity="0.6" />  
 <polyline fill="none" stroke="`#2563eb`" stroke-width="2.5" points="40,217.5 90,213.2 140,201.6 165,189.7 190,170 215,137.6 240,84.1 250,54 259.3,20" />  
 <polyline fill="none" stroke="`#ea580c`" stroke-width="2.5" points="192.5,370 196.8,320 208.4,270 220.3,245 240,220 272.4,195 325.9,170 356,160 390,150.7" />  
 <circle cx="190" cy="170" r="4" fill="`#2563eb`" />  
 <circle cx="240" cy="220" r="4" fill="`#ea580c`" />  
 <circle cx="240" cy="84.1" r="4" fill="`#2563eb`" />  
 <circle cx="325.9" cy="170" r="4" fill="`#ea580c`" />  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="150" y="165">(0, 1)</text>  
 <text x="238" y="238">(1, 0)</text>  
 <text x="248" y="89">(1, e)</text>  
 <text x="310" y="188">(e, 1)</text>  
 <text x="268" y="30" fill="`#2563eb`">y = eˣ</text>  
 <text x="355" y="142" fill="`#ea580c`">y = ln x</text>  
 <text x="375" y="45">y = x</text>  
 <text x="405" y="224">x</text>  
 <text x="196" y="22">y</text>  
 <text x="70" y="395">Swapping input and output (svg_diagram)</text>  
 </g>  
</svg>

Read two facts from the picture. The orange curve exists **only to the right of zero**, and it **always rises** from left to right. Also, $\ln p$ is negative when $0 < p < 1$.

#### Step 3: Why logs turn products into sums

**Concrete:** $8 \cdot 4 = 32$ is $2^3 \cdot 2^2 = 2^5$. Multiplying the numbers **added** the exponents, so $\log_2 32 = 3 + 2$.

**General:** take positive $a$ and $c$, and let $x = \ln a$ and $z = \ln c$.

| Line | Reason |
| --- | --- |
| $a \cdot c = e^x \cdot e^z$ | $\ln$ and $\exp$ undo each other |
| $= e^{x+z}$ | same base, so exponents add |
| $\ln(a \cdot c) = x + z$ | ask which exponent produces $ac$ |
| $\ln(a \cdot c) = \ln a + \ln c$ | substitute back |

Applying this repeatedly gives the key result, valid when every $p_i > 0$:

$$
\ln(p_1 \cdot p_2 \cdots p_n) = \sum_{i=1}^{n} \ln p_i
$$

Two related rules follow: $\ln(a^k) = k \ln a$ and $\ln(a/c) = \ln a - \ln c$, for positive $a$ and $c$.

**Misconception: "$\ln(a+b) = \ln a + \ln b$."** Test $a = b = 1$. The left side is $\ln 2 \approx 0.693$, while the right side is $0 + 0 = 0$. The derivation needed $a \cdot c$, because only multiplication adds exponents. **There is no rule that expands the log of a sum.**

Be careful with testing: $a = b = 2$ happens to work, because $2+2 = 2 \cdot 2$. One matching example does not establish a rule.

#### Step 4: Worked example, comparing two models

Model A gave each of 200 correct answers probability $0.01$. Model B gave each $0.02$. Which scores higher?

```mermaid
flowchart TD
    A["Probabilities p1 to pn"] --> B["Route 1: multiply them"]
    A --> C["Route 2: take ln of each one"]
    B --> D["Running product shrinks toward 0"]
    D --> E["Too small for a float: stored as 0.0"]
    C --> F["Add the logs: a negative number of manageable size"]
    F --> G["Larger sum means larger true product"]
```

```python
import math

def raw_product(probs):
    total = 1.0                      # starting value for multiplying
    for p in probs:
        total = total * p
    return total

def log_sum(probs):
    total = 0.0                      # starting value for adding
    for p in probs:
        total = total + math.log(p)  # log EACH factor before combining
    return total

model_a = [0.01] * 200               # a list holding 0.01 two hundred times
model_b = [0.02] * 200

print(raw_product(model_a), raw_product(model_b))  # 0.0 0.0
print(round(log_sum(model_a), 2))                  # -921.03
print(round(log_sum(model_b), 2))                  # -782.4
assert log_sum(model_b) > log_sum(model_a)

# Check the identity on a case small enough not to underflow
small = [0.5, 0.8, 0.25]
assert math.isclose(log_sum(small), math.log(raw_product(small)))
```

**Why each move works**

1. The raw products are both `0.0`, so the comparison has been lost.
2. By hand, $\ln(0.01^{200}) = 200 \ln 0.01 \approx -921.03$. A number this size is easy to store.
3. $-782.4$ is greater than $-921.03$, so **B scores higher**.
4. `math.isclose` compares floats while allowing tiny rounding differences.

**Predicting underflow.** A positive product becomes `0.0` when its log sum falls below about $-745$, which corresponds to about $5 \times 10^{-324}$. For identical factors of $0.01$, each contributes about $-4.605$, so trouble arrives near $745 / 4.605 \approx 162$ factors.

Note that `math.log(raw_product(model_a))` does **not** fix anything. The product is already zero, so Python raises a `ValueError`.

#### Step 5: Does taking a log move the peak?

**Misconception: "Taking a log changes where a positive function peaks."** The **peak location** is the input that gives the largest output.

A coin lands heads, heads, heads, tails. If $p$ is the chance of heads, then $1-p$ is the chance of tails, and the chance of this sequence is $f(p) = p^3(1-p)$. Its log is $3\ln p + \ln(1-p)$. Compare four candidate values:

| $p$ | $f(p)$ | $\ln f(p)$ |
| --- | --- | --- |
| $0.25$ | $0.0117$ | $-4.447$ |
| $0.50$ | $0.0625$ | $-2.773$ |
| $0.75$ | $\mathbf{0.1055}$ | $\mathbf{-2.249}$ |
| $0.90$ | $0.0729$ | $-2.619$ |

The **heights** change, but the **ranking** does not: $0.75$ wins in both columns. The reason is that $\ln$ always rises: if $a > b > 0$, then $\ln a > \ln b$. This holds at every positive output, not only for these four candidates.

---

### Faded Example

A model gave probability $0.1$ to 300 correct answers and $0.5$ to another 100. Fill in every blank before opening the key.

1. The product is $P = 0.1^{300} \cdot 0.5^{100}$.
2. Using the log rules, $\ln P =$ ______
3. With $\ln 0.1 \approx -2.3026$ and $\ln 0.5 \approx -0.6931$, $\ln P \approx$ ______
4. Will the raw product in Python be `0.0`? ______ because ______
5. Complete the code:

```text
def log_sum(probs):
    total = ______
    for p in probs:
        total = ______
    return total
```

> [!question] Faded Check  
> What goes in the four blanks (steps 2, 3, 4 and the two code lines in step 5)?

> [!check]- Answer & Why  
> **Step 2:** $\ln P = 300 \ln 0.1 + 100 \ln 0.5$. The product becomes a sum, and each power becomes a multiplier.
>
> **Step 3:** $-690.78 - 69.31 = -760.09$.
>
> **Step 4:** Yes. $-760.09$ is below the cutoff of about $-745$, so the true value is too small for a float. Neither group does this alone: $0.1^{300}$ and $0.5^{100}$ can each be stored. Their product cannot.
>
> **Step 5:** `total = 0.0`, then `total = total + math.log(p)` (with `import math` at the top). Start at 0 because adding 0 changes nothing. Starting at 1 would shift every score by 1.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| $\ln 0$ | Undefined; `math.log(0.0)` raises `ValueError` | Find out why a probability is zero. Replacing it with a tiny number changes the score, so report it if you do. |
| $\ln$ of a negative number | No real-number answer; `ValueError` | The product-to-sum method needs positive factors. |
| $\ln(a+b)$ | No expansion rule | Compute $a+b$ first, then take the log. |
| `math.exp(log_sum(probs))` | Can underflow to `0.0` again | Compare the log sums directly. |
| `math.exp(1000)` | Too large for a float: `OverflowError` | Keep the value in log form where possible. |
| Negative log, $-\ln f$ | Largest becomes smallest | **Minimize** $-\ln f$ to **maximize** $f$. |

The last row explains a common convention. A **loss** is a score where smaller is better, and $-\sum \ln p_i$ is such a score. The minus sign reverses the ranking; the log alone does not.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. A calculator is fine.

> [!question] Exit 1: Solve for an exponent  
> Solve $5e^{2x} = 45$ for $x$. Give an exact expression and a decimal.

> [!check]- Answer & Why  
> Divide by 5 to get $e^{2x} = 9$. Apply $\ln$ to both sides, which undoes $\exp$: $2x = \ln 9$. So $x = \frac{\ln 9}{2} = \ln 3 \approx 1.0986$.
>
> The last simplification works because $\ln 9 = \ln(3^2) = 2\ln 3$. Divide by 5 **before** taking the log, so that the exponential stands alone.

> [!question] Exit 2: Build it from a blank file  
> Write `mean_log_score(probs)`, returning the **average** of $\ln p_i$. It should reject an empty list and any probability that is not positive. Add one assert whose answer you know by hand. Then predict, for `[0.02] * 250`, both the raw product and the mean log score.

> [!check]- Answer & Why
>
> 
>
```python
import math

def mean_log_score(probs):
    assert len(probs) > 0, "need at least one probability"
    total = 0.0
    for p in probs:
        assert p > 0, "log needs a positive input"
        total = total + math.log(p)
    return total / len(probs)

assert math.isclose(mean_log_score([0.5, 0.5]), math.log(0.5))
```
>
> The raw product prints `0.0`, since $250 \ln 0.02 \approx -978$, well below $-745$. The mean log score is $\ln 0.02 \approx -3.912$, because averaging identical values returns that value.

> [!question] Exit 3: Transfer to unequal test sets  
> Model A has a total log score of $-200$ on 100 examples. Model B has $-900$ on 1000 examples. A classmate says A is better because $-200 > -900$. Evaluate the claim.

> [!check]- Answer & Why  
> The claim is unsupported. Every added example with $p < 1$ pushes the total further down, so totals over different counts are not comparable. The averages are $-2.0$ for A and $-0.9$ for B. Per example, B scored higher.
>
> As probabilities, $e^{-2.0} \approx 0.14$ and $e^{-0.9} \approx 0.41$. Each is the single probability that, repeated for every example, would give that model's total.
>
> Averaging fixes the difference in **count**, not a difference in **difficulty**. B may simply have had easier examples. A fair comparison scores both models on the same examples, chosen without using them to build either model.

> [!question] Exit 4: Transfer to a combined model  
> A new model averages two models' probabilities: $\ln(0.5p + 0.5q)$. With $p = 0.8$ and $q = 0.2$, a classmate computes $\ln(0.5p) + \ln(0.5q)$. Find both values and explain the error.

> [!check]- Answer & Why  
> Correct: $\ln(0.4 + 0.1) = \ln 0.5 \approx -0.693$.
>
> Classmate: $\ln 0.4 + \ln 0.1 \approx -0.916 - 2.303 = -3.219$.
>
> The classmate's expression equals $\ln(0.4 \cdot 0.1)$, the log of a **product**. The model uses a **sum**. Over many examples, you can turn the outer product into a sum of logs, but each inner addition must stay inside its own log.

---

### Retention Anchors

**Decision triggers**

- Unknown in the exponent: isolate the exponential, then take $\ln$.
- Many positive factors: take the log of **each**, then add.
- Comparing different numbers of examples: compare averages, and check that the examples are comparably hard.

**Invariants**

- $\ln y = x$ means $e^x = y$, and requires $y > 0$.
- $\ln(ac) = \ln a + \ln c$ for positive $a$ and $c$.
- $\ln$ preserves ranking and peak location for positive values. $-\ln$ reverses the ranking.

**Error traps**

- Splitting $\ln(a+b)$.
- Multiplying first and logging afterwards.
- Reading `0.0` as proof that the true value is zero.
- Converting a very negative log sum back with `exp`.
