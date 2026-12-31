## Wreck 3: The Toll Road That Came Back

### Advance Organizer

Wreck 1 showed a model that was precise but not necessarily right. This wreck puts such a model under **concrete and asphalt**, with borrowed money and a government contract on top. It answers one question: **when a privately financed public project fails, who actually pays?**

Such a project can be arranged as a **public-private partnership (PPP)**: a long-term deal in which a private firm delivers something the public uses. That working definition is all you need here.

Two refreshers:

- **Valuing a stream of cash:** discount each year's cash back to today, then add the results.
- **Lenders and owners:** lenders hold a fixed promised claim and are paid first. Owners get whatever is left.

> [!question] Entry Prediction  
> A private company agrees to pay for, build and run a new toll road, and to keep the tolls. Far fewer cars show up than expected. Who can lose money?  
> **A.** Only the company's owners  
> **B.** The owners and the lenders  
> **C.** The owners, the lenders and possibly taxpayers

> [!check]- Answer & Why  
> **C.** Owners lose first, and lenders lose if the cash cannot cover the loan payments. Taxpayers can lose too if the contract, or a later political decision, makes the government pay. "Private company" tells you who *runs* the road. The contract tells you who *absorbs the losses*.

### Intuition to Formalism

#### The concrete picture

One form of PPP is the **concession contract**: the government grants a company the right to build and operate an asset for a fixed number of years, and to earn money from it. The contract also says what happens if things go wrong.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![A wide, mostly empty toll plaza on a new road with a few cars, next to a busier free highway.](Attachments/ch01_it05_v1.jpg)
*Built for a forecast crowd, stuck where it stands when the crowd does not come.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

In the picture, the **plaza sized for forecast** traffic and the **thin actual traffic** are the gap between plan and reality. The **free road alongside** gives drivers a way to avoid paying. And the **road cannot be moved** somewhere with more drivers.

**Traffic demand forecast risk** is the chance that the number of paying users differs badly from the number the deal was built on.

#### The real case: Madrid's radial toll roads

Spain awarded the R-3 and R-5 toll roads into Madrid in 1999, and they opened in 2004. By 2012, roads planned for 35,000 vehicles a day were getting 10,000. The company owed 660 million euros to banks, 340 million to builders and 400 million to residents whose land had been taken for the road. [phys](https://phys.org/news/2012-10-spain-highways-bankruptcy.html)

The forecast was not the only problem. These roads competed directly with free high-speed highways and extensive public transport, and the 2008 economic crisis also cut demand. Land also cost more than planned. [oa.upm.es](https://oa.upm.es/86393/3/86393.pdf)

The government then had to step back in. It approved a state-owned firm to manage nine bankrupt toll motorways. Spain's contracts carried a clause that committed the government to pay the concession company for capital costs such as land and construction if the concession ended early. As reported in 2026, the state had paid 1,684 million euros across the nine roads, a figure that was still provisional. [Seittsa set to take on management of bankrupt Spanish motorways +2](https://worldhighways.com/wh8/news/seittsa-set-take-management-bankrupt-spanish-motorways)

#### The representational picture

The project company is usually a separate firm created for this one road. Its loans are typically **non-recourse**: lenders can claim only that company's cash and assets, not the wider wealth of the firms that own it.

The two dotted arrows are the ones a hopeful reader skips. They matter only on failure, which is exactly when money is scarce.

#### Worked example: an invented road, "Ring Road North"

All money is in millions of dollars unless stated. Tax is ignored to keep the focus on who bears the loss.

The road costs 600 to build: 480 borrowed at 6% and 120 from owners. The loan requires **35 a year** for 30 years. The toll is $5 per car, running costs are 13 a year, and the required return for valuing the road is 8%.

**Step 1: value the forecast (40,000 cars a day).**  
Toll revenue is 40,000 × $5 × 365 = 73. Subtract 13 to get 60 a year. The 30 yearly discount factors at 8% add to 11.26 (a spreadsheet `SUM` of 30 rows). So the value is 60 × 11.26 = **676**, and the net present value is 676 − 600 = **+76**.  
*Why:* this is the case that gets the deal signed.

**Step 2: change only the traffic (20,000 cars a day).**  
*Why:* a one-input swing shows how much of the answer rests on the forecast.

| Per year | Forecast | Actual |
| --- | --- | --- |
| Cars per day | 40,000 | 20,000 |
| Toll revenue | 73 | 36.5 |
| Running costs | 13 | 13 |
| Cash available | 60 | 23.5 |
| Promised to lenders | 35 | 35 |
| Left for owners | 25 | **0** |
| Unpaid to lenders | 0 | **11.5** |
| Value of the road at the start | 676 | 265 |

Traffic fell by 50%, but available cash fell by about 61%. *Why:* mowing, lighting, repairs and staff cost much the same on a half-empty road. The loan payment does not shrink either.

**Step 3: follow the lenders.**  
The company can pay at most 23.5 of each 35, about 67%. It defaults, meaning it fails to pay what it promised.  
*Why:* a promise to pay does not create the cash to pay.

**Step 4: apply the contract.**  
Suppose the concession ends after year 5. The clause says the state pays 70% of the build cost not yet written off. Spreading 600 evenly over 30 years leaves 600 × 25/30 = 500, so the state pays 0.7 × 500 = **350**. Lenders are by now owed about 510, because unpaid interest has piled up.  
*Why:* the clause, not the public or private label, decides this number.

**Step 5: count each loss.**

- **Owners** lose their 120.
- **Lenders** receive 350 against 510 owed, so they are 160 short.
- **The state** pays 350 and gets back a road whose remaining 25 years are worth 23.5 × 10.67 ≈ 251. Its net cost is about **99**.

*Why:* the state did receive something, so its cost is the payment minus the value of what came back.

#### Your turn: the faded example

> [!question] Harbour Tunnel  
> Forecast: 20,000 cars a day at $5. Running costs are 6.5 a year. The promised loan payment is 22 a year.  
> **Done for you:** forecast revenue is 36.5, cash is 30, and owners get 8.  
> Actual traffic is 12,000 cars a day. The company later fails while owing lenders 300. The state must pay 240 and receives the tunnel. The remaining discount factors add to 10.  
> **Find:** (1) actual yearly cash and the shortfall to lenders, (2) the lenders' loss at termination, (3) the state's net cost.

> [!check]- Answer & Why
>
> 1. Revenue is 12,000 × $5 × 365 = 21.9. Cash is 21.9 − 6.5 = **15.4**. The shortfall is 22 − 15.4 = **6.6** a year, and owners get nothing because they are last in line.
> 2. Lenders are owed 300 and receive 240, so they lose **60**.
> 3. The tunnel is worth 15.4 × 10 = 154. The state's net cost is 240 − 154 = **86**. Subtracting the value matters because the state gets an asset, though one worth less than it paid.

#### The invariant rule

In each year:

$$
\text{Tolls} - \text{Running costs} = \text{Paid to lenders} + \text{Left for owners}
$$

If the left side is smaller than the lenders' promised payment, owners get nothing and lenders are short. If the government then pays:

$$
\text{Public net cost} = \text{Payment made} - \text{Value of what it gets back}
$$

**A contract can decide who takes a loss, and in what order. It cannot make the loss disappear.**

### First-Principles Mechanism & Misconceptions

#### Why the wreck happens

1. **The forecast drives the value.** A model can report 676 to the nearest million while the 40,000 cars underneath it are a guess. This is Wreck 1's false precision again.
2. **Optimism can win contracts.** When firms compete, the one with the rosiest forecast can often offer the most attractive terms. Studies of toll road forecasts, notably Robert Bain's work, have found that early traffic often falls well short of prediction.
3. **The asset is stuck.** A road cannot be shipped to a busier city.
4. **Heavy borrowing turns disappointment into default.** Borrowing at 6% looked cheaper than using owners' money. But had the yearly payment been 20 instead of 35, the same half-empty road (23.5 of cash) would have disappointed its owners without going bankrupt. Cheap debt is not safe debt.

#### Misconception check

> [!question] Predict  
> A minister says: "A private operator has signed. Taxpayers now carry none of this project's risk." What would you need to read before agreeing?

> [!check]- Answer & Why  
> **Refute:** signing with a private operator does not by itself move all the risk. Spain's roads were privately run, yet the state still paid.  
> **Repair:** read what the government owes if the concession ends early, any promised minimum income, any public loans or land-cost support, and any fixed fees. A promise that comes due only when things go wrong may not look like government debt on signing day, but it can still become a real bill on the **public balance sheet** (what a government owns and owes).

A **public rescue of a private project** means public money or public takeover steps in when the private arrangement cannot carry on. It can be required by the contract, as above. It can also be chosen later because closing a road, tunnel or rail line is politically unacceptable.

**Boundary:** a financial failure does not prove the road was useless to society. A 2021 study of R-3 and R-5 argued that the project still delivered significant benefits to society despite the financial losses, much of it from a free ring road built as part of the deal. "Did it repay its investors?" and "Was it worth having?" are separate questions. [academia](https://www.academia.edu/58484653/Bankrupt_PPPs_Is_it_really_so_bad_Case_study_of_R_3_and_R_5_toll_motorways_in_Spain)

### Contrasting Cases

| Case | What happened or what the contract says | Who carries the traffic risk | Lesson |
| --- | --- | --- | --- |
| **Madrid radials** (new roads) | Traffic fell short, companies went bankrupt, state took over and paid | Owners, lenders **and** the public | Transfer was only partial |
| **Indiana Toll Road** (lease of an existing road) | Private operator paid the state about $3.8 billion up front in 2006, went bankrupt in 2014, and the lease was sold to a new investor | Mainly private owners and lenders | Risk transfer **can** work |
| **Fixed-fee road** (hypothetical) | State pays a set yearly fee whenever the road is open, whatever the traffic | The public, from the first day | A private builder does not mean private demand risk |
| **Non-example:** a slow but solvent road (hypothetical) | Traffic is 10% below forecast and loan payments are still met | Owners earn less | A missed forecast is not automatically a wreck |

The key difference between the first two rows is not whether the operator went bankrupt, since both did. It is **where the loss was allowed to travel**.

### Exit Check

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Explain the chain from an optimistic traffic forecast to a government bill.

> [!check]- Answer & Why  
> The optimistic forecast justifies the value and the size of the loan. Traffic falls short while running costs and loan payments barely change. Owners' cash disappears first, then lenders go unpaid and the company fails. The government pays if the contract requires it or if it decides the service must be rescued. The last link is **conditional**: failure alone does not create a public bill.

> [!question] 2. Discrimination  
> **Contract X:** the state pays a company 50 a year whenever its tunnel is open. There are no tolls.  
> **Contract Y:** the company keeps the tolls, and the state owes nothing if it fails.  
> Where does traffic risk sit in each?

> [!check]- Answer & Why  
> In **X** it sits with the public, which pays 50 even if the tunnel is empty. The company still has other risks, such as keeping the tunnel open. In **Y** it sits with owners first and lenders next. A political rescue is still possible in Y, but the contract does not require one.

> [!question] 3. New deal  
> A firm runs an airport terminal. Forecast revenue is 60 a year. Actual revenue is 28. Running costs are 10 and the loan payment is 25. The government guarantees that the firm's revenue will be at least 40. No one is bankrupt. Is the public carrying risk, and how much this year?

> [!check]- Answer & Why  
> **Yes, 12 this year** (40 − 28). The firm then has 40 − 10 = 30, pays lenders 25 and leaves 5 for owners. The calm surface exists *because* of the public payment. Without it, cash would be 18 and lenders would be 7 short. Owners still suffer, since they expected 60 − 10 − 25 = 25. A rescue clause can cost money without any bankruptcy headline.

> [!question] 4. Spiral link  
> In Ring Road North, why can lenders lose money even though they are paid before owners? And why does a value of "676" not protect them?

> [!check]- Answer & Why  
> Being first in line sets the **order** of payment, not the **amount** of cash. After owners receive zero, only 23.5 exists against a promise of 35. The 676 is an output computed from an assumed 40,000 cars. More decimal places would add no evidence that those cars exist.

### Retention Anchors

**Primitives**

- **Concession contract:** the right to build, run and earn from an asset for a set period, plus rules for failure.
- **Traffic demand forecast risk:** paying users may differ badly from the number the deal assumed.
- **Non-recourse loan:** lenders can claim the project company only.
- **Public rescue:** public money or takeover when the private arrangement cannot carry on.

**Causal chain**

Optimistic forecast → high value and heavy loan → thin traffic → owners wiped out → lenders unpaid → contract or politics → possible public bill

**Refuted**

- "A private operator means zero taxpayer risk." Read the failure clauses and guarantees.
- "Paid first means paid in full." Order cannot create cash.
- "A precise value is an accurate value." It is only as good as its inputs.
