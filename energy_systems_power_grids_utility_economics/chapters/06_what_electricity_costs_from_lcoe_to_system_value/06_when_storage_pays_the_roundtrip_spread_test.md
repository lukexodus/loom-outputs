## When Storage Pays: The Round-Trip Spread Test

### Advance Organizer

On a sunny spring afternoon, solar farms can produce more than the grid can use. Prices sag and some output is curtailed. A few hours later the sun sets, demand is still high, and prices climb. This is the duck curve turned into money.

A developer brings you a pitch: *"Our battery buys at $30 at midday and sells at $90 in the evening. That's $60 of profit on every megawatt-hour."*

**Goal:** find the lowest selling price that covers charging, losses, wear and the cost of owning the equipment, then test the forecast against it.

**What you already have:**

- **Code a State-of-Charge Bookkeeper:** you tracked stored energy hour by hour and saw that less comes out than went in.
- **Prices by Hour and Place:** the price of a megawatt-hour (MWh) changes with time and location, and can fall below zero.
- **You Cannot Tank Electricity:** a tank of diesel hands back the diesel you poured in, but electricity storage converts energy to another form and back, losing some on the way.

**When this applies:** any claim that a store of energy makes money, or saves money, by buying at one time and selling at another.

> [!question] Entry Prediction  
> A battery buys at $40/MWh and sells at $55/MWh. Its round-trip efficiency is 80%. Each MWh it delivers also uses up $10 worth of battery life. Does it make or lose money on each delivered MWh, and how much?

> [!check]- Answer & Why  
> **It loses $5.** To deliver 1 MWh it must buy $1/0.80 = 1.25$ MWh, costing $50. Adding $10 of wear gives $60, which is more than the $55 it earns.
>
> The visible $15 gap between the prices was not profit. Losses took $10 of it, and wear cost another $10.

### Conceptual Why + Worked Example

#### Three new words

- **Arbitrage** means buying when something is cheap and selling when it is dear. The **arbitrage spread** is the selling price minus the buying price.
- **Wear cost** is the value of the battery life used up in delivering 1 MWh. Cells that are charged and emptied many times eventually need replacing.
- The **break-even selling price** is the price at which you neither gain nor lose, after losses and the other costs you are counting.

#### The case

All figures here are invented for teaching.

| Item | Value |
| --- | --- |
| Power rating and energy delivered per full cycle | 100 MW, 400 MWh |
| Round-trip efficiency (grid meter in to grid meter out) | 85% |
| Midday buying price | $30/MWh |
| Forecast evening selling price | $90/MWh |
| Wear cost (replacing the cells) | $20 per delivered MWh |
| Full cycles per year | 300 |
| Yearly loan payment plus fixed operating cost, **excluding cells** | $6,000,000 |

#### Step 1: Price the energy you must buy

To sell 1 MWh, you have to buy more than 1 MWh:

$$
\frac{1}{0.85} = 1.176\ \text{MWh bought}, \qquad \frac{30}{0.85} = 35.29
$$

So each delivered MWh carries **$35.29** of charging cost.

*Why divide?* The 85% applies to what you **bought**: bought × 0.85 = sold. Solving for the amount bought means dividing. Adding 15% to the price gives $34.50, which is too low.

#### Step 2: Add wear to get the cycling floor

$$
35.29 + 20 = 55.29
$$

*Why:* charging cost and wear happen only if you cycle. They are the battery's **marginal cost**. Selling below **$55.29** loses money compared with sitting still.

#### Step 3: Spread the fixed cost over the MWh delivered

The battery delivers $400 \times 300 = 120{,}000$ MWh a year.

$$
\frac{6{,}000{,}000}{120{,}000} = 50
$$

*Why:* the $6 million is owed whether the battery cycles or not. To justify **building** it, the sales over a year must cover that too.

#### Step 4: Compare the forecast with both floors

$$
55.29 + 50 = 105.29
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Stacked bar of charging 30, losses 5.29, wear 20 and fixed cost 50 totalling 105.29, compared with a forecast price of 90, leaving a shortfall of 15.29">  
 <title>(svg_diagram) Minimum selling price compared with the forecast</title>  
 <text x="10" y="20" font-size="14" font-weight="bold" fill="currentColor">Price floor vs. forecast, USD per delivered MWh (svg_diagram)</text>  
 <text x="10" y="87" font-size="13" fill="currentColor">Needed to build</text>  
 <rect x="150" y="65" width="135" height="34" fill="`#2f6f9f`" />  
 <text x="217" y="87" font-size="12" fill="`#ffffff`" text-anchor="middle">charging 30.00</text>  
 <rect x="285" y="65" width="24" height="34" fill="`#b5541c`" />  
 <line x1="297" y1="65" x2="297" y2="52" stroke="currentColor" />  
 <text x="297" y="47" font-size="12" fill="currentColor" text-anchor="middle">losses 5.29</text>  
 <rect x="309" y="65" width="90" height="34" fill="`#7a5195`" />  
 <text x="354" y="87" font-size="12" fill="`#ffffff`" text-anchor="middle">wear 20.00</text>  
 <rect x="399" y="65" width="225" height="34" fill="`#555f6b`" />  
 <text x="511" y="87" font-size="12" fill="`#ffffff`" text-anchor="middle">fixed 50.00</text>  
 <text x="630" y="87" font-size="12" fill="currentColor">105.29</text>  
 <line x1="399" y1="99" x2="399" y2="120" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="399" y="135" font-size="12" fill="currentColor" text-anchor="middle">55.29: floor for cycling today</text>  
 <text x="10" y="177" font-size="13" fill="currentColor">Forecast</text>  
 <rect x="150" y="155" width="405" height="34" fill="`#3d7d4f`" />  
 <text x="352" y="177" font-size="12" fill="`#ffffff`" text-anchor="middle">evening price 90.00</text>  
 <line x1="624" y1="99" x2="624" y2="206" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="555" y1="189" x2="555" y2="206" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="555" y1="200" x2="624" y2="200" stroke="currentColor" />  
 <text x="589" y="220" font-size="12" fill="currentColor" text-anchor="middle">short 15.29</text>  
</svg>

**Verdict:** the built battery *should cycle*, because $90 beats $55.29. But arbitrage alone *does not pay for building it*, because $90 is below $105.29.

|  | Developer's claim | After the test |
| --- | --- | --- |
| Gain per delivered MWh | $60 | $90 − $105.29 = **−$15.29** |
| Gain per year | $7.2 million | **−$1.84 million** |

In symbols, with buying price $P_{buy}$, round-trip efficiency $\eta$, wear $w$, yearly fixed cost $F$ and yearly delivered energy $E$:

$$
\text{cycling floor} = \frac{P_{buy}}{\eta} + w \qquad\qquad \text{building floor} = \frac{P_{buy}}{\eta} + w + \frac{F}{E}
$$

This also shows what a solar farm's levelized cost leaves out: it says nothing about the cost of moving midday output into the evening.

#### Step 5: Check other income without counting equipment twice

**Stacked revenue sources** are several kinds of income earned by the same equipment. Here the developer adds a reserve fee, which is payment from the system operator for standing ready.

- The offer is $10 per MW for each hour held ready, on 25 MW: $25 \times 8{,}760 \times 10 = $ **$2,190,000** a year.
- The operator's rule in this example is that 4 hours of energy must stay stored behind each reserve MW. That locks up **100 MWh**.
- Only 300 MWh is left to trade, so yearly deliveries fall to 90,000 MWh. Assume reserve calls are rare enough to ignore.

| Yearly tally | Double-counted | Correct |
| --- | --- | --- |
| Arbitrage margin above $55.29 | $4.16 million (400 MWh) | $3.12 million (300 MWh) |
| Reserve fee | $2.19 million | $2.19 million |
| Total | $6.35 million | $5.31 million |
| Compared with $6 million fixed cost | "Profitable" | **Short $0.69 million** |

*Why:* energy held for an emergency cannot also be sold tonight. The arbitrage you give up is an **opportunity cost** of the reserve fee. Stacking helps here, but the double count flips the verdict.

#### Testing a forecast day by day

A yearly forecast hides bad days. This short loop, like your state-of-charge bookkeeper, cycles only when it pays. It applies the original setup, with all 400 MWh trading.

```python
evening_prices = [90, 48, 120, 55, 70]   # USD per MWh, five days
floor = 30 / 0.85 + 20                   # cycling floor
total = 0
for sell in evening_prices:
    if sell > floor:
        total = total + (sell - floor) * 400
print(round(total), "USD of margin above running cost")
```

It prints `45647 USD of margin above running cost`. The $55 day looks like a $25 spread over the $30 buying price, yet the battery should stay idle.

```mermaid
flowchart TD
    A["Buying price divided by round-trip efficiency"] --> B["Add wear: cycling floor"]
    B --> C{"Today's selling price above it?"}
    C -->|No| D["Stay idle"]
    C -->|Yes| E["Cycle"]
    B --> F["Add fixed cost per delivered MWh: building floor"]
    F --> G{"Typical selling price above it?"}
    G -->|Yes| H["Arbitrage alone can pay"]
    G -->|No| I["Look for other income that does not reuse the same energy"]
```

### Faded Example

A **pumped hydro** plant uses cheap power to pump water uphill, then releases it through turbines later. It is one of the options from *From Seconds to Seasons*, suited to large amounts of energy over many hours.

| Item | Value |
| --- | --- |
| Round-trip efficiency | 78% |
| Pumping price | $24/MWh |
| Forecast selling price | $70/MWh |
| Wear cost | $2 per delivered MWh |
| Delivered per cycle, cycles per year | 2,000 MWh, 250 |
| Yearly fixed cost | $22,000,000 |

> [!question] Fill in the missing steps
>
> 1. Charging cost per delivered MWh $= 24 / 0.78 = 30.77$
> 2. Cycling floor $=$ ______
> 3. Fixed cost per delivered MWh $=$ ______
> 4. Building floor $=$ ______. Verdict and yearly gap: ______
> 5. Highest pumping price at which a cycle still covers its running cost, if selling at $70: ______

> [!check]- Answer & Why  
> 2. $30.77 + 2 =$ **$32.77**. Only costs caused by cycling belong here.  
> 3. $22{,}000{,}000 / (2{,}000 \times 250) =$ **$44**. The fixed cost is shared across 500,000 delivered MWh.  
> 4. $32.77 + 44 =$ **$76.77**. The plant should cycle at $70, but arbitrage falls $6.77/MWh short of paying for it, about **$3.4 million** a year.  
> 5. Set $P_{buy}/0.78 + 2 = 70$, so $P_{buy} = (70 - 2) \times 0.78 =$ **$53.04**. Subtract wear first, because it is charged per delivered MWh, then apply the efficiency.

### Boundary Conditions & Failure Modes

The arithmetic is simple. The inputs are where forecasts usually need checking.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Negative buying price** | You are paid to charge, so the charging cost is below zero. | Use the same formula and keep the minus sign. |
| **Long holding times** | Standing losses drain the store while it waits. | Also divide by the fraction retained, such as $P_{buy}/(\eta \times 0.98)$. |
| **Peak-hour price used as the selling price** | A 4-hour battery cannot sell everything in one hour at full power. | Average the price over the actual discharge hours. |
| **Short cheap window** | This 100 MW case buys about 471 MWh, needing 4.7 hours of charging. | Average the price over all the charging hours. |
| **Many new batteries** | Their charging lifts cheap prices and their selling lowers dear ones. The spread shrinks. | Test a smaller future spread. This is value self-cannibalization. |
| **Perfect foresight** | The operator does not know tonight's prices when charging. | Allow for forecast error and missed days. |
| **Cells counted twice** | Wear and the loan payment both charge for the same cells. | Count each piece of equipment once. |
| **Purpose other than trading** | A store may be there to keep a local area supplied or to help restart after a blackout. | A failed spread test does not measure that service. Ask for its value separately. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Unassisted problem  
> A 50 MW battery delivers 200 MWh per cycle, 320 cycles a year. Round-trip efficiency is 88%, buying price $22/MWh, wear $15 per delivered MWh, and yearly fixed cost (excluding cells) $3,200,000. The forecast selling price is $85/MWh.
>
> 1. Does arbitrage alone justify building it?
> 2. Once built, should it cycle on a day when the selling price is $60? On a day when it is $38?

> [!check]- Answer & Why
>
> - Charging cost: $22/0.88 = 25$. Cycling floor: $25 + 15 =$ **$40**.
> - Delivered energy: $200 \times 320 = 64{,}000$ MWh. Fixed cost per MWh: $3{,}200{,}000/64{,}000 = 50$.
> - Building floor: $40 + 50 =$ **$90**.
>
> **1. No.** At $85 it falls $5/MWh short, or $320,000 a year.
>
> **2. Cycle at $60, stay idle at $38.** At $60, each MWh puts $20 toward a fixed cost you owe anyway. At $38, each MWh loses $2 compared with doing nothing.

> [!question] Part B: Transfer to a new case  
> A utility asks its commission to approve a seasonal **hydrogen store**. Spring surplus power splits water into hydrogen, which is kept until winter and turned back into electricity. The filing says: *"Buying at $10 and selling at $120 gives a $110 spread, so customers clearly benefit."*
>
> Round-trip efficiency is 35%. Running and wear cost is $8 per delivered MWh. Yearly fixed cost is $9,000,000. It delivers 50,000 MWh in one cycle a year. Ignore standing losses at first.
>
> Test the claim, and name what you would ask next.

> [!check]- Answer & Why
>
> - Charging cost: $10/0.35 = 28.57$. It must buy about 142,900 MWh to deliver 50,000.
> - Cycling floor: $28.57 + 8 =$ **$36.57**.
> - Fixed cost per MWh: $9{,}000{,}000/50{,}000 = 180$.
> - Building floor: **$216.57**.
>
> **The claim fails as stated.** At $120 the store is short $96.57/MWh, about **$4.8 million a year**. If the commission lets the utility recover the full cost, customer bills would have to carry that gap unless other benefits cover it.
>
> *Why it fails despite a wide spread:* one cycle a year leaves very few MWh to share the fixed cost. Low efficiency matters too, but the $180 fixed share is much the larger burden.
>
> **Ask next:** What other service does it provide, such as supply during a long winter shortfall, and what is that worth? Does that service use the same stored hydrogen? What standing losses occur between spring and winter? What would other ways of covering that shortfall cost?

### Retention Anchors

**Decision triggers**

- When you see "buys low, sells high", **divide the buying price by the round-trip efficiency** before subtracting anything.
- "Should it run today?" means compare the price with the **cycling floor**.
- "Should it be built?" means compare yearly income with **running and fixed costs together**.
- "Multiple revenue streams" means ask whether they **use the same power or stored energy at the same time**.

**Invariants**

- Sold energy = bought energy × round-trip efficiency.
- Building floor = buying price ÷ efficiency + wear + fixed cost ÷ delivered MWh.
- Fewer cycles mean each delivered MWh carries more fixed cost.

**Error traps**

- Treating the whole spread as profit.
- Adding the loss percentage to the price instead of dividing by the efficiency.
- Refusing to run a built store just because it cannot repay its full building cost.
- Adding up incomes that cannot all be earned together.
- Assuming today's spread will last after many more stores are built.
