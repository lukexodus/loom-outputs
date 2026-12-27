## Argentina 2001–02: Adjusting Without a Currency Lever

### Advance Organizer

**Position:** Chapter 6, *Exchange-Rate Regimes and Currency Crises*. You have seen pegs, reserves and speculative attacks. This unit asks what happens when a country locks its peg into law and then suffers a bad shock.

**Two refreshers**

- **Phillips curve (ch03.it02):** in the short run, weak demand tends to bring higher unemployment and lower inflation.
- **Impossible trinity (ch06.it05):** a country cannot have a fixed exchange rate, free movement of money across borders and its own independent monetary policy all at once.

**Problem solved:** if the exchange rate cannot move, you will be able to trace what moves instead.

> [!question] Entry Prediction  
> Argentina has fixed 1 peso at 1 US dollar. A large trading partner, Brazil, then lets its currency fall sharply.
>
> 1. What takes most of the early strain: the exchange rate, consumer prices, or output and jobs?
> 2. Will Argentine consumer prices fall by about 1–2% a year or 15–20% a year?

> [!check]- Answer & Why  
> **Output and jobs**, with prices falling only about **1–2% a year**. The exchange rate is locked. Wages, rents and contract prices are set one at a time and resist cuts, so firms first sell less and employ fewer people.

### Concrete-to-Abstract Model

#### The starting bargain

After hyperinflation, the 1991 Convertibility Plan fixed the peso at parity with the dollar in a currency board-like arrangement. [imf](https://www.imf.org/external/np/ieo/2003/arg/)

A **currency board** is a system in which law fixes the exchange rate and local *base money* (cash plus banks' reserves) must be backed by foreign currency. The authority creates pesos mainly when it receives dollars. Argentina's version allowed some limited flexibility in the backing.

It worked at first: stabilization came quickly and growth averaged 6% a year through 1997. Then came outside shocks, including the Russian default in 1998 and Brazil's devaluation in January 1999. A **devaluation** is a sharp lowering of a currency's fixed or managed value. The US dollar was also strong, which pulled the peso up with it. [imf](https://www.imf.org/External/NP/ieo/2003/arg)[imf](https://www.imf.org/External/NP/ieo/2003/arg/index.htm)

#### One shoe factory

These numbers are illustrative. An Argentine pair of shoes sells for 40 pesos, or $40. A Brazilian pair sells for 48 reais.

| Brazil's exchange rate | Brazilian pair in dollars | Argentine pair in dollars |
| --- | --- | --- |
| 1.2 reais per dollar | $40.00 | $40 |
| 1.8 reais per dollar | $26.67 | $40 |

To match, the Argentine price must fall by one third. Because the peso cannot move, the factory has to cut its peso price. That requires cheaper wages, rent and supplies. If it cannot get them, it loses sales and lays off workers.

#### The structure

```mermaid
flowchart TD
    S["Shocks: strong US dollar, Brazil devalues, lenders grow wary"] --> P["Peg holds: exchange rate cannot move"]
    P --> D["Argentine goods stay expensive and demand weakens"]
    D --> J["Output and jobs fall"]
    J --> W["Wages and prices ease slowly"]
    W -. "relief is too small and slow" .-> D
    J --> T["Tax revenue falls and debt doubts grow"]
    W --> B["Debts weigh more against shrinking incomes"]
    B --> T
    T --> O["Lenders and depositors pull money out"]
    O --> R["Dollar reserves and money shrink, interest rates rise"]
    R --> D
    O --> F["Deposit freeze"]
    F --> X["Unrest and default"]
    X --> E["Peg abandoned and peso falls"]
```

Note the loop. Money leaving the country drains dollars, the board withdraws pesos, interest rates rise, and demand falls further. The central bank cannot freely offset this.

#### Two ways to become cheaper

**Internal devaluation** means lowering a country's costs relative to other countries through domestic wages and prices while the exchange rate stays fixed.

<!-- tapestry-visual:start id=ch06.it07.v1 -->
![Left: one lever lowers many price tags together. Right: the lever is locked and tags are changed one at a time as a jobless queue grows.](Attachments/ch06_it07_v1.jpg)
*A floating rate moves one price; internal devaluation needs many prices to move.*
<!-- tapestry-visual:end id=ch06.it07.v1 -->

In the picture, the **lever** is the exchange rate and each **tag** is a separately negotiated wage or price. The analogy breaks in two places. Pulling the lever is not free, because imports become dearer and foreign-currency debts grow. Real wages and prices are also linked by contracts rather than changed independently.

**Invariant:** *a peg holds one price still; it does not remove the pressure to adjust.* The pressure shows up in wages, prices, jobs, interest rates, reserves or debt.

#### What the data show

| Year | Consumer prices | Unemployment | Poverty |
| --- | --- | --- | --- |
| 1998 | +0.7% | 12.4% | 25.9% |
| 1999 | −1.8% |  |  |
| 2000 | −0.7% |  |  |
| 2001 | −1.5% | 18.3% | 38.3% |
| 2002 | +41.9% | 23.6% | 57.5% |

- **Prices:** the IMF (International Monetary Fund, which lends to countries short of foreign currency) reports end-of-year price changes of 0.7% in 1998, −1.8% in 1999, −0.7% in 2000, −1.5% in 2001 and 41.9% in 2002. [imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)
- **Jobs and poverty:** a US congressional committee report shows unemployment, not counting emergency relief workers, rising from 12.4% to 18.3% and then 23.6%, and poverty rising from 25.9% to 38.3% and then 57.5%. [webharvest](https://webharvest.gov/peth04/20041015064955/http://www.house.gov/jec/imf/06-13-03long.pdf)
- **Output:** real GDP fell about 4¼% across 1999–2000 and 4½% in 2001, then 10.9% in 2002. [imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)[archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)

### Worked → Faded Practice + Misconception Repair

#### Worked example: how slow is internal devaluation?

**Question:** suppose Argentina needed prices 25% lower relative to competitors. Assume competitors' prices stay flat.

**Step 1: measure the actual fall.** Percent changes compound, so multiply them:

$$
0.982 \times 0.993 \times 0.985 \approx 0.960
$$

Prices fell only about **3.9%** in three years.

**Step 2: find the yearly pace.** This is about **1.3% a year**, since $0.987^3 \approx 0.96$.

**Step 3: project it.** After ten years at that pace, $0.987^{10} \approx 0.88$, a fall of only about 12%. Reaching 25% would take **more than two decades**. This is a thought experiment, not a forecast.

**Step 4: compare a market fall.** Take a round rate of 3.5 pesos per dollar. Let the shoes' peso price rise with 2002 inflation: $40 \times 1.419 = 56.76$ pesos.

$$
\frac{56.76}{3.5} \approx 16.22 \text{ dollars}
$$

The dollar price falls about **59%**, even after higher peso prices offset part of the depreciation.

**Step 5: state the trade-off.** Depreciation is much faster, but it is not painless. Real wages fell 23.7% in 2002. [webharvest](https://webharvest.gov/peth04/20041015064955/http://www.house.gov/jec/imf/06-13-03long.pdf)

#### From bank stress to deposit freeze

Recall Northern Rock (ch01.it01): your account balance is a bank's promise, not a box of your cash. Banks also create deposits when they lend, so deposits can far exceed base money.

| Illustrative position | Amount |
| --- | --- |
| Dollars held by the currency board | 20 billion |
| Base money it backs | 20 billion |
| Total bank deposits | 80 billion |

The board can fully back base money while covering only a quarter of deposits. If many depositors demand dollars, banks cannot pay them all. The board cannot print dollars, and its rules sharply limit peso lending of last resort.

A **deposit freeze** restricts withdrawals or transfers even though balances still appear in accounts. In December 2001, Argentina's version, nicknamed the *corralito*, limited withdrawals to 250 pesos per account each week. It slowed the run, but it also trapped people's spending money and helped ignite unrest. It restricted the free movement of money, one corner of the trinity. [archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)

#### How the regime ended

1. **December 2001:** deposit freeze, mass protests, the president's resignation and default on government debt. [ieo.imf.org](https://ieo.imf.org/-/media/IEO/Files/evaluations/completed/07-28-2004-report-on-the-evaluation-of-the-role-of-the-imf-in-argentina-1991-2001/07292004report.ashx)
2. **January 2002:** the convertibility law was ended, with a temporary two-rate system including an official 1.40 rate. [archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)
3. **February 2002:** the rates were merged into a float. [archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)
4. **Afterward:** the peso fell to nearly 4 per dollar before recovering part of the loss. [jec.senate.gov](https://www.jec.senate.gov/public/_cache/files/5fbf2f91-6cdf-4e70-8ff2-620ba901fc4c/argentina-s-economic-crisis---06-13-03.pdf)

Like Sri Lanka in 2022 (ch05.it05), Argentina had made foreign-currency promises it could not meet when dollars and lenders ran short.

#### Faded step: who absorbs the devaluation?

Many banks had lent dollars to people who earned pesos. A fall in the peso would raise those borrowers' debts relative to income, the **balance-sheet effect**. The government instead forced conversion into pesos: dollar deposits at 1.4 pesos per dollar and dollar debts at 1.0. [Wikipedia](https://www.wikipedia.org/wiki/Corralito)

> [!question] Complete steps 2–4  
> A bank has a $10,000 loan and a $10,000 deposit. Ignore later inflation adjustments and use 3.5 pesos per dollar as the market rate.
>
> 1. **Given:** the loan becomes 10,000 pesos.
> 2. The deposit becomes ______ pesos, worth $______ at the market rate.
> 3. The borrower's debt is now worth $______.
> 4. The bank's new peso gap is ______.

> [!check]- Answer & Why  
> 2. **14,000 pesos, worth $4,000.** The saver loses 60% of the original dollar value.  
> 3. **About $2,857.** The borrower's dollar-equivalent debt falls by about 71%.  
> 4. **4,000 pesos.** The bank now owes 14,000 but is owed only 10,000.
>
> **Why:** converting the two sides at different rates opens a hole in the bank's balance sheet. The government issued bonds to banks to cover the difference, moving that cost onto the public debt. Devaluation losses do not disappear; rules determine who bears them. [repositorio.cepal.org](https://repositorio.cepal.org/bitstreams/70cc123f-05b1-494f-bcab-06257885f273/download)

#### Misconception repair

**"Tying a currency to the dollar removes crisis risk."** False. It can reduce inflation and day-to-day exchange-rate movement. It cannot guarantee export demand, government solvency, lenders' confidence or enough dollars for every deposit. It can also encourage dollar borrowing by peso earners. The IMF noted that banks were heavily exposed through government default and dollar loans to peso earners. [imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)

**"Cutting wages and prices works as quickly and painlessly as depreciation."** False. A market depreciation reprices domestic goods abroad almost immediately. Domestic cuts require many renegotiations. Meanwhile unemployment rises, and falling incomes make fixed debts heavier.

**Do not overcorrect:** abandoning a peg is also costly, especially with large foreign-currency debts. The IMF's independent evaluators concluded that resources spent defending the peg could have been better used to soften the costs of leaving it. They also faulted policymakers for not correcting weaknesses early enough, so the peg was not the only cause. [ieo.imf.org](https://ieo.imf.org/-/media/ieo/files/evaluations/completed/07-28-2004-report-on-the-evaluation-of-the-role-of-the-imf-in-argentina-1991-2001/pr0402.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Explain how a fixed exchange rate can turn a foreign competitor's devaluation into a domestic banking crisis. Use at least four links.

> [!check]- Answer & Why  
> Competitor devalues → home goods become relatively expensive → sales and jobs fall → incomes and tax revenue fall → loan and government default risk rises → depositors and lenders withdraw → dollar reserves shrink and interest rates rise → banks face a run.
>
> **Why it matters:** the peg blocks the exchange-rate response, while weak activity and capital flight reinforce each other. This chain is a serious risk, not an automatic outcome.

> [!question] 2. Transfer: evaluate a new decision  
> A country runs a currency board at 1 crown per euro. Its main competitor depreciates by 20%. Local firms earn crowns but owe euros. Reserves cover all base money but only 30% of deposits. The central bank announces: "We will keep the peg. A 5% public-sector wage cut will quickly restore competitiveness, and our backing rules rule out a bank crisis."
>
> Assess both claims and the trade-off.

> [!check]- Answer & Why  
> **Competitiveness claim:** doubtful. A public-sector wage cut does not directly reprice exporters' goods and may spread slowly to private costs. It is also likely to reduce spending. Five percent is small beside the competitive shock, although the exact price gap depends on currencies, trade shares and inflation.
>
> **Banking claim:** false. Backing base money is not the same as backing all deposits. Withdrawals can exceed liquid foreign currency, and lender-of-last-resort support is restricted.
>
> **Trade-off:** keeping the peg protects the crown value of euro debts and may preserve confidence, but shifts adjustment to jobs and incomes. Leaving could restore competitiveness faster, but would raise the burden of unconverted euro debts and could cause defaults.
>
> **Balance-of-payments constraint:** any excess of foreign-currency payments over receipts must be met by new foreign funds or reserves. If both run short, spending must fall, the currency arrangement must change, or payments are restricted or missed.
>
> **Evidence to check:** reserve losses, debt coming due, deposit withdrawals, wage flexibility, export response and fiscal balance.

### Retention Anchors

**Core primitives**

- **Currency board:** a legally fixed rate with foreign-currency backing for base money.
- **Internal devaluation:** becoming relatively cheaper through domestic wages and prices.
- **Deposit freeze:** a restriction on access to bank balances.

**Causal edges**

- Peg + adverse shock + sticky wages and prices → lower output and more unemployment.
- Falling incomes + fixed debts → heavier debt burden → default risk.
- Capital flight under a currency board → less money → higher interest rates → weaker demand.
- Depreciation + foreign-currency debt + local-currency income → balance-sheet damage.

**Boundary conditions**

- Internal devaluation works better when wages and prices are flexible, debts are modest and foreign demand is strong. Even then it can be costly.
- A currency board is stronger with ample reserves, sound banks and sustainable government finances. It still does not cover every promise.
- Argentina shows how these weaknesses can combine. It does not show that every peg must fail.
