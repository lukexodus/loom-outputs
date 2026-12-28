## Write an Ordering Rule That Doesn't Panic

### Advance Organizer

**Goal.** You will set a stock target from first principles, write a one-line ordering rule, and test it against a sudden rise in demand.

**What you need.**

- From *How a Ripple Becomes a Wave*: small changes in customer demand can grow into large swings in orders, especially when buyers ignore goods already on the way.
- From rearranging equations: if $a = b - c$, you can solve for whichever of the three is unknown.

**When this procedure applies.** You refill a stock again and again, new supply arrives after a delay, and customers you can't serve today will wait (a backorder).

This is the *Write the Rule, Run the Table* method applied to a shop shelf. It also revisits *The Slow Shower*, where turning the knob again before the hot water arrives leads to scalding.

> [!question] Entry Prediction  
> A shop sells 100 cartons of oat milk a week. Its supplier takes 2 full weeks to deliver. Each Friday the owner orders **150 minus the cartons on the shelf**. With steady demand, this produces a calm order of 100 every week.
>
> Demand then rises to 120 a week and stays there. What happens to the orders?
>
> - **A.** They rise to 120 and stay there.
> - **B.** They jump once, then settle at 120.
> - **C.** They swing up and down, more widely each time.

> [!check]- Answer & Why  
> **C.** The rule looks only at the shelf. While an order is still on the truck, the shelf stays low, so the owner orders the same missing cartons again. Later, all those orders land together, the shelf floods, and orders collapse. The table below shows it week by week.

### Conceptual Why + Worked Example

#### First, watch the panic rule run

Each week follows the same sequence: the delivery arrives Monday, customers buy during the week, and you order on Friday. An order placed Friday of week 1 is absent for all of weeks 2 and 3, and arrives Monday of week 4.

A negative shelf number means cartons **owed** to waiting customers.

| Week | Arrives | Demand | Shelf on Friday | Already on order (ignored) | New order = 150 − shelf |
| --- | --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 50 | 200 | 100 |
| 2 | 100 | 120 | 30 | 200 | 120 |
| 3 | 100 | 120 | 10 | 220 | 140 |
| 4 | 100 | 120 | −10 | 260 | 160 |
| 5 | 120 | 120 | −10 | 300 | 160 |
| 6 | 140 | 120 | 10 | 320 | 140 |
| 7 | 160 | 120 | 50 | 300 | 100 |
| 8 | 160 | 120 | 90 | 240 | 60 |
| 9 | 140 | 120 | 110 | 160 | 40 |
| 10 | 100 | 120 | 90 | 100 | 60 |
| 11 | 60 | 120 | 30 | 100 | 120 |
| 12 | 40 | 120 | −50 | 180 | 200 |
| 13 | 60 | 120 | −110 | 320 | 260 |
| 14 | 120 | 120 | −110 | **460** | **260** |

Demand moved once, by 20. Orders now range from 40 to 260, and the swing is still growing. In week 14, the owner has 460 cartons coming and orders 260 more.

It is tempting to conclude that "the buyer panicked." But every order here was calculated correctly. A perfectly calm person following this rule gets the same table. **The cause is the rule, so the fix is the rule.**

#### Step 1: Count everything you already have coming

**Inventory position** is your stock after counting all commitments:

$$
\text{Inventory position} = \text{shelf stock} + \text{on order} - \text{backorders}
$$

"Goods on order don't count yet" is half true. They can't be sold today, but they **do** count when deciding what to order, because they will arrive before anything you order now.

```mermaid
flowchart LR
    T["Target"] --> G{"Target minus position"}
    IP["Inventory position"] --> G
    G --> O["New order"]
    O --> P["Goods on order"]
    P -- "arrive after lead time" --> H["Shelf stock and backorders"]
    D["Customer demand"] --> H
    H --> IP
    P == "counted immediately" ==> IP
```

The thick link is the repair. A new order raises your position the moment you place it, so next Friday you don't order the same gap again. It is like a shower that shows you the hot water already in the pipe.

#### Step 2: Work out how long one order must protect you

The **order interval** is the time between your ordering chances (here, 1 week). Order A must carry you until the *next* order, B, can arrive.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 225" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Why the target covers lead time plus order interval (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="20" y="90" width="120" height="40" /><rect x="140" y="90" width="120" height="40" /><rect x="260" y="90" width="120" height="40" /><rect x="380" y="90" width="120" height="40" /><rect x="500" y="90" width="120" height="40" />  
<path d="M140 90 Q260 20 380 90" />  
<path d="M260 130 Q380 180 500 130" stroke-dasharray="5 4" />  
<path d="M140 185 L140 195 L500 195 L500 185" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<polygon points="380,90 369,89 374,81" />  
<polygon points="500,130 493,138 489,129" />  
<text x="80" y="115">Week 1</text><text x="200" y="115">Week 2</text><text x="320" y="115">Week 3</text><text x="440" y="115">Week 4</text><text x="560" y="115">Week 5</text>  
<text x="260" y="44">Order A: placed week 1, arrives week 4</text>  
<text x="380" y="173">Order B: arrives week 5</text>  
<text x="320" y="214">A must protect 3 weeks: lead time 2 + order interval 1</text>  
</g>  
</svg>

#### Step 3: Set the target

The **order-up-to target** $S$ is the inventory position you restore each time you order. It is the expected demand over the protection time, plus a cushion called **safety stock** ($SS$):

$$
S = d\,(L + R) + SS
$$

Here $d$ is expected weekly demand, $L$ is lead time and $R$ is the order interval.

The cushion covers demand running above average. Suppose past records show that busy 3-week stretches reach about 350 cartons, against an average of 300. A cushion of 50 covers that.

$$
S = 100 \times (2 + 1) + 50 = 350
$$

#### Step 4: Write the rule

$$
\text{Order} = \max(0,\; S - \text{inventory position})
$$

The "max with 0" means you never place a negative order.

#### Step 5: Stress-test with a demand step

First, keep $S = 350$ after demand rises to 120. The rule calmly orders 120 a week, but the shelf's low point settles at

$$
S - d\,(L+R) = 350 - 120 \times 3 = -10
$$

You would be 10 cartons short **permanently**. A calm rule still needs an up-to-date target.

So recompute: $S = 120 \times 3 + 50 = 410$. We assume, generously, that the owner recognizes the new demand level by the first Friday after it rises.

| Week | Arrives | Demand | Shelf on Friday | On order before ordering | Position | Order |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 50 | 200 | 250 | 350 − 250 = 100 |
| 2 | 100 | 120 | 30 | 200 | 230 | 410 − 230 = **180** |
| 3 | 100 | 120 | 10 | 280 | 290 | 120 |
| 4 | 100 | 120 | −10 | 300 | 290 | 120 |
| 5 | 180 | 120 | 50 | 240 | 290 | 120 |
| 6 | 120 | 120 | 50 | 240 | 290 | 120 |

- **One bump, no echo.** The order of 180 is 120 to replace sales plus 60 to raise the target (3 weeks × 20 extra).
- **The week 4 shortage was already locked in.** Nothing ordered after week 1 could arrive before week 5. Only a cushion of at least 60, set in advance, would have prevented it.

#### Step 6 (optional): Correct only part of the gap

**Partial correction** splits the order into routine replacement plus a fraction $f$ of the extra gap, with $f$ between 0 and 1:

$$
\text{Order} = \max\big(0,\; dR + f\,(S - \text{position} - dR)\big)
$$

With $f = 1$, this is the full rule from Step 4. With $f = 0.5$ and $S = 410$, week 2 gives $120 + 0.5 \times (410 - 230 - 120) = 150$. Continuing (halves rounded up), the orders run 150, 135, 128, 124, 122, 121, 120.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Orders under three rules after a demand step (svg_diagram)</title>  
<path d="M50 30 L50 240 L615 240" fill="none" stroke="currentColor" />  
<path d="M50 150 L615 150" fill="none" stroke="currentColor" stroke-opacity="0.3" />  
<g fill="currentColor"><text x="20" y="49">260</text><text x="20" y="154">120</text><text x="32" y="244">0</text><text x="56" y="256">Week 1</text><text x="580" y="256">Week 14</text></g>  
<polyline fill="none" stroke="`#d9534f`" stroke-width="3" points="60,165 102,150 144,135 186,120 228,120 270,135 312,165 354,195 396,210 438,195 480,150 522,90 564,45 606,45" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" points="60,165 102,105 144,150 606,150" />  
<polyline fill="none" stroke="`#3b82c4`" stroke-width="2.5" points="60,165 102,128 144,139 186,144 228,147 270,149 312,149 354,150 606,150" />  
<g fill="currentColor"><text x="85" y="276">Red: panic rule</text><text x="240" y="276">Dashed: full correction</text><text x="440" y="276">Blue: half correction</text></g>  
</svg>

| Rule | Largest order | Lowest shelf | Settles? |
| --- | --- | --- | --- |
| Panic rule | 260 by week 14, still growing | −110 by week 14 | No |
| Full correction | 180 | −10 | Yes, by week 5 |
| Half correction | 150 | −10 | Yes, by about week 10 |

Half correction is gentler on the supplier but refills the shelf more slowly. In week 5 the shelf holds 20 instead of 50. It is a trade-off, not a free improvement.

### Faded Example

A bike shop sells inner tubes. Lead time is 3 weeks, it orders weekly, and the cushion is 30. Demand was 40 a week, so $S = 190$. From week 2, demand is 50.

| Week | Arrives | Demand | Shelf on Friday | On order before ordering | Position | Order |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 40 | 40 | 30 | 120 | 150 | 40 |
| 2 | 40 | 50 | **(a)** | 120 | **(b)** | **(d)** |
| 3 | 40 | 50 | **(e)** | **(f)** | **(g)** | **(h)** |

> [!question] Fill in the steps
>
> 1. Find the new target **(c)**, then fill in (a) to (h) using full correction.
> 2. What would the week 2 order be with $f = 0.5$?
> 3. Under full correction, how far does the shelf fall before the larger order lands?

> [!check]- Answer & Why  
> **(c)** $S = 50 \times (3+1) + 30 = 230$. The protection time is 4 weeks, so each extra tube of weekly demand adds 4 to the target.
>
> **(a)** $30 + 40 - 50 = 20$. **(b)** $20 + 120 = 140$. **(d)** $230 - 140 = 90$, which is 50 of replacement plus 40 of target increase.
>
> **(e)** $20 + 40 - 50 = 10$. **(f)** Two old orders of 40 plus the new 90 gives 170. **(g)** $10 + 170 = 180$. **(h)** $230 - 180 = 50$. The 90 is already counted, so it isn't ordered again.
>
> **Half correction:** $50 + 0.5 \times (230 - 140 - 50) = 70$.
>
> **Low point:** the shelf goes 10 (week 3), 0 (week 4), −10 (week 5), then returns to 30 when the 90 arrives in week 6. A cushion of 40 would have avoided the shortage.

### Boundary Conditions & Failure Modes

**Chasing one noisy week.** Suppose demand is 130 for one week, then returns to 100. If you treat 130 as the new normal, the target jumps from 350 to 440 and then falls back. Your orders go 100, **220**, **10**, 100. Base $d$ on an average over several weeks, and change it when the *level* has really moved. A slower estimate avoids false alarms but reacts later to real changes.

**"A bigger cushion will calm it down."** Raise the panic rule's shelf target from 150 to 250, starting with 100 more cartons on the shelf. **Every order in the first table stays the same.** The shelf runs 100 higher, which postpones some shortages, but the growing wave is untouched. Extra stock does not repair a faulty rule.

**The lead time changes.** If delivery slips from 2 weeks to 4, the protection time becomes 5 weeks. A target built for 3 weeks is now far too low. Also check what your supplier means by "2 weeks": count the full selling weeks that pass before the goods are on the shelf.

**The supplier can't keep up.** If the supplier can make only 130 a week and you order 180, the extra waits in its queue. Keep counting it as on order, or you will order it twice. Running the supplier flat out cannot deliver more than its capacity, and a growing queue stretches your lead time. If suppliers are rationing, padding your orders is shortage gaming.

**"On order" is wrong.** A cancelled order still sitting in your records makes you order too little. An unrecorded one makes you order too much.

**Customers don't wait.** If an unserved customer simply leaves, there is no backorder to subtract. Sales records will also understate demand, because they miss the people who left.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the coffee roaster  
> A roaster uses 30 kg of green beans a week. Lead time is 3 weeks, it orders **every 2 weeks**, and it wants a 40 kg cushion. At today's review the shelf is empty, 110 kg is on order, and 20 kg is owed to customers.
>
> 1. Find the target.
> 2. Find the order under full correction, and with $f = 0.5$.
> 3. A colleague says, "Order the target minus what's on the shelf." What would that order be, and what is wrong with it?
> 4. Usage rises to 36 kg a week. If the target is not updated, what cushion is really left?

> [!check]- Answer & Why
>
> 1. $S = 30 \times (3 + 2) + 40 = 190$ kg.
> 2. Position $= 0 + 110 - 20 = 90$. Full order $= 190 - 90 = 100$ kg. Each order normally replaces 2 weeks of use (60 kg), so half correction gives $60 + 0.5 \times (100 - 60) = 80$ kg.
> 3. The shelf net of what is owed is −20, so the colleague orders $190 - (-20) = 210$ kg. That orders the 110 kg already coming a second time.
> 4. $190 - 36 \times 5 = 10$ kg instead of 40. The updated target is $36 \times 5 + 40 = 220$ kg.

> [!question] Transfer: the support team  
> A support team needs 40 agents working. About 2 leave each month. Hiring and training take 3 months, and openings are approved monthly. Today 34 are working and 12 are already being hired or trained.
>
> The manager requests 6 more, "because we're 6 short." The director blames past overstaffing on the manager overreacting. Diagnose the problem and write a better rule. The aim is to have 40 working after each month's leavers.

> [!check]- Answer & Why  
> **Diagnosis:** this is the panic rule with people as the stock. The request ignores the 12 already on the way, across a 3-month delay. Blaming the manager's temperament stops too early: anyone using "40 minus agents working" would repeat the pattern. Change the request process so it shows everyone already being hired.
>
> **Mapping:** departures play the role of demand ($d = 2$). The required 40 sits where the cushion sits, as the level that should remain.
>
> $$
> S = 2 \times (3 + 1) + 40 = 48
> $$
>
> Position $= 34 + 12 = 46$, so request $48 - 46 = 2$, not 6.
>
> **What the rule cannot do:** the team is still short today, and ordering extra won't make the first 3 months go faster. That gap needs a separate temporary plan. Also check whether everyone in training will actually finish. If some won't, count only the number you expect to arrive.

### Retention Anchors

**Decision triggers**

- Orders swing more than demand does: check whether the rule counts goods on order.
- Demand level or lead time has changed: recompute the target.
- Orders jitter with every noisy week: average the demand estimate or use partial correction.

**Invariants**

- Position = shelf + on order − backorders.
- Target = demand over (lead time + order interval) + safety stock.
- Under steady demand and reliable delivery, the shelf's low point is target − demand over the protection time.

**Error traps**

- Ordering the whole shelf gap while goods are already coming.
- Treating inventory position as stock you can sell today.
- Applying the fraction $f$ to the whole order, including routine replacement, which leaves you permanently below target.
- Using lead time alone and forgetting the order interval.
- Expecting a new order to prevent a shortage that falls before it can arrive.
