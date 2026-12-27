## IMF Programs: Financing Versus Adjustment

### Advance Organizer

You have seen a country run short of foreign currency, and debt fears feed on themselves. This unit asks what happens next, when the government calls the International Monetary Fund (IMF), an institution owned by its member countries that lends to members in external payment trouble.

Three ideas carry over:

- **Multiplier and paradox of thrift:** one party's spending is another's income, so a spending cut can lower total output by more than the cut itself.
- **Sri Lanka 2022:** when foreign-exchange reserves run out, a country struggles to pay for both imports and foreign debt.
- **Euro crisis and UK gilts:** fear can raise borrowing costs or force asset sales, which makes the feared outcome more likely.

**Problem solved:** given a country that cannot pay its bills in foreign currency, you will be able to lay out who provides money, who cuts spending, who takes losses, and what each choice does to output and the debt ratio.

> [!question] Entry Prediction  
> A government's debt equals 100% of GDP (the value of a year's output). To reassure lenders, it cuts spending sharply. One year later, is its debt-to-GDP ratio **certainly lower**, or **could it be higher**? Name the mechanism before opening the answer.

> [!check]- Answer & Why  
> **It could be higher.** The cut can reduce the amount borrowed, but it can also shrink GDP, the bottom of the fraction. A weaker economy also pays less tax, which cancels part of the saving. The result depends on how large these effects are.

### Concrete-to-Abstract Model

#### A grounded case: Sri Lanka

In April 2022, Sri Lanka suspended payments on much of its foreign debt. In March 2023, the IMF's Executive Board approved a 48-month arrangement worth about US$3 billion. [imf](https://www.imf.org/en/News/Articles/2023/03/20/pr2379-imf-executive-board-approves-under-the-new-eff-arrangement-for-sri-lanka)

The money did not come alone. Approval required official bilateral creditors (other governments that had lent to Sri Lanka) to give assurances of debt relief or financing. The program also included restoring debt sustainability, partly through restructuring the debt, and reforms such as energy prices that recover costs. [imf](https://www.imf.org/en/news/articles/2023/03/21/tr032123-transcript-of-sri-lanka-press-briefing)[imf](https://www.imf.org/en/News/Articles/2023/03/21/tr032123-transcript-of-sri-lanka-press-briefing)

This episode contains the three new ideas of the unit.

| New term | Plain meaning |
| --- | --- |
| **IMF lending** | Foreign currency lent to a member country, usually in instalments called **tranches**, to be repaid later |
| **Conditionality** | Policy commitments the borrower agrees to in order to get and keep receiving the loan |
| **Debt restructuring** | Changing the terms of existing debt so the borrower pays less, later, or at a lower interest rate |

On lending, the IMF's main lending account charges market-based interest rates, while some poorer members can borrow on cheaper terms. On conditions, the Board reviews programs periodically to check whether they are on track or need adjusting. A country that misses its commitments may see the next tranche delayed or stopped. [imf](https://imf.org/en/About/Factsheets/IMF-Lending)[imf](https://www.imf.org/en/about/factsheets/sheets/2023/imf-conditionality/index.md)

#### Four ways to deal with the hole

A crisis country has a **foreign-currency gap**: the payments due exceed what it can earn or take from reserves.

```mermaid
flowchart TD
    G["Foreign-currency gap"] --> F["New financing"]
    G --> A["Adjustment"]
    G --> R["Debt restructuring"]
    A --> S["Spending restraint"]
    A --> D["Currency depreciation"]
    F --> F1["Buys time but must be repaid"]
    S --> S1["Imports fall and output can fall"]
    D --> D1["Imports cost more and foreign debt weighs more"]
    R --> R1["Payments shrink or move and creditors lose"]
```

**Adjustment** means changing the economy so that it spends less foreign currency or earns more.

| Choice | Effect on output soon | Effect on debt-to-GDP ratio | Main cost or risk |
| --- | --- | --- | --- |
| New financing | Softens the fall, compared with having no loan | Rises if the loan adds to debt; unchanged at first if it only replaces old debt | Repayment later |
| Spending restraint | Usually lowers it | Can fall or rise | Lost income and jobs |
| Depreciation | Can help exports after a delay; can hurt through heavier debts | Foreign-currency debt rises in local-money terms | Inflation, balance-sheet damage |
| Restructuring | Allows less severe cuts, but losses at banks can restrict credit | Falls if the amount owed is cut | Loss of lender trust |

#### The invariant

For any period:

$$
\text{Gap}=\text{New financing}+\text{Adjustment}+\text{Debt relief}
$$

The gap has to be closed somehow. If one term gets smaller, the others must get larger. Without a loan or relief, adjustment has to do all the work, often through an abrupt collapse in imports.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: closing the gap

The following country, K, is invented, and its numbers are chosen for easy arithmetic. Amounts are in billions of US dollars for one year.

**Step 1: add the payments due.** Imports are 18 and foreign debt payments are 6, for a total of 24.  
*Why:* both need foreign currency, so they compete for the same supply.

**Step 2: add what is available.** Export and other earnings are 15 and usable reserves are 1, for a total of 16.  
*Why:* reserves kept back as a minimum safety buffer are not counted as usable.

**Step 3: find the gap.**

$$
24-16=8
$$

**Step 4: allocate it.**

| Source of closure | Amount |
| --- | --- |
| First-year IMF tranche | 1 |
| Other official lenders | 2 |
| Creditors postpone payments | 3 |
| Adjustment (fewer imports or more earnings) | 2 |
| **Total** | **8** |

*Why this matters:* the IMF supplies only 1 of the 8. Its program can still matter more than that number suggests, if its conditions persuade others to lend or grant relief. That persuasion is not guaranteed.

#### Worked Example B: austerity and the debt ratio

**Austerity** means raising taxes or cutting spending to shrink a budget deficit. It is the government budget lever you met earlier, pulled to reduce demand.

K starts with GDP of 100 and debt of 100, both now in local-money units. The interest rate is 5%, prices are flat, and the **primary balance** (revenue minus spending, excluding interest) is zero.

**With no policy change**, debt becomes 105 and GDP stays at 100, so the ratio is **105%**.

Now K cuts spending by 4. Assume a multiplier of 1.5 and that each 1 unit of lost output loses 0.25 units of tax.

**Step 1: output.** It falls by $1.5\times4=6$, to 94.  
*Why:* the cut removes income, and the people who lose it then spend less.

**Step 2: primary balance.** Tax revenue falls by $0.25\times6=1.5$, so the balance improves by $4-1.5=2.5$.  
*Why:* a government's cuts reduce its own tax base. This is one reason a government is not like a household, whose cutbacks barely affect its own salary.

**Step 3: debt.**

$$
100+5-2.5=102.5
$$

**Step 4: ratio.**

$$
\frac{102.5}{94}\approx109.0\%
$$

Debt is lower than it would have been (102.5 instead of 105), yet the **ratio is higher** (109.0% instead of 105%).

```mermaid
flowchart LR
    C["Spending cut"] --> B["Less new borrowing"]
    C --> Y["Lower output"]
    Y --> T["Lower tax revenue"]
    T -->|"offsets part of"| B
    B -->|"pushes down"| R["Debt-to-GDP ratio"]
    Y -->|"pushes up"| R
```

#### The second year, and why assumptions matter

Keep the spending cut in place for a second year.

| Path | Year 2 debt | Year 2 GDP | Ratio |
| --- | --- | --- | --- |
| No cut | 110.25 | 100 | 110.3% |
| Cut, output fully recovers | $102.5\times1.05-4=103.6$ | 100 | 103.6% |
| Cut, output stays low | $102.5\times1.05-2.5=105.1$ | 94 | 111.8% |

The same cut can leave the ratio lower or higher than doing nothing. Much depends on whether output comes back.

With a multiplier of 0.5 instead, year 1 gives GDP of 98, debt of 101.5 and a ratio of about 103.6%, which is **below** 105%.

> [!question] Faded Step: restructuring, then depreciation  
> Start from the high-multiplier year 1: debt 102.5 and GDP 94.
>
> 1. Creditors cancel 20 units of debt. What is the new ratio?
> 2. Then half of the remaining debt turns out to be in foreign currency, and the currency depreciates so that each foreign unit costs 20% more local money. Hold GDP in local money at 94. What is the ratio now?

> [!check]- Answer & Why
>
> 1. Debt is $102.5-20=82.5$, so the ratio is $82.5/94\approx87.8\%$. Cancelling debt lowers the top of the fraction directly.
> 2. The foreign part is $41.25\times1.2=49.5$. Total debt is $41.25+49.5=90.75$, so the ratio is $90.75/94\approx96.5\%$. Depreciation took back much of the relief, because the government's taxes are in local money while part of its debt is not.
>
> Holding GDP fixed isolates this one effect. In a real episode, GDP and prices would also move.

#### Misconception repair 1: "An IMF loan is a gift that removes the debt problem"

It is a loan. For Sri Lanka's type of arrangement, repayment periods run from 4.5 to 10 years. Borrowing to get through this year adds a claim that must be paid later. [imf](https://www.imf.org/en/News/Articles/2023/03/21/tr032123-transcript-of-sri-lanka-press-briefing)

What the loan can do is buy time. That helps a lot if the country is **illiquid** (able to pay eventually, but short of cash now). If the debt is **unsustainable** (unlikely to be repaid under realistic policies), more lending alone postpones the problem. The IMF's own policy holds that lending into unsustainable public debt would fail to restore the country's external position unless steps are taken to make the debt sustainable. That is why restructuring can be part of a program. [imf](https://www.imf.org/-/media/files/publications/pp/2024/english/ppea2024053.pdf)

#### Misconception repair 2: "Austerity always lowers the debt ratio quickly"

Example B shows why "always" and "quickly" are wrong. Evidence from the euro-area crisis period points the same way. An IMF research paper by Blanchard and Leigh found that larger planned budget tightening in advanced economies went with weaker growth than forecast, suggesting multipliers had been underestimated. The pattern was strongest early in the crisis and weakened later. A later study of 2013–2018 EU forecasts concluded that forecasters were by then overestimating multipliers. [imf](https://www.imf.org/en/publications/wp/issues/2016/12/31/growth-forecast-errors-and-fiscal-multipliers-40200/index.md)[link.springer.com](https://link.springer.com/content/pdf/10.1007/s10290-021-00428-z.pdf)

So multiplier size depends on conditions. It tends to be larger when there is much unused capacity and no interest-rate cut or depreciation offsets the lost demand. It tends to be smaller when those offsets work.

The case for restraint still has force. A government that cannot borrow must close its deficit somehow, and a believable plan may lower the **risk premium** (the extra interest lenders demand for danger). The open question is usually how fast, and with what financing and relief.

#### The other levers have costs too

- **Depreciation** shifts spending toward home goods and helps exporters. It also raises import prices and makes foreign-currency debts heavier. Argentina in 2001 lacked this lever while its one-to-one dollar peg held, so pressure fell on wages, prices, jobs and output until the arrangement broke.
- **Restructuring** can hit domestic banks that hold government bonds. Their losses reduce bank capital, which limits their ability to make new loans. New lending creates deposits, so weaker lending also slows money growth.
- **A smaller trade deficit** is not automatically a success. A deficit is not in itself a loss, and one that shrinks because people can no longer afford imports reflects hardship. The danger is relying on foreign funds that can suddenly stop.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Two countries make spending cuts of the same size relative to GDP. After one year, the debt ratio falls in one and rises in the other. Explain how this can happen, using at least two causes.

> [!check]- Answer & Why  
> A strong answer traces both parts of the fraction:
>
> - **Multiplier:** where it is larger, GDP falls more, shrinking the bottom of the fraction.
> - **Tax response:** where revenue falls sharply with output, less of the cut becomes reduced borrowing.
> - **Offsets:** lower interest rates or higher exports in one country can protect output.
> - **Starting debt:** with a high ratio, a given percentage fall in GDP raises the ratio by more points.
> - **Borrowing costs and currency:** a change in the risk premium or exchange rate alters interest payments or the value of foreign-currency debt.

> [!question] New application: Country M  
> Country M exports copper, and the copper price has collapsed. This year, in billions of dollars, imports are 30 and foreign debt payments are 10. Export earnings are 26 and usable reserves are 2.
>
> The IMF offers a tranche of 2, other governments lend 3, and creditors move 4 of this year's payments to later years without cancelling any debt.
>
> 1. How much adjustment is still needed? How much would be needed with none of the three forms of help?
> 2. A minister says, "The IMF has solved our debt problem." Respond.
> 3. Give one way depreciation helps M and one way it hurts.

> [!check]- Answer & Why
>
> 1. The gap is $(30+10)-(26+2)=12$. Adjustment is $12-2-3-4=3$. With no help it is 12, assuming M still intends to make all its payments. The alternative would be to miss some of them, which is default.
> 2. The problem has been eased, not removed. The 5 in new loans must be repaid, and the 4 postponed is still owed. Debt has not been cancelled. Future tranches also depend on meeting the conditions. If copper stays cheap, the gap can return.
> 3. It can make imports less attractive and improve returns to exporting. It also raises the local-money cost of foreign debt and imported necessities. The export gain may be slow or small, especially if copper is priced in dollars and mines cannot expand output quickly.

### Retention Anchors

**Core primitives**

- **IMF lending** is repayable foreign currency, usually released in tranches.
- **Conditionality** links that money to policy commitments and reviews.
- **Debt restructuring** changes what is paid, when, or at what interest rate.

**Causal edges**

- Gap = new financing + adjustment + debt relief.
- Spending cut → less borrowing, but also possibly lower output → the ratio can move either way.
- Depreciation → possible export gain, along with higher inflation and heavier foreign-currency debt.
- Debt relief → smaller burden, but losses for creditors and possibly for domestic banks.

**Boundary conditions**

- A loan can bridge a cash shortage. By itself it does not repair unsustainable debt.
- Postponing payments helps cash flow now but does not lower the face value of debt.
- The worked numbers are illustrations. Real results depend on multipliers, interest rates, exchange rates, and whether output recovers.
