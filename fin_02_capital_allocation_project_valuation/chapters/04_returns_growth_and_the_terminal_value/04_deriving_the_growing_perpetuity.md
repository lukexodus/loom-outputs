## Deriving the Growing Perpetuity

### Advance Organizer

A spreadsheet shows a business worth exactly $20,000.00 million, although next year it will produce only $100 million of cash. Almost all of that figure comes from one typed cell: "growth, forever." By the end of this unit you will be able to rebuild the formula behind that cell and say when not to believe it.

**Goal:** derive the following, step by step, and predict how it behaves:

$$
\text{Value today}=\frac{\text{next year's cash}}{r-g}
$$

| Term | Plain meaning |
| --- | --- |
| **Perpetuity** | A stream of yearly cash that never stops |
| **Level** perpetuity | The same amount every year |
| **Growing** perpetuity | Each year's amount is the previous one times $(1+g)$ |
| $C$ | The cash arriving **one year from now** |
| $r$ | Discount rate: the yearly return you give up elsewhere by putting money here (opportunity cost) |
| $g$ | Yearly growth rate of the cash, assumed to last forever |

**What you already have:**

- **Valuing a stream:** divide each year's cash by $(1+r)^t$, where $t$ is the year, then add the results.
- **Compounding:** growing at $g$ for several years means multiplying by $(1+g)$ again and again.
- **Rearranging:** do the same thing to both sides until the unknown stands alone.

**When this applies:** cash that can reasonably continue indefinitely and grow at a steady, modest rate.

> [!question] Entry Prediction  
> An analyst has next year's cash of $100 million and $r = 10\%$. She raises $g$ from 8% to 9%, just one percentage point.
>
> 1. Does the value rise by about 1%, about 10%, or about 100%?
> 2. What do you expect to happen if she types $g = 12\%$?

> [!check]- Answer & Why
>
> 1. **It rises 100%**, from $5,000 million to $10,000 million. Value depends on the **gap** $r-g$. The gap shrank from 2 points to 1 point, and dividing by half as much gives twice as much.
> 2. The formula prints $100/(0.10-0.12) = -5{,}000$. That is nonsense, because every cash flow is positive. The true sum grows without limit, so the formula does not apply.
>
> The tempting mistake is to think a small change in an input makes a small change in the output.

### Conceptual Why + Worked Example

#### Step A: Concrete. Can an endless stream have a finite value?

Take $100 every year, forever, with $r=10\%$.

| Year | Cash | Present value | Running total |
| --- | --- | --- | --- |
| 1 | 100 | 90.91 | 90.91 |
| 2 | 100 | 82.64 | 173.55 |
| 3 | 100 | 75.13 | 248.69 |
| 10 | 100 | 38.55 | 614.46 |
| 50 | 100 | 0.85 | 991.48 |

The payments never stop, but their **present values shrink** fast enough that the total closes in on 1,000. This makes sense: $1,000 left in an account earning 10\% pays $100 a year forever without being touched.

#### Step B: The multiply-and-subtract trick (level case)

You cannot add infinitely many rows by hand. Instead, notice that each present value is the one before it times the same number, $q = 1/1.10$.

$$
V = \frac{100}{1.1}+\frac{100}{1.1^2}+\frac{100}{1.1^3}+\cdots
$$

Multiply everything by $q$, which pushes every term one place along:

$$
qV = \qquad\;\; \frac{100}{1.1^2}+\frac{100}{1.1^3}+\cdots
$$

Subtract the second line from the first. The endless tails match and cancel:

$$
V-qV=\frac{100}{1.1}
$$

Since $1-q = 0.10/1.10$, solving gives $V = 100/0.10 = 1{,}000$. In general, a **level perpetuity is worth $C/r$**.

#### Step C: Abstract. Add growth

```mermaid
flowchart TD
    A["Write the stream as discounted terms"] --> B["Find the multiplier q between neighbouring terms"]
    B --> C["Multiply the whole line by q"]
    C --> D["Subtract: matching terms cancel"]
    D --> E{"Do the far terms shrink to nothing?"}
    E -->|"Yes, g is below r"| F["Value = next year's cash divided by r minus g"]
    E -->|"No, g is at or above r"| G["No finite value: stop"]
```

**1. Write the stream.** Why: the first payment is $C$, and each later one has grown once more.

$$
V=\frac{C}{1+r}+\frac{C(1+g)}{(1+r)^2}+\frac{C(1+g)^2}{(1+r)^3}+\cdots
$$

**2. Find the multiplier.** Why: moving one year along adds one growth step and one discounting step.

$$
q=\frac{1+g}{1+r}
$$

**3. Stop at $N$ years, multiply by $q$, and subtract.** Why stop first: it shows exactly what happens to the far end. Only the first term and one leftover survive.

$$
V_N-qV_N=\frac{C}{1+r}\left(1-q^N\right)
$$

**4. Simplify the left side.** Why: $1-q=\dfrac{r-g}{1+r}$, so the $(1+r)$ cancels from both sides.

$$
V_N=\frac{C}{r-g}\left(1-q^N\right)
$$

**5. Let $N$ run forever.** Why this is the critical step: if $g<r$, then $q<1$, so $q^N$ shrinks toward zero.

$$
\boxed{V=\frac{C}{r-g}\qquad\text{only when } g<r}
$$

If $g \ge r$, then $q \ge 1$. The terms never shrink and the sum has no limit. **The condition $g<r$ is part of the formula.**

#### Why the value balloons

Hold $C=100$ and $r=10\%$, and change only $g$.

| $g$ | Gap $r-g$ | Value |
| --- | --- | --- |
| 0% | 10% | 1,000 |
| 4% | 6% | 1,667 |
| 8% | 2% | 5,000 |
| 9% | 1% | 10,000 |
| 9.5% | 0.5% | 20,000 |
| 9.9% | 0.1% | 100,000 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 360" width="100%" role="img" aria-label="Value stays low at small growth rates, then shoots upward as growth approaches the 10 percent discount rate">  
<title>Value against long-run growth (svg_diagram)</title>  
<text x="70" y="22" font-size="14" fill="currentColor">Value vs. long-run growth, r = 10% (svg_diagram)</text>  
<line x1="70" y1="300" x2="580" y2="300" stroke="currentColor" />  
<line x1="70" y1="40" x2="70" y2="300" stroke="currentColor" />  
<line x1="550" y1="40" x2="550" y2="300" stroke="currentColor" stroke-dasharray="6 5" />  
<text x="558" y="60" font-size="12" fill="currentColor">g = r</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="70,287.5 166,284.4 262,279.2 358,268.8 406,258.3 454,237.5 478,216.7 502,175 514,133.3 526,50" />  
<circle cx="70" cy="287.5" r="4" fill="currentColor" />  
<circle cx="358" cy="268.8" r="4" fill="currentColor" />  
<circle cx="454" cy="237.5" r="4" fill="currentColor" />  
<circle cx="502" cy="175" r="4" fill="currentColor" />  
<circle cx="526" cy="50" r="4" fill="currentColor" />  
<text x="78" y="278" font-size="12" fill="currentColor">1,000</text>  
<text x="340" y="254" font-size="12" fill="currentColor">2,500</text>  
<text x="420" y="227" font-size="12" fill="currentColor">5,000</text>  
<text x="452" y="172" font-size="12" fill="currentColor">10,000</text>  
<text x="470" y="50" font-size="12" fill="currentColor">20,000</text>  
<text x="64" y="318" font-size="12" fill="currentColor">0%</text>  
<text x="160" y="318" font-size="12" fill="currentColor">2%</text>  
<text x="256" y="318" font-size="12" fill="currentColor">4%</text>  
<text x="352" y="318" font-size="12" fill="currentColor">6%</text>  
<text x="448" y="318" font-size="12" fill="currentColor">8%</text>  
<text x="540" y="318" font-size="12" fill="currentColor">10%</text>  
<text x="250" y="344" font-size="13" fill="currentColor">Growth rate assumed forever (g)</text>  
</svg>

**"A $g$ close to $r$ shows an excellent company." It does not.** $g$ is a number someone typed, not a measurement of quality. A value near the wall tells you two uncomfortable things:

- **The value sits very far away.** The share collected within $N$ years is $1-q^N$. At $g=9\%$, only about 37% of the 10,000 comes from the first 50 years. About 40% depends on cash arriving **after year 100**.
- **The number is fragile.** At $g=9.5\%$ the model says 20,000. A quarter point lower gives 13,333, and a quarter point higher gives 40,000. Printing "20,000.00" adds precision, not accuracy.

**"A firm can outgrow the economy forever." It cannot.** Suppose a firm is 1% of the size of the economy, grows at 9%, and the economy grows at 5%. Its share is multiplied by $1.09/1.05$ each year:

| Years from now | 0 | 50 | 100 | About 123 |
| --- | --- | --- | --- | --- |
| Firm's share of the economy | 1% | 6.5% | 42% | 100% |

After that, the part would be bigger than the whole. So a "forever" $g$ should sit **at or below the long-run growth of the economy**. Compare like with like: if the cash includes inflation, so must the growth rate and $r$.

#### Worked Example: the Northgate Water offer

*(Hypothetical case.)* Northgate has just produced $80 million of free cash flow (cash left after paying for the reinvestment it needs). The seller expects 3\% growth forever. Your $r$ is 9\%, long-run economy growth is assumed to be 5\%, and the asking price is $1,900 million.

| Step | Work ($ millions) | Why |
| --- | --- | --- |
| 1. Check fit | Long-lived service; 3% is below both 5% and 9% | The formula's conditions come first |
| 2. Roll cash forward | $80\times1.03=82.4$ | The top line is **next** year's cash |
| 3. Find the gap | $0.09-0.03=0.06$ | Growth offsets part of discounting |
| 4. Value | $82.4/0.06=1{,}373$ | Apply $C/(r-g)$ |
| 5. Value minus price | $1{,}373-1{,}900=-527$ | Negative NPV at this price |

**6. Reverse-solve the price.** What growth must you believe to pay 1,900?

$$
1900=\frac{80(1+g)}{0.09-g}\;\Rightarrow\;171-1900g=80+80g\;\Rightarrow\;g\approx4.6\%
$$

The seller says 3%, but the price needs about 4.6% forever, close to the whole economy's 5%. That is the **load-bearing assumption**. This calculation holds the cash at 80; faster growth would normally need more reinvestment, so check that too.

**7. Swing the input.** At $g=2\%$ the value is 1,166, and at $g=4\%$ it is 1,664. The same one-point move adds more (+291) than it removes (−208), because the curve bends upward.

**Sanity check:** a 9% return on 1,373 is 123.6. That equals 82.4 paid out in cash plus 41.2 of growth in value, which is 3% of 1,373.

**Decision:** reject at $1,900 million unless there is strong evidence for much higher cash or growth.

### Faded Example

*(Hypothetical.)* A firm just produced $48 million. Cash grows 5\% forever, $r=11\%$, and the asking price is $1,000 million.

> [!question] Fill in the blanks
>
> 1. Next year's cash: $C = $ ______
> 2. Multiplier between neighbouring present values: $q = $ ______
> 3. After multiplying by $q$ and subtracting: $V - qV = $ ______
> 4. Value: $V = $ ______
> 5. Value minus price: ______
> 6. Growth needed to justify the price: $g \approx $ ______

> [!check]- Answer & Why
>
> 1. $C = 48\times1.05 = 50.4$. The 48 is already in the past, so it is not part of the value.
> 2. $q = 1.05/1.11 \approx 0.946$. Each step adds one year of growth and one of discounting. It is below 1, so a finite value exists.
> 3. $V-qV = 50.4/1.11 \approx 45.41$. Only the first term survives.
> 4. $V = 45.41/(1-q) = 50.4/0.06 = 840$.
> 5. $840-1{,}000=-160$. The price is higher than the value.
> 6. Solve $1000(0.11-g)=48(1+g)$. This gives $62 = 1048g$, so $g\approx5.9\%$. The buyer must believe in 0.9 points more growth, forever, than the forecast.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $g \ge r$ | No finite value; output is undefined or negative | Reject the input |
| $g$ just below $r$ | Huge, fragile number | Show the value across several values of $g$ |
| $g$ above economy growth forever | The firm eventually exceeds the economy | Lower $g$ |
| Stream has an end date | Counts cash that will never arrive | Use $\frac{C}{r-g}(1-q^N)$ |
| Current year is a boom or slump | The starting error is carried forever | Use a typical year's cash |
| Cash ignores reinvestment | Growth is counted but not paid for | Use free cash flow |
| First payment arrives today | The formula starts one year out | Add today's payment separately |

A negative $g$ is allowed. A shrinking stream simply has a wider gap: with $C=100$, $r=10\%$ and $g=-2\%$, the value is $100/0.12 = 833$.

**Trap 1: a concession is not forever.** A concession is a contract to run an asset for a set period. Take $C=100$, $r=10\%$, $g=4\%$ and a 25-year term, with nothing received at the end.

- Perpetuity formula: 1,667
- 25-year value: $1{,}667\times(1-q^{25}) \approx 1{,}257$

Using the forever formula overstates the value by about a third.

**Trap 2: growth is not free.** Suppose next year's after-tax operating profit is 150, $g=4\%$, and new capital earns 12%. The reinvestment rate must be $4/12 = 1/3$, so free cash flow is $150\times(1-1/3)=100$. With $r=10\%$, the value is $100/0.06=1{,}667$. Putting 150 on top would give 2,500, counting money that has to be spent to get the growth.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: rebuild it  
> A business has just produced $60 million. Cash grows 4\% forever and $r=12\%$.
>
> 1. Without copying the formula from above, derive the value using multiply-and-subtract.
> 2. Recalculate with $g=10\%$. A colleague says, "The higher value shows this is a great company." Reply.

> [!check]- Answer & Why
>
> 1. $C=62.4$ and $q=1.04/1.12$. Then $V-qV = 62.4/1.12$, and $1-q=0.08/1.12$, so $V = 62.4/0.08 = 780$. The subtraction works because matching terms cancel, and $q<1$ makes the far leftover vanish.
> 2. $C=66$ and $V=66/0.02=3{,}300$, more than four times as much. Nothing about the company changed; only the assumption did. A 10% forever rate needs evidence, and it would outrun any economy growing more slowly than that. Much of the higher figure also depends on very distant cash.

> [!question] Problem 2: transfer to a bid  
> *(Hypothetical.)* A consortium plans to bid $6,000 million for a 20-year toll bridge concession. The bridge reverts to the government for nothing at the end. The pitch says: "Next year's cash is $90 million, growth is 7%, $r$ is 8%, so value is $90/0.01 = 9{,}000$. We gain 3,000."
>
> Diagnose the model, estimate the value, and give a verdict.

> [!check]- Answer & Why  
> **The main error: the model treats 20 years as forever.**
>
> $q=1.07/1.08$ and $q^{20}\approx0.830$, so
>
> $$
> V_{20}\approx 9{,}000\times(1-0.830)\approx 1{,}530
> $$
>
> Value minus price is about $1{,}530-6{,}000=-4{,}470$. **Reject.** The pitch overstates value nearly six times.
>
> **Further problems:**
>
> - The 1-point gap made the error enormous, because it pushed most of the "forever" value beyond year 20.
> - 7% growth for 20 years is possible but demanding. It rests on traffic demand, so compare it with a reference class of past toll projects.
> - A government rescue should not be assumed in order to close the gap.
>
> **Why it is easy to miss:** the arithmetic $90/0.01$ is correct. The wrong choice is the formula itself.

### Retention Anchors

**Decision triggers**

- You see "cash ÷ (rate − growth)": ask **forever? $g<r$? $g$ believable against the economy?**
- You see a contract end date: stop the stream there.
- You see a narrow gap between $r$ and $g$: show several values, not one.
- You see a price: reverse-solve for the $g$ it requires.

**Invariants**

- $V = C/(r-g)$, where $C$ is **next** year's cash.
- The derivation is: write the terms, multiply by $q$, subtract, then check that the far end vanishes.
- As the gap $r-g$ halves, the value doubles (for the same $C$).

**Common error traps**

| Trap | Correction |
| --- | --- |
| Using this year's cash on top | Multiply by $(1+g)$ first |
| Reading a high $g$ as high quality | It is an assumption that needs proof |
| Trusting many decimal places | Precision is not accuracy |
| Accepting a negative result | The formula has broken: $g>r$ |
| Using profit in place of cash | Subtract the reinvestment growth requires |
