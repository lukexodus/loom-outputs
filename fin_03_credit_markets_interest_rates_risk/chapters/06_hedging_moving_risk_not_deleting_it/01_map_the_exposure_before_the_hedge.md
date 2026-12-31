## Map the Exposure Before the Hedge

### Advance Organizer

**A bank that bet without trading a bet.** [Confirmed] Silicon Valley Bank, a US bank, failed in March 2023. It held a very large amount of long-maturity bonds, many backed by the US government or its agencies, and in 2022 it removed much of its protection against rising interest rates. Rates rose, the bonds lost market value, and uninsured depositors ran.

The danger did not need a **derivative** (a side contract whose cash payments are worked out from some price or rate). Owning long bonds funded by deposits that could leave was already a **market bet**: the result depended on where a rate went.

**Goal.** For a firm you have never seen, write how its profit changes with a price or rate, first without any offsetting contract and then with it.

**When to use this.** Use it before judging any hedge. You cannot say whether a contract reduces a risk until you have written down the risk.

**What you bring:**

- **Row rules (ch00.it02):** you write your own formula, substitute values, and lay the results out row by row.
- **The hedge that ran out of cash (ch01.it03):** an offsetting position can gain overall and still fail if its losses must be paid before the matching gains arrive.
- **One skeleton, three wrecks (ch01.it04):** exposure, leverage and a liquidity need can combine and spread trouble to others.

> [!question] Entry Prediction  
> A bakery will sell 10,000 loaves at $5 each. It needs 2,000 kg of flour, bought at the market price. Its other costs are $30,000. The owner says: "I trade no derivatives, so I am not betting on flour."
>
> Predict what happens to profit if flour goes from $6 to $9 per kg.

> [!check]- Answer & Why  
> Let $P$ be the flour price per kg.
>
> $$
> \text{profit} = 50{,}000 - 30{,}000 - 2{,}000P = 20{,}000 - 2{,}000P
> $$
>
> At $P = 6$, profit is $8,000. At $P = 9$, profit is $2,000. A 50% rise in flour cuts profit by 75%.
>
> The owner is wrong. The flour bill puts $P$ inside the profit rule, whether or not any contract was signed. The bakery gains when flour is cheap and loses when it is dear.

### Conceptual Why + Worked Example

#### Three names for what you just did

- **Natural exposure:** how much profit changes when the price or rate rises by one unit, from the ordinary business alone. For the bakery it is −$2,000 per $1 rise in flour.
- **Exposure profile:** profit at every level of the price or rate, written as a rule, a table or a graph. For the bakery it is $20{,}000 - 2{,}000P$.
- **Net position:** how much *total* profit changes per one-unit rise after adding every offsetting contract. With no contract, it equals the natural exposure.

The sign gives the direction. A positive number means the firm gains when $P$ rises. A negative number means it loses.

#### The procedure, and why each step is there

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Name one price or rate and its unit | An exposure is always *to* something |
| 2 | Write the business profit as a row rule | This finds risk that exists without any contract |
| 3 | Read the natural exposure, with its sign | This is what there is to offset |
| 4 | Write the contract's cash from the firm's side | Money in is positive, money out is negative |
| 5 | Add the two rules and read the net position | The firm lives on the total |
| 6 | Test low, middle and high levels | This catches sign errors and shows what is given up |

#### Worked example: a coffee grower

A grower expects to harvest 20,000 kg of coffee and sell it at the market price. Costs are $50,000 whatever the price does. She also signs an agreement covering 15,000 kg: at harvest she receives the difference for each kg if the price is below $4, and pays the difference if it is above $4.

**Step 1.** $P$ is the coffee price in dollars per kg.

**Step 2.** Sales minus costs:

$$
\text{business} = 20{,}000P - 50{,}000
$$

**Step 3.** The natural exposure is **+$20,000 per $1 rise**. The grower is hurt by *falling* prices.

**Step 4.** The contract pays her when $P$ is below 4:

$$
\text{contract} = 15{,}000 \times (4 - P) = 60{,}000 - 15{,}000P
$$

Sign check: at $P = 6$ this gives −$30,000. She pays when the price is high, as the terms say.

**Step 5.** Add the two rules:

$$
\text{total} = (20{,}000P - 50{,}000) + (60{,}000 - 15{,}000P) = 5{,}000P + 10{,}000
$$

The net position is **+$5,000 per $1 rise**. The contract offsets 15,000 of 20,000, or 75% of the natural exposure. The other 25% remains.

```mermaid
flowchart LR
    P["Coffee price rises $1 per kg"] --> B["Crop sales: +$20,000<br/>natural exposure"]
    P --> C["Contract cash: -$15,000"]
    B --> N["Net position: +$5,000"]
    C --> N
```

**Step 6.** Test three prices.

| $P$ | Business | Contract | Total |
| --- | --- | --- | --- |
| $2 | −$10,000 | +$30,000 | $20,000 |
| $4 | $30,000 | $0 | $30,000 |
| $6 | $70,000 | −$30,000 | $40,000 |

The same three rows as a picture. A steeper line means a bigger bet on the price.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" aria-label="Coffee grower exposure profiles (svg_diagram): business alone rises steeply, contract falls, total rises gently" width="100%">  
 <title>Coffee grower exposure profiles (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1" opacity="0.25">  
 <line x1="90" y1="30" x2="520" y2="30" />  
 <line x1="90" y1="130" x2="520" y2="130" />  
 <line x1="90" y1="330" x2="520" y2="330" />  
 </g>  
 <line x1="90" y1="230" x2="520" y2="230" stroke="currentColor" stroke-width="1.5" />  
 <line x1="90" y1="30" x2="90" y2="330" stroke="currentColor" stroke-width="1.5" />  
 <line x1="90" y1="255" x2="520" y2="55" stroke="currentColor" stroke-width="2.5" stroke-dasharray="10 6" fill="none" />  
 <line x1="90" y1="155" x2="520" y2="305" stroke="currentColor" stroke-width="2.5" stroke-dasharray="2 5" fill="none" />  
 <line x1="90" y1="180" x2="520" y2="130" stroke="currentColor" stroke-width="4.5" fill="none" />  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="82" y="34" text-anchor="end">$80k</text>  
 <text x="82" y="134" text-anchor="end">$40k</text>  
 <text x="82" y="234" text-anchor="end">$0</text>  
 <text x="82" y="334" text-anchor="end">−$40k</text>  
 <text x="90" y="350" text-anchor="middle">$2</text>  
 <text x="305" y="350" text-anchor="middle">$4</text>  
 <text x="520" y="350" text-anchor="middle">$6</text>  
 <text x="305" y="372" text-anchor="middle">Coffee price per kg</text>  
 <text x="528" y="59">Business alone</text>  
 <text x="528" y="134">Total (net)</text>  
 <text x="528" y="309">Contract</text>  
 </g>  
</svg>

**Read the result.** At $6 the contract loses $30,000, yet total profit is at its highest of the three rows. Judge a contract together with the thing it offsets. Also notice the price paid for protection: she does better at $2 and worse at $6 than she would have without the contract.

### Faded Example

A delivery company owes $2,000,000. The loan must be renewed every year at whatever the one-year rate is then. Profit before interest is $180,000. Let $r$ be that rate in percent, so $r = 5$ means 5%.

It also has an agreement: at year end it receives $12,000 for every percentage point that $r$ is above 5, and pays $12,000 for every point below 5.

Steps 1 to 3 are done for you:

$$
\text{business} = 180{,}000 - 20{,}000r
$$

The natural exposure is −$20,000 per percentage point, which is −$200 per basis point.

> [!question] Fill in steps 4 to 6
>
> 1. contract = ______
> 2. total = ______
> 3. net position = ______ per percentage point
> 4. Total profit at $r = 3$ is ______ and at $r = 8$ is ______

> [!check]- Answer & Why
>
> 1. $\text{contract} = 12{,}000 \times (r - 5) = 12{,}000r - 60{,}000$. It is $(r - 5)$, not $(5 - r)$, because the company *receives* money when the rate is high.
> 2. $\text{total} = 180{,}000 - 20{,}000r + 12{,}000r - 60{,}000 = 120{,}000 - 8{,}000r$
> 3. **−$8,000.** The company still loses when rates rise, but by less: $-20{,}000 + 12{,}000 = -8{,}000$.
> 4. At $r = 3$: **$96,000** (business $120,000, contract −$24,000). At $r = 8$: **$56,000** (business $20,000, contract +$36,000).
>
> The contract narrows the range of profit between these two rates from $100,000 to $40,000. It does not remove it.

### Boundary Conditions & Failure Modes

#### The quantity is wrong

The grower's rule assumed 20,000 kg. If bad weather leaves 16,000 kg while costs and contract stay the same:

$$
\text{total} = 16{,}000P - 50{,}000 + 60{,}000 - 15{,}000P = 1{,}000P + 10{,}000
$$

The net position is now +$1,000, not +$5,000. Recalculate for each quantity you think is plausible. If quantity itself depends on price, write that link into the rule.

#### The business already offsets itself

Suppose the bakery can raise its bread price by $0.20 whenever flour rises $1, and still sell 10,000 loaves. Revenue rises $2,000 and the flour bill rises $2,000, so the natural exposure is zero. A flour contract added here would *create* a bet. Always do step 3 before step 4.

#### A zero net position is not zero risk

- **Other prices.** The rule covers only the variable you named. Wages, fuel and borrowing rates can still move.
- **Cash timing.** A contract may demand a margin call before the crop is sold. A table of year-end profit does not show whether the firm survives until year end.
- **Top ratings.** A AAA rating is an opinion about default. It does not remove rate exposure: a long AAA bond still falls in price when its yield rises. Nor does the label rule out a rare, severe default loss.
- **Runs.** If depositors or lenders leave, a forced sale turns a market-value loss into a real one. In a panic, "short of cash" and "short of assets" feed each other and cannot be judged separately.

#### The rule is not a straight line

The rules above change by the same amount for every one-unit step. Bond values do not, because of price–yield curvature. $\text{DV01} \times \text{basis points}$ is a small-change estimate. For a large shock, add the convexity correction or reprice the cash flows.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the ferry operator  
> A ferry firm will sell 40,000 tickets at $30. It will burn 300,000 litres of fuel at market price $P$ per litre. Other costs are $750,000. An agreement pays it $200{,}000 \times (P - 1.00)$; a negative result means the firm pays.
>
> 1. Write the business rule and state the natural exposure.
> 2. Write the total rule and state the net position.
> 3. Find total profit at $P = 0.80$ and $P = 1.50$.
> 4. A director says: "At $0.80 the contract lost money, so signing it was a mistake." Respond.

> [!check]- Answer & Why
>
> 1. $\text{business} = 1{,}200{,}000 - 750{,}000 - 300{,}000P = 450{,}000 - 300{,}000P$. Natural exposure: **−$300,000 per $1**, or −$30,000 per $0.10.
> 2. $\text{total} = 450{,}000 - 300{,}000P + 200{,}000P - 200{,}000 = 250{,}000 - 100{,}000P$. Net position: **−$100,000 per $1**.
> 3. At $0.80: **$170,000** (business $210,000, contract −$40,000). At $1.50: **$100,000** (business $0, contract +$100,000).
> 4. The contract loss came with cheap fuel, which helped the business. Total profit is higher at $0.80 than at $1.50. The contract was there to reduce dependence on fuel, and it did. Whether that was worth giving up some gain is a choice to judge from what was known at signing, not from which way the price later went.

> [!question] Transfer: "We only own safe bonds"  
> A small bank paid $10,000,000 for 10-year AAA government bonds at a 4\% yield. They pay $400,000 of coupon a year, and their modified duration is about 8. The bank is funded by $9,000,000 of deposits and $1,000,000 of equity. The deposit rate $r$ (in percent) is reset every year, currently at 2. Ignore other costs and treat the deposits' value as unchanged.
>
> The chair says: "We trade no derivatives, so we have no market bet."
>
> 1. Write yearly income as a rule in $r$. State the natural exposure.
> 2. Estimate the change in bond value if bond yields rise by 200 basis points. Compare it with equity.
> 3. A one-year agreement would pay the bank $60,000 for each point $r$ is above 2, and charge it $60,000 for each point below. Find the net position of yearly income, and income at $r = 5$.
> 4. Does the agreement make the bank safe from a run?

> [!check]- Answer & Why
>
> 1. $\text{income} = 400{,}000 - 90{,}000r$. Natural exposure: **−$90,000 per point**. Income is $220,000 at $r = 2$ and −$50,000 at $r = 5$. The chair is wrong.
> 2. $\text{DV01} = 8 \times 10{,}000{,}000 \times 0.0001 = 8{,}000$. A 200 basis point rise gives about $8{,}000 \times 200 = $ **$1,600,000** of loss. Full repricing gives about $1,470,000, smaller because of curvature. Either figure exceeds the $1,000,000 of equity.
> 3. $\text{total} = 400{,}000 - 90{,}000r + 60{,}000(r - 2) = 280{,}000 - 30{,}000r$. Net position: **−$30,000 per point**. Income at $r = 5$ is **$130,000**.
> 4. **No.** The agreement protects part of one year's income. Nothing given here shows that it repairs the fall in bond value. After the 200 basis point rise, the bonds are worth less than the $9,000,000 owed to depositors. A bank can report positive income and still be insolvent at market value. If depositors run, it must sell at the lower prices.
>
> The transfer lesson: one firm can have two exposure profiles, one for **income** and one for **value**. Say which one you are measuring.

### Retention Anchors

**Decision triggers**

- "We don't trade derivatives": write the business profit rule and look for the price or rate inside it.
- "The hedge lost money": add the business result before judging.
- "We are hedged": ask which variable, what quantity, income or value, and when the cash is due.

**Invariants**

- Net position = natural exposure + the exposure of every offsetting contract, with signs.
- Cash into the firm is positive and cash out is negative.
- A net position belongs to one variable, one quantity and one time period.

**Error traps**

| Trap | Correction |
| --- | --- |
| Starting with the contract | Start with the business |
| Dropping the sign | Say who gains when the price rises |
| Treating planned quantity as certain | Recalculate at other quantities |
| Reading zero net position as no risk | Check other variables and cash timing |
| Reading AAA as no market risk | Rating and rate sensitivity are different questions |
