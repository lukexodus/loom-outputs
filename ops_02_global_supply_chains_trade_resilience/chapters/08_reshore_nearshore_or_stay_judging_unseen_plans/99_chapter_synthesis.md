## Chapter 8 Synthesis: Reshore, Nearshore, or Stay: Judging Unseen Plans

[Unverified] This applies to the whole sheet: I built it from your unit anchors, and its companies, rules and numbers are invented for practice, not checked against real law or market data.

### Cross-Unit Mental Model Map

**Start with a concrete case.** A kettle maker wants to move production home to avoid a tariff. The move changes the duty it pays, but the heating elements may still be imported, and the new line may start late. So you check cost, origin, dependencies and startup together.

**Terms to secure first**

| Term | Plain meaning |
| --- | --- |
| **Reshore / nearshore / stay** | Move home / move to a nearby country / keep the current location |
| **TCO** (total cost of ownership) | All relevant costs of an option, not only its price |
| **Customs value** | The value on which duty is charged |
| **$t^*$** | The tariff rate at which two options cost the same |
| **Tier 2** | Your supplier's supplier |
| **TTS / TTR** | How long you can keep operating / how long the disrupted source takes to recover |
| **RVC** (regional value content) | The share of value left after subtracting outside materials |
| **FOB / DDP** | Trade terms: the seller delivers on board at the named port of shipment / delivers to the named destination with import duty paid |

```mermaid
flowchart TD
    A["Sourcing proposal: reshore, nearshore or stay"] --> B["Match unit, delivery point, volume and horizon"]
    B --> C["Test origin: which duty applies?"]
    C --> D["TCO per option, including parts duty and one-time costs"]
    D --> E["Break-even tariff and volume scenarios"]
    B --> F["Trace tier 2 and shared routes"]
    B --> G["Test ramp-up and fallback"]
    F --> H["Compare TTS with TTR"]
    G --> H
    H --> I["Ledger: risks removed, retained, added"]
    E --> J["Accept, reject or restructure"]
    I --> J
    J --> K["State what would flip the decision"]
    K --> L["New fact or deadline"]
    L -->|"recompute"| B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Unit price** vs **TCO** | Reading what a quote says | Choosing between options | Picking the low price that costs more once delivered |
| **TCO** vs **customs value** | Comparing total cost | Calculating duty | Charging duty on the whole TCO |
| **Shipped from** vs **originating in** | Tracing the route | Deciding origin | Assuming a nearby shipment is duty-free |
| **General origin** vs **agreement qualification** | Asking which country the product counts as coming from | Asking whether it earns an agreement's preference | Passing one test and assuming the other |
| **Incoterms** vs **origin** | Allocating cost and risk between buyer and seller | Determining the product's "birthplace" | Treating DDP as proof of origin |
| **Two suppliers** vs **two independent sources** | Counting contracts | Judging resilience | Both fail because they share one input |
| **TTS** vs **TTR** | Measuring your buffer | Measuring the source's recovery | Overlooking the gap when TTR is longer |
| **Expected loss** vs **survival test** | Weighing average outcomes | Checking one severe event | A low average hides a shortage you cannot survive |

**The three location choices**

| Choice | Worth testing when... | Typical failure mode |
| --- | --- | --- |
| **Reshore** | Its full cost and removed risks justify the move | Imported inputs and ramp-up are left out |
| **Nearshore** | Shorter routes or agreement access may help | Qualification is assumed |
| **Stay** | Moving costs more than the protection is worth | Current risks are accepted without being measured |

### Interleaved Practice Set

For each one, write your answer and your reason before opening the check.

> [!question] 1. The tariff pitch  
> A manager says, "A 35% tariff makes reshoring cheaper."
>
| Per kettle | Stay | Reshore |
| --- | --- | --- |
| TCO before duty | USD 40 | USD 49 |
| Customs value of imports | USD 30 (finished kettle) | USD 10 (parts) |
>
> The same tariff rate applies to both imports, and ramp-up cost is already included. Is the manager right?

> [!check]- Answer & Why  
> **No.** Both options pay some duty, so set their full costs equal:
>
> $40 + 30t = 49 + 10t$, so $t^* = 9 \div 20 = 45\%$
>
> At 35%, staying costs 40 + 10.50 = **USD 50.50**. Reshoring costs 49 + 3.50 = **USD 52.50**.
>
> Ignoring duty on the parts gives a false break-even of 30%. This result covers cost only, so risk still needs its own check.

> [!question] 2. "It ships from next door"  
> A nearby assembler's product has a value of USD 50, including USD 24 of outside materials. The invented agreement requires RVC of at least 60%.
>
> - TCO before duty is USD 44.
> - A product that fails to qualify pays 20% duty.
> - The current offshore option costs USD 50 with duty included.
> - Buying USD 4 of the materials from a qualifying regional source would add USD 1.50 to TCO, with product value unchanged.
>
> What should the buyer do?

> [!check]- Answer & Why  
> **As designed, it fails:** (50 − 24) ÷ 50 = **52%**. Its TCO is 44 + (20% × 50) = **USD 54**, so it loses to staying.
>
> **With the input change:** (50 − 20) ÷ 50 = **60%**. TCO is 44 + 1.50 = **USD 45.50**, so it beats staying.
>
> **Call:** pursue the change, conditional on confirming the actual rule, the new supplier's capacity and its quality. Also check its upstream sources.
>
> **Flip condition:** with other inputs fixed, the advantage disappears if the sourcing change adds USD 6 instead of USD 1.50.

> [!question] 3. Two domestic suppliers, one fire  
> Both of your domestic molders buy resin from one plant, which has just burned. You have 21 days of cover. The plant needs 56 days to recover. Each day without parts loses USD 20,000 in margin.
>
| Response | Lead time | Cost |
| --- | --- | --- |
| A: qualify another resin | 30 days | USD 40,000 |
| B: air-freight finished parts | 12 days | USD 250,000 |
>
> Assume either response fully restores supply once it arrives, and B covers the whole gap. What do you do today?

> [!check]- Answer & Why  
> [Inference] I read your $C - L$ anchor as days of cover minus response lead time, which gives the latest day to start.
>
> - **Waiting:** 35-day gap, losing **USD 700,000**.
> - **A:** $C - L = -9$. Starting today still leaves a 9-day gap, for a total of 180,000 + 40,000 = **USD 220,000**.
> - **B:** $C - L = 9$. Start by day 9 to avoid a gap, for **USD 250,000**.
>
> **Call:** start A today and set a day-9 review of its progress. A is cheaper by USD 30,000, which equals only 1.5 days of lost margin. Switch to B if A is likely to slip by more than that, or if a stoppage would cause serious harm beyond lost margin. If you switch, the money already spent on A is sunk, and any avoidable A cost should be cancelled.
>
> The two molders gave no protection against this shared cause.

> [!question] 4. Three quotes, three traps
>
> - **X:** FOB USD 20, which is also the customs value. Freight and insurance are USD 3, duty is 15%, and inventory cost is USD 1.
> - **Y:** DDP to your warehouse USD 27. Inventory cost is USD 0.40.
> - **Home:** USD 24 per unit plus USD 600,000 of ramp-up, over 3 years.
>
> A manager adds 15% duty to Y. He also argues for Home because USD 90,000 has already been spent studying it. Compare the options at 50,000 and 80,000 units per year. Assume other per-unit costs stay fixed.

> [!check]- Answer & Why
>
| Option | 50,000 per year | 80,000 per year |
| --- | --- | --- |
| X: 20 + 3 + 3 + 1 | USD 27.00 | USD 27.00 |
| Y: 27 + 0.40 | USD 27.40 | USD 27.40 |
| Home: 24 + ramp-up share | USD 28.00 | USD 26.50 |
>
> - Do not add duty to Y again, because DDP already includes it.
> - Ignore the USD 90,000, which is sunk.
> - Divide ramp-up by three years of volume: 150,000 or 240,000 units.
>
> **X is cheapest at the lower volume, and Home at the higher.** Home ties X at 200,000 total units, about 66,700 per year. Y's DDP term still tells you nothing about origin.

### Novel Transfer Challenge

> [!question] The hospital that wants its own IV bags  
> A hospital group uses 1,000,000 IV fluid bags a year. It proposes its own filling plant and will cancel its import contract on opening day, "so shortages end."
>
| Item | Fact |
| --- | --- |
| Imported bags | USD 2.00 each, full TCO |
| Own plant | USD 1.70 per bag, including duty on imported film, plus USD 2,000,000 one-time |
| Horizon | 5 years |
| Stock | 4 weeks |
| Film | One supplier, 12 weeks to recover from a major failure |
| Import route | 6 weeks to recover from a major closure |
>
> A phased alternative makes 400,000 bags a year, with USD 1,200,000 one-time and the same USD 1.70 per bag. It keeps importing 600,000 a year at USD 2.00.
>
> Accept, reject or restructure? Include cost, risks, gates and a flip condition.

> [!check]- Answer & Why  
> **1. Cost**
>
> - Full plant: 1.70 + (2,000,000 ÷ 5,000,000) = **USD 2.10**. This is USD 500,000 more than importing over 5 years.
> - Phased, own bags: 1.70 + (1,200,000 ÷ 2,000,000) = **USD 2.30**. This is USD 600,000 more over 5 years.
>
> Phasing commits less money up front, but costs more in total if it never expands.
>
> **2. Survival**
>
> - Today, a 6-week route closure against 4 weeks of stock leaves a **2-week gap**.
> - Under the full plan, a 12-week film failure leaves an **8-week gap**.
>
> This assumes no other supply arrives and stock is used at the normal rate. These figures show severity, not how likely either event is.
>
> **3. Ledger**
>
| Removed | Retained | Added |
| --- | --- | --- |
| Finished-bag import route (full plan) | Imported film and its route | Ramp-up, plant outage, sterility or quality failure |
>
> **4. Call: reject the full plan as written and restructure it.** Before committing to the phased line:
>
> - Qualify a second film source and check what it shares with the first.
> - Confirm in the contract that imports can surge, and how fast.
> - Set gates for output and quality before reducing imports.
> - Price extra stock as an alternative to building at all.
> - Confirm that the import price holds at the smaller volume.
>
> **Final move:** "I restructure it because full reshoring costs more and creates a single film dependency. Import, film and ramp-up risks remain under the phased plan. I would reject the plant altogether if extra stock or a second importer gave the needed protection for less."
>
> Origin matters if the bags or film cross a border under rules that affect duty, or if the group later exports. "Filled at home" alone does not settle it.

**Exit checkpoint:** without looking back, explain to someone why a domestic option can be both cheaper and riskier. Then apply that explanation to a product you know. If you get stuck on cost, revisit $t^*$. If you get stuck on risk, revisit tier 2, TTS and TTR.
