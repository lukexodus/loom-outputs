## The Value Stick: Slicing What a Product Is Worth

### Advance Organizer

This chapter is about one gap: **creating value is not the same as keeping it**. In the last unit, cola concentrate makers and bottlers worked on the same drink, yet the concentrate makers kept far richer profits. This unit gives you a measuring tool for gaps like that.

Start with three pairs of businesses. They are invented composites, built to show common patterns.

| Arena | Keeps a healthy margin | Margin is crushed |
| --- | --- | --- |
| **Platform** (an app connecting two groups) | A salon-booking app | A food-delivery app |
| **Direct-to-consumer** (a brand selling its own goods straight to buyers) | A skincare brand | A shoe brand selling below what it pays per pair |
| **Incumbent** (an established firm) | An equipment maker whose repair service rivals have not matched | An equipment maker that cut waste, as its rivals also did |

Every one of these firms can say "customers love us." That claim does not tell you who ends up with the money.

**What you already have:** *willingness to pay* is the most a buyer would hand over, and *willingness to sell* is the least a supplier would accept. The gap between them is the surplus from a trade. You will now cut that surplus into three pieces.

> [!question] Entry Prediction  
> A diner would pay up to $30 for a delivered dinner and is charged $24. The app pays the restaurant and courier $20 in total. They would have done the job for $16.
>
> The app raises the charge to $27, and the diner still orders. Does this order now create **more**, **less**, or **the same** value? Who is better off? Commit before opening.

> [!check]- Answer & Why  
> **The same value.** The dinner is still worth up to $30 to the diner, and providing it still requires at least $16 to satisfy the suppliers. The distance between those two is $14 before and after.
>
> The app gains $3 and the diner loses $3. The restaurant and courier are unaffected. Money moved between people, but nothing became more useful or easier to provide.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bag of coffee

A coffee subscription buys bags from a roaster and mails them to members.

- A member would pay **up to $20** for a bag (willingness to pay).
- The subscription **charges $15** (price).
- It **pays the roaster $9** (cost).
- The roaster would accept **as little as $6** (willingness to sell).

Picture these four amounts as marks on one vertical stick. This is the **value stick**.

| Mark on the stick | Amount | Gap below this mark | Who gets the gap |
| --- | --- | --- | --- |
| Willingness to pay | $20 | $20 − $15 = **$5** | Member |
| Price | $15 | $15 − $9 = **$6** | Subscription firm |
| Cost | $9 | $9 − $6 = **$3** | Roaster |
| Willingness to sell | $6 | (bottom of stick) |  |

The whole stick runs from $6 to $20, so it is **$14** long. The three gaps add to the same figure: $5 + $6 + $3 = $14.

#### Representational: moving versus stretching

In the picture below, the first stick is the starting point. On the second, only **price** has moved, so the boundary between **customer share** and **firm share** slides while the two ends stay put. On the third, **willingness to pay** has risen, so the stick itself is longer.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Three value sticks. The second is as tall as the first but has a higher price mark, giving the firm a bigger slice and the customer a smaller one. The third is taller because willingness to pay is higher, with a larger customer slice.](Attachments/ch02_it02_v1.webp)
*Moving price (middle stick) re-slices the same length. Raising willingness to pay (right stick) lengthens it.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

#### Abstract: the rule

Write $WTP$ for willingness to pay, $P$ for price, $C$ for cost (what the firm pays suppliers), and $WTS$ for willingness to sell. A **supplier** is anyone the firm pays to make the product possible, including its workers.

**Total value created** is the full length of the stick:

$$
\text{Total value created} = WTP - WTS
$$

It splits into three shares:

$$
WTP - WTS = \underbrace{(WTP - P)}_{\text{customer share}} + \underbrace{(P - C)}_{\text{firm share}} + \underbrace{(C - WTS)}_{\text{supplier share}}
$$

On the right side, $-P$ cancels $+P$, and $-C$ cancels $+C$. **Price and cost decide the cuts, not the length.**

#### Worked example: move one mark at a time

Each move below starts again from the original coffee stick (shares $5, $6, $3; total $14).

| Move | Why it happens | Customer | Firm | Supplier | Total |
| --- | --- | --- | --- | --- | --- |
| Price $15 → $17 | The member pays $2 more for the same bag. That $2 goes straight to the firm. | $3 | $8 | $3 | $14 |
| Cost $9 → $7 | The firm pushes the roaster's payment down. The roaster's minimum is unchanged, so this is a pure transfer. | $5 | $8 | $1 | $14 |
| Willingness to pay $20 → $25 | Members can now pick delivery dates, and value the bag more. Price is unchanged, so the member gets the gain for now. | $10 | $6 | $3 | **$19** |
| Willingness to sell $6 → $4 | Steady monthly orders cut the roaster's waste, so it could accept less. Cost is unchanged, so the roaster gets the gain for now. | $5 | $6 | $5 | **$16** |

Notice the pattern. A new outer mark first enlarges the neighbouring share. The firm receives some of it only if price or cost then moves too.

> [!question] Faded Example  
> Start from the original coffee stick. Nicer packaging raises the member's willingness to pay to $23. It is more work, so the roaster's willingness to sell rises to $7. The firm then charges $17 and pays the roaster $10.
>
> Step 1 (done for you): total value = $23 − $7 = $16.
>
> Step 2: find the three shares. Step 3: who is better or worse off than at the start?

> [!check]- Answer & Why
>
> - Customer share: $23 − $17 = **$6** (up $1)
> - Firm share: $17 − $10 = **$7** (up $1)
> - Supplier share: $10 − $7 = **$3** (unchanged)
> - Check: $6 + $7 + $3 = $16
>
> Nobody is worse off, even though price went up. The stick grew by $2 because buyers' valuation rose by $3 while the supplier's minimum rose by only $1. The roaster is paid $1 more, which exactly covers its $1 of extra burden.

---

### First-Principles Mechanism & Misconceptions

#### Why only the outer marks create value

A trade makes the world better off by the difference between what the result is worth to the buyer and what it takes to get the supplier to provide it. So value grows only if:

1. Buyers come to value the product **more** ($WTP$ rises), or
2. Suppliers can provide it while giving up **less** ($WTS$ falls).

A payment is money leaving one pocket and entering another. When both outer marks move, the change in total value is the change in $WTP$ minus the change in $WTS$.

```mermaid
flowchart TD
    A["A company changes something"] --> B{"Did willingness to pay or willingness to sell move?"}
    B -->|"Yes"| C["Total value changes by the WTP change minus the WTS change"]
    B -->|"No"| D["Total value per completed trade is unchanged"]
    C --> E{"Did price or cost also move?"}
    D --> E
    E -->|"Price"| F["Money shifts between customer and firm"]
    E -->|"Cost"| G["Money shifts between firm and supplier"]
    E -->|"Neither"| H["Any new value stays with the neighbouring share"]
```

#### Boundary conditions

- **Firm share is not profit.** It is measured per unit, before fixed costs. When $C$ is all variable cost, it equals contribution per unit. A positive firm share can still leave returns below the cost of capital.
- **Firm share can be negative.** A firm can sell below cost for a while, usually on investors' money. A willing, informed customer or supplier does not knowingly accept a negative share.
- **The outer marks are estimates.** Price and payments appear in records. Willingness to pay and to sell must be inferred from behaviour, surveys, or tests.

#### Misconception 1: "Raising price creates more value"

> [!question] Predict  
> Three people would pay up to $20, $16, and $12 for a bag. Each bag needs a roaster whose willingness to sell is $6. The firm raises its price from $11 to $15. What happens to total value across all three?

> [!check]- Answer & Why  
> **It falls from $30 to $24.**
>
> - At $11, all three buy: $14 + $10 + $6 = $30.
> - At $15, the third person walks away: $14 + $10 = $24.
>
> **Refute:** for each trade that still happens, price only re-slices. Across many buyers, a higher price can also stop trades, and a trade that never happens creates nothing.
>
> **Repair:** price divides value on each completed sale and influences how many sales are completed. If a higher price itself makes some buyers value the item more (a status good, say), record that separately as a rise in willingness to pay.

#### Misconception 2: "A firm can only gain at the customer's expense"

> [!question] Predict  
> A firm wants its share to rise by $2 per unit. Must the customer's share fall?

> [!check]- Answer & Why  
> **No.**
>
> - Raise willingness to pay by $4 and price by $2 (cost and willingness to sell unchanged). The firm gains $2 and the customer *also* gains $2.
> - Make the work easier or more attractive, so willingness to sell falls by $3, and pay $2 less. The firm gains $2, the supplier still gains $1, and the customer is untouched.
>
> **Refute:** the gain can come from a longer stick.
>
> **Repair:** a firm can gain from the customer, from the supplier, or from newly created value. Ask which one.

#### Three popular claims the stick helps you test

| Claim | What may be true | What does not follow |
| --- | --- | --- |
| "Our operational effectiveness is our strategy." | Less waste can lengthen the stick. | If rivals copy the improvement and compete on price, the gain passes to customers. |
| "We were first, so our lead will last." (first-mover advantage) | An early seller may enjoy a large firm share at first. | A later seller can offer similar worth at a lower price. The stick is a snapshot, not a promise. |
| "Network effects protect us." (each added user makes the product worth more to other users) | Willingness to pay can rise as users join. | If users and suppliers can easily use a rival app too, competition can still squeeze the firm's share. |

---

### Contrasting Cases

Here are the opening pairs with **illustrative numbers**. Amounts are per booking, order, pair, bottle, or machine part.

| Business | WTP | Price | Cost | WTS | Total | Customer | Firm | Supplier |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Salon-booking app | 40 | 30 | 22 | 18 | 22 | 10 | **8** | 4 |
| Food-delivery app | 40 | 24 | 23 | 18 | 22 | 16 | **1** | 5 |
| Skincare brand | 90 | 70 | 40 | 35 | 55 | 20 | **30** | 5 |
| Shoe brand | 60 | 45 | 50 | 40 | 20 | 15 | **−5** | 10 |
| Equipment maker with unmatched service | 115 | 90 | 70 | 60 | 55 | 25 | **20** | 10 |
| Lean equipment maker, copied by rivals | 100 | 70 | 60 | 50 | 50 | 30 | **10** | 10 |

**Platforms:** the two sticks are *identical in length*. The delivery app simply keeps $1 where the booking app keeps $8. "We create lots of value" cannot tell them apart.

**Direct-to-consumer:** the shoe brand does create value ($20). Its customers and suppliers receive $25 between them, and the firm covers the extra $5. Growth in sales would deepen the loss unless a mark moves.

**Incumbents:** before improving, the lean maker had WTP 100, price 80, cost 70, and WTS 60. Its total was $40 and its firm share $10. Cutting waste lengthened the stick to $50, but after rivals did the same, price fell to $70. Its firm share is back to $10, and customers hold the extra $10. The other maker's customers *and* firm both have large shares. The table shows that result, but it does not by itself show how long it will last.

#### Non-example

> "We sold 100,000 units at $20, so we created $2 million of value."

That $2 million is **revenue**: price times quantity. It contains neither willingness to pay nor willingness to sell, so it cannot measure total value created. The true figure could be larger or smaller.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the three shares. Then explain why price does not appear in total value.

> [!check]- Answer & Why  
> Customer share is $WTP - P$, firm share is $P - C$, and supplier share is $C - WTS$. Adding them cancels $P$ and $C$, leaving $WTP - WTS$.
>
> The reason behind the algebra: price is a transfer. It changes who holds the value of a completed trade, not how much the product is worth to the buyer or how much the supplier must give up.

> [!question] 2. Discrimination  
> Which moves change the **length** of the stick, and which only **re-slice** it?  
> a) A ride app takes a bigger cut of each fare from drivers, with the fare unchanged.  
> b) The app lets drivers choose their hours, so they would now drive for less.  
> c) A streaming service cuts its monthly price.  
> d) A gym adds all-night access that members value.

> [!check]- Answer & Why
>
> - **a) Re-slice.** Money moves from supplier to firm.
> - **b) Longer.** Drivers' willingness to sell falls.
> - **c) Re-slice** for each existing subscriber, from firm to customer. It may also add subscribers, which adds completed trades and so adds value across the market.
> - **d) Longer**, if the extra worth to members exceeds any rise in suppliers' willingness to sell (for example, night staff needing more to work those hours).

> [!question] 3. Novel transfer  
> A meal-kit pitch says: "We created more value this year. We raised our price from $40 to $44 and cut what we pay farms and packers from $30 to $27, so our margin more than doubled." Customers would pay up to $50. Suppliers would accept $22. Neither figure changed, and assume the same orders occur. Judge the claim.

> [!check]- Answer & Why
>
|  | Customer | Firm | Supplier | Total |
| --- | --- | --- | --- | --- |
| Before | $10 | $10 | $8 | $28 |
| After | $6 | $17 | $5 | $28 |
>
> **The claim is false.** The margin did rise, but no value was created. The firm's extra $7 is $4 taken from customers and $3 taken from suppliers.
>
> To support the claim, the company would need evidence that customers now value the kit more, or that suppliers can provide it while giving up less. You would also want to check whether customers or suppliers start leaving.

> [!question] 4. Spiral link: value before price  
> A client would pay up to $900 for a logo. A designer would do it for as little as $300. A freelance platform charges the client $700 and pays the designer $450. Find the surplus and divide it. What has the stick added to the simple two-party trade?

> [!check]- Answer & Why  
> Total surplus is $900 − $300 = **$600**. The client gets $200, the platform $250, and the designer $150.
>
> The outer limits are the same ones you used before. The stick adds a firm in the middle with two separate money marks, so you can see which side each dollar of its margin sits next to. This assumes the job happens through the platform. If client and designer would have met without it, the platform did not create the whole $600.

---

### Retention Anchors

**Primitives**

- Total value created $= WTP - WTS$
- Customer share $= WTP - P$
- Firm share $= P - C$
- Supplier share $= C - WTS$

**Causal edges**

- WTP up → longer stick
- WTS down → longer stick
- Price up → customer to firm, on sales that still happen
- Cost down, with WTS unchanged → supplier to firm
- Price too high for some buyers → fewer trades → less total value

**Refuted**

- "Raising price creates value." It re-slices each sale and can lose others.
- "The firm gains only if the customer loses." It can gain from new value or from the supplier side.
- "A long stick means a rich firm." Equal lengths can leave the firm with very different shares.
- "Revenue measures value created." It contains neither outer mark.
