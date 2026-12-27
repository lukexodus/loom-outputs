## From Flows to Fragility: The Foreign Asset Position

*Nerida, Lago, Sela and Orrin are invented countries with invented numbers. Figures for real countries are cited.*

### Advance Organizer

At the end of 2000, Argentina's government debt was just under 50 percent of GDP, which did not look especially large. Most of it was owed in dollars. The ratio went from 63 percent at end-2001 to about 135 percent at end-2002. The size of a debt alone did not show how fragile it was. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063808/ch003.xml)[elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063594/ch05.xml)

The ledger recorded what happened **during** a period. This unit asks what a country owns and owes **at a point in time**, and how easily that could turn into trouble.

**Two refreshers**

- **Stocks and flows:** a flow is the water running through the tap over a period, and a stock is the water in the tub at one moment.
- **Balance-of-payments ledger:** a current-account deficit is financed by borrowing from foreigners or selling them assets, and a surplus adds to claims on them.

**Words you need**

| Word | Plain meaning |
| --- | --- |
| Resident | A person, firm or government based in the country |
| Share | A slice of ownership in a business, with no fixed repayment |
| Bond | A tradable IOU with set repayments |
| Foreign currency | Another economy's money, such as dollars for Nerida, which uses crowns |

> [!question] Entry Prediction  
> Nerida's residents own $20 billion of foreign shares. They owe foreigners $30 billion in dollar bonds. Foreigners also own Nerida factories worth 100 billion crowns.
>
> All year, the current account is exactly zero, with no new lending or borrowing. But the price of one dollar rises from 10 crowns to 15.
>
> Does Nerida's overall position with the rest of the world (a) stay the same, (b) improve, or (c) worsen? Commit before opening.

> [!check]- Answer & Why  
> **(c) It worsens.** The foreign shares are worth more crowns, but so are the dollar debts, and the dollar debts are larger. The full calculation is below.

### Intuition to Formalism

#### Start with one family

A family owns shares worth 100 and owes 60. Its net worth is 40.

The share price then falls, and the shares are now worth 70. The family bought nothing, sold nothing and borrowed nothing, yet its net worth is now 10.

**Net worth can change without any new transaction.** A country's foreign position works the same way in this respect.

#### Concept 1: Net international investment position

The **net international investment position (NIIP)** is what a country's residents own in financial claims on the rest of the world, minus what they owe to it.

$$
\text{NIIP}=\text{foreign assets}-\text{foreign liabilities}
$$

It is a **stock**. A positive number means a net creditor, and a negative number means a net debtor. "Liabilities" here include foreign-owned shares and businesses, not only loans.

#### Worked example: Nerida's quiet year

| Item (billion crowns) | Dollar costs 10 | Dollar costs 15 |
| --- | --- | --- |
| Foreign shares owned ($20bn) | 200 | 300 |
| Dollar bonds owed ($30bn) | 300 | 450 |
| Foreign-owned factories (set in crowns) | 100 | 100 |
| **NIIP** | **−200** | **−250** |

1. **Convert everything into one money.** You cannot subtract dollars from crowns.
2. **Revalue only what is fixed in dollars.** The factory value is held at 100 crowns, to isolate the currency effect.
3. **Subtract liabilities from assets.** At the start, $200-(300+100)=-200$. At the end, $300-(450+100)=-250$.
4. **Compare with the economy's size.** If GDP stays at 1,000 billion crowns, the NIIP moves from −20% to −25% of GDP, a fall of 5 percentage points.

A shortcut for the currency effect alone:

$$
\Delta\text{NIIP}=(\text{dollar assets}-\text{dollar liabilities})\times\Delta(\text{price of a dollar})
$$

Here $\Delta$ means "change in", so $(20-30)\times 5=-50$ billion crowns.

> [!question] Checkpoint: your turn  
> Change one thing. Nerida's foreign shares are worth $45 billion instead of $20 billion. Find the change in NIIP when the dollar goes from 10 to 15 crowns.

> [!check]- Answer & Why  
> Net dollar holdings are $45-30=+15$ billion dollars. The change is $15\times 5=+75$ billion crowns, so the position **improves**.
>
> The same price move helps or hurts depending on whether dollar assets or dollar liabilities are larger.

#### Concept 2: Valuation effects

A **valuation effect** is a change in the value of assets or liabilities a country already has. It can come from market prices (shares, bonds) or from the price of one money in another.

```mermaid
flowchart TD
    A["NIIP at start of period (stock)"] --> E["NIIP at end of period (stock)"]
    B["New net lending or borrowing (flow)"] --> E
    C["Valuation effects: market prices and currency prices"] --> E
    D["Other changes, such as a debt written off"] --> E
    E --> F["Fragility check"]
    F --> G["Which values can move?"]
    F --> H["Which money is owed?"]
    F --> I["When is it due?"]
```

The rule that always holds:

$$
\text{NIIP}_{end}=\text{NIIP}_{start}+\text{net new lending}+\text{valuation effects}+\text{other changes}
$$

Net new borrowing counts as negative lending. In the ledger, net new lending mirrors the current-account balance, apart from small items and measurement gaps. Official statisticians likewise attribute position changes to transactions, valuation changes, and other volume changes. [fred.stlouisfed.org](https://fred.stlouisfed.org/series/IIPUSNETIQ)

#### A real quarter: United States, July to September 2026

The US position was –$23.18 trillion at the end of the third quarter, against –$22.43 trillion three months earlier. That is a fall of about $757 billion. [bea](https://www.bea.gov/data/intl-trade-investment/international-transactions)

Measured net borrowing through financial transactions was $491.9 billion. By my subtraction, about $265 billion of the fall was **not** new borrowing. [bea](https://bea.gov/news/2026/us-international-transactions-and-investment-position-3rd-quarter-2026)

> [!question] Faded example: what did market prices do?  
> In that quarter, price changes lowered US foreign assets by $366.2 billion and lowered US liabilities by $539.5 billion.  
> [bea](https://bea.gov/news/2026/us-international-transactions-and-investment-position-3rd-quarter-2026)  
> Step 1: Net effect = change in assets − change in liabilities = ?  
> Step 2: Did price changes help or hurt the net position?

> [!check]- Answer & Why  
> $(-366.2)-(-539.5)=+173.3$ billion dollars. Price changes **helped**, because what the US owes lost more value than what it owns.
>
> The position still fell, so the other items more than offset this gain. Always check both sides of the balance sheet, and do not assume all valuation effects point the same way.

### First-Principles Mechanism & Misconceptions

#### Why the position moves without trade

The NIIP records what claims are worth **now**, not what was originally paid for them. Anything that reprices an existing claim therefore moves it.

**Misconception 1: "A country's foreign position changes only through trade."**

- **Predict:** someone holding this view expects Nerida's zero-current-account year to leave its NIIP at −200.
- **Refute:** it ended at −250.
- **Repair:** the current account is one source of change. Valuation effects and other changes are the others. (The current account also includes more than trade, such as investment income.)

A related trap is "a trade deficit is simply a loss." A deficit lets residents use more than they produce, financed from abroad. Whether that pays off depends partly on the use of the funds, such as productive equipment or spending that leaves no future income.

#### Concept 3: Foreign-currency external debt

**External debt** is debt that residents owe to non-residents. Foreign-owned shares are liabilities, but they are not debt, because they promise no fixed repayment.

**Foreign-currency external debt** is external debt that must be paid in another economy's money.

|  | Owed to non-residents | Owed to residents |
| --- | --- | --- |
| **In foreign currency** | Foreign-currency external debt | Foreign-currency debt, not external |
| **In local currency** | External debt in local currency | Ordinary domestic debt |

Why does the currency matter? Suppose a borrower earns crowns and owes dollars:

$$
\text{burden in crowns}=\text{dollars owed}\times\text{crown price of a dollar}
$$

If the dollar becomes dearer, the burden grows even though no new money was borrowed.

#### The Argentina episode

Argentina had held its money at one peso per US dollar. About 90 percent of its public debt in 1996–99 was in foreign currency. [imf](https://www.imf.org/external/np/ieo/2004/arg/eng/pdf/report.pdf)

The government declared a partial default in December 2001. The one-for-one arrangement ended in early 2002, and by March the peso touched 4 per dollar. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063808/ch003.xml)[imf](https://www.imf.org/external/np/ieo/2004/arg/eng/pdf/report.pdf)

The doubling of the debt ratio had several causes: the peso's fall on foreign-currency debt, new debt issued to compensate banks, and unpaid amounts piling up. So do not credit the whole rise to the currency. Note also that the default came **before** the peso was released. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063594/ch05.xml)

Public debt includes some debt owed to residents. For external debt specifically, the IMF's evaluators reported a ratio over 140 percent of GDP in 2002. [elibrary.imf.org](https://www.elibrary.imf.org/downloadpdf/display/book/9781589063808/ch004.pdf)

> [!question] Checkpoint  
> A crown-earning firm owes $2 million. How does its burden change if the dollar goes from 10 to 14 crowns? What if it also earns its sales revenue in dollars?

> [!check]- Answer & Why  
> The burden rises from 20 million to 28 million crowns, up 40%.
>
> If enough revenue arrives in dollars at the right time, the firm can pay dollars with dollars. The risk comes from the **mismatch** between the money earned and the money owed, not from the dollar label alone.

#### Due dates

A debt **falls due** on the date it must be repaid. You already know **rollover**: replacing a maturing loan with a new one. More debt due soon means more that depends on lenders agreeing again, or on the borrower finding the money quickly.

#### Boundary conditions

- **Local-currency debt is not risk-free.** Lenders can still refuse to roll over. With crown debt, the foreign lender bears the loss from a cheaper crown, and may charge for that risk.
- **A government is not simply a household.** A government with its own central bank may be able to create crowns to pay crown debts, at a possible cost in inflation. It cannot create dollars.
- **Net figures hide who is exposed.** A creditor country can contain borrowers in serious trouble, if other residents hold the assets.
- **Values are estimates.** A 2026 revision raised the US end-2025 position by $5.7 trillion, mainly from a new method for revaluing foreign direct investment in the US (foreigners' lasting stakes in US businesses). [apps.bea.gov](https://apps.bea.gov/scb/issues/2026/07-july/0726-annual-international-economic-accounts.htm)
- **Fragility is not a forecast.** It tells you which shocks would hurt, not whether or when they will happen.

### Contrasting Cases

**Misconception 2: "All external debt is equally risky."**

> [!question] Predict first  
> Lago and Sela each have GDP of 1,000 billion crowns. Each owes foreigners debt worth 400 billion crowns, and neither holds foreign assets.
>
> - **Lago:** debt is in crowns, with 20 billion due each year for 20 years.
> - **Sela:** debt is $40 billion, of which $25 billion is due this year.
>
> The dollar goes from 10 to 15 crowns. GDP in crowns is unchanged, and ignore interest. Find each country's debt ratio and the amount due this year.

> [!check]- Answer & Why
>
|  | Lago | Sela |
| --- | --- | --- |
| Debt before, % of GDP | 40% | 40% |
| Debt after, % of GDP | 40% | 60% |
| Due this year, after | 20bn crowns (2% of GDP) | 375bn crowns (37.5% of GDP) |
>
> **Refute:** identical starting ratios did not mean identical risk.
>
> **Repair:** ask three questions. What can change in value? In which money is it owed? When is it due?

**Non-example.** A Sela importer borrows dollars from a Sela bank. This is **not** external debt, because both parties are residents, and their claim and debt cancel in the national position. The importer can still be badly hurt by a dearer dollar if it earns only crowns.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a country can run a current-account surplus and still see its NIIP fall.

> [!check]- Answer & Why  
> The surplus adds new net claims. Valuation effects or other changes can subtract more than that, for example if foreign assets lose market value or foreign-currency debts become dearer. The end position includes all these changes, not only the new flow.

> [!question] 2. Discrimination  
> Classify each for Nerida:
>
> - (a) A foreign company owns a factory in Nerida.
> - (b) A foreign fund holds a Nerida government bond payable in crowns.
> - (c) A foreign fund holds a Nerida company's bond payable in dollars.
> - (d) A Nerida bank lends dollars to a Nerida firm.

> [!check]- Answer & Why
>
> - (a) A foreign liability but **not debt**, since there is no promised repayment.
> - (b) External debt in **local** currency.
> - (c) **Foreign-currency external debt**.
> - (d) Foreign-currency debt but **not external**, since both are residents.
>
> Test residency and currency separately.

> [!question] 3. Novel transfer: judge the decision  
> Orrin starts the year with an NIIP of −30 billion crowns. It runs a current-account surplus of 5 billion, all of it new net lending. Its foreign shares, worth 100 billion at the start, lose 20% of their value. Nothing else changes in value.
>
> Its government also plans to replace 20-year crown bonds held by foreigners with 1-year dollar bonds that charge a lower interest rate.
>
> (a) The finance minister says, "Our surplus proves our position improved." Evaluate. (b) What is the trade-off in the bond plan?

> [!check]- Answer & Why  
> **(a)** The claim is wrong. $-30+5-20=-45$ billion. The surplus improved the position by 5, but the price fall cost 20.
>
> **(b)** The government may save interest now. In exchange it takes on **currency risk**, since a dearer dollar raises the crown burden, and **rollover risk**, since repayment comes within a year.
>
> Swapping one debt for another of equal value leaves the NIIP unchanged on the day of the swap, ignoring fees. Fragility can rise while the headline position stays still.

> [!question] 4. Spiral link: IOUs over time  
> Sela expects enough future dollar earnings to repay its debt eventually. This year lenders refuse to roll over the $25 billion due, and Sela cannot obtain the dollars elsewhere in time. What is the problem, and how does it relate to default?

> [!check]- Answer & Why  
> It is a **liquidity** problem: the money is not available when payment is due, even if repayment would be possible over a longer period. Missing the payment would still be a **default**.
>
> In real cases, separating liquidity from **solvency** (the ability to repay at all) can be hard, because it depends on uncertain future income and prices.

### Retention Anchors

**Primitives**

- **NIIP:** foreign assets minus foreign liabilities, at one moment.
- **Valuation effect:** existing claims change in value without a new transaction.
- **Foreign-currency external debt:** owed to non-residents, payable in another money.

**Causal edges**

- Current-account surplus → new net claims → NIIP rises, other things equal.
- Dearer dollar + dollar liabilities exceeding dollar assets → NIIP falls.
- Dearer dollar + crown income + dollar debt → heavier burden.
- More debt due soon → greater dependence on rollover or quick access to money.

**Refuted**

- "Only trade moves the position." Valuation effects and other changes move it too.
- "All external debt is equally risky." Currency, due dates, and what the borrower earns and owns all matter.

**Next:** Sri Lanka 2022, where the question becomes what happens when the foreign money needed for payments runs out.
