## The Hedge That Ran Out of Cash

### Advance Organizer

In *The Bank That Bought Safe Bonds*, a bank held bonds that would repay in full later, but depositors wanted cash **now**. The forced sale happened at today's lower market value. This unit shows the same trap in a firm that had deliberately protected itself.

Three refreshers:

- A **debt contract or delivery promise** fixes who owes what to whom, and when.
- **Equity = assets − liabilities.** It is the cushion that absorbs losses.
- **Market value** (what something fetches today) can differ from what it pays if held to the end.

The problem to solve is this: **can a firm be right about the size of its protection and still be destroyed by its timing?**

> [!question] Entry Prediction  
> A fuel firm has $4,000 in cash. It has promised to sell 10 barrels a month for 10 years (1,200 barrels) at $20 each. To protect itself against rising prices, it holds short-term contracts on 1,200 barrels that gain when the price rises and lose when it falls.
>
> The price falls from $20 to $15 over three months. The contracts lose $6,000, and the customer promise gains $6,000. What happens?
>
> - (a) Nothing much, because the two cancel.
> - (b) The firm runs out of cash.
> - (c) The firm pays easily but ends up poorer.
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **(b).** The $6,000 loss must be paid in cash within those three months. The $6,000 gain arrives a few dollars at a time over 10 years. The two amounts match, but their dates do not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the fuel firm

All numbers here are invented. The firm adds no markup and earns no interest on cash, so every dollar you see comes from the price move.

The firm's danger is a **rise** in price. If fuel costs $25, it must buy at $25 and sell at $20. So it makes a second deal that gains $1 per barrel for every $1 rise and loses $1 for every $1 fall.

A second deal chosen to gain when the first one loses is an **offsetting position**, or **hedge**. A "position" is simply a deal you are currently holding.

The hedge has a catch. These contracts are **short-dated** (they expire soon, and the firm replaces each one with a new one), and their losses are collected as prices move. A demand to pay cash now to cover losses built up on a contract is a **margin call**. If you miss it, the other side can shut the contract down.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A firm between two equal tanks. One drains rapidly through an open pipe. The other is full but sealed, releasing only a slow drip from a time-locked tap over many years.](Attachments/ch01_it03_v1.jpg)
*Cash leaves quickly today, while the matching gain can only drip out over years.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

**How the picture maps:** the open drain is the margin calls, and the sealed tank is the gain on the customer promise.

**Where it breaks:** water in a sealed tank is really there. The firm's later gain is only expected, and it can shrink if the price recovers or a customer stops buying. The drain can also run backwards: when prices rise, the contracts pay cash in.

#### Worked example: round by round

Each month, apply one row rule:

**new cash = old cash − margin call + gain on that month's delivery**

For simplicity, the contract count stays at 1,200 barrels during these three months.

| Month | Price | Margin call (1,200 × that month's fall) | Delivery gain (10 × (20 − price)) | Cash at end |
| --- | --- | --- | --- | --- |
| Start | $20 |  |  | $4,000 |
| 1 | $18 | 1,200 × 2 = $2,400 | 10 × 2 = $20 | $1,620 |
| 2 | $16 | 1,200 × 2 = $2,400 | 10 × 4 = $40 | **−$740** |
| 3 | $15 | 1,200 × 1 = $1,200 | 10 × 5 = $50 | **−$1,890** |

Why each step happens:

1. **The call is large** because the contracts re-price all 1,200 barrels at once.
2. **The gain is small** because only 10 barrels are delivered each month.
3. **Negative cash is impossible to spend.** In month 2 the firm must find $740 or fail to pay.
4. **The total gap is lopsided:** $6,000 was demanded, and only $110 came in from cheaper fuel.

#### Faded example: you finish it

> [!question] Complete month 2  
> A firm has $3,000 cash and can borrow at most $500. It promised 5 barrels a month at $30 for 10 years, and holds short-dated contracts on 600 barrels.
>
| Month | Price | Margin call | Delivery gain | Cash at end |
| --- | --- | --- | --- | --- |
| 1 | $27 | 600 × 3 = $1,800 | 5 × 3 = $15 | $1,215 |
| 2 | $23 | ? | ? | ? |
>
> Can it pay after borrowing?

> [!check]- Answer & Why  
> Margin call: 600 × 4 = $2,400, using only the **new** fall from $27 to $23. Delivery gain: 5 × 7 = $35, using the **whole** gap between $30 and $23. Cash: 1,215 − 2,400 + 35 = **−$1,150**.
>
> Borrowing $500 leaves it **$650 short**. The contract bills you for each new fall, while each delivery earns the full price gap on only a few barrels.

#### Representational: the causal shape

```mermaid
flowchart TD
    A["Fuel price falls"] --> B["Short contracts lose"]
    A --> C["Customer promise gains"]
    B --> D["Margin calls: large cash out NOW"]
    C --> E["Cheaper fuel: small cash in OVER YEARS"]
    D --> F{"Enough cash or borrowing today?"}
    E --> F
    F -- "Yes" --> G["Hedge stays; later gains can arrive"]
    F -- "No" --> H["Contracts closed; loss becomes permanent"]
    H --> I["Protection gone if price rises again"]
```

#### Abstract: the invariant rule

A **gain–loss timing mismatch** exists when a loss and its offsetting gain turn into cash on different dates.

Let $C_t$ be cash at the end of round $t$, and let $B$ be the most you can borrow:

$$
C_t = C_{t-1} + \text{cash in}_t - \text{cash out}_t
$$

$$
\text{You can keep paying only if } C_t + B \ge 0 \text{ in every round.}
$$

Matching **totals** answers "what do I gain or lose overall?" The rule above answers "can I pay on the day?" You need both answers.

### First-Principles Mechanism & Misconceptions

#### Why the two sides pay on different dates

The two deals have different rules. The contracts collect losses as they build, so the other side is never owed a large unpaid amount. The customer pays only when fuel is delivered. Nothing forces these two sets of rules to line up, even when the barrel counts match exactly.

#### Misconception 1: "If it offsets on paper, the firm cannot run out of cash"

> [!question] Predict  
> Suppose the price jumps from $20 straight to $15 before any delivery. A lender covers the $2,000 the firm lacks. Has equity fallen?

> [!check]- Answer & Why  
> **Not on paper.** See the table below. Equity is unchanged, yet the firm has no cash at all.

**Refute:**

| Balance sheet item | Before the fall | After, with a $2,000 loan |
| --- | --- | --- |
| Cash (asset) | $4,000 | $0 |
| Gain on customer promise (asset on paper) | $0 | $6,000 |
| Loan (liability) | $0 | $2,000 |
| **Equity** | **$4,000** | **$4,000** |

Without that lender, the firm cannot pay, despite showing $4,000 of equity.

**Repair:** equity tells you whether assets exceed liabilities. It does not tell you whether those assets can pay today's bill.

The table is also generous. It counts a dollar received in year 10 like a dollar today. At 5% a year, the $600 gain due in year 10 has a present value of only $600 / 1.05^{10} \approx$ $368.

#### Misconception 2: "Running short of cash is separate from owing more than you own"

A firm that owns more than it owes is **solvent**. One that owes more than it owns is **insolvent**.

> [!question] Predict  
> The lender refuses. The contracts are closed with the $6,000 loss locked in: $4,000 paid and $2,000 still owed. The price then returns to $20. What is equity?

> [!check]- Answer & Why  
> **−$2,000.** The customer promise is now worth $0, cash is $0, and $2,000 is still owed. The contracts are gone, so the recovery pays nothing back on them.

**Refute:** a firm showing $4,000 of equity became insolvent after it could not pay. If the price goes on to $25 with no hedge, the promise loses another $6,000, and equity reaches −$8,000.

**Repair:** a cash shortage can force you to act at a bad moment, and that forced action can destroy the cushion. In a panic, when lenders pull back, the two problems feed each other.

#### Misconception 3: "A hedge removes risk"

The hedge reduced the danger from rising prices. It also **added** the danger of large cash demands when prices fall.

Even a firm that pays every call still faces these risks:

- The price may recover, shrinking the gain on the promise while the contracts start paying back.
- Customers paying $20 for $15 fuel may default on their promises.
- A lender who seemed willing may refuse when asked.

**When the mismatch does not sink a firm:** the price moves the friendly way, or the firm has enough cash, or a lender has made a binding promise in advance to cover the calls. Holding fewer contracts also shrinks the calls, but leaves more of the price danger uncovered.

#### The real case: Metallgesellschaft, 1993

A U.S. oil arm of the German firm Metallgesellschaft promised fuel at fixed prices for up to ten years, on the order of 160 million barrels. It covered these promises with short-dated contracts (traded as *futures* and *swaps*). Oil fell from roughly $19 a barrel to under $15 during 1993, and cash demands mounted. The parent closed much of the position, lost more than $1 billion, and needed a rescue from its banks.

Economists still disagree. Some argue that the hedge was workable and closing it locked in avoidable losses. Others argue that it was too large and too demanding of cash from the start. The real case also had costs from replacing expiring contracts, which our example leaves out.

### Contrasting Cases

| Case | Setup | What happens | Lesson |
| --- | --- | --- | --- |
| **A. Mismatch bites** | 10-year promise, short contracts, price falls $20 → $15 | $6,000 is demanded now; gains trickle in | Equal size, unequal dates |
| **B. Mismatch runs the friendly way** | Same firm, price rises $20 → $23 | Contracts pay in $3,600 now; the first delivery loses only $30 | No squeeze yet, but that cash is needed for later delivery losses |
| **C. Non-example: dates nearly match** | 100 barrels due in one month at $20, one-month contracts, price falls to $15 | $500 lost on contracts, $500 gained on delivery about the same time | A hedge with little timing gap; a few days' difference or a customer default can still hurt |
| **D. Non-example: not a hedge** | No customer promise, contracts on 1,200 barrels, price falls to $15 | $6,000 lost with no gain anywhere | This is a bet; equity of $4,000 becomes −$2,000 |

The bank from *The Bank That Bought Safe Bonds* shares Case A's shape: money due to it later cannot meet money demanded from it now.

### Exit Check (Unassisted Production)

Answer each one before opening its block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a gain and a loss of equal size can still sink a firm.

> [!check]- Answer & Why  
> The loss on the short contracts must be paid in cash as prices move. The gain on the long promise arrives only as deliveries happen. If cash plus borrowing cannot cover the gap on any date, the firm fails to pay, whatever the eventual totals say.
>
> A complete answer mentions **dates**, **cash** and **what happens on non-payment**.

> [!question] 2. Discrimination
>
> - **P** promises cocoa monthly for 6 years at a fixed price, covered by one-month contracts that gain when cocoa rises.
> - **Q** promises one cocoa delivery in March at a fixed price, covered by a contract ending in March.
> - **R** has no promises and buys the contracts hoping cocoa rises.
>
> Which has a serious timing mismatch? Which is not hedging? Which price direction drains P?

> [!check]- Answer & Why  
> **P** has the serious mismatch: short contracts against years of deliveries. **R** is not hedging, because nothing offsets its contracts. **A fall** drains P: its contracts lose now, while cheaper cocoa helps only as each delivery comes due. Q's two sides arrive at about the same time.

> [!question] 3. Novel transfer  
> A mine will dig and sell 10 tonnes of copper a month for 5 years. To protect its selling price, it holds short-dated contracts on 600 tonnes that gain when copper falls and lose when it rises. It has $200,000 cash and can borrow $50,000.
>
> In month 1, copper rises by $500 a tonne. Can the mine pay? Has it lost money on paper?

> [!check]- Answer & Why  
> Margin call: 600 × 500 = $300,000. Extra sales money this month: 10 × 500 = $5,000.
>
> 200,000 + 50,000 + 5,000 − 300,000 = **−$45,000**, so it **cannot pay**.
>
> On paper it has roughly broken even, since the higher price is worth 600 × 500 = $300,000 across future sales (before allowing for present value). The danger here is a price **rise**. Which direction drains cash depends on which way the contracts point.

> [!question] 4. Spiral link: balance sheet  
> The fuel firm starts with $4,000 equity, all in cash. The price falls from $20 to $17 before any delivery, and the firm pays the call and closes its contracts. The price then returns to $20, and later reaches $21. What is equity at $17, $20 and $21?

> [!check]- Answer & Why  
> The loss is 1,200 × 3 = $3,600, leaving $400 cash.
>
> - **At $17:** 400 + 3,600 promise gain = **$4,000**.
> - **At $20:** the promise gain disappears, leaving **$400**.
> - **At $21:** the promise loses 1,200, giving 400 − 1,200 = **−$800**.
>
> Paying the call was not enough. Closing the hedge made the contract loss permanent and left the promise unprotected.

### Retention Anchors

**Primitives**

- **Hedge (offsetting position):** a deal that gains when another loses.
- **Margin call:** a demand for cash now to cover a contract's losses so far.
- **Gain–loss timing mismatch:** the two sides turn into cash on different dates.

**Causal chain**  
Price moves against the short contracts → margin call → cash and borrowing run out → contracts closed → loss locked in and protection gone → equity can turn negative.

**Refuted beliefs**

- "It offsets, so we can pay." Check cash on every date.
- "Cash trouble is separate from insolvency." A forced close can turn one into the other.
- "Hedging removes risk." It can trade price risk for cash-timing risk.

**One question to carry forward:** *When does each side turn into cash, and who covers the gap until then?*
