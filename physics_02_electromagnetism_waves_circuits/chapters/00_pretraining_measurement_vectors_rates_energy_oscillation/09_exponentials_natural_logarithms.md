## Exponentials & Natural Logarithms

### Advance Organizer

**Where you are:** This is the last stop of the "rates" arc in pre-training. You can already take a derivative (the slope of a graph at one point) and use the power rule, the sine and cosine rules, and the chain rule for a scaled input. A one-line refresher: the **power rule** says $\frac{d}{dt}t^n = n\,t^{n-1}$, where the variable sits in the *base* and the exponent is a fixed whole number.

**The problem this unit solves:** Many quantities in this course change at a rate proportional to their own size, so a bigger amount means a faster change. Before we can analyze those situations you need two tools:

1. A function whose rate of change equals itself, called $e^x$.
2. A way to undo it and ask "*when* does the value reach 500?", called the **natural logarithm** $\ln$.

**Default convention used here:** "A rate of 5% per year" means $k = 0.05$ per year in the formula below, with growth happening continuously, not in yearly jumps.

> [!question] Entry Prediction  
> You put $1 in an account that pays **100% interest per year**.
>
> - Paid once at year-end: you get $1 + $1 = **$2**.
> - Paid twice, 50% at mid-year and 50% at year-end, where the mid-year interest also earns interest: how much do you have? (Work it out.)
> - Now imagine paying out tiny slivers of interest 365 times, then every second, then "constantly." Does the year-end balance grow without limit, or does it settle near some number? Commit to a guess.

> [!check]- Answer & Why  
> Two payments: $1 → $1.50 → $1.50 × 1.5 = **$2.25**. More frequent payments help, because interest starts earning interest sooner. But each sliver gets smaller as you slice more finely, so the gain shrinks too. The balance does **not** blow up; it settles at about **$2.718…**, a number called $e$. If you guessed "unbounded," the missing idea is that slicing more finely also makes each slice smaller.

### Concrete-to-Abstract Model

**Concrete: compounding more and more often.** Split the year into $n$ equal payments, each worth $\frac{100\%}{n}$ interest. After all $n$ payments, $1 becomes $\left(1+\frac{1}{n}\right)^n$. Run this to see it yourself:

```python
for n in [1, 2, 4, 12, 365, 1_000_000]:
    print(n, (1 + 1/n) ** n)
```

| Payments per year $n$ | Year-end balance |
| --- | --- |
| 1 | 2.0000 |
| 2 | 2.2500 |
| 4 | 2.4414 |
| 12 | 2.6130 |
| 365 | 2.7146 |
| 1,000,000 | 2.71828 |

The limit as $n$ grows without bound is $e \approx 2.71828$. We then write the balance after $t$ years at 100% continuous growth as $e^t$.

**Representational: what "equal to its own rate" means.** At any instant the account earns interest at a rate equal to the *current balance* (100% per year means "each year's worth of interest equals the balance"). So when the balance is 2, it grows at 2 dollars per year, and when it is 5, at 5 dollars per year. Height and slope are the same number:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-labelledby="t1 d1" width="360" height="240">  
 <title id="t1">(svg_diagram) Graph of y = e^x with tangent at x = 1</title>  
 <desc id="d1">At x = 1 the curve's height is about 2.72 and the tangent line's slope is also about 2.72.</desc>  
 <line x1="40" y1="210" x2="330" y2="210" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="210" x2="40" y2="15" stroke="currentColor" stroke-width="1.5" />  
 <polyline fill="none" stroke="currentColor" stroke-width="2.5" points="40,188 75,181.8 110,173.7 145,163.4 180,150.2 215,133.2 250,111.4 285,83.4 320,47.4" />  
 <line x1="110" y1="180.1" x2="250" y2="120.3" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
 <circle cx="180" cy="150.2" r="4" fill="currentColor" />  
 <line x1="180" y1="150.2" x2="180" y2="210" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" />  
 <text x="186" y="142" font-size="12" fill="currentColor">at x = 1: height 2.72, slope 2.72</text>  
 <text x="44" y="182" font-size="11" fill="currentColor">1</text>  
 <text x="176" y="224" font-size="11" fill="currentColor">1</text>  
 <text x="316" y="224" font-size="11" fill="currentColor">2</text>  
 <text x="332" y="214" font-size="11" fill="currentColor">x</text>  
 <text x="46" y="22" font-size="11" fill="currentColor">y = e^x</text>  
</svg>

**Abstract: the invariant.** If $B(t)=e^{kt}$, the constant $k$ is the growth rate per unit time ($k$ has units of 1/time, so $kt$ has no units). Since $kt$ is a scaled input, the chain rule gives

$$
\frac{d}{dt}e^{kt} = k\,e^{kt} = k\cdot B(t).
$$

The rate is always $k$ times the current value. This also means equal ratios in equal times: $e^{k(t+T)} = e^{kt}\cdot e^{kT}$, so every interval of length $T$ multiplies the value by the same factor $e^{kT}$.

```mermaid
graph LR
A["Rate = k x current value"] --> B["Bigger value gives bigger rate"]
B --> C["Value grows by same ratio in equal times"]
C --> D["B(t) = A e^(kt)"]
D --> E["Want the time to reach y? Apply ln"]
E --> F["t = ln(y/A) / k"]
```

**The natural logarithm is the undo button.** $\ln y$ is defined as the exponent $x$ that makes $e^x = y$. So $\ln(e^x)=x$ and $e^{\ln y}=y$. Because exponents add when you multiply ($e^3\cdot e^2=(eee)(ee)=e^5$), logs turn products into sums:

$$
\ln(ab)=\ln a+\ln b,\qquad \ln(a^n)=n\ln a,\qquad \ln 1 = 0.
$$

**Solving for time.** Starting from $y = A\,e^{kt}$, divide by $A$, take $\ln$ of both sides, then divide by $k$:

$$
t=\frac{1}{k}\ln\!\left(\frac{y}{A}\right).
$$

**Boundary conditions:**

- $e^{x}$ is always positive, so $\ln$ only accepts **positive** inputs. $\ln(0)$ and $\ln(-3)$ do not exist.
- $\ln$ only accepts **dimensionless** inputs. $\ln(5\text{ m})$ is meaningless, but $\ln\!\left(\frac{5\text{ m}}{1\text{ m}}\right)$ is fine. This is why $kt$ and $y/A$ must be unitless.
- The model $\frac{d}{dt}B = kB$ describes growth or shrinkage at a rate *proportional to the current value*. If the rate depends on something else, $e^{kt}$ is the wrong shape.

### Worked → Faded Practice + Misconception Repair

**Worked example.** A balance starts at $A=\$200$ and grows continuously at $k=0.05$ per year. When does it reach $500?

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the model | $500 = 200\,e^{0.05\,t}$ | Equal-ratio growth means $y = A e^{kt}$. |
| 2. Isolate the exponential | $\dfrac{500}{200}=2.5=e^{0.05\,t}$ | Divide both sides by 200 so $e^{(\dots)}$ stands alone. |
| 3. Take $\ln$ of both sides | $\ln 2.5 = 0.05\,t$ | $\ln(e^x)=x$ brings the exponent down to ground level. |
| 4. Solve | $t=\dfrac{0.9163}{0.05}\approx 18.3$ years | Divide by $k$. |
| 5. Check | $e^{0.05\times18.33}=e^{0.9163}\approx 2.5$ ✓ | Substitute back and confirm the ratio. |

At that moment the balance is growing at $kB = 0.05\times 500 = \$25$ per year.

> [!question] Faded Step  
> A culture has $Q(t)=50\,e^{0.3\,t}$ cells, with $t$ in hours.
>
> 1. *(Given)* Its growth rate is $\frac{dQ}{dt}=0.3\times 50\,e^{0.3t}$.
> 2. **You do:** At what time $t$ does $Q$ reach 400, and how fast is it growing at that moment? (Units included.)

> [!check]- Answer & Why  
> Set $400=50e^{0.3t}$, so $8=e^{0.3t}$. Then $0.3t=\ln 8=2.079$, so $t=\dfrac{2.079}{0.3}\approx 6.93$ hours. The rate equals $k\cdot Q = 0.3\times 400 = 120$ cells per hour. You never need to re-differentiate: "rate = $k$ × current value" already gives it. A quick sanity check is that 8 = 2³, and $\ln 8 = 3\ln 2$.

**Misconception 1: "The power rule works on $e^{kt}$."**

The power rule is for *variable base, fixed exponent*, like $t^3$. In $e^{kt}$ the variable is in the **exponent**, so the rule does not apply. A tempting but wrong application gives $kt\,e^{kt-1}$. Test it at $t=0$ with $k=1$:

| Method | Slope at $t=0$ |
| --- | --- |
| Wrong power-rule result $t\,e^{t-1}$ | $0$ |
| Correct, $\frac{d}{dt}e^t = e^t$ | $1$ |

The graph of $e^t$ at $t=0$ is clearly rising (height 1, and slope equal to height), so the wrong rule is refuted by the picture too.

**Misconception 2: "$\ln(a+b)=\ln a+\ln b$."**

Logs turn *products* into sums, not sums into sums. Test: $\ln(1+1)=\ln 2\approx0.693$, but $\ln 1+\ln 1=0+0=0$. The correct rule is $\ln(ab)=\ln a+\ln b$, which holds because exponents add when you *multiply* powers of $e$.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words:  
> (a) Why does $\frac{d}{dt}e^{kt}$ equal $k\,e^{kt}$, with the $e^{kt}$ staying the same? Use the idea that the rate is proportional to the current value.  
> (b) Why can't you take $\ln$ of $-3$ or of "7 seconds"?

> [!check]- Answer & Why  
> (a) $e^{kt}$ is defined by "rate of change proportional to current value." Scaling the time input by $k$ makes the rate $k$ times the value, which is exactly what the chain rule for a scaled input yields. The shape $e^{kt}$ survives differentiating because the rate is always a fixed multiple of the value itself.  
> (b) $\ln y$ asks for the exponent $x$ with $e^x=y$. Since $e^x>0$ for every $x$, no exponent produces $-3$, so the question has no answer. A quantity with units such as "7 seconds" has no meaning as an exponent, so only a ratio like $\frac{7\text{ s}}{1\text{ s}}$ (a pure number) can go inside $\ln$.

> [!question] Exit Check 2: Novel application  
> A sample of unstable atoms shrinks by the same ratio in equal times: it halves every 6 hours. Model it as $N(t)=N_0\,e^{-kt}$.  
> (a) Find $k$ using the half-life. (Hint: set $N = \tfrac12 N_0$ at $t=6$ h.)  
> (b) How long until only 10% remains?  
> (c) At the moment 10% remains, is $N$ changing faster or slower, in absolute terms, than at the start? Explain using "rate = −$k$ × current value."

> [!check]- Answer & Why  
> (a) $\tfrac12=e^{-6k}$, so $-6k=\ln\tfrac12=-\ln 2$, giving $k=\dfrac{\ln 2}{6}\approx0.1155$ per hour.  
> (b) $0.1=e^{-kt}$, so $-kt=\ln 0.1=-\ln 10$, so $t=\dfrac{\ln 10}{k}=\dfrac{2.3026}{0.1155}\approx19.9$ hours. A sanity check: 10% is a bit more than three halvings ($\tfrac18=12.5\%$ at 18 h, then a little further), so about 20 h is right.  
> (c) The rate is $\frac{dN}{dt}=-kN$, so its size is proportional to the current amount. At 10% remaining the rate is only a tenth of the starting rate, so the sample changes **more slowly**. A negative $k$ just flips the sign: the same equal-ratio rule produces shrinkage instead of growth.

### Retention Anchors

**Core primitives**

- $e\approx 2.718$ is the limit of $\left(1+\frac1n\right)^n$: a balance compounded ever more often.
- $e^{kt}$ is the function whose rate equals $k$ times its own value: $\frac{d}{dt}e^{kt}=k\,e^{kt}$.
- $\ln y$ is the exponent that makes $e^x=y$. It undoes $e^x$: $\ln(e^x)=x$.
- Key log rules: $\ln(ab)=\ln a+\ln b$, $\ln(a^n)=n\ln a$, $\ln 1=0$.

**Causal edges**

- Rate proportional to value → bigger value, bigger rate → equal-ratio change in equal times → $y=Ae^{kt}$.
- To find *when* a value is reached: divide by $A$, take $\ln$, divide by $k$: $t=\frac1k\ln\frac yA$.
- Spiral link (ch00.it07): $e^{kt}$ is a chain rule case, with $kt$ as the scaled input, not a power rule case.

**Boundary conditions**

- $\ln$ needs a positive, dimensionless input; $kt$ and $y/A$ must be unitless.
- $\ln(a+b)\neq\ln a+\ln b$. The power rule fails when the variable is in the exponent.
- The model fits only when the rate is proportional to the current value. If the proportionality is off, the shape $e^{kt}$ is the wrong one.

**Next up (ch00.it10):** Undoing Rates: The Antiderivatives You Need in Pre-training.
