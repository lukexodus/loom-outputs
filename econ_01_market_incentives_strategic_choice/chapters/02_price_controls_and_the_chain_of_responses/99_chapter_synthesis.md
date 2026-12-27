## Chapter 2 Synthesis: Price Controls and the Chain of Responses

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Price control"] --> B{"Is it binding?"}
    B -->|No| C["No change to price or quantity"]
    B -->|"Yes: ceiling below market price"| D["Shortage"]
    B -->|"Yes: floor above market price"| E["Excess supply"]

    X["Demand or supply shifts"] --> B
    F["Elasticity of demand and supply"] --> D
    F --> E
    T["More time to adjust"] --> F

    D --> G["Another rule picks the buyers"]
    D --> H["Side doors: lower quality, side payments, exit"]
    G --> I["Waiting and search costs"]
    G --> J["Possible misallocation"]
    H -->|"Exit reduces supply"| D

    E --> K["Another rule picks the sellers"]
    E --> L["Waiting, extras, hidden discounts"]

    F --> M["Total receipts after a price change"]

    C --> N["Winners and losers ledger"]
    I --> N
    J --> N
    H --> N
    K --> N
    L --> N
    M --> N
    N --> O["Transfers: one gains what another loses"]
    N --> P["Destroyed value: nobody receives it"]
```

**The chapter in one line:** check whether the control binds, find the gap, ask how people respond over time, then sort gains and losses.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Ceiling** vs **floor** | A legal maximum binds *below* the market price | A legal minimum binds *above* the market price | Thinking "ceiling" means a high price |
| **Binding** vs **non-binding** | The rule blocks the market price | The market price is already allowed | Predicting a shortage or glut just because a rule exists |
| **Shortage** vs **excess supply** | Buyers cannot find units | Sellers cannot find buyers | Subtracting in the wrong order, or rationing the wrong side |
| **Legal price** vs **full price** | Asking what the rule limits | Asking what the buyer really gives up | Ignoring waiting, fees and lost quality |
| **Elasticity** vs **slope** | Comparing *percentage* responses | Comparing changes in *units* of price and quantity | Calling demand inelastic only because the line looks steep |
| **Demand elasticity** vs **supply elasticity** | Asking how strongly buyers respond | Asking how strongly sellers respond | Explaining fewer units offered with buyer behavior |
| **Short run** vs **long run** | Some important choices are still locked in | More of those choices can change | Treating the first effect as the full effect |
| **Total receipts** vs **individual gain** | Adding up price × units sold | Asking which seller actually sells | "Revenue rose, so every seller gained" |
| **Transfer** vs **destroyed value** | Someone else receives what was lost | Nobody receives it | Counting a discount as new value, or waiting as a payment to the seller |

### Interleaved Practice Set

For each one, decide which idea applies before calculating.

> [!question] Problem 1: The drought  
> Water drums sell for $6. The town sets a maximum price of $8. Months later, a drought raises demand, and without the rule the price would be $11.
>
> What does the rule do before and during the drought? During the drought, name two ways people might respond.

> [!check]- Answer & Why  
> **Before:** the cap is not binding. $8 is above the market price of $6, so drums still sell for $6.
>
> **During:** the cap becomes binding because $8 is below $11. More drums are wanted than offered at $8, so there is a shortage.
>
> **Possible responses:** queues, sales to friends first, under-filled drums, required "delivery fees," or sellers taking water to places without the cap.
>
> **Why:** a rule that did nothing yesterday can start to matter when demand or supply shifts.

> [!question] Problem 2: The haircut minimum  
> Haircuts cost $10, and 100 are sold each week. A minimum price of $12 is set. Buyers now want 90, and barbers offer 120.
>
> A barber says, "Demand is inelastic, so all of us are better off." Check both halves of the claim.

> [!check]- Answer & Why  
> **Elasticity (midpoint method):**
>
> - Quantity change: 10 ÷ 95 ≈ 10.5%
> - Price change: 2 ÷ 11 ≈ 18.2%
> - Size: 10.5 ÷ 18.2 ≈ 0.58, so demand is **inelastic** over this stretch.
>
> **Receipts:** they rise from $10 × 100 = $1,000 to $12 × 90 = $1,080.
>
> **"All of us are better off":** this does not follow. Barbers offer 120 haircuts but sell only 90, leaving 30 unsold. A barber who keeps enough customers can gain, while another may lose most or all of them.
>
> Higher receipts also do not show higher profit, especially if barbers now spend money competing for customers.

> [!question] Problem 3: Same cap, different goods  
> Goods A and B each sell 200 units at $10. Each gets a cap of $8.
>
| At $8 | Good A | Good B |
| --- | --- | --- |
| Quantity demanded | 260 | 210 |
| Quantity supplied, first month | 180 | 180 |
| Quantity supplied, after two years | 120 | 120 |
>
> Which has the more elastic demand? Which has the larger shortage? Does the larger shortage mean that more trades have disappeared?

> [!check]- Answer & Why  
> **Demand:** A is more elastic. Using midpoints, A is about **1.17** and B is about **0.22**.
>
> **Shortages:**
>
|  | A | B |
| --- | --- | --- |
| First month | 80 | 30 |
| After two years | 140 | 90 |
>
> **Lost trades:** they are the same for both goods, 20 in the first month and 80 after two years. The number traded is limited by what sellers offer.
>
> A has the larger shortage because more *extra* buyers want it at $8. Those extra requests are not trades that existed before. The money value of the lost trades could still differ between A and B.
>
> Supply becomes more elastic with time (about 0.47 at first, then 2.25).

> [!question] Problem 4: Fill in the ledger  
> A meal sells for $10, and 100 are sold. A $7 cap cuts sales to 80. Each successful buyer now waits in line, at a time cost of $2.
>
> The 20 lost meals were worth $220 to buyers and cost sellers $170 to make. Assume the 80 meals go to those who value them most, and nobody else waits.
>
> How much is transferred, and how much total value is destroyed?

> [!check]- Answer & Why  
> **Transfer:** ($10 − $7) × 80 = **$240** from sellers to buyers.
>
> **Destroyed value:**
>
> - Lost trades: $220 − $170 = $50
> - Waiting: $2 × 80 = $160
> - Total: **$210**
>
> **Why:** the discount moves money between people. The waiting time and the missed trades give nobody a matching gain.
>
> **Check by group:** buyers gain $240, lose $160 by waiting and lose $20 on missed meals, for a net gain of $60. Sellers lose $240 plus $30, or $270. Together: $60 − $270 = −$210.

### Novel Transfer Challenge

> [!question] The exam-season tutors  
> Private tutoring costs $20 an hour, and 500 hours are taught each month. Just before exams, a town caps the price at $12. Tutors can also teach online to students elsewhere, where the cap does not apply.
>
| At $12 | Hours |
| --- | --- |
| Wanted by local students | 700 |
| Offered this month | 460 |
| Offered next year | 300 |
>
> 1. Find the shortage now and next year, assuming demand does not change.
> 2. An official says, "Students will save $8 × 500 = $4,000 a month." What is wrong with this for next year?
> 3. Some tutors add a required $5 "materials fee" for materials that are worth nothing to students. What is the full money price?
> 4. The town bans the fee. Does that solve the problem?
> 5. Name one transfer and two possible sources of destroyed value.

> [!check]- Answer & Why  
> **1. Shortage:** 700 − 460 = **240 hours** now, and 700 − 300 = **400 hours** next year. More tutors have had time to move online or change jobs.
>
> **2. The savings claim:** only 300 hours can be bought at the capped rate next year. The price effect is at most $8 × 300 = **$2,400**, before fees, waiting or lower quality. It also leaves out the students who lost access.
>
> **3. Full money price:** $12 + $5 = **$17** an hour. Search, travel and waiting costs would add to this.
>
> **4. Banning the fee:** it closes one side door, but the shortage remains. Tutors might enlarge classes, prepare less, choose students through personal ties or move more hours online. Enforcement changes which response pays.
>
> **5. The ledger:**
>
> - **Transfer:** the lower price on hours still taught moves money from tutors to students. A materials fee moves some of it back.
> - **Destroyed value:** worthwhile lessons that no longer happen, and time spent searching or waiting. Lower quality can destroy value too, if students lose more than tutors save.
>
> **Carry this forward:** "Who pays less?" is only the first question. Also ask who can still buy, what they give up and what happens after people have time to respond.
