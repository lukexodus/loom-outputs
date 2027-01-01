## Cumulative Emissions and the Remaining Budget

### Advance Organizer

**Goal.** Work out how many tonnes of CO₂ can still be emitted before a chosen warming level, and how many years that is at a given emission rate.

**What you bring**

- *How Long Does It Last?* An extra pulse of CO₂ in the air drains only partly, and a long tail of it stays.
- *Derive the Warming.* Extra forcing divided by restoring strength gives the warming the planet eventually settles at.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Cumulative emissions** | All the CO₂ emitted since a chosen start date, added up |
| **Warming per cumulative tonne** | How much the global average temperature rises for each amount added to that total |
| **Remaining carbon budget** | How much more can be added before a chosen warming level |

**Units.** 1 GtCO₂ (gigatonne of CO₂) is one billion tonnes of CO₂. Warming is measured from the 1850–1900 reference period.

**When to use this.** Use it when a projection, plan or claim links CO₂ emissions to **global average** warming.

### Start with a running total

This is the Ledger Rule, *change in stock = inflows − outflows*, applied to a tally that has inflows only.

| Year | Emitted that year (GtCO₂) | Total since start of 2025 (GtCO₂) |
| --- | --- | --- |
| 2025 | 42.8 | 42.8 |
| 2026 (preliminary) | 43.3 | 86.1 |
| 2027 (if unchanged) | 43.3 | 129.4 |

In code, this is one update inside a loop: `total = total + emitted`.

The tally is **not** the CO₂ now in the air. The air has outflows into the ocean and land, so only part of each year's emissions stays there. The tally records everything that was ever put in.

> [!question] Entry Prediction  
> The world emits exactly 40 GtCO₂ every year for 30 years. Emissions never grow. What does warming do?  
> (a) stops rising (b) keeps rising at a roughly steady pace (c) rises ever faster  
> Commit to an answer before opening the next box.

> [!check]- Answer & Why  
> **(b).** A flat *rate* is still a steady *inflow*. The tally grows by 40 GtCO₂ every year, reaching 1,200 GtCO₂ after 30 years. With the slope introduced below, that is about 0.54 °C of added warming.
>
> Choosing (a) confuses "the inflow stopped growing" with "the stock stopped growing".

### Conceptual Why + Worked Example

#### Why constant emissions do not stop warming

Follow one more year of unchanged emissions:

1. CO₂ enters the air faster than the ocean and land take it up, so the **stock in the air rises**.
2. More CO₂ means **more forcing**.
3. More forcing means a **higher equilibrium temperature** (forcing ÷ restoring strength).
4. Heat capacity delays part of that response, so the temperature keeps climbing toward a target that is itself moving up.

```mermaid
flowchart LR
    A["Annual emissions<br/>(GtCO2 per year)"] --> B["Cumulative emissions<br/>(running total)"]
    A --> C["CO2 stock in air<br/>(inflow minus sinks)"]
    C --> D["Extra forcing<br/>(W/m2)"]
    D --> E["Warming<br/>(set by restoring strength,<br/>delayed by heat capacity)"]
    B -. "shortcut read from data" .-> E
```

The solid arrows are the physics you already know. The dotted arrow is the new shortcut.

#### Reading the shortcut from data

Observations and climate models show that warming rises in a nearly straight line with cumulative CO₂. Here are rounded values from the best-estimate line:

| Added to the total (GtCO₂) | Added warming (°C) |
| --- | --- |
| 0 | 0.00 |
| 1,000 | 0.45 |
| 2,000 | 0.90 |
| 3,000 | 1.35 |

The slope is the average rate of change between two rows:

$$
k = \frac{0.90 - 0.45\ {}^\circ\text{C}}{2000 - 1000\ \text{GtCO}_2} = 0.45\ {}^\circ\text{C per } 1000\ \text{GtCO}_2
$$

This $k$ is the **warming per cumulative tonne**. Put another way, roughly 220 GtCO₂ buys another 0.1 °C. The likely range is about 0.27 to 0.63 °C per 1000 GtCO₂. [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" role="img" aria-label="Added warming rises in a straight line with added cumulative CO2, with a widening uncertainty wedge" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>Warming per cumulative tonne (svg_diagram)</title>  
 <polygon points="60,270 393,30 480,30 480,140" fill="currentColor" opacity="0.12" />  
 <line x1="60" y1="270" x2="490" y2="270" stroke="currentColor" />  
 <line x1="60" y1="270" x2="60" y2="20" stroke="currentColor" />  
 <line x1="60" y1="270" x2="480" y2="54" stroke="currentColor" stroke-width="3" />  
 <polyline points="165,216 270,216 270,162" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <text x="175" y="233" fill="currentColor">run: 1000 GtCO2</text>  
 <text x="277" y="194" fill="currentColor">rise: 0.45 °C</text>  
 <text x="400" y="76" fill="currentColor">best estimate</text>  
 <text x="385" y="160" fill="currentColor">likely range</text>  
 <text x="52" y="274" text-anchor="end" fill="currentColor">0</text>  
 <text x="52" y="154" text-anchor="end" fill="currentColor">1.0</text>  
 <text x="52" y="34" text-anchor="end" fill="currentColor">2.0</text>  
 <text x="60" y="287" text-anchor="middle" fill="currentColor">0</text>  
 <text x="165" y="287" text-anchor="middle" fill="currentColor">1000</text>  
 <text x="270" y="287" text-anchor="middle" fill="currentColor">2000</text>  
 <text x="375" y="287" text-anchor="middle" fill="currentColor">3000</text>  
 <text x="480" y="287" text-anchor="middle" fill="currentColor">4000</text>  
 <text x="270" y="309" text-anchor="middle" fill="currentColor">Added cumulative emissions (GtCO2)</text>  
 <text x="68" y="20" fill="currentColor">Added warming (°C)</text>  
</svg>

*Read **steps** along this line, starting from today's measured warming. It shows what added CO₂ does, not the whole history of temperature.*

**Why a straight line, if each CO₂ doubling adds equal forcing?** Each extra tonne adds a little *less* forcing as CO₂ builds up. Other effects, including a changing share of emissions staying in the air and the delay from ocean heat storage, roughly balance this. You cannot derive that balance from the pieces above, which is why $k$ is **read from data**.

#### Deriving the budget

Start with the straight line, then rearrange:

$$
\text{warming left} = k \times \text{budget} \quad\Rightarrow\quad \text{budget} = \frac{\text{warming left}}{k}
$$

$$
\text{years} = \frac{\text{budget (GtCO}_2)}{\text{rate (GtCO}_2\text{ per year)}}
$$

#### Worked example: how much is left before 2 °C?

**Inputs**

- Human-caused warming stood at 1.37 °C in 2025. "Human-caused" means the long-run warming due to people, with year-to-year ups and downs removed. [climate.copernicus.eu](https://climate.copernicus.eu/global-warming-reached-137degc-2025)
- $k = 0.45$ °C per 1000 GtCO₂.
- Rate: the preliminary 2026 total is 43.3 GtCO₂. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Warming left | $2.00 - 1.37 = 0.63$ °C | Only the warming not yet reached can be "spent" |
| 2. Tonnes left | $0.63 \div 0.45 \times 1000 = 1400$ GtCO₂ | °C cancels, leaving GtCO₂ |
| 3. Move the start date | $1400 - 43.3 \approx 1357$ GtCO₂ from 2027 | The warming figure is for 2025, so 2026 emissions are already spent |
| 4. Convert to years | $1357 \div 43.3 \approx 31$ years | Amount ÷ rate = time |
| 5. Test the slope | $k = 0.63$ gives about 22 years; $k = 0.27$ about 53 | One best estimate hides a wide spread |

**Now compare with the published figure.** The Global Carbon Budget 2026 puts the 2 °C budget at 1,035 GtCO₂, about 24 years. That is for a 50% chance of staying below the level, meaning even odds. [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

Our answer is about 320 GtCO₂ larger. The main reason to expect a gap is that published budgets also allow for other influences on warming, such as methane, and make further adjustments. **Treat the bare straight-line result as a first estimate, likely too generous.**

### Faded Example: how much is left before 1.5 °C?

Use the same $k$, rate and current warming. Fill in each blank.

> [!question] Complete the steps
>
> 1. Warming left = 1.50 − 1.37 = ____ °C
> 2. Tonnes left from 2026 = ____ ÷ 0.45 × 1000 = ____ GtCO₂
> 3. Tonnes left from 2027 = ____ − ____ = ____ GtCO₂
> 4. Years = ____ ÷ 43.3 = ____
> 5. The published budget from 2027 is 150 GtCO₂. How many years is that, and why does it differ from yours?

> [!check]- Answer & Why
>
> 1. **0.13 °C.**
> 2. 0.13 ÷ 0.45 × 1000 ≈ **289 GtCO₂**.
> 3. 289 − 43.3 ≈ **246 GtCO₂**, because 2026 has been used up.
> 4. 246 ÷ 43.3 ≈ **5.7 years**.
> 5. 150 ÷ 43.3 ≈ **3.5 years**. The published method reserves room for warming that a CO₂-only line leaves out, and includes other adjustments.
>
> Notice how thin the margin is. A change of just 0.05 °C in "warming today" moves the answer by about 110 GtCO₂, or two and a half years.

### Boundary Conditions & Failure Modes

| Trap | What goes wrong | What to do |
| --- | --- | --- |
| Reading "years left" as a date | It assumes the rate never changes. A falling rate stretches the years; a rising rate shrinks them. | Say "years **at this rate**" |
| Thinking slower emissions stop the climb | The tally still grows, only more slowly | Ask whether CO₂ is still being added |
| Mixing carbon and CO₂ | 150 GtCO₂ is about 40 GtC (tonnes of carbon). The factor is 44/12. | Check the unit label first |
| Mismatched start dates | Emissions get counted twice or skipped | Align "warming as of" with "budget from" |
| Comparing studies as if identical | A second research group estimates 130 GtCO₂ for 1.5 °C, counting from 2026, which is lower than the 150 counted from 2027 [climate.copernicus.eu](https://climate.copernicus.eu/global-warming-reached-137degc-2025) | Check method, odds and start date |
| Judging by one hot or cool year | Weather and natural variability are not the long-run trend | Use long-run human-caused warming |
| Applying it to one place or ecosystem | $k$ is for the global average. Forests, reefs and ice can respond in jumps and need not retrace their path. | Study the local system separately |
| Subtracting a claimed "offset" from the tally | A label on a certificate does not show what happened to the air | Keep it separate until the claim is tested |
| Extending the line indefinitely | It is supported only over a tested range of totals | Flag very large extrapolations |

In this procedure, the line stops climbing only when the tally stops growing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A projection states that warming is 1.40 °C at the start of year 1, $k$ is 0.50 °C per 1000 GtCO₂, and emissions are 40 GtCO₂ per year. It ignores all other warming influences.  
> (a) What is the budget for 1.8 °C, in GtCO₂ and in GtC?  
> (b) How many years does it last?  
> (c) After 10 years at this rate, what is the warming?

> [!check]- Answer & Why  
> (a) Warming left is 0.40 °C. The budget is 0.40 ÷ 0.50 × 1000 = **800 GtCO₂**. In carbon, 800 × 12/44 ≈ **218 GtC**, a smaller number because the oxygen mass is removed.
>
> (b) 800 ÷ 40 = **20 years**.
>
> (c) The tally adds 400 GtCO₂, which adds 0.20 °C, giving **1.60 °C**. Emissions were flat the whole time and warming still rose.

> [!question] 2. Transfer: a flawed impact assessment  
> A proposed power plant would emit 8 MtCO₂ (million tonnes) each year for 30 years. Its assessment says:
>
> - "Emissions are constant, so the plant adds no further warming after year one."
> - "It is under 0.02% of annual global emissions, so its lifetime effect is zero."
>
> Evaluate both claims. Use $k = 0.45$, 43.3 GtCO₂ per year globally, and the 150 GtCO₂ budget.

> [!check]- Answer & Why  
> **Lifetime total:** 8 × 30 = 240 MtCO₂ = 0.24 GtCO₂.
>
> **Claim 1 is false.** The plant adds to the tally in every operating year, so its contribution to warming grows from year 1 to year 30.
>
> **Claim 2 mixes up "small" and "zero".** The annual share is right: 8 ÷ 43,300 ≈ 0.018%. But the lifetime effect is 0.24 × 0.45 ÷ 1000 ≈ 0.0001 °C. The lifetime total is also 0.16% of the remaining 1.5 °C budget, roughly nine times the annual-share figure, because it compares 30 years of output with a fixed allowance.
>
> Whether that amount is acceptable is a judgment the arithmetic does not settle. A sound assessment reports the lifetime tonnes and the yardstick used.

### Retention Anchors

**Decision triggers**

- A claim about CO₂ and global warming → find the **cumulative total**, not just the yearly rate.
- "How much is left?" → warming left ÷ $k$.
- "How long?" → budget ÷ rate.

**Invariants**

- Every added tonne raises the tally, whenever it is emitted.
- Constant emissions mean a steadily growing tally and continued warming.
- The budget is in tonnes. Years depend on the rate you assume.

**Error traps**

- "Flat emissions, so flat temperature."
- GtC used as if it were GtCO₂.
- A budget quoted without its warming level, odds and start date.
- A straight-line estimate treated as exact.
