## Diagnose a Budget's Politics, Unaided

### Advance Organizer

**Goal.** Given a budget summary you have never seen, you will say who gains and who pays (now and later), which lines are politically locked, and where pressure for future deficits sits.

**What you bring:**

- **Reading a budget:** revenue is money coming in, spending is money going out, and the deficit is this year's gap between them.
- **Deficit bias and hidden spending:** governments lean toward borrowing, and some costs are arranged so they don't show in the headline figure.
- **Incidence call:** the person who legally sends a tax to the government is often not the person who ends up poorer.

**When to use this.** Use it on any budget speech, subsidy plan or "fully funded" programme that announces who benefits and says little about who pays.

**A case to hold in mind.** In the United States, a 1997 law set up automatic cuts to doctors' Medicare fees when total spending on them grew too fast. On paper, that saved money. In practice, Congress passed temporary laws 17 times between 2003 and 2014 to stop the cuts, and in 2015 it repealed the formula. A saving written into law is not the same as a saving that happens. [data.issuelab.org](https://data.issuelab.org/resources/30063/30063.pdf)[medicareresources](https://medicareresources.org/?p=1012)

> [!question] Entry Prediction  
> Countries A and B each announce a deficit of 30 billion. B has also just signed a road contract paying a builder 8 billion a year for 20 years, starting next year. It has also promised some firms a 5-year tax break worth about 3 billion a year, starting next year.
>
> Have the two governments committed the same amount? Decide before opening.

> [!check]- Answer & Why  
> No. B has committed about $8 \times 20 = 160$ billion in payments and about $3 \times 5 = 15$ billion in lost tax, roughly 175 billion in all (simple sums, not present values). None of it appears in this year's deficit, because no money moves this year.
>
> The naive step is to read the headline deficit as the full list of promises. It is only **this year's gap**.

---

### Conceptual Why + Worked Example

#### Idea 1: The beneficiary–payer map

A **beneficiary–payer map** is a table that asks of every budget item: *who gains, who pays, and when?*

It works because every unit of spending is covered by someone. Taxpayers cover it now. If it is borrowed, someone covers it later through higher taxes, lower spending on other things, or higher prices. Borrowing often leaves open **which** later group that will be.

```mermaid
flowchart LR
    T["Taxes collected now: 200"] --> S["Spending this year: 230"]
    B["Borrowing now: 30"] --> S
    S --> G["People who gain now"]
    B --> L["Later payers, often not yet chosen"]
    C["Signed road contract: 6 a year for 15 years"] -.->|"not in this year's deficit"| L
    H["Tax holiday: about 4 a year"] -.->|"not in this year's deficit"| L
```

Solid arrows are inside this year's accounts. Dotted arrows are promises that sit outside them. The numbers come from the worked example below.

#### Idea 2: Commitment credibility

**Commitment credibility** is how likely a promise is to be kept when the day to keep it arrives. The promise may be to spend, tax, cut or stop.

Ask four questions:

| Question | Makes the promise stronger | Makes it weaker |
| --- | --- | --- |
| What happens if nobody acts? | The promise carries itself out | Someone must pass a new law to keep it |
| How hard is it to undo? | Many people can block a change | One decree or simple vote undoes it |
| Who loses when it is kept? | Losers are scattered or unaware | Losers are organised, or feel it sharply |
| What is the record? | Kept before, and an independent watchdog is checking | Postponed or rewritten before |

No single answer settles it. The Medicare cuts would have happened if nobody acted, yet doctors were organised and an ordinary law could stop the cuts.

A higher legal rank helps but does not guarantee anything. In 2016 Brazil wrote into its constitution a rule that limited federal spending growth (excluding interest) to inflation for 20 years. The limit was breached several times to allow more spending, and in 2023 a new framework replaced it, passed as a supplementary law, which needs far fewer votes than a constitutional amendment. [## 1. The New Proposed Rule Under Alternative Growth and Revenue Scenarios +2](https://www.imf.org/-/media/files/publications/cr/2023/english/1braea2023002.pdf.md)

#### The five-step procedure

1. **List** every commitment, including those outside the headline.
2. **Map** who gains and who pays, using economic incidence rather than legal labels.
3. **Lock-rate** each line:
   - **Locked:** continues automatically by standing law or contract.
   - **Sticky:** can legally change, but organised or visible losers make it hard.
   - **Open:** can realistically be changed at the yearly budget vote.
4. **Test** every future promise for credibility.
5. **Locate** the pressure, and say what evidence would change your call.

#### Worked example: Republic of Tarsia

All figures are invented, in billions.

**Revenue 200:** income tax 110, sales tax 80, and a new "employer-paid" payroll levy 10.  
**Spending 230:** pensions 70, public salaries 60, fuel subsidy 30, interest 20, roads and bridges 20, defence and other 30.  
**Headline deficit: 30.**

**Notes in the summary:**

- Pensions are tied by law to wages and grow 7% a year. Revenue grows 5% a year.
- The government has signed to pay 6 a year for 15 years for an expressway, starting next year.
- Electronics exporters get a 5-year tax holiday from next year, costing about 4 a year.
- The fuel subsidy "will end in year 3", just after an election. It has been postponed twice.

**Step 1: List.** Add the expressway and the tax holiday.  
*Why:* they cost nothing this year but bind later years. The expressway totals 90. In present value at 5% that is about 62, smaller than 90 but far from zero.

**Step 2: Map.**

| Item | Who gains | Who pays | Lock |
| --- | --- | --- | --- |
| Pensions 70 | Retirees now | Taxpayers now; a growing bill for later ones | Locked |
| Interest 20 | Lenders, repaid for money that funded earlier spending | Taxpayers | Locked |
| Salaries 60 | Public staff, users of their services | Taxpayers | Sticky |
| Fuel subsidy 30 | Fuel buyers, mostly in proportion to fuel used | Taxpayers now or later | Sticky |
| Roads and bridges 20 | Particular districts and builders | Taxpayers nationwide | Open for new projects |
| Defence and other 30 | Mostly the broad public | Taxpayers | Mixed |
| Expressway (0 this year) | Builder, later road users | Later taxpayers | Locked |
| Tax holiday (0 this year) | Exporters' owners, perhaps their workers | Others, later | Sticky once granted |

*Why the roads line matters:* it has the Bridge to Nowhere pattern. A few places gain a lot, while each national taxpayer pays too little to fight it.

*Why salaries are only "sticky":* they are voted each year, but cutting them provokes an organised group. A legal label does not tell you how politically locked a line is.

**The levy needs an incidence call.** Suppose workers' supply elasticity is 0.2 and employers' demand elasticity is 0.8 in size. The less responsive side bears more:

$$
\text{workers' share}=\frac{0.8}{0.2+0.8}=80\%
$$

So about 8 of the 10 falls on workers, mainly through slower wage growth, and about 2 on employers. "Employer-paid" describes who sends the money.

**Steps 3 and 4: Lock and test.** The lock ratings are in the table. Now the future promises:

- **Expressway payments: high credibility.** A signed contract is costly to break.
- **End of fuel subsidy: low.** Drivers would feel it at once, a decision is needed near an election, and it has slipped twice.
- **Tax holiday ending: low to medium.** Exporters will lobby hard for an extension.

**Step 5: Locate the pressure.** After five years:

$$
\text{pensions}=70(1.07)^5\approx 98.2,\qquad \text{revenue}=200(1.05)^5\approx 255.3
$$

Pensions rise from 35% of revenue to about 38.5%, up 3.5 percentage points. This revenue figure ignores the tax holiday, so the squeeze is slightly understated.

**Verdict.** The pressure sits in (a) locked pensions outgrowing revenue, (b) expressway payments missing from today's deficit, and (c) any forecast that counts the fuel saving. A call on (c) would change if the government began paying a cash transfer to affected households and then raised fuel prices on schedule.

---

### Faded Example

**Republic of Veld** (billions). Revenue 150, spending 165, headline deficit 15.

Spending: civil-service pensions 30, health 40, army 25, farm support 12, interest 8, other 50.

- Farm support is paid **per hectare**, voted yearly, and "will end in two years". Farmers are organised and decide several close districts.
- A temporary income tax cut worth 6 a year is written to expire just after next year's election.
- A state-owned hospital company has borrowed to build. The government has signed to pay its loan instalments of 2.5 a year for 10 years.
- Pensions grow 8% a year and revenue 4%.

> [!question] Fill the gaps
>
> 1. **List:** The headline misses a firm commitment totalling ____.
> 2. **Map:** Farm support is paid to farmers, but over time much of the gain likely goes to ____, because ____.
> 3. **Test:** The end of farm support has ____ credibility, and the tax cut's expiry has ____ credibility, because ____.
> 4. **Locate:** In five years pensions move from ____% of revenue to ____%.

> [!check]- Answer & Why
>
> 1. **25** ($2.5 \times 10$). The borrowing sits in a separate company, but the government has signed to repay it. Where the debt is recorded does not change who pays.
> 2. **Landowners.** A payment per hectare makes each hectare worth more, so rents and land prices tend to rise (capitalisation). A farmer who rents may keep little of it.
> 3. **Low** and **low.** Ending support hits an organised group with electoral weight. Letting the cut expire raises people's tax bills, which they will notice. Expiry happens if nobody acts, but that default is weak protection when an ordinary vote can extend the cut.
> 4. $30/150 = 20\%$ today. In year five, $30(1.08)^5 \approx 44.1$ and $150(1.04)^5 \approx 182.5$, giving about **24.2%**.

---

### Boundary Conditions & Failure Modes

| Where it can break | What to do |
| --- | --- |
| **Borrowed money is not labelled.** You cannot say pensions, rather than roads, were "the borrowed part". | Record borrowing against the budget as a whole. |
| **Elasticities are unknown.** | Give a direction or a range, and state your assumption. |
| **The summary is silent** on contracts or unpaid bills. | Write "not disclosed", not "zero". Look for audit or fiscal watchdog reports. |
| **A crisis arrives.** Lines that looked locked can be cut, and firm rules suspended. | Treat lock ratings as judgments about current politics, not laws of nature. |
| **Later payers also gain.** A durable bridge serves the people still paying for it. | Do not call all borrowing unfair. Check whether later payers get something. |
| **You want a verdict on whether the debt can be carried.** | This procedure locates pressure. It does not settle that question by itself. |

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted problem: Republic of Kalo  
> Figures are in billions. Revenue 90, spending 104. A law caps the deficit at 15, and the budget counts spending only when cash is paid.
>
> Spending: teacher salaries 28 (three-year union contract), pensions 24 (set by law), interest 9, electricity subsidy 15 (renewed yearly by decree), new stadium 4 (in the budget committee chair's district), other 24.
>
> Notes: Bills of 7 for work completed this year will be paid next January. The official plan shows the deficit falling to 2 next year, mainly because the electricity subsidy ends. The richest fifth of households use 35% of the subsidised power, and all the subsidy goes to households. Pensions grow 9% a year and revenue 6%.
>
> Name who gains and pays, what is locked, and where the pressure sits. Include the pension share in four years.

> [!check]- Answer & Why  
> **List.** The headline deficit is $104 - 90 = 14$, just under the cap. Adding the delayed bills gives **21**. The rule is met only because of when cash moves.
>
> **Map.**
>
> - Teachers and pupils, retirees, and lenders gain from their lines. Taxpayers pay now, and borrowing passes part of the total to later payers.
> - The richest fifth gets about $0.35 \times 15 = 5.25$ of the power subsidy.
> - The stadium's gains are concentrated in one district, with the cost spread nationally.
> - Contractors carry a cost now by waiting. Taxpayers pay the 7 next year.
>
> **Lock.** Pensions and interest are locked. Salaries are locked for the contract period and sticky afterwards. The subsidy is sticky: a decree can end it, but households would feel the price rise at once. A new stadium is legally open, though the chair's interest protects it.
>
> **Test.** The plan to end the subsidy has low credibility. It is easy to renew and unpopular to stop.
>
> **Locate.** If the subsidy stays, most of the promised improvement disappears, and the 7 in delayed bills lands next year. Pensions go from $24/90 \approx 26.7\%$ of revenue to $33.9/113.6 \approx 29.8\%$.
>
> **What would change the call:** the subsidy is actually cut, with support already in place for poorer households.

> [!question] Transfer: a national battery plan  
> A minister says: "Our plan raises money and costs nothing."
>
> - A new tariff (a tax on imports) of $20 applies to each imported battery, which costs $100 on the world market. Importers pay it.
> - This year buyers purchase 10 million batteries: 6 million imported and 4 million home-made.
> - New plants will get a $10 tax credit per battery, with no cap or end date. None are open yet.
> - By year four, new plants add 4 million batteries. Purchases stay at 10 million.
> - Both measures are promised to end "once the industry is competitive".
>
> Assume the world price does not change and home-made batteries sell for the same price as imports. Diagnose the plan.

> [!check]- Answer & Why  
> **Who pays.** The price rises to $120, so buyers bear the tariff even though importers send the money. They pay an extra $20 \times 10 = 200$ million dollars a year.
>
> **Who gains now.** The government collects $20 \times 6 = 120$ million. Existing producers take in $20 \times 4 = 80$ million more. That 80 passes from buyers to producers **without appearing in the budget**. It is extra sales money, not necessarily all profit.
>
> **Year four.** Imports fall to 2 million, so tariff revenue falls to 40 million. The tax credit costs $10 \times 4 = 40$ million. The net gain to the budget goes from 120 million to **zero**, while buyers still pay an extra 200 million.
>
> **Lock and credibility.** The end promise is weak. "Competitive" has no measure or date, so nothing happens by default, and the producers who would lose have every reason to argue they are not ready. Expect both measures to become sticky.
>
> **Pressure.** It sits in a shrinking tariff take and an uncapped credit that grows with output. This diagnosis does not decide whether the industry is worth building. It shows that "costs nothing" is false.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Paid by employers", "paid by importers" | Make an incidence call |
| "Over 15 years", "a state company will borrow" | Add it to your list of commitments |
| "Temporary", "will be phased out" | Run the four credibility questions |
| Large gains in one place, national funding | Check for concentrated benefits and diffuse costs |
| A line growing faster than revenue | Compound both and compare shares |

**Invariants**

- Every unit of spending is covered by someone, now or later.
- The headline deficit measures one year's recorded gap. It is not the list of everything promised.
- A promise is only as strong as the willingness to keep it when keeping it hurts.

**Common error traps**

- Treating the legal taxpayer as the person who bears the tax.
- Treating a yearly vote as proof that a line is easy to cut.
- Counting a scheduled saving as money already saved.
- Recording zero for something the summary simply does not mention.

**One-line routine:** List, map, lock-rate, test, locate.
