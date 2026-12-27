## From a Line of Buyers to Demand and Supply

### Advance Organizer

**Where you are.** You have looked at one person deciding and at one trade between two people. Now you line up many people at once.

**What you need first**, because each step below leans on it:

- **Plotting price against quantity:** each point pairs a price (vertical axis) with a number of units (horizontal axis).
- **Deciding at the margin:** take one more step if its extra benefit covers its extra cost.
- **Gains from trade:** a trade can help both sides when the price lies between the least the seller will accept and the most the buyer will pay.

**The problem this solves.** Someone announces a price for concert tickets, or a delivery app announces a pay rate. Who says yes, who says no, and who is closest to changing their mind?

**Ground rules for this unit.** All names and numbers are invented for illustration. A **posted price** is one announced price that anyone may accept or refuse. Each person buys or sells at most one unit unless stated otherwise. If someone's number exactly equals the price, we count them as saying yes.

> [!question] Entry Prediction  
> Ana is a devoted fan who says she *needs* to be at the concert. She would pay at most $30. Ben is only mildly curious, but he would pay up to $80. The posted price is $50.
>
> Who buys? Does knowing how badly each one wants to go settle it?

> [!check]- Answer & Why  
> **Ben buys and Ana does not.** The decision compares each person's willingness to pay with the price. Ana's strong feeling does not get her in if the most she will pay is $30.
>
> Her limit may be low because she has little money. So willingness to pay is **not** a measure of who needs or deserves the ticket most.

### Concrete-to-Abstract Model

#### Step 1: Line the buyers up

Six fans each want one ticket. Sort them from the highest willingness to pay to the lowest.

| Place in line | 1st | 2nd | 3rd | 4th | 5th | 6th |
| --- | --- | --- | --- | --- | --- | --- |
| Buyer | Ben | Cleo | Dev | Eli | Ana | Fay |
| Most they will pay | $80 | $70 | $55 | $45 | $30 | $20 |

Now picture the posted price as a horizontal bar. Anyone whose amount reaches the bar buys. Everyone below it walks away.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Six people stand on pedestals of descending height. A horizontal price bar leaves the three tallest pedestals above it, whose occupants hold tickets, and the three shortest below it, whose occupants do not.](Attachments/ch01_it05_v1.jpg)
*Raise the price bar and fewer pedestals reach it; lower it and more do. Sketch only, not to scale.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

In the picture, **height** stands for the most someone will pay, not body size or need. The person marked **last one in** will matter shortly. Real buyers do not stand in order or announce their limits, so the line is a thinking tool.

#### Step 2: Turn the line into a staircase

Give each buyer one step, one ticket wide, at a height equal to their willingness to pay. This is a **staircase plot**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Demand staircase with a posted price of 50 dollars (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Demand staircase (svg_diagram)</title>  
<line x1="60" y1="290" x2="500" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="60" y2="20" stroke="currentColor" />  
<path d="M60,50 H130 V80 H200 V125 H270 V155 H340 V200 H410 V230 H480" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="140" x2="480" y2="140" stroke="currentColor" stroke-dasharray="6 5" />  
<text x="486" y="144">50</text>  
<text x="95" y="42" text-anchor="middle">Ben 80</text>  
<text x="165" y="72" text-anchor="middle">Cleo 70</text>  
<text x="235" y="117" text-anchor="middle">Dev 55</text>  
<text x="305" y="172" text-anchor="middle">Eli 45</text>  
<text x="375" y="217" text-anchor="middle">Ana 30</text>  
<text x="445" y="247" text-anchor="middle">Fay 20</text>  
<g text-anchor="middle"><text x="60" y="307">0</text><text x="130" y="307">1</text><text x="200" y="307">2</text><text x="270" y="307">3</text><text x="340" y="307">4</text><text x="410" y="307">5</text><text x="480" y="307">6</text></g>  
<text x="270" y="333" text-anchor="middle">Quantity (tickets)</text>  
<text x="66" y="16">Price in dollars</text>  
<text x="486" y="128" font-size="11">posted</text>  
</svg>

**To read it:** find the price on the vertical axis, move across, and count the steps at or above that height. At $50 there are 3.

#### Step 3: Name what you built

| Posted price | $90 | $75 | $60 | $50 | $45 | $25 | $15 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Buyers who say yes | 0 | 1 | 2 | 3 | 4 | 5 | 6 |

**Demand** is this *whole pairing* of each possible price with the number willing to buy. The staircase is its picture.

The **quantity demanded** is the count at *one* price. At $50, the quantity demanded is 3.

The rule that stays the same:

$$
\text{quantity demanded at price } P = \text{number of buyers with willingness to pay} \ge P
$$

With thousands of buyers, the steps become so fine that a smooth line, like the linear price–quantity rules you know, can stand in for them.

> [!question] Checkpoint  
> What is the quantity demanded at $70? At $71?

> [!check]- Answer & Why  
> **2 at $70** (Ben and Cleo) and **1 at $71** (Ben). Cleo's limit is exactly $70, so she is in at $70 and out just above it.

#### Step 4: The mirror image, a line of sellers

We need marginal cost next, because it is what decides whether a seller says yes.

A delivery app posts a pay rate per delivery. Here the **riders are the sellers** and the app is the buyer, so the "price" is the pay.

Each rider's **marginal cost** is what one more delivery costs *that rider*: fuel, plus the value of what they give up to do it (opportunity cost). This is the least they will accept.

| Rider | Gia | Hal | Ivy | Jo | Kim | Lou |
| --- | --- | --- | --- | --- | --- | --- |
| Marginal cost | $4 | $5 | $7 | $9 | $12 | $15 |

This time sort from **lowest to highest**, because the cheapest sellers are the first to say yes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Supply staircase with posted pay of 8 dollars (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Supply staircase (svg_diagram)</title>  
<line x1="60" y1="290" x2="500" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="60" y2="30" stroke="currentColor" />  
<path d="M60,230 H130 V215 H200 V185 H270 V155 H340 V110 H410 V65 H480" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="170" x2="480" y2="170" stroke="currentColor" stroke-dasharray="6 5" />  
<text x="486" y="174">8</text>  
<text x="486" y="158" font-size="11">posted</text>  
<text x="95" y="248" text-anchor="middle">Gia 4</text>  
<text x="165" y="233" text-anchor="middle">Hal 5</text>  
<text x="235" y="203" text-anchor="middle">Ivy 7</text>  
<text x="305" y="147" text-anchor="middle">Jo 9</text>  
<text x="375" y="102" text-anchor="middle">Kim 12</text>  
<text x="445" y="57" text-anchor="middle">Lou 15</text>  
<g text-anchor="middle"><text x="60" y="307">0</text><text x="130" y="307">1</text><text x="200" y="307">2</text><text x="270" y="307">3</text><text x="340" y="307">4</text><text x="410" y="307">5</text><text x="480" y="307">6</text></g>  
<text x="270" y="333" text-anchor="middle">Quantity (deliveries)</text>  
<text x="66" y="24">Pay in dollars</text>  
</svg>

**Supply** is the whole pairing of each possible price with the number willing to sell. The **quantity supplied** is the count at one price. At $8 pay it is 3: Gia, Hal and Ivy, whose steps are at or *below* the price line.

```mermaid
flowchart TB
    P["One posted price"]
    subgraph D["Demand side"]
        A1["Each unit a buyer wants: willingness to pay"] --> A2["Sort highest first"] --> A3["Keep values at or above price"] --> A4["Count: quantity demanded"]
    end
    subgraph S["Supply side"]
        B1["Each unit a seller could offer: marginal cost"] --> B2["Sort lowest first"] --> B3["Keep costs at or below price"] --> B4["Count: quantity supplied"]
    end
    P --> A3
    P --> B3
```

#### Step 5: Find the person at the edge

- The **marginal buyer** is the last one in: of those who buy, the one with the *lowest* willingness to pay. At a $50 ticket price, that is **Dev** ($55).
- The **marginal seller** is the last one in on the other side: of those who sell, the one with the *highest* cost. At $8 pay, that is **Ivy** ($7).

"Marginal" means **at the edge**. Raise the ticket price from $50 to $56 and Dev drops out. Ben and Cleo pay more, but their yes does not change.

A small change does not always move anyone. From $50 to $53, the same three still buy, because no one's limit lies in that gap.

#### Steps belong to units, not people

One rider could offer a first, second and third delivery, each with its own marginal cost. She then gets three steps. This is your "one more trip" decision repeated, with every unit taking its own place in the sorted line. Buyers who want several units work the same way.

### Worked → Faded Practice + Misconception Repair

#### Worked example: sellers, from raw facts

An app posts $10 per delivery. Each rider can make one.

| Rider | Fuel for this trip | Value of time given up | Gear fee already paid, no refund |
| --- | --- | --- | --- |
| Mo | $2 | $9 | none |
| Nia | $3 | $3 | none |
| Oz | $1 | $7 | $5 |
| Pat | $4 | $9 | none |

1. **Add only the costs this delivery causes.** Mo $11, Nia $6, Oz $8, Pat $13. *Why:* Oz's $5 is a sunk cost. He has lost it whether he rides or not.
2. **Sort lowest first.** Nia $6, Oz $8, Mo $11, Pat $13. *Why:* this puts the most willing sellers at the front.
3. **Compare with $10.** Nia and Oz are at or below it. *Why:* the pay covers their marginal cost.
4. **Count.** Quantity supplied is 2.
5. **Find the edge.** Oz is the marginal seller. Mo is first outside and would join at $11.

Counting Oz's fee would give him a cost of $13 and a wrong count of 1.

#### Faded example: your turn on the buyer side

Museum-night tickets have a posted price of $15. The sorting is done for you.

| Buyer | Uma | Rae | Sol | Quin | Tam |
| --- | --- | --- | --- | --- | --- |
| Willingness to pay | $30 | $25 | $18 | $12 | $9 |

> [!question] Complete the last three steps
>
> 1. What is the quantity demanded?
> 2. Who is the marginal buyer?
> 3. In whole dollars, what is the lowest price that makes this buyer drop out?

> [!check]- Answer & Why
>
> 1. **3**, because Uma, Rae and Sol have limits at or above $15.
> 2. **Sol**, who has the lowest limit among those buying.
> 3. **$19.** At $18 Sol still buys under our tie rule. She leaves once the price exceeds her limit.

#### Misconception repair: "Demand is how badly people need it"

This reading leaves out the price. All six fans may want to go, yet the quantity demanded is 1 at $75 and 5 at $25. No single number is "the demand." Demand is the whole list of price and count pairs. Wanting matters only through what each person is willing to pay.

#### Misconception repair: "Supply is how much stock exists"

Six people already hold one ticket each. Selling means giving up the show, so each holder's marginal cost is what attending is worth to them.

| Holder | Vic | Wen | Xia | Yan | Zed | Bo |
| --- | --- | --- | --- | --- | --- | --- |
| Least they will accept | $35 | $40 | $55 | $65 | $90 | $120 |

Six tickets **exist**. At a posted price of $50, the quantity supplied is only **2** (Vic and Wen). The other four would rather keep theirs. For goods not yet made, such as tomorrow's deliveries, there is no pile of stock at all, but there is still supply.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Each person's own numbers stay the same. Why can a higher posted price never *raise* the quantity demanded, and never *lower* the quantity supplied?

> [!check]- Answer & Why  
> A higher price is a harder test for buyers: anyone who passes it would also have passed the lower one. So no new buyer appears, and some may leave.
>
> For sellers it is an easier test to meet: anyone whose cost was covered before is still covered. So no seller leaves, and some may join.
>
> The count stays the same if no one's number is crossed.

> [!question] 2. New case: several units per person  
> A platform posts $10 per dog walk. Lia's marginal costs for her first, second and third walks are $5, $8 and $12. Max's costs for his first and second walks are $6 and $14.
>
> Find the quantity supplied and the unit at the margin.

> [!check]- Answer & Why  
> Sort the **walks**, not the people: $5 (Lia 1st), $6 (Max 1st), $8 (Lia 2nd), $12 (Lia 3rd), $14 (Max 2nd).
>
> The quantity supplied is **3 walks**. The marginal unit is **Lia's second walk** at $8. Lia is the marginal seller, supplying 2 walks, and Max supplies 1. Counting 2 people would miss that each extra walk is its own decision.

> [!question] 3. Diagnose a policy claim  
> A city planner says: "There are 200 empty driveways, so the supply of daytime parking is 200. There are 900 commuters who need parking, so demand is 900. This is true at whatever price we post."
>
> What is wrong, and what information would you collect?

> [!check]- Answer & Why  
> The planner has counted driveways and commuters, not willing sellers and buyers at a price.
>
> Some owners may not accept a low payment for the bother of a stranger's car. Some commuters may take the bus instead of paying a high one.
>
> Collect each owner's least acceptable payment and each commuter's willingness to pay. Sort both lists, then read each count at the proposed price. The two counts need not be equal.

### Retention Anchors

**Core primitives**

- **Demand:** willingness to pay for each unit, ranked high to low.
- **Supply:** marginal cost of each unit, ranked low to high.
- **Marginal buyer or seller:** the one at the edge of saying yes at a given price.

**Cause and effect**

- Higher posted price → quantity demanded falls or stays the same.
- Higher posted price → quantity supplied rises or stays the same.
- A price change alters a count only when it crosses someone's number.

**Boundary conditions**

- Always state the price before stating a quantity demanded or supplied.
- Willingness to pay reflects means as well as wants, so it does not rank need or deservingness.
- Sunk costs stay out of marginal cost.
- A staircase shows who is *willing* at a price. By itself it does not show that every willing person finds a trading partner.

**One-line test:** *At this price, which units say yes, and which one is at the edge?*
