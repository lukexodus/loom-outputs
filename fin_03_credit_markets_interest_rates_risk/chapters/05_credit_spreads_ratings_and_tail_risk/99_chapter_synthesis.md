## Chapter 5 Synthesis: Credit Spreads, Ratings and Tail Risk

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CALM["Calm period"] --> LOOSE["Competition: tight spreads, weak covenants"]
    LOOSE --> FRAG["More debt, short funding, refinancing wall"]

    SHOCK["Common shock"] --> RISK["PD and LGD rise for many borrowers"]
    RISK --> CLUSTER["Defaults cluster"]
    RISK --> SPREAD["Spreads widen: expected loss plus premiums"]

    CLUSTER --> POOL["Pool loss: EAD × LGD on each default"]
    POOL --> TOWER["Junior loses first, then senior past its attachment point"]

    RISK --> DOWN["Rating downgrades"]
    TOWER --> DOWN
    SPREAD --> PRICE["Prices fall"]
    TOWER --> EQUITY["Equity shrinks"]
    PRICE --> EQUITY

    DOWN --> FORCED["Forced sales"]
    EQUITY --> FORCED
    FRAG --> FORCED
    FORCED -->|"feedback loop"| PRICE

    FRAG --> CRUNCH["Credit crunch: refinancing fails"]
    EQUITY --> CRUNCH
    CRUNCH -->|"more borrowers fail"| RISK
```

**How to read it:** default arithmetic tells you the size of a loss. A common cause tells you when losses arrive together. Leverage and funding tell you whether the holder survives them.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure if you swap them |
| --- | --- | --- | --- |
| **Expected loss** vs **loss if default** | "What is the average cost?" | "How big is the hit if it happens?" | A small average hides a loss that can wipe out equity |
| **Breakeven spread** vs **observed spread** | "What pay just covers average default loss?" | "What is the market paying now?" | You treat the whole spread as expected loss |
| **Rate move** vs **spread move** | "Did the safe yield change?" | "Did the extra yield for this borrower change?" | A rate hedge is mistaken for a credit hedge |
| **Price loss** vs **default loss** | "What is the bond worth today?" | "Which promised payments will be missed?" | "All payments made" is read as "no loss" |
| **Rating** vs **spread** | "How does default risk rank?" | "What price is put on the risk?" | A letter grade is treated as a price or a loss limit |
| **Downgrade** vs **default** | "Has the assessment changed?" | "Has the borrower failed to meet its obligation?" | You miss forced selling, or call a solvent borrower defaulted |
| **Independent** vs **common-cause defaults** | "Do borrowers fail for separate reasons?" | "Can one event hit many at once?" | Counting loans is mistaken for diversification |
| **Illiquidity** vs **insolvency** | "Can the cash be raised in time?" | "Are assets worth less than debts?" | You miss how forced sales turn the first into the second |
| **Attachment point** vs **tranche thickness** | "How much pool loss comes before this slice is hit?" | "Once hit, how fast is the slice used up?" | A protected slice is assumed to lose slowly |

### Interleaved Practice Set

> [!question] 1. Same average, different danger  
> A lender with $5m of equity will lend $10m to **one** of two borrowers for one year.
>
|  | PD | Recovery | Spread offered |
| --- | --- | --- | --- |
| X | 1% | 20% | 1.5% |
| Y | 4% | 80% | 2.5% |
>
> (a) Find the expected loss and breakeven spread for each. (b) Which default could wipe out the lender? (c) Does Y's extra spread have to come from expected loss?

> [!check]- Answer & Why  
> **(a)**
>
> - X: loss if default = 10m × 80% = $8m. EL = 1\% × 8m = **$80,000**. Breakeven ≈ **0.8%**.
> - Y: loss if default = 10m × 20% = $2m. EL = 4\% × 2m = **$80,000**. Breakeven ≈ **0.8%**.
>
> **(b)** X. An $8m loss exceeds $5m of equity. Y's $2m loss does not.
>
> **(c)** No. Expected loss is the same. The spread above breakeven is 0.7% for X and 1.7% for Y. Possible reasons are that Y tends to fail in bad times (risk premium) or is harder to sell (liquidity premium). The data given cannot split the two.
>
> **Why it matters:** the higher spread does not make Y the more dangerous loan *for this lender*.

> [!question] 2. The hedge that "worked"  
> A fund owns $200m of plain corporate bonds, funded by $180m of overnight borrowing and $20m of equity. Rate duration and spread duration are both 5. Government yields **fall** 1 percentage point and spreads **widen** 3 points. Every coupon is paid.
>
> (a) What happens to equity with no hedge? (b) What if the fund had fully hedged rate risk by shorting government bonds?

> [!check]- Answer & Why  
> Use the first-order estimate: price change ≈ −(rate duration × rate change) − (spread duration × spread change).
>
> - Rate leg: −5 × (−1%) = +5%, or **+$10m**.
> - Spread leg: −5 × 3% = −15%, or **−$30m**.
>
> **(a)** Net loss is $20m. Equity falls from $20m to **zero**.
>
> **(b)** The hedge loses $10m as government yields fall, cancelling the rate gain. The fund is left with the −$30m spread loss, so equity is **−$10m**.
>
> **Why:** the hedge did its job on rates and did nothing for spreads. Overnight lenders can also demand cash at once, forcing sales before prices have any chance to recover.

> [!question] 3. One average, two worlds  
> A pool holds 100 loans of $1m each, with 40% recovery. The tranches are junior 0–5%, middle 5–12% and senior 12–100%. In a normal year (95% chance), 4 loans default. In a recession (5% chance), 30 default.
>
> (a) Find the senior loss in each state and its expected loss. (b) Suppose instead that exactly the long-run average number of loans defaulted every year. What would the senior slice lose?

> [!check]- Answer & Why  
> Each default loses $0.6m.
>
> **(a)**
>
> - Normal: pool loss = 4 × 0.6 = $2.4m (2.4%). This is below 12%, so the senior loses **nothing**.
> - Recession: pool loss = 30 × 0.6 = $18m (18\%). The senior absorbs 18 − 12 = **$6m**, about **6.8%** of its $88m.
> - Expected senior loss = 5% × 6.8% ≈ **0.34%**.
>
> **(b)** Average defaults = 0.95 × 4 + 0.05 × 30 = 5.3 loans. Pool loss = 3.18%, so the senior loses **nothing, ever**.
>
> **Why:** the average pool loss is 3.18% in both worlds. Only the bunching differs. Senior risk lives in the bad state, and a small expected loss can hide a much larger loss that arrives in a recession.

> [!question] 4. Profitable, then stuck  
> A firm owes $400m, all due in 12 months. It borrowed when the safe yield was 4\% and its spread was 2\%. It earns $30m a year before interest, holds $20m of cash and has no protective covenants. A downturn follows: its rating falls from BBB− to BB+, and lenders now ask a 7% spread. The safe yield is unchanged.
>
> (a) Has it defaulted? (b) Can profits cover interest after refinancing? (c) Why might its bond price fall sharply now?

> [!check]- Answer & Why  
> **(a)** No. A downgrade is not a default.
>
> **(b)** Old interest = 6% × 400 = $24m, which profits cover. New interest = 11\% × 400 = **$44m**, leaving a **$14m** yearly shortfall. That assumes anyone will lend at all. The $20m of cash cannot repay $400m.
>
> **(c)** The firm has crossed from investment grade to high yield. Some holders may have rules that make them sell. Buyers also want more pay for default, risk and illiquidity.
>
> **Why it matters:** calm conditions let the debt build up without early warning. The refinancing date turns a price change into a possible default. Covenants might have forced action sooner, though they would not have created cash.

### Novel Transfer Challenge

> [!question] The solar panel notes  
> A pool holds 2,000 home solar loans of $10,000 each ($20m in total), spread across many regions. One company, SunCo, installs and repairs every system.
>
> - **Normal year:** 2% of households default and recovery is 50%.
> - **The notes:** a junior slice takes the first 8% of pool loss. A AAA-rated senior slice takes the rest.
> - **A holder:** a fund owns $10m of the senior notes, funded with $9m of one-week borrowing and $1m of equity.
>
> SunCo then fails. Broken systems go unrepaired, 20% of households stop paying, and recovery drops to 20%. The senior notes now trade at 88 cents per dollar of face value. The fund bought at 100.
>
> 1. Why did 2,000 borrowers in many regions not give protection?
> 2. Compare senior credit losses in the normal year and after SunCo fails. Treat all losses as falling in one period.
> 3. Is the fund in trouble on credit losses alone? At market price?
> 4. Name two changes that would have helped, and what each would not fix.

> [!check]- Answer & Why  
> **1. Hidden common cause.** Geography differed, but every loan depended on SunCo. Its failure raised PD **and** LGD together, as repossessed or broken panels became worth less.
>
> **2. Losses through the tower**
>
|  | Normal year | SunCo fails |
| --- | --- | --- |
| Pool loss rate | 2% × 50% = 1% | 20% × 80% = 16% |
| Pool loss | $0.2m | $3.2m |
| Junior loss (of $1.6m) | $0.2m | $1.6m |
| Senior loss (of $18.4m) | 0 | $1.6m, about 8.7% |
>
> **3.** The fund's share of credit loss is about 8.7% × $10m = **$0.87m**, leaving only about $0.13m of equity. At 88 cents, the market loss is **$1.2m**, so equity is **−$0.2m**. The notes are worth $8.8m against $9m of debt. If lenders refuse to renew within the week, the fund must find cash or sell, which may push the price lower still.
>
> **4. Possible changes**
>
| Change | What it helps | What it does not fix |
| --- | --- | --- |
| A backup repair company arranged in advance | Weakens the link from SunCo's failure to missed payments | Other common shocks, or a backup that cannot cope |
| A higher attachment point, such as 16% | Absorbs this credit stress | Worse stresses or market price falls |
| More equity | Absorbs bigger price losses | The loans still share a cause |
| Longer-term funding | Reduces pressure to sell this week | The credit losses themselves |
>
> **The chapter in one line:** find the common cause, turn it into pool loss, pass it through the tranches, then check whether the holder's equity and funding can take it.
