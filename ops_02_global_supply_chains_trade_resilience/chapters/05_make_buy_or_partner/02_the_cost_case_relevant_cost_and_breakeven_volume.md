## The Cost Case: Relevant Cost and Break-Even Volume

### Advance Organizer

**Goal.** Find the yearly volume at which making a part yourself costs the same as buying it, then say what that number leaves out.

**Use this procedure when** someone proposes to outsource a part, bring one back in-house, or *reshore* it (move production back to the home country), and you can estimate the costs of both options.

**What you bring with you:**

- **Fixed, variable, and sunk:** fixed cost stays level as volume changes, variable cost rises with each unit, and sunk cost is already spent and cannot be recovered.
- **Cheapest price, costliest supplier:** the lowest quote can carry the highest total cost of ownership (TCO) once freight, stock, quality, and other costs are counted.
- **Dreamliner:** Boeing delegated large design-and-build packages for the 787, and integration problems and poor sight of lower tiers contributed to years of delay.
- **One unknown:** you can rearrange an equation to solve for a single missing value.

**The scene.** A company builds monitors for refrigerated shipping containers. Each monitor needs a controller circuit board, which the company assembles itself. A *contract assembler* (a firm that builds products to another company's design) in Penang offers to supply the board for $34. The company's own accounting sheet says each board costs $45 to make.

> [!question] Entry Prediction  
> The company needs 40,000 boards a year. It buys at $34 instead of making at $45. Does its total yearly cost fall by $440,000, fall by less, or rise? Which lines inside the $45 would you want to inspect first?

> [!check]- Answer & Why  
> With the figures below, total cost **rises by $300,000**. Two errors produce the apparent saving. The $45 includes charges that continue even if the company stops making boards. The $34 omits costs that the company starts paying once it buys. The worked example traces both.

### Conceptual Why + Worked Example

#### Why only some costs count

A decision can only change what happens from now on. So a cost belongs in the comparison only if it **differs between the options**.

Such a cost is a **relevant cost**, also called an **avoidable cost** when choosing one option lets you escape it. Apply the test to every line of the accounting sheet.

```mermaid
flowchart TD
    A["Take one cost or benefit"] --> B{"Already spent and<br/>unrecoverable?"}
    B -- Yes --> S["Sunk: leave it out"]
    B -- No --> C{"Different between make<br/>and buy in this period?"}
    C -- No --> U["Unavoidable or shared:<br/>leave it out"]
    C -- Yes --> D{"Rises with each unit?"}
    D -- Yes --> V["Add to per-unit cost v"]
    D -- No --> F["Add to yearly fixed cost F"]
```

Two accounting terms matter here:

- **Overhead** is cost that supports many products at once, such as the building or the plant manager. *Allocating* it means dividing it among products on paper.
- **Depreciation** is a past purchase price spread over several years on the books. It is not a new payment.

#### Step 1: Sort the make side

All figures are illustrative, cover one year, and ignore tax.

| Line on the accounting sheet | Per board | Per year | Sort | Reason |
| --- | --- | --- | --- | --- |
| Chips and bare board | $18 | $720,000 | Per-unit | No boards, no purchase |
| Direct labor | $6 | $240,000 | Per-unit | Assume these hours stop being paid |
| Power and solder | $2 | $80,000 | Per-unit | Used board by board |
| Line lease and dedicated supervisor | $6 | $240,000 | Fixed | Both can be ended if you buy |
| Depreciation on a test station bought 3 years ago | $5 | $200,000 | **Sunk** | Money already spent; assume no resale value |
| Share of factory overhead | $8 | $320,000 | **Unavoidable** | Building and managers remain |
| **Total** | **$45** | **$1,800,000** |  |  |

So the per-unit make cost is $v_m = 18+6+2 = \$26$, and the avoidable fixed cost is $F_m = \$240{,}000$.

**"We invested in that test station, so we should keep using it."** The purchase price is gone under both choices, so it cannot favor either one.

#### Step 2: Build the buy side from landed cost

The quote is **FCA supplier's dock, Penang**. The assembler clears the goods for export and hands them to your carrier. From that point you bear the transit risk and pay the main freight and import costs.

| Buy cost per board | Amount | Reason |
| --- | --- | --- |
| Quoted price | $34.00 | Paid to the assembler |
| Freight and cargo insurance | $1.50 | Yours under FCA |
| Import duty (assumed 2% of price) | $0.68 | Rate and value basis vary by country and product |
| Carrying cost: $34 \times 25\% \times 35/365$ | $0.82 | 35 extra days of in-transit and buffer stock |
| Expected cost of poor quality | $1.00 | Rework and failures |
| **Per-unit buy cost, $v_b$** | **$38.00** |  |

Buying also creates a yearly fixed cost. Supplier management and incoming inspection cost $40,000. A $60,000 one-time onboarding cost spread over three years adds $20,000. So $F_b = \$60{,}000$.

#### Step 3: Set the two totals equal

The **break-even volume**, $Q^*$, is the number of units per year at which both options have the same total relevant cost.

$$
F_m + v_m Q^* = F_b + v_b Q^*
$$

Collect the $Q^*$ terms on one side:

$$
Q^* = \frac{F_m - F_b}{v_b - v_m}
$$

The top is the **extra fixed cost** of making. The bottom is what making **saves on each unit**. Break-even is the number of small savings needed to pay for the extra fixed cost.

$$
Q^* = \frac{240{,}000 - 60{,}000}{38 - 26} = \frac{180{,}000}{12} = 15{,}000 \text{ boards per year}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="Make versus buy break-even chart (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Make versus buy break-even chart (svg_diagram)</title>  
<text x="70" y="16" fill="currentColor" font-weight="bold">Yearly relevant cost, USD (svg_diagram)</text>  
<line x1="70" y1="330" x2="600" y2="330" stroke="currentColor" />  
<line x1="70" y1="330" x2="70" y2="28" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end">  
<text x="62" y="334">0</text>  
<text x="62" y="259">400k</text>  
<text x="62" y="184">800k</text>  
<text x="62" y="109">1.2M</text>  
<text x="62" y="34">1.6M</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="348">0</text>  
<text x="200" y="348">10,000</text>  
<text x="330" y="348">20,000</text>  
<text x="460" y="348">30,000</text>  
<text x="590" y="348">40,000</text>  
<text x="330" y="384">Boards per year</text>  
<text x="265" y="366" font-weight="bold">Q* = 15,000</text>  
</g>  
<line x1="70" y1="285" x2="590" y2="90" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="70" y1="318.75" x2="590" y2="33.75" stroke="`#d9741e`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="265" y1="211.9" x2="265" y2="330" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="265" cy="211.9" r="5" fill="currentColor" />  
<text x="520" y="44" text-anchor="end" fill="`#d9741e`" font-weight="bold">Buy: 60k + 38Q (dashed)</text>  
<text x="590" y="160" text-anchor="end" fill="`#2f7ed8`" font-weight="bold">Make: 240k + 26Q (solid)</text>  
<text x="85" y="230" fill="currentColor">Buy is cheaper</text>  
<text x="390" y="245" fill="currentColor">Make is cheaper</text>  
</svg>

Making starts higher because of its fixed cost, but climbs more slowly. The lines cross at 15,000.

#### Step 4: Apply it to real demand, then check

At 40,000 boards:

|  | Keep making | Buy |
| --- | --- | --- |
| Relevant cost | $1,280,000 | $1,580,000 |
| Factory overhead (remains) | $320,000 | $320,000 |
| Test-station depreciation (already spent) | $200,000 | $200,000 |
| **Total on the books** | **$1,800,000** | **$2,100,000** |

Making saves $300,000. The last two rows are identical, so leaving them out changes nothing in the difference.

**"Outsource it and the $8 of overhead disappears."** It does not. The same $320,000 gets reallocated to other products, which then look more expensive. Count only the part of overhead that will actually stop being paid.

**Lowest unit price is not lowest TCO.** Using the $34 quote instead of the $38 landed cost would give $180{,}000/8 = 22{,}500$ boards, overstating the break-even by 7,500.

### Faded Example

A marine equipment maker molds its own sensor housings and needs 50,000 a year. A supplier quotes $6.50, FCA Ningbo.

| Item | Amount |
| --- | --- |
| Resin, labor, and power | $5.00 per unit |
| Molding press lease, cancellable without penalty | $90,000 per year |
| Mold tooling bought last year, no resale value | $20,000 depreciation per year |
| Allocated overhead that will continue | $150,000 per year |
| Rent another firm would pay for the space if vacated | $30,000 per year |
| Freight, insurance, duty, carrying, and quality when buying | $1.50 per unit |
| Supplier management when buying | $20,000 per year |

The rent is an **opportunity cost**: by continuing to make, you give up that income.

> [!question] Fill the missing steps
>
> - Sunk or unavoidable, so excluded: ______
> - $v_m = \$5.00$ and $v_b =$ ______
> - $F_m = 90{,}000 +$ ______, and $F_b = \$20{,}000$
> - $Q^* =$ ______
> - At 50,000 units, the cheaper option is ______ by ______.
> - If demand falls to 28,000, the choice ______.

> [!check]- Answer & Why
>
> - **Excluded:** the $20,000 tooling depreciation (sunk) and the $150,000 overhead (unavoidable).
> - $v_b = 6.50 + 1.50 = \$8.00$, because the comparison uses landed cost.
> - $F_m = 90{,}000 + 30{,}000 = \$120{,}000$. The forgone rent differs between options, so it is relevant even though no invoice shows it.
> - $Q^* = (120{,}000 - 20{,}000)/(8 - 5) \approx 33{,}333$ units.
> - At 50,000, **making** costs $370,000 and buying costs $420,000, so making saves $50,000.
> - At 28,000, the choice **flips to buying**: $244,000 against $260,000. Volume is now too low to pay for the extra fixed cost.
>
> Without the rent, you would get about 23,333 units and wrongly keep making at 28,000.

### Boundary Conditions & Failure Modes

#### When the formula misleads

Check which option has the higher fixed cost and which has the higher per-unit cost before reading the result.

| Make compared with buy | Conclusion |
| --- | --- |
| Higher fixed, lower per-unit | Buy below $Q^*$, make above it |
| Lower fixed, higher per-unit | Make below $Q^*$, buy above it |
| Higher fixed, higher or equal per-unit | Buy at every volume |
| Lower fixed, lower or equal per-unit | Make at every volume |

Also check these:

- **Capacity.** If more volume needs a second line, $F_m$ jumps. Recalculate for each capacity range.
- **Time horizon.** A lease that cannot be cancelled this year is unavoidable this year, but may be avoidable at renewal.
- **Resale value.** The old purchase price is sunk. Money you could get by selling the equipment *today* is relevant.
- **A fragile input.** In the board case, buying wins at 40,000 units if landed cost falls below $30.50. Test price, exchange rate, and demand before trusting one answer.

#### What the break-even number does not capture

**A risk-transfer dispute.** Suppose a container of boards is crushed at sea. The buyer asks the Penang assembler for free replacements. Under FCA, risk passed when the goods were handed to the buyer's carrier, so the buyer still owes for them. It must look to its cargo insurer, or to the carrier within its liability limits. The insurance premium is in $v_b$; weeks of stopped monitor production are not.

**Disruption on both sides.** You can add expected yearly loss to each option. Suppose buying carries a 1-in-10-year loss of $400,000, adding $40,000 a year. Making carries a 1-in-20-year plant loss of $600,000, adding $30,000.

$$
Q^* = \frac{270{,}000 - 100{,}000}{12} \approx 14{,}167
$$

This treats each loss as independent of volume. An average also hides severity: a company may be unable to survive the bad year even when the yearly average looks small.

| Comforting belief | Why it can fail |
| --- | --- |
| "Two assemblers mean we are safe." | If both depend on the same chip plant at tier 2, one fire there can stop both. The March 2021 fire at a Renesas plant in Japan showed how one chip site can disrupt customers further down the chain. |
| "Making it at home removes the risk." | Imported chips may still cross the same chokepoints, and your own single plant can stop. |
| "The cost gap settles it." | It may omit late deliveries, slow detection, integration problems, supplier capability gaps, lost sight of sub-tiers, or a supplier giving your capacity away after you cancel orders. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Pump impellers  
> A pump builder needs 8,000 impellers (the rotating part that pushes water) a year.
>
> **Make:** materials, labor, and power cost $40 per unit. A machining cell would be leased for $180,000 a year, with a dedicated technician at $60,000. The sheet also charges $25 per unit of continuing overhead. The cell would use an old lathe bought for $300,000, with no resale or other use.
>
> **Buy:** the FCA quote is $52. Other per-unit landed costs total $8. Supplier management costs $40,000 a year.
>
> Find $Q^*$, choose an option, and name two things your answer does not capture.

> [!check]- Answer & Why
>
> - Exclude the lathe (sunk) and the $25 overhead (unavoidable).
> - $v_m = 40$, $F_m = 240{,}000$, $v_b = 60$, $F_b = 40{,}000$.
> - $Q^* = 200{,}000/20 = 10{,}000$ units.
> - At 8,000, **buy**: $520,000 against $560,000 for making, a $40,000 saving.
> - Uncaptured risks could include supplier stoppage, late shipments, quality problems beyond the expected amount, exchange-rate movement if the quote is in a foreign currency, or demand rising above 10,000.

> [!question] Transfer: A reshoring proposal  
> A firm needs 80,000 power modules a year and now buys them from overseas. Landed cost is $22 per unit, plus $50,000 a year in supplier management.
>
> A proposal says to make them at home for $17 per unit, with $400,000 a year in new lease and staff costs. It adds: "We already paid $2 million for an empty building, so space is free, and reshoring removes our supply risk." The building could otherwise be rented for $100,000 a year. The home line would use the same imported chip from the same plant.
>
> Evaluate the proposal. What would have to be true for reshoring to be worthwhile despite the cost result?

> [!check]- Answer & Why
>
> - The $2 million is sunk. The $100,000 rent is relevant, so space is not free.
> - $F_m = 400{,}000 + 100{,}000 = 500{,}000$.
> - $Q^* = (500{,}000 - 50{,}000)/(22 - 17) = 90{,}000$ units.
> - At 80,000, **buying is cheaper**: $1,810,000 against $1,860,000. Ignoring rent gives a break-even of 70,000 and reverses the decision.
> - "Removes risk" is unsupported. The same chip chokepoint remains, and a home line adds its own stoppage risk. It may shorten transit for finished modules and change lead time.
> - Reshoring could be justified if it cuts expected yearly disruption cost by **more than $50,000**, or if it prevents a severe loss the firm cannot accept. Either claim needs evidence about which failures the move actually removes.

### Retention Anchors

**Decision triggers**

- "It costs us $X to make": ask which parts of $X would stop if you bought.
- "The supplier only charges $Y": build the landed cost and add the buyer's fixed costs.
- "We already own it": ignore the past price, but count resale or rent you could still get.

**Invariants**

- A relevant cost differs between the options.
- $Q^*$ equals the extra fixed cost divided by the per-unit saving, when one option has higher fixed and lower per-unit cost.
- Break-even volume locates a cost tie. It does not measure safety.

**Error traps**

- Counting depreciation on a past purchase as a cost you can avoid.
- Assuming allocated overhead vanishes with the part.
- Comparing a supplier's quoted price with your full internal cost.
- Reading "make above $Q^*$" without checking which line is steeper.
- Treating two suppliers or a home plant as proof that a chokepoint is gone.
