## Anatomy of a Plant's Budget

**About the numbers:** every plant, price and filing in this unit is invented for practice. Definitions and real-world regulatory points are cited.

### Advance Organizer

Picture a utility asking its commission (the public body that approves its charges) to let it build a power plant. The request lists many costs. Your job is to sort every line into one of three buckets.

We need two earlier ideas first, because the buckets are built from them:

- **Costs, Choices and Incentives:** a fixed cost stays the same however much you produce, a variable cost grows with output, and marginal cost is the cost of one more unit.
- **Nameplate Megawatts and Capacity Factor:** nameplate capacity (MW) is the plant's rated maximum output, and capacity factor is the share of the maximum possible energy that it actually produces.

Start with something familiar, a car:

| Question | Car | Power plant |
| --- | --- | --- |
| What do you pay to **get** it? | Purchase price | Build the plant |
| What do you pay to **keep** it? | Yearly registration | Salaried staff |
| What do you pay to **use** it? | Petrol per km | Fuel per MWh |

**Where the analogy breaks:** you choose when to drive, but a wind or solar plant can only produce when the weather allows. Plant costs are also usually restated per unit of size or output, so that large and small plants can be compared.

> [!question] Entry Prediction  
> A solar proposal says "$900 per kW." A gas offer says "$45 per MWh." Which is cheaper? What would a plant still have to pay in a year when it produced nothing?

> [!check]- Answer & Why  
> You cannot tell which is cheaper. $900 per kW is a price for **size** (how big the machine is). $45 per MWh is a price for **energy** (how much it delivers). In a year with no output, the plant still pays to keep itself staffed and maintained, and whatever it owes for having been built. It burns no fuel.

### Chunked Structure & Dual Coding

The US Energy Information Administration (EIA) publishes plant cost tables with separate columns for overnight cost per kW, variable O&M per MWh, fixed O&M per kW-year, and heat rate. "O&M" means operations and maintenance. [eia](https://www.eia.gov/aeo/assumptions/pdf/elec_cost_perf.pdf)

| Bucket | Plain meaning | Unit | What sets the total |
| --- | --- | --- | --- |
| **Capital cost per kW** | Price to build, per kW of nameplate | $/kW | Size of plant |
| **Fixed yearly operating cost** | Yearly bill to keep it ready | $/kW-year | Size and years |
| **Fuel and variable cost per MWh** | Bill for each unit of electricity made | $/MWh | Energy produced |

- **Capital:** the initial investment divided by capacity. You may see "overnight cost," which leaves out interest during construction and other financing costs. [ucs](https://ucs.org/sites/default/files/2019-09/Appendix-Key-Assumptions-Levelized-Costs.pdf)
- **Fixed:** costs that stay fairly constant however much the plant is used, such as salaries and calendar-scheduled maintenance. [eia](https://www.eia.gov/renewable/workshop/gencosts/pdf/methodology_supplement.pdf)
- **Variable:** maintenance costs tied to actual operating hours, such as consumable items. [eia](https://www.eia.gov/renewable/workshop/gencosts/pdf/methodology_supplement.pdf)
- **Fuel:** heat rate multiplied by fuel price. Heat rate is the fuel energy needed for each unit of electricity. [eia](https://www.eia.gov/renewable/workshop/gencosts/pdf/methodology_supplement.pdf)

```mermaid
flowchart TD
  A["A cost line in the budget"] --> B{"Does the bill grow when the plant makes more electricity?"}
  B -- "Yes" --> C["Fuel and variable cost<br/>USD per MWh"]
  B -- "No" --> D{"Does it come back every year to keep the plant ready?"}
  D -- "Yes" --> E["Fixed yearly operating cost<br/>USD per kW-year"]
  D -- "No, it builds the plant" --> F["Capital cost<br/>USD per kW"]
```

#### Worked example: a gas plant filing

A utility's rate case (its formal request to the commission) proposes a **200 MW** gas plant:

| Line | Amount |
| --- | --- |
| Turbines, buildings, construction | $240 million |
| Staff salaries | $5 million per year |
| Calendar-scheduled inspections | $1 million per year |
| Heat rate | 7 GJ per MWh |
| Gas price | $6 per GJ |
| Parts worn out by running | $3 per MWh |

A GJ (gigajoule) is a billion joules of energy.

**Step 1. Put size in kW**, because the first two buckets are quoted per kW: $200\ \text{MW} = 200{,}000\ \text{kW}$.

**Step 2. Capital.** Only construction builds the plant:

$$
\frac{\$240{,}000{,}000}{200{,}000\ \text{kW}} = \$1{,}200/\text{kW}
$$

**Step 3. Fixed.** Salaries and calendar inspections return every year, whatever the output:

$$
\frac{\$6{,}000{,}000\ \text{per year}}{200{,}000\ \text{kW}} = \$30/\text{kW-year}
$$

**Step 4. Per MWh.** Convert fuel by canceling GJ, then add the running-related parts:

$$
7\ \frac{\text{GJ}}{\text{MWh}} \times \frac{\$6}{\text{GJ}} = \$42/\text{MWh}, \qquad \$42 + \$3 = \$45/\text{MWh}
$$

**Step 5. Sanity check with a year of running.** At a capacity factor of 0.5, output is $200 \times 8{,}760 \times 0.5 = 876{,}000$ MWh. Fuel and variable bills are $876{,}000 \times \$45 = \$39{,}420{,}000$. The fixed bill is still $6 million.

Do **not** add the $240 million to these yearly figures. It builds a plant that lasts many years, and spreading it over those years is the next unit's job.

#### Faded example: your turn

A 40 MW gas turbine costs $36 million to build. Staff cost $480,000 per year. Its heat rate is 10 GJ per MWh, gas is $6 per GJ, and parts worn by running cost $5 per MWh.

The first bucket is done for you: $\$36{,}000{,}000 \div 40{,}000\ \text{kW} = \$900/\text{kW}$.

> [!question] Faded steps  
> Find the fixed yearly cost and the per-MWh cost, with units. Then say in one sentence why each line belongs in its bucket.

> [!check]- Answer & Why  
> **Fixed:** $\$480{,}000 \div 40{,}000\ \text{kW} = \$12/\text{kW-year}$. Staff are paid each year whether the turbine runs or not.
>
> **Per MWh:** $10 \times \$6 = \$60$ for fuel, plus $5 for parts, giving $\$65/\text{MWh}$. Both bills grow with each extra MWh, so together they are this plant's marginal cost in this simple budget.
>
> If the units gave you trouble, redo Step 4 of the worked example and cross out GJ on paper.

### Discriminative Contrast

#### Twin 1: per kW and per MWh cannot be compared directly

A kW measures **how fast** a plant can deliver energy. A MWh measures **how much** energy it delivered. To get dollars, each price needs a different multiplier.

Take a 100 MW plant with capital cost $1,000/kW and running cost $30/MWh:

| Capacity factor | Capital (paid to build) | Running bill for one year |
| --- | --- | --- |
| 0.2 | $100,000,000 | $5,256,000 |
| 0.8 | $100,000,000 | $21,024,000 |

The same two price tags give different totals depending on use. No single conversion turns $/kW into $/MWh. You need to know the hours of output, and for capital, how to spread it across years.

#### Twin 2: "kW-year" and "kWh"

A kW-year *looks* like energy, because it is power multiplied by time. In a fixed cost it means something else: **a charge for each kW of plant, for each year you keep it**. A $30/kW-year bill is owed even if the plant produces zero kWh.

#### Twin 3: kind of cost versus a good decision

The buckets say how a bill behaves. They do not say the money was well spent. In traditional US rate-of-return regulation, capital investment earns the utility a return, while operating expenses are passed through to customers without one. The Regulatory Assistance Project, an advisory group on utility regulation, describes a resulting tendency to over-invest capital to increase profit. So do not assume this kind of regulation rewards getting a job done with less capital. [psc.sc.gov](https://psc.sc.gov/sites/psc/files/Documents/News/RAP%20Workshop%20Part%201.pdf)

One more limit: these three buckets describe **the plant's own bills**. They do not show what the rest of the grid must do or spend to keep supply reliable around that plant.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Sort a new filing  
> A 100 MW wind farm lists: towers, turbines and construction, $150 million; land rent, $2 million per year; salaried technicians, $2.5 million per year. No fuel or per-MWh charges are listed. Give all three buckets with units.

> [!check]- Answer & Why  
> **Capital:** $\$150{,}000{,}000 \div 100{,}000\ \text{kW} = \$1{,}500/\text{kW}$.
>
> **Fixed:** $\$4{,}500{,}000 \div 100{,}000\ \text{kW} = \$45/\text{kW-year}$. Rent and salaries do not depend on how windy the year is.
>
> **Per MWh:** $0 *as listed*. Wind has no fuel bill. A real filing could include running-related charges, so check for them.

> [!question] 2. Test a storage claim  
> "Our battery costs $300 per kWh, far cheaper than a gas turbine at $900 per kW." The battery is rated 50 MW and holds 200 MWh, and $300 per kWh covers the whole build. Is the claim sound?

> [!check]- Answer & Why  
> No. The units differ. The battery's kWh is **storage capacity** (the size of the container), not electricity delivered over its life. So $300/kWh is a capital cost.
>
> Total build cost: $200{,}000\ \text{kWh} \times \$300 = \$60{,}000{,}000$. Per kW of power rating: $\$60{,}000{,}000 \div 50{,}000\ \text{kW} = \$1{,}200/\text{kW}$, which is *higher* than $900/kW.
>
> Even this does not settle which project is better. The two do different jobs and have different later bills. A battery also has to be charged with electricity made elsewhere. That charging bill grows with use, so it belongs in the per-MWh bucket. The battery is not a tank of new fuel.

> [!question] 3. After a blackout  
> A post-mortem leads a utility to keep the 200 MW gas plant from the worked example available as backup. In one year it never runs, and assume it burns no fuel while waiting. Which bills does it have that year?

> [!check]- Answer & Why  
> Fuel and variable costs are zero, because it made no MWh. The fixed cost is still $200{,}000 \times \$30 = \$6{,}000{,}000$. The capital commitment does not disappear either. Being available costs money even when no energy is produced.
>
> The same logic applies when a solar farm is curtailed (told to reduce output): its build cost and yearly upkeep do not shrink with the lost MWh.

> [!question] 4. Read the incentive  
> Under traditional rate-of-return regulation, a utility can meet a need either by building equipment or by paying a yearly operating fee to an outside firm. Which choice adds to the investment it earns a return on? Does that prove it is the cheaper choice for customers?

> [!check]- Answer & Why  
> Building adds investment that earns a return. The operating fee is passed through without one. This gives the utility a reason to prefer building, but it proves **nothing** about which is cheaper for customers. That needs a comparison of the full costs of both options over time.

**Ready to move on?** Without looking back, explain the three buckets to someone else, then sort one bill from a machine you own. If "per kW" and "per kWh" still blur together, return to power versus energy before continuing, because the next calculation depends on it.

### Retention Anchors

- **Get it, keep it, use it** → $/kW, $/kW-year, $/MWh.
- **kW is size. kWh is amount.** Never compare their price tags directly.
- **kW-year in a budget:** one kW of plant kept for one year, not energy produced.
- **Fuel per MWh = heat rate × fuel price.** Cancel the units to check it.
- **Zero output** removes fuel and variable bills, not fixed or capital commitments.
- **Battery $/kWh of capacity** is a build price, not a price per kWh delivered.
- **Which bucket?** is a different question from **was it worth buying?**
