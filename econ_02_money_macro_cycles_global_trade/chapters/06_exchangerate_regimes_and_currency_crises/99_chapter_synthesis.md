## Chapter 6 Synthesis: Exchange-Rate Regimes and Currency Crises

> **[Inference] This label applies to the whole sheet.** The links between units, the scenarios and the answers are my own reasoning from your unit anchors. [Unverified] I have not independently checked the historical claims in those anchors. All countries, currencies and numbers in the practice problems are invented.

### Cross-Unit Mental Model Map

**Check these prerequisites first.** Can you say which currency is being priced, what a peg promises, and why a higher interest rate might attract money? If not, revisit the first three units.

**Notation:** $S$ and $e$ mean *units of home currency per one unit of foreign currency*. When they **rise**, the home currency **depreciates** (buys less).

**Your learning arc:** price of a currency → defending that price → why money moves → what a move does to prices → choosing a regime → what happens when the choice comes under strain.

**Concrete story first:** the anchor country raises its interest rate, money starts to leave the pegged country, and its central bank must decide what to give up. The map follows that decision.

```mermaid
flowchart TD
    A["Shock: higher foreign rate, bad news, or new doubts"] --> B["Selling pressure on home currency"]
    T["Trinity: with a believed peg and free capital, home rate stays near anchor rate"] --> C
    B --> C{"What is the arrangement?"}
    C -->|"Float"| D["Currency depreciates"]
    C -->|"Peg or currency board"| E["Defence: reserves fall and interest rates rise"]
    C -->|"Capital controls"| X["Money movement is restricted"]
    E --> F{"Is the defence believed and bearable?"}
    F -->|"Yes"| G["Peg holds, at a cost to borrowing, spending and jobs"]
    F -->|"No"| H["Speculative attack"]
    H -->|"if defence fails"| I["Peg breaks"]
    I --> D
    I -.->|"may spread"| O["Contagion to similar countries"]
    G -->|"if home costs stay too high"| J["Internal devaluation: unemployment and heavier debts"]
    J -->|"can feed doubts"| H
    D --> K["Pass-through: import prices, then consumer prices"]
    D --> L["Real depreciation: home goods relatively cheaper"]
    K -.->|"erodes part of it"| L
    L --> M["Trade balance: may fall first, then improve"]
    D --> N["Unmatched foreign-currency debt: net worth falls"]
    N --> P["Defaults, weaker lenders, less credit"]
```

### Side-by-Side Discrimination Table

A **devaluation**, used below, is an official lowering of a pegged currency's value.

| Don't confuse | First idea: use when... | Second idea: use when... | Failure mode |
| --- | --- | --- | --- |
| **Nominal** vs **real exchange rate** | Nominal: comparing two currencies' prices | Real: comparing the prices of goods across countries | Treating a 20% currency fall as a 20% gain in competitiveness |
| **Depreciation** vs **devaluation** vs **internal devaluation** | Depreciation: the market price falls. Devaluation: officials lower the peg | Internal devaluation: the peg stays, while wages and prices adjust | Thinking a fixed rate means relative prices cannot change |
| **Foreign reserves** vs **bank reserves** | Foreign: the central bank's ammunition for supporting its currency | Bank: commercial banks' balances at the central bank | Missing that selling foreign reserves also drains bank reserves unless replaced |
| **Defending a weak** vs **a strong currency** | Weak: sell foreign money, which can run out | Strong: create home money, which the central bank can keep doing | Reading unlimited *ability* as unlimited *commitment* |
| **Interest parity** vs **carry trade** | Parity: a benchmark where expected returns match | Carry trade: a bet that the exchange rate won't erase the rate gap | Calling the rate gap a guaranteed profit |
| **Pass-through** vs **J-curve** | Pass-through: how much a currency move reaches prices | J-curve: how the trade balance moves over time | Expecting all prices and quantities to react at once |
| **Currency board** vs **currency union** | Board: own currency, legally fixed and backed | Union: a shared currency | Assuming a board's backing covers every bank deposit or debt |
| **Competitiveness effect** vs **balance-sheet effect** | Competitiveness: relative goods prices | Balance sheet: assets, debts and income in different currencies | Concluding that depreciation must help |
| **Speculative attack** vs **contagion** | Attack: pressure on one peg | Contagion: pressure spreading to others | Assuming one break guarantees the next |

### Interleaved Practice Set

Try each one aloud before opening the answer. The problems get harder as you go.

> [!question] Problem 1: How big was the depreciation?  
> In Norda, the price of one anchor-currency unit rises from 10 nor to 12 nor. An imported machine part rises from 50 nor to 57 nor, while its foreign supplier's price stays the same. Over the same period, Norda's overall prices rise 8% and foreign prices rise 2%.
>
> 1. By what percentage did the nor lose value against the anchor?
> 2. What was the pass-through to this part's price?
> 3. By how much did the real exchange rate change?

> [!check]- Answer & Why
>
> 1. One nor was worth 1/10 of an anchor unit and is now worth 1/12. It lost about **16.7%**. The price of foreign currency rose **20%**. These differ because they measure opposite quotes.
> 2. The part's price rose 14%, and the exchange rate $e$ rose 20%. Pass-through is $14/20 =$ **70%**, for this one import over this period.
> 3. Use the ratio formula:
>
>    $$
>    \frac{q_{new}}{q_{old}} = \frac{1.20 \times 1.02}{1.08} \approx 1.133
>    $$
>
>    $q$ rose about **13.3%**, a real depreciation. Home inflation eroded part of the nominal move.

> [!question] Problem 2: How long can Belmar wait?  
> Belmar has a believed peg and free capital movement. The anchor rate rises from 3% to 5%, but Belmar's central bank wants to stay at 3%. It has 60 billion in foreign reserves, of which 20 billion is already committed elsewhere. Outflows are 5 billion a month.
>
> 1. Why is money leaving?
> 2. What is the runway?
> 3. If the central bank keeps replacing the drained bank reserves, what happens?
> 4. What are its three broad ways out?

> [!check]- Answer & Why
>
> 1. With no expected exchange-rate change, anchor assets now pay about 2 percentage points more.
> 2. Usable reserves are $60 - 20 = 40$, so $40/5 =$ **8 months**, not 12. This holds only if behaviour stays the same. An attack could shorten it sharply.
> 3. Replacing bank reserves stops the home rate from rising. The rate gap remains, so foreign reserves keep draining.
> 4. It can **raise the rate** (keep the peg, accept weaker demand), **float** (choose its own rate, accept currency movement), or **restrict capital movement** (try to keep both the peg and its own rate).

> [!question] Problem 3: One currency move, two victims  
> The exchange rate starts at 10 tem per fen.
>
> - An investor borrows 1,000 fen at 2%, converts to tem and lends at 9% for one year.
> - A firm in the tem country has assets worth 15,000 tem and owes 1,000 fen. Its income is in tem.
>
> After a year, the rate is 12 tem per fen. Find the investor's result, the break-even exchange rate and the change in the firm's net worth. For simplicity, ignore the firm's interest and hold its assets unchanged. Then say how trouble could spread.

> [!check]- Answer & Why  
> **Investor:** $1{,}000 \times 10 = 10{,}000$ tem, which grows to 10,900 tem. At 12, that buys about 908.3 fen. The investor owes 1,020 fen, so loses about **111.7 fen**.
>
> **Break-even:** $10{,}900/1{,}020 \approx$ **10.69 tem per fen**. This is also the future rate that uncovered interest parity implies.
>
> **Firm:** Net worth was $15{,}000 - 10{,}000 = 5{,}000$ tem. It is now $15{,}000 - 12{,}000 = 3{,}000$ tem, a **40% fall**.
>
> **Spread:** Other investors may be forced to close trades, selling more tem. Firm defaults may weaken lenders. Shared lenders or reassessment may then put pressure on similar countries. None of this is automatic.

> [!question] Problem 4: Same shock, different arrangements  
> Foreign demand falls equally for Aria and Brisa. Aria floats. Brisa has a currency board. Wages in both adjust slowly.
>
> 1. Trace the likely adjustment in each.
> 2. Now suppose Aria's firms owe large foreign-currency debts but earn local currency. Does your comparison change?

> [!check]- Answer & Why
>
> 1. **Aria:** its currency is likely to depreciate, and its central bank has room to cut rates. Exports become relatively cheaper, though import prices rise and the trade balance may worsen first.  
>    **Brisa:** its nominal rate stays fixed. Relative prices must adjust through slow-moving wages and prices, so lower output and higher unemployment are likely. Falling incomes make fixed debts heavier.
> 2. **Yes.** Depreciation now damages Aria's balance sheets, which could offset or outweigh the trade benefit and limit its willingness to cut rates. Floating widens the choice of response, but it does not make the response painless.

### Novel Transfer Challenge

This reverses the usual crisis: the currency is under pressure to **rise**.

> [!question] The ceiling comes off  
> Money is pouring into Veld. Its central bank promises that one anchor unit will not fall below 1.20 veld, which limits how strong the veld can become. Capital moves freely.
>
> The bank accumulates foreign assets worth 500 billion veld. Households in neighbouring Korrin have borrowed in veld because its interest rate is low, but they earn Korrin's currency, the kor.
>
> One day the bank unexpectedly drops the promise:
>
> - The price of one anchor unit falls from 1.20 to 1.02 veld.
> - The price of one veld rises from 5.00 to 6.00 kor.
>
> 1. How was the promise defended, and could the bank have been forced to abandon it by running out of money?
> 2. What happens to the veld value of the 500 billion in foreign assets?
> 3. A household owes 100,000 veld. What happens to its debt in kor?
> 4. What might happen to Veld's import prices, exporters and inflation?
> 5. Does this guarantee a crisis in Korrin?

> [!check]- Answer & Why
>
> 1. The bank **created veld and bought foreign assets**. It could not run out of veld it can create. It could still *choose* to stop, for example if the growing balance sheet, loss exposure or inflation risk looked too costly.
> 2. The veld value falls by $1 - 1.02/1.20 = 15\%$. The loss on 500 billion is **75 billion veld**, assuming the assets' foreign-currency values are unchanged.
> 3. Debt rises from **500,000 kor to 600,000 kor**, up 20%, with no new borrowing. This is a balance-sheet effect from a currency mismatch.
> 4. Imports are likely to become cheaper, to the extent of pass-through. Exporters face pressure as their goods become relatively expensive. Inflation is likely to be lower than otherwise. Trade quantities may take time to respond.
> 5. **No.** It depends on how many borrowers are unhedged, how large their debts are relative to income, and how much loss lenders can absorb. Lenders are exposed even if their own books are in kor, if their borrowers are mismatched.
>
> **Why the jump could be sharp:** investors had expected the promise to hold, so dropping it was news.

**Readiness check:** without looking, explain for any case *who gives up what, who owes which currency, and what takes time to adjust*. If one of these is hard, go back to the trinity, balance-sheet effects, or pass-through and the J-curve respectively.
