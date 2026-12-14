## Exponentials and Logarithms

### Advance Organizer

**Goal.** By the end you can (1) write very large and very small numbers as powers of ten, (2) convert between "a number" and "the exponent of ten that makes it" (a logarithm, or *log*), and (3) predict how a log changes when its input is multiplied by some factor, without a calculator for the shift.

**Prerequisite refresher.** You already work with decimals, fractions, percentages, and negative numbers: $0.001$ is $\tfrac{1}{1000}$, and $-2 - 3 = -5$. That is all the arithmetic this unit needs.

**Why chemistry needs this.** Concentrations, equilibrium constants, and reaction speeds can differ by factors of a million or more. For example, the H⁺ concentration of an acid can be $0.1\ \text{M}$, while in pure water it is $0.0000001\ \text{M}$. Later units use logs to put those numbers on a manageable scale (acidity, pH, is one such case) and to compare how fast a reaction goes (kinetics) with how far it goes (equilibrium). This unit builds only the math tool.

**Defaults used here.** `log` means base ten and `ln` means base $e$. You have a calculator with `log` and `ln` keys. We keep extra decimal digits; rounding rules come in later units.

> [!question] Entry Prediction  
> A calculator tells you $\log 10 = 1$, $\log 100 = 2$, and $\log 1000 = 3$. Make two predictions before reading on:
>
> 1. What is $\log 2000$? A friend says "2000 is double 1000, so the log doubles: 6."
> 2. Another friend says "$\log(10 + 10)$ must equal $\log 10 + \log 10$, which is 2." Is $\log 20$ equal to 2?
>
> Write your guesses down.

> [!check]- Answer & Why  
> Both friends are wrong. $\log 2000 = 3.301$ and $\log 20 = 1.301$.
>
> A log counts *powers of ten*, not "how big." Doubling a number adds a fixed small amount (0.301) to its log instead of doubling it. And $\log 10 + \log 10 = 2$ is really $\log 100$, because adding logs corresponds to *multiplying* the numbers ($10 \times 10$), not adding them. The rest of the unit builds the reasoning behind both facts.

---

### Conceptual Why + Worked Example

#### Step 1: Powers of ten and scientific notation

A **power of ten** is 10 multiplied by itself some number of times. The small raised number is the **exponent**.

| Written | Meaning | Value |
| --- | --- | --- |
| $10^3$ | $10 \times 10 \times 10$ | 1000 |
| $10^1$ | just one 10 | 10 |
| $10^0$ | by convention (it keeps the pattern below consistent) | 1 |
| $10^{-1}$ | $\tfrac{1}{10}$ | 0.1 |
| $10^{-2}$ | $\tfrac{1}{10^2} = \tfrac{1}{100}$ | 0.01 |

Each step down in exponent divides by 10, which is why $10^0 = 1$ and negative exponents give fractions.

**Scientific notation** writes any positive number as a *coefficient between 1 and 10* times a power of ten. It shows size at a glance.

- $0.00025 \to 2.5 \times 10^{-4}$ (the decimal point moves 4 places right to land between 2 and 5, so the exponent is $-4$).
- The number of particles in one mole, $602{,}000{,}000{,}000{,}000{,}000{,}000{,}000$, becomes $6.02 \times 10^{23}$.

Two exponent rules follow from counting factors of 10. Check them with concrete numbers:

- Multiplying adds exponents: $100 \times 1000 = 10^2 \times 10^3 = 10^5 = 100{,}000$.
- Raising a power to a power multiplies exponents: $(10^2)^3 = 100 \times 100 \times 100 = 10^6$.

Keep these two rules in mind. The log rules below are these same rules translated.

#### Step 2: Logarithms as the "undo" of exponentiation

Exponentiation asks: *"10 to the power 3 gives what number?"* Answer: 1000. A **logarithm** (base 10, written $\log$) asks the reverse question: *"1000 is 10 to the power of what?"* Answer: 3.

$$
\log x = n \quad\text{means}\quad 10^n = x
$$

```mermaid
flowchart LR
  A["exponent n, e.g. 3"] -->|"raise 10 to it: 10^n"| B["number x, e.g. 1000"]
  B -->|"log: what exponent of 10 gives x?"| A
```

Each arrow undoes the other: $\log(10^n) = n$ and $10^{\log x} = x$.

| $x$ | 0.001 | 0.01 | 1 | 10 | 1000 |
| --- | --- | --- | --- | --- | --- |
| $\log x$ | $-3$ | $-2$ | $0$ | $1$ | $3$ |

Numbers between powers of ten get logs between whole numbers. Since $10 < 2000 < 10000$, $\log 2000$ must lie between 3 and 4. That already shows it cannot be 6.

**The natural log.** The same idea works with a different base. The number $e \approx 2.718$ is a constant that appears throughout science, and you can treat it as just another base for now. The **natural log** $\ln x$ asks "$e$ to what power gives $x$?" So $\ln e = 1$ and $\ln 1 = 0$, just as $\log 10 = 1$ and $\log 1 = 0$. The two logs differ only by a fixed multiplier, because $\ln 10 \approx 2.303$:

$$
\ln x \approx 2.303 \times \log x
$$

For example, $\ln 1000 = 3 \times 2.303 = 6.908$.

#### Step 3: The two log rules

Take two numbers written as powers of ten, $a = 10^p$ and $b = 10^q$, so $\log a = p$ and $\log b = q$. Then $a \times b = 10^{p+q}$, using the "multiplying adds exponents" rule. Reading that back through the log gives the first rule.

| Rule | Statement | Where it comes from |
| --- | --- | --- |
| **Products add** | $\log(a \times b) = \log a + \log b$ | $10^p \times 10^q = 10^{p+q}$ |
| **Powers multiply** | $\log(a^n) = n \times \log a$ | $(10^p)^n = 10^{pn}$ |
| *Consequence:* quotients subtract | $\log\!\left(\tfrac{a}{b}\right) = \log a - \log b$ | dividing is multiplying by $b^{-1}$ |

These rules work for any base, including $\ln$. Three reference values (from a calculator) let you do much by hand: $\log 2 = 0.301$, $\log 3 = 0.477$, $\log 5 = 0.699$.

Here is the power rule in action: $\log 8 = \log(2^3) = 3 \times 0.301 = 0.903$.

#### Worked Example A: $\log 2000$ by splitting

1. **Split the number into a coefficient times a power of ten:** $2000 = 2 \times 1000$. *Why:* we know the log of 1000 exactly, and the coefficient is a small number we have in our reference list.
2. **Apply "products add":** $\log 2000 = \log 2 + \log 1000$. *Why:* the log of a product is the sum of the logs.
3. **Insert values:** $0.301 + 3 = 3.301$.
4. **Check by undoing:** $10^{3.301} = 10^3 \times 10^{0.301} = 1000 \times 2 = 2000$. ✓

So doubling the input added $0.301$ to the log instead of doubling it.

#### Worked Example B: how a log shifts when the input is multiplied, and going backward

A solution has a concentration of $4.0 \times 10^{-3}\ \text{M}$. It is diluted 100-fold to $4.0 \times 10^{-5}\ \text{M}$. (We feed the log the plain number, since logs accept only unitless inputs; see Boundary Conditions below.)

1. **Log of the original number:** $\log(4.0 \times 10^{-3}) = \log 4.0 + \log 10^{-3} = 0.602 - 3 = -2.398$. *Why:* products add, and $\log 10^{-3} = -3$ by definition.
2. **Log of the diluted number:** $\log(4.0 \times 10^{-5}) = 0.602 - 5 = -4.398$.
3. **Compare:** the shift is $-4.398 - (-2.398) = -2$. *Why:* dividing by 100 is multiplying by $10^{-2}$, which adds $\log 10^{-2} = -2$. The coefficient's $0.602$ never changed, since only the power of ten did.
4. **Go backward** (given $\log x = -4.398$, find $x$): split the exponent into a whole number plus a positive decimal: $-4.398 = -5 + 0.602$. Then $x = 10^{-5} \times 10^{0.602}$. The calculator (or the table: $\log 4 = 0.602$) gives $10^{0.602} = 4.0$, so $x = 4.0 \times 10^{-5}$. ✓

The whole number in a log locates the power of ten. The decimal part locates the coefficient.

The diagram below shows the pattern: *equal multiplication factors give equal jumps*, wherever you start.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 215" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Log number line: equal multiplication factors give equal jumps (svg_diagram)</title>  
<line x1="90" y1="110" x2="650" y2="110" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2">  
<line x1="90" y1="104" x2="90" y2="116" />  
<line x1="174.3" y1="104" x2="174.3" y2="116" />  
<line x1="223.6" y1="104" x2="223.6" y2="116" />  
<line x1="285.7" y1="104" x2="285.7" y2="116" />  
<line x1="370" y1="104" x2="370" y2="116" />  
<line x1="454.3" y1="104" x2="454.3" y2="116" />  
<line x1="565.7" y1="104" x2="565.7" y2="116" />  
<line x1="650" y1="104" x2="650" y2="116" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="90" y="135">1</text>  
<text x="174.3" y="135">2</text>  
<text x="223.6" y="135">3</text>  
<text x="285.7" y="135">5</text>  
<text x="370" y="135">10</text>  
<text x="454.3" y="135">20</text>  
<text x="565.7" y="135">50</text>  
<text x="650" y="135">100</text>  
<text x="90" y="153">0</text>  
<text x="174.3" y="153">0.301</text>  
<text x="223.6" y="153">0.477</text>  
<text x="285.7" y="153">0.699</text>  
<text x="370" y="153">1</text>  
<text x="454.3" y="153">1.301</text>  
<text x="565.7" y="153">1.699</text>  
<text x="650" y="153">2</text>  
<text x="132" y="72">×2 = +0.301</text>  
<text x="412" y="72">×2 = +0.301</text>  
<text x="230" y="203">×10 = +1</text>  
<text x="510" y="203">×10 = +1</text>  
</g>  
<g fill="currentColor" text-anchor="start">  
<text x="4" y="135">number x</text>  
<text x="4" y="153">log x</text>  
</g>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<path d="M90 88 V80 H174.3 V88" />  
<path d="M370 88 V80 H454.3 V88" />  
<path d="M90 175 V183 H370 V175" />  
<path d="M370 175 V183 H650 V175" />  
</g>  
</svg>

The jump from 1 to 2 and the jump from 10 to 20 have the same width, although 10 to 20 spans ten times more numbers. That is the "products add" rule drawn out.

---

### Faded Example

> [!question] Fill in the missing steps  
> A number $x$ is $3.0 \times 10^{-4}$. Use $\log 3 = 0.477$.
>
> **(a)** Find $\log x$.
>
> - Step 1 (given): split as $\log 3.0 + \log 10^{-4}$.
> - Step 2: insert values: $\log x = \underline{\qquad} + \underline{\qquad}$
> - Step 3: simplify: $\log x = \underline{\qquad}$
>
> **(b)** The number is then multiplied by 1000. Without recomputing from scratch, what does the log shift by, and what is the new log?
>
> **(c)** Convert the new log back into an ordinary decimal number. (Hint: split the new log into a whole number plus a positive decimal.)

> [!check]- Answer & Why  
> **(a)** Step 2: $0.477 + (-4)$. Step 3: $\log x = -3.523$. *Why:* products add, and $\log 10^{-4} = -4$ by definition.
>
> **(b)** Multiplying by $1000 = 10^3$ adds $\log 10^3 = +3$. New log: $-3.523 + 3 = -0.523$. *Why:* the coefficient 3.0 is unchanged. Only the power of ten moves, and the log shifts by exactly that exponent.
>
> **(c)** Split: $-0.523 = -1 + 0.477$. Then $10^{-0.523} = 10^{-1} \times 10^{0.477} = 0.1 \times 3.0 = 0.30$. *Check:* $3.0 \times 10^{-4} \times 1000 = 0.30$. ✓ *Why the split works:* the whole-number part becomes a power of ten, and the positive decimal part ($0.477$) is the log of the coefficient you already know.

---

### Boundary Conditions & Failure Modes

**Domain: positive, unitless inputs only.**

- **Zero and negatives have no log.** Powers of 10 can get very small ($10^{-100}$) but never reach 0, and they are never negative. So no exponent produces 0 or a negative number. A calculator shows "error" for $\log 0$ and $\log(-5)$.
- **Units must go.** An exponent like "10 to the power of 0.004 mol/L" has no meaning. For a concentration of $0.004\ \text{M}$, chemists feed the log the plain number $0.004$ (the value divided by the 1 M reference). Check that the input has no units before you log it.
- **Programming trap.** In many languages (for example Python's `math.log`), "log" means the *natural* log. Base ten is a separate function (`math.log10`). Know which key or function you are using.

**The two misconceptions, refuted with numbers**

| Tempting claim | Counterexample | What is actually true |
| --- | --- | --- |
| $\log(a + b) = \log a + \log b$ | $\log(10+10) = \log 20 = 1.301$, but $\log 10 + \log 10 = 2$ | $\log a + \log b = \log(a \times b)$; here $\log 100 = 2$. There is no rule for the log of a sum. |
| Doubling a number doubles its log | $\log 10 = 1$ but $\log 20 = 1.301$, not 2 | Doubling *adds* $0.301$. Only *squaring* doubles the log: $\log 100 = 2 \times \log 10$. |

**Other near-miss errors:** $\dfrac{\log a}{\log b} \neq \log\!\left(\dfrac{a}{b}\right)$, and $\log(a - b) \neq \log a - \log b$. Quotients subtract *inside* the log's argument ($\log\frac{a}{b}$), and a ratio of two logs is a different thing entirely.

**Scope note.** The contrast between kinetic control (which product forms fastest) and thermodynamic control (which product is most stable) comes in later chapters. Both rely on quantities spanning many powers of ten, which is why this tool comes first.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Using only $\log 2 = 0.301$ and $\log 3 = 0.477$ (no calculator `log` key):
>
> **(a)** $\log 6$  
> **(b)** $\log 16$  
> **(c)** $\log 0.0012$ (hint: $1.2 = \tfrac{12}{10}$ and $12 = 4 \times 3$)  
> **(d)** A student claims $\log 20 + \log 30 = \log 50$. Evaluate the left side, and say whether the claim is correct.

> [!check]- Answer & Why  
> **(a)** $\log 6 = \log 2 + \log 3 = 0.778$ (products add, since $6 = 2 \times 3$).
>
> **(b)** $\log 16 = \log(2^4) = 4 \times 0.301 = 1.204$ (powers multiply).
>
> **(c)** $0.0012 = 1.2 \times 10^{-3}$. $\log 1.2 = \log 12 - \log 10 = (\log 4 + \log 3) - 1 = (0.602 + 0.477) - 1 = 0.079$. So $\log 0.0012 = 0.079 - 3 = -2.921$.
>
> **(d)** $\log 20 + \log 30 = \log(20 \times 30) = \log 600 = \log 6 + 2 = 2.778$. The claim is incorrect, because $\log 50 \approx 1.699$. Adding logs multiplies the numbers (giving 600), and it does not add them (which would give 50).

> [!question] Transfer  
> A quantity (a plain number, no units) has $\log x = -3.000$. A process cuts the number to one-eighth of its value. By how much does the log change, what is the new log, and what is the new number? (Use $\log 2 = 0.301$. A calculator is allowed only for the last step, $10^{\text{decimal}}$.)

> [!check]- Answer & Why  
> Dividing by 8 means multiplying by $2^{-3}$. By the power rule, the log changes by $-3 \times 0.301 = -0.903$. The new log is $-3.000 - 0.903 = -3.903$.
>
> To get the number, split $-3.903 = -4 + 0.097$. Then $x = 10^{-4} \times 10^{0.097} \approx 10^{-4} \times 1.25 = 1.25 \times 10^{-4}$. *Check:* the original number is $10^{-3}$, and $\tfrac{10^{-3}}{8} = 1.25 \times 10^{-4}$. ✓
>
> *Why this is the key skill:* you predicted the change from the multiplication factor alone, without ever needing the starting coefficient.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A number across many powers of ten | Write it as $a \times 10^n$ with $1 \le a < 10$ |
| "$\log$ of a product or quotient" | Split it: add or subtract the logs |
| "$\log$ of something raised to a power" | Bring the power down as a multiplier |
| Input multiplied by a factor $f$ | Log shifts by $\log f$ (×10 adds 1, ×2 adds 0.301, ÷10 subtracts 1) |
| Given a log, need the number | Split into whole number + positive decimal, then $10^{\text{whole}} \times 10^{\text{decimal}}$ |

**Invariants**

- $\log$ and $10^x$ undo each other, and $\ln$ and $e^x$ undo each other.
- $\log 1 = 0$; numbers below 1 have negative logs; the whole-number part locates the power of ten.
- Equal multiplication factors always give equal log shifts.

**Common error traps**

- Treating $\log(a+b)$ as $\log a + \log b$.
- Doubling the log when the number doubles (it adds $0.301$).
- Feeding a log a unit, zero, or a negative.
- Using the wrong log key (base 10 versus natural).
