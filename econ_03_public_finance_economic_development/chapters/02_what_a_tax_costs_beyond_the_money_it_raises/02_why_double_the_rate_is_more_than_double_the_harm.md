## Why Double the Rate Is More Than Double the Harm

### Advance Organizer

**Goal.** Given a per-unit tax, you will measure the value it destroys, predict what happens when the rate changes, and compare one place to levy it with another.

**What you bring**

- **Bricked-Up Windows (ch02.it01):** when a tax makes people change what they do, value can be lost that nobody collects.
- **Deriving the Burden Split (ch01.it04):** the side that can respond less bears more of a tax, whoever hands over the money.

**Two terms for today**

- **Tax rate:** here, the dollars charged on each unit sold.
- **Tax base:** everything the rate is charged on, such as hotel nights in one town.

**When the procedure applies:** a tax changes the price of something people can buy or sell more or less of, and you can estimate how much the quantity falls.

### Entry Prediction

> [!question] Predict before reading on  
> A town charges $10 per hotel room-night. Yearly room-nights fall from 40,000 to 35,000. The council proposes $20. Demand and supply are straight lines.
>
> 1. Will tax revenue double?
> 2. Will the destroyed value double?

> [!check]- Answer & Why  
> Neither doubles. Sales fall to 30,000. Revenue rises from $350,000 to $600,000, about 1.7 times. Destroyed value rises from $25,000 to $100,000, **4 times**.
>
> Revenue grows by less than double because fewer nights are left to tax. Destroyed value grows by more because each lost night used to be a low-value one, and a bigger tax also wipes out higher-value nights.

### Conceptual Why + Worked Example

#### First, a real exit

In August 1980, Washington, D.C. put a 6 percent sales tax on gasoline. Prices rose by about 8 cents a gallon, many residents bought fuel in Maryland instead, and District sales fell 27 percent in the first 26 days. The levy had been forecast to raise $13 million a year. In November the City Council voted unanimously to repeal it. [Coveting Thy Neighbors' Taxation - ProQuest +2](https://www.proquest.com/docview/203279455)

A price rise of about 6 percent went with a much larger fall in sales. This is a very elastic response, because the outside option was a short drive away. `[Inference]` Treat the exact size as rough: 26 days of sales is not a careful comparison with what would have happened without the tax.

Not every lost District gallon was destroyed value, since many were simply bought elsewhere. The loss to those drivers was the bother of going out of their way, plus any trips no longer worth making.

#### Step 1: Find the trades that disappear

Now use the hotel town. Let $Q$ be room-nights in thousands.

- Buyers' willingness to pay for the next night (demand): $P_b = 100 - Q$
- Sellers' cost of providing it (supply): $P_s = 20 + Q$
- The tax wedge: $P_b = P_s + t$

|  | No tax | $10 tax |
| --- | --- | --- |
| Room-nights (thousands) | 40 | 35 |
| Buyer pays | $60 | $65 |
| Seller keeps | $60 | $55 |

**Why:** a night happens only if its value to the guest covers its cost **plus** the tax. The 5,000 nights between 35,000 and 40,000 no longer pass that test.

#### Step 2: Value each lost trade

A lost night was worth its willingness to pay minus its cost. Cut the 5,000 lost nights into five slices and read the gain at the middle of each.

| Slice (thousands of nights) | Gain per night | Value lost (thousands) |
| --- | --- | --- |
| 35 to 36 | $9 | $9 |
| 36 to 37 | $7 | $7 |
| 37 to 38 | $5 | $5 |
| 38 to 39 | $3 | $3 |
| 39 to 40 | $1 | $1 |
| **Total** | average $5 | **$25** |

**Why the average is half the tax:** the first night lost was worth almost $10 more than it cost, just short of the tax. The last was worth almost nothing above cost. With straight lines, the gains fall evenly between the two.

#### Step 3: See the triangle

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" width="100%" role="img" aria-label="Lost-trade triangles at taxes of 10 and 20 dollars (svg_diagram)" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Lost-trade triangles at taxes of 10 and 20 dollars (svg_diagram)</title>  
<line x1="80" y1="370" x2="570" y2="370" stroke="currentColor" />  
<line x1="80" y1="370" x2="80" y2="20" stroke="currentColor" />  
<polygon points="240,115 240,285 400,200" fill="`#d64535`" fill-opacity="0.18" stroke="`#d64535`" stroke-width="2" />  
<polygon points="320,157.5 320,242.5 400,200" fill="`#d64535`" fill-opacity="0.35" stroke="`#d64535`" stroke-width="2" />  
<line x1="240" y1="200" x2="320" y2="157.5" stroke="`#d64535`" stroke-dasharray="5 4" />  
<line x1="240" y1="200" x2="320" y2="242.5" stroke="`#d64535`" stroke-dasharray="5 4" />  
<line x1="80" y1="30" x2="560" y2="285" stroke="`#2f7be0`" stroke-width="3" />  
<line x1="80" y1="370" x2="560" y2="115" stroke="`#d9730d`" stroke-width="3" />  
<text x="345" y="205" text-anchor="middle" font-weight="bold">1</text>  
<text x="267" y="163" text-anchor="middle" font-weight="bold">2</text>  
<text x="267" y="248" text-anchor="middle" font-weight="bold">3</text>  
<text x="294" y="205" text-anchor="middle" font-weight="bold">4</text>  
<text x="500" y="240">Demand</text>  
<text x="505" y="115">Supply</text>  
<text x="72" y="119" text-anchor="end">70</text>  
<text x="72" y="162" text-anchor="end">65</text>  
<text x="72" y="204" text-anchor="end">60</text>  
<text x="72" y="247" text-anchor="end">55</text>  
<text x="72" y="290" text-anchor="end">50</text>  
<text x="240" y="388" text-anchor="middle">30</text>  
<text x="320" y="388" text-anchor="middle">35</text>  
<text x="400" y="388" text-anchor="middle">40</text>  
<text x="325" y="408" text-anchor="middle">Room-nights, thousands (axes do not start at zero)</text>  
<text x="20" y="200" text-anchor="middle" transform="rotate(-90 20 200)">Price, dollars</text>  
<text x="325" y="432" text-anchor="middle">Tax of 10: piece 1. Tax of 20: pieces 1 to 4.</text>  
</svg>

The **lost-trade triangle** is the shape formed by the trades a tax prevents. Its height is the tax, and its width is the lost quantity $\Delta Q$ (the change in $Q$):

$$
\text{Deadweight loss} = \tfrac{1}{2} \times t \times \Delta Q
$$

At $10: $\tfrac{1}{2} \times 10 \times 5{,}000 = \$25{,}000$.

Keep the transfer separate. The $350,000 of revenue moves from guests and hotels to the town. The $25,000 goes to nobody. Even if the law tells hotels to send in the tax, guests here pay $5 more and hotels keep $5 less.

#### Step 4: Change the rate

**Rate-squared growth of loss:** doubling the tax doubles the triangle's height **and** its width, so its area is multiplied by $2 \times 2 = 4$.

Solve $100 - Q = 20 + Q + t$ to get $Q = 40 - t/2$. The lost quantity is $t/2$, so:

$$
\text{Loss} = \tfrac{1}{2} \times t \times \tfrac{t}{2} = \tfrac{t^2}{4} \quad \text{(thousands of dollars)}
$$

| Tax | Nights (thousands) | Revenue (thousands) | Loss (thousands) | Loss per $100 raised |
| --- | --- | --- | --- | --- |
| $10 | 35 | $350 | $25 | about $7 |
| $20 | 30 | $600 | $100 | about $17 |
| $30 | 25 | $750 | $225 | $30 |

Going from $10 to $20 raises $250,000 more and destroys $75,000 more. Going from $20 to $30 raises only $150,000 more and destroys $125,000 more.

**Misconception:** "Deadweight loss rises in step with the rate." The tax per unit rises in step. The number of lost units rises too, and the loss depends on both multiplied together.

#### Step 5: Spread the base

Suppose the town also has a car-rental market with exactly the same demand and supply numbers.

| Plan | Revenue (thousands) | Loss (thousands) |
| --- | --- | --- |
| $20 on hotels only | $600 | $100 |
| $10 on hotels and on rentals | $700 | $50 |

**Broad base, low rate:** for similar markets, two small triangles destroy less than one large one. Here the broad plan raises **more** and destroys **half as much**. It works because each market gives up only its least valuable trades.

#### What the triangle cannot see

From 1989 to 1990, Britain introduced the Community Charge, widely called the poll tax: a charge on each adult. Buying or earning less did not reduce it much. It met mass protest and was replaced in 1993.

Picture two one-adult households, with yearly incomes of $10,000 and $100,000, each paying $500. One gives up 5 percent of its income and the other 0.5 percent.

**Misconception:** "The least distorting tax is automatically the fairest." The loss formula contains a tax and a lost quantity. It has no term for who pays or how well off they are. Fairness needs a separate argument.

### Faded Example

Two goods each start at a price of $30 and 60,000 units sold. Each gets a $6 tax. Both have supply $P_s = 18 + 0.2Q$, with $Q$ in thousands.

| Step | Good A: buyers leave easily | Good B: buyers have few options |
| --- | --- | --- |
| Demand | $P_b = 36 - 0.1Q$ | $P_b = 90 - Q$ |
| Solve $P_b = P_s + 6$ | $Q = 40$ | **you** |
| Lost quantity | 20 thousand | **you** |
| Loss | $\tfrac{1}{2} \times 6 \times 20 = 60$ thousand dollars | **you** |
| Revenue | $6 \times 40 = 240$ thousand dollars | **you** |
| Buyer price, seller price | $32, $26 | **you** |

> [!question] Fill in Good B, then go one step further
>
> 1. Complete the five missing entries.
> 2. Who bears more of the tax on B?
> 3. Raise B's tax to $12. Find the loss and the revenue, and compare them with A at $6.

> [!check]- Answer & Why  
> **1.** $90 - Q = 24 + 0.2Q$, so $Q = 55$. Lost quantity is 5 thousand. Loss is $\tfrac{1}{2} \times 6 \times 5 = 15$ thousand dollars. Revenue is $6 \times 55 = 330$ thousand dollars. Buyers pay $35 and sellers keep $29.
>
> **2.** Buyers bear $5 of the $6. **Why:** they respond little, so they cannot easily escape. The same weak response keeps the triangle narrow.
>
> **3.** $Q = 50$, loss is $\tfrac{1}{2} \times 12 \times 10 = 60$ thousand dollars, and revenue is $600,000. B at $12 destroys the same value as A at $6 but raises 2.5 times as much. Its own loss still quadrupled.
>
> So an inelastic base is cheaper in destroyed value, while its buyers carry most of the bill.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Curved demand or supply | "4 times" is only approximate, and can be poor for large changes | Estimate the lost quantity at each rate |
| A very large tax | The market can vanish. In the hotel town this happens at $80, after which a higher rate destroys nothing more | Check that quantity has not hit zero |
| A tax already exists | Adding $10 on top of $10 destroys $75,000 more, not $25,000 | Subtract old triangle from new |
| More time passes | Responses usually grow, so the triangle widens | State whether the estimate is short-run or long-run |
| The two bases respond differently | Equal rates no longer destroy the least; a lower rate on the more elastic base does better | Compare the extra loss from one more dollar raised in each |
| Demand and supply miss some value or harm from the trade | The triangle misstates the true loss | Do not treat it as the whole answer |

A **zero** triangle does not mean a painless tax. If quantity does not move at all, nothing is destroyed, but the full revenue still comes out of someone's pocket.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: from observed quantities  
> A market sold 40,000 units a year. A $4 per-unit tax cut this to 36,000. Assume straight lines and nothing else changed. A minister says, "Tripling the tax to $12 will triple the revenue and triple the damage." Test both claims with numbers.

> [!check]- Answer & Why  
> At $4: loss is $\tfrac{1}{2} \times 4 \times 4{,}000 = \$8{,}000$. Revenue is $4 \times 36{,}000 = \$144{,}000$.
>
> At $12: the lost quantity also triples, to 12,000, leaving 28,000 sold. Loss is $\tfrac{1}{2} \times 12 \times 12{,}000 = \$72{,}000$. Revenue is $12 \times 28{,}000 = \$336{,}000$.
>
> Damage rises **9 times**, because height and width both triple. Revenue rises only about **2.3 times**, because the higher rate applies to fewer units.

> [!question] Transfer: three ways to fill a budget gap  
> A county can raise about the same sum in one of three ways:
>
> - **A:** a steep per-night tax on lakeside cabins, when similar cabins sit just across the county line
> - **B:** a yearly charge on each hectare of land, whatever is built on it
> - **C:** the same yearly charge on every adult
>
> An adviser says, "C barely changes anyone's purchases, so it is clearly the fairest." Which probably destroys the most value? Who bears B? Is the adviser right?

> [!check]- Answer & Why  
> **A** probably destroys the most. Visitors have an easy outside option, so the lost quantity is large. This is the D.C. gasoline pattern.
>
> **B** destroys very little if the amount of land cannot change. Landowners bear it, and the price of land tends to fall to reflect the future charges (capitalisation).
>
> **C** may also destroy little, though people can respond by moving away or staying off official lists.
>
> The adviser's conclusion does not follow. A small loss shows that few valuable activities are prevented. It does not show that charging a poor adult and a rich adult the same sum is fair. B and C can have similar triangles while taking money from very different people.

### Retention Anchors

**Decision triggers**

- "We'll just raise the rate": ask how many **more** trades disappear.
- "This tax causes no distortion": ask who pays it.
- "Tax only this one thing": ask where buyers or sellers can go, and whether a broader base would allow a lower rate.

**Invariants (straight lines, one market, no earlier tax)**

- Loss = half × tax × lost quantity.
- Twice the rate gives four times the loss; three times the rate gives nine times.
- Revenue is transferred; the triangle is destroyed.

**Error traps**

- Using the quantity still sold, instead of the quantity **lost**, in the triangle.
- Counting revenue as destroyed value.
- Assuming the legal payer is the one who bears the tax.
- Treating a small triangle as proof of fairness.

**Related Topics:** Bricked-Up Windows (ch02.it01) · Who Can Walk Away? Elasticity (ch01.it03) · Deriving the Burden Split (ch01.it04)
