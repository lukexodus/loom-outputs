## Shorten the Loop

### Advance Organizer

**Where you are:** Chapter 4, Inventory Whiplash. You have seen how a small change in shopper demand can become a huge swing in orders further up a supply chain (the **bullwhip effect**).

**Refresher:** A buffer can absorb a swing, but it costs money to carry and can hide the problem that caused the swing.

**Problem to solve:** Several fixes are on the table. Which one goes first, and how can you test that choice before spending money?

This unit adds three fixes:

| Fix | Plain meaning |
| --- | --- |
| **Shared end-demand information** | Every stage sees what shoppers bought, as well as the orders from its own customer. |
| **Lead-time reduction** | Fewer weeks pass between placing an order and receiving it. |
| **Smaller, more frequent orders** | For example, 100 cases every week instead of 400 every four weeks. |

> [!question] Entry Prediction  
> A chain runs Store → Distributor → Bottler (the factory). Weekly shopper demand rises from 100 to 110 cases and stays there. You can afford **one** fix:
>
> - **A:** All three stages see shopper sales. Lead time stays at 3 weeks.
> - **B:** Lead time falls from 3 weeks to 1. Each stage still sees only its own customer's orders.
>
> Which gives the Bottler the smaller order spike? Write your choice and the cause before reading on.

> [!check]- Answer & Why  
> **A.** The Bottler sits two order hand-offs away from the shoppers. Under B, the distortion is smaller at each stage but is still passed on and enlarged again. Under A, the Bottler plans from the real 10-case change. You will test both on the ledger below.
>
> This answer is for the **Bottler**. The Store already sees shopper sales, so A does nothing for the Store's own order.

### Concrete-to-Abstract Model

#### The case and its ordering rule

Each week, each stage does this:

1. It reads the incoming order and assumes that amount is the new weekly demand.
2. It sets an **order-up-to target**: weekly demand × $K$.
3. It orders enough to raise its **inventory position** (stock on hand + stock on order − backorders) to the target.
4. It never orders less than zero.

Here $K$ is the number of weeks the target must cover:

$$
K = \text{lead time} + \text{weeks between orders}
$$

With a 3-week lead time and weekly ordering, $K=4$. Before demand changes, every stage orders 100 and has an inventory position of $100 \times 4 = 400$.

To keep the arithmetic visible, assume suppliers always ship in full, orders travel up the chain within the same week, and safety stock is zero. A fixed safety stock would not change these orders. The "last order is the new demand" rule is deliberately jumpy.

#### Baseline ledger: week 1

| Stage | Incoming order | Position after filling it | New target | Order placed |
| --- | --- | --- | --- | --- |
| Store | 110 | 400 − 110 = 290 | 110 × 4 = 440 | **150** |
| Distributor | 150 | 400 − 150 = 250 | 150 × 4 = 600 | **350** |
| Bottler | 350 | 400 − 350 = 50 | 350 × 4 = 1,400 | **1,350** |

Shoppers added 10 cases a week. The Bottler's order jumped by 1,250.

The collapse follows. The Distributor now sees the Store order only 110, finds itself overstocked, and orders **0** in week 2. The Bottler orders nothing in weeks 2 through 11 while it works off its excess.

No buyer "panicked". Each followed the rule exactly. If your explanation stops at "someone over-ordered", ask what signal and rule made that order look correct.

#### Where the fixes act

```mermaid
flowchart LR
    C[Shoppers] -->|"sales: 110"| S[Store]
    S -->|"order: 150"| D[Distributor]
    D -->|"order: 350"| B[Bottler]
    B -.->|"delivery after lead time"| D
    D -.->|"delivery after lead time"| S
    C ==>|"shared sales"| D
    C ==>|"shared sales"| B
```

Solid arrows are orders, dotted arrows are deliveries, and thick arrows are the proposed information sharing.

- **Shared information** changes what signal each stage's correction loop reads.
- **Shorter lead time** reduces the delay and the number of weeks the target must cover.
- **Weekly instead of monthly ordering** reduces the wait between orders and breaks up large lumps.

In the Slow Shower, delay invited overshoot because water already in the pipe was easy to ignore. These buyers **do count** stock on order. Delay still hurts because a longer pipeline must be enlarged when planned demand rises.

#### The invariant

For an order that is not cut off at zero, under this rule with a fixed $K$:

$$
\text{order} = \text{incoming order} + K \times \text{change in planned weekly demand}
$$

To rank a fix, ask which term or delay it changes. Then run the same ledger again with the same demand.

### Worked → Faded Practice + Misconception Repair

#### Worked example: share shopper demand

**Step 1: locate the distortion.** The Distributor treats the Store's one-time 150-case order as lasting demand.

**Step 2: change only the planning signal.** Every stage now plans for shopper demand of 110. Each must still fill the order it actually receives. Lead time remains 3 weeks.

**Step 3: rerun week 1.**

| Stage | Incoming order | Position after filling it | Target | Order placed |
| --- | --- | --- | --- | --- |
| Store | 110 | 290 | 440 | **150** |
| Distributor | 150 | 250 | 440 | **190** |
| Bottler | 190 | 210 | 440 | **230** |

**Step 4: explain the change.** Upstream stages no longer mistake pipeline refilling for extra shopper demand. In week 2, all three order 110.

The Bottler's peak falls from 1,350 to 230. It does not fall to 110, because each stage still has to enlarge a 3-week pipeline.

#### Faded practice: shorten the lead time

> [!question] Run the second fix  
> Remove information sharing. Cut lead time to **1 week** and keep weekly ordering. Start from a steady demand of 100.
>
> 1. Find $K$ and the starting inventory position.
> 2. Find all three week-1 orders.
> 3. Find the Distributor's week-2 order.
> 4. Rank these by the Bottler's week-1 peak: baseline, shared information, shorter lead time.

> [!check]- Answer & Why  
> $K=1+1=2$, so each stage starts at $100 \times 2=200$.
>
| Stage | Incoming order | Position after filling it | Target | Order placed |
| --- | --- | --- | --- | --- |
| Store | 110 | 90 | 220 | **130** |
| Distributor | 130 | 70 | 260 | **190** |
| Bottler | 190 | 10 | 380 | **370** |
>
> In week 2, the Distributor receives 110. Its position after filling that order is $260-110=150$, its target is 220, and it orders **70**.
>
| Rank at the Bottler | Fix | Peak order | What changed |
| --- | --- | --- | --- |
| 1 | Shared information | 230 | Planning signal |
| 2 | Shorter lead time | 370 | Delay and pipeline size |
| 3 | Baseline | 1,350 | Nothing |
>
> Shorter lead time helps every stage, including the Store. Shared information helps the Bottler more in this case. Using both gives orders of 130, 150 and 170.

A real lead-time cut must remove actual delay. For example, if orders wait in an approval queue, Little's Law says that reducing that backlog at the same throughput reduces their flow time.

#### Misconception 1: "A better forecast alone removes the bullwhip"

Give only the Bottler a perfect figure for shopper demand. It still receives the Distributor's order of 350:

$$
\text{Bottler order} = 440 - (400 - 350) = 390
$$

Give everyone the perfect figure and the peak is 230. Both are improvements, but neither equals the true demand of 110. Lead time and the ordering rule remain.

#### Misconception 2: "Bigger, less frequent orders calm the chain"

Now hold shopper demand perfectly steady at 100 cases per week. These are the orders the Distributor receives from one Store:

| Store orders | Week 1 | Week 2 | Week 3 | Week 4 | Range |
| --- | --- | --- | --- | --- | --- |
| Every 4 weeks | 400 | 0 | 0 | 0 | 400 |
| Every 2 weeks | 200 | 0 | 200 | 0 | 200 |
| Every week | 100 | 100 | 100 | 100 | 0 |

All three schedules average 100 per week. **Order batching** alone creates the swing, even with no forecast error. A longer wait between orders also raises $K$, which increases the reaction to a demand change.

Smaller orders can mean more truck trips and more fixed delivery charges. Combining several products on one truck is one way to order often without sending many nearly empty trucks.

### Exit Check (Production & Transfer)

> [!question] Diagnose the glove chain  
> Clinics order gloves from a district store, which orders from a central supplier. Patient demand is steady, but all clinics order monthly in the same week. The central supplier sees large bursts and quiet gaps.
>
> Total lead time is 6 weeks. This includes a 4-week approval queue: 80 forms are waiting, and 20 are approved each week.
>
> The proposals are:
>
> 1. Buy forecasting software for the central supplier.
> 2. Double central stock.
> 3. Have clinics order weekly.
> 4. Share clinic usage data up the chain.
> 5. Reduce the approval backlog.
>
> **A.** What would you do first, second and third? Name the signal, delay or loop each changes.
>
> **B.** If the backlog falls to 20 forms and approvals stay at 20 per week, what is the new total lead time?
>
> **C.** Separately, a chain using the jumpy rule has $K=4$, weekly ordering and private information. Clinic demand rises permanently from 100 to 120. Find the clinic and district week-1 orders. What would the district order with shared demand?
>
> **D.** How would you test your ranking?

> [!check]- Answer & Why  
> **A. A defensible ranking:**
>
> 1. **Weekly ordering (3).** It acts directly on the observed cause: orders bunched by the monthly schedule.
> 2. **Shared usage (4).** It lets upstream stages see that patient demand is steady and avoid treating bursts as demand changes. It does not by itself stop the lumpy orders from arriving.
> 3. **Reduce the backlog (5).** It shortens the delay and pipeline, which will limit amplification when demand changes. It does not remove the monthly schedule.
>
> Forecasting software alone may help interpret the bursts, but a forecast built only from distorted orders is still reading the wrong signal. More stock can absorb bursts without changing their cause. It also costs money, risks expiry, and may create another spike while being built up.
>
> **B.** The approval time was $80/20=4$ weeks. It becomes $20/20=1$ week, so total lead time falls from 6 to **3 weeks**. Clearing the backlog needs temporary spare approval capacity; afterward, approvals must keep up with arrivals.
>
> **C.** The clinic orders $120+4(20)=$ **200**. The district sees a jump of 100 and orders $200+4(100)=$ **600**. With shared demand, it orders $200+4(20)=$ **280**.
>
> **D.** Use the same patient demand and starting stocks for each option. Change one fix at a time, run several weeks, and compare peak order, order range, shortages, stock carried and delivery cost. Then test combinations. A smaller first spike is not enough if the option creates shortages later.

### Retention Anchors

**Core primitives**

- **Signal:** what demand does each stage think it sees?
- **Delay:** how long are the lead time and the wait between orders?
- **Lump:** does the ordering schedule turn steady use into bursts?

**Causal edges**

- Private order signals → pipeline refills mistaken for demand → amplification up the chain.
- Longer lead time → more weeks to cover → larger reaction to a change in planned demand.
- Larger, synchronized orders → bursts and gaps, even when shopper demand is steady.

**Boundary conditions**

- The ranking belongs to a particular chain, stage and outcome. Re-run it when those change.
- Forecasts that average several weeks react less sharply than this ledger's rule. Delay and batching can still produce amplification.
- If customers order monthly in **different** weeks, their lumps can partly or fully offset one another.
- A forecast received well in advance can help spread a stock increase over time, provided the ordering rule uses that notice.

**One question to carry forward:** Which signal, delay or loop does this fix change, and what does the ledger show?
