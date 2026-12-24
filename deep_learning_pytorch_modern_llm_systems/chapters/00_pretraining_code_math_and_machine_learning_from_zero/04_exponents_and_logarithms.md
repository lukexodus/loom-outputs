## Exponents and Logarithms

### Advance Organizer

**Goal.** You will take five numbers between 0 and 1 that are multiplied together, rewrite the multiplication as an addition, and predict the sign and size of the result before computing it.

**Refresher (ch00.it03).** You can rearrange expressions using legal algebra moves, and composing two functions means feeding the output of one into the other.

**When you need this.** A language model (a program that predicts text) gives each next piece of a sentence a score between 0 and 1 for how likely it thinks that piece is. It scores a whole sentence by multiplying those scores. Long chains of small numbers are awkward to read and compare, so we turn them into additions.

**Three ideas in this unit:**

1. Exponent rules
2. `exp` and the natural log undo each other
3. A log turns products into sums

**Two symbols and words.** The sign $\approx$ means "is close to". The numbers being multiplied together are called **factors**.

> [!question] Entry Prediction  
> Answer all three before reading on. Guessing is fine.
>
> 1. You multiply five numbers, each between 0 and 1. Is the result bigger or smaller than each of them?
> 2. There is a tool called "log" that turns that multiplication into an addition. Would you expect the final total to be positive or negative?
> 3. Is $\log(2+3)$ equal to $\log 2 + \log 3$?

> [!check]- Answer & Why
>
> 1. **Smaller.** Multiplying by a number below 1 shrinks what you had. Half of 0.8 is 0.4, which is less than both 0.5 and 0.8.
> 2. **Negative.** Each number below 1 has a negative log, and adding negatives gives a negative.
> 3. **No.** Logs turn *multiplication* into addition. So $\log 2 + \log 3$ equals $\log(2 \times 3)$, which is $\log 6$, and not $\log 5$.

### Conceptual Why + Worked Example

#### Step A: Exponents count repeated multiplication

In $2^3$, the **base** is 2 and the **exponent** is 3. It means three copies of 2 multiplied: $2 \times 2 \times 2 = 8$.

Every exponent rule comes from counting copies:

$$
2^3 \times 2^2 = (2 \times 2 \times 2)\times(2 \times 2) = 2^5 = 32
$$

Three copies and two more copies make five copies.

Now watch what happens when you step the exponent down by one each time:

| Power | $2^3$ | $2^2$ | $2^1$ | $2^0$ | $2^{-1}$ | $2^{-2}$ |
| --- | --- | --- | --- | --- | --- | --- |
| Value | 8 | 4 | 2 | 1 | 1/2 | 1/4 |

Each step to the right divides by 2. Keeping that pattern going tells us what zero and negative exponents must mean.

| Move | Rule | Concrete check | Why |
| --- | --- | --- | --- |
| Multiply, same base | $a^m a^n = a^{m+n}$ | $8 \times 4 = 32 = 2^5$ | Copies pile up |
| Divide, same base | $a^m / a^n = a^{m-n}$ | $32 / 4 = 8 = 2^3$ | Copies cancel |
| Power of a power | $(a^m)^n = a^{mn}$ | $8^2 = 64 = 2^6$ | $n$ groups of $m$ copies |
| Zero exponent | $a^0 = 1$ | $2^3/2^3 = 1$ | Everything cancels |
| Negative exponent | $a^{-n} = 1/a^n$ | $2^{-2} = 1/4$ | Copies left in the bottom |

Here $a$ must not be zero whenever you divide or use a zero or negative exponent.

Exponents can also be in between whole numbers. For example, $9^{1/2} = 3$, because $9^{1/2} \times 9^{1/2} = 9^1$. The same rules hold for any exponent as long as the base is positive, and a calculator supplies the values.

> [!question] Quick check  
> Write $10^4 \times 10^{-6} / 10^{-1}$ as a single power of 10, then as a decimal.

> [!check]- Answer & Why  
> $10^{4 + (-6) - (-1)} = 10^{-1} = 0.1$. Multiplying adds exponents and dividing subtracts them. Subtracting $-1$ adds 1.

#### Step B: `exp` and natural log undo each other

The number $e \approx 2.718$ is a fixed constant, like $\pi$. It is the standard base in machine learning, and the reason becomes clear later in the course.

The function **exp** takes an input $x$ and outputs $e^x$:

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- |
| $\exp(x)$ | 0.135 | 0.368 | 1 | 2.718 | 7.389 |

Read the table from top to bottom and you are doing `exp`. Read it from bottom to top and you are doing the **natural log**, written $\ln$. It answers one question:

$$
\ln(y) = \text{the exponent you must put on } e \text{ to get } y
$$

So $\ln(7.389) \approx 2$ and $\ln(0.368) \approx -1$.

Two functions are **inverses** when composing them hands you back your original input. This is the composition idea from ch00.it03:

$$
\ln(\exp(x)) = x \quad \text{for any } x
$$

$$
\exp(\ln(y)) = y \quad \text{for } y > 0
$$

For example, $\ln(\exp(-2)) = -2$ and $\exp(\ln 7) = 7$.

Here is the shape of $\ln$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 310" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Natural log curve (svg_diagram)</title>  
 <rect x="90" y="20" width="75" height="270" fill="currentColor" fill-opacity="0.08" />  
 <line x1="90" y1="20" x2="90" y2="290" stroke="currentColor" stroke-width="1.5" />  
 <line x1="90" y1="130" x2="480" y2="130" stroke="currentColor" stroke-width="1.5" />  
 <polyline points="93.8,279.8 97.5,245.1 105,210.5 112.5,190.2 127.5,164.7 146.3,144.4 165,130 202.5,109.7 240,95.3 293.9,80 315,75.1 390,60.7 465,49.5" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <circle cx="165" cy="130" r="4" />  
 <circle cx="293.9" cy="80" r="4" />  
 <text x="170" y="146">ln(1) = 0</text>  
 <text x="298" y="96">ln(e) = 1</text>  
 <text x="170" y="200">shaded: inputs between 0 and 1</text>  
 <text x="170" y="217">give negative outputs</text>  
 <text x="8" y="70">no curve</text>  
 <text x="8" y="86">at x ≤ 0</text>  
 <text x="72" y="84">1</text>  
 <text x="68" y="184">−1</text>  
 <text x="68" y="234">−2</text>  
 <text x="68" y="284">−3</text>  
 <text x="96" y="16">output ln(x)</text>  
 <text x="430" y="146">input x</text>  
 <text x="200" y="305">Natural log (svg_diagram)</text>  
</svg>

The curve only ever climbs as you move right. **A bigger input always gives a bigger log.**

**Misconception to drop: "a more negative log means a larger input."** It is the other way round. $\ln(0.1) \approx -2.303$ and $\ln(0.001) \approx -6.908$. The more negative log belongs to the *smaller* input. The digits after the minus sign grow as the input shrinks toward zero.

#### Step C: A log turns a product into a sum

Start concrete. Take $a = e^2$ and $b = e^{-3}$:

$$
a \times b = e^2 \times e^{-3} = e^{-1}
$$

So $\ln(a \times b) = -1$, which is $2 + (-3)$, which is $\ln a + \ln b$.

The same steps work for any positive $a$ and $b$. Write $a = e^m$ and $b = e^n$. Then $ab = e^{m+n}$, so:

$$
\ln(ab) = m + n = \ln a + \ln b \qquad (a > 0,\ b > 0)
$$

The log is an exponent, and exponents add when you multiply. Two relatives follow from the other exponent rules:

$$
\ln(a/b) = \ln a - \ln b \qquad \ln(a^k) = k \ln a
$$

**Misconception to drop: "$\ln(a+b) = \ln a + \ln b$."** Test it with $a = 2$ and $b = 3$. The left side is $\ln 5 \approx 1.609$. The right side is $0.693 + 1.099 = 1.792$, which is $\ln 6$. The rule is about products only.

#### Worked example: five numbers

**Problem.** Rewrite $0.5 \times 0.8 \times 0.25 \times 0.4 \times 0.5$ as a sum of logs. Predict its sign and size, then compute it.

Use this lookup table throughout:

| $x$ | 0.1 | 0.2 | 0.25 | 0.4 | 0.5 | 0.8 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\ln x$ | $-2.303$ | $-1.609$ | $-1.386$ | $-0.916$ | $-0.693$ | $-0.223$ | $0$ |

**1. Predict the sign.** All five factors are between 0 and 1, so all five logs are negative. *The sum is negative.*

**2. Bracket the size.** The smallest factor is 0.25 and the largest is 0.8. The sum must lie between five copies of the smallest log and five copies of the largest:

$$
5 \times (-1.386) = -6.93 \quad\text{and}\quad 5 \times (-0.223) = -1.115
$$

*Why:* every one of the five logs sits between those two values.

**3. Rewrite as a sum.**

$$
\ln(\text{product}) = \ln 0.5 + \ln 0.8 + \ln 0.25 + \ln 0.4 + \ln 0.5
$$

*Why:* apply the product rule repeatedly, peeling off one factor at a time. All factors are positive, so this is allowed.

**4. Add.**

$$
-0.693 - 0.223 - 1.386 - 0.916 - 0.693 = -3.911
$$

It is inside the bracket from step 2.

**5. Go back with `exp`.** $\exp(-3.911) \approx 0.020$.

*Why:* `exp` undoes `ln`, so it recovers the product.

**6. Check directly.** $0.5 \times 0.8 = 0.4$, then $0.1$, then $0.04$, then $0.02$. ✓

With more decimal places in each log, the sum is $-3.912$. The small gap in step 4 comes from keeping only three decimals per entry.

**A second size test.** Since $\ln 0.1 \approx -2.303$, each $-2.303$ in the total is worth one factor of ten. Our total lies between $-2.303$ and $-4.605$, so the product lies between 0.1 and 0.01.

The two routes reach the same place:

```mermaid
flowchart LR
    A["five positive numbers<br/>0.5, 0.8, 0.25, 0.4, 0.5"]
    B["product<br/>0.02"]
    C["five logs<br/>each negative"]
    D["sum of logs<br/>about -3.912"]
    A -->|multiply| B
    A -->|ln each one| C
    C -->|add| D
    B -->|ln| D
    D -->|exp| B
```

#### Run it

```python
import math

numbers = [0.5, 0.8, 0.25, 0.4, 0.5]   # a list: several values in order

product = 1.0
log_sum = 0.0
for x in numbers:
    product *= x              # same as product = product * x
    log_sum += math.log(x)    # math.log means natural log, ln

print(product)
print(log_sum)
print(math.exp(log_sum))

# math.isclose is True when two decimals agree very closely
assert math.isclose(log_sum, math.log(product))
assert math.isclose(math.exp(log_sum), product)
```

You should see values very close to 0.02, $-3.912$ and 0.02. The last printed digits may differ slightly from exact hand arithmetic, so the test uses `math.isclose` instead of `==`.

### Faded Example

**Problem.** Handle $0.2 \times 0.5 \times 0.1 \times 0.5 \times 0.2$. Use the lookup table above.

**Step 1 (done for you).** All factors are between 0 and 1, so the sum of logs is negative.

> [!question] Step 2 and Step 3: you fill these in
>
> - Step 2: the sum lies between $5 \times$ ______ and $5 \times$ ______.
> - Step 3: write $\ln(\text{product})$ as a sum of five logs, and say what condition lets you do that.

> [!check]- Answer & Why
>
> - Step 2: between $5 \times (-2.303) = -11.515$ and $5 \times (-0.693) = -3.465$, because the factors run from 0.1 to 0.5.
> - Step 3: $\ln 0.2 + \ln 0.5 + \ln 0.1 + \ln 0.5 + \ln 0.2$. This is allowed because every factor is greater than 0.

> [!question] Steps 4 to 6: you fill these in
>
> - Step 4: add the five logs.
> - Step 5: between which two powers of ten is the product, or is it very close to one of them?
> - Step 6: multiply the factors directly to check.

> [!check]- Answer & Why
>
> - Step 4: $-1.609 - 0.693 - 2.303 - 0.693 - 1.609 = -6.907$.
> - Step 5: $3 \times (-2.303) = -6.909$, so the product is very close to $10^{-3} = 0.001$.
> - Step 6: $0.2 \times 0.5 = 0.1$, then $0.01$, then $0.005$, then $0.001$. ✓ The two routes agree, apart from the last decimal of the table values.

### Boundary Conditions & Failure Modes

**Zero and negative inputs have no real log.** $e^x$ is positive for every $x$. No exponent can produce 0 or a negative number, so $\ln 0$ and $\ln(-2)$ are undefined. In Python, `math.log(0)` and `math.log(-2)` stop with a `ValueError`.

**One zero factor breaks the rewrite.** The product is simply 0, but you cannot write it as a sum of logs.

**Two negative factors also break it.** $(-2) \times (-3) = 6$ has a log, but $\ln(-2) + \ln(-3)$ does not exist. Every factor must be positive, not just the product.

**Moves that look right but are not:**

| Tempting but wrong | Counterexample | Correct statement |
| --- | --- | --- |
| $\ln(a+b) = \ln a + \ln b$ | $\ln 2 \ne \ln 1 + \ln 1 = 0$ | No rule splits a log of a sum |
| $e^{a+b} = e^a + e^b$ | $e^0 = 1$, but $e^0 + e^0 = 2$ | $e^{a+b} = e^a e^b$ |
| $2^3 \times 3^2 = 6^5$ | $72 \ne 7776$ | Adding exponents needs the same base |
| $\ln(a) \times \ln(b) = \ln(ab)$ | $\ln 1 \times \ln 5 = 0 \ne \ln 5$ | $\ln a + \ln b = \ln(ab)$ |

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back. For Part 1, use only $\ln 0.5 \approx -0.693$ and $\ln 0.1 \approx -2.303$.

> [!question] Part 1: unassisted problem  
> For $0.5 \times 0.25 \times 0.1 \times 0.5 \times 0.2$:
>
> 1. Predict the sign and give a bracket for the sum of logs.
> 2. Work out $\ln 0.25$ and $\ln 0.2$ from the two values given.
> 3. Compute the sum of logs.
> 4. Say between which powers of ten the product lies.

> [!check]- Answer & Why
>
> 1. Negative. The factors run from 0.1 to 0.5, so the sum is between $-11.515$ and $-3.465$.
> 2. $0.25 = 0.5^2$, so $\ln 0.25 = 2 \ln 0.5 = -1.386$. For 0.2, write it as $0.1 / 0.5$, so $\ln 0.2 = -2.303 - (-0.693) = -1.610$.
> 3. $-0.693 - 1.386 - 2.303 - 0.693 - 1.610 = -6.685$.
> 4. It lies between $-4.605$ and $-6.908$, so the product is between 0.01 and 0.001. The direct value is 0.00125.

> [!question] Part 2: write it from a blank file  
> Write a function `log_product(numbers)` that returns the sum of the natural logs. It should stop with a clear message if any number is not positive. Add one assert-based test.

> [!check]- Answer & Why
>
> 
>
```python
import math

def log_product(numbers):
    total = 0.0
    for x in numbers:
        assert x > 0, "log needs a positive input"
        total += math.log(x)
    return total

result = log_product([0.5, 0.25, 0.1, 0.5, 0.2])
assert math.isclose(result, math.log(0.00125))
```
>
> The total starts at 0 because adding 0 changes nothing, just as a running product starts at 1. The positivity check runs on each factor, so two negatives cannot slip through.

> [!question] Part 3: a new situation  
> Two language models score the same sentence. Model A's sum of logs is $-4.2$ and Model B's is $-9.1$.
>
> 1. A teammate says B gave the sentence the higher score because 9.1 is bigger. Are they right?
> 2. How many times larger is one product than the other? Answer as a power of $e$, then estimate it.

> [!check]- Answer & Why
>
> 1. **No.** $-4.2$ is greater than $-9.1$, and `exp` preserves that order. Model A gave the higher score.
> 2. $e^{-4.2} / e^{-9.1} = e^{-4.2 - (-9.1)} = e^{4.9} \approx 134$. Dividing same-base powers subtracts exponents. A *difference* between two log sums is a *ratio* between the original products.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A long product of positive numbers | Take `ln` and add |
| A sum of logs you want as a product | Apply `exp` |
| A difference between two log sums | Read it as a ratio: $e^{\text{difference}}$ |
| Any factor that is 0 or negative | Stop, because the log rewrite does not apply |

**Invariants (always true)**

- $\exp(x)$ is always positive.
- For positive inputs, a bigger input gives a bigger `ln`.
- Between 0 and 1 the log is negative, at 1 it is zero, and above 1 it is positive.

**Error traps**

- Splitting $\ln(a+b)$. Only products split.
- Reading a more negative log as a larger input. It means a smaller one.
- Checking only that the product is positive. Each factor must be positive.

**One-sentence recall:** a log is an exponent, and exponents add when numbers multiply.

In the next unit you will learn a compact way to write long additions like the ones above.
