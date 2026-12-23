## Exponents and Logarithms

### Advance Organizer

**Where you are:** Chapter 0 (Pre-Training), unit 8 of 59.

**Refresher:** two events are *independent* when learning that one happened does not change the chance of the other, so the chance that both happen is $P(A) \times P(B)$.

**Problem solved:** chaining many independent events means multiplying many numbers below 1. The result soon gets so small that it is hard to read, and a computer may round it to zero. **Logarithms** let you add instead of multiply, while keeping track of which result is largest.

> [!question] Entry Prediction  
> Commit to both answers, with a reason, before reading on.
>
> 1. A script multiplies $0.1$ by itself until there are 400 factors. Will it print a tiny positive number, `0.0`, or an error?
> 2. Three chances are $0.001$, $0.01$ and $0.0001$. Relabel each with the number of divisions by 10 needed to get there from 1, written with a minus sign: $-3$, $-2$, $-4$. Does the largest chance still get the largest label?

> [!check]- Answer & Why
>
> 1. It prints `0.0`. The true value is positive, but a computer's usual decimal numbers (called *floating-point numbers*) cannot get arbitrarily close to zero. Below roughly $5 \times 10^{-324}$, the value is rounded to zero.
> 2. Yes. $-2$ is the largest label (closest to zero), and it belongs to $0.01$, the largest chance. Fewer divisions by 10 leaves a bigger number.

### Concrete-to-Abstract Model

#### 1. Exponents: repeated multiplication

Flip a fair coin three times. The flips are independent, so the chance of three heads is

$$
\tfrac12 \times \tfrac12 \times \tfrac12 = \left(\tfrac12\right)^3 = \tfrac18
$$

In $b^n$, the **base** $b$ is the number being multiplied, and the **exponent** $n$ counts how many copies there are.

Read this table from top to bottom. Each step down **divides by 2**:

| Power | Meaning | Value |
| --- | --- | --- |
| $2^3$ | $2 \times 2 \times 2$ | $8$ |
| $2^2$ | $2 \times 2$ | $4$ |
| $2^1$ | $2$ | $2$ |
| $2^0$ | $2 \div 2$ | $1$ |
| $2^{-1}$ | $1 \div 2$ | $1/2$ |
| $2^{-2}$ | $1 \div 2^2$ | $1/4$ |

Continuing the pattern gives two rules, for any $b \neq 0$: $b^0 = 1$ and $b^{-n} = 1/b^n$.

Now count copies when two powers of the same base are multiplied:

$$
2^3 \times 2^2 = (2 \times 2 \times 2) \times (2 \times 2) = 2^5
$$

**When you multiply powers of the same base, the exponents add.** Everything about logs and products comes from this.

Exponents need not be whole numbers. Since $10^{0.5} \times 10^{0.5} = 10^1$, the number $10^{0.5}$ must be $\sqrt{10} \approx 3.162$.

#### 2. Logarithms: asking for the exponent

An exponent question gives the base and exponent and asks for the result: $10^3 = \,?$

A **logarithm** question gives the base and result and asks for the exponent: $10^{?} = 1000$. We write $\log_{10}(1000) = 3$.

$$
\log_b(x) = y \quad \text{means exactly} \quad b^y = x
$$

```mermaid
flowchart LR
    E["exponent y = 3"] -->|"raise 10 to it"| R["result x = 1000"]
    R -->|"take log base 10"| E
```

The two operations undo each other: $\log_b(b^y) = y$ and $b^{\log_b x} = x$. Such a pair are called **inverses**.

Three bases are common:

| Written | Base | Python |
| --- | --- | --- |
| $\log_{10} x$ | 10 | `math.log10(x)` |
| $\log_2 x$ | 2 | `math.log2(x)` |
| $\ln x$ (the **natural log**) | $e \approx 2.718$, a fixed number like $\pi$ | `math.log(x)` |

To undo `math.log`, use `math.exp(y)`, which computes $e^y$.

**Boundary: inputs must be positive.** A positive base raised to any real exponent gives a positive result. No real $y$ makes $10^y$ equal $0$ or $-5$, so $\log 0$ and $\log(-5)$ do not exist among real numbers. The base must also be positive and not equal to 1, because every power of 1 is 1.

For a base above 1:

| Input $x$ | Its log | Example |
| --- | --- | --- |
| above 1 | positive | $\log_{10} 100 = 2$ |
| exactly 1 | zero | $\log_{10} 1 = 0$ |
| between 0 and 1 | negative | $\log_{10} 0.01 = -2$ |

> [!question] Quick conversion check  
> Fill in the blanks: (a) $2^5 = 32$ means $\log_2 32 = \_\_$. (b) $\log_{10} 0.001 = \_\_$. (c) $\log_2 (1/8) = \_\_$.

> [!check]- Answer & Why  
> (a) $5$, the exponent that turns 2 into 32. (b) $-3$, because $10^{-3} = 1/1000$. (c) $-3$, because $2^{-3} = 1/8$. The same exponent can answer (b) and (c) because the bases differ.

#### 3. Logs turn products into sums

Take $x = 10^2 = 100$ and $y = 10^3 = 1000$. Their product is $10^{2+3} = 10^5$. So the log of the product is $5 = 2 + 3$.

The same argument works for any positive $x$ and $y$. Write $x = b^m$ and $y = b^n$. Then $xy = b^{m+n}$, so

$$
\log_b(xy) = \log_b x + \log_b y
$$

For $n$ equal factors, adding the same log $n$ times gives

$$
\log_b(x^n) = n \log_b x
$$

```mermaid
flowchart TD
    P["positive chances p1, p2, p3"] -->|"multiply"| Q["product"]
    P -->|"log each one"| L["three logs"]
    L -->|"add"| S["sum of logs"]
    Q -->|"log"| S
```

**Invariant (what stays true):** with a base above 1, a larger positive input always has a larger log, because reaching a larger number needs a larger exponent. **Logging every candidate with the same base keeps their order.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: which delivery route is most reliable?

A route succeeds only if every step succeeds. Steps are independent.

| Route | Step chances | Product | Natural log of each step | Sum of logs |
| --- | --- | --- | --- | --- |
| A | 0.9, 0.8, 0.5 | 0.360 | −0.1054, −0.2231, −0.6931 | ≈ −1.022 |
| B | 0.7, 0.7, 0.7 | 0.343 | −0.3567 three times | ≈ −1.070 |
| C | 0.95, 0.6, 0.6 | 0.342 | −0.0513, −0.5108, −0.5108 | ≈ −1.073 |

1. **Check the inputs.** All chances are positive, so every log exists.
2. **Log each step, then add.** This is valid because the route's chance is a *product* of step chances.
3. **Compare the sums.** $-1.022 > -1.070 > -1.073$, so the order is A, B, C.
4. **Cross-check with the products.** $0.360 > 0.343 > 0.342$ gives the same order.

#### Why bother? Run it with 400 steps

```python
import math

chances = [0.1] * 400          # a list of 400 copies of 0.1
product = 1.0
log_sum = 0.0

for p in chances:
    product = product * p
    log_sum = log_sum + math.log(p)

print(product)                 # 0.0
print(log_sum)                 # about -921.03
```

Change `0.1` to `0.11` and the product still prints `0.0`, but the log sum becomes about $-882.91$. The products look tied. The logs show that the second chain is more likely.

Order matters in the code: log **each factor**, then add. Calling `math.log(product)` after the product has become `0.0` raises a `ValueError`.

#### Faded example: you finish it

Use $\log_{10} 2 \approx 0.301$ and $\log_{10} 3 \approx 0.477$.

> [!question] Complete the blanks  
> Route D has step chances $0.2$ and $0.3$. Route E has step chances $0.5$ and $0.1$.
>
> - $\log_{10} 0.2 = \log_{10} 2 + \log_{10} 0.1 = 0.301 - 1 = -0.699$
> - $\log_{10} 0.3 = \_\_$
> - Route D sum $= \_\_$
> - $\log_{10} 0.5 = \log_{10} 5$ tenths $= \_\_$ (hint: $0.5 = 1 \div 2$, or $2^{-1}$)
> - Route E sum $= \_\_$
> - The more reliable route is $\_\_$

> [!check]- Answer & Why
>
> - $\log_{10} 0.3 = 0.477 - 1 = -0.523$, since $0.3 = 3 \times 0.1$.
> - Route D: $-0.699 + (-0.523) = -1.222$.
> - $\log_{10} 0.5 = \log_{10}(2^{-1}) = -0.301$.
> - Route E: $-0.301 + (-1) = -1.301$.
> - **D**, because $-1.222 > -1.301$. The products agree: $0.06 > 0.05$.

#### Misconception 1: "$\log(a+b) = \log a + \log b$"

Test it with $a = b = 10$. The left side is $\log_{10} 20 \approx 1.301$. The right side is $1 + 1 = 2$, which is $\log_{10} 100$. Adding logs **multiplies** the inputs.

With chances: suppose two outcomes have chances $0.2$ and $0.3$ and cannot both happen. The chance of either one is $0.5$, and $\ln 0.5 \approx -0.693$. But $\ln 0.2 + \ln 0.3 \approx -2.813$, which is $\ln 0.06$. There is no rule that splits the log of a sum.

#### Misconception 2: "Logging can change which candidate is largest"

The usual source of this mistake is reading negative logs by their size. In the worked example, $1.073$ is bigger than $1.022$, but $-1.073$ is **smaller** than $-1.022$. Route C is not the winner.

| Situation | Is the order kept? |
| --- | --- |
| Same base above 1 for all positive candidates | Yes |
| Different bases for different candidates | No guarantee |
| Base between 0 and 1 | No, the order reverses |
| You flip the sign and compare $-\log$ | Reversed: the **smallest** $-\log$ is the largest input |
| Some candidate is zero or negative | Its real log does not exist |

Order is kept, but **gaps and ratios are not**. Base-10 logs of $-2$ and $-3$ describe chances that differ by a factor of 10, not a factor of 1.5.

### Exit Check (Production & Transfer)

Answer on paper without scrolling up.

> [!question] 1. Explain the cause  
> Why does a log turn multiplication into addition? Why does it keep the largest candidate largest?

> [!check]- Answer & Why  
> A log reports an exponent. Multiplying powers of the same base adds their exponents, so the log of a product is the sum of the logs. With a base above 1, a larger positive number needs a larger exponent to produce it, so the order of the candidates stays the same.

> [!question] 2. New case  
> System X needs 300 independent steps to succeed, each with chance $0.99$. System Y needs 30 steps, each with chance $0.90$. Use $\ln 0.99 \approx -0.01005$ and $\ln 0.90 \approx -0.10536$. Which system is more likely to succeed? Then write X's chance using $e$.

> [!check]- Answer & Why  
> X: $300 \times (-0.01005) = -3.015$. Y: $30 \times (-0.10536) \approx -3.161$. **X** is more likely, because $-3.015 > -3.161$. The multiplication by the step count comes from $\ln(p^n) = n \ln p$. X's chance is $e^{-3.015} \approx 0.049$, since raising $e$ to the log undoes the log.

> [!question] 3. Audit this code  
> It is meant to return the natural log of the chance that all independent steps succeed. Every chance is positive. Find the error and describe the fix.
>
> 
>
```python
def log_chance(chances):
    total = 0.0
    for p in chances:
        total = total + p
    return math.log(total)
```

> [!check]- Answer & Why  
> It returns the **log of a sum**, but the chance that all steps succeed is a **product**. The loop should add the logs: `total = total + math.log(p)`, and the last line should be `return total`. For chances `[0.5, 0.5]`, the faulty version returns $\ln 1 = 0$, claiming certain success. The correct value is $\ln 0.25 \approx -1.386$.

> [!question] 4. Work backwards  
> One particular sequence of fair coin flips has chance $1/1024$. How many flips are in it?

> [!check]- Answer & Why  
> Solve $(1/2)^n = 1/1024$. Since $\log_2(1/1024) = -10$ and $\log_2\left((1/2)^n\right) = -n$, we get $n = 10$. A logarithm is the tool for finding an unknown exponent.

### Retention Anchors

**Core primitives**

- $b^n$: $n$ copies of $b$ multiplied, extended by $b^0 = 1$ and $b^{-n} = 1/b^n$.
- $\log_b x = y$ means $b^y = x$.
- $\log(xy) = \log x + \log y$ and $\log(x^n) = n \log x$.

**Causal edges**

- Exponents add under multiplication → logs turn products into sums.
- Larger input needs larger exponent (base above 1) → logs keep order.
- Sums of logs stay a manageable size → chains can be compared even when their products round to `0.0`.

**Boundary conditions**

- Real logs need positive inputs.
- Order is kept only with one shared base above 1.
- There is no splitting rule for $\log(a+b)$.
- Gaps between logs are not gaps between the original numbers.
