## Compounding and Present Value

### Advance Organizer

**Where you are:** Chapter 0, The Money Toolkit, Unit 4 of 56.

**The problem this unit solves:** how much is a promise of future dollars worth *today*?

This question matters in real failures. Silicon Valley Bank, a US bank that failed in March 2023, held many promises of dollars to be paid years later. Interest rates rose sharply, and those promises became worth less. That was one part of the story, and this unit gives you the arithmetic behind that part.

**What you need first:**

- **Row rules** (ch00.it02). We need them first because money growing over time is one rule applied row after row.
- **Powers and the small-change shortcut** (ch00.it03): $(1+r)^n$ means $n$ copies of $(1+r)$ multiplied together, and when changes are small it is roughly $1+nr$.
- **Rearranging one equation.** We need it because valuing a promise is growth solved backwards.

**Your path:** grow money forward → compress the rows into a power → run it backwards → predict what moves today's value.

> [!question] Entry Prediction  
> You may take **$100 today** or a promise of **$150 in ten years**. The promise is certain to be kept, you do not need the money before then, and money you hold can grow by 5% each year.
>
> 1. Which do you take?
> 2. If money could grow by only 3% each year, would your choice change?
>
> Write down your choices and one reason before opening the answer.

> [!check]- Answer & Why  
> **At 5%, take $100 today.** It grows to $100 \times 1.05^{10} \approx \$162.89$, which beats $150.
>
> **At 3%, take the promise.** $100 grows to only $100 \times 1.03^{10} \approx \$134.39$, which is less than $150.
>
> The promise did not change. What you could do with money in the meantime changed, and that changed which choice was better.

### Concrete-to-Abstract Model

#### Step 1: Watch money grow

An **interest rate** is the percentage added to your money over a period. Here the period is one year. You start with $100 at 5% and leave everything in.

| Year | Start of year | Added (5% of start) | End of year |
| --- | --- | --- | --- |
| 1 | $100.00 | $5.00 | $105.00 |
| 2 | $105.00 | $5.25 | $110.25 |
| 3 | $110.25 | $5.51 | $115.76 |

The amount added gets bigger each year, because you earn on your original $100 **and** on what was added earlier. This is **compound growth**.

The row rule is:

$$
\text{end} = \text{start} \times (1+r)
$$

Here $r$ is the rate written as a decimal, so 5% is $0.05$. Each year's end becomes the next year's start.

#### Step 2: Compress the rows

Call today's amount $P$ and apply the rule repeatedly:

- After 1 year: $P(1+r)$
- After 2 years: $P(1+r)(1+r) = P(1+r)^2$
- After 3 years: $P(1+r)^3$

After $n$ years, the **future amount** $F$ is:

$$
F = P(1+r)^n
$$

**Shortcut check:** for 3 years at 5%, $1+nr = 1.15$, close to the exact $1.157625$. For 10 years, the shortcut gives $1.50$ but the exact value is about $1.63$. The shortcut gets worse as the growth piles up.

> [!question] Checkpoint 1  
> $200 grows at 10\% per year for 2 years. What is the result, and why is it not $240?

> [!check]- Answer & Why  
> $200 \times 1.10^2 = \$242$.
>
> Adding $20 twice gives $240, but that ignores the second year's growth on the first $20. That extra is $10\% \times 20 = \$2$.

#### Step 3: Run it backwards

Now someone promises you **$100 in ten years**. What amount today would grow into exactly that at 5%?

You know $F$, $r$ and $n$, so rearrange to find $P$:

$$
P = \frac{F}{(1+r)^n} = \frac{100}{1.05^{10}} \approx \$61.39
$$

This $P$ is the **present value**: the amount today that matches a future amount at a chosen rate. Working backwards like this is called **discounting**.

The multiplier that does the job is the **discount factor**:

$$
\text{discount factor} = \frac{1}{(1+r)^n} \qquad \text{present value} = F \times \text{discount factor}
$$

At 5% for ten years the factor is about $0.6139$. In words, each dollar due then is worth about 61 cents now.

```mermaid
flowchart LR
    P["Today: present value P"] -->|"grow: multiply by (1+r), n times"| F["Year n: future amount F"]
    F -->|"discount: divide by (1+r), n times"| P
```

**The invariant** (what stays true in both directions): at a given rate, $P$ today and $F$ in year $n$ are linked by $P(1+r)^n = F$.

Our working assumptions are one growth step per year, the same rate every year, a promise that is certain to be paid, and no fees or taxes.

> [!question] Checkpoint 2  
> At 10%, what is the discount factor for 2 years? What is $242 due in 2 years worth today?

> [!check]- Answer & Why  
> The factor is $1/1.10^2 = 1/1.21 \approx 0.8264$.
>
> The present value is $242/1.21 = \$200$. This undoes Checkpoint 1 exactly, because discounting is growth in reverse.

#### Step 4: See what moves today's value

Each entry below is a discount factor.

| Rate | 1 year | 5 years | 10 years | 30 years |
| --- | --- | --- | --- | --- |
| 3% | 0.9709 | 0.8626 | 0.7441 | 0.4120 |
| 5% | 0.9524 | 0.7835 | 0.6139 | 0.2314 |
| 7% | 0.9346 | 0.7130 | 0.5083 | 0.1314 |

Read **across** a row: a later date gives a smaller value today. Read **down** a column: a higher rate gives a smaller value today.

```mermaid
flowchart LR
    R["Higher rate r"] --> M["Larger growth multiplier (1+r)^n"]
    N["Later date: larger n, with r above zero"] --> M
    M --> D["Smaller discount factor"]
    D --> V["Same promise is worth less today"]
```

The reason is the same in both cases. When each dollar today can grow into more by the payment date, you need fewer of today's dollars to match the promise.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the rate rises

**Situation:** you are promised $2,000 in 3 years. The rate moves from 4% to 6%, a rise of 2 percentage points, or 200 basis points.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Old multiplier | $1.04^3 = 1.124864$ | Find how much $1 would grow at the old rate. |
| 2. Old present value | $2000 / 1.124864 \approx \$1{,}777.99$ | Divide to travel back to today. |
| 3. New multiplier | $1.06^3 = 1.191016$ | Only the rate has changed. |
| 4. New present value | $2000 / 1.191016 \approx \$1{,}679.24$ | Value the same promise again. |
| 5. Dollar change | $1679.24 - 1777.99 = -\$98.75$ | New minus old gives the direction. |
| 6. Percentage change | $-98.75 / 1777.99 \approx -5.55\%$ | Compare the change with the starting value. |

The rate rose by 2 **percentage points**, but the value fell by about 5.55 **percent**. These measure different things.

#### Faded practice: you finish it

> [!question] Complete the steps  
> You are promised $5,000 in 4 years. The rate moves from 5% to 8%.
>
> - **Given:** $1.05^4 = 1.21550625$, so the old present value is about $4,113.51.
> - **Your turn:** find the new multiplier, the new present value and the percentage change.

> [!check]- Answer & Why
>
> - New multiplier: $1.08^4 = 1.36048896$
> - New present value: $5000 / 1.36048896 \approx \$3{,}675.15$
> - Percentage change: $(3675.15 - 4113.51)/4113.51 \approx -10.66\%$
>
> The higher rate lets a smaller amount today grow to $5,000, so the present value falls. If your value rose, check whether you multiplied when you should have divided.

#### Misconception repair: "A dollar in ten years is worth a dollar today"

**Why it is tempting:** both are labelled "one dollar."

**Test it at 5%:** $100 today grows to about $162.89 in ten years. To end up with $100, you only need about $61.39 now. So paying $100 today for a promise of $100 in ten years leaves you about $62.89 behind where you could have been.

**Repair:** a dollar amount needs a **date**. Before comparing amounts with different dates, move them to the same date.

**Where the two are equal:** at a rate of exactly zero, the discount factor is 1. If the rate is below zero, the factor is above 1.

**A related trap:** "If the promise is certain, its value cannot fall." Every promise in this unit is certain to be paid, yet its value today still fell when the rate rose. Certainty of payment and stability of today's value are different things.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Without using a formula, explain to a friend why a higher rate lowers today's value of a fixed future payment.

> [!check]- Answer & Why  
> A good answer has this chain: a higher rate means money held today grows faster → less money is needed today to reach the same future amount → so the promise is worth less today.
>
> "Because the bottom of the fraction gets bigger" is correct arithmetic, but it does not yet explain the cause.

> [!question] B. New case: two promises  
> Promise X pays $1,000 in 2 years. Promise Y pays $1,000 in 20 years. The rate rises from 4% to 5%.
>
> Predict which loses the larger percentage of its value, then calculate. Use $1.04^{20} \approx 2.1911$ and $1.05^{20} \approx 2.6533$.

> [!check]- Answer & Why
>
| Promise | Value at 4% | Value at 5% | Percentage change |
| --- | --- | --- | --- |
| X (2 years) | $924.56 | $907.03 | about −1.90% |
| Y (20 years) | $456.39 | $376.89 | about −17.42% |
>
> **Y falls much more.** The rate change enters the multiplier once for every year of waiting: 2 times for X and 20 times for Y.

> [!question] C. Transfer: two payments  
> You are promised $300 in 1 year **and** another $300 in 2 years. At 10%, what is the whole promise worth today?

> [!check]- Answer & Why  
> $300/1.10 \approx \$272.73$ and $300/1.10^2 \approx \$247.93$, for a total of about **$520.66**.
>
> Each payment has its own date, so each needs its own discount factor. You can add them only after both are expressed in today's dollars.

**Ready to move on?** You should be able to build $F = P(1+r)^n$ from the row rule, reverse it, and explain both "higher rate" and "later date." If one is shaky, redo the step it comes from: Step 2, Step 3 or Step 4.

### Retention Anchors

**Core primitives**

- **Compound growth:** $F = P(1+r)^n$
- **Present value:** $P = F/(1+r)^n$
- **Discount factor:** $1/(1+r)^n$, today's value of $1 due in $n$ years

**Causal edges**

- Higher rate → smaller discount factor → lower present value
- Later date → lower present value, when the rate is above zero
- Longer wait → larger percentage fall from the rate rises shown here

**Boundary conditions**

- The formula as written assumes one growth step per year and the same rate each year.
- The rate and $n$ must use the same time unit.
- $1+nr$ is only an approximation, useful when the growth involved is small.
- These calculations do not account for the chance that a promise is broken.

**Next:** Unit 5, *Debt Contracts: Who Owes Whom, and When*, looks at the promises themselves. You now have the tool for valuing their dated payments.
