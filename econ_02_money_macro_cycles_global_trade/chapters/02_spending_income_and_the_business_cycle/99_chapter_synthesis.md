## Chapter 2 Synthesis: Spending, Income, and the Business Cycle

### Cross-Unit Mental Model Map

The chapter in one line: **something shifts spending or costs, the effect spreads, output and prices move, and the gap tells you where the economy stands.**

```mermaid
flowchart TD
    A["Asset price fall with heavy borrowing"] --> B["Losses and tighter credit"]
    B --> C["First cut in spending"]
    T["Many households try to save more"] --> C
    P["Budget rule change: stimulus or austerity"] --> D["Change in spending or disposable income"]
    C --> E["Spending is income"]
    D --> E
    E --> F["Multiplier rounds"]
    F --> G["AD shifts"]
    S["Change in production costs"] --> H["SRAS shifts"]
    G --> I["Actual output (GDP) and price level"]
    H --> I
    I --> J["Output gap: actual vs potential"]
    K["Potential output"] --> J
    J --> L["Unemployment relative to normal"]
    J --> M["Price rises speed up or slow down"]
    L --> N["More defaults if jobs are lost"]
    N --> B
    I --> O["Tax revenue and transfers change automatically"]
    O --> Q["Deficit changes"]
    O --> R["Demand is cushioned"]
    R --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Credit crunch **B:** Weak loan demand | Lenders restrict loans or make them much costlier | Borrowers want fewer loans | Treating any fall in lending as proof of a crunch |
| **A:** GDP spending **B:** Transfer, loan or resale | A new good or service is produced | Money or an existing item only changes hands | Counting pensions or used cars in GDP |
| **A:** MPC **B:** Multiplier | Asking how much of an **extra** peso is consumed | Asking how large the **total** income change is | Multiplying the first spending change by the MPC to get the total |
| **A:** One household saving **B:** Everyone trying to save | One family's choice has little effect on total income | Widespread cuts lower other people's incomes | Assuming what works for one works for all |
| **A:** GDP growth **B:** Output gap | Asking how fast output is changing | Asking where output stands relative to potential | "GDP rose, so slack must have shrunk" |
| **A:** AD shift **B:** SRAS shift | Spending changes at each price level | Production costs change | Missing the clue: in the short run, AD moves output and prices together, SRAS moves them apart |
| **A:** Automatic stabilizer **B:** Discretionary policy | The rules stay the same but the economy changes | Policymakers change the rules | Reading every wider deficit as a new spending choice |
| **A:** Deficit **B:** Debt | Measuring the shortfall over a period | Measuring the amount owed at a point in time | "The deficit fell, so the debt fell" |

### Interleaved Practice Set

Before solving each one, decide which tools it needs.

> [!question] Problem 1: The growing economy  
> In a closed economy this year (billions of pesos):
>
> - Households buy 600 of new goods and services (no homes).
> - Firms buy 150 of new equipment.
> - Government buys 200 of new goods and services.
> - Firms add 50 of unsold goods to inventories.
> - Used cars worth 80 are resold, with no dealer fees.
> - Government pays 40 in pensions.
>
> Potential output is 1,050.
>
> **(a)** Find GDP and the output gap.  
> **(b)** Next year, real GDP is 1,010 and potential grows by 2%. A minister says, "We're growing, so slack is disappearing." Is that right?

> [!check]- Answer & Why  
> **(a)** GDP = 600 + (150 + 50) + 200 = **1,000**.
>
> Inventories count as investment. The used cars and pensions are left out.
>
> Gap = (1,000 − 1,050) ÷ 1,050 ≈ **−4.8%**.
>
> **(b)** No. Potential is now 1,050 × 1.02 = 1,071.
>
> Gap = (1,010 − 1,071) ÷ 1,071 ≈ **−5.7%**.
>
> Output grew by 1%, but potential grew by 2%, so slack **increased**. Expect unemployment to tend to rise.

> [!question] Problem 2: The cancelled machines  
> A closed economy starts at its potential of 2,000 billion pesos. Banks suffer losses and restrict lending, so firms cancel 40 billion of equipment orders. The MPC is 0.75. There are no taxes, and there is no interest-rate response.
>
> **(a)** With steady prices and idle resources, what happens to GDP and the gap?  
> **(b)** Now suppose SRAS slopes upward. Does output fall by more, less, or the same? What happens to the price level?

> [!check]- Answer & Why  
> **(a)** Multiplier = 1 ÷ (1 − 0.75) = **4**.
>
> Change in GDP = 4 × (−40) = **−160**, so GDP is 1,840.
>
> Gap = −160 ÷ 2,000 = **−8%**.
>
> **(b)** AD shifts left by 160 **horizontally**. With an upward-sloping SRAS, output falls by **less than 160** and the price level falls. In an economy with ongoing inflation, this may appear as slower price rises.
>
> The multiplier tells you the size of the AD shift at a given price level. SRAS helps determine how much of that shift becomes lower output.

> [!question] Problem 3: The deficit argument  
> A government's deficit rises from 50 to 110 during a downturn. Under unchanged rules, revenue fell by 35 and transfers rose by 10. A newly approved road program added 15.
>
> **(a)** A critic says, "The government chose to spend 60 more." Evaluate this.  
> **(b)** Another proposes cutting spending by 45 to reverse the cyclical part. Will the deficit fall by exactly 45?

> [!check]- Answer & Why  
> **(a)** The claim is wrong. Of the 60 increase, **45 is automatic** (35 + 10) and **15 is discretionary**.
>
> **(b)** Probably not. The cut shifts AD left. If nothing offsets it, GDP falls, which reduces revenue and raises transfers. The deficit therefore falls by **less than 45**.
>
> The cut would also work against the cushion that the automatic stabilizers are providing.

> [!question] Problem 4: The "improving" job market  
> Households all try to save more, and firms respond to weak sales by cutting investment. At first there are 90 employed and 10 unemployed. Later there are 88 employed and 12 unemployed. Then 4 of the unemployed stop looking.
>
> **(a)** Calculate the unemployment rate at all three points. Did the last change show recovery?  
> **(b)** Why might total saving fail to rise?

> [!check]- Answer & Why  
> **(a)**
>
> - Start: 10 ÷ 100 = **10%**
> - Later: 12 ÷ 100 = **12%**
> - After 4 stop looking: 8 ÷ 96 ≈ **8.3%**
>
> The last fall is **not** a recovery. Employment is still 88. The rate fell because people left the labor force.
>
> **(b)** One person's spending is another's income. Widespread cuts lower income, and weaker sales can reduce investment. In this closed economy, total saving matches total investment, so lower investment means **lower total saving**, despite everyone's effort to save more.

### Novel Transfer Challenge

> [!question] After the typhoon  
> A closed island economy is producing at its potential of 500. A typhoon destroys power plants and factories. Economists estimate that potential falls to 450, while actual GDP falls to 470. The government then considers a large program of cash payments to households.
>
> A newspaper says: "GDP is down 6%, so there is plenty of slack. Spend freely."
>
> **(a)** Is there slack?  
> **(b)** Using AD and SRAS, what would the cash payments do to output and prices, compared with just after the typhoon?  
> **(c)** What would happen to the deficit?  
> **(d)** What single fact, if different, would reverse your answer to (a)?

> [!check]- Answer & Why  
> **(a)** No. Gap = (470 − 450) ÷ 450 ≈ **+4.4%**. Output is lower than before, but it is **above** what is now sustainable. The newspaper compared today's GDP with the old level instead of with current potential.
>
> **(b)** The typhoon shifts SRAS left, so output falls and the price level rises. The payments then shift AD right. Compared with just after the typhoon, output rises somewhat in the short run and the price level rises further. With little spare capacity, expect much of the effect to show up in prices, and the full multiplier should not be assumed.
>
> Compared with **before** the typhoon, the price level is higher, but the direction of output from two opposing shifts is generally ambiguous. Here the starting data show a fall, and the final level depends on how large the AD shift is.
>
> **(c)** Lower GDP reduces revenue and may raise transfers under existing rules. The new payments add a discretionary part. The deficit would likely widen for both reasons.
>
> **(d)** The estimate of **potential**. If potential were still 500, the gap would be −6%, indicating substantial slack.
>
> **Policy nuance:** a positive gap does not mean the government should do nothing. Targeted help may protect people in severe need, and repairs can restore potential. But both use resources now, so their price effects and financing matter. Potential is also an estimate and can be wrong.

**Four questions to carry into any new episode:**

1. What moved first: spending, credit or costs?
2. How does the effect spread?
3. Where is actual output relative to potential, and which way is the gap moving?
4. Which budget changes are automatic, and which were chosen?
