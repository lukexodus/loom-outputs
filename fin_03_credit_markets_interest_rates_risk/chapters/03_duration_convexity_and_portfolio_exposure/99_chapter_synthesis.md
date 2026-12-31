## Chapter 3 Synthesis: Duration, Convexity and Portfolio Exposure

The chapter answers one question in layers: **if rates move, what happens to what I hold?** Start with *when* you get paid, turn that into a *percentage* sensitivity, then into *money*. Then check where the simple estimate breaks.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CF["Cash flows: amounts and dates"] --> W["Present-value weights"]
    Y["Starting yield"] --> W
    W --> MAC["Macaulay duration: weighted average date"]
    MAC --> MOD["Modified duration: divide by 1 + y"]
    Y --> MOD
    MOD --> DV["Position DV01"]
    MV["Signed market value"] --> DV
    DV --> TOT["Portfolio DV01"]
    DV --> BK["DV01 by maturity bucket"]
    MOVE["Yield moves"] --> EST["First-order value change"]
    TOT -->|"parallel move"| EST
    BK -->|"twist: each bucket moves differently"| EST
    MOVE -->|"large move"| CONV["Convexity correction"]
    EST --> VAL["Estimated gain or loss"]
    CONV --> VAL
    MOVE --> OPT["Early repayment behaviour changes"]
    OPT -->|"moves payment dates"| CF
    OPT --> NEG["Possible negative convexity"]
    NEG --> VAL
    VAL --> CASH["Margin calls or withdrawals"]
    CASH --> SALE["Forced sale can lock in losses"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Maturity** vs **duration** | You need the final payment date | You need rate sensitivity | A coupon bond looks riskier than it is |
| **Macaulay** vs **modified** duration | You want a value-weighted date, in years | You want a percentage price change | The estimate is too large by a factor of $1+y$ (positive yields) |
| **Duration** vs **DV01** | You compare sensitivity per dollar held | You compare dollars at risk | A small long-bond holding is mistaken for the biggest risk, or a large short one is ignored |
| **Total DV01** vs **bucket DV01s** | All yields move by the same amount | Yields at different maturities move differently | A "matched" book loses money in a twist |
| **Duration estimate** vs **with convexity** | The move is small | The move is large or the bond is long | For plain bonds, losses are overstated and gains understated |
| **Convexity estimate** vs **full repricing** | A quick approximation is enough | Precision matters, or cash flows change with rates | A rough figure is treated as exact |
| **Positive** vs **negative convexity** | Payments are fixed (plain bond) | Borrower can repay early (typical mortgage bond) | You expect bigger gains and smaller losses than you get |
| **Rate risk** vs **credit risk** | Asking what a yield move does to price | Asking whether the borrower will pay | A top rating is read as price safety |
| **Value loss** vs **cash trouble** | Asking what the position is worth | Asking what must be paid, and when | A hedge that works on paper forces a sale |

### Interleaved Practice Set

Decide which tool each situation needs before calculating.

> [!question] 1. The small holding  
> You hold two zero-coupon bonds:
>
> - Bond S: market value $8,000,000, modified duration 2
> - Bond L: market value $2,000,000, modified duration 15
>
> (a) Which carries more rate risk?  
> (b) What is the portfolio's duration?  
> (c) Estimate the result if both yields rise 50 bp.  
> (d) Estimate the result if only Bond L's yield rises 50 bp.

> [!check]- Answer & Why  
> **(a)** Bond L, despite being only 20% of the money.
>
> - S: $2 \times 8{,}000{,}000 \times 0.0001 = \$1{,}600$ per bp
> - L: $15 \times 2{,}000{,}000 \times 0.0001 = \$3{,}000$ per bp
>
> **(b)** $0.8 \times 2 + 0.2 \times 15 = 4.6$. The weights are market values.
>
> **(c)** $-(1{,}600 + 3{,}000) \times 50 = -\$230{,}000$.
>
> **(d)** $-3{,}000 \times 50 = -\$150{,}000$.
>
> **Why:** The single figure of 4.6 is enough for (c), where both yields move together. It cannot answer (d), where you need to know *where* the DV01 sits. These are first-order estimates; convexity would make the losses somewhat smaller.

> [!question] 2. Three answers to one shock  
> A 20-year zero-coupon bond is worth $1,000,000 at a 5% yield (annual compounding). Its convexity is about 381. The yield jumps to 7%.
>
> Estimate the loss using duration only, then duration plus convexity. Compare both with exact repricing.

> [!check]- Answer & Why  
> Modified duration is $20/1.05 = 19.05$, and $\Delta y = 0.02$.
>
| Method | Calculation | Loss |
| --- | --- | --- |
| Duration only | $-19.05 \times 0.02 = -38.1\%$ | about $381,000 |
| Add convexity | $-38.1\% + \tfrac12(381)(0.02)^2 = -30.5\%$ | about $305,000 |
| Exact | $(1.05/1.07)^{20} - 1 = -31.4\%$ | about $314,000 |
>
> **Why:** The straight line overstates the loss by about $67,000. Convexity removes most of that error but not all of it. With a long bond and a 200 bp move, use exact repricing for decisions.

> [!question] 3. The matched hedge  
> You own $10,000,000 of Bond M and have sold short $10,000,000 of Bond P. Both have a duration of about 5 today.
>
| Yield change | Bond M price | Bond P price |
| --- | --- | --- |
| +100 bp | −5.9% | −4.85% |
| −100 bp | +4.1% | +5.15% |
>
> (a) Which bond is likely the mortgage bond?  
> (b) What happens to the hedged position in each scenario?

> [!check]- Answer & Why  
> **(a)** Bond M. It loses more on a rise than it gains on an equal fall, which is negative convexity.
>
> **(b)** A short position gains when the bond's price falls.
>
> - Rates up: $-590{,}000 + 485{,}000 = -\$105{,}000$
> - Rates down: $+410{,}000 - 515{,}000 = -\$105{,}000$
>
> **Why:** Matching DV01 cancels the first-order slope, not the bend. When rates rise, repayments slow and M gets longer. When rates fall, repayments speed up and M gets shorter. A complete analysis would also include the income earned and paid while holding both positions, and any cash calls.

> [!question] 4. Rates rose, so did we lose?  
> You hold $5,000,000 (market value) of a 2-year bond with a 10% annual coupon, priced at 100 to yield 10%.
>
> (a) Find its modified duration and DV01.  
> (b) Split the DV01 into 1-year and 2-year buckets.  
> (c) The 1-year yield **rises** 20 bp and the 2-year yield **falls** 10 bp. Estimate the result. Treat each payment as a zero-coupon bond, starting at 10%.

> [!check]- Answer & Why  
> **(a)** Present values per 100 are 9.09 (year 1) and 90.91 (year 2).
>
> - Macaulay duration: $(1 \times 9.09 + 2 \times 90.91)/100 = 1.909$ years
> - Modified duration: $1.909/1.10 = 1.736$
> - DV01: $1.736 \times 5{,}000{,}000 \times 0.0001 \approx \$868$
>
> **(b)**
>
> - 1-year: $(1/1.10) \times 454{,}545 \times 0.0001 \approx \$41$
> - 2-year: $(2/1.10) \times 4{,}545{,}455 \times 0.0001 \approx \$826$
>
> **(c)** $-[41.3 \times 20 + 826.4 \times (-10)] \approx +\$7{,}440$, a **gain**.
>
> **Why:** Most of the sensitivity sits at year 2. "Rates rose" is incomplete until you say which rates.

### Novel Transfer Challenge

> [!question] The promise-keeper  
> An insurer must make one payment to a client in 10 years. The promise is worth $10,000,000 today, and all yields are 4% (annual compounding). It backs the promise with zero-coupon bonds:
>
| Item | Value today | Modified duration | Convexity |
| --- | --- | --- | --- |
| 2-year zeros (owned) | $7,142,857 | 1.92 | 5.5 |
| 30-year zeros (owned) | $2,857,143 | 28.85 | 860 |
| 10-year promise (owed) | $10,000,000 | 9.62 | 102 |
>
> A manager says: "All AAA, DV01 matched, so we are safe."
>
> (a) Check the DV01 match.  
> (b) All yields rise 100 bp. Does the insurer gain or lose?  
> (c) Only the 30-year yield rises 50 bp. What happens?  
> (d) Now suppose the client may withdraw $10,000,000 at any time without penalty. Yields all jump 100 bp and the client leaves. What happens?

> [!check]- Answer & Why  
> Something you **owe** has a negative DV01 from your point of view.
>
> **(a)**
>
| Bucket | DV01 |
| --- | --- |
| 2-year | +$1,374 |
| 10-year | −$9,615 |
| 30-year | +$8,242 |
| **Total** | **about 0** |
>
> **(b)** A **small gain**. The assets have convexity of about 250 (weighted by value), against 102 for the promise. The estimate is $\tfrac12 (250 - 102)(0.01)^2 \times 10{,}000{,}000 \approx +\$74{,}000$. Exact repricing gives about +$64,000.
>
> **(c)** A **loss** of about $8{,}242 \times 50 \approx \$412{,}000$ by the DV01 estimate (about $383,000 exactly). The total DV01 was zero, but the bucket DV01s were not.
>
> **(d)** A **shortfall of about $850,000**. Exact repricing puts the assets at about $9,150,000, while the client takes $10,000,000.
>
> **Why:** The withdrawal right changes the date of the payment you owe. It is no longer reliably a 10-year promise: it shortens just when rates rise and your assets have fallen. The original hedge was built for the wrong cash flow. Selling assets to pay the client locks in the loss, and the 30-year zeros are a major source of it.
>
> A AAA rating speaks to whether the bond issuers are likely to pay. It does not address curve twists or the client's choice to leave.

**Four questions to carry forward:**

1. How many dollars move per basis point?
2. At which maturities?
3. How far could rates move, and do the payment dates change when they do?
4. Who must pay cash, and when?
