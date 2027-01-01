## Build the Revenue Requirement

### Advance Organizer

**Goal.** Given a utility's rate-case filing, calculate the total yearly revenue it may collect, code that calculation, and identify which dollars are profit.

**When this applies.** It applies to a regulated utility whose commission sets prices from its costs. A power company that simply sells into a market earns the market price instead.

**Refreshers**

- **Lists, loops and conditions:** a `for` loop visits each item in a list, and an `if` decides whether that item joins a running total.
- **Allowed return:** the weighted average cost of capital (WACC) blends the interest rate on borrowed money (**debt**) with the allowed return on owners' money (**equity**), weighted by their shares.

In **Inside the Filing** you sorted which assets enter **rate base**, the investment still unrecovered on which a return is allowed. This unit turns that number, plus the utility's costs, into the **requested revenue** you met in **A Rate-Case Filing**.

> [!question] Entry Prediction  
> A utility is financed half by debt at 5% and half by equity at 10%. Income tax is 25%. Compare two changes:
>
> 1. It spends $10 million more on fuel this year.
> 2. It puts a new $10 million substation into service, with a 40-year life.
>
> How much yearly **profit** does each one add?

> [!check]- Answer & Why
>
> 1. **Fuel: $0 of profit.** Customers repay the $10 million, and nothing is added on top.
> 2. **Substation: $0.50 million of profit**, from $10 million × 50% equity × 10%.
>
> Both are spending, but only the substation enters rate base. The tempting answer, "profit is a percentage added to every dollar spent," is wrong.

### Conceptual Why + Worked Example

#### Start with the filing

Riverton Power is a hypothetical utility. All its figures describe one forecast year, 2027.

| Filing line | $ million |
| --- | --- |
| Fuel and purchased power | 240 |
| Operation and maintenance (O&M): crews, tree trimming, billing | 110 |
| Depreciation for the year | 60 |
| Property and other non-income taxes | 15 |
| Plant in service, original cost | 2,000 |
| Accumulated depreciation (already repaid) | 800 |
| Generating unit still under construction | 150 |

It expects to sell 5,000,000 MWh. It is financed 50% by debt at 5% and 50% by equity at 10%, with a 25% income tax rate.

Three ideas organize this table.

**Test year.** This is the 12-month period used to measure costs, rate base and sales, chosen to represent conditions when the new prices will apply. It can be a forecast, as here, or a past year adjusted for known changes such as a signed wage increase. All inputs must describe the same period.

**Pass-through expense.** This is a cost that customers repay dollar for dollar, with no return added. Fuel and purchased power are the usual examples. They are often tracked separately, so the bill follows actual fuel cost between rate cases.

**Revenue requirement identity.** This is the sum that defines how much the utility needs to collect in the test year.

#### Why there are four terms

Revenue has to cover four claims:

1. **Suppliers and workers** must be paid: expenses, $E$.
2. **Investors' money used up this year** must be handed back: depreciation, $D$.
3. **Government** must be paid: taxes, $T$.
4. **Investors' money still tied up** has an opportunity cost: return, $r \times B$.

$$
RR = E + D + T + r \times B
$$

Here $RR$ is the revenue requirement, $r$ is the allowed return (WACC) and $B$ is rate base.

**Diagram: only the owners' share of the return is profit**

```mermaid
flowchart TD
    E["E: expenses<br/>pass-through fuel and O&M"] --> RR["Revenue requirement<br/>for the test year"]
    D["D: depreciation<br/>capital handed back"] --> RR
    B["B: rate base<br/>capital still tied up"] --> RB["Return: r times B"]
    RB --> RR
    RB --> INT["Lenders' share<br/>interest, a cost"]
    RB --> PR["Owners' share<br/>PROFIT"]
    PR --> TI["Income tax on profit"]
    TI --> T["T: all taxes"]
    OT["Property and other taxes"] --> T
    T --> RR
```

#### Work it in order

**Step 1: Expenses.**

$$
E = 240 + 110 = \$350\text{ million}
$$

*Why:* these are costs of running the system this year. They are recovered at cost.

**Step 2: Rate base.**

$$
B = 2{,}000 - 800 = \$1{,}200\text{ million}
$$

*Why:* investors have already recovered $800 million. The $150 million unfinished unit is left out because it is not yet used and useful.

**Step 3: Allowed return.**

$$
r = 0.50 \times 5\% + 0.50 \times 10\% = 7.5\%
$$

$$
r \times B = 0.075 \times 1{,}200 = \$90\text{ million}
$$

*Why:* this pays both kinds of investors. Lenders receive $1{,}200 \times 0.50 \times 0.05 = \$30$ million. Owners receive $1{,}200 \times 0.50 \times 0.10 = \$60$ million.

**Step 4: Taxes.** Owners need $60 million *after* income tax. Call the pre-tax amount $P$:

$$
P - 0.25P = 60 \quad\Rightarrow\quad P = \frac{60}{0.75} = 80
$$

Income tax is therefore $80 - 60 = \$20$ million, and $T = 15 + 20 = \$35$ million.

*Why:* without that extra $20 million, tax would cut the owners' return below the allowed 10%. Interest needs no such addition because this example treats it as tax-deductible. It also assumes tax depreciation matches the depreciation above.

**Step 5: Add.**

$$
RR = 350 + 60 + 35 + 90 = \$535\text{ million}
$$

**Step 6: Convert to an average price.**

$$
\frac{\$535{,}000{,}000}{5{,}000{,}000\text{ MWh}} = \$107/\text{MWh} = \$0.107/\text{kWh}
$$

This is an average over all sales, not any particular customer's price. If current prices average $98/MWh, they would collect $490 million. The request is $45 million more, about **9.2%**.

#### Check it by paying everyone out

| Payment from the $535 million | $ million | Left |
| --- | --- | --- |
| Fuel and purchased power | 240 | 295 |
| O&M | 110 | 185 |
| Depreciation | 60 | 125 |
| Other taxes | 15 | 110 |
| Interest | 30 | 80 |
| Income tax (25% of 80) | 20 | **60** |

The $60 million left is exactly 10\% on the owners' $600 million.

#### Code the same steps

```python
# Money is in $ millions per test year.
pass_through = [240]             # fuel and purchased power
other_expenses = [110]           # O&M
depreciation = 60
other_taxes = 15

# name, original cost, accumulated depreciation, status
plant_items = [
    ["existing plant",  2000, 800, "in service"],
    ["unfinished unit",  150,   0, "not in service"],
]

debt_share = 0.50
debt_rate = 0.05
equity_share = 0.50
equity_rate = 0.10
tax_rate = 0.25
sales_mwh = 5000000

expenses = 0
for cost in pass_through:        # repaid at cost
    expenses = expenses + cost
for cost in other_expenses:      # also no markup
    expenses = expenses + cost

rate_base = 0
for item in plant_items:
    if item[3] == "in service":  # positions count from 0
        rate_base = rate_base + item[1] - item[2]

allowed_return = debt_share * debt_rate + equity_share * equity_rate
return_dollars = allowed_return * rate_base
profit = rate_base * equity_share * equity_rate
income_tax = profit * tax_rate / (1 - tax_rate)
taxes = other_taxes + income_tax

revenue_requirement = expenses + depreciation + taxes + return_dollars
price = revenue_requirement * 1000000 / sales_mwh

# round(x, 1) keeps one decimal place
print("Rate base:", rate_base, "$ million")
print("Revenue requirement:", round(revenue_requirement, 1), "$ million per year")
print("Profit:", round(profit, 1), "$ million per year")
print("Average price:", round(price, 2), "$/MWh")
```

Printed result:

```plaintext
Rate base: 1200 $ million
Revenue requirement: 535.0 $ million per year
Profit: 60.0 $ million per year
Average price: 107.0 $/MWh
```

#### Which term creates profit?

Add $100 million to one line at a time. The new plant has a 40-year life and counts in full in the test year.

| Extra $100 million of | Change in revenue requirement | Change in profit |
| --- | --- | --- |
| Fuel | +100.0 | 0 |
| O&M | +100.0 | 0 |
| Plant in service | +11.7 | **+5.0** |
| Unfinished, excluded plant | 0 | 0 |

For plant, the $11.7 million is depreciation (2.5) + return (7.5) + income tax (1.7). Property tax is ignored here.

**Profit is the owners' share of $r \times B$.** It is not a markup on total spending.

This also means the identity does not by itself reward using capital efficiently. If two substations do the same job and both pass the prudence test, one costing $100 million yields $5 million of yearly profit at the start, while one costing $80 million yields $4 million. The costlier one also requires more investor money, but no term pays a bonus for saving it.

### Faded Example

> [!question] Complete the calculation  
> Delta Grid is a hypothetical utility. In the test year it has $180 million of purchased power, $70 million of O&M, $40 million of depreciation and $10 million of other taxes. Its plant in service cost $1,100 million, with $350 million already depreciated. A $100 million substation is unfinished. It is financed 60% by debt at 5% and 40% by equity at 10%. Income tax is 25%.
>
> Fill the five blanks, then calculate the outputs. Values such as `debt_share` are set from the facts above.
>
> 
>
```python
rate_base = 0
for item in plant_items:
    if item[3] == ________:                              # 1
        rate_base = rate_base + item[1] - item[2]

allowed_return = debt_share * debt_rate + ________       # 2
profit = rate_base * ________                            # 3
income_tax = profit * tax_rate / ________                # 4
revenue_requirement = expenses + depreciation + ________ # 5
```

> [!check]- Answer & Why
>
> 1. `"in service"`: the unfinished substation earns no return here.
> 2. `equity_share * equity_rate`: both sources of money belong in the blend.
> 3. `equity_share * equity_rate`: profit excludes the lenders' share.
> 4. `(1 - tax_rate)`: this finds the tax needed to leave the profit intact after tax.
> 5. `other_taxes + income_tax + allowed_return * rate_base`: these supply $T$ and $r \times B$.
>
| Quantity | Result |
| --- | --- |
| Rate base | $750 million |
| Allowed return | 7% |
| Return dollars | $52.5 million |
| Profit | $30 million |
| Income tax | $10 million |
| Revenue requirement | **$362.5 million** |
>
> $$
> RR = 250 + 40 + (10 + 10) + 52.5 = 362.5
> $$
>
> Check: the $52.5 million return is $22.5 million of interest plus $30 million of profit.

### Boundary Conditions & Failure Modes

| Situation | What can go wrong | What to check |
| --- | --- | --- |
| Test year is unrepresentative | Riverton sells 4.8 million MWh, so $107/MWh collects $513.6 million instead of $535 million. Some costs may also differ. | Recheck sales and costs together. |
| Inputs come from different years | Old sales combined with new costs give a distorted price. | Put every input on the same test-year basis. |
| An unusual one-time cost occurs | Treating a rare storm repair as normal can build it into prices year after year. | Ask whether it should be adjusted or recovered separately. |
| Actual spending differs from forecast | Realized profit differs from the calculated $60 million. | Treat allowed return as an opportunity, not a guarantee. |
| Fuel price spikes | Profit in the identity is unchanged, but bills can rise sharply. | Examine prudence and bill impact as well as profit. |
| Filing is more detailed | Rate base and taxes can include further additions and subtractions. | Read the commission's actual rules. |
| Utility is publicly or cooperatively owned | It may set revenue from cash needs instead of this return formula. | Identify the method before calculating. |

**A revenue requirement is not LCOE.** Levelized cost of electricity (LCOE) spreads one project's lifetime cost over its output. A revenue requirement totals one utility's recoverable cost for a test year, including existing assets. Neither alone proves that a new project is the lowest-cost choice for the whole system.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Build it from a filing  
> Northgate Electric reports these test-year figures, in $ millions: fuel 300, O&M 150, depreciation 90, other taxes 20, plant in service at original cost 2,800, accumulated depreciation 1,000, and unfinished plant 400. It is financed 50% by debt at 6% and 50% by equity at 10%. Income tax is 25%, and sales are 8,000,000 MWh.
>
> Find the revenue requirement, profit and average price. Then judge this claim: "If fuel costs rise 10%, our profit rises too."

> [!check]- Answer & Why
>
> - Rate base: $2{,}800 - 1{,}000 = 1{,}800$. Unfinished plant is excluded.
> - Allowed return: $0.5 \times 6\% + 0.5 \times 10\% = 8\%$, giving $144 million.
> - Profit: $1{,}800 \times 0.5 \times 0.10 = \$90$ million.
> - Income tax: $90 \times 0.25 / 0.75 = \$30$ million.
> - Revenue requirement: $(300 + 150) + 90 + (20 + 30) + 144 = \$734$ million.
> - Average price: $734 / 8 = \$91.75$/MWh.
>
> The claim is false. A 10% fuel increase adds $30 million to the revenue requirement, bringing it to $764 million. Profit stays at $90 million because fuel is outside rate base.

> [!question] 2. Transfer: a battery proposal  
> A utility proposes a $120 million, 100 MW / 400 MWh battery with a 15-year life. It delivers 400 MWh in each of 300 yearly cycles. Round-trip efficiency is 80\%, charging energy costs $40/MWh, and O&M is $1 million a year. Use a 50/50 mix of debt at 5\% and equity at 10\%, 25\% income tax, and no other taxes. Count the full $120 million in test-year rate base.
>
> The proposal says: "The battery holds electricity like a fuel tank, and we earn a margin on the energy we put in."
>
> Find the added revenue requirement and profit, assess the claim, and say what else you need to judge the effect on bills.

> [!check]- Answer & Why  
> **Energy.** It delivers $400 \times 300 = 120{,}000$ MWh. It must buy $120{,}000 / 0.80 = 150{,}000$ MWh, so 30,000 MWh is lost.
>
| Term | $ million per year |
| --- | --- |
| Charging energy (pass-through) | 6.0 |
| O&M | 1.0 |
| Depreciation, 120 / 15 | 8.0 |
| Income tax | 2.0 |
| Return, 7.5% × 120 | 9.0 |
| **Added revenue requirement** | **26.0** |
>
> **Profit** is $120 \times 0.5 \times 0.10 = \$6$ million. It comes from the battery's place in rate base, not from a margin on charging energy.
>
> **The fuel-tank claim is misleading.** The battery converts and stores energy, and returns less than it takes. It creates no energy, holds only 400 MWh per full cycle, and needs recharging.
>
> **Bill effect.** You need the costs the battery avoids. For example, if its output replaces 120,000 MWh of peak generation costing $150/MWh, the saving is $18 million and the net increase is $26 - 18 = \$8$ million. Also check other avoided costs, reliability value, performance over its life and alternative projects. The $26 million alone is not the net system cost.

### Retention Anchors

**Decision triggers**

- "What may the utility collect?" Build $E + D + T + r \times B$.
- "How much is profit?" Calculate rate base × equity share × allowed equity return.
- "Does this spending earn a return?" Check whether it enters rate base.
- "Is this the effect on bills?" Subtract the costs the proposal avoids.

**Invariants**

- All inputs describe the same test year.
- Return dollars = interest + profit, under the simplified financing used here.
- A pass-through expense carries no markup.
- Revenue minus every cost, including interest and taxes, leaves the planned profit.

**Error traps**

| Trap | Correction |
| --- | --- |
| Apply the return to fuel or O&M | Apply it to rate base. |
| Add a plant's whole price to expenses | Put eligible investment in rate base and recover it through depreciation. |
| Call all of $r \times B$ profit | Remove the lenders' interest. |
| Add interest again as an expense | It is already inside $r \times B$. |
| Forget tax on the owners' return | Add the extra amount needed to leave that return after tax. |
| Treat allowed profit as guaranteed | Actual sales and costs can differ from the test year. |
