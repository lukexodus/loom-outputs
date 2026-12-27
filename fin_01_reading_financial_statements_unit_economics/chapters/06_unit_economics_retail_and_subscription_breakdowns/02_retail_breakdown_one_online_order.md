## Retail Breakdown: One Online Order

### Advance Organizer

**Goal:** rebuild what one online order really adds or removes, starting from a messy list of costs, and then find a change that makes it positive.

**You already have:**

- From *Revenue Tripled, Losses Tripled*: pick a **unit** (here, one order) and separate the costs that unit causes from **shared overhead**.
- From *Booked, Not Banked*: revenue is recorded when it is earned on delivery, and cash may move at a different time.
- From *Contribution Margin and Break-Even*: price minus variable cost is what each unit puts toward fixed costs. Here you correct both the price and the variable cost.

**Use this when** a company sells physical goods one order at a time and its income statement looks healthier at the top than at the bottom.

Here is the case. Trailhead Packs, a made-up online backpack shop, reports this month on 5,000 orders:

| Income statement line | Amount |
| --- | --- |
| Net revenue | $157,500 |
| Cost of goods sold | (91,200) |
| **Gross profit (42% of net revenue)** | **66,300** |
| Fulfillment expense | (23,000) |
| Marketing: "free delivery and returns" | (57,000) |
| General and administrative | (22,550) |
| **Operating loss** | **(36,250)** |

A 42% gross margin looks comfortable. The loss says something below that line is large.

> [!question] Entry Prediction  
> Trailhead plans to triple its orders to 15,000. Shared costs stay flat. Will fixed-cost spreading (operating leverage) shrink the loss?

> [!check]- Answer & Why  
> **No. The loss grows from $36,250 to $80,150.** Spreading fixed costs only helps if each extra order contributes something positive. Here each average order loses money once every cost it causes is counted, so more orders mean more loss. Net revenue would triple to $472,500, so fast revenue growth would sit right beside a much bigger loss. You will rebuild the per-order number below.

---

### Conceptual Why + Worked Example

#### Three ideas to add

**Discounts and returns.** The **list price** is the price on the tag. A **discount** is a reduction given at the sale. A **return** is when the customer sends the item back for a refund. What is left after discounts and refunds is **net revenue**. Accounting standards (GAAP and IFRS) reduce revenue for discounts and *expected* returns. The list price is never the revenue of a discounted order.

**Fulfillment, delivery and payment costs.** **Fulfillment** is the work of taking an item off the shelf and sealing it into a parcel. **Delivery** is paying a courier to carry it. A **payment cost** is the fee a card processor keeps for moving the customer's money.

**Fully loaded order contribution.** This is the average net revenue per order minus *every* cost that orders cause, including each order's share of returns. Shared overhead is not yet subtracted.

#### One parcel

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A parcel with a backpack and receipt, with labels for discount, item, picking labor, box, courier, card fee and return label.](Attachments/ch06_it02_v1.jpg)
*Each deduction has a cause you can point to on one order.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

Look at the **discount on the receipt**, then the **item**, **picking labor**, **box**, **courier**, **card fee** and **return label**. None of the costs would exist without an order. That gives you the test:

> **If there were one more average order, would this amount go up?** If yes, it belongs to the order, whatever the income statement calls it.

#### The messy cost dump

- Backpack list price $60. Every order used a 25% promo code.
- Supplier charges $24 per backpack.
- Warehouse partner charges $3 per order to pick and pack.
- Box and filler cost $1 per order.
- Courier charges $9 per parcel (filed under *marketing*).
- Card processor keeps 3% of the charge plus $0.30, and does not give it back on refunds.
- 30 of every 100 orders are returned for a full refund.
- Each return needs an $8 prepaid label (filed under *marketing*) and $2 of inspection.
- 80% of returned packs can be resold as new. The rest are thrown out.
- Monthly: warehouse lease $6,000, salaried staff $7,500, website platform $800.

#### Step 1: Start from the price actually charged

$\$60 - 25\% \times \$60 = \$45$

*Why:* the other $15 was never owed by the customer.

#### Step 2: Sort every cost

| Caused by orders | Shared overhead |
| --- | --- |
| Item, pick and pack, box, courier, card fee, return label, inspection | Lease, salaries, website ($14,300 a month) |

*Why:* free shipping is free **to the customer**. Trailhead still pays $9 each time. Calling it marketing moves the line on the statement and leaves the cause unchanged.

#### Step 3: Follow 100 orders, including the ones that come back

```mermaid
flowchart TD
    A["100 orders, each charged 45"] --> B["70 kept: revenue stays"]
    A --> C["30 returned: revenue refunded"]
    C --> D["24 resold: item cost recovered"]
    C --> E["6 thrown out: item cost lost"]
    A --> F["All 100 cause pick, box, courier, card fee"]
    C --> G["All 30 cause label and inspection"]
```

*Why 100 orders:* a single order is either kept or returned. An average across 100 lets every order carry its fair share of returns.

#### Step 4: Subtract, then divide by 100

| Line (100 orders) | Calculation | Amount |
| --- | --- | --- |
| Charged | 100 × $45 | $4,500 |
| Refunds | 30 × $45 | (1,350) |
| **Net revenue** |  | **3,150** |
| Item cost, net of resold packs | (100 − 24) × $24 | (1,824) |
| Pick and pack | 100 × $3 | (300) |
| Box | 100 × $1 | (100) |
| Courier | 100 × $9 | (900) |
| Card fees | 100 × $1.65 | (165) |
| Return labels | 30 × $8 | (240) |
| Inspection | 30 × $2 | (60) |
| **Total contribution** |  | **(439)** |

**Fully loaded contribution = −$4.39 per order.**

Compare the shortcut: list price minus item cost says each order makes $36. The full rebuild says it loses $4.39.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 400" role="img" aria-label="Waterfall from 60 list price down to minus 4.39 contribution per order">  
<text x="360" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="`#808080`">One average order, in dollars (svg_diagram)</text>  
<line x1="30" y1="320" x2="712" y2="320" stroke="`#808080`" stroke-width="1" />  
<rect x="40" y="50" width="46" height="270" fill="`#4a78b5`" />  
<rect x="102" y="50" width="46" height="67.5" fill="`#c0504d`" />  
<rect x="164" y="117.5" width="46" height="60.75" fill="`#c0504d`" />  
<rect x="226" y="178.25" width="46" height="82.08" fill="`#c0504d`" />  
<rect x="288" y="260.33" width="46" height="13.5" fill="`#c0504d`" />  
<rect x="350" y="273.83" width="46" height="4.5" fill="`#c0504d`" />  
<rect x="412" y="278.33" width="46" height="40.5" fill="`#c0504d`" />  
<rect x="474" y="318.83" width="46" height="7.43" fill="`#c0504d`" />  
<rect x="536" y="326.26" width="46" height="10.8" fill="`#c0504d`" />  
<rect x="598" y="337.06" width="46" height="2.7" fill="`#c0504d`" />  
<rect x="660" y="320" width="46" height="19.76" fill="`#7b4fa0`" />  
<g font-size="12" text-anchor="middle" fill="`#808080`">  
<text x="63" y="44">60.00</text>  
<text x="125" y="44">−15.00</text>  
<text x="187" y="111">−13.50</text>  
<text x="249" y="172">−18.24</text>  
<text x="311" y="254">−3.00</text>  
<text x="373" y="268">−1.00</text>  
<text x="435" y="272">−9.00</text>  
<text x="497" y="312">−1.65</text>  
<text x="559" y="312">−2.40</text>  
<text x="621" y="312">−0.60</text>  
<text x="683" y="357">−4.39</text>  
<text x="63" y="380">List</text>  
<text x="125" y="380">Discount</text>  
<text x="187" y="380">Refunds</text>  
<text x="249" y="380">Item</text>  
<text x="311" y="380">Pick</text>  
<text x="373" y="380">Box</text>  
<text x="435" y="380">Courier</text>  
<text x="497" y="380">Card</text>  
<text x="559" y="380">Label</text>  
<text x="621" y="380">Inspect</text>  
<text x="683" y="380">Result</text>  
</g>  
</svg>

The same steps as one equation, with price charged $P$, return rate $r$, resellable share $s$, item cost $K$, pick $F$, box $B$, courier $D$, card fee $f$, label $L$ and inspection $I$:

$$
C = (1-r)P - \big[(1-rs)K + F + B + D + f + r(L+I)\big]
$$

#### Step 5: Find the change that closes the $4.39 gap

Change **one thing at a time** and recompute every line it touches.

| Single change | New contribution | Why |
| --- | --- | --- |
| Discount 25% → 10% | +$1.64 | More revenue per kept order, slightly higher card fee |
| Return rate 30% → 15% | +$0.98 | Fewer refunds, labels and lost packs |
| Charge $6 delivery, non-refundable | +$1.43 | Recovers most of the courier cost |
| Courier $9 → $4.50 | +$0.11 | Barely works, even after halving the rate |

Each result assumes customers keep ordering and returning as before. A smaller discount or a delivery charge could reduce orders, so test that before rollout.

With the $6 charge, break-even volume is $14{,}300 / 1.43 = 10{,}000$ orders a month. At −$4.39, **no volume** breaks even.

---

### Faded Example

A sneaker shop, per order:

- List price $80 with a 10% discount.
- Item $40, pick and pack $4, box $2, courier $10.
- Card fee 3% of the charge, not returned on refunds.
- 25% of orders are returned. Each return costs a $10 label and $4 inspection.
- 60% of returned pairs can be resold.

> [!question] Fill the missing steps
>
> 1. Price charged = $72 *(done)*
> 2. All costs listed above are caused by orders *(done)*
> 3. Net revenue on 100 orders = ______
> 4. Net item cost = ______ ; all costs = ______ ; contribution per order = ______
> 5. What is the smallest **return fee**, deducted from each refund, that breaks even?

> [!check]- Answer & Why  
> **3.** $7{,}200 - 25 \times 72 = \$5{,}400$. Refunds remove revenue you had already counted.
>
> **4.** Resold pairs = 25 × 60% = 15, so net item cost = (100 − 15) × $40 = **$3,400**.  
> All costs = 3,400 + 400 + 200 + 1,000 + 216 + 250 + 100 = **$5,566**.  
> Contribution = (5,400 − 5,566) / 100 = **−$1.66**.
>
> **5.** A fee is collected on 25% of orders, so $0.25 \times fee = 1.66$, giving **fee = $6.64**. Dividing by the return rate matters because a $1.66 fee would only be collected from one order in four. This assumes the return rate and order count stay the same.

---

### Boundary Conditions & Failure Modes

**One average can hide a loser.** A 30% company-wide return rate might be 10% on one product and 55% on another. Rebuild each separately when the data allows.

**The order is the unit, not the item.** Two backpacks in one parcel share a box and possibly a courier charge. Do not charge $9 twice unless the courier does.

**Returns are not always the same.** An exchange sends a second parcel without a full refund. A used item may resell at a lower price, which calls for a write-down instead of full recovery.

**Positive contribution is not profit.** It still has to cover shared overhead, which can step up if order volume outgrows the warehouse.

**Cash can look better than the order.** Follow one average Trailhead sale across the statements:

| Moment | Income statement | Balance sheet | Cash flow |
| --- | --- | --- | --- |
| Sale delivered | Revenue $31.50 (net of expected refunds) | $13.50 owed back to customers | Processor pays in $43.35 |
| Refunds paid later | No second revenue reduction if the estimate was right | Amount owed is cleared | Average $13.50 goes out |

While sales grow, cash from new orders can cover refunds on older, smaller batches. A healthy-looking bank balance does not show that orders make money.

**Red flag to check:** the expected-return estimate falls as a share of sales while actual returns do not. Too low an estimate makes current revenue and profit too high. Using an accepted accounting standard does not guarantee the estimate inside it is right.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: the earbud shop  
> List price $50, discount 20\%. Item $20, pick $2.50, packing $0.50, courier $7. Card fee 2.5\% of the charge plus $0.50, not returned on refunds. 20% of orders are returned. Each return costs a $6 label and $1.50 to inspect and dispose of. No returned earbuds can be resold.
>
> (a) Find the fully loaded contribution per order.  
> (b) A manager proposes refunding customers **without asking for the earbuds back**. Does this work, and what must stay true?

> [!check]- Answer & Why  
> **(a)** Charged $40. Net revenue = 0.8 × 40 = $32. Costs = 20 + 2.50 + 0.50 + 7 + 1.50 (card) + 0.2 × 7.50 = $33. **Contribution = −$1.00.** The full item cost stays in because nothing is resold.
>
> **(b)** Dropping the label and disposal saves $1.50 per average order, giving **+$0.50**. The returned item had no resale value, so paying to get it back recovered nothing.
>
> The condition is that the return rate must not rise much. Without return handling, $C = 40(1-r) - 31.5$, which is zero at $r = 21.25\%$. Refunds with nothing to send back invite more claims, so this margin is very thin.

> [!question] Transfer: laundry pickup  
> A laundry service lists a load at $20 and every customer uses a 10\% code. Washing supplies and labor cost $8. The rider's round trip costs $7. The e-wallet fee is 2\% of the charge. 20\% of loads need a free re-wash, which costs another $8 of washing and $7 of riding.
>
> The founder says: "Pickup is marketing, so we make $10 on every $18. Orders are doubling."
>
> Find the true contribution and the highest re-wash rate that still breaks even.

> [!check]- Answer & Why  
> Price charged = $18. Contribution = 18 − 8 − 7 − 0.36 − (0.2 × 15) = **−$0.36**.
>
> Break-even: $18 - 8 - 7 - 0.36 = 2.64 = 15r$, so $r = 17.6\%$.
>
> The rider is caused by each order, so calling pickup "marketing" changes nothing. A re-wash works like a return: it adds cost without adding revenue. With a negative contribution, doubling orders doubles the total contribution loss.

---

### Retention Anchors

**Decision triggers**

- "Free shipping" or "free returns": find who pays, and put that cost in the order.
- A healthy gross margin with an operating loss: check the expense lines for order-caused costs.
- A promo code: start from the price charged.
- A return rate: average refunds, handling and lost stock across **all** orders.

**Invariants**

- The cause of a cost decides where it belongs in your rebuild. Its label does not.
- Negative contribution per order cannot be fixed by volume at the same price and costs.
- Cash received at the sale is not all yours if some will be refunded.

**Error traps**

- Treating list price as revenue.
- Deducting refunds but forgetting the card fee, label and inspection.
- Deducting the full item cost on returns that can be resold, or recovering it on ones that cannot.
- Testing a fix without recomputing the lines that move with it, such as the card fee.
