## Capitalize or Expense? The Life of a Delivery Van

### Advance Organizer

**Where you are:** Chapter 2, Unit 5. So far, profit and cash have split apart over timing gaps of weeks or months. Here one purchase creates a gap lasting **years**.

**Two refreshers:**

- **Bills unpaid and money paid early:** an accrued expense counts against profit before the cash leaves, while a prepaid expense is cash paid before it counts against profit.
- **Cash-flow statement:** it sorts cash movements into operating (running the business), investing (buying and selling long-lived things), and financing (money from and to lenders and owners).

**The problem solved:** A courier pays for a van once but uses it for years. Which year's profit should carry the cost? A wrong answer can make a healthy business look sick, or a weak one look healthy.

> [!question] Entry Prediction  
> On the first day of Year 1, a courier pays **$40,000 cash** for a van. It will use the van for 5 years, then sell it for **$5,000**.
>
> Each year, deliveries bring in $60,000 and running costs (driver, fuel, repairs) take $40,000, all in cash. Ignore tax and loans.
>
> Write down: (a) Year 1 profit, (b) Year 1 change in cash, (c) Year 2 profit and change in cash.

> [!check]- Answer & Why  
> (a) Profit is **$13,000**. (b) Cash changes by **($20,000)**, a fall. (c) Year 2 profit is **$13,000** and cash **rises $20,000**.
>
> **Why:** Cash records the van when it is paid for. Profit records the van as it is used up. The van loses $35,000 of cost over 5 years, so each year's profit carries $7,000.
>
> If you answered ($20,000) for Year 1 profit, you charged the whole van to one year. That is the main trap in this unit.

---

### Concrete-to-Abstract Model

#### Concrete: two kinds of spending

The courier buys diesel on Monday and burns it by Friday. It buys a van on Monday and still has it four years later.

| Spending | Benefit lasts beyond this year? | Treatment | Where profit feels it |
| --- | --- | --- | --- |
| Diesel, oil change, flat-tire repair | No | **Expense** it | All in this year |
| The van | Yes | **Capitalize** it | Spread over the years of use |
| Adding a refrigeration unit to the van | Yes, it adds new ability | **Capitalize** it | Spread over the years of use |

**Capital expenditure** (often shortened to *capex*) is money spent to get, or substantially improve, a long-lived asset. To **capitalize** a cost means to record it as an asset first instead of as an expense right away. Very cheap items, such as a $15 stapler, are usually just expensed even if they last.

#### Representational: one van, five slices

**Depreciation** is the spreading of a long-lived physical asset's cost over the years it is used. Three inputs drive it:

- **Cost:** what was paid ($40,000).
- **Useful life:** how long the business expects to use it (5 years).
- **Salvage value:** what the business expects to sell it for at the end ($5,000).

**Straight-line** depreciation, used here, charges the same amount every year. In the picture below, the full price leaves the bank on day one, five slices are charged to Years 1 through 5, and the salvage value is the part never charged.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A delivery van split into five equal slices labeled Year 1 to Year 5 and a smaller section labeled salvage value, with a bracket over the whole van showing it was paid in full on day one.](Attachments/ch02_it05_v1.jpg)
*One payment, five yearly slices of cost, and a remainder expected back at sale.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

The picture slices the **cost**, not the metal. The van does not physically lose a fifth of itself each year, and the shaded section is not a particular part of the vehicle.

#### Structural: where each piece lands

```mermaid
flowchart TD
    P["Day 1: pay 40,000 for van"]
    P --> CF["Cash-flow statement:<br/>investing outflow 40,000"]
    P --> BS["Balance sheet:<br/>van asset 40,000"]
    BS -->|"each year, 7,000 is used up"| IS["Income statement:<br/>depreciation expense 7,000"]
    BS -->|"after 5 years"| S["Recorded value left: 5,000"]
    S -->|"sold for 5,000"| IN["Cash-flow statement:<br/>investing inflow 5,000"]
```

The yearly arrow moves **no cash**. That makes depreciation a **non-cash expense**: it lowers this period's profit, but no payment goes with it in this period. The cash left earlier, when the van was bought.

The same spreading applied to a bought asset you cannot touch is called **amortization**. A software company that pays $60,000 for a patent it will use for 5 years, with nothing left at the end, records $12,000 of amortization each year.

#### Abstract: the invariant

$$
\text{Yearly depreciation} = \frac{\text{Cost} - \text{Salvage value}}{\text{Useful life in years}}
$$

Over the whole life, if the asset sells for exactly its salvage value:

$$
\text{Total depreciation} = \text{Cost} - \text{Salvage value} = \text{Net cash spent on the asset}
$$

**Same total, different timing.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the van's whole life

**Step 1. Find the amount to spread.**

$$
40{,}000 - 5{,}000 = 35{,}000
$$

*Why:* The business expects to get $5,000 back, so only $35,000 is used up.

**Step 2. Divide by the useful life.**

$$
35{,}000 \div 5 = 7{,}000 \text{ per year}
$$

*Why:* The van helps earn revenue in all five years, so matching costs to sales puts part of its cost in each.

**Step 3. Roll the van's recorded value forward** (opening - decrease = closing). This remaining recorded amount is often called **book value**.

| Year | Opening | Depreciation | Closing |
| --- | --- | --- | --- |
| 1 | $40,000 | ($7,000) | $33,000 |
| 2 | $33,000 | ($7,000) | $26,000 |
| 3 | $26,000 | ($7,000) | $19,000 |
| 4 | $19,000 | ($7,000) | $12,000 |
| 5 | $12,000 | ($7,000) | $5,000, then sold |

*Why:* The balance sheet shows the cost not yet charged to profit. It is **not** a market price. The van might fetch more or less than $33,000 after Year 1.

**Step 4. Trace profit.** Each year: $60{,}000 - 40{,}000 - 7{,}000 = 13{,}000$.

**Step 5. Trace cash, and keep running tallies.** Parentheses mean negative.

| Year | Operating cash | Investing cash | Cash change | Cash tally | Profit | Profit tally |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | $20,000 | ($40,000) | ($20,000) | ($20,000) | $13,000 | $13,000 |
| 2 | $20,000 | $0 | $20,000 | $0 | $13,000 | $26,000 |
| 3 | $20,000 | $0 | $20,000 | $20,000 | $13,000 | $39,000 |
| 4 | $20,000 | $0 | $20,000 | $40,000 | $13,000 | $52,000 |
| 5 | $20,000 | $5,000 | $25,000 | $65,000 | $13,000 | $65,000 |

*Why it matters:* No single year's profit equals its cash change, yet both tallies end at $65,000.

#### Faded step: your turn

> [!question] The bakery oven  
> A bakery pays $26,000 cash for an oven on the first day of Year 1. It expects to use it for 4 years and sell it for $2,000, which it later does. Each year, baking brings in $9,000 more cash than its running costs.
>
> Find: (1) yearly depreciation, (2) Year 1 profit, (3) Year 1 cash change, (4) book value after Year 2, (5) Year 4 cash change, (6) four-year totals of profit and cash.

> [!check]- Answer & Why
>
> 1. $(26{,}000 - 2{,}000) \div 4 = 6{,}000$. Only the used-up cost is spread.
> 2. $9{,}000 - 6{,}000 = 3{,}000$. Profit carries one slice.
> 3. $9{,}000 - 26{,}000 = (17{,}000)$. Cash carries the whole purchase.
> 4. $26{,}000 - 2 \times 6{,}000 = 14{,}000$. This is the cost not yet charged.
> 5. $9{,}000 + 2{,}000 = 11{,}000$. The sale brings cash in under investing.
> 6. Profit: $4 \times 3{,}000 = 12{,}000$. Cash: $-17{,}000 + 9{,}000 + 9{,}000 + 11{,}000 = 12{,}000$. The timing differs, but the totals agree.

#### Misconception repair

**"Depreciation is money set aside to replace the van."**

It is not. Recording $7,000 of depreciation opens no savings account and moves no dollar. The courier could spend all its cash on a second shop and still record $7,000 every year. In Year 5 it would have charged $35,000 in total and might have nothing saved for a new van. Depreciation looks **back** at a cost already incurred. Replacement needs actual cash, and the new van may cost more.

**"The van's full price is an expense in the year it is bought."**

Charging it all at once would show a Year 1 **loss** of $20,000, then profits of $20,000 in Years 2 through 4, although the business did the same work each year. The cash did leave in Year 1, but cash leaving is not the same as value being used up.

**"Net profit tells me how much cash the business made."**

Year 1 shows $13,000 of profit while cash falls $20,000. In Year 2 profit is still $13,000 while cash rises $20,000.

> [!question] Quick check  
> "Depreciation moves no cash, so it is not a real cost." True or false?

> [!check]- Answer & Why  
> **False.** The cost is real: $40,000 was paid and the van is wearing out. "Non-cash" describes only the **timing**. No payment happens in the year the slice is charged.

#### Unit economics: is each delivery worth making?

**Unit economics** here simply means the money made or lost on one unit, in this case one delivery. The courier makes 5,000 deliveries a year at $12 each, with $8 of running costs each.

| Per delivery | 5,000 deliveries | 2,500 deliveries |
| --- | --- | --- |
| Revenue | $12.00 | $12.00 |
| Running costs | ($8.00) | ($8.00) |
| Van depreciation | ($1.40) | ($2.80) |
| **Profit** | **$2.60** | **$1.20** |

The $7,000 van charge stays the same however many deliveries are made. This is a **fixed cost**. Running costs here rise and fall with deliveries. When volume halves, each delivery must carry twice as much of the van.

#### Red flag: the repair that became an "asset"

Suppose $10,000 of the courier's Year 1 running costs are routine repairs. A manager capitalizes them and spreads them over 5 years, at $2,000 a year.

| Year 1 | Repairs expensed (correct) | Repairs capitalized (wrong) |
| --- | --- | --- |
| **Income statement** |  |  |
| Revenue | $60,000 | $60,000 |
| Running costs | ($40,000) | ($30,000) |
| Depreciation | ($7,000) | ($9,000) |
| **Profit** | **$13,000** | **$21,000** |
| **Cash-flow statement** |  |  |
| Operating cash | $20,000 | $30,000 |
| Investing cash | ($40,000) | ($50,000) |
| **Cash change** | **($20,000)** | **($20,000)** |
| **Balance sheet, year end** |  |  |
| Van | $33,000 | $33,000 |
| "Capitalized repairs" | $0 | $8,000 |

The bank balance is identical, yet profit is $8,000 higher and operating cash is $10,000 higher. Strong operating cash flow alone therefore does not clear a company.

A large real case: in 2002 the US telecom company WorldCom disclosed that it had recorded about $3.8 billion of ordinary network fees, paid to other phone companies, as capital expenditure.

**What to look for** (a warning sign to investigate, not proof):

- Capex jumps while the business is not visibly expanding.
- Running costs fall sharply as a percent of revenue with no operating reason. Here they drop from about 67% to 50%.
- New or vaguely named assets appear on the balance sheet.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says: "Depreciation costs no cash, so profit before depreciation is what a delivery company really earns." Explain the error to them in two or three sentences.

> [!check]- Answer & Why  
> A strong answer: "The vans were paid for in cash, just in an earlier period than the one being charged. They also wear out. Leaving out depreciation treats the vans as free, even though the business must pay real cash to get them."
>
> **Why it works:** It separates *when* cash moves from *whether* a cost exists.

> [!question] 2. Transfer: the fast-growing grocer  
> QuickBasket delivers groceries. Each van costs $30,000, lasts 4 years, and sells for $6,000. Each van makes 2,000 deliveries a year, earning $10 and costing $8 in cash running costs per delivery. There are no other costs.
>
> It has 10 new vans in Year 1. On the first day of Year 2 it buys 20 more, for 30 in total. Its pitch says: "Revenue tripled and operating cash flow is positive."
>
> For both years, find revenue, operating cash flow, and profit. Is growth helping?

> [!check]- Answer & Why  
> Depreciation per van: $(30{,}000 - 6{,}000) \div 4 = 6{,}000$.
>
|  | Year 1 (10 vans) | Year 2 (30 vans) |
| --- | --- | --- |
| Revenue | $200,000 | $600,000 |
| Running costs | ($160,000) | ($480,000) |
| **Operating cash flow** | **$40,000** | **$120,000** |
| Depreciation | ($60,000) | ($180,000) |
| **Profit** | **($20,000)** | **($60,000)** |
| Van purchases (investing) | ($300,000) | ($600,000) |
>
> **Growth is making things worse.** Each delivery earns $2 before the van and carries $3 of van cost, so it loses $1. Tripling deliveries triples the loss.
>
> **Why the pitch misleads:** Both of its claims are true. But van payments sit under investing, so operating cash flow never shows them. Over 4 years, one van brings in $4 \times 4{,}000 + 6{,}000 = 22{,}000$ against a $30,000 price, an $8,000 loss.

---

### Retention Anchors

**Core primitives**

- **Capital expenditure:** spending on a long-lived asset, recorded as an asset first.
- **Depreciation / amortization:** that cost spread over use (physical / non-physical assets).
- **Non-cash expense:** lowers this period's profit with no matching payment this period.
- **Straight-line charge:** (cost - salvage value) ÷ useful life.

**Causal edges**

- Buy asset → investing cash falls now, and an asset appears on the balance sheet.
- Use asset → book value falls, expense rises, cash does not move.
- Capitalize an ordinary cost → this year's profit **and** operating cash flow look better, with no extra cash in the bank.

**Boundary conditions**

- Routine repairs are expensed. Substantial improvements are capitalized.
- Land is generally not depreciated, because it does not get used up in the same way.
- Book value is unused cost, not resale price.
- Straight-line is one pattern of spreading cost; others exist.
- Totals match here because the van sold for exactly its salvage value.

**Carry forward:** Someone chose "5 years" and "$5,000" before knowing what would happen. The next unit, *The Judgments Inside the Numbers*, asks what changes when those choices change.
