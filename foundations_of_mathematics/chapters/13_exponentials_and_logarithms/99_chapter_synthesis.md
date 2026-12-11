## Chapter 13 Synthesis: Exponentials and Logarithms

The chapter in one line: **exponentials turn a number of steps into an amount, and logarithms turn an amount back into a number of steps.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Equal steps multiply by the same factor b"] --> B["Exponential model: y = a * b^x"]
    B --> C["Question: which exponent gives this amount?"]
    C --> D["Logarithm: the inverse of the exponential"]
    E["Exponent laws"] --> F["Log laws"]
    D -->|"a log is an exponent"| F
    D --> G["Solve for unknown exponents and log arguments"]
    F --> G
    B -->|"positive base gives positive outputs"| H["Domain check: log inputs must be positive"]
    H --> G
    B --> I["Split a rate into more and more slices"]
    I --> J["Growth factor approaches a ceiling: e^r per time unit"]
    J --> K["Natural log undoes base e"]
    D --> K
    K -->|"b^t = e^(t ln b)"| G
    G --> L["Exact doubling time and half-life"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Linear** vs **exponential** | Equal steps *add* the same amount | Equal steps *multiply* by the same factor | Treating a constant percent change as a constant amount |
| **Rate** $r$ vs **factor** $b$ | You are describing the change ("loses 5%") | You are writing the model ($b = 0.95$) | Using $0.05$ as the decay factor |
| **Exponential** $b^c = N$ vs **logarithm** $\log_b N = c$ | You know the exponent and want the amount | You know the amount and want the exponent | Swapping which number is the base, input, or output |
| **Match bases** vs **take logs** | Both sides are easy powers of one base: $2^x = 32$ | They are not: $2^x = 30$ | Rounding early, or taking logs before isolating the power |
| $\log(MN)$ vs $\log(M+N)$ | A product splits into $\log M + \log N$ | A sum does **not** split | Writing $\log(M+N) = \log M + \log N$ |
| $\log(x^2)$ vs $(\log x)^2$ | The *input* is squared, so it equals $2\log x$ for $x>0$ | The *output* is squared, so no power law applies | Bringing down an exponent that is not inside the log |
| $P(1+\tfrac rn)^{nt}$ vs $Pe^{rt}$ | Growth is applied $n$ times per time unit | Growth is stated as continuous | Using $e$ for annual or monthly compounding |
| **Reject** $x$ vs **reject** $u = b^x$ | $x$ makes an original log input zero or negative | $u \le 0$, which no power can equal | Rejecting every negative $x$ (a negative exponent is fine) |

### Interleaved Practice Set

Decide which tool each problem needs before you start calculating.

> [!question] Problem 1: The mystery balance  
> A balance is $800$ at year $0$, $920$ at year $1$, and $1058$ at year $2$. The pattern continues.
>
> 1. Is this linear or exponential? Write a model.
> 2. At what time $t$ does the model reach $2000$?

> [!check]- Answer & Why  
> **1.** The differences are $120$ and $138$, so it is not linear. The ratios are both $1.15$, so it is exponential:
>
> $$
> A = 800(1.15)^t
> $$
>
> **2.** Isolate the power first, then take logs:
>
> $$
> 1.15^t = 2.5 \quad\Rightarrow\quad t = \frac{\ln 2.5}{\ln 1.15} \approx 6.56 \text{ years}
> $$
>
> If the balance only updates at the end of each year, it first passes $2000$ at year $7$.
>
> **Why:** A constant ratio identifies the model, and a logarithm recovers the unknown exponent.

> [!question] Problem 2: Two rejected answers  
> Solve both equations. In each one, explain why a candidate gets thrown out.
>
> 1. $\log_2 x + \log_2(x-6) = 4$
> 2. $e^{2x} - 3e^{x} - 10 = 0$

> [!check]- Answer & Why  
> **1.** The domain requires $x > 6$. Combine the logs and rewrite as an exponential:
>
> $$
> x(x-6) = 2^4 \quad\Rightarrow\quad (x-8)(x+2) = 0
> $$
>
> Only $x = 8$ works. The candidate $x=-2$ makes both original log inputs negative.
>
> **2.** Let $u = e^x$:
>
> $$
> u^2 - 3u - 10 = (u-5)(u+2) = 0
> $$
>
> Reject $u = -2$ because $e^x$ is always positive. From $e^x = 5$ we get $x = \ln 5 \approx 1.609$.
>
> **Why:** Both problems produce a $-2$, but it means different things. In the first it is a value of $x$ outside the domain. In the second it is an impossible value of the power $e^x$.

> [!question] Problem 3: Find the broken step  
> To solve $3\cdot 2^x + 4 = 52$, a student writes:
>
> $$
> \log 3 + x\log 2 + \log 4 = \log 52
> $$
>
> What went wrong? Solve it correctly.

> [!check]- Answer & Why  
> The student split the log of a **sum**. The left side is $\log(3\cdot 2^x + 4)$, and the $+4$ cannot be separated into its own log.
>
> Isolate the power first:
>
> $$
> 3\cdot 2^x = 48 \quad\Rightarrow\quad 2^x = 16 \quad\Rightarrow\quad x = 4
> $$
>
> Check: $3\cdot 16 + 4 = 52$.
>
> **Why:** Log laws handle products, quotients, and powers only. Once the power is isolated, the bases match and no calculator is needed.

> [!question] Problem 4: Which doubles first?  
> Account A is modeled by $P(1.06)^t$. Account B earns $5.8\%$ compounded continuously. Here $t$ is in years. A friend says, "B wins, because continuous compounding is the best kind." Is the friend right?

> [!check]- Answer & Why  
> No. Compare the one-year factors:
>
> $$
> \text{A: } 1.06 \qquad \text{B: } e^{0.058} \approx 1.0597
> $$
>
> The doubling times are:
>
> $$
> t_A = \frac{\ln 2}{\ln 1.06} \approx 11.90 \qquad t_B = \frac{\ln 2}{0.058} \approx 11.95
> $$
>
> A doubles slightly sooner in this model.
>
> **Why:** Continuous compounding beats less frequent compounding **at the same stated rate**. Here the rates differ. Note also that $\ln 2 / r$ applies to $e^{rt}$, so for A you divide by $\ln 1.06$, not by $0.06$.

### Novel Transfer Challenge

> [!question] The cooling coffee  
> A cup of coffee starts at $90^\circ\text{C}$ in a $22^\circ\text{C}$ room. After $5$ minutes it is $73^\circ\text{C}$. Assume the **gap** between the coffee and room temperatures shrinks by the same factor over equal time intervals.
>
> 1. Write a model for the coffee's temperature $T$ after $t$ minutes.
> 2. When does the coffee reach $39^\circ\text{C}$?
> 3. Rewrite the gap using base $e$.
> 4. If you graph $\ln(\text{gap})$ against $t$, what shape do you get, and why?

> [!check]- Answer & Why  
> **1.** The gap starts at $90-22 = 68$. After $5$ minutes it is $73 - 22 = 51$. The factor per $5$ minutes is $51/68 = 0.75$, so
>
> $$
> T = 22 + 68(0.75)^{t/5}
> $$
>
> **2.** At $39^\circ\text{C}$ the gap is $17$:
>
> $$
> 68(0.75)^{t/5} = 17 \quad\Rightarrow\quad (0.75)^{t/5} = 0.25 \quad\Rightarrow\quad t = \frac{5\ln 0.25}{\ln 0.75} \approx 24.1 \text{ min}
> $$
>
> **3.** Let $D$ be the gap:
>
> $$
> D = 68e^{\frac{\ln 0.75}{5}t} \approx 68e^{-0.0575t}
> $$
>
> **4.** A straight line. By the product and power laws,
>
> $$
> \ln D = \ln 68 + \left(\frac{\ln 0.75}{5}\right)t
> $$
>
> The starting value is $\ln 68$ and the slope is about $-0.0575$.
>
> **Why it matters:**
>
> - The quantity with a constant ratio is the gap, not the temperature itself. Spotting *what* is exponential is the key step.
> - Linear thinking (lose $17^\circ$ every $5$ minutes) would predict $39^\circ\text{C}$ at $15$ minutes, which is too early.
> - The model approaches $22^\circ\text{C}$ but never reaches it.
> - Taking a log turns repeated multiplication into repeated addition.
