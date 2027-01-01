## Paying for Availability

### Advance Organizer

In February 2021, a winter storm hit Texas. The grid operator ordered a total of 20,000 MW of rolling blackouts to prevent grid collapse. Freezing equipment and fuel supply problems were among the main causes of the generator failures. [ferc](https://ferc.gov/news-events/news/final-report-february-2021-freeze-underscores-winterization-recommendations)[morganlewis](https://www.morganlewis.com/pubs/2021/09/ferc-nerc-report-on-winter-storm-uri-recommends-enhanced-cold-weather-preparation)

This raises an economic question. Some plants are needed only a few hours a year. **Who pays to keep them built, fueled and ready during all the other hours?**

**Where this fits.** You have studied what electricity costs to produce and what it is worth at different times. Now you ask what it is worth to have a plant *standing by*.

**What you need first:**

- **Merit order:** plants with the lowest running cost run first, and the last plant needed sets the price.
- **Same LCOE, different worth:** two plants with equal levelized cost can earn very different amounts, depending on *when* they produce.
- **Margin above running cost:** the price minus the running cost. This is what is left to pay fixed costs.
- **Fixed cost:** the yearly loan payment and upkeep, owed whether the plant runs or not.

*All numbers in the teaching examples are invented. Results worked from them are arithmetic about an imaginary grid. Real-world facts carry citations.*

> [!question] Entry Prediction  
> Unit P is a **peaker** (a backup plant that runs only a few hours a year). It has 100 MW of capacity, fixed costs of $10 million a year, and a running cost of $100/MWh. It runs for 20 hours, and the price in each of those hours is $100/MWh.
>
> How much of the $10 million does it recover: all, some, or none? Commit to an answer.

> [!check]- Answer & Why  
> **None.** It collects $100 \times 20 \times \$100 = \$200{,}000$ and spends the same $200,000 running. The margin is zero.
>
> Running more hours at this price would not help, because every extra MWh also has zero margin.

---

### Intuition to Formalism

#### Step 1: One hot evening

The sun sets, solar output falls, and net load (demand minus wind and solar) climbs steeply. This is the evening ramp of the duck curve. Every plant that can run is running, and the operator's spare reserves are getting thin.

For two hours, the price jumps far above any plant's running cost, up to a **price cap** (a legal ceiling) of $5,000/MWh.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 250" role="img" aria-label="Hourly prices from 4 pm to 10 pm. Only 7 pm and 8 pm rise far above the running cost of 100 dollars, reaching the cap of 5000." style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px" fill="currentColor">  
<title>(svg_diagram) One invented evening of prices</title>  
<text x="10" y="14" font-weight="bold">Price per MWh, one invented evening (svg_diagram)</text>  
<line x1="60" y1="30" x2="460" y2="30" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="62" y="44">price cap: 5,000 USD</text>  
<line x1="60" y1="200" x2="460" y2="200" stroke="currentColor" />  
<rect x="70" y="198.6" width="40" height="1.4" />  
<rect x="125" y="196.6" width="40" height="3.4" />  
<rect x="180" y="196.6" width="40" height="3.4" />  
<rect x="235" y="30" width="40" height="166.6" opacity="0.35" />  
<rect x="235" y="196.6" width="40" height="3.4" />  
<rect x="290" y="30" width="40" height="166.6" opacity="0.35" />  
<rect x="290" y="196.6" width="40" height="3.4" />  
<rect x="345" y="196.6" width="40" height="3.4" />  
<rect x="400" y="198.6" width="40" height="1.4" />  
<line x1="60" y1="196.6" x2="460" y2="196.6" stroke="currentColor" stroke-width="0.7" stroke-dasharray="2 3" />  
<text x="62" y="186">running cost: 100 USD</text>  
<text x="90" y="215" text-anchor="middle">4 pm</text>  
<text x="145" y="215" text-anchor="middle">5 pm</text>  
<text x="200" y="215" text-anchor="middle">6 pm</text>  
<text x="255" y="215" text-anchor="middle">7 pm</text>  
<text x="310" y="215" text-anchor="middle">8 pm</text>  
<text x="365" y="215" text-anchor="middle">9 pm</text>  
<text x="420" y="215" text-anchor="middle">10 pm</text>  
<text x="282" y="238" text-anchor="middle">shaded area = margin that can pay fixed cost</text>  
</svg>

A **scarcity price** is a price above the running cost of the most expensive plant running, allowed because supply is nearly used up.

For Unit P, each tight hour earns:

$$
100\text{ MW} \times 1\text{ h} \times (\$5{,}000 - \$100)/\text{MWh} = \$490{,}000
$$

This evening has two such hours, so it earns **$980,000**. All the ordinary hours contribute nothing.

#### Step 2: How many tight hours does Unit P need?

Work with 1 MW, so the plant's size drops out.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Fixed cost per MW | $10,000,000 ÷ 100 MW = $100,000 per year | This is the gap to fill |
| 2. Margin per tight hour | $5,000 − $100 = $4,900 | Fuel must be paid first |
| 3. Hours needed | $100,000 ÷ $4,900 = **20.4 hours** | Gap divided by hourly margin |

A market that pays for energy delivered, with no separate payment for being available, is called an **energy-only market**. There, a peaker depends on scarcity prices to cover its fixed cost. (Real markets may also pay for reserve services, which this model ignores.)

**LCOE check:** if Unit P ran *only* those 20.4 hours, its LCOE would be $\$100 + \$100{,}000/20.4 \approx \$5{,}000$/MWh. That is very expensive energy from a plant that may still be well worth having. LCOE alone does not show the value of being there in the tight hours.

> [!question] Checkpoint 1  
> The cap is lowered to $1,000/MWh. How many tight hours does Unit P now need?

> [!check]- Answer & Why  
> $\$100{,}000 \div (\$1{,}000 - \$100) = 111$ hours.
>
> The fixed cost did not change, but each tight hour now fills a much smaller part of it.

#### Step 3: How much backup is enough?

Before discussing another way to pay, we need to know how much capacity the grid wants.

A **resource adequacy target** is a chosen limit on how often, and sometimes how badly, the grid may fail to meet demand because supply is insufficient. A common form is "one event in ten years", or an average of 0.1 per year.

Texas adopted this frequency limit of one event per ten years on average in 2024. Its standard also limits duration: events should last less than 12 hours, with a 1.00 percent exceedance tolerance (a small allowed chance of going over). [law.cornell.edu](https://www.law.cornell.edu/regulations/texas/16-Tex-Admin-Code-SS-25-508)[regulations.justia.com](https://regulations.justia.com/states/texas/title-16/part-2/chapter-25/subchapter-s/section-25-508)

The target is a **choice** about risk and cost. Planners use it to estimate how many dependable megawatts to have years ahead.

#### Step 4: Paying for readiness

Think of a fire station. You pay for it to be ready, including in months with no fire.

A **capacity payment** is money for being available to produce when needed, whether or not the plant ends up running. It is quoted per MW for a period of time and normally comes with a duty to be available.

**Worked example.** Suppose the cap is $1,000 and planners want enough plants that only 2 tight hours are expected per year.

| Step | Per MW per year | Why |
| --- | --- | --- |
| Fixed cost | $100,000 | Must be covered |
| Scarcity margin | 2 × $900 = $1,800 | What energy sales contribute |
| Capacity payment needed | $100,000 − $1,800 = **$98,200** | Fills the rest |

That is $98,200 ÷ 365 ≈ **$269 per MW per day**.

> [!question] Faded Example  
> A 200 MW peaker has fixed costs of $120,000 per MW per year and a running cost of $150/MWh. The cap is $2,000, and 30 tight hours are expected.
>
> 1. What is the scarcity margin per MW per year?
> 2. What capacity payment per MW per year closes the gap?
> 3. What is that for the whole plant?

> [!check]- Answer & Why
>
> 1. $30 \times (\$2{,}000 - \$150) = \$55{,}500$. Only the amount above running cost counts.
> 2. $\$120{,}000 - \$55{,}500 = \$64{,}500$. The payment covers what energy sales leave uncovered.
> 3. $\$64{,}500 \times 200 = \$12.9$ million per year.

#### The invariant rule

For 1 MW of a peaker to stay financially alive over time:

$$
\underbrace{H \times (P - c)}_{\text{scarcity margin}} + \underbrace{K}_{\text{capacity payment}} \ge F
$$

- $H$: expected tight hours per year
- $P$: price in those hours
- $c$: running cost per MWh
- $K$: capacity payment per MW per year (zero in an energy-only market)
- $F$: fixed cost per MW per year

This assumes the plant is available in every tight hour and earns no margin at other times.

---

### First-Principles Mechanism & Misconceptions

#### Why scarcity earnings correct themselves

===MERMAID label follows===

```mermaid
flowchart LR
    C["Dependable capacity"] -->|"more capacity, fewer"| H["Tight hours per year"]
    H -->|"more hours, higher"| R["Scarcity earnings per MW"]
    R --> D{"Enough to cover<br/>fixed cost?"}
    D -->|"more than enough: build, after a delay"| C
    D -->|"not enough: retire or do not build"| C
```

This is a **balancing loop with a delay**. In our toy model with a $5,000 cap, it pushes toward about 20 tight hours a year. With a $1,000 cap, it pushes toward about 111.

So the cap influences how much capacity gets built. Nothing in this arithmetic guarantees that the result matches the adequacy target. A tight hour also need not be a blackout hour, because prices can rise while reserves are low but lights are still on.

#### "20 hours on average" is risky

Suppose nine years out of ten have 5 tight hours, and one year has 155.

- The average is $(9 \times 5 + 155) / 10 = 20$ hours.
- A typical year earns Unit P only $100 \times 5 \times \$4{,}900 = \$2.45$ million, against $10 million owed.
- The rare harsh year earns about $76 million.

An owner may struggle through many mild years while waiting for the harsh one. A capacity payment gives steadier income, and customers pay for it in the mild years too.

#### Misconception: "Selling energy at running cost keeps backup plants open"

> [!question] Predict  
> A town says: "Cap the price at the peaker's running cost. The peaker loses nothing on fuel, so it will stay." What happens over several years?

> [!check]- Refute and Repair  
> **Refute:** "Loses nothing on fuel" is different from "covers its costs". With $P = c$, the margin is $H \times 0 = 0$ for any number of hours. The $10 million is never paid, so an owner with no other income has reason to close the plant.
>
> **Repair:** the fixed cost needs a source: prices above running cost in some hours, a capacity payment, or recovery through regulated bills.

**The boundary:** cheaper plants *do* earn a margin when a costlier plant sets the price. The zero-margin problem hits the plant that is last in the merit order.

#### A payment is not the same as performance

A high price or a capacity payment gives an incentive to be ready. It does not thaw a frozen pipe or deliver missing fuel. Always ask two questions: **was the capacity paid for, and could it actually produce?**

---

### Contrasting Cases

| Case | How fixed cost is recovered | Main thing to check |
| --- | --- | --- |
| **A. Energy-only** (Texas) | Margins on energy, especially scarcity prices | Are there enough high-priced hours? |
| **B. Capacity market** | Energy margins plus payments won in an auction | Was enough bought, and will it perform? |
| **C. Vertically integrated utility** | The commission may approve recovery from customers in a rate case | Is the plant needed, and what is the bill impact? |
| **Non-example:** fuel gets expensive and the price rises to the peaker's new running cost | **No margin for the peaker** | A high price is not necessarily a scarcity price |

**Real case A.** Texas runs an energy-only wholesale market and does not have a capacity market. As of October 2026, its day-ahead offer cap is $5,000 per megawatt-hour (for sales arranged the day before), and its real-time offer cap is $2,000 per MWh (for sales as power is needed). [rbnenergy](https://rbnenergy.com/electric-avenue-in-efforts-to-bolster-power-grid-ercot-seeks-to-balance-reliability-system-cost)[yesenergy](https://www.yesenergy.com/blog/historical-ercot-pricing-and-drivers-an-analysis)

**Real case B.** PJM, a grid operator covering 13 US states and the District of Columbia, announced an auction result on December 22, 2026. The price hit its federally approved price cap of $337.83/MW-day, about $123,300 per MW per year. PJM measures those megawatts after discounting for expected unavailability. [pjm](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20261222-pjm-capacity-auction-underscores-urgent-need-for-new-electricity-supply.pdf)

Even so, the capacity bought was 16,313 MW short of PJM's Reliability Requirement. **Having a capacity market does not by itself guarantee that the target is met.** [pjm](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20261222-pjm-capacity-auction-underscores-urgent-need-for-new-electricity-supply.pdf)

---

### Exit Check

Answer each one before opening it.

> [!question] 1. Recall  
> Explain to a neighbor how a plant that runs 20 hours a year can pay its fixed cost, with and without capacity payments.

> [!check]- Answer & Why  
> **Without:** in a few tight hours, the price rises far above running cost, and that margin pays the fixed cost.
>
> **With:** a payment for being available covers part of the fixed cost, so less has to come from high prices. In both, the fixed cost still needs money beyond fuel expenses.

> [!question] 2. Discrimination  
> Which is a capacity payment?
>
> - (a) $5,000 per MWh for output during a shortage
> - (b) $200 per MW per day for staying available
> - (c) $100 per MWh that reimburses fuel

> [!check]- Answer & Why  
> **(b).** It is paid for readiness, per MW and per period of time. (a) is a scarcity price, paid per MWh actually delivered. (c) only covers running cost.

> [!question] 3. Novel transfer: a storage claim  
> A developer says: "Our 100 MW, 400 MWh battery deserves the same capacity payment as a 100 MW peaker. Stored electricity is just like fuel in a tank." Test this against a 10-hour shortage. Treat the 400 MWh as fully deliverable, with no chance to recharge.

> [!check]- Answer & Why  
> The battery can give 100 MW for only 4 hours, or 40 MW for all 10. A peaker with a secure fuel supply could deliver $100 \times 10 = 1{,}000$ MWh.
>
> The claim fails **for this shortage**. The battery still has value in short peaks. Its state of charge and duration limit what it can promise, and the peaker's advantage disappears if its fuel or equipment fails.

> [!question] 4. Novel transfer: a rate case  
> A utility asks its commission to keep charging customers for a standby plant that ran 15 hours last year. A customer writes: "It barely ran, so it is wasted money." What would you check?

> [!check]- Answer & Why  
> Low running hours alone do not show waste. Check:
>
> - the adequacy target, and whether it is met without this plant;
> - whether the plant can perform in the tight conditions that matter;
> - whether something else could give the same dependable service for less;
> - the effect on bills.
>
> Low use does not prove the plant is needed, either. The utility has to show that.

> [!question] 5. Spiral link: reserves and merit order  
> How does adequacy differ from the reserves held over seconds, minutes and hours? Why can the last plant in the merit order need special attention?

> [!check]- Answer & Why  
> Reserves are ready capacity used to handle sudden trouble **now**. Adequacy asks whether enough dependable capacity will **exist** months or years ahead. You cannot hold in reserve what was never built or has been retired.
>
> The last plant often sets the price at its own running cost, so it gets no margin then. It needs scarcity hours or another payment.

---

### Retention Anchors

**Primitives**

- **Resource adequacy target:** the chosen limit on supply-shortage risk.
- **Scarcity price:** a price above running costs when supply is nearly used up.
- **Capacity payment:** pay for being available, run or not.

**Causal edges**

- Price minus running cost gives the margin that can pay fixed cost.
- A lower cap means more tight hours are needed to recover the same cost.
- More capacity means fewer tight hours and lower scarcity earnings.

**Refuted shortcuts**

- "Covering fuel keeps a backup plant open." Fixed cost remains unpaid.
- "A high LCOE means a plant is not worth having." Its value may lie in a few critical hours.
- "Stored electricity is the same as a fuel supply." A battery's energy capacity limits how long it lasts.
- "Paid capacity is guaranteed capacity." It still has to perform.
