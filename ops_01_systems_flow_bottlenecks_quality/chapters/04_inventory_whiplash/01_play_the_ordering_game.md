## Play the Ordering Game

### Advance Organizer

**Goal.** A shop's customers start buying a little more. You will keep weekly records for a shop, a wholesaler, a bakery and a mill, and measure how big the change looks at each one.

**What you already have**

- **The Coffee Counter Collapse:** when more is asked of a step than it can serve, the unserved work piles up as a backlog.
- **The Slow Shower:** when results arrive late, a correction can overshoot.
- **Write the Rule, Run the Table:** an update rule turns this row's values into the next row's.
- **Stocks and flows:** a stock is what has piled up, and inflows and outflows change it.

**When to use this procedure:** use it when stages order from one another and goods take time to arrive.

```mermaid
flowchart LR
    G["Grain (never short)"] ==>|"milling: 2 weeks"| M["Mill"]
    M ==>|"flour: 2 weeks"| B["Bakery"]
    B ==>|"bread: 2 weeks"| W["Wholesaler"]
    W ==>|"bread: 2 weeks"| S["Shop"]
    S ==>|"sales: same week"| C["Customers"]
    C -.->|"demand"| S
    S -.->|"order"| W
    W -.->|"order"| B
    B -.->|"order"| M
```

Solid arrows are goods moving down the chain. Dashed arrows are orders moving up.

#### Three new terms

- **Order lead time:** the time from placing an order until the goods reach your shelf. Here it is 2 weeks, if your supplier has stock.
- **Stock on order** (also called the **pipeline**): everything you have ordered that has not yet arrived.
- **Backorder:** goods that were asked for, could not be sent yet, and are **still owed**. The order is not lost.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A supplier holds an unfilled order slip, two trucks travel toward a shop, and the shop shelf holds crates. A bracket labeled stock on order covers the slip and trucks only.](Attachments/ch04_it01_v1.jpg)
*Stock on order is what is on the way plus what your supplier still owes you.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

#### The rules of the game

Goods are counted in **crates** of long-life bread. The mill's flour is counted as "enough for one crate." Each week, work through the shop, wholesaler, bakery and mill, in that order:

1. **Receive** what your supplier sent 2 weeks ago.
2. **Read** what is asked of you this week, $D$. This is the order from the stage below, and it reaches you the same week.
3. **Ship** as much as you can of your old backorder plus $D$. Whatever you cannot ship is your new backorder.
4. **Order** by the house rule: what was just asked of you, plus the change since last week, never below zero.

$$
\text{Order} = \max\big(0,\; D + (D - D_{\text{last week}})\big)
$$

5. **Update** stock on order: old amount + new order − arrivals.

The mill's "order" is a new milling run, ready 2 weeks later.

**Starting state (week 0), at every stage:** 20 crates on the shelf, no backorder, 40 on order (20 due in week 1 and 20 in week 2). Everyone has been asked for 20 a week.

> [!question] Entry Prediction  
> From week 1, customers buy **24** crates a week instead of 20, and then stay at 24. What is the largest milling run the mill starts in any one week?
>
> A) 24 B) 28 C) about 40 D) more than 80

> [!check]- Answer & Why  
> **D. The largest run is 84 crates.** Each stage sees only the order from the stage below. It cannot tell the extra "catch-up" crates in that order from real extra buying, so it adds its own extra on top. In week 1 the rise above 20 is 4 at the customers, then 8, 16, 32 and 64 up the chain.
>
> If you chose A or B, you assumed a small change stays small. The ledgers below show where that fails.

---

### Conceptual Why + Worked Example

#### Why a new demand level needs extra orders

In a steady chain, Little's Law tells you how much is on order:

$$
\text{on order} = \text{weekly arrivals} \times \text{lead time}
$$

At 20 crates a week, that is $20 \times 2 = 40$. At 24 a week, it must become $24 \times 2 = 48$.

Those **8 extra crates** have to come from somewhere. A stage can order more than it is asked for, or it can let its shelf shrink. If it orders more, its supplier sees a jump bigger than the one the stage saw.

#### A quick look at a backorder

Suppose you have 5 on the shelf, 3 arrive, you already owe 2, and you are asked for 10. You have $5+3=8$ available and owe $2+10=12$. You ship 8, leaving **0 on the shelf** and a **backorder of 4**.

#### Worked example: the shop, week 1

| Step | Calculation | Why |
| --- | --- | --- |
| Receive | 20 arrive; $20+20=40$ available | This was sent before anything changed. |
| Ship | $40-24=16$ left | The extra demand is felt at the shelf first. |
| Order | $24+(24-20)=28$ | The rule replaces 24 and adds the rise of 4. |
| On order | $40+28-20=48$ | Add what you ordered, remove what arrived. |

#### The shop's full ledger

| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | 24 | 24 | 16 | 0 | **28** | 48 |
| 2 | 20 | 24 | 24 | 12 | 0 | 24 | 52 |
| 3 | 28 | 24 | 24 | 16 | 0 | 24 | 48 |
| 4 | 24 | 24 | 24 | 16 | 0 | 24 | 48 |

- **Week 2:** demand did not change, so the rule adds nothing. The shelf keeps falling because the bigger order has not arrived yet.
- **Week 3:** the 28 ordered in week 1 arrives, exactly one lead time later.
- **End state:** on order is 48, as Little's Law requires. The rule ordered only 4 of the 8 extra crates, so the other 4 came off the shelf.

#### The wholesaler's ledger

The wholesaler's "Asked" column is the shop's "Orders" column.

| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | 28 | 28 | 12 | 0 | **36** | 56 |
| 2 | 20 | 24 | 24 | 8 | 0 | **20** | 56 |
| 3 | 36 | 24 | 24 | 20 | 0 | 24 | 44 |
| 4 | 20 | 24 | 24 | 16 | 0 | 24 | 48 |

- **Week 1:** it saw a rise of 8, so it ordered $28+8=36$.
- **Week 2:** the shop's order fell from 28 to 24, so the wholesaler ordered $24-4=20$. Customers never bought less, yet the wholesaler's supplier sees a sharp drop from 36 to 20.

---

### Faded Example

#### Part 1: the bakery

The bakery's "Asked" column is the wholesaler's "Orders" column. Arrivals are given.

> [!question] Fill the blanks
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | 36 | 36 | 4 | 0 | ___ | ___ |
| 2 | 20 | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | 40 | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | 16 | ___ | ___ | ___ | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 36 | 36 | 4 | 0 | **52** | 72 |
| 2 | 20 | 20 | 20 | 4 | 0 | **4** | 56 |
| 3 | 40 | 24 | 24 | 20 | 0 | 28 | 44 |
| 4 | 16 | 24 | 24 | 12 | 0 | 24 | 52 |
>
> **Why:** in week 1 the rise is $36-20=16$, so the order is $36+16=52$. In week 2 the incoming order drops by 16, so the order is $20-16=4$.
>
> In week 3 only 40 of the 52 crates arrive. The mill ran short, as Part 2 shows.

#### Part 2: the mill

The mill's "Asked" column is the bakery's "Orders" column. Its arrivals are its own milling runs from 2 weeks earlier.

> [!question] Fill the blanks
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Starts | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | 20 | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Starts | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 52 | 40 | 0 | **12** | **84** | 104 |
| 2 | 20 | 4 | 16 | 4 | 0 | **0** | 84 |
| 3 | 84 | 28 | 28 | 60 | 0 | 52 | 52 |
| 4 | 0 | 24 | 24 | 36 | 0 | 20 | 72 |
>
> - **Week 1:** the mill has 40 and is asked for 52, so 12 go on backorder. The bakery waits 3 weeks, not 2, for those crates. Lead time stretches when a supplier runs short.
> - **Week 2:** it ships the 12 owed plus 4 new. The rule gives $4+(4-52)=-44$, but you cannot start a negative run, so it starts 0.
> - **Weeks 3 and 4:** the huge run arrives, followed by nothing. The shelf jumps to 60 and then starts to drain.
>
> **Swing from week 0 to week 5** (the range of weekly orders or runs):
>
| Stage | Highest | Lowest | Range |
| --- | --- | --- | --- |
| Customers | 24 | 20 | **4** |
| Shop | 28 | 20 | **8** |
| Wholesaler | 36 | 20 | **16** |
| Bakery | 52 | 4 | **48** |
| Mill | 84 | 0 | **84** |

#### What the mill experiences

**Mill runs compared with customer demand (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Customer demand steps from 20 to 24 and stays flat, while mill runs jump to 84, fall to 0, rise to 52, fall to 20 and settle at 24" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Mill runs compared with customer demand (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.2">  
<line x1="70" y1="300" x2="610" y2="300" />  
<line x1="70" y1="240" x2="610" y2="240" />  
<line x1="70" y1="180" x2="610" y2="180" />  
<line x1="70" y1="120" x2="610" y2="120" />  
<line x1="70" y1="60" x2="610" y2="60" />  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="58" y="304">0</text>  
<text x="58" y="244">20</text>  
<text x="58" y="184">40</text>  
<text x="58" y="124">60</text>  
<text x="58" y="64">80</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="320">0</text>  
<text x="160" y="320">1</text>  
<text x="250" y="320">2</text>  
<text x="340" y="320">3</text>  
<text x="430" y="320">4</text>  
<text x="520" y="320">5</text>  
<text x="610" y="320">6</text>  
<text x="340" y="345">Week</text>  
</g>  
<polyline points="70,240 160,228 250,228 340,228 430,228 520,228 610,228" fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="6 4" />  
<polyline points="70,240 160,48 250,300 340,144 430,240 520,228 610,228" fill="none" stroke="`#d9480f`" stroke-width="3" />  
<g fill="`#d9480f`" text-anchor="middle">  
<text x="160" y="38">Mill: 84</text>  
<text x="250" y="292">0</text>  
<text x="340" y="134">52</text>  
</g>  
<text x="560" y="214" fill="currentColor" text-anchor="middle">Customers: 24</text>  
</svg>

Customers changed once. The mill went up, down to zero, up again and down again before settling.

---

### Boundary Conditions & Failure Modes

#### When the swing changes

The growth you saw is not automatic. It depends on what each stage does with the orders it receives.

| Situation | What happens | The catch |
| --- | --- | --- |
| Every stage orders only what it is asked for | Orders go from 20 to 24 everywhere, with no extra swing. | All 8 extra pipeline crates come off each shelf, which falls from 20 to 12. |
| Demand never changes | The "change" part of the rule is zero, so orders stay flat. | This says nothing about how the chain handles a change. |
| Demand steps **down** from 20 to 16 | The swing still grows upstream. | The bakery's rule asks for −12 in week 1, so the zero limit cuts it to 0. |
| Lead time is longer | Under this house rule, orders stay the same. | Shelves and stock on order do change, and shortages can last longer. Rules that react to the shelf can also carry that delay into orders, as in the slow shower. |

The zero limit has a lasting effect. The mill could not "un-mill" 44 crates, so it ends with **60 on the shelf** instead of 20, while every other stage ends with 16.

#### Ledger errors to catch

| Error | Correction |
| --- | --- |
| Dropping a backorder next week | Add it to what you owe until it is shipped. |
| Counting an order as arriving at once | It arrives after shipping, at least 2 weeks later. |
| Using customer demand as the mill's demand | Each stage reads only the order from the stage directly below. |
| Leaving backorders out of stock on order | Stock on order = goods on trucks + your supplier's backorder to you. |

For example, the bakery's 72 on order in week 1 is 20 and 40 on the way, plus 12 the mill still owes.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Use the same four stages, lead time and house rule. Every stage starts with 30 on the shelf, 60 on order, no backorder, and 30 asked per week. From week 1, customers buy 35.
>
> 1. Record each stage's orders for weeks 1 to 3.
> 2. Keep the mill's full ledger for weeks 1 to 3.
> 3. Give the range of orders at each stage from week 0 to week 3.

> [!check]- Answer & Why  
> **Orders**
>
| Week | Customers | Shop | Wholesaler | Bakery | Mill |
| --- | --- | --- | --- | --- | --- |
| 1 | 35 | 40 | 50 | 70 | 110 |
| 2 | 35 | 35 | 30 | 10 | 0 |
| 3 | 35 | 35 | 35 | 40 | 70 |
>
> **Mill ledger**
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Starts | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 30 | 70 | 60 | 0 | 10 | 110 | 140 |
| 2 | 30 | 10 | 20 | 10 | 0 | 0 | 110 |
| 3 | 110 | 40 | 40 | 80 | 0 | 70 | 70 |
>
> **Ranges:** customers 5, shop 10, wholesaler 20, bakery 60, mill 110.
>
> **Why:** each stage adds the change it sees to the order it passes up. In week 2 the mill's rule gives $10-60=-50$, which becomes 0.

> [!question] Transfer: a new setting  
> A hospital ward orders gloves from the hospital store, which orders from a distributor. All three follow the house rule. The ward had been using 50 boxes a week. From week 1 it uses **44**.
>
> In week 2 the distributor's manager sees her own order jump above 50 and says, "The hospital must be using more gloves." Work out the orders for weeks 1 and 2 and test her claim.

> [!check]- Answer & Why
>
| Week | Ward use | Ward orders | Store orders | Distributor orders |
| --- | --- | --- | --- | --- |
| 1 | 44 | 38 | 26 | 2 |
| 2 | 44 | 44 | 50 | **74** |
>
> **Her claim is wrong.** Ward use fell from 50 to 44 and stayed there. The ward's order rose from 38 back to 44 only because its one-time cut was over. The rule treated that recovery as growth, and the store's rise from 26 to 50 then made the distributor order $50+24=74$.
>
> A drop in final use can produce a later order **above the old normal** further up the chain.

---

### Retention Anchors

**Decision trigger:** when orders upstream swing far more than final sales, write a weekly ledger for each stage and compare the ranges.

**Invariants**

- A backorder stays owed until it is shipped.
- Stock on order = goods on the way + the supplier's backorder to you.
- In a steady chain, stock on order = weekly demand × lead time.
- Each stage responds to the orders it receives, which may differ greatly from what customers buy.

**Common traps**

- "A 4-crate change stays a 4-crate change." Here it became a mill run of 84.
- "A big upstream order proves big customer demand." Trace it back one stage at a time.
- "Once demand is steady, the chain is steady at once." The mill was still working through the change weeks later.
