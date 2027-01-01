## Unaided: An Unseen Tariff Case

### Advance Organizer

**Where you are.** This is Chapter 8, unit 71 of 72. You will judge a tariff filing you have not seen, without being told which earlier idea to use.

**What you bring:**

- **Reading a filing for its incentives:** follow each dollar of spending, ask whether it enters the **rate base** (the investment the utility earns a return on), and ask who gains.
- **Rooftop solar and net metering:** crediting solar at the full retail price can move network costs onto customers without solar.
- **Earlier links:** a commission sets a yearly revenue requirement that becomes bills. High-demand hours drive new equipment. A utility earning on capital can prefer building to saving.

**The problem this solves.** A filing often arrives as one package: new prices, a new battery, and confident claims. You need to pull apart two questions:

1. **How much** may the utility collect?
2. **How** will it collect that amount, and from whom?

That split is called **amount collected versus way of collecting it**.

> [!question] Entry Prediction  
> Calder Valley Electric (a fictional utility) is allowed to collect $120 million a year. It proposes to raise the fixed monthly charge from $10 to $30 and lower the price per kilowatt-hour (kWh), still targeting $120 million.
>
> Write down your answers before reading on:
>
> 1. Does the utility's allowed revenue rise?
> 2. Who pays more: small users or large users?
> 3. Is new equipment likely to be needed sooner or later?

> [!check]- Answer & Why
>
> 1. **No.** The commission's allowed amount is still $120 million. The proposal changes the collection rule.
> 2. **Small users pay more.** A higher fixed charge hits everyone equally, while the lower kWh price saves most for those who buy the most.
> 3. **Probably somewhat sooner.** Each extra kWh is now cheaper, including in the evening. How much sooner depends on how strongly customers respond to price, which the filing must show.

### Concrete-to-Abstract Model

#### The concrete scene

Last August, at 7 pm, a line tripped and the system operator ordered some neighbourhoods disconnected for an hour. The line trip was the **trigger**. A **contributing condition** was a high evening peak arriving as solar output vanished.

The chart below is a stylised day. It puts the midday surplus, usually strongest in mild seasons, beside the evening peak.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" style="width:100%;max-width:640px;font-family:sans-serif">  
 <title>Net load over one stylised day with evening peak and midday curtailment (svg_diagram)</title>  
 <rect x="451" y="40" width="92" height="230" fill="`#e8a33d`" opacity="0.2" />  
 <line x1="60" y1="270" x2="612" y2="270" stroke="currentColor" />  
 <line x1="60" y1="40" x2="60" y2="270" stroke="currentColor" />  
 <line x1="60" y1="53" x2="612" y2="53" stroke="`#d1495b`" stroke-dasharray="6 4" stroke-width="2" />  
 <line x1="60" y1="186" x2="612" y2="186" stroke="`#6c8ebf`" stroke-dasharray="3 4" stroke-width="2" />  
 <polyline fill="none" stroke="`#2a9d8f`" stroke-width="3" points="60,137 129,151 198,130 267,165 336,200 405,186 451,116 497,60 543,88 612,137" />  
 <g fill="currentColor" font-size="12">  
 <text x="66" y="24">Net load = demand minus solar and wind (svg_diagram)</text>  
 <text x="66" y="48">Network limit 155 MW</text>  
 <text x="66" y="182">Lowest stable plant output 60 MW</text>  
 <text x="290" y="218">Surplus curtailed</text>  
 <text x="455" y="284">5 to 9 pm</text>  
 <text x="505" y="70">Peak 150</text>  
 <text x="55" y="288">0h</text>  
 <text x="326" y="288">12h</text>  
 <text x="598" y="288">24h</text>  
 <text x="30" y="274">0</text>  
 <text x="18" y="134">100</text>  
 <text x="18" y="96">MW</text>  
 </g>  
</svg>

At noon, net load (50 MW) is below what running plants can turn down to (60 MW), so surplus is **curtailed** (deliberately not used). At 7 pm, the peak sits only 5 MW under the network limit.

So a kWh at 7 pm and a kWh at noon have very different consequences for the grid. A flat price treats them as identical.

#### The structure

```mermaid
flowchart TD
    A["Costs plus return on rate base"] --> B["AMOUNT: allowed revenue"]
    B --> C["WAY OF COLLECTING: tariff"]
    C --> D["Day-one bills: who pays more or less"]
    C --> E["Price of the next kWh or kW"]
    E --> F["Customers change how much and when"]
    F --> G["Utility collections before next rate case"]
    F --> H["Evening peak"]
    H --> I["Need for new equipment"]
    I --> J["Future rate base"]
    J -->|"next rate case"| A
```

The tariff sits **after** the allowed amount. It can still change a **future** amount, but only by the longer route: price, behaviour, peak, investment, rate base, next rate case.

#### The invariant

A **winners-and-losers analysis** compares each group's bill under the old and new rules, then asks who else gains or loses. When both tariffs are applied to the same usage:

$$
\sum_{\text{all customers}}(\text{new bill}-\text{old bill})=\text{new allowed amount}-\text{old allowed amount}
$$

This holds when usage is unchanged, each tariff is designed to collect exactly its allowed amount, and every customer is counted. If the amount stays put, **the gains and losses add to zero**.

Use five moves:

1. Pin down the amount.
2. Hold behaviour fixed and find the winners and losers.
3. Check that the totals balance.
4. Let behaviour change, then trace collections, peak and rate base.
5. State what evidence is missing.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the higher fixed charge

Calder has 100,000 households buying 600 million kWh a year, or 6,000 kWh each on average. Fuel is billed separately at cost, so it is outside the $120 million.

**Step 1: Pin down the amount.** The filing changes no investment, allowed return or operating budget. The amount stays at $120 million. *Why first:* otherwise a price change can be mistaken for a revenue change.

**Step 2: Check that both rules collect it.**

|  | Fixed-charge revenue | Left for kWh sales | Price per kWh |
| --- | --- | --- | --- |
| Current ($10 a month) | $12M | $108M | $0.18 |
| Proposed ($30 a month) | $36M | $84M | $0.14 |

*Why:* fixed revenue is households × monthly charge × 12. The kWh price is the remainder divided by kWh sold. A proposal that collects the same total is called **revenue-neutral**.

**Step 3: Find day-one winners and losers.**

| Household | kWh bought a year | Old bill | New bill | Change |
| --- | --- | --- | --- | --- |
| Small flat | 3,000 | $660 | $780 | +$120 |
| Average | 6,000 | $1,200 | $1,200 | $0 |
| Large house | 12,000 | $2,280 | $2,040 | −$240 |
| Solar home (net purchases) | 2,000 | $480 | $640 | +$160 |

The change is $\$240 - \$0.04 \times \text{kWh}$, so the break-even point is 6,000 kWh. Across all households it is $\$24\text{M}-\$24\text{M}=0$.

*Why this matters:* small use does not prove low income. A holiday home may use little. Ask for bill changes by income as well as by usage.

**Step 4: Change the behaviour.** The next kWh now costs 4 cents less before fuel. Saving energy and adding rooftop solar become less rewarding, and use may rise.

**Step 5: Follow the utility's money.** Suppose a hot year lifts sales by 2%. The old tariff collects an extra $2.16 million and the new one an extra $1.68 million. A mild year cuts the same amounts.

With no **decoupling** (a correction that returns or recovers the gap from the allowed amount), the utility keeps the gain or bears the loss until rates are reset. The higher fixed charge therefore makes its income steadier.

**Step 6: Trace the rate base and give a verdict.** More evening use would bring the network upgrade closer. The verdict depends on **cost causation** (charging for what creates the cost):

- Metering and billing costs that scale with the number of customers support some fixed charge.
- Equipment sized for the 7 pm peak does not, by itself, support a higher one.

A proportionate remedy is to limit the fixed charge to documented per-customer costs and recover peak-driven costs through a peak-related price.

#### Faded practice: a time-of-use alternative

A consumer advocate proposes **time-of-use** pricing (different prices at different hours). The fixed charge stays at $10 and the amount stays at $120 million.

- The 5 to 9 pm window holds 120 million of the 600 million kWh and is priced at $0.36.
- Households A and B each use 6,000 kWh a year. A uses 30% in the window and B uses 10%.
- Network peak is 150 MW, the limit is 155 MW, and peak grows by 2 MW a year.
- **Assume** the new price cuts the peak by 9 MW and growth stays the same.
- Crossing the limit requires a $30 million upgrade.

> [!question] Complete the missing steps
>
> 1. Amount allowed on filing day: ______
> 2. Off-peak price: $(\$108\text{M} - \_\_\_\_) \div \_\_\_\_ = \_\_\_\_$
> 3. Annual bill change for A and for B: ______
> 4. Years until the limit is reached, before and after: ______
> 5. Why might the utility be unenthusiastic? ______

> [!check]- Answer & Why
>
> 1. **$120 million.** A new price schedule does not reset it.
> 2. $(\$108\text{M}-\$43.2\text{M})\div 480\text{ million kWh}=\$0.135$. The off-peak price must recover what the peak price does not.
> 3. **A pays $135 more** ($1,335 against $1,200). **B pays $135 less** ($1,065). Their yearly kWh is identical, so timing alone creates the winner and loser. The system average, with 20% in the window, is unchanged.
> 4. **Before:** $5 \div 2=2.5$ years. **After:** $14\div 2=7$ years. The upgrade is delayed about 4.5 years.
> 5. Delaying the upgrade delays its entry into rate base. If 40% is paid for by shareholders' money (equity) at a 10% allowed return, that is $1.2 million a year of allowed equity return not yet available. This matters to shareholders when the allowed return exceeds what investors require.
>
> Customers may benefit from the delay. At an 8% discount rate and the same later cost, delaying $30 million by 4.5 years is worth about $8.8 million in present value. This depends on the 9 MW response actually occurring. A new spike just after 9 pm could erase part of it.

#### Misconception repair

**Tempting belief:** "Redesigning the tariff changes how much revenue the utility is allowed."

**Why it tempts:** many households see different bills, and rate design is often filed in the same case as a revenue increase.

**Correction:** keep three quantities separate.

| Quantity | What sets it | Can redesign affect it? |
| --- | --- | --- |
| Allowed amount | Commission's ruling | Not by itself. Later, through changed costs or investment |
| Actual collections | Prices × what customers really buy | Yes, as behaviour and weather change sales |
| One household's bill | Its usage under the price rules | Yes, immediately |

**Test:** ask, "If every customer used electricity exactly as before, would the total collected change?" For a correctly built revenue-neutral redesign, it would not.

A related mistake is to think **rate-of-return regulation rewards capital efficiency**. It allows a return on approved investment. Reviews can disallow imprudent spending, but that is a backstop. It does not pay the utility for finding a cheaper way to avoid building.

### Exit Check (Production & Transfer)

> [!question] Explain the chain  
> In four or five sentences, explain how a tariff can leave today's allowed revenue unchanged and still change the allowed revenue several years from now.

> [!check]- Answer & Why  
> A redesign divides the current amount differently, so it changes the price customers face at the margin or at certain hours. Customers may then change how much or when they use power. If that moves the peak that sizes equipment, it changes when or whether investment is needed. Approved investment enters rate base, bringing return and depreciation into a later revenue requirement. Every link is conditional: no response, or no effect on the relevant peak, means no saving by this route.

> [!question] Unseen case: Marlow Island Power  
> Marlow has 20,000 households buying 100 million kWh a year. It is allowed $25 million, collected at a flat $0.25 per kWh, with fuel billed separately.
>
> It now files two changes together:
>
> - Add a $30 million, 20 MW / 80 MWh battery to rate base. Assume an 8% return, 15-year equal yearly depreciation, and no other cost changes or taxes.
> - Charge $0.198 per kWh plus a **demand charge** of $10 per kW on each household's highest use in each month. These household peaks average 4 kW.
>
> Household X uses 5,000 kWh a year with a 6 kW peak every month. Household Y uses 5,000 kWh with a 2 kW peak.
>
> **Calculate:**
>
> 1. The new allowed amount, and whether the new tariff collects it.
> 2. X's and Y's bill changes, split into the effect of the **amount** and the effect of the **way of collecting**.
>
> **Judge these company claims:**
>
> - (a) "The demand charge is why revenue must rise."
> - (b) "The battery banks spring solar for winter."
> - (c) "Solar has a lower levelized cost than gas, so our evening backup can go."
> - (d) "Regulation ensures the battery is the most efficient choice."
> - (e) "The demand charge will arrest a frequency fall if a generator trips."

> [!check]- Answer & Why  
> **1. Amount.** Return is $2.4 million and depreciation is $2.0 million, so the first-year amount is $29.4 million. The tariff collects $19.8 million from kWh plus $9.6 million from demand charges ($20{,}000\times4\times12\times\$10$), which is $29.4 million.
>
> **2. Split the change.** First raise the amount while keeping a flat price: $0.294 per kWh, or $1,470 for 5,000 kWh. Then switch the collection rule.
>
|  | Old | Higher amount, flat price | New tariff | Amount effect | Design effect | Total |
| --- | --- | --- | --- | --- | --- | --- |
| X | $1,250 | $1,470 | $1,710 | +$220 | +$240 | +$460 |
| Y | $1,250 | $1,470 | $1,230 | +$220 | −$240 | −$20 |
>
> Y's small saving hides a $220 increase caused by the battery.
>
> **(a) False.** The battery's return and depreciation raise the amount. The demand charge is one way to collect it. A flat price could collect the same total.
>
> **(b) Not supported.** One full discharge lasts 4 hours at 20 MW. Delivering 80 MWh needs about 94 MWh of charging if round-trip efficiency is 85% (an assumption to verify). Electricity is not put in a tank as electricity; it is converted and converted back, with losses. A seasonal role would mean very few cycles, standing losses, and far more energy capacity. At about 0.15 kWh per kg, this battery's packs would weigh roughly 530 tonnes. About 17 tonnes of diesel could yield the same 80 MWh in a 40%-efficient generator.
>
> **(c) Not established.** **Levelized cost** is lifetime cost per MWh produced. It does not say whether the MWh arrives during a winter evening. Ask for output in tight hours, the cost of storage or other backup, network and balancing costs, and behaviour over several cloudy days.
>
> **(d) False as stated.** The battery earns a return once in rate base. Ask for a comparison with demand response and other **non-wires alternatives** (ways to meet the need without building network equipment). The battery may still be the best choice, but this claim does not show it.
>
> **(e) False.** A monthly price acts on customer planning, not within the seconds after a generator trips. That needs fast automatic response. A battery could supply it if its controls are set for it and it has spare power and stored energy.
>
> **Missing evidence on the tariff:** when household peaks occur. A 6 kW spike at 7 am may add little to a 7 pm system peak, so the demand charge could penalise X without reducing the cost that matters.

### Retention Anchors

**Core primitives**

- **Amount:** what the commission allows the utility to collect.
- **Way of collecting:** the fixed, kWh, kW and time-based prices that divide it.
- **Winners-and-losers analysis:** old against new bills by group, then effects on the utility and future customers.

**Causal edges**

- Allowed amount → tariff → individual bills.
- Price → behaviour → peak → investment → future rate base → future allowed amount.
- Behaviour → actual collections, until decoupling or a rate reset corrects them.
- Investment earns a return → possible preference for building over saving.

**Boundary conditions**

- Gains and losses cancel only with unchanged usage, an unchanged amount and all customers counted.
- A peak price helps the network only if it shifts the peak that actually sizes equipment.
- A kWh total says nothing about timing; a household peak need not match the system peak.
- Levelized cost, battery MWh and a price schedule do not alone show reliability.

**Unaided prompt to carry forward:** *How much, collected how, from whom, what will they do, what gets built, and what evidence is missing?*
