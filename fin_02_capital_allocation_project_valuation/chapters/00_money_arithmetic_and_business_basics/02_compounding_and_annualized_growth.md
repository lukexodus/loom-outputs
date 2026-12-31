## Compounding and Annualized Growth

### Advance Organizer

**Goal.** You will predict where a quantity lands after several years of growth. You will also work backwards from a start and end figure to the yearly rate they imply.

**Refresher (ch00.it01).** A percent change is a multiplier: +10% means × 1.10, and −40% means × 0.60.

**When this applies.** Use it when a quantity changes by repeated *multiplication* over equal stretches of time. Each stretch is called a **period**, usually a year or a month.

**Why it matters.** A **business case** is the written argument for spending money on a project or buying a company. It often rests on a line such as "traffic grows 10% a year" or "sales will reach 200 by 2031". If you misread that line, every number built on it is wrong too.

> [!question] Entry Prediction  
> A private company wants a government contract to run a toll road. The road carries 20,000 vehicles a day. The business case assumes traffic grows 10% a year for 10 years.
>
> Will daily traffic after year 10 be **exactly** 40,000, **less** than 40,000, or **more** than 40,000? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **More: about 51,875 vehicles a day.** That is a total rise of about 159%, not 100%.
>
> "10 years × 10% = 100%" assumes every year adds 10% of the *original* 20,000, which is 2,000 vehicles. In fact each year adds 10% of the traffic *already reached*, so the yearly additions keep getting bigger.

### Conceptual Why + Worked Example

#### Concrete: watch the base move

| Year | Calculation | Vehicles per day | Added that year |
| --- | --- | --- | --- |
| 0 (today) | start | 20,000 | none |
| 1 | 20,000 × 1.10 | 22,000 | 2,000 |
| 2 | 22,000 × 1.10 | 24,200 | 2,200 |
| 3 | 24,200 × 1.10 | 26,620 | 2,420 |

The percentage stays the same, but the amount it is taken from grows. This is **compound growth**: each period's change builds on the result of all earlier periods.

#### Representational: two directions

```mermaid
flowchart TB
  subgraph F["Forward: where does it land?"]
    direction LR
    S["Start 20,000"] -->|"× 1.10"| Y1["Year 1: 22,000"]
    Y1 -->|"× 1.10"| Y2["Year 2: 24,200"]
    Y2 -->|"× 1.10"| Y3["Year 3: 26,620"]
  end
  subgraph B["Backward: what yearly rate is implied?"]
    direction LR
    M["End ÷ Start = total multiplier M"] -->|"take the n-th root"| R["Yearly multiplier"]
    R -->|"subtract 1"| G["Yearly rate"]
  end
  F ~~~ B
```

#### Abstract: repeated multiplication is a power

Writing 1.10 × 1.10 × 1.10 gets long, so we write $1.10^3$. This is a **power**, and the small raised 3 (the **exponent**) counts how many copies are multiplied together. Here $1.10^3 = 1.331$, and $20{,}000 \times 1.331 = 26{,}620$, matching the table.

In general, with yearly rate $g$ (as a decimal) over $n$ periods:

$$
\text{End} = \text{Start} \times (1+g)^n
$$

On a calculator, use the key marked $x^y$ or `^`.

#### Worked Example A: forward

A seller says a company's yearly sales of $80 million in 2026 will grow 15% a year until 2031. What are 2031 sales?

| Step | Work | Why |
| --- | --- | --- |
| 1. Count periods | 2031 − 2026 = **5** | Count the *jumps* between years, not the six year-labels. |
| 2. Find the yearly multiplier | 1 + 0.15 = **1.15** | A rate has to become a multiplier before it can be repeated. |
| 3. Raise to a power | $1.15^5 \approx 2.0114$ | Five jumps means five multiplications. |
| 4. Apply to the start | 80 × 2.0114 ≈ **160.9** | The total multiplier acts on the starting amount. |

Sales are forecast at about **$160.9 million**, more than double. Adding 15\% five times (+75\%) would wrongly give $140 million.

#### Worked Example B: backward

A second pitch says sales will go from $80 million in 2026 to $200 million in 2031. The seller calls this "150% growth over 5 years, so 30% a year".

We want one yearly multiplier that, used five times, turns 80 into 200. That number is the **5th root** of the total multiplier, written $M^{1/5}$. A root undoes a power.

| Step | Work | Why |
| --- | --- | --- |
| 1. Total multiplier | 200 ÷ 80 = **2.5** | This is everything that happens across all five years. |
| 2. Take the 5th root | $2.5^{1/5} \approx 1.2011$ | This splits the growth into five equal *multiplications*. |
| 3. Subtract 1 | 1.2011 − 1 = **0.2011** | This turns the multiplier back into a rate. |
| 4. Check forward | $80 \times 1.2011^5 \approx 200$ | A correct rate must rebuild the endpoint. |

The **annualized growth rate** is about **20.1% a year**. It is the single constant yearly rate that connects the start to the end. It is also often called the *compound annual growth rate* (CAGR).

The seller's 30% is badly wrong: $80 \times 1.30^5 \approx 297$, not 200.

> [!question] Calculator check  
> You type `2.5^1/5` without brackets. What do you get, and why is it wrong?

> [!check]- Answer & Why  
> You get **0.5**. The calculator computes $2.5^1$ first and then divides by 5. As a yearly multiplier, 0.5 would mean sales halve every year. Type `2.5^(1/5)`.

#### Diagnose the pitch

Suppose the same company's sales were $66 million in 2022 and $80 million in 2026. That is 4 periods:

$$
(80 \div 66)^{1/4} - 1 \approx 4.9\%
$$

The past shows about 4.9% a year, while the forecast needs 20.1% a year. This does not prove the forecast false. It does tell you what to ask: **what will be so different from the last four years?**

#### Why averaging yearly percentages fails

A quantity starts at 100, rises 50%, then falls 50%.

| Year | Multiplier | Value |
| --- | --- | --- |
| 0 | none | 100 |
| 1 | × 1.50 | 150 |
| 2 | × 0.50 | 75 |

The simple average is (+50% − 50%) ÷ 2 = **0%**, which suggests nothing changed. Yet a quarter of the value is gone.

The annualized rate is $0.75^{1/2} - 1 \approx -13.4\%$ a year. The two percentages had *different bases*: the 50% fall was taken from 150, so it removed 75, while the rise had added only 50.

### Faded Example

A toll operator forecasts 16,000 vehicles a day at the end of 2027 and 25,000 at the end of 2033. Its summary says: "That is 56.25% growth, about 9.4% a year."

> [!question] Fill in the missing steps
>
> 1. Number of periods: $n = $ ______
> 2. Total multiplier: 25,000 ÷ 16,000 = **1.5625**
> 3. Yearly multiplier: $1.5625^{(\;\_\_\_\;)} \approx$ ______
> 4. Annualized rate: ______
> 5. If that rate continued for 4 more years, to the end of 2037, traffic would be: ______

> [!check]- Answer & Why
>
> 1. $n = 2033 - 2027 = 6$. There are six jumps, although seven year-ends are involved.
> 2. 1.5625 was given.
> 3. $1.5625^{(1/6)} \approx 1.0772$. Six equal multiplications must together produce 1.5625.
> 4. About **7.7% a year**, not 9.4%. Dividing 56.25% by 6 ignores that later years grow from a larger base.
> 5. $25{,}000 \times 1.077217^4 \approx$ **33,700**. The new starting point is 25,000, and there are 4 new periods. Using the rounded 1.077 gives about 33,640, so keep the extra decimals until the final answer.

### Boundary Conditions & Failure Modes

**1. The annualized rate hides the path.** It uses only the start and end.

| Path | Year 0 | Year 1 | Year 2 | Annualized |
| --- | --- | --- | --- | --- |
| Steady | 100 | 110 | 121 | 10% |
| Swinging | 100 | 150 | 121 | 10% |

The second path includes a fall of about 19% in year 2. A toll operator still has bills to pay in a bad year, so ask to see every year.

**2. The chosen start year can change the story.** Suppose sales were 100 (2022), 70 (2023), 85 (2024), 100 (2025) and 110 (2026). Measured from 2023, growth is about **16.3%** a year. Measured from 2022, it is about **2.4%**. A pitch that starts at a low point makes recovery look like lasting growth.

**3. Period and rate must match.** Growth of 2% a *month* for a year is $1.02^{12} - 1 \approx 26.8\%$, not 24%.

**4. Constant growth cannot run forever.** At 10% a year for 30 years, the 20,000-vehicle road would carry about 349,000 vehicles a day. Check any long forecast against physical limits, such as how many vehicles the lanes can hold.

**5. Added pieces are not growth of the original.** If sales rise from 100 to 150 because 30 came from buying another business, the original business reached only 120. Separate the two before annualizing.

**6. Zero or negative figures break the method.** You cannot divide by a starting value of 0. A move from a bank balance of −20 to +50 has no meaningful growth rate, so report the change in amount.

**7. More decimals do not mean more accuracy.** "20.1124% a year" is only a restatement of the two figures you put in. If the end figure of 200 is a guess, the rate is a guess too.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A rail link has 5,000 riders a day at the end of 2026.
>
> (a) If riders grow 8% a year, how many are there at the end of 2032?
>
> (b) The operator's pitch instead claims 9,000 riders by the end of 2032. What annualized rate does that require?

> [!check]- Answer & Why  
> There are $2032 - 2026 = 6$ periods.
>
> **(a)** $5{,}000 \times 1.08^6 \approx$ **7,934 riders**. The yearly multiplier 1.08 is applied six times. Adding 8% six times would give only 7,400.
>
> **(b)** $(9{,}000 \div 5{,}000)^{1/6} - 1 = 1.8^{1/6} - 1 \approx$ **10.3% a year**. The shortcut 80% ÷ 6 ≈ 13.3% overstates it. The claim needs growth about 2.3 percentage points faster than the 8% case, every year.

> [!question] Transfer: the company for sale  
> A seller reports sales changes of +60%, −40% and +10% over the last three years and calls this "10% average growth". Sales are now $50 million. The seller's forecast continues at 10% a year for 5 years.
>
> What was the real annualized rate? How different is the 5-year forecast if you use it instead? What would you ask next?

> [!check]- Answer & Why  
> **Real history:** $1.60 \times 0.60 \times 1.10 = 1.056$, so sales rose only 5.6% in total. The annualized rate is $1.056^{1/3} - 1 \approx$ **1.8% a year**. The 10% figure is a simple average, which ignores that each change had a different base.
>
> **Forecasts:**
>
> - At 10%: $50 \times 1.10^5 \approx$ **$80.5 million**
> - At about 1.83%: $50 \times 1.0183^5 \approx$ **$54.8 million**
>
> The gap is about **$26 million** of yearly sales. A buyer who pays a price based on the higher figure may be paying for growth that never arrives.
>
> **Ask:** What caused the swings? Did any of the growth come from buying other businesses? Would a different start year change the rate? What specific change justifies more than 1.8%? The historical rate is a reality check, not a guaranteed forecast.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Grows r% a year for n years" | Compute Start × $(1+r)^n$ |
| "From A to B in n years" | Compute $(B/A)^{1/n} - 1$ |
| "Average growth of..." | Ask for the yearly values and rebuild the total multiplier |
| Total growth divided by years | Recalculate using a root |

**Invariants**

- Percent changes over successive periods **multiply**.
- $n$ is the number of jumps: end year minus start year.
- Your annualized rate, compounded forward, must land on the end figure.

**Error traps**

- Ten years at 10% is about **+159%**, not +100%.
- The simple average of yearly percentages is **not** the compound rate.
- Put brackets around the exponent: `^(1/n)`.
- A precise rate from a weak forecast is still weak.
