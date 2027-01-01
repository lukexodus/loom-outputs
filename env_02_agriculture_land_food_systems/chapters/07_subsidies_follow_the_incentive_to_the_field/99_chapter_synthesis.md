## Chapter 7 Synthesis: Subsidies: Follow the Incentive to the Field

Read every policy in this chapter as one chain: **what changes at the next decision → what moves in the field → what accumulates → who gains and who pays.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    AIM["Policy aim"] --> TOUCH{"What does the policy change?"}

    TOUCH --> IN["Input subsidy: next litre or sack is cheaper"]
    TOUCH --> FLOOR["Price floor: next tonne is worth more"]
    TOUCH --> BORDER["Tariff or quota: home price can be held up"]
    TOUCH --> CASH["Untied payment or insurance: more cash or less risk"]
    TOUCH --> GREEN["Conditional payment: land-care rule"]

    BORDER --> FLOOR_EFFECT["Crop is worth more to home growers, and costs more to buyers"]

    IN --> DEC["Farmer chooses crop, area and input rate"]
    FLOOR --> DEC
    FLOOR_EFFECT --> DEC
    CASH -->|"mostly near a tipping choice"| DEC
    GREEN -->|"bites if expected loss exceeds cost of obeying"| DEC

    DEC --> FLOW["Flows: grain grown, water consumed, nitrogen applied"]
    FLOW --> BAL["Compare with recharge, crop uptake and soil conditions"]
    BAL --> STOCK["Water table falls or soil changes"]
    BAL --> LEAK["Surplus nitrogen may escape"]
    STOCK -->|"deeper water needs more electricity"| BILL["Public bill and failing older wells"]

    FLOOR -->|"government buys the gap"| PILE["Public stock"]
    PILE --> DUMP["Storage cost or disposal, possibly cheap exports"]

    DEC --> ADJ["Markets adjust: rents, input prices, crop prices"]
    ADJ --> WHO["Who finally gains and who pays?"]
    STOCK --> WHO
    LEAK --> WHO
    DUMP --> WHO
    BILL --> WHO
    WHO --> VERDICT["Verdict, redesign, then audit the redesign"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | Failure if mixed up |
| --- | --- | --- | --- |
| **A:** Input subsidy **B:** Price floor | An input costs the farmer less | The crop earns the farmer more | You miss that a floor can raise input use with no input discount |
| **A:** Water pumped **B:** Water consumed | Estimating electricity use | Working out the water balance | You count seep-back as lost, or read less pumping as a slower decline |
| **A:** Tariff **B:** Quota | The *charge* on imports is fixed | The *quantity* of imports is capped | You predict the wrong response to a price or harvest shock |
| **A:** Output-tied payment **B:** Untied payment | Each extra tonne earns more support | The amount stays the same with extra output | You assume untied means no effect at all |
| **A:** Crop insurance **B:** Conditional environmental payment | Support reduces bad-season losses | Support depends on a land-care rule | You assume either one automatically protects the land |
| **A:** Land-rent absorption **B:** Input-supplier capture | A land-linked benefit raises rent | Support for buying an input raises its price | You name the recipient as the beneficiary |
| **A:** Buffer stock **B:** Surplus mountain | Stock is bought *and released* by rules | Buying continues without matching release | You treat every public store as waste, or every large store as food security |
| **A:** All output **B:** Extra output | Describing the total harvest | Judging what the programme caused | You make the cost per tonne look far too low |

### Interleaved Practice Set

> [!question] 1. The guaranteed price and the rented field  
> A government guarantees a wheat price above the market level. Most farmers rent from a few landowners. A minister says: "Farmland area is fixed by law, so this helps tenants without adding environmental pressure."
>
> a) Test the environmental claim.  
> b) After leases are renewed, who may gain?  
> c) The government now caps the tonnes *per farm* that get the guaranteed price. What changes?

> [!check]- Answer & Why  
> **a)** Fixed area does not fix the input rate. A higher wheat price can make more nitrogen sacks worth buying. If the crop is on the flat part of its response curve, the extra grain is small and surplus nitrogen may rise.
>
> **b)** Tenants competing for scarce fields can bid rents up, moving part or much of the gain to landowners. Long leases or limits on rent can delay or reduce this.
>
> **c)** Look at the *next tonne*. A farm already above its cap gets only the market price for it, so the extra push weakens. A farm below the cap still faces the guaranteed price. The cap also limits what the government must support.
>
> **Also count:** buyers may pay more, and the government must pay for and dispose of any unbought gap.

> [!question] 2. The successful drip programme?  
> Power is free. Each year a district's aquifer gets 500 units of recharge, not counting irrigation seep-back.
>
|  | Pumped | Seeps back |
| --- | --- | --- |
| Before drip subsidy | 900 | 200 |
| After drip subsidy, with farmed area expanded | 780 | 60 |
>
> Officials say: "Pumping fell, so the aquifer is recovering." Are they right?

> [!check]- Answer & Why  
> **No.**
>
> - Before: consumed = 900 − 200 = **700**, so the balance is 500 − 700 = **−200**.
> - After: consumed = 780 − 60 = **720**, so the balance is 500 − 720 = **−220**.
>
> Pumping fell, but the aquifer is now losing water *faster*. Drip reduced seep-back, and the saved water supported a larger area. "More efficient" per hectare did not mean less consumption in total.
>
> **Redesign:** limit total water consumption, or limit irrigated area alongside drip. This needs monitoring and enforcement, and may restrict farmers' incomes. Audit whether pumping simply moves to unmonitored wells.

> [!question] 3. Two borders, two shocks  
> The world rice price is 40 per kg. Country A has a 25% tariff. Country B has a binding quota that currently holds its home price at 50. In both, imported and local rice are equally good, and port-to-market costs can be ignored.
>
> a) The world price rises to 48. What happens to each home price?  
> b) Separately, the home harvest fails while the world price stays at 40. What happens?  
> c) A reporter says: "Any rice price spike proves farmers failed to grow enough." Respond.

> [!check]- Answer & Why  
> **a)** A's price goes from 40 × 1.25 = **50** to 48 × 1.25 = **60**. B stays at about **50** if its quota still binds, because 48 is still below the home price. The gap per imported kg shrinks from 10 to 2.
>
> **b)** A's price stays near **50** if extra imports can arrive. B cannot import beyond its quota, so its home price **rises**.
>
> Neither tool is steadier against every shock. If the world price rose above B's home price, its quota would stop being the limit.
>
> **c)** The claim is too strong. In (a), A's price rose 20% with no harvest failure. Even when rice is in the market, poor households may be unable to afford it. Check trade policy, world prices and incomes as well as production.

> [!question] 4. The voucher with a large harvest headline  
> A programme issues 1,000 fertilizer vouchers, costing government 20 each. Each buys one sack. Of these sacks, 600 would have been bought anyway and 400 are extra. Each extra sack adds 0.2 tonnes of maize. The district harvest is 2,000 tonnes.
>
> The dealer price was 50. Because of the programme, it rises to 56, with no change in the dealer's costs.
>
> a) What is the programme cost per *extra* tonne?  
> b) On a sack the farmer would have bought anyway, who gets the 20?  
> c) How might you redesign it?

> [!check]- Answer & Why  
> **a)** Cost = 1,000 × 20 = **20,000**. Extra maize = 400 × 0.2 = **80 tonnes**. Cost = **250 per extra tonne**. Dividing by all 2,000 tonnes gives 10, which credits the programme with grain it did not cause. This counts voucher payments only, not administration.
>
> **b)** The farmer now pays 56 − 20 = **36**, saving **14** compared with 50. The dealer gets the other **6**. Farmers buying without a voucher now pay 6 more.
>
> **c)** Target farmers who otherwise could not buy, whose crops are nitrogen-limited and low on the response curve. Increase dealer competition or supply. The trade-off is that targeting costs money and can wrongly exclude people. It may also invite favouritism or resale, so audit those too.

### Novel Transfer Challenge

> [!question] The solar pump promise  
> Farmers currently get free grid power for 4 hours a day. A new scheme pays 90% of the cost of solar pumps, which replace the grid supply and can run for 6 hours. The minister promises "clean energy, higher incomes and no downside."
>
> Each pumping hour uses 5 kWh. The extra crop value from each successive daily hour is:
>
| Hour | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Value | 40 | 30 | 20 | 12 | 6 | 2 |
>
> Ignore pump wear. Assume each hour moves the same amount of water.
>
> a) How many hours would a farmer choose to pump?  
> b) The government offers 3 per kWh for solar power sent to the grid instead. Now how many?  
> c) With that offer in place, a crop price floor raises every value in the table by 50%. What happens?  
> d) Give a verdict on the promise. Who might keep the gains, and what would you check?

> [!check]- Answer & Why  
> **a)** All **6 hours**, since each adds some value and costs the farmer nothing at the margin. That is more than the previous 4.
>
> **b)** Pumping for an hour now gives up 5 × 3 = **15** in electricity payment. The farmer pumps hours worth more than 15, so **3 hours**. Free sunlight no longer means a free next hour.
>
> **c)** The values become 60, 45, 30, 18, 9 and 3. The farmer now pumps **4 hours**. The crop floor pulls against the water-saving incentive.
>
> **d)** The promise is unproven, and "no downside" does not hold.
>
> - **Water:** without a buyback, pumping rises. With one, it falls, but the table can still fall if consumption exceeds recharge. Measure seep-back, area and crop choice.
> - **Energy:** solar can cut emissions if it replaces fossil-fuelled power, which depends on the old grid's sources.
> - **People:** landowners with wells may qualify while tenants or households without wells are left out. Pump sellers may raise prices. Rents may rise, and neighbours' shallow wells may fail.
> - **Public cost:** count the pump subsidy and the electricity payments, against any savings from the old free supply.
> - **Feasibility:** the buyback needs a grid connection, meters and reliable payment *per kWh*. A flat payment would not put a cost on the next pumping hour.
>
> **Redesign:** pair solar with a paid buyback and an enforceable water limit. You give up some crop output and take on connection and monitoring costs. Then check whether small farmers can take part and whether the buyback price is affordable.
