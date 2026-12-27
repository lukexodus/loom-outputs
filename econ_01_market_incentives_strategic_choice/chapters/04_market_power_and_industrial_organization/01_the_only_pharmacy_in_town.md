## The Only Pharmacy in Town

A pharmacy sells a box for $14. Did selling that box add $14 to the day's takings? For a seller who had to cut the price to sell it, the answer is no.

### Advance Organizer

**Where this sits.** Chapter 4 turns to sellers who have some control over their own price. This unit answers one question: **what does one more sale really bring in?**

**Two refreshers:**

- **One More Trip: Deciding at the Margin:** judge a step by what that step *adds*, not by the total or the average.
- **Does a Price Rise Pay?:** revenue is price × quantity, and a price change pushes it one way through the price and the other way through the number sold.

**The problem solved.** You will be able to work out how much extra money a seller gets from an extra sale when the price must drop to make it.

> [!question] Entry Prediction  
> The town's only pharmacy sells 3 boxes of allergy tablets a day at $16 each. To sell a 4th box, the owner must lower the shelf price to $14, and all four buyers pay $14.
>
> By how much does her daily revenue rise?
>
> A. $14 B. $8 C. $2 D. It falls

> [!check]- Answer & Why  
> **B, $8.** Before, she collected 3 × $16 = $48. After, she collects 4 × $14 = $56.
>
> - **$14** counts the new buyer but forgets that three others now pay less.
> - **$2** is the size of the price cut, not the change in revenue.
> - **It falls** can happen with a price cut, but not at this step.

### Concrete-to-Abstract Model

#### The concrete case

The next pharmacy is a 90-minute bus ride away. If the owner raises her price a little, some customers stop buying, but many stay, because the substitute is so inconvenient.

That is **market power**: a seller's ability to raise its price without losing all its customers. The other side of it is that, to sell *more*, she has to lower her price.

Compare one vegetable stall among fifty identical ones. If it charges above the going price, buyers walk to the next stall. It can also sell another bunch without lowering its price. It has essentially no market power.

#### The picture

The pharmacist posts **one price** on the shelf, and everyone pays it. Moving from $16 to $14 does two things at once.

**Figure 1: Where the revenue change comes from (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" role="img" aria-label="Revenue rectangles. Cutting price from 16 to 14 gives up a strip worth 6 on the first three boxes and gains a column worth 14 from the fourth box.">  
<title>Revenue rectangles before and after a price cut (svg_diagram)</title>  
<rect x="70" y="64" width="240" height="196" fill="`#4a90d9`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="70" y="36" width="240" height="28" fill="`#d9534f`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="310" y="64" width="80" height="196" fill="`#4caf50`" fill-opacity="0.45" stroke="currentColor" />  
<line x1="70" y1="260" x2="430" y2="260" stroke="currentColor" stroke-width="2" />  
<line x1="70" y1="260" x2="70" y2="20" stroke="currentColor" stroke-width="2" />  
<text x="62" y="40" text-anchor="end" font-size="13" fill="currentColor">16</text>  
<text x="62" y="69" text-anchor="end" font-size="13" fill="currentColor">14</text>  
<text x="62" y="264" text-anchor="end" font-size="13" fill="currentColor">0</text>  
<text x="310" y="278" text-anchor="middle" font-size="13" fill="currentColor">3</text>  
<text x="390" y="278" text-anchor="middle" font-size="13" fill="currentColor">4</text>  
<text x="230" y="300" text-anchor="middle" font-size="13" fill="currentColor">boxes sold per day</text>  
<text x="24" y="150" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 24 150)">price (dollars)</text>  
<text x="190" y="55" text-anchor="middle" font-size="13" fill="currentColor">given up: 3 × 2 = 6</text>  
<text x="190" y="167" text-anchor="middle" font-size="13" fill="currentColor">kept either way: 3 × 14 = 42</text>  
<text x="350" y="155" text-anchor="middle" font-size="13" fill="currentColor">gained</text>  
<text x="350" y="175" text-anchor="middle" font-size="13" fill="currentColor">1 × 14</text>  
</svg>

- The **green column** is the new sale: +$14.
- The **red strip** is the **price cut on earlier units**. The first 3 boxes, which would have sold at $16, now bring in $2 less each: −$6.
- The net change is $14 − $6 = **$8**.

That net change is **marginal revenue (MR)**: the change in total revenue from selling one more unit.

#### The whole schedule

| Price | Boxes per day | Total revenue | Marginal revenue of the last box | Demand over that step |
| --- | --- | --- | --- | --- |
| $20 | 1 | $20 | $20 | (first box) |
| $18 | 2 | $36 | $16 | elastic |
| $16 | 3 | $48 | $12 | elastic |
| $14 | 4 | $56 | $8 | elastic |
| $12 | 5 | $60 | $4 | elastic |
| $10 | 6 | $60 | $0 | unit elastic (ratio exactly 1) |
| $8 | 7 | $56 | −$4 | inelastic |

After the first box, marginal revenue is **below the price every time**. The elasticity column (midpoint method) matches your earlier revenue rule: a price cut raises revenue when demand is elastic and lowers it when demand is inelastic.

#### The causal structure

```mermaid
flowchart TD
    A["Seller wants one more sale"] --> B["The one posted price must fall"]
    B --> C["New sale brings in the new price"]
    B --> D["Earlier sales each lose the price drop"]
    C --> E["Marginal revenue = gain minus loss"]
    D --> E
```

#### The invariant

Let $Q$ be the old quantity, $P_{old}$ the old price and $P_{new}$ the lower price needed to sell one more.

$$
MR = (Q+1)\times P_{new} \;-\; Q\times P_{old}
$$

Rearranging the same expression gives:

$$
MR = \underbrace{P_{new}}_{\text{new sale}} \;-\; \underbrace{Q\times(P_{old}-P_{new})}_{\text{price cut on earlier units}}
$$

If there were earlier sales ($Q>0$) and the price had to fall ($P_{old}>P_{new}$), something is subtracted. So **$MR < P_{new}$**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the only cinema in town

A cinema sells 50 tickets at $10. To sell 51, it must charge everyone $9.90. What is the marginal revenue of the 51st ticket?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Old revenue | 50 × $10 = $500 | This is the starting point the change is measured from. |
| 2. New revenue | 51 × $9.90 = $504.90 | The new price applies to all 51 tickets. |
| 3. Difference | $504.90 − $500 = **$4.90** | Marginal revenue is what the extra sale *adds*. |
| 4. Check: gain | +$9.90 | The 51st customer pays the new price. |
| 5. Check: loss | 50 × $0.10 = −$5.00 | Each earlier ticket now earns 10 cents less. |
| 6. Net | $9.90 − $5.00 = **$4.90** | Both routes agree. |

A 10-cent cut looks tiny, but spread over 50 tickets it wipes out about half of what the new customer pays.

#### Faded practice: your turn

> [!question] The only bike repair shop  
> The shop does 20 tune-ups a week at $30. To do a 21st, it must lower the posted price to $29 for everyone.
>
> 1. Gain from the new sale = ______
> 2. Price cut on earlier units = ______ × ______ = ______
> 3. Marginal revenue = ______
> 4. Check using new total revenue minus old total revenue.

> [!check]- Answer & Why
>
> 1. **$29**, because the 21st customer pays the new price, not the old one.
> 2. **20 × $1 = $20**, because only the 20 earlier tune-ups suffer the cut. The 21st was never going to bring in $30.
> 3. **$29 − $20 = $9**
> 4. 21 × $29 − 20 × $30 = $609 − $600 = **$9**
>
> The most common slip is multiplying the $1 drop by 21. That counts the new customer as losing money the shop never had from them.

#### Misconception repair

> **Claim:** "A seller with market power earns the full price on each extra sale."

**Why it feels right.** The 4th customer really does hand over $14 at the counter. You can see that money.

**What it misses.** You cannot see the $6 that *did not* arrive from the other three customers. The receipt shows the price; marginal revenue compares two whole days.

**The sharpest counterexample.** Going from 6 boxes to 7, the new customer pays $8, yet daily revenue **falls** from $60 to $56. She serves more people and collects less.

**A second trap: "Market power means she can charge any price and sell any amount."** She can choose the price, but customers then choose how many to buy. A high price *and* high sales are not both available just because she wants them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: why is marginal revenue below price for the only pharmacy, but equal to price for one small vegetable stall among fifty?

> [!check]- Answer & Why  
> The pharmacy must lower its posted price to sell another box, and the lower price also applies to boxes it could have sold for more. That loss is subtracted from the new customer's payment.
>
> The stall can sell another bunch at the going price. Its price drop is zero, so the subtracted term is zero and $MR = P$.
>
> A complete answer names the **cause** (the price must fall for everyone), not only the result (MR is lower). Being small or selling vegetables is not the point. What matters is whether selling more forces the price down.

> [!question] 2. New case: the ferry  
> The town's only ferry carries 200 riders a day at a $5.00 fare. Cutting the fare to $4.80 for everyone would bring 205 riders.
>
> The manager says: "Five more riders at $4.80 is $24 more per day."
>
> (a) Find the actual change in daily revenue.  
> (b) Find the average marginal revenue per added rider.  
> (c) Name the manager's error, and say what this tells you about elasticity here.

> [!check]- Answer & Why  
> **(a)** Gain: 5 × $4.80 = $24. Loss: 200 × $0.20 = $40. Change: $24 − $40 = **−$16**.  
> Check: 205 × $4.80 − 200 × $5.00 = $984 − $1,000 = −$16.
>
> **(b)** −$16 ÷ 5 = **−$3.20 per added rider**. When several units are added at once, divide the revenue change by the number of added units.
>
> **(c)** The manager counted the gain and left out the **price cut on earlier units**. Revenue falls when the fare falls, so demand is **inelastic** over this range. The midpoint ratio is about 2.5% ÷ 4.1% ≈ 0.6.

### Retention Anchors

**Core primitives**

- **Market power:** can raise price without losing every customer.
- **Marginal revenue:** change in total revenue from one more unit sold.
- **Price cut on earlier units:** old quantity × price drop.

**Causal edges**

- To sell more → price must fall → earlier sales earn less → MR falls short of the new price.
- Elastic step → MR positive. Inelastic step → MR negative.

**Boundary conditions**

- The subtraction requires that the lower price reach the **earlier units** too.
- With no earlier units (the first sale), MR equals the price.
- If more can be sold without cutting the price, MR equals the price.
- MR can be zero or negative even while the price is positive.
- MR measures **revenue, not profit**. No costs have been counted yet.

**One line to keep:** *One more sale earns the new price, minus what you gave away to everyone ahead of it.*

**Next:** bring costs back in and ask how many boxes the pharmacist should actually sell.
