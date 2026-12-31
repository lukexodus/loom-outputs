## Payback and What It Cannot See

### Advance Organizer

A capex (long-lived asset spending) business case reaches your desk:

> "Approve **Project Quick**. It pays back in 1.8 years. Project Slow takes 2.8 years. Quick is faster, so it is safer and better."

Both cost the same. The arithmetic behind "1.8" and "2.8" is correct, yet the conclusion is badly wrong.

**Goal.** You will compute how long a project takes to return its money, with and without discounting. You will also build and recognise cases where the faster project creates less value.

**Two refreshers**

- **From Operating Profit to Free Cash Flow:** free cash flow is after-tax operating profit, plus depreciation, minus capital spending, minus any increase in working capital.
- **Valuing a Stream of Cash:** discount each year's cash flow to today and add them all. With the initial cost included, the total is net present value (NPV).

**When this procedure applies.** Use it when you have a year-by-year cash-flow forecast and someone asks, "How soon do we get our money back?" It does not answer, "How much value do we create?"

> [!question] Entry Prediction  
> Both projects need a 1,000 outlay today. The required return is 10%. Amounts are in $ millions.
>
| Year | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Quick | -1,000 | 600 | 500 | 100 | 100 | 0 |
| Slow | -1,000 | 200 | 400 | 500 | 600 | 600 |
>
> Which project creates more value? Which parts of this table does "Quick pays back first" fail to use?

> [!check]- Answer & Why  
> **Slow creates far more value:** its NPV is about 670, against about 102 for Quick.
>
> Payback asks only when the running total first reaches zero. It never looks at what happens afterwards, including Slow's large inflows in years 4 and 5. In its simple form it also treats a dollar in year 2 as equal to a dollar today.

### Conceptual Why + Worked Example

**Payback period** is the time until a project's cumulative (running total) cash flow climbs from negative back to zero.

Think of lending a friend 1,000 and crossing off each repayment. Payback is the date the debt is cleared. It tells you nothing about money that arrives after that date.

#### Step 1: Simple payback

Keep a running total, starting with the outlay as a negative number.

| Year | Quick cash | Quick running total | Slow cash | Slow running total |
| --- | --- | --- | --- | --- |
| 0 | -1,000 | -1,000 | -1,000 | -1,000 |
| 1 | 600 | -400 | 200 | -800 |
| 2 | 500 | **+100** | 400 | -400 |
| 3 | 100 | +200 | 500 | **+100** |

Quick crosses zero during year 2. At the start of that year 400 was still missing, and 500 arrived during it:

$$
\text{Quick payback}=1+\frac{400}{500}=1.8\text{ years}
$$

Slow crosses zero during year 3:

$$
\text{Slow payback}=2+\frac{400}{500}=2.8\text{ years}
$$

**Why the fraction works:** it is the share of the crossing year needed to collect the missing amount. This **assumes cash arrives evenly through that year**.

In general, $\text{payback}=T+\dfrac{U}{C_{T+1}}$, where $T$ is the last full year with a negative running total, $U$ is the amount still missing then (written as a positive number), and $C_{T+1}$ is the next year's cash flow.

#### Step 2: Discounted payback

**Discounted payback** is the same running total, built from **present values**. It asks when the project has returned the money *and* the required return on it.

Each cash flow is multiplied by its discount factor, $1/1.10^{t}$.

| Year | Discount factor | Quick PV | Quick running total | Slow PV | Slow running total |
| --- | --- | --- | --- | --- | --- |
| 0 | 1.0000 | -1,000.0 | -1,000.0 | -1,000.0 | -1,000.0 |
| 1 | 0.9091 | 545.5 | -454.5 | 181.8 | -818.2 |
| 2 | 0.8264 | 413.2 | -41.3 | 330.6 | -487.6 |
| 3 | 0.7513 | 75.1 | **+33.8** | 375.7 | -111.9 |
| 4 | 0.6830 | 68.3 | +102.1 | 409.8 | **+297.9** |
| 5 | 0.6209 | 0.0 | **+102.1** | 372.6 | **+670.4** |

$$
\text{Quick}=2+\frac{41.3}{75.1}=2.55\text{ years}\qquad\text{Slow}=3+\frac{111.9}{409.8}=3.27\text{ years}
$$

**Why this connects to what you know:** the running-total column is your NPV calculation read part-way down. Discounted payback stops at the first zero. NPV keeps going to the last row.

#### Step 3: Apply the cutoff, then look past it

A **cutoff** is a company's maximum acceptable payback period. Suppose the rule is "reject anything over 3 years."

| Measure | Quick | Slow | What it suggests |
| --- | --- | --- | --- |
| Simple payback | 1.8 | 2.8 | Both pass; Quick is faster |
| Discounted payback | 2.55 | 3.27 | **Slow is rejected** |
| NPV at 10% | +102.1 | +670.4 | Slow creates about 568 more value |

The discounted rule throws out a project worth 670. This is the problem of **cash ignored after the cutoff**: the accept-or-reject decision cannot be changed by anything that happens later.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 370" width="100%" role="img">  
<title>Project Slow cash flows and the three-year cutoff (svg_diagram)</title>  
<desc>Timeline of years 0 to 5. An outlay of 1000 at year 0, then inflows of 200, 400, 500, 600 and 600. A dashed cutoff line after year 3 separates years 4 and 5, which the payback rule ignores.</desc>  
<text x="360" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Project Slow and a 3-year cutoff (svg_diagram)</text>  
<rect x="465" y="40" width="225" height="260" fill="`#888888`" fill-opacity="0.18" />  
<line x1="465" y1="40" x2="465" y2="300" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="250" y="52" text-anchor="middle" font-size="13" fill="currentColor">Seen by the rule</text>  
<text x="577" y="52" text-anchor="middle" font-size="13" fill="currentColor">Ignored: 600 + 600</text>  
<line x1="40" y1="160" x2="690" y2="160" stroke="currentColor" stroke-width="1.5" />  
<rect x="58" y="160" width="44" height="130" fill="`#d9534f`" />  
<rect x="168" y="134" width="44" height="26" fill="`#3b82c4`" />  
<rect x="278" y="108" width="44" height="52" fill="`#3b82c4`" />  
<rect x="388" y="95" width="44" height="65" fill="`#3b82c4`" />  
<rect x="498" y="82" width="44" height="78" fill="`#3b82c4`" />  
<rect x="608" y="82" width="44" height="78" fill="`#3b82c4`" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="80" y="307">-1,000</text>  
<text x="190" y="126">200</text>  
<text x="300" y="100">400</text>  
<text x="410" y="87">500</text>  
<text x="520" y="74">600</text>  
<text x="630" y="74">600</text>  
<text x="80" y="335">Year 0</text>  
<text x="190" y="335">Year 1</text>  
<text x="300" y="335">Year 2</text>  
<text x="410" y="335">Year 3</text>  
<text x="520" y="335">Year 4</text>  
<text x="630" y="335">Year 5</text>  
<text x="465" y="360">Cutoff (end of year 3)</text>  
</g>  
</svg>

**The stretch test.** Change Slow's year-5 cash from 600 to 6,000, or to zero. Its payback stays at 2.8 years either way. A number that does not move when value changes this much cannot be measuring value.

#### Why "fastest" is not "safest"

Fast recovery does shorten the time your money is waiting to come back. It does not establish safety, for two reasons:

- **The early cash is only a forecast.** A toll road relying on traffic demand and a project with a contracted fixed fee could both show 2-year payback, with very different chances of achieving it.
- **Trouble can come later.** A large cost after the payback date leaves the payback figure untouched. You will see this under Boundary Conditions.

#### The procedure at a glance

```mermaid
flowchart TD
    A["Cash-flow forecast for every year"] --> B{"Which payback?"}
    B -- "Simple" --> C["Running total of cash flows"]
    B -- "Discounted" --> D["Running total of present values"]
    C --> E{"Total reaches zero?"}
    D --> E
    E -- "Yes" --> F["Full years + missing amount / next year's amount"]
    E -- "No" --> G["Never pays back"]
    F --> H["Check every later year separately"]
    A --> I["NPV: all years discounted and added"]
    H --> I
```

### Faded Example

A firm is looking at two upgrades. Amounts are in $ thousands, and the required return is 10%.

| Year | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| R: new conveyor | -500 | 300 | 200 | 50 | 50 |
| S: new packing line | -500 | 100 | 200 | 200 | 500 |
| Discount factor | 1.0000 | 0.9091 | 0.8264 | 0.7513 | 0.6830 |

**Done for you, R:** the running total is -500, -200, 0, so simple payback is exactly 2.0 years. The discounted running total is -500, -227.3, -62.0, -24.4, +9.7. So discounted payback is $3+24.4/34.2\approx3.72$ years, and NPV is about +9.7.

> [!question] Your steps for S
>
> 1. Find S's simple payback.
> 2. Find each present value and the discounted running total.
> 3. Find S's discounted payback and NPV.
> 4. Which project is faster under each measure? Which creates more value?

> [!check]- Answer & Why  
> **1.** The running total is -500, -400, -200, 0. Simple payback is **3.0 years**.
>
> **2.**
>
| Year | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| PV | -500.0 | 90.9 | 165.3 | 150.3 | 341.5 |
| Running total | -500.0 | -409.1 | -243.8 | -93.5 | +248.0 |
>
> **3.** Discounted payback is $3+93.5/341.5\approx$ **3.27 years**. NPV is about **+248**.
>
> **4.** Simple payback says R is faster (2.0 against 3.0). Discounted payback says S is faster (3.27 against 3.72). NPV shows S creates far more value (248 against 9.7).
>
> **Why the order flipped:** R gets its money back early but barely earns the 10% required return. It needs most of year 4 to cover that return. A quick return of the original money can hide a very thin margin.

### Boundary Conditions & Failure Modes

#### A late cost can destroy a "fast" project

A road concession collects tolls for three years, then must rebuild the surface before handing the road back.

| Year | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Cash flow | -1,000 | 600 | 600 | 200 | -700 |
| Running total | -1,000 | -400 | +200 | +400 | **-300** |

Simple payback is about 1.67 years, and discounted payback is about 1.92 years. Yet NPV at 10% is about **-287**.

The project "paid back" and then became unpaid again. Always read the whole forecast, especially closure, clean-up, overhaul and handback costs.

#### Other limits

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Cash arrives in one lump at year-end | The fraction implies money that has not arrived | Report the next whole year |
| Running total never reaches zero | There is no payback period | Say "never pays back within the forecast" |
| Salvage value or released working capital arrives at the end | It may fall after the payback date or cutoff | Keep it in NPV |
| Nominal cash flows discounted at a real rate, or the reverse | Discounted payback is distorted | Match cash flows and rate |

**One useful guarantee, with its condition.** If discounted payback is reached and *no later cash flow is negative*, NPV cannot be negative. Later inflows can only add to it. The road example breaks that condition.

The guarantee says nothing about *ranking*. Quick beat Slow on discounted payback and still had much lower NPV.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Money back, but is value created?  
> Project X costs 1,000 today. It returns 700 in year 1, 300 in year 2 and nothing afterwards. The required return is 10%. Find its simple payback, discounted payback and NPV.

> [!check]- Answer & Why
>
> - **Simple payback:** the running total is -1,000, -300, 0, giving **2.0 years**.
> - **Discounted payback:** the present values are 636.4 and 247.9. The total ends at -115.7, so it **never pays back**.
> - **NPV:** **-115.7**.
>
> **Why:** you get exactly your 1,000 back, later. That earns nothing, although the required return is 10% a year.

> [!question] Problem 2: Build the counterexample  
> Construct Project Y with the same 1,000 cost. It must have a **slower** simple payback than X and a **higher** NPV. Show both calculations.

> [!check]- Answer & Why  
> Many answers work. One is -1,000, then 300, 300, 400 and 500 in years 1 to 4.
>
> - **Payback:** the running total is -700, -400, 0, so it is **3.0 years**, slower than X.
> - **NPV:** $-1000+272.7+247.9+300.5+341.5\approx$ **+162.7**, higher than X.
>
> **Why it works:** Y is slow to recover the outlay but still has substantial cash to come afterwards. Check your own answer for the same cost, payback above 2.0 years and NPV above -115.7.

> [!question] Transfer: The acquisition pitch  
> A buyer pays the target's standalone value **plus a 400 premium**. The memo says: "Promised synergies are 100 a year after tax, so the premium pays back in just 4 years."
>
> The required return is 10%. The cumulative present value of 100 a year is 317.0 after four years, 379.1 after five and 435.5 after six.
>
> What is wrong with the pitch? Compare synergies that stop after year 5 with synergies that stop after year 6. Assume synergies are the only source of value above the standalone value.

> [!check]- Answer & Why  
> **The "4 years" ignores discounting.** After four years only 317.0 of present value has been recovered, leaving 83.0 missing.
>
| Synergies last | Premium recovered after discounting? | Value to buyer (PV of synergies minus 400) |
| --- | --- | --- |
| 5 years | Never | **-20.9** |
| 6 years | Yes, at about $5+20.9/56.4\approx5.37$ years | **+35.5** |
>
> **Why it matters:** the load-bearing assumption is how long the synergies last, and the memo never states it. One additional year changes the deal from destroying value to creating it. Ask for evidence on duration and size, and for any integration costs missing from the 100.

### Retention Anchors

**Decision triggers**

- "It pays back in *N* years" → ask what happens after year *N*.
- A simple payback is quoted → ask for discounted payback and NPV.
- A contract or asset has an end date → look for handback, closure and disposal cash flows.
- "Faster, therefore safer" → ask how reliable the early forecast is and what can go wrong later.

**Invariants**

- Payback measures **time to recover**. NPV measures **value created**.
- Changes to cash flows after the payback date do not change the reported payback figure.
- With an initial outlay, later inflows only and a positive required return, discounted payback is never shorter than simple payback.

**Error traps**

- Forgetting the year-0 outlay in the running total.
- Adding undiscounted cash and calling the result discounted payback.
- Treating a company's cutoff as if it were evidence of value.
- Assuming that reaching payback once means the project stays paid back.
