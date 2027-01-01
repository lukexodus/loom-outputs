## Derive and Code LCOE

### Advance Organizer

A utility files a **rate case**, asking its commission to let it charge customers for a new plant. One exhibit lists what each option costs to build. Customers, though, pay for energy delivered year after year. This unit turns the first kind of number into the second.

**Goal.** Build the cost per MWh of a proposed plant from its yearly cost and yearly output, code it, and predict which input moves it most.

**What you bring**

- **Level payments:** a sum borrowed today can be repaid in equal yearly amounts that cover both interest and principal.
- **Stepping in code:** a `for` loop repeats the same calculation for each value in a list, and `if` chooses what to do.
- **Plant budget:** a plant has a one-time capital cost per kW, a fixed yearly cost per kW, and a fuel and variable cost per MWh.
- **Capacity factor (CF):** actual yearly energy divided by the energy from running at full nameplate power all year (8,760 hours).

**When to use this procedure:** to estimate what a plant must receive per MWh, on average, to repay its own costs. It does **not** tell you what the whole grid will cost.

> [!question] Entry Prediction  
> A filing shows two options. A gas turbine, to be run only in busy hours, costs $800 per kW to build. A solar farm costs $1,100 per kW. A commissioner says, "The turbine is cheaper, so its electricity is cheaper."
>
> Is that right? What else would you need to know?

> [!check]- Answer & Why  
> It does not follow. $800 per **kW** buys the *ability* to produce power. A bill charges for **MWh**, which is energy. To get from one to the other you need the repayment terms (interest rate and years), the fixed yearly cost, the fuel cost, and how many MWh each kW produces in a year. In the worked example below, the cheaper-to-build turbine ends up about three times as expensive per MWh.

### Conceptual Why + Worked Example

#### Why it works: find the one price that breaks even

Ask: **what constant price per MWh would exactly repay everything, interest included?** That price is the **levelized cost of electricity (LCOE)**. "Levelized" means one level number stands in for a lifetime of costs.

Take a plant with up-front cost $K$, fixed yearly cost $F$, variable cost $v$ per MWh, yearly energy $E$, interest rate $r$ and life $n$ years. Money arriving later is worth less today, so compare present values. A steady $1 per year for $n$ years has a present value we can call $S$. At a price $p$:

$$
\underbrace{pE \cdot S}_{\text{revenue today}} = \underbrace{K}_{\text{build}} + \underbrace{(F + vE)\cdot S}_{\text{running costs today}}
$$

Divide every term by $S$:

$$
pE = \frac{K}{S} + F + vE
$$

The term $K/S$ is the **annualized capital cost**: the level yearly payment that repays the build. It equals $K \times \text{CRF}$, where the **capital recovery factor** (the level-payment multiplier) is

$$
\text{CRF} = \frac{1}{S} = \frac{r}{1-(1+r)^{-n}}
$$

Solve for $p$. Working per kW of nameplate, one kW produces $8.76 \times \text{CF}$ MWh a year:

$$
\boxed{\text{LCOE} = \frac{K \cdot \text{CRF} + F}{8.76 \times \text{CF}} + v}
$$

Units check: ($ per kW-year) ÷ (MWh per kW-year) = $ per MWh.

```mermaid
flowchart LR
  K["Capital cost, paid once"] --> A["Annualized capital cost"]
  R["Interest rate and life"] --> A
  A --> Y["Yearly cost per kW"]
  F["Fixed yearly cost"] --> Y
  C["Capacity factor"] --> E["Yearly MWh per kW"]
  Y --> D["Yearly cost divided by yearly MWh"]
  E --> D
  D --> L["LCOE"]
  V["Fuel and variable cost per MWh"] --> L
```

#### Worked example: the filing's two plants

These are made-up teaching values, not market quotes. Both plants use 8% interest over 25 years.

| Step | Why we do it | Solar farm | Gas turbine |
| --- | --- | --- | --- |
| Capital cost $K$ | One-time spend | $1,100/kW | $800/kW |
| CRF | Turns once into yearly | 0.09368 | 0.09368 |
| $K \times$ CRF | Annualized capital cost | $103.05 | $74.94 |
| Add $F$ | Owed even if idle | $103.05 + $20 = $123.05 | $74.94 + $20 = $94.94 |
| CF | How hard each kW works | 0.25 | 0.12 |
| $8.76 \times$ CF | Yearly MWh per kW | 2.190 | 1.051 |
| Divide | Spread yearly cost over MWh | $56.19 | $90.32 |
| Add $v$ | Paid on every MWh | + $0 | + $90 |
| **LCOE** |  | **$56/MWh** | **$180/MWh** |

So **"cheapest to build means lowest LCOE" is false**. The turbine costs less to build, but it spreads its yearly cost over fewer than half as many MWh and then pays for fuel on each one.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 310" width="100%" style="max-width:440px" role="img" aria-label="Stacked bars. Solar totals 56 USD per MWh, mostly capital. Gas turbine totals 180 USD per MWh, split among capital, fixed cost and fuel.">  
 <title>LCOE composition (svg_diagram)</title>  
 <text x="220" y="20" text-anchor="middle" font-size="14" fill="currentColor">What each MWh cost is made of (svg_diagram)</text>  
 <line x1="50" y1="250" x2="390" y2="250" stroke="currentColor" />  
 <rect x="90" y="198.2" width="80" height="51.8" fill="`#4C78A8`" />  
 <rect x="90" y="188.2" width="80" height="10" fill="`#9D9D9D`" />  
 <text x="130" y="180" text-anchor="middle" font-size="13" fill="currentColor">USD 56</text>  
 <rect x="260" y="171.6" width="80" height="78.4" fill="`#4C78A8`" />  
 <rect x="260" y="150.7" width="80" height="20.9" fill="`#9D9D9D`" />  
 <rect x="260" y="51.7" width="80" height="99" fill="`#F58518`" />  
 <text x="300" y="43" text-anchor="middle" font-size="13" fill="currentColor">USD 180</text>  
 <text x="130" y="268" text-anchor="middle" font-size="13" fill="currentColor">Solar farm</text>  
 <text x="300" y="268" text-anchor="middle" font-size="13" fill="currentColor">Gas turbine</text>  
 <rect x="55" y="288" width="12" height="12" fill="`#4C78A8`" />  
 <text x="73" y="299" font-size="12" fill="currentColor">Capital</text>  
 <rect x="155" y="288" width="12" height="12" fill="`#9D9D9D`" />  
 <text x="173" y="299" font-size="12" fill="currentColor">Fixed yearly</text>  
 <rect x="285" y="288" width="12" height="12" fill="`#F58518`" />  
 <text x="303" y="299" font-size="12" fill="currentColor">Fuel and variable</text>  
</svg>

#### Code it

```python
capex = 1100      # USD per kW, paid once
fixed = 20        # USD per kW per year
variable = 0      # USD per MWh
cf = 0.25         # capacity factor as a fraction
rate = 0.08       # yearly interest rate as a fraction
years = 25        # repayment life

if rate == 0:
    crf = 1 / years                               # no interest: equal slices
else:
    crf = rate / (1 - (1 + rate) ** -years)       # ** means "to the power of"

annual_capital = capex * crf                      # USD per kW-year
mwh = 8760 * cf / 1000                            # MWh per kW-year
lcoe = (annual_capital + fixed) / mwh + variable

print("LCOE:", round(lcoe, 2), "USD per MWh")     # round keeps 2 decimals
```

Output: `LCOE: 56.19 USD per MWh`

#### Sensitivity: move one input, watch the answer

**Sensitivity** is how much the result changes when one input changes and the others stay put. Add this below the code above:

```python
for test_cf in [0.20, 0.25, 0.30]:
    result = (capex * crf + fixed) / (8.76 * test_cf) + variable
    print("CF", test_cf, "gives", round(result, 2), "USD per MWh")

for test_rate in [0.05, 0.08, 0.10]:
    test_crf = test_rate / (1 - (1 + test_rate) ** -years)
    result = (capex * test_crf + fixed) / mwh + variable
    print("Rate", test_rate, "gives", round(result, 2), "USD per MWh")
```

| Capacity factor (at 8%) | LCOE |  | Interest rate (at CF 0.25) | LCOE |
| --- | --- | --- | --- | --- |
| 0.20 | $70.23 |  | 5\% | $44.77 |
| 0.25 | $56.19 |  | 8\% | $56.19 |
| 0.30 | $46.82 |  | 10\% | $64.47 |

The same solar equipment ranges from about $45 to $70 in these tests. **LCOE is not a fixed property of a technology.** It belongs to a particular project: its site, its financing and how it is run.

Now compare inputs for both plants, making each one 20% worse:

| One change at a time | Solar rise | Gas turbine rise |
| --- | --- | --- |
| CF 20% lower | **+$14.0** | **+$22.6** |
| Capital cost 20% higher | +$9.4 | +$14.3 |
| Interest rate 8% → 9.6% | +$6.6 | +$10.0 |
| Fuel and variable 20% higher | $0 | +$18.0 |

**Why CF leads here:** it sits in the denominator. A 20% drop multiplies the capital and fixed portion by $1/0.8 = 1.25$, a 25% rise.

This ranking depends on the size of change you test. In a real case, use a believable range for each input. A fuel price that could double deserves a wider test than 20%.

### Faded Example

The filing adds a **combined-cycle** gas plant (a gas turbine whose hot exhaust also drives a steam turbine). It has $K = 1{,}200$, $F = 30$, $v = 40$, CF $= 0.60$, at 8% over 25 years.

> [!question] Fill the missing steps  
> First predict: which input, made 20% worse, will raise LCOE most? Then fill the blanks and test your prediction.
>
> 
>
```python
capex = 1200
fixed = 30
variable = 40
cf = 0.60
rate = 0.08
years = 25

crf = ______              # step 1
annual_capital = ______   # step 2
mwh = ______              # step 3
lcoe = ______             # step 4
print("LCOE:", round(lcoe, 2), "USD per MWh")
```

> [!check]- Answer & Why
>
> 
>
```python
crf = rate / (1 - (1 + rate) ** -years)   # 0.09368
annual_capital = capex * crf              # 112.41
mwh = 8760 * cf / 1000                    # 5.256
lcoe = (annual_capital + fixed) / mwh + variable
```
>
> $\text{LCOE} = (112.41 + 30)/5.256 + 40 = 27.10 + 40 = \$67.10$ per MWh.
>
| 20% worse | Rise |
| --- | --- |
| Fuel and variable | **+$8.0** |
| Capacity factor | +$6.8 |
| Capital cost | +$4.3 |
| Interest rate | +$3.0 |
>
> **Why:** fuel and variable cost is $40 of the $67, about 60%. This plant runs many hours, so its capital is already spread thinly and fuel is the biggest lever. The turbine also burns gas, but it runs so little that CF mattered more. "Gas plant" alone does not tell you the answer.

### Boundary Conditions & Failure Modes

#### When the arithmetic breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Output or costs change year to year | One yearly $E$ no longer exists | Divide the present value of all costs by the present value of all MWh |
| Some output is curtailed | Planned MWh overstates delivered MWh | Use delivered MWh |
| CF near zero | LCOE becomes enormous | Question whether cost per MWh suits a rarely used backup |
| Inflation handled inconsistently | Costs and interest rate do not match | With costs in today's money, use an inflation-removed rate |
| Taxes, subsidies, interest during construction | The simple formula omits them | State them as missing or add them explicitly |

#### LCOE is not the cost of the whole grid

LCOE treats a noon MWh and a 7 p.m. MWh as identical. On a duck-curve day they are not: solar may be curtailed at noon while other sources must ramp up steeply at dusk. The formula also says nothing about whether a plant can be called on when needed, whether power lines can carry its output, or what reserves cover its sudden loss. After a blackout, a low LCOE cannot tell you what tripped or which defense failed.

#### Electricity does not sit in a pile

A coal plant can keep fuel outdoors for later. A solar farm's electricity cannot wait that way. It must be used as it is produced or converted into another form by separate storage equipment. That equipment has its own capital cost, power limit, energy limit and losses. None of these are in the solar LCOE above.

#### A regulated utility may not favor the cheapest capital

In a typical rate-of-return system, the commission lets the utility earn a yearly percentage on its approved investment, called the **rate base**.

> [!question] Which would the shareholders prefer?  
> A local need can be met by a $90 million substation or a $30 million program that trims demand. The utility may earn 9% a year on approved investment. The program's cost is passed to bills with no return. Assume 9% is more than the money actually costs the utility.

> [!check]- Answer & Why  
> The substation adds $90 million to the rate base, worth about $0.09 \times 90 = \$8.1$ million in first-year return, part of which pays for the money itself. The program earns nothing. Shareholders therefore have an **incentive** to prefer the substation, even if the program would cost customers less. Rate-of-return regulation does not by itself reward using less capital. Commissions can push back by refusing imprudent spending or by changing what earns a reward.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: does the ranking survive?
>
|  | Nuclear | Combined-cycle gas |
| --- | --- | --- |
| Capital cost per kW | $6,000 | $1,200 |
| Fixed cost per kW-year | $130 | $30 |
| Fuel and variable per MWh | $12 | $50 |
| Capacity factor | 0.90 | 0.60 |
| Life | 40 years | 25 years |
>
> 1. Find both LCOEs at 4% interest and at 10%.
> 2. Explain any change in ranking.
> 3. At 4%, nuclear's CF slips to 0.75. Which is cheaper now?

> [!check]- Answer & Why  
> **1.**
>
| Interest | Nuclear CRF | Nuclear LCOE | Gas CRF | Gas LCOE |
| --- | --- | --- | --- | --- |
| 4% | 0.05052 | $(303.14+130)/7.884+12 = \$66.94$ | 0.06401 | $(76.81+30)/5.256+50 = \$70.32$ |
| 10% | 0.10226 | $(613.56+130)/7.884+12 = \$106.31$ | 0.11017 | $(132.20+30)/5.256+50 = \$80.86$ |
>
> **2.** Nuclear is cheaper at 4% and gas is cheaper at 10%. Nuclear rises about $39 and gas about $11, because far more of nuclear's cost is up-front capital that interest acts on.
>
> **3.** Yearly MWh falls to $8.76 \times 0.75 = 6.57$, so nuclear is $433.14/6.57 + 12 = \$77.93$. Gas, at $70.32, is now cheaper. The capital payment did not shrink when output did.

> [!question] Transfer: a curtailment chart and a sales claim  
> A spring-day chart shows midday solar curtailment, followed by a steep evening rise in net load. A developer says: "Our solar costs $56 per MWh. It is the cheapest way to cover the evening, because we can store it like fuel."
>
> The $56 assumes CF 0.25. You expect 12% of the available yearly output to be curtailed.
>
> 1. What is the LCOE per delivered MWh, before adding any storage?
> 2. With 85% round-trip efficiency, how much solar energy must go into storage to get 100 MWh back?
> 3. What is wrong with the claim?

> [!check]- Answer & Why  
> **1.** Delivered CF is $0.25 \times 0.88 = 0.22$, so LCOE is $123.05/(8.76 \times 0.22) = \$63.85$. With no variable cost, this equals $56.19/0.88$. Losing MWh leaves the yearly cost unchanged.
>
> **2.** $100/0.85 = 117.6$ MWh.
>
> **3.** The $56 pays for no storage equipment and no conversion losses, and it says nothing about delivery in the evening. Storage also needs enough power (MW) and energy (MWh), and must be charged beforehand. Storing curtailed energy might be useful, but this figure cannot show that the combination is cheapest.

### Retention Anchors

**Decision triggers**

- A comparison in $ per kW: ask for CF, interest rate, life, fixed cost and fuel cost before ranking.
- "Technology X costs Y per MWh": ask which CF, which financing and whether the MWh are delivered.
- A claim about reliability or evenings: LCOE alone cannot settle it.

**Invariants**

- LCOE = yearly cost ÷ yearly MWh, with capital converted to a yearly payment first.
- Lower CF raises the capital and fixed portion by the factor old CF ÷ new CF. It leaves the per-MWh variable cost unchanged.
- Heavy up-front capital means strong exposure to interest rate and CF. Many running hours with costly fuel means strong exposure to fuel price.

**Error traps**

- Adding $ per kW directly to $ per MWh.
- Typing 8 instead of 0.08, or 25 instead of 0.25.
- Using 8,760 MWh per kW. The correct full-output figure is 8.76 MWh per kW.
- Calling the lowest build cost, or the lowest LCOE, the cheapest grid.
