## How a Ripple Becomes a Wave

### Advance Organizer

**Where this fits:** this is Chapter 4, Inventory Whiplash. You have placed orders in the ordering game. Now you will trace *why* orders can swing wildly, so that the next unit can build a calmer ordering rule.

**The problem it solves:** a supplier sees a huge jump in orders. Did customers suddenly want much more, or did the ordering system create the jump?

**What we need first, and why:**

- *Play the Ordering Game* had you place orders while goods took time to arrive.
- *Reading Loop Fingerprints* showed that delayed correction can draw an up-and-down (oscillating) graph.
- **Order lead time** is the wait between ordering and receiving. **Stock on order** is what you have ordered but not yet received.

Three new words: the **end customer** is the person who finally buys the item. **Upstream** means toward the factory. **Downstream** means toward the end customer.

All shops, factories and numbers here are invented for teaching, so you can check every table by hand. Statements about real research carry citations.

> [!question] Ready check  
> A shop ordered 10 crates last week and 10 the week before. Neither order has arrived. How much stock is on order?

> [!check]- Answer & Why  
> **20 crates.** Both orders are still travelling. They are not on the shelf, but they are coming. Keep this idea ready, because the whole unit depends on it.

---

> [!question] Entry Prediction  
> A shop sells 10 crates of juice every week. In **one** week it sells 14, then goes back to 10 for good.
>
> Each week the shopkeeper orders: *crates sold this week, plus however many the shelf is short of 20*. If the shelf holds more than 20, she subtracts the extra. An order cannot go below zero. An order placed at the end of week 1 arrives at the start of week 4.
>
> Over the next few months, what is her largest weekly order? **A)** 14 **B)** 18 **C)** 28

> [!check]- Answer & Why  
> **C) 28 crates**, even though customers never bought more than 14. She keeps ordering to fix a gap without counting the fix that is already travelling. You will trace this below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete chain

The shop buys from a **wholesaler** (a business that sells to shops). The wholesaler buys from a factory.

```mermaid
flowchart LR
    C["End customers"] -->|"buy from"| S["Shop"]
    S -->|"orders"| W["Wholesaler"]
    W -->|"orders"| F["Factory"]
    F -.->|"goods, after a delay"| W
    W -.->|"goods, after a delay"| S
```

The wholesaler never sees the people buying juice. It sees only the shop's orders.

#### Step 2: Worked example, the shelf-only rule

Before week 1 everything is steady: 20 crates on the shelf, orders of 10, and two orders of 10 on the way whenever she places a new one. Assume her supplier sends every order in full and on time.

Each week runs in this order: delivery arrives, customers buy, she counts the shelf, she orders.

| Week | Arrives | Sold | Shelf at end | Order | Why |
| --- | --- | --- | --- | --- | --- |
| 0 | 10 | 10 | 20 | 10 | Steady |
| 1 | 10 | **14** | 16 | 14 + 4 = **18** | Sold more, shelf is 4 short |
| 2 | 10 | 10 | 16 | 10 + 4 = **14** | Still 4 short, so she orders the 4 again |
| 3 | 10 | 10 | 16 | 10 + 4 = **14** | And again |
| 4 | 18 | 10 | 24 | 10 − 4 = **6** | Week 1's order lands, shelf is over |
| 5 | 14 | 10 | 28 | 10 − 8 = **2** | More extras land |
| 6 | 14 | 10 | 32 | **0** | Far too much stock |

Her cuts then cause a new shortage later:

| Week | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Shelf at end | 28 | 20 | 10 | 2 | 2 | 12 | 30 |
| Order | 2 | 10 | 20 | **28** | **28** | 18 | 0 |

One busy week produced a repeating swing. This is the delayed-oscillation shape.

> [!question] Checkpoint  
> In week 2, customers bought the normal 10. Why did she still order 14?

> [!check]- Answer & Why  
> The shelf was still 4 short, and her rule looks only at the shelf. It ignores the 18 crates ordered in week 1 that are still travelling, so the same shortage gets ordered a second time.

#### Step 3: Change one thing

Now add one term. Normally 20 crates are on the way when she orders. If more than 20 are coming, she subtracts the extra:

$$
\text{order} = \text{sold} + (20 - \text{shelf}) + (20 - \text{on the way})
$$

As before, a negative result means ordering zero.

| Week | Arrives | Shelf at end | On the way | Order |
| --- | --- | --- | --- | --- |
| 1 | 10 | 16 | 20 | 14 + 4 + 0 = **18** |
| 2 | 10 | 16 | 10 + 18 = 28 | 10 + 4 − 8 = **6** |
| 3 | 10 | 16 | 18 + 6 = 24 | 10 + 4 − 4 = **10** |
| 4 | 18 | 24 | 6 + 10 = 16 | 10 − 4 + 4 = **10** |
| 5 | 6 | 20 | 10 + 10 = 20 | **10** |

The swing dies out. Her first order is still bigger than the sales blip, so this is **not** a perfect rule. It does stop her from ordering the same shortage again and again. The next unit works on the rule further.

#### Step 4: Pass the orders upstream

Go back to the shelf-only shop. Suppose the wholesaler also uses the shelf-only rule, with a 20-crate shelf and the same delay. Its "sales" are the shop's orders.

| Week | Arrives | Ships to shop | Shelf at end | Wholesaler's order |
| --- | --- | --- | --- | --- |
| 1 | 10 | 18 | 12 | 18 + 8 = **26** |
| 2 | 10 | 14 | 8 | 14 + 12 = **26** |
| 3 | 10 | 14 | 4 | 14 + 16 = **30** |
| 4 | 26 | 6 | 24 | 6 − 4 = **2** |
| 5 | 26 | 2 | 48 | **0** |
| 6 | 30 | 0 | 78 | **0** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Line graph of weeks 0 to 6. Customer sales peak at 14, shop orders peak at 18, wholesaler orders peak at 30.">  
<title>Orders swing more at each step upstream (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="15" fill="currentColor">Orders swing more at each step upstream (svg_diagram)</text>  
<path d="M60 280H600 M60 200H600 M60 120H600 M60 40H600" stroke="currentColor" stroke-opacity="0.18" fill="none" />  
<g font-size="12" fill="currentColor" text-anchor="end"><text x="48" y="284">0</text><text x="48" y="204">10</text><text x="48" y="124">20</text><text x="48" y="44">30</text></g>  
<g font-size="12" fill="currentColor" text-anchor="middle"><text x="60" y="298">0</text><text x="150" y="298">1</text><text x="240" y="298">2</text><text x="330" y="298">3</text><text x="420" y="298">4</text><text x="510" y="298">5</text><text x="600" y="298">6</text><text x="320" y="316">Week (vertical: crates)</text></g>  
<polyline points="60,200 150,168 240,200 330,200 420,200 510,200 600,200" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="60,200 150,136 240,168 330,168 420,232 510,264 600,280" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="10 5" />  
<polyline points="60,200 150,72 240,72 330,40 420,264 510,280 600,280" fill="none" stroke="`#dc2626`" stroke-width="3" stroke-dasharray="3 4" />  
<g font-size="12" fill="currentColor"><text x="156" y="164">14</text><text x="156" y="132">18</text><text x="338" y="38">30</text></g>  
<path d="M70 345H110" stroke="`#2563eb`" stroke-width="3" />  
<path d="M255 345H295" stroke="`#d97706`" stroke-width="3" stroke-dasharray="10 5" />  
<path d="M430 345H470" stroke="`#dc2626`" stroke-width="3" stroke-dasharray="3 4" />  
<g font-size="12" fill="currentColor"><text x="117" y="349">Customer sales</text><text x="302" y="349">Shop orders</text><text x="477" y="349">Wholesaler orders</text></g>  
</svg>

#### Step 5: The abstract rule

The **bullwhip effect** is the growth of order swings as you move upstream. It is named for the way motion varies along a cracked whip. Researchers Lee, Padmanabhan and Whang describe orders varying more than sales, with a distortion that tends to increase as one moves upstream. [gsb.stanford.edu](https://www.gsb.stanford.edu/insights/whang-lee-eliminating-bullwhip-effect-supply-chains)[ie.bilkent.edu.tr](https://courses.ie.bilkent.edu.tr/ie102/wp-content/uploads/sites/12/2019/02/Lee-Padmanabhan-Whang-1997-MS.pdf)

To test for it, compare **ranges** (largest minus smallest) over the same weeks. In weeks 0 to 6:

$$
\underbrace{14-10=4}_{\text{customer sales}} \;<\; \underbrace{18-0=18}_{\text{shop orders}} \;<\; \underbrace{30-0=30}_{\text{wholesaler orders}}
$$

---

### First-Principles Mechanism & Misconceptions

#### Cause 1: Ignored pipeline stock, made possible by lag

**Ignored pipeline stock** means ordering as if the goods already on the way did not exist. The "pipeline" is your stock on order.

The causal chain is:

1. The shelf runs short, so you order.
2. Because of lead time, the shelf **stays** short for a while.
3. You read the unchanged shelf as "my order was not enough" and order again.
4. All the orders eventually arrive, so you have too much and cut hard.

In weeks 1 to 3 our shop ordered $8 + 4 + 4 = 16$ crates above normal, to cover a real extra need of 4.

This is the Slow Shower again. The order is the tap, the goods on the way are the water still in the pipe, and the shelf is the temperature on your skin.

The pattern has been studied with a supply-chain exercise called the Beer Game. John Sterman's 1989 work found that players tend to ignore some or all of their pipeline inventory. [link.springer.com](https://link.springer.com/article/10.1007/s10696-009-9054-3)

#### Cause 2: Order batching

**Order batching** means saving up needs and ordering them in one lump. Real firms may do it because it saves time and money. [gsb.stanford.edu](https://www.gsb.stanford.edu/index%2ephp/insights/whang-lee-eliminating-bullwhip-effect-supply-chains)

A shop sells 10 a week but orders once every 4 weeks:

| Week | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Sales | 10 | 10 | 10 | 10 |
| Order | 40 | 0 | 0 | 0 |

The average order is 10, the same as sales. But the median is 0, and the order range is 40 while the sales range is 0.

Timing matters too. If four such shops all order in week 1, the supplier sees 160, 0, 0, 0. If each picks a different week, it sees 40, 40, 40, 40.

#### Cause 3: Shortage gaming

**Shortage gaming** means ordering more than you need because you expect the supplier to ration (hand out only part of each order).

A supplier has 60 crates. Three shops each truly need 30. It shares the crates in proportion to what each shop orders.

| Orders (A, B, C) | Total ordered | A gets | B gets | C gets |
| --- | --- | --- | --- | --- |
| 30, 30, 30 | 90 | 20 | 20 | 20 |
| **60**, 30, 30 | 120 | **30** | 15 | 15 |
| 60, 60, 60 | 180 | 20 | 20 | 20 |

Inflating helps A if the others stay honest. Once everyone inflates, nobody gains, and the supplier sees demand for 180 when the real need is 90. When supply recovers, shops may cancel the padding.

One proposed remedy is to share scarce goods by past usage, not on present orders. Then a bigger order no longer buys a bigger share. [ischool.berkeley.edu](https://courses.ischool.berkeley.edu/i290-4/s03/readings/bullwhip.htm)

#### Where each cause applies

| Cause | Needs | Clue to look for |
| --- | --- | --- |
| Ignored pipeline stock | A delay long enough that you order again before goods arrive | Repeat orders while earlier ones are still travelling |
| Order batching | A reason to lump orders together | Regular lumps with quiet gaps |
| Shortage gaming | An expected shortage and a sharing rule that rewards big orders | Jump after shortage news, then cancellations |

Causes can combine. A range test shows that swings grew, but not why.

```mermaid
flowchart TD
    A["Upstream order spike"] --> B{"Did end-customer sales swing as much?"}
    B -->|"Yes"| R["Real demand change"]
    B -->|"No, much less"| D["Amplification: check all three"]
    D --> E["Repeat orders during lead time? Ignored pipeline"]
    D --> F["Calendar or load-size lumps? Batching"]
    D --> G["Fear of rationing? Shortage gaming"]
```

#### Misconception 1: "A warehouse spike proves customers wanted more"

> [!question] Predict  
> The wholesaler orders 30 crates in week 3. How many did end customers buy that week?

> [!check]- Answer & Why  
> **10, the normal amount.**
>
> **Refute:** an order is a decision made by the stage below, not a direct reading of customer demand.
>
> **Repair:** before explaining any spike, put end-customer sales and orders side by side for the same weeks. Allow for the delay between them.

#### Misconception 2: "If each stage is sensible, the chain is sensible"

> [!question] Predict  
> Each shop in the rationing table inflates its order to protect itself. Does that protect the group?

> [!check]- Answer & Why  
> **No.** All three still get 20, and the supplier now sees false demand.
>
> **Refute:** a choice that helps one stage can harm the whole chain. Lee and colleagues argue that the effect can follow from players' rational behavior within the way the chain is set up.  
> [mis.temple.edu](https://community.mis.temple.edu/mis3537beaver2016/files/2016/01/Bullwhip-Effect-on-SC.pdf)  
> **Repair:** judge the ordering rules together. This is the same trap as keeping every step busy: a good local score does not guarantee good system flow. Ordering extra "to be safe" can also add risk, because padded orders may lead to goods nobody needs.

#### Misconception 3: "The buyer was careless"

> [!question] Predict  
> You replace our shopkeeper with a very careful new one who follows the same shelf-only rule. What changes?

> [!check]- Answer & Why  
> **Nothing.** The same inputs and rule give the same table.
>
> **Repair:** do not stop at "human error." Ask why the order looked reasonable. Here the trigger showed shelf stock and left out stock on order. Fix that: show what is on the way and subtract the extra.

---

### Contrasting Cases

| Case | What end users do | What the supplier sees | Diagnosis |
| --- | --- | --- | --- |
| **A.** A clinic reorders gloves daily while the shelf looks low. Delivery takes 6 days. | Use is steady | Several large orders in a row, then none | Ignored pipeline stock, with lag |
| **B.** An office orders paper on the first of each month. | Use is steady | A monthly lump | Order batching |
| **C.** Stores hear that batteries will be rationed. | Buy as usual | Orders triple, later cancellations | Shortage gaming |
| **Non-example.** A bakery's sales rise from 10 to 30 sacks of rolls a week and stay there. Supplies arrive overnight, and its orders go from 10 to 30. | Buy much more | Orders rise by the same amount | Real demand, **not** bullwhip |

The non-example has large orders but no amplification: both changed by 20.

#### Now you finish the trace

A pharmacy wants 30 packs on its shelf. It normally sells and orders 10 a week, so 20 are on the way when it orders. In week 1 it sells 15, then 10 again. Delivery timing matches the juice shop.

**Worked week 1:** 10 arrive, 15 sell, the shelf ends at 25. Under the shelf-only rule, the order is $15 + 5 = 20$.

> [!question] Faded step 1  
> Find the shelf-only orders for weeks 2 and 3. How much did weeks 1 to 3 order above normal, and what was the real extra need?

> [!check]- Answer & Why  
> Each week 10 arrive and 10 sell, so the shelf stays at 25. Each order is $10 + 5 = 15$.
>
> Extra ordered is $10 + 5 + 5 = 20$, for a real need of **5**. The unchanged shelf triggered repeat orders for the same gap.

> [!question] Faded step 2  
> Redo weeks 2 and 3 with the extra term $(20 - \text{on the way})$.

> [!check]- Answer & Why  
> **Week 2:** on the way is $10 + 20 = 30$, so the order is $10 + 5 - 10 = 5$.
>
> **Week 3:** on the way is $20 + 5 = 25$, so the order is $10 + 5 - 5 = 10$.
>
> Total extra across weeks 1 to 3 is $10 - 5 + 0 = 5$, exactly the real need. Counting the pipeline cancels the repeat ordering.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how lead time plus ignored pipeline stock turns a small shortage into a large order swing.

> [!check]- Answer & Why  
> The shortage stays visible while the replacement travels. A buyer who ignores what is on the way orders for it again. The orders then arrive together, creating excess and a sharp cut.
>
> A strong answer includes the delay, the repeat order and the later reversal.

> [!question] 2. Discrimination  
> Name the most likely cause of each report, and one record you would check.
>
> - **P:** A factory gets heavy orders in the last week of each quarter and very few otherwise. Store sales are level.
> - **Q:** After news of a part shortage, dealers double their orders. Many cancel when supply returns.
> - **R:** A depot's orders and end-customer sales both rose by about 40 units a week and stayed up.

> [!check]- Answer & Why
>
> - **P: batching.** Check the buyers' ordering calendar, because lumps that follow dates point to a timing rule.
> - **Q: shortage gaming.** Check orders against past usage and cancellations, to see whether they were padded.
> - **R: likely real demand.** Check that both cover the same period. Equal-sized changes show no clear amplification.

> [!question] 3. Novel transfer  
> A manager needs to fill **one** empty job. Hiring takes three months. At the start of each month the job is still empty, she sends the recruiting team another hiring request. She does not count earlier requests. The recruiting team says, "Her department must be growing fast."
>
> Diagnose the cause, explain the error in that conclusion, and give the highest-leverage fix.

> [!check]- Answer & Why  
> By the start of month 3 there are three requests for one job. This is **ignored pipeline stock made worse by lag**. The open requests are the "stock on order."
>
> Requests are not the same as real need, so they do not show growth.
>
> The fix is to show open requests next to empty jobs and allow a new request only for a job not already covered. This changes the information and rule that create the duplicates. Telling her to "be careful" changes neither.

> [!question] 4. Spiral link: capacity and recovery  
> Suppose a factory can make 12 crates a week and had no backlog. It receives the wholesaler's orders for weeks 1 to 7: **26, 26, 30, 2, 0, 0, 0**. When does the backlog clear, and why is running flat out during the spike not proof of high end demand?

> [!check]- Answer & Why  
> Each week, new backlog is old backlog plus orders minus 12, never below zero.
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backlog | 14 | 28 | 46 | 36 | 24 | 12 | 0 |
>
> It clears at the **end of week 7**. The factory is busy with amplified orders while customers bought only 4 extra crates in total. A busy factory may be making goods the chain does not need, which is overproduction.

---

### Retention Anchors

**Primitives**

- **Bullwhip effect:** order swings grow as you move upstream.
- **Ignored pipeline stock:** forgetting what is already on the way.
- **Order batching:** saving needs into lumps.
- **Shortage gaming:** padding orders to win a bigger share.

**Causal edges**

- Lead time + ignored pipeline → repeat orders → excess → sharp cuts.
- Batching + shared timing → bigger lumps upstream.
- Expected rationing + share-by-order rule → inflated orders → false demand.
- One stage's orders → the next stage's demand.

**Refuted ideas**

- An order spike does not prove a customer demand spike.
- Sensible local choices do not guarantee a sensible chain.
- "Careless staff" is not a finished diagnosis. Look at the delay, the information and the rule.
