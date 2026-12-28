## Money Tied Up: Is This Profit Good Enough?

### Advance Organizer

**Where you are.** You can already work out whether a business made a profit. This unit asks a harder question: **was that profit worth the money it took to earn it?**

**Refresher (One Stall, One Day).** Revenue is the money taken in from sales, profit is revenue minus costs, profit margin is profit divided by revenue, and market share is your slice of all sales in a market.

**The problem solved.** A company can announce "we are profitable" and still be a poor use of money. By the end, you can test that claim with a few lines of arithmetic.

> [!question] Entry Prediction  
> Two food businesses each make $20,000 profit a year.
>
> - **The cart:** its owner put $40,000 into it.
> - **The café:** its owner put $400,000 into it.
>
> Each owner could instead put the money into something else of similar risk and expect 12% a year. Are both businesses succeeding? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> Only the cart passes. It earns $20,000 on $40,000, which is 50% a year. The café earns $20,000 on $400,000, which is 5% a year.
>
> The café owner could expect 12% of $400,000, or $48,000, elsewhere. Running the café leaves them $28,000 a year short of that, even though the café shows a profit.

### Concrete-to-Abstract Model

#### Step 1: Three ideas, using the café

**Invested capital** is the money tied up in a business so that it can earn: equipment, fitting out the premises, goods waiting to be sold, and a cash cushion. The café's invested capital is $400,000. It differs from a running cost such as this month's electricity, which is used up and paid for out of sales.

**Return on capital** is the yearly profit as a percentage of that tied-up money:

$$
\text{Return on capital}=\frac{\text{yearly profit}}{\text{invested capital}}\times 100\%
$$

For the café, $20{,}000 \div 400{,}000 = 5\%$.

**Cost of capital** is the yearly percentage the same money could be expected to earn in its next-best use *of similar risk*. Risk means the chance of getting back less than you hoped. For the café it is 12%.

It is called a "cost" because by choosing the café, the owner gives up that other earning. No bill arrives, but the loss is real. If the money is borrowed, the cost is easier to see, because the lender charges **interest** (a yearly fee for using their money).

#### Step 2: Which profit to use

Use the profit left after **all** running costs, including:

- a fair wage for anyone working there, **including the owner**
- wear and tear (a slice of the equipment's price, counted as a cost each year)
- tax

Do **not** subtract interest or any payout to owners first. The cost of capital already charges for the money, so subtracting it twice would be double counting.

#### Step 3: The structure

```mermaid
flowchart TD
    M["Money available"] --> B["Choice 1: tie it up in this business<br/>(invested capital)"]
    M --> N["Choice 2: next-best use<br/>of similar risk"]
    B --> R["Return on capital<br/>yearly profit ÷ invested capital"]
    N --> C["Cost of capital<br/>expected yearly percentage"]
    R --> T{"Compare the two"}
    C --> T
    T -->|"Return is higher"| W["Better than the alternative"]
    T -->|"Equal"| E["Just matches the alternative"]
    T -->|"Return is lower"| L["Worse than the alternative,<br/>even if profit is positive"]
```

**The invariant (the rule that always holds here):** judge profit against the money tied up, and judge that percentage against the cost of capital.

The same test can be done in money:

$$
\text{Gap in money}=\text{profit}-(\text{invested capital}\times\text{cost of capital})
$$

A positive gap clears the bar. A negative gap falls short.

> [!question] Quick check  
> A new restaurant earns a 6% return on capital. A government-protected savings deposit pays 4%. The owner says, "I beat 4%, so I'm doing well." What is wrong?

> [!check]- Answer & Why  
> The comparison ignores risk. A new restaurant can easily lose much of the money, while a protected deposit is very unlikely to. The right comparison is something about as risky as the restaurant, which should be expected to pay well above 4% to be worth choosing. If that figure is, say, 14%, then 6% falls far short.

#### Step 4: Contrasting pairs

All companies and figures below are invented to isolate the arithmetic. A "platform" here means an app that connects two groups, such as diners and restaurants. "M" means million.

| Business | What sounds impressive | Margin | Profit ÷ capital | Return | Cost of capital |
| --- | --- | --- | --- | --- | --- |
| **Delivery app A** (platform) | First in town, most users | 10% | $1M ÷ $20M | **5%** | 15% |
| **Delivery app B** (platform) | Arrived later, smaller | 20% | $0.6M ÷ $2M | **30%** | 15% |
| **Online brand C** (sells straight to shoppers) | $10M in sales | 10\% | $1M ÷ $12.5M | **8%** | 15% |
| **Online brand D** (same kind) | $5M in sales | 10\% | $0.5M ÷ $2M | **25%** | 15% |
| **Grocer E** (long-established) | Short queues, little waste | 4% | $2M ÷ $40M | **5%** | 10% |
| **Grocer F** (long-established) | Plain stores | 2% | $2M ÷ $10M | **20%** | 10% |

Each pair shows something different:

- **Apps:** A bought its own scooters and kitchens. B's riders and restaurants use their own. Being first and having more users did not make A's money work harder.
- **Online brands:** C and D keep the same 10 cents per sales dollar. C owns a factory and a full warehouse, while D makes goods after they are ordered. **Same margin, very different returns.**
- **Grocers:** E is run smoothly but has a great deal of money locked in large stores it owns. F keeps less per sales dollar but needs far less money. **Lower margin, higher return.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: a laundry shop

The owner put in $60,000 for machines, $15,000 for fitting out, and $5,000 for soap stock and spare cash. Yearly revenue is $90,000. A similarly risky use of the money would be expected to earn 12%.

| Yearly cost | Amount |
| --- | --- |
| Rent, power, water, soap | $45,000 |
| Fair wage for the owner | $24,000 |
| Wear and tear on equipment | $6,000 |
| Tax | $3,000 |

**1. Add up the tied-up money**, because this is what could have gone elsewhere.  
$60{,}000+15{,}000+5{,}000=\$80{,}000$

**2. Find the profit after all running costs**, so the owner's work is not mistaken for a reward on their money.  
$90{,}000-45{,}000-24{,}000-6{,}000-3{,}000=\$12{,}000$

**3. Turn profit into a return**, so it can be compared with a percentage.  
$12{,}000 \div 80{,}000 = 15\%$

**4. Compare with the cost of capital.** 15% beats 12%. In money, the bar is $80{,}000 \times 12\% = \$9{,}600$, so the shop is $2,400 above it.

**Verdict:** this profit is good enough. (For simplicity, this unit keeps invested capital at the amount first put in.)

> [!question] Spot the trap  
> Suppose the owner had left out their own $24,000 wage. What return would they report, and why is it misleading?

> [!check]- Answer & Why  
> Profit would appear to be $36,000, a return of $36{,}000 \div 80{,}000 = 45\%$. But $24,000 of that is payment for the owner's *time*, which they could have sold to an employer. Only $12,000 is a reward for tying up *money*.

#### Faded example: your turn

A bike rental shop has $90,000 in bikes, $40,000 in its workshop, and $20,000 in parts and cash. Revenue is $120,000 a year. All running costs, including the owner's wage, wear and tear, and tax, total $108,000. The cost of capital is 14%.

Step 1 is done: invested capital is $150,000.

> [!question] Complete steps 2 to 4  
> Find the profit, margin, return on capital, gap in money, and verdict. Then find the yearly profit that would *just* meet the bar.

> [!check]- Answer & Why
>
> - **Profit:** $120{,}000-108{,}000=\$12{,}000$
> - **Margin:** $12{,}000\div120{,}000=10\%$
> - **Return:** $12{,}000\div150{,}000=8\%$
> - **Gap:** $12{,}000-(150{,}000\times14\%)=12{,}000-21{,}000=-\$9{,}000$
> - **Verdict:** profitable, but not good enough.
> - **Profit needed:** setting the gap to zero gives $150{,}000\times14\%=\$21{,}000$.
>
> A 10% margin may sound healthy, but margin never looks at the $150,000. The shop needs more profit, less tied-up money, or both.

#### Misconception repair

> ❌ "Any positive profit means the business is succeeding."

✅ Positive profit shows only that revenue exceeded the costs counted. Success for the money invested means **matching or beating its cost of capital**.

The mistake is tempting because a loss is visible in the accounts, while the earnings you gave up elsewhere appear nowhere.

Be equally careful with these claims:

| Claim | Why it does not settle the question |
| --- | --- |
| "We run very smoothly." | Grocer E does, and earns 5% against a 10% bar. |
| "We were first." | App A was, and earns 5% against a 15% bar. |
| "We have the most users." | App A does, with the same shortfall. |

Any of these *might* help a business earn more. You still have to check whether it does.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using new numbers, explain why two businesses with the same revenue and the same profit can get opposite verdicts.

> [!check]- Answer & Why  
> Same revenue and profit means the same margin. But the two may need different amounts of invested capital. More tied-up money spreads the same profit more thinly, giving a lower return. Their risks may also differ, giving them different costs of capital. The verdict depends on return compared with cost of capital, and margin contains neither the tied-up money nor the alternative.

> [!question] 2. Judge an unseen pitch  
> "We were the first meal-kit subscription in our city. We have 30,000 subscribers, $6M in sales, and we made $300,000 profit last year. We're a success!"
>
> You learn that $4M is tied up in the business. The two founders work full time but took no wage, and fair wages would total $200,000. A similarly risky use of the money would be expected to earn 14%.
>
> Give your verdict with the arithmetic.

> [!check]- Answer & Why
>
> - **Corrected profit:** $300{,}000-200{,}000=\$100{,}000$, because the founders' work is a real cost.
> - **Return:** $100{,}000\div4{,}000{,}000=2.5\%$
> - **Bar in money:** $4{,}000{,}000\times14\%=\$560{,}000$
> - **Gap:** $100{,}000-560{,}000=-\$460{,}000$
>
> **Verdict:** last year's profit was far from good enough. Being first and having 30,000 subscribers do not change the calculation.
>
> **What you cannot conclude:** that it will always fail. This is one year's result. You would want to know whether profit is rising without a matching rise in tied-up money.

### Retention Anchors

**Core primitives**

- **Invested capital:** money tied up to earn the profit.
- **Return on capital:** yearly profit ÷ invested capital.
- **Cost of capital:** expected return on the next-best use of similar risk.

**Causal edges**

- More profit on the same capital → higher return.
- More capital for the same profit → lower return.
- More risk → investors require more → a higher bar.
- Return below cost of capital → the money would be expected to do better elsewhere.

**Boundary conditions**

- **One year is weak evidence.** A young business may fall short while building up, but it needs a believable path to clearing the bar.
- **The cost of capital is an estimate.** If the return is close to it, say the verdict is uncertain.
- **Mixed money:** when both lenders and owners supply it, the bar is a blend of what each requires.
- **Starting differs from quitting.** Once money is spent, the choice to continue depends on what you could still get back by stopping and what you can earn from here on.

**One line to keep:** *Profit tells you money was left over; return compared with cost of capital tells you whether it was enough.*
