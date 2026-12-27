## Chapter 8 Synthesis: Sovereign Debt, IMF Rescues, and Transfer

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["First disturbance: cost, spending, policy or confidence shock"] --> B["Yields rise or currency falls"]
    B --> C["Rollover gets dearer as debt reprices"]
    B -->|"debt in foreign currency"| D["Debt burden: currency owed, r, g, primary balance"]
    C --> D
    D -->|"weaker outlook"| E["Risk premium rises"]
    E --> B

    B -->|"higher yields"| F["Existing bond prices fall"]
    F --> G["Margin calls and forced sales"]
    G --> F
    F --> H["Banks holding bonds lose capital"]
    H --> I["Less credit or a bailout"]
    I --> D

    C --> J{"Credible backstop in the currency owed?"}
    J -->|"yes"| K["Panic can stop, debt arithmetic remains"]
    J -->|"no"| L["Financing gap"]

    L --> M["New financing, such as IMF tranches with conditions"]
    L --> N["Adjustment: taxes, spending, exchange rate"]
    L --> O["Debt relief: new terms, with creditor losses"]
    N -->|"less borrowing"| D
    N -->|"possibly lower output"| D
    O --> D

    K --> P["Verdict: who pays, confidence, what would reverse it"]
    M --> P
    N --> P
    O --> P
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **A:** Cash shortage (liquidity) vs **B:** Unsustainable debt (solvency) | The government could repay over time but cannot roll over today | The needed taxes and cuts are not realistic even with calm markets | Lending more to an insolvent borrower postpones the loss |
| **A:** Own-currency debt vs **B:** Foreign or shared-currency debt | The government's central bank can create the money owed | The government cannot create it on its own decision | Assuming every government has the same escape routes |
| **A:** Primary balance vs **B:** Overall balance | You are testing the debt ratio with the debt dynamics formula | You want total new borrowing, including interest | Counting interest twice, or leaving it out |
| **A:** Debt in money terms vs **B:** Debt-to-GDP ratio | You need the size of a payment or a financing gap | You are judging the burden against the economy's size | Calling a record money figure a crisis by itself |
| **A:** Central-bank backstop vs **B:** IMF program | The problem is panic in debt the central bank can buy in its own currency | Foreign currency is missing and outside lenders are needed | Expecting local money creation to pay foreign-currency bills |
| **A:** Postponing payments vs **B:** Cutting face value | The main problem is the timing of cash payments | The total burden itself is too heavy | Reporting breathing space as if debt had been cancelled |
| **A:** Financing vs **B:** Adjustment | You need to cover payments now | You need to change the future gap | Treating a loan as a cure, or expecting instant adjustment |

### Interleaved Practice Set

> [!question] Problem 1: The calm minister  
> Lumera borrows in its own currency. Debt is 80% of GDP, nominal growth is 3%, and the primary surplus is 1% of GDP. The average interest rate on the debt was 4%. New borrowing now costs 8%, and one quarter of the debt reprices this year.
>
> The minister says, "We run a surplus and print our own money, so nothing changes."
>
> 1. Find next year's debt ratio.
> 2. Find the ratio one year ahead if the **whole** debt carried 8%, with everything else unchanged.
> 3. Judge the minister's claim.

> [!check]- Answer & Why  
> **1. A quarter reprices**
>
> The average rate is $0.75 \times 4\% + 0.25 \times 8\% = 5\%$.
>
> $$
> d_{next} = 0.80 \times \frac{1.05}{1.03} - 0.01 \approx 80.6\%
> $$
>
> **2. All of it at 8%**
>
> $$
> d_{next} = 0.80 \times \frac{1.08}{1.03} - 0.01 \approx 82.9\%
> $$
>
> The primary surplus needed to hold the ratio steady would be $0.80 \times 0.05 / 1.03 \approx 3.9\%$ of GDP.
>
> **3. The claim fails**
>
> - A surplus of 1% is not enough to stop the ratio rising, even this year (the threshold is about 1.6%).
> - The pressure grows as more debt reprices, if the rate stays high.
> - Own-currency borrowing lowers the risk of running out of cash. It leaves inflation, exchange-rate and interest-cost limits in place.
>
> **What would reverse the judgment:** faster nominal growth, lower borrowing rates or a larger primary surplus.

> [!question] Problem 2: The helpful depreciation  
> Corvia's public debt is 60% of GDP, half of it owed in foreign currency. Its currency falls so that each unit of foreign currency now costs 25% more in local money. An adviser says, "Exports will rise, so this improves our debt position."
>
> Hold GDP in local money unchanged for the first calculation. What is the new debt ratio, and what is missing from the advice?

> [!check]- Answer & Why  
> The local-currency part stays at 30% of GDP. The foreign-currency part becomes $30 \times 1.25 = 37.5\%$.
>
> The new ratio is **67.5%**.
>
> What the advice misses:
>
> - The debt burden jumps at once, while any export gain may take time.
> - Imports become dearer, which can raise inflation.
> - Higher foreign-currency payments may widen the financing gap.
>
> Exports and nominal GDP may later rise and offset some of the damage. The adviser needs to show how large that effect is and how soon it arrives.

> [!question] Problem 3: The sudden sell-off  
> Norvale announces large tax cuts with no funding plan while inflation is high. Its government bond yields jump. Pension funds that borrowed to hold those bonds receive margin calls and start selling. The central bank has been raising rates.
>
> Trace the loop, then say what the central bank and the government should each do.

> [!check]- Answer & Why  
> **First disturbance:** the unfunded announcement changes expected borrowing and inflation.
>
> **Loop:** yields up → bond prices down → margin calls → forced sales → bond prices down again.
>
> **Central bank:** buy bonds on a temporary and targeted basis to interrupt the forced selling. State clearly when and why the buying will end, because open-ended purchases could clash with the fight against inflation.
>
> **Government:** fund, delay or withdraw the tax cuts. Bond buying can stop a panic but does not repair the fiscal plan.
>
> **Who pays:** possibly pension funds that sold at low prices, borrowers facing higher rates, and taxpayers if the central bank loses money on its purchases.
>
> **What would reverse the diagnosis:** if yields had jumped by similar amounts in comparable countries at the same time, a global shock would be a stronger explanation than the announcement.

> [!question] Problem 4: Filling the gap  
> Belmara uses a shared currency and needs 20 billion this year that private lenders will not provide. The IMF offers 8 billion in tranches, partner governments offer 4 billion, and the budget plan saves 5 billion.
>
> 1. How much remains, and what could fill it?
> 2. Suppose that after a year, debt is 87 instead of 90, but GDP is 95 instead of 100 (same money units in each case). What happened to the debt ratio?

> [!check]- Answer & Why  
> **1. The remaining gap**
>
> $20 - 8 - 4 - 5 = 3$ billion.
>
> It needs more financing, more adjustment or debt relief. Postponing 3 billion of repayments would be one form of relief. It helps this year's cash flow without cutting the face value of debt.
>
> Belmara cannot decide on its own to create the shared currency. Tranches also depend on reviews, so the 8 billion may not all arrive if conditions are missed or the program changes.
>
> **2. The ratio**
>
> It moves from $90/100 = 90\%$ to $87/95 \approx 91.6\%$.
>
> Debt is lower than it would have been, yet the ratio is higher because GDP fell by proportionally more. This does not show that all adjustment fails. It shows that output effects must be counted.

### Novel Transfer Challenge

> [!question] The island with empty hotels  
> Tavira is a tourism-dependent island whose currency is pegged to the US dollar. A disease outbreak abroad stops most visitors.
>
> - Usable reserves are USD 2.0bn, and the government wants to keep at least USD 1.0bn.
> - Debt principal of USD 1.5bn falls due within a year.
> - The external deficit, including interest but excluding principal, will be USD 1.2bn.
> - No new private lending is expected.
> - Public debt is 100% of GDP, and 70% of that debt is in dollars.
> - Local banks hold much of the local-currency government debt.
>
> Available support is an IMF loan of USD 0.8bn, a friendly government's loan of USD 0.3bn, and import savings of USD 0.3bn from domestic adjustment.
>
> A minister proposes three things: print local currency to cover the gap, freeze fuel prices, and devalue by enough that each dollar costs 30% more.
>
> Using **Classify, Trace, Cross, Constrain, Grade, Decide**, assess the plan.

> [!check]- Answer & Why  
> **Classify**
>
> The first disturbance is a collapse in foreign-currency earnings. It creates an external financing problem that can become a debt and banking problem.
>
> **Trace**
>
> Visitors stop → dollar income falls → reserves drain → doubts about the peg and repayment grow → people move money out → reserves drain faster.
>
> **Cross**
>
> The gap is the payments due minus the reserves that can be spent:
>
> $$
> (1.5 + 1.2) - (2.0 - 1.0) = 1.7 \text{ billion dollars}
> $$
>
> Support and adjustment provide $0.8 + 0.3 + 0.3 = 1.4$ billion. That leaves **USD 0.3bn**, for example through postponed repayments, further financing or further adjustment. This assumes the loans arrive on time and no extra capital flight occurs.
>
> A 30% devaluation, holding local-currency GDP unchanged at first, moves debt from 100% to:
>
> $$
> 30 + 70 \times 1.3 = 121\% \text{ of GDP}
> $$
>
> **Constrain**
>
> - Printing local currency does not create dollars. Under a peg, people may exchange the new money for reserves.
> - A fuel price freeze does not remove the cost. Suppliers, the government or consumers facing shortages bear it.
> - Devaluation may help restore competitiveness, but it cannot bring tourists back while travel is stopped. It also raises import prices and the dollar debt burden.
> - Restructuring local debt can weaken the banks that hold it, leading to less credit or a bailout.
>
> **Grade**
>
> High confidence that printing money cannot close the dollar gap. Lower confidence on whether the debt is sustainable, because that depends on when tourism recovers and on interest rates, growth and the primary balance.
>
> **Decide**
>
> - Seek the official loans and ask creditors to postpone at least the remaining USD 0.3bn, preferably with a safety margin.
> - Replace a broad price freeze with targeted, funded help for poorer households.
> - Do not devalue as a quick fix. Review the peg if reserves keep falling faster than planned.
> - Check bank capital before changing the terms of local government debt.
>
> **Who pays:** households and firms through adjustment, creditors through delay, and future taxpayers through the new loans.
>
> **What would reverse the judgment:** a quick tourism recovery could make temporary financing enough. A long collapse could require deeper debt relief and make the peg impossible to defend.
