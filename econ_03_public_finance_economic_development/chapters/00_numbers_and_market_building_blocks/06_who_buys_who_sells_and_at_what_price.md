## Who Buys, Who Sells, and at What Price

### Advance Organizer

**Where this sits:** Chapter 0, the building blocks. Later units put taxes and subsidies into markets, and this unit builds the market they go into.

**What you need:** adding, subtracting and comparing numbers, plus your everyday experience that some prices are too high for you to buy.

**Problem solved:** you have a list of possible buyers and a list of possible sellers. Who ends up trading, and at what price?

> [!question] Entry Prediction  
> At a town market, five people might each buy **one** basket of mangoes. Five sellers each have **one** basket. The baskets are identical.
>
| Buyer | Most they will pay | Seller | Least they will accept |
| --- | --- | --- | --- |
| Ben | ₱90 | Rey | ₱60 |
| Ella | ₱40 | Tess | ₱95 |
| Ana | ₱100 | Pia | ₱30 |
| Dan | ₱55 | Sol | ₱75 |
| Cora | ₱80 | Quin | ₱45 |
>
> Commit to three answers: How many baskets get sold? At roughly what price? If Tess announces ₱120, will she get it?

> [!check]- Answer & Why  
> **Three baskets**, at a price from **₱60 to ₱74** (in whole pesos). **Tess does not get ₱120.**
>
> A sale needs a buyer and a seller who both agree. Only in that price range do the number of willing buyers and willing sellers match. No buyer on the list will pay more than ₱100, so Tess can *ask* ₱120 but cannot *collect* it.

### Concrete-to-Abstract Model

#### Step 1: Each person has a limit

- A buyer's **willingness to pay** is the highest price at which that buyer still buys. Ana buys at ₱100 or less.
- A seller's **cost** is what it takes to supply the unit, such as picking and hauling, spent only if the sale happens. It is the lowest price the seller accepts. Pia sells at ₱30 or more.

So a trade can satisfy both people only if

$$
\text{seller's cost} \le \text{price} \le \text{buyer's willingness to pay}
$$

In this unit, someone facing a price exactly equal to their limit still agrees to trade.

#### Step 2: Try a price and count

Call out a price. Count the buyers whose limit reaches it, and the sellers whose cost it covers. Each trade needs one of each, so **the number of trades is the smaller count**.

| Price | Willing buyers | Willing sellers | Trades |
| --- | --- | --- | --- |
| ₱35 | 5 | 1 | 1 |
| ₱50 | 4 | 2 | 2 |
| **₱65** | **3** | **3** | **3** |
| ₱85 | 2 | 4 | 2 |
| ₱100 | 1 | 5 | 1 |

A **market-clearing price** is a price at which the number of units buyers want to buy equals the number sellers want to sell. ₱65 is one.

#### Step 3: Why prices tend to move there

At ₱85, four sellers want to sell but only two buyers want to buy. Two sellers will be left holding mangoes, so a left-out seller has a reason to ask less.

At ₱50, four buyers chase two baskets. A left-out buyer who can pay more has a reason to offer more.

```mermaid
flowchart TD
    A["Buyers' limits"] --> C["Try a price"]
    B["Sellers' costs"] --> C
    C --> D{"Compare the two counts"}
    D -- "More willing buyers" --> E["Left-out buyers offer more"]
    D -- "More willing sellers" --> F["Left-out sellers ask less"]
    E --> C
    F --> C
    D -- "Counts equal" --> G["Market-clearing price"]
```

This is a tendency that depends on people being able to see offers and switch between them. In experiments published by economist Vernon Smith in 1962, participants knew only their own limits, yet their trading prices tended to approach the clearing price.

#### Step 4: Sort the lists to find the cut

Sort buyers from highest limit to lowest, and sellers from lowest cost to highest. Then pair them row by row.

| Row | Buyer's limit | Seller's cost | Can they agree? |
| --- | --- | --- | --- |
| 1 | Ana ₱100 | Pia ₱30 | Yes |
| 2 | Ben ₱90 | Quin ₱45 | Yes |
| 3 | Cora ₱80 | Rey ₱60 | Yes |
| 4 | Dan ₱55 | Sol ₱75 | **No** |
| 5 | Ella ₱40 | Tess ₱95 | No |

Three rows work, so there are three trades. The price range comes from the **four people on either side of the cut** (rows 3 and 4):

- **Bottom of the range:** the *larger* of Rey's cost (₱60) and Dan's limit (₱55), which is ₱60.
- **Top of the range:** the *smaller* of Cora's limit (₱80) and Sol's cost (₱75), which is ₱75.

Exactly ₱75 does not work, because Sol would then also agree to sell, making four sellers for three buyers. In whole pesos, the range is ₱60 to ₱74.

#### Step 5: The same lists as a graph

- The **demand curve** shows, for each price, how many units buyers are willing to buy.
- The **supply curve** shows, for each price, how many units sellers are willing to sell.

To read either one, pick a price on the side, then look across to the line to find the number of baskets.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 360" width="100%" role="img">  
 <title>Staircase demand and supply curves for the mango market (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1.5" fill="none">  
 <path d="M70 34 V320 H480" />  
 <path d="M65 268 H70 M65 216 H70 M65 164 H70 M65 112 H70 M65 60 H70 M150 320 V325 M230 320 V325 M310 320 V325 M390 320 V325 M470 320 V325" />  
 </g>  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="60" y="324" text-anchor="end">0</text>  
 <text x="60" y="272" text-anchor="end">20</text>  
 <text x="60" y="220" text-anchor="end">40</text>  
 <text x="60" y="168" text-anchor="end">60</text>  
 <text x="60" y="116" text-anchor="end">80</text>  
 <text x="60" y="64" text-anchor="end">100</text>  
 <text x="150" y="339" text-anchor="middle">1</text>  
 <text x="230" y="339" text-anchor="middle">2</text>  
 <text x="310" y="339" text-anchor="middle">3</text>  
 <text x="390" y="339" text-anchor="middle">4</text>  
 <text x="470" y="339" text-anchor="middle">5</text>  
 <text x="275" y="355" text-anchor="middle">Number of baskets</text>  
 <text x="12" y="22">Price (₱)</text>  
 </g>  
 <path d="M70 60 H150 V86 H230 V112 H310 V177 H390 V216 H470" fill="none" stroke="`#2563eb`" stroke-width="3" />  
 <path d="M70 242 H150 V203 H230 V164 H310 V125 H390 V73 H470" fill="none" stroke="`#ea580c`" stroke-width="3" stroke-dasharray="8 4" />  
 <path d="M310 125 V164" fill="none" stroke="`#16a34a`" stroke-width="7" />  
 <g font-size="12" font-family="sans-serif" text-anchor="middle">  
 <g fill="`#2563eb`">  
 <text x="110" y="53">Ana 100</text>  
 <text x="190" y="79">Ben 90</text>  
 <text x="270" y="105">Cora 80</text>  
 <text x="350" y="171">Dan 55</text>  
 <text x="430" y="210">Ella 40</text>  
 <text x="200" y="22">solid: demand</text>  
 </g>  
 <g fill="`#ea580c`">  
 <text x="110" y="258">Pia 30</text>  
 <text x="190" y="219">Quin 45</text>  
 <text x="270" y="180">Rey 60</text>  
 <text x="350" y="141">Sol 75</text>  
 <text x="430" y="66">Tess 95</text>  
 <text x="340" y="22">dashed: supply</text>  
 </g>  
 <text x="300" y="142" text-anchor="end" fill="`#16a34a`">clearing prices</text>  
 </g>  
</svg>

The green segment, where the two staircases overlap at 3 baskets, is the clearing range found in Step 4. With thousands of buyers and sellers, the steps become so small that economists usually draw smooth lines.

**Why the slopes differ:** as price falls, more buyers' limits are reached, so demand runs downward to the right. As price rises, more sellers' costs are covered, so supply runs upward.

**The invariant:** in every trade, the buyer's limit is at least the price, and the price is at least the seller's cost. At a clearing price, the two counts also match.

### Worked → Faded Practice + Misconception Repair

#### Worked example: used bicycles

Buyers' limits: Lito ₱1,800, Mara ₱3,000, Nico ₱1,200, Ofel ₱2,500.  
Sellers' costs: Uma ₱2,700, Vic ₱1,000, Willa ₱1,500, Xian ₱2,200.

| Action | Result | Why this step |
| --- | --- | --- |
| Sort buyers, high to low | 3,000 · 2,500 · 1,800 · 1,200 | Puts the most willing buyers first |
| Sort sellers, low to high | 1,000 · 1,500 · 2,200 · 2,700 | Puts the cheapest suppliers first |
| Pair row by row | Rows 1 and 2 work; row 3 fails (1,800 < 2,200) | A trade needs limit ≥ cost, so **2 trades** |
| Find the bottom | Larger of 1,500 and 1,800 = 1,800 | Keeps the third buyer out and the second seller in |
| Find the top | Smaller of 2,500 and 2,200 = 2,200 | Keeps the third seller out and the second buyer in |
| Check the ends | ₱1,801 to ₱2,199 | Exactly 1,800 or 2,200 would let a third person in |

Test ₱2,000: Mara and Ofel buy, Vic and Willa sell. Two and two.

> [!question] Faded step: sacks of onions  
> Buyers' limits, already sorted: 900 · 750 · 600 · 500 · 400.  
> Sellers' costs, unsorted: 650 · 300 · 800 · 450 · 550.
>
> 1. Sort the sellers: ___
> 2. Number of trades: ___
> 3. Clearing price range: larger of ___ and ___, up to smaller of ___ and ___
> 4. At ₱620, how many buyers and sellers are willing, and which way is the price pushed?

> [!check]- Answer & Why
>
> 1. 300 · 450 · 550 · 650 · 800.
> 2. **3 trades.** Rows 1 to 3 work (900/300, 750/450, 600/550). Row 4 fails because 500 < 650.
> 3. Larger of **550** and **500**, up to smaller of **600** and **650**, so **₱550 to ₱600**. Both ends are included here: each is the limit of someone who *is* trading, and no extra person joins at either number.
> 4. **2 buyers, 3 sellers.** The price is pushed **down**, because one willing seller has no buyer.

#### Misconception 1: "Sellers can charge whatever they like"

A seller can *post* any price, but a sale also needs a buyer to agree. In the mango market, Tess can write ₱120 on her sign and sell nothing. Even at ₱90, which Ana and Ben could pay, sellers with lower costs can offer them a better price.

A seller who is the *only* source has more room to set a high price. That seller still faces the buyers' limits: a higher price can mean fewer willing buyers.

#### Misconception 2: "Demand means what people want, regardless of price"

Ella may love mangoes, but at ₱65 she is not counted, because her limit is ₱40. **Demand** is the whole price-by-price list of how many units people are willing to buy. The count at one particular price is the **quantity demanded**.

Willingness to pay also depends on what a person *can* pay. A low figure does not prove a low need, which matters when judging public programs.

### Exit Check (Production & Transfer)

> [!question] Fish market  
> Each person buys or sells at most one identical bundle of fish.  
> Buyers' limits: 260 · 240 · 220 · 190 · 170 · 150.  
> Sellers' costs: 140 · 160 · 180 · 210 · 230 · 250.
>
> 1. How many bundles trade at a clearing price, and what is the price range? Explain why ₱230 would tend not to last.
> 2. The council now strictly enforces a rule that no bundle may sell for more than ₱170. How many bundles trade?
> 3. A vendor says, "Demand here is six bundles, because six people want fish." What is wrong with this?

> [!check]- Answer & Why
>
> 1. **3 bundles, ₱191 to ₱209.** Three rows work (260/140, 240/160, 220/180) and the fourth fails (190 < 210). The bottom is the larger of 180 and 190, and the top is the smaller of 220 and 210. Both of those cut numbers belong to people left out, so they are excluded.  
>    At ₱230, only 2 buyers are willing but 5 sellers are, so left-out sellers have a reason to ask less.
> 2. **2 bundles.** At ₱170, five buyers are willing but only two sellers (costs 140 and 160). The smaller count sets the trades. The lower price helps those who get a bundle, but one trade disappears because the seller with cost 180 will not sell. The price no longer settles *which* two of the five buyers are served; a queue, luck or favoritism might.
> 3. The count depends on the price. Six is the quantity demanded at ₱150 or less. At ₱200 it is three, and above ₱260 it is zero.

### Retention Anchors

**Core primitives**

- **Willingness to pay:** a buyer's highest acceptable price.
- **Cost:** a seller's lowest acceptable price.
- **Demand and supply curves:** the number of willing buyers or sellers at each price.
- **Market-clearing price:** the two numbers are equal.

**Causal edges**

- Higher price → the same number or fewer willing buyers.
- Higher price → the same number or more willing sellers.
- More willing buyers than sellers → upward pressure on price.
- More willing sellers than buyers → downward pressure on price.

**Boundary conditions**

- The model assumes identical goods, visible offers, freedom to switch, and no rule blocking the price.
- Clearing can give a **range** of prices, not only one number.
- The three-trade result assumes one common price. With separate private deals at different prices, the mango lists could produce four trades.
- When several people share the same limit at the cut, the counts may match only if someone who is indifferent stays out.
- A clearing price says the counts match. It does not say the outcome is fair or that everyone's needs are met.
