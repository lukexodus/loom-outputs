## Walmart and Kmart Revisited: Density Versus Sheer Size

### Advance Organizer

**Where you are.** You already have a test for a moat: there must be a benefit to the firm and a barrier that stops rivals from taking it away. This unit examines one source of the benefit, which is lower cost that comes from *how volume is arranged*.

**Two refreshers.**

- Some costs grow with each sale (variable costs), while others stay put over the relevant period (fixed costs).
- A firm can widen its slice of value by lowering its cost or by raising what customers are willing to pay. This unit follows the cost route.

**The problem it solves.** A pitch says, "We're the biggest, so we're the cheapest." You will learn how to check that claim.

> [!question] Entry Prediction  
> In 1987, Kmart sold much more than Walmart. Which chain do you think spent less of each sales dollar running its business? Name one physical reason that could explain your answer.

> [!check]- Answer & Why  
> Walmart ran leaner, even though it was smaller. In 1987 Kmart had 2,223 stores and $25.63 billion in sales, against Walmart's 1,198 stores and $15.96 billion.  
> [scribd](https://www.scribd.com/doc/80923629/ch01)  
> One physical reason is **distance**. Walmart packed its stores close to shared warehouses. If you guessed "Kmart, because it was bigger," keep that guess in mind. It is the idea this unit takes apart.

### Concrete-to-Abstract Model

#### The case: two ways to place stores

A **distribution center** is a warehouse that restocks a group of stores. Walmart's plan was to keep each store within a day's drive of one, with each center eventually serving 150 to 200 stores. It reached toward the edge of that circle and then filled in the area back toward the center. [tuck.dartmouth.edu](https://mba.tuck.dartmouth.edu/pages/faculty/chris.trimble/osi/downloads/20013_WalmartCase.pdf)

The schematic below compares a **dense chain** with a **scattered chain** that has the **same store count**. Compare the **short truck loops** with the **long, thin routes**, and count how many **warehouses** each side must pay for.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Two schematic maps with twelve stores each. On the left, stores cluster around one warehouse with short truck loops. On the right, stores are spread in four distant groups, each with its own warehouse and long routes.](Attachments/ch04_it01_v1.jpg)
*Same number of stores, different geography: the clustered chain shares one warehouse and drives less. Schematic only, not a map of Walmart or Kmart.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

#### Average cost per unit

**Average cost per unit** is total cost divided by the number of units sold. With fixed cost $F$, variable cost per unit $v$, and volume $Q$:

$$
\text{Average cost} = \frac{F + vQ}{Q} = \frac{F}{Q} + v
$$

The first piece, $F/Q$, is each unit's share of the fixed cost. It shrinks as more units share the bill. The second piece, $v$, is paid again on every unit.

#### Economies of scale

A business has **economies of scale** when its average cost per unit falls as volume rises. Here is an invented region with a fixed cost of $1.2 million a year and a variable cost of $6.03 per item.

| Items sold per year | Fixed cost per item | Average cost per item |
| --- | --- | --- |
| 1 million | $1.20 | $7.23 |
| 2 million | $0.60 | $6.63 |
| 4 million | $0.30 | $6.33 |
| 8 million | $0.15 | $6.18 |

Notice two limits. Each doubling saves half as much as the one before, and average cost never drops below $6.03. Where nearly all cost is variable, extra volume buys very little.

#### Which volume counts?

The $Q$ in the formula is **not automatically the whole company's sales**. It is the volume that actually *shares* that particular fixed cost.

| Cost | Who shares it | Volume that matters |
| --- | --- | --- |
| Warehouse | Stores it restocks | Regional |
| Local newspaper or TV ads | Stores the audience can reach | Local |
| Area manager's travel and salary | Stores the manager visits | Regional |
| Head-office software, national ads | Every store | National |

A **local density advantage** is a cost advantage from having more volume packed into the same area. It works in two ways: more sales share each local fixed cost, and trucks and managers travel less per item.

```mermaid
flowchart TD
    A["Stores clustered in one area"] --> B["More items share each local fixed cost"]
    A --> C["Shorter trips per delivery"]
    B --> D["Lower fixed cost per item"]
    C --> E["Lower delivery cost per item"]
    D --> F["Lower average cost"]
    E --> F
    F --> G["Keep it as profit margin"]
    F --> H["Pass it to customers as lower prices"]
```

**The invariant (the rule that carries to any industry):** measure volume at the level where the cost is shared.

### Worked → Faded Practice + Misconception Repair

#### Worked example: same size, different shape

All numbers here are invented to isolate the mechanism.

- Each chain has 40 stores, and each store sells 100,000 items a year.
- Each region costs $1.2 million a year in warehouse, ads and management.
- Buying an item and handling it in the store costs $6.00 for both chains.
- Both charge $7.50 per item.

The **Dense chain** has all 40 stores in one region, and delivery costs $0.03 per item. The **Scattered chain** has 10 stores in each of four regions, and longer drives make delivery cost $0.12 per item.

| Step | Dense | Scattered | Why this step |
| --- | --- | --- | --- |
| 1. Volume | 4 million | 4 million | Confirms the chains are equally large |
| 2. Total regional fixed cost | $1.2M | $4.8M | Each region needs its own setup |
| 3. Fixed cost per item | $0.30 | $1.20 | Divide step 2 by step 1 |
| 4. Variable cost per item | $6.03 | $6.12 | Add delivery to the $6.00 |
| 5. Average cost | **$6.33** | **$7.32** | Add steps 3 and 4 |
| 6. Profit per item | $1.17 | $0.18 | Price minus average cost |
| 7. Profit margin | 15.6% | 2.4% | Divide step 6 by price |

**Read the result.** If Dense cuts its price to $7.00, it still earns $0.67 per item, while Scattered loses $0.32 if it matches. The low-cost chain can share gains with customers and remain profitable.

#### Your turn

> [!question] Faded step 1: twice as big  
> A **Big chain** has 80 stores spread over 10 regions, with 8 stores in each. Store sales, costs and price match the example, and delivery costs $0.12 per item. Its volume is 8 million items. Find its average cost and compare it with the Dense chain.

> [!check]- Answer & Why  
> Total regional fixed cost is $10 \times \$1.2\text{M} = \$12\text{M}$. Per item, that is $\$12\text{M} / 8\text{M} = \$1.50$.
>
> Average cost is $\$1.50 + \$6.00 + \$0.12 = \$7.62$.
>
> It is twice the size of Dense but costs $1.29 more per item, and it loses $0.12 on each sale at $7.50. Its sales doubled, but the number of fixed bills grew tenfold.

> [!question] Faded step 2: where should Dense grow?  
> Dense will add 10 stores (1 million items). Option A puts them inside its current region. Option B puts them in a new region with its own $1.2 million cost and $0.12 delivery. Predict the direction of average cost under each, then calculate.

> [!check]- Answer & Why  
> **Option A:** $\$1.2\text{M} / 5\text{M} + \$6.03 = \$6.27$. Average cost **falls** from $6.33.
>
> **Option B:** fixed cost per item is $\$2.4\text{M} / 5\text{M} = \$0.48$. Average delivery is $(4 \times \$0.03 + 1 \times \$0.12)/5 = \$0.048$. Average cost is about **$6.53**, so it **rises**.
>
> Growth helped in one place and hurt in the other. In real life, nearby stores also take some sales from each other (cannibalization), and each store has its own costs. This simple model leaves that out, so Option A's gain is overstated.

#### Repairing the misconceptions

**"Bigger companies always have lower costs."** The Big chain disproves this as a universal rule. Size lowers average cost only when the added volume shares a fixed cost or cuts a per-item cost.

**"National size matters more than local share."** It depends on the cost. National size helps with head-office software. It does little to fill a half-empty truck in a region where you have few stores. There, your share of *local* sales is the better clue.

**"Operating well is the strategy."** Faster conveyor belts and better truck software are operational effectiveness, which rivals can often buy or copy. Clustering is also a strategic choice with a trade-off: you may pass over a better site far away for a weaker one close by. [sticerd.lse.ac.uk](https://sticerd.lse.ac.uk/seminarpapers/ei07112005.pdf)

**"An early size lead protects you" or "a big store network is a moat."** Kmart's lead in sales did not keep Walmart out. Counting stores tells you little until you know where they are and which costs they share.

#### What the real record does and does not show

- Around the time Walmart was overtaking the older giants, *Time* reported that overhead (general running costs) took 16% of Walmart's sales and 23% of Kmart's. [Time](https://content.time.com/time/subscriber/article/0,33009,972405-2,00.html)
- Walmart moved about 85% of its merchandise through its own distribution system, while competitors averaged under 50%. [tuck.dartmouth.edu](https://mba.tuck.dartmouth.edu/pages/faculty/chris.trimble/osi/downloads/20013_WalmartCase.pdf)
- In 2000, selling and administration costs were 16.5% of sales at Walmart and 19.0% at Kmart. By then, however, Walmart's sales were about five times Kmart's, so that year alone cannot separate size from density. [tuck.dartmouth.edu](https://mba.tuck.dartmouth.edu/pages/faculty/chris.trimble/osi/downloads/20013_WalmartCase.pdf)
- The economist Thomas Holmes studied where Walmart chose to open stores and estimated that the benefits of density were substantial. This is an inference from location choices, because he did not have Walmart's confidential cost data. [nber](https://www.nber.org/papers/w13783)[sticerd.lse.ac.uk](https://sticerd.lse.ac.uk/seminarpapers/ei07112005.pdf)

[Inference] Density is a well-supported part of the explanation, but not all of it. Technology, management routines and town choice also differed. Walmart started in small rural towns, while Kmart focused on towns of more than 50,000 people. This pair also does not show that density explains the Airbnb and Homejoy or Tempur Sealy and Casper contrasts. Each needs its own check of which costs are shared. [tuck.dartmouth.edu](https://mba.tuck.dartmouth.edu/pages/faculty/chris.trimble/osi/downloads/20013_WalmartCase.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a friend how one retailer can be larger than another and still have a higher cost per item.

> [!check]- Answer & Why  
> A strong answer says that fixed costs are shared only by the sales that actually use them. A larger chain spread thinly pays for many warehouses, ad areas or management teams, each with little volume behind it, and may also drive farther. Its $F/Q$ and delivery cost can therefore be higher.
>
> An answer that only says "it is less efficient" is incomplete, because it does not name the shared cost.

> [!question] 2. Judge a new pitch  
> A home laundry pickup company says: "We have three times our rival's orders, so we will always be cheaper."
>
|  | National company | Local rival |
| --- | --- | --- |
| Cities | 30 | 4 |
| Total orders per year | 300,000 | 100,000 |
| Washing facility cost per city | $150,000 | $150,000 |
| Variable cost per order | $12 | $11 |
| App and head-office cost | $600,000 | $600,000 |
>
> (a) Who has the lower average cost? (b) At what app and head-office cost, the same for both, would they tie? (c) What could the loser do?

> [!check]- Answer & Why  
> **(a)** Orders per city are 10,000 for National and 25,000 for Local.
>
> - National: $\$12 + \$15 + \$2 = \$29$
> - Local: $\$11 + \$6 + \$6 = \$23$
>
> The **Local rival** is cheaper. National wins on the nationally shared app ($2 against $6), but loses by more on the city facilities and driving.
>
> **(b)** Let $A$ be the app and head-office cost:
>
> $$
> 27 + \frac{A}{300{,}000} = 17 + \frac{A}{100{,}000}
> $$
>
> Solving gives $A = \$1.5$ million. Above that, National becomes cheaper. The pitch can be right when nationally shared costs are large enough.
>
> **(c)** National could close thin cities and add orders in its strongest ones. It must check the cost of doing so: fewer total orders would then share the app. It could also compete through something customers would pay more for, such as faster return.
>
> **Moat verdict:** Local has a cost *benefit* today. That is not yet a proven *barrier*. You would still need to ask whether National, or a newcomer, could build the same order density in Local's cities.

### Retention Anchors

**Core primitives**

- **Average cost per unit:** $F/Q + v$.
- **Economies of scale:** average cost falls as volume rises.
- **Local density advantage:** lower cost from more volume packed into the same area.

**Causal edges**

- More volume sharing one fixed cost → lower fixed cost per unit.
- Tighter clustering → shorter trips → lower delivery cost per unit.
- Lower average cost → room to earn more or charge less.

**Boundary conditions**

- Count only the volume that shares the cost. It may be local or national.
- Small fixed costs relative to volume mean small gains from growth.
- Spreading into a thin new region can raise average cost.
- A cost benefit becomes a moat only if rivals face a barrier to matching it.

**One question to carry forward:** *Which costs are shared, and by whose sales?* Next comes the barrier side: can a newcomer ever get big enough?
