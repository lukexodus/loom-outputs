## Forwards and Futures: Locking a Price

### Advance Organizer

**Where you are.** Chapter 6 is about hedging, which moves risk from one party to another without making it disappear. You have mapped an exposure. Now you meet the first contracts that offset one.

**What you bring.**

- **The Hedge That Ran Out of Cash:** a hedge can gain value later and still sink you if it demands cash first.
- **Map the Exposure Before the Hedge:** before choosing a hedge, write down which price move hurts you, and on what quantity.
- **Debt Contracts: Who Owes Whom, and When:** a contract is read by asking who must hand over what, and on which date.

**The problem.** A bakery must buy flour in three months, and a price jump could wipe out its profit. It wants to know *today* what it will pay.

> [!question] Entry Prediction  
> The bakery agrees today to buy 1,000 sacks in three months at $20 each. When the date arrives, flour sells for $16.
>
> 1. Did the hedge fail?
> 2. Suppose the price dips and then recovers before that date. Could the bakery need cash along the way?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **No.** It pays $20,000 in total, which is exactly what it set out to lock. It misses the cheaper price, and that is what it gave up in exchange for protection against a dearer one.
> 2. **It depends on the contract.** A plain forward asks for nothing until the date. A futures contract collects losses day by day.

### Concrete-to-Abstract Model

#### Case 1: the forward

A **forward contract** is a private agreement made today to trade a set quantity, at a set price, on a set later date. Both sides must go through with it. In the plain version used here, no money changes hands until that date.

Name three quantities:

- $K$ = the agreed price per unit ($20)
- $Q$ = the quantity (1,000 sacks)
- $S$ = the market price per unit on the delivery date (unknown today)

The buyer agreed to pay $K$ for something worth $S$, so:

$$
\text{buyer's gain} = (S - K)\times Q
$$

The seller's gain is the same amount with the opposite sign, $(K-S)\times Q$. A negative gain is a loss. The gain can be paid by handing over the goods at price $K$, or by paying the difference in cash. The economic result is the same.

Now add the gain to the bakery's real exposure, which is buying flour at the market price:

| Market price $S$ | Flour bought at market | Forward gain | **Net cost** |
| --- | --- | --- | --- |
| $16 | $16,000 | −$4,000 | **$20,000** |
| $20 | $20,000 | $0 | **$20,000** |
| $24 | $24,000 | +$4,000 | **$20,000** |

The algebra shows why the last column never moves:

$$
\text{net cost} = SQ - (S-K)Q = SQ - SQ + KQ = KQ
$$

The unknown price $S$ cancels out.

#### The shape: a straight line

A forward has a **linear payoff**: every $1 rise in market price changes the gain by the same amount, here +$1,000 for the buyer, whether the price starts at $16 or at $23. Plotted against price, the gain is a straight line. (This is straight against the *price* of the item. A bond's price plotted against its *yield* is still curved.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img">  
<title>Linear exposure plus forward gain equals a flat result (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<line x1="80" y1="30" x2="80" y2="250" stroke="`#444444`" stroke-width="1" />  
<line x1="80" y1="250" x2="480" y2="250" stroke="`#444444`" stroke-width="1" />  
<line x1="80" y1="240" x2="480" y2="40" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="80" y1="40" x2="480" y2="240" stroke="`#c2410c`" stroke-width="3" stroke-dasharray="9 6" />  
<line x1="80" y1="140" x2="480" y2="140" stroke="`#111111`" stroke-width="5" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="72" y="45" text-anchor="end">+4,000</text>  
<text x="72" y="145" text-anchor="end">0</text>  
<text x="72" y="245" text-anchor="end">−4,000</text>  
<text x="80" y="268" text-anchor="middle">16</text>  
<text x="280" y="268" text-anchor="middle">20</text>  
<text x="480" y="268" text-anchor="middle">24</text>  
<text x="280" y="290" text-anchor="middle">Market price per sack at delivery</text>  
<text x="490" y="45" fill="`#1f5fbf`">Forward gain</text>  
<text x="490" y="145">Combined: flat</text>  
<text x="490" y="245" fill="`#c2410c`">Unhedged effect</text>  
</g>  
</svg>

*Both sloped lines measure gain or loss in dollars compared with paying $20 a sack. They are mirror images, so they add to zero at every price.*

**Invariant:** *exposure + offsetting linear gain = locked result, on the quantity covered.*

#### Case 2: the same lock, using futures

A **futures contract** is the standardized cousin of a forward. It is traded on an exchange (an organized marketplace), and a **clearing house** (a middle organization that stands between buyers and sellers) handles the money.

Its key feature is **daily margining**: each day's gain or loss is paid in cash that day. For the buyer, the row rule is:

$$
\text{today's cash} = (\text{today's futures price} - \text{yesterday's}) \times Q
$$

Real exchanges also require an up-front deposit and set rules for when it must be topped up. We leave those out and assume every loss is paid the same day. A demand to pay is a margin call.

The bakery locks $20. Follow one price path over four days, with day 4 as the delivery date:

| Day | Price | Futures cash today | Running total | Forward cash today |
| --- | --- | --- | --- | --- |
| 0 | $20 | — | $0 | $0 |
| 1 | $18 | −$2,000 | −$2,000 | $0 |
| 2 | $17 | −$1,000 | **−$3,000** | $0 |
| 3 | $19 | +$2,000 | −$1,000 | $0 |
| 4 | $22 | +$3,000 | +$2,000 | +$2,000 |

Both contracts end at $(22-20)\times 1{,}000 = +2{,}000$, and both give a net cost of $22,000 − $2,000 = $20,000 (ignoring interest on the daily cash). The **journey** differs: the futures buyer needed $3,000 in hand by day 2.

```mermaid
flowchart TD
    A["Today: agree price K and quantity Q"] --> B{"When is the gain or loss paid?"}
    B -->|"Forward"| C["Nothing until the delivery date"]
    C --> D["One payment for the whole difference"]
    B -->|"Futures"| E["Cash moves after each daily price change"]
    E --> F{"Can the losing side pay today?"}
    F -->|"Yes, every day"| G["Daily payments add up to the same total"]
    F -->|"No"| H["Position closed early and the lock is lost"]
    D --> I["Gain plus real purchase gives the locked cost"]
    G --> I
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the cash runs out

**Problem.** The bakery uses the futures path above but has only $2,500 of spare cash, and cannot borrow more.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Day 1 | Pays $2,000, leaving $500 | Losses are collected now, not at delivery |
| 2. Day 2 | Owes $1,000 but has $500 | The *running* loss of $3,000 exceeds the cash |
| 3. Close-out | Position ended at $17; total loss $3,000, with $500 still owed | A failed margin call ends the hedge |
| 4. Day 4 | Buys flour at market: $22,000 | Nothing offsets the price rise any more |
| 5. Total cost | $22,000 + $3,000 = **$25,000** | It took the loss and missed the later gain |

The result is worse than the locked $20,000 and worse than never hedging ($22,000). Test a futures hedge against the **lowest point of the running total**, as well as the final total.

This happened at large scale. In 1993 a US oil subsidiary of the German firm Metallgesellschaft had promised customers fuel at set prices for years ahead, and had bought futures and similar contracts as protection. Oil prices fell, cash demands arrived at once, while the benefit on the customer promises lay years away. The parent needed a rescue of about $1.9 billion. Economists still dispute how sound the hedge design was.

#### Faded example: your turn

A grower will sell 5,000 bushels (a standard measure of grain) and sells futures at $6.00. For a **seller**, today's cash is (yesterday's price − today's price) × 5,000.

> [!question] Complete the blanks
>
| Day | Price | Cash today | Running total |
| --- | --- | --- | --- |
| 0 | $6.00 | — | $0 |
| 1 | $6.40 | −$2,000 | −$2,000 |
| 2 | $7.00 | ____ | ____ |
| 3 (delivery) | $6.60 | ____ | ____ |
>
> Then find: the spare cash needed, the net sale revenue, and the cash a forward would have required on days 1 and 2.

> [!check]- Answer & Why
>
> - **Day 2:** (6.40 − 7.00) × 5,000 = −$3,000; running total −$5,000.
> - **Day 3:** (7.00 − 6.60) × 5,000 = +$2,000; running total −$3,000.
> - **Spare cash needed:** $5,000, the deepest point, not the final $3,000 loss.
> - **Net revenue:** 6.60 × 5,000 − 3,000 = $30,000, which equals 6.00 × 5,000. The lock holds.
> - **Forward:** $0 on days 1 and 2. Its whole −$3,000 is settled at delivery.

#### Misconception repair

**"A hedge that loses money has failed."** At $16, the bakery's forward loses $4,000 while its flour is $4,000 cheaper than $20. Judge the **combined** result against what you meant to lock. A loss on the hedge leg alone is the expected partner of a gain on the exposure.

**"Futures and forwards demand cash at the same times."** They can reach the same final total on very different schedules. The plain forward settles once; futures settle daily. Some real private contracts also write in cash demands before delivery, so read the terms.

**"Hedging removes all risk."** It offsets one price on the covered quantity, and leaves other things behind:

- **Lost upside:** the bakery no longer benefits from cheap flour.
- **Uncovered amount:** cover only 600 sacks and, at $24, the cost is 24,000 − (4 × 600) = $21,600.
- **Cash timing:** futures can require payment long before the offsetting benefit arrives.

**"A sound firm can ride out a margin call."** Assets worth more than liabilities do not pay today's bill. Even a top (AAA) rating is an opinion about default risk, not cash in hand, and does not rule out rare severe outcomes. If a firm must sell in a hurry at low prices to raise cash, those losses eat equity. A cash shortage can then turn into insolvency, especially in a panic when many firms sell together.

### Exit Check (Production & Transfer)

> [!question] A hedged bond holding  
> A fund owns 2,000 bonds and must sell them at the end of month 3. The price today is $98. To lock it, the fund sells futures at $98 on these same bonds. Ignore coupons and interest on cash.
>
| End of month | 0 | 1 | 2 | 3 (sale) |
| --- | --- | --- | --- | --- |
| Price per bond | $98 | $101 | $103 | $95 |
>
> For simplicity, treat each month's price change as one margin payment (real futures settle every trading day).
>
> 1. What happened to yields between month 0 and month 2?
> 2. How much spare cash does the hedge require, and what is the final net revenue if every call is met?
> 3. The fund has $7,000 and cannot borrow. What happens, and what does it end up with?
> 4. At month 2 a director says, "The hedge lost $10,000, so it failed." Reply.
> 5. Explain how many funds in this position could make the problem worse for each other.

> [!check]- Answer & Why
>
> 1. **Yields fell**, because bond prices rose and the two move in opposite directions.
> 2. Seller's cash is −$6,000, then −$4,000, then +$16,000. The running totals are −$6,000, −$10,000 and +$6,000, so it needs **$10,000**. Net revenue is 2,000 × 95 + 6,000 = **$196,000**, which equals 2,000 × 98.
> 3. It pays $6,000, has $1,000 left, and cannot meet the $4,000 call. The position closes at $103 with a total loss of $10,000. It later sells at $95 for $190,000, keeping **$180,000** after that loss. This is below both the locked $196,000 and the unhedged $190,000.
> 4. At month 2 the bonds were worth $10,000 more than at the start, matching the futures loss. The combined position was on target. The real weakness was that the bond gain was not yet cash, while the futures loss had to be paid.
> 5. Closing a sold futures position means buying futures back. Many forced buyers at once can push the price higher (price impact), which creates further margin calls and more close-outs. That is a loss spiral, and it spreads stress from one holder to others.
>
> **Why a forward differs:** a plain forward would have asked for no cash at months 1 or 2, so this close-out would not have occurred. The final price lock would be the same.

### Retention Anchors

**Core primitives**

- **Forward:** private agreement; price $K$, quantity $Q$, later date; settled at that date in the plain version.
- **Buyer's gain:** $(S-K)Q$. **Seller's gain:** $(K-S)Q$.
- **Linear payoff:** equal price steps give equal gain steps.
- **Futures daily margining:** each price change is paid in cash as it happens.

**Causal edges**

- Exposure + offsetting gain → the unknown price cancels → locked cost or revenue.
- Price moves against the futures position → margin call → cash need, even when the combined value is on target.
- Missed call → close-out → exposure returns → possible double loss.

**Boundary conditions**

- The lock covers only the hedged quantity.
- The examples assume the contract matches the item and the date exactly.
- "Same final total as a forward" ignores interest on daily cash and assumes every call is met.

**One line to keep:** *A hedge can fix the price and still leave you to find the cash.*
