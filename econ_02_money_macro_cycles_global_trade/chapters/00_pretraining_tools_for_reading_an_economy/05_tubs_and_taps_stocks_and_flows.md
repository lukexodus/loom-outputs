## Tubs and Taps: Stocks and Flows

### Advance Organizer

You already know how to separate a **level** from its **rate of change**. This unit applies that idea to money and goods across a whole economy.

In 1997, Thailand's central bank (the public institution in charge of the country's money) had promised to keep its currency, the baht, at a nearly fixed price in US dollars. To keep that promise, it spent heavily from its stockpile of dollars. On 2 July 1997 it gave up and let the price move.

To read an episode like that, you need two different questions:

- **How much is there right now?** For example, how many dollars are left.
- **How fast is it coming in or going out?** For example, how many dollars leave each month.

The same split sits underneath news about government borrowing, household saving and trade. The next unit uses it to record what people own and owe.

### Entry Prediction

Two terms first:

- A government's **budget deficit** is the amount by which its spending exceeds its revenue (mostly taxes) during a year.
- Government **debt** is the total amount it owes at a particular moment.

> [!question] Commit before reading on  
> The US federal deficit fell from about $1.08 trillion in 2012 to about $0.44 trillion in 2015. (These are government budget years, which run October to September.)
>
> Over 2013 to 2015, did federal debt **(a)** fall, **(b)** stay about the same, or **(c)** rise? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c) It rose every year.** The figures below are rounded and count debt owed to lenders outside the federal government's own accounts.
>
| Budget year | Deficit during the year | Debt at year end |
| --- | --- | --- |
| 2012 | $1.08 trillion | $11.3 trillion |
| 2013 | $0.68 trillion | $12.0 trillion |
| 2014 | $0.48 trillion | $12.8 trillion |
| 2015 | $0.44 trillion | $13.1 trillion |
>
> A smaller deficit still meant spending more than revenue. The government kept borrowing, only less than before. The yearly rise in debt does not exactly equal the deficit, for reasons covered under "boundary conditions" below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete stockpile

Picture a central bank defending a fixed currency price, as Thailand did. The numbers here are invented for illustration.

It starts with **$30 billion** in its stockpile. In month 1, $4 billion comes in and $9 billion goes out. So $5 billion more left than arrived, and $25 billion remains.

Think of a bathtub. The water in the tub is the stockpile. The tap adds dollars and the drain removes them.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Side view of a bathtub with a tap adding water, a drain removing water, and the water level marked as the stock.](Attachments/ch00_it05_v1.jpg)
*The level changes only as water enters or leaves.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

The mapping is this: **water level → amount held now; tap → amount coming in per month; drain → amount going out per month.**

The analogy has limits. A fuller tub is not automatically good: more dollars in a stockpile is a bigger cushion, but more debt means more owed. Also, a tap and drain ignore the water level, while people may rush to pull dollars out *because* they see the stockpile running low.

#### Step 2: The same story as a table and a chain

All figures are in billions of dollars.

| Month | Held at start | Coming in | Going out | In minus out | Held at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 30 | 4 | 9 | −5 | 25 |
| 2 | 25 | 3 | 10 | −7 | 18 |
| 3 | 18 | 5 | 7 | −2 | 16 |

```mermaid
flowchart LR
    A["Start: 30"] -->|"Month 1: 4 in, 9 out"| B["End month 1: 25"]
    B -->|"Month 2: 3 in, 10 out"| C["End month 2: 18"]
    C -->|"Month 3: 5 in, 7 out"| D["End month 3: 16"]
```

Boxes are amounts at a moment. Arrows are what happened between moments. Look at month 3: less went out than in month 2, yet the stockpile **still fell**.

#### Step 3: The general rule

- A **stock** is a quantity measured **at one moment**, such as "$25 billion at the end of month 1."
- A **flow** is a quantity measured **over a period**, such as "$9 billion during month 1."
- **Accumulation** is the building up (or running down) of a stock as flows add up period after period. The end of one period is the start of the next.

$$
\text{Stock at end} = \text{Stock at start} + \text{Inflow} - \text{Outflow}
$$

The quantity $\text{Inflow} - \text{Outflow}$ is called the **net flow**. Over three months:

$$
16 = 30 + (-5) + (-7) + (-2)
$$

This rule assumes that inflows and outflows are the only things changing the stock.

### Worked Example: From Deficits to Debt

An invented country, Verano, starts Year 1 owing **$200 billion**. Assume that it borrows to cover any deficit, uses any surplus to repay debt, and that nothing else changes the debt. A **surplus** means revenue exceeds spending.

**Step 1: Find the flow for Year 1.** Revenue is 50 and spending is 70, so the deficit is $70 - 50 = 20$. *Why:* the government paid out 20 more than it collected, and that money had to be borrowed.

**Step 2: Add the flow to the starting stock.** $200 + 20 = 220$. *Why:* the new borrowing is owed on top of what was already owed.

**Step 3: Carry the stock forward.** Year 2 starts at 220, not at 200. *Why:* a new year does not erase what is owed.

**Step 4: Repeat.**

| Year | Revenue | Spending | Deficit (flow) | Debt at end (stock) |
| --- | --- | --- | --- | --- |
| 1 | 50 | 70 | 20 | 220 |
| 2 | 55 | 67 | 12 | 232 |
| 3 | 60 | 65 | 5 | 237 |
| 4 | 66 | 63 | −3 (surplus of 3) | 234 |

**Step 5: Read the direction.** Debt rose in Years 1 to 3 although the deficit shrank each year. It fell only in Year 4, when there was a surplus.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" role="img" aria-label="Verano debt rises for three years while the deficit shrinks, then falls in the surplus year" font-family="sans-serif" font-size="12">  
<title>Verano: shrinking deficit, rising debt (svg_diagram)</title>  
<text x="10" y="16" fill="currentColor" font-size="14" font-weight="bold">Verano: shrinking deficit, rising debt (svg_diagram)</text>  
<text x="10" y="35" fill="currentColor">Debt: stock, billion dollars (axis starts at 190)</text>  
<line x1="60" y1="160" x2="585" y2="160" stroke="currentColor" stroke-width="1" />  
<polyline points="90,136 210,88 330,59 450,47 560,54" fill="none" stroke="`#d9822b`" stroke-width="3" />  
<g fill="`#d9822b`"><circle cx="90" cy="136" r="5" /><circle cx="210" cy="88" r="5" /><circle cx="330" cy="59" r="5" /><circle cx="450" cy="47" r="5" /><circle cx="560" cy="54" r="5" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="126">200</text><text x="210" y="78">220</text><text x="330" y="49">232</text><text x="450" y="37">237</text><text x="560" y="44">234</text><text x="90" y="176">Start</text><text x="210" y="176">End Y1</text><text x="330" y="176">End Y2</text><text x="450" y="176">End Y3</text><text x="560" y="176">End Y4</text></g>  
<text x="10" y="202" fill="currentColor">Deficit: flow, billion dollars per year</text>  
<line x1="60" y1="300" x2="585" y2="300" stroke="currentColor" stroke-width="1" />  
<g fill="`#4a90d9`"><rect x="120" y="220" width="60" height="80" /><rect x="240" y="252" width="60" height="48" /><rect x="360" y="280" width="60" height="20" /></g>  
<rect x="475" y="300" width="60" height="12" fill="`#2e9e6b`" />  
<g fill="currentColor" text-anchor="middle"><text x="150" y="214">20</text><text x="270" y="246">12</text><text x="390" y="274">5</text><text x="505" y="327">surplus 3</text><text x="150" y="350">Year 1</text><text x="270" y="350">Year 2</text><text x="390" y="350">Year 3</text><text x="505" y="350">Year 4</text></g>  
</svg>

Dots sit at **moments** (stocks). Bars sit **between** moments (flows).

### Your Turn: Faded Examples

**Income** is what you receive over a period. **Wealth** here means the savings you have built up, measured at a moment.

> [!question] Faded Example 1: Finish Mara's savings  
> Mara starts January with $2,000 saved. Nothing else changes her savings besides income and spending.
>
| Month | Start | Income | Spending | End |
| --- | --- | --- | --- | --- |
| Jan | 2,000 | 3,000 | 2,600 | 2,400 |
| Feb | 2,400 | 3,000 | 3,500 | ? |
| Mar | ? | 3,200 | 2,900 | ? |
>
> Fill in the blanks. Then label income and wealth as stock or flow.

> [!check]- Answer & Why  
> February ends at $2{,}400 + 3{,}000 - 3{,}500 = 1{,}900$. March starts at 1,900 because a stock carries forward. It ends at $1{,}900 + 3{,}200 - 2{,}900 = 2{,}200$.
>
> **Income is a flow** (dollars per month). **Wealth is a stock** (dollars on a date). February shows that wealth can fall even while income is arriving, because spending was larger.

> [!question] Faded Example 2: Work backward to a flow  
> A government's debt goes from $90 billion to $104 billion during a year. It repaid $6 billion of old debt that year. Nothing else changed the debt.
>
> How much did it newly borrow? Under the borrow-to-cover-the-gap assumption, what was its deficit?

> [!check]- Answer & Why  
> Write the rule with new borrowing $B$ unknown: $104 = 90 + B - 6$, so $B = 20$.
>
> The deficit is $104 - 90 = 14$ billion. Borrowing (20) is larger than the deficit (14) because 6 of it replaced debt that was repaid. The **change** in debt is what matches the deficit here.

### First-Principles Mechanism & Misconceptions

#### Why the rule works

A stock is what has been left behind by past flows. It changes when more enters than leaves, or more leaves than enters. So the sign of the net flow sets the **direction**, and its size sets the **speed**.

| Net flow into the stock | What the stock does |
| --- | --- |
| Positive and growing | Rises faster |
| Positive but shrinking | Still rises, more slowly |
| Zero | Stays the same |
| Negative | Falls |

For government debt, a deficit is a positive net flow into the "owed" tub.

#### Misconception 1: "Deficit and debt mean the same thing"

> [!question] Predict  
> Government A has a deficit of $80 billion this year and debt of $100 billion. Government B has a deficit of $5 billion and debt of $900 billion. Which **owes** more? Which **added** more this year?

> [!check]- Answer & Why  
> **Refute:** B owes far more (900 against 100), but A added far more this year (80 against 5). One word could not answer both questions.
>
> **Repair:** A deficit is this period's flow. Debt is the accumulated stock.

#### Misconception 2: "Shrinking the deficit shrinks the debt"

> [!question] Predict  
> Debt is $400 billion at the start of the year. Last year's deficit was $50 billion, and this year's is $30 billion. What is the debt at the end of this year? Assume nothing else changes it.

> [!check]- Answer & Why  
> **Refute:** It is $400 + 30 = 430$ billion. The tempting answer, 380, subtracts the $20 billion improvement from the debt. That improvement is a slowdown in filling, not draining.
>
> **Repair:** A smaller deficit slows debt growth. Under these assumptions, only a surplus reduces debt.

#### Boundary conditions

**Values can change without a flow.** Suppose a government owes 1 billion US dollars but counts its debt in pesos. The **exchange rate** is the price of one currency in another. At 50 pesos per dollar, the debt is 50 billion pesos. At 60 pesos per dollar, it is 60 billion pesos. It rose by 10 billion pesos with no new borrowing. This matters greatly in currency crises.

The fuller rule is:

$$
\text{Stock at end} = \text{Stock at start} + \text{Inflow} - \text{Outflow} + \text{Change in value}
$$

**Reported deficits may not capture every borrowing need.** A government might also borrow to add to its cash on hand or to lend to students, in ways the deficit figure does not fully count. This is why the US table did not match exactly.

**Same arithmetic does not mean same situation.** The rule applies to households and governments alike. It does *not* show that they have the same ways of handling debt. That is a separate question for later.

### Contrasting Cases

To classify something, ask two questions. **Is it a quantity that can pile up or move from place to place?** If so, **is it measured at a moment or over a period?**

| Case | Type | Why |
| --- | --- | --- |
| A retiree's $500,000 of savings today | Stock | Amount held at a moment |
| A new doctor's $15,000 monthly pay | Flow | Amount received per month |
| A country's dollar stockpile on 1 July | Stock | Amount held on a date |
| A country's trade deficit for 2025 | Flow | Imports minus exports over a year |
| **Non-example:** 60 pesos per dollar | Neither | It is a price, not a pile of pesos or dollars |

The first two rows show that high income does not guarantee high wealth. The new doctor may have saved very little so far.

A **trade deficit** means a country bought more from abroad (imports) than it sold abroad (exports) during a period. The word "deficit" alone does not show an economic loss, because the buyers received goods and services in return. Whether it creates trouble depends partly on how it is paid for, which needs tools from later units.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Write the rule linking a stock to its flows. Then explain in one or two sentences how debt can rise while the deficit falls.

> [!check]- Answer & Why  
> End stock = start stock + inflow − outflow (plus any change in value). A falling deficit that is still above zero still adds to debt, only by less each period.

> [!question] 2. Discrimination  
> Label each as stock, flow or neither:  
> (a) a government's debt on 30 June, (b) its deficit last year, (c) a country's imports in March, (d) a family's savings on 31 December, (e) the price of a loaf of bread.

> [!check]- Answer & Why  
> (a) **Stock**, measured on a date. (b) **Flow**, built up over a year. (c) **Flow**, counted over a month. (d) **Stock**, held at a moment. (e) **Neither**: a price may be quoted at a moment, but it is not an accumulated quantity of anything.

> [!question] 3. Novel transfer  
> A central bank holds $24 billion. Each month $5 billion comes in and $9 billion goes out. After 2 months, new rules cut the outflow to $7 billion per month.
>
> (a) How much is left 3 months after the new rules begin? (b) Did the rules stop the drain? (c) If these flows continue, how many more months until the stockpile is empty?

> [!check]- Answer & Why  
> (a) After 2 months: $24 - 2(4) = 16$. After 3 more: $16 - 3(2) = 10$ billion.
>
> (b) **No.** Outflow still exceeds inflow by 2 per month, so the rules only slowed the drain.
>
> (c) $10 / 2 = 5$ months. In a real crisis, flows may not stay constant. Fear of an empty stockpile can speed up withdrawals.

> [!question] 4. Spiral link: level and rate of change  
> A graph of government debt over time is still rising but getting flatter. Assuming only borrowing and repayment change the debt, what is happening to the deficit?

> [!check]- Answer & Why  
> The deficit is **positive but shrinking**. Debt is the level. The deficit is its rate of change, which shows up as the slope. An upward slope means debt is being added, and a flatter slope means less is added each period.

### Retention Anchors

**Primitives**

- **Stock:** how much, at a moment.
- **Flow:** how much, over a period.
- **Accumulation:** flows building up or running down a stock over time.

**Causal edges**

- Inflow greater than outflow → stock rises.
- Outflow greater than inflow → stock falls.
- Deficit covered by borrowing → debt rises.
- Smaller but positive deficit → debt rises more slowly.
- Price of a currency moves → value of a foreign-currency debt can change without new borrowing.

**Refuted misconceptions**

- ~~Deficit and debt are the same.~~ One is a flow, the other a stock.
- ~~A shrinking deficit shrinks the debt.~~ Debt keeps growing while the deficit is above zero, other things equal.
- ~~Any "deficit" is proof of a loss.~~ First ask what flowed in each direction.
