## One Stall, One Day: Revenue, Profit, Margin, Share

### Advance Organizer

**Where you are:** This is the first unit. The course ends with you judging whether a business can keep making money when rivals attack it. Every later judgment rests on four numbers.

**What you need:** You only need to add, subtract, multiply, divide and take percentages. A percentage is a part divided by its whole, times 100.

**Problem solved:** A company says "sales are huge and we lead the market." You will be able to check what that does and doesn't tell you.

All stall and app examples are invented and use US dollars.

> [!question] Entry Prediction  
> You run a drink stall. Yesterday you sold 100 cups at $4. Ingredients cost $1.50 per cup, and rent plus a helper cost $170 for the day.
>
> Today you cut the price to $3.40 and sell 130 cups. The other stalls on the street take in the same total as yesterday.
>
> Commit to up or down for each: (a) money taken in, (b) money left after paying bills, (c) your slice of all the street's drink sales.

> [!check]- Answer & Why
>
> - **(a) Up:** from $400 to $442. The 30 extra cups more than made up for the lower price.
> - **(b) Down:** from $80 to $77. Money taken in rose $42, but ingredients for 30 more cups cost $45.
> - **(c) Up:** your sales grew while everyone else's stayed put.
>
> A busier stall with a bigger slice of the street can end the day with less money.

---

### Concrete-to-Abstract Model

#### The stall's day

| Step | Calculation | Result |
| --- | --- | --- |
| Money customers pay you | $4 × 100 cups | **$400** |
| Ingredients | $1.50 × 100 cups | $150 |
| Rent and helper | $80 + $90 | $170 |
| All costs | $150 + $170 | $320 |
| Money left | $400 − $320 | **$80** |
| Money left per sales dollar | $80 ÷ $400 | **20%** |
| Your slice of the street's $1,600 drink sales (yours included) | $400 ÷ $1,600 | **25%** |

The four bold results have names:

- **Revenue** is all the money from sales over a period: price times quantity.
- **Profit** is revenue minus all costs for that same period. A negative profit is a **loss**.
- **Profit margin** is profit divided by revenue. Here you keep 20 cents of each sales dollar.
- **Market share** is your sales divided by everyone's sales in a stated market.

#### How they connect

```mermaid
flowchart LR
  P["Price per cup"] --> R["Revenue: price x cups"]
  Q["Cups sold"] --> R
  Q --> C["All costs"]
  B["Rent and helper"] --> C
  R --> PR["Profit: revenue minus costs"]
  C --> PR
  PR --> M["Margin: profit / revenue"]
  R --> M
  R --> S["Share: your revenue / market revenue"]
  T["Everyone's revenue, yours included"] --> S
```

Notice that **costs never enter market share**. A share figure alone therefore cannot tell you whether anyone is making money.

#### The invariant

With $p$ for price and $q$ for quantity:

$$
R = p \times q \qquad \text{Profit} = R - \text{Costs}
$$

$$
\text{Margin} = \frac{\text{Profit}}{R} \times 100\% \qquad \text{Share} = \frac{\text{Your } R}{\text{Market } R} \times 100\%
$$

#### Move one thing at a time

Start from the $400 day. The rest of the street stays at $1,200. The new quantities are given here; how buyers react to prices is a separate question.

| Change | Revenue | Profit | Margin | Share |
| --- | --- | --- | --- | --- |
| Starting day | $400 | $80 | 20% | 25% |
| Price to $4.40, still 100 cups | $440 ↑ | $120 ↑ | 27.3% ↑ | 26.8% ↑ |
| Still $4, now 120 cups | $480 ↑ | $130 ↑ | 27.1% ↑ | 28.6% ↑ |

A 10% price rise lifted profit by **50%**. Costs did not change, so all $40 of new revenue became profit. The extra cups brought $80 of revenue but also $30 of ingredient cost.

When price and quantity move in opposite directions, don't guess. Recalculate.

#### Now three real pairs, full year 2025

Companies report profit as **net income**, and a loss as **net loss**. It is what remains after all costs, including taxes and one-off items.

**Two long-established airlines.** Delta took in $63.4 billion and kept about $5.0 billion as net income. American reported $54.6 billion of revenue and $111 million of net income. [Delta Air Lines announces December quarter and full year 2025 financial results +2](https://news.delta.com/delta-air-lines-announces-december-quarter-and-full-year-2025-financial-results)

**Two online platforms** (apps that connect buyers with sellers). Airbnb had $12.2 billion of revenue and $2.5 billion of net income. DoorDash had $13.7 billion of revenue and $935 million of net income. [phocuswire](https://www.phocuswire.com/airbnb-q4-full-year-2025-earnings)[sec](https://www.sec.gov/Archives/edgar/data/1792789/000179278926000022/doordash-arsxannualreportt.pdf)

**Two brands known for selling straight to shoppers.** FIGS, which sells medical workwear, had about $631 million of revenue and $34 million of net income. Allbirds, a shoe brand, had $152.5 million of revenue and a $77.3 million net loss. [uk.marketscreener.com](https://uk.marketscreener.com/news/figs-fourth-quarter-2025-supplement-ce7e5cd9d18bf127)[sec](https://www.sec.gov/Archives/edgar/data/1653909/000162828026022192/bird-20251231.htm)

| Pair | Stronger margin | Weaker margin |
| --- | --- | --- |
| Airlines | Delta: 7.9% | American: 0.2% |
| Platforms | Airbnb: about 21% | DoorDash: 6.8% |
| Brands | FIGS: 5.4% | Allbirds: about −51% |

DoorDash sold more than Airbnb yet kept well under half as much. American's sales were close to Delta's, but its margin nearly vanished.

These figures show **what happened**, not why, or whether it will last. The businesses in a pair also differ in important ways.

A platform's revenue is also not everything customers spend. In late 2025, DoorDash handled $29.7 billion of orders in one quarter but counted $4.0 billion as revenue. Much of the rest belongs to others, such as the restaurants. [nasdaq](https://www.nasdaq.com/press-release/doordash-releases-fourth-quarter-and-full-year-2025-financial-results-2026-02-18)

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a deeper discount

The stall charges $3 and sells 180 cups. The rest of the street sells $1,200.

1. **Revenue:** 3 × 180 = $540. *Start here because margin and share both need it.*
2. **Costs:** (1.50 × 180) + 170 = $440. *More cups use more ingredients.*
3. **Profit:** 540 − 440 = $100. *This is the money you actually keep.*
4. **Margin:** 100 ÷ 540 = 18.5%. *This shows how much of each sales dollar survives.*
5. **Share:** 540 ÷ (540 + 1,200) = 31.0%. *Your own sales belong in the market total.*

Compared with the starting day, profit **rose** from $80 to $100, while margin **fell** from 20% to 18.5%. Revenue grew by 35% but profit by only 25%. When profit is positive and grows more slowly than revenue, margin shrinks.

#### Your turn

> [!question] Faded step  
> Now the stall charges $4.40 and sells 90 cups. The rest of the street still sells $1,200.
>
> Revenue is $396 and costs are $305. Find profit, margin and share. Then say which of the four numbers rose or fell against the starting day ($400, $80, 20%, 25%).

> [!check]- Answer & Why
>
> - **Profit:** 396 − 305 = **$91**, up.
> - **Margin:** 91 ÷ 396 = **23.0%**, up.
> - **Share:** 396 ÷ 1,596 = **24.8%**, slightly down.
> - **Revenue:** **$396**, slightly down.
>
> You sold less and took in less, yet kept more. The 10 lost cups removed revenue, but they also removed ingredient cost, and the other 90 cups each sold for more.

#### Repair 1: "Large sales must mean it makes money"

Sell 1,000 cups at $1.40 and revenue is $1,400, far above the starting day. Costs are $1,500 + $170 = $1,670. You **lose $270**.

Revenue is only the first half of the subtraction. American shows this at scale. From 2024 to 2025 its revenue rose 0.8%, while net income fell from $846 million to $111 million. [sec](https://www.sec.gov/Archives/edgar/data/6201/000000620126000014/aal-20251231.htm)

#### Repair 2: "Profit and profit margin are the same"

| Day | Profit (an amount of money) | Margin (a percentage) |
| --- | --- | --- |
| $3, 180 cups | **$100** (more) | 18.5% |
| $4.40, 90 cups | $91 | **23.0%** (more) |

Profit answers "how much did we keep?" Margin answers "how much of each sales dollar did we keep?" The winner on one can lose on the other.

#### Three bigger claims to treat with suspicion

These return later in the course. For now, see what the four numbers **cannot** prove.

- **"We run things very well, so our strategy is sound."** A strategy is a plan for beating rivals and staying ahead. Wasting less can raise profit today, but if rivals can copy the method, the advantage may not last.
- **"We got here first, so we're safe."** The only stall on a street has 100% share. If an equal seller opens and the street's sales double, your share drops to 50%, even though your revenue hasn't changed.
- **"Our app gains value as people join, so a big crowd protects us."** A count of users or sales is not profit. It also doesn't show whether those users can easily switch to, or also use, a rival.

---

### Exit Check (Production & Transfer)

> [!question] 1. The pitch  
> A ride-booking app says: "We doubled revenue and doubled market share, so we are clearly winning."
>
|  | Last year | This year |
| --- | --- | --- |
| App's own takings per ride | $3.00 | $2.50 |
| Rides | 10,000 | 24,000 |
| Cost for each ride | $2.40 | $2.40 |
| All other costs | $4,000 | $4,000 |
| Revenue of the whole market | $150,000 | $150,000 |
>
> Calculate all four measures for both years. Then explain **why** the pitch misleads.

> [!check]- Answer & Why
>
|  | Last year | This year |
| --- | --- | --- |
| Revenue | $30,000 | $60,000 |
| Costs | $28,000 | $61,600 |
| Profit | $2,000 | **−$1,600** |
| Margin | 6.7% | **−2.7%** |
| Share | 20% | 40% |
>
> Both boasts are true, but neither includes the full cost. The price cut came with many more rides. Revenue rose by $30,000 while costs rose by $33,600, so profit fell by $3,600 and became a loss.
>
> The figures also don't show that riders will stay if the price goes back up.

> [!question] 2. Which company makes more?  
> Company X has $1 million of revenue and a 30\% margin. Company Y has $20 million of revenue and a 5% margin. Which has more profit, and why can't margin alone tell you?

> [!check]- Answer & Why  
> X makes 0.30 × $1 million = **$300,000**. Y makes 0.05 × $20 million = **$1 million**.
>
> Y makes more profit despite the much thinner margin, because its percentage applies to far more revenue. Margin is a rate, so you need revenue to turn it back into an amount.

---

### Retention Anchors

**Core primitives**

- Revenue = price × quantity
- Profit = revenue − all costs
- Profit margin = profit ÷ revenue
- Market share = your sales ÷ the whole market's sales

**Causal edges**

- Price and quantity set revenue. Quantity can also change costs.
- A price rise with the same quantity and costs adds directly to profit.
- Margin and profit can move in opposite directions.
- Your share depends on what rivals sell as well as what you sell.

**Boundary conditions**

- Compare revenue and costs over the **same period**.
- Say what the market is (which street, which product) and whether share counts money or units. If the street sold 625 cups in total, your 100 cups are a 16% share by cups, against 25% by money.
- A platform's revenue can be far smaller than what customers spend through it.
- One period's numbers do not show that an advantage will last.

**Next:** which costs grow as you sell more, and which don't.
