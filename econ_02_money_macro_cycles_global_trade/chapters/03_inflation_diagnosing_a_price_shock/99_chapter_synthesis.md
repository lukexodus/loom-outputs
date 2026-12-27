## Chapter 3 Synthesis: Inflation: Diagnosing a Price Shock

This chapter gives you one routine for any price shock: **measure** it, find its **source**, check whether it is **spreading**, and ask **who pays**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    DEM["Spending grows faster than capacity"] --> PR["Prices rise"]
    SUP["Adverse supply shock raises costs"] --> PR
    DEM --> HOT["Output up, unemployment down"]
    SUP --> WEAK["Output down, unemployment up"]

    PR -.->|"measured by"| IDX["Price index: headline and core"]

    PR --> EXP{"Do expectations and pay demands rise?"}
    EXP -->|"No"| FADE["Inflation tends to fade, price level can stay higher"]
    EXP -->|"Yes"| LOOP["Wage and price increases feed each other"]
    LOOP --> PR
    KEEP["Continued spending growth"] -->|"sustains"| LOOP

    PR --> SUR{"Different from what was expected?"}
    SUR -->|"Higher"| PAY["Payers of locked sums gain, receivers lose"]
    SUR -->|"Lower"| REC["Receivers of locked sums gain, payers lose"]

    DEF["Government deficit"] --> MON["Financed with new money"]
    MON --> DEM
    PR -->|"if very fast"| TAX["Real tax revenue falls"]
    TAX --> DEF
    PR -->|"if very fast"| VEL["People spend money faster"]
    VEL --> DEM
    COL["Output collapse"] --> SUP
    COL -->|"less tax revenue"| DEF
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Headline** vs **B: Core** | You want the change in the whole basket | You want the change without food and energy | Treating core as "the true cost of living," or assuming it is always lower |
| **A: Price level** vs **B: Inflation rate** | You ask how expensive things are | You ask how fast they are getting more expensive | Reading falling inflation as falling prices |
| **A: Demand-pull** vs **B: Cost-push** | Inflation rises while unemployment falls | Inflation and unemployment rise together | Diagnosing from the price data alone |
| **A: First-round shock** vs **B: Second-round effects** | The rise comes directly from the original shock | Other wages and prices respond and keep it going | Calling every price increase a spiral |
| **A: Anchored** vs **B: Unanchored expectations** | Long-run forecasts barely move | Long-run forecasts follow current inflation upward | Judging from short-term forecasts only |
| **A: Expected** vs **B: Surprise inflation** | Contracts could price it in beforehand | Actual inflation differs from what was built in | Saying all inflation shifts wealth from lenders to borrowers |
| **A: High inflation** vs **B: Hyperinflation** | Prices rise quickly but below the usual marker | Monthly inflation is above 50%, typically with a flight from money | Comparing an annual rate with a monthly marker |
| **A: New reserves** vs **B: New spendable income** | The central bank adds to banks' balances | Households or firms receive money they can spend | Assuming both raise prices in the same way |

### Interleaved Practice Set

> [!question] Problem 1: Two years in Marisol  
> Marisol's basket is 30% food, 10% energy and 60% everything else. Use these weights in both years.
>
|  | Food | Energy | Everything else |
| --- | --- | --- | --- |
| Year 1 price change | +8% | +30% | +3% |
| Year 2 price change | 0% | 0% | +6% |
>
> In Year 1, unemployment rose from 5% to 6.5%. In Year 2, wage deals averaged 7% and long-run inflation expectations rose from 2% to 5%.
>
> (a) Find headline and core inflation for each year. (b) Diagnose each year. (c) A minister says, "Inflation halved, so our cost problem is reversing." Is that right?

> [!check]- Answer & Why  
> **(a)**
>
> - Year 1 headline: (0.30 × 8) + (0.10 × 30) + (0.60 × 3) = 2.4 + 3.0 + 1.8 = **7.2%**
> - Year 1 core: 1.8 ÷ 0.60 = **3%**
> - Year 2 headline: 0.60 × 6 = **3.6%**
> - Year 2 core: 3.6 ÷ 0.60 = **6%**
>
> **(b)** Year 1 looks like **cost-push**: food and energy drive most of the rise, and unemployment goes up. Year 2 looks like **second-round effects**: food and energy are flat, but other prices have sped up alongside higher wage deals and expectations. For this to continue, spending has to keep growing, so check that too.
>
> **(c)** No. Headline inflation halved, but prices still rose. Over two years the price level rose by 1.072 × 1.036 = 1.111, or about **11.1%**. Core inflation also doubled, so the problem has spread. Note that core is now *above* headline.

> [!question] Problem 2: A boom and three contracts  
> A country with little spare capacity increases spending. Unemployment falls from 6% to 4%. People expected 2% inflation, but it turns out to be 6%.
>
> - Ana's pay rose 2%.
> - Ben's savings earned a fixed 3%.
> - Lena must repay a fixed $106,000 at the end of the year, and her pay rose 6%.
>
> (a) What type of inflation is this? (b) What happened to each person's position? (c) Can the government keep unemployment at 4% by holding inflation at 6%?

> [!check]- Answer & Why  
> **(a)** **Demand-pull.** Inflation rose while unemployment fell, and there was little spare capacity to absorb the extra spending.
>
> **(b)**
>
> - Ana: 1.02 ÷ 1.06 = 0.962, so her real pay **fell about 3.8%**.
> - Ben: 1.03 ÷ 1.06 = 0.972, so his savings **lost about 2.8%** of buying power despite earning interest.
> - Lena: her repayment is worth $106,000 ÷ 1.06 = **$100,000** in start-of-year dollars. At the expected 2%, it would have been about $103,922. She **gains**, and her lender loses.
>
> **(c)** Not reliably. Once people expect 6%, they build it into wages and contracts, and the short-run Phillips curve shifts up. Holding unemployment below its sustainable rate would then tend to need inflation above 6%, and rising further.

> [!question] Problem 3: Same headline, different economies  
> Both countries have 7% headline inflation.
>
|  | Northland | Southland |
| --- | --- | --- |
| Core inflation | 6.5% | 2.5% |
| Unemployment | Falling, unusually low | Rising |
| Main price movement | Broad-based | Imported energy |
| Long-run expectations | Edging up | Steady at 2% |
>
> Where is the case for reducing demand stronger? What would change your view of the other country?

> [!check]- Answer & Why  
> The case is stronger in **Northland**. Broad price rises and low unemployment point to excess demand. Reducing demand can lower inflation while bringing an overheated economy back toward capacity.
>
> **Southland** looks like a supply shock with anchored expectations. Reducing demand would hold prices lower than they would otherwise be, but it would also deepen the fall in output and jobs. Waiting can be reasonable.
>
> Your view should change if Southland's long-run expectations rise, core inflation climbs, or wage and price increases start feeding each other. Then the risk of persistent inflation makes a stronger case for acting, even though it is costly.

> [!question] Problem 4: The printing press  
> A government pays its workers with newly created money. Over one year, the money supply rises 200%, velocity rises 50% and real output falls 10%.
>
> (a) How much does the price level rise? (b) Is this hyperinflation by the usual marker? (c) Does the equation $MV=PY$ by itself prove that money caused the rise?

> [!check]- Answer & Why  
> **(a)** Use factors: $P$ factor = (3.0 × 1.5) ÷ 0.9 = **5**. Prices are five times as high, a rise of **400%**. Adding 200 + 50 + 10 gives the wrong answer.
>
> **(b)** Not on these figures, if the rise was spread evenly. A fivefold rise over 12 months is about **14% a month**, below the 50% marker. A steady 50% a month would multiply prices about 130 times in a year. An annual figure can also hide individual months above the marker.
>
> **(c)** No. The equation is an identity. The causal case comes from the evidence: the new money reached people as spendable pay, it was spent faster, and fewer goods were available.

### Novel Transfer Challenge

> [!question] The dragon-gold crisis  
> An online game has its own currency, gold. In one month:
>
> - An update cuts the amount of ore that players can mine.
> - A bug pays huge gold rewards for an easy quest, and it keeps running.
> - Players start swapping gold for items as soon as they receive it.
> - Before all this, players expected stable prices.
>
> The players' basket is 50% potions, 20% ore and 30% cosmetic items. Prices rose 40%, 100% and 10% respectively.
>
> Last month, Kai borrowed 1,000 gold, to be repaid as exactly 1,000 gold now.
>
> (a) Measure the month's inflation. Is it hyperinflation by the usual marker? (b) Separate the causes. (c) Who gained from the loan? (d) The developer proposes only restoring the ore supply. Will that end the inflation?

> [!check]- Answer & Why  
> **(a)** (0.50 × 40) + (0.20 × 100) + (0.30 × 10) = 20 + 20 + 3 = **43% in one month**. It is below the 50% marker, so it is not hyperinflation by that test. It is still extreme, and the rush to get rid of gold is a warning sign.
>
> **(b)**
>
> - **Supply:** less ore raises its price and may raise the cost of anything made from it.
> - **Money and demand:** the bug puts spendable gold directly into players' hands.
> - **Velocity:** players spend it faster because they no longer want to hold it.
>
> These can operate together, so one cause does not rule out the others. The basket figures alone cannot tell you how much each contributed.
>
> **(c)** **Kai gained.** The 1,000 gold now buys what about 699 gold bought last month (1,000 ÷ 1.43). The lender lost about 30% of the buying power lent. If Kai's own gold income did not rise, repayment can still feel hard.
>
> **(d)** Probably not. More ore would ease one cost and could push ore prices down, but the bug would keep adding gold, and players might keep spending it quickly. The developer should **fix the bug and restore supply**. It may also need to remove excess gold, for example through optional purchases that take gold out of the game, and give players a believable reason to expect stable prices again.

**Your four-question routine for any price shock**

1. **What moved?** Check the period, the weights, and headline against core.
2. **Why?** Look at output and unemployment for demand or supply clues.
3. **Will it persist?** Check expectations, wages, spending and money.
4. **Who pays?** Find the payments that are locked and those that adjust.
