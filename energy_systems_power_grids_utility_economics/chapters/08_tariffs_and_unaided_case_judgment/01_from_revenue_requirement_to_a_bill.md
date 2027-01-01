## From Revenue Requirement to a Bill

### Advance Organizer

Riverbend Electric, a made-up utility used throughout this unit, files a **rate case**: a formal request to the commission to approve the money it collects and the prices it charges. The filing asks for $100 million a year. Later, an average household gets a monthly bill for about $47. This unit shows every step between those two numbers.

**Goal.** Split a yearly revenue requirement across groups of customers, turn each group's amount into prices, compute a bill, and check that the totals match.

**Prerequisite refreshers**

- **Percentages and shares (ch00.it03):** a share is a part divided by the whole, the shares of one whole add to 100%, and share × amount gives the part.
- **Revenue requirement (ch07.it04):** it is pass-through costs plus operating expense plus depreciation plus the allowed return, where the return is the weighted average cost of capital × rate base.

**New words**

| Term | Plain meaning |
| --- | --- |
| **Tariff** | The approved price list a customer is billed under |
| **Customer class** | A group of customers billed under the same kind of tariff, such as households |
| **Customer class allocation** | Splitting the revenue requirement among the classes |
| **Allocation key** | The yardstick used to split an amount, such as each class's share of kWh |
| **Fixed charge** | A set amount per bill, even if you use nothing |
| **Volumetric charge** | A price per kWh used |
| **Demand charge** | A price per kW of your highest power draw in the billing period |

**When the procedure applies:** whenever a filing or tariff proposal says how much money is needed and how it will be collected.

> [!question] Entry Prediction  
> A household uses 150 kWh this month. Fuel and bought-in power cost Riverbend $0.04 per kWh. Write down your guess for the bill, and your reason.

> [!check]- Answer & Why  
> Under the two household price lists worked out below, the bill is **$22.03** or **$30.95**. The tempting answer, 150 × $0.04 = **$6**, counts only fuel. The utility also has to recover the cost of plants, wires, meters, billing and an allowed return. Most of that money is owed whether or not this house uses one more kWh this month.

### Conceptual Why + Worked Example

#### Start with the filing

| Line in Riverbend's filing (one test year) | Amount |
| --- | --- |
| Fuel and purchased power (pass-through) | $40M |
| Operations and maintenance | $21M |
| Depreciation | $15M |
| Allowed return: 8% × $300M rate base | $24M |
| **Revenue requirement** | **$100M** |

This is a simplified filing with taxes left out. Notice that **a bill is not just fuel cost × kWh**. Fuel and purchased power are only $40M of the $100M.

A petrol pump charges price × liters. A power system is different because supply has to match demand at every instant. Equipment must already exist to meet the busiest hour, and meters and billing exist even for a house that uses nothing.

```mermaid
flowchart LR
  RR["Revenue requirement<br/>$100M a year"] --> P["1. Sort into cost pots<br/>energy, demand, customer"]
  P --> A["2. Allocate each pot<br/>to classes using a key"]
  A --> C["3. Set each class's charges<br/>so they add to its amount"]
  C --> B["4. Apply charges to<br/>one customer's usage"]
  B --> Bill["Bill"]
```

#### Step 1: Sort the money into pots

| Pot | What it holds | Allocation key | Amount |
| --- | --- | --- | --- |
| **Energy** | Fuel and purchased power | Share of yearly kWh | $40M |
| **Demand** | Plant and wire capacity for the busiest hours | Share of system peak | $48M |
| **Customer** | Meters, service connections, billing | Share of customer count | $12M |

The demand and customer pots together hold the $60M of operations, depreciation and return.

**Why pots?** Different kinds of spending are shared using different yardsticks. These yardsticks are **rules that people choose**. The utility proposes them, intervenors may contest them, and the commission approves them.

#### Step 2: Allocate each pot to the classes

"Share of system peak" means the fraction of the power drawn during the utility's busiest hour that came from that class.

| Class | Customers | Yearly sales | Power at system peak |
| --- | --- | --- | --- |
| Residential | 90,000 (90%) | 400 GWh (40%) | 100 MW (50%) |
| Commercial | 9,500 (9.5%) | 300 GWh (30%) | 60 MW (30%) |
| Industrial | 500 (0.5%) | 300 GWh (30%) | 40 MW (20%) |
| **Total** | **100,000** | **1,000 GWh** | **200 MW** |

Multiply each pot by the class's share of that pot's key:

| Class | Energy ($40M) | Demand ($48M) | Customer ($12M) | **Class amount** |
| --- | --- | --- | --- | --- |
| Residential | 16.00 | 24.00 | 10.80 | **$50.80M** |
| Commercial | 12.00 | 14.40 | 1.14 | **$27.54M** |
| Industrial | 12.00 | 9.60 | 0.06 | **$21.66M** |

**Check:** 50.80 + 27.54 + 21.66 = **$100M**. If the classes do not add to the revenue requirement, stop and find the error.

#### Step 3: Set household charges

Each tariff has to collect $50.8M from households in the test year. Choose the fixed charge first, then solve for the price per kWh:

$$
\text{price per kWh}=\frac{\text{class amount}-\text{fixed charge}\times\text{number of bills}}{\text{kWh sold}}
$$

There are 90,000 × 12 = **1,080,000** household bills a year.

|  | Tariff A | Tariff B |
| --- | --- | --- |
| Fixed charge per month | $5 | $20 |
| Collected by fixed charge | $5.4M | $21.6M |
| Left to collect | $45.4M | $29.2M |
| Divide by 400 million kWh | **$0.1135 per kWh** | **$0.0730 per kWh** |

**Why solve for the last price?** The class amount is already set. Once you pick one charge, the other has only one value that makes the total come out right.

#### Step 4: Compute bills

$$
\text{bill}=\text{fixed charge}+\text{price per kWh}\times\text{kWh used}
$$

| Monthly use | Fuel-only guess | Tariff A | Tariff B |
| --- | --- | --- | --- |
| 150 kWh | $6.00 | $22.03 | $30.95 |
| 370.4 kWh (average) | $14.81 | $47.04 | $47.04 |
| 800 kWh | $32.00 | $95.80 | $78.40 |

**Check:** $50.8M ÷ 1,080,000 bills = $47.04. The average household pays this under both tariffs, while other households' bills differ.

#### Step 5: Add a demand charge

Energy (kWh) is the **area** under a power-versus-time graph. Demand (kW) is its **height**. A demand charge uses the greatest height, called **billing demand**: the customer's own highest power draw in the month, commonly averaged over 15 or 30 minutes.

**Figure (svg_diagram): same energy, different peak**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 300" role="img" aria-label="(svg_diagram) Two daily power profiles with equal energy: a steady shop peaking at 10 kW and a spiky workshop peaking at 40 kW">  
<title>(svg_diagram) Same energy, different peak</title>  
<rect x="0" y="0" width="720" height="300" fill="`#ffffff`" />  
<path d="M50,240 L50,217.5 L94,217.5 L94,195 L270,195 L270,217.5 L314,217.5 L314,240 Z" fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="1.5" />  
<path d="M410,240 L410,231 L520,231 L520,60 L564,60 L564,231 L674,231 L674,240 Z" fill="`#fed7aa`" stroke="`#c2410c`" stroke-width="1.5" />  
<path d="M50,48 L50,240 L314,240 M410,48 L410,240 L674,240" fill="none" stroke="`#374151`" stroke-width="1" />  
<path d="M50,195 L314,195" fill="none" stroke="`#1d4ed8`" stroke-dasharray="5 4" />  
<path d="M410,60 L674,60" fill="none" stroke="`#c2410c`" stroke-dasharray="5 4" />  
<g font-family="sans-serif" font-size="13" fill="`#1f2937`">  
<text x="182" y="24" text-anchor="middle" font-weight="bold">Steady shop: 200 kWh a day</text>  
<text x="542" y="24" text-anchor="middle" font-weight="bold">Spiky workshop: 200 kWh a day</text>  
<text x="182" y="185" text-anchor="middle">peak 10 kW</text>  
<text x="572" y="78">peak 40 kW</text>  
<text x="44" y="44" text-anchor="end">kW</text>  
<text x="404" y="44" text-anchor="end">kW</text>  
<text x="44" y="64" text-anchor="end">40</text>  
<text x="44" y="199" text-anchor="end">10</text>  
<text x="44" y="244" text-anchor="end">0</text>  
<text x="404" y="64" text-anchor="end">40</text>  
<text x="404" y="199" text-anchor="end">10</text>  
<text x="404" y="244" text-anchor="end">0</text>  
<text x="50" y="258" text-anchor="middle">0</text>  
<text x="182" y="258" text-anchor="middle">12</text>  
<text x="314" y="258" text-anchor="middle">24</text>  
<text x="410" y="258" text-anchor="middle">0</text>  
<text x="542" y="258" text-anchor="middle">12</text>  
<text x="674" y="258" text-anchor="middle">24</text>  
<text x="182" y="282" text-anchor="middle">hour of day</text>  
<text x="542" y="282" text-anchor="middle">hour of day</text>  
</g>  
</svg>

Repeated for 30 days, each business uses 6,000 kWh a month.

Now price the commercial class ($27.54M, 9,500 × 12 = 114,000 bills, 300 GWh) two ways. The filing forecasts that all commercial billing demands, added over every customer and month, total **1,200,000 kW-months**. One kW-month is one kW of billing demand charged for one month.

|  | Tariff C | Tariff D |
| --- | --- | --- |
| Fixed charge per month | $30 → $3.42M | $30 → $3.42M |
| Demand charge per kW-month | none | $9 → $10.80M |
| Left for kWh charge | $24.12M | $13.32M |
| Price per kWh (÷ 300 million) | **$0.0804** | **$0.0444** |

The kWh price is lower in D because the demand charge now collects part of the class amount.

| Monthly bill | Tariff C | Tariff D |
| --- | --- | --- |
| Steady shop (10 kW) | 30 + 6,000 × 0.0804 = **$512.40** | 30 + 10 × 9 + 6,000 × 0.0444 = **$386.40** |
| Spiky workshop (40 kW) | 30 + 6,000 × 0.0804 = **$512.40** | 30 + 40 × 9 + 6,000 × 0.0444 = **$656.40** |

Tariff C sees only the area, so the two bills match. Tariff D also sees the height.

#### The whole procedure in one line

For each class, with all quantities covering the same year:

$$
\text{class amount}=F\times M+D\times K+r\times E
$$

Here $F$ is the fixed charge, $M$ the number of monthly bills, $D$ the demand charge, $K$ the billed kW-months, $r$ the price per kWh and $E$ the kWh sold. If there is no demand charge, $D=0$.

### Faded Example

Finish Riverbend's **industrial** class: 500 customers, 300 GWh a year, and a forecast 600,000 billed kW-months.

> [!question] Fill the blanks
>
> 1. **Allocate.** Energy: 30% × $40M = $12M. Demand: ____ × $48M = ____. Customer: ____ × $12M = ____. Class amount = ____.
> 2. **Set charges.** Fixed $110 per month and demand $10 per kW-month. Fixed revenue = ____. Demand revenue = ____. Price per kWh = ____.
> 3. **Bill** a factory using 50,000 kWh with a 100 kW billing demand: ____.
> 4. **Bill** a second factory with the same kWh but 200 kW: ____.

> [!check]- Answer & Why
>
> 1. Demand: 20% × $48M = **$9.6M**. Customer: 0.5% × $12M = **$0.06M**. Class amount = **$21.66M**. Each pot uses its own key, so the industrial class has three different shares.
> 2. There are 500 × 12 = 6,000 bills. Fixed revenue = **$0.66M**. Demand revenue = 600,000 × $10 = **$6M**. Price per kWh = (21.66 − 0.66 − 6) ÷ 300 = **$0.05**, with the money in millions of dollars and energy in millions of kWh.
> 3. 110 + 100 × 10 + 50,000 × 0.05 = **$3,610**. This customer has average use and average billing demand, so the bill equals $21.66M ÷ 6,000.
> 4. 110 + 200 × 10 + 50,000 × 0.05 = **$4,610**. The extra 100 kW adds $1,000 even though the energy is unchanged.

### Boundary Conditions & Failure Modes

#### 1. Class peak is not billed demand

The 60 MW commercial figure is the class's draw at **one shared hour**. Billing demand adds up **each customer's own** peak, and those happen at different times.

Mixing them up gives a wrong price. Dividing $10.8M by 60,000 kW × 12 months gives $15 per kW-month. Charging $15 on the 1,200,000 kW-months actually billed would collect $18M, which is $7.2M too much.

#### 2. Forecasts miss

The prices are solved using forecast sales. If household sales come in 5% (20 GWh) low:

|  | Tariff A | Tariff B |
| --- | --- | --- |
| Revenue lost | $2.27M | $1.46M |
| Fuel cost avoided (20 GWh × $0.04) | $0.80M | $0.80M |
| Shortfall | **$1.47M** | **$0.66M** |

This is the throughput incentive: with volumetric prices, the utility's earnings depend on selling kWh. Revenue decoupling counters it by later adjusting prices toward the approved revenue.

#### 3. The allocation key changes the class amounts

Suppose the demand pot were shared by yearly kWh instead of system peak. Residential would get 40% × $48M = $19.2M instead of $24M, making its amount $46.0M instead of $50.8M. Industrial would rise by the same $4.8M. The total stays $100M.

#### 4. New charges do not test whether spending was wise

Suppose Riverbend adds a $50M substation to rate base, depreciated evenly over 40 years. In the first year the revenue requirement rises by about $4M of return (8% × $50M) plus $1.25M of depreciation, or **$5.25M**. Every class price list must then be solved against the new, larger total.

Rate-of-return regulation **does not reward capital efficiency**. Adding to rate base adds return, which is the Averch–Johnson concern. The checks are prudence review, the used-and-useful test and comparison with non-wires alternatives.

#### 5. Real bills need more care

- A demand charge needs a meter that records power over short intervals.
- Real bills may carry taxes, surcharges or a minimum bill that this procedure leaves out.
- Rounding prices can leave the class total slightly over or under.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Hillcrest Power  
> **Filing:** pass-through $9M, operations $5M, depreciation $3M, rate base $50M, weighted average cost of capital 8%.
>
> **Pots:** energy holds the pass-through, customer holds $2M, and demand holds the rest.
>
| Class | Customers | Sales | Share of system peak |
| --- | --- | --- | --- |
| Households | 20,000 | 100 GWh | 60% |
| Businesses | 5,000 | 100 GWh | 40% |
>
> 1. Find the revenue requirement and each class amount.
> 2. For households, find the kWh price with a $10 fixed charge and with a $25 fixed charge. Bill 300 kWh under each.
> 3. For businesses, use a $30 fixed charge and a $6 demand charge, with 400,000 billed kW-months. Find the kWh price. Then bill two shops that each use 2,000 kWh, one peaking at 8 kW and one at 25 kW.

> [!check]- Answer & Why  
> **1.** Return = 8% × $50M = $4M. Revenue requirement = 9 + 5 + 3 + 4 = **$21M**. The demand pot is 21 − 9 − 2 = $10M.
>
| Class | Energy | Demand | Customer | Amount |
| --- | --- | --- | --- | --- |
| Households | 50% × 9 = 4.5 | 60% × 10 = 6.0 | 80% × 2 = 1.6 | **$12.1M** |
| Businesses | 50% × 9 = 4.5 | 40% × 10 = 4.0 | 20% × 2 = 0.4 | **$8.9M** |
>
> **2.** There are 240,000 household bills.
>
> - $10 fixed collects $2.4M, so the price is 9.7 ÷ 100 = **$0.097**. The bill is 10 + 29.10 = **$39.10**.
> - $25 fixed collects $6M, so the price is 6.1 ÷ 100 = **$0.061**. The bill is 25 + 18.30 = **$43.30**.
>
> **3.** There are 60,000 business bills. Fixed revenue is $1.8M and demand revenue is $2.4M. The price is (8.9 − 1.8 − 2.4) ÷ 100 = **$0.047**.
>
> - 8 kW shop: 30 + 48 + 94 = **$172**.
> - 25 kW shop: 30 + 150 + 94 = **$274**.
>
> **Why this works:** the pots rebuild the revenue requirement, the class amounts rebuild the $21M, and each tariff's prices are solved to rebuild its class amount.

> [!question] Transfer: two claims to judge  
> **(a)** An electric-vehicle charging station will be billed under Riverbend's Tariff D. It has four 150 kW chargers, all used at once at least once in the month, and delivers 6,000 kWh. The owner budgets $240, saying "fuel costs 4 cents a kWh." Compute the bill and the average cost per kWh.
>
> **(b)** A council member says: "A new solar farm has a levelized cost of $45 per MWh, so household power should cost 4.5 cents a kWh." What is wrong?

> [!check]- Answer & Why  
> **(a)** Billing demand is 4 × 150 = 600 kW. The bill is 30 + 600 × 9 + 6,000 × 0.0444 = **$5,696.40**, or about **$0.95 per kWh**. The demand charge is $5,400 of it. The estimate fails because it counts only fuel and ignores the high peak relative to the energy used. The same 6,000 kWh at a 10 kW peak cost $386.40.
>
> **(b)** Levelized cost of electricity (LCOE) is the average lifetime cost per MWh of **one generating project**. A bill has to recover the utility's **whole revenue requirement**, including wires, meters, billing, existing plants and allowed return. LCOE also does not show whether solar output arrives in the hours it is needed, or what firming (backup for low-output periods) and balancing will cost. To estimate the bill effect, work out how the project changes the revenue requirement, then repeat the allocation and charge steps.

### Retention Anchors

**Decision triggers**

- "The utility needs $X" → ask which pots, which keys and which classes.
- "The price is Y per kWh" → ask what fixed and demand charges come with it.
- "Highest draw", "kW" or "billing demand" → look for the peak, not the monthly total.

**Invariants**

- Revenue requirement = sum of the pots = sum of the class amounts.
- Each class amount = fixed revenue + demand revenue + kWh revenue, at forecast quantities.
- kWh is area on the load graph, and kW is height.

**Common error traps**

- Treating a bill as fuel cost × kWh, or as LCOE × kWh.
- Using a class's share of system peak as its total billed demand.
- Mixing monthly bills with yearly revenue without multiplying by 12.
- Mixing MW with kW, or GWh with kWh.
- Assuming that an allowed return rewards efficient use of capital.
