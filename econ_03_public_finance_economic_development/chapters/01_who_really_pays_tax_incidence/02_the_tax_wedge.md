## The Tax Wedge

### Advance Organizer

**Where you are.** Chapter 1 asks who really pays a tax. You have seen that the law can name one payer while the market puts the cost on another. Now you will calculate where the cost lands.

**What you need first:**

- **From "The Law Picks One Payer, the Market Another":** *statutory incidence* is who the law tells to pay, *economic incidence* is who actually ends up poorer, and *tax shifting* is moving that cost to someone else through a changed price.
- **From "Who Buys, Who Sells, and at What Price":** each buyer has a highest price they will pay, each seller has a cost (the lowest price they will accept), and the *market-clearing price* makes the number of willing buyers equal the number of willing sellers.

**The path.** First you need **two prices**, because one number cannot show both what a buyer pays and what a seller keeps once there is a tax. Then you can measure the **gap** between them. Only then can you test whether it matters **who gets the bill**.

All markets and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> Seven people might each buy one lunch box, and seven stalls might each sell one.
>
| Buyers' highest prices | $10, $9, $8, $7, $6, $5, $4 |
| --- | --- |
| **Sellers' costs** | **$2, $3, $4, $5, $6, $7, $8** |
>
> Without a tax, the price is $6 and 5 boxes are sold. The city now charges **$2 on every box sold** and sends the bill to the stalls.
>
> 1. What will a buyer pay: $6, $7, or $8?
> 2. If the city billed buyers instead, would buyers end up worse off, better off, or the same?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **$7.** At $8 only 3 people will buy. A stall would keep $8 − $2 = $6, so 5 stalls would want to sell. Two stalls would be left without customers, which pushes the price down.
> 2. **The same.** The bill changes which price is written on the sign. It does not change what buyers finally pay or what sellers finally keep. You will show both results below.

### Concrete-to-Abstract Model

#### Step 1: The market without a tax

Count who is willing at each price. Someone who exactly breaks even is counted as willing.

| Price | Willing buyers | Willing sellers | Result |
| --- | --- | --- | --- |
| $5 | 6 | 4 | Too few boxes |
| **$6** | **5** | **5** | **Clears** |
| $7 | 4 | 6 | Too many boxes |

This is a **competitive** market: we treat it as having many buyers and sellers, none able to set the price alone. The seven on each side are a small stand-in.

#### Step 2: Split the price in two

This tax is a **per-unit tax**: a fixed amount of money on each item sold.

- **Buyer price** ($P_B$): everything the buyer hands over for one box, including any tax.
- **Seller price** ($P_S$): what the seller keeps from that box, after any tax.

With no tax, these are the same number, $6. With the tax, $2 of what the buyer hands over goes to the city before the seller can keep it.

#### Step 3: The wedge

The **tax wedge** is the gap the tax puts between the two prices:

$$
P_B - P_S = t
$$

Here $t$ is the tax per box, $2. Now search for the pair of prices, $2 apart, where buyers and sellers match. Buyers look at $P_B$. Sellers look at $P_S$.

| $P_S$ | $P_B = P_S + 2$ | Willing buyers | Willing sellers |
| --- | --- | --- | --- |
| $4 | $6 | 5 | 3 |
| **$5** | **$7** | **4** | **4** |
| $6 | $8 | 3 | 5 |

So 4 boxes are sold, buyers pay $7, and sellers keep $5. Compared with $6 before, buyers lose $1 per box and sellers lose $1 per box. The city collects $2 × 4 = $8.

Notice that the city collects on the **4 boxes still sold**, not the 5 sold before.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 530 345" role="img" aria-label="A two dollar tax wedge between the demand and supply lines at four lunch boxes">  
<title>The tax wedge (svg_diagram)</title>  
<rect x="0" y="0" width="530" height="345" fill="`#ffffff`" />  
<rect x="110" y="125" width="200" height="50" fill="`#fde7b0`" />  
<line x1="110" y1="300" x2="495" y2="300" stroke="`#222222`" stroke-width="1.5" />  
<line x1="110" y1="300" x2="110" y2="35" stroke="`#222222`" stroke-width="1.5" />  
<line x1="160" y1="50" x2="460" y2="200" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="160" y1="250" x2="460" y2="100" stroke="`#2e7d32`" stroke-width="3" />  
<line x1="110" y1="125" x2="310" y2="125" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="110" y1="150" x2="360" y2="150" stroke="`#999999`" stroke-dasharray="2 4" />  
<line x1="110" y1="175" x2="310" y2="175" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="310" y1="125" x2="310" y2="175" stroke="`#c62828`" stroke-width="6" />  
<circle cx="360" cy="150" r="4" fill="`#222222`" />  
<line x1="310" y1="95" x2="310" y2="120" stroke="`#c62828`" stroke-width="1" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="104" y="129" text-anchor="end">Buyers pay $7</text>  
<text x="104" y="154" text-anchor="end">No tax: $6</text>  
<text x="104" y="179" text-anchor="end">Sellers keep $5</text>  
<text x="310" y="90" text-anchor="middle" fill="`#c62828`">Wedge = $2</text>  
<text x="210" y="168" text-anchor="middle">City: $2 × 4 = $8</text>  
<text x="465" y="204" fill="`#1f5fbf`">Demand</text>  
<text x="465" y="100" fill="`#2e7d32`">Supply</text>  
<text x="160" y="316" text-anchor="middle">1</text>  
<text x="210" y="316" text-anchor="middle">2</text>  
<text x="260" y="316" text-anchor="middle">3</text>  
<text x="310" y="316" text-anchor="middle">4</text>  
<text x="360" y="316" text-anchor="middle">5</text>  
<text x="410" y="316" text-anchor="middle">6</text>  
<text x="460" y="316" text-anchor="middle">7</text>  
<text x="300" y="336" text-anchor="middle">Lunch boxes sold</text>  
<text x="110" y="25" text-anchor="middle">Price per box</text>  
</g>  
</svg>

*The lines smooth the two lists. The wedge fits where the gap from supply up to demand is exactly $2.*

**The same search with equations.** The lines are $Q = 11 - P_B$ for buyers and $Q = P_S - 1$ for sellers, where $Q$ is the number of boxes. Substitute $P_B = P_S + 2$:

$$
11 - (P_S + 2) = P_S - 1
$$

This gives $P_S = 5$, so $P_B = 7$ and $Q = 4$. It matches the table.

> [!question] Checkpoint  
> Keep the same lunch box lists, but make the tax $4. Find the quantity, $P_B$, and $P_S$. Say why buyers and sellers look at different prices.

> [!check]- Answer & Why  
> **3 boxes, $P_B$ = $8, $P_S$ = $4.** Three buyers will pay at least $8, and three sellers have costs of $4 or less.
>
> Buyers care about what leaves their pocket. Sellers care about what stays in theirs. The tax makes those two amounts differ by $4. If this was hard, redo the Step 3 table with a gap of 4.

#### Step 4: Move the bill

To **remit** a tax means to physically hand the money to the government. The **posted price** is the number on the sign, which is paid to the seller.

**If stalls remit,** each stall needs its cost plus $2. The asking prices become $4, $5, $6, $7, $8, $9, $10. The market clears at a posted price of **$7**, with 4 willing on each side.

**If buyers remit,** each buyer must save $2 of their limit for the city. The most they will pay the stall becomes $8, $7, $6, $5, $4, $3, $2. The market clears at a posted price of **$5**, with 4 willing on each side.

```mermaid
flowchart TD
    T["Tax of $2 per box"] --> S["Stalls remit"]
    T --> B["Buyers remit"]
    S --> S1["Posted price $7<br/>Stall sends $2 to city"]
    B --> B1["Posted price $5<br/>Buyer sends $2 to city"]
    S1 --> R["Same result<br/>Buyer pays $7, seller keeps $5<br/>4 boxes, city gets $8"]
    B1 --> R
```

This is **invariance to who remits**: in this competitive case, moving the bill leaves the quantity, the buyer price, the seller price, and the revenue unchanged.

**Why it must happen.** Take one buyer whose limit is $b$ and one seller whose cost is $c$. Call the posted price $P$.

| Who remits | Posted prices both accept | A trade is possible when |
| --- | --- | --- |
| Seller | $c + t \le P \le b$ | $b - c \ge t$ |
| Buyer | $c \le P \le b - t$ | $b - c \ge t$ |

The symbol $\le$ means "is no more than," and $\ge$ means "is at least." In both rows, the buyer must value the box above the seller's cost by enough to cover the tax. **Who carries the money to the city does not enter that test.** The posted price simply adjusts by the amount of the tax.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a $1 tax on juice

| Buyers' highest prices | $5.75, $5.50, $5.25, $5.00, $4.75 |
| --- | --- |
| **Sellers' costs** | **$2.75, $3.50, $4.25, $5.00, $5.75** |

The city puts a $1 tax on each cup, billed to sellers.

| Action | Result | Why this step |
| --- | --- | --- |
| 1. Clear the market with no tax | $5.00, 4 cups | You need a "before" to compare with |
| 2. Write the wedge | $P_B = P_S + 1$ | The tax separates paid from kept |
| 3. Find matching counts | $P_S$ = $4.25, $P_B$ = $5.25, 3 cups | 3 buyers and 3 sellers are willing |
| 4. Compare with before | Buyers +$0.25, sellers −$0.75 | This is the economic incidence per cup |
| 5. Check the sum | $0.25 + $0.75 = $1 | The two changes must fill the wedge |
| 6. Find revenue | $1 × 3 = $3 | Only cups actually sold are taxed |

> [!warning] Misconception 1: "A $1 tax raises the buyer's price by exactly $1"  
> Test it. A full $1 rise would make $P_B$ = $6.00. No buyer on the list will pay that, so sales would be zero, while sellers keeping $5.00 would still want to sell 4 cups. That price cannot last.
>
> Here the buyer price rises by only **$0.25**. The lunch box case split its tax equally, but this one does not. **Half each is not a rule either.** Find the split from both lists. The next unit explains what shapes it.

#### Faded practice: you finish it

> [!question] A $3 tax, billed to buyers
>
| Buyers' highest prices | $16, $14, $12, $10, $8, $6 |
| --- | --- |
| **Sellers' costs** | **$4, $5, $6, $7, $8, $9** |
>
> Done for you: without a tax, the price is **$8** and **5** units are sold.
>
> Your turn:
>
> 1. Rewrite the most each buyer will pay the seller: $13, __, __, __, __, __
> 2. Find the posted price and quantity.
> 3. Find $P_B$, $P_S$, each side's change, and revenue.
> 4. Predict the posted price if sellers remit instead.

> [!check]- Answer & Why
>
> 1. **$13, $11, $9, $7, $5, $3.** Each buyer holds back $3 for the city.
> 2. **Posted price $7, 4 units.** Four buyers will pay the seller at least $7, and four sellers have costs of $7 or less.
> 3. **$P_B$ = $10, $P_S$ = $7.** Buyers pay $2 more than before and sellers keep $1 less. Revenue is $3 × 4 = $12. The check is $2 + $1 = $3.
> 4. **$10.** The sign now includes the tax, but buyers still pay $10 and sellers still keep $7.

> [!warning] Misconception 2: "Bill the sellers, and sellers bear the tax"  
> In the faded example, the law names **buyers**, yet sellers lose $1 per unit because the posted price falls from $8 to $7. If the law named **sellers**, buyers would still lose $2 because the posted price would rise to $10.
>
> A changed posted price is how the cost moves. To judge incidence, compare $P_B$ and $P_S$ with the no-tax price. Reading the name on the bill is not enough.

### Exit Check (Production & Transfer)

> [!question] Judge this proposal  
> A council proposes a **$15 charge per room-night**, billed to hosts. A supporter says, "Guests will pay nothing." An opponent says, "Bill guests instead, so hosts pay nothing." Assume a competitive market.
>
| Guests' highest prices | $100, $95, $90, $85, $80, $75 |
| --- | --- |
| **Hosts' costs** | **$40, $50, $60, $70, $80, $90** |
>
> 1. Find the nights rented and the price before and after the charge.
> 2. Find the posted price under each billing plan.
> 3. In two or three sentences, explain to both speakers what is wrong with their claims.

> [!check]- Answer & Why
>
> 1. **Before:** $80 and 5 nights. **After:** 4 nights, guests pay $85, hosts keep $70. Guests pay $5 more and hosts keep $10 less. The city collects $15 × 4 = $60.
> 2. **Hosts billed:** $85. **Guests billed:** $70, plus $15 paid to the city.
> 3. A model explanation: "The charge puts a $15 gap between what guests pay and what hosts keep. The posted price adjusts to whoever sends the money, so both plans leave guests paying $85 and hosts keeping $70. Each group bears part of the cost under either plan."
>
> A complete answer links **wedge → price adjustment → same final prices**. If you only said "it's the same," revisit the pair test in Step 4.

### Retention Anchors

**Core primitives**

- **Buyer price** $P_B$: all the buyer pays.
- **Seller price** $P_S$: what the seller keeps.
- **Tax wedge:** $P_B - P_S = t$.
- **Remit:** hand the tax to the government.

**Causal chain**

Per-unit tax → gap between $P_B$ and $P_S$ → quantity and prices adjust until buyers and sellers match → compare with the no-tax price to see who bears it.

**Boundary conditions**

- Invariance was shown for a **competitive** market where the posted price is free to move, everyone accounts for the full tax, and the same tax is collected in full under either billing plan. Do not assume it beyond these conditions without further argument.
- The buyer's price rise is **not automatically** equal to the tax, or to half of it.
- Revenue is the tax per unit × the quantity sold **after** the tax.

**One line to keep:** the law chooses who sends the money; in this competitive case, the two lists and the size of the tax determine who bears it.
