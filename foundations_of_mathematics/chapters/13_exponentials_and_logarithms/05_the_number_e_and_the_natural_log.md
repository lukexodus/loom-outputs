## The Number e and the Natural Log

### Advance Organizer

**Where this fits.** In Chapter 13 you have met exponential growth with a growth factor $b$ per period, logarithms as exponents, and equations solved by taking logs of both sides. In the last unit (ch13.it04) you solved equations like $b^x = c$ by taking logs and then checking the domain.

**The problem this unit solves.** Two questions are still open:

1. Banks can add interest yearly, monthly, daily, or every second. Does paying interest more often keep making you richer without limit?
2. Exponentials show up in many bases, such as $2^t$, $1.06^t$, and $0.5^t$. Is there one standard base that lets us compare and manipulate them all the same way?

One number, called $e$, answers both. It is the ceiling that more frequent compounding approaches. It is also the base in which growth rates read off directly. Later work in calculus and probability uses base $e$ because its formulas come out cleanest there.

**New ideas (three):**

- Compounding more often
- $e$ as a limiting growth factor
- The natural logarithm

> [!question] Entry Prediction  
> A bank pays **100% interest per year** on $1 (an unrealistically generous rate, chosen so the arithmetic stays clean).
>
> - Paid once at year's end, you get $2.00.
> - Suppose the bank instead pays 50% twice a year, then 25% four times a year, then a tiny slice every second.
>
> What happens to the year-end amount as the payments become more and more frequent?  
> (a) It stays about $2.00. (b) It grows without bound. (c) It keeps growing but settles toward a ceiling.

> [!check]- Answer & Why  
> **(c).** The amount rises with each extra split, but the gains shrink fast and the total settles near $2.72. Each split pays a smaller slice ($1/n$ of the rate), so the extra interest earned on earlier interest is tiny. It looks like (b) at first glance, which is why this is a common wrong guess.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one dollar, one year

The rate is 100% per year, which as a multiplier is a factor of $1 + 1 = 2$.

**Worked Example 1: split the year into 2 and then 4 payments.**

- **Twice a year.** Each half-year pays $\tfrac{1}{2}$ of the 100% rate, so each period multiplies the balance by $1 + \tfrac12 = 1.5$.
  - First half: $\$1 \times 1.5 = \$1.50$.
  - Second half: $\$1.50 \times 1.5 = \$2.25$.
- **Four times a year.** Each quarter pays $\tfrac14$ of the rate, so each period multiplies by $1.25$.
  - $1 \to 1.25 \to 1.5625 \to 1.953125 \to 2.44140625$.
  - After rounding: $2.44.

**Why the factor is $1 + \tfrac1n$.**

- The year's rate is one whole (100%). Cutting it into $n$ equal slices gives $\tfrac1n$ per period.
- Percent is a multiplier, so each period multiplies the balance by $1 + \tfrac1n$.
- There are $n$ periods in the year, and powers are repeated multiplication. So the year-end amount is

  $$
  \left(1 + \frac1n\right)^n.
  $$

#### Representational: watch the values settle

| Payments per year $n$ | Calculation | Year-end amount of $1 | Gap below $e \approx 2.71828$ |
| --- | --- | --- | --- |
| 1 (yearly) | $(1+1)^1$ | $2.0000 | 0.718 |
| 2 | $1.5^2$ | $2.2500 | 0.468 |
| 4 | $1.25^4$ | $2.4414 | 0.277 |
| 12 (monthly) | $(1+\tfrac1{12})^{12}$ | $2.6130 | 0.105 |
| 365 (daily) | $(1+\tfrac1{365})^{365}$ | $2.7146 | 0.0037 |
| 1,000 | $1.001^{1000}$ | $2.7169 | 0.0014 |
| 10,000 | $1.0001^{10000}$ | $2.7181 | 0.00014 |
| 1,000,000 | $(1+10^{-6})^{10^6}$ | $2.71828 | 0.0000014 |

Going from yearly to monthly adds about $0.61. Going from monthly to once per second adds only about $0.10 more. The values climb but flatten out.

#### Abstract: the invariant rule

**Definition.** The number $e$ is the value that $\left(1+\tfrac1n\right)^n$ settles toward as $n$ grows without bound. Mathematicians call that settling value the **limit**, and write

$$
e = \lim_{n \to \infty}\left(1 + \frac1n\right)^n \approx 2.71828.
$$

Read $n \to \infty$ as "$n$ keeps growing past any size you name." No whole-number $n$ ever reaches $e$. The values stay just below it. The number $e$ is irrational, so its decimal digits never end or repeat.

**General rate and time.**

- Take a yearly rate $r$ (as a decimal) for $t$ years, split into $n$ periods per year. The total growth factor is $\left(1+\tfrac rn\right)^{nt}$.
- To see where it settles, let $m = \tfrac nr$, so $\tfrac rn = \tfrac1m$ and $n = mr$. Then

  $$
  \left(1+\frac rn\right)^{nt} = \left(1+\frac1m\right)^{m r t} = \left[\left(1+\frac1m\right)^{m}\right]^{rt}.
  $$
- This step uses the power-of-a-power rule. As $n$ grows, $m$ grows, and the bracket settles toward $e$. So the factor settles toward $e^{rt}$, and

  $$
  \text{Amount} = P \cdot e^{rt}.
  $$

This limiting case is called **continuous compounding**.

```mermaid
flowchart LR
  A["Yearly rate r, time t years"] --> B["Split each year into n periods: rate r/n each"]
  B --> C["Growth factor per period: 1 + r/n"]
  C --> D["Total factor after n t periods: (1 + r/n) to the power n t"]
  D --> E["Let n grow without bound: factor settles toward e to the power r t"]
  E --> F["Amount = starting amount times e to the power r t"]
```

### First-Principles Mechanism & Misconceptions

#### Why the ceiling exists

More frequent compounding does two opposite things at once:

- **It adds more payment events.** Each event multiplies the balance, which pushes the total up.
- **It shrinks each payment.** Each event pays only $\tfrac1n$ of the rate, which pushes the total down.

The two effects almost cancel. The only real gain from splitting further is interest earned on interest within a very short slice of the year. That gain gets smaller each time, as the "Gap below $e$" column shows.

**Boundary conditions:**

- The ceiling holds for a *fixed* rate and a *fixed* time. For $1 at 100\% for one year, the ceiling is $e$. For 6\% over 10 years, it is $e^{0.6}$.
- A ceiling is not the same as "small." A rate and time with $rt = 10$ gives $e^{10} \approx 22{,}026$. It is finite, but large.

#### Misconception refutation: Predict → Refute → Repair

> [!question] Predict  
> A classmate says: "Compounding every second means 31 million compounding events a year. Each one adds interest, so the total must be enormous, and more frequent always means unbounded." Using the table above, is this right?

> [!check]- Answer & Why (Refute)  
> **No.** The table already contradicts it. Going from 12 to 365 payments (30 times more compounding) adds only about $0.10. Going from 365 to 1,000,000 adds less than $0.004. The count of events grows enormously, but the *total* barely moves.

**Repair.** The classmate counted events but forgot their size. With $n$ events, each pays only $\tfrac1n$ of the rate. Adding events shrinks every slice, so the extra interest-on-interest in each slice is tiny. The correct statement is: *more frequent compounding always increases the total, but the total stays below $e^{rt}$.* Frequency gives diminishing returns.

### The Natural Logarithm

Base $e$ gets its own logarithm. The **natural logarithm**, written $\ln$, is the logarithm with base $e$:

$$
\ln x = \log_e x, \qquad \ln x = y \iff e^y = x.
$$

Since a logarithm is an exponent, $\ln x$ answers: "to what power must I raise $e$ to get $x$?"

| Fact | Why |
| --- | --- |
| $\ln e = 1$ | $e^1 = e$ |
| $\ln 1 = 0$ | $e^0 = 1$ |
| $e^{\ln x} = x$ for $x>0$ | $\ln x$ is the exponent that produces $x$ |
| $\ln(e^x) = x$ for all $x$ | $e^x$ is a power of $e$ whose exponent is $x$ |
| $\ln(ab)=\ln a+\ln b$, $\ln\tfrac ab=\ln a-\ln b$, $\ln a^k = k\ln a$ | same laws as any base |
| $\log_b x = \dfrac{\ln x}{\ln b}$ | change of base with base $e$ |

**Domain and graph.** Because $e^y$ is always positive, $\ln x$ is defined only for $x>0$. Its graph is the reflection of $y=e^x$ in the line $y=x$, as for any exponential-log pair.

Useful values: $\ln 2 \approx 0.6931$, $\ln 3 \approx 1.0986$, $\ln 10 \approx 2.3026$.

#### Rewriting any exponential in base $e$

For $b>0$, $b = e^{\ln b}$ by the table. Using the power-of-a-power rule,

$$
b^t = \left(e^{\ln b}\right)^t = e^{(\ln b)\,t}.
$$

**Worked Example 2: continuous growth of money.** An account holds $1,000 at 6% per year, compounded continuously, for 10 years.

1. Set up $A = Pe^{rt}$ with $P = 1000$, $r = 0.06$ per year, $t = 10$ years.
2. The exponent is $rt = 0.06 \times 10 = 0.6$, a pure number because the units cancel.
3. $A = 1000\,e^{0.6} \approx 1000 \times 1.82212 = \$1{,}822.12$.
4. **Reasonableness check.** Compare compounding frequencies for the same deal:

| Compounding | Amount after 10 years |
| --- | --- |
| Yearly | $1,790.85 |
| Monthly | $1,819.40 |
| Daily | $1,822.03 |
| Continuous | $1,822.12 |

Continuous compounding is the largest, but only slightly above daily. The answer sits just above the monthly figure, as expected.

**Worked Example 3: converting a base-2 formula and solving.** A culture's mass is $M = 50\cdot 2^t$ grams after $t$ hours.

1. Rewrite the base: $2^t = e^{(\ln 2)t} \approx e^{0.6931t}$, so $M = 50\,e^{0.6931\,t}$.
2. Interpretation: the continuous growth rate is about 0.6931 per hour. "Doubling every hour" and "continuous rate $\ln 2$" are the same statement.
3. Check at $t=1$: $50\,e^{0.6931} \approx 50\times 2.0000 = 100$ grams, which matches $50\cdot 2^1$.
4. When does $M = 400$? $400 = 50\,e^{0.6931t}$, so $8 = e^{0.6931t}$.
5. Take $\ln$ of both sides: $\ln 8 = 0.6931\,t$, so $t = \dfrac{2.0794}{0.6931} = 3.0$ hours.
6. **Check:** $50\cdot 2^3 = 400$. ✓

**Doubling time under $e^{rt}$.** Setting $e^{rt}=2$ gives $t = \dfrac{\ln 2}{r} \approx \dfrac{0.693}{r}$. At a continuous rate of 5% per year, doubling takes about $0.693/0.05 \approx 13.9$ years.

#### Faded examples

> [!question] Faded Example A (one step hidden)  
> Rewrite $10^t$ in base $e$.
>
> - Step 1: Write $10 = e^{\ln 10}$.
> - Step 2: Apply the power-of-a-power rule: $10^t = \left(e^{\ln 10}\right)^t$.
> - Step 3: **Finish the rewrite using $\ln 10 \approx 2.3026$.**

> [!check]- Answer & Why  
> $10^t = e^{(\ln 10)\,t} \approx e^{2.3026\,t}$. Multiplying exponents in a power of a power turns $(e^{\ln 10})^t$ into a single exponential in $e$. The coefficient 2.3026 is the continuous growth rate equivalent to multiplying by 10 each unit of time.

> [!question] Faded Example B (more hidden)  
> How long until $1,000 grows to $2,500 at 4% per year, compounded continuously?
>
> - Step 1: Set up $1000\,e^{0.04t} = 2500$.
> - Step 2: **Isolate the exponential.**
> - Step 3: **Apply $\ln$ to both sides and solve for $t$.**
> - Step 4: **Check by substitution.**

> [!check]- Answer & Why
>
> - Step 2: Divide by 1000 to get $e^{0.04t} = 2.5$. This isolates the exponential before taking a log, as in ch13.it04.
> - Step 3: $0.04\,t = \ln 2.5 \approx 0.9163$, so $t = \dfrac{0.9163}{0.04} \approx 22.9$ years. The $\ln$ undoes $e^{(\cdot)}$ exactly, so the exponent comes straight down.
> - Step 4: $1000\,e^{0.04\times 22.9} = 1000\,e^{0.916} \approx 2{,}499$, which matches $2,500 up to rounding. ✓

### Contrasting Cases

The same "split into $n$ pieces" idea behaves differently depending on what is held fixed:

| Case | Expression | Rate story | Value at $n=1000$ | Where it settles |
| --- | --- | --- | --- | --- |
| A | $\left(1+\tfrac1n\right)^n$ | 100% per year, one year | 2.7169 | $e \approx 2.71828$ |
| B | $\left(1+\tfrac2n\right)^n$ | 200% per year, one year | 7.3743 | $e^2 \approx 7.38906$ |
| C | $\left(1-\tfrac1n\right)^n$ | lose 100% rate (decay), one year | 0.3677 | $e^{-1} \approx 0.36788$ |
| **Non-example** | $2^n$ | each of $n$ periods pays the *full* 100% | at $n=10$: 1,024 | grows without bound |

**What the cases show:**

- Cases A, B, and C share one pattern. The rate is divided among the $n$ periods (the slice is $\tfrac{\text{rate}}{n}$), and the total settles toward $e^{\text{rate}\times\text{time}}$. Growth and decay both fit.
- The non-example looks similar, since it multiplies $n$ times by a factor of 2. It fails because the full rate is paid each period instead of being divided among them. That is why it grows without bound, and why the "$\tfrac1n$" slice is the heart of the ceiling.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words, explain (1) why the growth factor per period is $1+\tfrac1n$, and (2) why compounding more often does not make the total grow without bound.

> [!check]- Answer & Why  
> (1) The year's rate is split into $n$ equal slices of $\tfrac1n$. Percent is a multiplier, so each period multiplies the balance by $1 + \tfrac1n$, and $n$ periods give the power $n$. (2) More periods mean more multiplications, but each multiplier is closer to 1. The two effects nearly cancel, so the total rises by smaller and smaller amounts and settles toward $e$ (for 100% over one year).

> [!question] Discrimination  
> As $n$ grows, which of these settle toward a fixed value, and which grow without bound? For those that settle, name the value.  
> (i) $\left(1+\tfrac3n\right)^n$ (ii) $3^n$ (iii) $\left(1+\tfrac1n\right)^{n}$ with the rate fixed but the time changed to 5 years, i.e. $\left(1+\tfrac1n\right)^{5n}$.

> [!check]- Answer & Why  
> (i) Settles toward $e^3 \approx 20.09$ (rate 3 for one year, with slice $\tfrac3n$). (ii) Grows without bound. It multiplies by a full factor of 3 each period and no slicing happens. (iii) Settles toward $e^5 \approx 148.4$, because $\left(1+\tfrac1n\right)^{5n} = \left[\left(1+\tfrac1n\right)^n\right]^5$ and the bracket settles toward $e$.

> [!question] Novel transfer  
> A population follows $P = 500\cdot 3^t$ ($t$ in years). (a) Rewrite it as $500\,e^{kt}$ and give $k$. (b) Find its doubling time.

> [!check]- Answer & Why  
> (a) $3^t = e^{(\ln 3)t}$, so $P = 500\,e^{1.0986\,t}$ and $k = \ln 3 \approx 1.0986$ per year. (b) Doubling means $e^{1.0986\,t} = 2$, so $t = \dfrac{\ln 2}{\ln 3} \approx \dfrac{0.6931}{1.0986} \approx 0.631$ years. This matches the change-of-base value $\log_3 2 \approx 0.631$, since $3^{0.631} \approx 2$. ✓

> [!question] Spiral link (percent as a multiplier; growth factor from ch13.it01)  
> An account earns a continuous rate of 8% per year. (a) What is its growth factor for one year? (b) What *annual percent increase* does that equal?

> [!check]- Answer & Why  
> (a) $e^{0.08} \approx 1.0833$. (b) Percent is a multiplier, so a factor of 1.0833 is an increase of about **8.33%** per year. This is slightly above 8%, because interest earns interest continuously. It matches the pattern seen earlier: continuous compounding beats yearly compounding at the same stated rate, but only slightly.

### Retention Anchors

**Primitives**

- $e = \lim_{n\to\infty}(1+\tfrac1n)^n \approx 2.71828$: the value the growth factor settles toward, never reached at any whole $n$.
- General rule: $(1+\tfrac rn)^{nt}$ settles toward $e^{rt}$, so continuous growth is $A = Pe^{rt}$.
- $\ln x = \log_e x$, with $\ln x = y \iff e^y = x$ and $x>0$.
- Any base converts: $b^t = e^{(\ln b)\,t}$.
- Doubling time under $e^{rt}$ is $\dfrac{\ln 2}{r} \approx \dfrac{0.693}{r}$.

**Causal edges**

- Splitting the rate into $\tfrac{\text{rate}}{n}$ slices cancels most of the gain from extra compounding, which produces the ceiling.
- $\ln$ undoes $e^{(\cdot)}$, so an exponent comes straight down when you take $\ln$ of both sides.
- Rewriting in base $e$ works because $b = e^{\ln b}$ and powers of powers multiply exponents.

**Refuted misconception**

- ✗ "Compounding more often grows without bound."
- ✓ More frequent compounding always increases the total, but only up to the ceiling $e^{rt}$. The gains shrink because each slice is smaller.
