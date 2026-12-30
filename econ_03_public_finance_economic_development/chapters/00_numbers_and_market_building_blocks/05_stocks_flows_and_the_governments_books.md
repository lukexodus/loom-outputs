## Stocks, Flows, and the Government's Books

**Two refreshers.** A formula is a short sentence in symbols, and a label like $D_t$ means "D in year $t$" (ch00.it02). Peso amounts from different years are *nominal*, meaning not adjusted for price changes, unless stated otherwise (ch00.it04).

### Advance Organizer

"Deficit cut!" and "Debt hits record high!" can both be true about the same government in the same year. This unit shows why.

A government's **books** are its records of money coming in, going out, and still owed. You need to read them before you can judge whether a budget can keep going. You already know how to measure an economy's total income (GDP). Now you will track one player inside it, the government.

> [!question] Entry Prediction  
> The city of San Isidro (made up for this example) owes **₱100 million** on 1 January of Year 1.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Money collected | ₱80M | ₱90M |
| Money paid out | ₱100M | ₱100M |
>
> The mayor announces, "We cut our shortfall in half!" What does the city owe at the end of Year 2?
>
> **A)** ₱50M **B)** ₱60M **C)** ₱110M **D)** ₱130M

> [!check]- Answer & Why  
> **D) ₱130M.** Year 1 falls short by ₱20M, so the city owes ₱120M. Year 2 falls short by another ₱10M, so it owes ₱130M.
>
> - **A** cuts the debt in half, but what was halved is the yearly shortfall.
> - **B** subtracts both shortfalls from the debt. A shortfall adds to what is owed.
> - **C** forgets that Year 1's borrowing is still owed in Year 2.

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: the city's cash

Five words do all the work here.

- **Revenue** is money the government receives and does *not* have to pay back, such as taxes and fees.
- **Spending** is money it pays out for things like salaries, roads, aid, and **interest** (the charge for borrowing).
- A **deficit** is spending minus revenue over a period, when spending is larger.
- A **surplus** is the reverse: revenue is larger than spending.
- **Debt** is the total amount still owed on a particular date.

Borrowed money is **not revenue**, because it must be paid back. Repaying the borrowed amount is **not spending** in these books. Borrowing and repaying change the debt directly. The *interest* on a loan does count as spending.

#### 2. Representational: the same story in pictures

| (₱ millions) | Year 1 | Year 2 |
| --- | --- | --- |
| Debt on 1 January | 100 | 120 |
| Spending | 100 | 100 |
| Revenue | 80 | 90 |
| Deficit | 20 | 10 |
| **Debt on 31 December** | **120** | **130** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300" role="img" aria-label="Debt rises from 100 to 120 to 130 while the yearly deficit falls from 20 to 10">  
<title>Debt keeps rising while the deficit halves (svg_diagram)</title>  
<text x="300" y="22" text-anchor="middle" font-size="15" fill="currentColor">Debt keeps rising while the deficit halves (svg_diagram)</text>  
<line x1="40" y1="250" x2="560" y2="250" stroke="currentColor" stroke-width="1" />  
<rect x="80" y="100" width="90" height="150" fill="`#4a78b5`" />  
<rect x="255" y="100" width="90" height="150" fill="`#4a78b5`" />  
<rect x="255" y="70" width="90" height="30" fill="`#e08a2e`" />  
<rect x="430" y="70" width="90" height="180" fill="`#4a78b5`" />  
<rect x="430" y="55" width="90" height="15" fill="`#e08a2e`" />  
<text x="125" y="92" text-anchor="middle" font-size="14" fill="currentColor">100</text>  
<text x="300" y="62" text-anchor="middle" font-size="14" fill="currentColor">120</text>  
<text x="475" y="47" text-anchor="middle" font-size="14" fill="currentColor">130</text>  
<text x="352" y="90" font-size="13" fill="currentColor">+20 deficit</text>  
<text x="527" y="67" font-size="13" fill="currentColor">+10</text>  
<text x="125" y="270" text-anchor="middle" font-size="13" fill="currentColor">Start of Year 1</text>  
<text x="300" y="270" text-anchor="middle" font-size="13" fill="currentColor">End of Year 1</text>  
<text x="475" y="270" text-anchor="middle" font-size="13" fill="currentColor">End of Year 2</text>  
<text x="300" y="292" text-anchor="middle" font-size="12" fill="currentColor">₱ millions. Orange = what that year added.</text>  
</svg>

The orange piece gets smaller, but the whole bar still gets taller.

#### 3. The key distinction: stock vs. flow

- A **flow** is measured *over a stretch of time*: pesos **per year** or per month.
- A **stock** is measured *at one instant*: pesos **as of a date**.

A quick test is to freeze the clock. If the quantity is still there to count, it is a stock.

| Flow (per period) | Stock (at a date) |
| --- | --- |
| Revenue, spending | Debt |
| Deficit, surplus | Cash in the treasury |
| Water pouring from a tap | Water in a tank |

```mermaid
flowchart LR
    S["FLOW: spending this year<br/>(includes interest)"] --> G["FLOW: deficit or surplus<br/>spending minus revenue"]
    R["FLOW: revenue this year"] --> G
    G -->|"deficit fills it"| D[("STOCK: debt owed<br/>on a date")]
    G -->|"surplus can drain it"| D
    D -->|"more debt, more interest"| S
```

#### 4. Abstract: the invariant rule

Let $D_t$ be debt at the end of year $t$, $S_t$ spending during that year, and $R_t$ revenue during that year. In **simple books**, where nothing else touches the debt:

$$
D_t = D_{t-1} + (S_t - R_t)
$$

Rearranged, it says that the change in the stock equals the flow:

$$
D_t - D_{t-1} = S_t - R_t
$$

Plug-in check for Year 2: $130 = 120 + (100 - 90)$.

### Complete Worked Example: letting interest in

San Isidro pays **5% interest** on whatever it owed on 1 January. To keep the arithmetic simple, money borrowed during a year starts costing interest the next year.

| Step (₱ millions) | Year 1 | Year 2 | Why this step |
| --- | --- | --- | --- |
| Debt on 1 January | 100 | 120 | Last year's ending stock carries over |
| Interest at 5% | 5 | 6 | The stock sets the interest bill |
| Other spending | 95 | 94 | Salaries, roads, services |
| Total spending | 100 | 100 | Interest is spending too |
| Revenue | 80 | 90 | Only money not owed back |
| Deficit | 20 | 10 | Spending minus revenue |
| Debt on 31 December | 120 | 130 | Old stock plus this year's gap |

Notice the loop. The city trimmed other spending by ₱1M, but its interest bill grew by ₱1M, so total spending did not move. All of the deficit's improvement came from higher revenue.

### Faded Examples

> [!question] Faded Step 1: Year 3  
> The city starts with ₱130M owed. Other spending is ₱93.5M and revenue is ₱100M. Find the interest, the deficit, and the ending debt.

> [!check]- Answer & Why  
> Interest is $0.05 \times 130 = 6.5$. Total spending is $93.5 + 6.5 = 100$. The deficit is $100 - 100 = 0$, so debt stays at **₱130M**.
>
> A zero deficit (a **balanced budget**) stops the debt from growing. It repays nothing.

> [!question] Faded Step 2: Year 4  
> Year 4 is the same as Year 3, except that revenue is ₱110M. What happens?

> [!check]- Answer & Why  
> Spending is still ₱100M, so there is a surplus of ₱10M. If the city uses it to repay lenders, debt falls to $130 - 10 =$ **₱120M**.
>
> In simple books, only a surplus brings the debt down. If the city kept the ₱10M as cash, it would still owe ₱130M.

### First-Principles Mechanism & Misconceptions

**Why does this work?** A bill has to be paid from somewhere. If this year's revenue is not enough, the government uses cash saved earlier or borrows. In simple books it borrows, and that promise to repay stays on record until something removes it. A flow starts again from zero each year, while a stock carries the past forward.

#### Misconception 1: "Halving the deficit halves the debt"

> [!question] Predict  
> A country owes ₱500 billion. Its yearly deficit falls from ₱60 billion to ₱30 billion. What does it owe after the year with the smaller deficit?

> [!check]- Answer, Refutation & Repair  
> **₱530 billion.**
>
> **Refute:** ₱250 billion would require repaying ₱280 billion of the ₱530 billion that would otherwise be owed. A smaller deficit repays nothing.
>
> **Repair:** The deficit is the *speed* at which debt rises. Halving it slows the rise but does not reverse it.
>
> Picture a tank with the tap turned down halfway: the water still rises. The picture breaks in one place. A fuller tank does not open its own tap, but more debt raises the interest bill, which can widen later deficits.

**A real case: the Philippine national government.**

- The deficit shrank 6.32% in 2023, to ₱1.51 trillion from ₱1.61 trillion. Yet debt ended 2023 at a then-record ₱14.62 trillion, ₱1.2 trillion higher than a year before. [pressreader](https://www.pressreader.com/philippines/the-philippine-star/20240301/281870123386074)[pressreader](https://www.pressreader.com/philippines/business-world/20240201/281483576268686)
- In 2025, the deficit widened to ₱1.58 trillion from ₱1.51 trillion in 2024. [bworldonline](https://www.bworldonline.com/?p=734009)
- Debt at the end of 2025 was up ₱1.66 trillion from ₱16.05 trillion a year earlier. [gmanetwork](https://www.gmanetwork.com/news/money/economy/975224/ph-ends-2025-with-record-17-71-trillion-debt/story)

| ₱ trillion (nominal) | Deficit during year (flow) | Debt on 31 Dec (stock) | Change in debt |
| --- | --- | --- | --- |
| 2022 | 1.61 | 13.42 | (not shown) |
| 2023 | 1.51 | 14.62 | +1.20 |
| 2024 | 1.51 | 16.05 | +1.43 |
| 2025 | 1.58 | 17.71 | +1.66 |

Look closely: the last column never exactly matches the deficit. Real books are not simple books.

#### Boundary conditions: what else moves debt

The fuller rule is:

$$
\text{debt at end} = \text{debt at start} + \text{deficit} + \text{other changes}
$$

A surplus counts as a negative deficit, and "other changes" can be positive or negative.

| Other change | Effect on debt | Example |
| --- | --- | --- |
| Borrow extra and hold the cash | Up | Borrowing ahead of next year's bills |
| Use saved cash to cover a gap | Rises by less than the deficit | No new loan needed for that part |
| Exchange rate moves | Up or down | US$100M owed at ₱55 per dollar, then ₱58, adds ₱300M |
| Lenders cancel part of the debt | Down | Greece, below |

#### Misconception 2: "Deficit and debt mean the same thing"

> [!question] Predict  
> A finance minister says, "Our deficit is now zero, so the country is free of debt." Is that right?

> [!check]- Answer, Refutation & Repair  
> **No.**
>
> **Refute:** San Isidro had a zero deficit in Year 3 and still owed ₱130M.
>
> **Repair:** Ask two separate questions. "How big was this year's gap?" asks about the deficit, a flow. "How much is owed today?" asks about the debt, a stock. A country can have a small deficit with a huge debt, or a large deficit with a small debt.

### Contrasting Cases

| Case | Gap during the year | Debt | Lesson |
| --- | --- | --- | --- |
| Philippines, 2023 | Deficit, smaller than before | Rose | A shrinking deficit still adds |
| San Isidro, Year 4 | Surplus, used to repay | Fell | Repaying lowers the stock |
| Greece, 2012 | Still a deficit | Fell | Lenders wrote off part |
| **Non-example:** new ₱20M loan repays an old ₱20M loan | No effect on the gap | Unchanged | Swapping loans is neither revenue nor spending |

**Greece in numbers.** In a severe debt crisis, the government's debt fell from €355 billion in 2011 to €303 billion the next year after losses were imposed on lenders. The write-off reduced the debt by about €106 billion. Debt fell by much less than that, about €52 billion, so other items must have added roughly €54 billion back. [greekreporter](https://greekreporter.com/?p=80937)[iemed](https://www.iemed.org/?p=30110)

#### A further trap: the size of the debt vs. its weight

**Debt-to-GDP** is debt as a share of one year's GDP. It compares what is owed with the size of the economy.

- In the Philippines, this ratio improved to 60.2% in 2023 from 60.9%, even though the peso debt rose. [gmanetwork](https://www.gmanetwork.com/news/money/economy/895993/philippines-ended-2023-with-p14-62-t-debt-treasury/story/)
- In 2025, the *deficit* as a share of GDP improved to 5.63% from 5.70%, but the *debt* share rose to 63.2% from 60.7%. [business.inquirer.net](https://business.inquirer.net/577136/2025-budget-deficit-exceeds-target-at-p1-58t)[bworldonline](https://www.bworldonline.com/?p=728276)

> [!question] Predict  
> "Austerity" means cutting spending or raising taxes to shrink a deficit. Does a smaller deficit guarantee a lower debt-to-GDP ratio?

> [!check]- Answer & Why  
> **No.** A smaller deficit still raises the top of the fraction, and the bottom can move too.
>
> Made-up numbers: debt of 150 on GDP of 100 is 150%. A reduced deficit of 6 makes debt 156. If GDP shrinks to 96, the ratio is $156 / 96 = 162.5\%$.
>
> In Greece's crisis, the ratio kept climbing even though the deficit had been cut substantially, as GDP declined. How much spending cuts *themselves* move GDP is a separate question that this arithmetic cannot settle. [iemed](https://www.iemed.org/?p=30110)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two sentences and without looking back, explain why a shrinking deficit still adds to debt.

> [!check]- Answer & Why  
> Any deficit, however small, means spending exceeded revenue, and in simple books the difference is borrowed. That borrowing is added to everything already owed, so debt falls only if something removes some of it.
>
> A good answer separates the *size of this year's addition* from the *total*.

> [!question] 2. Discrimination  
> Label each as a stock or a flow: (a) taxes collected in 2025, (b) amount owed on 30 June, (c) interest paid this year, (d) cash in the treasury tonight. Then say whether a new loan is revenue.

> [!check]- Answer & Why  
> (a) Flow. (b) Stock. (c) Flow. (d) Stock. The test is whether it is measured over a period or at an instant.
>
> A new loan is **not revenue**, because it must be repaid. Counting it as revenue would make deficits seem to vanish simply by borrowing.

> [!question] 3. Novel transfer  
> A province owes ₱800M. In Year 1 it collects ₱400M and spends ₱460M. In Year 2 it collects ₱440M and spends ₱470M. Also in Year 2, the peso cost of each dollar rises by ₱2, and the province owes US$2M (already counted in its debt). Nothing else changes. A headline says, "Province halves deficit." What does it owe now?

> [!check]- Answer & Why
>
> - Year 1: deficit ₱60M, so debt is ₱860M.
> - Year 2: deficit ₱30M, so debt is ₱890M.
> - Exchange rate: $2\text{M} \times 2 = 4\text{M}$ pesos more, so debt is **₱894M**.
>
> The headline is true about the flow. The stock still rose by ₱94M, ₱4M of it with no spending at all.

> [!question] 4. Spiral link (ch00.it02: rearranging a formula)  
> In simple books, a town owes ₱250M and plans to spend ₱90M this year. What revenue does it need to end the year owing ₱240M?

> [!check]- Answer & Why  
> Solve $D_t = D_{t-1} + S_t - R_t$ for revenue:
>
> $$
> R_t = D_{t-1} + S_t - D_t = 250 + 90 - 240 = 100
> $$
>
> It needs **₱100M**. Check: a ₱10M surplus lowers ₱250M to ₱240M. Revenue must exceed spending because the goal is to shrink the stock.

### Retention Anchors

**Primitives**

- **Flow:** measured over a period (revenue, spending, deficit, surplus).
- **Stock:** measured at a date (debt, cash).
- **Deficit:** spending minus revenue. **Debt:** total still owed.

**Causal edges**

- Deficit → adds to debt
- Surplus used to repay → lowers debt
- More debt → more interest spending, other things unchanged
- Exchange rates, cash holdings, and write-offs → can move debt apart from the deficit

**Refuted**

- ✗ Half the deficit means half the debt. ✓ It means debt grows more slowly (in simple books, half as much is added).
- ✗ Deficit and debt are the same. ✓ One is a flow and the other a stock.
- ✗ A smaller deficit guarantees a lighter debt. ✓ Weight also depends on GDP.

**Next (ch00.it06):** who buys, who sells, and at what price, in numbers.
