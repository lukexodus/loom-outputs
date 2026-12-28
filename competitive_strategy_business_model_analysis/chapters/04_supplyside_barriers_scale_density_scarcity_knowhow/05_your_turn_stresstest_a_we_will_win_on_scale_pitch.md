## Your Turn: Stress-Test a 'We Will Win on Scale' Pitch

### Advance Organizer

**Goal.** Given a pitch you have never seen, you will work out which costs really get cheaper per order as volume grows, how much of the market the firm needs to break even, and whether "we will win on scale" holds up.

**What you already have**

- **Can a Newcomer Ever Get Big Enough?** A scale barrier depends on how large a firm must be compared with the size of its market.
- **Process power.** Some cost advantages come from hard-to-copy know-how rather than size.
- **A customer is a stream.** Customers pay over time and also leave over time (churn), so they must be replaced.

**Two new tools**

- **Break-even market share:** the fraction of the market's total orders a firm needs so that it covers all its costs, including the return its investors require.
- **Scale-claim audit:** a five-step test of any pitch that says size will bring victory.

**When to use it.** Use it whenever someone argues "we lose money now, but once we're big, our costs will protect us."

> [!question] Entry Prediction  
> A delivery startup collects $8 per order. Each order costs it $8.50 in courier pay, packing and fees. It also pays $20,000 a month in rent and salaries.
>
> It handles 10,000 orders a month and plans to grow to 100,000. What happens to the **loss per order**, and to the **total monthly loss**?

> [!check]- Answer & Why
>
| Monthly orders | Loss per order | Total monthly loss |
| --- | --- | --- |
| 10,000 | $2.50 | $25,000 |
| 100,000 | $0.70 | $70,000 |
>
> The loss per order shrinks because the $20,000 is shared across more orders. The total loss grows because every order still loses $0.50 before rent is even counted. Spreading fixed cost can never repair an order that loses money on its own.

### Conceptual Why + Worked Example

#### Start with two pairs of companies

**Online grocery.** Webvan, a US startup, agreed in 1999 to a building program of roughly $1 billion for large automated warehouses in many cities. Orders never came close to filling its capacity, and it shut down in 2001. Tesco, an established British grocer, picked online orders from stores it already ran, so it added far less fixed cost and could grow as demand grew.

**Discount retail.** Through the 1980s Kmart sold more than Walmart. Yet Walmart had a cost edge, helped by stores clustered around its own distribution centers. This is the density lesson again: trucks and warehouses are shared by *nearby* stores, so total size can mislead.

| Question | Struggled | Did better |
| --- | --- | --- |
| What did growth add? | Webvan: big new fixed costs in each new city | Tesco: orders through existing stores |
| Where was the volume? | Kmart: larger, more spread out | Walmart: packed close to shared facilities |

The lesson is to ask **which cost** is shared, **over which orders**, and **where**.

#### Why the audit works

Average cost per order has two parts:

$$
\text{average cost} = \text{cost added by each order} + \frac{\text{fixed cost}}{\text{number of orders}}
$$

Only the second part shrinks as orders rise. A scale advantage therefore lives entirely in costs that can be shared, plus any per-order cost that demonstrably falls with volume or density.

```mermaid
flowchart TD
    A["1. Fix the unit, area and time period"] --> B["2. Sort every cost"]
    B --> C{"3. Contribution per order above zero?"}
    C -- No --> X["Reject: volume alone cannot break even"]
    C -- Yes --> D["4. Find break-even share"]
    D --> E{"5. How many firms that size fit?"}
    E -- None --> F["Not viable, even alone"]
    E -- One --> G["Possible barrier: who holds it?"]
    E -- "A few" --> H["Partial barrier: test price pressure"]
    E -- "Many" --> I["Weak or no scale barrier"]
```

#### Worked example: DashPantry

*DashPantry and its numbers are invented for practice.*

> "We deliver groceries in one city. We lose money today, but once we hold 30% of orders, our costs will be so low that nobody can touch us."

| Fact | Amount |
| --- | --- |
| All delivery orders in the city | 400,000 a month |
| DashPantry's revenue per order | $9 |
| Courier pay, per order | $5.00 |
| Packing, per order | $1.00 |
| Payments and support, per order | $0.50 |
| Warehouse rent and staff | $120,000 a month |
| City management team | $40,000 a month |
| Invested capital | $2,000,000 |
| Cost of capital (the yearly return investors require) | 12% |
| Orders per customer | 4 a month |
| Churn | 10% a month |
| Cost to acquire one customer | $20 |

**Step 1: Fix the unit, area and period.** One order, this city, one month. *Why:* a warehouse in this city gets no cheaper because of orders delivered elsewhere.

**Step 2: Sort every cost into three buckets.**

- **Shared across orders:** warehouse, city team, and the required return on capital. The return is $2,000,000 × 12\% ÷ 12 = $20,000 a month. The total is $180,000.
- **Paid again on every order:** courier, packing, payments. These total $6.50.
- **Paid again to replace lost customers:** losing 10% a month means spending 0.10 × $20 = $2 per customer per month just to stand still. Over 4 orders, that is $0.50 per order.

*Why the third bucket matters:* it rises in step with the number of customers. A firm ten times larger loses about ten times as many customers, so at the same churn and acquisition cost, this spending never thins out.

**Step 3: Find contribution per order.**

$$
\$9 - \$6.50 - \$0.50 = \$2.00
$$

*Why:* this is what each order leaves over to pay the shared costs. It is positive, so continue.

**Step 4: Find the break-even share.**

$$
\text{break-even orders} = \frac{\$180{,}000}{\$2} = 90{,}000
$$

$$
\text{break-even share} = \frac{90{,}000}{400{,}000} = 22.5\%
$$

*Why include the required return:* a firm that covers its bills but not its cost of capital is still destroying value.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Average cost per order falls steeply at low market share, meets the 9 dollar price at 22.5 percent share, then flattens toward 7 dollars" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>DashPantry average cost per order by market share (svg_diagram)</title>  
 <text x="60" y="24" fill="currentColor" font-weight="bold">Cost per order by share (svg_diagram)</text>  
 <path d="M60 40 V300 H610" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="200" x2="600" y2="200" stroke="currentColor" stroke-dasharray="7 5" />  
 <text x="600" y="192" text-anchor="end" fill="currentColor">Price $9</text>  
 <line x1="60" y1="300" x2="600" y2="300" stroke="currentColor" />  
 <polyline points="141,50 150,75 172.5,120 195,150 222,175 262.5,200 330,225 397.5,240 465,250 600,262.5" fill="none" stroke="currentColor" stroke-width="3" />  
 <circle cx="262.5" cy="200" r="6" fill="currentColor" />  
 <line x1="262.5" y1="200" x2="262.5" y2="300" stroke="currentColor" stroke-dasharray="3 4" />  
 <text x="272" y="180" fill="currentColor">Break-even: 22.5%</text>  
 <circle cx="465" cy="250" r="5" fill="currentColor" />  
 <text x="465" y="238" text-anchor="middle" fill="currentColor">45% share: $8</text>  
 <text x="52" y="54" text-anchor="end" fill="currentColor">$12</text>  
 <text x="52" y="204" text-anchor="end" fill="currentColor">$9</text>  
 <text x="52" y="304" text-anchor="end" fill="currentColor">$7</text>  
 <text x="60" y="320" text-anchor="middle" fill="currentColor">0%</text>  
 <text x="262.5" y="320" text-anchor="middle" fill="currentColor">22.5%</text>  
 <text x="465" y="320" text-anchor="middle" fill="currentColor">45%</text>  
 <text x="600" y="320" text-anchor="middle" fill="currentColor">60%</text>  
 <text x="330" y="346" text-anchor="middle" fill="currentColor">Share of city orders</text>  
</svg>

**Step 5: Rule on the claim.** If firms had equal costs and charged $9, the market would have room for 1 ÷ 0.225 ≈ 4.4, so **four** break-even firms.

At its promised 30% share (120,000 orders), DashPantry would earn 120,000 × $2 − $180,000 = $60,000 a month above its cost of capital. But a rival could reach 30% too.

**Ruling:** "profitable at 30%" is plausible on these numbers. "Nobody can touch us" is not supported. A larger firm has some cost edge, but several firms can reach a workable size.

**A revisit of the customer stream.** Each customer leaves $10 a month before replacement spending (4 × $2.50) and stays 10 months on average. That is about $100 of lifetime value against $20 to acquire. Attractive customers make a business worth entering, but they do not by themselves keep rivals out.

**Counter-moves to watch:** a rival serving only the densest district, where couriers travel less, or a grocer delivering from stores it already pays for.

### Faded Example

*BoxTable is an invented meal-kit subscription selling across one country.*

> "Meal kits are a scale game. We will be the biggest, so we will win."

| Fact | Amount |
| --- | --- |
| National market | 5,000,000 boxes a month |
| Revenue per box | $60 |
| Food and packaging, per box | $30 |
| Shipping, per box | $12 |
| Payments and support, per box | $3 |
| Shared operating costs | $3,900,000 a month |
| Invested capital; cost of capital | $30,000,000; 12% a year |
| Boxes per customer | 3 a month |
| Churn; cost to acquire a customer | 15% a month; $90 |

> [!question] Fill in the missing steps
>
> - **Step 1 (done):** one box, the whole country, one month.
> - **Step 2 (partly done):** per-box costs are $30 + $12 + $3 = $45. Replacement cost per box = ______. Required return per month = ______. Total shared cost = ______.
> - **Step 3:** contribution per box = ______.
> - **Step 4:** break-even boxes = ______. Break-even share = ______.
> - **Step 5:** number of firms that fit = ______. Ruling: ______.

> [!check]- Answer & Why
>
> - **Replacement cost:** 0.15 × $90 = $13.50 per customer per month, or **$4.50 per box** over 3 boxes.
> - **Required return:** $30,000,000 × 12\% ÷ 12 = **$300,000**. Total shared cost is **$4,200,000**.
> - **Contribution:** $60 − $45 − $4.50 = **$10.50**.
> - **Break-even:** $4,200,000 ÷ $10.50 = **400,000 boxes**, which is **8%** of the market.
> - **Room:** 1 ÷ 0.08 = 12.5, so **12 firms**.
> - **Ruling:** scale is a weak barrier here. The shared cost looks huge in dollars but is small relative to the market.
>
> **Common slip:** leaving out replacement spending gives a contribution of $15 and a break-even share of 5.6%. That makes the business look easier than it is, because churn is a continuing cost.

### Boundary Conditions & Failure Modes

**Price can move.** Break-even share is calculated at one price. If competition pushes DashPantry's price to $8, contribution falls to $1, break-even share doubles to 45%, and only two such firms fit. A larger rival may cut price for exactly this reason. Always test a lower price.

**Fixed costs can jump.** A full warehouse forces you to build a second one. The average cost curve then steps up instead of falling smoothly.

**Density is local.** Courier cost per order *can* fall when drop-offs are closer together. Count that saving only with evidence, such as completed deliveries per courier hour in dense and sparse areas.

**Market size changes.** If the market grows while shared costs stay put, the break-even share falls and room opens for more rivals.

**Break-even size differs from efficient size.** Minimum efficient scale is where average cost stops falling much. Break-even share is where average cost meets price. Report them separately.

**Rivals may have different costs.** The "how many fit" count assumes similar firms. A grocer with existing stores may need much less volume than a startup.

**Good operations are not automatically a moat.** A well-run warehouse that rivals can copy is operational effectiveness. A lasting edge needs a barrier, such as scale that the market cannot support twice.

**Losses do not turn into advantages by themselves.** Spending builds a scale advantage only if it buys something that keeps lowering your cost per order, and that rivals cannot match profitably. Money spent acquiring a customer who later leaves does not do this. A half-empty warehouse does not either.

**The audit judges only the scale claim.** A firm that fails it could still have process power, a cornered resource or a regulatory barrier. Each needs its own evidence.

The room-for-firms bands are judgment aids, not laws. [Inference] The closer the break-even share is to the whole market, the stronger the case for a barrier.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: MedRun  
> *Invented case.* MedRun delivers medicines in a small city. Its pitch: "We have 8% of orders today. We will win on scale."
>
> - City market: 30,000 orders a month
> - Revenue per order: $14
> - Per order: courier $7, packing $1, payments $0.50
> - Shared operating costs: $84,000 a month
> - Invested capital $600,000, cost of capital 12% a year
> - Each customer orders twice a month, churn is 5% a month, acquisition cost is $20
> - A pharmacy chain with similar costs already holds 65% of orders
>
> **(a)** Audit the claim. Is there a scale barrier, and whom does it protect?  
> **(b)** The market doubles to 60,000 orders and costs are unchanged. Does your ruling change?

> [!check]- Answer & Why  
> **(a)**
>
> - Replacement cost: 0.05 × $20 = $1 per customer, or $0.50 per order.
> - Contribution: $14 − $8.50 − $0.50 = **$5**.
> - Shared cost: $84,000 + $6,000 required return = **$90,000**.
> - Break-even: 18,000 orders, or **60%** of the market. Only one such firm fits.
>
> There is a real scale barrier, and it protects **the chain, not MedRun**. At 2,400 orders MedRun loses $78,000 a month after the required return. Even if it took all 35\% the chain does not serve (10,500 orders), it would still be $37,500 short. It must pull customers away from the chain.
>
> The chain earns 19,500 × $5 − $90,000 = $7,500 a month above its cost of capital. A barrier can be real while the prize behind it is small.
>
> **(b)** Break-even share falls to **30%**, so three firms fit. There is now room for MedRun to reach break-even alongside the chain, although it still has to win 18,000 orders. The chain's barrier has weakened, and MedRun gains no special protection either.

> [!question] Transfer: a direct-to-consumer mattress seller  
> *Invented case.* "We sell straight to shoppers. We're losing money, but volume will fix it."
>
> Per mattress: price $600, contract manufacturing $300, shipping $90, average cost of returns $60, advertising needed to win the sale $170. Customers rarely buy again for years. The manufacturer offers 5% off if volume doubles.
>
> What is your ruling?

> [!check]- Answer & Why  
> **Reject the claim.** Contribution is $600 − $300 − $90 − $60 − $170 = **−$20**. The discount saves 5% × $300 = $15, leaving **−$5**. There is no break-even quantity or share, because more sales never cover the shared costs.
>
> Advertising belongs in the per-sale bucket, since each new sale needs a new buyer to be won. To change the ruling, the firm needs evidence of a higher price or lower costs that first turns contribution positive and then covers its shared costs. You would then run Steps 4 and 5.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "We'll be profitable at scale" | Sort costs, then check contribution per order |
| "We're the biggest" | Ask: biggest in which area, sharing which costs? |
| "Our losses are an investment" | Ask what lasting cost advantage the money bought |
| "Nobody can catch us" | Count how many break-even firms the market fits |

**Invariants**

- Only shared costs thin out automatically as orders rise.
- Replacing churned customers is a cost of staying the same size.
- Break-even share = (shared costs + required return) ÷ contribution per order ÷ total market orders.
- Becoming profitable and being protected are separate claims.

**Error traps**

- Treating a large dollar fixed cost as a large barrier without comparing it with market size.
- Using national volume to spread a local cost.
- Assuming price stays put when rivals arrive.
- Finding a scale barrier and forgetting to ask who is already behind it.
