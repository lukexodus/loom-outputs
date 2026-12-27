## Chapter 8 Synthesis: Price Wars and Unaided Market Diagnosis

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Map: who chooses what, and at which margin?"] --> B{"What do rivals commit to?"}
    B -->|"Price"| C["Price competition"]
    B -->|"Quantity"| D["Cournot rivalry"]
    C --> E{"Does a tiny cut raise profit today?"}
    E -->|"Yes"| F["Undercutting pressure"]
    E -->|"No"| G["Price can stay above cost"]
    H["Locks: differentiation, switching cost,<br/>capacity limit, price matching"] -->|"Weaken the gain from cutting"| E
    D --> I["Price above cost,<br/>output above monopoly level"]
    F --> J{"Is future loss bigger than today's gain?"}
    I --> J
    J -->|"Yes"| K["Tacit collusion can hold"]
    J -->|"No, or known last day"| L["One-day rivalry returns"]
    G --> M["Screen: market power, spillover, hidden information"]
    K --> M
    L --> M
    M --> N["Adjust: let everyone respond to the remedy"]
    N --> O["Flip: which fact would overturn the forecast?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Price competition** vs **Cournot** | Sellers set prices and can serve whoever arrives | Sellers commit quantities, then one price clears the market | Predicting price at cost just because goods are identical |
| **Monopoly** vs **Cournot** | One seller, or a group acting as one, chooses total output | Each seller chooses its own output, taking the rival's as given | Forgetting that each Cournot seller ignores the rival's price loss |
| **Capacity as a lock** vs **capacity as a choice** | Capacity is already fixed and you are asking about today's price | Sellers are deciding how much to be able to sell | Treating a current limit as permanent |
| **Price-match guarantee** vs **tacit collusion** | The seller's stated policy automatically removes the gain from cutting | High prices rest on the threat of a later response | Calling any matching prices an agreement |
| **A lock** vs **repetition** | Cutting does not pay even today | Cutting pays today but costs more later | Removing the wrong support and expecting prices to fall |
| **Market power** vs **spillover** | A seller restricts output to keep price high | Outsiders bear a cost that the seller ignores, so output tends to be too high | Fixing one and worsening the other |

### Interleaved Practice Set

> [!question] Problem 1: The two ice carts  
> Two carts sell identical bags of ice. Each bag costs $2 to supply. Both charge $5, and 100 buyers (one bag each) split evenly. Buyers move at once to a cheaper cart.
>
> Does cutting to $4.99 pay if each cart can serve (a) all 100 buyers, (b) at most 60, (c) at most 50?

> [!check]- Answer & Why  
> At $5, each cart earns 50 × $3 = **$150**.
>
| Capacity | Sales after cut | Profit after cut | Cut? |
| --- | --- | --- | --- |
| 100 | 100 | $299.00 | Yes |
| 60 | 60 | $179.40 | Yes |
| 50 | 50 | $149.50 | No |
>
> **Why:** a cut pays only if the extra units won outweigh the penny lost on units already sold. A capacity limit stops this cut only if it leaves too little room to win extra buyers. "There is a limit" is not enough; check how tight it is.

> [!question] Problem 2: The quiet understanding  
> Two sellers of identical gravel choose quantities each day. Price is P = 14 − total quantity, and cost is $2 per unit. They could each make 3 units (half the monopoly output). A cheat is seen after one day, after which both play Cournot forever.
>
> Can the 3-and-3 arrangement hold if the chance of meeting again, p, is 0.9? What if it is 0.5?

> [!check]- Answer & Why
>
> 1. **Cooperate:** total is 6, price is $8, and each earns 3 × $6 = **$18**.
> 2. **Cheat:** if the rival makes 3, your residual demand is P = 11 − q. Setting 11 − 2q = 2 gives q = 4.5. Price is $6.50 and profit is **$20.25**.
> 3. **Punishment:** each Cournot seller makes 4, price is $6, and each earns **$16**.
>
> So G = 20.25 − 18 = **$2.25** and L = 18 − 16 = **$2**.
>
> - p = 0.9: L × p/(1−p) = $18, which exceeds $2.25, so cooperation **holds**.
> - p = 0.5: L × p/(1−p) = $2, which is below $2.25, so cheating **pays**.
>
> **Why:** the same market gives different outcomes because the value of the future differs.

> [!question] Problem 3: The fuel price app  
> Two stations have posted matching high prices for months. The city now requires every price change to appear instantly on a public app. A councillor says, "Prices are sure to fall."
>
> Is that right?

> [!check]- Answer & Why  
> **Not necessarily.** The app can push in two directions:
>
> - **Buyers** find the cheaper station more easily, so a cut wins more sales. This pushes prices down.
> - **Sellers** spot a cut immediately, so they can respond sooner. This shrinks the gain from cheating and helps high prices hold.
>
> **Flip condition:** a fall is more likely if many drivers use the app and can easily switch. High prices are more likely to persist if few drivers use it while the stations watch it closely.
>
> Matching prices before the rule also do not prove an agreement.

> [!question] Problem 4: The only cement plant  
> A town's only cement seller faces P = 20 − Q. Production costs $4 per unit, and dust causes another $4 of harm per unit to neighbours. The town proposes a $4 charge per unit, with no other change.
>
> Does total surplus rise?

> [!check]- Answer & Why  
> **No, it falls.**
>
| Case | Output | Price | Total surplus, after harm |
| --- | --- | --- | --- |
| Monopoly, no charge | 8 | $12 | 64 |
| Monopoly, $4 charge | 6 | $14 | 54 |
| Best output | 12 | $8 | 72 |
>
> Surplus here is buyers' value minus production cost and harm, so it equals 12Q − Q²/2. The charge itself is only a transfer.
>
> **Why:** market power already holds output below the best level. The charge pushes it further down. With competitive sellers, the same charge would move output from 16 to the best level of 12.

### Novel Transfer Challenge

> [!question] The last month of the island ferries  
> Two companies run the only ferries to an island. About 100 people cross each day, and each would pay up to $10. Each company has room for 60, and carrying one more passenger costs $2. The cheaper ferry fills first.
>
> Both have charged $10 for three years. The government now announces that the harbour will close permanently in exactly 30 days.
>
> 1. Do three years of matching fares prove collusion?
> 2. What does the closing date change?
> 3. Will fares settle at $2?
> 4. Name one fact that would change your forecast.

> [!check]- Answer & Why  
> **1. No.** Matching fares alone do not show an agreement. Repeated rivalry could support them without one, but you need evidence about how each firm reacts to cuts.
>
> **2. The future threat unravels.** On day 30 there is nothing left to punish with. Knowing this, the firms have no credible reward for restraint on day 29, and so on backward. This assumes both firms reason this way.
>
> **3. No.** A cut from $10 still pays: 60 × $7.99 = $479.40, compared with 50 × $8 = $400. But a company that stays at $10 can still carry the 40 people its rival has no room for, earning 40 × $8 = **$320**.
>
> Undercutting beats that only while the fare is above about **$7.33**, because 60 × (fare − 2) must exceed 320. Below that, jumping back to $10 is better. So fares have no single stable resting point in this setup. Expect them to move around above cost, not settle at $2.
>
> **4. Possible answers:**
>
> - If each ferry could carry all 100, a tiny cut would win the whole market, pushing fares toward $2.
> - If each could carry only 50, this cut would no longer pay, and $10 could hold without any threat.
> - If passengers were strongly loyal to one company, a small cut might win too few of them.
>
> **The lesson:** ending repetition removes one support for high fares. It does not remove the capacity limit. Check each support separately.
