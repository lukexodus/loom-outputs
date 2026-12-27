## Monopoly Output and Markup

### Advance Organizer

**Where you are:** Chapter 4, Market Power and Industrial Organization. A seller has *market power* when it can raise its price without losing every customer.

**What you already have:**

- **Straight-line rules:** A price-quantity rule is a line, and you find where two lines meet by setting them equal.
- **Winners-and-losers ledger:** To judge a change, list each group's gain or loss and then add them up.
- **The only pharmacy in town:** A single seller must cut its price to sell more, so *marginal revenue* (the extra revenue from one more sale) is below the price.

**The problem solved here:** How much will a single seller produce, what will it charge, and which worthwhile sales never happen?

> [!question] Entry Prediction  
> A town's only pharmacy pays $5 for each bottle of allergy medicine. The most any customer would pay is $18. It must post one price for everyone. Which price earns the most: **(a)** $18, **(b)** something between $5 and $18, or **(c)** $5? Why?

> [!check]- Answer & Why  
> **(b).** At $18, the margin on each bottle is large but very few people buy. At $5, many buy but the pharmacy earns nothing on each bottle. The best price balances **money per sale** against **number of sales**.

---

### Concrete-to-Abstract Model

#### The case: eight customers

Each customer wants at most one bottle per day. Their *willingness to pay* (the most each would pay) is:

| Ana | Ben | Cara | Dan | Eli | Fe | Gio | Hana |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $18 | $16 | $14 | $12 | $10 | $8 | $6 | $4 |

Assume a customer buys when the price is at or below this amount. *Marginal cost* (MC), the added cost of one more bottle, is $5.

| Bottles | Highest price that sells them | Revenue | Marginal revenue (MR) | MC | Profit* |
| --- | --- | --- | --- | --- | --- |
| 1 | $18 | $18 | $18 | $5 | $13 |
| 2 | $16 | $32 | $14 | $5 | $22 |
| 3 | $14 | $42 | $10 | $5 | $27 |
| **4** | **$12** | **$48** | **$6** | **$5** | **$28** |
| 5 | $10 | $50 | $2 | $5 | $25 |
| 6 | $8 | $48 | −$2 | $5 | $18 |
| 7 | $6 | $42 | −$6 | $5 | $7 |
| 8 | $4 | $32 | −$10 | $5 | −$8 |

*Revenue minus the $5 per bottle, before fixed bills such as rent.

#### Why it stops at four

- **Fourth bottle:** it adds $6 of revenue and $5 of cost, so profit rises by $1. Sell it.
- **Fifth bottle:** Eli pays $10, but the price for the first four customers falls by $2 each, a loss of $8. MR is $10 − $8 = $2, which is less than the $5 cost. Do not sell it.

This is the **marginal revenue equals marginal cost rule**: expand while MR is above MC, and stop where further units would bring in less than they cost. With whole units, MR may skip past MC without ever equaling it. Sell the last unit whose MR still covers MC.

The **markup** is the gap between price and marginal cost. Here it is $12 − $5 = **$7 per bottle**.

#### The structure

```mermaid
flowchart TD
    A["Consider one more sale"] --> B["Gain: price from the new buyer"]
    A --> C["Loss: price cut on earlier units"]
    B --> D["Marginal revenue = gain minus loss"]
    C --> D
    D --> E{"Does MR cover MC?"}
    E -- "Yes: sell it, check the next" --> A
    E -- "No" --> F["Stop before this unit"]
    F --> G["Read the price from demand"]
    G --> H["Markup = price minus MC"]
    G --> I["Some buyers who value it above cost are priced out"]
    I --> J["Monopoly deadweight loss"]
```

#### The trades that never happen

Eli, Fe and Gio each value a bottle above the $5 it costs to supply, yet none of them buys. Each blocked sale could have made someone better off without making anyone worse off, **if** that buyer could have been served at a suitable price while everyone else's deal stayed the same. The single posted price prevents this.

**Monopoly deadweight loss** is the total gain lost on those blocked sales:

$$
(10-5)+(8-5)+(6-5)=\$9
$$

Hana is not part of the loss. She values the bottle at $4, less than it costs.

Now use the ledger. *Surplus* is the gain from trading: for a buyer, willingness to pay minus price; for the seller here, price minus marginal cost. Compare a price equal to cost with the monopoly price.

| Group | Price $5 (7 sold) | Price $12 (4 sold) | Change |
| --- | --- | --- | --- |
| Buyers' surplus | $49 | $12 | −$37 |
| Pharmacy's surplus | $0 | $28 | +$28 |
| **Total surplus** | **$49** | **$40** | **−$9** |

Of the buyers' $37 loss, $28 is a **transfer** to the pharmacy. The other $9 is **destroyed value** that nobody receives.

#### From a table to a straight line

Write demand as $P = a - bQ$, where $P$ is price, $Q$ is quantity, $a$ is the price at which sales reach zero, and $b$ is how far price must fall to sell one more unit.

Start at quantity $Q$ and sell a small extra amount $h$:

| Effect | Amount |
| --- | --- |
| Revenue gained on the extra amount | $h \times (a - bQ - bh)$ |
| Revenue lost on earlier units | $Q \times bh$ |
| Net gain **per extra unit** (subtract, then divide by $h$) | $a - 2bQ - bh$ |

As $h$ becomes tiny, the last term $bh$ nearly vanishes:

$$
MR = a - 2bQ
$$

MR starts at the same height as demand and **falls twice as fast**. Use this for quantities that are large or finely divisible. For a few whole units, use the table.

**The invariant:**

1. Choose **quantity** where $MR = MC$.
2. Go up to **demand** to find the price.
3. Markup $= P - MC$.
4. Find the efficient quantity where demand price $= MC$.
5. Deadweight loss is the area between demand and MC, from the monopoly quantity to the efficient quantity.

The efficient benchmark here assumes that no one outside the trade is helped or harmed.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the only ferry to an island

Daily demand is $P = 30 - 0.1Q$. Each extra rider costs the owner $6, and the boat has spare seats.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find MR | $MR = 30 - 0.2Q$ | A lower fare also applies to earlier riders. |
| 2. Set MR = MC | $30 - 0.2Q = 6$, so $Q = 120$ | Past this point, a rider adds less revenue than cost. |
| 3. Price from **demand** | $P = 30 - 0.1(120) = \$18$ | Demand shows what riders will pay for 120 trips. |
| 4. Markup | $18 - 6 = \$12$ | This is the price above the cost of one more rider. |
| 5. Efficient quantity | $30 - 0.1Q = 6$, so $Q = 240$ | Every rider valuing the trip at $6 or more should travel. |
| 6. Deadweight loss | $\tfrac12 (12)(240-120) = \$720$ | This is the triangle of blocked gains. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 410" role="img" aria-label="Ferry market showing monopoly output, price, profit and deadweight loss (svg_diagram)" style="max-width:100%;height:auto">  
<title>Island ferry: monopoly price, markup and deadweight loss (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="410" fill="`#ffffff`" />  
<polygon points="70,50 70,170 262,170" fill="`#cfe2f7`" />  
<rect x="70" y="170" width="192" height="120" fill="`#d5efd5`" />  
<polygon points="262,170 454,290 262,290" fill="`#f8c9b8`" />  
<path d="M70 40 L70 350 L580 350" fill="none" stroke="`#222222`" stroke-width="2" />  
<line x1="70" y1="50" x2="550" y2="350" stroke="`#1f5fa8`" stroke-width="3" />  
<line x1="70" y1="50" x2="310" y2="350" stroke="`#7a3fa0`" stroke-width="3" />  
<line x1="70" y1="290" x2="550" y2="290" stroke="`#b03a2e`" stroke-width="3" />  
<line x1="262" y1="170" x2="262" y2="350" stroke="`#444444`" stroke-dasharray="5 4" />  
<line x1="454" y1="290" x2="454" y2="350" stroke="`#444444`" stroke-dasharray="5 4" />  
<circle cx="262" cy="170" r="5" fill="`#222222`" />  
<circle cx="262" cy="290" r="5" fill="`#222222`" />  
<circle cx="454" cy="290" r="5" fill="`#222222`" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="40" y="28">Price ($)</text>  
<text x="62" y="54" text-anchor="end">30</text>  
<text x="62" y="174" text-anchor="end">18</text>  
<text x="62" y="294" text-anchor="end">6</text>  
<text x="262" y="368" text-anchor="middle">120</text>  
<text x="454" y="368" text-anchor="middle">240</text>  
<text x="550" y="368" text-anchor="middle">300</text>  
<text x="320" y="394" text-anchor="middle">Riders per day</text>  
<text x="128" y="78">Demand</text>  
<text x="316" y="342">MR</text>  
<text x="556" y="294">MC</text>  
<text x="272" y="162">Monopoly: 120 riders, $18</text>  
<text x="464" y="280">Efficient: 240</text>  
<text x="180" y="308">MR = MC</text>  
<text x="76" y="160">CS $720</text>  
<text x="80" y="245">Profit* $1,440</text>  
<text x="272" y="275">Loss $720</text>  
</g>  
</svg>

*CS means consumer (buyers') surplus. Profit is before fixed bills.*

**Check the answer with nearby choices:** 110 riders at $19 earns $1,430. 130 riders at $17 also earns $1,430. At 120 riders and $18, the owner earns $1,440.

#### Misconception repair: "A monopolist charges the highest price it can name"

**The claim is false.** A monopolist can *name* any price, but it cannot force people to buy.

| Ferry fare | Riders | Profit before fixed bills |
| --- | --- | --- |
| $29 | 10 | $230 |
| **$18** | **120** | **$1,440** |
| $8 | 220 | $440 |

Above $18, the extra money from those who still ride is smaller than the profit lost from those who leave. Buyers' *substitutes* (other options, such as a fishing boat or staying home) limit the markup. When buyers respond more strongly to price, the seller generally has less room to charge above cost.

#### Faded practice: your turn

A village has one water-refill station. Demand is $P = 40 - 0.5Q$ jugs per day, and MC is $10.

> [!question] Complete steps 2 to 6
>
> 1. $MR = 40 - Q$ (given)
> 2. Monopoly quantity: $40 - Q = __$
> 3. Price: $\_\_$
> 4. Markup: $\_\_$
> 5. Efficient quantity: $\_\_$
> 6. Deadweight loss: $\_\_$

> [!check]- Answer & Why  
> 2. $40 - Q = 10$, so $Q = 30$. Choose output by comparing MR with MC.  
> 3. $P = 40 - 0.5(30) = \$25$. Read price from demand. MR at this quantity is only $10.  
> 4. $25 - 10 = \$15$.  
> 5. $40 - 0.5Q = 10$, so $Q = 60$.  
> 6. $\tfrac12(15)(60-30) = \$225$. These 30 unsold jugs were worth at least as much to buyers as they cost to supply.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says, "The pharmacy's deadweight loss is the extra money customers pay it." Correct the claim, and explain why the pharmacy does not simply serve Eli.

> [!check]- Answer & Why  
> Extra money paid to the pharmacy is a **transfer**: buyers lose it and the seller gains it. Deadweight loss is the $9 of gains that disappear because Eli, Fe and Gio do not buy.
>
> Serving Eli with one posted price requires cutting the price from $12 to $10 for everyone. The new sale brings $10, but the four earlier sales lose $8 in total. The extra revenue of $2 does not cover the $5 cost. Eli's trade creates value overall but lowers the pharmacy's profit.

> [!question] 2. A new regulation  
> A campus has one approved graduation-photo seller. Each photo package costs it $7 to make. Six students would pay at most $30, $26, $22, $18, $14 and $10, one package each. The school now charges the seller a new $8 fee per package and keeps the money. Assume nobody outside these trades is affected.
>
> Find the quantity and price before and after the fee. What happens to deadweight loss, and why?

> [!check]- Answer & Why
>
| Packages | Price | Revenue | MR |
| --- | --- | --- | --- |
| 1 | $30 | $30 | $30 |
| 2 | $26 | $52 | $22 |
| 3 | $22 | $66 | $14 |
| 4 | $18 | $72 | $6 |
| 5 | $14 | $70 | −$2 |
| 6 | $10 | $60 | −$10 |
>
> **Before:** MC is $7. The third package has MR of $14 and the fourth only $6, so the seller sells **3 at $22**.
>
> **After:** the seller's MC is $7 + $8 = $15. The third package's $14 no longer covers it, so the seller sells **2 at $26**.
>
> **Deadweight loss:** making a package still uses $7 of resources. The $8 fee moves money to the school and is not a production cost to society.
>
> - Before: $(18-7)+(14-7)+(10-7) = \$21$
> - After: $(22-7)+(18-7)+(14-7)+(10-7) = \$36$
>
| Group | Change in surplus |
| --- | --- |
| Students | −$8 |
| Photo seller | −$23 |
| School | +$16 |
| **Total** | **−$15** |
>
> The fee worsens a market that was already selling too little. The answer could differ if production harmed outsiders, because that harm would belong in the true social cost.

---

### Retention Anchors

**Core primitives**

- **MR = MC rule:** chooses the quantity.
- **Demand:** sets the price for that quantity.
- **Markup:** $P - MC$.
- **Monopoly deadweight loss:** gains from worthwhile trades that the monopoly price blocks.

**Causal chain**

One price for all → selling more cuts the price on earlier units → MR falls below price → output stops while some buyers still value the good above its cost → deadweight loss.

**Boundary conditions**

- These results assume **one price for every buyer**.
- $MR = a - 2bQ$ applies to **straight-line demand**.
- Monopoly quantity being half the efficient quantity also requires **constant MC**, as in these line examples.
- Profit figures exclude fixed bills. Such bills do not change the best quantity as long as operating remains worthwhile.
- Harm or benefit to outsiders changes the efficient benchmark.

**Carry forward:** What might change if the seller did not have to charge every buyer the same price?
