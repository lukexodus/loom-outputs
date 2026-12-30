## Cities in Crisis: New York and Detroit

**Quick refresher:** debt is a **stock** (what is owed at a moment), while revenue and spending are **flows** (what comes in and goes out over a year). A budget shows those flows, and the **primary balance** is revenue minus all spending except interest.

### Advance Organizer

This chapter asks when borrowing turns into a crisis. You already know how to read a government's budget. Now you will see how a government can reach a day when it **cannot pay the bills in front of it**.

Two American cities show this:

- **New York, 1975**, where lenders stopped lending.
- **Detroit, 2013**, where the city filed for **bankruptcy**, a court process that can reduce debts a city is unable to pay.

You will learn three tools:

| Tool | The question it answers |
| --- | --- |
| Liquidity vs. solvency | Is the problem cash *now*, or ability to pay *ever*? |
| Rollover need | How much must lenders supply this year? |
| Shrinking tax-base spiral | Can a higher tax rate actually close the gap? |

> [!question] Entry Prediction  
> City A owes $400 million. City B, similar in size, owes $4,000 million. Which one is more likely to be unable to pay its bills this year? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **You cannot tell from the totals.** You need to know how much falls due this year, what cash the city has, what its budget leaves over, and whether anyone will lend. The worked example below builds a case where the city with one tenth of the debt is the one in trouble.

### Intuition to Formalism (Concreteness Fading)

#### A concrete start: New York runs on new IOUs

A **note** is a short-term IOU: the city borrows now and repays within months. Cities often use notes to bridge the wait before tax money arrives.

New York went much further. For about ten years it covered budget gaps with optimistic assumptions and growing amounts of short-term debt. By early 1975 it owed $5 billion to $6 billion in short-term debt, against an operating budget of $11.5 billion. [gc.cuny.edu](https://newlaborforum.commons.gc.cuny.edu/2020/10/03/more-austerity-coming-lessons-from-new-yorks-1970s-fiscal-crisis/)[hosting.nyu.edu](https://polyarchives.hosting.nyu.edu/items/show/270)

Old notes were repaid by selling new ones. This is called **rolling over** debt, or **refinancing**. It works only while someone buys the new notes.

Then buyers vanished. Banks lost confidence in the city's numbers and managers, and no one bid for its notes or bonds (a **bond** is a longer-term IOU). In May 1975, federal officials were told that the city had to borrow about $750 million within days to cover payrolls, notes coming due and other bills. [wagner.nyu.edu](https://wagner.nyu.edu/files/faculty/publications/Forsythe_Debt_Management_in_NYC_ABFM_2008_Final.pdf)[fordlibrarymuseum](https://www.fordlibrarymuseum.gov/library/document/0039/1534535.pdf)

The city's buildings, residents and taxpayers had not disappeared overnight. What disappeared was **the next loan**.

#### A picture of the cash

| This year's cash | Question |
| --- | --- |
| Old debt coming due | What must be repaid? |
| + Interest | What does the borrowing cost? |
| − Primary surplus | What does the budget leave over? |
| − Spare cash | What is already in the bank? |
| **= Rollover need** | **What must lenders newly provide?** |

#### The abstract rule

**Rollover need** is the new borrowing a government must obtain to keep paying on time:

$$
N = D_{\text{due}} + I - PB - C
$$

Here $D_{\text{due}}$ is debt coming due, $I$ is interest, $PB$ is the primary balance (negative if there is a deficit), and $C$ is spare cash. If $N$ is zero or less, no new lender is needed.

This separates two different failures:

- **Liquidity** asks whether you can pay what is due **now**, using cash you have or can borrow. You are **illiquid** if lenders will supply less than $N$.
- **Solvency** asks whether your **future** primary surpluses are worth at least what you owe today:

$$
PV(\text{future primary surpluses}) \ge \text{amount owed today}
$$

$PV$ means present value: what those future amounts are worth in today's money. A government that fails this test is **insolvent** unless taxes, spending or the debts themselves change.

#### Worked example: small debt, big trouble

Two invented cities both borrow at 5%. Amounts are in millions. Neither has spare cash.

|  | Ashport | Borrowville |
| --- | --- | --- |
| Total debt | $400 | $4,000 |
| Due this year | $400 (all of it) | $200 |
| Interest this year | $20 | $200 |
| Primary surplus, each year for 10 years | $60 | $600 |

**Step 1: find rollover need,** because this shows who depends on a lender today.

- Ashport: $400 + 20 - 60 = 360$
- Borrowville: $200 + 200 - 600 = -200$, so it needs no new loan and has money left over.

**Step 2: test solvency,** because needing a loan is not the same as being unable ever to repay. At 5%, receiving $1 a year for 10 years is worth about $7.72 today.

- Ashport: $60 \times 7.72 \approx 463$, which exceeds 400. **Solvent.**
- Borrowville: $600 \times 7.72 \approx 4{,}632$, which exceeds 4,000. **Solvent.**

**Step 3: give the verdict.** If lenders refuse Ashport, it cannot pay $360 million of what is due, although its future surpluses could cover the debt. Borrowville owes ten times as much and is fine this year.

**Step 4: choose the remedy.** Ashport needs *time*: a temporary loan or later due dates. An insolvent city would need more than time.

#### Faded example: you finish it

> [!question] Carrow City  
> Amounts are in millions. Total debt is $800, of which $300 is due this year. Interest is $40. The primary surplus is $90 a year for 15 years, and spare cash is $20. At 5\%, $1 a year for 15 years is worth about $10.38 today. Lenders offer only $100.
>
> Step 1 (given): rollover need is $300 + 40 - 90 - 20$.  
> Step 2 (yours): is Carrow liquid?  
> Step 3 (yours): is Carrow solvent?  
> Step 4 (yours): what kind of remedy fits?

> [!check]- Answer & Why  
> **Step 2:** $N = 230$, but lenders offer 100. Carrow is **illiquid**, short by $130 million.
>
> **Step 3:** $90 \times 10.38 \approx 934$, which exceeds 800. It is **solvent**, if the surplus forecast holds.
>
> **Step 4:** Bridge the $130 million or push due dates later. Cutting what lenders are owed goes further than this diagnosis supports. The weak point is the forecast: if people start leaving Carrow, the $90 surplus may not last.

#### The second trap: the base walks away

A **tax base** is the total amount being taxed, such as the value of all property or all income earned in the city. Revenue is the tax rate times that base:

$$
R = t \times B
$$

Now picture a neighbourhood where half the families have left. In the scene below, each **occupied home** pays tax, while a **vacant lot** may bring in little or nothing. Yet the **water main**, the **same road** and each **streetlamp** still run past them all.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![A city block half made of vacant lots, with a continuous road, streetlamps and underground water main still serving the few occupied homes.](Attachments/ch05_it01_v1.jpg)
*Fewer households share a street that is just as long to maintain.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

Many city costs stay put when people leave. So do promises already made, such as debt payments and pensions for retired workers. The **shrinking tax-base spiral** is the loop that follows:

```mermaid
flowchart TD
    A["Residents and firms leave"] --> B["Tax base shrinks"]
    B --> C["Revenue falls at the old rate"]
    D["Costs that shrink slowly or not at all"] --> E["Budget gap"]
    C --> E
    E --> F["Raise tax rates"]
    E --> G["Cut services"]
    F --> H["Staying costs more"]
    G --> I["Staying offers less"]
    H --> A
    I --> A
```

### First-Principles Mechanism & Misconceptions

#### Why a higher rate can backfire

Raising $t$ has two effects. The **mechanical effect** collects more from the base that exists. The **behavioural effect** shrinks that base as people move, invest elsewhere or stop paying.

Suppose the base is $1,000 million and the rate rises from 3\% to 4\%. Revenue starts at $30 million.

| Base after the rise | Revenue at 4% | Compared with $30 million |
| --- | --- | --- |
| $1,000 (nobody responds) | $40 | Gain |
| $900 | $36 | Smaller gain |
| $750 | $30 | No gain |
| $700 | $28 | **Loss** |

The break-even base solves $0.04 \times B = 30$, giving $B = 750$. A fall of more than 25% means the higher rate raises **less** money.

**Timing matters.** Houses and families cannot move overnight, so revenue may rise at first and erode over years. A one-year gain does not prove the policy works.

**Who pays also matters.** The law may bill the property owner, but the burden can move into lower house prices or higher rents. Those who can leave escape more of it. Those who cannot are left carrying more.

#### Misconception 1: "A government can always tax enough to repay"

> [!question] Predict  
> Detroit needed money in 2013. Why not simply raise tax rates?

> [!check]- Answer & Why  
> **Refute:** The city's own bankruptcy lawyers reported that it was already taxing property at or near every legal limit, with income tax rates among Michigan's highest. A research report found its property tax rates were the highest in the state. Still, property tax revenue projected for 2016 was only $90 million, against $240 million in 1995. At one stage of the housing crisis, about half of property taxes went unpaid.  
> [the detroit bankruptcy two years later idetroit free pressi +2](https://jonesday.com/ja/insights/2015/07/the-detroit-bankruptcy-two-years-later-idetroit-free-pressi)  
> **Repair:** The power to set a rate is not the power to collect any amount. Law can cap the rate, the base can move or lose value, and bills can go unpaid. There is a revenue-maximising rate, and pushing past it loses money.

Economists have estimated this directly. A study of four US cities found that Houston, New York and Philadelphia were near the peak of what their taxes could raise, while Minneapolis had room left. This work uses data from around and after the 1970s crisis, so it supports the mechanism without measuring New York's exact position in 1975. It also shows that not every city is near its peak. [nber](https://www.nber.org/digest/feb04/local-revenue-hills-evidence-four-us-cities)

#### Misconception 2: "Crises happen only when debt is enormous"

> [!question] Predict  
> If a government's debt is modest, is it safe from a crisis?

> [!check]- Answer & Why  
> **Refute:** Ashport owed $400 million and could not pay without a lender. Borrowville owed $4,000 million and needed no new loan. New York's danger came heavily from how much was **short-term** and had to be replaced again and again.
>
> **Repair:** Compare what is due now with the cash you can get now (liquidity). Then compare everything owed with the present value of future surpluses (solvency). The size of the debt alone answers neither question.

#### Where these tools reach their limits

- Solvency depends on **forecasts**. During a crisis, people can honestly disagree about whether a city is only illiquid.
- The spiral is not automatic. It is stronger when residents can move easily and the taxes buy little that they value. Taxes that fund valued services may keep people.
- Population loss is rarely the only cause. Detroit's state also cut the revenue it shared with the city. [en.wikipedia.com](https://en.wikipedia.com/wiki/Detroit_bankruptcy)
- This unit covers city governments. National governments differ in ways that later units take up.

### Contrasting Cases

#### New York, 1975: the loans stop

The base was weakening: about 600,000 jobs disappeared between 1969 and 1976, and some 800,000 people moved out during the 1970s. The sharp break came when borrowing stopped. [Wikipedia](https://en.wikipedia.org/wiki/1975_New_York_City_fiscal_crisis)

The rescue mostly bought time and forced change. The state advanced money. In November it froze repayment on $2.4 billion of short-term notes. In December the federal government agreed to provide short-term seasonal loans. Banks and city pension funds also agreed to swap notes for longer-term bonds issued by a state-created agency. The city's return to selling its own notes began only in 1979. [dl.tufts.edu](https://dl.tufts.edu/teiviewer/parent/2b88qp35j/chapter/c1)[wagner.nyu.edu](https://wagner.nyu.edu/files/faculty/publications/Forsythe_Debt_Management_in_NYC_ABFM_2008_Final.pdf)

New York had both problems: an immediate cash failure and a real budget gap underneath. Time alone would not have been enough.

#### Detroit, 2013: the base has eroded

Population fell from a peak of 1.8 million in 1950 to about 700,000. Forecasts without debt relief showed past obligations taking 43% of city revenue in 2013 and 65% by 2017. Services had badly decayed, including buses, emergency response and streetlights. [Detroit bankruptcy +2](https://en.wikipedia.org/wiki/Detroit_bankruptcy)

The city filed in July 2013. The court found it insolvent, and the final settlement removed about $7 billion of roughly $18 billion in debts. The $18 billion figure is disputed: at least one analysis argued it was substantially inflated. [Axios](https://www.axios.com/local/detroit/2023/07/18/bankruptcy-revisited-detroit-michigan-2013)[core](https://core.ac.uk/download/71363666.pdf)

#### Side by side, with a non-example

| Feature | New York 1975 | Detroit 2013 | Non-example: Millbrook (invented) |
| --- | --- | --- | --- |
| Situation | Depends on rolling over notes | Long erosion of base | Borrows each spring, repays after tax day |
| Immediate trigger | Lenders stop | Cash runs short | None |
| Deeper problem | Budget gaps, weakening base | Base cannot carry obligations | Only a timing gap |
| What helps | Time **and** budget change | Debt reduction **and** rebuilding | Routine borrowing |
| Crisis? | Yes | Yes | **No** |

Millbrook borrows short-term, but lenders readily lend and reliable taxes repay them. **Short-term borrowing alone is not a crisis.** The danger is needing a loan you may not get.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain the chain by which a higher tax rate can reduce a shrinking city's revenue.

> [!check]- Answer & Why  
> The higher rate raises the cost of staying. Some residents and firms leave, invest elsewhere or stop paying, and property may lose value. The base shrinks. Since $R = t \times B$, revenue falls if the base drops by a larger proportion than needed to offset the rate rise. Fixed costs then fall on fewer payers, which can start another round.

> [!question] 2. Discrimination  
> Classify each city.  
> (a) It could repay easily from future surpluses, but a large loan is due Friday and markets are closed.  
> (b) It has cash for two more years, but its future surpluses are worth half of what it owes.  
> (c) It owes a huge sum, little is due soon, and future surpluses comfortably exceed it.

> [!check]- Answer & Why  
> (a) **Illiquid but solvent.** The problem is timing.  
> (b) **Liquid for now but insolvent** unless something changes. Cash on hand can hide the problem.  
> (c) **Liquid and solvent,** on current forecasts. Size alone does not create a crisis.

> [!question] 3. Novel transfer  
> A town's main mine has closed. Its property tax base is $500 million and the rate is 2%. The council proposes 2.6% to cover pensions, promising 30% more revenue. Judge the claim. What is the break-even base, and what evidence would you ask for?

> [!check]- Answer & Why  
> The 30% gain assumes the base does not move. Current revenue is $0.02 \times 500 = 10$ million. Break-even is $10 / 0.026 \approx 385$ million, so a fall of more than about 23% makes the rise lose money. A smaller fall still cuts the promised gain.
>
> Ask for recent population and property price trends, unpaid tax bills, legal rate limits, how base responded to past increases and whether neighbouring towns tax less. Also ask how the base would have changed **without** the rise, since the mine closure would shrink it anyway.

> [!question] 4. Spiral link: short run, long run and asset prices  
> A city announces a permanent tax rise of $600 a year on each home, with no better services. At 5\%, $1 a year for 20 years is worth about $12.46 today. Counting 20 years, what may happen to a home's price now, who bears that, and what may follow later?

> [!check]- Answer & Why  
> Buyers count future tax bills now, so the price may fall by about $600 \times 12.46 \approx 7{,}500$ dollars if the burden is fully capitalised. The owner at the time of the announcement bears that loss, even by selling immediately. In the long run, lower values can shrink the assessed base, building and repairs may slow, and mobile households may leave.

### Retention Anchors

**Primitives**

- **Liquidity:** can you pay what is due now?
- **Solvency:** can future surpluses cover what you owe?
- **Rollover need:** debt due + interest − primary balance − spare cash.
- **Shrinking tax-base spiral:** exit shrinks the base, the response makes staying less attractive, and more leave.

**Causal edges**

- Much debt due soon → heavy dependence on lenders.
- Lenders stop + too little cash → missed payments or emergency rescue.
- Base shrinks + costs stay → budget gap.
- Higher rate → possible exit → smaller revenue gain, or a loss.

**Refuted**

- "A government can always tax enough." Rates have legal and behavioural limits.
- "Only enormous debt causes crises." Timing, cash and ability to pay matter.

**Next:** Argentina, Greece and the Japan puzzle carry these questions from cities to countries.
